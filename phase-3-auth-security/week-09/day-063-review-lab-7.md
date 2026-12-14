# Day 63: Review and Lab 7 (Week 9)

**Day 63 · Phase 3: Authentication and security · Week 9 · Level: Mid**

Today you consolidate Days 57–62 and finish **Lab 7**: Stockroom can register users, log them in with hashed passwords, issue short-lived access tokens and rotating refresh tokens, enforce roles and ownership, accept API keys, and keep the session login for comparison. The checker below attacks your own implementation.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–50 | Lab 7: run the checker, fix what fails, run the manual checks |
| 50–55 | Write down what each attack tried and which line of code stopped it |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- show a Stockroom whose users have argon2id password hashes, whose tokens are verified with a pinned algorithm, and whose refresh tokens rotate with reuse detection;
- demonstrate, with a script, that a customer cannot read another customer's order or call a manager route, that a stolen refresh token is detected, and that the login path does not leak which emails exist;
- explain each control and the attack it answers, without notes.

## Explain these out loud (60–90 seconds each)

1. Why passwords are hashed with a slow salted function, what a pepper adds, and why argon2id rather than SHA-256 (Day 57).
2. How a login endpoint can leak which accounts exist (status, message, timing) and the dummy-hash defense (Day 57).
3. Cookie attributes, session fixation, and why a `Secure` cookie can silently never be set behind a proxy (Day 58).
4. The structure of a JWT, what the signature proves, and the `alg: none` and algorithm-confusion attacks (Day 59).
5. Access token plus refresh token: rotation, families, reuse detection, the grace window and its trade-off (Day 60).
6. The authorization code flow with PKCE, `state` and `nonce`; why you key external identities on `(iss, sub)` (Day 61).
7. BOLA, BFLA and mass assignment; why `404` for foreign objects; API-key design; trusting a gateway header (Day 62).

## Quiz (15 questions)

**1. [J]** Why is encrypting passwords the wrong way to store them?

<details><summary>Answer</summary>

Encryption is reversible and needs a key the service must hold, so a breach that exposes the table usually exposes the key and every password. A password hash is one-way and has no key to steal; the service only needs to check a candidate, never to read the password back.

</details>

**2. [J]** What does a salt do, and does it have to be secret?

<details><summary>Answer</summary>

A unique random value per password, stored with the hash. It makes equal passwords hash differently and defeats precomputed tables and "crack once, match many". It does not need to be secret. (A pepper is the secret one, kept outside the database.)

</details>

**3. [J]** Why do both `HttpOnly` and `SameSite` matter on a session cookie?

<details><summary>Answer</summary>

`HttpOnly` stops page scripts from reading the cookie, so XSS cannot steal the session id; `SameSite` (Lax or Strict) stops the browser from attaching it to most cross-site requests, which blunts CSRF. Add `Secure` so it never travels over plain HTTP.

</details>

**4. [M]** What is session fixation and how do you prevent it?

<details><summary>Answer</summary>

The attacker gets a valid pre-login session id, makes the victim use it, and waits for the victim to log in; if the server keeps the id, the attacker is authenticated too. Regenerate the session id (and destroy the old one) on login and on every privilege change.

</details>

**5. [M]** A JWT's payload is signed. Can a user read it? Can they change it?

<details><summary>Answer</summary>

They can read it: it is base64url, not encrypted. They cannot change it without invalidating the signature, so a correct verifier rejects a modified token. Secrets and sensitive data do not belong in it.

</details>

**6. [M]** Name the checks a JWT verifier must make besides the signature, and the two classic attacks that pinning the algorithm prevents.

<details><summary>Answer</summary>

Require and check `exp` (and `nbf`), `iss` and `aud`, and the claims you rely on. Pinning prevents `alg: none` (no signature at all) and algorithm confusion (an RS256 public key used as an HS256 secret).

</details>

**7. [M]** Why is the refresh token a random opaque string stored as a hash, and why is SHA-256 enough for it?

<details><summary>Answer</summary>

