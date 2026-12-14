# Day 28: Review and Lab 2 (Week 4)

**Day 28 · Phase 1: Express core · Week 4 · Level: Junior to Mid**

Today you consolidate Days 22–27 and finish **Lab 2**: a central error handler, request ids and structured request logging on top of Stockroom's Express app.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–45 | Lab 2 checkpoint: run the checker, then the manual and log checks |
| 45–55 | Read your server log for one failing request, end to end, and write down every field |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- show an Express API whose every failure produces the same JSON error body, with a request id that also appears in the response header and the log line;
- explain the order of the middleware stack and what each piece contributes;
- answer the interview questions about middleware, error handling and Express 4 versus 5 at junior and mid level.

## Explain these out loud (60–90 seconds each)

1. Why `req.body` can be `undefined` in Express 5, and what the parsers do with the wrong content type (Day 22).
2. How to receive a webhook that needs the raw bytes next to a JSON API (Days 22 and 69).
3. What a good middleware looks like, and how a request id flows through logs, headers and error bodies (Day 23).
4. Why the error handler has four parameters, where it is registered and what it must never send (Day 24).
5. The error contract: code versus message versus status, and RFC 9457 (Day 25).
6. The three silent Express 5 changes (`res.send(404)`, `res.json(201, x)`, `req.host`/`req.query`) and how you would find them in a codebase (Day 26).
7. The middleware order and why CORS comes before auth (Day 27).

## Quiz (15 questions)

**1. [J]** What does `express.json()` do when the `Content-Type` is not JSON?

<details><summary>Answer</summary>

It skips the request silently and leaves `req.body` as `undefined` (Express 5). Answer 415 with a content-type guard, or let validation reject the missing body.

</details>

**2. [J]** Name the fields of the lab's error body and what each is for.

<details><summary>Answer</summary>

`code` (stable, for programs), `message` (human, for developers), `requestId` (to find the logs) and optional `details` (structured, code-specific, e.g. which fields failed).

</details>

**3. [J]** Why does the error handler take `(err, req, res, next)` even when it never calls `next`?

<details><summary>Answer</summary>

Express identifies error handlers by their declared arity of four. With three parameters it is treated as an ordinary middleware and receives the wrong arguments.

</details>

**4. [J]** What does `helmet()` do, and does it matter for a JSON API?

<details><summary>Answer</summary>

It sets protective response headers (CSP, HSTS, `nosniff`, framing and referrer policies) and removes `X-Powered-By`. For a pure JSON API the benefit is smaller, but it is cheap defense in depth and covers any error or export page.

</details>

**5. [J]** What is a request id and where must it appear?

<details><summary>Answer</summary>

A unique id per request: in the `X-Request-Id` response header, in every log line of that request, in error response bodies, and in calls to other services made on its behalf.

</details>

**6. [M]** A browser reports a CORS error, but `curl` to the same URL returns 200. What is going on?

<details><summary>Answer</summary>

The server ran the request and returned 200; the response simply lacked `Access-Control-Allow-Origin` for that origin, and the *browser* refuses to give it to the page. CORS is enforced by browsers, not servers. Fix the allowlist or the middleware order (CORS before auth, and on error responses too).

</details>

**7. [M]** Why is `cors` mounted before the authentication middleware?

<details><summary>Answer</summary>

Preflight (`OPTIONS`) requests carry no credentials. If authentication runs first, it rejects them with 401 and the browser reports a CORS failure. Also, error responses need CORS headers so the frontend can read them.

</details>

**8. [M]** `pinoHttp({ logger })` logs each request. What two defaults should you change for production?

<details><summary>Answer</summary>

Add `redact` for `req.headers.authorization`, `req.headers.cookie` and `res.headers["set-cookie"]` (the default serializer logs headers), and set `genReqId` to reuse your own request id instead of a per-process counter. Also ignore health probes and set log levels by status.

</details>

**9. [M]** How do you stop `compression` from breaking a Server-Sent Events endpoint?

<details><summary>Answer</summary>

Skip compression for `text/event-stream` via the `filter` option, or flush after every write (`res.flush()`); otherwise the compressor buffers events and clients receive them late.

</details>

**10. [M]** Which Express 5 errors could an old `errorHandler` turn into 500s although they are client errors?

<details><summary>Answer</summary>

Errors produced by body parsers (`entity.parse.failed` with `status` 400, `entity.too.large` with 413) and other `http-errors`: they are not `AppError`s. A handler that maps every non-`AppError` to 500 must honor 4xx `err.status`.

</details>

**11. [M]** What is wrong with `catch (err) { res.status(500).json({ error: err.message }) }` inside every route?

<details><summary>Answer</summary>

It leaks internal messages (SQL, paths), duplicates logic, loses the status of known errors, is inconsistent across routes and does not log with context. Throw and let one central handler classify, log and respond.

</details>

**12. [M]** `res.headersSent` is true when an error occurs. What does the error handler do and why?

