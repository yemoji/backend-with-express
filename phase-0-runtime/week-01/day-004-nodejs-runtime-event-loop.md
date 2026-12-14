# Day 4: The Node.js runtime and the event loop

**Day 4 · Phase 0: The server runtime · Week 1 · Level: Junior**

## Goal

By the end of today you can:

- explain what Node.js is made of (V8, libuv, the C++ bindings) and why JavaScript runs on one thread while the process still handles thousands of connections;
- name the phases of the event loop in order and say what runs in each;
- explain what uses the libuv thread pool, and prove it with an experiment;
- recognise code that blocks the event loop and predict what it does to every other request.

## Recall (10 min)

1. (Yesterday) Why must you compute `Content-Length` with `Buffer.byteLength` and not `.length`?
2. (Two days ago) What is the difference between a 401 and a 403?
3. (Three days ago) What is the cost, in round trips, of a cold HTTPS request with TLS 1.3, before the response arrives?

<details>
<summary>Answers</summary>

1. `Content-Length` counts bytes. `.length` counts UTF-16 code units, which differ for any non-ASCII text, so the header would be wrong and the client would cut the body off or wait for more.
2. 401: the caller is not authenticated (missing or invalid credentials). 403: authenticated, but not allowed.
3. DNS about 1 RTT (if not cached), TCP 1 RTT, TLS 1.3 1 RTT, then the request and first byte 1 RTT, plus server processing.

</details>

## Concept (25 min)

### What is Node.js?

Node.js is a program that embeds a JavaScript engine and gives it access to the operating system. JavaScript itself has no files, sockets or processes. Node adds them. Three components do the work:

```text
+------------------------------------------------------------+
| Your code (JavaScript / TypeScript compiled by tsx)         |
+------------------------------------------------------------+
| Node core library: fs, http, net, crypto, stream, ...       |  (JavaScript + C++)
+-----------------------------+------------------------------+
| V8                          | libuv                        |
| runs JS: parse, compile,    | event loop, async I/O,       |
| optimize, garbage collect   | timers, thread pool,         |
|                             | cross-platform OS access     |
+-----------------------------+------------------------------+
| Operating system: epoll (Linux), kqueue (macOS/BSD), IOCP (Windows), threads, files, sockets |
+------------------------------------------------------------+
```

- **V8** is Google's JavaScript engine (the same one used by Chrome). It turns your JavaScript into machine code, using a fast interpreter first and an optimizing compiler for hot code, and manages the heap with a garbage collector. V8 knows nothing about files or networks.
- **libuv** is a C library that gives Node an **event loop**, non-blocking network I/O and a **thread pool** for work that has no non-blocking OS interface. It hides the differences between epoll, kqueue and IOCP.
- **Node's C++ bindings** connect the two: when you call `fs.readFile`, JavaScript calls a binding, which asks libuv to do the work and registers your callback to run later.

### One JavaScript thread

Your JavaScript runs on **one thread**, the main thread. There is one **call stack**. A function runs to completion before anything else can run. Two pieces of your code never run at the same time, which is why you do not need locks around ordinary variables. The price: **while your code runs, nothing else in your process runs**. No other request, no timer, no I/O callback.

So how does one thread serve thousands of connections? Because a typical server spends nearly all its time **waiting**: for a database, a file, a remote service, the next byte from a client. Waiting does not need a thread. Node hands the waiting to the operating system and moves on:

1. Your code calls `socket.read` or `db.query`. Node registers interest with the OS ("tell me when this socket has data") and returns immediately.
2. The JavaScript thread is now free to run other callbacks.
3. When the OS reports the data is ready, libuv queues your callback, and the event loop runs it when the stack is empty.

This is **non-blocking I/O with an event loop**. The server's concurrency is the number of operations *in flight*, not the number of threads. For I/O-bound work (most web APIs) this is very efficient: little memory per connection, no thread switching. For CPU-bound work it is the wrong tool unless you offload the computation (Day 94).

