# Day 120: Microservices: when and when not; sync vs async communication

**Day 120 · Phase 6: Architecture · Week 18 · Level: Senior**

## Goal

By the end of today you can:

- explain what a microservice is (an independently deployable unit that owns its data), what the style buys and what it costs, using measured numbers rather than slogans;
- decide, for a given organisation and system, whether to split, what to split first and how (strangler fig, extraction from a modular monolith), and recognise a distributed monolith;
- choose synchronous or asynchronous communication for each interaction between services, and say what each choice does to latency, availability and coupling.

## Recall (10 min)

1. (Day 119) You must move order placement to its own service next year. Name four things you do in the monolith now.
2. (Day 113) What is a composition root, and why does it make swapping an in-process adapter for an HTTP adapter cheap?
3. (Day 89) During a rolling deploy, two versions of the code run at once. What rule does that impose on database migrations?

<details>
<summary>Answers</summary>

1. A coarse public API for the Orders module that can become an HTTP or gRPC contract; no other module reading Orders' tables, and Orders reading no one else's; no cycles in the module graph; events published through an outbox with versioned payloads; use cases free of Express and Prisma types; the one transaction that spans Orders and Inventory documented with its replacement designed.
2. It is the single place near the entry point that creates the long-lived objects and wires them. The use cases depend on ports, so replacing `CatalogFacade` with an `HttpCatalogClient` that implements the same port is a change in one file; no business code changes.
3. Every migration must work for both the old and the new code: expand first (add, never rename or drop), deploy the code, contract later. Migrate before the new code runs, and keep the schema backward compatible, because rolling back code is easy and rolling back data is not.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows, Express 5.3.0, both "services" on one machine over loopback. Numbers between real hosts are larger, not smaller.

### What a microservice is

A **microservice** is a deployable unit that:

1. **can be deployed alone**: its own build, its own pipeline, its own release schedule, without coordinating with other services;
2. **owns its data**: nobody else reads or writes its tables; other services go through its API or its events;
3. **covers one business capability**: usually one bounded context (Day 115), owned by one team.

The size is not the point. A "micro" service with 50,000 lines that satisfies these three rules is fine; a 300-line service that shares a database with four others and must be released together with them is not a microservice at all. It is a module of a distributed monolith.

Day 116 gave you a modular monolith: modules with public APIs, owned tables and no cycles, in **one process**. Microservices take exactly those boundaries and put a **network** between them. Everything that follows is the price and the payoff of that network.

```text
modular monolith                                    microservices
+------------------------------------------+        +---------+   HTTP/gRPC   +---------+
| orders  --getPrices()-->  catalog        |        | orders  | ------------> | catalog |
|   |  (function call, ~0.2 µs)            |        |  svc    |   (~400 µs,   |  svc    |
|   +--- one transaction ---> inventory    |        +----+----+  can fail,    +----+----+
|                                          |             |       can be slow)      |
|          one database                    |          own DB                    own DB
+------------------------------------------+        events through a broker, sagas instead of one transaction
```

### What a network call really costs

Today's Code section runs the same `getPrices(ids)` as a function and as an HTTP call to an Express server on the same machine:

| Call | p50 | p99 |
| ---- | --- | --- |
| In-process function | 0.2 µs | 1.4 µs |
| HTTP over loopback, keep-alive, JSON | 400 µs | 1.4–1.7 ms |

That is about 2,000 times slower **in the best case**: same machine, no TLS, no load balancer, no sidecar proxy, a warm connection pool. Between hosts you add the network round trip, TLS and every proxy in the path. A request that makes ten sequential calls to other services spends milliseconds just in transport before any work happens.

Latency is the smallest part of the bill. A function call either returns or throws. A network call has a **third outcome: you do not know**. The request may not have arrived, may have arrived and failed, or may have succeeded with the answer lost on the way back. When the callee is down, our measurement got `TypeError: fetch failed` with cause `ECONNRESET` in 2 ms; when it is **slow** instead, the caller waits until its timeout fires, holding a socket, memory and often a database connection. Slow is worse than down. Day 125 is entirely about this.

