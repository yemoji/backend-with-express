# Day 14: Review, Lab 0 and the Phase 0 mock interview

**Day 14 · Phase 0: The server runtime · Week 2 · Level: Junior**

This is the end of Phase 0. Today you consolidate Days 8–13, finish **Lab 0** (a zero-dependency JSON API on the raw `http` module), and sit a junior-level mock interview that covers the whole phase.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: the list below, three items of your choice |
| 5–20 | The 15-question quiz |
| 20–40 | Lab 0 checkpoint: assemble, run the checker, fix what fails |
| 40–55 | Mock interview (below). Ask a friend, or record yourself and play it back |
| 55–60 | Self-assessment |

If the hour is not enough, spread the mock interview over tomorrow's slot; do not skip the lab checkpoint.

## Goal

By the end of today you can:

- answer junior-level questions on HTTP, the Node runtime, streams, `fs`/`process`, and errors without notes;
- show a working API built only with Node's standard library, with persistence, streaming, graceful shutdown and a sound error model;
- explain which Express features replace each piece of hand-written code you built, which is exactly what Phase 1 is about.

## Explain these out loud (60–90 seconds each)

1. How an `EventEmitter` works, and the special rule for `'error'` (Day 8).
2. What a `Buffer` is, and why decoding chunk by chunk corrupts text (Day 9).
3. What backpressure is and how `pipeline` helps (Day 10).
4. What happens to a process on `SIGTERM`, and how a graceful shutdown works (Day 11).
5. How a hand-written router decides between 404 and 405 (Day 12).
6. The four ways errors travel in Node, and why `try`/`catch` misses some (Day 13).

## Quiz (15 questions)

**1. [J]** What does `emit` do, and when do its listeners run?

<details><summary>Answer</summary>

It calls every listener registered for that event name, in registration order, passing the arguments. Listeners run **synchronously, inside the `emit` call**; `emit` returns after they all finish. A listener that throws stops the remaining listeners and the exception reaches the caller of `emit`.

</details>

**2. [J]** What happens if an emitter emits `'error'` and has no `'error'` listener?

<details><summary>Answer</summary>

Node throws the error. If nothing catches it, it is an uncaught exception and the process exits with code 1. Any emitter that can fail (sockets, requests, streams) needs an `'error'` handler.

</details>

**3. [J]** How many bytes is `'Écrou'` in UTF-8, and what is `'Écrou'.length`?

<details><summary>Answer</summary>

6 bytes (`É` takes 2) and `length` is 5. That is why `Content-Length` must use `Buffer.byteLength`.

</details>

**4. [J]** Why do you use `fs/promises` (or streams) in a request handler rather than `readFileSync`?

<details><summary>Answer</summary>

`readFileSync` blocks the event loop, so every other request waits. The promise API runs the work on the thread pool and keeps the loop free; streams additionally keep memory constant for large files.

</details>

**5. [J]** What is the difference between `SIGTERM` and `SIGKILL`?

<details><summary>Answer</summary>

`SIGTERM` is a polite request to terminate that a process can catch and use to clean up (finish requests, close connections). `SIGKILL` cannot be caught or ignored and ends the process immediately. Orchestrators send `SIGTERM`, wait for a grace period, then `SIGKILL`.

</details>

**6. [M]** `write()` returned `false`. What should you do, and what happens if you ignore it?

<details><summary>Answer</summary>

Stop writing until the `'drain'` event fires. Ignoring it queues data in memory without bound; with a slow client and a large source the process can run out of memory. `pipeline`/`pipe` handle this automatically.

</details>

**7. [M]** Why use `stream.pipeline` instead of `.pipe()`?

<details><summary>Answer</summary>

`pipeline` forwards errors from any stream, destroys all streams on failure or premature close (no leaked file descriptors or cursors) and signals completion with a callback or promise. `.pipe()` handles backpressure but not errors or cleanup.

</details>

