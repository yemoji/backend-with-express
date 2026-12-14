# Day 50: Redis data types and what each is for

**Day 50 · Phase 2: Data · Week 8 · Level: Mid**

## Goal

By the end of today you can:

- explain what Redis is, why its commands are atomic, and what it does and does not guarantee about durability and memory;
- choose the right data type (string, hash, list, set, sorted set, stream, pub/sub) for a counter, a cache entry, a queue, a leaderboard, a lock and a feed;
- use `ioredis` from Node correctly: error handling, timeouts, pipelines, and degraded behavior when Redis is down.

## Recall (10 min)

1. (Yesterday) Which strategy proves orders safe under 50 parallel requests, and which must fail the same checker?
2. (Two days ago) What are two reasons to prefer embedding or referencing in a document store?
3. (Sixteen days ago, Day 34) How does an idempotency key protect against duplicate orders?

<details>
<summary>Answers</summary>

1. The conditional atomic update (or the row lock) passes; the naive read-then-write must fail it (otherwise the test cannot detect the bug).
2. Embed data that belongs to one parent, is read with it and is bounded; reference data that is shared, large, unbounded or accessed independently.
3. The server stores the key with a request fingerprint and the response, replays it on retry, rejects reuse with a different body and reserves the key atomically.

</details>

## Concept (25 min)

> I executed the commands in this lesson against `ioredis-mock` 9 (an in-memory re-implementation of the Redis command set) because no Redis server was available while preparing the course. Return values and command semantics shown below match Redis; I did not measure server performance, persistence or eviction behavior. Check anything operational against the Redis documentation.

### What Redis is

Redis is an **in-memory data structure server**. A client connects over TCP (RESP protocol), sends commands, and gets answers in well under a millisecond. All data lives in RAM (optionally persisted), organized as **keys** pointing to **typed values**. It is used as a cache, a counter store, a session store, a rate-limit counter, a leaderboard, a lightweight queue and a message broker, and as the backing store of job queues (BullMQ, Day 85).

Properties that explain everything else:

- **Single-threaded command execution.** Redis executes commands **one at a time**. Therefore every single command is **atomic**: `INCR` cannot lose an update, and two clients cannot interleave inside one command. (I/O may use threads, execution does not.) The flip side: **one slow command blocks everyone**. `KEYS *` on a million keys, a huge `LRANGE`, or a long Lua script stalls all clients.
- **Memory-bound.** The dataset must fit in RAM. When it does not, Redis either **refuses writes** or **evicts** keys, depending on `maxmemory-policy` (`noeviction`, `allkeys-lru`, `allkeys-lfu`, `volatile-lru`, …). A cache wants an eviction policy; a queue or a lock store must not silently lose data. Never share one Redis between a cache that is allowed to be evicted and data that is not.
- **Persistence is optional and weaker than a database.** **RDB** snapshots (periodic, may lose the last minutes) and **AOF** (an append-only log, fsynced every second or every write) can restore data after a restart. Replication and Sentinel/Cluster add failover, with possible loss of acknowledged writes during a failover. Treat Redis as a fast, mostly-durable layer next to your database, not as the system of record for money or inventory.
- **Keys and values.** Keys are binary-safe strings; values have a **type**, and each type has its own commands. A command used on the wrong type returns an error (`WRONGTYPE`).

### Data types and what each is for

