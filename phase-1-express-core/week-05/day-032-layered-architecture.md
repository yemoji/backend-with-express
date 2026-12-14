# Day 32: Layered architecture

**Day 32 · Phase 1: Express core · Week 5 · Level: Mid**

## Goal

By the end of today you can:

- name the layers of an Express service (routes, controller, service, repository), what each may and may not do, and which direction dependencies point;
- split a feature into those layers, with the service free of HTTP and the repository behind an interface;
- test a service without a server, and enforce the layering rules with a script.

## Recall (10 min)

1. (Yesterday) Why is `z.coerce.boolean()` wrong for query flags, and what replaces it?
2. (Two days ago) Why does a cursor pagination request need a tie-breaker, and what does it return when the cursor was issued for another sort?
3. (Ten days ago, Day 22) Why must a webhook route get `express.raw()` before a global `express.json()`?

<details>
<summary>Answers</summary>

1. Every non-empty string, including `'false'`, is truthy. Use `z.enum(['true','false']).transform(v => v === 'true')`.
2. A unique key (the id) makes the order total, so equal sort values do not repeat or skip rows; a cursor from another sort gets `422 INVALID_CURSOR`.
3. The body stream can be read once: a prior JSON parser consumes it, so the raw parser sees nothing and the signature cannot be computed over the original bytes.

</details>

## Concept (25 min)

### The problem: everything in the route handler

The first version of every API puts everything in the handler: parse the request, check rules, query the database, shape the response.

```ts
app.post('/orders', async (req, res) => {
  // 60 lines: validation, stock checks, SQL, price calculation, JSON shaping...
});
```

It works, and then it hurts: business rules cannot be tested without making HTTP requests; the same rule is needed from a queue consumer and cannot be reused; changing the database touches every handler; handlers grow past what anyone can review. **Layering** separates concerns so each part can be understood, tested and changed on its own.

### The layers

```text
HTTP request
    │
    ▼
┌─────────────┐   path → controller function. No logic.
│   Routes    │
└──────┬──────┘
       ▼
┌─────────────┐   HTTP in/out: parse and validate input, call ONE service method,
│ Controller  │   choose the status code, shape the response. Knows req/res.
└──────┬──────┘
       ▼
┌─────────────┐   Business rules and orchestration: what the application DOES.
│   Service   │   Plain TypeScript: arguments in, domain objects or errors out.
└──────┬──────┘   Knows nothing about HTTP.
       ▼
┌─────────────┐   Persistence and external systems: SQL, Prisma, gRPC, other APIs.
│ Repository  │   Translates between storage and domain objects. No business rules.
└─────────────┘
```

**The dependency rule:** each layer depends only on the one below it, never on the one above. The controller imports the service; the service imports the repository (an interface); nothing below imports `express`. The project guide in this repository states it as `routes → controller → service → grpc client / prisma`, "never bypass a layer".

| Layer | Does | Must not |
| ----- | ---- | -------- |
| **Routes** | Map `method + path` to a controller function, attach route-level middleware | Contain logic |
| **Controller** | Validate input (Zod), call the service, set status and headers, shape the JSON | Call the repository directly, contain business rules, build SQL |
| **Service** | Enforce business rules (stock cannot go negative, an order can only be cancelled from some states), coordinate repositories and other services, own transactions, raise domain errors | Import `express`, read `req`/`res`, know status codes (or only as part of its error classes), build SQL |
| **Repository** | `findById`, `list`, `create`, `update`, `delete`, queries; map rows to domain types; translate storage errors (unique violation) into domain errors | Contain rules, call services, know about HTTP |

### What each layer buys you

- **Testability.** A service test constructs the service with a fake repository and calls a method: no server, no port, no database, milliseconds. Business rules, which are the most valuable and most changeable part, get tested thoroughly and cheaply.
- **Replaceability.** Moving from the in-memory store to Postgres (Week 6) changes one file (the repository implementation), not the services or controllers. Moving from Express to another framework changes the controllers and routes only.
- **Reuse.** The same service method is called by the HTTP controller, a queue worker and a script.
- **Clear review boundaries.** A change in `products.service.ts` is about business rules; one in `products.controller.ts` is about the API contract.

### Domain objects and DTOs

Three kinds of shape appear:

- **Request DTOs** (what the client sends): the Zod-inferred types from Day 31, belonging to the controller layer.
- **Domain objects** (what the application works with): `Product`, `Order`, with the fields and invariants of the business.
- **Response DTOs** (what the client receives): usually a projection of the domain object (hide internal fields, rename, format dates). For simple resources the domain object *is* the response; the day it stops being, introduce a mapper in the controller (`toProductResponse`).

Keep ORM objects (Prisma models, rows) inside the repository: if `PrismaClient` types leak into services, you cannot change the database layer without touching everything above.

### Where does each concern go?

| Concern | Layer |
| ------- | ----- |
| Syntax and shape of input (types, lengths, formats) | Controller (Zod) |
| Business validation (SKU unique, stock sufficient, valid state transition) | Service |
| Authentication ("who is calling?") | Middleware (before the controller) |
| Authorization ("may this principal do this to this resource?") | Service (it knows the resource), with coarse role checks in middleware |
| Transactions | Service (it knows the unit of work); the repository provides the means (Day 46) |
| Caching | Repository decorator or service, never the controller (Day 51) |
| Pagination parameters | Controller parses; repository applies |
| Error translation (storage → domain) | Repository; domain → HTTP in the error handler |
| Logging of business events | Service, with the request-scoped logger from context (Day 79) |
| Response shaping, status, headers | Controller |

### Dependencies come from outside: wiring

Services receive their collaborators through the **constructor** (dependency injection by hand, Day 113):

```ts
export class ProductsService {
  constructor(
    private readonly repo: ProductRepository,
    private readonly events: StockEvents,
  ) {}
}

// composition root: the one place that knows the concrete classes
const repo = new InMemoryProductRepository();
const service = new ProductsService(repo, events);
const controller = new ProductsController(service);   // or a createProductsRouter(service)
```

No service creates its own repository or imports a global singleton; the **composition root** (`createApp`, or a `container.ts`) builds the object graph. That is what makes the fake-repository test possible.

### Anti-patterns

- **Fat controller**: rules and persistence in handlers. The thing layering exists to prevent.
- **Pass-through service**: `getProduct(id) { return this.repo.get(id) }` for every method and no rules. The layer adds indirection without value. For truly trivial CRUD, accept a thin service, but resist adding layers *only* because the diagram has them; put rules where they belong as soon as they exist.
- **Leaky abstraction**: a repository method that takes an `express.Request`, a service returning a Prisma `Prisma.ProductGetPayload`, a controller issuing SQL.
- **Layer skipping**: controller to repository "just this once". It becomes the norm. The guide's rule exists for this reason.
- **Circular dependencies** between services (`OrdersService` ↔ `ProductsService`): extract the shared piece, or let one depend on an interface of the other (Day 116).
- **A "BaseService/BaseController" inheritance tower**: prefer small functions and composition.
- **God services** of 2,000 lines: split by capability, not by technical layer.

### Pragmatism

For a five-endpoint service, four files per feature can feel heavy. The folder-per-feature layout (`modules/products/…`) keeps the files together, so the cost is small, and the structure pays off the first time a second developer joins or a rule needs a unit test. Adopt it from the start: restructuring a large codebase later is far more expensive than starting with the habit.

## Code

The products feature as layers. `src/modules/products/products.repository.ts` (the interface and domain types):

```ts
export interface Product {
  id: number;
  sku: string;
  name: string;
  priceMinor: number;
  onHand: number;
  createdAt: string;
  updatedAt: string;
}
export type NewProduct = Pick<Product, 'sku' | 'name' | 'priceMinor'>;

export interface ProductRepository {
  findById(id: number): Promise<Product | undefined>;
  findBySku(sku: string): Promise<Product | undefined>;
  list(): Promise<Product[]>;
  insert(input: NewProduct): Promise<Product>;
  update(id: number, patch: Partial<NewProduct>): Promise<Product | undefined>;
  delete(id: number): Promise<boolean>;
}
```

The repository methods are `async` even for the in-memory implementation: the real one (Postgres) is, and callers should not change when it is swapped.

`src/modules/products/products.repository.memory.ts`:

```ts
import type { NewProduct, Product, ProductRepository } from './products.repository.js';

export class InMemoryProductRepository implements ProductRepository {
  private readonly rows = new Map<number, Product>();
  private nextId = 1;

  async findById(id: number): Promise<Product | undefined> { return this.rows.get(id); }
  async findBySku(sku: string): Promise<Product | undefined> { return [...this.rows.values()].find((p) => p.sku === sku); }
  async list(): Promise<Product[]> { return [...this.rows.values()]; }

  async insert(input: NewProduct): Promise<Product> {
    const now = new Date().toISOString();
    const product: Product = { id: this.nextId++, ...input, onHand: 0, createdAt: now, updatedAt: now };
    this.rows.set(product.id, product);
    return product;
  }

  async update(id: number, patch: Partial<NewProduct>): Promise<Product | undefined> {
    const current = this.rows.get(id);
    if (!current) return undefined;
    const next = { ...current, ...patch, updatedAt: new Date().toISOString() };
    this.rows.set(id, next);
    return next;
  }

  async delete(id: number): Promise<boolean> { return this.rows.delete(id); }
}
```

