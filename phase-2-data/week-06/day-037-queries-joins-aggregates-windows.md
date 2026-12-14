# Day 37: Queries: joins, aggregates, subqueries, window functions

**Day 37 · Phase 2: Data · Week 6 · Level: Junior to Mid**

## Goal

By the end of today you can:

- write `SELECT` queries with `WHERE`, `ORDER BY`, `LIMIT`, `JOIN`s (inner, left), `GROUP BY` and `HAVING`, and say in what order SQL actually evaluates them;
- use subqueries, `EXISTS`, CTEs and set operations, and the `NULL` rules that trip everyone up;
- use window functions (running totals, rank, row number, `LAG`) and `ON CONFLICT` upserts.

## Recall (10 min)

1. (Yesterday) Why a surrogate primary key plus a unique constraint on the natural key?
2. (Two days ago) Why does `order_items` copy `unit_price_minor` from `products`?
3. (Sixteen days ago, Day 21) What four things does your Lab 1 checker verify about movements?

<details>
<summary>Answers</summary>

1. Natural keys change and sometimes turn out not to be unique, and they are copied into every referencing table; a surrogate id is stable and compact, and the unique constraint still enforces the business rule.
2. It records the price actually charged: a deliberate denormalization for history. Order totals must not change when the catalogue price changes.
3. That a movement can be created (201 + Location), that stock goes up and an over-withdrawal returns 409, that invalid input is 422, and that the collection rejects `DELETE` with 405.

</details>

## Concept (25 min)

All results below come from running the queries on PostgreSQL (through PGlite) against the Day 36 schema and the report seed at the bottom of this lesson.

### How a query is evaluated

You **write** `SELECT … FROM … WHERE … GROUP BY … HAVING … ORDER BY … LIMIT`. The database **evaluates** in a different order, which explains most "why can't I use this alias here?" errors:

```text
FROM / JOIN      build the set of rows to work with
WHERE            filter rows (before grouping)
GROUP BY         form groups
HAVING           filter groups (after aggregation)
SELECT           compute the output expressions and aliases
DISTINCT
ORDER BY         can use SELECT aliases
LIMIT / OFFSET
```

So `WHERE` cannot use an aggregate (the groups do not exist yet) and cannot use a `SELECT` alias; `HAVING` can use aggregates; `ORDER BY` can use aliases.

### Basics

```sql
select sku, name, price_minor
from products
where price_minor between 20 and 200 and name ilike '%bolt%'
order by price_minor desc, id
limit 10;
```

Useful facts: string literals use single quotes; double quotes are for identifiers. `ILIKE` is case-insensitive `LIKE`. Always put a deterministic `ORDER BY` (with a tiebreaker) before `LIMIT`: without it, which rows you get is undefined (Day 30). Select only the columns you need: `SELECT *` fetches data you do not use and breaks code when columns are added.

### NULL: the three-valued logic

`NULL` is "unknown". Any comparison with it is unknown, and `WHERE` keeps only rows where the condition is **true**:

```sql
select 1 where null = null;         -- no row: NULL = NULL is unknown, not true
select 1 where null is null;        -- a row: use IS NULL / IS NOT NULL
select 1 where 5 <> null;           -- no row
```

Consequences: `NOT IN (subquery)` returns nothing if the subquery yields a single `NULL` (use `NOT EXISTS`); aggregates ignore `NULL`s except `COUNT(*)` (`count(*)` counts rows, `count(col)` counts non-null values: in my seed, 3 orders gave `count(*) = 3` and `count(idempotency_key) = 0`); `coalesce(x, default)` replaces `NULL`; `x IS DISTINCT FROM y` compares treating two `NULL`s as equal.

### Joins

A join combines rows from two tables that satisfy a condition.

```sql
select o.id as order_id, u.email, p.sku, i.quantity,
       i.quantity * i.unit_price_minor as line_minor
from order_items i
join orders   o on o.id = i.order_id
join users    u on u.id = o.customer_id
join products p on p.id = i.product_id
order by o.created_at, p.sku;
```

Result (5 rows, one per order line):