The classic list of what developers wrongly assume about networks is the **fallacies of distributed computing**: the network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology does not change; there is one administrator; transport cost is zero; the network is homogeneous. Each microservice boundary makes your system depend on every one of them being handled.

### Availability multiplies

If a request needs five services **synchronously**, each available 99.9% of the time and failing independently, the request succeeds only when all five do:

```text
0.999 ^ 5 = 0.99501   →  99.5% available
99.9%  of 30 days = 43 minutes of failure
99.5%  of 30 days = 3.6 hours of failure
```

A chain of synchronous calls is **less** available than its weakest link, not as available. This is why senior designs push work off the synchronous path: an event consumed later does not make the request fail when the consumer is down.

### What you buy

| Benefit | When it is real |
| ------- | --------------- |
| **Independent deployment** | Teams ship on their own schedule without a release train. Real only if contracts are versioned and backward compatible (Day 127). |
| **Independent scaling** | One component has a very different load profile (an image resizer, a search indexer, a hot read path) and scaling it alone saves money. |
| **Fault isolation** | A crash or memory leak in reporting cannot take down checkout. Real only with timeouts, breakers and bulkheads (Day 125); without them, failures cascade over the network instead. |
| **Security isolation** | Payment card data lives in one small service with its own network rules and audit scope (PCI DSS scope reduction is a common, legitimate reason). |
| **Technology choice** | One component needs a different runtime or datastore. Useful occasionally; a zoo of stacks is an operational cost. |
| **Team autonomy** | Many teams can work without stepping on each other. This is the reason that most often justifies the cost. |

The last row is tied to **Conway's law**: "organizations which design systems … are constrained to produce designs which are copies of the communication structures of these organizations" (Melvin Conway, 1968). Service boundaries that match team boundaries let teams move independently; boundaries that cut across teams force every change into a meeting. Microservices are as much an organisational choice as a technical one.

### What you pay

- **Distributed data.** No joins across services and no transaction across services. "Place an order" that reserved stock and inserted the order in one Postgres transaction (Day 46) becomes a **saga** with compensations (Day 123), and reads that joined orders with products become API composition or a replicated read model (Day 124).
- **Partial failure** on every call: timeouts, retries, idempotency, circuit breakers (Days 122 and 125).
- **Messaging infrastructure**: a broker, an outbox, consumers that tolerate duplicates and reordering (Days 121–123).
- **Operations**: one pipeline, dashboard, alert set, on-call rotation and dependency-upgrade stream per service; distributed tracing becomes mandatory, not optional (Day 82).
- **Testing**: an end-to-end test needs many services running; you replace much of it with contract tests (Day 75) and accept that some bugs only appear in integration.
- **Versioning**: every API and every event schema is now a public contract with consumers you may not know (Day 127).

### The distributed monolith

The worst outcome is paying all of those costs and getting none of the benefits. Signs:

- services **share a database** or read each other's tables;
- a feature needs changes in four services that must be **deployed together, in order**;
- long **synchronous call chains** (A → B → C → D) on the request path, so one slow service makes everything slow;
- a "common" library with business logic that every service must upgrade in lockstep;
- services split by **technical layer** (a "data service", a "validation service") rather than by business capability.

A distributed monolith is strictly worse than the monolith it came from: the same coupling, plus the network.

### When, and when not

| Situation | Recommendation |
| --------- | -------------- |
| New product, one or two teams, domain still being discovered | **Modular monolith.** Boundaries are guesses; moving one inside a repository is a refactor, between services a migration. |
| Many teams blocked by one release train and one codebase | Extract services **along team and bounded-context lines**, starting with the module whose team is most blocked. |
| One component has a very different scaling or availability profile | Extract **that** component; leave the rest. |
| A component needs hard security or compliance isolation | Extract it; the reduced audit scope pays for the network. |
| "We want to use a different language for X" | Rarely enough alone. Check whether a worker process or a library solves it. |
| "Microservices are best practice" / "to be like big tech" | No. That is cargo culting, and interviewers listen for it. |

Note the middle ground. Stockroom already runs **two processes from one codebase** (the api and the worker, Day 88) that share a database. That is a common, healthy shape: it isolates background load from request latency without splitting data ownership.

