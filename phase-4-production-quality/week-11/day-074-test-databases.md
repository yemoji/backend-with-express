# Day 74: Test databases: real PostgreSQL, isolation and seeding

**Day 74 · Phase 4: Production quality · Week 11 · Level: Mid**

## Goal

By the end of today you can:

- explain why some tests must run against a **real PostgreSQL**, and choose between a shared dev database, Docker Compose, **Testcontainers** and an in-process engine;
- set up a Vitest integration suite with a global container, migrations applied once, and **isolation per test** (truncate, transaction rollback, template databases), including the one case where rollback silently stops isolating;
- build test data with **factories**, run test files in parallel without them trampling each other, and write the tests only a real database can write: constraints, conditional updates, contracts and **50 parallel orders**.

## Recall (10 min)

1. (Day 41) Why does `UPDATE products SET on_hand = on_hand - $q WHERE id = $id AND on_hand >= $q` not oversell, while "read `on_hand`, check it in JavaScript, write `on_hand - q`" does?
2. (Day 45) Which command applies committed migrations without generating new ones, and where does production run it?
3. (Day 47) What is a contract test and what does it protect against?

<details>
<summary>Answers</summary>

1. The conditional update takes the row lock and tests the condition inside one statement, so concurrent updates queue on the lock and each re-checks the current value; the read-then-write version lets many requests read the same old value and write the same absolute result (a lost update).
2. `prisma migrate deploy`; in production it runs from the container entrypoint (in this repository `docker-entrypoint.sh`), after which the application starts.
3. One suite of assertions about an interface executed against every implementation (the in-memory fake, the `pg` one, the Prisma one); it catches drift between a fake and the real repository.

</details>

## Concept (25 min)

> What was run: Vitest 5.1.2, Prisma 6.19 and **PGlite** (a WebAssembly build of real PostgreSQL) behind a socket server, loaded with this course's `init.sql` schema. What was **not** run: Testcontainers itself. The Docker daemon was not running on the machine where this lesson was written, so every Testcontainers snippet below was checked only against the library's published type definitions (`@testcontainers/postgresql` 12.2.2) and not executed. The isolation strategies, the contract test, the factories and the 50-parallel-orders test were all executed on the PGlite stand-in.

### What fakes cannot tell you

Day 72's tests prove the rules. The following exist **only in the database**, so only a database can test them:

- SQL correctness: joins, `ON CONFLICT`, window functions, a `WHERE` that quietly filters too much;
- constraints and their error codes (`CHECK (on_hand >= 0)`, `UNIQUE (customer_id, idempotency_key)`, foreign keys) and how your code maps them (`23505` to `409`);
- transactions, rollbacks, isolation levels, locks and deadlocks;
- migrations: that the schema built by `migrate deploy` is the schema your code expects;
- concurrency: whether 50 parallel orders sell exactly 10.

### Options for a test database

| Option | Realism | Speed | Cost and problems |
| --- | --- | --- | --- |
| The shared dev database | real data, real everything | fast | tests destroy your data, depend on whatever is there, cannot run in CI: **do not** |
| `docker compose up postgres` started by hand | real PostgreSQL | fast once up | a manual step, port clashes, state left over between runs |
| **Testcontainers** (a container started and stopped by the test run) | the real server version you deploy | seconds to start once per run | needs Docker (also in CI); startup time; a container reaper process cleans up |
| An in-process engine (**PGlite**, a WebAssembly PostgreSQL) | real PostgreSQL engine, not the exact server build | no Docker; starts in well under a second | single connection, extensions and some features differ, not what production runs |
| SQLite or another engine "because it is easy" | different SQL, types, locking | fast | **avoid**: you test a different database |

The course's Lab 9 uses Testcontainers. PGlite is the stand-in used to *measure* things in this lesson because it runs without Docker; it is also a legitimate option for small suites, with the caveat that concurrency behaviour with several real connections (row-lock waits, deadlock detection) is not exercised.

### Testcontainers in one page

