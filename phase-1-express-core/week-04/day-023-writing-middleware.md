# Day 23: Writing middleware

**Day 23 · Phase 1: Express core · Week 4 · Level: Junior to Mid**

## Goal

By the end of today you can:

- write production-quality middleware: configurable factories, correct `next` handling, cleanup on `close`;
- implement a request-id middleware that accepts a trusted incoming id, validates it, generates one otherwise, and puts it on the response, the request and the logs;
- extend Express's `Request` type with your own fields through TypeScript declaration merging, and say when a different mechanism is better.

## Recall (10 min)

1. (Yesterday) What does a body parser do when the content type does not match, and what is `req.body` then in Express 5?
2. (Two days ago) What does `next('router')` do?
3. (Fifteen days ago, Day 8) Why must an `async` listener on an emitter be wrapped in `try`/`catch`?

<details>
<summary>Answers</summary>

1. It skips the request silently, so `req.body` is `undefined`. A content-type guard (415) or validation answers.
2. It leaves the current router entirely and continues in the parent after the router's mount point.
3. `emit` does not await listeners; a rejection from an async listener is an unhandled rejection, which crashes the process by default.

</details>

## Concept (25 min)

### Anatomy of a good middleware

A middleware that will survive production has these properties:

1. **One job.** "Attach the request id" is a middleware. "Attach the request id, parse the user, log, and rate limit" is a bug magnet.
2. **A factory when it has options.** `export function requestId(options?: RequestIdOptions): RequestHandler` returns a closure, so configuration is read once at startup, validated early, and tests can build variants.
3. **Every code path ends.** Respond, call `next()`, or call `next(err)`. Review every `if` branch; the branch you forgot hangs a request.
4. **No hidden shared state.** A module-level `let current = …` shared by requests is a data-leak bug: the next request overwrites it while the first still runs. Per-request state lives on `req`, `res.locals` or `AsyncLocalStorage` (Day 79).
5. **Cleans up.** Anything started (timers, listeners) is cleared on `res.on('close')`, which fires whether the response finished or the client disconnected.
6. **Cheap.** It runs for every request that reaches it. No synchronous I/O, no regexes with backtracking on attacker-controlled input.
7. **Typed.** Anything it adds to `req` or `res` is declared in a type, not accessed through `any`.

The shape:

```ts
import type { NextFunction, Request, RequestHandler, Response } from 'express';

export interface MyOptions { header?: string }

export function myMiddleware(options: MyOptions = {}): RequestHandler {
  const header = (options.header ?? 'x-something').toLowerCase();    // validated once, at startup
  return (req: Request, res: Response, next: NextFunction): void => {
    // ...per-request work...
    next();
  };
}
```

### A request id

A **request id** is a unique identifier attached to every request and repeated in every log line, every error response and every call to another service made on its behalf. When a customer reports "my order failed at 14:03", the id turns a haystack of logs into a single thread. When a request passes through a gateway, your service and a worker, a shared id lets you follow it across all three (Days 78, 79 and 82 build on it).

Design decisions:

| Question | Answer |
| -------- | ------ |
| Generate or accept? | **Both.** If an upstream proxy or gateway (which you trust) already assigned an id, reuse it so one id spans the whole chain. Otherwise generate one. |
| Format when generating | `crypto.randomUUID()` (a random UUID v4). Short counters (1, 2, 3) restart on every process start and collide across instances. |
| Validate incoming ids? | **Yes.** The header is client input. Accept only a safe pattern and length (for example `^[A-Za-z0-9._:-]{8,128}$`); otherwise ignore it and generate your own. Without this, a client can inject very long strings or look-alike text into your logs and into the headers you return. (Node already rejects control characters such as newlines in header values, so classic header injection does not reach you, but length and charset still matter.) |
| Where is it stored | `req.id` (typed), `res.locals.requestId`, the `X-Request-Id` response header, every log line, every error body |
| Echo it in the response? | Yes: clients and support staff quote it back to you |
| Forward downstream? | Yes: send the same `X-Request-Id` on outgoing HTTP calls so the chain is traceable |

