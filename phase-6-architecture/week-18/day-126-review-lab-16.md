# Day 126: Review and Lab 16 (Week 18): outbox for order events

**Day 126 · Phase 6: Architecture · Week 18 · Level: Senior**

Today you consolidate Days 120–125 and prove, with one script, that Stockroom's order events survive what distributed systems do to them: a relay that is down, a message delivered twice, a payment provider that fails for thirty seconds. The script places real orders through the API and checks every link of the chain: outbox row, relay, broker, consumer, effect. Then you break the pipeline on purpose to see that the script notices.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–70 | Lab 16: the outbox check, the relay-down drill, the redelivery drill, the breaker drill |
| 70–85 | Stockroom checks for Days 120–125 |
| 85–90 | Self-assessment |

## Goal

By the end of today you can:

- explain the week as one argument: once data and work cross a process boundary, every message can be lost, duplicated, delayed or reordered, and every call can hang, so each link gets a specific defence (outbox, confirms, inbox, versions, saga, timeouts, retries, breaker, bulkhead);
- run an end-to-end check that counts lost events, duplicate deliveries and duplicate effects, and show that it fails when the pipeline is broken;
- run three failure drills on Stockroom and explain what you see at each step, with numbers.

## Explain these out loud (60–90 seconds each)

1. When you would and would not split Stockroom into services, the cost of a network call in numbers, and why a chain of synchronous calls is less available than any of its links (Day 120).
2. RabbitMQ's exchange, binding and queue model; what a publisher confirm proves and what it does not; Kafka's partitions, keys and consumer groups (Day 121).
3. At-most-once vs at-least-once, why exactly-once delivery is impossible, and the inbox pattern with the measurement that shows why "check, then act" is wrong (Day 122).
4. The dual-write problem, the transactional outbox and what its relay does and does not guarantee, with the numbers for crashes and parallel relays (Day 123).
5. A saga for place-and-pay: steps, compensations, the pivot, the deadline, orchestration vs choreography, and the crash after the charge (Day 123).
6. CAP stated correctly, PACELC, and what Postgres did when its synchronous replica disappeared (Day 124).
7. A payment client's resilience stack, outer to inner, and what jitter, a breaker and a bulkhead each changed in the measurements (Day 125).

## Quiz (15 questions)

**1. [J]** A function call takes 0.2 µs. About how long did the same query take as an HTTP call to another process on the same machine, and what new outcome does a network call have?

<details><summary>Answer</summary>

About 400 µs at p50 (1.4–1.7 ms at p99), roughly 2,000 times slower, before TLS, proxies or a real network. The new outcome is "unknown": the request may not have arrived, may have failed, or may have succeeded with the answer lost.

</details>

**2. [J]** In RabbitMQ, what happens to a message a consumer received but did not acknowledge when its connection drops?

<details><summary>Answer</summary>

The broker returns it to the queue and delivers it again, with `redelivered` set (Day 121 measured `redelivered=true x-delivery-count=1`). Nothing is lost, but the message can be processed twice, so the consumer must be idempotent.

</details>

**3. [J]** What is the transactional outbox in one sentence?

<details><summary>Answer</summary>

The event is written to an outbox table in the same database transaction as the state change, and a separate relay publishes committed rows to the broker and marks them published, so an event exists if and only if the change committed.

</details>

**4. [J]** Which HTTP failures do you retry, and which do you never retry?

<details><summary>Answer</summary>

Retry connection errors, timeouts (only for idempotent calls or with an idempotency key), `502`, `503`, `504`, and `429` after `Retry-After`. Never retry `400`, `401`, `403`, `404`, `409`, `422`, or anything once the caller's deadline is spent.

</details>

**5. [M]** A quorum queue has `x-delivery-limit: 3`, and a consumer handles a poison message with `nack(msg, false, true)`. What did Day 121 measure on RabbitMQ 4.4, and how do you fix it?

<details><summary>Answer</summary>

About 400 redeliveries in 1.5 s with `x-delivery-count` stuck at 0, and the message was never dead-lettered: since 4.3, explicit `nack` requeues do not count toward the delivery limit. Count attempts and finish with `nack(msg, false, false)` to dead-letter, or use `reject(msg, true)`, which counts (0, 1, 2, 3, then dead-lettered).

</details>

**6. [M]** Twenty deliveries of one message, ten of them concurrent. How many effects did naive, check-then-act and inbox consumers apply, and why does check-then-act fail?

<details><summary>Answer</summary>

20, 10 and 1. Under READ COMMITTED, the ten concurrent transactions cannot see each other's uncommitted inbox rows, so all pass the `SELECT` and apply the effect. Inserting the inbox row first with a primary key makes a concurrent duplicate wait on the key and then see the conflict (or take over if the first transaction rolls back).

</details>

**7. [M]** Your relay crashed after the broker confirmed a batch of 50 and before it marked the rows. What happens next, and what must consumers do?

<details><summary>Answer</summary>

The rows are still unpublished, so the relay publishes the same 50 again: 50 duplicate deliveries, measured exactly. Consumers dedupe by the stable `event_id` (inbox) and, because the republished older events can now arrive after newer ones (19–141 "paid before placed" inversions measured), apply state changes only for higher aggregate versions.

</details>

**8. [M]** A Kafka topic has 3 partitions and you start 5 consumers in one group. What happens, and how is per-order ordering guaranteed?

<details><summary>Answer</summary>

Each partition is assigned to one consumer of the group, so 3 consumers work and 2 sit idle: parallelism is capped by partitions. Ordering exists only within a partition; produce every event of an order with the order id as key so all of them land in one partition in order.

</details>

**9. [M]** A user places an order and `GET /v1/me/order-summary` does not count it. Why, and what are two fixes?

<details><summary>Answer</summary>