Opaque and server-side so it can be revoked, rotated and audited; hashed so a leaked table cannot be replayed. SHA-256 suffices because the token carries 256 random bits: there is nothing to guess, so the slowness of argon2 would add latency and no safety.

</details>

**8. [M]** Explain refresh-token reuse detection.

<details><summary>Answer</summary>

Each refresh invalidates the presented token and issues a new one in the same family. If an already-used token is presented again, either a thief or the owner has a stale copy; the server revokes the whole family and forces a new login. The theft therefore ends at the second use of the stolen token.

</details>

**9. [M]** Two tabs refresh with the same token at the same moment. What goes wrong without a grace window, and what is the risk of adding one?

<details><summary>Answer</summary>

The loser presents a just-revoked token, which looks like reuse, so the family is revoked and the winner's new token dies: the real user is logged out. A short grace window (seconds) treats a very recently replaced token as a concurrent retry (`409`, no revocation). The risk: for those seconds a replay is not flagged as theft. The rotation must also be one transaction, or the loser can read a half-finished state.

</details>

**10. [M]** What are `state`, `nonce` and the PKCE verifier each for?

<details><summary>Answer</summary>

`state` ties the callback to the browser session that started the flow (login CSRF). `nonce` ties the ID token to that request (replay). The PKCE verifier proves the party redeeming the authorization code is the one that started the flow (an intercepted code is useless without it).

</details>

**11. [M]** Why must you not link an external login to a local account by email alone?

<details><summary>Answer</summary>

An attacker who registers the victim's email at a lenient identity provider would be logged into the victim's account. Key the link on `(issuer, subject)`, trust `email_verified` only from providers you trust, validate its type (some send strings), and prefer linking after the user proves ownership of the local account.

</details>

**12. [M]** What is BOLA and what is the best place to prevent it?

<details><summary>Answer</summary>

Broken object-level authorization: the caller can access another user's object by changing an id. Prevent it by putting the ownership condition in the data query (`WHERE id = ? AND customer_id = ?`) for single reads, lists and writes, backed by a pure policy function, and by testing with two users. UUIDs do not help.

</details>

**13. [M]** Why return `404` instead of `403` for another user's order?

<details><summary>Answer</summary>

`403` confirms the object exists, which enables enumeration and leaks information. `404` makes a foreign object indistinguishable from a missing one. Use `403` for functions the caller may not call, and for objects when their existence is public.

</details>

**14. [M]** How do you store and verify an API key?

<details><summary>Answer</summary>

Format it as a prefix, a public id and a random secret; show it once; store only a hash of the secret; look the record up by id and compare hashes with `timingSafeEqual` (a dummy hash for unknown ids); attach owner, scopes, expiry and revocation; allow two active keys for rotation; rate limit per key.

</details>

**15. [S]** The service trusts an `X-User-Info` header set by a gateway. What would make you comfortable shipping that?

<details><summary>Answer</summary>

Proof that only the gateway can reach the service (network isolation or mutual TLS), the gateway stripping any client-supplied copy, and ideally a signed header (an HMAC over a timestamp and the payload, or a gateway-signed JWT) that the service verifies in constant time; strict validation of the payload; a "trust the header" mode that is an explicit setting and fails closed; and a test that an unsigned header from outside is rejected.

</details>

## Lab 7: the proof

