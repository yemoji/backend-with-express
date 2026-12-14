# Day 80: Liveness, readiness and graceful shutdown

**Day 80 · Phase 4: Production quality · Week 12 · Level: Mid**

## Goal

By the end of today you can:

- explain the difference between **liveness**, **readiness** and **startup** checks, decide what each must (and must not) check, and keep them cheap and safe against probe storms;
- implement a **graceful shutdown**: stop receiving traffic, finish in-flight requests, close connections and pools in the right order, exit with the right code, with a hard deadline;
- reproduce the classic shutdown bugs (cut-off requests, a `server.close()` that never finishes because of keep-alive connections) and fix them;
- test shutdown behaviour without sending real signals.

## Recall (10 min)

1. (Day 11) Which signals does a container orchestrator send to stop a process, and what happens if a Node process has no handler for `SIGTERM`?
2. (Day 67) What do `keepAliveTimeout` and the load balancer's idle timeout have to do with each other?
3. (Day 43) What happens to queries waiting for a connection when a `pg` pool is closed while requests are still running?

<details>
<summary>Answers</summary>

1. `SIGTERM` first, then `SIGKILL` after a grace period (30 s by default in Kubernetes and Docker's 10 s). With no handler, Node's default action for `SIGTERM` is to exit immediately, cutting requests off (for a process that is **not** PID 1; as PID 1 in a container the signal is ignored instead, see Day 90).
2. If the server closes an idle keep-alive connection that the proxy still considers open, the proxy's next request on it fails (a sporadic `502`); the server's `keepAliveTimeout` should be longer than the proxy's idle timeout.
3. Pending and new `query` calls reject (the pool is ended); in-flight queries finish or fail depending on the driver. Close the pool only after the HTTP server has stopped accepting and finished requests.

</details>

## Concept (25 min)

> Run today on Node 22.20 with Express 5.3: a child process with an HTTP server, a slow endpoint, a readiness endpoint and a shutdown routine, driven by a parent process that sends a message in place of a signal (Windows does not deliver `SIGTERM` to a Node handler: `process.kill(pid, 'SIGTERM')` simply terminates the process, so I simulated the signal with an IPC message). A readiness check with timeouts, single-flight and caching was run with fake dependencies. Kubernetes behaviour is described from its documentation and was not run.

### Three questions an orchestrator asks

| Probe | The question | If it fails | What it must check |
| --- | --- | --- | --- |
| **Liveness** | "Is the process stuck beyond repair?" | the platform **restarts** the container | only that the process can answer (event loop turning): `GET /health/live` returns `200` with no dependencies |
| **Readiness** | "Should traffic be sent to me right now?" | the instance is **removed from the load balancer** (not restarted) until it passes again | that the instance can serve requests: database and cache reachable, migrations done, warm-up finished, **and not shutting down** |
| **Startup** | "Has it finished starting?" | keeps liveness from killing a slow starter | start-up work (loading caches, connecting) |

The most common mistake is putting dependency checks in the **liveness** probe. If PostgreSQL has a five-minute outage, every instance fails liveness, the orchestrator restarts all of them repeatedly, and when the database returns the service is in a restart storm (cold caches, reconnect floods). A dependency outage should make instances **unready** (traffic stops, or degrades) and leave them alive to recover by themselves.

### A readiness check that does not hurt (measured)

Readiness runs every few seconds on every instance, so it must be **cheap, bounded and cached**:

- **timeout per dependency** (300 ms in my run): a hung database must produce a failed check, not a hung probe;
- **parallel** checks (`Promise.all`);
- **cache** the result for a short TTL (2 s) and **single-flight** concurrent probes, so a burst of probes causes at most one check. I sent 1,000 probes at once: **one** database call in total;
- a minimal query (`SELECT 1`), never a business query; for Redis `PING`;
- return which check failed in the body (useful for operators), but keep the status code binary: `200` or `503`.

Measured with a healthy and a hanging dependency:

```text
healthy    : {"ok":true,"checks":{"postgres":{"ok":true,"ms":15},"redis":{"ok":true,"ms":14}}}
db hanging : {"ok":false,"checks":{"postgres":{"ok":false,"ms":314,"error":"postgres timed out after 300 ms"},"redis":{"ok":true,"ms":16}}}
```

Decide per dependency whether it is **critical** (no database, no service: not ready) or **optional** (Redis down: cache degrades to the database, Day 51; stay ready but report `degraded`). A readiness check that fails because an optional dependency is down turns a partial outage into a full one.

### What graceful shutdown must do

When the platform wants to stop an instance (deploy, scale-in, node drain) it sends `SIGTERM` and waits a grace period before `SIGKILL`. A good shutdown:

1. **Stops being ready first**: flip the readiness endpoint to `503` so the load balancer stops sending *new* requests. Load balancers notice after a probe interval, so **wait a short drain delay** (seconds) before closing the listener; requests still arrive in that window and must still be served.
2. **Stops accepting connections** with `server.close()` (which makes the listener refuse new connections) and **finishes in-flight requests**.
3. **Tells keep-alive clients to leave**: add `Connection: close` to responses sent after shutdown began, and close idle connections.
4. **Closes resources in dependency order**: HTTP server first, then job consumers and in-process queues, then database pool and Redis (Prisma `$disconnect()`, `redis.quit()`), then flush logs.
5. **Has a hard deadline** shorter than the platform's grace period (`SIGKILL` follows anyway): if draining takes too long, log and `process.exit(1)`.
6. **Exits with a meaningful code**: `0` for a clean shutdown, non-zero on a forced one.
7. Is **idempotent**: a second signal during shutdown does nothing (or forces exit).

### The two bugs, reproduced (measured)

I drove a child server with this timeline: a readiness check, a **600 ms request in flight**, the shutdown trigger at about 100 ms, a readiness check at 150 ms, a new request after the listener closed.

| Implementation | What happened |
| --- | --- |
| **Naive**: `process.exit(0)` immediately | the in-flight request failed with `ECONNRESET`, readiness and new requests got `ECONNREFUSED` at once (a user sees an error for a request the server had accepted) |
| **Graceful, first attempt**: flip readiness, wait 200 ms, `server.close()`, `server.closeIdleConnections()` once | readiness answered `503 {"status":"draining"}` during the drain, the in-flight request **completed with 200**, new requests were refused, **but the process hung until my 5-second force timer fired (`exit code 1`)** |
| **Graceful, fixed** | exit code **0** at 691 ms, right after the in-flight request finished |

Why the first attempt hung: `server.close()` only calls its callback when **all connections are gone**. The client used HTTP keep-alive. At the moment I called `closeIdleConnections()` the connection was *busy* (the slow request), so it was not closed; when the response finished the connection became idle and stayed open until the keep-alive timeout, and nothing closed it. The fixes, both used in the final version:

- middleware that adds **`Connection: close`** to every response once shutdown has begun (the readiness reply during the drain showed `connection=close`), and
- a short **sweep** (`setInterval(() => server.closeIdleConnections(), 100)`, `unref()`-ed) that closes connections as they become idle.

(Node 18.2+ has `server.closeIdleConnections()` and `closeAllConnections()`; `closeAllConnections()` is the last-resort option at the deadline because it cuts in-flight requests.)

> Verify: that `server.close()` also closes idle keep-alive connections on your Node version (measured behaviour on 22.20 with an idle connection: the close callback arrived after 30 ms in Day 73's check), and the exact semantics of `closeIdleConnections()` for connections that are idle *after* the call.

### Order of things in a real service

```text
SIGTERM
  1. shuttingDown = true            readiness -> 503, responses get Connection: close
  2. sleep(drainMs)                 e.g. 5–10 s on Kubernetes (preStop hook or here), 0.2 s in a demo
  3. server.close() + sweep idle    wait for in-flight requests (bounded by the deadline)
  4. stop consumers                 BullMQ worker.close() (finishes the current job), scheduler
  5. close pools                    await prisma.$disconnect(); await redis.quit()
  6. flush the logger (if async)    pino.destination flush
  7. process.exit(0)                or exit(1) from the deadline timer
```

On Kubernetes the pod's `terminationGracePeriodSeconds` (30 s default) must exceed `drainMs + request deadline + cleanup`; many setups use a `preStop` sleep for the drain instead of sleeping in the app. In Docker, `docker stop` sends `SIGTERM` then `SIGKILL` after 10 s; **the process must be PID 1 or run under `--init`** to receive the signal at all (Day 90).

### Testing shutdown without signals

Signals are awkward in tests (and on Windows). Structure the code so the **shutdown routine is a function** that takes its dependencies: `createShutdown({ server, closers: [...], drainMs, deadlineMs, exit })`. The signal handler only calls it. Tests call the function directly with a fake `exit` and a real server and assert the sequence (readiness flips first, in-flight completes, closers run in order, exit code). A separate end-to-end test can spawn the real process and send `SIGTERM` on Linux CI.

## Code (20 min)

### Health routes and the readiness check

```ts
// src/lib/health.ts
import { setTimeout as sleep } from 'node:timers/promises';

export interface Check { critical: boolean; run: () => Promise<unknown> }
export interface HealthResult { ok: boolean; status: 'ready' | 'degraded' | 'unready'; checks: Record<string, { ok: boolean; critical: boolean; ms: number; error?: string }> }

const withTimeout = <T>(p: Promise<T>, ms: number, name: string): Promise<T> =>
  Promise.race([p, sleep(ms).then(() => { throw new Error(`${name} timed out after ${ms} ms`); })]);

export function createReadiness(checks: Record<string, Check>, { ttlMs = 2000, timeoutMs = 300 } = {}) {
  let cached: HealthResult | undefined; let at = 0; let inflight: Promise<HealthResult> | undefined;
  return async (): Promise<HealthResult> => {
    if (cached && Date.now() - at < ttlMs) return cached;
    inflight ??= (async () => {
      const entries = await Promise.all(Object.entries(checks).map(async ([name, c]) => {
        const t0 = performance.now();
        try { await withTimeout(c.run(), timeoutMs, name); return [name, { ok: true, critical: c.critical, ms: Math.round(performance.now() - t0) }] as const; }
        catch (e) { return [name, { ok: false, critical: c.critical, ms: Math.round(performance.now() - t0), error: (e as Error).message }] as const; }
      }));
      const criticalDown = entries.some(([, r]) => !r.ok && r.critical), anyDown = entries.some(([, r]) => !r.ok);
      cached = { ok: !criticalDown, status: criticalDown ? 'unready' : anyDown ? 'degraded' : 'ready', checks: Object.fromEntries(entries) };
      at = Date.now(); inflight = undefined; return cached;
    })();
    return inflight;
  };
}
```

```ts
// src/routes/health.ts  (outside /v1, not authenticated, not logged)
export function healthRouter(readiness: () => Promise<HealthResult>, state: { shuttingDown: boolean }): Router {
  const r = Router();
  r.get('/health/live', (_req, res) => { res.json({ status: 'ok' }); });                     // no dependencies, ever
  r.get('/health/ready', async (_req, res) => {
    if (state.shuttingDown) return void res.status(503).json({ status: 'draining' });
    const result = await readiness();
    res.status(result.ok ? 200 : 503).json(result);
  });
  return r;
}
```

```ts
// wiring (composition root)
const readiness = createReadiness({
  postgres: { critical: true, run: () => prisma.$queryRaw`SELECT 1` },
  redis: { critical: false, run: () => redis.ping() },          // optional: the cache degrades to the database
});
```

The health router is mounted **before** authentication, the request logger's `autoLogging.ignore` skips it (Day 78), and `X-Request-Id` handling still applies.

### The shutdown routine

```ts
// src/lib/shutdown.ts
import type { Server } from 'node:http';
import { setTimeout as sleep } from 'node:timers/promises';
import { logger } from './logger.js';

export interface ShutdownOptions {
  server: Server;
  state: { shuttingDown: boolean };
  closers: { name: string; close: () => Promise<unknown> }[];       // in order: consumers, then pools
  drainMs: number;
  deadlineMs: number;
  exit?: (code: number) => void;
}

export function createShutdown({ server, state, closers, drainMs, deadlineMs, exit = (c) => process.exit(c) }: ShutdownOptions) {
  let started = false;
  return async function shutdown(reason: string): Promise<void> {
    if (started) return;
    started = true; state.shuttingDown = true;
    logger.info({ reason, drainMs, deadlineMs }, 'shutdown started');
    const deadline = setTimeout(() => { logger.error('shutdown deadline exceeded, forcing exit'); server.closeAllConnections(); exit(1); }, deadlineMs);
    deadline.unref();
    try {
      await sleep(drainMs);                                             // the load balancer notices the failing readiness
      await new Promise<void>((resolve) => {
        server.close(() => resolve());                                  // refuses new connections, resolves when none remain
        const sweep = setInterval(() => server.closeIdleConnections(), 100); sweep.unref();
      });
      for (const c of closers) { await c.close(); logger.info({ resource: c.name }, 'closed'); }
      clearTimeout(deadline); logger.info('shutdown complete'); exit(0);
    } catch (err) { logger.error({ err }, 'shutdown failed'); exit(1); }
  };
}

// middleware: after shutdown starts, answer with Connection: close
export const connectionClose = (state: { shuttingDown: boolean }): RequestHandler => (_req, res, next) => { if (state.shuttingDown) res.setHeader('Connection', 'close'); next(); };
```

```ts
// src/server.ts
const state = { shuttingDown: false };
app.use(connectionClose(state));
const server = app.listen(config.port);
const shutdown = createShutdown({ server, state, drainMs: config.SHUTDOWN_DRAIN_MS, deadlineMs: config.SHUTDOWN_DEADLINE_MS,
  closers: [{ name: 'worker', close: () => worker?.close() ?? Promise.resolve() }, { name: 'prisma', close: () => prisma.$disconnect() }, { name: 'redis', close: () => redis.quit() }] });
for (const sig of ['SIGTERM', 'SIGINT'] as const) process.on(sig, () => void shutdown(sig));
process.on('unhandledRejection', (err) => { logger.fatal({ err }, 'unhandled rejection'); void shutdown('unhandledRejection'); });
```

(Treat an unhandled rejection or uncaught exception as a programmer error: log it, start shutdown and exit non-zero; do not keep serving in an unknown state. Day 13.)

### A test of the sequence

```ts
it('flips readiness first, finishes in-flight work, closes resources in order and exits 0', async () => {
  const order: string[] = []; const state = { shuttingDown: false }; const exit = vi.fn();
  const { server, port } = await startTestServer(state);                       // has a /slow endpoint that takes 300 ms
  const shutdown = createShutdown({ server, state, drainMs: 50, deadlineMs: 2000, exit,
    closers: [{ name: 'a', close: async () => { order.push('a'); } }, { name: 'b', close: async () => { order.push('b'); } }] });
  const slow = fetch(`http://127.0.0.1:${port}/slow`);
  await sleep(50); void shutdown('test');
  await sleep(10); expect((await fetch(`http://127.0.0.1:${port}/health/ready`)).status).toBe(503);      // during the drain
  expect((await slow).status).toBe(200);                                       // in-flight finished
  await vi.waitFor(() => expect(exit).toHaveBeenCalledWith(0));
  expect(order).toEqual(['a', 'b']);
  await expect(fetch(`http://127.0.0.1:${port}/health/live`)).rejects.toThrow();                         // listener closed
});
```

## Build (20 min)

**Goal:** Stockroom exposes liveness/readiness endpoints and shuts down without cutting a single request.

**Steps**

1. Add `SHUTDOWN_DRAIN_MS` (default 5000; 100 in tests) and `SHUTDOWN_DEADLINE_MS` (default 25000) to the validated config. Implement `src/lib/health.ts`, the health router (outside `/v1`, unauthenticated, excluded from access logs) and wire Postgres (critical) and Redis (optional).
2. Test the readiness check with fakes: healthy, optional down (`degraded`, still `200`), critical down (`503`), a hanging dependency (times out at the limit), and the single-flight property (1,000 concurrent probes make one dependency call).
3. Implement `createShutdown` and `connectionClose`. Replace the existing `shutdown` function in `src/server.ts` with the routine; include the pool and Redis closers, and the worker/consumer when it exists (Day 85).
4. Write the sequence test above and a **hang test**: a client holding a keep-alive connection; assert shutdown completes (exit 0) within a bound. Then remove `connectionClose` and the sweep and show the test reaching the deadline (exit 1): this is the bug of today's first attempt.
5. Write a "forced deadline" test: a handler that never finishes; assert exit code 1 after `deadlineMs`.
6. Real signals (Linux/macOS/WSL or CI): write `scripts/shutdown-check.sh` that starts the server, begins a 3-second request (`/v1/test/slow`, test-only), sends `SIGTERM` after 500 ms, and asserts: the slow request returns `200`, `/health/ready` returned `503` during the drain, a new connection after the drain is refused, the exit code is `0`, and the log shows `shutdown started` then `closed` lines in order. On Windows use WSL or CI for this step.
7. Make Docker aware: add a `healthcheck` to the compose file for the API (`wget -qO- localhost:3000/health/live || exit 1`, interval 10 s) and `stop_grace_period: 30s`; confirm `docker compose stop` ends the process with exit code 0 (`docker compose ps -a`).
8. Handle `unhandledRejection` and `uncaughtException` by logging at `fatal` and starting shutdown with exit code 1 (decide: for `uncaughtException` the state is unknown, so do not drain for long).
9. Write `docs/operations.md`: what each probe checks and why, the shutdown sequence with the timings (drain, deadline, grace period) and the rule `drain + longest request + cleanup < grace period`.
10. Experiment: set the probe in your head to fail on a database outage in **liveness**; write three sentences in `notes/day-080.md` describing the restart storm and why readiness is the correct place.

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/health/live          # 200
curl -s localhost:3000/health/ready | jq -c '{status, checks: (.checks | keys)}'    # {"status":"ready","checks":["postgres","redis"]}
docker compose stop redis; sleep 3; curl -s localhost:3000/health/ready | jq -r .status    # degraded (still 200)
npm test                                                                      # shutdown sequence, hang and deadline tests pass
bash scripts/shutdown-check.sh                                                # prints PASS: in-flight ok, readiness 503 during drain, exit 0 (needs a POSIX shell)
```