"Node is single-threaded" is only half true. The Node *process* has several threads: V8 uses helper threads for garbage collection and compilation, and libuv has a thread pool. What is single is the thread that runs **your JavaScript**.

### Blocking and non-blocking, concretely

```js
import { readFileSync } from 'node:fs';
import { readFile } from 'node:fs/promises';

const a = readFileSync('big.log');         // blocks: the JS thread waits, nothing else runs
const b = await readFile('big.log');       // non-blocking: the thread is free; a pool thread reads the file
```

"Blocking" means the JavaScript thread is occupied, whether waiting for a synchronous I/O call or computing. A `for` loop that runs 300 ms blocks exactly like a 300 ms `readFileSync`. During that time, a `/health` request that arrives gets no answer, timers do not fire, and every client sees added latency equal to the block. One slow synchronous function slows **all** users.

### The event loop, phase by phase

The event loop is a loop inside libuv. Each full pass is a **tick** (not to be confused with `process.nextTick`). Each tick goes through phases in a fixed order. Each phase has a queue of callbacks, and the loop runs them until the queue is empty or a limit is reached, then moves on:

```text
   ┌───────────────────────────┐
┌─>│          timers           │  setTimeout / setInterval callbacks whose time has come
│  └─────────────┬─────────────┘
│  ┌─────────────v─────────────┐
│  │     pending callbacks     │  some deferred system-level callbacks (e.g. certain TCP errors)
│  └─────────────┬─────────────┘
│  ┌─────────────v─────────────┐
│  │       idle, prepare       │  internal use
│  └─────────────┬─────────────┘      ┌───────────────┐
│  ┌─────────────v─────────────┐      │   incoming:   │
│  │           poll            │<─────┤  connections, │  I/O callbacks: sockets, files, ...
│  └─────────────┬─────────────┘      │   data, etc.  │  waits here for new I/O when idle
│  ┌─────────────v─────────────┐      └───────────────┘
│  │           check           │  setImmediate callbacks
│  └─────────────┬─────────────┘
│  ┌─────────────v─────────────┐
└──┤      close callbacks      │  e.g. socket.on('close', ...)
   └───────────────────────────┘
```

What each phase means for your code:

1. **timers**: runs expired `setTimeout`/`setInterval` callbacks. A timer's delay is a *minimum*, not a promise: if the loop is busy, the callback runs late.
2. **pending callbacks**: callbacks postponed from the previous loop iteration.
3. **idle, prepare**: internal bookkeeping.
4. **poll**: the heart of the loop. It (a) runs callbacks for completed I/O (a request arrived, a file was read, a query returned) and (b) if there is nothing to do, **waits** for new I/O, but only as long as it can: it will not sleep past the next timer, and it will not sleep at all if a `setImmediate` is queued.
5. **check**: runs `setImmediate` callbacks, right after poll.
6. **close callbacks**: for things like a destroyed socket.

Between every individual callback (since Node 11), Node drains two more queues before continuing: the `process.nextTick` queue, then the **promise microtask** queue. That ordering is the subject of Day 5. For today, remember: **promise continuations (`await`) run as microtasks right after the current callback, before the loop moves to the next callback or phase.**

When all queues are empty and nothing is pending (no open sockets, timers or handles), the loop exits and the process ends. A listening server keeps a handle open, which is why `node server.mjs` keeps running.

### The thread pool

Not all operations have a non-blocking OS interface. For these, libuv runs the blocking call on a **thread pool**, then queues the result back to the loop. The pool has **4 threads by default** (`UV_THREADPOOL_SIZE`, up to 1024; set it before the pool is first used).

| Uses the thread pool | Does **not** use it |
| -------------------- | ------------------- |
| Most `fs` operations (`readFile`, `stat`, ...) | Network I/O: TCP, UDP, HTTP, TLS sockets (use epoll/kqueue/IOCP directly) |
| `dns.lookup` (`getaddrinfo`), used by `http`, `net` when you give a host name | `dns.resolve*` (uses c-ares, network-based) |
| `crypto`: `pbkdf2`, `scrypt`, `randomBytes`, `randomFill` (async forms) | Timers |
| `zlib` (compression) | Pipes in most cases, child process I/O |

