# Day 45: Migrations: `migrate dev`, `migrate deploy`, `db push` and zero-downtime changes

**Day 45 · Phase 2: Data · Week 7 · Level: Mid**

## Goal

By the end of today you can:

- explain what a migration is, why migrations are committed and immutable, and the roles of `prisma migrate dev`, `migrate deploy`, `db push`, `migrate diff` and `migrate resolve`;
- recognize dangerous schema changes (rename, `NOT NULL`, type change, index creation) and write them safely;
- carry out a zero-downtime change with the expand / migrate / contract pattern, and run migrations as part of a deployment.

## Recall (10 min)

1. (Yesterday) What does `updateMany` return that `update` does not, and why does that make it the optimistic-locking tool?
2. (Two days ago) Which database errors does Prisma not map to a `P` code, and how do you handle them?
3. (Fifteen days ago, Day 30) Why does cursor pagination need a unique tie-breaker?

<details>
<summary>Answers</summary>

1. A `count` of affected rows instead of throwing `P2025` when nothing matches; `updateMany({ where: { id, version } })` reports a stale version as `count: 0`.
2. `CHECK` violations arrive as `PrismaClientUnknownRequestError` with the PostgreSQL `23514` code and the constraint name in the message; handle them narrowly in the repository, or write the update so the constraint is only a backstop.
3. Sort keys are not unique, so equal keys need the id to give a total order; otherwise rows repeat or vanish between pages.

</details>

## Concept (25 min)

### Why migrations

A database schema changes as the application evolves: a column is added, an index created, a constraint tightened. Doing it by hand on each environment (`ALTER TABLE` in a console) fails predictably: the staging schema drifts from production, nobody remembers what ran, a new developer cannot reproduce the database, and a deploy depends on a person remembering to run something.

A **migration** is a versioned, ordered, committed script that moves the schema from state *n* to state *n+1*. A tool records which migrations have been applied (in a table inside the database), so every environment converges on the same schema by applying the missing ones in order. The schema becomes **code**: reviewed in pull requests, tested in CI, applied automatically on deploy. In this repository, CLAUDE.md §6 puts it as a hard rule: a schema change without a migration is "a missing table/column in production".

### Prisma Migrate

A migration is a folder under `prisma/migrations/` with a timestamped name and one SQL file:

```text
prisma/migrations/
  20260915131746_init/migration.sql
  20260930111302_fund_manager_type/migration.sql
  migration_lock.toml
```

Prisma records applied migrations in the `_prisma_migrations` table (name, a **checksum** of the file, timestamps). The commands, which differ in *when* and *where* you use them:

| Command | Use | What it does |
| ------- | --- | ------------ |
| **`prisma migrate dev --name add_weight`** | **Development only** | Compares your `schema.prisma` with the migrations, generates a new migration folder with the SQL for the difference, applies it to your dev database (using a temporary **shadow database** to detect drift), and regenerates the client. Interactive: it can offer to reset the database |
| `prisma migrate dev --create-only` | Development | Generates the migration but does **not** apply it, so you can edit the SQL first (rename a column, add a `CHECK`, backfill) |
| **`prisma migrate deploy`** | **CI, staging, production** | Applies pending migrations in order. Never generates anything, never prompts, never resets. Fails if an applied migration was edited |
| `prisma migrate status` | Anywhere | Shows pending/failed/unapplied migrations |
| `prisma migrate resolve --applied <name>` / `--rolled-back <name>` | Recovery, baselining | Tells Prisma to mark a migration as applied (you did it by hand) or rolled back (after fixing a failed one) |
| `prisma migrate reset` | Development | Drops the database, re-applies all migrations, runs the seed. **Destructive** |
| `prisma migrate diff` | Anywhere | Prints the SQL (or the difference) between two schema sources (datamodel, migrations, a live database, empty). Needs no connection when both sides are files. Used for drift checks and for writing baseline migrations |
| **`prisma db push`** | **Throwaway local databases only** | Forces the database to match the schema **without** creating a migration or recording history. May drop data. A change made this way reaches no other environment |

