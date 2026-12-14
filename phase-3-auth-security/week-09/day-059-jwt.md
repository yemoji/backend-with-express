# Day 59: JWT: structure, signing, verification, revocation

**Day 59 · Phase 3: Authentication and security · Week 9 · Level: Mid**

## Goal

By the end of today you can:

- take a JWT apart by hand (header, payload, signature), sign and verify an HS256 token with `node:crypto`, and say what the signature does and does not prove;
- verify tokens correctly with `jose`: a pinned algorithm, `exp`, `iss`, `aud`, a key lookup by `kid`, and the right error for each failure;
- explain and demonstrate the classic attacks (`alg: none`, algorithm confusion, a weak secret, a missing audience) and the real cost of revocation for self-contained tokens.

## Recall (10 min)

1. (Yesterday) How do you end a cookie session immediately, and why can you not do the same with a self-contained token?
2. (Day 57) Why must a secret comparison use `timingSafeEqual` on equal-length buffers?
3. (Day 3) Which header carries a bearer credential, and what does the `WWW-Authenticate` response header do?

<details>
<summary>Answers</summary>

1. Delete the server-side record (and clear the cookie): the next request has no valid session. A self-contained token is valid anywhere its signature and expiry check out, with no server-side state to delete, so you must wait for expiry or add state (a denylist, a version counter).
2. `===` returns at the first differing byte, so timing reveals how many leading bytes were right. `timingSafeEqual` takes the same time regardless, but throws on different lengths, so compare fixed-size digests (or buffers you know are the same length).
3. `Authorization: Bearer <token>`. A `401` response carries `WWW-Authenticate: Bearer …` to say which scheme the client must use (and optionally an `error` attribute such as `invalid_token`).

</details>

## Concept (25 min)

> All behavior below was executed: a hand-written HS256 signer and verifier on `node:crypto`, and `jose` 6.3.1 on Node 22. Timings are from one laptop (ratios matter, not microseconds). Standards are cited by number; see the `> Verify:` note on `typ` conventions.

### What a JWT is

