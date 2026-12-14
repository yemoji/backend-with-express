# Day 41: Locking, deadlocks and optimistic concurrency

**Day 41 · Phase 2: Data · Week 6 · Level: Mid**

## Goal

By the end of today you can:

- explain PostgreSQL row locks and table locks, and use `SELECT … FOR UPDATE`, `NOWAIT`, `SKIP LOCKED` and advisory locks correctly;
- explain how deadlocks happen, how PostgreSQL resolves them, and how to prevent them by lock ordering;
- choose between an atomic conditional update, pessimistic locking and optimistic concurrency (a version column) for a given contention pattern, and implement each for Stockroom's stock.

## Recall (10 min)

1. (Yesterday) What is a lost update, and what is the simplest way to prevent it for a stock decrement?
2. (Two days ago) Why does `EXPLAIN ANALYZE` need a transaction and `ROLLBACK` when you run it on an `UPDATE`?
3. (Seven days ago, Day 34) Why does `If-Match` need a strong ETag, and where must the comparison happen?

<details>
<summary>Answers</summary>

1. A read-modify-write where both transactions read the same value and overwrite each other. Make the check and write one statement: `UPDATE … SET on_hand = on_hand - $1 WHERE id = $2 AND on_hand >= $1`.
2. `EXPLAIN ANALYZE` actually executes the statement, so the update would really happen; roll back to discard it.
3. `If-Match` uses strong comparison (a weak validator never matches); the comparison must be atomic with the write, for example `WHERE id = $1 AND version = $2`.

</details>

## Concept (25 min)

### Why locks exist

MVCC (Day 40) lets readers and writers coexist, but **two writers of the same row** must take turns. PostgreSQL does this with locks. You mostly use them implicitly; you reach for explicit locks when a transaction must **read something and then decide**, and the decision must hold until it writes.

### Row-level locks

An `UPDATE` or `DELETE` implicitly locks the rows it changes until the transaction ends (commit or rollback). A second transaction that tries to change the same row **waits**. You can also lock rows without modifying them:

```sql
select id, on_hand from products where id in (1, 2) order by id for update;
```

| Clause | Blocks | Use |
| ------ | ------ | --- |
| `FOR UPDATE` | Other `UPDATE`, `DELETE`, `FOR UPDATE`, `FOR SHARE`, `FOR NO KEY UPDATE` on those rows | "I will modify these rows (or decide based on them)" |
| `FOR NO KEY UPDATE` | The same, except it allows foreign-key checks (`FOR KEY SHARE`) | Updating non-key columns (what a plain `UPDATE` takes); less blocking for related inserts |
| `FOR SHARE` | Updates and deletes, but allows other `FOR SHARE` | "Make sure these rows stay as they are while I read them" |
| `FOR KEY SHARE` | Only deletes or key changes | What foreign-key checks take on the parent row |

Modifiers for what to do when a row is already locked:

- default: **wait** until the lock is released;
- **`NOWAIT`**: fail immediately with an error (`55P03`) instead of waiting;
- **`SKIP LOCKED`**: silently skip locked rows. The standard way to build a **job queue** in a table so that several workers each claim different rows:

```sql
update jobs set state = 'running'
where id = (select id from jobs where state = 'queued' order by id for update skip locked limit 1)
returning id;
```

(I ran this: five queued jobs, the first claim returned job 1. With two workers at once, each gets a different job and neither waits.) Locks last until the end of the **transaction**, so `SELECT … FOR UPDATE` only makes sense inside `BEGIN … COMMIT`; in autocommit the lock is released immediately.

Row locks are stored in the row itself, not in a lock table, so locking millions of rows is cheap in memory; what they cost is **waiting**. They do not show up in `pg_locks` per row: in my test `pg_locks` showed only a `RowShareLock` on the *table* (the "someone is locking rows here" marker).

### Table-level locks

Every statement also takes a lock on the table, in one of eight modes. You rarely choose them, but you must know that **DDL is the dangerous one**: `ALTER TABLE` (and `CREATE INDEX` without `CONCURRENTLY`, `DROP`, `TRUNCATE`) takes an `ACCESS EXCLUSIVE` lock that conflicts with *everything*, including plain `SELECT`s.

