# Day 85: Work outside the request: queues, BullMQ, retries and dead-letter queues

**Day 85 · Phase 4: Production quality · Week 13 · Level: Mid**

## Goal

By the end of today you can:

- explain when work should leave the request (and when it should not), and what a queue guarantees: **at-least-once** delivery, never exactly-once;
- build a BullMQ producer and worker for `order-confirmation` in a separate process, with retries, exponential backoff with jitter, permanent-versus-transient errors and a dead-letter queue;
- write a processor that is **idempotent** and testable without Redis;
- name what can go wrong (stalled jobs, lost enqueue after commit, poison messages, unbounded retries) and the settings that govern each.

## Recall (10 min)

1. (Day 34) What is an idempotency key and what must the server store to honour it?
2. (Day 80) In what order does the shutdown routine close the HTTP server, consumers and pools, and why?
3. (Day 67) What does an `AbortSignal` give a timeout that a plain `setTimeout` response does not?

<details>
<summary>Answers</summary>

1. A client-chosen key that identifies one logical operation; the server stores the key with the stored result (or a processing marker) so a retry returns the same outcome instead of repeating the effect.
2. Stop accepting new work (HTTP server), let consumers finish their current job, then close pools and clients, so no running work uses a closed resource.
3. It cancels the work: everything given the signal stops, instead of only answering the client while the work continues.

</details>

## Concept (25 min)

> **Redis was not available for this lesson.** The machine had no Redis, no Docker daemon, and a download of a Windows Redis build was not run (the environment declined to execute a downloaded binary). So **nothing below was executed against a real queue**. What I did do: installed `bullmq` 6.7.13, `ioredis` 6.1.1 and `@opentelemetry/api`, **read the installed package source and type definitions** for defaults and semantics, ran BullMQ's own `Backoffs` functions (pure code, no Redis), **type-checked all the code below with `tsc --strict`**, and ran the processor and the dead-letter decision against hand-written fakes. Anything about Redis-side behaviour (locks, stalled-job recovery, rate limiting, delayed jobs) is from the source and the documentation and is marked.

> Verify: BullMQ's versions move quickly (the installed version supports other Redis clients as well as `ioredis`). Run the code of this lesson against a real Redis (a version your BullMQ release supports; its documentation states the minimum) before trusting it, in particular the `failed` event and `job.attemptsMade` at the time of the final failure.

### Why work leaves the request

A request should do the work **the caller must wait for** and hand off the rest:

- sending email or SMS, generating a PDF, calling a slow partner API, resizing an image, recomputing a report;
- anything that can fail and be retried without the user watching;
- anything that must not run inside the user's timeout (Day 83) or hold a database connection (Day 43).

Keep it in the request when the answer *depends* on the result (stock reservation: the order is valid or not now). A queue buys: a fast response, retries, smoothing of spikes, isolation from slow dependencies, and separate scaling of workers. It costs: eventual consistency (the confirmation arrives later), a new failure mode (the job is lost or runs twice), and new things to run, monitor and secure.

### What a queue promises

A queue (BullMQ on Redis, SQS, RabbitMQ) delivers a job to a worker, and if the worker does not acknowledge in time it **delivers again**. Hence:

