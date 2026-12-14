# Day 51: Cache-aside, write-through, TTL, invalidation and the stampede

**Day 51 · Phase 2: Data · Week 8 · Level: Mid**

## Goal

By the end of today you can:

- explain cache-aside, read-through, write-through and write-behind, and implement cache-aside with correct invalidation;
- describe the three classic failure modes (stampede, penetration, avalanche) and the race that makes stale entries survive, with their fixes;
- build a small, safe cache helper with TTL jitter, negative caching, single-flight and graceful degradation.

## Recall (10 min)

1. (Yesterday) Which Redis command acquires a lock with expiry in one step, and why not two?
2. (Two days ago) Why does `ioredis` need an `'error'` listener?
3. (Fifteen days ago, Day 36) What is a deliberate denormalization, and how do you keep it correct?

<details>
<summary>Answers</summary>

1. `SET key token NX PX ttl`. With `SETNX` then `EXPIRE` a crash between them leaves a lock that never expires.
2. An unhandled `'error'` event is an uncaught exception and crashes the process when Redis is unreachable.
3. A copy of data kept on purpose for history or speed (a price on an order line, a stock counter); keep it correct with a transaction boundary, a constraint or a reconciliation check.

</details>

## Concept (25 min)

### Why cache, and what it costs

A **cache** stores the result of an expensive operation (a database query, a remote call, a computation) so repeated requests are answered faster and with less load on the source. It buys latency and throughput. It costs **correctness and complexity**: a cache holds a *copy*, and copies go stale. The famous joke ("there are two hard things in computer science: cache invalidation and naming things") is accurate: every cache needs an answer to *"how stale may this be, and what makes it fresh again?"*

Cache only data that is **read much more often than it changes**, **expensive to produce** and **tolerant of bounded staleness**. Do not cache data you cannot afford to show stale (stock at the moment of purchase, balances), and measure before you add one: an unneeded cache is bugs you pay for with no benefit.

### The patterns

| Pattern | Read path | Write path | Notes |
| ------- | --------- | ---------- | ----- |
| **Cache-aside** (lazy loading) | App checks the cache; on a miss, loads from the database and stores it | App writes the database, then **deletes** the cache entry | The default. The app controls everything; the cache only holds what was asked for |
| **Read-through** | App asks the cache; the cache layer loads from the database on a miss | (as above) | Same behavior, with the loading logic inside a cache library |
| **Write-through** | Reads hit the cache | App writes the cache and the database together (synchronously) | Cache is always warm; every write pays both; needs care for failure halves |
| **Write-behind** (write-back) | Reads hit the cache | App writes the cache; the cache writes the database **later**, in batches | Fast writes; **risk of losing data** if the cache dies before flushing. For counters, not for orders |
| **Refresh-ahead** | Entries are refreshed in the background shortly before they expire | | Hides miss latency; needs access prediction |

**Cache-aside** in code:

```ts
async function getProduct(id: number): Promise<Product> {
  const key = `product:v1:${id}`;
  const cached = await cache.get<Product>(key);
  if (cached) return cached;                        // hit
  const fresh = await repo.findById(id);            // miss: the source of truth
  if (!fresh) throw new NotFoundError('product', id);
  await cache.set(key, fresh, ttlSeconds);
  return fresh;
}

async function updateProduct(id: number, patch: Patch): Promise<Product> {
  const updated = await repo.update(id, patch);     // 1. write the database
  await cache.del(`product:v1:${id}`);              // 2. then invalidate
  return updated;
}
```

**Why invalidate (delete) instead of updating the cache on write?** Deleting is idempotent and order-independent: the next read repopulates from the database. Updating the cache on write has a worse version of the race below, because two concurrent writers can store their values in the opposite order from the database.

### The stale-entry race

Even correct cache-aside has a race, because "read database, then write cache" is not atomic:

```text
reader R:  cache miss, reads the OLD value from the database ...
writer W:  updates the database (new value), deletes the cache entry
reader R:  ... now writes the OLD value into the cache.   The cache is stale until the TTL expires.
```

It needs a slow reader, a concurrent write, and unlucky timing: rare, and impossible to rule out. Mitigations: **a TTL as the backstop** (the entry is wrong for at most the TTL), a **version in the key or value** (include `updatedAt` or a `version` column: a reader never overwrites a newer version; `SET` with a compare-and-set script), a **short TTL** for volatile data, or a **delayed second delete** shortly after the write. And accept that the answer to "how stale?" is "at most TTL, plus a short window".

**Versioned keys** avoid invalidation entirely: key by `product:${id}:v${version}`. A write bumps the version, so readers (who learn the version from a cheap source) simply stop using the old key, which expires on its own. It works when the version is available cheaply (an `ETag`, a version header, a row you already loaded).

### Failure mode 1: the stampede (thundering herd)

A popular entry expires; for the next 50 ms a hundred concurrent requests all miss and **all go to the database** to recompute the same value, which can overload it, and a slow recompute makes more requests pile up. I simulated it with 100 concurrent cold requests for one key:

```text
naive cache-aside            → 100 database calls
in-process single flight     →   1 database call
SET NX lock + wait           →   1 database call
```

Fixes:

1. **Single-flight (request coalescing)**: concurrent requests *in the same process* for the same key share **one** in-flight load (a `Map<key, Promise>`); everyone awaits the same promise.
2. **A distributed lock** (`SET lock:key token NX PX 2000`): across instances, one request recomputes, the others wait briefly and re-check the cache, falling back to loading themselves if the lock holder dies. The lock must expire (Day 54).
3. **Stale-while-revalidate**: keep the old value serving past its soft TTL while one request refreshes it in the background.
4. **Probabilistic early expiration**: each reader has a small chance of refreshing slightly *before* the TTL, increasing with age, so refreshes spread out.
5. **Warm the cache** at deployment (this repository warms its in-process cache on start).

### Failure mode 2: penetration

Requests for keys that **never exist** (`/products/999999999`, a scanner probing) always miss and always hit the database. Fix with **negative caching**: store a short-lived "not found" marker (I stored the string `null` with a 30-second TTL) and treat it as a hit. Keep the TTL short so a newly created product appears quickly (or delete the marker on create), validate ids at the edge, and for huge keyspaces use a Bloom filter in front.

### Failure mode 3: avalanche

Many entries written together (a warm-up, a bulk load) with the **same TTL** expire together and the database takes the whole load at once. Fix with **TTL jitter**: `ttl × (0.9 … 1.1)` (my jittered 60-second TTLs came out as 65, 66, 60, 64, 57), so expiry spreads out.

### What goes in the key

The key must contain **everything the cached value depends on**, or one user's data can be served to another:

- the resource id and **a format version** (`product:v1:42`; bump `v1` when the cached shape changes, so a deploy never reads old-shaped data);
- anything that changes the output: language, the caller's **role or tenant** (`product:v1:42:role=customer`), query parameters, requested fields.
- Never cache an **authorized, per-user** response under a key that does not include the user, or in a shared (CDN) cache without `private`/`Vary` (Day 52).

### Operating a cache

- **Metrics**: hit ratio (per cache), latency, evictions, memory, error rate. A hit ratio below ~80% for a cache you expected to work is a design problem (keys too specific, TTL too short, working set bigger than memory).
- **Observability**: return `X-Cache: HIT|MISS` (or log it) while developing and in tracing.
- **Failure behavior**: the cache is an optimization, never a dependency. If Redis is down, **fall through to the database** (and protect the database with concurrency limits or load shedding, Day 104, because a cold cache with a full load is a stampede).
- **Serialization**: JSON for readability; mind size (compress above some KB), `Date` and `BigInt` round-trip through JSON as strings.
- **Do not cache errors** (except deliberately and briefly), and do not cache `5xx` responses.
- **Consistency contract**: write down "product pages may be up to 60 seconds stale"; if the product team needs instant updates on price changes, invalidate on write or version the key.

