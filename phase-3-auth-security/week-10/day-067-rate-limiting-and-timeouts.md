# Day 67: Rate limiting, brute-force protection, size limits and slow clients

**Day 67 · Phase 3: Authentication and security · Week 10 · Level: Mid**

## Goal

By the end of today you can:

- design **brute-force and credential-stuffing protection** for a login route: which keys to count (IP, account, both), what to do when a limit is hit, and why a naive lockout becomes a denial-of-service tool;
- set **size limits** on every kind of input (JSON, URL-encoded, raw, headers, uploads) and say what status each violation returns;
- configure Node's HTTP **timeouts** (`headersTimeout`, `requestTimeout`, `keepAliveTimeout`) against slow-client attacks, and add **per-request deadlines** that actually stop work.

## Recall (10 min)

1. (Day 54) In a fixed-window limiter, what is its boundary weakness, and why is the increment-then-expire step done in one Lua script?
2. (Day 17) Behind a reverse proxy, what does `req.ip` contain without `trust proxy`, and why does it break per-IP limits?
3. (Day 22) What does `express.json()` do with a body larger than its `limit`, and which status code does the client see?

<details>
<summary>Answers</summary>

1. A client can send the limit just before a window ends and again just after it starts, getting up to twice the limit in a short span. The Lua script makes `INCR` and `EXPIRE` atomic, so a crash between them cannot leave a counter with no expiry.
2. The address of the proxy (the TCP peer), so every client shares one counter and one abuser blocks everybody. With `trust proxy` set to the right number of hops, Express reads the client address from `X-Forwarded-For`.
3. It stops reading and raises an error with `status: 413` (`type: 'entity.too.large'`); your error handler must map it to a `413` envelope. The default limit is `100kb`.

</details>

## Concept (25 min)

> Measured today: Node 22.20 HTTP server defaults and attack behaviour with raw TCP clients (`net`), Express 5.3 body-limit errors, a request deadline with and without an `AbortSignal`, an in-memory simulation of three login-limiting policies against three attacks, and a Lua multi-key limiter on `ioredis-mock` (not a real Redis server). Day 54 built the Redis limiter itself; Day 101 compares algorithms. Today is about **what to count and what to refuse**.

### Why limit anything