| Type | What it is | Typical use | Commands (a few) |
| ---- | ---------- | ----------- | ---------------- |
| **String** | Bytes (up to 512 MB): text, a JSON blob, an integer | Cached JSON, counters, flags, locks, tokens | `SET`, `GET`, `INCR`, `INCRBY`, `SET … NX`, `GETEX` |
| **Hash** | A map of field → string under one key | An object with several fields; counters per field | `HSET`, `HGET`, `HGETALL`, `HINCRBY` |
| **List** | A linked list of strings | A recent-items feed, a simple queue | `LPUSH`, `RPUSH`, `LPOP`, `BRPOP`, `LRANGE`, `LTRIM` |
| **Set** | Unordered unique strings | Tags, unique visitors, membership checks, set algebra | `SADD`, `SISMEMBER`, `SMEMBERS`, `SINTER`, `SCARD` |
| **Sorted set (ZSET)** | Unique members, each with a numeric **score**, ordered by score | Leaderboards, "top N", time-ordered indexes, delayed jobs (score = run time), sliding-window rate limits | `ZADD`, `ZINCRBY`, `ZREVRANGE`, `ZRANGEBYSCORE`, `ZREMRANGEBYSCORE`, `ZRANK` |
| **Stream** | An append-only log with ids, consumer groups and acknowledgements | Durable event/work queues, audit trails | `XADD`, `XREADGROUP`, `XACK` |
| **Pub/Sub** | Channels; messages are delivered to current subscribers only | Broadcasting live updates (Day 108) | `PUBLISH`, `SUBSCRIBE` |
| **Bitmap / HyperLogLog** | Bit operations / approximate distinct counts in ~12 KB | Daily active users, "seen" flags / unique counts with 0.8% error | `SETBIT`, `PFADD`, `PFCOUNT` |
| **Geo** | Points in a sorted set | "Within 5 km" queries | `GEOADD`, `GEOSEARCH` |

Examples I ran, with their results:

```text
SET product:1 '{"id":1,"name":"Bolt"}' EX 60        → OK         GET → the JSON            TTL → 60
SET lock:job a PX 5000 NX                           → OK         the same with b → null    (only one acquires the lock)
INCR views:1 (twice), INCRBY views:1 5              → 1, 2, 7                              (atomic counter)
HSET stock:1 onHand 10 reserved 2                   → 2          HGETALL → {onHand:"10",reserved:"2"}   HINCRBY onHand -3 → 7
LPUSH recent a b c ; LTRIM recent 0 1               → LRANGE → ["c","b"]                   (a bounded "recent items" list)
SADD tags:1 x y x                                   → 2          (the duplicate x is ignored)
ZADD product:views 5 p1 9 p2 2 p3 ; ZREVRANGE product:views 0 1 WITHSCORES → ["p2","9","p1","5"]
ZINCRBY product:views 10 p3                         → 12         ZREVRANK p3 → 0           (p3 is now the top product)
```

Notes: hash values are **strings** (the `10` came back `"10"`): you parse numbers yourself. `SET … NX` ("only if not exists") plus `PX`/`EX` (expiry) in **one command** is the primitive for locks and idempotency reservations; doing `SETNX` then `EXPIRE` as two commands has a window where a crash leaves a lock that never expires.

### Expiry (TTL)

Almost everything you cache should have a **TTL**: `SET key value EX 60`, `EXPIRE key 60`, `PEXPIRE` (ms), `TTL`/`PTTL` to read it. Expiry is enforced lazily (when a key is accessed) and by a background sampler, so an expired key stops being visible immediately but memory may be released slightly later. A TTL is also your safety net against caching bugs: stale data fixes itself.

### Atomicity beyond one command

- **`MULTI … EXEC`** queues commands and runs them as one uninterrupted block. Unlike SQL, there is **no rollback**: if one command fails at run time, the others still run. `WATCH` adds optimistic locking (abort `EXEC` if a watched key changed).
- **Lua scripts** (`EVAL`) run atomically inside Redis and are the tool for read-modify-write logic that must not interleave: the classic fixed-window rate limiter is `INCR` and `PEXPIRE` on first hit, in one script (the mock returned `1` then `2` for two calls). Keep scripts short (they block the server). Day 101 builds limiters this way.
- **Pipelines** (`redis.pipeline()`) send many commands in one network round trip without atomicity: the fix for "100 commands = 100 round trips".

### Key design

- **Namespaced keys with colons**: `stockroom:product:42`, `stockroom:views:42`, `stockroom:ratelimit:login:203.0.113.9`. Include the service and version (`v1`) when several apps share an instance, so a deploy can change a format without reading old data.
- **Everything has a TTL, or an explicit owner who deletes it.** A keyspace that only grows is a memory leak.
- **Never run `KEYS *`** in production: it is O(N) and blocks the server. Use **`SCAN`** (cursor-based iteration).
- **Avoid big keys** (a 50 MB string, a list of a million items) and **hot keys** (one key hit by every request): they cap throughput and cause latency spikes; split or replicate in the application.
- **Serialization**: JSON strings are fine for caches; use hashes when you update single fields.
- **Memory**: estimate (`MEMORY USAGE key`), and cap with `maxmemory`.

