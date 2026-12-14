# Day 70: Review, Lab 8 and the Phase 3 security mock interview

**Day 70 · Phase 3: Authentication and security · Week 10 · Level: Mid**

This closes Phase 3. Today you consolidate Days 64–69, finish **Lab 8** (Stockroom hardened: limits, injection defenses, CORS and CSRF, safe fetch and upload, webhooks, an audit with findings) and sit the **security mock interview**. The checker below runs every Week 10 script together and adds the checks that need a logged-in manager.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–45 | Lab 8: run the checker, fix what fails, run the manual checks |
| 45–50 | Write the final version of `docs/security-findings.md` |
| 50–60 | Self-assessment, then (separately, 30 minutes) the mock interview |

## Goal

By the end of today you can:

- show a Stockroom that survives its own attack scripts: injection payloads, hostile origins, forged CSRF requests, floods, oversized and slow requests, SSRF targets, bad uploads, and forged or replayed webhooks;
- present a written audit of the service against the OWASP API Top 10: finding, evidence, severity, owner, decision;
- explain every control from Days 57–69 and the attack it answers, without notes, in interview form.

## Explain these out loud (60–90 seconds each)

1. The OWASP API Top 10 as a map: which items are authorization, which are resource limits, which are configuration; where Stockroom defends each (Day 64).
2. SQL injection, operator injection and prototype pollution as one idea (data crossing into an interpreter), and the defense for each (Day 65).
3. What CORS does and does not do, why reflecting the origin with credentials is the worst configuration, and when CSRF protection is needed (Day 66).
4. Brute force versus credential stuffing; why per-IP and per-account limits fail alone; why a hard lockout is a weapon (Day 67).
5. Node's `headersTimeout`, `requestTimeout` and `keepAliveTimeout`; slowloris; why a response timeout that does not cancel the work is not a timeout (Day 67).
6. SSRF: the layers of the defense, why checking the hostname is not enough, and DNS rebinding (Day 68).
7. Path traversal, uploads (bytes decide, the server names the file), secrets in logs, and what to do with an `npm audit` finding that has no non-breaking fix (Day 68).
8. Webhooks: signature over the raw body, timestamp window, dedupe table plus conditional update in one transaction, and which status codes cause retries (Day 69).

## Quiz (15 questions)

**1. [J]** Name five items of the OWASP API Security Top 10 and one defense for each.

<details><summary>Answer</summary>

BOLA (ownership in the query, `404` for foreign objects), broken authentication (slow password hashing, short-lived tokens, rate-limited login), unrestricted resource consumption (body, page and time limits, rate limits), SSRF (allowlist, resolved-address checks, no blind redirects), security misconfiguration (`helmet`, one error shape, `NODE_ENV=production`, strict CORS). Others: BOPLA (response DTOs, strict input schemas), BFLA (deny-by-default routes and role guards), sensitive business flows (quantity caps, per-account limits), improper inventory (route inventory, retire old versions), unsafe consumption of APIs (validate upstream data).

</details>

**2. [J]** Who enforces CORS, and does a CORS error mean the request never reached the server?

<details><summary>Answer</summary>

The browser enforces it; the server only sends headers. Simple requests (such as a form `POST`) are sent and executed, and the browser merely refuses to show the response to the page; non-simple requests are preceded by a preflight and blocked before the real request if the preflight does not allow them. `curl` and other servers ignore CORS, so it is not authentication.

</details>

**3. [J]** Why do parameters not protect an `ORDER BY` clause, and what do you do instead?

<details><summary>Answers</summary>

A parameter is a value, not an identifier: `ORDER BY $1` with `'price'` sorts by a constant string (it silently does nothing). Map a validated public name (a Zod enum) to a fixed SQL fragment that your code owns, and reject everything else with `422`.

</details>

**4. [M]** A route does `prisma.user.findFirst({ where: { email: req.body.email } })`. How can an attacker abuse it, and what is the fix?

<details><summary>Answer</summary>

If `email` is an object (`{"not": ""}` or `{"startsWith": "a"}`), Prisma treats it as a filter and matches any user. Validate the body with a strict Zod schema (`z.string()`) before building the query and use only the parsed value.

</details>

