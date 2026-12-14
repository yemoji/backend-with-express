# Day 72: Unit tests for services: test doubles and dependency injection

**Day 72 · Phase 4: Production quality · Week 11 · Level: Mid**

## Goal

By the end of today you can:

- design a service so it can be tested without a database: **constructor injection** of ports (repositories, a unit of work, a clock, an id generator);
- choose between **fakes, stubs, spies and mocks**, and write service tests that check behaviour (state and outputs) first and interactions only where they *are* the behaviour;
- use Vitest's `vi.fn`, `vi.spyOn` and `vi.mock` correctly in an ESM project, and know what they cannot do;
- prove with deliberate mutations that your tests would catch the bugs they claim to catch, and say what a fake can never prove.

## Recall (10 min)

1. (Day 47) What does the `UnitOfWork` port let `OrdersService` do, and why does the service not import Prisma?
2. (Day 71) Name three sources of non-determinism in tests and how you remove each.
3. (Day 41) Why does the order service reserve stock in ascending product order?

<details>
<summary>Answers</summary>

1. It runs a piece of work atomically and hands it repositories that all share one transaction (`uow.run(async ({ products, stock, orders, outbox }) => …)`). The service depends on the interface, so the real implementation (Prisma `$transaction`) and an in-memory one are interchangeable.
2. The clock (inject a `Clock` or use fake timers), random values and ids (inject an id generator), the network and other shared resources (replace with fakes), test order and shared state (isolate every test).
3. Two orders that need the same products in opposite order can each hold one row lock and wait for the other (a deadlock). Taking locks in one global order makes a cycle impossible.

</details>

## Concept (25 min)

> Run today with Vitest 5.1.2 and TypeScript 7.0.2 on Node 22.20: a 14-test suite for `OrdersService`, a module-mocking test, four deliberate mutations of the service, and a check of what `vi.spyOn` does to an ES module namespace. The order service is the one from Day 47 (`OrdersService(uow, clock)`), trimmed to what the tests need and with an added id generator.

### What "unit" means for a service

A **service** holds business rules and orchestrates collaborators (repositories, a payment gateway, a mailer). To test the *rules*, the collaborators must be replaceable. That is the whole reason for dependency injection (DI): the class receives what it needs through its constructor instead of importing concrete modules.

```ts
export class OrdersService {
  constructor(private readonly uow: UnitOfWork, private readonly clock: Clock, private readonly ids: IdGenerator) {}
  /* … */
}
```

Injected: the unit of work (database access), a clock, an id generator. Not injected: pure helpers like `allocate`, which are called directly. **No DI container is needed.** In this course `src/app.ts` (or a `composition-root.ts`) builds the real objects once (`new OrdersService(prismaUow, systemClock, uuidIds)`), and tests build them with fakes. A framework only becomes useful when the graph is large; the pattern is just "take your dependencies as parameters and depend on interfaces".

### Test doubles, and which to use

| Kind | What it is | Use it when | Danger |
| --- | --- | --- | --- |
| **Fake** | a real, simplified implementation (`FakeWorld` with maps) | the service reads and writes state and you want to assert on the *resulting state* | can drift from the real implementation (answer: a contract test, Day 47) |
| **Stub** | returns canned answers (`findById: async () => product`) | you need an input to the unit and do not care how often it is asked | brittle if you stub many methods |
| **Spy** | wraps or records calls (`vi.fn()`, `vi.spyOn`) | the *call* is the behaviour: "the mailer was called once with this address", "no database work was started" | asserting sequences of calls couples the test to the implementation |
| **Mock** | a spy with built-in expectations (in practice, `vi.fn` plus `expect(...).toHaveBeenCalledWith`) | same as spy | same |
| **Dummy** | passed to fill a parameter, never used | an irrelevant argument | none |

The rule of thumb: **assert on outputs and state; assert on interactions only for side effects that leave your process** (an e-mail, a payment call, a job enqueue) and for "must not happen" checks. Prefer a fake over a pile of stubs: with a fake, the test reads like the behaviour ("after the failed order, stock is unchanged"), and survives refactors that change *how* the service talks to the repositories.

### Designing the seams

