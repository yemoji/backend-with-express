# Day 92: Measuring performance: load, percentiles, throughput

**Day 92 · Phase 5: Performance and scale · Week 14 · Level: Senior**

## Goal

By the end of today you can:

- explain why a performance claim without a **percentile, a load level and a method** is not a measurement, and read p50 / p90 / p99 / max correctly;
- run a repeatable load test with `autocannon`, find the **knee** where latency leaves the flat part of the curve, and say what the test did and did not measure;
- explain **coordinated omission** (the load generator that politely waits for a stalled server) and why percentiles cannot be averaged;
- write a baseline report for Stockroom that a later change can be compared with.

## Recall (10 min)

1. (Day 91) Why is "claim the date, then do the work" a fragile design for a scheduled job?
2. (Day 81) Why is a histogram preferred to an average for request latency, and what decides how accurate a percentile read from one is?
3. (Day 83) What is `keepAliveTimeout`, and which side of a load balancer must have the larger idle timeout?

<details>
<summary>Answers</summary>

1. If the process dies after the claim and before the work finishes, the date is marked done and the work never happens. Do the work idempotently first (or in one transaction with the claim) so that a re-run is safe.
2. An average hides the tail: one request in a hundred taking two seconds barely moves it. A histogram keeps the distribution, so you can read p95 and p99. The accuracy of a percentile read from a bucketed histogram is limited by the bucket boundaries around it (Day 81: wide buckets around the value you care about give a coarse answer).
3. The time an idle keep-alive connection is kept open waiting for the next request. The server's must be **longer** than the proxy's idle timeout, otherwise the proxy reuses a connection the server just closed and the client sees a 502.

</details>

## Concept (25 min)

> Run today on Node 22.20 on **Windows**, Express 5.3.0, `autocannon` 9.0.0, with the load generator and the server **on the same machine**. That shapes the numbers (see "Where the test lies to you"). Every figure below was measured in this session on this machine; none is a benchmark of Express in general. The shape of the curves is the lesson, not the values.

### A number needs a context

"The API does 10,000 requests per second" says nothing. A usable statement has five parts:

```text
endpoint + payload      GET /v1/products?limit=20
load shape              64 concurrent connections, closed loop, 10 s after a 5 s warm-up
environment             1 process, 1 core of a laptop, generator on the same machine
result                  8,298 req/s, p50 4 ms, p99 31 ms, max 89 ms, 0 errors
what was not covered    no database, no TLS, no network between client and server
```

If any part is missing you cannot repeat the test, so you cannot tell whether a change made things better.

### Three numbers that are related

For a system in steady state, **Little's law** ties them together: `L = λ × W`, the average number of requests in the system equals the arrival rate times the average time each spends there. With a closed-loop generator and `c` connections, each connection has exactly one request in flight, so `c = throughput × mean latency`. It is a **check on your own measurement**. On the `/v1/orders` route (a 20 ms timer) I measured 10 connections, a mean latency of 30.91 ms and 320 requests per second; `10 / 0.03091 = 324`. The two agree, so the generator and the server are not lying about each other. When they disagree, something is wrong with the test: an error counted as a response, a connection that stalled, a generator that is itself the bottleneck.

(The 20 ms timer produced a 31 ms mean here: on this Windows machine timers fire late by about 10 ms. I did not run it on Linux, where the coarse timer granularity is not expected; > Verify: on your OS. A reminder that "the same code" is not the same on every operating system.)

### Percentiles, and why the tail is the product

The p99 is the value that 99% of requests are faster than. If a page needs 20 API calls, the page is slow whenever *any* of them is, so a 1% tail per call becomes a `1 - 0.99^20 ≈ 18%` chance that a page load meets at least one slow call. **Tail latency is what users and upstream timeouts experience.** An average hides it, a median ignores it, and a max is one unlucky request. The usual set is p50 (typical), p90 and p99 (the tail), p99.9 and max (the outliers, read with suspicion), always with the **count** of samples: a p99.9 from 500 requests is just the 1 slowest one.

### Closed-loop vs open-loop: coordinated omission

