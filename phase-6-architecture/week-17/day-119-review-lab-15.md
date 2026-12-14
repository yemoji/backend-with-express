# Day 119: Review and Lab 15 (Week 17): a mini-Express from scratch

**Day 119 · Phase 6: Architecture · Week 17 · Level: Senior**

Today you consolidate Days 113–118 and build **minix**, a small Express-like library: layers, routers, routes, parameters, mounting, error middleware, `next('route')` and `next('router')`, async errors, a final handler and a JSON body parser. One behaviour suite runs against **real Express 5 first**, which proves every expectation is a true Express behaviour, and then against minix. When both are green you have rebuilt the core of Day 117 and can explain it from memory. The day also checks the architecture work of Days 113–116 on Stockroom.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–75 | Lab 15: minix against the behaviour suite |
| 75–85 | Stockroom checks for Days 113–116 |
| 85–90 | Self-assessment |

## Goal

By the end of today you can:

- explain the week as one argument: dependencies point toward the business rules (Days 113–116), so the framework is a replaceable adapter (Day 118) whose internals you understand well enough to rebuild (Day 117);
- implement a router with a layer stack, a `next()` walk, prefix stripping, error mode and a synchronous-depth guard, and prove it equals Express on 15 behaviours;
- check that a test suite really protects what it claims, by mutating the implementation and watching the right test fail.

## Explain these out loud (60–90 seconds each)

1. SOLID in a service, dependency injection vs inversion, the composition root, and the captive dependency with a real consequence (Day 113).
2. Hexagonal architecture: driving and driven ports, where Express belongs, and how a transaction spans several ports without a network call inside it (Day 114).
3. Entities, value objects and aggregates; why money is not a float; what a version column prevents (Day 115).
4. A modular monolith: public entry points, data ownership, no cycles, and how you enforce them in a TypeScript repo (Day 116).
5. One request's path through Express: `app.handle`, the stack, `Layer.match`, `trimPrefix`, `route.dispatch`, error mode, the sync guard (Day 117).
6. Express vs Fastify vs Koa vs Hono vs NestJS: what each decides for you, one number for each, and which you would pick for three different situations (Day 118).
7. A five-minute story: "We want to move Stockroom's order placement to a separate service next year. What do you do now?"

## Quiz (15 questions)

**1. [J]** What is a composition root, and what should never happen outside it?

<details><summary>Answer</summary>

The one place near an entry point (`server.ts`, `worker.ts`) that creates the long-lived objects (config, clients, repositories, services, routers) and wires them; it also closes them on shutdown. Business code never creates infrastructure (`new PrismaClient`, `new Redis`), never reads `process.env`, and never reaches for a global instance.

</details>

**2. [J]** Name the four steps of an Express route that acts as a driving adapter.

<details><summary>Answer</summary>

Validate the request's shape; build a command with the authenticated actor; call the use case; map the result or the domain error to a status code and body.

</details>

**3. [J]** Why does `Money.of(19.99, 'USD')` throw, and how is 10.00 split three ways?

<details><summary>Answer</summary>

Money is held as an integer of minor units, so 19.99 is not a valid amount (use 1999). Splitting 1000 cents into thirds by rounding gives 333 × 3 = 999; allocation hands out the remainder one cent at a time: 334, 333, 333.

</details>

**4. [J]** What does `express()` return, and how does Node call it?

<details><summary>Answer</summary>

A function `(req, res, next)` with application methods mixed in. `http.createServer(app)` registers it as the request listener, so Node calls `app(req, res)` for each request, which calls `app.handle` and then the router.

</details>

**5. [M]** Three concurrent requests by alice, bob and carol are all audited as alice. What is the bug, and give two fixes.

<details><summary>Answer</summary>

A captive dependency: a singleton audit service received the first request's context in its constructor and kept it. Fixes: pass the actor per call; build the service per request (a request scope); or keep the singleton and read the context from `AsyncLocalStorage`.

</details>

**6. [M]** Placing an order reserves stock, then the payment is declined. Where is the payment call relative to the transaction, and what happens on a decline?

<details><summary>Answer</summary>

After the commit: holding a transaction (a pool connection and row locks) across a remote call is a pool-exhaustion bug under load. On a decline, a second transaction compensates: stock is returned through a cancellation movement and the order is marked cancelled. A recovery job (or the outbox and a saga) handles crashes between the commit and the payment result.

</details>

**7. [M]** Without a version check, the payment webhook and a customer's "add line" both save the same order. What did Day 115 measure, and what is the fix?

<details><summary>Answer</summary>

Both saves succeeded and the last one won: the order ended `pending` with a total of 3,100 although 1,000 had been paid, so the payment was lost. Optimistic concurrency: `UPDATE ... WHERE id = $1 AND version = $2`, zero rows updated = conflict, then a 409/412 or a reload-and-retry when the operation is safe to repeat.

</details>

**8. [M]** Why did `no-restricted-imports` find only 1 of 3 deep imports on Day 116?

<details><summary>Answer</summary>

It matches the import **string**. An alias such as `#modules/catalog/internal/...` contains the module path, but a relative `../../catalog/internal/...` written from inside another module does not. The local rule resolves each import against the importing file and compares module folders, so it also catches relative and dynamic imports.

</details>

**9. [M]** In Express 5, which two lines make an `async` handler's rejection reach the error handler, and where are they?

<details><summary>Answer</summary>

In `Layer.prototype.handleRequest` (router package, `lib/layer.js`): `const ret = handlePromise(fn(req, res, next))` and `if (ret) ret.then(noop, function (error) { next(error || new Error('Rejected promise')) })`. Express 4's `handle_request` has only the `try/catch`.

