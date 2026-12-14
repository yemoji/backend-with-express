# Day 54: Redis for sessions, rate-limit counters, and distributed locks

**Day 54 · Phase 2: Data · Week 8 · Level: Mid**

## Goal

By the end of today you can:

- store sessions in Redis with a sliding expiry, and explain why a shared session store is what makes servers stateless;
- build an atomic fixed-window rate limiter with a Lua script, return correct `429` responses, and explain its boundary weakness and its failure policy;
- implement a distributed lock with `SET NX PX` and compare-and-delete release, and explain precisely why it is not a correctness guarantee and what fencing tokens add.

## Recall (10 min)

1. (Yesterday) How do you keep several instances' local caches within a bounded staleness?
2. (Two days ago) What two things does `Vary` change about a cache entry?
3. (Eighteen days ago, Day 36) Why is `timestamptz` the right type for event times?

<details>
<summary>Answers</summary>

1. Short TTLs, broadcast invalidation with a TTL backstop, version checks (a polled or fetched version), or an L1 with a very short TTL in front of Redis.
2. It adds the listed request headers' values to the cache key (one stored copy per combination) and warns caches that the response depends on them.
3. It stores an absolute instant (UTC) regardless of client time zones; `timestamp` without zone stores a wall-clock reading and loses the offset.

</details>

## Concept (25 min)

> The Redis commands and Lua scripts below were executed against `ioredis-mock` (see Day 50). Real-Redis behavior under failure (failover, network partitions, clock pauses) is described from the documentation, not measured.

### Sessions in Redis

A **session** is server-side state about a logged-in user (who they are, when they logged in), referenced by an opaque **session id** stored in a cookie (Day 58). Where the state lives decides whether your service is horizontally scalable:

- **In process memory**: instance A knows the session, instance B does not: the user is "logged out" when the load balancer picks another instance, so you would need sticky sessions (Day 99). It also dies on restart.
- **In Redis**: every instance reads the same `sess:<id>` key. Instances are interchangeable (**stateless**), sessions survive deploys, and expiry is a Redis feature.

The design:

```text
key:    stockroom:v1:sess:<random 128-bit id>
value:  JSON { userId, role, createdAt, ip, userAgent }       (small; never secrets in clear)
TTL:    absolute lifetime (e.g. 7 days) and/or idle timeout (e.g. 30 min): refresh with EXPIRE on activity = "sliding" expiry
index:  SADD stockroom:v1:user-sessions:<userId> <sessionId>  (to list or revoke all of a user's sessions)
```

Rules: the id is **long, random and unguessable** (`crypto.randomBytes(32)`), regenerated on login (against session fixation), deleted on logout, and revoked server-side when the password changes. A sliding TTL means `EXPIRE key 1800` on every authenticated request (verified: after a touch, `TTL` was reset to 2 in my 2-second test). Redis being down means nobody can authenticate: that dependency must be monitored, and the failure policy is **fail-closed** (a session you cannot verify is not a session). Day 58 builds this with `express-session` and a Redis store.

### Rate limiting with counters

A **rate limiter** caps how often a client may do something: per minute logins, per second API calls. It protects against brute force, abuse and accidental overload. The simplest algorithm is a **fixed window counter**: one key per (client, window), incremented on each request; if the count exceeds the limit, reject.

```text
key = ratelimit:login:<client>        INCR → n         first hit: set the window length (PEXPIRE)        n > limit → 429
```

Three details decide whether it is correct:

1. **Atomicity.** `INCR` and `PEXPIRE` as two commands is a bug: if the process dies between them the counter exists with **no expiry**, and the client is blocked **forever** (I reproduced it: `TTL` was `-1`, "no expiry"). Do both in a **Lua script** (atomic on the server), or `SET key 0 EX window NX` then `INCR`:

```lua
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('PEXPIRE', KEYS[1], ARGV[1]) end
local ttl = redis.call('PTTL', KEYS[1])
return { n, ttl }
```

I ran it with a limit of 5 per second: attempts 1 to 5 returned counts `1..5`, the 6th returned `6` (over the limit, so rejected), and after the window the counter restarted at `1`. The script also returns the remaining time (`PTTL`), which becomes the `Retry-After` header.

