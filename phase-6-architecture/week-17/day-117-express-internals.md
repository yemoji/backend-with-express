# Day 117: Express internals: `Layer`, the router stack, how `next()` walks it

**Day 117 · Phase 6: Architecture · Week 17 · Level: Senior**

## Goal

By the end of today you can:

- explain what `express()` returns, what happens in `app.handle`, and how `app.use`, `app.get` and `express.Router()` turn into a **stack of `Layer` objects**, each a path matcher plus a function;
- trace one request through the source: the `next()` loop, path matching, prefix stripping for mounted routers, method checks, `next('route')`, `next('router')`, error mode, and why 10,000 synchronous middleware do not overflow the call stack;
- inspect a live application's stack (`app.router.stack`, `listRoutes()`, the `express.router.request` tracing channel, `DEBUG=router*`) and explain the production bugs that come from these mechanics: shadowed routes, error handlers detected by `fn.length`, hung requests.

## Recall (10 min)

1. (Day 116) Why does a lint rule that matches import strings miss some deep imports, and what catches them?
2. (Day 103) Where does an Express request spend its CPU time, and why is route matching linear?
3. (Day 20) What is the difference between `next()`, `next('route')` and `next(err)`?

<details>
<summary>Answers</summary>

1. A relative import such as `../../catalog/internal/x.js` written from inside another module contains no recognisable module path; only resolving it against the importing file shows that it enters another module. A rule that resolves paths (the local rule of Day 116), package `exports`, or TypeScript project references catch it.
2. In the router walk (each request tests layers in registration order until one matches), the middleware work (logging most), and serialization (`res.json`, ETag hashing). Matching is linear because the stack is an array walked from the start; nothing indexes it by path.
3. `next()` passes to the next matching layer; `next('route')` skips the remaining handlers of the current route and continues with the next matching layer after it; `next(err)` switches to error mode, where only error-handling middleware (four parameters) runs.

</details>

## Concept (25 min)

> Read on Express **5.3.0**, which installs **router 2.3.0** and **path-to-regexp 8.4.2**, and compared with Express **4.22.3**; experiments on Node 22.20 on Windows. In Express 5 the router lives in the separate `router` package (`node_modules/router/`); in Express 4 it is `node_modules/express/lib/router/`. Open the files as you read: `router/index.js` (about 780 lines), `router/lib/layer.js`, `router/lib/route.js` and `express/lib/application.js`.

### What `express()` returns

`createApplication()` in `express/lib/express.js` builds a **function**:

```js
var app = function(req, res, next) { app.handle(req, res, next); };
mixin(app, EventEmitter.prototype, false);
mixin(app, proto, false);            // application.js: use, get, set, listen, handle, ...
app.request = Object.create(req, { app: { ..., value: app } });
app.response = Object.create(res, { app: { ..., value: app } });
app.init();
```

That is why `http.createServer(app)` works: Node calls `app(req, res)` for every request, and `app.listen()` is a three-line wrapper doing exactly that. It is also why an Express app can be **mounted** in another (`parent.use('/admin', adminApp)`): a sub-app is just another function with the `(req, res, next)` signature.

### `app.handle`: the entry point of every request

```js
app.handle = function handle(req, res, callback) {
  var done = callback || finalhandler(req, res, { env: this.get('env'), onerror: logerror.bind(this) });
  if (this.enabled('x-powered-by')) res.setHeader('X-Powered-By', 'Express');
  req.res = res; res.req = req;
  Object.setPrototypeOf(req, this.request)       // req.get, req.ip, req.query ... come from here
  Object.setPrototypeOf(res, this.response)      // res.json, res.status ... come from here
  if (!res.locals) res.locals = Object.create(null);
  this.router.handle(req, res, done);
};
```

Three things to remember:

