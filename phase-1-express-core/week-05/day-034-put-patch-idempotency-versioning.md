# Day 34: PUT vs PATCH, idempotency keys, ETag and `If-Match`, versioning, OpenAPI

**Day 34 · Phase 1: Express core · Week 5 · Level: Mid**

## Goal

By the end of today you can:

- choose between `PUT` and `PATCH`, and implement partial updates with JSON merge patch semantics;
- make a non-idempotent `POST` safely retryable with an `Idempotency-Key`, handling replays, mismatches and concurrent duplicates;
- prevent lost updates with strong ETags and `If-Match` (`412` and `428`), and explain why the automatic weak ETag does not work for it;
- version an API and describe it with an OpenAPI document.

## Recall (10 min)

1. (Yesterday) Why is a config loader written as `loadConfig(env)` rather than reading `process.env` directly at import time?
2. (Two days ago) How is the layering rule enforced between controllers and repositories?
3. (Fifteen days ago, Day 19) What does `mergeParams: true` do?

<details>
<summary>Answers</summary>

1. A function that takes the environment as an argument can be tested with any input and no global state, and the app can receive config as a parameter.
2. By convention and review, plus an automated check (a script or lint rule) that fails when a controller imports a repository or a service imports `express`.
3. The nested router also sees the parameters from its mount path in `req.params`.

</details>

## Concept (25 min)

### `PUT` versus `PATCH`

| | `PUT /products/7` | `PATCH /products/7` |
| - | ----------------- | ------------------- |
| Meaning | **Replace** the resource with this representation | **Modify** part of the resource |
| Body | The complete representation (all client-writable fields) | Only the fields to change |
| Omitted fields | Reset to defaults or cleared | Left unchanged |
| Idempotent | Yes, by definition | Not guaranteed, but yes for set-style patches |
| Typical status | `200` + resource (or `204`) | `200` + resource (or `204`) |

Use `PUT` when clients naturally hold the whole object (an edit form that submits everything) and you want simple, predictable semantics. Use `PATCH` for partial changes and to avoid sending, and racing on, fields the client did not touch.

#### Patch formats

- **JSON Merge Patch** (RFC 7396, `Content-Type: application/merge-patch+json`): the body is a partial document; present fields replace, `null` means "remove this field", missing fields are untouched, **arrays are replaced whole**. Simple and what most APIs mean by PATCH. Its limit: you cannot express "set this field to `null`" when `null` also means delete, and you cannot edit one array element.
- **JSON Patch** (RFC 6902, `application/json-patch+json`): the body is a list of operations (`[{ "op": "replace", "path": "/priceMinor", "value": 150 }]`). Precise and powerful, harder to validate and to secure (a path can point anywhere).

Stockroom uses the merge-patch style with a Zod `partial()` schema: the body is a subset of the writable fields, validated strictly, and `null` is not allowed for required fields. Whichever you choose, define what happens with unknown fields (reject), empty bodies (reject) and attempts to change read-only fields such as `id` or `onHand` (reject: stock changes only through movements).

### Idempotency keys

Retrying is how clients survive failures: a timeout leaves them not knowing whether the server acted. `GET`, `PUT` and `DELETE` are safe to repeat. `POST /orders` is not: a retry can create a second order and take a second payment. The **idempotency key** pattern (popularised by payment APIs, with an IETF draft for the `Idempotency-Key` header) turns a POST into a repeatable operation:

1. The client generates a unique key per *logical operation* (a UUID) and sends it with the request: `Idempotency-Key: 8d1f5a42-…`.
2. The server stores the key together with a **fingerprint of the request** (a hash of method, path and body) and, once finished, the **response** (status and body).
3. A retry with the same key and the same fingerprint gets the **stored response replayed**: same status, same body, no second effect.
4. The same key with a *different* request is a client bug: answer `422 IDEMPOTENCY_KEY_REUSED`.
5. The same key while the first request is **still running**: answer `409 IDEMPOTENCY_IN_PROGRESS` (the client retries shortly).
6. Records expire after a window (24 hours is common). The key is scoped to the authenticated principal, so one client cannot collide with or read another's.