## Code

`src/lib/cache.ts`: a small cache with single-flight, jitter, negative caching and degradation:

```ts
import type Redis from 'ioredis';
import type { Logger } from 'pino';

export interface CacheOptions { ttlSeconds: number; negativeTtlSeconds?: number; jitter?: number }
export type CacheResult<T> = { value: T; status: 'HIT' | 'MISS' | 'BYPASS' };

const NEGATIVE = '__none__';

export class Cache {
  private readonly inflight = new Map<string, Promise<unknown>>();
  constructor(private readonly redis: Redis, private readonly logger: Logger) {}

  async getOrLoad<T>(key: string, opts: CacheOptions, load: () => Promise<T | undefined>): Promise<CacheResult<T | undefined>> {
    try {
      const hit = await this.redis.get(key);
      if (hit !== null) return { value: hit === NEGATIVE ? undefined : (JSON.parse(hit) as T), status: 'HIT' };
    } catch (err) {
      this.logger.warn({ err, key }, 'cache read failed: bypassing');
      return { value: await load(), status: 'BYPASS' };            // degrade: the database serves it
    }

    // single flight: concurrent misses in this process share one load
    let pending = this.inflight.get(key) as Promise<T | undefined> | undefined;
    if (!pending) {
      pending = (async () => {
        try {
          const value = await load();
          const ttl = value === undefined ? (opts.negativeTtlSeconds ?? 30) : opts.ttlSeconds;
          await this.redis.set(key, value === undefined ? NEGATIVE : JSON.stringify(value), 'EX', jittered(ttl, opts.jitter ?? 0.1)).catch((err) => this.logger.warn({ err, key }, 'cache write failed'));
          return value;
        } finally {
          this.inflight.delete(key);
        }
      })();
      this.inflight.set(key, pending);
    }
    return { value: await pending, status: 'MISS' };
  }

  async invalidate(...keys: string[]): Promise<void> {
    try { if (keys.length > 0) await this.redis.del(...keys); } catch (err) { this.logger.warn({ err, keys }, 'cache invalidation failed; entries expire by TTL'); }
  }
}

export const jittered = (seconds: number, spread: number): number => Math.max(1, Math.round(seconds * (1 - spread + Math.random() * 2 * spread)));
```

Using it in the service:

```ts
export class ProductsService {
  constructor(private readonly repo: ProductRepository, private readonly cache: Cache) {}

  async get(id: number): Promise<{ product: Product; cache: 'HIT' | 'MISS' | 'BYPASS' }> {
    const { value, status } = await this.cache.getOrLoad(`stockroom:v1:product:${id}`, { ttlSeconds: 60, negativeTtlSeconds: 15 }, () => this.repo.findById(id));
    if (!value) throw new NotFoundError('product', id);
    return { product: value, cache: status };
  }

  async update(id: number, patch: ProductPatch, expectedVersion?: number): Promise<Product> {
    const updated = await this.repo.update(id, patch, expectedVersion);   // 1. database
    if (!updated) throw new NotFoundError('product', id);
    await this.cache.invalidate(`stockroom:v1:product:${id}`);            // 2. then invalidate (also clears a negative entry)
    return updated;
  }
}
```

(Product creation must also invalidate the key: a `negative` marker from an earlier miss would hide the new product until its short TTL expires.)

The controller sets `X-Cache` from the status:

```ts
const { product, cache } = await service.get(id);
res.set('X-Cache', cache).set('ETag', strongEtag(product.version)).json(product);
```

## Build (20 min)

**Goal:** cache `GET /v1/products/:id` with cache-aside, prove the stampede protection, and reproduce the stale-entry race.

**Steps**

1. Implement `src/lib/cache.ts` and wire it into `ProductsService.get`/`update`/`create`/`remove`. Config: `CACHE_PRODUCT_TTL_SECONDS` (60), `CACHE_NEGATIVE_TTL_SECONDS` (15). Expose `X-Cache: HIT|MISS|BYPASS`, and add the header to the CORS `exposedHeaders`.
2. Verify behavior with `curl`: first request `MISS`, second `HIT`; `PATCH` the product and the next `GET` is a `MISS` returning the new value; `GET /v1/products/999999` returns 404 and the second call is served from the negative entry (`HIT`, still 404); creating product 999999 then makes it visible immediately (invalidation on create).
3. **Stampede experiment**: `scripts/stampede.mjs` clears the key, fires 100 concurrent `GET /v1/products/1`, and reports how many database queries ran (count them with the Prisma query log exposed through a dev-only counter endpoint `GET /_debug/query-count`, reset before the run). Record the count with single-flight on (expected: 1) and with it disabled by an env flag `CACHE_SINGLE_FLIGHT=false` (expected: about 100 with one instance). Then run **two instances** on different ports and fire 50 requests at each concurrently: single-flight is per process, so you see up to 2 queries. Add the `SET NX` lock version and show it brings it back to 1.
4. **Race experiment**: write `scripts/stale-race.mjs` that reproduces "slow reader repopulates the old value": add a dev-only artificial delay between the database read and the cache write (`CACHE_DEBUG_LOAD_DELAY_MS`), start a `GET`, issue a `PATCH` during the delay, then show the following `GET`s return the *old* name until the TTL expires. Fix it with a version check on write (store `{ value, version }` and only overwrite if the new version is higher, via a small Lua compare-and-set) and show the stale value no longer survives.
5. **Avalanche**: bulk-warm 1,000 products with and without jitter and print the histogram of remaining TTLs (`TTL` per key): without jitter they are identical.
6. **Degradation**: stop Redis; `GET /v1/products/1` must return 200 with `X-Cache: BYPASS`, and the log must show one warning per request (not a crash). Restart Redis and see `MISS` then `HIT` again.
7. Write in `notes/day-051.md` which of Stockroom's reads you would **not** cache and why (stock at order time, the order's own detail right after creation, anything per-user).

**Acceptance criteria**

```bash
curl -si localhost:3000/v1/products/1 | grep -i '^x-cache'      # X-Cache: MISS
curl -si localhost:3000/v1/products/1 | grep -i '^x-cache'      # X-Cache: HIT
curl -s -X PATCH localhost:3000/v1/products/1 -H 'If-Match: "<etag>"' -H 'Content-Type: application/json' -d '{"name":"Changed"}' > /dev/null
curl -s localhost:3000/v1/products/1 | jq -r .name              # Changed   (and X-Cache: MISS)
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/products/999999     # 404
curl -si localhost:3000/v1/products/999999 | grep -i '^x-cache'                # X-Cache: HIT  (negative entry)
node scripts/stampede.mjs        # single flight on: queries=1    off: queries~100    two instances: queries=2    with SET NX lock: queries=1
node scripts/stale-race.mjs      # before the fix: stale value served after the PATCH     after the fix: fresh value
docker compose stop redis; curl -si localhost:3000/v1/products/1 | grep -i -E '^(HTTP|x-cache)'     # 200, X-Cache: BYPASS
```

<details>
<summary>Solution</summary>

`scripts/stampede.mjs`:

```js
const base = process.env.BASE_URL ?? 'http://localhost:3000';
const N = Number(process.env.N ?? 100);
await fetch(`${base}/_debug/cache/clear?key=stockroom:v1:product:1`, { method: 'POST' });
await fetch(`${base}/_debug/query-count/reset`, { method: 'POST' });
const results = await Promise.all(Array.from({ length: N }, () => fetch(`${base}/v1/products/1`).then((r) => r.headers.get('x-cache'))));
const { selects } = await (await fetch(`${base}/_debug/query-count`)).json();
console.log(`${N} concurrent cold requests -> database SELECT statements: ${selects}   X-Cache: ${JSON.stringify(results.reduce((a, s) => ({ ...a, [s]: (a[s] ?? 0) + 1 }), {}))}`);
```

(A cold start with one `findUnique` on a product is one `SELECT` for the product itself: the counter measures how many times the *loader* ran.)

Compare-and-set to avoid overwriting a newer entry (Lua, run by `eval`):

```ts
const SET_IF_NEWER = `
  local current = redis.call('GET', KEYS[1])
  if current then
    local decoded = cjson.decode(current)
    if decoded.version and tonumber(decoded.version) >= tonumber(ARGV[2]) then return 0 end
  end
  redis.call('SET', KEYS[1], ARGV[1], 'EX', ARGV[3])
  return 1`;

await redis.eval(SET_IF_NEWER, 1, key, JSON.stringify(value), value.version, ttl);
```

With `value = { …product, version }` stored as JSON, a slow reader that carries version 1 cannot overwrite an entry written by a faster reader that already loaded version 2. (The invalidation `del` removes the entry; the stale reader then writes version 1 into an *empty* key, so also compare with the database: either keep a tiny `product:v:<id>` counter set at write time, or write a short tombstone `{ version: n }` on invalidation instead of a plain delete.) The most robust form combines all three defenses: TTL, versioned writes and tombstones. If this feels heavy for product pages, that is the point of the fourth mitigation: **accept a bounded staleness equal to the TTL**, keep the TTL short, and do not add machinery you cannot test.

Avalanche histogram:

```js
const ttls = []; for (let id = 1; id <= 1000; id++) ttls.push(await redis.ttl(`stockroom:v1:product:${id}`));
const histogram = ttls.reduce((h, t) => ({ ...h, [t]: (h[t] ?? 0) + 1 }), {});
console.log(histogram);   // without jitter: {"60":1000}; with 10% jitter: values spread between 54 and 66
```

</details>

## Pitfalls

- **Caching without a defined staleness**: nobody knows if "wrong data" is a bug or the cache.
- **Updating the cache on write instead of invalidating**: concurrent writers can leave the older value.
- **Invalidating before the database write commits**: a reader repopulates the old value between the delete and the commit.
- **No TTL.** Any invalidation bug becomes permanent.
- **Identical TTLs for bulk entries**: avalanche.
- **Stampede on a hot key** with expensive recomputation.
- **Keys missing a dimension** (role, tenant, language, query): data leaks between users.
- **Caching per-user or authorization-dependent data in a shared cache.**
- **Cache as a dependency**: Redis down becomes API down.
- **Caching `null`/errors accidentally** (a transient failure cached for the full TTL).
- **Never bumping the key version when the cached shape changes**: new code reads old-shaped data after a deploy.
- **Serializing `Date`/`BigInt` without thinking**: they come back as strings.
- **Measuring nothing.** A cache with a 20% hit ratio is cost without benefit.
- **Caching because it is "faster" without profiling** the real bottleneck.

## Interview corner

**1. [J] What is cache-aside?**
The application checks the cache first; on a miss it reads the database, stores the result in the cache with a TTL and returns it; on writes it updates the database and invalidates the cached entry. The cache only holds what was requested.
*Follow-up: why delete the entry instead of updating it?* Deleting is idempotent and independent of write order; updating can leave the older value if two writers race.

**2. [J] What is a cache stampede and how do you prevent it?**
When a hot entry expires, many concurrent requests miss and all recompute it against the database. Prevent it with single-flight coalescing, a short distributed lock so one request recomputes, stale-while-revalidate, jittered TTLs and probabilistic early refresh.
*Follow-up: how would you test it?* Fire many concurrent requests at a cold key and count how many times the loader ran.

**3. [M] What is cache penetration and how do you handle it?**
Requests for keys that do not exist always miss and always reach the database (accidentally or as an attack). Use negative caching with a short TTL, validate ids at the edge, rate limit, and for very large keyspaces put a Bloom filter in front.
*Follow-up: what is the risk of negative caching?* A newly created record stays "not found" until the marker expires, so invalidate the marker on create or keep the TTL short.

**4. [M] How can a cache-aside system serve stale data even though it invalidates on write?**
Because "read the database, then write the cache" is not atomic: a slow reader can load the old value, a writer updates the database and deletes the key, and then the reader writes the old value into the cache. Mitigations are TTLs as a backstop, versioned values or keys with a compare-and-set, tombstones, and shorter TTLs for volatile data.
*Follow-up: is that acceptable?* If the business accepts staleness up to the TTL, yes; if not, the data should not be cached or should use versioned keys.

**5. [M] What belongs in a cache key?**
Everything the value depends on: the resource id, a format version, and any dimension that changes the output (tenant, role, language, query parameters). Otherwise data leaks across users or stale shapes survive deployments.
*Follow-up: how do you roll out a new cached shape?* Bump the key version so old entries are ignored and expire.

**6. [S] Compare write-through and write-behind for a counter with millions of increments per hour.**
Write-through hits the database on every increment (slow, contended). Write-behind accumulates increments in the cache and flushes them in batches: far cheaper, with a bounded window of loss if the cache dies. For view counters that is fine (a few lost increments); for stock or money it is not. A hybrid keeps the database as the authority and the cache as an approximate, rebuildable view, flushing atomically (Lua or `GETDEL`) and idempotently.
*Follow-up: how do you avoid double counting on flush retries?* Make the flush idempotent (a flush id) or use `GETDEL`/rename-then-process so each increment is applied once.

**7. [S] Your cache hit ratio is 35% and latency barely improved. What do you investigate?**
Key cardinality (keys too specific for repeated reads, such as including timestamps or full query strings), TTLs too short for the access pattern, a working set larger than memory (evictions), per-user keys on shared data, invalidation too aggressive (every write clears everything), and whether the cached call was the bottleneck at all (profile). Fix keys and TTLs, cache at a different granularity (entities rather than pages), and remove the cache if it does not pay for itself.
*Follow-up: what metrics do you need?* Hit and miss counts per cache name, eviction counts, key and memory usage, loader latency and error rate.

## In a real codebase

The cache in this repository is a different kind from Redis, and it applies today's patterns in a different place. [src/modules/analytics-core/analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) memoizes heavy loads **in process**, keyed on a **data version** (CLAUDE.md §6: "latest AUM date, `SyncRun` rows that completed a step or stopped running — a run that has only started does not count — and fund / manager / category stamps"). The version is a **versioned-key invalidation** (Concept section): when a sync completes, the version changes, so old entries are simply never read again, with no deletion code and no write-side invalidation race. Entries also have a time limit ("up to 6 h, which only matters for writers outside the version"), the TTL backstop. Stampede protection appears as the **warm-up**: `src/cache-warmup.ts` loads the default requests of the overview pages "one after the other at start, 15 s after the data version stops changing … and again once the entries expire", so users do not trigger the expensive computations (and a version change does not make every request recompute at once). The "keep the event loop free" rules of the same section matter for cache design: a single-flight load that takes 800 ms of synchronous CPU would block every other request, so the loaders yield (`yielder()`) between items. What the repository does not need is cross-instance coherence (one process) or a cache that survives restarts (warm-up rebuilds it): the two properties a Redis cache adds.

## Further reading

- AWS Whitepaper, "Database Caching Strategies Using Redis" (cache-aside, write-through, write-behind): https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html
- Redis documentation, "Client-side caching" and "Distributed locks" (`SET NX PX`): https://redis.io/docs/latest/develop/
- Vattani, Chierichetti, Lowenstein, "Optimal Probabilistic Cache Stampede Prevention" (early expiration): https://cseweb.ucsd.edu/~avattani/papers/cache_stampede.pdf
