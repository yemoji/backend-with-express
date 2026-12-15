# Day 122: Delivery semantics: at-most-once, at-least-once, effectively-once; idempotent consumers

**Day 122 · Phase 6: Architecture · Week 18 · Level: Senior**

## Goal

By the end of today you can:

- define at-most-once, at-least-once and exactly-once precisely, explain why exactly-once **delivery** cannot be guaranteed over a network, and what "effectively once" means instead;
- list where duplicates, losses and reordering come from in a producer → broker → consumer pipeline, and which setting or crash causes each;
- build an idempotent consumer with an inbox table claimed in the same transaction as the effect, explain why "check first, then act" fails under concurrency (measured), and handle late, out-of-order duplicates with a version guard.

## Recall (10 min)

1. (Day 121) A RabbitMQ publisher confirm arrived for a message, but no queue ever received it. How, and what prevents it?
2. (Day 116) Why are in-process events emitted with `EventEmitter` either "phantom" or "lost", depending on when you emit them?
3. (Day 91) An order exists in the database but its confirmation job was never created. What happened, and what is the robust fix?

<details>
<summary>Answers</summary>

1. The routing key matched no binding, so the exchange dropped the message, and the broker still confirmed it: a confirm means the broker took responsibility, not that a queue has it. Publish with `mandatory: true` (the broker returns it with `NO_ROUTE`) or give the exchange an alternate exchange.
2. Emitted before the transaction commits, listeners act on a change that may still roll back (phantom). Emitted after the commit, the event lives only in memory, so if the process dies before the listeners run, it is lost. Nothing is persisted or retried.
3. The enqueue after the commit failed, or the process died between the commit and the enqueue (the dual-write problem: the database and Redis cannot commit together). The robust fix is a transactional outbox: write the event in the same transaction and let a relay publish it; until then, a reconciliation query finds orders without confirmations.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows, PostgreSQL 18 in Docker, `pg` 8.23, pool of 20 connections.

### Three guarantees, defined by where you acknowledge

Every consumer has two things to do with a message: **apply its effect** and **tell the source it is done** (an AMQP ack, a Kafka offset commit, an HTTP 200 to a webhook sender). The order of those two steps decides the guarantee, because a crash can happen between them.

```text
at-most-once:   ack ──► crash? ──► process          a crash after the ack loses the message
at-least-once:  process ──► crash? ──► ack          a crash before the ack redelivers it: processed twice
```

| Guarantee | How | A crash between the steps | Use when |
| --------- | --- | ------------------------- | -------- |
| **At most once** | Acknowledge (or auto-ack, or commit the offset) **before** processing; never retry | the message is lost | losing some is acceptable: metrics samples, cache invalidation hints, "typing…" indicators |
| **At least once** | Process, **then** acknowledge; retry until acknowledged | the message is processed again | almost everything: orders, payments, emails, projections |
| **Exactly once** | (delivery) not achievable in general; (effect) at-least-once **plus** idempotent processing | the second processing changes nothing | what everyone actually wants |

### Why exactly-once delivery is impossible

The last step, "I am done", is itself a message over a network. If the consumer sends its ack and the connection drops, the consumer cannot know whether the broker received it, and the broker cannot know whether the consumer finished. One of them has to decide: redeliver (risk a duplicate) or not (risk a loss). This is the **Two Generals problem**: no protocol over an unreliable channel lets two parties be certain they agree. More retries only move the uncertainty to the last message.

So the industry phrase is **effectively once** (or "exactly-once processing"): deliver at least once, and make the **effect** of processing happen once, by making processing idempotent or by deduplicating.

Kafka's "exactly-once semantics" is real but scoped. The idempotent producer gives each producer an id and each record a sequence number per partition, so the broker discards a retried duplicate write. **Transactions** let a consume-transform-produce loop write its output records and its consumer offsets atomically, and consumers with `isolation.level=read_committed` only see committed output. All of that is exactly once **inside Kafka**. The moment your consumer writes to Postgres, calls a payment API or sends an email, you are back to at-least-once plus idempotency. The same holds for RabbitMQ, BullMQ, SQS, Temporal activities and webhook providers: they all deliver at least once.

### Where duplicates, losses and reordering come from

