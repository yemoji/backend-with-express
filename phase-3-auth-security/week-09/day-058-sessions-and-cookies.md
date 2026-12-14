# Day 58: Sessions and cookies

**Day 58 · Phase 3: Authentication and security · Week 9 · Level: Mid**

## Goal

By the end of today you can:

- read and set every attribute of a `Set-Cookie` header (`HttpOnly`, `Secure`, `SameSite`, `Path`, `Domain`, `Max-Age`, the `__Host-` prefix) and say what each one defends against;
- build session login on `express-session` with a Redis-backed store: regeneration on login, idle and absolute expiry, logout, and "log out everywhere";
- explain session fixation, why a `Secure` cookie can silently never be set behind a proxy, and what a signed cookie does and does not protect.

## Recall (10 min)

1. (Day 54) Why are sessions stored in Redis rather than in each instance's memory, and what is the failure policy when Redis is down?
2. (Day 17) What does `app.set('trust proxy', 1)` change in `req`?
3. (Day 57) What must a login endpoint do when the email does not exist, and why?

<details>
<summary>Answers</summary>

1. So any instance can serve any request (stateless servers) and sessions survive restarts and deploys, with expiry handled by Redis TTLs. If Redis is down nobody can be authenticated, so the policy is fail-closed: answer `503`, never treat an unverifiable session as a valid one.
2. Express believes the first proxy hop's `X-Forwarded-*` headers: `req.ip` becomes the client address, `req.protocol` follows `X-Forwarded-Proto` (so `req.secure` is true behind a TLS-terminating proxy) and `req.host` follows `X-Forwarded-Host`.
3. Verify the supplied password against a dummy hash made with the same cost and fail with the same status and message as for a wrong password, so neither the answer nor the response time reveals which emails exist.

</details>

## Concept (25 min)

> Everything below marked "measured" was run against Express 5.3 with `express-session` 1.19, `connect-redis` 11 and `ioredis-mock` 9 (command semantics only, not real Redis timing). Browser behavior (`SameSite` defaults, third-party cookie blocking) is described from documentation: see the `> Verify:` notes.

### Cookies: what the browser actually does

HTTP is stateless (Day 1). A **cookie** is how a server asks the browser to send a small value back on later requests. The server sends `Set-Cookie: name=value; attributes`; the browser stores it and attaches `Cookie: name=value` to every matching request, **automatically**, with no JavaScript involved. That last property is both the reason cookie sessions are convenient and the reason they need CSRF protection (Day 66).

```text
Set-Cookie: sid=s%3AvSE8zDOQUceYO-ILuHdmCjEyAeMQGvjc.myevxofQ…; Path=/; Expires=Thu, 10 Dec 2026 17:16:57 GMT; HttpOnly; SameSite=Lax
```

(That is a real header from my run; with `secure: true` and a TLS connection it also carries `Secure`.)

| Attribute | Meaning | Defends against / notes |
| --- | --- | --- |
| `HttpOnly` | JavaScript cannot read it (`document.cookie` hides it) | An XSS payload cannot steal the session id (it can still *use* the session by sending requests from the page) |
| `Secure` | Only sent over HTTPS | Sniffing on plain HTTP. Most browsers accept `Secure` cookies from `http://localhost` (not all do) |
| `SameSite=Strict` | Sent only for same-site requests | Strongest CSRF defense; a link from another site arrives *without* the cookie, so the user looks logged out on the first click |
| `SameSite=Lax` | Also sent on top-level navigations that use safe methods (`GET`) | Blocks most CSRF `POST`s; the usual default for sessions |
| `SameSite=None` | Sent on cross-site requests; requires `Secure` | Needed for embedded or cross-site apps; opens CSRF, so add tokens |
| `Path` | Only for URLs under this path | Not a security boundary (same origin can read other paths via an iframe) |
| `Domain` | If set, also sent to subdomains | Omit it: a host-only cookie goes to that exact host. Setting `Domain=example.com` exposes the cookie to every subdomain |
| `Max-Age` / `Expires` | Lifetime. Neither = **session cookie** (until the browser closes, which modern browsers often restore) | `Max-Age` wins when both are present |
| `__Host-` name prefix | Browser enforces: `Secure`, `Path=/`, and **no** `Domain` | Prevents a sibling subdomain from overwriting or shadowing the cookie. > Verify: `__Host-` and `Partitioned` (CHIPS) support in the browsers you target |

