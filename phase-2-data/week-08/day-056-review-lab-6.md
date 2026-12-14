# Day 56: Review, Lab 6 and the Phase 2 mock interview

**Day 56 · Phase 2: Data · Week 8 · Level: Mid**

This closes Phase 2. Today you consolidate Days 50–55, finish **Lab 6** (Redis, HTTP caching, rate limiting and a streamed CSV export), drill SQL the way interviews ask it, and sit the **mid-level mock interview** that covers Phase 2: the database, the ORM, concurrency and caching.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–40 | Lab 6: run the checker and the manual checks |
| 40–55 | SQL interview drill (ten tasks, ten minutes of thinking before you open any solution) |
| 55–85 | Mock interview (below), ideally with another person; otherwise record and replay |
| 85–90 | Self-assessment |

Today is longer than a normal day on purpose: it is the end of the data phase.

## Goal

By the end of today you can:

- show a Stockroom that caches product reads in Redis with invalidation, answers conditional requests with `304`, throttles login with an atomic counter, and streams a CSV in constant memory;
- write the common interview SQL (top-N, anti-join, latest-per-group, running totals, gap-filling, reconciliation) without notes and say why each form is correct;
- answer the Phase 2 questions about transactions, locking, indexes, ORMs and caches in 30–90 seconds each.

## Explain these out loud (60–90 seconds each)

1. Redis data types and which one fits counters, leaderboards, sessions and queues; why Redis is single-threaded and what `KEYS` does to it (Day 50).
2. Cache-aside end to end: read path, write path, why invalidate rather than update, stampede and single-flight, negative caching, and what you do when Redis is down (Day 51).
3. `Cache-Control`, `ETag`, `Last-Modified`, `Vary`: freshness versus validation, and what a `304` saves (Day 52).
4. In-process versus distributed cache: staleness across instances, memory per instance, a two-level cache (Day 53).
5. Sessions in Redis, an atomic fixed-window limiter, a `SET NX PX` lock with a token and why it is not a correctness guarantee (Day 54).
6. A constant-memory export: keyset loop, backpressure, CSV rules, and what happens when the stream fails halfway (Day 55).

## Quiz (15 questions)

**1. [J]** Why is `KEYS *` dangerous in production, and what do you use instead?

<details><summary>Answer</summary>

Redis executes commands one at a time on a single thread, and `KEYS` walks the whole keyspace in one command, blocking every other client for the duration. Use `SCAN` with a `MATCH` pattern and a `COUNT` hint, which iterates in small steps (and may return a key more than once, so de-duplicate).

</details>

**2. [J]** Describe the cache-aside read and write paths.

<details><summary>Answer</summary>

Read: look in the cache; on a hit return it; on a miss load from the database, store it with a TTL and return it. Write: update the database first, then **invalidate** (delete) the cache key, so the next read reloads the fresh value. The TTL is the backstop for every failure in between.

</details>

**3. [J]** What is the difference between `Cache-Control: no-cache` and `no-store`?

<details><summary>Answer</summary>

`no-cache` allows storing the response but requires **revalidation** with the origin before each reuse (usually cheap thanks to `ETag` and `304`). `no-store` forbids storing it at all.

</details>

**4. [J]** What does a `304 Not Modified` response contain, and what does it save?

<details><summary>Answer</summary>

Headers only (validators, cache headers), no body. It saves bandwidth and client processing; whether it saves server work depends on checking the validator before loading and serializing the resource.

</details>

**5. [J]** Why must `INCR` and `EXPIRE` be done atomically in a rate limiter?

<details><summary>Answer</summary>

If the process dies between them the counter has no expiry and the client is blocked forever. Use a Lua script (`INCR` plus `PEXPIRE` on the first hit) or `SET key 0 EX n NX` followed by `INCR`.

</details>

**6. [M]** What is a cache stampede and how do you prevent it?

<details><summary>Answer</summary>

When a hot key expires, many concurrent requests miss at once and all hit the database to rebuild the same value. Prevent it with single-flight (one in-process promise per key), a distributed lock or `SET NX` marker, TTL jitter so keys do not expire together, early refresh (refresh-ahead) or serving stale while one request refreshes.

</details>

**7. [M]** Two requests race: a slow reader loaded the old value, a writer updated and invalidated, then the reader wrote the old value to the cache. What happens, and what fixes it?

<details><summary>Answer</summary>

The cache holds the old value until the TTL expires (a stale entry after a "correct" invalidation). Fixes: store a version with the value and only overwrite when the new version is higher (compare-and-set in Lua), use versioned keys, short TTLs, or delete again after a short delay (delayed double delete).

</details>

**8. [M]** When is an in-process cache better than Redis, and what is its main weakness?

<details><summary>Answer</summary>

For small, hot, rarely changing data read on every request (no network hop, no serialization). Its weakness is that each instance has its own copy, so instances disagree until entries expire, memory is multiplied per instance, and there is no shared invalidation unless you add pub/sub or version checks. A short TTL, or an L1 in front of Redis, bounds the staleness.

</details>

**9. [M]** What does `Vary: Accept-Encoding` do?

