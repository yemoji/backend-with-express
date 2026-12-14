# Day 16: Routing

**Day 16 · Phase 1: Express core · Week 3 · Level: Junior**

## Goal

By the end of today you can:

- register routes for any HTTP method, with several handlers, using `app.METHOD`, `app.all` and `app.route`;
- write Express 5 path patterns (named parameters, wildcards, optional segments) and translate Express 4 patterns to them;
- predict which route wins when several patterns match, and explain what Express does (and does not do) for HEAD, OPTIONS and 405.

## Recall (10 min)

1. (Yesterday) Why is `app.ts` separate from `server.ts`?
2. (Two days ago) What is the difference between `app.listen(port)` and `http.createServer(app).listen(port)`?
3. (A week ago, Day 9) Why must a request body be decoded after the chunks are joined?

<details>
<summary>Answers</summary>

1. So the app can be imported without opening a port or installing process handlers; tests build the app and drive it directly, and `createApp(deps)` lets them inject fakes.
2. None: `app.listen` is shorthand for creating the HTTP server with the app as request listener and calling `listen`; it returns the `http.Server`.
3. A multi-byte character can be split across chunks; decoding chunks separately produces replacement characters.

</details>

## Concept (25 min)

### A route

A **route** is a method, a path pattern and one or more handlers:

```ts
app.get('/products/:id', (req, res) => {
  res.json({ id: req.params.id });
});
```

Express has one method per HTTP verb, named in lower case: `app.get`, `app.post`, `app.put`, `app.patch`, `app.delete`, `app.head`, `app.options`, and a few others. (`app.del` existed in Express 4 as an alias and is gone in 5; use `app.delete`.) Two helpers cover other cases:

```ts
app.all('/ping', handler);            // any method: GET, POST, PUT, DELETE, ...
app.use('/admin', middleware);        // any method, any path that STARTS with /admin (a prefix); Day 20
```

`app.use` and `app.METHOD` differ in what they match: `app.get('/a', fn)` matches **exactly** `GET /a`, while `app.use('/a', fn)` matches `/a`, `/a/b`, `/a/b/c` for every method, and strips the prefix from `req.url` while it runs. Use `use` for middleware and mounted routers, `get`/`post`/... for endpoints.

### Several handlers per route

A route may take a list of functions, called in order, each deciding whether to continue by calling `next()`:

```ts
app.post('/products', requireAuth, requireRole('manager'), validateBody, createProduct);
// also accepted: arrays, e.g. app.post('/x', [a, b], c)
```

This is how you apply per-route steps (authentication, validation) without applying them to the whole app. Day 20 covers `next` precisely.

### `app.route()`: one path, several methods

```ts
app
  .route('/products/:id')
  .get(getProduct)
  .put(replaceProduct)
  .patch(updateProduct)
  .delete(deleteProduct);
```

It removes the repetition of the path, so a typo in one of four copies of `/products/:id` cannot happen.

### Path patterns in Express 5

Express 5 uses **path-to-regexp 8**, stricter and simpler than the engine in Express 4. A pattern is made of:

| Syntax | Meaning | Example | Matches |
| ------ | ------- | ------- | ------- |
| plain text | literal | `/products` | `/products` |
| `:name` | a **parameter**: one or more characters up to the next `/` (or other separator). Names use letters, digits and underscore | `/products/:id` | `/products/7` → `{ id: '7' }` |
| `*name` | a **wildcard**: one or more segments, captured as an **array** | `/files/*splat` | `/files/a/b/c` → `{ splat: ['a','b','c'] }` |
| `{ ... }` | an **optional** group | `/users{/:id}` | `/users` and `/users/42` |
| `\\` | escape a reserved character | `/price\\(usd\\)` | literal parentheses |

I ran these on Express 5.2.1 to be sure:

```text
pattern                  request                  result
/files/*splat            GET /files/a/b/c         200 {"splat":["a","b","c"]}
/files/*splat            GET /files               404   (a wildcard needs at least one segment)
/any{/*splat}            GET /any                 200 splat undefined
/any{/*splat}            GET /any/x/y             200 {"splat":["x","y"]}
/users{/:id}             GET /users               200 id undefined
/users{/:id}             GET /users/42            200 {"id":"42"}
/img/:name{.:ext}        GET /img/logo.png        200 {"name":"logo","ext":"png"}
/img/:name{.:ext}        GET /img/logo            200 {"name":"logo"}
```