The nasty effect is the **lock queue**: an `ALTER TABLE` waits behind a long-running query; every *new* query on the table then queues **behind the waiting `ALTER`**, so the table appears frozen even though the blocker is a harmless report. Defenses: run migrations with a short `lock_timeout` and retry (`SET lock_timeout = '2s'`, verified syntax), keep transactions short, and prefer non-blocking forms (`CREATE INDEX CONCURRENTLY`, `ADD CONSTRAINT … NOT VALID`; Days 38, 39 and 45).

### Deadlocks

A **deadlock** is a cycle of waiting: T1 holds a lock T2 needs, while T2 holds a lock T1 needs.

```text
T1: BEGIN; UPDATE products SET on_hand = on_hand - 1 WHERE id = 1;     -- holds row 1
T2: BEGIN; UPDATE products SET on_hand = on_hand - 1 WHERE id = 2;     -- holds row 2
T1:        UPDATE products SET on_hand = on_hand - 1 WHERE id = 2;     -- waits for T2
T2:        UPDATE products SET on_hand = on_hand - 1 WHERE id = 1;     -- waits for T1: cycle
```

Nobody can proceed, so PostgreSQL detects the cycle after `deadlock_timeout` (1 second by default) and **aborts one transaction** with SQLSTATE `40P01`. Expected message (from the PostgreSQL documentation; I could not run two sessions here):

```text
ERROR:  deadlock detected
DETAIL:  Process 4401 waits for ShareLock on transaction 8123; blocked by process 4402.
         Process 4402 waits for ShareLock on transaction 8122; blocked by process 4401.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,2) in relation "products"
```

The other transaction continues. Deadlocks are **normal in concurrent systems**; the right response is prevention plus a retry:

1. **Acquire locks in a consistent order.** The classic fix: if an order touches products 5, 2 and 9, **sort the product ids** and update in that order, so two orders can never hold the locks in opposite order. (Sorting the lines of every order by `product_id` removes the cycle above.)
2. **Lock everything up front**: `SELECT … FROM products WHERE id = ANY($1) ORDER BY id FOR UPDATE` takes all the row locks in one ordered statement, then update.
3. **Keep transactions short**, so there is less time to collide.
4. **Retry on `40P01`** (the `withTransaction` helper of Day 40).
5. Observe: set `log_lock_waits = on`, and look at `pg_stat_activity.wait_event` and `pg_blocking_pids(pid)` when requests pile up.

Other lock-related symptoms: **lock timeouts** (`lock_timeout`, `statement_timeout`, `idle_in_transaction_session_timeout` protect you from a client that holds a transaction open and idle: set the last one), and **hot rows** (a single counter row updated by every request serializes all writers; shard it or avoid it).

### Advisory locks

PostgreSQL offers locks that have **no relation to any row**: you pick a number (or two) and lock *it*, as an application-level mutex shared by all connections:

```sql
select pg_advisory_xact_lock(42);      -- released automatically at transaction end
select pg_try_advisory_xact_lock(42);  -- returns false instead of waiting
```

Uses: "only one instance runs the nightly job", "only one process migrates tenant 7 at a time". Prefer the **transaction-scoped** form (`…_xact_lock`): the **session-scoped** form (`pg_advisory_lock`) survives until the connection closes, and with a connection pool (Day 43) the "session" is a pooled connection that the next request reuses, so a forgotten unlock leaks a lock forever. (Verified: a held advisory lock appears in `pg_locks` as `locktype = advisory`.) They also do not work through a transaction-pooling PgBouncer for session-scoped forms (Day 100).

### Three ways to decrement stock safely

All three prevent overselling; they differ in how much the application does and what happens under contention. Say `$1 = quantity`, `$2 = product id`.

**1. Atomic conditional update (default choice).** One statement checks and changes:

```sql
update products set on_hand = on_hand - $1, version = version + 1
where id = $2 and on_hand >= $1
returning on_hand;
```

Zero rows returned means "not enough stock". Concurrent callers queue on the row lock for microseconds, and the second re-evaluates the `WHERE` against the first's result (I ran it: decrementing 4 from 3 returned zero rows, decrementing 2 from 3 returned `on_hand = 1`). No read, no application decision, no race.

