# Day 35: Review, Lab 3 and the junior mock interview

**Day 35 · Phase 1: Express core · Week 5 · Level: Junior to Mid**

This closes Phase 1. Today you consolidate Days 29–34, finish **Lab 3** (layers, validation, config and an OpenAPI contract) and sit the **junior mock interview** that covers all of Express core.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–15 | The 15-question quiz |
| 15–40 | Lab 3 checkpoint: run the checker and the manual checks |
| 40–55 | Mock interview (below), ideally with another person; otherwise record and replay |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- show an Express 5 + TypeScript API with a layered structure, Zod validation, validated configuration, optimistic concurrency, idempotent order creation, pagination and an OpenAPI document;
- answer junior-level Express and API-design questions fluently, and explain the reasons behind each design choice;
- list what you will replace with a database in Phase 2 and why.

## Explain these out loud (60–90 seconds each)

1. REST resource design for orders: URLs, methods, status codes and error codes (Day 29).
2. Offset versus cursor pagination, with the failure of offset under concurrent writes (Day 30).
3. Why `z.coerce.boolean()` and `z.coerce.number()` are dangerous, and what `strict()` buys you (Day 31).
4. The four layers, the dependency rule, and one thing that must never appear in a service (Day 32).
5. Fail-fast configuration and secret handling (Day 33).
6. The lost-update problem and how `ETag` + `If-Match` solves it; how an idempotency key makes a POST retryable (Day 34).

## Quiz (15 questions)

**1. [J]** Which status code and header does `POST /products` return on success?

<details><summary>Answer</summary>

`201 Created` with `Location: /v1/products/<id>`, the created resource in the body and its `ETag`.

</details>

**2. [J]** What is the difference between 409 and 422?

<details><summary>Answer</summary>

422: the content is invalid regardless of state (bad field values). 409: the request is valid but conflicts with the current state (duplicate SKU, insufficient stock, wrong order status).

</details>

**3. [J]** Why does every list endpoint need a `limit` with a maximum?

<details><summary>Answer</summary>

Unbounded lists exhaust memory, block the event loop while serializing, slow the database, and are a trivial denial of service. The default and maximum are enforced server-side.

</details>

**4. [J]** What is wrong with `catch (e) { res.status(500).json({ error: e.message }) }` in a route?

<details><summary>Answer</summary>

It leaks internal messages, duplicates error handling per route, loses the correct status of known errors and gives inconsistent bodies. Throw and let one central handler classify, log and respond.

</details>

**5. [J]** Name the layers and what a service must not do.

<details><summary>Answer</summary>

Routes, controller, service, repository. A service must not import `express`, read `req`/`res` or know about status codes and headers; it holds business rules and orchestrates repositories.

</details>

**6. [M]** Explain cursor pagination and why the sort needs a tie-breaker.

<details><summary>Answer</summary>

The client sends the sort key of the last row it saw; the server returns rows strictly after it (`WHERE (key, id) > (...) ORDER BY key, id LIMIT n+1`), which can seek via an index and is stable under inserts. The key is not unique, so the id makes the order total; otherwise equal keys are repeated or skipped.

</details>

**7. [M]** A PUT arrives with `If-Match: "3"` but the current version is 4. What happens and why `412` rather than `409`?

<details><summary>Answer</summary>

The precondition failed: the server must not apply the change and answers `412 Precondition Failed` (the status defined for failed conditional requests), with the current version in `details` so the client can re-read and retry. A missing header on a resource that requires it is `428`. Compare and update must be one atomic step.

</details>

**8. [M]** Describe what the server stores for an idempotency key and what it does on a retry.

<details><summary>Answer</summary>

Per principal and key: a fingerprint of the request, a state (`in-progress` or `done`) and, when done, the response status and body, with an expiry. Retry with the same fingerprint replays the stored response; different fingerprint gives `422 IDEMPOTENCY_KEY_REUSED`; still running gives `409 IDEMPOTENCY_IN_PROGRESS`. The reservation is atomic and failures without effect release the key.

</details>

**9. [M]** Why does `loadConfig(env)` take the environment as a parameter?

<details><summary>Answer</summary>

