# Phase 5: Performance and scale

**Weeks 14–16 · Days 92–112 · Level: Senior**

Stockroom is tested, observable and shippable; now it has to be **fast, big and live**. In Week 14 you learn to measure performance honestly (percentiles, the knee, open versus closed loops) and to find what slows a Node process down: a blocked event loop, CPU work on the main thread, a hot function in a profile, a leak in the heap, a stream without backpressure. In Week 15 you run more than one instance and follow the load to the shared resources: hidden state, the connection pool and the database, rate limits shared across instances, caches at every layer, the cost of the framework itself, and what to do when the load is more than any fix can absorb. In Week 16 you push data to clients (polling, SSE, WebSockets), look at the other API styles a senior is asked about (GraphQL, gRPC) and put a gateway with a trustworthy identity in front of the system.

Every lesson measures before it claims. Several lessons report a first measurement that was wrong (a stale server on the benchmark port, a fake database that was too kind, a checker that tested the operating system instead of the API) and how it was found: learning to distrust your own numbers is part of the phase.

## Goals

1. Measure an API's performance so the numbers mean something: warm-up, a load ladder to the knee, p50/p95/p99 with sample counts, closed versus open loops and coordinated omission, Little's law as a sanity check, and CPU per request as the stable number for code changes.
2. Detect a blocked event loop in production (`monitorEventLoopDelay`, utilisation, a bystander probe) and apply the ladder of fixes: do less, async APIs, chunking, a worker pool, another process.
3. Read CPU profiles and heap snapshots to find a hot function or a leak, and fix it with a before/after measurement.
4. Stream large responses with backpressure (`pipeline`) and decide per route type whether to compress and where.
5. Run several instances: find hidden state, choose a load-balancing algorithm, and do the connection arithmetic against the database (pools, PgBouncer, replicas and their consistency traps).
6. Implement and compare rate-limit algorithms (fixed and sliding windows, token bucket, GCRA) atomically in Redis, with an honest `429` and a failure policy.
7. Cache at every layer (browser, CDN, reverse proxy, Redis, process) with explicit lifetimes, request collapsing, serve-stale and an invalidation plan, and state the worst-case staleness.
8. Measure what Express itself costs per request (router walk, middleware, `res.json`) and decide with numbers when a framework change is worth it.
9. Keep goodput under overload: bounded queues, load shedding on the right signal (concurrency, queue time, event-loop lag), `503` + `Retry-After`, timeout budgets propagated to every downstream call, and retries at one layer.
10. Choose and run a real-time transport (polling, SSE, WebSockets) correctly: resume by id, the subscribe-before-replay rule, heartbeats, per-client buffer limits, fan-out cost, fan-out across instances and shutdown.
11. Explain GraphQL (execution, N+1 and DataLoader, cost control, errors) and gRPC (Protobuf contracts, deadlines, status codes, HTTP/2 load balancing) well enough to choose them or argue against them.
12. Put a gateway and BFFs in front of services, make an injected identity trustworthy (strip, isolate, sign), and authenticate services to each other with audience-bound tokens or mTLS.

## Weeks

| Week | Theme | Days |
| ---- | ----- | ---- |
| 14 | Performance in Node | [92: measuring](week-14/day-092-measuring-performance.md), [93: blocking the event loop](week-14/day-093-blocking-the-event-loop.md), [94: offloading CPU](week-14/day-094-offloading-cpu.md), [95: profiling](week-14/day-095-profiling.md), [96: memory and leaks](week-14/day-096-memory-and-leaks.md), [97: streaming responses and compression](week-14/day-097-streaming-responses-compression.md), [98: review and Lab 12](week-14/day-098-review-lab-12.md) |
| 15 | Scaling | [99: scaling out](week-15/day-099-scaling-out.md), [100: database under load](week-15/day-100-database-under-load.md), [101: rate-limit algorithms](week-15/day-101-rate-limit-algorithms.md), [102: caching layers and CDNs](week-15/day-102-caching-layers-cdn.md), [103: Express performance vs Fastify](week-15/day-103-express-performance-vs-fastify.md), [104: load shedding and timeout budgets](week-15/day-104-load-shedding-timeout-budgets.md), [105: review and Lab 13](week-15/day-105-review-lab-13.md) |
| 16 | Real time and APIs beyond REST | [106: long polling vs SSE vs WebSockets](week-16/day-106-long-polling-sse-websockets.md), [107: WebSockets](week-16/day-107-websockets.md), [108: Server-Sent Events](week-16/day-108-server-sent-events.md), [109: GraphQL](week-16/day-109-graphql.md), [110: gRPC](week-16/day-110-grpc.md), [111: gateway, BFF and service auth](week-16/day-111-gateway-bff-service-auth.md), [112: review, Lab 14, Phase 5 mock interview](week-16/day-112-review-lab-14.md) |

## What "done" means

You are done with Phase 5 when all of these are true:

- `docs/perf/baseline.md` records `autocannon` runs for the main routes with the ladder, the knee and p50/p95/p99, and every later perf write-up compares against it on the same machine.
- You have found and fixed a blocking route, a CPU-heavy report (moved to a worker pool), a hot function from a CPU profile and a planted leak from heap snapshots, each with numbers before and after; **Lab 12** passes (`lab12-check.mjs`).
- The stock-movement export streams through `pipeline` in constant memory with 20 stalled readers, and your compression decision per route type is written down.
- Two instances run behind nginx; the two-instance test finds no hidden state; your connection budget (instances × pool against `max_connections`) is written down, and you have reproduced pool exhaustion and its cause.
- The Redis limiters (token bucket and sliding window) are atomic Lua scripts with tests that compare them with pure implementations, and they answer `429` with `Retry-After`.
- Public reads carry a `Cache-Control` policy for shared caches, per-user reads are `private`, and `docs/perf/caching.md` lists every cache with its key, lifetime, invalidation and worst-case age.
- `docs/perf/framework.md` shows Stockroom's per-middleware cost and the Express/Fastify comparison on a real route, with your conclusion.
- At twice its measured capacity Stockroom serves close to its capacity and refuses the rest with `503` + `Retry-After`; probes stay green; the request budget reaches the database and outbound calls; **Lab 13** passes (`lab13-check.mjs`) and `docs/perf/report.md` explains the bottleneck you found.
- Live stock updates reach every connected client from any instance within a second, resume from `Last-Event-ID` without losing changes made during the reconnect, and survive slow clients and deploys; **Lab 14** passes (`lab14-check.mjs`, with `--other`).
- The `ws`, GraphQL and gRPC experiments run in `experiments/` with their limits (heartbeats and buffer caps; DataLoader and a depth limit; deadlines and status mapping).
- The gateway strips and signs identity, the api refuses unsigned identity, internal routes accept only audience-bound service tokens; `docs/adr/002-live-stock-updates.md` and `003-gateway-identity.md` record the decisions.
- You scored at least 28 of 40 in the Day 112 mock interview.

## Lab checkpoint

Stockroom after this phase: `scripts/` with the load and probe tools and the three lab checkers; `src/lab12/` and `src/lab13/` behind their flags (never in production); worker-thread pool for the report; streamed export with a compression policy; two api instances behind nginx (optionally PgBouncer); Redis limiters; cache-policy middleware with tag purges; load shedder and propagated request budget; long-poll feed, SSE stream with Redis fan-out, and the `ws` endpoint; the gateway with signed identity and the BFF dashboard endpoint; `experiments/graphql` and `experiments/grpc`; `docs/perf/` with the phase's reports. Details: [lab/checkpoints.md, W14, W15 and W16](../lab/checkpoints.md#w14--day-98-lab-12-two-performance-bugs-fixed).

## What was not run while writing this phase

Each lesson says what was measured at the top of its Concept section, and the Verify items are listed in `PROGRESS.md`. In short:

- **Everything ran on Windows**, with load generators and servers on the same machine. Absolute numbers (requests per second, microseconds per request, socket write costs, timer resolution: `setTimeout(5)` takes about 7–15 ms there) differ on Linux; the ratios and the methods are what carry over. Measure on the platform you deploy to.
- **No Docker engine, nginx, PgBouncer, CDN or real PostgreSQL server** was available: proxies and caches were stand-ins written for the lessons (a shared-cache proxy, a round-robin proxy), nginx directives come from documentation and are marked `> Verify:`, and pool behaviour was simulated where no database ran.
- **No Redis server**: Lua limiters ran on `ioredis-mock` (logic only), and the multi-instance fan-out of Days 107, 108 and 112 used a 15-line TCP broker standing in for Redis pub/sub; the ioredis code is type-checked, not run.
- **gRPC, GraphQL, WebSockets, SSE and mTLS were run for real** (grpc-js, graphql-js with DataLoader, `ws`, socket.io, Node's experimental `EventSource`, OpenSSL certificates), on one machine.
- The three lab checkers were run against **stand-in servers** that implement the routes they test (planted, partially fixed and fixed versions), not against a full Stockroom.

## Interview material for this phase

- Question banks: [performance](../interview/question-bank-performance.md), [scaling and real time](../interview/question-bank-scaling-and-realtime.md), plus the caching sections of [caching and Redis](../interview/question-bank-caching-and-redis.md) and the security sections of [auth and security](../interview/question-bank-auth-and-security.md)
- [Tricky questions](../interview/tricky-questions.md) (event-loop ordering under load, backpressure, why a timeout does not stop work, N+1 in resolvers)
- [Live coding](../interview/live-coding.md) (a rate limiter, a load-shedding middleware, an SSE endpoint with resume)
- [System design](../interview/system-design.md) (a rate-limiter service, live updates at scale, an API gateway)

## What comes next

[Phase 6: Architecture](../phase-6-architecture/README.md). You can now make Stockroom fast, run it on many instances and keep it alive under load; next you shape the code and the system for change. You will organise the codebase around its domain (dependency injection, ports and adapters, aggregates, a modular monolith with enforced boundaries), read Express's own router to see how `next()` really works, and then cross service boundaries with brokers, delivery guarantees, the transactional outbox and sagas, and resilience patterns. The measurements and protections of this phase are what keep those architectures honest.