- **Express does not wrap `req` and `res`.** It changes their prototypes, so the objects are still Node's `IncomingMessage` and `ServerResponse`. The chain becomes `req → app.request → express's request prototype → http.IncomingMessage.prototype`. Anything Node gives you (`req.socket`, `res.writeHead`) still works.
- **`done` is `finalhandler`**: when the stack runs out it answers `404 Cannot GET /x`, or `err.status`/`err.statusCode`/500 for an error, as an HTML page, and logs the error's stack to stderr unless the `env` setting is `test`.
- **Express 4 did this differently**: `app.lazyrouter()` inserted two middleware layers at the bottom of every app, `query` (parsing `req.query` once into a plain property) and `expressInit` (setting the prototypes and `X-Powered-By`). You can still see them in an Express 4 stack dump (below). In Express 5 they are gone: the prototypes are set in `app.handle`, and `req.query` is a getter that parses on every access (Day 17).

### The stack and its layers

A **router** is also a function (`router(req, res, next)` calls `router.handle`) with an array, `router.stack`. Every registration pushes a **`Layer`**:

| You write | What is pushed onto `router.stack` |
| --------- | ---------------------------------- |
| `app.use(fn)` | `Layer('/', { end: false }, fn)`: a prefix matcher; `/` matches everything (a fast path, `layer.slash`) |
| `app.use('/v1/products', productsRouter)` | `Layer('/v1/products', { end: false }, productsRouter)`: the router is just the layer's handle |
| `app.get('/health', h1, h2)` | `router.route('/health')`: **one** layer `Layer('/health', { end: true }, handle)` whose `handle` calls `route.dispatch`, with `layer.route = route`; then `route.get(h1, h2)` pushes two layers **into `route.stack`**, each tagged `method = 'get'` |

So there are two levels: the router's stack (middleware layers and route layers) and, inside each route, a small stack of method-tagged handlers. E1 prints it for a small app. Express 5.3 can also list the routes with `app.router.listRoutes()` (new in router 2.3.0, below).

A `Layer` (`router/lib/layer.js`) holds:

- `handle`: your function, and `name`: its function name (`'<anonymous>'` for arrows assigned nowhere, which is why named functions make traces readable);
- `matchers`: functions compiled by `path-to-regexp`'s `match()` with `sensitive` (case, default insensitive), `end` (whole path for routes, prefix for `use`), `trailing: !strict` (one trailing slash tolerated by default) and `decode: decodeParam`;
- `match(path)`, which returns `{ params, path, keys, pattern }` or `false`. Malformed percent-encoding in a parameter (`/products/%E0%A4%A`) makes `decodeParam` throw a `URIError` with `status = 400`, so you get a 400 rather than a 500.

Router 2.3.0's changelog says "Keep layer match results local to each request: the internal `Layer` no longer stores `keys`, `params` or `path`". Express 4's layer **stored** `this.params` and `this.path` on the shared layer object during `match` and copied them onto `req` right away. That was safe only because nothing asynchronous ran between the match and the copy. A layer is shared by every concurrent request, so per-request data on it is a hazard that 2.3 removed.

### Calling a handler: `handleRequest` and `handleError`

```js
Layer.prototype.handleRequest = function handleRequest (req, res, next) {
  const fn = this.handle
  if (fn.length > 3) return next()                 // an error handler: skipped when there is no error
  try {
    const ret = handlePromise(fn(req, res, next))  // Express 5: a returned promise is watched...
    if (ret) ret.then(noop, function (error) { next(error || new Error('Rejected promise')) })   // ...and a rejection becomes next(err)
  } catch (err) {
    next(err)                                      // a synchronous throw becomes next(err)
  }
}
// handleError is the mirror image: if (fn.length !== 4) return next(error)
```

(Simplified: the real function also has a branch for the tracing channel.) This is the whole Express 4 vs 5 async story in four lines: Express 4's `handle_request` has the `try/catch` but not the `.then`, so a rejected promise is invisible to it and the request hangs (Day 24).

It also means **Express decides whether a function is an error handler by counting its declared parameters** (`Function.prototype.length`). Two common ways to get that wrong, measured below:

- a default value: `(err, req, res, next = noop) => …` has `length` 3, because parameters from the first default onward are not counted;
- a generic wrapper: `(...args) => handler(...args)` has `length` 0.

In both cases the "error handler" is treated as a normal middleware, skipped in error mode, and the client gets the default HTML error page.

### `next()`: the walk

`router.handle(req, res, done)` sets up per-request state in a closure (`idx = 0`, `removed = ''`, `slashAdded`, `sync = 0`, the parent's `baseUrl` and `params`) and calls `next()` once. Annotated, from `router/index.js`:

```js
function next (err) {
  let layerError = err === 'route' ? null : err        // 'route' at this level just means "keep going"
  // restore req.url / req.baseUrl if the previous layer was a mounted one (undo the prefix strip)
  if (removed.length !== 0) { req.baseUrl = parentUrl; req.url = protohost + removed + req.url.slice(protohost.length); removed = '' }
  if (layerError === 'router') { setImmediate(done, null); return }   // leave this router, continue in the parent
  if (idx >= stack.length) { setImmediate(done, layerError); return } // ran off the end: parent's next, or finalhandler
  if (++sync > 100) return setImmediate(next, err)                    // bound the synchronous recursion (below)

  const path = getPathname(req)
  let layer, match, route
  while (!match && idx < stack.length) {                // find the next layer that applies
    layer = stack[idx++]; route = layer.route
    try { match = layer.match(path) } catch (err) { layerError = layerError || err; match = false }  // e.g. bad %-encoding
    if (!match) continue
    if (!route) continue                                 // plain middleware: always eligible (error or not)
    if (layerError) { match = false; continue }          // ROUTES never run while an error is pending
    if (!route._handlesMethod(req.method) && req.method !== 'HEAD') match = false   // path ok, method not (HEAD falls back to GET)
  }
  if (!match) return done(layerError)

  if (route) req.route = route
  req.params = self.mergeParams ? mergeParams(match.params, parentParams) : match.params
  processParams(self.params, layer, match.keys, paramcalled, req, res, function (err) {   // app.param() callbacks
    if (err) next(layerError || err)
    else if (route) layer.handleRequest(req, res, next)          // route layer → route.dispatch
    else trimPrefix(layer, layerError, match.path, path)         // middleware layer
    sync = 0
  })
}
```

(Simplified: the real code also tracks an added leading slash, builds the automatic `OPTIONS` response, and records errors for tracing.)

`trimPrefix` is what makes mounting work. For a middleware layer matched on `/v1/products`, it checks that the prefix ends at a `/` boundary (`/v1/productsX` does not match), cuts it off `req.url` (`/v1/products/42?x=1` becomes `/42?x=1`), sets `req.baseUrl` to `/v1/products`, and calls the layer, in error mode (`handleError`) or not (`handleRequest`). When that layer calls `next`, the cut is undone first. A mounted router therefore never knows where it is mounted, and `req.originalUrl` always keeps the full URL.

`route.dispatch` (`router/lib/route.js`) runs the same kind of loop over the route's own small stack, picking layers whose `method` equals the request's (HEAD runs GET handlers unless a HEAD handler exists). `next('route')` there returns to the router's `next` (skip the rest of this route); `next('router')` is passed up so the router exits; running off the end returns to the router with whatever error is pending.

```mermaid
sequenceDiagram
  participant N as Node http
  participant A as app.handle
  participant R as app router next()
  participant P as products router next()
  participant RT as route.dispatch
  participant H as getProduct
  N->>A: app(req, res)
  A->>R: router.handle(req, res, finalhandler)
  R->>R: jsonParser layer: match '/', handleRequest
  R->>R: requestId layer
  R->>P: layer '/v1/products': trimPrefix, url '/42'
  P->>RT: route layer '/:id' (GET ok): dispatch
  RT->>H: handleRequest(req, res, next)
  H-->>N: res.json(...) writes the response