2. **The boundary burst.** A fixed window resets at a clock boundary, so a client can send the full limit just before the boundary and the full limit again just after: **2× the limit within a short span**. I simulated six requests in 200 ms across a boundary with a limit of 3 per second: all six were allowed. For brute-force protection that may be acceptable; for protecting capacity use a **sliding window** or **token bucket** (Day 101).
3. **What identifies "a client"?** The key choice is the policy. IP address (correct only behind a properly configured `trust proxy`: Day 17; shared NATs punish many users, and attackers rotate IPs), authenticated user id (best for APIs), API key, or a combination such as `login:<ip>:<username>` (limit attempts per account *and* per address, so one attacker cannot lock a victim out by guessing from many IPs, and one IP cannot try many accounts). Use a **coarser global limit** (per IP, generous) *and* **tight limits on sensitive actions** (login, password reset, order creation).

**The response**: `429 Too Many Requests` with `Retry-After: <seconds>` and, optionally, the IETF-draft headers `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` so well-behaved clients can slow down before being rejected. Use your standard error body (`RATE_LIMITED`).

> Verify: the `RateLimit-*` response headers were an IETF draft (`draft-ietf-httpapi-ratelimit-headers`) when this was written, and the exact header names have changed between drafts; check the current status before publishing them as part of a public contract. `Retry-After` is standard.

**Failure policy when Redis is down.** **Fail-open** (allow the request, log and alert) keeps the service available but removes protection; **fail-closed** (reject) keeps the protection but turns a cache outage into an outage. Choose per limiter: fail-open for general API throttling, fail-closed (or a conservative in-process fallback limiter) for login brute-force protection.

**Where else does this exist?** Your reverse proxy or API gateway usually offers rate limiting too (and should be the first layer: it rejects before your Node process spends anything). The application-level limiter in Redis complements it with knowledge of users and actions. In-process counters (a `Map`) only work for one instance: with N instances each allows N times the limit; this repository has an example of exactly that limit on the *outgoing* side (see "In a real codebase").

### Distributed locks

A **lock** makes sure only one worker does something at a time. In a single process a boolean or a promise chain works. Across processes you need a shared arbiter. The Redis idiom:

```text
acquire:  SET lock:nightly-snapshot <random token> NX PX 30000      OK = I hold it,  null = someone else does
release:  Lua:  if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end
```

- **`NX`** (only if absent) and **`PX`** (expiry in ms) in **one** command, so a crashed holder's lock expires on its own.
- A **random token** that identifies the holder; **release only if the stored token is yours** (compare-and-delete, in one atomic script). I tested the case this protects against: A's lock expired, B acquired it, then A, running late, tried to release: with the token check `DEL` was **not** executed (the script returned `0` and B still held the lock); a plain `DEL` would have removed **B's** lock.

#### Limits: a lock with an expiry is not mutual exclusion

The TTL is necessary (so crashed holders do not block forever), and it is also the flaw: **the holder can still be working after the lock expires**. A long garbage-collection pause, a slow network call or a stalled disk can outlast the TTL; the lock is released by Redis, a second worker acquires it, and now **two** workers believe they hold it. Also: if Redis fails over to a replica that had not yet received the key, the lock is simply gone (replication is asynchronous). The "Redlock" algorithm (locks on several independent Redis nodes) narrows the second problem and has been publicly criticized for its timing assumptions; the practical conclusion most engineers reach is:

- Use Redis locks for **efficiency**: avoiding duplicate work (one instance runs the nightly job, one request recomputes a cache entry). If two holders occasionally overlap, you waste work but nothing breaks.
- For **correctness** (money, stock, "exactly one winner"), do not rely on the lock alone. Use database constraints and conditional updates (Days 38 and 41), row locks inside a transaction, or **fencing tokens**.

A **fencing token** is a number that increases with every lock grant (`INCR fence:job`). The holder passes it to the protected resource with every write; the resource remembers the highest token it has seen and **rejects older ones**. If worker 1 pauses past its TTL, worker 2 gets a higher token and writes; when worker 1 wakes up and tries to write with its old token, the resource rejects it. This is the only way to make a time-based lock safe, and it requires the protected resource to participate (a database column compared in the `WHERE` clause works).

Alternatives to Redis locks: PostgreSQL **advisory locks** (Day 41; transactional, released when the session ends, and they live with the data, but need a database connection held), a database row with a lease, a single-writer queue, or a workflow engine that guarantees one execution per schedule (Day 86).

