# Day 125: Resilience: timeouts and cancellation, retries with backoff and jitter, circuit breakers, bulkheads, fallbacks

**Day 125 · Phase 6: Architecture · Week 18 · Level: Senior**

## Goal

By the end of today you can:

- explain how one slow dependency takes down its callers (cascading failure), and put a timeout on every remote call with `AbortSignal.timeout` and `AbortSignal.any`, knowing exactly what is aborted and what is not;
- design a retry policy (which errors, how many attempts, exponential backoff with full jitter, `Retry-After`, a total deadline, one layer only) and show with numbers what jitter does to a recovering service;
- implement a circuit breaker and a bulkhead by hand, say what each costs, and combine them with fallbacks into a payment client for Stockroom.

## Recall (10 min)

1. (Day 124) Stockroom's Postgres has one synchronous replica and the replica dies. What happens to writes, and which side of CAP is that?
2. (Day 120) Why is a slow dependency more dangerous than a dependency that is down?
3. (Day 104) What is a request timeout budget, and how does it travel from the API to the services it calls?

<details>
<summary>Answers</summary>

1. Every commit waits for a replica that will not answer, so writes block: Postgres chose consistency over availability. Cancelling the wait gives the client success with a warning that the transaction committed locally but may not be replicated. Fix with `ANY 1 (r1, r2)` or by dropping to asynchronous replication and accepting possible loss on failover.
2. A dependency that is down fails fast (connection refused in milliseconds). A slow one makes every caller wait until its timeout, holding sockets, memory and often a database connection, so in-flight work piles up and the caller itself becomes slow or runs out of resources.
3. The total time the original caller is willing to wait. The API creates one `AbortSignal` per request (client disconnect or budget elapsed) and passes the **remaining** time to each downstream call (a header such as `X-Request-Timeout-Ms` minus a margin), so nothing keeps working after the caller has given up.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows, everything on one machine: a payment stub (`node:http`) that answers 503 during a scripted outage, clients using global `fetch`, and a shared `http.Agent` for the bulkhead test.

### How failures cascade

Little's law ties three numbers together: **requests in flight = arrival rate × time each request takes**. At 200 requests per second and 50 ms each, 10 requests are in flight. If a dependency slows down so that each request now waits 10 seconds, the same traffic means **2,000** requests in flight. Each holds a socket, memory, perhaps a database connection from a pool of 10 (Day 100). The pool empties, requests that do not even use the slow dependency wait for a connection, the service's own latency explodes, and its callers start piling up in turn. That is a cascading failure, and it starts from a **slow** dependency, not a dead one.

The defences, in the order you apply them:

| Defence | What it bounds |
| ------- | -------------- |
| **Timeout** | how long one call may take |
| **Retry** (bounded, with backoff and jitter) | how hard you insist on a transient failure |
| **Circuit breaker** | how long you keep calling something that is failing |
| **Bulkhead** | how much of your capacity one dependency may occupy |
| **Fallback** | what you answer when the call cannot succeed |
| **Load shedding** (Day 104) | how much work you accept in the first place |

### Timeouts and cancellation

Every remote call gets a timeout: HTTP, gRPC, database queries, Redis commands, broker confirms. Choose it from the dependency's measured latency (its p99 plus a margin), not from a round number, and keep it **inside the caller's remaining budget**: a call with a 5 s timeout inside a request that has 300 ms left is a waste.

In Node, cancellation is expressed with `AbortSignal`. What the Code section measured:

| Signal | What `fetch` rejects with | After |
| ------ | ------------------------- | ----- |
| `AbortSignal.timeout(200)` | `TimeoutError` (a `DOMException`, code 23) | 214 ms |
| `controller.abort()` | `AbortError` | 108 ms |
| `AbortSignal.any([AbortSignal.timeout(1000), budget.signal])`, budget aborted with `new Error('request budget exhausted')` | **that error**: the signal's reason | 157 ms |
| `setTimeout(5000)` from `node:timers/promises` with `AbortSignal.timeout(100)` | `AbortError` whose `cause` is the `TimeoutError` | 110 ms |
| `AbortSignal.timeout(300)`, headers after 9 ms, body slow | the **body read** rejects with `TimeoutError` | 316 ms |

Three things follow:

1. **`fetch` rejects with the signal's reason.** Classify errors by `name` (`TimeoutError`, `AbortError`) or by your own reason objects, not by message text. A timeout wrapped in `AbortSignal.any` keeps its identity.
2. **The same signal covers the body.** A server that sends headers quickly and then trickles the body is still bounded, as long as you pass the signal to `fetch` and read the body before it fires.
3. **Cancellation is cooperative and local.** Aborting stops **your** waiting and closes **your** socket. The server may already have done the work: the payment may be captured although you saw a timeout. A timeout on a non-idempotent call produces an **unknown outcome**, which is why such calls carry an idempotency key (Day 34, Day 123) and why the follow-up is "find out", not "do it again blindly". On the database side the equivalent is `statement_timeout`, because closing the client connection does not reliably stop a running query (Day 104).

**Deadline propagation.** A request with a 3 s budget that calls service B, which calls C, should not let B give C a fresh 3 s. Pass the remaining time (Day 104's `X-Request-Timeout-Ms`, gRPC's built-in deadline, Day 110), and derive every timeout as `min(own limit, remaining - margin)`.

### Retries

Retry only when another attempt can succeed **and** is safe:

| Retry | Do not retry |
| ----- | ------------ |
| connection refused or reset, DNS hiccups | `400`, `401`, `403`, `404`, `409`, `422`: the same request fails the same way |
| timeouts, **if** the operation is idempotent or carries an idempotency key | non-idempotent calls without a key (a second charge) |
| `502`, `503`, `504` | the caller's deadline is spent |
| `429`, after the time in `Retry-After` | the circuit is open (Day 125's breaker answers for the dependency) |

**Backoff and jitter.** Retrying immediately hammers a struggling service. Exponential backoff spaces attempts (`base × 2^attempt`, capped). But if many clients failed at the same moment, they also back off **in step** and come back together. **Jitter** randomises the wait; "full jitter" waits a uniform random time between 0 and the exponential cap.

Measured with 100 clients paying at the same instant during a 1 s outage, retrying until a 3 s deadline:

| Policy | Succeeded | Calls to the stub | Largest burst in one 50 ms window after recovery |
| ------ | --------- | ----------------- | ------------------------------------------------ |
| No retry | 0 / 100 | 100 | 0 |
| Backoff, no jitter (100, 200, 400, 800 ms, cap 1 s) | 100 / 100 | 500 | **53 and 100** (two runs) |
| Backoff, full jitter (same caps) | 100 / 100 | 588 and 609 | **15 and 11** |

Without jitter, every client's fifth attempt landed in the same 50 ms window: up to 100 simultaneous requests hitting a service that had just recovered, which is how a recovering service is knocked over again. Full jitter spread them out (11–15 per window). The cost is visible too: jitter shortens the average wait, so clients made about 20% more calls in total. That is the right trade for a recovering dependency; if total calls matter more, use "equal jitter" (half fixed, half random) or a larger base.

**Retry budgets and amplification.** Limit attempts (3 is common) **and** total time (the deadline). Then think about the whole call graph: if the API retries 3 times, the service it calls retries 3 times and that service's database client retries 3 times, one user request can become 27 database attempts during an incident. Retry at **one** layer, usually the one closest to the failure that knows whether the operation is idempotent, and consider a fleet-wide budget (retries at most 10% of requests) so retries cannot multiply load when everything is failing.

**`Retry-After`.** A `429` or `503` with `Retry-After` (seconds or an HTTP date) tells you when to come back; honour it, capped by your deadline. Stockroom's own load shedder sends it (Day 104).

### Circuit breakers

A breaker sits in front of one dependency and remembers recent results:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failures reach the threshold<br/>(e.g. 5 in a row, or 50% of the last 20 calls)
    Open --> HalfOpen: cool-down elapsed (e.g. 10 s)
    HalfOpen --> Closed: the trial call succeeds
    HalfOpen --> Open: the trial call fails
    Open --> Open: calls fail immediately (CircuitOpen)
```

- **Closed**: calls go through; failures are counted.
- **Open**: calls fail **immediately** without touching the network. The dependency gets room to recover, and callers stop waiting for timeouts.
- **Half-open**: after the cool-down, a few trial calls are let through; success closes the breaker, failure opens it again.

What counts as a failure: timeouts, connection errors and `5xx`. A `4xx` is the caller's problem and must not open the breaker (otherwise one buggy client can cut everyone off). Use a **failure rate over a window with a minimum number of calls** in production, so three failures out of three calls at 3 a.m. do not open it; the demo uses consecutive failures for simplicity.

Measured with steady traffic (600 payments over 3 s, 200 per second, 3 attempts each with full jitter) through a 1 s outage:

| | Succeeded | Failed | Calls reaching the stub during the outage | Median time to fail |
| - | --------- | ------ | ----------------------------------------- | ------------------- |
| No breaker | 432–435 | 165–168 | **554–559** | 159–160 ms |
| Breaker (5 failures, 250 ms cool-down) | 378–381 | 219–222, **all fast-failed** | **8–10** | **0 ms** |

```text
breaker transitions: closed->open@518ms open->half-open@783ms half-open->open@784ms open->half-open@1047ms
  half-open->open@1048ms open->half-open@1312ms half-open->open@1313ms open->half-open@1577ms half-open->closed@1593ms
```

Read the trade-off honestly. The breaker cut the load on the failing dependency by a factor of about 60 and made failures instant, which is what protects the **caller's** resources and lets the dependency recover. It also cost about 55 successes: the outage ended at 1,500 ms, but the breaker only probed again at 1,577 ms and closed at 1,593 ms, and calls in between were refused although the stub was already healthy. Shorter cool-downs recover faster and probe more; longer ones protect more. A breaker is for dependencies whose failures last long enough to matter, not for single blips.

Breakers are **per process**: each api instance learns on its own, which is usually fine. Expose the state as a metric (`0` closed, `1` open, `2` half-open) and alert on it.

### Bulkheads

A ship's bulkheads keep one flooded compartment from sinking the ship. In a service, a bulkhead gives each dependency its **own limited share** of a resource, so one slow dependency cannot occupy all of it.

Node has one JavaScript thread, so the shared resources are not threads but: a database pool, an HTTP agent's sockets, memory for in-flight requests, a worker-thread pool (Day 94). Measured with an `http.Agent` limited to 10 sockets **in total** (`maxTotalSockets: 10`) and a payments dependency that takes 2 s:

| | One fast catalog call, made while 50 payment calls are in flight | Payment calls |
| - | --------------------------------------------------------------- | ------------- |
| Shared pool, no bulkhead | **9,987 ms** (queued behind five waves of payment calls) | 50 ok, after 10 s |
| Bulkhead on payments: 5 concurrent + 5 queued | **2 ms** | 10 ok, **40 rejected at once** |

Two details from the measurement: `maxSockets` alone did **not** reproduce the problem, because it is a limit **per origin** (host and port), so each dependency already had its own 10 sockets; the starvation appears with `maxTotalSockets`, or, much more often in practice, with one database pool shared by fast and slow work. And the bulkhead's queue must be **bounded**: an unbounded queue only moves the pile-up from sockets into memory.

Typical bulkheads in a Node service: a concurrency limit per remote dependency; separate database pools (or PgBouncer pools) for the request path and for reports and exports; separate worker processes for background jobs (Stockroom's api and worker); per-tenant limits (Day 128).

### Fallbacks

When a call cannot succeed (breaker open, bulkhead full, timeout), decide what the caller gets:

- **Stale data**: the last cached price list, marked with its age.
- **A default or a reduced feature**: a product page without recommendations.
- **Defer the work**: accept the order as `pending` and let the saga charge later (Day 123). For payments this is usually the best fallback: the outbox and the queue absorb the outage.
- **Fail fast and clearly**: `503` with `Retry-After` and an error code, rather than a 30 s hang.

A fallback that calls another remote service can fail too; a fallback that is never exercised is broken when you need it. Test them like features.

### Libraries

The roadmap names no resilience library, so the course writes the breaker and the bulkhead by hand (each is about 30 lines). In production you may prefer a maintained library such as `opossum` (circuit breaker) or `cockatiel` (retry, breaker, bulkhead, timeout policies); they implement the same states and options, plus rolling windows and events. Check their current APIs before using them; the course does not install them.

## Code (20 min)

No dependencies beyond Node and TypeScript (`npm i -D tsx typescript @types/node`).

### 1. What an abort does

```ts
// d125/abort-facts.ts: what fetch and timers do when an AbortSignal fires.
import http from 'node:http';
import { once } from 'node:events';
import type { AddressInfo } from 'node:net';
import { setTimeout as sleep } from 'node:timers/promises';

const slowHeaders = http.createServer((_q, res) => { setTimeout(() => res.end('late'), 2000); });   // answers after 2 s
const slowBody = http.createServer((_q, res) => { res.writeHead(200); res.write('a'); setTimeout(() => res.end('b'), 2000); });
slowHeaders.listen(0); slowBody.listen(0);
await Promise.all([once(slowHeaders, 'listening'), once(slowBody, 'listening')]);
const url = (s: http.Server) => `http://localhost:${(s.address() as AddressInfo).port}/`;
const err = (e: unknown) => e as Error & { code?: number; cause?: Error };

let t = Date.now();
try { await fetch(url(slowHeaders), { signal: AbortSignal.timeout(200) }); }
catch (e) { console.log(`1. AbortSignal.timeout(200): ${err(e).name} (${err(e).constructor.name}, code ${err(e).code}) after ${Date.now() - t} ms`); }

t = Date.now();
const ac = new AbortController();
setTimeout(() => ac.abort(), 100);
try { await fetch(url(slowHeaders), { signal: ac.signal }); }
catch (e) { console.log(`2. controller.abort(): ${err(e).name} after ${Date.now() - t} ms`); }

t = Date.now();
const budget = new AbortController();                                  // e.g. the request's deadline (Day 104)
setTimeout(() => budget.abort(new Error('request budget exhausted')), 150);
try { await fetch(url(slowHeaders), { signal: AbortSignal.any([AbortSignal.timeout(1000), budget.signal]) }); }
catch (e) { console.log(`3. AbortSignal.any([timeout(1000), budget]): ${err(e).name}: ${err(e).message} after ${Date.now() - t} ms`); }

t = Date.now();
try { await sleep(5000, undefined, { signal: AbortSignal.timeout(100) }); }
catch (e) { console.log(`4. timers/promises sleep: ${err(e).name}, cause ${err(e).cause?.name}, after ${Date.now() - t} ms`); }

t = Date.now();
try {
  const r = await fetch(url(slowBody), { signal: AbortSignal.timeout(300) });
  console.log(`5. headers after ${Date.now() - t} ms (status ${r.status}); reading the body...`);
  await r.text();
} catch (e) { console.log(`5. body read aborted by the same signal: ${err(e).name} after ${Date.now() - t} ms`); }

slowHeaders.closeAllConnections(); slowBody.closeAllConnections(); slowHeaders.close(); slowBody.close();
```

Run: `npx tsx d125/abort-facts.ts`.

```text
1. AbortSignal.timeout(200): TimeoutError (DOMException, code 23) after 214 ms
2. controller.abort(): AbortError after 108 ms
3. AbortSignal.any([timeout(1000), budget]): Error: request budget exhausted after 157 ms
4. timers/promises sleep: AbortError, cause TimeoutError, after 110 ms
5. headers after 9 ms (status 200); reading the body...
5. body read aborted by the same signal: TimeoutError after 316 ms
```

### 2. Retries, jitter and a circuit breaker during an outage

```ts
// d125/resilience.ts: a payment stub that has an outage, and clients with different retry policies and a circuit breaker.
import http from 'node:http';
import { once } from 'node:events';
import { setTimeout as sleep } from 'node:timers/promises';

// ---------- the dependency: fails with 503 between outageFrom and outageUntil ----------
let outageUntil = 0;
let outageFrom = 0;
let arrivals: number[] = [];
const stub = http.createServer((_req, res) => {
  arrivals.push(Date.now());
  if (Date.now() < outageUntil && Date.now() >= outageFrom) { res.writeHead(503).end(); return; }
  setTimeout(() => res.writeHead(200, { 'content-type': 'application/json' }).end('{"status":"captured"}'), 5);
});
stub.keepAliveTimeout = 5000;
stub.listen(0); await once(stub, 'listening');
const URL = `http://localhost:${(stub.address() as { port: number }).port}/payments`;

// ---------- building blocks ----------
class RetryableError extends Error {}
class CircuitOpenError extends Error { constructor() { super('circuit open'); this.name = 'CircuitOpenError'; } }

async function callOnce(signal: AbortSignal): Promise<void> {
  const res = await fetch(URL, { method: 'POST', signal: AbortSignal.any([signal, AbortSignal.timeout(300)]) });
  await res.arrayBuffer();
  if (res.status >= 500 || res.status === 429) throw new RetryableError(`status ${res.status}`);
}

type Backoff = (attempt: number) => number;
const noJitter: Backoff = (a) => Math.min(1000, 100 * 2 ** a);                  // 100, 200, 400, 800 ms
const fullJitter: Backoff = (a) => Math.random() * Math.min(1000, 100 * 2 ** a); // uniform in [0, cap)

async function withRetry(fn: () => Promise<void>, backoff: Backoff, maxAttempts: number, signal: AbortSignal) {
  for (let attempt = 0; ; attempt++) {
    try { return await fn(); } catch (e) {
      const retryable = e instanceof RetryableError || (e as Error).name === 'TimeoutError';
      if (!retryable || attempt + 1 >= maxAttempts) throw e;
      await sleep(backoff(attempt), undefined, { signal });                       // the wait respects the caller's budget
    }
  }
}

class CircuitBreaker {
  private state: 'closed' | 'open' | 'half-open' = 'closed';
  private failures = 0;
  private openedAt = 0;
  private probing = false;
  transitions: string[] = [];
  constructor(private readonly threshold: number, private readonly coolDownMs: number) {}
  async run<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.openedAt < this.coolDownMs) throw new CircuitOpenError();
      this.move('half-open');
    }
    if (this.state === 'half-open') {
      if (this.probing) throw new CircuitOpenError();                               // one trial call at a time
      this.probing = true;
    }
    try {
      const out = await fn();
      if (this.state === 'half-open') this.move('closed');
      this.failures = 0;
      return out;
    } catch (e) {
      if (this.state === 'half-open' || ++this.failures >= this.threshold) { this.move('open'); this.openedAt = Date.now(); }
      throw e;
    } finally { if (this.state !== 'half-open') this.probing = false; }
  }
  private move(to: 'closed' | 'open' | 'half-open') {
    if (to === this.state) return;
    this.transitions.push(`${this.state}->${to}@${Date.now() - t0}ms`);
    this.state = to;
    if (to !== 'half-open') this.probing = false;
  }
}