```

### Why 10,000 middleware do not overflow the stack

Every synchronous `next()` call nests one level deeper on the JavaScript call stack: the trace below shows `jsonParser` starting, then `requestId` starting **inside** it, and so on, with the `end` events arriving in reverse order. With thousands of layers that would eventually throw `RangeError: Maximum call stack size exceeded`. The guard `if (++sync > 100) return setImmediate(next, err)` unwinds the stack every 100 synchronous steps and continues on the next event-loop iteration; `sync` is reset whenever a layer returns. E2 measured 10,000 layers: the request succeeded with **101** `setImmediate` hops. The same guard exists in Express 4's router and in `route.dispatch`. The end of the stack is also reached through `setImmediate(done, …)`, so `done` never runs inside the last middleware's stack frame.

### Error mode, step by step

Putting the loop and the layer together:

- a throw, a rejection or `next(err)` sets `layerError`;
- the loop then **skips every route layer** (`if (layerError) { match = false; continue }`) and **every non-error middleware** (`handleError` calls `next(error)` again when `fn.length !== 4`);
- the first matching four-argument middleware receives it. If it calls `next()` with no argument, error mode ends and normal layers after it run again (E3: "recovers");
- if nothing handles it, `done(err)` reaches `finalhandler`.

E3 also shows `next('router')`: the sub-router exits, its prefix strip is undone (`url="/sub/a?q=1"`, `baseUrl=""`), and the parent continues after the mount.

### Order is the routing table

Because the stack is an array walked from the start and the first matching layer wins, **registration order is semantics**:

- `router.get('/:id')` registered before `router.get('/export')` sends `/export` to the `:id` handler (`id = 'export'`): a shadowed route.
- A catch-all `app.use((req, res) => res.status(404)…)` registered before a module's router makes that module unreachable.
- Global middleware registered after the routes never runs for them.
- Matching is linear in the number of layers before the match (Day 103); prefix routers reduce it, because a non-matching mount skips its whole subtree with one test.

### Observing it

- **The stack**: `app.router.stack` in Express 5 (`app._router.stack` in Express 4; `app.router` throws a 3.x-migration error there). Each layer has `name`, `route` (for route layers, with `route.methods` and `route.stack`) and `handle.stack` for mounted routers. `listRoutes()` (router 2.3.0) returns `{ path, methods, router }` per registered path and does not recurse into mounted routers; it is not in Express 4, and a 5.x install that resolved an older router 2.x will not have it.
- **`DEBUG=router*`**: the router logs every registration and every dispatch through the `debug` package (namespaces `router`, `router:layer`, `router:route`; Express itself uses `express:application` and `express:view`).
- **The tracing channel**: router 2.3.0 publishes on the `diagnostics_channel` tracing channel `express.router.request` (handlers, error handlers and `router.param()` callbacks). Subscribing gives you each layer's start and end with its `name` and the matched `route` pattern. That is useful for per-middleware timing and for APM libraries. With no subscriber it costs one check per layer.
- **Stack traces** of errors thrown in handlers show the same structure from the inside: `Function.handle → next → processParams → Layer.handleRequest → handle → Route.dispatch → next → Layer.handleRequest → your handler`.

### A request that never ends

Nothing in the walk has a timeout. A handler that neither responds nor calls `next()` simply returns; the stack frame is gone, no layer is waiting, and the request stays open until the client, a proxy or `server.requestTimeout` (Day 83) gives up (E4). Express cannot detect it, because "not called yet" and "will never be called" look the same. That is why Day 83's server timeouts and Day 104's deadlines exist.

## Code (20 min)

Install: `npm i express` and `npm i -D typescript tsx @types/node @types/express`; for the Express 4 comparison in a separate folder, `npm i express@4`. Run each file with `npx tsx <file>`.

```ts
// internals.ts: look inside Express 5's router: the stack, the sync limit, how next(value) routes, a hung request
import express from 'express';
import type { Request, Response, NextFunction } from 'express';
import http from 'node:http';