What must be a port? Anything that is **slow, non-deterministic, external, or has side effects**: the database, the network, the clock, randomness, the file system, the environment. What should *not* be: your own pure logic. A service with five injected collaborators is a smell (it does too much); a port named after a technology (`PrismaClient`) instead of a need (`StockRepository.reserve`) leaks the technology into the tests.

### The order service under test

The service enforces: 1 to 50 lines, integer quantities from 1 to 1000, no duplicate products; an idempotency key (per customer) that makes a retry return the original order; stock reserved in ascending product order with a conditional update; a **price snapshot** per line; a total in minor units; one `order.placed` outbox event; everything atomic. Fourteen tests cover each rule. The most instructive ones:

- **All-or-nothing.** Product 1 has 10 in stock and product 2 has 3. Ordering 5 of product 1 and 4 of product 2 fails on the second line with `InsufficientStockError`; the test then checks that product 1's stock is still 10, that no order exists and that the outbox is empty. That assertion is about **state after failure**, which only a fake (or a real database) can show. The fake unit of work restores a snapshot when `work` throws, standing in for `ROLLBACK`.
- **Idempotency.** Two calls with the same key return the same order object, the second flagged `replayed: true`, and stock is decremented once. A neighbouring test shows that the same key from another customer creates a second order.
- **Deadlock avoidance.** A spy list in the fake records reservation calls: a request for products `[3, 1, 2]` must reserve `[1, 2, 3]`.
- **Validation happens before any database work.** Here an interaction *is* the behaviour: the unit of work's `run` must not be called. The test passes `{ run: vi.fn() }` as the unit of work and asserts `expect(run).not.toHaveBeenCalled()`.

All 14 passed. **A test that cannot fail:** my first draft of the validation test wrote `const run = vi.spyOn(world, 'uow')` and then built the service with a *different* object (`{ run: vi.fn() }`), so the spy watched something the service never touched and `not.toHaveBeenCalled()` was true no matter what. It was green and worthless. Mutation checking found it, which is why today's Build requires it.

### Mutation checks (what the suite really protects)

I changed the service in four ways, one at a time, and ran the suite:

| Mutation | Failing tests |
| --- | --- |
| skip `this.validate(input)` | 5: all the "rejects … before touching the database" cases |
| no sorting of items | 1: "reserves stock in ascending product order…" |
| `unitPriceMinor: 0` instead of the product price | 3: the total, the price snapshot, the outbox payload |
| ignore the idempotency lookup (`if (false) return …`) | 1: "is idempotent…" |

Each bug was caught by the test written for it and by nothing else except where the bug naturally shows in several outputs (the zero price breaks the total, the snapshot and the event). If a mutation survives, either the test is missing or the behaviour is not specified.

### Mocking modules in an ESM project

Sometimes the unit imports a collaborator directly (`import { sendMail } from './mailer.js'`) and there is no seam. Options, best first: (1) change the design so the function takes the collaborator as a parameter or constructor argument; (2) replace the module in the test with `vi.mock`.

```ts
import * as mailer from '../src/mailer.js';
import { sendReceipt } from '../src/receipts.js';
vi.mock('../src/mailer.js', () => ({ sendMail: vi.fn(async () => undefined) }));   // hoisted above the imports
```

Facts, measured:

- `vi.mock` is **hoisted** to the top of the file, above the `import` statements (imports are hoisted in ESM, so a mock registered after them would be too late). Inside the factory you cannot use variables defined later in the file; use `vi.hoisted()` to create values that the factory needs.
- With the mock, three tests passed: a valid address calls `sendMail` exactly once with `('ana@x.test', 'Receipt for o-1')`; an invalid address returns `'skipped'` and does **not** call the mailer; a rejected promise (`mockRejectedValueOnce(new Error('smtp down'))`) propagates. The real `sendMail` in my module throws on purpose; it was never called.
- **Plain Node ES module namespaces are read-only**: `ns.f = …` throws `TypeError: Cannot assign to read only property 'f' of object '[object Module]'` and `Object.defineProperty(ns, 'f', …)` throws `Cannot redefine property: f`. Vitest, which transforms your modules, still allowed `vi.spyOn(mailer, 'sendMail')` on the namespace in my run, and code that imported `sendMail` saw the spy; this works because of Vitest's module handling, not because ESM allows it, and it may behave differently in other runners.
- `restoreMocks: true` (set in the config on Day 71) resets spies between tests, but call history and `mockResolvedValue` set on a `vi.fn()` created inside a `vi.mock` factory persist unless you clear them; I used `mockClear()` in one test. Use `vi.clearAllMocks()` / `vi.resetAllMocks()` deliberately.

