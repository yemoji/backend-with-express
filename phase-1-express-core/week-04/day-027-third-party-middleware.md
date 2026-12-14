# Day 27: Third-party middleware and its order

**Day 27 · Phase 1: Express core · Week 4 · Level: Junior to Mid**

## Goal

By the end of today you can:

- configure `helmet`, `cors`, `compression`, `cookie-parser` and `pino-http` and say what each one does on the wire;
- explain why they go in a specific order, and what breaks when the order is wrong;
- explain that CORS is enforced by the client, not the server, and what a sound CORS setup looks like.

## Recall (10 min)

1. (Yesterday) What is the quickest way to find out whether an Express 4 codebase has silent Express 5 incompatibilities?
2. (Two days ago) What are the three audiences of an error response, and which field serves each?
3. (Eight days ago, Day 19) What does `Router({ mergeParams: true })` change?

<details>
<summary>Answers</summary>

1. Upgrade to the latest 4.x first and fix all deprecation warnings, search for the changed idioms (`res.send(<n>)`, `res.json(<n>, …)`, `req.host`, `req.query =`, `*` paths), and run contract tests that assert exact statuses and bodies.
2. Client code (the stable `code`), a developer or support person (`message` and `requestId`), a user (not the server's job: the client maps the code to text).
3. The nested router sees the parameters from its mount path (`:productId`) merged into `req.params`.

</details>

## Concept (25 min)

### Where third-party middleware fits

Express's core is small by design. Most real services mount the same handful of well-maintained packages on top, so these five are worth knowing well. I ran all of the behaviors below with `express` 5.3, `helmet` 9, `cors` 2.8, `compression` 1.8, `cookie-parser` 1.4, `pino` 10 and `pino-http` 11 (the course repository's lockfile has older majors of `pino` and `pino-http`; the options used here are stable across them).

```bash
npm install helmet cors compression cookie-parser pino pino-http
npm install --save-dev @types/cors @types/compression @types/cookie-parser
```

(`helmet`, `pino` and `pino-http` ship their own types.)

### `helmet`: security headers

`helmet()` sets a group of response headers that tell browsers to enable protections. With defaults, on every response (verified):

| Header | What it does |
| ------ | ------------ |
| `Content-Security-Policy: default-src 'self'; …` | Restricts where a page may load scripts, styles, images from; the main defense against XSS |
| `Strict-Transport-Security: max-age=31536000; includeSubDomains` | "Use HTTPS only for this host for a year". Only honored over HTTPS |
| `X-Content-Type-Options: nosniff` | The browser must trust `Content-Type` and not guess the type |
| `X-Frame-Options: SAMEORIGIN` | Do not embed this in a frame of another site (clickjacking) |
| `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy: same-origin`, `Origin-Agent-Cluster` | Isolation between sites |
| `Referrer-Policy: no-referrer` | Do not leak URLs in the `Referer` header |
| `X-DNS-Prefetch-Control`, `X-Download-Options`, `X-Permitted-Cross-Domain-Policies` | Legacy hardening |
| `X-XSS-Protection: 0` | Turns the old, buggy browser XSS filter off |
| removes `X-Powered-By` | Stops advertising Express |

For a **JSON API** most of these do little, because browsers do not render JSON as pages, but they cost almost nothing, cover the day someone serves an error page or an HTML export from the same host, and are expected by security scanners. Two things to decide: the CSP (an API can use `default-src 'none'` and `frame-ancestors 'none'`, or disable CSP if the service serves no HTML) and HSTS (do not set `preload` casually: it is hard to undo). `Cross-Origin-Resource-Policy: same-origin` does **not** block cross-origin `fetch` calls governed by CORS, but it does block other sites from embedding your responses (images, scripts) unless you set it to `cross-origin` for public assets. Day 66 returns to the full set.

### `cors`: cross-origin requests, from the server's side

Browsers enforce the **same-origin policy**: script from `https://app.example` may not read responses from `https://api.example` unless the API opts in with CORS headers. **CORS** is that opt-in. The protocol:

- A **simple** request (GET/POST with simple headers) is sent directly. The browser sends `Origin: https://app.example`, and lets the page read the response only if the response carries `Access-Control-Allow-Origin` matching it.
- A **non-simple** request (`PUT`, `DELETE`, custom headers, JSON `Content-Type`, `Authorization`) is preceded by a **preflight**: an `OPTIONS` request with `Origin`, `Access-Control-Request-Method` and `Access-Control-Request-Headers`. The server answers (204) with `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers` and `Access-Control-Allow-Origin`; only then does the browser send the real request.

What `cors({ origin: ['http://localhost:5173'], credentials: true })` did in my run:

```text
GET with Origin http://localhost:5173:  access-control-allow-origin: http://localhost:5173
                                        access-control-allow-credentials: true
                                        vary: Origin, Accept-Encoding
OPTIONS preflight:                      204, allow-methods: GET,HEAD,PUT,PATCH,POST,DELETE
                                        allow-headers: content-type,x-custom   (reflects what was requested)
GET with Origin http://evil.example:    status 200, NO Access-Control-Allow-Origin header
```

The last line is the point to remember: **the server did not refuse the request.** It ran the handler and returned 200; only the *browser* then refuses to hand the response to the page. CORS protects users' browsers from other sites reading your responses with their credentials. It is **not authentication and not access control**: `curl`, scripts and servers ignore it entirely. It also does not stop a cross-site form post from *causing* a state change (that is CSRF, Day 66).

Practical rules:

- Use an **allowlist** of origins (from config), never `origin: true` (reflect whatever came) combined with `credentials: true`, which effectively lets every site read authenticated responses. `*` cannot be combined with credentials; the library enforces that.
- The response must send `Vary: Origin` when the allowed origin depends on the request (the library does), or caches may serve one site's CORS headers to another.
- Browsers hide most response headers from scripts. To let the frontend read `X-Request-Id`, `Location` or `ETag`, list them in `exposedHeaders`.
- `maxAge` lets browsers cache the preflight result so they do not send one per request.
- **Order:** CORS must run **before** authentication and before anything that can reject. A preflight carries no credentials; if the auth middleware runs first it answers 401 to the preflight and the browser reports a CORS failure with a confusing message. Likewise an *error response* must carry CORS headers, or the frontend cannot even read your error body.

### `compression`: gzip and Brotli responses

`compression()` compresses response bodies when the client sends `Accept-Encoding`, sets `Content-Encoding`, adds `Vary: Accept-Encoding`, and removes `Content-Length` (it uses chunked transfer, since the compressed length is unknown). Verified: `Accept-Encoding: gzip` gave `content-encoding: gzip`, and `br` gave `br` in the version I ran (Brotli support arrived in the 1.8 line).

- **`threshold`** (default 1 kB): smaller bodies are not compressed; compressing 200 bytes wastes CPU and can enlarge them.
- It compresses only types the `compressible` database marks as text-like (JSON, HTML, CSV, JS). Images and archives are already compressed. A type the database does not know is **not** compressed: `application/x-ndjson` is one of them (Day 97 measures it), so an NDJSON response needs a custom `filter`.
- CPU cost: compression runs in the zlib thread pool (Day 4) and costs CPU per response. For high-traffic services, compress **at the reverse proxy or CDN** and keep Node free (Day 97).
- **Streaming responses** (Server-Sent Events, long NDJSON) get buffered by compressors: events arrive late unless you call `res.flush()` after each write, or skip compression for those routes with the `filter` option (`text/event-stream`).
- Do not compress responses that mix secrets with attacker-controlled text over TLS: that enables the BREACH attack. Most JSON APIs are fine; HTML pages with CSRF tokens and reflected input are the textbook case.

### `cookie-parser`: reading cookies