A **JSON Web Token** (RFC 7519) is a compact string of three base64url parts separated by dots:

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 . eyJzdWIiOiJ1MSIsInJvbGUiOiJjdXN0b21lciIs… . <signature>
        header                                  payload (claims)                         HMAC or signature
{"alg":"HS256","typ":"JWT"}              {"sub":"u1","role":"customer","iss":"stockroom","aud":"stockroom-api","iat":…,"exp":…,"jti":"abc"}
```

The signature covers `base64url(header) + "." + base64url(payload)`. Three things follow, and misunderstanding them causes most JWT incidents:

1. **The payload is readable by anyone.** base64url is an encoding, not encryption: I decoded a token's `sub` with one line of code. Never put secrets, passwords or sensitive personal data in a JWT. (A *JWE* is the encrypted variant; it is rare in API authentication.)
2. **The signature proves integrity and origin, nothing else.** If it verifies, the payload is what the key holder signed. It says nothing about whether the user still exists, still has that role, or whether the token has been stolen.
3. **Validity is decided by claims you check.** A token with a correct signature but the wrong audience, an expired time or an unexpected issuer must still be rejected.

### The registered claims

| Claim | Meaning | Check on verify |
| --- | --- | --- |
| `sub` | Subject: who the token is about (user id) | use it as the identity |
| `iss` | Issuer: who created it | must equal the issuer you trust |
| `aud` | Audience: who it is for | must include **this** API |
| `exp` | Expiry (seconds since epoch) | reject after it (small leeway for clock skew); **require** it |
| `nbf` | Not before | reject before it |
| `iat` | Issued at | informational (and for max-age rules) |
| `jti` | Token id | needed for denylists and replay detection |

Custom claims (`role`, `tv`) are allowed; keep them few and small (the token travels in every request), and remember they are **frozen until expiry**: a role change does not reach a token that is already issued.

### Algorithms and keys

| | HS256 (HMAC-SHA-256) | RS256 / ES256 (asymmetric) |
| --- | --- | --- |
| Key | one **shared secret** signs and verifies | a **private key** signs; the **public key** verifies |
| Who can mint tokens | everyone who can verify them | only the holder of the private key |
| Fits | one service (or one trust domain) issuing and verifying | an identity provider issuing tokens that many services verify |
| Key distribution | secret to every verifier | public keys published as a **JWKS** (`/.well-known/jwks.json`), selected by the header's `kid` |
| Token size (mine) | 236 characters | 441 characters (RS256, 2048-bit) |
| Cost (mine) | sign 47 µs, verify 45 µs | RS256 verify 46 µs, **sign 482 µs**; ES256 verify 90 µs |

Two practical consequences. HS256 is fine when the same codebase signs and verifies, and the secret must be **long and random** (at least 32 random bytes): a short or guessable HS256 secret can be brute-forced offline by anyone holding a token. With asymmetric keys, verifying is as cheap as HS256, signing is about ten times slower (irrelevant at login rates), and a service that only verifies cannot forge tokens, which is why identity providers use them.

### Verification: the checklist

A correct verifier does **all** of this, and `jose.jwtVerify` does most of it when you pass the options:

1. Parse exactly three parts; reject anything else.
2. **Pin the allowed algorithms** from your configuration. Never use the token's own `alg` header to decide how to verify.
3. Verify the signature in constant time with the key you chose (by `kid` from a **trusted** key set).
4. Require `exp`; reject expired tokens (leeway of a few seconds at most) and tokens used before `nbf`.
5. Require and compare `iss` and `aud`.
6. Only then trust the claims; map them to a request identity and apply your authorization (Day 62).
7. Never follow header fields that tell you *where to fetch the key* (`jku`, `x5u`) or *embed* a key (`jwk`) unless they match your own allowlist.

### The attacks, reproduced

I wrote a deliberately naive verifier and attacked it:

- **`alg: none`.** The header says `{"alg":"none"}` and the signature part is empty. A verifier that obeys the header skips the check: my naive verifier accepted a forged token with `role: "admin"`. The pinned verifier answered `alg not allowed: none`; `jose` raised `JOSEAlgNotAllowed`.
- **Algorithm confusion.** The server uses RS256 and publishes its public key. The attacker creates a token with header `alg: HS256` and signs it **using the public key text as the HMAC secret**. A verifier that picks the algorithm from the header and reuses "the configured key" for it accepts the forgery (mine returned `true`). `jose` with `algorithms: ['RS256']` raised `JOSEAlgNotAllowed`, and even with `HS256` allowed it refused to use a public key as an HMAC secret (`TypeError: KeyObject instances must be of type "secret"…`).
- **Tampered payload.** Changing `role` to `admin` and keeping the old signature fails verification (`bad signature` / `JWSSignatureVerificationFailed`).
- **Missing or far-future `exp`.** A token that never expires is a permanent credential. Require `exp` (`requiredClaims: ['exp']` made `jose` reject a token without it) and set a short lifetime.
- **Wrong audience.** Without an `aud` check, a token issued for another service of yours is accepted by this one (a confused-deputy bug). `jose` raised `JWTClaimValidationFailed` for the mismatch.
- **Weak HS256 secret.** Offline brute force over a short secret recovers it, after which the attacker mints any token.
- **`kid` abuse.** If `kid` is used to build a file path or SQL query to find the key, it is an injection point. Treat it as an index into a fixed in-memory set; an unknown `kid` is a rejection (`jose`: `JWKSNoMatchingKey`).

### Revocation: the price of self-contained tokens

Because verification needs no server state, you cannot "log out" a valid token. Options, in order of how often they are used:

1. **Short lifetimes** (5–15 minutes) plus a refresh mechanism (Day 60). The damage window of a stolen token is its remaining life.
2. **A denylist of `jti`s** in Redis with a TTL equal to the token's remaining lifetime. It is exact and small (only revoked tokens), but every request now does a Redis lookup, partly defeating statelessness.
3. **A per-user token version** (`tv` claim compared with a counter in Redis or the database). Increment it on password change or "log out everywhere" and all older tokens die. Again a lookup per request.
4. **Key rotation** to invalidate everything at once (an emergency tool).

Be honest about the trade: any scheme that supports immediate revocation reintroduces per-request state, which is what a session already is. JWTs are a good fit when short lifetimes are acceptable and many services must verify without calling the issuer.

### Where the client keeps the token

| Place | Risk |
| --- | --- |
| JavaScript memory | gone on reload (hence refresh); safest from theft by XSS persistence |
| `localStorage` / `sessionStorage` | readable by any script on the page: one XSS steals it |
| `HttpOnly` cookie | not readable by scripts, but sent automatically, so CSRF defenses are needed (Day 66) |

For server-to-server calls none of this applies: use the `Authorization: Bearer` header from a secret store.

### `Authorization: Bearer` and the `401`

The client sends `Authorization: Bearer <jwt>`. A request without it, or with an invalid token, gets `401` with `WWW-Authenticate: Bearer realm="stockroom"` (and optionally `error="invalid_token"`, RFC 6750). Use a stable machine code in the body (`TOKEN_EXPIRED` lets a client refresh silently, `INVALID_TOKEN` does not) and never reveal *why* a signature failed beyond that.

> Verify: the `typ` header conventions (`JWT` versus `at+jwt` for access tokens per RFC 9068) and whether to enforce them; the course keeps `typ: JWT` and notes that stricter systems check `at+jwt` to stop an ID token being used as an access token.

## Code

### Hand-rolled HS256 (study code; do not ship)

`experiments/jwt-hs256.ts`:

```ts
import { createHmac, timingSafeEqual } from 'node:crypto';

