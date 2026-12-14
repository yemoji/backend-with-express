# Day 29: REST design

**Day 29 · Phase 1: Express core · Week 5 · Level: Junior to Mid**

## Goal

By the end of today you can:

- model a domain as resources, name URLs, choose methods and status codes for every operation, and defend the choices;
- decide how to represent actions that are not CRUD (cancel an order, run a report) without turning the API into RPC;
- apply consistent representation rules: JSON field naming, dates, money, ids, null versus absent.

## Recall (10 min)

1. (Yesterday) Why must CORS handling run before authentication?
2. (Two days ago) What should a request logger redact, and why does `pino-http` need configuration for it?
3. (Eight days ago, Day 21) Which two causes make `/products/low-stock` return an "invalid id" error?

<details>
<summary>Answers</summary>

1. Preflights carry no credentials; auth would answer 401 and the browser would report a CORS failure. Error responses also need CORS headers.
2. `Authorization`, cookies, `Set-Cookie`, API keys and identity headers. The default request serializer logs all headers, so tokens would end up in log storage.
3. `/products/:id` is registered before the fixed path (so `low-stock` is captured as an id), or the `:id` validation runs for the fixed path first. Register fixed paths first.

</details>

## Concept (25 min)

### What REST means in practice

**REST** (Representational State Transfer) is an architectural style described by Roy Fielding. Its ideas, as they apply to HTTP APIs:

- **Resources** are the things your API exposes (a product, an order), each identified by a URL.
- Clients work with **representations** of resources (JSON documents), not with the resources themselves.
- **A uniform interface**: the same small set of methods (GET, POST, PUT, PATCH, DELETE) with the same meanings for every resource, so generic tooling (caches, proxies, clients) works.
- **Stateless** requests: each request carries everything the server needs (credentials, parameters). The server keeps no conversation state between requests, which is what lets you run many instances behind a load balancer (Day 99).
- **Cacheable** responses (Day 52).
- **Hypermedia** (links telling the client what it can do next): the part of REST almost no JSON API implements fully.

Most "REST APIs" are really *resource-oriented HTTP APIs*: sensible URLs, the right methods and status codes, JSON bodies. That is what interviewers mean, and what you build. The Richardson maturity model describes the steps: level 0 (one URL, one method, "POST everything"), 1 (separate resource URLs), 2 (proper HTTP methods and status codes), 3 (hypermedia links). Aim for level 2, use `Location` and `Link` headers where they help.

### Naming resources

| Rule | Good | Bad |
| ---- | ---- | --- |
| URLs are **nouns**; the method is the verb | `POST /orders` | `POST /createOrder`, `GET /getOrders` |
| **Plural** collection names | `/products`, `/products/7` | `/product/7` |
| Lowercase, **hyphens** between words | `/stock-movements` | `/stockMovements`, `/Stock_Movements` |
| **Hierarchy** only where ownership is real, at most one or two levels | `/products/7/movements` | `/warehouses/3/aisles/4/shelves/5/products/7` |
| Identifiers are opaque; do not leak internals | `/orders/9b5f…` | `/orders/by-db-row/102938` |
| Filtering, sorting, paging are **query parameters** | `/products?q=bolt&sort=price` | `/products/search/bolt/sort/price` |
| No file extensions or verbs in the path, representation by `Accept` | `GET /products` + `Accept: text/csv` | `/products/exportToCsv` |