Testcontainers starts a throwaway Docker container from your test code and tears it down afterwards. For PostgreSQL (from the type definitions of `@testcontainers/postgresql` 12.2.2):

```ts
const container = await new PostgreSqlContainer('postgres:17')
  .withDatabase('stockroom_test').withUsername('stockroom').withPassword('stockroom')
  .start();                                   // waits until PostgreSQL accepts connections
container.getConnectionUri();                 // postgres://stockroom:stockroom@localhost:<random port>/stockroom_test
await container.stop();
```

Facts to know: the host port is **random** (so parallel runs do not collide), a helper container (the "reaper") removes the container even if the test process crashes, the image is pulled once and cached, and the first start takes several seconds, so you start **one container per test run**, not per test. The started container also offers `snapshot(name?)` and `restoreSnapshot(name?)`, which copy the migrated database to a template and restore it, a fast "reset to migrated state" (read from the type definitions; semantics not run).

> Verify: the exact behaviour and cost of `snapshot()`/`restoreSnapshot()` (it manipulates databases through a template, which needs the target database to have no open connections), and the Docker requirements for Windows runners in your CI.

### Isolation: how each test gets a clean database

I measured three strategies on PGlite with the Stockroom schema (six tables):

| Strategy | Cost per test | Notes |
| --- | --- | --- |
| `TRUNCATE ... RESTART IDENTITY CASCADE` on all tables, then seed | **3.81 ms** | simple and robust; works whatever the code under test does; list the tables from `pg_tables` so a new table cannot be forgotten |
| `BEGIN` ... test ... `ROLLBACK` | **0.23 ms** (16 times faster) | breaks when the code under test starts its own transaction (below); needs the code to use the test's connection |
| Template database per test file/worker | tens of ms (typical for a small schema; not measured here) | real PostgreSQL: `CREATE DATABASE test_w3 TEMPLATE migrated`; the template must have no open connections when copied |

**Why rollback-per-test often fails.** Wrapping each test in a transaction works only if all the code under test runs on *the same connection and transaction*. Services that open their own transaction (`prisma.$transaction`, which uses another connection from the pool) are outside the test's transaction, so the data they write is committed and never rolled back. Even on a single connection the nesting is a trap: in my experiment the harness did `BEGIN`, the "service" did `BEGIN` (PostgreSQL warns and does not nest), inserted a row, then `COMMIT`; the harness's `ROLLBACK` came too late and the inserted row **survived** (`LEAK row survives the rollback: true`). Savepoints repair it when the application cooperates (a `SAVEPOINT` per unit of work; the savepoint variant left no row), but an ORM that opens its own transactions rarely does. Rule: **truncate between tests**; use rollback only for repositories you call directly with an explicit connection.

Details of the truncate approach, measured:

- `RESTART IDENTITY` resets sequences: after it, products got ids `1,2`; without it the next seed got `3,4`. Tests that hard-code ids need it; better, tests should not depend on auto-increment values at all (read the ids from the factories' return values).
- `CASCADE` follows foreign keys: `DELETE FROM users` with child orders fails with `23001` (the `RESTRICT` rule), while `TRUNCATE users CASCADE` emptied `orders` as well. A truncate of all tables in one statement avoids ordering problems.
- `TRUNCATE` takes strong locks: it waits for other connections using the table, so never run it while another test file is using the same database.

### Parallel test files and one database

Vitest runs **test files in parallel workers** by default (`fileParallelism: true`; pool `forks`). I ran three files and each saw a different `VITEST_WORKER_ID` (1, 2, 3). If they share a database and each truncates in `beforeEach`, they destroy each other's data: flaky failures that depend on timing, the worst kind. Choices:

1. **Serialize the integration files**: a separate config with `fileParallelism: false` (the `--no-file-parallelism` flag exists too). Simple; costs wall-clock time. Right for Stockroom's size.
2. **One database per worker**: name it with `VITEST_WORKER_ID` (`stockroom_test_w1`…), created from a migrated template in a per-worker setup file. Parallel and still isolated; more setup.
3. **One schema per worker** with `search_path` set per connection: lighter than databases but easy to get wrong with ORMs and migrations.
4. A container per worker: strongest isolation, most memory and time.

Keep **unit and integration tests in separate configurations**: unit tests run on every save in milliseconds; integration tests run before a push and in CI. I verified the split: `vitest.unit.config.ts` (`exclude: ['**/*.int.test.ts']`) ran 7 files and 68 tests; `vitest.int.config.ts` (`include: ['test/**/*.int.test.ts']`, `fileParallelism: false`, longer timeouts) ran only the integration file.

### Seeding and factories

- **Reference data** (roles, countries, fixed categories) belongs to the migrations or a seed script that runs once after `migrate deploy`; truncating everything would delete it, so either re-seed it in `reset()` or exclude those tables from the truncate list.
- **Test data** is created by **factories** with sensible defaults that each test overrides only where it matters: `factories(prisma).product({ onHand: 3 })`. Unique fields (e-mail, SKU) come from a counter so tests never collide. Each test builds exactly the rows it needs; a giant shared fixture that "has everything" makes tests unreadable and coupled.
- **Determinism:** pass explicit timestamps from the injected clock instead of relying on `now()` defaults where a test compares times; avoid random data without a fixed seed; do not assert on auto-generated ids.
- Keep factories next to the tests (`test/support/factories.ts`), typed with the same Prisma types the code uses.

### Contract tests meet the real engine

Day 47's idea becomes concrete: one suite of five assertions about `reserve` (takes stock when enough; takes exactly all of it; returns `false` and changes nothing when short; returns `false` for an unknown product; never goes negative across many sequential reservations) runs against **both** the in-memory fake and the Prisma SQL implementation. Both passed, 10 tests in all. Then I broke the *fake* (removed its `have < q` check) and two tests failed (`returns false and changes nothing when short`, `never goes negative…`): the contract catches a fake that has drifted from the real behaviour.

### 50 parallel orders against 10 units

The test the whole phase builds toward. Fifty `Promise.all` reservations against a product with `onHand: 10`:

| Implementation | Result (3 runs each) |
| --- | --- |
| conditional `UPDATE … WHERE on_hand >= 1` | exactly 10 reservations succeed and `on_hand` ends at 0 |
| read the row, check in JavaScript, `update` to `onHand - 1` | more than 10 "succeed" (in my first measurement 50 succeeded and stock ended at 9): **oversold** |

The naive version failed **even on a one-connection engine**, because the race is between the application's two awaits (`findUnique`, then `update`), not between database connections: all fifty reads happen before any write. With a real server and a pool of several connections the same bug appears, plus row-lock waits and deadlocks for other designs; PGlite cannot show those. Keep a test like this in the suite: it fails loudly if someone "simplifies" the update.

## Code (20 min)

### Two Vitest configurations

```ts
// vitest.config.ts: unit tests, run constantly
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: { environment: 'node', include: ['test/**/*.test.ts'], exclude: ['**/*.int.test.ts', '**/node_modules/**'], restoreMocks: true },
});
```

```ts
// vitest.integration.config.ts: real PostgreSQL, run before pushing and in CI
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: {
    environment: 'node',
    include: ['test/**/*.int.test.ts'],
    globalSetup: ['test/support/global-setup.ts'],
    fileParallelism: false,        // one shared database; switch to a database per worker when this gets slow
    testTimeout: 30_000,
    hookTimeout: 120_000,          // the first container start can take a while
  },
});
```

```json
{ "scripts": { "test": "vitest run", "test:int": "vitest run --config vitest.integration.config.ts", "test:all": "npm test && npm run test:int" } }
```

### The global setup (Testcontainers; not executed here)

```ts
// test/support/global-setup.ts
import { execFileSync } from 'node:child_process';
import { PostgreSqlContainer } from '@testcontainers/postgresql';
import type { TestProject } from 'vitest/node';

declare module 'vitest' { export interface ProvidedContext { databaseUrl: string } }

export default async function setup(project: TestProject): Promise<() => Promise<void>> {
  const container = await new PostgreSqlContainer('postgres:17')
    .withDatabase('stockroom_test').withUsername('stockroom').withPassword('stockroom')
    .start();
  const url = container.getConnectionUri();
  execFileSync('npx', ['prisma', 'migrate', 'deploy'], { env: { ...process.env, DATABASE_URL: url }, stdio: 'inherit', shell: process.platform === 'win32' });   // the same command production runs (Day 45)
  project.provide('databaseUrl', url);                                   // tests read it with inject('databaseUrl')
  return async () => { await container.stop(); };                         // teardown
}
```

> Verify: the `project.provide` / `inject` API and the `ProvidedContext` augmentation in your Vitest version (they have changed names across major versions), and that `execFileSync('npx', …)` works on your platform.

### The database helper (executed on the PGlite stand-in)

```ts
// t74/db.ts (in Stockroom this connects Prisma to inject('databaseUrl'))
import { PGlite } from '@electric-sql/pglite';
import { PGLiteSocketServer } from '@electric-sql/pglite-socket';
import { readFileSync } from 'node:fs';
import { PrismaClient } from '@prisma/client';

export interface TestDb { prisma: PrismaClient; reset(): Promise<void>; stop(): Promise<void> }

/** Stand-in for "a migrated PostgreSQL from Testcontainers": PGlite behind a socket, schema from init.sql. */
export async function startTestDb(port: number): Promise<TestDb> {
  const pg = await PGlite.create();
  await pg.exec(readFileSync(new URL('../init.sql', import.meta.url), 'utf8'));
  const server = new PGLiteSocketServer({ db: pg, port, host: '127.0.0.1' });
  await server.start();
  const prisma = new PrismaClient({ datasources: { db: { url: `postgresql://postgres:postgres@127.0.0.1:${port}/postgres?connection_limit=1&pgbouncer=true` } } });
  const tables = (await pg.query<{ tablename: string }>(`select tablename from pg_tables where schemaname = 'public' and tablename not like '\\_%'`)).rows.map((r) => `"${r.tablename}"`);
  return {
    prisma,
    reset: async () => { await pg.exec(`truncate ${tables.join(', ')} restart identity cascade`); },
    stop: async () => { await prisma.$disconnect(); await server.stop(); await pg.close(); },
  };
}
```

In Stockroom, `startTestDb` becomes:

```ts
export async function connect(url: string): Promise<TestDb> {
  const prisma = new PrismaClient({ datasources: { db: { url } } });
  const tables = (await prisma.$queryRaw<{ tablename: string }[]>`SELECT tablename FROM pg_tables WHERE schemaname = 'public' AND tablename NOT LIKE '\\_%'`).map((r) => `"${r.tablename}"`);   // excludes _prisma_migrations
  return { prisma, reset: async () => { await prisma.$executeRawUnsafe(`TRUNCATE ${tables.join(', ')} RESTART IDENTITY CASCADE`); }, stop: () => prisma.$disconnect() };
}
```

(The one `$executeRawUnsafe` is justified: the table names come from the catalog, never from a request; list it in `docs/sql-inventory.md`, Day 65.)

### Factories

```ts
// test/support/factories.ts
import type { PrismaClient } from '@prisma/client';
let seq = 0;
export const factories = (prisma: PrismaClient) => ({
  user: (over: Partial<{ email: string; role: string }> = {}) => prisma.user.create({ data: { email: `user${++seq}@x.test`, passwordHash: 'not-a-real-hash', ...over } }),
  product: (over: Partial<{ sku: string; name: string; priceMinor: number; onHand: number }> = {}) => prisma.product.create({ data: { sku: `SKU-${++seq}`, name: 'Test product', priceMinor: 100, onHand: 10, ...over } }),
});
```

### The contract test, run against the fake and the real SQL

```ts
// test/support/stock.contract.ts
import { beforeEach, describe, expect, it } from 'vitest';
export interface StockPort { reserve(productId: number, quantity: number): Promise<boolean>; onHand(productId: number): Promise<number> }
export function stockContract(name: string, make: () => Promise<{ stock: StockPort; product: (onHand: number) => Promise<number> }>) {
  describe(`StockRepository contract: ${name}`, () => {
    let ctx: Awaited<ReturnType<typeof make>>;
    beforeEach(async () => { ctx = await make(); });
    it('takes stock when enough is available', async () => { const id = await ctx.product(10); expect(await ctx.stock.reserve(id, 4)).toBe(true); expect(await ctx.stock.onHand(id)).toBe(6); });
    it('takes exactly all of it', async () => { const id = await ctx.product(3); expect(await ctx.stock.reserve(id, 3)).toBe(true); expect(await ctx.stock.onHand(id)).toBe(0); });
    it('returns false and changes nothing when short', async () => { const id = await ctx.product(3); expect(await ctx.stock.reserve(id, 4)).toBe(false); expect(await ctx.stock.onHand(id)).toBe(3); });
    it('returns false for an unknown product', async () => expect(await ctx.stock.reserve(424242, 1)).toBe(false));
    it('never goes negative under many sequential reservations', async () => { const id = await ctx.product(5); const results = []; for (let i = 0; i < 8; i++) results.push(await ctx.stock.reserve(id, 1)); expect(results.filter(Boolean)).toHaveLength(5); expect(await ctx.stock.onHand(id)).toBe(0); });
  });
}
```

```ts
// test/stock.int.test.ts
import { afterAll, beforeAll, beforeEach } from 'vitest';
import { factories } from './factories.js';
import { startTestDb, type TestDb } from './db.js';
import { stockContract, type StockPort } from './stock.contract.js';

