# Day 44: Prisma: schema, client, CRUD, relations

**Day 44 · Phase 2: Data · Week 7 · Level: Mid**

## Goal

By the end of today you can:

- write a `schema.prisma` that describes tables, columns, keys, relations and indexes, and say which SQL it generates;
- use the generated `PrismaClient` for create, read, update, delete, upsert, filtering, ordering, pagination, aggregation and nested relations, with `select` versus `include`;
- translate Prisma errors (`P2002`, `P2025`, unknown constraint errors) into domain errors, and know what Prisma does *not* express.

## Recall (10 min)

1. (Yesterday) Why can't `ORDER BY` take a placeholder, and what do you do instead?
2. (Two days ago) How does `pg` return `bigint`, `numeric` and `date` values?
3. (Eight days ago, Day 36) Why use a surrogate primary key plus a unique constraint on the natural key?

<details>
<summary>Answers</summary>

1. Placeholders carry values, not identifiers or keywords. Map the client's choice to a fixed SQL fragment through an allowlist, and put only that fragment into the query text.
2. `bigint` and `numeric` as strings; `date` as a `Date` at local midnight (time-zone dependent); `timestamptz` as a `Date`.
3. Natural keys change and may not be unique; a surrogate id is stable and compact, and the unique constraint still enforces the business rule.

</details>

## Concept (25 min)

### What Prisma is

Prisma is an **ORM** (object-relational mapper) and migration toolkit with three parts:

1. **The schema** (`prisma/schema.prisma`): one declarative file describing your data model. It is the source of truth for the generated client and, with Prisma Migrate (Day 45), for the database structure.
2. **The generated client**: `prisma generate` reads the schema and writes a **fully typed** JavaScript/TypeScript client. Every model gets methods (`prisma.product.findMany(...)`), and the argument and result types follow your schema, so a typo in a field name is a compile error and a `select` narrows the result type.
3. **The engine**: a native query engine that turns client calls into SQL and runs them over a connection pool. (This lesson uses Prisma 6.19; Prisma is moving toward a TypeScript-based client in later major versions: check the release notes of the version you install.)

What an ORM buys you: type-safe queries, no hand-written mapping between rows and objects, nested writes, migrations from one schema, and protection from injection by construction (all values are bound parameters). What it costs: an abstraction that hides SQL (you must still know what runs: Days 46 and 47), less control over complex queries (raw SQL is the escape hatch), and a generated client that must be regenerated after each schema change.

### The schema

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model Product {
  id         Int      @id @default(autoincrement())
  sku        String   @unique(map: "products_sku_key")
  name       String
  priceMinor Int      @map("price_minor")
  onHand     Int      @default(0) @map("on_hand")
  version    Int      @default(1)
  createdAt  DateTime @default(now()) @map("created_at") @db.Timestamptz(6)
  updatedAt  DateTime @default(now()) @updatedAt @map("updated_at") @db.Timestamptz(6)

  orderItems OrderItem[]
  movements  StockMovement[]

  @@map("products")
}
```

Reading it:

| Piece | Meaning |
| ----- | ------- |
| `model Product { … }` | A table. By default the table is named `Product` (PascalCase) unless you add `@@map("products")` |
| `Int`, `String`, `Boolean`, `DateTime`, `BigInt`, `Decimal`, `Float`, `Json`, `Bytes` | Field types. `String?` is nullable |
| `@id`, `@default(autoincrement())` / `uuid()` / `now()` | Primary key and defaults. `autoincrement()` creates a `SERIAL` |
| `@unique`, `@@unique([a, b])` | Unique constraints; `map:` names the constraint |
| `@@index([a, b(sort: Desc)])` | A B-tree index (Day 39) |
| `@map("price_minor")`, `@@map("products")` | Different database names than the Prisma names (here `snake_case` columns with `camelCase` fields) |
| `@db.Uuid`, `@db.Timestamptz(6)` | Native database types |
| `@updatedAt` | Prisma sets this field to the current time on every update **in the client**: it is not a database default or trigger |
| `orderItems OrderItem[]` | A relation field (no column): the "many" side |

**A default trap: `DateTime` maps to `timestamp(3)` without time zone.** Day 36 told you to use `timestamptz`; in Prisma you must say so explicitly with `@db.Timestamptz(6)`. This repository's schema uses plain `DateTime` (`TIMESTAMP(3)` columns holding UTC values by convention).

#### Relations

```prisma
model Order {
  id         String      @id @default(uuid()) @db.Uuid
  customerId String      @map("customer_id") @db.Uuid
  customer   User        @relation(fields: [customerId], references: [id], onDelete: Restrict)
  items      OrderItem[]
  @@map("orders")
}