| Source | Effect | Example |
| ------ | ------ | ------- |
| Producer retries after a timeout, though the broker had stored the message | duplicate | publish times out, the confirm was simply slow |
| Relay crashes after publishing, before marking the outbox row | duplicate, often a whole batch | measured on Day 123: 50 duplicates from one crash |
| Consumer crashes after the effect, before the ack | duplicate | Day 121: `redelivered=true` |
| Kafka rebalance while records are in flight | duplicate | a slow consumer loses its partitions; the new owner re-reads from the last commit |
| Webhook provider retries after your 200 was lost | duplicate | Day 69's dedupe table |
| Auto-ack, or offset committed before processing | loss | the crash lands after the ack |
| Non-persistent messages, publish without confirms, unroutable messages | loss | Day 121 |
| At-most-once dead-lettering (quorum queue default) | loss of a dead letter | the DLX target is unavailable |
| Several competing consumers, requeues, several relays | reordering | Day 123: "paid" delivered before "placed" |
| A redelivered old message arriving after a newer one | reordering **and** duplicate | Day 123 after a crash |

The lesson: a consumer must assume **every message may arrive more than once, and later than a newer message about the same entity**.

### Idempotency: four techniques, from cheapest to most general

**1. Naturally idempotent effects.** Some writes already have the same result when repeated:

- `UPDATE orders SET status = 'paid' WHERE id = $1 AND status = 'pending'` (a guarded state transition: the second run updates zero rows);
- an upsert that sets values (`INSERT … ON CONFLICT (id) DO UPDATE SET name = excluded.name`);
- `SET key value` in Redis, not `INCR`;
- `DELETE … WHERE id = $1`.

Increments, appends and "send" operations are **not** idempotent: `points = points + 50`, inserting a ledger row, charging a card, sending an email.

**2. Deduplication with an inbox table.** Record "consumer C has processed message M" in the **same transaction** as the effect:

```sql
CREATE TABLE inbox_messages (
  consumer     text        NOT NULL,          -- each consumer dedupes independently
  message_id   text        NOT NULL,          -- stable id assigned by the PRODUCER
  processed_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (consumer, message_id)
);
```

```text
BEGIN
  INSERT INTO inbox_messages (consumer, message_id) VALUES ($1, $2) ON CONFLICT DO NOTHING
  -- 0 rows inserted?  →  duplicate: ROLLBACK, ack, done
  -- 1 row inserted?   →  apply the effect with the same transaction
COMMIT
ack
```

Three details make it correct:

- **Claim first, then act.** The `INSERT` comes before the effect. Under concurrency, Postgres makes a second transaction inserting the same key **wait** until the first one commits or rolls back. If the first commits, the second gets a conflict (0 rows) and skips. If the first **rolls back** (its effect failed), the second's insert succeeds and it takes over. Measured: B's claim blocked for 312 ms while A held it, then returned `rowCount=1` the instant A rolled back.
- **Same transaction.** If the inbox row and the effect commit separately, a crash between them either records "processed" without the effect (loss) or the effect without the record (duplicate next time).
- **A stable message id from the producer.** The id must be the same on every redelivery and every republish. An id generated when publishing (rather than when the event was created) changes after a relay crash, and dedupe silently stops working. On Day 123 the outbox gets an `event_id uuid` assigned at insert.

**Why "check first, then act" fails** (measured in today's Code): `SELECT` the inbox, and if nothing is there, apply the effect and insert the row. Ten concurrent deliveries of the same message all run their `SELECT` before any of them commits, all see nothing, all apply the effect. Result: 10 applications out of 20 deliveries, instead of 1. `ON CONFLICT DO NOTHING` on the late insert does not help: the effect has already happened. Under READ COMMITTED (Postgres' default, Day 40), a `SELECT` cannot see another transaction's uncommitted insert, so only a **unique constraint** arbitrates between concurrent transactions.