**8. [M]** What does `server.close()` do, and why might a shutdown still hang?

<details><summary>Answer</summary>

It stops accepting new connections and calls back when the existing ones have ended. It hangs when connections stay open: keep-alive connections, long requests, SSE or WebSocket connections. Close idle connections, set a hard timeout and exit anyway.

</details>

**9. [M]** Why is `try { setTimeout(() => { throw new Error('x') }) } catch {}` not safe?

<details><summary>Answer</summary>

The callback runs later on a fresh stack, outside the `try` block's dynamic extent, so nothing catches the exception: it becomes an uncaught exception. Promises with `await` bring errors back into `try`/`catch`.

</details>

**10. [M]** Name two reasons a request body reader needs a size limit enforced while reading.

<details><summary>Answer</summary>

Memory protection (a client can send an unbounded body and exhaust the process) and fast failure (stop reading and answer 413 at once, instead of buffering everything first). Chunked bodies have no declared length, so the received byte count is the only reliable measure.

</details>

**11. [M]** What is an atomic file write and why is it needed?

<details><summary>Answer</summary>

Write the new content to a temporary file in the same directory, flush it, then `rename` it over the target. Rename is atomic within a filesystem, so readers and crash recovery see either the old complete file or the new complete file. A direct `writeFile` can leave a truncated file after a crash.

</details>

**12. [M]** What are operational and programmer errors? Give one example of each and how a server should react.

<details><summary>Answer</summary>

Operational: expected run-time failures in a correct program (database down, timeout, invalid input): handle them with an appropriate status, retries, fallbacks. Programmer: bugs (reading a property of `undefined`): log the detail, answer a generic 500 for that request, fix the code; if the error escaped all handlers, restart the process.

</details>

**13. [S]** A teammate adds `process.on('uncaughtException', e => console.log(e))` "to keep the server up". Evaluate.

<details><summary>Answer</summary>

It turns a crash into silent corruption risk. The exception interrupted code at an arbitrary point, so resources may be leaked and invariants broken; the process may serve wrong results for days. The right handler logs, starts a graceful shutdown with a hard deadline and exits non-zero so the supervisor restarts it. Run several instances so a restart is invisible, and fix the underlying bug.

</details>

**14. [S]** A streaming export holds a database connection for the whole duration of a slow download. What goes wrong at scale, and what do you do?

<details><summary>Answer</summary>

A few slow clients occupy the pool and starve other requests. Read in short keyset batches that release the connection between them; limit concurrent exports; use a replica with its own pool; or generate the file in a worker and give the client a link. Also cancel the query when the client disconnects.

</details>

**15. [S]** You call `readJson` with a 16 KiB limit and a client sends a 5 GB chunked upload. Describe exactly what your server does and what could still go wrong.

<details><summary>Answer</summary>

It counts bytes as they arrive, throws a 413 when the count passes 16 KiB, discards (drains) the rest with `req.resume()` and responds. What can still go wrong: the server keeps reading and discarding the 5 GB (bandwidth and a connection held open); better to respond and close the connection (`Connection: close`, or destroy the socket) once the limit is hit; and slow-client attacks (a trickle of bytes) need request timeouts (Day 67).

</details>

## Lab 0 checkpoint: a zero-dependency JSON API

