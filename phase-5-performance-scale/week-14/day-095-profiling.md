# Day 95: Profiling: CPU profiles and flame graphs

**Day 95 · Phase 5: Performance and scale · Week 14 · Level: Senior**

## Goal

By the end of today you can:

- explain how a **sampling profiler** works, what **self time** and **total time** mean, and what a CPU profile cannot see (waiting, I/O);
- capture a CPU profile of a Node process three ways (`--cpu-prof`, Chrome DevTools over `--inspect`, the `inspector` module from inside the process) and read it as a table and as a flame graph;
- turn "this endpoint is slow" into a named function, fix it, and prove the improvement with the same measurement;
- say when **not** to trust a profile.

## Recall (10 min)

1. (Day 94) Why can a worker pool enforce a deadline on CPU work when a `setTimeout` on the main thread cannot?
2. (Day 93) What does `monitorEventLoopDelay` tell you, and what does it not tell you?
3. (Day 65) Why is `new RegExp(userInput)` a problem, apart from performance?

<details>
<summary>Answers</summary>

1. A worker is a separate thread, so the main thread's timer keeps running and can call `worker.terminate()`, which stops the thread even inside an infinite loop. A timer on the thread that is busy cannot fire until the work returns.
2. It records how late a repeating timer fires: that the loop was blocked and for how long (read p99 and max). It does not say what code was running; a profile does.
3. The user's characters become pattern syntax: metacharacters change what matches (or throw a `SyntaxError`, a 500), a hostile pattern can run for seconds (ReDoS), and the user can probe the data with it. Escape input, or avoid the regex.

</details>

## Concept (25 min)

> Run today on Node 22.20 on **Windows**, Express 5.3.0. The profiles below were captured from a real, deliberately slow endpoint with the `inspector` module and summarised by the script in the Code section. Interactive flame-graph viewers (Chrome DevTools, speedscope) were **not** driven from here; the folded-stack file the script writes is the input format they read.

### Measure, then profile, then change

Day 92 told you *that* something is slow, Day 93 whether the **event loop** is blocked. A profile answers the next question: **where does the CPU time go?** Do not guess. Developers' guesses about hot spots are wrong often enough that a rule of the trade is "never optimise before profiling": the slow part is usually a function nobody suspected, and the function everybody suspects is often 2% of the time.

The workflow is a loop: **reproduce under realistic load and data** → **profile** → change the biggest contributor → **measure again with the same test** → repeat until the budget is met. One change per round, so you know what helped.

### How a CPU profiler works

V8's profiler is **sampling**: a timer interrupts the thread every *interval* (default about 1 ms; configurable) and records the **current call stack**. After a few thousand samples, the number of samples in which a function appears is proportional to the time spent in it. It is cheap because it does not instrument your code: no extra statements, no change to inlining. The alternative, **instrumentation** (insert timing code around every function) has a much larger overhead and distorts the measurement. In my test, a 1 ms-interval profile taking 3 seconds of a 5-second load run made no visible difference: 1,200 req/s without it and 1,205 with it (one run each: the claim is "no large overhead", not "no overhead").

A profile is a tree of **call-frame nodes**, a list of **samples** (each one a node id) and a list of **time deltas** between samples. The file is JSON (a `.cpuprofile`):

```text
nodes:      [{ id, callFrame:{ functionName, url, lineNumber }, children:[ids] }, ...]
samples:    [nodeId, nodeId, ...]          one per tick
timeDeltas: [µs, µs, ...]                  time since the previous sample
```

Two numbers per function matter:

- **Self time**: samples where this function was the one *running* (the top of the stack). It is the function's own cost.
- **Total (inclusive) time**: samples where it was *anywhere* on the stack, including everything it called. It tells you which *request path* is expensive.

A function with high total and low self time is a dispatcher: look at what it calls. A function with high **self** time is where the CPU burns: that is the thing to change.

Special entries you will see: `(garbage collector)` (GC pauses: a high share means allocation pressure, Day 96), `(program)` (native work not attributed to JavaScript), `(idle)` (the loop waiting: not a cost), and native functions with no file (`Hash`, `digest`, `writev`: calls into C++).

### Reading a real profile

I planted two bugs in `GET /v1/products/summary`: an O(n²) de-duplication using `array.includes` inside a loop (3,000 products), and a per-row hash computed after a needless deep copy through `JSON.parse(JSON.stringify(...))` (500 rows). Under 4 concurrent clients, **180 requests per second, p99 35 ms**. A 3-second profile, summarised by self time:

```text
profile 3.03 s, 1835 samples
self time by function (top):
  70.0 %     2121 ms  uniqueSkusSlow server.ts:10
  11.0 %      333 ms  etagFor server.ts:16
   2.6 %       80 ms  (garbage collector)
   2.6 %       78 ms  Hash
   2.1 %       63 ms  summarise server.ts:20
   2.0 %       61 ms  stringify response.js:1026
   1.6 %       48 ms  digest
   0.9 %       28 ms  writev
```

One function owns 70% of the CPU: `uniqueSkusSlow`, the function nobody would have flagged in a code review of "just a helper". Four clients kept the single thread saturated for the whole 3.03-second window, so 70% of the samples is about 2.1 seconds of CPU in that one function. The second, `etagFor`, takes 11%, and its children (`Hash`, `digest`, `stringify`, the GC) add a few percent more. After replacing the array scan with a `Set` and removing the deep copy:

```text
                     req/s     p50    p99
before                 180     21 ms   35 ms
after                1,092      3 ms    7 ms     (six times the throughput)
profile after:   uniqueSkusSlow 18.7%  (now the Set version, 567 ms)  GC 10.5%  Hash 10.4%  stringify 9.4% ...
```

The profile **flattened**: the top entry fell from 70% to 19% and the remaining time is spread across things that are doing real work (hashing, serialising the response, the GC). A flat profile is the sign that you have removed the accident and are now paying the honest cost; further gains need a change of approach (cache the summary, return less, Day 51), not a micro-fix.

### Flame graphs

A **flame graph** draws the same sampled stacks as nested rectangles: the **x-axis is the share of samples** (*not* time passing, and the order of siblings is alphabetical, not chronological), the **y-axis is stack depth** with the entry point at the bottom. Width is what matters: a wide box is a function in many samples (total time); the **top edge** of a wide stack, a wide box with nothing narrower above it, is self time. You hunt for **wide plateaus at the top**.

Tools build one from the *folded stack* format, one line per distinct stack with the sample weight:

```text
(root);...;handleRequest layer.js:154;(anonymous) server.ts:29;summarise server.ts:20;uniqueSkusSlow server.ts:10 2121142
```

(the final number is microseconds here). That file is the input of `flamegraph.pl`, `inferno`, `speedscope` and similar; Chrome DevTools draws the same view from the `.cpuprofile` directly ("Performance" or the "JavaScript Profiler" panel: top-down tree, bottom-up list (self time), and a flame chart).

Three views, three questions: **Bottom-up** (self time, biggest first) answers "which function burns CPU"; **Top-down** (total time by call path) answers "which request path is costly"; the **flame graph** shows both at a glance and lets you see *who calls the hot function* (the same function can be cheap from one caller and expensive from another).

### Three ways to capture one

1. **`node --cpu-prof app.js`** writes a `CPU.<date>.<time>.<pid>.<tid>.<seq>.cpuprofile` when the process **exits normally** (my test produced `CPU.20261211.190228.36772.0.001.cpuprofile`). Options: `--cpu-prof-dir`, `--cpu-prof-name`, `--cpu-prof-interval` (microseconds; the default is documented as 1000). Good for scripts and tests; for a server you must make it exit gracefully (a hard kill writes nothing).
2. **`node --inspect`** and Chrome's `chrome://inspect` (DevTools attached to the process): start/stop a recording in the Profiler or Performance panel while you run load, and look at it interactively. Perfect on your laptop. In production never expose the inspector port to a network: it is remote code execution (bind to `127.0.0.1` and tunnel, or use method 3 behind authentication).
3. **The `inspector` module from inside the process**: `node:inspector/promises` `Session` with `Profiler.start` and `Profiler.stop` returns the same profile as JSON. A debug route that records for N seconds and returns it (shown below) is how teams profile a **running** service without restarting it. It must be authenticated, time-limited, single-flight, and disabled by default.

Others, not used in the course: `clinic` and `0x` (tools that wrap these), `node --prof` (the older V8 tick-processor log), `perf`/eBPF on Linux (system-wide, includes native code and the kernel). `--heap-prof` and heap snapshots come tomorrow.

### What a CPU profile cannot see

