# Day 49: Review and Lab 5 (Week 7)

**Day 49 · Phase 2: Data · Week 7 · Level: Mid**

Today you consolidate Days 43–48 and finish **Lab 5**: Stockroom runs on PostgreSQL through Prisma, and you **prove** that order placement is safe when 50 requests race for 10 units.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–50 | Lab 5: run the concurrency proof with the right strategy, then with the broken ones |
| 50–55 | Write down what each broken strategy did and why |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- show a Stockroom whose repositories use Prisma, with migrations as the schema source of truth, a unit of work, and contract tests;
- demonstrate, with a script, that parallel orders never oversell and that the ledger equals the counter, and show the same script catching a naive implementation;
- explain each technique (conditional update, row lock, version check) and when to choose it.

## Explain these out loud (60–90 seconds each)

1. SQL injection: how it works, parameters versus allowlists, and the layered defense of the diagnostics endpoint (Day 43).
2. Pool sizing, pool exhaustion and connection leaks (Day 43).
3. What `schema.prisma` can and cannot express; `select` versus `include` (Day 44).
4. `migrate dev` versus `migrate deploy` versus `db push`; expand / migrate / contract (Day 45).
5. Interactive transactions, `P2034`, N+1 and its fixes (Day 46).
6. The repository pattern, the unit of work and contract tests (Day 47); SQL versus NoSQL (Day 48).

## Quiz (15 questions)

**1. [J]** Why can `ORDER BY $1` not work, and what do you do?

<details><summary>Answer</summary>

Placeholders carry values, not identifiers; the SQL structure is parsed before values are bound. Map the client's choice through an allowlist to a fixed fragment and put only that into the query text.

</details>

**2. [J]** What does `pool.query` do versus `pool.connect()`?

<details><summary>Answer</summary>

`pool.query` checks out a connection, runs one statement and returns it; `pool.connect()` gives you a client that you keep for several statements (a transaction) and must `release()`.

</details>

**3. [J]** What does `prisma migrate deploy` do, and what must you never do to an applied migration?

<details><summary>Answer</summary>

It applies pending committed migrations in order (no generation, no prompts, no reset). Never edit an applied migration: its checksum is recorded and deploys would fail or environments diverge; add a new migration.

</details>

**4. [J]** What is the N+1 problem?

<details><summary>Answer</summary>

One query for N parents plus one query per parent for related data: 1 + N round trips. Fix with batched relation loading (`select`/`include`), `IN` batching, aggregates or joins.

</details>

**5. [M]** Why is the pool size not simply "as big as possible"?

<details><summary>Answer</summary>

PostgreSQL has a hard connection limit and each connection is a server process using memory; beyond the cores and disks the database can use, more connections only queue inside the database and add contention. Total connections are instances × pool size. A small pool with queuing usually performs better.

</details>

**6. [M]** A Prisma `update` call throws `P2025`; an `updateMany` returns `{ count: 0 }`. Which would you use for an optimistic-lock write and why?

<details><summary>Answer</summary>

`updateMany({ where: { id, version } })`: a stale version is an expected outcome and appears as `count: 0`, which you translate to `412`; `update` would throw `P2025` for a condition mismatch, mixing it up with "not found".

</details>

**7. [M]** How do you rename a column with no downtime?

<details><summary>Answer</summary>

Expand (add the new column, keep both in sync with a trigger or dual writes), backfill, deploy code using the new column, enforce `NOT NULL` safely, then contract (drop the trigger and old column) after no running version uses it.

</details>

**8. [M]** What can you not put in a Prisma schema, and where does it go?

<details><summary>Answer</summary>

`CHECK` constraints, partial and expression indexes, triggers, identity columns. They go into hand-written SQL in a migration file committed with the schema change.

</details>

**9. [M]** A transaction callback calls `prisma.product.update(...)` instead of `tx.product.update(...)`. What happens?

<details><summary>Answer</summary>

The call runs on another connection outside the transaction (it is not rolled back with it and cannot see uncommitted changes); with a small pool it can deadlock waiting for a connection the transaction itself holds.

</details>

**10. [M]** Why sort product ids before updating the stock of the lines of an order?

<details><summary>Answer</summary>

A consistent lock order makes deadlock cycles between concurrent orders impossible.

</details>

**11. [M]** What does a contract test suite protect you from?

<details><summary>Answer</summary>

Silent divergence between implementations of the same interface (in-memory fake, `pg`, Prisma): it runs identical assertions against each.

</details>

**12. [S]** An order endpoint oversells under load although it uses a transaction. List the likely causes.

<details><summary>Answer</summary>

Read-then-write inside the transaction at READ COMMITTED (both read the same stock); using the outer client instead of `tx` for the write; no `CHECK`; the update not conditional; multiple instances using in-memory stock; an idempotency or retry path that applies the effect twice; a cache served as the source of truth for stock.

