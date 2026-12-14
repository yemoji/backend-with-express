# Day 13: Errors in Node

**Day 13 · Phase 0: The server runtime · Week 2 · Level: Junior to Mid**

## Goal

By the end of today you can:

- name the four ways an error travels in Node (throw, callback, rejection, `'error'` event) and say which mechanism can catch which;
- explain what `unhandledRejection` and `uncaughtException` mean, what Node does by default, and why a process should usually exit after them;
- separate *operational* errors from *programmer* errors and handle each correctly in a server;
- write an error class hierarchy with codes, causes and a flag the HTTP layer can use.

## Recall (10 min)

1. (Yesterday) Why must a router return 405 with an `Allow` header instead of 404 for a wrong method?
2. (Two days ago) What does `SIGTERM` do by default, and what changes once you install a handler?
3. (Eight days ago, Day 5) What happens to a `setTimeout(fn, 0)` while a `process.nextTick` callback keeps scheduling itself?

<details>
<summary>Answers</summary>

1. The path exists, so "not found" would lie. 405 tells the client the resource is there and which methods work (`Allow`), so it can correct itself.
2. By default it terminates the process immediately. Once a handler exists, nothing exits automatically: the handler must clean up and end the process itself.
3. The timer never fires: the nextTick queue is drained completely before the event loop continues, so recursion on `nextTick` starves timers and I/O.

</details>

## Concept (25 min)

### What an `Error` is

```ts
const err = new Error('Could not load product', { cause: originalError });
err.name;      // 'Error'
err.message;   // 'Could not load product'
err.stack;     // string: 'Error: Could not load product\n    at loadProduct (file:///…:12:9)\n    at …'
err.cause;     // originalError  (ES2022: the underlying error, kept for debugging)
```

- **`stack`** is captured when the error is *created*, not when it is thrown. It lists the call sites at that moment, which is your main debugging tool. Creating errors is cheap enough, but not free; do not create them in hot loops as control flow.
- **`cause`** lets you wrap a low-level error in a meaningful one without losing the original. Log the whole chain.
- **`AggregateError`** carries several errors (`errors` array), produced by `Promise.any`.
- You can `throw` anything (`throw 'oops'`, `throw 42`), but strings and numbers have no stack and no `instanceof` checks. **Always throw `Error` instances**, and treat caught values as `unknown` in TypeScript (`catch (err)` is `unknown` under `strict` with `useUnknownInCatchVariables`).

Custom errors are subclasses, which lets code ask "what kind of failure is this?" with `instanceof`:

```ts
export class AppError extends Error {
  constructor(
    readonly statusCode: number,
    readonly code: string,
    message: string,
    options: { cause?: unknown; details?: unknown; isOperational?: boolean } = {},
  ) {
    super(message, { cause: options.cause });
    this.name = new.target.name;              // 'NotFoundError', not 'Error'
    this.details = options.details;
    this.isOperational = options.isOperational ?? true;
  }
  readonly details?: unknown;
  readonly isOperational: boolean;
}

export class NotFoundError extends AppError {
  constructor(what: string, id: string | number) {
    super(404, `${what.toUpperCase()}_NOT_FOUND`, `${what} ${id} not found`);
  }
}
```

### Four channels

An error can reach you in four different ways, and each is caught by a different mechanism. Using the wrong catcher is the root of most "my error handler did not run" bugs.

| Channel | Source | How to catch |
| ------- | ------ | ------------ |
| **Synchronous throw** | `JSON.parse('{')`, a validation function | `try { } catch (err) { }` |
| **Error-first callback** | `fs.readFile(path, (err, data) => …)` | `if (err)` in the callback |
| **Promise rejection** | `async` function throws, `Promise.reject` | `await` inside `try`/`catch`, or `.catch()` |
| **`'error'` event** | Streams, sockets, requests, child processes | `emitter.on('error', …)` (Day 8) |

**The critical limit:** a `try`/`catch` only catches errors thrown **while its block is executing on the stack**. Once the code has handed work to the event loop, the stack is gone:

```ts
try {
  setTimeout(() => { throw new Error('boom'); }, 0);   // NOT caught: the callback runs later, on a fresh stack
} catch (err) {
  console.log('never reached');
}

try {
  fs.readFile('x', (err, data) => { JSON.parse(data!.toString()); }); // NOT caught either
} catch {}
```

