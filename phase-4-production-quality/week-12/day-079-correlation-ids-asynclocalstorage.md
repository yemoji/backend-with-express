# Day 79: Correlation ids with AsyncLocalStorage

**Day 79 · Phase 4: Production quality · Week 12 · Level: Mid**

## Goal

By the end of today you can:

- explain what a **correlation (request) id** gives you and trace one through an incoming header, every log line, outgoing calls, error bodies and background jobs;
- use **`AsyncLocalStorage`** (ALS) to carry per-request context through `await`, timers and I/O callbacks without passing `req` around, and say how it works at the level you need;
- recognize where context is **lost or, worse, wrong** (queues, pools, event emitters), reproduce it, and fix it with `AsyncResource.bind` or `AsyncLocalStorage.snapshot()`;
- measure what ALS costs and wire it into the logger with a `mixin`.

## Recall (10 min)

1. (Day 23) Why is a module-level `let currentRequest = …` a data-leak bug in a server?
2. (Day 78) What does `req.log` give a handler, and which request header is the source of `req.id` in our configuration?
3. (Day 8) When an `EventEmitter` calls a listener, in whose call stack does the listener run?

<details>
<summary>Answers</summary>

1. Requests overlap: while request A awaits, request B runs and overwrites the variable, so A continues with B's data. Per-request state needs a per-request container.
2. A child logger already carrying the request id (and other bound fields); `req.id` is the validated `X-Request-Id` header or a generated UUID.
3. In the caller of `emit`, synchronously: the listener runs inside whatever stack called `emit`, not where it was registered.

</details>

## Concept (25 min)

> Run today on Node 22.20 with Express 5.3 and pino 10.4: seven experiments on `AsyncLocalStorage` (propagation across `await`, timers, `nextTick`, `setImmediate`, `Promise.all`; concurrency; `EventEmitter`; a hand-written work queue; `run` versus `enterWith`; `snapshot`; Express with body parsing) and a micro-benchmark. OpenTelemetry context propagation is Day 82.

### Why a correlation id

One user action touches the load balancer, the gateway, your API, the database and maybe a worker. When a customer says "my order failed at 14:03", the question is *which log lines belong to that request*. A **correlation id** (request id) is a unique string created at the edge (or accepted from the caller), attached to **every** log line, returned in a response header and in error bodies, forwarded on every outgoing call, and stored with background jobs created by the request. Searching the id then reconstructs the whole story across services.

Request id versus **trace id**: a request id is a flat label; a distributed trace (Day 82) has a trace id plus spans with parent/child relationships and timings. They are compatible: modern systems propagate the W3C `traceparent` header (`00-<trace-id>-<span-id>-<flags>`), and logs carry the trace id. Today's plumbing (context that survives async code) is exactly what tracing needs.

### The problem: context without parameters

`pino-http` gives handlers `req.log`. But the line deep inside `OrdersService.place` three calls away has no `req`; passing `req` or a logger through every function signature pollutes the domain (Day 32 says services know nothing about HTTP). Module-level variables cannot hold request state (Day 23). The answer is **async-local storage**: a store that is bound to the *asynchronous execution flow* of a request, so any code running on behalf of that request can read it.

```ts
import { AsyncLocalStorage } from 'node:async_hooks';
const als = new AsyncLocalStorage<{ reqId: string }>();
als.run({ reqId: 'r-1' }, () => { /* everything started in here, however deep and however async, sees { reqId: 'r-1' } */ });
als.getStore();   // anywhere inside: { reqId: 'r-1' }; outside: undefined
```

### What it propagates, and what it does not (measured)

**It follows the asynchronous chain automatically.** Inside one `run`, the store was still `r-A` after `await sleep(5)`, after `setTimeout`, `process.nextTick`, `setImmediate` and inside two parallel branches of `Promise.all`. Three `run` calls started concurrently each saw their own id before and after random sleeps (`r1->r1/r1  r2->r2/r2  r3->r3/r3`). In Express, a middleware that does `als.run({ reqId }, next)` as the **first** middleware gave every later middleware, including `express.json()` (which reads the request stream through events), and an `async` handler the right id: three parallel POSTs returned `e1/e2/e3` before and after an `await`.