</details>

**13. [S]** You find 800 connections in `pg_stat_activity`, many `idle in transaction`. Diagnose and fix.

<details><summary>Answer</summary>

Too many instances × pool max and/or leaked or long-held transactions. Find the oldest `xact_start` and the queries; check code paths missing `release`/`finally`, remote calls inside transactions and pool sizes; fix the code, set `idle_in_transaction_session_timeout` and `connectionTimeoutMillis`, reduce pool sizes, add PgBouncer, add pool and transaction metrics with alerts.

</details>

**14. [S]** Should Stockroom store product activity logs in MongoDB?

<details><summary>Answer</summary>

Not by default: the activity is already in `stock_movements` (append-only, relational, joined to products and orders). A second datastore adds operations and consistency work; use `jsonb` columns or a partitioned table first, and add a separate store only for a measured need, fed through an outbox.

</details>

**15. [S]** Describe the test that proves order placement is safe, and what it must also catch.

<details><summary>Answer</summary>

Fire N parallel orders for a limited stock and assert: successes equal the stock, final `on_hand` is 0 (never negative), the ledger sum equals `on_hand`, no order lacks its lines or movements, and a naive implementation fails the same test (otherwise the test does not detect the bug it exists to prevent).

</details>

## Lab 5: the proof

Reference: [lab/checkpoints.md, W7](../../lab/checkpoints.md#w7--day-49-lab-5-prisma-and-proof-under-concurrency).

**State.**

- Prisma is the repository implementation for all aggregates (`REPOSITORY=prisma`; in-memory and `pg` implementations kept for products/stock, validated by contract tests).
- Migrations are the schema source of truth (`init`, `constraints`, and the rename sequence from Day 45), applied by `prisma migrate deploy`; `scripts/check-migrations.mjs` passes.
- `OrdersService.place` runs through the unit of work with sorted conditional stock updates, the idempotency path, retries on `P2034`, and a `GET /v1/orders` that does not N+1.
- `ORDER_STRATEGY` selects the stock strategy for the proof: `atomic` (default), `lock` (`SELECT … FOR UPDATE` then update), `optimistic` (version check with retry) and `naive` (read, check in the application, write: **intentionally broken**, only for this exercise and disabled when `NODE_ENV=production`).

**The strategies in the order service** (the three correct ones differ only in how stock is taken):

```ts
// atomic (default)
const { count } = await tx.product.updateMany({ where: { id, onHand: { gte: qty } }, data: { onHand: { decrement: qty }, version: { increment: 1 } } });
if (count === 0) throw insufficient();

// lock: pessimistic
const [row] = await tx.$queryRaw<{ on_hand: number }[]>`SELECT on_hand FROM products WHERE id = ${id} FOR UPDATE`;
if (!row || row.on_hand < qty) throw insufficient();
await tx.product.update({ where: { id }, data: { onHand: { decrement: qty }, version: { increment: 1 } } });

// optimistic: read the version, write only if unchanged; on count 0 re-read and retry (bounded)
const p = await tx.product.findUniqueOrThrow({ where: { id }, select: { onHand: true, version: true } });
if (p.onHand < qty) throw insufficient();
const { count: ok } = await tx.product.updateMany({ where: { id, version: p.version }, data: { onHand: p.onHand - qty, version: { increment: 1 } } });
if (ok === 0) throw retryable();

// naive (BROKEN on purpose): read, decide in the application, write an absolute value
const q = await tx.product.findUniqueOrThrow({ where: { id }, select: { onHand: true } });
if (q.onHand < qty) throw insufficient();
await tx.product.update({ where: { id }, data: { onHand: q.onHand - qty } });     // lost update: both writers computed from the same read
```

**The checker**, `scripts/concurrency-check.ts` (run with `npx tsx`):

```ts
import { parseArgs } from 'node:util';

const { values } = parseArgs({ options: { stock: { type: 'string', default: '10' }, parallel: { type: 'string', default: '50' }, base: { type: 'string', default: 'http://localhost:3000/v1' }, quantity: { type: 'string', default: '1' } } });
const stock = Number(values.stock), parallel = Number(values.parallel), quantity = Number(values.quantity), base = values.base!;
const headers = { 'Content-Type': 'application/json' };
const call = (method: string, path: string, body?: unknown, extra: Record<string, string> = {}) =>
  fetch(base + path, { method, headers: { ...headers, ...extra }, body: body === undefined ? undefined : JSON.stringify(body) });

const product = await (await call('POST', '/products', { sku: `CC-${Date.now()}`, name: 'Concurrency check', priceMinor: 100 })).json() as { id: number };
const receipt = await call('POST', `/products/${product.id}/movements`, { delta: stock, reason: 'receipt' });
if (receipt.status !== 201) throw new Error(`could not add stock: ${receipt.status}`);

const results = await Promise.all(Array.from({ length: parallel }, (_, i) =>
  call('POST', '/orders', { items: [{ productId: product.id, quantity }] }, { 'Idempotency-Key': `cc-${Date.now()}-${i}` }).then((r) => r.status)));

const succeeded = results.filter((s) => s === 201).length;
const rejected = results.filter((s) => s === 409).length;
const other = results.length - succeeded - rejected;

const onHand = (await (await call('GET', `/products/${product.id}`)).json() as { onHand: number }).onHand;
let ledger = 0, cursor: string | null = null;
do {
  const page = await (await call('GET', `/products/${product.id}/movements?limit=100${cursor ? `&cursor=${cursor}` : ''}`)).json() as { items: { delta: number }[]; nextCursor: string | null };
  ledger += page.items.reduce((sum, m) => sum + m.delta, 0);
  cursor = page.nextCursor;
} while (cursor);

const expectedSucceeded = Math.min(parallel, Math.floor(stock / quantity));
const ok = succeeded === expectedSucceeded && other === 0 && onHand >= 0 && onHand === stock - succeeded * quantity && ledger === onHand;
console.log(`succeeded=${succeeded} rejected=${rejected} other=${other} on_hand=${onHand} ledger_sum=${ledger} invariant=${ok ? 'OK' : 'VIOLATED'}`);
process.exit(ok ? 0 : 1);
```

**Run it** (the API with a fresh database, then once per strategy):

```bash
ORDER_STRATEGY=atomic     npm run dev &  npx tsx scripts/concurrency-check.ts --stock 10 --parallel 50    # succeeded=10 rejected=40 other=0 on_hand=0 ledger_sum=0 invariant=OK
ORDER_STRATEGY=lock       npm run dev &  npx tsx scripts/concurrency-check.ts --stock 10 --parallel 50    # invariant=OK
ORDER_STRATEGY=optimistic npm run dev &  npx tsx scripts/concurrency-check.ts --stock 10 --parallel 50    # invariant=OK (with retries; some rejections come from exhausted retries: see below)
ORDER_STRATEGY=naive      npm run dev &  npx tsx scripts/concurrency-check.ts --stock 10 --parallel 50    # invariant=VIOLATED: succeeded > 10 and on_hand != 0 (lost updates or negative stock rejected by the CHECK)
```

For `naive`, what you will see depends on timing; typical outputs are `succeeded=37 … on_hand=…` (many orders accepted for 10 units, but the `CHECK` stops `on_hand` going below 0 so some fail with `other` 500s) or `on_hand` ending at a positive number although far more than 10 were sold (lost updates). **Either way the invariant line says VIOLATED.** If the naive version ever prints OK, run it again with more parallelism (`--parallel 200`): the checker must be able to fail.

> I could not run PostgreSQL concurrently while preparing the course (the single-connection test database serializes everything), so the typical `naive` outputs above describe how the race behaves under READ COMMITTED rather than numbers I measured; the `atomic` and `lock` outcomes follow from the conditional-update and row-lock semantics verified in single-session experiments (Days 40 and 41).

**The `optimistic` strategy and the numbers.** With 50 workers racing for one row, each version check fails for most of them and they retry; with a retry budget of 3 some orders for *available* stock are rejected after exhausting retries, so `rejected` can exceed 40 and the invariant `succeeded === 10` may fail even though nothing is oversold. That is not a bug in the check but the real cost of optimistic concurrency on a hot row (Day 41): the proof's assertion for this strategy is "never oversold, `succeeded <= 10`, ledger equals counter". Adjust the checker with `--allow-fewer` to accept `succeeded <= expected` for it, and record in your notes why you would not use it for stock.

**Other checks**

```bash
npx prisma migrate status                                              # up to date
node --import tsx --test tests/contract/*.test.ts                      # contract suites green for memory, pg, prisma
node scripts/lab3-check.mjs                                            # 10/10 against Prisma
curl -s "localhost:3000/v1/orders?limit=20" | jq '.items | length'     # and the query log shows at most 3 SELECTs for it
docker compose exec -T postgres psql -U stockroom -d stockroom < db/checks.sql     # reconciliation queries return zero rows after the runs
```

Commit: `git add . && git commit -m "day-049: lab 5 complete"`.

## Self-assessment

- [ ] I can explain why each correct strategy is safe and why `naive` is not.
- [ ] The concurrency checker passes for `atomic` and `lock`, and fails for `naive`: I have seen both.
- [ ] I can explain the pool, injection defenses, migrations (including expand/contract) and the N+1 fix without notes.
- [ ] My repositories have contract tests and the services import no ORM types.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] `node scripts/check-migrations.mjs`, `check-layers.mjs` and the lab 3 checker all pass.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Day 50: Redis data types](../week-08/day-050-redis-data-types.md).
