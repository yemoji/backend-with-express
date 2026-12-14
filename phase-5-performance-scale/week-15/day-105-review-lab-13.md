# Day 105: Review and Lab 13 (Week 15)

**Day 105 · Phase 5: Performance and scale · Week 15 · Level: Senior**

Today you consolidate Days 99–104 and finish **Lab 13**: Stockroom gets a new route with a **bottleneck you have not seen**, and you find it the way this week taught: load-test it, read the resource that saturates, form one hypothesis, fix it, and measure again. Then you check that the service protects itself when the load is more than any fix can absorb. A checker audits the result from the outside, and you write the report that a senior engineer would hand to their team.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–55 | Lab 13: measure, diagnose, fix, protect, run the checker, write the report |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- take a route that does not scale, find **which shared resource** saturates (a pool, a downstream, the event loop) from measurements alone, and explain the number you measured with Little's law;
- fix it and prove the fix with the same measurements before and after, then show that the service **refuses** excess load quickly instead of queueing it;
- explain Week 15 as one story: what changes when one instance becomes several, what every shared layer (database, Redis, cache, balancer) does under load, and how a service stays useful when it is overloaded.

## Explain these out loud (60–90 seconds each)

1. What "stateless" means, the hidden state that breaks with a second instance, and how you choose between round robin, least connections and hashing (Day 99).
2. A connection pool as a queue: Little's law, the four causes of exhaustion, the connection arithmetic across instances, and what PgBouncer's transaction mode gives and breaks (Day 100).
3. Fixed window, sliding log, sliding counter, token bucket and GCRA: what each allows on the same traffic, and why the Redis version is a Lua script (Day 101).
4. The cache layers between a client and the database, the worst-case staleness as a sum, `s-maxage` / `stale-while-revalidate` / `stale-if-error`, request collapsing, and invalidation by naming and by tag (Day 102).
5. Where one Express request's CPU goes, why route count matters in Express and not in Fastify, what `res.json` does, and when a framework change is worth it (Day 103).
6. Congestion collapse and goodput, the shedding signals (concurrency, queue time, event-loop lag), `503` + `Retry-After`, and deadline propagation (Day 104).
7. A five-minute story: "traffic doubled and the service fell over". Start from the symptom, end with the protections and the alert you would add.

## Quiz (15 questions)

**1. [J]** What does "stateless" mean for an API instance, and name three kinds of state that silently break when you run two instances.

<details><summary>Answer</summary>

Any instance can serve any request because the instance keeps nothing between requests that only it knows; everything comes with the request (a token, a session id) or lives in a shared store. Hidden state: sessions or carts in memory, in-memory rate-limit counters, in-process caches that cannot be invalidated across instances, uploads written to local disk, schedulers running inside the API, SSE/WebSocket subscriber lists, in-memory locks or idempotency tables. The test is two instances behind a balancer with alternating requests (Day 99).

</details>

**2. [J]** A limiter allows 100 requests per minute with a fixed-window counter. How many requests can a client make in one second, and how do the other algorithms avoid it?

<details><summary>Answer</summary>

Up to 200: 100 in the last second of one window and 100 in the first second of the next, because the counter resets at the boundary. A sliding log counts the exact requests of the last 60 s; a sliding window counter weights the previous window's count by how much of it still overlaps; a token bucket refills continuously and caps the burst at its capacity (Day 101).

</details>

**3. [J]** What is the difference between `Cache-Control: max-age=60` and `s-maxage=60`, and what do you send for a per-user response?

<details><summary>Answer</summary>

`max-age` applies to every cache including the browser's; `s-maxage` applies only to shared caches (CDN, reverse proxy) and overrides `max-age` there. A per-user response gets `private` (only the user's own browser may store it), never `public`, or a shared cache can hand one user's data to another (Day 102).

</details>

**4. [M]** Three instances behind a balancer; 10 % of requests take 150 ms and the rest 2 ms. Round robin or least connections, and why?

<details><summary>Answer</summary>

Least connections. Round robin sends the next request to an instance regardless of whether it is stuck with slow requests, so slow work piles up unevenly; least connections steers new requests to the instance with the fewest in flight, which adapts to variable cost. Measured on Day 99: 101–112 req/s per backend with round robin, 145–157 with least connections, out of a ceiling of about 154. It misleads when idle keep-alive connections count as load or the signal is stale.

</details>

**5. [M]** A pool of 10 connections; each request holds one for 200 ms. What is the maximum throughput, and what is the first fix to try?

<details><summary>Answer</summary>

`10 / 0.2 s = 50` requests per second, whatever the database could do (Little's law: in use = rate × hold time). The first fix is to **shorten the hold time**: do not hold a connection across slow non-database work (an HTTP call, a file upload, a long computation); release it, do the slow work, acquire again if needed. A bigger pool comes after, and only within the database's own capacity (Day 100). Day 100 measured 47 req/s holding across a 200 ms call and 176 after releasing first.

</details>

**6. [M]** You put PgBouncer in transaction mode in front of PostgreSQL. Name four things that break.

<details><summary>Answer</summary>

Anything that relies on keeping the same server connection between transactions: session `SET` (use `SET LOCAL`), session-level advisory locks, `LISTEN`/`NOTIFY`, temporary tables kept across transactions, and protocol-level prepared statements on versions that do not track them (Prisma: `pgbouncer=true`). Migrations should use a direct connection. And it does not help long transactions, which hold a server connection for their whole duration (Day 100).

</details>

**7. [M]** After adding a read replica, a user saves their profile and the next page shows the old name. Why, and what are two fixes?

<details><summary>Answer</summary>

Replication is asynchronous: the read went to a replica that had not yet replayed the write (read-your-writes violated). Fixes: read from the primary for that user for a short time after a write (a cookie or a timestamp), pin a user to one replica and wait for it to catch up to the write's LSN, or always read from the primary for data the user just changed or for reads that decide a write (Day 100).

</details>

**8. [M]** Why does a distributed rate limiter run as a Lua script in Redis instead of `GET`, decide in Node, then `SET`?

<details><summary>Answer</summary>

Because read-decide-write from several instances is a race: two requests read the same count, both decide "allowed", both write, and the limit is exceeded. A Lua script runs atomically on the Redis server, so the read, the decision and the write are one step. The script must declare its keys (`KEYS[]`) so it works with Redis Cluster's slot rules, and should take the time in a consistent way (Day 101).

</details>

**9. [M]** A list endpoint has `s-maxage=2`. Adding `stale-while-revalidate=10` kept the origin hits the same but cut the p99 from 123 to 39 ms. Explain.

<details><summary>Answer</summary>

With plain `s-maxage`, at each expiry the requests that arrive while the cache refills wait for the origin; that wait is the p99. With `stale-while-revalidate`, the cache answers those requests immediately from the slightly stale copy and refreshes it in the background with one request, so the refill leaves the users' latency. The price is bounded extra staleness: the request that triggers the refresh still gets the old copy (Day 102).

</details>

**10. [M]** An Express service has six global middleware and 600 routes in one flat router. Where does its per-request CPU go, and what are the cheap fixes?

<details><summary>Answer</summary>

Into the router walk (every layer before the match is tested, about 75 ns or more per route measured on Day 103; 1,000 flat routes added about 230 µs) and into what middleware does (logging was the most expensive, about 24 µs per request; helmet 15 µs; a no-op middleware only 0.2 µs). Cheap fixes: one router per module mounted by prefix (1,000 routes in ten prefixed routers cost almost nothing), body and cookie parsers only on the routers that need them, cheaper logging, ETag off where you set your own, read `req.query` once.

</details>

**11. [M]** At 2× capacity, adding "cancel the queued request when its client disconnects" removed all wasted work but goodput stayed at 6 % of capacity. Why?

<details><summary>Answer</summary>

The queue was still unbounded and FIFO. Under sustained overload the wait converges to the client's timeout: every request reaches the front just as its client gives up, and is cancelled. Cancellation saves resources but serves nobody. Only refusing the excess early (a concurrency limit or a queue-time limit, then `503`) keeps the wait for admitted requests below the timeout; that took goodput from 11 to 95 per second (Day 104).

</details>

**12. [M]** A CPU-heavy service is overloaded but its concurrency-based shedder never fires. Why, and what signal do you use?

<details><summary>Answer</summary>

Synchronous work runs one request at a time, so the in-flight count inside the app stays at about 1; the backlog builds in socket buffers and the kernel's listen queue, where the app cannot count it (on Day 104 the OS started refusing connections). Use event-loop lag (a drifting timer or `monitorEventLoopDelay`) or event-loop utilisation: on Day 104 a 50 ms lag threshold served 97 req/s with a p99 of 91 ms instead of 75 req/s with timeouts.

</details>

**13. [S]** You go from 2 to 20 API instances in one change. What breaks, in order, and what do you check before the change?

<details><summary>Answer</summary>

Hidden state first (sessions, in-memory limits and caches, local files, in-process schedulers, SSE subscribers): find it with the two-instance test. Then connections: 20 × pool size (plus the workers) against `max_connections` (default 100), so plan per-instance pools or a pooler. Then the start: 20 instances warming caches and running start-up work at once (stagger, make migrations a separate step). Then the distribution (balancer algorithm, keep-alive pinning, health checks) and the shared dependencies (Redis, rate limits of third parties). Check per-instance capacity under the latency target, the connection budget, and that dashboards show per-instance metrics (Days 99–100).

</details>

**14. [S]** A request goes client → gateway → orders service → pricing service → PostgreSQL. Design its timeouts and retries.

<details><summary>Answer</summary>

One budget from the client (say 2 s), nested so each inner layer gives up first: gateway 1.9 s, orders' request budget from the propagated remaining time minus a margin, the pricing call `min(own limit, remaining − margin)` passed as a header and an `AbortSignal`, and `SET LOCAL statement_timeout` from the remaining time in the database. Cancel on client disconnect. Retries at exactly one layer (usually the caller closest to the failure that knows the operation is idempotent), with exponential backoff, jitter, `Retry-After` honoured, idempotency keys for writes and a retry budget. Map errors: an expired own budget is `503 REQUEST_TIMEOUT`, a dependency that ran out of time is `504`, a garbage answer is `502`; check `r.ok` on every `fetch` (Day 104).

</details>

**15. [S]** A dependency's latency goes from 50 ms to 2 s for ten minutes. Describe what happens to an Express service with no protections, then with this week's.

<details><summary>Answer</summary>

Without: requests hold their slots (pool connections, sockets) 40× longer, so by Little's law in-flight requests grow 40×; pools exhaust, queues grow without bound, clients time out and retry, the service completes work for clients who left, memory and event-loop lag climb, and other routes that share the pool fail too. With: the dependency call has a short timeout inside the request budget (fail in ~300 ms, not 2 s), a circuit breaker stops calling it after a burst of failures (Day 125), no connection is held across the call (only the dependency's own routes degrade), the shedder refuses the excess with `503` + jittered `Retry-After`, cached responses are served stale on error (`stale-if-error`), probes stay green so instances are not restarted, and an alert fires on the dependency's error rate and the shed rate. Goodput on unaffected routes stays near normal.

</details>

## Lab 13: find the bottleneck, then protect the service

Reference: [lab/checkpoints.md, W15](../../lab/checkpoints.md#w15--day-105-lab-13-load-test-and-bottleneck-report).

**State.**

- Two api instances behind nginx (Day 99), `X-Instance` on `X-Debug: 1` when `DEBUG_HEADERS=true`; PgBouncer optional (Day 100); the Redis limiters (Day 101); the cache policy (Day 102); the shedder and the propagated deadline (Day 104).
- `src/lab13/planted.ts` (below) mounted at `/_lab13` only when `LAB13=1` and not in production.
- `scripts/lab13-check.mjs` (below) passes against your fixed version, with and without `--lb`.
- `docs/perf/report.md`: the bottleneck, the evidence, the change, the before and after numbers.

**1. Plant the route.** Save this as `src/lab13/planted.ts` and mount it in `src/app.ts` **after** the shedder and the deadline middleware: `if (config.LAB13 && config.NODE_ENV !== 'production') app.use('/_lab13', lab13);` (add `LAB13` to the config schema as a boolean, default `false`). The "database" and the "pricing service" are simulated inside the file so that every machine sees the same shape without seeding data. **Do not read the handler for the answer**: the exercise is to find the problem from measurements. You may read the contract at the top and the `/_pool` endpoint.

```ts
// src/lab13/planted.ts: Lab 13. Mounted at /_lab13 only when LAB13=1 and never in production.
// Self-contained on purpose: the "database" is a pool of 10 connections and a 5 ms query, the "pricing service"
// is a 40 ms call, so every machine sees the same shape without a real database or a second service.
//
// Contract (the checker verifies it):
//   GET /_lab13/quote?sku=SKU-000123  ->  200 { sku, onHand, priceMinor }
//       n = the number in the sku (1..100000); onHand = (n * 37) % 500; priceMinor = ((n * 13) % 997) * 100 + 99
//       400 { error: { code: 'VALIDATION_ERROR' } } for a bad sku
//       503 / 504 with the standard error body are allowed when the service protects itself
//   GET /_lab13/_pool   ->  200 { size, idle, waiting, maxWaiting, acquired, holdMsAvg, queryMsAvg }
import { Router } from 'express';
import { setTimeout as sleep } from 'node:timers/promises';

// ---- the "database": a pool of 10 connections --------------------------------------------------------------
class Pool {
  private free: number;
  private readonly queue: Array<() => void> = [];
  readonly stats = { acquired: 0, released: 0, maxWaiting: 0, holdMsTotal: 0, queryMsTotal: 0, queries: 0 };
  readonly size: number;
  constructor(size: number) { this.size = size; this.free = size; }
  get idle(): number { return this.free; }
  get waiting(): number { return this.queue.length; }
  async acquire(): Promise<() => void> {
    if (this.free > 0) this.free--;
    else {
      await new Promise<void>((resolve) => { this.queue.push(resolve); this.stats.maxWaiting = Math.max(this.stats.maxWaiting, this.queue.length); });
    }
    this.stats.acquired++;
    const since = performance.now();
    let done = false;
    return () => {
      if (done) return;
      done = true;
      this.stats.holdMsTotal += performance.now() - since;
      this.stats.released++;
      const next = this.queue.shift();
      if (next) next(); else this.free++;
    };
  }
}
const db = new Pool(10);

async function queryProduct(n: number): Promise<{ onHand: number }> {
  const t0 = performance.now();
  await sleep(5);
  db.stats.queryMsTotal += performance.now() - t0;
  db.stats.queries++;
  return { onHand: (n * 37) % 500 };
}

// ---- the "pricing service": usually 40 ms, one call in 50 takes 2 s -----------------------------------------
let pricingCalls = 0;
async function fetchPrice(n: number): Promise<{ priceMinor: number }> {
  const slow = ++pricingCalls % 50 === 0;
  await sleep(slow ? 2000 : 40);
  return { priceMinor: ((n * 13) % 997) * 100 + 99 };
}

// ---- routes ------------------------------------------------------------------------------------------------
export const lab13 = Router();

lab13.get('/quote', async (req, res) => {
  const m = /^SKU-(\d{6})$/.exec(String(req.query.sku ?? ''));
  const n = m ? Number(m[1]) : 0;
  if (n < 1 || n > 100_000) {
    res.status(400).json({ error: { code: 'VALIDATION_ERROR', message: 'sku must look like SKU-000123', details: null } });
    return;
  }
  const release = await db.acquire();
  try {
    const product = await queryProduct(n);
    const price = await fetchPrice(n);
    res.json({ sku: m![0], onHand: product.onHand, priceMinor: price.priceMinor });
  } finally {
    release();
  }
});

lab13.get('/_pool', (_req, res) => {
  const s = db.stats;
  res.json({
    size: db.size, idle: db.idle, waiting: db.waiting, maxWaiting: s.maxWaiting, acquired: s.acquired,
    holdMsAvg: s.released ? Math.round((s.holdMsTotal / s.released) * 10) / 10 : null,
    queryMsAvg: s.queries ? Math.round((s.queryMsTotal / s.queries) * 10) / 10 : null,
  });
});
```

**2. Measure before you look.** On one instance (`LAB13=1 SHED_MAX_INFLIGHT=50 DEBUG_HEADERS=true`), with the commands written into `docs/perf/report.md`:

- Throughput at 10, 20, 40 and 80 connections (`npx autocannon -c N -d 10 "localhost:3000/_lab13/quote?sku=SKU-000123"`, Day 92). Where is the knee? Does throughput stop growing at some connection count?
- Latency under **light** open-loop load (20 per second for 30 s, the generator from Day 104): p50, p99 and the slowest request.
- `GET /_lab13/_pool` before and after each run: `waiting`, `maxWaiting`, `holdMsAvg`, `queryMsAvg`.
- Event-loop lag during the 80-connection run (your Day 93 `/_debug/loop`): is the process busy, or waiting?

**3. Diagnose with one hypothesis.** Write two sentences: which resource saturates, and the arithmetic that predicts the throughput you measured (Little's law: pool size ÷ hold time). Then a third: why some requests at light load take far longer than the rest. Only then read the handler and check.

**4. Fix one thing at a time, and re-measure after each.** Same commands, same machine. Keep the contract. There are two independent defects; fixing one changes a different set of numbers than fixing the other. Also bound the wait for a connection (Day 100's `connectionTimeoutMillis` idea) and turn an exhausted wait into a fast `503 OVERLOADED` with `Retry-After`.

**5. Protect the service.** With the fix in place, the shedder and the deadline from Day 104 must make a burst harmless: run the checker's section 4 and look at the per-burst tallies (`--verbose`). Then start two instances behind nginx (`docker compose up -d --scale api=2`, Day 99) and run the full check with `--lb`.

**6. Run the checker.**

**`scripts/lab13-check.mjs`**

```js
#!/usr/bin/env node
// scripts/lab13-check.mjs: Lab 13 checker (find the bottleneck, fix it, protect the service).
//
//   node scripts/lab13-check.mjs --url http://localhost:3000 [--lb http://localhost:8080] [--docs docs/perf] [--verbose]
//
// The API must run with LAB13=1 (so /_lab13 is mounted), the Day 104 shedder and deadline middleware, and
// SHED_MAX_INFLIGHT=50, so that a burst of 400 requests is an overload on any machine.
// It audits from the outside: the contract, latency under light load, the pool's hold time under load, a burst of
// 400 simultaneous requests (with a bystander probe), the request budget header, optionally the load balancer,
// and the write-up. Exit code 0 only when nothing failed (skips are reported).
import fs from 'node:fs';
import http from 'node:http';
import { setTimeout as sleep } from 'node:timers/promises';

const args = Object.fromEntries(process.argv.slice(2).reduce((acc, a, i, all) => (a.startsWith('--') ? [...acc, [a.slice(2), all[i + 1]?.startsWith('--') || all[i + 1] === undefined ? 'true' : all[i + 1]]] : acc), []));
const BASE = new URL((args.url ?? 'http://localhost:3000').replace(/\/$/, ''));

let passed = 0, failed = 0, skipped = 0;
const ok = (n, detail) => { passed++; console.log(`  PASS  ${n}${detail && args.verbose ? `   [${detail}]` : ''}`); };
const bad = (n, why) => { failed++; console.log(`  FAIL  ${n}\n        ${why}`); };
const skip = (n, why) => { skipped++; console.log(`  SKIP  ${n}: ${why}`); };
const check = (n, cond, why, detail) => (cond ? ok(n, detail) : bad(n, why));
const section = (t) => console.log(`\n${t}`);
const pct = (xs, p) => { const s = [...xs].sort((a, b) => a - b); return s.length ? s[Math.min(s.length - 1, Math.ceil((p / 100) * s.length) - 1)] : NaN; };

// one request (on its own connection unless an agent is given); resolves with status, headers, parsed body (or null),
// elapsed ms, or a timeout. The timeout is wall-clock from the start, like a user's patience.
function request(path, { base = BASE, headers = {}, timeoutMs = 3000, agent = false } = {}) {
  return new Promise((resolve) => {
    const t0 = performance.now();
    const timer = setTimeout(() => { req.destroy(); resolve({ status: 0, timeout: true, headers: {}, json: null, ms: performance.now() - t0 }); }, timeoutMs);
    const req = http.get({ host: base.hostname, port: base.port || 80, path, headers, agent }, (res) => {
      let body = '';
      res.setEncoding('utf8');
      res.on('data', (c) => { body += c; });
      res.on('end', () => {
        clearTimeout(timer);
        let json = null; try { json = JSON.parse(body); } catch { /* not JSON */ }
        resolve({ status: res.statusCode, headers: res.headers, json, ms: performance.now() - t0 });
      });
    });
    req.on('error', (e) => { clearTimeout(timer); resolve({ status: 0, error: e.code ?? e.message, headers: {}, json: null, ms: performance.now() - t0 }); });
  });
}

const sku = (n) => `SKU-${String(n).padStart(6, '0')}`;
const expected = (n) => ({ sku: sku(n), onHand: (n * 37) % 500, priceMinor: ((n * 13) % 997) * 100 + 99 });
const isErrorBody = (j, codes) => Boolean(j?.error && typeof j.error.code === 'string' && (!codes || codes.includes(j.error.code)));
const pool = async () => (await request('/_lab13/_pool')).json;

// 0. preflight -----------------------------------------------------------------------------------------------
section('0. Preflight');
const p0 = await pool();
if (!p0 || typeof p0.size !== 'number') { console.log(`  FAIL  GET ${BASE.origin}/_lab13/_pool did not answer: start the API with LAB13=1 and mount the lab13 router at /_lab13`); process.exit(1); }
const live = await request('/health/live');
check('GET /health/live answers 200', live.status === 200, `got ${live.status || live.error}`);

// 1. contract ------------------------------------------------------------------------------------------------
section('1. Contract of GET /_lab13/quote');
let right = 0, allowedErrors = 0, wrong = [];
for (let i = 0; i < 20; i++) {
  const n = 1 + ((i * 7919) % 100_000);
  const r = await request(`/_lab13/quote?sku=${sku(n)}`);
  const e = expected(n);
  if (r.status === 200 && r.json && r.json.sku === e.sku && r.json.onHand === e.onHand && r.json.priceMinor === e.priceMinor) right++;
  else if ((r.status === 503 || r.status === 504) && isErrorBody(r.json)) allowedErrors++;
  else wrong.push(`${sku(n)} -> ${r.status} ${JSON.stringify(r.json)}`);
}
check('at least 18 of 20 quotes are correct, the rest are 503/504 with the error body', right >= 18 && wrong.length === 0, `${right} correct, ${allowedErrors} 503/504, wrong: ${wrong.slice(0, 3).join(' | ')}`, `${right} correct, ${allowedErrors} allowed errors`);
const badSku = await request('/_lab13/quote?sku=nope');
check('a bad sku gives 400 VALIDATION_ERROR', badSku.status === 400 && isErrorBody(badSku.json, ['VALIDATION_ERROR']), `got ${badSku.status} ${JSON.stringify(badSku.json)}`);

// 2. light load ----------------------------------------------------------------------------------------------
section('2. Light load: 20 requests per second for 6 s (open loop)');
{
  const jobs = []; const t0 = performance.now();
  for (let i = 0; i < 120; i++) {
    jobs.push(request(`/_lab13/quote?sku=${sku(1 + i)}`, { timeoutMs: 3000 }));
    const wait = t0 + (i + 1) * 50 - performance.now(); if (wait > 0) await sleep(wait);
  }
  const rs = await Promise.all(jobs);
  const lat = rs.filter((r) => r.status === 200).map((r) => r.ms);
  const worst = Math.max(...rs.map((r) => r.ms));
  const odd = rs.filter((r) => !(r.status === 200 || (r.status === 504 && isErrorBody(r.json))));
  check('every answer is 200, or 504 with the error body (an upstream that ran out of time)', odd.length === 0, `${odd.length} other answers, e.g. ${odd[0]?.status || odd[0]?.error || (odd[0]?.timeout && 'timeout')}`);
  check('p50 of successful quotes under 150 ms', pct(lat, 50) <= 150, `p50 ${Math.round(pct(lat, 50))} ms`, `p50 ${Math.round(pct(lat, 50))} ms`);
  check('no request takes longer than 1,000 ms, even when the pricing service is slow', worst <= 1000, `slowest request ${Math.round(worst)} ms: a slow upstream call has no timeout of its own`, `slowest ${Math.round(worst)} ms`);
}

// 3. the pool under load -------------------------------------------------------------------------------------
section('3. The pool under load: 40 connections, closed loop, 5 s');
{
  const before = await pool();
  let n = 0; const stop = performance.now() + 5000; const statuses = {};
  await Promise.all(Array.from({ length: 40 }, async (_, k) => {
    while (performance.now() < stop) { const r = await request(`/_lab13/quote?sku=${sku(1000 + k)}`); n++; statuses[r.status || 'err'] = (statuses[r.status || 'err'] ?? 0) + 1; }
  }));
  const after = await pool();
  const rps = Math.round(n / 5);
  console.log(`        throughput ${rps} req/s; statuses ${JSON.stringify(statuses)}; holdMsAvg ${after.holdMsAvg} ms; queryMsAvg ${after.queryMsAvg} ms; maxWaiting ${after.maxWaiting}`);
  check('a connection is held for little more than the query (holdMsAvg <= 2 x queryMsAvg + 5 ms)', after.holdMsAvg <= 2 * after.queryMsAvg + 5,
    `connections are held ${after.holdMsAvg} ms for a ${after.queryMsAvg} ms query: something slow happens while the connection is checked out`, `hold ${after.holdMsAvg} / query ${after.queryMsAvg}`);
  check('the pool is not exhausted at 40 concurrent clients (fewer than 10 waiting at the peak)', after.maxWaiting - (before.maxWaiting ?? 0) < 10 || after.maxWaiting < 10, `maxWaiting reached ${after.maxWaiting}`);
}

// 4. burst ---------------------------------------------------------------------------------------------------
section('4. Burst: 3 x 400 simultaneous requests, clients give up after 1 s, /health/live probed meanwhile');
{
  // The 400 connections are opened BEFORE each burst and kept alive: opening 400 TCP connections at once measures
  // the operating system's connection handling (on Windows it spread the burst over more than a second), not the API.
  const burstAgent = new http.Agent({ keepAlive: true, maxSockets: 400, maxFreeSockets: 400 });
  const probeAgent = new http.Agent({ keepAlive: true, maxSockets: 1 });
  const all = []; const probes = [];
  for (let b = 0; b < 3; b++) {
    await Promise.all(Array.from({ length: 400 }, () => request('/health/live', { agent: burstAgent, timeoutMs: 5000 })));   // warm 400 sockets
    let probing = true;
    const prober = (async () => { while (probing) { const r = await request('/health/live', { agent: probeAgent, timeoutMs: 2000 }); probes.push(r.ms); await sleep(50); } })();
    const burst = await Promise.all(Array.from({ length: 400 }, (_, i) => request(`/_lab13/quote?sku=${sku(5000 + i)}`, { agent: burstAgent, timeoutMs: 1000 })));
    probing = false; await prober;
    if (args.verbose) { const t = {}; for (const r of burst) t[r.status || (r.timeout ? 'timeout' : r.error)] = (t[r.status || (r.timeout ? 'timeout' : r.error)] ?? 0) + 1; console.log(`        burst ${b + 1}: ${JSON.stringify(t)}`); }
    all.push(...burst);
    await sleep(1500);
  }
  burstAgent.destroy(); probeAgent.destroy();
  const timeouts = all.filter((r) => r.timeout || r.status === 0).length;
  const shed = all.filter((r) => r.status === 503);
  const okRs = all.filter((r) => r.status === 200);
  const odd = all.filter((r) => r.status && ![200, 503, 504].includes(r.status));
  const noRetryAfter = shed.filter((r) => !(Number(r.headers['retry-after']) >= 1 && Number(r.headers['retry-after']) <= 120));
  console.log(`        1,200 requests: ${okRs.length} x 200, ${shed.length} x 503, ${all.filter((r) => r.status === 504).length} x 504, ${timeouts} timeouts/errors; probe p99 ${Math.round(pct(probes, 99))} ms`);
  check('no client timed out or saw a connection error', timeouts === 0, `${timeouts} of 1,200 requests got no answer within 1 s: requests are queued instead of refused`);
  check('the excess is refused with 503 (some requests were shed)', shed.length > 0, 'no 503 at all: run the API with SHED_MAX_INFLIGHT=50 for this check, and mount the shedder before the lab13 router');
  check('every 503 carries Retry-After (1..120 s) and the error body', noRetryAfter.length === 0 && shed.every((r) => isErrorBody(r.json)), `${noRetryAfter.length} without a valid Retry-After`);
  check('refusals do not wait behind the work (p99 of 503 under 500 ms)', !shed.length || pct(shed.map((r) => r.ms), 99) <= 500, `p99 of 503 = ${Math.round(pct(shed.map((r) => r.ms), 99))} ms: the refusal waits for something (a pool, a lookup) before it refuses`);
  check('admitted requests are served in time (p99 of 200 under 1,000 ms)', okRs.length > 0 && pct(okRs.map((r) => r.ms), 99) <= 1000, `p99 of 200 = ${Math.round(pct(okRs.map((r) => r.ms), 99))} ms`);
  check('no other status codes', odd.length === 0, `${odd.length} answers with status ${[...new Set(odd.map((r) => r.status))].join(', ')}`);
  check('/health/live stays responsive during the bursts (p99 under 500 ms)', pct(probes, 99) <= 500, `probe p99 ${Math.round(pct(probes, 99))} ms: the event loop is blocked`);
}

// 5. budget --------------------------------------------------------------------------------------------------
section('5. Request budget');
{
  const r = await request(`/_lab13/quote?sku=${sku(42)}`, { headers: { 'x-request-timeout-ms': '10' } });
  check('X-Request-Timeout-Ms: 10 gives 503 REQUEST_TIMEOUT without doing the work (under 100 ms)', r.status === 503 && isErrorBody(r.json, ['REQUEST_TIMEOUT']) && r.ms < 100, `got ${r.status} ${JSON.stringify(r.json)} in ${Math.round(r.ms)} ms`);
}

// 6. instances behind the load balancer -------------------------------------------------------------------------
section('6. Instances behind the load balancer');
if (!args.lb) skip('two instances answer through the balancer', 'pass --lb http://localhost:8080 to check');
else {
  const lb = new URL(args.lb);
  const seen = new Set();
  for (let i = 0; i < 12; i++) { const r = await request('/health/live', { base: lb, headers: { 'x-debug': '1' } }); if (r.headers['x-instance']) seen.add(r.headers['x-instance']); }
  check('at least two distinct X-Instance values in 12 requests', seen.size >= 2, `saw ${seen.size}: ${[...seen].join(', ') || 'no X-Instance header (send it when X-Debug: 1)'}`, [...seen].join(', '));
}

// 7. write-up ------------------------------------------------------------------------------------------------
section('7. Write-up');
{
  const file = `${args.docs ?? 'docs/perf'}/report.md`;
  if (!fs.existsSync(file)) bad(`${file} exists`, 'write the report: bottleneck, evidence, change, before/after numbers');
  else {
    const t = fs.readFileSync(file, 'utf8');
    const numbers = (t.match(/\d[\d,.]*\s?(ms|req\/s|%|MB)/g) ?? []).length;
    check(`${file} is a real report (>= 1,500 bytes)`, t.length >= 1500, `${t.length} bytes`);
    check('it names the bottleneck and has before and after', /bottleneck/i.test(t) && /before/i.test(t) && /after/i.test(t), 'missing one of: bottleneck, before, after');
    check('it has at least 8 measured numbers with units (ms, req/s, %, MB)', numbers >= 8, `found ${numbers}`);
  }
}

console.log(`\n${passed} passed, ${failed} failed, ${skipped} skipped`);
process.exit(failed ? 1 : 0);
```

```bash
LAB13=1 SHED_MAX_INFLIGHT=50 DEBUG_HEADERS=true node --import tsx src/server.ts &
node scripts/lab13-check.mjs --url http://localhost:3000 --docs docs/perf --verbose
# with two instances behind nginx (compose from Day 99, both with the same env):
node scripts/lab13-check.mjs --url http://localhost:8080 --lb http://localhost:8080 --docs docs/perf --verbose
```

Behind the balancer, `/_lab13/_pool` answers from one instance per request, so the pool section (3) reads whichever instance answered; run it against one instance directly for meaningful pool numbers, and use the `--lb` run for section 6.

**7. Write `docs/perf/report.md`**, for a reader who was not there:

- **Environment**: machine, OS, Node version, instances, where the generator ran.
- **Symptom (before)**: the throughput ladder, light-load p50/p99/slowest, the pool readings, event-loop lag.
- **Bottleneck**: the resource, and the arithmetic that predicts the measured ceiling.
- **Evidence, in the order you gathered it**: what each measurement told you that the previous one could not.
- **Change**: each fix separately, with the numbers after each one.
- **After**: the same table as before.
- **Protection**: the burst tallies, the `503` rate, `Retry-After`, the probe latency.
- **Not measured**: what this report does not show (real PostgreSQL, a real pricing service, Linux timers, production traffic mix).
- **Alerts** you would add: pool wait time and `waiting > 0` for 5 minutes; hold time ÷ query time above 3; dependency p99 and timeouts; shed rate above 1 % for 5 minutes.

Commit: `git add . && git commit -m "day-105: lab 13 complete"`.

<details>
<summary>Reference solution and notes (open after your fix passes, or after an honest hour)</summary>

```ts
// src/lab13/fixed.ts: the reference solution for Lab 13 (same contract as planted.ts).
// Changes: (1) the connection is released before the pricing call, (2) the pricing call has its own timeout inside
// the request budget and is cancelled with the request, (3) waiting for a connection is bounded and cancellable.
import { Router } from 'express';
import { setTimeout as sleep } from 'node:timers/promises';
import { remainingMs } from '../middlewares/deadline.js';

class PoolTimeoutError extends Error {}

class Pool {
  private free: number;
  private readonly queue: Array<{ resolve: () => void; reject: (e: unknown) => void }> = [];
  readonly stats = { acquired: 0, released: 0, maxWaiting: 0, holdMsTotal: 0, queryMsTotal: 0, queries: 0 };
  readonly size: number;
  constructor(size: number) { this.size = size; this.free = size; }
  get idle(): number { return this.free; }
  get waiting(): number { return this.queue.length; }
  async acquire(signal: AbortSignal, maxWaitMs: number): Promise<() => void> {
    signal.throwIfAborted();
    if (this.free > 0) this.free--;
    else {
      await new Promise<void>((resolve, reject) => {
        const w = { resolve: () => { cleanup(); resolve(); }, reject };
        const drop = (err: unknown) => { const i = this.queue.indexOf(w); if (i >= 0) this.queue.splice(i, 1); cleanup(); reject(err); };
        const timer = setTimeout(() => drop(new PoolTimeoutError()), maxWaitMs);
        const onAbort = () => drop(signal.reason);
        const cleanup = () => { clearTimeout(timer); signal.removeEventListener('abort', onAbort); };
        signal.addEventListener('abort', onAbort, { once: true });
        this.queue.push(w);
        this.stats.maxWaiting = Math.max(this.stats.maxWaiting, this.queue.length);
      });
    }
    this.stats.acquired++;
    const since = performance.now();
    let done = false;
    return () => {
      if (done) return;
      done = true;
      this.stats.holdMsTotal += performance.now() - since;
      this.stats.released++;
      const next = this.queue.shift();
      if (next) next.resolve(); else this.free++;
    };
  }
}
const db = new Pool(10);

async function queryProduct(n: number, signal: AbortSignal): Promise<{ onHand: number }> {
  const t0 = performance.now();
  await sleep(5, undefined, { signal });
  db.stats.queryMsTotal += performance.now() - t0;
  db.stats.queries++;
  return { onHand: (n * 37) % 500 };
}

let pricingCalls = 0;
async function fetchPrice(n: number, signal: AbortSignal): Promise<{ priceMinor: number }> {
  const slow = ++pricingCalls % 50 === 0;
  await sleep(slow ? 2000 : 40, undefined, { signal });
  return { priceMinor: ((n * 13) % 997) * 100 + 99 };
}

export const lab13 = Router();

lab13.get('/quote', async (req, res) => {
  const m = /^SKU-(\d{6})$/.exec(String(req.query.sku ?? ''));
  const n = m ? Number(m[1]) : 0;
  if (n < 1 || n > 100_000) {
    res.status(400).json({ error: { code: 'VALIDATION_ERROR', message: 'sku must look like SKU-000123', details: null } });
    return;
  }
  let product: { onHand: number };
  try {
    const release = await db.acquire(req.signal, Math.min(250, remainingMs(req)));   // (3) bounded, cancellable wait
    try { product = await queryProduct(n, req.signal); } finally { release(); }      // (1) the connection is held for the query only
  } catch (err) {
    if (res.headersSent || res.destroyed) return;                                    // the deadline already answered, or the client left
    if (err instanceof PoolTimeoutError) {
      res.set('Retry-After', String(1 + Math.floor(Math.random() * 3))).status(503)
        .json({ error: { code: 'OVERLOADED', message: 'No database connection available, retry later', details: null } });
      return;
    }
    throw err;
  }
  try {
    const pricingSignal = AbortSignal.any([req.signal, AbortSignal.timeout(Math.min(300, remainingMs(req)))]);   // (2)
    const price = await fetchPrice(n, pricingSignal);
    res.json({ sku: m![0], onHand: product.onHand, priceMinor: price.priceMinor });
  } catch {
    if (res.headersSent || res.destroyed) return;
    res.status(504).json({ error: { code: 'UPSTREAM_TIMEOUT', message: 'pricing did not answer in time', details: null } });
  }
});

lab13.get('/_pool', (_req, res) => {
  const s = db.stats;
  res.json({
    size: db.size, idle: db.idle, waiting: db.waiting, maxWaiting: s.maxWaiting, acquired: s.acquired,
    holdMsAvg: s.released ? Math.round((s.holdMsTotal / s.released) * 10) / 10 : null,
    queryMsAvg: s.queries ? Math.round((s.queryMsTotal / s.queries) * 10) / 10 : null,
  });
});
```

`req.signal` and `remainingMs(req)` are Stockroom's (Day 67's deadline, extended on Day 104); import with the `.js` specifier your project uses.

- **Defect 1: a connection held across the pricing call.** The handler acquires a connection, runs the 5 ms query, then awaits the 40 ms pricing call **before** releasing it. So each connection is busy for the query plus the call, and ten connections cap the route at about `10 / (query + call)`. On my machine (Windows, where `setTimeout(5)` takes about 7 ms and `setTimeout(40)` about 46 ms) the checker measured **122–124 req/s** at 40 connections, `holdMsAvg` **91–92 ms** against `queryMsAvg` **7 ms**, and up to **30 requests waiting** for a connection while the "database" was idle most of the time. Moving `release()` right after the query: **281–288 req/s**, hold time equal to query time (6.5–6.8 ms), at most 3–4 waiting. That is Day 100's first cause of exhaustion, found by comparing hold time with query time.
- **Defect 2: no timeout on the dependency.** One pricing call in 50 takes 2 s, and nothing bounds it: at light load the slowest request took **2,020–2,030 ms**, and in the bursts those requests made clients give up (4–5 timeouts out of 1,200). With a 300 ms timeout inside the request budget the slowest request took **329–330 ms** and the slow calls became `504 UPSTREAM_TIMEOUT` (about 2 % of requests, which is the pricing service's own failure rate: honest, and something a circuit breaker on Day 125 can act on).
- **The partial fix.** Releasing the connection early but leaving the pricing call unbounded passed 17 checks and failed 2 (slowest request 2,030 ms; 11 burst timeouts). Bounding the pricing call but holding the connection would fail the pool checks. The two numbers that moved were different for each defect: that is why you fix and measure one at a time.
- **Why `SHED_MAX_INFLIGHT=50` for the checker.** With the default 200 and the fixed route, a burst of 400 never had more than 166–198 requests in flight on my machine, because the route completes requests while the rest are still arriving; whether it shed depended on the machine's speed. At 50 the burst is an overload everywhere (238–263 of each 400 were refused). In production the limit comes from Little's law and a load test (Day 104), not from the checker.
- **Why the burst uses warm keep-alive connections.** My first checker opened 400 new connections per burst. On Windows that spread the arrivals over more than a second, so even the fixed version showed a p99 of 1.7 s and **no** shedding: the test measured the operating system's handling of a connection storm, not the API. Opening the 400 sockets first and then sending the 400 requests on them made the burst arrive within a few milliseconds. The p99 of the `503`s (about 230 ms) and of the health probe (about 230–270 ms) is then the time one Node process needs to read, route and answer 400 requests, in both versions; the 500 ms limits check that a refusal does not wait for a pool or a lookup and that the loop is not blocked, not that a single process can answer 400 requests in 10 ms.
- **A good report's core table** (my stand-in run; yours will have other numbers):

```text
                                          before (planted)        after (fixed)
throughput, 40 connections                122–124 req/s           281–288 req/s
holdMsAvg / queryMsAvg                    91–92 / 7 ms            6.5–6.8 / 6.5–6.8 ms
pool maxWaiting                           30                      3–4
light load: p50 / slowest                 63 / 2,020–2,030 ms     63 / 329–330 ms
burst (3 x 400, limit 50): timeouts       4–5                     0
burst: 503 with Retry-After               953–955                 744–753
```

</details>

> I ran the checker (Node 22.20 on Windows, Express 5.3.0) against a stand-in app with the Day 104 shedder (concurrency part) and deadline middleware, `SHED_MAX_INFLIGHT=50`, mounting each version of the router. **Planted:** `12 passed, 5 failed, 1 skipped` (slowest request 2,025 ms; 122 req/s with `holdMsAvg` 92.5 ms for a 7.5 ms query and 30 waiting; 4 burst timeouts; no report). **Partial fix (early release only):** `17 passed, 2 failed, 1 skipped`. **Reference solution:** `20 passed, 0 failed, 0 skipped` with two instances behind a small round-robin Node proxy standing in for nginx (`--lb`, two distinct `X-Instance` values) and a stub `report.md`; my first stub had 1,374 bytes and failed the size check, as it should. Earlier checker versions that opened new connections per burst, or ran the fixed route with the limit at 200, failed the fixed version for reasons that were about the machine, not the code; both are described in the notes above. **Not run:** the checker against a real Stockroom with nginx and PgBouncer, Linux, `--import tsx` startup.

## Self-assessment

- [ ] I can explain Week 15 as one story, from "run a second instance" to "refuse what you cannot serve", in five minutes without notes.
- [ ] I measured the Lab 13 route before reading its code, wrote a hypothesis with the Little's-law arithmetic, and recorded whether it was right.
- [ ] I fixed the two defects one at a time and can say which numbers each fix moved.
- [ ] The checker passes against one instance and through the balancer, and the burst refuses the excess with `503` + `Retry-After` and no client timeouts.
- [ ] `docs/perf/report.md` has the same table before and after, the evidence in order, what was not measured and the alerts.
- [ ] I can do the connection arithmetic for N instances, a pool size, workers and `max_connections`, and say when PgBouncer is needed and what it breaks.
- [ ] I can choose a rate-limit algorithm from a requirement and explain why the Redis version is atomic.
- [ ] I can write the `Cache-Control` for a public list, a per-user read and a secret, and state the worst-case staleness across layers.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] My three weakest topics this week are written down, with the day to reread each.

Next: [Day 106: Long polling vs SSE vs WebSockets](../week-16/day-106-long-polling-sse-websockets.md).
