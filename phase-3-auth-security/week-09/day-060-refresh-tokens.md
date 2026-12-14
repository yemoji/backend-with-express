# Day 60: Access and refresh tokens: hashed storage, rotation and reuse detection

**Day 60 · Phase 3: Authentication and security · Week 9 · Level: Mid**

## Goal

By the end of today you can:

- explain why a short-lived access token is paired with a long-lived, server-side, revocable **refresh token**, and what each one risks if stolen;
- implement refresh tokens as hashed, single-use, rotating records grouped in **families**, with **reuse detection** that kills the family;
- handle the real-world race (two legitimate refreshes at once) with a transaction and a short grace window, and say what breaks without them.

## Recall (10 min)

1. (Yesterday) Why can a self-contained access token not be revoked, and what are the two usual mitigations?
2. (Day 57) Why is SHA-256 acceptable for storing a refresh token when it is wrong for a password?
3. (Day 40) What does `READ COMMITTED` do when an `UPDATE … WHERE` meets a row another transaction has already changed and committed?

<details>
<summary>Answers</summary>

1. Verification needs no server state, so nothing can be deleted. Mitigations: short lifetimes (so a stolen token dies soon) and added state (a `jti` denylist or a per-user version checked on each request).
2. A password is low-entropy, so an attacker with the hash must be slowed down per guess. A refresh token is 256 random bits: it cannot be guessed or enumerated, so a fast one-way hash is enough to stop a leaked table from revealing usable tokens.
3. It waits for the other transaction's row lock, then re-evaluates the `WHERE` against the **new committed version** of the row; if the row no longer matches, zero rows are updated. That is what makes "update where not yet revoked" an atomic claim.

</details>

## Concept (25 min)

> The rotation algorithm below was executed on PostgreSQL (through PGlite) with a real concurrency scenario: two refreshes of the same token started together. PGlite serializes statements on one connection, so it models a row lock that makes the second transaction wait for the first; real multi-connection locking was not exercised here.

### Why two tokens

A bearer token is a credential: whoever holds it *is* the user. You want two things that pull in opposite directions: users should not log in every 15 minutes, and a stolen token should stop working soon. Two tokens resolve it:

| | Access token | Refresh token |
| --- | --- | --- |
| Purpose | authorize API calls | obtain a new access token |
| Lifetime | minutes (15) | days to weeks (7–30) |
| Form | JWT, self-contained (Day 59) | **opaque random string**, a row in your database |
| Sent to | every API route | **only** the refresh endpoint |
| Verified by | signature, no lookup | database lookup |
| Revocable | only by expiry (or a denylist) | immediately (set `revoked_at`) |
| If stolen | usable until it expires | usable until revoked, **unless rotation detects it** |

The access token gives you statelessness on the hot path. The refresh token puts the one stateful, auditable, revocable check on a rare path (once per 15 minutes per client). That is the design: **cheap everywhere, strict in one place**.

### The refresh token itself

- **Opaque and random**: `crypto.randomBytes(32).toString('base64url')` (256 bits). Not a JWT: a signed refresh token adds nothing (you must look it up anyway to check revocation) and leaks structure.
- **Stored hashed**: keep `sha256(token)` in `token_hash` (unique), never the token. A leaked table then cannot be replayed. SHA-256 takes about 2 µs on a fresh 256-bit token in my test; argon2 (Day 57) would add tens of milliseconds per refresh for no extra safety, because there is nothing to guess.
- **One use only (rotation)**: each successful refresh invalidates the presented token and issues a new one. A token that is used twice is, by definition, a sign of trouble.
- **Families**: all tokens descended from one login share a `family_id`. Revoking a family ends that login session (one device) without touching the user's other devices.
- **Two lifetimes**: `expires_at` per token (sliding idle window, 7 days) and `family_expires_at` copied down the chain (absolute, 30 days since login). After the absolute lifetime the user must authenticate again, so a stolen-and-kept-alive family eventually dies.

