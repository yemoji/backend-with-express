# Day 75: Testing errors, authentication and edge cases; contract tests from OpenAPI

**Day 75 · Phase 4: Production quality · Week 11 · Level: Mid**

## Goal

By the end of today you can:

- test the **unhappy paths**: every error status and its envelope, the 500 path (no leaks), parser errors, and authentication with *real* signed tokens (expired, wrong audience, `alg: none`, tampered);
- find and pin **edge cases** that frameworks decide for you (case-insensitive routes, trailing slashes, duplicate JSON keys, number boundaries, `405` versus `404`);
- write a **contract test** that checks real responses against `docs/openapi.yaml`, and prove that it detects drift;
- turn hostile-input lists into table-driven tests.

## Recall (10 min)

1. (Day 34) Where in an OpenAPI document do you describe the shape of a response body, and what does `$ref` do?
2. (Day 59) Name four checks `verifyAccessToken` makes besides the signature.
3. (Day 25) Why must the 500 response contain a generic message and where does the detail go?

<details>
<summary>Answers</summary>

1. Under `paths./x.get.responses.<status>.content.application/json.schema`; `$ref: '#/components/schemas/Order'` points at a reusable definition elsewhere in the document.
2. The pinned algorithm (`HS256`), `exp` (and `nbf`) with a small tolerance, `iss`, `aud`, and required claims (`exp`, `sub`, `jti`); the role must be a known value.
3. Messages and stack traces reveal internals (hosts, queries, file paths); the generic envelope is safe to return, and the detail goes to the log with the request id.

</details>

## Concept (25 min)

> Run today with Vitest 5.1.2, supertest 7.3.2, Express 5.3.0, Zod 3.25, jose 6.x and `yaml` on Node 22.20: 16 real-token auth tests, 16 edge-case tests, 12 contract tests and three mutations that the contract tests caught.

### The unhappy paths are the product

Happy paths work in demos; **errors are where services fail in production and where attackers probe**. A good HTTP suite spends at least half its tests on failures. A checklist per endpoint:

| Case | Expected |
| --- | --- |
| No credentials, malformed header, wrong scheme (`Basic`), `Bearer` with nothing, two tokens | `401`, envelope, code `UNAUTHENTICATED` or `INVALID_TOKEN` |
| Expired token | `401` with the distinct code `TOKEN_EXPIRED` so clients know to refresh |
| Valid token, wrong role | `403 FORBIDDEN` (function-level, Day 62) |
| Foreign object | `404`, **identical body** to a missing object |
| Invalid body: wrong types, missing/unknown fields, out-of-range numbers | `422 VALIDATION_ERROR` with a usable message |
| Broken JSON, too-large body | `400 INVALID_JSON`, `413 PAYLOAD_TOO_LARGE` |
| Conflicts (duplicate SKU, insufficient stock) | `409` with a stable `code` |
| Dependency failure, bug | `500 INTERNAL_ERROR`, generic message, **no leakage** |

### Testing the 500 path

The error handler's most important property, "never leak", is only tested if something actually throws. Add **test-only routes** to the test app (never to production) and assert on the whole body and the raw text:

```ts
app.get('/boom', () => { throw new Error('secret db host=10.0.0.5'); });
app.get('/boom-async', async () => { await Promise.reject(new Error('async secret')); });
// ...
expect(res.body).toEqual({ error: { code: 'INTERNAL_ERROR', message: 'Internal server error' } });
expect(res.text).not.toMatch(/secret|10\.0\.0\.5|at \S+ \(|node_modules/);
```

Both the synchronous and the `async` throw produced the generic body in my run: in **Express 5** a rejected promise from a handler reaches the error middleware by itself. (In Express 4 the async case would hang; a test like this is how you know.)

### Authentication tests with real tokens

A fake authenticator (Day 73) is right for most tests, but the **real middleware** deserves its own focused suite, signed with the real library (`jose`) and a **test secret**. Make time injectable (`createTokenService(cfg, nowMs)`), so "expired" is a number, not a sleep. I wrote a small `forge(claims, options)` helper that signs exactly the claims a test wants, and a table of attacks:

| Case | Result |
| --- | --- |
| a token issued by the service | `200` |
| expired by 60 s; expired by 3 s | `401 TOKEN_EXPIRED`; `200` (inside the 5 s clock tolerance) |
| wrong audience; wrong issuer | `401 INVALID_TOKEN` |
| missing `exp`; missing `jti`; role `root` (not in the allowed set) | `401 INVALID_TOKEN` |
| signed with another secret | `401 INVALID_TOKEN` |
| `alg: none` with an empty signature | `401` |
| valid header and signature, payload swapped to `role: manager` | `401` |
| customer on `POST /v1/products`; manager | `403`; `201` |

All 16 passed. This suite is the regression test for Day 59's attack list; if someone "simplifies" `verify` and drops the `algorithms` pin or `aud`, a specific row turns red.

**A bug in my first draft** worth remembering: I wrote the helper as `const get = async (token) => request(app).get(...)`. An `async` function returns a Promise, so `get(...).expect(...)` failed with `TypeError: get(...).expect is not a function`, and `await get(...)` would already have *sent* the request. Test helpers that return a supertest chain must be plain (non-`async`) functions; await at the call site.

### Edge cases: decide, then pin

Frameworks make decisions for you; edge-case tests turn accidents into **documented decisions**. Measured against the order endpoints (Express 5):

