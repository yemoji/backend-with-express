# Day 7: Review (Week 1)

**Day 7 · Phase 0: The server runtime · Week 1 · Level: Junior**

Today you consolidate Days 1–6. There is no new material. The hour goes like this:

| Minutes | Activity |
| ------- | -------- |
| 0–10 | Explain the event loop out loud in 3 minutes, as if at a whiteboard. Compare with the model answer below only afterwards. |
| 10–30 | The 15-question quiz. Answer aloud or in writing before opening any `<details>`. |
| 30–50 | Lab checkpoint W1: make sure your project passes every check. |
| 50–60 | Self-assessment. Write down your three weakest topics and reread those days tomorrow morning. |

## Goal

By the end of today you can:

- explain the Node.js event loop in 3 minutes, drawing the phases and the two microtask queues;
- answer questions on HTTP messaging, headers, the runtime and modules at junior level without hesitation, and at mid and senior level with structure;
- show a TypeScript strict + ESM project that serves `/health` and a cacheable `/products` over the raw `http` module.

## Explain it in 3 minutes: the event loop

Practise this on a whiteboard or a sheet of paper. Draw first, speak second. A good answer has this skeleton:

1. **The setup (30 s).** "Node runs my JavaScript on one thread. V8 executes the JavaScript; libuv provides the event loop, non-blocking I/O and a thread pool. A server is mostly waiting, and waiting does not need a thread."
2. **The loop (60 s).** Draw six boxes in a circle: timers, pending callbacks, idle/prepare, poll, check, close. "Timers runs expired `setTimeout`/`setInterval` callbacks. Poll runs I/O callbacks and, when there is nothing to do, waits for new events. Check runs `setImmediate`. Close runs close handlers."
3. **The queues between callbacks (45 s).** "After the main script and after every callback, Node drains `process.nextTick` first, then promise microtasks, repeating until both are empty. So `await` continuations run before the next timer or I/O callback."
4. **The thread pool (30 s).** "File system calls, DNS lookup, async crypto and zlib run on a pool of 4 threads by default. Network sockets do not use it."
5. **The consequence (15 s).** "Anything that keeps the JS thread busy delays every request: a long loop, sync I/O, huge JSON parsing, a bad regex. That is why you never block the loop, and you measure event-loop delay."

Check yourself: did you mention microtask starvation, the thread-pool size, and what "blocking" means in practice? If not, add them.

## Quiz (15 questions)

Answers are hidden. Try first.

**1. [J]** List the steps that happen between a client deciding to call `https://api.example.com/products` and the first byte of the response arriving. Which steps cost a round trip?

<details><summary>Answer</summary>

DNS lookup (cached after the first time), TCP three-way handshake (1 RTT), TLS handshake (1 RTT in TLS 1.3), then the HTTP request travels to the server, the server processes it and the first byte comes back (1 RTT plus processing). A reused keep-alive connection skips the TCP and TLS steps.

</details>

**2. [J]** A user is logged in but tries to delete a product they are not allowed to delete. Which status code do you return? What if the token is missing?

<details><summary>Answer</summary>

403 Forbidden for the logged-in user without permission. 401 Unauthorized if the token is missing or invalid.

</details>

**3. [J]** Which of GET, POST, PUT, DELETE, PATCH are safe? Which are idempotent?

<details><summary>Answer</summary>

Safe: GET only (plus HEAD and OPTIONS). Idempotent: GET, PUT, DELETE (and HEAD and OPTIONS). POST is neither. PATCH is not guaranteed idempotent.

</details>

**4. [J]** A client sends a JSON body with `Content-Type: text/plain`. What should a well-behaved JSON API do?

<details><summary>Answer</summary>

Reject it with 415 Unsupported Media Type (or parse leniently only if documented). The content type decides which parser runs; guessing invites bugs and security issues.

</details>

**5. [J]** What does this print in CommonJS? `console.log('a'); setTimeout(() => console.log('b'), 0); Promise.resolve().then(() => console.log('c')); console.log('d');`

<details><summary>Answer</summary>

`a`, `d`, `c`, `b`. Synchronous lines first, then the promise microtask, then the timer in the timers phase.

</details>

**6. [M]** Why is `res.setHeader('Content-Length', body.length)` a bug for JSON that contains the text `Écrou`?

<details><summary>Answer</summary>

`.length` counts UTF-16 code units, while `Content-Length` counts bytes. `É` is two bytes in UTF-8, so the header is one byte short; the client stops reading early, truncating the body and possibly corrupting the next response on a keep-alive connection. Use `Buffer.byteLength(body)` or let `res.end(body)` set it.

