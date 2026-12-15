# Stockroom: the lab project

You build one project over the whole course: **Stockroom**, an inventory and order API. It lives in `~/express-lab/stockroom`, outside this repository.

Each day's **Build** section is one step on Stockroom. After every review day the app must run and pass the acceptance checks listed in [checkpoints.md](checkpoints.md). If a check fails, fix it before you start the next week.

## 1. What Stockroom does

A small company keeps products in a warehouse. Staff receive stock, adjust it and review reports. Customers place orders. Payments are confirmed by an external provider that calls a webhook. Everything that changes stock leaves a trail.

Capabilities, with the week where each arrives:

| Capability | Description | Week |
| ---------- | ----------- | ---- |
| Products | CRUD, SKU uniqueness, search, pagination | 1–5 |
| Stock movements | Append-only ledger of every change to stock | 3, 6–7 |
| Users and roles | `admin`, `manager`, `customer`; register, login, refresh, logout | 9 |
| Orders | A customer orders several products; stock is decremented safely under concurrency | 6–7 |
| Payment webhook | The provider calls us; signature checked on the raw body; handled idempotently | 10 |
| CSV export | Large stock-movement report, streamed | 8 |
| Background jobs | Order confirmation, low-stock alerts, nightly snapshot | 13 |
| Live updates | Stock changes pushed to clients over SSE | 16 |
| Events | Order events published through a transactional outbox | 18 |

## 2. Rules of the lab

1. **Everything is TypeScript, strict, ESM**, run with `tsx` in development. Node 22+.
2. **Prices are integers in minor units** (`priceMinor`, cents). Never floats for money.
3. **Timestamps are UTC**, stored as `timestamptz`, sent as ISO 8601 strings.
4. **IDs**: integers for `products`, `stock_movements`; UUIDs for `users` and `orders`. The mix is deliberate: you will see both.
5. **One error body shape** everywhere (from Day 25):

```json
{ "error": { "code": "PRODUCT_NOT_FOUND", "message": "Product 42 not found", "details": null } }
```

6. **No new library unless the lesson introduces it.** The libraries used are listed in section 8.
7. Commit at the end of every Build step. The commit message starts with `day-NNN:`.

## 3. Domain model

```mermaid
erDiagram
    users ||--o{ orders : places
    orders ||--|{ order_items : contains
    products ||--o{ order_items : "ordered as"
    products ||--o{ stock_movements : "changes"
    orders ||--o{ stock_movements : "causes"
    users ||--o{ refresh_tokens : owns
    users ||--o{ stock_movements : "performed by"
    orders ||--o{ outbox_events : emits

    users {
        uuid id PK
        text email UK
        text password_hash
        text role "admin | manager | customer"
        timestamptz created_at
    }
    products {
        int id PK
        text sku UK
        text name
        int price_minor "CHECK >= 0"
        int on_hand "CHECK >= 0"
        int version "optimistic locking"
        timestamptz created_at
        timestamptz updated_at
    }
    stock_movements {
        bigint id PK
        int product_id FK
        int delta "non-zero, signed"
        text reason "receipt | adjustment | order | cancellation"
        uuid order_id FK "nullable"
        uuid created_by FK "nullable"
        timestamptz created_at
    }
    orders {
        uuid id PK
        uuid customer_id FK
        text status "pending | paid | cancelled | fulfilled"
        int total_minor
        text idempotency_key UK "nullable, per customer"
        timestamptz created_at
    }
    order_items {
        bigint id PK
        uuid order_id FK
        int product_id FK
        int quantity "CHECK > 0"
        int unit_price_minor
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        text token_hash UK
        uuid family_id
        timestamptz expires_at
        timestamptz revoked_at
    }
    outbox_events {
        bigint id PK
        text type
        jsonb payload
        timestamptz created_at
        timestamptz published_at "null until relayed"
    }
```