model OrderItem {
  id      BigInt  @id @default(autoincrement())
  orderId String  @map("order_id") @db.Uuid
  order   Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  @@unique([orderId, productId])
  @@map("order_items")
}
```

A relation has two sides. The **scalar field** holding the foreign key (`customerId`) and the **relation field** (`customer`) with `@relation(fields, references, onDelete)` live on the "many" (child) side; the other side has the list (`items OrderItem[]`). `onDelete` is the foreign key action from Day 38 (`Cascade`, `Restrict`, `SetNull`). Many-to-many can be *implicit* (Prisma creates a hidden join table) or *explicit* (a model you define, such as `OrderItem` with its own columns); use explicit whenever the relationship has attributes.

`npx prisma validate` checks the file; `npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script` prints the SQL it implies without touching any database. For my Stockroom schema it produced, among others:

```sql
CREATE TABLE "products" ("id" SERIAL NOT NULL, "sku" TEXT NOT NULL, "price_minor" INTEGER NOT NULL, ..., CONSTRAINT "products_pkey" PRIMARY KEY ("id"));
CREATE UNIQUE INDEX "products_sku_key" ON "products"("sku");
CREATE INDEX "orders_customer_id_created_at_idx" ON "orders"("customer_id", "created_at" DESC);
ALTER TABLE "order_items" ADD CONSTRAINT "order_items_order_id_fkey" FOREIGN KEY ("order_id") REFERENCES "orders"("id") ON DELETE CASCADE ON UPDATE CASCADE;
```

Notice what Prisma adds and does not: it names constraints by convention (`<table>_<column>_key`, `_fkey`, `_idx`), uses `SERIAL` for `autoincrement()` (not `IDENTITY`), adds `ON UPDATE CASCADE` to foreign keys, and gives `ON DELETE` as you declared. What it **cannot express**: `CHECK` constraints, partial or expression indexes (`lower(email)`), triggers, `GENERATED … AS IDENTITY`, deferrable constraints. These go into **hand-written SQL inside migration files** (Day 45).

### The client

```ts
import { PrismaClient, Prisma } from '@prisma/client';

export const prisma = new PrismaClient();      // ONE per process: it owns the connection pool
```

Every call returns a promise of typed results. All the examples below were executed against PostgreSQL with Prisma 6.19.

**Create**

```ts
const user = await prisma.user.create({
  data: { email: 'ada@example.test', passwordHash: 'x' },
  select: { id: true, email: true, role: true },          // → { id: '34ad…', email: 'ada@example.test', role: 'customer' }
});
await prisma.product.createMany({ data: [{ sku: 'BOLT-1', name: 'Bolt', priceMinor: 125, onHand: 10 }, /* … */], skipDuplicates: true });   // → { count: 3 }
```

**Read**

```ts
await prisma.product.findUnique({ where: { sku: 'BOLT-1' }, select: { id: true, sku: true, onHand: true } });   // only unique fields allowed in `where`
await prisma.product.findFirst({ where: { name: { contains: 'bolt', mode: 'insensitive' } } });                 // any filter, first match
await prisma.product.findMany({
  where: { priceMinor: { gte: 20 }, OR: [{ sku: { startsWith: 'B' } }, { onHand: { gt: 0 } }], NOT: { name: 'x' } },
  orderBy: [{ priceMinor: 'desc' }, { id: 'asc' }],
  take: 20, skip: 0,                                      // offset; or { cursor: { id: 41 }, skip: 1, take: 20 } for keyset
  select: { id: true, sku: true },
});
await prisma.product.findUniqueOrThrow({ where: { id: 999 } });                                                  // throws P2025 if absent
await prisma.product.count({ where: { onHand: 0 } });
```

Filter operators: `equals`, `not`, `in`, `notIn`, `lt/lte/gt/gte`, `contains/startsWith/endsWith` (with `mode: 'insensitive'` → `ILIKE`), combinators `AND`, `OR`, `NOT`, and relation filters `some`, `every`, `none` (`orders: { some: { status: 'paid' } }`).

**Update, delete, upsert**

```ts
await prisma.product.update({ where: { id: 1 }, data: { name: 'Bolt M6', onHand: { decrement: 1 } } });   // atomic increment/decrement in SQL
await prisma.product.updateMany({ where: { id: 1, version: 1 }, data: { version: { increment: 1 } } });   // → { count }  (the optimistic-lock tool)
await prisma.product.delete({ where: { id: 5 } });                                                          // throws P2025 if absent
await prisma.product.upsert({ where: { sku: 'PIN-1' }, create: { sku: 'PIN-1', name: 'Pin', priceMinor: 20 }, update: { priceMinor: 20 } });
```

`update` and `delete` throw `P2025` when the record does not exist (verified), whereas `updateMany`/`deleteMany` return a **count** and never throw for "no match": that makes `updateMany({ where: { id, version } })` the right tool for the optimistic check of Day 41 (I confirmed `count: 1` for the current version and `count: 0` for the stale one). `{ increment }`/`{ decrement }` compile to `SET on_hand = on_hand - $1`, not a read-modify-write.

**Relations: `select` versus `include`, and nested writes**

```ts
// nested create: the order and its lines in one call (and one transaction)
const order = await prisma.order.create({
  data: { customerId, totalMinor: 775, items: { create: [{ productId: 1, quantity: 3, unitPriceMinor: 125 }, { productId: 2, quantity: 10, unitPriceMinor: 40 }] } },
  include: { items: true },
});