</details>

**7. [M]** Describe the ETag flow and what it saves. How does `no-cache` differ from `no-store`?

<details><summary>Answer</summary>

The server sends `ETag` with the response. After the cached copy goes stale the client sends `If-None-Match: <etag>`. If the resource is unchanged the server returns `304 Not Modified` with no body. It saves transfer and parsing, though the server still checks. `no-cache` allows storing but demands revalidation before reuse; `no-store` forbids storing.

</details>

**8. [M]** Login requests are bursty and `pbkdf2` is slow. Why might unrelated file reads and DNS lookups slow down during a burst?

<details><summary>Answer</summary>

They share libuv's thread pool, which has 4 threads by default. Password hashing occupies all four, so file system and DNS jobs queue behind it. Mitigate with a deliberately sized pool, rate limiting, or dedicated workers for hashing.

</details>

**9. [M]** What does it mean to block the event loop, and how do you detect it in a running service?

<details><summary>Answer</summary>

The JS thread is busy, so no other callback (requests, timers, I/O) runs. Detect it with event-loop delay metrics (`monitorEventLoopDelay` or timer drift), rising latency across unrelated endpoints and one CPU core pinned at 100% while the rest idle. A CPU profile finds the cause.

</details>

**10. [M]** Why does `process.nextTick` run before promise callbacks in CommonJS but after them at the top level of an ES module?

<details><summary>Answer</summary>

After a CommonJS main script, Node processes the nextTick queue and then microtasks. An ES module is evaluated inside a promise job, so when its body ends Node is still draining microtasks, and the promise queue is drained before the nextTick queue is checked. Inside callbacks both behave the same.

</details>

**11. [M]** Why do TypeScript files in a `NodeNext` project import siblings as `./x.js`?

<details><summary>Answer</summary>

ESM relative imports must name the file that exists at runtime, and after compilation that file is `x.js`. TypeScript maps `./x.js` back to `./x.ts` when type-checking. Without the extension the compiled program would fail to resolve the import.

</details>

**12. [M]** A load balancer returns 502 for some requests and 504 for others. What does each indicate about your Node service?

<details><summary>Answer</summary>

502: the proxy got an invalid response or the connection was closed or reset (a crash, a restart, or an idle-timeout mismatch). 504: your process was alive but did not answer within the proxy's timeout (slow query, blocked event loop, stuck dependency).

</details>

**13. [S]** You operate a service called from another continent (RTT 150 ms). Latency of the first request in each session is about 700 ms and later requests are about 200 ms. Explain and propose improvements.

<details><summary>Answer</summary>

The first request pays DNS, TCP and TLS setup (about 3 RTT = 450 ms) plus the request round trip and processing. Later requests reuse the connection and pay only the request round trip. Improve with: connection reuse and keep-alive on clients and pools, TLS 1.3 and session resumption, terminating TLS at an edge or CDN close to the user, HTTP/2 or HTTP/3 to reduce connections and recovery stalls, caching responses (so some requests never travel), and DNS caching or a longer TTL. Check that the server's keep-alive timeout is not shorter than the client's reuse window.

</details>

**14. [S]** A Node API shows p99 latency spikes, one CPU core at 100% and the others idle. Walk through diagnosis and options.

<details><summary>Answer</summary>

Confirm event-loop saturation with loop-delay metrics, then take a CPU profile or flame graph to find the hot function (large JSON serialization, sync crypto, regex backtracking, loops over large result sets). Fix in order: do less (cache, paginate, select fewer fields, push aggregation to the database); make it incremental (chunk with `setImmediate`, stream); offload (worker threads or a queue and worker service); then scale out with more processes. More processes raise capacity but do not remove per-request blocking.

</details>

**15. [S]** Compare HTTP/1.1, HTTP/2 and HTTP/3 in terms of head-of-line blocking and what you would run between a load balancer and a Node service.

<details><summary>Answer</summary>

HTTP/1.1: one request at a time per connection (HOL at the HTTP level), so clients use several connections. HTTP/2: multiplexed streams over one TCP connection; removes HTTP-level HOL but one lost packet stalls all streams (TCP-level HOL). HTTP/3 (QUIC over UDP): independent streams, faster setup, connection migration; costs more CPU and some networks block UDP. Between a load balancer and a Node service on a fast private network I normally use plain HTTP/1.1 with keep-alive: RTT is tiny, Node's `http` module is the mature path, and the edge (CDN or load balancer) already terminates HTTP/2 and HTTP/3 for clients.