<details>
<summary>Solution notes</summary>

- **Why the drain delay.** Between "readiness fails" and "the load balancer stops sending traffic" lie one or more probe intervals; closing the listener immediately turns those last requests into connection errors. A 5–10 s drain is typical on Kubernetes (often as a `preStop` sleep, which also delays the `SIGTERM`).
- **`server.close()` semantics.** It stops accepting new connections and calls back when existing connections end; keep-alive connections are what delay it. `Connection: close` plus the sweep ends them as soon as they are idle; `closeAllConnections()` at the deadline ends the rest.
- **Order of closers.** Consumers first (stop taking jobs, finish the current one), then HTTP-dependent things, then the database pool, so nothing uses a closed pool; log each step with its name for diagnosis.
- **Readiness while starting.** Return `503` until migrations ran, the pools connected and warm-up finished; then the first traffic finds a ready instance. Use a startup probe for slow starts instead of a long liveness delay.
- **Liveness must not fail under load.** Make it trivial; if event-loop lag matters (Day 93), expose it as a metric, not as a restart trigger, unless the loop is truly stuck.
- **Windows.** `SIGTERM` is not delivered to Node handlers; use `SIGINT` (Ctrl+C), IPC messages in tests, or WSL. Containers run Linux, so the production path is the POSIX one.
- **Crash-only thinking.** Graceful shutdown handles *planned* stops. Unplanned crashes still happen, so requests must be safe to retry (idempotency keys, Day 34) and jobs must be at-least-once (Day 86).
- **Probe endpoints and auth.** They are unauthenticated by design, so reveal nothing sensitive: no versions, no hostnames, no connection strings. Return details only to an internal network or behind a token if needed.

