# Day 53: In-process memoization versus a distributed cache

**Day 53 · Phase 2: Data · Week 8 · Level: Mid**

## Goal

By the end of today you can:

- implement a bounded in-process cache (LRU with TTL) and say exactly what makes it dangerous (unbounded growth, shared mutable values, per-instance divergence);
- compare it with Redis on latency, capacity, consistency, restarts and operations, and choose between them (or use both);
- keep several instances reasonably consistent, with TTLs, broadcast invalidation and versioned keys, and describe the staleness you accept.

## Recall (10 min)

1. (Yesterday) Which header makes `max-age=0` caches ask the server every time yet still avoid downloading unchanged bodies?
2. (Two days ago) What three defenses reduce a cache stampede?
3. (Eighteen days ago, Day 35) Why do in-memory stores break when you run two instances?

<details>
<summary>Answers</summary>

1. A validator (`ETag` or `Last-Modified`) with `Cache-Control: no-cache` or `max-age=0, must-revalidate`: the client revalidates and gets `304` with no body.
2. Single-flight (coalescing concurrent loads), a short distributed lock so one request recomputes, stale-while-revalidate, jittered TTLs, probabilistic early refresh.
3. Each instance has its own copy of the state, so they diverge: data written on one is invisible on the other, and idempotency keys and versions are per instance.

</details>

## Concept (25 min)

### Two places to keep a copy

| | **In-process cache** (a `Map` inside the Node process) | **Distributed cache** (Redis, Memcached) |
| - | ------------------------------------------------------ | ---------------------------------------- |
| Latency | Nanoseconds to microseconds: I measured **275 ns** per lookup (100,000 entries, 1,000,000 gets) | A network round trip: typically 0.1 to 1 ms inside a data center, plus (de)serialization: 1000× slower than a `Map` read |
| Capacity | Bounded by the process heap, shared with your application and its garbage collector | Dedicated memory, sized independently of the application |
| Sharing | **None**: every instance has its own copy | One copy for all instances |
| Consistency across instances | Each can hold a different version | One version for everyone (as fresh as its TTL/invalidation) |
| Survives a restart or deploy | No: it starts cold | Yes (unless evicted) |
| Memory cost | Duplicated in every instance | Stored once |
| Values | Live JavaScript objects (no serialization) | Bytes: JSON/Msgpack, so you pay (de)serialization CPU |
| Failure modes | Memory leaks, GC pauses, stale divergence | Network failure, latency spikes, a new dependency to operate and secure |
| Complexity | Tiny | A service, a client, timeouts, a degradation policy (Day 51) |

Neither is "better". The first removes the network from the hot path; the second makes one copy for everyone.

### Writing a safe in-process cache

A `Map` with a `get`/`set` is a cache; an **unbounded** `Map` is a **memory leak** (Day 96). A safe one has a **maximum size** with **LRU** (least recently used) eviction, and a **TTL**. A JavaScript `Map` iterates in insertion order, which gives LRU almost for free (delete and re-insert on access; the first key is the oldest):

```ts
export class LruTtl<V> {
  private readonly map = new Map<string, { v: V; exp: number }>();
  constructor(private readonly max: number, private readonly ttlMs: number) {}

  get(key: string): V | undefined {
    const e = this.map.get(key);
    if (!e) return undefined;
    if (e.exp < Date.now()) { this.map.delete(key); return undefined; }
    this.map.delete(key); this.map.set(key, e);                    // touch: now the most recently used
    return e.v;
  }

  set(key: string, v: V, ttlMs = this.ttlMs): void {
    this.map.delete(key);
    this.map.set(key, { v, exp: Date.now() + ttlMs });
    if (this.map.size > this.max) this.map.delete(this.map.keys().next().value as string);   // evict the least recently used
  }

  delete(key: string): void { this.map.delete(key); }
  get size(): number { return this.map.size; }
}
```

I ran it: with `max = 3`, inserting `a, b, c`, reading `a`, then inserting `d` left `c, a, d` (the least recently used key, `b`, was evicted), and an entry read after its 40 ms TTL returned `undefined`.

Things to get right:

- **Bound by entries *and* think about bytes.** `max: 10_000` entries of 1 KB is 10 MB; of 1 MB it is 10 GB and an out-of-memory crash. Cache small values or measure sizes.
- **Cached values are shared between every request.** If a handler mutates a cached object (adds a field, sorts an array in place), the next request sees the mutation. **Freeze** values (`Object.freeze`, deep for nested data) or return copies, and treat the cache's contents as read-only. This repository's CLAUDE.md states the rule: "Everything cached is shared between requests and read-only."
- **Cache promises, not just values**, for in-flight loads (single-flight, Day 51).
- **Do not cache objects tied to a request** (anything holding `req`, a transaction, a closure over per-user state): they retain memory and leak data.
- **Large heaps and GC**: millions of small cached objects lengthen garbage-collection pauses (Day 96). Prefer fewer, bigger, immutable structures or move the cache out of the process.
- Use a vetted LRU library in production if you need more features (size by bytes, stale-while-revalidate); the sketch above shows what such a library does.

### Consistency across instances

With N instances each holding a local copy, a write handled by instance A updates the database and deletes A's entry, but B's copy lives on. I simulated it: after the write on A with local-only invalidation, **A read `v2` while B still read `v1`**, until B's TTL expired. The staleness window is `TTL` (plus propagation delay). Options, from simplest to strongest:

1. **Short TTLs**: accept up to, say, 5 seconds of staleness. Simple, and often exactly right for read-heavy reference data and dashboards. Write the number down.
2. **Broadcast invalidation**: on a write, publish the key on a Redis **pub/sub** channel; every instance subscribes and deletes its local copy. In my simulation the message arrived and B read `v3` immediately. Caveats: pub/sub is **fire-and-forget**: an instance that is disconnected at that moment misses the message permanently (per the Redis documentation), so **keep a TTL as the backstop**; and each instance needs a dedicated subscriber connection.
3. **Versioned keys / a version check**: keep a cheap `version` per entity (a column, or a Redis key bumped on every write). Local entries are stored with their version; before using one, compare it with the current version (an in-process variable refreshed by polling every second, or one `GET` per request). A mismatch means "reload". Staleness is bounded by the poll interval; there are no lost-message problems.
4. **A two-level cache (L1 + L2)**: a small in-process L1 with a **very short TTL** (1 to 5 s) in front of Redis (L2) with a longer TTL, in front of the database. Hot keys are answered in nanoseconds; Redis load drops by the L1 hit ratio; staleness is bounded by the L1 TTL plus the L2 invalidation. This is a common production design for read-heavy hot data.
5. **No cache** for data that must be exact (stock at checkout, balances).

Whatever you choose, define the **consistency contract**: "reference data may be up to 10 seconds stale across instances"; "an editor sees their own changes immediately" (**read-your-writes**: after a write, serve that user from the database, or invalidate before returning the response; other users may lag).

### Choosing