### `ioredis` from Node

```ts
import Redis from 'ioredis';

export function createRedis(url: string, onError: (err: Error) => void): Redis {
  const redis = new Redis(url, {
    lazyConnect: false,
    connectTimeout: 5_000,
    maxRetriesPerRequest: 1,          // fail a command after 1 retry instead of waiting while the server is down
    enableOfflineQueue: false,        // do not buffer commands while disconnected (for caches: fail fast)
    retryStrategy: (times) => Math.min(times * 200, 3_000),   // reconnect with backoff
  });
  redis.on('error', onError);          // REQUIRED: an unhandled 'error' event crashes the process (Day 8)
  return redis;
}
```

Points that matter:

- **Always attach an `'error'` listener**: connection failures emit `'error'` on the client.
- **Failure policy per use**: for a **cache**, Redis down must degrade to "no cache" (a slower response), never to an outage: set `enableOfflineQueue: false` and small `maxRetriesPerRequest`, catch errors around cache calls. For **BullMQ** (Day 85) the opposite is required (`maxRetriesPerRequest: null`) because workers must wait for Redis.
- **One client per purpose**: a connection that has issued `SUBSCRIBE` can only run pub/sub commands; use a separate client for subscribing (Day 108) and for BullMQ.
- **Pipelines** for batches: `await redis.pipeline().incr('a').expire('a', 60).exec()` returns `[[err, result], …]`.
- **Shutdown**: `await redis.quit()` sends pending commands then closes (Day 80).
- Redis is **not** an application-facing server: bind it to a private network, require `AUTH`/ACLs, never publish port 6379 to the internet (a classic breach: open Redis instances are used to write files and run code).

## Code

`src/lib/redis.ts` (the factory above) and a small wrapper that makes cache-style calls non-fatal. `src/lib/safe-redis.ts`:

```ts
import type Redis from 'ioredis';

import type { Logger } from 'pino';

/** Runs a Redis operation; on failure logs and returns the fallback so the request still succeeds. */
export async function bestEffort<T>(logger: Logger, label: string, op: () => Promise<T>, fallback: T): Promise<T> {
  try {
    return await op();
  } catch (err) {
    logger.warn({ err, label }, 'redis operation failed; continuing without it');
    return fallback;
  }
}
```

The product view counters and the leaderboard, `src/modules/stats/views.service.ts`:

```ts
import type Redis from 'ioredis';

const KEY = (id: number): string => `stockroom:v1:views:${id}`;
const BOARD = 'stockroom:v1:views:board';

export class ViewsService {
  constructor(private readonly redis: Redis) {}

  /** Count one view: a per-product counter and the leaderboard, in one round trip. */
  async record(productId: number): Promise<void> {
    await this.redis.pipeline().incr(KEY(productId)).zincrby(BOARD, 1, String(productId)).exec();
  }

  async count(productId: number): Promise<number> {
    return Number((await this.redis.get(KEY(productId))) ?? 0);
  }

  async top(limit: number): Promise<{ productId: number; views: number }[]> {
    const flat = await this.redis.zrevrange(BOARD, 0, limit - 1, 'WITHSCORES');   // [member, score, member, score, …]
    const out: { productId: number; views: number }[] = [];
    for (let i = 0; i < flat.length; i += 2) out.push({ productId: Number(flat[i]), views: Number(flat[i + 1]) });
    return out;
  }
}
```

Using it without ever failing a request, in the products controller:

```ts
router.get('/:id', async (req, res) => {
  const { id } = parse(idParamsSchema, req.params);
  const product = await service.get(id);
  void bestEffort(req.log, 'views.record', () => views.record(id), undefined);     // fire and forget; errors are logged, not thrown
  res.json(product);
});
```