| order_id (…01 / 02 / 03) | email | sku | quantity | line_minor |
| ------------------------ | ----- | --- | -------- | ---------- |
| 01 | ada@example.test | BOLT-1 | 3 | 375 |
| 01 | ada@example.test | NUT-1 | 10 | 400 |
| 02 | bob@example.test | BOLT-1 | 20 | 2500 |
| 02 | bob@example.test | WASH-1 | 100 | 1500 |
| 03 | ada@example.test | SCR-1 | 2 | 120 |

| Join | Returns |
| ---- | ------- |
| `INNER JOIN` (`JOIN`) | Only rows with a match on both sides |
| `LEFT JOIN` | All left rows; right columns are `NULL` where there is no match |
| `RIGHT JOIN` | Mirror image; rarely needed (swap the tables instead) |
| `FULL JOIN` | All rows from both sides |
| `CROSS JOIN` | Every combination (a Cartesian product): usually a bug when unintended |

**Anti-join**: "rows in A with no match in B". Two correct ways, which gave the same answer (`GLUE-1`, the product never ordered):

```sql
select p.sku from products p
left join order_items i on i.product_id = p.id
where i.id is null;                                         -- left join + IS NULL

select p.sku from products p
where not exists (select 1 from order_items i where i.product_id = p.id);   -- NOT EXISTS (preferred: clear intent, safe with NULLs)
```

**Join gotchas**: a condition on the right table placed in `WHERE` turns a `LEFT JOIN` into an inner join (put it in the `ON` clause); joining one-to-many tables and then aggregating **multiplies rows** (a join from orders to items to payments sums the order total once per payment); duplicate column names need aliases.

### Aggregation

```sql
select p.sku,
       sum(i.quantity)                          as units,
       sum(i.quantity * i.unit_price_minor)     as revenue_minor,
       count(distinct i.order_id)               as orders
from order_items i
join products p on p.id = i.product_id
join orders   o on o.id = i.order_id
where o.status <> 'cancelled'
group by p.sku
having sum(i.quantity) >= 10
order by revenue_minor desc;
```

| sku | units | revenue_minor | orders |
| --- | ----- | ------------- | ------ |
| BOLT-1 | 23 | 2875 | 2 |
| WASH-1 | 100 | 1500 | 1 |
| NUT-1 | 10 | 400 | 1 |

Rules: every selected column must be in `GROUP BY` or inside an aggregate. `WHERE` filters rows before grouping (the cancelled order is excluded from the sums); `HAVING` filters groups. The aggregates: `count`, `sum`, `avg`, `min`, `max`, `string_agg`, `array_agg`. **`FILTER`** computes several conditional aggregates in one pass:

```sql
select count(*) as all_orders,
       count(*) filter (where status = 'paid')      as paid,
       count(*) filter (where status = 'cancelled') as cancelled,
       avg(total_minor)::int                        as avg_total
from orders;
-- all_orders 3 | paid 2 | cancelled 1 | avg_total 1632
```

### Subqueries and CTEs

```sql
-- scalar subquery inside an expression
select p.sku,
       coalesce(r.revenue, 0) as revenue,
       round(100.0 * coalesce(r.revenue, 0) / (select sum(quantity * unit_price_minor) from order_items), 1) as pct
from products p
left join (select product_id, sum(quantity * unit_price_minor) as revenue from order_items group by product_id) r
       on r.product_id = p.id
order by revenue desc, p.sku;
```

A **CTE** (`WITH name AS (...)`) names an intermediate result and makes long queries readable:

```sql
with revenue as (
  select product_id, sum(quantity * unit_price_minor) as r from order_items group by product_id
)
select p.sku, coalesce(revenue.r, 0) as revenue,
       round(100.0 * coalesce(revenue.r, 0) / (select sum(r) from revenue), 1) as pct
from products p left join revenue on revenue.product_id = p.id
order by revenue desc, p.sku;
```

| sku | revenue | pct |
| --- | ------- | --- |
| BOLT-1 | 2875 | 58.7 |
| WASH-1 | 1500 | 30.6 |
| NUT-1 | 400 | 8.2 |
| SCR-1 | 120 | 2.5 |
| GLUE-1 | 0 | 0.0 |