const b64u = (data: string | Buffer): string => Buffer.from(data).toString('base64url');
const fromB64u = (s: string): Buffer => Buffer.from(s, 'base64url');

export interface Claims { sub: string; iss: string; aud: string; iat: number; exp: number; jti?: string; [k: string]: unknown }

export function sign(claims: Claims, secret: Buffer): string {
  const data = `${b64u(JSON.stringify({ alg: 'HS256', typ: 'JWT' }))}.${b64u(JSON.stringify(claims))}`;
  return `${data}.${b64u(createHmac('sha256', secret).update(data).digest())}`;
}

export function verify(token: string, secret: Buffer, expect: { iss: string; aud: string }, leewaySeconds = 5): Claims {
  const parts = token.split('.');
  if (parts.length !== 3) throw new Error('malformed');
  const [h, p, s] = parts as [string, string, string];
  if ((JSON.parse(fromB64u(h).toString()) as { alg?: string }).alg !== 'HS256') throw new Error('algorithm not allowed');   // pinned, never trusted from the token
  const expected = createHmac('sha256', secret).update(`${h}.${p}`).digest();
  const got = fromB64u(s);
  if (got.length !== expected.length || !timingSafeEqual(got, expected)) throw new Error('bad signature');
  const c = JSON.parse(fromB64u(p).toString()) as Claims;
  const now = Math.floor(Date.now() / 1000);
  if (typeof c.exp !== 'number' || now > c.exp + leewaySeconds) throw new Error('expired');
  if (c.iss !== expect.iss) throw new Error('bad issuer');
  if (c.aud !== expect.aud) throw new Error('bad audience');
  return c;
}
```

### Production code with `jose`

Configuration (`src/config/env.ts`):

```ts
JWT_SECRET: z.string().min(32),                                  // random, at least 32 bytes; from the secret manager
JWT_ISSUER: z.string().default('stockroom'),
JWT_AUDIENCE: z.string().default('stockroom-api'),
JWT_ACCESS_TTL_SECONDS: z.coerce.number().int().min(60).max(3600).default(900),
```

`src/lib/tokens.ts`:

```ts
import { errors, jwtVerify, SignJWT } from 'jose';
import { randomUUID } from 'node:crypto';

import { config } from '../config/env.js';
import { TokenExpiredError, InvalidTokenError } from './errors.js';

