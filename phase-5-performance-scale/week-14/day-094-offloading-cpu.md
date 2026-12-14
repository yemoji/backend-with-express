# Day 94: Offloading CPU: chunking, worker threads, pools

**Day 94 · Phase 5: Performance and scale · Week 14 · Level: Senior**

## Goal

By the end of today you can:

- choose between **doing less**, **chunking** with `setImmediate`, a **worker thread**, a **separate process or job**, for a CPU-bound task, and defend the choice with a measurement;
- build a small, bounded **worker pool** with a queue limit, a per-task timeout that really stops the work, and replacement of crashed workers;
- explain what crosses the thread boundary and what it costs (structured clone, transfer, shared memory);
- shed load instead of queueing without bound when the CPU pool is full.

## Recall (10 min)

1. (Day 93) A synchronous regex is running. Why does a `setTimeout` placed on the request not fire after its deadline?
2. (Day 87) Why is `multer.memoryStorage()` dangerous for a 100 MB upload, and what bounds memory instead?
3. (Day 64) Which OWASP API risk covers an endpoint that lets a client trigger unbounded CPU or memory work?

<details>
<summary>Answers</summary>

1. Timers are callbacks scheduled on the same event loop. While synchronous JavaScript runs, the loop cannot reach the timers phase, so the callback waits until the regex returns. Only another thread or process can enforce a deadline on running code.
2. It holds the whole file in memory (my Day 87 run: +763 MB for a 100 MB upload, against +15 MB for the streaming engine), so concurrent uploads multiply it. A streaming parser with size limits and backpressure keeps memory flat.
3. Unrestricted Resource Consumption (API4 in the 2023 list): missing limits on request size, result size, concurrency, CPU time or paid third-party calls.

</details>

## Concept (25 min)

> Run today on Node 22.20 on **Windows** with 16 logical processors (`os.availableParallelism()` printed 16); Express 5.3.0; generator and server on the same machine. Numbers are from this machine and vary run to run; the point is the pattern. A fixed-size pool, a timeout and a queue limit were tested against deliberately hanging, throwing and exiting workers.

### The problem, and the order of answers

Day 93 showed that CPU-bound work on the main thread stalls every request. When you cannot make the work disappear, move it. The options, in the order I would try them:

1. **Do less.** A smaller result, a limit, a cache, a precomputed table, a database aggregate. Free, and it also saves the CPU you did not have to buy.
2. **Chunk it** on the main thread so each slice is short and the loop breathes in between. No new infrastructure. It bounds *latency harm* but not total CPU.
3. **A worker thread** (or a pool): real parallelism in the same process, communicating by messages.
4. **A separate process or service** (a job queue and a worker deployment, a Temporal activity, `child_process`): isolation, independent scaling, a different failure domain, at the price of operations.

The deciding questions: is the task **short and frequent** (a pool) or **long and rare** (a job)? Does it need to **return in the request** (a pool, with a deadline) or can it be **asynchronous** (a queue, Day 85)? Is its **input large** (what crosses the boundary matters)? Can it **crash** or hang (do you need isolation)?

### Chunking with `setImmediate` (measured)

Split the loop into slices and yield between them. `setImmediate` runs in the check phase right after the poll phase (Day 5), so pending I/O and timers get a turn. A 60-million-iteration arithmetic loop (about 210 ms), with a bystander `/health` probe at 20 ms intervals:

```text
variant                   one call     /health p50   /health p99   loop delay p99
inline (no chunking)       212 ms         21.5 ms      177.7 ms        23.6 ms*
chunks of 10,000            225 ms          1.1 ms        2.3 ms        15.7 ms
chunks of 500,000           223 ms          1.9 ms       12.4 ms        13.9 ms
chunks of 5,000,000         209 ms         10.3 ms       36.7 ms        37.0 ms
```