Design details that matter:

- **Reserve the key atomically before doing the work** (`SET NX` in Redis, a unique constraint in a table). A check-then-write allows two concurrent first requests to both proceed.
- **What to store**: the final response for successes and deterministic client errors; do **not** store `5xx` or transient failures (so the retry can succeed). Release the reservation if the operation fails without effect.
- **Atomicity with the effect.** Ideally the idempotency record is written in the *same database transaction* as the business effect, so there is no window where the order exists but the key does not (Day 40, and the outbox on Day 123).
- **Replays are marked** with a header (`Idempotent-Replayed: true`) so clients and logs can tell.
> Verify: the `Idempotency-Key` header was an IETF draft (`draft-ietf-httpapi-idempotency-key-header`) when this was written; check whether it has been published as an RFC and whether the draft's status codes (`409`, `422`) still match.

- It protects against duplicates caused by retries of the **same request**. It does not stop a user who clicks twice and generates two different keys: that needs a business rule (a uniqueness constraint on something natural).

### Lost updates, ETags and `If-Match`

Two staff members open product 7 in an admin screen, both see price 125. One changes it to 150 and saves; the other changes the name and saves with the old price still in the form. With a plain `PUT` the second save **silently overwrites** the first: a **lost update**. This is the classic problem of read-modify-write without coordination (the database version is Day 41).

HTTP has a built-in answer, **conditional requests**:

```text
GET /products/7
→ 200  ETag: "3"          the current version identifier of this representation

PUT /products/7    If-Match: "3"      "apply this only if the current version is still 3"
→ 200  ETag: "4"          matched: applied, new version
→ 412 Precondition Failed  (version was no longer 3: someone else changed it; re-read and retry)
→ 428 Precondition Required (you require If-Match and the request had none)
```

The implementation needs a **version identifier** that changes on every modification: an integer `version` column incremented on each update (the best choice), or a hash/last-modified timestamp. Wrap it as the ETag.

Two rules from the HTTP specification that decide whether it works:

1. **`If-Match` uses strong comparison.** A weak ETag (`W/"…"`) never matches it. Express's **automatic ETag** is weak (I saw `W/"8-h5Ed…"`), computed from the response body: good for `If-None-Match` and 304, useless for `If-Match`. So set a strong ETag yourself with `res.set('ETag', '"3"')`: Express then leaves it alone (verified: the custom value is kept) and still answers conditional `GET`s with `304` (verified).
2. The server must evaluate the precondition **atomically with the update**: compare and write as one step (in SQL: `UPDATE … WHERE id = $1 AND version = $2`, zero rows means 412). A check in the application followed by an unconditional update has a race window between them.

Whether you **require** `If-Match` (428 when missing) is a policy: require it for resources where lost updates are expensive; accept updates without it where last-write-wins is fine. The lab requires it on `PUT` and `PATCH` of products.

Also useful: return the new `ETag` on `201`, `PUT` and `PATCH` responses, so clients can chain edits without a `GET`.

### Versioning

A **breaking change** (removing a field, changing a type or meaning, tightening validation, changing a status code) must not hit existing clients. Options:

| Strategy | Example | Pros | Cons |
| -------- | ------- | ---- | ---- |
| **URL path** | `/v1/products` | Obvious, easy to route and cache, easy to test with `curl` | The version is not part of the resource's identity; clients hard-code it |
| **Header or media type** | `Accept: application/vnd.stockroom.v2+json` | Clean URLs; fits content negotiation | Harder to explore; caches need `Vary: Accept` |
| **Query parameter** | `/products?version=2` | Simple | Easy to forget; pollutes cache keys |
| **No versions, additive only** | new optional fields, new endpoints | Nothing to migrate | Works until the first real break |