Without limits one caller can spend all your CPU, database connections, bandwidth or money (OWASP API4, Day 64), guess passwords at the speed of your hardware (Day 57's timings: about 19 ms per argon2id hash means one core can *verify* 50 guesses a second, which is also what an attacker can force you to spend), or hold connections open until the server has none left. A limit turns an unbounded cost into a bounded one. Limits come in four families, and a service needs all four:

| Family | Question it answers | Example |
| --- | --- | --- |
| **Rate** | how many requests per time per caller? | 5 login attempts per minute |
| **Size** | how large may one request be? | JSON body at most 100 kB |
| **Time** | how long may one request or connection take? | headers within 10 s, a request within 30 s |
| **Concurrency** | how many at once? | 200 in-flight requests per process, 3 exports per user |

### Brute force, credential stuffing, password spraying

| Attack | Pattern | What stops it |
| --- | --- | --- |
| **Brute force** | one account, many passwords | per-account and per-pair limits |
| **Credential stuffing** | many accounts, one leaked password each (from other sites' breaches) | per-IP limits, breached-password checks, MFA, bot detection |
| **Password spraying** | many accounts, a few common passwords each, slowly | per-IP and global failure-rate monitoring, MFA |
| **Distributed (botnet)** | any of the above from thousands of IPs | per-account ceilings, step-up (challenge) on risk, MFA |

No single counter covers all four. I simulated three policies against three attacks (counters in memory; a request counts when it reaches the password check; limits per window) and also asked whether the real user could still log in after an attacker hammered her account:

| Policy | A: 1 IP, 1 account, 1000 guesses | B: 200 IPs, 1 account (botnet) | C: 1 IP, 500 accounts (stuffing) | D: attacker hammers `ana` from his IP; can ana log in from hers? |
| --- | --- | --- | --- | --- |
| per IP only (10) | 10 reach the check | **1000** (no limit works) | 10 | yes |
| per account only (5) | 5 | 5 | **1000** (each account is under 5) | **no** (locked out) |
| IP 20 + account 5 + pair 5 | 5 | 5 | 20 | **no** (locked out) |
| IP 20 + **account 50** + **pair 5** | 5 | 50 | 20 | **yes** |

Lessons from the table:

1. **Count several keys at once.** Per-IP stops one machine, per-account stops a botnet from focusing on one victim, per-**pair** (IP + account) stops a single client from guessing at one account.
2. **A hard per-account lockout is a denial-of-service weapon.** If five wrong passwords lock the account for 15 minutes, anyone can lock anyone out forever by repeating it. The fourth policy keeps a *high* per-account ceiling (50 per window) as a backstop and uses the *pair* limit (5) for the real throttle, so the attacker's own IP is blocked long before the victim's account is.
3. **Only attempts that pass all limits should increment the counters.** If blocked requests also bump the account counter, the attacker pushes it to the ceiling with requests that were refused anyway. In the Lua script below, all keys are checked first and incremented only when every one is under its limit; after an attacker hammered `ana` from one IP, the account counter was 5 (his allowed attempts) plus 1 from another IP, not 200.
4. **No counter replaces the other defenses.** Slow hashing (Day 57), uniform responses and timings (Day 57), MFA, breached-password rejection, and anomaly alerts ("failed logins per minute across the service") all belong in the design. Prefer **progressive delay** (each failure doubles the wait) or a **challenge** (CAPTCHA, e-mail confirmation) over permanent lockout; notify the user of repeated failures.

What to return: `429 Too Many Requests` with `Retry-After` (seconds) and the usual error envelope (`RATE_LIMITED`). For login, return the **same** response whether the account exists or not (Day 57), and do not reveal which limit fired. Log the key and limit that fired (not the password).

**Which IP?** Behind a proxy, `req.ip` is correct only with the right `trust proxy` setting (Day 17); trusting too many hops lets a client send `X-Forwarded-For: <random>` and get a new counter on every request. Clients behind one corporate NAT or mobile carrier share an address, which is another reason not to rely on IP alone.

**Failure policy** (Day 54): when Redis is down, a general API limiter fails open (log, alert) and the login limiter fails closed or falls back to a conservative in-process limiter, because without it brute force is free.

### Where limits live

Put coarse limits as close to the edge as possible: the reverse proxy or gateway rejects floods before Node spends anything. The application adds the limits that need identity: per user, per API key, per action (login, password reset, order creation, export). A per-process in-memory counter is only correct for one instance (with N instances the real limit is N times higher); use Redis (Day 54) for shared counters.

### Size limits: every input has a ceiling

| Input | Where | Behaviour measured (Node 22 + Express 5) |
| --- | --- | --- |
| JSON body | `express.json({ limit: '100kb' })`, default `100kb` | a 5 KB body against a `1kb` limit: **`413`**, connection closed after 11 ms |
| URL-encoded body | `express.urlencoded({ extended: false, limit })` | same family; `parameterLimit` (default 1000) caps the number of fields |
| Raw body (webhooks) | `express.raw({ type: 'application/json', limit: '1mb' })` | set a limit for each raw route (Day 69) |
| Request line plus headers | Node `maxHeaderSize`, default **16384** bytes (`--max-http-header-size`) | a 20 KB header value: **`431 Request Header Fields Too Large`** in 3 ms |
| Number of headers | `server.maxHeadersCount` (default `null`: no separate cap; `maxHeaderSize` bounds the total) | |
| File uploads | the upload library's limits (Day 68) | per-file size, number of files, field size |
| Query string / URL | covered by `maxHeaderSize` (the request line is in the header block) | |
| Array lengths and nested depth | your Zod schema (`z.array(...).max(100)`) | the body limit does not bound CPU: 100 kB of `[[[[…]]]]` can be expensive |
| Response size | pagination caps, export streaming (Day 55) | the limit is on you |

Set a **small default** (for example `100kb`) and raise it for the one route that needs more (an import endpoint with `limit: '5mb'`), mounted on that route only. Check `Content-Length` early where you can: rejecting before reading a body is cheaper, but `Content-Length` can be absent (chunked) or a lie, so the parser's streaming limit is the real guard.

### Slow-client attacks

A **slow** attack keeps connections open with little traffic, so a handful of attacking machines can exhaust a server's connection slots or file descriptors.

- **Slowloris**: the client sends request headers one line at a time and never finishes, holding the connection and a server slot.
- **Slow POST (R-U-D-Y)**: the headers are complete, the body arrives a few bytes at a time.
- **Idle connections**: a client connects and says nothing.

Node's `http.Server` has timeouts for each; know the defaults (Node 22.20, printed from a server instance):

| Property | Default | Meaning |
| --- | --- | --- |
| `headersTimeout` | `60000` ms | the time allowed to receive **all headers** of a request |
| `requestTimeout` | `300000` ms | the time allowed to receive the **entire request** (headers + body); `0` disables |
| `keepAliveTimeout` | `5000` ms | how long an idle keep-alive socket is kept (a reverse proxy with a longer idle timeout than this causes sporadic `502`s) |
| `timeout` | `0` | socket inactivity timeout (disabled) |
| `maxRequestsPerSocket` | `0` | unlimited requests per connection |
| `connectionsCheckingInterval` | `30000` ms | how often Node checks for expired requests/headers |
| `maxHeaderSize` | `16384` bytes | headers larger than this get `431` |

I lowered `headersTimeout` to 1 s, `requestTimeout` to 2 s and the check interval to 0.2 s and attacked with raw sockets:

| Attack | Result |
| --- | --- |
| headers dripped one line per 400 ms, never finished | connection closed after **1211 ms**, no response |
| headers fast, body dripped (a piece every 700 ms) | `408 Request Timeout` after **2040 ms** |
| connect and send nothing | `408 Request Timeout` after 1218 ms |

With the defaults the same attacks would hold a connection for 60 s and 300 s respectively. A typical hardening for an API server is `headersTimeout` 10–15 s, `requestTimeout` 30–60 s (more for upload routes: handle them on a separate server or raise deliberately), plus limits at the proxy (many proxies already implement their own client header/body timeouts). Note the interplay: `headersTimeout` must be lower than `requestTimeout`, and with a proxy, the proxy's `keepAliveTimeout` must be shorter than Node's.

```ts
const server = app.listen(config.port);
server.headersTimeout = 15_000;
server.requestTimeout = 60_000;
server.keepAliveTimeout = 65_000;            // longer than the load balancer's idle timeout (commonly 60 s); verify yours
server.maxRequestsPerSocket = 1000;          // recycle connections now and then
```

Day 83 returns to these three settings behind a load balancer.

> Verify: the interplay of `headersTimeout`, `keepAliveTimeout` and your load balancer's idle timeout (for example an AWS ALB idle timeout is 60 s by default) for your deployment.

### Request deadlines: a timeout must stop the work

A server-level timeout protects against slow *clients*. A slow *handler* (a database query, an upstream call) needs its own **deadline**, and the important question is whether the work stops when the deadline passes. I wrote a middleware that answers `503 REQUEST_TIMEOUT` after 300 ms and tried two handlers that each do ten 100 ms steps:

| Handler | Client saw | Work done |
| --- | --- | --- |
| naive (ignores the deadline) | `503` after 300 ms | **10 of 10 steps still ran** (the server kept working for a response nobody would read) |
| abortable (`sleep(100, undefined, { signal: req.signal })`) | `503` after 300 ms | **2 of 10** steps, then aborted |

A response timeout without cancellation hides the problem from the client but keeps the load. Pass an `AbortSignal` to everything that can take time: `fetch(url, { signal })`, `setTimeout` from `node:timers/promises`, `AbortSignal.timeout(ms)` / `AbortSignal.any([...])` for outbound calls, and a database **statement timeout** on the server side (`SET LOCAL statement_timeout` in a transaction, or the role's `statement_timeout`; Day 41), because a query cancelled only in Node still runs in PostgreSQL. Also abort when the **client disconnects** (`res.on('close')` with `!res.writableFinished`): nobody is waiting.

Timeouts need a **budget hierarchy**: the client's timeout > the proxy's > the server's request deadline > the outbound call timeouts > the database statement timeout. Each inner layer should give up *before* the outer one, so the error comes from the layer that knows why.

Finally, **concurrency limits** protect the process: cap in-flight expensive work (a semaphore around exports, a bounded pool for hashing since libuv has four threads, Day 57) and shed load with `503 Retry-After` instead of queueing without bound.

## Code (20 min)

### A multi-key limiter in one Lua script

It extends Day 54's single-key limiter: check **all** keys, increment **all** only if every one is under its limit.

```lua
-- KEYS[i]: counter keys; ARGV[1]: window seconds; ARGV[1+i]: the limit for KEYS[i]
local window = tonumber(ARGV[1])
for i = 1, #KEYS do
  local current = tonumber(redis.call('GET', KEYS[i]) or '0')
  if current >= tonumber(ARGV[i + 1]) then
    return {0, i, redis.call('TTL', KEYS[i])}         -- blocked by key i; seconds until it frees
  end
end
for i = 1, #KEYS do
  local n = redis.call('INCR', KEYS[i])
  if n == 1 then redis.call('EXPIRE', KEYS[i], window) end
end
return {1, 0, 0}
```

```ts
// src/lib/login-throttle.ts
redis.defineCommand('multiLimit', { numberOfKeys: 3, lua: MULTI_LIMIT_LUA });

export async function checkLogin(ip: string, email: string): Promise<{ allowed: boolean; retryAfter: number; blockedBy?: 'ip' | 'account' | 'pair' }> {
  const e = email.toLowerCase().slice(0, 254);
  const [allowed, which, ttl] = await redis.multiLimit(
    `stockroom:v1:rl:login:ip:${ip}`, `stockroom:v1:rl:login:acct:${e}`, `stockroom:v1:rl:login:pair:${ip}|${e}`,
    60, 20, 50, 5,                                  // window 60 s; limits: ip 20, account 50 (a ceiling), pair 5 (the real throttle)
  );
  return allowed === 1 ? { allowed: true, retryAfter: 0 } : { allowed: false, retryAfter: Math.max(ttl, 1), blockedBy: (['ip', 'account', 'pair'] as const)[which - 1] };
}
```

I ran the script on `ioredis-mock` (Lua via the `fengari` interpreter): eight attempts from one IP at one account gave `ok ok ok ok ok BLOCKED BLOCKED BLOCKED`, the blocking key was number 3 (the pair), the TTL was the full 60 s, and a different IP could still try the same account. A real Redis server was not run.

```ts
router.post('/auth/login', express.json({ limit: '4kb' }), async (req, res) => {
  const body = loginBody.parse(req.body);
  const gate = await checkLogin(req.ip!, body.email).catch((err) => { logger.error({ err }, 'login limiter unavailable'); return { allowed: false, retryAfter: 30 }; });   // fail closed
  if (!gate.allowed) { logger.warn({ ip: req.ip, blockedBy: gate.blockedBy }, 'login throttled'); res.set('Retry-After', String(gate.retryAfter)); throw new RateLimitedError(); }
  // … verify password (Day 57) …
});
```

On a successful login, delete the pair counter (`DEL …pair…`) so a legitimate user who mistyped twice starts fresh.

### Size limits per route

```ts
app.use(express.json({ limit: '100kb' }));                                    // the default for the API
app.use(express.urlencoded({ extended: false, limit: '20kb', parameterLimit: 100 }));
router.post('/imports/products', express.json({ limit: '5mb' }), importController);   // an explicit exception on ONE route, mounted before the global parser
```

If a global `express.json()` runs first, the larger per-route parser never sees the body; mount the exception **before** the global parser or exclude the path from it. Map parser errors in the central error handler: `entity.too.large` to `413 PAYLOAD_TOO_LARGE`, `entity.parse.failed` to `400 INVALID_JSON` (Day 64).

### A deadline middleware that cancels

```ts
// src/middlewares/deadline.ts
export const deadline = (ms: number): RequestHandler => (req, res, next) => {
  const controller = new AbortController();
  req.signal = controller.signal;                                          // Express.Request is extended in src/types/express.d.ts (Day 23)
  const timer = setTimeout(() => {
    controller.abort(new DeadlineExceededError());
    if (!res.headersSent) res.status(503).set('Retry-After', '5').json({ error: { code: 'REQUEST_TIMEOUT', message: 'The request took too long', requestId: req.id } });
  }, ms);
  res.on('close', () => { clearTimeout(timer); if (!res.writableFinished) controller.abort(new ClientClosedError()); });
  next();
};
// usage: router.get('/reports/stock', deadline(10_000), handler)  and pass req.signal to fetch, timers and (via statement_timeout) the database
```

Use `503` or `504` consistently for deadlines and document it; `408` is for clients that are slow to send.

### The limits checker

```js
// scripts/limits-check.mjs. Usage: node scripts/limits-check.mjs [baseUrl]
import net from 'node:net';
const BASE = new URL(process.argv[2] ?? 'http://localhost:3000');
let failed = 0;
const ok = (name, cond, extra = '') => { console.log(`${cond ? 'ok  ' : 'FAIL'} ${name}${cond ? '' : '  -> ' + extra}`); if (!cond) failed++; };
const J = { 'content-type': 'application/json' };
const post = (path, body, headers = {}) => fetch(BASE + path, { method: 'POST', headers: { ...J, ...headers }, body: typeof body === 'string' ? body : JSON.stringify(body) });

// 1. rate limit on login: a burst from one client gets 429 with Retry-After, and the body is the usual envelope
const codes = [];
let last;
for (let i = 0; i < 12; i++) { last = await post('/v1/auth/login', { email: 'ratelimit-check@example.test', password: 'wrong' }); codes.push(last.status); }
ok('burst of 12 failed logins ends in 429', codes.includes(429), codes.join(','));
ok('429 carries Retry-After', Number(last.headers.get('retry-after')) > 0, String(last.headers.get('retry-after')));
ok('429 uses the error envelope', (await last.json().catch(() => ({}))).error?.code === 'RATE_LIMITED');
const other = await post('/v1/auth/login', { email: 'someone-else@example.test', password: 'wrong' }, { 'x-forwarded-for': '203.0.113.9' });
ok('another account is not blocked by the first one (pair/account keys)', other.status === 401 || other.status === 422, `status ${other.status}`);

// 2. body limits
const big = await post('/v1/auth/login', { email: 'a@b.co', password: 'x'.repeat(200_000) });
ok('200 kB JSON body -> 413', big.status === 413, `status ${big.status}`);
const huge = await fetch(BASE + '/v1/products', { headers: { 'x-big': 'a'.repeat(20_000) } }).catch((e) => ({ status: 0, err: e.message }));
ok('20 kB header -> 431 (or the connection is refused)', huge.status === 431 || huge.status === 0, `status ${huge.status}`);

// 3. slow clients: a headers-never-finish connection must be dropped within the configured timeout
const t0 = Date.now();
const closedAfter = await new Promise((resolve) => {
  const s = net.connect(Number(BASE.port || 80), BASE.hostname);
  s.on('connect', () => { s.write('GET /v1/health/live HTTP/1.1\r\nHost: x\r\n'); });        // never sends the blank line
  s.on('close', () => resolve(Date.now() - t0));
  setTimeout(() => { s.destroy(); }, Number(process.env.SLOW_WAIT_MS ?? 30_000));
});
ok(`unfinished headers dropped within ${process.env.SLOW_WAIT_MS ?? 30_000} ms (took ${closedAfter} ms)`, closedAfter < Number(process.env.SLOW_WAIT_MS ?? 30_000) - 500, `still open after ${closedAfter} ms; lower headersTimeout`);

console.log(`\n${failed ? 'FAILED' : 'PASSED'}: ${failed} failure(s)`);
process.exit(failed ? 1 : 0);
```

> It has been syntax-checked and exercised only in pieces: the 413, 431, header-drip and 408 behaviours were measured with the raw-socket experiments above; the whole script has not been run against Stockroom. Part 3 needs `headersTimeout` below `SLOW_WAIT_MS` (default 30 s); with Node's 60 s default it will correctly report a failure.

## Build (20 min)

**Goal:** Stockroom's login is throttled by IP, account and pair; every input has a size limit; the server and routes have timeouts that really stop work.

**Steps**

1. Implement `checkLogin` with the multi-key Lua command (reuse your Day 54 `redis` client and key prefix). Wire it into `POST /v1/auth/login` and `POST /v1/auth/session/login`; return `429` with `Retry-After` and `RATE_LIMITED`. Clear the pair key on success. Decide and implement the failure policy (fail closed) for Redis errors.
2. Write `scripts/login-policy-sim.mjs` that reproduces the simulation table with your **real** limiter (or an in-memory twin): scenarios A to D. Compare the numbers with the table; explain any difference in `notes/day-067.md`.
3. Set global body limits (`100kb` JSON, `20kb` URL-encoded), a `4kb` limit on auth routes, and one explicit larger limit on a stub import route. Map `entity.too.large` and `entity.parse.failed` to `413` and `400` in the error handler if you have not already (Day 64).
4. Configure `headersTimeout`, `requestTimeout`, `keepAliveTimeout` and `maxRequestsPerSocket` on the server object returned by `listen`. Put the values in config with sensible defaults.
5. Implement `deadline(ms)`, add `req.signal` to the Express `Request` type, and apply it to the stock report route. Make the report's database access use `statement_timeout` (Day 41). Pass `req.signal` to any outbound `fetch`.
6. **Prove the deadline stops work.** Add a test route (test environment only) that does ten 100 ms steps; show a `503` after the deadline and that the step counter stops near the deadline, then show the counter reaching ten when you remove the signal.
7. **Slow-client experiment.** Write `experiments/slowloris.mjs` that opens 20 raw sockets, each sending one header line every 2 seconds. With default timeouts, count how many are still open after 20 s; set `headersTimeout` to 5 s and repeat. Record both counts in `notes/day-067.md`.
8. Run `scripts/limits-check.mjs`. Save the output as `docs/audit/day-067.txt` and update `docs/security-findings.md`.

**Acceptance criteria**

```bash
for i in $(seq 1 8); do curl -s -o /dev/null -w '%{http_code} ' -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"ana@x.test","password":"wrong"}'; done; echo   # 401 401 401 401 401 429 429 429
curl -si -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"ana@x.test","password":"wrong"}' | grep -i -E '^(HTTP|retry-after)'   # 429 and a positive Retry-After
head -c 200000 /dev/zero | tr '\0' 'a' | curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' --data-binary @-   # 413 (or 400 if the body is rejected first)
node scripts/limits-check.mjs http://localhost:3000        # PASSED (set SLOW_WAIT_MS above your headersTimeout)
node experiments/slowloris.mjs                              # prints open sockets at 20 s: many with defaults, 0 with headersTimeout 5 s
```

<details>
<summary>Solution notes</summary>

- **Why `Retry-After` from TTL.** The Lua script returns the TTL of the blocking key, so the client waits exactly as long as it must. For the pair key this is at most the window.
- **What counts as an attempt.** The simple version counts all attempts that pass the gate, successful or not; deleting the pair counter on success makes a legitimate user's mistakes cheap. A stricter design counts only failures; both are acceptable if documented.
- **Per-account ceiling value.** 50 per minute stops a botnet from making more than 50 guesses per minute at one account (a million-guess dictionary would take two weeks), while a legitimate user's own pair limit is the one they hit first. Alert when an account's ceiling is reached: that is an attack signal.
- **Do not reveal which key blocked.** Log it, do not return it.
- **`requestTimeout` and uploads.** Large uploads over slow connections can legitimately exceed a short `requestTimeout`; raise it deliberately for those routes (a separate listener or a proxy-level exception) rather than disabling it globally.
- **Deadlines and database work.** `req.signal` stops *your* awaiting; only a database-side `statement_timeout` (or `pg_cancel_backend`) stops the query. Use both.
- **Why `server.keepAliveTimeout` above the load balancer's idle timeout.** If the server closes an idle socket the proxy still believes is open, the next request on it fails with a reset, which the proxy reports as `502`.

</details>

## Pitfalls

- **Per-IP limits only** (a botnet walks around them; a NAT punishes everyone behind it), or **per-account lockout only** (a stuffing attack never trips it; an attacker can lock any user).
- **Counting refused requests**, which lets an attacker exhaust a victim's counter.
- **Trusting `X-Forwarded-For` blindly**, or not trusting it at all behind a proxy (Day 17).
- **Leaking which account exists** through different responses, timings or limiter behaviour for unknown emails.
- **In-memory counters with several instances** (the real limit is N times larger) and counters with no expiry.
- **Failing open on login throttling**, or failing closed on the whole API when Redis blips.
- **One global body limit that is huge** "because of one upload route".
- **A response timeout that does not cancel the work**, so a slow query keeps running after the client got `503`.
- **Leaving Node's timeouts at defaults** (60 s headers, 300 s request) on an internet-facing server with no proxy in front.
- **A `keepAliveTimeout` shorter than the proxy's**, causing sporadic `502`s.
- **No concurrency limit** around expensive work (exports, hashing), so ten simultaneous requests starve everything else.
- **Permanent lockouts** with no recovery path, creating support load and a DoS tool.
- **Forgetting that the rate limiter itself costs**: do the cheap checks (size, rate) before the expensive ones (hashing, database).

## Interview corner

**1. [J] What is rate limiting and why use it?**
It caps how many requests a client can make in a period. It protects against brute force, scraping, accidental overload and cost abuse, and keeps the service fair. Typical responses are `429 Too Many Requests` with a `Retry-After` header.
*Follow-up: how do you identify "a client"?* By API key or user id when known, otherwise by IP address (correctly resolved behind proxies), sometimes combined with other keys.

**2. [J] How do you protect a login endpoint from brute force?**
Slow password hashing, rate limiting per IP and per account (and per pair), uniform error responses, progressive delays or challenges instead of permanent lockout, MFA, breached-password checks, and monitoring failed-login rates.
*Follow-up: why not lock the account after five failures?* An attacker could lock out any user at will; throttle the attacker's pair/IP and use a high per-account ceiling with alerts instead.

**3. [M] Difference between credential stuffing and brute force, and how do defenses differ?**
Brute force tries many passwords for one account; stuffing tries known leaked credentials across many accounts, one or two tries each. Per-account limits stop brute force but stuffing stays under them; per-IP limits, breached-password screening, MFA, bot detection and global anomaly alerts address stuffing.
*Follow-up: why can a botnet defeat per-IP limits?* Each IP makes only a few attempts; only account-level ceilings and global signals see the total.

**4. [M] What do `headersTimeout`, `requestTimeout` and `keepAliveTimeout` do in Node's HTTP server?**
`headersTimeout` bounds the time to receive request headers (default 60 s), `requestTimeout` bounds the whole request (default 300 s), `keepAliveTimeout` bounds an idle keep-alive connection (default 5 s). Lower the first two for internet-facing servers to blunt slowloris and slow-body attacks, and keep `keepAliveTimeout` above your load balancer's idle timeout.
*Follow-up: which status does Node send?* `408 Request Timeout` for a slow request; for unfinished headers it may just close the connection.

**5. [M] What is a slowloris attack?**
The attacker opens many connections and sends headers (or bodies) extremely slowly so each connection stays open and occupies resources, until legitimate clients cannot connect. Defenses: short header and request timeouts, connection limits per IP at the proxy, a reverse proxy or CDN that buffers requests, and not relying on a single-process server exposed directly.
*Follow-up: why is Node less exposed than a thread-per-connection server?* Idle sockets cost memory and file descriptors but not threads; the limit is descriptors and the timeouts.

**6. [M] A request times out after 5 seconds in your middleware, but the database query keeps running. Why and how do you fix it?**
Sending the error response does not cancel the awaited work. Use an `AbortSignal` for everything abortable, set a database `statement_timeout`, and abort when the client disconnects; make the deadline hierarchy consistent (inner timeouts shorter than outer ones).
*Follow-up: how would you test it?* A test route that counts completed steps and a deadline shorter than the total; assert the counter stops.

**7. [S] Design rate limiting for a public API with free and paid tiers across ten instances.**
Identify callers by API key (and user), keep counters in Redis with an atomic script (token bucket or sliding window, Day 101), per-tier limits and burst allowances, headers (`Retry-After`, the `RateLimit-*` fields) so clients can adapt, separate stricter limits for expensive routes, a gateway-level coarse limit for floods, fail-open for ordinary routes with alerts and fail-closed for security-sensitive ones, per-key and global concurrency limits, and dashboards of throttled traffic. Test with load tests and clock skew in mind; document limits and `429` handling for clients (exponential backoff with jitter).
*Follow-up: how do you avoid a hot key in Redis?* Shard counters by key, use local pre-limits with periodic synchronization (accepting approximation), or move limiting to the edge.

## In a real codebase

This repository shows the other side of limiting: **outbound** budgets and timeouts, with the **inbound** side left to the platform. The shared gRPC limiter in [src/grpc/rate-limiter.ts](../../../../src/grpc/rate-limiter.ts) enforces the upstream's quota (60 calls per 61 seconds) as a fixed minimum interval between calls, serialized through one promise chain; its header comment states the limitation honestly ("the budget is per process: run only one worker per API key"), the same per-instance caveat as an in-memory counter. Outbound calls carry deadlines: [src/lib/market-maker-http.ts](../../../../src/lib/market-maker-http.ts) passes `AbortSignal.timeout(timeoutMs)` to `fetch` (the cancelling kind of timeout from today's table), and the fipiran and SEBA clients set request timeouts of 60 s and 120 s ([src/lib/fipiran-client.ts](../../../../src/lib/fipiran-client.ts), [src/lib/seba-client.ts](../../../../src/lib/seba-client.ts)), with the SEBA error kinds deciding what is retried.

On the inbound side, [src/server.ts](../../../../src/server.ts) calls `app.listen(config.port, …)` and sets no server timeouts, so Node's defaults apply (60 s for headers, 300 s for a request); a search of `src/` finds no inbound rate limiter, and the only body-size control is `express.json()` with its default 100 kB limit ([src/app.ts](../../../../src/app.ts)). For a service that runs behind an API gateway and serves platform users, that can be the right division of labour (the gateway rejects floods and enforces client limits), but it is an assumption to write down in the findings list, because the gateway's timeouts and limits are not visible in this repository. One more observation from `server.ts`: on `SIGTERM` it calls `server.close()`, which stops accepting new connections but waits for idle keep-alive connections to end, so a shutdown may take as long as `keepAliveTimeout` unless connections are closed explicitly (Day 11 measured this).

## Further reading

- OWASP, "Authentication Cheat Sheet": throttling and lockout sections: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP, "Credential Stuffing Prevention Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html
- Node.js documentation, `http.Server`: `headersTimeout`, `requestTimeout`, `keepAliveTimeout`: https://nodejs.org/api/http.html#class-httpserver
- RFC 6585, section 4: `429 Too Many Requests`: https://www.rfc-editor.org/rfc/rfc6585#section-4
- RFC 9110, section 10.2.3: `Retry-After`: https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3
- Redis documentation, "Rate limiting" patterns: https://redis.io/glossary/rate-limiting/

Next: [Day 68: SSRF, path traversal, uploads, mass assignment and supply chain](day-068-ssrf-traversal-uploads-supply-chain.md)