Things that **fail at registration** in Express 5, which used to be valid in Express 4:

```text
app.get('*', …)                 Missing parameter name at index 1: *
app.get('/products/:id(\\d+)')  Unexpected ( at index 13
app.get('/ab?cd', …)            Unexpected ? at index 3
```

#### Translating Express 4 patterns

| Express 4 | Express 5 | Note |
| --------- | --------- | ---- |
| `app.get('*', …)` | `app.get('/*splat', …)` | The wildcard must be named. It does **not** match `/` itself |
| `app.get('/*', …)` | `app.get('/{*splat}', …)` | `{*splat}` also matches the root |
| `/:id?` | `{/:id}` | Optional parameter uses braces |
| `/:id(\\d+)` | `/:id` and validate in code | Regex constraints are removed; validate with Zod or `app.param` |
| `/ab?cd`, `/ab+cd`, `/ab*cd` | write separate routes, or `/a{b}cd` | Regex-like operators are removed |
| `/:file.:ext` | `/:file{.:ext}` or two segments | |
| Regex objects as paths | still possible (`app.get(/^\/a/, …)`), but captures are positional | Prefer string paths |

Why was it changed? The old regex-based syntax allowed patterns that were hard to reason about, slow in the worst case (**ReDoS**, Day 93: a crafted URL could make a pattern backtrack catastrophically) and security-sensitive. The new syntax cannot express such patterns.

### Parameters

- `req.params` is an object of **strings**. `/products/:id` with `/products/007` gives `'007'`, not `7`. Convert and validate yourself.
- Express **decodes** the values: `/items/a%20b` gives `'a b'`. A malformed escape (`/items/%E0%A4%A`) is rejected by Express with a `400` before your handler runs. In your hand-written router you did this check yourself (Day 12).
- A param never matches `/`: `/products/:id` does not match `/products/1/2`.
- **`app.param(name, callback)`** runs a function whenever a route on this app (or router) has a parameter with that name, once per request even if several routes match. It is the place for cross-cutting validation of an id:

```ts
app.param('id', (req, res, next, value) => {
  if (!/^\d+$/.test(value)) {
    res.status(400).json({ error: { code: 'BAD_ID', message: 'id must be a positive integer' } });
    return;
  }
  next();
});
```

(The one-argument form `app.param(fn)` was removed in Express 5.) `req.param('id')`, which searched params, body and query, was also removed; read `req.params`, `req.query` or `req.body` explicitly.

### Case and trailing slashes

By default, Express routing is **case-insensitive** and treats **a trailing slash as optional**: `GET /Case/Sensitive/` matched the route `/Case/Sensitive` in my run. Two settings change it:

```ts
app.set('case sensitive routing', true);
app.set('strict routing', true);    // /foo and /foo/ become different routes
```

Mind that case-insensitivity is only for routing: `req.params` values keep the case sent by the client, and the *resources* behind them (a SKU, a slug) are compared case-sensitively by your code.

### Order is behavior

Express tries routes **in the order they were registered** and stops at the first one that responds. So specific patterns must come before general ones:

```ts
app.get('/products/export', exportProducts);   // must be first
app.get('/products/:id', getProduct);          // would capture "export" as an id if it came first
```

The most frequent routing bug in real services is exactly this. This repository's `src/modules/analytics/analytics.routes.ts` carries a comment about it: "Fixed paths are registered before any `/brokers/:brokerCode`."

### What Express does for you, and what it does not

- **HEAD**: a `GET` route also answers `HEAD` (Express passes it to the GET handler; Node drops the body). You do not write HEAD handlers.
- **OPTIONS**: if the request reaches the end of the stack without being handled, Express answers an `OPTIONS` request on a known path itself, with `Allow: DELETE, GET, HEAD` (the methods defined for that path) and the same text as the body. I checked what happens when you add a catch-all 404 `app.use(...)` at the end, as every real app does: it handles the `OPTIONS` request first, so the automatic answer **disappears** and you get your 404. Treat it as a curiosity, not a feature to rely on. CORS preflight handling is separate middleware (Day 66).
- **405: Express does not generate it.** In my run, `PUT /r` for a path that only defined GET and POST fell through to the 404 handler. If you want a correct 405 with an `Allow` header, you add it yourself (below). Many APIs skip it and return 404; if you care about API quality, add it.
- **404**: when no route responds, Express's final handler answers 404 with an HTML page. Replace it with a JSON `notFound` middleware (Day 25).