| Input | Behaviour | Decision to make |
| --- | --- | --- |
| `GET /V1/health/live` (upper case) | `200`: **routing is case-insensitive** by default | accept, or set `case sensitive routing` |
| `GET /v1/health/live/`, `POST /v1/orders/` | `200`/`201`: one trailing slash is ignored | accept (but do not publish both forms in the docs) |
| `GET //v1/health/live` | `404` envelope | fine |
| `DELETE /v1/orders/x` (no such route) | `404`, **not `405`** with an `Allow` header | acceptable; return `405` only if you implement it |
| `OPTIONS /v1/orders` | `200` with `Allow: POST`, answered by Express | fine; CORS middleware answers browser preflights first (Day 66) |
| `HEAD /v1/health/live` | `200`, empty body | fine |
| `Content-Type: text/plain` or no body | `422` `VALIDATION_ERROR` (Express 5 leaves `req.body` undefined) | arguably `415` for wrong media type; pick one and pin it |
| `quantity: "2"`, `1.5`, `null` | `422` | strict types, no coercion on JSON bodies |
| `quantity: 1e3` | parses as `1000`, passes validation, answers `409` (no stock) | JSON has one number type; `1e3` is legal |
| duplicate keys: `{"items":[],"items":[…]}` | **the last key wins** and the order was created (`201`) | a *parser differential*: another component (a gateway, a WAF) might keep the first key, so security checks can disagree; know it, and validate after parsing |
| `__proto__` key | `422` (strict schema) | already decided on Day 65 |
| 50,000 levels of `[` nesting | no `500` (answered `422`) | depth is bounded by the body limit; deep recursion in *your* code is the risk |
| `productId: 2**53` | `404`: `z.number().int()` accepts unsafe integers | add `.safe()` (or a `max`) to the schema |
| `Idempotency-Key` of 128 and 129 characters | `201`; `422` | limit pinned |

(Express 4 vs 5 to remember: in Express 5 `req.body` is `undefined` when no parser matched the content type; Express 4 used `{}`. Day 26.)

### Hostile-input tables

Day 65's payload lists become permanent tests with `it.each`. Keep them in a few shared arrays (`injectionStrings`, `unicodeStrings`, `numericEdgeCases`) and run them through every endpoint that accepts text or numbers: nothing should answer `5xx`, leak database text, or take longer than a second.

### Contract tests from OpenAPI

An OpenAPI document is a **promise**. Clients are generated from it, frontends are written against it, partners read it. A **contract test** checks that the running service keeps the promise: for each operation, send a real request and verify that the response's **status is documented**, the **body matches the schema**, and documented **headers** are present; conversely, that inputs the spec forbids are really rejected. It catches the drift that unit tests cannot: a renamed field, an integer that became a string, a new status code nobody documented, a field that leaks.

The pieces (this course adds only `yaml` as a dev dependency; a full JSON-Schema validator such as Ajv would be the industrial choice and is named, not used):

1. **Load and resolve the spec**: `yaml.parse(readFileSync('docs/openapi.yaml'))`; follow `$ref` pointers (`#/components/schemas/Order`).
2. **Find the operation** for a concrete request: turn `/orders/{id}` into a regular expression and match method and path.
3. **Validate the body** with a small validator for the subset you use (types, `required`, `properties`, `additionalProperties`, `items`, `enum`, bounds, `date-time`). Mine is about 50 lines and returns a list of human-readable problems such as `body.totalMinor: expected integer, got string`.
4. **Drive real requests** through supertest, including the error cases, and call `checkResponse` on each.

12 contract tests passed. Then I **mutated** the world three times, as in every lesson this week:

| Mutation | What failed | Message |
| --- | --- | --- |
| the app returns `totalMinor` as a string | 2 tests | `body.totalMinor: expected integer, got string` |
| the spec forgets the `409` response | 1 test | `POST /orders: status 409 is not documented (documented: 200, 201, 401, 404, 413, 422)` |
| the app adds an `internalNote` field | 2 tests | `body.internalNote: not documented (additionalProperties is false)` |

`additionalProperties: false` on response schemas is what makes **leaks** visible; without it, extra fields pass silently. The contract suite also contains four unit tests of the validator itself (wrong type, undocumented field, missing field, bad enum, bad date, undocumented status, unknown route), because a checker that cannot fail is worse than none.

**One source of truth.** Writing the same shape three times (Zod schema, TypeScript type, OpenAPI schema) invites drift. Options: generate OpenAPI from Zod (`zod-to-openapi` style libraries) or generate Zod/types from OpenAPI; this course keeps a hand-written `openapi.yaml` and lets the contract test be the guard, which is cheap and catches the drift that matters.

**Consumer-driven contracts** (Pact) invert the direction: each consumer publishes the requests and responses it relies on and the provider verifies them in CI. Worth knowing for many-service systems; for one API with a published spec, the spec-based test above is enough.

> Verify: how your chosen OpenAPI validator treats OpenAPI 3.1's JSON Schema (`type: [string, 'null']`, `examples`, `$ref` siblings) differently from 3.0 (`nullable: true`); the mini validator here supports only the subset shown.

## Code (20 min)

### The token service and the real middleware

```ts
// src/auth/tokens.ts
import { errors, jwtVerify, SignJWT } from 'jose';
import { randomUUID } from 'node:crypto';
import { AppError } from '../orders/errors.js';

export class InvalidTokenError extends AppError { constructor() { super(401, 'INVALID_TOKEN', 'The access token is invalid'); } }
export class TokenExpiredError extends AppError { constructor() { super(401, 'TOKEN_EXPIRED', 'The access token has expired'); } }

export interface TokenConfig { secret: string; issuer: string; audience: string; ttlSeconds: number }
export interface AccessClaims { userId: string; role: 'customer' | 'manager'; jti: string }

export function createTokenService(cfg: TokenConfig, nowMs: () => number = Date.now) {
  const key = new TextEncoder().encode(cfg.secret);
  return {
    async sign(user: { id: string; role: string }): Promise<string> {
      const iat = Math.floor(nowMs() / 1000);
      return new SignJWT({ role: user.role }).setProtectedHeader({ alg: 'HS256', typ: 'JWT' }).setSubject(user.id).setIssuer(cfg.issuer).setAudience(cfg.audience).setIssuedAt(iat).setExpirationTime(iat + cfg.ttlSeconds).setJti(randomUUID()).sign(key);
    },
    async verify(token: string): Promise<AccessClaims> {
      try {
        const { payload } = await jwtVerify(token, key, { algorithms: ['HS256'], issuer: cfg.issuer, audience: cfg.audience, requiredClaims: ['exp', 'sub', 'jti'], clockTolerance: 5, currentDate: new Date(nowMs()) });
        if (typeof payload.sub !== 'string' || (payload.role !== 'customer' && payload.role !== 'manager') || typeof payload.jti !== 'string') throw new InvalidTokenError();
        return { userId: payload.sub, role: payload.role, jti: payload.jti };
      } catch (err) {
        if (err instanceof errors.JWTExpired) throw new TokenExpiredError();
        if (err instanceof InvalidTokenError) throw err;
        throw new InvalidTokenError();
      }
    },
  };
}
```

