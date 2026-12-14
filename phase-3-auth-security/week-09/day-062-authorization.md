# Day 62: Authorization: roles, ownership (BOLA), API keys and trusting gateway identity

**Day 62 · Phase 3: Authentication and security · Week 9 · Level: Mid**

## Goal

By the end of today you can:

- separate authentication from authorization, choose between RBAC, ABAC and ownership rules, and place each check in the layer where it cannot be bypassed;
- find and fix **broken object-level authorization** (BOLA/IDOR), function-level and property-level gaps, and explain why `404` is often the right answer for "not yours";
- issue, store, verify and revoke **API keys** for machine callers, and decide when an identity header from a gateway may be trusted and how to make that trust verifiable.

## Recall (10 min)

1. (Day 59) Why must you read the user's role from the database for a sensitive action instead of trusting the role in the access token?
2. (Day 57) Which comparison function do you use for a secret you hold, and what must be true of its arguments?
3. (Day 25) What are the two properties of a good API error code, and where does the stack trace go?

<details>
<summary>Answers</summary>

1. A token's claims are frozen at issue time and live until expiry; a demoted or disabled user would keep the old role for up to 15 minutes. Sensitive actions read fresh state.
2. `crypto.timingSafeEqual`, with two Buffers of equal length (compare fixed-size digests).
3. Stable (clients can branch on it) and free of internals; the stack trace and details go to the server log (correlated by request id), never into the response.

</details>

## Concept (25 min)

> The checks below were executed in a small Express 5 application: role guard, ownership with and without the fix, API key verification, a signed gateway header, and a mass-assignment filter. Policy-engine products are named, not run.

### Authentication, authorization, and the three status codes

**Authentication** answers "who are you?"; **authorization** answers "what may you do, to what?". They fail differently:

| Situation | Status | Code |
| --- | --- | --- |
| No credential, or an invalid one | `401 Unauthorized` (with `WWW-Authenticate`) | `UNAUTHENTICATED` / `INVALID_TOKEN` |
| Valid identity, not allowed to use this *function* (a customer calls `POST /products`) | `403 Forbidden` | `FORBIDDEN` |
| Valid identity, asks for an *object* that is not theirs | `404 Not Found` (or `403`) | `ORDER_NOT_FOUND` |

The last row is a design decision. Answering `403` to "order `o2` belongs to someone else" confirms that `o2` exists; answering `404` makes a foreign order indistinguishable from one that does not exist, which stops id enumeration. Stockroom uses **`404` for objects the caller may not see** and `403` for functions the caller may not call. I checked that a customer asking for another customer's order and for a nonexistent order both got identical `404` responses.

### The OWASP API Top 10 items this day covers

| OWASP item | Meaning | Example |
| --- | --- | --- |
| **API1 Broken Object Level Authorization (BOLA, "IDOR")** | the caller can read or change *another user's object* by changing an id | `GET /orders/o2` as ana returns ben's order |
| **API5 Broken Function Level Authorization** | a user reaches a function meant for another role | a customer calls `POST /products` or `/admin/…` |
| **API3 Broken Object Property Level Authorization** | the caller can read or write *fields* they should not (excessive data exposure, mass assignment) | `PATCH /me` with `{"role":"admin"}` |

BOLA is the most common serious API flaw because it cannot be found by looking at one request: the request is valid, the token is valid, the id exists. **Unguessable ids (UUIDs) are not a defense**: ids leak through logs, URLs, emails and other endpoints, and security cannot depend on a secret that is not a secret. The v1 route in my experiment ("any logged-in customer reads any order") is the bug in its purest form.

### Models: roles, attributes, ownership

