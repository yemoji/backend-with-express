# Day 24: Error middleware and async errors

**Day 24 · Phase 1: Express core · Week 4 · Level: Junior to Mid**

## Goal

By the end of today you can:

- write an Express error-handling middleware and explain why it needs exactly four parameters and where it must be registered;
- trace how a synchronous throw, `next(err)` and an async rejection reach it, in Express 5 and in Express 4 (and use the Express 4 wrappers);
- handle the awkward cases: errors after the response started, errors from body parsers, errors inside the handler itself.

## Recall (10 min)

1. (Yesterday) Why must a request-id middleware validate an incoming `X-Request-Id`?
2. (Two days ago) Why does a webhook route need `express.raw` registered before a global `express.json()`?
3. (Eleven days ago, Day 13) Which of the four error channels does `try`/`catch` not cover when the work is done in a callback?

<details>
<summary>Answers</summary>

1. It is client input that ends up in logs, response headers and downstream calls; unbounded length or odd characters would pollute them. Accept it only from a trusted source and match a strict pattern and length.
2. A body can be read once. If `express.json()` runs first it consumes the stream and parses it, and the raw parser gets nothing, so the signature cannot be checked against the original bytes.
3. Errors thrown inside callbacks (error-first callbacks, timers) are outside the `try`; they must be handled with `if (err)` in the callback, because the stack that held the `try` is gone.

</details>

## Concept (25 min)

### How an error enters the pipeline

Errors reach Express in three ways. Express 5 treats them the same: **skip every normal middleware and route, and run the next error-handling middleware.**

```ts
app.get('/a', (req, res) => { throw new Error('sync'); });                        // 1. synchronous throw
app.get('/b', (req, res, next) => { next(new Error('passed')); });                // 2. next(err)
app.get('/c', async (req, res) => { await Promise.reject(new Error('async')); }); // 3. a rejected promise (Express 5)
```

In Express 4, only the first two are caught. The third leaves the request hanging, and the rejection is unhandled.

### The error-handling middleware

```ts
import type { NextFunction, Request, Response } from 'express';

export function errorHandler(err: unknown, req: Request, res: Response, next: NextFunction): void {
  // decide the status, log, respond
}
```

Four rules:

1. **Exactly four parameters, `next` included.** Express recognises an error handler by its **declared arity** (`fn.length === 4`). I tested the bug: a handler written `(err, req, res)` without `next` is treated as an *ordinary middleware*. It is called for normal requests with the wrong arguments (`err` is actually `req`), throws a `TypeError`, and Express answers every unmatched request with a 500 instead of a 404 (verified: `/nope` returned 500; `/boom` returned Express's HTML error page instead of the handler's JSON). Keep `next` in the signature even if you never call it, and tell the linter not to delete it (`_next`).
2. **Register it after everything else**: after all routers, after the 404 handler. Errors travel *forward* in the stack. Only error handlers registered **after** the point of failure receive the error, so one registered first never sees errors from routes registered later.
3. **Several error handlers are allowed.** They run in order; each either responds or calls `next(err)` to pass the error on (a logging handler, then a formatting handler).
4. **It handles errors from earlier layers, not from itself.** If the error handler throws, Express falls back to its built-in handler.

### Express's built-in (default) error handler

When no custom handler exists (or all pass the error on), Express uses `finalhandler`. It:

- uses `err.status` or `err.statusCode` if it is an integer from 400 to 599, otherwise 500;
- answers with an **HTML page**; outside `NODE_ENV=production` the page contains the error stack, and the stack is also printed to stderr;
- if the headers were already sent, **destroys the connection** instead (the client sees a truncated response).

That makes it unusable for a JSON API (HTML bodies, stack traces in development) but also shows the conventions you should honor in your own handler: an error object may carry `status`/`statusCode`, and there is a notion of whether its message is safe to show.

### What body-parser and `http-errors` give you

Errors created by body parsers (and many Express-adjacent libraries) come from the `http-errors` package. They have:

| Property | Meaning |
| -------- | ------- |
| `status`, `statusCode` | HTTP status (400 for a parse failure, 413 for too large) |
| `expose` | `true` when the message is safe to send to the client (4xx), `false` for 5xx |
| `type` | machine-readable cause: `entity.parse.failed`, `entity.too.large` |

Your handler should respect this contract for errors that are not your own `AppError`s: if `err.status` is a 4xx integer, answer with it instead of turning it into a 500.

### Writing the handler

```ts
export function errorHandler(err: unknown, req: Request, res: Response, next: NextFunction): void {
  if (res.headersSent) {
    next(err);                       // too late to send JSON: let Express close the connection
    return;
  }

  const { status, code, message, details } = toHttpError(err);

  if (status >= 500) logger.error({ err, reqId: req.id }, 'request failed');
  else logger.warn({ code, reqId: req.id }, message);

  res.status(status).json({ error: { code, message, requestId: req.id, ...(details !== undefined ? { details } : {}) } });
}
```

with a pure mapping function that is easy to test:

```ts
interface HttpErrorLike { status?: unknown; statusCode?: unknown; expose?: unknown; type?: unknown; message?: unknown }

export function toHttpError(err: unknown): { status: number; code: string; message: string; details?: unknown } {
  if (err instanceof AppError && err.isOperational) {
    return { status: err.statusCode, code: err.code, message: err.message, details: err.details };
  }
  const e = (err ?? {}) as HttpErrorLike;
  const status = typeof e.status === 'number' ? e.status : typeof e.statusCode === 'number' ? e.statusCode : undefined;
  if (status !== undefined && status >= 400 && status < 500) {
    // a client error raised by a library, e.g. body-parser
    const code = e.type === 'entity.too.large' ? 'PAYLOAD_TOO_LARGE'
      : e.type === 'entity.parse.failed' ? 'INVALID_JSON'
      : 'BAD_REQUEST';
    return { status, code, message: e.expose === true && typeof e.message === 'string' ? e.message : 'Bad request' };
  }
  return { status: 500, code: 'INTERNAL_ERROR', message: 'Internal server error' };   // a bug: no detail to the client
}
```

Notes on the design:

- **Never send `err.message` of an unexpected error.** It can contain SQL, file paths or secrets. Only errors you classified as operational, or library errors flagged `expose`, may contribute their message.
- **Log once, here.** Log inside the handler, with the error, the request id and context. Logging at every layer yields duplicates.
- Log levels: 5xx at `error` (somebody should look), 4xx at `warn` or `info` (the client is wrong, not you).
- **`res.headersSent` check.** If the response already started (a stream that failed midway), you cannot change the status or body. Calling `next(err)` hands it to Express, which closes the connection; I verified the client then sees a terminated response rather than a silently truncated "success".

### Async errors in Express 5 and Express 4

**Express 5**: the router awaits what a handler returns. If it is a promise that rejects (an `async` function that throws), Express calls `next(err)` for you. No wrapper needed.

**Express 4** (and the reason for several popular libraries): nothing awaited the handler, so:

```ts
app.get('/c', async (req, res) => { throw new Error('async'); });
// Express 4: the request hangs; Node emits 'unhandledRejection' (a crash since Node 15 unless handled)
```

I verified exactly that on Express 4.22.3: no response (the client aborted after 800 ms) and an `unhandledRejection` event. The two fixes people used:

1. A wrapper around every async handler:

```ts
// Express 4 style
const asyncHandler = (fn: (req: Request, res: Response, next: NextFunction) => Promise<unknown>): RequestHandler =>
  (req, res, next) => { Promise.resolve(fn(req, res, next)).catch(next); };

app.get('/c', asyncHandler(async (req, res) => { res.json(await loadThing()); }));
```

2. The `express-async-errors` package, imported once at the top of the app, which patches Express 4's internals so that returned promises are handled. It works, but it patches a library at run time, which breaks on internal changes.

In Express 5 both are unnecessary. They are harmless if you keep them while migrating, but remove them: dead wrappers hide whether the code is correct.

What Express 5 does **not** catch:

- Errors inside **callbacks** you pass to other APIs (`fs.readFile(path, (err, data) => { throw … })`): handle with `if (err) return next(err)`.
- **Event emitter errors** (an `'error'` event on a stream): attach a listener that calls `next(err)` (or use `pipeline`, which reports through a promise).
- **Floating promises** (a call you forgot to `await`/`return`).
- Errors after the handler's promise has settled (a timer that throws later).

```ts
app.get('/file', (req, res, next) => {
  readFile('data.json', 'utf8', (err, text) => {
    if (err) return next(err);          // callback error: forward by hand
    res.type('json').send(text);
  });
});
```

### Errors in the 404 path

A 404 is not an error to Express: it is a request that nothing handled. Either answer it in a normal last middleware (`res.status(404).json(…)`) or throw an `AppError` from it so that the single error handler formats all failures (the repository's `notFound` does this). Day 25 settles the convention.

## Code

`src/day24/errors-demo.ts` (a compact app showing each case):

```ts
import express, { type NextFunction, type Request, type Response } from 'express';
import { readFile } from 'node:fs';

const app = express();
app.use(express.json({ limit: '1kb' }));

app.get('/sync', () => { throw new Error('sync failure with secret=abc'); });
app.get('/async', async () => { throw new Error('async failure'); });
app.get('/next', (_req, _res, next) => { next(Object.assign(new Error('teapot'), { status: 418, expose: true })); });
app.get('/callback', (_req, _res, next) => {
  readFile('/definitely/missing.json', (err) => { if (err) return next(err); });
});
app.get('/partial', (_req, res, next) => { res.write('partial output'); next(new Error('failed after the response started')); });
app.post('/echo', (req, res) => { res.json(req.body ?? null); });

app.use((req, res) => { res.status(404).json({ error: { code: 'NOT_FOUND', path: req.originalUrl } }); });

app.use((err: unknown, req: Request, res: Response, next: NextFunction) => {
  if (res.headersSent) return next(err);
  const e = err as { status?: number; expose?: boolean; type?: string; message?: string };
  const status = typeof e.status === 'number' && e.status >= 400 && e.status < 500 ? e.status : 500;
  console.error('[error]', status, e.type ?? '', e.message);
  res.status(status).json({ error: { status, message: status < 500 && e.expose ? e.message : 'Internal server error' } });
});

app.listen(3000, () => console.log('listening on :3000'));
```

```bash
npx tsx src/day24/errors-demo.ts &

curl -s localhost:3000/sync            # {"error":{"status":500,"message":"Internal server error"}}   (the secret is not exposed)
curl -s localhost:3000/async           # {"error":{"status":500,...}}                                  (Express 5 caught the rejection)
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/next        # 418
curl -s localhost:3000/callback        # 500 JSON (ENOENT forwarded with next(err))
curl -s -X POST localhost:3000/echo -H 'Content-Type: application/json' -d '{bad'     # status 400, message from body-parser (exposed)
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/nope         # 404
curl -s localhost:3000/partial; echo "exit: $?"                       # prints "partial output" then curl: (18) transfer closed with outstanding read data remaining
```

Last case: the client receives the beginning of the response and then a broken connection, which is the honest outcome when the failure comes after the status line was sent.

## Build (20 min)

**Goal:** replace Express's default error output with a single JSON error handler and prove that every kind of failure reaches it.

**Steps**

1. Implement `toHttpError(err)` in `src/lib/http-error-mapping.ts` and the `errorHandler` in `src/middlewares/error-handler.ts` as shown, using your `AppError` hierarchy from Day 13. Log with `console.error`/`console.warn` as JSON lines for now (Day 27 and 78 bring `pino`). Include `requestId` in the body.
2. Register `notFound` (throwing a `NotFoundError('route', …)` with code `ROUTE_NOT_FOUND`) and `errorHandler` last in `createApp`.
3. Add `src/lib/async-handler.ts` with the Express 4 `asyncHandler` wrapper. **Do not use it in routes.** Write a test script (`scripts/express4-vs-5.md` in your notes is enough) explaining what it would have changed in Express 4 and run the `/async` demo to prove it is unnecessary in 5.
4. Add dev-only routes: `/_debug/sync-throw`, `/_debug/async-throw`, `/_debug/callback-error` (using `fs.readFile` with `next(err)`), `/_debug/partial` (writes then errors), `/_debug/floating` (a floating rejected promise; observe what happens with the process: with the Day 13 process handlers it shuts down), and `/_debug/handler-throws?x=1` (see below).
5. Prove the arity rule: temporarily remove `next` from the signature of `errorHandler` and show that `/nope` and a thrown error behave incorrectly; restore it and write what you saw in `notes/day-024.md`.
6. Write a unit test script for `toHttpError` covering: `AppError` operational, `AppError` with `isOperational: false`, a body-parser-like error (`{ status: 400, type: 'entity.parse.failed', expose: true, message: 'x' }`), `{ status: 413, type: 'entity.too.large' }`, a plain `TypeError`, a non-error (`throw 'string'`), and `null`.
7. Make `/_debug/handler-throws` demonstrate an error thrown inside the error handler path (a second handler registered before yours that throws) and record what the client sees.

**Acceptance criteria**

```bash
curl -s -X POST localhost:3000/products -H 'Content-Type: application/json' -d '{bad'
# {"error":{"code":"INVALID_JSON","message":"...","requestId":"..."}}    status 400

curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products -H 'Content-Type: application/json' \
  -d "{\"x\":\"$(head -c 20000 /dev/zero | tr '\0' a)\"}"                                     # 413
curl -s localhost:3000/products/999 | jq -r .error.code                                       # PRODUCT_NOT_FOUND
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/no/such/route                         # 404
curl -s localhost:3000/no/such/route | jq -r .error.code                                      # ROUTE_NOT_FOUND
curl -s localhost:3000/_debug/sync-throw | jq -r .error.message                               # Internal server error
curl -s localhost:3000/_debug/async-throw | jq -r .error.code                                 # INTERNAL_ERROR
curl -s localhost:3000/_debug/callback-error | jq -r .error.code                              # INTERNAL_ERROR
curl -s localhost:3000/_debug/partial; echo "curl exit: $?"                                   # partial output, then a broken transfer (non-zero exit)
curl -si localhost:3000/products/999 | grep -i '^x-request-id'                                # same id as in the body
npx tsx scripts/http-error.test.mjs                                                           # all mapping cases pass
```

<details>
<summary>Solution</summary>

`src/lib/http-error-mapping.ts` is the `toHttpError` function in the Concept section (import `AppError` from `./errors.js`).

`src/middlewares/error-handler.ts`:

```ts
import type { NextFunction, Request, Response } from 'express';

import { toHttpError } from '../lib/http-error-mapping.js';

export function errorHandler(err: unknown, req: Request, res: Response, next: NextFunction): void {
  if (res.headersSent) {
    next(err);
    return;
  }

  const { status, code, message, details } = toHttpError(err);
  const line = { level: status >= 500 ? 'error' : 'warn', reqId: req.id, status, code, method: req.method, url: req.originalUrl };
  if (status >= 500) console.error(JSON.stringify({ ...line, err: err instanceof Error ? { name: err.name, message: err.message, stack: err.stack, cause: String(err.cause ?? '') } : String(err) }));
  else console.warn(JSON.stringify(line));

  res.status(status).json({ error: { code, message, requestId: req.id, ...(details !== undefined ? { details } : {}) } });
}
```

`src/middlewares/not-found.ts`:

```ts
import type { Request, Response } from 'express';

import { AppError } from '../lib/errors.js';

export function notFound(req: Request, _res: Response): never {
  throw new AppError(404, 'ROUTE_NOT_FOUND', `No route for ${req.method} ${req.path}`);
}
```

`src/lib/async-handler.ts` (Express 4 only; documented, unused):

```ts
import type { NextFunction, Request, RequestHandler, Response } from 'express';

/** Express 4 only. Express 5 forwards rejected promises by itself; do not use this in an Express 5 app. */
export const asyncHandler =
  (fn: (req: Request, res: Response, next: NextFunction) => Promise<unknown>): RequestHandler =>
  (req, res, next) => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
```

`scripts/http-error.test.mjs`:

```js
import assert from 'node:assert/strict';
import { AppError } from '../src/lib/errors.ts';
import { toHttpError } from '../src/lib/http-error-mapping.ts';

assert.deepEqual(toHttpError(new AppError(409, 'DUPLICATE_SKU', 'exists')), { status: 409, code: 'DUPLICATE_SKU', message: 'exists', details: undefined });
assert.equal(toHttpError(new AppError(500, 'X', 'bug', { isOperational: false })).code, 'INTERNAL_ERROR');
const parse = Object.assign(new Error('Unexpected token'), { status: 400, type: 'entity.parse.failed', expose: true });
assert.deepEqual([toHttpError(parse).status, toHttpError(parse).code], [400, 'INVALID_JSON']);
assert.equal(toHttpError(Object.assign(new Error('big'), { status: 413, type: 'entity.too.large' })).code, 'PAYLOAD_TOO_LARGE');
assert.equal(toHttpError(new TypeError('x is undefined')).status, 500);
assert.equal(toHttpError('a string').status, 500);
assert.equal(toHttpError(null).status, 500);
assert.equal(toHttpError(Object.assign(new Error('secret'), { status: 502 })).message, 'Internal server error');
console.log('http-error mapping: all cases pass');
```

On the error-in-handler case: if a handler registered before yours throws while handling an error, Express passes *that* error forward to the next error handler (yours), so the client gets your JSON. If **your** handler throws (a bug in the mapping or in logging), nothing is left but the built-in handler, which answers with HTML (and the stack in development): the last line of defense, which is why the handler must be the simplest, most carefully tested code in the application.

</details>

## Pitfalls

- **Three-parameter "error handler".** It runs as a normal middleware with shifted arguments and breaks 404s. Keep `next`.
- **Error handler registered before the routes.** It never sees their errors.
- **Sending `err.message` for unexpected errors.** Leaks SQL, paths, secrets. Whitelist what may be exposed.
- **Turning `err.status` 4xx into a 500.** A library's "invalid JSON" becomes a server error and fires your alert.
- **Ignoring `res.headersSent`.** A second `res.json` in the handler throws `ERR_HTTP_HEADERS_SENT` inside the error path.
- **Logging in every layer.** One failure, five log lines. Log once, in the handler.
- **Logging 4xx as errors.** Alert fatigue; the client's mistakes are not incidents.
- **`await` forgotten in a handler** (floating promise): not caught by Express 5; the rejection is unhandled and, by default, kills the process.
- **Relying on the default handler.** HTML for API clients, stack traces outside production, and `NODE_ENV` surprises.
- **Keeping Express 4 wrappers after migrating.** They hide missing `await`s and confuse readers.
- **Errors thrown in `res.on('finish')` or timers** are not Express's to catch.

## Interview corner

**1. [J] How do you handle errors in Express?**
Throw or pass errors with `next(err)` and register one error-handling middleware at the end, with four parameters `(err, req, res, next)`, that maps the error to a status code and a JSON body and logs it. In Express 5, thrown errors and rejected promises in handlers are forwarded to it automatically.
*Follow-up: what happens without a custom handler?* Express's default handler answers with an HTML error page (with the stack outside production).

**2. [J] Why must the error handler have four parameters?**
Express decides by the function's declared arity. Four parameters make it an error handler; three or fewer make it ordinary middleware, which is then called with the wrong arguments and fails on normal requests.
*Follow-up: where do you register it?* After all routes and other middleware, because errors travel forward in the stack.

**3. [J] What changed for async handlers in Express 5?**
Express 5 handles the promise a handler returns: a rejection or thrown error is passed to the error middleware. In Express 4 you needed a wrapper (`Promise.resolve(fn(...)).catch(next)`) or `express-async-errors`; without it the request hung and the rejection was unhandled.
*Follow-up: does Express 5 catch every async error?* No: errors in callbacks, timers, event handlers and floating promises still need handling.

**4. [M] What should a production error handler do, and what should it never do?**
It classifies the error (known operational error with its status and code, library client errors with their `status`, anything else a bug), logs it once with request id and context, and responds with a stable JSON shape. It should never send the stack or the message of an unexpected error, never respond twice (check `res.headersSent`), and never itself throw.
*Follow-up: how do you test it?* Unit tests for the mapping function and integration tests that make real requests through each failure path (invalid JSON, too large, not found, thrown error).

**5. [M] An error occurs after part of the response was already written. What can you do?**
Nothing about the status or body: the headers are gone. The handler checks `res.headersSent` and calls `next(err)` so Express destroys the connection, which gives the client an incomplete-response error instead of a silent truncated success. For streaming endpoints, design the format so the client can tell a complete response from a truncated one (a final marker or record count), and log the failure server-side.
*Follow-up: how do you avoid this for non-streaming endpoints?* Do all the failable work before the first byte: compute the result, then send.

**6. [M] How do `http-errors`, `err.status` and `err.expose` fit together?**
Libraries in the Express ecosystem (body parser, `express.static`) create errors with a `status`, a `statusCode` and an `expose` flag via `http-errors`. A handler should honor 4xx statuses from them, and use `expose` to decide whether the message is safe to show (true for 4xx, false for 5xx). That lets `invalid JSON` be a 400 and `too large` a 413 without special cases for every library.
*Follow-up: can you rely on `expose` for your own errors?* Better to be explicit: my `AppError` has `isOperational`, and only operational errors contribute their message.

**7. [S] How do you make sure unexpected errors do not leak details yet remain debuggable?**
Return a fixed generic body (code `INTERNAL_ERROR` and the request id) to clients, and log the full error, including `cause` chain, stack and request context, with the same request id. Support finds the log line from the id the customer quotes. Redact secrets in logs, avoid putting user data in error messages, sample or rate-limit repeated identical errors, and send 5xx events to an error tracker with grouping. In development a flag may add the stack to the body, never in production.
*Follow-up: how do you stop a log flood during an outage?* Aggregate by error signature in the logger or collector and rate-limit identical entries, while keeping counters in metrics so volume is still visible.

**8. [S] Compare central error handling with per-route `try`/`catch`. When would you deviate from the central approach?**
Central handling gives one body shape, one logging policy and no forgotten `catch`; per-route handling duplicates and diverges. I deviate when a route can recover meaningfully (a retry, a fallback to cached data, translating a specific dependency error into a domain error) in which case it catches the specific error, handles or rethrows a better one, and still lets everything else propagate. Streaming and server-sent endpoints also need their own handling because the status code is already sent.
*Follow-up: how do you avoid swallowing errors in local `catch` blocks?* Catch narrow types, rethrow the rest, never leave a `catch` empty, and lint for it.

## In a real codebase

[src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts) is registered last in [src/app.ts](../../../../src/app.ts) (after `notFound`), so it sees every error. It follows the lesson's design in part: an `AppError` becomes `res.status(error.statusCode).json({ error: { message, code, details? } })`; anything else is logged with `logger.error({ err: error }, 'Unhandled error')` and answered with a generic 500 `INTERNAL_ERROR`, never leaking the message. Compare it with the version you wrote today and note the differences. It has the four parameters (`error`, `_req`, `res`, `_next`), so the arity rule is satisfied, with `_next` named so the linter allows the unused argument. It does **not** check `res.headersSent`, so an error after a streamed response started would try to send JSON and throw inside the handler. And it ignores `error.status`, so errors from body parsers (invalid JSON gives 400, an oversized body gives 413) are reported as 500s. Both are one-line fixes shown in `toHttpError` above. The repository also relies on Express 5's async support: its controllers are `async` functions without `try`/`catch` (for example `getFunds` in `analytics-funds.controller.ts`), and a rejection from a service call reaches this handler directly.

## Further reading

- Express documentation, "Error handling": https://expressjs.com/en/guide/error-handling.html
- Express 5 migration guide, "Rejected promises handled from middleware and handlers": https://expressjs.com/en/guide/migrating-5.html#rejected-promises
- `http-errors` package: https://github.com/jshttp/http-errors
