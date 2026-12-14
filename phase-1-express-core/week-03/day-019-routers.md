# Day 19: `express.Router`

**Day 19 · Phase 1: Express core · Week 3 · Level: Junior**

## Goal

By the end of today you can:

- split an Express app into routers, mount them under prefixes, and say what `req.baseUrl`, `req.path` and `req.url` are inside each;
- explain `mergeParams`, and use nested routers for resources like `/products/:productId/movements`;
- organize route files by feature, with each module exporting one router.

## Recall (10 min)

1. (Yesterday) What does `res.send(404)` do in Express 5, and what should you write instead?
2. (Two days ago) What does `req.ip` return behind a load balancer when `trust proxy` is not set?
3. (Three days ago) Why does `/products/export` need to be registered before `/products/:id`?

<details>
<summary>Answers</summary>

1. It sends the number as a JSON body (`404`) with status 200, silently. Use `res.status(404).json(...)` or `res.sendStatus(404)`.
2. The load balancer's address, the same for every client, so per-IP limits and logs are wrong.
3. Routes are tried in registration order; otherwise `:id` captures `export`.

</details>

## Concept (25 min)

### A router is a mini-application

`express.Router()` creates an isolated bundle of **middleware and routes**, with the same `get`/`post`/`use`/`route`/`param` methods as `app`. It does nothing on its own. You **mount** it on an app (or another router) at a path, and requests whose path starts with that prefix enter it:

```ts
import express, { Router } from 'express';

const products = Router();
products.get('/', listProducts);        // GET /products
products.get('/:id', getProduct);       // GET /products/7

const app = express();
app.use('/products', products);         // everything under /products goes to the router
```

Inside the router the paths are written **relative to the mount point**. That is the point: `products.routes.ts` does not know it lives under `/products` or `/api/v1/products`; the code that mounts it decides. You can mount the same router in two places (for example `/v1` and `/v2`).

### What happens to the URL

When a request enters a mounted router, Express **strips the mount prefix** from `req.url` while the router runs, and records the stripped part in `req.baseUrl`. Verified on Express 5.2.1 with `app.use('/a/:productId/movements', router)` and the request `GET /a/7/movements?x=1`:

```text
req.originalUrl   /a/7/movements?x=1      (unchanged, always the full original)
req.baseUrl       /a/7/movements          (the matched mount path, with the parameter filled in)
req.url           /?x=1                   (relative to the router)
req.path          /                       (req.url without the query)
```

Rule: **match on `req.path`, log and build links from `req.originalUrl`**. The prefix is restored after the router finishes, so later middleware sees the full URL again.

### Router-level middleware

```ts
const products = Router();
products.use(requireAuth);              // runs only for requests that enter this router
products.get('/', listProducts);
```

A middleware registered with `router.use` runs for requests *entering that router*, in order with its routes. In my test, a router that set a header in `router.use` added it for `/a/7/movements` but not for an unrelated app-level route, so one router's middleware never leaks into another's. This is how you apply authentication to the admin routes and not to the public ones (Day 20, and the "In a real codebase" section).

### Fall-through

If no route in the router handles the request, control **returns to the parent** and continues with whatever is registered after the mount point. That is why a final `app.use(notFound)` after all mounts catches everything unhandled. A router can also leave deliberately with `next('router')` (Day 20).

### `mergeParams`: parameters in the mount path

A router mounted at a path with a parameter, such as `/products/:productId/movements`, does **not** receive that parameter by default: its `req.params` contains only the parameters of its own routes. I verified it:

```text
app.use('/a/:productId/movements', Router({}))
  GET /a/7/movements          → req.params = {}
  GET /a/7/movements/5        → req.params = { movementId: '5' }

app.use('/b/:productId/movements', Router({ mergeParams: true }))
  GET /b/7/movements          → req.params = { productId: '7' }
  GET /b/7/movements/5        → req.params = { productId: '7', movementId: '5' }
```

So a nested router that needs the parent's parameter must be created with `Router({ mergeParams: true })`. (The default is `false`; `mergeParams` is a router option, not an app setting.) The mount-path parameter is parsed, decoded and validated like any other: validate it in the nested router (`router.param('productId', …)` also works there once params are merged).

Other router options: `caseSensitive` and `strict` (the same meaning as the app settings of Day 16, per router).

### Nested routers and resource design

Nesting expresses ownership in the URL:

```text
/products                         the collection
/products/:productId              one product
/products/:productId/movements    movements belonging to that product
```