- **RBAC** (role-based): users have roles; roles imply permissions. Stockroom has `customer < manager < admin`. Simple, auditable, and enough for *functions*. It cannot say "only *their own* orders".
- **ABAC** (attribute-based): a decision from attributes of the subject, the object, the action and the context: "a customer may read an order if `order.customerId == user.id`", "a manager may refund up to 1000 only in business hours". Needed for *objects* and conditional rules.
- **Ownership** is the simplest ABAC rule and covers most of an API: every row has an owner (`customer_id`), and a customer's reads and writes are restricted to their own rows.
- **ReBAC / ACL / policy engines** (relationships like "member of project", per-object grants; engines such as OPA, Casbin, Cedar, OpenFGA) become worth their cost when rules are many, change often, or must be shared between services. Know they exist; do not start there.

Use **permissions** (`orders:read:own`, `orders:read:any`, `products:write`) as the unit your code checks, and map roles to permissions in one table; then adding a role does not mean hunting for `role === 'manager'` strings across the codebase.

### Where to enforce, and how

1. **Deny by default.** Every route is authenticated and authorized unless explicitly public; a forgotten route must fail closed. Mount `requireAuth` on the whole `/v1` router and list the public routes (`/health`, `/auth/*`, the payment webhook) as exceptions.
2. **Coarse, function-level checks in middleware** (`requireRole('manager')`): cheap, visible next to the route, and tested by a matrix.
3. **Object-level checks in the service, using a policy function**, never in the controller and never only in the client. Put the rule in one pure function (`canReadOrder(actor, order)`) so it is testable and reused by every path (get, cancel, invoice PDF, export).
4. **Put the ownership condition in the query**, not after it: `WHERE id = $1 AND customer_id = $2`. It removes a class of mistakes (forgetting the check after the fetch), is one round trip, and returns "no row" for both missing and foreign objects, which gives the uniform `404` for free. Lists must apply the same scope (`WHERE customer_id = $actor`) or they are the BOLA bug in bulk.
5. **Property-level**: accept only the fields a caller may set (Zod `.strict()` or an explicit pick) and return only the fields they may see (a response DTO, never the ORM row: no `password_hash`, no internal ids). My `PATCH /me` experiment ignored `role` and `isAdmin` because the handler picked `name` explicitly; the lazy version, `update(req.body)`, is mass assignment (Day 68).
6. **Fresh state for sensitive actions.** The token tells you who the caller was; read the user's current role and status from the database for admin operations (Day 59).
7. **Log denials** (user, route, object id, reason, request id) at `warn`: a run of `404`s on foreign ids from one user is an enumeration attack, and you can only see it if you recorded it.

### API keys for machine callers

A partner's server calling `GET /v1/stock` cannot do a browser login. It authenticates with an **API key**: a long random secret, issued once, bound to an owner and scopes, revocable.

Design (verified in the experiment):

