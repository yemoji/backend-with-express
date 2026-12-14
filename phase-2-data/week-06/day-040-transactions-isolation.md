# Day 40: Transactions, ACID and isolation levels

**Day 40 · Phase 2: Data · Week 6 · Level: Mid**

## Goal

By the end of today you can:

- explain ACID, what a transaction guarantees, and how PostgreSQL implements isolation with MVCC snapshots;
- name the concurrency anomalies (dirty read, non-repeatable read, phantom, lost update, write skew) and say which isolation level of PostgreSQL prevents which;
- write a transaction that places an order atomically, handle serialization failures and deadlocks with a retry, and keep transactions short.

## Recall (10 min)

1. (Yesterday) Why does a query with `WHERE date(created_at) = …` ignore an index on `created_at`, and what are two fixes?
2. (Two days ago) What does `NOT VALID` followed by `VALIDATE CONSTRAINT` achieve?
3. (Sixteen days ago, Day 24) What does `res.headersSent` tell an error handler, and what must it do then?

<details>
<summary>Answers</summary>

1. A function applied to the column prevents the index from being used. Rewrite as a range on the raw column (`>= start AND < end`), or create an expression index matching the exact expression.
2. The constraint is enforced for new rows immediately without a full-table scan and long lock; the existing rows are checked later under a lighter lock once the data is clean.
3. That the status line and headers were already sent. It must call `next(err)` instead of writing a body, so Express closes the connection and the client sees an incomplete response.

</details>

## Concept (25 min)

### What a transaction is

Placing an order is several changes that only make sense together: insert the order, insert its lines, decrease stock for each product, record movements. If the process crashes after the third step, you would have an order without its lines or stock removed for nothing. A **transaction** groups statements into one **all-or-nothing** unit:

```sql
begin;
  insert into orders ...;
  insert into order_items ...;
  update products set on_hand = on_hand - 3 where ...;
  insert into stock_movements ...;
commit;          -- all four become visible and permanent together
-- or
rollback;        -- none of them ever happened
```

Without `BEGIN`, each statement runs in its own implicit transaction (**autocommit**). I ran the failing case: an order insert, a valid stock decrement and a second decrement that violated `on_hand >= 0` inside one transaction. The failing statement aborted the transaction (`current transaction is aborted, commands ignored until end of transaction block` for everything after it), and after `ROLLBACK` there were 0 orders and the stock was untouched. That is atomicity.

### ACID

| Letter | Guarantee | How PostgreSQL provides it |
| ------ | --------- | -------------------------- |
| **A**tomicity | All statements take effect or none | The transaction either commits or its row versions are ignored; **WAL** (write-ahead log) ensures a crash mid-way is undone on recovery |
| **C**onsistency | A committed transaction moves the database from one valid state to another: constraints (`CHECK`, `FOREIGN KEY`, `UNIQUE`) hold | Constraints are checked (at statement end, or at commit if deferred). *Application* invariants are your responsibility: the database only knows the rules you declared (Day 38) |
| **I**solation | Concurrent transactions do not see each other's partial work | **MVCC** snapshots, plus locks where needed; strength depends on the isolation level |
| **D**urability | Once `COMMIT` returns, the data survives a crash | The WAL is flushed to disk before `COMMIT` returns (`synchronous_commit = on`) |

### MVCC: how PostgreSQL keeps readers and writers apart

PostgreSQL does not overwrite rows in place. An `UPDATE` writes a **new version** of the row and marks the old version as ended by that transaction. Every transaction (or statement, depending on the level) works on a **snapshot**: the set of row versions visible as of a moment, based on which transactions had committed. Consequences:

- **Readers never block writers, and writers never block readers.** A long report query does not stop orders from being placed.
- Two transactions that **write the same row** do conflict: the second waits for the first to commit or roll back.
- Old row versions pile up until **`VACUUM`** removes those no snapshot can see anymore. A transaction left open for hours holds back that cleanup for the whole database (table bloat, slower queries): another reason for short transactions.

### Concurrency anomalies

When transactions overlap, these things can go wrong. The examples use stock (`on_hand = 10`):