## Code

`src/lib/rate-limit.ts`:

```ts
import type Redis from 'ioredis';
import type { NextFunction, Request, RequestHandler, Response } from 'express';

import { TooManyRequestsError } from './errors.js';

const SCRIPT = `
local n = redis.call('INCR', KEYS[1])
if n == 1 then redis.call('PEXPIRE', KEYS[1], ARGV[1]) end
local ttl = redis.call('PTTL', KEYS[1])
return { n, ttl }`;

export interface RateLimitOptions {
  name: string;                              // part of the key and of log lines
  limit: number;                             // requests allowed per window
  windowSeconds: number;
  key: (req: Request) => string;             // who is "the client"
  failOpen: boolean;                         // what to do if Redis is unavailable
}

export function rateLimit(redis: Redis, opts: RateLimitOptions, onError: (err: unknown) => void): RequestHandler {
  return async (req: Request, res: Response, next: NextFunction) => {
    const redisKey = `stockroom:v1:rl:${opts.name}:${opts.key(req)}`;
    let count: number, ttlMs: number;
    try {
      [count, ttlMs] = (await redis.eval(SCRIPT, 1, redisKey, opts.windowSeconds * 1000)) as [number, number];
    } catch (err) {
      onError(err);
      if (opts.failOpen) return next();                                   // protection lost, service kept
      throw new TooManyRequestsError(opts.windowSeconds);                  // fail closed
    }
    const resetSeconds = Math.max(1, Math.ceil(ttlMs / 1000));
    res.set({ 'RateLimit-Limit': String(opts.limit), 'RateLimit-Remaining': String(Math.max(0, opts.limit - count)), 'RateLimit-Reset': String(resetSeconds) });
    if (count > opts.limit) throw new TooManyRequestsError(resetSeconds);   // sets Retry-After
    next();
  };
}
```

`src/lib/lock.ts`:

```ts
import { randomUUID } from 'node:crypto';
import type Redis from 'ioredis';

const RELEASE = `if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end`;
const EXTEND = `if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('pexpire', KEYS[1], ARGV[2]) else return 0 end`;

export interface Lock { token: string; fence: number; extend(ms: number): Promise<boolean>; release(): Promise<boolean> }

export async function tryLock(redis: Redis, name: string, ttlMs: number): Promise<Lock | null> {
  const key = `stockroom:v1:lock:${name}`;
  const token = randomUUID();
  if ((await redis.set(key, token, 'PX', ttlMs, 'NX')) !== 'OK') return null;
  const fence = await redis.incr(`${key}:fence`);                           // strictly increasing per grant
  return {
    token, fence,
    extend: async (ms) => (await redis.eval(EXTEND, 1, key, token, ms)) === 1,
    release: async () => (await redis.eval(RELEASE, 1, key, token)) === 1,
  };
}

export async function withLock<T>(redis: Redis, name: string, ttlMs: number, work: (lock: Lock) => Promise<T>): Promise<T | undefined> {
  const lock = await tryLock(redis, name, ttlMs);
  if (!lock) return undefined;                                              // someone else is doing it: skip
  try { return await work(lock); } finally { await lock.release(); }
}
```

Using the limiter:

```ts
const loginLimiter = rateLimit(redis, { name: 'login', limit: 5, windowSeconds: 60, key: (req) => `${req.ip}:${String(req.body?.email ?? '').toLowerCase()}`, failOpen: false }, (e) => logger.error({ err: e }, 'rate limiter unavailable'));
router.post('/auth/login', express.json({ limit: '4kb' }), loginLimiter, loginController);
app.use('/v1', rateLimit(redis, { name: 'global', limit: 300, windowSeconds: 60, key: (req) => req.ip ?? 'unknown', failOpen: true }, onError));
```

A fenced write (what the lock alone cannot give you):

```sql
UPDATE job_state SET result = $1, last_fence = $2 WHERE name = $3 AND last_fence < $2;   -- zero rows: a newer holder already wrote; stop
```

## Build (20 min)

**Goal:** add rate limiting to Stockroom, and use a Redis lock plus a fencing check for a job that must not run twice.

**Steps**