The pragmatic default is the **URL prefix** (`/v1`), used by most public APIs. Rules: version **only for breaking changes**; additive changes (a new optional field, a new endpoint, a new enum value announced in advance) stay within the version; keep old versions running behind the same services with a thin adapter layer; announce deprecation with `Deprecation` and `Sunset` headers (Day 127). Mount infrastructure endpoints (`/health`, `/metrics`, `/webhooks/*`) outside the version, since their consumers are not API clients.

### OpenAPI

**OpenAPI** (3.1 is the current line) is a machine-readable description of an HTTP API: paths, methods, parameters, request and response schemas, errors, authentication. It is the contract between server and clients, and from it you get documentation (Swagger UI, Redoc), generated client SDKs, mock servers and contract tests (Day 75). A fragment:

```yaml
openapi: 3.1.0
info: { title: Stockroom API, version: 1.0.0 }
servers: [{ url: http://localhost:3000/v1 }]
paths:
  /products/{id}:
    parameters:
      - { name: id, in: path, required: true, schema: { type: integer, minimum: 1 } }
    get:
      operationId: getProduct
      responses:
        '200':
          description: The product
          headers: { ETag: { schema: { type: string } } }
          content: { application/json: { schema: { $ref: '#/components/schemas/Product' } } }
        '404': { $ref: '#/components/responses/Error' }
    put:
      operationId: replaceProduct
      parameters:
        - { name: If-Match, in: header, required: true, schema: { type: string } }
      requestBody:
        required: true
        content: { application/json: { schema: { $ref: '#/components/schemas/ProductInput' } } }
      responses:
        '200': { description: Replaced, content: { application/json: { schema: { $ref: '#/components/schemas/Product' } } } }
        '412': { $ref: '#/components/responses/Error' }
        '428': { $ref: '#/components/responses/Error' }
components:
  schemas:
    Product:
      type: object
      required: [id, sku, name, priceMinor, onHand, version]
      properties:
        id: { type: integer }
        sku: { type: string, maxLength: 40 }
        name: { type: string, maxLength: 200 }
        priceMinor: { type: integer, minimum: 0, description: Price in minor currency units }
        onHand: { type: integer, minimum: 0 }
        version: { type: integer }
```

Two ways to produce it: **code-first** (generate from the Zod schemas and route declarations with a library) or **spec-first** (write the document by hand, then implement and test against it). Libraries for the first exist; this course writes the document by hand, which forces you to design the contract deliberately, and then verifies the implementation against it with tests on Day 75. Whichever you choose, the rule is the same: **the spec must be tested against the implementation in CI**, or it rots.

## Code

ETag and precondition helpers, `src/lib/conditional.ts`:

```ts
import type { Request, Response } from 'express';

import { AppError } from './errors.js';

export const strongEtag = (version: number): string => `"${version}"`;

/** If-Match uses STRONG comparison: weak validators (W/"...") never match. `*` matches any existing resource. */
export function ifMatchSatisfied(header: string | undefined, currentEtag: string): boolean {
  if (header === undefined) return false;
  const value = header.trim();
  if (value === '*') return true;
  return value.split(',').map((t) => t.trim()).some((tag) => !tag.startsWith('W/') && tag === currentEtag);
}

export function requireIfMatch(req: Request): string {
  const header = req.get('If-Match');
  if (header === undefined) {
    throw new AppError(428, 'PRECONDITION_REQUIRED', 'This resource requires an If-Match header with its current ETag');
  }
  return header;
}

export function sendWithEtag(res: Response, status: number, body: { version: number }): void {
  res.status(status).set('ETag', strongEtag(body.version)).json(body);
}
```

In the service, the comparison happens **with the write** (atomic in memory because it is synchronous; a conditional SQL `UPDATE` later):