| Anomaly | What happens |
| ------- | ------------ |
| **Dirty read** | T1 reads data T2 has written but not committed (and T2 then rolls back) |
| **Non-repeatable read** | T1 reads a row twice and gets different values because T2 committed a change in between |
| **Phantom read** | T1 runs the same query twice and the *set of rows* differs because T2 inserted or deleted matching rows |
| **Lost update** | T1 and T2 both read 10, both compute "10 − 1" and write 9: one decrement is lost |
| **Write skew** | T1 and T2 each read overlapping data, make decisions that are individually valid, and write *different* rows; together they violate a rule (two on-call doctors both go off duty because each saw the other still on duty) |

### Isolation levels

The SQL standard defines four levels by which anomalies they allow. PostgreSQL implements three distinct behaviors:

| Level (PostgreSQL) | Snapshot taken | Prevents | Still possible |
| ------------------ | -------------- | -------- | -------------- |
| **READ COMMITTED** (default; `READ UNCOMMITTED` behaves identically) | Per **statement**: each statement sees everything committed before it started | Dirty reads | Non-repeatable reads, phantoms, lost updates (if you read then write), write skew |
| **REPEATABLE READ** | Per **transaction**: all statements see the same snapshot | Dirty reads, non-repeatable reads, phantoms (stronger than the standard requires: it is *snapshot isolation*); a concurrent update of a row you also update **aborts** your transaction with `40001` instead of silently overwriting | Write skew |
| **SERIALIZABLE** | Per transaction, plus conflict tracking (SSI) | All of the above, including write skew: the result equals *some* serial order | Transactions may be aborted with `40001`; the application **must retry** |

Set it per transaction: `BEGIN ISOLATION LEVEL REPEATABLE READ;` (I confirmed `show transaction_isolation` reports the level inside the transaction, and `read committed` outside). Stronger levels cost more aborts and retries, not locks that block readers.

### The lost update, step by step

Two requests to place an order for the last unit, handled by two Node processes, each doing *read, check, write* in the application:

```text
T1: SELECT on_hand FROM products WHERE id = 1      → 1
T2: SELECT on_hand FROM products WHERE id = 1      → 1
T1: (app) 1 >= 1, ok.   UPDATE products SET on_hand = 0 WHERE id = 1
T2: (app) 1 >= 1, ok.   UPDATE products SET on_hand = 0 WHERE id = 1     -- waits for T1's lock, then overwrites with the same 0
both COMMIT: two orders were accepted for one unit of stock.
```

(This interleaving is the behavior described in the PostgreSQL documentation for READ COMMITTED; I could not run two concurrent sessions in my single-connection environment, so you will reproduce it yourself in the Build step.) The window exists because there is time between the read and the write: a network round trip, a Node `await`. The fixes, in order of preference:

1. **Make the check and the write one atomic statement:**
   ```sql
   update products set on_hand = on_hand - $1 where id = $2 and on_hand >= $1 returning on_hand;
   ```
   If zero rows come back, the stock was insufficient. At READ COMMITTED, if another transaction holds the row lock, this statement **waits**, then re-evaluates the `WHERE` against the newly committed row version, so the second order correctly sees `on_hand = 0` and fails. I ran the all-or-nothing version of this in a single session: an order that could not be fully satisfied rolled back and left stock unchanged.
2. **Lock the row first** (`SELECT … FOR UPDATE`, Day 41), then read and write.
3. **Optimistic concurrency** with a version column (Days 34 and 41).
4. **A stronger isolation level** (`REPEATABLE READ` aborts the second transaction with `40001`; `SERIALIZABLE` also covers write skew), with retries.

Atomic SQL beats locks beats isolation levels for this problem: the less the application "thinks" between read and write, the smaller the race.

### Retrying transactions

At `REPEATABLE READ` and `SERIALIZABLE`, and with deadlocks (Day 41), the database aborts a transaction with a **retryable** SQLSTATE: `40001` (`serialization_failure`) or `40P01` (`deadlock_detected`). The correct response is to **run the whole transaction again** from the beginning. Write the transaction as a function that can be re-executed safely (idempotent with respect to its inputs, no external side effects inside):

