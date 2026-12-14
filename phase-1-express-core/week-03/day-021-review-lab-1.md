# Day 21: Review and Lab 1 (Week 3)

**Day 21 · Phase 1: Express core · Week 3 · Level: Junior**

Today you consolidate Days 15–20 and finish **Lab 1**: Stockroom as an Express 5 skeleton with in-memory products and movements.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Draw the middleware pipeline of your app on paper (see "Explain out loud"), then compare with `createApp` |
| 5–20 | The 15-question quiz |
| 20–45 | Lab 1 checkpoint: run the checker, fix failures |
| 45–55 | Re-read your three weakest answers; correct them |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- explain, with a diagram, how a request flows through an Express application's layers;
- show a working Express 5 + TypeScript app with feature routers, an app/server split, correct status codes and a nested resource;
- translate each hand-written piece of Lab 0 into its Express equivalent.

## Explain these out loud (60–90 seconds each)

1. What Express is, and why `app` is just a function you can pass to `http.createServer` (Day 15).
2. Pattern syntax in Express 5, and how to translate `*`, `/:id?` and `/:id(\\d+)` from Express 4 (Day 16).
3. What `req.query` contains and why it is a getter; what `trust proxy` changes for `req.ip` (Day 17).
4. How you respond exactly once, and what each of the three failures looks like: no response, two responses, wrong status (Day 18).
5. What `mergeParams` is for, and how `req.baseUrl`, `req.path` and `req.originalUrl` relate (Day 19).
6. Draw the pipeline of your own app and trace `GET /products/7`, then `POST /products` with invalid JSON, then `GET /nope` through it, naming each function that runs (Day 20).

## Quiz (15 questions)

**1. [J]** What is the difference between `app.use('/a', fn)` and `app.get('/a', fn)`?

<details><summary>Answer</summary>

`use` matches every method and any path starting with `/a`, and strips the prefix while `fn` runs; `get` matches only GET (and HEAD) and exactly the path pattern `/a`. `use` is for middleware and mounted routers, `get` for endpoints.

</details>

**2. [J]** What does a middleware have to do besides running its own code?

<details><summary>Answer</summary>

Either end the request by sending a response, or call `next()` (or `next(err)`) to pass control on. If it does neither, the request hangs.

</details>

**3. [J]** What are `req.params.id`'s type and decoding behavior for `/products/a%20b`?

<details><summary>Answer</summary>

Always a `string`, already URL-decoded (`'a b'`). A malformed escape such as `%E0%A4%A` is rejected by Express with a 400 before your handler runs.

</details>

**4. [J]** Which status and headers does a successful `POST /products` return in your API?

<details><summary>Answer</summary>

`201 Created`, a `Location: /products/<id>` header and the created product in the body.

</details>

**5. [J]** What is `req.body` in Express 5 when no body parser ran?

<details><summary>Answer</summary>

`undefined`. (Express 4 had `{}` after `express.json()` even without a body.)

</details>

**6. [M]** Why is `app.get('*', handler)` an error in Express 5, and what replaces it?

<details><summary>Answer</summary>

Express 5 uses path-to-regexp 8, where wildcards must be named. Use `app.get('/*splat', handler)` (one or more segments; does not match `/`) or `'/{*splat}'` to include the root.

</details>

**7. [M]** `/products/export` returns "invalid id". What is wrong and how do you fix it?

<details><summary>Answer</summary>

`/products/:id` is registered before `/products/export`, so `export` is captured as the id. Register fixed paths before parameterized ones (and keep a test for each fixed path).

</details>

**8. [M]** What does `Router({ mergeParams: true })` change?

<details><summary>Answer</summary>

The router sees the parameters from its mount path (for `/products/:productId/movements`, `req.params.productId`) merged with its own route parameters. Without it only its own parameters are visible.

</details>

**9. [M]** `res.json(200, { a: 1 })` in an Express 5 handler: what is sent?

<details><summary>Answer</summary>

Status 200 and the body `200` (the first argument serialized as JSON); the object is ignored. The old two-argument signature was removed, and nothing throws. Use `res.status(200).json({ a: 1 })`.

</details>

**10. [M]** What are the differences between `next()`, `next('route')` and `next('router')`?

<details><summary>Answer</summary>

`next()` continues to the next matching layer; `next('route')` skips the remaining handlers of the current route and continues with the next matching route; `next('router')` leaves the current router and continues in its parent after the mount point. `next(err)` jumps to error-handling middleware.

</details>

