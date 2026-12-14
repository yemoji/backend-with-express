# Day 15: What Express adds on top of `http`

**Day 15 · Phase 1: Express core · Week 3 · Level: Junior**

## Goal

By the end of today you can:

- explain what Express is, and show that an Express `app` is just a function you hand to `http.createServer`;
- set up an Express 5 + TypeScript project with `app.ts` (build the app) and `server.ts` (listen) kept apart, and say why;
- list the pieces of your Lab 0 server that Express replaces, and what Express still leaves to you.

## Recall (10 min)

1. (Yesterday) What is the difference between an operational and a programmer error?
2. (Two days ago) What does a hand-written router return for a known path with the wrong method?
3. (A week ago, Day 8) What happens when an emitter emits `'error'` with no listener?

<details>
<summary>Answers</summary>

1. Operational errors are expected run-time failures in correct code (database down, timeout, invalid input); you handle them. Programmer errors are bugs; you log them, answer a generic 500 and fix the code.
2. `405 Method Not Allowed` with an `Allow` header listing the methods that exist for that path.
3. Node throws the error; uncaught, it ends the process.

</details>

## Concept (25 min)

### What Express is

Express is a small web framework for Node. Its job is narrow:

1. **Routing**: map `(method, path pattern)` to a function, with path parameters.
2. **A middleware pipeline**: a request flows through an ordered list of functions; each may handle it, change it, or pass it on.
3. **Convenience on `req` and `res`**: `req.query`, `req.params`, `req.ip`, `res.json()`, `res.status()`, `res.redirect()`, ...
4. **A central place for errors**: functions with four parameters that receive anything thrown or passed to `next(err)`.

It deliberately has no database layer, no validation, no authentication, no project structure, and no opinion about any of them. You assemble those from your own code and from **middleware**, small reusable functions. The "Express ecosystem" is largely middleware.

This course uses **Express 5** (5.1 or newer; Node 18+ is required, you run 22). Express 5 is the `latest` version on npm since March 2025. Where Express 4 behaves differently, lessons show both, labelled, because older codebases and interviews still use version 4.

### An Express app is a request listener

The most useful fact about Express is also the simplest. `express()` returns a **function** with the signature `(req, res)`: exactly what `http.createServer` expects as its request listener.

```ts
import http from 'node:http';
import express from 'express';

const app = express();                    // app is a function (req, res) => void, with extra methods attached
app.get('/health', (_req, res) => { res.json({ status: 'ok' }); });

http.createServer(app).listen(3000);      // the long way
// app.listen(3000);                      // the short way; it does the line above and returns the http.Server
```

`app.listen(...)` is a wrapper around `http.createServer(this).listen(...)`. So everything you learned in Phase 0 still applies: the same `http.Server`, the same events, `server.close()`, `server.keepAliveTimeout`, graceful shutdown. Express does not run its own server.

Express also **extends** Node's objects. Its `req` is Node's `IncomingMessage` with extra properties and methods (`req.query`, `req.params`, `req.ip`, `req.get()`), and its `res` is Node's `ServerResponse` with extra methods (`res.json`, `res.status`, `res.send`). Everything Node gives you (`req.headers`, `res.writeHead`, `res.write`, streaming with `pipeline`) is still there.

### What it replaces from Lab 0

| You wrote by hand (Lab 0) | Express provides |
| ------------------------- | ---------------- |
| `Router` class with `add`/`dispatch`, params regex | `app.get('/products/:id', handler)`, `express.Router()`, path matching |
| `readJson(req, { limitBytes })` | `express.json({ limit: '16kb' })` middleware |
| `sendReply(res, { status, body, headers })` | `res.status(201).json(body)`, `res.set()`, `res.location()` |
| `errorReply`, `try`/`catch` around `dispatch` | Error-handling middleware `(err, req, res, next)`, with async errors forwarded automatically in Express 5 |
| 404 / 405 logic in `dispatch` | A final "not found" middleware; `OPTIONS`/`405` partly automatic |
| Weak ETag + `If-None-Match` → 304 | Automatic ETag for `res.send`/`res.json` and `req.fresh` handling |
| `new URL(req.url).searchParams` | `req.query` (parsed object) |
| `req.socket.remoteAddress` | `req.ip` (aware of `trust proxy`) |
| Hand-written static file serving | `express.static()` |

### What Express leaves to you