```ts
export async function withTransaction<T>(pool: Pool, fn: (client: PoolClient) => Promise<T>, opts: { isolation?: string; retries?: number } = {}): Promise<T> {
  const retries = opts.retries ?? 3;
  for (let attempt = 0; ; attempt++) {
    const client = await pool.connect();
    try {
      await client.query(`BEGIN${opts.isolation ? ` ISOLATION LEVEL ${opts.isolation}` : ''}`);
      const result = await fn(client);
      await client.query('COMMIT');
      return result;
    } catch (err) {
      await client.query('ROLLBACK').catch(() => undefined);
      const code = (err as { code?: string }).code;
      if ((code === '40001' || code === '40P01') && attempt < retries) {
        await sleep(20 * 2 ** attempt + Math.random() * 20);       // backoff with jitter
        continue;
      }
      throw err;
    } finally {
      client.release();
    }
  }
}
```

### Keep transactions short, and keep the outside world out of them

- **Short**: a transaction holds row locks and a snapshot until it ends. Do the reads and validation you can *before* `BEGIN`; hold the transaction only for the writes that must be atomic.
- **No waiting inside**: never call another HTTP service, send an email or wait for a user inside a transaction. The call can be slow (locks held for seconds) or can succeed while the transaction later rolls back (the email was sent for an order that does not exist). Use the **outbox** pattern (Day 123): write an `outbox_events` row in the same transaction, and let a worker perform the side effect after commit.
- **One connection per transaction.** All statements of a transaction must go through the *same* database connection. With a pool, take a client (`pool.connect()`), use it for the whole transaction, release it; `pool.query()` may use a different connection for each call (Day 43).
- **`COMMIT` can fail** (a deferred constraint, a serialization failure): treat it like any other statement.

### Details worth knowing

- **Savepoints** allow partial rollback inside a transaction: `SAVEPOINT s1; … ROLLBACK TO SAVEPOINT s1;` (verified: an update to an invalid value failed, `ROLLBACK TO SAVEPOINT` undid just it, and the earlier `+100` survived the final `COMMIT`: `on_hand` went from 7 to 107).
- **DDL is transactional in PostgreSQL**: `CREATE TABLE` inside a transaction that rolls back leaves no table (verified: `to_regclass('scratch')` was `null`). Migrations rely on this (Day 45).
- **`now()` is the transaction start time** and stays constant through the transaction; `clock_timestamp()` is the real current time (verified: `now()` identical across two reads 30 ms apart, `clock_timestamp()` advanced). Use `clock_timestamp()` for timing, `now()` for "the time of this change".
- Choosing the level: stay on **READ COMMITTED** with atomic statements and explicit locks for most application logic; use **REPEATABLE READ** for consistent multi-statement *reads* (a report that must see one snapshot); use **SERIALIZABLE** for complex invariants you cannot express with constraints or locks, with retries in place.

## Code

`db/place-order.sql`, a plain-SQL order placement for one customer and two products (psql variables). It is all-or-nothing because any failed conditional update aborts the transaction:

```sql
\set customer '''00000000-0000-4000-8000-000000000002'''
begin;

-- reserve stock: zero rows returned means insufficient stock; the whole transaction then rolls back
update products set on_hand = on_hand - 3, version = version + 1 where sku = 'BOLT-1' and on_hand >= 3 returning id, on_hand;
update products set on_hand = on_hand - 1, version = version + 1 where sku = 'NUT-1'  and on_hand >= 1 returning id, on_hand;

with o as (
  insert into orders (customer_id, status, total_minor)
  values (:customer, 'pending', 3 * 125 + 1 * 40) returning id
), items as (
  insert into order_items (order_id, product_id, quantity, unit_price_minor)
  select o.id, p.id, q.qty, p.price_minor from o, (values ('BOLT-1', 3), ('NUT-1', 1)) as q(sku, qty) join products p on p.sku = q.sku
  returning order_id, product_id, quantity
)
insert into stock_movements (product_id, delta, reason, order_id)
select product_id, -quantity, 'order', order_id from items;

commit;
```

The application version in TypeScript uses the `withTransaction` helper above, checks `rowCount` after each conditional update and throws `ConflictError('INSUFFICIENT_STOCK')` (which triggers the rollback).

## Build (20 min)

**Goal:** write the place-order transaction in SQL, then reproduce, with two `psql` sessions, a non-repeatable read and a lost update, so you have *seen* the anomalies before Day 41 fixes them.

**Steps**