// 1. the fake from Day 72
class FakeStock implements StockPort {
  private rows = new Map<number, number>();
  add(onHand: number) { const id = this.rows.size + 1; this.rows.set(id, onHand); return id; }
  async reserve(id: number, q: number) { const have = this.rows.get(id); if (have === undefined || have < q) return false; this.rows.set(id, have - q); return true; }
  async onHand(id: number) { return this.rows.get(id)!; }
}
stockContract('in-memory fake', async () => { const f = new FakeStock(); return { stock: f, product: async (n) => f.add(n) }; });

// 2. the real SQL against a real PostgreSQL engine (PGlite here; a Testcontainers database in Stockroom)
let db: TestDb;
beforeAll(async () => { db = await startTestDb(5493); });
afterAll(async () => { await db.stop(); });
stockContract('prisma + PostgreSQL', async () => {
  await db.reset();
  const f = factories(db.prisma);
  const stock: StockPort = {
    reserve: async (id, q) => (await db.prisma.$executeRaw`UPDATE products SET on_hand = on_hand - ${q} WHERE id = ${id} AND on_hand >= ${q}`) === 1,
    onHand: async (id) => (await db.prisma.product.findUniqueOrThrow({ where: { id } })).onHand,
  };
  return { stock, product: async (n) => (await f.product({ onHand: n })).id };
});
```

### The concurrency test

```ts
// test/orders.concurrency.int.test.ts
import { afterAll, beforeAll, beforeEach, describe, expect, it } from 'vitest';
import { startTestDb, type TestDb } from './db.js';
import { factories } from './factories.js';