**11. [M]** Behind a single load balancer, `req.ip` is the same address for all users. What do you change, and what must also be true of the network?

<details><summary>Answer</summary>

Set `trust proxy` to `1` (one hop) or to the balancer's address range, so Express derives the client from `X-Forwarded-For`. The balancer must overwrite or append the header (not pass a client-supplied value through), and the service must not be reachable except through it.

</details>

**12. [M]** Why does `res.status(204).json({ ok: true })` appear to work, and why should you not write it?

<details><summary>Answer</summary>

Node drops the payload of a 204, so the client gets an empty body. It hides the intent and the dropped body is a bug waiting to happen; write `res.status(204).end()`.

</details>

**13. [S]** You add authentication with `app.use('/api', auth)` but unauthenticated requests still reach `/api/admin/stats`. List the likely causes.

<details><summary>Answer</summary>

The admin router is mounted before the `auth` line (order is behavior); the admin path is also reachable under another mount (`/admin` without the `/api` prefix); a more specific earlier route responds first; `auth` calls `next()` on failure instead of responding; or `auth` is registered after an `app.use('/api', router)` that already contains the route. Fix by mounting guards first, applying them through one function, and testing unauthenticated access to every protected prefix.

</details>

**14. [S]** Express routing is linear. At what point does that matter, and what do you do about it?

<details><summary>Answer</summary>

Almost never: matching a few hundred routes costs microseconds, much less than I/O or JSON serialization. If a profile shows routing in the hot path (very large tables or regex-heavy patterns), mount routers by prefix so entire subtrees are skipped with one check, put hot routes first, simplify patterns, or use a framework with a radix-tree router. Always measure first.

</details>

**15. [S]** How do you make sure no handler in a growing codebase can respond twice or leave a request hanging?

<details><summary>Answer</summary>

Make the response path structural: handlers return data or throw, and one layer sends; one error middleware sends errors; lint floating promises; per-route tests that assert exactly one response including error paths; a request timeout middleware as a safety net that logs the route when it fires; and a `headersSent` guard in the error handler.

</details>

## Lab 1 checkpoint: the Express skeleton