Parses the `Cookie` header into `req.cookies`. With a secret (`cookieParser('s3cret')`) it also verifies **signed** cookies into `req.signedCookies`: a signed cookie (`res.cookie('sid', v, { signed: true })`) is stored as `s:<value>.<hmac>`; if the signature does not match, the value is `false` (verified: a tampered `sid` came back as `{"sid":false}`). Signed is **not encrypted**: the client can read the value but cannot change it unnoticed. You do not need `cookie-parser` for bearer-token APIs, and not for `express-session` (it parses the cookie itself, Day 58). Mount it only where cookies are used.

### `pino` and `pino-http`: structured request logs

`pino` is a fast JSON logger (Day 78 covers it deeply). `pino-http` is the middleware that logs one line per request when the response finishes, and puts a child logger on `req.log`:

```ts
import pino from 'pino';
import { pinoHttp } from 'pino-http';

export const logger = pino({
  level: process.env.LOG_LEVEL ?? 'info',
  redact: ['req.headers.authorization', 'req.headers.cookie', 'res.headers["set-cookie"]'],
});

export const httpLogger = pinoHttp({
  logger,
  genReqId: (req) => (req as { id?: string }).id ?? crypto.randomUUID(),     // reuse the id your own middleware set
  autoLogging: { ignore: (req) => req.url === '/health' },                    // keep probes out of the logs
  customLogLevel: (_req, res, err) => (err || res.statusCode >= 500 ? 'error' : res.statusCode >= 400 ? 'warn' : 'info'),
});
```

Points that matter:

- **The default request serializer logs the request headers**: `Authorization`, `Cookie` and any identity header land in your log storage unless you `redact` them. I confirmed `req.headers.authorization` appears in the log object, and with the redact path it is written as `[Redacted]`. Tokens in logs are credentials in logs.
- **Request id.** By default `pino-http` numbers requests with an in-process counter (1, 2, 3, ...) and does not read `X-Request-Id`. Pass `genReqId` so the log id equals the one in your response header (Day 23).
- **Level by outcome** (`customLogLevel`) lets you alert on `error` and keep 4xx at `warn`.
- **Ignore noise**: health probes and metrics scrapers can be 99% of your lines.
- Logs go to **stdout** as JSON; the platform collects them. Do not write log files from the app (Day 78).

### The order, and why

```ts
app.disable('x-powered-by');
app.use(requestId());                 // 1  every later layer, including errors, has req.id
app.use(httpLogger);                  // 2  logs every request, including ones that fail in the layers below
app.use(helmet());                    // 3  security headers on every response, errors included
app.use(cors(corsOptions));           // 4  answers preflights; before auth so OPTIONS never gets a 401
app.use(compression({ filter }));     // 5  before any layer that writes a body
app.use(cookieParser(secret));        // 6  only if the API uses cookies
// body parsers: per router (Day 22), then auth, then routes
app.use(routes);
app.use(notFound);
app.use(errorHandler);                // last: its responses still carry the headers set above
```

Reasons, one by one:

- **Request id first:** logs and error bodies need it.
- **Logger early:** a request rejected by CORS, auth or a parser should still be logged. `pino-http` logs on `finish`, so it can sit above everything and still record the final status.
- **`helmet` and `cors` before routes and error handling** so that every response, success or failure, has the headers. Headers set by middleware are still present when the error handler writes the body (it uses the same `res`).
- **`cors` before `auth`:** preflights have no credentials.
- **`compression` before routes:** it wraps `res.write`/`res.end`, so it must be in place before a handler writes. If it runs after the response was written, it does nothing.
- **Parsers after logging and CORS, before routes:** a 413 or 400 from a parser still gets logged and still carries CORS headers.
- **Error handler last.**

When you debug a missing header, print the order (list the `app.use` lines): it is nearly always an ordering problem.

## Code

`src/day27/stack.ts` is the verification script in compact form:

```ts
import { randomUUID } from 'node:crypto';
import compression from 'compression';
import cookieParser from 'cookie-parser';
import cors from 'cors';
import express from 'express';
import helmet from 'helmet';
import pino from 'pino';
import { pinoHttp } from 'pino-http';

const logger = pino({ redact: ['req.headers.authorization', 'req.headers.cookie'] });

const app = express();
app.disable('x-powered-by');
app.use((req, res, next) => { (req as { id?: string }).id = randomUUID(); res.setHeader('X-Request-Id', (req as { id?: string }).id!); next(); });
app.use(pinoHttp({ logger, genReqId: (req) => (req as { id?: string }).id!, autoLogging: { ignore: (req) => req.url === '/health' } }));
app.use(helmet());
app.use(cors({ origin: ['http://localhost:5173'], credentials: true, exposedHeaders: ['X-Request-Id'], maxAge: 600 }));
app.use(compression({ threshold: 1024 }));
app.use(cookieParser('dev-only-secret'));

app.get('/health', (_req, res) => { res.json({ ok: true }); });
app.get('/big', (_req, res) => { res.json({ items: Array.from({ length: 200 }, (_, i) => ({ id: i, name: `item-${i}` })) }); });

app.listen(3000, () => console.log('listening on :3000'));
```

```bash
npx tsx src/day27/stack.ts &

curl -si localhost:3000/big -H 'Origin: http://localhost:5173' -H 'Accept-Encoding: gzip' | grep -i -E '^(content-encoding|access-control-allow-origin|x-frame-options|strict-transport|vary|x-request-id)'
curl -si -X OPTIONS localhost:3000/big -H 'Origin: http://localhost:5173' -H 'Access-Control-Request-Method: PUT' | grep -i -E '^(HTTP|access-control)'
curl -si localhost:3000/big -H 'Origin: http://evil.example' | grep -i -E '^(HTTP|access-control-allow-origin)'   # 200, and no allow-origin header
curl -s localhost:3000/health -H 'Authorization: Bearer topsecret' > /dev/null    # not logged at all
curl -s localhost:3000/big -H 'Authorization: Bearer topsecret' > /dev/null        # logged with the header redacted
```

## Build (20 min)

**Goal:** give Stockroom the standard middleware stack in the right order, driven by configuration, with real logs.

**Steps**

1. Install the packages and types. In `src/lib/logger.ts` create the `pino` instance (`LOG_LEVEL` from config, default `info`; `redact` for `req.headers.authorization`, `req.headers.cookie`, `req.headers["x-api-key"]` and `res.headers["set-cookie"]`).
2. Create `src/middlewares/http-logger.ts` exporting `httpLogger(logger)` with `genReqId: (req) => req.id`, `autoLogging.ignore` for `/health`, `customLogLevel` by status, and `customProps: (req) => ({ reqId: req.id })`. Remove the `console.log` timing line from `requestTiming` (keep the `X-Response-Time` header) and use `req.log` where you used `console` in handlers and the error handler.
3. In `config.ts` add `CORS_ORIGINS` (comma-separated list, default `http://localhost:5173`), `COOKIE_SECRET` (optional; when absent, `cookie-parser` is mounted without signing) and `COMPRESSION_THRESHOLD` (default 1024). Update `.env.example`.
4. Mount, in this order: `requestId`, `httpLogger`, `helmet()`, `cors({ origin: allowlistFunction, credentials: true, exposedHeaders: ['X-Request-Id', 'X-Response-Time', 'Location', 'ETag'], maxAge: 600 })`, `compression({ threshold, filter })`, `cookieParser(secret)`. The `filter` skips compression for `text/event-stream` and any request with the header `x-no-compression`, otherwise delegates to `compression.filter`.
5. Implement the allowlist as a function `(origin, cb)` that allows requests without an `Origin` header (non-browser clients) and exact matches from `CORS_ORIGINS`, and rejects others by simply **not** setting the CORS headers (`cb(null, false)`), not by throwing an error.
6. Verify each header with `curl`, and write in `notes/day-027.md`: what happens to a browser (not `curl`) when the origin is not allowed, and why `curl` still gets a 200.
7. Break the order on purpose in two ways (move `cors` below a route that returns 401; move `compression` after `routes`), record what you observe, and restore it.

**Acceptance criteria**