<details><summary>Answer</summary>

It tells caches that the response depends on the request's `Accept-Encoding`, so they must store a separate copy per distinct value and only reuse one for a request whose header matches. Without it a gzip body could be served to a client that cannot decode it.

</details>

**10. [M]** Why is a Redis lock (`SET NX PX`) not enough to protect money or stock?

<details><summary>Answer</summary>

The TTL can expire while the holder is paused (garbage collection, slow I/O, a stalled network), so a second process acquires the lock while the first still believes it holds it; a failover can also lose it. Correctness must be enforced by the data store: constraints, conditional updates, row locks, or a fencing token the resource verifies.

</details>

**11. [M]** Why does a streamed export need a `LIMIT`-based keyset loop rather than `OFFSET`?

<details><summary>Answer</summary>

`OFFSET n` makes the database produce and discard *n* rows for every batch, so the total cost is quadratic, and rows shift if data changes between batches. A keyset query (`WHERE id > last ORDER BY id LIMIT n`) seeks through an index and is stable.

</details>

**12. [M]** The CSV download fails after 100 MB. What does the client see and what can the server do?

<details><summary>Answer</summary>

The `200` status was already sent, so the response cannot become an error: the connection is closed mid-body (a truncated chunked response). The server destroys the response, logs once, and the error handler must check `res.headersSent` and delegate to Express's default handler. To limit the damage, validate before the first byte and offer a row-count trailer or checksum.

</details>

**13. [S]** Product reads are 100× the writes, and the product page is also viewed through a CDN. Design the caching layers.

<details><summary>Answer</summary>

Browser/CDN: `Cache-Control: public, max-age=60, stale-while-revalidate=…` for public data (or `no-cache` plus a strong `ETag` when freshness matters), with `Vary` on anything that changes the body. Server: cache-aside in Redis keyed by id and version with TTL plus jitter, invalidation on write, single-flight against stampedes and a small in-process L1 for the hottest keys. The database stays the source of truth; every layer is optional, and stale reads are bounded by TTLs that match the business tolerance. Measure hit ratios per layer and watch the invalidation path, which is where bugs live.

</details>

**14. [S]** Your cache hit ratio is 98% yet the database is overloaded at peak. What do you look at?

<details><summary>Answer</summary>

2% of a huge request rate is still large: check absolute miss rate, not just the ratio; stampedes on a few hot keys; keys with very short TTLs or aligned expiries; misses on non-existent ids (no negative caching, which a scanner can drive); expensive queries behind the misses (fix with indexes, Day 39); and write amplification from invalidations that clear many keys.

</details>

**15. [S]** How do you let customers download a year of data without taking the API down?

<details><summary>Answer</summary>

Make it an asynchronous export job: validate and enqueue (idempotent per user and parameters), a worker streams batches by keyset to object storage, the client polls or is notified and downloads through a signed expiring link. Limit concurrent exports per user, run against a replica, resume from the last key on failure, and keep small exports synchronous and streamed.

</details>

## Lab 6: the proof

