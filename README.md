# Express.js Backend Course: Junior to Senior

A 21-week, 147-day course for one learner: an experienced frontend developer becoming a full-stack engineer. By the end you can build, run and reason about production Node.js/Express services, and answer backend interview questions at junior, mid and senior level.

The course is written in English. It teaches every concept on its own terms: protocols, the runtime, data and the operating system. The browser appears only where a server has to deal with a browser behavior (CORS, cookies, CSRF, caching headers), and then from the server's side.

## What you need

- 1 hour a day, 7 days a week, for 21 weeks.
- Node.js 22+, Docker, curl, Git: see [setup.md](setup.md).
- One lab project, **Stockroom**, built outside this repository in `~/express-lab/stockroom`: see [lab/README.md](lab/README.md).

## Tech baseline

Node.js 22+ LTS, TypeScript (strict), ESM, Express 5 (5.1+), `tsx` for running TypeScript, PostgreSQL, Redis, Docker. Wherever Express 4 behaves differently, the lesson shows both and labels them `Express 4` and `Express 5`, because interviewers still ask about Express 4.

If a version-specific detail could not be confirmed from the package's types or its official documentation, the lesson marks it with a block that starts `> Verify:`. Check those against the docs of the version you install.

## The daily 60-minute routine

Every lesson file is built to fit one hour.

| Minutes | Section in the lesson | What you do |
| ------- | --------------------- | ----------- |
| 0–10 | Recall | Answer 3 questions from earlier days out loud, with no notes. Open the `<details>` only afterwards. |
| 10–35 | Concept | Read slowly. Run the code samples. Draw the diagrams yourself once. |
| 35–55 | Build | One step on Stockroom. Meet the acceptance criteria before you open the solution. |
| 55–60 | Interview corner | Pick 3 questions. Write the answer in your own words, then compare. |

Other sections you meet in each lesson: **Goal** at the top, **Pitfalls** (common mistakes and the production bugs they cause), **In a real codebase** (when the topic appears in the service this repository contains), **Further reading**.

If a day runs long, finish Build and skip nothing else: Recall and the Interview corner are what make the knowledge last.

## The weekly rhythm

- Days 1–6 of each week are lessons.
- Day 7 is a **review**: a 15-question quiz across levels, the lab checkpoint from [lab/checkpoints.md](lab/checkpoints.md), a list of things to explain out loud, and a self-assessment checklist.
- A review that closes a phase also holds a **mock interview** at that phase's level (Days 14, 35, 56, 70, 91, 112, 133 and 146; Day 140 is a timed system-design interview).
- Days 14, 21, 28, 35, ... are also numbered lab milestones (Lab 0, Lab 1, ...).

## Interview level tags

Questions throughout the course carry one of three tags:

| Tag | Level | What the interviewer is checking |
| --- | ----- | -------------------------------- |
| **[J]** | Junior | You know the vocabulary and the happy path, and can build it. |
| **[M]** | Mid | You know why, you handle failure and edge cases, you have seen it in production. |
| **[S]** | Senior | You weigh trade-offs, reason about failure modes and scale, and can decide and defend. |

Every answer in the course is written as what a strong candidate would say in 30–90 seconds, followed by a likely follow-up question.

## Level map

| Phase | Weeks | Days | Level |
| ----- | ----- | ---- | ----- |
| 0: The server runtime | 1–2 | 1–14 | Junior |
| 1: Express core | 3–5 | 15–35 | Junior |
| 2: Data | 6–8 | 36–56 | Junior to Mid |
| 3: Auth and security | 9–10 | 57–70 | Mid |
| 4: Production quality | 11–13 | 71–91 | Mid |
| 5: Performance and scale | 14–16 | 92–112 | Senior |
| 6: Architecture | 17–19 | 113–133 | Senior |
| 7: Interview preparation | 20–21 | 134–147 | All levels |

What each level must show is in [ROADMAP.md](ROADMAP.md).

## How to learn from this course