// ---------- Part A: 100 clients pay at the same moment; 1 s outage; retry until a 3 s deadline ----------
let t0 = 0;
function histogram(from: number) {
  const buckets = new Map<number, number>();
  for (const a of arrivals) { if (a - t0 < from) continue; const b = Math.floor((a - t0) / 50); buckets.set(b, (buckets.get(b) ?? 0) + 1); }
  return Math.max(0, ...buckets.values());
}
async function partA(name: string, backoff: Backoff | null) {
  arrivals = []; t0 = Date.now(); outageFrom = t0; outageUntil = t0 + 1000;
  const client = async () => {
    const deadline = AbortSignal.timeout(3000);                                     // the caller's whole budget
    if (!backoff) return callOnce(deadline);
    return withRetry(() => callOnce(deadline), backoff, Infinity, deadline);
  };
  const results = await Promise.allSettled(Array.from({ length: 100 }, client));
  const ok = results.filter((r) => r.status === 'fulfilled').length;
  console.log(`${name.padEnd(22)} ok=${String(ok).padStart(3)}/100  calls=${String(arrivals.length).padStart(4)}  retry-peak/50ms=${String(histogram(50)).padStart(3)}  first-call-after-recovery-peak/50ms=${String(peakAfterRecovery()).padStart(3)}`);
}
function peakAfterRecovery() {
  const buckets = new Map<number, number>();
  for (const a of arrivals) { if (a < outageUntil) continue; const b = Math.floor((a - outageUntil) / 50); buckets.set(b, (buckets.get(b) ?? 0) + 1); }
  return Math.max(0, ...buckets.values());
}