**Invariant that matters most:** `products.on_hand` always equals the sum of `stock_movements.delta` for that product, and it never goes below zero, even when many orders arrive at the same moment. `on_hand` is a denormalized counter kept in step with the ledger inside one transaction. You will prove this invariant under concurrency on Day 49.

Order status machine:

```text
pending --(payment webhook: paid)--> paid --(manager marks)--> fulfilled
   |                                   |
   +---------(cancel)------------------+--> cancelled   (stock returned by a "cancellation" movement)
```

## 4. HTTP API (final shape)

All routes are under `/v1` from Day 34, except health, metrics and webhooks. `Auth` shows who may call it once Week 9 is done. Before then, routes are open.

| Method | Path | Auth | Purpose |
| ------ | ---- | ---- | ------- |
| GET | `/health/live`, `/health/ready` | none | Liveness, readiness |
| GET | `/metrics` | internal | Prometheus metrics |
| POST | `/v1/auth/register` | none | Create a customer account |
| POST | `/v1/auth/login` | none | Returns access token + refresh token |
| POST | `/v1/auth/refresh` | refresh token | Rotates the refresh token |
| POST | `/v1/auth/logout` | refresh token | Revokes the token family |
| GET | `/v1/me` | any user | The current user |
| GET | `/v1/products` | any user | List: `limit`, `cursor` or `page`, `q`, `sort`, `fields` |
| POST | `/v1/products` | manager+ | Create. 201 + `Location`, 409 on duplicate SKU |
| GET | `/v1/products/:id` | any user | One product, with `ETag` |
| PUT | `/v1/products/:id` | manager+ | Replace; `If-Match` required, 412 on mismatch |
| PATCH | `/v1/products/:id` | manager+ | Partial update |
| DELETE | `/v1/products/:id` | admin | Delete (409 if referenced by orders) |
| POST | `/v1/products/:id/movements` | manager+ | Receive or adjust stock |
| GET | `/v1/products/:id/movements` | manager+ | Movement history, paginated |
| POST | `/v1/orders` | customer | Place an order; honours `Idempotency-Key` |
| GET | `/v1/orders` | customer (own), manager+ (all) | List |
| GET | `/v1/orders/:id` | owner or manager+ | One order with items |
| POST | `/v1/orders/:id/cancel` | owner or manager+ | Cancel, return stock |
| POST | `/v1/orders/:id/fulfil` | manager+ | Mark fulfilled |
| POST | `/webhooks/payments` | HMAC signature | Payment provider callback |
| GET | `/v1/reports/stock-movements.csv` | manager+ | Streamed CSV, filters `from`, `to` |
| GET | `/v1/stream/stock` | any user | SSE stream of stock changes |
| POST | `/v1/products/import` | manager+ | CSV upload that creates products |

Status codes follow Day 29. Error codes are `UPPER_SNAKE_CASE`.

## 5. Process layout (final)

```text
          +----------+      +-------------------+      +------------+
 client ->|  nginx   |----->|  api (Express 5)  |----->| PostgreSQL |
          | (optional)|     |  N instances      |      +------------+
          +----------+      |                   |----->+------------+
                            +---------+---------+      |   Redis    |
                                      |                +------+-----+
                            +---------v---------+             |
                            | worker (BullMQ)   |<------------+
                            | outbox relay      |-----> RabbitMQ -----> consumers (in the worker)
                            +-------------------+       (Day 121)       notifications, payment saga,
                                                                        order-summary projection
```

- **api**: the HTTP server. Stateless.
- **worker**: separate entry point; runs the BullMQ consumers, the outbox relay (one active instance, Day 123) and the RabbitMQ consumers (notifications, payment saga, order-summary projection).
- **rabbitmq** (from Day 121): the event bus between the outbox relay and the consumers. **payments-stub** (from Day 125): a stand-in payment provider with a chaos switch.
- Both share the codebase and the database.

## 6. Final project structure

You grow into this layout. Early days use a flatter version; Day 32 and Day 116 reorganize it.