### How to split, when you do

1. **Start from a modular monolith with enforced boundaries** (Day 116). The module's public API becomes the service's API, its owned tables become the service's database, its events are already going through an outbox.
2. **Extract one module at a time**, the one with the strongest force behind it. Run it in a separate process, called through an adapter that implements the same port (today's Build proves this for one edge).
3. **Move the data last and carefully**: copy, dual-run, verify, switch reads, switch writes, remove the old tables (the expand/contract of Day 45, across databases).
4. For a legacy system without modules, use the **strangler fig** pattern (Martin Fowler): put a routing layer (the gateway of Day 111) in front, implement one route at a time in the new service, route traffic to it, and let the old system shrink until it can be removed.

### Communication: synchronous vs asynchronous

Every interaction between two services falls into one of three kinds:

| Kind | Example in Stockroom | Natural style |
| ---- | -------------------- | ------------- |
| **Query**: "tell me X" | Orders needs the current prices of products 1, 4, 9 | Synchronous request/response (HTTP, gRPC), or a local copy of the data kept up to date by events |
| **Command**: "do X" | Orders asks Payments to charge 5,000 | Synchronous if the caller needs the answer to continue; otherwise a message on a queue |
| **Event**: "X happened" | `order.placed`, `stock.changed` | Asynchronous publish; the publisher does not know or wait for subscribers |

**Synchronous** (HTTP/JSON, gRPC from Day 110):

- simple to write, debug and trace; the caller gets an answer or an error now;
- **temporal coupling**: the callee must be up and fast at this moment, or the caller fails or waits;
- availability multiplies along the chain; latency adds up;
- every call needs a timeout, a retry policy that respects idempotency, and usually a breaker.

**Asynchronous** (a broker, Day 121):

- the publisher continues as soon as the broker has the message; consumers can be down, slow or added later without the publisher knowing;
- absorbs bursts: a queue is a buffer;
- costs: **eventual consistency** (the reader may not see the change yet, Day 124), duplicate and out-of-order delivery (Day 122), harder debugging (a flow is spread across consumers), and a broker to run;
- a request that needs the result now cannot simply "go async"; you must change the user-facing contract (`202 Accepted` + status resource, Day 29) or keep that one call synchronous.

A good rule for senior answers: **synchronous for what the user is waiting for, asynchronous for everything else.** "Place an order" needs stock reserved and a total now; the confirmation email, the loyalty points, the reporting projection and the warehouse pick list do not.

### Data needed across services

Orders needs product names and prices; Reporting needs everything. Two patterns:

- **API composition**: call the owner at read time. Always fresh, but adds latency and availability coupling to every read.
- **Replicated read model**: the consumer keeps its own copy (a projection) of the fields it needs, updated from the owner's events. Fast and independent of the owner's availability, but stale by the event lag (Day 124 measures it) and the consumer must handle replays.

Orders should copy the **price at order time** into `order_items.unit_price_minor` anyway (lab rule since Day 36): that is not a cache, it is a fact of the order.

### Express 4 vs Express 5

Calling another service from a route handler is usually `await fetch(...)` inside an `async` handler. In **Express 5**, a rejection (`fetch failed`, `TimeoutError`) reaches your error middleware automatically. In **Express 4**, the same rejection is an unhandled promise rejection and the request **hangs** until the client gives up, unless you wrap the handler (`asyncHandler`) or install `express-async-errors` (Day 24). A distributed system makes this failure far more frequent, because remote calls fail far more often than local code.

## Code (20 min)

The same query as a function and as a service. Install in a scratch folder: `npm i express && npm i -D tsx typescript @types/node @types/express`, with `"type": "module"` in `package.json`.

```ts
// d120/call-cost.ts: the same "get prices" query as a function call and as an HTTP call to another server.
import express from 'express';
import { once } from 'node:events';
import type { AddressInfo } from 'node:net';

const PRICES = new Map<number, number>(Array.from({ length: 1000 }, (_, i) => [i + 1, 1000 + i]));

// Catalog as a module: a function
function getPrices(ids: number[]) { return ids.map((id) => ({ productId: id, priceMinor: PRICES.get(id) ?? null })); }

// Catalog as a service: the same function behind HTTP
const catalog = express();
catalog.get('/prices', (req, res) => {
  const ids = String(req.query.ids ?? '').split(',').map(Number);
  res.json(getPrices(ids));
});
const server = catalog.listen(0); await once(server, 'listening');
const base = `http://localhost:${(server.address() as AddressInfo).port}`;

async function remoteGetPrices(ids: number[]) {
  const res = await fetch(`${base}/prices?ids=${ids.join(',')}`, { signal: AbortSignal.timeout(500) });
  if (!res.ok) throw new Error(`catalog answered ${res.status}`);
  return (await res.json()) as ReturnType<typeof getPrices>;
}

function pct(xs: number[], p: number) { const s = [...xs].sort((a, b) => a - b); return s[Math.min(s.length - 1, Math.floor(p * s.length))]!; }
async function measure(name: string, n: number, fn: () => unknown) {
  for (let i = 0; i < 200; i++) await fn();                       // warm up (JIT, connection pool)
  const t: number[] = [];
  for (let i = 0; i < n; i++) { const s = process.hrtime.bigint(); await fn(); t.push(Number(process.hrtime.bigint() - s) / 1000); }
  console.log(`${name.padEnd(28)} p50=${pct(t, 0.5).toFixed(1).padStart(7)} µs   p99=${pct(t, 0.99).toFixed(1).padStart(7)} µs`);
}

const ids = [1, 4, 9, 16, 25];
await measure('in-process function call', 5000, () => getPrices(ids));
await measure('HTTP call, same machine', 5000, () => remoteGetPrices(ids));

// What the caller sees when the callee is down
server.close(); server.closeAllConnections();
const t = Date.now();
try { await remoteGetPrices(ids); } catch (e) { console.log(`catalog down: ${(e as Error).name}: ${(e as Error).message} (cause: ${((e as Error).cause as { code?: string })?.code}) after ${Date.now() - t} ms`); }
```

Run: `npx tsx d120/call-cost.ts`. Output from two runs:

```text
in-process function call     p50=    0.2 µs   p99=    1.3 µs
HTTP call, same machine      p50=  400.6 µs   p99= 1669.4 µs
catalog down: TypeError: fetch failed (cause: ECONNRESET) after 2 ms

in-process function call     p50=    0.2 µs   p99=    1.4 µs
HTTP call, same machine      p50=  400.6 µs   p99= 1410.5 µs
catalog down: TypeError: fetch failed (cause: ECONNRESET) after 3 ms
```

What to notice:

- **The ratio, not the absolute number.** Your machine will differ; the three orders of magnitude will not.
- **The p99/p50 ratio** is about 1 for the function's microseconds of noise and 3.5 to 4 for HTTP. Tails grow with every hop (Day 92's percentiles).
- **The failure mode.** `fetch` wraps the network error: `TypeError: fetch failed` with the real code in `cause`. The code here is `ECONNRESET` because the pooled keep-alive socket was closed under the client; a fresh connection to a stopped process gets `ECONNREFUSED`. Your error mapping has to read `cause`, not `message`.
- **The timeout.** `AbortSignal.timeout(500)` is on every remote call. Without it, a callee that accepts the connection and never answers holds the caller forever. Day 125 builds on this.

## Build (20 min)

**Goal:** Stockroom has a written service-boundary map, an ADR that records "modular monolith first" with the forces that would justify extracting a module, and one module edge proven extractable by running it over HTTP with no change to the use cases.

**Steps**

1. **`docs/architecture/service-map.md`.** One section per module from `docs/architecture/modules.md` (Day 116): `identity`, `catalog`, `inventory`, `orders`, `payments`, `reporting`, `events`. For each, write:
   - owned tables;
   - public API (the functions in its `index.ts`) and which of them are queries vs commands;
   - events it publishes and events it consumes;
   - external dependencies (payment provider, mail, Redis);
   - **extraction forces**, each scored 0–2: different scaling profile, availability or isolation requirement, security or compliance scope, a team that needs its own release schedule, a technology need.
2. **Interaction table.** In the same file, one row per cross-module interaction: caller, callee, kind (query, command, event), "does the user wait for it?" (yes/no), and the style it would use **if** the two were separate services (sync HTTP/gRPC, async event, or local read model). Mark every interaction that currently shares a **transaction** (orders + inventory in place-order) and write what would replace it (a saga with a reservation, Day 123).
3. **Availability budget.** For the `POST /v1/orders` path, list every synchronous dependency (Postgres, Redis for idempotency or rate limiting, the payment provider) and compute the path's availability if each is 99.9% and independent. Write which ones you could take off the synchronous path and how.
4. **Prove one edge.** Orders depends on a `ProductPrices` port that the composition root implements with `CatalogFacade` (Day 116). Write `experiments/extract-catalog/`:
   - `catalog-server.ts`: a tiny Express app that exposes `GET /internal/prices?ids=1,2` by calling `CatalogFacade.getPrices` (built with the real composition root and database);
   - `http-product-prices.ts`: an adapter implementing `ProductPrices` with `fetch`, `AbortSignal.timeout(300)`, and errors mapped to a domain error (`CatalogUnavailable`);
   - `place-order-over-http.ts`: builds the `PlaceOrder` use case with the HTTP adapter instead of the facade, places one order, and prints the result and the time spent in `getPrices`.
   Run it with the catalog server up (order placed), then with it stopped (a clean `CatalogUnavailable`, no hang, no stock reserved).
5. **`docs/adr/005-modular-monolith-first.md`.** Context (team size, domain maturity, the forces from step 1), decision (stay a modular monolith; keep api and worker as two processes of one codebase), consequences (one transaction for place-order is allowed and documented; no cross-module table access; events through the outbox), alternatives considered (extract Payments now; extract Reporting now), and **the triggers** that would reopen the decision, with numbers where you can (for example "reporting queries exceed 30% of database CPU", "a second team owns payments").

**Acceptance criteria**

```bash
test -f docs/architecture/service-map.md && grep -c "^## " docs/architecture/service-map.md      # >= 7 (one per module)
grep -iE "saga|reservation" docs/architecture/service-map.md                                     # the place-order transaction has a planned replacement
test -f docs/adr/005-modular-monolith-first.md && grep -iE "^## (context|decision|consequences|alternatives)" docs/adr/005-modular-monolith-first.md | wc -l   # 4

npx tsx experiments/extract-catalog/catalog-server.ts &          # listens on 3101
npx tsx experiments/extract-catalog/place-order-over-http.ts     # {"orderId":"…","status":"pending","totalMinor":…} and "getPrices over HTTP: … ms"
kill %1
npx tsx experiments/extract-catalog/place-order-over-http.ts     # CatalogUnavailable within ~300 ms; exit code 1
psql "$DATABASE_URL" -c "select count(*) from orders where created_at > now() - interval '1 minute'"   # only the first run created an order
npx vitest run                                                   # still green: the app itself did not change
```

<details>
<summary>Solution notes</summary>

- **The HTTP adapter**:

```ts
// experiments/extract-catalog/http-product-prices.ts
import type { ProductPrices, ProductPrice } from '#modules/orders/index.js';   // the port, exported by Orders for adapters
import { Money } from '#shared/money.js';

export class CatalogUnavailable extends Error {
  constructor(cause: unknown) { super('Catalog is unavailable', { cause }); this.name = 'CatalogUnavailable'; }
}

export class HttpProductPrices implements ProductPrices {
  constructor(private readonly baseUrl: string, private readonly timeoutMs = 300) {}
  async getPrices(ids: number[]): Promise<ProductPrice[]> {
    let res: Response;
    try {
      res = await fetch(`${this.baseUrl}/internal/prices?ids=${ids.join(',')}`, { signal: AbortSignal.timeout(this.timeoutMs) });
    } catch (e) { throw new CatalogUnavailable(e); }                                   // refused, reset, TimeoutError
    if (res.status >= 500) { await res.body?.cancel(); throw new CatalogUnavailable(new Error(`status ${res.status}`)); }
    if (!res.ok) throw new Error(`catalog answered ${res.status}`);                    // a 4xx is our bug, not an outage
    const body = (await res.json()) as Array<{ productId: number; priceMinor: number; currency: string }>;
    return body.map((p) => ({ productId: p.productId, price: Money.of(p.priceMinor, p.currency) }));
  }
}
```

  Note what changed: the DTO must now be **serialised** (`Money` becomes `{ priceMinor, currency }` and back), the call can fail in new ways, and a 4xx and a 5xx mean different things. None of that existed with the facade.
- **Why `getPrices` is called before the unit of work**: since Day 114 the use case reads prices first and runs the transaction afterwards, so the remote call never holds a database connection. If yours calls it inside `uow.run`, move it: a network call inside a transaction is the pool-exhaustion bug of Day 100.
- **A reasonable availability budget** for `POST /v1/orders`: Postgres and Redis (idempotency keys) on the synchronous path, plus the payment provider if it is called before answering. 0.999³ ≈ 99.7%. Taking payment off the request path (answer `201` with `status: pending`, let the saga charge, Day 123) removes the least reliable dependency from the user's wait.
- **Typical forces found**: Payments scores highest (an external provider, security scope, its own retry and breaker needs); Reporting second (heavy reads that compete with order writes; already a candidate for a read replica, Day 100). Catalog and Inventory score low and are tightly linked by the place-order transaction.

</details>

## Pitfalls

- **Splitting by technical layer** (an "auth service", a "database service", a "validation service") instead of by business capability: every feature crosses every service.
- **Shared database between services**: the schema becomes a contract nobody owns, and a migration needs every team.
- **Synchronous call chains on the user's path**: availability multiplies down and latency adds up; one slow service makes everything slow (and with no timeouts, everything hangs).
- **Extracting before the boundary is stable**: a wrong boundary inside a monolith is a refactor; between services it is a data migration and an API deprecation.
- **No timeouts on remote calls.** The default for `fetch` is to wait until the connection or the platform gives up; a callee that accepts and never answers holds your request, socket and memory.
- **Calling another service inside a database transaction**: the transaction holds a pool connection and row locks for the whole remote round trip (Day 100).
- **Treating `fetch failed` as one error**: the cause (`ECONNREFUSED`, `ECONNRESET`, `TimeoutError`, `UND_ERR_*`) decides whether a retry is safe.
- **An Express 4 service without an async wrapper**: every rejected remote call becomes a hung request.
- **Microservices for a small team** that then spends its time on pipelines, brokers and tracing instead of the product.

## Interview corner

**1. [J] What is a microservice?**
A service that can be deployed on its own, owns its data so nobody else touches its tables, and covers one business capability, usually owned by one team. Size is not the definition; independent deployability and data ownership are. If two services must be released together or share tables, they are one system split badly.
*Follow-up: is a service with 200 lines automatically a microservice?* No. If it shares a database with others or cannot be deployed alone, it is a module of a distributed monolith.

**2. [J] Name three costs of microservices compared with a monolith.**
Every call between services is a network call that is slower and can fail or hang, so you need timeouts, retries and idempotency. Data is distributed, so you lose joins and transactions across services and need sagas and eventual consistency. And operations multiply: pipelines, monitoring, tracing, versioning of APIs and events, and contract tests for every service.
*Follow-up: how much slower is a network call?* In my measurement, about 2,000 times: 0.2 µs for a function, 400 µs for HTTP over loopback, before TLS, proxies or a real network.

**3. [M] When would you choose microservices over a modular monolith?**
When a concrete force justifies the network: several teams blocked by one release train, a component with a very different scaling or availability profile, a security or compliance scope worth isolating (payments), or a genuine technology need. For a new product with one or two teams I start with a modular monolith with enforced boundaries, then extract a module when one of those forces appears, starting with the strongest one.
*Follow-up: what is the strangler fig pattern?* A routing layer in front of an old system sends one route at a time to a new implementation, until the old system has nothing left and can be removed.

**4. [M] What is a distributed monolith, and how do you recognise one?**
Services that are separate processes but still coupled like a monolith: a shared database, features that need several services deployed together in order, long synchronous call chains, a shared library with business logic upgraded in lockstep. It has the network costs of microservices and the coupling of a monolith, so it is worse than either.
*Follow-up: how do you get out of it?* Merge services that always change together, give each remaining service exclusive ownership of its tables, and replace synchronous chains with events and local read models where the user does not wait.

**5. [M] Synchronous or asynchronous communication: how do you decide for one interaction?**
I ask whether the user is waiting for the result. If yes (reserve stock, compute the total), a synchronous call with a timeout, a retry policy and a breaker. If no (send the email, update reporting, notify the warehouse), an event through a broker, because it removes temporal coupling: the consumer can be down without failing the request, and bursts are buffered. Async costs eventual consistency, duplicates and harder debugging, so I do not use it where the caller needs the answer.
*Follow-up: the caller needs a slow result. Now what?* Change the contract: `202 Accepted` with a status resource or a callback, and process asynchronously.

**6. [S] Five services each have 99.9% availability. What is the availability of a request that calls all five synchronously, and what do you do about it?**
About 0.999⁵ ≈ 99.5%, if failures are independent: roughly 3.6 hours of failure a month instead of 43 minutes. I would take calls off the synchronous path where the user does not need them (events), replace remote queries with local read models fed by events, add fallbacks for non-critical data (serve the product without recommendations), and protect the remaining calls with timeouts inside a request budget and circuit breakers so a slow dependency fails fast instead of piling up.
*Follow-up: are failures really independent?* Often not: shared infrastructure (a database cluster, DNS, a network zone) fails them together, which makes the real number worse in correlated incidents.

**7. [S] You are asked to split Stockroom into services. Where do you start and what breaks first?**
I start from the module boundaries we already enforce and score extraction forces per module. Payments is the first candidate: external provider, security scope, its own resilience needs. The hardest edge is Orders and Inventory, which share one transaction in place-order; across services that becomes a saga with a stock reservation and compensations, and the invariant "stock never below zero" moves from a database constraint to the Inventory service's own transaction plus a reservation expiry. Reporting's joins break too and become projections fed by events.
*Follow-up: what do you do before any extraction?* Make the module's API coarse and serialisable, publish its events through an outbox with versioned payloads, and run it over HTTP in an experiment to find the hidden assumptions.

**8. [S] How does Conway's law influence service boundaries?**
A system's structure tends to mirror the communication structure of the organisation that builds it. If service boundaries cut across teams, every change needs cross-team coordination and the services end up coupled; if they follow teams and bounded contexts, teams can deploy independently. So I design boundaries together with team ownership, and I am suspicious of a microservices plan for a team of five.
*Follow-up: what is the "inverse Conway manoeuvre"?* Changing team structure deliberately so the architecture you want becomes the natural outcome.

## In a real codebase

This repository is a single deployable built as two processes from one codebase: `npm run dev` starts the Express API ([src/server.ts](../../../../src/server.ts)) and `npm run worker` starts the Temporal worker ([src/temporal/worker.ts](../../../../src/temporal/worker.ts)), sharing one Postgres schema through Prisma. That is the middle ground described above: background synchronisation load is isolated from request latency without splitting data ownership. The genuinely remote dependency is MarketDataHub, reached over gRPC through [src/grpc/call.ts](../../../../src/grpc/call.ts). Its rate limit is per API key across all of MarketDataHub's services, so [src/grpc/rate-limiter.ts](../../../../src/grpc/rate-limiter.ts) keeps one shared limiter per process and its comment says "run only one worker per API key": a constraint that exists only because the dependency is behind a network and shared with other clients. That is today's lesson in one comment: a remote dependency's limits become your deployment rules.

## Further reading

- Martin Fowler and James Lewis, "Microservices" (the original definition and its characteristics): https://martinfowler.com/articles/microservices.html
- Martin Fowler, "Strangler Fig Application": https://martinfowler.com/bliki/StranglerFigApplication.html
- Martin Fowler, "MonolithFirst": https://martinfowler.com/bliki/MonolithFirst.html

Next: [Day 121: Message brokers: RabbitMQ and Kafka](day-121-message-brokers.md)