- **At-least-once**: every job runs one or more times. A worker can crash after sending the email and before acknowledging, and the job runs again.
- **Exactly-once is not on offer.** What you build is *effectively once*: an **idempotent** handler plus a deduplicating side effect (the provider's idempotency key, a unique constraint, a "sent" marker).
- **Ordering is weak.** Retries, concurrency and backoff reorder jobs. Never rely on order unless the queue guarantees it for a key (and then with concurrency 1 for that key).

### BullMQ in one picture

```text
API process                    Redis                         Worker process (own container)
  queue.add(name, data, opts) ─►  wait ─► active ─► completed
                                    │        │  └► failed (final)  ─► our "failed" handler ─► dead-letter queue
                                    │        └► (attempt failed) ─► delayed (backoff) ─► wait   (retry)
                                    └ jobId makes add() a no-op when the id already exists
```

States: `wait`, `delayed` (backoff or scheduled), `active` (locked by a worker), `completed`, `failed`, plus `prioritized` and others. BullMQ stores jobs in Redis hashes and moves them with Lua scripts, so a transition is atomic.

### Defaults I read from the installed source (bullmq 6.7.13)

```text
Worker:  concurrency 1, lockDuration 30000 ms, lock renewed every lockDuration/2 (15 s),
         stalledInterval 30000 ms, maxStalledCount 1, drainDelay 5 s
Job:     attempts 0 in the library's job defaults (treated as "no retry": a failure is final)
Retry:   a failed attempt is retried when  attemptsMade + 1 < attempts,  the error is not an UnrecoverableError,
         and the backoff does not return -1
Backoff: delay for retry n (n = 1, 2, ...) = fixed: delay
                                             exponential: 2^(n-1) × delay
         jitter j in (0,1] picks a random value between (1-j) × that and that
Redis:   a Worker connection needs maxRetriesPerRequest: null (the source warns otherwise)
```

`attempts` is the **total number of tries**, not the number of retries: `attempts: 5` means one try and up to four retries. I ran BullMQ's own `Backoffs.calculate`:

```text
exponential 1000, retries 1..4 -> 1000, 2000, 4000, 8000 ms
fixed 2000                      -> 2000, 2000, 2000
shorthand backoff: 500          -> fixed 500
exponential 1000 with jitter 0.5, third retry (no-jitter value 4000), 5000 samples -> between 2000 and 3999
unknown strategy                -> throws "Unknown backoff strategy custom."
```

Jitter matters: after a provider outage, 10,000 jobs with the same exponential schedule all retry at the same instants (a **retry storm**). With jitter they spread out. With `attempts: 5` and base 1 s the whole retry budget is about 15 seconds, which is far too short for a provider outage; choose attempts and delays from the outage you want to survive (for a mail provider: minutes to hours), and then let the dead-letter queue catch the rest.

### Transient versus permanent errors

Retrying a *transient* failure (timeout, `503`, connection reset) is right. Retrying a *permanent* one (the order does not exist, the address is invalid) wastes attempts, adds load and delays the signal. BullMQ's `UnrecoverableError` tells the worker to fail the job **immediately, ignoring remaining attempts** (it checks `instanceof UnrecoverableError` or the error's `name`). Classify errors in the processor: network and `5xx` throw normal errors; validation and `4xx` (except `429`) throw `UnrecoverableError`.

### Dead-letter queues

BullMQ has no dedicated dead-letter queue: a job that fails for the last time stays in the `failed` set (kept according to `removeOnFail`). A dead-letter queue is a **pattern**: when a job fails finally, copy its data, reason and attempts into a second queue (or a table) that people and tools can inspect, replay or discard, so poison messages stop hiding among thousands of normal failures. What matters operationally: an alert on "DLQ not empty", a runbook, and a way to replay one job after the cause is fixed.

### Stalled jobs: the duplicate you did not ask for

A worker holds a **lock** on an active job and renews it every `lockDuration / 2` while the process is alive. If the lock is not renewed (the process died, or the **event loop was blocked** for longer than `lockDuration`), the job is declared **stalled** by another worker's check and moved back to wait. A processor that blocks the event loop for 40 seconds with CPU work (Day 93) can therefore have its job picked up by another worker while it is still running: a duplicate by design. Consequences: handlers must be idempotent, CPU-heavy work belongs in a separate worker process or a sandboxed processor, and `maxStalledCount` limits how many times a job may be recovered (a job stalled more often than that fails).

### The dual-write gap

```ts
await tx.commit();                 // the order exists
await queue.add('send', { ... });  // the process crashes here, or Redis is down: the job is never created
```

The database and Redis cannot be committed together. Today the producer enqueues **after** the commit, with a deterministic `jobId`, and a failed enqueue is logged and retried by the caller where possible. That leaves a window in which an order has no confirmation job. The robust answer is the **transactional outbox** (Day 123): write the job into an `outbox` table in the *same* transaction, and have a relay publish it to the queue. Until then, say the gap out loud in `docs/operations.md`, and add a reconciliation query ("orders older than 10 minutes with no confirmation record") so it is found rather than guessed.

### Concurrency, rate limits and shutdown