1. **Do the Recall without notes.** Retrieval is the point. A wrong answer is useful information.
2. **Type the code.** Do not paste. Run it and compare your output to the expected output.
3. **Break things on purpose.** Most Pitfalls sections tell you how. Seeing the failure is what makes you recognize it in production.
4. **Say answers aloud.** Interviews are spoken. 30–90 seconds per answer is the target.
5. **Never skip a checkpoint.** Each week assumes the previous checkpoint passes.
6. **Keep a mistakes file** in the lab repo (`notes/mistakes.md`). Review it every Sunday.

## What is in the box

| Path | Content |
| ---- | ------- |
| `setup.md` | Toolchain and lab environment |
| `lab/` | The Stockroom spec and the checkpoint after each review day |
| `phase-N-*/week-NN/day-NNN-*.md` | One lesson per day |
| `phase-N-*/README.md` | Phase goals, what "done" means, the phase's lab checkpoint |
| `interview/` | Question banks (each with 40+ tagged questions), Express 4 vs 5, tricky questions, live coding, system design, cheatsheet |
| `glossary.md` | Terms used across the course |
| `PROGRESS.md` | Which files are written |

## Interview preparation: when to use what

- During the course, use each lesson's Interview corner.
- From Week 8 on, drill the matching `interview/question-bank-*.md` file once a week.
- In Weeks 20–21 the interview material becomes the main work. Use [interview/system-design.md](interview/system-design.md), [interview/live-coding.md](interview/live-coding.md) and [interview/tricky-questions.md](interview/tricky-questions.md) for the timed practice.
- The night before an interview, read [interview/cheatsheet.md](interview/cheatsheet.md).

## Table of contents

### Start here

- [How to use the course](README.md) (this file)
- [Setup](setup.md)
- [The Stockroom lab](lab/README.md)
- [Lab checkpoints](lab/checkpoints.md)
- [Roadmap](ROADMAP.md)
- [Progress](PROGRESS.md)
- [Glossary](glossary.md)

### Phase 0: The server runtime (Junior)

- [Phase overview](phase-0-runtime/README.md)

**Week 1: HTTP and Node.js internals**

- [Day 1: How a request travels: DNS, TCP, TLS, HTTP/1.1 vs 2 vs 3, reading curl -v](phase-0-runtime/week-01/day-001-how-a-request-travels.md)
- [Day 2: HTTP messages: methods, safe vs idempotent, status codes](phase-0-runtime/week-01/day-002-http-messages-methods-status.md)
- [Day 3: Headers: content, caching, auth, cookies](phase-0-runtime/week-01/day-003-http-headers.md)
- [Day 4: Node.js runtime: V8 + libuv, the event loop, the thread pool](phase-0-runtime/week-01/day-004-nodejs-runtime-event-loop.md)
- [Day 5: Microtasks vs macrotasks: nextTick, promises, setImmediate](phase-0-runtime/week-01/day-005-microtasks-and-macrotasks.md)
- [Day 6: Modules (CJS vs ESM) and TypeScript for Node](phase-0-runtime/week-01/day-006-modules-and-typescript.md)
- [Day 7: Review: the event loop in 3 minutes](phase-0-runtime/week-01/day-007-review.md)

**Week 2: Node core for servers**

- [Day 8: EventEmitter: the pattern, the error event, listener leaks](phase-0-runtime/week-02/day-008-eventemitter.md)
- [Day 9: Buffers and encodings](phase-0-runtime/week-02/day-009-buffers-and-encodings.md)
- [Day 10: Streams, backpressure, pipeline()](phase-0-runtime/week-02/day-010-streams.md)
- [Day 11: fs, path, process: env, exit codes, signals](phase-0-runtime/week-02/day-011-fs-path-process-signals.md)
- [Day 12: The raw http module: routing and body parsing by hand](phase-0-runtime/week-02/day-012-raw-http-server.md)
- [Day 13: Errors in Node: throw vs reject, process-level handlers](phase-0-runtime/week-02/day-013-errors-in-node.md)
- [Day 14: Review + Lab 0: zero-dependency JSON API](phase-0-runtime/week-02/day-014-review-lab-0.md)

### Phase 1: Express core (Junior)

