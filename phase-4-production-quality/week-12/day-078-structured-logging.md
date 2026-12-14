# Day 78: Structured logging with pino: levels, redaction and child loggers

**Day 78 · Phase 4: Production quality · Week 12 · Level: Mid**

## Goal

By the end of today you can:

- explain why production logs are **structured JSON on stdout**, and configure `pino` with levels, labels, timestamps, a service name and an error serializer;
- use **child loggers** to attach request and module context, and write log calls that are searchable (`logger.info({ orderId }, 'order placed')`, never string interpolation);
- configure **redaction** correctly (and know what it cannot catch), and choose log levels for requests, errors and background work;
- measure what logging costs and avoid the common mistakes (wrong error key, double logging, expensive arguments).

## Recall (10 min)

1. (Day 68) Which `pino-http` default puts credentials and the gateway identity into logs, and what fixes it?
2. (Day 25) What does the error handler log for a non-`AppError`, and what does the client receive?
3. (Day 23) Where does the request id come from, and what is returned to the caller?

<details>
<summary>Answers</summary>

1. `pino-http` serializes request headers by default (`Authorization`, `Cookie`, `X-User-Info`); add `redact` paths (or a custom `req` serializer) to remove them.
2. The full error with stack and the request id; the client receives the generic `500 INTERNAL_ERROR` envelope.
3. From an incoming `X-Request-Id` header (validated and length-limited) or a generated UUID, and it is echoed in the response header and in error bodies.

</details>

## Concept (25 min)

> Run today with `pino` 10.4 and `pino-http` 11.0 on Node 22.20 and Express 5.3: output formats, child loggers, error serialization, redaction paths, a 200,000-line benchmark and a request-logging middleware with five requests. `pino-pretty` and log shipping were not run.

### Why structured logs

A log line is read by two audiences: a human during development, and a **machine** in production that filters, counts and alerts (`level=error AND service=stockroom-api AND orderId=o-1`). Free text (`"Order o-1 placed by ana for 250"`) cannot be queried reliably; a **JSON object per line** can:

```json
{"level":"info","time":"2026-12-10T23:05:27.863Z","service":"stockroom-api","reqId":"r-1","orderId":"o-1","totalMinor":250,"msg":"order placed"}
```

Rules that follow:

- **Facts go into fields, the message is a constant.** `logger.info({ orderId, totalMinor }, 'order placed')`, not `` logger.info(`order ${orderId} placed`) ``. A constant message can be counted and grouped; fields can be filtered.
- **One event per line, newline-delimited JSON (NDJSON)**, written to **stdout**. The platform (Docker, Kubernetes, systemd, a log agent) collects and ships it; your process does not rotate files or call log services (twelve-factor, Day 33).
- **Never log secrets or personal data** (Day 68): redact known paths, and do not log whole request bodies.
- **A correlation id on every line** that belongs to a request (Day 79) so one request's story can be reassembled across lines and services.

### pino basics (measured)

`pino` is the logger this course uses (the repository uses it too). Default output:

```text
{"level":30,"time":1796943927862,"pid":24996,"hostname":"Dev-08","msg":"hello"}
{"level":30,"time":1796943927862,"pid":24996,"hostname":"Dev-08","orderId":"o1","totalMinor":250,"msg":"order placed"}
```

Levels are **numbers** (`trace` 10, `debug` 20, `info` 30, `warn` 40, `error` 50, `fatal` 60), time is epoch milliseconds, and `pid` and `hostname` are included. A production configuration:

```ts
export const logger = pino({
  level: config.LOG_LEVEL,                                              // 'info' in production, 'debug' locally, 'silent' in unit tests
  base: { service: 'stockroom-api', env: config.NODE_ENV },             // replaces pid/hostname (the platform knows the host)
  timestamp: pino.stdTimeFunctions.isoTime,                             // "2026-12-10T23:05:27.863Z"
  formatters: { level: (label) => ({ level: label }) },                 // "level":"info" instead of 30
  redact: { paths: [...], censor: '[REDACTED]' },
});
```