Reference: [lab/checkpoints.md, W3](../../lab/checkpoints.md#w3--day-21-lab-1-express-skeleton).

**State.**

- Express 5; `createApp(deps)` in `src/app.ts`; `listen`, config, signals and graceful shutdown only in `src/server.ts`.
- Feature routers: `products` (list with `q`/`limit`, `.json`/`.ndjson`/`.csv` formats, get, create, put, patch, delete, `low-stock`) and `movements` (nested, `mergeParams`, append-only).
- `requestTiming` (header + log line), `requestTimeout`, an admin router with a key guard that is disabled when no key is configured.
- A JSON 404 for anything unmatched; 405 with `Allow` for known paths.
- `trust proxy` from `TRUST_PROXY`; no `X-Powered-By`.
- Error **bodies** are still whatever Express produces for thrown errors (an HTML page, with the status taken from `err.statusCode`); the JSON error handler arrives on Days 24–25. The checker below therefore checks status codes only for error cases.

Expected additions to the file tree:

```text
src/
  app.ts   server.ts   config.ts   product-store.ts   validation.ts
  routes.ts
  modules/products/products.routes.ts
  modules/movements/movements.routes.ts
  modules/admin/admin.routes.ts
  middlewares/request-timing.ts  request-timeout.ts
  raw/                      (the Lab 0 implementation, kept for comparison)
```

**Run the checker** against the running server (`npm run dev`):

`scripts/lab1-check.mjs`:

```js
const base = process.env.BASE_URL ?? 'http://localhost:3000';
const results = [];
const json = (method, body) => ({ method, headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });

async function check(name, fn) {
  try { await fn(); results.push([true, name]); } catch (e) { results.push([false, `${name}: ${e.message}`]); }
}
const eq = (a, b, what) => { if (a !== b) throw new Error(`${what}: expected ${b}, got ${a}`); };

const sku = `LAB1-${Date.now()}`;
let id;

await check('POST /products → 201 + Location', async () => {
  const r = await fetch(`${base}/products`, json('POST', { sku, name: 'Lab one', priceMinor: 100 }));
  eq(r.status, 201, 'status');
  const p = await r.json();
  id = p.id;
  eq(r.headers.get('location'), `/products/${id}`, 'Location');
});
await check('GET /products/:id → 200 with ETag', async () => {
  const r = await fetch(`${base}/products/${id}`);
  eq(r.status, 200, 'status');
  eq(r.headers.has('etag'), true, 'etag');
  eq(r.headers.has('x-powered-by'), false, 'x-powered-by');
});
await check('X-Response-Time header present', async () => {
  eq((await fetch(`${base}/health`)).headers.has('x-response-time'), true, 'header');
});
await check('?limit=1 returns one product; bad limit is 400', async () => {
  eq((await (await fetch(`${base}/products?limit=1`)).json()).length, 1, 'length');
  eq((await fetch(`${base}/products?limit=abc`)).status, 400, 'bad limit');
});
await check('formats: .ndjson 200, .csv 200, .xml 404', async () => {
  eq((await fetch(`${base}/products.ndjson`)).status, 200, 'ndjson');
  eq((await fetch(`${base}/products.csv`)).status, 200, 'csv');
  eq((await fetch(`${base}/products.xml`)).status, 404, 'xml');
});
await check('fixed path /products/low-stock is not captured by :id', async () => {
  eq((await fetch(`${base}/products/low-stock`)).status, 200, 'status');
});
await check('movements: add 10, read back, over-withdraw is 409', async () => {
  const add = await fetch(`${base}/products/${id}/movements`, json('POST', { delta: 10, reason: 'receipt' }));
  eq(add.status, 201, 'create');
  eq(add.headers.get('location')?.startsWith(`/products/${id}/movements/`), true, 'Location');
  eq((await (await fetch(`${base}/products/${id}`)).json()).onHand, 10, 'onHand');
  eq((await fetch(`${base}/products/${id}/movements`, json('POST', { delta: -11, reason: 'adjustment' }))).status, 409, 'overdraw');
  eq((await fetch(`${base}/products/${id}/movements`, json('POST', { delta: 0, reason: 'receipt' }))).status, 422, 'zero delta');
  eq((await fetch(`${base}/products/${id}/movements`, { method: 'DELETE' })).status, 405, 'delete collection');
  eq((await fetch(`${base}/products/999999/movements`)).status, 404, 'unknown product');
  eq((await fetch(`${base}/products/abc/movements`)).status, 400, 'bad product id');
});
await check('PATCH 200, DELETE 204 then 404', async () => {
  eq((await fetch(`${base}/products/${id}`, json('PATCH', { priceMinor: 150 }))).status, 200, 'patch');
  eq((await fetch(`${base}/products/${id}`, { method: 'DELETE' })).status, 204, 'delete');
  eq((await fetch(`${base}/products/${id}`, { method: 'DELETE' })).status, 404, 'delete again');
});
await check('unknown path is 404, wrong method on a known path is 405 with Allow', async () => {
  eq((await fetch(`${base}/anything/else`)).status, 404, 'unknown');
  const r = await fetch(`${base}/products`, { method: 'PUT' });
  eq(r.status, 405, 'status');
  eq(/POST/.test(r.headers.get('allow') ?? ''), true, 'allow');
});
await check('/admin is 404 (disabled) or 401 (no key)', async () => {
  const s = (await fetch(`${base}/admin/stats`)).status;
  eq([401, 404].includes(s), true, `status ${s}`);
});

for (const [ok, name] of results) console.log(`${ok ? 'PASS' : 'FAIL'}  ${name}`);
const failed = results.filter(([ok]) => !ok).length;
console.log(`\n${results.length - failed}/${results.length} checks passed`);
process.exit(failed === 0 ? 0 : 1);
```

```bash
node scripts/lab1-check.mjs
# 10/10 checks passed
```

**Manual checks.**

```bash
npm run typecheck && npm run build                        # both exit 0
node dist/server.js &                                      # the compiled app also works
npx tsx -e "import('./src/app.ts').then(() => console.log('imported without listening'))"
kill -TERM <pid>                                           # Ctrl+C on Windows; exit code 0 and the log shows the shutdown
```

Commit: `git add . && git commit -m "day-021: lab 1 complete"`.

**If a check fails**, the most common causes are: a route registered in the wrong order (`low-stock` or `.csv` swallowed by `/:id`), forgetting `mergeParams`, a missing `return` after a response, and `express.json()` mounted after the routers.

## Self-assessment

- [ ] I can draw the middleware pipeline of my app and trace three different requests through it.
- [ ] I can write Express 5 path patterns for optional segments and wildcards and translate Express 4 ones.
- [ ] I know which `req`/`res` calls changed in Express 5 and which of them fail silently.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] `node scripts/lab1-check.mjs` passes 10/10, and the app builds and runs from `dist/`.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Day 22: Built-in middleware](../week-04/day-022-built-in-middleware.md).