```text
stockroom/
  compose.yaml                 postgres, redis (+ api, worker, nginx later)
  Dockerfile                   Day 88
  package.json
  tsconfig.json
  .env.example
  prisma/
    schema.prisma              Day 44
    migrations/
  db/                          Weeks 6: hand-written SQL before Prisma
    schema.sql
    queries.sql
  src/
    server.ts                  bootstrap: config -> app -> listen -> graceful shutdown
    app.ts                     createApp(deps): builds the Express app (no listen)
    worker.ts                  queue consumers + outbox relay
    config/env.ts              Zod-validated env, typed `config`
    lib/                       logger, app-error, context (AsyncLocalStorage), redis, clock
    middlewares/               request-id, error-handler, not-found, auth, rate-limit, ...
    modules/
      identity/                routes, controller, service, repository, schema
      catalog/                 products
      inventory/               stock movements
      orders/                  orders, order items
      payments/                webhook
      reporting/               csv export
      events/                  outbox, relay, SSE
  tests/
    unit/  integration/  contract/
  scripts/                     seed, load tests, backfills
  docs/
    adr/                       Day 131
    runbooks/                  Day 130
    openapi.yaml               Day 34
  experiments/                 side projects that are not part of the app: mongo, graphql, grpc
```

## 7. Environment variables

Validated with Zod at startup (Day 33). Names are fixed so the lessons agree:

| Variable | Example | Introduced |
| -------- | ------- | ---------- |
| `NODE_ENV` | `development` | Day 11 |
| `PORT` | `3000` | Day 11 |
| `LOG_LEVEL` | `info` | Day 33 |
| `DATABASE_URL` | `postgresql://stockroom:stockroom@localhost:5433/stockroom` | Day 43 |
| `REDIS_URL` | `redis://localhost:6380` | Day 50 |
| `JWT_ACCESS_SECRET` | 32+ random bytes, base64 | Day 59 |
| `ACCESS_TOKEN_TTL_SECONDS` | `900` | Day 59 |
| `REFRESH_TOKEN_TTL_SECONDS` | `1209600` | Day 60 |
| `PAYMENT_WEBHOOK_SECRET` | random | Day 69 |
| `CORS_ORIGINS` | `http://localhost:5173` | Day 66 |
| `TRUST_PROXY` | `loopback` | Day 17 |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318` | Day 82 |
| `SHED_MAX_INFLIGHT`, `SHED_MAX_INFLIGHT_BEST_EFFORT` | `200`, `20` | Day 104 |
| `SHED_MAX_LAG_MS` | `70` | Day 104 |
| `REQUEST_BUDGET_MS` | `3000` | Day 104 |
| `LONGPOLL_MAX_WAITERS` | `1000` | Day 106 |
| `WS_MAX_CONNECTIONS` | `5000` | Day 107 |
| `SSE_MAX_STREAMS` | `5000` | Day 108 |
| `AUTH_MODE` | `gateway` (or `jwt` locally) | Day 111 |
| `GATEWAY_SIGNING_SECRET` | 32+ random bytes, base64 | Day 111 |
| `SERVICE_TOKEN_PRIVATE_KEY` | Ed25519 private key (PEM) | Day 111 |
| `AMQP_URL` | `amqp://stockroom:stockroom@localhost:5673` | Day 121 |
| `PAYMENT_API_URL` | `http://localhost:4010` (the compose `payments-stub`) | Day 125 |

## 8. Libraries used

Only these, each introduced on the day shown. Where the roadmap names no library for a topic, the course picks one and says so.