const key = new TextEncoder().encode(config.JWT_SECRET);
const ALG = 'HS256';

export interface AccessClaims { userId: string; role: string; jti: string }

export async function signAccessToken(user: { id: string; role: string }): Promise<{ token: string; expiresIn: number }> {
  const token = await new SignJWT({ role: user.role })
    .setProtectedHeader({ alg: ALG, typ: 'JWT' })
    .setSubject(user.id)
    .setIssuer(config.JWT_ISSUER)
    .setAudience(config.JWT_AUDIENCE)
    .setIssuedAt()
    .setExpirationTime(`${config.JWT_ACCESS_TTL_SECONDS}s`)
    .setJti(randomUUID())
    .sign(key);
  return { token, expiresIn: config.JWT_ACCESS_TTL_SECONDS };
}

export async function verifyAccessToken(token: string): Promise<AccessClaims> {
  try {
    const { payload } = await jwtVerify(token, key, {
      algorithms: [ALG],                                         // pinned
      issuer: config.JWT_ISSUER,
      audience: config.JWT_AUDIENCE,
      requiredClaims: ['exp', 'sub', 'jti'],
      clockTolerance: 5,
    });
    if (typeof payload.sub !== 'string' || typeof payload.role !== 'string' || typeof payload.jti !== 'string') throw new InvalidTokenError();
    return { userId: payload.sub, role: payload.role, jti: payload.jti };
  } catch (err) {
    if (err instanceof errors.JWTExpired) throw new TokenExpiredError();
    if (err instanceof InvalidTokenError) throw err;
    throw new InvalidTokenError();                               // signature, algorithm, claims, malformed: one answer, no detail
  }
}
```

`src/lib/errors.ts` gains two classes:

```ts
export class InvalidTokenError extends AppError { constructor() { super(401, 'INVALID_TOKEN', 'Invalid or missing access token'); } }
export class TokenExpiredError extends AppError { constructor() { super(401, 'TOKEN_EXPIRED', 'Access token expired'); } }
```

`src/middlewares/require-auth.ts`:

```ts
import type { NextFunction, Request, Response } from 'express';

import { InvalidTokenError } from '../lib/errors.js';
import { verifyAccessToken } from '../lib/tokens.js';

const BEARER = /^Bearer ([A-Za-z0-9\-._~+/]+=*)$/;

export async function requireAuth(req: Request, res: Response, next: NextFunction): Promise<void> {
  const match = BEARER.exec(req.header('authorization') ?? '');
  try {
    if (!match) throw new InvalidTokenError();
    req.auth = await verifyAccessToken(match[1]!);               // { userId, role, jti }
    next();
  } catch (err) {
    res.setHeader('WWW-Authenticate', 'Bearer realm="stockroom"');
    next(err);                                                    // the error handler (Day 25) renders the 401 envelope
  }
}
```

`src/types/express.d.ts` gains `auth?: { userId: string; role: string; jti: string }` on `Request`.

The routes (`/v1/auth/login` now returns a token; Day 60 adds the refresh token):

```ts
router.post('/auth/login', loginLimiter, async (req, res) => {
  const { email, password } = loginSchema.parse(req.body);
  const user = await users.verifyCredentials(email, password);   // Day 57
  const { token, expiresIn } = await signAccessToken(user);
  res.setHeader('Cache-Control', 'no-store');                    // tokens are never cacheable
  res.json({ accessToken: token, tokenType: 'Bearer', expiresIn });
});