The rule from CLAUDE.md: **never use `db push` for anything that will reach production**, because it changes a database without leaving a migration. And **never edit a migration that has been applied or committed**: its checksum is recorded, and `migrate deploy` will fail with a mismatch. Fix mistakes with a *new* migration.

Prisma has **no "down" migrations**. You roll **forward**: a bad change is repaired by another migration, and risky changes are designed so the previous application version keeps working (below).

### What the generated SQL does to you

`prisma migrate diff --from-schema-datamodel old.prisma --to-schema-datamodel new.prisma --script` shows the SQL for a change. I generated these from the Stockroom schema, and executed the dangerous ones on a populated table:

| Schema change | SQL generated | Problem |
| ------------- | ------------- | ------- |
| Add an optional field `weightGrams Int?` | `ALTER TABLE "products" ADD COLUMN "weight_grams" INTEGER;` | None: metadata only, instant |
| Add a **required** field with no default | `… ADD COLUMN "weight_grams" INTEGER NOT NULL;` | **Fails on a table with rows**: I ran it and got `column "weight_grams" of relation "products" contains null values`. Add a default, or add nullable → backfill → enforce |
| **Rename** `name` to `title` | `ALTER TABLE "products" DROP COLUMN "name", ADD COLUMN "title" TEXT NOT NULL;` | **Data loss**: Prisma sees a different name and emits drop + add. Write `ALTER TABLE … RENAME COLUMN name TO title` by hand with `--create-only` (or use `@map("name")` to keep the database name) |
| Change `Int` to `BigInt` | `ALTER TABLE "stock_movements" ALTER COLUMN "delta" SET DATA TYPE BIGINT;` | Rewrites the whole table under an exclusive lock: minutes of downtime on a large table |
| Add an index | `CREATE INDEX …` | Blocks writes while building; production wants `CREATE INDEX CONCURRENTLY` |
| Add a unique constraint or foreign key | `ALTER TABLE … ADD CONSTRAINT …` | Scans the table under a strong lock; fails if existing data violates it |
| Drop a column/table | `DROP COLUMN …` | Irreversible; and breaks any running application version that still reads it |

Adding a column with a **constant** default (`DEFAULT 0`) is fast on PostgreSQL 11 and later (no table rewrite): I applied `ADD COLUMN … NOT NULL DEFAULT 0` to a populated table and every existing row got `0`. A **volatile** default (`now()`, `random()`) rewrites the table.

Anything Prisma cannot express (`CHECK`, partial or expression indexes, triggers, `CONCURRENTLY`) is written by hand in the migration file, committed with the schema change.

### Zero-downtime changes: expand, migrate, contract

In a **rolling deployment** (Day 89), old and new versions of the application run **at the same time** against the same database for minutes. A migration that is incompatible with the *old* code breaks the old instances the moment it is applied. The remedy is the **expand / migrate / contract** pattern (also called *parallel change*): never make a breaking change in one step; split it into steps that are each compatible with both the previous and the next application version.

Renaming `products.name` to `products.title` safely takes **three deployments**:

| Release | Database | Application | Compatible with |
| ------- | -------- | ----------- | --------------- |
| **1. Expand** | Add `title` (nullable). Optionally a trigger that keeps `name` and `title` in sync | Old code unaffected (still uses `name`) | old code ✔ |
| **2. Migrate** | Backfill `title` from `name` in batches; enforce `NOT NULL` safely | New code reads and writes `title` (and still writes `name`, or relies on the trigger) | old and new ✔ |
| **3. Contract** | Drop the trigger and the old column `name` (only after no running code uses it) | Code uses only `title` | new ✔ |