</details>

## Pitfalls

- **Dependency checks in the liveness probe**, causing restart storms during an outage.
- **A readiness check that is slow, uncached or unbounded**: a probe storm or a hung dependency takes the service down.
- **Failing readiness for optional dependencies**, turning a degradation into an outage.
- **No `SIGTERM` handler**: every deploy cuts requests; or a handler that calls `process.exit` immediately.
- **Not flipping readiness first**, or no drain delay, so the load balancer keeps sending traffic to a closing instance.
- **`server.close()` that never returns** because keep-alive connections stay open (no `Connection: close`, no idle sweep).
- **Closing the database pool before the server**, so in-flight requests fail.
- **No hard deadline**, so a stuck request makes the platform `SIGKILL` the process (no cleanup, lost jobs).
- **A grace period shorter than drain plus request time**, making graceful shutdown pointless.
- **Treating `uncaughtException` as recoverable** and continuing to serve.
- **Health endpoints behind authentication or rate limiting**, or logged on every probe.
- **Process not PID 1 / no init in the container**, so the signal never arrives (Day 90).
- **Testing shutdown only by hand**; the sequence deserves an automated test.

## Interview corner

**1. [J] What is the difference between liveness and readiness probes?**
Liveness asks whether the process is alive and should be restarted if not; readiness asks whether it can serve traffic right now, and failing it removes the instance from load balancing without restarting. Liveness should be trivial; readiness checks dependencies.
*Follow-up: what goes wrong if liveness checks the database?* A database outage restarts every instance repeatedly (restart storm).