type AnyLayer = { name: string; route?: { path: string; methods: Record<string, boolean>; stack: AnyLayer[] }; handle: { stack?: AnyLayer[] }; rawPath?: unknown; method?: string };

const products = express.Router();
products.get('/:id', function getProduct(req, res) { res.json({ id: req.params.id }); });

const app = express();
app.use(express.json());
app.use(function requestId(req, res, next) { res.setHeader('x-request-id', 'r1'); next(); });
app.use('/v1/products', products);
app.get('/health', function health(_req, res) { res.send('ok'); });
app.use(function onError(err: Error, _req: Request, res: Response, _next: NextFunction) { res.status(500).json({ error: err.message }); });

console.log('--- E1: app.router.stack');
function dump(stack: AnyLayer[], indent = '') {
  for (const l of stack) {
    const kind = l.route ? `route   ${Object.keys(l.route.methods).join(',')}` : l.handle.stack ? 'router' : 'middleware';
    console.log(`${indent}${kind.padEnd(14)} path=${JSON.stringify(l.rawPath)} name=${l.name} arity=${(l.handle as unknown as Function).length}`);
    if (l.route) for (const r of l.route.stack) console.log(`${indent}    route layer method=${r.method} name=${r.name}`);
    if (l.handle.stack) dump(l.handle.stack, indent + '    ');
  }
}
const router = (app as unknown as { router: { stack: AnyLayer[]; listRoutes?: () => unknown } }).router;
dump(router.stack);
console.log('listRoutes():', JSON.stringify(router.listRoutes?.()));

const server = http.createServer(app).listen(0);
const port = (server.address() as { port: number }).port;
const r = await fetch(`http://127.0.0.1:${port}/v1/products/42`);
console.log('GET /v1/products/42 ->', r.status, await r.text());

console.log('--- E2: 10,000 synchronous middleware (does next() overflow the call stack?)');
{
  const deep = express();
  let immediates = 0;
  const realSetImmediate = globalThis.setImmediate;
  for (let i = 0; i < 10_000; i++) deep.use((_q, _s, next) => next());
  deep.get('/', (_q, res) => res.send('reached'));
  const s = http.createServer((q, s2) => { (globalThis as any).setImmediate = (...a: Parameters<typeof setImmediate>) => { immediates++; return realSetImmediate(...a); }; deep(q as any, s2 as any, () => {}); }).listen(0);
  const t = performance.now();
  const res = await fetch(`http://127.0.0.1:${(s.address() as { port: number }).port}/`);
  console.log('  status', res.status, await res.text(), `in ${(performance.now() - t).toFixed(1)} ms, setImmediate hops: ${immediates}`);
  globalThis.setImmediate = realSetImmediate;
  s.close();
}

console.log('--- E3: how next(value) moves through the stack');
{
  const a = express();
  const log: string[] = [];
  a.get('/x', (_q, _s, next) => { log.push('route1.h1'); next('route'); }, (_q, res) => { log.push('route1.h2 (skipped)'); res.send('h2'); });
  a.get('/x', (_q, _s, next) => { log.push('route2.h1'); next(new Error('boom')); });
  a.use((_q, _s, next) => { log.push('plain mw (skipped: error pending)'); next(); });
  a.get('/x', (_q, res) => { log.push('route3 (skipped: routes never match with an error)'); res.send('r3'); });
  a.use((err: Error, _q: Request, _s: Response, next: NextFunction) => { log.push(`error mw 1 got "${err.message}", recovers`); next(); });
  a.use((_q, res) => { log.push('plain mw after recovery'); res.send(log.join(' > ')); });
  const sub2 = express.Router();
  sub2.use((_q, _s, next) => { log.push('sub router mw: next("router")'); next('router'); });
  sub2.get('/', (_q, res) => res.send('never'));
  const outer = express();
  outer.use('/sub', sub2);
  outer.use((q, res) => res.send(`after router: baseUrl="${q.baseUrl}" url="${q.url}" originalUrl="${q.originalUrl}"`));
  const s = http.createServer(a).listen(0); const s2 = http.createServer(outer).listen(0);
  console.log('  GET /x       ->', await (await fetch(`http://127.0.0.1:${(s.address() as any).port}/x`)).text());
  log.length = 0;
  console.log('  GET /sub/a?q=1 ->', await (await fetch(`http://127.0.0.1:${(s2.address() as any).port}/sub/a?q=1`)).text(), '|', log.join(' > '));
  s.close(); s2.close();
}