`src/modules/products/products.service.ts`: the rules, no HTTP:

```ts
import { ConflictError, NotFoundError } from '../../lib/errors.js';
import type { NewProduct, Product, ProductRepository } from './products.repository.js';

export class ProductsService {
  constructor(private readonly repo: ProductRepository) {}

  async get(id: number): Promise<Product> {
    const product = await this.repo.findById(id);
    if (!product) throw new NotFoundError('product', id);
    return product;
  }

  list(): Promise<Product[]> {
    return this.repo.list();
  }

  async create(input: NewProduct): Promise<Product> {
    if (await this.repo.findBySku(input.sku)) throw new ConflictError('DUPLICATE_SKU', `SKU ${input.sku} already exists`);
    return this.repo.insert(input);
  }

  async update(id: number, patch: Partial<NewProduct>): Promise<Product> {
    if (patch.sku !== undefined) {
      const other = await this.repo.findBySku(patch.sku);
      if (other && other.id !== id) throw new ConflictError('DUPLICATE_SKU', `SKU ${patch.sku} already exists`);
    }
    const updated = await this.repo.update(id, patch);
    if (!updated) throw new NotFoundError('product', id);
    return updated;
  }

  async remove(id: number): Promise<void> {
    if (!(await this.repo.delete(id))) throw new NotFoundError('product', id);
  }
}
```

