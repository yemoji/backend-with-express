# Day 64: The OWASP API Security Top 10: a map of how APIs get broken

**Day 64 · Phase 3: Authentication and security · Week 10 · Level: Mid**

## Goal

By the end of today you can:

- name the ten risks of the OWASP API Security Top 10 (2023 edition), say in one sentence what each one means, and give an example in an Express service;
- connect each risk to the day of this course where you build its defense, and to the layer of the request path where it is stopped;
- run a **self-audit** of Stockroom: a route inventory, a black-box script for the "boring" misconfigurations, and a written findings list with severity and owner.

## Recall (10 min)

1. (Day 62) A customer asks for an order that belongs to someone else. Which status code does Stockroom return, and why that one?
2. (Day 31) What does a `.strict()` Zod object do with a field it does not know, and why does that matter for security?
3. (Day 54) A login counter lives in Redis. Which two Redis operations make a fixed-window counter, and what happens if the process dies between them?

<details>
<summary>Answers</summary>

1. `404 Not Found`, the same answer as for an id that does not exist, so the response does not confirm that the order exists (no enumeration). Functions the caller may not use return `403`.
2. It rejects the request (Stockroom answers `422`) instead of silently dropping or accepting the extra field. That closes mass assignment: `{"role":"admin"}` cannot reach a model.
3. `INCR key` and `EXPIRE key window` (set the expiry when the counter becomes 1). If the process dies after `INCR` and before `EXPIRE`, the key never expires and the client is blocked forever; use one atomic script (or `SET key 1 EX window NX` then `INCR`) so both happen together.

</details>

## Concept (25 min)

> Facts about the 2023 list come from the OWASP project's own pages (see Further reading). The behaviours of Express below were run in a scratch Express 5 application and a black-box audit script; both outputs are shown. Numbering and wording of the list can change between editions.

### What the list is, and what it is not

The **OWASP API Security Top 10** is a ranked awareness list of the most common and most damaging API weaknesses, built from reported incidents and community data. It is not a standard you can "pass" and not a complete list: it is a checklist of where to look first and a shared vocabulary for reviews, penetration tests and interviews. The 2023 edition (the second, after 2019) is the one used here.

Two facts shape the whole list:

1. **Most API breaches are authorization or business-logic failures, not clever exploits.** The request is syntactically valid, the token is valid, the id exists; the server simply does not check enough. Scanners find this badly; a reviewer who knows the data model finds it quickly.
2. **An API exposes the application's data model directly.** There is no page between the attacker and the object, so every id, field, filter and verb is attack surface.

### The ten items

| # | Name | One-sentence meaning | Where Stockroom defends | Day |
| --- | --- | --- | --- | --- |
| API1 | Broken Object Level Authorization (BOLA) | The caller changes an id and reaches someone else's object. | Ownership in the query; `404` for foreign objects | 62 |
| API2 | Broken Authentication | Weak or bypassable login, tokens, resets, keys. | Password hashing, short access tokens, rotated refresh tokens, rate-limited login | 57 to 61, 67 |
| API3 | Broken Object Property Level Authorization | The caller reads or writes **fields** they should not (excessive data exposure, mass assignment). | Response DTOs, strict input schemas | 31, 62, 68 |
| API4 | Unrestricted Resource Consumption | One caller can use unbounded CPU, memory, bandwidth, money or third-party quota. | Body limits, page-size caps, rate limits, timeouts, export streaming | 22, 30, 55, 67 |
| API5 | Broken Function Level Authorization (BFLA) | A user reaches a function meant for another role (admin routes, the wrong verb). | Deny-by-default router, role guards, authorization matrix | 62 |
| API6 | Unrestricted Access to Sensitive Business Flows | A legitimate flow is abused at scale (scalping, spam orders, referral fraud). | Quantity caps, per-account limits, reservation expiry, anomaly review | 64 (here), 67 |
| API7 | Server-Side Request Forgery (SSRF) | The server fetches a URL the attacker chose and reaches internal systems. | URL allowlist, resolved-address checks, no redirects | 68 |
| API8 | Security Misconfiguration | Defaults, verbose errors, missing headers, permissive CORS, debug routes left on. | `helmet`, one error shape, strict CORS, config checks | 25, 66, 33 |
| API9 | Improper Inventory Management | Old versions, forgotten hosts and undocumented routes stay live and unprotected. | Route inventory, versioned prefix, retirement policy | 34, 64 (here) |
| API10 | Unsafe Consumption of APIs | You trust a third party's response more than a user's input. | Validate upstream data, timeouts, no blind redirects | 68 |