Measured with that configuration: `{"level":"debug","time":"2026-12-10T23:05:27.863Z","service":"stockroom-api","env":"test","sql":"select 1","msg":"query"}`. The `level` string is friendlier for humans and for log tools that expect names; keep numbers if your tooling prefers them, but be consistent.

**Levels and what they mean**

| Level | Use for | Production default |
| --- | --- | --- |
| `fatal` | the process cannot continue (about to exit) | on |
| `error` | an operation failed and **needs attention**: a 5xx, a failed job after retries, an unexpected exception | on |
| `warn` | something unusual that was handled: a 4xx caused by the client's behaviour at scale, a retry, a slow query, a degraded dependency | on |
| `info` | one line per significant event: request completed, order placed, job finished, server started | on |
| `debug` | diagnostic detail for a developer | off (switch on temporarily) |
| `trace` | very verbose | off |

Two rules: **do not log an error and rethrow it at every layer** (one failure, one error line, at the place that handles it: usually the error middleware or the job runner), and **do not log expected client mistakes at `error`** (a `404` or `422` is a `warn` at most, often `info`), or your error alerts drown.

### Child loggers: context without repetition

`logger.child({ reqId, userId })` returns a logger whose lines all carry those fields; children of children merge them:

```text
{"level":"info",…,"reqId":"r-1","userId":"ana","msg":"start"}
{"level":"info",…,"reqId":"r-1","userId":"ana","module":"orders","items":2,"msg":"placing"}
```

Use children for **request context** (`req.log`, created by `pino-http`), **module names** (`logger.child({ module: 'orders' })` once at module scope), and **job context** (job id, queue). Creating a child is cheap; creating one per log call is wasteful, create it where the context is born.

### Logging errors the right way (measured)

The `err` key has a built-in serializer that records `type`, `message`, `stack` and extra properties such as `code`:

```ts
logger.error({ err }, 'cannot place order');       // "err":{"type":"Error","message":"db down","stack":"Error: db down\n    at …","code":"ECONNREFUSED"}
logger.error(err, 'error as first argument');       // the same
logger.error({ error: err }, 'wrong key');          // "error":{"code":"ECONNREFUSED"}   ← message and stack are LOST
```

The last line is a classic mistake: an `Error`'s `message` and `stack` are not enumerable properties, so under any key other than `err` they vanish from the JSON. Always use `{ err }`. Include context fields next to it (`{ err, orderId }`).

### Redaction (measured)

`redact` removes or masks values at known **paths** before serialization. Facts:

- `redact: { paths, censor: '[REDACTED]' }` masks; `remove: true` deletes the key. With `remove: true` my test log lost `password`, `body.password`, `req.headers.authorization` and the `token` of every element of `users[*].token`, and kept `name` and `accept`.
- `*.password` matches **one level** only: `{ deep: { nested: { password: 'leaks' } } }` was logged in clear. List every realistic path or avoid logging objects whose shape you do not control.
- A secret inside a **message string** or a stringified object is not touched (Day 68).
- Redaction costs time: 3 paths added about 2.3 µs per line in my benchmark (see below).

The most reliable defense is **not logging the thing**: log ids and selected fields, never `req.body`, and for HTTP requests use a custom `req` serializer that picks `id`, `method` and `url` instead of redacting a full header set.

### What logging costs (measured)

200,000 lines of a small object, written to a file on this machine:

| Variant | Total | Per line |
| --- | --- | --- |
| pino to a file, `sync: true` | 883 ms | 4.4 µs |
| pino to a file, `sync: false` (buffered, asynchronous) | 555 ms | 2.8 µs |
| plain `JSON.stringify` + `fs.writeSync` per line | 697 ms | 3.5 µs |
| pino with 3 redact paths, sync | 1352 ms | 6.8 µs |
| level disabled (`debug` while the level is `info`) | 2 ms | 0.01 µs |
| disabled level, but an expensive argument built anyway (`JSON.stringify(...).repeat(5)`) | 42 ms | 0.21 µs |
| the same, guarded by `if (logger.isLevelEnabled('debug'))` | 5 ms | 0.03 µs |