A method-not-allowed helper:

```ts
function methodNotAllowed(allowed: string[]): RequestHandler {
  return (_req, res) => {
    res.set('Allow', allowed.join(', '));
    res.status(405).json({ error: { code: 'METHOD_NOT_ALLOWED', message: 'Method not allowed' } });
  };
}

app.route('/health').get(health).all(methodNotAllowed(['GET', 'HEAD']));
```

Because `.all` is registered after `.get`, a GET is answered by `.get` first; any other method falls to `.all`.

### Query strings are not part of matching

`GET /items/5?x=1` matches `/items/:id`. The query is parsed separately into `req.query` (Day 17). In Express 5 the default query parser is `simple` (Node's `querystring`): `?x=1&x=2` gives `{ x: ['1','2'] }`, and `?y[z]=3` gives the literal key `'y[z]'`, not a nested object (Express 4 and its `qs` parser would nest it).

## Code

`src/day16/routing.ts`:

```ts
import express, { type RequestHandler } from 'express';

const app = express();

app.get('/', (_req, res) => { res.json({ routes: ['/products', '/products/:id', '/files/*', '/users{/:id}'] }); });

// fixed path before the parameterized one
app.get('/products/export', (_req, res) => { res.json({ export: true }); });

app.param('id', (_req, res, next, value) => {
  if (!/^\d+$/.test(value)) {
    res.status(400).json({ error: { code: 'BAD_ID', message: 'id must be a positive integer' } });
    return;
  }
  next();
});

app
  .route('/products/:id')
  .get((req, res) => { res.json({ id: Number(req.params.id) }); })
  .delete((_req, res) => { res.status(204).end(); });

app.get('/users{/:id}', (req, res) => { res.json({ id: req.params.id ?? null }); });
app.get('/files/*splat', (req, res) => { res.json({ segments: req.params.splat }); });

const methodNotAllowed = (allowed: string[]): RequestHandler => (_req, res) => {
  res.set('Allow', allowed.join(', '));
  res.status(405).json({ error: { code: 'METHOD_NOT_ALLOWED' } });
};
app.route('/health').get((_req, res) => { res.json({ status: 'ok' }); }).all(methodNotAllowed(['GET', 'HEAD']));

app.use((req, res) => { res.status(404).json({ error: { code: 'NOT_FOUND', path: req.path } }); });

app.listen(3000, () => console.log('listening on :3000'));
```

```bash
npx tsx src/day16/routing.ts &

curl -s localhost:3000/products/export          # {"export":true}
curl -s localhost:3000/products/42              # {"id":42}
curl -s localhost:3000/products/abc             # 400 {"error":{"code":"BAD_ID",...}}
curl -s localhost:3000/PRODUCTS/42/             # {"id":42}  (case-insensitive, trailing slash tolerated)
curl -s localhost:3000/users                    # {"id":null}
curl -s localhost:3000/users/7                  # {"id":"7"}
curl -s localhost:3000/files/a/b/c              # {"segments":["a","b","c"]}
curl -si -X POST localhost:3000/health | head -n 2   # HTTP/1.1 405 Method Not Allowed + Allow: GET, HEAD
curl -s -o /dev/null -w '%{http_code}\n' -X OPTIONS localhost:3000/products/42   # 404: the final catch-all handled it before Express's automatic OPTIONS answer
curl -s -I localhost:3000/health | head -n 1    # HTTP/1.1 200 OK  (HEAD handled by the GET route)
```

Note `app.param('id', …)` fires for `/products/:id` but not for `/users{/:id}`'s optional `id` when absent, and the number check protects both when present.

## Build (20 min)

**Goal:** give Stockroom's products routes the right shape: a validated `:id`, an optional format suffix, one `route()` chain, a JSON 404 for anything else, and 405 for known paths.

**Steps**

1. In `src/app.ts` (or a new `src/routes/products.ts` that `createApp` calls) register, using `app.route`:
   - `/products{.:format}`: `GET` lists products. `format` may be absent or `json` (returns the JSON array) or `ndjson` (returns the NDJSON stream from Day 10); any other value is a 404 `UNKNOWN_FORMAT`. `POST` creates (on `/products` only: `POST /products.json` must be 404).
   - `/products/:id`: `GET`, `PUT`, `PATCH`, `DELETE`, with an `app.param('id', …)` validating a positive integer and responding `400 BAD_ID`.
   - `/products/:id/stock`: `POST` (the stock adjustment from Day 8).
2. Register the fixed path `/products/low-stock` (returns products with `onHand < 5`) **before** `/products/:id`, and write in `notes/day-016.md` what happens if you swap the order.
3. Add a 405 for every known path using the `methodNotAllowed` helper, with accurate `Allow` lists.
4. Add a final `/*splat` fallback returning a 404 JSON `NOT_FOUND` that includes `req.method` and `req.path`. Verify it does not match `/`: add `app.get('/', …)` returning an index of routes.
5. Write a `routes.http` (or `scripts/routes-check.sh`) with every request below.

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products               # 200
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products.json          # 200
curl -s localhost:3000/products.ndjson | head -n 1                              # one JSON object
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products.csv           # 404
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products.json -H 'Content-Type: application/json' -d '{}'   # 404
curl -s localhost:3000/products/low-stock                                       # list (not a BAD_ID error)
curl -s localhost:3000/products/abc | head -c 80                                # BAD_ID
curl -s -o /dev/null -w '%{http_code}\n' -X PUT localhost:3000/products/1/stock # 405
curl -si -X PUT localhost:3000/products/1/stock | grep -i '^allow'              # Allow: POST
curl -s localhost:3000/definitely/not/here                                      # {"error":{"code":"NOT_FOUND",...}}
curl -s localhost:3000/                                                         # index of routes
```

<details>
<summary>Solution</summary>

`src/routes/products.ts`:

```ts
import { Router, type RequestHandler } from 'express';
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

import { AppError, NotFoundError } from '../lib/errors.js';
import type { ProductInput, ProductStore } from '../product-store.js';
import { parseId, parseProductInput } from '../validation.js';

export const methodNotAllowed = (allowed: string[]): RequestHandler => (_req, res) => {
  res.set('Allow', allowed.join(', '));
  res.status(405).json({ error: { code: 'METHOD_NOT_ALLOWED', message: `Allowed: ${allowed.join(', ')}` } });
};

export function productsRouter(store: ProductStore): Router {
  const router = Router();

  router.param('id', (_req, res, next, value) => {
    if (!/^[1-9]\d*$/.test(value)) {
      res.status(400).json({ error: { code: 'BAD_ID', message: 'id must be a positive integer' } });
      return;
    }
    next();
  });

  router
    .route('/products{.:format}')
    .get(async (req, res) => {
      const format = req.params.format ?? 'json';
      if (format !== 'json' && format !== 'ndjson') throw new AppError(404, 'UNKNOWN_FORMAT', `Unknown format .${format}`);
      if (format === 'json') {
        const q = typeof req.query.q === 'string' ? req.query.q : undefined;
        res.json(store.list(q));
        return;
      }
      res.type('application/x-ndjson');
      await pipeline(Readable.from(store.iterateAll()), async function* (source) {
        for await (const item of source) yield JSON.stringify(item) + '\n';
      }, res);
    })
    .post((req, res) => {
      if (req.params.format !== undefined) throw new AppError(404, 'NOT_FOUND', 'Not found');
      const input = parseProductInput(req.body, { partial: false }) as ProductInput;
      const created = store.create(input);
      res.status(201).location(`/products/${created.id}`).json(created);
    })
    .all(methodNotAllowed(['GET', 'HEAD', 'POST']));

  // fixed path BEFORE '/products/:id'
  router.get('/products/low-stock', (_req, res) => {
    res.json(store.list().filter((p) => p.onHand < 5));
  });

  router
    .route('/products/:id')
    .get((req, res) => {
      const product = store.get(parseId(req.params.id));
      if (!product) throw new NotFoundError('product', req.params.id);
      res.json(product);
    })
    .delete((req, res) => {
      if (!store.remove(parseId(req.params.id))) throw new NotFoundError('product', req.params.id);
      res.status(204).end();
    })
    .all(methodNotAllowed(['GET', 'HEAD', 'PUT', 'PATCH', 'DELETE']));

  router
    .route('/products/:id/stock')
    .post(async (req, res) => {
      const body = req.body as { delta?: unknown } | undefined;
      if (typeof body?.delta !== 'number' || !Number.isInteger(body.delta)) {
        throw new AppError(422, 'VALIDATION_ERROR', 'delta must be an integer');
      }
      const item = store.adjustStock(parseId(req.params.id), body.delta);
      if (!item) throw new NotFoundError('product', req.params.id);
      res.json({ id: item.id, onHand: item.onHand });
    })
    .all(methodNotAllowed(['POST']));

  return router;
}
```

(The `PUT`/`PATCH` handlers follow the same pattern as `delete`; this solution shows the routing structure.) The `.all(methodNotAllowed(...))` at the end of each chain catches every method not handled above, because `route()` handlers run in registration order. HEAD is handled by the GET handler. Note that `.all` also matches `OPTIONS`, so with this helper an `OPTIONS` request gets a 405 (I checked: `OPTIONS /h` returned 405 with `Allow: GET, HEAD`); if you need `OPTIONS` to succeed, register an explicit `.options` handler before `.all`. CORS preflight needs its own middleware anyway (Day 66).

In `createApp`:

```ts
app.use(productsRouter(store));
app.get('/', (_req, res) => { res.json({ routes: ['/products{.json|.ndjson}', '/products/:id', '/products/:id/stock', '/products/low-stock'] }); });
app.use((req, res) => { res.status(404).json({ error: { code: 'NOT_FOUND', message: `No route for ${req.method} ${req.path}` } }); });
```

The fallback is `app.use` without a path, not `app.get('/*splat')`, which would only catch GET requests. Both are valid; `use` also catches every other method, which is what a 404 handler should do.

If you move `/products/low-stock` after `/products/:id`, the `:id` param callback runs first and rejects `low-stock` with `400 BAD_ID`: the specific route is shadowed by the general one.

</details>

## Pitfalls

- **Generic route before a specific one** (`/:id` before `/export`). The specific route is never reached.
- **Using Express 4 syntax in Express 5** (`*`, `/:id?`, `/:id(\\d+)`): the app throws at startup. Fix it; do not downgrade.
- **Expecting `req.params.id` to be a number.** It is a string; `'007' !== 7`.
- **Putting validation only in the handler for an id** that several routes share. Use `app.param` or a shared schema.
- **A catch-all registered too early** (`app.use((req, res) => 404)` before routes): swallows everything after it.
- **`app.get('/*splat')` as a 404 handler**: answers only GET, so other methods fall through to Express's HTML 404.
- **Assuming Express returns 405.** It returns 404 for a known path with a wrong method.
- **Case surprises.** `/Admin` and `/admin` are the same route unless you set `case sensitive routing`; an authorization middleware mounted on `/admin` also matches `/ADMIN`, which is consistent, but checks that compare `req.path` with a string are not.
- **Routing on the query string.** It is not part of the match; `?format=csv` needs a handler branch.
- **Duplicated paths across files** with different methods and no common router: hard to see what exists. Group by resource (Day 19).

## Interview corner

**1. [J] What is the difference between `app.get('/a', fn)` and `app.use('/a', fn)`?**
`get` matches only GET requests for exactly that path. `use` matches every method and every path that starts with `/a`, and removes the prefix from `req.url` while the handler runs, which is why it is used for middleware and mounted routers.
*Follow-up: what does `app.all` do?* Matches every method for exactly that path pattern.

**2. [J] How do you read a path parameter and a query parameter?**
`req.params.id` for `/products/:id`, and `req.query.limit` for `?limit=10`. Both are strings (or arrays/undefined for the query), so I validate and convert them.
*Follow-up: what if the same query key appears twice?* With the default parser the value is an array of strings, so I check the type, or validate with a schema.

**3. [J] A request to `/products/export` returns "invalid id". What happened?**
`/products/:id` is registered before `/products/export`, so Express matched `export` as the id. Register fixed paths before parameterized ones.
*Follow-up: how can you prevent this class of bug?* A contract test that calls each fixed path, route files organized by resource with the fixed routes at the top, or constrain ids by validation so `export` is rejected early.

**4. [M] What changed in Express 5 route paths?**
It uses path-to-regexp 8: wildcards must be named (`/*splat`) and capture an array of segments; optional parts use braces (`/users{/:id}`); regex constraints in parameters (`:id(\\d+)`) and the `?`, `+`, `*` operators inside patterns are gone, and `app.get('*')` throws at registration. The main reason was safety and predictability: the old patterns could backtrack badly.
*Follow-up: how do you restrict `:id` to digits now?* Validate in a param callback or with a schema and answer 400; routing no longer does it.

**5. [M] Does Express return 405 for a known path with the wrong method?**
No. It falls through to the next matching handler and, if none, to the 404 handler. To return 405 with an `Allow` header, I add a catch-all (`route(path).all(methodNotAllowed([...]))`) after the real handlers. Express does answer HEAD through GET routes, and answers OPTIONS with an `Allow` header only when nothing else (including your 404 handler) handles the request first.
*Follow-up: why bother?* Clients and SDKs can tell "wrong URL" from "wrong method", and the API is self-describing.

**6. [M] How does `app.param` work and when would you use it?**
It registers a callback for a route parameter name; Express calls it before any route handler of that router that contains the parameter, once per request for a given value. It is useful for validating or pre-loading by id (for example, loading a product and storing it on `req` or `res.locals`), but pre-loading couples routing to data access, so many teams prefer explicit middleware per route.
*Follow-up: can the callback be async?* In Express 5 a rejected promise or thrown error from it is forwarded to the error handler like other middleware.

**7. [S] Your API has 400 routes and p99 latency is high. Is Express routing the problem?**
Probably not. Express checks routes linearly with a compiled matcher per layer, which takes microseconds for hundreds of routes; I would verify by profiling the request, because middleware, JSON serialization, database time and event-loop blocking dominate. If routing really appears in the profile (very large route tables or many regex-heavy patterns) I'd restructure with mounted routers, which skip whole subtrees by prefix, put hot routes first, or evaluate a framework with a radix-tree router. I'd measure first (Day 103).
*Follow-up: how do mounted routers help?* A router mounted at `/analytics` is only entered when the path starts with `/analytics`, so one prefix check skips all its routes.

**8. [S] How do you keep routes consistent and discoverable in a service owned by several teams?**
One router per resource or module, mounted under a documented prefix; a convention for naming and ordering (fixed before parameterized); route paths defined next to their schemas and exported to an OpenAPI document that is tested against the actual router in CI, so undocumented routes fail the build; shared middleware (auth, validation, error handling) applied at the router level, not per route by hand; and automated checks (a route listing in tests, a lint rule against bare `app.use` handlers that respond). The goal is that the question "which routes exist and who can call them?" has an answer generated from code, not memory.
*Follow-up: how do you list routes in Express?* There is no public API; people inspect `app.router.stack` (Express 5) or maintain an explicit registry. A registry wrapper around route registration is more robust.

## In a real codebase

This repository's routing demonstrates the ordering rule on every page. [src/routes.ts](../../../../src/routes.ts) builds one `Router` and mounts each module with `router.use('/analytics/seba-report', …)` before `router.use('/analytics', …)`, so the more specific prefix is tried first. Inside a module, [src/modules/profiles/profiles.routes.ts](../../../../src/modules/profiles/profiles.routes.ts) registers `/search` first, then `/:profileId/bonds`, then `/:profileId`, so the literal `search` is never captured as a profile id and the longer pattern is tried before the shorter one. [src/modules/analytics/analytics.routes.ts](../../../../src/modules/analytics/analytics.routes.ts) goes furthest: next to the broker routes a comment says "Fixed paths are registered before any `/brokers/:brokerCode`", and the code registers `/brokers/meta`, `/brokers/overview`, `/brokers/ranking/export` and then `/brokers/ranking` before the final `/brokers/:brokerCode`, with the longer `…/export` paths ahead of their prefixes. All routes use Express 5 syntax with plain named parameters and no regex constraints, so validation of those parameters happens in the controllers with Zod (`parseWithSchema` in `src/lib/validate.ts`). The service does not generate 405 responses; an unknown method on a known path falls to the `notFound` middleware in `src/app.ts`, exactly the behavior described above.

## Further reading

- Express documentation, Routing: https://expressjs.com/en/guide/routing.html
- Express 5 migration guide, "Path route matching syntax": https://expressjs.com/en/guide/migrating-5.html#path-syntax
- path-to-regexp (the matcher Express 5 uses): https://github.com/pillarjs/path-to-regexp