An exception thrown inside such a callback has no `try` above it, so it becomes an **uncaught exception**. Promises fix this by routing a throw inside an async function into a rejected promise that you `await`:

```ts
try {
  await readFile('x');             // a rejection becomes a throw at the await
} catch (err) { /* caught */ }
```

But `await` is required. **Forgetting it** loses the error:

```ts
try {
  readFile('x');                   // BUG: no await. A "floating promise": its rejection escapes the try/catch
} catch {}
```

Floating promises are one of the most common production bugs in Node code. The lint rule `@typescript-eslint/no-floating-promises` finds them; this repository's ESLint setup uses `typescript-eslint` and you should switch the rule on in your own.

### Unhandled rejections

When a promise is rejected and no handler is attached by the time the microtask queue drains, Node emits `'unhandledRejection'` on `process`. Since **Node 15 the default is to treat it as an uncaught exception**: print the error and exit with code 1. (Older versions only warned, so a lot of old advice says otherwise.)

```bash
node -e "Promise.reject(new Error('nobody handled me'))"; echo "exit: $?"
# prints the stack trace, then:
# exit: 1
```

You can change the policy with `--unhandled-rejections=` (`throw` is the default; `warn`, `strict`, `none` exist). Leave the default. A rejection nobody handled means a failure nobody planned for; the safe response is to treat it as a bug.

Promise combinators and errors:

| Combinator | Behavior |
| ---------- | -------- |
| `Promise.all([…])` | Rejects with the **first** rejection; the other promises keep running, and their later rejections are handled (swallowed) so they do not crash the process, but you lose the errors |
| `Promise.allSettled([…])` | Never rejects; gives `{ status, value | reason }` for each. Use when tasks are independent and you want all outcomes |
| `Promise.any([…])` | Resolves with the first fulfilment; rejects with `AggregateError` if all reject |
| `Promise.race([…])` | Settles with the first settlement, win or lose |

### `uncaughtException`

An exception that reaches the top of the stack with nothing to catch it triggers `'uncaughtException'` on `process`. Without a handler, Node prints the stack and exits with code 1.

You can install a handler, and people do, to "keep the server alive":

```ts
process.on('uncaughtException', (err) => {
  console.error('uncaught', err);
  // and carry on?   <-- almost always a mistake
});
```

The Node documentation is explicit: the correct use of `uncaughtException` is to **perform synchronous cleanup of allocated resources (files, handles) before shutting down the process**; it is not safe to resume normal operation after an unhandled exception. Reason: the exception interrupted *some* code in the middle of *something* (updating a counter, releasing a lock, writing half of a response). You do not know what state it left behind: a leaked database connection, a half-updated cache, a lock never released. Continuing means running on corrupted assumptions, with bugs that appear later and far from the cause. A process manager (Docker, systemd, Kubernetes) restarts a crashed process in a second; a zombie in an unknown state can serve wrong data for days.

So the pattern is: **log it, start a graceful shutdown with a short deadline, exit non-zero.** `process.on('uncaughtExceptionMonitor', fn)` lets you observe (for reporting) without changing the default behavior.

### Operational errors vs programmer errors

This classification (popularised by Joyent's Node.js engineers in their error-handling guide) is the most useful idea in error handling:

| | **Operational errors** | **Programmer errors** |
| - | ---------------------- | --------------------- |
| What | Problems at run time in a *correctly written* program | Bugs in the code |
| Examples | Database unreachable, `ECONNRESET`, request timed out, disk full, invalid user input, 404 from a dependency, product not found | `undefined is not a function`, reading a property of `undefined`, wrong argument types, an off-by-one, forgetting `await` |
| Can you prevent them? | No. They will happen | Yes: fix the code |
| What do you do | **Handle**: retry, fall back, return a 4xx/5xx with a clear message, log at an appropriate level | **Fix the bug.** At run time: log with full detail, return a generic 500, and (for unexpected, uncaught ones) restart the process |

The `isOperational` flag in the `AppError` above encodes it: the HTTP layer maps operational errors to their status and message; anything else (a bare `TypeError`, an `AppError` with `isOperational: false`) is a bug and becomes a generic 500 with the detail only in the log.

Two details about web servers:

- A **per-request** failure is contained. A synchronous throw inside a request handler can be caught by the framework (Express does it, Day 24) and turned into a 500 for that request alone: the process continues, because the error's blast radius is a single request.
- An **uncaught exception or unhandled rejection** escaped all your handlers: that is the case where state is suspect and you restart.

### Error codes beat messages

Node system errors carry a stable `code`: `ENOENT`, `EADDRINUSE`, `ECONNREFUSED`, `ECONNRESET`, `ETIMEDOUT`, `EPIPE`, plus `ERR_*` codes for API misuse (`ERR_HTTP_HEADERS_SENT`). **Branch on `code`**, never on `message`, which can change between versions and languages. Your own errors need stable codes for the same reason (`PRODUCT_NOT_FOUND`); clients depend on them (Day 25).

### What to tell the client, what to log

- **Client:** a status code, a stable `code`, a short message safe to display, optionally field details for validation. **Never** a stack trace, SQL, file paths, or the text of a dependency's error: they help attackers and confuse users.
- **Log:** everything: the full error with stack and `cause` chain, plus context (request id, user id, route). A log line without the request id is a clue you cannot follow.

### Cleaning up

`finally` runs whether the block succeeds or throws, so it is where handles are closed and locks released:

```ts
const handle = await open(file, 'r');
try {
  return await handle.readFile('utf8');
} finally {
  await handle.close();
}
```

Failures during cleanup should not hide the original error; log them separately.

## Code

### Four channels, side by side

`src/day13/channels.ts`:

```ts
import { readFile } from 'node:fs';
import { readFile as readFilePromise } from 'node:fs/promises';
import { EventEmitter } from 'node:events';

// 1. synchronous throw
try {
  JSON.parse('{');
} catch (err) {
  console.log('1 sync   :', (err as Error).name);
}

// 2. error-first callback
readFile('does-not-exist.txt', (err) => {
  console.log('2 callback:', err?.code);
});

// 3. promise rejection
try {
  await readFilePromise('does-not-exist.txt');
} catch (err) {
  console.log('3 promise :', (err as NodeJS.ErrnoException).code);
}

// 4. 'error' event
const emitter = new EventEmitter();
emitter.on('error', (err: Error) => console.log('4 event   :', err.message));
emitter.emit('error', new Error('something failed'));

// A wrapped error keeps its cause
try {
  try {
    await readFilePromise('does-not-exist.txt');
  } catch (err) {
    throw new Error('could not load the catalogue', { cause: err });
  }
} catch (err) {
  console.log('wrapped  :', (err as Error).message, '<-', ((err as Error).cause as NodeJS.ErrnoException).code);
}
```

Run with `npx tsx src/day13/channels.ts`. Expected output (order of line 2 may vary slightly relative to 3):

```text
1 sync   : SyntaxError
3 promise : ENOENT
2 callback: ENOENT
4 event   : something failed
wrapped  : could not load the catalogue <- ENOENT
```

### What the default policy does

```bash
# 1. a throw in a timer: try/catch cannot catch it, the process dies
node -e "try { setTimeout(() => { throw new Error('late') }, 0) } catch { console.log('never') }"; echo "exit: $?"
# Error: late ... exit: 1

# 2. a floating promise
node -e "(async () => { throw new Error('floating') })(); setTimeout(() => console.log('not reached'), 100)"; echo "exit: $?"
# Error: floating ... exit: 1   (unhandled rejection is fatal by default)

# 3. the same with a handler that only logs: the process survives (and that is the danger)
node -e "process.on('unhandledRejection', (e) => console.log('logged:', e.message)); (async () => { throw new Error('floating') })(); setTimeout(() => console.log('still running'), 100)"
# logged: floating
# still running
```

### The process-level safety net

`src/lib/process-handlers.ts`:

```ts
export interface FatalHandlerOptions {
  /** Stop accepting work and release resources. Resolve when done. */
  shutdown: () => Promise<void>;
  /** Hard limit, in ms, before we exit regardless. */
  timeoutMs?: number;
  log?: (message: string, err: unknown) => void;
}

export function installProcessHandlers({ shutdown, timeoutMs = 5000, log = console.error }: FatalHandlerOptions): void {
  let fatalInProgress = false;

  const fatal = (kind: string, err: unknown): void => {
    log(`FATAL ${kind}`, err);
    if (fatalInProgress) return;
    fatalInProgress = true;

    const deadline = setTimeout(() => process.exit(1), timeoutMs);
    deadline.unref();
    shutdown().then(
      () => process.exit(1),         // exit non-zero: a supervisor must see this as a failure
      () => process.exit(1),
    );
  };

  process.on('uncaughtException', (err) => fatal('uncaughtException', err));
  process.on('unhandledRejection', (reason) => fatal('unhandledRejection', reason));
}
```

Note that the process exits with **1 even after a clean shutdown**: it is a crash that we handled politely, and the supervisor should know.

## Build (20 min)

**Goal:** replace ad-hoc status errors with a proper hierarchy, add the process-level safety net, and prove how each failure kind behaves.

**Steps**

1. Create `src/lib/errors.ts` with `AppError` as above and subclasses used by the lab: `NotFoundError(what, id)`, `ConflictError(code, message)`, `ValidationError(details)` (422, code `VALIDATION_ERROR`), `BadRequestError(code, message)` (400), `PayloadTooLargeError(limit)` (413), `UnsupportedMediaTypeError()` (415), `MethodNotAllowedError(allow)` (405).
2. Replace every `HttpError` in the lab with these classes (`HttpError` disappears). The router's reply mapping now uses `err instanceof AppError && err.isOperational`; everything else is logged with its stack and answered with a generic 500.
3. Add `src/lib/process-handlers.ts` and call `installProcessHandlers` in `server.ts`, passing the graceful `shutdown` function from Day 11.
4. Add dev-only routes (only when `NODE_ENV !== 'production'`):
   - `GET /_debug/throw`: throws synchronously inside the handler.
   - `GET /_debug/reject`: `await`s a rejected promise inside the handler (caught by the router's `try`/`catch`).
   - `GET /_debug/uncaught`: `setTimeout(() => { throw new Error('uncaught in timer') }, 10)` and responds 202.
   - `GET /_debug/floating`: calls `(async () => { throw new Error('floating') })()` without awaiting and responds 202.
5. Add `@typescript-eslint/no-floating-promises` to your lint config, or note in `notes/day-013.md` how you would, and show that it flags `/_debug/floating`.

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/_debug/throw      # 500
curl -s localhost:3000/_debug/throw                                       # {"error":{"code":"INTERNAL_ERROR","message":"Internal server error"}}  (no stack!)
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/_debug/reject     # 500
curl -s localhost:3000/health                                             # still {"status":"ok"}: the process survived both

curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/_debug/uncaught   # 202
# the server logs "FATAL uncaughtException", shuts down and exits with code 1 within a few seconds

npm run dev &                                                              # restart
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/_debug/floating   # 202
# the server logs "FATAL unhandledRejection" and exits with code 1

curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products/999      # 404 with code PRODUCT_NOT_FOUND
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products -d 'x'   # 415
```

<details>
<summary>Solution</summary>

`src/lib/errors.ts`:

```ts
export interface AppErrorOptions {
  cause?: unknown;
  details?: unknown;
  isOperational?: boolean;
}

export class AppError extends Error {
  readonly details?: unknown;
  readonly isOperational: boolean;

  constructor(
    readonly statusCode: number,
    readonly code: string,
    message: string,
    options: AppErrorOptions = {},
  ) {
    super(message, { cause: options.cause });
    this.name = new.target.name;
    this.details = options.details;
    this.isOperational = options.isOperational ?? true;
  }
}

export class NotFoundError extends AppError {
  constructor(what: string, id: string | number) {
    super(404, `${what.toUpperCase()}_NOT_FOUND`, `${what} ${id} not found`);
  }
}

export class ConflictError extends AppError {
  constructor(code: string, message: string) {
    super(409, code, message);
  }
}

export class BadRequestError extends AppError {
  constructor(code: string, message: string, options?: AppErrorOptions) {
    super(400, code, message, options);
  }
}

export class ValidationError extends AppError {
  constructor(details: unknown) {
    super(422, 'VALIDATION_ERROR', 'Validation failed', { details });
  }
}

export class PayloadTooLargeError extends AppError {
  constructor(limitBytes: number) {
    super(413, 'PAYLOAD_TOO_LARGE', `Body exceeds ${limitBytes} bytes`);
  }
}

export class UnsupportedMediaTypeError extends AppError {
  constructor() {
    super(415, 'UNSUPPORTED_MEDIA_TYPE', 'Content-Type must be application/json');
  }
}

export class MethodNotAllowedError extends AppError {
  constructor(readonly allow: string) {
    super(405, 'METHOD_NOT_ALLOWED', 'Method not allowed here');
  }
}
```

The reply mapping:

```ts
export function errorReply(err: unknown): Reply {
  if (err instanceof AppError && err.isOperational) {
    return {
      status: err.statusCode,
      ...(err instanceof MethodNotAllowedError ? { headers: { Allow: err.allow } } : {}),
      body: { error: { code: err.code, message: err.message, ...(err.details !== undefined ? { details: err.details } : {}) } },
    };
  }
  console.error('unhandled error', err);            // full detail to the log, including stack and cause
  return { status: 500, body: { error: { code: 'INTERNAL_ERROR', message: 'Internal server error' } } };
}
```

Debug routes (registered only outside production):

```ts
if (config.nodeEnv !== 'production') {
  router
    .get('/_debug/throw', () => { throw new TypeError('programmer error: x is not a function'); })
    .get('/_debug/reject', async () => { await Promise.reject(new Error('rejected in handler')); return { status: 200 }; })
    .get('/_debug/uncaught', () => { setTimeout(() => { throw new Error('uncaught in timer'); }, 10); return { status: 202 }; })
    .get('/_debug/floating', () => { void (async () => { throw new Error('floating'); })(); return { status: 202 }; });
}
```

(With `void` the lint rule is satisfied on purpose, which hides the floating promise from the linter; to see the rule fire, remove the `void` and the rule reports it.)

Why the first two routes return 500 and keep the process alive: both errors happen **inside** the `try` in the server callback (the `async` handler's rejection is awaited by `dispatch`'s caller), so they become replies. The last two escape every `try`, so they reach the process-level handlers. That is the difference between "contained in one request" and "state unknown".

</details>

## Pitfalls

- **Expecting `try`/`catch` to catch errors from callbacks, timers or un-awaited promises.** It cannot.
- **Floating promises.** Calling an `async` function without `await`, `.catch` or `void` plus explicit handling. Lint for it.
- **`catch (err) {}` that swallows everything.** If you cannot handle an error, rethrow it. Empty catches hide outages.
- **Handling `uncaughtException` by continuing.** The process is in an unknown state. Log, clean up, exit.
- **Matching on `err.message`.** Use `err.code` or `instanceof`.
- **Throwing strings or plain objects.** No stack, no `instanceof`.
- **Losing the cause.** `throw new Error('failed')` inside a `catch` discards the original. Pass `{ cause }`.
- **Leaking internals to clients.** Stack traces and SQL errors in responses help attackers.
- **Logging an error and rethrowing it at every layer.** The same error appears ten times in the logs. Log where it is *handled*.
- **Using exceptions for expected control flow** (such as "key not found") in hot paths: it is slow and noisy. Return `undefined` or a result value.
- **`Promise.all` for independent work where you need every result.** One failure hides the others; use `allSettled`.

## Interview corner

**1. [J] How do you handle errors in async/await code?**
Wrap the awaited calls in `try`/`catch`, or let the error propagate to a layer that handles it (a central error handler in a web app). The important rule is `await`: a rejection is only caught by the `try` if the promise is awaited inside it.
*Follow-up: what if you call an async function without `await`?* The rejection escapes the `try`/`catch`; if nothing handles it, Node reports an unhandled rejection and by default exits the process.

**2. [J] What is the difference between `throw` in a callback and in a promise?**
A `try`/`catch` around a function that takes a callback does not catch an exception thrown later inside the callback, because it runs on a different stack. In a promise, a throw becomes a rejection that `await` or `.catch` can handle. That is a main reason to prefer promises to callbacks.
*Follow-up: how do error-first callbacks work?* Node's callback API passes the error as the first argument (`(err, data) => …`); you check `err` first.

**3. [J] What happens when a promise is rejected and nobody handles it?**
Node emits `unhandledRejection`; since Node 15 the default behavior is to throw it as an uncaught exception, so the process prints the error and exits with code 1.
*Follow-up: can you change this?* With `--unhandled-rejections` or a process handler, but I would keep the default and fix the missing handling.

**4. [M] What is the difference between operational and programmer errors, and how do you treat each in a server?**
Operational errors are expected run-time failures in a correct program: a database outage, a timeout, invalid input. I handle them: return an appropriate status, retry or degrade, log at warn/error. Programmer errors are bugs: undefined access, wrong types. I can't handle them meaningfully at run time, so I log full detail, return a generic 500 for the affected request, and if the error escaped all handlers, restart the process, then fix the code.
*Follow-up: where do you encode the distinction?* A flag or class hierarchy on my error type (`isOperational`), which the central error handler uses to choose between the specific response and a generic 500.

**5. [M] Why should you not keep running after an `uncaughtException`?**
The exception interrupted code at an arbitrary point, leaving the process in an unknown state: resources not released, partly updated data, locks held, a response half written. Continuing risks subtle corruption that is hard to diagnose. The Node docs say the handler should do synchronous cleanup and then exit. Because supervisors restart processes quickly, a clean restart is safer than a limping process.
*Follow-up: but doesn't one bad request then take down all other requests?* Only if the error escapes the per-request handling. Frameworks catch handler errors per request (so only that request fails). For the ones that escape, a graceful shutdown with a deadline finishes in-flight requests, and running several instances behind a load balancer hides the restart.

**6. [M] What is `Error.cause` and why use it?**
An ES2022 option, `new Error(msg, { cause })`, that links a higher-level error to the lower-level one that triggered it. It lets you present a meaningful error (`could not load order`) without losing the original (`ECONNRESET`), and loggers can print the whole chain.
*Follow-up: how do you choose between wrapping and rethrowing?* Wrap when you add meaning or translate between layers (a database error to a domain error); rethrow unchanged when you add nothing.

**7. [S] You have a service that occasionally logs `unhandledRejection` and carries on because someone added a handler that only logs. What are the risks and what do you do?**
Each such rejection is a failure nobody planned for, so some operation did not complete: a missing write, a leaked resource, a request that hangs. Logging and continuing converts a loud failure into silent data inconsistency. I'd treat it as an incident: capture the stack and context, find the missing `await` or `.catch` (lint rule for floating promises, code search for unawaited calls), change the handler to log and shut down gracefully, and rely on the supervisor and redundant instances so a crash is cheap. Add a metric and alert on unhandled rejections so recurrences are visible.
*Follow-up: what if the crashes now cause an outage?* That is the signal that the underlying bug needs priority; meanwhile, limit blast radius with multiple instances, fast restarts, and a canary rollout, not by hiding the error.

**8. [S] Design the error model for a service with many modules and several clients.**
One base error type with an HTTP status, a stable machine-readable code, a safe message, optional details and a cause; a flag for operational vs unexpected; subclasses or factories for the common cases. Domain code throws domain-level errors (`InsufficientStock`), the HTTP layer maps them to statuses in one place, and infrastructure errors (database, gRPC, network) are translated at the boundary into either operational errors (`503 DEPENDENCY_UNAVAILABLE`, `504 UPSTREAM_TIMEOUT`) or unexpected ones. A single error body shape for every route, codes documented in the API contract, never leaking internals, request id in every error response and every log line, and tests that assert the mapping so changes are deliberate.
*Follow-up: how do you keep codes stable as the code evolves?* Treat codes as part of the public contract: add, never reuse or repurpose; deprecate through the same process as other API changes.

## In a real codebase

The repository implements the design from the last interview question. [src/lib/app-error.ts](../../../../src/lib/app-error.ts) is an `AppError` with `statusCode`, a `code` string and optional `details`; the central handler in [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts) maps `AppError` to its status and the single body shape `{ error: { message, code, details? } }`, and treats everything else as unexpected: it logs the full error and answers a generic 500 `INTERNAL_ERROR` without leaking detail. [src/lib/grpc-error.ts](../../../../src/lib/grpc-error.ts) is a clean example of translating errors at a boundary. A gRPC failure carries a numeric status; `toAppError` maps `INVALID_ARGUMENT` to 400, `NOT_FOUND` to 404, `UNAVAILABLE` to 503 and `DEADLINE_EXCEEDED` to 504, and falls back to 502 for anything unrecognised, so no raw gRPC error escapes to a client. What the repository does not have is process-level handling: `src/server.ts` registers only `SIGINT` and `SIGTERM`, so an unhandled rejection or uncaught exception follows Node's defaults (print and exit with code 1) with no graceful drain. That is a reasonable default for a service that runs under a restarting supervisor; the `installProcessHandlers` you wrote today adds the polite version. Also note that `AppError` has no `isOperational` flag: the central handler distinguishes by `instanceof`, which is the same idea in a simpler form.

## Further reading

- Node.js docs, Process: `uncaughtException` and `unhandledRejection`: https://nodejs.org/api/process.html#event-uncaughtexception
- Node.js docs, Errors: https://nodejs.org/api/errors.html
- Node.js docs, `AbortError` and error handling in `events`: https://nodejs.org/api/events.html#error-events
