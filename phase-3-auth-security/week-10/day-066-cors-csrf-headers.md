# Day 66: CORS and CSRF from the server's side, and security headers with helmet

**Day 66 · Phase 3: Authentication and security · Week 10 · Level: Mid**

## Goal

By the end of today you can:

- explain what the **same-origin policy** protects, what **CORS** relaxes, and, above all, what CORS does **not** do (it does not stop a request from reaching your server);
- configure an Express 5 service with an explicit CORS allowlist, handle preflight requests, and avoid the four classic CORS mistakes;
- explain **CSRF**, say exactly when an API needs protection and when it does not, and implement a layered defense (`SameSite`, Fetch Metadata, `Origin` check, token) on cookie-session routes;
- set security headers with `helmet`, tuned for a JSON API.

## Recall (10 min)

1. (Day 58) Which cookie attributes make a session cookie unreadable by page scripts, send-only-over-HTTPS, and limit sending on cross-site requests?
2. (Day 52) A response differs by the request's `Origin` header. Which response header tells shared caches about that, and what goes wrong without it?
3. (Day 27) Why does the order of `cors()` relative to your routes and error handler matter?

<details>
<summary>Answers</summary>

1. `HttpOnly`, `Secure`, and `SameSite` (`Lax` or `Strict`).
2. `Vary: Origin`. Without it a cache can store the response for one origin (with its `Access-Control-Allow-Origin`) and serve it to another, which then fails or, worse, leaks.
3. Middleware runs in registration order. If `cors()` is after the routes, responses have no CORS headers; if the auth middleware runs before it, a preflight (which carries no credentials) is answered `401` and the browser blocks the real request; error responses also need the CORS headers, so `cors()` must come before the routes and the error handler.

</details>

## Concept (25 min)

> Everything measured below was run in Express 5.3 scratch applications with `cors` 2.8.6, `helmet` 9.0.0 and `express-session`. A browser was **not** used: I sent the exact headers a browser would send (`Origin`, `Sec-Fetch-Site`, preflight headers) and read the responses. Browser-side behaviour (what is blocked, how `SameSite` is applied) is described from the specifications.

### The same-origin policy and what CORS is

An **origin** is the triple *scheme + host + port*. `https://app.stockroom.test` and `https://api.stockroom.test` are different origins (different host); `http://` versus `https://` differ; `:8443` differs. The **same-origin policy (SOP)** is a *browser* rule: a page from origin A may send requests to origin B, but a script on A may **not read the response** from B.

**CORS (Cross-Origin Resource Sharing)** is how server B tells the browser "origin A may read my responses". It is a way to *relax* the SOP, not to tighten anything. Three consequences follow, and interviewers like all of them:

1. **CORS is enforced by the browser only.** `curl`, scripts and other servers ignore it. It is not authentication and not a firewall.
2. **The request still reaches your server** (with exceptions for preflighted requests). I sent a `GET` with `Origin: https://evil.test` to a server with an allowlist: the status was `200` and the handler ran; the only difference was that the response had **no** `Access-Control-Allow-Origin`, so the browser would refuse to hand it to the evil page. A state-changing "simple" request (a form `POST`) is executed even when the page cannot read the answer. That is why CSRF (below) is a separate problem.
3. **CORS protects readers, not data.** Its job is to stop a hostile page from *reading* an authenticated response using the visitor's ambient credentials.

### Simple requests, preflight, credentials

A **simple** request (`GET`/`HEAD`/`POST` with only safe headers and a content type of `text/plain`, `application/x-www-form-urlencoded` or `multipart/form-data`) is sent immediately. Anything else (a `PATCH`, a `DELETE`, `Content-Type: application/json`, an `Authorization` header, any custom header) triggers a **preflight**: the browser first sends `OPTIONS` with `Origin`, `Access-Control-Request-Method` and `Access-Control-Request-Headers`, and sends the real request only if the answer allows it.

I measured the `cors` package configured with an allowlist, `credentials: true`, explicit methods and headers, and `maxAge: 600`:

| Request | Status | Relevant response headers |
| --- | --- | --- |
| `GET` with the allowed origin | 200 | `Access-Control-Allow-Origin: https://app.stockroom.test`, `Access-Control-Allow-Credentials: true`, `Vary: Origin` |
| `GET` with `Origin: https://evil.test` | 200 | **no** `Access-Control-Allow-Origin` |
| `GET` with no `Origin` (curl, server-to-server) | 200 | no allow-origin (`Vary: Origin` present) |
| preflight, allowed origin, asks `PATCH` + `content-type,x-evil` | 204 | allow-origin echoed, `Allow-Methods: GET,POST,PATCH,DELETE`, `Allow-Headers: content-type,authorization` (so `x-evil` is not allowed), `Max-Age: 600` |
| preflight, evil origin | 200 | no allow-origin |