<details><summary>Answer</summary>

It calls `next(err)` without writing. Headers and status are already sent, so a JSON error body is impossible; Express's default behavior then closes the connection so the client sees an incomplete response instead of a truncated "success".

</details>

**13. [S]** Design the middleware stack of a production API, in order, with one sentence of justification per layer.

<details><summary>Answer</summary>

Request id (everything downstream has it); HTTP logger (logs failures from every later layer); security headers; CORS (answers preflights before auth, applies to errors too); compression (before bodies are written); cookie parsing only where used; body parsers per router with limits; authentication and authorization per router; routes; 404; error handler last. Rate limiting early (cheap rejection) and tracing instrumentation at the very top.

</details>

**14. [S]** How would you introduce RFC 9457 error bodies to an API that already returns a custom envelope?

<details><summary>Answer</summary>

As a breaking change with an opt-in: clients that send `Accept: application/problem+json` (or a versioned path) get problem details rendered from the same internal error view; others keep the envelope. Publish the catalog, track adoption by format, deprecate the old format with `Deprecation`/`Sunset`, switch the default only when its traffic is negligible, then remove it.

</details>

**15. [S]** You must migrate 40 routes from Express 4 to 5 with no downtime. Describe the plan.

<details><summary>Answer</summary>

Upgrade to the latest 4.x and clear deprecation warnings; audit with grep or a script for removed or changed APIs; update types; add contract tests that assert exact statuses and bodies (including bodiless requests and 404s) while still on 4; switch to 5 on a branch, fix the loud failures (path syntax, removed methods), then the silent ones (`req.body`, `req.query`, `req.host`, `res.send(n)`); remove async wrappers; run the suite against 5; deploy behind a canary with error-rate gates and a rollback; then clean up.

</details>

## Lab 2 checkpoint