Keep nesting **shallow**: one level (`/products/:id/movements`) is natural; `/a/:id/b/:id/c/:id/d` becomes hard to use and to route. If a resource has its own identity, expose it at the top level too (`GET /movements/:id`).

### Structuring a codebase with routers

The common layout, which the lab and the course's codebase both use: one folder per feature, each with a router file that exports a `Router`, and one place that mounts them:

```text
src/
  app.ts                       createApp(): global middleware, mounts, notFound, errorHandler
  routes.ts                    mounts every feature router under a prefix
  modules/
    products/products.routes.ts
    movements/movements.routes.ts
    orders/orders.routes.ts
```

```ts
// src/modules/products/products.routes.ts
import { Router } from 'express';

export function productsRouter(deps: ProductsDeps): Router {
  const router = Router();
  router.get('/', (req, res) => { /* … */ });
  router.get('/:id', (req, res) => { /* … */ });
  return router;
}
```

```ts
// src/routes.ts
export function createRoutes(deps: Deps): Router {
  const router = Router();
  router.use('/products', productsRouter(deps));
  router.use('/products/:productId/movements', movementsRouter(deps));
  router.use('/orders', ordersRouter(deps));
  return router;
}
```

Two styles for exporting a router: a **constant** (`export const productsRouter = Router()`, simple, used by the repository) or a **factory** (`productsRouter(deps)`, lets you inject dependencies, used in the lab). Both are fine; pick one per project.

Mount **specific prefixes first** (`/analytics/seba-report` before `/analytics`) for the same reason as routes.

### Routers vs `app.use` sub-apps

You can also mount a whole second `express()` application (a *sub-app*) with `app.use('/admin', adminApp)`. A sub-app has its own settings (`views`, `query parser`, `trust proxy` inheritance rules) and `app.on('mount')`; a router has none of that and is lighter. Use routers for structure, sub-apps only when a part of the system needs different settings.

### Express 4 vs 5

Router behavior is largely unchanged between 4 and 5. What differs is the path syntax inside routers (Day 16), and that async handlers and middleware in a router get their rejections forwarded to the error handler in Express 5. In Express 4 you needed a wrapper for each router's handlers.

## Code

`src/day19/routers.ts`:

```ts
import express, { Router } from 'express';

interface Movement { id: number; delta: number; reason: string }
const movements = new Map<number, Movement[]>([[7, [{ id: 1, delta: 10, reason: 'receipt' }]]]);

// nested router: needs the product id from the mount path
const movementsRouter = Router({ mergeParams: true });

movementsRouter.param('productId', (_req, res, next, value) => {
  if (!/^[1-9]\d*$/.test(value)) {
    res.status(400).json({ error: { code: 'BAD_ID', message: 'productId must be a positive integer' } });
    return;
  }
  next();
});

movementsRouter.get('/', (req, res) => {
  res.json(movements.get(Number(req.params.productId)) ?? []);
});

movementsRouter.get('/:movementId', (req, res) => {
  const found = (movements.get(Number(req.params.productId)) ?? []).find((m) => m.id === Number(req.params.movementId));
  if (!found) {
    res.status(404).json({ error: { code: 'MOVEMENT_NOT_FOUND' } });
    return;
  }
  res.json(found);
});

const productsRouter = Router();
productsRouter.get('/', (_req, res) => { res.json([{ id: 7, sku: 'BOLT-1' }]); });
productsRouter.get('/:id', (req, res) => { res.json({ id: Number(req.params.id) }); });

const v1 = Router();
v1.use('/products', productsRouter);
v1.use('/products/:productId/movements', movementsRouter);

const app = express();
app.use('/v1', v1);
app.use((req, res) => { res.status(404).json({ error: { code: 'NOT_FOUND', path: req.originalUrl } }); });

app.listen(3000, () => console.log('listening on :3000'));
```

```bash
npx tsx src/day19/routers.ts &
curl -s localhost:3000/v1/products                    # [{"id":7,"sku":"BOLT-1"}]
curl -s localhost:3000/v1/products/7                  # {"id":7}
curl -s localhost:3000/v1/products/7/movements        # [{"id":1,"delta":10,"reason":"receipt"}]
curl -s localhost:3000/v1/products/7/movements/1      # {"id":1,...}
curl -s localhost:3000/v1/products/x/movements        # 400 BAD_ID
curl -s localhost:3000/v1/products/7/movements/9      # 404 MOVEMENT_NOT_FOUND
curl -s localhost:3000/v2/products                    # 404 NOT_FOUND (falls through to the app-level handler)
```

