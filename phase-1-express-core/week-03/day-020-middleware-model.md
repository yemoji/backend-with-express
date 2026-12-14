# Day 20: The middleware model

**Day 20 · Phase 1: Express core · Week 3 · Level: Junior to Mid**

## Goal

By the end of today you can:

- explain the `(req, res, next)` contract and the four things a middleware can do;
- predict the exact order in which middleware and routes run, including `next()`, `next(err)`, `next('route')` and `next('router')`;
- choose between `app.use`, `app.METHOD` and `app.all`, and diagnose a request that hangs because `next` was not called.

## Recall (10 min)

1. (Yesterday) Why does a nested router need `mergeParams: true`?
2. (Two days ago) What does `res.status(204).json({ x: 1 })` send?
3. (A week ago, Day 13) Why does a `try`/`catch` around `setTimeout(() => { throw … })` not catch the error?

<details>
<summary>Answers</summary>

1. The parent's path parameters (`:productId` in the mount path) are not visible in the child's `req.params` unless the child router is created with `mergeParams: true`.
2. A `204` with an empty body: Node drops the payload for 204 and 304. Use `.end()` to make it explicit.
3. The callback runs later on a new call stack, outside the `try`, so nothing catches the exception: it becomes an uncaught exception.

</details>

## Concept (25 min)

### The pipeline

An Express application is, at its core, **an ordered list of functions**. A request enters at the top and moves down. Each function is a **middleware** with the signature:

```ts
(req: Request, res: Response, next: NextFunction) => void | Promise<void>
```

A middleware can do exactly four things:

1. **Run any code** (log, measure, authenticate).
2. **Change `req` and `res`** (parse the body, attach a user, set a header).
3. **End the request-response cycle** by sending a response.
4. **Call `next()`** to hand control to the next function in the list.

If it does neither 3 nor 4, **the request hangs**: nothing else will run for it, and the client waits for a timeout. This is the single most important thing to understand about middleware.

```mermaid
flowchart LR
    R[request] --> A[timing] --> B[express.json] --> C[auth] --> D[route handler]
    D --> E[response]
    C -. "no credentials: respond 401, never call next" .-> X[response 401]
```

Everything in Express is middleware or built from it: a route handler is a middleware that happens to end the cycle; body parsers, CORS, authentication and logging are middleware; an error handler is a middleware with four parameters.

### How `next` works

`next` is a function Express gives you. What happens depends on its argument:

| Call | Effect |
| ---- | ------ |
| `next()` | Continue with the next matching layer in the stack |
| `next(err)` (any truthy value except the strings below) | Skip all normal layers; continue with the next **error-handling** middleware (4 parameters) |
| `next('route')` | Skip the *remaining handlers of the current route*; continue with the next matching route |
| `next('router')` | Leave the *current router* entirely; continue in the parent after the router's mount point |

`next('route')` only makes sense in handlers registered with `app.METHOD`/`router.METHOD`, not `app.use`. I ran each case on Express 5.2.1 with this application: a global middleware `A`, two routes for the same path, a guarded router, and a throwing handler:

```text
GET /route               → 200 from the first route's 2nd handler       log: A, r1, r2
GET /route?skip=1        → r1 calls next('route') → second route        log: A, r1, r3
GET /admin/secret        → guard calls next('router') → fallback 403     log: A, g-guard
GET /admin/secret + hdr  → guard calls next() → 200                      log: A, g-guard
GET /throws              → async handler throws → error middleware 500   log: A, t, E
GET /forgot              → handler neither responds nor calls next       NO RESPONSE (hung)
GET /twice               → next() called twice                           log: A, 404 (see below)
```

Reading the log lines is the quickest way to learn the model: each line is a function that ran, in order.

### Registration order is execution order

Express keeps one internal array of **layers**. `app.use`, `app.get`, `app.post` ... each push a layer onto it, **in the order you call them**. A request walks that array from the start, runs every layer whose method and path match, and stops when one ends the response. This has direct consequences:

```ts
app.use(express.json());                 // body parsing first, so route handlers can read req.body
app.use(requestId);                      // then things every route needs
app.use('/api', auth, apiRouter);        // then routers, each guarded
app.use(notFound);                       // 404 only for what nothing above handled
app.use(errorHandler);                   // error handler last (Day 24)
```

Swap two lines and behavior changes: a logger placed after the routes never sees successful requests; `express.json()` placed after a router leaves `req.body` undefined for it; `notFound` placed first answers 404 to everything. **When something "does not run", check the order first.**

### `app.use` vs `app.METHOD` vs `app.all`

| | Matches method | Matches path | Typical use |
| - | -------------- | ------------ | ----------- |
| `app.use(fn)` | all | **every** path | global middleware |
| `app.use('/api', fn)` | all | `/api` and everything below, prefix removed from `req.url` while it runs | scoped middleware, mounted routers |
| `app.get('/api/x', fn)` | GET (and HEAD) | exactly that path pattern | endpoints |
| `app.all('/api/x', fn)` | all | exactly that path pattern | per-path checks for every method |

`use` does **not** require the path to end where you wrote it; `get` does. A frequent mistake is `app.use('/health', handler)`: it answers `/health/anything` too.

### Kinds of middleware

By where they are registered and what they do:

- **Application-level**: `app.use(...)`, `app.METHOD(...)`.
- **Router-level**: the same on a `Router` (Day 19); applies only to requests entering that router.
- **Built-in**: `express.json()`, `express.urlencoded()`, `express.static()`, `express.raw()`, `express.text()` (Day 22).
- **Third-party**: `helmet`, `cors`, `compression`, `cookie-parser` (Day 27).
- **Error-handling**: four parameters, `(err, req, res, next)` (Day 24).

### Writing one

```ts
import type { NextFunction, Request, Response } from 'express';

export function requestTiming(req: Request, res: Response, next: NextFunction): void {
  const start = process.hrtime.bigint();
  res.on('finish', () => {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${ms.toFixed(1)}ms`);
  });
  next();
}
```

Points to notice:

- It uses the `res` events (`finish`: all data handed to the OS; `close`: the connection ended, possibly early) to act **after** the response, which is how logging and metrics middleware work.
- It always calls `next()`. A middleware that sometimes forgets (an early `return` in one branch) causes hangs that appear only for some requests.
- Middleware that takes **options** is a function that returns a middleware (a *factory*): `requireRole('manager')`, `rateLimit({ max: 10 })`.

```ts
export function requireHeader(name: string, value: string): RequestHandler {
  return (req, res, next) => {
    if (req.get(name) !== value) {
      res.status(401).json({ error: { code: 'UNAUTHORIZED' } });
      return;                             // the response is sent: do NOT call next()
    }
    next();
  };
}
```

### Async middleware and errors

Express 5 awaits the promise returned by an `async` middleware or handler, so a thrown error or rejection reaches the error middleware as if `next(err)` had been called (my `/throws` case above: `E` ran). In Express 4 the same code left the request hanging and produced an unhandled rejection, which is why `express-async-errors` and wrapper functions existed. What is still your responsibility: an `async` middleware must either respond or call `next()` on every path, just like a sync one.

### Common bugs in the model

- **Calling `next()` after responding.** The next layer runs for a request that already has a response. In my `/twice` test (two `next()` calls from one handler), the request was answered by the 404 layer once and the second `next()` had nothing left to do, but with real handlers the second run can attempt to respond again and cause `ERR_HTTP_HEADERS_SENT`. Use `return next()` or `return res...` consistently so each path ends.
- **Neither responding nor calling `next()`.** The hang (`/forgot`).
- **`next(err)` with a string that happens to be `'route'` or `'router'`.** Those mean something special; pass `Error` instances.
- **Doing slow synchronous work in middleware.** It blocks every request (Day 4).
- **Mutating `req` with unknown shapes** and reading it elsewhere without types. Declare extensions with TypeScript declaration merging (Day 23).

### Under the hood (preview of Day 117)

Express's router is a stack of `Layer` objects. Each layer has a path matcher and a function. `next` is a closure that advances an index through that stack, skipping layers whose path or method does not match. `app.get(path, ...handlers)` creates one layer whose function is a mini-stack of its handlers (a `Route`); that is why `next('route')` exists: it skips to the end of that mini-stack. You will write a miniature version in Lab 15.

## Code

`src/day20/pipeline.ts`:

```ts
import express, { Router, type NextFunction, type Request, type Response } from 'express';