| Situation | Choice |
| --------- | ------ |
| One instance (or a few), data changes only through known events, expensive computation, tolerates a cold start | **In-process** (this repository's analytics) |
| Small, hot, rarely changing reference data on every request (categories, feature flags, settings) | **In-process** with a short TTL (or L1 over Redis) |
| Many instances, a large working set, expensive recompute that should happen **once** for the fleet | **Redis** |
| State that must be shared or survive restarts (sessions, rate-limit counters, locks, queues) | **Redis** (not a cache role) |
| Per-request deduplication of lookups (resolvers, N+1 inside one request) | A per-request memo / DataLoader (Day 109), not a long-lived cache |
| Very hot keys where even Redis latency is too high | L1 in front of Redis |

Remember the **memory multiplication**: 20 instances × a 200 MB local cache is 4 GB of identical data; and the **cold-start effect**: a rolling deploy replaces every instance's cache with an empty one, producing a surge of misses (warm up before taking traffic, Day 89).

### Measuring

Measure both layers separately: hit ratio, latency, and the cost of misses. A cache that is rarely hit adds latency (an extra lookup) and memory. Log the layer that answered (`X-Cache: L1|L2|MISS`) in development.

## Code

A two-level cache with broadcast invalidation. `src/lib/two-level-cache.ts`:

```ts
import type Redis from 'ioredis';

export class TwoLevelCache<V> {
  private readonly l1: LruTtl<V>;
  constructor(
    private readonly redis: Redis,
    private readonly subscriber: Redis,
    private readonly opts: { namespace: string; l1Max: number; l1TtlMs: number; l2TtlSeconds: number },
  ) {
    this.l1 = new LruTtl<V>(opts.l1Max, opts.l1TtlMs);
    void subscriber.subscribe(`${opts.namespace}:invalidate`);
    subscriber.on('message', (_channel, key) => this.l1.delete(key));            // another instance (or this one) changed the key
  }

  async get(key: string, load: () => Promise<V | undefined>): Promise<{ value: V | undefined; layer: 'L1' | 'L2' | 'MISS' }> {
    const local = this.l1.get(key);
    if (local !== undefined) return { value: local, layer: 'L1' };
    const remote = await this.redis.get(`${this.opts.namespace}:${key}`).catch(() => null);
    if (remote !== null) {
      const value = JSON.parse(remote) as V;
      this.l1.set(key, deepFreeze(value));
      return { value, layer: 'L2' };
    }
    const value = await load();
    if (value !== undefined) {
      await this.redis.set(`${this.opts.namespace}:${key}`, JSON.stringify(value), 'EX', this.opts.l2TtlSeconds).catch(() => undefined);
      this.l1.set(key, deepFreeze(value));
    }
    return { value, layer: 'MISS' };
  }

  async invalidate(key: string): Promise<void> {
    this.l1.delete(key);
    await this.redis.del(`${this.opts.namespace}:${key}`).catch(() => undefined);
    await this.redis.publish(`${this.opts.namespace}:invalidate`, key).catch(() => undefined);   // tell the other instances
  }
}

function deepFreeze<T>(v: T): T {
  if (v && typeof v === 'object') { Object.values(v as object).forEach(deepFreeze); Object.freeze(v); }
  return v;
}
```

(`LruTtl` is the class above. The subscriber must be a **separate** Redis connection: `redis.duplicate()`.)

The expensive endpoint it serves, `GET /v1/stats/inventory-summary`:

```ts
const summary = await cache.get('inventory-summary', async () => {
  const rows = await prisma.$queryRaw<{ products: number; units: number; value: number; low: number }[]>`
    SELECT count(*)::int AS products, coalesce(sum(on_hand), 0)::int AS units,
           coalesce(sum(on_hand::bigint * price_minor), 0)::bigint AS value, count(*) FILTER (WHERE on_hand < 5)::int AS low
    FROM products`;
  return { ...rows[0], value: Number(rows[0].value) };
});
res.set('X-Cache', summary.layer).json(summary.value);
```

## Build (20 min)

**Goal:** measure in-process versus Redis caching on a real endpoint, then make two instances converge.

**Steps**

1. Add `GET /v1/stats/inventory-summary` with four implementations behind an env switch `SUMMARY_CACHE=none|redis|local|two-level`: no cache; the Redis cache-aside of Day 51 (`TTL 10 s`); `LruTtl` only (`TTL 10 s`, single entry); and `TwoLevelCache` (L1 2 s, L2 10 s).
2. Seed 100,000 products (a script) so the aggregate is not trivial. Write `scripts/bench-cache.mjs`: 2,000 requests with concurrency 20 against `/v1/stats/inventory-summary`, reporting requests per second and p50/p95/p99 latency (collect with `process.hrtime`). Run it for each `SUMMARY_CACHE` mode and record a table in `notes/day-053.md`. Explain the ordering you observe, and why the first request in each mode is slower.
3. **Divergence**: run two instances (`PORT=3001`, `PORT=3002`) in `local` mode with `TTL = 30 s`. Create or update a product through 3001, then read the summary from both and show instance 3002 serving the old numbers. Record how long they disagree.
4. **Fix with broadcast invalidation**: switch to `two-level` with the pub/sub channel; after a write through 3001, show 3002 converging within milliseconds. Then **kill the subscriber** on 3002 (disconnect its Redis connection) and show that it keeps the stale value until its L1 TTL expires, and write down why the TTL backstop is required.
5. **Version check alternative**: implement `local` mode with a version number in Redis (`INCR stockroom:v1:products:version` on every product write) and a once-per-second poll in each instance that drops local entries when the version changed. Compare staleness and Redis load against pub/sub.
6. **Mutation bug**: add a handler that mutates the cached summary object (`summary.value.units = 0` "for a special view") and show the next request seeing the mutation (shared mutable value). Fix with `deepFreeze` and show that the mutation now throws in strict mode (or has no effect), and say why freezing at cache-store time is the right place.
7. **Memory bound**: fill the in-process cache with 1,000,000 entries without a limit, record `process.memoryUsage().heapUsed`, then with `max = 10_000` and compare.
8. Write the **consistency contract** for the summary in `docs/http-caching.md` (staleness bound, which events invalidate, how read-your-writes works for the staff user who just edited a product).

**Acceptance criteria**

```bash
for mode in none redis local two-level; do SUMMARY_CACHE=$mode npm run dev & sleep 3; node scripts/bench-cache.mjs; kill %1; done
# a table like (your numbers will differ):
#   none        ~  150 req/s   p95 ~ 160 ms
#   redis       ~ 4000 req/s   p95 ~   8 ms
#   local       ~ 9000 req/s   p95 ~   3 ms
#   two-level   ~ 9000 req/s   p95 ~   3 ms     (and Redis traffic drops to ~one request per 2 s per instance)
node scripts/divergence.mjs   # local only:  instance A: units=1010   instance B: units=1000  (stale for up to 30 s)
                              # two-level:   both report 1010 within ~50 ms; with B's subscriber killed: B stale until the L1 TTL expires
node -e "console.log(process.memoryUsage().heapUsed/1e6)"   # compare the bounded and unbounded runs in your notes
grep -c "Object.freeze\|deepFreeze" src/lib/two-level-cache.ts     # >= 1
```

<details>
<summary>Solution</summary>

`scripts/bench-cache.mjs`:

```js
const url = process.env.URL ?? 'http://localhost:3000/v1/stats/inventory-summary';
const total = Number(process.env.TOTAL ?? 2000), concurrency = Number(process.env.CONCURRENCY ?? 20);
const latencies = [];
let next = 0;
const started = Date.now();
await Promise.all(Array.from({ length: concurrency }, async () => {
  while (next++ < total) {
    const t0 = process.hrtime.bigint();
    const r = await fetch(url); await r.arrayBuffer();
    latencies.push(Number(process.hrtime.bigint() - t0) / 1e6);
  }
}));
const sorted = latencies.sort((a, b) => a - b);
const q = (p) => sorted[Math.min(sorted.length - 1, Math.floor(p * sorted.length))].toFixed(1);
console.log(`${total} requests, concurrency ${concurrency}: ${(total / ((Date.now() - started) / 1000)).toFixed(0)} req/s   p50 ${q(0.5)} ms   p95 ${q(0.95)} ms   p99 ${q(0.99)} ms`);
```

(The benchmark client is itself Node and shares the machine with the server: it is good for *relative* comparison between modes, not for absolute capacity: Day 92 introduces autocannon and measurement discipline.)

The version-check cache:

```ts
let seenVersion = -1;
setInterval(async () => {
  const v = Number(await redis.get('stockroom:v1:products:version').catch(() => seenVersion));
  if (v !== seenVersion) { seenVersion = v; local.clear(); }
}, 1000).unref();
// every product write:  await redis.incr('stockroom:v1:products:version')
```

Staleness is at most one second plus a read; Redis load is one `GET` per second per instance regardless of traffic, and a missed event cannot cause permanent staleness because every poll compares the current value. Pub/sub reacts in milliseconds but can lose messages; the version poll reacts in a second and cannot lose them. A common combination is both.

Why the mutation bug appears: the cache returns the same object reference to every request; `summary.value.units = 0` changes the object stored in the `Map`. With `Object.freeze` applied when the value is stored, assignments in strict mode (ES modules are strict) throw `TypeError: Cannot assign to read only property`, which turns a silent data-corruption bug into a loud one in tests.

Memory comparison (typical on a laptop; run it): one million small objects in an unbounded `Map` use on the order of 100 to 200 MB of heap; with `max = 10_000` about 2 MB. Unbounded means a slow leak that ends in an out-of-memory crash.

</details>

## Pitfalls

- **Unbounded in-process caches**: a leak that ends in `FATAL ERROR: heap out of memory`.
- **Mutating cached objects**: shared between requests, corrupting every later response.
- **Assuming instances agree** with local caches: staleness windows differ per instance and show up as flapping answers behind a load balancer.
- **Relying on pub/sub alone** for invalidation: missed messages mean permanent staleness. Keep TTLs.
- **Subscribing on a shared client**: a subscribed connection cannot issue normal commands.
- **L1 with a long TTL in front of Redis**: you lose the benefit of central invalidation.
- **Caching per-request objects** or closures: memory retention and cross-user leaks.
- **Large caches in the heap** causing long GC pauses.
- **Cold start surges** after deploys that restart every instance's cache at once.
- **Using a cache to hide a missing index or an N+1.** Fix the query first.
- **No contract on staleness**: bugs are argued instead of diagnosed.
- **Forgetting that multiplying instances multiplies cached memory.**

## Interview corner

**1. [J] When would you use an in-memory cache inside the application instead of Redis?**
When the data is small and hot, tolerates short staleness, a single instance or a few can each compute it, and removing the network round trip matters. It is simplest and fastest, but each instance has its own copy, it is lost on restart, and it competes with the application for heap.
*Follow-up: what is the main danger?* Unbounded growth (a memory leak) and inconsistency between instances.

**2. [M] How do you keep several instances' local caches consistent?**
Short TTLs to bound staleness, broadcast invalidation (pub/sub) for fast convergence with a TTL as a backstop since messages can be lost, or version checks (a version number polled or fetched cheaply) so any mismatch triggers a reload. Often a short-lived L1 in front of Redis gives bounded staleness with low latency.
*Follow-up: why not rely on pub/sub only?* It is fire-and-forget: an instance disconnected at publish time never receives the invalidation.

**3. [M] Why is mutating a cached object a bug, and how do you prevent it?**
The cache hands out the same reference to all requests, so a mutation by one handler is seen by every later request. Freeze values when storing them (deeply), return copies for mutation, or store serialized forms; and review handlers for in-place operations like `sort()` on cached arrays.
*Follow-up: how would a test catch it?* Freeze in tests (and production) so the mutation throws, plus a test that calls the endpoint twice after a mutating path.

**4. [M] Describe a two-level cache and its consistency properties.**
A tiny in-process L1 (seconds of TTL) in front of Redis L2 (longer TTL) in front of the database. A read checks L1, then L2, then loads and fills both; a write invalidates the database copy, L2 and broadcasts invalidation to L1s. Staleness is bounded by the L1 TTL (if a broadcast is missed) and by writer-side invalidation otherwise. It cuts Redis load and latency for hot keys at the price of more moving parts.
*Follow-up: what do you need to monitor?* Hit ratios of both layers, invalidation message lag/loss, and L1 memory.

**5. [S] You deploy to 30 instances and the database melts for two minutes after every rollout. Diagnose.**
Each instance starts with an empty local cache, and as the rolling deploy replaces instances (or all at once), cache misses spike and the database receives the full uncached load, possibly with a stampede on hot keys. Fixes: warm caches before an instance takes traffic (a readiness gate), stagger rollout (smaller batches), keep a shared L2 so new instances fill from Redis, single-flight and jittered TTLs, protect the database with concurrency limits and load shedding (Day 104).
*Follow-up: how would you verify the fix?* Run a load test with a simulated rolling restart and watch database QPS and p99.

**6. [S] How would you decide how much to invest in caching a feature?**
Quantify the benefit (latency saved × frequency, database load removed) against the cost (staleness bugs, memory, operational burden, complexity). Start by fixing queries and indexes; cache the narrowest, most read-heavy, most expensive and staleness-tolerant data; add a layer only when measurements justify it; define the staleness contract and metrics from day one; and keep a kill switch to disable the cache without a deploy.
*Follow-up: what makes a cache a net negative?* Low hit ratio, hard-to-reason invalidation, correctness incidents from stale data, and the engineering time spent on it.

## In a real codebase

This repository is a worked example of the "in-process" column of the table, applied where it fits best. [analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) memoizes expensive loads **inside the Node process**, and CLAUDE.md §6 states the design in the terms of this lesson: entries are keyed on a "data version" (so a finished sync invalidates everything *by changing the key*), live "up to 6 h, which only matters for writers outside the version … a restart clears them" (the TTL backstop), and "everything cached is shared between requests and read-only" (the immutability rule). The cache is bounded by *what exists*, not by growth: its keys are the finite set of default overview requests and a few parameter combinations; there is a warm-up that fills it before users arrive and again after the version changes (cold-start protection), and a single data owner (the sync pipelines) produces a known invalidation event. The service runs as one instance, which is why per-process divergence does not arise; the CLAUDE.md's description of the brokerage cache makes the cost model explicit: "reloaded when count + max(`syncedAt`) … change (probed at most every 5 s)", a poll-based **version check** (option 3 above) with a one-line justification: it "must not use `analytics-cache.ts`'s `memoize`, which drops every entry of another version and would wipe the fund analytics cache". If the service ever scaled out, the part that would need rethinking is precisely this: N instances would each recompute the heavy loads and could briefly serve different data versions, which is when a shared L2 or a version served from the database becomes worth its cost.

## Further reading

- Node.js documentation, memory and the V8 heap: https://nodejs.org/en/learn/diagnostics/memory
- Redis documentation, Pub/Sub (delivery semantics): https://redis.io/docs/latest/develop/interact/pubsub/
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 5 (replication lag) and chapter 11 (derived data) (book).