**3. Version guards for reordering.** An inbox stops exact duplicates; it does not stop an **older** event arriving after a newer one (each has a different id, so both are "new"). Carry a per-entity version or sequence in the event (the aggregate's `version` column from Day 115 is perfect), and apply only newer ones:

```sql
INSERT INTO order_view AS v (order_id, status, version) VALUES ($1, $2, $3)
ON CONFLICT (order_id) DO UPDATE SET status = excluded.status, version = excluded.version
WHERE v.version < excluded.version;
```

Measured with `placed v1`, `paid v2`, then a late `placed v1` for one order, and `paid v2` before `placed v1` for another: both ended `paid`, version 2. This only works for **state** (last writer by version wins). For effects that must each happen once (points per payment), use the inbox; for effects that need **all** events in order (a running balance), buffer until the gap is filled or re-read the source.

**4. Idempotency keys for effects outside your database.** A charge or an email cannot join your transaction. Pass a key derived from the message id to the provider (payment providers dedupe by `Idempotency-Key`, Day 34; Day 123's saga relies on it), or record your intent first and make the send conditional on it. Email is the classic case where you accept "very rarely twice" and make it rarer: record `sent_at` after sending, check it before, and use a deterministic job id (Day 85).

### The inbox does not cover what happens after the commit

A consumer that commits its inbox row and then does a second, non-transactional step (enqueue a job, call an API) has a new crash window: after the commit, before the step. On redelivery the inbox says "duplicate" and skips, so the step never happens. Two fixes:

- make the follow-up step idempotent and run it **even for duplicates** (an enqueue with a deterministic `jobId`);
- or move it into the same database transaction as an outbox row (the consumer becomes a producer with its own outbox, Day 123).

### Dedupe windows and retention

The inbox grows forever unless you prune it. Keep rows for longer than the longest time a duplicate can arrive: the broker's redelivery horizon, the relay's retry horizon, a webhook provider's retry period (often days), and any manual replay you might do from a DLQ. Then delete older rows in batches, or partition the table by day and drop partitions. A duplicate arriving after its row was pruned is processed again, so pruning is a business decision, not just housekeeping.

### Acknowledge after commit, and reject with intent

The consumer's last step, in order:

1. effect + inbox row committed (or a duplicate detected);
2. ack;
3. on a **transient** error (database unavailable, timeout): requeue in a way that counts (`reject` with requeue on RabbitMQ 4.3+, Day 121), with a limit, ideally with delay;
4. on a **permanent** error (schema validation failed, an unknown order id that will never exist): dead-letter at once with the reason; retrying cannot fix it.

## Code (20 min)

Twenty deliveries of the same `order.paid` message, ten of them at the same moment, against three consumers. Install: `npm i pg && npm i -D tsx typescript @types/node @types/pg`, Postgres from `setup.md`.

```ts
// d122/inbox-demo.ts: the same message delivered 20 times, 10 of them at the same moment.
// Three consumers: naive (no dedupe), check-then-act (SELECT first), and inbox (INSERT ... ON CONFLICT in the effect's transaction).
import pg from 'pg';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL ?? 'postgresql://stockroom:stockroom@localhost:5433/stockroom', max: 20 });

await pool.query(`
  drop table if exists d122_inbox, d122_loyalty_points;
  create table d122_loyalty_points (customer_id text primary key, points int not null default 0);
  create table d122_inbox (
    consumer     text not null,
    message_id   text not null,
    processed_at timestamptz not null default now(),
    primary key (consumer, message_id)
  );
  insert into d122_loyalty_points values ('alice', 0);
`);

interface Msg { id: string; type: 'order.paid'; customerId: string; totalMinor: number }
const msg: Msg = { id: 'evt-42', type: 'order.paid', customerId: 'alice', totalMinor: 5000 };
const addPoints = 'update d122_loyalty_points set points = points + $2 where customer_id = $1';

async function naive(m: Msg) {
  await pool.query(addPoints, [m.customerId, m.totalMinor / 100]);
}

async function checkThenAct(m: Msg) {
  const c = await pool.connect();
  try {
    await c.query('begin');
    const seen = await c.query('select 1 from d122_inbox where consumer = $1 and message_id = $2', ['loyalty-cta', m.id]);
    if (seen.rowCount === 0) {
      await c.query(addPoints, [m.customerId, m.totalMinor / 100]);
      await c.query('insert into d122_inbox (consumer, message_id) values ($1, $2) on conflict do nothing', ['loyalty-cta', m.id]);
    }
    await c.query('commit');
  } catch (e) { await c.query('rollback'); throw e; } finally { c.release(); }
}

async function withInbox(m: Msg): Promise<'applied' | 'duplicate'> {
  const c = await pool.connect();
  try {
    await c.query('begin');
    const claim = await c.query(
      'insert into d122_inbox (consumer, message_id) values ($1, $2) on conflict do nothing',
      ['loyalty', m.id],
    );
    if (claim.rowCount === 0) { await c.query('rollback'); return 'duplicate'; }   // already processed (or being processed and committed)
    await c.query(addPoints, [m.customerId, m.totalMinor / 100]);
    await c.query('commit');
    return 'applied';
  } catch (e) { await c.query('rollback'); throw e; } finally { c.release(); }
}

async function run(name: string, handler: (m: Msg) => Promise<unknown>) {
  await pool.query("update d122_loyalty_points set points = 0; delete from d122_inbox");
  const results: unknown[] = [];
  results.push(...(await Promise.all(Array.from({ length: 10 }, () => handler(msg)))));   // 10 concurrent duplicates
  for (let i = 0; i < 10; i++) results.push(await handler(msg));                         // 10 sequential redeliveries
  const { rows } = await pool.query('select points from d122_loyalty_points where customer_id = $1', ['alice']);
  const applied = results.filter((r) => r === 'applied').length;
  console.log(`${name.padEnd(15)} points=${rows[0].points} (expected 50)${name === 'inbox' ? ` applied=${applied} duplicates=${results.length - applied}` : ''}`);
}

await run('naive', naive);
await run('check-then-act', checkThenAct);
await run('inbox', withInbox);
await pool.end();
```

Run: `npx tsx d122/inbox-demo.ts`. Output (identical in two runs):

```text
naive           points=1000 (expected 50)
check-then-act  points=500 (expected 50)
inbox           points=50 (expected 50) applied=1 duplicates=19
```

- **naive**: 20 deliveries, 20 effects.
- **check-then-act**: the 10 sequential redeliveries were caught, but all 10 **concurrent** ones passed the `SELECT` before any committed: 10 effects. This is the bug that passes every single-threaded test.
- **inbox**: one effect. The nine concurrent duplicates waited on the primary key and then found the conflict.

And the takeover after a failed first attempt:

```ts
// d122/claim-rollback.ts: a duplicate waits for the first claim; if that transaction rolls back, the duplicate takes over.
import pg from 'pg';
const url = process.env.DATABASE_URL ?? 'postgresql://stockroom:stockroom@localhost:5433/stockroom';
const a = new pg.Client(url), b = new pg.Client(url);
await a.connect(); await b.connect();
await a.query("create table if not exists d122_inbox (consumer text, message_id text, processed_at timestamptz default now(), primary key (consumer, message_id)); delete from d122_inbox");
const t0 = Date.now();
await a.query('begin');
await a.query("insert into d122_inbox (consumer, message_id) values ('loyalty', 'evt-9') on conflict do nothing");
console.log('A claimed evt-9 and is still working...');
await b.query('begin');
const bClaim = b.query("insert into d122_inbox (consumer, message_id) values ('loyalty', 'evt-9') on conflict do nothing");
setTimeout(async () => { await a.query('rollback'); console.log(`A failed and rolled back at ${Date.now() - t0}ms`); }, 300);
const r = await bClaim;
console.log(`B's claim returned after ${Date.now() - t0}ms with rowCount=${r.rowCount} (1 = B now owns the message)`);
await b.query('commit');
await a.end(); await b.end();
```

```text
A claimed evt-9 and is still working...
A failed and rolled back at 312ms
B's claim returned after 312ms with rowCount=1 (1 = B now owns the message)
```

The waiting is also the cost: a duplicate holds a pool connection while the first attempt runs. Keep consumer transactions short, and never call a remote service inside them.

## Build (20 min)

**Goal:** Stockroom's worker consumes `order.placed` from RabbitMQ through an idempotent consumer: an inbox table claimed in the same transaction as the effect, follow-up steps that are safe for duplicates, and a test that redelivers the same message concurrently and sequentially and finds one effect.

**Steps**

1. **Migration** `inbox_messages` (the SQL above) through Prisma (`prisma migrate dev --name inbox_messages`), plus an index on `processed_at` for pruning. Also a `notifications` table owned by a new `notifications` area of the `events` module: `id bigserial`, `order_id uuid not null`, `kind text not null`, `created_at timestamptz default now()`, `unique (order_id, kind)`.
2. **`src/modules/events/inbox.ts`**: `claimMessage(tx, consumer, messageId): Promise<boolean>` using `$executeRaw` with `ON CONFLICT DO NOTHING` and returning `count === 1`.
3. **`src/modules/events/run-consumer.ts`**: a small runner: `runConsumer({ channel, queue, consumer, schema, handle, prefetch })`. For each delivery it parses the JSON and validates it with the Zod `schema` (a failure is **permanent**: `nack(msg, false, false)` with a log line), requires `properties.messageId` (missing is permanent too), calls `handle(event, { messageId, redelivered })`, acks on success, and on an error classifies it: transient errors (`Prisma` connection errors, `TimeoutError`) are `reject(msg, true)`, anything else is logged and dead-lettered. The queue's `x-delivery-limit` (Day 121 topology) bounds transient retries.
4. **The `notifications` handler** for `order.placed`: in `prisma.$transaction`, `claimMessage(tx, 'notifications', messageId)`; if new, insert the `notifications` row. Then, **outside** the transaction and **whether or not it was a duplicate**, enqueue the Day 85 `order-confirmation` job with its deterministic `jobId` (`order-confirmation-<orderId>`). Write in a comment why the enqueue runs for duplicates too.
5. **Worker wiring**: `src/worker.ts` connects to `AMQP_URL` when set, asserts the Day 121 topology, and starts the runner on `notifications` with prefetch 10. On SIGTERM it cancels the consumer (`channel.cancel(consumerTag)`), waits for in-flight handlers, then closes the channel and connection (the Day 80 shutdown order: stop taking work, finish, close).
6. **The redelivery test** `tests/integration/inbox.test.ts` (Testcontainers Postgres from Day 74, no RabbitMQ needed): call the handler with the same message id 5 times concurrently and 5 times sequentially; expect one `notifications` row, one `inbox_messages` row, and the fake queue's `add` called 10 times with the same `jobId`. A second test for the crash window after the commit: the enqueue fails on the first delivery (the transaction has already committed), and the redelivery, which the inbox reports as a duplicate, still enqueues the job.
7. **Retention job**: add a nightly BullMQ repeatable job (Day 86) that deletes `inbox_messages` older than 14 days in batches of 5,000, and write the 14 days and its reason into `docs/architecture/service-map.md`.

**Acceptance criteria**

```bash
npx vitest run tests/integration/inbox.test.ts      # 2 passed
npm run worker &                                     # logs "consuming notifications"
npx tsx experiments/rabbitmq/publish.ts              # confirmed order.placed id=<n>
npx tsx experiments/rabbitmq/publish.ts              # the same outbox row again: a duplicate message
psql "$DATABASE_URL" -c "select count(*) from notifications where order_id = '<that order id>'"     # 1
psql "$DATABASE_URL" -c "select consumer, message_id from inbox_messages order by processed_at desc limit 3"   # one row for that message id
# the worker log shows one "applied" and one "duplicate" line, both acked
```

Then a permanent error: in the management UI (`http://localhost:15673`, exchange `stockroom.events`, "Publish message"), publish routing key `order.placed`, property `message_id=bad-1`, payload `{"not":"an order"}`. The worker logs one "permanent failure: dead-letter" line with no retries, and `rabbitmqctl list_queues name messages` shows `notifications.dlq 1`.

<details>
<summary>Solution</summary>

```ts
// src/modules/events/inbox.ts
import type { Prisma } from '@prisma/client';

/** Claims (consumer, messageId) inside the caller's transaction. true = first time; false = already processed.
 *  A concurrent claim of the same key WAITS until this transaction ends: commit -> the other gets false;
 *  rollback -> the other gets true and processes the message itself. */
export async function claimMessage(tx: Prisma.TransactionClient, consumer: string, messageId: string): Promise<boolean> {
  const count = await tx.$executeRaw`
    INSERT INTO inbox_messages (consumer, message_id) VALUES (${consumer}, ${messageId})
    ON CONFLICT DO NOTHING`;
  return count === 1;
}
```

```ts
// src/modules/events/run-consumer.ts
import type { Channel, ConsumeMessage } from 'amqplib';
import type { z } from 'zod';
import type { Logger } from 'pino';

export class PermanentError extends Error {}

export interface ConsumerOptions<S extends z.ZodTypeAny> {
  channel: Channel; queue: string; consumer: string; schema: S; prefetch: number; log: Logger;
  handle(event: z.infer<S>, meta: { messageId: string; redelivered: boolean }): Promise<'applied' | 'duplicate'>;
  isTransient(err: unknown): boolean;
}

export async function runConsumer<S extends z.ZodTypeAny>(o: ConsumerOptions<S>) {
  await o.channel.prefetch(o.prefetch);
  let inFlight = 0;
  const { consumerTag } = await o.channel.consume(o.queue, async (msg: ConsumeMessage | null) => {
    if (!msg) { o.log.error({ queue: o.queue }, 'consumer cancelled by the broker'); return; }
    inFlight++;
    const messageId = msg.properties.messageId as string | undefined;
    const log = o.log.child({ consumer: o.consumer, messageId, redelivered: msg.fields.redelivered });
    try {
      if (!messageId) throw new PermanentError('message without messageId');
      let body: unknown;
      try { body = JSON.parse(msg.content.toString('utf8')); } catch { throw new PermanentError('body is not JSON'); }
      const parsed = o.schema.safeParse(body);
      if (!parsed.success) throw new PermanentError(`invalid payload: ${parsed.error.issues[0]?.message}`);
      const outcome = await o.handle(parsed.data, { messageId, redelivered: msg.fields.redelivered });
      o.channel.ack(msg);
      log.info({ outcome }, 'message handled');
    } catch (err) {
      if (!(err instanceof PermanentError) && o.isTransient(err)) {
        log.warn({ err }, 'transient failure: requeue (counted toward x-delivery-limit)');
        o.channel.reject(msg, true);
      } else {
        log.error({ err }, 'permanent failure: dead-letter');
        o.channel.nack(msg, false, false);
      }
    } finally { inFlight--; }
  }, { noAck: false });

  return {
    /** Stop receiving, wait for handlers in flight, then the caller closes channel and connection. */
    async stop(timeoutMs = 10_000) {
      await o.channel.cancel(consumerTag);
      const until = Date.now() + timeoutMs;
      while (inFlight > 0 && Date.now() < until) await new Promise((r) => setTimeout(r, 50));
    },
  };
}
```

```ts
// src/modules/events/notifications.consumer.ts
import { z } from 'zod';
import type { PrismaClient } from '@prisma/client';
import type { Queue } from 'bullmq';
import { claimMessage } from './inbox.js';

export const OrderPlaced = z.object({ orderId: z.string().uuid(), customerId: z.string().uuid(), totalMinor: z.number().int() });

export function notificationsHandler(deps: { prisma: PrismaClient; confirmations: Queue }) {
  return async (event: z.infer<typeof OrderPlaced>, meta: { messageId: string }) => {
    const isNew = await deps.prisma.$transaction(async (tx) => {
      if (!(await claimMessage(tx, 'notifications', meta.messageId))) return false;
      await tx.$executeRaw`INSERT INTO notifications (order_id, kind) VALUES (${event.orderId}::uuid, 'order-confirmation')
                           ON CONFLICT (order_id, kind) DO NOTHING`;
      return true;
    });
    // Runs for duplicates too: if a previous attempt committed and then died before this line, the redelivery
    // is a "duplicate" for the inbox but the job was never added. The deterministic jobId makes this add a no-op
    // when the job already exists (Day 85). It is NOT a no-op once the job was completed and removed: keep
    // completed confirmation jobs for longer than the inbox can see duplicates, or check notifications.sent_at in the job.
    await deps.confirmations.add('send', { orderId: event.orderId }, { jobId: `order-confirmation-${event.orderId}` });
    return isNew ? 'applied' : 'duplicate';
  };
}
```

```ts
// tests/integration/inbox.test.ts (the shape; the container helpers are from Day 74)
import { describe, it, expect, beforeEach } from 'vitest';
import { notificationsHandler } from '../../src/modules/events/notifications.consumer.js';
import { prisma, resetDb, seedOrder } from '../helpers/db.js';

const fakeQueue = () => { const calls: Array<{ jobId?: string }> = []; return { calls, add: async (_n: string, _d: unknown, o: { jobId?: string }) => { calls.push(o); } }; };

describe('notifications consumer', () => {
  beforeEach(resetDb);

  it('applies one effect for 10 deliveries of the same message', async () => {
    const order = await seedOrder();
    const q = fakeQueue();
    const handle = notificationsHandler({ prisma, confirmations: q as never });
    const event = { orderId: order.id, customerId: order.customerId, totalMinor: order.totalMinor };
    const concurrent = await Promise.all(Array.from({ length: 5 }, () => handle(event, { messageId: 'evt-1' })));
    const sequential = [];
    for (let i = 0; i < 5; i++) sequential.push(await handle(event, { messageId: 'evt-1' }));
    const outcomes = [...concurrent, ...sequential];
    expect(outcomes.filter((o) => o === 'applied')).toHaveLength(1);
    expect(await prisma.$queryRaw`select count(*)::int as n from notifications`).toEqual([{ n: 1 }]);
    expect(await prisma.$queryRaw`select count(*)::int as n from inbox_messages`).toEqual([{ n: 1 }]);
    expect(new Set(q.calls.map((c) => c.jobId))).toEqual(new Set([`order-confirmation-${order.id}`]));
    expect(q.calls).toHaveLength(10);
  });

  it('a crash after the commit: the redelivery is a duplicate for the inbox but still enqueues', async () => {
    const order = await seedOrder();
    const event = { orderId: order.id, customerId: order.customerId, totalMinor: order.totalMinor };
    const failing = notificationsHandler({ prisma, confirmations: { add: async () => { throw new Error('redis down'); } } as never });
    await expect(failing(event, { messageId: 'evt-2' })).rejects.toThrow('redis down');
    // the transaction committed before the enqueue failed: the inbox row exists, and the retry must still enqueue
    const q = fakeQueue();
    expect(await notificationsHandler({ prisma, confirmations: q as never })(event, { messageId: 'evt-2' })).toBe('duplicate');
    expect(q.calls).toHaveLength(1);
  });
});
```

Notes:

- The second test pins down the window the inbox does not cover: the **transaction** committed, then the enqueue failed. The inbox row exists, so the retry is a "duplicate", and the test proves the enqueue still happens. If the effect itself had thrown inside the transaction, there would be no inbox row and the next delivery would apply it (the claim-rollback measurement above).
- `isTransient` for the worker: `err.name === 'TimeoutError'`, Prisma's `PrismaClientInitializationError`, `P1001` (cannot reach database), `P2034` (transaction conflict, retry), ioredis connection errors. Validation and "order not found" are permanent.
- The pruning job deletes in batches (`DELETE … WHERE ctid IN (SELECT ctid FROM inbox_messages WHERE processed_at < now() - interval '14 days' LIMIT 5000)`) so it never holds long locks.

</details>

## Pitfalls

- **"Our broker guarantees exactly once."** It does not for your side effects. Build for at-least-once.
- **Check-then-act deduplication**: correct in every sequential test, wrong under concurrency (10 effects out of 20 deliveries above).
- **Inbox row and effect in separate transactions**: each crash window turns into a loss or a duplicate.
- **Message ids generated at publish time** (a fresh UUID per publish): every republish looks new, and dedupe does nothing.
- **Skipping follow-up steps on duplicates**: a crash after the commit and before the follow-up loses the follow-up forever.
- **Ignoring reordering**: an inbox stops repeats of the same message, not an older message arriving after a newer one; use version guards or state-machine guards.
- **Unbounded inbox tables**, or pruning windows shorter than the longest redelivery or replay horizon.
- **Acking before committing** (or auto-ack): turns the pipeline into at-most-once without anyone deciding so.
- **Retrying permanent errors**: a malformed message retried until the delivery limit wastes capacity and delays everything behind it; dead-letter it at once.
- **Long consumer transactions**: concurrent duplicates wait on the inbox key and hold pool connections meanwhile.

## Interview corner

**1. [J] What do at-most-once and at-least-once delivery mean?**
At-most-once: the consumer acknowledges before processing, so a crash after the ack loses the message, but it is never processed twice. At-least-once: the consumer processes first and acknowledges after, so a crash before the ack makes the broker redeliver, and the message may be processed twice but is not lost. Most business systems choose at-least-once and make processing idempotent.
*Follow-up: where does auto-ack put you?* At most once: the broker considers the message done as soon as it is sent.

**2. [J] What is an idempotent operation? Give one that is and one that is not.**
An operation whose effect is the same whether it runs once or several times. Setting an order's status to `paid` only if it is `pending` is idempotent; adding 50 loyalty points is not, because each repeat adds 50 more.
*Follow-up: how do you make the second one idempotent?* Record the message id in a dedupe (inbox) table in the same transaction and skip the effect when it is already there.

**3. [M] Why is exactly-once delivery impossible, and what do systems offer instead?**
The acknowledgement is itself a message over an unreliable network; if it is lost, neither side can know whether the other finished, so one of them must choose between redelivering and risking a duplicate or not and risking a loss. That is the Two Generals problem. Systems offer at-least-once delivery plus idempotent or deduplicated processing, which gives an effect that happens once: "effectively once".
*Follow-up: but Kafka advertises exactly-once.* Within Kafka: idempotent producers and transactions that write output records and consumer offsets atomically. Once you write to a database or call an API, you need idempotency again.

**4. [M] Design an idempotent consumer for `order.paid` that adds loyalty points.**
In one database transaction, insert `(consumer, message_id)` into an inbox table with a primary key and `ON CONFLICT DO NOTHING`; if no row was inserted, it is a duplicate, so roll back and ack; otherwise add the points and commit, then ack. The message id comes from the producer's outbox so it is stable across redeliveries. I prune the inbox after a window longer than any redelivery or replay horizon.
*Follow-up: why insert first rather than select first?* Concurrent duplicates all pass a select before anyone commits; I measured 10 applications out of 20 deliveries. The insert makes the second transaction wait on the unique key and then see the conflict.

**5. [M] An older event arrives after a newer one for the same order. What breaks and how do you handle it?**
A projection that applies events as they come moves backward, for example from `paid` to `placed`, and an inbox does not help because both events have different ids. Each event carries the aggregate's version, and the projection updates only when the event's version is higher than the stored one (`ON CONFLICT … DO UPDATE … WHERE v.version < excluded.version`). For effects that need every event in sequence, buffer until the gap is filled or re-read the source of truth.
*Follow-up: where does the reordering come from?* Several consumers or relays working in parallel, requeues, and redelivery of an old message after a crash.

**6. [S] Your consumer commits its database change, then sends an email, then acks. Walk through every crash point.**
Crash before commit: nothing happened, the message is redelivered, processed normally. Crash after commit, before the email: the redelivery finds the inbox row and would skip, so the email is lost unless the email step runs for duplicates too or is driven by its own durable record. Crash after the email, before the ack: redelivered, inbox says duplicate, and if the email step runs for duplicates it sends again unless it checks a `sent_at` or the provider dedupes by key. So I record the intent in the transaction (a notification row or an outbox row), send from that record with a deterministic job id, and mark it sent; a rare duplicate email is accepted and documented.
*Follow-up: can you get that to zero duplicates?* Only if the email provider accepts an idempotency key; otherwise there is always a window between sending and recording.

**7. [S] How long do you keep dedupe records, and what happens when you prune too early?**
Longer than the longest time a duplicate can arrive: broker redelivery, relay retries, webhook provider retries (often days), and manual replays from a DLQ or a log. A duplicate that arrives after its record was pruned is processed as new, so the window is a business decision, and very old messages can also be rejected by an age check on the event timestamp. I prune in batches or drop time partitions to avoid long locks.
*Follow-up: what about Kafka replays of a whole topic?* A replay re-delivers everything; consumers either keep dedupe state for the replayed range or are designed to be naturally idempotent (versioned upserts) so a rebuild produces the same state.

**8. [S] Where does idempotency belong: producer, broker or consumer?**
All three, each for a different duplicate. The producer gives every event a stable id at creation (outbox) and retries publishing; the broker may dedupe producer retries (Kafka's idempotent producer); the consumer must still dedupe or be naturally idempotent, because redelivery after a consumer crash happens no matter what the producer does. The consumer side is the one you cannot skip.
*Follow-up: and at the HTTP edge?* The same pattern: an `Idempotency-Key` header stored with the result in the same transaction as the effect (Day 34).

## In a real codebase

This repository's background work runs as Temporal activities, which Temporal delivers at least once, so the same reasoning applies. [src/temporal/activities/sync-run.activities.ts](../../../../src/temporal/activities/sync-run.activities.ts) shows two styles side by side. `startPipelineRun` handles the "effect done, result lost" crash explicitly: before creating a `SyncRun` row it looks for a RUNNING row with the same `workflowId` and `runId` and returns it, so a retried activity does not create a second run. `markSyncStepCompleted` appends with Prisma's `push` to the `completedSteps` array, which is not idempotent: a retry after a committed push records the step twice. The readers I found only test membership (`completedSteps: { has: … }` in `analytics-brokers.store.ts`, `.includes()` in `analytics-freshness.service.ts`, `isEmpty` in `analytics-cache.ts`), so a duplicate changes no decision, which is technique 1 applied on the read side; it would only show up twice where the array is returned as it is (the `completedSteps: string[]` field in `analytics.dto.ts`). Note also that "find RUNNING rows, then create" in `startPipelineRun` is check-then-act. The schedules use `ScheduleOverlapPolicy.SKIP`, but the function's own comment names manual triggers and `syncAllPipelinesWorkflow` as other starters, and two starts at the same moment could both pass the check; a partial unique index on `("pipeline") WHERE status = 'RUNNING'` would make the database decide, as the inbox's primary key does today.

## Further reading

- Chris Richardson, "Idempotent Consumer" pattern: https://microservices.io/patterns/communication-style/idempotent-consumer.html
- RabbitMQ documentation, consumer acknowledgements and publisher confirms (delivery guarantees): https://www.rabbitmq.com/docs/confirms
- PostgreSQL documentation, `INSERT … ON CONFLICT`: https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT

Next: [Day 123: Transactional outbox, inbox, sagas](day-123-outbox-inbox-sagas.md)
