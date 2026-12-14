# Day 93: Blocking the event loop: detection and causes

**Day 93 · Phase 5: Performance and scale · Week 14 · Level: Senior**

## Goal

By the end of today you can:

- explain, from the single-thread model, why one slow synchronous operation delays **every** request, including a health check that does no work;
- measure event-loop delay with `monitorEventLoopDelay` and utilization with `eventLoopUtilization()`, and know what each can and cannot tell you;
- recognise the common causes (large JSON, synchronous crypto, catastrophic regular expressions, synchronous I/O, accidental O(n²) loops) and estimate their cost;
- find and fix a planted blocking bug in Stockroom's search route.

## Recall (10 min)

1. (Day 92) What is coordinated omission, and which kind of load generator suffers from it?
2. (Day 85) What does a worker's *stalled job* have to do with the event loop?
3. (Day 4) Which work in Node runs on the libuv thread pool and which on the main thread?

<details>
<summary>Answers</summary>

1. A load generator that waits for each response before sending the next request stops generating load while the server stalls, so the stall is counted once instead of for every request that would have waited. Closed-loop tools (a fixed number of connections, each sending when the previous response arrives) suffer from it.
2. BullMQ marks a job stalled when its worker stops renewing the lock; the renewal is a timer on the same event loop. A handler that blocks the loop for longer than the lock duration lets the lock expire and the job is picked up by another worker while the first is still running it (Day 85).
3. Main thread: your JavaScript, `JSON.parse`/`stringify`, regular expressions, the callbacks of everything. Thread pool (4 threads by default): file system calls, DNS `lookup`, `crypto.pbkdf2`/`scrypt`/`randomBytes` and `zlib`. Network sockets use the OS's readiness mechanism (epoll/IOCP), not the pool.

</details>

## Concept (25 min)

> Run today on Node 22.20 on **Windows**, Express 5.3.0, generator and server on the same machine. Timings are from this machine and will differ on yours; the ratios and the shapes are what to learn. Where something is from documentation and not from a run, it is marked.

### One thread, so one slow thing is everyone's problem

Day 4 showed the structure: one JavaScript thread runs your code and the callbacks of every connection. While a synchronous function runs, **nothing else runs**: no other request's handler, no timer, no accepted connection, no response being written for a request whose handler already finished. A request that blocks for 300 ms makes every other request that arrives in that window wait up to 300 ms, **regardless of what the other request does**.

I measured it. A server with a `/health` route that returns `{ok:true}` and a few "innocent" routes. One client called the route under test in a loop; a second asked `/health` every 20 ms:

```text
route under load           /health p50    /health p99    /health max    event-loop delay (mean / p99)
/health only                  0.5 ms         2.5 ms         11.2 ms         11.5 / 22.9 ms
/bad/json  (stringify 200k items)   39.2 ms        76.3 ms        76.3 ms         34.7 / 68.0 ms
/bad/hash  (pbkdf2Sync 600k)        43.3 ms        79.2 ms        79.2 ms         65.0 / 75.7 ms
/bad/regex (^(a+)+$ on 26 a's + !)  257.3 ms      288.1 ms       288.1 ms        219.4 / 303.0 ms   (repeat: 258 / 290 / 290 ms)
/good/hash (async pbkdf2 600k)       0.9 ms         1.9 ms        16.1 ms         15.9 / 21.9 ms
```

A health check that does nothing took 40 to 260 ms while a neighbour blocked the loop, and returned to 1 ms when the **same hash** was computed on the thread pool. (The baseline event-loop delay of 11.5 ms on an idle server is not lag: the histogram includes its own 10 ms sampling interval on this Node version; read values *above* the resolution. > Verify: that the sampling interval is part of the recorded value on your Node version; compare with an idle process.)

The slowness shows up as latency for unrelated routes, and in a load test as a **tail that grows with load** even though the CPU is not at 100%: requests wait, they do not compute. That is why the symptom ("p99 is bad but nothing in the handler is slow") sends people to the database when the cause is in-process.

### What blocks: a cost table

I timed the operations that tend to appear in handlers. Each is one synchronous call; "blocks" means no other JavaScript ran meanwhile.