| Library | Purpose | Day |
| ------- | ------- | --- |
| `express` (5.1+) | HTTP framework | 15 |
| `zod` | Validation, env parsing | 31 |
| `helmet`, `cors`, `compression`, `cookie-parser` | Standard middleware | 27 |
| `pino`, `pino-http` | Logging | 27, 78 |
| `pg` | PostgreSQL driver | 43 |
| `prisma`, `@prisma/client` | ORM and migrations | 44 |
| `mongoose` | MongoDB (experiment only) | 48 |
| `ioredis` | Redis client (BullMQ also uses it) | 50 |
| `argon2` (and `bcrypt` for comparison) | Password hashing | 57 |
| `express-session` (with our own small `ioredis` store; `connect-redis` 11 expects the `redis` client, see Day 58) | Sessions | 58 |
| `jose` | JWT/JWK handling (after a hand-rolled HS256) | 59 |
| `vitest`, `supertest`, `@testcontainers/postgresql` | Testing | 71–74 |
| `yaml` (dev dependency, tests only) | Parse `openapi.yaml` in the contract test | 75 |
| `prom-client` | Metrics | 81 |
| `@opentelemetry/*` | Tracing | 82 |
| `bullmq` | Queues | 85 |
| `multer` | Uploads | 87 |
| `fastify`, `light-my-request` (dev) | Framework comparison endpoint; in-process per-request measurement | 103, 118 |
| `koa`, `hono`, `@hono/node-server`, `@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`, `reflect-metadata`, `rxjs` | Framework comparison only, in a scratch folder; never installed in Stockroom | 118 |
| `ws`, `socket.io` | WebSockets | 107 |
| `graphql`, `dataloader` | GraphQL experiment | 109 |
| `@grpc/grpc-js`, `@grpc/proto-loader` | gRPC experiment | 110 |
| `amqplib` | RabbitMQ: experiment on Day 121, Stockroom's event bus (outbox relay and consumers) from Day 123 | 121 |
| `autocannon` | Load testing | 92 |
| `typescript`, `tsx`, `eslint`, `typescript-eslint`, `prettier` | Tooling | 6 |

## 9. The lab step for every day

One line per day. The lesson gives details, code and acceptance criteria. Review days (every 7th) assemble the week and run the checkpoint.

### Phase 0: server runtime (no Express yet)

| Day | Step |
| --- | ---- |
| 1 | Create the repo. Run a 10-line `node:http` server and annotate every line of `curl -v` output against it. |
| 2 | Write `docs/api-contract.md`: every Stockroom route with method, safe/idempotent class and expected status codes. |
| 3 | Add `Content-Type`, `Content-Length`, `Cache-Control` and a hash-based `ETag` (with 304) to a read-only product list on the raw server. |
| 4 | Build `src/lib/loop-lag.ts`, a timer-drift meter, and show how a CPU loop starves the server. |
| 5 | Add a trace log that prints event-loop ordering for a request; solve ten predict-the-output drills in `scratch/`. |
| 6 | Convert the lab to TypeScript strict + ESM + `tsx`; add `npm run dev`, `typecheck`. |
| 7 | **Review.** Checkpoint W1. |
| 8 | Make the product store an `EventEmitter` that emits `stock-changed`; reproduce and fix a listener leak. |
| 9 | Read request bodies as `Buffer` chunks with a size cap; add `base64url` and hex helpers. |
| 10 | Stream `GET /products.ndjson` from the store through a `Transform` with `pipeline()`. |
| 11 | Config from env, atomic JSON persistence (`temp file + rename`), SIGTERM/SIGINT graceful exit. |
| 12 | Hand-written router and JSON body parser: products CRUD on raw `http`. |
| 13 | Error classes, 400/404/500 mapping, process-level handlers. |
| 14 | **Review + Lab 0.** Zero-dependency JSON API. |

### Phase 1: Express core

