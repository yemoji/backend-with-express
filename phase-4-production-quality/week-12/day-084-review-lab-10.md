# Day 84: Review and Lab 10 (Week 12)

**Day 84 · Phase 4: Production quality · Week 12 · Level: Mid → Senior**

Today you consolidate Days 78–83 and finish **Lab 10**: Stockroom writes structured logs with a request id and redaction, exposes liveness and readiness, serves low-cardinality metrics on a private port, exports traces, has explicit validated server timeouts, and shuts down without cutting a request. The checker below talks to the running service and audits it from the outside: it fires requests, reads the logs for secrets, counts metric series, starts and stops the server itself.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–50 | Lab 10: run the checker, fix what fails, do the manual dependency checks |
| 50–55 | Write down the one signal you would look at first for each kind of incident |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- show a Stockroom you can **operate**: from a request id you reach its logs, from a slow route you reach its metrics and a trace, from a deploy you know the shutdown lost nothing;
- explain what each of logs, metrics and traces is for, and which one you open first for a given symptom;
- show that secrets never reach logs, labels never contain raw URLs and the server's idle timeout exceeds the balancer's.

## Explain these out loud (60–90 seconds each)

1. Structured logging: levels, the `err` key, child loggers, redaction and its limits, why one line per event (Day 78).
2. Request context with `AsyncLocalStorage`: what propagates, what does not, and how a request id travels into outgoing calls and jobs (Day 79).
3. Liveness versus readiness versus startup, and the graceful shutdown sequence with its ordering and deadline (Day 80).
4. RED and USE, the four metric types, histogram buckets and why p99 is an estimate, and the cardinality rule (Day 81).
5. Traces: spans, context propagation and `traceparent`, why the SDK must load first, sampling and what leaks (Day 82).
6. The keep-alive race behind a load balancer and the order of timeouts (Day 83).
7. A slow-request investigation using all three signals, in order.

## Quiz (15 questions)

**1. [J]** Name the three signals of observability and one question each answers best.

<details><summary>Answer</summary>

Logs: "what happened in this one request?" (detail). Metrics: "is the service healthy now, and since when is it worse?" (cheap, aggregated, alertable). Traces: "where did the time go across components for this request?".

</details>

**2. [J]** Why log JSON instead of text lines, and why should errors be logged under the `err` key?

<details><summary>Answer</summary>

JSON lines can be filtered and aggregated by field without regex parsing. pino's `err` serializer turns an `Error` into type, message and stack; under another key the object serializes to `{}` and the message and stack are lost.

</details>

**3. [J]** What is the difference between liveness and readiness?

<details><summary>Answer</summary>

Liveness: is the process stuck beyond repair (failure restarts it). Readiness: can it serve traffic now (failure removes it from load balancing, no restart). Dependency checks belong in readiness.

</details>

**4. [M]** Why is a database check in the liveness probe dangerous?

<details><summary>Answer</summary>

A database outage fails every instance's liveness, the platform restarts them all repeatedly (restart storm, cold caches, reconnect floods) and recovery is slower. The outage should make instances unready and leave them alive.

</details>

**5. [M]** Describe a graceful shutdown for the Stockroom API in order.

<details><summary>Answer</summary>

On `SIGTERM`: flip readiness to 503, wait a drain period so the balancer stops sending traffic, stop accepting connections (`server.close()`), add `Connection: close` and sweep idle keep-alive connections, wait for in-flight requests, close consumers and then the pools, flush logs, exit 0; a hard deadline forces exit 1. The grace period must exceed drain plus the longest request plus cleanup.

</details>

**6. [M]** What does `AsyncLocalStorage` give you that a module-level variable does not, and where can context be lost?

<details><summary>Answer</summary>

Per-request storage that follows the async continuation (awaits, timers, promises) even with many concurrent requests, so a logger can add the request id without passing it around. It is lost in hand-written queues or callbacks run later from another context unless bound (`AsyncResource.bind`), and `enterWith` leaks beyond its intended scope; prefer `run`.

</details>

**7. [M]** Which of these may be a Prometheus label: route pattern, user id, status class, order id, HTTP method, error message?