Facts to keep in mind: a cookie is limited to roughly 4 KB; browsers cap how many a site may set; **the client controls everything it sends back**, so a cookie is untrusted input like any other header; and "same-site" is decided by the registrable domain (scheme and port are ignored for the site check; origin is stricter), which is why `SameSite` and CORS (Day 66) are different mechanisms.

### What a session is, and what the cookie holds

A **session** is server-side state keyed by an unguessable id; the cookie carries only that id (Day 54 designed the Redis layout). The server looks the id up on each request and, if found, knows who the user is. Compared with tokens that carry the identity themselves (JWT, Day 59), a session gives you **instant revocation** (delete the key) and tiny cookies, and costs a store lookup per request and a shared store between instances.

### `express-session` in practice

```ts
app.use(session({
  store,                                  // where sessions live (Redis; the default MemoryStore leaks memory and is single-process)
  name: 'sid',                            // cookie name (the default 'connect.sid' advertises the stack)
  secret: ['current-secret', 'previous-secret'],   // signs the cookie; the first signs, all verify (rotation)
  resave: false,                          // do not re-save an unmodified session
  saveUninitialized: false,               // do not create or set a cookie for a session nobody wrote to
  rolling: false,                         // true = send a fresh Set-Cookie (and so a new expiry) on every response
  cookie: { httpOnly: true, secure: true, sameSite: 'lax', maxAge: 30 * 60 * 1000 },
}));
```

What I measured:

1. **`saveUninitialized: false`**: an anonymous `GET` created no cookie and no Redis key; the cookie and the key appeared only after the handler wrote to `req.session`. With `true` every visitor (including bots and health checks) creates a Redis entry: a cheap way to fill your store.
2. **The cookie value is `s:<id>.<hmac>`**, URL-encoded. The HMAC (keyed with `secret`) makes the cookie **tamper-evident**: when I changed the last characters, the server ignored the cookie and started a new session. It is *signed, not encrypted*: the id is visible. The security of a session rests on the id being **long, random and unguessable** (128+ bits; `express-session` uses a 24-byte random id by default), not on the signature. The signature stops forged or tampered ids from reaching the store.
3. **Secret rotation**: with `secret: [new, old]` a cookie signed by the *old* secret still worked, while one signed by an unknown secret was rejected. Rotate by prepending a new secret, waiting longer than the session lifetime, then dropping the old one.
4. The stored record is JSON: `{"cookie":{"originalMaxAge":1800000,"expires":"…","httpOnly":true,…},"visits":1}`, with a Redis TTL of 1800 s. **Every session write rewrites the whole object at the end of the request**, so two concurrent requests on one session race: the last write wins. Keep sessions small and write them rarely.
5. **`rolling: true`** sent a `Set-Cookie` even on a read-only request; without it the cookie is sent when the session was modified. With a store you also want `touch` to extend the Redis TTL on activity (a *sliding idle timeout*).

### The store: `connect-redis` versus our own

`connect-redis` is the usual Redis store for `express-session`. **Version 11, which `npm install` gives you today, calls the node-redis (`redis` package) API**, not ioredis: it writes with `client.set(key, value, { expiration: { type: 'EX', value: ttl } })` and reads many keys with `mGet`. I ran it against an ioredis-style client and the session was stored **without any TTL** (`TTL = -1`): the options object was silently ignored. (Real ioredis would send the object as a command argument and fail instead; either way it is not the API the library expects.) Sessions that never expire are exactly the failure Day 54 warned about. The course uses `ioredis` everywhere (BullMQ needs it, Day 85), so we write a small store. It is about 40 lines, we control the key layout, and it gives us the per-user index for "log out everywhere".