Reference: [lab/checkpoints.md, W4](../../lab/checkpoints.md#w4--day-28-lab-2-errors-request-id-logging).

**State.**

- One error handler producing `{ error: { code, message, requestId, details? } }` (or RFC 9457 with `ERROR_FORMAT=problem`); `notFound` throws `ROUTE_NOT_FOUND`; body-parser errors map to `INVALID_JSON` / `PAYLOAD_TOO_LARGE`; unexpected errors become generic `INTERNAL_ERROR`.
- `AppError` hierarchy with `isOperational` and `headers`; `docs/errors.md` and `scripts/error-catalog-check.mjs`.
- `X-Request-Id` on every response (generated; reused when `TRUST_INCOMING_REQUEST_ID=true`); `req.id` typed by `src/types/express.d.ts`.
- Stack in order: request id, pino-http logger (redacting credentials, health ignored), helmet, cors (allowlist), compression, cookie-parser, parsers per router, routes, 404, errors.
- `docs/express-4-vs-5.md` and `scripts/express5-audit.mjs`; `experiments/express-versions/` with both installs.

**Run the checker** (`npm run dev` in one terminal, `node scripts/lab2-check.mjs` in another):

`scripts/lab2-check.mjs`:

```js
const base = process.env.BASE_URL ?? 'http://localhost:3000';
const results = [];
async function check(name, fn) {
  try { await fn(); results.push([true, name]); } catch (e) { results.push([false, `${name}: ${e.message}`]); }
}
const eq = (a, b, what) => { if (a !== b) throw new Error(`${what}: expected ${JSON.stringify(b)}, got ${JSON.stringify(a)}`); };
const json = (method, body) => ({ method, headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/;

await check('every response has X-Request-Id and no X-Powered-By', async () => {
  const r = await fetch(`${base}/health`);
  eq(UUID.test(r.headers.get('x-request-id') ?? ''), true, 'request id is a uuid');
  eq(r.headers.has('x-powered-by'), false, 'x-powered-by');
});
await check('helmet headers present', async () => {
  const r = await fetch(`${base}/health`);
  for (const h of ['x-content-type-options', 'x-frame-options', 'strict-transport-security']) eq(r.headers.has(h), true, h);
});
await check('404 for a missing route has the standard shape with matching request id', async () => {
  const r = await fetch(`${base}/no/such/route`);
  eq(r.status, 404, 'status');
  const b = await r.json();
  eq(b.error.code, 'ROUTE_NOT_FOUND', 'code');
  eq(b.error.requestId, r.headers.get('x-request-id'), 'requestId matches header');
});
await check('missing resource is PRODUCT_NOT_FOUND (404)', async () => {
  const r = await fetch(`${base}/products/999999`);
  eq(r.status, 404, 'status');
  eq((await r.json()).error.code, 'PRODUCT_NOT_FOUND', 'code');
});
await check('invalid JSON → 400 INVALID_JSON, oversized → 413 PAYLOAD_TOO_LARGE, wrong type → 415', async () => {
  const bad = await fetch(`${base}/products`, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: '{bad' });
  eq(bad.status, 400, 'bad json status'); eq((await bad.json()).error.code, 'INVALID_JSON', 'bad json code');
  const big = await fetch(`${base}/products`, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ x: 'a'.repeat(40000) }) });
  eq(big.status, 413, 'big status'); eq((await big.json()).error.code, 'PAYLOAD_TOO_LARGE', 'big code');
  eq((await fetch(`${base}/products`, { method: 'POST', headers: { 'Content-Type': 'text/plain' }, body: '{}' })).status, 415, 'type status');
});
await check('validation error is 422 with details listing fields', async () => {
  const r = await fetch(`${base}/products`, json('POST', { sku: '', priceMinor: -1 }));
  eq(r.status, 422, 'status');
  const b = await r.json();
  eq(b.error.code, 'VALIDATION_ERROR', 'code');
  eq(Array.isArray(b.error.details), true, 'details array');
});
await check('a programmer error is a generic 500 with no stack and the server survives', async () => {
  const r = await fetch(`${base}/_debug/sync-throw`);
  eq(r.status, 500, 'status');
  const text = await r.text();
  eq(/\bat .*\(|node_modules|\.ts:\d+/.test(text), false, 'no stack in the body');
  eq(JSON.parse(text).error.code, 'INTERNAL_ERROR', 'code');
  eq((await fetch(`${base}/health`)).status, 200, 'still healthy');
});
await check('async throw reaches the same handler (Express 5)', async () => {
  const r = await fetch(`${base}/_debug/async-throw`);
  eq(r.status, 500, 'status');
  eq((await r.json()).error.code, 'INTERNAL_ERROR', 'code');
});
await check('405 carries an Allow header', async () => {
  const r = await fetch(`${base}/products`, { method: 'PUT' });
  eq(r.status, 405, 'status');
  eq(/POST/.test(r.headers.get('allow') ?? ''), true, 'Allow');
});
await check('CORS: allowed origin gets headers, others do not; preflight is 204', async () => {
  const ok = await fetch(`${base}/products`, { headers: { Origin: 'http://localhost:5173' } });
  eq(ok.headers.get('access-control-allow-origin'), 'http://localhost:5173', 'allowed origin');
  const evil = await fetch(`${base}/products`, { headers: { Origin: 'http://evil.example' } });
  eq(evil.headers.has('access-control-allow-origin'), false, 'evil origin');
  const pre = await fetch(`${base}/products`, { method: 'OPTIONS', headers: { Origin: 'http://localhost:5173', 'Access-Control-Request-Method': 'POST' } });
  eq(pre.status, 204, 'preflight');
  const err = await fetch(`${base}/products/999999`, { headers: { Origin: 'http://localhost:5173' } });
  eq(err.headers.get('access-control-allow-origin'), 'http://localhost:5173', 'CORS headers on an error response');
});
await check('compression for a large response', async () => {
  const r = await fetch(`${base}/products`, { headers: { 'Accept-Encoding': 'gzip' } });   // JSON: the default filter does not compress application/x-ndjson (Day 97)
  const enc = r.headers.get('content-encoding');
  console.log(`   (content-encoding: ${enc ?? 'none'}; small catalogues stay under the threshold)`);
  await r.arrayBuffer();
});

for (const [ok, name] of results) console.log(`${ok ? 'PASS' : 'FAIL'}  ${name}`);
const failed = results.filter(([ok]) => !ok).length;
console.log(`\n${results.length - failed}/${results.length} checks passed`);
process.exit(failed === 0 ? 0 : 1);
```

```bash
node scripts/lab2-check.mjs
# 11/11 checks passed
```

**Log checks** (start the server with `npm run dev 2>&1 | tee app.log` before running the checker):

```bash
grep -c '"reqId"' app.log                                    # one line per request (except /health)
grep -c topsecret app.log                                    # 0 after: curl -s -H 'Authorization: Bearer topsecret' localhost:3000/products
grep '"level":50' app.log | head -n 1 | jq '{msg, err: .err.message}'      # the /_debug/sync-throw failure, with its stack in the log only
npm run lint && npm run typecheck && node scripts/error-catalog-check.mjs && node scripts/express5-audit.mjs src
```

Commit: `git add . && git commit -m "day-028: lab 2 complete"`.

**Common failures:** CORS headers missing on error responses (`cors` mounted after something that responds); `requestId` empty in bodies (the handler reads `req.id` but the request-id middleware is not first); 500 for invalid JSON (the handler ignores `err.status`); `Authorization` in logs (no `redact`); `ROUTE_NOT_FOUND` replaced by Express's HTML 404 (the `notFound` is not mounted last, or the error handler has three parameters).

## Self-assessment

- [ ] I can recite the middleware order and justify each position.
- [ ] I can show one failing request in the response, the log and the error catalog by its request id.
- [ ] I can explain why CORS is enforced by the browser and what it does and does not protect.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] `node scripts/lab2-check.mjs` passes 11/11 and the log checks pass.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Day 29: REST design](../week-05/day-029-rest-design.md).