**It does not follow your own queues, pools and emitters correctly.** The context of a callback is the context *in which the async operation that runs it was created*. When a shared worker runs callbacks that other requests submitted, the context depends on who happened to start the worker:

| Experiment | Result |
| --- | --- |
| `EventEmitter`: listener registered inside request A, `emit` called inside request B | the listener sees **B**'s context (`emitted-in-B`): listeners run in the emitter's call stack |
| A hand-written queue: request 1 submits and starts the drain loop with `setImmediate`; request 2 submits while the loop is already scheduled | the task of request 2 ran with **req-1**'s context (`4b … req-1`). Not "no context": the **wrong** one, which is worse, because a wrong id in a log line points investigators at the wrong request |
| the same queue, callbacks wrapped with `AsyncResource.bind(fn)` at submit time | each task saw its own submitter (`req-1`, `req-2`) |

Libraries that pool connections or batch work (database pools, HTTP agents, some job libraries) can show the same behaviour: a callback may run in the context of whichever request opened the connection. Defense: **bind the callback when you hand it over**, or capture a snapshot:

```ts
queue.push(AsyncResource.bind(task));                // task runs in the context current at this moment
const snap = AsyncLocalStorage.snapshot();           // later: snap(() => { … }) runs a function in the captured context
```

(`AsyncLocalStorage.snapshot()` returned a function that ran with the stored context: `snap` printed `snap`.) When you see a log line with the wrong request id, suspect a queue, pool or emitter between the request and the line.

**`run` versus `enterWith`.** `als.run(store, fn)` scopes the store to `fn` and its async descendants; after it returns, `getStore()` is `undefined` again (measured). `als.enterWith(store)` changes the store for the **rest of the current synchronous execution and its descendants**, with no matching exit: after calling it, `getStore()` returned the entered value in the surrounding code. Prefer `run`; `enterWith` is for the rare case where you cannot wrap the code in a callback, and it makes leaks easy.

### What it costs (measured)

| Operation | Cost |
| --- | --- |
| `getStore()` | 2–3 ns |
| `run(store, fn)` | 37 ns per call |
| 100,000 sequential async functions with three `await`s, ALS off versus on | 473 ns versus 486 ns per call (about +13 ns) |
| pino line without versus with a `mixin` that reads the store and adds `reqId` | about 1.7 µs versus 3.5 µs (the mixin builds an extra object per line; the measurement is noisy because it wrote to a shared stream) |