So it can be tested with any input and no global state, and so the app receives config as a parameter instead of importing a global. It returns a frozen typed object, collects all problems into one error and the process exits non-zero before listening.

</details>

**10. [M]** What does `.strict()` do on a Zod object schema and why is it preferable on write endpoints?

<details><summary>Answer</summary>

It rejects unknown keys instead of silently stripping them. The client learns that a field was not accepted (instead of believing it was applied) and mass-assignment attempts (`role`, `onHand`) fail loudly.

</details>

**11. [M]** When do you introduce `/v2`?

<details><summary>Answer</summary>

Only for breaking changes (removing or renaming fields, changing types or meaning, new required inputs, stricter validation, different status/error codes). Additive changes stay in the version. Old versions get `Deprecation`/`Sunset` headers, usage metrics and a sunset date.

</details>

**12. [M]** How do you prove that an OpenAPI document matches the implementation?

<details><summary>Answer</summary>

By testing it in CI: every documented path and method exists and returns documented statuses and shapes, undocumented routes fail the build, and spec changes go through review (and a breaking-change check).

</details>

**13. [S]** Your service has a 90-line controller that validates, applies pricing rules, queries and shapes the response. Refactor plan?

<details><summary>Answer</summary>

Cover current behavior with HTTP-level tests; extract the Zod parse into a schema module; move pricing rules into a service method that takes typed arguments and returns domain objects or throws domain errors; put persistence behind a repository interface; leave the controller with parse, one service call, status and shaping; add the layer-check script to CI; then add unit tests for the service rules with a fake repository.

</details>

**14. [S]** Compare optimistic concurrency, pessimistic locking and last-write-wins, and choose one for an admin UI.

<details><summary>Answer</summary>

Last-write-wins loses data silently; pessimistic locks across HTTP requests block others and leak on abandonment; optimistic concurrency (ETag + `If-Match` with an atomic conditional update) detects conflicts with nothing held between requests. Optimistic is the default for HTTP edits; pessimistic locks (`SELECT … FOR UPDATE`) are for short critical sections inside one transaction.

</details>

**15. [S]** What breaks if you run three instances of the service behind a load balancer, with today's in-memory stores?

<details><summary>Answer</summary>

Each instance has its own data: products created on one are invisible on the others; stock changes diverge; idempotency keys are per instance (a retry landing elsewhere duplicates the order); ETags and versions disagree; the long-poll and SSE listeners only see local events. State must move to shared storage (Postgres, Redis) and the service must be stateless (Days 99 and 100).

</details>

## Lab 3 checkpoint

