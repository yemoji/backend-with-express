# Day 42: Review and Lab 4 (Week 6)

**Day 42 · Phase 2: Data · Week 6 · Level: Junior to Mid**

Today you consolidate Days 36–41 and finish **Lab 4**: Stockroom's data model in PostgreSQL, with constraints, indexes and a place-order transaction proven correct under concurrency, all in plain SQL. The Express app is unchanged; it still uses its in-memory repositories until Day 43.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–50 | Lab 4 checkpoint: run the checker, then the two-terminal experiments |
| 50–55 | Write down the three anomalies you reproduced and how each fix works |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- show a PostgreSQL schema (in Docker) with keys, constraints and indexes justified by queries, plus a seed and reconciliation checks;
- demonstrate that order placement cannot oversell under concurrency, and say why each of the three techniques works;
- read a query plan and fix a slow query with an index.

## Explain these out loud (60–90 seconds each)

1. Why the schema uses surrogate keys with unique constraints, and where it denormalizes (`unit_price_minor`, `on_hand`, `total_minor`) (Day 36).
2. Writing a join-aggregate query without multiplying rows, and `NOT EXISTS` versus `NOT IN` (Day 37).
3. Which invariants are database constraints, which are application rules, and how `23505`/`23514` become `409` (Day 38).
4. How to read a plan: seq scan versus index scan, `Rows Removed by Filter`, why a function on a column kills an index (Day 39).
5. ACID, MVCC and the isolation levels; what a lost update is (Day 40).
6. Pessimistic, optimistic and atomic-update concurrency, and how sorting ids prevents deadlocks (Day 41).

## Quiz (15 questions)

**1. [J]** What is the difference between a primary key and a unique constraint?

<details><summary>Answer</summary>

A primary key identifies the row (unique, not null, one per table, the target of foreign keys); a unique constraint also forbids duplicates but allows `NULL` (several), and a table may have many. Both are backed by a unique index.

</details>

**2. [J]** Why is `order_items.unit_price_minor` a copy of the product price?

<details><summary>Answer</summary>

It is a historical fact: the price actually charged. Referencing the live product price would change old orders when the catalogue changes. It is deliberate denormalization written once.

</details>

**3. [J]** What does `LEFT JOIN … WHERE right.id IS NULL` return?

<details><summary>Answer</summary>

The left-table rows with no match on the right (an anti-join). `NOT EXISTS` expresses the same thing more safely.

</details>

**4. [J]** Which SQL types do you use for money and for event times?

<details><summary>Answer</summary>

Integer minor units (or `numeric`) for money, never floats; `timestamptz` for event times (an absolute instant), never `timestamp` without zone.

</details>

**5. [M]** Why doesn't a `CHECK (on_hand >= 0)` alone solve overselling?

<details><summary>Answer</summary>

It guarantees the invariant never breaks, but with a read-then-write in the application the second request fails with a constraint error *after* doing wasted work, or two requests make inconsistent decisions based on stale reads. The update should be conditional and atomic (`WHERE on_hand >= $1`) so the decision is made by the database; the check is the last line of defense.

</details>

**6. [M]** What are `23505`, `23503`, `23514`, `40001` and `40P01`?

<details><summary>Answer</summary>

Unique violation, foreign key violation, check violation, serialization failure, deadlock detected. The first three map to client-visible errors (409/422); the last two are retried (whole transaction).

</details>

**7. [M]** A query on `WHERE created_at >= $1 ORDER BY created_at LIMIT 50` is slow on a large table. What do you check and what do you add?

<details><summary>Answer</summary>

`EXPLAIN (ANALYZE, BUFFERS)`: look for a sequential scan with many rows removed and a sort. Add a B-tree index on `created_at` (with the sort direction if descending); verify an index scan without a sort node and compare estimated and actual rows. Create it with `CONCURRENTLY` on a live table.

</details>

**8. [M]** `(a, b)` is indexed. Which of `WHERE a = 1`, `WHERE b = 1`, `WHERE a = 1 AND b > 5 ORDER BY b` are served well?

<details><summary>Answer</summary>

The first and third (leading column `a`, then range and order on `b`). The second does not use the index efficiently (older PostgreSQL versions do a sequential scan; recent versions can skip-scan with much lower efficiency).

</details>

**9. [M]** What does `REPEATABLE READ` do in PostgreSQL that `READ COMMITTED` does not?

<details><summary>Answer</summary>