```ts
async update(id: number, patch: Partial<NewProduct>, expectedVersion: number | undefined): Promise<Product> {
  const current = await this.get(id);
  if (expectedVersion !== undefined && current.version !== expectedVersion) {
    throw new AppError(412, 'PRECONDITION_FAILED', 'The product was modified by someone else', { details: { currentVersion: current.version } });
  }
  return this.repo.update(id, patch, { expectedVersion: current.version });   // repo applies it only if the version still matches
}
```

Idempotency store, `src/lib/idempotency.ts`:

```ts
import { createHash } from 'node:crypto';

import { AppError } from './errors.js';

interface StoredKey { fingerprint: string; state: 'in-progress' | 'done'; status?: number; body?: unknown; expiresAt: number }

const TTL_MS = 24 * 60 * 60 * 1000;
const KEY = /^[A-Za-z0-9._:-]{8,128}$/;

export class IdempotencyStore {
  private readonly records = new Map<string, StoredKey>();

  fingerprint(method: string, path: string, body: unknown): string {
    return createHash('sha256').update(JSON.stringify([method, path, body])).digest('hex');
  }

  /** Returns a replay, or undefined after reserving the key for this request. Throws on conflicts. */
  begin(principal: string, key: string, fingerprint: string): { status: number; body: unknown } | undefined {
    if (!KEY.test(key)) throw new AppError(400, 'INVALID_IDEMPOTENCY_KEY', 'Idempotency-Key must be 8 to 128 characters of [A-Za-z0-9._:-]');
    const id = `${principal}:${key}`;
    const now = Date.now();
    const existing = this.records.get(id);
    if (existing && existing.expiresAt > now) {
      if (existing.fingerprint !== fingerprint) throw new AppError(422, 'IDEMPOTENCY_KEY_REUSED', 'This key was used with a different request');
      if (existing.state === 'in-progress') throw new AppError(409, 'IDEMPOTENCY_IN_PROGRESS', 'A request with this key is still being processed', { headers: { 'Retry-After': '1' } });
      return { status: existing.status!, body: existing.body };
    }
    this.records.set(id, { fingerprint, state: 'in-progress', expiresAt: now + TTL_MS });   // atomic here: synchronous
    return undefined;
  }

  complete(principal: string, key: string, status: number, body: unknown): void {
    const r = this.records.get(`${principal}:${key}`);
    if (r) Object.assign(r, { state: 'done', status, body });
  }

  release(principal: string, key: string): void {     // failure without effect: let the client retry
    this.records.delete(`${principal}:${key}`);
  }
}
```

Using it in the controller:

```ts
router.post('/orders', async (req, res) => {
  const body = parse(orderCreateSchema, req.body);
  const key = req.get('Idempotency-Key');
  const principal = 'anonymous';                                         // the authenticated user id from Week 9
  if (key !== undefined) {
    const replay = idempotency.begin(principal, key, idempotency.fingerprint('POST', '/orders', body));
    if (replay) { res.set('Idempotent-Replayed', 'true').status(replay.status).json(replay.body); return; }
  }
  try {
    const order = ordersService.place(body);
    if (key !== undefined) idempotency.complete(principal, key, 201, order);
    res.status(201).location(`/orders/${order.id}`).json(order);
  } catch (err) {
    if (key !== undefined) idempotency.release(principal, key);          // nothing was created: allow a clean retry
    throw err;
  }
});
```

```bash
K=$(uuidgen)
curl -s -X POST localhost:3000/orders -H "Idempotency-Key: $K" -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":1}]}' | jq -r .id
curl -si -X POST localhost:3000/orders -H "Idempotency-Key: $K" -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":1}]}' | grep -i -E '^(HTTP|idempotent-replayed)'   # 201, Idempotent-Replayed: true; same id; stock decreased once
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/orders -H "Idempotency-Key: $K" -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":5}]}'   # 422 IDEMPOTENCY_KEY_REUSED
```

## Build (20 min)

**Goal:** make Stockroom's writes safe: versions and `If-Match` on products, idempotent order creation, a `/v1` prefix, and an OpenAPI document served by the app.