Note that `/v1/products/7/movements` is matched by the `/products` router first (prefix `/products`), which has no route for `/7/movements`; control falls through, and the next mount (`/products/:productId/movements`) takes it. The fall-through is what makes the order of `use` calls work for overlapping prefixes.

## Build (20 min)

**Goal:** restructure the lab into feature routers, and add the nested movements resource.

**Steps**

1. Create `src/modules/products/products.routes.ts` exporting `productsRouter(deps)`, and move the product routes (list, get, create, update, delete, csv/ndjson formats from Day 16) into it. Create `src/modules/movements/movements.routes.ts` exporting `movementsRouter(deps)` created with `{ mergeParams: true }`.
2. Create `src/routes.ts` with `createRoutes(deps)` mounting both, and have `createApp` mount the result at the root for now (Day 34 introduces `/v1`). The fixed route `/products/low-stock` must still work.
3. Extend `ProductStore` with movements: a `Movement` is `{ id, productId, delta, reason, createdAt }` where `reason` is `'receipt' | 'adjustment'`. `store.addMovement(productId, delta, reason)` validates `delta` (a non-zero integer), applies it with `adjustStock` (which throws `InsufficientStockError` if `onHand` would go below zero) and records the movement; `store.listMovements(productId)` returns newest first. IDs are global and increasing.
4. Routes in the movements router: `GET /` (list, optional `?limit=`), `POST /` (create: 201 + `Location: /products/<productId>/movements/<id>` + movement; 404 if the product does not exist; 409 `INSUFFICIENT_STOCK` when stock would go negative; 422 on invalid body), `GET /:movementId` (one movement; 404 if it belongs to another product). Movements are append-only: no `PUT`, `PATCH` or `DELETE` (answer 405 with `Allow: GET, HEAD, POST` on the collection).
5. Remove the Day 8 `POST /products/:id/stock` route, now replaced by movements. Keep the long-poll `wait-change` route working.
6. Record in `notes/day-019.md` what `req.baseUrl`, `req.path` and `req.originalUrl` are inside the movements router for `GET /products/7/movements/3?x=1`, taken from a debug log line.

**Acceptance criteria**

```bash
curl -s -X POST localhost:3000/products/1/movements -H 'Content-Type: application/json' -d '{"delta":25,"reason":"receipt"}' -i | grep -i -E '^(HTTP|location)'
# HTTP/1.1 201 Created
# Location: /products/1/movements/1

curl -s localhost:3000/products/1/movements | jq '.[0]'                          # the movement, newest first
curl -s localhost:3000/products/1 | jq .onHand                                    # 25
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products/1/movements -H 'Content-Type: application/json' -d '{"delta":-1000,"reason":"adjustment"}'   # 409
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products/999/movements -H 'Content-Type: application/json' -d '{"delta":1,"reason":"receipt"}'      # 404
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products/1/movements -H 'Content-Type: application/json' -d '{"delta":0,"reason":"receipt"}'        # 422
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE localhost:3000/products/1/movements/1   # 405
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products/1/movements/999           # 404
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products/abc/movements              # 400
curl -s localhost:3000/products/low-stock | jq length                                        # still works
```

<details>
<summary>Solution</summary>

`src/modules/movements/movements.routes.ts`:

```ts
import { Router } from 'express';

import { AppError, NotFoundError, ValidationError } from '../../lib/errors.js';
import { InsufficientStockError, type ProductStore } from '../../product-store.js';
import { parseId } from '../../validation.js';
import { methodNotAllowed } from '../products/products.routes.js';

const REASONS = ['receipt', 'adjustment'] as const;
type Reason = (typeof REASONS)[number];

export function movementsRouter({ store }: { store: ProductStore }): Router {
  const router = Router({ mergeParams: true });

  router.param('productId', (_req, res, next, value) => {
    if (!/^[1-9]\d*$/.test(value)) {
      res.status(400).json({ error: { code: 'BAD_ID', message: 'productId must be a positive integer' } });
      return;
    }
    next();
  });

  router
    .route('/')
    .get((req, res) => {
      const productId = parseId(req.params.productId);
      if (!store.get(productId)) throw new NotFoundError('product', productId);
      res.json(store.listMovements(productId));
    })
    .post((req, res) => {
      const productId = parseId(req.params.productId);
      if (!store.get(productId)) throw new NotFoundError('product', productId);

      const body = req.body as { delta?: unknown; reason?: unknown } | undefined;
      const details: { field: string; message: string }[] = [];
      if (typeof body?.delta !== 'number' || !Number.isInteger(body.delta) || body.delta === 0) {
        details.push({ field: 'delta', message: 'must be a non-zero integer' });
      }
      if (!REASONS.includes(body?.reason as Reason)) {
        details.push({ field: 'reason', message: `must be one of ${REASONS.join(', ')}` });
      }
      if (details.length > 0) throw new ValidationError(details);

      try {
        const movement = store.addMovement(productId, body!.delta as number, body!.reason as Reason);
        res.status(201).location(`/products/${productId}/movements/${movement.id}`).json(movement);
      } catch (err) {
        if (err instanceof InsufficientStockError) {
          throw new AppError(409, 'INSUFFICIENT_STOCK', err.message);
        }
        throw err;
      }
    })
    .all(methodNotAllowed(['GET', 'HEAD', 'POST']));

  router.get('/:movementId', (req, res) => {
    const productId = parseId(req.params.productId);
    const movement = store.listMovements(productId).find((m) => m.id === parseId(req.params.movementId));
    if (!movement) throw new NotFoundError('movement', req.params.movementId);
    res.json(movement);
  });

  return router;
}
```

`ProductStore` additions:

```ts
export interface Movement {
  id: number;
  productId: number;
  delta: number;
  reason: 'receipt' | 'adjustment';
  createdAt: string;
}

private readonly movements: Movement[] = [];
private nextMovementId = 1;

addMovement(productId: number, delta: number, reason: Movement['reason']): Movement {
  this.adjustStock(productId, delta); // throws InsufficientStockError; emits 'stock-changed'
  const movement: Movement = { id: this.nextMovementId++, productId, delta, reason, createdAt: new Date().toISOString() };
  this.movements.push(movement);
  return movement;
}

listMovements(productId: number): Movement[] {
  return this.movements.filter((m) => m.productId === productId).reverse();
}
```

Design notes: the stock change and the movement record are two steps on in-memory data in one synchronous block, so they cannot interleave. Once these live in a database, that pair **must** be one transaction (Day 40), because `onHand` and the ledger have to agree. Movements are *facts that happened*; an error is corrected by a new, opposite movement, never by editing history, which is why there is no `PUT`/`DELETE`.

`src/routes.ts`:

```ts
export function createRoutes(deps: { store: ProductStore }): Router {
  const router = Router();
  router.use('/products/:productId/movements', movementsRouter(deps));
  router.use('/products', productsRouter(deps));
  return router;
}
```

Here the longer prefix is mounted first. If `/products` came first, its `/:id` route would not match `/1/movements` (a param does not cross `/`), so either order works, but putting the more specific mount first is the habit to keep.

</details>

## Pitfalls

- **Forgetting `mergeParams: true`** on a nested router. `req.params.productId` is `undefined` and the code fails far from the cause.
- **Matching on `req.url` or `req.originalUrl` inside a router** and getting prefix-related surprises. Use `req.path` inside, `originalUrl` for logs.
- **Mounting a router before the middleware it depends on** (`app.use('/api', router)` before `app.use(express.json())`): the body is `undefined` in the router.
- **A router-level `next()` that never fires and no response.** The request hangs.
- **Registering the same path in two routers** with different behavior. The first mounted wins and the second is dead code.
- **Deep nesting.** URLs and route code become unmanageable; expose independent resources at the top level.
- **Putting business logic in route files.** Routers wire paths to controllers only (Day 32).
- **Exporting a shared router constant and mounting it twice with different dependencies.** State leaks between mounts; use a factory.
- **Circular imports between route files** (a module imports another module's router to mount it). Mount all routers from one place (`routes.ts`).
- **Mounting authentication on `app.use('/api', auth)` after a router that serves `/api/admin`.** Order decides which routes are protected.

## Interview corner

**1. [J] What is `express.Router` and why use it?**
A mini-app that groups related routes and middleware, mounted on an app or another router under a path prefix. It keeps route files small and feature-focused, lets you apply middleware to part of the API, and makes the mount path (`/v1`, `/admin`) a decision of the mounting code, not of each route.
*Follow-up: how is it different from `app`?* It only handles routing and middleware; it has no `listen` and no application settings, and does nothing until mounted.

**2. [J] A request `GET /api/products/7` enters a router mounted at `/api/products`. What are `req.baseUrl`, `req.path` and `req.originalUrl` inside it?**
`baseUrl` is `/api/products`, `path` is `/7`, and `originalUrl` is `/api/products/7` (plus the query if any). The router sees the URL relative to its mount point; `originalUrl` never changes.
*Follow-up: which do you use for logging?* `originalUrl`, so the prefix is not lost.

**3. [M] What does `mergeParams` do, and when is it needed?**
A router mounted at a path containing parameters (`/products/:productId/movements`) receives only its own route params by default. `Router({ mergeParams: true })` merges the parent's params into `req.params`, so nested handlers can read `productId`. It is needed for any nested resource whose parent id is in the mount path.
*Follow-up: where do you validate the parent id?* In the nested router with `router.param('productId', …)` or a schema at the controller, since it arrives as an unvalidated string like any other param.

**4. [M] How do routers and middleware order interact? Give an example of a security bug caused by it.**
Express processes layers in registration order. If `app.use('/api', authMiddleware)` is registered *after* a router mounted at `/api/admin`, admin requests are handled before authentication runs and are unprotected. Also, router-level middleware only protects routes registered after it inside that router. I mount authentication before the routers it should guard, and I test that unauthenticated calls to each protected prefix return 401.
*Follow-up: how can you make it hard to get wrong?* Mount protected routers through one function that applies the guard (`protectedRoutes.use(auth, router)`), and write tests that enumerate routes and assert the expected status without credentials.

**5. [M] What happens when no route in a mounted router matches?**
Control returns to the parent stack and continues with whatever was registered after the mount, normally a final not-found middleware. A router can also deliberately skip the rest of itself with `next('router')`.
*Follow-up: why does that matter for overlapping prefixes?* It allows several routers on overlapping prefixes (`/products` and `/products/:id/movements`); the first one that actually handles the request wins, so the request flows through them in order.

**6. [S] How would you structure the routing layer of a service with 15 feature modules and several teams?**
One folder per feature with a router factory that receives its dependencies, a single `routes.ts` that mounts every module (so the full API surface is visible in one file), shallow nested resources, versioned prefixes mounted once (`/v1`), shared middleware applied at mount time, and a rule that route files only map paths to controllers. Ownership is per module; cross-module imports go through public entry points (Day 116). CI checks list the mounted routes against the OpenAPI document so an undocumented route fails the build.
*Follow-up: how do you handle breaking changes?* Introduce `/v2` routers alongside `/v1` that reuse the same services, deprecate `/v1` with headers and metrics, and remove it when its traffic reaches zero (Day 127).

**7. [S] When would you mount a sub-application instead of a router?**
When a section needs different application-level settings (its own `query parser`, `trust proxy` policy, `json` options, view engine or error handling), or when it is a separately owned app that is developed and tested standalone and composed into a host. Otherwise routers are lighter and preferable. If a part of the system needs isolation beyond settings (different scaling, lifecycle, or failure domain), a sub-app is not enough: that is a separate process or service.
*Follow-up: what does mounting an `express()` app change in `req`/`res`?* `req.app` and `res.app` refer to the sub-app inside it, settings are looked up on it first, and `req.baseUrl` reflects the mount path.

## In a real codebase

The codebase uses exactly the layout above. [src/routes.ts](../../../../src/routes.ts) creates one `Router` and mounts every feature under a prefix: `router.use('/analytics/seba-report', sebaReportRouter)` comes *before* `router.use('/analytics', analyticsRouter)` because the longer prefix must be tried first. Each module exports a router constant, for example `profilesRouter` in [src/modules/profiles/profiles.routes.ts](../../../../src/modules/profiles/profiles.routes.ts), which declares `/search`, then `/:profileId/bonds`, then `/:profileId`. [src/app.ts](../../../../src/app.ts) mounts `app.use('/api/admin', adminRouter)` and `app.use('/api/diagnostics', diagnosticsKey, diagnosticsRouter)` before `app.use('/api', auth, router)`: middleware ahead of a router (`diagnosticsKey`, `auth`) protects only what is mounted behind it, so the order of these lines is the access policy. The admin router is mounted without `auth` ahead of the gateway-protected `/api` routes, with a comment stating that this is intentional for now: a reminder that "which routers sit before which guard" is a security decision, and exactly the kind you should test with a request lacking credentials. Notice also that there are no nested `mergeParams` routers in this codebase: its resources are flat (`/managers/:managerId`, `/funds/:regNum`), the shallow-URL style recommended above.

## Further reading

- Express documentation, Routing, "express.Router": https://expressjs.com/en/guide/routing.html#express-router
- Express 5 API reference, `Router`: https://expressjs.com/en/5x/api.html#router
- Express documentation, "Using middleware": https://expressjs.com/en/guide/using-middleware.html