```bash
docker compose exec redis redis-cli get stockroom:v1:views:1
docker compose exec redis redis-cli zrevrange stockroom:v1:views:board 0 4 withscores
docker compose exec redis redis-cli ttl stockroom:v1:views:1       # -1: no expiry (this counter is meant to persist)
```

## Build (20 min)

**Goal:** add Redis to Stockroom for view counters and a top-products leaderboard, and make the API survive Redis being down.

**Steps**

1. `npm install ioredis`. Add `REDIS_URL` (default `redis://localhost:6380`) to the config schema and `.env.example`. Create `src/lib/redis.ts` (pino logger in the `'error'` handler) and close it on shutdown.
2. Implement `ViewsService` (above). Record a view on `GET /v1/products/:id` **without awaiting** and without ever failing the response. Add `GET /v1/stats/top-products?limit=5` returning `[{ product: { id, sku, name }, views }]` (join the ids with the products repository in **one** query, not one per id).
3. Add a "recently viewed products" feature with a **list**: `LPUSH stockroom:v1:recent <id>` then `LTRIM … 0 9`, and `GET /v1/stats/recent` returning the last 10 distinct ids (a list allows duplicates: de-duplicate with `LREM` before `LPUSH`, or switch to a sorted set scored by timestamp and compare).
4. Add a **set**-based unique-visitor counter: `SADD stockroom:v1:visitors:<yyyy-mm-dd> <ip>` with a 2-day TTL, and `SCARD` for the count; then replace it with `PFADD`/`PFCOUNT` (HyperLogLog) and compare memory with `MEMORY USAGE` for 100,000 distinct values.
5. Use **`SCAN`** (not `KEYS`) in a dev-only endpoint `GET /_debug/redis/keys?match=stockroom:v1:views:*` that returns at most 100 keys.
6. **Failure test**: stop Redis (`docker compose stop redis`) and show that `GET /v1/products/1` still returns 200 with an `ioredis` error logged, that `GET /v1/stats/top-products` returns `503 STATS_UNAVAILABLE` (a feature that *needs* Redis fails clearly), and that the process does not crash. Restart Redis and show recovery without restarting the API.
7. In `notes/day-050.md` answer: which type would you use for (a) a login-attempt counter that expires, (b) a "last 20 searches" list per user, (c) a delayed-job schedule, (d) a lock that expires, (e) per-product stock snapshots with several fields? Justify each.

**Acceptance criteria**

```bash
for i in 1 2 3; do curl -s -o /dev/null localhost:3000/v1/products/1; done; curl -s -o /dev/null localhost:3000/v1/products/2
docker compose exec redis redis-cli get stockroom:v1:views:1                                   # "3"
docker compose exec redis redis-cli zrevrange stockroom:v1:views:board 0 1 withscores           # 1, 3, 2, 1
curl -s "localhost:3000/v1/stats/top-products?limit=2" | jq -c '.[] | {id: .product.id, views}'  # {"id":1,"views":3} {"id":2,"views":1}
docker compose stop redis
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/products/1                           # 200 (degraded)
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/stats/top-products                   # 503
docker compose start redis; sleep 3; curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/stats/top-products   # 200 again
curl -s "localhost:3000/_debug/redis/keys?match=stockroom:v1:views:*" | jq length               # a small number
```

<details>
<summary>Solution</summary>

The leaderboard endpoint with one product query:

```ts
router.get('/stats/top-products', async (req, res) => {
  const { limit } = parse(z.object({ limit: z.string().regex(/^\d+$/).transform(Number).refine((n) => n >= 1 && n <= 50).default('10') }).strict(), req.query);
  let top;
  try {
    top = await views.top(limit);
  } catch (err) {
    throw new AppError(503, 'STATS_UNAVAILABLE', 'View statistics are temporarily unavailable', { cause: err, headers: { 'Retry-After': '5' } });
  }
  const products = await productsService.findManyByIds(top.map((t) => t.productId));          // one query
  const byId = new Map(products.map((p) => [p.id, p]));
  res.json(top.flatMap((t) => { const p = byId.get(t.productId); return p ? [{ product: { id: p.id, sku: p.sku, name: p.name }, views: t.views }] : []; }));
});
```