Reference: [lab/checkpoints.md, W9](../../lab/checkpoints.md#w9--day-63-lab-7-authentication-and-roles).

**State.**

- `users`, `refresh_tokens` (with `family_expires_at`, `replaced_by_id`), `external_identities` and `api_keys` tables exist as migrations.
- `POST /v1/auth/register` and `/v1/auth/login` (argon2id, uniform errors, the limiter from Day 54), `POST /v1/auth/refresh` (rotation, reuse detection), `/v1/auth/logout`, `/v1/auth/logout-all`, `GET /v1/me`.
- `requireAuth`/`authenticate` on the whole `/v1` router with an explicit public-route list; `requireRole` on manager routes; ownership in the order queries.
- `/v1/auth/session/*` (Day 58) kept for comparison.
- Environment for the checker run: `REFRESH_GRACE_SECONDS=2`, and the login limiter raised or disabled for the run (the checker makes many attempts): use `LOGIN_LIMIT=1000`, or restart Redis between runs.

**The checker**, `scripts/lab7-check.mjs`. It uses `node:http` (no `fetch`: cookies and exact headers matter here). Run the API on a seeded database where the manager user `manager@x.test` exists (the script registers the customers itself):

```js
import http from 'node:http';
import { createHmac, randomUUID } from 'node:crypto';
import { parseArgs } from 'node:util';

const { values } = parseArgs({ options: {
  base: { type: 'string', default: 'http://localhost:3000' },
  'manager-email': { type: 'string', default: 'manager@x.test' },
  'manager-password': { type: 'string', default: 'manager password 123' },
  grace: { type: 'string', default: '2' },
} });
const base = new URL(values.base);
const GRACE_MS = Number(values.grace) * 1000;

const call = (method, path, { headers = {}, body } = {}) => new Promise((resolve, reject) => {
  const started = performance.now();
  const req = http.request({ host: base.hostname, port: base.port, method, path, headers: { ...(body ? { 'Content-Type': 'application/json' } : {}), ...headers } }, (res) => {
    let text = ''; res.on('data', (d) => (text += d));
    res.on('end', () => { let json = null; try { json = text ? JSON.parse(text) : null; } catch { /* not JSON */ } resolve({ status: res.statusCode, headers: res.headers, text, json, ms: performance.now() - started }); });
  });
  req.on('error', reject); if (body) req.write(JSON.stringify(body)); req.end();
});
const bearer = (t) => ({ Authorization: `Bearer ${t}` });
const b64u = (v) => Buffer.from(v).toString('base64url');
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

const results = [];
const check = async (name, fn) => { try { await fn(); results.push([true, name]); } catch (e) { results.push([false, `${name}: ${e.message}`]); } };
const eq = (a, b, w) => { if (a !== b) throw new Error(`${w}: expected ${b}, got ${a}`); };
const ok = (c, w) => { if (!c) throw new Error(w); };

const run = randomUUID().slice(0, 8);
const password = 'correct horse battery staple';
const ana = { email: `ana-${run}@x.test`, password };
const ben = { email: `ben-${run}@x.test`, password };

// ---- registration and login (Day 57) ----
await check('register returns 201 and never the hash', async () => {
  const r = await call('POST', '/v1/auth/register', { body: ana });
  eq(r.status, 201, 'status'); ok(r.json?.id && r.json.email === ana.email, 'body'); ok(!/password|hash/i.test(r.text), 'response leaks a password field');
});
await check('registration policy: duplicate 409, short password 422, extra field 422', async () => {
  eq((await call('POST', '/v1/auth/register', { body: ana })).status, 409, 'duplicate');
  eq((await call('POST', '/v1/auth/register', { body: { email: `x-${run}@x.test`, password: 'short' } })).status, 422, 'short');
  eq((await call('POST', '/v1/auth/register', { body: { email: `y-${run}@x.test`, password, role: 'admin' } })).status, 422, 'mass assignment');
});
await check('email is case-insensitive', async () => eq((await call('POST', '/v1/auth/login', { body: { email: ana.email.toUpperCase(), password } })).status, 200, 'login with upper-case email'));
await call('POST', '/v1/auth/register', { body: ben });

const login = async (who) => (await call('POST', '/v1/auth/login', { body: who })).json;
const anaTokens = await login(ana);
const benTokens = await login(ben);
await check('login returns access and refresh tokens, no-store', async () => {
  ok(anaTokens.accessToken && anaTokens.refreshToken, 'tokens'); eq(anaTokens.tokenType, 'Bearer', 'tokenType');
  eq(/no-store/.test((await call('POST', '/v1/auth/login', { body: ana })).headers['cache-control'] ?? ''), true, 'cache-control');
});
await check('wrong password and unknown email give the same 401 body', async () => {
  const a = await call('POST', '/v1/auth/login', { body: { email: ana.email, password: 'wrong password here' } });
  const b = await call('POST', '/v1/auth/login', { body: { email: `nobody-${run}@x.test`, password: 'wrong password here' } });
  eq(a.status, 401, 'wrong password'); eq(b.status, 401, 'unknown email'); eq(JSON.stringify(a.json?.error?.code), JSON.stringify(b.json?.error?.code), 'error code'); eq(a.json?.error?.message, b.json?.error?.message, 'message');
});
await check('login timing: unknown email costs about as much as a wrong password (within 3x)', async () => {
  const time = async (email) => { let total = 0; for (let i = 0; i < 6; i++) total += (await call('POST', '/v1/auth/login', { body: { email, password: 'wrong password here' } })).ms; return total / 6; };
  const known = await time(ana.email), unknown = await time(`ghost-${run}@x.test`);
  ok(unknown > known / 3, `unknown ${unknown.toFixed(1)} ms vs known ${known.toFixed(1)} ms: the unknown path skips the hash`);
});

// ---- access tokens (Day 59) ----
await check('/me: 401 without a token with WWW-Authenticate, 200 with one, no hash in the body', async () => {
  const anon = await call('GET', '/v1/me'); eq(anon.status, 401, 'anonymous'); ok(/^Bearer/i.test(anon.headers['www-authenticate'] ?? ''), 'WWW-Authenticate');
  const me = await call('GET', '/v1/me', { headers: bearer(anaTokens.accessToken) }); eq(me.status, 200, 'with token'); ok(!/hash|password/i.test(me.text), 'leak');
});
await check('forged tokens are rejected: tampered payload, alg none, garbage, wrong scheme', async () => {
  const [h, p, s] = anaTokens.accessToken.split('.');
  const payload = JSON.parse(Buffer.from(p, 'base64url')); payload.role = 'admin';
  const tampered = `${h}.${b64u(JSON.stringify(payload))}.${s}`;
  const none = `${b64u(JSON.stringify({ alg: 'none', typ: 'JWT' }))}.${b64u(JSON.stringify({ ...payload, exp: Math.floor(Date.now() / 1000) + 600 }))}.`;
  for (const [name, headers] of [['tampered', bearer(tampered)], ['alg none', bearer(none)], ['garbage', bearer('not.a.jwt')], ['basic scheme', { Authorization: 'Basic abc' }]]) eq((await call('GET', '/v1/me', { headers })).status, 401, name);
});
await check('a token signed with another secret is rejected', async () => {
  const [h, p] = anaTokens.accessToken.split('.');
  const bad = createHmac('sha256', 'definitely-not-the-server-secret-0123456789').update(`${h}.${p}`).digest('base64url');
  eq((await call('GET', '/v1/me', { headers: bearer(`${h}.${p}.${bad}`) })).status, 401, 'status');
});

// ---- refresh tokens (Day 60) ----
await check('refresh rotates: new tokens, and the old refresh token is dead', async () => {
  const first = await call('POST', '/v1/auth/refresh', { body: { refreshToken: anaTokens.refreshToken } });
  eq(first.status, 200, 'first refresh'); ok(first.json.refreshToken !== anaTokens.refreshToken, 'refresh token was not rotated');
  eq((await call('GET', '/v1/me', { headers: bearer(first.json.accessToken) })).status, 200, 'new access token works');
  await sleep(GRACE_MS + 300);
  eq((await call('POST', '/v1/auth/refresh', { body: { refreshToken: anaTokens.refreshToken } })).status, 401, 'old token after the grace window');
  eq((await call('POST', '/v1/auth/refresh', { body: { refreshToken: first.json.refreshToken } })).status, 401, 'reuse killed the whole family, including the newest token');
});
await check('parallel refresh with the same token: one 200, one 409 within the grace window, and the winner still works', async () => {
  const t = await login(ana);
  const [a, b] = await Promise.all([call('POST', '/v1/auth/refresh', { body: { refreshToken: t.refreshToken } }), call('POST', '/v1/auth/refresh', { body: { refreshToken: t.refreshToken } })]);
  const statuses = [a.status, b.status].sort(); eq(statuses.join(','), '200,409', 'statuses');
  const winner = a.status === 200 ? a : b;
  eq((await call('POST', '/v1/auth/refresh', { body: { refreshToken: winner.json.refreshToken } })).status, 200, 'the winner token still works');
});
await check('logout revokes one login, logout-all revokes the rest', async () => {
  const d1 = await login(ana), d2 = await login(ana);
  eq((await call('POST', '/v1/auth/logout', { body: { refreshToken: d1.refreshToken } })).status, 204, 'logout');
  eq((await call('POST', '/v1/auth/refresh', { body: { refreshToken: d1.refreshToken } })).status, 401, 'device 1 dead');
  const d2r = await call('POST', '/v1/auth/refresh', { body: { refreshToken: d2.refreshToken } }); eq(d2r.status, 200, 'device 2 alive');
  eq((await call('POST', '/v1/auth/logout-all', { headers: bearer(d2r.json.accessToken) })).status, 200, 'logout-all');
  eq((await call('POST', '/v1/auth/refresh', { body: { refreshToken: d2r.json.refreshToken } })).status, 401, 'device 2 dead');
});

// ---- authorization (Day 62) ----
const managerLogin = await call('POST', '/v1/auth/login', { body: { email: values['manager-email'], password: values['manager-password'] } });
const mgr = managerLogin.json;
await check('customers cannot call manager routes (403); managers can (not 403)', async () => {
  const c = await login(ana);
  eq((await call('POST', '/v1/products', { headers: bearer(c.accessToken), body: {} })).status, 403, 'customer');
  eq((await call('GET', '/v1/reports/stock-movements.csv?from=2000-01-01&to=2100-01-01', { headers: bearer(c.accessToken) })).status, 403, 'customer report');
  ok(mgr?.accessToken, `manager login failed (${managerLogin.status}); seed ${values['manager-email']}`);
  ok((await call('POST', '/v1/products', { headers: bearer(mgr.accessToken), body: {} })).status !== 403, 'manager got 403');
});
await check('BOLA: ben cannot read, list or cancel ana\'s order; the answers match a missing order', async () => {
  const a = await login(ana), b = await login(ben);
  const sku = `LAB7-${run}`;
  const product = await call('POST', '/v1/products', { headers: bearer(mgr.accessToken), body: { sku, name: 'Lab 7 product', priceMinor: 100 } });
  ok(product.status === 201, `could not create a product (${product.status})`);
  await call('POST', `/v1/products/${product.json.id}/movements`, { headers: bearer(mgr.accessToken), body: { delta: 10, reason: 'receipt' } });
  const order = await call('POST', '/v1/orders', { headers: { ...bearer(a.accessToken), 'Idempotency-Key': randomUUID() }, body: { items: [{ productId: product.json.id, quantity: 1 }] } });
  eq(order.status, 201, 'ana places an order');
  const foreign = await call('GET', `/v1/orders/${order.json.id}`, { headers: bearer(b.accessToken) });
  const missing = await call('GET', `/v1/orders/${randomUUID()}`, { headers: bearer(b.accessToken) });
  eq(foreign.status, 404, 'foreign order'); eq(missing.status, 404, 'missing order'); eq(foreign.json?.error?.code, missing.json?.error?.code, 'same error code');
  eq((await call('GET', `/v1/orders/${order.json.id}`, { headers: bearer(a.accessToken) })).status, 200, 'owner');
  eq((await call('GET', `/v1/orders/${order.json.id}`, { headers: bearer(mgr.accessToken) })).status, 200, 'manager');
  const list = await call('GET', '/v1/orders?limit=50', { headers: bearer(b.accessToken) });
  ok(!JSON.stringify(list.json).includes(order.json.id), 'ben\'s list contains ana\'s order');
  eq((await call('POST', `/v1/orders/${order.json.id}/cancel`, { headers: bearer(b.accessToken) })).status, 404, 'cancel foreign order');
});
await check('mass assignment: PATCH /me with role/isAdmin is rejected or ignored, and the role does not change', async () => {
  const t = await login(ana);
  const r = await call('PATCH', '/v1/me', { headers: bearer(t.accessToken), body: { name: 'Ana', role: 'admin', isAdmin: true } });
  ok([200, 422].includes(r.status), `status ${r.status}`);
  const me = await call('GET', '/v1/me', { headers: bearer(t.accessToken) }); ok(me.json?.role !== 'admin', 'role became admin');
});
await check('every public route is explicit: /v1/orders, /v1/products writes and /v1/me need credentials', async () => {
  for (const [method, path] of [['GET', '/v1/orders'], ['POST', '/v1/orders'], ['POST', '/v1/products'], ['GET', '/v1/me'], ['POST', '/v1/auth/logout-all']]) eq((await call(method, path, { body: method === 'POST' ? {} : undefined })).status, 401, `${method} ${path}`);
});

// ---- session login kept for comparison (Day 58) ----
await check('session login sets an HttpOnly SameSite cookie, /session/me works, logout kills it', async () => {
  const r = await call('POST', '/v1/auth/session/login', { body: ana }); eq(r.status, 200, 'login');
  const cookie = r.headers['set-cookie']?.[0] ?? ''; ok(/HttpOnly/i.test(cookie) && /SameSite=(Lax|Strict)/i.test(cookie), `cookie attributes: ${cookie}`);
  const jar = cookie.split(';')[0];
  eq((await call('GET', '/v1/auth/session/me', { headers: { Cookie: jar } })).status, 200, 'me');
  eq((await call('POST', '/v1/auth/session/logout', { headers: { Cookie: jar } })).status, 204, 'logout');
  eq((await call('GET', '/v1/auth/session/me', { headers: { Cookie: jar } })).status, 401, 'old cookie');
});

for (const [pass, name] of results) console.log(`${pass ? 'PASS' : 'FAIL'}  ${name}`);
const failed = results.filter((r) => !r[0]).length;
console.log(`${results.length - failed}/${results.length} passed`);
process.exit(failed ? 1 : 0);
```

**Run it:**

```bash
REFRESH_GRACE_SECONDS=2 LOGIN_LIMIT=1000 npm run dev &                     # the checker makes many login attempts
node --import tsx scripts/seed-manager.ts                                  # manager@x.test, a known password (Day 57's hashPassword)
node scripts/lab7-check.mjs --grace 2                                      # 13/13 passed
```

**Other checks:**

```bash
npx prisma migrate status                                                  # up to date; the four auth tables exist
psql "$DATABASE_URL" -c "select left(password_hash, 14), count(*) from users group by 1"       # $argon2id$v=19$ only (no plaintext, no old hashes after a login)
psql "$DATABASE_URL" -c "select count(*) filter (where revoked_at is null) live, count(*) revoked from refresh_tokens"
node scripts/bola-check.mjs && node scripts/authz-matrix.mjs && node scripts/jwt-attacks.mjs && node scripts/oidc-attacks.mjs
node scripts/lab6-check.mjs --min-rows 100000                              # Lab 6 still passes
grep -rn "process.env" src | grep -v "src/config/env.ts" | wc -l          # 0
```

Commit: `git add . && git commit -m "day-063: lab 7 complete"`.

> I syntax-checked this script (`node --check`) but have **not** run it against any server, neither a stand-in nor a full Stockroom with PostgreSQL and Redis (see `PROGRESS.md`). Its expected `13/13` is what a correct implementation should print; if a check fails, first decide whether the script or your server is wrong.

## Self-assessment

- [ ] I can explain why each control exists and name the attack that it stops (the list at the top).
- [ ] The Lab 7 checker passes, and I have seen each check fail when I deliberately broke the matching code (skip `regenerate`, trust `alg`, drop the dummy hash, remove the ownership condition).
- [ ] I can say what is stored where (argon2id hash, refresh hash with family, session in Redis, API key hash) and what an attacker gets from a leaked database.
- [ ] I can describe the three ways a request is authenticated in Stockroom and the routes each accepts.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] No test or script prints a real token, password or key into a shared log.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Day 64: the OWASP API Security Top 10](../week-10/day-064-owasp-api-top-10.md).