| Day | Step |
| --- | ---- |
| 15 | Port Lab 0 to Express 5: `app.ts` (createApp) and `server.ts` (listen). |
| 16 | Products routes with params, an optional segment, and a `/*splat` fallback. |
| 17 | `GET /products?q=&limit=`, headers, `req.ip` with `trust proxy`; a dev-only `/_debug/request`. |
| 18 | Correct status codes and `Location` on create; `204` on delete; never respond twice. |
| 19 | Split into routers; nested `/products/:productId/movements` with `mergeParams`. |
| 20 | Timing middleware, a mounted admin sub-app, `next('route')` exercise. |
| 21 | **Review + Lab 1.** In-memory CRUD skeleton. |
| 22 | `express.json({ limit })`, `urlencoded`, `express.raw` on `/webhooks/payments`, `express.static`. |
| 23 | Request-id and timing middleware; `req.id` typed with declaration merging. |
| 24 | Error middleware (4 args); async handlers; the Express 4 wrapper shown for comparison. |
| 25 | `AppError`, error codes, one body shape, 404 handler. |
| 26 | Express 4→5 audit of the lab; `docs/express-4-vs-5.md`. |
| 27 | `helmet`, `cors`, `compression`, `cookie-parser`, `pino-http` in the right order. |
| 28 | **Review + Lab 2.** Central errors, request id, logging. |
| 29 | Status code per operation; `409` duplicate SKU; sketch of `/orders`. |
| 30 | Offset and cursor pagination, filter, sort allowlist, `fields`. |
| 31 | Zod schemas for body, params, query; 422 with field errors. |
| 32 | Routes → controller → service → repository (in-memory repository). |
| 33 | Zod-validated env config, `.env.example`. |
| 34 | PUT vs PATCH, `If-Match`/ETag (412), `Idempotency-Key` on `POST /orders`, `/v1`, hand-written `openapi.yaml`. |
| 35 | **Review + Lab 3.** Layers + Zod + config + OpenAPI. Junior mock interview. |

### Phase 2: data

| Day | Step |
| --- | ---- |
| 36 | Design the schema on paper and in `db/schema.sql`. |
| 37 | Write the report queries in `db/queries.sql`, including a window function. |
| 38 | Add constraints: `CHECK (on_hand >= 0)`, `UNIQUE (sku)`, foreign keys. |
| 39 | Seed 100k movements, add indexes, record `EXPLAIN ANALYZE` before and after. |
| 40 | Write the place-order transaction in `psql`; reproduce a lost update with two sessions. |
| 41 | Fix it with a conditional `UPDATE`; try `FOR UPDATE`, a version column and provoke a deadlock. |
| 42 | **Review + Lab 4.** Postgres in Docker, raw SQL, place-order transaction. |
| 43 | Replace the in-memory repository with `pg` and a pool; show an SQL-injection attempt failing. |
| 44 | `prisma/schema.prisma` matching `db/schema.sql`; CRUD through `PrismaClient`. |
| 45 | Baseline migration, an expand/contract column change, `migrate deploy` script. |
| 46 | Place order with an interactive transaction; reproduce and fix an N+1 on order listing. |
| 47 | Repository interfaces with Prisma implementations; write the ORM trade-off note. |
| 48 | Mongo side experiment in `experiments/mongo`; ADR "why Stockroom stays on Postgres". |
| 49 | **Review + Lab 5.** 50 parallel orders on 10 units of stock: exactly 10 succeed. |
| 50 | Redis in use: view counters (`INCR`), top-viewed products (sorted set). |
| 51 | Cache-aside for `GET /products/:id`: TTL, invalidation on write, single-flight. |
| 52 | `Cache-Control`, ETag/304, `Last-Modified`, `Vary` on product reads. |
| 53 | In-process LRU for the category list versus Redis; measure both. |
| 54 | Redis fixed-window rate counter (hand-written), a `SET NX PX` lock demo. |
| 55 | Keyset pagination loop and `GET /reports/stock-movements.csv` streamed. |
| 56 | **Review + Lab 6.** Cached reads, ETag, streamed CSV. SQL interview drill. |

### Phase 3: auth and security