Rules the browser applies, which you must respect on the server:

- `Access-Control-Allow-Origin` is **one** origin or `*`; it cannot be a list. To support several origins, compare the request's `Origin` with an allowlist and echo the match, and add `Vary: Origin`.
- With credentials (cookies, client certificates, `Authorization` set by the browser's credential mode), `*` is **not allowed** for origin, methods or headers; the origin must be explicit and `Access-Control-Allow-Credentials: true` present.
- `Access-Control-Max-Age` lets the browser cache the preflight; without it browsers use a short default (the Fetch standard's default is 5 seconds), so each non-simple call may cost an extra round trip.
- Responses that JavaScript needs to read beyond the basic headers must list them in `Access-Control-Expose-Headers` (for example `X-Request-Id`, `Retry-After`).

> Verify: the default preflight cache time (5 s in the Fetch standard) and the cap browsers apply to `Access-Control-Max-Age` (Chromium 2 h, Firefox 24 h, in older documentation).

### The four classic CORS mistakes (measured where possible)

| Mistake | Why it is bad | Measured |
| --- | --- | --- |
| `app.use(cors())` with no options | sends `Access-Control-Allow-Origin: *` to everyone; harmless for truly public data, wrong for anything behind cookies or user-specific responses | `acao: *` for `Origin: https://evil.test` |
| **Reflecting the origin** (`origin: true`) with `credentials: true` | every site can read authenticated responses; this is the worst configuration | `acao: https://evil.test` and `acac: true` |
| Weak allowlist matching: `origin.endsWith('stockroom.test')`, `includes`, a loose regex | `https://evilstockroom.test` or `https://stockroom.test.evil.test` pass | (logic: `'https://evilstockroom.test'.endsWith('stockroom.test')` is true) |
| Allowing `Origin: null` | `null` is sent by sandboxed iframes, `file://` pages and some redirects, so an attacker can produce it | the checker below tests it |

Match **exactly** against a `Set` of full origins (scheme, host, port). If subdomains must be allowed, parse the origin with `new URL()` and compare the host to a fixed list or a suffix with a leading dot (`.stockroom.test`), and require `https:`.

### CSRF: when it applies

**CSRF (Cross-Site Request Forgery)** abuses *ambient credentials*: credentials the browser attaches on its own. While you are logged in to `stockroom.test` (cookie), a page on `evil.test` submits a hidden form to `https://stockroom.test/v1/orders`. The browser attaches your cookie; the server cannot tell your click from the form's. The attacker never sees the response (SOP) and does not need to: the side effect is the attack.

```text
Needs CSRF protection                          Does not
cookie sessions (Day 58)                       Authorization: Bearer … set by your own JavaScript
HTTP Basic / client certificates               API keys in a header (machine callers)
gateway identity from a cookie                 any credential the page must add explicitly
```

A bearer token that JavaScript attaches to each request is not sent by the browser on its own, so a forged form carries no credential and fails with `401`. (Such tokens have a different danger: XSS can steal them from JavaScript storage; a cookie with `HttpOnly` cannot be read by script, but it needs CSRF defense. Choosing between them is a trade-off, Day 59.) Apply CSRF defenses to **every state-changing route that accepts cookie authentication**, including login and logout (login CSRF forces a victim into the attacker's account).

**Defenses, in layers** (use several; browsers differ):

1. **`SameSite=Lax` (or `Strict`) on the session cookie.** The browser does not send the cookie on cross-site `POST`, `PATCH`, `DELETE` or subresource requests. `Lax` still sends it on top-level `GET` navigations, so **`GET` must never change state**. `SameSite` is "same *site*" (the registrable domain, `stockroom.test`), so a hostile sibling subdomain is not stopped by it.
2. **Fetch Metadata.** Modern browsers send `Sec-Fetch-Site: same-origin | same-site | cross-site | none` on every request and scripts cannot forge it. The server rejects state-changing requests whose value is not `same-origin` (or `none`, for direct navigation).
3. **`Origin` header check.** Browsers send `Origin` on `POST` and other unsafe cross-origin requests; compare it with your allowlist. It also covers browsers without Fetch Metadata.
4. **A token** the page must send in a header (`X-CSRF-Token`): the synchronizer pattern (a random value stored in the session and compared in constant time) or a signed double-submit cookie. A forged form cannot read the token (SOP), so it cannot add it. Custom headers also force a preflight, which a hostile origin fails.
5. **Re-authentication or step-up** for the most sensitive actions (change e-mail, change password, payment).

I implemented layers 2 to 4 on a session login in a scratch app (the cookie was `HttpOnly; SameSite=Lax`) and sent these requests with the headers a browser would add:

| Request | Result |
| --- | --- |
| same-origin `fetch` with the token (`Sec-Fetch-Site: same-origin`, allowed `Origin`) | `200` |
| form POST from `evil.test`, cookie but no token (`Sec-Fetch-Site: cross-site`) | `403` (`sec-fetch-site=cross-site`) |
| the same with a guessed token | `403` |
| older browser (no Fetch Metadata), `Origin: https://evil.test`, **correct** token | `403` (`origin=…`), so a leaked token alone is not enough |
| no `Origin`, no Fetch Metadata, no token (curl with a stolen cookie) | `403` (`token`) |
| no `Origin`, correct token (a script that holds the token) | `200` |
| `Sec-Fetch-Site: same-site` from a sibling subdomain, correct token | `403` (stricter than `SameSite`) |
| request with **no session** (bearer-token API) | passes through; nothing to forge |

Where does the token come from? The login response returns it (and `GET /auth/session/csrf` returns it again after a page reload); the single-page app keeps it in memory and sends it in a header. Do not put it in a cookie that you then compare with itself unless it is signed, and never expose it in URLs.

### Security headers and `helmet`

`helmet` is a collection of small middlewares that set response headers. Its defaults, measured with `helmet` 9.0.0:

| Header | Default value | What it does |
| --- | --- | --- |
| `Content-Security-Policy` | `default-src 'self'; base-uri 'self'; font-src 'self' https: data:; form-action 'self'; frame-ancestors 'self'; img-src 'self' data:; object-src 'none'; script-src 'self'; script-src-attr 'none'; style-src 'self' https: 'unsafe-inline'; upgrade-insecure-requests` | limits what a *page* may load and run; mostly relevant for HTML |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | tells browsers to use HTTPS only (ignored over plain HTTP) |
| `X-Content-Type-Options` | `nosniff` | stops MIME sniffing (a JSON response cannot be run as a script) |
| `X-Frame-Options` | `SAMEORIGIN` | blocks framing by other sites (clickjacking) |
| `Referrer-Policy` | `no-referrer` | does not leak URLs |
| `Cross-Origin-Opener-Policy` / `Cross-Origin-Resource-Policy` | `same-origin` / `same-origin` | isolates the browsing context and blocks other sites from embedding responses |
| `X-XSS-Protection` | `0` | disables the old, buggy browser filter on purpose |
| `Origin-Agent-Cluster`, `X-DNS-Prefetch-Control`, `X-Download-Options`, `X-Permitted-Cross-Domain-Policies` | `?1`, `off`, `noopen`, `none` | minor hardening |
| `X-Powered-By` | removed | no framework fingerprint |

A JSON API has no pages, so tune it: a response that should never be rendered or embedded gets the strictest CSP, and `Cross-Origin-Resource-Policy` must be relaxed to `same-site` or `cross-origin` if browsers on other origins fetch your resources with CORS (CORP applies to `no-cors` embedding, but be deliberate).

```ts
app.use(helmet({
  contentSecurityPolicy: { directives: { defaultSrc: ["'none'"], frameAncestors: ["'none'"] } },
  crossOriginResourcePolicy: { policy: 'same-site' },
  hsts: { maxAge: 15_552_000, includeSubDomains: true },    // 180 days; add preload only after reading the HSTS preload rules
}));
```

I measured this output: `Content-Security-Policy: default-src 'none';base-uri 'self';font-src 'self' https: data:;…;frame-ancestors 'none';…`, `Cross-Origin-Resource-Policy: same-site`, `Strict-Transport-Security: max-age=15552000; includeSubDomains`. Note that giving `directives` **merges with helmet's defaults** rather than replacing them (the other default directives were still present); that is fine for an API. Helmet does not set `Cache-Control`: responses that carry tokens or personal data should send `Cache-Control: no-store` yourself (Day 52).

HSTS deserves care: once a browser has seen it, it refuses plain HTTP for that host for `max-age`, including subdomains with `includeSubDomains`. Roll it out with a short max-age first. Usually TLS terminates at a proxy or gateway, which can also set HSTS; make sure it is set once and where the browser can see it.

### Related: open redirects and clickjacking

An **open redirect** (`/login?next=https://evil.test`) sends users to an attacker site that looks like yours. Allow only relative paths or a fixed allowlist of destinations and validate with `new URL(next, base).origin === base.origin`. **Clickjacking** (your page framed invisibly) is stopped by `frame-ancestors` / `X-Frame-Options`; for an API it is mostly irrelevant, for an admin UI it is not.

## Code (20 min)

### CORS with an exact allowlist

```ts
// src/middlewares/cors.ts
import cors from 'cors';

const allowed = new Set(config.CORS_ORIGINS);                       // e.g. ['https://app.stockroom.test'] from env, validated as URLs at startup

export const corsMiddleware = cors({
  origin(origin, callback) {
    if (!origin) return callback(null, false);                       // no Origin: not a browser CORS request; no CORS headers needed
    callback(null, allowed.has(origin));                             // exact match; the package echoes the origin and sets Vary
  },
  credentials: true,                                                 // only if you use cookie sessions
  methods: ['GET', 'POST', 'PATCH', 'DELETE'],
  allowedHeaders: ['content-type', 'authorization', 'idempotency-key', 'x-csrf-token'],
  exposedHeaders: ['x-request-id', 'retry-after', 'ratelimit-remaining'],
  maxAge: 600,
});
```

Mount order in `src/app.ts`: `helmet()` first, then `corsMiddleware`, then request id and logging, body parsers, routes, 404, error handler. The `cors` package answers preflight `OPTIONS` itself (with `204`) before your auth middleware runs.

Config validation at startup (Day 33) should refuse unsafe values:

```ts
CORS_ORIGINS: z.string().transform((s) => s.split(',').map((x) => x.trim()).filter(Boolean))
  .pipe(z.array(z.string().url().refine((u) => new URL(u).origin === u, 'must be an origin without a path or trailing slash')).min(1))
  .refine((list) => config.NODE_ENV !== 'production' || list.every((u) => u.startsWith('https://')), 'https only in production'),
```

### CSRF middleware for the cookie-session routes

```ts
// src/middlewares/csrf.ts
import { randomBytes, timingSafeEqual } from 'node:crypto';

const SAFE = new Set(['GET', 'HEAD', 'OPTIONS']);
const equal = (a: unknown, b: unknown): boolean => {
  const x = Buffer.from(String(a ?? '')), y = Buffer.from(String(b ?? ''));
  return x.length > 0 && x.length === y.length && timingSafeEqual(x, y);
};

export const newCsrfToken = (): string => randomBytes(32).toString('base64url');

export const csrfProtection: RequestHandler = (req, _res, next) => {
  if (SAFE.has(req.method)) return next();
  const site = req.get('sec-fetch-site');
  const origin = req.get('origin');
  if (site && site !== 'same-origin' && site !== 'none') throw new CsrfError(`sec-fetch-site=${site}`);
  if (origin && !allowed.has(origin)) throw new CsrfError('origin');
  if (!equal(req.get('x-csrf-token'), req.session.csrf)) throw new CsrfError('token');
  next();
};
// CsrfError extends AppError: status 403, code CSRF_BLOCKED; log the reason, return a generic message.
```

```ts
router.post('/auth/session/login', loginLimiter, csrfLoginGuard /* Origin / Sec-Fetch-Site checks only */, async (req, res) => {
  // … verify password (Day 57), regenerate the session (Day 58) …
  req.session.csrf = newCsrfToken();
  res.json({ csrfToken: req.session.csrf });
});
router.get('/auth/session/csrf', requireSession, (req, res) => res.json({ csrfToken: req.session.csrf }));
router.use(csrfProtection);                          // every unsafe route below this line needs the token
router.post('/auth/session/logout', /* … */);
```

A login has no session yet, so it cannot carry a token; protect it with the `Origin` and `Sec-Fetch-Site` checks (login CSRF).

### The web-security checker

```js
// scripts/web-security-check.mjs. Usage: ALLOWED_ORIGIN=https://app.stockroom.test node scripts/web-security-check.mjs [baseUrl]
// Optional: CHECK_EMAIL / CHECK_PASSWORD enable the cookie-session CSRF checks.
const BASE = process.argv[2] ?? 'http://localhost:3000';
const GOOD = process.env.ALLOWED_ORIGIN ?? 'https://app.stockroom.test';
let failed = 0, warned = 0;
const ok = (name, cond, extra = '') => { console.log(`${cond ? 'ok  ' : 'FAIL'} ${name}${cond ? '' : '  -> ' + extra}`); if (!cond) failed++; };
const warn = (name, cond, extra = '') => { console.log(`${cond ? 'ok  ' : 'warn'} ${name}${cond ? '' : '  -> ' + extra}`); if (!cond) warned++; };

async function call(method, path, headers = {}, body) {
  const res = await fetch(BASE + path, { method, headers: { ...(body ? { 'content-type': 'application/json' } : {}), ...headers }, body: body && JSON.stringify(body), redirect: 'manual' });
  return { status: res.status, h: res.headers, text: await res.text() };
}
const acao = (r) => r.h.get('access-control-allow-origin');

// 1. CORS: only the allowlisted origin is echoed
const good = await call('GET', '/v1/products', { origin: GOOD });
ok('allowed origin is echoed exactly', acao(good) === GOOD, String(acao(good)));
ok('response varies on Origin', /origin/i.test(good.h.get('vary') ?? ''), String(good.h.get('vary')));
const hostile = ['https://evil.test', 'null', `${GOOD}.evil.test`, GOOD.replace('https://', 'https://evil'), GOOD.replace('https://', 'http://'), `${GOOD}:8443`];
for (const o of hostile) {
  const r = await call('GET', '/v1/products', { origin: o });
  ok(`Origin ${o} gets no Access-Control-Allow-Origin`, !acao(r), String(acao(r)));
}
const star = await call('GET', '/v1/products', { origin: 'https://evil.test' });
ok('never "*" together with credentials', !(acao(star) === '*' && star.h.get('access-control-allow-credentials') === 'true'));

// 2. Preflight
const pre = await call('OPTIONS', '/v1/products', { origin: GOOD, 'access-control-request-method': 'PATCH', 'access-control-request-headers': 'content-type,authorization' });
ok('preflight from allowed origin -> 2xx with the origin echoed', pre.status >= 200 && pre.status < 300 && acao(pre) === GOOD, `status ${pre.status}, acao ${acao(pre)}`);
ok('preflight lists explicit methods, not TRACE/CONNECT', !/trace|connect/i.test(pre.h.get('access-control-allow-methods') ?? ''), String(pre.h.get('access-control-allow-methods')));
warn('preflight is cacheable (Access-Control-Max-Age set)', Number(pre.h.get('access-control-max-age')) > 0, String(pre.h.get('access-control-max-age')));
const preEvil = await call('OPTIONS', '/v1/products', { origin: 'https://evil.test', 'access-control-request-method': 'DELETE' });
ok('preflight from a hostile origin gets no allow-origin', !acao(preEvil), String(acao(preEvil)));

// 3. Security headers on an API response
const h = good.h;
ok('X-Content-Type-Options: nosniff', h.get('x-content-type-options') === 'nosniff');
ok('no X-Powered-By', !h.has('x-powered-by'));
ok('framing is denied (CSP frame-ancestors or X-Frame-Options)', /frame-ancestors\s+('none'|'self')/.test(h.get('content-security-policy') ?? '') || /deny|sameorigin/i.test(h.get('x-frame-options') ?? ''));
ok('CSP default-src \'none\' on JSON responses', /default-src\s+'none'/.test(h.get('content-security-policy') ?? ''), String(h.get('content-security-policy')));
ok('Referrer-Policy is set', !!h.get('referrer-policy'));
warn('Strict-Transport-Security is set (expected behind HTTPS)', !!h.get('strict-transport-security'), BASE.startsWith('https') ? 'missing' : 'plain HTTP target, HSTS is ignored there');
const login = await call('POST', '/v1/auth/login', {}, { email: 'nobody@example.test', password: 'x' });
warn('auth responses carry Cache-Control: no-store', /no-store/.test(login.h.get('cache-control') ?? ''), String(login.h.get('cache-control')));

// 4. CSRF on cookie-session routes
if (process.env.CHECK_EMAIL) {
  const l = await fetch(BASE + '/v1/auth/session/login', { method: 'POST', headers: { 'content-type': 'application/json', origin: GOOD, 'sec-fetch-site': 'same-origin' }, body: JSON.stringify({ email: process.env.CHECK_EMAIL, password: process.env.CHECK_PASSWORD }) });
  const cookie = (l.headers.getSetCookie?.() ?? []).map((c) => c.split(';')[0]).join('; ');
  const token = (await l.json().catch(() => ({}))).csrfToken;
  ok('session login works and returns csrfToken', l.status === 200 && !!cookie && !!token, `status ${l.status}`);
  const sc = (l.headers.getSetCookie?.() ?? []).join(' | ');
  ok('session cookie is HttpOnly and SameSite=Lax or Strict', /httponly/i.test(sc) && /samesite=(lax|strict)/i.test(sc), sc.replace(/=[^;]+/, '=<id>'));
  const attempts = [
    ['cross-site POST, cookie only', { cookie, origin: 'https://evil.test', 'sec-fetch-site': 'cross-site' }, 403],
    ['old browser, hostile Origin, right token', { cookie, origin: 'https://evil.test', 'x-csrf-token': token }, 403],
    ['same-origin, missing token', { cookie, origin: GOOD, 'sec-fetch-site': 'same-origin' }, 403],
    ['same-origin, wrong token', { cookie, origin: GOOD, 'sec-fetch-site': 'same-origin', 'x-csrf-token': 'x'.repeat(token?.length ?? 43) }, 403],
  ];
  for (const [label, headers, want] of attempts) {
    const r = await call('POST', '/v1/auth/session/logout', headers);
    ok(`logout: ${label} -> ${want}`, r.status === want, `status ${r.status}`);
  }
  const fine = await call('POST', '/v1/auth/session/logout', { cookie, origin: GOOD, 'sec-fetch-site': 'same-origin', 'x-csrf-token': token });
  ok('logout: same-origin with the right token -> 204', fine.status === 204, `status ${fine.status}`);
} else console.log('skip CSRF checks (set CHECK_EMAIL and CHECK_PASSWORD)');

console.log(`\n${failed ? 'FAILED' : 'PASSED'}: ${failed} failure(s), ${warned} warning(s)`);
process.exit(failed ? 1 : 0);
```

I ran it against two stand-in Express 5 servers. The **hardened** one (`helmet` as above, `cors` with a `Set` allowlist, `SameSite=Lax`, the CSRF checks) printed 27 `ok` lines and `PASSED: 0 failure(s), 0 warning(s)`. The **naive** one (`cors({ origin: true, credentials: true })`, no `helmet`, `SameSite=None`, no CSRF check, a login response with `Cache-Control: public`) printed `FAILED: 17 failure(s), 3 warning(s)`: all six hostile origins were echoed, no security headers, and every forged logout returned `204`. It has not been run against a real Stockroom or in a browser.

## Build (20 min)

**Goal:** Stockroom has an exact CORS allowlist, tuned `helmet`, and CSRF protection on its cookie-session routes, all proven by a script.

**Steps**

1. Install `helmet` and `cors` (the roadmap's libraries). Add `CORS_ORIGINS` to the validated config (comma-separated origins, https in production). Mount `helmet` (API-tuned) and `corsMiddleware` in the order given.
2. Replace any `cors()` call without options. Write a table in `notes/day-066.md` of which origins may call the API and why, including which route groups use cookies.
3. Implement `csrfProtection`, `newCsrfToken`, `CsrfError` (`403 CSRF_BLOCKED`), the login guard (Origin and `Sec-Fetch-Site` only), `GET /v1/auth/session/csrf`, and mount the protection on the session router after the login route. Return `csrfToken` from login.
4. Set the session cookie `SameSite=Lax` (or `Strict`), `HttpOnly`, and `Secure` outside local development (Day 58).
5. Make auth responses (`/auth/*`) send `Cache-Control: no-store` from one small middleware.
6. Add `scripts/web-security-check.mjs`; run it with `CHECK_EMAIL`/`CHECK_PASSWORD`. Save the output to `docs/audit/day-066.txt`.
7. **Demonstrate the attack, then the fix.** Create `attacker/evil.html` with a form that posts to `http://localhost:3000/v1/auth/session/logout`. Serve it from another origin (`npx http-server attacker -p 4000` is acceptable on your machine; do not add it to the repository's dependencies). With CSRF protection disabled and the cookie set to `SameSite=None; Secure` (which needs HTTPS locally, or use a browser that permits it for `localhost`), show that the logout executes. Re-enable the protection and show the `403` in the server log. Note in `notes/day-066.md` what a browser did differently with `SameSite=Lax`.
8. Update `docs/security-findings.md` (Day 64): close the CORS and header findings and add the remaining ones (for example "no `Permissions-Policy`", "HSTS preload not evaluated").
9. Write five lines in `notes/day-066.md` on why a bearer-token API needs no CSRF token but still needs a strict CORS configuration.

**Acceptance criteria**

```bash
node scripts/web-security-check.mjs http://localhost:3000        # PASSED, 0 failures (warnings explained in findings)
curl -si -H 'Origin: https://evil.test' localhost:3000/v1/products | grep -ci '^access-control-allow-origin'    # 0
curl -si -H 'Origin: https://app.stockroom.test' localhost:3000/v1/products | grep -i -E '^(access-control-allow-origin|vary)'   # origin echoed; Vary: Origin
curl -si -X OPTIONS localhost:3000/v1/products -H 'Origin: https://app.stockroom.test' -H 'Access-Control-Request-Method: PATCH' | head -1   # HTTP/1.1 204
curl -si localhost:3000/v1/products | grep -i -E '^(x-powered-by|x-content-type-options|content-security-policy)'   # no x-powered-by; nosniff; CSP default-src 'none'
```

<details>
<summary>Solution notes</summary>

- **Why no `Access-Control-Allow-Origin` when there is no `Origin`.** Requests without `Origin` are not browser cross-origin requests (curl, health checks, other services); CORS headers would be meaningless. Do not treat the absence of `Origin` as a hostile signal.
- **Where `Vary: Origin` comes from.** The `cors` package adds it when the allowed origin is dynamic (you saw `vary: Origin` in the measured responses). If you hand-roll CORS, add it yourself.
- **Login CSRF.** Without a session there is no token to compare; the Origin and Fetch-Metadata checks are the guard, and `SameSite` cookies make the forged login useless in most browsers.
- **Why not reuse the session id as the token.** The token must not equal the credential: leaking the token (in a log or a page) must not leak the session. Generate it separately.
- **CORS on errors.** Error responses (401, 403, 422, 500) need the CORS headers too, or the browser shows an opaque "CORS error" instead of your envelope. That works automatically when `cors` is mounted before the routes and the error handler.
- **`SameSite=None` use cases.** Only when the front end lives on another *site* and needs cookies; then CSRF tokens and the `Origin` check are mandatory, and third-party cookie restrictions in browsers may still block the cookie.
- **HSTS in local development.** Do not send HSTS for `localhost` over HTTP experiments with long `max-age`; browsers remember it per host.

</details>

## Pitfalls

- **Believing CORS protects the API.** It controls what a *browser page* may read; scripts and servers ignore it.
- **`cors()` with defaults, `origin: true`, or `*` with credentials.**
- **Allowlist by `endsWith`, `includes` or a loose regex**; allowing `Origin: null`; allowing `http://` origins in production.
- **No `Vary: Origin`** when the allowed origin is dynamic, so caches serve the wrong CORS headers.
- **`GET` routes that change state**, which defeats `SameSite=Lax` and makes forged image tags dangerous.
- **CSRF tokens in `localStorage`-style storage together with XSS**, or tokens that are static, predictable, or equal to the session id.
- **Skipping CSRF on login and logout** because "nothing important happens".
- **Mounting `cors()` after authentication**, so preflights get `401`.
- **Forgetting `Access-Control-Expose-Headers`**, then wondering why the client cannot read `Retry-After`.
- **Copying a web-page CSP** onto a JSON API (or no CSP on an HTML admin page).
- **HSTS with a long max-age and `includeSubDomains` before every subdomain supports HTTPS.**
- **Relying on a security header as a fix for a vulnerability**; headers are defense in depth.
- **Open redirects** on `next=` parameters.

## Interview corner

**1. [J] What is CORS and who enforces it?**
Cross-Origin Resource Sharing is a mechanism by which a server tells browsers which other origins may read its responses. The browser enforces it; the server only sends headers (`Access-Control-Allow-Origin` and friends). It does not authenticate anyone and does not stop non-browser clients.
*Follow-up: does a CORS error mean the request was not sent?* Not necessarily: simple requests are sent and executed; the browser just refuses to give the response to the page. Preflighted requests are blocked before the real request.

**2. [J] What is a preflight request and when is it sent?**
An `OPTIONS` request the browser sends before a "non-simple" cross-origin request (methods like `PATCH`/`DELETE`, JSON content type, `Authorization` or custom headers) to ask whether the real request is allowed. The server answers with allowed methods, headers, and optionally `Access-Control-Max-Age`.
*Follow-up: why must auth middleware not run on the preflight?* Preflights carry no credentials, so requiring auth would answer `401` and the browser would block the real request.

**3. [M] Why can you not use `Access-Control-Allow-Origin: *` with cookies?**
When the request is credentialed, the browser requires an explicit origin and `Access-Control-Allow-Credentials: true`; a wildcard is rejected. Reflecting any origin to work around that is worse, because then any site can read authenticated data.
*Follow-up: how do you support three allowed origins?* Keep an exact allowlist, echo the matching origin, add `Vary: Origin`.

**4. [M] What is CSRF, and does a JWT API in `Authorization` headers need protection?**
CSRF makes a victim's browser send an authenticated request to a site because the browser attaches ambient credentials (cookies) automatically. An API where JavaScript explicitly adds a bearer token is not exposed, because a forged form carries no token. Cookie-authenticated routes need `SameSite`, Origin or Fetch Metadata checks and a token.
*Follow-up: what does `SameSite=Lax` not cover?* Same-site attackers (a hostile subdomain), `GET` requests that change state, older browsers, and `SameSite=None` deployments.

**5. [M] How do you implement CSRF protection in Express?**
Use `SameSite=Lax` cookies and, on every state-changing route, require that `Sec-Fetch-Site` is `same-origin` (or absent), that `Origin` is allowlisted, and that an `X-CSRF-Token` header matches a per-session random token compared in constant time; return the token at login. Skip the token for requests that carry no session.
*Follow-up: why is an `Origin` check alone not enough?* Some requests omit `Origin`, and `Origin: null` or proxies can interfere; combine it with the token.

**6. [M] What does `helmet` do, and what would you change for a JSON API?**
It sets security headers: CSP, HSTS, `nosniff`, framing protection, referrer policy, cross-origin policies, and removes `X-Powered-By`. For a JSON API use a restrictive CSP (`default-src 'none'`, `frame-ancestors 'none'`), set `Cache-Control: no-store` on sensitive responses yourself, and align `Cross-Origin-Resource-Policy` with who legitimately embeds or fetches resources.
*Follow-up: is `X-XSS-Protection: 1` recommended?* No; helmet sets it to `0` because the legacy filter introduced vulnerabilities.

**7. [S] A single-page app on `app.example.com` calls an API on `api.example.com` with cookie sessions. Design the cookie, CORS and CSRF setup.**
The two hosts are the same site but different origins, so `SameSite=Lax` cookies are sent, but CORS is needed: allowlist exactly `https://app.example.com`, `credentials: true`, explicit methods and headers, `Vary: Origin`, `maxAge`. Use a host-only `__Host-` session cookie on the API host (`HttpOnly`, `Secure`, `SameSite=Lax`); the SPA calls with `credentials: 'include'`. Protect unsafe routes with Origin and Fetch Metadata checks plus a per-session CSRF token delivered by a `GET /csrf` endpoint (and at login) and sent in a header; `Sec-Fetch-Site` will be `same-site`, so allow `same-site` only if the Origin exactly matches the allowlist. Add HSTS, `no-store` for auth responses, and a rate limit on login.
*Follow-up: what changes if the SPA is on another registrable domain?* The cookie becomes third-party (`SameSite=None; Secure`, subject to browser restrictions), CSRF tokens become mandatory, and a bearer-token flow may be simpler.

## In a real codebase

This service writes its CORS by hand in [src/middlewares/cors.ts](../../../../src/middlewares/cors.ts), which makes the rules above easy to compare with. It sets `Access-Control-Allow-Origin` to the single configured value `config.corsOrigin` (from `CORS_ORIGIN`, default `http://localhost:3000`), `Allow-Methods` to the standard set, `Allow-Headers: Content-Type, X-USER-INFO`, and answers every `OPTIONS` request with `204` before anything else runs. Points worth noticing:

- **One exact origin, not `*`, and not a reflected origin.** That is the right shape. Because the value is static for a deployment, `Vary: Origin` is not needed; it would become necessary the day a second origin is added by echoing the request's `Origin`.
- **No `Access-Control-Allow-Credentials`.** Browsers will not send cookies cross-origin to this API, which fits the architecture: identity arrives in the gateway's `X-USER-INFO` header (CLAUDE.md §7), no cookies are used anywhere in `src/` (a search finds none), so **CSRF does not apply here**. If someone later adds cookie sessions, they must add CSRF protection and `credentials` handling together.
- **`X-USER-INFO` is an allowed request header.** That means a browser page on the allowed origin may send it. Because the service trusts that header (Day 62), the gateway must overwrite or strip any client-supplied copy; CORS cannot be the control that prevents spoofing, since non-browser clients ignore CORS entirely.
- **No `Access-Control-Max-Age`** and no `Access-Control-Expose-Headers`. The first means browsers re-send preflights frequently; the second means scripts cannot read non-safelisted response headers such as the request id.
- **No `helmet`.** A search of `src/` finds no `helmet` import and no `x-powered-by` setting, so `X-Powered-By: Express` is probably visible unless the gateway removes it (Day 64).
- **The `OPTIONS` shortcut answers `204` for any path**, including unknown ones. That is harmless here; it does mean preflights succeed for routes that do not exist.

These are findings to write down with the trust model that sets their severity, not defects to "fix" blindly: the service is a back-end behind a gateway, and the gateway may already add headers.

## Further reading

- MDN, "Cross-Origin Resource Sharing (CORS)": https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
- Fetch Standard, CORS protocol (the preflight and `Max-Age` rules): https://fetch.spec.whatwg.org/#http-cors-protocol
- OWASP, "Cross-Site Request Forgery Prevention Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- web.dev, "Protect your resources from web attacks with Fetch Metadata": https://web.dev/articles/fetch-metadata
- Helmet documentation: https://helmetjs.github.io/
- MDN, "Set-Cookie" and `SameSite`: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie

Next: [Day 67: Rate limiting and timeouts](day-067-rate-limiting-and-timeouts.md)