<details><summary>Answer</summary>

Route pattern, status class and HTTP method (small fixed sets). Not user id, order id or error message (unbounded values multiply the series count). Their detail belongs in logs and traces.

</details>

**8. [M]** An Express middleware observes request duration. Why read `req.route` at `finish` and not before `next()`, and what label does a 404 get?

<details><summary>Answer</summary>

`req.route` is set while the router dispatches, so before `next()` it is always `undefined`. A request that matched no route has no `req.route`; use a constant such as `unmatched`, never the URL (scanners would create unlimited series).

</details>

**9. [M]** How accurate is a p99 computed from histogram buckets, and what two mistakes ruin it?

<details><summary>Answer</summary>

It is a linear interpolation inside the bucket that contains the rank, so the error is bounded by the bucket width (my measurement: three coarse buckets said p95 0.80 s when it was 0.22 s). Mistakes: bucket edges not placed around the SLO and the timeout, and a top finite bucket below real latencies, which pins the estimate to the top edge.

</details>

**10. [M]** Why can you add histograms from several instances but not average their p99s?

<details><summary>Answer</summary>

Bucket counts are counters and add exactly; the percentile of the merged data is computed from the summed buckets. A percentile is not a linear quantity, so the average of per-instance p99s is not the p99 of all the requests.

</details>

**11. [M]** In Node ESM, you start the OpenTelemetry SDK and spans appear, but they are all named `GET`. What is wrong?

<details><summary>Answer</summary>

The Express instrumentation was not applied: in ESM, patching needs the loader hook (`module.register` of `@opentelemetry/instrumentation/hook.mjs`, loaded with `--import`) before the application modules, so the route pattern and Express spans are missing. The HTTP instrumentation alone does not set `http.route`.

</details>

**12. [M]** Your traces stop at every `fetch` call. Why?

<details><summary>Answer</summary>

`fetch` is built on undici, which the `http` instrumentation does not patch. Without the undici instrumentation no client span is created and no `traceparent` header is sent, so the downstream service starts a new trace.

</details>

**13. [M]** Name two kinds of sensitive data that tracing exports by default and how to stop it.

<details><summary>Answer</summary>

Query strings (`url.query`, `url.full`: tokens, emails) and resource attributes about the host and process (host name, user, command line). Scrub attributes in a processor placed before the exporter or in the Collector, restrict resource detectors and review real spans before sending them to a third party.

</details>

**14. [S]** Users get sporadic `502`s from the load balancer at low traffic; the application logs show nothing. Diagnose and fix.

<details><summary>Answer</summary>

Likely the keep-alive race: Node's idle timeout (5 s plus buffer) is shorter than the balancer's (60 s), so the balancer reuses connections the server is closing and the request meets a reset. The application never saw the request. Confirm: failures cluster at a fixed idle interval, the proxy logs "upstream prematurely closed connection", the `Keep-Alive` header says `timeout=5`. Fix: `server.keepAliveTimeout` above the balancer's idle timeout (65 s against 60 s), validated at start-up; retries only mask idempotent requests.

</details>

**15. [S]** p99 doubled after a deploy; errors did not change. Walk through the signals in order.

<details><summary>Answer</summary>

Metrics first: which routes and status classes regressed (histogram by route), compare buckets before and after, check saturation (pool `waiting`, event-loop lag, GC, CPU) and whether the bucket layout distorts the estimate. Then traces of slow requests on that route: longest span, gaps in the service itself, repeated short spans (N+1), retries. Then logs found by the trace id or request id for detail. Check readiness/deploy effects (cold caches, warm-up) and server timeouts. Confirm a fix by the metric.

</details>

## Lab 10: the proof