`autocannon -c 10` opens 10 connections and, on each, sends the next request **when the previous response arrives**. This is a **closed loop**: a slow server slows the load down. Real traffic is an **open loop**: users arrive on their own schedule, whatever the server is doing.

The difference matters most for stalls. I made `/v1/spiky` block the event loop for 100 ms on every 50th request, and measured it twice:

```text
autocannon, 1 connection, closed loop    3,785 requests   p50 0 ms    p90 0 ms    p99 100 ms
open loop, 100 requests/s (my generator)   800 requests   p50 8.5 ms  p90 62.6 ms p99 105 ms   (latency from the time each request was due)
```

Why the closed loop looks so good: the generator sent one request, waited 100 ms for the stalled response, and sent the next. During those 100 ms it generated **no requests**, so the stall is counted once, as a single slow sample out of 3,785, even though the server was unavailable for 94% of the 8 seconds (75 stalls × 100 ms = 7.5 s). A real user arriving during a stall does not wait politely: about ten requests arrive at 100 requests per second in each 100 ms stall, and every one of them waits. That is **coordinated omission** (the term is Gil Tene's): the load generator and the server coordinate, so the generator omits the requests that would have exposed the problem.

Two ways to deal with it. Use an **open-loop** generator with a fixed arrival rate and measure latency from the **scheduled** send time (my `openloop.ts` below does both: "from actual send" p50 1.1 ms, "from intended send" p50 8.5 ms). Or use a tool that corrects for it: `autocannon` in its rate mode (`-R` / `overallRate`) records latencies with HdrHistogram's `recordValueWithExpectedInterval`, which **synthesizes** the samples the stall swallowed. I confirmed that in `lib/run.js` of 9.0.0; the expected interval it passes is `Math.ceil(1 / rate)`, which is 1 ms for any rate of 1 per second or more, so it is a crude correction, and `ignoreCoordinatedOmission: true` turns it off. Also note that its `-R` mode is **not** a fixed arrival schedule: from `lib/httpClient.js`, each connection still sends the next request when the previous response arrives, and just stops until the next one-second tick once it has sent `rate` requests in that second. It caps a closed loop; it does not turn it into an open loop. (`k6` has real open-loop executors such as `constant-arrival-rate`; I did not run k6 today. > Verify: executor names and options on your k6 version.)

### The knee, and the saturation curve

Increase the load step by step and plot throughput and p99 against concurrency. I ran `/v1/products` (a 200-item array, 20 returned, one process):

```text
connections   req/s    p50     p90     p99     p99.9    max
          1   10,298    0 ms    0 ms    0 ms     1 ms    4 ms
          4   10,772    0 ms    0 ms    2 ms     3 ms   11 ms
         16   10,298    1 ms    3 ms    8 ms    12 ms   25 ms
         64    8,407    4 ms   18 ms   36 ms    87 ms   95 ms
        256    3,427   68 ms   76 ms  358 ms   386 ms  390 ms
       1024    2,661  281 ms  304 ms 1415 ms  1439 ms 1441 ms
```

Read it in three zones. Up to about 16 connections throughput is **flat** at about 10,000 req/s (already reached by a single connection, because the single JavaScript thread, not the number of connections, is the limit) while latency starts to rise: extra connections add only **queueing**. Around 64 the p99 is ten times the p99 at 4; past 256 the system is **saturated** and **throughput falls**: the p50 is 68 ms for a handler that takes microseconds. That fall is partly the generator competing with the server for the same CPU (below) and partly the cost of managing hundreds of sockets. Either way the lesson is the one the table shows: **past the knee, more load makes everything slower, and adding offered load tells you nothing new.** Report the knee and the zone before it, not the largest number you saw.

For Node specifically, the single thread means that **one process saturates one core**; the throughput ceiling is `1 / CPU time per request`, so the way to raise it is to spend less CPU per request (Days 93-95, 103) or run more processes (Day 99). Waiting on a database or another service does not consume the thread, which is why `/v1/orders` (20 ms of waiting) reached only 320 req/s with 10 connections yet was still fast at p99 37 ms: its limit was the 10 connections, not the CPU. Which resource is the bottleneck decides what to fix.

### Percentiles cannot be averaged

Two instances behind a load balancer, one healthy and busy (9,000 requests, p99 19.9 ms), one with a slow dependency (1,000 requests, p99 366 ms). From simulated latencies:

```text
average of the two p99s       193.0 ms
p99 of all 10,000 requests    134.0 ms   (the truth)
max of the two p99s           366.1 ms
p99 from merged histograms    134        (hdr-histogram-js)
```

The average of percentiles is neither the real p99 nor an upper bound; it ignores how many requests each instance served. Correct options: **merge the underlying histograms** (sum bucket counts, then read the percentile) or keep the raw samples. This is why Day 81's histograms exist: Prometheus histograms add bucket counters across instances, and `histogram_quantile` is computed on the **summed** buckets. (Prometheus *summaries* compute quantiles per process and cannot be merged; this is the reason to prefer histograms for services behind a balancer.) The same rule applies inside one test: do not average p99s of ten runs; look at their spread.

### Where the test lies to you

| Source of error | Effect | Defence |
| --- | --- | --- |
| **Cold start / warm-up** | The JIT has not optimised the hot paths yet. On a fresh process the first second gave 8,364 req/s against about 10,600 steady (20% lower) | Discard a warm-up run (5-10 s); measure steady state; record cold start separately if it matters |
| **Generator on the same machine** | It takes CPU from the server; past the knee the generator's own load distorts results (the throughput fall above) | Run the generator on another machine; at least pin them to different cores and say so |
| **Loopback networking** | No latency, no packet loss, no TLS; the real network adds all three | Treat results as the server's own cost; test through the real path before capacity claims |
| **Closed loop** | Coordinated omission hides stalls | Open-loop generator or a corrected tool; compare with a server-side measurement |
| **Tiny data / hot caches** | 200 items fit in the CPU cache; production data does not | Production-shaped data (Day 39 used 100k movements) |
| **One run** | Noise: the same test on the same machine varied by a few percent between runs (the warm-up seconds above) | Repeat 3-5 times, report the spread; compare before/after with the same script |
| **Fixed single payload** | One URL tests one code path and one cache entry | A realistic mix: several routes, ids, query shapes |
| **Averaging percentiles** | Wrong numbers | Merge histograms |
| **Measuring the generator** | A busy generator reports its own queueing as server latency | Watch its CPU; if it is near 100%, the test is invalid |

On this Windows machine a related trap: a generator that schedules requests with `setTimeout` at a 0.5 ms spacing (2,000 requests per second) produced bursts and a **p99 of 235 ms against a server that answers in microseconds**; the timers are not that precise on Windows, so the generator sent the requests in clumps. I discarded that run, and so should you whenever the load generator cannot keep its own schedule (`autocannon` handles this better than a hand-written `setTimeout` loop). My open-loop script is trustworthy only at modest rates, which is why the demonstration above uses 100 per second.

### Server-side measurement

The load generator sees the client's view. You also need the server's: the Day 81 histogram `http_request_duration_seconds` (per route), `nodejs_eventloop_lag_*`, CPU, and RSS. When the client's p99 is high and the server's histogram is low, the time is spent **before the handler starts** (queueing in the accept backlog, a blocked event loop, a saturated connection pool, the load balancer) and Days 93 to 100 are about those. When both are high, the handler is slow.

### k6 and other tools

`autocannon` is a Node load generator: simple, scriptable, good for quick baselines of one endpoint. **k6** (a Go binary with scripts in JavaScript) offers scenarios, thresholds that fail a CI job (for example `p(95)<300`), open-loop arrival-rate executors and built-in result export. The choice is about the questions you ask, not the tool: a single hot endpoint, `autocannon`; a user journey with mixed requests and pass/fail budgets, k6. I did not install k6 today.

> Verify: k6 syntax (`options.thresholds`, `scenarios`, `executor: 'constant-arrival-rate'`) against the docs for the version you install; the `autocannon` facts above were read from 9.0.0.

## Code (20 min)

### The target

```ts
// lab/server.ts: a target to measure. Four routes, four behaviours.
import express from 'express';

const app = express();
const products = Array.from({ length: 200 }, (_, i) => ({
  id: i + 1, sku: `SKU-${i + 1}`, name: `Product ${i + 1}`, priceMinor: 100 + i, onHand: i % 17,
}));

app.get('/health/live', (_req, res) => res.json({ status: 'ok' }));

// pure CPU and memory work: how fast can one process answer?
app.get('/v1/products', (req, res) => {
  const limit = Math.min(Number(req.query.limit ?? 20), 100);
  res.json({ items: products.slice(0, limit) });
});

// waits ~20 ms (a stand-in for a database call): the event loop stays free while it waits
app.get('/v1/orders', async (_req, res) => {
  await new Promise((resolve) => setTimeout(resolve, 20));
  res.json({ items: products.slice(0, 5) });
});

// every 50th request blocks the event loop for 100 ms: a tail-latency generator
let counter = 0;
app.get('/v1/spiky', (_req, res) => {
  if (++counter % 50 === 0) {
    const end = Date.now() + 100;
    while (Date.now() < end); // busy loop: nothing else runs
  }
  res.json({ ok: true });
});

app.listen(Number(process.env.PORT ?? 3000), () => console.log('listening'));
```

Install: `npm i express autocannon` and `npm i -D typescript @types/node @types/express @types/autocannon`. Run: `node server.ts` (Node 22.18+ strips the types; otherwise `npx tsx server.ts`). Expected: `listening`, and `curl localhost:3000/v1/orders` returns `{"items":[...]}` after about 20 ms.

### A repeatable baseline script

```ts
// scripts/bench.ts: warm-up, then a ladder of connection counts, then a markdown table.
// usage: node scripts/bench.ts <url> [--connections 1,4,16,64] [--seconds 10] [--warmup 5]
import autocannon from 'autocannon';
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  allowPositionals: true,
  options: {
    connections: { type: 'string', default: '1,4,16,64,256' },
    seconds: { type: 'string', default: '10' },
    warmup: { type: 'string', default: '5' },
  },
});
const url = positionals[0] ?? 'http://127.0.0.1:3000/v1/products';
const ladder = values.connections.split(',').map(Number);
const seconds = Number(values.seconds);

async function run(connections: number, duration: number) {
  return autocannon({ url, connections, duration });
}

console.error(`warm-up: ${values.warmup}s at 10 connections (results discarded)`);
await run(10, Number(values.warmup));

console.log(`| connections | req/s | p50 ms | p90 ms | p99 ms | p99.9 ms | max ms | errors | non-2xx |`);
console.log(`| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |`);
for (const c of ladder) {
  const r = await run(c, seconds);
  const l = r.latency;
  console.log(
    `| ${c} | ${Math.round(r.requests.average)} | ${l.p50} | ${l.p90} | ${l.p99} | ${l.p99_9} | ${l.max} | ${r.errors + r.timeouts} | ${r.non2xx} |`,
  );
}
```

```text
$ node scripts/bench.ts http://127.0.0.1:3000/v1/products --connections 1,16,64 --seconds 3 --warmup 2
warm-up: 2s at 10 connections (results discarded)
| connections | req/s | p50 ms | p90 ms | p99 ms | p99.9 ms | max ms | errors | non-2xx |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 10412 | 0 | 0 | 0 | 1 | 3 | 0 | 0 |
| 16 | 10327 | 1 | 3 | 7 | 11 | 22 | 0 | 0 |
| 64 | 8298 | 4 | 18 | 31 | 83 | 89 | 0 | 0 |
```

On Git Bash for Windows, a command-line argument that starts with `/` is rewritten into a Windows path and `autocannon` then fails with `Invalid URL` and `C:/Program Files/Git/...` in the message. Pass a full `http://` URL as above, or set `MSYS_NO_PATHCONV=1`.

### An open-loop generator

```ts
// scripts/openloop.ts: requests start on a fixed schedule whatever the server is doing, and latency is reported
// from the moment a request was SENT and from the moment it was SUPPOSED to be sent.
// usage: node scripts/openloop.ts <url> <requestsPerSecond> <seconds>   (modest rates only, see the lesson)
import http from 'node:http';

const [, , url = 'http://127.0.0.1:3000/v1/products', rateArg = '100', secondsArg = '8'] = process.argv;
const target = new URL(url);
const rate = Number(rateArg);
const total = rate * Number(secondsArg);
const gapMs = 1000 / rate;
const agent = new http.Agent({ keepAlive: true, maxSockets: 256 });

const fromSend: number[] = [];
const fromSchedule: number[] = [];
let done = 0;
let failed = 0;
const t0 = performance.now();

function fire(i: number): void {
  const intended = t0 + i * gapMs;
  const sent = performance.now();
  const req = http.get(
    { host: target.hostname, port: target.port, path: target.pathname + target.search, agent },
    (res) => {
      res.resume();
      res.on('end', () => {
        const end = performance.now();
        if (res.statusCode !== undefined && res.statusCode < 400) {
          fromSend.push(end - sent);
          fromSchedule.push(end - intended);
        } else failed++;
        if (++done === total) report();
      });
    },
  );
  req.on('error', () => {
    failed++;
    if (++done === total) report();
  });
}

for (let i = 0; i < total; i++) {
  setTimeout(() => fire(i), Math.max(0, t0 + i * gapMs - performance.now()));
}

function pct(values: number[], p: number): number {
  const sorted = [...values].sort((a, b) => a - b);
  return sorted[Math.min(sorted.length - 1, Math.ceil((p / 100) * sorted.length) - 1)] ?? NaN;
}

function row(name: string, values: number[]): void {
  const f = (n: number) => n.toFixed(1);
  console.log(
    `${name.padEnd(20)} p50=${f(pct(values, 50))} p90=${f(pct(values, 90))} p99=${f(pct(values, 99))} max=${f(Math.max(...values))} ms`,
  );
}

function report(): void {
  console.log(`${target.pathname} open-loop ${rate}/s for ${secondsArg}s: ${total} scheduled, ${failed} failed`);
  row('from actual send', fromSend);
  row('from intended send', fromSchedule);
  agent.destroy();
}
```

```text
$ node scripts/openloop.ts http://127.0.0.1:3000/v1/spiky 100 6
/v1/spiky open-loop 100/s for 6s: 600 scheduled, 0 failed
from actual send     p50=1.1 p90=54.3 p99=101.1 max=105.5 ms
from intended send   p50=8.5 p90=61.7 p99=109.3 max=113.8 ms
```

Both scripts type-check with `tsc --strict` and `erasableSyntaxOnly`. The target and scripts type-check and run on the scratch folder used for today's numbers.

## Build (20 min)

**Goal:** a repeatable baseline of Stockroom's two main read paths with percentiles, a knee, and a written budget.

**Steps**

1. Add `scripts/bench.ts` and `scripts/openloop.ts` above to Stockroom (`npm i -D autocannon @types/autocannon`). Add an npm script `"bench": "node scripts/bench.ts"`.
2. Start Stockroom the way it runs for real: `NODE_ENV=production`, pino at `info`, the database and Redis from compose, **and the database filled with production-shaped data** (use the Day 39 seed of 100k movements and add a few thousand products and orders). Generator and server are on the same machine today; write that down.
3. Baseline `GET /v1/products?limit=20` and `GET /v1/orders?limit=20` (with a manager token for the second: `autocannon -H "authorization=Bearer $TOKEN"`, or add a `headers` option to `bench.ts`) with the ladder `1,4,16,64,256`. Keep the table. Run it three times and note the spread.
4. Mark the **knee** for each route: the last connection count where p99 is still within 3× the p99 at one connection. Write down the throughput there.
5. Run once with the cache from Lab 6 disabled and once enabled (`GET /v1/products/:id` repeated on one id), and compare p50 and p99. Note which of the two changed more.
6. Run the open-loop generator at half the throughput you found at the knee for 30 seconds, then compare its "from intended send" figures with the `autocannon` closed-loop numbers at a similar load. Explain any difference.
7. Cross-check with the server: on `:9464/metrics` (Day 81) read `http_request_duration_seconds` for the same route, and `nodejs_eventloop_lag_p99_seconds`. Does the server-side p99 match the client's? If not, where did the difference come from?
8. Write `docs/perf/baseline.md`: environment, data size, commands, the tables, the knee, the spread across three runs, what was **not** measured, and a **latency budget** per route (for example: `GET /v1/products` p99 under 50 ms at 16 connections).

**Acceptance criteria**

```bash
npm run bench -- http://127.0.0.1:3000/v1/products --connections 1,16,64 --seconds 5 --warmup 3
# prints a markdown table: non-2xx = 0, errors = 0 on every row
node scripts/openloop.ts http://127.0.0.1:3000/v1/products 100 10
# prints both latency lines, 0 failed
test -f docs/perf/baseline.md && grep -c "p99" docs/perf/baseline.md   # at least 3
curl -s localhost:9464/metrics | grep -c http_request_duration_seconds_bucket   # > 0
```

<details>
<summary>Solution notes</summary>

- **Warm up, then measure.** The first seconds include JIT compilation and cold caches (a 20% gap in my run). Discard them and say that you did.
- **Why the table has p99.9 and max.** They expose stalls (garbage collection, a blocked event loop). Read them next to the sample count; with `autocannon`'s `-d 10` at 10,000 req/s there are 100,000 samples, so the p99.9 rests on 100 slow ones.
- **Authentication in the benchmark.** If most requests are rejected with 401 you are measuring the rejection path. `non2xx` in the table catches it; keep it in every table.
- **Rate limiting in the way.** Day 67's limiter (and a login limit) will answer 429 to a load generator. Raise or disable it for the test environment, or you measure the limiter.
- **Expected shape.** A flat throughput until the single thread saturates; p99 rising before throughput falls. If throughput keeps rising with connections, the generator or a downstream resource (the pool, Day 100) was the limit instead.
- **Server-side versus client-side.** A client p99 well above the server's histogram means queueing before the handler. A blocked event loop (Day 93) does this: the clock that the metrics middleware uses starts only when the handler is reached.
- **Budgets.** Write them as `percentile at a load level`, and set them from what users need, then check the baseline against them. A budget with no load level cannot be tested.
- **k6 variant.** The same ladder as a k6 scenario with `thresholds: { http_req_duration: ['p(99)<50'] }` fails a CI job on regression; not run today.

</details>

## Pitfalls

- **Quoting an average**, or a single number without percentile, load level, environment and duration.
- **Averaging percentiles** across instances, runs or time windows instead of merging histograms.
- **Closed-loop tests presented as capacity**: a stall counted once while many users would have waited (coordinated omission).
- **No warm-up**, or reporting the first run after a restart.
- **A generator that is the bottleneck** (same machine, near 100% CPU, or a hand-written timer loop at a high rate) and a result that is really the generator's.
- **Testing a trivial dataset**, one URL, one cached entry; benchmarking a route that returns 401, 404 or 429 and calling the number "throughput".
- **Reading past the knee**: the largest req/s from a run where latency was already ten times higher.
- **Optimising before measuring**, and "fixing" what the profile does not show (Day 95).
- **Comparing runs made on different machines, data sizes or code paths**, then crediting the change under test.
- **Only the client's view**: no server-side histogram, so queueing before the handler is invisible.

## Interview corner

**1. [J] What does p99 latency mean, and why not just report the average?**
99% of requests complete faster than that value; the slowest 1% are slower. The average hides the tail, and the tail is what users and upstream timeouts experience. I report p50, p90 and p99 with the load level and sample count.
*Follow-up: why does a 1% tail matter more than it sounds?* A page that makes 20 calls meets at least one slow call in about 18% of loads (`1 - 0.99^20`).

**2. [M] How do you load-test an endpoint?**
Fix the question first (capacity, regression, a latency budget). Use production-shaped data, warm up, run a ladder of concurrency, record throughput and percentiles with error counts, repeat several times, and watch the server's own metrics (CPU, event-loop lag, pool use). Report the knee and write down what was not covered: network, TLS, the generator's location.
*Follow-up: which tool?* `autocannon` for a quick single-endpoint baseline, k6 for scenarios and pass/fail thresholds in CI.

**3. [M] What is the "knee" in a load test?**
The load level where latency starts to grow quickly while throughput stops growing. Below it extra concurrency is nearly free; above it requests only queue, and throughput can even fall. Capacity statements should be made at or below the knee, with a margin.
*Follow-up: why does throughput fall past it?* Queueing and per-connection overhead consume CPU, and on a shared machine the generator competes with the server.

**4. [S] What is coordinated omission?**
A closed-loop load generator waits for each response before sending the next request, so when the server stalls it stops generating the requests that would have waited. The stall is counted as one slow sample instead of many. The measured tail is far better than real users see. In my test, 94% of the run was stalled but p50 and p90 were 0 ms in the closed loop; an open-loop run with the latency taken from the scheduled time gave p50 8.5 ms and p90 62.6 ms.
*Follow-up: how do you avoid it?* An open-loop arrival schedule with latency measured from the intended time, or a tool that corrects it (HdrHistogram's expected-interval recording); then compare with server-side histograms.

**5. [S] Why can't you average p99 values from several instances?**
A percentile is a position in a distribution, not an additive quantity. The average of two p99s ignores how many requests each instance served: in my example it gave 193 ms against a true 134 ms. Merge the histograms (sum bucket counts) and read the percentile of the merged distribution, which is what Prometheus does with histogram buckets.
*Follow-up: why do Prometheus summaries not allow it?* They compute quantiles inside each process, so only the final numbers are available and cannot be merged.

**6. [S] State Little's law and use it in a test.**
`L = λW`: the mean number of requests in the system equals the arrival rate times the mean time in the system. With `c` closed-loop connections, `throughput ≈ c / mean latency`. I use it as a sanity check: 10 connections at a 30.9 ms mean should give about 324 req/s, and I measured 320. A big gap means the test is broken.
*Follow-up: what does it tell you about capacity?* For a given latency target and concurrency limit it bounds the throughput, so cutting latency (CPU per request) raises the ceiling.

**7. [S] Your service does 10k req/s locally but only 2k in staging at the same CPU. What do you check?**
First that the tests are comparable: data size and shape, TLS, network distance, the generator's location, warm-up. Then the resources that differ: connection pool limits and the database's latency (waiting does not use CPU but limits concurrency), logging volume and destination, middleware that is on in staging only (auth, rate limits), container CPU quota and memory limit, and Node's thread pool. Compare server-side histograms and event-loop lag in both to see where the time goes.
*Follow-up: what would convince you it is the generator?* Its CPU near 100%, or the same result when I run it from a second machine.

## In a real codebase

This repository already has a measurement harness whose design follows today's rules: [scripts/perf-golden.ts](../../../../scripts/perf-golden.ts). It is a local dev tool (not part of the service) that calls the services directly and serializes the result as the controller would. Its header explains the decisions: every case runs **in its own process** so "cold" really means an empty in-process cache; it can repeat each case and report the **median** (not one run); it records the longest **event-loop block** with `monitorEventLoopDelay` next to the duration; it freezes `new Date()` so the freshness verdict does not change the output; and the same run **diffs the response body** against a stored baseline, so a speed-up that changes an answer is caught. The stored `.perf-golden/before-after.md` reports cold and warm times separately, with the block length for each, and the gap between the cold and warm columns (for example the first-load of the unit-changes history at several seconds against about 150 ms warm) is the shape the in-process caching of this service creates; the right thing to quote for such a service is both. What it does **not** do is load: it measures one caller at a time, so it cannot show a knee, queueing or contention for the shared event loop. For that you would add an `autocannon` run against the HTTP port with the warm-up that `cache-warmup.ts` performs, and record p99 next to the event-loop block. I read the script and the report; I did not run them (they need the local database).

## Further reading

- autocannon, README (options: `connections`, `duration`, `overallRate`, `ignoreCoordinatedOmission`): https://github.com/mcollina/autocannon
- Gil Tene, "How NOT to Measure Latency" (coordinated omission): https://www.youtube.com/watch?v=lJ8ydIuPFeU
- HdrHistogram documentation (recording with an expected interval, merging): https://hdrhistogram.org/
- Grafana k6, "Open and closed models" and scenario executors: https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/

Next: [Day 93: blocking the event loop](day-093-blocking-the-event-loop.md)