// ---------- Part B: steady 200 payments/s for 3 s; outage from 0.5 s to 1.5 s ----------
async function partB(name: string, breaker: CircuitBreaker | null) {
  arrivals = []; t0 = Date.now();
  outageFrom = t0 + 500; outageUntil = t0 + 1500;
  const failLatency: number[] = []; let ok = 0, failed = 0, fastFailed = 0;
  const calls: Promise<void>[] = [];
  for (let i = 0; i < 600; i++) {
    calls.push((async () => {
      await sleep(i * 5);
      const start = Date.now();
      const deadline = AbortSignal.timeout(2000);
      const attempt = () => callOnce(deadline);
      try {
        await withRetry(breaker ? () => breaker.run(attempt) : attempt, fullJitter, 3, deadline);
        ok++;
      } catch (e) { failed++; if (e instanceof CircuitOpenError) fastFailed++; failLatency.push(Date.now() - start); }
    })());
  }
  await Promise.all(calls);
  const during = arrivals.filter((a) => a >= outageFrom && a < outageUntil).length;
  failLatency.sort((a, b) => a - b);
  const p50 = failLatency[Math.floor(failLatency.length / 2)] ?? 0;
  console.log(`${name.padEnd(22)} ok=${ok}/600 failed=${failed} (fast-failed ${fastFailed})  calls-to-stub-during-outage=${during}  p50-time-to-fail=${p50}ms`);
}

console.log('Part A: retry storm (no breaker)');
await partA('no retry', null);                    await sleep(1500);
await partA('backoff, no jitter', noJitter);      await sleep(1500);
await partA('backoff, full jitter', fullJitter);  await sleep(1500);
console.log('Part B: steady traffic through a 1 s outage (3 attempts, full jitter)');
await partB('no breaker', null);                  await sleep(1500);
const breaker = new CircuitBreaker(5, 250);
await partB('breaker(5 fails, 250ms)', breaker);
console.log('breaker transitions:', breaker.transitions.join(' '));
stub.close(); stub.closeAllConnections();
```

Run: `npx tsx d125/resilience.ts` (about 15 s). Two runs:

```text
Part A: retry storm (no breaker)
no retry               ok=  0/100  calls= 100  retry-peak/50ms= 64  first-call-after-recovery-peak/50ms=  0
backoff, no jitter     ok=100/100  calls= 500  retry-peak/50ms= 83  first-call-after-recovery-peak/50ms= 53
backoff, full jitter   ok=100/100  calls= 588  retry-peak/50ms= 59  first-call-after-recovery-peak/50ms= 15
Part B: steady traffic through a 1 s outage (3 attempts, full jitter)
no breaker             ok=435/600 failed=165 (fast-failed 0)  calls-to-stub-during-outage=554  p50-time-to-fail=159ms
breaker(5 fails, 250ms) ok=378/600 failed=222 (fast-failed 222)  calls-to-stub-during-outage=10  p50-time-to-fail=0ms