// read with relations
await prisma.order.findMany({ include: { items: { include: { product: { select: { sku: true } } } } } });
await prisma.order.findMany({ select: { id: true, items: { select: { quantity: true, product: { select: { sku: true } } } } } });
```

`select` picks exactly the fields (and nested relations) you list and the **result type narrows to it**; `include` returns every scalar field *plus* the listed relations. You cannot use both at the same level. **Prefer `select`**: it fetches only what the endpoint returns and prevents accidentally exposing a column such as `passwordHash` when someone adds it to the model.

**Aggregates**

```ts
await prisma.orderItem.groupBy({ by: ['productId'], _sum: { quantity: true }, orderBy: { productId: 'asc' } });
// → [{ productId: 1, _sum: { quantity: 3 } }, { productId: 2, _sum: { quantity: 10 } }]
await prisma.product.aggregate({ _avg: { priceMinor: true }, _count: true });
```

**Raw SQL**: `` prisma.$queryRaw`select sku, on_hand from products where on_hand >= ${5}` `` (a tagged template: values become bound parameters); `Prisma.sql` and `Prisma.join` build dynamic fragments safely; the `...Unsafe` variants take plain strings and are injection-prone (Day 43).

### Types you get

- `BigInt` columns arrive as JavaScript **`bigint`** (I checked `typeof order.items[0].id === 'bigint'`): they break `JSON.stringify` (Day 18); convert at the boundary.
- `Decimal` columns arrive as `Prisma.Decimal` objects (decimal.js), not numbers.
- `DateTime` arrives as `Date`.
- The model types are available as `import type { Product } from '@prisma/client'`, and helpers like `Prisma.ProductGetPayload<{ select: {...} }>` give the type of a particular `select`. **Keep these types inside the repository** (Day 32, Day 47): services and controllers use your own domain types.

### Errors

Failures throw `PrismaClientKnownRequestError` with a `code`:

| Code | Meaning | Seen in the run |
| ---- | ------- | --------------- |
| `P2002` | Unique constraint violation (`err.meta.target` lists the fields) | `Unique constraint failed on the fields: (`sku`)` for a duplicate SKU |
| `P2025` | A required record was not found (update/delete/`OrThrow`) | `findUniqueOrThrow` and `update` on a missing id |
| `P2003` | Foreign key constraint failed | |
| `P2034` | Transaction failed due to a write conflict or a deadlock (retry it) | |

A **`CHECK` violation is not mapped**: updating `on_hand` below zero threw `PrismaClientUnknownRequestError` with the PostgreSQL error (`code: "23514"`, the constraint name in the message) buried in the text. Prisma has no code for check constraints, so either avoid hitting them (atomic conditional `updateMany` and test the `count`), or detect them by inspecting the error message for `23514` and the constraint name, in one place in the repository. Always catch `Prisma.PrismaClientKnownRequestError` with `instanceof`, then switch on `code`.

### Logging, pool and operations

- Log what runs: `new PrismaClient({ log: [{ emit: 'event', level: 'query' }] })` and `prisma.$on('query', e => …)`. Do this in development to see the SQL each call produces.
- The pool belongs to the client. Its size defaults from the CPU count and is set through the connection string (`?connection_limit=10&pool_timeout=20`). Behind PgBouncer add `pgbouncer=true` (disables prepared statements), as in my test setup.
- After editing the schema run **`npx prisma generate`** (also on `npm install` via `postinstall`, and in the Docker build) or the client types are stale.
- `prisma db pull` introspects an existing database into a schema; `prisma studio` is a data browser for development.

## Code

`src/db/prisma.ts`:

```ts
import { PrismaClient } from '@prisma/client';

