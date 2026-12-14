# Day 39: Indexes and `EXPLAIN ANALYZE`

**Day 39 · Phase 2: Data · Week 6 · Level: Mid**

## Goal

By the end of today you can:

- explain what a B-tree index is, what it costs, and the scan types PostgreSQL uses (sequential, index, index-only, bitmap);
- design composite, partial, covering and expression indexes, and apply the leftmost-column rule;
- read an `EXPLAIN ANALYZE` plan, and list the reasons an index is not used.

## Recall (10 min)

1. (Yesterday) Why must a duplicate SKU be prevented by a constraint and not only by an application check?
2. (Two days ago) What does `row_number() OVER (PARTITION BY … ORDER BY …)` let you do that `GROUP BY` cannot?
3. (Eight days ago, Day 31) Why should write schemas use `.strict()`?

<details>
<summary>Answers</summary>

1. Two concurrent requests can both pass the application check and both insert; only a unique constraint is enforced atomically for every writer.
2. Compute a value per row from related rows without collapsing them, for example "the latest row per group" or a running total.
3. Unknown keys are rejected instead of silently stripped, so clients learn a field was not accepted and mass-assignment attempts fail loudly.

</details>

## Concept (25 min)

All plans below were produced on PostgreSQL (through PGlite) with the Day 36 schema, 200 products and **200,000** stock movements. The timings are from a laptop running WASM Postgres: compare the *shapes and ratios*, not the absolute milliseconds.

### What an index is

Without an index, the only way to find "the movements of product 42" is to read **every row** of the table (a *sequential scan*). An **index** is a separate, sorted data structure that maps column values to the location of the rows, so the database can jump to the right place instead of reading everything.

The default type is the **B-tree**: a balanced tree of sorted keys. Lookups cost `O(log n)` page reads (a few, even for hundreds of millions of rows), and because the keys are sorted it also serves **range scans** (`BETWEEN`, `<`, `>`), **prefix searches** and **`ORDER BY`** without a separate sort. Every `PRIMARY KEY` and `UNIQUE` constraint is backed by one.

Indexes are not free:

- **Writes are slower**: every `INSERT`/`UPDATE`/`DELETE` must also update each index on the table.
- **Space**: in my run the table was 12 MB and the four indexes 4.4 to 6.2 MB each. Many indexes can be bigger than the data.
- **Planner work and maintenance**: more choices, and bloat after many updates.

The rule: **index for the queries you actually run**, verify with `EXPLAIN`, and remove indexes nobody uses.

### Scan types

| Scan | What it does | Typical when |
| ---- | ------------ | ------------ |
| **Seq Scan** | Reads the whole table | No usable index, tiny tables, or the query needs a large fraction of rows |
| **Index Scan** | Walks the index and fetches each matching row from the table | Few matching rows |
| **Index Only Scan** | Answers from the index alone; never touches the table | All needed columns are in the index and the table's visibility map is up to date (after `VACUUM`) |
| **Bitmap Index Scan + Bitmap Heap Scan** | Collects all matching row locations from the index, sorts them, then reads the table pages in order | A moderate number of matches (too many for individual lookups, too few for a full scan) |

The planner chooses by **estimated cost**, using **statistics** about the table (row counts, value distributions, gathered by `ANALYZE`, which `autovacuum` runs automatically). That is why a query that is fast on one table size becomes slow on another, and why stale statistics lead to bad plans.

### Reading `EXPLAIN`

```sql
explain select * from stock_movements where product_id = 42 order by created_at desc limit 20;       -- the plan the planner chose, with estimates
explain (analyze, buffers) select ...;                                                                   -- also RUNS it and reports actual times and rows
```

**`EXPLAIN ANALYZE` executes the statement.** For `INSERT`, `UPDATE` and `DELETE` run it inside `BEGIN; … ROLLBACK;`.

A plan is a tree of **nodes**; read it from the innermost (deepest, most indented) node outward: the leaves read data, the parents combine it. The first query, with no index:

```text
Limit  (cost=4065.53..4065.58 rows=20 width=64) (actual time=11.965..11.991 rows=20 loops=1)
  ->  Sort  (cost=4065.53..4068.02 rows=997 width=64) (actual time=11.962..11.979 rows=20 loops=1)
        Sort Key: created_at DESC
        Sort Method: top-N heapsort  Memory: 27kB
        ->  Seq Scan on stock_movements  (cost=0.00..4039.00 rows=997 width=64) (actual time=0.122..11.219 rows=1000 loops=1)
              Filter: (product_id = 42)
              Rows Removed by Filter: 199000
Execution Time: 12.089 ms
```

What to read in it:

- **`cost=start..total`**: the planner's estimate in arbitrary units (compare plans of one query, not queries with each other).
- **`rows=` (estimate) vs `actual … rows=`**: a big gap means bad statistics.
- **`loops`**: how many times the node ran (inside a nested loop, the actual time is *per loop*: multiply).
- **`Rows Removed by Filter: 199000`**: the red flag. The database read 200,000 rows to keep 1,000, then sorted them to return 20.
- **`Sort`**: a sort that an index could provide for free.
- **`Execution Time`**, and `Buffers` (`shared hit` from cache, `read` from disk) when you ask for them.

### The first index

```sql
create index stock_movements_product_created_idx on stock_movements (product_id, created_at desc);
```

Same query afterwards:

```text
Limit  (cost=0.42..61.59 rows=20 width=64) (actual time=0.134..0.159 rows=20 loops=1)
  ->  Index Scan using stock_movements_product_created_idx on stock_movements  (… rows=20 loops=1)
        Index Cond: (product_id = 42)
Execution Time: 0.176 ms
```

12.089 ms became 0.176 ms (about 70 times faster), the `Sort` node disappeared, and the scan reads only 20 rows: the index is ordered by `(product_id, created_at DESC)`, so the first 20 index entries for product 42 *are* the answer, and the `Limit` stops the scan early. This is the pattern for "latest N per owner" queries, and the same index serves keyset pagination (Day 30).

### Composite indexes: column order matters

A composite B-tree is sorted by its first column, then by the second within equal first values, and so on, like a phone book sorted by last name then first name. Consequences (the **leftmost-prefix rule**):

- It efficiently serves conditions on `product_id`, and on `product_id` **and** `created_at`.
- It does **not** efficiently serve a condition on `created_at` alone, because the entries for one `created_at` value are scattered across every product.

I tested the second case: `WHERE created_at >= '2026-06-01' AND created_at < '2026-06-02'` still used the composite index, but with `Index Searches: 202`, once per distinct product value. That is the **skip scan** that very recent PostgreSQL versions can do; on older versions the same query would have been a sequential scan. With a dedicated `(created_at)` index the plan used **one** index search (`Index Searches: 1`) and ran about 40% faster even here, with a much larger gap on bigger tables. Do not rely on skip scans; design for the leading column.

Rules of thumb for column order:

1. **Equality columns first**, then the range or sort column (`WHERE product_id = ? AND created_at > ?` → `(product_id, created_at)`).
2. Put the column that serves **`ORDER BY`** last, with the same direction.
3. A more selective leading column helps `WHERE`, but serving several queries matters more: one index `(a, b)` replaces a separate `(a)`.
4. An index on `(a, b)` makes a separate index on `(a)` redundant (drop it).

This repository's `ShareholderItem` model shows the rule in practice: it has `@@unique([date, tseCode, shareholderId])` **and** `@@index([tseCode, date])`, with the comment "Analytics load the holders of a set of instruments over a date range." The unique index leads with `date`, so queries that filter by `tseCode` first would not use it efficiently; a second index with the columns in the other order serves them.

### Why an index is not used

Run `EXPLAIN` and look for a `Seq Scan` where you expected an index. The usual causes, each reproduced:

| Cause | Example | Fix |
| ----- | ------- | --- |
| **A function on the indexed column** | `WHERE date(created_at) = '2026-06-01'` → `Seq Scan … Rows Removed by Filter: 199280` (17.9 ms) | Rewrite as a range on the raw column (`created_at >= … AND created_at < …`, 1.1 ms), or create an expression index on `date(created_at)` |
| **Low selectivity**: the condition matches a large fraction of rows | `WHERE reason = 'order'` matched 66,667 of 200,000 rows → `Seq Scan` | Correct: reading a third of the table through an index is slower than scanning it. Do not index low-cardinality columns alone (booleans, status); combine them in a composite or partial index |
| **Leading wildcard** | `LIKE '%roduct 4%'` | A B-tree cannot search the middle of a string. Use `pg_trgm` + GIN, or full-text search |
| **Prefix `LIKE` with a non-C collation** | `LIKE 'Product 4%'` can fail to use a plain B-tree | Index with `text_pattern_ops`, or use a `C` collation |
| **Type mismatch or cast** | comparing a `uuid` column with text, or `integer` with `numeric` | Match the types |
| **Stale statistics** | A big load without `ANALYZE` | `ANALYZE table` |
| **Tiny table** | 200 rows: the planner correctly prefers a Seq Scan (my `products` plans) | None: it is faster |
| **`OR` across different columns, `<>`, `NOT IN`** | | Rewrite with `UNION ALL`, or index each side so a bitmap `OR` can be used |
| **The index does not exist or is `INVALID`** | A failed `CREATE INDEX CONCURRENTLY` leaves an invalid index | Drop and recreate |

(Forcing a plan with `SET enable_seqscan = off` is a diagnostic tool to check that the planner *can* use an index, never a production setting.)

### Covering indexes and index-only scans

If an index contains every column a query needs, PostgreSQL can answer it **without reading the table**. `INCLUDE` adds non-key columns to the index payload:

```sql
create index stock_movements_cover_idx on stock_movements (product_id) include (delta);

explain analyze select sum(delta) from stock_movements where product_id = 42;
-- Index Only Scan using stock_movements_cover_idx   (Heap Fetches: 0, Index Searches: 1)
```

`Heap Fetches: 0` means the table was not touched. Index-only scans depend on the **visibility map**, maintained by `VACUUM`; on a table with lots of recent writes, `Heap Fetches` rises and the benefit shrinks.

### Other index kinds and variants

- **Partial index**: indexes only rows matching a condition: `create index orders_pending_idx on orders (created_at) where status = 'pending';` Small and fast for "the unfinished work" queries; also the mechanism for conditional uniqueness (Day 38).
- **Expression index**: `create index on users (lower(email))` serves `WHERE lower(email) = …`; the query must use the identical expression.
- **Unique index**: enforces uniqueness (Day 38).
- **GIN**: for values that contain many keys: `jsonb` (`@>`), arrays, full-text search (`tsvector`), trigram search. **GiST**: geometric and range types, exclusion constraints. **BRIN**: a tiny index for huge tables whose physical order follows the column (an append-only `created_at`), storing min/max per block range: kilobytes instead of gigabytes, with coarser pruning. **Hash**: equality only; B-tree is nearly always preferable.
- **Foreign keys are not indexed automatically.** An `order_items.order_id` index is almost always needed for joins and for the parent's `DELETE` (otherwise each delete scans the child table).

### Creating, maintaining, removing

- **`CREATE INDEX` blocks writes** to the table while it builds. On a live table use **`CREATE INDEX CONCURRENTLY`**: slower, takes no write lock, cannot run inside a transaction block, and leaves an `INVALID` index if it fails (drop it and retry). Day 45 puts this into migrations.
- **Unused indexes** cost writes and space: find them with `SELECT * FROM pg_stat_user_indexes WHERE idx_scan = 0` (over a representative period) and drop them.
- **Bloat**: heavy update/delete workloads leave dead index entries; `VACUUM` reclaims what it can, `REINDEX CONCURRENTLY` rebuilds.
- Check **index size** (`pg_relation_size`) and **write amplification** on hot tables: a table with 12 indexes writes 13 structures per insert.

## Code

`db/seed-big.sql`:

```sql
insert into products (sku, name, price_minor)
select 'SKU-' || g, 'Product ' || g, (g % 500) + 10 from generate_series(1, 200) g;

insert into stock_movements (product_id, delta, reason, created_at)
select 1 + (g % 200),
       case when g % 3 = 0 then -(1 + g % 7) else (1 + g % 50) end,
       (array['receipt', 'adjustment', 'order'])[1 + g % 3],
       timestamptz '2026-01-01' + (g * interval '2 minutes')
from generate_series(1, 200000) g;

analyze;
```

`db/indexes.sql` (the indexes from today; Stockroom keeps the ones its queries need):