Part A: retry storm (no breaker)
no retry               ok=  0/100  calls= 100  retry-peak/50ms= 96  first-call-after-recovery-peak/50ms=  0
backoff, no jitter     ok=100/100  calls= 500  retry-peak/50ms=100  first-call-after-recovery-peak/50ms=100
backoff, full jitter   ok=100/100  calls= 609  retry-peak/50ms= 61  first-call-after-recovery-peak/50ms= 11
Part B: steady traffic through a 1 s outage (3 attempts, full jitter)
no breaker             ok=432/600 failed=168 (fast-failed 0)  calls-to-stub-during-outage=559  p50-time-to-fail=160ms
breaker(5 fails, 250ms) ok=381/600 failed=219 (fast-failed 219)  calls-to-stub-during-outage=8  p50-time-to-fail=0ms
breaker transitions: closed->open@518ms open->half-open@783ms half-open->open@784ms open->half-open@1047ms half-open->open@1048ms open->half-open@1312ms half-open->open@1313ms open->half-open@1577ms half-open->closed@1593ms
```

The `retry-peak/50ms` column counts calls in any 50 ms window after the very first one, and the first column after it counts the busiest window **after the outage ended**: the moment that matters for a recovering service. The first version of this script measured the busiest window overall, which was the initial burst of 100 simultaneous calls in every scenario and showed nothing; and it compared "no jitter" with "full jitter" by attempts rather than by deadline, which made jitter look worse only because its waits were shorter. Measure the thing you care about.

### 3. A bulkhead

```ts
// d125/bulkhead.ts: a slow dependency fills a shared HTTP connection pool and starves a fast one; a bulkhead
// (a concurrency limit with a short queue, per dependency) keeps the fast dependency fast and rejects the excess at once.
import http from 'node:http';
import { once } from 'node:events';
import type { AddressInfo } from 'node:net';
import { setTimeout as sleep } from 'node:timers/promises';

const payments = http.createServer((_q, res) => { setTimeout(() => res.end('ok'), 2000); });   // slow: 2 s
const catalog = http.createServer((_q, res) => res.end('ok'));                                // fast
payments.listen(0); catalog.listen(0); await Promise.all([once(payments, 'listening'), once(catalog, 'listening')]);
const port = (s: http.Server) => (s.address() as AddressInfo).port;

// One agent with 10 sockets IN TOTAL (maxTotalSockets): a pool both dependencies share, like one DB pool.
// maxSockets alone would not do it: it is per origin (host:port), so each dependency would get its own 10.
const shared = new http.Agent({ keepAlive: true, maxTotalSockets: 10 });
function get(p: number, agent: http.Agent): Promise<void> {
  return new Promise((resolve, reject) => {
    http.get({ port: p, agent, path: '/' }, (res) => { res.resume(); res.on('end', resolve); }).on('error', reject);
  });
}

class BulkheadFull extends Error { constructor() { super('bulkhead full'); this.name = 'BulkheadFull'; } }
class Bulkhead {
  private active = 0;
  private queue: Array<() => void> = [];
  constructor(private readonly maxConcurrent: number, private readonly maxQueue: number) {}
  async run<T>(fn: () => Promise<T>): Promise<T> {
    if (this.active >= this.maxConcurrent) {
      if (this.queue.length >= this.maxQueue) throw new BulkheadFull();                  // fail fast: no unbounded waiting
      await new Promise<void>((r) => this.queue.push(r));
    }
    this.active++;
    try { return await fn(); } finally { this.active--; this.queue.shift()?.(); }
  }
}

async function scenario(name: string, callPayments: () => Promise<void>) {
  const slow = Array.from({ length: 50 }, () => callPayments().then(() => 'ok', (e: Error) => e.name));
  await sleep(100);                                                                   // payments calls are now in flight
  const t = Date.now();
  await get(port(catalog), shared);                                                   // one fast catalog call
  const catalogMs = Date.now() - t;
  const results = await Promise.all(slow);
  const count = (x: string) => results.filter((r) => r === x).length;
  console.log(`${name.padEnd(30)} catalog call took ${String(catalogMs).padStart(4)} ms   payments: ok=${count('ok')} rejected=${count('BulkheadFull')}`);
}

await scenario('shared pool, no bulkhead', () => get(port(payments), shared));
const bulkhead = new Bulkhead(5, 5);
await scenario('bulkhead(5 + queue 5)', () => bulkhead.run(() => get(port(payments), shared)));
shared.destroy(); payments.close(); catalog.close();
```

Run: `npx tsx d125/bulkhead.ts` (about 12 s). Two identical runs:

```text
shared pool, no bulkhead       catalog call took 9987 ms   payments: ok=50 rejected=0
bulkhead(5 + queue 5)          catalog call took    2 ms   payments: ok=10 rejected=40
```

## Build (20 min)

**Goal:** Stockroom calls the payment provider over HTTP through a client with a per-attempt timeout inside the caller's budget, bounded retries with full jitter and `Retry-After`, an idempotency key on every attempt, a circuit breaker and a bulkhead; a provider outage makes payment calls fail fast and the saga defers the work; when the provider recovers, so does Stockroom.

**Steps**

1. **A provider stub** `tools/payment-provider-stub.ts` (Express, port 4010): `POST /v1/payment_intents` with JSON `{ orderId, amountMinor, currency }` and an `Idempotency-Key` header. It stores results by key (same key → same answer), declines amounts ending in `13` (Day 114's rule) with `402 { "status": "declined" }`, and otherwise answers `201 { "id": "pi_…", "status": "requires_capture" }`. A chaos switch: `POST /_chaos { "mode": "ok" | "fail" | "slow", "seconds": 30 }` makes it answer `503` (with `Retry-After: 2` half the time), or sleep 5 s, for that long. Add it to `compose.yaml` as `payments-stub`.
2. **Config**: `PAYMENT_API_URL` (`http://localhost:4010`) in `src/config/env.ts` and `.env.example`.
3. **Resilience helpers** in `src/lib/resilience/`: `retry.ts` (`withRetry(fn, { maxAttempts, baseMs, capMs, signal, isRetryable, retryAfterMs })` with full jitter, honouring `Retry-After` capped by the signal's remaining time), `circuit-breaker.ts` (failure **rate** over the last 20 calls with a minimum of 10, cool-down, one half-open probe, an `onStateChange` callback), `bulkhead.ts` (the demo's, plus a `BulkheadFull` error). Each file is plain TypeScript with no framework imports, and each gets unit tests with a fake clock or a local `node:http` server.
4. **`HttpPaymentGateway`** in `src/modules/payments/adapters/` implements the Day 114 `PaymentGateway` port: per attempt `AbortSignal.any([callerSignal, AbortSignal.timeout(1000)])`; `Idempotency-Key: order-<orderId>` on **every** attempt; at most 3 attempts with full jitter (base 200 ms, cap 2 s); retryable = connection errors, `TimeoutError`, `502/503/504`, `429`; the breaker wraps each attempt and counts only those failures (a `402` decline is a valid answer and a success for the breaker); a bulkhead of 10 concurrent calls with a queue of 20 wraps the whole operation. It maps `CircuitOpen`, `BulkheadFull` and exhausted retries to a domain error `PaymentProviderUnavailable`, and a `402` to `{ declined: true, reason }`.
5. **Wire it** in the composition roots (api and worker) instead of `StubPaymentGateway` when `PAYMENT_API_URL` is set. The saga's `order.placed` consumer (Day 123) treats `PaymentProviderUnavailable` as **transient**: the message is requeued (counted toward the delivery limit), so the order stays `pending` and is retried later rather than cancelled.
6. **Observability**: a gauge `payment_breaker_state` (0/1/2), a counter `payment_calls_total{outcome}` (`ok`, `declined`, `timeout`, `error`, `circuit_open`, `bulkhead_full`), and a log line on every breaker transition.
7. **`docs/architecture/resilience.md`**: for each outbound dependency (Postgres, Redis, RabbitMQ, the payment provider, mail), its timeout, retry policy, breaker and bulkhead settings, fallback, and why. Note where retries happen so no two layers retry the same call.

