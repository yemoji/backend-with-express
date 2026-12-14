# Day 36: Relational modeling

**Day 36 · Phase 2: Data · Week 6 · Level: Junior**

## Goal

By the end of today you can:

- model a domain as tables with primary keys, foreign keys and the right column types, and explain normalization up to third normal form;
- choose between surrogate and natural keys, model one-to-many and many-to-many relationships, and decide when to denormalize on purpose;
- avoid the classic traps: floats for money, timestamps without time zones, unbounded text, soft delete done carelessly.

## Recall (10 min)

1. (Yesterday) Which three mechanisms make your write endpoints safe against lost updates and duplicate retries?
2. (Two days ago) Why does Lab 3 break when you run two instances behind a load balancer?
3. (Fourteen days ago, Day 22) What does a body parser do when the content type does not match?

<details>
<summary>Answers</summary>

1. Strong ETag with `If-Match` (optimistic concurrency, `412`/`428`), an `Idempotency-Key` with a request fingerprint and stored response, and atomic compare-and-write in the data layer.
2. All state lives in each process's memory: instances diverge, idempotency keys and versions are per instance. State must move to shared storage.
3. It skips the request silently; `req.body` stays `undefined` in Express 5.

</details>

## Concept (25 min)

### Why a relational database

Your data has *structure and rules*: an order belongs to a customer, an order line refers to a product, stock must never go negative, a SKU is unique. A relational database (PostgreSQL here) stores data in **tables** of typed **rows**, enforces those rules itself, answers arbitrary questions with SQL, and gives you **transactions** (Day 40) so related changes succeed or fail together. It is the default choice for business data; the alternatives (Day 48) are chosen for specific reasons.

A **table** is a set of rows with the same columns. A **column** has a type. A **row** is one record. The power comes from **relationships between tables**, expressed through keys.

### Keys

- **Primary key (PK):** the column(s) that uniquely identify a row; never null, never changes. Every table has one.
- **Foreign key (FK):** a column that references another table's primary key (`order_items.product_id → products.id`). The database refuses a value that does not exist in the referenced table, and decides what happens when the referenced row is deleted (`RESTRICT`/`NO ACTION` by default, `CASCADE`, `SET NULL`).
- **Unique constraint:** no two rows may have the same value(s): `UNIQUE (sku)`.

**Surrogate versus natural keys.** A *natural key* is data that identifies the thing in the real world (a SKU, an email, a national id). A *surrogate key* is a meaningless identifier the database generates (an integer or a UUID). The rule that survives experience: **use a surrogate primary key, and put a UNIQUE constraint on the natural key.** Natural keys change (a SKU is re-labelled, an email updated), are sometimes not unique after all, and are copied into every referencing table. This repository's `FundManager` model has a comment that makes the point: the source's `regNum` "is NOT unique at the source (two brokerages both report regNum 5993), so it must not be a key"; it uses a generated `id` as the PK and a `@unique` constraint on `seoRegNum`, the field that really is unique.

Choosing the surrogate type:

| Type | When | Notes |
| ---- | ---- | ----- |
| `integer`/`bigint` identity (`GENERATED ALWAYS AS IDENTITY`) | Most tables; compact, fast, ordered | Guessable (do not expose sequential ids when enumeration is a risk); use `bigint` for high-volume tables (a `serial`/`integer` overflows at about 2.1 billion) |
| `uuid` (`gen_random_uuid()`, built in since PostgreSQL 13) | Public identifiers, ids generated outside the database, merging data from several sources | 16 bytes; random UUIDs scatter inserts across the index (UUID v7, time-ordered, avoids it) |

`identity` columns are the modern replacement for `serial` (the SQL-standard syntax; `serial` creates a sequence plus a default and is a Postgres-ism).

### Relationships

```text
one-to-many (1:N)   customer 1 ──── N orders        FK on the "many" side: orders.customer_id → users.id
one-to-one (1:1)    user 1 ──── 1 profile           FK with a UNIQUE constraint (or share the PK)
many-to-many (N:M)  orders N ──── N products        a junction table: order_items(order_id, product_id, quantity, unit_price)
```

An N:M relationship is never a column; it is a **junction table** with two foreign keys. When the relationship has its own attributes (quantity, price at the time), the junction table is a real entity (`order_items`) with its own id or a composite primary key `(order_id, product_id)`.

### Normalization