> Verify: `connect-redis` 11 expecting the node-redis client API is from reading the installed package source (`dist/connect-redis.js`) on the version available when this lesson was written. Check the README of the version you install: earlier majors documented ioredis support. If you adopt `redis` instead of `ioredis`, `connect-redis` works as documented; the rest of this lesson is unchanged.

### Session fixation, measured

**Fixation**: the attacker obtains a valid *pre-login* session id (just by visiting the site), plants it in the victim's browser (a link, a sibling-domain cookie, a vulnerable subdomain), the victim logs in, and if the server keeps the same id the attacker, who already knows it, is now logged in as the victim.

```text
NAIVE login (req.session.userId = …, same id kept):   attacker's cookie → GET /me → 200   ← takes over the account
REGENERATE login (req.session.regenerate(…) first):   attacker's old cookie → GET /me → 401, victim's new cookie → 200
```

**Rule: regenerate the session id on every authentication and every privilege change** (login, password change, role change, MFA step), and destroy the old one. `req.session.regenerate(cb)` creates a new id and an empty session; set the user into it, then `save` and answer.

### Logout, expiry and "log out everywhere"

- **Logout** = destroy the server-side record **and** clear the cookie. `res.clearCookie('sid', { …same attributes… })` must use the same `path`/`domain` (and be sent with the same `secure`/`sameSite` options) or the browser will not match the cookie to delete. Destroying the Redis record is what actually ends the session: a copied cookie stops working immediately (measured: the old cookie answered `401` after logout).
- **Two clocks.** An **idle timeout** (30 minutes without activity: the Redis TTL, refreshed by `touch`) and an **absolute timeout** (for example 7 days since login, regardless of activity, so a stolen session cannot be kept alive forever). Redis only knows the first; store `createdAt` in the session and check the second in your auth middleware.
- **Log out everywhere** and **password change**: keep a Redis set per user of that user's session ids (`SADD user-sessions:<userId> <sid>`), delete them all on password change or on request. In my test destroying one session removed its id from the set (`SREM`), and `destroyAllForUser` deleted the user's sessions and left another user's untouched. Give the set a TTL equal to the maximum session lifetime so it cleans itself, and treat missing keys as already gone.

### Secure cookies behind a proxy (the silent failure)

In production TLS usually ends at a load balancer, and your app speaks plain HTTP to it. With `cookie.secure: true`, `express-session` sets the cookie only if it believes the request arrived over HTTPS, which for Express means `req.secure`, which depends on `trust proxy` (Day 17). What I measured:

```text
secure:true, plain HTTP, no trust proxy                          → no Set-Cookie at all (login "succeeds", the next request is anonymous)
secure:true, X-Forwarded-Proto: https, but no trust proxy        → no Set-Cookie
secure:true, trust proxy = 1, X-Forwarded-Proto: https           → Set-Cookie: …; HttpOnly; Secure; SameSite=Lax
```

There is no error, only "the user can never stay logged in". The same trust setting is a security decision: trusting `X-Forwarded-*` from *anyone* lets clients lie about their IP and protocol (Day 17). Set `trust proxy` to the number of proxies you really have, and in local development use `secure: false` (browsers do accept `Secure` cookies from `http://localhost`, but other test tools do not).

### Cookies and CSRF in one paragraph

Because the browser attaches the cookie to *any* request to your host, a malicious page can make the victim's browser send `POST /v1/orders` with the victim's session. `SameSite=Lax` stops most of it, but not all (it relies on the browser, some same-site subdomain attacks remain, and `SameSite=None` is needed for some embeds). Defense in depth: `SameSite`, a CSRF token (or a required custom header) on state-changing routes, and strict CORS. Day 66 builds this; today only remember that **cookie sessions require it and bearer tokens in headers do not**.

### Sessions or tokens?

| | Server session (cookie) | JWT access token (Day 59) |
| --- | --- | --- |
| State | in the store; the cookie is an opaque id | in the token, verified by signature |
| Revocation | immediate (delete the record) | hard: wait for expiry or keep a denylist |
| Per request cost | one store lookup | signature verification only |
| Fits | browser apps on your own site; admin tools; anything needing instant logout | APIs for mobile and third-party clients; service to service |
| CSRF | needs protection | not applicable to header tokens (XSS matters instead) |