Reference: [lab/checkpoints.md, W5](../../lab/checkpoints.md#w5--day-35-lab-3-layers-validation-config-openapi).

**State.**

- Feature modules `products`, `movements`, `orders` with routes, controller, service, repository interface, in-memory repository, schema; composition root in `src/container.ts`; `scripts/check-layers.mjs` passes.
- Zod validation for params, query and bodies with the `{ path, code, message }` details; `.strict()` on writes.
- `loadConfig(env)` with fail-fast startup, `describeConfig`, `.env.example` in sync.
- `/v1` prefix; strong ETags, `If-Match` on `PUT`/`PATCH` (`412`, `428`); `PUT` and `PATCH` semantics; `Idempotency-Key` on `POST /v1/orders`; cursor and offset pagination with filters, sorting and `fields`.
- `docs/openapi.yaml` served at `/openapi.yaml`.

**Run the checker** (server running with `npm run dev`):

`scripts/lab3-check.mjs`:

```js
import { spawnSync } from 'node:child_process';

const root = process.env.ROOT_URL ?? 'http://localhost:3000';
const base = `${root}/v1`;
const results = [];
const json = { 'Content-Type': 'application/json' };
const send = (method, path, body, headers = {}) =>
  fetch(`${base}${path}`, { method, headers: { ...json, ...headers }, body: body === undefined ? undefined : JSON.stringify(body) });
async function check(name, fn) {
  try { await fn(); results.push([true, name]); } catch (e) { results.push([false, `${name}: ${e.message}`]); }
}
const eq = (a, b, what) => { if (a !== b) throw new Error(`${what}: expected ${JSON.stringify(b)}, got ${JSON.stringify(a)}`); };

const sku = `LAB3-${Date.now()}`;
let product;

await check('create product: 201 + Location + strong ETag', async () => {
  const r = await send('POST', '/products', { sku, name: ' Lab three ', priceMinor: 100 });
  eq(r.status, 201, 'status');
  product = await r.json();
  eq(product.name, 'Lab three', 'name trimmed by the schema');
  eq(r.headers.get('location'), `/v1/products/${product.id}`, 'Location');
  eq(/^"\d+"$/.test(r.headers.get('etag') ?? ''), true, 'strong etag');
});
await check('validation: 422, field list, unknown key rejected, input not echoed', async () => {
  const r = await send('POST', '/products', { sku: '', priceMinor: -1, password: 'hunter2-secret' });
  eq(r.status, 422, 'status');
  const text = await r.text();
  const body = JSON.parse(text);
  eq(body.error.code, 'VALIDATION_ERROR', 'code');
  const paths = body.error.details.map((d) => d.path);
  for (const p of ['sku', 'priceMinor']) eq(paths.includes(p), true, `details has ${p}`);
  eq(text.includes('hunter2-secret'), false, 'secret value not echoed');
});
await check('duplicate SKU: 409 DUPLICATE_SKU', async () => {
  const r = await send('POST', '/products', { sku, name: 'again', priceMinor: 1 });
  eq(r.status, 409, 'status'); eq((await r.json()).error.code, 'DUPLICATE_SKU', 'code');
});
await check('If-Match: 428 without, 412 stale, 200 with the current ETag, new ETag differs', async () => {
  const url = `/products/${product.id}`;
  eq((await send('PUT', url, { sku, name: 'n', priceMinor: 1 })).status, 428, 'missing If-Match');
  eq((await send('PUT', url, { sku, name: 'n', priceMinor: 1 }, { 'If-Match': '"999"' })).status, 412, 'stale');
  const current = (await send('GET', url)).headers.get('etag');
  const ok = await send('PUT', url, { sku, name: 'Replaced', priceMinor: 150 }, { 'If-Match': current });
  eq(ok.status, 200, 'success');
  eq(ok.headers.get('etag') !== current, true, 'ETag changed');
  eq((await send('PUT', url, { sku, name: 'x', priceMinor: 1 }, { 'If-Match': current })).status, 412, 'reusing the old ETag');
  eq((await send('PATCH', url, { name: 'x' }, { 'If-Match': `W/${ok.headers.get('etag')}` })).status, 412, 'weak ETag never matches');
});
await check('conditional GET: 304 with If-None-Match', async () => {
  const etag = (await send('GET', `/products/${product.id}`)).headers.get('etag');
  eq((await send('GET', `/products/${product.id}`, undefined, { 'If-None-Match': etag })).status, 304, 'status');
});
await check('pagination: walking the cursor yields unique ids and ends with null', async () => {
  for (let i = 0; i < 12; i++) await send('POST', '/products', { sku: `${sku}-${i}`, name: `p${i}`, priceMinor: i });
  const seen = new Set(); let cursor; let pages = 0;
  do {
    const r = await send('GET', `/products?limit=5&sort=-id${cursor ? `&cursor=${cursor}` : ''}`);
    const page = await r.json();
    for (const p of page.items) { if (seen.has(p.id)) throw new Error(`duplicate id ${p.id}`); seen.add(p.id); }
    cursor = page.nextCursor; pages++;
  } while (cursor && pages < 100);
  eq(seen.size >= 13, true, 'at least our 13 products seen');
});
await check('bad list parameters are 422; fields selection works', async () => {
  for (const q of ['limit=0', 'limit=101', 'sort=password', 'fields=password', 'unknown=1', 'cursor=%25%25', 'limit=5&limit=6']) {
    eq((await send('GET', `/products?${q}`)).status, 422, q);
  }
  const body = await (await send('GET', '/products?fields=id,sku&limit=1')).json();
  eq(JSON.stringify(Object.keys(body.items[0])), JSON.stringify(['id', 'sku']), 'fields');
});
await check('orders: idempotent POST (replay), key reuse 422, stock decreased once', async () => {
  await send('POST', `/products/${product.id}/movements`, { delta: 10, reason: 'receipt' });
  const key = `lab3-${Date.now()}-key`;
  const order = { items: [{ productId: product.id, quantity: 2 }] };
  const first = await send('POST', '/orders', order, { 'Idempotency-Key': key });
  eq(first.status, 201, 'first');
  const a = await first.json();
  const second = await send('POST', '/orders', order, { 'Idempotency-Key': key });
  eq(second.status, 201, 'replay status');
  eq((await second.json()).id, a.id, 'same order id');
  eq(second.headers.get('idempotent-replayed'), 'true', 'replay header');
  eq((await send('POST', '/orders', { items: [{ productId: product.id, quantity: 3 }] }, { 'Idempotency-Key': key })).status, 422, 'key reuse');
  eq((await (await send('GET', `/products/${product.id}`)).json()).onHand, 8, 'stock decreased exactly once');
});
await check('unversioned path is gone; openapi is served', async () => {
  const r = await fetch(`${root}/products`);
  eq(r.status, 404, 'unversioned');
  eq((await r.json()).error.code, 'ROUTE_NOT_FOUND', 'code');
  const spec = await fetch(`${root}/openapi.yaml`);
  eq(spec.status, 200, 'openapi status');
  eq(/openapi:\s*3\.1/.test(await spec.text()), true, 'openapi 3.1');
});
await check('startup fails fast on bad config (spawned process)', async () => {
  const child = spawnSync(process.execPath, ['--import', 'tsx', 'src/server.ts'], { env: { ...process.env, PORT: 'abc' }, encoding: 'utf8', timeout: 20000 });
  eq(child.status, 1, 'exit code');
  eq(/PORT/.test(child.stderr + child.stdout), true, 'message names PORT');
});

for (const [ok, name] of results) console.log(`${ok ? 'PASS' : 'FAIL'}  ${name}`);
const failed = results.filter(([ok]) => !ok).length;
console.log(`\n${results.length - failed}/${results.length} checks passed`);
process.exit(failed === 0 ? 0 : 1);
```

```bash
node scripts/lab3-check.mjs
# 10/10 checks passed
```

**Manual checks**

```bash
node scripts/check-layers.mjs && node scripts/env-example-check.mjs && node scripts/error-catalog-check.mjs && node scripts/express5-audit.mjs src
npx tsx scripts/validation.test.mjs && npx tsx scripts/config.test.mjs && npx tsx scripts/products-service.test.mjs
npm run typecheck && npm run build
grep -rn "process.env" src | grep -v "src/config/env.ts" | wc -l      # 0
```

Commit: `git add . && git commit -m "day-035: lab 3 complete"`.

## Mock interview: junior, Express core (about 20 minutes)

Rules: no notes, speak, 30–90 seconds per answer, the interviewer interrupts with the follow-up. Score each 0–2. 22 or more of 28 is a pass.

1. [J] What is Express, and how does it relate to Node's `http` module?
2. [J] Explain middleware, `next()` and the order of `app.use`.
3. [J] How do you define routes with parameters, and read query and body values? What are their types?
4. [J] Which status codes do you return for create, update, delete, validation failure, missing resource, conflict and unexpected error?
5. [J] How do you handle errors centrally in Express 5? How was it different in Express 4?
6. [J] What is CORS? Who enforces it?
7. [J] How do you validate request input, and where?
8. [J] How do you structure a project (folders and layers)? What does each layer do?
9. [J] How do you manage configuration and secrets?
10. [J] What is pagination, and why is it mandatory for lists?
11. [M] What is the difference between PUT and PATCH, and how do you prevent two users overwriting each other's changes?
12. [M] How would you make `POST /orders` safe to retry?
13. [J] Code reading: what is wrong here?

```ts
const app = express();
app.get('/products/:id', async (req, res) => {
  const product = await db.query(`SELECT * FROM products WHERE id = ${req.params.id}`);
  if (!product) res.status(404).json({ error: 'not found' });
  res.json(product);
});
app.use(express.json());
app.listen(3000);
```

14. [M] Scenario: "After a deploy, some requests return 502 and the logs show `ECONNRESET`. How do you investigate?"

<details>
<summary>Model answers</summary>

1. A minimal web framework built on `http`: an `app` is a function `(req, res)` passed to `http.createServer`; it adds routing, a middleware pipeline, helpers on `req`/`res` and error handling. `app.listen` returns the Node `http.Server`.
2. A function `(req, res, next)` that can run code, change `req`/`res`, end the response or call `next()`; middleware runs in registration order, so parsers and auth must precede the routes that need them, and the error handler comes last. If it neither responds nor calls `next`, the request hangs.
3. `app.get('/products/:id', …)`, `req.params.id` (string), `req.query.limit` (string, array or undefined), `req.body` after `express.json()` (`undefined` if nothing parsed it in Express 5). All are untrusted and need validation.
4. 201 + `Location`; 200 (or 204) for updates; 204 for delete; 422 (or 400) for validation; 404; 409; 500 with a generic body.
5. Throw (or reject) in handlers and register one four-parameter error middleware last; Express 5 forwards async errors automatically, Express 4 needed wrappers or `express-async-errors` because rejected promises left requests hanging.
6. A browser mechanism where the server declares, with `Access-Control-Allow-*` headers, which origins may read its responses; the browser enforces it. It is not authentication, and non-browser clients ignore it.
7. At the edge, in the controller, with a schema library (Zod) for body, params and query: types, lengths, ranges, unknown keys; the service validates business rules.
8. Feature folders with routes, controller, service, repository, schema; dependencies flow downward only; controllers handle HTTP, services hold rules and know nothing of `req`, repositories hide storage.
9. Environment variables validated at startup into a typed frozen object, fail fast; `.env` only for local use, `.env.example` committed; secrets never in git or logs and injected by the platform, rotated.
10. Returning a limited number of items per request (limit with a maximum, cursor or offset) to bound memory, latency and abuse; cursor pagination is stable and fast for large changing data.
11. PUT replaces the whole resource, PATCH changes fields. Use a version-based strong ETag and `If-Match`: the update applies only if the version matches (`412` if not, `428` if the header is missing), compared atomically with the write.
12. Client-generated `Idempotency-Key`; the server stores key plus request fingerprint plus response, replays on retry, rejects reuse with a different body, and reserves the key atomically.
13. (a) SQL injection through string concatenation of `req.params.id` (use parameters); (b) no `return` after the 404: a second response is sent (`ERR_HTTP_HEADERS_SENT`); (c) `express.json()` registered after the route (irrelevant here, but a bug for any body-reading route); (d) no validation of `id`; (e) `db.query` result shape is probably not a single product (rows array); (f) no error handling or central handler (fine in Express 5, which forwards a rejection, but the response would be Express's HTML 500); (g) returns all columns (`SELECT *`).
14. `ECONNRESET` and 502 right after a deploy suggest connections closed while requests were in flight: no graceful shutdown on `SIGTERM` (the old process dies instantly, killing in-flight requests) or a keep-alive timeout mismatch between the server and the load balancer (the server closes an idle connection at the moment the balancer reuses it). Check: shutdown handling, `server.keepAliveTimeout` larger than the balancer's idle timeout, readiness and draining configuration, and the timing of the errors relative to the rollout.

</details>

## Self-assessment

- [ ] I can design the REST resources, status codes and errors of a small domain without notes.
- [ ] I can explain pagination, optimistic concurrency and idempotency keys with their failure modes.
- [ ] I can describe my project's layers and show the rule that enforces them.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] `node scripts/lab3-check.mjs` passes 10/10 and the manual checks pass.
- [ ] I scored 22 or more of 28 in the mock interview.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

**Phase 1 is complete.** Stockroom is a well-structured API, but all its data lives in the memory of one process: restart it and the catalogue is gone, run two instances and they disagree. Phase 2 puts the data in PostgreSQL. Read the [Phase 1 overview](../README.md), then start with [Day 36: Relational modeling](../../phase-2-data/week-06/day-036-relational-modeling.md).