```sql
create index stock_movements_product_created_idx on stock_movements (product_id, created_at desc);
create index stock_movements_created_idx         on stock_movements (created_at);
create index stock_movements_cover_idx           on stock_movements (product_id) include (delta);
create index order_items_order_idx               on order_items (order_id);
create index orders_customer_created_idx         on orders (customer_id, created_at desc);
```

Measure each query before and after:

```bash
docker compose exec -T postgres psql -U stockroom -d stockroom -c \
 "explain (analyze, buffers) select * from stock_movements where product_id = 42 order by created_at desc limit 20;"
```

Expected before: `Seq Scan on stock_movements … Rows Removed by Filter: 199000` plus a `Sort`; after: `Index Scan using stock_movements_product_created_idx … Index Cond: (product_id = 42)` and no `Sort`.

## Build (20 min)

**Goal:** load 100,000+ rows, find the slow queries, fix them with indexes, and record evidence.

**Steps**

1. Reset the database (`scripts/db-reset.sh`), then load `db/seed-big.sql` (scale to **100,000 or more** movements) and run `analyze`.
2. In `db/slow-queries.sql` put these six queries and capture `EXPLAIN (ANALYZE, BUFFERS)` for each **before** any index beyond the primary/unique ones:
   1. latest 20 movements of one product;
   2. all movements of one product in a given month;
   3. total delta per product for a day range;
   4. orders of one customer, newest first (insert 20,000 orders first with `generate_series`);
   5. all items of one order;
   6. `WHERE date(created_at) = '2026-06-01'`.
3. Add `db/indexes.sql` (write the indexes yourself first, then compare). After each index, re-run the affected query and record the plan node types, `Rows Removed by Filter`, `Buffers` and execution time in `notes/day-039.md` in a before/after table.
4. Fix query 6 two ways: rewrite it as a range; and create the expression index `((created_at at time zone 'UTC')::date)` with the exact matching expression in the query, and compare.
5. Demonstrate three cases where an index is **not** used and explain each from the plan: a function on the column, low selectivity (`WHERE reason = 'order'`), and a leading wildcard `LIKE`.
6. Show the cost of indexes: time inserting 50,000 more movements with no secondary indexes, then with all of them. Report index sizes (`pg_relation_size`) versus table size.
7. Create one index with `CREATE INDEX CONCURRENTLY` in one `psql` session while a second session runs a loop of inserts; show the inserts are not blocked (and that the same command inside `BEGIN … COMMIT` is refused).

**Acceptance criteria**

```bash
docker compose exec -T postgres psql -U stockroom -d stockroom -c "explain select * from stock_movements where product_id = 42 order by created_at desc limit 20" | grep -c "Index Scan using stock_movements_product_created_idx"     # 1
docker compose exec -T postgres psql -U stockroom -d stockroom -c "explain select * from stock_movements where product_id = 42 order by created_at desc limit 20" | grep -c Sort    # 0
docker compose exec -T postgres psql -U stockroom -d stockroom -c "explain select sum(delta) from stock_movements where product_id = 42" | grep -c "Index Only Scan"             # 1 (after vacuum)
docker compose exec -T postgres psql -U stockroom -d stockroom -c "explain select * from order_items where order_id = (select id from orders limit 1)" | grep -c "Index"           # >= 1
docker compose exec -T postgres psql -U stockroom -d stockroom -c "select indexrelname, idx_scan from pg_stat_user_indexes where relname='stock_movements' order by 1;"            # the table of index usage
test -s notes/day-039.md && echo "evidence recorded"
```

Your `notes/day-039.md` must show, for at least four queries, the plan node before and after and the speedup factor.

<details>
<summary>Solution</summary>

Index choices and the reasoning for each query:

| Query | Index | Why |
| ----- | ----- | --- |
| 1. latest 20 of a product | `(product_id, created_at desc)` | equality then ordered; no sort; `Limit` stops early |
| 2. one product in a month | the same index | equality + range on the second column |
| 3. total delta per product, day range | `(created_at)` or `(created_at) include (product_id, delta)` | range first; a covering version gives an index-only scan |
| 4. orders of one customer | `(customer_id, created_at desc)` | equality then ordered |
| 5. items of one order | `(order_id)` | the foreign key was not indexed automatically |
| 6. `date(created_at) = …` | rewrite as a range, or `create index on stock_movements (((created_at at time zone 'UTC')::date))` | a function on the column hides the index |

