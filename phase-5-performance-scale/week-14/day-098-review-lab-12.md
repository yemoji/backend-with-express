# Day 98: Review and Lab 12 (Week 14)

**Day 98 · Phase 5: Performance and scale · Week 14 · Level: Senior**

Today you consolidate Days 92–97 and finish **Lab 12**: you are handed a Stockroom with **two planted performance bugs you have not seen** (one burns CPU on the main thread, one holds memory), and you find them the way Week 14 taught: measure, predict, profile, fix, measure again. A checker audits the result from the outside: it computes the right answers itself, hammers the CPU route while it probes a bystander route, holds twenty stalled downloads open, and reads the heap floor after a forced GC.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–55 | Lab 12: measure, predict, profile, fix, run the checker |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- take an unfamiliar slow or memory-hungry route and **find** the cause with a load test, an event-loop probe, a CPU profile and post-GC heap readings, in that order, before touching any code;
- fix it and **prove** the fix with before and after numbers (latency, bystander latency, RSS, heap floor), not with "it feels faster";
- explain the Week 14 toolbox as one workflow: which tool answers which question, and what each one cannot tell you.

## Explain these out loud (60–90 seconds each)

1. Percentiles, the knee, closed-loop versus open-loop load and coordinated omission, and Little's law as a sanity check (Day 92).
2. Why one blocking handler delays every route, how you detect it (`monitorEventLoopDelay`, utilization, a bystander probe) and the ladder of fixes: do less, async API, chunk, worker, another process (Days 93–94).
3. A worker pool: why not a worker per request, the bounded queue, the deadline through `terminate()`, and what `postMessage` costs (Day 94).
4. A sampling CPU profile: self time versus total time, how to read a flame graph, what can mislead you (Day 95).
5. A memory hunt: heap, external and native memory, the post-GC floor, rounds of distinct keys, a snapshot diff and retainers, and the fix by a bound (Day 96).
6. A response as a chain of buffers: backpressure, why chunk size matters, what compression costs and where to do it (Day 97).
7. A five-minute story: "an export made the whole service slow". Start from the symptom and end with the alert you would add.

## Quiz (15 questions)

**1. [J]** Why do we report p50, p95 and p99 and not the average latency?

<details><summary>Answer</summary>

The average hides the tail, and the tail is what users and upstream timeouts experience: 99% of requests are faster than p99 and 1% are slower. A page that makes 20 calls meets at least one slow call in about 18% of loads (`1 - 0.99^20`). Report percentiles with the load level and the number of samples.

</details>

**2. [J]** A handler runs a 400 ms synchronous loop. A `GET /health/live` arrives 100 ms after it started. What happens to it, and why?

<details><summary>Answer</summary>

It waits about 300 ms and then answers in a millisecond. JavaScript runs on one thread, so while the loop runs no other callback (including the one that would read the health request) can run. The handler's own timing looks fine; the victim's latency is what grows.

</details>

**3. [J]** What is backpressure, and which Node API gives it to an HTTP response without extra code?

<details><summary>Answer</summary>

A signal from a slow consumer to a fast producer: `res.write()` returns `false` when its buffer is over the high-water mark and the producer should wait for `drain`. `pipeline(Readable.from(asyncGenerator), res)` does it for you, and also destroys the source when the client disconnects.

</details>

**4. [M]** A closed-loop load generator reports p99 = 40 ms. Why might real users see something much worse, and what would you change?

<details><summary>Answer</summary>

Coordinated omission: a closed-loop generator waits for each response before sending the next request, so when the server stalls it stops generating the requests that would have waited, and the stall is counted once. In my Day 92 test the closed loop reported p50 and p90 of 0 ms for a run that was stalled most of the time, while an open-loop generator measuring from the intended send time gave p50 8.5 ms and p90 62.6 ms. Use an open-loop schedule (or a tool with expected-interval correction) and compare with the server-side histograms.

</details>

**5. [M]** A test with 10 closed-loop connections measures a mean latency of 30.9 ms. What throughput do you expect, and what does a big gap mean?

<details><summary>Answer</summary>

Little's law, `L = λW`: with `c` connections, throughput is about `c / mean latency` = 10 / 0.0309 s ≈ 324 requests per second (I measured 320 on Day 92). A big gap means the test is broken: errors counted as responses, think time, a generator that cannot keep up, or latency measured differently from throughput.

</details>

**6. [M]** Event-loop lag p99 is 300 ms while CPU averages 40%. What does that tell you, and what do you do first?

<details><summary>Answer</summary>

Occasional long synchronous stalls: a 40% average CPU says nothing about whether one thread is blocked for 300 ms at a time. First correlate the lag spikes with request logs to find the route, then take a CPU profile during the load (Day 95) and fix the hot function; scaling out would not help a request that blocks its own instance. Aim at p99 lag under 50 ms and alert well before the 100 ms of Day 81.

</details>

**7. [M]** When is `worker_threads` the wrong tool?

<details><summary>Answer</summary>

When the work is I/O-bound (a worker adds nothing), when the data to send is large (structured clone of 800,000 small objects took 738 ms on Day 94, on the sending thread; transfer an `ArrayBuffer` instead), when many concurrent requests need the CPU (a pool is bounded by cores, so capacity needs more processes or a queue-fed worker deployment), and when the work can simply be avoided or cached.

</details>

**8. [M]** A CPU profile under load shows 70% of self time in one helper that de-duplicates ids by calling `array.includes` inside a loop. What do you fix, and how do you confirm it?

<details><summary>Answer</summary>

An O(n²) membership test in a loop: use a `Set` (or sort once and compare neighbours). Confirm by repeating the same load before and after: in the Day 95 case (a `Set`, plus removing a needless JSON deep copy) throughput went from 180 to 1,092 requests per second and p99 from 35 to 7 ms, and the top entry's share of self time fell from 70% to 19%. Then profile again, because the next hot spot becomes visible.

</details>

**9. [M]** `heapUsed` rises over an hour. How do you decide whether it is a leak?

<details><summary>Answer</summary>

Read `heapUsed` after a forced garbage collection (`--expose-gc`) across repeated rounds of the same load with distinct keys. A leak is a staircase: the floor rises every round (Day 96: about 2 MB per 1,000 cache entries). A plateau or a sawtooth with a flat floor is normal, because V8 collects only when it has to. Check that your reproduction really retains something (my first one cached empty results and showed nothing).

</details>

**10. [M]** `heapUsed` is flat after GC but RSS keeps growing. Where do you look?

<details><summary>Answer</summary>

Outside the V8 heap: `external` and `arrayBuffers` (Buffers, streams that were never destroyed), native modules, and live compression streams (about 226 KB of native memory per gzip stream on Day 97). A heap snapshot will not explain it; count open streams and connections, and check which code allocates Buffers per request.

</details>

**11. [M]** Why is `zlib.brotliCompressSync(body)` with default options in a request handler a bad idea? Give two reasons.

<details><summary>Answer</summary>

It is synchronous, so it blocks the event loop for every other request (`gzipSync` in a handler gave a bystander `/health` p99 of 181 ms on Day 97), and Brotli's default quality is 11, built for compress-once build steps: 340 ms for a 360 KiB body and 12 seconds for a 10 MB one. On the fly use the asynchronous stream, quality around 4 (what the `compression` package picks) or gzip 1 to 6; compress once and cache what rarely changes.

</details>

**12. [M]** A streamed CSV export writes one row per `res.write()`. Why is that slow, and what is the fix?

<details><summary>Answer</summary>

Each write goes through the stream machinery, becomes its own chunked-encoding frame and, with compression, its own dispatch to the thread pool. For 1,000,000 rows (101 MB), per-row writes cost 1.2 to 1.4 s of CPU against 0.2 s with 64 KiB chunks, and with gzip about 14 s against 1.7 s. Batch rows into 16 to 64 KiB chunks with a small async generator between the query loop and `pipeline`; the gain is flat beyond that and memory per connection grows with chunk size.

</details>

**13. [S]** After a deploy, p99 doubled while throughput and average CPU did not change. In what order do you investigate?

<details><summary>Answer</summary>

Metrics first: which routes regressed (histograms by route), then saturation signals (event-loop lag p99 and utilization, GC time, pool wait, thread-pool queueing). A lag spike on a route unrelated to the slow one points at a blocking handler; a rising post-GC floor points at a leak; pool wait points at the database. Then traces of slow requests (a new span, repeated short spans, retries), a CPU profile during load if the loop is the culprit, and the deploy diff for what changed. Confirm the fix with the same metric and the same load.

</details>

**14. [S]** An export endpoint has 300 concurrent downloads at peak and the pool has 20 connections. Design it.

<details><summary>Answer</summary>