Reference: [lab/checkpoints.md, W8](../../lab/checkpoints.md#w8--day-56-lab-6-redis-http-caching-streamed-csv).

**State.**

- Redis runs in compose; product reads use cache-aside with TTL, single-flight, invalidation on write and `X-Cache: HIT|MISS|BYPASS` (Day 51).
- `ETag` and `Cache-Control` on product reads, with `304` answers (Day 52).
- View counters and `GET /v1/stats/top-products` (Day 50); a hand-written login limiter that returns `429` with `Retry-After` (Day 54).
- `GET /v1/reports/stock-movements.csv` streams in constant memory (Day 55), with at least 100,000 seeded movements.

**The checker**, `scripts/lab6-check.mjs`. It uses `node:http` (never `fetch`: Day 52). Run the API with the dev debug routes enabled, a seeded database, and optionally `--pid` (the server's process id, used to sample memory where `ps` exists):

```js
import http from 'node:http';
import { execFileSync } from 'node:child_process';
import { parseArgs } from 'node:util';

const { values } = parseArgs({ options: { base: { type: 'string', default: 'http://localhost:3000' }, pid: { type: 'string' }, 'min-rows': { type: 'string', default: '1000' } } });
const base = new URL(values.base);
const minRows = Number(values['min-rows']);

const request = (path, { method = 'GET', headers = {}, body, abortAfterBytes } = {}) => new Promise((resolve, reject) => {
  const started = performance.now();
  let firstByteAt = null;
  const req = http.request({ host: base.hostname, port: base.port, path, method, headers: body ? { 'Content-Type': 'application/json', ...headers } : headers }, (res) => {
    const chunks = [];
    let received = 0;
    res.on('data', (chunk) => {
      firstByteAt ??= performance.now();
      received += chunk.length;
      if (abortAfterBytes === undefined) chunks.push(chunk);
      if (abortAfterBytes !== undefined && received >= abortAfterBytes) req.destroy();
    });
    const done = (aborted) => resolve({ status: res.statusCode, headers: res.headers, body: Buffer.concat(chunks), bytes: received, aborted, ms: performance.now() - started, firstByteMs: (firstByteAt ?? performance.now()) - started });
    res.on('end', () => done(false));
    res.on('close', () => done(abortAfterBytes !== undefined));
    res.on('error', () => done(true));
  });
  req.on('error', (err) => { if (abortAfterBytes === undefined) reject(err); });
  if (body) req.write(JSON.stringify(body));
  req.end();
});

// Minimal RFC 4180 reader: enough to check that every record has the same number of fields.
function parseCsv(text) {
  const rows = []; let row = [], field = '', quoted = false;
  for (let i = 0; i < text.length; i++) {
    const c = text[i];
    if (quoted) { if (c === '"') { if (text[i + 1] === '"') { field += '"'; i++; } else quoted = false; } else field += c; }
    else if (c === '"') quoted = true;
    else if (c === ',') { row.push(field); field = ''; }
    else if (c === '\r' && text[i + 1] === '\n') { row.push(field); rows.push(row); row = []; field = ''; i++; }
    else field += c;
  }
  if (field !== '' || row.length) { row.push(field); rows.push(row); }
  return rows;
}

const rssMb = (pid) => { try { return Number(execFileSync('ps', ['-o', 'rss=', '-p', pid], { encoding: 'utf8' }).trim()) / 1024; } catch { return null; } };

const results = [];
const check = async (name, fn) => {
  try { const r = await fn(); results.push([r === 'skip' ? 'skip' : true, name]); }
  catch (err) { results.push([false, `${name}: ${err.message}`]); }
};
const eq = (actual, expected, what) => { if (actual !== expected) throw new Error(`${what}: expected ${expected}, got ${actual}`); };
const ok = (cond, what) => { if (!cond) throw new Error(what); };

// ---- cache-aside and conditional requests (Days 51, 52) ----
await request('/_debug/cache/clear?key=stockroom:v1:product:1', { method: 'POST' });
const miss = await request('/v1/products/1');
const hit = await request('/v1/products/1');
await check('cache-aside: first read MISS, second HIT', () => { eq(miss.headers['x-cache'], 'MISS', 'first'); eq(hit.headers['x-cache'], 'HIT', 'second'); });
await check('a product read has a strong ETag and an explicit Cache-Control', () => { ok(/^"[^"]+"$/.test(hit.headers.etag ?? ''), 'strong etag'); ok(Boolean(hit.headers['cache-control']), 'cache-control'); });
await check('If-None-Match -> 304 with no body', async () => { const r = await request('/v1/products/1', { headers: { 'If-None-Match': hit.headers.etag } }); eq(r.status, 304, 'status'); eq(r.body.length, 0, 'body'); });
await check('invalidation: after a PATCH the next read is a MISS with a new ETag', async () => {
  const patch = await request('/v1/products/1', { method: 'PATCH', headers: { 'If-Match': hit.headers.etag }, body: { name: `Lab6 ${Date.now()}` } });
  ok([200, 204].includes(patch.status), `patch status ${patch.status}`);
  const after = await request('/v1/products/1');
  eq(after.headers['x-cache'], 'MISS', 'x-cache'); ok(after.headers.etag !== hit.headers.etag, 'etag changed');
});

// ---- view counters (Day 50) ----
await check('view counters and top-products', async () => {
  const before = JSON.parse((await request('/v1/stats/top-products?limit=50')).body.toString());
  const viewsBefore = before.find((r) => r.product.id === 1)?.views ?? 0;
  for (let i = 0; i < 3; i++) await request('/v1/products/1');
  await new Promise((r) => setTimeout(r, 300));              // recording is fire-and-forget
  const after = JSON.parse((await request('/v1/stats/top-products?limit=50')).body.toString());
  ok((after.find((r) => r.product.id === 1)?.views ?? 0) >= viewsBefore + 3, 'product 1 gained at least 3 views');
});

// ---- rate limiting (Day 54) ----
await check('login limiter: five 401 then 429 with Retry-After', async () => {
  const email = `lab6-${Date.now()}@x.test`;
  const codes = [];
  let last;
  for (let i = 0; i < 6; i++) { last = await request('/v1/auth/login', { method: 'POST', body: { email, password: 'x' } }); codes.push(last.status); }
  eq(codes.join(' '), '401 401 401 401 401 429', 'sequence'); ok(Number(last.headers['retry-after']) > 0, 'Retry-After');
});

// ---- streamed CSV (Day 55) ----
const rssBefore = values.pid ? rssMb(values.pid) : null;
let peak = rssBefore;
const sampler = values.pid ? setInterval(() => { const v = rssMb(values.pid); if (v !== null && v > (peak ?? 0)) peak = v; }, 50) : null;
const csv = await request('/v1/reports/stock-movements.csv?from=2000-01-01&to=2100-01-01');
if (sampler) clearInterval(sampler);
const text = csv.body.toString('utf8');
const records = parseCsv(text.replace(/^﻿/, ''));

await check('CSV headers: text/csv, attachment, chunked, no Content-Length, no-store', () => {
  eq(csv.status, 200, 'status'); ok(/^text\/csv/.test(csv.headers['content-type']), 'content-type'); ok(/^attachment/.test(csv.headers['content-disposition']), 'disposition');
  eq(csv.headers['transfer-encoding'], 'chunked', 'transfer-encoding'); eq(csv.headers['content-length'], undefined, 'content-length'); ok(/no-store/.test(csv.headers['cache-control'] ?? ''), 'no-store');
});
await check('CSV body: UTF-8 BOM, header row, CRLF, equal field count in every record', () => {
  ok(csv.body[0] === 0xef && csv.body[1] === 0xbb && csv.body[2] === 0xbf, 'BOM');
  eq(records[0].join(','), 'id,sku,delta,reason,createdAt', 'header');
  ok(text.includes('\r\n') && !/[^\r]\n$/.test(text), 'CRLF');
  const bad = records.filter((r) => r.length !== records[0].length);
  eq(bad.length, 0, 'records with a different number of fields');
});
await check(`CSV has at least ${minRows} data rows and strictly increasing ids`, () => {
  const data = records.slice(1); ok(data.length >= minRows, `rows ${data.length}`);
  for (let i = 1; i < data.length; i++) ok(BigInt(data[i][0]) > BigInt(data[i - 1][0]), `id order at row ${i}`);
});
await check('the export streams: the first byte arrives well before the last (when the export is long enough)', () => {
  if (csv.ms < 400) return 'skip';
  ok(csv.firstByteMs < csv.ms * 0.5, `first byte at ${csv.firstByteMs.toFixed(0)} ms of ${csv.ms.toFixed(0)} ms`);
});
await check('constant memory: server RSS grew by less than 100 MB during the export', () => {
  if (rssBefore === null) return 'skip';
  ok(peak - rssBefore < 100, `grew ${(peak - rssBefore).toFixed(0)} MB (${rssBefore.toFixed(0)} -> ${peak.toFixed(0)})`);
});
await check('invalid range -> 422 JSON and no CSV', async () => { const r = await request('/v1/reports/stock-movements.csv?from=2027-01-01&to=2026-01-01'); eq(r.status, 422, 'status'); ok(/json/.test(r.headers['content-type']), 'json error'); });
await check('a client that disconnects early does not hurt the server', async () => {
  await request('/v1/reports/stock-movements.csv?from=2000-01-01&to=2100-01-01', { abortAfterBytes: 50_000 });
  eq((await request('/health/live')).status, 200, 'liveness after abort');
});

let failed = 0;
for (const [res, name] of results) { console.log(`${res === 'skip' ? 'SKIP' : res ? 'PASS' : 'FAIL'}  ${name}`); if (res === false) failed++; }
console.log(`${results.filter((r) => r[0] === true).length} passed, ${results.filter((r) => r[0] === 'skip').length} skipped, ${failed} failed`);
process.exit(failed ? 1 : 0);
```

**Run it** (a seeded database with at least 100,000 movements; the debug routes enabled):

```bash
npm run dev &                                              # note the server's pid, or use: pgrep -f "tsx.*server.ts"
node scripts/lab6-check.mjs --min-rows 100000 --pid <pid>  # all PASS; "SKIP" only for memory when `ps` is not available
```

**Other checks**

```bash
docker compose exec redis redis-cli zrevrange stockroom:v1:views:board 0 2 withscores            # top viewed products
docker compose exec redis redis-cli ttl stockroom:v1:product:1                                   # a positive number (the cache entry expires)
docker compose stop redis && curl -si localhost:3000/v1/products/1 | grep -i '^x-cache'          # X-Cache: BYPASS, still 200
docker compose start redis
node scripts/csv-check.mjs                                                                       # the CSV rules from Day 55
node scripts/rate-limit-check.mjs && node scripts/lock-demo.mjs                                  # Day 54 demos
node scripts/lab4-check.mjs && node --import tsx --test tests/contract/*.test.ts                 # Phase 2 regressions still pass
```

Commit: `git add . && git commit -m "day-056: lab 6 complete"`.

> While preparing the course I ran this checker against a small stand-in Express 5 server that implements the same routes and headers (12 checks passed, the memory check skipped because the stand-in has no `--pid`). I did not run it against a full Stockroom with Docker, Redis and PostgreSQL, so treat "all PASS" as what a correct implementation should print, not captured output.

## SQL interview drill (45 minutes if you do all ten)

Interviews ask these shapes again and again. The schema is Stockroom's (Day 36). The tasks below were run on PostgreSQL (through PGlite) against this small seed; the expected results are real. **Write your query first, then compare.**

```sql
-- users:   ana (customer), ben (customer), cy (customer, no orders), mia (manager)
-- products: BOLT 100, NUT 50, GEAR 900, CHAIN 400 (price_minor); on_hand 20, 5, 0, 7
-- orders (status, total_minor, created_at):
--   ana  paid 1100 2026-01-05 · ana cancelled 200 2026-01-20 · ana paid 800 2026-03-02
--   ben  paid  900 2026-03-15 · ben pending 150 2026-03-16
-- order_items: o1 = 2×BOLT + 1×GEAR · o2 = 4×NUT · o3 = 2×CHAIN · o4 = 1×BOLT + 1×GEAR · o5 = 3×NUT
-- stock_movements: per-product receipts, orders, a cancellation and adjustments (13 rows)
```

**Task 1. Top three products by revenue from paid orders** (revenue = quantity × the price at order time).

<details><summary>Solution</summary>

```sql
select p.sku, sum(oi.quantity * oi.unit_price_minor) as revenue_minor
from order_items oi
join orders o   on o.id = oi.order_id
join products p on p.id = oi.product_id
where o.status = 'paid'
group by p.id, p.sku
order by revenue_minor desc, p.sku
limit 3;
-- GEAR 1800 · CHAIN 800 · BOLT 300
```

Use the `unit_price_minor` snapshot, not `products.price_minor` (the price may have changed since). Group by the key (`p.id`) plus the selected columns; add a tie-breaker to `ORDER BY` so the output is deterministic.

</details>

**Task 2. Customers who never ordered.**

<details><summary>Solution</summary>

```sql
select u.email
from users u
where u.role = 'customer'
  and not exists (select 1 from orders o where o.customer_id = u.id);
-- cy@x.test
```

Equivalent: `left join … where o.id is null`. Avoid `NOT IN (subquery)` when the subquery column can be `NULL`; see task 10.

</details>

**Task 3. The latest order of each customer.**

<details><summary>Solution</summary>

```sql
-- PostgreSQL-specific, short:
select distinct on (o.customer_id) o.customer_id, o.id, o.status, o.created_at
from orders o
order by o.customer_id, o.created_at desc;

-- Portable, and extends to "top N per group":
select customer_id, id, status
from (
  select o.*, row_number() over (partition by customer_id order by created_at desc, id desc) as rn
  from orders o
) t
where rn = 1;
-- ana → order 3 (paid, 2026-03-02) · ben → order 5 (pending, 2026-03-16)
```

`DISTINCT ON` keeps the first row per key *in the `ORDER BY`*, so the key must lead the sort. The window form needs a tie-breaker in the order for determinism. The index `(customer_id, created_at desc)` serves both (Day 39).

</details>

**Task 4. A running stock balance per product from the ledger** (for products 1 and 2).

<details><summary>Solution</summary>

```sql
select product_id, created_at::date as day, delta,
       sum(delta) over (partition by product_id order by created_at, id) as balance
from stock_movements
where product_id in (1, 2)
order by product_id, created_at, id;
-- product 1: 25, 23, 22, 20      product 2: 10, 6, 10, 5
```

Add `id` to the window's `ORDER BY`: with the default frame (`RANGE`), rows with equal `created_at` are peers and would share one running value; the tie-breaker makes each row distinct.

</details>

**Task 5. Reconcile the counter with the ledger:** products where `on_hand` differs from the sum of the movements.

<details><summary>Solution</summary>

```sql
select p.sku, p.on_hand, coalesce(sum(m.delta), 0) as ledger
from products p
left join stock_movements m on m.product_id = p.id
group by p.id, p.sku, p.on_hand
having p.on_hand <> coalesce(sum(m.delta), 0);
-- CHAIN: on_hand 7, ledger 8
```

`LEFT JOIN` keeps products with no movements (their ledger is 0 through `coalesce`); an inner join would hide them. Conditions on the aggregate belong in `HAVING`, not `WHERE`.

</details>

**Task 6. Paid revenue per month, including months with no sales** (January to April 2026).

<details><summary>Solution</summary>

```sql
select to_char(m, 'YYYY-MM') as month, coalesce(sum(o.total_minor), 0) as paid_minor
from generate_series('2026-01-01'::date, '2026-04-01'::date, interval '1 month') m
left join orders o
  on o.status = 'paid' and o.created_at >= m and o.created_at < m + interval '1 month'
group by m
order by m;
-- 2026-01 1100 · 2026-02 0 · 2026-03 1700 · 2026-04 0
```

Generate the calendar and `LEFT JOIN` the facts to it; put the filter on the right-hand table in the `ON` clause (a `WHERE o.status = 'paid'` would turn the join into an inner join and drop the empty months). Half-open ranges (`>=` and `<`) avoid double counting boundaries.

</details>

**Task 7. Customers whose total paid spend is above the average customer's.**

<details><summary>Solution</summary>

```sql
with spend as (
  select customer_id, sum(total_minor) as total
  from orders where status = 'paid'
  group by customer_id
)
select u.email, s.total
from spend s
join users u on u.id = s.customer_id
where s.total > (select avg(total) from spend);
-- ana 1900 (ben 900; average 1400)
```

A CTE names the intermediate step; the average is over customers who spent something (decide and state whether customers with zero spend belong in the average: that is a business question, and the answer changes the number).

</details>

**Task 8. Find orders whose items do not add up to `total_minor`.**

<details><summary>Solution</summary>

```sql
select o.id, o.total_minor, coalesce(sum(oi.quantity * oi.unit_price_minor), 0) as items_minor
from orders o
left join order_items oi on oi.order_id = o.id
group by o.id, o.total_minor
having o.total_minor <> coalesce(sum(oi.quantity * oi.unit_price_minor), 0);
-- order 4: total 900, items 1000
```

A reconciliation query like the ones in `db/checks.sql` (Day 42): it should return zero rows in a healthy database, and it is the first thing to run after a bug in order placement.

</details>

**Task 9. For each customer, the number of paid, pending and cancelled orders, in one row each.**

<details><summary>Solution</summary>

```sql
select u.email,
       count(*) filter (where o.status = 'paid')      as paid,
       count(*) filter (where o.status = 'pending')   as pending,
       count(*) filter (where o.status = 'cancelled') as cancelled
from users u
left join orders o on o.customer_id = u.id
where u.role = 'customer'
group by u.id, u.email
order by u.email;
-- ana 2/0/1 · ben 1/1/0 · cy 0/0/0
```

Conditional aggregation (`FILTER`, or `sum(case when … then 1 else 0 end)`) pivots in one pass instead of three subqueries. Note that `count(*)` on a customer with no orders would be 1 (the null-extended row) without the `FILTER`; `count(o.id)` would also give 0.

</details>

**Task 10. What does this return, and why? Then fix it.**

```sql
select count(*) from users u
where u.id not in (select o.customer_id from orders o union all select null);
```

<details><summary>Solution</summary>

It returns **0**. `x NOT IN (…, NULL)` is `NULL` (unknown) for every `x` not equal to a listed value, because `x <> NULL` is unknown, and `WHERE` keeps only `true`. One `NULL` in the subquery silently empties the result. (In Stockroom `orders.customer_id` is `NOT NULL`, so the trap needs a nullable column to bite, which is how it appears in real schemas months later.)

```sql
select count(*) from users u
where not exists (select 1 from orders o where o.customer_id = u.id);
-- 2 (cy and mia: users without orders, whatever their role)
```

`NOT EXISTS` ignores nulls and is the safe anti-join.

</details>

**Bonus drill (no solution here; discuss out loud).** (a) `WHERE date(created_at) = '2026-03-02'` is slow on 5 million rows even with an index on `created_at`: why, and what is the rewrite? (Day 39: a function on the column defeats the index; use a half-open range.) (b) Why is `SELECT count(*) FROM orders` slow on a big table in PostgreSQL, and what are the alternatives? (MVCC means each row's visibility must be checked; use an estimate, a counter table or an index-only scan with a fresh visibility map.) (c) Write the query for "the second most expensive product" and say what `rank()` versus `dense_rank()` versus `row_number()` return on ties.

## Mock interview: mid-level, Phase 2 data (about 30 minutes)

Rules: no notes, speak, 30–90 seconds per answer, the interviewer interrupts with the follow-up. Score each 0–2. **28 or more of 40 is a pass.**

1. [J] ACID: what does each letter mean, and where in PostgreSQL does it come from?
2. [M] Explain MVCC and what it means that readers do not block writers.
3. [M] What are the isolation levels in PostgreSQL? Give an anomaly each prevents. Which is the default?
4. [M] Two requests decrement stock at the same time. Show three ways to make it safe and compare them.
5. [M] What is a deadlock, how does PostgreSQL react, and how do you prevent them in an order service?
6. [M] How do you decide which indexes to create? How do you check that a query uses one?
7. [M] An endpoint got slow after a data load. Walk through your investigation with `EXPLAIN (ANALYZE, BUFFERS)`.
8. [M] What is SQL injection and which defense is *not* parameterization (and when do you need it)?
9. [M] How do you size a connection pool, and what happens when it is exhausted?
10. [M] Describe how you would change a column name or type on a live table with zero downtime.
11. [M] What problems does an ORM solve and which does it create? What is the N+1 problem?
12. [M] What does the repository pattern buy you, and what are its costs?
13. [M] Explain cache-aside. What can go wrong with invalidation?
14. [M] A hot cache key expires and the database melts. What happened and how do you prevent it?
15. [M] How do `ETag` and `If-None-Match` work, and what does a `304` save?
16. [M] How would you implement rate limiting across several instances? What are the failure modes of your design?
17. [S] Design the data layer for an inventory system that must never oversell and must show an audit trail.
18. [S] Code reading: what is wrong with this order-placement code?

```ts
async function placeOrder(userId: string, items: { productId: number; qty: number }[]) {
  const order = await prisma.order.create({ data: { customerId: userId, status: 'pending', totalMinor: 0 } });
  let total = 0;
  for (const item of items) {
    const product = await prisma.product.findUnique({ where: { id: item.productId } });
    if (!product || product.onHand < item.qty) throw new Error('out of stock');
    await prisma.product.update({ where: { id: item.productId }, data: { onHand: product.onHand - item.qty } });
    await prisma.orderItem.create({ data: { orderId: order.id, productId: item.productId, quantity: item.qty, unitPriceMinor: product.priceMinor } });
    total += product.priceMinor * item.qty;
  }
  await prisma.order.update({ where: { id: order.id }, data: { totalMinor: total } });
  await redis.del(`stockroom:v1:product:${items[0].productId}`);
  return order;
}
```

19. [S] Scenario: "After enabling Redis caching, customers sometimes see old prices for up to an hour, and sometimes a product that was deleted still shows up. Investigate and fix."
20. [S] Scenario: "The nightly CSV export now takes 40 minutes, uses 3 GB of memory and sometimes the API pods are killed by the orchestrator. How do you fix it, and what do you change in the design?"

<details>
<summary>Model answers</summary>

1. **Atomicity**: all statements of a transaction apply or none (write-ahead log and rollback). **Consistency**: the transaction moves the database from one valid state to another; constraints (`NOT NULL`, `CHECK`, `UNIQUE`, foreign keys) are checked, and application invariants are your job. **Isolation**: concurrent transactions do not see each other's intermediate states, to the degree of the isolation level (MVCC plus locks). **Durability**: committed data survives a crash (WAL flushed to disk before the commit is acknowledged, subject to `synchronous_commit`).
2. Each write creates a new row version; each transaction reads the versions visible to its snapshot, so reads need no locks and do not wait for writers, and writers do not wait for readers. Writers still conflict with writers on the same row. The price is dead row versions that `VACUUM` must clean up, and long-running transactions that hold back that cleanup.
3. `READ COMMITTED` (default): each statement sees data committed before it starts (prevents dirty reads; allows non-repeatable reads, lost updates through read-modify-write). `REPEATABLE READ`: one snapshot per transaction (prevents non-repeatable and phantom reads in PostgreSQL; a conflicting concurrent update fails with a serialization error that you retry). `SERIALIZABLE`: behaves as if transactions ran one after another (detects write skew; any transaction may fail and must be retried). `READ UNCOMMITTED` behaves as `READ COMMITTED` in PostgreSQL.
4. (a) **Atomic conditional update**: `UPDATE products SET on_hand = on_hand - $q WHERE id = $id AND on_hand >= $q` and check the affected row count; one statement, the row lock is taken and released inside it, best throughput. (b) **Pessimistic lock**: `SELECT … FOR UPDATE`, check in the application, then update; simple to read, holds the lock for the transaction, needs consistent lock ordering across rows. (c) **Optimistic version check**: update `WHERE version = $v` and retry on zero rows; no locks held, but under a hot row most attempts fail and retry. Choose (a) for counters and stock, (b) when the decision needs several reads, (c) when conflicts are rare. Back all of them with a `CHECK (on_hand >= 0)`.
5. Two transactions each hold a lock the other needs. PostgreSQL detects the cycle after `deadlock_timeout` (1 s by default), aborts one transaction with error `40P01`, and the other proceeds. Prevent by acquiring locks in a **consistent order** (sort product ids before updating), keeping transactions short, avoiding user interaction or network calls inside them, and retrying on `40P01`/`40001`.
6. From the queries: columns in `WHERE`, `JOIN`, `ORDER BY` of the frequent and slow ones, with equality columns first and range/sort columns after, partial indexes for hot subsets, unique indexes for constraints. Check with `EXPLAIN (ANALYZE, BUFFERS)`: look for `Index Scan`/`Index Only Scan` versus `Seq Scan`, estimated versus actual rows, `Rows Removed by Filter`, buffer counts. Every index slows writes and takes space, so drop unused ones (`pg_stat_user_indexes`).
7. Run `EXPLAIN (ANALYZE, BUFFERS)` on the real query with real parameters. Compare estimated and actual rows (stale statistics: `ANALYZE`), look for sequential scans, sorts spilling to disk, nested loops with large outer sets, filters removing most rows, and missing or unusable indexes (functions on columns, type mismatches, leading wildcard `LIKE`). After a data load: run `ANALYZE`, check bloat and autovacuum, and check whether a different plan shape appeared.
8. Attacker-controlled text interpreted as SQL syntax. Parameterized queries keep values out of the SQL text. Parameters cannot supply **identifiers** (table, column, sort direction) or SQL fragments, so for dynamic sorting or filtering use an **allowlist** that maps the input to a fixed fragment. Also: least-privilege database roles, no string concatenation, and never trust cursors or sort keys.
9. Start from what the database can do (cores, `max_connections`, memory per connection) shared among all instances: total pool sizes across instances stay under the server's limit with headroom; a small pool (tens) is usually faster than a large one. Size by measured concurrency and query time (Little's law). When exhausted, callers queue until a connection timeout, latency rises and requests fail with timeouts; causes are leaks (not releasing), long transactions, slow queries or too many instances. Add timeouts, metrics (waiting count), and fix the cause rather than raising the limit.
10. Expand and contract: (1) add the new column (nullable) in a migration; (2) deploy code that writes both and reads the old or new; (3) backfill in batches; (4) switch reads to the new column; (5) stop writing the old one; (6) drop it in a later migration. Never rename in one step while old code is running. Use `CREATE INDEX CONCURRENTLY` and `NOT VALID` constraints plus `VALIDATE CONSTRAINT` to avoid long locks.
11. It maps rows to objects, gives typed queries, migrations and relations, and prevents some injection. Costs: hidden queries (N+1), leaky abstractions, awkward complex SQL and bulk operations, a lowest-common-denominator feature set and a large dependency. N+1: one query for the list and one more per item for its relation; fix by eager loading (`include`/join), batching (`IN`), or a dataloader, and detect it with a query log in tests.
12. It puts persistence behind an interface so services depend on the domain's needs, not the ORM; it enables in-memory test doubles and swapping implementations, and centralizes query logic. Costs: extra code and indirection, leaks when the interface mirrors the ORM, and the temptation to make generic repositories that hide the efficient queries. Contract tests ensure all implementations behave the same.
13. Read: cache, on a miss load from the database and store with a TTL. Write: update the database, then delete the cache key. Problems: a slow reader writing an old value after the invalidation (stale entry), the delete failing (stale until TTL), stampedes on hot keys, caching `null` or errors, and updating instead of deleting (races). Defenses: TTLs as a backstop, versioned values, single-flight, negative caching with a short TTL, and monitoring the hit ratio.
14. Many requests miss simultaneously and all run the expensive query (a stampede or thundering herd). Prevent with single-flight per key (and a distributed `SET NX` lock across instances), TTL jitter, refresh-ahead or serve-stale-while-revalidate, and by protecting the database with limits.
15. The server sends `ETag: "v7"`; the client later sends `If-None-Match: "v7"`; if it still matches, the server answers `304` with no body. It saves bandwidth and parse time; to save server work too, compute the ETag from a cheap version (a column or cache entry) and check it before loading the full resource.
16. A shared counter in Redis per client and window, incremented atomically with a Lua script (`INCR` plus `PEXPIRE`), returning `429` with `Retry-After` above the limit. Failure modes: Redis down (decide fail-open versus fail-closed per limiter), window-boundary bursts of up to 2× (use a sliding window or token bucket if it matters), keys derived from spoofable headers (`X-Forwarded-For` without `trust proxy`), unbounded key growth (always set a TTL), and hot keys.
17. A ledger table (`stock_movements`, append-only, signed deltas) as the source of truth with a denormalized `on_hand` counter in the same transaction; `CHECK (on_hand >= 0)`; orders place stock with an atomic conditional update with sorted ids and an idempotency key (unique index); `unit_price_minor` snapshots; a periodic reconciliation query between counter and ledger; foreign keys with `RESTRICT`; indexes for the access paths; an audit of who and why; and a concurrency test that fires many parallel orders against little stock.
18. (a) **No transaction**: a failure midway leaves an order with partial items and decremented stock; wrap everything in one `$transaction`. (b) **Read-then-write with an absolute value** (`onHand - qty` computed in the application): lost updates and overselling under concurrency; use a conditional atomic update (`updateMany` with `onHand >= qty`, `decrement`) and check the count. (c) **No lock ordering**: two orders with the same products in different orders can deadlock; sort by product id. (d) **N+1 queries** in the loop (one `findUnique` per item): load the products in one query. (e) **No ledger row** (`stock_movements`) so the counter and the history diverge. (f) The cache is invalidated for **only the first product**, and **outside** the transaction (and before commit would be wrong too); invalidate every changed product after commit. (g) `total` computed in floating-point-safe integers is fine, but no validation of `qty` (zero, negative, non-integer) or duplicate product ids; (h) a generic `Error` instead of a domain error mapped to `409`; (i) no idempotency key, so a retry creates a second order.
19. Two causes. **Stale prices up to an hour**: a long TTL and no invalidation (or invalidation on a different key or after a failed write); fix by deleting the key on every write path (including admin tools and imports that bypass the service), shorter TTLs, versioned keys, or `ETag` revalidation, and by logging the hit/miss and age. **Deleted products still visible**: the delete path does not invalidate, or a slow reader re-populated the key after the delete, or a list cache holds the old collection; fix by invalidating the item and the list keys after commit, a version check on write, and short negative-caching of "not found". Add a regression test for each write path and expose `X-Cache` and age during investigation.
20. Diagnose first (`EXPLAIN`, memory profile, which step is slow). The likely causes: `findMany` of everything plus string building, offset pagination, per-row queries (N+1), a request-bound export holding a connection. Fix: stream with a keyset loop and `pipeline` for constant memory, add the right index, make the query set-based (joins) and not per row, set a row/time limit, and move the heavy export to a background job writing to object storage with a signed download link, run against a read replica, resumable by key, with the API pods protected by memory limits and concurrency caps.

</details>

## Self-assessment

- [ ] I can explain cache-aside, its races and the stampede defenses, and show them in my code.
- [ ] I can explain freshness versus validation and demonstrate `304` with `curl`.
- [ ] I can explain why a Redis lock is not a correctness guarantee and what fencing adds.
- [ ] I can stream an export in constant memory and say what happens when it fails halfway.
- [ ] `node scripts/lab6-check.mjs` passes (memory check included, or SKIP with a reason I understand).
- [ ] I solved at least 7 of the 10 SQL tasks before reading the solutions.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] I scored 28 or more of 40 in the mock interview.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Phase 2 overview](../README.md), then [Day 57: password storage](../../phase-3-auth-security/week-09/day-057-password-storage.md).