Reference: [lab/checkpoints.md, W2](../../lab/checkpoints.md#w2--day-14-lab-0-zero-dependency-api).

**State.** An API using only Node's standard library (`package.json` has no `dependencies`, only `devDependencies` for TypeScript tooling), with:

- a router with params, 404, 405 (with `Allow`) and HEAD support;
- a JSON body parser with a limit, content-type check and UTF-8 handling;
- an in-memory `ProductStore` (an `EventEmitter`) with CRUD, stock adjustment and atomic JSON persistence in `data/products.json`;
- `GET /products.ndjson` streaming with backpressure;
- an error hierarchy (`AppError`), a central reply mapping, generic 500s with no leaked detail, and process-level handlers;
- configuration from environment variables with fail-fast validation;
- graceful shutdown on `SIGTERM` and `SIGINT`.

Expected layout:

```text
stockroom/
  package.json            type: module, scripts: dev, typecheck, build, start
  tsconfig.json
  src/
    server.ts             config -> store -> router -> http.createServer -> shutdown wiring
    config.ts
    body.ts               readBody, readJson
    encoding.ts           base64url, cursors, randomId
    product-store.ts
    persistence.ts
    validation.ts
    lib/
      router.ts  errors.ts  process-handlers.ts  fs-atomic.ts  loop-lag.ts
  scripts/
    check-contract.mjs  crash-test.mjs  lab0-check.mjs
  docs/api-contract.md
  data/products.json      (created at run time, git-ignored)
```

**Run the checker.** Start the server (`npm run dev`), then run:

```bash
node scripts/lab0-check.mjs
```

`scripts/lab0-check.mjs`:

```js
const base = process.env.BASE_URL ?? 'http://localhost:3000';
const results = [];

async function check(name, fn) {
  try {
    await fn();
    results.push([true, name]);
  } catch (err) {
    results.push([false, `${name}: ${err.message}`]);
  }
}

function expect(actual, expected, what) {
  if (actual !== expected) throw new Error(`${what}: expected ${expected}, got ${actual}`);
}

const json = (body) => ({
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(body),
});

const sku = `LAB0-${Date.now()}`;
let created;

await check('POST /products creates (201 + Location)', async () => {
  const res = await fetch(`${base}/products`, json({ sku, name: 'Lab zero', priceMinor: 199 }));
  expect(res.status, 201, 'status');
  created = await res.json();
  expect(res.headers.get('location'), `/products/${created.id}`, 'Location');
});

await check('GET /products/:id returns it (200)', async () => {
  const res = await fetch(`${base}/products/${created.id}`);
  expect(res.status, 200, 'status');
  expect((await res.json()).sku, sku, 'sku');
});

await check('duplicate SKU is 409', async () => {
  const res = await fetch(`${base}/products`, json({ sku, name: 'again', priceMinor: 1 }));
  expect(res.status, 409, 'status');
});

await check('validation failure is 422 with details', async () => {
  const res = await fetch(`${base}/products`, json({ sku: '', priceMinor: -1 }));
  expect(res.status, 422, 'status');
  const body = await res.json();
  expect(Array.isArray(body.error.details), true, 'details array');
});

await check('unknown id is 404, bad id is 400', async () => {
  expect((await fetch(`${base}/products/999999`)).status, 404, 'unknown id');
  expect((await fetch(`${base}/products/abc`)).status, 400, 'bad id');
});

await check('invalid JSON is 400, wrong content type is 415', async () => {
  const bad = await fetch(`${base}/products`, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: '{bad' });
  expect(bad.status, 400, 'invalid json');
  const wrong = await fetch(`${base}/products`, { method: 'POST', headers: { 'Content-Type': 'text/plain' }, body: '{}' });
  expect(wrong.status, 415, 'content type');
});

await check('oversized body is 413', async () => {
  const res = await fetch(`${base}/products`, { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: 'x'.repeat(200_000) });
  expect(res.status, 413, 'status');
});

await check('unknown route is 404, wrong method is 405 with Allow', async () => {
  expect((await fetch(`${base}/nope`)).status, 404, 'unknown route');
  const res = await fetch(`${base}/products`, { method: 'PUT' });
  expect(res.status, 405, 'status');
  expect(/GET/.test(res.headers.get('allow') ?? ''), true, 'Allow header');
});

await check('PATCH then DELETE (204), second DELETE is 404', async () => {
  const patch = await fetch(`${base}/products/${created.id}`, { ...json({ priceMinor: 250 }), method: 'PATCH' });
  expect(patch.status, 200, 'patch');
  expect((await patch.json()).priceMinor, 250, 'price');
  expect((await fetch(`${base}/products/${created.id}`, { method: 'DELETE' })).status, 204, 'delete');
  expect((await fetch(`${base}/products/${created.id}`, { method: 'DELETE' })).status, 404, 'delete again');
});

await check('NDJSON export streams one JSON object per line', async () => {
  const res = await fetch(`${base}/products.ndjson`);
  expect(res.status, 200, 'status');
  expect(/ndjson/.test(res.headers.get('content-type') ?? ''), true, 'content type');
  const lines = (await res.text()).trim().split('\n');
  JSON.parse(lines[0]);
  expect(lines.length >= 1, true, 'at least one line');
});

await check('HEAD works and has no body', async () => {
  const res = await fetch(`${base}/products`, { method: 'HEAD' });
  expect(res.status, 200, 'status');
  expect((await res.text()).length, 0, 'body length');
});

await check('a programmer error is a generic 500 and the server survives', async () => {
  const res = await fetch(`${base}/_debug/throw`);
  expect(res.status, 500, 'status');
  const text = await res.text();
  expect(/at .*\(/.test(text), false, 'no stack trace in the response');
  expect((await fetch(`${base}/health`)).status, 200, 'still healthy');
});

for (const [ok, name] of results) console.log(`${ok ? 'PASS' : 'FAIL'}  ${name}`);
const failed = results.filter(([ok]) => !ok).length;
console.log(`\n${results.length - failed}/${results.length} checks passed`);
process.exit(failed === 0 ? 0 : 1);
```

**Manual checks** (a script cannot do them):

```bash
# 1. no runtime dependencies
node -e "const p=require('./package.json'); console.log('dependencies:', Object.keys(p.dependencies ?? {}).length)"
# dependencies: 0

# 2. persistence across restart
curl -s -X POST localhost:3000/products/1/stock -H 'Content-Type: application/json' -d '{"delta":3}'
# stop the server with Ctrl+C (or kill -TERM); the log shows the shutdown and the exit code is 0
npm run dev    # restart; GET /products/1 shows the same onHand

# 3. graceful shutdown with a request in flight
curl -s 'localhost:3000/_debug/slow?ms=3000' &   # add a slow debug route if you have not
kill -TERM <pid>                                 # the slow request still completes
```

Fix failures one at a time, rerun the checker, then commit: `git add . && git commit -m "day-014: lab 0 complete"`.

**If you are behind.** The checker tells you which feature is missing. The priority order is: router and CRUD (Day 12), error model (Day 13), body reader (Day 9), persistence and shutdown (Day 11), NDJSON (Day 10). Phase 1 only needs the first two to start; the others can wait, but not past Day 28.

## Mock interview: junior level (about 15 minutes)

Rules: no notes, speak your answers, aim for 30–90 seconds each. Whoever asks should interrupt with the follow-up. Score each answer 0–2 (0 = missed it, 1 = partial, 2 = clear and correct). 20+/24 is a pass; below 16, repeat the weak days.

**Round 1: concepts**

1. What happens between typing a URL and seeing the page? Which parts cost a round trip? [J]
2. What is the difference between GET and POST, and between PUT and PATCH? Which are idempotent? [J]
3. What do the status codes 201, 204, 400, 401, 403, 404, 409 and 500 mean? [J]
4. Is Node.js single-threaded? How does it serve many clients at once? [J]
5. Explain `setTimeout(fn, 0)`, `setImmediate`, `process.nextTick` and a promise `then`. In what order do they run? [J]
6. What is the difference between CommonJS and ES modules? [J]

**Round 2: code reading.** Show this to the candidate:

```ts
import http from 'node:http';
import { readFileSync } from 'node:fs';

const server = http.createServer(async (req, res) => {
  const data = readFileSync('./products.json', 'utf8');
  const body = await getBody(req);
  const parsed = JSON.parse(body);
  res.setHeader('Content-Length', data.length);
  res.end(data);
  res.end('done');
});
server.listen(3000);
```

7. List everything that is wrong, ordered by severity. [J/M]

<details><summary>Model answers for the mock interview</summary>

1. DNS lookup, TCP handshake (1 RTT), TLS handshake (1 RTT in TLS 1.3), then the HTTP request and response (1 RTT plus server time); the response is parsed and rendered. Connection reuse (keep-alive) skips the middle steps for later requests.
2. GET reads, POST creates or triggers an action; PUT replaces the whole resource, PATCH changes part of it. Idempotent: GET, PUT, DELETE (and HEAD/OPTIONS); POST and, in general, PATCH are not guaranteed.
3. 201 created (with `Location`); 204 success without a body; 400 malformed request; 401 not authenticated; 403 authenticated but not allowed; 404 not found; 409 conflict with the current state (duplicate); 500 unexpected server error.
4. The JS runs on one thread, but I/O is non-blocking: the OS and a thread pool do the waiting and the event loop runs callbacks when results are ready, so one thread can have thousands of requests in flight, as long as no callback blocks. CPU-heavy work should be offloaded.
5. Synchronous code first; then `process.nextTick` callbacks; then promise callbacks (microtasks); then the event loop phases: timers (`setTimeout`) and the check phase (`setImmediate`). Between the main module's `setTimeout(0)` and `setImmediate` the order is not guaranteed; inside an I/O callback `setImmediate` is first. In an ES module, promise callbacks run before nextTick at top level.
6. `require`/`module.exports`, synchronous, cached, `__dirname`; versus `import`/`export`, static, asynchronous, live bindings, top-level await, strict mode, file extensions required. Chosen by `.mjs`/`.cjs` or the `type` field.
7. (a) `readFileSync` blocks the event loop on every request. (b) The `async` handler has no `try`/`catch`: a rejection from `getBody` or an exception from `JSON.parse` on invalid input is an unhandled rejection that crashes the process, and the client never gets a response; (c) `Content-Length` is `data.length`, which counts characters rather than bytes, and the `Content-Type` is missing; (d) `res.end` is called twice, the second would throw or be ignored; (e) the parsed body is never used, so reading it is pointless work, and `getBody` has no size limit (not shown); (f) no status code decisions or 404 handling for a missing file (a throw becomes a crash); (g) no `'error'` handling or graceful shutdown. A strong candidate rewrites the handler with `fs/promises` or a stream, wraps it in `try`/`catch`, sets headers properly and ends once.

</details>

**Round 3: a scenario**

8. "Your API occasionally returns 502 from the load balancer right after you deploy. What could cause it, and how do you fix it?" [M, stretch]

<details><summary>Model answer</summary>

On deploy the old process receives `SIGTERM`. If it exits immediately, in-flight requests are cut (the balancer sees a reset and returns 502), and the balancer may still route new requests to an instance that has stopped listening. The fix is a graceful shutdown: handle `SIGTERM`, stop accepting connections, finish in-flight work, then exit; combine with readiness and load-balancer draining so traffic stops before the process does. Also check keep-alive timeouts: the server's idle timeout must be longer than the balancer's, or the server closes a connection just as the balancer reuses it. (Days 80 and 83 go deeper.)

</details>

## Self-assessment

- [ ] I can explain the emitter, buffer, stream, signal and error concepts of this phase in my own words.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] `node scripts/lab0-check.mjs` passes 12/12, and my manual checks pass.
- [ ] I can say, for each hand-written part of Lab 0, which Express feature will replace it.
- [ ] I completed the mock interview and scored 16 or more of 24.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

**Phase 0 is complete.** In Phase 1 you move to Express: everything above (the router, the error mapping, the body reader, shutdown) is what Express and its middleware do for you, and you now know what is underneath. Next: [Day 15: What Express adds on top of `http`](../../phase-1-express-core/week-03/day-015-what-express-adds.md). Before that, read the [Phase 0 overview](../README.md).