export function createPrisma(logQueries: boolean): PrismaClient {
  return new PrismaClient({ log: logQueries ? [{ emit: 'stdout', level: 'query' }, 'warn', 'error'] : ['warn', 'error'] });
}
```

`src/modules/products/products.repository.prisma.ts`:

```ts
import { Prisma, type PrismaClient } from '@prisma/client';

import { AppError, ConflictError } from '../../lib/errors.js';
import type { NewProduct, Product, ProductRepository } from './products.repository.js';

const SELECT = { id: true, sku: true, name: true, priceMinor: true, onHand: true, version: true, createdAt: true, updatedAt: true } as const;

const toProduct = (row: Prisma.ProductGetPayload<{ select: typeof SELECT }>): Product => ({
  ...row,
  createdAt: row.createdAt.toISOString(),
  updatedAt: row.updatedAt.toISOString(),
});

function translate(err: unknown): never {
  if (err instanceof Prisma.PrismaClientKnownRequestError) {
    if (err.code === 'P2002') throw new ConflictError('DUPLICATE_SKU', 'A product with this SKU already exists');
    if (err.code === 'P2003') throw new AppError(409, 'PRODUCT_IN_USE', 'The product is referenced by other records');
  }
  throw err;
}

export class PrismaProductRepository implements ProductRepository {
  constructor(private readonly db: PrismaClient | Prisma.TransactionClient) {}

  async findById(id: number): Promise<Product | undefined> {
    const row = await this.db.product.findUnique({ where: { id }, select: SELECT });
    return row ? toProduct(row) : undefined;
  }

  async findBySku(sku: string): Promise<Product | undefined> {
    const row = await this.db.product.findUnique({ where: { sku }, select: SELECT });
    return row ? toProduct(row) : undefined;
  }

  async insert(input: NewProduct): Promise<Product> {
    try {
      return toProduct(await this.db.product.create({ data: input, select: SELECT }));
    } catch (err) {
      translate(err);
    }
  }

  async update(id: number, patch: Partial<NewProduct>, expectedVersion?: number): Promise<Product | undefined> {
    try {
      const { count } = await this.db.product.updateMany({
        where: { id, ...(expectedVersion === undefined ? {} : { version: expectedVersion }) },
        data: { ...patch, version: { increment: 1 }, updatedAt: new Date() },
      });
      if (count === 1) return this.findById(id);
    } catch (err) {
      translate(err);
    }
    const current = await this.findById(id);
    if (!current) return undefined;
    throw new AppError(412, 'PRECONDITION_FAILED', 'The product was modified by someone else', { details: { currentVersion: current.version } });
  }

