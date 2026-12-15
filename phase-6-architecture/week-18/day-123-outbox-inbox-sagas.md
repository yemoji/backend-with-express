# Day 123: Transactional outbox, inbox, sagas (orchestration vs choreography)

**Day 123 · Phase 6: Architecture · Week 18 · Level: Senior**

## Goal

By the end of today you can:

- explain the dual-write problem and solve it with a transactional outbox and a relay, and say exactly what the relay guarantees (no loss, possible duplicates, possible reordering) with numbers you measured;
- build a polling relay with `FOR UPDATE SKIP LOCKED`, publisher confirms and `mandatory`, and choose between polling, `LISTEN/NOTIFY` and log-based change data capture;
- design a saga for a business operation that spans several local transactions: steps, compensations, the pivot step, timeouts, and the choice between orchestration and choreography, and implement a small orchestrated one that survives a crash without charging twice.

## Recall (10 min)

1. (Day 122) Why does "SELECT the inbox, then apply the effect, then INSERT into the inbox" fail, and how many effects did it produce out of 20 deliveries?
2. (Day 114) Stockroom reserves stock and commits, then calls the payment provider. What happens if the process dies between the commit and the payment answer?
3. (Day 86) What does a workflow engine such as Temporal give you that a cron job plus a queue does not?

<details>
<summary>Answers</summary>

1. Under READ COMMITTED, concurrent transactions cannot see each other's uncommitted inbox rows, so all concurrent duplicates pass the `SELECT` and apply the effect. It produced 10 effects (all 10 concurrent deliveries) out of 20. Inserting the inbox row first, with a primary key and `ON CONFLICT DO NOTHING`, makes concurrent duplicates wait and then see the conflict.
2. The order stays `pending` with its stock reserved and nobody follows up: no payment, no compensation. You need a recovery path: a job that expires unpaid pending orders, or a saga whose state is persisted so the next run continues.
3. Durable execution: the workflow's progress is persisted step by step, so after a crash it resumes where it was; retries, timeouts and backoff per step are declared; long waits (hours, days) cost nothing; and the history shows exactly what happened. A cron job plus a queue gives you the trigger and the retries, but you must persist progress and handle resumption yourself.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows, PostgreSQL 18 and RabbitMQ 4.4.2 in Docker, `pg` 8.23, amqplib 2.4.4. 500 orders each produce two events in two transactions (`order.placed`, then `order.paid`), so 1,000 events per run.

### The dual-write problem

Placing an order must change the database **and** tell the rest of the system. The database and the broker are two separate systems, and no transaction spans both (two-phase commit across Postgres and RabbitMQ is not available in practice, and would couple their availability). Every ordering of the two writes has a failure:

| Order | Crash or failure in between | Result |
| ----- | --------------------------- | ------ |
| Publish, then commit | the commit fails (constraint, deadlock, crash) | consumers act on an order that does not exist (phantom event) |
| Commit, then publish | the process dies, the broker is down, the publish times out | the order exists, nobody hears about it (lost event) |
| Commit, then publish with retries in memory | the process dies during the retries | lost event |

Day 85's "enqueue after commit" is the second row, and Day 91's quiz found its symptom: an order with no confirmation.

### The transactional outbox

Write the event **into the same database, in the same transaction** as the change. A separate **relay** reads committed events and publishes them, marking each as published.

```mermaid
sequenceDiagram
    participant API as api (place order)
    participant DB as Postgres
    participant R as relay (worker)
    participant MQ as RabbitMQ
    participant C as consumer
    API->>DB: BEGIN; reserve stock; insert order; insert outbox_events row; COMMIT
    Note over API,DB: the event exists if and only if the order committed
    loop every poll (or on NOTIFY)
        R->>DB: BEGIN; SELECT … WHERE published_at IS NULL ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED
        R->>MQ: publish each (persistent, mandatory, messageId = event_id)
        MQ-->>R: confirms
        R->>DB: UPDATE … SET published_at = now(); COMMIT
    end
    MQ->>C: deliver (at least once)
    C->>DB: inbox claim + effect in one transaction (Day 122); ack
```

What the outbox guarantees, and what it does not:

- **No phantom events**: a rolled-back transaction leaves no outbox row.
- **No lost events**: a committed row stays until a relay publishes and marks it. If the relay is down for an hour, events are delayed by an hour, not lost.
- **Duplicates are possible**: the relay can crash after the broker confirmed and before its `UPDATE` committed. The rows are still unpublished and are published again.
- **Reordering is possible**: several relays, or a republished batch, can deliver an older event after a newer one.

So the outbox turns "maybe lost" into "at least once, maybe out of order", and Day 122's inbox and version guards turn that into "effectively once, in a usable order".

### The relay, measured

The Code section runs the outbox and relay against real Postgres and RabbitMQ, with a consumer that counts deliveries per `event_id` and flags an order whose `placed` arrives after its `paid`:

| Relays | Crash | Delivered / unique | Lost | Duplicates | `paid` before `placed` |
| ------ | ----- | ------------------ | ---- | ---------- | ---------------------- |
| 1 | no | 1000 / 1000 | 0 | 0 | 0 |
| 2 | no | 1000 / 1000 | 0 | 0 | 0, 24, 44, 2 (four runs) |
| 4 | no | 1000 / 1000 | 0 | 0 | 96, 136 (two runs) |
| 1 | once, after publish, before commit | 1050 / 1000 | 0 | **50** (the whole batch) | 19 |
| 2 | once | 1050 / 1000 | 0 | 50 | 77, 141 (two runs) |

Four conclusions:

1. **Nothing was lost** in any run, including the crashes. That is the point of the pattern.
2. **A relay crash duplicates a whole batch.** Batch size is a trade-off: bigger batches mean fewer round trips and bigger duplicate bursts.
3. **Parallel relays reorder events of the same aggregate.** Two relays with `SKIP LOCKED` take different batches and race each other to the broker. More relays, more inversions.
4. **Even one relay reorders after a crash**: the republished `placed` events arrived after `paid` events that had been published in the meantime.

