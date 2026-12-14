# Phase 4: Production quality

**Weeks 11–13 · Days 71–91 · Level: Mid → Senior**

Stockroom is correct and defended; now it has to be **proven and operated**. In Week 11 you build the test suite that lets you change code without fear: a pyramid with Vitest and `supertest`, services tested through ports and fakes, integration tests on a real PostgreSQL, contract tests against `openapi.yaml`, coverage you can explain and a CI workflow. In Week 12 you make the running service observable and well behaved: structured logs with a request id that follows the request, liveness and readiness probes, graceful shutdown, metrics, traces and explicit server timeouts behind a load balancer. In Week 13 you move work out of the request (queues, scheduled jobs, streamed imports and downloads) and package and ship the system: a multi-stage image, compose, ordered migrations, rolling deploys and the realities of Node inside a container.

Most lessons end with a script that breaks something on purpose (a mutation, a leaked secret, a 100 MB upload, a missing `SIGTERM` handler) and a measurement of what happened, so "production quality" means "I have seen it fail and I know how it fails".

## Goals

1. Explain the test pyramid for an API and place each risk at the cheapest level that can show it; write tests that are deterministic, isolated and able to fail, and prove the last property with mutations.
2. Structure a service for testability: `createApp(deps)` separate from the composition root, ports and fakes, an injected clock and id generator; know what a fake can never prove and cover it with a contract test against the real database.
3. Test against a disposable real PostgreSQL (Testcontainers, truncate versus rollback, per-file isolation, factories), including the concurrency case that matters (50 parallel orders never oversell).
4. Test the unhappy paths: real-token authentication tests, the `500` path, framework-decided edge cases, and responses checked against `openapi.yaml`.
5. Read a coverage report critically, find and cure flaky tests, and run lint, types, tests with thresholds and a build in CI in the right order.
6. Log JSON with levels, redaction and a request id carried through `AsyncLocalStorage` into outgoing calls and job payloads.
7. Expose liveness and readiness correctly, and shut down gracefully: flip readiness, drain, close connections and pools in order, exit with the right code before the deadline.
8. Measure with RED and USE metrics (a duration histogram labelled by route pattern, never by URL), read percentiles from buckets with their error, and trace requests across services with OpenTelemetry without leaking query strings.
9. Set server timeouts as one budget behind a load balancer and explain, reproduce and fix the keep-alive `502`.
10. Run work outside the request with at-least-once semantics: idempotent handlers, retries with jittered backoff, permanent versus transient errors, dead-letter queues; schedule jobs once across instances and per business date.
11. Accept uploads in constant memory (`multer` with limits, streaming parsers, batched idempotent writes), and serve large downloads with ranges, validators and a safe `Content-Disposition`.
12. Build and ship: a multi-stage non-root image, `.dockerignore`, compose with health-gated start-up and a one-shot migration, deploys by immutable tag with expand/contract migrations, and a Node process that stops on `SIGTERM` and dies informatively when it runs out of memory.

## Weeks

| Week | Theme | Days |
| ---- | ----- | ---- |
| 11 | Testing | [71: pyramid and Vitest](week-11/day-071-test-pyramid-vitest.md), [72: unit tests and dependency injection](week-11/day-072-unit-tests-and-di.md), [73: integration tests with supertest](week-11/day-073-integration-tests-supertest.md), [74: test databases](week-11/day-074-test-databases.md), [75: errors, auth and contracts](week-11/day-075-testing-errors-auth-contracts.md), [76: coverage, flaky tests, CI](week-11/day-076-coverage-flaky-ci.md), [77: review and Lab 9](week-11/day-077-review-lab-9.md) |
| 12 | Observability and operations | [78: structured logging](week-12/day-078-structured-logging.md), [79: correlation ids with AsyncLocalStorage](week-12/day-079-correlation-ids-asynclocalstorage.md), [80: health and graceful shutdown](week-12/day-080-health-and-graceful-shutdown.md), [81: metrics](week-12/day-081-metrics.md), [82: tracing](week-12/day-082-tracing.md), [83: server timeouts](week-12/day-083-server-timeouts.md), [84: review and Lab 10](week-12/day-084-review-lab-10.md) |
| 13 | Jobs, files, containers and deployment | [85: queues with BullMQ](week-13/day-085-queues-bullmq.md), [86: scheduled work and Temporal](week-13/day-086-scheduled-work-temporal.md), [87: file uploads and downloads](week-13/day-087-file-uploads-downloads.md), [88: Docker for Node](week-13/day-088-docker-for-node.md), [89: deployment](week-13/day-089-deployment.md), [90: Node in containers](week-13/day-090-node-in-containers.md), [91: review, Lab 11, Phase 4 mock interview](week-13/day-091-review-lab-11.md) |

## What "done" means

You are done with Phase 4 when all of these are true:

- `npm run ci` (lint, types, unit and HTTP tests with coverage thresholds, build) is green and also runs in the CI workflow; the integration suite passes against a fresh PostgreSQL built by `migrate deploy`, five runs in a row, shuffled.
- You can show, for the test suite, a mutation that turns it red for each of at least five injected bugs, and a flaky test you reproduced and fixed at its cause.
- Services take their dependencies as ports; a test of the orders service uses fakes and an injected clock; one contract test runs the same cases against the fake and the real repository.
- The 50-parallel-orders test passes (stock never goes negative) and its naive counterpart fails when you remove the conditional update.
- Every log line is JSON; every request-scoped line carries `reqId`; the test password and the bearer token never appear in the log file; errors are logged under `err` with their stack.
- `/health/live` stays `200` when Postgres is down while `/health/ready` is `503`; with Redis down readiness is `200` with `degraded`.
- `/metrics` is served on a private port only; 80 distinct URLs add at most a few series; a duration histogram labelled by method, route pattern and status class is present, with buckets placed around your latency objective.
- A request to Stockroom shows up in the trace backend as one trace with the route, the database and any outgoing call; query-string secrets are redacted in exported spans.
- The server's `keepAliveTimeout` exceeds the load balancer's idle timeout and the configuration refuses to start otherwise; you have reproduced the keep-alive `502` and its fix.
- `docker stop` ends the API within a few seconds with exit code 0, and you can explain what exit codes 134, 137 and 143 mean.
- A placed order enqueues one confirmation job; the worker retries transient failures with jittered backoff, sends permanent failures to a dead-letter queue, and a second run of the same job sends nothing twice. The nightly snapshot runs once per business date from any number of instances.
- `POST /v1/products/import` ingests a large CSV in constant memory, reports rejected rows (bounded), is idempotent on re-upload, and answers `413`, `422` and `207` as documented.
- The image is multi-stage, runs as a non-root user, copies only what it needs and carries no secrets; `docker compose up` brings the stack up migrated once and healthy.
- You deploy by immutable tag with migration first, a health wait, a smoke test and a rollback, and you can show a column rename done as expand/contract with both versions' queries passing at every step.
- **Labs 9, 10 and 11 pass**: `lab9-check.mjs`, `lab10-check.mjs` and `lab11-check.mjs` report no failures against your Stockroom.
- You scored at least 28 of 40 in the Day 91 mock interview.

## Lab checkpoint

Stockroom after this phase: `vitest.config.ts` (unit, thresholds, UTC) and an integration config with a global container; `createApp(deps)`; factories; a contract test; a CI workflow; pino with redaction and `reqId`; `AsyncLocalStorage` context; `/health/live` and `/health/ready`; `createShutdown`; `/metrics` on its own port with default metrics, the route histogram, pool and queue gauges; OpenTelemetry started through `--import` with a redacting processor and Jaeger in compose; validated server timeouts; a BullMQ worker with `order-confirmation`, a dead-letter queue and a scheduled snapshot; the streamed import and a storage interface with signed URLs; a multi-stage `Dockerfile`, `compose.yaml`, `compose.prod.yaml` and `ops/deploy.sh`. Details: [lab/checkpoints.md, W11, W12 and W13](../lab/checkpoints.md#w11--day-77-lab-9-test-suite).

## What was not run while writing this phase

Be aware of the limits of the evidence behind these lessons; each lesson says it at the top of its Concept section, and the Verify items are listed in `PROGRESS.md`.

- **Docker was not available as an engine**: no image was built, no container ran, no healthcheck, `docker stop`, OOM kill or nginx behaviour was observed. Compose files were validated with `docker compose config` (which needs no daemon) and scripts with `bash -n`.
- **Redis and BullMQ were not run**: queue semantics (locks, stalled-job recovery, rate limiter, delayed jobs, the `failed` event timing) come from the installed package source and documentation; BullMQ's own backoff functions and all the processors were run against fakes.
- **Temporal, Jaeger, Prometheus and Grafana were not run**; the keep-alive `502` was reproduced with a hand-written proxy, not nginx.
- **PostgreSQL was exercised through PGlite** (one connection): SQL behaviour yes, concurrent lock waits no; Testcontainers' API was read from its types.
- **Linux-only behaviour** (PID 1 signal semantics, cgroups, `SIGTERM` delivery to Node handlers) was not executed: the work was done on Windows.
- The three lab checkers were run against **stand-in servers and fixture projects**, not against a full Stockroom; their live paths and the dependency-outage checks need Docker.

## Interview material for this phase

- Question banks: [testing and observability](../interview/question-bank-testing-and-observability.md), [jobs, Docker and deployment](../interview/question-bank-jobs-docker-deployment.md), plus the production sections of [Express](../interview/question-bank-express.md) and [HTTP and the Node runtime](../interview/question-bank-http-and-node-runtime.md)
- [Tricky questions](../interview/tricky-questions.md) (coverage versus quality, flaky tests, liveness versus readiness, exactly-once, `SIGTERM` and PID 1)
- [Live coding](../interview/live-coding.md) (a graceful shutdown, an idempotent job handler, a streaming CSV parser)
- [System design](../interview/system-design.md) (a job queue, a file upload service, a zero-downtime deploy)

## What comes next

[Phase 5: Performance and scale](../phase-5-performance-scale/README.md). You can now ship and operate Stockroom; next you make it fast and make it big. You will measure with `autocannon` and read percentiles, find what blocks the event loop and offload CPU, profile and fix memory problems, tune queries and connection pools, cache at the HTTP and Redis layers, and scale horizontally with the state questions that follow. The metrics, traces and memory budgets of this phase are the instruments you will use.