```bash
curl -si localhost:3000/products | grep -i -E '^(x-frame-options|strict-transport-security|x-content-type-options|x-request-id)'    # all four present
curl -si localhost:3000/products | grep -ci x-powered-by                                                   # 0

curl -si localhost:3000/products -H 'Origin: http://localhost:5173' | grep -i access-control-allow-origin    # http://localhost:5173
curl -si localhost:3000/products -H 'Origin: http://evil.example'  | grep -ci access-control-allow-origin    # 0 (status still 200)
curl -si -X OPTIONS localhost:3000/products -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: POST' -H 'Access-Control-Request-Headers: content-type' | head -n 1   # HTTP/1.1 204 No Content
curl -si localhost:3000/products/999 -H 'Origin: http://localhost:5173' | grep -i access-control-allow-origin   # present even on the 404

curl -s localhost:3000/products -H 'Accept-Encoding: gzip' -o /dev/null -D - | grep -i content-encoding           # gzip (if the JSON body is over the threshold)
curl -s localhost:3000/products.ndjson -H 'Accept-Encoding: gzip' -o /dev/null -D - | grep -ci content-encoding  # 0: application/x-ndjson is not in the default compressible table (Day 97)
# capture the logs: start the server with   npm run dev 2>&1 | tee app.log   in a first terminal, then:
curl -s localhost:3000/health > /dev/null                                    # no log line for /health
curl -s localhost:3000/products -H 'Authorization: Bearer topsecret' > /dev/null
grep -c topsecret app.log                                                     # 0: the token was redacted
grep -c '"/health"' app.log                                                   # 0
grep '"reqId"' app.log | tail -n 1 | jq '{reqId, level, status: .res.statusCode}'   # reqId equals the X-Request-Id of that response
```

<details>
<summary>Solution</summary>

`src/lib/logger.ts`:

```ts
import pino from 'pino';

export function createLogger(level: string): pino.Logger {
  return pino({
    level,
    redact: {
      paths: ['req.headers.authorization', 'req.headers.cookie', 'req.headers["x-api-key"]', 'res.headers["set-cookie"]'],
      censor: '[redacted]',
    },
  });
}
```

`src/middlewares/http-logger.ts`:

```ts
import type { Logger } from 'pino';
import { pinoHttp } from 'pino-http';

export function httpLogger(logger: Logger) {
  return pinoHttp({
    logger,
    genReqId: (req) => (req as unknown as { id: string }).id,
    autoLogging: { ignore: (req) => req.url === '/health' },
    customLogLevel: (_req, res, err) => (err || res.statusCode >= 500 ? 'error' : res.statusCode >= 400 ? 'warn' : 'info'),
    customProps: (req) => ({ reqId: (req as unknown as { id: string }).id }),
  });
}
```

`createApp` stack:

```ts
const allowed = new Set(config.corsOrigins);
const corsOptions: cors.CorsOptions = {
  origin: (origin, cb) => cb(null, origin === undefined || allowed.has(origin)),
  credentials: true,
  exposedHeaders: ['X-Request-Id', 'X-Response-Time', 'Location', 'ETag'],
  maxAge: 600,
};

app.disable('x-powered-by');
app.set('trust proxy', config.trustProxy);
app.use(requestId({ trustIncoming: config.trustIncomingRequestId }));
app.use(httpLogger(logger));
app.use(requestTiming);
app.use(helmet());
app.use(cors(corsOptions));
app.use(compression({
  threshold: config.compressionThreshold,
  filter: (req, res) => {
    if (req.headers['x-no-compression']) return false;
    if (String(res.getHeader('Content-Type') ?? '').startsWith('text/event-stream')) return false;
    return compression.filter(req, res);
  },
}));
app.use(cookieParser(config.cookieSecret));
```

Notes. `cb(null, origin === undefined || allowed.has(origin))`: with `false`, the library omits the CORS headers and the request continues, so the handler still runs; with a `true` it sets `Access-Control-Allow-Origin` to the request's origin and `Vary: Origin` (the allowlist makes reflecting safe). If `COOKIE_SECRET` is undefined, `cookieParser(undefined)` parses unsigned cookies only. When you move `cors` below an auth-protected route, preflights hit `auth` and get 401 and the error response lacks CORS headers, so the browser reports a CORS error instead of the 401; with `compression` after the routes, responses are not compressed at all (the wrapper is installed after the handler already wrote).