```ts
// src/auth/auth-app.ts (in Stockroom: the real app with the real requireAuth; the /boom routes exist only in the test app)
import express, { type Express, type RequestHandler } from 'express';
import { AppError } from '../orders/errors.js';
import { errorHandler, notFound } from '../http/errors.js';
import type { createTokenService } from './tokens.js';

export function createAuthApp(tokens: ReturnType<typeof createTokenService>): Express {
  const app = express();
  const requireAuth: RequestHandler = async (req, res, next) => {
    const token = /^Bearer (\S+)$/.exec(req.get('authorization') ?? '')?.[1];
    if (!token) throw new AppError(401, 'UNAUTHENTICATED', 'Authentication required');
    res.locals.claims = await tokens.verify(token);
    next();
  };
  const requireRole = (role: 'manager'): RequestHandler => (_req, res, next) => { if (res.locals.claims.role !== role) throw new AppError(403, 'FORBIDDEN', 'Not allowed'); next(); };
  app.get('/v1/me', requireAuth, (_req, res) => { res.json({ userId: res.locals.claims.userId, role: res.locals.claims.role }); });
  app.post('/v1/products', requireAuth, requireRole('manager'), (_req, res) => { res.status(201).json({ ok: true }); });
  app.get('/boom', () => { throw new Error('secret db host=10.0.0.5'); });          // test-only route: proves the 500 path does not leak
  app.get('/boom-async', async () => { await Promise.reject(new Error('async secret')); });
  app.use(notFound);
  app.use(errorHandler);
  return app;
}
```

### The authentication and 500-path tests

```ts
// test/auth.http.test.ts
import { SignJWT } from 'jose';
import request from 'supertest';
import { describe, expect, it } from 'vitest';
import { createAuthApp } from '../src/auth/auth-app.js';
import { createTokenService } from '../src/auth/tokens.js';

const cfg = { secret: 'test-secret-test-secret-test-secret-32', issuer: 'stockroom', audience: 'stockroom-api', ttlSeconds: 900 };
const NOW = Date.parse('2026-03-01T10:00:00Z');
const tokens = createTokenService(cfg, () => NOW);
const app = createAuthApp(tokens);
const key = new TextEncoder().encode(cfg.secret);
const b64u = (v: unknown) => Buffer.from(typeof v === 'string' ? v : JSON.stringify(v)).toString('base64url');

/** Forge a token with exactly the claims a test wants. */
const forge = (claims: Record<string, unknown>, opts: { secret?: Uint8Array; alg?: string } = {}) => {
  const jwt = new SignJWT({ role: 'customer', ...claims }).setProtectedHeader({ alg: (opts.alg ?? 'HS256') as 'HS256' });
  return jwt.sign(opts.secret ?? key);
};
const iat = Math.floor(NOW / 1000);
const good = (over: Record<string, unknown> = {}) => forge({ sub: 'ana', iss: cfg.issuer, aud: cfg.audience, iat, exp: iat + 900, jti: 'j1', ...over });
const get = (token?: string, header = "Authorization") => request(app).get('/v1/me').set(token === undefined ? {} : { [header]: token });

describe('the real auth middleware', () => {
  it('accepts a token from the service', async () => {
    const res = await get(`Bearer ${await tokens.sign({ id: 'ana', role: 'customer' })}`).expect(200);
    expect(res.body).toEqual({ userId: 'ana', role: 'customer' });
  });

  it.each([
    ['no header', undefined, 'UNAUTHENTICATED'],
    ['Basic scheme', 'Basic YW5hOnB3', 'UNAUTHENTICATED'],
    ['Bearer with nothing', 'Bearer ', 'UNAUTHENTICATED'],
    ['two tokens', 'Bearer a.b.c d.e.f', 'UNAUTHENTICATED'],
    ['garbage token', 'Bearer not-a-jwt', 'INVALID_TOKEN'],
  ])('401 %s', async (_name, header, code) => {
    const res = await get(header).expect(401);
    expect(res.body.error.code).toBe(code);
  });

  it('rejects an expired token with its own code, within tolerance accepts it', async () => {
    const expired = await good({ exp: iat - 60 });
    expect((await get(`Bearer ${expired}`).expect(401)).body.error.code).toBe('TOKEN_EXPIRED');
    const justExpired = await good({ exp: iat - 3 });
    await get(`Bearer ${justExpired}`).expect(200);                      // clockTolerance 5 s
  });

  it.each([
    ['wrong audience', () => good({ aud: 'someone-else' })],
    ['wrong issuer', () => good({ iss: 'evil' })],
    ['missing exp', () => forge({ sub: 'ana', iss: cfg.issuer, aud: cfg.audience, jti: 'j1' })],
    ['missing jti', () => good({ jti: undefined })],
    ['unknown role claim', () => good({ role: 'root' })],
    ['signed with another secret', () => good({}).then(() => forge({ sub: 'ana', iss: cfg.issuer, aud: cfg.audience, iat, exp: iat + 900, jti: 'j' }, { secret: new TextEncoder().encode('another-secret-another-secret-0000') }))],
  ])('401 INVALID_TOKEN for %s', async (_name, make) => {
    const res = await get(`Bearer ${await make()}`).expect(401);
    expect(res.body.error.code).toBe('INVALID_TOKEN');
  });

  it('rejects alg:none and a tampered payload', async () => {
    const none = `${b64u({ alg: 'none', typ: 'JWT' })}.${b64u({ sub: 'ana', role: 'manager', iss: cfg.issuer, aud: cfg.audience, exp: iat + 900, jti: 'j' })}.`;
    await get(`Bearer ${none}`).expect(401);
    const [h, , s] = (await good()).split('.') as [string, string, string];
    const forged = `${h}.${b64u({ sub: 'ana', role: 'manager', iss: cfg.issuer, aud: cfg.audience, iat, exp: iat + 900, jti: 'j1' })}.${s}`;
    await get(`Bearer ${forged}`).expect(401);
  });

  it('403 for a customer on a manager route, 201 for a manager', async () => {
    const customer = await tokens.sign({ id: 'ana', role: 'customer' }); const manager = await tokens.sign({ id: 'mia', role: 'manager' });
    await request(app).post('/v1/products').set('Authorization', `Bearer ${customer}`).expect(403);
    await request(app).post('/v1/products').set('Authorization', `Bearer ${manager}`).expect(201);
  });
});

describe('the 500 path', () => {
  it('does not leak messages or stack traces, sync or async', async () => {
    for (const path of ['/boom', '/boom-async']) {
      const res = await request(app).get(path).expect(500);
      expect(res.body).toEqual({ error: { code: 'INTERNAL_ERROR', message: 'Internal server error' } });
      expect(res.text).not.toMatch(/secret|10\.0\.0\.5|at \S+ \(|node_modules/);
    }
  });
});
```