**Steps**

1. Add `version` (integer, starts at 1, +1 on each update) to products. Return a strong `ETag: "<version>"` on `GET /products/:id`, `POST` (201), `PUT` and `PATCH` responses. Expose the version in the body too. Include `ETag` in the CORS `exposedHeaders` (Day 27 already does).
2. Require `If-Match` on `PUT` and `PATCH` of products (`428 PRECONDITION_REQUIRED` when absent, `412 PRECONDITION_FAILED` on a mismatch with `details.currentVersion`). Support `*` and lists; reject weak tags. For `DELETE`, accept `If-Match` optionally.
3. Implement `PUT /products/:id` (full replace: all of `sku`, `name`, `priceMinor` required) next to `PATCH` (merge, at least one field); answer `200` with the new resource and ETag. Accept `Content-Type: application/merge-patch+json` for `PATCH` as well as `application/json`: change `requireJson` to accept either on PATCH, and configure that route's parser with `express.json({ type: ['application/json', 'application/merge-patch+json'] })`, since the default parser only matches `application/json`.
4. Add the `IdempotencyStore` and use it on `POST /orders` (key optional). Test: replay, reuse with a different body (`422`), concurrent duplicates (two simultaneous requests with the same key: one succeeds, the other gets `409 IDEMPOTENCY_IN_PROGRESS` or the replay; in-memory and synchronous this is hard to trigger: simulate by making `place` async with a short delay).
5. Mount the business routers under `/v1`; keep `/health`, `/webhooks`, `/docs`, `/openapi.yaml` outside. Update `scripts/*-check.mjs` base URL handling accordingly (`BASE=/v1`).
6. Write `docs/openapi.yaml` for products (list with the query parameters from Day 30, get, create, put, patch, delete), movements and orders, with shared components (`Error`, pagination parameters, `Product`, `ProductInput`, `Order`). Serve it at `GET /openapi.yaml` with `Content-Type: application/yaml`. Add a one-page `docs/index.html` linking to it (static, from Day 22).
7. Write `scripts/concurrency-lost-update.mjs` that demonstrates the problem and the fix: two clients `GET` the same product, both `PUT` with the same `If-Match`; the first gets `200`, the second `412`; then repeat **without** `If-Match` against a temporary endpoint that allows it, and show the silent overwrite.

**Acceptance criteria**

```bash
curl -si localhost:3000/v1/products/1 | grep -i '^etag'                                                         # ETag: "1"
curl -s -o /dev/null -w '%{http_code}\n' -X PUT localhost:3000/v1/products/1 -H 'Content-Type: application/json' \
  -d '{"sku":"BOLT-1","name":"Bolt","priceMinor":150}'                                                          # 428
curl -s -o /dev/null -w '%{http_code}\n' -X PUT localhost:3000/v1/products/1 -H 'If-Match: "99"' -H 'Content-Type: application/json' \
  -d '{"sku":"BOLT-1","name":"Bolt","priceMinor":150}'                                                          # 412
curl -si -X PUT localhost:3000/v1/products/1 -H 'If-Match: "1"' -H 'Content-Type: application/json' \
  -d '{"sku":"BOLT-1","name":"Bolt","priceMinor":150}' | grep -i -E '^(HTTP|etag)'                              # 200, ETag: "2"
curl -s -o /dev/null -w '%{http_code}\n' -X PUT localhost:3000/v1/products/1 -H 'If-Match: "1"' -H 'Content-Type: application/json' \
  -d '{"sku":"BOLT-1","name":"Bolt","priceMinor":200}'                                                          # 412 (stale now)
curl -s -o /dev/null -w '%{http_code}\n' -X PATCH localhost:3000/v1/products/1 -H 'If-Match: W/"2"' -H 'Content-Type: application/merge-patch+json' -d '{"name":"x"}'   # 412 (weak never matches)
curl -s -o /dev/null -w '%{http_code}\n' -X PATCH localhost:3000/v1/products/1 -H 'If-Match: "2"' -H 'Content-Type: application/merge-patch+json' -d '{"name":"Bolt M8"}'  # 200
curl -s -o /dev/null -w '%{http_code}\n' -H 'If-None-Match: "3"' localhost:3000/v1/products/1                   # 304
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products                                                 # 404 (unversioned path is gone)
curl -si localhost:3000/openapi.yaml | grep -i -E '^(HTTP|content-type)'                                         # 200, application/yaml
node scripts/concurrency-lost-update.mjs                                                                         # shows 200 then 412; and the silent overwrite without If-Match
```