- **Concurrency** is how many jobs one worker process runs at once (default 1). I/O-bound handlers (email, HTTP) can take 5–50; CPU-bound ones should stay at 1 per process.
- **`limiter: { max, duration }`** caps jobs per time window across the queue's workers to protect a downstream provider's rate limit (enforced in Redis; not run).
- **`worker.close()`** stops taking jobs and waits for the active ones to finish (by default); call it from the Day 80 shutdown routine **before** closing the database pool, and keep the grace period longer than your longest job or have long jobs checkpoint.

## Code (20 min)

### Queue definitions

```ts
// src/queues.ts: shared queue names, job payloads and default options
import type { ConnectionOptions, JobsOptions } from 'bullmq';

export const QUEUES = {
  orderConfirmation: 'order-confirmation',
  orderConfirmationDlq: 'order-confirmation-dlq',
} as const;

export interface OrderConfirmationJob {
  orderId: number;
  // propagated trace context (Day 82), empty when tracing is off
  trace?: Record<string, string>;
}

export interface DeadLetterJob {
  originalJobId: string | undefined;
  data: OrderConfirmationJob;
  failedReason: string;
  attemptsMade: number;
  failedAt: string;
}

export const ORDER_CONFIRMATION_OPTIONS: JobsOptions = {
  attempts: 5,                                              // total tries, not retries
  backoff: { type: 'exponential', delay: 1_000, jitter: 0.5 },
  removeOnComplete: { age: 3_600, count: 1_000 },           // keep an hour of history for debugging
  removeOnFail: { age: 7 * 24 * 3_600 },                    // failed jobs stay a week for inspection
};

export function redisConnection(url: string, role: 'producer' | 'worker'): ConnectionOptions {
  const u = new URL(url);
  return {
    host: u.hostname,
    port: Number(u.port || 6379),
    password: u.password || undefined,
    // A Worker blocks on Redis and must retry forever; a producer inside a request must fail fast.
    maxRetriesPerRequest: role === 'worker' ? null : 1,
    enableOfflineQueue: role === 'worker',
  };
}

export const confirmationJobId = (orderId: number): string => `order-confirmation-${orderId}`;
```

Notes on the connection helper: a `Worker` blocks on Redis commands and must keep retrying (`maxRetriesPerRequest: null`), while a producer used inside a request must fail fast, so the HTTP handler gets an error instead of hanging (`maxRetriesPerRequest: 1`, no offline queue). Use separate connection options for the two roles.

### The processor (testable without Redis)

```ts
// src/confirm.ts: the processor, written against ports so it can be tested without Redis or SMTP
import { UnrecoverableError, type Job } from 'bullmq';
import type { OrderConfirmationJob } from './queues.ts';

export interface ConfirmationDeps {
  orders: { findForConfirmation(orderId: number): Promise<{ id: number; email: string | null; totalMinor: number } | null> };
  sent: { markIfFirst(orderId: number): Promise<boolean> };          // INSERT ... ON CONFLICT DO NOTHING RETURNING: true only the first time
  mailer: { send(to: string, subject: string, idempotencyKey: string): Promise<void> };
}

export class PermanentError extends UnrecoverableError {}

export async function processConfirmation(job: Pick<Job<OrderConfirmationJob>, 'data' | 'id'>, deps: ConfirmationDeps): Promise<'sent' | 'duplicate'> {
  const order = await deps.orders.findForConfirmation(job.data.orderId);
  if (!order) throw new PermanentError(`order ${job.data.orderId} does not exist`);          // retrying cannot create it
  if (!order.email) throw new PermanentError(`order ${order.id} has no email address`);
  // The mail provider receives an idempotency key, so a retry after a crash cannot send twice.
  await deps.mailer.send(order.email, `Order #${order.id} confirmed`, `order-confirmation-${order.id}`);
  const first = await deps.sent.markIfFirst(order.id);
  return first ? 'sent' : 'duplicate';
}