**Acceptance criteria**

```bash
npx vitest run src/lib/resilience          # retry (jitter bounds, Retry-After, deadline), breaker (open, fast-fail, half-open, close), bulkhead (limit, queue, reject)
docker compose up -d payments-stub && npm run worker &
for i in $(seq 1 5); do curl -s -X POST localhost:3000/v1/orders -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"lines":[{"productId":1,"quantity":1}]}' -o /dev/null; done
curl -s localhost:3000/metrics | grep 'payment_calls_total{outcome="ok"}'                 # 5 (worker metrics, if served separately use its port)
curl -s -X POST localhost:4010/_chaos -H 'Content-Type: application/json' -d '{"mode":"fail","seconds":30}'
# place 20 orders over 10 s: the worker log shows "payment breaker closed -> open" after the failure rate threshold
curl -s localhost:3000/metrics | grep -E 'payment_breaker_state|outcome="circuit_open"'   # state 1; circuit_open > 0
psql "$DATABASE_URL" -c "select status, count(*) from orders where created_at > now() - interval '2 minutes' group by status"   # pending, none cancelled
# after 30 s: the log shows open -> half-open -> closed; the pending orders get their payment intents; payment_breaker_state 0
curl -s -X POST localhost:4010/_chaos -d '{"mode":"slow","seconds":20}' -H 'Content-Type: application/json'
# calls now end with outcome="timeout" after ~1 s per attempt, never 5 s; the API's own p99 (GET /v1/products) is unaffected
```

<details>
<summary>Solution</summary>

```ts
// src/lib/resilience/retry.ts
import { setTimeout as sleep } from 'node:timers/promises';

export interface RetryOptions {
  maxAttempts: number; baseMs: number; capMs: number; signal: AbortSignal;
  isRetryable(err: unknown): boolean;
  retryAfterMs?(err: unknown): number | undefined;        // e.g. parsed from a 429/503 Retry-After header
  deadlineAt?: number;                                     // epoch ms; never sleep past it
  random?: () => number;                                   // injectable for tests
}

export async function withRetry<T>(fn: (attempt: number) => Promise<T>, o: RetryOptions): Promise<T> {
  const random = o.random ?? Math.random;
  for (let attempt = 1; ; attempt++) {
    try { return await fn(attempt); } catch (err) {
      if (attempt >= o.maxAttempts || !o.isRetryable(err) || o.signal.aborted) throw err;
      const backoff = random() * Math.min(o.capMs, o.baseMs * 2 ** (attempt - 1));    // full jitter
      const wait = Math.max(backoff, o.retryAfterMs?.(err) ?? 0);
      if (o.deadlineAt !== undefined && Date.now() + wait >= o.deadlineAt) throw err;  // no time for another attempt
      await sleep(wait, undefined, { signal: o.signal });                               // rejects (AbortError) if the caller gives up
    }
  }
}
```

```ts
// src/lib/resilience/circuit-breaker.ts
export class CircuitOpenError extends Error { constructor(readonly dependency: string) { super(`circuit open: ${dependency}`); this.name = 'CircuitOpenError'; } }
type State = 'closed' | 'open' | 'half-open';

export class CircuitBreaker {
  private state: State = 'closed';
  private results: boolean[] = [];                         // last N outcomes, true = failure
  private openedAt = 0;
  private probing = false;
  constructor(private readonly o: {
    name: string; windowSize: number; minCalls: number; failureRate: number; coolDownMs: number;
    now?: () => number; onStateChange?(from: State, to: State): void;
  }) {}

  get current(): State { return this.state; }

  async run<T>(fn: () => Promise<T>, isFailure: (err: unknown) => boolean = () => true): Promise<T> {
    const now = this.o.now ?? Date.now;
    if (this.state === 'open') {
      if (now() - this.openedAt < this.o.coolDownMs) throw new CircuitOpenError(this.o.name);
      this.move('half-open');
    }
    if (this.state === 'half-open') {
      if (this.probing) throw new CircuitOpenError(this.o.name);
      this.probing = true;
    }
    try {
      const out = await fn();
      this.record(false);
      return out;
    } catch (err) {
      this.record(isFailure(err));                         // a 4xx is not the dependency's failure
      throw err;
    }
  }

  private record(failed: boolean) {
    const now = this.o.now ?? Date.now;
    if (this.state === 'half-open') {
      this.probing = false;
      if (failed) { this.openedAt = now(); this.move('open'); } else { this.results = []; this.move('closed'); }
      return;
    }
    this.results.push(failed);
    if (this.results.length > this.o.windowSize) this.results.shift();
    const failures = this.results.filter(Boolean).length;
    if (this.results.length >= this.o.minCalls && failures / this.results.length >= this.o.failureRate) {
      this.openedAt = now(); this.results = []; this.move('open');
    }
  }

  private move(to: State) { const from = this.state; if (from !== to) { this.state = to; this.o.onStateChange?.(from, to); } }
}
```

