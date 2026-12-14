# Day 96: Memory: the V8 heap, garbage collection, and finding leaks

**Day 96 · Phase 5: Performance and scale · Week 14 · Level: Senior**

## Goal

By the end of today you can:

- split a Node process's memory into **heap, external and native** parts, and read `process.memoryUsage()` and the GC trace without confusing them;
- explain **generational garbage collection** (scavenge and mark-compact) and why a tight heap shows up as latency before it shows up as a crash;
- tell a **leak** from normal heap growth, using readings taken after a forced collection;
- find a leak with **two heap snapshots and a diff**, fix it with a bounded cache, and prove the fix.

## Recall (10 min)

1. (Day 95) What is the difference between self time and total time in a CPU profile, and which one points at the function to fix?
2. (Day 90) What exit code and message does a V8 out-of-memory leave, and can `process.on('exit')` or `try/catch` handle it?
3. (Day 8) What causes a listener leak on an `EventEmitter`, and what warning does Node print?

<details>
<summary>Answers</summary>

1. Self time is time spent in the function's own code; total time includes everything it called. High self time points at the function that burns CPU.
2. Exit code 134 with `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory`. It is an abort: the `exit` handler did not run and `try/catch` caught nothing (Day 90 run).
3. Adding listeners (for example one per request or connection) without removing them; every listener keeps its closure alive. Node warns `MaxListenersExceededWarning: Possible EventEmitter memory leak detected` after more than 10 listeners for one event.

</details>

## Concept (25 min)

> Run today on Node 22.20 on **Windows**, Express 5.3.0, with `--expose-gc` for the readings. All figures were measured in this session; the shapes matter, not the exact megabytes.

### Where a process's memory is

`process.memoryUsage()` returns several numbers that people confuse:

| Field | Meaning |
| --- | --- |
| `rss` | resident set size: everything the process holds in RAM (heap, code, stacks, native libraries, buffers) |
| `heapTotal` | memory V8 has reserved for the JavaScript heap |
| `heapUsed` | the part of it holding live (and not yet collected) objects |
| `external` | memory of C++ objects tied to JS objects, mostly `Buffer`s and `ArrayBuffer`s |
| `arrayBuffers` | the part of `external` that is `ArrayBuffer`/`Buffer` data |

`rss` is what the container limit (Day 90) sees; `heapUsed` is what *your objects* cost. They differ by V8's spare reservation, by external memory and by native code. In my idle test process: `rss` 59 MB, `heapTotal` 20 MB, `heapUsed` 11 MB, `external` 8 MB.

V8 splits the heap into spaces (`v8.getHeapSpaceStatistics()`): **new space** (small, a few MB; where objects are born), **old space** (objects that survived), **large-object space** (very big arrays/strings), **code space**. In the leaking process below, old space was 104.5 MB of used memory while new space held 0.1 MB: leaks live in the old space.

### Garbage collection, generationally

V8 assumes most objects die young. So it collects the two generations differently:

- **Scavenge** (minor GC): copies the survivors of the small new space; frequent and short. In `--trace-gc` output of a small server under load, 20 scavenges of about 0.2 to 0.5 ms each (`Scavenge 9.6 (11.1) -> 8.9 (11.6) MB, ... 0.23 ms`) and 3 mark-compacts of about 0.8 ms.
- **Mark-compact** (major GC): finds everything reachable from the roots (globals, the stack, active closures), frees the rest, and compacts. Most of the marking runs incrementally and on helper threads, but it still costs time proportional to the **live heap**. A 2 GB live heap is slower to mark than a 50 MB one.

An object is **garbage** when it is *unreachable*. A **leak** is the opposite situation: objects the program no longer needs that are still **reachable** (from a global, a long-lived cache, a listener, a closure), so the collector is correct not to free them. Garbage collection cannot fix a leak; it is working as designed.

Memory pressure shows up as **latency first** (Day 90: 44% of time in GC near the limit against 22%), then as the crash. Watch `nodejs_gc_duration_seconds` next to the event-loop lag (Day 81).

### Leak or just a big heap?

`heapUsed` normally **rises and falls** (a sawtooth) as garbage accumulates and is collected, and can plateau at a large number because V8 does not collect until it must. So a rising `rss` or `heapUsed` is not proof of a leak. The test is: **the value after a forced garbage collection, across time under steady load.** With `node --expose-gc`, `global.gc()` runs a full collection; read `heapUsed` right after it. A leak is a **staircase**: every round of load leaves the post-GC floor higher. I planted an unbounded cache keyed by user input (the search term) and sent distinct terms in rounds of 10,000 requests:

```text
requests so far    heapUsed after GC    heapTotal    rss      cache entries
0                       10.8 MB          19.9 MB     59 MB          0
10,000                  27.7 MB          73.0 MB    130 MB     10,000
20,000                  47.8 MB         138.7 MB    182 MB     20,000
30,000                  67.5 MB         212.5 MB    257 MB     30,000
40,000                  88.0 MB         235.9 MB    281 MB     40,000
50,000                 108.3 MB         192.9 MB    381 MB     50,000
```

Linear growth of about 2 MB per 1,000 entries (about 2 KB per cached result of 20 small objects), **after GC**. The same server with a bounded cache:

```text
requests so far    heapUsed after GC    rss      cache entries
10,000                   9.7 MB       119 MB        1,000
20,000                   9.7 MB       121 MB        1,000
30,000                   9.8 MB       122 MB        1,000
40,000                   9.8 MB       123 MB        1,000
```

A flat floor. (RSS first jumped from 59 to 119 MB because V8 reserved memory while warming up, then stayed flat: that is not a leak.) A first run of mine showed a flat 9.3 MB floor with 10,000 cache entries: the planted cache was storing empty results, so nothing was retained. A leak needs something to retain; and the lesson is to check that your reproduction really leaks before you debug it.

### Where leaks come from

1. **Unbounded in-process caches and maps** keyed by input (user ids, query strings, URLs). The commonest cause by far.
2. **Listeners and subscriptions** never removed: one per request or per SSE/WebSocket connection (Day 8; Days 107-108).
3. **Closures** that capture a large object (a request, a buffer) and are kept alive by a timer, a callback list or a promise that never settles.
4. **Timers and intervals** never cleared (`setInterval` in a request path).
5. **Global arrays used as logs or queues** that only grow (an in-memory audit trail, a retry list).
6. **Per-request data stored on long-lived objects**: a module-level `Map` of `req`/`res`, a context store (Day 79) kept after the request.
7. **Slices that retain a large parent**: a small `Buffer` or string slice can keep a huge allocation alive.
8. **Native or external memory**: `Buffer`s, streams not destroyed, a native addon. These do not appear in `heapUsed`, so check `external` and `rss` too; a heap snapshot will not show them well.

### Finding it: three heap snapshots, or two and a diff

A **heap snapshot** is a dump of every live object and the references between them, written by `v8.writeHeapSnapshot()` (or `--heapsnapshot-near-heap-limit`, Day 90, or Chrome DevTools). The technique:

1. Reach steady state, force a GC, take **snapshot A**.
2. Run a known amount of the suspect load (10,000 distinct requests).
3. Force a GC, take **snapshot B**.
4. **Compare** B with A (DevTools' "Comparison" view, or the script below): the constructors whose *count* grew by about the number of requests are your leak.

My diff of 10,000 more requests on the leaking server:

```text
delta count   delta KB   constructor
     210000       9766   object:Object
      10001       1719   array:(object elements)
      10000        313   string:(string)
      10000        313   object:Array
      10000        156   number:heap number
```

Ten thousand more requests gave exactly 10,000 more arrays, 10,000 more strings (the keys) and **210,000 more objects: 21 per cache entry** (20 hit objects and the entry wrapper). The count is proportional to the request count, so the leak is a per-request retention, and the shape (an entry holding 20 objects) matches the cache. Then, in DevTools' **Retainers** panel, you follow the chain from one leaked object to the root that holds it (`cache` → `Map` → entry → hits). Two terms matter there: **shallow size** (the object itself) and **retained size** (what would be freed if it were deleted); sort by retained size to find the owner.

**Costs and cautions.** Taking a snapshot **blocks the process**: 4.8 seconds for a 108 MB heap on this machine, and the files were 178 MB and 221 MB (about twice the heap). On a big heap it can take much longer and need extra memory, enough to push a container over its limit (Day 90). So take them on **one instance taken out of the load balancer** (or a reproduction), not casually in production. `--heapsnapshot-signal=SIGUSR2` writes one on a signal on POSIX systems (> Verify: availability on your Node and OS; signals are not delivered like this on Windows). A lighter first step is a **sampling heap profile** (`--heap-prof` or the inspector's `HeapProfiler.startSampling`), which shows which *call sites* allocate the memory that is still alive, at low overhead (not run today; > Verify: option names).

### Fixing: bound everything that grows

The fix is almost always a **bound**: a maximum number of entries (or bytes), a TTL, an eviction policy, or no cache at all. The simplest in-process LRU uses a `Map` (it keeps insertion order): delete and re-insert on read to refresh recency, delete the first key when over the limit. That is the class in the Code section. For results shared by several instances or too big for the heap, use Redis with a TTL (Days 51 and 53). Every other family above has its own cure: remove listeners (`once`, or `off` on close), clear timers, store identifiers instead of whole objects, copy a small slice out of a large buffer.

Not every in-process store needs the same bound: this repository weighs entries by **rows** and bounds total weight (see "In a real codebase"), which is better than counting entries when entries differ by orders of magnitude in size.

## Code (20 min)

### The leak, the fix and the readings

```ts
// the search route under test: LEAK=1 (default) uses the unbounded Map, LEAK=0 the bounded cache
import express from 'express';
import v8 from 'node:v8';

const app = express();
const LEAK = process.env.LEAK !== '0';

interface Hit { id: number; sku: string; name: string; score: number; q: string }
const catalog = Array.from({ length: 500 }, (_, i) => ({ id: i, sku: `SKU-${i}`, name: `Product number ${i}` }));
function search(q: string): Hit[] {
  return catalog.slice(0, 20).map((p) => ({ ...p, score: q.length, q }));
}

// PLANTED LEAK: an unbounded cache keyed by user input
const cache = new Map<string, { at: number; hits: Hit[] }>();

// FIX: a bounded cache (insertion-ordered Map used as an LRU) with a TTL
class BoundedCache<V> {
  private map = new Map<string, { at: number; value: V }>();
  private max: number;
  private ttlMs: number;
  constructor(max: number, ttlMs: number) { this.max = max; this.ttlMs = ttlMs; }
  get(key: string): V | undefined {
    const e = this.map.get(key);
    if (!e) return undefined;
    if (Date.now() - e.at > this.ttlMs) { this.map.delete(key); return undefined; }
    this.map.delete(key); this.map.set(key, e);          // refresh recency
    return e.value;
  }
  set(key: string, value: V): void {
    this.map.delete(key); this.map.set(key, { at: Date.now(), value });
    if (this.map.size > this.max) this.map.delete(this.map.keys().next().value as string);   // evict the least recently used
  }
  get size() { return this.map.size; }
}
const bounded = new BoundedCache<Hit[]>(1000, 60_000);

app.get('/v1/search', (req, res) => {
  const q = String(req.query.q ?? '').slice(0, 64);
  if (LEAK) {
    let e = cache.get(q);
    if (!e) { e = { at: Date.now(), hits: search(q) }; cache.set(q, e); }
    res.json(e.hits);
  } else {
    let hits = bounded.get(q);
    if (!hits) { hits = search(q); bounded.set(q, hits); }
    res.json(hits);
  }
});

// debug routes (non-production only): readings after a forced GC, and a heap snapshot
app.get('/debug/mem', (req, res) => {
  if (req.query.gc && globalThis.gc) globalThis.gc();          // needs: node --expose-gc
  const m = process.memoryUsage();
  const mb = (n: number) => Math.round((n / 1048576) * 10) / 10;
  res.json({ rss: mb(m.rss), heapTotal: mb(m.heapTotal), heapUsed: mb(m.heapUsed), external: mb(m.external), arrayBuffers: mb(m.arrayBuffers), cacheSize: LEAK ? cache.size : bounded.size });
});
app.get('/debug/snapshot', (_req, res) => { if (globalThis.gc) globalThis.gc(); res.json({ file: v8.writeHeapSnapshot() }); });
app.listen(3000, () => console.log('listening'));
```

```ts
// scripts/load.ts <requests> <concurrency> <offset>: distinct query strings, like real users typing different searches
const [, , nArg = '20000', cArg = '16', offArg = '0'] = process.argv;
const n = Number(nArg), c = Number(cArg), off = Number(offArg);
let next = 0, done = 0;
async function worker() {
  while (true) {
    const i = next++;
    if (i >= n) return;
    const res = await fetch(`http://127.0.0.1:3000/v1/search?q=${encodeURIComponent('term-' + (off + i))}`);
    await res.arrayBuffer();
    done++;
  }
}
await Promise.all(Array.from({ length: c }, worker));
console.log('requests done', done);
```

Run: `node --expose-gc server.ts`, then `node scripts/load.ts 10000 16 0`, then `curl "localhost:3000/debug/mem?gc=1"`; repeat with offsets 10000, 20000, ... (the offset keeps every term new; with the same terms the cache would stop growing, which is exactly what happened in my first, wrong, run).

### Diffing two snapshots

```ts
// scripts/snapshot-diff.ts <a.heapsnapshot> <b.heapsnapshot> [top]: which constructors grew between two snapshots.
import { readFileSync } from 'node:fs';