**2. [M] What is graceful shutdown and how do you implement it in Node?**
On `SIGTERM`: stop being ready, wait for the load balancer to react, stop accepting connections with `server.close()`, finish in-flight requests, close consumers and pools, then exit with code 0, with a deadline for forced exit. Handle `SIGINT` too, and make the routine idempotent.
*Follow-up: why a drain delay?* The load balancer needs one or more probe intervals to stop routing to the instance.

**3. [M] `server.close()` never calls its callback. Why?**
Open keep-alive connections: it waits for all connections to end. Add `Connection: close` to responses during shutdown, close idle connections (`closeIdleConnections()`, repeatedly or on `Connection: close`), and use `closeAllConnections()` only at the deadline.
*Follow-up: what does `closeAllConnections()` do to in-flight requests?* Cuts them, so it is the last resort.

**4. [M] In what order do you close resources and why?**
HTTP server (no new work), job consumers (finish current jobs), then database and cache connections, then flush logs: so no running work uses a closed resource.
*Follow-up: where does the Kubernetes `preStop` hook fit?* It runs before `SIGTERM`; a sleep there is a simple drain delay.

**5. [M] How do you make a readiness endpoint safe under load?**
Cheap checks with timeouts, run in parallel, cached for a couple of seconds and single-flighted so many probes cause one check; critical versus optional dependencies; binary status code with details in the body.
*Follow-up: why a timeout per check?* A hung dependency would otherwise hang the probe and, with it, the instance.