1. Reset the database and load `db/seed-reports.sql` (Day 37). Create `db/place-order.sql` (above, adapted to a function `place_order(customer uuid, items jsonb) returns uuid` if you prefer) and run it: verify the order, items, movements and stock changes all appear together.
2. **Atomicity**: edit the script so the second product requests more than is on hand. Run it and show that nothing changed (no order row, stock intact).
3. **Savepoint**: a transaction that places an order and then tries an optional second action in a savepoint that fails, rolling back only the optional part.
4. **Non-repeatable read** (two terminals, `psql` each, default READ COMMITTED). Session A: `begin; select on_hand from products where sku='BOLT-1';` Session B: `update products set on_hand = on_hand + 5 where sku='BOLT-1';` (autocommit). Session A: `select on_hand ...;` again (it changed), then `commit`. Repeat with `begin isolation level repeatable read;` in A and show that the value no longer changes inside A.
5. **Lost update** (two terminals, READ COMMITTED), with application-style read-modify-write: Session A: `begin; select on_hand from products where sku='NUT-1';` (remember it, say 190). Session B: `begin; select on_hand ...;` (190). A: `update products set on_hand = 189 where sku='NUT-1'; commit;`. B: `update products set on_hand = 189 where sku='NUT-1'; commit;` Result: two decrements, one effect. Then show the safe version: both use `set on_hand = on_hand - 1`, and the result is 188.
6. **Repeatable read conflict**: repeat step 5's racing writes with `begin isolation level repeatable read;` in both sessions. Show that B's update fails with `ERROR: could not serialize access due to concurrent update` (SQLSTATE `40001`). Write down what a client should do.
7. Write the TypeScript `withTransaction` helper (do not wire it up yet; Day 43 introduces `pg`) and unit-test its retry logic with a fake pool whose `query` throws `{ code: '40001' }` twice and then succeeds.

**Acceptance criteria**

```bash
docker compose exec -T postgres psql -U stockroom -d stockroom -v ON_ERROR_STOP=1 -f /dev/stdin < db/place-order.sql      # commits
docker compose exec -T postgres psql -U stockroom -d stockroom -c "select count(*) from orders where status='pending';"   # one more than before
docker compose exec -T postgres psql -U stockroom -d stockroom -c "select sku, on_hand from products order by id;"       # BOLT-1 and NUT-1 reduced; see the checks.sql reconciliation: 0 rows
# failing variant (more than on hand): the script exits non-zero (ON_ERROR_STOP) and
docker compose exec -T postgres psql -U stockroom -d stockroom -c "select count(*) from orders;"                          # unchanged
# two-terminal experiments: your notes show the exact values read by A before and after B's commit, the final on_hand after the lost update (189) and after the atomic version (188), and the 40001 error text
npx tsx scripts/with-transaction.test.mjs                                                                                # retry logic: 3 attempts, then success; non-retryable errors are not retried
```

<details>
<summary>Solution</summary>

Failing variant: change the second update to `set on_hand = on_hand - 500 … where sku = 'NUT-1' and on_hand >= 500`. psql prints `UPDATE 0` for it (no row matched), but psql does not know that is a failure: you must make the script fail. Two ways: run the statements through `psql -v ON_ERROR_STOP=1` with a `DO` block that raises, or rely on the `CHECK (on_hand >= 0)` and use an unconditional `set on_hand = on_hand - 500` so the database aborts the transaction itself. In the application the check is `if (result.rowCount === 0) throw new ConflictError('INSUFFICIENT_STOCK', …)` inside the transaction function, which makes `withTransaction` roll back.

```sql
do $$
declare n int;
begin
  update products set on_hand = on_hand - 500 where sku = 'NUT-1' and on_hand >= 500;
  get diagnostics n = row_count;
  if n = 0 then raise exception 'INSUFFICIENT_STOCK NUT-1' using errcode = 'P0001'; end if;
end $$;
```

Expected for the anomaly experiments (values follow the seed: BOLT-1 starts at 120, NUT-1 at 190):

```text
non-repeatable read, READ COMMITTED       A: 120 ... (B adds 5 and commits) ... A: 125
non-repeatable read, REPEATABLE READ      A: 120 ... (B adds 5 and commits) ... A: 120   (A still sees its snapshot)
lost update, read-modify-write            both set 189            → final 189 (one decrement lost)
atomic  set on_hand = on_hand - 1         second statement waits  → final 188
REPEATABLE READ, concurrent update        B: ERROR:  could not serialize access due to concurrent update
```

What the client does on `40001`: roll back, start over from `BEGIN` and re-read everything (the whole function, not just the failed statement), with a small randomized delay, up to a retry limit, then surface a `503` or `409`.