Neither is "more secure" in general: they move the risk. Many systems use a short-lived token for APIs plus a session for the browser app.

## Code

Configuration additions (`src/config/env.ts`, Day 33 pattern):

```ts
SESSION_SECRETS: z.string().min(1).transform((s) => s.split(',').map((x) => x.trim())).pipe(z.array(z.string().min(32)).min(1)),
SESSION_IDLE_SECONDS: z.coerce.number().int().positive().default(1800),
SESSION_ABSOLUTE_SECONDS: z.coerce.number().int().positive().default(7 * 24 * 3600),
COOKIE_SECURE: z.enum(['true', 'false']).default('true').transform((v) => v === 'true'),
TRUST_PROXY_HOPS: z.coerce.number().int().min(0).max(5).default(0),
```

`src/lib/session-store.ts`:

```ts
import session from 'express-session';
import type Redis from 'ioredis';

const PREFIX = 'stockroom:v1:sess:';
const userKey = (userId: string): string => `stockroom:v1:user-sessions:${userId}`;

export class RedisSessionStore extends session.Store {
  constructor(private readonly redis: Redis, private readonly idleSeconds: number, private readonly maxLifetimeSeconds: number) { super(); }

  private ttl(sess: session.SessionData): number {
    const expires = sess.cookie?.expires ? new Date(sess.cookie.expires).getTime() : undefined;
    return Math.max(expires ? Math.ceil((expires - Date.now()) / 1000) : this.idleSeconds, 1);
  }

  override get(sid: string, cb: (err?: unknown, sess?: session.SessionData | null) => void): void {
    this.redis.get(PREFIX + sid).then((raw) => cb(null, raw ? (JSON.parse(raw) as session.SessionData) : null), cb);
  }

  override set(sid: string, sess: session.SessionData, cb?: (err?: unknown) => void): void {
    const p = this.redis.pipeline().set(PREFIX + sid, JSON.stringify(sess), 'EX', this.ttl(sess));
    if (sess.userId) p.sadd(userKey(sess.userId), sid).expire(userKey(sess.userId), this.maxLifetimeSeconds);
    p.exec().then(() => cb?.(null), (err) => cb?.(err));
  }

  override touch(sid: string, sess: session.SessionData, cb?: (err?: unknown) => void): void {
    this.redis.expire(PREFIX + sid, this.ttl(sess)).then(() => cb?.(null), (err) => cb?.(err));
  }

  override destroy(sid: string, cb?: (err?: unknown) => void): void {
    (async () => {
      const raw = await this.redis.get(PREFIX + sid);
      const userId = raw ? (JSON.parse(raw) as session.SessionData).userId : undefined;
      const p = this.redis.pipeline().del(PREFIX + sid);
      if (userId) p.srem(userKey(userId), sid);
      await p.exec();
    })().then(() => cb?.(null), (err) => cb?.(err));
  }

  async destroyAllForUser(userId: string, exceptSid?: string): Promise<number> {
    const ids = (await this.redis.smembers(userKey(userId))).filter((id) => id !== exceptSid);
    const p = this.redis.pipeline();
    for (const id of ids) p.del(PREFIX + id).srem(userKey(userId), id);
    await p.exec();
    return ids.length;
  }
}
```

`src/types/session.d.ts`:

```ts
import 'express-session';

declare module 'express-session' {
  interface SessionData { userId?: string; role?: string; createdAt?: number }
}
```

`src/lib/errors.ts` gains `export class UnauthorizedError extends AppError { constructor() { super(401, 'UNAUTHENTICATED', 'Authentication required'); } }`, and `src/lib/session.ts` holds the middleware, the absolute-timeout check and the regenerate helper:

```ts
import type { NextFunction, Request, RequestHandler, Response } from 'express';
import session from 'express-session';
import type Redis from 'ioredis';

import { config } from '../config/env.js';
import { RedisSessionStore } from './session-store.js';

export function createSessions(redis: Redis): { middleware: RequestHandler; store: RedisSessionStore } {
  const store = new RedisSessionStore(redis, config.SESSION_IDLE_SECONDS, config.SESSION_ABSOLUTE_SECONDS);
  const middleware = session({
    store,
    name: config.COOKIE_SECURE ? '__Host-sid' : 'sid',            // __Host- requires Secure, Path=/ and no Domain
    secret: config.SESSION_SECRETS,
    resave: false,
    saveUninitialized: false,
    cookie: { httpOnly: true, secure: config.COOKIE_SECURE, sameSite: 'lax', maxAge: config.SESSION_IDLE_SECONDS * 1000 },
  });
  return { middleware, store };
}

export const regenerate = (req: Request): Promise<void> => new Promise((resolve, reject) => req.session.regenerate((err) => (err ? reject(err) : resolve())));
export const saveSession = (req: Request): Promise<void> => new Promise((resolve, reject) => req.session.save((err) => (err ? reject(err) : resolve())));
export const destroySession = (req: Request): Promise<void> => new Promise((resolve, reject) => req.session.destroy((err) => (err ? reject(err) : resolve())));

// Authentication for session routes: a user in the session and not past the absolute lifetime.
export const requireSession: RequestHandler = (req: Request, _res: Response, next: NextFunction) => {
  const { userId, createdAt } = req.session;
  if (!userId || !createdAt || Date.now() - createdAt > config.SESSION_ABSOLUTE_SECONDS * 1000) {
    req.session.destroy(() => next(new UnauthorizedError()));        // an expired or missing session is just "not logged in"
    return;
  }
  next();
};
```

`src/modules/auth/session-auth.routes.ts`:

```ts
router.post('/auth/session/login', loginLimiter, async (req, res) => {
  const { email, password } = loginSchema.parse(req.body);
  const user = await users.verifyCredentials(email, password);        // Day 57: same error and cost for unknown email
  await regenerate(req);                                              // new id: defeats fixation
  req.session.userId = user.id;
  req.session.role = user.role;
  req.session.createdAt = Date.now();
  await saveSession(req);                                             // persist before answering
  res.json(user);
});

router.post('/auth/session/logout', async (req, res) => {
  await destroySession(req);
  res.clearCookie(sessionCookieName, { httpOnly: true, secure: config.COOKIE_SECURE, sameSite: 'lax', path: '/' });
  res.status(204).end();
});

router.post('/auth/session/logout-all', requireSession, async (req, res) => {
  const count = await store.destroyAllForUser(req.session.userId!);   // includes this session
  res.clearCookie(sessionCookieName, { httpOnly: true, secure: config.COOKIE_SECURE, sameSite: 'lax', path: '/' });
  res.json({ revoked: count });
});

router.get('/auth/session/me', requireSession, (req, res) => {
  res.setHeader('Cache-Control', 'no-store');                          // per-user data (Day 52)
  res.json({ id: req.session.userId, role: req.session.role });
});
```

In `app.ts`, before the routes: `app.set('trust proxy', config.TRUST_PROXY_HOPS)` and `app.use(sessions.middleware)` mounted **only** on the `/v1/auth/session` router, so the JSON API and health checks never create sessions.

`docs/sessions.md` (updated from Day 54): the final key layout (`stockroom:v1:sess:<id>`, `stockroom:v1:user-sessions:<userId>`), the idle and absolute timeouts, the cookie attributes, the fixation rule, secret rotation steps and the revocation endpoints.

## Build (20 min)

**Goal:** a session login that is correct under the six failure cases of this lesson, kept alongside the token API for comparison.

**Steps**