console.log('--- E4: a handler that neither responds nor calls next()');
{
  const a = express();
  a.get('/hang', (_q, _res) => { /* forgot to respond */ });
  const s = http.createServer(a).listen(0);
  try { await fetch(`http://127.0.0.1:${(s.address() as any).port}/hang`, { signal: AbortSignal.timeout(1000) }); }
  catch (e) { console.log('  client gave up after 1 s:', (e as Error).name); }
  s.close();
}
server.close();
```

Output:

```text
--- E1: app.router.stack
middleware     path="/" name=jsonParser arity=3
middleware     path="/" name=requestId arity=3
router         path="/v1/products" name=router arity=3
    route   get    path="/:id" name=handle arity=3
        route layer method=get name=getProduct
route   get    path="/health" name=handle arity=3
    route layer method=get name=health
middleware     path="/" name=onError arity=4
listRoutes(): [{"path":"/v1/products"},{"path":"/health","methods":["GET","HEAD"]}]
GET /v1/products/42 -> 200 {"id":"42"}
--- E2: 10,000 synchronous middleware (does next() overflow the call stack?)
  status 200 reached in 14.3 ms, setImmediate hops: 101
--- E3: how next(value) moves through the stack
  GET /x       -> route1.h1 > route2.h1 > error mw 1 got "boom", recovers > plain mw after recovery
  GET /sub/a?q=1 -> after router: baseUrl="" url="/sub/a?q=1" originalUrl="/sub/a?q=1" | sub router mw: next("router")
--- E4: a handler that neither responds nor calls next()
  client gave up after 1 s: TimeoutError
```

E1 shows the two levels: `app.get('/health')` is one router layer named `handle` (the closure that calls `route.dispatch`) with the user's `health` function inside `route.stack`. `express.json()` is a layer named `jsonParser`, and the mounted router is a layer named `router` whose own stack holds the `/:id` route.

The tracing channel, on the same app with an `async` handler:

```ts
// trace.ts: subscribe to the router's tracing channel and print the nesting of one request
import express from 'express';
import dc from 'node:diagnostics_channel';
import http from 'node:http';

const products = express.Router();
products.get('/:id', async function getProduct(req, res) { await new Promise((r) => setTimeout(r, 5)); res.json({ id: req.params.id }); });
const app = express();
app.use(express.json());
app.use(function requestId(_req, res, next) { res.setHeader('x-request-id', 'r1'); next(); });
app.use('/v1/products', products);

let depth = 0;
dc.tracingChannel('express.router.request').subscribe({
  start(ctx: any) { console.log(`${'  '.repeat(depth++)}start ${ctx.layer.name} (pattern ${ctx.route})`); },
  end(ctx: any) { console.log(`${'  '.repeat(--depth)}end   ${ctx.layer.name}`); },
  asyncStart() {},
  asyncEnd(ctx: any) { console.log(`asyncEnd ${ctx.layer.name} (its promise settled)`); },
  error(ctx: any) { console.log(`error ${ctx.layer.name}: ${ctx.error?.message}`); },
});
const server = http.createServer(app).listen(0, async () => {
  const r = await fetch(`http://127.0.0.1:${(server.address() as any).port}/v1/products/42`);
  console.log('->', r.status, await r.text());
  server.close();
});
```

```text
start jsonParser (pattern /)
  start requestId (pattern /)
    start router (pattern /v1/products)
      start getProduct (pattern /:id)
      end   getProduct
    end   router
  end   requestId
end   jsonParser
asyncEnd getProduct (its promise settled)
-> 200 {"id":"42"}
```

The nesting is the call stack: each middleware calls `next()` synchronously, so the next layer starts **inside** it. `getProduct` returns a promise, so its synchronous part ends at once and `asyncEnd` arrives 5 ms later, after every `end`.

`DEBUG=router* npx tsx debug.ts` (a minimal app: JSON parser, products router, one request), with timestamps removed:

```text
router:route new '/:id'
router:layer new '/:id'
router:route get /:id
router:layer new '/'
router use '/' jsonParser
router:layer new '/'
router use '/v1/products' router
router:layer new '/v1/products'
router dispatching GET /v1/products/42
router jsonParser  : /v1/products/42
router trim prefix (/v1/products) from url /v1/products/42
router router /v1/products : /v1/products/42
router dispatching GET /42
```

Express 4, for comparison (`express4-stack.cjs`, CommonJS):

```js
const express = require('express4');
const app = express();
app.use(express.json());
app.get('/health', function health(req, res) { res.send('ok'); });
for (const l of app._router.stack) console.log((l.route ? 'route ' + Object.keys(l.route.methods) : 'middleware').padEnd(12), l.name, l.regexp);
console.log('app.router in 4:', (() => { try { return app.router; } catch (e) { return 'throws: ' + e.message; } })());
```

```text
middleware   query /^\/?(?=\/|$)/i { fast_star: false, fast_slash: true }
middleware   expressInit /^\/?(?=\/|$)/i { fast_star: false, fast_slash: true }
middleware   jsonParser /^\/?(?=\/|$)/i { fast_star: false, fast_slash: true }
route get    bound dispatch /^\/health\/?$/i { fast_star: false, fast_slash: false }
app.router in 4: throws: 'app.router' is deprecated!
Please see the 3.x to 4.x migration guide for details on how to update your app.
```

The two init layers, the compiled regular expressions (case-insensitive `i`, optional trailing slash `\/?`) and the route layer named `bound dispatch` are all Express 4 details that changed in 5.

Error handlers are recognised by `fn.length`:

```ts
// arity.ts: Express decides "error handler or not" by counting declared parameters (fn.length)
import express from 'express';
import type { Request, Response, NextFunction, ErrorRequestHandler } from 'express';
import http from 'node:http';