`scripts/with-transaction.test.mjs`:

```js
import assert from 'node:assert/strict';
import { withTransaction } from '../src/lib/with-transaction.ts';

function fakePool(failures) {
  const log = [];
  let remaining = failures;
  const client = {
    async query(sql) {
      log.push(sql.split(' ')[0]);
      if (sql === 'COMMIT' && remaining > 0) { remaining--; throw Object.assign(new Error('serialization'), { code: '40001' }); }
      return { rows: [] };
    },
    release() { log.push('release'); },
  };
  return { log, pool: { connect: async () => client } };
}

const a = fakePool(2);
assert.equal(await withTransaction(a.pool, async () => 'ok'), 'ok');
assert.equal(a.log.filter((x) => x === 'BEGIN').length, 3, 'two retries then success');
assert.equal(a.log.filter((x) => x === 'release').length, 3, 'every connection is released');

const b = fakePool(0);
await assert.rejects(withTransaction(b.pool, async () => { throw Object.assign(new Error('boom'), { code: '23505' }); }), { code: '23505' });
assert.equal(b.log.filter((x) => x === 'BEGIN').length, 1, 'a non-retryable error is not retried');
assert.ok(b.log.includes('ROLLBACK'));
console.log('withTransaction: retry logic verified');
```

</details>

## Pitfalls

- **Read-modify-write in the application** across an `await`: the lost update. Use one atomic statement or a lock.
- **Assuming `READ COMMITTED` gives a consistent view** across statements. A report that runs three queries can see three different states.
- **Long transactions**: held locks, held snapshots, bloat, replication lag. No user waiting and no remote calls inside.
- **Side effects inside a transaction** (emails, HTTP calls, queue publishes) that persist after a rollback, or never run after a crash. Use an outbox.
- **Not retrying `40001` and `40P01`.** At stronger isolation levels and under contention, those are normal events, not errors to show users.
- **Retrying a non-idempotent function** (it called an external API). Make the function safe to re-run.
- **Using the pool for each statement** (`pool.query` ×N): different connections, no transaction. Check out one client.
- **Leaking connections** when an exception skips `release()`: always `finally`.
- **Ignoring that `COMMIT` can fail.**
- **Treating `SERIALIZABLE` as a free "make it correct" switch.** It aborts transactions under contention; you need retries and tests.
- **Thinking `SELECT … FOR UPDATE` or transactions make application-level invariants hold by themselves.** They give you the tools; the invariant must be designed (Day 41).

## Interview corner