- [Phase overview](phase-1-express-core/README.md)

**Week 3: Express fundamentals**

- [Day 15: What Express adds on top of http; Express 5 + TypeScript setup](phase-1-express-core/week-03/day-015-what-express-adds.md)
- [Day 16: Routing: methods, paths, params, Express 5 path syntax](phase-1-express-core/week-03/day-016-routing.md)
- [Day 17: The req object](phase-1-express-core/week-03/day-017-request-object.md)
- [Day 18: The res object; responding exactly once](phase-1-express-core/week-03/day-018-response-object.md)
- [Day 19: express.Router: mounting, mergeParams, modular routes](phase-1-express-core/week-03/day-019-routers.md)
- [Day 20: The middleware model: order, next, next(route)](phase-1-express-core/week-03/day-020-middleware-model.md)
- [Day 21: Review + Lab 1: Stockroom skeleton](phase-1-express-core/week-03/day-021-review-lab-1.md)

**Week 4: Middleware and errors**

- [Day 22: Built-in middleware: json, urlencoded, raw, text, static](phase-1-express-core/week-04/day-022-built-in-middleware.md)
- [Day 23: Writing middleware: timing, request id, declaration merging](phase-1-express-core/week-04/day-023-writing-middleware.md)
- [Day 24: Error middleware and async errors (Express 5 vs 4)](phase-1-express-core/week-04/day-024-error-middleware-async.md)
- [Day 25: Error architecture: AppError, codes, RFC 9457, 404](phase-1-express-core/week-04/day-025-error-architecture.md)
- [Day 26: Express 4 to 5: what changed](phase-1-express-core/week-04/day-026-express-4-to-5.md)
- [Day 27: Third-party middleware and its order](phase-1-express-core/week-04/day-027-third-party-middleware.md)
- [Day 28: Review + Lab 2: errors, request id, logging](phase-1-express-core/week-04/day-028-review-lab-2.md)

**Week 5: API design and validation**

- [Day 29: REST: resources, verbs, status codes per operation](phase-1-express-core/week-05/day-029-rest-design.md)
- [Day 30: Pagination, filtering, sorting, field selection](phase-1-express-core/week-05/day-030-pagination-filtering-sorting.md)
- [Day 31: Validation at the edge with Zod](phase-1-express-core/week-05/day-031-validation-with-zod.md)
- [Day 32: Layered architecture: route, controller, service, repository](phase-1-express-core/week-05/day-032-layered-architecture.md)
- [Day 33: Configuration: env validation, 12-factor, secrets](phase-1-express-core/week-05/day-033-configuration.md)
- [Day 34: PUT vs PATCH, idempotency keys, ETag/If-Match, versioning, OpenAPI](phase-1-express-core/week-05/day-034-put-patch-idempotency-versioning.md)
- [Day 35: Review + Lab 3 + junior mock interview](phase-1-express-core/week-05/day-035-review-lab-3.md)

### Phase 2: Data (Junior to Mid)

- [Phase overview](phase-2-data/README.md)

**Week 6: SQL and PostgreSQL**

- [Day 36: Relational modeling: keys, normalization, 1:N, N:M](phase-2-data/week-06/day-036-relational-modeling.md)
- [Day 37: Queries: joins, group by, subqueries, window functions](phase-2-data/week-06/day-037-queries-joins-aggregates-windows.md)
- [Day 38: Constraints: invariants in the database vs the app](phase-2-data/week-06/day-038-constraints.md)
- [Day 39: Indexes and EXPLAIN ANALYZE](phase-2-data/week-06/day-039-indexes-explain.md)
- [Day 40: Transactions, ACID, isolation levels, anomalies](phase-2-data/week-06/day-040-transactions-isolation.md)
- [Day 41: Locking, deadlocks, optimistic concurrency](phase-2-data/week-06/day-041-locking-concurrency.md)
- [Day 42: Review + Lab 4: Postgres, raw SQL, place-order transaction](phase-2-data/week-06/day-042-review-lab-4.md)

**Week 7: Data access from Node**