Reading the numbers honestly: on this machine a naive `JSON.stringify` plus a synchronous write was in the same range as pino with a synchronous destination, so pino's advantage here is **features and the asynchronous mode**, not magic. Disabled levels are almost free **if** you do not build expensive arguments (guard them). Asynchronous destinations (`sync: false`) raise throughput and keep the event loop from blocking on slow disks or pipes, at the price of possibly **losing buffered lines when the process crashes**; for most services the default (synchronous `process.stdout`, collected by the platform) is the safer choice, and the volume you log matters far more than the library. A service that logs 20 lines per request at 2,000 requests per second writes 40,000 lines per second: at 4 µs that is 16% of one core before any serialization of larger objects.

### Request logging with `pino-http` (measured)

`pino-http` logs **one line per request, when it finishes** (status, duration), and attaches `req.log`, a child logger carrying the request id, so every line you write in a handler is correlated. Configuration I ran:

```ts
app.use(pinoHttp({
  logger,
  genReqId: (req, res) => { const id = req.headers['x-request-id']?.toString().slice(0, 64) || randomUUID(); res.setHeader('x-request-id', id); return id; },
  autoLogging: { ignore: (req) => req.url?.startsWith('/health') ?? false },        // probes would drown the logs
  customLogLevel: (_req, res, err) => (err || res.statusCode >= 500 ? 'error' : res.statusCode >= 400 ? 'warn' : 'info'),
  serializers: { req: (req) => ({ id: req.id, method: req.method, url: req.url }), res: (res) => ({ statusCode: res.statusCode }) },
  customSuccessMessage: (req, res) => `${req.method} ${req.url} ${res.statusCode}`,
  customProps: (req) => ({ userId: req.headers['x-user'] }),
}));
```

Output for five requests (health, success, 404, throw):

```text
{"level":"info","service":"stockroom-api","req":{"id":"client-id-1","method":"GET","url":"/ok"},"userId":"ana","step":"handler","msg":"inside the handler"}
{"level":"info",…,"req":{"id":"client-id-1",…},"userId":"ana","res":{"statusCode":200},"responseTime":3,"msg":"GET /ok 200"}
{"level":"warn",…,"req":{"id":"091733e3-…","method":"GET","url":"/missing"},"res":{"statusCode":404},"responseTime":1,"msg":"GET /missing 404"}
{"level":"error",…,"err":{"type":"Error","message":"kaboom","stack":"…"},"msg":"unhandled"}
{"level":"error",…,"res":{"statusCode":500},"err":{"message":"failed with status code 500",…},"msg":"request errored"}
```

What this shows:

- The caller's `X-Request-Id` (`client-id-1`) became `req.id` on **every** line of that request, and the generated ids of the other requests are distinct UUIDs; the response carried the id back.
- The health check produced **no line** (`autoLogging.ignore`): 5 requests, 5 log lines.
- The 404 logged at `warn`, the 500 at `error`, by `customLogLevel`.
- **Double logging:** the thrown error produced two `error` lines, one from my error handler (`'unhandled'`, with the real stack) and one from `pino-http` (`'request errored'`, with a synthetic "failed with status code 500" error). Pick one: log the real error in the error handler through `req.log` and make `customLogLevel` return `error` for the status without attaching a second error, or let `pino-http` log and keep the handler silent. Either way, one failure should be one error line.
- Because the custom `req` serializer only keeps `id`, `method` and `url`, no header (and no `Authorization`) can reach the logs; I still keep the `redact` paths as a second layer.

### Where logs go, and development ergonomics