Recently viewed with a sorted set (de-duplicates naturally, orders by recency):

```ts
async recordRecent(productId: number): Promise<void> {
  await this.redis.pipeline()
    .zadd('stockroom:v1:recent', Date.now(), String(productId))      // re-adding updates the score: no duplicates
    .zremrangebyrank('stockroom:v1:recent', 0, -11)                  // keep the 10 highest scores
    .exec();
}
async recent(): Promise<number[]> { return (await this.redis.zrevrange('stockroom:v1:recent', 0, 9)).map(Number); }
```

The list version needs `LREM key 0 id` before `LPUSH` to avoid duplicates and is three commands instead of two; the sorted set is the better structure here.

HyperLogLog versus set memory (typical values; run it yourself): 100,000 distinct IP strings in a set take several megabytes (`MEMORY USAGE` ≈ 6–8 MB), while the same count in a HyperLogLog stays near **12 KB** with about 0.8% error. For "how many unique visitors" that error is irrelevant; for "is this exact visitor in the set" you need the set.

`SCAN` helper:

```ts
async function scanKeys(redis: Redis, match: string, max = 100): Promise<string[]> {
  const keys: string[] = [];
  let cursor = '0';
  do {
    const [next, batch] = await redis.scan(cursor, 'MATCH', match, 'COUNT', 200);
    keys.push(...batch);
    cursor = next;
  } while (cursor !== '0' && keys.length < max);
  return keys.slice(0, max);
}
```

`SCAN` returns a cursor and may return duplicates and an empty batch while the cursor is not `'0'`; it never blocks the server for long, unlike `KEYS`. Which type for step 7: (a) a string with `INCR` + `EXPIRE` (or `SET … EX`) set on the first hit; (b) a list with `LPUSH` + `LTRIM` (or a sorted set if de-duplication matters); (c) a sorted set scored by run time (`ZRANGEBYSCORE` for due jobs); (d) a string with `SET NX PX`; (e) a hash with `HSET`/`HINCRBY`.

</details>

## Pitfalls

- **No `'error'` listener on the client.** The first connection failure crashes the process.
- **A cache outage that becomes a site outage**: offline queue enabled, long retries, uncaught rejections. Degrade explicitly.
- **`KEYS *` in production.** Blocks the single-threaded server. Use `SCAN`.
- **`SETNX` then `EXPIRE` as two commands**, leaving immortal locks after a crash. Use `SET … NX PX` (and a token to release, Day 54).
- **Keys without TTL** that grow forever.
- **Treating hash and counter values as numbers.** They are strings.
- **Using Redis as the source of truth for inventory or money** without a durability and failover story.
- **Sharing a cache instance with non-evictable data** under an `allkeys-lru` policy: the queue entries get evicted.
- **A subscribed connection used for other commands.** Errors; use a dedicated client.
- **Hot keys and big keys.** Latency spikes and uneven load.
- **Storing secrets or personal data in Redis without TTL or access control.**
- **Exposing port 6379** beyond the private network.
- **Forgetting that `MULTI/EXEC` does not roll back.**
- **One round trip per command in a loop** instead of a pipeline.

## Interview corner

**1. [J] What is Redis and what is it used for?**
An in-memory key-value store with rich data structures, very fast, used for caching, counters, sessions, rate limiting, queues, leaderboards and pub/sub. It complements a primary database rather than replacing it.
*Follow-up: why is it fast?* Data in RAM, a simple protocol, and single-threaded execution without lock contention.

**2. [J] Why is `INCR` safe under concurrent requests?**
Redis executes commands one at a time, so `INCR` is an atomic read-modify-write on the server: two clients cannot overwrite each other the way a `GET` then `SET` from the application could.
*Follow-up: how do you get the same for several commands?* `MULTI/EXEC`, or a Lua script if the commands depend on each other's results.

**3. [M] Which Redis type would you use for a leaderboard, a delayed-job schedule and a unique visitor count?**
A sorted set for the leaderboard (`ZINCRBY`, `ZREVRANGE`), a sorted set scored by run time for delayed jobs (`ZRANGEBYSCORE` for due items), and a set for exact unique visitors or a HyperLogLog for an approximate count in about 12 KB.
*Follow-up: set versus HyperLogLog?* The set is exact and memory-proportional to the number of members; the HyperLogLog is constant memory with about 1% error and cannot list members.

