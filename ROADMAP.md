# Express.js Backend Roadmap: Junior → Senior (1 hour/day)

Goal: be able to build, run and reason about production Node.js/Express services, and answer backend interview questions at junior, mid and senior level.

Every concept is taught on its own terms (protocol, runtime, data, operating system). No frontend analogies.

## Rhythm

- **21 weeks, 147 days.** Days 1–6 of each week are lessons. Day 7 is review + lab checkpoint.
- **The daily hour:**

| Minutes | Activity |
| ------- | -------- |
| 0–10    | Recall: answer 3 questions from earlier days out loud, no notes |
| 10–35   | Learn the concept |
| 35–55   | Build: the day's step on the lab project |
| 55–60   | Write 3 interview answers in your own words |

- **Lab project — Stockroom:** one inventory & order API built across the whole course, in its own folder (`~/express-lab/stockroom`), never inside a work repo. Users and roles, products, stock movements, orders with concurrent stock decrement, payment webhook, CSV export, background jobs, live stock updates, events.
- **Stack:** Node.js 22+ LTS, TypeScript (strict, ESM), Express 5, PostgreSQL, Redis, Docker.

## What each level must show in an interview

| Level  | You are expected to… |
| ------ | -------------------- |
| Junior | Explain HTTP, the event loop and the middleware chain; build a validated CRUD API with correct status codes and central error handling; write SQL with joins; hash passwords and protect routes. |
| Mid    | Design a layered API; use transactions, indexes and caching correctly; implement auth (sessions/JWT/refresh); write integration tests; log, monitor and shut down gracefully; run background jobs; ship with Docker. |
| Senior | Find and fix event-loop, memory and DB bottlenecks; scale horizontally; design for failure (timeouts, retries, idempotency, outbox); choose between architectures and frameworks with trade-offs; run system-design interviews; explain Express internals. |

---

## Phase 0 — The server runtime (Weeks 1–2) · Junior