### Relay design choices

**Claiming rows.** `SELECT … FOR UPDATE SKIP LOCKED` lets several relays share the table without blocking each other: each skips rows another relay has locked. The transaction stays open while the batch is published, which normally breaks the "no network call inside a transaction" rule of Day 100. It is acceptable here because it locks only outbox rows, uses a dedicated connection, and is bounded by a publish timeout. The alternative is a **lease**: `UPDATE … SET claimed_until = now() + interval '30 seconds' … RETURNING`, commit, publish, then mark published; an expired lease makes the row claimable again.

**Polling `published_at IS NULL`, not a cursor.** Day 106 showed that a reader that remembers "the last id I saw" skips rows whose ids were taken earlier but committed later (the sequence gap). The relay does not have this problem because it asks for **every** unpublished row each time: a late-committing row is simply picked up on the next poll. Keep a partial index `ON outbox_events (id) WHERE published_at IS NULL` so the query stays cheap as published rows accumulate.

**Ordering.** Choose one:

- **One active relay** (leader election with a Postgres advisory lock, `pg_try_advisory_lock`): ordered per aggregate except after crashes. Throughput is one relay's.
- **Partitioned relays**: each relay owns `hash(aggregate_id) % N`, so one aggregate's events always go through one relay, in order.
- **Order-tolerant consumers**: events carry the aggregate's version, and consumers use version guards (Day 122). You need this anyway, because of crashes.

**Waking up.** Polling every 100–500 ms adds that much latency and a constant trickle of queries. Options:

- **`LISTEN/NOTIFY`**: an `AFTER INSERT` trigger (or the writer) calls `pg_notify('outbox', '')`. Notifications are delivered **only when the transaction commits**, so the relay never wakes for a rolled-back row. Keep polling as a fallback: notifications are not stored, and one sent while the relay was disconnected is gone.
- **Log-based change data capture (CDC)**: a tool such as Debezium reads the write-ahead log through logical replication and publishes inserted outbox rows. No polling, commit order preserved, no `UPDATE` per row; the cost is running and monitoring the CDC pipeline and a replication slot (an abandoned slot makes Postgres keep WAL until the disk fills).