On this Node version (22.20) the overhead of ALS is negligible next to I/O and serialization. (Node's implementation of ALS has changed between versions, and performance characteristics differed in older versions; measure on the version you deploy.)

> Verify: the cost of `AsyncLocalStorage` on your Node version and with a large number of concurrent async resources; older Node 16–18 releases were reported to be slower.

### The end-to-end plumbing

```text
gateway / client ──X-Request-Id──▶ requestContext middleware (first)
                                   als.run({ reqId, userId? }, next)
                                           │
   logger mixin: every log line ◀──────────┤ getStore().reqId
   response header + error body ◀──────────┤
   outgoing fetch / gRPC metadata ◀────────┤ fetchWithContext adds x-request-id
   job payload { …, parentRequestId } ◀────┘ worker: als.run({ reqId: `job:${jobId}`, parentRequestId }, handler)
```

Design rules:

- **One store type**, defined in one module (`request-context.ts`), with a typed accessor. The store holds a few, universal, **immutable-ish** fields: `reqId`, later `userId`, `traceId`. Do not put the database client, the user object or large data in it.
- **Create the context first**, before the logger, body parser and authentication, so even the earliest lines have an id. Update `userId` in the same store object after authentication (mutating a field of the store object is visible to everything in that request).
- **Validate an incoming id** (length and characters) before trusting it; generate a UUID otherwise. Log injection is prevented by JSON escaping, but unbounded strings are not harmless.
- **Outgoing calls carry the id** (`X-Request-Id` or `traceparent`), so the next service's logs join the same thread. A small wrapper around `fetch` does it; the hand-rolled HTTP clients of this repository would each need one line.
- **Jobs carry it too**: the enqueueing request's id is stored in the job payload as `parentRequestId`; the worker starts its own context with a fresh id for the job and the parent id as a field. A single request can then be followed into its asynchronous consequences.
- **Libraries that do not preserve context** (callbacks from pools) are bound at the boundary, as above.

### The logger reads the store

With a pino `mixin`, no call site changes:

```ts
export const logger = pino({ …, mixin: () => ({ reqId: als.getStore()?.reqId }) });
```

Every line, from any module, gets the id of the request that is running when it is logged; lines outside a request (startup, timers) have none. `pino-http`'s per-request child logger is no longer needed for the id (keep `pino-http` for the access line).

## Code (20 min)

### The context module

```ts
// src/lib/request-context.ts
import { AsyncLocalStorage } from 'node:async_hooks';
import { randomUUID } from 'node:crypto';

export interface RequestContext { reqId: string; userId?: string; parentRequestId?: string }

const storage = new AsyncLocalStorage<RequestContext>();

export const runWithContext = <T>(ctx: RequestContext, fn: () => T): T => storage.run(ctx, fn);
export const getContext = (): RequestContext | undefined => storage.getStore();
export const getRequestId = (): string | undefined => storage.getStore()?.reqId;
export const newRequestId = (): string => randomUUID();

/** For code that must have a context (an outgoing-call helper that refuses to run without one is stricter, but breaks scripts). */
export function requireContext(): RequestContext {
  const ctx = storage.getStore();
  if (!ctx) throw new Error('no request context: was this called outside a request or job?');
  return ctx;
}
```

### The middleware (first in the chain)

```ts
// src/middlewares/request-context.ts
import type { RequestHandler } from 'express';
import { newRequestId, runWithContext } from '../lib/request-context.js';

const VALID_ID = /^[\w.-]{1,64}$/;

export const requestContext: RequestHandler = (req, res, next) => {
  const incoming = req.get('x-request-id');
  const reqId = incoming && VALID_ID.test(incoming) ? incoming : newRequestId();
  res.setHeader('x-request-id', reqId);
  runWithContext({ reqId }, next);                       // everything downstream, sync or async, runs inside this context
};

// after authentication succeeds:  getContext()!.userId = req.principal.userId;
```

`app.use(requestContext)` comes **before** `requestLogger` and `express.json()`. `pino-http` can then use `genReqId: () => getRequestId() ?? randomUUID()` so the access line and the mixin agree.

### Logger and error handler

```ts
// src/lib/logger.ts (addition)
import { getContext } from './request-context.js';
export const logger = pino({ /* …Day 78… */ mixin: () => { const c = getContext(); return c ? { reqId: c.reqId, userId: c.userId, parentRequestId: c.parentRequestId } : {}; } });
```

```ts
// the envelope: no more req.id plumbing
res.status(status).json({ error: { code, message, requestId: getRequestId() } });
```

### Outgoing calls

```ts
// src/lib/http-client.ts
import { getRequestId } from './request-context.js';

export function fetchWithContext(input: string | URL, init: RequestInit = {}): Promise<Response> {
  const headers = new Headers(init.headers);
  const id = getRequestId();
  if (id && !headers.has('x-request-id')) headers.set('x-request-id', id);
  return fetch(input, { ...init, headers, signal: init.signal ?? AbortSignal.timeout(10_000) });
}
```

### Jobs

```ts
// enqueue (inside a request)
await queue.add('order-confirmation', { orderId, parentRequestId: getRequestId() });

// worker (Day 85)
worker.process(async (job) =>
  runWithContext({ reqId: `job:${job.id}`, parentRequestId: job.data.parentRequestId }, () => handle(job.data)));
```

### Binding at a queue boundary

```ts
// a tiny in-process batcher that runs submitted tasks later, in someone else's turn
submit(task: () => void): void { this.queue.push(AsyncResource.bind(task)); this.schedule(); }
```

### The tests

```ts
it('keeps contexts separate under concurrency (HTTP level)', async () => {
  const app = buildTestApp();                                   // handler: awaits a random delay, then returns getRequestId()
  const ids = ['a', 'b', 'c', 'd', 'e'];
  const results = await Promise.all(ids.map((id) => request(app).get('/whoami').set('X-Request-Id', id).then((r) => [id, r.body.reqId, r.headers['x-request-id']])));
  for (const [sent, seenInHandler, echoed] of results) { expect(seenInHandler).toBe(sent); expect(echoed).toBe(sent); }
});

it('rejects hostile request ids and generates one', async () => {
  const res = await request(app).get('/whoami').set('X-Request-Id', 'x'.repeat(200));
  expect(res.headers['x-request-id']).toMatch(/^[0-9a-f-]{36}$/);
});

it('the wrong-context bug and its fix', async () => {
  // see the hand-written queue experiment: without AsyncResource.bind the second task prints the first request's id
});
```

## Build (20 min)

**Goal:** every log line, response, outgoing call and job of Stockroom carries the right correlation id, proven under concurrency.

**Steps**

1. Add `src/lib/request-context.ts`, the middleware, and mount it **first**. Change the logger to use the `mixin`; configure `pino-http` with `genReqId: () => getRequestId() ?? randomUUID()`.
2. Replace `req.id` plumbing in the error handler and the 404 handler with `getRequestId()`. Set `userId` into the context after authentication and show it in later log lines.
3. Write the concurrency test: five parallel requests to a test route that awaits a random 1–20 ms, logs a line, awaits again and returns the id it sees; assert id isolation in the response, the header, **and the captured log lines** (give the logger a capturing stream).
4. Implement `fetchWithContext`; use it for every outgoing HTTP call you control. Write a test with a local `http.createServer` that records the received headers and asserts `x-request-id` equals the caller's.
5. **Break it on purpose.** Reproduce the queue experiment from today (`Pool`, two submits, wrong id), then fix it with `AsyncResource.bind`; keep both versions as a test in `test/als-queue.test.ts` (the broken one named "demonstrates the hazard" and asserting the *wrong* id, so a runtime change would be noticed).
6. Reproduce the `EventEmitter` behaviour: register a listener in one context and emit from another; write the one-sentence rule in `notes/day-079.md`.
7. Move the enqueue step of a stub job: store `parentRequestId` in the payload, and in the stub worker use `runWithContext({ reqId: 'job:…', parentRequestId })`; show a request line and its job line connected by `parentRequestId`.
8. Benchmark on your machine: `getStore`, `run`, and a logging loop with and without the mixin; record the numbers.
9. Add a script `scripts/trace-id.sh` that sends a request with `X-Request-Id: demo-1` and greps the log for it, printing the matching lines in order (access line, handler lines, outgoing call).
10. Write `docs/correlation.md` (half a page): header name, validation rule, where the id appears (logs, response header, error body, outgoing calls, jobs), and the "wrong id" troubleshooting tip.

**Acceptance criteria**

```bash
curl -s -D - -o /dev/null -H 'X-Request-Id: demo-1' localhost:3000/v1/orders/nope -H "Authorization: Bearer $TOKEN" | grep -i x-request-id    # x-request-id: demo-1
grep -c '"reqId":"demo-1"' app.log                           # at least 2 (handler lines and the access line)
curl -s -H 'X-Request-Id: bad id with spaces' -D - -o /dev/null localhost:3000/v1/health/live | grep -i x-request-id    # a generated UUID, not the bad value
npm test                                                     # the concurrency test, the header test and the queue tests pass
node -e "console.log(typeof require('node:async_hooks').AsyncLocalStorage.snapshot)"    # function
```

<details>
<summary>Solution notes</summary>

- **Why mutate `userId` in the store object.** `run` binds the *object reference*; assigning a field after authentication is seen by every later read in that request. Do not replace the object (`enterWith`) or later code in other branches may not see it.
- **Why the middleware must be first.** Anything earlier (a logger line, a body-parser error) would have no context; and `run(store, next)` only covers code downstream of `next`.
- **`express.json()` and context.** In my experiment the body parser reads the stream through events and the context was still correct afterwards, because the events were created inside the `run`. A case that can break it: reading the request body in a stream created *outside* the `run` (a stream passed in from a different request).
- **Pools.** If log lines from inside a database callback show the wrong id, wrap the call: `const bound = AsyncResource.bind(callback)` before passing it, or call the driver from inside an `async` function that `await`s (context follows `await`).
- **Tests.** Isolation tests need real concurrency: random delays and `Promise.all`; a sequential loop proves nothing.
- **Multiple processes.** ALS is per process; across services you need the header (or `traceparent`) to carry the id. Across a queue you need a field in the payload.
- **Do not use ALS for everything.** It hides dependencies; use it for cross-cutting, read-mostly context (ids, tenant, locale), and keep business inputs as explicit parameters.
- **`AsyncLocalStorage` and tracing.** OpenTelemetry's Node SDK uses the same mechanism to carry the current span; Day 82 shows how your own context and the trace context coexist.

</details>

## Pitfalls

- **Module-level "current request" variables.**
- **Creating the context too late** (after the logger or the body parser), leaving early lines without an id.
- **Trusting an incoming id blindly**: unbounded length, odd characters, or an id reused to impersonate another request's logs.
- **Assuming context survives every boundary**: queues, pools, emitters and cached promises may run callbacks in another request's context (the **wrong id** is worse than none).
- **`enterWith` in middleware**, leaking the store into code that runs after the request.
- **Replacing the store object** instead of mutating a field, so earlier branches do not see updates.
- **Putting large or sensitive objects in the store**, or business inputs that belong in parameters.
- **Forgetting outgoing calls and jobs**, so the trail stops at the first hop.
- **Testing isolation sequentially**, which cannot show a leak.
- **Different header names in different services** (`X-Request-Id`, `X-Correlation-Id`, `traceparent`); pick one convention and document it.
- **Relying on ALS across process boundaries** (it is in-process only).
- **Ignoring the cost in hot paths** without measuring; it is tiny today, but measure on your Node version.

## Interview corner

**1. [J] What is a correlation id and why add one?**
A unique id attached to a request and propagated through logs, responses, downstream calls and jobs, so all log lines and events for one request can be found together. It turns "something failed around 14:03" into one searchable thread.
*Follow-up: where does it come from?* The edge generates it or accepts a validated one from the caller, and every service forwards it.

**2. [M] What is `AsyncLocalStorage` and how would you use it in Express?**
A Node API that stores data bound to an asynchronous execution flow. A first middleware calls `als.run({ reqId }, next)`; any code later in that request, however many `await`s or timers deep, can call `getStore()` and read the id. It replaces passing `req` or a logger through every function.
*Follow-up: why not a global variable?* Concurrent requests would overwrite each other.

**3. [M] Where does AsyncLocalStorage context get lost or mixed up?**
When a callback is executed from a shared queue, pool or event emitter that was started by a different request, it can run in that other request's context; code that does not use promises and `await` end to end, and some libraries, can break the chain. Fix by binding at the boundary (`AsyncResource.bind`) or capturing a snapshot, and by testing with concurrent requests.
*Follow-up: why is a wrong context worse than none?* It produces confident but false correlation.

**4. [M] What is the difference between `run` and `enterWith`?**
`run(store, fn)` scopes the store to `fn` and its async descendants and restores the previous store afterwards; `enterWith` changes the store for the remainder of the current execution with no automatic exit, which can leak into unrelated code. Prefer `run`.
*Follow-up: when is `enterWith` justified?* When you cannot wrap the code in a callback and you control the whole execution.

**5. [M] How do you correlate a request with the background job it creates?**
Store the request id in the job payload (`parentRequestId`), and in the worker start a new context with the job id and the parent id; both appear in every log line, so the two threads can be joined by one id.
*Follow-up: why not reuse the request id as the job's id?* A request can create several jobs, and jobs can be retried; they need their own identity.

**6. [M] Does AsyncLocalStorage hurt performance?**
Slightly: in my measurements reading the store costs a few nanoseconds, entering a context tens of nanoseconds, and async function chains got about 3% slower; the cost depends on the Node version, so measure.
*Follow-up: what costs more in logging with a mixin?* Building the extra object per line.

**7. [S] Design end-to-end tracing across an API gateway, three Node services and a queue worker.**
Generate or accept a trace id at the gateway (`traceparent`), propagate it in HTTP headers and message properties, carry it through each process with `AsyncLocalStorage`, attach it to every log line and error, use OpenTelemetry to create spans around inbound requests, outbound calls, database queries and job handling, export to a collector and a tracing backend, sample sensibly, and link logs to traces by id; ensure libraries preserve context (bind at pools and queues) and test propagation with an integration test that sends one request through everything and asserts the same id in each service's logs.
*Follow-up: what breaks propagation in practice?* Callbacks from pools and batchers, third-party clients that drop headers, and message systems where the id is not in the payload.

## In a real codebase

This service has no correlation ids today: a search of `src/` finds no `AsyncLocalStorage`, no `x-request-id` or `traceparent` handling, and [src/middlewares/request-logger.ts](../../../../src/middlewares/request-logger.ts) is `pinoHttp({ logger })`, so `req.id` is `pino-http`'s default incrementing integer (I measured `1, 2` for two requests), which is unique only within one process run and meaningless across restarts, replicas or the gateway in front. The error response has no `requestId` field at all (the envelope is `{ error: { message, code, details? } }`, CLAUDE.md §8), so a user who reports an error cannot quote an id that finds the log line, and the error handler logs with the module-level logger, so its line has no id either.

The architecture makes the case for today's plumbing. The service sits behind an API gateway (CLAUDE.md §7) that already authenticates every call, so the cheapest design is to **accept the gateway's id** (an `X-Request-Id` or `traceparent` header, if the gateway sends one; the repository does not show that) and fall back to a generated UUID; the outgoing calls are made by several hand-written clients (`fipiran-client`, `seba-client`, `market-maker-http`, `ifb-client`, the gRPC wrappers) that would each gain one line (`x-request-id` or gRPC metadata), and the Temporal worker is a separate process whose activities could start their own context with `workflowId`/`runId` as the correlation fields (Temporal already provides stable ids for a run). The long sync pipelines (CLAUDE.md §6) are exactly where "which run did this line belong to?" is hardest to answer from flat logs, which makes a per-activity `runWithContext({ reqId: 'sync:' + runId })` the most valuable first use here, before any HTTP concern.

## Further reading

- Node.js documentation, `AsyncLocalStorage` (`run`, `enterWith`, `snapshot`) and `AsyncResource.bind`: https://nodejs.org/api/async_context.html
- W3C Trace Context (`traceparent`, `tracestate`): https://www.w3.org/TR/trace-context/
- pino documentation, `mixin`: https://getpino.io/#/docs/api?id=mixin-function
- OpenTelemetry JavaScript, context and propagation: https://opentelemetry.io/docs/languages/js/propagation/
- The Twelve-Factor App, XI. Logs: https://12factor.net/logs

Next: [Day 80: health checks and graceful shutdown](day-080-health-and-graceful-shutdown.md)