- **Waiting.** A request that takes 400 ms because it waits for the database has almost no CPU samples. For waiting, use **traces** (Day 82) and the database's own tools (`EXPLAIN`, Day 39). A CPU profile of an I/O-bound endpoint will show an idle loop and a few percent of framework code; that is the finding ("the CPU is not the problem").
- **Asynchronous causality.** Stacks are the *synchronous* stacks at the moment of the sample. After an `await` the continuation starts from a short stack (a promise reaction), so you do not see "the handler that awaited this"; time is attributed to the function that was running.
- **Inlined and optimised functions.** V8 may inline a small function into its caller; the time is attributed to the caller. The numbers are right in total but the names can surprise you.
- **Short runs and warm-up.** The first seconds include compilation and cold caches (Day 92: 20% slower). Profile a **steady state**, not start-up, unless start-up is the problem.
- **A profile of the wrong workload.** A profile taken with `limit=5` and 10 rows will not show the O(n²) that appears at 3,000. Use production-shaped data and the traffic mix that hurts.

### Source locations

Node's type stripping (Day 6) replaces type syntax with spaces, so line numbers in profiles match your `.ts` source: the profile above reports `server.ts:10`, which is the planted line. With a **compiled** build (`tsc` to `dist/*.js`) the profile names the JavaScript lines; source maps are used by `--enable-source-maps` for **stack traces**, and whether profile output is mapped is something to check on your version (> Verify: open a profile of your built output and see which file and line it names).

### Profiling safely in production