</details>

## Pitfalls

- **Wrong order.** `cors` after `auth` breaks preflights; `compression` after routes does nothing; the logger after the routes misses failures.
- **`cors({ origin: true, credentials: true })`.** Reflects any origin with credentials: every site can read authenticated responses.
- **Believing CORS protects the API.** It governs browsers only. Authentication and authorization do the protecting.
- **Not exposing headers the frontend needs** (`X-Request-Id`, `Location`, `ETag`, pagination headers). Scripts cannot read them otherwise.
- **Logging `Authorization`, `Cookie`, `Set-Cookie` and identity headers.** Redact on the logger.
- **Counter request ids** from `pino-http`'s default: repeat after restarts and across instances.
- **Compressing event streams** without flushing: clients receive nothing for a long time.
- **Compressing in Node under heavy load.** CPU cost on the instance that serves your requests; do it at the proxy.
- **Signed cookies mistaken for encrypted ones.** The client can read them.
- **HSTS `preload` or a long `max-age` set on a staging domain.** Browsers pin HTTPS for that host and you cannot easily undo it.
- **Global `cookie-parser` and `helmet` CSP copied into an API** without thinking: harmless, but know what each does before you rely on it.
- **Unversioned middleware defaults.** `helmet` majors change defaults; read the changelog on upgrades.

## Interview corner