Do not hold a connection for the whole transfer: read in short keyset batches so the pool is shared, write through `pipeline` with 16 to 64 KiB chunks so memory per client is bounded (about 1 MB per slow connection with 100 KB batches, 0.3 to 0.4 MB with 10 KB ones on Day 97), cap concurrent exports and answer `503` with `Retry-After` beyond the cap, enforce a maximum duration and `server.timeout` against stalled readers, compress at the proxy, and send very large exports to a background job that writes a file and returns a presigned link. Watch concurrent downloads, export p99, pool wait and RSS against the limit.

</details>

**15. [S]** Your team asks whether to turn on the `compression` middleware in the Node API. What do you check before answering?

<details><summary>Answer</summary>

Whether a proxy or CDN already compresses (double compression, or compression in the wrong place), what the responses are (size, type: the middleware does not know `application/x-ndjson`, compresses event streams by default and buffers them), the client's link (bytes saved divided by link speed against the compression time), the CPU and thread-pool budget (about 4 times lower throughput on loopback, 4 shared threads, about 226 KB per live gzip stream), and whether hot responses could be pre-compressed once. Then measure with the real payloads at the real concurrency, and keep `Vary: Accept-Encoding`.

</details>

## Lab 12: the proof

Reference: [lab/checkpoints.md, W14](../../lab/checkpoints.md#w14--day-98-lab-12-two-performance-bugs-fixed).

**State.**

- `src/lab12/planted.ts` (below) mounted at `/_lab12` only when `LAB12=1` and not in production, with the two planted bugs.
- `scripts/lab12-check.mjs` (below) passes against your fixed version.
- `docs/perf/` holds the write-ups of the week (`baseline.md`, `search.md`, `report-pool.md`, `profile.md`, `memory.md`, `streaming.md`) and a new `lab12.md` with before and after numbers for both bugs.

**1. Plant the bugs.** Save this as `src/lab12/planted.ts`. It builds the same catalogue of 20,000 lines for the report and 300,000 lines for the export on every start. **Do not read it for the answer**: the exercise is to find the problems by measuring. (You may read the routes' contracts in the comments.)

```ts
// src/lab12/planted.ts: TWO planted performance bugs. Measure first; do not read for the answer.
import { Router } from 'express';

export interface Row { id: number; sku: string; name: string; qty: number; price: number }
const make = (n: number): Row[] => Array.from({ length: n }, (_, i) => {
  const id = i + 1;
  return { id, sku: `SKU-${String(id).padStart(6, '0')}`, name: `Item ${id}`, qty: (id * 37) % 500, price: ((id * 13) % 997) + 0.99 };
});
const catalog = make(20_000);
const exportRows = make(300_000);

export const lab12 = Router();

// GET /_lab12/report?minQty=   the 20 most valuable stock lines (value = qty x price)
lab12.get('/report', (req, res) => {
  const minQty = Number(req.query.minQty ?? 0);
  const rows = catalog
    .filter((r) => r.qty >= minQty)
    .map((r) => ({ ...r, value: r.qty * r.price, valueText: (r.qty * r.price).toLocaleString('en-US', { style: 'currency', currency: 'USD' }) }));
  rows.sort((a, b) => b.value - a.value || a.id - b.id);
  res.json({ count: rows.length, items: rows.slice(0, 20) });
});

// GET /_lab12/export.csv?tag=   the whole catalogue as CSV; the last export per tag is kept so a user can download it again
const recentExports = new Map<string, string>();
lab12.get('/export.csv', (req, res) => {
  const tag = String(req.query.tag ?? 'default');
  const lines = ['id,sku,name,qty,price'];
  for (const r of exportRows) lines.push(`${r.id},${r.sku},${r.name},${r.qty},${r.price}`);
  const csv = lines.join('\n') + '\n';
  recentExports.set(tag, csv);
  res.type('text/csv').send(csv);
});

// diagnostics for the checker: leave as they are
lab12.get('/_mem', (req, res) => {
  const forced = Boolean(req.query.gc && globalThis.gc);
  if (forced) globalThis.gc!();
  const m = process.memoryUsage();
  const mb = (n: number) => Math.round((n / 1048576) * 10) / 10;
  res.json({ gcForced: forced, rss: mb(m.rss), heapUsed: mb(m.heapUsed), external: mb(m.external) });
});

```

Mount it, temporarily and only outside production, in `src/app.ts` (before authentication, because the checker sends no token):

```ts
import { lab12 } from './lab12/planted.js';
if (process.env.LAB12 === '1' && process.env.NODE_ENV !== 'production') app.use('/_lab12', lab12);
```

Start Stockroom with `--expose-gc` (the heap check forces a collection): `LAB12=1 node --expose-gc --import tsx src/server.ts`. `> Verify:` the `--import tsx` form against your `tsx` version; any way of starting the server with `--expose-gc` works. Warning: the unfixed export is memory hungry (my run reached about 1.3 GB of RSS with 20 stalled clients), so close other heavy programs.

**2. Measure before you look.** For each route write down in `docs/perf/lab12.md`, with the command you used:

- `GET /_lab12/report?minQty=0`: sequential latency (median of 10), `autocannon -c 2 -d 10`, and the bystander: `node scripts/lag-probe.ts "/_lab12/report?minQty=0" 10` (Day 93) with `/health/live` as the probed route; the loop-delay p99 from `/_debug/loop`.
- `GET /_lab12/export.csv?tag=x`: time, size, whether it has a `Content-Length`; then `slow-client.ts` (Day 97) with 20 clients against it and `/_lab12/_mem` readings every second; then 30 distinct tags in a loop and `/_lab12/_mem?gc=1` after (the heap floor, Day 96).

**3. Predict, then profile.** Write one sentence per route saying what you think the hot spot is and why. Take a CPU profile of the report under load (Day 95) and a heap snapshot diff or a sampling of the export's retainers (Day 96). Record the top five functions by self time and the constructor whose count grows per request. Was your prediction right? (The point of the sentence is that you wrote it first.)

**4. Fix one bug at a time, and re-measure after each.** Same commands, same load, same machine. Keep the contract of each route: the checker verifies the answers, not only the speed.

**5. Run the checker.**

**`scripts/lab12-check.mjs`**

```js
#!/usr/bin/env node
// scripts/lab12-check.mjs: Lab 12 checker (two planted performance bugs).
//
//   node scripts/lab12-check.mjs --url http://localhost:3000 [--docs docs/perf] [--verbose]
//
// The API must run with LAB12=1 (so /_lab12 is mounted) and with `node --expose-gc` (the heap check forces a GC).
// It audits from the outside, in this order: the report route (correctness, latency, what it does to a bystander
// route), the export route (correctness, streaming, 20 stalled readers), the heap floor after 30 distinct exports,
// and the write-ups in docs/perf. Exit code 0 only when nothing failed (skips are reported).
import fs from 'node:fs';
import http from 'node:http';
import net from 'node:net';
import { setTimeout as sleep } from 'node:timers/promises';

const args = Object.fromEntries(process.argv.slice(2).reduce((acc, a, i, all) => (a.startsWith('--') ? [...acc, [a.slice(2), all[i + 1]?.startsWith('--') || all[i + 1] === undefined ? 'true' : all[i + 1]]] : acc), []));
const BASE = (args.url ?? 'http://localhost:3000').replace(/\/$/, '');
const API = `${BASE}/_lab12`;
const u = new URL(BASE);

let passed = 0, failed = 0, skipped = 0;
const ok = (n, detail) => { passed++; console.log(`  PASS  ${n}${detail && args.verbose ? `   [${detail}]` : ''}`); };
const bad = (n, why) => { failed++; console.log(`  FAIL  ${n}\n        ${why}`); };
const skip = (n, why) => { skipped++; console.log(`  SKIP  ${n}: ${why}`); };
const check = (n, cond, why, detail) => (cond ? ok(n, detail) : bad(n, why));
const section = (t) => console.log(`\n${t}`);
const get = async (url) => { try { return await fetch(url); } catch (e) { return { status: 0, error: e, headers: new Headers(), json: async () => null, text: async () => '' }; } };
const pct = (xs, p) => { const s = [...xs].sort((a, b) => a - b); return s.length ? s[Math.min(s.length - 1, Math.ceil((p / 100) * s.length) - 1)] : NaN; };
const mem = async (gc = false) => (await get(`${API}/_mem${gc ? '?gc=1' : ''}`)).json();

// the same catalogue the route builds (the spec in the lesson): row i has id i, qty (id*37)%500, price ((id*13)%997)+0.99
const money = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });
const rowOf = (id) => ({ id, sku: `SKU-${String(id).padStart(6, '0')}`, name: `Item ${id}`, qty: (id * 37) % 500, price: ((id * 13) % 997) + 0.99 });
const expectedReport = (minQty) => {
  const rows = [];
  for (let id = 1; id <= 20_000; id++) { const r = rowOf(id); if (r.qty >= minQty) rows.push({ id, value: r.qty * r.price }); }
  rows.sort((a, b) => b.value - a.value || a.id - b.id);
  return { count: rows.length, top: rows.slice(0, 20).map((x) => ({ id: x.id, valueText: money.format(x.value) })) };
};
const EXPORT_ROWS = 300_000;
const csvLine = (id) => { const r = rowOf(id); return `${r.id},${r.sku},${r.name},${r.qty},${r.price}`; };

// read a whole export through node:http; returns headers, line count and a few sampled lines
const readExport = (tag) => new Promise((resolve) => {
  const t0 = Date.now();
  http.get({ host: u.hostname, port: u.port || 80, path: `/_lab12/export.csv?tag=${tag}` }, (res) => {
    let tail = '', lines = 0, bytes = 0, first = 0; const sample = new Map(); const want = new Set([1, 2, EXPORT_ROWS / 2 + 1, EXPORT_ROWS + 1]);
    res.setEncoding('utf8');
    res.on('data', (chunk) => {
      if (!first) first = Date.now() - t0;
      bytes += Buffer.byteLength(chunk);
      const parts = (tail + chunk).split('\n'); tail = parts.pop();
      for (const p of parts) { lines++; if (want.has(lines)) sample.set(lines, p); }
    });
    res.on('end', () => resolve({ status: res.statusCode, headers: res.headers, lines, bytes, sample, tail, ttfb: first, ms: Date.now() - t0 }));
    res.on('error', () => resolve({ status: 0, headers: {}, lines: 0, bytes: 0, sample, tail, ttfb: 0, ms: 0 }));
  }).on('error', () => resolve({ status: 0, headers: {}, lines: 0, bytes: 0, sample: new Map(), tail: '', ttfb: 0, ms: 0 }));
});

// 0. preflight ------------------------------------------------------------------------------------------------
section('0. Preflight');
let m0 = await mem(true);
if (!m0 || typeof m0.heapUsed !== 'number') { console.log(`  FAIL  GET ${API}/_mem did not answer: start the API with LAB12=1 and mount the lab12 router at /_lab12`); process.exit(1); }
check('the API runs with --expose-gc (the heap check needs a forced GC)', m0.gcForced === true, 'start the server with: node --expose-gc ...');

// 1. report: correctness, latency, bystander -----------------------------------------------------------------
section('1. GET /_lab12/report');
{
  for (const minQty of [0, 250]) {
    const body = await (await get(`${API}/report?minQty=${minQty}`)).json();
    const exp = expectedReport(minQty);
    check(`minQty=${minQty}: count is ${exp.count}`, body?.count === exp.count, `got ${body?.count}`);
    const got = (body?.items ?? []).map((x) => ({ id: x.id, valueText: x.valueText }));
    check(`minQty=${minQty}: the top 20 lines, order and formatted value, match`, JSON.stringify(got) === JSON.stringify(exp.top), `first mismatch: got ${JSON.stringify(got.find((g, i) => JSON.stringify(g) !== JSON.stringify(exp.top[i])))} expected ${JSON.stringify(exp.top.find((g, i) => JSON.stringify(g) !== JSON.stringify(got[i])))}`);
  }
  const times = [];
  for (let i = 0; i < 5; i++) { const t = performance.now(); await get(`${API}/report?minQty=0`).then((r) => r.text()); times.push(performance.now() - t); }
  const med = pct(times, 50);
  check('median latency of 5 sequential calls is under 60 ms', med < 60, `median ${med.toFixed(0)} ms: profile the route (Day 95): what runs once per row but is only needed for 20 rows?`, `median ${med.toFixed(1)} ms of ${times.map((x) => x.toFixed(0)).join('/')}`);

  // 2 clients hammer the report while a probe asks /health/live every 20 ms (a single-threaded server queues the probe behind them)
  let stop = false; const lat = [];
  const hammer = async () => { while (!stop) { await get(`${API}/report?minQty=0`).then((r) => r.text()); } };
  const clients = Array.from({ length: 2 }, hammer);
  await sleep(300);
  const t0 = performance.now();
  while (performance.now() - t0 < 3000) { const t = performance.now(); await get(`${BASE}/health/live`).then((r) => r.text()); lat.push(performance.now() - t); await sleep(20); }
  stop = true; await Promise.all(clients);
  const p99 = pct(lat, 99);
  check(`a bystander /health/live stays fast while the report is hammered (p99 under 100 ms; ${lat.length} probes)`, p99 < 100, `p99 ${p99.toFixed(0)} ms, max ${Math.max(...lat).toFixed(0)} ms: the report blocks the event loop`, `p50 ${pct(lat, 50).toFixed(1)} ms, p99 ${p99.toFixed(1)} ms, max ${Math.max(...lat).toFixed(1)} ms`);
}

// 2. export: correctness and streaming ------------------------------------------------------------------------
section('2. GET /_lab12/export.csv');
{
  const r = await readExport('check');
  check('status 200 and Content-Type text/csv', r.status === 200 && /^text\/csv/.test(r.headers['content-type'] ?? ''), `status ${r.status}, content-type ${r.headers['content-type']}`);
  check('header line and 300,000 data rows (300,001 lines, final newline)', r.lines === EXPORT_ROWS + 1 && r.tail === '' && r.sample.get(1) === 'id,sku,name,qty,price', `lines ${r.lines}, first line "${r.sample.get(1)}", unterminated tail ${JSON.stringify(r.tail.slice(0, 20))}`);
  const picks = [2, EXPORT_ROWS / 2 + 1, EXPORT_ROWS + 1];
  check('sampled rows (2, 150,001, 300,001) have the expected content', picks.every((n) => r.sample.get(n) === csvLine(n - 1)), `got ${JSON.stringify(picks.map((n) => r.sample.get(n)))}`);
  check('the body is streamed: no Content-Length, chunked transfer', r.headers['content-length'] === undefined && /chunked/i.test(r.headers['transfer-encoding'] ?? ''), `content-length ${r.headers['content-length']}, transfer-encoding ${r.headers['transfer-encoding']}: the whole file is built in memory and sent at once`);
}

// 3. twenty stalled readers --------------------------------------------------------------------------------------
section('3. Twenty clients that stop reading');
{
  const before = await mem(true);
  const socks = Array.from({ length: 20 }, (_, i) => { const s = net.connect(Number(u.port || 80), u.hostname, () => s.write(`GET /_lab12/export.csv?tag=slow${i} HTTP/1.1\r\nHost: x\r\nConnection: close\r\n\r\n`)); s.on('error', () => {}); return s; });
  await sleep(4000);
  const during = await mem(false);
  const rssGrowth = during.rss - before.rss;
  check('RSS grew by less than 60 MB while 20 clients held an export open', rssGrowth < 60, `RSS grew by ${rssGrowth.toFixed(0)} MB (${before.rss} to ${during.rss}): about ${(rssGrowth / 20).toFixed(1)} MB per stalled client, so the file is built or buffered in full for each one`, `RSS ${before.rss} to ${during.rss} MB, +${rssGrowth.toFixed(1)}`);
  for (const s of socks) s.destroy();
  await sleep(500);
}

// 4. heap floor after distinct exports ---------------------------------------------------------------------------
section('4. Heap floor after 30 distinct exports');
{
  const base = await mem(true);
  for (let i = 0; i < 30; i++) await readExport(`distinct${i}`);
  const after = await mem(true);
  const growth = after.heapUsed - base.heapUsed;
  check('heapUsed after a forced GC grew by less than 40 MB over 30 distinct exports', growth < 40, `grew by ${growth.toFixed(0)} MB (${base.heapUsed} to ${after.heapUsed}), about ${(growth / 30).toFixed(1)} MB per export: something keeps every export alive`, `heapUsed ${base.heapUsed} to ${after.heapUsed} MB, +${growth.toFixed(1)}`);
}

// 5. write-ups ------------------------------------------------------------------------------------------------------
section('5. docs/perf write-ups');
if (!args.docs) skip('write-ups', 'pass --docs <path to docs/perf>');
else {
  for (const f of ['baseline.md', 'search.md', 'report-pool.md', 'profile.md', 'memory.md', 'streaming.md', 'lab12.md']) {
    const p = `${args.docs}/${f}`;
    check(`${f} exists and has content`, fs.existsSync(p) && fs.statSync(p).size > 300, `${p} is missing or nearly empty`);
  }
  const p = `${args.docs}/lab12.md`;
  if (fs.existsSync(p)) {
    const t = fs.readFileSync(p, 'utf8');
    check('lab12.md records before and after numbers for both bugs', /before/i.test(t) && /after/i.test(t) && /p99/i.test(t) && /(heapUsed|rss)/i.test(t), 'lab12.md should contain before/after, a p99 and a heapUsed or RSS figure');
  }
}

console.log(`\n${failed === 0 ? 'PASSED' : 'FAILED'}: ${passed} passed, ${failed} failed, ${skipped} skipped`);
process.exit(failed === 0 ? 0 : 1);

```

```bash
LAB12=1 node --expose-gc --import tsx src/server.ts &
node scripts/lab12-check.mjs --url http://localhost:3000 --docs docs/perf --verbose
```

`--verbose` prints the measured value next to each passing check, which is exactly what goes into `lab12.md`.

**6. Manual checks** (the checker covers the contract; these cover your own evidence):

```bash
node scripts/lag-probe.ts "/_lab12/report?minQty=0" 10     # /health/live p99 stays under 50 ms after the fix
curl -s localhost:3000/_debug/loop | jq                      # loop-delay p99 under 50 ms (Day 93's budget; alert above 100 ms for 5 minutes)
npx autocannon -c 50 -d 20 localhost:3000/v1/products        # p99 under the budget recorded in docs/perf/baseline.md (Day 92): the lab code must not have changed it
for i in $(seq 1 30); do curl -s -o /dev/null "localhost:3000/_lab12/export.csv?tag=t$i"; done; curl -s "localhost:3000/_lab12/_mem?gc=1" | jq .heapUsed   # flat across rounds
git status --short                                           # nothing unexpected: no heap snapshots, no .cpuprofile files, no .env
```

**7. Write `docs/perf/lab12.md`:** environment; for each bug the measurement before, your prediction, the profile or snapshot evidence, the fix, the measurement after (a table with the same columns before and after); what the checker said before and after; and the alert you would add for each (event-loop lag p99 over 50 ms for 5 minutes; RSS above 85% of the container limit for 10 minutes; concurrent open downloads). Keep the `LAB12` mount behind its flag so you can re-run the checker, and never enable it in production.

Commit: `git add . && git commit -m "day-098: lab 12 complete"`.

<details>
<summary>Reference solution and notes (open after you have fixed both)</summary>

```ts
// src/lab12/fixed.ts: the reference solution
import { Router } from 'express';
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

export interface Row { id: number; sku: string; name: string; qty: number; price: number }
const make = (n: number): Row[] => Array.from({ length: n }, (_, i) => {
  const id = i + 1;
  return { id, sku: `SKU-${String(id).padStart(6, '0')}`, name: `Item ${id}`, qty: (id * 37) % 500, price: ((id * 13) % 997) + 0.99 };
});
const catalog = make(20_000);
const exportRows = make(300_000);
const money = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });   // built once

export const lab12 = Router();

lab12.get('/report', (req, res) => {
  const minQty = Number(req.query.minQty ?? 0);
  const rows: { r: Row; value: number }[] = [];
  for (const r of catalog) if (r.qty >= minQty) rows.push({ r, value: r.qty * r.price });          // numbers only
  rows.sort((a, b) => b.value - a.value || a.r.id - b.r.id);
  const items = rows.slice(0, 20).map(({ r, value }) => ({ ...r, value, valueText: money.format(value) }));   // text only for the page
  res.json({ count: rows.length, items });
});

// rows -> CSV text in chunks of about 32 KiB, produced only when the response has room
async function* csvChunks(): AsyncGenerator<string> {
  let buf = 'id,sku,name,qty,price\n';
  for (let i = 0; i < exportRows.length; i++) {
    const r = exportRows[i]!;
    buf += `${r.id},${r.sku},${r.name},${r.qty},${r.price}\n`;
    if (buf.length >= 32 * 1024) { yield buf; buf = ''; }
  }
  if (buf) yield buf;
}

lab12.get('/export.csv', async (_req, res) => {
  res.type('text/csv');
  try {
    await pipeline(Readable.from(csvChunks(), { objectMode: false }), res);
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code !== 'ERR_STREAM_PREMATURE_CLOSE') throw err;
  }
});

lab12.get('/_mem', (req, res) => {
  const forced = Boolean(req.query.gc && globalThis.gc);
  if (forced) globalThis.gc!();
  const m = process.memoryUsage();
  const mb = (n: number) => Math.round((n / 1048576) * 10) / 10;
  res.json({ gcForced: forced, rss: mb(m.rss), heapUsed: mb(m.heapUsed), external: mb(m.external) });
});

```

- **Bug 1: the report.** The route formatted a currency string for **every** line with `toLocaleString`, which builds a number formatter on every call, and only then sorted and kept 20 lines. Two independent costs: work done per row that is needed for 20 rows (format after sorting and slicing), and an expensive object rebuilt every time (build one `Intl.NumberFormat` once). In my calibration on 100,000 lines the same output took 2,539 ms with the original code and 31 ms fixed; formatting 100,000 values took 2,544 ms with `toLocaleString` against 46 ms with one shared formatter. On the 20,000 lines of the lab the checker measured a median of 524 ms before and 6.7 to 8.4 ms after, and a `/health/live` probe saw a worst case of 1,061 ms (four probes: the loop was busy) before and 17 ms after.
- **Bug 2: the export.** Two defects. The route built the whole 300,000-line CSV as one string (11.4 MB) and sent it with one `send`, so every slow client holds its own copy (20 stalled clients: RSS 226.7 to 1,313.3 MB, about 54 MB each), and it **kept** each export in a module-level `Map` keyed by a user-supplied tag (30 distinct tags: heap floor 293.5 to 636.2 MB, about 11.4 MB per export, and unbounded). The fix streams 32 KiB chunks through `pipeline` (memory per client about the chunk size) and drops the cache: the data is deterministic, so "download again" is just another request. If a stored copy is a real requirement, store a bounded number of entries, or write the file to object storage and keep only a link.
- **The subtle wrong fix.** Replacing `res.send(csv)` with a `for await (...) res.write(chunk)` loop makes the response chunked and passes the "streamed" check, but ignores backpressure: with 20 stalled clients RSS still grew by 119 MB (about 5.9 MB per client). The stalled-reader check exists to catch exactly that. `pipeline` is the fix, not streaming syntax.
- **Why the checker uses 2 hammering clients and a 100 ms bystander limit.** A single Node thread queues the probe behind every request in flight. With 4 clients and an 8 ms handler a correct fix showed a `/health/live` p50 of 19.5 ms; the unfixed route stalls for hundreds of milliseconds. The 100 ms limit separates the two with room for a slower machine; your own budget (p99 lag under 50 ms) is checked by hand in step 6.
- **The budget Day 93 promised to settle.** Aim at event-loop lag p99 under 50 ms, alert when it stays above 100 ms (Day 81's paging threshold) for five minutes, and chart `eventLoopUtilization` next to it for saturation.
- **Write-up quality.** A good `lab12.md` has the same table before and after, one sentence on what each tool told you that the previous one could not (the load test said "slow", the probe said "blocks others", the profile said "this call", the post-GC readings said "this is retained"), and what you did not measure.

</details>

> I ran the checker against a stand-in Express server (Node 22.20 on Windows, Express 5.3) that mounts exactly the router above, started with `node --expose-gc`. **Planted version:** `8 passed, 5 failed, 1 skipped` (report median 524 ms; `/health/live` worst case 1,061 ms over 4 probes; the "streamed" check failed because the body was sent whole with `Content-Length: 11978712`; RSS +1,087 MB with 20 stalled readers; heap floor +343 MB over 30 exports). **Reference solution:** `21 passed, 0 failed, 0 skipped` on three runs, with stub write-ups for the documentation check (median 6.7 to 8.4 ms; bystander p50 about 10 ms and p99 15 to 18 ms with 2 hammering clients; RSS +1.7 MB and heap +0.1 MB). **A deliberately wrong fix** (a bare `res.write` loop that ignores backpressure) failed exactly one check, the stalled readers (+119 MB), and passed the other twelve. The first version of the checker used a 100,000-line export of 3.8 MB and did **not** catch that wrong fix (the whole file fits in kernel socket buffers); the export was enlarged to 300,000 lines to make the check meaningful, and the bystander check was loosened after a correct fix showed a p50 of 19.5 ms with 4 hammering clients. **Not run:** the checker against a real Stockroom, `--import tsx` startup, and the documentation checks against real write-ups (only stubs were used; they check existence, size and a few keywords, not quality).

## Self-assessment

- [ ] I can explain percentiles, the knee, closed-loop versus open-loop load and Little's law in two minutes without notes.
- [ ] I measured both routes before reading the code, wrote down a prediction for each, and recorded whether I was right.
- [ ] I can show, for the CPU bug, the load-test number, the bystander number and the profile line that pointed at the cause.
- [ ] I can show, for the memory bug, the post-GC floor before and after and say why a read without a forced GC would have misled me.
- [ ] I can explain why a `for await ... res.write` loop passes a "streamed" check and still fails with slow clients.
- [ ] The Lab 12 checker passes and `docs/perf/lab12.md` has the same table before and after for both bugs.
- [ ] I know which of the six Week 14 tools I would reach for first for: a slow route, an unrelated route getting slow, a growing RSS, a restart every six hours.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Day 99: scaling out](../week-15/day-099-scaling-out.md).
