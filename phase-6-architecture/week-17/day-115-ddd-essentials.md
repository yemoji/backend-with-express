# Day 115: DDD essentials: entities, value objects, aggregates, invariants

**Day 115 · Phase 6: Architecture · Week 17 · Level: Senior**

## Goal

By the end of today you can:

- explain the strategic side of domain-driven design (ubiquitous language, bounded contexts) and the tactical building blocks (entities, value objects, aggregates, domain events, repositories), each with a Stockroom example;
- build a `Money` value object and an `Order` aggregate that **cannot be put into an invalid state** from outside, and persist it without losing those guarantees;
- protect an aggregate against concurrent writers with a **version check**, and decide where an aggregate boundary should be and when one transaction may touch two aggregates.

## Recall (10 min)

1. (Day 114) What are the four steps of a route handler that acts as a driving adapter?
2. (Day 109) Why must a DataLoader instance be created per request?
3. (Day 36) Why does Stockroom store prices as integers in minor units, and what Postgres type would you use for an exact decimal?

<details>
<summary>Answers</summary>

1. Parse and validate the request shape; build a command with the authenticated actor; call the use case; map the result or domain error to a status code and body.
2. Its cache has no expiry or invalidation and ignores who is asking. Shared across requests it would serve stale data and could return one user's data to another; per request it only removes duplicates within one execution.
3. Binary floating point cannot represent most decimal fractions (0.1 + 0.2 ≠ 0.3), so sums drift and comparisons fail; integers of the smallest unit (cents) are exact. For exact decimals in Postgres use `numeric(p, s)`, never `real` or `double precision`.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows; everything in memory.

### Two halves of DDD

Eric Evans's *Domain-Driven Design* (2003) has two halves, and interviews ask about both.

**Strategic design** is about where the boundaries of a model are:

- **Ubiquitous language**: the words the business uses are the names in the code. If warehouse staff say "receive stock" and "adjust stock", the API has `POST /movements` with `reason: receipt | adjustment`, not `updateInventoryRecord`. When the code and the conversation use different words, translation errors become bugs.
- **Bounded context**: the boundary inside which one model and one language are consistent. "Product" means different things in different parts of Stockroom:

| Context | What "product" means there | What it needs |
| ------- | -------------------------- | ------------- |
| Catalog | something we sell | SKU, name, description, current price |
| Inventory | a stock-keeping unit on a shelf | on-hand quantity, movement ledger |
| Ordering | a line on an order | product id, quantity, the price **at the time of ordering** |
| Reporting | a row in a CSV | whatever finance asks for, denormalised |

  Forcing one `Product` class to serve all four produces a class that changes for every team. Separate contexts can share an id and still keep separate models. Contexts become **modules** in a monolith (Day 116) and sometimes services later (Day 120). The **context map** records how they relate: Ordering reads prices from Catalog, Reporting consumes everyone's events.

**Tactical design** gives the building blocks inside one context.

### Entities and value objects

- An **entity** has an identity that persists through change: order `o-17` is the same order while its status moves from pending to paid. Two orders with identical lines are still two orders. Equality is by id.
- A **value object** has no identity: it *is* its value. Two `Money(4498, 'USD')` are interchangeable. Value objects are **immutable** (an operation returns a new one), **compared by value**, and **validate themselves at construction**, so an invalid one cannot exist. Typical ones: `Money`, `Quantity`, `Sku`, `EmailAddress`, `DateRange`, `Address`.

Value objects are where a lot of production bugs disappear. E1 shows why money needs one:

- `0.1 + 0.2` is `0.30000000000000004`; adding ten cents a thousand times gives `99.9999999999986`; `Math.round(1.005 * 100) / 100` is `1`, not `1.01`, because `1.005` is stored as slightly less.
- Splitting 1000 cents three ways with rounding gives `333 + 333 + 333 = 999`: a cent disappears. `Money.allocate` gives `[334, 333, 333]` by handing the remainder out one unit at a time. Splitting 5 cents 70/30 gives `[4, 1]`, whose sum is still 5.
- Adding USD to EUR is a programming error and throws; `Money.of(19.99, 'USD')` throws because the amount must be an integer number of minor units.