One snapshot for the whole transaction, so repeated reads see the same data, and a concurrent update of a row you also want to update aborts you with `40001` instead of silently overwriting. Write skew is still possible; only `SERIALIZABLE` prevents it.

</details>

**10. [M]** What does `SELECT … FOR UPDATE SKIP LOCKED` do and where is it used?

<details><summary>Answer</summary>

It locks the selected rows and skips rows locked by others, so concurrent workers claim different rows without waiting: the standard job-queue claim pattern.

</details>

**11. [M]** Why sort product ids before locking or updating the lines of an order?

<details><summary>Answer</summary>

A consistent global lock order makes wait cycles impossible, so two orders touching the same products cannot deadlock each other.

</details>

**12. [M]** Why must all statements of a transaction use the same connection, and what does that mean with a pool?

<details><summary>Answer</summary>

A transaction belongs to one connection. With a pool you check out one client, run `BEGIN … COMMIT` on it and release it; `pool.query()` per statement may use different connections and so no transaction.

</details>

**13. [S]** An online order flow calls the payment provider inside the stock transaction. What goes wrong and what is the better design?

<details><summary>Answer</summary>

Locks are held during a slow remote call (queues form), and the payment can succeed while the transaction later rolls back (or the process dies after payment). Better: reserve stock and write an order and an outbox event in one short transaction, then call the provider outside it with an idempotency key, and confirm or compensate through a saga (Day 123).

</details>

**14. [S]** Compare materialized counter `on_hand` with computing `SUM(delta)` on read.

<details><summary>Answer</summary>

The counter makes reads O(1) and enables the conditional update, at the cost of an invariant to maintain (update in the same transaction as the movement) and a reconciliation check. `SUM` is always correct and simple but scans the ledger (needs an index and gets slow), and cannot support an atomic "decrement if enough" without extra locking. Use the counter with a ledger as truth and a reconciliation query.

</details>

**15. [S]** A migration adds a foreign key on a 500-million-row table. How?

<details><summary>Answer</summary>

Create an index on the child column concurrently first; add the constraint `NOT VALID` (new rows checked, no full scan, brief lock); fix orphaned rows; `VALIDATE CONSTRAINT` (scan under a light lock); use `lock_timeout` and retries for the brief locks; deploy application changes in an expand/contract order.

</details>

## Lab 4 checkpoint

