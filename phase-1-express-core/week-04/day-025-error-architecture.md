# Day 25: Error architecture

**Day 25 · Phase 1: Express core · Week 4 · Level: Junior to Mid**

## Goal

By the end of today you can:

- design an error contract: one body shape, stable machine-readable codes, correct status, safe messages, useful headers;
- compare the lab's JSON envelope with RFC 9457 *problem details* and implement either;
- structure `AppError` and its subclasses, translate dependency failures at the boundary, and keep an error catalog that tests keep honest.

## Recall (10 min)

1. (Yesterday) Why must an Express error handler declare four parameters, and where is it registered?
2. (Two days ago) What property of a library error tells your handler that a message is safe to show?
3. (Twelve days ago, Day 13) What does the `cause` option of `Error` give you?

<details>
<summary>Answers</summary>

1. Express identifies error handlers by arity (`fn.length === 4`); with three it is ordinary middleware and breaks normal requests. It is registered last, after all routes and the 404 handler, because errors only travel forward.
2. `err.expose` (set by `http-errors`): true for 4xx, false for 5xx.
3. It links a higher-level error to the lower-level one that triggered it, so you can present a meaningful error without losing the original for logs.

</details>

## Concept (25 min)

### Why errors need design

An API's errors are part of its contract. Clients write `if (error.code === 'INSUFFICIENT_STOCK') showRestockHint()`. If that string changes, or the body shape differs per endpoint, or the only distinguishing information is prose in a message, every client breaks or falls back to showing "Something went wrong". Frontend developers, mobile teams and other services all depend on your errors being predictable. Design them once, centrally.

An error response has three audiences:

| Audience | Needs | Field |
| -------- | ----- | ----- |
| **Client code** (a program) | A stable identifier to branch on | `code` |
| **A developer or support person** | A readable explanation and a way to find the logs | `message`, `requestId` |
| **A user** | A sentence in their language | **not your job**: the client maps `code` to text and translation |

Keep prose out of the contract: `message` is for humans debugging, never parsed, and may change. This codebase's analytics endpoints go further and return only reason **codes**, with the comment that the frontend owns the sentences.

### The body shape

The lab and this repository use a small envelope:

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Not enough stock for product 7",
    "requestId": "3f1c0a5e-9a4e-4d57-8a54-3e3e7a0d4b9c",
    "details": { "productId": 7, "requested": 12, "available": 5 }
  }
}
```

- **`code`**: `UPPER_SNAKE_CASE`, stable, documented, never reused for something else, never removed without the deprecation process.
- **`message`**: short, developer-facing, safe (no secrets or internals).
- **`requestId`**: lets support find the logs from a screenshot.
- **`details`**: optional, structured, code-specific: validation errors list the failing fields; a stock error carries the numbers.

The HTTP status carries the broad category; the `code` carries the specific one. One status maps to many codes (`409` is `DUPLICATE_SKU` or `INSUFFICIENT_STOCK` or `VERSION_CONFLICT`), and the code must not repeat the status number.

### RFC 9457: problem details

**RFC 9457** (which replaced RFC 7807 in 2023) defines a standard format for HTTP error responses, with the media type **`application/problem+json`**:

```json
{
  "type": "https://stockroom.example/problems/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Not enough stock for product 7: requested 12, available 5.",
  "instance": "/orders/9b5f...",
  "productId": 7,
  "requested": 12,
  "available": 5
}
```

| Member | Meaning |
| ------ | ------- |
| `type` | A URI that identifies the problem type (it may be a documentation page). Default `about:blank` |
| `title` | A short, human-readable summary of the *type*, the same for all occurrences |
| `status` | The HTTP status (repeats it, for convenience when the body is stored apart from the response) |
| `detail` | An explanation of **this occurrence** |
| `instance` | A URI reference for this occurrence (often the request path or an id) |
| any other | **Extension members**: your own fields (`productId`, `errors`, …) |

Comparison with the lab's envelope:

| | Lab envelope | RFC 9457 |
| - | ------------ | -------- |
| Standard | house style | IETF standard; generic client libraries understand it |
| Machine identifier | `code` | `type` (a URI) |
| Extra data | `details` object | extension members at the top level |
| Content type | `application/json` | `application/problem+json` |
| Effort | tiny | small; more ceremony for the `type` URIs |

Neither is wrong. For a public API consumed by many third parties, the standard format is worth adopting. For a service consumed by one or two known frontends, the simpler house envelope is fine **if it is consistent**. You can mix them: add a `code` extension member to a problem document and keep both worlds. Express sends it easily:

```ts
res.status(status).type('application/problem+json').json(problem);   // res.json keeps a content type you already set
```

The course's choice for Stockroom: **the envelope** as the default, with an `errorFormat: 'problem'` option in the handler that renders RFC 9457 from the same `AppError` data, so you can see both from one source of truth.

### `AppError` and its relatives

One base class, a few meaningful subclasses, and a single place that turns them into responses:

```ts
export class AppError extends Error {
  readonly details?: unknown;
  readonly isOperational: boolean;
  readonly headers?: Record<string, string>;