I ran this sequence on a populated table. After the expand step and the dual-write trigger, a **new-version writer** inserting only `title` produced `name = 'only-new-column'`, and an **old-version writer** inserting only `name` produced `title = 'only-old-column'`: both kinds of instance work during the rollout. After the contract step the columns were `id, sku, price_minor, on_hand, version, created_at, updated_at, title`. The safe way to enforce `NOT NULL` on a large table is the `CHECK … NOT VALID` → `VALIDATE CONSTRAINT` → `SET NOT NULL` sequence from Day 38.

The same pattern covers: changing a column type (add a new column, copy, switch, drop), splitting or merging tables, tightening a constraint, and changing semantics. Costs: more releases, temporary duplication, and discipline; benefit: no downtime and an application rollback that still works.

### Data migrations and backfills

A migration that only changes structure (DDL) should be fast. Moving data (a backfill of 50 million rows) does not belong in a deployment-time migration: it holds locks and can time out. Do it as a **separate, idempotent, batched job** that can be paused and resumed (Day 129), and keep the structural migration small. Tiny data fixes (a lookup table's rows) can live in the migration.

### Running migrations in a deployment

Two common arrangements:

1. **A separate step before the new version rolls out**: a one-shot job or init container runs `prisma migrate deploy`; the rollout continues only if it succeeds. Clear, auditable, and a migration failure stops the deploy.
2. **At container start** (this repository's `docker-entrypoint.sh` runs `npx prisma migrate deploy` and then `exec "$@"`). Simple, but every instance runs it on every start; Prisma coordinates concurrent runs with a database lock, and a failing migration crash-loops the new containers (the old ones keep serving, which is a safe failure).

> Verify: that `prisma migrate deploy` takes an advisory lock so that concurrent runs from several instances cannot apply the same migration twice; confirm in the Prisma Migrate documentation for your version.

Use a database role for migrations with DDL rights, and a lower-privileged role (no `DROP`, no `CREATE`) for the running application (Day 89). Keep a recent backup before risky changes (and test restoring it).

### Testing migrations

- **From scratch in CI**: create an empty database, apply every migration, and run the application tests against it: proves the history is replayable.
- **Drift check**: after applying all migrations, the resulting schema must equal `schema.prisma`: `prisma migrate diff --from-migrations prisma/migrations --to-schema-datamodel prisma/schema.prisma --shadow-database-url <scratch db> --exit-code` exits non-zero if they differ.
- **Against production-sized data** for risky changes: a rewrite that takes 2 seconds on a laptop takes 20 minutes on 200 million rows.
- **Baselining an existing database**: when a database predates Prisma Migrate, generate the current schema as an initial migration with `migrate diff --from-empty --to-schema-datamodel --script`, then mark it applied on that database with `migrate resolve --applied`, so history starts from reality.

## Code

The baseline plus a hand-written constraints migration for Stockroom:

```bash
mkdir -p prisma/migrations/20261210100000_init prisma/migrations/20261210100100_constraints
npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script > prisma/migrations/20261210100000_init/migration.sql
```

`prisma/migrations/20261210100100_constraints/migration.sql` (what Prisma cannot express):

```sql
-- unique email, case-insensitive
CREATE UNIQUE INDEX "users_email_lower_key" ON "users" (lower("email"));

-- CHECK constraints
ALTER TABLE "users"           ADD CONSTRAINT "users_role_check"                CHECK ("role" IN ('admin', 'manager', 'customer'));
ALTER TABLE "products"        ADD CONSTRAINT "products_price_nonneg"           CHECK ("price_minor" >= 0);
ALTER TABLE "products"        ADD CONSTRAINT "products_on_hand_nonneg"         CHECK ("on_hand" >= 0);
ALTER TABLE "orders"          ADD CONSTRAINT "orders_status_check"             CHECK ("status" IN ('pending', 'paid', 'cancelled', 'fulfilled'));
ALTER TABLE "order_items"     ADD CONSTRAINT "order_items_qty_pos"             CHECK ("quantity" > 0);
ALTER TABLE "stock_movements" ADD CONSTRAINT "stock_movements_delta_nonzero"   CHECK ("delta" <> 0);
ALTER TABLE "stock_movements" ADD CONSTRAINT "stock_movements_reason_check"    CHECK ("reason" IN ('receipt', 'adjustment', 'order', 'cancellation'));

-- updated_at maintained by the database for writers other than Prisma
CREATE FUNCTION set_updated_at() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN NEW.updated_at := now(); RETURN NEW; END $$;
CREATE TRIGGER products_set_updated_at BEFORE UPDATE ON "products" FOR EACH ROW EXECUTE FUNCTION set_updated_at();
CREATE TRIGGER orders_set_updated_at   BEFORE UPDATE ON "orders"   FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

The three-release rename:

```sql
-- 20261211090000_products_title_expand/migration.sql          (release 1)
ALTER TABLE "products" ADD COLUMN "title" TEXT;
CREATE FUNCTION sync_product_title() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF NEW.title IS NULL THEN NEW.title := NEW.name; END IF;
  IF NEW.name  IS NULL THEN NEW.name  := NEW.title; END IF;
  RETURN NEW;
END $$;
CREATE TRIGGER products_sync_title BEFORE INSERT OR UPDATE ON "products" FOR EACH ROW EXECUTE FUNCTION sync_product_title();
UPDATE "products" SET "title" = "name" WHERE "title" IS NULL;          -- fine for small tables; batch it for large ones

-- 20261215090000_products_title_enforce/migration.sql         (release 2: after the app reads/writes title)
ALTER TABLE "products" ADD CONSTRAINT "products_title_nn" CHECK ("title" IS NOT NULL) NOT VALID;
ALTER TABLE "products" VALIDATE CONSTRAINT "products_title_nn";
ALTER TABLE "products" ALTER COLUMN "title" SET NOT NULL;
ALTER TABLE "products" DROP CONSTRAINT "products_title_nn";

-- 20261222090000_products_title_contract/migration.sql        (release 3: no running code reads name)
DROP TRIGGER products_sync_title ON "products";
DROP FUNCTION sync_product_title();
ALTER TABLE "products" DROP COLUMN "name";
```

Commands in the deployment:

```bash
npx prisma migrate status         # which migrations are pending
npx prisma migrate deploy         # apply them (CI, staging, production)
```

## Build (20 min)

**Goal:** make migrations the source of truth for Stockroom's schema, then rename a column without downtime.

**Steps**

1. Put `prisma/schema.prisma` (Day 44) in place. Reset the Docker database to empty (`docker compose down -v && docker compose up -d postgres`).
2. Generate the baseline migration (above) and write the hand-written constraints migration. Apply both with `npx prisma migrate deploy`. Inspect `select migration_name, checksum, finished_at from _prisma_migrations;` and verify every constraint from Day 38 exists (`\d products`). From now on **migrations replace `db/schema.sql`**: move the old file to `docs/legacy/schema.sql` with a note.
3. Write `scripts/check-migrations.mjs`: create a scratch database (`create database stockroom_shadow`), run `prisma migrate diff --from-migrations prisma/migrations --to-schema-datamodel prisma/schema.prisma --shadow-database-url … --exit-code`, drop the scratch database, and exit with the diff's status. Break it on purpose (add a field to `schema.prisma` without a migration) and show it fails. The repository's `.claude/hooks/check-prisma-migrations.mjs` does the same without a database by replaying the SQL; read it.
4. Add `npm run db:migrate:deploy` (`prisma migrate deploy`) and `npm run db:migrate:dev` (`prisma migrate dev`). Do **not** add a `db:push` script.
5. **Demonstrate the dangerous rename**: edit `schema.prisma` (`name` → `title`), run `npx prisma migrate dev --create-only --name rename_wrongly`, read the generated `DROP COLUMN` + `ADD COLUMN`, and **delete that migration folder** (it was never applied). Record it in `notes/day-045.md`.
6. **Do the rename the safe way** as three migrations (above), each its own commit. Between releases run the application: before release 2 the code uses `name`; after release 1 it still works; release 2's code reads and writes `title`; after release 3 the old column is gone. To prove rolling-deploy compatibility, keep a copy of the old build running while you apply migration 1 and 2 and show it keeps answering requests; apply migration 3 and show the old build fails with a clear error (`column "name" does not exist`).
7. Insert 200,000 products and time `ALTER TABLE … ADD COLUMN x integer NOT NULL DEFAULT 0` (fast, metadata only) versus `… ADD COLUMN y uuid NOT NULL DEFAULT gen_random_uuid()` (volatile default: rewrites the table). Record both timings.
8. Write `docs/runbooks/migrations.md` (one page): how to create, review, apply, check status and recover from a failed migration (`migrate resolve`), and the rules (never edit applied migrations, never `db push`, expand/contract for breaking changes).

**Acceptance criteria**

```bash
npx prisma migrate deploy && npx prisma migrate status                     # "Database schema is up to date!"
docker compose exec postgres psql -U stockroom -d stockroom -c "select migration_name from _prisma_migrations order by started_at;"   # init, constraints (+ the rename steps)
docker compose exec -T postgres psql -U stockroom -d stockroom -c "update products set on_hand = -1;"      # ERROR ... products_on_hand_nonneg: the hand-written CHECK came from a migration
node scripts/check-migrations.mjs; echo "exit $?"                           # 0 when schema and migrations agree; non-zero after you add a field without a migration
grep -c "db push" package.json                                              # 0
# timings recorded: NOT NULL DEFAULT 0  ~instant,  NOT NULL DEFAULT gen_random_uuid()  noticeably slower on 200k rows
```

<details>
<summary>Solution</summary>

`scripts/check-migrations.mjs`:

```js
import { execFileSync } from 'node:child_process';

const admin = process.env.ADMIN_DATABASE_URL ?? 'postgresql://stockroom:stockroom@localhost:5433/postgres';
const shadow = 'postgresql://stockroom:stockroom@localhost:5433/stockroom_shadow';
const psql = (sql) => execFileSync('docker', ['compose', 'exec', '-T', 'postgres', 'psql', '-U', 'stockroom', '-d', 'postgres', '-c', sql], { stdio: 'pipe' });

psql('drop database if exists stockroom_shadow');
psql('create database stockroom_shadow');
let status = 0;
try {
  execFileSync('npx', ['prisma', 'migrate', 'diff', '--from-migrations', 'prisma/migrations', '--to-schema-datamodel', 'prisma/schema.prisma', '--shadow-database-url', shadow, '--exit-code'], { stdio: 'inherit', shell: true });
  console.log('migrations and schema.prisma agree');
} catch (e) {
  status = e.status ?? 1;
  console.error('DRIFT: schema.prisma differs from what the migrations produce');
} finally {
  psql('drop database if exists stockroom_shadow');
}
process.exit(status);
```

The check does not see the hand-written objects (CHECKs, triggers): Prisma's diff ignores what it cannot model, which is fine here, since those exist only in the migration SQL. If you also want to assert them, add a test that queries `pg_constraint` after `migrate deploy` for the expected constraint names (a database-level test, Day 74).

Rolling-deploy proof (step 6): run build A (reads `name`) on port 3000. Apply migration 1: build A keeps working because the old column is intact; inserts it makes through `name` get a `title` from the trigger. Apply migration 2: build A still works (the `NOT NULL` on `title` is satisfied by the trigger). Apply migration 3: build A's `select name …` fails with `column "name" does not exist`. That is why the contract step must wait until no instance of the old version is running, and why in a real deployment you verify the old version's traffic is zero first.

Timing experiment:

```sql
insert into products (sku, name, price_minor) select 'P' || g, 'n' || g, g from generate_series(1, 200000) g;
\timing on
alter table products add column x integer not null default 0;                  -- milliseconds: constant default, no rewrite
alter table products add column y uuid not null default gen_random_uuid();     -- seconds: volatile default, rewrites every row
```

Runbook excerpt: **Failed migration**: `prisma migrate deploy` reports the failed migration and refuses further runs until resolved. Inspect what was applied (PostgreSQL runs a migration's statements as one transaction only if the script says so; a partially applied script may need manual cleanup), fix the cause, then `prisma migrate resolve --rolled-back <name>` and re-run, or `--applied <name>` if you completed it by hand.

> Verify: Prisma's behavior regarding transactions for a multi-statement `migration.sql` on PostgreSQL, and whether `CREATE INDEX CONCURRENTLY` can run in a Prisma migration; check the Prisma documentation for your version, because `CONCURRENTLY` cannot run inside a transaction block.

</details>

## Pitfalls

- **`db push` on anything that reaches production.** No history, no review, possible data loss.
- **Editing an applied migration.** Checksum mismatch; other environments diverge. Add a new one.
- **Letting Prisma rename a column** (drop + add) without reading the SQL. Always read generated migrations before committing.
- **Adding `NOT NULL` without a default or backfill** to a populated table: the migration fails in production, not in your empty dev database.
- **A breaking change in one deploy** (rename, drop, type change) while old instances still run.
- **Dropping a column in the same release that stops using it.** The old version, still running during the rollout, crashes.
- **Long data backfills inside a deploy-time migration.** Timeouts, locks and failed deploys.
- **`CREATE INDEX` without `CONCURRENTLY`** on a busy table.
- **Forgetting that Prisma cannot model `CHECK`s, triggers and expression indexes**: they exist only if hand-written into a migration and committed.
- **Different schema in each environment** because someone fixed production by hand.
- **No migration test in CI**: a history that cannot be replayed from an empty database is discovered during an incident.
- **Running the app as the migration role** (excess privileges) or running migrations with the app's limited role (they fail).
- **Assuming there is a `down` migration.** Plan to roll forward.

## Interview corner

**1. [J] What is a database migration and why do we commit them?**
A versioned script that moves the schema from one state to the next, applied in order and recorded in the database. Committing them makes the schema reproducible in every environment, reviewable in pull requests, and part of the release, instead of a manual action someone may forget.
*Follow-up: how does the tool know which migrations were applied?* A bookkeeping table (`_prisma_migrations`) with each migration's name and checksum.

**2. [J] What is the difference between `migrate dev`, `migrate deploy` and `db push`?**
`migrate dev` is for development: it generates a migration from the schema change, applies it and updates the client. `migrate deploy` applies the committed pending migrations in CI and production without generating or prompting. `db push` syncs the database to the schema without creating a migration or history, acceptable for throwaway local databases only.
*Follow-up: why must production never use `db push`?* It leaves no record, can drop data, and does not reproduce on other environments.

**3. [M] How do you rename a column with no downtime?**
Expand, migrate, contract: add the new column and keep both in sync (trigger or dual writes), backfill existing rows in batches, deploy code that reads and writes the new column, enforce `NOT NULL` safely, and only after no running version uses the old column, drop it and the trigger. Each step is compatible with the previous and the next application version, so a rolling deploy and an application rollback both work.
*Follow-up: what does a plain `RENAME COLUMN` break?* Old instances that still select the old name fail immediately during the rollout.

**4. [M] A migration adding a `NOT NULL` column passed locally and failed in production. Why?**
Local tables were empty or tiny; production had rows, and adding a `NOT NULL` column without a default fails on existing rows (or rewrites the table with a volatile default). The safe sequence is add nullable (or with a constant default), backfill, validate, then enforce; and test migrations against production-like data.
*Follow-up: how do you rehearse a risky migration?* Restore a production backup to a staging database and run the migration there with timing and lock monitoring.

**5. [M] Why does Prisma not support rollbacks, and what do you do when a migration is bad?**
It uses forward-only migrations: down scripts are rarely tested and cannot restore dropped data. When a migration is bad you fix it with a new migration (roll forward), restore from backup if data was lost, and use `migrate resolve` to repair the history of a failed one. To make application rollbacks safe, split risky changes into backward-compatible steps.
*Follow-up: how do you roll back the application after the expand step?* The old version still works, because expand only added things the old code ignores.

**6. [S] Design the deployment pipeline for schema changes in a service with 20 instances, a 500 GB database and a zero-downtime requirement.**
Migrations are reviewed with an automated lint for dangerous operations (non-concurrent index, `ADD COLUMN NOT NULL` without default, type changes, renames, drops), applied by a dedicated job before the rollout with a short `lock_timeout` and retry, and a migration role distinct from the application role. Breaking changes follow expand/migrate/contract across releases; backfills run as separate throttled jobs monitored for replication lag; constraints use `NOT VALID` + `VALIDATE`; indexes use `CONCURRENTLY`; CI replays all migrations on an empty database and runs the drift check; production-like staging rehearses the heavy ones; backups and point-in-time recovery are verified; and the rollout halts automatically on migration failure.
*Follow-up: how do you apply a change to a hot table without blocking?* Short `lock_timeout` with retries, batched backfills, concurrent index builds, and avoiding operations that rewrite the table.

**7. [S] What are the trade-offs of running migrations at application start versus in a separate deploy step?**
At start is simple and guarantees the app and schema travel together, but every instance tries on every start, a failing migration crash-loops new instances, migrations run with the app's startup timeout and privileges, and slow migrations delay readiness. A separate job gives a clear success gate, different privileges, longer timeouts and a single execution, at the cost of pipeline complexity and having to guarantee the order (migrate, then roll out). For backward-compatible migrations with expand/contract either works; for heavy ones the separate step is safer.
*Follow-up: how do concurrent starts avoid applying twice?* The migration tool takes a database-level lock (an advisory lock in Prisma's case), so one runs and the others wait or skip.

## In a real codebase

This repository treats migrations as law, and shows each piece of today's lesson. Its `prisma/migrations/` holds 20 folders from `20260915131746_init` onward, each committed alongside the schema change that caused it, and CLAUDE.md §6 states the rule and its origin: "every change to `prisma/schema.prisma` … must ship in the same commit as a new migration folder … A schema change without a migration = a missing table/column in production (e.g. the `AkhzaYtmQuote` incident, 2026-10-03)", with the supporting rules "Never use `db:push` for anything that will reach production" and "Never edit an already-committed migration — add a new one". The deploy side is [docker-entrypoint.sh](../../../../docker-entrypoint.sh): `set -e`, `npx prisma migrate deploy`, then `exec "$@"`, which is the "migrations at container start" arrangement above (if the migration fails, `set -e` stops the container before the server starts). The enforcement is [.claude/hooks/check-prisma-migrations.mjs](../../../../.claude/hooks/check-prisma-migrations.mjs): a **database-free drift check** that replays every `prisma/migrations/*.sql` file and compares the resulting tables, columns and enum values with `schema.prisma`, run as a hook that blocks `git commit` on drift (`--hook`), as a reminder after editing the schema (`--remind`), and as a CLI check for CI. That is the same idea as the `migrate diff --exit-code` script of today's Build, implemented without needing a shadow database. CLAUDE.md also gives the fallback when no development database is reachable: "hand-write the SQL matching the conventions of existing migrations (`SERIAL`, `TIMESTAMP(3)`, `"<Model>_pkey"`, `"<Model>_<field>_key"`) and say so", the convention that makes hand-written and generated migrations indistinguishable. The project has not needed an expand/contract change yet, because its sync tables are rebuilt from the source of truth; Stockroom, which has live user data, will.

## Further reading

- Prisma documentation, Prisma Migrate (development and production workflows): https://www.prisma.io/docs/orm/prisma-migrate
- Prisma documentation, "Customizing migrations" and "Baselining a database": https://www.prisma.io/docs/orm/prisma-migrate/workflows/customizing-migrations
- PostgreSQL documentation, `ALTER TABLE` (locks, `NOT VALID`): https://www.postgresql.org/docs/current/sql-altertable.html