<details>
<summary>Solution</summary>

Controller changes for products:

```ts
router.get('/:id', async (req, res) => {
  const { id } = parse(idParamsSchema, req.params);
  const product = await service.get(id);
  res.set('ETag', strongEtag(product.version)).set('Cache-Control', 'private, max-age=0, must-revalidate').json(product);
});

router.put('/:id', async (req, res) => {
  const { id } = parse(idParamsSchema, req.params);
  const expected = parseEtagVersion(requireIfMatch(req));                  // 428 when missing
  const input = parse(productReplaceSchema, req.body);                      // all fields required
  const updated = await service.replace(id, input, expected);               // 412 if the version moved
  sendWithEtag(res, 200, updated);
});

router.patch('/:id', async (req, res) => {
  const { id } = parse(idParamsSchema, req.params);
  const expected = parseEtagVersion(requireIfMatch(req));
  sendWithEtag(res, 200, await service.update(id, parse(productPatchSchema, req.body), expected));
});
```

with

```ts
/** "7" -> 7, "*" -> undefined (any version), weak or malformed tags -> a version that can never match */
function parseEtagVersion(header: string): number | undefined {
  if (header.trim() === '*') return undefined;
  const tags = header.split(',').map((t) => t.trim());
  const strong = tags.find((t) => /^"\d+"$/.test(t));
  return strong === undefined ? -1 : Number(strong.slice(1, -1));           // -1 never equals a real version
}
```

In the repository `update`, increment the version and refuse when it moved:

```ts
async update(id: number, patch: Partial<NewProduct>, opts: { expectedVersion?: number }): Promise<Product | undefined> {
  const current = this.rows.get(id);
  if (!current) return undefined;
  if (opts.expectedVersion !== undefined && current.version !== opts.expectedVersion) {
    throw new AppError(412, 'PRECONDITION_FAILED', 'The product was modified by someone else', { details: { currentVersion: current.version } });
  }
  const next = { ...current, ...patch, version: current.version + 1, updatedAt: new Date().toISOString() };
  this.rows.set(id, next);
  return next;
}
```

With a database the same step is `UPDATE products SET …, version = version + 1 WHERE id = $1 AND version = $2 RETURNING *`: zero rows means either not found or stale, which a follow-up `SELECT` distinguishes (Day 41).

`scripts/concurrency-lost-update.mjs`:

```js
const base = process.env.BASE_URL ?? 'http://localhost:3000/v1';
const json = { 'Content-Type': 'application/json' };

const created = await (await fetch(`${base}/products`, { method: 'POST', headers: json, body: JSON.stringify({ sku: `LU-${Date.now()}`, name: 'Lost update', priceMinor: 100 }) })).json();
const url = `${base}/products/${created.id}`;

const [a, b] = await Promise.all([fetch(url), fetch(url)]);
const etagA = a.headers.get('etag'), etagB = b.headers.get('etag');
const put = (etag, body) => fetch(url, { method: 'PUT', headers: { ...json, 'If-Match': etag }, body: JSON.stringify(body) });

const r1 = await put(etagA, { sku: created.sku, name: 'Edited by A', priceMinor: 150 });
const r2 = await put(etagB, { sku: created.sku, name: 'Edited by B', priceMinor: 100 });
console.log(`client A: ${r1.status}   client B (stale If-Match ${etagB}): ${r2.status}`);   // 200, 412
console.log('final name:', (await (await fetch(url)).json()).name);                           // "Edited by A": A's change was not lost
```

