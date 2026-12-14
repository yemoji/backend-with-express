# Day 46: Prisma transactions, upserts, raw queries and the N+1 problem

**Day 46 · Phase 2: Data · Week 7 · Level: Mid**

## Goal

By the end of today you can:

- choose between nested writes, batch `$transaction([...])` and interactive transactions, set their timeouts, and write the Stockroom place-order transaction with Prisma;
- use `upsert`, `createMany`, `$queryRaw` and `Prisma.sql` correctly and safely;
- find an N+1 query problem by counting statements, and fix it with `select`/`include`, batching and aggregates.

## Recall (10 min)

1. (Yesterday) Why must the old and new versions of the application both work during a rolling deploy, and what pattern follows from it?
2. (Two days ago) What does Prisma generate when you rename a field, and what do you do about it?
3. (Fourteen days ago, Day 32) What belongs in a service, and what must never appear in one?

<details>
<summary>Answers</summary>

1. Old and new instances run at the same time against one schema, so each migration must be compatible with both: expand, migrate, contract.
2. A `DROP COLUMN` plus `ADD COLUMN`, which loses the data; write `ALTER TABLE … RENAME COLUMN` by hand with `--create-only`, or keep the database name with `@map`.
3. Business rules, orchestration, transaction boundaries; never `express`, `req`/`res` or status codes.

</details>

## Concept (25 min)

All behavior below was executed with Prisma 6.19 against PostgreSQL (query counts are `SELECT` statements Prisma logged for each call).

### Three kinds of transaction

**1. Nested writes** (an implicit transaction). A single call that creates or updates related records runs in one transaction automatically: `order.create({ data: { …, items: { create: [...] } } })` either writes the order and all lines or nothing.

**2. Batch (sequential) transactions**: an array of independent operations known in advance, executed in one transaction, in order:

```ts
const [product, movement] = await prisma.$transaction([
  prisma.product.update({ where: { id: 1 }, data: { onHand: { decrement: 1 } } }),
  prisma.stockMovement.create({ data: { productId: 1, delta: -1, reason: 'order' } }),
]);
```

Use it when no step depends on the *result* of an earlier one (this repository uses it for bond trade batches). It cannot contain logic between steps.

**3. Interactive transactions**: a callback receives a transaction client `tx`; you can read, decide and write, and the transaction commits when the callback resolves and rolls back when it throws:

```ts
const order = await prisma.$transaction(async (tx) => {
  for (const line of sortedLines) {
    const { count } = await tx.product.updateMany({
      where: { id: line.productId, onHand: { gte: line.quantity } },          // conditional: the database decides
      data: { onHand: { decrement: line.quantity }, version: { increment: 1 } },
    });
    if (count === 0) throw new ConflictError('INSUFFICIENT_STOCK', `Not enough stock for product ${line.productId}`);
  }
  return tx.order.create({ data: { customerId, totalMinor, items: { create: lines } }, select: { id: true } });
}, { isolationLevel: 'ReadCommitted', maxWait: 5_000, timeout: 10_000 });
```

I ran this: a valid order committed and decremented stock; an order for more than the stock threw inside the callback, and afterwards the order count and the product's `onHand` were **unchanged** (rolled back).

Rules for interactive transactions:

- **Use `tx`, never the outer `prisma`, inside the callback.** A call on `prisma` runs on a different connection, outside the transaction; with a small pool it can also deadlock waiting for a connection that the transaction itself holds.
- **Options**: `isolationLevel` (`ReadCommitted`, `RepeatableRead`, `Serializable`), `maxWait` (how long to wait for a connection to start, default 2 s) and `timeout` (how long the transaction may run, default 5 s). When the timeout passes, Prisma rolls back and further calls on `tx` fail with **`P2028` "Transaction already closed"**: I made a transaction sleep 1.2 s with `timeout: 500` and got exactly that error.
- **Keep them short**, with no HTTP calls, emails or file work inside (Day 40). Everything you can compute or validate, do before `$transaction`.
- **Retry** the whole callback on **`P2034`** ("transaction failed due to a write conflict or a deadlock"), which Prisma raises for `40001`/`40P01`. A small helper with bounded retries and jitter (the `withTransaction` of Day 40, now in Prisma form).
- Lock order: sort the product ids before the loop so concurrent orders cannot deadlock (Day 41).
- You can still use raw SQL inside: `tx.$queryRaw` `` `select … for update` `` worked in my run and returned the locked row.