  constructor(
    readonly statusCode: number,
    readonly code: string,
    message: string,
    options: { cause?: unknown; details?: unknown; isOperational?: boolean; headers?: Record<string, string> } = {},
  ) {
    super(message, { cause: options.cause });
    this.name = new.target.name;
    this.details = options.details;
    this.isOperational = options.isOperational ?? true;
    this.headers = options.headers;
  }
}
```

`headers` lets an error carry the response headers its status requires: `401` needs `WWW-Authenticate`, `405` needs `Allow`, `429` and `503` should carry `Retry-After`, `201`-like redirects `Location`. The handler applies them with `res.set(err.headers)`.

Domain-specific subclasses give the rest of the code readable throw sites and a place for `details`:

```ts
export class InsufficientStockError extends AppError {
  constructor(productId: number, requested: number, available: number) {
    super(409, 'INSUFFICIENT_STOCK', `Not enough stock for product ${productId}`, {
      details: { productId, requested, available },
    });
  }
}
```

**Where should the HTTP status live?** There are two defensible designs:

1. **Errors carry their HTTP status** (above, and this repository). Simple, with one class hierarchy. The cost: the service layer, which should be independent of HTTP, knows about status codes.
2. **Domain errors without HTTP**, mapped to responses by one table in the HTTP layer (`InsufficientStockError → 409 INSUFFICIENT_STOCK`). Cleaner layering, extra mapping code, the right choice when the same services serve several transports (HTTP, gRPC, a CLI, queue consumers).

The lab uses (1) and keeps the status in a small, replaceable base class. Day 114 revisits (2) when you separate the domain from the web layer.

### Translating failures at the boundary

Failures from dependencies must not leak their own vocabulary to clients. At each boundary translate them into your errors, keeping the original as `cause`:

| Failure | Becomes |
| ------- | ------- |
| Prisma `P2002` (unique constraint) | `409 DUPLICATE_SKU` (or whichever key) |
| Prisma `P2025` (record not found) | `404 PRODUCT_NOT_FOUND` |
| Postgres `23503` (foreign key violation) | `409` or `422`, depending on the case |
| gRPC `UNAVAILABLE` / `DEADLINE_EXCEEDED` | `503 DEPENDENCY_UNAVAILABLE` / `504 UPSTREAM_TIMEOUT` |
| Network `ECONNREFUSED`, `ETIMEDOUT` to a payment provider | `502 PAYMENT_PROVIDER_ERROR` / `504` |
| Zod validation failure | `422 VALIDATION_ERROR` with a `details` list |

The repository does this for gRPC in `src/lib/grpc-error.ts` (`toAppError`). Translation belongs in the data-access or client layer, **once per dependency**, not in every handler.

### 404: two different things

- A **route that does not exist**: no handler matched. Code `ROUTE_NOT_FOUND`. Thrown by the final `notFound` middleware.
- A **resource that does not exist**: the route matched, the id is unknown. Code `PRODUCT_NOT_FOUND`. Thrown by the service.

Clients need to tell them apart: the first is a bug in the client (wrong URL), the second is a normal outcome.

### Status choices to settle once

Write them in the API contract (Day 2) and the error catalog: malformed input is `400`; valid syntax but invalid content is `422`; unauthenticated `401`; forbidden `403`; resource missing `404` (also used to hide existence of others' resources); state conflicts `409`; failed preconditions `412`; missing precondition `428`; too large `413`; unsupported type `415`; rate limit `429`; unexpected `500`; dependency failure `502`/`503`/`504`.

### The error catalog

Keep a file, `docs/errors.md`, listing every code: its status, when it occurs and what the client should do. Then **test it**: a script that scans the source for codes thrown and fails if any is missing from the catalog, or if the catalog lists a code that no longer exists. Without that check catalogs rot within a month.

### Do not leak, do help

- Unexpected errors: generic message, same `INTERNAL_ERROR` code, request id.
- Operational errors: a precise code and a message safe to show.
- Never echo input back unescaped into a message in a way that could be rendered as HTML by a client; JSON is safe, but a log viewer or a client that injects `message` into a page is not.
- Return enough `details` to fix the request (which field, what limit), not enough to enumerate your internals (table names, query text).
- For authentication failures use one generic error for "unknown user" and "wrong password", or you leak which accounts exist (Day 57).

## Code

`src/lib/errors.ts` (final form for the lab, extending Day 13):

```ts
export interface AppErrorOptions {
  cause?: unknown;
  details?: unknown;
  isOperational?: boolean;
  headers?: Record<string, string>;
}