### Week 1 — HTTP and Node.js internals
| Day | Topic |
| --- | ----- |
| 1 | How a request travels: DNS, TCP handshake, TLS, HTTP/1.1 vs 2 vs 3; reading `curl -v` |
| 2 | HTTP messages: methods, safe vs idempotent, status code classes and the codes you must know |
| 3 | Headers: Content-Type, Content-Length, chunked transfer, content negotiation, Cache-Control, ETag, Authorization, Set-Cookie attributes |
| 4 | Node.js runtime: V8 + libuv, one JS thread, event-loop phases, the libuv thread pool |
| 5 | Microtasks vs macrotasks: `process.nextTick`, promise jobs, `setImmediate` vs `setTimeout`; predict-the-output drills |
| 6 | Modules: CommonJS vs ESM, `"type"`, `"exports"`, top-level await; TypeScript for Node (`tsconfig`, `tsx`, and Node's built-in type stripping) |
| 7 | **Review** — explain the event loop in 3 minutes on a whiteboard |

### Week 2 — Node core for servers
| Day | Topic |
| --- | ----- |
| 8  | EventEmitter: the pattern, the `error` event, listener leaks |
| 9  | Buffers and encodings |
| 10 | Streams: readable, writable, duplex, transform; backpressure; `pipeline()` |
| 11 | `fs`, `path`, `process`: async vs sync APIs, env vars, exit codes, signals (SIGTERM, SIGINT) |
| 12 | The raw `http` module: a server with hand-written routing and JSON body parsing |
| 13 | Errors in Node: throw vs reject, `unhandledRejection`, `uncaughtException`, operational vs programmer errors |
| 14 | **Review + Lab 0** — zero-dependency JSON API on `http` (3 routes, body parsing, 404, 500) |

## Phase 1 — Express core (Weeks 3–5) · Junior

### Week 3 — Express fundamentals
| Day | Topic |
| --- | ----- |
| 15 | What Express adds on top of `http`; app setup with Express 5 + TypeScript |
| 16 | Routing: methods, paths, params, `app.route()`; Express 5 path syntax (`/*splat`, `{/:optional}`) vs Express 4 |
| 17 | `req`: params, query (parser, read-only getter in v5), body, headers, `ip`, `hostname`, `protocol`, `get()`; `trust proxy` and why `req.ip` is wrong behind a load balancer without it |
| 18 | `res`: `status`, `json`, `send`, `set`, `type`, `redirect`, `sendStatus`, `headersSent`; responding exactly once |
| 19 | `express.Router`: mounting, `mergeParams`, modular route files |
| 20 | Middleware model: `(req, res, next)`, stack order, `app.use` vs `app.METHOD` vs `app.all`, `next('route')`, `next('router')` |
| 21 | **Review + Lab 1** — Stockroom skeleton: in-memory products CRUD |

### Week 4 — Middleware and errors
| Day | Topic |
| --- | ----- |
| 22 | Built-in middleware: `json` (limits), `urlencoded`, `raw` (webhooks), `text`, `static` |
| 23 | Writing middleware: timing, request id, extending `Request` with TS declaration merging |
| 24 | Error middleware: 4 arguments; async errors in Express 5 vs Express 4 (wrappers, `express-async-errors`) |
| 25 | Error architecture: `AppError`, error codes, one error body shape, RFC 9457 problem details, 404 handler |
| 26 | Express 4 → 5: removed APIs, `req.body` default, `req.query`, path syntax, `res.status` validation |
| 27 | Third-party middleware and its order: `helmet`, `cors`, `compression`, `cookie-parser`, `pino-http` |
| 28 | **Review + Lab 2** — central error handler, request id, request logging |

### Week 5 — API design and validation
| Day | Topic |
| --- | ----- |
| 29 | REST: resources, URLs, verbs, status codes per operation (201 + Location, 204, 400, 404, 409, 422) |
| 30 | Pagination (offset vs cursor), filtering, sorting, field selection |
| 31 | Validation at the edge with Zod: body, params, query, coercion, error formatting, inferred types |
| 32 | Layered architecture: routes → controller → service → repository; dependency direction |
| 33 | Configuration: env validation at startup, 12-factor, secrets |
| 34 | PUT vs PATCH, idempotency keys, ETag/If-Match concurrency, versioning, OpenAPI |
| 35 | **Review + Lab 3** — layers + Zod + config + OpenAPI; **junior mock interview** |

## Phase 2 — Data (Weeks 6–8) · Junior → Mid

### Week 6 — SQL and PostgreSQL
| Day | Topic |
| --- | ----- |
| 36 | Relational modeling: keys, normalization, 1:N, N:M; money as integers/`NUMERIC`, `timestamptz`, soft delete |
| 37 | Queries: JOINs, GROUP BY, aggregates, subqueries, window functions |
| 38 | Constraints (NOT NULL, UNIQUE, FK, CHECK): invariants in the DB vs in the app |
| 39 | Indexes: B-tree, composite column order, covering, when an index is skipped; `EXPLAIN ANALYZE` |
| 40 | Transactions, ACID, isolation levels and their anomalies |
| 41 | Locking: row locks, `SELECT … FOR UPDATE`, deadlocks, optimistic concurrency (version column) |
| 42 | **Review + Lab 4** — Postgres in Docker, raw SQL, place-order transaction |

### Week 7 — Data access from Node
| Day | Topic |
| --- | ----- |
| 43 | `pg` driver: pools, parameterized queries (SQL injection), pool sizing |
| 44 | Prisma: schema, client, CRUD, relations, `select` / `include` |
| 45 | Migrations: `migrate dev` vs `migrate deploy` vs `db push`; expand/contract zero-downtime changes |
| 46 | Prisma transactions (batch vs interactive), upserts, raw queries, the N+1 problem |
| 47 | Repository pattern; ORM vs query builder vs raw SQL trade-offs |
| 48 | MongoDB and Mongoose essentials; SQL vs NoSQL decision |
| 49 | **Review + Lab 5** — Prisma; prove the order flow is safe under parallel requests |

### Week 8 — Caching and Redis
| Day | Topic |
| --- | ----- |
| 50 | Redis data types and what each is for |
| 51 | Cache-aside, write-through, TTL, invalidation, cache stampede |
| 52 | HTTP caching from the server: Cache-Control, ETag/304, Last-Modified, Vary |
| 53 | In-process memoization vs distributed cache; consistency trade-offs |
| 54 | Redis for sessions and rate-limit counters; distributed locks and their limits |
| 55 | Data at scale: cursor pagination, batching, streaming query results to CSV |
| 56 | **Review + Lab 6** — cached reads, ETag, streamed CSV export; **SQL interview drill** |

## Phase 3 — Auth and security (Weeks 9–10) · Mid

### Week 9 — Authentication and authorization
| Day | Topic |
| --- | ----- |
| 57 | Password storage: hashing vs encryption, bcrypt/argon2, salts, timing-safe compare |
| 58 | Sessions and cookies: `express-session`, HttpOnly / Secure / SameSite, session fixation |
| 59 | JWT: structure, HS256 vs RS256, verification, expiry, the revocation problem |
| 60 | Access + refresh tokens: rotation, reuse detection, logout |
| 61 | OAuth 2.0 and OpenID Connect: authorization code + PKCE, client credentials; the server's role |
| 62 | Authorization: RBAC, ABAC, ownership checks (BOLA), API keys, gateway-injected identity |
| 63 | **Review + Lab 7** — register, login, refresh, logout, roles |

### Week 10 — Security
| Day | Topic |
| --- | ----- |
| 64 | OWASP API Security Top 10 |
| 65 | Injection: SQL, NoSQL operators, command injection, prototype pollution |
| 66 | CORS and CSRF from the server's side; security headers with `helmet` |
| 67 | Rate limiting and brute-force protection; body size limits; slow-client attacks and timeouts |
| 68 | SSRF, path traversal, upload safety, mass assignment, secrets, `npm audit` and supply chain |
| 69 | Webhooks: signature check on the raw body, replay protection, idempotent handling |
| 70 | **Review + Lab 8** — hardening pass + self-audit; **security mock interview** |

## Phase 4 — Production quality (Weeks 11–13) · Mid

### Week 11 — Testing
| Day | Topic |
| --- | ----- |
| 71 | The test pyramid for APIs; Vitest with TS + ESM |
| 72 | Unit tests for services; stubs, mocks, dependency injection for testability |
| 73 | Integration tests with `supertest`; separating `app` from `server` |
| 74 | Test databases: Docker/Testcontainers, rollback per test, seeding |
| 75 | Testing errors, auth and edge cases; contract tests from OpenAPI |
| 76 | Coverage, flaky tests, CI pipeline (lint, typecheck, test, build) |
| 77 | **Review + Lab 9** — Stockroom test suite |

### Week 12 — Observability and operations
| Day | Topic |
| --- | ----- |
| 78 | Structured logging with pino: levels, redaction, child loggers |
| 79 | Correlation ids with `AsyncLocalStorage` |
| 80 | Liveness vs readiness; graceful shutdown (SIGTERM, `server.close`, draining, closing pools) |
| 81 | Metrics: RED / USE, `prom-client`, histograms |
| 82 | Distributed tracing with OpenTelemetry |
| 83 | Server timeouts: `requestTimeout`, `headersTimeout`, `keepAliveTimeout` behind a load balancer |
| 84 | **Review + Lab 10** — logs, metrics, health, graceful shutdown |

### Week 13 — Background work and delivery
| Day | Topic |
| --- | ----- |
| 85 | Work outside the request: queues, BullMQ, retries, backoff, dead-letter queues |
| 86 | Scheduled work: cron vs workflow engines (Temporal); idempotent, at-least-once jobs |
| 87 | File uploads (`multer`, streaming to object storage, presigned URLs), large downloads |
| 88 | Docker for Node: multi-stage build, non-root user, `.dockerignore`, compose with Postgres + Redis |
| 89 | Deployment: per-environment config, migrations at deploy, rolling deploys |
| 90 | Node in containers: PID 1 and signals, memory limits, `--max-old-space-size` |
| 91 | **Review + Lab 11** — jobs + Docker compose; **mid-level mock interview** |

## Phase 5 — Performance and scale (Weeks 14–16) · Senior

### Week 14 — Performance in Node
| Day | Topic |
| --- | ----- |
| 92  | Measuring: autocannon / k6, p50 / p95 / p99, throughput |
| 93  | Blocking the event loop: detecting lag (`monitorEventLoopDelay`), large JSON, sync crypto, ReDoS |
| 94  | Offloading CPU: `worker_threads`, chunking with `setImmediate`, the thread pool |
| 95  | Profiling: `--inspect`, CPU profiles, flame graphs |
| 96  | Memory: V8 heap, GC, heap snapshots, finding leaks |
| 97  | Streaming responses, HTTP backpressure, compression trade-offs |
| 98  | **Review + Lab 12** — profile and fix two planted performance bugs |

### Week 15 — Scaling
| Day | Topic |
| --- | ----- |
| 99  | Scaling out: stateless services, `cluster`, load balancers, sticky sessions |
| 100 | Database under load: pool exhaustion, read replicas, PgBouncer, query tuning |
| 101 | Rate-limit algorithms: fixed window, sliding window, token bucket, leaky bucket; distributed limits |
| 102 | Caching at every layer, CDN, invalidation strategies |
| 103 | Express performance: middleware cost, router matching, serialization; Express vs Fastify |
| 104 | Load shedding, timeout budgets, 503 + Retry-After |
| 105 | **Review + Lab 13** — load-test, find the bottleneck, fix it, write the report |

### Week 16 — Real-time and APIs beyond REST
| Day | Topic |
| --- | ----- |
| 106 | Long polling vs SSE vs WebSockets: when each |
| 107 | WebSockets on an Express server (`ws`, socket.io); scaling with a Redis adapter |
| 108 | Server-Sent Events in Express |
| 109 | GraphQL essentials vs REST; N+1 and DataLoader |
| 110 | gRPC and Protobuf: services, streaming, deadlines, status codes, `@grpc/grpc-js` |
| 111 | API gateway and BFF patterns; service-to-service auth |
| 112 | **Review + Lab 14** — live stock updates over SSE |

## Phase 6 — Architecture (Weeks 17–19) · Senior

### Week 17 — Code architecture
| Day | Topic |
| --- | ----- |
| 113 | SOLID in services; dependency injection (manual, containers) |
| 114 | Clean / hexagonal architecture: ports and adapters; where Express belongs |
| 115 | DDD essentials: entities, value objects, aggregates, invariants |
| 116 | Modular monolith: module boundaries, shared kernel |
| 117 | Express internals: `Layer`, the router stack, how `next()` walks it |
| 118 | Express vs Fastify vs NestJS vs Koa vs Hono: trade-offs |
| 119 | **Review + Lab 15** — build a mini-Express from scratch |

### Week 18 — Distributed systems
| Day | Topic |
| --- | ----- |
| 120 | Microservices: when and when not; sync vs async communication |
| 121 | Message brokers: RabbitMQ (exchanges, queues, acks), Kafka (topics, partitions, consumer groups, ordering) |
| 122 | Delivery semantics: at-most / at-least / effectively-once; idempotent consumers |
| 123 | Transactional outbox, inbox, sagas (orchestration vs choreography) |
| 124 | CAP, eventual consistency, consistency inside one DB vs across services |
| 125 | Resilience: timeouts and cancellation (`AbortController`, `AbortSignal.timeout`), retries with backoff + jitter, circuit breakers, bulkheads, fallbacks |
| 126 | **Review + Lab 16** — outbox for order events |

### Week 19 — Senior engineering
| Day | Topic |
| --- | ----- |
| 127 | API evolution: backward compatibility, deprecation, versioning strategies |
| 128 | Multi-tenancy patterns |
| 129 | Large data migrations, backfills, feature flags |
| 130 | Incidents: debugging production with logs / metrics / traces, postmortems, runbooks |
| 131 | Technical decisions: ADRs, writing trade-offs, reviewing code |
| 132 | Threat modeling (STRIDE), audit logs, handling personal data |
| 133 | **Review + Lab 17** — ADRs for Stockroom |

## Phase 7 — Interview preparation (Weeks 20–21)

### Week 20 — System design
| Day | Topic |
| --- | ----- |
| 134 | The framework: requirements, estimates, API, data model, high level, deep dive, trade-offs |
| 135 | Design: URL shortener |
| 136 | Design: rate-limiter service |
| 137 | Design: notification service / job scheduler |
| 138 | Design: file upload and processing pipeline |
| 139 | Design: e-commerce order system |
| 140 | **Review** — timed mock system-design interview |

### Week 21 — Interview sprint
| Day | Topic |
| --- | ----- |
| 141 | Rapid-fire Node / Express questions |
| 142 | Live coding: write middleware (rate limiter, auth, cache), fix a buggy Express app |
| 143 | Debugging drill: "why does this request hang?" |
| 144 | SQL and data-modeling drill |
| 145 | Behavioral answers (STAR); explaining a real project you built |
| 146 | Full mock interview, junior → senior questions |
| 147 | **Final review** — list your gaps, redo the weakest days |