```ts
import { randomUUID } from 'node:crypto';
import type { RequestHandler } from 'express';

const SAFE_ID = /^[A-Za-z0-9._:-]{8,128}$/;

export interface RequestIdOptions {
  header?: string;                 // default 'X-Request-Id'
  trustIncoming?: boolean;         // default false: only true behind a proxy you control
}

export function requestId({ header = 'X-Request-Id', trustIncoming = false }: RequestIdOptions = {}): RequestHandler {
  return (req, res, next) => {
    const incoming = trustIncoming ? req.get(header) : undefined;
    const id = incoming !== undefined && SAFE_ID.test(incoming) ? incoming : randomUUID();
    req.id = id;                    // typed by the declaration below
    res.locals.requestId = id;
    res.setHeader(header, id);
    next();
  };
}
```

`trustIncoming` defaults to **false**: an id sent by an arbitrary client is only useful if you control what it contains. Behind your own gateway, which overwrites the header, set it to `true`. Even then, the regular expression is the second line of defense.

### Extending `Request`: declaration merging

TypeScript's `Request` type does not have an `id` property, and writing `req.id = id` is a compile error. You tell the compiler about it by **declaration merging**: interfaces with the same name in the same namespace are merged. `@types/express` declares `Request` inside the global `Express` namespace specifically so you can add to it.

```ts
// src/types/express.d.ts
declare global {
  namespace Express {
    interface Request {
      id: string;
    }
  }
}

export {};
```

Details that decide whether it works:

- The file is a **module** (it has an `export` or `import`), which is why `export {}` is there. Without it, `declare global` is an error ("Augmentations for the global scope can only be directly nested in external modules").
- It must be **part of the compilation**: placed under a folder included by `tsconfig.json` (`"include": ["src"]`). If the file is not picked up, `req.id` is an error only in some editors.
- `tsx` does not care: it strips types and never reads this file. Only `tsc` (and your editor) do. So a missing declaration shows up in `npm run typecheck`, not at runtime.
- The property is declared **non-optional** (`id: string`), which is a promise: "the request-id middleware ran". If a test or a route mounted before it reads `req.id`, the type lies. For fields that are only sometimes present, declare them optional (`user?: AuthenticatedUser`, as this repository does for the authenticated user).

> Verify: the global `Express.Locals` interface can be merged the same way to type `res.locals` (`declare global { namespace Express { interface Locals { requestId: string } } }`). It is supported by recent `@types/express-serve-static-core`; check the typings of the version you install.

### Alternatives to mutating `req`

Adding properties to `req` is convenient, and it has costs: everything shares one big mutable object, names can collide between middleware, and every consumer depends on an *ordering contract* the type system cannot see. Other options:

| Mechanism | When |
| --------- | ---- |
| `req.id` (merged type) | Few, universal, early fields: request id, authenticated user |
| `res.locals.x` (typed `Locals`) | Per-request values meant for downstream middleware and views; keeps `req` smaller |
| A typed accessor `getUser(req)` that throws if missing | Makes the ordering contract explicit and gives a clear error |
| `AsyncLocalStorage` | Values needed deep in service code without passing `req` around: request id for logging, tenant, transaction (Day 79) |
| Passing explicit parameters | Service layer functions take plain arguments, never `req` (Day 32) |

A good rule: the **HTTP layer** may read `req`; the **service layer** must not know that `req` exists.

### Testing middleware without a server

A middleware is a function, so you can unit-test it with fakes:

```ts
import assert from 'node:assert/strict';

function fakeRes() {
  const headers: Record<string, string> = {};
  return { headers, locals: {} as Record<string, unknown>, setHeader(k: string, v: string) { headers[k] = v; } };
}

const res = fakeRes();
let called = false;
requestId({ trustIncoming: true })(
  { get: () => 'abc-12345678' } as never,
  res as never,
  () => { called = true; },
);
assert.equal(res.headers['X-Request-Id'], 'abc-12345678');
assert.equal(called, true);
```

Integration tests through `supertest` (Day 73) exercise the real ordering as well, and are the better default; fakes shine for pure logic with many branches.

### Wrapping `res`: use with care

The timing middleware of Day 20 wrapped `res.writeHead` to set a header at the last moment. Patching methods of `res` works, but it is invasive: two middleware that both wrap the same method must restore or chain correctly, and a mistake changes every response. Prefer events (`finish`, `close`) when you only need to observe, and the small, well-tested `on-headers` package idea (or a dedicated library) when you need to modify headers late.