- [Day 43: The pg driver: pools, parameters, SQL injection](phase-2-data/week-07/day-043-pg-driver-pools.md)
- [Day 44: Prisma: schema, client, CRUD, relations](phase-2-data/week-07/day-044-prisma-basics.md)
- [Day 45: Migrations: dev vs deploy vs push; expand/contract](phase-2-data/week-07/day-045-migrations.md)
- [Day 46: Prisma transactions, upserts, raw queries, N+1](phase-2-data/week-07/day-046-prisma-transactions-n-plus-one.md)
- [Day 47: Repository pattern; ORM vs query builder vs raw SQL](phase-2-data/week-07/day-047-repository-pattern-orm-tradeoffs.md)
- [Day 48: MongoDB and Mongoose; SQL vs NoSQL](phase-2-data/week-07/day-048-mongodb-mongoose.md)
- [Day 49: Review + Lab 5: Prisma and the order flow under parallel requests](phase-2-data/week-07/day-049-review-lab-5.md)

**Week 8: Caching and Redis**

- [Day 50: Redis data types and what each is for](phase-2-data/week-08/day-050-redis-data-types.md)
- [Day 51: Cache-aside, write-through, TTL, invalidation, stampede](phase-2-data/week-08/day-051-cache-patterns.md)
- [Day 52: HTTP caching from the server](phase-2-data/week-08/day-052-http-caching.md)
- [Day 53: In-process vs distributed cache](phase-2-data/week-08/day-053-in-process-vs-distributed-cache.md)
- [Day 54: Redis for sessions, counters and locks](phase-2-data/week-08/day-054-redis-sessions-rate-limits-locks.md)
- [Day 55: Data at scale: cursors, batching, streamed CSV](phase-2-data/week-08/day-055-data-at-scale-streaming.md)
- [Day 56: Review + Lab 6 + SQL interview drill](phase-2-data/week-08/day-056-review-lab-6.md)

### Phase 3: Auth and security (Mid)

- [Phase overview](phase-3-auth-security/README.md)

**Week 9: Authentication and authorization**

- [Day 57: Password storage: hashing, salts, timing-safe compare](phase-3-auth-security/week-09/day-057-password-storage.md)
- [Day 58: Sessions and cookies](phase-3-auth-security/week-09/day-058-sessions-and-cookies.md)
- [Day 59: JWT: structure, signing, verification, revocation](phase-3-auth-security/week-09/day-059-jwt.md)
- [Day 60: Access + refresh tokens: rotation and reuse detection](phase-3-auth-security/week-09/day-060-refresh-tokens.md)
- [Day 61: OAuth 2.0 and OpenID Connect](phase-3-auth-security/week-09/day-061-oauth-oidc.md)
- [Day 62: Authorization: RBAC, ABAC, BOLA, API keys, gateway identity](phase-3-auth-security/week-09/day-062-authorization.md)
- [Day 63: Review + Lab 7: register, login, refresh, logout, roles](phase-3-auth-security/week-09/day-063-review-lab-7.md)

**Week 10: Security**

- [Day 64: OWASP API Security Top 10](phase-3-auth-security/week-10/day-064-owasp-api-top-10.md)
- [Day 65: Injection: SQL, NoSQL, command, prototype pollution](phase-3-auth-security/week-10/day-065-injection.md)
- [Day 66: CORS and CSRF from the server side; helmet](phase-3-auth-security/week-10/day-066-cors-csrf-headers.md)
- [Day 67: Rate limiting, brute force, size limits, slow clients](phase-3-auth-security/week-10/day-067-rate-limiting-and-timeouts.md)
- [Day 68: SSRF, path traversal, uploads, mass assignment, supply chain](phase-3-auth-security/week-10/day-068-ssrf-traversal-uploads-supply-chain.md)
- [Day 69: Webhooks: signatures, replay protection, idempotency](phase-3-auth-security/week-10/day-069-webhooks.md)
- [Day 70: Review + Lab 8 + security mock interview](phase-3-auth-security/week-10/day-070-review-lab-8.md)

### Phase 4: Production quality (Mid)

- [Phase overview](phase-4-production-quality/README.md)