The table (an extension of the lab's `refresh_tokens`, added with an expand migration, Day 45):

```sql
-- prisma/migrations/<timestamp>_refresh_token_rotation/migration.sql
ALTER TABLE "refresh_tokens"
  ADD COLUMN "created_at"        TIMESTAMPTZ(6) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  ADD COLUMN "family_expires_at" TIMESTAMPTZ(6),
  ADD COLUMN "replaced_by_id"    UUID REFERENCES "refresh_tokens"("id");
UPDATE "refresh_tokens" SET "family_expires_at" = "expires_at" WHERE "family_expires_at" IS NULL;   -- backfill
ALTER TABLE "refresh_tokens" ALTER COLUMN "family_expires_at" SET NOT NULL;
CREATE INDEX "refresh_tokens_family_id_idx" ON "refresh_tokens" ("family_id");
CREATE INDEX "refresh_tokens_user_id_idx"   ON "refresh_tokens" ("user_id");
```

### Rotation: one statement decides the winner

```sql
UPDATE refresh_tokens
   SET revoked_at = now()
 WHERE token_hash = $1 AND revoked_at IS NULL AND expires_at > now() AND family_expires_at > now()
RETURNING id, user_id, family_id, family_expires_at;
```

- **One row returned** = this request claimed the token. Insert the successor (same `family_id`, same `family_expires_at`, new hash), set the old row's `replaced_by_id`, and return the new pair.
- **Zero rows** = the token is unknown, expired, or already used. Look the row up to tell which:
  - **unknown hash** → `401 INVALID_REFRESH_TOKEN`;
  - **expired** (not revoked) → `401`, the client must log in again;
  - **already revoked** → a **reuse**: revoke every live token of the family and answer `401`, and log a security event (user, family, ip).

Because the claim is a single conditional `UPDATE`, two concurrent requests with the same token cannot both win: the second waits for the row lock, re-evaluates `revoked_at IS NULL`, and gets zero rows.

### What reuse detection buys you

An attacker steals refresh token `A`. Two cases:

1. The **victim refreshes first**: `A → B`. When the attacker presents `A`, it is already revoked → reuse detected → the whole family (including `B`) is revoked. The attacker gets nothing and the victim is forced to log in again, which is the signal that something happened.
2. The **attacker refreshes first**: `A → B'`. When the victim later presents `A`, reuse is detected the same way, and the attacker's `B'` is revoked with the family.

Either way the theft ends at the *second* use of `A`. I ran the sequence `login → A`, `A → B`, `B → C`, then replayed `A`: the replay returned a reuse result, the family's live token was revoked, and the legitimate latest token `C` stopped working too (3 rows, 3 revoked). Without rotation a stolen refresh token would silently work for its entire lifetime.

### The race that logs out legitimate users

Rotation has a sharp edge. A real client can send the same refresh twice by accident: two tabs wake up together, a mobile app retries after a timeout, a proxy replays a request. The first wins; the second presents a token that was **just** revoked, which looks exactly like theft.

```text
two parallel refreshes with the same token, NO grace window:   [ok, rejected]   loser: REUSE DETECTED → family revoked
                                                               the winner's brand-new token is now dead: the real user is logged out
```

That is the result I measured, and it is a real support problem (random logouts). The usual fix is a **grace window**: when the presented token was revoked *very recently* (10 seconds) **and** has a `replaced_by_id`, treat it as a concurrent retry: answer `409 REFRESH_IN_PROGRESS` (or return the already-issued successor if you can) and do **not** revoke the family. The client retries once with the new token it already has or will receive. With the grace window in place the same race gave `[ok, rejected: "rotated moments ago, no family revoke"]`.

Two details I learned from the first version of my experiment:

- The grace window **only works if the rotation is one transaction**. My first attempt revoked the token and linked `replaced_by_id` in separate statements, and the loser looked the row up in between: it saw "revoked, no successor yet" and revoked the family anyway. Wrap claim, insert and link in `prisma.$transaction`, so the loser's lookup sees either nothing or the complete result.
- Do **not** `throw` inside the transaction after revoking a family: the exception rolls the revocation back. Return a result (`{ kind: 'reused' }`), let the transaction commit, then throw the `401` outside it.

The grace window is a deliberate security trade: for 10 seconds a replayed token is not treated as theft. Keep it short, and log graced retries so a flood of them stands out.

### Logout, logout everywhere, password change

- **Logout**: revoke the family of the presented refresh token (`UPDATE … SET revoked_at = now() WHERE family_id = $1 AND revoked_at IS NULL`). The access token already issued works until it expires (at most 15 minutes): that is the price of the design, and it is why access tokens are short.
- **Logout everywhere / password change / "I lost my phone"**: revoke all families of the user. Add a `tv` (token version) check if you cannot tolerate the 15-minute tail (Day 59, option 3).
- **Cleanup**: expired and long-revoked rows are garbage. Delete rows whose `family_expires_at` passed more than a week ago in a scheduled job (Day 86). Keep recently revoked rows: reuse detection needs them.

### Delivering the tokens

| Client | Access token | Refresh token |
| --- | --- | --- |
| Mobile / server-to-server | JSON body, kept in memory | JSON body, kept in secure storage (keychain / keystore) |
| Browser app | JSON body, kept in JavaScript memory | `HttpOnly; Secure; SameSite=Strict; Path=/v1/auth` cookie, so scripts cannot read it and it is sent only to the auth endpoints |

A cookie scoped to `Path=/v1/auth` cannot use the `__Host-` prefix (which requires `Path=/`); choose the narrow path and `SameSite=Strict`, and still protect `/auth/refresh` against CSRF (it is cheap: require a custom header such as `X-Requested-With`, or read the cookie only on `POST` with a JSON content type; Day 66). The lab returns both tokens in JSON (the W9 checkpoint), and the Build adds the cookie variant for browsers.

## Code

`src/modules/auth/refresh.service.ts`:

```ts
import { createHash, randomBytes, randomUUID } from 'node:crypto';
import type { PrismaClient } from '@prisma/client';

import { config } from '../../config/env.js';
import { InvalidRefreshTokenError, RefreshInProgressError } from '../../lib/errors.js';
import { logger } from '../../lib/logger.js';

const sha256 = (value: string): string => createHash('sha256').update(value).digest('hex');
const newToken = (): string => randomBytes(32).toString('base64url');

export interface IssuedRefresh { token: string; userId: string }
type Outcome =
  | { kind: 'rotated'; token: string; userId: string }
  | { kind: 'invalid' }
  | { kind: 'in-progress' }
  | { kind: 'reused'; userId: string; familyId: string };

export class RefreshService {
  constructor(private readonly prisma: PrismaClient) {}

  /** Start a family at login. */
  async start(userId: string): Promise<IssuedRefresh> {
    const token = newToken();
    const familyExpiresAt = new Date(Date.now() + config.REFRESH_FAMILY_DAYS * 86_400_000);
    await this.prisma.refreshToken.create({
      data: { userId, tokenHash: sha256(token), familyId: randomUUID(), familyExpiresAt, expiresAt: this.idleExpiry(familyExpiresAt) },
    });
    return { token, userId };
  }

  /** Rotate. One transaction; the verdict is returned, never thrown inside it. */
  async rotate(presented: string): Promise<{ token: string; userId: string }> {
    const hash = sha256(presented);
    const outcome = await this.prisma.$transaction(async (tx): Promise<Outcome> => {
      const claimed = await tx.$queryRaw<{ id: string; user_id: string; family_id: string; family_expires_at: Date }[]>`
        UPDATE refresh_tokens SET revoked_at = now()
         WHERE token_hash = ${hash} AND revoked_at IS NULL AND expires_at > now() AND family_expires_at > now()
        RETURNING id, user_id, family_id, family_expires_at`;
      if (claimed[0]) {
        const row = claimed[0];
        const token = newToken();
        const next = await tx.refreshToken.create({
          data: { userId: row.user_id, tokenHash: sha256(token), familyId: row.family_id, familyExpiresAt: row.family_expires_at, expiresAt: this.idleExpiry(row.family_expires_at) },
          select: { id: true },
        });
        await tx.refreshToken.update({ where: { id: row.id }, data: { replacedById: next.id } });
        return { kind: 'rotated', token, userId: row.user_id };
      }
      const known = await tx.refreshToken.findUnique({ where: { tokenHash: hash } });
      if (!known || known.revokedAt === null) return { kind: 'invalid' };           // unknown, or expired and never used
      const ageMs = Date.now() - known.revokedAt.getTime();
      if (known.replacedById && ageMs < config.REFRESH_GRACE_SECONDS * 1000) return { kind: 'in-progress' };   // a concurrent retry, not theft
      await tx.refreshToken.updateMany({ where: { familyId: known.familyId, revokedAt: null }, data: { revokedAt: new Date() } });
      return { kind: 'reused', userId: known.userId, familyId: known.familyId };
    });

    switch (outcome.kind) {
      case 'rotated': return { token: outcome.token, userId: outcome.userId };
      case 'in-progress': throw new RefreshInProgressError();
      case 'reused':
        logger.warn({ event: 'refresh_token_reuse', userId: outcome.userId, familyId: outcome.familyId }, 'refresh token reuse detected: family revoked');
        throw new InvalidRefreshTokenError();
      default: throw new InvalidRefreshTokenError();
    }
  }

  async revokeFamilyOf(presented: string): Promise<void> {
    const row = await this.prisma.refreshToken.findUnique({ where: { tokenHash: sha256(presented) }, select: { familyId: true } });
    if (row) await this.prisma.refreshToken.updateMany({ where: { familyId: row.familyId, revokedAt: null }, data: { revokedAt: new Date() } });
  }

  async revokeAllFor(userId: string): Promise<number> {
    return (await this.prisma.refreshToken.updateMany({ where: { userId, revokedAt: null }, data: { revokedAt: new Date() } })).count;
  }

  private idleExpiry(familyExpiresAt: Date): Date {
    return new Date(Math.min(Date.now() + config.REFRESH_IDLE_DAYS * 86_400_000, familyExpiresAt.getTime()));
  }
}
```

Configuration and errors:

```ts
// env.ts
REFRESH_IDLE_DAYS: z.coerce.number().int().positive().default(7),
REFRESH_FAMILY_DAYS: z.coerce.number().int().positive().default(30),
REFRESH_GRACE_SECONDS: z.coerce.number().int().min(0).max(60).default(10),

// errors.ts
export class InvalidRefreshTokenError extends AppError { constructor() { super(401, 'INVALID_REFRESH_TOKEN', 'Invalid or expired refresh token'); } }
export class RefreshInProgressError extends AppError { constructor() { super(409, 'REFRESH_IN_PROGRESS', 'This refresh token was just used; retry with the newest token'); } }
```

Routes (`src/modules/auth/auth.routes.ts`):

```ts
const refreshBody = z.object({ refreshToken: z.string().min(40).max(64) }).strict();

router.post('/auth/login', loginLimiter, async (req, res) => {
  const { email, password } = loginSchema.parse(req.body);
  const user = await users.verifyCredentials(email, password);
  const access = await signAccessToken(user);
  const refresh = await refreshes.start(user.id);
  res.setHeader('Cache-Control', 'no-store');
  res.json({ accessToken: access.token, refreshToken: refresh.token, tokenType: 'Bearer', expiresIn: access.expiresIn });
});

router.post('/auth/refresh', refreshLimiter, async (req, res) => {
  const { refreshToken } = refreshBody.parse(req.body);
  const rotated = await refreshes.rotate(refreshToken);
  const user = await users.findPublicById(rotated.userId);          // role may have changed since the last token
  if (!user) throw new InvalidRefreshTokenError();                   // the user was deleted
  const access = await signAccessToken(user);
  res.setHeader('Cache-Control', 'no-store');
  res.json({ accessToken: access.token, refreshToken: rotated.token, tokenType: 'Bearer', expiresIn: access.expiresIn });
});

router.post('/auth/logout', async (req, res) => {
  await refreshes.revokeFamilyOf(refreshBody.parse(req.body).refreshToken);
  res.status(204).end();                                             // idempotent: unknown token is still 204
});

router.post('/auth/logout-all', requireAuth, async (req, res) => {
  res.json({ revoked: await refreshes.revokeAllFor(req.auth!.userId) });
});
```

The browser variant (a flag or a second route) sets the cookie instead of returning the token in the body:

```ts
res.cookie('refresh', refresh.token, { httpOnly: true, secure: config.COOKIE_SECURE, sameSite: 'strict', path: '/v1/auth', maxAge: config.REFRESH_IDLE_DAYS * 86_400_000 });
```

## Build (20 min)

**Goal:** login, refresh, logout and logout-all with rotation and reuse detection, and tests that prove the race handling.

**Steps**

1. Write and apply the migration above. Add the three settings to `loadConfig` and `.env.example`. Add `replacedBy`/`family` fields to `schema.prisma` and regenerate the client.
2. Implement `RefreshService`, the two error classes and the four routes. Add a `refreshLimiter` (Day 54) keyed by IP. The login response now returns both tokens.
3. Check the table by hand after a login and a refresh: two rows, the first with `revoked_at` set and `replaced_by_id` pointing to the second, the same `family_id`, `token_hash` 64 hex characters, **no** column holding the raw token.
4. **Reuse test**: login (`A`), refresh `A → B`, refresh `B → C`, then present `A` after the grace window (set `REFRESH_GRACE_SECONDS=0` for the test). Expect `401 INVALID_REFRESH_TOKEN`, a `refresh_token_reuse` warning in the log, and that `C` is now also rejected.
5. **Race test** (`scripts/refresh-race.mjs`): fire two `POST /auth/refresh` with the same token at the same moment (`Promise.all`). Expect exactly one `200` and one `409 REFRESH_IN_PROGRESS`, and the winner's new refresh token still works. Then set `REFRESH_GRACE_SECONDS=0` and show the same race now revokes the family and the winner's token stops working; record both results in `notes/day-060.md`.
6. **Atomicity experiment**: temporarily split `rotate` so the claim, the insert and the `replacedById` update are separate non-transactional calls, rerun the race with the grace window on, and show that the loser can still trigger a family revoke. Restore the transaction.
7. **Lifetime tests**: with SQL, set `expires_at` in the past (expect `401`); set `family_expires_at` in the past on a token that is otherwise valid (expect `401`); and show that a refresh near the end of the family's life gets an `expires_at` capped at `family_expires_at` (`idleExpiry`).
8. **Logout and logout-all**: log in on two "devices" (two families), `logout` one and show the other still refreshes; `logout-all` and show both fail. Show the access token from before the logout still works for up to its lifetime on `/me`, and write two sentences in `notes/day-060.md` on why that is acceptable here and when it would not be.
9. Browser variant: set the cookie in a second login route, scope it to `Path=/v1/auth`, and show (with `curl -v`) that the cookie is sent to `/v1/auth/refresh` and **not** to `/v1/products`.
10. Add a short "token lifecycle" section to `docs/auth.md`: lifetimes, what is stored where, the rotation diagram, and the grace-window trade-off.

**Acceptance criteria**

```bash
LOGIN=$(curl -s -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"ana@x.test","password":"correct horse battery"}')
RT=$(echo "$LOGIN" | jq -r .refreshToken)
curl -s -X POST localhost:3000/v1/auth/refresh -H 'Content-Type: application/json' -d "{\"refreshToken\":\"$RT\"}" | jq -c '{a: (.accessToken|length), r: (.refreshToken != "'$RT'")}'     # new tokens, r:true
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/auth/refresh -H 'Content-Type: application/json' -d "{\"refreshToken\":\"$RT\"}"     # 409 within the grace window, then 401 after it
psql "$DATABASE_URL" -c "select count(*) total, count(revoked_at) revoked, count(distinct family_id) families from refresh_tokens"                    # a reused token revokes its whole family
node scripts/refresh-race.mjs       # one 200 and one 409; with grace=0 the family is revoked
node scripts/refresh-check.mjs      # rotation, reuse, expiry, absolute lifetime, logout, logout-all all pass
```

<details>
<summary>Solution notes</summary>

- **`$queryRaw` for the claim.** Prisma's `updateMany` returns only a count, but you need the row's `user_id`, `family_id` and `family_expires_at`; `UPDATE … RETURNING` through `$queryRaw` is the right tool (Day 46). Keep the SQL parameterized (tagged template).
- **Why `READ COMMITTED` is enough.** The loser blocks on the row lock until the winner commits, then re-checks `revoked_at IS NULL` against the committed row and updates zero rows. No `SERIALIZABLE` and no explicit `FOR UPDATE` is needed for the claim itself.
- **The "unknown vs expired vs reused" lookup** happens in the same transaction on purpose: it must see either the pre-rotation state or the committed post-rotation state, never a half state.
- **What to return from the grace branch.** Returning the already-issued successor would need the plaintext token, which you do not store; hence `409` and a client rule: "on `REFRESH_IN_PROGRESS`, wait 200 ms and re-read the token you saved from the other request, or retry with it".
- **Single-flight in the client.** The cleanest cure for tab races is on the client: one in-flight refresh promise shared by all callers (Day 51's single-flight idea). The grace window is the server's safety net, not a replacement.
- **Hash index.** `token_hash` has a unique index, so the claim is an index lookup; `family_id` and `user_id` indexes serve the revocations.
- **Alerting.** Count `refresh_token_reuse` events per user and globally; a spike is either a client bug or an attack.

</details>

## Pitfalls

- **Storing the refresh token itself** (plaintext) in the database.
- **Using a long-lived JWT as the refresh token**: no revocation, no rotation, no reuse detection.
- **Reusable refresh tokens** (no rotation), so a stolen token works for weeks undetected.
- **Rotation without families or reuse detection**: the replay of an old token is simply rejected and the thief's successor token keeps working.
- **Reuse detection without a grace window**: parallel tabs and client retries log users out at random.
- **Rotation as several separate statements** (claim, insert, link) instead of one transaction: races and half states.
- **Throwing inside the transaction after revoking the family**: the revocation is rolled back and the detection does nothing.
- **A check-then-update** (`SELECT` the token, then `UPDATE` it) instead of one conditional `UPDATE … WHERE revoked_at IS NULL … RETURNING`: two requests both pass the check.
- **A sliding refresh lifetime with no absolute cap**: an active stolen session lives forever.
- **Accepting refresh tokens on API routes**, or access tokens on the refresh route; keep their audiences and endpoints separate.
- **Putting the refresh token in `localStorage`**, or in a cookie sent to every path.
- **Returning detailed reasons** ("revoked", "reused", "family killed") to the client; one `INVALID_REFRESH_TOKEN` for everything, with the detail in your logs.
- **Forgetting that access tokens outlive logout** for up to their lifetime; do not make them an hour long.
- **Never cleaning up** expired rows, so the table and its indexes grow without bound.
- **Not rate limiting `/auth/refresh`.**
- **Re-reading the role from the old token** instead of from the database at refresh time, so a demoted user keeps admin rights for the whole session.

## Interview corner

**1. [J] Why use both an access token and a refresh token?**
The access token is short-lived and self-contained, so API calls are fast and stateless and a theft is short-lived. The refresh token is long-lived but stored server-side, used only at one endpoint, and revocable. Together they give cheap verification on the hot path and revocation and session control on a rare path.
*Follow-up: where should the refresh token live in a browser?* An `HttpOnly`, `Secure`, `SameSite` cookie scoped to the auth path, so scripts cannot read it; the access token stays in memory.

**2. [M] What is refresh-token rotation and why do it?**
Each refresh invalidates the presented token and issues a new one. A stolen token then becomes detectable: whoever uses the old one second presents an already-used token. Without rotation a stolen refresh token is a silent, long-lived credential.
*Follow-up: what do you do when you detect reuse?* Revoke the whole token family (the login session), reject the request, log a security event, and make the user authenticate again.

**3. [M] How do you store refresh tokens?**
Only a hash (SHA-256 is enough for a 256-bit random token), with the family id, expiry times, a revoked timestamp and a link to the successor, behind a unique index on the hash. Never the raw token, never a reversible encryption.
*Follow-up: why not argon2?* The token is not guessable, so slowing guesses buys nothing, and argon2 would add latency to every refresh.

**4. [M] Two browser tabs refresh at the same time with the same token. What happens, and how do you avoid logging the user out?**
The first wins; the second presents a just-revoked token, which looks like reuse and would revoke the family. Mitigate on the server with a transaction and a short grace window that treats a very recent, already-replaced token as a concurrent retry (`409`, no revocation), and on the client with a single shared in-flight refresh.
*Follow-up: what does the grace window cost in security?* For a few seconds a replayed token is not flagged as theft; keep it short and log graced retries.

**5. [M] How do you make token rotation safe under concurrency in SQL?**
Claim the token with a single conditional `UPDATE … WHERE token_hash = ? AND revoked_at IS NULL AND expires_at > now() RETURNING …` inside a transaction that also inserts the successor and links it. Row locking makes the second request wait and then match zero rows, so exactly one request wins.
*Follow-up: why not `SELECT` then `UPDATE`?* Both requests can read "not revoked" before either writes, and both would succeed.

**6. [M] What does logout mean with JWT access tokens?**
Revoke the refresh token family so no new access tokens can be issued; the current access token remains valid until it expires. If that tail is unacceptable, shorten access tokens or add a per-user token version or `jti` denylist checked on each request, which costs a lookup.
*Follow-up: and for password change?* Revoke all the user's families and bump the version.

**7. [S] Design the session model for a mobile app, a web app and a partner API, with the ability to see and revoke devices.**
One identity service issues 15-minute access tokens and rotating refresh tokens per device (a family per login with device name, last-used time and IP stored), so a user can list sessions and revoke one family or all. Browser: refresh token in a scoped `HttpOnly` cookie plus a CSRF header requirement; mobile: refresh token in the platform keystore with biometric gating; partners: OAuth client credentials with scoped, short-lived tokens and rotating secrets. Add reuse detection with alerts, step-up authentication for sensitive actions, absolute session limits, rate limits on refresh, and an audit log.
*Follow-up: how do you handle a million active families at scale?* Index by hash and user, partition or archive old rows, keep cleanup jobs, and consider moving the hot lookup to Redis with the database as the system of record.

## In a real codebase

This service never issues tokens, but it handles the opposite end of the problem, long-lived credentials with no rotation, and the contrast is instructive. [src/grpc/client.ts](../../../../src/grpc/client.ts) attaches one static secret to every outgoing call: `createAuthMetadata()` sets `authorization: Bearer <config.mdhGrpc.apiKey>`, the same key for the life of the deployment, and the channel is built with `grpc.credentials.createInsecure()`, i.e. without TLS. Today's lesson explains what that setup gives up: the key cannot expire or be rotated without a deploy, there is no way to tell one holder from another, and a leaked key works until someone notices; on an unencrypted channel it also travels in the clear, which is acceptable only on a trusted internal network. CLAUDE.md §5 documents the requirement (`Authorization: Bearer <MDH_GRPC_API_KEY>` on every RPC) because the external Python service dictates it; the service can only compensate with what it controls: keeping the key in config rather than code, never logging metadata, and limiting the call rate ([src/grpc/rate-limiter.ts](../../../../src/grpc/rate-limiter.ts), Day 54).

A second echo is in [src/lib/seba-client.ts](../../../../src/lib/seba-client.ts), whose errors carry a `kind`: `config`, `auth` and `schema` are "not worth retrying", `incomplete` and `transient` are. A `401` from the report server becomes `SebaError('auth', 'SEBA rejected the credentials …')` and fails the run instead of looping. That is the same rule as reuse detection: a rejected credential is a decision, not a glitch, and retrying it only hammers the server (or, for a refresh token, looks like an attack).

## Further reading

- RFC 6749, section 10.4 and RFC 9700 (OAuth 2.0 Security Best Current Practice), on refresh token rotation and reuse detection: https://www.rfc-editor.org/rfc/rfc9700
- OWASP, "JSON Web Token for Java Cheat Sheet" (token revocation and storage sections apply beyond Java): https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html
- Auth0, "Refresh Token Rotation": https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation
- PostgreSQL documentation, "UPDATE ... RETURNING" and "Transaction Isolation: Read Committed": https://www.postgresql.org/docs/current/transaction-iso.html