## Code

`src/types/express.d.ts`:

```ts
declare global {
  namespace Express {
    interface Request {
      id: string;
    }
  }
}

export {};
```

`src/middlewares/request-id.ts` (the middleware above) and a combined use in `src/app.ts`:

```ts
app.disable('x-powered-by');
app.use(requestId({ trustIncoming: config.trustIncomingRequestId }));
app.use(requestTiming);                    // now logs req.id too
app.use(express.json({ limit: '16kb' }));
```

Updated `requestTiming` log line:

```ts
res.on('finish', () => {
  console.log(JSON.stringify({ id: req.id, method: req.method, url: req.originalUrl, status: res.statusCode, ms: Number(elapsedMs().toFixed(1)) }));
});
```

```bash
curl -si localhost:3000/health | grep -i x-request-id
# X-Request-Id: 3f1c0a5e-...                 a generated UUID

TRUST_INCOMING_REQUEST_ID=true npm run dev &
curl -si -H 'X-Request-Id: client-supplied-123' localhost:3000/health | grep -i x-request-id
# X-Request-Id: client-supplied-123          accepted (valid pattern, trusted)
curl -si -H 'X-Request-Id: bad id with spaces!' localhost:3000/health | grep -i x-request-id
# X-Request-Id: 9b5f...                      rejected, replaced by a generated one
```

## Build (20 min)

**Goal:** add a request id to Stockroom, typed and tested, and have it appear everywhere it will matter.

**Steps**

1. Create `src/types/express.d.ts` and `src/middlewares/request-id.ts` as above. Add `TRUST_INCOMING_REQUEST_ID` (boolean, default false) to `config.ts`, `.env.example` and `createApp` options.
2. Mount `requestId` **first** in `createApp`, before `requestTiming`, so that every later middleware (including a 404 or a parser error) has an id.
3. Update the timing log line to a JSON object containing `id`. Add the id to the JSON bodies of the 404 handler and of every error response you currently produce (`{ error: { code, message, requestId } }`); the central handler of Day 25 will do this once for all.
4. Write `src/lib/outgoing.ts` with `outgoingHeaders(req: Request): Record<string, string>` returning `{ 'X-Request-Id': req.id }`, to be used when this service calls others (Day 111). Document in a comment why it exists.
5. Write `scripts/request-id.test.mjs` using only `node:assert`, importing the compiled or `tsx`-run middleware, covering: generated when none given; accepted when trusted and valid; rejected when invalid (spaces, 200 characters); ignored when `trustIncoming` is false; calls `next()` exactly once. Run it with `npx tsx scripts/request-id.test.mjs`.
6. Introduce a deliberate typing error (read `req.userId` somewhere) and show that `npm run typecheck` fails while `npm run dev` (tsx) still runs. Remove it.

**Acceptance criteria**

```bash
curl -si localhost:3000/health | grep -i '^x-request-id'                 # present, UUID-shaped
curl -s localhost:3000/definitely/missing | jq .error.requestId           # equals the header value of the same response

curl -si -H 'X-Request-Id: ok-id-12345' localhost:3000/health | grep -i '^x-request-id'            # replaced (trust is off by default)
TRUST_INCOMING_REQUEST_ID=true npm run dev &
curl -si -H 'X-Request-Id: ok-id-12345' localhost:3000/health | grep -i '^x-request-id'            # ok-id-12345
curl -si -H "X-Request-Id: $(head -c 300 /dev/zero | tr '\0' a)" localhost:3000/health | grep -i '^x-request-id'   # a fresh UUID (too long)

npx tsx scripts/request-id.test.mjs                                        # all assertions pass
npm run typecheck                                                          # passes with the declaration; fails if you delete src/types/express.d.ts
# the log line for a request contains the same id as its response header
```

<details>
<summary>Solution</summary>

`src/middlewares/request-id.ts` is the code in the Concept section.

`scripts/request-id.test.mjs`:

```js
import assert from 'node:assert/strict';
import { requestId } from '../src/middlewares/request-id.ts';

function run(options, incoming) {
  const headers = {};
  const req = { get: (name) => (name.toLowerCase() === 'x-request-id' ? incoming : undefined) };
  const res = { locals: {}, setHeader: (k, v) => { headers[k] = v; } };
  let nextCalls = 0;
  requestId(options)(req, res, () => { nextCalls++; });
  return { req, res, headers, nextCalls };
}

const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/;

{ // generated when none given
  const { req, headers, nextCalls } = run({}, undefined);
  assert.match(req.id, UUID);
  assert.equal(headers['X-Request-Id'], req.id);
  assert.equal(nextCalls, 1);
}
{ // trusted and valid: kept
  const { req } = run({ trustIncoming: true }, 'abc-12345678');
  assert.equal(req.id, 'abc-12345678');
}
{ // trusted but invalid (spaces, too long): replaced
  assert.match(run({ trustIncoming: true }, 'bad id with spaces').req.id, UUID);
  assert.match(run({ trustIncoming: true }, 'a'.repeat(200)).req.id, UUID);
}
{ // not trusted: always generated
  assert.match(run({ trustIncoming: false }, 'abc-12345678').req.id, UUID);
}
{ // res.locals mirrors it
  const { req, res } = run({}, undefined);
  assert.equal(res.locals.requestId, req.id);
}
console.log('request-id: all assertions passed');
```

(`tsx` can import a `.ts` file from a `.mjs` script as shown.)

`src/lib/outgoing.ts`:

```ts
import type { Request } from 'express';

/** Headers to add to every outgoing HTTP call made on behalf of a request, so the request id spans services. */
export function outgoingHeaders(req: Request): Record<string, string> {
  return { 'X-Request-Id': req.id };
}
```

Why the typecheck check matters: `tsx` strips types, so a missing or wrong declaration never breaks `npm run dev`. The declaration is verified only by `tsc`, which is why `npm run typecheck` belongs in CI (Day 76) and in a pre-commit hook.

</details>

## Pitfalls

- **Trusting an incoming `X-Request-Id` without validation.** Lets clients inject long or misleading values into logs and responses.
- **Generating ids with counters.** They restart with the process and repeat across instances, so two requests share an id.
- **Mounting the request-id middleware late.** Earlier middleware and error paths have no id, and the logs for the most interesting requests (failures) lack it.
- **Per-request data in module-level variables.** Concurrent requests overwrite it. Use `req`, `res.locals` or `AsyncLocalStorage`.
- **A declaration file outside `include`.** The editor may accept it while `tsc` rejects, or the reverse.
- **Declaring a field non-optional when a route can run without the middleware.** The type claims something that is not true (a `TypeError` at run time).
- **Middleware that does `await` work before `next()` without error handling in Express 4.** In 5 rejections are forwarded; in 4 they hang the request.
- **Wrapping `res.end`/`writeHead` twice** (two libraries). Test the combination; prefer events.
- **Forgetting to clear timers or listeners on `close`.** Leaks per request.
- **Putting business rules in middleware.** It makes the rule apply to unrelated routes and hides it from the service layer.

## Interview corner

**1. [J] What is middleware and how do you write a configurable one?**
A function `(req, res, next)` that runs in the request cycle. For options I write a factory that takes the options once and returns the middleware function, so configuration is validated at startup and tests can create variants, for example `requireRole('manager')` or `rateLimit({ max: 10 })`.
*Follow-up: what must every code path of a middleware do?* Respond, call `next()` or call `next(err)`; otherwise the request hangs.

**2. [J] What is a request id and why add one?**
A unique id for each request, returned in a response header and included in every log line and error response. It lets you find all log entries of one request, correlate a customer's report with logs, and follow the request across services if the id is forwarded.
*Follow-up: how do you generate it?* `crypto.randomUUID()`, or accept a valid one from a trusted upstream.

**3. [J] How do you add a custom property to `req` in TypeScript?**
Merge into the global `Express.Request` interface from a module file (`declare global { namespace Express { interface Request { id: string } } }` plus `export {}`), included in `tsconfig`. Optional properties are declared with `?` if the middleware that sets them may not have run.
*Follow-up: does this change run-time behavior?* No, it only informs the compiler; `tsx` ignores it and only `tsc` checks it.