export class AppError extends Error {
  readonly details?: unknown;
  readonly isOperational: boolean;
  readonly headers?: Record<string, string>;

  constructor(readonly statusCode: number, readonly code: string, message: string, options: AppErrorOptions = {}) {
    super(message, { cause: options.cause });
    this.name = new.target.name;
    this.details = options.details;
    this.isOperational = options.isOperational ?? true;
    this.headers = options.headers;
  }
}

export class NotFoundError extends AppError {
  constructor(what: string, id: string | number) {
    super(404, `${what.toUpperCase()}_NOT_FOUND`, `${what} ${id} not found`);
  }
}
export class RouteNotFoundError extends AppError {
  constructor(method: string, path: string) {
    super(404, 'ROUTE_NOT_FOUND', `No route for ${method} ${path}`);
  }
}
export class ValidationError extends AppError {
  constructor(details: unknown) { super(422, 'VALIDATION_ERROR', 'Validation failed', { details }); }
}
export class ConflictError extends AppError {
  constructor(code: string, message: string, details?: unknown) { super(409, code, message, { details }); }
}
export class InsufficientStockError extends AppError {
  constructor(productId: number, requested: number, available: number) {
    super(409, 'INSUFFICIENT_STOCK', `Not enough stock for product ${productId}`, { details: { productId, requested, available } });
  }
}
export class MethodNotAllowedError extends AppError {
  constructor(allow: string[]) {
    super(405, 'METHOD_NOT_ALLOWED', `Allowed: ${allow.join(', ')}`, { headers: { Allow: allow.join(', ') } });
  }
}
export class TooManyRequestsError extends AppError {
  constructor(retryAfterSeconds: number) {
    super(429, 'RATE_LIMITED', 'Too many requests', { headers: { 'Retry-After': String(retryAfterSeconds) } });
  }
}
```

The two renderers, `src/lib/render-error.ts`:

```ts
export interface ErrorView { status: number; code: string; message: string; details?: unknown; headers?: Record<string, string> }

export function envelope(view: ErrorView, requestId: string): { error: Record<string, unknown> } {
  return { error: { code: view.code, message: view.message, requestId, ...(view.details !== undefined ? { details: view.details } : {}) } };
}

