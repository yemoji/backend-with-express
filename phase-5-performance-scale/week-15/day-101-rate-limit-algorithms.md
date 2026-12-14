# Day 101: Rate-limit algorithms and distributed limits

**Day 101 · Phase 5: Performance and scale · Week 15 · Level: Senior**

## Goal

By the end of today you can:

- explain **fixed window, sliding window (log and counter), token bucket and leaky bucket / GCRA** from the numbers they produce on the same traffic, and choose one from a requirement (burst allowed? exact? how much memory per client?);
- implement a limiter as an **atomic Redis Lua script**, show with a test why "read, decide, write" fails under concurrency, and say what the script must and must not assume (clock, key declaration, eviction);
- design the policy around the algorithm: the key, the cost of a request, the failure policy when the store is down, and an honest `429` with `Retry-After`.

## Recall (10 min)

1. (Day 100) What limits the throughput of a connection pool, and how do you compute it?
2. (Day 54) What goes wrong if you run `INCR` and `PEXPIRE` as two separate commands, and what is the fixed window's well-known weakness?
3. (Day 67) Redis is down. What failure policy do you choose for the login limiter, and for a general API throttle?

<details>
<summary>Answers</summary>

1. `max / hold time` (Little's law): a pool of 10 whose requests hold a connection for 200 ms can serve at most 50 requests per second, whatever the database could do. The hold time includes anything awaited while the connection is checked out.
2. If the process dies between the two commands the counter exists **without an expiry**, so that client is blocked forever (`TTL` returns `-1`). Do both in one Lua script, or set the expiry atomically with the first write. The fixed window's weakness is the **boundary burst**: a client can use the whole limit just before the window ends and the whole limit again just after, twice the limit in a short time.
3. For login (brute-force protection) **fail closed**, or fall back to a conservative in-process limiter: letting every attempt through removes the protection exactly when it might be needed. For a general API throttle **fail open** (allow, log, alert), because rejecting everyone turns a cache outage into a full outage.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0, ioredis 6.1.1. There is no Redis server here, so the Lua scripts ran on **`ioredis-mock` 9.0.0**, which runs Lua in-process. That verifies the *logic* of the scripts against the pure implementations; it does not verify real Redis performance, network round trips or true parallel clients (the race demonstration below relies on the mock interleaving awaited commands, as a network would). Redis-side facts I could not run are marked `> Verify:`.

### What a limiter is for

A rate limiter answers one question for every request: **may this client do this much work now?** It protects capacity (one client cannot starve the rest), controls cost (a paid downstream call, an expensive report), and blunts abuse (brute force, scraping). It is not the same thing as **load shedding** (Day 104), which looks at the *server's* health and rejects whoever arrives when it is overloaded; a limiter looks at the *client's* behaviour and applies even when the server is idle. Both exist in a production system.

Before choosing an algorithm answer four questions:

1. **Unit:** requests, or a weighted cost (an export costs 10, a read costs 1), or concurrency (requests in flight)?
2. **Key:** per user, API key, IP behind a configured `trust proxy` (Days 17, 54), per route, or a combination?
3. **Burst:** may a quiet client send a quick burst, or must traffic be smooth?
4. **On excess:** reject (`429`), delay (queue), or degrade (serve from cache)?

### Five algorithms on the same traffic

I implemented all five as small pure classes with an injectable clock (`algorithms.ts`, below) and fed them the same request traces. Limit: **10 per second**.

**1. Fixed window.** One counter per (key, window), reset when the window changes. One number of state per key.
**2. Sliding window log.** Remember the timestamp of every accepted request; accept if fewer than `limit` remain inside the last `window`. Exact. State grows with the limit (a sorted set in Redis).
**3. Sliding window counter.** Keep the current and previous window's counts and estimate the sliding count as `previous × (share of it still inside the window) + current`. Two numbers per key; an approximation.
**4. Token bucket.** A bucket holds up to `capacity` tokens and refills at `rate` per second; a request spends tokens and is refused when there are not enough. **Two independent knobs:** `rate` is the long-run average, `capacity` is the largest burst. Two numbers per key (the tokens and the last refill time).
**5. Leaky bucket, in two senses, and GCRA.** *As a meter*, a bucket drains at a constant rate and a request that would overflow it is refused: it makes the same decisions as a token bucket (the same model seen from the other side). *As a queue* (a shaper), requests wait in line and leave at a fixed rate, so the output is perfectly smooth and excess requests are delayed, not refused (nginx's `limit_req` works like this, with `burst` and `nodelay`; `> Verify:`). **GCRA** (generic cell rate algorithm) is the leaky-bucket meter stored as **one number**: the "theoretical arrival time" of the next request.

The traces:

```text
--- boundary burst: 10 requests at t=900..999 ms, then 10 at t=1000..1099 ms   (20 requests)
fixed window     allowed  20      ← twice the limit inside 200 ms
sliding log      allowed  10
sliding counter  allowed  10
token bucket     allowed  11      ← the bucket started full, and one token refilled
gcra             allowed  11

--- overload: 50 req/s for 10 s (limit 10/s)   (500 requests)
fixed window     allowed 100      sliding log   allowed 100      sliding counter  allowed  91
token bucket     allowed 109      gcra          allowed 109      ← the first burst of 10, then 10/s

--- after a 30-request burst has drained the allowance: one request every 10 ms for 3 s
                 allowed per second
fixed window       3 / 10 / 10    ← waits for the window to end
sliding log        3 / 10 / 10
sliding counter    0 / 10 /  9    ← the previous window still weighs on the estimate
token bucket      10 / 10 / 10    ← refills continuously
gcra              10 / 10 / 10
```

What the numbers say:

- **The fixed window really does allow 2× at the boundary** (20 in 200 ms). That is fine for "5 login attempts per minute" against brute force and wrong for protecting a capacity.
- The **sliding log is exact** and stays at 10 in every one-second span; its cost is memory. A limit of 10 means at most 10 stored timestamps per key; a limit of 10,000 per hour means 10,000 members in a sorted set *per client*.
- The **sliding counter is cheap and wrong in a bounded way**. On a trace built to hurt it (10 requests at the very end of one window, then a try every 10 ms) it accepted **19 requests inside one second** where the exact log accepted 10. On random traffic (Poisson arrivals, 20 minutes) its worst one-second span held 12 to 13 requests against a limit of 10, and it accepted 0.2% to 6.2% *fewer* requests than the log overall. (My implementation compares only the estimate; the error depends on how the traffic is shaped, so published "0.003% error" figures describe particular traffic, not a guarantee.)
- The **token bucket and GCRA do not reset at all**: they hand out the allowance continuously (10 per second in the third trace, from the first second). The price is the burst: they accept up to `capacity` at once after a quiet period, which is a *feature* if you want to tolerate natural burstiness and a problem if the downstream cannot take a burst.

> The token bucket and GCRA are the same model, but not bit-for-bit the same arithmetic. On 20,000 random requests with different costs the pure implementations made **4 different decisions**; in each case the two had diverged at an exact tie, where the token bucket had a few billionths of a token less than needed (retry `1 ms`) and GCRA computed exactly enough. Floating-point rounding, not a different policy.

| Algorithm | State per key | Allows a burst? | Exact? | Boundary behaviour | Typical use |
| --------- | ------------- | --------------- | ------ | ------------------ | ----------- |
| Fixed window | 1 counter | up to 2× limit at a boundary | per window | resets all at once | brute-force counters, coarse quotas ("1,000 per day") |
| Sliding log | up to `limit` timestamps | no | exact | none | low limits where exactness matters (login: 5 per 15 minutes) |
| Sliding counter | 2 counters | slightly over | approximate | smooth, estimated | high-volume per-client limits where memory matters |
| Token bucket | 2 numbers | yes, up to `capacity` | exact | none | public APIs: burst tolerated, average capped |
| Leaky bucket (meter) / GCRA | 1 number | configurable | exact | none | same as token bucket, minimal state |
| Leaky bucket (queue) | a queue | no (smoothed) | n/a | none | **outbound** calls to a limited upstream, traffic shaping |

### The distributed part: one atomic step

With several API instances (Day 99) the counters must live in a shared store, and the **check and the update must be one atomic step**. The tempting implementation reads the bucket (`HMGET`), decides in JavaScript and writes it back (`HSET`): three round trips with other requests slipping in between. I ran 10, 50 and 200 simultaneous requests against a bucket of 10 tokens:

```text
 10 simultaneous requests, bucket of 10: read-then-write allowed  10 | Lua script allowed 10
 50 simultaneous requests, bucket of 10: read-then-write allowed  50 | Lua script allowed 10
200 simultaneous requests, bucket of 10: read-then-write allowed 200 | Lua script allowed 10
```

Every request read the full bucket before any of them wrote, so **all of them were allowed**. Redis executes a Lua script as one uninterrupted unit, so the script allowed exactly 10 whatever the concurrency. (This is the same shape of bug as the read-then-write stock check that Days 41 and 74 turned into a conditional `UPDATE`.)

I wrote the token bucket, sliding log, sliding counter and GCRA as scripts (`lua.ts`) and ran 20,000 random requests (3 keys, costs 1 to 3, 39% to 49% of the requests refused) through each script and through its pure twin: **0 allow/deny mismatches, 0 retry-after mismatches, 0 remaining-count mismatches** for all four. That equivalence test is the most useful habit of the day: **write the algorithm as pure code with a clock argument, test it exhaustively, then port it to Lua and compare on the same trace.**

What the scripts must get right:

- **Declare every key in `KEYS`.** A script that builds key names inside the Lua code breaks in Redis Cluster, which needs to know the keys up front. The sliding-counter script takes the current and previous window keys as `KEYS[1]` and `KEYS[2]`, with a shared hash tag (`rl:{alice}:42`, `rl:{alice}:41`) so both live in the same slot.
- **Whose clock?** If each API instance passes its own `Date.now()`, clocks that disagree by 200 ms give different clients different limits and can make `now` go backwards for the same key. In production take the time **inside the script** from Redis (`redis.call('TIME')`), so every instance shares one clock (`> Verify:` that your Redis version allows writes after `TIME` in a script; recent versions replicate the script's effects). My scripts take `now` as an argument so that the tests are deterministic; the token bucket also guards against it going backwards (`max(0, now - ts)`).
- **Let idle keys expire.** A full bucket carries no information, so the script sets the expiry to the time needed to refill it (`capacity / rate`, plus a margin) and the key disappears when the client goes quiet. Without it the keyspace grows with every client you have ever seen.
- **Unique members in the log.** Two requests in the same millisecond need distinct sorted-set members (`<now>-<sequence>`), or the second silently overwrites the first.
- **Eviction.** If Redis evicts the limiter's keys under memory pressure, clients silently get a fresh bucket. Use a store configured not to evict these keys (`noeviction` or `volatile-*` with TTLs, `> Verify:` for your setup), and keep it apart from a cache that is allowed to evict (Day 85 made the same argument for queues).
- **Cache the script.** Send the script body once (`EVALSHA`); ioredis's `defineCommand` does this for you (`> Verify:` not run here).

**The cost of being exact and shared.** Every request pays one Redis round trip (about the network latency to Redis, usually under a millisecond to a few milliseconds in the same zone, `> Verify:` for yours), and one hot key (one big client, or a global limit) serialises on one Redis shard. Ways out, in rising complexity: put a coarse limiter in the proxy or gateway so abuse never reaches Node (Day 54); enforce the per-client limit locally per instance with `limit / instances` and accept the error; or let each instance **lease a batch of tokens** from Redis and spend them locally, trading precision for fewer round trips. State the error you accept.

### The policy around the algorithm

- **The key.** Authenticated user id or API key beats IP; IP is right for unauthenticated routes and only after `trust proxy` is configured for exactly the hops you have, or a client forges its own address (Days 17, 99). For login, key by `ip + username` and by `username` (Day 67).
- **Cost.** Charge by work, not by request: a CSV export costs 10 tokens, a list costs 1. The scripts above take a `cost`; a request that costs more than `capacity` can never succeed, which is a configuration bug to catch at startup.
- **Concurrency is a different dimension.** A rate says *how often*; an expensive endpoint also needs a cap on *how many at once* (a semaphore with a lease that expires so a crashed instance cannot hold it forever). Day 104 builds one for load shedding.
- **Count rejected requests?** For a token bucket a rejected request costs nothing; for brute-force counters you *do* count attempts that failed. Decide per limiter.
- **The response.** `429 Too Many Requests` (RFC 6585) with `Retry-After` in whole seconds (RFC 9110); the algorithms above compute the exact wait (`retryAfterMs`). The `RateLimit-Limit` / `RateLimit-Remaining` headers helpfully let clients slow down, but they were an IETF draft with changing names when this was written (`> Verify:` before you promise them in a public contract; Day 54 made the same note). The body uses the standard error envelope with `RATE_LIMITED` (Day 25). Never reveal *which* limit fired on login.
- **The client's side.** A `Retry-After` that clients obey with random jitter smooths the retry wave; clients that retry immediately in lockstep turn a limit into a storm (Day 125).
- **Failure policy** (Day 67): decide per limiter what happens when the store is unreachable. The middleware below takes `failOpen`; with `failOpen: false` and the store down my test returned `503` with `Retry-After: 1` and its own error code, distinct from `RATE_LIMITED`.

### Choosing

1. Brute-force protection, small limit, exactness wanted: **sliding log** (or a fixed window if a 2× boundary burst is acceptable).
2. Public API where clients should be allowed a burst but capped on average: **token bucket / GCRA**. This is the default for a general API limiter.
3. Millions of keys, high limits, memory matters: **sliding counter**, accepting the measured approximation, or a token bucket (two numbers, exact).
4. Calling a rate-limited upstream: **leaky bucket as a queue** (spacing), with a bound on the queue and a deadline per caller.
5. Quotas over a long period ("1,000 per day"): **fixed window**, reset time communicated to the client.

## Code (20 min)

Everything type-checks under `tsc --strict` and `erasableSyntaxOnly` and runs with Node's type stripping. Install: `npm i express ioredis` and `npm i -D typescript @types/node @types/express ioredis-mock` (the mock is only for the tests; use a real Redis for performance claims).

### The five algorithms, as pure code

```ts
// algorithms.ts: five rate-limit algorithms as pure code with an injectable clock (milliseconds).
// Every limiter answers: may this key do `cost` units of work at time `now`?

export interface Decision {
  allowed: boolean;
  remaining: number;      // whole units left right now (floor)
  retryAfterMs: number;   // 0 when allowed
}

export interface Limiter {
  take(key: string, now: number, cost?: number): Decision;
}

// 1. Fixed window: one counter per (key, window). O(1) state, boundary burst up to 2x the limit.
export class FixedWindow implements Limiter {
  private counts = new Map<string, { window: number; n: number }>();
  limit: number;
  windowMs: number;
  constructor(limit: number, windowMs: number) { this.limit = limit; this.windowMs = windowMs; }
  take(key: string, now: number, cost = 1): Decision {
    const window = Math.floor(now / this.windowMs);
    let s = this.counts.get(key);
    if (!s || s.window !== window) { s = { window, n: 0 }; this.counts.set(key, s); }
    if (s.n + cost > this.limit) return { allowed: false, remaining: Math.max(0, this.limit - s.n), retryAfterMs: (window + 1) * this.windowMs - now };
    s.n += cost;
    return { allowed: true, remaining: this.limit - s.n, retryAfterMs: 0 };
  }
}

// 2. Sliding window log: remembers every accepted request. Exact, O(limit) state per key.
export class SlidingWindowLog implements Limiter {
  private logs = new Map<string, number[]>();
  limit: number;
  windowMs: number;
  constructor(limit: number, windowMs: number) { this.limit = limit; this.windowMs = windowMs; }
  take(key: string, now: number, cost = 1): Decision {
    const log = this.logs.get(key) ?? [];
    while (log.length > 0 && log[0]! <= now - this.windowMs) log.shift();       // forget what left the window
    this.logs.set(key, log);
    if (log.length + cost > this.limit) {
      const needFree = log.length + cost - this.limit;                           // entries that must expire first
      return { allowed: false, remaining: Math.max(0, this.limit - log.length), retryAfterMs: log[needFree - 1]! + this.windowMs - now };
    }
    for (let i = 0; i < cost; i++) log.push(now);
    return { allowed: true, remaining: this.limit - log.length, retryAfterMs: 0 };
  }
}

// 3. Sliding window counter: two fixed-window counters, the previous one weighted by how much of it still overlaps.
//    O(1) state, an approximation (it assumes the previous window's requests were evenly spread).
export class SlidingWindowCounter implements Limiter {
  private state = new Map<string, { window: number; cur: number; prev: number }>();
  limit: number;
  windowMs: number;
  constructor(limit: number, windowMs: number) { this.limit = limit; this.windowMs = windowMs; }
  take(key: string, now: number, cost = 1): Decision {
    const window = Math.floor(now / this.windowMs);
    let s = this.state.get(key) ?? { window, cur: 0, prev: 0 };
    if (s.window !== window) s = { window, cur: 0, prev: s.window === window - 1 ? s.cur : 0 };   // a gap of two windows or more leaves nothing to weigh
    this.state.set(key, s);
    const overlap = 1 - (now - window * this.windowMs) / this.windowMs;          // share of the previous window still inside
    const estimate = s.prev * overlap + s.cur;
    if (estimate + cost > this.limit) return { allowed: false, remaining: Math.max(0, Math.floor(this.limit - estimate)), retryAfterMs: (window + 1) * this.windowMs - now };
    s.cur += cost;
    return { allowed: true, remaining: Math.max(0, Math.floor(this.limit - (s.prev * overlap + s.cur))), retryAfterMs: 0 };
  }
}

// 4. Token bucket: a bucket of `capacity` tokens refilled at `ratePerSec`; a request spends tokens. Allows bursts up to capacity.
export class TokenBucket implements Limiter {
  private state = new Map<string, { tokens: number; at: number }>();
  capacity: number;
  ratePerSec: number;
  constructor(capacity: number, ratePerSec: number) { this.capacity = capacity; this.ratePerSec = ratePerSec; }
  take(key: string, now: number, cost = 1): Decision {
    const s = this.state.get(key) ?? { tokens: this.capacity, at: now };
    s.tokens = Math.min(this.capacity, s.tokens + ((now - s.at) / 1000) * this.ratePerSec);
    s.at = now;
    this.state.set(key, s);
    if (s.tokens < cost) return { allowed: false, remaining: Math.floor(s.tokens), retryAfterMs: Math.ceil(((cost - s.tokens) / this.ratePerSec) * 1000) };
    s.tokens -= cost;
    return { allowed: true, remaining: Math.floor(s.tokens), retryAfterMs: 0 };
  }
}

// 5. GCRA (generic cell rate algorithm), the "leaky bucket as a meter": ONE number per key, the theoretical arrival time.
//    With emission interval T = 1/rate and burst B it makes the same decisions as a token bucket of capacity B.
export class Gcra implements Limiter {
  private tat = new Map<string, number>();
  intervalMs: number;
  burst: number;
  constructor(ratePerSec: number, burst: number) { this.intervalMs = 1000 / ratePerSec; this.burst = burst; }
  take(key: string, now: number, cost = 1): Decision {
    const tat = Math.max(this.tat.get(key) ?? now, now);
    const newTat = tat + this.intervalMs * cost;
    const allowAt = newTat - this.intervalMs * this.burst;                       // earliest time this request fits
    if (now < allowAt) return { allowed: false, remaining: 0, retryAfterMs: Math.ceil(allowAt - now) };
    this.tat.set(key, newTat);
    return { allowed: true, remaining: Math.max(0, Math.floor((this.intervalMs * this.burst - (newTat - now)) / this.intervalMs)), retryAfterMs: 0 };
  }
}
```

### The same traces through all of them

```ts
// trace-a.ts: the same request traces through every algorithm.
import { FixedWindow, SlidingWindowLog, SlidingWindowCounter, TokenBucket, Gcra, type Limiter } from './algorithms.ts';

const make = (): Array<[string, Limiter]> => [
  ['fixed window', new FixedWindow(10, 1000)],
  ['sliding log', new SlidingWindowLog(10, 1000)],
  ['sliding counter', new SlidingWindowCounter(10, 1000)],
  ['token bucket', new TokenBucket(10, 10)],
  ['gcra', new Gcra(10, 10)],
];

function run(name: string, times: number[]): void {
  console.log(`--- ${name} (${times.length} requests)`);
  for (const [label, limiter] of make()) {
    const ok = times.filter((t) => limiter.take('c', t).allowed);
    console.log(label.padEnd(16), 'allowed', String(ok.length).padStart(3), ok.length ? `first ${ok[0]}  last ${ok[ok.length - 1]}` : '');
  }
}

// 1) the boundary burst: 10 requests in the last 100 ms of a window, 10 in the first 100 ms of the next one
run('boundary burst: 10 at t=900..999, 10 at t=1000..1099', [...Array.from({ length: 10 }, (_, i) => 900 + i * 10), ...Array.from({ length: 10 }, (_, i) => 1000 + i * 10)]);

// 2) steady overload: 50 req/s for 10 s against a limit of 10 per second
run('overload: 50 req/s for 10 s (limit 10/s)', Array.from({ length: 500 }, (_, i) => 5000 + i * 20));

// 3) quiet for 5 s, then a burst of 30 requests within 30 ms
run('idle 5 s then 30 requests in 30 ms', Array.from({ length: 30 }, (_, i) => 5000 + i));

// 4) the refill: after the burst above, how many get through in the next second, one request every 10 ms?
console.log('--- after draining the bucket: one request every 10 ms for 3 s');
for (const [label, limiter] of make()) {
  for (let i = 0; i < 30; i++) limiter.take('c', 5000 + i);                       // the burst from case 3
  let ok = 0; const perSec = [0, 0, 0];
  for (let t = 5030; t < 8030; t += 10) if (limiter.take('c', t).allowed) { ok++; perSec[Math.floor((t - 5030) / 1000)]!++; }
  console.log(label.padEnd(16), 'allowed', String(ok).padStart(3), 'per second', perSec.join(' / '));
}
```

Run `node trace-a.ts`: the three trace blocks above. The sliding counter's error:

```ts
// trace-b.ts: how wrong can the sliding window counter be?
import { SlidingWindowLog, SlidingWindowCounter, type Limiter } from './algorithms.ts';

// the largest number of accepted requests inside any span of `windowMs` (the true sliding-window count)
function maxInAnySpan(accepted: number[], windowMs: number): number {
  let best = 0, lo = 0;
  for (let hi = 0; hi < accepted.length; hi++) {
    while (accepted[hi]! - accepted[lo]! >= windowMs) lo++;
    best = Math.max(best, hi - lo + 1);
  }
  return best;
}
function acceptedBy(l: Limiter, times: number[]): number[] { return times.filter((t) => l.take('c', t).allowed); }

// adversarial: 10 requests at the very end of one window, then a try every 10 ms for the next window
const adversarial = [...Array.from({ length: 10 }, (_, i) => 990 + i), ...Array.from({ length: 100 }, (_, i) => 1000 + i * 10)];
for (const [name, l] of [['sliding log', new SlidingWindowLog(10, 1000)], ['sliding counter', new SlidingWindowCounter(10, 1000)]] as const) {
  const acc = acceptedBy(l, adversarial);
  console.log(name.padEnd(16), 'accepted', acc.length, '| most inside any 1000 ms span:', maxInAnySpan(acc, 1000), '(limit 10)');
}

// random traffic: Poisson arrivals at 1.5x the limit, 20 minutes
let seed = 7; const rnd = () => ((seed = (seed * 1664525 + 1013904223) >>> 0) / 4294967296);
for (const factor of [0.8, 1.5, 3]) {
  const times: number[] = []; let t = 0;
  while (t < 1_200_000) { t += -Math.log(1 - rnd()) * (1000 / (10 * factor)); times.push(Math.floor(t)); }
  const log = new SlidingWindowLog(10, 1000), ctr = new SlidingWindowCounter(10, 1000);
  let logOk = 0, ctrOk = 0; const accCtr: number[] = [];
  for (const x of times) {
    const a = log.take('c', x).allowed, b = ctr.take('c', x).allowed;
    if (a) logOk++; if (b) { ctrOk++; accCtr.push(x); }
  }
  console.log(`load ${factor}x limit: ${times.length} requests | log accepted ${logOk}, counter accepted ${ctrOk} (${(((ctrOk - logOk) / logOk) * 100).toFixed(1)}%) | counter's worst 1 s span ${maxInAnySpan(accCtr, 1000)}`);
}
```

### The atomic version in Redis (Lua)

```ts
// lua.ts: the same algorithms as atomic Redis scripts. Each call is ONE round trip and cannot interleave with another client.
// `now` is passed in (milliseconds) so tests are deterministic. In production read it inside the script
// (`redis.call('TIME')`) so every API instance shares Redis's clock, not its own.
import type { Redis } from 'ioredis';
import type { Decision } from './algorithms.ts';

// KEYS[1] = bucket hash. ARGV = now, capacity, ratePerSec, cost
const TOKEN_BUCKET = `
local now, cap, rate, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3]), tonumber(ARGV[4])
local data = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens, ts = tonumber(data[1]), tonumber(data[2])
if tokens == nil then tokens = cap; ts = now end
tokens = math.min(cap, tokens + math.max(0, now - ts) / 1000 * rate)
local allowed, retry = 0, 0
if tokens >= cost then tokens = tokens - cost; allowed = 1 else retry = math.ceil((cost - tokens) / rate * 1000) end
redis.call('HSET', KEYS[1], 'tokens', string.format('%.17g', tokens), 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(cap / rate * 1000) + 1000)
return { allowed, math.floor(tokens), retry }
`;

// KEYS[1] = zset of accepted requests (score = time). ARGV = now, windowMs, limit, cost, unique id
const SLIDING_LOG = `
local now, window, limit, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3]), tonumber(ARGV[4])
redis.call('ZREMRANGEBYSCORE', KEYS[1], '-inf', now - window)
local n = redis.call('ZCARD', KEYS[1])
if n + cost > limit then
  local needFree = n + cost - limit
  local oldest = redis.call('ZRANGE', KEYS[1], needFree - 1, needFree - 1, 'WITHSCORES')
  return { 0, math.max(0, limit - n), tonumber(oldest[2]) + window - now }
end
for i = 1, cost do redis.call('ZADD', KEYS[1], now, ARGV[5] .. ':' .. i) end
redis.call('PEXPIRE', KEYS[1], window)
return { 1, limit - n - cost, 0 }
`;

// KEYS[1] = current window counter, KEYS[2] = previous window counter (same hash tag). ARGV = now, windowMs, limit, cost
const SLIDING_COUNTER = `
local now, window, limit, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3]), tonumber(ARGV[4])
local cur = tonumber(redis.call('GET', KEYS[1]) or '0')
local prev = tonumber(redis.call('GET', KEYS[2]) or '0')
local start = math.floor(now / window) * window
local overlap = 1 - (now - start) / window
local estimate = prev * overlap + cur
if estimate + cost > limit then
  return { 0, math.max(0, math.floor(limit - estimate)), start + window - now }
end
redis.call('INCRBY', KEYS[1], cost)
redis.call('PEXPIRE', KEYS[1], window * 2)
return { 1, math.max(0, math.floor(limit - (prev * overlap + cur + cost))), 0 }
`;

// KEYS[1] = the theoretical arrival time. ARGV = now, intervalMs, burst, cost
const GCRA = `
local now, interval, burst, cost = tonumber(ARGV[1]), tonumber(ARGV[2]), tonumber(ARGV[3]), tonumber(ARGV[4])
local tat = math.max(tonumber(redis.call('GET', KEYS[1]) or now), now)
local newTat = tat + interval * cost
local allowAt = newTat - interval * burst
if now < allowAt then return { 0, 0, math.ceil(allowAt - now) } end
redis.call('SET', KEYS[1], string.format('%.17g', newTat), 'PX', math.ceil(newTat - now) + 1)
return { 1, math.max(0, math.floor((interval * burst - (newTat - now)) / interval)), 0 }
`;

function toDecision(r: unknown): Decision {
  const [allowed, remaining, retryAfterMs] = r as [number, number, number];
  return { allowed: allowed === 1, remaining, retryAfterMs };
}

export class RedisLimiters {
  private redis: Redis;
  private seq = 0;
  constructor(redis: Redis) { this.redis = redis; }
  async tokenBucket(key: string, now: number, capacity: number, ratePerSec: number, cost = 1): Promise<Decision> {
    return toDecision(await this.redis.eval(TOKEN_BUCKET, 1, `rl:tb:${key}`, now, capacity, ratePerSec, cost));
  }
  async slidingLog(key: string, now: number, limit: number, windowMs: number, cost = 1): Promise<Decision> {
    return toDecision(await this.redis.eval(SLIDING_LOG, 1, `rl:log:${key}`, now, windowMs, limit, cost, `${now}-${this.seq++}`));
  }
  async slidingCounter(key: string, now: number, limit: number, windowMs: number, cost = 1): Promise<Decision> {
    const w = Math.floor(now / windowMs);
    return toDecision(await this.redis.eval(SLIDING_COUNTER, 2, `rl:{${key}}:${w}`, `rl:{${key}}:${w - 1}`, now, windowMs, limit, cost));
  }
  async gcra(key: string, now: number, ratePerSec: number, burst: number, cost = 1): Promise<Decision> {
    return toDecision(await this.redis.eval(GCRA, 1, `rl:gcra:${key}`, now, 1000 / ratePerSec, burst, cost));
  }
}
```

### The scripts against the pure code

```ts
// equivalence.ts: the Lua scripts (on ioredis-mock) against the pure implementations, on the same random traffic.
import RedisMock from 'ioredis-mock';
import type { Redis } from 'ioredis';
import { SlidingWindowLog, SlidingWindowCounter, TokenBucket, Gcra, type Limiter, type Decision } from './algorithms.ts';
import { RedisLimiters } from './lua.ts';

let seed = 99; const rnd = () => ((seed = (seed * 1664525 + 1013904223) >>> 0) / 4294967296);
const COSTS = [1, 1, 1, 1, 2, 3];
const N = 20_000;
const requests: Array<{ key: string; t: number; cost: number }> = [];
let t = 1_000_000;
for (let i = 0; i < N; i++) { t += Math.floor(-Math.log(1 - rnd()) * 25); requests.push({ key: `u${Math.floor(rnd() * 3)}`, t, cost: COSTS[Math.floor(rnd() * COSTS.length)]! }); }

const redis = new RedisMock() as unknown as Redis;
const lua = new RedisLimiters(redis);

async function compare(name: string, pure: Limiter, viaLua: (r: { key: string; t: number; cost: number }) => Promise<Decision>): Promise<void> {
  let allowed = 0, mismatchAllowed = 0, mismatchRetry = 0, mismatchRemaining = 0;
  for (const r of requests) {
    const a = pure.take(r.key, r.t, r.cost), b = await viaLua(r);
    if (a.allowed) allowed++;
    if (a.allowed !== b.allowed) mismatchAllowed++;
    else if (Math.abs(a.retryAfterMs - b.retryAfterMs) > 1) mismatchRetry++;
    if (a.allowed === b.allowed && a.remaining !== b.remaining) mismatchRemaining++;
  }
  console.log(name.padEnd(16), `allowed ${allowed}/${N}`, '| allow/deny mismatches', mismatchAllowed, '| retryAfter mismatches (>1 ms)', mismatchRetry, '| remaining mismatches', mismatchRemaining);
}

await compare('token bucket', new TokenBucket(10, 10), (r) => lua.tokenBucket(r.key, r.t, 10, 10, r.cost));
await compare('sliding log', new SlidingWindowLog(10, 1000), (r) => lua.slidingLog(r.key, r.t, 10, 1000, r.cost));
await compare('sliding counter', new SlidingWindowCounter(10, 1000), (r) => lua.slidingCounter(r.key, r.t, 10, 1000, r.cost));
await compare('gcra', new Gcra(10, 10), (r) => lua.gcra(r.key, r.t, 10, 10, r.cost));

// and the claim: GCRA decides exactly like a token bucket
const tb = new TokenBucket(10, 10), g = new Gcra(10, 10); let differ = 0;
for (const r of requests) if (tb.take(r.key, r.t, r.cost).allowed !== g.take(r.key, r.t, r.cost).allowed) differ++;
console.log(`token bucket vs gcra (pure), ${N} requests: ${differ} different decisions`);
process.exit(0);
```

Run `node equivalence.ts`: four lines with `0 | 0 | 0` and then the token bucket versus GCRA line (4 different decisions on my run).

### Why it has to be atomic

```ts
// race.ts: why the check and the update must be ONE atomic step.
import RedisMock from 'ioredis-mock';
import type { Redis } from 'ioredis';
import { RedisLimiters } from './lua.ts';

const redis = new RedisMock() as unknown as Redis;

// WRONG: read the bucket, decide in JavaScript, write it back: three round trips, other requests slip in between
async function naiveTake(key: string, now: number, capacity: number, ratePerSec: number): Promise<boolean> {
  const [tokensRaw, tsRaw] = await redis.hmget(`naive:${key}`, 'tokens', 'ts');
  let tokens = tokensRaw === null ? capacity : Number(tokensRaw);
  const ts = tsRaw === null ? now : Number(tsRaw);
  tokens = Math.min(capacity, tokens + ((now - ts) / 1000) * ratePerSec);
  if (tokens < 1) return false;
  await redis.hset(`naive:${key}`, 'tokens', String(tokens - 1), 'ts', String(now));
  return true;
}

const lua = new RedisLimiters(redis);
for (const parallel of [10, 50, 200]) {
  const now = 5_000_000;
  const naive = (await Promise.all(Array.from({ length: parallel }, () => naiveTake(`k${parallel}`, now, 10, 10)))).filter(Boolean).length;
  const atomic = (await Promise.all(Array.from({ length: parallel }, () => lua.tokenBucket(`k${parallel}`, now, 10, 10)))).filter((d) => d.allowed).length;
  console.log(`${String(parallel).padStart(3)} simultaneous requests, bucket of 10: read-then-write allowed ${String(naive).padStart(3)} | Lua script allowed ${atomic}`);
}
process.exit(0);
```

### An Express middleware around any limiter

```ts
// middleware.ts: turn any limiter into an Express middleware: headers, 429, and a failure policy for the limiter's store.
import type { Request, RequestHandler } from 'express';
import type { Decision } from './algorithms.ts';

export interface RateLimitOptions {
  limit: number;                                         // what we advertise in RateLimit-Limit
  take: (key: string, cost: number) => Promise<Decision>;
  keyOf: (req: Request) => string;                       // user id, API key, or IP behind a configured `trust proxy`
  costOf?: (req: Request) => number;                     // expensive routes can cost more than 1
  failOpen?: boolean;                                    // store down: allow (true) or reject with 503 (false)
  onError?: (err: unknown) => void;
}

export function rateLimit(opts: RateLimitOptions): RequestHandler {
  return async (req, res, next) => {
    let d: Decision;
    try {
      d = await opts.take(opts.keyOf(req), opts.costOf?.(req) ?? 1);
    } catch (err) {
      opts.onError?.(err);
      if (opts.failOpen) { next(); return; }
      res.status(503).set('Retry-After', '1').json({ error: { code: 'RATE_LIMITER_UNAVAILABLE', message: 'Try again shortly' } });
      return;
    }
    res.set('RateLimit-Limit', String(opts.limit));                        // IETF draft names; see the Verify note in the lesson
    res.set('RateLimit-Remaining', String(d.remaining));
    if (!d.allowed) {
      const seconds = Math.max(1, Math.ceil(d.retryAfterMs / 1000));      // Retry-After is whole seconds
      res.status(429).set('Retry-After', String(seconds)).json({ error: { code: 'RATE_LIMITED', message: 'Too many requests' } });
      return;
    }
    next();
  };
}
```

```ts
// http-test.ts: the middleware on a real server: 5 requests against a bucket of 3 refilling 1 per second.
import express from 'express';
import RedisMock from 'ioredis-mock';
import type { Redis } from 'ioredis';
import { RedisLimiters } from './lua.ts';
import { rateLimit } from './middleware.ts';

const lua = new RedisLimiters(new RedisMock() as unknown as Redis);
const app = express();
let broken = false;
app.use(rateLimit({
  limit: 3,
  keyOf: (req) => req.header('x-api-key') ?? 'anonymous',
  take: async (key, cost) => { if (broken) throw new Error('redis down'); return lua.tokenBucket(key, Date.now(), 3, 1, cost); },
  failOpen: false,
}));
app.get('/ping', (_req, res) => { res.json({ ok: true }); });
const server = app.listen(0, async () => {
  const base = `http://127.0.0.1:${(server.address() as { port: number }).port}/ping`;
  for (let i = 1; i <= 5; i++) {
    const r = await fetch(base, { headers: { 'x-api-key': 'alice' } });
    console.log(i, r.status, `RateLimit-Remaining=${r.headers.get('ratelimit-remaining')}`, `Retry-After=${r.headers.get('retry-after')}`, JSON.stringify(await r.json()));
  }
  const bob = await fetch(base, { headers: { 'x-api-key': 'bob' } });
  console.log('other key (bob):', bob.status);
  broken = true;
  const down = await fetch(base, { headers: { 'x-api-key': 'carol' } });
  console.log('store down, fail closed:', down.status, 'Retry-After', down.headers.get('retry-after'), JSON.stringify(await down.json()));
  server.close(); process.exit(0);
});
```

Expected output of `node http-test.ts`: three `200`s with `RateLimit-Remaining=2,1,0`, then `429` with `Retry-After=1` and the `RATE_LIMITED` envelope, a different key still allowed, and `503` when the store throws and `failOpen` is false.

## Build (20 min)

**Goal:** give Stockroom two limiters (a token bucket for the API, a sliding log for login), implement them as atomic scripts, prove the atomicity under parallel load, and write down the comparison.

**Steps**

1. **Pure core and tests.** Copy `algorithms.ts` into `src/lib/rate-limit/algorithms.ts`. Write Vitest tests (Day 71) that replay the boundary-burst trace and assert the five results `20, 10, 10, 11, 11`, and one trace per algorithm of your own (for example "a client that was quiet for a minute gets exactly `capacity` immediately").
2. **Scripts.** Add `src/lib/rate-limit/redis-limiters.ts` with the token bucket and the sliding log scripts, registered with `redis.defineCommand` on your Day 54 `ioredis` client. Read the time with `redis.call('TIME')` when `ARGV[1]` is empty and keep the argument for tests. Add an equivalence test against the pure classes on 5,000 random requests with `ioredis-mock` (or a real Redis if you have one).
3. **Middleware.** Add `src/middlewares/rate-limit.ts` (the shape of `middleware.ts`, throwing your Day 25 `RateLimitedError` instead of writing the response itself, so the error handler shapes it). Mount a global limiter (token bucket: capacity 20, 10 per second) after authentication, keyed by user id or, for anonymous requests, by IP; make `GET /v1/reports/stock-movements.csv` cost 10.
4. **Login.** Replace the login counter of Day 67 with a sliding log of 5 per 15 minutes per `ip + username` (keep the account-level key as it was), failing **closed** when Redis errors; the global limiter fails **open**.
5. **The race.** Write `scripts/race-limit.mjs`: 100 parallel `GET /v1/products` with the same API key against a fresh bucket of 20. Exactly 20 must return `200` and 80 must return `429`. Run it once against a deliberately naive version (read-then-write) to see the failure, then against the script.
6. **Compare in writing.** `docs/perf/rate-limits.md`: the trace table from this lesson reproduced with your tests, the state size per key of each algorithm for *your* limits (`login`: 5 entries; `global`: 2 numbers), and the algorithm you chose for each Stockroom route with the reason.
7. **Outages and clocks.** Stop Redis: the API must stay up (global fails open, a warning is logged and a counter incremented, Day 81) while login returns `503`. Then offset one instance's `Date.now()` by 500 ms in a test and show that the script, which reads Redis's time, is unaffected.

**Acceptance criteria**

```bash
# burst, then refusal, with an honest Retry-After
for i in $(seq 1 30); do curl -s -o /dev/null -w '%{http_code} ' -H "X-Api-Key: $KEY" localhost:3000/v1/products; done; echo
# about twenty 200s (the burst plus what refilled meanwhile) and then 429s
curl -si -H "X-Api-Key: $KEY" localhost:3000/v1/products | grep -i -E '^(HTTP|retry-after|ratelimit-remaining)'   # 429, Retry-After: 1 (when empty)
# exactly the capacity under parallel load
node scripts/race-limit.mjs        # prints: allowed 20, refused 80
# the expensive route costs more
for i in 1 2 3; do curl -s -o /dev/null -w '%{http_code} ' -H "Authorization: Bearer $MGR" "localhost:3000/v1/reports/stock-movements.csv?from=2026-01-01&to=2026-12-31"; done; echo   # 200 200 429 with capacity 20 and cost 10 (nothing refilled yet)
test -f docs/perf/rate-limits.md && grep -c -i "sliding\|token bucket" docs/perf/rate-limits.md   # at least 2
```

<details>
<summary>Solution notes</summary>

- **Why "about twenty"** and not exactly: the bucket refills 10 tokens per second while the loop runs, so a fast loop of 30 requests may get 20 or 21 `200`s; the race script fires all requests at once, which is why it can be exact.
- **Step 3, cost 10 and capacity 20:** the third export needs 10 tokens when 0 remain, so it is refused with a `Retry-After` of about a second (10 tokens at 10 per second). A cost larger than the capacity can never pass: assert `cost <= capacity` when the route is registered.
- **Step 4:** the sliding log needs a unique member per attempt (`now-sequence`). Clear the pair key on success, as on Day 67. Do not reveal in the response which key fired.
- **Step 5 naive version:** `HMGET`, compute, `HSET` as three awaited calls, and `Promise.all` of 100 requests: you should see all or nearly all allowed, as in `race.ts`.
- **Step 7:** if the global limiter's script uses `ARGV` time, an offset clock shifts the refill; reading `TIME` in the script removes the problem. `> Verify:` the exact behaviour of `TIME` inside scripts on your Redis version.
- **Which algorithm for `GET /v1/products`?** Token bucket: a client that paginates in a burst is normal behaviour and should not be punished, while the average is capped.

</details>

## Pitfalls

- **Read-then-write in application code**: every simultaneous request sees the same allowance (200 of 200 allowed in my test).
- **`INCR` and `PEXPIRE` as two commands**: a counter without an expiry (Day 54).
- **A fixed window protecting a capacity**: the boundary doubles the burst.
- **Trusting the sliding-window counter as exact**: it accepted 19 requests in a second against a limit of 10 on an adversarial trace.
- **A sliding log with a big limit and many clients**: memory grows with the limit times the clients.
- **Per-instance clocks** in a shared limiter, so `now` differs and can move backwards.
- **Building key names inside the script**: fine on one Redis, broken on Redis Cluster.
- **Evictable limiter keys**: clients silently get a fresh allowance.
- **An in-memory limiter behind N instances**: the real limit is `N × limit` (Day 99).
- **Keying by IP without `trust proxy`** (all users share the proxy's address) or with too much trust (forgeable).
- **One cost for everything**: an export and a health check consume the same budget.
- **No failure policy**: Redis down becomes either a total outage or no protection, decided by accident.
- **A `429` without `Retry-After`**, or a `Retry-After` that is wrong, so clients retry at once and the limiter is hammered by its own rejects.
- **Revealing which limit fired on login**, or counting only failures and so letting a valid-credential attacker through.
- **Unbounded waiting queues** in outbound shapers: a slow upstream makes callers wait forever and memory grow.

## Interview corner

**1. [J] What does a rate limiter do, and what status code does it return?**
It caps how much work a client can do in a period, to protect capacity, control cost and blunt abuse. A refused request gets `429 Too Many Requests` with a `Retry-After` header telling the client how many seconds to wait, and the usual error body.
*Follow-up: how is that different from a `503`?* `429` blames the client's rate; `503` says the server is unable to serve right now, whoever asked (load shedding, Day 104).

**2. [J] What is wrong with a fixed-window counter?**
It resets at a boundary, so a client can send the full limit just before and just after it: in my trace 20 requests in 200 ms against a limit of 10 per second. It is fine for coarse quotas and brute-force counters, not for protecting capacity.
*Follow-up: the cheapest fix?* A sliding window counter (two counters, weighted) or a token bucket.

**3. [M] Token bucket versus leaky bucket?**
A token bucket allows a burst up to its capacity and then the refill rate; it has two knobs, average and burst. A leaky bucket as a *meter* makes the same decisions seen from the other side (GCRA stores it in one number); as a *queue* it releases requests at a constant rate and delays the excess, giving perfectly smooth output. I use a token bucket for inbound API limits and the queue form for calling a rate-limited upstream.
*Follow-up: how would you verify that GCRA equals a token bucket?* Replay the same random requests through both: they agreed except at exact ties (4 decisions in 20,000 on my run), which come from floating-point rounding.

**4. [M] Why does a distributed limiter use a Lua script?**
The check and the update must be one atomic step. With read-then-write, 50 simultaneous requests all saw the full bucket and all 50 were allowed; the script allowed exactly the capacity (10) at 10, 50 and 200 simultaneous requests. A script runs without interleaving, takes one round trip, and can also set the expiry, so a counter can never be left without one.
*Follow-up: what must the script avoid?* Building key names inside it (Redis Cluster needs the keys declared), depending on the application's clock, and unbounded loops.

**5. [M] Sliding window log versus sliding window counter?**
The log stores every accepted timestamp: exact, but memory per key is proportional to the limit. The counter keeps two counts and weights the previous window by its overlap: constant memory, approximate. On an adversarial trace it accepted 19 in a second against a limit of 10; on random traffic its worst second held 12 to 13, and it accepted 0.2% to 6.2% fewer requests than the log. I would use the log for small limits where exactness matters (login) and the counter, or a token bucket, for large limits on many keys.
*Follow-up: why not always the token bucket?* It permits bursts up to its capacity; if "at most N in any 60 seconds" is a hard requirement, the log is the exact answer.

**6. [M] What should the limiter key be?**
The authenticated user or API key for authenticated routes; the client IP, only after `trust proxy` is set to exactly the hops you run, for anonymous ones; per route or per cost class for sensitive actions; for login, `ip + username` and `username` separately. A single key per IP punishes everyone behind a shared NAT, and a wrong `trust proxy` makes the key the proxy's address (everyone shares one bucket) or forgeable.
*Follow-up: how do you charge an expensive endpoint more?* A `cost` argument: the export takes 10 tokens, a read takes 1; reject configurations whose cost exceeds the capacity.

**7. [S] Design the rate limiter for an API with 100,000 requests per second across several regions.**
Layer it. A coarse limit at the edge or gateway rejects abuse before it reaches Node. Inside the service, a token bucket or GCRA per API key in Redis (one script, one round trip, Redis's clock, expiring keys), sharded by key with a hash tag so each client's keys live on one shard, and hot keys protected by a local token lease so that a big client does not serialise on one Redis node. Across regions, either accept a per-region limit (`limit / regions`) or replicate counters asynchronously and accept the overshoot; strict global exactness costs a cross-region round trip per request, which the latency budget rarely allows. Decide the failure policy per limiter, export allowed/refused counts per key class and Redis latency, and alert on a rising refusal rate for a single key (abuse) or for all keys (a bug or an incident).
*Follow-up: what do you tell a customer who gets `429`?* `Retry-After`, the limit documented, the headers if you promise them, and a way to request a higher tier; also per-key dashboards so support can see it.

**8. [S] Redis is down. What does your limiter do, and how do you test it?**
It follows a per-limiter policy decided in advance: general API throttling fails open (availability matters, abuse protection degrades, with an alert), login and other credential endpoints fail closed or fall back to a conservative per-instance limiter (the in-process limit is `N × limit` across instances, still better than none). I test it by stopping Redis in staging or in a test with a throwing store: in mine, with `failOpen: false`, the API returned `503` with `Retry-After: 1` and a distinct `RATE_LIMITER_UNAVAILABLE` code, so a dashboard can tell outage from abuse.
*Follow-up: what if Redis is slow, not down?* A timeout on the limiter call (shorter than the request deadline, Day 104) that triggers the same policy; otherwise a slow limiter becomes the bottleneck of every request.

## In a real codebase

This service has no inbound limiter (the gateway in front of it owns that), but it has a textbook **outbound** one in [src/grpc/rate-limiter.ts](../../../../src/grpc/rate-limiter.ts), and reading it with today's vocabulary is instructive. The upstream (MarketDataHub) allows 60 calls per 61 seconds per API key, and the code enforces that as a **fixed minimum interval of `61 000 / 60` ms between calls**, serialised through one promise chain (`queue = queue.then(...)`): that is the **leaky bucket as a queue** with a burst of 1, which is why callers never see a refusal, they just wait. Spacing is the safest reading of a limit whose window type is undocumented (the comment says as much), because a token bucket with capacity 60 would send 60 calls at once and risk a fixed-window upstream rejecting the burst; the price is that idle time is never banked. The limitations match today's list: it is **per process** ("run only one worker per API key", and the Temporal worker is a separate process, so two processes would double the rate; this is Day 99's per-instance state, on the outbound side), the queue has **no bound and no per-caller deadline**, and when the upstream still answers `RESOURCE_EXHAUSTED` [src/grpc/call.ts](../../../../src/grpc/call.ts) retries up to five times with a linear 5 s × (attempt + 1) back-off and **no jitter**. A shared limiter in Redis would fix the per-process part (a GCRA script with `cost = 1` and a minimum spacing of 1.0167 s), and a deadline on `acquireGrpcSlot` would fix the unbounded wait. I read these two files and did not run them.

## Further reading

- RFC 6585, section 4: `429 Too Many Requests` and `Retry-After`: https://www.rfc-editor.org/rfc/rfc6585#section-4
- nginx documentation, `ngx_http_limit_req_module` (leaky bucket with `burst` and `nodelay`): https://nginx.org/en/docs/http/ngx_http_limit_req_module.html
- Redis documentation, "Scripting with Lua" (atomicity, `KEYS` vs `ARGV`, `EVALSHA`): https://redis.io/docs/latest/develop/interact/programmability/eval-intro/

Next: [Day 102: Caching at every layer, CDN and invalidation](day-102-caching-layers-cdn.md)