In production write NDJSON to stdout and let the platform ship it. In development raw JSON is hard to read: pipe it through a pretty-printer (`node dist/server.js | npx pino-pretty`; `pino-pretty` is a separate, optional dev tool, not part of the course's library list, and was not run today). Do **not** make the application format differently in production; the same code path should run everywhere, with only the level and the pipeline changing. Disable logging in unit tests (`level: 'silent'`) so the output stays readable, and capture it (a stream) in the few tests that assert on logs.

## Code (20 min)

### The logger module

```ts
// src/lib/logger.ts
import pino from 'pino';
import { config } from '../config/env.js';

export const logger = pino({
  level: config.LOG_LEVEL,                                             // z.enum(['fatal','error','warn','info','debug','trace','silent']).default('info') in env.ts
  base: { service: 'stockroom-api', env: config.NODE_ENV },
  timestamp: pino.stdTimeFunctions.isoTime,
  formatters: { level: (label) => ({ level: label }) },
  redact: {
    paths: ['req.headers.authorization', 'req.headers.cookie', 'req.headers["x-api-key"]', 'req.headers["x-user-info"]', 'res.headers["set-cookie"]',
            '*.password', '*.passwordHash', '*.refreshToken', '*.accessToken', '*.secret', 'config.DATABASE_URL'],
    censor: '[REDACTED]',
  },
});
```

`config` is imported here, so `env.ts` itself cannot use this logger when validation fails (the logger needs a valid config); the one place that must keep `console.error` is the startup validation, before any logger exists.

### Request logging and the error handler

```ts
// src/middlewares/request-logger.ts
import { randomUUID } from 'node:crypto';
import { pinoHttp } from 'pino-http';
import { logger } from '../lib/logger.js';

export const requestLogger = pinoHttp({
  logger,
  genReqId: (req, res) => {
    const incoming = req.headers['x-request-id']?.toString();
    const id = incoming && /^[\w.-]{1,64}$/.test(incoming) ? incoming : randomUUID();      // never trust the header blindly
    res.setHeader('x-request-id', id);
    return id;
  },
  autoLogging: { ignore: (req) => (req.url ?? '').startsWith('/health') || req.url === '/metrics' },
  customLogLevel: (_req, res, err) => (err || res.statusCode >= 500 ? 'error' : res.statusCode >= 400 ? 'warn' : 'info'),
  serializers: { req: (req) => ({ id: req.id, method: req.method, url: req.url }), res: (res) => ({ statusCode: res.statusCode }) },
  customSuccessMessage: (req, res) => `${req.method} ${req.url} ${res.statusCode}`,
  customErrorMessage: (req, res) => `${req.method} ${req.url} ${res.statusCode}`,
});
```

```ts
// src/middlewares/error-handler.ts (the log part)
export const errorHandler: ErrorRequestHandler = (err, req, res, _next) => {
  if (err instanceof AppError) {
    if (err.statusCode >= 500) req.log.error({ err }, 'request failed');           // expected 4xx errors are already visible in the access line
    res.status(err.statusCode).json({ error: { code: err.code, message: err.message, requestId: String(req.id) } });
    return;
  }
  req.log.error({ err }, 'unhandled error');                                       // the one line that carries the stack
  res.status(500).json({ error: { code: 'INTERNAL_ERROR', message: 'Internal server error', requestId: String(req.id) } });
};
```

(`req.id` is typed as `ReqId` by `pino-http`; the cast keeps the envelope's `requestId` a string. Day 79 replaces the id plumbing with `AsyncLocalStorage`.)

### Module loggers and structured events

```ts
// src/modules/orders/orders.service.ts
const log = logger.child({ module: 'orders' });

log.info({ orderId: order.id, customerId, totalMinor, lines: lines.length }, 'order placed');
log.warn({ productId, requested: quantity, available: product.onHand }, 'insufficient stock');
log.debug({ sql, ms }, 'query');                                    // off in production
if (log.isLevelEnabled('debug')) log.debug({ payload: JSON.stringify(big) }, 'import payload');   // guard expensive arguments
```

### Testing log output

```ts
import pino from 'pino';
const lines: Record<string, unknown>[] = [];
const testLogger = pino({ level: 'info', redact: ['password'] }, { write: (l: string) => { lines.push(JSON.parse(l)); } });
testLogger.info({ password: 'hunter2', orderId: 'o1' }, 'x');
expect(lines[0]).toMatchObject({ orderId: 'o1', password: '[Redacted]' });          // pino's default censor text is "[Redacted]"
```

(Pass the logger into the code under test; do not assert on every log line, only on the few that carry operational meaning such as redaction and error logging.)

> Verify: pino's default `censor` text (`[Redacted]`) in your version, and the `pino-http` v11 option names (`genReqId`, `autoLogging.ignore`, `customLogLevel`, `serializers`) which differ slightly from v10 documentation.

## Build (20 min)

**Goal:** Stockroom logs structured JSON with levels, redaction, request context and one error line per failure.

**Steps**

1. Add `LOG_LEVEL` to the validated config (`z.enum([...]).default('info')`) and `.env.example`. Rewrite `src/lib/logger.ts` as above (service name, ISO time, level labels, redaction).
2. Replace `console.*` and interpolated log messages in your code with structured calls (`log.info({ ... }, 'constant message')`). Find them with `grep -rn "console\.\|logger\.\(info\|warn\|error\)(\`" src`.
3. Configure `requestLogger` as above, including health-probe exclusion and the custom levels. Make the error handler log through `req.log` and make sure a thrown error produces **one** `error` line (change `customLogLevel`/messages if you see two).
4. Create module-scoped child loggers for `orders`, `auth` and `stock`. Log: order placed, insufficient stock (warn), login failure (warn, **without** the password or whether the email exists), refresh-token reuse detected (warn with the family id, never the token).
5. **Redaction test.** Write a Vitest test that builds the logger over a capturing stream, logs objects containing `password`, `*.refreshToken` and an `Authorization` header, and asserts nothing sensitive appears in the captured lines (the Day 68 assertion, now permanent). Add a test for the **wrong-key trap**: `logger.error({ error: err })` loses the stack; a lint-style test or code review rule should insist on `{ err }`.
6. **Benchmark your own logger.** Reproduce the 200,000-line measurement for sync file, async file and disabled level on your machine; record the numbers in `notes/day-078.md` and compute what your busiest endpoint would cost in log serialization per second.
7. Run the server, send ten requests (success, 404, 422, 500 through a test route) and read the log: check one line per request, the request id on all lines of a request, level per status, no health lines, and the response header `x-request-id`.
8. Write a short `docs/logging.md`: levels policy, field naming (`reqId`, `userId`, `orderId`; `camelCase`), what never to log, how to raise the level temporarily, and where logs go in each environment.
9. Bonus: add a `pino` `mixin` that adds the current memory `rss` to error-level lines, or a hook that counts logs per level (for metrics on Day 81); measure the added cost.

**Acceptance criteria**

```bash
npm run dev 2>&1 | head -n 5 | jq -c '{level, time, service, msg}'                  # valid JSON lines with level labels and ISO time
curl -s -H 'X-Request-Id: abc-123' -o /dev/null -D - localhost:3000/v1/health/live | grep -i x-request-id    # echoed; and no log line for the probe
curl -s -o /dev/null localhost:3000/v1/orders/nope -H "Authorization: Bearer $TOKEN"; tail -n 2 app.log | jq -c '{level, req, res}'   # warn, status 404, one line
grep -c 'hunter2\|Bearer ' app.log                                                  # 0 (use the password and token from your test run)
LOG_LEVEL=debug npm run dev                                                          # debug lines appear; with the default level they do not
```

<details>
<summary>Solution notes</summary>

- **Why `{ err }` and not `{ error }`.** `pino.stdSerializers.err` is registered under the key `err`; elsewhere an `Error` is serialized as a plain object whose own enumerable properties (`code`) survive and whose `message` and `stack` do not.
- **Double error lines.** `pino-http` logs `request errored` with a synthetic error whenever the response is `>= 500` and `customLogLevel` returns `error`; if your error handler already logs the real error, shorten the access line by returning `info`/`warn` for 5xx and relying on the handler's `error` line, or log nothing in the handler and enrich the access line through `res.err`. Choose one convention and document it.
- **Log level by environment.** `info` in production, `debug` locally, `silent` in unit tests (`LOG_LEVEL=silent` in the test setup), and a way to raise it temporarily without a redeploy (an admin-only route that sets `logger.level`, or a signal handler) for incident debugging.
- **What to log at `info` for requests.** The access line only; business events (order placed, payment captured) get their own constant messages, which become the basis for dashboards.
- **Request ids from clients.** A client-supplied id helps correlation across services; validate length and characters so it cannot inject newlines or huge strings into your logs (JSON escaping prevents forged lines, but size still matters).
- **Do not log full bodies**, even redacted: new fields appear later and nobody updates the redact list. Log what you need by name.
- **`pino-pretty` in development** only: add it as a dev tool in your own project if you want it; production output stays JSON.
- **Async destinations** (`sync: false`) can lose the last buffered lines on a hard crash; for crash diagnostics prefer the default synchronous stdout and fix volume first.

</details>

## Pitfalls

- **String interpolation in messages**, so the same event has a thousand different messages and cannot be grouped.
- **`logger.error({ error })` instead of `{ err }`**, losing the message and stack.
- **Logging and rethrowing at every layer**, producing the same failure ten times; or double logging between the error handler and `pino-http`.
- **Logging expected client errors at `error`**, so alerts fire for ordinary `404`s and `422`s.
- **Secrets and personal data in logs**: bodies, headers, tokens, SQL with literals, full user objects.
- **Relying on `*.password` for nested objects** and assuming redaction is complete.
- **Building expensive log arguments** (stringifying large objects) when the level is disabled.
- **Per-call `logger.child`**, or child loggers that never get the request context.
- **Logging health checks and metrics scrapes**, so real traffic is invisible among them.
- **Different log formats per environment**, so production problems cannot be reproduced locally.
- **Writing logs to files inside containers** (no rotation, lost on restart) instead of stdout.
- **High-cardinality or unbounded fields** in every line (full URLs with ids can be fine, but whole payloads are not), inflating storage cost.
- **No request id**, so lines of one request cannot be reassembled.

## Interview corner

**1. [J] Why use structured (JSON) logging instead of plain text?**
Machines can parse, filter and aggregate fields (by level, request id, user, order), build dashboards and alerts, and correlate across services. Plain text needs fragile regular expressions.
*Follow-up: where should the application write logs?* To stdout, one JSON object per line; the platform collects and ships them.

**2. [J] What log levels do you use and for what?**
`error` for failures that need attention, `warn` for handled anomalies, `info` for significant events and access lines, `debug` and `trace` for diagnostics, off in production by default. Client mistakes like `404`/`422` are not errors.
*Follow-up: how do you debug a production incident at `debug` level?* Raise the level temporarily (config or an admin endpoint), ideally for one request or user, then lower it.

**3. [M] What is a child logger and why use it?**
A logger derived from a parent with extra bound fields (`reqId`, `module`); all its lines carry them without repeating them at each call. `pino-http` gives each request a child (`req.log`) so every line of the request is correlated.
*Follow-up: is creating children expensive?* No, but do it where the context is created, not on every call.

**4. [M] How do you keep secrets out of logs?**
Do not log request bodies and headers wholesale; use a restrictive request serializer; configure redaction for known sensitive paths; log ids instead of objects; avoid secrets in URLs and messages; test it by logging fake secrets and asserting they are absent. Redaction works on paths and does not catch a secret inside a message string or at an unlisted depth.
*Follow-up: what does `*.password` match?* One level of nesting only.

**5. [M] How do you log an `Error` properly in pino?**
Pass it under the `err` key (`logger.error({ err }, 'message')`) so the error serializer records type, message, stack and extra properties; other keys lose the message and stack because they are not enumerable.
*Follow-up: what else should accompany it?* Context fields (ids, operation) and the request id via the child logger.

**6. [M] Does logging affect performance? What do you do about it?**
Yes: serialization and I/O cost CPU and can block the event loop with synchronous writes. Keep volume sensible (one access line per request), disable verbose levels in production, guard expensive arguments with `isLevelEnabled`, avoid logging large objects, and consider asynchronous destinations or an agent that tails stdout, accepting possible loss on crash.
*Follow-up: how much does a disabled level cost?* Almost nothing, unless you compute the arguments before the call.

**7. [S] Design logging for ten services so that one user request can be traced end to end.**
JSON to stdout everywhere with a shared field schema (`service`, `env`, `level`, `time`, `reqId`/`traceId`, `userId`); a gateway generates or accepts a request id and every service propagates it in a header and attaches it to its logger (via `AsyncLocalStorage`); access lines plus business events with constant messages; a collector (agent) ships to a central store with retention and access control; PII and secrets redacted at the source; sampling or lower retention for debug; dashboards and alerts derived from fields; later upgrade ids to OpenTelemetry trace ids so logs and traces link.
*Follow-up: why not let each service format logs its own way?* Cross-service queries and alerting need a common schema.

## In a real codebase

The repository already follows most of the basics. [src/lib/logger.ts](../../../../src/lib/logger.ts) creates one `pino` instance whose only option is a level (`debug` outside production, `info` in it, from `config.isProduction`), and [src/middlewares/request-logger.ts](../../../../src/middlewares/request-logger.ts) is `pinoHttp({ logger })`; about 35 source files import the logger and there is exactly one `console.*` call in `src/` (the `console.error` of [src/config/env.ts](../../../../src/config/env.ts) when validation fails), which is the correct exception: the logger needs a valid `config`, so it cannot exist yet when the configuration is invalid. CLAUDE.md §8 states the rule ("no `console.log` in committed code"), and the code honours it.

Against today's list: calls pass the error as `{ err: error }` (the right key, for example in the cache warm-up code), and the error middleware logs `logger.error({ err: error }, 'Unhandled error')` with the **module-level** logger, so that line carries no request id (there is none to carry: the request logger does not set `genReqId`, so `pino-http` uses its own incrementing integer ids). Some messages interpolate values into the string (`` `Received ${signal}, shutting down gracefully` ``, `` `Synced ${akhzaQuotes.length} Akhza YTM quotes` ``), which makes them harder to group than `logger.info({ count }, 'Akhza YTM quotes synced')`. There are no child loggers, no `base` fields (service name) and no `redact` configuration; as measured on Day 68, `pino-http` then writes request headers, including the gateway's `X-USER-INFO`, into the logs. The cheapest, highest-value changes are the three in today's Build: a `redact`/custom `req` serializer, a request-id generator that honours `X-Request-Id`, and a module child logger for the worker's long sync pipelines so every line of a sync run carries the pipeline name and run id.

## Further reading

- pino documentation (API, levels, child loggers): https://getpino.io/#/docs/api
- pino documentation, redaction: https://getpino.io/#/docs/redaction
- pino documentation, "Asynchronous logging" and the transport model: https://getpino.io/#/docs/asynchronous
- pino-http repository (options and serializers): https://github.com/pinojs/pino-http
- The Twelve-Factor App, XI. Logs: https://12factor.net/logs
- Node.js documentation, `process.stdout` and synchronous writes: https://nodejs.org/api/process.html#a-note-on-process-io

Next: [Day 79: correlation ids with AsyncLocalStorage](day-079-correlation-ids-asynclocalstorage.md)