```ts
// src/modules/payments/adapters/http-payment-gateway.ts
import type { PaymentGateway } from '../../orders/index.js';             // the port, as exported in Day 116
import { withRetry } from '../../../lib/resilience/retry.js';
import { CircuitBreaker, CircuitOpenError } from '../../../lib/resilience/circuit-breaker.js';
import { Bulkhead, BulkheadFull } from '../../../lib/resilience/bulkhead.js';

export class PaymentProviderUnavailable extends Error { constructor(cause: unknown) { super('payment provider unavailable', { cause }); this.name = 'PaymentProviderUnavailable'; } }
class HttpStatusError extends Error { constructor(readonly status: number, readonly retryAfterMs?: number) { super(`provider answered ${status}`); } }

const retryableStatus = new Set([429, 502, 503, 504]);
const isTransient = (e: unknown) =>
  e instanceof HttpStatusError ? retryableStatus.has(e.status)
  : e instanceof Error && (e.name === 'TimeoutError' || (e.name === 'TypeError' && e.message === 'fetch failed'));

export class HttpPaymentGateway implements PaymentGateway {
  constructor(private readonly deps: { baseUrl: string; breaker: CircuitBreaker; bulkhead: Bulkhead; count(outcome: string): void }) {}

  async createIntent(cmd: { orderId: string; amountMinor: number; currency: string }, signal: AbortSignal = AbortSignal.timeout(10_000)) {
    try {
      return await this.deps.bulkhead.run(() => withRetry(() => this.deps.breaker.run(() => this.attempt(cmd, signal), isTransient), {
        maxAttempts: 3, baseMs: 200, capMs: 2000, signal,
        isRetryable: (e) => isTransient(e),                       // CircuitOpenError is not retried: the breaker has answered
        retryAfterMs: (e) => (e instanceof HttpStatusError ? e.retryAfterMs : undefined),
      }));
    } catch (err) {
      this.deps.count(err instanceof CircuitOpenError ? 'circuit_open' : err instanceof BulkheadFull ? 'bulkhead_full'
        : (err as Error).name === 'TimeoutError' ? 'timeout' : 'error');
      if (err instanceof CircuitOpenError || err instanceof BulkheadFull || isTransient(err)) throw new PaymentProviderUnavailable(err);
      throw err;
    }
  }

  private async attempt(cmd: { orderId: string; amountMinor: number; currency: string }, signal: AbortSignal) {
    const res = await fetch(`${this.deps.baseUrl}/v1/payment_intents`, {
      method: 'POST',
      headers: { 'content-type': 'application/json', 'idempotency-key': `order-${cmd.orderId}` },   // the same key on every attempt
      body: JSON.stringify(cmd),
      signal: AbortSignal.any([signal, AbortSignal.timeout(1000)]),
    });
    const body = (await res.json().catch(() => ({}))) as { id?: string; status?: string; reason?: string };
    if (res.status === 402) { this.deps.count('declined'); return { declined: true as const, reason: body.reason ?? 'declined' }; }
    if (!res.ok) {
      const ra = Number(res.headers.get('retry-after'));
      throw new HttpStatusError(res.status, Number.isFinite(ra) && ra > 0 ? ra * 1000 : undefined);
    }
    this.deps.count('ok');
    return { intentId: body.id! };
  }
}
```

Notes:

- **Order of wrappers**: bulkhead outside (one slot per business operation, including its retries), retry in the middle, breaker inside (each **attempt** is one observation for the breaker). A breaker outside the retry would count three failed attempts as one.
- **`fetch failed` detection** by `name` and `message` is the pragmatic test in Node; the network code is in `err.cause.code` (`ECONNREFUSED`, `ECONNRESET`, `UND_ERR_SOCKET`).
- **A non-2xx body** is read (`res.json().catch`) so the socket returns to the pool; Day 120's `res.body?.cancel()` is the alternative when the body is not needed.
- **The breaker is a singleton per dependency** in the composition root, shared by all requests in the process (a captive dependency is fine here: it holds no request data).

</details>

## Pitfalls

- **No timeout**, or a timeout longer than the caller's remaining budget.
- **Treating a timeout as "it did not happen"**: the remote side may have completed the operation; retry only with an idempotency key, or check.
- **Retrying everything**: `4xx`, non-idempotent calls without a key, and retries after the deadline.
- **Retries without jitter**: synchronised waves that knock a recovering service over again (up to 100 calls in one 50 ms window measured above).
- **Retries at every layer**: 3 × 3 × 3 = 27 attempts per user request during an incident.
- **Ignoring `Retry-After`**, or honouring it beyond your own deadline.
- **A breaker that counts `4xx` as failures**, or one with no minimum call count, which opens on a handful of night-time errors.
- **A breaker outside the retry loop** (it sees one failure where there were three), or inside a per-request object (it never accumulates state).
- **Unbounded queues** in a bulkhead or a pool: the pile-up moves into memory.
- **One pool for everything**: reports, exports and the request path competing for the same 10 connections (9,987 ms for a 2 ms call in the measurement).
- **Fallbacks that are never tested**, or that call another remote dependency without protection.
- **`maxSockets` assumed global**: it limits sockets per origin; `maxTotalSockets` limits the agent as a whole.

## Interview corner

**1. [J] Why does every remote call need a timeout?**
Without one, a dependency that accepts the connection and never answers holds the caller's request, socket and memory indefinitely. Under load those waiting requests pile up until the caller runs out of resources and fails for everything, including requests that do not use the dependency. A timeout bounds the damage.
*Follow-up: how do you set one in Node?* Pass `signal: AbortSignal.timeout(ms)` to `fetch`; it rejects with a `TimeoutError`, and the same signal also bounds reading the body.