const noop = () => {};
const handlers: Record<string, ErrorRequestHandler> = {
  'four parameters': (err, _req, res, _next) => { res.status(500).send(`handled: ${(err as Error).message}`); },
  'default value on next': ((err: Error, _req: Request, res: Response, _next: NextFunction = noop) => { res.status(500).send(`handled: ${err.message}`); }) as ErrorRequestHandler,
  'wrapped with (...args)': ((...args: Parameters<ErrorRequestHandler>) => { const [err, , res] = args; res.status(500).send(`handled: ${(err as Error).message}`); }) as ErrorRequestHandler,
};
for (const [label, h] of Object.entries(handlers)) {
  const app = express();
  app.get('/', () => { throw new Error('boom'); });
  app.use(h);
  const s = http.createServer(app).listen(0);
  const r = await fetch(`http://127.0.0.1:${(s.address() as { port: number }).port}/`);
  const body = await r.text();
  console.log(`${label.padEnd(24)} length=${h.length}  -> ${r.status} ${body.startsWith('<!DOCTYPE') ? '(Express default HTML error page)' : body}`);
  s.close();
}
```

`NODE_ENV=test npx tsx arity.ts` (in any other environment, `finalhandler` also prints each stack to stderr):

```text
four parameters          length=4  -> 500 handled: boom
default value on next    length=3  -> 500 (Express default HTML error page)
wrapped with (...args)   length=0  -> 500 (Express default HTML error page)
```

## Build (20 min)

**Goal:** you have read the router's source with Stockroom's own stack in front of you, and you can show, with output from your app, how one request walks it.

**Steps**

1. **Dump the stack.** `scripts/dump-routes.ts` imports `createApp` with the Day 113 composition root's test fakes, walks `app.router.stack` recursively (as in E1, printing the mount prefix for mounted routers: the layer's `matchers` are not readable as strings, so keep the prefix you registered, or read it from `listRoutes()` at each level) and prints one line per layer: kind, full path, methods, function name, `fn.length`. Name your anonymous middleware so the output is readable.
2. **Check the order.** In the dump, find: every global middleware and where it sits relative to the routers; any `/:param` route registered before a fixed path on the same router (`/:id` before `/export` or `/import`); the position of the not-found handler and of the error handler (last). Write what you find into `notes/express-internals.md`, including anything you had to move.
3. **Trace a real request.** Add a dev-only subscriber (`if (config.nodeEnv === 'development' && config.traceLayers)` in `server.ts`) to `express.router.request` that logs each layer's name, pattern and duration (from `start` to `end`, or to `asyncEnd` for promise-returning layers) at debug level with the request id. Run `GET /v1/products/1` and `POST /v1/orders`, and paste both traces into the notes with one comment per line: which file registered this layer, and why it is where it is.
4. **Annotate the walk.** In the notes, write in your own words the path of `GET /v1/orders/<id>` through `router/index.js`: the `next()` calls, which layers were skipped and why (path, method or error mode), where `trimPrefix` changed `req.url`, and where `req.params` was set. Then the same for a request that fails validation, ending in your error handler.
5. **Two bug hunts on your own app.** (a) Temporarily give your error handler a default parameter (`next: NextFunction = () => {}`), request a missing product, and note what the client receives; revert. (b) Register a test route `router.get('/:id/slow', (req, res) => {})` that never responds and call it with `curl -m 5`; note which timeout ends it, then remove it.

**Acceptance criteria**

```bash
npx tsx scripts/dump-routes.ts | head -40              # every layer, in order, with names (no "<anonymous>" in your own code)
npx tsx scripts/dump-routes.ts | grep -c 'route'        # equals the number of routes in docs/openapi.yaml (plus health/metrics/webhooks)
TRACE_LAYERS=1 npx tsx src/server.ts &                  # then:
curl -s localhost:3000/v1/products/1 -H "Authorization: Bearer $TOKEN" > /dev/null
# the server log shows one line per layer for that request id: requestId, logger, json, auth, ..., products router, /:id handler
```

`notes/express-internals.md` answers: why does an `async` handler's rejection reach your error handler in Express 5 and not in 4 (quote the line); why does a default parameter break an error handler; what does `trimPrefix` change and when is it undone; what stops 10,000 synchronous middleware from overflowing the stack.

<details>
<summary>Solution notes</summary>

- **A recursive dump** that keeps prefixes (Express 5):

```ts
// scripts/dump-routes.ts
import type { Express } from 'express';
import { createTestApp } from '../test/support/test-app.js';     // the Day 113 composition with fakes