**Week 11: Testing**

- [Day 71: The test pyramid for APIs; Vitest](phase-4-production-quality/week-11/day-071-test-pyramid-vitest.md)
- [Day 72: Unit tests for services; stubs, mocks, DI](phase-4-production-quality/week-11/day-072-unit-tests-and-di.md)
- [Day 73: Integration tests with supertest](phase-4-production-quality/week-11/day-073-integration-tests-supertest.md)
- [Day 74: Test databases: Testcontainers, isolation, seeding](phase-4-production-quality/week-11/day-074-test-databases.md)
- [Day 75: Testing errors, auth, edge cases; contract tests](phase-4-production-quality/week-11/day-075-testing-errors-auth-contracts.md)
- [Day 76: Coverage, flaky tests, CI](phase-4-production-quality/week-11/day-076-coverage-flaky-ci.md)
- [Day 77: Review + Lab 9: the test suite](phase-4-production-quality/week-11/day-077-review-lab-9.md)

**Week 12: Observability and operations**

- [Day 78: Structured logging with pino](phase-4-production-quality/week-12/day-078-structured-logging.md)
- [Day 79: Correlation ids with AsyncLocalStorage](phase-4-production-quality/week-12/day-079-correlation-ids-asynclocalstorage.md)
- [Day 80: Liveness, readiness, graceful shutdown](phase-4-production-quality/week-12/day-080-health-and-graceful-shutdown.md)
- [Day 81: Metrics: RED/USE, prom-client, histograms](phase-4-production-quality/week-12/day-081-metrics.md)
- [Day 82: Distributed tracing with OpenTelemetry](phase-4-production-quality/week-12/day-082-tracing.md)
- [Day 83: Server timeouts behind a load balancer](phase-4-production-quality/week-12/day-083-server-timeouts.md)
- [Day 84: Review + Lab 10: logs, metrics, health, shutdown](phase-4-production-quality/week-12/day-084-review-lab-10.md)

**Week 13: Background work and delivery**

- [Day 85: Queues and BullMQ: retries, backoff, DLQ](phase-4-production-quality/week-13/day-085-queues-bullmq.md)
- [Day 86: Scheduled work: cron vs Temporal; idempotent jobs](phase-4-production-quality/week-13/day-086-scheduled-work-temporal.md)
- [Day 87: File uploads, presigned URLs, large downloads](phase-4-production-quality/week-13/day-087-file-uploads-downloads.md)
- [Day 88: Docker for Node](phase-4-production-quality/week-13/day-088-docker-for-node.md)
- [Day 89: Deployment: config, migrations, rolling deploys](phase-4-production-quality/week-13/day-089-deployment.md)
- [Day 90: Node in containers: PID 1, memory limits](phase-4-production-quality/week-13/day-090-node-in-containers.md)
- [Day 91: Review + Lab 11 + mid-level mock interview](phase-4-production-quality/week-13/day-091-review-lab-11.md)

### Phase 5: Performance and scale (Senior)

- [Phase overview](phase-5-performance-scale/README.md)

**Week 14: Performance in Node**

- [Day 92: Measuring: autocannon/k6, percentiles](phase-5-performance-scale/week-14/day-092-measuring-performance.md)
- [Day 93: Blocking the event loop: detection and causes](phase-5-performance-scale/week-14/day-093-blocking-the-event-loop.md)
- [Day 94: Offloading CPU: worker_threads, chunking](phase-5-performance-scale/week-14/day-094-offloading-cpu.md)
- [Day 95: Profiling: CPU profiles and flame graphs](phase-5-performance-scale/week-14/day-095-profiling.md)
- [Day 96: Memory: V8 heap, GC, leaks](phase-5-performance-scale/week-14/day-096-memory-and-leaks.md)
- [Day 97: Streaming responses, backpressure, compression](phase-5-performance-scale/week-14/day-097-streaming-responses-compression.md)
- [Day 98: Review + Lab 12: fix two planted performance bugs](phase-5-performance-scale/week-14/day-098-review-lab-12.md)

**Week 15: Scaling**