**4. [M] How do you implement a safe distributed lock with Redis, and what are its limits?**
`SET lock:resource <unique-token> NX PX <ttl>` to acquire; release only if the stored token matches (a Lua script doing compare-and-delete), so you never delete someone else's lock after your TTL expired. Limits: the lock can expire while the holder is still working (use a TTL longer than the work and fencing tokens when correctness matters), failover can lose a lock, and clock/pause issues exist. It is an efficiency tool for avoiding duplicate work; for correctness rely on database constraints or fencing (Day 54).
*Follow-up: why a token?* Otherwise a slow client could delete a lock that has since been acquired by another.

**5. [M] What happens to your application when Redis goes down, and how should it behave?**
That depends on the role. For a cache, requests should keep working without it (a miss, slower), so I disable offline queueing, use short timeouts and catch errors. For a rate limiter, I choose fail-open (allow) or fail-closed (reject) deliberately. For a queue or session store, the feature is unavailable and the API returns `503` clearly. In all cases there is a metric and an alert, and the process never crashes from the client's `'error'` event.
*Follow-up: what about when Redis comes back?* The client reconnects with backoff; a cache is simply cold, so protect the database from a stampede (Day 51).

**6. [S] How does Redis persistence work and how much data can you lose?**
RDB writes point-in-time snapshots at intervals (a crash loses everything since the last snapshot); AOF appends every write to a log, fsynced always, every second (usually at most one second lost) or left to the OS. Replication to replicas is asynchronous, so a failover can lose acknowledged writes. Redis is therefore fine for caches, counters that can be rebuilt, and queues with at-least-once retry, but not as the only copy of business-critical data.
*Follow-up: how would you design inventory counters in Redis safely?* Keep the database as the source of truth and Redis as a reservation or cache layer that is reconciled and rebuildable.

**7. [S] A Redis instance shows 50 ms latency spikes every few minutes. What do you check?**
Slow or O(N) commands (`KEYS`, huge `SMEMBERS`/`LRANGE`/`HGETALL`, big deletes: `SLOWLOG GET`), big keys (`--bigkeys`, `MEMORY USAGE`), expiry storms (many keys expiring at the same moment), RDB/AOF rewrites forking the process (copy-on-write pauses), memory pressure and swapping, network and client behavior (no pipelining, connection storms), and hot keys. Fixes: `SCAN` and `UNLINK` (non-blocking delete) instead of blocking commands, jitter on TTLs, smaller values, more memory headroom, and moving heavy structures out of the instance.
*Follow-up: how do you spread expiry?* Add random jitter to TTLs so keys written together do not all expire together.

## In a real codebase

This service does not use Redis: there is no `ioredis` in [package.json](../../../../package.json), which is consistent with CLAUDE.md §2's rule against adding libraries without a case. Where a cache or shared fast store would sit, the code uses **in-process memory** instead. [analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) memoizes heavy loads inside the Node process on a "data version" (CLAUDE.md §6: "heavy loads are memoized in process … entries live up to 6 h"), and `src/cache-warmup.ts` fills the entries at start-up. That is the other side of Day 53's trade-off: with one instance and data that changes only when a sync finishes, an in-process cache costs nothing to operate and is faster than any network hop, at the price that **each instance has its own cache** (a second instance would recompute everything and could disagree for a moment) and that a restart clears it. A distributed cache like Redis becomes the better choice when several instances should share the work or when the cache must survive restarts. The scheduling and counting roles you saw for Redis today (delayed jobs, queues) are taken in this codebase by **Temporal** (CLAUDE.md §6: "periodic gRPC → Postgres sync" through schedules and workers) rather than by Redis-backed queues.

## Further reading

- Redis documentation, "Data types": https://redis.io/docs/latest/develop/data-types/
- Redis documentation, "Persistence": https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- ioredis README: https://github.com/redis/ioredis
