# Day 114: Clean and hexagonal architecture: ports and adapters; where Express belongs

**Day 114 · Phase 6: Architecture · Week 17 · Level: Senior**

## Goal

By the end of today you can:

- explain hexagonal architecture (ports and adapters) and the dependency rule of clean architecture, and draw Stockroom's order flow as a core with driving and driven sides;
- build a use case that runs unchanged from an Express route, a CLI script and a test, with **Express as one adapter**, and map domain errors to HTTP only at that adapter;
- handle **transactions** across ports with a unit-of-work port, keep network calls outside them, and decide when this architecture is worth its cost and when a layered transaction script is the better choice.

## Recall (10 min)

1. (Day 113) What is the difference between dependency inversion and dependency injection?
2. (Day 100) Why is holding a database transaction open while calling another service over the network dangerous under load?
3. (Day 72) What is a contract test, and which problem of fakes does it solve?

<details>
<summary>Answers</summary>

1. Inversion is about the direction of source dependencies: the policy defines and owns the abstraction, the detail implements it. Injection is the run-time technique of passing a concrete object in. You can inject a concrete `PrismaClient` without inverting anything.
2. The transaction holds a pool connection (and possibly row locks) for the whole duration of the remote call. A slow or hung dependency then exhausts the pool, blocks other transactions waiting on the locks and turns one slow service into a database outage. Hold time, not query time, decides how many connections you need.
3. One suite of assertions about a port's behaviour (for example "reserve never takes stock below zero and changes nothing when short") run against every implementation, the fake and the real adapter. It keeps the fake substitutable, so unit tests that pass on the fake mean something about production.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows, Express 5.3.0, everything in one process and in memory (no database).

### The problem with "layers" alone

Day 32 gave Stockroom layers: routes → controller → service → repository → database. Layers separate *kinds* of code, but in the usual implementation the dependencies all point **downwards to the database**. The service imports the repository class, the repository imports Prisma, and the service's types are Prisma's generated types. The consequences:

- the business rules cannot be compiled, run or tested without the persistence technology;
- a second way in (a queue consumer, a nightly job, a CLI for support staff) either duplicates the logic or calls the HTTP API of its own process;
- the HTTP layer leaks inward: services that throw `res.status(409)`-shaped errors, read `req.user`, or accept a `Request`.

### Hexagonal architecture (ports and adapters)

Alistair Cockburn's idea (2005): put the application **in the middle** and make everything outside it, users and infrastructure alike, talk to it through **ports**, implemented by **adapters**.

```mermaid
flowchart LR
  subgraph driving[Driving side: who calls us]
    http[Express routes]
    cli[CLI script]
    job[Queue consumer / Temporal activity]
    test[Tests]
  end
  subgraph core[Application core]
    uc["Use cases<br/>PlaceOrder, CancelOrder"]
    model["Domain<br/>Order, Money"]
    ports["Driven ports<br/>StockRepository, OrderRepository,<br/>PaymentGateway, Mailer, Clock, UnitOfWork"]
  end
  subgraph driven[Driven side: what we call]
    pg[Prisma / SQL adapters]
    pay[Payment provider HTTP client]
    mail[Mailer: queue or SMTP]
    mem[In-memory adapters for tests]
  end
  http --> uc
  cli --> uc
  job --> uc
  test --> uc
  uc --> model
  uc --> ports
  pg -. implements .-> ports
  pay -. implements .-> ports
  mail -. implements .-> ports
  mem -. implements .-> ports
```

- **Driving (primary) ports** are the application's API: the use cases (`PlaceOrder.execute(command)`). Driving adapters translate an outside protocol into a call: an Express route turns an HTTP request into a command; a queue consumer turns a message into the same command.
- **Driven (secondary) ports** are what the application needs from the world, defined **by the core in its own terms**: `reserve(lines)` and not `prisma.product.updateMany(...)`. Driven adapters implement them with a technology.
- **The dependency rule**: source code dependencies point inward only. The core imports nothing from Express, Prisma, ioredis or `process.env`. Adapters import the core.