**2. [J] What is exponential backoff with jitter?**
After each failed attempt, wait longer than the previous time, doubling up to a cap, and randomise the wait. Backoff gives the dependency room to recover; jitter stops many clients that failed together from retrying together. In my test, without jitter up to 100 retries landed in one 50 ms window right after recovery; with full jitter, 11 to 15.
*Follow-up: what is "full jitter"?* A uniform random wait between zero and the current exponential cap.

**3. [M] Which failures do you retry, and how do you stop retries from making an incident worse?**
Connection errors, timeouts, `502/503/504` and `429` after `Retry-After`, and only for idempotent operations or with an idempotency key. Never `4xx` such as `400` or `409`. I bound attempts (about 3) and total time (the caller's deadline), add jitter, retry at only one layer, and consider a fleet-wide retry budget so that when everything fails, retries do not multiply the load.
*Follow-up: what is retry amplification?* Each layer retrying multiplies attempts: three layers with three attempts each turn one request into 27 calls at the bottom.

**4. [M] Explain a circuit breaker's states and what counts as a failure.**
Closed: calls pass and results are recorded. When the failure rate over a window (with a minimum number of calls) crosses a threshold, it opens: calls fail immediately without using the network, for a cool-down period. Then half-open: a trial call goes through; success closes it, failure opens it again. Timeouts, connection errors and `5xx` count as failures; `4xx` do not, because they are the caller's mistakes.
*Follow-up: what did it buy in your measurement?* Calls reaching a failing dependency during a 1 s outage dropped from about 555 to about 9, and failing calls returned in 0 ms instead of about 160 ms; the cost was about 55 refused calls in the ~90 ms after recovery before the half-open probe closed it.

**5. [M] What is a bulkhead in a Node service, given that Node has one thread?**
A separate, bounded share of a resource per dependency or per kind of work: a concurrency limit with a bounded queue in front of each remote dependency, separate database pools for the request path and for reports, separate processes for background work. The resource that runs out in Node is not threads but sockets, pool connections and memory. In my test, a fast call took 9,987 ms when it shared a 10-socket pool with slow calls, and 2 ms when the slow dependency had its own limit of 5 plus a queue of 5.
*Follow-up: what happens to calls beyond the limit?* They are rejected at once, so the caller can fall back immediately instead of waiting.

**6. [S] Your payment call timed out. What do you do?**
I do not know whether the charge happened, so I must not simply charge again. If the provider supports idempotency keys, I retry with the same key and get the original result. If not, I query the provider by my reference before deciding. In Stockroom the saga keeps the order `pending` and retries later with the same key; the order is only cancelled by an explicit decline or the saga's deadline, never by a timeout.
*Follow-up: and if the provider is down for an hour?* The breaker opens, attempts fail fast, messages are requeued with backoff, the orders wait as `pending` and the outbox and queue hold the work; an alert fires on breaker state and on queue age.

**7. [S] How do timeouts, retries, breakers and bulkheads fit together in one client, and in which order?**
Bulkhead outermost (it bounds concurrent business operations including their retries), then the retry loop with jitter, deadline and `Retry-After`, then the breaker around each attempt so each attempt is one observation, then the per-attempt timeout combined with the caller's signal through `AbortSignal.any`. Errors are classified once: transient (retryable, counts for the breaker), permanent (no retry, not a breaker failure), and "unavailable" (breaker open, bulkhead full) which maps to a fallback. Every layer exports metrics.
*Follow-up: where does load shedding fit?* On the server side, before any of this: it decides how much work the service accepts at all (Day 104).

**8. [S] How would you test these mechanisms?**
Unit tests with injected clocks and random functions for the retry and breaker logic: jitter bounds, `Retry-After`, deadline cut-off, state transitions. Integration tests against a stub server with chaos modes (fail, slow, reset) that assert outcomes and timings: a slow dependency yields timeouts at the configured time, not the stub's delay. And regular fault injection in staging (stop a dependency, add latency) with dashboards that show breakers opening and recovering, because untested fallbacks fail exactly when needed.
*Follow-up: what did measuring teach you here?* That a first, naive measurement can show nothing: the busiest window was the initial burst in every scenario; only measuring the window after recovery showed what jitter does.

## In a real codebase

This repository's HTTP clients show the techniques and one gap. [src/lib/market-maker-http.ts](../../../../src/lib/market-maker-http.ts) puts `signal: AbortSignal.timeout(timeoutMs)` on every `fetch` (60 s by default, for slow fund websites), classifies errors carefully (`5xx`, `429` and transport errors are retryable; other non-2xx statuses fail at once; a body-read failure is also retryable), reads `error.cause` to report the real network error, and cancels the body of rejected responses so the connection is released. Its retries use a **fixed** schedule, `RETRY_BACKOFF_MS = [3_000, 10_000]`, with no jitter; that is fine for a single sync job calling many different websites one at a time, and would produce synchronised waves if many processes called one host after a shared outage. [src/grpc/rate-limiter.ts](../../../../src/grpc/rate-limiter.ts) is a bulkhead of a different kind: one process-wide queue that spaces all MarketDataHub calls 61/60 s apart, because the provider's limit is shared by every service using the same key, and [src/grpc/call.ts](../../../../src/grpc/call.ts) retries `RESOURCE_EXHAUSTED` up to 5 times with linearly growing waits (`5_000 * (attempt + 1)`). There is no circuit breaker; for scheduled batch jobs whose activities Temporal already retries, that is a defensible choice.

## Further reading

- Node.js documentation, `AbortSignal.timeout()` and `AbortSignal.any()`: https://nodejs.org/api/globals.html#class-abortsignal
- Marc Brooker (AWS Architecture Blog), "Exponential Backoff And Jitter": https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/
- Martin Fowler, "CircuitBreaker": https://martinfowler.com/bliki/CircuitBreaker.html

Next: [Day 126: Review + Lab 16: outbox for order events](day-126-review-lab-16.md)
