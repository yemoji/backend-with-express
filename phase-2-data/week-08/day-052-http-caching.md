# Day 52: HTTP caching from the server

**Day 52 · Phase 2: Data · Week 8 · Level: Mid**

## Goal

By the end of today you can:

- explain how browsers, proxies and CDNs decide whether to reuse a response (freshness) and how they check it cheaply (validation), and set `Cache-Control`, `ETag`, `Last-Modified` and `Vary` to match;
- choose a policy per resource type (immutable assets, private API data, public lists, sensitive data, errors);
- implement conditional `GET`s so that a `304` skips the expensive work, and test them without fooling yourself.

## Recall (10 min)

1. (Yesterday) Why is the delete-on-write invalidation preferred to update-on-write in cache-aside?
2. (Two days ago) Which Redis structure gives a leaderboard, and which command increments a member's score?
3. (Seventeen days ago, Day 35) What does `If-Match` protect against?

<details>
<summary>Answers</summary>

1. Deleting is idempotent and independent of write order; updating can store the older value if two writers race.
2. A sorted set: `ZINCRBY` to add to a member's score, `ZREVRANGE … WITHSCORES` to read the top N.
3. Lost updates: the write applies only if the resource still has the version the client read; otherwise `412`.

</details>

## Concept (25 min)

### Two kinds of HTTP cache

HTTP has caching built in, with no code on the client side: any response may be stored and reused by caches along the way, if its headers allow it.

- **Private caches**: the user's browser (or app HTTP client). Store anything allowed, for one user.
- **Shared caches**: reverse proxies, CDNs, corporate proxies. Serve **many users** from one stored copy: a huge win (the request never reaches your server) and a huge **risk** if you let a personalized response be stored there.