| Day | Step |
| --- | ---- |
| 57 | `users` table; register with `argon2`; timing-safe verification. |
| 58 | Session login under `/auth/session/*` with `express-session` and Redis (kept for comparison). |
| 59 | Hand-rolled HS256 JWT, then `jose`; `requireAuth` middleware; `/me`. |
| 60 | Refresh tokens: hashed storage, rotation, reuse detection, logout. |
| 61 | Mock identity provider (`tools/mock-idp.ts`) and an authorization-code + PKCE client. |
| 62 | `requireRole`, ownership check on orders (BOLA), hashed API keys, trusted `X-User-Info`. |
| 63 | **Review + Lab 7.** Register, login, refresh, logout, roles. |
| 64 | Self-audit against the OWASP API Top 10; write the findings list. |
| 65 | Injection test payloads; sort allowlist; prototype-pollution guard. |
| 66 | CORS allowlist, cookie `SameSite`, CSRF token on session routes, `helmet` tuned. |
| 67 | Login rate limit (Redis), body limits, request/headers timeouts. |
| 68 | SSRF-safe URL fetch for product images, path-traversal-safe file serving, strict Zod (mass assignment), `npm audit` script. |
| 69 | Payment webhook: raw-body HMAC, timestamp window, dedupe table, idempotent `paid`. |
| 70 | **Review + Lab 8.** Hardening pass and self-audit. Security mock interview. |

### Phase 4: production quality

| Day | Step |
| --- | ---- |
| 71 | Vitest + TypeScript + ESM; first tests on pure functions (money, cursor encode/decode). |
| 72 | Unit-test the order service with a fake repository; constructor injection. |
| 73 | Split `app` from `server`; supertest tests for products and orders. |
| 74 | Testcontainers Postgres; truncate-and-seed per test file. |
| 75 | Error, auth and edge-case tests; a contract test against `openapi.yaml`. |
| 76 | Coverage, deflake a planted flaky test, CI workflow file. |
| 77 | **Review + Lab 9.** Test suite. |
| 78 | `pino` redaction, levels, child loggers. |
| 79 | `AsyncLocalStorage` request context so every log line carries the request id. |
| 80 | `/health/live`, `/health/ready`, graceful shutdown that drains and closes pools. |
| 81 | `prom-client`: `/metrics`, RED histogram, pool gauges. |
| 82 | OpenTelemetry tracing with Jaeger in compose. |
| 83 | Explicit server timeouts; reproduce a keep-alive 502 behind nginx and fix it. |
| 84 | **Review + Lab 10.** Logs, metrics, health, graceful shutdown. |
| 85 | BullMQ `order-confirmation` queue, `src/worker.ts`, retries with backoff, a dead-letter queue. |
| 86 | Nightly stock snapshot as a scheduled job; idempotent run; compare with Temporal. |
| 87 | `POST /products/import` with `multer`, streamed CSV parse; a storage interface. |
| 88 | Multi-stage `Dockerfile`, non-root user, `.dockerignore`; api + worker in compose. |
| 89 | Per-environment config; `migrate deploy` as a one-shot step; healthchecks; rolling-deploy notes. |
| 90 | PID 1 and signals in the container; memory limit; `--max-old-space-size`. |
| 91 | **Review + Lab 11.** Jobs + compose. Mid-level mock interview. |

### Phase 5: performance and scale

| Day | Step |
| --- | ---- |
| 92 | `autocannon` baseline for `/products` and `/orders`; record p50/p95/p99. |
| 93 | A planted blocking bug in a search route; detect it with `monitorEventLoopDelay`; fix. |
| 94 | A CPU-heavy report moved to a `worker_threads` pool. |
| 95 | CPU profile and flame graph; fix the hot function. |
| 96 | A planted memory leak; heap snapshot diff; fix. |
| 97 | Streamed large export with backpressure; compression trade-off measured. |
| 98 | **Review + Lab 12.** Fix two planted performance bugs. |
| 99 | Two api instances behind nginx; prove statelessness; `cluster` experiment. |
| 100 | Reproduce pool exhaustion; PgBouncer in compose; pool-size math. |
| 101 | Sliding-window and token-bucket limiters in Redis (Lua); compare. |
| 102 | `s-maxage`, `stale-while-revalidate`, nginx cache; invalidation plan. |
| 103 | Measure middleware cost; a Fastify comparison endpoint. |
| 104 | Load-shedding middleware (503 + `Retry-After`); `AbortSignal` timeout budget. |
| 105 | **Review + Lab 13.** Load test, find the bottleneck, fix it, write the report. |
| 106 | Long-poll `/stock/changes?since=`; decision table. |
| 107 | `ws` endpoint; two instances with a Redis fan-out. |
| 108 | `/v1/stream/stock` SSE with heartbeat, `Last-Event-ID`, Redis pub/sub. |
| 109 | GraphQL experiment with DataLoader. |
| 110 | gRPC `StockService` experiment with deadlines. |
| 111 | Gateway in front of the api with injected identity header; service token. |
| 112 | **Review + Lab 14.** Live stock updates over SSE. |