- [Day 99: Scaling out: stateless services, cluster, load balancers](phase-5-performance-scale/week-15/day-099-scaling-out.md)
- [Day 100: Database under load: pools, replicas, PgBouncer](phase-5-performance-scale/week-15/day-100-database-under-load.md)
- [Day 101: Rate-limit algorithms and distributed limits](phase-5-performance-scale/week-15/day-101-rate-limit-algorithms.md)
- [Day 102: Caching at every layer, CDN, invalidation](phase-5-performance-scale/week-15/day-102-caching-layers-cdn.md)
- [Day 103: Express performance; Express vs Fastify](phase-5-performance-scale/week-15/day-103-express-performance-vs-fastify.md)
- [Day 104: Load shedding, timeout budgets, 503 + Retry-After](phase-5-performance-scale/week-15/day-104-load-shedding-timeout-budgets.md)
- [Day 105: Review + Lab 13: load test and bottleneck report](phase-5-performance-scale/week-15/day-105-review-lab-13.md)

**Week 16: Real-time and APIs beyond REST**

- [Day 106: Long polling vs SSE vs WebSockets](phase-5-performance-scale/week-16/day-106-long-polling-sse-websockets.md)
- [Day 107: WebSockets on Express; scaling with Redis](phase-5-performance-scale/week-16/day-107-websockets.md)
- [Day 108: Server-Sent Events in Express](phase-5-performance-scale/week-16/day-108-server-sent-events.md)
- [Day 109: GraphQL vs REST; N+1 and DataLoader](phase-5-performance-scale/week-16/day-109-graphql.md)
- [Day 110: gRPC and Protobuf](phase-5-performance-scale/week-16/day-110-grpc.md)
- [Day 111: API gateway, BFF, service-to-service auth](phase-5-performance-scale/week-16/day-111-gateway-bff-service-auth.md)
- [Day 112: Review + Lab 14: live stock updates over SSE](phase-5-performance-scale/week-16/day-112-review-lab-14.md)

### Phase 6: Architecture (Senior)

- [Phase overview](phase-6-architecture/README.md)

**Week 17: Code architecture**

- [Day 113: SOLID in services; dependency injection](phase-6-architecture/week-17/day-113-solid-and-di.md)
- [Day 114: Clean and hexagonal architecture](phase-6-architecture/week-17/day-114-hexagonal-architecture.md)
- [Day 115: DDD essentials](phase-6-architecture/week-17/day-115-ddd-essentials.md)
- [Day 116: Modular monolith](phase-6-architecture/week-17/day-116-modular-monolith.md)
- [Day 117: Express internals: Layer, router, next()](phase-6-architecture/week-17/day-117-express-internals.md)
- [Day 118: Express vs Fastify vs NestJS vs Koa vs Hono](phase-6-architecture/week-17/day-118-framework-tradeoffs.md)
- [Day 119: Review + Lab 15: mini-Express](phase-6-architecture/week-17/day-119-review-lab-15.md)

**Week 18: Distributed systems**

- [Day 120: Microservices: when and when not](phase-6-architecture/week-18/day-120-microservices.md)
- [Day 121: Message brokers: RabbitMQ and Kafka](phase-6-architecture/week-18/day-121-message-brokers.md)
- [Day 122: Delivery semantics; idempotent consumers](phase-6-architecture/week-18/day-122-delivery-semantics.md)
- [Day 123: Transactional outbox, inbox, sagas](phase-6-architecture/week-18/day-123-outbox-inbox-sagas.md)
- [Day 124: CAP and consistency](phase-6-architecture/week-18/day-124-cap-consistency.md)
- [Day 125: Resilience: timeouts, retries, breakers, bulkheads](phase-6-architecture/week-18/day-125-resilience.md)
- [Day 126: Review + Lab 16: outbox for order events](phase-6-architecture/week-18/day-126-review-lab-16.md)

**Week 19: Senior engineering**