  async delete(id: number): Promise<boolean> {
    try {
      return (await this.db.product.deleteMany({ where: { id } })).count > 0;
    } catch (err) {
      translate(err);
    }
  }
}
```

(`updateMany` is used for the update so that "no row matched" is a count of 0 rather than an exception; the version check is part of the `where`.)

## Build (20 min)

**Goal:** describe the Stockroom schema in Prisma, check it against the SQL you wrote by hand, and serve the products API from Prisma.

**Steps**

1. `npm install @prisma/client` and `npm install --save-dev prisma`. Run `npx prisma init --datasource-provider postgresql` (it creates `prisma/schema.prisma` and a `.env` entry: use your `DATABASE_URL` from `.env.example`, never commit `.env`).
2. Write `prisma/schema.prisma` for all seven Stockroom models, mapping to the Day 36–39 table and column names (`@@map`/`@map`), with `@db.Timestamptz(6)`, `@db.Uuid`, the named unique constraints, the indexes of Day 39 and the `onDelete` actions of Day 38. Run `npx prisma validate`.
3. **Compare with your hand-written SQL.** `npx prisma migrate diff --from-empty --to-schema-datamodel prisma/schema.prisma --script > /tmp/prisma-schema.sql` prints the SQL Prisma would create. List every difference from `db/schema.sql` in `notes/day-044.md`: `SERIAL` versus `IDENTITY`, `ON UPDATE CASCADE`, the lowercase-email unique index, all `CHECK` constraints, the `updated_at` trigger. Decide which differences matter (CHECKs and the email index do).
4. Point `DATABASE_URL` at the Docker Postgres you built in Week 6 (do `scripts/db-reset.sh` to load your hand-written schema), then run `npx prisma db pull --print` and compare the introspected schema with the one you wrote. Fix your Prisma schema until the two agree on tables, columns, types and relations.
5. Run `npx prisma generate`. Implement `PrismaProductRepository` (and a `PrismaMovementsRepository` for listing and appending movements), select it with `REPOSITORY=prisma`, and run `node scripts/lab3-check.mjs` against it.
6. Turn on query logging and, for `GET /v1/products?limit=5`, `POST /v1/products` and `PATCH /v1/products/:id`, record the SQL Prisma generates in `notes/day-044.md`.
7. Add the error translation for `P2002`, `P2003`, `P2025` and for the check-constraint case (parse the `23514` error text and the constraint name `products_on_hand_nonneg`). Write a short test script for each.
8. Demonstrate `select` versus `include`: for `GET /v1/orders/:id`, compare the SQL and payload of both, and explain why the repository uses `select`.

**Acceptance criteria**

```bash
npx prisma validate                                                         # The schema ... is valid
npx prisma migrate diff --from-schema-datasource prisma/schema.prisma --to-schema-datamodel prisma/schema.prisma --script   # -- This is an empty migration.   (schema and database agree)
REPOSITORY=prisma npm run dev &
node scripts/lab3-check.mjs                                                 # 10/10
curl -s -X POST localhost:3000/v1/products -H 'Content-Type: application/json' -d '{"sku":"P-1","name":"Prisma","priceMinor":10}' | jq '{id,sku,version}'
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/products -H 'Content-Type: application/json' -d '{"sku":"P-1","name":"again","priceMinor":10}'   # 409 DUPLICATE_SKU (from P2002)
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE localhost:3000/v1/products/1                  # 409 (P2003: referenced by movements), not 500
grep -c "SELECT" notes/day-044.md                                                               # the recorded SQL
```

<details>
<summary>Solution</summary>

The complete schema is the one shown across this lesson; the remaining models:

```prisma
model User {
  id            String         @id @default(uuid()) @db.Uuid
  email         String
  passwordHash  String         @map("password_hash")
  role          String         @default("customer")
  createdAt     DateTime       @default(now()) @map("created_at") @db.Timestamptz(6)
  orders        Order[]
  refreshTokens RefreshToken[]
  movements     StockMovement[]
  @@map("users")
}

model Order {
  id             String          @id @default(uuid()) @db.Uuid
  customerId     String          @map("customer_id") @db.Uuid
  status         String          @default("pending")
  totalMinor     Int             @map("total_minor")
  idempotencyKey String?         @map("idempotency_key")
  createdAt      DateTime        @default(now()) @map("created_at") @db.Timestamptz(6)
  updatedAt      DateTime        @default(now()) @updatedAt @map("updated_at") @db.Timestamptz(6)
  customer       User            @relation(fields: [customerId], references: [id], onDelete: Restrict)
  items          OrderItem[]
  movements      StockMovement[]
  @@unique([customerId, idempotencyKey])
  @@index([customerId, createdAt(sort: Desc)])
  @@map("orders")
}