(The check-then-insert for SKU uniqueness has a race once the repository awaits real I/O: two requests can both pass the check. The database's `UNIQUE` constraint is the real guarantee, and the repository then translates the violation into `DUPLICATE_SKU`. Day 38 covers invariants in the database.)

`src/modules/products/products.controller.ts`: HTTP only:

```ts
import type { Request, Response } from 'express';

import { parse } from '../../lib/validate.js';
import { idParamsSchema, productCreateSchema, productPatchSchema } from './products.schema.js';
import type { ProductsService } from './products.service.js';

export function productsController(service: ProductsService) {
  return {
    async list(_req: Request, res: Response): Promise<void> {
      res.json({ items: await service.list(), nextCursor: null });
    },
    async get(req: Request, res: Response): Promise<void> {
      const { id } = parse(idParamsSchema, req.params);
      res.json(await service.get(id));
    },
    async create(req: Request, res: Response): Promise<void> {
      const product = await service.create(parse(productCreateSchema, req.body));
      res.status(201).location(`/products/${product.id}`).json(product);
    },
    async patch(req: Request, res: Response): Promise<void> {
      const { id } = parse(idParamsSchema, req.params);
      res.json(await service.update(id, parse(productPatchSchema, req.body)));
    },
    async remove(req: Request, res: Response): Promise<void> {
      const { id } = parse(idParamsSchema, req.params);
      await service.remove(id);
      res.status(204).end();
    },
  };
}
```

`src/modules/products/products.routes.ts`: wiring only:

```ts
import { Router } from 'express';

import type { ProductsService } from './products.service.js';
import { productsController } from './products.controller.js';

export function productsRouter(service: ProductsService): Router {
  const c = productsController(service);
  const router = Router();
  router.get('/', c.list);
  router.post('/', c.create);
  router.get('/:id', c.get);
  router.patch('/:id', c.patch);
  router.delete('/:id', c.remove);
  return router;
}
```

Testing the service without HTTP, `scripts/products-service.test.mjs`:

```js
import assert from 'node:assert/strict';
import { InMemoryProductRepository } from '../src/modules/products/products.repository.memory.ts';
import { ProductsService } from '../src/modules/products/products.service.ts';

const service = new ProductsService(new InMemoryProductRepository());
const a = await service.create({ sku: 'A', name: 'Alpha', priceMinor: 100 });
await assert.rejects(service.create({ sku: 'A', name: 'again', priceMinor: 1 }), { code: 'DUPLICATE_SKU' });
await assert.rejects(service.get(999), { code: 'PRODUCT_NOT_FOUND' });
const b = await service.create({ sku: 'B', name: 'b', priceMinor: 1 });
await assert.rejects(service.update(b.id, { sku: 'A' }), { code: 'DUPLICATE_SKU' });   // taking another product's SKU
await service.update(a.id, { sku: 'A' });                                               // keeping its own SKU is fine
console.log('products service: rules verified without HTTP');
```

## Build (20 min)

**Goal:** restructure Stockroom into layered modules, with the dependency rule enforced by a script.

**Steps**

1. For each feature (`products`, `movements`, `orders`) create `*.routes.ts`, `*.controller.ts`, `*.service.ts`, `*.repository.ts` (interface and types), `*.repository.memory.ts` and `*.schema.ts`. Move the code from `ProductStore`, `OrderService` and the route files accordingly. Stock changes (movements) go through a `MovementsService` that uses a `StockRepository` abstraction for `onHand` + ledger updates in one method (`applyMovement`), so the pair can become one transaction later.
2. Keep events: `StockEvents` is a small `EventEmitter` wrapper (typed, from Day 8) injected into `MovementsService`, which emits `stock-changed` after a successful movement. The `wait-change` route uses `StockEvents`, not the repository.
3. Create the composition root in `src/container.ts`: `buildContainer(config)` returns `{ productsService, movementsService, ordersService, events }`, and `createApp(deps)` receives the container. `server.ts` builds the container and passes it in.
4. Write `scripts/check-layers.mjs`: scan `src/modules/*/` and fail on any violation of these rules:
   - `*.routes.ts` imports only from its own module's `*.controller.ts`, `express` and shared middleware.
   - `*.controller.ts` does not import `*.repository*` and does not import another module's service implementation.
   - `*.service.ts` and `*.repository*.ts` never import `express`, and `*.repository*.ts` never import `*.service.ts` or `*.controller.ts`.
5. Write `scripts/products-service.test.mjs` (above) and a second one for the order rules (all-or-nothing, invalid state transition) using fake repositories only.
6. Check that the HTTP behavior is unchanged: re-run `scripts/lab1-check.mjs`, `lab2-check.mjs` and `orders-check.mjs`.

**Acceptance criteria**

```bash
node scripts/check-layers.mjs                       # layers OK: <n> files checked
echo "import express from 'express';" >> src/modules/products/products.service.ts
node scripts/check-layers.mjs; echo "exit $?"        # reports products.service.ts imports express; exit 1
# remove the line again
npx tsx scripts/products-service.test.mjs           # rules verified without HTTP
npx tsx scripts/orders-service.test.mjs             # all-or-nothing and state-machine rules pass
node scripts/lab1-check.mjs && node scripts/lab2-check.mjs   # HTTP behavior unchanged
npm run typecheck                                    # passes
grep -rn "ProductStore" src | wc -l                  # 0: the god object is gone
```

<details>
<summary>Solution</summary>

`scripts/check-layers.mjs`:

```js
import { readdirSync, readFileSync, statSync } from 'node:fs';
import path from 'node:path';

function* walk(dir) {
  for (const name of readdirSync(dir)) {
    const p = path.join(dir, name);
    if (statSync(p).isDirectory()) yield* walk(p);
    else if (p.endsWith('.ts')) yield p;
  }
}

const rules = [
  { name: 'routes', test: (f) => /\.routes\.ts$/.test(f),
    forbid: [/from '[^']*\.(service|repository)[^']*'/, /from '[^']*\/lib\/validate/, /from 'zod'/],
    message: 'routes may only wire paths to a controller' },
  { name: 'controller', test: (f) => /\.controller\.ts$/.test(f),
    forbid: [/from '[^']*\.repository[^']*'/],
    message: 'controllers must not touch repositories' },
  { name: 'service', test: (f) => /\.service\.ts$/.test(f),
    forbid: [/from 'express'/, /from '[^']*\.controller[^']*'/, /from '[^']*\.routes[^']*'/, /from '[^']*\.repository\.memory[^']*'/],
    message: 'services must not know HTTP, controllers or concrete repositories' },
  { name: 'repository', test: (f) => /\.repository(\.\w+)?\.ts$/.test(f),
    forbid: [/from 'express'/, /from '[^']*\.(service|controller|routes)[^']*'/],
    message: 'repositories must not know services or HTTP' },
];

let violations = 0;
let files = 0;
for (const file of walk('src/modules')) {
  files++;
  const text = readFileSync(file, 'utf8');
  for (const rule of rules.filter((r) => r.test(file))) {
    for (const re of rule.forbid) {
      for (const line of text.split('\n').filter((l) => /^\s*import\b/.test(l) || /^\s*}\s*from\b/.test(l))) {
        if (re.test(line)) { violations++; console.error(`${file}: ${rule.message}\n    ${line.trim()}`); }
      }
    }
  }
}
if (violations > 0) { console.error(`${violations} violation(s)`); process.exit(1); }
console.log(`layers OK: ${files} files checked`);
```

(A line-based scan like this misses multi-line imports; a proper check uses ESLint's `no-restricted-imports` or `dependency-cruiser`; Day 116 returns to enforcing boundaries.)

`src/container.ts`:

```ts
import { EventEmitter } from 'node:events';

export interface StockEventMap { 'stock-changed': [productId: number, onHand: number] }
export class StockEvents extends EventEmitter<StockEventMap> {}

export function buildContainer() {
  const events = new StockEvents();
  const productsRepo = new InMemoryProductRepository();
  const stockRepo = new InMemoryStockRepository(productsRepo);
  const productsService = new ProductsService(productsRepo);
  const movementsService = new MovementsService(stockRepo, events);
  const ordersService = new OrdersService(new InMemoryOrderRepository(), stockRepo, productsRepo, events);
  return { events, productsService, movementsService, ordersService };
}
export type Container = ReturnType<typeof buildContainer>;
```

A unit test of the order rules with a fake stock repository, for the all-or-nothing rule:

```js
const stock = new Map([[1, 5], [2, 1]]);
const fakeStockRepo = {
  available: async (id) => stock.get(id) ?? 0,
  applyMovement: async (id, delta) => { stock.set(id, (stock.get(id) ?? 0) + delta); },
};
// ... construct OrdersService with it and an in-memory order repo
await assert.rejects(service.place({ items: [{ productId: 1, quantity: 2 }, { productId: 2, quantity: 5 }] }), { code: 'INSUFFICIENT_STOCK' });
assert.equal(stock.get(1), 5, 'nothing was changed for product 1');
```

The `StockRepository` abstraction is the seam where, on Day 42, `applyMovement` becomes an SQL transaction that updates `on_hand` and appends to the ledger together.

</details>

## Pitfalls

- **Skipping layers** (controller to repository). It starts as one shortcut and becomes the norm.
- **Passing `req`/`res` into services**, or throwing `HttpError`-style classes with Express types from the service.
- **Business rules in repositories** (a `findAvailableForOrder` that quietly encodes pricing logic). Repositories store and query.
- **Business rules in controllers** (status transitions in `if` blocks in a handler).
- **Leaking ORM types upward.** The first Prisma model type in a service signature couples everything to the ORM.
- **Services that create their own dependencies** (`new PrismaClient()` inside the class). Untestable, and a connection per instance.
- **Pass-through layers with no purpose** and "abstract base" classes that exist because a diagram said so.
- **Cycles between services.** Extract an interface or a shared module.
- **Structure by technical type only** (`controllers/`, `services/`, `repositories/` for the whole app): features are scattered. Group by feature, then by layer.
- **Making the repository interface mirror HTTP** (`handleGetProducts`). It should speak the domain's language.
- **Over-abstracting early:** interfaces for things that will never have a second implementation. Do it where a boundary has a real reason (storage, external services, time and randomness for tests).

## Interview corner

**1. [J] What are the layers of a typical Express backend, and what does each do?**
Routes map paths to controllers; controllers handle HTTP (validate input, call a service, set status codes and shape responses); services hold the business rules and orchestrate; repositories (or data-access modules) talk to the database or external systems. Dependencies flow downward only.
*Follow-up: where does validation of a request body go?* The controller validates shape and types with a schema; the service validates business rules such as "SKU must be unique".

**2. [J] Why not put the database query in the route handler?**
It mixes HTTP concerns with business and persistence logic, so the logic cannot be tested without HTTP, cannot be reused by other entry points, and changing the database touches every handler.
*Follow-up: when is a thin handler acceptable?* A prototype or a one-off script; I still move logic out as soon as a second use or a rule appears.

**3. [M] What is the dependency rule, and how do you enforce it?**
Each layer depends only on layers below it, and inner layers know nothing about outer ones: services must not import `express` or controllers; repositories must not import services. I enforce it by convention and review, and automatically with lint rules (`no-restricted-imports`) or a dependency checker in CI.
*Follow-up: what breaks when it is violated?* Testability and replaceability: a service that imports `express` can only be tested through HTTP, and one that imports Prisma types ties the whole app to Prisma.

**4. [M] How does the layered structure help testing?**
Services are plain classes taking dependencies in their constructor, so unit tests pass fakes and call methods directly, fast and without I/O. Repositories get integration tests against a real database, controllers get HTTP-level tests with `supertest` (Day 73). Each test type targets the layer where its bugs live.
*Follow-up: what do you fake and what not?* Fake the boundaries you don't own (time, randomness, network, payment providers); prefer the real database in repository and integration tests (Day 74) because fakes drift from reality.

**5. [M] Where do transactions belong?**
In the service, because it knows the unit of work ("place an order": order row, items, stock updates, outbox event succeed or fail together). The repository exposes operations that can participate in a transaction (a transaction context or a unit-of-work parameter), and the service decides where it begins and ends.
*Follow-up: why not in the repository?* A repository method sees one aggregate; a business operation often spans several, so only the service can define the boundary.

**6. [S] A service is getting messy: 40 methods, circular imports, controllers calling repositories "for speed". What do you do?**
First stabilize with tests around current behavior, then split by capability and aggregate (orders, inventory, catalogue) with clear public interfaces; break cycles by extracting the shared concept or inverting a dependency behind an interface; remove layer skipping by giving controllers exactly one entry point per use case; introduce boundary checks in CI so the structure cannot erode; then evaluate a modular-monolith layout with explicit module APIs (Day 116). Do it incrementally behind the existing HTTP tests.
*Follow-up: how do you justify the time?* By the incidents and delivery slowdowns it causes, measured (lead time, defect rate), and by doing it with feature work rather than as a separate big project.

**7. [S] Layered or hexagonal (ports and adapters)? What is the difference?**
Classic layering orders code top-down (UI to DB), so the domain depends on the data layer in practice. Hexagonal architecture inverts that: the domain defines **ports** (interfaces for what it needs: repositories, payment gateway, clock), and infrastructure supplies **adapters** that implement them; HTTP, queues and CLIs are also adapters that drive the domain. The dependency arrows point inward to the domain. Today's repository interfaces are the first step of that inversion; Day 114 completes it. Hexagonal costs more indirection and pays off with multiple entry points, many external systems, or a long-lived domain.
*Follow-up: when is plain layering enough?* A service with one transport, one database and moderate rules: add ports only where substitution has value.

**8. [S] How do you handle cross-cutting concerns (auth, logging, transactions, caching) without polluting every layer?**
Middleware for HTTP concerns (request id, authentication, rate limits), a request context via `AsyncLocalStorage` for correlation data used in logs, decorators or wrapper functions around repositories for caching and metrics, a unit-of-work abstraction for transactions, and policies (authorization) expressed as functions called by services. The rule: a cross-cutting concern is added in one place, composed at the composition root, and invisible to business code unless it is a business rule.
*Follow-up: is a decorator around a repository better than caching in the service?* Usually yes: the service stays about rules, and the caching strategy can be changed or disabled without touching it.

## In a real codebase

This repository documents and follows the same layering. CLAUDE.md §4 states: "Dependencies flow one direction only: routes → controller → service → grpc client / prisma", with controllers that "never call gRPC or the DB directly" and services that "know nothing about `req`/`res`". Look at any module, for example `src/modules/profiles/`: `profiles.routes.ts` only maps paths (`profilesRouter.get('/search', profilesController.search)`), `profiles.controller.ts` parses input and shapes the response, `profiles.service.ts` and files such as `profiles.search.ts` and `profiles.bonds.ts` hold the logic, and `profiles.schema.ts` / `profiles.types.ts` hold the Zod schemas and types. The data layer is Prisma, imported from `src/lib/prisma.ts` into services directly (the project rule is "Prisma client accessed only from services"), so there is no repository layer between services and the database. That is a deliberate simplification of the lesson's four layers: for a read-heavy analytics service, the service functions *are* the query layer, and the cost (services are tied to Prisma, tested against a real database rather than a fake) is accepted. The gRPC side does have the thin wrapper layer: `src/grpc/*.client.ts` translate between proto messages and typed objects and throw `AppError`, which is the repository role for an external system. The shared analytics code under `analytics-core/` is a service-level library that endpoints reuse ("never re-implements a metric"), the reuse benefit of the service layer.

## Further reading

- Martin Fowler, "PresentationDomainDataLayering": https://martinfowler.com/bliki/PresentationDomainDataLayering.html
- Alistair Cockburn, "Hexagonal architecture": https://alistair.cockburn.us/hexagonal-architecture/
- Node.js best practices (project structure and layering): https://github.com/goldbergyoni/nodebestpractices
