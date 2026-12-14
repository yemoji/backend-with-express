# Day 57: Password storage: hashing vs encryption, bcrypt and argon2, salts, timing-safe comparison

**Day 57 · Phase 3: Authentication and security · Week 9 · Level: Mid**

## Goal

By the end of today you can:

- explain why passwords are **hashed with a slow, salted, purpose-built function** (not encrypted, not SHA-256), and what each of salt, pepper and cost parameters adds;
- implement registration and credential verification with `argon2` (and read a `bcrypt` hash), tune the cost on real hardware, and upgrade old hashes on login;
- write a login path that does not leak whether an email exists, through its answers **or its timing**, and compare secrets with `timingSafeEqual` correctly.

## Recall (10 min)

1. (Yesterday) Why can an error after the first byte of a streamed response never become a `500`?
2. (Day 4) Which kinds of work run in libuv's thread pool, and what is its default size?
3. (Day 38) How do you make `A@x.test` and `a@X.test` collide in a unique constraint?

<details>
<summary>Answers</summary>

1. The status line and headers were already sent, so the status is `200` for good; the server can only destroy the connection, which the client sees as a truncated body.
2. Work with no non-blocking OS interface: file-system calls, DNS lookups through `getaddrinfo`, some `crypto` functions (key derivation, random bytes), zlib. The default size is 4 threads (`UV_THREADPOOL_SIZE`).
3. A unique index on an expression, `create unique index users_email_lower_key on users (lower(email))`, or normalize to lower case in the application and add a `CHECK (email = lower(email))` constraint so no code path can store a different form.

</details>

## Concept (25 min)

> The numbers below were measured on the machine that wrote this course (a laptop, Node 22, `argon2` 0.45, `bcrypt` 6.0). Your absolute times will differ; the ratios and shapes are the lesson. Parameter recommendations come from the OWASP Password Storage Cheat Sheet as I know it: see the `> Verify:` note.

### The threat model

You do not hash passwords to protect them from your *running* service; the service can check them. You hash them for the day the **database leaks**: an SQL injection, a stolen backup, a laid-off administrator, a log that captured a row. At that moment the attacker holds `users.password_hash` and can guess offline, at the speed of their hardware, with no rate limit and no lockout. The only protection left is that **each guess costs real work**. A password store is therefore designed so that:

1. a leaked table does not reveal passwords directly (one-way);
2. identical passwords do not look identical, and one guess cannot be tested against all users at once (salt);
3. each guess is expensive for the attacker and affordable for you (a deliberately slow, memory-hungry function);
4. the cost can be raised later as hardware improves.

### Hashing is not encryption, and not encoding

| | Reversible? | Key? | Use for |
| --- | --- | --- | --- |
| **Encoding** (base64, hex, URL-encoding) | yes, by anyone | no | representation only; never protection |
| **Encryption** (AES-GCM) | yes, with the key | yes | data you must read back later (an access token for another system, a document) |
| **Hash** (SHA-256) | no | no | integrity, fingerprints, cache keys; fast on purpose |
| **Password hash** (argon2id, bcrypt, scrypt) | no | no (plus a salt) | verifying a password you never need to read back |

Encrypting passwords is wrong because the service must hold the key: whoever steals the table usually steals the key (same server, same deployment), and then gets every password in clear. A password hash has no key to steal. Encoding is not protection at all: base64 is a format.

### Why SHA-256 is the wrong hash

SHA-256 is designed to be **fast**. I hashed 100,000 short passwords with it in **115 ms on one core: about 870,000 guesses per second**, and a GPU does billions. A leaked table of SHA-256 hashes falls to a dictionary of common passwords in minutes. Password hashing functions are designed to be slow and, better, **memory-hard**: each guess needs, say, 19 MiB of RAM, which makes parallel guessing on GPUs and custom hardware far less efficient.

### Salt, pepper, cost

- **Salt**: a random value (at least 16 bytes) generated **per password** and stored next to the hash. It makes two users with the same password produce different hashes (I hashed `"same"` twice: the strings differ and both verify) and defeats precomputed tables (rainbow tables) and "crack one hash, find every user with that password". A salt is **not a secret**. The libraries generate it and embed it in the hash string; you never handle it.
- **Cost parameters**: how much time and memory one hash takes (below). They are embedded in the hash string too, so each stored hash says how it was made, which is what lets you raise the cost later.
- **Pepper**: a secret value (an application-wide key) mixed in (for example an HMAC of the password with the pepper before hashing), stored **outside the database** (an environment secret or a KMS). If only the database leaks, the attacker cannot even start guessing. It is an extra layer with real costs: rotating it is hard (you must keep old peppers to verify old hashes), losing it locks every user out, and it does not help if the whole server is compromised. Many teams skip it and invest in a strong cost setting; if you use one, treat it as defense in depth, never a replacement for salt and cost.

### The algorithms

| | argon2id | scrypt | bcrypt |
| --- | --- | --- | --- |
| Year, standard | 2015, RFC 9106 | 2009, RFC 7914 | 1999 |
| Memory-hard | yes (tunable) | yes | no (4 KiB, fixed) |
| Parameters | memory `m`, iterations `t`, parallelism `p` | `N`, `r`, `p` | cost (work factor, `2^cost` rounds) |
| Output | PHC string `$argon2id$v=19$m=…,t=…,p=…$salt$hash` | you assemble it | 60-character `$2b$12$…` string |
| Input limit | none practical | none practical | **72 bytes** |
| In Node | the `argon2` package (native) | built-in `crypto.scrypt` | the `bcrypt` package (native) |

**Use argon2id for new systems** (it combines the side-channel resistance of argon2i with the GPU resistance of argon2d). Use bcrypt where you must (legacy data, platforms without argon2) with a cost of at least 10; scrypt is fine and needs no dependency, but you must encode the parameters yourself. PBKDF2 is the choice when a standard (FIPS) requires it, with very high iteration counts.

**The formats I produced** (a salt and a hash, with the parameters visible):

```text
argon2id: $argon2id$v=19$m=65536,t=3,p=4$3yJ19GXMDDzfkMQetSnlJg$ocQJ5AMimHs+nzNTuOTTB8J4ETCJHpm1nbVjBkrsgnQ
bcrypt:   $2b$12$gr3.bK/MZGi41v4S3bwnHOasA71KpmqOjhVHl/YOTUW4WaRLdejxi        (60 characters, cost 12)
```

The `argon2` package's defaults in this version are argon2id with 64 MiB of memory, 3 iterations and parallelism 4. **Pass your own parameters** so the cost is a decision in your code and configuration, not an accident of a library version.

> Verify: the OWASP Password Storage Cheat Sheet's minimum recommendation for argon2id is, as I know it, at least 19 MiB of memory with 2 iterations and parallelism 1 (or equivalents such as 46 MiB with 1 iteration), and a bcrypt cost of at least 10. Check the current page before you fix numbers in a production policy.

### Choosing the cost: measure on your hardware

The goal is "as slow as you can afford for one login, because the attacker pays it per guess". A common target is **100–500 ms** on the production machine for an interactive login. My measurements:

| Setting | Time per hash |
| --- | --- |
| argon2id `m=19456 KiB, t=2, p=1` | 19 ms |
| argon2id `m=47104 KiB, t=1, p=1` | 31 ms |
| argon2id `m=65536 KiB, t=3, p=1` | 106 ms |
| bcrypt cost 10 / 12 / 14 | 45 / 180 / 718 ms |
| scrypt `N=2^17, r=8, p=1` | 315 ms |