1. `npm i express-session` (and its types as a dev dependency). Add the settings to `loadConfig` and `.env.example`; generate two secrets with `openssl rand -base64 48` for the development `.env` (never commit them).
2. Implement the store, the middleware, the helpers and the four routes. Register the session middleware only on the session router.
3. Check the cookie and the store by hand: a login response has `HttpOnly`, `SameSite=Lax`, `Path=/` and an `Expires`; `redis-cli ttl stockroom:v1:sess:<id>` is positive (about 1800); `redis-cli smembers stockroom:v1:user-sessions:<userId>` lists the id; the stored JSON contains `userId` and `createdAt` and **no** password hash.
4. **Fixation experiment** (`scripts/session-fixation.mjs`, `node:http`): obtain a pre-login cookie (add a temporary `POST /auth/session/touch` that writes to the session), log in using that cookie, then check the old cookie against `/auth/session/me`. It must answer `401`. Then temporarily remove the `regenerate` call and show that the attacker's cookie answers `200`. Restore it.
5. **Tampering and rotation**: change the last characters of a valid cookie (new, anonymous session), then sign a cookie with a different secret (rejected). Add a second secret at the front of `SESSION_SECRETS`, restart, and show an old cookie still works; remove the old secret and show it no longer does.
6. **Logout and revocation**: after logout, replay the old cookie (`401`) and show that the Redis key is gone; log in twice (two cookies), call `logout-all` from one and show the other now answers `401` too, and the set is empty.
7. **Timeouts**: set `SESSION_IDLE_SECONDS=5` and show that a request after 6 seconds is anonymous while requests every 3 seconds keep the session alive (is `touch` called?). Then set the absolute lifetime to 10 seconds and show that a session used every 3 seconds still ends at 10 seconds.
8. **The proxy trap**: run with `COOKIE_SECURE=true` over plain HTTP and see that no cookie is set; add `TRUST_PROXY_HOPS=1` and send `X-Forwarded-Proto: https` and see `Secure` appear. Write in `notes/day-058.md` why `X-Forwarded-Proto` must not be trusted when the app is directly exposed.
9. **Redis down**: stop Redis during a request. Make the error handler (Day 25) answer `503 SERVICE_UNAVAILABLE` for session-store errors, never treat the request as logged-in, and log once. Restart Redis and confirm recovery.
10. In `notes/day-058.md` write five lines comparing this flow with the JWT flow you will build tomorrow: what is stored where, how each is revoked, and which one needs CSRF protection.

**Acceptance criteria**

```bash
curl -si -c jar.txt -X POST localhost:3000/v1/auth/session/login -H 'Content-Type: application/json' -d '{"email":"ana@x.test","password":"correct horse battery"}' | grep -i -E '^(HTTP|set-cookie)'
# HTTP/1.1 200 OK    Set-Cookie: sid=s%3A…; Path=/; Expires=…; HttpOnly; SameSite=Lax      (with COOKIE_SECURE=true: __Host-sid=…; Secure)
curl -s -b jar.txt localhost:3000/v1/auth/session/me                       # {"id":"…","role":"customer"}
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/auth/session/me # 401 (no cookie)
docker compose exec redis redis-cli --scan --pattern 'stockroom:v1:sess:*' | head -2
curl -s -b jar.txt -c jar.txt -X POST localhost:3000/v1/auth/session/logout -o /dev/null -w '%{http_code}\n'   # 204
curl -s -b old-cookie.txt -o /dev/null -w '%{http_code}\n' localhost:3000/v1/auth/session/me                  # 401: the old cookie is dead
node scripts/session-check.mjs                                             # fixation, tamper, rotation, logout, logout-all, timeouts: all pass
```

<details>
<summary>Solution notes</summary>

- **Extending the Redis TTL.** `express-session` calls `store.touch` on requests that do not modify the session when `resave` is `false`, and the new `Expires` it computes from `cookie.maxAge` is what `ttl()` reads. If `touch` is not extending the key in your run, check that `cookie.maxAge` is set (without it there is no `expires` and the fallback `idleSeconds` is used, which also works but does not reflect `rolling`).
- **Deleting the cookie.** `clearCookie` sends `Expires` in 1970; the attributes (`path`, `domain`, `secure`, `sameSite`) must match those used when setting it, and `__Host-` cookies must keep `Secure` and `Path=/`.
- **`requireSession` destroying an expired session.** The `destroy` callback returns before `next`, so the store no longer holds the record when the response is sent.
- **Test without a browser.** Use `node:http` and read `set-cookie` yourself; `fetch` hides cookies from scripts in some runtimes and merges headers.
- **Counting sessions.** Do not use `KEYS`; use `SCAN` (Day 50) or maintain the per-user set as above.
- **Concurrent writes.** If two simultaneous requests both modify the session the last one wins; if you need counters or flags that must not be lost, keep them in their own Redis keys, not in the session.