The sections below add what the table has no room for. Days 57 to 63 and the rest of this week cover most of the other items; today adds the ones nobody owns by default: **API4, API6, API8, API9 and API10**.

### API4: Unrestricted Resource Consumption

Every request costs something: CPU, memory, a database connection, bandwidth, an SMS, a call to a metered third-party API. If the caller controls the amount, they control your bill and your availability. The classic Express-level levers:

| Lever | Where | Default in Express 5 |
| --- | --- | --- |
| Body size | `express.json({ limit })` | `100kb`; larger bodies are rejected with `413` (confirmed below) |
| Page size | the Zod schema of the list route | **none**: `?limit=999999999` reaches your handler as the string `"999999999"` |
| Number of requests | a rate limiter (Day 67) | none |
| Time per request | server timeouts, query timeouts (Day 67) | server `requestTimeout` 300 s, but no per-route timeout |
| Work per request | query cost, nested filters, report size | none |

I ran the "no cap" case: an Express 5 route echoing `req.query.limit` printed `{"limit":"999999999"}` in both development and production. Express does not validate query strings; the Zod schema must say `limit: z.coerce.number().int().min(1).max(100).default(20)`. Include the *total* work of a request: a handler that accepts an array of ids needs a maximum array length, a CSV export needs streaming (Day 55) and a row ceiling, and a login route needs a rate limit.

### API6: Unrestricted Access to Sensitive Business Flows

Here nothing is "broken" in the code: the flow is used as designed, at a scale or speed the business did not intend. Examples for Stockroom: a script creates 10,000 orders that reserve all stock and never pays (hoarding); a customer applies a promotion code in a loop; a bot registers thousands of accounts. The defenses are business rules plus technical limits:

- cap the **quantity per order** and **open orders per customer**;
- give reservations an **expiry** so unpaid stock returns to the pool;
- limit by **account, IP and device** (Day 67), with stricter limits on the flows that move money or stock;
- add friction for suspicious patterns (verification, delay, manual review);
- measure: an alert on "orders created per account per hour" is worth more than a clever header.

Ask of every flow: *what would a motivated user do if it were free and automated?*

### API8: Security Misconfiguration

Misconfiguration is the largest family and the easiest to audit mechanically. I ran a scratch Express 5 app in both modes:

| Behaviour | `NODE_ENV=development` | `NODE_ENV=production` |
| --- | --- | --- |
| Unhandled `throw new Error('secret db host=10.0.0.5')` with no error middleware | Response is an HTML page containing `Error: secret db host…` and the stack | Response is `Internal Server Error`; **the stack is still printed to stderr** |
| Unknown route, no 404 handler | HTML `Cannot GET /nope` page | the same HTML page |
| `X-Powered-By` header | `Express` | `Express` (in both) |
| After `app.disable('x-powered-by')` | header absent | header absent |

So three habits follow: set `NODE_ENV=production` in every deployed environment (it also changes caching and performance behaviour), always install **your own** 404 and error middleware that return one JSON envelope (Day 25), and remove the fingerprint header (`helmet` does it, Day 66). A misconfiguration checklist for an Express service:

- `NODE_ENV=production`; debug logging off; no stack in responses (the envelope `{error:{code,message,requestId}}`, details only for validation failures);
- `x-powered-by` removed; security headers set (Day 66); HTTPS only with `Strict-Transport-Security` at the edge;
- CORS: an explicit allowlist, never `*` with credentials (Day 66);
- no development bypass reachable in production (Day 59), no default accounts or keys, no `.env` served, no directory listings from `express.static`;
- documentation and metrics endpoints (`/docs`, `/metrics`, `/debug`) protected or not exposed;
- every HTTP method you do not use returns `404`/`405`, not a surprising handler;
- secrets only from the environment or a secret store, validated at startup (Day 33);
- dependencies patched (Day 68).

### API9: Improper Inventory Management