interface Snap { snapshot: { meta: { node_fields: string[]; node_types: (string | string[])[] } }; nodes: number[]; strings: string[] }

function summarise(file: string): Map<string, { count: number; bytes: number }> {
  const s = JSON.parse(readFileSync(file, 'utf8')) as Snap;
  const fields = s.snapshot.meta.node_fields;
  const stride = fields.length;
  const iType = fields.indexOf('type'), iName = fields.indexOf('name'), iSize = fields.indexOf('self_size');
  const typeNames = s.snapshot.meta.node_types[iType] as string[];
  const out = new Map<string, { count: number; bytes: number }>();
  for (let i = 0; i < s.nodes.length; i += stride) {
    const type = typeNames[s.nodes[i + iType]!]!;
    if (type === 'hidden' || type === 'synthetic') continue;
    const name = type === 'string' || type === 'concatenated string' || type === 'sliced string' ? '(string)' : s.strings[s.nodes[i + iName]!]!.slice(0, 40);
    const key = `${type}:${name}`;
    const e = out.get(key) ?? { count: 0, bytes: 0 };
    e.count++; e.bytes += s.nodes[i + iSize]!;
    out.set(key, e);
  }
  return out;
}

const [, , fileA, fileB, topArg = '10'] = process.argv;
const a = summarise(fileA!), b = summarise(fileB!);
const rows = [...b].map(([key, e]) => ({ key, dCount: e.count - (a.get(key)?.count ?? 0), dKB: (e.bytes - (a.get(key)?.bytes ?? 0)) / 1024 }));
rows.sort((x, y) => y.dKB - x.dKB);
console.log('delta count   delta KB   constructor');
for (const r of rows.slice(0, Number(topArg))) console.log(`${String(r.dCount).padStart(11)} ${r.dKB.toFixed(0).padStart(10)}   ${r.key}`);
```

Run it with `node --max-old-space-size=6000 scripts/snapshot-diff.ts a.heapsnapshot b.heapsnapshot 8`: parsing a 200 MB snapshot as one JSON string needs a big heap (it took about 3 seconds here with the limit raised). The script reads the snapshot's `node_fields` metadata instead of assuming the field layout, since the layout can change between V8 versions. It groups by type and name only; DevTools additionally gives retainers and retained sizes, which this script does not.

Both scripts and the server type-check with `tsc --strict` and `erasableSyntaxOnly` and run with Node's type stripping.

## Build (20 min)

**Goal:** detect a planted memory leak in Stockroom from the outside, locate it with a snapshot diff, fix it, and prove the floor is flat.

**Steps**

1. Add the debug routes (`/_debug/mem`, `/_debug/snapshot`, non-production only, or guarded as on Day 95) and run Stockroom with `node --expose-gc`.
2. Plant the leak: in the products module add `GET /v1/products/search-cached?q=` that stores each distinct `q` and its result in a module-level `Map` (like the `cache` above), without limits.
3. Detect from outside: chart `nodejs_heap_size_used_bytes` and `process_resident_memory_bytes` (Day 81) while `scripts/load.ts` runs in rounds of 10,000 distinct terms; record the **post-GC** `heapUsed` after each round in a table (as above). Decide: leak or not?
4. Snapshot A, one more round, snapshot B; run `scripts/snapshot-diff.ts`. Which constructor's count grew by about 10,000 per round? Open both files in Chrome DevTools (Memory panel, Comparison view) and follow one leaked object's **retainers** back to the `Map`.
5. Measure the cost of a snapshot: time the `/_debug/snapshot` request and the file size. Write down why you would not do this on a production instance behind a load balancer without draining it first.
6. Fix with a bounded cache (the `BoundedCache` above, 1,000 entries, 60 s TTL), or remove the cache, or move it to Redis with a TTL (Day 51). Repeat step 3 and record the flat floor.
7. Second leak (listener): in the Day 8 `EventEmitter` store, make each request to `GET /v1/stream/stock-test` add a listener and forget to remove it on `close`. Reproduce the `MaxListenersExceededWarning`, then fix with `req.on('close', () => store.off(...))`.
8. Write `docs/perf/memory.md`: the staircase table before, the flat table after, the snapshot diff, and the alert you would add (RSS above 85% of the container limit for 10 minutes, and post-GC heap rising for 6 hours).

**Acceptance criteria**

```bash
curl -s "localhost:3000/_debug/mem?gc=1" | jq .heapUsed          # record; after 4 rounds of 10,000 distinct terms it must be within 10% of the first reading
node --max-old-space-size=6000 scripts/snapshot-diff.ts a.heapsnapshot b.heapsnapshot 5   # before the fix, a count delta close to 10000 appears
curl -s "localhost:3000/_debug/mem?gc=1" | jq .cacheSize          # <= 1000 after the fix
grep -c "MaxListenersExceededWarning" server.log                  # 0 after the listener fix
test -f docs/perf/memory.md
```

<details>
<summary>Solution notes</summary>

- **Floor, not peak.** Always read `heapUsed` after `gc()`. A reading without a forced collection includes garbage and misleads in both directions.
- **Why `heapTotal` and `rss` are higher than the floor.** V8 keeps spare pages and the OS may not take memory back at once. In my fixed run RSS plateaued at 123 MB with a 9.8 MB floor: the plateau is fine; a staircase is not.
- **Distinct keys are the trigger.** A cache keyed by a bounded set (product ids of a 500-row catalog) cannot grow past that set; a cache keyed by free text can. That is why unbounded caches pass tests and fail in production.
- **Interpreting the diff.** A constructor whose count grows by N per N requests is retained per request. If the growing constructor is generic (`Object`, `Array`, `(string)`), look at the retainers: the root is what matters, not the type.
- **The listener leak.** Each request registers a closure that captures `res`; 11 of them trigger Node's warning; the real cost is that every closure keeps its response object alive. `off` in `close` (or `once`) fixes both.
- **A snapshot of a nearly full heap** can need as much memory again as the heap; take it before the limit, or let `--heapsnapshot-near-heap-limit` do it with the Day 90 cautions.
- **Not in the heap.** If `heapUsed` is flat and `rss` or `external` grows, the leak is in Buffers, streams not destroyed (Day 10) or a native addon; snapshots will not explain it.
- **Choosing a bound.** Count entries when entries are similar in size, weigh them (rows, bytes) when they are not; add a TTL so stale data leaves even when traffic stops.

</details>

## Pitfalls

- **Judging a leak by `rss` or by a single `heapUsed` reading** without a forced GC and without repeating the load.
- **Reproducing with the same keys** (or with data that never retains anything) and concluding "no leak".
- **Unbounded `Map`/object caches keyed by user input**, request-scoped data stored in module-level structures, listeners added per request.
- **Raising `--max-old-space-size` to "fix" a leak**: it postpones the crash and makes garbage collection slower.
- **Taking heap snapshots casually in production**: they pause the process for seconds, write files twice the heap size and may need extra memory.
- **Ignoring `external`**: Buffers and streams leak outside the heap.
- **Caching without a TTL or a size bound** "because Redis/Map is fast".
- **Not alerting on the post-GC floor** or on RSS against the container limit, so the first signal is a restart.
- **Holding large objects in closures** that outlive the request (timers, callback lists, promises that never settle).
- **Debugging in a debug build with different flags** than production.

## Interview corner

**1. [J] What is garbage collection and why does Node need it?**
Automatic freeing of memory for objects that are no longer reachable. JavaScript has no manual free, so V8 periodically finds unreachable objects and reclaims them.
*Follow-up: can you have a memory leak in a garbage-collected language?* Yes: objects that are still reachable but no longer needed, for example items in a global cache, are never freed.

**2. [M] How does V8's garbage collector work at a high level?**
It is generational: new objects go to a small young space collected often by a fast scavenge that copies survivors; objects that survive move to the old space, collected by mark-compact, which marks everything reachable from the roots and frees the rest, partly incrementally and concurrently. Cost grows with the live heap.
*Follow-up: why does a nearly full heap hurt latency?* The collector runs more often and works harder, so a growing share of time goes to GC; I saw the effect before any crash on Day 90.

**3. [M] How do you tell a leak from normal memory growth?**
Look at the heap after a forced garbage collection across repeated rounds of the same load. A leak is a staircase: the post-GC floor rises each round (in my test about 2 MB per 1,000 cache entries). A plateau or a sawtooth with a flat floor is normal: V8 does not collect until it has to.
*Follow-up: what do you do if RSS grows but the heap floor is flat?* Check `external` and `arrayBuffers`: Buffers, streams, or a native addon.

**4. [M] Name common causes of leaks in a Node API.**
Unbounded in-memory caches or maps keyed by input; event listeners added per request and never removed; closures capturing big objects kept alive by timers or queues; intervals never cleared; global arrays used as logs; request data stored in module-level state; small slices retaining a large Buffer.
*Follow-up: which is the most common?* The unbounded cache.

**5. [M] How do you find a leak with heap snapshots?**
Warm up, force a GC and take snapshot A; run a known amount of the suspect load; force GC and take snapshot B; compare. Constructors whose counts grew in proportion to the load are the leak; then follow the retainers of one leaked object to the root. In my test 10,000 requests added exactly 10,000 arrays and 210,000 objects.
*Follow-up: what are the risks?* A snapshot pauses the process for seconds (4.8 s for a 108 MB heap), writes a file about twice the heap, and can need extra memory; use a drained instance or a reproduction.

**6. [S] A service restarts every 6 hours with no error in the logs. How do you investigate?**
Check the exit reason (OOMKilled 137 versus V8's 134 with a message), compare RSS with the limit over time, split RSS into heap, external and native, take readings after GC to see if the floor rises, capture snapshots near the limit (with the flag, to a writable volume) or on a drained instance, diff them, identify the retainer, and fix with a bound. Add alerts on RSS against the limit and on the floor.
*Follow-up: what if the heap floor is flat?* Look at external memory (uploads, compression, streams) and native modules.

**7. [S] Design an in-process cache for hot product lookups. What properties does it need?**
A hard bound (entries or weighted size), a TTL, an eviction policy (LRU), single-flight loading to avoid stampedes (Day 51), metrics (size, hits, evictions), invalidation on write, and a decision about consistency across instances (an in-process cache is per instance; use Redis or short TTLs when staleness matters). Count the memory in the container budget.
*Follow-up: when not to cache in process?* When values are large or numerous, when instances must agree, or when the heap budget is tight.

## In a real codebase

The memory design here is explicit. [analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) keeps in-process memoised loads with **three bounds**: entries expire after `ENTRY_TTL_MS` (6 hours), entries are **weighed** and evicted oldest-first when the total exceeds `MAX_WEIGHT = 1_600_000` rows, and some entries are **pinned** (the shared fund series, which are bounded by their own keys and are excluded from the weight and from eviction). That is the lesson's fix in a production form: a size bound, a TTL, and a weight that reflects real cost instead of an entry count. It also states the consequence honestly in the notes of `CLAUDE.md`: the steady-state heap of this service is in the hundreds of megabytes **by design**, and the cache version resets whenever the data version changes, so a leak would look like a staircase *above* that floor, not a raw growth from zero; use post-GC readings to tell them apart. The pinned entries are the part to watch: they do not count against `MAX_WEIGHT`, so their growth needs its own check (a metric of the pinned entries' weight would show it). I did not find a production memory metric or a post-GC reading in the code I read (no `prom-client`, Day 93), and no `--max-old-space-size` setting (Day 90), so the sizing is unmeasured. I read the cache file and `CLAUDE.md`; I did not run the service.

## Further reading

- Node.js documentation, `process.memoryUsage()`, `v8.getHeapStatistics()`, `v8.writeHeapSnapshot()`: https://nodejs.org/api/v8.html and https://nodejs.org/api/process.html#processmemoryusage
- V8 blog, "Trash talk: the Orinoco garbage collector": https://v8.dev/blog/trash-talk
- Chrome DevTools documentation, "Fix memory problems" (heap snapshots, the Comparison view, retainers): https://developer.chrome.com/docs/devtools/memory-problems

Next: [Day 97: streaming responses and compression](day-097-streaming-responses-compression.md)
