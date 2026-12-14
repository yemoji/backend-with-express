# Phase 0: The server runtime

**Weeks 1–2 · Days 1–14 · Level: Junior**

Before any framework, you learn what a server actually is: a process that listens on a port, speaks HTTP over TCP, and runs your JavaScript on one thread driven by an event loop. Everything in later phases is built on these two weeks.

## Goals

1. Explain how a request travels (DNS, TCP, TLS, HTTP/1.1, 2 and 3) and read `curl -v` fluently.
2. Use HTTP semantics correctly: methods, safe and idempotent, status codes, headers, caching validators, cookies.
3. Explain the Node runtime: V8, libuv, the event loop phases, the thread pool, microtasks and `nextTick`, and recognise code that blocks the loop.
4. Use Node's core APIs the way servers need them: modules and TypeScript, `EventEmitter`, `Buffer`, streams with backpressure, `fs`, `path`, `process`, signals.
5. Build a working JSON API on the raw `http` module with a router, a safe body parser, an error model, persistence and graceful shutdown.

## Weeks

| Week | Theme | Days |
| ---- | ----- | ---- |
| 1 | HTTP and Node.js internals | [1: request journey](week-01/day-001-how-a-request-travels.md), [2: methods and status codes](week-01/day-002-http-messages-methods-status.md), [3: headers](week-01/day-003-http-headers.md), [4: runtime and event loop](week-01/day-004-nodejs-runtime-event-loop.md), [5: microtasks](week-01/day-005-microtasks-and-macrotasks.md), [6: modules and TypeScript](week-01/day-006-modules-and-typescript.md), [7: review](week-01/day-007-review.md) |
| 2 | Node core for servers | [8: EventEmitter](week-02/day-008-eventemitter.md), [9: buffers](week-02/day-009-buffers-and-encodings.md), [10: streams](week-02/day-010-streams.md), [11: fs, process, signals](week-02/day-011-fs-path-process-signals.md), [12: raw http server](week-02/day-012-raw-http-server.md), [13: errors](week-02/day-013-errors-in-node.md), [14: review and Lab 0](week-02/day-014-review-lab-0.md) |

## What "done" means

You are done with Phase 0 when all of these are true:

- You can explain the event loop in 3 minutes at a whiteboard, including nextTick and promise ordering, and you got 8 or more of 10 Day 5 drills right.
- You can state, without notes, which HTTP methods are safe and idempotent and choose among 400, 401, 403, 404, 405, 409, 413, 415, 422, 500, 502, 503, 504 with reasons.
- You can name what blocks the event loop and what uses the libuv thread pool.
- Your **Lab 0** passes: `node scripts/lab0-check.mjs` reports all checks green, `package.json` has no runtime `dependencies`, state survives a restart, and `SIGTERM` or Ctrl+C shuts the server down with exit code 0 after in-flight requests finish.
- You scored 16 or more out of 24 in the Day 14 mock interview.

## Lab checkpoint

Stockroom after this phase is a zero-dependency API on `node:http`: a hand-written router, safe JSON body parsing, in-memory products with CRUD and stock adjustment, atomic JSON persistence, NDJSON streaming, an `AppError` hierarchy, process-level handlers and graceful shutdown. Full state and checks: [lab/checkpoints.md, W1 and W2](../lab/checkpoints.md#w1--day-7-runtime-basics).

## Interview material for this phase

- Question bank: [HTTP and Node runtime](../interview/question-bank-http-and-node-runtime.md)
- Predict-the-output drills and event-loop ordering: [tricky questions](../interview/tricky-questions.md)

## What comes next

[Phase 1: Express core](../phase-1-express-core/README.md). Every piece you wrote by hand has an Express counterpart: the router (`express.Router`), the body reader (`express.json`), the reply helpers (`res.json`), the central error mapping (error middleware). You will recognise each one, and know what it does underneath.