You cannot protect an endpoint you forgot. Typical findings: `/v1` is protected but `/v0` (older, no authorization) still runs; a staging host shares the production database; a "temporary" `/debug/heap` route was never removed; a beta field lives on in the response; nobody knows which clients still call which version. Defenses:

- **One route inventory** as code (method, path, access level, owner, version) that both mounts the routes and feeds tests and documentation (Day 62 used it for the matrix; Day 34's OpenAPI document is its public face);
- a **versioning and retirement policy**: announce deprecation, send `Deprecation` and `Sunset` response headers on old versions (the `Sunset` header is RFC 8594; the `Deprecation` header is an IETF standard-track RFC since 2025), measure traffic per version, then turn the old one off;
- **environment hygiene**: separate databases and secrets per environment, and a list of hosts you own;
- **data flow inventory**: which routes return personal data, and which third parties receive it.

> Verify: the exact RFC number and status of the `Deprecation` header (RFC 9745) at the time you read this.

### API10: Unsafe Consumption of APIs

When Stockroom calls a payment provider, a shipping API or an identity provider, the response is **input**, and developers tend to trust it because "it is a known partner". The partner can be compromised, misconfigured, or simply wrong. Treat upstream data like user data: validate it with a schema, set connect and total timeouts, cap response size, do not follow redirects to arbitrary hosts (SSRF, Day 68), do not interpolate it into queries or file paths, and fail safely when it changes shape. This repository's SEBA client (below) is a good example of reading a hostile-format source defensively.

### Authentication and authorization items in one table

API1, API2, API3 and API5 are the **access-control** group, and the same test finds most of them: for every route, try it as *nobody*, as a *customer who does not own the object*, and as a *customer calling an admin function*. Day 62's matrix script is that test; Day 63's checker runs a subset.

### A threat-modelling shortcut: STRIDE per route

When a route is new, ask six questions in order: can someone **S**poof an identity for it, **T**amper with its input or stored data, **R**epudiate (deny doing it, because there is no log), cause **I**nformation disclosure, cause **D**enial of service, **E**levate privilege? The OWASP items are the common answers.

## Code (20 min)

### A route inventory that drives the app and the audit

```ts
// src/routes.ts (sketch)
export type Access = 'public' | 'customer' | 'manager' | 'admin' | 'apikey:stock:read';

export interface RouteSpec {
  method: 'get' | 'post' | 'put' | 'patch' | 'delete';
  path: string;                 // relative to /v1
  access: Access;
  owner: string;                // team or person responsible
  handler: RequestHandler;
  tags?: ('sensitive-flow' | 'personal-data' | 'costly')[];
}

export const routes: RouteSpec[] = [
  { method: 'get',  path: '/health/live', access: 'public',   owner: 'platform', handler: live },
  { method: 'post', path: '/auth/login',  access: 'public',   owner: 'identity', handler: login, tags: ['sensitive-flow'] },
  { method: 'get',  path: '/orders/:id',  access: 'customer', owner: 'orders',   handler: getOrder, tags: ['personal-data'] },
  { method: 'post', path: '/products',    access: 'manager',  owner: 'catalog',  handler: createProduct },
];

const guards: Record<Access, RequestHandler[]> = {
  public: [],
  customer: [authenticate, requireRole('customer')],
  manager: [authenticate, requireRole('manager')],
  admin: [authenticate, requireRole('admin')],
  'apikey:stock:read': [authenticate, requireScope('stock:read')],
};

export function mount(router: Router): void {
  for (const r of routes) router[r.method](r.path, ...guards[r.access], r.handler);   // the only place a route is registered
}
```

Because every route is registered from one list, a new route **cannot** be forgotten by the audit, and its access level is a required field: there is no way to write "public by accident".

### The audit script for the boring items

`scripts/audit-basics.mjs` makes black-box requests and checks API8, API4 and API9 symptoms. It uses only the built-in `fetch`.

```js
// scripts/audit-basics.mjs. Usage: node scripts/audit-basics.mjs [baseUrl]
const BASE = process.argv[2] ?? 'http://localhost:3000';
let failed = 0, warned = 0;
const line = (tag, name, extra = '') => console.log(`${tag.padEnd(5)} ${name}${extra ? '  -> ' + extra : ''}`);
const must = (name, cond, extra) => { if (cond) line('ok', name); else { failed++; line('FAIL', name, extra); } };
const should = (name, cond, extra) => { if (cond) line('ok', name); else { warned++; line('warn', name, extra); } };

async function call(method, path, { headers = {}, body } = {}) {
  const res = await fetch(BASE + path, { method, headers, body, redirect: 'manual' });
  const text = await res.text();
  let json; try { json = JSON.parse(text); } catch { /* not JSON */ }
  return { status: res.status, headers: res.headers, text, json };
}
const isEnvelope = (r) => typeof r.json?.error?.code === 'string' && typeof r.json?.error?.message === 'string';
const leaksInternals = (r) => /\n\s+at\s|node_modules|\.ts:\d+|\.js:\d+|ECONNREFUSED|prisma|SELECT /i.test(r.text);

// API8 Security misconfiguration
const a = await call('GET', '/v1/definitely-not-a-route');
must('unknown route -> 404 JSON envelope', a.status === 404 && isEnvelope(a), `status ${a.status}, body ${a.text.slice(0, 60)}`);
must('no X-Powered-By header', !a.headers.has('x-powered-by'), a.headers.get('x-powered-by'));
should('X-Content-Type-Options: nosniff', a.headers.get('x-content-type-options') === 'nosniff', 'add helmet (Day 66)');

const bad = await call('POST', '/v1/auth/login', { headers: { 'content-type': 'application/json' }, body: '{"email": ' });
must('malformed JSON -> 400/422 envelope, not 500', [400, 422].includes(bad.status) && isEnvelope(bad), `status ${bad.status}`);
must('error bodies never show stack traces or file paths', !leaksInternals(bad) && !leaksInternals(a));

const big = await call('POST', '/v1/auth/login', { headers: { 'content-type': 'application/json' }, body: JSON.stringify({ email: 'a@b.co', password: 'x'.repeat(2_000_000) }) });
must('2 MB body -> 413 (body limit)', big.status === 413, `status ${big.status}`);

// API4 Unrestricted resource consumption
const lim = await call('GET', '/v1/products?limit=100000');
must('limit=100000 is rejected or capped', lim.status === 422 || lim.status === 400 || (lim.status === 200 && (lim.json?.data?.length ?? lim.json?.length ?? 0) <= 100), `status ${lim.status}`);
const neg = await call('GET', '/v1/products?limit=-1');
must('limit=-1 -> 4xx', neg.status >= 400 && neg.status < 500, `status ${neg.status}`);

// API5/API2 deny by default
const anon = await call('GET', '/v1/orders');
must('anonymous GET /v1/orders -> 401', anon.status === 401 && isEnvelope(anon), `status ${anon.status}`);

// API9 Improper inventory: things that must not be reachable by guessing
for (const p of ['/.env', '/.git/config', '/debug', '/metrics', '/swagger.json', '/openapi.json', '/v1/admin', '/v0/products', '/graphql']) {
  const r = await call('GET', p);
  should(`${p} is not served to anonymous callers`, r.status === 401 || r.status === 403 || r.status === 404, `status ${r.status}`);
}

// CORS: a disallowed origin must not be echoed
const cors = await call('OPTIONS', '/v1/products', { headers: { origin: 'https://evil.example', 'access-control-request-method': 'GET' } });
must('disallowed Origin gets no Access-Control-Allow-Origin', !cors.headers.get('access-control-allow-origin'), cors.headers.get('access-control-allow-origin'));

console.log(`\n${failed ? 'FAILED' : 'PASSED'}: ${failed} failure(s), ${warned} warning(s)`);
process.exit(failed ? 1 : 0);
```

I ran this script against two tiny Express 5 stand-in servers. The **hardened** one (`x-powered-by` disabled, JSON 404, a JSON error middleware mapping body-parser errors, a Zod-like limit check) printed `PASSED: 0 failure(s), 1 warning(s)` (the `nosniff` warning, because `helmet` is Day 66). The **default** one (no error middleware, no limit check) printed:

```text
FAIL  no X-Powered-By header  -> Express
FAIL  malformed JSON -> 400/422 envelope, not 500  -> status 500
FAIL  error bodies never show stack traces or file paths
FAIL  2 MB body -> 413 (body limit)  -> status 500
FAIL  limit=100000 is rejected or capped  -> status 200
FAIL  limit=-1 -> 4xx  -> status 200
FAILED: 6 failure(s), 1 warning(s)
```

> It has not been run against a real Stockroom; expect to adjust paths (`/v1/products`) to your own routes.

Two lessons from that run. **Malformed JSON is a `400`**: `express.json()` (body-parser) throws an error carrying `status: 400` and `type: 'entity.parse.failed'`, and a too-large body carries `status: 413` and `type: 'entity.too.large'`; an error handler that maps only your own `AppError` and turns everything else into `500` converts a client mistake into a server error (and pages someone at night). Handle both:

```ts
// in the central error handler, before the generic 500
const status = (err as { status?: number }).status;
if (typeof status === 'number' && status >= 400 && status < 500) {
  const code = (err as { type?: string }).type === 'entity.too.large' ? 'PAYLOAD_TOO_LARGE'
    : (err as { type?: string }).type === 'entity.parse.failed' ? 'INVALID_JSON' : 'BAD_REQUEST';
  return void res.status(status).json({ error: { code, message: 'The request could not be processed', requestId: req.id } });
}
```

And the 100 kB default is a deliberate protective limit; raise it for one route (an import endpoint), never globally.

### The findings list

A self-audit is only useful if it ends in a written list that someone owns:

```markdown
# Stockroom security findings (audit of 2026-…)

| ID | OWASP | Finding | Evidence | Severity | Owner | Fix / date |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | API8 | `X-Powered-By: Express` is sent | audit-basics.mjs line 2 | Low | platform | `helmet` on Day 66 |
| F2 | API4 | `GET /v1/products?limit=100000` returns 200 | audit-basics.mjs | Medium | catalog | Zod `max(100)` |
| F3 | API9 | Route inventory has no owner for `/v1/reports/*` | routes.ts | Low | reports | add owner |
```

Severity: **Critical** (data of other users or money is reachable now), **High** (exploitable with a normal account), **Medium** (needs conditions or has limited impact), **Low** (hardening). Re-run the audit after every fix and keep the list in the repository.

## Build (20 min)

**Goal:** a repeatable self-audit of Stockroom as it stands after Day 63, producing a findings list you will close during the rest of this week.

**Steps**

1. Create `src/routes.ts` with the inventory pattern above and move the existing routes into it (method, path, `access`, `owner`). Delete any route registration outside `mount`.
2. Add `scripts/audit-basics.mjs`, adapt the paths, and run it against your server. Save the output to `docs/audit/day-064-before.txt`.
3. Fix the cheap failures now: `app.disable('x-powered-by')`; map body-parser errors to `400 INVALID_JSON` and `413 PAYLOAD_TOO_LARGE`; add `limit` and `offset`/cursor maxima to every list schema; make the 404 handler return the envelope. Re-run and save `docs/audit/day-064-after.txt`.
4. Write `docs/security-findings.md` with at least **eight** findings, one per OWASP item API1 to API10 where something applies (it is acceptable for an item to say "no finding, evidence: …"). Use the table above, with severity and a target day of this week.
5. For **API6**, pick the order flow and list three abuse scenarios with a defense for each (for example: cap `quantity` at 100 per line, at most five unpaid orders per customer, reservation expiry in 15 minutes); implement the first as a Zod `max` and write the other two in the findings list as open items.
6. For **API9**, add a `GET /v1/meta/routes`-style check **only as a test** (not a route): a test that fails when any registered Express route is not in the inventory. In Express 5 inspect the router stack in the test only, or compare your inventory with the OpenAPI paths.
7. In `notes/day-064.md` answer: "Which of the ten risks could a scanner find without knowing our data model, and which could not?"

**Acceptance criteria**

```bash
node scripts/audit-basics.mjs http://localhost:3000        # exit code 0; warnings allowed only for items scheduled in findings
curl -si localhost:3000/v1/nope | grep -ci '^x-powered-by'  # 0
curl -s -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":' | jq -r '.error.code'   # INVALID_JSON
curl -s -o /dev/null -w '%{http_code}\n' 'localhost:3000/v1/products?limit=100000'    # 422
test "$(grep -c '^| F' docs/security-findings.md)" -ge 8 && echo findings-ok
```

<details>
<summary>Solution notes</summary>

- **Why `422` and not clamping.** Silently clamping `limit=100000` to 100 hides client bugs and makes two different requests look the same in caches and logs. Rejecting is explicit; clamping is acceptable when documented (some public APIs do it). Pick one and apply it everywhere.
- **Where the body-parser error mapping goes.** In the same central error middleware (Day 25), before the generic branch. Do not add a second error handler for it.
- **Making the route-inventory test.** In a test, build the app, then compare `routes` with the paths from your OpenAPI document or with a list produced by a small helper that wraps `router[method]` during `mount`. Avoid reading Express's private `router.stack` in production code: it is an implementation detail that changed between 4 and 5.
- **Severity is about impact times ease**, not about how the finding feels. An unauthenticated `/metrics` that leaks route names is Low; an unscoped `GET /orders/:id` is Critical.
- **Warnings are not passes.** If the audit prints a warning, the findings list must contain it with a date.

</details>

## Pitfalls

- **Treating the Top 10 as a checklist to be "passed"** rather than as a prompt for thinking about your own data model.
- **Auditing only what a scanner can see**: BOLA, BFLA and business-flow abuse need two users and an understanding of the domain.
- **Fixing the symptom in one route** (a limit on `/products`) and forgetting the same pattern on `/orders` and `/reports`.
- **Debug and documentation routes left on** (`/docs`, `/metrics`, `/debug`, a GraphQL playground).
- **Mapping every unknown error to 500**, including client mistakes such as malformed JSON, so clients cannot tell their error from yours and alerts fire for bad requests.
- **Different environments sharing a database or secrets**, so a staging bug becomes a production incident.
- **No owner for a route**: nobody patches what nobody owns.
- **Relying on obscurity** (an unlinked URL, an unguessable id, a header the client "should" send).
- **Trusting partner APIs** more than users: no schema, no timeout, unbounded response.
- **A findings list that lives in a chat** instead of the repository, with no severity, owner or date.
- **Running the audit once.** Run it in CI against a throwaway instance so a regression fails the build.

## Interview corner

**1. [J] Name a few items from the OWASP API Security Top 10 and say how you would prevent one of them.**
Broken Object Level Authorization (API1), Broken Authentication (API2), Unrestricted Resource Consumption (API4), Security Misconfiguration (API8) and SSRF (API7) are typical answers. For BOLA: put the ownership condition in the database query, return `404` for foreign objects, and test with two users.
*Follow-up: why is BOLA number one?* Because it is common, easy to exploit by changing an id, and invisible to scanners that do not know who owns what.

**2. [J] What is the difference between 401 and 403, and between 400 and 422?**
`401` means not authenticated, `403` means authenticated but not allowed. `400` is a malformed request (broken JSON, wrong content type); `422` means the request was well-formed but failed validation (a field out of range). The exact split is a convention; consistency matters.
*Follow-up: which status does Express's JSON parser produce for broken JSON?* `400`, with `type: 'entity.parse.failed'`; your error handler must not turn it into `500`.

**3. [M] What does "unrestricted resource consumption" cover beyond rate limiting?**
Anything where the caller controls the amount of work or cost: body and upload size, page size and filter depth, array lengths, export size, query complexity, concurrency, timeouts, and third-party calls that cost money (SMS, e-mail, paid APIs). Rate limiting caps the *count* of requests; the other limits cap the *size and cost* of each.
*Follow-up: how do you find the limits you forgot?* List every input a caller controls on each route and ask "what happens at 1000 times the normal value?".

**4. [M] What is "unrestricted access to sensitive business flows" and how is it different from a rate limit?**
The flow works as designed but is abused at scale: scalping, stock hoarding, fake registrations, coupon farming. Rate limiting helps but the real defenses are domain rules (quantity caps, reservation expiry, one coupon per account), identity and device signals, friction for suspicious behavior, and monitoring of the business metric.
*Follow-up: give an example in an order system.* An attacker creates unpaid orders that reserve all stock; cap open orders per customer and expire reservations.

**5. [M] What does a production-ready Express app configure to avoid security misconfiguration?**
`NODE_ENV=production`, no `X-Powered-By`, security headers (`helmet`), a custom 404 and error handler returning one JSON shape without stacks, an explicit CORS allowlist, body and page-size limits, HTTPS and HSTS at the edge, no debug or documentation routes exposed, validated configuration, and patched dependencies.
*Follow-up: what does Express print if you do not install an error handler?* An HTML page: with the message and stack in development, `Internal Server Error` in production; the stack is still written to stderr.

**6. [M] How do you keep an inventory of your API and why does it matter?**
Define routes in one list with method, path, access level, owner and version; generate the OpenAPI document and tests from it; track traffic per version and retire old ones with `Deprecation` and `Sunset` headers; separate environments. Forgotten versions and hosts are attack surface nobody patches.
*Follow-up: what is a symptom of a bad inventory?* An incident caused by `/v1` being fixed while `/v0` stayed vulnerable.

**7. [S] You are asked to security-review an API you have never seen in one day. What do you do?**
Start with the inventory (OpenAPI, router, gateway config); classify routes by access level and data sensitivity; run the black-box audit for misconfigurations; test access control with at least two users per role (BOLA, BFLA, property level) on every object route; read the code for authentication (token validation, key storage, reset flows), validation and queries (SQL, NoSQL, shell, SSRF sinks, file paths); check limits and timeouts; review dependencies and secrets handling; model the three most valuable business flows for abuse. Produce a findings list with evidence, severity and fix suggestions, and agree retest criteria.
*Follow-up: what do you test first and why?* Object-level authorization on the routes that return personal or financial data, because it is both the most common and the most damaging.

## In a real codebase

Reading the middleware chain of this service against today's list is a quick audit. In [src/app.ts](../../../../src/app.ts) the order is `cors`, `requestLogger`, `express.json()`, then the routers, then `notFound` and `errorHandler`. Against the ten items:

- **API8, errors.** [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts) is a good model: `AppError` becomes the documented envelope, anything else is logged with pino and answered with a generic `Internal server error`, so no stack leaves the process. [src/middlewares/not-found.ts](../../../../src/middlewares/not-found.ts) returns the envelope too, and its message echoes `req.method` and `req.originalUrl` (inside JSON, so it is not an HTML injection, but reflecting input into messages is a habit worth noticing).
- **API8, the gap.** The handler checks only `instanceof AppError`. A body-parser error (broken JSON from `express.json()` in line 17) is not an `AppError`, so by reading the code it would be answered as `500 INTERNAL_ERROR` and logged as an unhandled error, the exact failure the audit script's "malformed JSON" check looks for. I did not run this repository's server (the course never starts it), so treat this as a reading, not a measurement.
- **API8, headers.** A search of `src/` finds no `helmet` and no `x-powered-by` setting, so Express's default fingerprint header is sent. Because a gateway sits in front, it may remove or add headers; check what clients actually see.
- **API4.** `express.json()` is used with the default 100 kB limit, which is a sensible default for this read-mostly API. There is no inbound HTTP rate limiter in the source; the only limiter is *outbound* ([src/grpc/call.ts](../../../../src/grpc/call.ts) uses `acquireGrpcSlot` to respect the upstream's limits). Whether inbound limiting belongs here or at the gateway is exactly the question the audit should record. The export endpoints stream or batch their reads (§6 of the project's own notes on keeping the event loop free), which is the API4 defense for heavy responses.
- **API9.** The mount points are few and explicit (`/api/admin`, `/api/diagnostics`, `/api`), so the inventory is easy to keep; the diagnostics router returns `404` when its key is unset, which is the right default for an ops route.
- **API10.** [src/lib/seba-client.ts](../../../../src/lib/seba-client.ts) classifies upstream failures (`config`, `auth`, `schema`) and refuses to store a table whose row counts do not match the server's own counts. That is "unsafe consumption" handled well: the upstream response is verified before it is trusted.

None of these notes is a vulnerability claim: the service's trust model (a gateway in front, platform-wide analytics data) changes severity, and that is the right way to write a finding: with the context that sets its severity.

## Further reading

- OWASP API Security Top 10 (2023) index: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
- OWASP, "REST Security Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
- OWASP, "Error Handling Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html
- Express, "Production best practices: security": https://expressjs.com/en/advanced/best-practice-security.html
- RFC 8594, The Sunset HTTP header field: https://www.rfc-editor.org/rfc/rfc8594

Next: [Day 65: Injection](day-065-injection.md)