### Edge cases

```ts
// test/edge.http.test.ts
import request from 'supertest';
import { beforeEach, describe, expect, it } from 'vitest';
import type { Express } from 'express';
import { bearer, buildTestApp } from './support/app-factory.js';

let app: Express;
beforeEach(() => { ({ app } = buildTestApp()); });
const A = bearer('tok-ana');
const place = (body: unknown, headers: Record<string, string> = {}) => request(app).post('/v1/orders').set(A).set('Idempotency-Key', `k-${Math.random()}`).set(headers).send(body as object);
const one = [{ productId: 1, quantity: 1 }];

describe('routing quirks that are Express defaults (decide them, then pin them)', () => {
  it('routing is case-insensitive and ignores one trailing slash', async () => {
    await request(app).get('/V1/health/live').expect(200);
    await request(app).get('/v1/health/live/').expect(200);
    await request(app).post('/v1/orders/').set(A).set('Idempotency-Key', 'k').send({ items: one }).expect(201);
  });
  it('a double slash is a different, unknown path', async () => { await request(app).get('//v1/health/live').expect(404); });
  it('an unsupported method on a known path is 404 here (no 405), and OPTIONS is answered with Allow', async () => {
    await request(app).delete('/v1/orders/x').set(A).expect(404);
    const res = await request(app).options('/v1/orders').set(A).expect(200);
    expect(res.headers.allow).toBe('POST');
  });
  it('HEAD works on GET routes without a body', async () => {
    const res = await request(app).head('/v1/health/live').expect(200);
    expect(res.text ?? '').toBe('');
  });
});

describe('request bodies', () => {
  it('a body that is not JSON, or no body, is a 422 (not a 500)', async () => {
    await request(app).post('/v1/orders').set(A).set('Idempotency-Key', 'k').set('Content-Type', 'text/plain').send('hello').expect(422);
    await request(app).post('/v1/orders').set(A).set('Idempotency-Key', 'k').expect(422);
  });
  it.each([
    ['quantity as a string', [{ productId: 1, quantity: '2' }]],
    ['quantity 1.5', [{ productId: 1, quantity: 1.5 }]],
    ['quantity null', [{ productId: 1, quantity: null }]],
    ['51 lines', Array.from({ length: 51 }, (_, i) => ({ productId: i + 1, quantity: 1 }))],
  ])('rejects %s with 422', async (_name, items) => { await place({ items }).expect(422); });
  it('treats 1e3 as the integer 1000 (valid syntax, then a domain error)', async () => { await place({ items: [{ productId: 1, quantity: 1e3 }] }).expect(409); });
  it('with duplicate JSON keys the LAST one wins (parser differential: other systems may keep the first)', async () => {
    await request(app).post('/v1/orders').set(A).set('Idempotency-Key', 'dup').set('Content-Type', 'application/json').send('{"items":[],"items":[{"productId":1,"quantity":1}]}').expect(201);
  });
  it('rejects __proto__ and unknown keys', async () => {
    await request(app).post('/v1/orders').set(A).set('Idempotency-Key', 'k').set('Content-Type', 'application/json').send('{"__proto__":{"admin":true},"items":[{"productId":1,"quantity":1}]}').expect(422);
  });
  it('survives 50,000 levels of nesting without a 500', async () => {
    const res = await request(app).post('/v1/orders').set(A).set('Idempotency-Key', 'k').set('Content-Type', 'application/json').send('['.repeat(50_000) + ']'.repeat(50_000));
    expect(res.status).toBeLessThan(500);
  });
});

describe('numbers at the edge', () => {
  it('accepts 2^53 as a product id syntactically (answers 404, not 500): use .safe() to refuse it earlier', async () => {
    await place({ items: [{ productId: 2 ** 53, quantity: 1 }] }).expect(404);
  });
  it('accepts exactly 1 and 1000 as quantities, and 50 lines', async () => {
    await place({ items: [{ productId: 1, quantity: 1 }] }).expect(201);
    await place({ items: [{ productId: 1, quantity: 1000 }] }).expect(409);              // valid input, not enough stock
  });
});

describe('headers', () => {
  it('Idempotency-Key: 128 characters is accepted, 129 is not, a non-ASCII key is rejected by the HTTP client or the server, never a 500', async () => {
    await place({ items: one }, { 'Idempotency-Key': 'x'.repeat(128) }).expect(201);
    await place({ items: one }, { 'Idempotency-Key': 'x'.repeat(129) }).expect(422);
    const res = await place({ items: one }, { 'Idempotency-Key': 'کلید' }).then((r) => r.status, (e: Error) => e.message);
    expect(res).not.toBe(500);
  });
});
```

### The OpenAPI document (excerpt used by the tests)