router.get('/me', requireAuth, async (req, res) => {
  const user = await users.findPublicById(req.auth!.userId);     // read fresh data; the token only proves who
  if (!user) throw new InvalidTokenError();                      // deleted user: the token is no longer enough
  res.setHeader('Cache-Control', 'private, no-store');
  res.json(user);
});
```

## Build (20 min)

**Goal:** a bearer-token API with a hand-rolled signer to understand the format, `jose` for production, and tests that attack your own verifier.

**Steps**

1. `npm i jose`. Add the four settings to `loadConfig` and `.env.example`; generate a secret with `openssl rand -base64 48` for `.env`.
2. Write `experiments/jwt-hs256.ts` and a script `experiments/jwt-demo.ts` that signs a token, decodes its payload by hand (`Buffer.from(part, 'base64url')`), verifies it, then shows each failure: modify one character of the payload, set `exp` in the past, use a wrong `aud`, and send a header with `alg: none`.
3. Write `experiments/jwt-naive.ts`, a verifier that **trusts the header's `alg`**, and show it accepting a forged `alg: none` admin token. Then show the pinned verifier rejecting the same token. Add a comment explaining why the fix is "pin on the server", not "check for the string none".
4. Implement `tokens.ts` with `jose`, the two error classes, `requireAuth`, `/auth/login` (token response) and `/me`. Keep Day 54's login limiter in front of login.
5. Measure: run 5,000 `jwtVerify` calls in a loop for HS256 (and RS256 with a generated key pair) and note verifications per second and token lengths in `notes/day-059.md`.
6. **Algorithm confusion test** (`scripts/jwt-attacks.mjs`): generate an RSA key pair, build a verifier for RS256 that uses the public key, and show (a) a naive verifier that picks the algorithm from the header accepts an HS256 token signed with the public PEM as the secret; (b) `jose` with `algorithms: ['RS256']` refuses it.
7. **Attack the live API** with the same script: a token signed with a different secret, `alg: none`, an expired token, a token for `aud: other`, a valid signature with no `exp`, and `Authorization: Bearer` with garbage. Every one must return `401` with `WWW-Authenticate` and the error envelope, and **only the expired one** returns `TOKEN_EXPIRED`.
8. **Clock tolerance**: issue a token with `exp` 3 seconds in the past and show it passes with `clockTolerance: 5` and fails with 0; explain in a note why you keep tolerance small.
9. **Revocation experiment**: implement a Redis `jti` denylist (`SET revoked:<jti> 1 EX <remaining seconds>`) checked inside `requireAuth` behind an environment flag, add `POST /v1/auth/revoke` that denylists the caller's current token, and show that it works immediately. Measure the extra latency of the check in a note and write three sentences on what you gave up.
10. Add an `AUTH_MODE=session|jwt` note to `docs/auth.md` listing which routes accept which scheme (sessions from Day 58 stay under `/auth/session/*`).

**Acceptance criteria**

```bash
TOKEN=$(curl -s -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"ana@x.test","password":"correct horse battery"}' | jq -r .accessToken)
echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | jq .         # {"role":"customer","sub":"…","iss":"stockroom","aud":"stockroom-api","iat":…,"exp":…,"jti":"…"}
curl -s -H "Authorization: Bearer $TOKEN" localhost:3000/v1/me | jq .                # 200 with the user (no password hash)
curl -si localhost:3000/v1/me | grep -i -E '^(HTTP|www-authenticate)'              # 401 + WWW-Authenticate: Bearer realm="stockroom"
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer ${TOKEN}x" localhost:3000/v1/me                    # 401
node scripts/jwt-attacks.mjs                                                         # every forged or invalid token is rejected; only the expired one is TOKEN_EXPIRED
node --import tsx experiments/jwt-demo.ts                                            # the naive verifier accepts the alg:none forgery, the pinned one rejects it
```

<details>
<summary>Solution notes</summary>

- **Forging for the live API.** Build tokens in the script with `jose` (`new SignJWT({role:'admin'})…sign(wrongKey)`), and for `alg: none` assemble the string by hand: `base64url('{"alg":"none","typ":"JWT"}') + '.' + base64url(payload) + '.'`.
- **`requireAuth` and async errors.** In Express 5 a rejected promise from an async middleware reaches the error handler by itself (Day 24); the explicit `try/catch` exists only to set `WWW-Authenticate` before delegating.
- **Why re-read the user in `/me`.** The token proves *who* the caller was at issue time. A deleted or disabled user, or a changed role, must be visible to a sensitive route; read fresh data there and keep the token's `role` as a hint for cheap routes (Day 62 decides which).
- **Denylist TTL.** `EXPIRE` must be the token's remaining life (`exp - now`), so the key disappears exactly when the token would have stopped working anyway; a longer TTL wastes memory, a shorter one un-revokes the token.
- **Base64 padding.** `base64url` has no `=` padding; `Buffer.from(s, 'base64url')` accepts both, which is why a hand-rolled verifier should still compare the **re-encoded** signature bytes, not the strings.
- **Do not log tokens.** Make sure the logger's redaction (Day 27) covers `req.headers.authorization` and that your attack script does not print real tokens into shared logs.

</details>

## Pitfalls

- **Trusting the header's `alg`** (`none`, or RS256 confused with HS256). Pin algorithms in code.
- **Verifying without checking `exp`, `iss` and `aud`**, or not *requiring* them (a token without `exp` is permanent).
- **A weak, short or default HS256 secret**, or the same secret in every environment.
- **Decoding without verifying** (`jwt.decode`-style) and using the claims.
- **Secrets or personal data in the payload**; it is readable by anyone.
- **Long-lived access tokens** (days or weeks) with no revocation story.
- **Putting the role in the token and treating it as always current.**
- **Using one token type for everything** (an ID token accepted as an access token; a refresh token accepted on API routes). Separate by `typ`, audience and endpoint.
- **A `kid` that becomes a file name or SQL fragment**, or fetching keys from a URL named in the token.
- **No clock tolerance** (flaky failures across servers) or a huge one (extends every token's life).
- **Storing the token in `localStorage`** on a site with any XSS risk; or in a cookie with no CSRF defense.
- **Returning detailed verification errors** (`invalid signature` versus `unknown kid`) that help an attacker.
- **Logging `Authorization` headers** or tokens in URLs and query strings.
- **Rolling your own JWT code in production** instead of a maintained library such as `jose`: the format has sharp edges that today's hand-rolled code deliberately walks into.
- **Making tokens cacheable**: always `Cache-Control: no-store` on token responses (Day 52).

## Interview corner

**1. [J] What is a JWT and what is inside it?**
A signed, compact token: base64url header (algorithm, type), base64url JSON payload of claims (`sub`, `iss`, `aud`, `exp`, custom data) and a signature over both. The payload is encoded, not encrypted, so anyone can read it; the signature proves it was not altered and who signed it.
*Follow-up: can a client change the `role` claim?* Not without invalidating the signature, unless the server fails to verify it properly.

**2. [J] HS256 versus RS256?**
HS256 uses one shared secret for signing and verifying, so every verifier can also mint tokens; RS256 signs with a private key and verifies with a public key, so many services can verify tokens they cannot forge. HS256 suits a single service, RS256 or ES256 suits an identity provider with JWKS.
*Follow-up: is RS256 slower?* Verification is about as fast as HS256; signing is much slower (about ten times in my test), which matters little at login rates.

**3. [M] List the checks a JWT verifier must perform.**
Pin the allowed algorithm, verify the signature with a trusted key selected by `kid`, require and check `exp` (and `nbf`) with small leeway, check `iss` and `aud`, require the claims you rely on, and reject malformed tokens. Only then trust the payload. Also: never follow `jku`/`x5u`/`jwk` headers blindly.
*Follow-up: why check `aud`?* Without it a token issued for another service is accepted here, a confused-deputy flaw.

**4. [M] Explain the `alg: none` and algorithm-confusion attacks.**
`none`: the token declares no signature and a verifier that obeys the header accepts any payload. Confusion: an RS256 server's public key (public by design) is used as the HMAC secret of a forged HS256 token, and a verifier that selects the algorithm from the header validates it. Both are prevented by fixing the allowed algorithms and key type on the server; I reproduced both against a naive verifier and saw `jose` refuse them.
*Follow-up: is "block the string none" enough?* No; the fix is to never let the token choose the algorithm.

**5. [M] How do you revoke a JWT?**
You cannot undo a signature, so you shorten the window or add state: short lifetimes with refresh tokens, a denylist of `jti`s with a TTL equal to the remaining life, a per-user token version checked on each request, or key rotation for a mass revocation. Each option except the first brings back a per-request lookup, which is the cost of immediate revocation.
*Follow-up: how do you handle "log out everywhere"?* Bump the user's token version (or revoke the refresh-token family, Day 60) so no new access tokens are issued, and accept that existing ones live until they expire unless you check the version.

**6. [M] Where should a single-page app keep its access token?**
Every choice trades a risk: memory resists persistent theft but is lost on reload (use a refresh flow), `localStorage` is readable by any injected script, and an `HttpOnly` cookie is hidden from scripts but sent automatically and needs CSRF defenses. A common design keeps the access token in memory and the refresh token in an `HttpOnly`, `SameSite` cookie scoped to the refresh endpoint.
*Follow-up: does `HttpOnly` make XSS harmless?* No; the script can still make authenticated requests from the user's browser.

**7. [S] Design token-based authentication for a platform of ten services.**
A single identity service issues short-lived access tokens signed with an asymmetric key and publishes a JWKS with `kid`-based rotation; services verify locally with pinned algorithm, issuer, audience and required claims, cache the key set and refresh it on an unknown `kid` (rate-limited). Refresh tokens are opaque, stored hashed with rotation and reuse detection (Day 60). Coarse authorization data (roles) may travel in the token; sensitive or fast-changing permissions are checked against a source of truth. Service-to-service calls use client-credentials tokens with narrow audiences. Add revocation for emergencies (version counters, a small denylist), key-compromise runbooks, short lifetimes, no tokens in URLs or logs, and the metrics and alerts to match.
*Follow-up: what if the identity service is down?* Existing access tokens keep working until they expire (an availability benefit of local verification), but nobody can log in or refresh, so size lifetimes and the identity service's redundancy accordingly.

## In a real codebase

This service is the "no signature" counterpart to today's lesson. [src/middlewares/auth.ts](../../../../src/middlewares/auth.ts) reads the `X-USER-INFO` header, parses it as JSON, validates the snake_case payload with Zod (`rawUserSchema`, with a `boolLike` transform because the gateway sends `"True"`/`"False"` strings) and maps it to a camelCase `AuthenticatedUser` on `req.user`. There is **nothing to verify cryptographically**: whoever can reach the service can send any identity, including `is_admin: true`. The security of the whole scheme therefore rests on the network (only the gateway may reach this service), exactly the property a signed token removes: with a JWT the service would check a signature and `aud`/`iss`/`exp` itself and would not need to trust the path. CLAUDE.md §7 is explicit that the gateway validates the token and this service trusts the header, and §11 still lists confirming the real payload format as open.

The same file contains a lesson about **bypasses**. When the header is missing and `config.isProduction` is false, `auth` injects a fake admin user and even lets a `devUserId` query parameter pick its id; in production the same request gets `401 MISSING_USER_HEADER`. A bypass like that is acceptable only because it is gated on an environment flag that production cannot get wrong, and it is the kind of code to review twice, since a `NODE_ENV` typo would turn the development backdoor into an authentication hole. In a JWT service the equivalent temptation is a "skip verification in development" flag: if you need one, make the default fail closed and refuse to start in production with it enabled (Day 33's config validation is the place to enforce it).

## Further reading

- RFC 7519, "JSON Web Token (JWT)": https://www.rfc-editor.org/rfc/rfc7519
- RFC 8725, "JSON Web Token Best Current Practices" (algorithm pinning, audience, `typ`): https://www.rfc-editor.org/rfc/rfc8725
- RFC 6750, "The OAuth 2.0 Authorization Framework: Bearer Token Usage": https://www.rfc-editor.org/rfc/rfc6750
- `jose` documentation (JWT verification, JWKS, errors): https://github.com/panva/jose
- Auth0 blog, "Critical vulnerabilities in JSON Web Token libraries" (`none` and algorithm confusion): https://auth0.com/blog/critical-vulnerabilities-in-json-web-token-libraries/