(Since PostgreSQL 12, a simple CTE is inlined and optimized like a subquery unless it is referenced more than once or marked `MATERIALIZED`.) `EXISTS (subquery)` tests for the presence of rows and stops at the first. `IN (subquery)` is fine when the subquery cannot return `NULL`.

### Window functions

A **window function** computes a value *per row* using related rows, **without collapsing the rows** (unlike `GROUP BY`). Syntax: `function() OVER (PARTITION BY … ORDER BY …)`.

```sql
-- the stock ledger with a running balance per product
select id, delta, reason,
       sum(delta) over (partition by product_id order by created_at, id) as balance
from stock_movements
where product_id = 1
order by created_at, id;
```

| id | delta | reason | balance |
| -- | ----- | ------ | ------- |
| 1 | 100 | receipt | 100 |
| 5 | -3 | order | 97 |
| 7 | -20 | order | 77 |
| 9 | 50 | receipt | 127 |
| 10 | -7 | adjustment | 120 |

(The last balance, 120, is `products.on_hand` for product 1: the ledger *is* the stock, and window functions can rebuild the stock at any past time.) Others you will use:

```sql
rank() over (order by revenue desc)                               -- ties share a rank, gaps follow
row_number() over (partition by product_id order by created_at desc, id desc)   -- 1,2,3 ...
lag(delta) over (order by created_at, id)                         -- the previous row's value (NULL for the first)
lead(...), first_value(...), sum(...) over (... rows between 6 preceding and current row)   -- moving windows
```

**Top row per group** is the most common use of `row_number()`:

```sql
select product_id, delta, reason, created_at
from (
  select m.*, row_number() over (partition by product_id order by created_at desc, id desc) as rn
  from stock_movements m
) t
where rn = 1;                          -- the latest movement of each product
```