**6. [M] How do you test graceful shutdown?**
Make shutdown a function with injected dependencies and a fake `exit`; start a real server, send a slow request, trigger shutdown, assert readiness `503`, the in-flight request completing, the closers' order and exit code; add hang and deadline tests; run one signal-level test on Linux CI.
*Follow-up: why not just send SIGTERM in the test?* Awkward on Windows, and hard to assert on timing and exit codes without a harness.

**7. [S] Zero-downtime deploys keep dropping a few requests. How do you investigate?**
Check the sequence: does the pod get `SIGTERM`, does readiness fail before the listener closes, is there a drain delay larger than the probe interval, do keep-alive connections delay close, is the grace period long enough, do clients retry idempotently, does the proxy's idle timeout exceed the server's `keepAliveTimeout`, are new pods ready before old ones are stopped (readiness, `maxUnavailable`)? Reproduce with a load test during a rolling restart, count errors by type (`ECONNRESET` vs `502`/`503`), and fix the identified step.
*Follow-up: what errors tell you which step is wrong?* `ECONNRESET` mid-request suggests cut-off requests; `502` at the proxy suggests keep-alive races or traffic to a closed listener.

## In a real codebase

This repository has the skeleton of a shutdown and nothing else of today's list. [src/server.ts](../../../../src/server.ts) registers `SIGINT` and `SIGTERM` handlers that stop the cache warm-up timer, call `server.close(callback)` and exit `0` (or `1` on error), which is the right first step and already avoids the naive `process.exit` of the first experiment. What it lacks, compared with today: no readiness flip or drain delay (traffic keeps arriving until the listener closes), no `Connection: close` or idle-connection sweep (so `server.close()` can wait on keep-alive connections, up to the keep-alive timeout, as measured above), no hard deadline (the platform's `SIGKILL` is the only backstop), and no closing of the Prisma client or other resources: a search of `src/` finds no `$disconnect()` call. For a service whose heavy work is background sync in a separate worker, the in-flight HTTP requests are short, so the effect is mostly sporadic errors at deploy time rather than data loss.