Two Node-specific notes. `Number.MAX_SAFE_INTEGER` is about 9 × 10¹⁵, so integers of cents are exact up to about 90 trillion dollars; for currencies with very large nominal amounts, or for sums over huge tables, use `bigint` in code and `bigint` or `numeric` in Postgres. And Postgres `integer` (int4) tops out at 2,147,483,647: as `total_minor` that is about 21 million dollars per order, which is fine for Stockroom but not for every business.

### Aggregates: the consistency boundary

An **aggregate** is a cluster of entities and value objects that must be consistent **together, immediately**, with one entity as its **root**. `Order` is the root; its lines and its total belong to it. The rules:

1. **Invariants are enforced inside the aggregate.** "A paid order cannot get new lines", "the amount paid equals the total", "quantity is a positive integer", "at most 50 lines". Every change goes through a method on the root (`addLine`, `markPaid`, `cancel`) that checks them. The lines are private; there is no setter for `status`.
2. **Outside code holds references to the root only, and other aggregates by id.** An order line stores `productId`, not a `Product` object; loading an order does not load products.
3. **One aggregate is saved per transaction, atomically**, and concurrent changes to one aggregate are serialized (below).
4. **Keep aggregates small.** A `Customer` aggregate containing all of the customer's orders would make every order change conflict with every other one and would load thousands of rows to add a line.

E2 shows the payoff: the order refuses a negative quantity, a foreign currency, a payment that does not match its total, a line after payment and a second cancellation, and reports each with a code. No caller can forget one of these checks, because the checks are not the caller's job.

### Anemic vs rich models

The common Express style is an **anemic** model: an `Order` type that is a bag of fields plus a service full of `if` statements (`if (order.status !== 'pending') throw ...`) in every function that touches it. It works while there is one service function per rule. It breaks when the second function that changes orders forgets one of the checks. In a **rich** model, behaviour and rules live with the data. You do not need classes for everything: aggregates with real invariants (orders, payments, subscriptions) earn them; a `Category` with a name and a parent does not.

### Persisting an aggregate

The aggregate does not know about the database (Day 114). Its repository maps it to rows and back:

- `snapshot()` returns **plain data**, the shape of the rows (`unitPriceMinor: number`, not a `Money`).
- `Order.restore(snapshot)` rebuilds value objects and skips the "new order" rules, because a stored order already passed them (it may even violate today's rules, for example an old order with 60 lines from before the limit existed).

E3's first version stored the aggregate's internal objects directly and copied them with `structuredClone`. That copies data but **not prototypes**, so the restored line's `unitPrice` was a plain object and `unitPrice.times` threw. The same happens with `JSON.parse`, Redis caches and queue payloads. Snapshot to plain data at every boundary and rebuild value objects on the way in.

### Concurrency: one writer per aggregate version

Two requests load order `o-2` at version 0: the payment webhook marks it paid; the customer adds a line. Each request's aggregate is valid on its own. Without a check, the last save wins. E3 measured it:

```text
version check OFF: paid | line added     stored: status=pending, total=3100, version=2
version check ON : paid | rejected (order o-2 changed (version 1, you had 0))     stored: status=paid, total=1000, version=1
```

With the check off, both writes "succeeded" and **the payment was lost**: the stored order is pending with a total of 3,100 although 1,000 was paid. With **optimistic concurrency**, the save is

```sql
UPDATE orders SET status = $3, total_minor = $4, version = version + 1
WHERE id = $1 AND version = $2;          -- rowCount 0 → someone else changed it: conflict
```

and the second writer fails. What happens next is a decision per operation: return `409` (or `412` when the client sent `If-Match`, Day 34) and let the user retry, or **reload and re-run the command** when it is safe (a webhook that marks an order paid can reload and apply again; the aggregate then refuses the line, or accepts the payment, according to its rules). Pessimistic locking (`SELECT ... FOR UPDATE`, Day 41) is the alternative when conflicts are frequent and the work inside the lock is short.

### When one transaction touches two aggregates

Placing an order changes the `Order` aggregate and the stock of several products. Strict DDD says: one aggregate per transaction, and eventual consistency between them (reserve stock in one transaction, create the order in another, reconcile with events). Stockroom does both in one database transaction, and that is a defensible exception: both live in one database in one deployable, and "never oversell" is a hard invariant that the business wants enforced immediately. The costs are lock contention on popular products and a coupling that has to be undone if Inventory ever becomes a separate service. Then you would use a reservation with an expiry, or a saga (Day 123). Say both halves in an interview: the rule and why you broke it.

### Domain events

A **domain event** is a fact the domain announces in its own language, in the past tense: `OrderPlaced`, `OrderPaid`, `StockFellBelowThreshold`. The aggregate records them as it changes (`order.pullEvents()`), and the use case saves them with the aggregate, in the same transaction as an outbox row (Day 72, Day 123). Other contexts react to them: Reporting updates a projection, Notifications sends mail. Events decouple contexts without a direct call.

### Domain services and factories

Logic that does not belong to one aggregate goes into a **domain service**: pricing that needs the catalog's prices and the customer's discount tier, or a transfer between two accounts. Keep it stateless and in domain terms. A **factory** (here `Order.create`) is how a new aggregate is born valid, and it is different from `restore`.

### Express 4 vs 5

Nothing here depends on Express. The mapping of `DomainError` codes to status codes happens in the adapter (Day 114): `INVALID_TRANSITION` and version conflicts → `409`, validation-like codes → `422`.

## Code (20 min)

No dependencies. Run with `npx tsx ddd.ts`.

```ts
// ddd.ts: Money (a value object), Order (an aggregate) and optimistic concurrency on the aggregate
import { setTimeout as sleep } from 'node:timers/promises';

console.log('--- E1: why money is not a float');
console.log('  0.1 + 0.2                        =', 0.1 + 0.2);
console.log('  19.99 * 3                        =', 19.99 * 3);
let f = 0; for (let i = 0; i < 1000; i++) f += 0.1;
console.log('  0.10 added 1000 times            =', f);
console.log('  Math.round(1.005 * 100) / 100    =', Math.round(1.005 * 100) / 100, '(expected 1.01)');
console.log('  1000 cents split in 3, rounded   =', [1, 2, 3].map(() => Math.round(1000 / 3)), 'sum', 3 * Math.round(1000 / 3));

class Money {
  private constructor(readonly minor: number, readonly currency: string) { Object.freeze(this); }
  static of(minor: number, currency: string) {
    if (!Number.isSafeInteger(minor)) throw new RangeError(`Money needs an integer number of minor units, got ${minor}`);
    if (!/^[A-Z]{3}$/.test(currency)) throw new RangeError(`Bad currency ${currency}`);
    return new Money(minor, currency);
  }
  static zero(currency: string) { return Money.of(0, currency); }
  add(o: Money) { this.same(o); return Money.of(this.minor + o.minor, this.currency); }
  times(q: number) { if (!Number.isInteger(q)) throw new RangeError('quantity must be an integer'); return Money.of(this.minor * q, this.currency); }
  allocate(ratios: number[]): Money[] {               // split without losing or inventing a cent
    const total = ratios.reduce((a, b) => a + b, 0);
    const parts = ratios.map((r) => Math.floor((this.minor * r) / total));
    let rest = this.minor - parts.reduce((a, b) => a + b, 0);
    for (let i = 0; rest > 0; i++, rest--) parts[i % parts.length]! += 1;
    return parts.map((p) => Money.of(p, this.currency));
  }
  equals(o: Money) { return this.minor === o.minor && this.currency === o.currency; }
  private same(o: Money) { if (o.currency !== this.currency) throw new TypeError(`Cannot combine ${this.currency} and ${o.currency}`); }
  toJSON() { return { amountMinor: this.minor, currency: this.currency }; }
}
console.log('  Money(1000 USD).allocate([1,1,1]) =', Money.of(1000, 'USD').allocate([1, 1, 1]).map((m) => m.minor));
console.log('  Money(5 USD).allocate([70, 30])   =', Money.of(5, 'USD').allocate([70, 30]).map((m) => m.minor));
console.log('  value equality: of(5) equals of(5)?', Money.of(5, 'USD').equals(Money.of(5, 'USD')), '| same object?', Money.of(5, 'USD') === Money.of(5, 'USD'));
try { Money.of(5, 'USD').add(Money.of(5, 'EUR')); } catch (e) { console.log('  USD + EUR ->', (e as Error).message); }
try { Money.of(19.99, 'USD'); } catch (e) { console.log('  Money.of(19.99) ->', (e as Error).message); }

console.log('--- E2: the Order aggregate guards its own invariants');
type Status = 'pending' | 'paid' | 'cancelled' | 'fulfilled';
class DomainError extends Error { constructor(readonly code: string, message: string) { super(message); } }
interface LineSnapshot { productId: number; quantity: number; unitPriceMinor: number }   // plain data: what a row holds
class Order {
  static readonly MAX_LINES = 50;
  private readonly lines = new Map<number, { quantity: number; unitPrice: Money }>();
  private _status: Status = 'pending';
  private constructor(readonly id: string, readonly customerId: string, readonly currency: string, public version: number) {}
  static create(id: string, customerId: string, currency: string) { return new Order(id, customerId, currency, 0); }
  static restore(s: { id: string; customerId: string; currency: string; status: Status; version: number; lines: LineSnapshot[] }) {
    const o = new Order(s.id, s.customerId, s.currency, s.version); o._status = s.status;
    for (const l of s.lines) o.lines.set(l.productId, { quantity: l.quantity, unitPrice: Money.of(l.unitPriceMinor, s.currency) });
    return o;
  }
  get status() { return this._status; }
  get total(): Money { let t = Money.zero(this.currency); for (const l of this.lines.values()) t = t.add(l.unitPrice.times(l.quantity)); return t; }
  addLine(productId: number, quantity: number, unitPrice: Money) {
    this.mustBe('pending', 'add a line');
    if (!Number.isInteger(quantity) || quantity <= 0) throw new DomainError('INVALID_QUANTITY', 'quantity must be a positive integer');
    if (unitPrice.currency !== this.currency) throw new DomainError('CURRENCY_MISMATCH', `order is in ${this.currency}`);
    const existing = this.lines.get(productId);
    if (!existing && this.lines.size >= Order.MAX_LINES) throw new DomainError('TOO_MANY_LINES', `at most ${Order.MAX_LINES} lines`);
    this.lines.set(productId, { quantity: (existing?.quantity ?? 0) + quantity, unitPrice: existing?.unitPrice ?? unitPrice });
  }
  markPaid(amount: Money) {
    this.mustBe('pending', 'pay');
    if (this.lines.size === 0) throw new DomainError('EMPTY_ORDER', 'an empty order cannot be paid');
    if (!amount.equals(this.total)) throw new DomainError('AMOUNT_MISMATCH', `paid ${amount.minor}, total ${this.total.minor}`);
    this._status = 'paid';
  }
  cancel() {
    if (this._status !== 'pending' && this._status !== 'paid') throw new DomainError('INVALID_TRANSITION', `cannot cancel a ${this._status} order`);
    this._status = 'cancelled';
  }
  snapshot() { return { id: this.id, customerId: this.customerId, currency: this.currency, status: this._status, version: this.version, lines: [...this.lines].map(([productId, l]): LineSnapshot => ({ productId, quantity: l.quantity, unitPriceMinor: l.unitPrice.minor })) }; }
  private mustBe(s: Status, action: string) { if (this._status !== s) throw new DomainError('INVALID_TRANSITION', `cannot ${action} on a ${this._status} order`); }
}
const try_ = (label: string, fn: () => void) => { try { fn(); console.log(`  ok     ${label}`); } catch (e) { console.log(`  ${(e as DomainError).code ?? 'ERR'}  ${label}: ${(e as Error).message}`); } };
const o = Order.create('o-1', 'alice', 'USD');
try_('add 2 x 1999', () => o.addLine(1, 2, Money.of(1999, 'USD')));
try_('add 1 x 500', () => o.addLine(2, 1, Money.of(500, 'USD')));
try_('add -1', () => o.addLine(3, -1, Money.of(100, 'USD')));
try_('add in EUR', () => o.addLine(3, 1, Money.of(100, 'EUR')));
console.log('         total =', o.total.minor);
try_('pay 4000', () => o.markPaid(Money.of(4000, 'USD')));
try_('pay 4498', () => o.markPaid(Money.of(4498, 'USD')));
try_('add after paid', () => o.addLine(4, 1, Money.of(100, 'USD')));
try_('cancel', () => o.cancel());
try_('cancel again', () => o.cancel());
console.log('  (lines are private: o.lines from outside is a TypeScript error; the only way in is addLine)');

console.log('--- E3: two requests change the same order at once (optimistic concurrency on version)');
{
  class ConcurrencyError extends Error {}
  const table = new Map<string, ReturnType<Order['snapshot']>>();
  const repo = {
    async load(id: string) { await sleep(5); return Order.restore(structuredClone(table.get(id)!)); },
    async save(order: Order, checkVersion: boolean) {
      await sleep(5);
      const current = table.get(order.id)!;
      // in SQL: UPDATE orders SET ..., version = version + 1 WHERE id = $1 AND version = $2  -> rowCount 0 = conflict
      if (checkVersion && current.version !== order.version) throw new ConcurrencyError(`order ${order.id} changed (version ${current.version}, you had ${order.version})`);
      order.version = current.version + 1;
      table.set(order.id, structuredClone(order.snapshot()));
    },
  };
  for (const checkVersion of [false, true]) {
    const fresh = Order.create('o-2', 'bob', 'USD'); fresh.addLine(1, 1, Money.of(1000, 'USD'));
    table.set('o-2', structuredClone(fresh.snapshot()));
    const payment = async () => { const a = await repo.load('o-2'); a.markPaid(Money.of(1000, 'USD')); await repo.save(a, checkVersion); return 'paid'; };
    const addLine = async () => { const a = await repo.load('o-2'); a.addLine(2, 3, Money.of(700, 'USD')); await repo.save(a, checkVersion); return 'line added'; };
    const results = await Promise.allSettled([payment(), addLine()]);
    const saved = Order.restore(structuredClone(table.get('o-2')!));
    console.log(`  version check ${checkVersion ? 'ON ' : 'OFF'}: ${results.map((r) => r.status === 'fulfilled' ? r.value : `rejected (${(r.reason as Error).message})`).join(' | ')}`);
    console.log(`                    stored: status=${saved.status}, total=${saved.total.minor}, version=${saved.snapshot().version}`);
  }
}
```

Output:

```text
--- E1: why money is not a float
  0.1 + 0.2                        = 0.30000000000000004
  19.99 * 3                        = 59.97
  0.10 added 1000 times            = 99.9999999999986
  Math.round(1.005 * 100) / 100    = 1 (expected 1.01)
  1000 cents split in 3, rounded   = [ 333, 333, 333 ] sum 999
  Money(1000 USD).allocate([1,1,1]) = [ 334, 333, 333 ]
  Money(5 USD).allocate([70, 30])   = [ 4, 1 ]
  value equality: of(5) equals of(5)? true | same object? false
  USD + EUR -> Cannot combine USD and EUR
  Money.of(19.99) -> Money needs an integer number of minor units, got 19.99
--- E2: the Order aggregate guards its own invariants
  ok     add 2 x 1999
  ok     add 1 x 500
  INVALID_QUANTITY  add -1: quantity must be a positive integer
  CURRENCY_MISMATCH  add in EUR: order is in USD
         total = 4498
  AMOUNT_MISMATCH  pay 4000: paid 4000, total 4498
  ok     pay 4498
  INVALID_TRANSITION  add after paid: cannot add a line on a paid order
  ok     cancel
  INVALID_TRANSITION  cancel again: cannot cancel a cancelled order
  (lines are private: o.lines from outside is a TypeScript error; the only way in is addLine)
--- E3: two requests change the same order at once (optimistic concurrency on version)
  version check OFF: paid | line added
                    stored: status=pending, total=3100, version=2
  version check ON : paid | rejected (order o-2 changed (version 1, you had 0))
                    stored: status=paid, total=1000, version=1
```

Note the `private constructor` plus the two static ways in (`create` for a new order, `restore` for a stored one) and `private readonly lines`: TypeScript enforces the boundary at compile time. The run-time guard is the methods themselves. `Object.freeze` on `Money` makes accidental mutation fail at run time too (silently outside strict mode, with a `TypeError` inside ESM, which is always strict).

## Build (20 min)

**Goal:** Stockroom's order rules live in an `Order` aggregate and a shared `Money` value object; every state change goes through the aggregate and is saved with a version check.

**Steps**

1. **`src/shared/money.ts`**: `Money` as in the code (`of`, `zero`, `add`, `times`, `allocate`, `equals`, `toJSON`). It is shared by catalog, orders and payments, so it goes into the shared kernel (Day 116). Reject non-integers and unknown currencies; Stockroom uses one currency from config, but the type keeps the check.
2. **`src/modules/orders/domain/order.ts`**: the aggregate with `create`, `restore`, `addLine`, `markPaid(amount, paymentRef)`, `cancel(actor)`, `fulfil()`, `snapshot()` and `pullEvents()`. Status transitions follow lab/README.md section 3: `pending → paid → fulfilled`, `pending | paid → cancelled`; anything else throws `DomainError('INVALID_TRANSITION')`. `markPaid` records `OrderPaid`; `cancel` records `OrderCancelled` with the lines, so the use case can write the `cancellation` stock movements.
3. **A migration** adding `version integer NOT NULL DEFAULT 0` to `orders` (`npx prisma migrate dev --name order_version`; commit the folder with the schema change).
4. **The repository** (`PrismaOrderRepository.get(id)` / `save(order)`) maps rows ↔ snapshot and saves with `updateMany({ where: { id, version }, data: { ..., version: { increment: 1 } } })`. A `count` of 0 throws `ConcurrencyError`. Lines are inserted only by `create`; after that the aggregate only changes status and total.
5. **Use cases**: `PlaceOrder` builds the order with `Order.create` + `addLine` (prices from Catalog as `Money`) before the unit of work runs. `CancelOrder`, `FulfilOrder` and the payment webhook's `MarkOrderPaid` load, call one method, save, and write the events to the outbox in the same unit of work. `MarkOrderPaid` retries **once** on `ConcurrencyError` (reload, apply again); the others return `409 ORDER_CHANGED`.
6. **Unit tests** for the aggregate alone (no fakes needed): every invariant in E2, the allocation sums, and `restore(snapshot())` round-trips.

**Acceptance criteria**

```bash
npx vitest run test/unit/order.test.ts test/unit/money.test.ts                  # green, no infrastructure
ORDER=$(curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $CUSTOMER" -H 'Idempotency-Key: k-115-1' \
  -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":1}]}' | jq -r .id)
curl -s -X POST localhost:3000/v1/orders/$ORDER/fulfil -H "Authorization: Bearer $MGR" | jq .error.code   # "INVALID_TRANSITION" (409): pending cannot be fulfilled
curl -s -X POST localhost:3000/v1/orders/$ORDER/cancel -H "Authorization: Bearer $CUSTOMER" -o /dev/null -w '%{http_code}\n'   # 200
curl -s -X POST localhost:3000/v1/orders/$ORDER/cancel -H "Authorization: Bearer $CUSTOMER" | jq .error.code   # "INVALID_TRANSITION" (409)
```

And the race: place a new order, then send a signed payment webhook for it and a cancel at the same moment (two `curl` commands joined with `&`, then `wait`), twenty times. Every time, exactly one wins; the stored order is either `paid` or `cancelled`, never "cancelled with a payment recorded"; and `on_hand` equals the sum of the movements (the Day 49 invariant query).

<details>
<summary>Solution notes</summary>

- **The save**:

```ts
// src/modules/orders/adapters/prisma-order.repository.ts (inside a unit of work: `tx` is the transaction client)
async save(order: Order): Promise<void> {
  const s = order.snapshot();
  const { count } = await this.tx.order.updateMany({
    where: { id: s.id, version: s.version },
    data: { status: s.status, totalMinor: s.totalMinor, version: { increment: 1 } },
  });
  if (count === 0) throw new ConcurrencyError(`order ${s.id} changed since it was loaded`);
  order.version = s.version + 1;                      // the in-memory aggregate now matches the row
}
```

- **Why the webhook retries and the API does not**: the provider's message is a fact ("this payment succeeded") that should be applied to the current state; re-running it against a reloaded order is safe, and the aggregate decides (a cancelled order that receives a payment records a refund-needed event instead of becoming paid). A user's click was made against what they saw; if the order changed meanwhile, tell them (`409`) rather than apply it blindly.
- **Paid but cancelled at the same moment**: if the cancel wins, the payment webhook reloads a `cancelled` order. `markPaid` on a cancelled order throws `INVALID_TRANSITION`; the use case catches that one case, records `PaymentReceivedForCancelledOrder` in the outbox for a refund, and answers the provider `200` so it stops retrying (Day 69).
- **Lines are part of the aggregate** but are written once: changing lines after creation is not a Stockroom feature. If it were, save would also diff lines, still under the same version check.
- **The `Money` in `toJSON`**: API responses keep `totalMinor` as today; the `{ amountMinor, currency }` shape is for internal events. Changing the public shape is an API change (Day 127).

</details>

## Pitfalls

- **Anemic aggregates**: public setters and services that check rules "usually". One forgotten check in one code path is a corrupted order.
- **Floats for money**, or `Math.round` on money: drift, lost cents, and comparisons that fail (`total === paid`).
- **Splitting money by division and rounding each part**: the parts do not add up to the whole; use allocation.
- **Value objects that are mutable** or compared with `===`: two equal amounts are "different".
- **Losing value objects at boundaries**: `structuredClone`, `JSON.parse`, caches and queues return plain objects without methods (E3's first version).
- **Large aggregates** (a customer with all orders, a product with all movements): slow loads and constant version conflicts.
- **No concurrency control** on aggregates: lost updates that every single-threaded test passes (E3, version check off).
- **One `Product` class for every context**: a model that changes for every team and fits none.
- **DDD vocabulary without the substance**: folders called `domain/` full of DTOs and services with every rule.

## Interview corner

**1. [J] What is the difference between an entity and a value object?**
An entity has an identity that persists while its attributes change (order `o-17` stays the same order as it is paid); equality is by id. A value object is defined only by its value (`Money(4498, USD)`): it is immutable, compared by value, and validates itself when created. Prefer value objects for amounts, quantities, emails, SKUs and date ranges.
*Follow-up: why immutable?* So they can be shared and passed around safely; an operation returns a new value, and an invalid one can never come into existence.

**2. [J] Why not store money as a JavaScript number with decimals?**
Binary floating point cannot represent most decimal fractions exactly: `0.1 + 0.2` is `0.30000000000000004`, ten cents added a thousand times is `99.9999999999986`, and `Math.round(1.005 * 100) / 100` is `1`. Store integers of the smallest unit (cents) and use a `Money` type that carries the currency; in Postgres an integer or `numeric`.
*Follow-up: how do you split 10.00 three ways?* Allocate the remainder: 334, 333, 333 cents, so the parts still sum to the whole.

**3. [M] What is an aggregate, and how do you choose its boundary?**
A cluster of objects that must be consistent together and immediately, changed only through its root, saved atomically, and referenced by others only by id. Choose the boundary around the invariants that must hold within one transaction ("paid amount equals total", "no lines after payment"), and keep it as small as those invariants allow; anything that can be consistent a moment later belongs in another aggregate, connected by events.
*Follow-up: why not a big `Customer` aggregate with all orders?* Every order change would conflict with every other one for that customer and load all orders; most invariants do not span orders.

**4. [M] Two requests modify the same order at the same time. What can go wrong and how do you prevent it?**
A lost update: both load the same version, both save, and the last write wins. In my test the payment was lost: the order ended pending with a larger total although it had been paid. Use optimistic concurrency, a version column checked in the `UPDATE ... WHERE id = $1 AND version = $2`, where zero rows updated means a conflict. Then either return `409`/`412` or reload and re-apply when the operation is safe to retry. Use `SELECT ... FOR UPDATE` when conflicts are frequent and the locked work is short.
*Follow-up: where does the version come from for an HTTP client?* As an `ETag`; the client sends it back in `If-Match` and gets `412` on a mismatch (Day 34).

**5. [M] What is a bounded context? Give an example from an e-commerce system.**
A boundary within which one model and one vocabulary are consistent. "Product" in the catalog is a sellable item with a description and a current price; in inventory, a unit on a shelf with a quantity; on an order, a line with the price at the time of purchase. Each context keeps its own model and they share ids, so a change to the catalog's product does not ripple into orders. Contexts map naturally to modules and, if ever needed, to services.
*Follow-up: how do contexts talk?* Through published interfaces or events, with translation at the boundary (an anti-corruption layer for external or legacy models).

**6. [S] Strict DDD says one aggregate per transaction. Stockroom updates an order and product stock in one transaction. Defend or reject that.**
Defensible in a monolith with one database: "never oversell" is a hard invariant the business wants enforced immediately, and one ACID transaction does that with less machinery than a reservation saga. Costs: lock contention on hot products, larger transactions, and a coupling that has to be undone if inventory is split into its own service. Then I would move to a reservation with expiry and events, or a saga with compensation. The rule exists to keep aggregates independent; breaking it should be a documented decision (an ADR) with the trigger for revisiting it.
*Follow-up: how do you keep the lock contention low?* Lock products in a consistent order (by id), keep the transaction short with no network calls, and use a conditional `UPDATE ... WHERE on_hand >= $q` instead of read-then-write.

**7. [S] When is DDD overkill?**
When the domain is simple: CRUD over a schema, rules that fit in validation, one team, a short-lived system. The tactical patterns then add classes and mappings without protecting anything. The strategic part (talking in the business's language, drawing context boundaries) is cheap and useful almost always; the tactical part should be applied to the parts of the system with real invariants and money attached.
*Follow-up: what is the cheapest DDD practice with the highest return?* Value objects for money, quantities and identifiers, and naming things the way the business does.

**8. [S] How do you persist a rich domain model with an ORM without letting the ORM shape the domain?**
Keep ORM types in the adapter: the repository maps rows to a plain snapshot and the aggregate rebuilds itself (`restore`) with value objects; saving goes the other way and includes the version check. The aggregate has a factory for new instances that enforces creation rules and a restore path that trusts stored data. Watch the boundaries where objects lose their prototypes (clones, JSON, caches, queues) and always rebuild from plain data.
*Follow-up: what about lazy loading?* Avoid it inside aggregates; load the whole aggregate (it is small by design) and reference others by id.

## In a real codebase

This repository is a read-heavy analytics service, so most of its model is data rather than behaviour, and it shows two DDD ideas without the vocabulary. First, **ubiquitous language and bounded meanings**: CLAUDE.md §6 ("Fund identity") spends a whole paragraph on what a fund *is*. `FundInformation.regNum` is "the fund id, not always the SEO registration number", umbrella registrations hold several ETFs keyed `<regNum>-<tseCode>`, and `groupId` must never be used as a key because the source renumbered it. That is the work of pinning down an identity across two external contexts (MarketDataHub and fipiran) whose models disagree; [src/lib/fund-identity.ts](../../../../src/lib/fund-identity.ts) is the translation layer between them. Second, **value semantics for money**: §12 states that money stays a `bigint` in rials internally and becomes billion rials with two decimals only at the DTO edge, because market-wide sums exceed 2^53. That is the same reasoning as today's `Money`, applied with `bigint` instead of a class. There are no aggregates with invariants and no version-checked writes, which fits a service whose writes are idempotent upserts of synced data.

## Further reading

- Martin Fowler, "DDD_Aggregate" and "BoundedContext" (short definitions with references): https://martinfowler.com/bliki/DDD_Aggregate.html
- Vaughn Vernon, "Effective Aggregate Design" (the three-part essay on small aggregates and references by id): https://www.dddcommunity.org/library/vernon_2011/
- PostgreSQL documentation, numeric types (`numeric`, `integer`, `bigint` ranges): https://www.postgresql.org/docs/current/datatype-numeric.html

Next: [Day 116: Modular monolith](day-116-modular-monolith.md)