**4. [M] Why should you validate an incoming `X-Request-Id`, and should you trust it at all?**
It is client input that ends up in logs, response headers and downstream calls, so unbounded length or odd characters could pollute logs or be used to confuse tracing. I only accept it from a source I trust (my own gateway that overwrites it), and even then match a strict pattern and length; otherwise I generate my own.
*Follow-up: what if the gateway generates one and my service generates another?* Then there are two ids per request and the chain is broken; a service behind the gateway should reuse the gateway's id and log it.

**5. [M] Where would you store per-request data, and what are the trade-offs?**
On `req` with merged types for a few universal fields (id, user); on `res.locals` for data passed between middleware; in `AsyncLocalStorage` for values needed deep in code that does not receive `req` (request id for logs, tenant, transaction). Mutating `req` couples code to middleware order and name collisions are possible; `AsyncLocalStorage` hides the dependency but avoids threading `req` through every function.
*Follow-up: what is wrong with a module-level variable?* All concurrent requests share it, so values from one request leak into another.

**6. [M] How do you test a middleware?**
Two ways. Unit-test it as a plain function with fake `req`, `res` and `next` for branch-heavy logic. Integration-test it through the real app with `supertest`, which also covers ordering and interaction with other middleware. I prefer integration tests by default and use fakes for pure functions inside the middleware.
*Follow-up: what must a test of a middleware assert besides the happy path?* That `next` is called exactly once on success, never when the middleware responds, and that failures produce the right status and do not leak internals.

**7. [S] How do you propagate a correlation id across HTTP, queues and logs in a service-oriented system?**
Treat it as part of the request context: the edge assigns or accepts it; the service stores it in `AsyncLocalStorage` so logging, HTTP clients and queue producers read it without parameters; HTTP clients add `X-Request-Id` (or `traceparent` when using distributed tracing); producers put it in message headers; consumers restore it into their own context and logs; and error responses include it. With OpenTelemetry the trace and span ids supersede the custom id, and the log formatter attaches both (Days 79 and 82). The main risks are paths that drop the context (new threads, callbacks that escape the async context) and untrusted ids.
*Follow-up: how do you spot services that break the chain?* Query the logs for an id and see which services' entries are missing, and add a test that makes a call through the chain and asserts the same id at each hop.

**8. [S] A teammate wants to put request validation, authentication, tenant resolution and audit logging in one `appMiddleware`. What do you say?**
Split it. A single large middleware has unclear failure modes, cannot be reordered or reused per route (public routes should skip authentication, health checks skip tenant resolution), is hard to test, and tends to grow hidden coupling. I'd make four small ones with explicit contracts (what they require and provide on the request), compose them per router, and test each independently; a typed accessor or a `Locals` interface makes "tenant must exist here" explicit rather than a convention.
*Follow-up: how do you keep the composed order from being broken by accident?* Compose in one function (`protectedStack = [authenticate, resolveTenant, audit]`) used everywhere, with a test that routes cannot be registered on the protected router without it.

## In a real codebase

The codebase already uses declaration merging, in [src/types/express.d.ts](../../../../src/types/express.d.ts): inside `declare global { namespace Express { interface Request { … } } }` it adds `user?: AuthenticatedUser`, imported as a type from `src/middlewares/auth.types.ts`, followed by `export {}`. The property is **optional**, matching the contract that the `auth` middleware may not have run for a route, so handlers must check it; the lesson's `id: string` would be non-optional because the id middleware is mounted first on every request. The request logger, [src/middlewares/request-logger.ts](../../../../src/middlewares/request-logger.ts), is `pinoHttp({ logger })`, and `pino-http`'s default id generator (in `node_modules/pino-http/logger.js`) returns `req.id || ++counter`, a small incrementing integer, not a UUID: it does not read `X-Request-Id`, restarts at 1 after every deployment and collides across instances. For a service behind a gateway you would pass `genReqId` to reuse the gateway's id and fall back to `randomUUID()`, which is exactly the middleware you just wrote, expressed as a `pino-http` option (Day 27 and Day 79).

## Further reading

- Express documentation, "Writing middleware for use in Express apps": https://expressjs.com/en/guide/writing-middleware.html
- TypeScript handbook, "Declaration Merging" and "Modules, Augmentation": https://www.typescriptlang.org/docs/handbook/declaration-merging.html
- Node.js docs, `crypto.randomUUID()`: https://nodejs.org/api/crypto.html#cryptorandomuuidoptions