Each bcrypt cost step doubles the time. For argon2, raise memory and iterations until the per-hash time reaches your target, then check the **memory** consequence: each concurrent hash holds `m` KiB, so 20 simultaneous logins with `m=64 MiB` need over 1 GiB. Cost has to be affordable at your *peak login rate*, which is exactly why the login endpoint must also be rate limited (Day 54, Day 67): otherwise cheap requests become an expensive denial of service.

**Where the work runs.** Both packages hash on libuv's thread pool, not on the JavaScript thread (Day 4), so the event loop stays free. But the pool has **4 threads by default**: one hash took 46 ms, **eight started together took 336 ms**, because they queue four at a time (and my default `p=4` also occupies several cores per hash). The pool is shared with file-system, DNS and zlib work, so a burst of logins can delay unrelated requests. Keep `p=1` unless you have measured otherwise, cap login concurrency, and raise `UV_THREADPOOL_SIZE` only deliberately.

### Details that matter in a verification function

1. **A password is bytes, not a trimmed string.** Do not trim or change the case of a password. Allow all characters including spaces and Unicode. **Normalize Unicode** (NFKC is the common choice) before hashing: the same visible `é` can be one code point or two, and I measured that a hash made from the first form does **not** verify the second form unless both are normalized first.
2. **Length limits.** Minimum 8 characters at the least (longer is better; passphrases are good), and a **maximum** (64–128) so that nobody posts a 10 MB "password" to burn CPU and memory in the validator and the hasher. Do not impose composition rules ("one capital, one symbol"); check against a list of **breached or common passwords** instead (the HIBP range API is built for this, and its k-anonymity design sends only a 5-character hash prefix). > Verify: current NIST SP 800-63B minimum-length wording (the revision's numbers differ between single-factor and multi-factor use).
3. **bcrypt silently truncates at 72 bytes.** I hashed `"x"×72 + "DIFFERENT TAIL"` and then checked the 72-character `"x"` string against it: **they matched**. An 80-character password behaved the same way. Argon2 has no such limit (the same test returned `false`). If you must use bcrypt, pre-hash long passwords (for example `base64(sha256(password))`, 44 characters) or reject over-long ones.
4. **Never compare hashes yourself.** `argon2.verify(hash, password)` and `bcrypt.compare` do the comparison correctly. A hand-written `hash === stored` with early exit is a timing leak (next section).
5. **Rehash on login.** Parameters age. `argon2.needsRehash(hash, options)` returned `false` for a hash made with the same options and `true` when I asked for a higher memory cost. On a **successful** login (the only moment you hold the plaintext), if the stored hash is old or is bcrypt, hash again with the current settings and update the row.
6. **Store the whole PHC/bcrypt string** in one `text` column (`password_hash`). Never log it, never return it from an API, never put it in a JWT, and remove it from Prisma results that leave the service layer.

### Timing and enumeration: the login that leaks

A login endpoint can leak which emails are registered through three channels: the **status/body** (`404 USER_NOT_FOUND` vs `401 WRONG_PASSWORD`), the **response time**, and the **registration/reset flows**. I measured the second:

```text
unknown user, no dummy hash :   0.01 ms
known user, wrong password  :  48.6 ms
```

A difference of three orders of magnitude, readable over the network. The fix is to always do the same work: when the user does not exist, **verify the password against a precomputed dummy hash** made with the same parameters, then fail identically.

```text
with a dummy hash:  known user 57.2 ms   unknown user 46.1 ms        (the same order of magnitude; the rest is noise)
```

Also return the **same status and the same message** for both cases (`401 INVALID_CREDENTIALS`, "Invalid email or password"), apply the rate limiter keyed by IP and email (Day 54) *before* hashing, and remember the other doors: a registration endpoint that answers `409 EMAIL_TAKEN` reveals an account exists (accept that trade-off knowingly for usability, or answer "check your email" in both cases), and so does a password-reset form that says "no such user".

### `timingSafeEqual`: comparing secrets you hold

When you compare a secret with something the caller sends (an API key, an HMAC signature, a webhook token), `a === b` returns as soon as the first byte differs, so response time tells the attacker how many leading bytes were right. `crypto.timingSafeEqual(a, b)` compares in time that does not depend on where the bytes differ. Two rules:

- Both arguments must be `Buffer`s (or typed arrays) of **equal length**. With different lengths it **throws** (`ERR_CRYPTO_TIMING_SAFE_EQUAL_LENGTH`, which I reproduced), and checking the lengths first leaks the length.
- The standard trick is to compare **digests**: `timingSafeEqual(sha256(provided), sha256(expected))`. Both are 32 bytes whatever the inputs, so there is no exception and no length leak. This repository's diagnostics guard does exactly this (see the end of the lesson).

You do **not** need `timingSafeEqual` for password verification (the library's `verify` already compares in constant time), and you must not use it as a substitute for hashing: an equality check on plaintext secrets stored in the database is the vulnerability, not the timing.

## Code

Configuration (Day 33 pattern), added to `src/config/env.ts`:

```ts
// in the Zod schema
ARGON2_MEMORY_KIB: z.coerce.number().int().min(8192).default(19456),
ARGON2_TIME_COST: z.coerce.number().int().min(1).max(10).default(2),
ARGON2_PARALLELISM: z.coerce.number().int().min(1).max(8).default(1),
```

`src/lib/passwords.ts`:

```ts
import argon2 from 'argon2';
import bcrypt from 'bcrypt';

import { config } from '../config/env.js';

const options = (): argon2.Options => ({
  type: argon2.argon2id,
  memoryCost: config.ARGON2_MEMORY_KIB,
  timeCost: config.ARGON2_TIME_COST,
  parallelism: config.ARGON2_PARALLELISM,
});

export const MIN_LENGTH = 10;
export const MAX_LENGTH = 128;

// NFKC makes different encodings of the same visible text hash identically. Never trim or change case.
export const normalizePassword = (password: string): string => password.normalize('NFKC');

export const hashPassword = (password: string): Promise<string> => argon2.hash(normalizePassword(password), options());

// A real hash of a random value, computed once at startup with the SAME parameters as real hashes,
// so verifying against it costs the same as verifying a real user.
let dummyHash: Promise<string> | undefined;
const getDummyHash = (): Promise<string> => (dummyHash ??= argon2.hash(crypto.randomUUID(), options()));

export interface VerifyResult {
  ok: boolean;
  needsRehash: boolean;
}

export async function verifyPassword(storedHash: string | null, password: string): Promise<VerifyResult> {
  const candidate = normalizePassword(password);
  if (storedHash === null) {
    await argon2.verify(await getDummyHash(), candidate);        // same work, result ignored
    return { ok: false, needsRehash: false };
  }
  if (storedHash.startsWith('$2')) {                               // legacy bcrypt row: verify, then ask for an upgrade
    const ok = await bcrypt.compare(candidate, storedHash);
    return { ok, needsRehash: ok };
  }
  const ok = await argon2.verify(storedHash, candidate);
  return { ok, needsRehash: ok && argon2.needsRehash(storedHash, options()) };
}
```

`src/modules/users/users.schema.ts`:

```ts
import { z } from 'zod';

import { MAX_LENGTH, MIN_LENGTH } from '../../lib/passwords.js';

const email = z.string().trim().toLowerCase().email().max(254);        // normalized once, at the edge
const password = z.string().min(MIN_LENGTH, `at least ${MIN_LENGTH} characters`).max(MAX_LENGTH);   // never trimmed

export const registerSchema = z.object({ email, password }).strict();
export const loginSchema = z.object({ email, password: z.string().min(1).max(MAX_LENGTH) }).strict();   // do not reveal the policy to a login attempt
```

`src/modules/users/users.service.ts`:

```ts
import { ConflictError, InvalidCredentialsError } from '../../lib/errors.js';
import { hashPassword, verifyPassword } from '../../lib/passwords.js';
import type { UsersRepository } from './users.repository.js';

export interface PublicUser { id: string; email: string; role: string }

export class UsersService {
  constructor(private readonly users: UsersRepository) {}

  async register(email: string, password: string): Promise<PublicUser> {
    const passwordHash = await hashPassword(password);
    try {
      const user = await this.users.create({ email, passwordHash, role: 'customer' });   // role is never taken from the request
      return { id: user.id, email: user.email, role: user.role };
    } catch (err) {
      if (this.users.isUniqueViolation(err)) throw new ConflictError('EMAIL_TAKEN', 'An account with this email already exists');
      throw err;
    }
  }

  async verifyCredentials(email: string, password: string): Promise<PublicUser> {
    const user = await this.users.findByEmail(email);
    const result = await verifyPassword(user?.passwordHash ?? null, password);
    if (!user || !result.ok) throw new InvalidCredentialsError();            // one error, one message, for both cases
    if (result.needsRehash) await this.users.updatePasswordHash(user.id, await hashPassword(password)).catch(() => undefined);
    return { id: user.id, email: user.email, role: user.role };
  }
}
```

`src/lib/errors.ts` gains:

```ts
export class InvalidCredentialsError extends AppError {
  constructor() { super(401, 'INVALID_CREDENTIALS', 'Invalid email or password'); }
}
```

The routes (the `users` repository is a Prisma implementation behind an interface, Day 47):

```ts
router.post('/auth/register', asyncJson(async (req, res) => {
  const { email, password } = registerSchema.parse(req.body);
  res.status(201).json(await users.register(email, password));          // never include the hash; no tokens yet (Day 59)
}));

// Day 54's limiter (5 per minute per IP+email, fail-closed) stays in front of this route.
router.post('/auth/login', loginLimiter, asyncJson(async (req, res) => {
  const { email, password } = loginSchema.parse(req.body);
  res.json(await users.verifyCredentials(email, password));              // Day 59 replaces this body with tokens
}));
```

> `asyncJson` stands for whatever thin wrapper you already have in the controller layer; in Express 5 a plain `async (req, res) => {…}` handler works without it (Day 24).

The migration (Day 45) that makes the constraint match the code:

```sql
-- prisma/migrations/<timestamp>_users_email_lowercase/migration.sql
ALTER TABLE "users" ADD CONSTRAINT "users_email_lowercase" CHECK ("email" = lower("email"));
CREATE UNIQUE INDEX IF NOT EXISTS "users_email_key" ON "users" ("email");
```

## Build (20 min)

**Goal:** a registration and credential-verification path with a tuned cost, a legacy upgrade path, and no enumeration through timing.

**Steps**

1. `npm i argon2 bcrypt` (the course's library list names both). Add the three `ARGON2_*` settings to `loadConfig` and `.env.example`. Write the migration above (or its Prisma-schema equivalent plus a migration) and run `prisma migrate deploy`.
2. Write `scripts/password-bench.mjs`: for five `(memoryCost, timeCost)` pairs at `parallelism: 1`, time 10 hashes each and print the mean. Choose settings that give **150–300 ms** on your machine (or the closest the memory budget allows) and record the choice and the peak memory (`concurrency × memoryCost`) in `notes/day-057.md`.
3. Implement `passwords.ts`, the schemas, the service and the two routes. Registration returns `201` with `{ id, email, role }` and **never** the hash; a duplicate email returns `409 EMAIL_TAKEN` (use the repository's unique-violation translation from Day 44); a request body containing `role: "admin"` is rejected by `.strict()` (`422`).
4. Verify the stored value: `psql -c "select email, password_hash from users"` shows an `$argon2id$…` string, and two registrations with the same password produce different hashes.
5. **Timing check**: write `scripts/login-timing-check.mjs` (use `node:http`) that registers one user, then sends 20 wrong-password logins for the existing email and 20 for an unknown email, **to different IP addresses or with the limiter disabled by an environment flag for the test**, and prints the two mean times. They must be within 30% of each other. Then temporarily remove the dummy-hash branch and show that the unknown-email path becomes fast, as a record of what the defense prevents.
6. **Legacy upgrade**: insert a user whose `password_hash` is a bcrypt hash (generate it with `bcrypt.hash('legacy-password', 10)`), log in, and show that the row now holds an argon2id hash and that the second login still works.
7. **Bcrypt truncation**: write a short script that shows `bcrypt.compare` accepting a password that differs only after byte 72, and the same test failing against argon2. Add a note to `notes/day-057.md` on how you would handle long passwords if you had to stay on bcrypt.
8. **Unicode**: register with a password containing `é` as one code point, log in with the decomposed form (`e` + U+0301); it must work. Show what happens without `normalize`.
9. Add a test (a script or a unit test) that `timingSafeEqual` throws on different lengths and that the digest comparison does not, and reason in `notes/day-057.md` about where in Stockroom you would use it (webhook signatures on Day 69, API keys on Day 62).

**Acceptance criteria**

```bash
curl -s -X POST localhost:3000/v1/auth/register -H 'Content-Type: application/json' -d '{"email":"Ana@X.test ","password":"correct horse battery"}'    # 201 {"id":"…","email":"ana@x.test","role":"customer"}
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/auth/register -H 'Content-Type: application/json' -d '{"email":"ana@x.test","password":"another long password"}'   # 409
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/auth/register -H 'Content-Type: application/json' -d '{"email":"b@x.test","password":"correct horse battery","role":"admin"}'   # 422 (unknown key)
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/auth/register -H 'Content-Type: application/json' -d '{"email":"c@x.test","password":"short"}'                          # 422
curl -s -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"ana@x.test","password":"correct horse battery"}'   # 200 {"id":"…"}
curl -s -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"nobody@x.test","password":"whatever long enough"}'   # 401 {"error":{"code":"INVALID_CREDENTIALS",…}} (same body as a wrong password)
psql "$DATABASE_URL" -c "select left(password_hash, 30) from users limit 1"        # $argon2id$v=19$m=19456,t=2,p=1$…
node scripts/password-bench.mjs && node scripts/login-timing-check.mjs              # chosen cost 150–300 ms; known vs unknown email within 30%
```

<details>
<summary>Solution notes</summary>

- **Time the dummy path honestly.** Compute `getDummyHash()` once at startup (`await` it in the bootstrap) so the *first* unknown-email login does not pay for hashing the dummy as well as verifying against it.
- **The limiter must not be a timing oracle either.** Key it by IP and email *before* any lookup, and count attempts for unknown emails too, so "locked" cannot be used to probe which accounts exist.
- **`needsRehash` write failures** must not fail the login: the user is authenticated, the upgrade can happen next time (hence the swallowed error, which you should log).
- **Concurrency limit for hashing**: a small in-process semaphore (for example 4 concurrent hashes) keeps memory bounded: `concurrency × memoryCost`. Return `503` with `Retry-After` when the queue is long instead of letting the pool grow without bound.
- **Prisma and the hash column**: select only the fields you need (`select: { id, email, role }`) in every query that is not the login lookup, so the hash never travels through code that might serialize it.
- **bcrypt pre-hash for long passwords**: `bcrypt.hash(base64(sha256(normalized)), 12)`; the base64 form contains no NUL bytes and is 44 characters. Store a marker (a different prefix or column) so you know which scheme a row uses.

</details>

## Pitfalls

- **Storing plaintext, base64 or reversibly encrypted passwords.**
- **Fast hashes** (MD5, SHA-1, SHA-256, even salted) for passwords. Salting a fast hash does not make it slow.
- **A global or reused salt**, or inventing your own scheme (`sha256(salt + sha256(password))`). Use the library's output as it is.
- **Leaving library defaults** unreviewed; the cost is a decision.
- **A cost you never measured**, too low to matter or so high that twenty simultaneous logins exhaust memory.
- **Hashing on the JavaScript thread** (the synchronous variants, such as `bcrypt.hashSync`), which blocks every request.
- **bcrypt with long passwords** (silent truncation at 72 bytes) and bcrypt with a NUL byte.
- **Trimming or lower-casing the password**, composition rules, and truncating at an arbitrary short maximum; and the opposite: no maximum at all.
- **No Unicode normalization**, so the same password typed on two devices fails.
- **Different answers, or different time, for unknown email and wrong password.**
- **Comparing secrets with `===`** or `Buffer.compare` early-exit logic; using `timingSafeEqual` with unequal lengths (it throws, and a length pre-check leaks).
- **Returning the user row** (with `password_hash`) from `register`, `login`, `/me` or a list endpoint; logging request bodies that contain passwords (check your pino redaction paths, Day 27).
- **Taking `role` or `isAdmin` from the registration body** (mass assignment, Day 68).
- **Never upgrading old hashes**, so a 2018 cost setting protects you forever.
- **Putting the password in a URL or query string**, where access logs and proxies keep it.
- **Skipping the rate limiter on login**, so the hashing cost becomes a denial-of-service lever.

## Interview corner

**1. [J] How should passwords be stored?**
As the output of a slow, salted, purpose-built password hashing function (argon2id, or bcrypt/scrypt), one string per user in a single column, with cost parameters tuned to the hardware. Never plaintext, never encrypted, never a fast hash.
*Follow-up: why not encrypt them?* Encryption is reversible and needs a key the service must hold; a breach that exposes the table usually exposes the key too. A hash has nothing to steal.

**2. [J] What is a salt and why is it not secret?**
A random per-password value stored with the hash. It makes identical passwords produce different hashes and invalidates precomputed tables, so an attacker must attack each hash separately. Its job does not depend on secrecy; it only has to be unique and unpredictable enough.
*Follow-up: what is a pepper?* A secret key kept outside the database and mixed into the hash; it protects against a database-only leak but is hard to rotate and does not replace salt and cost.

**3. [J] Why is SHA-256 a bad password hash?**
It is built to be fast: roughly 870,000 guesses per second on one CPU core in my test and billions per second on GPUs, so a leaked table of common passwords falls quickly. Password hashes add deliberate cost (time and memory).
*Follow-up: does salting fix that?* It stops precomputation and shared work across users, not the per-guess speed.

**4. [M] Compare bcrypt, scrypt and argon2id.**
bcrypt: old, time-hard only, 72-byte input limit, 60-character output, still acceptable at cost ≥ 10. scrypt: memory-hard, parameters `N`, `r`, `p`, built into Node. argon2id: the current recommendation (RFC 9106), memory-hard with tunable memory, iterations and parallelism, resists both GPU and side-channel attacks. For new code choose argon2id; migrate bcrypt users on login.
*Follow-up: how do you choose the parameters?* Measure on production hardware to a per-hash target (100–500 ms), keep memory × peak concurrency affordable, and revisit yearly.

**5. [M] A user logs in successfully. How do you move them from bcrypt to argon2id?**
On a successful verification you hold the plaintext once: hash it with argon2id and update the row (optionally flagging the scheme). The same hook, using `needsRehash`, raises the cost of existing argon2 hashes when your parameters change. Users who never log in keep old hashes, so for a sunset date you can also wrap the old hash (argon2 over the bcrypt hash) as a bulk migration, verifying with the two-step scheme.
*Follow-up: why not rehash in a batch job?* You cannot: you do not have the passwords.

**6. [M] How can a login endpoint leak which accounts exist, and how do you prevent it?**
Through different status codes or messages, different response times (an unknown user skips the expensive hash, measured at 0.01 ms against 48 ms), different rate-limit behavior, and the registration and reset flows. Return one generic error, verify against a dummy hash of the same cost for unknown users, rate limit by IP and email before any lookup, and make registration and reset answer uniformly where the product allows it.
*Follow-up: is a generic message enough?* No, timing alone identifies users; and for registration, "email taken" is a real usability-versus-privacy trade-off that you decide knowingly.

**7. [M] What does `timingSafeEqual` do and when would you use it?**
It compares two buffers in constant time, so the duration does not reveal how many leading bytes match. Use it for secrets you hold in a comparable form, such as API keys, HMAC signatures and webhook tokens. Buffers must have equal length (otherwise it throws), so compare fixed-size digests of both values.
*Follow-up: do you use it to check passwords?* No. Verification goes through the hash library, which compares the derived hash in constant time.

**8. [S] Design the credential storage and login for a service with 5 million users and spiky traffic.**
Argon2id with parameters set from measured latency, a bounded hashing concurrency (a semaphore) sized to memory, a login endpoint behind per-IP and per-account rate limits and a global shed, and a separate small pool or worker for hashing so it cannot starve other thread-pool work. Uniform error responses with the dummy-hash defense, breached-password checks at registration and change, rehash-on-login with versioned parameters, session and refresh-token revocation on password change, MFA as the real defense against stolen passwords, and monitoring of failed-login rates and hashing latency. Passkeys or an external identity provider remove password storage entirely where possible.
*Follow-up: login traffic doubles during a credential-stuffing attack. What do you do?* Shed load before hashing (rate limits, CAPTCHA or proof-of-work for suspicious sources, IP reputation at the edge), keep hashing capacity for real users, alert, and force resets for accounts with confirmed breached credentials.

## In a real codebase

This service has no passwords of its own to store: CLAUDE.md §7 says authentication belongs to the shared API Gateway, which forwards the user in `X-USER-INFO`. The two places where it handles secrets show the two halves of today's lesson.

The comparison half is [src/middlewares/diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts). The ops key arrives in a request header and is compared with `timingSafeEqual(sha256(provided), sha256(expected))`, and the comment says why: "Hashing first gives both buffers the same length, which timingSafeEqual requires, and avoids leaking the expected key's length." That is the digest trick from this lesson, applied to a long random key (for which a fast hash is fine, because the key has high entropy and is not a human-chosen password: the slow hashes of today exist for low-entropy secrets). The same file returns `404` when the key is blank, so the endpoints "look like they do not exist", and it never logs the key itself, only the method, path and address.

The weak-hash half is [src/lib/ntlm.ts](../../../../src/lib/ntlm.ts), a hand-written NTLMv2 client for the SEBA report server. NTLMv2 starts from the "NT hash", `md4(utf16(credentials.password))` (line 227): an **unsalted MD4** of the password. It is the opposite of everything above, and it is there because the *protocol* requires it, not because anyone chose it; the file even carries its own pure-JavaScript MD4 because Node's OpenSSL 3 no longer ships it by default. Its header ends with a warning that fits today: "Never log any of the messages — the type 3 message is a password-equivalent challenge response", meaning that for this protocol the response is as sensitive as the password, since whoever captures it can authenticate. The lesson for your own systems is to treat hashes and derived credentials as secrets in their own right, and to see that a legacy protocol is a reason to isolate and document a weak primitive, not to copy it.

## Further reading

- OWASP, "Password Storage Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- RFC 9106, "Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications": https://www.rfc-editor.org/rfc/rfc9106
- NIST SP 800-63B, "Digital Identity Guidelines: Authentication and Lifecycle Management": https://pages.nist.gov/800-63-4/sp800-63b.html
- Node.js documentation, `crypto.timingSafeEqual` and `crypto.scrypt`: https://nodejs.org/docs/latest/api/crypto.html
- Troy Hunt, "I've Been Pwned: Pwned Passwords API (k-anonymity)": https://haveibeenpwned.com/API/v3#PwnedPasswords