Expression index detail: the query must use the **same expression** (`where (created_at at time zone 'UTC')::date = '2026-06-01'`). Note that `date(created_at)` on a `timestamptz` depends on the session `TimeZone` setting and is not immutable, so PostgreSQL will not allow it in an index; casting after `AT TIME ZONE 'UTC'` makes it immutable.

Insert cost experiment (rough orders of magnitude, your numbers will differ): inserting 50,000 rows into a table with only a primary key takes a few hundred milliseconds; with five secondary indexes, two to three times as long, and each index adds its own write I/O. That is the price of the faster reads.

`CREATE INDEX CONCURRENTLY`:

```sql
-- session 1
create index concurrently stock_movements_reason_idx on stock_movements (reason);
-- session 2, at the same time
insert into stock_movements (product_id, delta, reason) select 1, 1, 'receipt' from generate_series(1, 1000);   -- not blocked

begin;
create index concurrently x on stock_movements (delta);
-- ERROR:  CREATE INDEX CONCURRENTLY cannot run inside a transaction block
```

A plain `CREATE INDEX` in session 1 would have blocked session 2's inserts until it finished. After a failed concurrent build check `\d stock_movements` for an `INVALID` index and drop it.

</details>

## Pitfalls

- **Indexing every column "just in case".** Writes slow down and storage grows; most of those indexes are never used.
- **Wrong column order** in a composite index, or relying on skip scans that older PostgreSQL versions do not have.
- **A function on the indexed column** (`lower(email)`, `date(created_at)`, `col + 1`) in the `WHERE` clause without a matching expression index.
- **Indexing low-cardinality columns alone** (booleans, `status`). Use them inside composite or partial indexes.
- **Trusting `EXPLAIN` without `ANALYZE`**: estimated rows can be far from reality. Compare `rows=` with `actual rows=`.
- **Running `EXPLAIN ANALYZE` on a write without a transaction** and rolling back.
- **Testing on tiny tables.** The planner picks a sequential scan, and you conclude the index "does not work". Test with realistic data volume and distribution.
- **No index on foreign keys.** Slow joins and slow parent deletes.
- **`CREATE INDEX` (non-concurrent) on a busy table.** Blocks writes.
- **Leaving `INVALID` indexes** after a failed concurrent build.
- **Forgetting `ANALYZE` after a bulk load or restore.** Bad plans until autovacuum catches up.
- **Duplicate and redundant indexes** (`(a)` and `(a, b)`).
- **Optimizing the query when the real problem is N+1** (Day 46) or fetching too much data.

## Interview corner

**1. [J] What is a database index and what is the trade-off?**
A separate, sorted structure (usually a B-tree) that lets the database find rows without reading the whole table, speeding up lookups, range queries and sorting. The trade-off is slower writes (every index is updated on each insert, update and delete) and extra storage.
*Follow-up: does a primary key have an index?* Yes, a unique B-tree index is created for every primary key and unique constraint.

**2. [J] A query is slow. What do you do first?**
Run `EXPLAIN (ANALYZE, BUFFERS)` on realistic data, look at the scan types, rows removed by filter, sorts, and the gap between estimated and actual rows, then fix the cause: add or change an index, rewrite the query, update statistics. I verify the improvement with a before/after plan.
*Follow-up: is `EXPLAIN ANALYZE` safe on an `UPDATE`?* It executes the statement, so I wrap it in a transaction and roll back.

**3. [M] Explain composite index column order.**
A composite B-tree is sorted by the first column, then the second within it, and so on. It serves conditions that use a leading prefix of its columns. Equality columns go first, then the range or sort column. `(product_id, created_at DESC)` serves "latest N for a product" with no sort, but is not an efficient answer to a query on `created_at` alone.
*Follow-up: does `(a, b)` make `(a)` redundant?* Yes, for queries on `a` alone; drop the single-column index.

**4. [M] Why might PostgreSQL ignore an index?**
The condition applies a function or cast to the column; the query is not selective (a third of the table matches, so a sequential scan is cheaper); a leading-wildcard `LIKE`; a type mismatch; stale statistics; the table is small; or the index is invalid or does not match the `ORDER BY` direction. The plan shows `Seq Scan` with `Rows Removed by Filter`, and I fix the query or index accordingly.
*Follow-up: how do you handle `WHERE lower(email) = $1`?* Create an expression index on `lower(email)` (or a case-insensitive type) and use exactly that expression.

