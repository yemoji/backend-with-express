# Day 104: Load shedding, timeout budgets, 503 + Retry-After

**Day 104 · Phase 5: Performance and scale · Week 15 · Level: Senior**

## Goal

By the end of today you can:

- explain why an overloaded server that queues everything serves **almost nobody**, and show it with goodput numbers rather than with latency;
- build **load shedding** that refuses early and cheaply (`503` + `Retry-After`), choose its signal (concurrency, queue time, event-loop lag) for I/O-bound and CPU-bound overload, and decide what must never be shed;
- give every request a **timeout budget**, propagate the remaining time to downstream calls, and make cancellation actually stop the work, in your process and in the next one.

## Recall (10 min)

1. (Day 103) Why can a framework switch from Express to Fastify leave a database-backed route's throughput unchanged?
2. (Day 97) What does `server.timeout` protect against in a streaming endpoint, and what happens to the response when it fires?
3. (Day 80) Why should an overloaded instance keep answering its **liveness** probe, and what is readiness for?

<details>
<summary>Answers</summary>

1. The framework is a fixed CPU cost per request (tens to a couple of hundred microseconds). A route that waits several milliseconds for a query is limited by the pool and the database (Day 100): both frameworks reach that limit long before their own CPU ceiling, so the switch changes CPU per request, not requests per second.
2. A client that stops reading (slow reader) while the server streams: with backpressure the server waits for `drain` forever, holding memory, a database cursor and a socket. `server.timeout` (socket inactivity) destroys the socket after the idle time, the response stream errors, and `pipeline` cleans up the source.
3. Liveness answers "is this process broken beyond repair?"; failing it gets the process **restarted**, and restarting an overloaded instance throws away its warm state and pushes its traffic onto the others, which then overload too (a cascade). Readiness answers "should the load balancer send me new traffic?" and is for start-up, shutdown draining and lost dependencies. Overload is handled by shedding requests, not by failing probes.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0, generator and servers on the same machine. The simulated database is a pool of 10 slots, each request holding one for `setTimeout(100)`, which takes about 110 ms on Windows' timer granularity, so the **capacity is about 90 requests per second**. The load is **open-loop**: new users arrive at a fixed rate whether or not earlier ones were served, and each user gives up after **1 second** (`fetch` with `AbortSignal.timeout(1000)`). Counts move by a few percent between runs.

### Overload: why queueing everything serves nobody

An API under more load than it can serve has only two options: serve some requests well, or serve all of them badly. A server with no policy chooses the second one by accident. Here is what it looks like at **2× capacity** (180 users per second for 15 seconds, 2,700 users):

```text
policy                                       served in time   goodput   p99 of served   503s    client timeouts
no shedding, work continues after give-up          170          11/s       1,003 ms        0          2,530
no shedding, cancel when the client leaves         170          11/s         990 ms        0          2,530
concurrency limit (50 in flight) + 503             1,420         95/s         551 ms     1,280            0
queue-time limit (300 ms wait) + 503               1,410         94/s         421 ms     1,290            0
```

Read the first row second by second: 80 users served in the first second, 90 in the second, **then nothing for 13 seconds**. The queue in front of the pool grew by about 90 requests every second; after two seconds every new request waited more than one second, its user gave up, and the server spent its whole capacity finishing requests for users who had already left. The server's own counters: **1,350 requests completed for nobody** during the run, and **1,170 still waiting** when the load stopped, about 13 more seconds of work for no one. The server was busy at 100 % and its **goodput** (useful work: responses that arrived before the client gave up) was 6 % of its capacity. This is *congestion collapse*, and it is why latency or CPU alone cannot tell you a server is healthy.

The second row is the surprise worth remembering. Cancelling queued requests when the client disconnects (the pool removes a waiter whose `AbortSignal` fires) stopped the waste (0 wasted completions, 2,530 cancelled), but **goodput was identical**. With a FIFO queue under sustained overload, the wait converges to the client's timeout: every request waits about one second, reaches the front just as its client gives up, and is cancelled. Cancellation saves resources; it does not save users. Only refusing some requests **early** does.

The last two rows refuse early. With at most 50 requests inside the server (10 working, 40 waiting), the queue cannot hold more than about half a second of work, so everyone admitted is served in time, and everyone else gets a `503` **within milliseconds** and can retry or go elsewhere. Goodput went from 11 to **95 per second**, which is the capacity. The queue-time limit (a request that waited 300 ms for a pool slot gets `503`) did the same with a lower p99 (421 ms), because it bounds the wait directly instead of through a count.

At normal load the shedder must do nothing: at 80 users per second (below capacity) the concurrency-limited server served all 1,200 with a p99 of 115 ms and **0** `503`s.

```mermaid
flowchart LR
  A[request arrives] --> B{"overloaded?<br/>(in-flight, queue wait, loop lag)"}
  B -- yes --> C["503 + Retry-After<br/>costs microseconds"]
  B -- no --> D[auth, parse, work]
  D --> E{"budget left?"}
  E -- no --> F["stop: abort downstream work<br/>503 / 504"]
  E -- yes --> G[200]
```

### Choosing the signal

A shedder needs a signal that says "more work now will make things worse". Three are practical in Node:

| Signal | What it measures | Good for | Blind to |
| ------ | ---------------- | -------- | -------- |
| **Concurrency** (requests in flight) | how many requests are inside the process | I/O-bound overload: waiting for a pool, a downstream | CPU-bound work (see below) |
| **Queue time** (time waited for a resource) | how stale a request is before it starts | anything with an explicit queue (pool, semaphore) | queues it does not own (the kernel's) |
| **Event-loop lag** (`monitorEventLoopDelay`, a drifting timer, event-loop utilisation) | how late the loop runs callbacks | CPU-bound overload | I/O waits (the loop is idle while requests wait for a database) |

The CPU-bound case shows why one signal is not enough. Each request burns 8 ms of CPU (capacity about 100 per second); 200 users per second, 10 seconds:

```text
policy                         served in time   goodput   p50 / p99 of served   503s   timeouts   ECONNREFUSED   concurrency shed
no shedding                          751          75/s       552 / 933 ms          0       596          653            -
concurrency limit 50                 755          76/s       519 / 977 ms          0       562          683            0
event-loop lag > 50 ms -> 503        974          97/s        34 /  91 ms       1,026        0            0            -
```

The concurrency limiter **never fired** (0 shed): with synchronous work, a request is inside the app only while the loop runs it, so the in-flight count is never above 1. The waiting happens where the app cannot count: in the kernel's socket buffers and in the **listen backlog** of connections not yet accepted. When that backlog filled, the operating system refused new connections (`ECONNREFUSED` on Windows here; on Linux a full backlog usually drops the SYN and the client retries the connect, `> Verify:` for your kernel and `somaxconn`). That is the OS shedding load for you, badly: no `Retry-After`, no error body, no metrics. The event-loop-lag shedder (a timer that should fire every 10 ms measures how late it is; above 50 ms, new requests get `503`) served **97 per second with a p99 of 91 ms**.

Another detail from that run: the handler checked `req.socket.destroyed` before burning the CPU, to skip clients that had already left, and it **never** caught one (0 skipped), although hundreds had timed out. Node learns that a peer closed only when the event loop polls the socket, and a loop busy with CPU work does not poll. Under CPU saturation, "is the client still there?" answers yes until it is too late. Event-loop lag is the honest signal there.

In production combine them: a concurrency or queue-time limit around each scarce resource (the pool, a downstream, the hashing pool), and an event-loop-lag limit at the front of the app. Better still, **adaptive** limits that move the concurrency limit with measured latency (TCP-Vegas-like or AIMD algorithms, as in Netflix's concurrency-limits library) avoid hand-tuning a number that is wrong after the next deploy; know they exist, start with a fixed limit and a dashboard.

### Where to shed, and what never to shed

- **As early as possible.** At the load balancer or gateway (connection limits, queue limits) it costs nothing in your process. In Express, the shedder is the **first** middleware after the request id: before logging the body, authentication, parsing. A `503` that costs a database query to produce is not shedding.
- **Never shed probes.** `/health/live` and `/health/ready` are exempt (Recall 3). So are `/metrics`: you need to see the overload.
- **Shed by priority.** Not all work is equal: shed report exports and search before order placement; give paying customers' writes the highest threshold. A simple form: two limits, `maxInFlight` for critical routes and a lower one for best-effort routes. Retriable background traffic (a webhook the provider will redeliver, Day 69) can be shed earlier than an interactive checkout.
- **Make the refusal cheap and honest.** `503 Service Unavailable` with `Retry-After` (seconds, or an HTTP date; RFC 9110) and the standard error body with a distinct code (`OVERLOADED`). Not `500` (that says "bug"), not `429` (that says "*you* sent too much"; it is for per-client rate limits, Day 101). Add jitter to `Retry-After` when many clients are refused at once (`1`, `2` or `3` at random), so they do not return in lockstep.
- **Count it.** A `http_requests_shed_total{reason,route}` counter (Day 81). Shedding is a capacity alarm: it should page someone if it lasts.
- **Readiness is not the shedding mechanism.** Failing readiness under load removes the instance and pushes its traffic onto the others (Day 80). Autoscaling should react to CPU, event-loop utilisation or the shed rate; shedding buys the time until new instances are ready.

### Retries: the multiplier

A refused or timed-out request often comes back. At 1.3× capacity (130 users per second), concurrency-limited server, each user tries up to three times:

```text
client retry policy                       attempts   served   users who gave up
no retry                                    1,950     1,418         532
retry at once on 503 or timeout             3,137     1,444         506
honour Retry-After × random(0.5..1.5)       3,583     1,554         396
```

Because shedding made each refusal cost microseconds, retries did not hurt the server here: the immediate retries were 1.6× the offered load and goodput stayed at capacity. Honouring `Retry-After` with jitter moved the retries into later seconds, after the burst, so **more users were eventually served** (1,554) and fewer gave up. Against the *unshedded* server the same retries would have been fuel: every retry joins the back of a queue that already serves nobody.

Retries multiply across layers: a client that tries 3 times, calling a gateway that tries 3 times, calling a service that tries 3 times, turns one user action into up to **27** calls on the deepest service exactly when it is struggling. The rules (Day 125 implements them): retry at **one** layer, with exponential backoff and jitter, honour `Retry-After`, only for idempotent operations or with an idempotency key (Day 34), and keep a **retry budget** (for example, retries may add at most 10 % to the request rate; beyond that, fail).

### Timeout budgets and deadline propagation

A timeout is a promise to the caller: "you will have an answer, maybe an error, within T". Every layer needs one, and they must nest (Day 67): **client > proxy > your request budget > each downstream call > the database statement timeout**. A layer whose timeout is longer than its caller's does work nobody will read.

Fixed per-layer timeouts are not enough when a request crosses several services. If the client allows 1 s and the gateway already used 300 ms, your service has 700 ms, not its configured 2 s. **Deadline propagation** passes the remaining time along: gRPC sends it as the `grpc-timeout` header and every gRPC library honours it (Day 110); over HTTP you pick a header (`X-Request-Timeout-Ms` here, the *remaining* milliseconds, which avoids comparing clocks across machines) and do it yourself:

1. On arrival, `budget = min(own limit, header value − margin)`. If it is already ≤ 0, answer at once: the caller has given up.
2. Create one `AbortSignal` for the request: `AbortSignal.any([clientDisconnected, AbortSignal.timeout(budget)])`.
3. Every downstream call gets `signal` **and** `X-Request-Timeout-Ms: remaining − margin`, so the next service stops when you would stop waiting.
4. When the budget runs out, answer (Stockroom: `503 REQUEST_TIMEOUT`, as on Day 67), and let the abort stop the work in progress.

The experiment: service A (budget 800 ms) calls service B; one call in ten takes 3 s in B; clients give up after 1 s; 40 requests per second for 10 seconds:

```text
                         clients served   client timeouts   clients got 504   A requests in flight (max)   B work done for nobody / cancelled
no deadlines                   360              40                 0                     16                        40 calls ran 3 s / 0
budget + propagation           360               0                40 (at ~770 ms)        7                          0 / 40
```

Without deadlines, the 40 slow calls made 40 users wait the full second and get nothing; A held each request for 3 s and B ran 40 × 3 s of work whose result A delivered to closed sockets. With a budget and propagation, the same 40 users got a clear `504` before their own timeout (they can retry or show an error), A's peak concurrency **halved** (7 vs 16), and B **cancelled** the 40 slow calls instead of finishing them. Less work, faster failure, the same successes.

**The bug I wrote on the first try.** B answered its own deadline with `503` and an error body; A did `await r.json()` and wrapped the result as a quote, so the clients got **200 with an error inside** (400 "successes"). A downstream error must be checked (`if (!r.ok) throw …`) and mapped to your own status: `504 UPSTREAM_TIMEOUT` when the dependency ran out of time, `502` when it answered garbage. `fetch` does not reject on HTTP errors.

What cancellation can and cannot stop:

| Work | How to stop it |
| ---- | -------------- |
| `fetch` / undici | `{ signal }` |
| timers | `setTimeout` from `node:timers/promises` with `{ signal }` |
| your own loops and batches | check `signal.aborted` / `signal.throwIfAborted()` between steps |
| PostgreSQL queries | the query keeps running in the database unless the **server** stops it: `SET LOCAL statement_timeout` in the transaction (Day 41, Day 67), or a role default. `pg`'s `query_timeout` only stops Node from waiting; Prisma's interactive transactions take `{ timeout, maxWait }` (`> Verify:` whether your driver or ORM version accepts an `AbortSignal` per query) |
| Redis | a command timeout on the client (`ioredis`: `commandTimeout`) |
| streams | `pipeline(source, …, res)` destroys the source when `res` closes (Day 10, Day 97) |
| CPU work | it cannot be interrupted; chunk it (`setImmediate`) and check the signal between chunks, or run it in a worker you can terminate (Day 94) |

> Node 26.1 adds a built-in `req.signal` to `http.IncomingMessage` (aborted when the socket closes), according to the `@types/node` 26 documentation; Node 22 does not have it (checked: `'signal' in req` is `false` on 22.20). Stockroom's Day 67 middleware defines its own `req.signal`; if you move to Node 26 types, the declarations collide (a `readonly` property), so rename yours or adopt the built-in and combine it with your timeout. `> Verify:` the Node version in which it landed.

### Express 4 and 5

In **Express 5** an `async` handler whose awaited `fetch` rejects with an `AbortError` forwards the error to the error middleware, which must check `res.headersSent` (the deadline middleware may already have answered). In **Express 4** the same rejection is an unhandled promise rejection and the request hangs unless you wrap the handler (Day 24), which is the worst possible outcome under overload: a stuck request holds a connection forever.

## Code (20 min)

Install: `npm i express` and `npm i -D typescript @types/node @types/express`. Everything type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`) and runs with `node file.ts` (Node 22.18+) or `npx tsx file.ts`.

### A pool with a bounded wait and cancellation

```ts
// pool.ts: a fixed number of slots (think: database connections) with a FIFO wait queue.
// A waiter can give up: when its AbortSignal fires, or when it has waited maxWaitMs.
export class PoolTimeoutError extends Error {
  constructor(waitedMs: number) { super(`waited ${waitedMs} ms for a pool slot`); this.name = 'PoolTimeoutError'; }
}

interface Waiter { resolve: (release: () => void) => void; reject: (err: unknown) => void; cleanup: () => void }

export class Pool {
  private free: number;
  private readonly queue: Waiter[] = [];
  constructor(size: number) { this.free = size; }

  get waiting(): number { return this.queue.length; }

  acquire(opts: { signal?: AbortSignal; maxWaitMs?: number } = {}): Promise<() => void> {
    const { signal, maxWaitMs } = opts;
    if (signal?.aborted) return Promise.reject(signal.reason);
    if (this.free > 0) { this.free--; return Promise.resolve(this.releaser()); }
    return new Promise((resolve, reject) => {
      const started = Date.now();
      const remove = () => { const i = this.queue.indexOf(w); if (i >= 0) this.queue.splice(i, 1); };
      const onAbort = () => { remove(); w.cleanup(); reject(signal!.reason); };
      const timer = maxWaitMs === undefined ? undefined
        : setTimeout(() => { remove(); w.cleanup(); reject(new PoolTimeoutError(Date.now() - started)); }, maxWaitMs);
      const w: Waiter = {
        resolve, reject,
        cleanup: () => { clearTimeout(timer); signal?.removeEventListener('abort', onAbort); },
      };
      signal?.addEventListener('abort', onAbort, { once: true });
      this.queue.push(w);
    });
  }

  private releaser(): () => void {
    let released = false;
    return () => {
      if (released) return;
      released = true;
      const next = this.queue.shift();
      if (next) { next.cleanup(); next.resolve(this.releaser()); } else this.free++;
    };
  }
}
```

### Shedding by concurrency and by event-loop lag

```ts
// shed.ts: admission control by concurrency. Above maxInFlight requests inside the server, answer 503 at once.
import type { RequestHandler } from 'express';

export function shedByConcurrency(opts: { maxInFlight: number; retryAfterSeconds: number; onShed?: () => void }): RequestHandler {
  let inFlight = 0;
  return (_req, res, next) => {
    if (inFlight >= opts.maxInFlight) {
      opts.onShed?.();
      res.set('Retry-After', String(opts.retryAfterSeconds))
        .status(503)
        .json({ error: { code: 'OVERLOADED', message: 'Server is overloaded, retry later', details: null } });
      return;
    }
    inFlight++;
    let counted = true;
    res.on('close', () => { if (counted) { counted = false; inFlight--; } });   // 'close' fires after finish AND on abort
    next();
  };
}
```

```ts
// lag-shed.ts: shed when the event loop is late. A timer that should fire every 10 ms measures how late it is;
// above maxLagMs, new requests get 503 until the loop catches up. Works for CPU-bound overload, where requests
// never pile up inside the app (they wait in socket buffers) and a concurrency counter stays at 1.
import type { RequestHandler } from 'express';

export function shedByEventLoopLag(opts: { maxLagMs: number; retryAfterSeconds: number; onShed?: () => void }): RequestHandler {
  let lagMs = 0;
  let expected = performance.now() + 10;
  setInterval(() => {
    const now = performance.now();
    lagMs = Math.max(0, now - expected);
    expected = now + 10;
  }, 10).unref();
  return (_req, res, next) => {
    if (lagMs > opts.maxLagMs) {
      opts.onShed?.();
      res.set('Retry-After', String(opts.retryAfterSeconds)).status(503)
        .json({ error: { code: 'OVERLOADED', message: 'Server is overloaded, retry later', details: null } });
      return;
    }
    next();
  };
}
```

The counter is decremented on `'close'`, which a `ServerResponse` emits both after a normal finish and when the connection is destroyed; decrementing on `'finish'` only would leak a slot for every client that hung up, and the limiter would slowly shut the server down.

### A per-request budget that propagates

```ts
// deadline.ts: one AbortSignal per request that fires when the client goes away or the time budget runs out.
// The budget is the smaller of our own limit and what the caller says is left (X-Request-Timeout-Ms), minus a margin.
import type { RequestHandler } from 'express';

declare global {
  namespace Express {
    interface Request { deadlineSignal: AbortSignal; deadlineAt: number }
  }
}

export function deadline(opts: { budgetMs: number; marginMs?: number }): RequestHandler {
  const margin = opts.marginMs ?? 20;
  return (req, res, next) => {
    const offered = Number(req.get('x-request-timeout-ms'));
    const budget = Number.isFinite(offered) && offered > 0 ? Math.min(opts.budgetMs, offered - margin) : opts.budgetMs;
    if (budget <= 0) {                                   // already out of time: do not start the work
      res.status(503).json({ error: { code: 'REQUEST_TIMEOUT', message: 'No time budget left', details: null } });
      return;
    }
    const clientGone = new AbortController();
    res.on('close', () => { if (!res.writableFinished) clientGone.abort(new Error('client closed the connection')); });
    req.deadlineSignal = AbortSignal.any([clientGone.signal, AbortSignal.timeout(budget)]);
    req.deadlineAt = Date.now() + budget;
    req.deadlineSignal.addEventListener('abort', () => {
      if (!res.headersSent && !res.destroyed) {
        res.status(503).json({ error: { code: 'REQUEST_TIMEOUT', message: `No response within ${budget} ms`, details: null } });
      }
    }, { once: true });
    next();
  };
}

/** Time left for a downstream call, keeping a margin to answer our own caller. */
export function remainingMs(req: { deadlineAt: number }, marginMs = 20): number {
  return Math.max(0, req.deadlineAt - Date.now() - marginMs);
}
```

The property is called `deadlineSignal` here so that the file also compiles against `@types/node` 26, whose `IncomingMessage` has a read-only `signal`.

### The overloaded server

```ts
// server.ts: an API whose capacity is a pool of 10 "database connections", each request holding one for HOLD_MS (100 ms)
// (capacity about 10 / 0.1 s = 100 requests per second). MODE chooses the overload behaviour:
//   none    unbounded queue in front of the pool, work continues after the client is gone
//   cancel  unbounded queue, but a request whose client disconnected leaves the queue / stops its work
//   limit   cancel + a concurrency limit: more than MAX_INFLIGHT requests in the server -> 503 + Retry-After
//   queue   cancel + a queue-time limit: a request that waited more than MAX_WAIT_MS for the pool -> 503
import express from 'express';
import { setTimeout as sleep } from 'node:timers/promises';
import { Pool, PoolTimeoutError } from './pool.ts';
import { deadline } from './deadline.ts';
import { shedByConcurrency } from './shed.ts';

const MODE = process.env.MODE ?? 'none';
const PORT = Number(process.env.PORT ?? 3200);
const MAX_INFLIGHT = Number(process.env.MAX_INFLIGHT ?? 50);
const MAX_WAIT_MS = Number(process.env.MAX_WAIT_MS ?? 300);
const HOLD_MS = Number(process.env.HOLD_MS ?? 100);
const pool = new Pool(10);
const stats = { ok: 0, wasted: 0, cancelled: 0, shed: 0, queueTimeout: 0, maxWaiting: 0 };

const app = express();
app.get('/stats', (_req, res) => { res.json({ ...stats, waiting: pool.waiting }); });
if (MODE === 'limit') app.use(shedByConcurrency({ maxInFlight: MAX_INFLIGHT, retryAfterSeconds: 1, onShed: () => stats.shed++ }));
if (MODE !== 'none') app.use(deadline({ budgetMs: 5_000 }));    // gives every request req.deadlineSignal: aborted on client close or budget

app.get('/work', async (req, res) => {
  const signal = MODE === 'none' ? undefined : req.deadlineSignal;
  let release: () => void;
  try {
    release = await pool.acquire({ signal, maxWaitMs: MODE === 'queue' ? MAX_WAIT_MS : undefined });
  } catch (err) {
    if (err instanceof PoolTimeoutError) {
      stats.queueTimeout++;
      res.set('Retry-After', '1').status(503).json({ error: { code: 'OVERLOADED', message: 'Try again later', details: null } });
      return;
    }
    stats.cancelled++;                          // the client left while we were queued: nothing to do
    return;
  }
  stats.maxWaiting = Math.max(stats.maxWaiting, pool.waiting);
  try {
    await sleep(HOLD_MS, undefined, { signal });  // the "query"; an aborted signal stops it
  } catch {
    stats.cancelled++;
    return;
  } finally {
    release();
  }
  if (res.destroyed || req.socket.destroyed) { stats.wasted++; return; }   // finished for nobody
  stats.ok++;
  res.json({ ok: true });
});

app.use((err: Error, _req: express.Request, res: express.Response, _next: express.NextFunction) => {
  if (!res.headersSent) res.status(500).json({ error: { code: 'INTERNAL', message: err.message, details: null } });
});

app.listen(PORT, (err) => {
  if (err) throw err;
  console.log(`ready mode=${MODE}`);
});
```

### An open-loop generator

A closed-loop tool (autocannon's default, Day 92) waits for each response before sending the next request, so it slows down when the server does and **can never show congestion collapse**. Real users arrive regardless:

```js
// gen.mjs: OPEN-loop load. New requests arrive at RATE per second whether or not earlier ones finished.
// Each client gives up after CLIENT_TIMEOUT_MS. RETRY=none | immediate | honour (Retry-After x random(0.5..1.5))
const URL_ = process.env.URL ?? 'http://127.0.0.1:3200/work';
const RATE = Number(process.env.RATE ?? 180);
const SECONDS = Number(process.env.SECONDS ?? 15);
const CLIENT_TIMEOUT_MS = Number(process.env.CLIENT_TIMEOUT_MS ?? 1000);
const RETRY = process.env.RETRY ?? 'none';

const r = { sent: 0, attempts: 0, ok: 0, okLat: [], s503: 0, timeouts: 0, other: 0, gaveUp: 0, perSecondOk: [] };
const sleep = (ms) => new Promise((res) => setTimeout(res, ms));

async function attempt() {
  r.attempts++;
  const t0 = performance.now();
  try {
    const res = await fetch(URL_, { signal: AbortSignal.timeout(CLIENT_TIMEOUT_MS) });
    await res.arrayBuffer();
    if (res.status === 200) return { kind: 'ok', ms: performance.now() - t0 };
    if (res.status === 503) return { kind: '503', retryAfter: Number(res.headers.get('retry-after') ?? 1) };
    return { kind: 'other' };
  } catch (e) {
    return { kind: e.name === 'TimeoutError' ? 'timeout' : 'other' };
  }
}

async function user(startedAt) {
  r.sent++;
  for (let i = 0; i < 3; i++) {
    const a = await attempt();
    if (a.kind === 'ok') {
      r.ok++; r.okLat.push(a.ms);
      const sec = Math.floor((performance.now() - startedAt) / 1000);
      r.perSecondOk[sec] = (r.perSecondOk[sec] ?? 0) + 1;
      return;
    }
    if (a.kind === '503') r.s503++; else if (a.kind === 'timeout') r.timeouts++; else r.other++;
    if (RETRY === 'none' || i === 2) break;
    if (RETRY === 'honour') await sleep(1000 * (a.retryAfter ?? 1) * (0.5 + Math.random()));
  }
  r.gaveUp++;
}

const start = performance.now();
const users = [];
const tickMs = 10;
for (let t = 0; t < SECONDS * 1000; t += tickMs) {
  const due = Math.round(((t + tickMs) * RATE) / 1000) - Math.round((t * RATE) / 1000);
  for (let i = 0; i < due; i++) users.push(user(start));
  const wait = start + t + tickMs - performance.now();
  if (wait > 0) await sleep(wait);
}
await Promise.all(users);
r.okLat.sort((a, b) => a - b);
const q = (p) => (r.okLat.length ? Math.round(r.okLat[Math.min(r.okLat.length - 1, Math.floor(r.okLat.length * p))]) : '-');
const stats = await fetch(URL_.replace('/work', '/stats')).then((x) => x.json()).catch(() => ({}));
console.log(JSON.stringify({
  users: r.sent, attempts: r.attempts, ok: r.ok, goodputPerSec: Math.round(r.ok / SECONDS), p50: q(0.5), p99: q(0.99),
  s503: r.s503, timeouts: r.timeouts, other: r.other, gaveUp: r.gaveUp, okPerSecond: r.perSecondOk.join(','), server: stats,
}));
```

```bash
MODE=none node server.ts &          # then, in another terminal:
RATE=180 SECONDS=15 node gen.mjs    # okPerSecond "80,90" then nothing; server.wasted ~1,350, server.waiting ~1,170
# stop the server, then
MODE=limit node server.ts &
RATE=180 SECONDS=15 node gen.mjs    # goodputPerSec ~95, s503 ~1,280, timeouts 0, p99 ~550 ms
```

Expected output (abridged from my runs):

```text
mode=none   {"users":2700,"ok":170,"goodputPerSec":11,"p99":1003,"s503":0,"timeouts":2530,"okPerSecond":"80,90","server":{"ok":170,"wasted":1350,"waiting":1170}}
mode=limit  {"users":2700,"ok":1420,"goodputPerSec":95,"p99":551,"s503":1280,"timeouts":0,"okPerSecond":"80,99,90,91,90,90,90,100,90,90,90,93,97,90,90,50","server":{"shed":1280}}
```

**A trap of running this on one machine.** Every client that gives up destroys its connection, and each closed connection keeps a local port in `TIME_WAIT` for a while. My first version ran 10,000 users per experiment and the third experiment in a row failed with connection errors: the machine had run out of ephemeral ports (13,977 in its dynamic range, about 4,000 in `TIME_WAIT` after one run). The experiments above are sized to about 2,700 users per run for that reason. A real load test runs the generator on other machines, and a production proxy that opens a new upstream connection per request can hit the same wall (Day 99: keep-alive to upstreams).

### Two services and a propagated deadline

```ts
// svc-b.ts: a downstream service. 10 % of calls are slow (3 s). It honours the caller's deadline and disconnects.
import express from 'express';
import { setTimeout as sleep } from 'node:timers/promises';
import { deadline } from './deadline.ts';

const stats = { done: 0, wastedDone: 0, cancelled: 0, maxInFlight: 0 };
let inFlight = 0;
let n = 0;
const app = express();
app.get('/stats', (_req, res) => { res.json(stats); });
app.use(deadline({ budgetMs: 10_000 }));
app.get('/price', async (req, res) => {
  const ms = ++n % 10 === 0 ? 3000 : 50;
  inFlight++; stats.maxInFlight = Math.max(stats.maxInFlight, inFlight);
  try {
    await sleep(ms, undefined, { signal: process.env.HONOUR === '0' ? undefined : req.deadlineSignal });
    if (res.destroyed) { stats.wastedDone++; return; }
    stats.done++;
    res.json({ priceMinor: 1999, tookMs: ms });
  } catch {
    stats.cancelled++;                          // the caller's deadline passed or it hung up: stop
  } finally { inFlight--; }
});
app.listen(3301, (err) => { if (err) throw err; console.log('ready b'); });
```

```ts
// svc-a.ts: the edge service. MODE=naive calls B with no timeout; MODE=propagate gives each request an 800 ms
// budget, passes the remaining time to B in X-Request-Timeout-Ms and aborts the call when the budget runs out.
import express from 'express';
import { deadline, remainingMs } from './deadline.ts';

const MODE = process.env.MODE ?? 'naive';
const stats = { ok: 0, s504: 0, maxInFlight: 0, wastedDone: 0 };
let inFlight = 0;
const app = express();
app.get('/stats', (_req, res) => { res.json(stats); });
if (MODE === 'propagate') app.use(deadline({ budgetMs: 800 }));

app.get('/quote', async (req, res) => {
  inFlight++; stats.maxInFlight = Math.max(stats.maxInFlight, inFlight);
  try {
    const init: RequestInit = MODE === 'propagate'
      ? { signal: req.deadlineSignal, headers: { 'x-request-timeout-ms': String(remainingMs(req)) } }
      : {};
    const r = await fetch('http://127.0.0.1:3301/price', init);
    if (!r.ok) throw new Error(`pricing answered ${r.status}`);   // a 503/504 body is not a price
    const body = await r.json();
    if (res.destroyed) { stats.wastedDone++; return; }
    stats.ok++;
    res.json({ quote: body });
  } catch {
    if (!res.headersSent && !res.destroyed) res.status(504).json({ error: { code: 'UPSTREAM_TIMEOUT', message: 'pricing did not answer in time', details: null } });
    if (res.statusCode === 504) stats.s504++;
  } finally { inFlight--; }
});
app.listen(3300, (err) => { if (err) throw err; console.log(`ready a mode=${MODE}`); });
```

Run B (`HONOUR=0 node svc-b.ts` for the naive case), then A (`MODE=naive` or `MODE=propagate node svc-a.ts`), then send 40 requests per second for 10 seconds with a 1 s client timeout (the same open-loop loop as `gen.mjs`, pointed at `http://127.0.0.1:3300/quote`, 400 requests). Expected, from my runs:

```text
mode=naive       clients {"ok":360,"s504":0,"timeout":40}               | A {"ok":360,"maxInFlight":16,"wastedDone":40} | B {"done":400,"cancelled":0,"maxInFlight":16}
mode=propagate   clients {"ok":360,"s504":40,"timeout":0} 504 at ~770 ms | A {"ok":360,"s504":40,"maxInFlight":7}        | B {"done":360,"cancelled":40,"maxInFlight":6}
curl -s -i localhost:3300/quote -H 'X-Request-Timeout-Ms: 10'   ->   HTTP/1.1 503 ... {"error":{"code":"REQUEST_TIMEOUT","message":"No time budget left","details":null}}
```

## Build (20 min)

**Goal:** Stockroom refuses excess load early and cheaply, never sheds its probes, gives every request a budget that reaches the database and outbound calls, and you can show the before/after goodput at twice its capacity.

**Steps**

1. **Config.** Add `SHED_MAX_INFLIGHT` (default 200), `SHED_MAX_INFLIGHT_BEST_EFFORT` (default 20), `SHED_MAX_LAG_MS` (default 70) and `REQUEST_BUDGET_MS` (default 3000) to `src/config/env.ts` and `.env.example` (Zod, Day 33).
2. **`src/middlewares/load-shed.ts`.** One middleware combining the two signals: a concurrency limit and an event-loop lag limit (reuse the Day 93 `monitorEventLoopDelay` histogram, reset every second, or the drifting timer above). Exempt `/health/*` and `/metrics`. Treat `GET /v1/reports/*` and `GET /v1/products?q=` (search) as **best-effort** with the lower limit. Answer `503`, code `OVERLOADED`, `Retry-After` of 1, 2 or 3 at random, and increment `http_requests_shed_total{reason,route_class}` (Day 81). Mount it **first**, right after the request id.
3. **Extend the Day 67 `deadline`.** Honour `X-Request-Timeout-Ms` (budget = min(`REQUEST_BUDGET_MS`, header − 20)); answer `503 REQUEST_TIMEOUT` without starting work when the budget is already gone; set `req.deadlineAt`; export `remainingMs(req)`. Apply it globally after the shedder (the CSV export keeps its own longer deadline).
4. **Make the budget reach the work.**
   - In the place-order transaction, `SET LOCAL statement_timeout` to `min(remainingMs(req), 2000)` milliseconds as the first statement (Prisma: `$executeRawUnsafe` with a validated integer inside the interactive transaction, and `$transaction(fn, { timeout })` with the same budget).
   - Every outbound `fetch` (the payment provider client, Day 125 later) takes `signal: req.signal` and sends `X-Request-Timeout-Ms: remainingMs(req)`; a non-2xx answer is an error, a timeout becomes `504 UPSTREAM_TIMEOUT`.
   - The streamed CSV export already stops on client disconnect through `pipeline` (Day 97); check it.
5. **The overload test.** Copy `gen.mjs` to `scripts/overload.mjs` (auth header from `TOKEN`). Measure Stockroom's capacity on `GET /v1/orders` (closed loop, Day 92), then run the open-loop generator at **2×** that rate for 15 s with a 1 s client timeout, with the shedder disabled (`SHED_MAX_INFLIGHT=100000 SHED_MAX_LAG_MS=100000`) and enabled. Record goodput, p99 of served requests, `503`s, client timeouts and the shed counter in `docs/perf/overload.md`, plus a second run where the generator retries immediately.
6. **Probe check.** During the enabled run, `curl` `/health/live` and `/health/ready` in a loop: always `200`.

**Acceptance criteria**

```bash
curl -s -i localhost:3000/v1/products -H "Authorization: Bearer $TOKEN" -H 'X-Request-Timeout-Ms: 10' | head -1                     # HTTP/1.1 503 (REQUEST_TIMEOUT), returned at once
curl -s localhost:3000/v1/products -H "Authorization: Bearer $TOKEN" -H 'X-Request-Timeout-Ms: 10' | jq -r .error.code              # REQUEST_TIMEOUT
RATE=<2x capacity> SECONDS=15 TOKEN=$TOKEN node scripts/overload.mjs | jq '{goodputPerSec, p99, s503, timeouts}'                      # goodput near capacity, timeouts near 0, s503 > 0
curl -si localhost:3000/v1/orders -H "Authorization: Bearer $TOKEN" | grep -i '^retry-after'                                        # during the overload run: present on 503 responses (1-3)
for i in $(seq 1 20); do curl -s -o /dev/null -w '%{http_code} ' localhost:3000/health/live; sleep 0.2; done                         # all 200 during the overload run
curl -s localhost:9464/metrics | grep http_requests_shed_total                                                                      # non-zero after the run, by reason
grep -c -i goodput docs/perf/overload.md                                                                                            # at least 1
```

<details>
<summary>Solution notes</summary>

**`load-shed.ts`**, the shape (names follow your Day 81 metrics module):

```ts
import type { RequestHandler } from 'express';
import { monitorEventLoopDelay } from 'node:perf_hooks';
import { config } from '../config/env.js';
import { shedCounter } from '../lib/metrics.js';

const EXEMPT = /^\/(health\/|metrics$)/;
const BEST_EFFORT = (path: string, query: Record<string, unknown>) => path.startsWith('/v1/reports/') || (path === '/v1/products' && 'q' in query);

export function loadShed(): RequestHandler {
  const h = monitorEventLoopDelay({ resolution: 10 });
  h.enable();
  let lagMs = 0;
  setInterval(() => { lagMs = h.percentile(99) / 1e6; h.reset(); }, 1000).unref();   // p99 delay of the last second, ns -> ms
  let inFlight = 0;
  return (req, res, next) => {
    if (EXEMPT.test(req.path)) return next();
    const bestEffort = BEST_EFFORT(req.path, req.query);
    const limit = bestEffort ? config.SHED_MAX_INFLIGHT_BEST_EFFORT : config.SHED_MAX_INFLIGHT;
    const reason = lagMs > config.SHED_MAX_LAG_MS ? 'loop_lag' : inFlight >= limit ? 'concurrency' : null;
    if (reason) {
      shedCounter.inc({ reason, route_class: bestEffort ? 'best_effort' : 'normal' });
      res.set('Retry-After', String(1 + Math.floor(Math.random() * 3)))
        .status(503)
        .json({ error: { code: 'OVERLOADED', message: 'Server is overloaded, retry later', details: null } });
      return;
    }
    inFlight++;
    let counted = true;
    res.on('close', () => { if (counted) { counted = false; inFlight--; } });
    next();
  };
}
```

- With a one-second p99 window the lag signal reacts within a second and also **recovers** within a second; the drifting-timer version in today's Code reacts within 10 ms. The histogram's p99 includes the sampling interval on some platforms (Day 93 measured an idle mean of about 11.5 ms with `resolution: 10` on Windows), so set the threshold well above it.
- `req.query` is read once here; in Express 5 it is a getter that re-parses (Day 103).
- A single global in-flight counter is shared by both classes; best-effort requests are refused at the lower number, so under pressure they go first and critical routes keep the remaining room.
- **Choosing the numbers.** Little's law (Day 92): in-flight ≈ throughput × latency. If Stockroom serves 400 req/s at 50 ms when healthy, about 20 requests are in flight; a limit of 10× that (200) never fires in normal operation and caps the queue at about half a second of work at capacity. Check it against the measured knee, not a guess.

**Prisma and the budget:**

```ts
const budget = Math.min(remainingMs(req), 2000);
if (budget <= 0) throw new AppError(503, 'REQUEST_TIMEOUT', 'No time budget left');
await prisma.$transaction(async (tx) => {
  await tx.$executeRawUnsafe(`SET LOCAL statement_timeout = ${Math.floor(budget)}`);   // an integer we computed, never user input
  // ... the order queries
}, { timeout: budget, maxWait: Math.min(500, budget) });
```

A query cancelled by `statement_timeout` raises a PostgreSQL error (`57014`, query_canceled) that Prisma surfaces as an unknown request error; map it to `503 REQUEST_TIMEOUT` in the error handler. `> Verify:` the error class and code Prisma gives you on your version.

**Expected results.** Without the shedder at 2× capacity you should see the collapse of today's first table (goodput falling to a fraction within a few seconds, timeouts dominating); with it, goodput near capacity, `503`s for the excess and no timeouts. If the enabled run still times out, the queue is somewhere the shedder cannot see: the Prisma pool's own wait queue (lower `pool_timeout`, Day 100), the listen backlog (CPU-bound: the lag signal should fire), or a proxy in front with its own queue.

**`.env.example` additions:**

```bash
SHED_MAX_INFLIGHT=200
SHED_MAX_INFLIGHT_BEST_EFFORT=20
SHED_MAX_LAG_MS=70
REQUEST_BUDGET_MS=3000
```

</details>

## Pitfalls

- **Judging health by latency or CPU alone.** A collapsed server is 100 % busy with a modest p99 for the few it serves; measure **goodput** (responses delivered before the client gave up) and client-side timeouts.
- **Unbounded queues anywhere**: in front of the pool, in a semaphore, in the proxy, in an in-process job queue. Every queue needs a maximum length or a maximum wait.
- **Believing cancellation alone fixes overload.** It stops waste; with a FIFO queue at sustained overload, goodput stays at zero. Refuse early.
- **A concurrency limiter in front of CPU-bound work**: it never fires. Use event-loop lag or utilisation.
- **Decrementing the in-flight counter on `'finish'`** instead of `'close'`: aborted requests leak slots until the limiter refuses everything.
- **Shedding health probes or metrics**, or failing readiness under load: restarts and traffic shifts turn overload into an outage.
- **`500` or `429` for overload.** `500` says "bug" (and some clients never retry it, others always do); `429` blames the client. Use `503` + `Retry-After`, with jitter.
- **Shedding after expensive work** (authentication with a database lookup, body parsing): the refusal must cost microseconds.
- **Timeouts that do not nest** (an inner timeout longer than the outer one), or that cancel the wait but not the work (a query still running in PostgreSQL).
- **Not checking `r.ok` after `fetch`**: a downstream `503`/`504` with a JSON error body becomes a "successful" response.
- **Retries at every layer**, immediate and without jitter: the multiplication happens exactly when the system is weakest.
- **Closed-loop load tests for overload questions**: the generator slows down with the server and hides the collapse.
- **One machine generating a high rate of aborted requests**: ephemeral ports run out and the test measures the operating system.

## Interview corner

**1. [J] What is the difference between `429` and `503`, and what is `Retry-After` for?**
`429 Too Many Requests` means *this client* exceeded its limit; the cause is the client's behaviour. `503 Service Unavailable` means the *server* cannot handle the request now (overload, maintenance); any client would get it. `Retry-After` tells the client when to try again, in seconds or as an HTTP date, so well-behaved clients back off instead of retrying immediately.
*Follow-up: why add jitter to `Retry-After`?* If thousands of clients are refused in the same second and all told "retry in 1 s", they all come back in the same second. Random values (1–3 s) spread them out.

**2. [J] What is load shedding?**
Deliberately refusing some requests, quickly and cheaply, when the server is beyond its capacity, so that the requests it accepts are served in time. Without it, an overloaded server queues everything, latency grows past the clients' timeouts, and it ends up doing work for clients who already left.
*Follow-up: where in an Express app does the shedder go?* First, right after the request id, before logging bodies, authentication or parsing; health probes and metrics are exempt.

**3. [M] Your service is at 100 % CPU and its p99 looks fine, but users report timeouts. What is happening?**
Probably congestion collapse: the server is busy finishing requests whose clients have already given up, and the few responses that arrive in time have a normal-looking latency. Goodput, not throughput, is low. Check client-side timeout rates and the gap between requests started and responses delivered in time, and look for unbounded queues (pool waits, in-process queues). In my test at 2× capacity the server completed 1,350 requests for nobody in 15 s and served 11 per second out of a capacity of 90.
*Follow-up: and the fix?* Bound the queues and refuse the excess early with `503`; cancel work whose client left; then add capacity.

**4. [M] Why is a concurrency limit not enough for a CPU-bound Node service?**
Synchronous work runs one request at a time on the event loop, so the number of requests "inside" the app is never above one; the backlog accumulates in socket buffers and the kernel's listen queue, which the app cannot count. In my test the concurrency limiter never fired and the OS started refusing connections; shedding on event-loop lag served 97 per second with a p99 of 91 ms instead of 75 per second with timeouts. Use lag or event-loop utilisation for CPU, concurrency or queue time for I/O.
*Follow-up: why didn't the handler notice that clients had gone?* Node learns of a closed socket only when the loop polls it, and a loop busy with CPU work does not poll; the "is the client still there?" check said yes every time.

**5. [M] What is deadline propagation and how would you implement it over HTTP?**
Each request has a total time budget from the original caller; every hop passes the **remaining** time to the next, so downstream services stop when the caller would stop waiting. Over HTTP: read a header with the remaining milliseconds, take the minimum with your own limit minus a margin, create one `AbortSignal` (`AbortSignal.any` of the timeout and a client-disconnect controller), pass it to every `fetch` along with the new remaining value, set the database `statement_timeout` from it. gRPC does this natively with `grpc-timeout`. In my test it halved peak concurrency in the calling service and cancelled the slow downstream calls instead of finishing them for nobody.
*Follow-up: why remaining time and not an absolute deadline timestamp?* An absolute time compares clocks across machines; a duration only needs each machine's own monotonic clock (minus the network time, which the margin covers).

**6. [S] Design overload protection for an order API with three dependencies (PostgreSQL, a payment provider, Redis).**
At the edge: an event-loop-lag shedder and a global concurrency limit, both returning `503` + jittered `Retry-After`, with priority classes (checkout and payment webhooks highest, search and reports lowest) and probes exempt. Per dependency: a bounded pool with a maximum wait (PostgreSQL), a concurrency cap and timeout plus a circuit breaker (payment provider, Day 125), a command timeout and a fallback (Redis, treat as optional for caches). A request budget propagated to all three, with statement timeouts in the database. Retries at one layer only, with backoff, jitter, idempotency keys for payments and a retry budget. Observability: goodput, shed rate by reason and class, queue waits, dependency timeouts; shedding that lasts pages someone and triggers scaling.
*Follow-up: what do you never do during overload?* Fail liveness or readiness because of load, retry immediately at several layers, or let queued work run after its client is gone.

**7. [S] How do you choose the concurrency limit, and what are adaptive limits?**
From Little's law: healthy in-flight ≈ throughput × healthy latency; set the limit above that (so it never fires normally) but low enough that the queue it allows is a fraction of the clients' timeout. Then validate with an open-loop test at 1.5–2× capacity. A fixed number goes stale when the code, the hardware or the dependency changes; adaptive limiters adjust the limit continuously from observed latency (increase while latency stays near its minimum, decrease when it rises, like TCP congestion control: AIMD or Vegas/gradient algorithms, as in Netflix's concurrency-limits). They need careful tuning and good metrics; start fixed and observed.
*Follow-up: queue time or in-flight count?* Queue time bounds what users feel (the wait) directly and adapts to the work's duration; a count is simpler and works where you do not own the queue. Use queue time where you have an explicit queue (pool, semaphore).

**8. [S] FIFO or LIFO for a request queue under overload?**
Under sustained overload FIFO serves the oldest request first, which is the one most likely to have been abandoned; the wait converges to the client timeout and goodput falls to zero, as my cancel-only run showed. LIFO (or "adaptive LIFO": FIFO normally, LIFO when the queue is long) serves the newest requests, whose clients are still waiting, at the cost of fairness: old requests starve and time out. Combined with a bounded queue time (CoDel-style: drop requests that waited longer than a target), it keeps latency low for those served. It is a deliberate trade of fairness for goodput.
*Follow-up: where is this used?* `> Verify:` Facebook described adaptive LIFO with CoDel for its request queues; the idea is general, and any bounded queue you write (a semaphore, a job queue) can apply it.

## In a real codebase

This repository's HTTP pipeline in [src/app.ts](../../../../src/app.ts) has no shedder and no per-request deadline: it is an internal analytics API behind a gateway, and its protection against overload is in the read path. [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) provides `yielder()`: a loop that can run longer than about 50 ms awaits it on every iteration, and it yields through `setImmediate` once the current 20 ms slice (`SLICE_MS`) is used up (CLAUDE.md §6, "Keep the event loop free"): that keeps other requests and the probes moving, the precondition for any lag-based shedder to work at all. The memoized loads in [src/modules/analytics-core/analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) store the load's **promise**, so they share one in-flight computation between concurrent requests for the same key, which removes the most common overload pattern of an analytics API (many users opening the same dashboard after a sync) without refusing anyone. What it does not have is a bound: a burst of *different* expensive requests is queued in full, and a request whose client (or the gateway) gave up keeps computing. If this service were to be hardened, a concurrency limit around the cold analytics loads and a check of the client's disconnect between batches would be the two cheapest steps; that is a suggestion from reading, not something I measured. I read these files and did not run the service.

## Further reading

- Google SRE book, "Handling Overload" and "Addressing Cascading Failures": https://sre.google/sre-book/handling-overload/ and https://sre.google/sre-book/addressing-cascading-failures/
- RFC 9110, HTTP Semantics: `503 Service Unavailable` and the `Retry-After` header: https://www.rfc-editor.org/rfc/rfc9110
- Node.js documentation, `AbortSignal.any()` and `AbortSignal.timeout()`: https://nodejs.org/api/globals.html#class-abortsignal

Next: [Day 105: Review + Lab 13](day-105-review-lab-13.md)