The consequence: with 4 threads, the fifth simultaneous `pbkdf2` call **waits in a queue**, even though your CPU may have 16 cores. Password hashing on login (Day 57) competes with file reads and DNS lookups for those four threads. Under load, a flood of logins can slow `fs` and DNS calls that have nothing to do with passwords.

The experiment below makes this visible.

### Why this design?

Operating systems can efficiently watch thousands of sockets with one thread (epoll and friends). Thread-per-connection servers pay memory (each thread has its own stack, typically megabytes of address space) and context-switch cost per client. Node's model gives cheap concurrency for waiting, plus a simple rule for programmers: no data races on JavaScript objects. The trade is that a CPU-heavy or blocking call harms everyone, so the discipline of a Node engineer is to **keep the loop free**: do I/O asynchronously, split or offload computation, and measure loop delay in production (Day 93).

## Code

### Experiment 1: the thread pool has four threads

`pool.mjs`:

```js
import { pbkdf2 } from 'node:crypto';

const start = performance.now();
const JOBS = 8;

for (let i = 1; i <= JOBS; i++) {
  pbkdf2('password', 'salt', 300_000, 64, 'sha512', () => {
    console.log(`job ${i} finished after ${Math.round(performance.now() - start)} ms`);
  });
}
```

Run it with the default pool and with a bigger one:

```bash
node pool.mjs
UV_THREADPOOL_SIZE=8 node pool.mjs
```

Example output (numbers depend on your CPU; the *shape* matters):

```text
# default pool = 4
job 1 finished after 215 ms
job 2 finished after 218 ms
job 3 finished after 221 ms
job 4 finished after 224 ms
job 5 finished after 431 ms
job 6 finished after 436 ms
job 7 finished after 440 ms
job 8 finished after 445 ms

# UV_THREADPOOL_SIZE=8 (on a machine with at least 8 free cores)
job 1 finished after 260 ms
...
job 8 finished after 275 ms
```

Four jobs finish together, then four more. Each job takes about the same time, but jobs 5–8 had to wait for a thread. On Windows set the variable with `$env:UV_THREADPOOL_SIZE=8; node pool.mjs` in PowerShell, or use Git Bash as above.

### Experiment 2: blocking the loop

`block.mjs`:

```js
import http from 'node:http';

function busyWait(ms) {
  const end = performance.now() + ms;
  while (performance.now() < end) {
    // burn CPU: this is CPU-bound work on the only JS thread
  }
}

// A timer that should fire every 100 ms. How late is it?
let expected = performance.now() + 100;
setInterval(() => {
  const now = performance.now();
  const lag = Math.round(now - expected);
  if (lag > 20) console.log(`event loop was blocked for about ${lag} ms`);
  expected = now + 100;
}, 100).unref();

const server = http.createServer((req, res) => {
  if (req.url === '/block') {
    busyWait(1000);
    res.end('blocked for 1 s\n');
    return;
  }
  res.end('ok\n');
});

server.listen(3000, () => console.log('listening on :3000'));
```

Run `node block.mjs`. In another terminal:

```bash
curl -s localhost:3000/block &     # starts a 1-second block
sleep 0.1
curl -s -o /dev/null -w 'health took %{time_total}s\n' localhost:3000/health
```

Expected output:

```text
health took 0.9...s          (a request that needs microseconds waited for the block to end)
blocked for 1 s
```

and the server console prints something like `event loop was blocked for about 900 ms`. The `/health` request took almost a second because it queued behind the busy loop. The same thing happens, quietly, with `JSON.parse` of a 50 MB body, a synchronous `readFileSync` of a large file, a catastrophic regular expression, or a `for` loop over a million-row result.

### Experiment 3: how the loop orders things