- **Validation** of body, params and query (Day 31, with Zod).
- **Authentication and authorization** (Phase 3).
- **Structure**: where controllers, services and data access live (Day 32).
- **Error design**: Express gives you the *mechanism*; the error class hierarchy and body shape are yours (Day 25).
- **Config, logging, graceful shutdown**: `process`-level concerns remain exactly as in Phase 0.

### Project setup

```bash
cd ~/express-lab/stockroom
npm install express
npm install --save-dev @types/express
```

`express` is a runtime dependency; `@types/express` provides TypeScript types and is only needed for development. Check the installed major version with `npm ls express` (it must show 5.x).

### Splitting `app.ts` and `server.ts`

Keep two files with two jobs:

```ts
// src/app.ts: builds the app. Importing this file never opens a port.
import express from 'express';

export function createApp(): express.Express {
  const app = express();
  app.disable('x-powered-by');
  app.use(express.json({ limit: '16kb' }));
  app.get('/health', (_req, res) => { res.json({ status: 'ok' }); });
  return app;
}
```

```ts
// src/server.ts: starts the process. Reads config, listens, handles signals.
import { createApp } from './app.js';

const app = createApp();
const server = app.listen(3000, () => console.log('listening on :3000'));
```

Why separate them: **tests**. A test imports `createApp()` and drives it through an ephemeral port (`app.listen(0)`) or a request library (Day 73) without binding port 3000, installing signal handlers or connecting to production resources. Mixing `listen` into the module that defines the app makes it impossible to import without side effects. A function (`createApp`) rather than a module-level constant also lets tests inject fake dependencies (Day 72). The repository for this course's codebase exports a module-level `app` instead: simpler, with the trade-offs listed in "In a real codebase" below.

### TypeScript with Express

The types you will use constantly:

```ts
import type { Request, Response, NextFunction, RequestHandler } from 'express';

function getProduct(req: Request, res: Response): void {
  const id = req.params.id;        // string
  res.json({ id });
}
```

`Request` is generic: `Request<Params, ResBody, ReqBody, Query>`. The generics only describe what you *claim* about the request; they are not validated at run time (the same warning as `as Product` on Day 6). The honest typing pattern is: parse and validate with Zod, then work with the validated value (Day 31).

Handler signatures: `(req, res)` for a final handler, `(req, res, next)` for middleware, `(err, req, res, next)` for error handlers (Express tells the kinds apart by the **number of declared parameters**, so an error handler with only three parameters is silently treated as an ordinary middleware; Day 24).

With `verbatimModuleSyntax` use `import type` for types and a normal import for the `express` function.

### The request path, summarised

```text
socket → Node HTTP parser → app(req, res)
                              │
                              ▼  ordered middleware and routes, matched in the order registered
              app.use(a) → app.use(b) → app.get('/x', handler) → app.use(notFound) → error handlers
                              │
                              ▼
                        res.json(...)  →  bytes
```

Day 20 explains the model in depth; today only remember that it is **a list, in order**.

### Express 4 vs 5 on day one

| | Express 4 | Express 5 |
| - | --------- | --------- |
| Async handler that throws / rejects | **Not handled**: request hangs, or unhandled rejection crashes; you need a wrapper | Rejection or throw is forwarded to the error middleware |
| `req.body` when nothing parsed it | `{}` after `express.json()` ran with no body | `undefined` |
| `req.query` | Writable property, parsed with `qs` ("extended") | Read-only getter, parsed with Node's `querystring` ("simple") by default |
| Minimum Node | 0.10 | 18 |

Day 26 covers the full list.

> Verify: the `app.listen(port, callback)` callback receives the listen error as its first argument in Express 5 (it was never called with an error in 4). Check the Express 5 migration guide for your installed 5.x.

## Code

### The default behavior you must know

`src/day15/default-errors.ts`:

```ts
import express from 'express';

const app = express();
app.use(express.json());

app.get('/boom', () => {
  throw new Error('synchronous failure');
});

app.get('/reject', async () => {
  await Promise.reject(new Error('async failure'));
});

app.post('/echo', (req, res) => {
  res.json({ body: req.body ?? null });
});

app.listen(3000, () => console.log('listening on :3000'));
```

Run it (`npx tsx src/day15/default-errors.ts`) and call:

```bash
curl -si localhost:3000/boom | head -n 12
```