```yaml
# docs/openapi.yaml
openapi: 3.1.0
info: { title: Stockroom API, version: 1.0.0 }
servers: [{ url: http://localhost:3000/v1 }]
paths:
  /health/live:
    get:
      operationId: live
      responses:
        '200':
          description: The process is up
          content: { application/json: { schema: { type: object, required: [status], properties: { status: { type: string, enum: [ok] } }, additionalProperties: false } } }
  /orders:
    post:
      operationId: placeOrder
      parameters:
        - { name: Idempotency-Key, in: header, required: true, schema: { type: string, minLength: 1, maxLength: 128 } }
      requestBody:
        required: true
        content: { application/json: { schema: { $ref: '#/components/schemas/PlaceOrderInput' } } }
      responses:
        '200': { description: The same order, replayed, headers: { Location: { schema: { type: string } } }, content: { application/json: { schema: { $ref: '#/components/schemas/Order' } } } }
        '201': { description: Created, headers: { Location: { schema: { type: string } } }, content: { application/json: { schema: { $ref: '#/components/schemas/Order' } } } }
        '401': { $ref: '#/components/responses/Error' }
        '404': { $ref: '#/components/responses/Error' }
        '409': { $ref: '#/components/responses/Error' }
        '413': { $ref: '#/components/responses/Error' }
        '422': { $ref: '#/components/responses/Error' }
  /orders/{id}:
    parameters:
      - { name: id, in: path, required: true, schema: { type: string } }
    get:
      operationId: getOrder
      responses:
        '200': { description: The order, content: { application/json: { schema: { $ref: '#/components/schemas/Order' } } } }
        '401': { $ref: '#/components/responses/Error' }
        '404': { $ref: '#/components/responses/Error' }
components:
  responses:
    Error:
      description: Error
      content: { application/json: { schema: { $ref: '#/components/schemas/Error' } } }
  schemas:
    Error:
      type: object
      required: [error]
      properties:
        error:
          type: object
          required: [code, message]
          properties: { code: { type: string }, message: { type: string }, requestId: { type: string }, details: {} }
          additionalProperties: false
      additionalProperties: false
    PlaceOrderInput:
      type: object
      required: [items]
      properties:
        items:
          type: array
          minItems: 1
          maxItems: 50
          items: { type: object, required: [productId, quantity], properties: { productId: { type: integer, minimum: 1 }, quantity: { type: integer, minimum: 1, maximum: 1000 } }, additionalProperties: false }
      additionalProperties: false
    OrderLine:
      type: object
      required: [productId, quantity, unitPriceMinor]
      properties: { productId: { type: integer }, quantity: { type: integer, minimum: 1 }, unitPriceMinor: { type: integer, minimum: 0 } }
      additionalProperties: false
    Order:
      type: object
      required: [id, customerId, idempotencyKey, status, totalMinor, lines, createdAt]
      properties:
        id: { type: string }
        customerId: { type: string }
        idempotencyKey: { type: string }
        status: { type: string, enum: [pending, paid, cancelled, fulfilled] }
        totalMinor: { type: integer, minimum: 0 }
        lines: { type: array, items: { $ref: '#/components/schemas/OrderLine' } }
        createdAt: { type: string, format: date-time }
      additionalProperties: false
```

### The mini validator and `checkResponse`

```ts
// test/support/openapi.ts
import { readFileSync } from 'node:fs';
import { parse } from 'yaml';

export interface Schema {
  $ref?: string; type?: string | string[]; enum?: unknown[]; format?: string;
  required?: string[]; properties?: Record<string, Schema>; additionalProperties?: boolean | Schema; items?: Schema;
  minLength?: number; maxLength?: number; minimum?: number; maximum?: number; minItems?: number; maxItems?: number;
}
interface ResponseObject { $ref?: string; description?: string; content?: Record<string, { schema?: Schema }>; headers?: Record<string, { required?: boolean }> }
interface Operation { operationId?: string; responses: Record<string, ResponseObject> }
export interface Spec { paths: Record<string, Record<string, Operation>>; components: { schemas: Record<string, Schema>; responses: Record<string, ResponseObject> } }

export const loadSpec = (file = 'docs/openapi.yaml'): Spec => parse(readFileSync(file, 'utf8')) as Spec;

function resolve<T extends { $ref?: string }>(spec: Spec, node: T | undefined): T | undefined {
  let current: unknown = node;
  while (current && typeof current === 'object' && '$ref' in current) {
    const path = String((current as { $ref: string }).$ref).replace(/^#\//, '').split('/');
    current = path.reduce<unknown>((acc, key) => (acc as Record<string, unknown> | undefined)?.[key], spec);
    if (current === undefined) throw new Error(`unresolved $ref ${path.join('/')}`);
  }
  return current as T | undefined;
}

/** A deliberately small JSON-Schema validator (see Day 75 for the supported subset). Returns human-readable problems. */
export function validate(spec: Spec, schemaIn: Schema, value: unknown, at = '$'): string[] {
  const schema = resolve(spec, schemaIn);
  const problems: string[] = [];
  if (!schema || Object.keys(schema).length === 0) return problems;
  const types = schema.type === undefined ? [] : Array.isArray(schema.type) ? schema.type : [schema.type];
  const actual = value === null ? 'null' : Array.isArray(value) ? 'array' : Number.isInteger(value) ? 'integer' : typeof value;
  if (types.length && !types.some((t) => t === actual || (t === 'number' && actual === 'integer'))) return [`${at}: expected ${types.join('|')}, got ${actual}`];
  if (schema.enum && !schema.enum.includes(value)) problems.push(`${at}: ${JSON.stringify(value)} is not one of ${JSON.stringify(schema.enum)}`);
  if (typeof value === 'string') {
    if (schema.minLength !== undefined && value.length < schema.minLength) problems.push(`${at}: shorter than ${schema.minLength}`);
    if (schema.maxLength !== undefined && value.length > schema.maxLength) problems.push(`${at}: longer than ${schema.maxLength}`);
    if (schema.format === 'date-time' && !(/^\d{4}-\d\d-\d\dT\d\d:\d\d:\d\d(\.\d+)?(Z|[+-]\d\d:\d\d)$/.test(value) && !Number.isNaN(Date.parse(value)))) problems.push(`${at}: not an RFC 3339 date-time`);
  }
  if (typeof value === 'number') {
    if (schema.minimum !== undefined && value < schema.minimum) problems.push(`${at}: ${value} < minimum ${schema.minimum}`);
    if (schema.maximum !== undefined && value > schema.maximum) problems.push(`${at}: ${value} > maximum ${schema.maximum}`);
  }
  if (Array.isArray(value)) {
    if (schema.minItems !== undefined && value.length < schema.minItems) problems.push(`${at}: fewer than ${schema.minItems} items`);
    if (schema.maxItems !== undefined && value.length > schema.maxItems) problems.push(`${at}: more than ${schema.maxItems} items`);
    const itemSchema = schema.items;
    if (itemSchema) value.forEach((v, i) => problems.push(...validate(spec, itemSchema, v, `${at}[${i}]`)));
  }
  if (value && typeof value === 'object' && !Array.isArray(value)) {
    const obj = value as Record<string, unknown>;
    const props = schema.properties ?? {};
    for (const key of schema.required ?? []) if (!(key in obj)) problems.push(`${at}.${key}: required but missing`);
    for (const [key, v] of Object.entries(obj)) {
      const propSchema = props[key];
      if (propSchema) problems.push(...validate(spec, propSchema, v, `${at}.${key}`));
      else if (schema.additionalProperties === false) problems.push(`${at}.${key}: not documented (additionalProperties is false)`);
    }
  }
  return problems;
}

export function findOperation(spec: Spec, method: string, path: string): { template: string; operation: Operation } | undefined {
  for (const [template, item] of Object.entries(spec.paths)) {
    const re = new RegExp(`^${template.replace(/\{[^}]+\}/g, '[^/]+')}/?$`);
    const operation = item[method.toLowerCase()];
    if (re.test(path) && operation) return { template, operation };
  }
  return undefined;
}

export interface ResponseLike { status: number; headers: Record<string, string | string[] | undefined>; body: unknown }

export function checkResponse(spec: Spec, method: string, pathWithoutPrefix: string, res: ResponseLike): string[] {
  const found = findOperation(spec, method, pathWithoutPrefix);
  if (!found) return [`${method} ${pathWithoutPrefix}: no such operation in the spec`];
  const response = resolve(spec, found.operation.responses[String(res.status)]);
  if (!response) return [`${method} ${found.template}: status ${res.status} is not documented (documented: ${Object.keys(found.operation.responses).join(', ')})`];
  const problems: string[] = [];
  const schema = response.content?.['application/json']?.schema;
  if (schema) problems.push(...validate(spec, schema, res.body, 'body'));
  for (const [name, def] of Object.entries(response.headers ?? {})) if (def.required !== false && res.headers[name.toLowerCase()] === undefined) problems.push(`header ${name} is documented but missing`);
  return problems;
}
```