export function problem(view: ErrorView, requestId: string, instance: string): Record<string, unknown> {
  const base = {
    type: `https://stockroom.example/problems/${view.code.toLowerCase().replace(/_/g, '-')}`,
    title: view.code.split('_').map((w) => w[0] + w.slice(1).toLowerCase()).join(' '),
    status: view.status,
    detail: view.message,
    instance,
    code: view.code,                 // extension member, so both worlds work
    requestId,
  };
  return view.details && typeof view.details === 'object' && !Array.isArray(view.details)
    ? { ...base, ...(view.details as Record<string, unknown>) }
    : view.details !== undefined ? { ...base, errors: view.details } : base;
}
```

Use in the handler:

```ts
if (view.headers) res.set(view.headers);
if (errorFormat === 'problem') {
  res.status(view.status).type('application/problem+json').json(problem(view, req.id, req.originalUrl));
} else {
  res.status(view.status).json(envelope(view, req.id));
}
```

Output for the same error in both formats:

```bash
curl -s -X POST localhost:3000/products/1/movements -H 'Content-Type: application/json' -d '{"delta":-999,"reason":"adjustment"}'
```

```json
{"error":{"code":"INSUFFICIENT_STOCK","message":"Not enough stock for product 1","requestId":"…","details":{"productId":1,"requested":999,"available":25}}}
```

```json
{"type":"https://stockroom.example/problems/insufficient-stock","title":"Insufficient Stock","status":409,"detail":"Not enough stock for product 1","instance":"/products/1/movements","code":"INSUFFICIENT_STOCK","requestId":"…","productId":1,"requested":999,"available":25}
```

(The second with `ERROR_FORMAT=problem`; `Content-Type: application/problem+json; charset=utf-8`.)

## Build (20 min)

**Goal:** finalize Stockroom's error contract and enforce it with a catalog and a test.

**Steps**

1. Replace `src/lib/errors.ts` with the final form above (moving existing subclasses into it). Convert every `throw` in the code to a subclass or `AppError` with a code from your catalog; no bare `new Error('...')` for client-visible failures.
2. Implement `src/lib/render-error.ts` and use it in `errorHandler`. Add `ERROR_FORMAT` (`envelope` default, `problem`) to config and `.env.example`. Apply `err.headers` through `res.set`.
3. Make `notFound` throw `RouteNotFoundError`, and change `methodNotAllowed` to throw `MethodNotAllowedError` (the handler sets `Allow`). Check that `PRODUCT_NOT_FOUND` and `ROUTE_NOT_FOUND` are distinguishable.
4. Write `docs/errors.md`: a table of every code with its status, cause and client action. Include `INTERNAL_ERROR`, `INVALID_JSON`, `PAYLOAD_TOO_LARGE`, `UNSUPPORTED_MEDIA_TYPE`, `VALIDATION_ERROR`, `ROUTE_NOT_FOUND`, `METHOD_NOT_ALLOWED`, `PRODUCT_NOT_FOUND`, `MOVEMENT_NOT_FOUND`, `DUPLICATE_SKU`, `INSUFFICIENT_STOCK`, `BAD_ID`, `BAD_QUERY`, `REQUEST_TIMEOUT`, `RATE_LIMITED`.
5. Write `scripts/error-catalog-check.mjs`: scan `src/**/*.ts` for string literals of the form `'[A-Z][A-Z0-9_]+'` passed as the second argument of `new AppError(` or as the `code` of known subclasses (or simply collect every `UPPER_SNAKE` literal inside files under `src/lib/errors.ts`, `src/modules` and `src/middlewares`), compare with the codes in `docs/errors.md`, and exit non-zero on any difference, printing which side is missing.
6. Add `GET /_debug/error?kind=…` (dev only) that throws each kind so you can see them all.

**Acceptance criteria**

```bash
curl -s localhost:3000/products/999 | jq -c '.error | {code,message}'      # {"code":"PRODUCT_NOT_FOUND","message":"product 999 not found"}
curl -s localhost:3000/nowhere | jq -r .error.code                         # ROUTE_NOT_FOUND
curl -si -X PUT localhost:3000/products | grep -i -E '^(HTTP|allow)'        # 405 and Allow: GET, HEAD, POST
curl -s -X POST localhost:3000/products/1/movements -H 'Content-Type: application/json' -d '{"delta":-999,"reason":"adjustment"}' | jq .error.details
# {"productId":1,"requested":999,"available":<n>}
curl -s localhost:3000/_debug/error?kind=unexpected | jq -r .error.message  # Internal server error
ERROR_FORMAT=problem npm run dev &
curl -si localhost:3000/products/999 | grep -i content-type                 # application/problem+json
curl -s localhost:3000/products/999 | jq '{type,title,status,detail,instance,code}'
node scripts/error-catalog-check.mjs                                        # catalog OK: <n> codes
# delete a row from docs/errors.md → the script exits 1 and names the missing code
```

<details>
<summary>Solution</summary>

The error handler after the changes:

```ts
export function errorHandler(config: { errorFormat: 'envelope' | 'problem' }) {
  return (err: unknown, req: Request, res: Response, next: NextFunction): void => {
    if (res.headersSent) { next(err); return; }

    const mapped = toHttpError(err);
    const headers = err instanceof AppError ? err.headers : undefined;
    const view: ErrorView = { status: mapped.status, code: mapped.code, message: mapped.message, details: mapped.details, ...(headers ? { headers } : {}) };

    log(err, view, req);

    if (view.headers) res.set(view.headers);
    if (config.errorFormat === 'problem') {
      res.status(view.status).type('application/problem+json').json(problem(view, req.id, req.originalUrl));
    } else {
      res.status(view.status).json(envelope(view, req.id));
    }
  };
}
```

Note that `errorHandler(config)` is now a **factory returning a four-parameter function**, so the arity rule still holds for the returned function: `fn.length` is evaluated on it, not on the factory. Register it with `app.use(errorHandler({ errorFormat }))`.

`scripts/error-catalog-check.mjs`:

```js
import { readFileSync, readdirSync, statSync } from 'node:fs';
import path from 'node:path';

function* walk(dir) {
  for (const name of readdirSync(dir)) {
    const p = path.join(dir, name);
    if (statSync(p).isDirectory()) yield* walk(p);
    else if (p.endsWith('.ts')) yield p;
  }
}

const used = new Set();
const call = /new\s+(?:AppError|ConflictError|BadRequestError)\(\s*(?:\d+\s*,\s*)?'([A-Z][A-Z0-9_]+)'/g;
const literalInErrors = /super\(\s*\d+\s*,\s*(?:'([A-Z][A-Z0-9_]+)'|`([A-Z${}_]+)`)/g;
for (const file of walk('src')) {
  const text = readFileSync(file, 'utf8');
  for (const m of text.matchAll(call)) used.add(m[1]);
  for (const m of text.matchAll(literalInErrors)) if (m[1]) used.add(m[1]);
}
// codes built from a template, like `${what.toUpperCase()}_NOT_FOUND`, are listed by hand:
['PRODUCT_NOT_FOUND', 'MOVEMENT_NOT_FOUND'].forEach((c) => used.add(c));

const catalog = new Set([...readFileSync('docs/errors.md', 'utf8').matchAll(/\|\s*`([A-Z][A-Z0-9_]+)`\s*\|/g)].map((m) => m[1]));

const missing = [...used].filter((c) => !catalog.has(c));
const stale = [...catalog].filter((c) => !used.has(c));
if (missing.length || stale.length) {
  if (missing.length) console.error('in code but not in docs/errors.md:', missing.join(', '));
  if (stale.length) console.error('in docs/errors.md but not in code:', stale.join(', '));
  process.exit(1);
}
console.log(`catalog OK: ${catalog.size} codes`);
```

A regex scan is crude; it is good enough to catch drift, and its limits (template-built codes) are why the check lists such codes by hand. A sturdier version exports every code from a single `ErrorCode` union in code and generates the catalog table from it.

</details>

## Pitfalls

- **Different body shapes on different routes.** Clients need special cases. One handler, one shape.
- **Using `message` as the machine contract.** Clients parse it, then you cannot reword it.
- **Reusing or renaming a code.** A silent breaking change.
- **A `code` that repeats the status** (`ERROR_404`): no extra information.
- **Letting dependency errors through** (`P2002`, `ECONNREFUSED` in responses or as the only code).
- **Mapping everything to 400.** 404, 409, 422 and 5xx carry meaning for clients, caches and alerting.
- **One 404 for two things.** Route-not-found and resource-not-found need different codes.
- **Missing headers required by the status** (`Allow` with 405, `WWW-Authenticate` with 401, `Retry-After` with 429/503).
- **Putting `err.stack` in a response "just for development"** and forgetting to remove it. Gate by environment and never in production.
- **A catalog nobody tests.** It drifts. Add the script to CI (Day 76).
- **Localized messages in the API.** The server cannot know the user's language reliably; return codes, localize on the client.
- **Different formats chosen per request without a contract.** If both formats are served, the client must choose explicitly (e.g. via `Accept`).

## Interview corner

**1. [J] What should an API error response contain?**
The right HTTP status, a stable machine-readable `code`, a short message for humans, and where useful structured details (such as which fields failed validation) and a request id. The body shape should be the same for every endpoint, and unexpected errors should return a generic message without internals.
*Follow-up: why a `code` when there is a status?* A status is broad (409 means conflict of many kinds); the code says which conflict, so clients can act on it.

**2. [J] What is the difference between 400 and 422, and between 404 for a route and for a resource?**
400 is a malformed request (cannot be parsed); 422 means well-formed but failing validation or business rules. A route 404 means the URL is wrong, a resource 404 means the id does not exist; I use different codes (`ROUTE_NOT_FOUND`, `PRODUCT_NOT_FOUND`) so clients can tell.
*Follow-up: where do you decide which to use?* In the API contract and the error catalog, once, so all endpoints agree.

**3. [M] What is RFC 9457 and when would you use it?**
The IETF standard for machine-readable HTTP error bodies: media type `application/problem+json` with members `type`, `title`, `status`, `detail`, `instance` and extension members. It replaced RFC 7807. I would adopt it for public APIs with many unknown clients, because generic libraries can parse it; for a service with a single known consumer a consistent house envelope is also fine. Either way the principles are the same: stable identifier, no prose contract, no leaks.
*Follow-up: what is the difference between `title` and `detail`?* `title` is a fixed summary of the problem type; `detail` explains this occurrence.

**4. [M] Where should the HTTP status of an error live: in the error class or in the HTTP layer?**
Putting it on the error class (`AppError(statusCode, code, …)`) is simple and fine when the services are only used over HTTP. Mapping domain errors to statuses in the HTTP layer keeps services transport-independent, which pays off when the same domain code is reached via gRPC, queues or CLIs. I decide by how many transports the services serve and migrate with a mapping table when a second one appears.
*Follow-up: what do you lose with the mapping table?* Extra indirection and the risk of an unmapped error becoming a 500; mitigated by tests that enumerate domain errors.

**5. [M] How do you keep database or library errors out of client responses?**
Translate at the boundary: the repository or client wrapper catches known failures (unique violation, not found, timeouts) and throws my own `AppError` subclasses, preserving the original as `cause` for logs. Unknown errors propagate to the central handler and become generic 500s. The mapping lives in one place per dependency, tested with the real library's error codes.
*Follow-up: why not `catch (e) { throw new AppError(500, …) }` everywhere?* It loses distinctions clients need (409 vs 404 vs 503), duplicates code, and hides which failures are expected.

**6. [M] A client reports a failed order and sends a screenshot with a request id. What does that give you and what must be true?**
With the id I find the structured log line for the failing request, including the full error and stack, the user and route, and every other line (database, downstream calls) with the same id. That works only if the id is generated early, echoed in responses, carried in the error body, attached to every log line (via context) and forwarded to downstream calls and jobs.
*Follow-up: how long do you keep logs for this?* Long enough for support's reaction time, typically 14 to 30 days hot, with sampling or compact retention beyond.

**7. [S] You must change the error body format of a widely used API. How do you roll it out?**
Treat it as a breaking change: add the new format behind an explicit opt-in (versioned path, `Accept: application/problem+json`, or a header), keep the old one as default, publish the migration guide and error catalog, emit `Deprecation` and `Sunset` headers on the old format, track adoption by counting requests per format, communicate with the owners of the biggest callers, flip the default only after the old format's traffic is negligible, and remove it on the announced date. Never change codes and shapes in place.
*Follow-up: can you serve both formats from one handler?* Yes: render from the same internal error view, choose by negotiation, and keep a contract test per format.

**8. [S] How do you make errors observable and actionable without drowning in noise?**
Classify by status and operational flag: 5xx and non-operational errors page or ticket (with error tracking grouping by signature), 4xx are counted per code and route in metrics and alerted on rate changes (a spike in `INVALID_JSON` after a client release, or `RATE_LIMITED` for one key), and individual 4xx are logged at a lower level. Each log line has request id, route, principal and code. Dashboards show error rate by code and status, plus latency. Budgets per service (SLOs) decide when to act: errors that do not threaten the budget become backlog items, not pages.
*Follow-up: which errors do you never log in full?* Authentication failures with credentials in the input, payloads with personal data: log metadata and redact or hash the rest.

## In a real codebase

The repository's error design is a smaller version of this lesson. [src/lib/app-error.ts](../../../../src/lib/app-error.ts) defines `AppError(statusCode, code, message, details?)`; the response shape in [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts) is the envelope `{ error: { message, code, details? } }` that CLAUDE.md fixes as the project's convention. [src/middlewares/not-found.ts](../../../../src/middlewares/not-found.ts) throws a 404 `AppError` with code `NOT_FOUND` for unmatched routes, so even routing failures use the contract (the lab splits this into `ROUTE_NOT_FOUND` and resource-specific codes). Boundary translation appears in [src/lib/grpc-error.ts](../../../../src/lib/grpc-error.ts), where `toAppError` maps gRPC status codes to HTTP statuses and prefixed codes (`GRPC_NOT_FOUND`, `GRPC_UNAVAILABLE`, …) and falls back to `502 GRPC_UNKNOWN_ERROR`: a dependency's failure vocabulary never reaches clients. Request validation is similarly centralized in `parseWithSchema` in `src/lib/validate.ts`, which throws `AppError(400, 'VALIDATION_ERROR', 'Invalid request', result.error.flatten())`, so `details` carries Zod's flattened field errors. Differences from today's design: no `requestId` in the body, no `isOperational` flag, no `headers` on errors (so a 429 or 405 could not set `Retry-After` or `Allow` through the handler), and validation uses 400 where the lab uses 422, a choice documented per project (Day 2): consistency matters more than which one you pick.

## Further reading

- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- MDN, HTTP response status codes: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
- Google Cloud API design guide, errors (an alternative model): https://cloud.google.com/apis/design/errors