You control both with response headers. Day 3 introduced the vocabulary; today you apply it. I verified the behaviors below against Express 5 with raw `node:http` requests (not `fetch`, because Node's `fetch` adds `Cache-Control: no-cache` to conditional requests, which makes servers answer `200`: use `curl` or `http` to test caching).

### Freshness: how long may it be reused without asking?

```text
Cache-Control: max-age=300                       fresh for 300 s for ANY cache
Cache-Control: max-age=0, s-maxage=600           browsers: ask every time; shared caches: reuse for 600 s
```

While a stored response is **fresh**, caches serve it with **no request to you at all**. When it becomes **stale**, they must **revalidate**: send a conditional request, and reuse the copy if you answer `304`.

If a response has **no explicit freshness** information but has `Last-Modified`, caches may apply **heuristic freshness** (typically 10% of the time since the last modification): a page last changed a year ago may be served without checking for over a month. **Always send an explicit `Cache-Control`**; do not leave it to heuristics.

### Cache-Control directives

| Directive | Meaning |
| --------- | ------- |
| `max-age=N` | Fresh for N seconds (all caches) |
| `s-maxage=N` | Overrides `max-age` for **shared** caches only |
| `public` | Any cache may store it, even if the request carried `Authorization` |
| `private` | Only the user's own (browser) cache may store it; shared caches must not |
| `no-cache` | May be stored, but **must be revalidated before every reuse** (not "do not cache") |
| `no-store` | Must not be stored anywhere (sensitive data) |
| `must-revalidate` | Once stale, must not be served without revalidation (not even if the origin is unreachable) |
| `immutable` | The content will never change during `max-age`: do not revalidate even on reload (for content-hashed files) |
| `stale-while-revalidate=N` | A stale copy may be served for N more seconds **while** a revalidation runs in the background |
| `stale-if-error=N` | A stale copy may be served for N seconds if the origin fails |

Requests can carry `Cache-Control` too: a browser's "hard reload" sends `no-cache`/`max-age=0`, asking caches to revalidate. That is why `curl` shows `304` and a reload shows `200`.

### Validation: ETag and Last-Modified

A **validator** identifies a version of the resource so a cache can ask "is my copy still current?" cheaply.

- **`ETag`** (entity tag): an opaque version id. The cache sends `If-None-Match: "v7"`. Server compares and answers `304 Not Modified` (no body) or `200`.
- **`Last-Modified`**: a timestamp. The cache sends `If-Modified-Since: <date>`; `304` if not modified after it.

What I measured on Express 5 (all conditional requests sent with `node:http`):

| Request | Result |
| ------- | ------ |
| `If-Modified-Since` equal to `Last-Modified` | `304` (no body) |
| `If-Modified-Since` **later** than `Last-Modified` | `304` |
| `If-Modified-Since` **earlier** than `Last-Modified` | `200` |
| `If-None-Match` equal to the ETag | `304` |
| `If-None-Match: W/"v7"` against a strong ETag `"v7"` | `304` (weak comparison) |
| `If-None-Match: *` | `304` for an existing resource |
| `If-None-Match` **differs** (and `If-Modified-Since` matches) | **`200`**: when `If-None-Match` is present it takes precedence and `If-Modified-Since` is ignored |
| `HEAD` | same headers (including `ETag`), no body |

Express computes a weak ETag from the body (`res.json`/`res.send`) and implements the comparison through `req.fresh`. **A `304` saves bandwidth, not work**: by default Express still builds the whole response and *then* decides to discard it. To save the work too, check the validator **before** loading or serializing:

```ts
const etag = strongEtag(version);                     // you know the version cheaply (a column, a cached value)
res.set('ETag', etag);
if (req.fresh) { res.status(304).end(); return; }      // req.fresh compares If-None-Match / If-Modified-Since with the response headers set so far
// ...only now load the body, serialize and send
```

`req.fresh` evaluates the request's conditional headers against the `ETag` and `Last-Modified` you have already set on `res`, so it works before the body exists.

### `Vary`: what else the response depends on

A cache identifies a stored response by its **URL plus the values of the request headers named in `Vary`**. If a response varies by `Accept-Encoding` (gzip vs br vs identity), by `Accept-Language`, or by `Accept` (JSON vs CSV), you must say so, or a cache will hand a gzipped body to a client that cannot decode it, or the CSV to someone who asked for JSON.

```text
Vary: Accept-Encoding            (added automatically by `compression`)
Vary: Accept-Language            (res.vary('Accept-Language'))
Vary: Origin                     (added by `cors` when the allowed origin depends on the request: Day 27)
```

Cautions: `Vary: Cookie` or `Vary: Authorization` makes shared caches keep a separate copy per user: effectively no sharing (and the response should be `private` anyway). `Vary: *` means "never reuse". Each distinct header value creates another cache entry, so varying on a high-cardinality header (`User-Agent`) destroys the hit rate.

### Policies by kind of response

| Response | Policy | Why |
| -------- | ------ | --- |
| Content-hashed static files (`app.4f3a9c.js`, images with a version in the name) | `public, max-age=31536000, immutable` | The URL changes when the content does: cache for a year, never revalidate |
| Static files **without** a hash in the name | `public, max-age=300` + `ETag` | Short freshness; revalidate cheaply afterwards |
| Per-user API data (orders, profile) | `private, no-cache` (revalidate each time) or `private, max-age=0, must-revalidate` + a cheap `ETag` | Never in a shared cache; `304` makes revalidation cheap |
| Public, slowly changing lists/lookups | `public, max-age=60, stale-while-revalidate=300` | Shared caches absorb most traffic; users get instant answers while it refreshes |
| Sensitive data (tokens, personal data, one-time results) | `no-store` | Must not be written to disk anywhere |
| Responses with `Set-Cookie` (sessions) | `private` / `no-store` | A shared cache must never store another user's session |
| Errors (`4xx`/`5xx`) | `no-store` (or very short) | Do not pin a transient failure; note `404`s may be cached by heuristics |
| Permanent redirects (`301`, `308`) | Cached **indefinitely** by browsers unless told otherwise | Test redirects with `302`/`307` first: a wrong `301` is hard to take back |
| Health checks, metrics | `no-store` | They must reflect the present |

A shared cache will normally **not** store a response to a request that carried `Authorization` unless the response says `public`, `s-maxage` or `must-revalidate`; do not rely on that: mark authenticated responses `private` explicitly.

### What an API gains

For an API served to browsers and apps, the cheapest big win is **`ETag` + `Cache-Control: private, max-age=0, must-revalidate`** (or `no-cache`) on read endpoints: clients revalidate and receive `304` with no body when nothing changed, and your server can answer from a version number without touching the heavy path. Public data fronted by a CDN can add `s-maxage` and `stale-while-revalidate`, and be purged on writes (Day 102).

### Express 5 settings and helpers

- `app.set('etag', 'weak' | 'strong' | false | fn)`: the automatic ETag (default weak). Turn it off for endpoints where you set your own.
- `res.set('ETag', …)`, `res.set('Last-Modified', date.toUTCString())`, `res.vary(field)`, `req.fresh`/`req.stale`.
- `express.static(root, { maxAge, immutable, etag, lastModified })` and `res.sendFile` set validators from the file system (`Last-Modified` from `mtime`, an ETag from size and mtime), handle conditional requests and **Range**.

## Code

`src/lib/cache-policy.ts`: named policies so the choice is visible and consistent:

```ts
import type { Request, RequestHandler, Response } from 'express';

export const POLICIES = {
  noStore: 'no-store',
  revalidate: 'private, max-age=0, must-revalidate',                       // per-user or auth-protected data with an ETag
  publicShort: 'public, max-age=60, stale-while-revalidate=300',          // public, slowly changing
  staticAsset: 'public, max-age=300',
  immutable: 'public, max-age=31536000, immutable',
} as const;
export type PolicyName = keyof typeof POLICIES;

export const cachePolicy = (name: PolicyName): RequestHandler => (_req, res, next) => {
  res.set('Cache-Control', POLICIES[name]);
  next();
};

/** Set the validators, and answer 304 immediately when the client's copy is current. Returns true if it responded. */
export function notModified(req: Request, res: Response, validators: { etag?: string; lastModified?: Date }): boolean {
  if (validators.etag) res.set('ETag', validators.etag);
  if (validators.lastModified) res.set('Last-Modified', validators.lastModified.toUTCString());
  if (req.fresh) {
    res.status(304).end();
    return true;
  }
  return false;
}
```

Using it in the products controller, before any heavy work:

```ts
router.get('/:id', cachePolicy('revalidate'), async (req, res) => {
  const { id } = parse(idParamsSchema, req.params);
  const { product, cache } = await service.get(id);                    // cache-aside from Day 51: cheap
  res.vary('Accept');
  if (notModified(req, res, { etag: strongEtag(product.version), lastModified: new Date(product.updatedAt) })) return;
  res.set('X-Cache', cache).json(product);
});

router.get('/', cachePolicy('publicShort'), listProducts);              // an automatic weak ETag also applies
```

Test with `curl`, which does not add cache headers by itself:

```bash
curl -si localhost:3000/v1/products/1 | grep -i -E '^(HTTP|etag|last-modified|cache-control|vary)'
ETAG=$(curl -si localhost:3000/v1/products/1 | grep -i '^etag:' | cut -d' ' -f2 | tr -d '\r')
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $ETAG" localhost:3000/v1/products/1          # 304
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $ETAG" -H 'Cache-Control: no-cache' localhost:3000/v1/products/1   # 200: a hard reload bypasses it
```

## Build (20 min)

**Goal:** give every Stockroom read endpoint a deliberate caching policy, with `304`s that skip the work.

**Steps**

1. Add `src/lib/cache-policy.ts` (above). Decide a policy for each endpoint and write the table into `docs/http-caching.md`: `GET /v1/products/:id` (`revalidate` + strong ETag from `version` + `Last-Modified` from `updatedAt`), `GET /v1/products` (`publicShort` for now, since there is no auth yet; note it must become `private` once Week 9 adds authorization), `GET /v1/orders*` (`revalidate`, always `private`), `GET /v1/reports/*.csv` (`private, no-store`), `/health*` and `/metrics` (`no-store`), `GET /openapi.yaml` (`public, max-age=300` with `Last-Modified` from the file's mtime), static `/docs` (`staticAsset`), every `4xx`/`5xx` error response (`no-store`, set by the error handler).
2. Implement `notModified` and use it for `GET /v1/products/:id` **before** serializing; make sure a `304` does not touch the database when the product is in the Redis cache (verify with the query counter).
3. Add `Vary: Accept` handling: if you serve `GET /v1/products/:id` as JSON and `text/csv` (Day 18), the `Accept` header chooses it; `Vary: Accept` must be present on both.
4. Prove each behavior with `scripts/http-cache-check.mjs`, written with `node:http` (not `fetch`): the `304` for matching `If-None-Match`, `If-Modified-Since` earlier/same/later dates, precedence of `If-None-Match`, weak comparison, `*`, `HEAD`, `Cache-Control` per endpoint, `Vary`, and that error responses have `no-store`. Include a test that shows what `fetch` does (a conditional request returning `200`) and a comment explaining why.
5. Reproduce the **heuristic-caching trap**: temporarily serve a route with `Last-Modified` and **no** `Cache-Control`; in the browser (DevTools network panel) or with a caching proxy, note the heuristic freshness behavior and write down the fix. (No browser? Read the freshness calculation in RFC 9111 §4.2.2 and describe it with numbers.)
6. Add `immutable` caching for a fingerprinted asset: create `public/app.<hash>.css` with a hash of its content in the file name, serve it with `immutable`, and show that changing the content produces a new URL.
7. Write in `notes/day-052.md` what would go wrong if `GET /v1/orders` were marked `public` behind a CDN, and what one extra header would let the CDN cache lists per user safely (and why you still would not).

**Acceptance criteria**

```bash
node scripts/http-cache-check.mjs                                              # all checks pass
curl -si localhost:3000/v1/products/1 | grep -i -E '^(cache-control|etag|last-modified|vary)'     # revalidate policy, strong ETag, Last-Modified, Vary: Accept
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $ETAG" localhost:3000/v1/products/1                              # 304
curl -s -o /dev/null -w '%{http_code}\n' -H "If-Modified-Since: $(date -u -d '+1 day' '+%a, %d %b %Y %H:%M:%S GMT')" localhost:3000/v1/products/1   # 304
curl -si localhost:3000/v1/products/999999 | grep -i '^cache-control'          # no-store
curl -si localhost:3000/health/live | grep -i '^cache-control'                  # no-store
curl -si localhost:3000/openapi.yaml | grep -i -E '^(cache-control|last-modified)'
# a 304 for a cached product runs 0 database queries (query counter unchanged)
```

<details>
<summary>Solution</summary>

`scripts/http-cache-check.mjs`:

```js
import http from 'node:http';

const base = new URL(process.env.BASE_URL ?? 'http://localhost:3000');
const get = (path, headers = {}, method = 'GET') => new Promise((resolve, reject) => {
  const req = http.request({ host: base.hostname, port: base.port, path, method, headers }, (res) => {
    let body = ''; res.on('data', (d) => (body += d)); res.on('end', () => resolve({ status: res.statusCode, headers: res.headers, body }));
  });
  req.on('error', reject); req.end();
});

const results = [];
const check = async (name, fn) => { try { const r = await fn(); results.push([r !== false, name]); } catch (e) { results.push([false, `${name}: ${e.message}`]); } };
const eq = (a, b, w) => { if (a !== b) throw new Error(`${w}: expected ${b}, got ${a}`); };

const first = await get('/v1/products/1');
const etag = first.headers.etag;
const lastModified = first.headers['last-modified'];

await check('validators and policy on a product', () => {
  eq(/^"\d+"$/.test(etag), true, 'strong etag'); eq(Boolean(lastModified), true, 'last-modified');
  eq(/must-revalidate/.test(first.headers['cache-control']), true, 'revalidate policy'); eq(/Accept/i.test(first.headers.vary ?? ''), true, 'Vary: Accept');
});
await check('If-None-Match equal -> 304 without body', async () => { const r = await get('/v1/products/1', { 'If-None-Match': etag }); eq(r.status, 304, 'status'); eq(r.body.length, 0, 'body'); });
await check('weak comparison: W/"x" matches strong "x"', async () => eq((await get('/v1/products/1', { 'If-None-Match': `W/${etag}` })).status, 304, 'status'));
await check('If-None-Match: * -> 304', async () => eq((await get('/v1/products/1', { 'If-None-Match': '*' })).status, 304, 'status'));
await check('If-Modified-Since same -> 304, earlier -> 200', async () => {
  eq((await get('/v1/products/1', { 'If-Modified-Since': lastModified })).status, 304, 'same');
  eq((await get('/v1/products/1', { 'If-Modified-Since': new Date(0).toUTCString() })).status, 200, 'earlier');
});
await check('If-None-Match takes precedence over If-Modified-Since', async () =>
  eq((await get('/v1/products/1', { 'If-None-Match': '"nope"', 'If-Modified-Since': lastModified })).status, 200, 'status'));
await check('a request Cache-Control: no-cache does not change the server answer for a plain request', async () => eq((await get('/v1/products/1', { 'Cache-Control': 'no-cache' })).status, 200, 'status'));
await check('HEAD has headers and no body', async () => { const r = await get('/v1/products/1', {}, 'HEAD'); eq(r.status, 200, 'status'); eq(r.body.length, 0, 'body'); eq(Boolean(r.headers.etag), true, 'etag'); });
await check('errors are no-store', async () => eq(/no-store/.test((await get('/v1/products/999999')).headers['cache-control'] ?? ''), true, 'cache-control'));
await check('health is no-store', async () => eq(/no-store/.test((await get('/health/live')).headers['cache-control'] ?? ''), true, 'cache-control'));
await check('fetch() turns a conditional request into a full response (why we test with node:http)', async () => {
  const r = await fetch(`${base.origin}/v1/products/1`, { headers: { 'If-None-Match': etag } });
  await r.arrayBuffer();
  console.log(`   (fetch answered ${r.status}; node:http answered 304)`);
});

for (const [ok, name] of results) console.log(`${ok ? 'PASS' : 'FAIL'}  ${name}`);
const failed = results.filter(([ok]) => !ok).length;
console.log(`\n${results.length - failed}/${results.length} checks passed`);
process.exit(failed === 0 ? 0 : 1);
```

The error handler sets `Cache-Control: no-store` on every error response (add `res.set('Cache-Control', 'no-store')` before `res.status(status).json(...)`). The `notFound` and `ROUTE_NOT_FOUND` responses go through it too.

Heuristic freshness, with numbers: a response with `Last-Modified: 1 Jan` and no `Cache-Control`, fetched on 1 Dec, is 11 months old; with the common heuristic of 10% of the age, a cache may reuse it without asking for about 33 days. If the content actually changes every day, users see weeks-old data and no `304` ever happens. The fix is one explicit header: `Cache-Control: no-cache` (or `max-age=0, must-revalidate`) for "always revalidate", or an explicit `max-age`.

Fingerprinting asset names: `const hash = createHash('sha256').update(content).digest('hex').slice(0, 8); fs.writeFileSync(`public/app.${hash}.css`, content);` and serve `public/` with `express.static('public', { maxAge: '1y', immutable: true })`: because the URL changes when the content changes, a year-long `immutable` lifetime is safe.

Note for the notes file: `public` on `/orders` behind a CDN would let the CDN serve one customer's list to the next customer who requests the same URL; `Vary: Authorization` would make the CDN keep a copy per token (correct but useless sharing, and the data is still stored outside your control): the right answer is `private`.

</details>

## Pitfalls

- **No explicit `Cache-Control`**: heuristic freshness serves stale data for days.
- **`public` on personalized or authenticated responses**: a CDN serves one user's data to another.
- **`no-cache` misread as "do not cache"**: it means "revalidate". Use `no-store` to forbid storage.
- **Caching errors and redirects accidentally**: a `301` or a `404` stays in browsers.
- **Missing `Vary`**: wrong encoding or representation served to a different client.
- **`Vary: Cookie`/`Authorization`/`User-Agent`**: destroys shared-cache hit rates.
- **Computing the ETag from the full body after doing all the work**: you save bandwidth only; check validators first.
- **ETag that changes on every response** (a timestamp or random field inside the body): `304` never happens.
- **Weak ETag with `If-Match`**: never matches (Day 34).
- **Testing caches with `fetch` or the browser's hard reload**: they send `no-cache`; test with `curl` or `http`.
- **`max-age` on mutable data with no way to purge**: staleness you cannot fix before the TTL.
- **Forgetting that `Set-Cookie` responses must not be shared**.
- **Long `immutable` caching of non-fingerprinted URLs.**

## Interview corner

**1. [J] What is the difference between `no-cache` and `no-store`?**
`no-store` forbids storing the response anywhere. `no-cache` allows storing it but requires revalidating with the server before every reuse, typically with an ETag, so a `304` can avoid re-sending the body.
*Follow-up: how would you mark a response containing personal data?* `Cache-Control: private, no-store` (and no shared-cache storage).

**2. [J] How does an ETag work?**
The server returns an identifier of the representation's version in `ETag`. The client later sends `If-None-Match` with it; if it still matches the server answers `304 Not Modified` with no body and the client reuses its copy.
*Follow-up: ETag or Last-Modified?* ETags can express any version change and aren't limited to one-second resolution; `Last-Modified` is simple when you have a timestamp. Send both if you can, and know `If-None-Match` takes precedence.

**3. [M] What is `Vary` for and what are the risks?**
It lists request headers that influence the response, so caches key their stored copies on the URL plus those header values. It is needed for `Accept-Encoding`, `Accept-Language`, `Accept`. Risks: forgetting it causes wrong content to be served; varying on high-cardinality headers (`Cookie`, `User-Agent`) fragments the cache until it is useless.
*Follow-up: who adds `Vary: Accept-Encoding`?* The compression middleware.

**4. [M] How do you make a `304` actually cheap?**
Validate before doing the work: know the version cheaply (a version column, a cached entry), set `ETag`/`Last-Modified`, and return `304` when the request is fresh, before loading or serializing the body. With Express's automatic ETag the body is built first and discarded, saving only bandwidth.
*Follow-up: what if there is no cheap version?* Then the `304` still saves bandwidth but not compute; consider adding a version or `updated_at` to make revalidation cheap.

**5. [M] Describe a caching policy for an authenticated JSON API behind a CDN.**
Responses depending on the user are `private` (and often `no-cache`/`must-revalidate` with ETags), so the CDN never stores them and browsers revalidate cheaply. Public, shared data (catalog, lookups) can be `public` with `s-maxage` and `stale-while-revalidate`, purged or revalidated on change. Never vary on `Authorization` to "share" private data. Errors and anything with `Set-Cookie` are `no-store`. Static assets are fingerprinted and `immutable`.
*Follow-up: how do you invalidate a CDN entry on a write?* Purge by URL or surrogate key on write (Day 102), or use short `s-maxage` with `stale-while-revalidate`.

**6. [S] A bug report says users see a previous user's data after login on shared Wi-Fi. What might cause it and how do you fix it?**
A shared cache (proxy or CDN) stored a personalized response, because it lacked `Cache-Control: private`/`no-store` or because a `Vary` was missing or the authentication was only a cookie not included in the cache key. Fix: mark authenticated responses `private, no-store` (or `private` with revalidation), never `public`; `Set-Cookie` responses are never shared; check CDN configuration for rules that cache regardless of origin headers or ignore cookies; add a test that asserts these headers on every authenticated route.
*Follow-up: how do you prevent the class of bug?* A default of `Cache-Control: no-store` for the whole API, relaxed deliberately per endpoint through a named policy, plus an automated check of response headers.

**7. [S] How do `stale-while-revalidate` and `stale-if-error` change availability?**
`stale-while-revalidate=N` serves a stale copy instantly while a revalidation runs in the background, hiding origin latency and smoothing load. `stale-if-error=N` lets caches serve a stale copy when the origin errors or is unreachable, turning an origin outage into stale data for a while. They trade freshness for latency and availability, and are suitable for public, non-critical data; not for stock levels at checkout.
*Follow-up: what support do they need?* A cache (CDN or proxy) that implements them; browsers support `stale-while-revalidate` partially, so verify per client.

## In a real codebase

This service takes almost no HTTP caching decisions: apart from `Cache-Control: no-store` on the ops-only diagnostics routes (set in [src/middlewares/diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts), the right policy for sensitive output), [src/app.ts](../../../../src/app.ts) mounts only `cors`, the logger, `express.json()` and the routers, so every other `res.json({ data })` gets Express's **automatic weak ETag** and nothing else. That has two consequences you can now predict. First, clients get working `304` revalidation for free but each request still runs the full computation (Express builds the response, then discards it): the saving is bandwidth. For the heavy analytics endpoints the real saving comes one layer lower, from the in-process cache keyed by data version (Day 51's versioned-key pattern), so the work is skipped *before* serialization regardless of HTTP headers. Second, with no explicit `Cache-Control`, a browser or intermediary falls back to **heuristic** behavior for responses that also carry `Last-Modified` (this service sends none, so a response with only a weak ETag is revalidated, not reused). If these endpoints were served through a shared cache, the right additions would be `Cache-Control: private, max-age=0, must-revalidate` for the gateway-authenticated routes (they depend on the `X-USER-INFO` identity) and a version-derived `ETag` (for example from the data version used by `analytics-cache.ts`) so a `304` can be returned before computing anything: exactly the `notModified()` helper of today. The CSV exports set `Content-Type` and `Content-Disposition` but no cache policy; `no-store` or `private` would be the safe default for downloads.

## Further reading

- RFC 9111, HTTP Caching: https://www.rfc-editor.org/rfc/rfc9111
- MDN, `Cache-Control`: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control
- web.dev, "Prevent unnecessary network requests with the HTTP Cache": https://web.dev/articles/http-cache