(Day 16's `/products.csv` and `.ndjson` suffixes are a pragmatic exception: browsers and download links cannot send an `Accept` header. Content negotiation stays the cleaner design for programmatic clients.)

### Methods and status codes per operation

For a collection `/products` and a member `/products/:id`:

| Operation | Request | Success | Typical errors |
| --------- | ------- | ------- | -------------- |
| List | `GET /products` | `200` + list | `400`/`422` bad query, `401`, `403` |
| Read one | `GET /products/:id` | `200` | `404`, `401`, `403` |
| Create | `POST /products` | **`201`** + `Location: /products/<id>` + the created resource | `400` malformed, `409` duplicate key, `422` invalid, `415` |
| Replace | `PUT /products/:id` | `200` with the resource (or `204`) | `404`, `409`, `412` stale, `422` |
| Partial update | `PATCH /products/:id` | `200` with the resource (or `204`) | `404`, `409`, `412`, `422` |
| Delete | `DELETE /products/:id` | **`204`**, no body | `404`, `409` still referenced |
| Action | `POST /orders/:id/cancel` | `200` with the updated order (or `202`/`204`) | `404`, `409` wrong state |

Notes that separate a careful design from a sloppy one:

- **POST creates, PUT replaces.** `POST /products` lets the server choose the id; `PUT /products/:id` is idempotent and, in a strict reading, may create the resource at a client-chosen id (`201` if it did, `200` if it replaced). Most APIs allow `PUT` only for existing resources and answer `404` otherwise.
- **`PUT` needs the full representation**; omitted fields are cleared or reset. `PATCH` sends only the changes. Both are covered on Day 34.
- **`DELETE` on a missing resource**: `404` (the state afterwards is the same, so it is still idempotent). Some APIs return `204` to make retries uniform; both are defensible: pick one and document it. **Soft delete** (marking rows as deleted) is a data-model choice (Day 36) that is invisible at this layer: `DELETE` still returns `204`, subsequent `GET`s return `404`.
- **`409 Conflict`** is for a request that cannot succeed *given the current state*: duplicate SKU, an order in the wrong state, insufficient stock. **`422`** is for invalid content regardless of state. **`400`** for malformed syntax.
- **Authorization failures on a specific resource**: `404` if you want to hide its existence, `403` if existence is public. Be consistent (Day 62).

### Actions that are not CRUD

Real domains have verbs: cancel an order, publish a draft, reset a password. Options, from best to worst:

1. **Model it as a state change** with `PATCH`: `PATCH /orders/7 { "status": "cancelled" }`. Good when the action is just a field change with no side effects or extra inputs. Risk: clients can try illegal transitions, so the server must enforce the state machine and return `409`.
2. **Model it as a sub-resource that gets created**: `POST /orders/7/cancellations`, `POST /payments`. This is the most REST-pure option when the action produces something worth recording (a cancellation with a reason and a timestamp).
3. **A controller-style action endpoint**: `POST /orders/7/cancel`. Pragmatic, very common, easy to understand. It is RPC-flavoured, and fine when named consistently (`/{id}/{verb}` in kebab case) and when it is a `POST` (never `GET`: it changes state).

The lab uses (3) for `cancel` and `fulfil`, with the order status as a state machine enforced in the service (illegal transitions return `409 INVALID_ORDER_STATE`).

Long-running operations: respond `202 Accepted` with a `Location` of a *status resource* (`/exports/42`) that the client polls (`200` with `status: "running" | "done"`, and a link to the result). Day 85 builds it with a queue.

### Representations: JSON conventions

Decide once; document once.

| Topic | Convention (used in the lab) | Why |
| ----- | ---------------------------- | --- |
| Field names | `camelCase` | The natural form in JSON and JavaScript clients |
| Dates and times | ISO 8601 in **UTC** with `Z`: `2026-12-10T08:00:00.000Z`; pure dates `2026-12-10` | Unambiguous, sortable, no time-zone guessing |
| Money | **Integer in minor units** plus the currency: `{ "priceMinor": 1250, "currency": "USD" }` | Floats corrupt cents (0.1 + 0.2); a single currency can be implicit and documented |
| Identifiers | Strings in JSON for UUIDs; integers only when safe. 64-bit integers (BigInt) as **strings** | JSON numbers are doubles: integers above 2^53 lose precision |
| Absent vs `null` | `null` means "known to be empty"; an omitted field means "not provided / not requested". Be consistent; prefer returning every field of a resource with `null` where empty | Predictable shapes for clients |
| Booleans and enums | `true`/`false`; enums as lowercase or UPPER strings, never magic numbers | Self-describing |
| Collections | An **object envelope** with the array inside (`{ "items": […], "nextCursor": … }`), not a bare array | A bare array cannot carry paging data and cannot be extended without breaking clients |
| Single resources | The resource object itself, not `{ "data": … }` wrapping | Less nesting; headers and status already say it is a success |
| Errors | The shared error body (Day 25) | One handler |

Return what the client needs next: after `POST` returns the created resource (with server-generated id and timestamps), after `PATCH` returns the updated resource. That saves a round trip and removes a race.

### Statelessness, and what it forbids

"Stateless" means the server stores no *session context* between requests. It does not mean the system has no state: the database holds state. It does mean: no server-side "current page" or wizard step kept in process memory; authentication information travels with each request (token or session cookie that the server can validate from shared storage); any instance can serve any request. Sticky sessions and in-process caches of user state are red flags (Day 99).

### Common anti-patterns

- **Tunneling everything through POST** (`POST /api` with an `action` field): loses caching, safe/idempotent semantics and visibility in logs.
- **`GET` with side effects** (`GET /orders/7/cancel`): triggered by prefetchers and scanners.
- **Verbs in URLs** (`/getProduct?id=7`) and **200 for everything**.
- **Leaking the database schema** (table names, join tables, internal ids) through URLs and field names.
- **Inconsistent plurals and casing** across endpoints.
- **Huge, unbounded list responses** (always paginate: Day 30).
- **Nesting too deep.**
- **Different shapes for the same resource** in list and detail endpoints without documenting the difference (summaries versus details are fine when intentional).

## Code

A compact resource model for orders, showing the method and status choices. `src/day29/orders-sketch.ts`:

```ts
import express, { Router } from 'express';

type Status = 'pending' | 'paid' | 'cancelled' | 'fulfilled';
interface Order { id: string; status: Status; items: { productId: number; quantity: number }[]; totalMinor: number; createdAt: string }

const orders = new Map<string, Order>();
const transitions: Record<Status, Status[]> = {
  pending: ['paid', 'cancelled'],
  paid: ['fulfilled', 'cancelled'],
  cancelled: [],
  fulfilled: [],
};

const router = Router();

router.post('/orders', (req, res) => {
  const order: Order = { id: crypto.randomUUID(), status: 'pending', items: req.body.items, totalMinor: 0, createdAt: new Date().toISOString() };
  orders.set(order.id, order);
  res.status(201).location(`/orders/${order.id}`).json(order);                 // create: 201 + Location + body
});

router.get('/orders', (_req, res) => { res.json({ items: [...orders.values()], nextCursor: null }); });   // list: envelope

router.get('/orders/:id', (req, res) => {
  const order = orders.get(req.params.id);
  if (!order) { res.status(404).json({ error: { code: 'ORDER_NOT_FOUND' } }); return; }
  res.json(order);
});

function transition(to: Status): express.RequestHandler {
  return (req, res) => {
    const order = orders.get(String(req.params.id));
    if (!order) { res.status(404).json({ error: { code: 'ORDER_NOT_FOUND' } }); return; }
    if (!transitions[order.status].includes(to)) {
      res.status(409).json({ error: { code: 'INVALID_ORDER_STATE', details: { from: order.status, to } } });   // wrong state: 409
      return;
    }
    order.status = to;
    res.json(order);                                                                // action: 200 + the updated resource
  };
}
router.post('/orders/:id/cancel', transition('cancelled'));
router.post('/orders/:id/fulfil', transition('fulfilled'));

const app = express();
app.use(express.json());
app.use(router);
app.listen(3000, () => console.log('listening on :3000'));
```

```bash
npx tsx src/day29/orders-sketch.ts &
ID=$(curl -s -X POST localhost:3000/orders -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":2}]}' | jq -r .id)
curl -s -X POST localhost:3000/orders/$ID/cancel | jq .status                                 # "cancelled"
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/orders/$ID/fulfil              # 409
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/orders/does-not-exist                  # 404
```

## Build (20 min)

**Goal:** write down and implement the REST contract for orders in Stockroom, in memory for now (Postgres arrives in Week 6), with a state machine and stock side effects.

**Steps**

1. Update `docs/api-contract.md` (Day 2) with the final status code table for every Stockroom route using the conventions of today's lesson, plus a "representation rules" section (naming, dates, money, ids, null vs absent, list envelope).
2. Implement orders in the in-memory store:
   - `POST /orders`: body `{ "items": [{ "productId": 1, "quantity": 2 }] }`. Validation (`422`): 1 to 50 items; `quantity` an integer from 1 to 1000; no duplicate `productId`; every product must exist (`422 UNKNOWN_PRODUCT` with the offending ids in `details`). If any product has insufficient stock, `409 INSUFFICIENT_STOCK` with `details` listing each shortfall, and **nothing is changed** (all-or-nothing). Otherwise create the order (`status: 'pending'`, `unitPriceMinor` copied from the product at order time, `totalMinor`), record an `order`-reason stock movement per item (`delta` negative), respond `201` + `Location: /orders/<uuid>` + the order.
   - `GET /orders` (list envelope `{ items, nextCursor: null }`) and `GET /orders/:id` (`404 ORDER_NOT_FOUND`).
   - `POST /orders/:id/cancel`: allowed from `pending` or `paid`; creates `cancellation` movements returning the stock; `409 INVALID_ORDER_STATE` otherwise. `POST /orders/:id/fulfil`: only from `paid`. For the lab, add a dev-only `POST /_debug/orders/:id/mark-paid` to reach `paid` until the webhook exists (Day 69).
3. Extend the movement `reason` enum to `receipt | adjustment | order | cancellation`; the public `POST /products/:id/movements` accepts only `receipt` and `adjustment`.
4. Return `unitPriceMinor` as stored on the order lines, never recomputed from the current product price.
5. Write `scripts/orders-check.mjs` that exercises the whole flow and asserts each status code and the stock level before and after.

**Acceptance criteria**

```bash
curl -s -X POST localhost:3000/products/1/movements -H 'Content-Type: application/json' -d '{"delta":10,"reason":"receipt"}' > /dev/null
curl -si -X POST localhost:3000/orders -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":3}]}' | grep -i -E '^(HTTP|location)'
# HTTP/1.1 201 Created
# Location: /orders/<uuid>
curl -s localhost:3000/products/1 | jq .onHand                                      # 7

curl -s -X POST localhost:3000/orders -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":1000}]}' | jq '.error.code, .error.details'   # INSUFFICIENT_STOCK, shortfall list
curl -s localhost:3000/products/1 | jq .onHand                                      # still 7: all-or-nothing
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/orders -H 'Content-Type: application/json' -d '{"items":[]}'                                   # 422
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/orders -H 'Content-Type: application/json' -d '{"items":[{"productId":999,"quantity":1}]}'     # 422 UNKNOWN_PRODUCT
curl -s -X POST localhost:3000/orders/<uuid>/cancel | jq .status                    # "cancelled"; product 1 onHand back to 10
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/orders/<uuid>/cancel   # 409 INVALID_ORDER_STATE
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/orders/<uuid>/fulfil   # 409
node scripts/orders-check.mjs                                                       # all checks pass
```

<details>
<summary>Solution</summary>

`OrderService` (in `src/modules/orders/orders.service.ts`; the rest of the layering comes on Day 32):

```ts
import { randomUUID } from 'node:crypto';

import { AppError, ConflictError, NotFoundError, ValidationError } from '../../lib/errors.js';
import type { ProductStore } from '../../product-store.js';

export type OrderStatus = 'pending' | 'paid' | 'cancelled' | 'fulfilled';
export interface OrderLine { productId: number; quantity: number; unitPriceMinor: number }
export interface Order { id: string; status: OrderStatus; items: OrderLine[]; totalMinor: number; createdAt: string; updatedAt: string }

const TRANSITIONS: Record<OrderStatus, OrderStatus[]> = {
  pending: ['paid', 'cancelled'],
  paid: ['fulfilled', 'cancelled'],
  cancelled: [],
  fulfilled: [],
};

export class OrderService {
  private readonly orders = new Map<string, Order>();
  constructor(private readonly store: ProductStore) {}

  place(input: { items: { productId: number; quantity: number }[] }): Order {
    const { items } = input;
    const problems: { field: string; message: string }[] = [];
    if (items.length < 1 || items.length > 50) problems.push({ field: 'items', message: 'must contain 1 to 50 items' });
    const seen = new Set<number>();
    items.forEach((line, i) => {
      if (!Number.isInteger(line.quantity) || line.quantity < 1 || line.quantity > 1000) problems.push({ field: `items[${i}].quantity`, message: 'must be an integer from 1 to 1000' });
      if (seen.has(line.productId)) problems.push({ field: `items[${i}].productId`, message: 'duplicate product' });
      seen.add(line.productId);
    });
    if (problems.length > 0) throw new ValidationError(problems);

    const unknown = items.filter((l) => !this.store.get(l.productId)).map((l) => l.productId);
    if (unknown.length > 0) throw new AppError(422, 'UNKNOWN_PRODUCT', 'Some products do not exist', { details: { productIds: unknown } });

    // check everything first, change nothing until all lines are possible: all-or-nothing
    const shortfalls = items
      .map((l) => ({ productId: l.productId, requested: l.quantity, available: this.store.get(l.productId)!.onHand }))
      .filter((s) => s.requested > s.available);
    if (shortfalls.length > 0) throw new ConflictError('INSUFFICIENT_STOCK', 'Not enough stock for some items', shortfalls);

    const id = randomUUID();
    const lines: OrderLine[] = items.map((l) => ({ ...l, unitPriceMinor: this.store.get(l.productId)!.priceMinor }));
    for (const l of lines) this.store.addMovement(l.productId, -l.quantity, 'order');
    const now = new Date().toISOString();
    const order: Order = { id, status: 'pending', items: lines, totalMinor: lines.reduce((sum, l) => sum + l.quantity * l.unitPriceMinor, 0), createdAt: now, updatedAt: now };
    this.orders.set(id, order);
    return order;
  }

  get(id: string): Order {
    const order = this.orders.get(id);
    if (!order) throw new NotFoundError('order', id);
    return order;
  }

  list(): Order[] { return [...this.orders.values()]; }

  transition(id: string, to: OrderStatus): Order {
    const order = this.get(id);
    if (!TRANSITIONS[order.status].includes(to)) {
      throw new ConflictError('INVALID_ORDER_STATE', `Cannot go from ${order.status} to ${to}`, { from: order.status, to });
    }
    if (to === 'cancelled') for (const l of order.items) this.store.addMovement(l.productId, l.quantity, 'cancellation');
    order.status = to;
    order.updatedAt = new Date().toISOString();
    return order;
  }
}
```

Why the all-or-nothing check is written as "verify, then apply": the whole `place` function is synchronous, so no other request can run between the check and the changes, and an exception before the first `addMovement` leaves no partial state. This is the **single-process, synchronous** guarantee noted on Day 12; the moment `place` awaits a database call between check and update, two concurrent orders can both pass the check and oversell. Days 40 and 41 fix that with a transaction and a conditional update, and Day 49 proves it.

`addMovement` must accept the two new reasons for internal callers and be exposed publicly only for `receipt`/`adjustment`; in `movements.routes.ts` the `REASONS` list for the public route stays `['receipt', 'adjustment']`.

</details>

## Pitfalls

- **Verbs in URLs and POST for everything.** Loses HTTP semantics.
- **201 without `Location`**, or 200 for create. Clients and tooling use both.
- **200 with a failure body.** Breaks monitoring, caching and clients (Day 18).
- **Floats for money.** Use integer minor units.
- **Numbers above 2^53 in JSON.** Use strings.
- **Mutating state with `GET`.**
- **Bare-array list responses.** You cannot add paging info later without a breaking change.
- **Copying the product price at read time instead of order time.** The order total changes when the catalogue changes. Store line prices on the order.
- **State transitions enforced only in the client.** The service must reject illegal transitions (`409`).
- **Nested URLs three levels deep** and ids that must all be supplied to reach a resource.
- **Different error semantics per endpoint.** One catalog, one handler.
- **Designing from the database tables outward.** URLs and payloads are a contract with clients; the data model is an implementation detail behind it.

## Interview corner

**1. [J] What makes an API RESTful in practice?**
Resources identified by URLs (nouns, plural), standard HTTP methods with their semantics (GET reads, POST creates, PUT replaces, PATCH updates partially, DELETE removes), correct status codes, stateless requests, JSON representations and cacheability where possible. Most real APIs reach "level 2" of the Richardson model and add `Location`/`Link` headers instead of full hypermedia.
*Follow-up: what does stateless mean?* The server keeps no per-client conversation state between requests; each request carries what it needs, so any instance can serve it.

**2. [J] What do you return from `POST /products` and `DELETE /products/7`?**
`201 Created` with a `Location` header for the new resource and its representation in the body; `204 No Content` for a successful delete (and `404` if it does not exist).
*Follow-up: and when the product SKU already exists?* `409 Conflict` with a specific error code.

**3. [J] How would you design an endpoint to cancel an order?**
Either `POST /orders/{id}/cancel`, a pragmatic action endpoint, or model cancellation as a state change with `PATCH` or as a created sub-resource (`POST /orders/{id}/cancellations`) if the cancellation has its own data. It must be a POST/PATCH (never GET), enforce the state machine and return `409` for orders that cannot be cancelled.
*Follow-up: how do you keep it safe to retry?* Cancelling an already cancelled order can return the current state with `200` (idempotent outcome) or a `409`; either way document it and make the stock restoration happen once.

**4. [M] 400, 409 and 422: when each?**
400: the request cannot be understood (malformed JSON, wrong types at the syntax level). 422: syntactically valid but violating validation or business rules (negative price). 409: valid in itself but in conflict with the current state (duplicate SKU, wrong order status, insufficient stock). Using them consistently lets clients decide whether to fix the input or change their approach.
*Follow-up: where do you document it?* In the API contract and the error catalog, with one example per code.

**5. [M] Why return an object with an array inside for lists instead of a bare array?**
Because lists need metadata (next cursor, totals, filters applied) and a bare array has nowhere to put it; adding a wrapper later is a breaking change. An envelope also avoids historical JSON-hijacking concerns with top-level arrays and gives a stable extension point.
*Follow-up: and for single resources?* Return the resource itself; status code and headers already convey success, and extra nesting adds nothing.

**6. [M] How do you represent money and large ids in JSON?**
Money as an integer in minor units with an explicit currency (`priceMinor: 1250`), so arithmetic is exact; or decimals as strings if a currency has variable minor units. Ids above 2^53 (database `bigint`) as strings, because JSON numbers are IEEE doubles and silently lose precision in JavaScript clients.
*Follow-up: and timestamps?* ISO 8601 in UTC with `Z`; clients convert to local time for display.

**7. [S] Your team is split between REST and RPC-style endpoints (`/orders/{id}/cancel`). How do you decide?**
By the nature of the operation and the clients. Resource modelling pays off for CRUD-like state, caching and discoverability; action endpoints are clearer for operations with side effects and business rules. I'd keep a uniform convention (actions as `POST /{resource}/{id}/{verb}`), reserve `PATCH` for pure field updates, never put business actions behind `GET`, and encode the state machine in the service, so it is enforced regardless of which style the URL uses. For internal service-to-service calls with many verbs, gRPC may fit better than forcing REST (Day 110).
*Follow-up: what is the real cost of inconsistency?* Clients need per-endpoint special cases, documentation sprawls, and mistakes (retrying a non-idempotent call) become likelier.

**8. [S] How do you evolve a resource representation without breaking clients?**
Additive changes only within a version: new optional fields, new endpoints, new enum values announced in advance (clients must tolerate unknown values); never rename, remove, change types or tighten validation in place. Breaking changes ship in a new version (path or media type) with deprecation headers, metrics on old-version use and a sunset date. Document that clients must ignore unknown fields, and test the contract with example payloads from older clients.
*Follow-up: is adding a field really safe?* Usually, unless clients validate strictly or it changes semantics of existing behavior (default sort, pagination), which is why the rule is "tolerant readers" plus tests.

## In a real codebase

The repository's API is mostly **read-oriented resource and report endpoints**, and its route shapes show the naming rules in use. [src/routes.ts](../../../../src/routes.ts) mounts nouns under `/api`: `/funds`, `/managers`, `/profiles`, `/major-shareholders`, `/analytics`. A resource-style member route is `GET /api/managers/:managerId/summary` and `/history` (sub-resources of a manager) in `manager-detail.routes.ts`, and `GET /api/profiles/:profileId/bonds`. Fixed names such as `/funds/types`, `/funds/managers` and `/funds/overview` are collections or views rather than ids, registered before any parameterized route. The responses wrap results in a `{ data }` envelope (see `getFunds` in `analytics-funds.controller.ts`), the same "object, not bare payload" principle as the list envelope above. Exports are exposed as sub-resources with a representation suffix (`/analytics/brokers/ranking/export`, with `format=csv|json`) rather than a verb like `exportRanking`. The only write endpoints are in `src/modules/admin/admin.routes.ts` (`POST`, `PUT`, `PATCH`, `DELETE` under `/api/admin`), so the status-code decisions of this lesson (`201` plus `Location`, `204` on delete, `409` on conflicts) apply there, not to the analytics reads. This service has no business "actions" like order cancellation; that is the gap Stockroom fills.

## Further reading

- Roy Fielding, "Architectural Styles and the Design of Network-based Software Architectures", chapter 5 (REST): https://ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm
- Microsoft, "RESTful web API design" guidance: https://learn.microsoft.com/azure/architecture/best-practices/api-design
- RFC 9110, HTTP Semantics: https://www.rfc-editor.org/rfc/rfc9110