`phases.mjs`:

```js
import { readFile } from 'node:fs';

setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));

readFile(import.meta.filename, () => {
  // inside an I/O callback (poll phase) the order becomes deterministic
  setTimeout(() => console.log('  timeout (inside I/O)'), 0);
  setImmediate(() => console.log('  immediate (inside I/O)'));
});
```

Run it a few times. The first two lines can swap between runs (depends on how fast the process starts relative to a 1 ms timer). The two lines from inside the I/O callback always come out as `immediate` first, because after the poll phase comes the check phase, and the timers phase only comes around again on the next tick. Day 5 builds on this.

## Build (20 min)

**Goal:** build the loop-lag meter you will reuse for the whole course, and use it to see a blocking request hurt a healthy one.

**Steps**

1. Create `src/lib/loop-lag.mjs` exporting `startLoopLagMonitor({ intervalMs = 100, onSample })`. It uses the setInterval-drift technique from Experiment 2 and also `monitorEventLoopDelay` from `node:perf_hooks`. It returns `{ stop(), snapshot() }` where `snapshot()` gives `{ lagMs, p50, p99, max }` in milliseconds.
2. Create `day04/server.mjs`: a raw server with `GET /health` (returns `{"status":"ok","lagMs":<current>}`), `GET /block?ms=N` (busy-waits N ms, capped at 5000) and `GET /async-wait?ms=N` (responds after N ms using `setTimeout`, no blocking).
3. Run 20 concurrent requests to `/async-wait?ms=500` and show total time is about 500 ms (not 10 s): this is non-blocking concurrency.
4. Run 20 concurrent requests to `/block?ms=100` and show total time is about 2 s: blocking serializes.
5. Write 5 sentences in `notes/day-004.md` explaining the difference in your own words, naming which phase of the loop each kind of callback ran in.

**Acceptance criteria**

```bash
# 20 concurrent non-blocking requests finish together
time (for i in $(seq 1 20); do curl -s "localhost:3000/async-wait?ms=500" > /dev/null & done; wait)
# real ~0m0.6s

# 20 concurrent blocking requests are served one after another
time (for i in $(seq 1 20); do curl -s "localhost:3000/block?ms=100" > /dev/null & done; wait)
# real ~0m2.1s

curl -s localhost:3000/health
# {"status":"ok","lagMs":0}   (small number when idle)
```

During the second command, `curl localhost:3000/health` from another terminal must be slow, and `lagMs` just after it must be well above 50.

<details>
<summary>Solution</summary>

`src/lib/loop-lag.mjs`:

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';

export function startLoopLagMonitor({ intervalMs = 100, onSample } = {}) {
  const histogram = monitorEventLoopDelay({ resolution: 10 });
  histogram.enable();

  let expected = performance.now() + intervalMs;
  let lagMs = 0;

  const timer = setInterval(() => {
    const now = performance.now();
    lagMs = Math.max(0, Math.round(now - expected));
    expected = now + intervalMs;
    onSample?.(lagMs);
  }, intervalMs);
  timer.unref(); // do not keep the process alive just for the monitor

  return {
    stop() {
      clearInterval(timer);
      histogram.disable();
    },
    snapshot() {
      // monitorEventLoopDelay reports nanoseconds
      return {
        lagMs,
        p50: histogram.percentile(50) / 1e6,
        p99: histogram.percentile(99) / 1e6,
        max: histogram.max / 1e6,
      };
    },
  };
}
```

`day04/server.mjs`:

```js
import http from 'node:http';
import { startLoopLagMonitor } from '../src/lib/loop-lag.mjs';

const monitor = startLoopLagMonitor();

function busyWait(ms) {
  const end = performance.now() + ms;
  while (performance.now() < end) {
    /* burn CPU */
  }
}

function json(res, status, value) {
  const body = JSON.stringify(value);
  res.writeHead(status, { 'Content-Type': 'application/json', 'Content-Length': Buffer.byteLength(body) });
  res.end(body);
}