| Operation | Size | Time blocked |
| --- | --- | --- |
| `JSON.stringify` | 10,000 small objects | 2.1 ms |
| `JSON.stringify` | 100,000 objects (9 MB) | 25.7 ms |
| `JSON.stringify` | 500,000 objects | 130 ms |
| `JSON.parse` | 9 MB | 69.9 ms |
| `JSON.parse` | 46.6 MB | 335.8 ms |
| `pbkdf2Sync`, 100k iterations, sha256 | any | 11.7 ms |
| `pbkdf2Sync`, 600k iterations, sha256 | any | about 65-70 ms |
| `scryptSync`, default cost | any | 38.0 ms |
| `gzipSync` | 5.4 MB of repetitive text | 14.3 ms |
| `readFileSync` | 50 MB | 19.9 ms (this machine, the file in the OS cache; a cold disk is slower) |
| regex `/^(a+)+$/` against `aaaa…!` | 22 / 24 / 26 / 28 characters | 20 / 74 / 290 / 1,171 ms |

Three observations. **Size matters linearly** (stringify and parse scale with the data) so the same code is harmless on a 1,000-item test and a stall in production: a limit on the input or the result is a performance feature. **Cost per call times arrival rate is the load**: 65 ms of blocking at 10 requests per second is 65% of the thread, and the tail is already unacceptable. **Regex time can grow exponentially**: each extra character doubled the time, so a short, hostile string costs seconds.

### ReDoS: when the pattern, not the data size, is the problem