export function isFinalFailure(job: Pick<Job, 'attemptsMade' | 'opts'>, err: Error): boolean {
  return err instanceof UnrecoverableError || err.name === 'UnrecoverableError' || job.attemptsMade >= (job.opts.attempts ?? 1);
}
```

I ran this against fakes. The second run of an already-sent order reports `duplicate` but **still calls the mail provider**, with the same idempotency key as the first call: the provider deduplicates, not our marker. That order (send, then mark) is deliberate: marking first would lose the email if the process died between the two steps (at-most-once). A failed SMTP call leaves the order unmarked and the retry sends it. An order that does not exist or has no email throws `PermanentError`, an `UnrecoverableError`, so it skips the remaining attempts.

```text
first run   -> sent, 1 mail
second run  -> duplicate, 2 mails (the provider key is identical: true)
smtp failure -> smtp 503, marked as sent? false;   retry -> sent
order 2 (no email) and order 99 (missing): PermanentError, instanceof UnrecoverableError true
isFinalFailure: attempt 3 of 5 false | attempt 5 of 5 true | permanent on attempt 1 true | no attempts option, attempt 1 true
```

### The worker entrypoint

```ts
// src/worker.ts: a separate entrypoint (own process, own container)
import { Queue, Worker, type Job } from 'bullmq';
import { processConfirmation, isFinalFailure, type ConfirmationDeps } from './confirm.ts';
import { QUEUES, redisConnection, type DeadLetterJob, type OrderConfirmationJob } from './queues.ts';

export function startWorkers(redisUrl: string, deps: ConfirmationDeps, log: { info: (o: object, m: string) => void; error: (o: object, m: string) => void }) {
  const dlq = new Queue<DeadLetterJob>(QUEUES.orderConfirmationDlq, { connection: redisConnection(redisUrl, 'producer') });
  const worker = new Worker<OrderConfirmationJob>(
    QUEUES.orderConfirmation,
    (job: Job<OrderConfirmationJob>) => processConfirmation(job, deps),
    {
      connection: redisConnection(redisUrl, 'worker'),
      concurrency: 5,
      limiter: { max: 50, duration: 1_000 },     // at most 50 jobs per second: protect the mail provider
      lockDuration: 30_000,                      // see the stalled-job discussion
    },
  );
  worker.on('completed', (job, result) => log.info({ jobId: job.id, orderId: job.data.orderId, result }, 'job completed'));
  worker.on('failed', (job, err) => {
    if (!job) return;
    const final = isFinalFailure(job, err);
    log.error({ jobId: job.id, orderId: job.data.orderId, attemptsMade: job.attemptsMade, final, err }, 'job failed');
    if (final) {
      void dlq.add('dead', { originalJobId: job.id, data: job.data, failedReason: err.message, attemptsMade: job.attemptsMade, failedAt: new Date().toISOString() }, { jobId: `dlq-${job.id}`, removeOnComplete: false });
    }
  });
  worker.on('error', (err) => log.error({ err }, 'worker error'));   // connection problems; without a handler Node may crash
  return {
    worker,
    // Day 80 closer: stop taking jobs, wait for the running ones, then close the queue connection
    close: async () => { await worker.close(); await dlq.close(); },
  };
}
```

`src/worker.ts` is its own process (its own `CMD` in the image, its own compose service) so a slow job cannot block API requests and the two scale independently. The `error` listener matters: connection errors are emitted as events, and an `EventEmitter` without a listener for `error` throws.

### The producer, called after the commit

```ts
// the producer side, called AFTER the order transaction committed
import { Queue } from 'bullmq';
import { propagation, context } from '@opentelemetry/api';
import { ORDER_CONFIRMATION_OPTIONS, QUEUES, confirmationJobId, redisConnection, type OrderConfirmationJob } from './queues.ts';

export function createConfirmationProducer(redisUrl: string) {
  const queue = new Queue<OrderConfirmationJob>(QUEUES.orderConfirmation, { connection: redisConnection(redisUrl, 'producer'), defaultJobOptions: ORDER_CONFIRMATION_OPTIONS });
  return {
    queue,
    async enqueue(orderId: number): Promise<void> {
      const trace: Record<string, string> = {};
      propagation.inject(context.active(), trace);
      // a deterministic jobId makes a second enqueue of the same order a no-op
      await queue.add('send', { orderId, trace }, { jobId: confirmationJobId(orderId) });
    },
    close: () => queue.close(),
  };
}
```

The trace context is injected into the job (Day 82) so the worker's span can continue the request's trace. BullMQ 6 also has its own telemetry hooks (the source calls a `trace` method around its operations); I did not evaluate that integration.

### Compose (documentation; not run)

```yaml
services:
  worker:
    build: .
    command: ["node", "dist/worker.js"]
    environment:
      REDIS_URL: redis://redis:6379
      DATABASE_URL: ${DATABASE_URL}
    depends_on: [redis, postgres]
    stop_grace_period: 40s          # longer than the longest job, plus the shutdown drain
    init: true