(*the delay histogram's p99 under-reports one long stall here because it only had a few hundred samples; its **max** was 213 ms. This is the limit of a sampled histogram: read max too.)

Three lessons. The **total time barely changed** (209 to 225 ms): yielding is cheap. The **chunk size is your worst-case stall**: a 5M chunk takes about 17 ms of CPU on this machine, and the bystander p99 followed it. And chunking is **cooperative**: it needs a loop you can slice. A single call such as `Float64Array.prototype.sort` or one `JSON.stringify` of a large object cannot be sliced; the work inside is opaque and uninterruptible. This repository's `yielder()` (see "In a real codebase") is exactly this pattern, with a 20 ms slice.

Chunking also does nothing for **throughput**: the CPU still belongs to one thread, so under heavy load other requests still share it. It is the right tool when the work is short, rare and slice-able, and the wrong one for a heavy report called by many users.

### Worker threads: the model

`node:worker_threads` runs JavaScript in another **thread** of the same process. Each worker has its **own V8 isolate (heap), its own event loop** and its own copy of the modules it imports. Threads do not share objects; they exchange **messages**.

```mermaid
flowchart LR
  subgraph Main["main thread (HTTP, event loop)"]
    H[Express handlers]
  end
  subgraph W1["worker 1 (own heap, own loop)"]
    T1[buildReport]
  end
  subgraph W2["worker 2"]
    T2[buildReport]
  end
  H -- "postMessage(input)" --> W1
  W1 -- "postMessage(result)" --> H
  H -- "postMessage(input)" --> W2
  W2 -- "postMessage(result)" --> H
```

What a message costs depends on what it carries:

- **Structured clone** (the default): the object graph is serialised and rebuilt on the other side. Cost grows with the number of objects, and the copy occupies memory in both heaps.
- **Transfer** (`postMessage(ab, [ab])`): an `ArrayBuffer` moves **without a copy**; the sender's buffer becomes detached (`byteLength` 0). Ownership moves.
- **`SharedArrayBuffer`**: both threads see the same memory; no copy, but you must coordinate with `Atomics` (rarely needed in a web service; a source of data races).

Measured round trips (one message to a worker and an acknowledgement back):

```text
payload                                        round trip
 80,000 small objects, structured clone          52.0 ms
800,000 small objects, structured clone         738.1 ms
 10 MB ArrayBuffer, copied                        5.2 ms
100 MB ArrayBuffer, copied                       55.5 ms
 10 MB ArrayBuffer, transferred                   0.1 ms     (sender's byteLength becomes 0)
100 MB ArrayBuffer, transferred                   0.5 ms
 10 MB / 100 MB SharedArrayBuffer                 0.1 ms
```

The cost of crossing the boundary can **exceed the cost of the work**. 800,000 small objects cost 738 ms to clone, more than the 190 ms report it was meant to feed. The design rule: send **small inputs and small outputs**, or **typed arrays (columnar data)** that can be transferred. Offload tasks whose compute is large relative to their input (a sort, a hash, a compression, an image resize, a simulation), not tasks that mostly shuffle big object graphs. The clone itself runs on the sending thread, so a huge `postMessage` stalls the *sender* too: you can block the main thread in the very call that was meant to offload.

### Start-up cost, and the pool

Creating a worker loads a new isolate and your module graph. I measured **about 45 to 50 ms extra** for a fresh worker per request (`/report/spawn`: 235 ms against 190 ms with a warm worker) and about 40 ms for a pool to replace a worker. So: **do not spawn a worker per request**; keep a **pool** of long-lived workers and send tasks to them.

A fresh worker per request did give the highest throughput in my test (19 requests per second against 14 for a pool of 3, with 8 concurrent clients) because it has **no limit**: eight reports ran at once. That is the reason it is dangerous: under 500 concurrent requests it would try to start 500 threads and exhaust memory and CPU. **A pool is a concurrency limit**; its value is bounding the resource, not only reusing threads.

Sizing: CPU-bound work gains nothing past the number of **cores you can actually use**, and the main thread needs one. Start with `availableParallelism() - 1` capped by what the container is allowed to use (Day 90: inside a container with a CPU quota, `availableParallelism()` can report the host's processors, so set the size from configuration). In the test the pool of 3 gave 14 requests/second (3 / 0.19 s = 16 by Little's law) and a pool of 6 gave 24 with 6 clients (6 / 0.234 s = 26). Throughput scales with workers until you hit the cores.

### What a production pool must do

The pool in the Code section is about 70 lines and handles the four things a naive one forgets:

1. **A bounded queue.** When all workers are busy and the queue is full, **reject immediately** (the route answers `503` with `Retry-After`). An unbounded queue turns overload into a latency spiral and memory growth (Day 104). In the overload test (6 workers, queue of 20, 64 connections) it answered 13,910 requests with a fast `503` and still served the rest; `/health` was unaffected.
2. **A timeout that stops the work.** A worker is a separate thread, so unlike a regex on the main thread it **can be killed**: `worker.terminate()` stops it even inside an infinite loop. On timeout the pool rejects that task (`504` for the route), terminates the worker and spawns a replacement. Measured: a task that loops forever was rejected after 303 ms with a 300 ms limit, and the pool carried on.
3. **Crash handling.** An exception thrown inside a worker outside the message handler emits `error`; `process.exit` in a worker emits `exit`. The pool must reject the in-flight task and replace the worker, or the slot is dead forever. Tested: a `throw` and a `process.exit(3)` both rejected only their own task and left `size: 2, busy: 0`.
4. **Shutdown.** On `SIGTERM` (Day 80) stop accepting tasks, let running ones finish within the deadline, then terminate the workers.

Isolation is partial: a worker has its own heap, so a leak or an out-of-memory in a worker is separate from the main heap (`resourceLimits` sets per-worker heap sizes; > Verify: option names for your Node version), but a worker is still **inside the same process**: a native crash takes everything down and the container's memory limit covers the sum of all heaps (Day 90).

### Worker threads, the libuv pool, `child_process`, a queue

| Mechanism | Runs | Use for | Notes |
| --- | --- | --- | --- |
| **libuv thread pool** (built in) | native code: `fs`, `dns.lookup`, `crypto.pbkdf2`, `zlib` | use the async API of these | 4 threads, shared; you do not write JS for it (Day 93) |
| **`worker_threads` pool** | your JavaScript, parallel | CPU-bound, short, request-bound tasks; inputs small or transferable | same process; bounded pool; timeout by `terminate()` |
| **`child_process`** (`fork`) | a separate Node process | stronger isolation, a different heap/limits, running other programs | slower to start, messages are serialised through a channel, own memory |
| **Job queue + worker deployment** (Day 85; Temporal in this repo) | another process, usually another container | long, rare, retryable work; scheduled work; results not needed in the request | durable, scalable independently, asynchronous API (202 + polling or a webhook) |
| **Another service** | anything | heavy numeric or specialised work | network boundary, deadlines (Day 125) |

A useful rule: if the user waits for the answer **and** it takes under about a second, use a pool with a deadline; if it takes longer or can be retried, make it a **job**, return `202 Accepted` with a status URL, and keep it away from the request path.

## Code (20 min)

### The CPU task and the worker

```ts
// src/jobs/cpu-task.ts: a pure, CPU-bound function (no I/O, no globals): the kind of thing you can move to a worker.
export interface ReportInput { rows: number; seed: number }
export interface ReportOutput { rows: number; p50: number; p99: number; sum: number }

export function buildReport({ rows, seed }: ReportInput): ReportOutput {
  const values = new Float64Array(rows);
  let x = seed >>> 0;
  let sum = 0;
  for (let i = 0; i < rows; i++) {
    x = (Math.imul(x, 1664525) + 1013904223) >>> 0;   // small linear congruential generator
    values[i] = x / 4294967296;
    sum += values[i]!;
  }
  values.sort();                                       // the expensive part: O(n log n), cannot be interrupted
  return { rows, p50: values[Math.floor(rows * 0.5)]!, p99: values[Math.floor(rows * 0.99)]!, sum };
}
```

```ts
// src/jobs/report-worker.ts: runs inside a worker thread. One task at a time.
import { parentPort } from 'node:worker_threads';
import { buildReport, type ReportInput } from './cpu-task.ts';

if (!parentPort) throw new Error('must run as a worker');
parentPort.on('message', (msg: { id: number; input: ReportInput }) => {
  try {
    parentPort!.postMessage({ id: msg.id, ok: true, value: buildReport(msg.input) });
  } catch (err) {
    parentPort!.postMessage({ id: msg.id, ok: false, error: err instanceof Error ? err.message : String(err) });
  }
});
```

### The pool

```ts
// src/lib/worker-pool.ts: fixed-size pool of worker threads with a bounded queue, a per-task timeout and replacement.
import { Worker } from 'node:worker_threads';

interface Task<I, O> { id: number; input: I; resolve: (v: O) => void; reject: (e: Error) => void; timer?: NodeJS.Timeout }
interface Slot<I, O> { worker: Worker; current?: Task<I, O> }

export class PoolFullError extends Error { constructor() { super('worker pool queue is full'); this.name = 'PoolFullError'; } }
export class TaskTimeoutError extends Error { constructor(ms: number) { super(`task exceeded ${ms} ms`); this.name = 'TaskTimeoutError'; } }

export class WorkerPool<I, O> {
  private slots: Slot<I, O>[] = [];
  private queue: Task<I, O>[] = [];
  private nextId = 1;
  private closed = false;
  private file: URL;
  private size: number;
  private maxQueue: number;
  private timeoutMs: number;

  constructor(file: URL, size: number, maxQueue: number, timeoutMs: number) {
    this.file = file; this.size = size; this.maxQueue = maxQueue; this.timeoutMs = timeoutMs;
    for (let i = 0; i < size; i++) this.slots.push(this.spawn());
  }

  private spawn(): Slot<I, O> {
    const slot: Slot<I, O> = { worker: new Worker(this.file) };
    slot.worker.on('message', (msg: { id: number; ok: boolean; value?: O; error?: string }) => {
      const task = slot.current;
      if (!task || task.id !== msg.id) return;
      clearTimeout(task.timer);
      slot.current = undefined;
      if (msg.ok) task.resolve(msg.value as O); else task.reject(new Error(msg.error));
      this.drain();
    });
    slot.worker.on('error', (err) => this.replace(slot, err));         // uncaught exception inside the worker
    slot.worker.on('exit', (code) => { if (!this.closed && slot.current) this.replace(slot, new Error(`worker exited with code ${code}`)); });
    return slot;
  }

  private replace(slot: Slot<I, O>, reason: Error): void {
    const task = slot.current;
    slot.current = undefined;
    if (task) { clearTimeout(task.timer); task.reject(reason); }
    const i = this.slots.indexOf(slot);
    if (i === -1) return;
    void slot.worker.terminate();
    if (!this.closed) { this.slots[i] = this.spawn(); this.drain(); }
  }

  run(input: I): Promise<O> {
    if (this.closed) return Promise.reject(new Error('pool closed'));
    if (this.queue.length >= this.maxQueue) return Promise.reject(new PoolFullError());   // shed, do not buffer without bound
    return new Promise<O>((resolve, reject) => {
      this.queue.push({ id: this.nextId++, input, resolve, reject });
      this.drain();
    });
  }

  private drain(): void {
    for (const slot of this.slots) {
      if (slot.current || this.queue.length === 0) continue;
      const task = this.queue.shift()!;
      slot.current = task;
      task.timer = setTimeout(() => this.replace(slot, new TaskTimeoutError(this.timeoutMs)), this.timeoutMs);  // a thread CAN be killed
      slot.worker.postMessage({ id: task.id, input: task.input });
    }
  }

  get stats() { return { size: this.size, busy: this.slots.filter((s) => s.current).length, queued: this.queue.length }; }

  async close(): Promise<void> {
    this.closed = true;
    for (const t of this.queue.splice(0)) t.reject(new Error('pool closed'));
    await Promise.all(this.slots.map((s) => s.worker.terminate()));
  }
}
```

Parameter properties (`constructor(private x: number)`) are not allowed with Node's type stripping (`erasableSyntaxOnly`), which is why the fields are declared explicitly. Run the route code with `node server.ts` and `tsc --strict`; both passed here.

### The route

```ts
// src/app.ts (excerpt)
import { availableParallelism } from 'node:os';
import { WorkerPool, PoolFullError, TaskTimeoutError } from './lib/worker-pool.ts';
import type { ReportInput, ReportOutput } from './jobs/cpu-task.ts';

const size = Number(process.env.REPORT_WORKERS ?? Math.max(1, Math.min(4, availableParallelism() - 1)));
const pool = new WorkerPool<ReportInput, ReportOutput>(new URL('./jobs/report-worker.ts', import.meta.url), size, 20, 5000);

app.get('/v1/reports/summary', async (req, res) => {
  try {
    res.json(await pool.run({ rows: 1_500_000, seed: Number(req.query.seed ?? 1) }));
  } catch (err) {
    if (err instanceof PoolFullError) { res.set('Retry-After', '1').status(503).json({ error: { code: 'BUSY', message: 'try again', details: null } }); return; }
    if (err instanceof TaskTimeoutError) { res.status(504).json({ error: { code: 'TIMEOUT', message: err.message, details: null } }); return; }
    throw err;   // Express 5 forwards it to the error handler
  }
});
```

### What the tests showed

```text
$ node scripts/lag-probe.ts /report/inline 6      # on the main thread
  /health during load: p50=162.9 p99=353.1 max=353.1 ms | loop delay p99 193.9 ms max 381 ms
$ node scripts/lag-probe.ts /report/pool 6        # in the pool
  /health during load: p50=1.3  p99=2.6   max=7.6   ms | loop delay p99 20.9 ms  max 22.5 ms

throughput, 8 concurrent clients, 8 s       req/s    p50      p99
  inline (main thread)                          5   1498 ms   1549 ms
  fresh worker per request                     19    353 ms   1492 ms   (unbounded: 8 threads at once)
  pool of 3                                    14    623 ms    684 ms

pool tests (2 workers, queue 4, timeout 300 ms)
  ok     -> done (42 ms)                              [first call includes worker start-up]
  hang   -> TaskTimeoutError: task exceeded 300 ms (303 ms)
  throw  -> Error: boom inside worker (41 ms)
  exit   -> Error: worker exited with code 3 (42 ms)
  ok     -> done (36 ms)                              [after replacements]
  burst of 8 hanging tasks: 6 x TaskTimeoutError, 2 x PoolFullError

overload: pool of 6, queue 20, 64 connections:  2,341 req/s, 13,910 of them fast 503s; /health unaffected
```

## Build (20 min)

**Goal:** a CPU-heavy Stockroom report moved from the request thread to a bounded worker pool, with a timeout, a 503 under overload, and proof that bystander latency stays flat.

**Steps**

1. Create `GET /v1/reports/stock-health` (manager+). It reads the last 90 days of `stock_movements` (seed 200k rows if you have fewer; Day 39's script) and computes, **per product**, the daily net-movement series, its mean, standard deviation, 95th-percentile outflow day, and a "days of cover" figure. Write the computation first as a **pure function** over plain arrays in `src/jobs/stock-health.ts`. Run it on the main thread and measure it with `performance.now()` and with the Day 93 bystander probe.
2. Change the input to a **columnar** form: `Int32Array`s for `productId`, `dayIndex`, `delta` (fetched with one query; the query itself must not hold the loop: batch it if needed, Day 55). Compare the cost of `postMessage` with the arrays copied, with their buffers **transferred**, and as plain objects (record the three numbers).
3. Add `src/lib/worker-pool.ts` (above) and `src/jobs/stock-health-worker.ts`. Size the pool from `REPORT_WORKERS`, queue 20, timeout 5 s.
4. Wire the route: success `200`, full queue `503` + `Retry-After: 1`, timeout `504`, with the lab's error body shape (Day 25). Add the pool's `busy`/`queued` to the Day 81 gauges.
5. Prove it: `node scripts/lag-probe.ts /v1/reports/stock-health 10` before and after (use a token for the route: add a `--header` option to the probe or temporarily allow a test token); record `/health` p99 and loop-delay p99.
6. Overload it: `autocannon -c 64 -d 10` against the route; record the share of `503`s and confirm `/health` p99 stays under 50 ms and the process memory is flat (Day 96 preview: watch RSS).
7. Kill test: temporarily make the pure function loop forever for one `productId`; check the request returns `504` after the timeout, a replacement worker appears, and the next request succeeds.
8. Graceful shutdown (Day 80): on `SIGTERM`, call `pool.close()` after in-flight tasks finish or the deadline passes. Show the shutdown log.
9. Write `docs/perf/report-pool.md`: the three transfer costs, the single-call time on and off the main thread, the pool size you chose and why (cores, container limit), the 503 share under overload.

**Acceptance criteria**

```bash
node scripts/lag-probe.ts /v1/reports/stock-health 10      # /health p99 under 50 ms while the report is hammered
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $MGR" localhost:3000/v1/reports/stock-health   # 200
npx autocannon -c 64 -d 10 -H "authorization=Bearer $MGR" localhost:3000/v1/reports/stock-health   # many 503s, no errors/timeouts of the client, /health still fast
curl -si -H "Authorization: Bearer $MGR" "localhost:3000/v1/reports/stock-health?debugHang=1" | head -n 1   # HTTP/1.1 504 (only with the test hook enabled)
npm test                                                    # pool tests pass: success, throw, exit, timeout, queue full
```

<details>
<summary>Solution notes</summary>

- **Pure function first.** A task that touches the database, the logger or module state cannot move to a worker. Keep the worker input/output plain data; do the query in the main thread (async, on the pool of connections) and pass columns.
- **Columnar transfer.** Pass `postMessage({ productId, dayIndex, delta }, [productId.buffer, dayIndex.buffer, delta.buffer])`; the sender's arrays are detached. Return typed arrays too, or a small result object.
- **Test the pool with a fake worker file** (the `hang`, `throw`, `exit` modes above) so the tests need no real CPU work and run in milliseconds. Use a short timeout in tests.
- **Why 504 and not 500 for a timeout.** The gateway-timeout class says "an upstream we depend on did not answer in time"; clients and dashboards treat it as retryable-with-care, unlike a bug.
- **Retry-After on 503.** Tell clients when to come back; a client that retries instantly turns a shed into a storm (Day 104).
- **One report per user at a time.** If one user can fill the queue, add a per-user concurrency limit in front of the pool (Day 101).
- **Pool size and the main thread.** Leave a core for the event loop and the garbage collector; in a container with a CPU limit set the size from configuration, not from `availableParallelism()` (Day 90).
- **Memory.** Each worker has its own heap and loads its own copy of its modules; measure RSS with the pool at full size (Day 96).
- **Alternative: a job.** If the report takes 10+ seconds or many users want it, return `202` with a job id, run it in the BullMQ worker (Day 85) and let the client poll or download the result (Day 87).

</details>

## Pitfalls

- **Spawning a worker per request**: ~45-50 ms of start-up each, and no concurrency limit.
- **An unbounded queue** in front of the pool, so overload becomes minutes of latency and memory growth.
- **No timeout**, or a timeout that only abandons the promise while the worker keeps burning CPU: `terminate()` the worker.
- **Not handling `error` and `exit`**, so one crash silently kills a slot forever.
- **Sending big object graphs** through `postMessage`: the clone can cost more than the work and blocks the *sender*; use typed arrays and transfer.
- **Putting I/O-bound work in workers**: it does not need them; the event loop already overlaps waiting.
- **Sharing state by assumption**: module-level variables are per-thread copies; a cache in the main thread is invisible to the worker.
- **Sizing the pool to all cores** (or to the host's cores in a container) and starving the main thread.
- **Chunking a call that cannot be sliced** (`sort`, one `JSON.stringify`), then wondering why the stall remains.
- **Forgetting memory**: N workers, N heaps, all inside the container's limit.
- **Treating the pool as durable**: a pool task is lost when the process dies; use a queue when the work must survive restarts.

## Interview corner

**1. [J] How can Node use several CPU cores?**
One process runs JavaScript on one thread, so you use `worker_threads` for parallel CPU work inside a process, `cluster` or several processes/containers for more throughput (Day 99), and the libuv thread pool is used automatically by native async APIs such as `crypto` and `zlib`.
*Follow-up: does `async/await` make CPU work parallel?* No, it only avoids blocking while waiting for I/O.

**2. [M] How would you stop a long CPU task from freezing the API?**
First reduce it (limits, caching, the database). If it must run, chunk it with `setImmediate` when it is slice-able and short, or run it in a worker thread pool with a bounded queue and a timeout, or make it a background job and return `202`.
*Follow-up: when is chunking not enough?* When a single call cannot be sliced, or when many concurrent requests still saturate the one thread: chunking improves latency fairness, not capacity.

**3. [M] What crosses a `postMessage` boundary and what does it cost?**
Structured-cloned values (objects are serialised and rebuilt; in my test 800,000 small objects took 738 ms), `ArrayBuffer`s that can be **transferred** without a copy (100 MB in 0.5 ms; the sender's buffer is detached), and `SharedArrayBuffer`s that are shared. So I send typed arrays and small results.
*Follow-up: why can `postMessage` block the main thread?* The clone is performed on the sending thread.

**4. [M] Why use a worker pool instead of creating a worker per request?**
Start-up costs tens of milliseconds (about 45-50 ms here) and per-request creation has no concurrency bound: a traffic spike creates unbounded threads. A pool reuses workers and its size is the concurrency limit.
*Follow-up: what should happen when the pool is saturated?* Bounded queue, then reject quickly with `503` and `Retry-After`.

**5. [S] How do you enforce a deadline on CPU-bound work?**
Not with a timer on the main thread: it cannot fire while the work runs there. Run it in a worker and call `worker.terminate()` on timeout, then replace the worker; the pool rejects that task and carries on. In my test an infinite loop was cancelled at 303 ms on a 300 ms limit.
*Follow-up: what about work that must not be killed halfway?* Make it idempotent or transactional so a kill is safe, or run it as a job with its own retry semantics.

**6. [S] Design CPU offloading for an endpoint that renders PDF invoices, 300 ms each, 50 requests per second at peak.**
That is 15 CPU-seconds per second, far more than one core, and PDF libraries are often not worker-safe or are memory heavy. A thread pool in the API process would compete with the API for cores and memory, so I would make it a queue-fed worker deployment (its own container size, its own scaling), return `202` with an invoice id, store the file in object storage (Day 87) and notify or let the client poll. Autoscale the workers on queue depth, put a per-user rate limit in front, and keep the API's event-loop lag as the guard.
*Follow-up: when would a thread pool be enough?* A smaller load (a few requests per second), short tasks, and a response the user must have immediately.

**7. [S] After moving a task to workers, p99 got worse under load. Why?**
Likely queueing: the pool is smaller than demand, so tasks wait; or the data transfer costs more than the work; or too many workers starve the main thread and cause GC pressure; or memory grew. Check queue length and wait time (add metrics), compare the worker's compute time with the round trip, and the main thread's event-loop delay.
*Follow-up: what is the first number you add?* The time a task spends in the queue before it starts.

## In a real codebase

This repository chooses **process-level** offloading where I would otherwise reach for threads, and a **cooperative yield** inside the request path. The periodic synchronisation of market data does not run in the API at all: it runs in a separate **Temporal worker** entrypoint (`CLAUDE.md` §6: "The Temporal worker is a separate entrypoint from the HTTP server"; the code lives under [src/temporal/](../../../../src/temporal/)), so the heavy fund and SEBA syncs, which can read for about a minute, have their own process, their own batching ([src/temporal/batch-runner.ts](../../../../src/temporal/batch-runner.ts) is referenced in `CLAUDE.md`) and retries, and cannot stall a request. That is option 4 of the lesson, and it fits because that work is long, rare, retryable and not needed in a response. For the work that *is* in the request path (analytics read models computed from large in-memory series) the code uses [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts): `yielder()` returns a function you `await` in a loop; it lets the loop run for a 20 ms slice and then yields through `setImmediate`, which is the chunking measured above. `CLAUDE.md` makes it a rule ("a loop that can run more than ~50 ms awaits `yielder()`"), and it also records the cost of **not** being able to chunk: the history export "serializes the body in one synchronous step (stalls up to ~0.2 s ...) known, not optimized". A single `JSON.stringify` is exactly the uninterruptible call this lesson names, and the realistic remedies are the ones listed: return less, stream it, or move it. There is no `worker_threads` pool in the code I read (`grep` for `worker_threads` in `src/` finds nothing), and that is a reasonable choice for a service whose CPU-heavy work is read-model computation cached for hours: a pool would add the clone cost of large series for a result that is memoised anyway (`analytics-cache.ts`). I read these files; I did not run the service.

## Further reading

- Node.js documentation, `worker_threads` (`Worker`, `postMessage`, transfer list, `resourceLimits`): https://nodejs.org/api/worker_threads.html
- Node.js, "Don't Block the Event Loop (or the Worker Pool)", the sections on partitioning and offloading: https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
- MDN, "Structured clone algorithm" and "Transferable objects" (the same algorithm Node uses for `postMessage`): https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm

Next: [Day 95: profiling](day-095-profiling.md)