> Verify: the exact semantics of `restoreMocks`, `mockReset` and `mockRestore` in your Vitest version (they changed between major versions), and whether `vi.spyOn` on an ES module namespace still works in it.

### What a fake can never prove

The 14 tests prove the *rules*. They cannot prove that **50 parallel orders never oversell**: the fake runs one `await` at a time, so there is no concurrency to expose a read-then-write race, and `reserve` in the fake is atomic by construction. Row locks, isolation levels, constraint violations and SQL correctness exist only in the database (Day 74 and the concurrency test of Lab 9). Keep both: fast rules tests here, and a few slow tests against a real PostgreSQL where the risk lives.

## Code (20 min)

### The ports

```ts
// src/orders/ports.ts
export interface Product { id: number; sku: string; priceMinor: number; onHand: number }
export interface OrderLine { productId: number; quantity: number; unitPriceMinor: number }
export interface Order { id: string; customerId: string; idempotencyKey: string; status: 'pending'; totalMinor: number; lines: OrderLine[]; createdAt: Date }
export interface OutboxEvent { type: 'order.placed'; payload: { orderId: string; customerId: string; totalMinor: number }; createdAt: Date }

export interface ProductRepository { findById(id: number): Promise<Product | undefined> }
export interface StockRepository { /** Atomically takes `quantity` if available; false when there is not enough. */ reserve(productId: number, quantity: number): Promise<boolean> }
export interface OrderRepository {
  findByKey(customerId: string, key: string): Promise<Order | undefined>;
  insert(order: Order): Promise<Order>;
}
export interface OutboxRepository { append(event: OutboxEvent): Promise<void> }
export interface Repositories { products: ProductRepository; stock: StockRepository; orders: OrderRepository; outbox: OutboxRepository }
export interface UnitOfWork { run<T>(work: (repos: Repositories) => Promise<T>): Promise<T> }
export interface IdGenerator { next(): string }
```

