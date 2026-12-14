# Phase 1: Express core

**Weeks 3–5 · Days 15–35 · Level: Junior**

You move from the raw `http` module to Express 5 and learn how to build an API that is structured, validated, configurable and honest about its contract. By the end, Stockroom is a layered, well-behaved HTTP service, still on in-memory data.

## Goals

1. Explain what Express adds to `http`, and use routing (Express 5 path syntax), `req`, `res`, routers and the middleware model correctly.
2. Build and order middleware: built-in parsers and static files, request ids, third-party standards (`helmet`, `cors`, `compression`, `cookie-parser`, `pino-http`), and error-handling middleware.
3. Design an error contract: one body shape, stable codes, correct status codes, RFC 9457 as an alternative.
4. Know exactly what changed between Express 4 and 5, and migrate safely.
5. Design REST resources, pagination, filtering and sorting; validate every input with Zod.
6. Structure code in layers with an enforced dependency rule; manage configuration and secrets.
7. Protect writes: `PUT` vs `PATCH`, optimistic concurrency (`ETag` + `If-Match`), idempotency keys; version and document the API with OpenAPI.

## Weeks

| Week | Theme | Days |
| ---- | ----- | ---- |
| 3 | Express fundamentals | [15: what Express adds](week-03/day-015-what-express-adds.md), [16: routing](week-03/day-016-routing.md), [17: `req`](week-03/day-017-request-object.md), [18: `res`](week-03/day-018-response-object.md), [19: routers](week-03/day-019-routers.md), [20: middleware model](week-03/day-020-middleware-model.md), [21: review and Lab 1](week-03/day-021-review-lab-1.md) |
| 4 | Middleware and errors | [22: built-in middleware](week-04/day-022-built-in-middleware.md), [23: writing middleware](week-04/day-023-writing-middleware.md), [24: error middleware](week-04/day-024-error-middleware-async.md), [25: error architecture](week-04/day-025-error-architecture.md), [26: Express 4 to 5](week-04/day-026-express-4-to-5.md), [27: third-party middleware](week-04/day-027-third-party-middleware.md), [28: review and Lab 2](week-04/day-028-review-lab-2.md) |
| 5 | API design and validation | [29: REST design](week-05/day-029-rest-design.md), [30: pagination and filtering](week-05/day-030-pagination-filtering-sorting.md), [31: validation with Zod](week-05/day-031-validation-with-zod.md), [32: layered architecture](week-05/day-032-layered-architecture.md), [33: configuration](week-05/day-033-configuration.md), [34: PUT/PATCH, idempotency, versioning](week-05/day-034-put-patch-idempotency-versioning.md), [35: review, Lab 3, mock interview](week-05/day-035-review-lab-3.md) |

## What "done" means

You are done with Phase 1 when all of these are true:

- You can draw an Express app's layer stack, trace three different requests through it (success, validation failure, unmatched route) and say which function handles each.
- You can write Express 5 route patterns (optional segments, wildcards), translate Express 4 ones, and list the silent behavior changes (`req.body`, `req.query`, `res.send(404)`, `res.json(status, body)`, `req.host`).
- Every failure of your API returns the same JSON error body with a stable code and a request id, and no failure leaks a stack, SQL or a secret.
- You can explain CORS, the order of the standard middleware, and why CORS is not a security boundary.
- You can justify each status code in your API contract, and each write endpoint is protected against lost updates and retries.
- **Lab 3 passes**: `node scripts/lab3-check.mjs` reports 10/10, the layer, catalog, config and Express 5 audit scripts pass, and `npm run build` produces a working `dist/`.
- You scored 22 or more of 28 in the Day 35 mock interview.

## Lab checkpoint

Stockroom after this phase: an Express 5 + TypeScript service with feature modules (`products`, `movements`, `orders`) split into routes, controller, service, repository interface and in-memory repository; a composition root; Zod-validated inputs; `loadConfig(env)`; a central error handler and error catalog; request ids and structured logs; `helmet`, `cors`, `compression`; strong ETags and `If-Match`; idempotent order creation; cursor pagination; `/v1`; `docs/openapi.yaml`. Details: [lab/checkpoints.md, W3, W4 and W5](../lab/checkpoints.md#w3--day-21-lab-1-express-skeleton).

## Interview material for this phase

- Question bank: [Express](../interview/question-bank-express.md)
- [Express 4 vs 5](../interview/express-4-vs-5.md)
- [Tricky questions](../interview/tricky-questions.md) (middleware order, "what is wrong with this middleware")

## What comes next

[Phase 2: Data](../phase-2-data/README.md). Your repositories are in-memory maps. Next you learn relational modeling, SQL, indexes, transactions and locking, then replace the maps with PostgreSQL through `pg` and Prisma, and add Redis for caching. The repository interfaces from Day 32 are exactly the seam where the change happens.