OpenAPI serving:

```ts
app.get('/openapi.yaml', (_req, res) => {
  res.type('application/yaml').sendFile(path.join(import.meta.dirname, '..', 'docs', 'openapi.yaml'));
});
```

`res.sendFile` needs an absolute path (built from `import.meta.dirname`) and the file must be shipped with the app, which in a compiled build (`dist/`) means copying `docs/` into the image (Day 88).

</details>

## Pitfalls

- **Relying on the automatic weak ETag for `If-Match`.** It never matches; set a strong one from a version.
- **Check-then-write in the application** for the precondition. Make compare and update one atomic step.
- **`PUT` that quietly keeps omitted fields.** That is `PATCH` behavior; clients get surprises.
- **`PATCH` with `null` ambiguity** and no rule for it. Decide (reject `null` for required fields).
- **Idempotency keys without a fingerprint check.** The same key with a different body replays the wrong response.
- **Reserving the key after doing the work**, or storing it in a different place/transaction than the effect. Duplicates slip through the gap.
- **Storing `5xx` responses** under the key. The client can never succeed with that key.
- **Scoping keys globally.** One client replays another's response. Scope by principal.
- **Versioning every change.** A zoo of versions to maintain. Version only breaking changes.
- **Breaking changes inside a version**, such as new required fields in requests or renamed fields in responses.
- **OpenAPI that is never tested.** It diverges from the code in weeks.
- **Mounting `/health` under the versioned prefix**, so the load balancer breaks on the day you remove `/v1`.

## Interview corner

**1. [J] What is the difference between PUT and PATCH?**
`PUT` replaces the whole resource with the representation in the body and is idempotent; `PATCH` applies a partial modification and sends only the changed fields. Use `PUT` when the client has the whole object, `PATCH` for partial changes.
*Follow-up: is PATCH idempotent?* Not guaranteed (an "increment" patch is not), but a set-style merge patch is idempotent in effect.

**2. [J] What is an idempotency key and when do you need one?**
A client-generated unique id sent with a non-idempotent request (`POST /orders`, `POST /payments`) so the server can recognize retries and return the original result instead of repeating the effect. Needed whenever a duplicate would be harmful and the network can make the client unsure if the first request succeeded.
*Follow-up: how long do you keep keys?* Typically 24 hours or more, long enough to cover realistic retry windows.

**3. [M] How do you prevent lost updates in a REST API?**
Optimistic concurrency: return a version-based strong `ETag`, require `If-Match` with it on modifying requests, and apply the update only if the stored version still matches (`WHERE id = ? AND version = ?`). A mismatch returns `412 Precondition Failed` and the client re-reads, merges and retries; a missing header returns `428`.
*Follow-up: why not just lock the row while the user edits?* Long-held locks across user think time block others and leak when clients disappear; optimistic checks hold nothing between requests.

**4. [M] Why can't you use Express's automatic ETag with `If-Match`?**
Express generates a weak ETag from the body hash. `If-Match` requires strong comparison, so a weak validator never matches. I set my own strong ETag from a `version` column, which Express keeps, and it also works for `If-None-Match` and 304.
*Follow-up: what is the difference between strong and weak ETags?* Strong means byte-for-byte identical; weak means semantically equivalent, so weak validators are fine for cache revalidation and unfit for write preconditions.

**5. [M] Describe a robust idempotency implementation for `POST /payments`.**
Scope the key by authenticated principal; store a record with a request fingerprint and state; reserve it atomically before any side effect (unique constraint or `SET NX`); on retry compare fingerprints (mismatch is `422`), return `409` while in progress, replay the stored response when done; write the record in the same transaction as the effect or make the effect itself idempotent downstream (use the same key with the payment provider); expire records after a window; do not store transient failures; expose a replay header; and test crash-between-steps cases.
*Follow-up: what if the server crashes after charging but before storing the response?* The reservation stays `in-progress`; recovery must detect the stuck state (timeout, reconciliation with the provider using the same key) rather than charge again.