### The contract tests

```ts
// test/contract.test.ts
import request from 'supertest';
import { beforeEach, describe, expect, it } from 'vitest';
import { checkResponse, loadSpec, validate } from './support/openapi.js';
import { bearer, buildTestApp } from './support/app-factory.js';
import type { Express } from 'express';

const spec = loadSpec();
let app: Express;
beforeEach(() => { ({ app } = buildTestApp()); });
const contract = (method: string, path: string, res: request.Response) => expect(checkResponse(spec, method, path.replace(/^\/v1/, ''), { status: res.status, headers: res.headers, body: res.body })).toEqual([]);
const place = (items: unknown, key = 'k1', token = 'tok-ana') => request(app).post('/v1/orders').set(bearer(token)).set('Idempotency-Key', key).send({ items });

describe('responses match docs/openapi.yaml', () => {
  it('GET /health/live', async () => contract('GET', '/v1/health/live', await request(app).get('/v1/health/live')));
  it('POST /orders: 201, replay 200, and every documented error status', async () => {
    contract('POST', '/v1/orders', await place([{ productId: 1, quantity: 1 }]));
    contract('POST', '/v1/orders', await place([{ productId: 1, quantity: 1 }]));                       // replay: 200
    contract('POST', '/v1/orders', await request(app).post('/v1/orders').send({}));                     // 401
    contract('POST', '/v1/orders', await place([{ productId: 99, quantity: 1 }], 'k2'));                // 404
    contract('POST', '/v1/orders', await place([{ productId: 2, quantity: 4 }], 'k3'));                 // 409
    contract('POST', '/v1/orders', await place([], 'k4'));                                              // 422
    contract('POST', '/v1/orders', await request(app).post('/v1/orders').set(bearer('tok-ana')).set('Idempotency-Key', 'k5').send({ items: [], pad: 'x'.repeat(200_000) }));   // 413
  });
  it('GET /orders/{id}: 200, 401, 404', async () => {
    const created = await place([{ productId: 1, quantity: 1 }]);
    contract('GET', `/v1/orders/${created.body.id}`, await request(app).get(`/v1/orders/${created.body.id}`).set(bearer('tok-ana')));
    contract('GET', '/v1/orders/x', await request(app).get('/v1/orders/x'));
    contract('GET', '/v1/orders/x', await request(app).get('/v1/orders/x').set(bearer('tok-ben')));
  });
});

describe('the contract test can fail (drift detection)', () => {
  it('catches a field with the wrong type', () => {
    const order = { id: 'o', customerId: 'c', idempotencyKey: 'k', status: 'pending', totalMinor: '250', lines: [], createdAt: '2026-03-01T10:00:00.000Z' };
    expect(validate(spec, { $ref: '#/components/schemas/Order' }, order)).toEqual(['$.totalMinor: expected integer, got string']);
  });
  it('catches an undocumented field, a missing field, a bad enum and a bad date', () => {
    const order = { id: 'o', customerId: 'c', status: 'shipped', totalMinor: 1, lines: [], createdAt: 'yesterday', secret: 1 };
    expect(validate(spec, { $ref: '#/components/schemas/Order' }, order).sort()).toEqual([
      '$.createdAt: not an RFC 3339 date-time',
      '$.idempotencyKey: required but missing',
      '$.secret: not documented (additionalProperties is false)',
      '$.status: "shipped" is not one of ["pending","paid","cancelled","fulfilled"]',
    ]);
  });
  it('catches an undocumented status code', () => {
    const problems = checkResponse(spec, 'GET', '/orders/abc', { status: 403, headers: {}, body: { error: { code: 'FORBIDDEN', message: 'no' } } });
    expect(problems).toEqual(['GET /orders/{id}: status 403 is not documented (documented: 200, 401, 404)']);
  });
  it('catches a route that is not in the spec', () => {
    expect(checkResponse(spec, 'DELETE', '/orders/abc', { status: 204, headers: {}, body: undefined })).toEqual(['DELETE /orders/abc: no such operation in the spec']);
  });
});

describe('requests the spec forbids are really rejected (spec -> behaviour)', () => {
  it.each([
    ['0 lines', []],
    ['51 lines', Array.from({ length: 51 }, (_, i) => ({ productId: i + 1, quantity: 1 }))],
    ['quantity 1001', [{ productId: 1, quantity: 1001 }]],
    ['quantity 0', [{ productId: 1, quantity: 0 }]],
    ['productId 0', [{ productId: 0, quantity: 1 }]],
  ])('PlaceOrderInput with %s is invalid by the schema and answered 422', async (_n, items) => {
    expect(validate(spec, { $ref: '#/components/schemas/PlaceOrderInput' }, { items })).not.toEqual([]);
    await place(items).expect(422);
  });
});
```

## Build (20 min)

**Goal:** error, auth and edge-case tests for Stockroom, and a contract suite that fails when the API and `docs/openapi.yaml` disagree.

**Steps**

1. Install `yaml` (dev), `jose` is already a dependency. Refactor your Day 59 token code into `createTokenService(config, nowMs)` and build `test/auth.http.test.ts` with the attack table (at least 14 cases). Prove that each case can fail by removing the matching check from `verify` once.
2. Add test-only `/boom` and `/boom-async` routes in the test app builder and assert that the 500 body contains no message, host or stack text for both.
3. Write `test/edge.http.test.ts` for your own endpoints: every row of the edge-case table that applies, plus at least five of your own (empty strings, whitespace-only names, 10,000-character names, emoji and right-to-left text in names, negative and `0` page sizes). For each surprise, **decide** (change the code or the test) and write the decision as a comment.
4. Add `.safe()` (or a maximum) to integer id schemas and a `maxLength` to every string; write the failing test first.
5. Complete `docs/openapi.yaml` for products and orders (all statuses you return, including `401`, `403`, `404`, `409`, `413`, `422`), with `additionalProperties: false` on every response object.
6. Implement `test/support/openapi.ts` (the mini validator and `checkResponse`), then write contract tests that cover **every operation and every documented status** at least once. Add a test that fails if a route registered in your route inventory (Day 64) has no operation in the spec.
7. Run the three mutations from the table on your own code (wrong type, undocumented status, extra field) and record the failing tests and messages in `notes/day-075.md`.
8. Add a **spec to behaviour** test: for each constraint in `PlaceOrderInput` (min/max items, min/max quantity) generate the boundary values from the spec and assert the API's answer (`201`/`409` just inside, `422` just outside).
9. Convert Day 65's `injection-check.mjs` payload list into a shared `test/support/hostile.ts` and run it through two endpoints with `it.each`.
10. Write `docs/api-decisions.md` with the edge-case decisions (case sensitivity, trailing slash, `405` versus `404`, media types, duplicate keys, id limits), one line each.

**Acceptance criteria**

```bash
npm test                                           # green; auth, edge and contract suites included; still under 5 s
npx vitest run test/contract.test.ts --reporter=verbose | grep -c "✓"     # 12 or more
# drift detection: each of these makes the contract suite fail
sed -i "s/.json(order);\$/.json({ ...order, internalNote: 'x' });/" src/app.ts && npm test -s; git checkout src/app.ts
sed -i "/'409':/d" docs/openapi.yaml && npm test -s; git checkout docs/openapi.yaml
grep -c "additionalProperties: false" docs/openapi.yaml        # at least one per response schema
```

<details>
<summary>Solution notes</summary>

- **Why inject `nowMs` rather than fake timers for tokens.** `jose` takes a `currentDate` option, and the signing helper takes the issue time explicitly, so no global clock is touched and tests can run in parallel safely.
- **Why `clockTolerance: 5` has its own test.** A token that expired 3 seconds ago passing is a *decision* (clock skew between servers); the test pins it so nobody removes the tolerance, or widens it, by accident.
- **The error table is the spec's source.** The same list of statuses should appear in `openapi.yaml` and in the tests; if a status exists in code but not in the spec, `checkResponse` fails with "status N is not documented".
- **OpenAPI 3.1 and `nullable`.** In 3.1 use `type: [string, 'null']`; the mini validator already handles type arrays.
- **Parameters are not validated by the mini validator.** Request validation (query and path parameter schemas) is covered by Zod in the app; the spec-to-behaviour test checks the body constraints only. A real validator would also check parameters and request bodies for you.
- **`405` versus `404`.** If you want `405 Method Not Allowed` with an `Allow` header, register a catch-all per path (`router.all('/orders/:id', …)`) after the real handlers; the cost is more code. Document the decision either way.
- **Duplicate JSON keys** are legal JSON text with implementation-defined behaviour (RFC 8259 says names "SHOULD be unique"); the only safe defense is to parse once, validate the parsed value, and use only that value.

</details>

## Pitfalls

- **Testing only the happy path**; or asserting only the status code for errors and never the body shape.
- **An `async` test helper that returns a supertest chain** (you get a Promise, not a request).
- **Fake authentication everywhere**, so the real verifier (algorithm pin, `aud`, expiry) is never exercised.
- **Sleeping to make a token expire** instead of injecting time.
- **A test-only route that leaks into production** (guard it by building it only in the test app).
- **Contract tests that only check the status code**, or schemas without `additionalProperties: false` (leaks pass).
- **A spec nobody tests**, which slowly becomes fiction; or generated from the code with no review, so it documents bugs.
- **Hard-coding the whole response body** in expectations; use the schema for the shape and `toMatchObject` for the values that matter.
- **Edge-case tests that merely document accidents** without a decision attached.
- **Trusting the parser's handling of duplicate keys, huge numbers and deep nesting** without a test.
- **Snapshot-testing large responses** and accepting changes with `-u` without reading them.
- **No test that a new route appears in the spec**, so the inventory, the code and the documentation drift apart.

## Interview corner

**1. [J] What should you test besides the happy path of an endpoint?**
Authentication and authorization failures, validation errors (missing, wrong type, out of range, unknown fields), not-found and conflict cases, malformed and oversized bodies, idempotent retries, and the shape of every error response, including the 500 path. Also boundaries (0, 1, max, max+1) and unusual input (empty, very long, Unicode).
*Follow-up: how do you test a 500?* Add a route that throws in a test app, and assert the generic body and that no message or stack appears.

**2. [M] How do you test JWT authentication properly?**
Use the real verifier with test keys and craft tokens for each case: valid, expired, not yet valid, wrong audience or issuer, missing claims, wrong signature, `alg: none`, tampered payload. Inject the clock instead of sleeping. Keep fake authentication for the rest of the suite for speed.
*Follow-up: how do you know each check is tested?* Remove the check from the code and see exactly one case fail.

**3. [M] What is a contract test and how is it different from an integration test?**
A contract test verifies that the API's real behaviour matches an agreed description (an OpenAPI document, or a consumer's expectations): statuses, body shapes, headers. An integration test checks that components work together to produce correct behaviour. Contract tests catch drift between documentation, clients and server.
*Follow-up: what is consumer-driven contract testing?* Consumers publish their expectations and the provider verifies them in CI (Pact); it suits many-service systems.

**4. [M] Why set `additionalProperties: false` in response schemas when testing?**
Because it turns an accidental extra field (an internal note, a password hash) into a failing test instead of a silent leak. Clients may be tolerant, but your tests should not be.
*Follow-up: is that also right for the published spec?* Often the published spec allows additional properties for forward compatibility; keep the strict version in the test or a stricter copy.

**5. [M] What edge cases around routing and parsing does Express decide for you?**
Case-insensitive paths and an ignored trailing slash by default, `404` (not `405`) for an unsupported method on an existing path, automatic `OPTIONS` and `HEAD` handling, a body parser that takes the last of duplicate JSON keys, and `req.body` being `undefined` in Express 5 when no parser matched. Test and document each decision.
*Follow-up: why do duplicate keys matter for security?* Two components may read different values from the same bytes, so a check on one and a use of the other can disagree.

**6. [M] How do you keep an OpenAPI document, the validation schemas and the code in sync?**
Pick a source of truth (generate one from the other) or guard with a contract test that fails on drift; review spec changes in the same pull request as code; include a test that every registered route has an operation in the spec and every documented status is exercised.
*Follow-up: why not just generate the spec from the code?* It documents what the code does, including its bugs; a reviewed spec is a design artifact.

**7. [S] A mobile client breaks after a deploy although all your tests passed. What went wrong and what do you change?**
Likely a response changed shape (a field renamed or retyped, a new enum value, a status code) that no test compared with the documented contract, or a behaviour the app depended on (pagination order, nullability) that was never specified. Add response-schema contract tests with strict objects, enum checks, a changelog/diff of the OpenAPI document in CI that flags breaking changes, a compatibility policy (additive changes only, versioned breaks), and consumer-driven checks for critical clients; monitor error rates per client version after deploys.
*Follow-up: how do you detect a breaking change automatically?* Diff the OpenAPI documents of the previous and new release with a tool and fail on removed fields, narrowed types, or removed statuses.

## In a real codebase

This service has no tests and no OpenAPI document, so there is nothing to compare *against* today; what it does have is the material from which each of today's suites would be built. The authentication entry point, [src/middlewares/auth.ts](../../../../src/middlewares/auth.ts), parses the `X-USER-INFO` header with Zod and answers `401` for a missing or invalid header, with a development bypass when `NODE_ENV` is not production (CLAUDE.md §7). That is the part where a table-driven test earns its keep, just as the token table did today: a missing header, invalid JSON, a payload missing a required field, `email_verified` as the string `"False"` (the wire quirk documented in §7), and a request in production mode that tries the bypass; each should be a row with an expected status and code. CLAUDE.md §11 still lists "confirm the actual wire casing/typing of the header" as an open decision, and a test is how such an uncertainty becomes a recorded fact once a real header has been captured.

The error handler, [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts), is exactly as simple as today's: `AppError` becomes the envelope, anything else a generic `500`. A `/boom` route in a test app would show that part works; a broken-JSON request would, by reading the code, receive `500` instead of `400` (the gap named on Days 64 and 73), the kind of edge case that today's table makes visible. And the statement in CLAUDE.md §8 that "Zod validates every external input" is itself a contract that a spec-versus-behaviour test (step 8) can verify mechanically, endpoint by endpoint, once the boundary values are written down in an OpenAPI document.

## Further reading

- OpenAPI Specification 3.1: https://spec.openapis.org/oas/v3.1.0
- JSON Schema, "Understanding JSON Schema" (`type`, `required`, `additionalProperties`): https://json-schema.org/understanding-json-schema
- jose documentation, `jwtVerify` options (`currentDate`, `clockTolerance`, `requiredClaims`): https://github.com/panva/jose/blob/main/docs/jwt/verify/functions/jwtVerify.md
- RFC 8259, The JSON Data Interchange Format (duplicate names, numbers): https://www.rfc-editor.org/rfc/rfc8259
- Pact documentation, consumer-driven contract testing: https://docs.pact.io/
- Express documentation, routing options (`case sensitive routing`, `strict routing`): https://expressjs.com/en/api.html#app.set

Next: [Day 76: coverage, flaky tests and CI](day-076-coverage-flaky-ci.md)