### Phase 6: architecture

| Day | Step |
| --- | ---- |
| 113 | Constructor injection everywhere; a composition root. |
| 114 | Ports (`StockRepository`, `PaymentGateway`, `Mailer`) and adapters; Express becomes one adapter. |
| 115 | `Order` aggregate and `Money` value object enforce invariants. |
| 116 | Modules with public entry points; an ESLint rule forbids deep imports. |
| 117 | Read Express's router source; annotated trace of `next()`. |
| 118 | A Fastify version of one route; the framework-choice ADR. |
| 119 | **Review + Lab 15.** Mini-Express (`minix`) runs part of the Stockroom suite. |
| 120 | Service-boundary map; ADR "modular monolith first". |
| 121 | RabbitMQ experiment: publish `order.placed`, consume with acks. |
| 122 | Idempotent consumer with an inbox table; redelivery test. |
| 123 | Transactional outbox table and relay; a small order saga. |
| 124 | Consistency map of every read path; an eventually consistent `order_summary` projection. |
| 125 | Payment client with timeout, retry with jitter and a circuit breaker. |
| 126 | **Review + Lab 16.** Outbox for order events. |
| 127 | `Deprecation` and `Sunset` headers; a v2 response shape with compat tests. |
| 128 | Tenant column and Postgres row-level security experiment. |
| 129 | Batched, resumable backfill script; a feature flag for a new pricing path. |
| 130 | An incident drill with a planted failure; postmortem and runbook. |
| 131 | Five ADRs written retrospectively; review a supplied diff. |
| 132 | STRIDE table, audit-log table, PII inventory and a delete-my-data endpoint. |
| 133 | **Review + Lab 17.** ADRs. |

### Phase 7: interview preparation

| Day | Step |
| --- | ---- |
| 134 | Write the system-design template into your notes; apply it to Stockroom's order flow. |
| 135 | Design a URL shortener on paper; then implement its core in `drills/`. |
| 136 | Design a rate-limiter service; compare with your Day 101 code. |
| 137 | Design a notification service; map it onto your queue and outbox. |
| 138 | Design an upload pipeline; map it onto the Day 87 import. |
| 139 | Design an order system at 100x scale; list what in Stockroom breaks first. |
| 140 | **Review.** Timed mock system-design interview. |
| 141 | Answer 50 rapid-fire questions aloud; record the ones you miss. |
| 142 | Write three middleware pieces under a timer in `drills/`. |
| 143 | Debug three planted hanging-request apps. |
| 144 | SQL and modeling drill on Stockroom's schema. |
| 145 | Write three STAR stories, one of them about Stockroom. |
| 146 | Full mock interview, junior to senior. |
| 147 | **Final review.** Gap list and re-study plan. |

## 10. How a lesson's Build section is written

Each Build section has:

1. **Goal**: one sentence.
2. **Steps**: numbered, each with the file to create or change.
3. **Acceptance criteria**: curl or test commands with the expected status and body. If the app does not meet them, the step is not done.
4. **Solution** inside `<details>`: try first, look second.

Lessons show only the new or changed code. If the lesson shows a file in full, it is complete and runnable. If you fall behind or break the project, the checkpoint file describes the expected state, so you can rebuild any week from it.
