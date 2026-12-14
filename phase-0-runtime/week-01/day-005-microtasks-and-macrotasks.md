# Day 5: Microtasks vs macrotasks

**Day 5 · Phase 0: The server runtime · Week 1 · Level: Junior**

## Goal

By the end of today you can:

- explain the difference between macrotasks (event-loop callbacks), the `process.nextTick` queue and the promise microtask queue, and the order in which Node drains them;
- predict the output of mixed `setTimeout`, `setImmediate`, `nextTick`, promise and `async`/`await` programs, in both CommonJS and ESM;
- explain how a runaway `nextTick` or microtask chain starves the event loop.

## Recall (10 min)

1. (Yesterday) Name the event-loop phases in order. Which one runs `setImmediate` callbacks?
2. (Two days ago) What does `Cache-Control: no-cache` mean, and how is it different from `no-store`?
3. (Three days ago) Is DELETE idempotent if the second call returns 404? Why?

<details>
<summary>Answers</summary>

1. Timers, pending callbacks, idle/prepare, poll, check, close callbacks. The check phase runs `setImmediate` callbacks.
2. `no-cache`: it may be stored but must be revalidated with the server before each reuse. `no-store`: it must not be stored at all.
3. Yes. Idempotency is about the resulting server state (the resource is gone either way), not about the response being identical.

</details>

## Concept (25 min)

### Two kinds of "later"

When you write `setTimeout(fn, 0)`, `fs.readFile(cb)` or `promise.then(fn)`, you ask for code to run **later**. Node has more than one kind of "later", and they have different priorities.

| Kind | Examples | Where it runs |
| ---- | -------- | ------------- |
| **Macrotask** (a callback of an event-loop phase) | `setTimeout`, `setInterval` (timers phase); I/O callbacks (poll phase); `setImmediate` (check phase); `close` events | When the loop reaches that phase |
| **`process.nextTick` queue** | `process.nextTick(fn)` | After the current operation completes, before anything else |
| **Microtask queue** (promise jobs) | `promise.then/catch/finally`, `await` continuations, `queueMicrotask(fn)` | After the nextTick queue is drained, still before the loop moves on |

(The word "macrotask" is not used in the Node documentation; it is a common name for "an event-loop callback", as opposed to a microtask. The Node docs speak of phases and callbacks. Use it, but know where it comes from.)

### The draining rule

After **the main script** finishes, and after **every single callback** run by the event loop, Node does this:

```text
repeat until both queues are empty:
    run every callback in the process.nextTick queue      (including ones added while draining)
    run every job in the promise microtask queue          (including ones added while draining)
then continue with the next callback / phase
```

Two consequences:

1. **Microtasks run before the next macrotask.** A promise continuation scheduled inside a timer callback runs before the next timer callback, not after all the timers.
2. **Both queues are drained completely**, including newly added entries. A nextTick that schedules another nextTick that schedules another... never lets the loop continue.

Within one round, the `nextTick` queue goes **first**, then the microtask queue. But there is a subtlety when you are *inside* a microtask: the loop of "drain nextTick, then drain microtasks" runs again only after the microtask queue is empty. So a `nextTick` scheduled from a promise callback runs after all currently queued promise jobs, including ones those jobs add.

```mermaid
flowchart TD
    A[main script or one macrotask finishes] --> B{nextTick queue empty?}
    B -- no --> C[run all nextTick callbacks] --> D
    B -- yes --> D{microtask queue empty?}
    D -- no --> E[run all promise jobs] --> B
    D -- yes --> F[next macrotask or next phase]
```

### Why two queues?

`process.nextTick` is older than promises, from the early callback era. Its job: "run this after the current function returns, but before the loop continues", for example to emit an event *after* the caller has had a chance to attach a listener to the object it just received:

```js
function connect() {
  const emitter = new EventEmitter();
  process.nextTick(() => emitter.emit('ready')); // the caller attaches listeners synchronously after connect() returns
  return emitter;
}
```

Node's own streams and `http` use this pattern. Promises later introduced a microtask queue with the same idea. Today, in application code, **prefer promises and `queueMicrotask`; `process.nextTick` is rarely the right tool**, and it is easier to starve the loop with. The Node documentation recommends `setImmediate` in most cases because it is easier to reason about, and `queueMicrotask` when you want microtask timing.

### `setTimeout(fn, 0)` vs `setImmediate(fn)`

- `setTimeout(fn, 0)` really means "at least 1 ms" (Node clamps 0 to 1). It runs in the **timers** phase once the time has elapsed.
- `setImmediate(fn)` runs in the **check** phase, right after the poll phase of the current iteration.

