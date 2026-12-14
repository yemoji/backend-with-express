# Day 38: Constraints: invariants in the database versus the application

**Day 38 · Phase 2: Data · Week 6 · Level: Junior to Mid**

## Goal

By the end of today you can:

- use `NOT NULL`, `UNIQUE`, `PRIMARY KEY`, `FOREIGN KEY` (with its delete actions), `CHECK`, partial unique indexes and deferrable constraints to make the database refuse invalid data;
- explain why an invariant belongs in the database *and* the application, and which rules cannot be database constraints;
- map constraint violations (`SQLSTATE` codes, constraint names) to your domain errors, and add constraints to a table that already contains data.

## Recall (10 min)

1. (Yesterday) What is the difference between `WHERE` and `HAVING`, and why can't `WHERE` use an aggregate?
2. (Two days ago) Why is `timestamptz` the right type for event times?
3. (Fourteen days ago, Day 24) Which Express mechanism makes a `409` out of a `DUPLICATE_SKU` thrown deep in a service?

<details>
<summary>Answers</summary>

1. `WHERE` filters rows before grouping; `HAVING` filters groups after aggregation. `WHERE` is evaluated before the groups exist.
2. It stores an absolute instant (UTC) regardless of the client's zone; `timestamp` without zone stores a wall-clock reading and loses the offset.
3. The thrown `AppError` (a `ConflictError` with status 409) reaches the central error-handling middleware, which maps it to the status and body.

</details>

## Concept (25 min)

### Invariants

An **invariant** is a rule that must hold for all data at all times: stock is never negative, an SKU is unique, an order line has a positive quantity, every order belongs to an existing customer. Where you enforce an invariant decides how often it is violated.

| Enforced in | Strength | Weakness |
| ----------- | -------- | -------- |
| The **client** (browser or mobile app) | Fast feedback for users | None of it can be trusted: anyone can call the API directly |
| The **application** (validation in the API, service rules) | Friendly, specific errors; can express complex and cross-system rules | Only protects data written through that code path. A second service, a script, a migration, a console session or a **race between two requests** bypasses it |
| The **database** (constraints) | Applies to **every** writer, atomically with the write, immune to concurrency races | Terse errors; limited expressiveness (no calls to other systems; checks cannot look at other rows) |