**5. [M] What are index-only scans and covering indexes?**
If an index contains all the columns a query needs, PostgreSQL can answer from the index without visiting the table. `INCLUDE` adds payload columns without making them part of the sort key. It relies on the visibility map from `VACUUM`: on write-heavy tables `Heap Fetches` grows and the advantage shrinks.
*Follow-up: what is the downside of a covering index?* A larger index, slower writes, and it only helps the queries it covers.

**6. [M] How do you add an index to a large production table?**
`CREATE INDEX CONCURRENTLY`, which avoids blocking writes, outside a transaction, then check it is `VALID`, verify with `EXPLAIN` that queries use it and watch replication lag and I/O. A plain `CREATE INDEX` blocks writes for the whole build.
*Follow-up: what if it fails halfway?* It leaves an `INVALID` index that still costs writes; drop it and retry.

**7. [S] A table with 800 million time-series rows is slow and its indexes are huge. What are your options?**
Reduce what is indexed (partial indexes for recent or active data, drop unused ones), use **BRIN** for the append-only time column (kilobytes instead of gigabytes), **partition** by time so queries touch only relevant partitions and old partitions can be detached or dropped cheaply, make queries use the partition key, use covering indexes for hot aggregates, pre-aggregate (rollup tables or materialized views) for dashboards, and archive cold data. Measure with real queries: the right answer depends on read patterns.
*Follow-up: what does partitioning cost?* More complex DDL and migrations, constraints that must include the partition key, and per-partition indexes; it pays off when queries prune partitions.

**8. [S] Explain how you would find which indexes to add and which to remove in a running system.**
Collect real query workloads (`pg_stat_statements` for the slowest and most frequent statements, slow query logs), run `EXPLAIN` on the top offenders, add indexes for the clear wins, and verify by measuring again. For removal, look at `pg_stat_user_indexes.idx_scan` over a long enough period (including month-end jobs), check for duplicates and redundant prefixes, and drop with a plan to recreate quickly. Treat each index as a cost with a justification, and keep the DDL in migrations.
*Follow-up: what is the risk of dropping an index that looks unused?* A rare but important query (a monthly report, a failover path) becomes very slow; check on replicas too, because statistics are per server.

## In a real codebase

The Prisma schema in [prisma/schema.prisma](../../../../prisma/schema.prisma) declares nine `@@index` entries, and each is the answer to a specific access path, which is how indexes should be justified. `FundAum` has `@@unique([regNum, date])` (one AUM row per fund per day, and the index serves "the series of one fund") plus `@@index([date])` for queries that filter by day across all funds; the repository's `getAsOf()` runs a raw `SELECT MAX("date") FROM "FundAum"` precisely so that PostgreSQL answers it with one lookup on that `date` index (the comment in `src/modules/fund-series/fund-series.as-of.ts` says Prisma's `aggregate` would wrap the query in a `OFFSET` subquery that prevents it). `ShareholderItem` is the leftmost-prefix example from the lesson: a unique index on `(date, tseCode, shareholderId)` and a separate `@@index([tseCode, date])` "because analytics load the holders of a set of instruments over a date range", the reverse column order. `SyncRun` has `@@index([pipeline, startedAt])` for "the latest runs of a pipeline", an equality-then-sort composite exactly like `(product_id, created_at desc)`. CLAUDE.md §6 also records the operational side: "`ShareholderItem` has a `(tseCode, date)` index for the range loads", and, for `SebaBrokerTrading`, indexes on `(exchange, segment, periodStart)` and `(periodStart)`. What the schema cannot express in Prisma are partial, expression and covering indexes (`WHERE`, `INCLUDE`, `lower(...)`); those are added with hand-written SQL in a migration, which the migration rule in CLAUDE.md requires to be committed with the schema change.

## Further reading

- PostgreSQL documentation, "Indexes": https://www.postgresql.org/docs/current/indexes.html
- PostgreSQL documentation, "Using EXPLAIN": https://www.postgresql.org/docs/current/using-explain.html
- Use The Index, Luke: https://use-the-index-luke.com/