From the **main module**, the order of the two is **not deterministic**: it depends on whether 1 ms has elapsed when the loop first reaches the timers phase. From **inside an I/O callback** (poll phase), `setImmediate` always runs first, because the check phase comes right after poll while the timers phase comes only on the next iteration.

### `async`/`await` is promises

An `async` function runs **synchronously** up to its first `await`. `await x` means: "take `x` as a promise, and run the rest of the function as a promise continuation when it settles". For a native promise that is already resolved, the continuation is queued as a microtask immediately. So:

```js
async function f() {
  console.log('A');        // synchronous, part of the caller's turn
  await null;
  console.log('B');        // microtask
}
f();
console.log('C');
// prints: A, C, B
```

Two details to remember:

- Awaiting a native promise costs **one** microtask tick (an optimization that arrived with V8 7.2, Node 12, and is now standard behavior).
- **Returning a promise from an `async` function costs extra ticks** (about three) before the caller's `.then` runs, compared to returning a plain value. It is spec behavior, and the reason for advice like "return the value, do not `return await` unless you need the try/catch".

### CommonJS vs ESM: a famous difference

In **CommonJS** (`.cjs`, or `.js` when the package is not `"type": "module"`), the main script is run by Node directly, and when it ends Node processes the `nextTick` queue first and then the microtasks:

```text
CommonJS main script:  nextTick  →  promise microtasks
```