Backtracking regular-expression engines (V8's Irregexp is one) try alternatives one at a time. A pattern with **nested quantifiers over overlapping input** such as `(a+)+$`, `(.*a){20}` or `(\w+\s?)*$` can have exponentially many ways to match a string that almost matches, and the engine tries them all before failing. 26 characters of input cost 290 ms; 30 would cost about 4.6 s (by the doubling observed; 28 measured 1.17 s). This is a **denial-of-service** from a single request: it is also OWASP's "ReDoS". Defences, in order of preference:

1. **Do not build a regex from user input** and do not use a regex where `includes`, `startsWith`, a parser or the database would do. `new RegExp(req.query.q)` also lets the user inject metacharacters.
2. **Bound the input** before any pattern runs (length caps from Zod, Day 31) so even a bad pattern has a small `n`.
3. **Rewrite the pattern** so alternatives cannot overlap (`^a+$` instead of `^(a+)+$`); review with a tool that detects super-linear patterns.
4. Use a **linear-time engine** such as RE2 (not a course library; mentioned only).
5. Move the work **off the request path** with a worker and a time limit (Day 94).

A `try/catch` or a timeout on the *request* does not stop a regex that is already running: the thread is busy and the timer cannot even fire (Day 5).

### Large JSON, and why `res.json` can be the culprit

`res.json(obj)` runs `JSON.stringify` on the main thread, and `express.json()` runs `JSON.parse` on it. Both are linear in the size and cannot be interrupted. The cure is almost never a faster stringify: it is **less data**: pagination (Day 30), field selection, a limit on the body size (Day 22 and 67), and **streaming** the large results as NDJSON or CSV in chunks (Days 55 and 97). If you must build a big value, build it in pieces that yield to the loop between chunks (Day 94).

### Synchronous APIs: `*Sync` is a blocking decision

`readFileSync`, `writeFileSync`, `execSync`, `pbkdf2Sync`, `scryptSync`, `gzipSync`, `existsSync`, `child_process.spawnSync`: acceptable at **start-up** (read config, load a schema) and in scripts; a defect inside a request handler. The asynchronous versions run on the thread pool, which has **4 threads by default** (`UV_THREADPOOL_SIZE`), shared by `fs`, `dns.lookup`, `crypto` and `zlib`. I measured the effect of that limit on asynchronous `pbkdf2` (600k iterations, one run each):

```text
parallel async pbkdf2     total time      with UV_THREADPOOL_SIZE=8
 1                          67 ms
 2                         137 ms
 4                         177 ms
 8                         350 ms             160 ms
16                         575 ms             294 ms
```

Past 4 concurrent calls, extra work **queues** behind the pool: eight hashes take about twice as long as four, and doubling the pool halves it again. So the pool fixes the *event loop* but is itself a finite resource: a login endpoint that hashes with `argon2` or `pbkdf2` can exhaust the pool and make unrelated `fs` or `dns` calls wait. (Native addons such as `argon2` and `bcrypt` normally queue their work on this same pool, so they compete with the rest; > Verify: in the source of the package version you use, then size and measure, Day 57.) Cap concurrency of heavy work with a queue or semaphore.

### Detecting it: three instruments

**1. `monitorEventLoopDelay`** (`node:perf_hooks`): a histogram of how late a repeating timer fires. A timer is due every `resolution` ms; if the loop is busy it fires late, and the lateness is recorded. This is the standard production signal: it needs no instrumentation of your code and catches any cause. Read **p99 and max**, not the mean. Reset it per scrape. Limits: it is a *sample* (it can miss a short block between ticks), it tells you **that** the loop was blocked and **how long**, not **by what**.

```ts
// src/lib/loop-monitor.ts
import { monitorEventLoopDelay } from 'node:perf_hooks';

const h = monitorEventLoopDelay({ resolution: 10 }); // sampling timer every 10 ms
h.enable();

export function snapshotLoopDelay(reset = true) {
  const ms = (ns: number) => Math.round(ns / 1e4) / 100; // nanoseconds to milliseconds, 2 decimals
  const s = { min: ms(h.min), mean: ms(h.mean), p50: ms(h.percentile(50)), p99: ms(h.percentile(99)), max: ms(h.max), samples: h.count };
  if (reset) h.reset();
  return s;
}
```

**2. `performance.eventLoopUtilization()`**: the fraction of time the loop was **not idle** (0 to 1) between two readings. It answers "how close to saturation are we?" and is cheap. In a small test (generator in the same process, so the absolute numbers are rough): 20 requests per second of no work gave 0.03, 50 per second at 5 ms of CPU each gave 0.21, a higher rate gave 0.40. Utilization is the **capacity** view (the single thread's headroom: Day 92's knee), delay is the **latency** view (who is being kept waiting). A loop at 85% utilization has little headroom even when delay looks fine.

**3. Profiles and `--cpu-prof`** (Day 95): to find **which function** blocks. Delay says there is a problem; a CPU profile names it. A cheap middle step: time the synchronous part of a suspect handler with `performance.now()` and log when it exceeds 20 ms.

Prom-client's default metrics (Day 81) already export `nodejs_eventloop_lag_*` (its own sampler; it also exports the min/max/mean/stddev and p50/p90/p99 of a `monitorEventLoopDelay` histogram), so you may not need your own; what matters is that you **alert on p99 lag** (Day 81 paged at 100 ms; a 50 ms budget is a reasonable target to *aim* at, Day 98) and chart it next to request latency.

### Accidentally quadratic work

The last common family needs no special API: an O(n²) loop over a list that grew. `array.includes` inside `array.filter`, building a string with `+=` in a loop over a large array, deduplicating with nested loops, an `Array.prototype.sort` with an expensive comparator, spreading an array into an accumulator in `reduce` (`[...acc, x]`: copying the whole array each step). On 1,000 items it is invisible; on 100,000 items it is ten thousand times worse. The fixes are standard (a `Set` or `Map` for membership, `push` in a loop, a join). The detection is the same loop-delay signal plus a profile.

### Fixing blocking work: a decision order

1. **Do less**: limit input and output, paginate, select fields, cache the result (Day 51).
2. **Use the database or the OS**: filtering and sorting belong in SQL with an index (Day 39), not in a JavaScript array.
3. **Use the async API** where one exists (`pbkdf2`, `readFile`, `zlib.gzip`).
4. **Break the work into chunks** that yield to the event loop (Day 94: `setImmediate`).
5. **Move CPU-bound work to another thread or process**: `worker_threads` (Day 94), a job queue (Day 85), another service.

## Code (20 min)

### The loop monitor and a lag probe

`loop-monitor.ts` above, plus a small debug route and a probe that measures what a *bystander* experiences:

```ts
// src/app.ts (excerpt, non-production only)
import { snapshotLoopDelay } from './lib/loop-monitor.ts';
if (process.env.NODE_ENV !== 'production') {
  app.get('/_debug/loop', (_req, res) => res.json(snapshotLoopDelay()));
}
```

```ts
// scripts/lag-probe.ts: while one client hammers a route, another asks /health every 20 ms.
// usage: node scripts/lag-probe.ts <path-to-hammer> <seconds>
import http from 'node:http';

const [, , hammer = '/health', secs = '6'] = process.argv;
const agent = new http.Agent({ keepAlive: true, maxSockets: 64 });
const get = (path: string) =>
  new Promise<number>((resolve) => {
    const t = performance.now();
    http
      .get({ host: '127.0.0.1', port: 3000, path, agent }, (r) => {
        r.resume();
        r.on('end', () => resolve(performance.now() - t));
      })
      .on('error', () => resolve(NaN));
  });

const end = Date.now() + Number(secs) * 1000;
const hammerer = (async () => { while (Date.now() < end) await get(hammer); })();
const healthTimes: number[] = [];
const prober = (async () => {
  while (Date.now() < end) {
    healthTimes.push(await get('/health'));
    await new Promise((r) => setTimeout(r, 20));
  }
})();
await Promise.all([hammerer, prober]);

const s = healthTimes.filter(Number.isFinite).sort((a, b) => a - b);
const p = (q: number) => s[Math.min(s.length - 1, Math.ceil((q / 100) * s.length) - 1)]!.toFixed(1);
const loop = await (await fetch('http://127.0.0.1:3000/_debug/loop')).json();
console.log(`${hammer.slice(0, 22).padEnd(22)} /health during load: n=${s.length} p50=${p(50)} p99=${p(99)} max=${s.at(-1)!.toFixed(1)} ms | loop delay ${JSON.stringify(loop)}`);
agent.destroy();
```

```text
$ node scripts/lag-probe.ts /health 4
/health                /health during load: n=199 p50=0.5 p99=2.5 max=11.2 ms | loop delay {"min":9.14,"mean":11.47,"p50":10.04,"p99":22.94,"max":32.26,"samples":521}
$ node scripts/lag-probe.ts /bad/hash 6
/bad/hash              /health during load: n=84 p50=43.3 p99=79.2 max=79.2 ms | loop delay {"min":9.75,"mean":65.04,"p50":71.37,"p99":75.69,"max":75.76,"samples":95}
```

### The four routes

```ts
// the routes behind the table above
import { pbkdf2, pbkdf2Sync } from 'node:crypto';
import { promisify } from 'node:util';
const pbkdf2Async = promisify(pbkdf2);
const catalog = Array.from({ length: 200_000 }, (_, i) => ({ id: i, sku: `SKU-${i}`, name: `Product ${i}`, priceMinor: i }));

app.get('/bad/json', (_req, res) => { res.type('json').send(JSON.stringify(catalog)); });
app.get('/bad/hash', (_req, res) => { res.json({ h: pbkdf2Sync('pw', 'salt', 600_000, 32, 'sha256').toString('hex') }); });
app.get('/bad/regex', (req, res) => { res.json({ ok: /^(a+)+$/.test(String(req.query.s ?? '')) }); });
app.get('/good/hash', async (_req, res) => { res.json({ h: (await pbkdf2Async('pw', 'salt', 600_000, 32, 'sha256')).toString('hex') }); });
```

All of this type-checks with `tsc --strict` and runs with Node's type stripping. (A single first run of the regex probe showed one 4-second block that I could not reproduce in two repeats; the table reports the repeats. Treat one-off spikes on a developer machine with suspicion: anything else running can cause them.)

## Build (20 min)

**Goal:** plant a realistic blocking bug in Stockroom's search, detect it from the outside, and fix it.

**Steps**

1. Add `src/lib/loop-monitor.ts` and the `/_debug/loop` route (non-production only); add `scripts/lag-probe.ts`. If Day 81's `/metrics` is up, also confirm `nodejs_eventloop_lag_p99_seconds` is there.
2. Plant the bug. Add `GET /v1/search?q=` to the products module with this "reasonable-looking" implementation, which loads every product and filters in JavaScript:

   ```ts
   // BAD on purpose: builds a regex from user input, loads and sorts everything, serialises everything
   const all = await repo.listAll();                         // every product (seed 50,000 of them)
   const re = new RegExp(`(${q.split(/\s+/).join('|')})+`, 'i');
   const hits = all.filter((p) => re.test(`${p.name} ${p.sku}`)).sort((a, b) => a.name.localeCompare(b.name));
   res.json({ items: hits });
   ```

3. Seed 50,000 products (a script from Day 39 is enough). Measure the **bystander**: `node scripts/lag-probe.ts "/v1/search?q=bolt" 10`. Record `/health` p50/p99/max and the loop delay.
4. Attack it: `GET /v1/search?q=` with a long repeated token (`aaaa…` 30 characters long, or `(a+)+`-style input) and note what the probe shows. Why is a 500 ms request timeout (Day 83) useless against this?
5. Fix it in three layers: (a) Zod: `q` is 1 to 64 characters (Day 31); (b) no `RegExp` from user input: escape or avoid, and filter in SQL (`name ILIKE $1 OR sku ILIKE $1` with an escaped pattern, or a trigram index if you added one) with `LIMIT 50` and `ORDER BY name`; (c) never `listAll`.
6. Re-run the probe and the attack. Record before and after in `docs/perf/search.md`: `/health` p99 and the loop-delay p99 for each.
7. Add an alert rule to `docs/perf/` text: event-loop lag p99 over 50 ms for 5 minutes. Which two other signals would you chart next to it?
8. Add one unit test: the search service rejects a 65-character query with a `VALIDATION_ERROR` (Day 72 style), and a test that a query containing `(` or `.` is treated as plain text.

**Acceptance criteria**

```bash
node scripts/lag-probe.ts "/v1/search?q=bolt" 10        # after the fix: /health p99 under 50 ms, loop delay p99 under 50 ms
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/v1/search?q=$(printf 'a%.0s' $(seq 1 65))"   # 422 (too long)
curl -s -o /dev/null -w '%{time_total}\n' "localhost:3000/v1/search?q=$(printf 'a%.0s' $(seq 1 64))"  # well under 100 ms
curl -s "localhost:3000/v1/search?q=(bolt" | jq '.items | length'    # a number, not a 500: parentheses are literal text
test -f docs/perf/search.md                                            # before and after numbers recorded
```

<details>
<summary>Solution notes</summary>

- **Why the `RegExp` is wrong twice.** The pattern `(a|b)+` built from words has nested quantification only over alternatives, so it is not necessarily exponential for normal words, but a user can send `a a a a a …` or characters like `(`, `[`, `*` that throw `SyntaxError` (a 500 unless handled) or change the meaning. Never put user input into a pattern without escaping; better, do not use a regex.
- **Why filtering in JavaScript is the real bug.** Even with a safe pattern, loading 50,000 rows, matching, sorting with `localeCompare` and serialising them blocks the loop proportionally to the table size, and the memory (Day 96) grows with it. The database does the same work with an index, off the process.
- **Escaping for `ILIKE`.** `%` and `_` are wildcards: escape them (`\%`, `\_`) in the parameter and add `ESCAPE '\'`, or use `position(lower($1) in lower(name)) > 0`. Pass the value as a **parameter** (Day 43), not by concatenation.
- **Expected numbers.** Before: `/health` p99 in the tens to hundreds of ms and a loop-delay p99 well above 50 ms while the search is hammered. After: a few ms. Your absolute values will differ; the order-of-magnitude gap is the evidence.
- **Why a request timeout cannot help.** A timer needs the event loop to fire. While a synchronous regex runs, the timeout callback is waiting in the same queue (Day 5). Only a separate thread or process can be killed on time (Day 94).
- **`eventLoopUtilization` as the alert for saturation.** Alert at, say, 0.8 for ten minutes: it is the "we need more instances" signal, where lag p99 is the "users are being hurt" signal.
- **Do not catch it with `setTimeout` inside the handler.** Same reason.

</details>

## Pitfalls

- **Doing "small" CPU work per request that scales with data**: sorting, filtering, mapping, `JSON.stringify` on whatever the table grows to.
- **`*Sync` calls in request paths**, especially `readFileSync` per request and `pbkdf2Sync`/`scryptSync` in login.
- **Building a `RegExp` from user input**, or using nested quantifiers on input you do not control; no input length limit.
- **Using the mean** of event-loop delay: it hides the stalls; use p99 and max, reset per scrape.
- **Believing a request timeout bounds a CPU-bound handler.**
- **Treating the thread pool as infinite**: 4 threads shared by `fs`, DNS lookup, `crypto`, `zlib`.
- **Measuring blocking with a load test only**: use a bystander route, the loop-delay histogram, and utilization.
- **Fixing the symptom with more instances** while one request type still stalls each of them.
- **Logging large objects synchronously** (a synchronous logger that stringifies a big payload per request).
- **Forgetting that `await` does not yield for CPU work**: an `await` on an already-resolved promise continues in the microtask queue, so a long loop around awaits can still starve the macrotask queue (Day 5).

## Interview corner

**1. [J] Why is Node fast at I/O but bad at CPU-heavy work?**
JavaScript runs on one thread and I/O is asynchronous: while a request waits for the database the thread serves others. CPU work does not wait, it occupies the thread, so every other request is delayed until it finishes.
*Follow-up: what do you do with CPU-heavy work?* Reduce it, move it to the database or a worker thread, or a queue (Days 94 and 85).

**2. [M] How would you detect that the event loop is being blocked in production?**
Event-loop delay (`monitorEventLoopDelay`, or prom-client's lag metrics) with p99 and max alerted, plus `eventLoopUtilization` for saturation, and request latency that grows for *unrelated* routes. Then a CPU profile to find the function.
*Follow-up: what does the delay histogram not tell you?* What caused it. It records lateness, not the code that was running.

**3. [M] Name five operations that block the event loop.**
Large `JSON.parse`/`stringify`, synchronous crypto (`pbkdf2Sync`, `scryptSync`), catastrophic regular expressions, synchronous file system or `execSync` calls, and O(n²) loops over large collections. Also sorting or transforming big arrays in memory.
*Follow-up: which of them can a user trigger from outside?* Large bodies, a hostile regex input, and any endpoint that returns an unbounded result.

**4. [M] What is ReDoS and how do you defend against it?**
A denial of service where a crafted input makes a backtracking regex take exponential time. In my test `^(a+)+$` took 290 ms for 26 characters and 1.2 s for 28. Defend by not building patterns from user input, capping input length, rewriting patterns to avoid nested quantifiers over overlapping input, using a linear-time engine, or running the match in a worker with a deadline.
*Follow-up: why doesn't a timeout save you?* The timer callback cannot run while the regex is executing on the only thread.

**5. [M] `pbkdf2Sync` versus `pbkdf2`: what is the difference and is the async one unlimited?**
The sync version computes on the main thread and blocks everything; the async one runs on the libuv thread pool, so the loop stays free. The pool has 4 threads by default, so more than four concurrent hashes queue (I measured eight taking about twice as long as four), and the pool is shared with `fs` and DNS.
*Follow-up: how do you tune it?* `UV_THREADPOOL_SIZE`, set before the process starts, and a concurrency limit on heavy work.

**6. [S] p99 latency is high but CPU is at 40% and every handler's own timing looks fine. Where do you look?**
At in-process queueing: event-loop delay p99/max and utilization, GC pauses, a blocked loop caused by a different route, a saturated connection pool or thread pool, and the accept backlog. Handler timers start when the handler runs, so they miss the time requests wait before it. Compare the client's latency with the server-side histogram: the gap is queueing.
*Follow-up: how would you find the blocker?* Correlate lag spikes with request logs and take a CPU profile during load (Day 95).

**7. [S] You must generate a 50 MB JSON report. How do you do it without hurting other requests?**
Do not build and stringify one object. Stream it (NDJSON or chunked JSON) from a database cursor with backpressure (Days 55 and 97), or generate it in a worker/job and hand the client a file (Days 85 and 87). If it must be built in-process, process in chunks and yield between them.
*Follow-up: what are the limits of chunking?* It bounds each stall but total CPU is unchanged; under load, a separate thread or process is the only way to keep the main thread's capacity.

## In a real codebase

The repository is written with this problem in mind. [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) exports a `yielder()` that heavy loops await between items, and `CLAUDE.md` states the rule in two places: "Prisma parses a response in one synchronous step, so large reads go in batches ... and a loop that can run more than ~50 ms awaits `yielder()`", and the fund-history load of "all funds" is "queried 75 funds at a time". The helper itself is 18 lines: it keeps a 20 ms time slice (`SLICE_MS`) and, only when the slice is used up, returns a promise resolved from `setImmediate`, so a loop that awaits it every iteration costs almost nothing when it is fast and hands the loop back to pending I/O and timers when it is not. That is the "chunking with `setImmediate`" of Day 94, already in production code, and the same order of magnitude as the 50 ms event-loop budget this lesson uses. The measurement harness in [scripts/perf-golden.ts](../../../../scripts/perf-golden.ts) records the **longest event-loop block** per call with `monitorEventLoopDelay` (the `.perf-golden/before-after.md` columns "block") and the work of the earlier performance phases brought cold-path blocks such as 5,855 ms down to 218 ms for the one-year unit-changes history. What I did not find is a production-facing loop-lag alert: a search of `package.json` and `src/` finds no `prom-client`, no `monitorEventLoopDelay` outside `scripts/` and no `/metrics` route, so the lag signal exists only in the local harness. Adding `monitorEventLoopDelay` (or prom-client's default metrics) behind a protected port, as in Day 81, would let the 50 ms rule be watched in production and not only measured offline. I read these files; the harness was not run.

## Further reading

- Node.js documentation, `perf_hooks.monitorEventLoopDelay` and `performance.eventLoopUtilization`: https://nodejs.org/api/perf_hooks.html
- Node.js, "Don't Block the Event Loop (or the Worker Pool)": https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
- OWASP, "Regular expression Denial of Service (ReDoS)": https://owasp.org/www-community/attacks/Regular_expression_Denial_of_Service_-_ReDoS

Next: [Day 94: offloading CPU](day-094-offloading-cpu.md)