</details>

**10. [M]** A mounted router at `/v1/products` receives `GET /v1/products/42?x=1`. What are `req.url`, `req.baseUrl` and `req.originalUrl` inside it, and when are they restored?

<details><summary>Answer</summary>

`/42?x=1`, `/v1/products` and `/v1/products/42?x=1`. `trimPrefix` cut the prefix before calling the layer; when that layer calls `next`, the parent's `next` restores `req.url` and `req.baseUrl` before testing the following layers.

</details>

**11. [M]** Why did Fastify answer `/products/abc` with 500 on Day 118, and what is the fix?

<details><summary>Answer</summary>

The params schema rejected `abc` before the handler with an error carrying `statusCode: 400`, `code: 'FST_ERR_VALIDATION'` and `validation`, but the custom `setErrorHandler` mapped every unknown error to 500. Handle `error.validation` (as 422 in Stockroom's convention) and keep any `statusCode < 500`.

</details>

**12. [S]** NestJS under `tsx`: every request to a controller fails with "Cannot read properties of undefined". Explain and give two fixes.

<details><summary>Answer</summary>

Nest injects by constructor parameter type, read from `design:paramtypes` metadata that only `emitDecoratorMetadata` produces. esbuild (and so `tsx`) does not emit it, so the dependency is `undefined`. Fix: name the dependency with `@Inject(Token)`, or build with `tsc` or SWC with `emitDecoratorMetadata` enabled.

</details>

**13. [S]** When would you keep Stockroom on Express 5, and what single measurement would change your mind?

<details><summary>Answer</summary>

Keep it while routes are database-bound and the team knows Express: framework CPU is a small part of each request, and the adapters keep a later switch cheap. A profile under production-like load showing framework code dominating CPU on hot, cheap routes (the gateway, auth checks, cache hits), with CPU cost or tail latency there mattering, would justify moving those routes to Fastify, adapter by adapter.

</details>

**14. [S]** Your modular monolith's Catalog must refuse deleting a product that has orders, but Orders already depends on Catalog. How do you avoid the cycle?

<details><summary>Answer</summary>

Invert the edge: Catalog defines a `ProductUsage` port (`isReferenced(productId)`), Orders provides the implementation, and the composition root wires it. Alternatively, put the rule in a use case above both modules, or let Catalog keep a projection of referenced products from Orders' events. Then check the module graph in CI.

</details>

**15. [S]** You must move order placement to its own service next year. What do you do in the monolith now?

<details><summary>Answer</summary>

Make the Orders module extractable: a coarse public API that can become an HTTP or gRPC contract; no other module reading Orders' tables, and Orders reading no one else's (prices through Catalog's API or port); no cycles; events through an outbox with versioned payloads; use cases free of Express and Prisma types; the one transaction that spans Orders and Inventory documented, with its replacement (a reservation with expiry or a saga) designed. Then the extraction is a deployment change plus that one consistency change, not a rewrite.

</details>

## Lab 15: minix

Reference: [lab/checkpoints.md, W17](../../lab/checkpoints.md#w17--day-119-lab-15-mini-express).

**State at the end.** `experiments/minix/` contains `src/` (`types.ts`, `layer.ts`, `route.ts`, `router.ts`, `application.ts`, `index.ts`) and `test/behaviour.test.ts`. `npm run test:minix` runs the suite against Express 5 and against minix, and both pass. The Stockroom-style products router runs on minix unchanged. Stockroom itself passes the Day 113–116 checks below.

**Rules.** No dependencies in `src/`: only `node:http` and the language. The suite is the spec. Do not change an expectation to make minix pass: if Express passes it, minix must too.

### 1. Set up and see the spec pass on Express

```bash
mkdir -p experiments/minix/src experiments/minix/test
# package.json (Stockroom root): "test:minix": "vitest run experiments/minix"
```

Create `src/index.ts` exporting `minix`, `json` and `Router` as stubs that throw, put the suite below into `test/behaviour.test.ts`, and run `npm run test:minix`: the 15 `express` tests pass and the 15 `minix` tests fail. That is your starting point. The suite imports with `.ts` extensions like the other experiments, so it needs `allowImportingTsExtensions` in the `tsconfig` that covers `experiments/` (Vitest itself does not care).

```ts
// experiments/minix/test/behaviour.test.ts: ONE suite, run against real Express 5 and against minix.
// Express passing proves each expectation is a real Express behaviour; minix passing proves the clone.
import { describe, it, expect } from 'vitest';
import request from 'supertest';
import express from 'express';
import * as minixLib from '../src/index.ts';

type Fn = (...a: any[]) => any;
interface Kit { name: string; app: () => any; Router: () => any; json: () => Fn }
const kits: Kit[] = [
  { name: 'express', app: () => express(), Router: () => express.Router(), json: () => express.json() },
  { name: 'minix', app: () => minixLib.minix(), Router: () => minixLib.Router(), json: () => minixLib.json() },
];

describe.each(kits)('$name', ({ app: makeApp, Router, json }) => {
  it('1. a route with a param answers 200 with JSON', async () => {
    const app = makeApp();
    app.get('/products/:id', (req: any, res: any) => res.status(200).json({ id: req.params.id }));
    const r = await request(app).get('/products/42');
    expect(r.status).toBe(200);
    expect(r.headers['content-type']).toMatch(/^application\/json/);
    expect(r.body).toEqual({ id: '42' });
  });

  it('2. unknown path and wrong method are both 404 (no automatic 405)', async () => {
    const app = makeApp();
    app.get('/products', (_q: any, res: any) => res.json([]));
    expect((await request(app).get('/nope')).status).toBe(404);
    expect((await request(app).delete('/products')).status).toBe(404);
  });

  it('3. paths ignore case and one trailing slash; params are decoded', async () => {
    const app = makeApp();
    app.get('/products/:id', (req: any, res: any) => res.json({ id: req.params.id }));
    expect((await request(app).get('/PRODUCTS/7/')).body).toEqual({ id: '7' });
    expect((await request(app).get('/products/a%20b')).body).toEqual({ id: 'a b' });
    expect((await request(app).get('/products/%E0%A4%A')).status).toBe(400);
  });

  it('4. middleware runs in registration order, for every method, and a prefix matches only at a "/" boundary', async () => {
    const app = makeApp();
    const seen: string[] = [];
    app.use((req: any, _res: any, next: Fn) => { seen.push(`all:${req.method}`); next(); });
    app.use('/v1', (_req: any, _res: any, next: Fn) => { seen.push('v1'); next(); });
    app.all('/v1/x', (_q: any, res: any) => res.send('x'));
    app.all('/v1x', (_q: any, res: any) => res.send('v1x'));
    await request(app).post('/v1/x');
    await request(app).put('/v1x');
    expect(seen).toEqual(['all:POST', 'v1', 'all:PUT']);
  });

  it('5. a mounted router sees the path without its prefix; baseUrl and originalUrl keep the rest', async () => {
    const app = makeApp();
    const r = Router();
    r.get('/:id', (req: any, res: any) => res.json({ url: req.url, baseUrl: req.baseUrl, originalUrl: req.originalUrl, params: req.params }));
    app.use('/v1/products', r);
    app.use((req: any, res: any) => res.json({ after: req.url, baseUrl: req.baseUrl }));
    expect((await request(app).get('/v1/products/9?x=1')).body).toEqual({ url: '/9?x=1', baseUrl: '/v1/products', originalUrl: '/v1/products/9?x=1', params: { id: '9' } });
    expect((await request(app).get('/v1/products/9/extra')).body).toEqual({ after: '/v1/products/9/extra', baseUrl: '' });
  });

  it('6. next("route") skips the rest of this route; next("router") leaves the router', async () => {
    const app = makeApp();
    app.get('/a/:first', (_q: any, _s: any, next: Fn) => next('route'), (_q: any, res: any) => res.send('skipped'));
    app.get('/a/:second', (req: any, res: any) => res.json(req.params));     // each layer gets only its own params
    const r = Router();
    r.use((_q: any, _s: any, next: Fn) => next('router'));
    r.get('/b', (_q: any, res: any) => res.send('inside'));
    app.use('/r', r);
    app.get('/r/b', (_q: any, res: any) => res.send('parent'));
    expect((await request(app).get('/a/1')).body).toEqual({ second: '1' });
    expect((await request(app).get('/r/b')).text).toBe('parent');
  });

  it('7. a sync throw and an async rejection both reach the error handler; normal layers are skipped meanwhile', async () => {
    const app = makeApp();
    const seen: string[] = [];
    app.get('/sync', () => { throw Object.assign(new Error('sync'), { status: 418 }); });
    app.get('/async', async () => { await Promise.resolve(); throw new Error('async'); });
    app.use((_q: any, _s: any, next: Fn) => { seen.push('normal mw'); next(); });
    app.use((err: any, _q: any, res: any, _n: Fn) => res.status(err.status ?? 500).json({ message: err.message }));
    const a = await request(app).get('/sync');
    const b = await request(app).get('/async');
    expect([a.status, a.body.message, b.status, b.body.message]).toEqual([418, 'sync', 500, 'async']);
    expect(seen).toEqual([]);
  });

  it('8. an error handler is skipped when there is no error, and can recover by calling next()', async () => {
    const app = makeApp();
    app.use((_e: any, _q: any, res: any, _n: Fn) => res.send('must not run'));
    app.get('/x', (_q: any, _s: any, next: Fn) => next(new Error('boom')));
    app.use((_e: any, _q: any, _s: any, next: Fn) => next());
    app.use((_q: any, res: any) => res.send('recovered'));
    expect((await request(app).get('/x')).text).toBe('recovered');
  });

  it('9. without an error handler: err.status is used, otherwise 500', async () => {
    const app = makeApp();
    app.get('/400', () => { throw Object.assign(new Error('bad'), { status: 400 }); });
    app.get('/500', () => { throw new Error('secret detail'); });
    expect((await request(app).get('/400')).status).toBe(400);
    const r = await request(app).get('/500');
    expect(r.status).toBe(500);
  });

  it('10. HEAD is answered by the GET route, without a body', async () => {
    const app = makeApp();
    app.get('/h', (_q: any, res: any) => res.send('hello'));
    const r = await request(app).head('/h');
    expect(r.status).toBe(200);
    expect(r.text ?? '').toBe('');
  });

  it('11. 10,000 middleware calling next() synchronously do not overflow the stack', async () => {
    const app = makeApp();
    for (let i = 0; i < 10_000; i++) app.use((_q: any, _s: any, next: Fn) => next());
    app.get('/', (_q: any, res: any) => res.send('reached'));
    expect((await request(app).get('/')).text).toBe('reached');
  });

  it('12. req.query collects repeated keys', async () => {
    const app = makeApp();
    app.get('/q', (req: any, res: any) => res.json(req.query));
    expect((await request(app).get('/q?a=1&a=2&b=x')).body).toEqual({ a: ['1', '2'], b: 'x' });
  });

  it('13. json(): parses application/json, 400 on bad JSON, ignores other types', async () => {
    const app = makeApp();
    app.use(json());
    app.post('/echo', (req: any, res: any) => res.json({ body: req.body ?? null }));
    expect((await request(app).post('/echo').set('content-type', 'application/json').send('{"sku":"A-1"}')).body).toEqual({ body: { sku: 'A-1' } });
    expect((await request(app).post('/echo').set('content-type', 'application/json').send('{bad')).status).toBe(400);
    expect((await request(app).post('/echo').set('content-type', 'text/plain').send('{"a":1}')).body).toEqual({ body: null });
  });

  it('14. params do not leak between concurrent requests to the same layer', async () => {
    const app = makeApp();
    app.get('/slow/:id', async (req: any, res: any) => { const before = req.params.id; await new Promise((r) => setTimeout(r, 20)); res.json({ before, after: req.params.id }); });
    const rs = await Promise.all(['1', '2', '3'].map((id) => request(app).get(`/slow/${id}`)));
    expect(rs.map((r) => r.body)).toEqual([{ before: '1', after: '1' }, { before: '2', after: '2' }, { before: '3', after: '3' }]);
  });

  it('15. a Stockroom-style products router, written once, runs unchanged', async () => {
    const PRODUCTS = [{ id: 1, sku: 'A-1', onHand: 5 }];
    function productsRouter() {                         // the shape of src/modules/catalog/catalog.routes.ts
      const r = Router();
      r.get('/', (req: any, res: any) => res.json({ items: PRODUCTS.filter((p) => !req.query.q || p.sku.includes(req.query.q)) }));
      r.get('/:id', (req: any, res: any, next: Fn) => {
        const p = PRODUCTS.find((x) => x.id === Number(req.params.id));
        if (!p) return next(Object.assign(new Error(`Product ${req.params.id} not found`), { status: 404, code: 'PRODUCT_NOT_FOUND' }));
        res.json(p);
      });
      return r;
    }
    const app = makeApp();
    app.use('/v1/products', productsRouter());
    app.use((err: any, _q: any, res: any, _n: Fn) => res.status(err.status ?? 500).json({ error: { code: err.code ?? 'INTERNAL', message: err.message, details: null } }));
    expect((await request(app).get('/v1/products?q=A')).body).toEqual({ items: PRODUCTS });
    expect((await request(app).get('/v1/products/1')).body).toEqual(PRODUCTS[0]);
    const nf = await request(app).get('/v1/products/2');
    expect([nf.status, nf.body.error.code]).toEqual([404, 'PRODUCT_NOT_FOUND']);
  });
});
```

### 2. Build it, in this order

Each step turns a group of tests green. Day 117's annotated source is your reference; read the matching Express function before writing yours.

1. **`types.ts`**: `MinixRequest` (adds `originalUrl`, `baseUrl`, `path`, `params`, `query`, `body`), `MinixResponse` (adds `locals`, `status`, `set`, `json`, `send`), `Next`, `Handler`, `ErrorHandler`.
2. **`layer.ts`**: `compile(pattern, end)` turns `/products/:id` into a case-insensitive `RegExp` (one trailing slash allowed for routes, a `/` or end-of-string boundary for prefixes) plus the parameter names. `Layer.match(path)` returns a **new** `{ path, params }` per call and decodes parameters, with a 400 for bad encoding. `handleRequest` and `handleError` do the arity check, the `try/catch` and the promise check. Tests 1 and 3 need these.
3. **`route.ts`**: a stack of method-tagged layers, `handlesMethod` (HEAD falls back to GET), and `dispatch` with its own `next` honouring `'route'` and `'router'` (test 6, test 10).
4. **`router.ts`**: `use`, `route`, the verb methods, and `handle` with the walk: the match loop, "routes never run with a pending error", the method check, `req.params` set per layer, `trimPrefix` and its undo, `'router'`, the end of the stack through `setImmediate`, and the guard `if (++sync > 100) return setImmediate(next, err)` (tests 2, 4, 5, 6, 7, 8, 11, 14).
5. **`application.ts`**: `minix()` returning a function; request and response prototypes inserted with `Object.setPrototypeOf` (as Express's `app.handle` does), with `query` as a getter, `status` validating its argument and `send` honouring HEAD; a final handler (404 `Cannot GET /x`, `err.status`/`err.statusCode` or 500); `json()` (tests 9, 10, 12, 13).
6. **Test 15** should pass without new code: the router factory is written once against the shared API.

### 3. Prove the suite can fail

Apply each mutation to your minix, run the suite, record which tests fail, and revert:

| Mutation | Expected to fail (measured on the reference) |
| -------- | ------------------------------------------- |
| Remove the `++sync > 100` guard in `router.ts` | 11 |
| Never undo the prefix strip (no restore of `req.url`/`req.baseUrl` in `next`) | 5, 6 |
| `handleError` runs normal middleware too (drop the `length !== 4` check) | 7 |
| Do not watch returned promises in `invoke` | 7 (after a 5 s test timeout: the request hangs, exactly like Express 4) |
| Accumulate params across layers (`Object.assign(req.params ??= {}, match.params)`) | 6 |

If a mutation of yours survives, the suite has a hole: write the missing test, check that it passes on Express, then on minix.

### 4. Run a real Stockroom router on it

Give your catalog router factory an optional router constructor (`createCatalogRouter(deps, makeRouter = express.Router)`), then in `experiments/minix/stockroom-smoke.ts` mount it on a minix app with `minixLib.Router` and the Day 113 test fakes, and call `GET /v1/products`, `GET /v1/products/1` and `GET /v1/products/999999`. Whatever helper your read paths use and minix lacks (`req.get`, `res.location`, `res.sendStatus`, `res.set` for `ETag`, `req.fresh`) is the list of what Express gives you beyond routing. Add the ones the read paths need, keeping each one a few lines.

**Expected output of the suite:**

```text
✓ express > 1. a route with a param answers 200 with JSON
✓ express > 2. unknown path and wrong method are both 404 (no automatic 405)
✓ express > 3. paths ignore case and one trailing slash; params are decoded
✓ express > 4. middleware runs in registration order, for every method, and a prefix matches only at a "/" boundary
✓ express > 5. a mounted router sees the path without its prefix; baseUrl and originalUrl keep the rest
✓ express > 6. next("route") skips the rest of this route; next("router") leaves the router
✓ express > 7. a sync throw and an async rejection both reach the error handler; normal layers are skipped meanwhile
✓ express > 8. an error handler is skipped when there is no error, and can recover by calling next()
✓ express > 9. without an error handler: err.status is used, otherwise 500
✓ express > 10. HEAD is answered by the GET route, without a body
✓ express > 11. 10,000 middleware calling next() synchronously do not overflow the stack
✓ express > 12. req.query collects repeated keys
✓ express > 13. json(): parses application/json, 400 on bad JSON, ignores other types
✓ express > 14. params do not leak between concurrent requests to the same layer
✓ express > 15. a Stockroom-style products router, written once, runs unchanged
✓ minix > 1. a route with a param answers 200 with JSON
✓ minix > 2. unknown path and wrong method are both 404 (no automatic 405)
✓ minix > 3. paths ignore case and one trailing slash; params are decoded
✓ minix > 4. middleware runs in registration order, for every method, and a prefix matches only at a "/" boundary
✓ minix > 5. a mounted router sees the path without its prefix; baseUrl and originalUrl keep the rest
✓ minix > 6. next("route") skips the rest of this route; next("router") leaves the router
✓ minix > 7. a sync throw and an async rejection both reach the error handler; normal layers are skipped meanwhile
✓ minix > 8. an error handler is skipped when there is no error, and can recover by calling next()
✓ minix > 9. without an error handler: err.status is used, otherwise 500
✓ minix > 10. HEAD is answered by the GET route, without a body
✓ minix > 11. 10,000 middleware calling next() synchronously do not overflow the stack
✓ minix > 12. req.query collects repeated keys
✓ minix > 13. json(): parses application/json, 400 on bad JSON, ignores other types
✓ minix > 14. params do not leak between concurrent requests to the same layer
✓ minix > 15. a Stockroom-style products router, written once, runs unchanged
Test Files  1 passed (1)
Tests  30 passed (30)
```

<details>
<summary>Reference solution (about 350 lines)</summary>

```ts
// experiments/minix/src/types.ts
import type { IncomingMessage, ServerResponse } from 'node:http';

export interface MinixRequest extends IncomingMessage {
  url: string;
  method: string;
  originalUrl: string;
  baseUrl: string;
  path: string;
  params: Record<string, string>;
  query: Record<string, string | string[]>;
  body?: unknown;
}
export interface MinixResponse extends ServerResponse {
  locals: Record<string, unknown>;
  status(code: number): this;
  set(name: string, value: string): this;
  json(body: unknown): this;
  send(body: string | Buffer | object): this;
}
export type Next = (err?: unknown) => void;
export type Handler = (req: MinixRequest, res: MinixResponse, next: Next) => unknown;
export type ErrorHandler = (err: unknown, req: MinixRequest, res: MinixResponse, next: Next) => unknown;
export type AnyHandler = Handler | ErrorHandler;
```

```ts
// experiments/minix/src/layer.ts: one entry of a stack: a path matcher plus a handler
import type { Handler, ErrorHandler, MinixRequest, MinixResponse, Next } from './types.ts';

export interface Match { path: string; params: Record<string, string> }

/** Compile '/products/:id' into a RegExp. `end` = whole path (routes) or prefix at a '/' boundary (use). */
export function compile(pattern: string, end: boolean): { re: RegExp; keys: string[] } {
  const keys: string[] = [];
  const trimmed = pattern.replace(/\/+$/, '');                   // '/a/' and '/a' are the same pattern (non-strict)
  const body = trimmed
    .split('/')
    .map((seg) => {
      if (seg.startsWith(':')) {
        const name = seg.slice(1);
        if (!/^[A-Za-z_$][\w$]*$/.test(name)) throw new TypeError(`Missing parameter name in "${pattern}"`);
        keys.push(name);
        return '([^/]+?)';
      }
      return seg.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');        // everything else is literal (no '*' or '?' syntax)
    })
    .join('/');
  const re = end ? new RegExp(`^${body}/?$`, 'i') : new RegExp(`^${body}(?=/|$)`, 'i');
  return { re, keys };
}

export class Layer {
  readonly name: string;
  readonly isRoot: boolean;
  private readonly re: RegExp;
  private readonly keys: string[];
  method: string | undefined;                                    // set on layers inside a Route
  route: import('./route.ts').Route | undefined;                 // set on the layer that dispatches to a Route

  constructor(readonly pattern: string, opts: { end: boolean }, readonly handle: Handler | ErrorHandler) {
    this.name = handle.name || '<anonymous>';
    this.isRoot = pattern === '/' && !opts.end;
    ({ re: this.re, keys: this.keys } = compile(pattern, opts.end));
  }

  /** Returns a fresh match object: nothing about one request is stored on the layer, which is shared by all requests. */
  match(path: string): Match | false {
    if (this.isRoot) return { path: '', params: {} };
    const m = this.re.exec(path);
    if (!m) return false;
    const params: Record<string, string> = {};
    this.keys.forEach((k, i) => {
      const raw = m[i + 1]!;
      try { params[k] = decodeURIComponent(raw); }
      catch { throw Object.assign(new URIError(`Failed to decode param '${raw}'`), { status: 400 }); }
    });
    return { path: m[0], params };
  }

  handleRequest(req: MinixRequest, res: MinixResponse, next: Next): void {
    if (this.handle.length > 3) { next(); return; }               // an error handler is skipped when there is no error
    this.invoke(() => (this.handle as Handler)(req, res, next), next);
  }

  handleError(err: unknown, req: MinixRequest, res: MinixResponse, next: Next): void {
    if (this.handle.length !== 4) { next(err); return; }           // a normal middleware is skipped while an error is pending
    this.invoke(() => (this.handle as ErrorHandler)(err, req, res, next), next);
  }

  private invoke(call: () => unknown, next: Next): void {
    try {
      const ret = call();
      if (ret instanceof Promise) ret.then(undefined, (e: unknown) => next(e ?? new Error('Rejected promise')));
    } catch (e) {
      next(e);                                                     // a synchronous throw becomes next(err)
    }
  }
}
```

```ts
// experiments/minix/src/route.ts: the handlers registered for ONE path, each tagged with a method
import { Layer } from './layer.ts';
import type { AnyHandler, MinixRequest, MinixResponse, Next } from './types.ts';

export class Route {
  readonly stack: Layer[] = [];
  private readonly methods = new Set<string>();
  constructor(readonly path: string) {}

  handlesMethod(method: string): boolean {
    const m = method.toLowerCase();
    return this.methods.has('_all') || this.methods.has(m) || (m === 'head' && this.methods.has('get'));
  }

  add(method: string, handlers: AnyHandler[]): this {
    for (const h of handlers) {
      if (typeof h !== 'function') throw new TypeError('argument handler must be a function');
      const layer = new Layer('/', { end: false }, h);
      layer.method = method === '_all' ? undefined : method;
      this.methods.add(method);
      this.stack.push(layer);
    }
    return this;
  }

  dispatch(req: MinixRequest, res: MinixResponse, done: Next): void {
    let idx = 0;
    let sync = 0;
    let method = req.method.toLowerCase();
    if (method === 'head' && !this.methods.has('head')) method = 'get';
    const next: Next = (err) => {
      if (err === 'route') { done(); return; }                     // skip the rest of this route
      if (err === 'router') { done(err); return; }                 // let the router see it
      if (++sync > 100) { setImmediate(next, err); return; }       // bound the synchronous call depth
      let layer: Layer | undefined;
      while (idx < this.stack.length) {
        const l = this.stack[idx++]!;
        if (!l.method || l.method === method) { layer = l; break; }
      }
      if (!layer) { done(err); return; }
      if (err) layer.handleError(err, req, res, next); else layer.handleRequest(req, res, next);
      sync = 0;
    };
    next();
  }
}
```

```ts
// experiments/minix/src/router.ts: an ordered stack of layers and the next() that walks it
import { Layer } from './layer.ts';
import { Route } from './route.ts';
import type { AnyHandler, MinixRequest, MinixResponse, Next } from './types.ts';

export interface Router {
  (req: MinixRequest, res: MinixResponse, next: Next): void;
  stack: Layer[];
  handle(req: MinixRequest, res: MinixResponse, done: Next): void;
  use(...args: Array<string | AnyHandler>): Router;
  route(path: string): Route;
  get(path: string, ...h: AnyHandler[]): Router;
  post(path: string, ...h: AnyHandler[]): Router;
  put(path: string, ...h: AnyHandler[]): Router;
  patch(path: string, ...h: AnyHandler[]): Router;
  delete(path: string, ...h: AnyHandler[]): Router;
  all(path: string, ...h: AnyHandler[]): Router;
}

const pathnameOf = (url: string) => { const q = url.indexOf('?'); return q === -1 ? url : url.slice(0, q); };

export function Router(): Router {
  const router = ((req, res, next) => router.handle(req, res, next)) as Router;
  router.stack = [];

  router.use = (...args) => {
    const path = typeof args[0] === 'string' ? (args.shift() as string) : '/';
    if (args.length === 0) throw new TypeError('argument handler is required');
    for (const fn of args) {
      if (typeof fn !== 'function') throw new TypeError('argument handler must be a function');
      router.stack.push(new Layer(path, { end: false }, fn));
    }
    return router;
  };

  router.route = (path) => {
    const route = new Route(path);
    const layer = new Layer(path, { end: true }, function handle(req: MinixRequest, res: MinixResponse, next: Next) { route.dispatch(req, res, next); });
    layer.route = route;
    router.stack.push(layer);
    return route;
  };

  for (const m of ['get', 'post', 'put', 'patch', 'delete', 'all'] as const) {
    router[m] = (path: string, ...h: AnyHandler[]) => { router.route(path).add(m === 'all' ? '_all' : m, h); return router; };
  }

  router.handle = (req, res, done) => {
    let idx = 0;
    let sync = 0;
    let removed = '';                                              // the prefix stripped for the current .use() layer
    let savedUrl = '';                                             // req.url before the strip, restored afterwards
    const parentUrl = req.baseUrl ?? '';
    const parentParams = req.params;
    req.originalUrl ??= req.url;
    req.baseUrl = parentUrl;

    // when this router is finished, put back what it changed so the PARENT continues with its own view of the request
    const exit: Next = (err) => { req.baseUrl = parentUrl; req.params = parentParams; done(err); };

    const next: Next = (err) => {
      let layerError = err === 'route' ? undefined : err;
      if (removed) { req.url = savedUrl; req.baseUrl = parentUrl; removed = ''; }   // undo the last strip
      if (layerError === 'router') { setImmediate(exit); return; }
      if (idx >= router.stack.length) { setImmediate(exit, layerError); return; }
      if (++sync > 100) { setImmediate(next, err); return; }

      const path = pathnameOf(req.url);
      let layer: Layer | undefined;
      let match: ReturnType<Layer['match']> = false;
      while (!match && idx < router.stack.length) {
        layer = router.stack[idx++]!;
        try { match = layer.match(path); } catch (e) { layerError ??= e; match = false; }
        if (!match || !layer.route) continue;                      // plain middleware: run it (or its error variant)
        if (layerError) { match = false; continue; }               // routes never run while an error is pending
        if (!layer.route.handlesMethod(req.method)) match = false; // path matched, method did not
      }
      if (!match || !layer) { exit(layerError); return; }

      req.params = { ...(match.params) };
      if (layer.route) {
        layer.handleRequest(req, res, next);                       // dispatch into the route's own stack
      } else {
        if (match.path) {                                          // .use('/v1', ...): hide the prefix from the handler
          removed = match.path;
          savedUrl = req.url;
          req.url = req.url.slice(removed.length) || '/';
          if (req.url[0] !== '/') req.url = '/' + req.url;
          req.baseUrl = parentUrl + removed;
        }
        if (layerError) layer.handleError(layerError, req, res, next);
        else layer.handleRequest(req, res, next);
      }
      sync = 0;
    };
    next();
  };

  return router;
}
```

```ts
// experiments/minix/src/application.ts: the app = a router + request/response helpers + a final handler
import http from 'node:http';
import { Router } from './router.ts';
import type { AnyHandler, MinixRequest, MinixResponse, Next } from './types.ts';

// Helpers live on prototype objects inserted between each req/res and Node's own prototypes, as Express does.
const requestProto = Object.create(http.IncomingMessage.prototype, {
  path: { get(this: MinixRequest) { const q = this.url.indexOf('?'); return q === -1 ? this.url : this.url.slice(0, q); } },
  query: {
    get(this: MinixRequest) {                                   // parsed on every access, read-only (like Express 5)
      const out: Record<string, string | string[]> = {};
      const q = this.url.indexOf('?');
      for (const [k, v] of new URLSearchParams(q === -1 ? '' : this.url.slice(q + 1))) {
        const prev = out[k];
        out[k] = prev === undefined ? v : Array.isArray(prev) ? [...prev, v] : [prev, v];
      }
      return out;
    },
  },
});

const responseProto = Object.create(http.ServerResponse.prototype, {
  status: { value(this: MinixResponse, code: number) {
    if (!Number.isInteger(code) || code < 100 || code > 999) throw new RangeError(`Invalid status code: ${code}`);
    this.statusCode = code; return this;
  } },
  set: { value(this: MinixResponse, name: string, value: string) { this.setHeader(name, value); return this; } },
  json: { value(this: MinixResponse, body: unknown) {
    const text = JSON.stringify(body) ?? '';                    // JSON.stringify(undefined) is undefined
    if (!this.getHeader('content-type')) this.setHeader('content-type', 'application/json; charset=utf-8');
    return this.send(text);
  } },
  send: { value(this: MinixResponse, body: string | Buffer | object) {
    if (typeof body === 'object' && !Buffer.isBuffer(body)) return this.json(body);
    const buf = typeof body === 'string' ? Buffer.from(body) : body;
    if (!this.getHeader('content-type')) this.setHeader('content-type', typeof body === 'string' ? 'text/html; charset=utf-8' : 'application/octet-stream');
    this.setHeader('content-length', String(buf.length));
    this.end((this as unknown as { req: MinixRequest }).req.method === 'HEAD' ? undefined : buf);
    return this;
  } },
});

function finalHandler(req: MinixRequest, res: MinixResponse): Next {
  return (err) => {
    if (res.headersSent) { if (err) res.destroy(); return; }    // too late for a status: cut the connection
    const status = err ? Number((err as { status?: number }).status ?? (err as { statusCode?: number }).statusCode ?? 500) : 404;
    const message = err ? (status >= 500 ? 'Internal Server Error' : String((err as Error).message)) : `Cannot ${req.method} ${req.originalUrl.split('?')[0]}`;
    if (err && status >= 500 && process.env.NODE_ENV !== 'test') console.error(err);
    res.statusCode = status;
    res.setHeader('content-type', 'text/plain; charset=utf-8');
    res.end(message);
  };
}

export interface App {
  (req: http.IncomingMessage, res: http.ServerResponse, next?: Next): void;
  router: Router;
  use(...args: Array<string | AnyHandler | App>): App;
  get(path: string, ...h: AnyHandler[]): App;
  post(path: string, ...h: AnyHandler[]): App;
  put(path: string, ...h: AnyHandler[]): App;
  patch(path: string, ...h: AnyHandler[]): App;
  delete(path: string, ...h: AnyHandler[]): App;
  all(path: string, ...h: AnyHandler[]): App;
  listen(port: number, cb?: () => void): http.Server;
}

export function minix(): App {
  const router = Router();
  const app = ((req, res, next) => {
    const r = req as MinixRequest; const s = res as MinixResponse;
    Object.setPrototypeOf(r, requestProto);
    Object.setPrototypeOf(s, responseProto);
    (s as unknown as { req: MinixRequest }).req = r;
    s.locals ??= {};
    router.handle(r, s, next ?? finalHandler(r, s));
  }) as App;
  app.router = router;
  app.use = (...args) => { router.use(...(args as Array<string | AnyHandler>)); return app; };
  for (const m of ['get', 'post', 'put', 'patch', 'delete', 'all'] as const) {
    app[m] = (path: string, ...h: AnyHandler[]) => { router[m](path, ...h); return app; };
  }
  app.listen = (port, cb) => http.createServer(app).listen(port, cb);
  return app;
}

/** express.json() equivalent, small: only application/json, 100 kB limit, 400 on invalid JSON, 413 when too large. */
export function json(limit = 100 * 1024): AnyHandler {
  return function jsonParser(req: MinixRequest, _res: MinixResponse, next: Next) {
    const type = String(req.headers['content-type'] ?? '');
    if (!/^application\/json\b/i.test(type)) { next(); return; }
    let size = 0; const chunks: Buffer[] = [];
    req.on('data', (c: Buffer) => {
      size += c.length;
      if (size > limit) { req.removeAllListeners('data'); req.resume(); next(Object.assign(new Error('request entity too large'), { status: 413 })); return; }
      chunks.push(c);
    });
    req.on('end', () => {
      if (size > limit) return;
      const text = Buffer.concat(chunks).toString('utf8');
      if (text === '') { next(); return; }
      try { req.body = JSON.parse(text); next(); } catch { next(Object.assign(new SyntaxError('invalid JSON'), { status: 400 })); }
    });
    req.on('error', next);
  } as AnyHandler;
}

export { Router };
```

```ts
// experiments/minix/src/index.ts
export { minix, json, Router } from './application.ts';
export type { MinixRequest, MinixResponse, Next } from './types.ts';
```

</details>

<details>
<summary>Notes on the suite and common failures</summary>

- **Test 14 (params across concurrent requests)** passes on both, which is the point: match results must live on the request, not on the shared layer (router 2.3.0 moved Express there; Express 4 stored them on the layer and copied them immediately).
- **Test 6 initially passed with a params bug.** The first version of the suite used `/a` routes without parameters, so a router that accumulated `req.params` across layers passed it (the fifth mutation survived). The test now uses `/a/:first` and `/a/:second` and expects only `{ second }`.
- **Restoring `req.url`**: save the exact URL before the strip and restore that value. Re-adding the prefix to the stripped URL breaks on a mounted router that received `/` (the stripped `''` became `'/'`, so `prefix + '/'` gains a trailing slash). Express handles that with its `slashAdded` flag.
- **Test 9's 500 body**: the suite only checks the status, because Express's `finalhandler` sends an HTML page and minix plain text. Never put the error message of a 500 in the response: minix sends `Internal Server Error`.
- **HEAD (test 10)**: a route that only has GET must still match HEAD (`handlesMethod`), and `send` must not write the body. Node's `ServerResponse` already ignores body writes for HEAD responses, but the explicit check documents the intent.
- **What minix leaves out** compared with Express: `app.param`, automatic `OPTIONS`, `mergeParams`, strict and case-sensitive routing options, settings and `trust proxy`, sub-apps with their own settings, views, content negotiation, ETags and freshness, cookies, `res.redirect`, and the tracing channel. Each is a few dozen lines on top of the same walk.

</details>

> I ran the suite (Node 22.20 on Windows, Vitest 5.1.2, supertest, Express 5.3.0) against Express and against the reference minix: **30 passed** (15 + 15) in about 0.9 s. The five mutations in the table were applied one at a time; each failed the listed tests and nothing else. The params mutation survived the suite's first version, which is why test 6 changed. **Not run:** step 4 against a real Stockroom catalog router (test 15 runs a stand-in written the same way).

## Stockroom checks for Days 113–116

From [lab/checkpoints.md, W17](../../lab/checkpoints.md#w17--day-119-lab-15-mini-express):

```bash
npm run test:minix                                                             # 30 passed
npm run lint                                                                    # clean
echo "import { x } from '../../catalog/adapters/prisma-product.repository.js';" >> src/modules/orders/application/place-order.ts
npm run lint                                                                    # fails: stockroom/module-boundaries
git checkout src/modules/orders/application/place-order.ts
npm run check:modules                                                           # "no cycles", exit 0
grep -rnE "process\.env" src | grep -v "src/config/env.ts"                      # nothing (Day 113)
env -u DATABASE_URL npx vitest run test/unit                                    # use cases and aggregates need no database (Days 113–115)
```

And one manual check for each day: two apps built in one test share no state (Day 113); the CLI places an order through the same use case as the API (Day 114); a pending order cannot be fulfilled and a concurrent pay/cancel leaves a consistent order (Day 115); `docs/architecture/modules.md` lists each module's owner tables and allowed edges (Day 116); the Fastify parity test passes and `docs/adr/004-http-framework.md` exists (Day 118).

Commit: `git add . && git commit -m "day-119: lab 15 complete"`.

## Self-assessment

- [ ] I can explain the dependency rule and show it in Stockroom: which imports are forbidden where, and which tool fails when someone breaks it.
- [ ] I can describe a captive dependency, show the bug, and pick the right fix for request data vs cross-cutting context.
- [ ] I can design a use case whose transaction never spans a network call, and describe what happens if the process dies between the commit and the compensation.
- [ ] I can write a value object and an aggregate that cannot be put into an invalid state, persist them through plain snapshots, and protect them with a version check.
- [ ] I can draw Stockroom's modules, their owned tables and their allowed edges, and say which edge I would remove first before an extraction.
- [ ] Without notes, I can trace a request through Express's `next()`, including prefix stripping, error mode and the sync guard.
- [ ] `npm run test:minix` passes 30 of 30, and I applied the five mutations and saw them fail.
- [ ] I can choose between Express, Fastify, Koa, Hono and NestJS for three situations, with a number for each and the cost of each choice.
- [ ] I scored at least 11/15 on the quiz and wrote down the days to reread for each miss.

Next: [Day 120: Microservices: when and when not](../week-18/day-120-microservices.md)