**Housekeeping.** Each published row is an `UPDATE` (a new row version, Day 39's bloat) and the table grows forever. Delete or archive rows published more than a few days ago in batches, or partition by time and drop old partitions. Monitor two numbers: the count of unpublished rows and the **age of the oldest unpublished row**; an alert on age catches a dead relay.

### Event design for an outbox

```text
outbox_events
  id                 bigint identity     relay order and cursor for humans
  event_id           uuid unique         the message id consumers dedupe on: assigned at INSERT, never at publish
  type               text                'order.placed' (routing key)
  aggregate_type     text                'order'
  aggregate_id       text                the order id: the ordering and partitioning key
  aggregate_version  int                 the aggregate's version after this change: consumers' version guard
  payload            jsonb               the event body, with a schema version
  created_at         timestamptz
  published_at       timestamptz null    null until relayed
```

**Thin or fat events?** A thin event (`{ orderId }`) forces every consumer to call back for details, which recreates synchronous coupling and reads data that may have changed since. A fat event (event-carried state transfer: order lines, totals, customer) lets consumers work alone but makes the payload a public contract that must be versioned (Day 127). For integration events between modules or services, prefer facts with the data a consumer needs and a `schemaVersion` field.

### Sagas: a business transaction without a distributed transaction

Once Orders, Inventory and Payments are separate (or once payment is an external provider, as it already is), "place and pay for an order" cannot be one ACID transaction. A **saga** is a sequence of **local transactions**, each committed on its own, where every step that can be undone has a **compensating transaction** that semantically reverses it:

```text
step                                   compensation
T1 reserve stock + create order        C1 return stock (cancellation movement) + order cancelled
T2 charge payment                      C2 refund
T3 mark order paid                     (none needed: last step)
```

If T2 fails (card declined), the saga runs C1. A compensation is **not a rollback**: T1 was committed and other transactions may have seen its effects (another customer saw lower stock). It is a new transaction that moves the system to an acceptable state, and it is recorded (the cancellation movement is in the ledger).

Rules that make sagas work:

- **Steps and compensations are idempotent and retryable**, because they are triggered by at-least-once messages and retried after crashes. A compensation must not fail for business reasons; if it can, you need a human or a further compensation.
- **Order the steps by compensability.** Steps that can be compensated come first; then the **pivot**, the step after which the saga can only go forward (capturing the payment); then steps that cannot fail for business reasons and are simply retried until they succeed (mark paid, send the confirmation). An email cannot be "un-sent", so it goes after the pivot.
- **Sagas have no isolation.** Between T1 and T3 other transactions see an order that is reserved but not paid. Countermeasures: a **semantic lock** (the `pending` status, which other operations respect: a pending order cannot be fulfilled), commutative updates (stock deltas rather than absolute values), and re-reading data at the pivot.
- **Timeouts.** A step that waits for something external (the payment webhook) needs a deadline after which the saga compensates. Without one, stock stays reserved forever.

### Orchestration vs choreography

**Choreography**: no coordinator. Each participant reacts to events and emits its own: Orders emits `order.placed`, Payments charges and emits `payment.captured` or `payment.declined`, Inventory listens for `payment.declined` and releases stock, Orders listens for both and updates the status.

**Orchestration**: one component, the orchestrator, owns the saga's state machine. It tells participants what to do (commands or calls), waits for their replies, and decides the next step or compensation. Its state is persisted (a saga table, or a workflow engine such as Temporal, Day 86).

| | Choreography | Orchestration |
| - | ------------ | ------------- |
| Coupling | participants know only events | the orchestrator knows every participant |
| Where is the flow? | spread over all consumers; reconstructed from logs and traces | in one place, readable as a state machine |
| Adding a step | another subscriber; the flow changes silently | edit the orchestrator |
| Failure handling and timeouts | each participant must handle its part | central: one place decides to compensate |
| Risk | cyclic event chains, nobody owns "the order process" | the orchestrator becomes a god service that contains everyone's logic |
| Good for | 2–3 steps, simple reactions | many steps, compensations, timeouts, business visibility |

Senior answer: choreography for simple reactions ("when an order is placed, send an email, update reporting"), orchestration for a business process with compensations and deadlines ("place, pay, ship, refund"). Stockroom's payment flow is the second kind.

### An orchestrated saga, measured

The second Code file runs an orchestrator whose state lives in `order_sagas`. Each step is a local transaction that also moves the state with a **guarded transition** (`UPDATE … WHERE state = <expected>`), so a repeated step changes nothing. The payment step calls a provider stub that dedupes by idempotency key, as real providers do. Results:

```text
o-1 (2 units, ok):        STOCK_RESERVED -> PAYMENT_CAPTURED -> COMPLETED
o-2 (3 units, declined):  STOCK_RESERVED -> COMPENSATING -> CANCELLED
o-3 (1 unit, crash):      STOCK_RESERVED -> CRASH(process died after the...) -> PAYMENT_CAPTURED -> COMPLETED
on_hand=7 (10 - 2 - 1 = 7)  ledger_sum=-3  provider_calls=4  distinct_charges=3
```

The crash happened after the provider charged and before the state was saved. The next run found the saga still in `STOCK_RESERVED`, called the provider again with the **same key**, got the **same** charge back (4 calls, 3 distinct charges), and moved on. The ledger invariant held: `on_hand` 7 equals 10 plus the movements' sum of −3 (reserve 2, reserve 3, return 3, reserve 1). Without the idempotency key, o-3 would have been charged twice.

## Code (20 min)

Install: `npm i pg amqplib && npm i -D tsx typescript @types/node @types/pg`. Postgres and RabbitMQ from the lab's compose file.

### 1. The outbox and the relay

```ts
// d123/outbox-demo.ts: orders + outbox rows in one transaction; relays publish to RabbitMQ; a consumer counts what arrives.
// Run: npx tsx d123/outbox-demo.ts [relays=2] [crashOnce=0]
import pg from 'pg';
import amqp from 'amqplib';

const RELAYS = Number(process.argv[2] ?? 2);
const CRASH_ONCE = process.argv[3] === '1';
const ORDERS = 500;
const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL ?? 'postgresql://stockroom:stockroom@localhost:5433/stockroom', max: 30 });
const conn = await amqp.connect(process.env.AMQP_URL ?? 'amqp://stockroom:stockroom@localhost:5673');

await pool.query(`
  drop table if exists d123_outbox, d123_orders;
  create table d123_orders (id uuid primary key default gen_random_uuid(), status text not null, total_minor int not null);
  create table d123_outbox (
    id           bigint generated always as identity primary key,
    event_id     uuid not null unique default gen_random_uuid(),   -- the message id consumers dedupe on
    type         text not null,
    aggregate_id uuid not null,
    payload      jsonb not null,
    created_at   timestamptz not null default now(),
    published_at timestamptz
  );
  create index d123_outbox_unpublished on d123_outbox (id) where published_at is null;   -- partial index: stays small
`);
const setup = await conn.createChannel();
await setup.assertExchange('d123.events', 'topic', { durable: true });
await setup.assertQueue('d123.check', { durable: true });
await setup.purgeQueue('d123.check');
await setup.bindQueue('d123.check', 'd123.events', 'order.*');

// --- the write side: state change and event in ONE transaction -------------------------------------------
async function placeAndPay(total: number) {
  const c = await pool.connect();
  try {
    await c.query('begin');
    const { rows } = await c.query("insert into d123_orders (status, total_minor) values ('pending', $1) returning id", [total]);
    const id = rows[0].id as string;
    await c.query("insert into d123_outbox (type, aggregate_id, payload) values ('order.placed', $1, $2)", [id, { orderId: id, total }]);
    await c.query('commit');
    await c.query('begin');                                            // a second, later transaction on the same order
    await c.query("update d123_orders set status = 'paid' where id = $1", [id]);
    await c.query("insert into d123_outbox (type, aggregate_id, payload) values ('order.paid', $1, $2)", [id, { orderId: id }]);
    await c.query('commit');
  } catch (e) { await c.query('rollback'); throw e; } finally { c.release(); }
}

// --- the relay -----------------------------------------------------------------------------------------
let crashed = false;
async function relayOnce(ch: amqp.ConfirmChannel, batch = 50): Promise<number> {
  const c = await pool.connect();
  try {
    await c.query('begin');
    const { rows } = await c.query(
      `select id, event_id, type, payload from d123_outbox
        where published_at is null order by id limit $1 for update skip locked`, [batch]);
    for (const r of rows) {
      ch.publish('d123.events', r.type, Buffer.from(JSON.stringify(r.payload)), {
        persistent: true, messageId: r.event_id, type: r.type, contentType: 'application/json',
      });
    }
    await ch.waitForConfirms();                                        // the broker has them
    if (CRASH_ONCE && !crashed && rows.length > 0) { crashed = true; throw new Error('relay crashed after publish, before commit'); }
    await c.query('update d123_outbox set published_at = now() where id = any($1)', [rows.map((r) => r.id)]);
    await c.query('commit');
    return rows.length;
  } catch (e) {
    await c.query('rollback');
    console.log(`relay: ${(e as Error).message} -> rolled back, rows stay unpublished`);
    return 0;
  } finally { c.release(); }
}

async function relayLoop(stop: () => boolean) {
  const ch = await conn.createConfirmChannel();
  while (!stop()) {
    const n = await relayOnce(ch);
    if (n === 0) await new Promise((r) => setTimeout(r, 50));          // poll interval when idle
  }
}

// --- the consumer: counts deliveries per event id and checks per-order ordering ------------------------------
const seen = new Map<string, number>();
const lastTypeByOrder = new Map<string, string>();
let inversions = 0;
const cons = await conn.createChannel();
await cons.consume('d123.check', (m) => {
  if (!m) return;
  const id = String(m.properties.messageId);
  seen.set(id, (seen.get(id) ?? 0) + 1);
  const { orderId } = JSON.parse(m.content.toString()) as { orderId: string };
  if (m.properties.type === 'order.placed' && lastTypeByOrder.get(orderId) === 'order.paid') inversions++;
  lastTypeByOrder.set(orderId, m.properties.type);
  cons.ack(m);
});

let done = false;
const relays = Array.from({ length: RELAYS }, () => relayLoop(() => done));
const t0 = Date.now();
await Promise.all(Array.from({ length: ORDERS }, (_, i) => placeAndPay(1000 + i)));
while (Number((await pool.query('select count(*) from d123_outbox where published_at is null')).rows[0].count) > 0) {
  await new Promise((r) => setTimeout(r, 50));
}
await new Promise((r) => setTimeout(r, 500));                         // let the last deliveries arrive
done = true;
await Promise.all(relays);

const total = Number((await pool.query('select count(*) from d123_outbox')).rows[0].count);
const delivered = [...seen.values()].reduce((a, b) => a + b, 0);
const lost = total - seen.size;
console.log(`relays=${RELAYS} crashOnce=${CRASH_ONCE} events=${total} delivered=${delivered} unique=${seen.size} lost=${lost} duplicates=${delivered - seen.size} paid-before-placed=${inversions} time=${Date.now() - t0}ms`);
await conn.close();
await pool.end();
```

The demo uses its own `d123_*` tables and `d123.*` exchange and queue, so it can run against the lab's database and broker without touching Stockroom's. Run each configuration:

```bash
npx tsx d123/outbox-demo.ts 1 0; npx tsx d123/outbox-demo.ts 2 0; npx tsx d123/outbox-demo.ts 4 0
npx tsx d123/outbox-demo.ts 2 1; npx tsx d123/outbox-demo.ts 1 1
```

```text
relays=1 crashOnce=false events=1000 delivered=1000 unique=1000 lost=0 duplicates=0 paid-before-placed=0 time=1725ms
relays=2 crashOnce=false events=1000 delivered=1000 unique=1000 lost=0 duplicates=0 paid-before-placed=0 time=1551ms
relays=4 crashOnce=false events=1000 delivered=1000 unique=1000 lost=0 duplicates=0 paid-before-placed=96 time=1375ms
relay: relay crashed after publish, before commit -> rolled back, rows stay unpublished
relays=2 crashOnce=true events=1000 delivered=1050 unique=1000 lost=0 duplicates=50 paid-before-placed=77 time=1707ms
relay: relay crashed after publish, before commit -> rolled back, rows stay unpublished
relays=1 crashOnce=true events=1000 delivered=1050 unique=1000 lost=0 duplicates=50 paid-before-placed=19 time=1730ms
```

Three more runs with two relays gave 24, 44 and 2 inversions: reordering with parallel relays is a matter of timing, so a test that passes once proves nothing. The "crash" is simulated by throwing inside the relay's transaction, which rolls back exactly as a killed process's transaction would.

### 2. An orchestrated saga

```ts
// d123/saga-demo.ts: an orchestrated order saga. State lives in a table; every step is idempotent;
// a crash between "payment captured" and "state saved" is resumed without charging twice.
import pg from 'pg';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL ?? 'postgresql://stockroom:stockroom@localhost:5433/stockroom' });
await pool.query(`
  drop table if exists d123_sagas, d123_movements, d123_products, d123_saga_orders cascade;
  create table d123_products (id int primary key, on_hand int not null check (on_hand >= 0));
  create table d123_saga_orders (id text primary key, product_id int not null, quantity int not null, status text not null);
  create table d123_movements (id bigint generated always as identity primary key, product_id int not null,
    delta int not null, reason text not null, order_id text, unique (order_id, reason));     -- one reserve + one release per order
  create table d123_sagas (order_id text primary key, state text not null, payment_id text, updated_at timestamptz not null default now());
  insert into d123_products values (1, 10);
`);

// A payment provider stub that honours idempotency keys, like real providers do.
const charges = new Map<string, { id: string; status: 'captured' | 'declined' }>();
let providerCalls = 0;
async function charge(idempotencyKey: string, amountMinor: number) {
  providerCalls++;
  const prior = charges.get(idempotencyKey);
  if (prior) return prior;                                                    // same key: same answer, no second charge
  const result = { id: `pay_${charges.size + 1}`, status: amountMinor > 50_000 ? 'declined' as const : 'captured' as const };
  charges.set(idempotencyKey, result);
  return result;
}

type State = 'STARTED' | 'STOCK_RESERVED' | 'PAYMENT_CAPTURED' | 'COMPLETED' | 'COMPENSATING' | 'CANCELLED';

/** Move the saga from `from` to `to` only if it is still in `from` (a guarded, idempotent transition). */
async function transition(c: pg.PoolClient, id: string, from: State, to: State, paymentId?: string) {
  const r = await c.query('update d123_sagas set state = $3, payment_id = coalesce($4, payment_id), updated_at = now() where order_id = $1 and state = $2',
    [id, from, to, paymentId ?? null]);
  return r.rowCount === 1;
}

async function tx<T>(fn: (c: pg.PoolClient) => Promise<T>) {
  const c = await pool.connect();
  try { await c.query('begin'); const out = await fn(c); await c.query('commit'); return out; }
  catch (e) { await c.query('rollback'); throw e; } finally { c.release(); }
}

/** One step of the orchestrator. Called again and again (by a loop, a job, or after a crash) until a final state. */
async function advance(orderId: string, opts: { crashAfterCharge?: boolean } = {}): Promise<State> {
  const { rows } = await pool.query('select s.state, o.product_id, o.quantity from d123_sagas s join d123_saga_orders o on o.id = s.order_id where s.order_id = $1', [orderId]);
  const { state, product_id: productId, quantity } = rows[0] as { state: State; product_id: number; quantity: number };
  switch (state) {
    case 'STARTED':                                                           // local transaction 1: reserve stock
      await tx(async (c) => {
        const r = await c.query('update d123_products set on_hand = on_hand - $2 where id = $1 and on_hand >= $2', [productId, quantity]);
        if (r.rowCount === 0) { await c.query("update d123_saga_orders set status = 'cancelled' where id = $1", [orderId]); await transition(c, orderId, 'STARTED', 'CANCELLED'); return; }
        await c.query("insert into d123_movements (product_id, delta, reason, order_id) values ($1, $2, 'order', $3)", [productId, -quantity, orderId]);
        await transition(c, orderId, 'STARTED', 'STOCK_RESERVED');
      });
      break;
    case 'STOCK_RESERVED': {                                                  // remote step: charge, outside any transaction
      const payment = await charge(`order-${orderId}`, quantity * 20_000);
      if (opts.crashAfterCharge) throw new Error('process died after the provider charged, before the state was saved');
      await tx((c) => payment.status === 'captured'
        ? transition(c, orderId, 'STOCK_RESERVED', 'PAYMENT_CAPTURED', payment.id)
        : transition(c, orderId, 'STOCK_RESERVED', 'COMPENSATING'));
      break;
    }
    case 'PAYMENT_CAPTURED':                                                  // local transaction 3: confirm
      await tx(async (c) => { await c.query("update d123_saga_orders set status = 'paid' where id = $1", [orderId]); await transition(c, orderId, 'PAYMENT_CAPTURED', 'COMPLETED'); });
      break;
    case 'COMPENSATING':                                                      // compensation: give the stock back, cancel
      await tx(async (c) => {
        const r = await c.query("insert into d123_movements (product_id, delta, reason, order_id) values ($1, $2, 'cancellation', $3) on conflict do nothing", [productId, quantity, orderId]);
        if (r.rowCount === 1) await c.query('update d123_products set on_hand = on_hand + $2 where id = $1', [productId, quantity]);
        await c.query("update d123_saga_orders set status = 'cancelled' where id = $1", [orderId]);
        await transition(c, orderId, 'COMPENSATING', 'CANCELLED');
      });
      break;
  }
  return (await pool.query('select state from d123_sagas where order_id = $1', [orderId])).rows[0].state;
}

async function start(orderId: string, quantity: number) {
  await tx(async (c) => {
    await c.query("insert into d123_saga_orders values ($1, 1, $2, 'pending')", [orderId, quantity]);
    await c.query("insert into d123_sagas (order_id, state) values ($1, 'STARTED')", [orderId]);
  });
}
async function runToEnd(orderId: string, crashOnce = false) {
  const trail: string[] = [];
  let crash = crashOnce;
  for (;;) {
    try {
      const s = await advance(orderId, { crashAfterCharge: crash });
      trail.push(s);
      if (s === 'COMPLETED' || s === 'CANCELLED') break;
    } catch (e) { trail.push(`CRASH(${(e as Error).message.slice(0, 22)}...)`); crash = false; }   // the next run resumes from the table
  }
  return trail.join(' -> ');
}

await start('o-1', 2); console.log('o-1 (2 units, ok):       ', await runToEnd('o-1'));
await start('o-2', 3); console.log('o-2 (3 units, declined): ', await runToEnd('o-2'));
await start('o-3', 1); console.log('o-3 (1 unit, crash):     ', await runToEnd('o-3', true));
const stock = (await pool.query('select on_hand from d123_products where id = 1')).rows[0].on_hand;
const ledger = (await pool.query('select coalesce(sum(delta), 0) as s from d123_movements')).rows[0].s;
console.log(`on_hand=${stock} (10 - 2 - 1 = 7)  ledger_sum=${ledger}  provider_calls=${providerCalls}  distinct_charges=${charges.size}`);
console.log('orders:', (await pool.query('select id, status from d123_saga_orders order by id')).rows.map((r) => `${r.id}=${r.status}`).join(' '));
await pool.end();
```

Run: `npx tsx d123/saga-demo.ts`. Output:

```text
o-1 (2 units, ok):        STOCK_RESERVED -> PAYMENT_CAPTURED -> COMPLETED
o-2 (3 units, declined):  STOCK_RESERVED -> COMPENSATING -> CANCELLED
o-3 (1 unit, crash):      STOCK_RESERVED -> CRASH(process died after the...) -> PAYMENT_CAPTURED -> COMPLETED
on_hand=7 (10 - 2 - 1 = 7)  ledger_sum=-3  provider_calls=4  distinct_charges=3
orders: o-1=paid o-2=cancelled o-3=paid
```

The `unique (order_id, reason)` on movements makes the compensation idempotent at the data level too: running `COMPENSATING` twice inserts the `cancellation` movement once and returns stock once.

## Build (20 min)

**Goal:** every order state change in Stockroom writes a versioned event to `outbox_events` in the same transaction; a single active relay in the worker publishes them to RabbitMQ and marks them; the after-commit enqueue of Day 85 is gone from the request path; and payment is driven by an orchestrated saga with a timeout and a compensation.

**Steps**

1. **Expand the outbox** (a Prisma migration, expand-only per Day 45): add `event_id uuid NOT NULL DEFAULT gen_random_uuid() UNIQUE`, `aggregate_type text`, `aggregate_id text`, `aggregate_version int`, and the partial index `outbox_events_unpublished ON outbox_events (id) WHERE published_at IS NULL`. Existing rows get an `event_id` from the default.
2. **Write the events.** The outbox repository's `append` takes `{ type, aggregateType, aggregateId, aggregateVersion, payload }`. `PlaceOrder` writes `order.placed`; `MarkOrderPaid` (the webhook, Day 115) writes `order.paid`; `CancelOrder` writes `order.cancelled`; `FulfilOrder` writes `order.fulfilled`. The version is the `Order` aggregate's version after the change (Day 115). Payloads carry `schemaVersion: 1`.
3. **The relay** `src/modules/events/outbox-relay.ts`, started by `src/worker.ts`: a dedicated `pg.Client` (not the Prisma pool) takes `pg_try_advisory_lock(hashtext('stockroom:outbox-relay'))`; only the instance holding it relays, the others retry the lock every 5 s. The loop selects 100 rows with `FOR UPDATE SKIP LOCKED`, publishes each with `persistent`, `mandatory`, `messageId = event_id`, `type`, headers `aggregate-id`, `aggregate-version`, waits for confirms (with `AbortSignal.timeout(5000)` around the wait), marks the batch and commits. A `return` (unroutable) fails the batch. When a batch is empty, it sleeps 200 ms, or less if a `LISTEN outbox` notification arrives (optional: an `AFTER INSERT … FOR EACH STATEMENT` trigger calling `pg_notify('outbox', '')`).
4. **Metrics** (Day 81): gauges `outbox_unpublished_events` and `outbox_oldest_unpublished_seconds`, a counter `outbox_published_total`. Put the "oldest" alert threshold (for example 60 s) into `docs/runbooks/` as a one-line note; Day 130 will turn it into a runbook.
5. **Remove the dual write.** Delete the after-commit `order-confirmation` enqueue from `PlaceOrder`: Day 122's `notifications` consumer does it now, driven by the outbox. Run the tests; fix the ones that asserted the enqueue in the use case.
6. **The payment saga** (orchestrated): an `order_sagas` table (`order_id` PK, `state`, `payment_intent_id`, `deadline_at`, `updated_at`), and `src/modules/orders/application/payment-saga.ts` with:
   - a consumer of `order.placed` (queue `payment-saga`, inbox consumer name `payment-saga`) that inserts the saga in `AWAITING_INTENT`, calls `PaymentGateway.createIntent` with the idempotency key `order-<id>` **outside** any transaction, and moves the saga to `AWAITING_PAYMENT` with `deadline_at = now() + 15 minutes`, or to `COMPENSATING` on a decline;
   - a consumer of `order.paid` that moves `AWAITING_PAYMENT` to `COMPLETED`;
   - a repeatable BullMQ job every minute that finds sagas past `deadline_at` in `AWAITING_PAYMENT` and moves them to `COMPENSATING`;
   - compensation: the existing `CancelOrder` use case (cancellation movements + `order.cancelled` in the outbox) with actor `system`, then `CANCELLED`. A cancel of an order that is already `cancelled` is a no-op success.
   Every transition is guarded (`WHERE state = <expected>`).
7. **The request path** now returns `201` with `status: "pending"` right after the commit; it no longer waits for the provider. Update the Day 114 HTTP test that expected `402 PAYMENT_DECLINED`: a declined order is now `cancelled` a moment later (poll `GET /v1/orders/:id`). Record the contract change in `openapi.yaml` and in `docs/adr/006-payment-saga.md` (context, decision, consequences: the client polls or listens on SSE, alternatives: synchronous authorisation).

**Acceptance criteria**

```bash
npm run worker &                                                       # logs "outbox relay: lock acquired"
for i in 1 2 3; do curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"lines":[{"productId":1,"quantity":1}]}' -o /dev/null -w '%{http_code}\n'; done      # 201 x3, each answered without waiting for payment
psql "$DATABASE_URL" -c "select type, aggregate_version, published_at is not null as published from outbox_events order by id desc limit 6"
#   order.paid / order.placed rows, all published within a second (the stub provider + webhook simulator from Day 69 pays them)
kill %1; curl … (place 2 more orders)                                  # relay down
psql "$DATABASE_URL" -c "select count(*) from outbox_events where published_at is null"   # 2
npm run worker &                                                       # the 2 are published; nothing older is republished
curl -s localhost:3000/metrics | grep outbox_                          # unpublished 0, oldest 0
# a declined order (the Day 114 stub declines amounts ending in 13): status pending, then cancelled, stock returned
psql "$DATABASE_URL" -c "select state, count(*) from order_sagas group by state"          # COMPLETED n, CANCELLED 1
npx vitest run                                                         # green after the step 5 and 7 test updates
```

<details>
<summary>Solution notes</summary>

```ts
// src/modules/events/outbox-relay.ts (the core loop; config, logger and metrics come from the composition root)
import pg from 'pg';
import type { ConfirmChannel } from 'amqplib';

const LOCK_KEY = "hashtext('stockroom:outbox-relay')";

export function createOutboxRelay(deps: {
  databaseUrl: string; channel: ConfirmChannel; exchange: string; batchSize: number;
  log: { info(o: object, m: string): void; error(o: object, m: string): void };
  onPublished(n: number): void;
}) {
  const client = new pg.Client({ connectionString: deps.databaseUrl });
  let stopping = false;
  let wake: (() => void) | null = null;

  async function publishBatch(): Promise<number> {
    await client.query('BEGIN');
    try {
      const { rows } = await client.query(
        `SELECT id, event_id, type, aggregate_id, aggregate_version, payload FROM outbox_events
          WHERE published_at IS NULL ORDER BY id LIMIT $1 FOR UPDATE SKIP LOCKED`, [deps.batchSize]);
      if (rows.length === 0) { await client.query('COMMIT'); return 0; }
      let returned: string | null = null;
      const onReturn = (m: { fields: { routingKey: string } }) => { returned = m.fields.routingKey; };
      deps.channel.on('return', onReturn);
      try {
        for (const r of rows) {
          deps.channel.publish(deps.exchange, r.type, Buffer.from(JSON.stringify(r.payload)), {
            persistent: true, mandatory: true, messageId: r.event_id, type: r.type, contentType: 'application/json',
            headers: { 'aggregate-id': r.aggregate_id, 'aggregate-version': r.aggregate_version },
          });
        }
        // Not Promise.race with a separate timeout promise: that promise would reject later with no handler
        // (an unhandled rejection) after the confirms won. Settling one promise twice is a harmless no-op.
        const timeout = AbortSignal.timeout(5000);
        await new Promise<void>((resolve, reject) => {
          timeout.addEventListener('abort', () => reject(new Error('confirm timeout')), { once: true });
          deps.channel.waitForConfirms().then(resolve, reject);
        });
      } finally { deps.channel.off('return', onReturn); }
      if (returned) throw new Error(`unroutable event type ${returned}: no binding matches`);
      await client.query('UPDATE outbox_events SET published_at = now() WHERE id = ANY($1)', [rows.map((r) => r.id)]);
      await client.query('COMMIT');
      deps.onPublished(rows.length);
      return rows.length;
    } catch (err) {
      await client.query('ROLLBACK');       // rows stay unpublished; whatever the broker already confirmed will be sent again
      throw err;
    }
  }

  return {
    async start() {
      await client.connect();
      await client.query('LISTEN outbox');
      client.on('notification', () => wake?.());
      while (!stopping) {
        const { rows } = await client.query(`SELECT pg_try_advisory_lock(${LOCK_KEY}) AS ok`);
        if (rows[0].ok) break;
        await new Promise((r) => setTimeout(r, 5000));                        // another worker is the relay
      }
      deps.log.info({}, 'outbox relay: lock acquired');
      let failures = 0;
      while (!stopping) {
        try {
          const n = await publishBatch();
          failures = 0;
          if (n === 0) await new Promise<void>((r) => { wake = r; setTimeout(r, 200); });
        } catch (err) {
          failures++;
          const delay = Math.random() * Math.min(30_000, 200 * 2 ** failures);  // full jitter (Day 125)
          deps.log.error({ err, failures, delay }, 'outbox relay: batch failed');
          await new Promise((r) => setTimeout(r, delay));
        }
      }
    },
    async stop() { stopping = true; wake?.(); await client.end(); },          // ending the session releases the advisory lock
  };
}
```

- **Measured**: two relays started against 250 unpublished rows: one logged "lock acquired", the other kept waiting; all 250 were published to `notifications` within 1.5 s. Then an unroutable row (`payment.weird`) failed the batch with "unroutable event type", three times with growing delays, and stayed unpublished; see the head-of-line pitfall below for the fix this sketch leaves out.
- **Why a dedicated `pg.Client`**: a session-level advisory lock belongs to one database connection. Taken through a pool, it would be held by whichever connection ran the query and released or kept unpredictably. The same connection also holds `LISTEN`.
- **The confirm timeout** uses `AbortSignal.timeout` only as a timer here; Day 125 generalises it.
- **Saga transitions** look like the demo's `transition()`; the consumer of `order.placed` is wrapped in the Day 122 runner, so a redelivered `order.placed` finds the saga row already present (`INSERT … ON CONFLICT DO NOTHING`) and continues from the stored state instead of starting over.
- **Choreography alternative** (write it in the ADR's alternatives): Payments reacts to `order.placed`, emits `payment.declined`; Inventory reacts and returns stock; Orders reacts and cancels. It works for these three steps, but the deadline (who cancels an order nobody paid?) has no natural owner, which is the usual reason to orchestrate.

</details>

## Pitfalls

- **Publishing inside the transaction** (before commit): phantom events when the transaction rolls back.
- **Publishing after commit without an outbox**: lost events whenever the process dies or the broker is down at the wrong moment.
- **Generating the message id at publish time**: every republish after a relay crash looks new to consumers, so their inbox cannot dedupe.
- **Assuming the relay preserves order**: several relays, or a single one after a crash, reorder events per aggregate; consumers need version guards.
- **A relay that reads with a cursor (`id > last_seen`)**: skips rows that commit late (the sequence gap of Day 106).
- **No monitoring of outbox age**: a dead relay looks like a quiet system until someone notices that nothing happened for a day.
- **One poison row blocking the outbox**: a row the broker refuses (unroutable type, oversized payload) fails its batch every time, and because the relay reads in id order, every later event waits behind it. Measured with the relay below: an unroutable `payment.weird` row failed three batches in 1.5 s while the backoff grew. Count attempts per row, move a row that keeps failing aside (`failed_at`, `last_error`) and alert, or bind an alternate exchange that catches unroutable messages.
- **Never deleting published rows**: the table and its index grow and every poll gets slower; updates leave dead tuples for vacuum.
- **Session advisory locks through a connection pool**: the lock follows a random pooled connection.
- **Compensations that can fail for business reasons** (refund rejected) with no plan for it; or compensations that are not idempotent (stock returned twice).
- **Sagas without deadlines**: a missing webhook leaves stock reserved forever.
- **Irreversible actions before the pivot** (an email "your order is confirmed" before the payment is captured).
- **Choreography for a long process**: nobody can say what state an order's process is in, and adding a step changes the flow without anyone noticing.

## Interview corner

**1. [J] What is the dual-write problem?**
Changing the database and publishing a message are two separate writes to two systems with no shared transaction. If you publish first and the commit fails, consumers react to a change that never happened; if you commit first and crash before publishing, the event is lost. Retrying in memory does not help, because the process can die during the retries.
*Follow-up: why not a distributed transaction (two-phase commit)?* Brokers and databases rarely support it together, it blocks on the coordinator, and it ties the availability of both systems together.

**2. [M] Explain the transactional outbox. What does it guarantee and what does it not?**
The event is inserted into an outbox table in the same transaction as the state change, so it exists if and only if the change committed. A relay reads unpublished rows, publishes them, waits for the broker's confirm and marks them published. It guarantees no phantom and no lost events. It does not guarantee exactly once or order: a relay crash after the confirm and before the mark republishes the batch (I measured 50 duplicates from one crash), and parallel relays reorder events of one aggregate (96 inversions with four relays). Consumers therefore dedupe and use versions.
*Follow-up: how does the relay find work without skipping rows?* It selects all unpublished rows each time with `FOR UPDATE SKIP LOCKED`, not "ids greater than the last seen", which would skip rows that commit late.

**3. [M] Polling relay, `LISTEN/NOTIFY` or CDC: how do you choose?**
Polling is simple and robust, costs a query per interval and adds up to that interval of latency. `LISTEN/NOTIFY` wakes the relay at commit, because notifications are sent only when the transaction commits, but notifications are not stored, so you keep polling as a fallback. CDC (Debezium on the write-ahead log) gives commit-ordered delivery without polling or per-row updates, but adds a pipeline and a replication slot to operate, and an abandoned slot makes the database keep WAL until the disk fills. I start with polling plus `NOTIFY` and move to CDC when volume or latency needs it.
*Follow-up: what do you monitor?* Unpublished count and the age of the oldest unpublished row.

**4. [M] What is a saga, and how is a compensation different from a rollback?**
A business transaction implemented as a sequence of local transactions, each committed on its own, with a compensating transaction for each step that can be undone. A rollback discards uncommitted changes nobody else saw. A compensation is a new transaction that semantically reverses a committed one whose effects others may already have seen: a cancellation stock movement and a refund, recorded in the history, rather than erasing the reservation.
*Follow-up: what isolation does a saga have?* None between steps; you use semantic locks such as a `pending` status, commutative updates and re-reads at the pivot.

**5. [S] Orchestration or choreography for Stockroom's place-and-pay flow?**
Orchestration. The flow has a compensation, a deadline (an unpaid order must be cancelled after 15 minutes) and a business owner who wants to see where each order is. An orchestrator with a persisted state machine puts that in one place, with guarded, idempotent transitions, and a timeout job. Choreography would work for the happy path, but the deadline has no natural owner and the flow would be spread over three consumers. I keep choreography for simple reactions such as notifications and reporting.
*Follow-up: what about a workflow engine?* Temporal gives durable state, timers and retries out of the box; for a single saga a table and a job are enough, for many long-running processes the engine pays for itself.

**6. [S] The process crashes after the payment provider charged the card and before the saga saved the new state. What happens?**
The saga is still in the state before the charge, so the next run calls the provider again. With an idempotency key derived from the order id, the provider returns the original charge instead of creating a new one, and the saga moves on; I measured 4 provider calls and 3 distinct charges for three orders, one of which crashed there. Without the key, the customer is charged twice. If the provider had no idempotency keys, I would record the intent before calling, and on resume query the provider for an existing charge with that reference before charging.
*Follow-up: where do irreversible steps go?* After the pivot: capture the payment, then send the confirmation email, never before.

**7. [S] Your outbox relay runs on three worker instances. What goes wrong, and how do you fix it?**
With `SKIP LOCKED` they do not block each other and nothing is lost, but they take different batches and race to the broker, so events of the same order arrive out of order, and each crash duplicates a batch. Fixes: elect one active relay with an advisory lock on a dedicated connection (ordering per aggregate except after crashes), or partition the outbox by a hash of the aggregate id so each relay owns its partitions; and in every case, consumers use version guards and an inbox. If throughput requires parallel relays, partitioning keeps per-aggregate order.
*Follow-up: why a dedicated connection for the advisory lock?* A session lock belongs to one connection; through a pool it is held by whichever connection happened to run the query.

**8. [S] How do the outbox and the inbox fit together end to end?**
Producer side: state change and event row in one transaction; a relay publishes at least once with a stable event id. Broker: durable, confirmed, `mandatory`. Consumer side: inbox claim and effect in one transaction, ack after commit, version guards for order, dead-lettering for permanent errors. If the consumer itself must publish, it writes to its own outbox in that same transaction. The result is effectively-once processing across services without a distributed transaction.
*Follow-up: what is the weakest link?* Side effects outside any database (emails, third-party calls), which need idempotency keys or accepted rare duplicates.

## In a real codebase

This repository has no outbox, because it does not publish events: it writes to its own database from Temporal workflows. Its workflows are, however, orchestrated sagas in all but name. A workflow in [src/temporal/workflows/bonds.workflow.ts](../../../../src/temporal/workflows/bonds.workflow.ts) declares each activity's `startToCloseTimeout` and retry policy (for example `retry: { maximumAttempts: 3 }`, and six attempts with exponential backoff for the unreliable ifb.ir source), and Temporal persists the workflow's progress, which is the role `order_sagas` plays in today's demo. What the repository does not need are compensations: its steps are idempotent writes of data fetched from outside (the header of [src/temporal/activities/seba.activities.ts](../../../../src/temporal/activities/seba.activities.ts) says a re-run "leaves unchanged rows untouched"), so a failed run is retried or resumed rather than undone. A saga needs compensations only when a committed step has an effect that must be reversed, such as reserved stock or a captured payment.

## Further reading

- Chris Richardson, "Transactional outbox" and "Saga" patterns: https://microservices.io/patterns/data/transactional-outbox.html and https://microservices.io/patterns/data/saga.html
- PostgreSQL documentation, `SELECT … FOR UPDATE SKIP LOCKED` (locking clause) and `NOTIFY`: https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE and https://www.postgresql.org/docs/current/sql-notify.html
- Hector Garcia-Molina and Kenneth Salem, "Sagas" (1987), the original paper: https://dl.acm.org/doi/10.1145/38713.38742

Next: [Day 124: CAP and consistency](day-124-cap-consistency.md)