Expected (abridged; in development, Express's built-in handler shows the error and stack as an HTML page):

```text
HTTP/1.1 500 Internal Server Error
X-Powered-By: Express
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff
Content-Type: text/html; charset=utf-8
Content-Length: 1023

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Error</title>
</head>
<body>
<pre>Error: synchronous failure<br> &nbsp; &nbsp;at ...
```

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/reject       # 500: Express 5 forwarded the rejection
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/echo -H 'Content-Type: application/json' -d '{bad'    # 400
curl -s -X POST localhost:3000/echo                                   # {"body":null}   (Express 5: req.body is undefined)
NODE_ENV=production npx tsx src/day15/default-errors.ts               # then /boom shows only "Internal Server Error", no stack
```

(I ran this against Express 5.2.1: the 500 pages above, `reject` = 500, bad JSON = 400, and a missing body gives `{"body":null}`. The default handler also prints the error and its stack to stderr outside production.) Three lessons from that: the built-in error handler answers with **HTML and a stack trace** unless `NODE_ENV=production`, which is wrong for a JSON API and leaks internals (you will replace it on Days 24 and 25); `X-Powered-By: Express` advertises your framework (disable it); and body-parser errors arrive with the status Express stored on them (400 for bad JSON), which a naive custom error handler can accidentally turn into a 500 if it ignores `err.status`.

### A clean base

`src/app.ts`:

```ts
import express from 'express';

import type { ProductStore } from './product-store.js';

export interface AppDeps {
  store: ProductStore;
}

export function createApp({ store }: AppDeps): express.Express {
  const app = express();
  app.disable('x-powered-by');
  app.use(express.json({ limit: '16kb' }));

  app.get('/health', (_req, res) => {
    res.json({ status: 'ok' });
  });

  app.get('/products', (req, res) => {
    const q = typeof req.query.q === 'string' ? req.query.q : undefined;
    res.json(store.list(q));
  });

  return app;
}
```

`src/server.ts`:

```ts
import { createApp } from './app.js';
import { loadConfig } from './config.js';
import { ProductStore } from './product-store.js';

let config;
try {
  config = loadConfig();
} catch (err) {
  console.error((err as Error).message);
  process.exit(1);
}

const store = new ProductStore();
const app = createApp({ store });
const server = app.listen(config.port, () => console.log(`listening on :${config.port}`));

function shutdown(signal: string): void {
  console.log(`${signal}: closing`);
  server.close(() => process.exit(0));
  setTimeout(() => process.exit(1), 10_000).unref();
}
process.on('SIGINT', () => shutdown('SIGINT'));
process.on('SIGTERM', () => shutdown('SIGTERM'));
```

## Build (20 min)

**Goal:** port the Lab 0 server to Express 5 without losing its behavior, keeping `app.ts` and `server.ts` apart.

**Steps**

1. Install Express and its types (above). Verify `npm ls express` shows 5.x.
2. Keep the working Lab 0 raw-`http` implementation reachable: move it to `src/raw/` (`src/raw/server.ts`, its router and handlers), and add the script `"dev:raw": "tsx watch src/raw/server.ts"`. You will compare against it. Do not delete it.
3. Create `src/app.ts` with `createApp({ store })` and `src/server.ts` as above. `createApp` must register: `GET /health`, `GET /products` (with `?q=`), `GET /products/:id`, `POST /products` using `express.json({ limit: '16kb' })`. Reuse `ProductStore`, `parseProductInput` and the domain errors from Lab 0 for now. Errors thrown from handlers can use the default Express handling today; you replace it on Day 24.
4. Disable `X-Powered-By`.
5. Run both servers on different ports (`PORT=3001 npm run dev:raw`) and write a table in `notes/day-015.md` comparing the same request on both: status, headers (`Content-Length`, `ETag`, `Content-Type`, `X-Powered-By`), and body. Note every difference.

**Acceptance criteria**

```bash
npm run dev &
curl -si localhost:3000/health | head -n 1                 # HTTP/1.1 200 OK
curl -si localhost:3000/health | grep -i x-powered-by      # no output
curl -si localhost:3000/products | grep -i '^etag'         # an ETag appears with no code written for it
ETAG=$(curl -si localhost:3000/products | grep -i '^etag:' | cut -d' ' -f2 | tr -d '\r')
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $ETAG" localhost:3000/products   # 304
curl -si -X POST localhost:3000/products -H 'Content-Type: application/json' \
  -d '{"sku":"EXP-1","name":"Express item","priceMinor":10}' | head -n 1                        # HTTP/1.1 200 OK (for now; Day 18 fixes it to 201)
node -e "const p=require('./package.json'); console.log(p.dependencies.express)"               # ^5.x
```

Importing the app must not open a port:

```bash
npx tsx -e "import('./src/app.ts').then(() => console.log('imported without listening'))"
# imported without listening   (the process exits by itself)
```

<details>
<summary>Solution</summary>

`src/app.ts`:

```ts
import express from 'express';

import { parseId, parseProductInput } from './validation.js';
import type { ProductInput, ProductStore } from './product-store.js';
import { NotFoundError } from './lib/errors.js';

export interface AppDeps {
  store: ProductStore;
}

export function createApp({ store }: AppDeps): express.Express {
  const app = express();
  app.disable('x-powered-by');
  app.use(express.json({ limit: '16kb' }));

  app.get('/health', (_req, res) => {
    res.json({ status: 'ok' });
  });

  app.get('/products', (req, res) => {
    const q = typeof req.query.q === 'string' ? req.query.q : undefined;
    res.json(store.list(q));
  });

  app.get('/products/:id', (req, res) => {
    const id = parseId(req.params.id);
    const product = store.get(id);
    if (!product) throw new NotFoundError('product', id);
    res.json(product);
  });

  app.post('/products', (req, res) => {
    const input = parseProductInput(req.body, { partial: false }) as ProductInput;
    res.json(store.create(input));
  });

  return app;
}
```

What differs from the raw server, and why:

- `ETag` and `304` appear automatically: Express computes a weak ETag from the body of `res.json`/`res.send` and compares it with `If-None-Match` (the `etag` setting, default `weak`).
- `Content-Type: application/json; charset=utf-8` and `Content-Length` are set by `res.json`.
- Your thrown `NotFoundError` is **not** a response yet: the default Express handler turns anything it receives into a 500 HTML page (or uses `err.status`/`err.statusCode` if present; `AppError` uses `statusCode`, so Express 5's default handler may honor it). Check what you get, write it in your notes, and expect to replace this on Days 24–25.
- `req.params.id` is always a string; `parseId` turns it into a validated integer.
- An empty or missing JSON body leaves `req.body` as `undefined` in Express 5, so `parseProductInput(undefined, …)` correctly reports a validation error instead of reading `{}`.

</details>

## Pitfalls

- **Calling `app.listen` inside `app.ts`.** The module cannot be imported for a test without opening a port.
- **Forgetting `express.json()`.** `req.body` is `undefined`. In Express 5 you get no `{}` to hide the mistake.
- **Mounting order.** Middleware registered *after* a route never sees requests that route handled. Order is behavior.
- **Trusting `@types/express` generics as validation.** `Request<{ id: string }>` does not check anything.
- **Leaving the default error handler in place.** HTML errors and stack traces outside `production`.
- **Leaving `X-Powered-By` on.** Free reconnaissance for attackers looking for known Express issues.
- **Mixing Express 4 snippets into an Express 5 app.** Old Stack Overflow answers use `app.del`, `res.send(404)`, `*` routes and `req.param()`, all removed or changed (Day 26).
- **Assuming Express makes you async-safe.** In Express 5 it forwards rejections from handlers it calls. Errors in your own callbacks, timers and floating promises are still your problem (Day 13).
- **Assuming `NODE_ENV` is set.** Express's default error output depends on it; set it explicitly in every environment.

## Interview corner

**1. [J] What is Express and what does it give you over the raw `http` module?**
A minimal web framework on top of Node's `http`. It provides routing with parameters, a middleware pipeline, helpers on `req` and `res` (`res.json`, `req.query`, `req.ip`, `res.redirect`), static file serving and a central error-handling mechanism. It does not provide validation, authentication, an ORM or a project structure.
*Follow-up: does Express replace Node's HTTP server?* No. `app.listen` creates a normal `http.Server` with the app as its request listener.

**2. [J] What is the `app` object?**
A function `(req, res)` with methods attached (`get`, `post`, `use`, `listen`, `set`). It can be passed straight to `http.createServer(app)`, or to an HTTPS server, which is how you serve it over TLS yourself. Calling `app.listen` is shorthand for creating the server and listening.
*Follow-up: can you run two Express apps in one process?* Yes: on different ports with separate servers, or mounted one inside another with `app.use('/admin', adminApp)`.

**3. [J] Why separate `app.ts` from `server.ts`?**
So the app can be imported without side effects: tests create the app and drive it directly, while `server.ts` is the process entry point that reads config, listens and handles signals. It also makes the app a factory that can receive dependencies.
*Follow-up: what does `createApp(deps)` buy you?* Dependency injection: tests pass fakes, production passes real repositories and clients, and no module-level global state is needed.

**4. [M] What changed for async handlers between Express 4 and 5?**
In Express 4 a rejected promise or an exception after an `await` in a handler was not caught: the request hung and the rejection was unhandled, so teams used a wrapper or `express-async-errors`. Express 5 awaits promises returned by handlers and middleware and forwards a rejection (or a thrown error) to the error-handling middleware as if `next(err)` had been called.
*Follow-up: is that enough?* Only for promises the handler returns. Errors in callbacks, event handlers or floating promises still escape.

**5. [M] How does Express decide that a function is an error handler?**
By its arity: a function declared with exactly four parameters `(err, req, res, next)` is an error handler; three or fewer is regular middleware. Declaring fewer than four, for example because `next` is unused and removed, silently turns it into an ordinary middleware that never receives errors.
*Follow-up: how do you keep a linter from removing `next`?* Keep the parameter, prefix it with an underscore, and configure the rule to allow it.

**6. [M] What does Express do for ETags, and when would you turn it off?**
By default `res.send`/`res.json` compute a weak ETag from the response body and, if the request carries a matching `If-None-Match`, answer `304` without the body. It costs a hash computation per response, which can matter for large payloads; I turn it off globally (`app.set('etag', false)`) when the server is behind a cache that handles it, or set the ETag myself from a version number for cheap validation.
*Follow-up: does automatic ETag save server work?* No. The body is still produced, then discarded; it saves bandwidth only.

**7. [S] Your team debates "Express with discipline" versus a framework with built-in structure. What do you consider?**
What the service needs to guarantee: team size and turnover (structure enforces consistency), performance needs (Express is adequate for most APIs and its overhead is dwarfed by I/O; Fastify is faster per request), the ecosystem and hiring pool, the cost of building shared conventions (validation, errors, DI, OpenAPI) yourself, and the migration cost later. With Express I must write and enforce conventions for layering, validation, errors and config, which is cheap in a small team and expensive in a large one. I'd decide by a short spike, document the decision as an ADR (Day 131), and isolate the framework behind a thin HTTP layer so the domain code survives a change (Day 114).
*Follow-up: what is the lowest-risk way to keep the option open?* Keep business logic in services that know nothing about `req`/`res`; then only the controller layer is framework-specific.

**8. [S] How would you make an Express application testable and avoid import-time side effects?**
Build the app in a factory that takes its dependencies (repositories, clock, clients), keep `listen` and process wiring in a separate entry file, avoid connecting to databases or reading configuration at module import time, and make configuration an explicit input. Then tests construct the app with fakes or a test database and use an in-process HTTP client (`supertest`) with no port conflicts.
*Follow-up: what breaks this?* Singletons created at import time (a Prisma client, a Redis connection, a config read), which make every test pay for them and make ordering matter.

## In a real codebase

This repository uses the same two-file split, in a simpler form. [src/app.ts](../../../../src/app.ts) builds the Express app and **exports it as a constant** (`export const app = express()`), registering `cors`, `requestLogger`, `express.json()`, the routers and, last, `notFound` and `errorHandler`. [src/server.ts](../../../../src/server.ts) imports that `app` and calls `app.listen(config.port, …)`, then wires `SIGINT`/`SIGTERM`. Importing `app.ts` therefore never opens a port, so the key benefit holds. The trade-off against a `createApp(deps)` factory: dependencies (Prisma, gRPC clients, the config) are imported directly by the modules that use them, so a test of the app would run against the real modules unless they are replaced at the module level. For a service whose tests are mostly integration tests against a real database that is a reasonable choice; the factory style you are building in Stockroom is better when you want fast unit tests with fakes. Note also what the order in `app.ts` demonstrates: `cors` and the logger first, then `express.json()`, the routers, `notFound`, and `errorHandler` last, which is exactly the "a list, in order" rule.

## Further reading

- Express documentation, Guide: https://expressjs.com/en/guide/routing.html
- Express 5 migration guide: https://expressjs.com/en/guide/migrating-5.html
- Express API reference (5.x): https://expressjs.com/en/5x/api.html