(`Clock` is Day 71's.)

### The errors

```ts
// src/orders/errors.ts
export class AppError extends Error {
  readonly statusCode: number; readonly code: string;
  constructor(statusCode: number, code: string, message: string) { super(message); this.name = new.target.name; this.statusCode = statusCode; this.code = code; }
}
export class ValidationError extends AppError { constructor(message: string) { super(422, 'VALIDATION_ERROR', message); } }
export class ProductNotFoundError extends AppError { constructor(id: number) { super(404, 'PRODUCT_NOT_FOUND', `product ${id} not found`); } }
export class InsufficientStockError extends AppError { constructor(id: number) { super(409, 'INSUFFICIENT_STOCK', `not enough stock for product ${id}`); } }
```

### The service

```ts
// src/orders/orders.service.ts
import { InsufficientStockError, ProductNotFoundError, ValidationError } from './errors.js';
import type { Clock, IdGenerator, Order, UnitOfWork } from './ports.js';

export interface PlaceOrderInput { customerId: string; idempotencyKey: string; items: { productId: number; quantity: number }[] }

export class OrdersService {
  constructor(private readonly uow: UnitOfWork, private readonly clock: Clock, private readonly ids: IdGenerator) {}

  async place(input: PlaceOrderInput): Promise<{ order: Order; replayed: boolean }> {
    this.validate(input);
    const sorted = [...input.items].sort((a, b) => a.productId - b.productId);          // consistent lock order (Day 41)
    return this.uow.run(async ({ products, stock, orders, outbox }) => {
      const existing = await orders.findByKey(input.customerId, input.idempotencyKey);
      if (existing) return { order: existing, replayed: true };

      const lines = [];
      for (const item of sorted) {
        const product = await products.findById(item.productId);
        if (!product) throw new ProductNotFoundError(item.productId);
        if (!(await stock.reserve(item.productId, item.quantity))) throw new InsufficientStockError(item.productId);
        lines.push({ productId: item.productId, quantity: item.quantity, unitPriceMinor: product.priceMinor });   // price snapshot
      }
      const now = this.clock.now();
      const totalMinor = lines.reduce((sum, l) => sum + l.quantity * l.unitPriceMinor, 0);
      const order = await orders.insert({ id: this.ids.next(), customerId: input.customerId, idempotencyKey: input.idempotencyKey, status: 'pending', totalMinor, lines, createdAt: now });
      await outbox.append({ type: 'order.placed', payload: { orderId: order.id, customerId: order.customerId, totalMinor }, createdAt: now });
      return { order, replayed: false };
    });
  }

  private validate(input: PlaceOrderInput): void {
    if (input.items.length === 0 || input.items.length > 50) throw new ValidationError('an order has 1 to 50 lines');
    const seen = new Set<number>();
    for (const { productId, quantity } of input.items) {
      if (!Number.isInteger(quantity) || quantity < 1 || quantity > 1000) throw new ValidationError('quantity must be an integer from 1 to 1000');
      if (seen.has(productId)) throw new ValidationError('each product may appear once');
      seen.add(productId);
    }
  }
}
```

### The fake world and helpers

```ts
// test/support/fakes.ts
import type { Clock, IdGenerator, Order, OutboxEvent, Product, Repositories, UnitOfWork } from '../../src/orders/ports.js';

export class FakeWorld {
  products = new Map<number, Product>();
  orders: Order[] = [];
  outbox: OutboxEvent[] = [];
  reserveCalls: number[] = [];

  addProduct(p: Partial<Product> & { id: number }): this { this.products.set(p.id, { sku: `SKU-${p.id}`, priceMinor: 100, onHand: 10, ...p }); return this; }
  stockOf(id: number): number { return this.products.get(id)!.onHand; }

  repos(): Repositories {
    return {
      products: { findById: async (id) => this.products.get(id) },
      stock: { reserve: async (id, q) => { this.reserveCalls.push(id); const p = this.products.get(id); if (!p || p.onHand < q) return false; p.onHand -= q; return true; } },
      orders: { findByKey: async (c, k) => this.orders.find((o) => o.customerId === c && o.idempotencyKey === k), insert: async (o) => { this.orders.push(o); return o; } },
      outbox: { append: async (e) => { this.outbox.push(e); } },
    };
  }

  /** Runs the work against the shared state and restores a snapshot if it throws (a stand-in for ROLLBACK). */
  uow(): UnitOfWork {
    return { run: async (work) => {
      const snapshot = { products: new Map([...this.products].map(([k, v]) => [k, { ...v }])), orders: [...this.orders], outbox: [...this.outbox] };
      try { return await work(this.repos()); }
      catch (e) { this.products = snapshot.products; this.orders = snapshot.orders; this.outbox = snapshot.outbox; throw e; }
    } };
  }
}

export const fixedClock = (iso: string): Clock => ({ now: () => new Date(iso) });
export const sequenceIds = (prefix = 'ord'): IdGenerator => { let n = 0; return { next: () => `${prefix}-${++n}` }; };
```

### The tests

```ts
// test/orders.service.test.ts
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { InsufficientStockError, ProductNotFoundError, ValidationError } from '../src/orders/errors.js';
import { OrdersService } from '../src/orders/orders.service.js';
import { FakeWorld, fixedClock, sequenceIds } from './support/fakes.js';

const NOW = '2026-03-01T10:00:00.000Z';
let world: FakeWorld; let service: OrdersService;
beforeEach(() => {
  world = new FakeWorld().addProduct({ id: 1, priceMinor: 125, onHand: 10 }).addProduct({ id: 2, priceMinor: 40, onHand: 3 }).addProduct({ id: 3, priceMinor: 15, onHand: 50 });
  service = new OrdersService(world.uow(), fixedClock(NOW), sequenceIds());
});
const place = (items: { productId: number; quantity: number }[], key = 'k1', customerId = 'ana') => service.place({ customerId, idempotencyKey: key, items });

describe('OrdersService.place', () => {
  it('creates a pending order with a price snapshot and the right total', async () => {
    const { order, replayed } = await place([{ productId: 1, quantity: 3 }, { productId: 2, quantity: 2 }]);
    expect(replayed).toBe(false);
    expect(order).toMatchObject({ id: 'ord-1', status: 'pending', totalMinor: 3 * 125 + 2 * 40, createdAt: new Date(NOW) });
    expect(order.lines).toEqual([{ productId: 1, quantity: 3, unitPriceMinor: 125 }, { productId: 2, quantity: 2, unitPriceMinor: 40 }]);
    expect([world.stockOf(1), world.stockOf(2)]).toEqual([7, 1]);
  });

  it('keeps the price it charged even if the product price changes later', async () => {
    const { order } = await place([{ productId: 1, quantity: 1 }]);
    world.products.get(1)!.priceMinor = 999;
    expect(order.lines[0]!.unitPriceMinor).toBe(125);
  });

  it('appends exactly one order.placed event with the order data', async () => {
    const { order } = await place([{ productId: 3, quantity: 2 }]);
    expect(world.outbox).toEqual([{ type: 'order.placed', payload: { orderId: order.id, customerId: 'ana', totalMinor: 30 }, createdAt: new Date(NOW) }]);
  });

  it('is all-or-nothing: a failure on the second line leaves stock, orders and outbox untouched', async () => {
    await expect(place([{ productId: 1, quantity: 5 }, { productId: 2, quantity: 4 }])).rejects.toBeInstanceOf(InsufficientStockError);
    expect(world.stockOf(1)).toBe(10);                      // the first reservation was rolled back
    expect(world.orders).toHaveLength(0);
    expect(world.outbox).toHaveLength(0);
  });

  it('reports the product that is short and maps to 409', async () => {
    const error = await place([{ productId: 2, quantity: 4 }]).catch((e: unknown) => e);
    expect(error).toMatchObject({ statusCode: 409, code: 'INSUFFICIENT_STOCK' });
    expect((error as Error).message).toContain('product 2');
  });

  it('rejects an unknown product with 404', async () => {
    await expect(place([{ productId: 99, quantity: 1 }])).rejects.toMatchObject({ statusCode: 404, code: 'PRODUCT_NOT_FOUND' });
    await expect(place([{ productId: 99, quantity: 1 }])).rejects.toBeInstanceOf(ProductNotFoundError);
  });

  it('is idempotent: the same key returns the same order and takes stock once', async () => {
    const first = await place([{ productId: 1, quantity: 2 }], 'same');
    const second = await place([{ productId: 1, quantity: 2 }], 'same');
    expect(second.replayed).toBe(true);
    expect(second.order).toBe(first.order);
    expect(world.stockOf(1)).toBe(8);
    expect(world.orders).toHaveLength(1);
  });

  it('scopes idempotency keys to the customer', async () => {
    await place([{ productId: 1, quantity: 1 }], 'shared-key', 'ana');
    const other = await place([{ productId: 1, quantity: 1 }], 'shared-key', 'ben');
    expect(other.replayed).toBe(false);
    expect(world.orders).toHaveLength(2);
  });

  it('reserves stock in ascending product order whatever the request order (deadlock avoidance)', async () => {
    await place([{ productId: 3, quantity: 1 }, { productId: 1, quantity: 1 }, { productId: 2, quantity: 1 }]);
    expect(world.reserveCalls).toEqual([1, 2, 3]);
  });

  it.each([
    ['no lines', []],
    ['zero quantity', [{ productId: 1, quantity: 0 }]],
    ['fractional quantity', [{ productId: 1, quantity: 1.5 }]],
    ['quantity above the cap', [{ productId: 1, quantity: 1001 }]],
    ['duplicate product', [{ productId: 1, quantity: 1 }, { productId: 1, quantity: 2 }]],
  ])('rejects %s before touching the database', async (_name, items) => {
    const run = vi.fn();
    const guarded = new OrdersService({ run }, fixedClock(NOW), sequenceIds());
    await expect(guarded.place({ customerId: 'ana', idempotencyKey: 'k', items })).rejects.toBeInstanceOf(ValidationError);
    expect(run).not.toHaveBeenCalled();
  });
});
```

### Module mocking

```ts
// src/receipts.ts
import { sendMail } from './mailer.js';
export async function sendReceipt(email: string, orderId: string): Promise<'sent' | 'skipped'> {
  if (!email.includes('@')) return 'skipped';
  await sendMail(email, `Receipt for ${orderId}`);
  return 'sent';
}
```

```ts
// test/receipts.test.ts
import { describe, expect, it, vi } from 'vitest';
import * as mailer from '../src/mailer.js';
import { sendReceipt } from '../src/receipts.js';

vi.mock('../src/mailer.js', () => ({ sendMail: vi.fn(async () => undefined) }));      // hoisted above the imports

describe('sendReceipt with a mocked module', () => {
  it('mails a valid address', async () => {
    await expect(sendReceipt('ana@x.test', 'o-1')).resolves.toBe('sent');
    expect(vi.mocked(mailer.sendMail)).toHaveBeenCalledExactlyOnceWith('ana@x.test', 'Receipt for o-1');
  });
  it('skips an invalid address without calling the mailer', async () => {
    vi.mocked(mailer.sendMail).mockClear();
    await expect(sendReceipt('nope', 'o-2')).resolves.toBe('skipped');
    expect(mailer.sendMail).not.toHaveBeenCalled();
  });
  it('propagates a mailer failure', async () => {
    vi.mocked(mailer.sendMail).mockRejectedValueOnce(new Error('smtp down'));
    await expect(sendReceipt('ana@x.test', 'o-3')).rejects.toThrow('smtp down');
  });
});
```

## Build (20 min)

**Goal:** `OrdersService` (and one more service) have fast unit tests that pin every business rule, with proof that the tests can fail.

**Steps**

1. Put the ports, errors, service and `FakeWorld` into your project (adapt names to your Day 47 code; keep the `UnitOfWork` and `Clock` seams). Add an `IdGenerator` port with a `uuid` implementation for production and `sequenceIds()` for tests.
2. Write the 14 tests above, then add at least six of your own: an order exactly at the 50-line limit; quantity exactly `1` and `1000`; an unknown product on the second line (the first reservation must be rolled back); a customer retrying after a *failed* attempt with the same key (it must be treated as new, because nothing was stored); the outbox event carries the total; `createdAt` equals the injected clock.
3. **Mutation round.** Apply each of the four mutations in the table to your own service, run the suite, and record which tests fail. Then invent two more mutations (remove the `quantity > 1000` check; reserve stock before checking the product exists) and record the result. If a mutation survives, write the missing test.
4. Fix the test-that-cannot-fail pattern: write a deliberately wrong version of the validation test (spy on the wrong object) and show it stays green when you remove `validate`; then fix it and show it goes red.
5. Write a second service test using a **stub** and a **spy** instead of a fake: a `ReceiptService` that takes a `Mailer` port (`send(to, subject)`) and an `OrderQuery` port; assert that the mailer is called once with the right arguments, that nothing is sent when the order has no e-mail, and that a failing mailer rejects with the original error.
6. Write the same `sendReceipt` test with `vi.mock('../src/mailer.js')` as in the example and compare it with step 5 in `notes/day-072.md`: which test survives renaming the mailer module? Which one is easier to read?
7. Write `test/support/fakes.contract.test.ts` for `reserve`: the same assertions you would run against the Prisma `StockRepository` (never goes negative; returns `false` and changes nothing when short; `reserve(…, 0)` is rejected). Run it now against the fake; on Day 74 you will run it against the real one.
8. In `notes/day-072.md` write what the fake cannot prove about this service (list at least three: parallel orders, constraint failures, SQL errors) and which later test covers each.

**Acceptance criteria**

```bash
npm test                                   # green; at least 20 tests for the order service; total time under 3 s
npx vitest run test/orders.service.test.ts --reporter=verbose | grep -c "✓"     # 20 or more
# each mutation turns the suite red (record the failing test names), and reverting turns it green again
sed -i 's/this.validate(input);/\/\/ this.validate(input);/' src/orders/orders.service.ts && npm test -s; git checkout src/orders/orders.service.ts
npm run typecheck                          # 0 errors, test files included
```

<details>
<summary>Solution notes</summary>

- **The failed-then-retried key.** The unit of work rolls back everything when the work throws, so no order with that key exists; the retry runs the full path. If your implementation stored the key *before* reserving stock outside the transaction, it would wrongly replay a failure: the test pins that.
- **Why the fake snapshots the whole state.** It is a crude but readable stand-in for rollback; a real in-memory transaction would copy on write. If your fake gets complicated, that is the signal to test against a real database instead (Day 74).
- **Testing time with an injected clock** (`fixedClock`) is simpler than fake timers when the code takes a `Clock`; use fake timers when the code under test calls `setTimeout` or `new Date()` itself.
- **Asserting on rejected promises.** `await expect(promise).rejects.toBeInstanceOf(X)` checks the class; `.rejects.toMatchObject({ statusCode: 409, code: '…' })` checks fields. Always `await` the assertion: a floating `expect(...).rejects` can pass or fail after the test has ended.
- **Why `toHaveBeenCalledExactlyOnceWith`.** It checks the call count and the arguments in one assertion (available in recent Vitest versions); in older ones use `toHaveBeenCalledTimes(1)` plus `toHaveBeenCalledWith(...)`.
- **When `vi.mock` is the right tool.** Third-party modules you cannot change (an SDK), and legacy code with hard-wired imports. For your own code prefer injection.
- **Contract test for the fake.** Export a function `stockRepositoryContract(name, make)` and call it twice (fake now, Prisma on Day 74). The fake passes today; if the real one later disagrees, the real one or the contract is wrong, and you learn it in CI.

</details>

## Pitfalls

- **Testing implementation details**: asserting the order of repository calls, private methods, or the exact SQL, so every refactor breaks tests.
- **Mocking everything** (every collaborator a `vi.fn()` with canned answers) until the test only proves that the mocks return what you told them.
- **Tests that cannot fail**: spying on an object the code never uses, forgetting `await` on `rejects`, assertions inside callbacks that never run.
- **A fake that is too clever** or too permissive: it accepts states the real database would reject, so tests pass and production fails.
- **Shared mutable fixtures** between tests (a module-level `world`); build fresh state in `beforeEach`.
- **`vi.mock` of your own modules by habit**, which hides missing seams, and mock factories that reference outer variables (hoisting error).
- **Forgetting that spies persist**: leftover implementations or call counts leaking between tests.
- **Injecting everything**, including pure functions and constants, which only adds ceremony.
- **A "service" that creates its own dependencies** (`new PrismaClient()` inside the class), which can only be tested against the real thing.
- **Believing the fake proves concurrency safety.**
- **Asserting on error messages** that are meant for humans; assert on `code` and `statusCode`.
- **One enormous test per method** instead of one behaviour per test.

## Interview corner

**1. [J] What is dependency injection and why does it help testing?**
Passing a class its dependencies (through the constructor) instead of letting it create or import them. In tests you pass fakes, so the unit runs fast and deterministically without a database or network, and in production you pass the real implementations.
*Follow-up: do you need an IoC container?* Not to get the benefit; manual wiring in a composition root is enough for most services.

**2. [J] What is the difference between a mock, a stub and a fake?**
A stub returns canned answers; a spy records calls; a mock is a spy with expectations; a fake is a working simplified implementation (for example an in-memory repository). Prefer fakes and state assertions; use spies for side effects that leave the process.
*Follow-up: what is wrong with asserting that a repository method was called three times?* It couples the test to how the service is written, not to what it achieves.

**3. [M] How do you test a service that uses a repository and transactions?**
Inject a repository (or a unit of work) interface; use an in-memory fake that mimics rollback for the rule tests; add integration tests against a real database for SQL, constraints and concurrency; run a contract test so the fake and the real implementation behave the same.
*Follow-up: why not only use the real database?* Speed and precision for rule tests; but yes, many teams use only the real database when containers are fast enough, trading speed for realism.

**4. [M] How do you test that "validation happens before the database is touched"?**
Inject a unit-of-work (or repository) spy and assert it was not called when the input is invalid; also check the error type and status. This is an interaction test because the absence of a call is the behaviour.
*Follow-up: how do you know the test can fail?* Remove the validation call (a mutation) and watch it go red.

**5. [M] How does `vi.mock` work with ES modules, and what are its pitfalls?**
Vitest hoists `vi.mock` above the imports and replaces the module registry entry, so code importing it gets the factory's exports. Pitfalls: the factory cannot use later variables (use `vi.hoisted`), mocks and spies persist across tests unless reset, mocking your own modules hides design problems, and it works only through the test runner's module system (plain Node ES module namespaces are read-only).
*Follow-up: what do you do instead for your own code?* Inject the dependency.

**6. [M] What can an in-memory fake not tell you?**
Anything that depends on the real database: concurrency (races, locks, deadlocks), constraints and error codes, SQL correctness, transaction isolation, indexes and performance, driver behaviour. Those need integration tests with a real PostgreSQL.
*Follow-up: how do you stop the fake from drifting?* A shared contract test run against both.

**7. [S] A service has 15 constructor parameters and its tests are 400 lines of mock setup. How do you improve it?**
Treat it as a design signal: split responsibilities into smaller services with fewer dependencies, group related ports behind a coarser interface (a unit of work, a gateway facade), replace per-method stubs with a fake, move pure logic into functions tested directly, and introduce builders for test data. Verify with mutation checks that the simplified tests still catch real bugs.
*Follow-up: how do you refactor safely when tests are already brittle?* Add characterization tests at a higher level (integration), then refactor underneath them.

## In a real codebase

This repository applies the layering that makes today's tests possible, but not the injection. [CLAUDE.md](../../../../CLAUDE.md) §4 says services "know nothing about `req`/`res`" and that repositories and clients stay below them, which is the same dependency direction as `routes → controller → service → repository`; the practical difference is that services here import their collaborators directly (the Prisma client from `src/lib/prisma.ts`, the gRPC wrappers), so there is no seam where a fake could be injected. In such a codebase the cheap first step is the one used today for the pure helpers of `analytics-metrics.ts` (Day 71): test the functions that take plain data and return plain data. The next step, where logic is welded to Prisma, is to extract the decision from the query (a pure function `decide(rows, query)` plus a thin function that loads the rows) rather than to mock the Prisma client, because a mocked `prisma.fundAum.findMany` only proves the mock.

Two existing patterns are close to what was taught today. [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) reads `performance.now()` directly; a test would need fake timers or a `now()` parameter, the same "inject or fake the clock" choice as Day 71. And [src/modules/diagnostics/diagnostics.service.ts](../../../../src/modules/diagnostics/diagnostics.service.ts) validates SQL through small pure functions (`firstKeyword`, `validateSql`, a denylist regular expression) before it touches the database: those functions are ideal table-driven test targets (`validateSql` is not exported today, so a test would first export it): a statement starting with `SELECT` or `WITH` passes, `DELETE` is refused, a leading comment or opening parentheses are skipped when finding the first keyword, and the denylist regular expression catches `pg_sleep` and `pg_read_file`. Since that route is the one place the application accepts SQL from outside, a test table there guards against exactly the kind of regression that a refactor would introduce silently.

## Further reading

- Vitest documentation, "Mocking" (`vi.fn`, `vi.spyOn`, `vi.mock`, `vi.hoisted`): https://vitest.dev/guide/mocking.html
- Martin Fowler, "Mocks Aren't Stubs": https://martinfowler.com/articles/mocksArentStubs.html
- Martin Fowler, "TestDouble": https://martinfowler.com/bliki/TestDouble.html
- Mark Seemann, "Dependency Injection: Principles, Practices, and Patterns" (composition root): https://blog.ploeh.dk/2011/07/28/CompositionRoot/
- Stryker Mutator, mutation testing for JavaScript and TypeScript: https://stryker-mutator.io/

Next: [Day 73: integration tests with supertest](day-073-integration-tests-supertest.md)