- [Day 127: API evolution and deprecation](phase-6-architecture/week-19/day-127-api-evolution.md)
- [Day 128: Multi-tenancy patterns](phase-6-architecture/week-19/day-128-multi-tenancy.md)
- [Day 129: Large migrations, backfills, feature flags](phase-6-architecture/week-19/day-129-migrations-backfills-feature-flags.md)
- [Day 130: Incidents, postmortems, runbooks](phase-6-architecture/week-19/day-130-incidents-postmortems.md)
- [Day 131: Technical decisions: ADRs and code review](phase-6-architecture/week-19/day-131-adrs-and-code-review.md)
- [Day 132: Threat modeling, audit logs, personal data](phase-6-architecture/week-19/day-132-threat-modeling-audit-pii.md)
- [Day 133: Review + Lab 17: ADRs](phase-6-architecture/week-19/day-133-review-lab-17.md)

### Phase 7: Interview preparation (Senior)

- [Phase overview](phase-7-interview-prep/README.md)

**Week 20: System design**

- [Day 134: The system-design framework](phase-7-interview-prep/week-20/day-134-system-design-framework.md)
- [Day 135: Design: URL shortener](phase-7-interview-prep/week-20/day-135-design-url-shortener.md)
- [Day 136: Design: rate-limiter service](phase-7-interview-prep/week-20/day-136-design-rate-limiter-service.md)
- [Day 137: Design: notification service / job scheduler](phase-7-interview-prep/week-20/day-137-design-notification-scheduler.md)
- [Day 138: Design: file upload and processing pipeline](phase-7-interview-prep/week-20/day-138-design-upload-pipeline.md)
- [Day 139: Design: e-commerce order system](phase-7-interview-prep/week-20/day-139-design-order-system.md)
- [Day 140: Review: timed mock system-design interview](phase-7-interview-prep/week-20/day-140-review-mock-system-design.md)

**Week 21: Interview sprint**

- [Day 141: Rapid-fire Node and Express questions](phase-7-interview-prep/week-21/day-141-rapid-fire-node-express.md)
- [Day 142: Live coding: middleware and a buggy app](phase-7-interview-prep/week-21/day-142-live-coding-middleware.md)
- [Day 143: Debugging drill: why does this request hang?](phase-7-interview-prep/week-21/day-143-debugging-hanging-request.md)
- [Day 144: SQL and data-modeling drill](phase-7-interview-prep/week-21/day-144-sql-data-modeling-drill.md)
- [Day 145: Behavioral answers (STAR)](phase-7-interview-prep/week-21/day-145-behavioral-star.md)
- [Day 146: Full mock interview, junior to senior](phase-7-interview-prep/week-21/day-146-full-mock-interview.md)
- [Day 147: Final review](phase-7-interview-prep/week-21/day-147-final-review.md)

### Interview preparation material

- [Question bank: HTTP and Node runtime (Phase 0)](interview/question-bank-http-and-node-runtime.md)
- [Question bank: Express (Phase 1)](interview/question-bank-express.md)
- [Question bank: SQL, PostgreSQL and data access (Weeks 6-7)](interview/question-bank-sql-and-postgres.md)
- [Question bank: Caching and Redis (Week 8)](interview/question-bank-caching-and-redis.md)
- [Question bank: Auth and security (Phase 3)](interview/question-bank-auth-and-security.md)
- [Question bank: Testing and observability (Weeks 11-12)](interview/question-bank-testing-and-observability.md)
- [Question bank: Background jobs, Docker and deployment (Week 13)](interview/question-bank-jobs-docker-deployment.md)
- [Question bank: Performance (Week 14)](interview/question-bank-performance.md)
- [Question bank: Scaling and real time (Weeks 15-16)](interview/question-bank-scaling-and-realtime.md)
- [Question bank: Architecture (Week 17)](interview/question-bank-architecture.md)
- [Question bank: Distributed systems and senior engineering (Weeks 18-19)](interview/question-bank-distributed-systems.md)
- [Express 4 vs 5](interview/express-4-vs-5.md)
- [Tricky questions](interview/tricky-questions.md)
- [Live coding](interview/live-coding.md)
- [System design](interview/system-design.md)
- [Cheatsheet](interview/cheatsheet.md)