1. Implement `rateLimit` and use it: a global limiter (300 requests per minute per IP, fail-open) on `/v1`, and a strict limiter on a stub `POST /v1/auth/login` (5 per minute per IP+email, fail-closed). The stub returns `401 INVALID_CREDENTIALS` for any body (Week 9 implements it). Include the `Retry-After` header on `429`. Respect `trust proxy` (Day 17) when taking `req.ip`.
2. Tests (`scripts/rate-limit-check.mjs`): six rapid login attempts give five `401`s then `429` with `Retry-After`; a different email from the same IP has its own counter; after the window the counter resets (use `windowSeconds: 2` through an env override); with Redis stopped the global limiter lets requests through (and logs) while the login limiter returns `429`.
3. **Demonstrate the two bugs**: write `INCR` then `EXPIRE` as two separate commands in a naive variant, kill the process between them (simulate with an `process.exit()` in a debug path), and show the key with `TTL -1`; then the boundary burst: show 2× the limit across the window edge for a limit of 5 with a script that waits until 100 ms before the boundary.
4. Implement `lock.ts`. Write `scripts/lock-demo.mjs` that starts three processes (or three concurrent async tasks) all trying `withLock('nightly-snapshot', 5000, …)`; exactly one performs the work while the others skip. Then demonstrate the token check: acquire with a short TTL, sleep past it, let a second worker acquire, and show the first worker's `release()` returns `false` and does not remove the second worker's lock.
5. **Fencing**: simulate a protected resource (an in-memory object, or a `job_state` table) that rejects writes whose fence is lower than the last one it has seen. Reproduce the failure without fencing (worker 1 pauses past its TTL; worker 2 acquires and writes; worker 1 wakes and overwrites worker 2's result) and show that the fenced version rejects worker 1's late write.
6. Add the session design (key layout, TTLs, the per-user set) to `docs/sessions.md` (implemented on Day 58), and in `notes/day-054.md` list for each of these operations whether a Redis lock is acceptable or not and why: (a) one instance runs the nightly snapshot, (b) deduplicate sending the same email, (c) decrement stock, (d) refresh an expired cache entry, (e) move money between accounts.

**Acceptance criteria**

```bash
for i in 1 2 3 4 5 6; do curl -s -o /dev/null -w '%{http_code} ' -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"a@x.test","password":"x"}'; done; echo
# 401 401 401 401 401 429
curl -si -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"a@x.test","password":"x"}' | grep -i -E '^(HTTP|retry-after|ratelimit)'
# HTTP/1.1 429 ... Retry-After: <1-60>  RateLimit-Limit: 5  RateLimit-Remaining: 0
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"other@x.test","password":"x"}'   # 401: its own counter
docker compose exec redis redis-cli ttl "stockroom:v1:rl:login:::1:a@x.test"       # a positive number: the key always has an expiry
node scripts/rate-limit-check.mjs                                                   # all checks pass
node scripts/lock-demo.mjs        # one winner, two skipped; late release returns false and B's lock survives
node scripts/fencing-demo.mjs     # without fencing: the stale worker overwrites;  with fencing: rejected
```

<details>
<summary>Solution</summary>

`scripts/fencing-demo.mjs` (in-memory resource, deterministic):

```js
import RedisMock from 'ioredis-mock';   // or the real ioredis against compose Redis

const redis = new RedisMock();
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function acquire(name, ttlMs) {
  const token = Math.random().toString(36).slice(2);
  if ((await redis.set(`lock:${name}`, token, 'PX', ttlMs, 'NX')) !== 'OK') return null;
  return { token, fence: await redis.incr(`fence:${name}`) };
}

function makeResource(fenced) {
  let value = null; let lastFence = 0;
  return {
    write(who, fence, v) {
      if (fenced && fence <= lastFence) { console.log(`  ${who}: write REJECTED (fence ${fence} <= ${lastFence})`); return false; }
      lastFence = Math.max(lastFence, fence); value = v; console.log(`  ${who}: wrote "${v}" (fence ${fence})`); return true;
    },
    get value() { return value; },
  };
}

for (const fenced of [false, true]) {
  console.log(fenced ? 'WITH fencing' : 'WITHOUT fencing');
  await redis.flushall();
  const resource = makeResource(fenced);
  const w1 = await acquire('job', 100);          // worker 1 gets the lock with a 100 ms TTL...
  await sleep(150);                               // ...and is paused (GC, slow call) past its TTL
  const w2 = await acquire('job', 5000);          // worker 2 legitimately acquires it
  resource.write('worker 2', w2.fence, 'result from worker 2');
  resource.write('worker 1 (woke up late)', w1.fence, 'STALE result from worker 1');
  console.log(`  final value: "${resource.value}"\n`);
}
redis.disconnect();
```

Expected:

```text
WITHOUT fencing
  worker 2: wrote "result from worker 2" (fence 2)
  worker 1 (woke up late): wrote "STALE result from worker 1" (fence 1)
  final value: "STALE result from worker 1"

WITH fencing
  worker 2: wrote "result from worker 2" (fence 2)
  worker 1 (woke up late): write REJECTED (fence 1 <= 2)
  final value: "result from worker 2"
```

The first run is the failure of every TTL-based lock; the second is why the protected resource has to take part. In SQL the check is the `WHERE last_fence < $2` clause above.

The rate-limit check and the lock demo follow the Build steps; a helper to stop and start Redis (`docker compose stop redis` / `start redis`) is enough for the fail-open and fail-closed checks. The Lua script's atomicity is also what makes concurrent requests correct: 50 simultaneous login attempts increment the counter exactly 50 times and exactly 45 are rejected, which you can assert in the check script by firing the requests with `Promise.all`.

Answers for step 6: (a) acceptable (duplicate work if two overlap is harmless if the job is idempotent); (b) acceptable as a best-effort guard, but dedupe properly with an idempotency key in the database; (c) not acceptable: use a conditional update; (d) acceptable (the worst case is two recomputations); (e) not acceptable: database transaction with constraints (Days 40 and 41).

</details>

## Pitfalls

- **`INCR` then `EXPIRE` as two commands**: an immortal counter and a permanent lockout. Atomic script.
- **Rate limiting by IP behind a proxy without `trust proxy`**: everyone shares the proxy's address.
- **Rate limiting by IP only for login**: lets one attacker lock out a victim from many IPs, or spray many accounts from one. Combine IP and account.
- **Fixed windows presented as hard limits**: a 2× burst at the boundary.
- **Unbounded keyspace** from attacker-controlled keys (millions of distinct emails) without TTL: always expire.
- **Failing open on login throttling** during a Redis outage, or failing closed on everything (an outage amplifier). Decide per limiter.
- **Releasing a lock with a plain `DEL`**: deleting someone else's lock.
- **Treating a Redis lock as proof of exclusivity** for money or stock.
- **A lock TTL shorter than the worst-case work time** (and no extension).
- **Holding a lock across a database transaction that can wait** on another lock: deadlock by composition.
- **Session ids that are guessable or reused after login** (fixation).
- **Sessions that never expire** or cannot be revoked server-side.
- **Putting secrets or whole user records in the session value.**
- **A single in-process counter** for a multi-instance service: the limit is multiplied by the instance count.

## Interview corner

**1. [J] Why store sessions in Redis instead of in the application's memory?**
So any instance can serve any request (stateless servers behind a load balancer), sessions survive restarts and deployments, and expiry is handled by Redis TTLs. In-memory sessions force sticky routing and are lost on restart.
*Follow-up: what do you do when Redis is down?* Authentication cannot succeed, so fail closed, return `503`, and monitor Redis as a critical dependency.

**2. [J] How would you rate limit a login endpoint?**
Count attempts per key (IP plus account) in a time window in Redis with an atomic increment-and-expire; above the limit return `429` with `Retry-After`. Use tight limits for login, looser ones for the rest of the API, and make sure the key reflects the real client IP behind proxies.
*Follow-up: why is a Lua script or `SET NX EX` needed?* `INCR` and `EXPIRE` separately can leave a counter without an expiry if the process dies between them.

**3. [M] What are the weaknesses of a fixed-window limiter, and what are the alternatives?**
Bursts of up to 2× the limit across a window boundary, and a thundering herd at reset. Alternatives: sliding window log (exact, memory-heavy), sliding window counter (a good approximation), token bucket (allows bursts up to a capacity with a steady refill) and leaky bucket (smooths output rate). Fixed windows are fine for brute-force protection and coarse quotas.
*Follow-up: which would you use for an API with per-customer quotas?* Token bucket or sliding window counter, enforced in Redis with a Lua script, and at the gateway first.

**4. [M] How do you implement a distributed lock with Redis and what can go wrong?**
`SET key token NX PX ttl` to acquire; release with an atomic compare-and-delete using the token. Problems: the TTL can expire while the holder is still working (pauses, slow I/O) so two holders overlap; failover can lose the lock; clocks and pauses invalidate timing assumptions. Use it for efficiency, not correctness, or add fencing tokens that the protected resource verifies.
*Follow-up: what is a fencing token?* A monotonically increasing number issued with each lock grant; the resource rejects writes carrying a token lower than one it has already seen.

**5. [M] When would you choose a PostgreSQL advisory lock instead of a Redis lock?**
When the thing being protected lives in PostgreSQL: a transaction-scoped advisory lock (`pg_advisory_xact_lock`) is released automatically on commit or rollback, is consistent with the data's transaction and has no TTL expiry problem. It requires holding a database connection and does not work across databases. Redis is better for coordination between processes with no shared database or for cheap best-effort deduplication.
*Follow-up: what is the connection-pool danger?* Session-scoped advisory locks leak into pooled connections (Day 41).

**6. [S] Design rate limiting for a public API used by thousands of customers, with fairness and abuse protection.**
Layers: edge/gateway limits per IP and per API key (cheap rejection), application limits per customer with plan-based quotas (token bucket in Redis via Lua, keyed by customer and route class), tight limits on expensive or abusive operations (login, search, exports), concurrency limits for long requests, and global load shedding (Day 104). Return `429` with `Retry-After` and rate-limit headers; document limits; use fail-open for general throttling with alerting and a local fallback limiter; add observability (rejections by key, near-limit warnings); and avoid unbounded keys with TTLs. Handle bursty legitimate clients with token buckets and idempotent retries (`Retry-After` respected).
*Follow-up: how do you avoid a retry storm after a `429`?* Clients must back off with jitter and honor `Retry-After`; servers can also add a small penalty for clients that ignore it.

**7. [S] Two workers both ran the "monthly invoice" job, although you used a Redis lock. How did that happen and how do you fix it properly?**
The first worker's lock expired during a long run (or Redis failed over and lost it), so the second acquired it and both ran. Fix at the source of truth: make the job idempotent and enforce uniqueness in the database (a unique row `invoice_run(month)` inserted at the start, or a unique invoice per customer-month), add a lease with periodic extension and a fencing token on writes, and prefer a scheduler that guarantees one execution (a workflow engine, Day 86). The lock then only reduces duplicate work; the database guarantees correctness.
*Follow-up: how would you test it?* Inject a pause longer than the TTL into worker 1 and assert that the final state is correct and no duplicate invoices exist.

## In a real codebase

The service has no inbound rate limiter or lock (the gateway fronts it, CLAUDE.md §7), but it contains the clearest example of a rate limiter you will see and the reason a distributed one exists. [src/grpc/rate-limiter.ts](../../../../src/grpc/rate-limiter.ts) limits **outgoing** calls to MarketDataHub: "60 calls per 61 s, enforced as a fixed minimum interval of 61/60 s (~1.0167 s) between two consecutive calls. Calls are serialized through a promise chain, so concurrent callers in this process queue up in order." It enforces the limit by *spacing* calls (the leaky-bucket idea from Day 101) instead of counting windows, which avoids the fixed-window boundary burst entirely, and it queues instead of rejecting, because the caller is a background sync that can wait. Its own header states the limitation this lesson is about: "The budget is per process: run only one worker per API key", because MarketDataHub counts per API key across all services; a second worker process would double the call rate and trip the provider's limit. Making it correct for several workers would need a shared limiter (a Redis token bucket or a single Temporal activity worker per key), exactly the step from "in-process counter" to "distributed counter". For comparison on the inbound side, [src/middlewares/diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts) guards the ops routes by comparing SHA-256 digests with `timingSafeEqual` (so both buffers have equal length, which `timingSafeEqual` requires) and, when the key is blank, answers `404` so the endpoints "look like they do not exist": a guard that deliberately has no throttle, which is a fair design only because the key is long and the routes are internal.

## Further reading

- Redis documentation, "Distributed Locks with Redis": https://redis.io/docs/latest/develop/use/patterns/distributed-locks/
- Martin Kleppmann, "How to do distributed locking" (fencing tokens): https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html
- IETF draft, "RateLimit header fields for HTTP": https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/