const app = express();
const trace: string[] = [];
const step = (name: string) => (_req: Request, _res: Response, next: NextFunction) => { trace.push(name); next(); };

app.use(step('global-1'));
app.use('/api', step('api-scope'));
app.use(step('global-2'));

app.get('/api/items', step('route-mw'), (_req, res) => {
  trace.push('handler');
  res.json({ trace });
});

app.get('/api/items', (_req, res) => { res.json({ unreachable: true }); }); // never runs: the first route responds

app.get('/api/skip', (req, res, next) => (req.query.fast ? next('route') : next()), (_req, res) => {
  res.json({ path: 'slow handler' });
});
app.get('/api/skip', (_req, res) => { res.json({ path: 'fast route' }); });

const secure = Router();
secure.use((req, res, next) => (req.get('x-key') === 'k' ? next() : next('router')));
secure.get('/data', (_req, res) => { res.json({ data: 42 }); });
app.use('/secure', secure);
app.use('/secure', (_req, res) => { res.status(401).json({ error: { code: 'UNAUTHORIZED' } }); });

app.use((req, res) => { res.status(404).json({ error: { code: 'NOT_FOUND', path: req.originalUrl } }); });

app.listen(3000, () => console.log('listening on :3000'));
```

```bash
npx tsx src/day20/pipeline.ts &
curl -s localhost:3000/api/items
# {"trace":["global-1","api-scope","global-2","route-mw","handler"]}
curl -s localhost:3000/api/skip
# {"path":"slow handler"}
curl -s "localhost:3000/api/skip?fast=1"
# {"path":"fast route"}
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/secure/data                  # 401
curl -s -H 'x-key: k' localhost:3000/secure/data                                      # {"data":42}
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/nope                          # 404
```

The trace array in the first response is the proof of the model: the `/api` scoped middleware ran for `/api/items` but would not run for `/secure/data`, and nothing after the first responding route ran.

Note that `trace` is a module-level array shared by all requests: this demo is for reading the order, not for concurrent use. Never keep per-request data in module-level variables; use `res.locals` or `AsyncLocalStorage` (Day 79).

## Build (20 min)

**Goal:** add a timing middleware, a guarded admin area and a `next('route')` use, and verify the order with a trace.

**Steps**

1. Write `src/middlewares/request-timing.ts`: records the start with `process.hrtime.bigint()`; **before the headers are sent** adds `X-Response-Time: <ms>ms` (hint: wrap `res.writeHead` once; call the original with the same arguments after setting the header, and restore nothing since the object lives for one request); on `res.on('finish')` logs one line `METHOD originalUrl status ms` with `console.log` (Day 27 replaces it with `pino-http`).
2. Mount it first in `createApp`, before `express.json()`.
3. Create `src/modules/admin/admin.routes.ts` exporting `adminRouter({ store, monitor })` with a guard `router.use((req, res, next) => …)` that compares the `X-Admin-Key` header with a value from config (`ADMIN_KEY`; if unset, the admin area is **disabled**: every request gets 404, not 401, so its existence is not advertised). Wrong or missing key: respond 401 and do not call `next`. Routes: `GET /admin/stats` returns `{ products, movements, uptimeSeconds, loopLagMs }` using the Day 4/7 loop-lag monitor.
4. Mount it **after** the timing middleware and **before** the 404 handler, at `/admin`.
5. Use `next('route')` once, meaningfully: in the products router, register `GET /products/:id` twice. The first handler serves CSV only when the client asked for it (`req.accepts(['json', 'csv']) === 'csv'`) and otherwise calls `next('route')`; the second route returns JSON.
6. Add a dev-only `GET /_debug/forgot-next` that neither responds nor calls `next()`, and show, with `curl --max-time 2`, that it hangs. Then add a per-request timeout middleware `requestTimeout(ms)` that answers `503 REQUEST_TIMEOUT` if no response was sent after `ms` (use `setTimeout` plus `res.on('close')` to clear it), and show that it turns the hang into a response.

**Acceptance criteria**

```bash
curl -si localhost:3000/products | grep -i x-response-time          # X-Response-Time: 1.4ms
# server log: GET /products 200 1.6ms

ADMIN_KEY=s3cret npm run dev &
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/admin/stats                          # 401
curl -s -o /dev/null -w '%{http_code}\n' -H 'X-Admin-Key: nope' localhost:3000/admin/stats   # 401
curl -s -H 'X-Admin-Key: s3cret' localhost:3000/admin/stats | jq 'keys'                      # ["loopLagMs","movements","products","uptimeSeconds"]
npm run dev &                                                                                 # without ADMIN_KEY
curl -s -o /dev/null -w '%{http_code}\n' -H 'X-Admin-Key: anything' localhost:3000/admin/stats   # 404: disabled

curl -s -H 'Accept: text/csv' localhost:3000/products/1       # CSV for one product (first route)
curl -s localhost:3000/products/1                              # JSON (first route called next('route'))

curl -s -o /dev/null -w '%{http_code}\n' --max-time 2 localhost:3000/_debug/forgot-next      # 503 once requestTimeout is in place (000 = timed out before)
```

<details>
<summary>Solution</summary>

`src/middlewares/request-timing.ts`:

```ts
import type { NextFunction, Request, Response } from 'express';

export function requestTiming(req: Request, res: Response, next: NextFunction): void {
  const start = process.hrtime.bigint();
  const elapsedMs = (): number => Number(process.hrtime.bigint() - start) / 1e6;

  const writeHead = res.writeHead.bind(res) as (...args: unknown[]) => Response;
  res.writeHead = ((...args: unknown[]) => {
    if (!res.headersSent) res.setHeader('X-Response-Time', `${elapsedMs().toFixed(1)}ms`);
    return writeHead(...args);
  }) as typeof res.writeHead;

  res.on('finish', () => {
    console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${elapsedMs().toFixed(1)}ms`);
  });
  next();
}
```

Why wrapping `writeHead`: headers are frozen when the status line is written, and `res.json`/`res.send` end up calling `writeHead` (implicitly, through `end`), so that is the last moment you can add one. The `on-headers` package does the same thing; knowing the mechanism is the point. `res.on('finish')` fires too late for headers, which is why timing *logs* use it and timing *headers* do not.

`src/middlewares/request-timeout.ts`:

```ts
import type { RequestHandler } from 'express';

export function requestTimeout(ms: number): RequestHandler {
  return (_req, res, next) => {
    const timer = setTimeout(() => {
      if (!res.headersSent) {
        res.status(503).json({ error: { code: 'REQUEST_TIMEOUT', message: 'The server did not answer in time' } });
      }
    }, ms);
    const done = (): void => clearTimeout(timer);
    res.on('finish', done);
    res.on('close', done);
    next();
  };
}
```

This answers the client, but it cannot stop the handler that is still running; Day 104 connects the timeout to an `AbortSignal`.

`src/modules/admin/admin.routes.ts`:

```ts
import { Router } from 'express';

import type { LoopLagMonitor } from '../../lib/loop-lag.js';
import type { ProductStore } from '../../product-store.js';

export function adminRouter({ store, monitor, adminKey }: { store: ProductStore; monitor: LoopLagMonitor; adminKey: string | undefined }): Router {
  const router = Router();

  router.use((req, res, next) => {
    if (adminKey === undefined) {
      next('router');                        // disabled: leave the router; the 404 handler answers
      return;
    }
    if (req.get('x-admin-key') !== adminKey) {
      res.status(401).json({ error: { code: 'UNAUTHORIZED', message: 'Missing or invalid admin key' } });
      return;                                 // responded: do not call next
    }
    next();
  });

  router.get('/stats', (_req, res) => {
    res.json({
      products: store.list().length,
      movements: store.countMovements(),
      uptimeSeconds: Math.round(process.uptime()),
      loopLagMs: monitor.snapshot().lagMs,
    });
  });

  return router;
}
```

`next('router')` is the right tool for the "disabled" case: control returns to the parent, nothing else matches `/admin`, and the generic 404 JSON is sent, so the admin area looks like any other nonexistent path. (Comparing the key with `!==` leaks timing information; Day 57 and Day 62 replace it with `timingSafeEqual` on hashes.)

The CSV/JSON pair:

```ts
router.get('/products/:id', (req, res, next) => {
  if (req.accepts(['json', 'csv']) !== 'csv') return next('route');
  const p = store.get(parseId(req.params.id));
  if (!p) throw new NotFoundError('product', req.params.id);
  res.type('csv').send(toCsv(['id', 'sku', 'name', 'priceMinor', 'onHand'], [[p.id, p.sku, p.name, p.priceMinor, p.onHand]]));
});

router.get('/products/:id', (req, res) => {          // the JSON route
  const p = store.get(parseId(req.params.id));
  if (!p) throw new NotFoundError('product', req.params.id);
  res.json(p);
});
```

Registration order inside `createApp`: `requestTiming` → `requestTimeout(10_000)` → `express.json({ limit: '16kb' })` → routes (including `/admin`) → 404 handler → error handler. Print `app.router.stack.map(l => l.name)` if you want to see the layers (a private detail; for learning only).

</details>

## Pitfalls

- **A middleware that does not respond and does not call `next()`.** The request hangs until a timeout. Always end every code path.
- **Calling `next()` and also responding**, or calling it twice. Use `return next()` / `return res...` consistently.
- **Wrong order.** Body parsers after routers, authentication after the routes it guards, `notFound` before routes.
- **`app.use('/health', handler)` instead of `app.get`.** Matches `/health/anything` and every method.
- **Mixing the roles of `next('route')` and `next('router')`.** One skips handlers of a route, the other leaves a router.
- **Per-request state in module-level variables.** Shared by concurrent requests: data leaks between users.
- **Heavy synchronous work in middleware** that every request passes through: it multiplies.
- **Error handler declared with three parameters.** Express treats it as ordinary middleware (Day 24).
- **Forgetting that middleware runs for 404s too.** A global auth middleware reveals via 401 whether a path exists (or hides it); decide deliberately.
- **Assuming `finish` means the client got everything.** It means the data was handed to the OS; use `close` for abrupt client disconnects.

## Interview corner

**1. [J] What is middleware in Express?**
A function `(req, res, next)` that runs in the request-response cycle. It can run code, modify `req` and `res`, end the response, or call `next()` to pass control on. Authentication, logging, body parsing and error handling are all middleware, and a route handler is just the last one.
*Follow-up: what happens if a middleware does not call `next()` and does not respond?* The request hangs until the client or a server timeout gives up.

**2. [J] Does the order of `app.use` calls matter?**
Yes: Express runs matching layers in registration order. A body parser must come before the routes that read `req.body`, authentication before the routes it protects, a logger before everything you want logged, the 404 handler after all routes, and the error handler last.
*Follow-up: how do you debug "my middleware never runs"?* Check that it is registered before the handler that responded, that its path scope matches the URL, and that a previous middleware did not respond or skip it.

**3. [J] What is the difference between `app.use` and `app.get`?**
`use` matches any method and any path starting with the prefix (and strips the prefix), so it is for middleware and mounted routers. `get` matches only GET (and HEAD) and the exact path pattern, so it defines an endpoint.
*Follow-up: what does `app.all` do?* Matches every method for that path pattern.

**4. [M] Explain `next()`, `next(err)`, `next('route')` and `next('router')`.**
`next()` moves to the next matching layer. `next(err)` skips to error-handling middleware. `next('route')` abandons the remaining handlers of the current route and continues with the next matching route. `next('router')` exits the current router and continues in the parent. The last two are control-flow tools: `route` for alternative implementations of one path, `router` for guards that decline a whole router.
*Follow-up: give a use for `next('router')`.* A feature-flagged router that exits when the feature is off, so the request falls to the generic 404.

**5. [M] How do async errors behave in middleware in Express 5 versus 4?**
In 5, if an `async` middleware or handler throws or its promise rejects, Express catches it and forwards the error to the error handler. In 4 nothing caught it: the request hung and the rejection was unhandled, so you needed wrapper functions or `express-async-errors`. In both versions the middleware must still respond or call `next()` on every path.
*Follow-up: does 5 catch errors thrown inside callbacks or timers you create?* No; only the promise the handler returns.

**6. [M] How does a timing or logging middleware record the status code and duration?**
It records the start time, calls `next()`, and registers a `res.on('finish')` (and `close`) listener to log the status and elapsed time when the response completes. To add a header with the duration it must hook the moment just before the headers are written (`on-headers` style), since after `finish` headers can no longer change.
*Follow-up: how would you propagate a request id into logs from middleware deeper in the stack?* Store it on `res.locals`/`req`, or better in `AsyncLocalStorage` so any function can read it without parameter passing (Day 79).

**7. [S] A middleware pipeline has 40 layers and p99 latency crept up. How do you find the cost, and how do you reduce it?**
Measure per-layer time (wrap each registration with a timer in a debug build, or use a CPU profile and look at the middleware frames), then check for work that runs on every request that should be scoped: parsers running on routes that do not need a body, expensive logging or serialization, regex-heavy matching, synchronous crypto or compression, authentication hitting the database each time without caching. Remedies: mount middleware only on the routers that need it, put cheap rejecting middleware (rate limits, auth failures) first, cache expensive lookups, move heavy work off the request path, and confirm with a before/after load test (Day 103).
*Follow-up: is the number of layers itself a problem?* Rarely: a layer check costs microseconds. The cost is what the layers do, not how many there are.

**8. [S] How would you design middleware so that cross-cutting rules (auth, tenant, rate limit) cannot be forgotten on a new route?**
Make the safe path the default: mount protected routers through one function that applies the full chain, deny by default (a global authentication layer with an explicit public allowlist, rather than adding auth route by route), keep policy declarations next to routes (metadata consumed by a single enforcement middleware), and add a test that enumerates every route and asserts that unauthenticated and cross-tenant calls fail. Add a startup check that every registered route has declared its policy and fails the boot otherwise.
*Follow-up: what is the downside of global-by-default?* Public endpoints (health, webhooks) must be explicitly listed, and an allowlist that grows carelessly becomes a hole, so changes to it get review.

## In a real codebase

Read the order of lines in [src/app.ts](../../../../src/app.ts) as a pipeline. `app.use(cors)` and `app.use(requestLogger)` come first, so every request, including failures and preflights, passes through them and is logged. `app.use(express.json())` follows, ahead of every router that needs `req.body`. Then routers are mounted: `/api/admin` (no auth, flagged by a TODO comment), `/api/diagnostics` guarded by its own `diagnosticsKey` middleware, and `/api` guarded by `auth`. Last come `notFound` and `errorHandler`. That is the shape drawn at the top of this lesson. [src/middlewares/cors.ts](../../../../src/middlewares/cors.ts) is a compact middleware that exercises both exits from the model: for an `OPTIONS` request it ends the cycle with `res.sendStatus(204)` and returns without calling `next()`; for any other method it falls through to `next()`. [src/middlewares/not-found.ts](../../../../src/middlewares/not-found.ts) shows the Express 5 style: it does not respond but **throws** an `AppError`, which Express forwards to `errorHandler`, so even the 404 response goes through the single place that formats errors.

## Further reading

- Express documentation, "Using middleware": https://expressjs.com/en/guide/using-middleware.html
- Express documentation, "Writing middleware": https://expressjs.com/en/guide/writing-middleware.html
- Express 5 API reference, `app.use`: https://expressjs.com/en/5x/api.html#app.use