**1. [J] What does `helmet` do?**
It sets security-related HTTP response headers (CSP, HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` and others) and removes `X-Powered-By`, instructing browsers to enable protections against XSS, clickjacking and content sniffing. It is cheap defense in depth, not a replacement for secure code.
*Follow-up: does it matter for a JSON API?* Less than for HTML apps, but it covers error pages and any HTML you ever serve, and security scanners expect it.

**2. [J] What is CORS and who enforces it?**
Cross-Origin Resource Sharing is the mechanism by which a server tells browsers which other origins may read its responses. The server sends `Access-Control-Allow-*` headers; the **browser** enforces them. A request from a disallowed origin still reaches the server and is processed; the browser just refuses to give the response to the page. Tools like `curl` ignore CORS.
*Follow-up: is CORS a security feature for the API?* No, not for the API itself: it protects users' browsers from other sites reading their authenticated responses. It does not authenticate or authorize anyone.

**3. [J] What is a preflight request?**
For non-simple cross-origin requests (methods like PUT/DELETE, custom headers, JSON content type, `Authorization`), the browser first sends an `OPTIONS` request with `Origin` and `Access-Control-Request-*` headers, and proceeds only if the response allows the method, headers and origin. The server must answer it, normally with 204 and the `Access-Control-Allow-*` headers.
*Follow-up: why does auth middleware break preflights?* A preflight carries no credentials, so authentication rejects it with 401 and the browser reports a CORS failure; CORS handling must run before auth.

**4. [M] How do you configure CORS safely for an API used by one frontend with cookies?**
An explicit allowlist from configuration, `credentials: true`, never `*` or a reflected origin, `Vary: Origin` (the library adds it), exposed headers for what the frontend needs, a preflight `maxAge`, `SameSite` cookie attributes, and CSRF protection for state-changing cookie-authenticated routes, because CORS does not stop a cross-site form post from causing a change.
*Follow-up: how do you handle many tenant domains?* Validate the origin against a data-driven allowlist (exact match or a controlled subdomain pattern), cache it, and never use unanchored regular expressions or substring checks.

**5. [M] Why does the middleware order matter? Give a concrete failure for each of two mistakes.**
Middleware runs in registration order. If `cors` is after authentication, preflights get 401 and the frontend sees a CORS error. If `compression` is registered after the router, the handler has already written its response and nothing is compressed. If the logger is after the routes, failed requests that never reach it are not logged. If the error handler is not last, it does not see later errors.
*Follow-up: how do you inspect the order of a running app?* In Express 5 the layers are in `app.router.stack` (an internal detail, useful for debugging), or print the `app.use` calls from one function that builds the stack so the order is readable in one place.

**6. [M] What should a request logger record and what must it never record?**
One structured line per request with request id, method, route or URL, status, duration, and for errors the error object; user or tenant ids where useful. Never secrets: `Authorization`, cookies, `Set-Cookie`, API keys, passwords, tokens, full request bodies with personal data; redact them at the logger and keep the redaction list in code review. Keep health probes out of the logs, and make sure the log id is the same as the one returned to the client.
*Follow-up: why not log request bodies for debugging?* They contain personal data and credentials, grow storage and can be an attack vector (log injection, accidental retention); log metadata, and sample bodies only in a protected debug mode.

**7. [S] Where do compression and TLS belong in an architecture, and what are the trade-offs of doing them in Node?**
At the edge: a CDN or reverse proxy terminates TLS, negotiates HTTP/2 or 3, compresses with Brotli at higher levels, and caches. In Node both consume CPU on the instance that also runs your event loop (zlib uses the thread pool, TLS handshakes use CPU), reduce capacity, and complicate streaming responses. Doing it in Node is acceptable for small deployments or internal services, but at scale I move it out, keeping app-level compression only where the edge cannot (private networks, per-route special cases), and measure the CPU impact (Day 97).
*Follow-up: any security consideration with compression?* BREACH and CRIME-style attacks, when responses mix secrets with attacker-controlled input and are compressed over TLS; mitigated by not reflecting input next to secrets, masking tokens, or not compressing those responses.

**8. [S] Design the header and logging policy for a service handling personal data behind a gateway.**
At the gateway: TLS, HSTS, request size limits, rate limiting, authentication, a request id. In the service: `helmet` defaults tightened (no CSP needed for pure JSON, but `nosniff` and `frame-ancestors 'none'` on any HTML), strict CORS allowlist, redaction at the logger for credentials and for personal identifiers, log only identifiers (user id, order id) not payloads, correlation ids, retention limits and access control on logs, an audit log for sensitive actions separate from debug logs, and tests that fail if a secret-bearing header or field appears in log output.
*Follow-up: how do you test that secrets are not logged?* An integration test that sends known secret values and greps the captured log stream, plus a periodic scan of production log samples.

## In a real codebase

The repository mounts `cors` and `requestLogger` first in [src/app.ts](../../../../src/app.ts), then `express.json()`, then the routers, matching the order rule that CORS precedes anything that can reject (the `auth` middleware is mounted later, per router). Its CORS is hand-written in [src/middlewares/cors.ts](../../../../src/middlewares/cors.ts): it sets `Access-Control-Allow-Origin` to a single configured value (`config.corsOrigin`), `Allow-Methods` and `Allow-Headers: Content-Type, X-USER-INFO`, and answers `OPTIONS` with 204 and no further processing. That is a minimal single-origin allowlist, with no `Vary: Origin`, no `credentials` support and no exposed headers; the `cors` package gives all three. Logging is `pinoHttp({ logger })` in [src/middlewares/request-logger.ts](../../../../src/middlewares/request-logger.ts), and [src/lib/logger.ts](../../../../src/lib/logger.ts) creates `pino({ level })` **without a `redact` option**. Given the default `req` serializer logs request headers, that means each request line includes every header, including the gateway's `X-USER-INFO` identity JSON (user id, email, phone fields from the shape in CLAUDE.md §7), and `Authorization` or `Cookie` if a client sends them. Adding `redact` for those paths is a one-line change with a large privacy effect. There is no `helmet`, `compression` or `cookie-parser` in this service: it sits behind a gateway that terminates TLS and handles edge concerns, and it uses no cookies.

## Further reading

- Helmet documentation: https://helmetjs.github.io/
- MDN, "Cross-Origin Resource Sharing (CORS)": https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
- pino-http README (options, serializers, redaction): https://github.com/pinojs/pino-http