</details>

## Pitfalls

- **The default `MemoryStore`** in production: memory grows without bound, sessions vanish on restart, and it works for one process only.
- **A store with no TTL** (as `connect-redis` 11 gave me with an ioredis-style client): sessions live forever. Always check `TTL` in Redis.
- **Not regenerating the session id on login or privilege change** (fixation).
- **`saveUninitialized: true`**: every request creates a record.
- **A weak, short or committed `secret`**, or one reused across environments.
- **Treating the signature as encryption**: the id is visible; keep secrets out of the session value.
- **Logging out by clearing only the cookie** (the copied cookie still works) or only the record (the browser keeps sending a dead cookie, which is harmless but untidy).
- **`clearCookie` without the original `path`/`domain`/`secure`** attributes: nothing is deleted.
- **`Secure` cookies behind a proxy without `trust proxy`**: no cookie, no error, nobody can log in.
- **`trust proxy: true` on an app that is directly reachable**: clients can forge `X-Forwarded-Proto` and `X-Forwarded-For`.
- **`Domain=example.com` "to make it work across subdomains"**, exposing the session to every subdomain; prefer `__Host-`.
- **Cookie sessions on state-changing routes with no CSRF defense.**
- **No absolute timeout**: an active stolen session never ends.
- **Putting the user's whole record or permissions in the session** and never refreshing it: a role change takes effect only at the next login; store the id and read the role fresh (or invalidate on change).
- **Large session objects and concurrent writes** (lost updates).
- **Session middleware mounted on every route**, so health checks and API clients create records.
- **A store that emits `disconnect`:** `express-session` then calls `next()` without a session on every request while the store is "down", so handlers see `req.session` as `undefined`. Fail closed instead: surface the error from the store callbacks.
- **Treating Redis eviction as a non-event**: with `allkeys-lru` and a full instance, session keys can be evicted and users are logged out at random (Day 51 on eviction policy).

## Interview corner

**1. [J] How do cookies work, and which attributes matter for security?**
The server sends `Set-Cookie`; the browser stores it and sends it back on matching requests automatically. `HttpOnly` hides it from JavaScript (limits XSS theft), `Secure` restricts it to HTTPS, `SameSite` limits cross-site sending (CSRF), and the lifetime, `Path` and `Domain` scope it. A host-only cookie with the `__Host-` prefix is the strictest form.
*Follow-up: does `HttpOnly` stop XSS?* No: it stops the script from reading the cookie, not from making authenticated requests from the victim's page.

**2. [J] What is a session, and how does it differ from a cookie?**
A session is state kept on the server about a user's authenticated visit; a cookie is the mechanism that carries the opaque session id between browser and server. The cookie is not the session.
*Follow-up: where would you store sessions for several instances?* In a shared store such as Redis, with TTLs.

**3. [M] What is session fixation and how do you prevent it?**
The attacker gets a valid session id (for example by visiting the site), makes the victim use it, and waits for the victim to log in; if the server keeps the id after login, the attacker's copy is authenticated too. Regenerate the id on login and on every privilege change, and destroy the old one. I reproduced it: with the naive login the attacker's cookie got `200` on `/me`, after regeneration `401`.
*Follow-up: how else can an attacker plant a cookie?* Through a vulnerable or sibling subdomain, which is another reason to use host-only `__Host-` cookies.