</details>

## Lab checkpoint W1

Full text: [lab/checkpoints.md, W1](../../lab/checkpoints.md#w1--day-7-runtime-basics).

**State.** TypeScript strict + ESM project with `npm run dev` (tsx) and `npm run typecheck`. A raw `node:http` server with `GET /health` and a read-only `GET /products` that has `Content-Type`, `Content-Length`, `Cache-Control` and an `ETag`. `src/lib/loop-lag.ts` exists. `docs/api-contract.md` lists every planned route.

**Do this now.**

1. Convert `src/lib/loop-lag.mjs` (Day 4) to TypeScript (`loop-lag.ts`): add types for the options and the snapshot. Import it from `src/server.ts` and add `lagMs` to the `/health` response. Update `docs/` and notes if needed.
2. Run the checks:

```bash
curl -i localhost:3000/health                # 200, {"status":"ok","lagMs":0}
curl -i localhost:3000/products              # 200, JSON array, has ETag
curl -i -H 'If-None-Match: <etag from above>' localhost:3000/products   # 304, no body
npm run typecheck                            # exits 0
node scripts/check-contract.mjs              # contract ok
```

3. Commit: `git add . && git commit -m "day-007: checkpoint W1"`.

<details>
<summary>Reference for the loop-lag conversion</summary>

```ts
import { monitorEventLoopDelay } from 'node:perf_hooks';

export interface LoopLagSnapshot {
  lagMs: number;
  p50: number;
  p99: number;
  max: number;
}

export interface LoopLagMonitor {
  stop(): void;
  snapshot(): LoopLagSnapshot;
}

export interface LoopLagOptions {
  intervalMs?: number;
  onSample?: (lagMs: number) => void;
}

export function startLoopLagMonitor({ intervalMs = 100, onSample }: LoopLagOptions = {}): LoopLagMonitor {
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
  timer.unref();

  return {
    stop() {
      clearInterval(timer);
      histogram.disable();
    },
    snapshot() {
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

In `server.ts`, `const monitor = startLoopLagMonitor();` and in the health route `sendJson(res, 200, { status: 'ok', lagMs: monitor.snapshot().lagMs }, ...)`. Note the exported name stays the same, so only the import path changes (`./lib/loop-lag.js`).

</details>

**Common failures**

| Symptom | Likely cause |
| ------- | ------------ |
| `ERR_MODULE_NOT_FOUND` | A relative import is missing its `.js` extension |
| `typecheck` complains about `performance` or `process` | `@types/node` is not installed, or `types` in `tsconfig` excludes it |
| ETag differs on every request | You hash something that includes a timestamp, or `JSON.stringify` order changes |
| 304 never happens | You compare the raw header with the ETag, ignoring the `W/` prefix, a list, or `*` |

## Explain these out loud

Say each in 60–90 seconds. If you cannot, mark the day to reread.

1. What happens between typing a URL and receiving the response (Day 1).
2. Safe and idempotent: definitions, one example of each, and why retries depend on it (Day 2).
3. Cookie attributes `HttpOnly`, `Secure`, `SameSite`, `Domain`, `Max-Age` (Day 3).
4. How a body's length is communicated: `Content-Length` and chunked (Day 3).
5. Why one thread handles thousands of connections, and what the thread pool is for (Day 4).
6. The order of nextTick, promises, timers and immediates, in CJS and ESM (Day 5).
7. CJS versus ESM, and what `tsc`, `tsx` and Node's type stripping each do (Day 6).

## Self-assessment

Tick honestly. Anything unticked goes on tomorrow's reread list.

- [ ] I can explain DNS, TCP and TLS costs and why connection reuse matters.
- [ ] I can state which method is safe/idempotent without looking at the table.
- [ ] I use 400, 401, 403, 404, 409, 422 and 5xx codes correctly and can explain the confusing pairs.
- [ ] I know what `Content-Type`, `Content-Length`, `ETag`, `Cache-Control`, `Set-Cookie` do on the server side.
- [ ] I can draw the event-loop phases and place timers, I/O, `setImmediate`, nextTick and promises.
- [ ] I got at least 8 of the 10 Day 5 drills right on the first try (or I now understand each miss).
- [ ] I can explain what blocks the loop and how I would detect it.
- [ ] I can set up a TypeScript strict + ESM project from nothing and explain every `tsconfig` option I used.
- [ ] My W1 checkpoint passes.
- [ ] I wrote three interview answers in my own words every day this week.

Next: [Day 8: EventEmitter](../week-02/day-008-eventemitter.md).