**6. [M] How do you version a public API and retire old versions?**
URL prefix versioning for breaking changes only, additive changes within a version, an adapter layer so versions share services, deprecation announced with `Deprecation` and `Sunset` headers and documentation, usage metrics per version and per client, direct outreach to the remaining heavy callers, and removal on the announced date after traffic is negligible. Keep contract tests per version.
*Follow-up: what counts as breaking?* Removing or renaming fields, changing types or meaning, new required request fields, tighter validation, different status codes or error codes.

**7. [S] Your API has two clients that sometimes edit the same record. Compare optimistic concurrency, pessimistic locking and last-write-wins, and choose.**
Last-write-wins is simplest and silently loses data; acceptable for low-value fields. Pessimistic locking prevents conflicts but needs lock management, timeouts and handling of abandoned locks; sensible for short critical sections inside a transaction (`SELECT … FOR UPDATE`), poor across HTTP requests. Optimistic concurrency detects conflicts at write time with a version check and lets the client resolve them, with no held resources: the right default for HTTP. For merge-friendly data, field-level patches plus per-field versions or CRDTs reduce conflicts further. I'd use optimistic by default, pessimistic inside a transaction for hot counters such as stock.
*Follow-up: what does the client do on `412`?* Re-fetch, show or auto-merge the differences, and retry with the new ETag; for non-conflicting field changes, `PATCH` plus a retry often succeeds automatically.

**8. [S] Why keep an OpenAPI spec, and how do you stop it drifting from the code?**
It is the shared contract for documentation, client generation, mocks and contract tests. It drifts unless it is enforced: generate it from code (and diff in CI) or write it first and test the implementation against it (every documented path and method exists; responses match the schemas; undocumented routes fail the build), review spec changes like code, and run a breaking-change detector (`oasdiff`-style) in pull requests.
*Follow-up: code-first or spec-first?* Spec-first suits public APIs and multiple client teams (design reviewed before implementation); code-first is faster for internal services if generation covers errors and auth faithfully.

## In a real codebase

This service is a read-mostly analytics API, so most of today's mechanisms do not appear in it, and that tells you when to use them. Its writes live in `src/modules/admin/admin.routes.ts` (`POST`, `PUT`, `PATCH`, `DELETE` under `/api/admin`), where there is no `If-Match` or idempotency key: concurrent edits by two admins are last-write-wins, an acceptable choice for a small internal back office and exactly what Day 41's version column and today's ETag would harden. The **read** side uses the response caching you built in Day 15, with Express's automatic weak ETags on `res.json`. The API is **not versioned in the URL**: routes sit under `/api/...` and breaking changes are handled by additive evolution, with the project guide stating that analytics DTO names and fields are fixed ("Never rename or reshape them") and that new metrics are added to the shared library. That "additive only, fixed DTO contract" policy is today's fourth versioning option, viable because there is one known consumer team (the radar-dashboard frontend) rather than public clients. There is no OpenAPI document; the contract lives in the DTO definitions in `analytics-core/analytics.dto.ts` and in the frontend handoff documents under `docs/`, which is the "contract by convention" approach, adequate for two codebases owned by the same team and expensive the day a third consumer appears.

## Further reading

- RFC 9110, section 13 "Conditional Requests" (`If-Match`, `If-None-Match`, `412`, `428`): https://www.rfc-editor.org/rfc/rfc9110#name-conditional-requests
- RFC 7396, JSON Merge Patch: https://www.rfc-editor.org/rfc/rfc7396
- OpenAPI Specification 3.1: https://spec.openapis.org/oas/v3.1.0
- IETF draft, The Idempotency-Key HTTP Header Field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