**2. Pessimistic: lock, then think, then write.** When the decision needs more than one value or table (check stock *and* a customer's credit limit *and* a purchase cap):

```sql
begin;
select id, on_hand, price_minor from products where id = any($1) order by id for update;   -- ordered: no deadlocks
-- the application decides, computes totals, validates
update products set on_hand = on_hand - $2 where id = $3;
commit;
```

Correct but the locks are held while the application runs: keep the thinking cheap and never call remote services here.

**3. Optimistic: detect conflict at write time.** Read the row *without locking*, remember its `version`, then write only if it still matches:

```sql
update products set name = $1, price_minor = $2, version = version + 1
where id = $3 and version = $4
returning version;
```

Zero rows returned means someone else changed it first (or the row is gone: a follow-up `SELECT` tells you which; I confirmed both cases return zero rows). The application re-reads and retries, or returns `412`/`409` to the client (Day 34). No locks are held between the read and the write, so it suits **user-facing edits** (think time of minutes) and **low contention**.

| | Atomic update | Pessimistic (`FOR UPDATE`) | Optimistic (version) |
| - | ------------- | -------------------------- | -------------------- |
| Locks held | Only for the statement | From the read until commit | None between read and write |
| Best when | The rule fits in one statement | Complex decisions, high contention on the same rows | Edits with long think time, low contention |
| Failure mode | Zero rows | Waiting, deadlocks, timeouts | Conflicts and retries |
| Hot row under load | Queues, fast | Queues, slower | Many retries: it collapses |

Under **high contention** on the same row, optimistic concurrency wastes work (most attempts fail and retry); use the atomic update or a lock. Under **low contention** with long operations, optimistic is cheap and scales without lock management.

## Code

Stock reservation in the repository (using the `withTransaction` helper from Day 40; `Pool` and `pg` arrive on Day 43):

```ts
export async function reserveStock(client: PoolClient, lines: { productId: number; quantity: number }[]): Promise<void> {
  // lock order = id order: two orders touching the same products cannot deadlock each other
  for (const line of [...lines].sort((a, b) => a.productId - b.productId)) {
    const { rowCount } = await client.query(
      'UPDATE products SET on_hand = on_hand - $1, version = version + 1 WHERE id = $2 AND on_hand >= $1',
      [line.quantity, line.productId],
    );
    if (rowCount === 0) {
      const exists = await client.query('SELECT on_hand FROM products WHERE id = $1', [line.productId]);
      throw exists.rowCount === 0
        ? new AppError(422, 'UNKNOWN_PRODUCT', `Product ${line.productId} does not exist`)
        : new ConflictError('INSUFFICIENT_STOCK', 'Not enough stock', { productId: line.productId, available: exists.rows[0].on_hand, requested: line.quantity });
    }
  }
}
```

Optimistic update in the repository:

```ts
async update(id: number, patch: ProductPatch, expectedVersion: number): Promise<Product> {
  const { rows } = await this.db.query(
    `UPDATE products SET name = COALESCE($1, name), price_minor = COALESCE($2, price_minor), version = version + 1, updated_at = now()
     WHERE id = $3 AND version = $4 RETURNING *`,
    [patch.name ?? null, patch.priceMinor ?? null, id, expectedVersion],
  );
  if (rows[0]) return toProduct(rows[0]);
  const current = await this.db.query('SELECT version FROM products WHERE id = $1', [id]);
  if (current.rowCount === 0) throw new NotFoundError('product', id);
  throw new AppError(412, 'PRECONDITION_FAILED', 'The product was modified by someone else', { details: { currentVersion: current.rows[0].version } });
}
```

## Build (20 min)

**Goal:** reproduce a deadlock, fix it with lock ordering, and implement the three stock strategies in SQL.

**Steps**

1. **Deadlock** (two `psql` sessions, load `db/seed-reports.sql` first). Session A: `begin; update products set on_hand = on_hand - 1 where id = 1;`. Session B: `begin; update products set on_hand = on_hand - 1 where id = 2;`. A: `update … where id = 2;` (waits). B: `update … where id = 1;`. Record which session gets `ERROR: deadlock detected`, how long it took (about one second), and what the other session does next. Write the SQL state you see (`40P01`).
2. **Fix by ordering**: repeat with both sessions updating id 1 then id 2. Show there is no deadlock (the second simply waits for the first to commit).
3. **`FOR UPDATE`**: Session A: `begin; select * from products where id = 1 for update;`. Session B: `update products set name = 'x' where id = 1;` waits. Show `select pid, wait_event_type, wait_event, state, query from pg_stat_activity where datname = current_database();` and `select pg_blocking_pids(<B's pid>);` from a third session, then commit A.
4. **`NOWAIT` and `lock_timeout`**: Session B runs `select … for update nowait;` (immediate error `55P03`), then `set lock_timeout = '1s'; update …;` (error `55P03`/`lock timeout` after one second).
5. **`SKIP LOCKED` queue**: create the `jobs` table from the Concept section, start two sessions that each run the claim statement inside an open transaction and show they receive different ids.
6. **Optimistic**: write `db/optimistic.sql` demonstrating `update … where version = …` returning zero rows after a concurrent change, and the follow-up `select` that distinguishes "stale" from "missing".
7. **Stock strategies**: write one SQL script per strategy (atomic conditional, `FOR UPDATE` then update, version check) for "take 3 units of product 1", and in two sessions run the *same* strategy concurrently against a product with exactly 5 units, so that only one of the two orders of 3 can succeed. Record the outcome for each strategy. For the version-check strategy, show the second session's conflict and the retry that then fails with insufficient stock.
8. Sketch (in `notes/day-041.md`) the TypeScript `reserveStock` ordering rule and why the sort makes deadlocks impossible for orders that touch the same set of products.

**Acceptance criteria**

```bash
# (from your notes) the deadlock experiment shows:  ERROR:  deadlock detected   with DETAIL naming two processes
# after ordering both sessions: no error, the second update proceeds after the first commits
docker compose exec postgres psql -U stockroom -d stockroom -c "select pid, wait_event_type, wait_event, pg_blocking_pids(pid) from pg_stat_activity where wait_event_type = 'Lock';"
# while B is waiting on A: exactly one row, blocked_by = A's pid

docker compose exec -T postgres psql -U stockroom -d stockroom -c "begin; select 1 from products where id=1 for update nowait; commit;"   # works when nobody holds the row

# strategies, product with 5 units, two concurrent orders of 3:
#   atomic conditional update : one session returns a row, the other returns zero rows; on_hand = 2
#   FOR UPDATE then update    : the second waits, then reads 2 and (correctly) refuses; on_hand = 2
#   version check             : the second gets zero rows; after retrying with the new version it sees 2 < 3 and refuses; on_hand = 2
docker compose exec -T postgres psql -U stockroom -d stockroom < db/checks.sql                        # all reconciliation queries return zero rows
```

<details>
<summary>Solution</summary>

Expected two-session transcript for the deadlock (PostgreSQL documentation behavior; yours will show different pids):

```text
-- A
BEGIN;
UPDATE products SET on_hand = on_hand - 1 WHERE id = 1;        -- UPDATE 1
-- B
BEGIN;
UPDATE products SET on_hand = on_hand - 1 WHERE id = 2;        -- UPDATE 1
-- A
UPDATE products SET on_hand = on_hand - 1 WHERE id = 2;        -- (waits)
-- B
UPDATE products SET on_hand = on_hand - 1 WHERE id = 1;        -- after ~1 s: ERROR:  deadlock detected
-- A's update now completes; B's transaction is aborted (needs ROLLBACK)
```

Which session is chosen as the victim is not defined; the one that detects the cycle (the one whose `deadlock_timeout` fires first) usually aborts.

Strategy scripts (`:id` and `:qty` as psql variables):

```sql
-- 1. atomic conditional
update products set on_hand = on_hand - :qty, version = version + 1 where id = :id and on_hand >= :qty returning on_hand;

-- 2. pessimistic
begin;
select on_hand from products where id = :id for update;      -- the second session blocks here until the first commits
-- (decide in the client: if on_hand >= :qty)
update products set on_hand = on_hand - :qty, version = version + 1 where id = :id;
commit;

-- 3. optimistic: read the version first, then
update products set on_hand = on_hand - :qty, version = version + 1 where id = :id and version = :seen_version and on_hand >= :qty returning on_hand;
-- zero rows: re-read (version, on_hand) and decide whether to retry or refuse
```

Why sorting ids prevents deadlocks: a deadlock is a cycle in which every transaction holds one lock and waits for a lock held by the next. If all transactions take locks in ascending id order, every wait edge goes from a held id *a* to a wanted id *b* with *b > a* (a transaction never waits for something smaller than what it already holds). Following a cycle would then give *a < b < … < a*, which is impossible, so no cycle can form. This gives a global order over the resources, and it only works if *every* code path respects it, including other tables (apply the same rule globally: for example products before orders).

Also add `idle_in_transaction_session_timeout` to your Postgres configuration (`alter system set idle_in_transaction_session_timeout = '30s'; select pg_reload_conf();`) so a crashed client cannot hold locks indefinitely.

</details>

## Pitfalls

- **Locks in inconsistent order.** The root cause of most deadlocks. Sort the keys.
- **`SELECT … FOR UPDATE` outside a transaction.** The lock is released immediately: it protects nothing.
- **Holding locks while calling out** (HTTP, email, user input). Everyone queues behind a slow third party.
- **`ALTER TABLE` on a busy table without a `lock_timeout`.** The lock queue freezes the table behind it.
- **Session-level advisory locks with a pool.** The lock outlives the request and the connection returns to the pool locked.
- **Optimistic concurrency on a hot row.** Constant conflicts and retries; use a lock or an atomic update.
- **Ignoring the zero-rows result** of a conditional update, treating it as success.
- **Treating `40P01` as a bug to show users.** It is expected under concurrency: retry.
- **Idle-in-transaction sessions** (a client opens a transaction and goes away): locks held, vacuum blocked. Set `idle_in_transaction_session_timeout`.
- **Deadlocking yourself** with two connections in one request: one holds a lock in a transaction, the other (a pool query) waits for it, and the first waits for the second's result.
- **A single counter row updated by every request** (`UPDATE stats SET hits = hits + 1`): serializes all writers. Batch, shard or use Redis.
- **Assuming `SELECT … FOR SHARE` or a higher isolation level removes the need to design for conflicts.**

## Interview corner

**1. [J] What does `SELECT … FOR UPDATE` do?**
It locks the selected rows until the end of the transaction, so other transactions cannot update, delete or lock them (they wait). It is used to read a row and then modify it based on what you read without a race. It only works inside a transaction.
*Follow-up: what are `NOWAIT` and `SKIP LOCKED`?* `NOWAIT` errors immediately if a row is locked; `SKIP LOCKED` skips locked rows, which is how table-based job queues let several workers claim different jobs.

**2. [J] What is a deadlock and how does PostgreSQL deal with it?**
Two or more transactions each hold a lock the other needs, so none can proceed. PostgreSQL detects the cycle after `deadlock_timeout` and aborts one transaction with SQLSTATE `40P01`; the application should retry it. Prevent deadlocks by acquiring locks in a consistent order and keeping transactions short.
*Follow-up: how do you prevent them in an order system?* Sort the product ids of each order before locking or updating them.

**3. [M] Compare pessimistic and optimistic concurrency control.**
Pessimistic locks the data before working on it (`FOR UPDATE`), preventing conflicts but holding locks and risking waits and deadlocks. Optimistic reads without locks and checks at write time (`WHERE version = ?`), detecting conflicts and retrying: no locks held, ideal for low contention and long think times, bad for hot rows because most attempts fail.
*Follow-up: where would you use each in Stockroom?* An atomic conditional update for stock decrements, optimistic `If-Match` versions for product edits by staff, a lock for multi-table decisions in the order flow.

**4. [M] How would you implement a work queue in PostgreSQL?**
A `jobs` table with a state column; workers claim a job in one statement: `UPDATE jobs SET state='running' WHERE id = (SELECT id FROM jobs WHERE state='queued' ORDER BY id FOR UPDATE SKIP LOCKED LIMIT 1) RETURNING *`. Workers never wait on each other, claimed jobs are invisible to others, and a lease timestamp plus a reaper recovers jobs from crashed workers. For heavier workloads a dedicated queue (BullMQ, Day 85) is better.
*Follow-up: what are the risks?* Table bloat from many updates, polling load, and the need for visibility timeouts and retries.

**5. [M] An `ALTER TABLE` on a busy table made the whole API hang. Why?**
`ALTER TABLE` needs an `ACCESS EXCLUSIVE` lock; it waited behind a long-running query, and every new query on that table queued behind the waiting `ALTER`, so the table looked frozen. Use `SET lock_timeout` so the migration fails fast and retries, kill or avoid long transactions, prefer non-blocking DDL variants and run migrations in quiet periods.
*Follow-up: how do you find the blocker?* `pg_stat_activity` and `pg_blocking_pids()`, then terminate or wait for the blocking session.

**6. [M] What are advisory locks, and what is the pitfall with connection pools?**
Application-defined locks identified by a number, not tied to any row, used as a cross-process mutex. Session-level locks stay until the connection closes or the lock is released, but a pooled connection is reused by later requests, so a missed unlock leaks the lock. Use transaction-scoped advisory locks (`pg_advisory_xact_lock`), which release on commit or rollback.
*Follow-up: why might they fail behind PgBouncer?* In transaction pooling mode consecutive statements can run on different server connections, so a session lock may be taken and released on different ones.

**7. [S] Orders for a flash-sale product all contend on one stock row. Walk through the options.**
Keep the order transaction tiny with an atomic conditional update so the lock is held for microseconds; avoid optimistic retries on this row; accept that updates serialize (a single hot row sustains thousands of updates per second but not more), then scale by sharding the stock into N rows (take from a random shard, with a fallback sweep) with reads summing them, pre-reserving through Redis or a queue that serializes purchases per product, or reservations with expiry decoupled from payment. Measure with a concurrency test and watch lock-wait metrics; return `409 SOLD_OUT` quickly rather than letting requests queue until timeouts.
*Follow-up: how do you keep the shards consistent with the ledger?* Every shard change still writes a movement row; reconciliation checks the sum of shards against the ledger.

**8. [S] How do you diagnose a production incident where requests hang with many connections in `idle in transaction` and `Lock` waits?**
Query `pg_stat_activity` for sessions by `state` and `wait_event_type`, find the root blocker with `pg_blocking_pids`, see its query and `xact_start`, and check application logs for a code path that opened a transaction and awaits something slow or failed to release the client. Mitigate by terminating the blocker (`pg_terminate_backend`), then fix the code (finally-release, timeouts, no remote calls in transactions), set `idle_in_transaction_session_timeout` and `lock_timeout`, add pool and lock-wait metrics and an alert on long transactions.
*Follow-up: how do you prevent recurrence?* Timeouts in the database, `finally` blocks around every client checkout, code review rules about transaction scope, and a test that fails if a transaction outlives its request.

## In a real codebase

The repository keeps locking out of the request path on purpose, and the places where it *would* matter show the same instincts. The write paths run in pipelines, not in concurrent user requests, and CLAUDE.md §6 describes how it avoids two runs of the same pipeline colliding: each pipeline has its own Temporal Schedule and `SyncRun` rows, "every step is idempotent, so a pipeline resumes from the DB", with batch activities short enough that a failed one is retried rather than recovered. That is the coordination problem advisory locks and `SKIP LOCKED` queues solve in plain Postgres, handled instead by a workflow engine (Day 86): a schedule's overlap policy decides what happens when a run is still in progress at the next trigger, and each activity has a bounded duration. For readers, the memoized data version in `analytics-cache.ts` is derived from `SyncRun` rows that "completed a step or stopped running — a run that has only started does not count", a rule that exists *because* a reader must not act on a run that is still in flight, the application-level cousin of "do not read uncommitted data". For schema changes, the migration discipline in CLAUDE.md (committed migrations, `prisma migrate deploy` at start-up, never `db push`) is what stops an `ALTER TABLE` from being applied ad hoc to a live database; the lock-queue risk described above is why production migrations should still run with a `lock_timeout`, which Prisma does not set for you.

## Further reading

- PostgreSQL documentation, "Explicit Locking": https://www.postgresql.org/docs/current/explicit-locking.html
- PostgreSQL documentation, "The SELECT Statement: The Locking Clause": https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE
- PostgreSQL wiki, "Lock Monitoring": https://wiki.postgresql.org/wiki/Lock_Monitoring