The professional answer is **both, in layers**: the application validates for good messages and good behavior (Day 31); the database constraint is the last line of defense that makes violation *impossible* rather than unlikely. When someone asks "where do I validate that the SKU is unique?", the application checks first (friendly `409`), but only a **UNIQUE constraint** is correct under concurrency (Day 32's pitfall: two requests can both pass an application check).

### The constraints

#### `NOT NULL`

Say it by default; allow `NULL` only when "no value" is a real state. It documents intent and removes a whole class of `NULL` handling bugs.

#### `PRIMARY KEY` and `UNIQUE`

`UNIQUE (sku)` guarantees no two rows share a value (implemented with a unique index). Composite: `UNIQUE (order_id, product_id)` allows each product once per order. `NULL` is not equal to `NULL`, so a unique column accepts many `NULL`s: I inserted two orders without an idempotency key and both were accepted.

A **partial unique index** limits the rule to a subset of rows:

```sql
create unique index orders_customer_idem_key
  on orders (customer_id, idempotency_key)
  where idempotency_key is not null;        -- the same key can't be reused by one customer; orders without a key are unconstrained

create unique index products_sku_live_key on products (sku) where deleted_at is null;   -- soft delete: only live rows must be unique
```

A unique index can also be on an **expression**: `create unique index users_email_lower_key on users (lower(email))` (Day 36) makes `A@x.test` and `a@X.test` collide.

#### `FOREIGN KEY` and its delete actions

A foreign key makes the database refuse a reference to a missing row. What happens when you delete the referenced (parent) row is the `ON DELETE` action:

| Action | Behavior | Use when |
| ------ | -------- | -------- |
| `NO ACTION` (default) / `RESTRICT` | Refuse the delete while children exist | The relationship is important history (a product that has movements or orders cannot be deleted): I ran `delete from products` and got `violates foreign key constraint "stock_movements_product_id_fkey"` |
| `CASCADE` | Delete the children too | The children cannot exist without the parent (order lines belong to an order, refresh tokens to a user) |
| `SET NULL` | Set the child's column to `NULL` | The link is optional (`stock_movements.created_by` when a staff user is removed) |
| `SET DEFAULT` | Set to the column default | Rare |

Choose per relationship, deliberately: `CASCADE` on the wrong relationship is how one `DELETE` erases months of data. Always index foreign key columns that you join or delete on (PostgreSQL does **not** create an index for an FK automatically; Day 39).

#### `CHECK`

An arbitrary boolean expression over the **row's own columns**:

```sql
alter table products      add constraint products_on_hand_nonneg check (on_hand >= 0);
alter table order_items   add constraint order_items_qty_pos     check (quantity > 0);
alter table stock_movements add constraint stock_movements_delta_nonzero check (delta <> 0);
alter table orders        add constraint orders_status_check     check (status in ('pending','paid','cancelled','fulfilled'));
alter table users         add constraint users_role_check        check (role in ('admin','manager','customer'));
```

Each one I tried to violate was refused (`new row for relation "products" violates check constraint "products_on_hand_nonneg"`). `CHECK (status IN (...))` is the evolvable alternative to an enum type (changing it is an `ALTER TABLE`; Day 45). A `CHECK` **cannot** reference other rows or tables, and it passes when the expression is `NULL` (unknown), so pair it with `NOT NULL`.

#### `EXCLUDE`

An exclusion constraint generalizes uniqueness to "no two rows may *overlap*" (no two bookings for the same room with overlapping time ranges). It needs the `btree_gist` extension for mixed types. You will rarely need it, but it is the right tool for scheduling problems that people try to solve with races in application code.

#### `DEFERRABLE`

By default constraints are checked at the end of each *statement*. A `DEFERRABLE INITIALLY DEFERRED` constraint is checked at `COMMIT`, which allows temporarily inconsistent states inside a transaction (two rows that reference each other: I inserted into `a` and `b` that point at each other inside one transaction and it committed).

### What the database cannot express

Some rules involve other rows or other systems, and are not `CHECK`s:

- `products.on_hand` equals `SUM(stock_movements.delta)`: a rule across tables. Enforce with **transaction discipline** (both changes in one transaction, Day 40), a **conditional update** that cannot go negative (`UPDATE … SET on_hand = on_hand - $1 WHERE id = $2 AND on_hand >= $1`, Day 41), triggers if you must, and a **reconciliation query** that you run in tests and as a scheduled check (Day 36's `db/checks.sql`).
- Order status transitions (`pending → paid → fulfilled`, never backwards): the `CHECK` constrains the *set* of values; the allowed *transitions* live in the service (or a trigger when many writers exist).
- Business rules requiring external data (credit limits, fraud checks): the application.

A **trigger** can enforce cross-row rules and maintain derived columns (`updated_at`, audit rows). Use them sparingly: they are invisible to people reading application code, run on every writer (good) and make behavior harder to test and to change. A common rule: constraints for invariants; triggers for narrowly scoped, boring mechanics such as `updated_at`; application code for everything else.

### Reading constraint errors

The database tells you exactly what failed. In PostgreSQL every error carries a five-character **SQLSTATE**; the integrity class `23xxx` matters most:

| SQLSTATE | Name | Typical cause | Map to |
| -------- | ---- | ------------- | ------ |
| `23505` | `unique_violation` | Duplicate SKU, reused idempotency key | `409` with a code per constraint (`DUPLICATE_SKU`) |
| `23503` | `foreign_key_violation` | Order for a missing product; deleting a product that has movements | `422` (bad reference) or `409` (still referenced) |
| `23502` | `not_null_violation` | A bug: the application did not supply a required value | `500` (it is a programmer error) |
| `23514` | `check_violation` | Negative stock, bad status value | `409 INSUFFICIENT_STOCK` or `422`, per constraint |
| `40001` | `serialization_failure` | A transaction could not serialize (Day 40) | retry the transaction |
| `40P01` | `deadlock_detected` | Two transactions wait for each other (Day 41) | retry the transaction |

The driver exposes them: `error.code` (`'23505'`) and `error.constraint` (`'products_sku_key'`) in `pg`; Prisma wraps unique violations as `P2002` with the target fields (Day 46). **Name your constraints** (`products_sku_key`, not `products_sku_key1`, which an automatic name may become) and let the repository translate them in **one place**:

```ts
const CONSTRAINT_ERRORS: Record<string, () => AppError> = {
  products_sku_key: () => new ConflictError('DUPLICATE_SKU', 'A product with this SKU already exists'),
  products_on_hand_nonneg: () => new ConflictError('INSUFFICIENT_STOCK', 'Not enough stock'),
};

export function translateDbError(err: unknown): never {
  const e = err as { code?: string; constraint?: string };
  const mapped = e.constraint !== undefined ? CONSTRAINT_ERRORS[e.constraint] : undefined;
  if (mapped) throw mapped();
  throw err;                                  // not one we know: let it become a 500 and a log line
}
```

### Adding constraints to a table that has data

`ALTER TABLE … ADD CONSTRAINT … CHECK (qty > 0)` scans the whole table under a lock, and **fails** if any row violates it (verified: "check constraint is violated by some row"). On a large production table the safe sequence is:

```sql
alter table legacy add constraint legacy_qty_pos check (qty > 0) not valid;   -- enforced for NEW rows only; no full scan, brief lock
-- fix or delete the bad old rows
alter table legacy validate constraint legacy_qty_pos;                         -- scans, but only a light lock; fails while bad rows exist
```

I ran it: with `NOT VALID` the constraint was added, a new bad row was rejected, `VALIDATE` failed while an old bad row existed, and succeeded after cleanup. Foreign keys support the same two-step pattern. Day 45 puts this into a zero-downtime migration.

### Domains

`CREATE DOMAIN` names a type with constraints and reuses it: `create domain money_minor as integer check (value >= 0);` then `price_minor money_minor not null`. Useful for repeated rules (non-negative money, a normalized phone number); less visible in ORMs.

## Code

`db/constraints.sql`, which I ran on top of the Day 36 schema and then tried to violate, statement by statement:

```sql
alter table users           add constraint users_role_check          check (role in ('admin', 'manager', 'customer'));
alter table users           add constraint users_email_format        check (position('@' in email) > 1);
alter table products        add constraint products_price_nonneg     check (price_minor >= 0);
alter table products        add constraint products_on_hand_nonneg   check (on_hand >= 0);
alter table products        add constraint products_sku_len          check (length(sku) between 1 and 40);
alter table orders          add constraint orders_status_check       check (status in ('pending', 'paid', 'cancelled', 'fulfilled'));
alter table orders          add constraint orders_total_nonneg       check (total_minor >= 0);
alter table order_items     add constraint order_items_qty_pos       check (quantity > 0);
alter table order_items     add constraint order_items_price_nonneg  check (unit_price_minor >= 0);
alter table stock_movements add constraint stock_movements_delta_nonzero check (delta <> 0);
alter table stock_movements add constraint stock_movements_reason_check  check (reason in ('receipt', 'adjustment', 'order', 'cancellation'));

create unique index orders_customer_idem_key on orders (customer_id, idempotency_key) where idempotency_key is not null;
create unique index order_items_order_product_key on order_items (order_id, product_id);
```

What each attempt returned:

```text
role = 'superuser'                       → violates check constraint "users_role_check"
email 'nope'                             → violates check constraint "users_email_format"
update products set on_hand = -1         → violates check constraint "products_on_hand_nonneg"
price_minor = -5                         → violates check constraint "products_price_nonneg"
sku = ''                                 → violates check constraint "products_sku_len"
delta = 0                                → violates check constraint "stock_movements_delta_nonzero"
reason = 'gift'                          → violates check constraint "stock_movements_reason_check"
same (customer, idempotency_key) twice   → duplicate key value violates unique constraint "orders_customer_idem_key"
two orders with NULL key                 → accepted
same product twice in one order          → duplicate key value violates unique constraint "order_items_order_product_key"
delete product that has movements        → violates foreign key constraint "stock_movements_product_id_fkey"
```

## Build (20 min)

**Goal:** make the Stockroom schema defend itself, and make the repositories translate violations to domain errors.

**Steps**

1. Add `db/constraints.sql` (above; write it yourself first) and fold it into `db/schema.sql` so a fresh database has them. Add `ON DELETE` actions explicitly to every foreign key, with a one-line comment each: `order_items.order_id` cascade; `order_items.product_id` restrict; `stock_movements.product_id` restrict; `stock_movements.order_id` restrict; `stock_movements.created_by` set null; `orders.customer_id` restrict; `refresh_tokens.user_id` cascade.
2. Add an `updated_at` trigger on `products` and `orders` (a small `set_updated_at()` function): a justified use of a trigger.
3. Write `db/violations.sql`: one statement per constraint, each wrapped so the script continues after an error (`\set ON_ERROR_STOP off`), printing the failing constraint names. Write `scripts/db-violations.sh` that runs it and asserts, with `grep`, that each expected constraint name appears exactly once.
4. Create `src/lib/db-errors.ts` with `translateDbError` and the constraint map for the Stockroom constraints (SQLSTATE `23505`/`23503`/`23514`/`23502`). Write a unit test (`scripts/db-errors.test.mjs`) feeding it `{ code, constraint }` objects like the ones `pg` throws.
5. Demonstrate the retrofit pattern: add a nullable-checked column `weight_grams integer` to `products`, add a `CHECK (weight_grams > 0)` with `NOT VALID`, insert an old bad row beforehand, show `VALIDATE` failing, fix the row, show it succeeding.
6. In `notes/day-038.md`, list three Stockroom invariants that **cannot** be `CHECK`s and for each say where you enforce it (transaction, conditional update, service rule, reconciliation query).

**Acceptance criteria**

```bash
bash scripts/db-reset.sh && docker compose exec -T postgres psql -U stockroom -d stockroom -v ON_ERROR_STOP=1 < db/seed.sql    # the seed from Day 36 still loads under the constraints
bash scripts/db-violations.sh
# violation products_on_hand_nonneg ... ok
# violation products_sku_key ... ok
# (one line per constraint, 14 lines)  14/14 constraints enforced
docker compose exec -T postgres psql -U stockroom -d stockroom -c "update products set updated_at = '2000-01-01'; select count(*) from products where updated_at < now() - interval '1 hour';"
# the trigger overwrites updated_at with now(): count = 0
npx tsx scripts/db-errors.test.mjs                  # mapping tests pass
docker compose exec -T postgres psql -U stockroom -d stockroom -c "delete from products where id = 1;"    # ERROR: violates foreign key constraint
```

<details>
<summary>Solution</summary>

`db/schema.sql` foreign keys with explicit actions (excerpt):

```sql
create table order_items (
  id               bigint generated always as identity primary key,
  order_id         uuid    not null references orders (id)   on delete cascade,   -- lines belong to the order
  product_id       integer not null references products (id) on delete restrict,  -- never delete a product that was ordered
  quantity         integer not null constraint order_items_qty_pos check (quantity > 0),
  unit_price_minor integer not null constraint order_items_price_nonneg check (unit_price_minor >= 0),
  constraint order_items_order_product_key unique (order_id, product_id)
);

create table stock_movements (
  id         bigint generated always as identity primary key,
  product_id integer not null references products (id) on delete restrict,
  delta      integer not null constraint stock_movements_delta_nonzero check (delta <> 0),
  reason     text    not null constraint stock_movements_reason_check check (reason in ('receipt','adjustment','order','cancellation')),
  order_id   uuid references orders (id) on delete restrict,
  created_by uuid references users (id)  on delete set null,                      -- keep the history when a user is removed
  created_at timestamptz not null default now()
);
```

The trigger:

```sql
create function set_updated_at() returns trigger language plpgsql as $$
begin
  new.updated_at := now();
  return new;
end $$;

create trigger products_set_updated_at before update on products for each row execute function set_updated_at();
create trigger orders_set_updated_at   before update on orders   for each row execute function set_updated_at();
```

`db/violations.sql` (excerpt) and `scripts/db-violations.sh`:

```sql
\set ON_ERROR_STOP off
insert into users (email, password_hash, role) values ('a@x.test', 'x', 'superuser');             -- users_role_check
insert into users (email, password_hash) values ('nope', 'x');                                    -- users_email_format
update products set on_hand = -1 where id = 1;                                                    -- products_on_hand_nonneg
update products set price_minor = -1 where id = 1;                                                -- products_price_nonneg
insert into products (sku, name, price_minor) values ('', 'x', 1);                                -- products_sku_len
insert into products (sku, name, price_minor) values ('BOLT-1', 'dup', 1);                        -- products_sku_key
insert into stock_movements (product_id, delta, reason) values (1, 0, 'receipt');                 -- stock_movements_delta_nonzero
insert into stock_movements (product_id, delta, reason) values (1, 1, 'gift');                    -- stock_movements_reason_check
insert into stock_movements (product_id, delta, reason) values (9999, 1, 'receipt');              -- stock_movements_product_id_fkey
insert into order_items (order_id, product_id, quantity, unit_price_minor)
  select id, 1, 0, 1 from orders limit 1;                                                         -- order_items_qty_pos
delete from products where id = 1;                                                                -- stock_movements_product_id_fkey (restrict)
```

```bash
#!/usr/bin/env bash
out=$(docker compose exec -T postgres psql -U stockroom -d stockroom < db/violations.sql 2>&1)
fail=0
for c in users_role_check users_email_format products_on_hand_nonneg products_price_nonneg products_sku_len products_sku_key \
         stock_movements_delta_nonzero stock_movements_reason_check stock_movements_product_id_fkey order_items_qty_pos; do
  if echo "$out" | grep -q "\"$c\""; then echo "violation $c ... ok"; else echo "violation $c ... MISSING"; fail=1; fi
done
exit $fail
```

`src/lib/db-errors.ts` follows the sketch in the Concept section with these entries: `products_sku_key → ConflictError('DUPLICATE_SKU')`, `products_on_hand_nonneg → ConflictError('INSUFFICIENT_STOCK')`, `orders_customer_idem_key → ConflictError('IDEMPOTENCY_KEY_REUSED')`, `stock_movements_product_id_fkey` and `order_items_product_id_fkey` → `AppError(422, 'UNKNOWN_PRODUCT')`, and a fallback by SQLSTATE: `23502` rethrown as a programmer error (never a client error).

The retrofit pattern, end to end:

```sql
alter table products add column weight_grams integer;
update products set weight_grams = -3 where id = 1;                                  -- legacy bad data
alter table products add constraint products_weight_pos check (weight_grams > 0) not valid;
update products set weight_grams = 3 where weight_grams < 0;                         -- cleanup
alter table products validate constraint products_weight_pos;
```

(`NULL` passes a `CHECK`: rows without a weight are fine, which is why the `CHECK` is not paired with `NOT NULL` here.)

</details>

## Pitfalls

- **Validating only in the application.** A race, a script or a second service writes bad data.
- **Application-only uniqueness checks** (`SELECT` then `INSERT`). Two concurrent requests both pass.
- **Forgetting `NOT NULL`** so `CHECK`s pass silently on `NULL`.
- **`ON DELETE CASCADE` on relationships with independent value.** Deleting a customer erases their orders and the financial history.
- **No index on a foreign key column**: slow joins and slow parent deletes (Postgres scans the child table).
- **Adding a constraint to a large table with a plain `ADD CONSTRAINT`** during peak hours: a long lock. Use `NOT VALID` then `VALIDATE`.
- **Unnamed constraints**, so you cannot map errors reliably and migrations produce different names per environment.
- **Parsing error messages** instead of using `code` and `constraint`.
- **Triggers for business logic.** Invisible, hard to test, surprising for the next reader.
- **`CHECK` constraints that call volatile functions** (`now()`): they are not re-evaluated on old rows and break dumps and restores.
- **Treating a constraint violation as a 500.** Most are client-visible outcomes (409, 422) that deserve a precise code.
- **Cross-row rules in a `CHECK`** (impossible) or hoped-for "the application always keeps them in sync" with no reconciliation.

## Interview corner

**1. [J] What is a foreign key and what does `ON DELETE CASCADE` do?**
A foreign key makes the database reject a reference to a non-existent row. `ON DELETE CASCADE` deletes the child rows when the parent is deleted; the default refuses the delete while children exist. I use cascade only when the children cannot exist without the parent (order lines).
*Follow-up: what are the other options?* `RESTRICT`/`NO ACTION`, `SET NULL`, `SET DEFAULT`.

**2. [J] Why use database constraints if the application already validates?**
Constraints apply to every writer (other services, scripts, migrations, console sessions) and are enforced atomically with the write, so they hold under concurrency. The application's validation gives friendly errors; the constraint makes violations impossible.
*Follow-up: give an example where application validation alone fails.* "SKU must be unique": two concurrent requests both see no existing row and both insert.

**3. [M] How do you enforce "stock cannot go negative" under concurrent orders?**
A `CHECK (on_hand >= 0)` is the safety net, and the update is written so the decision is made by the database in one statement: `UPDATE products SET on_hand = on_hand - $1 WHERE id = $2 AND on_hand >= $1`, checking that one row was affected; two concurrent orders cannot both succeed because the row is locked during the update. A read-then-write in the application would race.
*Follow-up: what does the loser see?* Zero rows updated (or a `23514` check violation if I rely on the constraint alone), which I translate into `409 INSUFFICIENT_STOCK`.

**4. [M] What are the common `SQLSTATE` classes for integrity errors, and how do you use them?**
`23505` unique violation, `23503` foreign key violation, `23502` not null violation, `23514` check violation, plus `40001` serialization failure and `40P01` deadlock, which are retried. I translate them in the data layer using `code` and the constraint name into domain errors, treating unexpected ones (like a not-null violation) as bugs.
*Follow-up: why use constraint names rather than messages?* Names are stable and machine-readable; messages vary by version and language.

**5. [M] How do you add a `CHECK` or foreign key to a big production table safely?**
Add it `NOT VALID` (enforced for new rows, no full scan), fix or remove violating rows, then `VALIDATE CONSTRAINT`, which scans under a weaker lock. For `NOT NULL` on a large table, add a `CHECK (col IS NOT NULL) NOT VALID`, validate, then set `NOT NULL` (Postgres uses the validated check to skip the scan in recent versions).
*Follow-up: why not a plain `ADD CONSTRAINT`?* It takes a strong lock and scans the table, blocking writes for the duration.

**6. [M] Unique constraint on a column that allows NULLs: what happens, and how do you enforce "unique when present"?**
`NULL`s are distinct, so many rows can have `NULL`. A plain unique constraint already means "unique when present". For "unique among live rows" (soft delete) or conditional rules use a partial unique index with a `WHERE` clause.
*Follow-up: how would you treat `NULL`s as equal?* Postgres 15 added `UNIQUE NULLS NOT DISTINCT`; before that, an expression index with `coalesce`.

**7. [S] Where do you put invariants that span several rows, such as "stock equals the sum of movements" or "an order's total equals the sum of its lines"?**
Not in a `CHECK`. I make the transaction the unit of consistency (both writes in one transaction, derived value computed inside it), use conditional updates for races, optionally maintain the derived value with a trigger when several writers exist, and add a reconciliation query run in tests and on a schedule with alerts. For critical invariants I might use a ledger plus a view for the derived value (no stored copy at all) and accept the read cost, or a materialized/cached copy that can be rebuilt.
*Follow-up: trigger or application code for the derived column?* Application code in one service is easier to read and test; a trigger is more robust when other writers exist. I choose a trigger only when I cannot control every writer.

**8. [S] A migration to add `NOT NULL` to a 200-million-row table is requested. Plan the rollout.**
Backfill in batches first (with a default applied at write time for new rows), add `CHECK (col IS NOT NULL) NOT VALID`, validate it (a non-blocking scan), then `ALTER COLUMN SET NOT NULL` (cheap because the validated check proves it; version-dependent), drop the check. Keep the application tolerant during rollout (expand/contract: first write the column everywhere, then enforce), monitor locks and replication lag, and have a rollback.
*Follow-up: what if the backfill has to touch a hot table?* Batch with small transactions and pauses, avoid long-running locks, and run in off-peak hours with observability (Day 129).

## In a real codebase

The repository's schema expresses most invariants through Prisma, which maps to the same constraint types. `@unique` becomes a unique index (`seoRegNum String @unique` on `FundManager`; `@@unique([regNum, date])` on `FundNav` ensures one NAV per fund per day and gives the sync a conflict target for upserts). Required fields are `NOT NULL` by default in Prisma (`String` versus `String?`), which is why `FundManager` marks `ceo String?` and `website String?` optional but `name String` required. Because constraints only protect production if they exist there, CLAUDE.md §6 requires that "every change to `prisma/schema.prisma` … ships in the same commit as a new migration folder" and adds a drift-check hook, because a constraint that exists only in the schema file and not in production is the same class of bug as a missing column. What the schema does *not* contain are `CHECK` constraints (Prisma's schema language has no way to declare them; they need hand-written SQL in a migration), so rules like "`typeAuto` is one of the enum values" are carried by Prisma enums (`FundManagerType`) that become PostgreSQL enum types: the evolvable-versus-enum trade-off of today in practice. Constraint violations surface as Prisma errors (`P2002`) that this service would translate in its repositories/services; the "domain error at the boundary" step from Day 25 is where such a mapping lives.

## Further reading

- PostgreSQL documentation, "Constraints": https://www.postgresql.org/docs/current/ddl-constraints.html
- PostgreSQL documentation, "PostgreSQL Error Codes" (SQLSTATE): https://www.postgresql.org/docs/current/errcodes-appendix.html
- PostgreSQL documentation, `ALTER TABLE` (`NOT VALID`, `VALIDATE CONSTRAINT`): https://www.postgresql.org/docs/current/sql-altertable.html
