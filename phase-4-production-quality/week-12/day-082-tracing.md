# Day 82: Distributed tracing with OpenTelemetry

**Day 82 · Phase 4: Production quality · Week 12 · Level: Mid → Senior**

## Goal

By the end of today you can:

- explain what a **trace**, a **span**, **context propagation** and **sampling** are, and read the `traceparent` header;
- set up the OpenTelemetry SDK in a Node **ESM** service so that incoming requests, Express routes, outgoing HTTP and `fetch` calls become spans of one trace, and know exactly what breaks when the load order is wrong;
- add manual spans with attributes, errors and status, and carry a trace through a queue by hand;
- put `trace_id` into every log line (Day 78) so a slow trace leads to its logs;
- choose a sampling strategy, estimate its cost and keep sensitive data (query strings, host details) out of exported spans.

## Recall (10 min)

1. (Day 79) How does `AsyncLocalStorage` keep a request id readable after an `await`, and what do you do when a callback runs from a hand-written queue?
2. (Day 78) Which log fields let you find every line of one request, and which of them could now be replaced by the trace id?
3. (Day 81) Why must a metric label never contain a user id, and where do per-request details go instead?

<details>
<summary>Answers</summary>

1. The value lives in an asynchronous context created by `als.run()` that follows every promise and timer created inside it. For a hand-written queue, capture the context with `AsyncResource.bind` (or `AsyncLocalStorage.snapshot`) when the callback is stored and run the callback through it.
2. The request id (and the logger's `err` key for the error). The trace id plays the same role across **several services**; many teams log both, or use the trace id as the request id.
3. Every distinct label combination is a separate time series, so an unbounded value makes the series count explode. Per-request detail belongs in logs (found by request or trace id) and in traces.

</details>

## Concept (25 min)

> Run today on Node 22.20 with Express 5.3 and these packages (the versions npm installed): `@opentelemetry/api` 1.10.0, `@opentelemetry/sdk-node` 0.302.0, `@opentelemetry/sdk-trace` 3.1.2, `@opentelemetry/exporter-trace-otlp-http` 0.302.0, `@opentelemetry/instrumentation-http` 0.302.0, `@opentelemetry/instrumentation-express` 0.74.1, `@opentelemetry/instrumentation-undici` 0.36.1, `@opentelemetry/resources` 3.1.2. Two Express services in one process called each other over HTTP and `fetch`, with the test client in a **separate process** so only the application's own spans were recorded. The OTLP exporter sent real requests to a small collector I wrote (it printed what it received). **Jaeger and an OpenTelemetry Collector were not run** (no Docker session was used); the compose and collector settings below come from their documentation.

> Verify: the OpenTelemetry JavaScript SDK is changing quickly and its API differed from older tutorials in the versions above (the `sdk-trace-base` package became `sdk-trace`, span processors take an options object, resources are built with `resourceFromAttributes`). Check the current documentation and the changelog of every package before copying code from a blog post. Also check whether `--experimental-loader` versus `module.register` is still the recommended ESM setup.

### Why a third signal

Metrics (Day 81) say that p99 doubled. Logs (Day 78) say what happened in one process. Neither says **where one slow request spent its 2.4 seconds** across the API, the database, a cache, another service. A trace answers that: it is the tree of timed operations a single request caused, in every service it touched.

### Vocabulary

- **Span**: one timed operation (an incoming request, a database query, an outgoing HTTP call, a function you chose). It has a name, start and end time, a **kind**, **attributes** (key/values), **events** (timestamped notes such as an exception), a **status** (`UNSET`, `OK`, `ERROR`) and a **parent**.
- **Trace**: all spans sharing one 16-byte **trace id**; they form a tree through the parent links.
- **Span kinds**: `SERVER` (handling an incoming request), `CLIENT` (making an outgoing request), `INTERNAL` (work inside the process), `PRODUCER`/`CONSUMER` (queues).
- **Context propagation**: the trace id and the current span id must travel with the request. In-process, the SDK keeps them in the current context, which Node implements with `AsyncLocalStorage` (the same mechanism as Day 79). Between processes they travel in a header, `traceparent` (W3C Trace Context).
- **Sampling**: deciding which traces to record, because recording everything is expensive.

The header, measured on a call from service A to service B:

```text
traceparent: 00-1f9f2809bc9a1490f275d6a2d3371f3b-426b56513e36386c-01
             |  |                                |                |
             |  trace id (32 hex)                span id of the     flags: 01 = sampled
             version                             caller's CLIENT span
```

B creates its `SERVER` span with that trace id and with the span id as **parent**; that is how a tree across services is rebuilt without a shared clock or database.

### The pieces

```text
your code ──> OpenTelemetry API (@opentelemetry/api: trace.getTracer, startActiveSpan)
                │
                ▼
          SDK (sampler, span processors, resource) ── instrumentations patch http, express, undici
                │ batches spans
                ▼
          exporter (OTLP over HTTP) ──> Collector (optional) ──> backend (Jaeger, Tempo, a vendor)
```

The **API** package is safe to import anywhere (a no-op when no SDK is installed); the **SDK** is started once at process start. **Instrumentations** are patches that create spans for libraries without changing your code. **OTLP** is the standard wire format; the backend is replaceable.

### Setting it up: what the measurements say

I ran the same two-service app with three setups.

**1. Nothing but the SDK and a plain `--import`** (`node --import ./tracing.mjs app.mjs`, application modules imported statically):

```text
SERVER  GET                  (span name has no route)
CLIENT  GET                  (http.get call)
SERVER  GET                  (the second service)
```

HTTP spans and propagation work, but there is **no `http.route`, and the span name is just `GET`**: the Express instrumentation did not apply, so you cannot group traces by route.

**2. With the ESM loader hook** (`node --import ./register.mjs --import ./tracing.mjs app.mjs`, where `register.mjs` calls `module.register('@opentelemetry/instrumentation/hook.mjs', import.meta.url)`; the older flag `--experimental-loader=@opentelemetry/instrumentation/hook.mjs` gave the same result):

```text
444171 parent=-      SERVER   GET /v1/orders/:id    53.0 ms
04fd82 parent=444171 INTERNAL request handler       50.9 ms     (http.route=/v1/orders/:id)
523c77 parent=04fd82 CLIENT   GET                   43.4 ms     (fetch to the second service)
b7c5ad parent=523c77 SERVER   GET /stock/:sku       34.9 ms
82146a parent=b7c5ad INTERNAL request handler       35.0 ms
706582 parent=82146a INTERNAL db.query stock        30.2 ms     (my manual span)
```

The names are now route patterns and the whole tree, across both services, is one trace. In ESM the loader hook is required for the Express instrumentation; CommonJS applications patch `require`.

**3. `fetch` is a separate instrumentation.** Without `@opentelemetry/instrumentation-undici`, the same app produced **only** `SERVER GET /v1/orders/:id` and its handler; the `fetch` call created no `CLIENT` span, **no `traceparent` header was sent** (service B saw `null`), and B started a new, unrelated trace. Node's `fetch` is built on `undici` and is not covered by the `http` instrumentation. In a codebase that uses `fetch`, a missing instrumentation silently splits every trace in two.

One more observation, honestly reported: in my first run, calling `http.get` through an ESM `import http from 'node:http'` with the loader hook produced **two** `CLIENT` spans per call (one a child of the other). I did not investigate the cause (it could be both an ESM-export patch and the CommonJS patch applying to the same call); `fetch` with the undici instrumentation did not show it. If you see doubled client spans, test your own HTTP client path before trusting the numbers.

> Verify: the doubled `http.get` client spans under the ESM hook (cause not established); the behaviour of newer instrumentation versions.

### Sampling (measured)

Recording every span costs CPU, network and storage. The usual rule is **parent-based sampling**: the first service decides (a ratio, say 10%), every other service follows the `sampled` flag in `traceparent`. With `ParentBasedSampler({ root: TraceIdRatioBasedSampler(0.1) })`:

```text
ratio  requests  traces recorded   traces with BOTH services
1.0       500        500                 500
0.1     2,000        191 (9.6%)          191   <- never a half trace
0.0       500          0                   0
```

Every recorded trace is complete; a 10% sample never produces a trace with one service missing. Two caveats:

- **Head sampling decides before the request runs**, so it cannot say "keep the slow or failed ones". Keeping all errors and slow traces requires **tail sampling**, which lives in a Collector that buffers whole traces (from its documentation; not run).
- **An incoming `traceparent` is honoured.** I sent a request with a made-up `traceparent` carrying `sampled=01`: the service continued that trace id and set the caller's span as the root's parent. Anybody who can reach the service can therefore **force sampling** and choose trace ids. For a public API, decide whether to trust incoming trace headers at the edge (a gateway, or ignoring them for requests from outside), and rate-limit regardless.

### What it costs (measured)

Creating a span in a loop (200,000 iterations, one attribute, in-memory exporter, Node 22.20):

```text
SDK not started       :   25 ns per span  (the API returns a no-op span)
sampler says "drop"   :  627 ns per span
recorded + exported   : 3,781 ns per span (this includes a Simple processor that stores the span)
```

A request with 10 spans costs on the order of tens of microseconds of CPU when sampled, a small fraction of a typical request (hundreds of microseconds to milliseconds). I also tried a throughput comparison with and without the SDK; the load generator was the bottleneck (about 1,400–1,500 requests per second in every configuration, differences within the noise), so **I make no claim about request-rate overhead**; measure with your own load test (Day 92). Use the `BatchSpanProcessor` (which exports in the background in batches) in production, never the `SimpleSpanProcessor`.

### What leaks into spans (measured)

With default settings, a request to `/v1/search?email=a@b.com&token=SECRET123&page=2` produced:

```text
SERVER  url.query = "email=a%40b.com&token=SECRET123"      http.route = "/v1/search"
CLIENT  url.full  = "http://127.0.0.1:…/v1/search?email=a@b.com&token=SECRET123"
```

The **query string is exported in full** (as `url.query` and inside `url.full`) and the `Authorization` header was not captured. Secrets and personal data in query strings (reset tokens, emails, API keys) are the typical leak. I removed them with a small span processor registered **before** the exporting processor, which edits the attributes in `onEnd`; the exported values became `email=[redacted]&token=[redacted]&page=2`. The default **resource attributes** also export host and process details (host name, host id, OS, process id, the command that started the process, the OS user name): useful for operations, but think before sending them to a third-party backend.

### Linking traces and logs (measured)

A pino `mixin` that reads the active span puts the ids on every line (Day 78/79):

```text
{"level":30,"trace_id":"2a524dce6d2bfe15faca497bc65d92a3","span_id":"b9bab3162145a945","trace_flags":1,"orderId":"9","msg":"order loaded"}
{"level":30,"msg":"outside any request"}
```

From a slow trace in the backend you search the logs for the `trace_id`; from an error log you open the trace. Lines emitted outside a request carry no ids, as expected.

### Carrying a trace through a queue by hand

Instrumentations cover HTTP; nothing covers *your* queue. The pattern is to **inject** the context into the job and **extract** it in the worker:

```text
carrier: {"traceparent":"00-e1d36297ebddc8425c9006ad8040206e-8175d2522b17c497-01"}
same trace: true; the "process job" span's parent is the "enqueue" span: true
```

Day 85 uses this for BullMQ jobs; a worker's span is usually a **link** or a child of the producer's span (a child makes the trace long if the job waits a day; a link keeps traces separate but connected).

## Code (20 min)

### Start the SDK before anything else

```ts
// src/tracing.ts: loaded with `node --import ./dist/register.js --import ./dist/tracing.js dist/server.js`
import { NodeSDK } from '@opentelemetry/sdk-node';
import { BatchSpanProcessor, ParentBasedSampler, TraceIdRatioBasedSampler, type ReadableSpan } from '@opentelemetry/sdk-trace';
import { OTLPTraceExporter } from '@opentelemetry/exporter-trace-otlp-http';
import { HttpInstrumentation } from '@opentelemetry/instrumentation-http';
import { ExpressInstrumentation } from '@opentelemetry/instrumentation-express';
import { UndiciInstrumentation } from '@opentelemetry/instrumentation-undici';
import { resourceFromAttributes } from '@opentelemetry/resources';

const SECRET_QUERY = /(^|&)(token|key|email|password|code|secret|signature)=[^&]*/gi;
const scrub = (value: string): string => value.replace(SECRET_QUERY, '$1$2=[redacted]');

// Must run BEFORE the exporting processor: it edits span attributes when a span ends.
class RedactingProcessor {
  onStart(): void {}
  onEnd(span: ReadableSpan): void {
    const attrs = span.attributes as Record<string, unknown>;
    for (const key of ['url.query', 'url.full', 'http.url', 'http.target']) {
      if (typeof attrs[key] === 'string') attrs[key] = scrub(attrs[key]);
    }
  }
  forceFlush(): Promise<void> { return Promise.resolve(); }
  shutdown(): Promise<void> { return Promise.resolve(); }
}

const enabled = process.env.OTEL_ENABLED === 'true';
const ratio = Number(process.env.OTEL_SAMPLE_RATIO ?? '0.1');

export const sdk = new NodeSDK({
  resource: resourceFromAttributes({
    'service.name': process.env.OTEL_SERVICE_NAME ?? 'stockroom-api',
    'service.version': process.env.APP_VERSION ?? 'dev',
    'deployment.environment.name': process.env.NODE_ENV ?? 'development',
  }),
  sampler: new ParentBasedSampler({ root: new TraceIdRatioBasedSampler(ratio) }),
  spanProcessors: [
    new RedactingProcessor(),
    new BatchSpanProcessor({
      exporter: new OTLPTraceExporter({ url: process.env.OTEL_EXPORTER_OTLP_TRACES_ENDPOINT ?? 'http://localhost:4318/v1/traces' }),
      scheduledDelayMillis: 2000,
    }),
  ],
  instrumentations: [
    new HttpInstrumentation({
      // Probes and scrapes every few seconds would fill the backend with noise.
      ignoreIncomingRequestHook: (req) => ['/health/live', '/health/ready', '/metrics'].includes(req.url ?? ''),
    }),
    new ExpressInstrumentation(),
    new UndiciInstrumentation(), // required for fetch(); without it traces break at every fetch call
  ],
});

if (enabled) sdk.start();
```

```ts
// src/register.ts: lets the ESM loader hook patch express (the instrumentation cannot do it otherwise)
import { register } from 'node:module';
register('@opentelemetry/instrumentation/hook.mjs', import.meta.url);
```

Add the SDK shutdown to the closers of Day 80 (`await sdk.shutdown()` last, so the final batch of spans is flushed). Keep `OTEL_ENABLED=false` in tests and local runs without a backend, so the test suite does not need a collector.

### A manual span helper

```ts
// src/lib/tracing.ts
import { SpanStatusCode, trace } from '@opentelemetry/api';

const tracer = trace.getTracer('stockroom');

export async function withSpan<T>(name: string, attributes: Record<string, string | number | boolean>, fn: () => Promise<T>): Promise<T> {
  return tracer.startActiveSpan(name, { attributes }, async (span) => {
    try {
      return await fn();
    } catch (error) {
      span.recordException(error as Error);
      span.setStatus({ code: SpanStatusCode.ERROR, message: (error as Error).message });
      throw error;
    } finally {
      span.end();
    }
  });
}

// usage inside OrdersService (through an injected wrapper, so unit tests need no SDK):
//   await withSpan('orders.reserve_stock', { 'stockroom.sku_count': items.length }, () => this.reserve(items));
```

Unlike metric labels (Day 81), span attributes may hold per-request values such as an order id or a SKU, because a trace describes one request and nothing is aggregated by them. They must still never hold secrets, tokens, full request bodies or personal data. The code of `tracing.ts` and `withSpan` was type-checked with `tsc --strict` (module `NodeNext`) against the installed packages and the JavaScript equivalents were run; the TypeScript was not executed.

### Trace ids in logs

```ts
// src/lib/logger.ts (excerpt, Day 78): add the active span to every line
import { trace } from '@opentelemetry/api';
export const logger = pino({
  mixin() {
    const ctx = trace.getActiveSpan()?.spanContext();
    return ctx ? { trace_id: ctx.traceId, span_id: ctx.spanId } : {};
  },
});
```

### Through a queue (preview of Day 85)

```ts
import { context, propagation, ROOT_CONTEXT, trace } from '@opentelemetry/api';

// producer
const carrier: Record<string, string> = {};
propagation.inject(context.active(), carrier);
await queue.add('order-confirmation', { orderId, trace: carrier });

// worker
const parent = propagation.extract(ROOT_CONTEXT, job.data.trace);
await trace.getTracer('stockroom').startActiveSpan('process order-confirmation', {}, parent, async (span) => {
  try { await handle(job); } finally { span.end(); }
});
```

### Jaeger for local development (compose; not run)

```yaml
# docker-compose.override.yml (excerpt)
services:
  jaeger:
    image: jaegertracing/all-in-one:latest   # pin a tag in your own file
    ports:
      - "16686:16686"   # UI
      - "4318:4318"     # OTLP over HTTP
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
```

> Verify: the Jaeger image name, the ports and whether OTLP is enabled by default depend on the Jaeger version (the project moved to a new major version); read the Jaeger "Getting started" page and pin the tag.

## Build (20 min)

**Goal:** One order request in Stockroom is a single trace that shows the route, the database, Redis and any outgoing call, and its logs can be found by `trace_id`.

**Steps**

1. Install the packages (the exact set in the lesson). If `npm` reports an `ERESOLVE` peer conflict between `@opentelemetry/api` and `@opentelemetry/sdk-trace-base`, note that the SDK's own packages are the source of truth: import the processors and samplers from `@opentelemetry/sdk-trace` as in `tracing.ts` and **do not install `sdk-trace-base` separately**; this is what I met on the day.
2. Create `src/tracing.ts` and `src/register.ts`; change the `start` script and the Dockerfile `CMD` to `node --import ./dist/register.js --import ./dist/tracing.js dist/server.js`. Keep `dev` working (`tsx --import ./src/register.ts --import ./src/tracing.ts src/server.ts`; confirm it on your machine).
3. Add `jaeger` to compose, set `OTEL_ENABLED=true` locally, send `GET /v1/products/1` and `POST /v1/orders`, and open the Jaeger UI at `localhost:16686`. Find the order trace and check: the root span is named `POST /v1/orders`, an Express handler span exists, and `http.route` is the pattern.
4. **Break it on purpose, three ways**, and note the symptom of each in `notes/day-082.md`: (a) start without `register.js` (what happens to span names?); (b) remove `UndiciInstrumentation` and call an external service with `fetch` (does the downstream see `traceparent`?); (c) import `express` in a file that is loaded before `tracing.ts`.
5. Add `withSpan` around the order transaction and the Redis cache lookup of Day 51 and wrap errors correctly. Add a test that `withSpan` rethrows, ends the span and sets `ERROR` status (use the SDK's in-memory exporter in the test, enabled only in that file).
6. Add the `mixin` to the logger and confirm that every log line of a traced request carries the `trace_id`, and that a log line from the shutdown routine carries none.
7. Test the redaction: request `/v1/products?token=abc&page=2` and verify in the UI that the span shows `token=[redacted]`. Add a unit test of `scrub` with six inputs, including an empty string and a `token` appearing as a substring of another key (`tokens=1`: decide whether it should match, and make the regex do what you decided).
8. Set `OTEL_SAMPLE_RATIO=0.1`, send 200 requests, and count traces in the UI or by counting server spans in a test exporter; compare with 20.
9. Decide the **trust policy for incoming `traceparent`** on the public API in two sentences and add it to `docs/operations.md`.
10. Write a 5-line note on "what to look at first in a slow trace": the longest span, gaps between children (time spent in the service itself), many short repeated spans (an N+1 query, Day 40), a span that retries.

**Acceptance criteria**

```bash
docker compose up -d jaeger postgres redis
OTEL_ENABLED=true npm start &
curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{"items":[{"sku":"ABC","qty":1}]}'
# Jaeger UI: one trace containing POST /v1/orders, an express handler span, orders.reserve_stock, and a Redis or DB span
grep -c '"trace_id"' app.log                       # > 0, and every line of that request has the same trace_id
curl -s 'localhost:3000/v1/products?token=abc'     # the span shows token=[redacted]
npm test                                           # withSpan and scrub tests pass, with OTEL_ENABLED unset
```

<details>
<summary>Solution notes</summary>

- **Why load order matters.** Instrumentations patch a module when it is first loaded. In CommonJS that is `require`; in ESM the loader hook (`module.register`) intercepts imports. A module imported **before** the hook or the SDK started is not patched, which is why the SDK file must be the first thing Node runs (`--import`), not the first line of `server.ts` (static imports are hoisted and evaluated in order of dependency, so an import in the middle of a file does not control timing).
- **What `http.route` gives you.** The Express instrumentation fills the route pattern after routing; the span name changes from `GET` to `GET /v1/orders/:id`. Group by it in the backend; never by `url.path`.
- **Where traces break.** Any hop that does not forward `traceparent`: `fetch` without undici instrumentation, a queue, a message bus, a gRPC client without its instrumentation (outside today's package list), a third-party SDK that creates its own HTTP agent. In the UI, the symptom is two traces that should be one.
- **Span names and attributes.** Name spans by operation (`orders.reserve_stock`), never by id. Put the id in an attribute. Use the standard attribute names when they exist (`http.route`, `db.system`).
- **Errors.** `recordException` adds an event with the stack; `setStatus(ERROR)` marks the span red in the UI. An HTTP `5xx` marks the server span as an error by itself; a handled `4xx` does not.
- **Resource attributes.** Set `service.name` (required for a usable UI), `service.version` (to see which release a slow trace belongs to) and the environment. The default detectors add host and process details; remove them in a regulated environment or by setting `OTEL_NODE_RESOURCE_DETECTORS` (from the documentation; not run).
- **Sampling in practice.** Start with parent-based 10% (or lower at high volume) and add tail sampling in a Collector to keep all errors and slow traces. Without tail sampling, a rare failure is recorded only 10% of the time.
- **Collector.** Sending OTLP straight to the backend is fine locally; production setups put an OpenTelemetry Collector between (batching, retry, redaction, tail sampling, multiple backends) so the application does not need redeploying to change them. Not run today.
- **Environment variables.** The SDK also reads `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_TRACES_SAMPLER` and friends (from the documentation, not tested); decide whether configuration lives in code or in env and do not do both.
- **Windows.** Everything above ran on Windows with Node 22.20; the loader hook behaved the same with `module.register` and with `--experimental-loader` (which prints a warning, hidden here with `--no-warnings`).

</details>

## Pitfalls

- **Starting the SDK from `server.ts`** (or after `express` was imported), so instrumentations never apply and span names are bare `GET`.
- **Forgetting the ESM loader hook** in an ESM project and concluding that "Express is not instrumented".
- **No `undici` instrumentation with `fetch`**, silently splitting traces at every outgoing call.
- **Sampling 100% in production** without measuring cost and storage, or sampling at every service independently (half traces).
- **Trusting incoming `traceparent` from the internet**, letting callers force sampling.
- **Exporting query strings, headers or bodies** with tokens or personal data; **default resource attributes** to a third party without thinking.
- **`SimpleSpanProcessor` in production** (an export per span); **no `sdk.shutdown()`**, losing the last spans on exit.
- **Spans named with ids** (`GET /v1/orders/123`), making grouping impossible.
- **Spans that are never ended** (a missing `finally`), which leak memory and look infinitely long.
- **Instrumenting probes and `/metrics`**, filling the backend with noise.
- **Treating a trace as a log**: huge numbers of tiny spans in a hot loop cost more than they explain.
- **Relying on a trace to explain a metric alert without a bridge** (exemplars, `trace_id` in logs), so nobody can navigate from signal to signal.

## Interview corner

**1. [J] What is a trace and what is a span?**
A trace is the record of everything one request caused across services; a span is one timed operation in it, with a name, times, attributes, status and a parent. Spans form a tree through parent ids and share one trace id.
*Follow-up: what is the span kind for an incoming request?* `SERVER`; an outgoing call is `CLIENT`.

**2. [M] How does a trace continue from one service to another?**
The calling service injects the W3C `traceparent` header (version, trace id, caller's span id, flags) into the outgoing request; the called service extracts it and creates its server span with that trace id and parent. The sampled flag travels in the same header.
*Follow-up: what happens when a `fetch` call is not instrumented?* No header is sent, so the downstream service starts a new trace and the two halves cannot be joined.

**3. [M] Why must the OpenTelemetry SDK start before your application code, and what changes in ESM?**
Instrumentations patch modules when they are loaded, so a module loaded earlier is not instrumented. CommonJS patches `require`; ESM needs a loader hook registered with `module.register` or `--experimental-loader`, loaded through `--import` before the application.
*Follow-up: how would you notice it is wrong?* Span names are `GET` instead of `GET /route`, `http.route` is missing, no Express spans.

**4. [M] How do you decide a sampling strategy?**
Head sampling (parent-based ratio) is cheap and simple: the first service decides and the others follow, so traces are complete. It cannot keep "all errors and slow requests"; that needs tail sampling in a Collector, which buffers traces until they finish. Sample low in high-volume services, 100% in development.
*Follow-up: what risk comes with honouring an incoming sampled flag?* A caller can force sampling and inflate cost; decide at the edge whether to trust external trace headers.

**5. [M] How do you correlate logs and traces?**
Put the active span's trace id and span id into every log line (a logger mixin that reads the active span through the context) and search the log system by `trace_id`; the reverse path is an error log carrying the id that opens the trace.
*Follow-up: how does the active span reach the logger without being passed around?* Through the context, stored in `AsyncLocalStorage` by the SDK's context manager.

**6. [M] What sensitive data can leak through tracing, and how do you prevent it?**
Query strings (`url.query`, `url.full`), headers if captured, SQL statements, request bodies, error messages, and resource attributes about hosts and users. Prevent by choosing what instrumentations capture, scrubbing attributes in a processor or in the Collector, and reviewing a sample of real spans before sending to a third party.
*Follow-up: where is the best place to redact?* In the Collector when you have one (one place, no redeploys); otherwise in an in-process processor placed before the exporter.

**7. [S] Users report slow orders but no error. Metrics show p99 up. How do you use a trace?**
Filter traces by route and duration, open a slow one, find the longest span and the gaps between children (time in the service itself, such as CPU work blocking the loop), look for many repeated short spans (N+1) or a retry pattern, compare with a fast trace, then follow the `trace_id` into the logs for detail. Confirm with the metric that the fix moves p99, and consider tail sampling so slow traces are always kept.
*Follow-up: the slow traces are not in the backend. Why?* Head sampling dropped them (a rare tail event at 10% sampling), the sampled flag was dropped by a hop that does not propagate, or the exporter's queue overflowed under load.

## In a real codebase

This repository has no tracing: no `@opentelemetry` package, no request id and no `AsyncLocalStorage` (searched in `src/` and `package.json`). A request here fans out in three ways that a trace would show in one picture: the REST handlers in `src/modules/*`, the gRPC calls to MarketDataHub through [src/grpc/call.ts](../../../../src/grpc/call.ts) (which attaches the auth metadata), and outgoing HTTP to external sources. Those HTTP clients use **two different mechanisms**: `fetch` in [src/lib/ifb-client.ts](../../../../src/lib/ifb-client.ts) and [src/lib/market-maker-http.ts](../../../../src/lib/market-maker-http.ts), and Node's `http`/`https` modules in [src/lib/http-get.ts](../../../../src/lib/http-get.ts) and [src/lib/seba-client.ts](../../../../src/lib/seba-client.ts) (the file's own comment says `fetch` cannot ignore certificate errors without `undici`). Tracing them needs both the `undici` and the `http` instrumentations, which is the situation measured above. The gRPC calls would need a gRPC instrumentation, which is **not** in today's package list and was not evaluated.

The Temporal worker ([src/temporal/](../../../../src/temporal)) is a separate process with its own flow of work: HTTP request, then a schedule, then activities. Whether a trace should connect the REST call that triggers a sync (`/api/admin/sync/*`) with the workflow it starts is a design decision; the Temporal SDK ships OpenTelemetry interceptors for this, but I did not check their current names and options, so confirm in the Temporal documentation before using them. For a read-heavy API with in-process memoization (`analytics-core/analytics-cache.ts`), the first thing a trace would show is the difference between a cold request (many spans: a large database read) and a warm one (one short span), which is the "6 hour memo" behaviour described in `CLAUDE.md` seen request by request. Also note the privacy angle in this repository: the analytics routes take filter parameters in the query string, which an unconfigured tracer would export; the redaction processor above is not optional there. No change was made to this repository.

## Further reading

- OpenTelemetry documentation, "Getting started: Node.js" and "Instrumentation: JavaScript": https://opentelemetry.io/docs/languages/js/
- OpenTelemetry JavaScript documentation, "ECMAScript Modules (ESM) instrumentation": https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/esm-support.md
- W3C Trace Context specification (`traceparent`, `tracestate`): https://www.w3.org/TR/trace-context/
- OpenTelemetry documentation, "Sampling" (head and tail): https://opentelemetry.io/docs/concepts/sampling/
- OpenTelemetry Semantic Conventions for HTTP spans: https://opentelemetry.io/docs/specs/semconv/http/http-spans/
- Jaeger documentation, "Getting started": https://www.jaegertracing.io/docs/latest/getting-started/
- Node.js documentation, `module.register()`: https://nodejs.org/api/module.html#moduleregisterspecifier-parenturl-options

Next: [Day 83: server timeouts behind a load balancer](day-083-server-timeouts.md)