model StockMovement {
  id        BigInt   @id @default(autoincrement())
  productId Int      @map("product_id")
  delta     Int
  reason    String
  orderId   String?  @map("order_id") @db.Uuid
  createdBy String?  @map("created_by") @db.Uuid
  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz(6)
  product   Product  @relation(fields: [productId], references: [id], onDelete: Restrict)
  order     Order?   @relation(fields: [orderId], references: [id], onDelete: Restrict)
  user      User?    @relation(fields: [createdBy], references: [id], onDelete: SetNull)
  @@index([productId, createdAt(sort: Desc)])
  @@map("stock_movements")
}
```

(`OrderItem` and `RefreshToken` follow the same pattern; I validated this schema with `prisma validate`, generated SQL with `migrate diff`, and ran every client call of this lesson against it.)

Differences you should find in step 3: `SERIAL`/`BIGSERIAL` instead of `GENERATED ALWAYS AS IDENTITY`; `ON UPDATE CASCADE` on foreign keys; `orders_customer_id_idempotency_key_key` as a full unique index instead of the partial one; no `lower(email)` unique index, no `CHECK`s and no `updated_at` trigger (and `@updatedAt` is applied by the *client*, so raw SQL updates would not bump it unless the trigger exists). Keep the CHECKs, the email index and the trigger in your hand-written SQL migration (Day 45).

Check-constraint detection helper:

```ts
export function isCheckViolation(err: unknown, constraint: string): boolean {
  return (
    err instanceof Prisma.PrismaClientUnknownRequestError &&
    err.message.includes('23514') &&
    err.message.includes(constraint)
  );
}
// in the repository: catch -> if (isCheckViolation(err, 'products_on_hand_nonneg')) throw new ConflictError('INSUFFICIENT_STOCK', ...)
```

Matching on message text is brittle; keep it in one function with a test, and prefer designing the update so that the `CHECK` is only the backstop (the conditional `updateMany` returns `count: 0` instead of tripping it).

</details>

## Pitfalls

- **Creating a `PrismaClient` per request or per module.** Each one opens its own pool. One per process.
- **Forgetting `prisma generate`** after changing the schema: stale types, or the client cannot find a model.
- **`include` everywhere**: returns all columns of the parents and children, including fields you never meant to expose. Use `select`.
- **Letting Prisma types leak** into services and controllers: the whole app becomes coupled to the ORM.
- **`DateTime` without `@db.Timestamptz`**: you get `timestamp(3)` without time zone.
- **`BigInt` in responses**: `JSON.stringify` throws; convert.
- **Expecting `@updatedAt` to work for raw SQL or other writers.** It is applied by the Prisma client only.
- **Assuming Prisma maps every database error**: check violations arrive as unknown errors.
- **Relying on schema-only constraints**: `CHECK`, expression indexes and triggers need SQL in migrations, or they do not exist in production (Day 45).
- **`findMany` without `take`**, loading a whole table into memory (and parsing it synchronously, blocking the event loop).
- **Nested `create`/`connect` misuse**: forgetting that nested writes run in a transaction and a failure rolls back the parent too.
- **Using `update` where `updateMany` is needed** for conditional writes (it throws `P2025` instead of returning a count).

## Interview corner

**1. [J] What is an ORM and why use one?**
It maps database tables to objects in the application language, so you query and update through typed methods instead of string SQL, with parameters bound for you. Benefits: productivity, type safety, consistent mapping and migrations; costs: an abstraction that can hide inefficient SQL and limit complex queries, so you must be able to read the generated SQL and use raw queries when needed.
*Follow-up: Prisma versus a query builder?* Prisma generates a client from a schema with strong types and migrations; a query builder (Knex, Kysely) gives you SQL-shaped composition with more control and less magic.

**2. [J] What is the difference between `select` and `include` in Prisma?**
`select` lists exactly which fields (and nested relations) to return and narrows the result type; `include` returns all scalar fields plus the listed relations. I prefer `select` to fetch only what is needed and to avoid exposing fields by accident.
*Follow-up: can you combine them?* Not at the same level of nesting.

**3. [M] How do `update`, `updateMany` and `upsert` differ, and which would you use for optimistic locking?**
`update` targets one record by a unique key and throws `P2025` if it is missing; `updateMany` takes any filter and returns a count, never throwing for no match; `upsert` creates or updates by a unique key. For optimistic locking I use `updateMany({ where: { id, version }, data: { version: { increment: 1 }, … } })` and check `count`.
*Follow-up: what does `{ decrement: 1 }` generate?* `SET on_hand = on_hand - 1`, an atomic update in SQL, not a read-modify-write in the application.

**4. [M] How do you handle database errors from Prisma?**
Catch `Prisma.PrismaClientKnownRequestError` and switch on `code` (`P2002` unique, `P2003` foreign key, `P2025` not found, `P2034` conflict or deadlock to retry), translating to domain errors in the repository. Some errors, such as check constraint violations, surface as unknown request errors containing the PostgreSQL code in the message, so I handle them narrowly or design queries that avoid them.
*Follow-up: where do you do the translation?* Once, in the repository, so services see domain errors only.

**5. [M] What can't you express in `schema.prisma`, and what do you do about it?**
`CHECK` constraints, partial and expression indexes, triggers, identity columns, deferrable constraints and many extension features. They are added as hand-written SQL in the migration files (`prisma migrate dev --create-only`, then edit the SQL), and they must be in version control with the schema change or production will lack them.
*Follow-up: how do you keep the schema file and the database in agreement?* `prisma migrate diff` or a drift check in CI, and never `db push` against anything that reaches production.

**6. [M] Your endpoint returns `Product` rows from Prisma straight to the client. What problems does that create?**
It couples the API contract to the database model (renames and migrations become breaking changes), may expose internal columns (password hashes, internal flags), cannot handle types JSON cannot (`BigInt`, `Decimal`) and spreads Prisma types through the codebase. The repository should map to domain types and the controller to response DTOs.
*Follow-up: is the mapping overhead worth it?* For a small CRUD service you can map trivially; the discipline pays off when the API and the schema evolve independently.

**7. [S] When would you not use Prisma, or use its raw query API?**
When queries need features it models poorly (window functions, recursive CTEs, `FOR UPDATE SKIP LOCKED`, bulk upserts with complex conflict clauses, lateral joins), when the generated SQL for a hot path is inefficient and cannot be shaped (large `include` trees), or for very high-throughput code where a thinner driver is wanted. I keep the ORM for CRUD and use `$queryRaw` with tagged templates for those queries, behind the same repository interface.
*Follow-up: what is the downside of mixing them?* Two mental models and two sets of types; mitigated by confining raw SQL to repositories with tests.

**8. [S] How do you operate Prisma safely in production?**
One client per process, pool sized from the database budget (`connection_limit`), `pool_timeout` set, query timeouts and statement timeouts at the database, `prisma generate` in the build, `migrate deploy` (never `db push`) at release, logging of slow queries, metrics on pool usage and error codes, and a plan for PgBouncer (`pgbouncer=true`, no session features). Engines and versions are pinned and upgraded deliberately because the generated client and the engine must match.
*Follow-up: what breaks if the generated client is stale?* Type errors at build time at best; at run time, queries for fields the database no longer has.

## In a real codebase

This repository is a full Prisma application, and its [prisma/schema.prisma](../../../../prisma/schema.prisma) is the best reference for how the tool is used at scale. The header is the same `generator client { provider = "prisma-client-js" }` and `datasource db { provider = "postgresql"; url = env("DATABASE_URL") }`; the file has 39 models, enums (`FundType`, `SyncRunStatus`, …) that become PostgreSQL enum types, and it uses **plain `DateTime`** (the first migration creates `TIMESTAMP(3)` columns holding UTC values) and **PascalCase table names** with no `@map`, the Prisma defaults, whereas the lab schema maps to `snake_case`. `BigInt` appears for large numbers (`statisticalNav`, `numberOfShares`), which is why [src/lib/serialize-bigint.ts](../../../../src/lib/serialize-bigint.ts) exists. The client is a module-level singleton in [src/lib/prisma.ts](../../../../src/lib/prisma.ts) (`export const prisma = new PrismaClient()`), per the CLAUDE.md rule "Prisma client accessed only from services", and the schema's history lives in `prisma/migrations/` (20 migration folders, the first being `20260915131746_init`), each committed with the change that required it. CLAUDE.md §6 lists what Prisma could not model and the project chose to document instead: for example "`ShareholderAmountChange` backs both `AmountChangesByDate` and `LatestEtfReservedCodeChanges` — a `changeType` enum column disambiguates the two". The service layer calls Prisma directly (no repository interface), so the ORM types do reach the services: a conscious trade-off for a read-mostly analytics service.

## Further reading

- Prisma documentation, Schema reference: https://www.prisma.io/docs/orm/prisma-schema
- Prisma documentation, Client API reference (CRUD, filters, `select`/`include`): https://www.prisma.io/docs/orm/reference/prisma-client-reference
- Prisma documentation, Error reference (`P2002`, `P2025`, ...): https://www.prisma.io/docs/orm/reference/error-reference
