# Day 113: SOLID in services; dependency injection

**Day 113 · Phase 6: Architecture · Week 17 · Level: Senior**

## Goal

By the end of today you can:

- explain each SOLID principle in terms of a backend service (use cases, repositories, adapters, contracts), and say which ones pay for themselves in a Node codebase and which turn into ceremony;
- build a service graph with **constructor injection** and one **composition root**, choose a lifetime for each dependency (singleton, per request, per call), and find a **captive dependency** before it mixes up two users' data;
- say what a DI container adds over manual wiring, what it costs, and when you would choose one.

## Recall (10 min)

1. (Day 111) Why must a service that trusts a gateway-injected identity header still verify it, even behind the gateway?
2. (Day 104) What does a timeout budget propagated through a request look like, and where is it stored while the request runs?
3. (Day 79) How does `AsyncLocalStorage` keep a request id available in code that never receives `req`?

<details>
<summary>Answers</summary>

1. Network isolation can be misconfigured and a compromised neighbour inside the network can send any header. A signature over the header (with a timestamp and the request's method and path), a gateway-minted short JWT or an authenticated hop (mTLS) proves the identity came from the gateway (defence in depth).
2. The edge sets a deadline (`Date.now() + budget`) when the request arrives; every downstream call gets `min(own limit, remaining − margin)` and passes the remainder on (`X-Request-Timeout-Ms`, a gRPC deadline, `statement_timeout`). The deadline lives in the request context, usually an `AbortSignal` in `AsyncLocalStorage` or on `res.locals`.
3. `als.run(store, fn)` binds a store to the asynchronous execution that starts inside `fn`; every callback, promise continuation and timer created from there sees the same store through `als.getStore()`. A middleware calls `run` once per request, so concurrent requests each see their own store.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows, TypeScript 6.0, run with `tsx`. The container in E3 is 40 lines written for the lesson, not a library.

### Why architecture shows up in backend interviews

A service lives for years, and code that runs correctly can still be expensive to change. Three costs grow with time: **changing one rule** touches many files; **testing a rule** needs a database, a network and a clock; **replacing a technology** (payment provider, queue, ORM) means editing business code. Today and the next three days are about keeping those costs low. The tools are old (SOLID dates from the early 2000s, hexagonal architecture from 2005, DDD from 2003). Interviewers ask about them because they show whether you can reason about change and coupling, not because they expect you to recite definitions.

Stockroom already has layers (Day 32: routes → controller → service → repository) and test seams (Day 72: `UnitOfWork`, `Clock`, `IdGenerator` passed into `OrdersService`). This week makes those seams deliberate for the whole application and then looks at the framework itself from the inside.

### SOLID, in service terms

| Principle | The classic statement | What it means in an Express service | The smell when it is broken |
| --------- | --------------------- | ----------------------------------- | --------------------------- |
| **S**ingle responsibility | A module has one reason to change | One *actor* asks for changes to it: pricing rules (sales), stock rules (warehouse), the HTTP shape (API consumers). `OrdersService` should not also format CSV for finance. | A file that changes in every pull request; merge conflicts between teams in one class |
| **O**pen/closed | Open for extension, closed for modification | A new payment provider is a new adapter behind `PaymentGateway`; the use case that charges is not edited | `if (provider === 'stripe') … else if (provider === 'adyen')` inside business code |
| **L**iskov substitution | A subtype must be usable wherever its base type is | Every implementation of a port honours the **same contract**: the in-memory `StockRepository` refuses to go negative exactly like the SQL one; the fake mailer fails the way the real one fails | Tests pass on the fake and production fails on the real adapter (Day 72's contract test exists to catch this) |
| **I**nterface segregation | Clients should not depend on methods they do not use | Small ports shaped by the caller: `ProductPrices.get(ids)` for orders instead of the whole 20-method `ProductRepository` | A test that must stub 15 methods to call one; a change to an unused method recompiles everyone |
| **D**ependency inversion | High-level policy does not depend on low-level detail; both depend on abstractions | The use case defines the port it needs (`StockRepository`) and owns it; the Prisma adapter implements it. Source-code dependencies point **toward** the business rules | `import { prisma } from '../lib/prisma.js'` at the top of a service |

Two clarifications that interviewers like:

- **The S is about people, not functions.** Robert C. Martin restated it as "a module should be responsible to one, and only one, actor". A 400-line class with one actor can be fine; a 40-line function that both prices an order (sales rule) and decides which warehouse ships it (logistics rule) is not.
- **Dependency inversion is not dependency injection.** Inversion is about which way the *source* dependency points: the interface lives next to the policy, and the detail imports it. Injection is a *technique* for handing a concrete object to code at run time. You can inject without inverting (inject a `PrismaClient` directly: the service still depends on Prisma's types) and invert without a container (manual wiring, below).

### Dependency injection: the technique

A class or function **receives** what it needs instead of creating it or reaching for a global:

```ts
// reaches for globals: hard to test, hidden dependencies, import order matters
import { prisma } from '../lib/prisma.js';
import { config } from '../config/env.js';
export async function placeOrder(input: PlaceOrderInput) { /* uses prisma, config, Date.now(), crypto.randomUUID() */ }

// receives them: every dependency is visible in the constructor's type
export class OrdersService {
  constructor(private readonly uow: UnitOfWork, private readonly clock: Clock, private readonly ids: IdGenerator) {}   // Day 72
  async place(input: PlaceOrderInput) { /* uses this.uow, this.clock, this.ids only */ }
}
```

Forms you will meet:

- **Constructor injection** (above): dependencies fixed for the object's lifetime; the default.
- **Function/factory injection**: `export function createOrdersService(deps) { return { placeOrder, cancel } }`. The same idea without classes; closures hold the deps. Equally good in TypeScript.
- **Parameter injection**: a dependency passed per call (`service.cancel(orderId, { actor })`). Right for things that change per call, such as the acting user.
- **Setter/property injection**: assigned after construction. Avoid: the object exists in a half-built state.
- **Service locator** (`container.get('db')` called from inside business code, or reading services from `req.app.locals`): looks like DI but hides the dependencies again and couples every class to the locator. Treat it as an anti-pattern in business code.

### What to inject, and what not to

Inject what **varies**, is **slow**, or is **non-deterministic**: the database and its transactions, other services, queues, the clock, id and random generators, configuration values, the logger. Do not invent a port for pure code: a `Money` class, a Zod schema, a date-formatting function. A port with one implementation that will never change and is not slow (a `StringUtils` interface) is ceremony, not architecture.

### The composition root

All the `new` calls for long-lived objects live in **one place**, as close to the entry point as possible: `src/server.ts` or a `src/composition.ts` it calls. That file reads config, creates the pool, the Redis client and the logger, builds repositories, services and routers, and passes them to `createApp(deps)`. The worker entry point (`src/worker.ts`) has its own root that reuses the same factories. Nothing else in the codebase imports `PrismaClient`, `ioredis` or `process.env`.

```mermaid
flowchart LR
  server[server.ts] --> root[composition.ts]
  root --> cfg[config]
  root --> pool[Prisma / pg pool]
  root --> redis[Redis]
  root --> repos[repositories]
  root --> svc[services / use cases]
  root --> routers[routers]
  routers --> app["createApp(deps)"]
  worker[worker.ts] --> root
```

Benefits you can measure: tests build the same graph with fakes (E1 below); a second app instance with different config can run in one process (the Day 99 two-instance test without two processes); shutdown closes exactly what the root opened, in reverse order (Day 80).

### Module singletons: DI's cheap rival in ESM

An ES module is evaluated once per process and cached; whatever it exports is a process-wide singleton. `export const prisma = new PrismaClient()` is the most common Node pattern, and for a pool it is the correct lifetime. The problems come from **state** and **creation at import time**:

- tests in the same worker share the module's state (E1: the second test fails because the first test's idempotency entry is still there);
- configuration is read when the module is first imported, so a test cannot change it without `vi.resetModules()` and dynamic imports;
- replacing it in a test needs module mocking (`vi.mock`, Day 72), which is hoisted, path-dependent and breaks when the file moves.

A singleton *lifetime* is fine. The problem is a singleton that is *reached for* (imported by business code) instead of *passed in*.

### Lifetimes and the captive dependency

Every dependency has a lifetime:

| Lifetime | Examples in Stockroom | Created |
| -------- | --------------------- | ------- |
| Singleton (process) | config, logger, Prisma client / pg pool, Redis client, HTTP agents, services that hold no request data | once, in the composition root |
| Scoped (per request or per job) | the acting user, request id, deadline, a unit of work / transaction | per request, by middleware |
| Transient (per use) | a builder, a CSV writer | each time it is needed |

The rule: **a longer-lived object must never hold a shorter-lived one.** A singleton that receives the current user in its constructor keeps the *first* user forever: the **captive dependency**. E2 reproduces it: three concurrent requests by alice, bob and carol all audited as alice. It is a data-leak bug, not a style issue, and it passes every single-user test.

Three correct designs:

1. **Pass request data per call** (`audit.record(actor, action)`): explicit and type-checked; the default.
2. **Build the object per request** (a request scope; cheap, see E3: 0.18 µs per scope).
3. **Keep the singleton and read the context from `AsyncLocalStorage`** (Day 79): good for cross-cutting data (request id, logger bindings, deadline). Use it sparingly for business data: a dependency read from ALS is invisible in the signature, which brings back the problem of globals.

### Containers

A DI container (awilix, tsyringe, inversify, NestJS's injector) registers factories by token and builds the graph for you: it resolves dependencies recursively, caches by lifetime, creates child scopes per request and reports cycles. E3 implements the core in 40 lines so you can see there is no magic: a map of factories, a cache per lifetime, a stack for cycle detection.

What you gain: less wiring code in large graphs (hundreds of providers), per-request scopes without hand-written plumbing, uniform lifecycle hooks (`onModuleInit`, disposal).

What you pay:

- **Errors move from compile time to run time.** Manual wiring that forgets a dependency does not compile; a container finds the gap when the token is first resolved, possibly on the first request that needs it.
- **Indirection.** "Where does this object come from?" is answered by registration code or decorators, not by following a call.
- **TypeScript has no runtime types.** Containers that wire "by type" rely on `emitDecoratorMetadata`, which `tsc` and SWC emit and **esbuild-based runners such as `tsx` do not** (Day 118 shows a NestJS controller receiving `undefined` under `tsx`). Containers that wire by explicit token (awilix, `@Inject(Token)`) avoid it.
- Lifetime mistakes still happen: a singleton resolved from inside a request scope can capture scoped dependencies unless the container checks for it.

A sound default for an Express service of Stockroom's size: **manual constructor injection and one composition root**. Reach for a container when the wiring itself becomes the hard part to maintain, or adopt the framework's container (NestJS) wholesale.

### Express 4 vs 5

Nothing about DI differs. One routing detail affects how you pass dependencies: in both versions, routers are plain functions, so the idiomatic way to give a router its services is a factory, `createOrdersRouter({ orders })`, not `req.app.get('ordersService')` (a service locator). The usual async difference applies to the handlers inside: an Express 4 `async` handler that throws needs a wrapper (Day 24).

## Code (20 min)

Install nothing beyond TypeScript and `tsx`. Run with `npx tsx di.ts`.

```ts
// di.ts: three experiments on dependency injection: module singletons in tests, a captive dependency, a tiny container
import { AsyncLocalStorage } from 'node:async_hooks';
import { setTimeout as sleep } from 'node:timers/promises';

console.log('--- E1: a module-level singleton shared by two tests');
{
  // "orders.service.ts" written with module state: the idempotency cache lives at module scope
  const moduleCache = new Map<string, { id: string }>();
  let seq = 0;
  async function placeOrderSingleton(key: string) {
    const hit = moduleCache.get(key); if (hit) return { ...hit, replay: true };
    const order = { id: `o-${++seq}` }; moduleCache.set(key, order); return { ...order, replay: false };
  }
  // the same service with its dependencies passed in
  interface IdempotencyStore { get(k: string): { id: string } | undefined; set(k: string, v: { id: string }): void }
  class OrdersService {
    private seq = 0;
    constructor(private readonly store: IdempotencyStore) {}
    async placeOrder(key: string) {
      const hit = this.store.get(key); if (hit) return { ...hit, replay: true };
      const order = { id: `o-${++this.seq}` }; this.store.set(key, order); return { ...order, replay: false };
    }
  }
  const test = async (name: string, fn: () => Promise<boolean>) => console.log(`  ${(await fn()) ? 'PASS' : 'FAIL'}  ${name}`);
  // two tests that each assume a fresh world; both use the key "k1" (a fixture shared by copy-paste)
  await test('singleton: test A creates order o-1', async () => (await placeOrderSingleton('k1')).id === 'o-1');
  await test('singleton: test B creates a new order for k1', async () => (await placeOrderSingleton('k1')).replay === false);
  await test('injected:  test A creates order o-1', async () => (await new OrdersService(new Map()).placeOrder('k1')).id === 'o-1');
  await test('injected:  test B creates a new order for k1', async () => (await new OrdersService(new Map()).placeOrder('k1')).replay === false);
}

console.log('--- E2: a captive dependency (request data captured by a singleton)');
{
  class RequestContext { constructor(readonly userId: string) {} }
  class AuditLog { constructor(private readonly ctx: RequestContext) {} record(action: string) { return `${this.ctx.userId} ${action}`; } }
  let auditSingleton: AuditLog | undefined;                     // "registered as singleton" by mistake
  const getAudit = (ctx: RequestContext) => (auditSingleton ??= new AuditLog(ctx));
  const handle = async (user: string, action: string, audit: (ctx: RequestContext) => AuditLog) => { const ctx = new RequestContext(user); await sleep(Math.random() * 5); return audit(ctx).record(action); };
  console.log('  singleton audit :', await Promise.all([handle('alice', 'cancel o-1', getAudit), handle('bob', 'cancel o-2', getAudit), handle('carol', 'refund o-3', getAudit)]));
  console.log('  per-request     :', await Promise.all([handle('alice', 'cancel o-1', (c) => new AuditLog(c)), handle('bob', 'cancel o-2', (c) => new AuditLog(c)), handle('carol', 'refund o-3', (c) => new AuditLog(c))]));
  // the third fix: keep the service a singleton and read the context from AsyncLocalStorage (Day 79) when needed
  const als = new AsyncLocalStorage<RequestContext>();
  class AuditLogAls { record(action: string) { return `${als.getStore()?.userId ?? '?'} ${action}`; } }
  const one = new AuditLogAls();
  const viaAls = (u: string, a: string) => als.run(new RequestContext(u), async () => { await sleep(Math.random() * 5); return one.record(a); });
  console.log('  singleton + ALS :', await Promise.all([viaAls('alice', 'cancel o-1'), viaAls('bob', 'cancel o-2'), viaAls('carol', 'refund o-3')]));
}

console.log('--- E3: a 40-line container: lifetimes, scopes and cycle detection');
{
  type Lifetime = 'singleton' | 'scoped' | 'transient';
  type Factory<T> = (c: Container) => T;
  class Container {
    private readonly regs = new Map<string, { factory: Factory<unknown>; lifetime: Lifetime }>();
    private readonly singletons: Map<string, unknown>;
    private readonly scoped = new Map<string, unknown>();
    private readonly resolving: string[] = [];
    constructor(private readonly parent?: Container) { this.singletons = parent?.singletons ?? new Map(); }
    register<T>(token: string, factory: Factory<T>, lifetime: Lifetime = 'singleton') { this.regs.set(token, { factory, lifetime }); return this; }
    createScope() { return new Container(this); }
    private find(token: string): { factory: Factory<unknown>; lifetime: Lifetime } | undefined { return this.regs.get(token) ?? this.parent?.find(token); }
    resolve<T>(token: string): T {
      const reg = this.find(token);
      if (!reg) throw new Error(`No provider for ${token}`);
      const cache = reg.lifetime === 'singleton' ? this.singletons : reg.lifetime === 'scoped' ? this.scoped : null;
      if (cache?.has(token)) return cache.get(token) as T;
      if (this.resolving.includes(token)) throw new Error(`Cycle: ${[...this.resolving, token].join(' -> ')}`);
      this.resolving.push(token);
      try { const v = reg.factory(this) as T; cache?.set(token, v); return v; } finally { this.resolving.pop(); }
    }
  }
  const root = new Container()
    .register('config', () => ({ taxRate: 0.09 }))
    .register('clock', () => ({ now: () => new Date('2026-12-12T10:00:00Z') }))
    .register('requestCtx', () => { throw new Error('requestCtx must be provided by the scope'); }, 'scoped')
    .register('ordersService', (c) => ({ cfg: c.resolve('config'), ctx: c.resolve<{ userId: string }>('requestCtx') }), 'scoped');
  const s1 = root.createScope().register('requestCtx', () => ({ userId: 'alice' }), 'scoped');
  const s2 = root.createScope().register('requestCtx', () => ({ userId: 'bob' }), 'scoped');
  console.log('  scope 1 sees', (s1.resolve('ordersService') as any).ctx.userId, '| scope 2 sees', (s2.resolve('ordersService') as any).ctx.userId, '| same ordersService in one scope:', s1.resolve('ordersService') === s1.resolve('ordersService'), '| config shared by all:', s1.resolve('config') === s2.resolve('config'));
  try { root.resolve('ordersService'); } catch (e) { console.log('   root (no request):', (e as Error).message); }
  const bad = new Container().register('orders', (c) => ({ p: c.resolve('payments') })).register('payments', (c) => ({ o: c.resolve('orders') }));
  try { bad.resolve('orders'); } catch (e) { console.log('  ', (e as Error).message); }
  // cost of a request scope: create it, register the request's context, resolve the service graph
  const N = 200_000;
  const t = performance.now();
  for (let i = 0; i < N; i++) root.createScope().register('requestCtx', () => ({ userId: 'u' }), 'scoped').resolve('ordersService');
  console.log(`   one request scope + resolve: ${((performance.now() - t) / N * 1000).toFixed(2)} µs`);
}
```

Output:

```text
--- E1: a module-level singleton shared by two tests
  PASS  singleton: test A creates order o-1
  FAIL  singleton: test B creates a new order for k1
  PASS  injected:  test A creates order o-1
  PASS  injected:  test B creates a new order for k1
--- E2: a captive dependency (request data captured by a singleton)
  singleton audit : [ 'alice cancel o-1', 'alice cancel o-2', 'alice refund o-3' ]
  per-request     : [ 'alice cancel o-1', 'bob cancel o-2', 'carol refund o-3' ]
  singleton + ALS : [ 'alice cancel o-1', 'bob cancel o-2', 'carol refund o-3' ]
--- E3: a 40-line container: lifetimes, scopes and cycle detection
  scope 1 sees alice | scope 2 sees bob | same ordersService in one scope: true | config shared by all: true
   root (no request): requestCtx must be provided by the scope
   Cycle: orders -> payments -> orders
   one request scope + resolve: 0.17 µs
```

How to read it:

- **E1**: identical tests, different wiring. With module state, test B sees test A's entry and fails; reorder the tests and the other one fails. With the store passed in, every test builds its own world.
- **E2**: the singleton audit log captured the first request's context and attributed bob's and carol's actions to alice. Which user is captured depends on timing, so the bug is not even reproducible. Per-request construction and the ALS variant are both correct.
- **E3**: a container is a map of factories plus caches. Scoped objects are shared within a scope and separate between scopes; a scoped dependency resolved outside a scope fails loudly; a cycle is reported with its path. A scope plus a resolve costs about 0.18 µs, which is negligible next to the 150 µs of server CPU an Express request costs (Day 118).

A composition root for Stockroom looks like this (the shape you build below):

```ts
// src/composition.ts: the only file that creates long-lived objects (paths as in lab/README.md section 6; adapt to yours)
import { PrismaClient } from '@prisma/client';
import { Redis } from 'ioredis';
import type { Config } from './config/env.js';
import { createLogger } from './lib/logger.js';
import { systemClock, uuidIds } from './lib/clock.js';
import { PrismaUnitOfWork } from './modules/orders/prisma-unit-of-work.js';
import { PrismaProductRepository } from './modules/catalog/prisma-product.repository.js';
import { CatalogService } from './modules/catalog/catalog.service.js';
import { OrdersService } from './modules/orders/orders.service.js';
import { createCatalogRouter } from './modules/catalog/catalog.routes.js';
import { createOrdersRouter } from './modules/orders/orders.routes.js';

export function compose(config: Config) {
  const logger = createLogger(config.logLevel);
  const prisma = new PrismaClient({ datasourceUrl: config.databaseUrl });
  const redis = new Redis(config.redisUrl, { lazyConnect: true });

  const catalog = new CatalogService(new PrismaProductRepository(prisma), systemClock);
  const orders = new OrdersService(new PrismaUnitOfWork(prisma), systemClock, uuidIds);   // Day 72's constructor

  return {
    logger,
    routers: { catalog: createCatalogRouter({ catalog }), orders: createOrdersRouter({ orders }) },
    readiness: { prisma, redis },
    async close() { await redis.quit(); await prisma.$disconnect(); },   // reverse order of creation
  };
}
```

## Build (20 min)

**Goal:** every Stockroom service and repository receives its dependencies through its constructor (or factory); one composition root per entry point builds the graph; nothing outside the root and the adapters touches `process.env`, `PrismaClient`, `ioredis`, `Date.now()` or `crypto.randomUUID()`.

**Steps**

1. **Inventory.** `grep -rnE "process\.env|new PrismaClient|new Redis|Date\.now\(\)|randomUUID\(" src` and write the list into `notes/day-113.md`. Each hit is either in an allowed place (config, composition root, an adapter, `lib/clock.ts`) or a task.
2. **Constructors.** Give each service and repository a constructor that takes a typed `deps` object (or a factory function with the same). Ports (`UnitOfWork`, `Clock`, `IdGenerator`, `ProductPrices`, `Mailer`) are defined **next to the code that uses them**, not next to the adapters. Split one wide repository into a narrow port for each caller where a test needed many stubs (interface segregation).
3. **Routers as factories.** `createCatalogRouter({ catalog })`, `createOrdersRouter({ orders })` and so on. `createApp(deps)` (Day 32) receives the routers and the middleware dependencies; it never creates a service.
4. **`src/composition.ts`** builds the graph from `config` (the code above). `src/server.ts`: `loadConfig()` → `compose(config)` → `createApp(deps)` → `listen` → on `SIGTERM`, close the server and then `deps.close()`. `src/worker.ts` uses its own small root that reuses the same factories.
5. **Request-scoped data.** The acting user and the request id are never constructor arguments of a singleton. Pass the actor per call (`orders.cancel(id, actor)`), and keep the request id and the deadline in the Day 79 ALS context.
6. **A test that proves the wiring.** `test/unit/composition.test.ts` builds two complete apps in one process, each from its own `FakeWorld` (Day 72) and its own clock, places the same order on both through `supertest` with no `DATABASE_URL` set, and shows that neither sees the other's state.

**Acceptance criteria**

```bash
grep -rnE "process\.env" src | grep -v "src/config/env.ts"                     # no output
grep -rnE "new PrismaClient|new Redis\(" src | grep -v "src/composition.ts"     # no output
grep -rnE "Date\.now\(\)|randomUUID\(" src/modules                             # no output (they live in lib/clock.ts)
env -u DATABASE_URL -u REDIS_URL npx vitest run test/unit                      # all green: unit tests need no infrastructure
npx tsx src/server.ts & sleep 2
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/health/ready            # 200
curl -s localhost:3000/v1/products -H "Authorization: Bearer $TOKEN" | jq '.items | length'   # same as before today
```

<details>
<summary>Solution notes</summary>

- **`lib/clock.ts`** (Day 71's `Clock` moves here): `export interface Clock { now(): Date }`, `export const systemClock: Clock = { now: () => new Date() }`, `export const uuidIds: IdGenerator = { next: () => crypto.randomUUID() }`. Tests use `fixedClock(iso)` and `sequenceIds()` from Day 72.
- **The composition test**:

```ts
// test/unit/composition.test.ts
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import type { RequestHandler } from 'express';
import { createApp } from '../../src/app.js';
import { OrdersService } from '../../src/modules/orders/orders.service.js';
import { createOrdersRouter } from '../../src/modules/orders/orders.routes.js';
import { FakeWorld, fixedClock, sequenceIds } from '../support/fakes.js';

const asCustomer: RequestHandler = (req, _res, next) => { req.user = { id: 'customer-1', role: 'customer' }; next(); };

function appAt(iso: string) {
  const world = new FakeWorld().addProduct({ id: 1, priceMinor: 125, onHand: 10 });
  const orders = new OrdersService(world.uow(), fixedClock(iso), sequenceIds('ord'));
  return { world, app: createApp({ routers: { orders: createOrdersRouter({ orders }) }, authenticate: asCustomer }) };
}

describe('composition', () => {
  it('two apps in one process share no state', async () => {
    const a = appAt('2026-01-01T00:00:00Z');
    const b = appAt('2026-06-01T00:00:00Z');
    const body = { items: [{ productId: 1, quantity: 2 }] };
    const ra = await request(a.app).post('/v1/orders').set('Idempotency-Key', 'k1').send(body);
    const rb = await request(b.app).post('/v1/orders').set('Idempotency-Key', 'k1').send(body);
    expect([ra.status, rb.status]).toEqual([201, 201]);              // b did not replay a's order
    expect([ra.body.id, rb.body.id]).toEqual(['ord-1', 'ord-1']);     // each app has its own id sequence
    expect([ra.body.createdAt, rb.body.createdAt]).toEqual(['2026-01-01T00:00:00.000Z', '2026-06-01T00:00:00.000Z']);
    expect([a.world.stockOf(1), b.world.stockOf(1)]).toEqual([8, 8]);
  });
});
```

Adapt `createApp`'s dependency names and the response body to your Stockroom; the assertions are the point. With a module-level idempotency cache or id counter anywhere in the path, the second request replays or gets `ord-2`.

- **Close order**: stop accepting requests (`server.close()`), wait for in-flight requests (Day 80), then close what the root opened in reverse order: queue producers, Redis, Prisma. A root that knows what it opened can close it; scattered singletons cannot.
- **What not to convert**: Zod schemas, `Money` (Day 115), pure helpers. Injecting them adds indirection and tests nothing new.

</details>

## Pitfalls

- **A singleton holding request data** (the captive dependency): the actor, a transaction, a `req`. It works in every single-user test and leaks data under concurrency (E2).
- **Business code importing infrastructure singletons** (`import { prisma }` in a service): the service cannot be tested without a database or module mocks, and its real dependencies are invisible.
- **Reading `process.env` at import time** outside the config module: values are frozen at first import, tests cannot change them, and a missing variable fails on the first request that needs it rather than at startup.
- **A service locator in disguise**: `req.app.locals.services.orders`, `container.resolve()` called inside business methods.
- **Interfaces for everything**: a port per class, each with one implementation forever. Ports belong where something varies, is slow or is non-deterministic.
- **Fakes that break the Liskov rule**: an in-memory repository that never conflicts, never throws, returns rows in a different order. Run the same contract tests against the fake and the real adapter (Day 72 and Day 74).
- **Constructors that do work** (connect, query, start timers): constructing the graph should be cheap and side-effect free; connect in an explicit `start()` or lazily, so tests and the composition root stay simple.
- **Containers wired by type under `tsx`/esbuild**: without `emitDecoratorMetadata` the injected value is `undefined` at run time (Day 118).

## Interview corner

**1. [J] What is dependency injection, and why do we use it in a backend service?**
A class or function receives its collaborators (database access, other services, the clock, config) from outside instead of creating them or importing globals. It makes dependencies explicit in the constructor's type, lets tests pass fakes without module mocking, and lets one composition root decide the concrete implementations and their lifetimes.
*Follow-up: is `import { prisma } from './prisma.js'` wrong?* As a lifetime, no: one client per process is right. As a dependency of business code, it hides the dependency and forces module mocking in tests; pass the client (or a repository built on it) in from the composition root.

**2. [J] Explain the single responsibility principle with a backend example.**
A module should have one reason to change, meaning one actor who asks for changes. An `OrdersService` that also builds the finance team's CSV export changes for sales rules and for finance's report format; two teams edit one file and break each other. Split the export into a reporting module that reads orders.
*Follow-up: does that mean small classes?* No. A large class with one actor can be fine; size is not the criterion.

**3. [M] What is the difference between dependency inversion and dependency injection?**
Inversion is about the direction of source dependencies: high-level policy defines the abstraction it needs and owns it; low-level detail implements it, so the arrows point toward the business rules. Injection is the run-time technique of handing a concrete object to the code that uses it. You can inject a `PrismaClient` and still depend on Prisma's types (injection without inversion), and you can invert without a container by wiring manually.
*Follow-up: where does the `StockRepository` interface live?* Next to the use case that needs it (the orders or inventory module), not in the persistence folder.

**4. [M] What is a composition root, and what belongs in it?**
The single place near the entry point that creates the long-lived objects and wires them: config, logger, pools, clients, repositories, services, routers, then `createApp(deps)`. Each entry point (HTTP server, worker, CLI) has its own root that reuses the same factories. It also owns shutdown, closing what it opened in reverse order. Business code never creates infrastructure.
*Follow-up: how do you test the wiring itself?* Build the app from the same factories with fakes in a test and drive it with `supertest`; a smoke test against the real root in CI catches a missing environment variable or adapter.

**5. [M] What is a captive dependency? Give an example and three fixes.**
A longer-lived object holding a shorter-lived one: a singleton audit service constructed with the current request's user keeps the first user forever, so other users' actions are attributed to them (my test: alice, bob and carol all logged as alice). Fixes: pass the actor per call; build the service per request (a request scope); or keep it a singleton and read request context from `AsyncLocalStorage`. Containers with lifetime validation can detect it at startup.
*Follow-up: why is ALS not the default fix?* It hides the dependency from the signature again; it is good for cross-cutting context (request id, deadline, log bindings), less so for business inputs.

**6. [S] Would you use a DI container in a Node/Express service? Defend your answer.**
For a service of a few dozen classes, no: manual constructor injection plus a composition root is type-checked at compile time, has no magic and costs a few dozen lines. Containers pay off when the graph is large (hundreds of providers), when per-request scopes are pervasive, or when the team adopts a framework that has one (NestJS). Their costs: missing registrations become run-time errors, wiring is indirect, wiring by type needs decorator metadata that esbuild-based tools do not emit, and lifetimes can still be misconfigured. If I chose one, I would wire by explicit tokens and validate the graph at startup.
*Follow-up: what does a container actually do?* A map from tokens to factories, a cache per lifetime, child containers for scopes and a resolution stack to detect cycles; about 40 lines for the core.

**7. [S] Your colleague wants an interface in front of every class "for testability". How do you respond?**
Seams belong where something varies, is slow or is non-deterministic: storage, network, queues, time, randomness, configuration. Pure domain code (money, validation, pricing math) is tested directly, and an interface in front of it adds indirection without a second implementation. Too many ports also make navigation and refactoring harder. I would ask for each proposed interface: what is the second implementation, and which test needs it?
*Follow-up: how do you keep fakes honest?* Contract tests that run against both the fake and the real adapter.

**8. [S] Which SOLID principle is most often violated by test doubles, and what is the production symptom?**
Liskov substitution: the fake does not behave like the real implementation under the same contract. It never deadlocks, never returns a serialization failure, sorts differently, accepts negative stock. Tests are green and production fails on the paths the fake made impossible. Contract tests over both implementations, and integration tests against a real database for the concurrency paths, close the gap.
*Follow-up: give a concrete case.* An in-memory unit of work that copies state and commits by assignment has "last writer wins" semantics. Two concurrent orders both succeed against it, while Postgres would make one of them wait or fail.

## In a real codebase

This repository uses the module-singleton style throughout. [src/lib/prisma.ts](../../../../src/lib/prisma.ts) is two lines (`export const prisma = new PrismaClient()`) and about 35 files under `src/modules` import it directly; [src/grpc/client.ts](../../../../src/grpc/client.ts) loads the `.proto` files and creates the three MarketDataHub clients at import time from `config`; the Temporal worker registers activities by importing them all from [src/temporal/activities/index.ts](../../../../src/temporal/activities/index.ts). That is a coherent choice for a service that, by its CLAUDE.md, has no test suite: the lifetimes are right (one client per process) and wiring costs nothing. The trade-off is the one in E1: introducing unit tests later would require module mocking or a refactor towards constructor injection, starting with the services that hold business rules, and configuration read at import time cannot vary between tests. The layering rule in CLAUDE.md (services, never controllers, touch Prisma and gRPC) is the half of dependency inversion that a convention can enforce; the other half, the service owning the interface it depends on, is not used here.

## Further reading

- Robert C. Martin, "The Single Responsibility Principle" (the "one actor" restatement): https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html
- Martin Fowler, "Inversion of Control Containers and the Dependency Injection pattern": https://martinfowler.com/articles/injection.html
- Node.js documentation, `AsyncLocalStorage`: https://nodejs.org/api/async_context.html#class-asynclocalstorage

Next: [Day 114: Clean and hexagonal architecture](day-114-hexagonal-architecture.md)
