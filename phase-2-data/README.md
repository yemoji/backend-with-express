# Phase 2: Data

**Weeks 6–8 · Days 36–56 · Level: Junior to Mid**

Your repositories stop being in-memory maps. You learn relational modeling and SQL, make the database enforce your rules, understand transactions and locking well enough to prove that orders cannot oversell, move Stockroom onto PostgreSQL through `pg` and Prisma, and then put Redis and HTTP caching in front of the reads. By the end, Stockroom stores everything in PostgreSQL, serves reads from caches with measured behavior, throttles abuse, and streams large exports in constant memory.

## Goals

1. Model a domain relationally (keys, normalization, 1:N, N:M, money and time types) and justify each deliberate denormalization.
2. Write and read SQL: joins, aggregates, subqueries, windows; put invariants in constraints; design indexes from queries and verify them with `EXPLAIN (ANALYZE, BUFFERS)`.
3. Explain ACID, MVCC and the isolation levels with a reproducible anomaly for each; choose between atomic updates, row locks and version checks; prevent deadlocks by ordering.
4. Use the `pg` driver safely (pools, parameters, allowlists for identifiers) and Prisma well (schema, client, migrations with expand/contract, interactive transactions, N+1 fixes).
5. Hide persistence behind repository interfaces with contract tests, and weigh ORM, query builder and raw SQL; know when a document database is and is not the right choice.
6. Use Redis for the jobs it is good at (counters, leaderboards, sessions, rate limits, short-lived locks), and implement cache-aside with invalidation, single-flight and graceful degradation.
7. Use HTTP caching (`Cache-Control`, `ETag`, `Last-Modified`, `Vary`) and decide between an in-process and a distributed cache with measurements.
8. Move large result sets in bounded memory: keyset loops, backpressure, CSV rules, and an honest answer to "what if it fails halfway".

## Weeks

| Week | Theme | Days |
| ---- | ----- | ---- |
| 6 | Relational databases and SQL | [36: relational modeling](week-06/day-036-relational-modeling.md), [37: queries](week-06/day-037-queries-joins-aggregates-windows.md), [38: constraints](week-06/day-038-constraints.md), [39: indexes and EXPLAIN](week-06/day-039-indexes-explain.md), [40: transactions and isolation](week-06/day-040-transactions-isolation.md), [41: locking and concurrency](week-06/day-041-locking-concurrency.md), [42: review and Lab 4](week-06/day-042-review-lab-4.md) |
| 7 | Drivers, Prisma and repositories | [43: `pg`, pools, injection](week-07/day-043-pg-driver-pools.md), [44: Prisma basics](week-07/day-044-prisma-basics.md), [45: migrations](week-07/day-045-migrations.md), [46: Prisma transactions and N+1](week-07/day-046-prisma-transactions-n-plus-one.md), [47: repository pattern](week-07/day-047-repository-pattern-orm-tradeoffs.md), [48: MongoDB](week-07/day-048-mongodb-mongoose.md), [49: review and Lab 5](week-07/day-049-review-lab-5.md) |
| 8 | Caching and Redis | [50: Redis data types](week-08/day-050-redis-data-types.md), [51: cache patterns](week-08/day-051-cache-patterns.md), [52: HTTP caching](week-08/day-052-http-caching.md), [53: in-process vs distributed](week-08/day-053-in-process-vs-distributed-cache.md), [54: sessions, rate limits, locks](week-08/day-054-redis-sessions-rate-limits-locks.md), [55: data at scale and streaming](week-08/day-055-data-at-scale-streaming.md), [56: review, Lab 6, SQL drill, mock interview](week-08/day-056-review-lab-6.md) |

## What "done" means

You are done with Phase 2 when all of these are true:

- You can sketch Stockroom's schema from memory, say which invariants are database constraints and which are application rules, and explain every deliberate denormalization (`unit_price_minor`, `on_hand`, `total_minor`).
- You can take a slow query, read its plan, say why it is slow, and fix it with an index or a rewrite, and you know when an index will *not* help.
- You can reproduce a lost update and a deadlock, and fix each in more than one way.
- Placing 50 parallel orders against 10 units sells exactly 10, the ledger equals the counter, and the checker fails against the naive implementation.
- Your migrations are the schema source of truth, a column change is done as expand, migrate, contract, and you can say what `migrate dev`, `migrate deploy` and `db push` each do.
- Your repositories have contract tests and no service imports an ORM type.
- Product reads are cached with cache-aside, `ETag` and `304`; you can demonstrate a stampede, the stale-write race and their fixes; and a Redis outage degrades the service instead of killing it.
- You can say, for each of "one instance runs the job", "deduplicate an email", "decrement stock", "refresh a cache entry" and "move money", whether a Redis lock is acceptable and why.
- A 200,000-row export streams with a flat memory profile, and you can explain what the client sees when it fails halfway.
- **Labs 4, 5 and 6 pass**: `lab4-check.mjs`, `concurrency-check.ts` and `lab6-check.mjs` report no failures against your running Stockroom.
- You scored at least 28 of 40 in the Day 56 mock interview and solved at least 7 of the 10 SQL drill tasks unaided.

## Lab checkpoint

Stockroom after this phase: PostgreSQL in Docker with constraints and indexes, accessed through Prisma behind repository interfaces (with `pg` and in-memory implementations kept for the contract tests); migrations applied by `prisma migrate deploy`; an order service whose stock strategy is provably safe under concurrency; Redis for view counters, cache-aside product reads, a login limiter and a lock demo; `ETag`, `Cache-Control` and `304` on product reads; a keyset-paged ledger and a streamed `GET /v1/reports/stock-movements.csv`. Details: [lab/checkpoints.md, W6, W7 and W8](../lab/checkpoints.md#w6--day-42-lab-4-sql-and-the-place-order-transaction).

## Interview material for this phase

- Question banks: [SQL and PostgreSQL](../interview/question-bank-sql-and-postgres.md), [caching and Redis](../interview/question-bank-caching-and-redis.md)
- [Tricky questions](../interview/tricky-questions.md) (transactions, `NOT IN` with nulls, cache invalidation)
- [Live coding](../interview/live-coding.md) (the SQL and streaming tasks)
- [System design](../interview/system-design.md) (read-heavy systems, caching layers, exports)

## What comes next

[Phase 3: Authentication and security](../phase-3-auth-security/README.md). With a real database behind the service you can store users, password hashes and refresh tokens. You will hash passwords correctly, implement sessions and JWT, rotate refresh tokens with reuse detection, add roles and ownership checks, and then harden the service against the OWASP API Top 10. Redis, which you just used for counters and locks, becomes the session and rate-limit store.