**5. [M]** What is prototype pollution and which three defenses do you apply?

<details><summary>Answer</summary>

An attacker-supplied `__proto__` (or `constructor.prototype`) key reaches a recursive merge or assignment and writes a property onto `Object.prototype`, so every object inherits it (`({}).isAdmin === true`). Defenses: strict schemas that reject unknown keys, merge functions that skip the three dangerous keys (or `Object.create(null)` / `Map` for dictionaries), and patched dependencies (`npm audit`); optionally `--disable-proto=delete`.

</details>

**6. [M]** When does an API need CSRF protection, and what are the layers?

<details><summary>Answer</summary>

When the browser attaches credentials on its own (cookie sessions, Basic auth). Bearer tokens that JavaScript adds explicitly are not exposed. Layers: `SameSite=Lax/Strict` cookies, rejecting unsafe requests whose `Sec-Fetch-Site` is not `same-origin`, an allowlisted `Origin`, and a per-session token sent in a header and compared in constant time; `GET` must never change state; login needs the Origin and Fetch Metadata checks too.

</details>

**7. [M]** Why is `cors({ origin: true, credentials: true })` the worst CORS configuration?

<details><summary>Answer</summary>

It echoes whatever `Origin` the request sends and allows credentials, so any website can read authenticated responses of a logged-in visitor. Use an exact allowlist (a `Set` of full origins), `Vary: Origin`, and never allow `null`.

</details>

**8. [M]** Which keys do you count for login throttling, and why more than one?

<details><summary>Answer</summary>

IP, account, and the (IP, account) pair, checked together and incremented only when every one is under its limit. Per-IP alone is beaten by a botnet; per-account alone is beaten by credential stuffing and lets an attacker lock a victim out; the pair limit is the real throttle against one client guessing at one account, and a high per-account ceiling is a backstop that also raises an alert. Return `429` with `Retry-After`, fail closed when Redis is down.

</details>

**9. [M]** How do you defend a Node server against slowloris and slow-body attacks?

<details><summary>Answer</summary>

Lower `headersTimeout` (default 60 s) and `requestTimeout` (default 300 s) to what real clients need, keep `keepAliveTimeout` above the load balancer's idle timeout, limit connections and request rates at the proxy, and put a buffering reverse proxy or CDN in front. Measured with short values: unfinished headers dropped after about 1.2 s; a dripped body got `408` at the request timeout.

</details>

**10. [M]** Your middleware answers `503` after five seconds, but the database query keeps running. Why, and what is the fix?

<details><summary>Answer</summary>

Responding does not cancel the awaited work. Create an `AbortController` per request, pass its signal to everything abortable, abort on deadline and on client disconnect, and set a database-side `statement_timeout` because a query abandoned in Node still runs in PostgreSQL. Make inner timeouts shorter than outer ones.

</details>

**11. [M]** Why is "resolve the hostname, check the IP, then `fetch(url)`" not safe against SSRF?

<details><summary>Answer</summary>

`fetch` resolves the name again; with DNS rebinding the second answer can be an internal address (TTL 0). Do the check inside the lookup that the socket uses (the `lookup` option of `http.request`), refuse if any returned address is internal, re-validate every redirect hop, restrict scheme, port, content type and size, and block internal ranges at the network level as well.

</details>

**12. [M]** Write the path-traversal check for a file name that must stay inside `base`.

<details><summary>Answer</summary>

`const full = path.resolve(base, name); if (!full.startsWith(base + path.sep)) reject;` with NUL bytes rejected first. The separator matters (`/uploads-evil` starts with `/uploads`). Better: do not use client names at all (store under a generated id), use `res.sendFile(name, { root, dotfiles: 'deny' })`, and re-check with `realpath` if symlinks are possible.

</details>

**13. [M]** What do you trust when accepting an image upload, and what do you generate?

<details><summary>Answer</summary>

Trust nothing from the client: not `Content-Type`, not the file name. Enforce a size limit while reading, detect the type from the bytes against a short allowlist, generate the stored name (`uuid.ext` from the detected type), store outside any served directory, serve with a fixed type and `nosniff`, and re-encode images because a magic-number check accepts polyglots.

</details>

**14. [M]** List the checks and guards of a payment webhook handler.