**4. [M] Users can log in but are logged out on the next request in production only. What do you check?**
Whether a `Secure` cookie is being set at all: behind a TLS-terminating proxy the app sees HTTP, so without `trust proxy` it considers the connection insecure and skips the `Set-Cookie` silently. Also check the proxy forwards `X-Forwarded-Proto`, that the cookie name or `Domain` and `Path` are right, that `SameSite=Strict` is not dropping the cookie on cross-site navigation, and that every instance shares the session store and secret.
*Follow-up: why not just set `trust proxy` to `true`?* It trusts forwarded headers from any client; set the real number of hops.

**5. [M] How do you implement "log out of all devices" and "change password"?**
Keep an index of session ids per user (a Redis set), delete all of them (optionally except the current one) on password change or on request, and revoke refresh tokens as well if you issue them. Give the index a TTL and prune stale entries.
*Follow-up: how is that harder with JWTs?* Access tokens are self-contained, so you must wait for expiry, keep a denylist or version counter checked on each request, or use very short lifetimes with refresh tokens (Day 60).

**6. [M] Idle timeout versus absolute timeout?**
Idle ends the session after a period without activity (the sliding Redis TTL). Absolute ends it a fixed time after login no matter what, limiting the value of a stolen but active session. You need both for sensitive applications; the store implements the first and your middleware checks the second.
*Follow-up: where do you store the login time?* In the session record (`createdAt`), validated on each request.

**7. [S] Choose between server sessions and JWTs for a browser app, a mobile app and a public API. Defend it.**
Browser app on your own domain: server sessions with an opaque cookie (`HttpOnly`, `Secure`, `SameSite`, CSRF token), because revocation is instant and no token lives in JavaScript. Mobile and third-party API clients: short-lived access tokens plus rotating refresh tokens (or OAuth), because they have no cookie jar and need to call several services. Public API for machines: API keys or OAuth client credentials. Shared concerns: a central identity layer, rate limits, audit logs, and consistent revocation across the three.
*Follow-up: can the browser app use JWTs?* Yes, in memory or in a cookie, but you then face XSS exposure (in memory or storage) or CSRF (in a cookie) plus revocation complexity: the trade-off moves, it does not disappear.

## In a real codebase

This service has no sessions or cookies: it sits behind a gateway, and CLAUDE.md §7 describes the whole identity model as one header, `X-USER-INFO`, parsed by [src/middlewares/auth.ts](../../../../src/middlewares/auth.ts). That choice shows up in two places that are the mirror image of today's lesson.

First, [src/middlewares/cors.ts](../../../../src/middlewares/cors.ts) allows the request headers `Content-Type, X-USER-INFO` and sets `Access-Control-Allow-Origin` from configuration, but it **never sends `Access-Control-Allow-Credentials`**. For a browser to attach cookies to a cross-origin request, the page must opt in (`credentials: 'include'`) *and* the server must answer `Allow-Credentials: true` with a specific origin (never `*`). This middleware sets neither, so a cookie-carrying browser session would not work cross-origin even if someone added one; the identity travels in a header that only the gateway can set. That is the other design from the table above: no cookie means no ambient authority and no CSRF surface, at the price of trusting the network path (the service must never be reachable except through the gateway, or anyone can send any `X-USER-INFO`; CLAUDE.md §11 still lists confirming the real payload as an open decision).

Second, the repository never calls `app.set('trust proxy', …)`; a search for "trust proxy" and "cookie" in `src/` finds nothing relevant. That is consistent: nothing in the service needs `req.secure` or the client IP for a cookie, so the setting that bites you in a cookie service (the silent missing `Secure` cookie) does not arise here, while the access log still records `x-forwarded-for` by reading the header directly in [src/middlewares/diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts). If you add session login to a service like this, `trust proxy` is the first thing you must configure.

## Further reading

- MDN, "Using HTTP cookies" and "Set-Cookie": https://developer.mozilla.org/docs/Web/HTTP/Cookies
- RFC 6265bis, "Cookies: HTTP State Management Mechanism" (SameSite, prefixes): https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/
- OWASP, "Session Management Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- `express-session` documentation (options, `regenerate`, `touch`, store interface): https://github.com/expressjs/session
- `connect-redis` README for the version you install: https://github.com/tj/connect-redis