type L = { name: string; handle: { length: number; stack?: L[] }; route?: { path: string; methods: Record<string, boolean>; stack: L[] } };

function walk(stack: L[], prefix: string, mounts: string[]) {
  let m = 0;
  for (const layer of stack) {
    if (layer.route) {
      const methods = Object.keys(layer.route.methods).map((x) => x.toUpperCase()).join(',');
      console.log(`route      ${methods.padEnd(8)} ${prefix}${layer.route.path}   [${layer.route.stack.map((s) => s.name).join(', ')}]`);
    } else if (layer.handle.stack) {
      const mount = mounts[m++] ?? '?';
      console.log(`router              ${prefix}${mount}`);
      walk(layer.handle.stack, prefix + mount, ((layer.handle as unknown as { listRoutes?: () => { path: string; router?: unknown }[] }).listRoutes?.() ?? []).filter((r) => r.router).map((r) => String(r.path)));
    } else {
      console.log(`middleware          ${prefix || '/'}   ${layer.name} (length ${layer.handle.length})`);
    }
  }
}

const app: Express = createTestApp();
const router = (app as unknown as { router: { stack: L[]; listRoutes(): { path: string; router?: unknown }[] } }).router;
walk(router.stack, '', router.listRoutes().filter((r) => r.router).map((r) => String(r.path)));
```

  `listRoutes()` lists only mounted routers and routes, in stack order, so the n-th router layer of a stack corresponds to the n-th router entry of `listRoutes()`. On Express 4 there is no `listRoutes`; take the prefixes from your own registration code instead.
- **The trace subscriber**: keep the start time in a `WeakMap` keyed by the context object; for a layer whose handler returned a promise, `end` fires at once and `asyncEnd` when it settles, so measure to `asyncEnd` when it arrives. Read the request id from the Day 79 ALS store (the tracing channel's `start` runs in the request's async context).
- **Typical findings**: the request logger registered after `express.json()`, so bodies that fail to parse are logged without a request id; `/:id` before `/export` in the products router; the rate limiter after the auth middleware, so unauthenticated floods are not limited (Day 101's decision about which comes first).
- **The hung route**: with Day 83's settings the server's `requestTimeout` (or the proxy in front) ends it; without them, only the client's `-m 5` does.

</details>

## Pitfalls

- **Order bugs**: a parameter route shadowing a fixed path, a catch-all before a module's router, global middleware registered after routes.
- **Error handlers that are not recognised** because `fn.length !== 4`: default parameters, rest parameters, generic wrappers (measured: lengths 3 and 0, default HTML page).
- **A handler that neither responds nor calls `next()`**: the request hangs until a timeout. Express cannot detect it.
- **Calling `next()` after responding**, or twice: later layers run against a finished response (`ERR_HTTP_HEADERS_SENT`) or the 404 handler runs after the real response.
- **Relying on `req.url` inside a mounted router** for the full path: it is stripped. Use `req.originalUrl` (and `req.baseUrl`).
- **Reading `app._router`** in Express 5 code (it is `app.router`), or `app.router` in Express 4 (it throws).
- **Expecting `listRoutes()` or the tracing channel on every Express 5 install**: they arrived in router 2.3.0.
- **Treating the stack as a lookup table** in hot paths: matching is linear; thousands of layers before a match cost CPU on every request (Day 103).

## Interview corner

**1. [J] What does `express()` return?**
A function `(req, res, next)` with the application methods mixed in (`use`, `get`, `set`, `listen`, `handle`) and EventEmitter behaviour. Node's `http.createServer(app)` calls it for every request; `app.listen` just does that. Because it is a plain request handler function, an app can be mounted inside another app.
*Follow-up: does Express wrap `req` and `res`?* No: `app.handle` changes their prototypes to the app's request and response prototypes, so they remain Node's objects with Express methods added through the prototype chain.

**2. [M] How does the router decide which middleware runs for a request?**
The router has an array of layers, each a path matcher plus a function. `next()` walks it from the current index: it tests each layer's path (prefix for `use`, whole path for routes), skips route layers whose method does not match (HEAD may use GET), skips routes entirely and non-error middleware while an error is pending, and calls the first eligible layer. For a mounted middleware it strips the prefix from `req.url` and restores it when that layer calls `next`. Registration order is therefore the routing table.
*Follow-up: why is `/v1/productsX` not matched by `use('/v1/products')`?* After the prefix matches, the next character must be `/` or the end of the path.

**3. [M] How does Express know a middleware is an error handler?**
By `fn.length`, the number of declared parameters: exactly 4 means error handler. `handleRequest` skips functions with more than 3 parameters, and `handleError` skips functions that do not have exactly 4. So `(err, req, res, next = noop)` (length 3) or a `(...args)` wrapper (length 0) are treated as normal middleware and never see errors; my test got Express's default HTML error page with both.
*Follow-up: how do you make a wrapper safe?* Declare four parameters explicitly in the wrapper, or use `Object.defineProperty(wrapper, 'length', { value: 4 })`.

**4. [M] What changed in the router between Express 4 and 5?**
It moved to the separate `router` package; `Layer.handleRequest` now watches a returned promise and turns a rejection into `next(err)`; path syntax moved to `path-to-regexp` 8 (no `*`, `?` or inline regexes); the `query` and `expressInit` init layers are gone (prototypes are set in `app.handle`, `req.query` is a getter); the route layer's handle is a `handle` closure instead of `bound dispatch`. With router 2.3: layers no longer store per-request match state, `listRoutes()` exists, and there is a `diagnostics_channel` tracing channel.
*Follow-up: where is the stack?* `app.router.stack` in 5, `app._router.stack` in 4.

**5. [S] Why does a chain of 10,000 synchronous middleware not overflow the call stack, and what does the trick cost?**
Each synchronous `next()` nests a frame, so the router counts synchronous steps and after 100 continues with `setImmediate(next)`, which unwinds the stack and resumes on the next loop iteration; in my test 10,000 layers took 101 hops. The cost is latency: each hop waits for the current event-loop phase to finish, so other I/O and timers can interleave. With realistic stacks of 10–30 layers it never happens.
*Follow-up: is the end of the stack synchronous?* No, the router reaches `done` through `setImmediate` too, so the final handler never runs inside the last middleware's frame.

**6. [S] A request to your Express service sometimes never gets a response, and nothing is logged. How do you find out where it stops?**
In the walk, a layer that neither responds nor calls `next` just returns, and nothing waits on it, so look for the last layer that started. Use the `express.router.request` tracing channel (or a temporary wrapper that logs each layer's name with the request id) and compare requests that complete with ones that hang; look for code paths without a `next()` (an `if` branch, a callback API whose error path is not handled, a promise that never settles). Meanwhile set server and proxy timeouts so hung requests end, and log requests that are closed without a response (`res.on('close')` with `!res.writableEnded`).
*Follow-up: why doesn't Express time out such requests itself?* It cannot tell "not called yet" from "never called"; timeouts are a server policy (`server.requestTimeout`, deadlines).

**7. [S] How would you add per-middleware timing to every request without editing each middleware?**
On Express 5 with router 2.3, subscribe to the `express.router.request` tracing channel: it publishes the start and end of each layer, plus `asyncEnd` when a returned promise settles, with the layer and the route pattern. Record durations as histograms keyed by layer name and route. On older versions, wrap each layer's `handle` after registration while preserving `fn.length` (or the error handlers break). Keep it sampled or dev-only if the overhead matters.
*Follow-up: why does the synchronous duration of an outer middleware include the inner ones?* Because `next()` is called synchronously inside it: the inner layers run in its stack frame, so "end" of the outer layer comes after the inner ones.

## In a real codebase

The order of mounts in this repository relies on exactly today's rule that the first matching layer wins. In [src/routes.ts](../../../../src/routes.ts), `router.use('/analytics/seba-report', sebaReportRouter)` is registered **before** `router.use('/analytics', analyticsRouter)`: a request to `/api/analytics/seba-report/...` reaches the more specific router first, and only falls through to the general analytics router if the SEBA router calls `next()`. Swapping the two lines would send those requests into `analyticsRouter`, where its own routes or 404 handling would decide. [src/app.ts](../../../../src/app.ts) shows the stack you would get from a dump: `cors`, `requestLogger` and `express.json()` first; `/api/admin` and `/api/diagnostics` mounted **before** `app.use('/api', auth, router)`, which is why they are not behind the gateway identity check (the comment in the file says the admin mount is intentionally open for now); and `notFound` then `errorHandler` last. Because `/api/admin` is a prefix of nothing else under `/api`, the trimPrefix rule (next character must be `/`) keeps `/api/administrator` from matching it.

## Further reading

- The `router` package source and changelog (Express 5's router): https://github.com/pillarjs/router
- Express guide, "Writing middleware" and "Error handling" (the four-parameter rule): https://expressjs.com/en/guide/error-handling.html
- Node.js documentation, `diagnostics_channel` and `TracingChannel`: https://nodejs.org/api/diagnostics_channel.html

Next: [Day 118: Express vs Fastify vs NestJS vs Koa vs Hono](day-118-framework-tradeoffs.md)