There are also no health endpoints: a search of `src/` finds no route named `health` (the only operations endpoints are `/api/admin` and `/api/diagnostics`, both behind other mechanisms), and [docker-compose.yaml](../../../../docker-compose.yaml) defines no `healthcheck` for the backend or the worker; the containers run with `init: true`, which solves the PID 1 signal-forwarding issue (Day 90). The deployment script (`docker compose pull && docker compose up -d`, [azure-pipelines.yml](../../../../azure-pipelines.yml)) therefore replaces containers with no readiness gate, so a new container that is still running migrations (the entrypoint runs `prisma migrate deploy` before the server starts) is considered started as soon as it launches. A `/health/ready` that returns `503` until the cache warm-up and the migration are done, plus a compose `healthcheck`, is the smallest change that gives the deploy a way to know when the new instance can serve. The Temporal worker ([src/temporal/worker.ts](../../../../src/temporal/worker.ts)) is a different shutdown story (the Temporal SDK drains activities on shutdown signals itself); confirm its behaviour in the SDK documentation before relying on it.

## Further reading

- Kubernetes documentation, "Liveness, Readiness and Startup Probes": https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- Kubernetes documentation, "Pod Lifecycle: termination of Pods": https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination
- Node.js documentation, `server.close()`, `closeIdleConnections()` and `closeAllConnections()`: https://nodejs.org/api/http.html#servercloseidleconnections
- Node.js documentation, signal events and Windows notes: https://nodejs.org/api/process.html#signal-events
- Docker documentation, `docker stop` and signals: https://docs.docker.com/reference/cli/docker/container/stop/
- Google SRE, "Handling overload" and "Addressing cascading failures" (the restart-storm family): https://sre.google/sre-book/addressing-cascading-failures/

Next: [Day 81: metrics with prom-client](day-081-metrics.md)