**1. [J] What is a transaction and what does ACID stand for?**
A group of statements executed as one all-or-nothing unit. ACID: atomicity (all or none), consistency (constraints hold before and after), isolation (concurrent transactions do not see each other's partial results), durability (committed data survives crashes).
*Follow-up: give an example in an e-commerce app.* Placing an order: insert the order and lines and decrement stock; if any step fails, none are applied.

**2. [J] What happens to a transaction when one statement fails in PostgreSQL?**
The transaction enters an aborted state: every further statement fails with "current transaction is aborted" until you `ROLLBACK` (or roll back to a savepoint). Nothing from the transaction is committed.
*Follow-up: how do you recover part of the work?* Use savepoints around the optional part and `ROLLBACK TO SAVEPOINT`.

**3. [M] Explain the isolation levels and PostgreSQL's defaults.**
READ COMMITTED (default) gives each statement a fresh snapshot of committed data: no dirty reads, but non-repeatable reads and phantoms are possible. REPEATABLE READ takes one snapshot per transaction (snapshot isolation) and aborts on conflicting concurrent updates. SERIALIZABLE adds conflict detection so outcomes equal some serial order, at the price of aborts to retry. PostgreSQL has no dirty reads at any level; `READ UNCOMMITTED` behaves like `READ COMMITTED`.
*Follow-up: which do you use?* READ COMMITTED with atomic statements and explicit locks for most operations; higher levels for consistent reports or hard-to-express invariants, with retries.

**4. [M] What is a lost update and how do you prevent it?**
Two transactions read the same value, compute from it and write back, so one write overwrites the other. Prevent it by making the update atomic in SQL (`SET x = x - 1 WHERE … AND x >= 1`), by locking the row (`FOR UPDATE`), by optimistic concurrency with a version check, or by a higher isolation level that aborts the loser.
*Follow-up: why doesn't READ COMMITTED prevent it for `SELECT` then `UPDATE`?* The `SELECT` takes no lock and the snapshot is per statement, so both read the old value; only the `UPDATE`s serialize on the row lock, and the second one overwrites using the stale value from the application.

**5. [M] What is MVCC and what does it mean for readers and writers?**
Multi-version concurrency control: updates create new row versions, and each transaction or statement reads a snapshot of committed versions. Readers do not block writers or vice versa; only writers of the same row conflict. The cost is dead row versions, cleaned by `VACUUM`, and long transactions that delay cleanup.
*Follow-up: why are long-running transactions harmful?* They keep old row versions alive (bloat), hold locks, and can block `VACUUM` and schema changes.

**6. [M] How should an application handle `40001` and `40P01`?**
Roll back and retry the entire transaction from `BEGIN` with a bounded number of attempts and a short randomized backoff, making sure the transaction function is idempotent and free of external side effects. After the limit, surface a retryable error (`503` or `409`).
*Follow-up: why the whole transaction, not the statement?* The snapshot and earlier reads are invalid; decisions made on them must be redone.

**7. [S] Design the order-placement transaction for a high-traffic flash sale.**
One short transaction per order: conditional stock updates in a fixed order (sort by product id to avoid deadlocks), insert order, lines, movements and an outbox event, commit. Hot rows (one popular product) become the bottleneck since updates serialize on the row lock; mitigate by keeping the transaction tiny, sharding stock into several rows (`SUM` for reads), a Redis-based pre-reservation or a queue that serializes purchases per product, and returning `409` fast when sold out rather than waiting. Verify with a concurrency test (Day 49) and watch lock waits.
*Follow-up: why sort product ids?* Two orders touching the same two products in opposite order can deadlock; a consistent lock order prevents it.

**8. [S] Compare a database transaction with the saga pattern.**
A transaction gives atomic, isolated changes inside one database; it cannot span services or external APIs. A saga is a sequence of local transactions with compensating actions for failures, giving eventual consistency across services without distributed locks. Use a transaction wherever the data lives in one database, and sagas (with outbox and idempotent consumers) when a business operation crosses service boundaries (Day 123).
*Follow-up: why not two-phase commit?* It needs all participants to support it, blocks resources while waiting for the coordinator, and reduces availability; most modern systems avoid it.

## In a real codebase

This repository uses transactions in three recognizable ways, none of them stock-style read-modify-write. **Batched writes**: in [src/temporal/activities/bonds.activities.ts](../../../../src/temporal/activities/bonds.activities.ts) the trade sync splits incoming rows into new and existing dates and runs `prisma.$transaction([ createMany({ skipDuplicates: true }), ...updates ])`, so one bond's trade batch is applied all-or-nothing, and a retried activity rewrites the same rows (CLAUDE.md §6: "every step is idempotent, so a pipeline resumes from the DB"). Most of the other sync activities rely on **idempotent upserts** keyed by natural unique constraints (`upsert` appears in several sync activities and in the benchmark services), which replace the transaction-plus-retry loop with writes that are safe to repeat. **A defensive read-only transaction**: [src/modules/diagnostics/diagnostics.service.ts](../../../../src/modules/diagnostics/diagnostics.service.ts) wraps the ops SQL endpoint in `prisma.$transaction(async (tx) => { SET TRANSACTION READ ONLY; SET LOCAL statement_timeout = …; query }, { timeout, maxWait })`. That is a good illustration of what a transaction is *for* beyond atomicity: the read-only mode makes any write attempt fail at the database, `SET LOCAL` scopes the timeout to this transaction only (it reverts at commit or rollback), and Prisma's `timeout`/`maxWait` bound how long the transaction may run and wait for a connection. The code even notes that "READ ONLY can only be set before the transaction's first query", a rule you will meet exactly once. Where Stockroom needs a lock-and-update (`UPDATE … WHERE on_hand >= n`), this service's data model never does: it is written by pipelines and read by analytics, so MVCC snapshots and idempotent writes were enough.

## Further reading

- PostgreSQL documentation, "Transaction Isolation": https://www.postgresql.org/docs/current/transaction-iso.html
- PostgreSQL documentation, "Concurrency Control" overview (MVCC): https://www.postgresql.org/docs/current/mvcc-intro.html
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 7 "Transactions" (book).