const server = http.createServer((req, res) => {
  const url = new URL(req.url ?? '/', 'http://localhost');
  const ms = Math.min(Number(url.searchParams.get('ms') ?? 0) || 0, 5000);

  if (url.pathname === '/health') return json(res, 200, { status: 'ok', lagMs: monitor.snapshot().lagMs });
  if (url.pathname === '/block') {
    busyWait(ms);
    return json(res, 200, { blockedMs: ms });
  }
  if (url.pathname === '/async-wait') {
    setTimeout(() => json(res, 200, { waitedMs: ms }), ms);
    return;
  }
  json(res, 404, { error: 'not found' });
});

server.listen(3000, () => console.log('listening on :3000'));
```

Why 20 × `async-wait?ms=500` takes about 0.5 s: each request only registers a timer; the thread is free, so all 20 timers run concurrently inside the timers phase. Why 20 × `block?ms=100` takes 2 s: each request's callback runs 100 ms to completion on the single thread, one after another.

Which phase: the incoming request callbacks run in the **poll** phase (I/O); the `setTimeout` callback runs in the **timers** phase.

</details>

## Pitfalls

- **"It is async, so it cannot block."** `async` functions run synchronously until their first `await`. A heavy computation inside an `async` function blocks exactly like a normal one.
- **`*Sync` functions in a request path.** `readFileSync`, `execSync`, `pbkdf2Sync`, `JSON.parse` of huge input: fine at startup, a bug in a handler.
- **Believing a 4-thread pool means 4 CPU limits for everything.** Network I/O does not use it. But hashing passwords, DNS lookups and file reads do share it, so they can starve one another.
- **Using `dns.lookup` implicitly under load.** Every `http.request` to a host name performs a thread-pool DNS lookup unless you pass an IP or a cached lookup function.
- **Timers as precise schedulers.** `setTimeout(fn, 100)` means "no earlier than 100 ms". A busy loop makes it much later.
- **Measuring "CPU usage" and finding 100% on one core while the other cores idle.** That is the single JS thread saturated. Adding a CPU core does not help one process; running more processes (Day 99) or worker threads (Day 94) does.
- **Ignoring event-loop lag in monitoring.** Latency and error rate rise only after the loop is already starved. Lag is the early warning.

## Interview corner

**1. [J] Is Node.js single-threaded? How does it handle many connections?**
The JavaScript you write runs on one thread, but the process has more threads (V8's helpers and libuv's pool). Concurrency comes from non-blocking I/O: when code starts a network or file operation, Node delegates the waiting to the OS or the thread pool and keeps running other callbacks. When the operation completes, the event loop runs its callback. So one thread can have thousands of connections in flight, as long as the JavaScript for each step is short.
*Follow-up: when is it a bad fit?* CPU-bound work such as image processing, large synchronous computation or heavy JSON transformation, because it occupies the only JS thread and delays every request.

**2. [J] Name the phases of the event loop.**
Timers, pending callbacks, idle/prepare, poll, check, close callbacks. Timers runs `setTimeout`/`setInterval`; poll handles I/O callbacks and waits for new events; check runs `setImmediate`; close runs close handlers. Between callbacks Node also drains `process.nextTick` and promise microtasks.
*Follow-up: where does `setImmediate` run relative to `setTimeout(fn, 0)`?* From the main module the order is not guaranteed; from inside an I/O callback `setImmediate` always runs first.

**3. [J] What does it mean to "block the event loop"? Give examples.**
It means the JS thread is busy so nothing else runs: no incoming requests, timers or I/O callbacks. Examples: a long `for` loop, `JSON.parse` of a huge string, `readFileSync` on a big file, synchronous crypto such as `pbkdf2Sync`, and a regular expression with catastrophic backtracking.
*Follow-up: how would you notice in production?* Event-loop delay metrics (p99 lag), rising latency across unrelated endpoints, and one CPU core pinned at 100%.

**4. [M] What is libuv's thread pool, what uses it, and how big is it?**
A pool of worker threads, 4 by default (`UV_THREADPOOL_SIZE`, maximum 1024), used for operations that have no non-blocking OS API: most `fs` calls, `dns.lookup`, async `crypto` such as `pbkdf2` and `scrypt`, and `zlib`. Network sockets do not use it. If more than four such tasks run at once the extra ones queue.
*Follow-up: login latency spikes during a burst of logins and other endpoints reading files slow down too. Why?* Password hashing occupies all pool threads, and file reads share the same pool, so they wait. Fixes: size the pool deliberately, rate-limit logins, or move hashing to dedicated workers.

**5. [M] How does `await` interact with the event loop?**
`await` suspends the function and registers a promise continuation. When the awaited promise settles, the continuation is queued as a microtask and runs after the current call stack finishes, before the loop proceeds to the next callback or phase. The thread is free in between, so other callbacks can run only if the awaited operation was truly asynchronous. Awaiting an already-resolved promise still defers the rest of the function to a microtask.
*Follow-up: can microtasks starve the loop?* Yes. A chain of microtasks that keeps scheduling more keeps the loop from reaching the I/O phases, which is a way to freeze a server without a `for` loop.

**6. [S] A Node service shows 100% CPU on one core, high p99 latency, and low overall machine CPU. What do you check and what are your options?**
The signature is a saturated event loop. I confirm with event-loop delay metrics and a CPU profile (Day 95) to find the hot function: usually serialization of large payloads, synchronous crypto or compression, unbounded loops over large result sets or a bad regex. Fixes in order of cost: remove the work (cache, paginate, select fewer fields); make it incremental (chunk the work with `setImmediate`, stream results); move it off the main thread (`worker_threads`) or out of the process (a queue and a worker service); then scale horizontally with more processes. Scaling out alone does not fix a single request that takes 800 ms of CPU.
*Follow-up: why not just use `cluster`?* It gives more event loops and so more throughput, but each slow request still blocks its own loop, and it increases memory and connection counts. It is a capacity tool, not a fix for blocking code.

**7. [S] Compare Node's concurrency model with thread-per-request (such as classic Java servlets). When does each win?**
Thread-per-request is simple to reason about for blocking code and uses multiple cores per process, but costs memory and context switches per concurrent request, so the number of simultaneous waiting requests is limited by thread count. Node handles many idle or waiting connections with little memory, and avoids data races in application code, but a CPU-heavy request stalls others and one process uses one core for JS. Node wins for I/O-bound services with many connections (APIs, gateways, real-time); thread-based or multi-process models win when requests are CPU-heavy or when the code relies on blocking libraries.
*Follow-up: does async I/O make a single request faster?* No. It improves throughput and concurrency under load; one request's latency is the sum of its steps either way.

## In a real codebase

[src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) is a direct answer to today's lesson. It exports `yielder()`, which a long synchronous loop calls once per iteration; every 20 ms of continuous work (`SLICE_MS`) it returns a promise resolved from `setImmediate`, which hands control back to the event loop (so pending I/O and timers can run in the poll and timers phases) and then continues. `setImmediate` is the right primitive for this: the check phase runs right after poll, with no 1 ms timer minimum, whereas yielding with `await Promise.resolve()` would only schedule a microtask, which runs before the loop reaches any I/O callback, so nothing would be let through. The analytics code that aggregates large result sets (for example the broker analytics under `src/modules/analytics-brokers/`) calls it between items, which the project guide in CLAUDE.md states as a rule: "a loop that can run more than ~50 ms awaits `yielder()`". This is chunking, the technique from Day 94, applied to keep the API responsive while a big computation runs.

## Further reading

- Node.js docs, "The Node.js Event Loop, Timers, and process.nextTick()": https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
- Node.js docs, "Don't Block the Event Loop (or the Worker Pool)": https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop
- libuv design overview: https://docs.libuv.org/en/v1.x/design.html