Reference: [lab/checkpoints.md, W12](../../lab/checkpoints.md#w12--day-84-lab-10-observability-and-graceful-shutdown).

**State.**

- pino with redaction and `reqId` from `AsyncLocalStorage` on every request-scoped line; `X-Request-Id` accepted when well-formed and replaced otherwise; trace ids in the same lines when tracing is on.
- `/health/live` and `/health/ready` (Postgres critical, Redis optional → `degraded`), outside `/v1`, unauthenticated, not logged.
- `/metrics` on `METRICS_PORT` (9464) only; the duration histogram labelled by method, route pattern and status class; default metrics; the business counter and pool gauges.
- OpenTelemetry started with `--import` (ESM hook, undici, HTTP and Express instrumentations), redaction processor, parent-based sampling, Jaeger in compose.
- `applyTimeouts` with a validated budget; `Keep-Alive` above the balancer's idle timeout.
- `createShutdown`: readiness flip, drain, `Connection: close`, idle sweep, ordered closers, deadline.
- `scripts/lab10-check.mjs` (below) and `experiments/keepalive-502.mjs`.

**`scripts/lab10-check.mjs`**

```js
#!/usr/bin/env node
// scripts/lab10-check.mjs: Lab 10 checker (observability, health, graceful shutdown, timeouts).
//
//   node scripts/lab10-check.mjs --url http://localhost:3000 --metrics http://localhost:9464 --log app.log \
//        [--cmd "node dist/server.js"] [--ipc] [--jaeger http://localhost:16686] [--lb-idle 60]
//
// --url      the API (public port)
// --metrics  the metrics port (Day 81). The public port must NOT serve /metrics.
// --log      the file the API writes its JSON logs to (start it with `... > app.log` or a pino file destination).
// --cmd      a command (no shell) the checker starts itself for the shutdown test, with PORT and METRICS_PORT set.
//            POSIX: SIGTERM is sent. Windows: the test is skipped unless --ipc is given and the server handles
//            `process.on('message', (m) => m === 'SIGTERM' && shutdown())` (Windows never delivers SIGTERM to handlers).
// --jaeger   optional: checks that the service has traces (skipped when absent or unreachable).
// --lb-idle  the load balancer's idle timeout in seconds (default 60); the server's keep-alive must be longer.
// Dependency outage checks (stop Postgres, stop Redis) need Docker or your own hook: see the MANUAL lines.
// Exit code 0 only when nothing failed (skips are reported, not hidden).
import { spawn } from 'node:child_process';
import { randomBytes } from 'node:crypto';
import fs from 'node:fs';
import { setTimeout as sleep } from 'node:timers/promises';

const args = Object.fromEntries(process.argv.slice(2).reduce((acc, a, i, all) => (a.startsWith('--') ? [...acc, [a.slice(2), all[i + 1]?.startsWith('--') || all[i + 1] === undefined ? 'true' : all[i + 1]]] : acc), []));
const API = (args.url ?? 'http://localhost:3000').replace(/\/$/, '');
const METRICS = (args.metrics ?? 'http://localhost:9464').replace(/\/$/, '');
const LOG_FILE = args.log;
const LB_IDLE = Number(args['lb-idle'] ?? 60);

let passed = 0, failed = 0, skipped = 0;
const ok = (name) => { passed++; console.log(`  PASS  ${name}`); };
const bad = (name, why) => { failed++; console.log(`  FAIL  ${name}\n        ${why}`); };
const skip = (name, why) => { skipped++; console.log(`  SKIP  ${name}: ${why}`); };
const check = (name, cond, why) => (cond ? ok(name) : bad(name, why));
const manual = (msg) => console.log(`  MANUAL ${msg}`);
const get = async (url, init) => { try { return await fetch(url, init); } catch (e) { return { status: 0, error: e, headers: new Headers(), text: async () => '' }; } };
const section = (t) => console.log(`\n${t}`);

// 1. health -------------------------------------------------------------------------------------------------
section('1. Health');
{
  const live = await get(`${API}/health/live`);
  check('liveness answers 200', live.status === 200, `GET /health/live returned ${live.status}`);
  const ready = await get(`${API}/health/ready`);
  const body = await ready.json().catch(() => null);
  check('readiness answers 200 when dependencies are up', ready.status === 200, `GET /health/ready returned ${ready.status}`);
  check('readiness body names its checks', body && typeof body.status === 'string' && body.checks && typeof body.checks === 'object', 'expected JSON like {"status":"ready","checks":{...}}');
  manual('docker compose stop postgres -> /health/ready must be 503 and /health/live must stay 200');
  manual('docker compose start postgres; docker compose stop redis -> /health/ready is 200 with status "degraded"');
}

// 2. metrics ------------------------------------------------------------------------------------------------
section('2. Metrics');
const seriesOf = (text, name) => text.split('\n').filter((l) => l.startsWith(`${name}{`) || l.startsWith(`${name} `));
{
  const pub = await get(`${API}/metrics`);
  check('/metrics is not served on the public port', pub.status === 404 || pub.status === 401 || pub.status === 403, `GET ${API}/metrics returned ${pub.status}`);
  const m = await get(`${METRICS}/metrics`);
  const text = m.status === 200 ? await m.text() : '';
  check('/metrics answers on the metrics port', m.status === 200, `GET ${METRICS}/metrics returned ${m.status}`);
  check('content type is the Prometheus text format', /^text\/plain/.test(m.headers.get('content-type') ?? ''), `content-type was ${m.headers.get('content-type')}`);
  check('has the duration histogram with buckets', /http_request_duration_seconds_bucket\{/.test(text), 'no http_request_duration_seconds_bucket series');
  check('has process / event-loop default metrics', /nodejs_eventloop_lag_p99_seconds|nodejs_eventloop_lag_seconds/.test(text) && /process_cpu/.test(text), 'collectDefaultMetrics() is not registered');
  const before = seriesOf(text, 'http_request_duration_seconds_count').length;
  for (let i = 0; i < 40; i++) await get(`${API}/v1/products/${1000 + i}`);                 // 40 distinct ids
  for (let i = 0; i < 40; i++) await get(`${API}/no-such-route-${randomBytes(4).toString('hex')}`); // 40 distinct unknown paths
  const after = await (await get(`${METRICS}/metrics`)).text();
  const added = seriesOf(after, 'http_request_duration_seconds_count').length - before;
  check('80 distinct URLs add at most 4 duration series (route is a pattern)', added <= 4, `${added} new series appeared: the route label contains raw URLs (unbounded cardinality)`);
  const labels = seriesOf(after, 'http_request_duration_seconds_count').map((l) => l.match(/route="([^"]*)"/)?.[1] ?? '');
  check('no route label contains a numeric id or random path', !labels.some((r) => /\/\d{3,}|no-such-route/.test(r)), `bad route labels: ${labels.filter((r) => /\/\d{3,}|no-such-route/.test(r)).slice(0, 3).join(', ')}`);
}

// 3. logs and request ids ----------------------------------------------------------------------------------
section('3. Logs and request ids');
{
  const reqId = `lab10-${randomBytes(4).toString('hex')}`;
  const secretPassword = `PW-${randomBytes(6).toString('hex')}`;
  const secretToken = `TOK-${randomBytes(6).toString('hex')}`;
  const res = await get(`${API}/v1/auth/login`, { method: 'POST', headers: { 'content-type': 'application/json', 'x-request-id': reqId, authorization: `Bearer ${secretToken}` }, body: JSON.stringify({ email: 'lab10@example.com', password: secretPassword }) });
  check('response carries X-Request-Id', !!res.headers.get('x-request-id'), 'no X-Request-Id response header');
  check('a well-formed incoming X-Request-Id is reused', res.headers.get('x-request-id') === reqId, `sent ${reqId}, got ${res.headers.get('x-request-id')}`);
  const evil = await get(`${API}/health/live`, { headers: { 'x-request-id': 'bad id with spaces\tand-more' } });
  check('a malformed incoming X-Request-Id is replaced', evil.headers.get('x-request-id') !== 'bad id with spaces\tand-more' && !!evil.headers.get('x-request-id'), 'the server echoed an unsafe request id');
  if (!LOG_FILE) skip('log file checks', 'pass --log app.log');
  else if (!fs.existsSync(LOG_FILE)) bad('log file exists', `${LOG_FILE} not found`);
  else {
    await sleep(300);
    const lines = fs.readFileSync(LOG_FILE, 'utf8').split('\n').filter(Boolean);
    const parsed = lines.map((l) => { try { return JSON.parse(l); } catch { return null; } });
    check('every log line is JSON', parsed.every(Boolean), `${parsed.filter((p) => !p).length} lines are not JSON`);
    const mine = lines.filter((l) => l.includes(`"${reqId}"`));
    check('lines of the request carry its id as reqId', mine.length > 0 && mine.every((l) => JSON.parse(l).reqId === reqId), 'no log line has reqId equal to the id that was sent');
    check('the test password never appears in the log file', !lines.some((l) => l.includes(secretPassword)), 'the password was logged (add it to redact paths)');
    check('the bearer token never appears in the log file', !lines.some((l) => l.includes(secretToken)), 'the Authorization token was logged (redact req.headers.authorization)');
  }
}

// 4. server timeouts behind a load balancer ------------------------------------------------------------------
section('4. Keep-alive and timeouts');
{
  const r = await get(`${API}/health/live`);
  const ka = r.headers.get('keep-alive') ?? '';
  const n = Number(ka.match(/timeout=(\d+)/)?.[1]);
  check('the server advertises a Keep-Alive timeout', Number.isFinite(n), `no "Keep-Alive: timeout=N" header (got "${ka}")`);
  check(`keep-alive timeout is longer than the load balancer's idle timeout (${LB_IDLE}s)`, Number.isFinite(n) && n > LB_IDLE, `advertised ${n}s; set server.keepAliveTimeout above ${LB_IDLE * 1000} ms or the proxy will see sporadic 502s`);
  manual('nginx or ALB in front: run experiments/keepalive-502.mjs (or the nginx compose file) and confirm 0 failures at the boundary');
}

// 5. graceful shutdown ---------------------------------------------------------------------------------------
section('5. Graceful shutdown');
if (!args.cmd) skip('shutdown test', 'pass --cmd "node dist/server.js" so the checker can start and stop the server itself');
else if (process.platform === 'win32' && args.ipc !== 'true') skip('shutdown test', 'Windows does not deliver SIGTERM to Node handlers; run it on Linux/macOS/WSL/CI, or pass --ipc for a server that listens for the message "SIGTERM"');
else {
  const port = 3300 + Math.floor(Math.random() * 400), mport = port + 1000;
  const [cmd, ...cmdArgs] = args.cmd.split(' ');
  const child = spawn(cmd, cmdArgs, { env: { ...process.env, PORT: String(port), METRICS_PORT: String(mport), LOG_FILE: '' }, stdio: ['ignore', 'ignore', 'ignore', 'ipc'] });
  let exitCode = null, exitedAt = 0; child.on('exit', (c) => { exitCode = c; exitedAt = Date.now(); });
  let up = false; for (let i = 0; i < 50 && !up; i++) { up = (await get(`http://127.0.0.1:${port}/health/live`)).status === 200; if (!up) await sleep(100); }
  if (!up) bad('the server started for the shutdown test', `nothing answered on port ${port}`);
  else {
    const slow = get(`http://127.0.0.1:${port}/v1/slow`);                 // a request that takes about a second
    await sleep(150);
    const t0 = Date.now();
    if (args.ipc === 'true') child.send('SIGTERM'); else child.kill('SIGTERM');
    let sawDraining = false;
    for (let i = 0; i < 20 && exitCode === null && !sawDraining; i++) { const r = await get(`http://127.0.0.1:${port}/health/ready`); if (r.status === 503) sawDraining = true; await sleep(50); }
    const slowRes = await slow;
    for (let i = 0; i < 100 && exitCode === null; i++) await sleep(100);
    check('readiness flipped to 503 after the signal', sawDraining, 'readiness never returned 503 while shutting down');
    check('the in-flight request finished with 200', slowRes.status === 200, `the slow request ended with ${slowRes.status} (cut off by the shutdown)`);
    check('the process exited with code 0', exitCode === 0, `exit code was ${exitCode}`);
    check('shutdown finished within 8 seconds', exitCode !== null && exitedAt - t0 < 8000, `took ${exitCode === null ? 'more than 10 s' : exitedAt - t0 + ' ms'}`);
    if (exitCode === null) child.kill('SIGKILL');
  }
}

// 6. traces (optional) --------------------------------------------------------------------------------------------
section('6. Traces');
if (!args.jaeger) skip('trace check', 'pass --jaeger http://localhost:16686 (needs Docker and OTEL_ENABLED=true)');
else {
  const svc = await get(`${args.jaeger.replace(/\/$/, '')}/api/services`);
  if (svc.status !== 200) skip('trace check', `Jaeger not reachable (${svc.status})`);
  else {
    const names = (await svc.json()).data ?? [];
    const name = names.find((n) => /stockroom/i.test(n));
    check('Jaeger knows the stockroom service', !!name, `services: ${names.join(', ') || '(none)'}`);
    if (name) {
      await get(`${API}/v1/products`);
      await sleep(3000);
      const t = await (await get(`${args.jaeger.replace(/\/$/, '')}/api/traces?service=${encodeURIComponent(name)}&limit=5`)).json();
      const maxSpans = Math.max(0, ...(t.data ?? []).map((x) => x.spans.length));
      check('a recent trace has at least 2 spans', maxSpans >= 2, `largest trace has ${maxSpans} span(s)`);
    }
  }
}

console.log(`\n${failed === 0 ? 'PASSED' : 'FAILED'}: ${passed} passed, ${failed} failed, ${skipped} skipped`);
process.exit(failed === 0 ? 0 : 1);
```

**Run it** (start the API with its logs going to a file; POSIX shown, on Windows use `--ipc` with a server that handles an IPC `SIGTERM` message, or WSL):

```bash
docker compose up -d postgres redis jaeger
OTEL_ENABLED=true node --import ./dist/register.js --import ./dist/tracing.js dist/server.js > app.log &
node scripts/lab10-check.mjs --url http://localhost:3000 --metrics http://localhost:9464 --log app.log \
     --cmd "node --import ./dist/register.js --import ./dist/tracing.js dist/server.js" --jaeger http://localhost:16686 --lb-idle 60
```

**Manual checks** (the checker prints them as `MANUAL`):

```bash
docker compose stop postgres; curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/health/ready   # 503, and /health/live is still 200
docker compose start postgres; docker compose stop redis; curl -s localhost:3000/health/ready | jq -r .status   # degraded
docker compose start redis
node experiments/keepalive-502.mjs                     # your measurements for notes/day-084.md
git status --short                                     # nothing unexpected committed (no .env, no app.log)
```

Commit: `git add . && git commit -m "day-084: lab 10 complete"`.

> I ran this checker against two stand-in Express servers (Node 22.20, Express 5.3, pino, `prom-client`) that implement the Day 78–83 behaviour. The hardened one printed `23 passed, 0 failed, 1 skipped` (the skip is the Jaeger check), including the shutdown test, which on this Windows machine ran through the `--ipc` hook because `SIGTERM` is not delivered to Node handlers there. The naive one (raw URLs as route labels, `/metrics` on the public port, no redaction, Node's default keep-alive, immediate exit on the signal) printed `13 passed, 10 failed, 1 skipped` with a clear reason for each failure. **Not run:** the checker against a real Stockroom, the Jaeger path, the POSIX `SIGTERM` path, the dependency-outage checks and nginx. Treat a pass against your service as evidence for what it tests, not for everything in Week 12.

## Self-assessment

- [ ] I can explain logs versus metrics versus traces and which I open first for slowness, errors and a single complaint.
- [ ] The Lab 10 checker passes, and I have done the two dependency-outage checks by hand.
- [ ] No test password, token or query-string secret appears in my logs or in my trace attributes (I looked at real spans).
- [ ] My `/metrics` is not on the public port, and 80 distinct URLs add no new series.
- [ ] I can draw the shutdown sequence with its timings and say what each step protects.
- [ ] I reproduced the keep-alive `502` and can explain why raising the server's timeout, not retrying, is the fix.
- [ ] My timeout settings are validated at start-up and documented as one budget.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Day 85: queues with BullMQ](../week-13/day-085-queues-bullmq.md).