In **ES modules** (`.mjs`, or `.js` with `"type": "module"`, which is this course's default), the module itself is evaluated inside an asynchronous machinery that already runs as a promise job. When the module body finishes, Node is *already inside microtask processing*, so the microtask queue continues draining before Node gets back to the nextTick queue:

```text
ES module main script:  promise microtasks  →  nextTick
```

This is the single most common "gotcha" in predict-the-output questions about Node. It only affects the top level of the entry module; inside callbacks (timers, I/O) both module systems behave the same: nextTick first, then promises.

### Starvation

Because both queues are drained *completely*, code that keeps adding to them never lets the event loop reach timers or I/O:

```js
function spin() { process.nextTick(spin); }   // an infinite loop that the event loop never gets to interrupt
spin();
setTimeout(() => console.log('never printed'), 0);
```

Promises behave the same way (`function loop() { Promise.resolve().then(loop); }`). Unlike a `while (true)` loop, nothing looks "synchronous", so it escapes casual review. Recursion that must yield should use `setImmediate`, which lets I/O through (see `yielder()` in Day 4's codebase section).

## Code

### The ten drills

Predict the output **before** you run each one. Write your prediction down; the learning is in the mismatches. Files go in `scratch/drills/`. Use `.mjs` for ESM and `.cjs` for CommonJS.

**Drill 1 (CommonJS), `d01.cjs`:**

```js
console.log('1 sync');
setTimeout(() => console.log('2 timeout'), 0);
setImmediate(() => console.log('3 immediate'));
process.nextTick(() => console.log('4 nextTick'));
Promise.resolve().then(() => console.log('5 promise'));
queueMicrotask(() => console.log('6 queueMicrotask'));
console.log('7 sync');
```

**Drill 2 (the same code as ESM), `d02.mjs`:** copy Drill 1 unchanged and run it with `node d02.mjs`.

**Drill 3, `d03.mjs`:**

```js
async function a() {
  console.log('a1');
  await b();
  console.log('a2');
}
async function b() {
  console.log('b');
}
console.log('start');
a();
Promise.resolve().then(() => console.log('p'));
console.log('end');
```

**Drill 4 (CommonJS), `d04.cjs`:**

```js
Promise.resolve()
  .then(() => {
    console.log('p1');
    process.nextTick(() => console.log('tick inside promise'));
  })
  .then(() => console.log('p2'));
process.nextTick(() => console.log('tick1'));
```

**Drill 5, `d05.mjs`:**

```js
setTimeout(() => console.log('t1'), 0);
setTimeout(() => {
  console.log('t2');
  Promise.resolve().then(() => console.log('t2 microtask'));
}, 0);
setTimeout(() => console.log('t3'), 0);
```

**Drill 6, `d06.mjs`:**

```js
new Promise((resolve) => {
  console.log('executor');
  resolve('x');
})
  .then(() => console.log('then 1'))
  .then(() => console.log('then 2'));

Promise.resolve()
  .then(() => console.log('other 1'))
  .then(() => console.log('other 2'));
```

**Drill 7, `d07.mjs`** (an `async` function that returns a promise):

```js
async function f() {
  return Promise.resolve('x');
}
f().then(() => console.log('f'));
Promise.resolve()
  .then(() => console.log('1'))
  .then(() => console.log('2'))
  .then(() => console.log('3'))
  .then(() => console.log('4'));
```

**Drill 8, `d08.mjs`** (inside an I/O callback):

```js
import { readFile } from 'node:fs';

readFile(import.meta.filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
  process.nextTick(() => console.log('nextTick'));
  Promise.resolve().then(() => console.log('promise'));
});
```

**Drill 9, `d09.mjs`:**

```js
Promise.reject(new Error('x'))
  .catch(() => console.log('caught'))
  .finally(() => console.log('finally'))
  .then(() => console.log('then'));
```

**Drill 10, `d10.mjs`:**

```js
import { EventEmitter } from 'node:events';

const emitter = new EventEmitter();
emitter.on('x', () => console.log('listener'));
console.log('before');
emitter.emit('x');
console.log('after');
```

<details>
<summary>Answers and reasoning</summary>

**Drill 1 (CJS):** `1 sync`, `7 sync`, `4 nextTick`, `5 promise`, `6 queueMicrotask`, then `2 timeout` and `3 immediate` in **either order**. After the main script, the nextTick queue is drained, then the microtask queue (promise job first, then the queued microtask, in FIFO order). Timeout versus immediate from the main module is not deterministic.

**Drill 2 (ESM):** `1 sync`, `7 sync`, `5 promise`, `6 queueMicrotask`, `4 nextTick`, then `2 timeout`/`3 immediate`. The module is evaluated inside a promise job, so the microtask queue keeps draining before the nextTick queue gets its turn.

**Drill 3:** `start`, `a1`, `b`, `end`, `a2`, `p`. `a()` runs synchronously through `a1` and `b`; `await b()` awaits an already-resolved promise, so the continuation (`a2`) is queued as a microtask *before* `p`'s job.

**Drill 4 (CJS):** `tick1`, `p1`, `p2`, `tick inside promise`. The nextTick queue goes first (`tick1`). Then the microtask queue is drained fully: `p1` (which adds a nextTick), and `p2`, which was queued when `p1` resolved. Only then does Node check the nextTick queue again.

**Drill 5:** `t1`, `t2`, `t2 microtask`, `t3`. Since Node 11 the queues are drained between individual timer callbacks. (Before Node 11 the output was `t1`, `t2`, `t3`, `t2 microtask`; interviewers sometimes ask about this change.)

**Drill 6:** `executor`, `then 1`, `other 1`, `then 2`, `other 2`. The executor runs synchronously. The two chains advance one step per microtask round and interleave.

**Drill 7:** `1`, `2`, `f`, `3`, `4`. Returning a promise from an `async` function adds two extra ticks before `f`'s `.then` callback runs. This follows from the specification; run it to confirm on your Node version. If you return a plain value (`return 'x'`), `f` prints first.

**Drill 8:** `nextTick`, `promise`, `immediate`, `timeout`. Inside an I/O callback, the nextTick and microtask queues are drained when the callback finishes; then the loop moves to the check phase (`immediate`); the timer is only reached on the next iteration.

**Drill 9:** `caught`, `finally`, `then`. `catch` handles the rejection and returns `undefined`; `finally` runs and passes the value through; `then` runs.

**Drill 10:** `before`, `listener`, `after`. `emit` is **synchronous**: listeners run inside the `emit` call, in the order they were added. Nothing here is asynchronous. (Day 8 builds on this.)

</details>

### Starvation demo

`starve.mjs`:

```js
let n = 0;
setTimeout(() => console.log(`timer finally fired, after ${n} nextTicks`), 0);

function spin() {
  if (++n < 1_000_000) process.nextTick(spin);
}
spin();
```

Run `node starve.mjs`. Output:

```text
timer finally fired, after 1000000 nextTicks
```

The 0 ms timer was due after 1 ms, but could not run until the nextTick queue was empty. Change the limit to `Infinity` and the process never prints, and never responds to anything.

## Build (20 min)

**Goal:** make the loop's ordering visible inside a real request, and calibrate your intuition.

**Steps**

1. Create `scratch/drills/` and write your **prediction** for each of the ten drills in `scratch/drills/predictions.md` before running anything. Then run all ten, correct yourself, and note your score. If you scored below 8, reread the draining rule and rerun the ones you missed with a pen and a queue diagram.
2. Create `src/lib/trace.mjs` exporting `trace(label)`, which prints `label` with a sequence number and a millisecond timestamp relative to the first call.
3. In a copy of your Day 4 server (`day05/server.mjs`), add `GET /trace`. In the handler, schedule these (in this order in the source) and call `trace` in each: a synchronous line `handler start`; `process.nextTick`; `Promise.resolve().then`; `setTimeout(…, 0)`; `setImmediate`; `fs.readFile(import.meta.filename, …)` with a nested `setImmediate` and `setTimeout`; a synchronous line `handler end`. Respond with the collected trace as JSON 20 ms after the first `setImmediate` fires, so the file-read callback has finished.
4. Call the endpoint ten times. Is the order stable? Which lines swap between runs, and why?

**Acceptance criteria**

```bash
curl -s localhost:3000/trace | jq -r '.[]'
```

shows `handler start` and `handler end` first and in that order, then `nextTick`, then `promise`, and the lines for timers, immediates and the I/O callback after those. A written explanation in `notes/day-005.md` states which of those steps ran in which queue or phase.

```bash
node --input-type=module -e "
import('./src/lib/trace.mjs').then(({ trace }) => { trace('a'); trace('b'); })
"
# prints two numbered lines with increasing timestamps
```

<details>
<summary>Solution</summary>

`src/lib/trace.mjs`:

```js
let seq = 0;
let t0;

export function trace(label, sink) {
  const now = performance.now();
  t0 ??= now;
  const line = `${String(++seq).padStart(2, '0')} +${(now - t0).toFixed(2)}ms ${label}`;
  if (sink) sink.push(line);
  else console.log(line);
}
```

`day05/server.mjs`:

```js
import http from 'node:http';
import { readFile } from 'node:fs';
import { trace } from '../src/lib/trace.mjs';

const server = http.createServer((req, res) => {
  if (req.url !== '/trace') {
    res.statusCode = 404;
    return res.end();
  }

  const lines = [];
  const t = (label) => trace(label, lines);

  t('handler start');
  process.nextTick(() => t('nextTick'));
  Promise.resolve().then(() => t('promise'));
  setTimeout(() => t('timeout 0'), 0);
  setImmediate(() => {
    t('immediate');
    // Respond after the I/O callback has also had a chance to run.
    setTimeout(() => {
      res.setHeader('Content-Type', 'application/json');
      res.end(JSON.stringify(lines));
    }, 20);
  });
  readFile(import.meta.filename, () => {
    t('readFile callback (poll)');
    setTimeout(() => t('  timeout 0 inside I/O'), 0);
    setImmediate(() => t('  immediate inside I/O'));
  });
  t('handler end');
});

server.listen(3000, () => console.log('listening on :3000'));
```

Typical output:

```text
handler start
handler end
nextTick
promise
immediate          <- the handler runs in the poll phase, so check (immediate) comes before the next timers phase
timeout 0
readFile callback (poll)
  immediate inside I/O    <- always before the timeout inside I/O
  timeout 0 inside I/O
```

Notes on what you see: the handler itself runs in the poll phase (the request arrived as an I/O event), so after it returns, nextTick and promise run, then the check phase (`immediate`) comes before the next timers phase. That is why, in a server handler, `immediate` usually beats `timeout 0`, but `readFile` finishes on a pool thread and its callback arrives in a later poll phase.

</details>

## Pitfalls

- **Assuming `await` yields to the event loop.** `await` yields to **microtasks**, not to I/O or timers. A loop of `await Promise.resolve()` keeps the process busy without ever letting a request through. To let the loop breathe, wait for a macrotask (`await new Promise(r => setImmediate(r))`).
- **Recursive `process.nextTick`.** Starves I/O. Node's documentation warns about it. Use `setImmediate` for recursion.
- **Emitting events synchronously from a constructor.** The caller cannot have attached a listener yet. Defer with `process.nextTick` or `queueMicrotask`.
- **`new Promise(async (resolve) => …)`.** Errors thrown after an `await` inside the async executor are not captured by the promise: they become unhandled rejections. Do not mix them.
- **Forgetting `return` or `await` in promise chains.** The next `then` runs early with `undefined`, and errors go unobserved.
- **Relying on the order of `setTimeout(0)` vs `setImmediate`** from the main module. It is nondeterministic. Tests that depend on it are flaky.
- **Believing "async" means "parallel".** Callbacks and continuations never run at the same time as your other JavaScript; they take turns on the one thread.

## Interview corner

**1. [J] What is the difference between `process.nextTick` and `setImmediate`?**
`nextTick` callbacks run right after the current operation, before the event loop continues, so they run *sooner* than `setImmediate`, whose callbacks run in the check phase of the loop. The names are historically confusing: `nextTick` fires immediately after this operation, `setImmediate` on the next trip through the loop. Excessive `nextTick` recursion can starve I/O, while `setImmediate` lets I/O run between iterations.
*Follow-up: which would you use to split a long computation?* `setImmediate`, so pending I/O gets a turn between chunks.

**2. [J] What is a microtask? Give examples.**
A job in the promise job queue: `.then/.catch/.finally` callbacks, `await` continuations and `queueMicrotask` callbacks. Microtasks run after the current JavaScript stack empties, before the event loop moves on to the next callback.
*Follow-up: do microtasks run before or after `setTimeout(fn, 0)`?* Before: microtasks run right after the current callback, while the timer waits for the timers phase.

**3. [J] What does this print? `console.log(1); setTimeout(()=>console.log(2),0); Promise.resolve().then(()=>console.log(3)); console.log(4);`**
`1`, `4`, `3`, `2`. Synchronous code first; then the promise microtask; then the timer callback in the timers phase.
*Follow-up: and if you add `process.nextTick(()=>console.log(5))` in CommonJS?* `1`, `4`, `5`, `3`, `2`: nextTick runs before promise jobs. In an ES module the order of `5` and `3` flips.

**4. [M] Why can `setTimeout(fn, 0)` and `setImmediate(fn)` come out in either order?**
From the main module, the loop starts and reaches the timers phase; whether 1 ms has passed depends on process startup speed and load. If yes, the timer fires first; if not, the loop continues to poll and check, and `setImmediate` fires first. Inside an I/O callback, the check phase follows poll directly, so `setImmediate` always wins.
*Follow-up: how would you write a test that depends on this?* I would not; I would restructure the code so the order is guaranteed, for example by chaining callbacks or awaiting explicit events.

**5. [M] How can a promise chain freeze a Node server without a `while` loop?**
Microtasks are drained completely before the loop continues. If each microtask schedules another one (for example `function loop(){ Promise.resolve().then(loop) }`), the queue never empties, so timers and I/O callbacks, including incoming requests, never run. The same applies to recursive `nextTick`.
*Follow-up: how do you process a large array of items without freezing the server?* Process in chunks and yield with `setImmediate` (or an awaited promise on `setImmediate`) between chunks, or move the work to a worker thread.

**6. [M] Why does the order of `process.nextTick` and promises differ between CommonJS and ESM?**
The entry module of a CommonJS program runs from Node's startup code, and after it finishes Node processes the nextTick queue and then microtasks. An ES module is evaluated by the async module loader as part of a promise job, so when its body ends Node is still in microtask processing, and the promise queue is drained before Node returns to the nextTick queue. It affects only the top-level of the entry module.
*Follow-up: does this matter in an Express handler?* No. Inside callbacks both behave the same: nextTick first, then promise jobs.

**7. [S] A service handles a CPU-heavy transformation of 200k rows per request. Latency of unrelated endpoints suffers. How would you restructure the code using what you know about the loop?**
First, measure event-loop delay to confirm. Then reduce the work: paginate or aggregate in SQL. If it must stay in Node, process in slices of about 10–20 ms and yield with `setImmediate` between slices, so that I/O and timers run in between; it keeps the process responsive but makes the heavy request slower overall. For consistently heavy computation, use a worker thread pool, so the main thread only coordinates. Awaiting promises between slices is not enough, since microtasks do not let I/O run.
*Follow-up: what are the downsides of chunking?* Greater total latency for the heavy request, more complex code, and shared mutable state between chunks needs care, since other requests run in between.

**8. [S] Explain how `await` is compiled and why `return await` differs from `return` in an `async` function.**
`await` suspends the function and subscribes its continuation to the awaited promise, which resumes it as a microtask. For a promise that is already resolved, that costs one microtask tick. `return somePromise` in an async function resolves the function's own promise with a thenable, which needs extra ticks (a job to call `then` on it, then a reaction). `return await somePromise` is *semantically* different only inside `try/catch`: without `await`, a rejection of the returned promise escapes the `catch` block of the same function; with it, the `catch` handles it. So I use `return await` inside `try` blocks and plain `return` elsewhere.
*Follow-up: any stack-trace benefit?* `return await` keeps the awaiting function in the async stack trace, which helps debugging.

## Further reading

- Node.js docs, `process.nextTick()` vs `setImmediate()` and the event loop: https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
- Node.js docs, `queueMicrotask`: https://nodejs.org/api/globals.html#queuemicrotaskcallback
- MDN, "Using promises": https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises
