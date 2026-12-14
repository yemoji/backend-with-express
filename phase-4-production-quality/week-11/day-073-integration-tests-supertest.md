# Day 73: Integration tests with supertest: separating the app from the server

**Day 73 · Phase 4: Production quality · Week 11 · Level: Mid**

## Goal

By the end of today you can:

- split an Express service into an **app factory** (`createApp(deps)`, no side effects) and a **composition root** that listens, so tests can build as many isolated apps as they like;
- write HTTP-level tests with **supertest**: status, headers, body, auth, validation, error envelope, idempotency, ownership;
- decide what belongs in HTTP tests and what stays in unit tests, and keep the HTTP suite fast and deterministic.

## Recall (10 min)

1. (Day 72) Why can a fake unit of work not prove that parallel orders never oversell?
2. (Day 25) What are the parts of Stockroom's error envelope, and which status does a body-parser failure (`entity.parse.failed`) map to?
3. (Day 62) Why does a request for another customer's order answer `404` and not `403`?

<details>
<summary>Answers</summary>

1. A fake runs one `await` at a time and its `reserve` is atomic by construction, so there is no interleaving that could expose a read-then-write race; only a real database with real concurrent connections can.
2. `{ error: { code, message, requestId, details? } }`; broken JSON is `400` with code `INVALID_JSON` (and an oversized body `413 PAYLOAD_TOO_LARGE`), never `500`.
3. `403` would confirm that the order exists; `404` makes a foreign order indistinguishable from a missing one, which stops id enumeration.

</details>

## Concept (25 min)

> Run today with Vitest 5.1.2, supertest 7.3.2, Express 5.3.0 and Zod 3.25 on Node 22.20: a ten-test HTTP suite over the `OrdersService` of Day 72, wired to the in-memory fakes. Day 74 swaps the fakes for a real PostgreSQL.

### Why the app must not listen

If `import { app } from './app.js'` also calls `app.listen(3000)`, then every test file that imports it starts a server, ports collide, the process never exits, and you cannot give each test its own fresh dependencies. I tested the failure mode: a module that calls `app.listen(0)` at import time kept `node` alive until `timeout 3` killed it (exit code 124). The cure is a standard split:

| Piece | Responsibility | Side effects |
| --- | --- | --- |
| `createApp(deps)` in `src/app.ts` | build the Express app: middleware, routers, error handlers; receive its collaborators as arguments | **none**: no `listen`, no environment reads, no database connection |
| `src/server.ts` (the **composition root**) | read config, build the real dependencies (Prisma, Redis, services), call `createApp`, `listen`, install signal handlers | all of them |
| `test/support/app-factory.ts` | build the same app with fakes (or a test database) | none outside the test process |

The same split makes graceful shutdown (Day 80), metrics and tracing initialization (Days 81–82) and a worker entry point (`src/worker.ts`, Day 85) easy: they are other composition roots.

### What supertest does

`supertest` wraps an HTTP client around your app. Given an Express `app` (a function), it starts an **ephemeral server on port 0** for the duration of each request, so there is nothing to port-allocate and nothing to close:

```ts
await request(app).post('/v1/orders').set(bearer('tok-ana')).set('Idempotency-Key', 'k').send({ items }).expect(201);
```

- It is a **thenable**: always `await` it (or `return` it); a forgotten `await` lets the test finish before the assertions run.
- `.expect(status)`, `.expect('Header', /regex/)` and `.expect((res) => …)` assert and throw on mismatch. The messages are readable: my one failing test said `expected 404 "Not Found", got 401 "Unauthorized"`.
- `request.agent(app)` keeps cookies between calls (session tests, Day 58), `.attach()` sends multipart files, `.send(Buffer).type('application/octet-stream')` sends raw bodies (webhooks, Day 69), `.buffer(true).parse(...)` collects streamed bodies such as CSV exports.
- **Speed:** 200 sequential `GET /v1/health/live` requests through supertest took 807 ms: about 4 ms per request, including the per-request server start. A suite of a few hundred HTTP tests with fakes runs in a second or two.

The ten HTTP tests plus the fourteen service tests of Day 72 and the earlier ones ran together in about half a second (`Duration 543ms`, 68 tests).

### What belongs in an HTTP test

HTTP tests exercise what unit tests skip: **routing, middleware order, parsing, validation, authentication, authorization, serialization, status codes, headers and the error envelope.** They should *not* re-test every business rule (that is the service's unit suite): one happy path and the status-code mapping of each failure is enough.

A useful checklist per endpoint:

| Concern | Example from today's suite |
| --- | --- |
| Success shape | `POST /v1/orders` answers `201`, `Content-Type: application/json`, a `Location: /v1/orders/<id>` header, and the order body |
| Idempotency | the same `Idempotency-Key` answers `200` with the *same* order id and stock changes once |
| Authentication | no token, a bad token and a `Basic` header all answer `401` |
| Validation | missing key, empty list, unknown field (`role`), zero quantity: `422` with `VALIDATION_ERROR` |
| Domain errors | unknown product `404 PRODUCT_NOT_FOUND`, short stock `409 INSUFFICIENT_STOCK`, body exactly `{ error: { code, message } }` |
| Parser errors | broken JSON `400 INVALID_JSON`; a 200 kB body against the 100 kB limit `413` |
| Authorization | the owner and a manager read the order; another customer gets the same `404` body as for a missing id (`expect(foreign.body).toEqual(missing.body)`) |
| Platform | no `X-Powered-By`; health without auth; unknown routes use the envelope; `X-Request-Id` is echoed in errors |

**A failing test that taught something.** My first run failed one test: `GET /v1/nope` expected `404` but got `401`. The request carried no token, and every route under `/v1` except health sits behind `authenticate`, so an *unauthenticated* caller learns nothing about which paths exist: unknown path and known path both answer `401`. That is the deny-by-default design of Day 62 working as intended; the test's expectation was wrong, so I added a token. It is also a small proof that integration tests find *interaction* effects (middleware order) that unit tests cannot.

> **Express 4 vs 5:** in Express 5 an `async` route handler that throws (or returns a rejected promise) is forwarded to the error middleware automatically, which is what makes the handlers above free of `try/catch` and lets the `AppError` flow into `errorHandler`. In Express 4 the same handler would leave the request hanging (and an unhandled rejection) unless wrapped (Day 24); a supertest test for a thrown error is the quickest way to prove which behaviour you have.

### Designing the test helpers

- **A builder for the app** (`buildTestApp()`): returns `{ app, world }` and is called in `beforeEach`, so each test starts from a clean state and tests can run in any order.
- **Small request helpers** (`bearer(token)`, `order(items, key, token)`) keep tests short and readable; do not hide the assertions in helpers.
- **Fake authentication** through an `Authenticator` port: tests use `Bearer tok-ana`. Do not sign real JWTs in every test; keep one or two tests of the real middleware (Day 75).
- **No real time and ids:** the clock and id generator are injected, so `createdAt` and `id` are predictable.
- **One reason to fail:** assert the status first (`.expect(201)` fails with a clear message before the body assertions run).

## Code (20 min)

### The app factory

```ts
// src/app.ts
import express, { type Express, type RequestHandler } from 'express';
import { z } from 'zod';
import { errorHandler, notFound } from './http/errors.js';
import { AppError, ValidationError } from './orders/errors.js';
import type { OrdersService } from './orders/orders.service.js';
import type { Order } from './orders/ports.js';

export interface Principal { userId: string; role: 'customer' | 'manager' }
export interface Authenticator { verify(token: string): Promise<Principal | undefined> }
export interface OrderQueries { findById(id: string): Promise<Order | undefined> }
export interface AppDeps { orders: OrdersService; orderQueries: OrderQueries; auth: Authenticator }

declare module 'express-serve-static-core' { interface Request { principal?: Principal } }

const placeBody = z.object({ items: z.array(z.object({ productId: z.number().int().positive(), quantity: z.number().int() }).strict()).min(1).max(50) }).strict();

export function createApp(deps: AppDeps): Express {
  const app = express();
  app.disable('x-powered-by');
  app.use(express.json({ limit: '100kb' }));

  const authenticate: RequestHandler = async (req, _res, next) => {
    const token = /^Bearer (\S+)$/.exec(req.get('authorization') ?? '')?.[1];
    const principal = token ? await deps.auth.verify(token) : undefined;
    if (!principal) throw new AppError(401, 'UNAUTHENTICATED', 'Authentication required');
    req.principal = principal;
    next();
  };

  const v1 = express.Router();
  v1.get('/health/live', (_req, res) => { res.json({ status: 'ok' }); });
  v1.use(authenticate);

  v1.post('/orders', async (req, res) => {
    const key = req.get('idempotency-key');
    if (!key || key.length > 128) throw new ValidationError('Idempotency-Key header is required (1 to 128 characters)');
    const parsed = placeBody.safeParse(req.body);
    if (!parsed.success) throw new ValidationError(parsed.error.issues.map((i) => `${i.path.join('.') || 'body'}: ${i.message}`).join('; '));
    const { order, replayed } = await deps.orders.place({ customerId: req.principal!.userId, idempotencyKey: key, items: parsed.data.items });
    res.status(replayed ? 200 : 201).set('Location', `/v1/orders/${order.id}`).json(order);
  });

  v1.get('/orders/:id', async (req, res) => {
    const order = await deps.orderQueries.findById(req.params.id);
    const p = req.principal!;
    if (!order || (p.role === 'customer' && order.customerId !== p.userId)) throw new AppError(404, 'ORDER_NOT_FOUND', 'Order not found');   // same answer for foreign and missing (Day 62)
    res.json(order);
  });

  app.use('/v1', v1);
  app.use(notFound);
  app.use(errorHandler);
  return app;
}
```

### The error handler and 404

```ts
// src/http/errors.ts
import type { ErrorRequestHandler, RequestHandler } from 'express';
import { AppError } from '../orders/errors.js';

export const notFound: RequestHandler = (req) => { throw new AppError(404, 'NOT_FOUND', `Route not found: ${req.method} ${req.path}`); };

export const errorHandler: ErrorRequestHandler = (err: unknown, req, res, _next) => {
  const requestId = req.get('x-request-id') ?? undefined;
  if (err instanceof AppError) { res.status(err.statusCode).json({ error: { code: err.code, message: err.message, requestId } }); return; }
  const status = (err as { status?: number }).status;
  if (typeof status === 'number' && status >= 400 && status < 500) {
    const type = (err as { type?: string }).type;
    res.status(status).json({ error: { code: type === 'entity.too.large' ? 'PAYLOAD_TOO_LARGE' : type === 'entity.parse.failed' ? 'INVALID_JSON' : 'BAD_REQUEST', message: 'The request could not be processed', requestId } });
    return;
  }
  res.status(500).json({ error: { code: 'INTERNAL_ERROR', message: 'Internal server error', requestId } });
};
```

### The composition root

```ts
// src/server.ts
import { createApp } from './app.js';
// composition root: build real dependencies here, never inside createApp
export function start(port: number, deps: Parameters<typeof createApp>[0]) {
  const server = createApp(deps).listen(port);
  return server;
}
```

In Stockroom the real `server.ts` also reads `config`, creates the Prisma client and Redis connections, builds `OrdersService(prismaUow, systemClock, uuidIds)`, installs `SIGTERM` handling and calls `listen`. `createApp` never sees `process.env`.

### The test app builder

```ts
// test/support/app-factory.ts
import type { Express } from 'express';
import { createApp, type Authenticator, type OrderQueries, type Principal } from '../../src/app.js';
import { OrdersService } from '../../src/orders/orders.service.js';
import { FakeWorld, fixedClock, sequenceIds } from './fakes.js';

export const USERS: Record<string, Principal> = { 'tok-ana': { userId: 'ana', role: 'customer' }, 'tok-ben': { userId: 'ben', role: 'customer' }, 'tok-mgr': { userId: 'mia', role: 'manager' } };
export const bearer = (token: string) => ({ Authorization: `Bearer ${token}` });

export function buildTestApp(): { app: Express; world: FakeWorld } {
  const world = new FakeWorld().addProduct({ id: 1, priceMinor: 125, onHand: 10 }).addProduct({ id: 2, priceMinor: 40, onHand: 3 });
  const auth: Authenticator = { verify: async (t) => USERS[t] };
  const orderQueries: OrderQueries = { findById: async (id) => world.orders.find((o) => o.id === id) };
  const orders = new OrdersService(world.uow(), fixedClock('2026-03-01T10:00:00.000Z'), sequenceIds());
  return { app: createApp({ orders, orderQueries, auth }), world };
}
```

### The HTTP tests

```ts
// test/orders.http.test.ts
import request from 'supertest';
import { beforeEach, describe, expect, it } from 'vitest';
import { bearer, buildTestApp } from './support/app-factory.js';
import type { FakeWorld } from './support/fakes.js';
import type { Express } from 'express';

let app: Express; let world: FakeWorld;
beforeEach(() => { ({ app, world } = buildTestApp()); });
const order = (items: unknown, key = 'k-1', token = 'tok-ana') => request(app).post('/v1/orders').set(bearer(token)).set('Idempotency-Key', key).send({ items });

describe('POST /v1/orders', () => {
  it('201 with Location and the order body', async () => {
    const res = await order([{ productId: 1, quantity: 2 }]).expect(201).expect('Content-Type', /json/);
    expect(res.headers.location).toBe(`/v1/orders/${res.body.id}`);
    expect(res.body).toMatchObject({ status: 'pending', totalMinor: 250, customerId: 'ana' });
  });
  it('replays the same key with 200 and the same order', async () => {
    const first = await order([{ productId: 1, quantity: 1 }], 'dup').expect(201);
    const second = await order([{ productId: 1, quantity: 1 }], 'dup').expect(200);
    expect(second.body.id).toBe(first.body.id);
    expect(world.stockOf(1)).toBe(9);
  });
  it('401 without a token, with a bad token and with a malformed header', async () => {
    await request(app).post('/v1/orders').send({}).expect(401);
    await order([{ productId: 1, quantity: 1 }], 'k', 'nope').expect(401);
    await request(app).post('/v1/orders').set('Authorization', 'Basic abc').send({}).expect(401);
  });
  it('422 for a missing Idempotency-Key, an empty list, unknown fields and bad quantities', async () => {
    await request(app).post('/v1/orders').set(bearer('tok-ana')).send({ items: [{ productId: 1, quantity: 1 }] }).expect(422);
    await order([]).expect(422);
    const unknown = await request(app).post('/v1/orders').set(bearer('tok-ana')).set('Idempotency-Key', 'k').send({ items: [{ productId: 1, quantity: 1 }], role: 'admin' }).expect(422);
    expect(unknown.body.error.code).toBe('VALIDATION_ERROR');
    await order([{ productId: 1, quantity: 0 }]).expect(422);
  });
  it('404 for an unknown product and 409 for insufficient stock, both in the error envelope', async () => {
    const missing = await order([{ productId: 99, quantity: 1 }]).expect(404);
    expect(missing.body).toEqual({ error: { code: 'PRODUCT_NOT_FOUND', message: 'product 99 not found' } });
    const short = await order([{ productId: 2, quantity: 4 }]).expect(409);
    expect(short.body.error.code).toBe('INSUFFICIENT_STOCK');
  });
  it('400 for broken JSON and 413 for a big body, never 500', async () => {
    const broken = await request(app).post('/v1/orders').set(bearer('tok-ana')).set('Content-Type', 'application/json').send('{"items": ').expect(400);
    expect(broken.body.error.code).toBe('INVALID_JSON');
    await request(app).post('/v1/orders').set(bearer('tok-ana')).set('Idempotency-Key', 'k').send({ items: [], pad: 'x'.repeat(200_000) }).expect(413);
  });
  it('echoes the request id in errors', async () => {
    const res = await request(app).get('/v1/nope').set(bearer('tok-ana')).set('X-Request-Id', 'req-123').expect(404);
    expect(res.body.error.requestId).toBe('req-123');
  });
});

describe('GET /v1/orders/:id (ownership)', () => {
  it('owner and manager see it; another customer gets the same 404 as a missing id', async () => {
    const created = await order([{ productId: 1, quantity: 1 }]).expect(201);
    const url = `/v1/orders/${created.body.id}`;
    await request(app).get(url).set(bearer('tok-ana')).expect(200);
    await request(app).get(url).set(bearer('tok-mgr')).expect(200);
    const foreign = await request(app).get(url).set(bearer('tok-ben')).expect(404);
    const missing = await request(app).get('/v1/orders/nope').set(bearer('tok-ben')).expect(404);
    expect(foreign.body).toEqual(missing.body);
  });
});

describe('platform behaviour', () => {
  it('does not send X-Powered-By and answers health without auth', async () => {
    const res = await request(app).get('/v1/health/live').expect(200);
    expect(res.headers['x-powered-by']).toBeUndefined();
    expect(res.body).toEqual({ status: 'ok' });
  });
  it('unknown routes use the envelope', async () => {
    const res = await request(app).get('/v1/definitely-not-here').set(bearer('tok-ana')).expect(404);
    expect(res.body.error.code).toBe('NOT_FOUND');
  });
});
```

All ten tests passed. `GET /v1/orders/:id` in this sketch reads through an `OrderQueries` port (a read model), separate from the service that writes orders; that is a common CQRS-flavoured split and keeps the service small.

## Build (20 min)

**Goal:** Stockroom's HTTP layer is covered by fast supertest tests, and `app.ts` can be imported without side effects.

**Steps**

1. Refactor: move everything that creates sockets, connections or reads `process.env` out of `src/app.ts` into `src/server.ts`. `createApp(deps)` takes the services and the authenticator as arguments and returns the Express app. Prove it: `grep -n "listen\|process.env\|new PrismaClient" src/app.ts` prints nothing.
2. Add `test/support/app-factory.ts` with a `buildTestApp()` that uses your Day 72 fakes (products, stock, orders) and a fake authenticator with three users (two customers, one manager).
3. Write HTTP tests for **products**: `GET /v1/products` (pagination `limit`/`cursor`, `limit=0` and `limit=1000` rejected with `422`), `POST /v1/products` (manager `201` with `Location`, customer `403`, anonymous `401`, duplicate SKU `409`, unknown field `422`), `PATCH` with `If-Match` (`412` for a stale ETag), and `GET` with `If-None-Match` (`304`).
4. Write HTTP tests for **orders** as in the example (at least 14 tests), including the idempotent replay and the ownership matrix (owner, other customer, manager, anonymous).
5. Write a **table-driven authorization matrix** test: an array of `{ method, path, anonymous, customer, manager }` expected statuses for at least 10 routes, run with `test.each`, replacing the manual script of Day 62.
6. Add a test that `GET /v1/anything` with a malformed `Authorization` header, an expired-looking token and a very long header (over 16 kB: use a raw `http` client if supertest refuses) never answers `500`.
7. Add the **raw body** test for the webhook route from Day 69: send the exact bytes with `.set('Content-Type', 'application/json').send(Buffer.from(body))` and the HMAC header, and prove that a re-serialized body fails.
8. Count requests: time the suite (`npm test`); record in `notes/day-073.md` the milliseconds per HTTP test and the slowest test (`--reporter=verbose` shows durations).
9. Break things on purpose (three mutations: remove the `authenticate` call from the router, change `201` to `200`, drop the unknown-field check) and record which tests fail.

**Acceptance criteria**

```bash
grep -n "listen\|process.env\|new PrismaClient" src/app.ts          # no output: the factory has no side effects
npm test                                                             # green; at least 25 HTTP tests; whole suite under 5 s
npx vitest run test/orders.http.test.ts --reporter=verbose | grep -c "✓"     # 14 or more
# mutation: delete `v1.use(authenticate);` and the 401 tests must fail
sed -i 's/v1.use(authenticate);/\/\/ v1.use(authenticate);/' src/app.ts && npm test -s; git checkout src/app.ts
node -e "import('./dist/app.js').then(() => console.log('imported'))"         # prints 'imported' and exits by itself (build first)
```

<details>
<summary>Solution notes</summary>

- **Why `createApp` takes a deps object.** One parameter object grows without breaking call sites and lets a test override only what it needs (`{ ...defaults, auth: fakeAuth }`).
- **Why the error handler reads `status`/`type`.** `express.json()` errors are plain `Error` objects with `status` and `type`; the handler maps 4xx ones to the envelope. Without that branch they would be reported as `500` (Day 64).
- **`304` and `412` tests.** Compute the expected ETag from the first response (`res.headers.etag`) instead of hard-coding it; then send it back in `If-None-Match`/`If-Match`.
- **Do not share the app between tests** unless it is stateless; fresh app, fresh fakes. Building the app is cheap (a few milliseconds).
- **Log noise.** Give `createApp` a logger dependency and pass a silent one in tests; otherwise `pino-http` fills the test output.
- **`supertest` and `app.listen`.** If you pass the *server* returned by `listen` instead of the app, supertest uses that port and you must close it. Passing the app avoids that.
- **Timeouts in tests.** Vitest's default test timeout is five seconds; a hanging request (a forgotten `next()` or `res.end()`) shows up as a timeout, which is a useful failure.
- **The matrix test generalizes Day 62's script.** If a route is added to the route inventory (Day 64) without a row in the matrix, make a test fail by comparing the two lists.

</details>

## Pitfalls

- **Calling `app.listen` (or connecting to databases) at import time**, so tests hang, collide or leak handles.
- **Forgetting `await`** on a supertest chain, or using the callback `.end(done)` style and swallowing errors.
- **Sharing one app and mutable state across tests**, which makes results depend on order.
- **Asserting too much** (the entire body with timestamps and ids) so tests break for irrelevant reasons; assert the fields that matter and use `toMatchObject`.
- **Re-testing business rules through HTTP**, making the suite slow and duplicated; test the mapping, not every rule.
- **Real authentication in every test** (signing tokens, hitting the database for users) instead of a fake authenticator plus a few real-middleware tests.
- **Hiding assertions inside helpers**, so a failing test does not show what was expected.
- **Testing only the happy path**: the value of HTTP tests is in the 401/403/404/409/422/413 paths.
- **Mocking the HTTP client or Express** itself (`req`/`res` objects by hand) instead of using supertest.
- **Leaving network access on** in unit and integration tests (real e-mail, real payment API).
- **Ignoring the log output and timing** of the suite; a slow or noisy suite stops being run.
- **Treating a `401` on an unknown route as a bug** without remembering the deny-by-default design.

## Interview corner

**1. [J] Why do you separate `app` from `server` in an Express project?**
So tests can import and exercise the app without opening a port, and so that process-level concerns (listening, config, signal handling, connecting to databases) live in one composition root. It also lets you create multiple isolated app instances.
*Follow-up: what happens if `app.js` calls `listen` at import?* Tests collide on the port, the process does not exit, and you cannot inject fakes.

**2. [J] What is supertest and how does it avoid port conflicts?**
A library that makes HTTP assertions against an Express app. It starts the app on an ephemeral port (port 0) for each request, so there are no fixed ports to manage, and exposes a chainable API (`.post().set().send().expect()`).
*Follow-up: how do you test cookies?* `request.agent(app)` stores cookies between requests.

**3. [M] What should be tested at the HTTP level and what at the unit level?**
Unit tests cover business rules and edge cases quickly; HTTP tests cover routing, middleware order, validation, auth, status codes, headers, serialization and the error envelope, with one or two happy paths. The two layers should not duplicate each other.
*Follow-up: where do you test that a database constraint produces `409`?* In an integration test with the real database (Day 74).

**4. [M] How do you authenticate in HTTP tests without slowing them down?**
Inject an authenticator port with a fake that maps test tokens to principals; test the real JWT middleware separately in a few focused tests. Never depend on a live identity provider.
*Follow-up: how do you make sure the fake does not hide a real bug?* Keep tests that use real signed tokens for the verifier, and run the authorization matrix against the real middleware in at least one suite.

**5. [M] How do you test idempotent endpoints?**
Send the same request twice with the same key and assert the same resource is returned (status `200` instead of `201` for the replay), that side effects happened once (stock, outbox, emails), that a different key or customer creates a new resource, and that a failed first attempt can be retried.
*Follow-up: what about two identical requests in parallel?* That needs a real database (unique constraint and transactions); test it in the integration or concurrency suite.

**6. [M] A test passes locally and times out in CI. What do you check?**
Open handles (servers, intervals, connections not closed), dependence on test order or on the clock, ports, real network calls, resource limits in CI (CPU/memory/containers), and unawaited promises. Run with `--reporter=verbose`, reproduce in isolation, and make timing explicit with fake timers or injected clocks.
*Follow-up: would you raise the timeout?* Only after understanding the cause.

**7. [S] Design the test strategy for a REST API with 120 endpoints.**
Generate a route inventory with access levels and drive a matrix test (every route by role: 401/403/404/200); write HTTP tests per resource for the success shape, validation and the error mapping; unit-test business rules in services; use a real PostgreSQL container for repository contracts and concurrency-sensitive flows; contract-test responses against OpenAPI; a small number of smoke tests after deploy; keep everything deterministic (injected clock/ids) and the unit and HTTP layers under a few seconds.
*Follow-up: how do you keep it maintainable?* Test builders, naming conventions, one fake per port with a contract test, and deleting tests that only mirror implementation.

## In a real codebase

This repository has the structure that the split needs, with one difference. [src/server.ts](../../../../src/server.ts) is already a small composition root: it imports `app` from `./app.js`, starts warm-up, calls `app.listen(config.port, …)` and installs `SIGINT`/`SIGTERM` handlers, while [src/app.ts](../../../../src/app.ts) only builds the Express app (`cors`, `requestLogger`, `express.json()`, the routers, `notFound`, `errorHandler`) and exports a **constant** `app` rather than a factory: `export const app = express();` at module load. Importing it from a test therefore works without opening a port (it does not call `listen`), which is exactly the property that matters, but the app is a singleton whose collaborators are imported modules (`auth`, `router`), so a test cannot swap the gateway authentication or the services; it would run the real `auth` middleware (with its dev-bypass for non-production, CLAUDE.md §7) and the real services behind the routers. A supertest suite for this service would therefore be an integration test against a real database (Day 74) with the `X-USER-INFO` header set the way the gateway does, instead of fakes through `createApp`; turning `app.ts` into a factory (`createApp({ auth, router })`) would be the refactor if fakes were wanted.

The error handling is the part to check first when writing such tests: [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts) maps `AppError` to the envelope and everything else to a generic `500`, so a supertest case for broken JSON would, by reading the code, receive `500 INTERNAL_ERROR` rather than `400` (the gap named on Day 64); a test like today's `'400 for broken JSON'` is how that gap would be found and then pinned.

## Further reading

- supertest on GitHub (API and examples): https://github.com/forwardemail/supertest
- Express documentation, "Writing middleware" and "Error handling": https://expressjs.com/en/guide/error-handling.html
- Vitest documentation, "Test context", "Hooks" (`beforeEach`, `afterEach`) and test timeouts: https://vitest.dev/guide/
- Martin Fowler, "Integration Test" (what "integration" can mean): https://martinfowler.com/bliki/IntegrationTest.html
- Node.js documentation, `server.close()` and idle connections: https://nodejs.org/api/http.html#serverclosecallback

Next: [Day 74: test databases](day-074-test-databases.md)