- **Format** `sk_<id>_<secret>`: a recognizable prefix (secret scanners can find leaked keys), a short non-secret **id** (12 hex characters) used to look the record up, and the **secret** (24 random bytes, base64url). The id lets you find the row without comparing against every hash and appears safely in logs and dashboards.
- **Store only `sha256(secret)`**, never the key. The secret is 192 random bits, so a fast hash is enough (Day 60's reasoning). The full key is shown **once** at creation.
- **Verify** by parsing the format, looking up by id, and comparing hashes with `timingSafeEqual`. For an unknown id still compare against a dummy hash so timing does not reveal which ids exist (Day 57). My run gave `200` for the valid key and `401` for a tampered, a garbage and (after revocation) the revoked key.
- **Scopes** on the key (`stock:read`), checked like roles; **owner**; `created_at`, `last_used_at`, `revoked_at`; an optional expiry.
- **Rotation**: allow two active keys per owner so the partner can switch without downtime; revoke the old one afterwards.
- **Rate limit per key** (Day 54), never accept the key in a URL (it lands in logs), send it in a header (`X-API-Key` or `Authorization: Bearer`).

### Trusting an identity header from a gateway

Many platforms (this repository included) put a gateway in front of the services: it authenticates the user and forwards the identity in a header such as `X-User-Info`. That header is **just text**: if a client can reach your service directly, or the gateway does not strip a client-supplied copy, anyone can send `{"id":"ana","role":"admin"}`. There are three ways to make the trust real:

1. **Network isolation**: the service accepts connections only from the gateway (private network, security groups, a service mesh with mutual TLS). Strongest and simplest *if* it is true everywhere, including health checks, internal tools and other services; it must be enforced by infrastructure, not hoped for.
2. **A signed header**: the gateway adds `X-Gateway-Timestamp` and `X-Gateway-Signature = HMAC-SHA256(secret, timestamp + "." + header)`; the service recomputes it, compares in constant time and rejects stale timestamps. In my experiment, an unsigned header answered `401`, a valid signature `200`, a header edited to `admin` with the old signature `401`, and a validly signed header ten minutes old `401`.
3. **A signed token** (the gateway forwards a JWT it signed; the service verifies it as in Day 59): the same idea with a standard format and key rotation through JWKS.

Also: the gateway must **strip** any incoming `X-User-Info` before adding its own, the service must validate the payload's shape (Zod), and a "trust the header" mode must be an explicit configuration, off by default.

## Code

`src/lib/authz.ts`:

```ts
import type { NextFunction, Request, RequestHandler, Response } from 'express';

import { ForbiddenError, UnauthorizedError } from './errors.js';

export type Role = 'customer' | 'manager' | 'admin';
const RANK: Record<Role, number> = { customer: 1, manager: 2, admin: 3 };

export interface Actor { userId: string; role: Role }

export const hasRole = (actor: Actor, min: Role): boolean => RANK[actor.role] >= RANK[min];

// Function-level guard: used on routes, tested by the authorization matrix.
export const requireRole = (min: Role): RequestHandler => (req: Request, _res: Response, next: NextFunction) => {
  if (!req.auth) throw new UnauthorizedError();
  if (!hasRole(req.auth as Actor, min)) throw new ForbiddenError();
  next();
};
```

`src/modules/orders/orders.policy.ts` (pure, no I/O):

```ts
import { hasRole, type Actor } from '../../lib/authz.js';

export const canReadOrder = (actor: Actor, order: { customerId: string }): boolean =>
  order.customerId === actor.userId || hasRole(actor, 'manager');

// For queries: the scope every read must apply. Customers see their own rows; managers see all.
export const orderScope = (actor: Actor): { customerId?: string } => (hasRole(actor, 'manager') ? {} : { customerId: actor.userId });
```

`src/modules/orders/orders.service.ts` (the ownership condition is inside the query):

```ts
async get(actor: Actor, id: string): Promise<OrderDto> {
  const order = await this.prisma.order.findFirst({ where: { id, ...orderScope(actor) }, include: { items: true } });
  if (!order) throw new OrderNotFoundError(id);             // a missing order and someone else's order look identical
  return toOrderDto(order);                                 // a DTO, not the ORM row
}

async list(actor: Actor, query: ListQuery): Promise<Page<OrderDto>> {
  return this.paginate({ where: { ...orderScope(actor) }, ...query });   // the same scope on lists
}
```

`src/lib/errors.ts` gains:

```ts
export class ForbiddenError extends AppError { constructor() { super(403, 'FORBIDDEN', 'You are not allowed to perform this action'); } }
```

API keys, migration (Day 45):

```sql
CREATE TABLE "api_keys" (
  "id"           TEXT PRIMARY KEY,                      -- the 12-hex-character public id from the key
  "owner"        TEXT NOT NULL,
  "secret_hash"  TEXT NOT NULL,                         -- sha256 hex of the secret part
  "scopes"       TEXT[] NOT NULL DEFAULT '{}',
  "created_at"   TIMESTAMPTZ(6) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  "last_used_at" TIMESTAMPTZ(6),
  "expires_at"   TIMESTAMPTZ(6),
  "revoked_at"   TIMESTAMPTZ(6)
);
```

`src/modules/auth/api-keys.service.ts`:

```ts
import { createHash, randomBytes, timingSafeEqual } from 'node:crypto';
import type { PrismaClient } from '@prisma/client';

const sha256Hex = (value: string): string => createHash('sha256').update(value).digest('hex');
const FORMAT = /^sk_([0-9a-f]{12})_([A-Za-z0-9_-]{32})$/;
const DUMMY = sha256Hex('dummy');

export class ApiKeysService {
  constructor(private readonly prisma: PrismaClient) {}

  async create(owner: string, scopes: string[]): Promise<{ id: string; key: string }> {
    const id = randomBytes(6).toString('hex');
    const secret = randomBytes(24).toString('base64url');
    await this.prisma.apiKey.create({ data: { id, owner, scopes, secretHash: sha256Hex(secret) } });
    return { id, key: `sk_${id}_${secret}` };                // shown to the caller once; only the hash is stored
  }

  async verify(raw: string | undefined): Promise<{ owner: string; scopes: string[]; keyId: string } | null> {
    const match = FORMAT.exec(raw ?? '');
    const record = match ? await this.prisma.apiKey.findUnique({ where: { id: match[1]! } }) : null;
    const expected = Buffer.from(record?.secretHash ?? DUMMY, 'hex');
    const got = Buffer.from(sha256Hex(match?.[2] ?? ''), 'hex');       // same length either way
    const ok = timingSafeEqual(got, expected);
    const live = record && !record.revokedAt && (!record.expiresAt || record.expiresAt > new Date());
    if (!ok || !live) return null;
    void this.prisma.apiKey.update({ where: { id: record.id }, data: { lastUsedAt: new Date() } }).catch(() => undefined);   // best effort
    return { owner: record.owner, scopes: record.scopes, keyId: record.id };
  }
}
```

A combined authentication middleware, so routes do not care how the caller proved identity:

```ts
export const authenticate: RequestHandler = async (req, _res, next) => {
  const bearer = /^Bearer (\S+)$/.exec(req.header('authorization') ?? '')?.[1];
  if (bearer) { req.auth = await verifyAccessToken(bearer); return next(); }                     // Days 59-60
  const key = req.header('x-api-key');
  if (key) { const k = await apiKeys.verify(key); if (!k) throw new InvalidTokenError(); req.auth = { userId: `key:${k.keyId}`, role: 'customer', scopes: k.scopes }; return next(); }
  throw new UnauthorizedError();
};
```

The signed gateway header (only when `AUTH_MODE=gateway`):

```ts
export const gatewayIdentity: RequestHandler = (req, _res, next) => {
  const info = req.header('x-user-info'), ts = req.header('x-gateway-timestamp'), sig = req.header('x-gateway-signature');
  if (!info || !ts || !sig) throw new UnauthorizedError();
  const fresh = Math.abs(Date.now() / 1000 - Number(ts)) < 60;
  const expected = createHmac('sha256', config.GATEWAY_SECRET).update(`${ts}.${info}`).digest();
  const got = Buffer.from(sig, 'hex');
  if (!fresh || got.length !== expected.length || !timingSafeEqual(got, expected)) throw new UnauthorizedError();
  req.auth = gatewayUserSchema.parse(JSON.parse(info));             // Zod: validate the shape, never trust it
  next();
};
```

## Build (20 min)

**Goal:** a deny-by-default API with role guards, ownership enforced in queries, API keys, and a test matrix that proves each rule.

**Steps**

1. Add `authz.ts`, `ForbiddenError`, and mount `authenticate` (JWT or API key) on the whole `/v1` router; list the public routes explicitly (`/health/*`, `/auth/*`, `/webhooks/payments`). Add a test that every route registered under `/v1` answers `401` without credentials, except the listed public ones (walk the router's stack, or keep a route inventory).
2. Apply `requireRole('manager')` to `POST /products`, `POST /products/:id/movements`, `GET /products/:id/movements`, the CSV report and `POST /orders/:id/fulfil`; `requireRole('customer')` elsewhere. Stub the `admin` role where needed for a user-management route.
3. **BOLA first, then fix**: implement `GET /v1/orders/:id` the lazy way (fetch by id, no scope), write `scripts/bola-check.mjs` showing that ana can read ben's order, then switch to `orderScope` in the query and show `404` for ben's order, for a nonexistent id, and `200` for a manager. Apply the same scope to `GET /v1/orders`, `POST /orders/:id/cancel` and any "download invoice" path; extend the script with a case for each.
4. **List scoping test**: ana creates two orders, ben one; `GET /v1/orders` as ana returns exactly two; as a manager returns all three; the response never contains a `customerId` other than ana's for ana.
5. **Authorization matrix** (`scripts/authz-matrix.mjs`): a table of `{ method, path, anonymous, customer, manager, admin }` expected status codes (`401/403/200/404`) for at least 12 routes; the script logs in four users, runs every cell and prints mismatches. Commit the table as `docs/authz-matrix.md` (generated by the script).
6. **Property level**: make `PATCH /v1/me` accept only `name` and `password` via `.strict()` (`422` for `role`), and return a DTO without `passwordHash`; show with a test that the response JSON never contains `password`, `passwordHash` or `role: admin` after an attempted escalation.
7. **API keys**: migration, `ApiKeysService`, `POST /v1/admin/api-keys` (admin only; returns the key once), `GET /v1/stock/levels` accepting `X-API-Key` with scope `stock:read`. Prove: valid `200`, wrong secret `401`, malformed `401`, revoked `401`, a key without the scope `403`, and that the database holds no raw key (`select secret_hash from api_keys` is 64 hex characters).
8. **Timing parity**: measure 200 requests with an unknown key id versus a known id with a wrong secret and show similar mean times.
9. **Gateway mode**: add `AUTH_MODE=gateway` with `gatewayIdentity` and a `GATEWAY_SECRET`. Write `scripts/gateway-sim.mjs` that signs headers like the gateway and shows the four outcomes from the concept section (unsigned `401`, valid `200`, edited-role `401`, stale `401`). Document in `docs/auth.md` that the gateway must strip client-supplied `X-User-Info` and that the secret is rotated through two accepted values.
10. In `notes/day-062.md` write one paragraph on `404` versus `403` for foreign objects and when you would pick `403` instead (for example when the resource's existence is not secret).

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $ANA" localhost:3000/v1/orders/$BEN_ORDER        # 404 (not 200, not 403)
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $ANA" localhost:3000/v1/orders/00000000-0000-0000-0000-000000000000   # 404: identical to the foreign case
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $MGR" localhost:3000/v1/orders/$BEN_ORDER        # 200
curl -s -o /dev/null -w '%{http_code}\n' -X POST -H "Authorization: Bearer $ANA" localhost:3000/v1/products -H 'Content-Type: application/json' -d '{}'   # 403
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/orders                                                  # 401
curl -s -H "X-API-Key: $KEY" localhost:3000/v1/stock/levels | jq 'type'                                            # "array" (or object): 200 with the scope
curl -s -o /dev/null -w '%{http_code}\n' -H "X-API-Key: ${KEY}x" localhost:3000/v1/stock/levels                    # 401
node scripts/bola-check.mjs && node scripts/authz-matrix.mjs && node scripts/gateway-sim.mjs                        # all pass; the matrix has no mismatches
```

<details>
<summary>Solution notes</summary>

- **Why the scope goes in the `where`.** `findFirst({ where: { id, customerId } })` returns `null` for both cases, so the service cannot forget to compare after the fetch and cannot leak existence through a different error. For writes use `updateMany({ where: { id, customerId }, … })` and check `count === 1`.
- **Role from the token or the database.** Use the token's `role` for `requireRole` on cheap routes; for the admin and key-management routes re-read the user (`users.findPublicById`) and check `role === 'admin'` and `isActive` there.
- **API-key principal.** Give the key's request a distinct `userId` (`key:<id>`) and a `scopes` array, and add `requireScope('stock:read')`, so a key can never satisfy `requireRole('manager')` by accident.
- **Walking the route inventory.** In Express 5 the router stack is internal; keep an explicit `routes.ts` inventory (method, path, access) that both mounts the routes and feeds the tests, so the test and the app cannot drift.
- **Generating the matrix.** Run the matrix after seeding four users; for `404` cases create the objects first with a different user. Treat any `200` where the table says `403`/`404` as a release blocker.
- **Gateway secret rotation.** Accept a list (`GATEWAY_SECRETS`), try each in constant time, and remove the old one after the gateway switches.

</details>

## Pitfalls

- **Authorizing in the client** (hiding a button) and nowhere on the server.
- **Checking only authentication** on object routes: "the user is logged in" is not "the user may read this".
- **Relying on unguessable ids** for security.
- **Fetching by id and checking ownership afterwards** (easy to forget on a second code path); also lists without the scope.
- **Different errors for foreign and missing objects** (`403` versus `404`), which enables enumeration.
- **Role strings scattered across the code** (`if (role === 'manager')`) instead of one policy or permission table.
- **Trusting the role in a long-lived token** for sensitive actions.
- **Allow-by-default routing**: a new route is public until someone remembers to protect it.
- **Returning ORM rows** (internal fields, hashes) or accepting `req.body` straight into `update` (mass assignment).
- **Storing API keys in plaintext**, logging them, accepting them in query strings, giving them no owner, scope, expiry or revocation.
- **Comparing API-key hashes with `===`**, or answering differently for unknown ids than for wrong secrets.
- **Trusting `X-User-Info` (or `X-Forwarded-User`) from the open network**; not stripping client copies at the gateway; no signature, no timestamp.
- **A "development bypass" that can reach production** (Day 59).
- **No audit trail of denials**, so enumeration and probing leave no trace.
- **Authorization rules that exist only in code comments or only in one service** while others reimplement them differently.

## Interview corner

**1. [J] What is the difference between 401 and 403?**
`401` means the caller is not authenticated (no or invalid credentials) and should authenticate; `403` means the caller is authenticated but not allowed to do this. For a resource that belongs to someone else, many APIs return `404` instead of `403` so that existence is not revealed.
*Follow-up: why `404` for foreign objects?* A `403` confirms the id exists, which helps enumeration and information leaks; `404` is the same answer for "missing" and "not yours".

**2. [J] What is BOLA/IDOR and how do you prevent it?**
The API accepts an object id and does not verify the caller may access that object, so changing the id reads or changes someone else's data. Prevent it by enforcing ownership or policy on every object access, ideally inside the data query (`WHERE id = ? AND owner = ?`), on lists as well as single reads, and by testing it with two users.
*Follow-up: do UUIDs fix it?* No; ids leak and are not secrets.

**3. [M] RBAC versus ABAC?**
RBAC grants permissions through roles and is simple and auditable but coarse (it cannot say "only their own"). ABAC decides from attributes of the user, object and context, so it can express ownership, tenancy and conditions, at the price of more complex policies. Most APIs use RBAC for functions and ownership/ABAC for objects.
*Follow-up: when do you reach for a policy engine?* When rules are numerous, change often, or must be shared and audited across services.

**4. [M] How do you design API keys?**
A recognizable prefix, a public id for lookup and a long random secret; store only a hash of the secret; show the key once; give it an owner, scopes, an optional expiry and revocation; compare hashes in constant time; allow two active keys for rotation; rate limit per key; send it in a header, never a URL.
*Follow-up: why is SHA-256 enough for the hash?* The secret is high-entropy random data, so there is nothing to guess; slow hashes are for human passwords.

**5. [M] Your service trusts an `X-User-Info` header from a gateway. What can go wrong and how do you secure it?**
Any client that can reach the service directly, or any gateway that does not strip a client-supplied copy, can impersonate anyone, including an admin. Secure it with network isolation (mTLS or private networking), a signed header with a timestamp (HMAC verified in constant time) or a signed token verified with JWKS, strict validation of the payload, and fail-closed configuration.
*Follow-up: is network isolation enough on its own?* Only if it is enforced for every path, including internal tools and other services; defense in depth adds the signature.

**6. [M] What is mass assignment (property-level authorization) and how do you stop it?**
The server copies request fields straight into a model, so a caller sets fields they should not (`role`, `isAdmin`, `price`). Accept an explicit allowlist of fields (strict schemas), use separate input and output DTOs, and never pass `req.body` into an update.
*Follow-up: what about the reverse (excessive data exposure)?* Serialize through a response DTO that names every returned field.

**7. [S] Design authorization for a multi-tenant SaaS API with roles inside each tenant, per-project sharing and an audit requirement.**
Model memberships (user, tenant, role) and per-resource grants; every table carries `tenant_id`; the actor's tenant comes from the verified token, never from the request; every query includes the tenant scope (and use database row-level security as a second layer); policies are functions or an engine (Cedar, OPA, OpenFGA) with unit tests and a generated test matrix; cross-tenant access is impossible by construction and tested with two tenants in CI; sensitive actions re-check fresh state and are audit-logged with actor, action, object and decision; admin and support access is separate, time-limited and logged.
*Follow-up: how do you prove it works?* A permission matrix test over roles × routes × (own, same tenant, other tenant), plus fuzzing ids across tenants.

## In a real codebase

This service is a useful specimen of "authenticated, but not (yet) authorized". In [src/app.ts](../../../../src/app.ts) the order of mounting tells the story: `/api/admin` is mounted **before** any auth with the comment "TODO: put this behind `auth` once admin-panel authorization is defined — intentionally open for now"; `/api/diagnostics` sits behind its own `diagnosticsKey` guard (the API-key pattern of today, with `timingSafeEqual` on digests, Day 57); and everything else is `app.use('/api', auth, router)`, which attaches `req.user` and nothing more. A search of `src/` finds no module that reads `req.user` after [src/middlewares/auth.ts](../../../../src/middlewares/auth.ts) sets it, apart from its type definition: the identity (with roles, permissions, `isAdmin`) is parsed and validated carefully, but no route checks it. For this product that is a defensible shape (the data is platform-wide analytics, not per-user rows, so there is no object-level ownership to violate, and the gateway decides who may reach the service at all), and the two exceptions are exactly where today's rules start to matter: the admin routes (function-level authorization: they trigger and stop sync pipelines, CLAUDE.md §6) are open by an explicit, commented decision, which is acceptable only while the network keeps everyone else out, and the day "admin-panel authorization is defined", the right shape is the one above: `requireRole`-style middleware on that router reading `req.user.isAdmin` or a permission, with a matrix test.

The comment is also a good model of how to leave a known gap: it names the missing piece, says it is intentional, and sits next to the code. Compare that with an unmarked gap, which is how BOLA bugs survive reviews.

## Further reading

- OWASP API Security Top 10 (2023): API1 BOLA, API3 BOPLA, API5 BFLA: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- OWASP, "Authorization Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- OWASP, "Insecure Direct Object Reference Prevention Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html
- NIST, "Guide to Attribute Based Access Control (ABAC)", SP 800-162: https://csrc.nist.gov/publications/detail/sp/800-162/final
- RFC 6750, Bearer token usage (the `WWW-Authenticate` challenge): https://www.rfc-editor.org/rfc/rfc6750