```

## Build (20 min)

**Goal:** placing an order enqueues a confirmation; a separate worker sends it with retries, and permanently failing jobs land in a dead-letter queue.

**Steps**

1. Install `bullmq` (it uses `ioredis`, already in the project from Day 50). Add `src/queues.ts`, `src/confirm.ts`, `src/worker.ts` and the producer. Add `REDIS_URL` to the validated config (it exists since Day 50).
2. Add a `confirmation_sent(order_id primary key, sent_at)` table with a migration and implement `sent.markIfFirst` with `INSERT … ON CONFLICT DO NOTHING RETURNING order_id`. Implement `orders.findForConfirmation` with the repository.
3. Call `producer.enqueue(order.id)` from the orders service **after** the unit of work commits (inject the producer behind a `ConfirmationScheduler` port so the unit tests of Day 72 stay free of Redis; the fake records calls). If `enqueue` throws, log at `error` with the order id and do **not** fail the order (decide and write down why in `docs/operations.md`).
4. Unit-test `processConfirmation` with fakes: sent once, duplicate run, transient failure then success, both permanent errors, and `isFinalFailure`. These need no Redis.
5. Integration test against Redis (Testcontainers' generic container or the compose Redis, Day 74): enqueue, wait for completion with `QueueEvents`, assert the mail fake saw one send. Then make the mailer throw twice and assert success on the third attempt with a short backoff (`delay: 50`).
6. Dead-letter test: a job for a missing order must end in `order-confirmation-dlq` after **one** attempt (unrecoverable), and a job whose mailer always throws must end there after `attempts` tries. Record `attemptsMade` in the DLQ job and check it against what you configured; this is where the `Verify` item above is settled.
7. Duplicate-enqueue test: call `enqueue(42)` twice; assert one job exists (`queue.getJobCounts()`), and explain what happens if the first job already completed and was removed (`removeOnComplete`): a second `add` with the same `jobId` **can** create a new job once the old one is gone. Decide whether the "sent" marker covers that.
8. Stalled-job experiment: write a processor that blocks the event loop for 35 s with a `while` loop (`lockDuration` 30 s), run two workers and observe a second execution; then move the work into a child process or shorten it. Record what you saw and the log lines.
9. Observability: expose queue depth through a gauge with `collect()` (Day 81) reading `queue.getJobCounts('wait','active','delayed','failed')`, **cached for 5 seconds** because `collect` must stay cheap, and a counter of DLQ additions. Add the worker to the shutdown routine of Day 80 (`await closeWorker()` before the pool) and to the compose file with `stop_grace_period`.
10. Write `docs/queues.md`: queue names, payloads, attempts and backoff with the outage they survive, the DLQ runbook (inspect, replay one job, discard), and the dual-write gap with its reconciliation query.

**Acceptance criteria**

```bash
docker compose up -d postgres redis api worker
curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"items":[{"sku":"ABC","qty":1}]}'   # 201 immediately
docker compose logs worker | grep '"job completed"'            # the confirmation ran in the worker, with the order id
npm test                                                         # processor + DLQ-decision tests pass without Redis
npm run test:int -- queues                                       # retry, unrecoverable and duplicate-enqueue tests pass with Redis
docker compose stop worker                                       # exits within the grace period, exit code 0
```

<details>
<summary>Solution notes</summary>

- **Why `jobId`.** It turns `add` into "create if absent". It prevents double enqueues from a retried HTTP request or a replayed event. It does not make the handler idempotent: a job can still run twice (stalled, retried after a crash), which is why the provider key and the marker exist.
- **`removeOnComplete` and `jobId`.** Completed jobs removed by policy no longer block the same id. For one-time effects keep the durable marker in your database, not in the queue's history.
- **Choosing attempts.** Decide the outage you must survive, then compute the schedule: exponential from 5 s with factor 2 and 8 attempts gives retries at 5, 10, 20, 40, 80, 160, 320 s (about 10 minutes in total). Longer outages need more attempts or a slower base.
- **Backoff and jitter.** Use jitter on every shared-dependency retry. The values I measured: with `jitter: 0.5` the third retry of a base-1-second exponential policy fell between 2 and 4 seconds.
- **Poison jobs.** A job that crashes the whole process (an out-of-memory error) is retried by stall recovery until `maxStalledCount` is exceeded: it can take the worker down repeatedly. Limit job payload sizes and memory, and watch restarts.
- **Job data.** Put ids, not objects, in the payload (the worker loads current state); keep payloads small and free of secrets and personal data, because Redis is not your encrypted store and failed jobs keep their data for days.
- **Redis persistence.** Jobs live in Redis; losing Redis loses unprocessed jobs unless persistence (AOF) is configured, and BullMQ expects Redis not to evict keys (an eviction policy of `noeviction`). From the documentation; not run.
- **Alternatives.** SQS/RabbitMQ (managed, durable queues with their own delivery semantics, Day 121) and a database-backed queue (`SELECT … FOR UPDATE SKIP LOCKED`, Day 41) for modest volume where you want the job in the same transaction as the data.
- **Temporal** (this repository's choice for sync) is a workflow engine: it persists a workflow's state and replays it, so durable multi-step processes need no hand-written retry state; Day 86 compares them.

</details>

## Pitfalls

- **Treating the queue as exactly-once**, with handlers that email twice when retried.
- **Marking work done before doing it** (at-most-once: a crash loses the email) or doing it with no provider idempotency key.
- **Enqueueing before the commit**, so a worker can run before the order exists; or enqueueing after and ignoring the dual-write gap.
- **`attempts` read as "retries"**, and a retry budget of seconds against an outage of minutes.
- **No jitter** on a shared dependency: retry storms.
- **Retrying permanent errors** until attempts run out; or never retrying transient ones.
- **No dead-letter handling** (failed jobs rot in a set nobody watches), or a DLQ with no alert and no replay procedure.
- **CPU-bound work in the worker's event loop**, causing stalled-job duplicates; **a worker `Connection` without `maxRetriesPerRequest: null`**.
- **No `error` listener on the worker**, or ignoring `failed` events.
- **Large or secret-bearing payloads** stored in Redis for days.
- **Running workers inside the API process**, so a slow job competes with requests.
- **A grace period shorter than the longest job**, so every deploy kills jobs in flight (they come back as stalled).

## Interview corner

**1. [J] When do you put work on a queue instead of doing it in the request?**
When the caller does not need the result to continue and the work is slow, failure-prone or bursty: email, reports, calls to slow partners. Keep it in the request when the response depends on the result.
*Follow-up: what does the client see?* A fast `201`/`202`; the effect happens later, so the API and the UI must tolerate eventual consistency.

**2. [M] What delivery guarantee does a queue like BullMQ give, and what do you do about it?**
At-least-once: a job can run more than once (retry, crash after the effect, stalled recovery). Make handlers idempotent: provider idempotency keys, unique constraints, "already done" markers.
*Follow-up: why not exactly-once?* The acknowledgement and the side effect cannot be made atomic across systems; you approximate it with idempotency.

**3. [M] How do retries and backoff work, and why jitter?**
A failed job is retried while attempts remain, after a delay from the backoff strategy (fixed or exponential). Jitter randomizes the delay so many failing jobs do not retry in lockstep against a recovering dependency.
*Follow-up: is `attempts: 3` three retries?* No, three total tries.

**4. [M] What is a dead-letter queue and how would you build one with BullMQ?**
A place for jobs that cannot be processed so they stop blocking and can be inspected and replayed. In BullMQ, on the final failure (attempts exhausted or an `UnrecoverableError`), copy the job's data and reason to a second queue or table; alert when it is non-empty and keep a replay tool.
*Follow-up: which errors skip retries?* Permanent ones (validation, not found), signalled with `UnrecoverableError`.

**5. [M] What is a stalled job?**
An active job whose lock was not renewed, because the worker died or its event loop was blocked longer than the lock duration. Another worker moves it back to wait, so it runs again; it fails after exceeding the stalled limit.
*Follow-up: how do you avoid stalls?* Keep CPU-heavy work out of the event loop (separate processes), keep `lockDuration` above realistic blocking, and make handlers idempotent.

**6. [M] An order is saved but no confirmation job exists. How did that happen and how do you prevent it?**
The enqueue happens after the commit; the process crashed or Redis was unavailable between the two (the dual-write problem). Prevent it with a transactional outbox: write the job to a table in the same transaction and have a relay publish it; detect the gap with a reconciliation query.
*Follow-up: and the opposite (a job for an order that rolled back)?* Enqueue only after commit; the worker treats "order not found" as a permanent error.

**7. [S] Redis restarts and 20,000 jobs are gone. How do you design so this is survivable?**
Make Redis durable (AOF) and `noeviction`, but also design for loss: the database is the source of truth, jobs are derivable from it (outbox or a reconciliation job that finds work not yet done), handlers are idempotent so a rebuild can re-enqueue safely, and critical queues are monitored for depth and age. Consider a managed durable queue for work that must never be lost.
*Follow-up: how would a reconciliation job avoid creating duplicates?* Deterministic job ids plus idempotent handlers.

## In a real codebase

This repository does not use a queue library: the background work (sync of MarketDataHub, fipiran and SEBA data) is run by **Temporal** (`src/temporal/`), a separate worker entrypoint with schedules, per-pipeline workflows and short batched activities that are written to be idempotent so that a pipeline can resume from the database (the description is in `CLAUDE.md`, §6). That is the same split as today's lesson (HTTP process versus worker process, at-least-once execution, idempotent steps), solved by a heavier tool that keeps workflow state itself and retries activities with a policy, which is why [src/temporal/](../../../../src/temporal) declares retries as **policies** (for example `retry: { maximumAttempts: 3 }` on the activity options in `workflows/bonds.workflow.ts`, and a fixed six-hour interval for a bond schedule in `bond-schedules.ts`) instead of hand-written backoff, and marks permanent failures with `ApplicationFailure.nonRetryable(...)` (`activities/seba.activities.ts`, `activities/sync-run.activities.ts`), the exact counterpart of `UnrecoverableError`. A search finds no dead-letter handling of the kind built above: a workflow that exhausts its retries stays failed in Temporal and is recorded in `SyncRun`. The trigger path is the closest analogue to a producer: `/api/admin/sync/*` starts and lists pipelines, i.e. the HTTP process hands work to the worker and returns.

Two details are worth checking against today's list when you read it. First, the retry numbers: the SEBA sync documents four attempts per step (one try and three retries, backoff from one minute) and classifies errors as non-retryable by kind (`config`, `auth`, `schema`) — exactly the transient-versus-permanent split, expressed as an error kind that becomes a non-retryable failure instead of an `UnrecoverableError`. Second, there is no outbound email or confirmation flow in this service, so a queue for it would be a new component: the course's rule applies (ask before adding a dependency), and for this repository Temporal would be the first thing to extend. No change was made to this repository.

## Further reading

- BullMQ documentation (guide: queues, jobs, retrying failing jobs, stalled jobs, graceful shutdown, going to production): https://docs.bullmq.io/
- BullMQ documentation, "Retrying failing jobs" (attempts and backoff): https://docs.bullmq.io/guide/retrying-failing-jobs
- BullMQ documentation, "Stalled jobs": https://docs.bullmq.io/guide/jobs/stalled
- Stripe engineering, "Designing robust and predictable APIs with idempotency": https://stripe.com/blog/idempotency
- Marc Brooker (AWS Builders' Library), "Timeouts, retries and backoff with jitter": https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/
- Chris Richardson, "Transactional outbox": https://microservices.io/patterns/data/transactional-outbox.html

Next: [Day 86: scheduled work and Temporal](day-086-scheduled-work-temporal.md)