The summary is a projection fed by events, which lags the write (20 of 20 immediate reads were stale in Day 124's demo). Fixes: return the new order in the write's response so the client needs no read; or return a consistency token (`<orderId>:<version>`) and make the read wait until the projection has it, with a limit and a fallback to the owner (0 of 20 stale, about 200 ms of wait).

</details>

**10. [M]** What did adding full jitter change when 100 clients retried through a 1 s outage, and what did it cost?

<details><summary>Answer</summary>

The busiest 50 ms window after recovery dropped from 53–100 calls (synchronised retries) to 11–15. It cost about 20% more total calls (588–609 vs 500), because the average wait is shorter.

</details>

**11. [S]** Stockroom's Postgres has one synchronous replica with `remote_apply`, and the replica's host dies. Describe exactly what Day 124 observed, and what you would configure instead.

<details><summary>Answer</summary>

Commits blocked (no answer after 3 s), other sessions still saw the old value, and cancelling the wait returned success to the client with a warning that the transaction "has already committed locally, but might not have been replicated". Postgres chose consistency over availability. Configure `synchronous_standby_names = 'ANY 1 (r1, r2)'` with two replicas so one can fail, alert on synchronous standbys, and have a runbook to drop to asynchronous with an explicit acceptance of possible loss on failover.

</details>

**12. [S]** The payment call timed out. Should the saga cancel the order? Should it charge again?

<details><summary>Answer</summary>

Neither blindly. A timeout means the outcome is unknown: the provider may have captured the payment. The saga stays in its current state and retries with the **same** idempotency key, which returns the original result if the charge happened (4 provider calls, 3 distinct charges in Day 123's crash run). Only an explicit decline or the saga's deadline cancels the order.

</details>

**13. [S]** In what order do you wrap a remote call with a bulkhead, retries, a circuit breaker and a timeout, and why?

<details><summary>Answer</summary>

Bulkhead outermost (one slot per business operation including its retries), then retry with jitter and the caller's deadline, then the breaker around each attempt (each attempt is one observation; outside the retry it would see one failure where there were three), then the per-attempt timeout combined with the caller's signal (`AbortSignal.any`).

</details>

**14. [S]** Why did the relay in Lab 16 take a Postgres advisory lock, on what connection, and what does it still not guarantee?

<details><summary>Answer</summary>

So that only one worker instance relays: several relays with `SKIP LOCKED` lose nothing but reorder events of one order (96–136 inversions with four relays). The lock is taken on a dedicated `pg.Client`, because a session-level lock belongs to one connection and would follow a random connection in a pool. It still does not guarantee order after a crash (a republished batch arrives late) or exactly once, so consumers keep inboxes and version guards.

</details>

**15. [S]** Orchestration or choreography for Stockroom's place-and-pay, and what single requirement decides it?

<details><summary>Answer</summary>

Orchestration. The deadline decides it: an unpaid order must be cancelled after 15 minutes and its stock returned, and in a choreography nobody owns that timer. An orchestrator with a persisted state machine, guarded transitions and a timeout job puts the whole process, its compensation and its visibility in one place. Notifications and reporting stay choreographed.

</details>

## Lab 16: the outbox, end to end

Reference: [lab/checkpoints.md, W18](../../lab/checkpoints.md#w18--day-126-lab-16-outbox).

**State at the end.** RabbitMQ runs in compose (Day 121). Every order state change writes a versioned event to `outbox_events` in its transaction (Day 123). The worker runs one active outbox relay (advisory lock), the `notifications` consumer with an inbox (Day 122), the payment saga (Day 123) and the `order-summary` projection (Day 124). Payments go through `HttpPaymentGateway` with timeout, retries with jitter, a breaker and a bulkhead (Day 125). `scripts/outbox-check.ts` passes and fails when it should.

### 1. The check script

```ts
// scripts/outbox-check.ts: end-to-end check of the order-event pipeline (Lab 16).
// Places orders through the API, then verifies: every order has an order.placed outbox row; every row gets published;
// every event reaches the broker; the notifications consumer applied exactly one effect per order, even when an event
// is delivered again on purpose. Prints one summary line; exit code 1 if anything is lost or applied twice.
//
//   API_URL=http://localhost:3000 TOKEN=<customer access token> npx tsx scripts/outbox-check.ts [--orders 20] [--product 1]
import amqp from 'amqplib';
import pg from 'pg';
import { parseArgs } from 'node:util';
import { setTimeout as sleep } from 'node:timers/promises';

const { values } = parseArgs({ options: { orders: { type: 'string', default: '20' }, product: { type: 'string', default: '1' } } });
const N = Number(values.orders);
const API = process.env.API_URL ?? 'http://localhost:3000';
const TOKEN = process.env.TOKEN ?? '';
const db = new pg.Client({ connectionString: process.env.DATABASE_URL });
const conn = await amqp.connect(process.env.AMQP_URL ?? 'amqp://stockroom:stockroom@localhost:5673');
await db.connect();

// 1. A private queue that sees every order event from now on (exclusive: deleted when this script exits).
const ch = await conn.createConfirmChannel();
const { queue } = await ch.assertQueue('', { exclusive: true });
await ch.bindQueue(queue, 'stockroom.events', 'order.#');
const deliveries = new Map<string, number>();                     // event_id -> times seen
await ch.consume(queue, (m) => {
  if (!m) return;
  const id = String(m.properties.messageId);
  deliveries.set(id, (deliveries.get(id) ?? 0) + 1);
}, { noAck: true });

// 2. Place N orders through the API (the real write path: use case, transaction, outbox row).
const orderIds: string[] = [];
for (let i = 0; i < N; i++) {
  const res = await fetch(`${API}/v1/orders`, {
    method: 'POST',
    headers: { 'content-type': 'application/json', authorization: `Bearer ${TOKEN}`, 'idempotency-key': `outbox-check-${Date.now()}-${i}` },
    body: JSON.stringify({ lines: [{ productId: Number(values.product), quantity: 1 }] }),
  });
  if (res.status !== 201) throw new Error(`POST /v1/orders answered ${res.status}: ${await res.text()}`);
  orderIds.push(((await res.json()) as { id: string }).id);
}

// 3. Wait (up to 30 s) until every order.placed row for these orders is published.
type Row = { event_id: string; aggregate_id: string; type: string; payload: unknown; published: boolean };
async function placedRows(): Promise<Row[]> {
  const { rows } = await db.query(
    `SELECT event_id::text, aggregate_id, type, payload, published_at IS NOT NULL AS published
       FROM outbox_events WHERE type = 'order.placed' AND aggregate_id = ANY($1)`, [orderIds]);
  return rows;
}
let rows = await placedRows();
for (const until = Date.now() + 30_000; Date.now() < until && rows.some((r) => !r.published); ) { await sleep(250); rows = await placedRows(); }
const missingRows = N - rows.length;

// 4. Wait (up to 15 s) for the consumer's effects: one notification per order.
async function notificationCounts(): Promise<Map<string, number>> {
  const { rows: n } = await db.query(
    `SELECT order_id::text, count(*)::int AS n FROM notifications WHERE kind = 'order-confirmation' AND order_id = ANY($1::uuid[]) GROUP BY order_id`, [orderIds]);
  return new Map(n.map((r) => [r.order_id, r.n]));
}
let counts = await notificationCounts();
for (const until = Date.now() + 15_000; Date.now() < until && counts.size < N; ) { await sleep(250); counts = await notificationCounts(); }

// 5. Redelivery: publish the first order's event again with the SAME message id, as a relay crash would.
const deliveredByRelay = new Set(deliveries.keys());              // snapshot before our own republish
const first = rows.find((r) => r.published);
if (first) {
  ch.publish('stockroom.events', first.type, Buffer.from(JSON.stringify(first.payload)), {
    persistent: true, mandatory: true, messageId: first.event_id, type: first.type, contentType: 'application/json',
  });
  await ch.waitForConfirms();
  await sleep(2000);                                               // give the consumer time to see the duplicate
  counts = await notificationCounts();
}

// 6. Verdict.
// an order's event is lost if it has no outbox row, was never published, or never reached the broker (each order counted once)
const lost = missingRows + rows.filter((r) => !r.published || !deliveredByRelay.has(r.event_id)).length;
const duplicatesDelivered = [...deliveries.values()].reduce((a, n) => a + Math.max(0, n - 1), 0);
const duplicatesApplied = [...counts.values()].reduce((a, n) => a + Math.max(0, n - 1), 0);
const missingEffects = orderIds.filter((id) => !counts.has(id)).length;
console.log(`orders=${N} events=${rows.length} lost=${lost} duplicates_delivered=${duplicatesDelivered} duplicates_applied=${duplicatesApplied} missing_effects=${missingEffects}`);
await conn.close(); await db.end();
process.exit(lost === 0 && duplicatesApplied === 0 && missingEffects === 0 ? 0 : 1);
```

Notes on the design:

- **The private queue is bound before the orders are placed**, so every event from this run is observed, including those published while the script waits. It is `exclusive`, so it disappears when the script exits and never accumulates messages.
- **Each order is counted once** as lost if its outbox row is missing, never published, or never reached the broker. The first version added "unpublished" and "not delivered" separately and also counted the script's own redelivery as a delivery: with no relay running it printed `lost=5` for 3 orders. The deliveries are now snapshotted before the deliberate redelivery.
- **`duplicates_delivered` is expected to be at least 1**: the script delivers one event twice on purpose. It is reported, not failed: duplicates on the wire are normal. **`duplicates_applied` must be 0**: that is the consumer's promise.
- **Exit code** 0 only when nothing is lost, nothing is applied twice and every order has its effect, so the script can run in CI against the compose stack.

### 2. Run it, and run the drills

```bash
docker compose up -d && npm run worker &
export TOKEN=<customer access token> DATABASE_URL=… AMQP_URL=amqp://stockroom:stockroom@localhost:5673
npx tsx scripts/outbox-check.ts --orders 20
# orders=20 events=20 lost=0 duplicates_delivered=1 duplicates_applied=0 missing_effects=0      exit 0
```

**Drill 1: the relay is down.** Stop the worker, place 5 orders, look at the outbox, start the worker:

```bash
kill %1                                                   # or: docker compose stop worker
for i in $(seq 1 5); do curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"lines":[{"productId":1,"quantity":1}]}' -o /dev/null -w '%{http_code}\n'; done     # 201 x5: the API does not depend on the broker
psql "$DATABASE_URL" -c "select count(*) from outbox_events where published_at is null"   # 5
curl -s localhost:3000/metrics | grep outbox_oldest_unpublished_seconds                    # growing
npm run worker &                                          # logs "outbox relay: lock acquired", then publishes 5
psql "$DATABASE_URL" -c "select count(*) from outbox_events where published_at is null"   # 0
```

Then run the check with the worker stopped and start it a few seconds later, in a second terminal (`sleep 5; npm run worker`); the check waits up to 30 s for publishing and must still pass.

**Drill 2: redelivery.** The check already republishes one event with its original `event_id`. Look at the worker log: one line `outcome: duplicate` for that message id, acked, and `select count(*) from notifications where order_id = '<id>'` is 1. Then repeat the Day 121 crash: `npx tsx experiments/rabbitmq/consume.ts --queue notifications --crash-after 1` while the worker is stopped, start the worker, and see `redelivered=true` handled as a duplicate or applied once.

**Drill 3: the payment provider fails for 30 seconds.**

```bash
curl -s -X POST localhost:4010/_chaos -H 'Content-Type: application/json' -d '{"mode":"fail","seconds":30}'
npx tsx scripts/outbox-check.ts --orders 10              # still passes: placing orders and notifications do not depend on payments
curl -s localhost:3000/metrics | grep -E 'payment_breaker_state|payment_calls_total'   # breaker 1 (open); circuit_open grows; few calls reach the stub
psql "$DATABASE_URL" -c "select state, count(*) from order_sagas group by state"       # orders wait in AWAITING_INTENT / requeued; none CANCELLED
# after 30 s: the log shows open -> half-open -> closed; the waiting sagas get their intents; breaker state 0
```

### 3. Prove the check can fail

Apply each break, run the check, see it fail, revert. Measured on a stand-in with the same tables, the Day 123 relay and a Day 122 consumer:

| Break | Expected output (measured on the stand-in) | Exit |
| ----- | ------------------------------------------ | ---- |
| None (worker running) | `lost=0 duplicates_delivered=1 duplicates_applied=0 missing_effects=0` | 0 |
| Worker stopped, started 5 s after the orders | `lost=0 … duplicates_applied=0 missing_effects=0` (the relay caught up) | 0 |
| No worker at all | `lost=3 duplicates_delivered=0 duplicates_applied=0 missing_effects=3` (3 orders) | 1 |
| Consumer without the inbox claim **and** without `unique (order_id, kind)` on `notifications` | `lost=0 duplicates_delivered=1 duplicates_applied=1 missing_effects=0` | 1 |

The last row needs **both** protections removed: removing only the inbox claim still passes, because the unique constraint with `ON CONFLICT DO NOTHING` makes the notification insert naturally idempotent. That is defence in depth working, and also a lesson about tests: a check that cannot fail for a given break proves nothing about it. If you want the check to guard the inbox specifically, give it an effect that is not naturally idempotent (for example a counter).

> I ran the script against a stand-in (Node 22.20 on Windows, PostgreSQL 18 and RabbitMQ 4.4.2 in Docker; an Express API writing `orders` and `outbox_events` in one transaction, a worker with the Day 123 relay and an inbox consumer, run as separate processes). All four rows above were measured with fresh processes. A first round was invalid: two workers from an earlier run were still alive (Git Bash's `pkill -f` does not see Windows command lines), so "no worker at all" passed. Check `docker compose ps` and your process list before believing a drill. **Not run:** the script against a real Stockroom, drill 3 (it needs the Day 125 stub and gateway in the app).

## Stockroom checks for Days 120–125

From [lab/checkpoints.md, W18](../../lab/checkpoints.md#w18--day-126-lab-16-outbox):

```bash
test -f docs/architecture/service-map.md && test -f docs/adr/005-modular-monolith-first.md      # Day 120
docker compose ps rabbitmq                                                                          # healthy (Day 121)
docker compose exec rabbitmq rabbitmqctl list_queues name type | grep -E 'notifications|order-summary|payment-saga'   # quorum
npx vitest run tests/integration/inbox.test.ts                                                      # Day 122
psql "$DATABASE_URL" -c '\d outbox_events' | grep -E 'event_id|aggregate_version'                   # Day 123
test -f docs/adr/006-payment-saga.md && test -f docs/architecture/consistency.md                    # Days 123, 124
npx vitest run src/lib/resilience                                                                   # Day 125
npx tsx scripts/outbox-check.ts --orders 20                                                         # lost=0 duplicates_applied=0, exit 0
```

And one manual check for each day: the Orders → Catalog edge ran over HTTP and failed cleanly with Catalog stopped (Day 120); an unroutable publish returned `NO_ROUTE` (Day 121); a permanent error went to the DLQ with no retries (Day 122); a declined payment ended `cancelled` with stock returned exactly once (Day 123); a read with `X-Consistency-Token` while the worker was stopped answered `X-Consistency: owner-fallback` (Day 124); a slow provider produced `timeout` outcomes after about 1 s per attempt, never 5 s (Day 125).

Commit: `git add . && git commit -m "day-126: lab 16 complete"`.

## Self-assessment

- [ ] I can argue for or against splitting a system into services with numbers (call cost, availability of a chain) and name the forces that justify an extraction.
- [ ] I can draw RabbitMQ's exchange/binding/queue model and Kafka's partition/consumer-group model, and say where each loses, duplicates or reorders messages.
- [ ] I can explain why exactly-once delivery is impossible and build an idempotent consumer whose dedupe is decided by a unique key, not by a `SELECT`.
- [ ] I can implement an outbox relay with `SKIP LOCKED`, confirms and `mandatory`, and state its guarantees, including the measured duplicates and inversions.
- [ ] I can design a saga with compensations, a pivot and a deadline, and walk through a crash after the payment provider charged.
- [ ] I can state CAP and PACELC correctly and describe what Postgres did when its synchronous replica disappeared.
- [ ] I can build a client with a timeout inside the caller's budget, retries with full jitter and `Retry-After`, a breaker and a bulkhead, in the right order.
- [ ] `scripts/outbox-check.ts` passes on my Stockroom, and I saw it fail for a stopped worker and for a consumer without dedupe.
- [ ] I scored at least 11/15 on the quiz and wrote down the days to reread for each miss.

Next: [Day 127: API evolution: backward compatibility, deprecation, versioning strategies](../week-19/day-127-api-evolution.md)
