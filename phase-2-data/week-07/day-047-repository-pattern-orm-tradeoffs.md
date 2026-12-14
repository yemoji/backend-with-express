# Day 47: The repository pattern, and ORM versus query builder versus raw SQL

**Day 47 · Phase 2: Data · Week 7 · Level: Mid**

## Goal

By the end of today you can:

- explain what a repository is for, write repository interfaces with several implementations (memory, `pg`, Prisma), and run one **contract test** against all of them;
- pass a transaction across repositories without leaking the ORM into services;
- compare ORMs, query builders and raw SQL on safety, control, productivity and risk, and write a justified recommendation.

## Recall (10 min)

1. (Yesterday) Why is a loop that queries children per parent a problem, and what three fixes do you have?
2. (Two days ago) What is the expand/migrate/contract pattern for?
3. (Fifteen days ago, Day 32) What does the dependency rule say about services and repositories?

<details>
<summary>Answers</summary>

1. 1 + N round trips and N connection checkouts. Fix with nested `select`/`include` (batched per level), manual `IN` batching, or database-side aggregation (and a DataLoader for resolvers).
2. Making a breaking schema change without downtime in steps that are each compatible with the previous and next application versions, so rolling deploys and application rollbacks work.
3. Dependencies point downward only: services depend on repository *interfaces* and never on `express`, controllers or concrete repositories.

</details>

## Concept (25 min)

### What a repository is

A **repository** is an object that hides how data is stored behind an interface that speaks the language of your domain: `products.findBySku('BOLT-1')`, `orders.place(...)`, not `SELECT … FROM products WHERE sku = $1` or `prisma.product.findUnique(…)`. It plays the role of an in-memory collection of aggregates: you ask it for objects and give it objects to save.

What it gives you:

- **A seam for testing**: services are tested against an in-memory implementation with no database.
- **One place for persistence concerns**: SQL, ORM calls, column names, `snake_case`/`camelCase` mapping, translation of constraint violations into domain errors (Day 38), `BigInt` handling, soft-delete filters, tenant filters.
- **Replaceability**: moving from `pg` to Prisma, or from a table to an API call, changes one class (you did exactly that this week: the `ProductRepository` interface from Day 32 has had three implementations).
- **A target for optimization**: when a query is slow, the fix (an index, a join, a raw query) lives in the repository and nothing above it changes.

### What it costs, and when it is overkill

Every repository is an interface, an implementation per storage, a mapper and a test: indirection. For a small CRUD service with one database and Prisma, a repository around `prisma.product.findMany` may add nothing but typing. The honest judgment:

| Situation | Repository? |
| --------- | ----------- |
| Rich business rules, many tests, possibility of changing storage, several data sources | **Yes**: the seam pays for itself |
| Thin CRUD, one database, integration tests against a real database anyway | Optional: services may call Prisma directly (this repository's service layer does) |
| Queries are the product (analytics, reporting) | Put them behind *query functions/services* rather than a generic repository |

Whichever you choose, keep ORM types **out of your domain and controllers**, and make the choice consistently per module.

### Shape of a good repository

```ts
export interface ProductRepository {
  findById(id: number): Promise<Product | undefined>;
  findBySku(sku: string): Promise<Product | undefined>;
  list(query: ProductListQuery): Promise<Product[]>;
  insert(input: NewProduct): Promise<Product>;
  update(id: number, patch: ProductPatch, expectedVersion?: number): Promise<Product | undefined>;
  delete(id: number): Promise<boolean>;
}
```

Guidelines:

1. **Intention-revealing methods**, named for what the domain needs (`findLowStock(threshold)`), not a generic `find(anything)`.
2. **Domain types in and out** (plain objects/classes you own), never `Prisma.ProductGetPayload<…>` or raw rows.
3. **Not found is `undefined`/`false`**, and rule violations are domain errors thrown by the repository (`ConflictError('DUPLICATE_SKU')`); the *service* decides what to do.
4. **Query objects** for lists (`{ filters, sort, limit, after }`) instead of a method per combination.
5. **No business rules** inside (no "if stock is low, then…"): repositories store and retrieve.
6. **Avoid the generic `Repository<T>` base class** with `findAll/save/delete` for every entity: it hides which operations each aggregate really needs, forces every storage to support all of them, and leaks the least-common-denominator API.

### Transactions across repositories

A business operation touches several repositories (orders, stock, outbox) and must be **one transaction**. The service must control the boundary without knowing about Prisma or `pg`. A small port does it:

```ts
export interface Repositories { products: ProductRepository; stock: StockRepository; orders: OrderRepository; outbox: OutboxRepository }

export interface UnitOfWork {
  run<T>(work: (repos: Repositories) => Promise<T>, opts?: { retries?: number }): Promise<T>;
}
```

The Prisma implementation opens `prisma.$transaction(async (tx) => work({ products: new PrismaProductRepository(tx), stock: new PrismaStockRepository(tx), … }))`: every repository is constructed over the **same `tx`**, so all their calls join one transaction. The in-memory implementation just runs `work` against the shared maps (optionally snapshotting and restoring on error to mimic rollback). The service reads: *"run this work atomically; here are the repositories to use"*.

```ts
class OrdersService {
  constructor(private readonly uow: UnitOfWork, private readonly clock: Clock) {}
  place(input: PlaceOrderInput) {
    return this.uow.run(async ({ products, stock, orders, outbox }) => {
      /* rules, conditional stock updates, create the order, append the outbox event */
    });
  }
}
```

### The contract test

Several implementations of one interface must behave **identically**. The tool is a **contract test suite**: one set of assertions about the interface, executed against every implementation:

```ts
export function productRepositoryContract(name: string, make: () => Promise<{ repo: ProductRepository; cleanup: () => Promise<void> }>) { /* … */ }
// memory: productRepositoryContract('memory', async () => ({ repo: new InMemoryProductRepository(), cleanup: async () => {} }))
// prisma: productRepositoryContract('prisma', async () => { await resetDatabase(); return { repo: new PrismaProductRepository(prisma), cleanup: async () => {} }; })
```

It catches the quiet drift that fakes suffer from: the in-memory version accepts a duplicate SKU in some path, returns rows in a different order, or forgets to bump `version`. If services are tested with a fake, the fake must be *proven* to match the real implementation by the same contract. This is why many teams prefer to test services against a real database (Testcontainers, Day 74) instead of maintaining fakes: more realistic, slower, and no drift.

### ORM, query builder or raw SQL?

Three styles to talk to a relational database from code:

| | **Raw SQL** (`pg`, `postgres`) | **Query builder** (Kysely, Knex) | **ORM** (Prisma, TypeORM, Drizzle) |
| - | ------------------------------ | -------------------------------- | ---------------------------------- |
| You write | SQL strings | SQL-shaped code (`.select().from().where()`) | Model operations (`findMany({ where })`) |
| Type safety | Manual (generics on results) or generated by tools | Typed against your schema | Typed from the schema, with result types narrowed by `select` |
| Control over SQL | Total | High | Limited by the API; raw escape hatch |
| Complex queries (window functions, CTEs, lateral joins) | Natural | Good | Hard or raw |
| Dynamic queries (optional filters, sort) | Manual string assembly (easy to get wrong) | Excellent | Good for common shapes |
| Migrations | Separate tool | Separate tool | Often built in (Prisma Migrate) |
| N+1 risk | You decide | You decide | Easy to introduce; defaults help (batched `include`) |
| Learning curve | Need SQL | Need SQL | Need the ORM's model (less SQL up front) |
| Hidden cost | Verbosity, mapping boilerplate | Another abstraction to learn | Generated SQL you do not see; heavy generated clients; behavior differences between versions |
| Injection safety | Safe only with placeholders (discipline) | Safe by construction | Safe by construction (raw escape hatches excepted) |

(Named other tools are for orientation; this course uses `pg` and Prisma only.)

How to choose, in practice:

- **CRUD-heavy business apps with a team that includes non-SQL experts**: an ORM gives speed and consistency. Use its raw escape hatch for the 5% of queries it cannot express.
- **Query-heavy or analytics-heavy code, or a team that knows SQL well**: a query builder or raw SQL with typed result mapping gives control and avoids ORM surprises.
- **Mixed**: an ORM for writes and simple reads, raw SQL for reports, behind the same repositories. That is what this lab ends up with, and many production systems.
- Evaluate: how it handles transactions, migrations, observability (query logging), connection pooling, bulk operations, and what escape hatches exist. Consider **lock-in**: how much code you rewrite if you leave.
- Do not choose on benchmarks of trivial queries: the database and your N+1s dominate.

## Code

The contract suite, runnable with Node's built-in test runner (`node --test`) and `tsx`. `make()` must return a **fresh, empty** repository every time it is called. `tests/contract/product-repository.contract.ts`:

```ts
import assert from 'node:assert/strict';
import { test } from 'node:test';

import type { ProductRepository } from '../../src/modules/products/products.repository.js';

export function productRepositoryContract(name: string, make: () => Promise<ProductRepository>): void {
  test(`${name}: ProductRepository contract`, async (t) => {
    await t.test('insert returns the stored product with version 1 and onHand 0', async () => {
      const repo = await make();
      const p = await repo.insert({ sku: 'A-1', name: 'Alpha', priceMinor: 100 });
      assert.equal(p.sku, 'A-1');
      assert.equal(p.version, 1);
      assert.equal(p.onHand, 0);
      assert.ok(Number.isInteger(p.id));
      assert.match(p.createdAt, /^\d{4}-\d{2}-\d{2}T/);
    });

    await t.test('a duplicate sku is a DUPLICATE_SKU conflict', async () => {
      const repo = await make();
      await repo.insert({ sku: 'A-1', name: 'Alpha', priceMinor: 100 });
      await assert.rejects(repo.insert({ sku: 'A-1', name: 'again', priceMinor: 1 }), { code: 'DUPLICATE_SKU' });
    });

    await t.test('findById / findBySku return undefined when absent', async () => {
      const repo = await make();
      assert.equal(await repo.findById(999), undefined);
      assert.equal(await repo.findBySku('nope'), undefined);
    });

    await t.test('update bumps the version; a stale expectedVersion is a 412; a missing id is undefined', async () => {
      const repo = await make();
      const p = await repo.insert({ sku: 'A-1', name: 'Alpha', priceMinor: 100 });
      const updated = await repo.update(p.id, { name: 'Alpha 2' }, 1);
      assert.equal(updated?.version, 2);
      assert.equal(updated?.name, 'Alpha 2');
      await assert.rejects(repo.update(p.id, { name: 'x' }, 1), { code: 'PRECONDITION_FAILED' });
      assert.equal(await repo.update(999, { name: 'x' }), undefined);
    });

    await t.test("taking another product's sku on update is a conflict", async () => {
      const repo = await make();
      await repo.insert({ sku: 'A-1', name: 'a', priceMinor: 1 });
      const b = await repo.insert({ sku: 'B-1', name: 'b', priceMinor: 1 });
      await assert.rejects(repo.update(b.id, { sku: 'A-1' }), { code: 'DUPLICATE_SKU' });
    });

    await t.test('delete returns true once, then false', async () => {
      const repo = await make();
      const p = await repo.insert({ sku: 'A-1', name: 'a', priceMinor: 1 });
      assert.equal(await repo.delete(p.id), true);
      assert.equal(await repo.delete(p.id), false);
    });
  });
}
```

Running it against two implementations. `tests/contract/products.memory.test.ts`:

```ts
import { InMemoryProductRepository } from '../../src/modules/products/products.repository.memory.js';
import { productRepositoryContract } from './product-repository.contract.js';

productRepositoryContract('memory', async () => new InMemoryProductRepository());
```

`tests/contract/products.prisma.test.ts`:

```ts
import { PrismaClient } from '@prisma/client';

import { PrismaProductRepository } from '../../src/modules/products/products.repository.prisma.js';
import { productRepositoryContract } from './product-repository.contract.js';

const prisma = new PrismaClient();
productRepositoryContract('prisma', async () => {
  await prisma.$executeRawUnsafe('TRUNCATE products RESTART IDENTITY CASCADE');   // a fresh, empty table for every case
  return new PrismaProductRepository(prisma);
});
```

Run: `node --import tsx --test tests/contract/*.test.ts`.

The unit of work, `src/db/unit-of-work.ts`:

```ts
import { Prisma, type PrismaClient } from '@prisma/client';

export class PrismaUnitOfWork implements UnitOfWork {
  constructor(private readonly prisma: PrismaClient) {}

  async run<T>(work: (repos: Repositories) => Promise<T>, opts: { retries?: number } = {}): Promise<T> {
    const retries = opts.retries ?? 3;
    for (let attempt = 0; ; attempt++) {
      try {
        return await this.prisma.$transaction((tx) => work(buildRepositories(tx)), { maxWait: 5_000, timeout: 10_000 });
      } catch (err) {
        if (err instanceof Prisma.PrismaClientKnownRequestError && err.code === 'P2034' && attempt < retries) continue;
        throw err;
      }
    }
  }
}

function buildRepositories(db: Prisma.TransactionClient): Repositories {
  return { products: new PrismaProductRepository(db), stock: new PrismaStockRepository(db), orders: new PrismaOrderRepository(db), outbox: new PrismaOutboxRepository(db) };
}
```

## Build (20 min)

**Goal:** finish Stockroom's repository layer with Prisma implementations, a unit of work, and a contract suite, then write the ORM trade-off note.

**Steps**

1. Define interfaces for the four aggregates: `ProductRepository`, `StockRepository` (`applyMovement`, `listMovements`, conditional decrement returning success/failure), `OrderRepository` (`insert`, `findById`, `list`, `transition` with a status guard) and `UserRepository` (needed from Week 9: `findByEmail`, `insert`). Add `OutboxRepository` with `append(event)` (used from Day 123; the table exists already).
2. Implement each with Prisma (constructor takes `PrismaClient | Prisma.TransactionClient`) and keep the in-memory and `pg` versions for products and stock. Add the `UnitOfWork` port with a Prisma and an in-memory implementation; rewrite `OrdersService.place` to use it (move the logic from Day 46's repository method into the service, with the repositories doing the single-statement work).
3. Write contract suites for `ProductRepository` and `StockRepository` (the stock suite covers the conditional decrement returning `false` when insufficient, the movement ledger order, and `onHand` always equal to the sum of the deltas). Run them against **memory, `pg` and Prisma**. Fix every implementation difference the contract reveals (typical: ordering of `list`, `createdAt` formats, error codes).
4. Make the container select `REPOSITORY=memory|pg|prisma` for products and stock, and `prisma` for everything else from now on. Update `scripts/check-layers.mjs` so repository implementations may import Prisma but services may not.
5. Write `docs/orm-tradeoffs.md` (one to two pages): the three styles, a table scoring them for Stockroom's needs (CRUD, reports, concurrency control, dynamic filters), the choice you made and **when you would revisit it** (for example, "if report queries exceed N or the team's SQL skill dominates").
6. Implement one report, "revenue by customer for the last 30 days", in **three styles** (Prisma `groupBy` where possible, `$queryRaw`, and plain `pg`), compare the code, the SQL and the result type handling in the note.

**Acceptance criteria**

```bash
node --import tsx --test tests/contract/products.memory.test.ts tests/contract/products.pg.test.ts tests/contract/products.prisma.test.ts   # all green: one contract, three implementations
node --import tsx --test tests/contract/stock.*.test.ts                      # all green
REPOSITORY=prisma npm run dev & node scripts/lab3-check.mjs                    # 10/10
REPOSITORY=memory npm run dev & node scripts/lab3-check.mjs                    # 10/10: the same behavior
node scripts/check-layers.mjs                                                  # services import no Prisma/pg/express
grep -rn "from '@prisma/client'" src/modules/*/*.service.ts | wc -l            # 0
test -s docs/orm-tradeoffs.md && echo "trade-off note written"
```

<details>
<summary>Solution</summary>

Stock repository interface and the Prisma implementation of the conditional decrement:

```ts
export interface StockRepository {
  /** Decrease on_hand by quantity only if enough stock; returns false when not enough. Records the ledger row. */
  reserve(productId: number, quantity: number, orderId: string): Promise<boolean>;
  /** Apply a signed manual movement (receipt/adjustment/cancellation). Returns the new on_hand, or undefined if the product is missing; throws INSUFFICIENT_STOCK when it would go negative. */
  applyMovement(input: { productId: number; delta: number; reason: Movement['reason']; orderId?: string; createdBy?: string }): Promise<number | undefined>;
  listMovements(productId: number, opts: { limit: number; after?: bigint }): Promise<Movement[]>;
}

export class PrismaStockRepository implements StockRepository {
  constructor(private readonly db: PrismaClient | Prisma.TransactionClient) {}

  async reserve(productId: number, quantity: number, orderId: string): Promise<boolean> {
    const { count } = await this.db.product.updateMany({
      where: { id: productId, onHand: { gte: quantity } },
      data: { onHand: { decrement: quantity }, version: { increment: 1 } },
    });
    if (count === 0) return false;
    await this.db.stockMovement.create({ data: { productId, delta: -quantity, reason: 'order', orderId } });
    return true;
  }
  /* applyMovement / listMovements follow the same shape */
}
```

The service using the unit of work:

```ts
async place(input: PlaceOrderInput): Promise<Order> {
  const lines = [...input.lines].sort((a, b) => a.productId - b.productId);
  return this.uow.run(async ({ products, stock, orders, outbox }) => {
    const found = await products.findManyByIds(lines.map((l) => l.productId));
    if (found.length !== lines.length) throw new AppError(422, 'UNKNOWN_PRODUCT', 'One or more products do not exist');
    const order = await orders.insert({ customerId: input.customerId, idempotencyKey: input.idempotencyKey, lines: lines.map((l) => ({ ...l, unitPriceMinor: priceOf(found, l.productId) })) });
    for (const line of lines) {
      if (!(await stock.reserve(line.productId, line.quantity, order.id))) throw new ConflictError('INSUFFICIENT_STOCK', `Not enough stock for product ${line.productId}`);
    }
    await outbox.append({ type: 'order.placed', payload: { orderId: order.id } });
    return order;
  });
}
```

The business rules (all-or-nothing, ordering, the error) are in the **service**, the SQL in the **repositories**, and the transaction boundary in the **unit of work**: three concerns, three places. The in-memory unit of work snapshots the maps before `work` and restores them if it throws, so the all-or-nothing test passes for the fake as well.

The three report styles (revenue by customer, last 30 days):

```ts
// Prisma: groupBy cannot group by a joined column, so it needs two steps (and application-side joining)
const items = await prisma.order.groupBy({ by: ['customerId'], _sum: { totalMinor: true }, where: { status: { not: 'cancelled' }, createdAt: { gte: since } } });

// Raw SQL via Prisma: one statement, typed by hand
const rows = await prisma.$queryRaw<{ email: string; revenue: number }[]>`
  SELECT u.email, sum(o.total_minor)::int AS revenue
  FROM orders o JOIN users u ON u.id = o.customer_id
  WHERE o.status <> 'cancelled' AND o.created_at >= ${since}
  GROUP BY u.email ORDER BY revenue DESC`;

// pg: the same SQL with $1 and a manual mapping step
const { rows } = await pool.query('SELECT u.email, sum(o.total_minor)::int AS revenue FROM orders o JOIN users u ON u.id = o.customer_id WHERE o.status <> $1 AND o.created_at >= $2 GROUP BY u.email ORDER BY revenue DESC', ['cancelled', since]);
```

Trade-off note excerpt: *"Reports needing joins and aggregates are clearest as SQL; we write them with `$queryRaw` inside repositories (typed by hand, covered by contract tests against the real database). CRUD, nested writes and simple reads use Prisma for its type safety and migrations. Revisit if reports exceed ~15 queries or we need features Prisma cannot model (partitioning DDL, row-level security)."*

</details>

## Pitfalls

- **A generic `Repository<T>` base class.** Hides what each aggregate needs and forces the lowest common denominator API.
- **ORM types leaking** through the interface (`Prisma.ProductCreateInput` as a parameter).
- **Business rules in repositories**, so the in-memory fake and the real one diverge.
- **A fake that nobody tests against the real implementation.** Silent drift; use a contract suite or a real database.
- **Repositories creating their own transactions** inside a service's transaction (nested, separate connections). Pass the `tx` through the unit of work.
- **Services opening transactions with the ORM directly**, so they depend on Prisma again.
- **One repository per table** instead of per aggregate: orders and their lines belong together.
- **`findAll()` without a limit** as part of the interface. Make paging part of the contract.
- **Over-engineering**: five layers and four interfaces for a 3-endpoint service. Add seams where change or testing demands them.
- **Choosing a tool by hype or benchmark**, without evaluating transactions, migrations, observability and exit costs.
- **Mixing raw SQL and the ORM randomly**: put raw SQL in repositories, never in controllers or services.

## Interview corner

**1. [J] What is the repository pattern and why use it?**
An abstraction that hides data storage behind an interface in domain terms (`findByEmail`, `save`), so business code does not depend on SQL or the ORM. It makes services testable with in-memory implementations, centralizes persistence concerns and lets the storage change without touching business logic.
*Follow-up: when is it unnecessary?* In thin CRUD services where the ORM client already is the abstraction you need and tests use a real database.

**2. [M] How do you run several repositories in one transaction without exposing the ORM to services?**
A unit-of-work port: `uow.run(async (repos) => { … })`. The implementation opens the transaction and builds the repositories over the same transaction client, so every call inside joins it; the service sees only repository interfaces. The in-memory implementation mimics commit and rollback.
*Follow-up: where do retries on serialization failures live?* In the unit of work, since it owns the transaction.

**3. [M] How do you make sure an in-memory fake behaves like the real database?**
Run a shared contract test suite against both implementations: the same assertions on uniqueness, ordering, versioning and error codes. Where fidelity matters most (concurrency, constraints) prefer testing against a real database (Testcontainers) rather than maintaining a fake.
*Follow-up: what does the contract not cover?* Concurrency behavior and performance; those need integration and load tests.

**4. [M] ORM, query builder or raw SQL?**
An ORM maximizes productivity and type safety for CRUD and gives migrations, at the cost of hidden SQL and limits on complex queries. A query builder keeps SQL-level control with typed composition and is good for dynamic queries. Raw SQL gives full power for reports with the burden of manual mapping and discipline with parameters. In practice I use an ORM for common operations and raw SQL for what it cannot express, all behind repositories.
*Follow-up: what risks does an ORM add?* N+1 queries, inefficient generated SQL, behavior surprises between versions, and coupling if its types leak.

**5. [S] Your team debates replacing Prisma with raw SQL because of slow reports. How do you decide?**
Measure first: find whether the slowness is the ORM (generated SQL, N+1, parse cost) or the queries/indexes/data volume. Often the fix is `select`, batching, an index, or moving the few report queries to `$queryRaw`. Replacing the data layer costs migrations, mapping, tests and risk; I would do it only if a large fraction of queries are poorly served by the ORM, or if its operational limits (cold start, memory, features) hurt, and I would migrate incrementally behind the repository interfaces, using the contract tests to protect behavior.
*Follow-up: what makes such a migration cheap?* Having the repository boundary and contract suites already in place.

**6. [S] How do you design repositories for aggregates and avoid anemic or over-large ones?**
One repository per aggregate root (an `Order` with its lines), loading and saving the whole aggregate through the root so its invariants are enforced in one place; no repositories for child entities; read-side queries that span aggregates (dashboards, reports) go to separate query services optimized for reading (CQRS-lite), so the write model stays small and the read side can use raw SQL or views freely.
*Follow-up: when do you split a repository?* When its interface grows methods for unrelated use cases or its implementation mixes aggregate persistence with reporting queries.

## In a real codebase

This repository deliberately **does not** have a repository layer, and the reasons are instructive. [CLAUDE.md §4](../../../../CLAUDE.md) sets `routes → controller → service → grpc client / prisma` and §6 says "Prisma client accessed only from services": services such as the analytics loaders call `prisma.*` and `$queryRaw` directly, with no interface in between. That is the "thin data access, one database, tests against a real database" row of the table: the service functions *are* the data access, and the cost (services depend on Prisma types, unit tests need a database) is accepted for a read-heavy analytics service whose logic is mostly queries and aggregation. The repository concept does appear exactly where storage is *not* Prisma: the gRPC wrappers under `src/grpc/*.client.ts` translate between proto messages and clean typed objects and map failures with `toAppError`, so services never touch the raw gRPC client: a repository for an external system. On the ORM-versus-SQL question, the code base is mixed in the way the lesson recommends: Prisma for CRUD and sync upserts, `$queryRaw` with `Prisma.sql` for set-based reads that the query builder shapes poorly (`fund-series.as-of.ts`, `analytics-holders.ts`), and the diagnostics endpoint for arbitrary read-only SQL. A new project with business rules and a concurrency-sensitive write path, like Stockroom's orders, is the case where the extra seam earns its keep.

## Further reading

- Martin Fowler, "Repository" (Patterns of Enterprise Application Architecture): https://martinfowler.com/eaaCatalog/repository.html
- Martin Fowler, "Unit of Work": https://martinfowler.com/eaaCatalog/unitOfWork.html
- Node.js documentation, test runner (`node:test`): https://nodejs.org/api/test.html