let db: TestDb;
beforeAll(async () => { db = await startTestDb(5491); });
afterAll(async () => { await db.stop(); });
beforeEach(async () => { await db.reset(); });

const naive = (db: TestDb, id: number) => async () => {
  const row = await db.prisma.product.findUniqueOrThrow({ where: { id } });          // read
  if (row.onHand < 1) return false;
  await db.prisma.product.update({ where: { id }, data: { onHand: row.onHand - 1 } });  // write an absolute value
  return true;
};
const conditional = (db: TestDb, id: number) => async () =>
  (await db.prisma.$executeRaw`UPDATE products SET on_hand = on_hand - 1 WHERE id = ${id} AND on_hand >= 1`) === 1;

describe('50 parallel orders against 10 units', () => {
  it('conditional UPDATE sells exactly 10 and never goes negative', async () => {
    const p = await factories(db.prisma).product({ onHand: 10 });
    const results = await Promise.all(Array.from({ length: 50 }, conditional(db, p.id)));
    expect(results.filter(Boolean)).toHaveLength(10);
    expect((await db.prisma.product.findUniqueOrThrow({ where: { id: p.id } })).onHand).toBe(0);
  });
  it('read-then-write oversells (this test documents the bug; it is expected to find more than 10 sales)', async () => {
    const p = await factories(db.prisma).product({ onHand: 10 });
    const results = await Promise.all(Array.from({ length: 50 }, naive(db, p.id)));
    const sold = results.filter(Boolean).length;
    expect(sold).toBeGreaterThan(10);
  });
});
```

## Build (20 min)

**Goal:** Stockroom has an integration suite on a real PostgreSQL with migrations applied once, isolation per test, factories, a repository contract and the 50-parallel-orders test.

**Steps**

1. Install `@testcontainers/postgresql` (dev). Add `vitest.integration.config.ts`, `test/support/global-setup.ts`, `test/support/db.ts` and the scripts above. Run `docker ps` first; Docker must be running. Run `npm run test:int` on one trivial test (`select 1`) and note the first-run and second-run times.
2. Make `reset()` list tables from `pg_tables` (excluding `_prisma_migrations`) and truncate with `RESTART IDENTITY CASCADE`. Write a test that proves it: insert rows in every table through factories, call `reset()`, and assert that every table is empty and the next product id is `1`.
3. Write `factories.ts` (users, products, orders with items). Factories return the created rows; tests never assume ids.
4. Make `stockContract` (and one for `ProductRepository` from Day 47) run against the in-memory fake and the Prisma implementation. Break the fake on purpose and show the contract fails; revert.
5. Port Day 49's `concurrency-check` into `orders.concurrency.int.test.ts`: place 50 parallel orders for 10 units through the real `OrdersService` and Prisma unit of work; assert exactly 10 succeed, stock is 0, the ledger sum equals the counter, and there is no negative `on_hand`. Then plug in the naive implementation and show the test fails. Run the test ten times in a row.
6. Constraint tests: duplicate SKU → your `ConflictError` / `409`; `CHECK (on_hand >= 0)` violated by a direct `UPDATE` raises `23514`; the unique `(customer_id, idempotency_key)` index prevents two orders (use `Promise.all` with the same key and assert one order and one replay).
7. Migration test: after `migrate deploy`, assert with `information_schema` that the columns your code needs exist (a cheap guard against a forgotten migration, the `AkhzaYtmQuote`-style incident described in this repository's CLAUDE.md).
8. **Isolation experiment.** In `notes/day-074.md` reproduce the rollback trap: write a test harness that wraps tests in `BEGIN`/`ROLLBACK`, call a service that uses `prisma.$transaction`, and show that its data survives. Record the timings of truncate versus rollback for 100 tests on your machine.
9. **Parallelism experiment.** Temporarily set `fileParallelism: true`, run two integration files that both `reset()` in `beforeEach`, and run them ten times; record how often they fail. Restore `false`, or implement a database per worker with `CREATE DATABASE stockroom_w${VITEST_WORKER_ID} TEMPLATE …`.
10. Update `docs/testing-strategy.md` (Day 71): which risks are now covered by which suite.

**Acceptance criteria**

```bash
docker ps >/dev/null && npm run test:int          # green: container starts, migrations apply, all integration tests pass
for i in $(seq 1 5); do npm run test:int -s || echo FAIL; done      # five identical green runs
npm test                                          # unit suite still green and still fast (no database needed)
npx vitest run --config vitest.integration.config.ts -t "50 parallel"   # runs the concurrency tests only
docker ps -a --filter "ancestor=postgres:17" | wc -l                # no leftover test containers after the run (header line only)
```

<details>
<summary>Solution notes</summary>

- **Why one container per run.** Starting PostgreSQL costs seconds; truncating costs milliseconds. Pay the start once in `globalSetup`.
- **Why `migrate deploy`, not `db push`.** The test database must be built exactly as production is (Day 45); `db push` can hide a missing migration.
- **Where the 50-parallel test needs a pool.** Prisma's default pool is `num_cpus * 2 + 1` connections; make sure the connection string does not set `connection_limit=1` for this test, or you serialize the connections and hide row-lock behaviour. (My PGlite stand-in is a single connection by nature, which is why it can show the application-level race but not lock waits.)
- **Unique constraint with `Promise.all`.** The second insert waits for the first transaction, then fails with `23505`; the service must catch it and return the stored order (a replay), which is the behaviour to assert.
- **Flaky because of time.** Do not compare `createdAt` with `now()`; pass the injected clock's value or assert ordering only.
- **Docker on CI.** Hosted runners usually provide Docker; self-hosted agents may not. If Docker is unavailable, the integration project can skip itself (`describe.skipIf(!process.env.CI_HAS_DOCKER)`), but then CI is not testing the database, so decide that explicitly.
- **Cleaning up crashed runs.** The reaper handles it; if a container survives, `docker ps` shows it by image and `docker rm -f` removes it.
- **Per-worker databases.** In a per-worker setup file: connect to the admin database, `CREATE DATABASE "stockroom_w" || VITEST_WORKER_ID TEMPLATE stockroom_template`, set `DATABASE_URL` for that worker, drop in teardown. The template needs no open connections when copied, so build it in `globalSetup` and close the client.

</details>

## Pitfalls

- **Testing against the shared dev database**, or a database that keeps state between runs.
- **Starting a container per test** (minutes) instead of per run.
- **Rollback-per-test with code that opens its own transactions**: the data leaks and later tests fail for mysterious reasons.
- **Parallel test files sharing one database** and truncating it: random failures depending on timing.
- **Hard-coded ids and relying on auto-increment values**; forgetting `RESTART IDENTITY` and then asserting on `id: 1`.
- **A giant shared seed** that every test depends on and nobody understands; seeds that grow until tests are slow and coupled.
- **Using `db push` or a hand-made schema** for the test database instead of the real migrations.
- **Truncating reference data** and then wondering why lookups fail.
- **Not closing connections**, so the process hangs after the tests (always `$disconnect()` in `afterAll`).
- **SQLite (or an unlike engine) as the test database** and shipping a PostgreSQL-only bug.
- **A concurrency test with a pool of one connection** (it hides lock behaviour) or a test that runs the race once and calls it proof (run it repeatedly).
- **Assuming PGlite equals production**: it is a real PostgreSQL engine, but not your server build, extensions or connection behaviour.

## Interview corner

**1. [J] Why test against a real database instead of mocking the repository?**
Mocks and fakes cannot show SQL errors, constraint behaviour, transaction semantics, locking or concurrency, which are where many production bugs live. A real database also verifies migrations. Use fakes for fast rule tests, and real databases for the layers that talk to storage.
*Follow-up: what about SQLite as a stand-in?* Different dialect, types and locking; you would be testing another database.

**2. [M] What is Testcontainers and how do you use it in a test suite?**
A library that starts Docker containers from test code (a PostgreSQL container with a random port, a reaper that cleans up). Start one container in a global setup, run migrations once, expose the connection URL to tests, and stop it in teardown. Isolation between tests is done by truncating tables or similar, not by restarting the container.
*Follow-up: what are the downsides?* Needs Docker, slower startup, more CI resources.

**3. [M] How do you isolate tests that use a database?**
Truncate all tables (with `RESTART IDENTITY CASCADE`) before each test, use transactions with rollback where the code uses the same connection, or use a template database per worker; run test files serially or give each worker its own database. Build data with factories and avoid depending on ids.
*Follow-up: why can rollback-per-test mislead you?* If the code under test opens its own transaction or connection, its writes commit and are never rolled back.

**4. [M] Why do tests become flaky when files run in parallel against one database?**
Each file resets or modifies shared tables, so one file deletes another's rows mid-test. Fix by serializing the DB test files, using a database or schema per worker, or making tests insert only unique data and never truncate (hard to maintain).
*Follow-up: how do you find the worker's identity?* The runner exposes a worker id (Vitest sets `VITEST_WORKER_ID`), which you put in the database name.

**5. [M] How do you write a test that proves an order service never oversells under concurrency?**
Seed a product with N units, fire many more than N parallel orders against the real service and a real database with a connection pool larger than one, assert exactly N succeeded, stock is zero, the ledger matches, and run it repeatedly. Also keep a naive implementation to confirm the test can fail.
*Follow-up: why can't a fake do this?* It has no real concurrency or locking.

**6. [M] How should test data be created?**
With factories that produce valid objects with defaults and unique values, overridden per test for the fields that matter; each test creates only what it needs. Reference data lives in migrations or a one-time seed. Avoid large shared fixtures and hard-coded ids.
*Follow-up: how do you keep time-based assertions stable?* Inject a clock and pass explicit timestamps.

**7. [S] Your integration suite takes 12 minutes and is flaky. How do you fix it?**
Measure where time goes (container startup, migrations, truncation, slow tests). Start one container per run and apply migrations once; replace per-test reseeding with factories creating minimal data; run files in parallel with a database per worker from a migrated template; move tests that need no database back to the unit layer; eliminate sleeps and time dependence; quarantine and fix flaky tests by reproducing them repeatedly with the same seed; cache the Docker image in CI; report slowest tests.
*Follow-up: how do you prove a flaky test is fixed?* Run it hundreds of times in a loop (and in parallel) before and after the change.

## In a real codebase

This repository has the pieces a database test suite needs, and a development database that must **not** be used for it. [docker-compose.yaml](../../../../docker-compose.yaml) describes the *deployment* (the backend and the Temporal worker, both from one image, with no database service of their own), so a developer's local PostgreSQL is something started separately, and the schema is applied in production by `prisma migrate deploy` from [docker-entrypoint.sh](../../../../docker-entrypoint.sh), per CLAUDE.md §6 "Schema change rule", which also names the incident this rule came from (a schema change shipped without a migration: the `AkhzaYtmQuote` table was missing in production). A test that builds a fresh database with `migrate deploy` and then asserts that the tables and columns the code queries exist (step 7) is exactly the guard that would have caught it; the repository's own answer is a hook (`node .claude/hooks/check-prisma-migrations.mjs`) that detects drift between `schema.prisma` and the migrations without a database, which is a good complement: it checks the files, a Testcontainers test checks that they really produce the schema.

The data itself makes the case for isolation. CLAUDE.md describes the local database as a partial snapshot of production and the analytics code relies on very specific ranges of rows (holder snapshots, fund series); any test that reads that database would depend on whatever happens to be loaded, while [scripts/perf-golden.ts](../../../../scripts/perf-golden.ts) deliberately documents the opposite precondition ("the database must not change between baseline and compare"). A disposable PostgreSQL with factory-built rows removes that dependency: each test creates the three funds and ten days of series it needs, runs the function under test, and the result no longer depends on the machine. Heavy raw SQL, such as the array-aggregating `queryArrays` in `fund-series.store.ts`, is also the kind of code (SQL assembled with `Prisma.raw` and `Prisma.join`) for which only a real engine can prove that the SQL text is valid.

## Further reading

- Testcontainers for Node.js, PostgreSQL module: https://node.testcontainers.org/modules/postgresql/
- Testcontainers, "How it works" (the reaper and random ports): https://node.testcontainers.org/
- Vitest documentation, "Global setup", "Test projects" and `fileParallelism`: https://vitest.dev/config/
- PGlite, PostgreSQL in WebAssembly: https://pglite.dev/
- PostgreSQL documentation, `CREATE DATABASE ... TEMPLATE` and `TRUNCATE`: https://www.postgresql.org/docs/current/sql-createdatabase.html
- Prisma documentation, "Integration testing" with a real database: https://www.prisma.io/docs/orm/prisma-client/testing/integration-testing

Next: [Day 75: testing errors, auth and contracts](day-075-testing-errors-auth-contracts.md)