Reference: [lab/checkpoints.md, W6](../../lab/checkpoints.md#w6--day-42-lab-4-sql-and-the-place-order-transaction).

**State.**

- `compose.yaml` runs Postgres (healthy); `scripts/db-reset.sh` rebuilds the schema.
- `db/schema.sql` with every table, `NOT NULL`, named constraints, `ON DELETE` actions, `updated_at` triggers; `db/seed.sql` and `db/seed-reports.sql`; `db/checks.sql` (reconciliation queries returning zero rows).
- `db/queries.sql` (reports, including window functions), `db/indexes.sql`, `db/slow-queries.sql` with before/after plans recorded in `notes/day-039.md`.
- `db/place-order.sql` (all-or-nothing); the two-terminal anomaly experiments recorded in notes.
- The Express app still runs on in-memory repositories.

**Run the checker** (`docker compose up -d postgres` first):

`scripts/lab4-check.mjs`:

```js
import { execFileSync, spawn } from 'node:child_process';
import { readFileSync } from 'node:fs';

const psqlArgs = ['compose', 'exec', '-T', 'postgres', 'psql', '-U', 'stockroom', '-d', 'stockroom', '-X', '-t', '-A'];
const psql = (sql) => execFileSync('docker', [...psqlArgs, '-c', sql], { encoding: 'utf8' }).trim();
const psqlFile = (file) => execFileSync('docker', [...psqlArgs, '-v', 'ON_ERROR_STOP=1'], { input: readFileSync(file), encoding: 'utf8' });
const rejects = (sql, text) => {
  try { psql(sql); return false; } catch (e) { return String(e.stderr ?? e.message).includes(text); }
};

const results = [];
async function check(name, fn) {
  try { results.push([(await fn()) !== false, name]); } catch (e) { results.push([false, `${name}: ${String(e.message).split('\n')[0]}`]); }
}

await check('schema, seed and reconciliation load cleanly', () => {
  execFileSync('bash', ['scripts/db-reset.sh'], { stdio: 'pipe' });
  psqlFile('db/seed-reports.sql');
  return psqlFile('db/checks.sql').trim() === '';          // each check query must return zero rows
});
await check('seven tables exist', () => psql("select count(*) from information_schema.tables where table_schema='public'") === '7');
await check('negative stock is rejected', () => rejects('update products set on_hand = -1', 'products_on_hand_nonneg'));
await check('duplicate SKU is rejected', () => rejects("insert into products(sku,name,price_minor) values ('BOLT-1','x',1)", 'products_sku_key'));
await check('deleting a product with history is rejected', () => rejects('delete from products where id = 1', 'violates foreign key'));
await check('zero-delta movement is rejected', () => rejects("insert into stock_movements(product_id,delta,reason) values (1,0,'receipt')", 'stock_movements_delta_nonzero'));
await check('latest-movements query uses an index and no sort', () => {
  const plan = psql('explain select * from stock_movements where product_id = 1 order by created_at desc limit 20');
  return /Index Scan/.test(plan) && !/Sort/.test(plan);
});
await check('order items are indexed by order', () => /Index/.test(psql("explain select * from order_items where order_id = '10000000-0000-4000-8000-000000000001'")));

// concurrency: one unit left, two sessions try to take it at the same moment
await check('two concurrent sessions, one unit: exactly one wins, stock ends at 0', async () => {
  psql('update products set on_hand = 1 where id = 3');
  const sql = 'begin; update products set on_hand = on_hand - 1 where id = 3 and on_hand >= 1; select pg_sleep(1.0); commit;';
  const run = () => new Promise((resolve) => {
    const p = spawn('docker', [...psqlArgs, '-c', sql]);
    let out = '';
    p.stdout.on('data', (d) => (out += d));
    p.on('close', () => resolve(out));
  });
  const joined = (await Promise.all([run(), run()])).join('\n');
  const won = (joined.match(/UPDATE 1/g) ?? []).length;
  const lost = (joined.match(/UPDATE 0/g) ?? []).length;
  return won === 1 && lost === 1 && psql('select on_hand from products where id = 3') === '0';
});

for (const [ok, name] of results) console.log(`${ok ? 'PASS' : 'FAIL'}  ${name}`);
const failed = results.filter(([ok]) => !ok).length;
console.log(`\n${results.length - failed}/${results.length} checks passed`);
process.exit(failed === 0 ? 0 : 1);
```

```bash
node scripts/lab4-check.mjs
# 9/9 checks passed
```

(`psql -t -A` prints bare values; the `UPDATE n` command tags still appear on standard output.) The last check relies on a real race between two `docker compose exec` processes: the second `UPDATE` waits for the first transaction (held open by `pg_sleep`) and then re-evaluates its `WHERE` clause against the committed row, so it updates 0 rows. If both report `UPDATE 1`, your update is not conditional.

> I wrote this checker for a Docker environment that was not running while I prepared the course, so it was **not executed**; the SQL statements in it were each verified separately on PostgreSQL via PGlite. If a check fails because of a quoting detail of your shell, run its SQL by hand; the intent of each line is in its name.

**Manual checks**

```bash
docker compose exec -T postgres psql -U stockroom -d stockroom < db/checks.sql                        # three result sets, each (0 rows)
docker compose exec postgres psql -U stockroom -d stockroom -c "select indexrelname, idx_scan from pg_stat_user_indexes order by idx_scan desc;"
test -s notes/day-039.md && test -s notes/day-040.md && test -s notes/day-041.md && echo "experiment notes present"
```

Commit: `git add . && git commit -m "day-042: lab 4 complete"`.

**If you are behind:** the checkpoint requires `schema.sql` with constraints, the seed and checks, the index on `(product_id, created_at desc)`, and the conditional-update concurrency proof. The other index experiments and the deadlock reproduction can be finished during Week 7, but not skipped.

## Self-assessment

- [ ] I can explain every table, key and denormalization in the schema.
- [ ] I can write a report query with joins, aggregates and a window function, and check that the totals are right.
- [ ] I can name the constraint behind each rule and map its violation to an HTTP error.
- [ ] I can read a plan, name the scan type, and justify an index.
- [ ] I reproduced a non-repeatable read, a lost update and a deadlock, and can describe the fixes.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] `node scripts/lab4-check.mjs` passes, or each failing check is understood and fixed by hand.
- [ ] I wrote three interview answers in my own words every day this week.

Next: [Day 43: The `pg` driver, pools and SQL injection](../week-07/day-043-pg-driver-pools.md).