**Clean architecture** (Robert C. Martin, 2012) and the **onion architecture** (Jeffrey Palermo, 2008) draw the same idea as concentric rings: entities in the centre, then use cases, then interface adapters, then frameworks and drivers, with dependencies pointing inward. The vocabulary differs; the rule is the same. In an interview, saying that and naming the dependency rule is worth more than distinguishing the three diagrams.

### Where Express belongs

Express is a **driving adapter**. Its job in a route handler is exactly four steps:

1. **Parse and validate the shape** of the input (Zod, Day 31): types, required fields, sizes. That is protocol work.
2. **Build a command** from it plus the authenticated actor (`{ customerId: req.user.id, lines }`).
3. **Call the use case.**
4. **Map the result or the error to HTTP**: `201` + `Location`, or `409 OUT_OF_STOCK`, `402 PAYMENT_DECLINED`, `422 VALIDATION_ERROR`.

Business **invariants** (an order has 1 to 50 lines, stock never goes negative, a paid order cannot be changed) live in the core, because a CLI or a queue consumer must not be able to bypass them. Duplicating a check at the edge for a better error message is fine; *moving* it there is not.

The error mapping is the visible test of the boundary. In a strict hexagonal design, domain errors are plain classes (`OutOfStock`, `PaymentDeclined`) with no status code, and one table in the HTTP adapter maps them (E1's error middleware). The Day 72 `AppError(statusCode, code, message)` thrown from services is a pragmatic compromise many Express codebases make: the core knows one HTTP detail. It costs little while HTTP is the only driver; when a queue consumer arrives it starts to look odd ("a 409 from a message handler?").

### Transactions across ports: the unit of work

Use cases often need several repositories in one transaction: reserve stock **and** insert the order **and** append the outbox row (Day 72). If each repository is an independent port, where does `BEGIN` go? Not into the use case as SQL. The standard answer is a **unit-of-work port**:

```ts
interface UnitOfWork { run<T>(work: (tx: { stock: StockRepository; orders: OrderRepository }) => Promise<T>): Promise<T> }
```

The Prisma adapter implements `run` with `prisma.$transaction(async (tx) => work(reposBoundTo(tx)))`; the in-memory adapter copies state and commits by assignment. The use case only knows that everything inside `run` is atomic.

Two rules come with it:

- **No network calls inside `run`.** E1 first authorized the payment inside the transaction. It was correct in memory and would be a pool-exhaustion bug against Postgres (Day 100): the transaction, its connection and its row locks would be held for as long as the payment provider took. The final version commits the reservation, calls the gateway **after** the commit, and on a decline **compensates** in a second transaction (releases the stock, marks the order cancelled). E1 shows the compensation leaving stock and status consistent.
- **The gap between the commit and the compensation is real.** If the process dies after the commit and before the payment answer, the order stays `pending` with stock reserved. You need a recovery path: a job that expires unpaid pending orders (Day 86), or the outbox and saga of Day 123. Interviewers like to ask exactly this.

### What it costs, and when it pays

| Cost | What it looks like |
| ---- | ------------------ |
| More types and mapping | HTTP DTO → command → domain object → persistence row and back. Every field added touches several files. |
| Leaky ports | ORM features are hard to hide: eager loading (`include`), locking (`FOR UPDATE`), cursors, bulk operations, transactions. A port that tries to be generic (`find(criteria)`) becomes a worse query language. |
| Indirection | "Where is this implemented?" needs the composition root (Day 113). |
| Fakes that lie | The in-memory unit of work in E1 has "last writer wins" semantics: two concurrent `run`s both copy and both assign. Concurrency still needs integration tests on Postgres (Day 74). |

| It pays when | It does not pay when |
| ------------ | -------------------- |
| Business rules are rich and long-lived (orders, payments, pricing, entitlements) | The service is mostly CRUD over a schema: validation, insert, select |
| There are several drivers: HTTP, queue consumers, scheduled jobs, CLIs | HTTP is and will remain the only way in |
| A technology is likely to change (payment provider, email provider, search) | The "replaceable" dependency is the database, which you will realistically never replace |
| Fast unit tests of the rules matter: E1 measured about 50 µs per order through the use case vs about 900 µs through Express and HTTP, roughly 18× | The logic is thin enough that an integration test per route covers it |

A pragmatic split many teams use: **hexagonal for writes, thin for reads**. Commands go through use cases and the domain (where the invariants are). Queries (lists, reports, dashboards) go straight from a query service to SQL and return DTOs, because there is no invariant to protect and the ORM or SQL is the best query language you have. This is the light version of CQRS; the full version (separate read models updated from events) comes on Day 124.

### Express 4 vs 5

The adapter is where the version shows. In Express 5 the async route in E1 can `await placeOrder.execute(...)` and let `OutOfStock` propagate to the error middleware. In Express 4 the same rejected promise never reaches it (the request hangs and `unhandledRejection` fires, Day 24) unless you wrap the handler or use a helper such as `express-async-errors`. Everything inside the core is identical in both, which is part of the point.

## Code (20 min)

Install: `npm i express` and `npm i -D typescript tsx @types/node @types/express`. Run with `npx tsx hex.ts`.

```ts
// hex.ts: one use case (place an order), its ports, in-memory adapters, and three drivers: HTTP (Express), CLI, a test
import express from 'express';
import http from 'node:http';

// ---------------- the application core: no Express, no SQL, no env ----------------
type Line = { productId: number; quantity: number };
interface StockRepository {                        // driven port: what the use case needs from storage
  reserve(lines: Line[]): Promise<{ ok: true } | { ok: false; productId: number; available: number }>;
  release(lines: Line[]): Promise<void>;
}
type Order = { id: string; customerId: string; lines: Line[]; status: 'pending' | 'cancelled' };
interface OrderRepository { save(o: Order): Promise<void>; get(id: string): Promise<Order | undefined> }
interface PaymentGateway { authorize(orderId: string, amountMinor: number): Promise<'authorized' | 'declined'> }
interface UnitOfWork { run<T>(work: (tx: { stock: StockRepository; orders: OrderRepository }) => Promise<T>): Promise<T> }
interface Clock { now(): Date }
interface Ids { next(): string }

class OutOfStock extends Error { constructor(readonly productId: number, readonly available: number) { super(`Product ${productId}: only ${available} left`); } }
class PaymentDeclined extends Error {}

class PlaceOrder {                                 // driving port = this class's execute()
  constructor(private readonly deps: { uow: UnitOfWork; payments: PaymentGateway; ids: Ids; clock: Clock }) {}
  async execute(cmd: { customerId: string; lines: Line[] }) {
    const id = this.deps.ids.next();
    await this.deps.uow.run(async ({ stock, orders }) => {           // 1. stock + order commit together or not at all
      const r = await stock.reserve(cmd.lines);
      if (!r.ok) throw new OutOfStock(r.productId, r.available);
      await orders.save({ id, customerId: cmd.customerId, lines: cmd.lines, status: 'pending' });
    });
    // 2. the network call happens AFTER the commit: never hold a transaction open across another service
    if ((await this.deps.payments.authorize(id, 100 * cmd.lines.length)) === 'declined') {
      await this.deps.uow.run(async ({ stock, orders }) => {         // 3. compensate in a second transaction
        await stock.release(cmd.lines);
        await orders.save({ id, customerId: cmd.customerId, lines: cmd.lines, status: 'cancelled' });
      });
      throw new PaymentDeclined(`Order ${id}: payment declined`);
    }
    return { id, createdAt: this.deps.clock.now().toISOString() };
  }
}

// ---------------- driven adapters: in memory (Postgres ones would implement the same ports) ----------------
class InMemoryDb {
  stock = new Map<number, number>([[1, 10], [2, 1]]);
  orders = new Map<string, Order>();
}
class InMemoryUnitOfWork implements UnitOfWork {
  constructor(private readonly db: InMemoryDb) {}
  async run<T>(work: (tx: { stock: StockRepository; orders: OrderRepository }) => Promise<T>): Promise<T> {
    const stock = new Map(this.db.stock); const orders = new Map(this.db.orders);   // a private copy = the "transaction"
    const result = await work({
      stock: {
        async reserve(lines) {                     // line by line, like one UPDATE ... WHERE on_hand >= $q per line
          for (const l of lines) {
            const a = stock.get(l.productId) ?? 0;
            if (a < l.quantity) return { ok: false, productId: l.productId, available: a };
            stock.set(l.productId, a - l.quantity);
          }
          return { ok: true };
        },
        async release(lines) { for (const l of lines) stock.set(l.productId, (stock.get(l.productId) ?? 0) + l.quantity); },
      },
      orders: { async save(o) { orders.set(o.id, o); }, async get(id) { return orders.get(id) as Order | undefined; } },
    });
    this.db.stock = stock; this.db.orders = orders;                                   // "commit" only if work did not throw
    return result;
  }
}
const fakePayments = (answer: 'authorized' | 'declined'): PaymentGateway => ({ authorize: async () => answer });
const seqIds = (): Ids => { let n = 0; return { next: () => `o-${++n}` }; };
const fixedClock: Clock = { now: () => new Date('2026-12-12T10:00:00Z') };

// ---------------- driving adapter 1: HTTP (the only place that knows Express) ----------------
function httpAdapter(placeOrder: PlaceOrder) {
  const app = express();
  app.use(express.json());
  app.post('/v1/orders', async (req, res) => {
    const out = await placeOrder.execute({ customerId: String(req.get('x-user-id')), lines: req.body.lines });
    res.status(201).location(`/v1/orders/${out.id}`).json(out);
  });
  app.use((err: Error, _req: express.Request, res: express.Response, _n: express.NextFunction) => {
    if (err instanceof OutOfStock) { res.status(409).json({ error: { code: 'OUT_OF_STOCK', message: err.message, details: { productId: err.productId, available: err.available } } }); return; }
    if (err instanceof PaymentDeclined) { res.status(402).json({ error: { code: 'PAYMENT_DECLINED', message: err.message, details: null } }); return; }
    res.status(500).json({ error: { code: 'INTERNAL', message: 'Internal error', details: null } });
  });
  return app;
}

// ---------------- wire it (the composition root) and drive it three ways ----------------
const db = new InMemoryDb();
const core = new PlaceOrder({ uow: new InMemoryUnitOfWork(db), payments: fakePayments('authorized'), ids: seqIds(), clock: fixedClock });
const server = http.createServer(httpAdapter(core)).listen(0);
const url = `http://127.0.0.1:${(server.address() as { port: number }).port}/v1/orders`;
const post = async (lines: Line[]) => { const r = await fetch(url, { method: 'POST', headers: { 'content-type': 'application/json', 'x-user-id': 'alice' }, body: JSON.stringify({ lines }) }); return `${r.status} ${await r.text()}`; };

console.log('--- driver 1: HTTP');
console.log(' ', await post([{ productId: 1, quantity: 2 }]));
console.log(' ', await post([{ productId: 1, quantity: 1 }, { productId: 2, quantity: 5 }]));
console.log('  stock after:', Object.fromEntries(db.stock));

console.log('--- driver 2: a CLI command, same core, no HTTP');
console.log(' ', await core.execute({ customerId: 'ops-script', lines: [{ productId: 2, quantity: 1 }] }));

console.log('--- payment declined after the commit: compensated in a second transaction');
const db2 = new InMemoryDb();
const declining = new PlaceOrder({ uow: new InMemoryUnitOfWork(db2), payments: fakePayments('declined'), ids: seqIds(), clock: fixedClock });
try { await declining.execute({ customerId: 'bob', lines: [{ productId: 1, quantity: 3 }] }); } catch (e) { console.log('  threw', (e as Error).constructor.name); }
console.log('  stock after:', Object.fromEntries(db2.stock), 'order:', db2.orders.get('o-1')?.status);

console.log('--- driver 3: tests. 2,000 orders through the use case vs through HTTP (both in memory)');
{
  const fresh = () => { const d = new InMemoryDb(); d.stock.set(1, 1e9); return new PlaceOrder({ uow: new InMemoryUnitOfWork(d), payments: fakePayments('authorized'), ids: seqIds(), clock: fixedClock }); };
  const uc = fresh();
  let t = performance.now();
  for (let i = 0; i < 2000; i++) await uc.execute({ customerId: 'c', lines: [{ productId: 1, quantity: 1 }] });
  const direct = performance.now() - t;
  const s2 = http.createServer(httpAdapter(fresh())).listen(0);
  const u2 = `http://127.0.0.1:${(s2.address() as { port: number }).port}/v1/orders`;
  t = performance.now();
  for (let i = 0; i < 2000; i++) await (await fetch(u2, { method: 'POST', headers: { 'content-type': 'application/json', 'x-user-id': 'c' }, body: '{"lines":[{"productId":1,"quantity":1}]}' })).text();
  const viaHttp = performance.now() - t;
  console.log(`  use case directly: ${direct.toFixed(0)} ms (${(direct / 2000 * 1000).toFixed(0)} µs each); through Express + HTTP: ${viaHttp.toFixed(0)} ms (${(viaHttp / 2000 * 1000).toFixed(0)} µs each)`);
  s2.close();
}
server.close();
```

Output (the timing line varies by a few percent between runs):

```text
--- driver 1: HTTP
  201 {"id":"o-1","createdAt":"2026-12-12T10:00:00.000Z"}
  409 {"error":{"code":"OUT_OF_STOCK","message":"Product 2: only 1 left","details":{"productId":2,"available":1}}}
  stock after: { '1': 8, '2': 1 }
--- driver 2: a CLI command, same core, no HTTP
  { id: 'o-3', createdAt: '2026-12-12T10:00:00.000Z' }
--- payment declined after the commit: compensated in a second transaction
  threw PaymentDeclined
  stock after: { '1': 10, '2': 1 } order: cancelled
--- driver 3: tests. 2,000 orders through the use case vs through HTTP (both in memory)
  use case directly: 100 ms (50 µs each); through Express + HTTP: 1841 ms (920 µs each)
```

What to notice:

- **Driver 1**: the second order fails on its second line *after* the first line's reservation was made inside the unit of work; stock of product 1 is 8 afterwards, not 7, because the whole unit was discarded.
- **Driver 2**: the same `PlaceOrder` instance serves a script with no HTTP at all. Its id is `o-3` because the failed order consumed `o-2`: id generators are not transactional, so do not expect gap-free ids (the same is true of Postgres sequences).
- **The decline path**: the payment call happens after the commit, and a second transaction undoes the reservation. Stock is back at 10 and the order is `cancelled`, not deleted: the record of what happened is kept.
- **Driver 3**: 2,000 orders through the use case directly took about 100 ms; through Express, JSON parsing and a local HTTP round trip, about 1.8 s. The rules are the same; the difference is how many of your 1,500 unit tests you can afford to run on every save.

## Build (20 min)

**Goal:** in Stockroom, placing and cancelling orders are use cases with ports for stock, orders, payments and mail; Express routes, a CLI script and the tests are three drivers of the same code; the core imports nothing from Express, Prisma or ioredis.

**Steps**

1. **Lay out the orders module** (paths are a suggestion; keep the names you already have where they fit):

```text
src/modules/orders/
  domain/            errors.ts (OutOfStock, PaymentDeclined, ...: no status codes)
  application/       place-order.ts, cancel-order.ts, ports.ts (StockRepository, OrderRepository, PaymentGateway, Mailer, UnitOfWork)
  adapters/          prisma-unit-of-work.ts, prisma-stock.repository.ts, stub-payment-gateway.ts, queue-mailer.ts
  orders.routes.ts   the HTTP adapter: Zod schema, command, use case call, error mapping
```

2. **Ports in the core's language.** `PaymentGateway.createIntent({ orderId, amountMinor, currency }): Promise<{ intentId: string } | { declined: true; reason: string }>`; `Mailer.send(message: { to: string; template: 'order-placed' | 'order-cancelled'; data: Record<string, unknown> })`. No Prisma, HTTP or BullMQ type appears in `ports.ts`.
3. **Adapters.** `PrismaUnitOfWork` wraps `prisma.$transaction` and hands the work function repositories bound to `tx` (from Day 72 and Day 74). `StubPaymentGateway` declines any amount whose last two digits are `13` and accepts the rest (the real HTTP client with timeouts and a breaker arrives on Day 125). `QueueMailer` enqueues the Day 85 confirmation job; `LogMailer` logs instead (used by the CLI).
4. **The use case** keeps reserve + insert + outbox in one `uow.run`, calls `payments.createIntent` after the commit, and on a decline compensates in a second `uow.run` (a `cancellation` stock movement per line, status `cancelled`) and throws `PaymentDeclined`. It sends mail through the port after the outcome is known.
5. **The HTTP adapter** maps errors with one table: `OutOfStock` → `409 OUT_OF_STOCK`, `PaymentDeclined` → `402 PAYMENT_DECLINED`, `ProductNotFound` → `404`, domain validation → `422`; anything else falls through to the Day 25 handler.
6. **A second driver.** `scripts/place-order.ts --customer <uuid> --product <id> --qty <n>` builds the graph with the composition root (Day 113) and `LogMailer`, calls `PlaceOrder`, prints the result as JSON, and exits non-zero on a domain error.
7. **Enforce the rule.** Add to `eslint.config.js` a `no-restricted-imports` block for `src/modules/*/application/**` and `src/modules/*/domain/**` that forbids `express`, `@prisma/client`, `ioredis` and `bullmq`.

**Acceptance criteria**

```bash
npx eslint src/modules/orders                                                   # clean; then add `import express from 'express'` to place-order.ts: it fails
env -u DATABASE_URL npx vitest run test/unit/place-order.test.ts                 # the use-case tests need no database
curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $CUSTOMER" -H 'Idempotency-Key: k-114-1' \
  -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":1}]}' -w '\n%{http_code}\n'   # 201
curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $CUSTOMER" -H 'Idempotency-Key: k-114-2' \
  -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":99999}]}' | jq .error.code  # "OUT_OF_STOCK" (409)
npx tsx scripts/place-order.ts --customer "$CUSTOMER_ID" --product 1 --qty 1     # prints {"id":"...","status":"pending",...}
```

Then make a declined order: set product 1's price so that the total ends in `13` (for example `priceMinor` 113 and quantity 1), place it, and check that the response is `402 PAYMENT_DECLINED`, the order exists with status `cancelled`, `on_hand` is unchanged and the stock ledger has a `cancellation` movement matching the `order` movement.

<details>
<summary>Solution notes</summary>

- **The HTTP adapter**:

```ts
// src/modules/orders/orders.routes.ts
import { Router, type ErrorRequestHandler } from 'express';
import { z } from 'zod';
import type { PlaceOrder } from './application/place-order.js';
import { OutOfStock, PaymentDeclined, ProductNotFound, OrderRuleViolation } from './domain/errors.js';

const body = z.object({ items: z.array(z.object({ productId: z.number().int().positive(), quantity: z.number().int().positive() })).min(1).max(50) });

export function createOrdersRouter(deps: { placeOrder: PlaceOrder }) {
  const r = Router();
  r.post('/', async (req, res) => {
    const input = body.parse(req.body);                                     // shape only; rules live in the core
    const key = req.get('Idempotency-Key');
    if (!key) { res.status(400).json({ error: { code: 'IDEMPOTENCY_KEY_REQUIRED', message: 'Idempotency-Key header is required', details: null } }); return; }
    const out = await deps.placeOrder.execute({ customerId: req.user!.id, idempotencyKey: key, items: input.items });
    res.status(out.replayed ? 200 : 201).location(`/v1/orders/${out.order.id}`).json(out.order);
  });
  r.use(mapDomainErrors);
  return r;
}

const mapDomainErrors: ErrorRequestHandler = (err, _req, res, next) => {
  const send = (status: number, code: string, details: unknown = null) => res.status(status).json({ error: { code, message: err.message, details } });
  if (err instanceof OutOfStock) return send(409, 'OUT_OF_STOCK', { productId: err.productId });
  if (err instanceof PaymentDeclined) return send(402, 'PAYMENT_DECLINED');
  if (err instanceof ProductNotFound) return send(404, 'PRODUCT_NOT_FOUND');
  if (err instanceof OrderRuleViolation) return send(422, err.code);
  next(err);                                                                // Zod errors and the rest: the Day 25 handler
};
```

- **The ESLint block**:

```js
{
  files: ['src/modules/*/application/**/*.ts', 'src/modules/*/domain/**/*.ts'],
  rules: { 'no-restricted-imports': ['error', { paths: ['express', '@prisma/client', 'ioredis', 'bullmq'].map((name) => ({ name, message: 'The core must not depend on a framework or driver; add a port.' })) }] },
}
```

- **`402` or `409` for a declined payment?** `402 Payment Required` is reserved by RFC 9110 "for future use" but widely used by payment APIs for declines; `409` or `422` are also defensible. Pick one, document it in `openapi.yaml`, and keep it stable.
- **Idempotency and compensation**: a retry with the same `Idempotency-Key` after a decline must return the same `402` result (store the outcome with the key, Day 34), not reserve stock again.
- **Reads stay thin**: `GET /v1/orders` can keep its Day 46 query directly over Prisma; it protects no invariant.

</details>

## Pitfalls

- **Ports shaped like the ORM** (`findMany(where, include, orderBy)`): the core now depends on Prisma's model in disguise, and the fake has to reimplement Prisma.
- **Adapters that leak types inward**: a repository returning Prisma's generated types or `Prisma.Decimal`; a use case that receives `Request`.
- **Business rules in the route handler** because "it was easy to check there": the CLI and the queue consumer bypass them.
- **Network calls inside the unit of work**: one slow dependency holds connections and locks (Day 100).
- **No recovery for the gap between commit and compensation**: pending orders that hold stock forever after a crash.
- **Hexagonal ceremony for CRUD**: four files and two mappings to save a row with no rules. Use a transaction script there.
- **Generic repositories** (`Repository<T>` with `find/save/delete`) used as ports: they express the storage, not what the use case needs.
- **Believing the fake about concurrency**: in-memory units of work do not lock; concurrency bugs only show against the real database.

## Interview corner

**1. [J] What problem does hexagonal architecture solve?**
It keeps business rules independent of the technologies around them. The core (use cases and domain) talks to the outside only through ports it defines; adapters implement those ports for HTTP, databases, queues and third-party APIs. The rules can be tested without infrastructure, reused from several entry points, and a technology can change without editing them.
*Follow-up: what is a port vs an adapter?* A port is an interface owned by the core (`StockRepository`, or the use case's own API); an adapter is an implementation for a specific technology (Prisma, an Express route, an HTTP client).

**2. [J] Where does Express belong in a clean architecture?**
At the edge, as a driving adapter. A route parses and validates the request shape, builds a command with the authenticated actor, calls the use case, and maps the result or domain error to a status code and body. Business invariants stay in the core, so another driver cannot bypass them.
*Follow-up: where does Zod validation go?* Shape validation at the adapter; rules that are true whoever calls (order line limits, stock) in the core.

**3. [M] What is the dependency rule, and how do you enforce it in a TypeScript project?**
Source dependencies point inward only: the domain imports nothing, use cases import the domain and their own ports, adapters import the core, and only the composition root imports everything. Enforce it with lint rules (`no-restricted-imports` for framework packages inside `domain/` and `application/`, a boundary rule for cross-module imports, Day 116) and review; TypeScript project references can make it a compile error.
*Follow-up: what about types like `Date` or `Buffer`?* Platform types are fine; the rule is about frameworks, drivers and infrastructure.

**4. [M] How do you run a transaction across several repositories without leaking SQL into the use case?**
With a unit-of-work port: `uow.run(async (repos) => { ... })`. The Prisma adapter implements it with `$transaction` and gives the callback repositories bound to the transaction client; a fake implements it by snapshotting and restoring state. The use case knows only that the block is atomic. Keep remote calls outside it, and compensate in a second transaction if a later step fails.
*Follow-up: what is the risk of the fake?* It usually does not model locking or isolation, so concurrency bugs pass unit tests; keep integration tests against Postgres for those paths.

**5. [M] A payment authorization fails after you reserved stock. Walk me through a correct design.**
Reserve stock and insert the order (and an outbox row) in one transaction and commit; call the payment provider outside the transaction with a timeout; on a decline, run a compensating transaction that returns stock through a cancellation movement and marks the order cancelled; make the whole operation idempotent by key so a retry returns the stored outcome. Add a recovery path for crashes between the steps, for example a job that expires pending orders older than N minutes, or an outbox-driven saga.
*Follow-up: why not one transaction around everything?* It holds a connection and row locks for the duration of a remote call; under load that exhausts the pool and blocks other orders for the same products.

**6. [S] When would you not use hexagonal architecture?**
For services that are mostly CRUD with few rules, a single driver, and a team that changes them quickly. There the mapping layers, ports and fakes cost more than they save, and a layered transaction script with integration tests per route is simpler and just as safe. Often the right answer is mixed: ports and use cases for the write paths with rules (orders, payments), thin query services for reads and reports.
*Follow-up: how do you avoid the opposite mistake?* Introduce a port when a second implementation or a slow, non-deterministic dependency appears, not in advance.

**7. [S] Your team's repositories return Prisma types and the services import Prisma's error classes. Is that a problem? What would you change, in which order?**
It couples every service to the ORM: tests need a database or deep mocks, and an ORM upgrade touches business code. I would not rewrite everything. First, translate persistence errors at the repository boundary (unique violation → `DuplicateSku`, serialization failure → retryable error). Then, for the modules with real rules, define ports in domain terms and map rows to domain types in the adapter. Leave read-only query paths as they are.
*Follow-up: how do you know it worked?* The core's unit tests run without `DATABASE_URL`, and a lint rule forbids `@prisma/client` imports outside adapters.

**8. [S] Clean, onion and hexagonal: same thing or not?**
The same core idea, with dependencies pointing toward the business rules and infrastructure at the edge behind interfaces the core owns. Hexagonal emphasises the symmetry of driving and driven sides and the ports; onion and clean draw concentric rings and, in clean architecture, name layers (entities, use cases, interface adapters, frameworks). In practice teams pick one vocabulary; the dependency rule is what matters.
*Follow-up: and "layered architecture"?* Layers separate kinds of code but usually point dependencies down to the database; that is the difference.

## In a real codebase

This repository is **layered, not hexagonal**, and says so in its CLAUDE.md (§4): `routes → controller → service → grpc client / prisma`, with the rule that controllers never reach gRPC or the database. The gRPC side is close to the driven-adapter idea: each wrapper in `src/grpc/` (for example [src/grpc/funds.client.ts](../../../../src/grpc/funds.client.ts)) promisifies the generated client, returns plain TypeScript interfaces (`FundManager`, `FundInformation`) instead of proto messages, and maps gRPC status codes to `AppError` through `lib/grpc-error.ts`, so services never see the protocol. The persistence side is not abstracted: services call the shared Prisma client directly. The other entry point, the Temporal worker (`src/temporal/`), calls the same wrappers and Prisma from activities, which is exactly the "second driver" situation where a use-case layer would let the HTTP path and the sync path share rules. For a read-heavy analytics service whose writes are mostly upserts of synced data, the choice not to abstract persistence is reasonable: the code is dominated by queries, where ports would add mapping without protecting any invariant.

## Further reading

- Alistair Cockburn, "Hexagonal architecture" (the original article): https://alistair.cockburn.us/hexagonal-architecture/
- Robert C. Martin, "The Clean Architecture": https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
- Martin Fowler, "Transaction Script" and "Unit of Work" (Patterns of Enterprise Application Architecture catalog): https://martinfowler.com/eaaCatalog/

Next: [Day 115: DDD essentials](day-115-ddd-essentials.md)