A profile contains function names and file paths (not request data), but a debug route that starts a profiler is still a **dangerous endpoint**: it adds overhead and, if reachable, lets anyone slow the service down. Rules: bind it to the internal port (Day 81's metrics port) or require an admin role; allow one profile at a time; cap the duration (for example 30 s); return the file, do not store it on a read-only container (Day 90); take it from **one** instance of several; and log who asked. The overhead at a 1 ms interval was not measurable in my test, but measure on your service before relying on it.

## Code (20 min)

### Capture a profile from inside the process

```ts
// src/lib/profiler.ts: capture a CPU profile of the running process for N seconds (non-production or behind auth only).
import { Session } from 'node:inspector/promises';

let busy = false;

export async function captureCpuProfile(seconds: number): Promise<unknown> {
  if (busy) throw new Error('a profile is already running');
  busy = true;
  const session = new Session();
  session.connect();
  try {
    await session.post('Profiler.enable');
    await session.post('Profiler.setSamplingInterval', { interval: 1000 });   // microseconds: one sample per ms
    await session.post('Profiler.start');
    await new Promise((resolve) => setTimeout(resolve, seconds * 1000));
    const { profile } = await session.post('Profiler.stop');
    return profile;
  } finally {
    session.disconnect();
    busy = false;
  }
}
```

### The slow endpoint (the planted bugs)

```ts
// the code under test (before the fix)
import express from 'express';
import { createHash } from 'node:crypto';
import { captureCpuProfile } from './lib/profiler.ts';

const app = express();
interface Product { id: number; sku: string; name: string; category: string; priceMinor: number }
const products: Product[] = Array.from({ length: 3000 }, (_, i) => ({
  id: i, sku: `SKU-${i % 2500}`, name: `Product ${i}`, category: `cat-${i % 40}`, priceMinor: 100 + (i % 977),
}));

// PLANTED BUG 1: O(n^2) de-duplication
function uniqueSkusSlow(list: Product[]): string[] {
  const seen: string[] = [];
  for (const p of list) if (!seen.includes(p.sku)) seen.push(p.sku);
  return seen;
}
// PLANTED BUG 2: a hash computed for every row on every request, with a needless deep copy first
function etagFor(p: Product): string {
  const copy = JSON.parse(JSON.stringify(p)) as Product;
  return createHash('sha1').update(JSON.stringify(copy)).digest('hex').slice(0, 12);
}
function summarise() {
  const skus = uniqueSkusSlow(products);
  const byCategory = new Map<string, number>();
  for (const p of products) byCategory.set(p.category, (byCategory.get(p.category) ?? 0) + p.priceMinor);
  const rows = products.slice(0, 500).map((p) => ({ ...p, etag: etagFor(p) }));
  return { distinctSkus: skus.length, categories: byCategory.size, rows };
}

app.get('/health', (_req, res) => res.json({ ok: true }));
app.get('/v1/products/summary', (_req, res) => { res.json(summarise()); });
app.get('/_debug/profile', async (req, res) => { res.json(await captureCpuProfile(Number(req.query.seconds ?? 5))); });
app.listen(3000, () => console.log('listening'));
```

The two fixes are `return [...new Set(list.map((p) => p.sku))];` and `createHash('sha1').update(`${p.id}|${p.sku}|${p.priceMinor}`)...` (hash the few fields that define the version, no deep copy).

### Summarise a profile and write folded stacks

```ts
// scripts/summarize-profile.ts <file.cpuprofile> [top]: self time by function, and folded stacks for flame-graph tools.
import { readFileSync, writeFileSync } from 'node:fs';

interface CallFrame { functionName: string; url: string; lineNumber: number }
interface Node { id: number; callFrame: CallFrame; children?: number[] }
interface Profile { nodes: Node[]; samples: number[]; timeDeltas: number[]; startTime: number; endTime: number }

const [, , file = 'profile.cpuprofile', topArg = '12'] = process.argv;
const profile = JSON.parse(readFileSync(file, 'utf8')) as Profile;
const byId = new Map(profile.nodes.map((n) => [n.id, n]));
const parent = new Map<number, number>();
for (const n of profile.nodes) for (const c of n.children ?? []) parent.set(c, n.id);

const label = (n: Node) => {
  const f = n.callFrame;
  const name = f.functionName || '(anonymous)';
  const where = f.url ? `${f.url.split(/[\\/]/).pop()}:${f.lineNumber + 1}` : '';
  return where ? `${name} ${where}` : name;
};

const selfUs = new Map<number, number>();
profile.samples.forEach((id, i) => selfUs.set(id, (selfUs.get(id) ?? 0) + (profile.timeDeltas[i] ?? 0)));
const total = [...selfUs.values()].reduce((a, b) => a + b, 0);

const bySelf = new Map<string, number>();
for (const [id, us] of selfUs) { const l = label(byId.get(id)!); bySelf.set(l, (bySelf.get(l) ?? 0) + us); }
console.log(`profile ${(profile.endTime - profile.startTime) / 1e6} s, ${profile.samples.length} samples`);
console.log('self time by function (top):');
for (const [l, us] of [...bySelf].sort((a, b) => b[1] - a[1]).slice(0, Number(topArg))) {
  console.log(`${((us / total) * 100).toFixed(1).padStart(6)} %  ${(us / 1000).toFixed(0).padStart(7)} ms  ${l}`);
}

// folded stacks: "root;caller;callee 1234" (microseconds): the input format of flamegraph.pl, speedscope, inferno
const folded = new Map<string, number>();
for (const [id, us] of selfUs) {
  const stack: string[] = [];
  for (let cur: number | undefined = id; cur !== undefined; cur = parent.get(cur)) stack.push(label(byId.get(cur)!));
  const key = stack.reverse().join(';');
  folded.set(key, (folded.get(key) ?? 0) + us);
}
writeFileSync(file.replace(/\.cpuprofile$/, '') + '.folded', [...folded].map(([k, v]) => `${k} ${v}`).join('\n'));
```

```text
$ node server.ts &
$ node scripts/bench.ts http://127.0.0.1:3000/v1/products/summary --connections 4 --seconds 5 --warmup 2 &   # load (Day 92)
$ curl -s "localhost:3000/_debug/profile?seconds=3" -o before.cpuprofile
$ node scripts/summarize-profile.ts before.cpuprofile 8
profile 3.030399 s, 1835 samples
self time by function (top):
  70.0 %     2121 ms  uniqueSkusSlow server.ts:10
  11.0 %      333 ms  etagFor server.ts:16
   2.6 %       80 ms  (garbage collector)
   ...
```

Both scripts type-check with `tsc --strict` and `erasableSyntaxOnly` and run with Node's type stripping. Load generator and server were on the same machine.

## Build (20 min)

**Goal:** profile a slow Stockroom route under load, name the hot function from the profile, fix it, and show the before and after.

**Steps**

1. Add `src/lib/profiler.ts` and a **guarded** route `GET /_debug/profile?seconds=` (manager/admin role or internal port only; `seconds` 1 to 30 via Zod; refuse when `NODE_ENV=production` unless an env flag is set; log the caller).
2. Add the planted endpoint to the products module as `GET /v1/products/summary` with the two bugs above, reading 3,000 seeded products (not hard-coded: load them once at start-up from the database into memory for this exercise).
3. Baseline it with Day 92's `scripts/bench.ts` (4 and 16 connections): throughput and p99. Predict **before profiling** which line is the hot spot; write the prediction down.
4. Capture a profile while the load runs; summarise it; open the `.cpuprofile` in Chrome DevTools (JavaScript Profiler → Load) and find `uniqueSkusSlow` in the bottom-up view. Was your prediction right?
5. Fix the biggest item only. Re-run the same load; profile again; record the new top five by self time. Then fix the second item and repeat. Keep a table of three rounds in `docs/perf/profile.md`.
6. Produce a flame graph: convert the `.folded` file with a viewer of your choice (speedscope or an `inferno`/`flamegraph.pl` build; not course tools) or inspect the `.cpuprofile` in DevTools' flame chart. Write two sentences describing the widest plateau and who calls it.
7. Add a regression guard: a unit test that `uniqueSkus` of 20,000 products finishes in under 100 ms (a coarse guard, not a benchmark; Day 76 warns against timing tests that flake: use a generous bound and a CI-stable data size).
8. Add `docs/perf/profiling-howto.md`: how to capture a profile in each of the three ways, with the safety rules for production.

**Acceptance criteria**

```bash
node scripts/bench.ts http://127.0.0.1:3000/v1/products/summary --connections 4 --seconds 5   # after the fixes: several times the baseline throughput, p99 lower
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/_debug/profile?seconds=3"             # 401/403 without credentials, 200 with
curl -s -H "Authorization: Bearer $ADMIN" "localhost:3000/_debug/profile?seconds=3" | jq '.nodes | length'   # a number > 0
node scripts/summarize-profile.ts after.cpuprofile 5      # the top entry's self time share is clearly lower than before the fix
test -f docs/perf/profile.md && grep -c "self" docs/perf/profile.md                 # at least 3
```

<details>
<summary>Solution notes</summary>

- **Typical results.** Replacing `includes` in a loop with a `Set` removes the quadratic term; the profile's top entry drops from the majority of the time to a modest share. The deep copy through JSON is a common cargo-cult: spreading or reading fields needs no copy, and hashing the fields that define the version is cheaper than hashing the whole serialised object.
- **If your prediction was wrong, that is the lesson.** Note which line you suspected and what the profile said.
- **Why one change per round.** If you change two things and the profile moves, you do not know which helped; and sometimes the second "fix" is within noise.
- **Compare profiles at the same load.** A profile at 4 connections and one at 16 are different mixes; changes in GC share especially depend on allocation rate.
- **Reading `(garbage collector)`.** A share above roughly 10% suggests allocation pressure: many short-lived objects (the copy, the spread in `map`). Day 96 covers it.
- **Where the time goes after the fixes.** Serialising the response (`stringify`) and the hash dominate; the next step is not a faster hash but caching the summary (Day 51) or a smaller response (field selection, Day 30).
- **A sample interval of 1 ms.** The default is 1 ms on this Node version as documented for `--cpu-prof-interval` (> Verify: on your version); a coarser interval misses short functions, a finer one raises overhead.
- **Never profile only on your laptop's debug build** of the code: use the production build and flags (`NODE_ENV=production`), or the profile includes work production does not do.
- **A route that only exists for profiling is itself a risk**: delete it or feature-flag it (Day 129) after the investigation.

</details>

## Pitfalls

- **Optimising from intuition** instead of from a profile, or optimising a function that is 2% of the time.
- **Profiling the wrong workload**: tiny data, one path, a cold process, or a laptop-only mix.
- **Reading total time as cost**: a dispatcher with high total time is not the problem; look for high **self** time.
- **Expecting a CPU profile to explain a slow request that waits**: it will not; use traces and database tools.
- **Changing several things at once**, then crediting the wrong change.
- **Leaving an unauthenticated profiler or `--inspect` port reachable**: both are denial-of-service or remote-code-execution holes.
- **Trusting percentages from very short profiles** (a few dozen samples) or with the load generator starving the server.
- **Micro-optimising the flat remainder** after the real hot spot is gone, instead of changing the design (cache, paginate, stream).
- **Ignoring `(garbage collector)`** at 10 to 20% of samples: it is an allocation problem, not a CPU one.
- **Forgetting that inlining moves time** to the caller and that names in optimised code can mislead.

## Interview corner

**1. [J] What is a profiler, and why use one instead of guessing?**
A tool that shows where a program spends its time. Guesses about hot spots are often wrong; a profile gives the actual functions by CPU time so you fix the biggest cost first. In my example one helper function was 70% of the CPU and nobody would have suspected it.
*Follow-up: what do you do after you fix it?* Measure again with the same test to confirm the gain, and profile again because the next hot spot becomes visible.

**2. [M] How does the V8 CPU profiler work and what is its overhead?**
It samples: a timer interrupts the thread at an interval (about 1 ms by default) and records the call stack; functions' sample counts are proportional to their time. Nothing is instrumented, so overhead is low; in my test a 1 ms interval was not measurable against a 5-second load run.
*Follow-up: what is the downside of sampling?* Very short functions can be missed with a coarse interval and short runs give noisy percentages.

**3. [M] Self time versus total time?**
Self time is time in the function's own code (it was the top of the stack); total time includes everything it called. High self time marks where the CPU burns; high total time marks an expensive path. A request handler has high total and low self.
*Follow-up: which view in DevTools shows self time?* The bottom-up view.

**4. [M] How do you read a flame graph?**
Width is the share of samples (not time order), height is stack depth with the entry point at the bottom. Look for wide boxes near the top that nothing narrower sits on: those are functions with large self time. Then follow the boxes below them to see who calls it.
*Follow-up: is the x-axis time?* No, siblings are usually sorted alphabetically; a flame *chart* (DevTools' timeline) is the one with time on the x-axis.

**5. [M] How would you profile a service running in production?**
Safely and briefly: an authenticated, internal-only debug route (or a tool attached through a tunnelled inspector) that starts the profiler for 10 to 30 seconds on one instance, single-flight, then returns the profile; analyse it offline. Never expose `--inspect` publicly: it is remote code execution.
*Follow-up: what if the slowness is not CPU?* Then the profile shows an idle loop; use traces and the database's `EXPLAIN` instead.

**6. [S] The API is slow but the CPU is at 20%. What does a CPU profile tell you?**
Probably "nothing is burning": the time is spent waiting on a database, another service, a lock, or a saturated pool. The profile confirms the CPU is not the bottleneck, which is a result. I would look at traces and pool/queue metrics, and at event-loop lag to rule out a different route blocking.
*Follow-up: and if the CPU is at 100% with a flat profile?* Then there is no single hot function; scale out (Day 99), reduce work per request through caching, or accept the cost.

**7. [S] What can mislead you in a profile?**
A profile of the wrong workload or a cold process; inlining (time attributed to the caller); async boundaries (the stack after an `await` is short, so causality is lost); native frames with no JavaScript context; sampling noise on short runs; and a profile that was taken while the machine was busy with something else, such as the load generator.
*Follow-up: how do you guard against it?* Repeat the profile under steady load, compare before and after at the same load, and check the conclusion with a benchmark of the fix.

## In a real codebase

This repository already follows the discipline of measuring before changing, with a purpose-built harness: [scripts/perf-golden.ts](../../../../scripts/perf-golden.ts) records per-call timings and the longest event-loop block, and its stored report ([.perf-golden/before-after.md](../../../../.perf-golden/before-after.md)) shows the effect of the earlier performance phases on named calls, for example the one-year unit-changes history going from a cold 16,044 ms to 3,746 ms and its worst event-loop block from 5,855 ms to 218 ms. Those are the figures a profile would have led to: a heavy synchronous load that was blocking the loop and then batched and yielding (`yielder()` in [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts)). What the repository does not contain is a **CPU profile** workflow: no `--cpu-prof`, no `inspector` usage in `src/` or the `package.json` scripts that I read (the `dev` and `start` scripts are `tsx watch --env-file=.env src/server.ts` and `node --env-file=.env dist/server.js`). Because production runs the **compiled** `dist/` output, a profile there would name JavaScript files and lines, so keep the source-map question above in mind. A pragmatic addition would be a script alongside `perf-golden.ts` that runs one case under `node --cpu-prof` (cases already run in their own process, so the profile is written on a normal exit) and prints the self-time table with `summarize-profile.ts`. I did not run any of this against the service.

## Further reading

- Node.js documentation, "Profiling Node.js applications" and the `--cpu-prof` options: https://nodejs.org/en/learn/getting-started/profiling and https://nodejs.org/api/cli.html#--cpu-prof
- Node.js documentation, `inspector` module (`Session`, `Profiler.start` / `Profiler.stop`): https://nodejs.org/api/inspector.html
- Brendan Gregg, "Flame Graphs" (how to read them, the folded-stack format): https://www.brendangregg.com/flamegraphs.html
- Chrome DevTools documentation, "Analyze runtime performance" (the Performance and JavaScript Profiler panels): https://developer.chrome.com/docs/devtools/performance

Next: [Day 96: memory and leaks](day-096-memory-and-leaks.md)