<details><summary>Answer</summary>

Raw body (`express.raw` before any JSON parser); HMAC-SHA256 over `timestamp.rawBody` compared with `timingSafeEqual`; timestamp tolerance (5 minutes); one or two accepted secrets for rotation; schema validation; in one transaction, an `INSERT ... ON CONFLICT DO NOTHING` on the provider's event id plus a conditional `UPDATE ... WHERE status = 'pending'`; `200` for duplicates and ignored types, `401` for bad signatures, `5xx` for transient failures; heavy work enqueued after commit.

</details>

**15. [S]** `npm audit` reports a high-severity issue in a direct dependency and the only fix is a new major version. What do you do?

<details><summary>Answer</summary>

Read the advisory and decide whether your code reaches the vulnerable path (for the Zod advisory: any route that validates an array from a request body). Mitigate now (small body limits, a length pre-check before validation), schedule the upgrade with its changelog and tests, record the decision with an expiry date in the findings list, and keep `npm audit --audit-level=high --omit=dev` as a CI gate so new findings are noticed. Do not run `npm audit fix --force` blindly.

</details>

## Lab 8: the proof

Reference: [lab/checkpoints.md, W10](../../lab/checkpoints.md#w10--day-70-lab-8-hardened).

**State.**

- Day 64: route inventory (`src/routes.ts`), `scripts/audit-basics.mjs`, body-parser errors mapped to `400`/`413`, page-size limits, `docs/security-findings.md`.
- Day 65: allowlisted sorts, escaped `LIKE`, strict login and register schemas, `scripts/injection-check.mjs`, no `…Unsafe` call with a template literal.
- Day 66: `helmet` (API-tuned), exact CORS allowlist, CSRF protection on `/v1/auth/session/*`, `scripts/web-security-check.mjs`.
- Day 67: the multi-key login throttle, body limits, server timeouts, `deadline` middleware, `scripts/limits-check.mjs`.
- Day 68: `safeFetch` and `POST /v1/products/:id/image-from-url` (manager), the image upload route, redacted logs, `"audit"` script.
- Day 69: `payment_events`, `POST /v1/webhooks/payments`, `scripts/webhook-sim.mjs`.
- Environment for the run: the seeded manager `manager@x.test`, `PAYMENT_WEBHOOK_SECRETS=whsec_current`, `CORS_ORIGINS=https://app.stockroom.test`, `headersTimeout` below the `--slow-wait-ms` value, and cleared login counters (`redis-cli --scan --pattern 'stockroom:v1:rl:*'` and delete) because the earlier scripts and the limits check deliberately fill them.

**The checker**, `scripts/lab8-check.mjs`. It sets up a customer, a product with stock and three pending orders through the API, then runs the five earlier scripts as child processes (the rate-limit script last, because it fills the login counters), and finally checks SSRF refusals, the upload route, the findings file and `npm run audit`:

```js
// scripts/lab8-check.mjs: runs the Week 10 checks together and adds the ones that need a logged-in manager.
// Usage: node scripts/lab8-check.mjs [--base http://localhost:3000] [--orders idA,idB,idC]
// Needs a seeded manager (manager@x.test) and the earlier scripts in ./scripts. Exit code 1 if any step fails.
import { spawnSync } from 'node:child_process';
import { existsSync, readFileSync } from 'node:fs';
import { randomUUID } from 'node:crypto';
import { parseArgs } from 'node:util';

const { values } = parseArgs({ options: {
  base: { type: 'string', default: 'http://localhost:3000' },
  'manager-email': { type: 'string', default: 'manager@x.test' },
  'manager-password': { type: 'string', default: 'manager password 123' },
  'allowed-origin': { type: 'string', default: 'https://app.stockroom.test' },
  'webhook-secret': { type: 'string', default: process.env.WEBHOOK_SECRET ?? 'whsec_current' },
  orders: { type: 'string', default: '' },                       // three pending order ids; otherwise the script creates them
  'slow-wait-ms': { type: 'string', default: '30000' },
} });
const BASE = values.base;
const results = [];
const record = (ok, name, detail = '') => { results.push(ok); console.log(`${ok ? 'ok  ' : 'FAIL'} ${name}${ok || !detail ? '' : '  -> ' + detail}`); };

async function call(method, path, { token, body, raw, headers = {} } = {}) {
  const h = { ...(body !== undefined ? { 'content-type': 'application/json' } : {}), ...(token ? { authorization: `Bearer ${token}` } : {}), ...headers };
  const res = await fetch(BASE + path, { method, headers: h, body: raw ?? (body === undefined ? undefined : JSON.stringify(body)) });
  const text = await res.text(); let json; try { json = JSON.parse(text); } catch { /* not JSON */ }
  return { status: res.status, json, text };
}
const login = async (email, password) => (await call('POST', '/v1/auth/login', { body: { email, password } })).json?.accessToken;

// ---- setup: a manager, a customer, a product with stock, three pending orders ----
const run = randomUUID().slice(0, 8);
const customer = { email: `lab8-${run}@x.test`, password: 'correct horse battery' };
const manager = await login(values['manager-email'], values['manager-password']);
if (!manager) { console.error(`cannot log in as ${values['manager-email']}; seed the manager first`); process.exit(2); }
await call('POST', '/v1/auth/register', { body: customer });
const customerToken = await login(customer.email, customer.password);
const product = await call('POST', '/v1/products', { token: manager, body: { sku: `LAB8-${run}`, name: 'Lab 8 product', priceMinor: 100 } });
const productId = product.json?.id;
await call('POST', `/v1/products/${productId}/movements`, { token: manager, body: { delta: 10, reason: 'receipt' } });
let orders = values.orders ? values.orders.split(',') : [];
if (orders.length !== 3) {
  orders = [];
  for (let i = 0; i < 3; i++) orders.push((await call('POST', '/v1/orders', { token: customerToken, headers: { 'idempotency-key': randomUUID() }, body: { items: [{ productId, quantity: 1 }] } })).json?.id);
}
if (orders.some((o) => !o)) { console.error('could not create three pending orders'); process.exit(2); }

// ---- the earlier scripts, as child processes (the rate-limit one runs last: it fills the login counters) ----
const env = { ...process.env, ALLOWED_ORIGIN: values['allowed-origin'], CHECK_EMAIL: customer.email, CHECK_PASSWORD: customer.password, WEBHOOK_SECRET: values['webhook-secret'], SLOW_WAIT_MS: values['slow-wait-ms'] };
const steps = [
  ['Day 64 basics (headers, 404 shape, body and page limits)', 'scripts/audit-basics.mjs', [BASE]],
  ['Day 65 injection payloads', 'scripts/injection-check.mjs', [BASE]],
  ['Day 66 CORS, security headers, CSRF', 'scripts/web-security-check.mjs', [BASE]],
  ['Day 69 webhook simulator', 'scripts/webhook-sim.mjs', [...orders, BASE]],
  ['Day 67 limits (login throttle, 413, 431, slow headers)', 'scripts/limits-check.mjs', [BASE]],
];
for (const [name, script, args] of steps) {
  if (!existsSync(script)) { record(false, name, `${script} not found`); continue; }
  const r = spawnSync(process.execPath, [script, ...args], { env, encoding: 'utf8' });
  const tail = (r.stdout + r.stderr).trim().split('\n').slice(-1)[0];
  record(r.status === 0, name, tail);
  if (r.status !== 0) console.log((r.stdout + r.stderr).split('\n').filter((l) => l.startsWith('FAIL')).map((l) => '      ' + l).join('\n'));
}

// ---- checks that need a manager (Day 68) ----
for (const url of ['http://169.254.169.254/latest/meta-data/', 'http://127.0.0.1:3000/v1/health/live', 'file:///etc/passwd', 'http://[::1]/']) {
  const r = await call('POST', `/v1/products/${productId}/image-from-url`, { token: manager, body: { url } });
  record(r.status === 422, `image-from-url refuses ${url}`, `status ${r.status}`);
}
const asCustomer = await call('POST', `/v1/products/${productId}/image-from-url`, { token: customerToken, body: { url: 'https://example.com/a.png' } });
record(asCustomer.status === 403, 'image-from-url needs the manager role', `status ${asCustomer.status}`);
const put = (bytes) => fetch(`${BASE}/v1/products/${productId}/image`, { method: 'PUT', headers: { authorization: `Bearer ${manager}`, 'content-type': 'application/octet-stream' }, body: bytes });
record((await put(Buffer.from('<script>alert(1)</script>'))).status === 415, 'upload: HTML bytes are refused (415)');
record((await put(Buffer.alloc(2_000_000, 1))).status === 413, 'upload: 2 MB body is refused (413)');
const png = await put(Buffer.concat([Buffer.from('89504e470d0a1a0a', 'hex'), Buffer.from('lab8')]));
record(png.status === 201 && png.headers.get('x-content-type-options') === 'nosniff', 'upload: PNG bytes accepted, nosniff set', `status ${png.status}`);

// ---- the written audit and the dependency gate ----
const findings = existsSync('docs/security-findings.md') ? readFileSync('docs/security-findings.md', 'utf8') : '';
const rows = findings.split('\n').filter((l) => /^\| F\d+/.test(l));
record(rows.length >= 10, `docs/security-findings.md has at least 10 findings (found ${rows.length})`);
record(rows.length > 0 && rows.every((l) => l.split('|').filter((c) => c.trim()).length >= 6), 'every finding row has OWASP item, evidence, severity, owner and fix columns');
const pkg = existsSync('package.json') ? JSON.parse(readFileSync('package.json', 'utf8')) : {};
if (pkg.scripts?.audit) { const a = spawnSync('npm', ['run', 'audit', '--silent'], { encoding: 'utf8', shell: process.platform === 'win32' }); record(a.status === 0, '`npm run audit` passes (or every finding is accepted in the findings list)', 'exit ' + a.status); }
else record(false, 'package.json has an "audit" script', 'add: npm audit --audit-level=high --omit=dev');

const failed = results.filter((r) => !r).length;
console.log(`\n${results.length - failed}/${results.length} passed`);
process.exit(failed ? 1 : 0);
```

**Run it:**

```bash
npm run dev &                                                                # with the environment above
node --import tsx scripts/seed-manager.ts                                    # manager@x.test (Day 63)
node scripts/lab8-check.mjs --slow-wait-ms 20000                             # 16/16 passed
```

**Other checks:**

```bash
node scripts/lab7-check.mjs --grace 2                                        # Lab 7 still passes (login limiter raised for the run)
npm audit --audit-level=high --omit=dev; echo "exit $?"                      # 0, or every finding is written down with a decision
grep -c '^| F' docs/security-findings.md                                     # at least 10
grep -rn "RawUnsafe" src | grep '\${' | wc -l                                # 0
```

Commit: `git add . && git commit -m "day-070: lab 8 complete"`.

> I syntax-checked this script and exercised its plumbing against a small stand-in server with stub scripts: with five stub child scripts that exit 0 and a stand-in server for login, products, orders, image-from-url and the upload route it printed `16/16 passed`; after I removed one child script and the findings file it reported both failures (`14/16`). Four of the five real child scripts (`audit-basics`, `injection-check`, `web-security-check`, `webhook-sim`) were run against their own stand-in servers on their days; `limits-check.mjs` was only syntax-checked (its building blocks were measured separately). The **combined** run against a full Stockroom has not been done (see `PROGRESS.md`).

## Mock interview: mid-level, Phase 3 security (about 30 minutes)

Rules: no notes, speak, 30–90 seconds per answer, the interviewer interrupts with the follow-up. Score each 0–2. **28 or more of 40 is a pass.**

1. [J] What is the difference between hashing, encrypting and encoding? Which one is right for passwords, and why?
2. [M] Which hash would you choose for passwords and how do you migrate users from an older hash?
3. [M] Sessions or JWTs for a browser app and a mobile app? Defend your choice and say how each is revoked.
4. [M] List what a JWT verifier must check, and the attacks that skipping each check allows.
5. [M] Explain refresh-token rotation and reuse detection. What does a stolen refresh token let an attacker do, and when?
6. [M] Walk through the OAuth 2.0 authorization code flow with PKCE. What do `state` and `nonce` protect?
7. [M] What is BOLA, why is it the number-one API risk, and how do you fix and test it?
8. [M] A teammate says "UUIDs make our ids unguessable, so we do not need ownership checks". Respond.
9. [M] Explain SQL injection precisely, including the cases parameters do not cover.
10. [M] What is operator injection and prototype pollution, and how does one schema library call stop both?
11. [M] Explain CORS to a colleague who thinks it protects the API. When do you need CSRF protection?
12. [M] Design login throttling that stops brute force and credential stuffing without letting an attacker lock users out.
13. [M] What timeouts and limits does an internet-facing Node server need, and what attack does each one stop?
14. [M] How do you prevent SSRF in an "import image from URL" feature?
15. [M] How do you safely accept and serve file uploads?
16. [M] How do you verify a webhook, and how do you make its handler safe against retries and duplicates?
17. [S] How do you keep secrets out of a repository, a container image and the logs? What do you do the day a secret leaks?
18. [S] Code reading: what is wrong with this service?

```ts
app.use(cors({ origin: true, credentials: true }));

app.post('/api/login', async (req, res) => {
  const user = await prisma.user.findFirst({ where: { email: req.body.email, password: req.body.password } });
  if (!user) return res.status(404).json({ error: 'No such user' });
  res.cookie('token', jwt.sign({ id: user.id, role: user.role }, 'secret'));
  res.json(user);
});

app.get('/api/invoices/:id', async (req, res) => {
  const rows = await prisma.$queryRawUnsafe(`SELECT * FROM invoices WHERE id = '${req.params.id}'`);
  res.json(rows[0]);
});
```

19. [S] Scenario: "A penetration test reports that any logged-in customer can download any other customer's invoice by changing the id in the URL. Fix it, prove it is fixed, and make sure it cannot come back."
20. [S] Scenario: "A database backup was found on a public storage bucket. What did the attacker get from the `users`, `refresh_tokens` and `api_keys` tables, and what do you do in the first hour?"

<details>
<summary>Model answers</summary>

1. **Encoding** (Base64, URL encoding) is a reversible representation with no secrecy. **Encryption** is reversible with a key: confidentiality for data you must read back. **Hashing** is one-way: you can check a candidate but not recover the input. Passwords need a **slow, salted password hash** (argon2id, bcrypt, scrypt) because the service only ever has to verify; with encryption, a breach that gets the table usually gets the key too, and a fast hash such as SHA-256 can be guessed at hundreds of thousands of passwords per second per core.
2. **argon2id** with parameters at or above the current OWASP minimums, tuned to roughly 50–250 ms on production hardware; bcrypt (cost 12 or more, 72-byte limit) is acceptable and common. Store the encoded string (algorithm, parameters, salt, hash). Migrate on login: verify against the old hash, then rehash with the new parameters (`needsRehash`) and store. Unknown email: verify against a dummy hash so timing and responses stay uniform. Optional pepper in a secret store.
3. Browser apps on one site: **cookie sessions** (server-side store, `HttpOnly`, `Secure`, `SameSite`, CSRF protection, instant revocation by deleting the session). Mobile and third-party clients: **short-lived access tokens** (JWT) plus rotating opaque refresh tokens, revoked by family and by short expiry. JWTs are stateless and cannot be revoked before expiry without a denylist or version check, which is why the lifetime is 5–15 minutes. Mixed systems can use both. State where each credential is stored (cookie jar versus memory or secure storage) and the matching threat (CSRF versus XSS).
4. Signature with the **pinned algorithm** (rejects `alg: none` and RS-to-HS confusion), `exp` (and `nbf`) with small clock tolerance, `iss`, `aud` (otherwise a token for another service is accepted), required claims, key selection by `kid` from a trusted JWKS only, a sensible maximum lifetime. Also treat claims as stale: re-read the role from the database for sensitive actions.
5. Each refresh returns a new refresh token and invalidates the old one, within a **family**. If an already-rotated token is presented again, someone has a copy: revoke the whole family and force login. A stolen refresh token gives access until it is used (then the thief or the user triggers detection) or until its idle or absolute lifetime ends; a short grace window absorbs two tabs refreshing together at the cost of a small replay window. Store only a hash of the token.
6. The client sends the user to the provider with `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge` (PKCE) and, for OIDC, `nonce`. The user authenticates; the provider redirects back with `code` and `state`. The client checks `state`, then exchanges `code` plus the `code_verifier` for tokens. **`state`** binds the response to this browser session (CSRF on the callback). **PKCE** proves the party redeeming the code started the flow (stops code interception). **`nonce`** binds the ID token to the request (replay). Validate the ID token like any JWT; key identities on `(iss, sub)`, not on e-mail.
7. **Broken Object Level Authorization**: the caller changes an id and reaches another user's object. It is common, easy to exploit, and invisible to scanners because every request is valid. Fix: put the ownership condition into the data query (`WHERE id = $1 AND customer_id = $2`), on lists and writes too, return `404` for foreign objects. Test with two users and a generated role-by-route matrix.
8. Ids leak (URLs, logs, e-mails, other endpoints, referrer headers), so unguessability is not authorization. UUIDs reduce enumeration but anyone who sees an id can use it. Ownership must be enforced on the server for every object access.
9. Untrusted input becomes SQL syntax because it is concatenated into the statement. Parameterized queries send values separately. Parameters do not cover identifiers, sort direction or SQL fragments (use an allowlist mapping), `LIKE` wildcards in user text (escape `%`, `_`, `\`), or the meaning of a value; `$queryRawUnsafe` with a template literal and `Prisma.raw(userInput)` reintroduce the bug. Add least-privilege roles, generic errors, and statement timeouts.
10. **Operator injection**: an object where a string was expected (`{"$ne": null}`, Prisma's `{ not: '' }`) changes the filter's meaning. **Prototype pollution**: `__proto__` or `constructor.prototype` keys written through a recursive merge change every object. A **strict Zod schema** (`z.string()` fields, `.strict()` objects) rejects both: wrong types fail with `invalid_type` and unknown keys with `unrecognized_keys`.
11. CORS is a browser rule that relaxes the same-origin policy for reading responses; the request still reaches the server, and non-browser clients ignore it, so it is not access control. CSRF is the separate problem that a hostile page can make the visitor's browser send authenticated requests with ambient credentials. Needed for cookie (or Basic) authentication on state-changing routes; not for bearer tokens added by JavaScript. Layers: `SameSite`, `Sec-Fetch-Site`, `Origin` allowlist, a header token, no state change on `GET`.
12. Count IP, account and (IP, account) pair together in one atomic Redis script, incrementing only when all are under their limits; pair limit small (the real throttle), IP medium, account a high ceiling that alerts instead of locking; `429` with `Retry-After`; progressive delay or a challenge rather than permanent lockout; uniform responses and a dummy hash; fail closed when the limiter is down; breached-password screening, MFA and global failure-rate alerts for stuffing and spraying.
13. `headersTimeout` and `requestTimeout` (slowloris and slow-body), `keepAliveTimeout` above the load balancer's idle timeout (avoid `502`s), body limits per route (memory), `maxHeaderSize` (header floods, `431`), page-size and array maxima (CPU and memory), per-request deadlines with abort signals plus database `statement_timeout` (runaway work), outbound call timeouts, concurrency limits around expensive work, and rate limits at the proxy and in the app.
14. Prefer an allowlist of hosts; otherwise allow only `https` on port 443, no credentials in the URL, resolve the name and refuse if any address is in a private, loopback, link-local, CGNAT or mapped range, connect to the address you checked (the `lookup` hook) to defeat rebinding, re-validate every redirect (or disable redirects), cap time and bytes, allow only expected content types, return one generic error, and add network egress rules and metadata-service hardening. Run it from a service with minimal network reach.
15. Limit size while reading; detect the type from the bytes against a short list; generate the stored name; store outside the web root or in object storage; never trust `Content-Type`, the extension or the client's file name; serve with a fixed type, `nosniff` and `Content-Disposition` where possible, from a separate origin if browsers render it; re-encode images (polyglots); scan for malware when files are shared; authorize file reads; use exclusive creation to avoid overwrites; resolve and prefix-check any path built from input.
16. Verify on the **raw bytes**: `HMAC-SHA256(secret, timestamp + '.' + rawBody)` in constant time, with a 5-minute tolerance and two accepted secrets for rotation; then validate the payload. Idempotency: a table with the event id as primary key (`ON CONFLICT DO NOTHING`) and a conditional state change (`WHERE status = 'pending'`) in one transaction; duplicates and ignored types get `200`, bad signatures `401`, transient failures `5xx` (retry); respond fast and enqueue heavy work after commit; plan for out-of-order events, anomalies, and a reconciliation job against the provider's records.
17. Repository: `.gitignore` for `.env`, `.env.example` with fake values, a secret scanner in the pre-commit hook and CI, push protection. Images: secrets injected at runtime (environment or a secret manager), not in `ENV`, build args or layers; multi-stage builds that do not copy `.env`. Logs: redact known paths (`authorization`, `cookie`, tokens, passwords, `X-User-Info`), do not log bodies wholesale, no secrets in URLs or free-text messages. On a leak: **rotate first** (assume compromise), revoke dependent tokens and sessions, find the exposure window in access logs, remove from history only as a second step (the old value is already public), notify as required, and add the control that would have prevented it.
18. (a) CORS reflects any origin **with credentials**: any site can read authenticated responses. (b) The body is not validated: `email`/`password` can be operator objects (`{"not": ""}`) that match a user; `password` is compared as **plaintext** (should be a password hash verified with argon2). (c) `404 'No such user'` for unknown accounts versus another answer for wrong passwords leaks which emails exist; use one uniform `401`. (d) JWT with a **hard-coded weak secret**, no `exp`, no algorithm or `aud` pinning, and the role baked into a long-lived token. (e) The cookie lacks `HttpOnly`, `Secure`, `SameSite`; with a cookie there is no CSRF protection. (f) `res.json(user)` returns the whole record, including the password or hash (BOPLA). (g) No rate limiting on login. (h) `$queryRawUnsafe` with a template literal is **SQL injection**; `SELECT *` returns every column; and there is **no ownership check** (BOLA): any caller can read any invoice by id. (i) `rows[0]` undefined returns an empty `200` instead of `404`; no error handling or generic error shape.
19. Reproduce first with a test: two customers, A reads B's invoice (currently `200`). Fix at the data layer: `WHERE id = $1 AND customer_id = $2` (managers by role), `404` for foreign and missing ids identically, on the detail, list, download and any export path. Search for every route that takes an invoice id (inventory). Prove it: the same test now expects `404`, plus an authorization matrix over roles and routes in CI with a case per object route using two tenants, and a code review rule that object routes require the policy helper. Add logging of denied attempts and an alert on enumeration patterns (many `404`s from one user). Check whether the bug was exploited using access logs, and notify if customer data was exposed.
20. `users`: argon2id hashes (offline cracking, cost depends on the parameters, weak passwords fall first; unique salts stop shared cracking), e-mails and any personal data. `refresh_tokens`: only SHA-256 hashes of 256-bit random tokens, which cannot be reversed or guessed, so they are not usable directly (rows and metadata still leak who logged in when). `api_keys`: hashes of high-entropy secrets plus key ids, owners and scopes (not usable as keys). First hour: confirm and close the exposure (make the bucket private, rotate its credentials), assess what the backup contained and its date, rotate everything that is **not** only hashed (database passwords, signing keys, third-party API keys, the pepper if it was in the backup), revoke all refresh tokens and sessions and force password resets for accounts with weak or old hashes, check access logs of the bucket for downloads, start the incident and notification process, and afterwards add backup encryption, access controls, and a scanner for public storage.

</details>

## Self-assessment

- [ ] I can explain why each Week 10 control exists and name the attack it stops (the list at the top).
- [ ] The Lab 8 checker passes, and I have seen each of its checks fail when I deliberately broke the matching code (reflect the origin, skip the CSRF token, concatenate SQL, follow a redirect without re-checking, parse the webhook body before verifying).
- [ ] `docs/security-findings.md` has at least ten findings with evidence, severity, owner and a decision, including the Zod advisory.
- [ ] I can say which controls live in code and which belong to the proxy, gateway or network (limits, TLS, egress, WAF) and what I would ask the platform team to confirm.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] I scored 28 or more of 40 in the mock interview.
- [ ] No script, test or log prints a real token, password, key or webhook secret.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Phase 3 overview](../README.md), then [Day 71: the test pyramid and Vitest](../../phase-4-production-quality/week-11/day-071-test-pyramid-vitest.md).