(PostgreSQL's `DISTINCT ON (product_id) … ORDER BY product_id, created_at DESC` is a shorter, Postgres-only equivalent.)

### Dates and series

`date_trunc('day', created_at)` buckets timestamps; `generate_series` produces a row per day so days without activity still appear:

```sql
select d::date as day, coalesce(sum(m.delta), 0) as net
from generate_series('2026-12-01'::date, '2026-12-05'::date, '1 day') d
left join stock_movements m on m.created_at::date = d::date
group by d order by d;
-- 12-01: 850 | 12-02: -13 | 12-03: -120 | 12-04: 50 | 12-05: -7
```

(Day buckets of a `timestamptz` depend on the session's time zone: do reporting in an explicit zone, `at time zone 'UTC'`.)

### Upsert, returning, set operations

```sql
insert into products (sku, name, price_minor)
values ('BOLT-1', 'Bolt M6 (new)', 130)
on conflict (sku) do update
  set name = excluded.name, price_minor = excluded.price_minor,
      version = products.version + 1, updated_at = now()
returning id, sku, version;                    -- insert or update in one atomic statement
```

`excluded` is the row you tried to insert. `ON CONFLICT DO NOTHING` skips duplicates. `RETURNING` gives back the written rows (so you do not need a second query for generated ids). `UNION ALL` concatenates result sets (`UNION` also removes duplicates, at a cost).

### Habits that keep queries fast and correct

- Name columns, alias tables, qualify columns when more than one table is involved.
- Filter early, select few columns, avoid functions on indexed columns in `WHERE` (`lower(email) = …` needs an index on `lower(email)`; Day 39).
- Use parameters, never string concatenation (Day 43).
- Read results of aggregates over joins critically: count rows before and after each join.
- Use `EXPLAIN` when in doubt (Day 39).

## Code

`db/seed-reports.sql` (the dataset behind every result above; load it after `db/schema.sql` on a fresh database):

```sql
insert into users (id, email, password_hash, role) values
 ('00000000-0000-4000-8000-000000000001', 'admin@stockroom.test', 'x', 'admin'),
 ('00000000-0000-4000-8000-000000000002', 'ada@example.test',     'x', 'customer'),
 ('00000000-0000-4000-8000-000000000003', 'bob@example.test',     'x', 'customer');

insert into products (sku, name, price_minor) values
 ('BOLT-1', 'Bolt M6', 125), ('NUT-1', 'Nut M6', 40), ('WASH-1', 'Washer', 15), ('SCR-1', 'Screw 4x30', 60), ('GLUE-1', 'Glue', 899);

insert into stock_movements (product_id, delta, reason, created_at) values
 (1, 100, 'receipt',    '2026-12-01 09:00+00'), (2, 200, 'receipt', '2026-12-01 09:00+00'),
 (3, 500, 'receipt',    '2026-12-01 09:00+00'), (4,  50, 'receipt', '2026-12-01 09:00+00'),
 (1,  -3, 'order',      '2026-12-02 10:00+00'), (2, -10, 'order',   '2026-12-02 10:00+00'),
 (1, -20, 'order',      '2026-12-03 11:00+00'), (3,-100, 'order',   '2026-12-03 11:00+00'),
 (1,  50, 'receipt',    '2026-12-04 08:00+00'), (1,  -7, 'adjustment', '2026-12-05 12:00+00');

insert into orders (id, customer_id, status, total_minor, created_at) values
 ('10000000-0000-4000-8000-000000000001', '00000000-0000-4000-8000-000000000002', 'paid',      3*125 + 10*40,  '2026-12-02 10:00+00'),
 ('10000000-0000-4000-8000-000000000002', '00000000-0000-4000-8000-000000000003', 'paid',      20*125 + 100*15, '2026-12-03 11:00+00'),
 ('10000000-0000-4000-8000-000000000003', '00000000-0000-4000-8000-000000000002', 'cancelled', 2*60,          '2026-12-04 15:00+00');

insert into order_items (order_id, product_id, quantity, unit_price_minor) values
 ('10000000-0000-4000-8000-000000000001', 1,   3, 125), ('10000000-0000-4000-8000-000000000001', 2, 10, 40),
 ('10000000-0000-4000-8000-000000000002', 1,  20, 125), ('10000000-0000-4000-8000-000000000002', 3, 100, 15),
 ('10000000-0000-4000-8000-000000000003', 4,   2,  60);

update products p set on_hand = coalesce((select sum(delta) from stock_movements m where m.product_id = p.id), 0);
```

Run it and a query:

```bash
bash scripts/db-reset.sh
docker compose exec -T postgres psql -U stockroom -d stockroom -v ON_ERROR_STOP=1 < db/seed-reports.sql
docker compose exec -T postgres psql -U stockroom -d stockroom -c "select sku, on_hand from products order by id;"
```

Expected: `BOLT-1 120`, `NUT-1 190`, `WASH-1 400`, `SCR-1 50`, `GLUE-1 0`.

## Build (20 min)

**Goal:** write Stockroom's report queries in `db/queries.sql` and check each against the seed.

**Steps**

1. Load `db/seed-reports.sql` into a fresh database.
2. In `db/queries.sql` write, with a comment above each describing what it answers:
   1. Revenue per customer (email), excluding cancelled orders, highest first.
   2. Products with **less than 100 units on hand**, with their on-hand and the units sold in the last 30 days (zero if none: use a `LEFT JOIN`), ordered by on-hand.
   3. Products that have **never** been ordered (the anti-join, written with `NOT EXISTS`).
   4. The **stock ledger with a running balance** for every product, and a check that the last balance equals `products.on_hand` (zero mismatches).
   5. The **top-selling product per customer** (by units, excluding cancelled orders) using `row_number()`.
   6. **Daily net stock change** for the seed's date range, including days with no movement (`generate_series`).
   7. The **rank of each product by revenue** with `rank()`, including products with no sales (rank them last).
   8. A **month-over-month** style comparison using `lag()`: for each product, each movement's delta and the previous movement's delta, and the difference.
   9. An **upsert** that loads a CSV-like list of `(sku, name, price_minor)` rows, increments `version` for changed rows only (`WHERE products.price_minor IS DISTINCT FROM excluded.price_minor`), and returns which rows changed.
3. Run the file and record the output in `notes/day-037.md`; for queries 2 and 5 explain how a wrong `JOIN` or a `WHERE` on a `LEFT JOIN`'s right table would change the answer.
4. Write one deliberately **wrong** query (a join that multiplies rows before aggregating: join `orders` to both `order_items` and `stock_movements` and sum `total_minor`), show the inflated number and fix it with a pre-aggregated subquery.

**Acceptance criteria**

```bash
docker compose exec -T postgres psql -U stockroom -d stockroom -v ON_ERROR_STOP=1 -f /dev/stdin < db/queries.sql >/dev/null && echo "all queries run"
# 1. customers: bob@example.test 4000 (2500+1500), ada@example.test 775 (375+400); cancelled order excluded
# 3. never ordered: GLUE-1
# 4. mismatches: 0 rows
# 5. top product per customer: ada → NUT-1 (10 units), bob → WASH-1 (100 units)
# 6. five rows: 850, -13, -120, 50, -7
# 2. low stock: GLUE-1 (0 on hand, 0 sold), SCR-1 (50, 0 sold in the window)
# 7. ranks: BOLT-1 1, WASH-1 2, NUT-1 3, SCR-1 4, GLUE-1 5
# 9. returns BOLT-1 (updated, version 2) and PIN-1 (inserted); NUT-1 is absent because nothing changed
# the deliberately wrong query returns 9670; select sum(total_minor) from orders returns 4895
```

<details>
<summary>Solution</summary>

```sql
-- 1. revenue per customer, excluding cancelled
select u.email, sum(i.quantity * i.unit_price_minor) as revenue_minor
from orders o
join users u on u.id = o.customer_id
join order_items i on i.order_id = o.id
where o.status <> 'cancelled'
group by u.email
order by revenue_minor desc;

-- 2. low stock, with units sold in the last 30 days (relative to the data: use a fixed date for the seed)
select p.sku, p.on_hand, coalesce(s.units, 0) as units_30d
from products p
left join (
  select i.product_id, sum(i.quantity) as units
  from order_items i join orders o on o.id = i.order_id
  where o.status <> 'cancelled' and o.created_at >= timestamptz '2026-12-10' - interval '30 days'
  group by i.product_id
) s on s.product_id = p.id
where p.on_hand < 100
order by p.on_hand;

-- 3. never ordered
select p.sku from products p
where not exists (select 1 from order_items i where i.product_id = p.id);

-- 4. ledger with running balance, and the reconciliation check
select m.product_id, m.id, m.delta, m.reason,
       sum(m.delta) over (partition by m.product_id order by m.created_at, m.id) as balance
from stock_movements m
order by m.product_id, m.created_at, m.id;

select p.id, p.on_hand, l.ledger
from products p
join (select product_id, sum(delta) as ledger from stock_movements group by product_id) l on l.product_id = p.id
where p.on_hand <> l.ledger;                                   -- must return zero rows

-- 5. top product per customer by units
select email, sku, units from (
  select u.email, p.sku, sum(i.quantity) as units,
         row_number() over (partition by u.id order by sum(i.quantity) desc, p.sku) as rn
  from orders o
  join users u on u.id = o.customer_id
  join order_items i on i.order_id = o.id
  join products p on p.id = i.product_id
  where o.status <> 'cancelled'
  group by u.id, u.email, p.sku
) t where rn = 1;

-- 6. daily net change
select d::date as day, coalesce(sum(m.delta), 0) as net
from generate_series((select min(created_at)::date from stock_movements), (select max(created_at)::date from stock_movements), interval '1 day') d
left join stock_movements m on m.created_at::date = d::date
group by d order by d;

-- 7. rank including unsold products last
select p.sku, coalesce(r.revenue, 0) as revenue,
       rank() over (order by coalesce(r.revenue, 0) desc) as rnk
from products p
left join (select product_id, sum(quantity * unit_price_minor) as revenue from order_items group by product_id) r on r.product_id = p.id;

-- 8. delta versus previous movement
select product_id, id, delta,
       lag(delta) over (partition by product_id order by created_at, id) as prev_delta,
       delta - lag(delta) over (partition by product_id order by created_at, id) as change
from stock_movements order by product_id, created_at, id;

-- 9. conditional upsert: touch only rows whose price changes
insert into products (sku, name, price_minor)
values ('BOLT-1', 'Bolt M6', 130), ('NUT-1', 'Nut M6', 40), ('PIN-1', 'Pin', 20)
on conflict (sku) do update
  set price_minor = excluded.price_minor, version = products.version + 1, updated_at = now()
  where products.price_minor is distinct from excluded.price_minor
returning sku, version, (xmax = 0) as inserted;               -- NUT-1 is not returned: nothing changed
```

The multiplying join (deliberately wrong):

```sql
-- WRONG: orders x order_items x stock_movements multiplies each order by (#items x #movements of its order)
select sum(o.total_minor) from orders o
join order_items i on i.order_id = o.id
left join stock_movements m on m.order_id = o.id;

-- RIGHT: aggregate each many-side to one row per order first, or avoid the join
select sum(total_minor) from orders;
```

Notes: in query 9, `(xmax = 0)` is a Postgres idiom that distinguishes inserted rows from updated ones in `RETURNING`; in query 5 a window function runs over the *grouped* result, which is why `sum(i.quantity)` appears inside `row_number()`'s `ORDER BY`; in query 2 the date filter is inside the subquery so it does not turn the `LEFT JOIN` into an inner join.

</details>

## Pitfalls

- **Aggregating after a one-to-many join** without realizing rows multiplied. Compare totals against a join-free query.
- **A `WHERE` condition on the right table of a `LEFT JOIN`.** It removes the unmatched rows: put it in `ON`.
- **`NOT IN` with a subquery that can contain `NULL`.** Returns no rows; use `NOT EXISTS`.
- **`SELECT *` in application queries.** Breaks when columns are added, wastes bandwidth, defeats covering indexes.
- **No `ORDER BY` with `LIMIT`**, or an `ORDER BY` without a unique tiebreaker. Nondeterministic pages.
- **`COUNT(col)` when you meant `COUNT(*)`**, and vice versa.
- **Selecting non-grouped columns** (an error in Postgres, silently wrong in some other databases).
- **Window functions in `WHERE`.** They are evaluated after `WHERE`; wrap in a subquery or CTE.
- **Day bucketing with `timestamptz` in the session time zone** and then comparing reports across machines.
- **Integer division**: `5 / 2 = 2` in SQL; cast (`5::numeric / 2`) when you need fractions.
- **Cartesian products** from forgotten join conditions: a query that is suddenly slow and returns millions of rows.
- **String building of SQL** (Day 43): the reason every query above uses parameters in application code.

## Interview corner

**1. [J] What is the difference between `WHERE` and `HAVING`?**
`WHERE` filters individual rows before grouping and cannot use aggregates; `HAVING` filters groups after aggregation and can. For example, exclude cancelled orders with `WHERE status <> 'cancelled'`, then keep products with `HAVING sum(quantity) >= 10`.
*Follow-up: can `WHERE` use a `SELECT` alias?* No: `WHERE` is evaluated before `SELECT`; `ORDER BY` can use aliases.

**2. [J] Explain inner join versus left join.**
An inner join returns only rows that have a match in both tables; a left join returns every row of the left table and fills the right table's columns with `NULL` when no match exists. A left join plus `WHERE right.id IS NULL` finds rows with no related rows.
*Follow-up: why can a `WHERE` on the right table break a left join?* It filters out the `NULL` rows, turning it into an inner join; put such conditions in the `ON` clause.

**3. [J] What does `GROUP BY` do and what must the `SELECT` list contain?**
It groups rows with equal values of the listed expressions and lets you compute aggregates per group. Every selected column must either be a grouped expression or be inside an aggregate function.
*Follow-up: `COUNT(*)` versus `COUNT(column)`?* `COUNT(*)` counts rows; `COUNT(column)` counts non-null values.

**4. [M] What is a window function and how does it differ from `GROUP BY`?**
A function computed over a set of rows related to the current row (`OVER (PARTITION BY … ORDER BY …)`) that returns a value for *every row* without collapsing them, unlike `GROUP BY` which returns one row per group. Examples: running totals, `rank`, `row_number`, `lag`.
*Follow-up: how do you get the latest row per group?* `row_number() OVER (PARTITION BY group ORDER BY created_at DESC, id DESC)` in a subquery, filtered to `rn = 1`, or Postgres' `DISTINCT ON`.

**5. [M] `NOT IN` returned no rows although there should be some. Why?**
The subquery contained a `NULL`: `x NOT IN (…, NULL)` evaluates to unknown for every row, so none pass. Use `NOT EXISTS`, or exclude nulls in the subquery.
*Follow-up: what does `NULL = NULL` return?* Unknown (not true); use `IS NULL` or `IS NOT DISTINCT FROM`.

**6. [M] How would you reconstruct stock at a past date from the ledger?**
Sum the signed movement deltas up to that timestamp per product: `SELECT product_id, sum(delta) FROM stock_movements WHERE created_at <= $1 GROUP BY product_id`, or with a window function if you want the whole series. This works because the ledger is append-only; with an index on `(product_id, created_at)` it is fast per product, and snapshots reduce the scan for old dates.
*Follow-up: how do you keep it fast with 100 million movements?* Periodic snapshots (balance at month end) plus the delta since the last snapshot, or partitioning by time.

**7. [S] A report joins orders, items and payments and the totals are three times too high. Diagnose and fix.**
Joining a parent to two independent many-sides multiplies rows (each order line repeated once per payment), so a sum of an order-level column is inflated. I verify by comparing against a join-free aggregate, then restructure: aggregate each child table to one row per parent in a subquery or CTE, then join those, or compute each measure separately. For counts, use `count(distinct …)`, understanding its cost.
*Follow-up: how do you prevent it in the future?* A reconciliation test comparing report totals with source totals, and code review for any aggregate over a multi-join.

**8. [S] When would you choose a CTE, a subquery, a view or a materialized view?**
A subquery or CTE for query-local structure (CTEs mainly for readability; since PostgreSQL 12 they are inlined unless used repeatedly or marked `MATERIALIZED`, so they are not optimization fences by default). A view to name a reusable query and to centralize rules such as "not deleted" (it runs every time). A materialized view when the result is expensive and slightly stale data is acceptable: it stores rows, can be indexed and is refreshed on a schedule or by trigger, which makes the refresh strategy and staleness a design decision.
*Follow-up: how do you refresh without blocking readers?* `REFRESH MATERIALIZED VIEW CONCURRENTLY`, which needs a unique index on the view.

## In a real codebase

This repository mostly lets Prisma generate its SQL, and drops to raw SQL where the generated query is the wrong shape. [src/modules/fund-series/fund-series.as-of.ts](../../../../src/modules/fund-series/fund-series.as-of.ts) contains `SELECT MAX("date") AS "date" FROM "FundAum"` as a `$queryRaw`, with a comment explaining why: Prisma's `aggregate` wraps the table in a subquery with `OFFSET`, which stops Postgres from answering `MAX` with a single lookup on the `date` index. It is a good example of the habit "know the SQL your tool generates, and replace it when it costs you". The code base has about a dozen `$queryRaw` call sites, the holder-snapshot loader among them (CLAUDE.md: "`ShareholderItem` is read per batch of instruments with a raw query into typed arrays"), always for set-based reads over large tables, where one query replaces thousands. The analytics layer also does in JavaScript what a window function does in SQL: "implied net flow" walks consecutive observations `i-1 → i` of each fund's series, which is `LAG(aum) OVER (PARTITION BY fund ORDER BY date)` in SQL. The choice to compute it in application code is explained by its rules (staleness cutoffs, skipping pairs more than `STALE_DAYS` apart, carry-forward of NAVs) that are clearer in TypeScript, and by memoizing the loaded series across requests; for a one-off report SQL window functions would be shorter, and you will often have that choice.

## Further reading

- PostgreSQL documentation, "Queries": https://www.postgresql.org/docs/current/queries.html
- PostgreSQL documentation, "Window Functions" tutorial: https://www.postgresql.org/docs/current/tutorial-window.html
- Modern SQL (what the SQL standard has that people don't know): https://modern-sql.com/