**Normalization** is organizing tables so each fact is stored once. It prevents **anomalies**: update anomalies (the same product name stored in 500 order rows must be changed 500 times), insert anomalies (cannot record a product without an order) and delete anomalies (deleting the last order of a product erases the product's details).

- **1NF**: columns hold single, atomic values; no repeating groups. Not `tags = 'a,b,c'` in one text column, not `item1`, `item2`, `item3` columns; use rows in a related table (or, deliberately, an array or `jsonb` where you never query inside).
- **2NF**: every non-key column depends on the **whole** key. In `order_items(order_id, product_id, quantity, product_name)` the `product_name` depends only on `product_id`: move it to `products`.
- **3NF**: non-key columns depend on the key and **nothing but the key**. In `orders(id, customer_id, customer_email)` the email depends on `customer_id`, not on the order: keep it in `users`.

In practice: "one fact, one place" up to 3NF is the target for operational data. The slogan: *the key, the whole key, and nothing but the key.*

### Denormalize deliberately

Normalization is a default, not a religion. You break it **on purpose**, for stated reasons, and keep the copies correct:

| Denormalization | Why | How it stays correct |
| --------------- | --- | -------------------- |
| `order_items.unit_price_minor` copied from `products.price_minor` | **History**: an old order must show what the customer was charged, even after the price changes | Written once at order time, never updated: it is a *fact*, not a derived value |
| `products.on_hand` next to the `stock_movements` ledger | **Speed**: the current stock is `SUM(delta)` over every movement, too slow to compute per read | Updated in the **same transaction** as each movement; a periodic check compares counter and ledger |
| `orders.total_minor` | Avoid summing lines on every read; the order is immutable after placement | Computed in the same transaction that inserts the lines |
| Read models, caches, materialized views | Fast reads for reports | Refreshed on a schedule or by events; eventually consistent (Day 124) |

If you denormalize, you take responsibility for **an invariant that no longer holds by structure**: add a constraint, a transaction boundary or a test (Day 38, Day 49).

### Choosing column types

| Need | Use | Avoid, and why |
| ---- | --- | -------------- |
| Text | `text` (+ a `CHECK (length(...) <= n)` if you need a cap) | `varchar(n)`: no performance benefit in Postgres, only an arbitrary limit; `char(n)` pads |
| Whole numbers | `integer`, `bigint`, `smallint` | `numeric` for counts; `float` for anything exact |
| **Money** | `integer`/`bigint` **minor units** (cents) or `numeric(p, s)` | `float`/`double precision` (binary fractions: I measured `0.1 + 0.2 = 0.30000000000000004`), the `money` type (locale-dependent, rounding surprises). `numeric` gives exact `0.3` |
| **Instants in time** | **`timestamptz`** | `timestamp` (without time zone): it stores a wall-clock reading with no zone, so the same value means different instants to different clients. In my test `'2026-12-10 08:00:00+03:30'::timestamptz` was stored as `04:30Z` while the plain `timestamp` kept `08:00` and silently discarded the offset |
| Calendar dates | `date` | `timestamptz` at midnight |
| Booleans | `boolean` | `integer` flags, `'Y'/'N'` strings |
| Identifiers | `uuid`, identity integers | Random strings you generate and index as text |
| Flexible documents | `jsonb` (indexable, binary) | `json` (text); and `jsonb` for data you filter on constantly: make it columns |
| Small fixed sets | `text` + `CHECK (x IN (...))`, or a lookup table, or a Postgres `ENUM` | Magic integers. A Postgres enum is compact but hard to change (adding a value is easy, removing or reordering is not); `text + CHECK` is easiest to evolve |
| Case-insensitive unique text | a unique index on `lower(email)` | App-side lowercasing alone: two writers can race, and other clients bypass it |

Always store time as **UTC instants** (`timestamptz`; the server returns UTC and the client formats it for display), as in the API conventions of Day 29.

### Nulls

`NULL` means "unknown or not applicable", and it behaves differently from every value: `NULL = NULL` is not true, `NULL <> 5` is not true, and a `UNIQUE` constraint allows several `NULL`s. Decide per column: make columns `NOT NULL` by default and allow `NULL` only when "no value" is a real state (`revoked_at` is null until the token is revoked: the null *means* "not revoked"). Avoid inventing sentinel values (`''`, `0`, `1970-01-01`) to avoid nulls.

### Soft delete

Instead of `DELETE`, set `deleted_at = now()`. People want it for undo, audit and referential history. The costs are real:

- **Every query must filter** `WHERE deleted_at IS NULL`. Forgetting once leaks deleted data; views and ORM middleware can centralize it.
- **Unique constraints break**: a deleted product's SKU still blocks a new one. Fix with a **partial unique index** (`CREATE UNIQUE INDEX … ON products (sku) WHERE deleted_at IS NULL`).
- **Foreign keys** still point at "deleted" rows; cascades do not run.
- **Privacy**: personal data marked deleted is still stored; erasure requests (Day 132) need real deletion or anonymization.
- Tables grow and indexes bloat.

Alternatives: **hard delete plus an audit/history table** (copy the row to `*_history` or an event log before deleting), **archival tables**, or **status columns** that are legitimate business states (`cancelled` orders are not "deleted"). Use soft delete where the business needs un-deletion; do not add it everywhere by reflex.

### Naming and conventions

`snake_case` table and column names (unquoted identifiers in Postgres fold to lower case, so `camelCase` columns force quoting everywhere). Plural table names (`products`) or singular: choose one. `id` for the primary key, `<singular>_id` for foreign keys, `created_at`/`updated_at` on mutable entities, `*_minor` for money in minor units. Consistency matters more than the choice.

### The Stockroom model

```mermaid
erDiagram
    users ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "ordered as"
    products ||--o{ stock_movements : changes
    orders ||--o{ stock_movements : causes
    users ||--o{ refresh_tokens : owns
    orders ||--o{ outbox_events : emits
```

Design decisions, with the reasons above:

- `products`: surrogate integer id, `UNIQUE (sku)`, `price_minor` integer, `on_hand` counter (denormalized from the ledger), `version` for optimistic locking.
- `stock_movements`: **append-only** ledger (`bigint` identity, because it grows fastest), signed `delta`, `reason`, optional `order_id`; the source of truth for stock.
- `orders` and `order_items`: the junction between orders and products, carrying `quantity` and the price snapshot `unit_price_minor`; `total_minor` computed once.
- `users`: UUID id (public identifier), `UNIQUE (lower(email))`, `password_hash`, `role`.
- `refresh_tokens`, `outbox_events`: infrastructure tables for Weeks 9 and 18.

## Code

`db/schema.sql` (I executed this on PostgreSQL via PGlite and inserted sample rows to check each constraint; Day 38 adds `CHECK` constraints and Day 39 the indexes):

```sql
create table users (
  id            uuid primary key default gen_random_uuid(),
  email         text not null,
  password_hash text not null,
  role          text not null default 'customer',
  created_at    timestamptz not null default now()
);
create unique index users_email_lower_key on users (lower(email));

create table products (
  id          integer generated always as identity primary key,
  sku         text not null,
  name        text not null,
  price_minor integer not null,
  on_hand     integer not null default 0,
  version     integer not null default 1,
  created_at  timestamptz not null default now(),
  updated_at  timestamptz not null default now(),
  constraint products_sku_key unique (sku)
);

create table orders (
  id              uuid primary key default gen_random_uuid(),
  customer_id     uuid not null references users (id),
  status          text not null default 'pending',
  total_minor     integer not null,
  idempotency_key text,
  created_at      timestamptz not null default now(),
  updated_at      timestamptz not null default now()
);

create table order_items (
  id               bigint generated always as identity primary key,
  order_id         uuid not null references orders (id) on delete cascade,
  product_id       integer not null references products (id),
  quantity         integer not null,
  unit_price_minor integer not null
);

create table stock_movements (
  id         bigint generated always as identity primary key,
  product_id integer not null references products (id),
  delta      integer not null,
  reason     text not null,
  order_id   uuid references orders (id),
  created_by uuid references users (id),
  created_at timestamptz not null default now()
);

create table refresh_tokens (
  id         uuid primary key default gen_random_uuid(),
  user_id    uuid not null references users (id) on delete cascade,
  token_hash text not null unique,
  family_id  uuid not null,
  expires_at timestamptz not null,
  revoked_at timestamptz
);

create table outbox_events (
  id           bigint generated always as identity primary key,
  type         text not null,
  payload      jsonb not null,
  created_at   timestamptz not null default now(),
  published_at timestamptz
);
```

Load it into the Postgres of your `compose.yaml` (setup.md) and look around:

```bash
docker compose up -d postgres
docker compose exec -T postgres psql -U stockroom -d stockroom -v ON_ERROR_STOP=1 < db/schema.sql
docker compose exec postgres psql -U stockroom -d stockroom -c '\dt'
docker compose exec postgres psql -U stockroom -d stockroom -c '\d products'
```

Expected from `\dt`: the seven tables (`order_items`, `orders`, `outbox_events`, `products`, `refresh_tokens`, `stock_movements`, `users`). What the constraints did in my run:

```text
insert users 'A@x.test', then 'a@X.test'   → duplicate key value violates unique constraint "users_email_lower_key"
insert products with an existing sku       → duplicate key value violates unique constraint "products_sku_key"
insert stock_movements for product 99      → violates foreign key constraint "stock_movements_product_id_fkey"
update products set on_hand = -5           → ALLOWED (no CHECK yet: the model does not forbid it)
```

The last line is the lesson of Day 38: right now nothing stops stock from going negative.

## Build (20 min)

**Goal:** design the Stockroom schema on paper first, then as `db/schema.sql`, and load it into Postgres.

**Steps**

1. Start Postgres (`docker compose up -d postgres`) and confirm `psql` works (setup.md).
2. On paper (or in `docs/design/schema.md`), draw the entities and relationships and write one sentence per decision: surrogate keys, why `unit_price_minor` is copied, why `on_hand` exists next to the ledger, why movements are append-only.
3. Create `db/schema.sql` from the listing, but **write it yourself first**, then compare. Add a `db/reset.sql` that drops everything (`drop schema public cascade; create schema public;`) and a script `scripts/db-reset.sh` that runs reset then schema.
4. Add a file `db/seed.sql` with 2 users, 5 products, 3 orders with items and the matching movements (including receipts that make `on_hand` consistent: `on_hand` must equal the sum of that product's deltas).
5. Write `db/checks.sql` with queries that *should return zero rows* when the data is consistent: (a) products whose `on_hand` differs from `SUM(delta)`, (b) orders whose `total_minor` differs from `SUM(quantity * unit_price_minor)`, (c) order items whose `unit_price_minor` is negative. Run them after the seed.
6. Answer in `notes/day-036.md`: (a) which of your tables are in 3NF, (b) every deliberate denormalization and what keeps it correct, (c) what soft-delete would change for `products`.

**Acceptance criteria**

```bash
bash scripts/db-reset.sh                                                         # schema loads with no errors
docker compose exec -T postgres psql -U stockroom -d stockroom -f /dev/stdin < db/seed.sql     # seed loads
docker compose exec postgres psql -U stockroom -d stockroom -c '\dt' | grep -c 'table'          # 7
docker compose exec -T postgres psql -U stockroom -d stockroom -c "select count(*) from products;"   # 5
docker compose exec -T postgres psql -U stockroom -d stockroom < db/checks.sql                  # three queries, each (0 rows)
docker compose exec -T postgres psql -U stockroom -d stockroom -c "insert into products(sku,name,price_minor) values ('X','y',1),('X','z',2);"   # ERROR: duplicate key ... products_sku_key
docker compose exec -T postgres psql -U stockroom -d stockroom -c "insert into order_items(order_id,product_id,quantity,unit_price_minor) values (gen_random_uuid(),1,1,1);"   # ERROR: foreign key
```

<details>
<summary>Solution</summary>

`db/seed.sql`:

```sql
insert into users (id, email, password_hash, role) values
  ('00000000-0000-4000-8000-000000000001', 'admin@stockroom.test', 'x', 'admin'),
  ('00000000-0000-4000-8000-000000000002', 'ada@example.test', 'x', 'customer');

insert into products (sku, name, price_minor) values
  ('BOLT-1', 'Bolt M6', 125), ('NUT-1', 'Nut M6', 40), ('WASH-1', 'Washer', 15), ('SCR-1', 'Screw 4x30', 60), ('GLUE-1', 'Glue', 899);

-- receipts first: the ledger is the source of truth
insert into stock_movements (product_id, delta, reason)
select id, 100, 'receipt' from products;

-- an order for 3 bolts and 10 nuts
with o as (
  insert into orders (id, customer_id, status, total_minor)
  values ('10000000-0000-4000-8000-000000000001', '00000000-0000-4000-8000-000000000002', 'pending', 3 * 125 + 10 * 40)
  returning id
), items as (
  insert into order_items (order_id, product_id, quantity, unit_price_minor)
  select o.id, p.id, q.quantity, p.price_minor
  from o, (values ('BOLT-1', 3), ('NUT-1', 10)) as q(sku, quantity)
  join products p on p.sku = q.sku
  returning product_id, quantity, order_id
)
insert into stock_movements (product_id, delta, reason, order_id)
select product_id, -quantity, 'order', order_id from items;

-- the counter must follow the ledger
update products p set on_hand = coalesce((select sum(delta) from stock_movements m where m.product_id = p.id), 0);
```

`db/checks.sql`:

```sql
-- each query must return zero rows

select p.id, p.sku, p.on_hand, coalesce(sum(m.delta), 0) as ledger
from products p left join stock_movements m on m.product_id = p.id
group by p.id having p.on_hand <> coalesce(sum(m.delta), 0);

select o.id, o.total_minor, sum(i.quantity * i.unit_price_minor) as computed
from orders o join order_items i on i.order_id = o.id
group by o.id having o.total_minor <> sum(i.quantity * i.unit_price_minor);

select * from order_items where unit_price_minor < 0 or quantity <= 0;
```

Design answers: (a) all tables are in 3NF except where deliberately denormalized; (b) `order_items.unit_price_minor` (a historical fact, written once), `products.on_hand` (counter, updated in the same transaction as each movement, verified by check query (a)), `orders.total_minor` (computed once, verified by (b)); (c) soft delete on products would add `deleted_at`, require a partial unique index on `sku`, require every product query to filter, and leave `order_items` pointing at "deleted" products (which is the point: history survives). Since orders reference products through a plain foreign key with no cascade, hard-deleting a product that was ever ordered is refused by the database, which is the behavior you want (`409` on `DELETE /products/:id`), and soft delete is only needed when "remove from the catalogue" must be possible for ordered products.

Two details about the seed: the `on_hand` update at the end recomputes the counter from the ledger, which is what a reconciliation job does in production; and the `with … insert … returning` chain inserts an order, its lines and the matching movements in one statement, which previews the transaction of Day 40.

</details>

## Pitfalls

- **Natural keys as primary keys** (SKU, email, a source system's number). They change, collide or turn out not to be unique.
- **Floats for money** and the `money` type. Use integer minor units or `numeric`.
- **`timestamp` without time zone.** Ambiguous instants and daylight-saving bugs. Use `timestamptz`.
- **Storing lists in a text column** (`'a,b,c'`). Cannot constrain, index or join it.
- **A junction table without a composite uniqueness** (`UNIQUE (order_id, product_id)` where a product may appear once): duplicates lines.
- **Missing foreign keys** "for speed". Orphaned rows are guaranteed in time; the cost of FK checks is small.
- **`ON DELETE CASCADE` everywhere.** One `DELETE` can erase a surprising amount of data; cascade only for true ownership (order lines belong to an order).
- **Mixing derived and source data without a rule** (`on_hand` updated in some paths, not others).
- **Soft delete without partial unique indexes** and without filtering: leaks deleted data and blocks re-use of unique values.
- **`serial` and `integer` ids on tables that will exceed 2 billion rows.**
- **Quoted `camelCase` identifiers** that force quotes in every hand-written query.
- **Sentinel values for "unknown"** (`0`, `''`, `1900-01-01`) instead of `NULL`.

## Interview corner

**1. [J] What are primary keys and foreign keys?**
A primary key uniquely identifies each row (not null, unique, stable). A foreign key is a column that references the primary key of another table and makes the database refuse values that have no matching row, which keeps relationships consistent.
*Follow-up: what should happen to child rows when a parent is deleted?* It depends: refuse (default), delete them if they are owned by the parent (cascade), or set the reference to null; choose per relationship.

**2. [J] How do you model a many-to-many relationship?**
With a junction table containing a foreign key to each side, and a unique or composite primary key over the pair. If the relationship has attributes (quantity, price), the junction table is an entity of its own, like `order_items`.
*Follow-up: why not an array column of ids?* The database cannot enforce referential integrity or index and join across it efficiently.

**3. [J] What is normalization and why do it?**
Organizing data so every fact is stored once, in the table whose key determines it: 1NF atomic values, 2NF no partial dependency on part of a key, 3NF no dependency on non-key columns. It prevents update, insert and delete anomalies and inconsistent duplicates.
*Follow-up: when do you denormalize?* For history (copying the price onto an order line), for read performance (a stored counter, a materialized view), always with a mechanism that keeps the copy correct.

**4. [M] Surrogate key or natural key as the primary key?**
A surrogate primary key plus a unique constraint on the natural key. Natural keys change and sometimes turn out not to be unique, and they get copied into every referencing table; a surrogate id is stable, compact and meaningless. The unique constraint still enforces the business rule.
*Follow-up: integer or UUID?* Integers (identity) are compact and fast, and fine for internal tables; UUIDs suit public ids and distributed generation, at the cost of size and random insert locality (UUID v7 mitigates).

**5. [M] How do you store money and time?**
Money as integer minor units with a currency, or `numeric` with a fixed scale: never floating point. Time as `timestamptz`, which stores an absolute instant (UTC), converting in the application for display; never `timestamp` without zone for events.
*Follow-up: why not `float` for money?* Binary floating point cannot represent most decimal fractions exactly (`0.1 + 0.2` is `0.30000000000000004`), and rounding errors accumulate.

**6. [M] Discuss soft delete.**
It keeps rows with a `deleted_at` marker for undo and audit. Costs: every query must filter, unique constraints need partial indexes, foreign keys and cascades behave differently, personal data is not really erased, and tables bloat. I use it when the business needs un-deletion; otherwise hard delete with an audit trail or legitimate status values.
*Follow-up: how do you make it safer?* A view or ORM extension that applies the filter by default, a partial unique index, scheduled purge, and tests.

**7. [S] You are designing the schema for a ledger-style inventory system. What do you choose and why?**
An append-only movements table as the source of truth (immutable rows, corrections as new opposite entries, with who, when and why), plus a derived `on_hand` counter updated in the same transaction for fast reads, with a reconciliation query as a safety net and constraints (`on_hand >= 0`). The ledger gives auditability, reproducibility (stock at any past time) and safe concurrency patterns, at the cost of two writes per change and the discipline to keep them atomic. For history queries I add indexes on `(product_id, created_at)` and consider partitioning by time at very large scale.
*Follow-up: how do you detect drift between the counter and the ledger?* A periodic check query (`on_hand <> SUM(delta)`), alerts on any row returned, and tests that run it after the concurrency test.

**8. [S] When would you choose a `jsonb` column over modeling columns?**
For genuinely schemaless or sparse attributes that you store and retrieve as a unit (provider payloads, user preferences, event payloads in an outbox), where the shape varies by row. Not for data you filter, join, sort or constrain regularly: those deserve columns with types and constraints. A hybrid is common: stable fields as columns, the variable remainder in `jsonb`, with a GIN or expression index only for the keys you really query.
*Follow-up: what do you lose with `jsonb`?* Type and constraint enforcement, easy statistics for the planner, and clear schema documentation; you must validate it at the edge (Zod) and in the application.

## In a real codebase

The repository's [prisma/schema.prisma](../../../../prisma/schema.prisma) has 39 models and shows the same modeling decisions. `FundManager` uses a generated integer `id` as the primary key and `seoRegNum String @unique` as the natural key that identifies the manager, with a comment explaining that `regNum` "is NOT unique at the source" and "must not be a key": exactly the "surrogate PK, unique natural key" rule, learned from a real data surprise. Time-series tables such as `FundNav` have a surrogate `id` **and** a composite natural key `@@unique([regNum, date])`, so one NAV exists per fund per day and the sync can upsert on the natural key. Money-like and large numeric values (`statisticalNav`, `registeredCapital`) are `BigInt`, which is the project's version of "integers, not floats", at the price of the BigInt-to-JSON problem handled in `src/lib/serialize-bigint.ts` (Day 18). Every synced table carries `syncedAt DateTime @updatedAt` ("the time we last wrote the row, distinct from the source's own `sourceUpdatedAt`"), the same separation as `created_at`/`updated_at` in Stockroom, and the schema keeps derived data out where it can: the `EnrichedFund` response is not persisted because it can be recomputed from other tables (CLAUDE.md §6), a deliberate choice **not** to denormalize. Where the project does denormalize, it accepts the invariant cost: the `Shareholder.matchedFundRegNum` / `matchedManagerId` columns store the result of a fuzzy-matching job, recomputed by the sync, with an override table (`ShareholderFundOverride`) that always wins.

## Further reading

- PostgreSQL documentation, Data Definition: https://www.postgresql.org/docs/current/ddl.html
- PostgreSQL wiki, "Don't Do This" (money, timestamp, varchar): https://wiki.postgresql.org/wiki/Don%27t_Do_This
- Use The Index, Luke (free book on SQL indexing and modeling): https://use-the-index-luke.com/