### Upsert and bulk writes

```ts
await prisma.product.upsert({
  where: { sku: 'PIN-1' },
  create: { sku: 'PIN-1', name: 'Pin', priceMinor: 20 },
  update: { priceMinor: 20 },
  select: { id: true },
});
```

Two concurrent identical upserts both returned `id: 6`: no duplicate and no unique-violation error. Prisma uses a native `INSERT … ON CONFLICT DO UPDATE` when the `where` is a single unique field that also appears in `create`, and there are no nested writes; otherwise it falls back to "select, then insert or update" in the client, which **can race** and raise `P2002` under concurrency (handle by retrying the upsert once).

> Verify: the exact conditions under which Prisma uses a native database upsert are listed in the Prisma documentation ("Database upserts"); confirm them for your version.

`createMany({ data: [...], skipDuplicates: true })` is one `INSERT` (`ON CONFLICT DO NOTHING` with `skipDuplicates`); `createManyAndReturn` returns the rows (PostgreSQL). `updateMany`/`deleteMany` return counts. Bulk operations are what you want for sync jobs: thousands of rows in one statement instead of thousands of calls.

### Raw queries

When the query builder cannot express it (window functions, `FOR UPDATE SKIP LOCKED`, `ON CONFLICT` with conditions, lateral joins):

```ts
const rows = await prisma.$queryRaw<{ sku: string; onHand: number }[]>`
  SELECT sku, on_hand AS "onHand" FROM products WHERE on_hand >= ${minimum} ORDER BY id`;   // ${} becomes a bound parameter ($1)

const ids = [1, 2, 3];
await prisma.$queryRaw(Prisma.sql`SELECT * FROM products WHERE id IN (${Prisma.join(ids)})`);   // list → one placeholder per element
```

The tagged template turns every `${…}` into a **bound parameter**, so it is injection-safe (Day 43). `Prisma.sql` and `Prisma.join` build fragments safely. `$queryRawUnsafe(string, ...params)` and `Prisma.raw` take text and are only safe if *you* guarantee the text is not influenced by input. Pitfalls: SQL `count(*)` and `sum(bigint)` come back as JavaScript **`bigint`** (cast in SQL with `::int`, or convert); column aliases are your responsibility (no model mapping), so map to your domain types in the repository.

### The N+1 problem

An **N+1** is "one query to get N parents, then one query per parent to get its children": 1 + N round trips for what could be 2. It looks innocent in code:

```ts
const orders = await prisma.order.findMany();                    // 1 query
for (const order of orders) {
  order.items = await prisma.orderItem.findMany({ where: { orderId: order.id } });   // N queries
}
```

I counted the `SELECT` statements Prisma logged with 20 orders of 3 items each:

| Approach | SELECT statements |
| -------- | ----------------- |
| Loop: one query per order for its items | **21** (1 + 20) |
| Loop two levels deep (items, then each item's product), 5 orders | **21** (1 + 5 + 15) |
| `include: { items: true }` | **2** |
| `include: { items: { include: { product: true } } }` | **3** (one per relation level) |
| `select` with nested `select` (only needed columns) | **3** |
| Manual batching: orders, then `orderItem.findMany({ where: { orderId: { in: ids } } })` | **2** |
| `select: { _count: { select: { items: true } } }` | **1** (a counting subquery, no children loaded) |

Why it matters: each query is a network round trip (about 0.5 ms inside a data center, 20 ms across regions) plus parsing and planning; a list of 100 with two nested levels is 300 queries instead of 3, and each holds a pooled connection, so the pool saturates and *every* endpoint slows down. N+1 is invisible with 5 rows in development and a production incident with 5,000.

**How to find it**: log queries in development (`prisma.$on('query', …)` as above), count statements per request in tests (assert "at most 3 queries to list orders"), and watch for request latency that grows linearly with the page size or `pg_stat_statements` showing the same statement executed thousands of times per minute with different parameters.

**How to fix it**:

1. **`include`/`select` the relations**: Prisma batches them with `WHERE parent_id IN (…)` per level (2 or 3 queries total, as measured). Prefer `select` so you fetch only the columns you return.
2. **Batch manually** with `in` when relations are not modeled, then group in memory (a `Map` by parent id).
3. **Aggregate in the database** (`_count`, `groupBy`, `$queryRaw`) instead of loading children to count them.
4. **Join strategy**: Prisma can also fetch relations with a single SQL join (`relationLoadStrategy: 'join'`). In 6.19 it was not enabled by default: the option was rejected as an unknown argument, so it needs the `relationJoins` preview feature; check your version.
5. **DataLoader** (Day 109) batches per-request lookups automatically in GraphQL-style resolvers.

The opposite extreme also hurts: `include` of large collections multiplies payload size (every order drags all its lines), and a single huge query loads and parses everything *synchronously in Node*, blocking the event loop (CLAUDE.md for this repository: "Prisma parses a response in one synchronous step, so large reads go in batches"). Always bound the page size, select needed fields only, and for very large reads fetch in batches (this repository loads all funds "75 funds at a time") and yield between batches.

## Code

`src/modules/orders/orders.repository.prisma.ts` (the place-order part):

```ts
import { Prisma, type PrismaClient } from '@prisma/client';

import { AppError, ConflictError } from '../../lib/errors.js';

export interface PlaceOrderInput { customerId: string; idempotencyKey?: string; lines: { productId: number; quantity: number }[] }

export class PrismaOrdersRepository {
  constructor(private readonly prisma: PrismaClient) {}

  async place(input: PlaceOrderInput, retries = 3): Promise<{ id: string; totalMinor: number }> {
    const lines = [...input.lines].sort((a, b) => a.productId - b.productId);          // lock order: no deadlocks between orders
    for (let attempt = 0; ; attempt++) {
      try {
        return await this.prisma.$transaction(async (tx) => {
          const products = await tx.product.findMany({ where: { id: { in: lines.map((l) => l.productId) } }, select: { id: true, priceMinor: true } });
          if (products.length !== lines.length) throw new AppError(422, 'UNKNOWN_PRODUCT', 'One or more products do not exist');
          const price = new Map(products.map((p) => [p.id, p.priceMinor]));

          for (const line of lines) {
            const { count } = await tx.product.updateMany({
              where: { id: line.productId, onHand: { gte: line.quantity } },
              data: { onHand: { decrement: line.quantity }, version: { increment: 1 } },
            });
            if (count === 0) throw new ConflictError('INSUFFICIENT_STOCK', `Not enough stock for product ${line.productId}`);
          }

          const totalMinor = lines.reduce((sum, l) => sum + l.quantity * price.get(l.productId)!, 0);
          const order = await tx.order.create({
            data: {
              customerId: input.customerId, totalMinor, idempotencyKey: input.idempotencyKey,
              items: { create: lines.map((l) => ({ productId: l.productId, quantity: l.quantity, unitPriceMinor: price.get(l.productId)! })) },
            },
            select: { id: true, totalMinor: true },
          });
          await tx.stockMovement.createMany({ data: lines.map((l) => ({ productId: l.productId, delta: -l.quantity, reason: 'order', orderId: order.id })) });
          return order;
        }, { isolationLevel: 'ReadCommitted', maxWait: 5_000, timeout: 10_000 });
      } catch (err) {
        if (err instanceof Prisma.PrismaClientKnownRequestError && err.code === 'P2034' && attempt < retries) continue;   // write conflict or deadlock: retry the whole transaction
        if (err instanceof Prisma.PrismaClientKnownRequestError && err.code === 'P2002' && input.idempotencyKey) {          // same (customer, key) already stored: replay
          const existing = await this.prisma.order.findFirst({ where: { customerId: input.customerId, idempotencyKey: input.idempotencyKey }, select: { id: true, totalMinor: true } });
          if (existing) return existing;
        }
        throw err;
      }
    }
  }
}
```

A query counter for tests:

```ts
export function countSelects(prisma: PrismaClient & { $on: Function }) {
  let n = 0;
  (prisma as any).$on('query', (e: { query: string }) => { if (/^\s*SELECT/i.test(e.query)) n++; });
  return { reset: () => { n = 0; }, get: () => n };
}
```

(The client must be created with `log: [{ emit: 'event', level: 'query' }]`.)

## Build (20 min)

**Goal:** place orders with an interactive transaction, then reproduce and fix an N+1 on the order list.

**Steps**

1. Implement `PrismaOrdersRepository.place` (above) and use it from the orders service when `REPOSITORY=prisma`. Keep the behavior of the earlier checks: `POST /v1/orders` returns 201 + `Location`, `409 INSUFFICIENT_STOCK` with nothing changed, `422 UNKNOWN_PRODUCT`, and idempotency via `Idempotency-Key` (now also guaranteed by the unique `(customer_id, idempotency_key)` index: the P2002 branch).
2. Add `GET /v1/orders` (cursor-paginated by `(created_at, id)`), returning `{ items: [{ id, status, totalMinor, createdAt, lines: [{ sku, quantity, unitPriceMinor }] }], nextCursor }`.
3. **First write it naively** (loop with a query per order for its lines and a query per line for the product SKU). Seed 50 orders of 3 lines. Log queries, record the number of `SELECT`s for `limit=50` in `notes/day-046.md`, and time the request.
4. **Fix it** with one `findMany` using `select` with nested relations. Record the new count and time. Write a test that creates 50 orders and asserts that listing them uses **at most 3 SELECTs** using `countSelects`, and that the naive version would fail the same test.
5. Add `GET /v1/orders/summary` returning per-product units sold using `groupBy` (one query), and an order count per customer using `_count`.
6. Create `scripts/place-order-failure.mjs`: place an order whose second line has insufficient stock and assert the product stock, the orders table and the movements table are all unchanged (the transaction rolled back).
7. Create a raw-query endpoint (dev only) `GET /_debug/low-stock?max=5` using `$queryRaw` with a bound parameter and show that `count(*)` returns a `bigint` until you cast it with `::int`. Try `?max=5;drop table products` and show it fails to parse as a number (and is also validated at the edge).
8. Make the transaction time out on purpose (`timeout: 200` with a `pg_sleep(1)` inside) and show `P2028`; map `P2028` and `P2034` to `503 TRANSACTION_FAILED` with `Retry-After: 1` in the repository's error translation.

**Acceptance criteria**

```bash
curl -s -X POST localhost:3000/v1/orders -H 'Content-Type: application/json' -H "Authorization: ..." -d '{"items":[{"productId":1,"quantity":2},{"productId":2,"quantity":1}]}' | jq '{id,status,totalMinor}'
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/orders -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":1},{"productId":2,"quantity":999999}]}'   # 409, stock of product 1 unchanged
node scripts/place-order-failure.mjs                                   # rolled back: stock, orders, movements unchanged
# N+1 evidence in notes/day-046.md:
#   naive:  1 + 50 + 150 = 201 SELECTs for limit=50      fixed: 3 SELECTs (orders, items, products)
npx tsx scripts/orders-query-count.test.mjs                            # naive fails the "<= 3" assertion, fixed passes
curl -s "localhost:3000/v1/orders/summary" | jq '.[0]'                  # {productId, unitsSold} from one groupBy query
curl -s "localhost:3000/_debug/low-stock?max=5" | jq '.[0]'             # a row; count column is a number after ::int
```

<details>
<summary>Solution</summary>

The naive and fixed list implementations:

```ts
// naive: 1 + N + N*M queries
async listNaive(limit: number) {
  const orders = await this.prisma.order.findMany({ orderBy: [{ createdAt: 'desc' }, { id: 'desc' }], take: limit });
  const out = [];
  for (const o of orders) {
    const items = await this.prisma.orderItem.findMany({ where: { orderId: o.id } });
    const lines = [];
    for (const it of items) {
      const product = await this.prisma.product.findUnique({ where: { id: it.productId }, select: { sku: true } });
      lines.push({ sku: product!.sku, quantity: it.quantity, unitPriceMinor: it.unitPriceMinor });
    }
    out.push({ id: o.id, status: o.status, totalMinor: o.totalMinor, createdAt: o.createdAt.toISOString(), lines });
  }
  return out;
}

// fixed: 3 queries, only the columns returned
async list(limit: number, after?: { createdAt: Date; id: string }) {
  const rows = await this.prisma.order.findMany({
    where: after ? { OR: [{ createdAt: { lt: after.createdAt } }, { createdAt: after.createdAt, id: { lt: after.id } }] } : undefined,
    orderBy: [{ createdAt: 'desc' }, { id: 'desc' }],
    take: limit + 1,
    select: { id: true, status: true, totalMinor: true, createdAt: true, items: { select: { quantity: true, unitPriceMinor: true, product: { select: { sku: true } } } } },
  });
  return rows.map((o) => ({ id: o.id, status: o.status, totalMinor: o.totalMinor, createdAt: o.createdAt.toISOString(),
    lines: o.items.map((i) => ({ sku: i.product.sku, quantity: i.quantity, unitPriceMinor: i.unitPriceMinor })) }));
}
```

Expected counts: for 50 orders × 3 lines the naive version issues `1 + 50 + 150 = 201` SELECTs; the fixed one issues 3 (orders; items `WHERE order_id IN (…)`; products `WHERE id IN (…)`). The keyset `where` mirrors Day 30: strictly older than the cursor, with the id as tie-breaker.

`scripts/place-order-failure.mjs` (against the running API):

```js
const base = process.env.BASE_URL ?? 'http://localhost:3000/v1';
const get = async (p) => (await fetch(base + p)).json();
const before = { p1: (await get('/products/1')).onHand, orders: (await get('/orders?limit=100')).items.length, moves: (await get('/products/1/movements?limit=100')).items.length };
const res = await fetch(`${base}/orders`, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ items: [{ productId: 1, quantity: 1 }, { productId: 2, quantity: 999999 }] }) });
const after = { p1: (await get('/products/1')).onHand, orders: (await get('/orders?limit=100')).items.length, moves: (await get('/products/1/movements?limit=100')).items.length };
console.log('status', res.status);
console.log(JSON.stringify(before) === JSON.stringify(after) ? 'rolled back: nothing changed' : `NOT ATOMIC: ${JSON.stringify({ before, after })}`);
process.exit(res.status === 409 && JSON.stringify(before) === JSON.stringify(after) ? 0 : 1);
```

Raw query with the cast:

```ts
const rows = await prisma.$queryRaw<{ id: number; sku: string; on_hand: number; movements: number }[]>`
  SELECT p.id, p.sku, p.on_hand, (SELECT count(*) FROM stock_movements m WHERE m.product_id = p.id)::int AS movements
  FROM products p WHERE p.on_hand <= ${max} ORDER BY p.on_hand, p.id`;
```

Without `::int` the `movements` field would be a `bigint` and `res.json` would throw (Day 18).

Error mapping for transaction failures:

```ts
if (err instanceof Prisma.PrismaClientKnownRequestError && (err.code === 'P2028' || err.code === 'P2034')) {
  throw new AppError(503, 'TRANSACTION_FAILED', 'The operation could not be completed; try again', { headers: { 'Retry-After': '1' } });
}
```

</details>

## Pitfalls

- **Using `prisma` instead of `tx` inside the callback.** The call escapes the transaction; with a small pool it can deadlock.
- **Slow work inside an interactive transaction** (HTTP, files, big computations): timeouts (`P2028`) and held locks.
- **Not retrying `P2034`.** Write conflicts and deadlocks are expected under load.
- **Assuming upsert is always atomic.** Only the native single-unique-field form is.
- **`update` where `updateMany` is meant**, or a conditional write whose `count` is ignored.
- **N+1 loops** hidden in services, mappers and serializers (a function that "just fetches the SKU" per line).
- **`include` of everything**: wide payloads, accidental exposure of fields, large synchronous parses. Use `select`.
- **Counting by loading** (`(await findMany()).length`) instead of `count` or `_count`.
- **`count(*)` from raw SQL returning `bigint`** and crashing `JSON.stringify`.
- **Raw SQL built by concatenation** (`$queryRawUnsafe` with input).
- **Huge `createMany` payloads** that exceed the parameter limit (PostgreSQL allows 65,535 parameters per statement): batch the inserts.
- **Unbounded `findMany`** in a request handler.
- **Assuming a `$transaction([...])` batch can use results of earlier operations.** It cannot; use the interactive form.

## Interview corner

**1. [J] What is the N+1 query problem and how do you fix it?**
Fetching a list with one query and then running one extra query per item to get related data, giving 1 + N round trips. Fix it by fetching the relations in bulk (`include`/`select` in the ORM, a `WHERE parent_id IN (…)` batch, or a SQL join), by aggregating in the database, and by counting queries in tests so it cannot return.
*Follow-up: how do you notice it?* Query logs showing repeated similar statements, latency growing with page size, and `pg_stat_statements` counts.

**2. [J] What is a database transaction in Prisma terms, and what are the options?**
Nested writes run in an implicit transaction; `$transaction([ops])` runs a fixed list of independent operations atomically; `$transaction(async (tx) => { … })` is the interactive form for logic between steps. The interactive form needs `tx` for every call and has `timeout`, `maxWait` and `isolationLevel` options.
*Follow-up: what happens if the callback throws?* The transaction rolls back and the error propagates.

**3. [M] How do you prevent overselling with Prisma?**
Inside an interactive transaction, a conditional `updateMany` per line (`where: { id, onHand: { gte: quantity } }`, `data: { onHand: { decrement: quantity } }`) and a check that `count` is 1; if not, throw so the whole transaction rolls back; lines ordered by product id to avoid deadlocks; a `CHECK (on_hand >= 0)` as the backstop; retries on `P2034`.
*Follow-up: why `updateMany` rather than `update`?* `update` throws `P2025` when the row does not match the condition; `updateMany` returns a count that I can check and turn into a domain error.

**4. [M] When do you use `$queryRaw`, and how do you keep it safe?**
For queries the builder cannot express: window functions, `FOR UPDATE SKIP LOCKED`, bulk upserts with conditions, complex aggregates. I use the tagged template so `${}` values are bound parameters, `Prisma.join` for lists, never `$queryRawUnsafe` with input, cast `count(*)` to int, and keep raw SQL inside repositories with tests.
*Follow-up: what is `Prisma.raw`?* It injects text verbatim; only for fragments I fully control (an allowlisted column name).

**5. [M] An endpoint that lists 100 orders takes 800 ms and gets slower as pages grow. How do you diagnose it?**
Log the queries for one request: if I see 1 + 100 (or 1 + 100 + 300) statements it is N+1. Fix with nested `select`, check that the page size is bounded, verify indexes on the foreign keys (`order_items.order_id`), and look at the generated plan with `EXPLAIN`. Then add a test that asserts the query count.
*Follow-up: and if the query count is already 3?* Look at the database time per query (missing index, large offset), payload size and serialization cost.

**6. [S] Design the order-placement transaction for correctness and throughput.**
One short interactive transaction: sorted conditional stock updates, the order and lines through a nested create, movements via `createMany`, an outbox event row, commit; everything non-database (payment, email) after commit through the outbox or a queue. Idempotency by a unique `(customer, key)` constraint with a replay path on `P2002`. Retries on `P2034`. Isolation `ReadCommitted` is enough because the decisions are inside conditional updates. Under hot-row contention, shard stock rows or serialize per product through a queue. Observability: transaction duration histogram, retry counter, lock wait time, plus a test that fires parallel orders and verifies the ledger and counters reconcile.
*Follow-up: why not `Serializable`?* It would also be correct but aborts more under contention and needs retries everywhere; conditional updates give the same guarantee with less cost for this invariant.

**7. [S] Prisma's interactive transactions hold a pooled connection for their whole duration. What does that imply for capacity?**
Each in-flight transaction occupies one connection, so peak concurrent transactions are bounded by the pool size; long or slow transactions reduce throughput for everyone, and nested use of the outer client inside a callback can deadlock the pool. Budget: pool size ≥ expected concurrent transactions plus read traffic, keep transactions in the low tens of milliseconds, use timeouts, monitor pool wait, and move non-transactional work outside. Behind PgBouncer in transaction mode interactive transactions still work because the whole transaction stays on one server connection.
*Follow-up: how would you reduce connection holding time?* Do reads and validation before opening the transaction, avoid per-row round trips inside it (batch with `createMany`), and keep external calls out.

## In a real codebase

The repository shows both halves of today's lesson, in opposite directions. **Transactions**: [src/temporal/activities/bonds.activities.ts](../../../../src/temporal/activities/bonds.activities.ts) uses the batch form, `prisma.$transaction([ createMany({ skipDuplicates: true }), ...existingRows.map(update) ])`, to apply one bond's trade batch atomically, and [src/modules/diagnostics/diagnostics.service.ts](../../../../src/modules/diagnostics/diagnostics.service.ts) uses an interactive transaction with explicit `{ timeout, maxWait }` options and `SET TRANSACTION READ ONLY`/`SET LOCAL statement_timeout`: the options and the "use `tx`" rule of this lesson, for protection rather than for atomicity. **Raw queries**: `Prisma.sql` with `Prisma.join(batch)` in `analytics-holders.ts` is the safe-fragment form from the Concept section. **N+1 and its opposite**: this analytics service reads large series, where the danger is not one query per row but one *huge* query. CLAUDE.md §6 records the policy: "Keep the event loop free: Prisma parses a response in one synchronous step, so large reads go in batches", with the fund history tables read "75 funds at a time" through `loadFundSeries`/`readFundRows` and a loop that "can run more than ~50 ms awaits `yielder()`". The pieces of the lesson combine: bounded batches avoid both N+1 round trips and the single giant parse, and the `getAsOf()` raw query exists because the generated SQL for `aggregate` was wrong for the index. The service has no equivalent of the stock-decrement transaction, since it has no concurrent read-modify-write flows.

## Further reading

- Prisma documentation, Transactions and batch queries: https://www.prisma.io/docs/orm/prisma-client/queries/transactions
- Prisma documentation, Raw queries (`$queryRaw`, `Prisma.sql`): https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries
- Prisma documentation, "Query optimization and performance" (N+1): https://www.prisma.io/docs/orm/prisma-client/queries/query-optimization-performance
