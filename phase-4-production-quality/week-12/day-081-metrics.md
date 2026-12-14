# Day 81: Metrics with prom-client: RED, USE and histograms

**Day 81 · Phase 4: Production quality · Week 12 · Level: Mid**

## Goal

By the end of today you can:

- choose what to measure with the **RED** (Rate, Errors, Duration) method for requests and the **USE** (Utilization, Saturation, Errors) method for resources;
- pick the right metric type (counter, gauge, histogram, summary) and read the text exposition format that `/metrics` returns;
- add an HTTP duration histogram to Express without exploding **label cardinality** (the `route` label is the route *pattern*, never the URL);
- estimate a percentile from histogram buckets by hand, and know how wrong it can be when the buckets are badly chosen;
- expose pool and queue state as gauges that are computed at scrape time, and protect `/metrics`.

## Recall (10 min)

1. (Day 78) Why do the logs of a request carry a request id, and what is the one thing a log line can tell you that a metric cannot?
2. (Day 79) A value is stored in `AsyncLocalStorage` at the start of a request. Name two places where it is still readable and one where it is lost.
3. (Day 80) Why does readiness check dependencies while liveness does not?

<details>
<summary>Answers</summary>

1. The id lets you pull every line of one request out of a stream that interleaves thousands. A log line can describe **one specific event** (this order, this user, this stack trace); a metric only summarizes many events and has lost the individual ones.
2. Still readable after an `await`, inside a `setTimeout` callback, inside `Promise.all` branches (any asynchronous continuation created inside `run`). Lost in a hand-written queue that stores callbacks and runs them later from another context, unless the callback is wrapped with `AsyncResource.bind`.
3. A failed readiness check only removes the instance from load balancing; a failed liveness check restarts it, and a database outage would then restart every instance in a loop.

</details>

## Concept (25 min)

> Run today on Node 22.20 with Express 5.3 and `prom-client` 15.1.3: the exposition output, the error cases, the accuracy of percentile estimates on 200,000 simulated latencies, the cardinality test, the cost of `observe`, the default metrics list, an Express middleware with real requests (matched route, unmatched route, a thrown error, a client abort, an in-flight gauge), pool gauges with `collect`, and a script that computes rate, error ratio and percentiles from two scrapes under load. **Prometheus, Grafana and PromQL were not run** (no server was started); the queries shown are written from the documentation, and the script above reproduces what `rate()` and `histogram_quantile()` compute.

> Verify: the PromQL queries, the `sample_limit` guardrail and the scrape configuration come from the Prometheus documentation and were not run against a Prometheus server; check the exact function behaviour (`rate` extrapolation, `histogram_quantile` on classic histograms versus native histograms) in the version you deploy.

### Logs, metrics, traces: what each is for

| Signal | One record is | Good for | Weak at |
| --- | --- | --- | --- |
| **Logs** (Day 78) | one event, with all its detail | "what happened to *this* request?" | counting, trends (expensive to aggregate) |
| **Metrics** (today) | one number per series, sampled over time | "is it healthy *right now*, and since when is it worse?"; alerts; capacity | any single request, any high-cardinality detail |
| **Traces** (Day 82) | one request's path across components | "where did the time go *in this request*?" | long-term trends |

A metric is **cheap and constant-size**: ten million requests cost the same memory as ten, because they are folded into counters and buckets. That is why alerts and dashboards run on metrics, and why you can never get a single request back out of them.

### What to measure: RED and USE

**RED** is for anything that serves requests (your API, a queue consumer):

- **Rate**: requests per second;
- **Errors**: how many of them fail (server-side failures, `5xx`; a `4xx` is usually the caller's mistake and does not count, unless it is a spike of `401`/`429` you care about);
- **Duration**: how long they take, as a **distribution** (p50, p95, p99), never only an average.

**USE** is for resources (CPU, memory, the database pool, a queue):

- **Utilization**: how much of the capacity is used (busy connections ÷ pool size);
- **Saturation**: how much work is **waiting** because the resource is full (pool `waiting`, queue depth, event-loop lag). Saturation is the early warning: utilization at 100% is fine if nothing waits, and it is a problem the moment something does;
- **Errors**: the resource's own errors (connection failures, timeouts).

The two methods together cover the usual incident: RED tells you users are affected, USE tells you which resource is the cause.

Add a few **business counters** that RED cannot see (`orders_created_total`, `payments_failed_total`): a service can return `200` for everything and still sell nothing.

### The four metric types

| Type | Behaviour | Example | Rule |
| --- | --- | --- | --- |
| **Counter** | only goes up (resets to 0 on restart) | `orders_created_total` | always read as a **rate** over a window, never the raw value |
| **Gauge** | goes up and down | `http_requests_in_flight`, pool `waiting` | read the value now, or its max/min over a window |
| **Histogram** | counts observations into fixed **buckets** (plus `_sum`, `_count`) | request duration | percentiles are **estimated** from buckets at query time and can be **aggregated across instances** |
| **Summary** | computes percentiles **inside the process** | rarely | percentiles of different instances cannot be averaged or merged; prefer a histogram |

Naming conventions (Prometheus): `snake_case`, a unit suffix in base units (`_seconds`, `_bytes`), `_total` on counters, no label values in the name. Measured error cases in `prom-client`: `counter.inc(-1)` throws `It is not possible to decrease a counter`; an unknown label throws `Added label "nope" is not included in initial labelset`; registering the same name twice throws `A metric with the name … has already been registered`; an invalid name (`bad-name`) throws.

### What `/metrics` returns (measured)

```text
# HELP orders_created_total Orders created
# TYPE orders_created_total counter
orders_created_total{channel="web"} 3
orders_created_total{channel="app"} 1

# HELP queue_depth Jobs waiting
# TYPE queue_depth gauge
queue_depth 5

# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{le="0.005",method="GET",route="/v1/products",status_class="2xx"} 1
http_request_duration_seconds_bucket{le="0.025",method="GET",route="/v1/products",status_class="2xx"} 3
http_request_duration_seconds_bucket{le="0.1",method="GET",route="/v1/products",status_class="2xx"} 4
http_request_duration_seconds_bucket{le="1",method="GET",route="/v1/products",status_class="2xx"} 6
http_request_duration_seconds_bucket{le="+Inf",method="GET",route="/v1/products",status_class="2xx"} 6
http_request_duration_seconds_sum{method="GET",route="/v1/products",status_class="2xx"} 1.313
http_request_duration_seconds_count{method="GET",route="/v1/products",status_class="2xx"} 6
```

Read the histogram: buckets are **cumulative** (`le="0.1"` counts every observation ≤ 0.1 s, including the faster ones), `+Inf` equals `_count`, and `_sum` allows the average (`sum/count`). The content type of this text is `text/plain; version=0.0.4; charset=utf-8`; use `registry.contentType` rather than typing it.

Prometheus **pulls**: it calls `GET /metrics` on every instance every 10–60 s and stores the samples. The service does not push, does not know who scrapes it, and costs nothing when nobody does (apart from the in-memory counters).

### From buckets to a percentile

A histogram stores no individual values, only "how many fell in each range". `histogram_quantile(0.99, …)` finds the bucket containing the 99th-percentile rank and **interpolates linearly** inside it. Two consequences:

1. **The error is bounded by the bucket width.** I generated 200,000 lognormal latencies (true median 50 ms) and estimated percentiles from three bucket layouts:

   ```text
   q      true     3 buckets (0.1,1,10)   11 default buckets   35 buckets (×1.25 steps)
   p50    0.0500   0.0641                 0.0500               0.0503
   p95    0.2187   0.7971                 0.2392               0.2194
   p99    0.4058   0.9610                 0.4640               0.4129
   ```

   Three coarse buckets said p95 was 0.80 s when it was 0.22 s: a dashboard showing that would trigger an alert about a problem that does not exist. The 11 default buckets are within about 14% at p99 here; the geometric 35 buckets within 2%. Put buckets **around the numbers that matter** (your SLO: if "fast" means under 300 ms, there must be a bucket edge at 0.25 and 0.5), not evenly.
2. **Values above the top bucket are invisible.** With a top finite bucket of 1 s and true latencies up to 3 s, the estimated p99 was **1** (the top edge). Always include a top bucket above any plausible timeout (your request deadline from Day 67, say 10 s), and remember that the `+Inf` bucket tells you *that* something was slower, never *how much*.

Because buckets are counters, **histograms from many instances are added bucket by bucket** (I merged two instances: `0.1 → 2, 1 → 4, +Inf → 6`) and the percentile is then computed on the sum. That is correct. Averaging the p99 values of ten instances is not. A `Summary`'s percentiles are final numbers and cannot be merged this way.

### Labels and the cardinality trap

Every distinct combination of label values is a separate **time series**, stored forever in the metrics database. A histogram with 11 buckets and `method × route × status_class` labels is `(11 + 2) × combinations` series.

The classic outage is a label that takes unbounded values: the raw URL, a user id, an order id, an email, an error message. Measured: 5,000 requests to `/v1/products/<id>`

```text
label path = the URL            -> 25,000 series lines, 1.2 MB of exposition text
label route = '/v1/products/:id' ->      5 series lines
100,000 distinct label values   -> the /metrics response is 48.6 MB and took 1,483 ms to render
```

A 48 MB scrape blocks the event loop while it renders (the render is synchronous work in the process), the scraper times out, and the metrics database pays for every series until it falls over. **Rule: label values must come from a small, fixed set** you could list in code: HTTP methods, route *patterns*, status classes, queue names, error *codes* (not messages). Per-user, per-order and per-URL detail belongs in logs and traces.

### The `route` label in Express

`req.url` is the wrong label. In Express, after the router matched, `req.route.path` holds the **pattern** (`/:id`) and `req.baseUrl` the mount path (`/v1/products`), so `req.baseUrl + req.route.path` is `/v1/products/:id`. Measured with real requests:

```text
GET /v1/products        -> route="/v1/products/"       (the router's "/" joined to its base: a trailing slash to normalize)
GET /v1/products/42,43  -> route="/v1/products/:id"    (one series for both)
GET /nope/123, /nope/456 -> route="unmatched"          (no route matched: req.route is undefined)
GET /boom (throws)      -> route="/boom", status_class="5xx"
```

Two details matter. For a request that matched **nothing** (a 404 for a random scan path), `req.route` is `undefined`, and you must use a constant such as `unmatched`; using the URL here would let any bot create unlimited series. And the label is read **when the response finishes**, because `req.route` is only set once the router has matched; reading it in the middleware before `next()` always gives `undefined`.

### Measure at `finish`, handle `close`

`res.on('finish')` fires when the response has been handed to the OS; `res.on('close')` fires when the connection closes, including when the **client gave up** before the response was complete. In my run I aborted a 300 ms request after 50 ms: `close` fired with `res.writableFinished === false`. Counting those into the duration histogram would add a misleading fast "request"; I counted them in `http_requests_aborted_total{route}` instead and observed the duration only for completed responses. The middleware guards with a `done` flag so a request that fires both events is counted once.

Use `process.hrtime.bigint()` (monotonic) for durations, never `Date.now()` (it can jump when the clock is adjusted).

### Gauges that are computed at scrape time

A pool's `waiting` count changes between scrapes; setting a gauge in the pool's own events is easy to get wrong. `prom-client` lets a gauge define `collect()`, run **at each scrape** (it may be `async`); I measured two scrapes causing exactly two calls, and an async `collect` that took 20 ms made the scrape take 24 ms. Keep `collect` cheap: it blocks the scrape, so reading counters the library already maintains (`pool.totalCount`, `pool.idleCount`, `pool.waitingCount`) is right, and running a database query is not.

### What the default metrics give you

`collectDefaultMetrics()` registers (measured list, abridged): `process_cpu_*_seconds_total`, `process_resident_memory_bytes`, `process_start_time_seconds`, `nodejs_eventloop_lag_*` (min, max, mean, p50, p90, p99), `nodejs_heap_size_*`, `nodejs_heap_space_size_*`, `nodejs_gc_duration_seconds`, `nodejs_active_handles_total`, `nodejs_active_requests_total`, `nodejs_version_info`. These are the USE metrics for the Node process itself: **event-loop lag** is its saturation signal and the one you will use most (Day 93).

Cost of recording (1,000,000 `observe` calls, same machine): **399 ns** with a label object, 365 ns with pre-bound `labels(...)`, 156 ns without labels. At 1,000 requests per second that is 0.04% of one core; metrics are not the bottleneck. The cost lives in the **number of series** (memory and scrape size), not in the number of observations.

## Code (20 min)

### The metrics module

```ts
// src/lib/metrics.ts
import client from 'prom-client';
import type { NextFunction, Request, Response } from 'express';

export interface Metrics {
  registry: client.Registry;
  httpMiddleware: (req: Request, res: Response, next: NextFunction) => void;
  ordersCreated: client.Counter<'channel'>;
}

export interface PoolStats {
  totalCount: number;
  idleCount: number;
  waitingCount: number;
}

export function createMetrics(): Metrics {
  const registry = new client.Registry();
  registry.setDefaultLabels({ service: 'stockroom' });
  client.collectDefaultMetrics({ register: registry });

  const duration = new client.Histogram({
    name: 'http_request_duration_seconds',
    help: 'HTTP request duration in seconds, by route pattern',
    labelNames: ['method', 'route', 'status_class'] as const,
    registers: [registry],
    // Edges placed around the SLO (300 ms) and the request deadline (10 s).
    buckets: [0.005, 0.01, 0.025, 0.05, 0.1, 0.2, 0.3, 0.5, 1, 2.5, 5, 10],
  });
  const inFlight = new client.Gauge({
    name: 'http_requests_in_flight',
    help: 'Requests currently being handled',
    registers: [registry],
  });
  const aborted = new client.Counter({
    name: 'http_requests_aborted_total',
    help: 'Requests the client abandoned before the response finished',
    labelNames: ['route'] as const,
    registers: [registry],
  });
  const ordersCreated = new client.Counter({
    name: 'orders_created_total',
    help: 'Orders created',
    labelNames: ['channel'] as const,
    registers: [registry],
  });

  function routeLabel(req: Request): string {
    if (!req.route) return 'unmatched'; // a constant: a bot scanning random paths must not create series
    const path = `${req.baseUrl}${req.route.path as string}`;
    return path.length > 1 && path.endsWith('/') ? path.slice(0, -1) : path;
  }

  function httpMiddleware(req: Request, res: Response, next: NextFunction): void {
    const start = process.hrtime.bigint(); // monotonic
    inFlight.inc();
    let done = false;
    const finish = (wasAborted: boolean): void => {
      if (done) return;
      done = true;
      inFlight.dec();
      const route = routeLabel(req); // read now: req.route exists only after routing
      if (wasAborted) {
        aborted.inc({ route });
        return;
      }
      const seconds = Number(process.hrtime.bigint() - start) / 1e9;
      duration.observe({ method: req.method, route, status_class: `${Math.floor(res.statusCode / 100)}xx` }, seconds);
    };
    res.on('finish', () => finish(false));
    res.on('close', () => finish(!res.writableFinished));
    next();
  }

  return { registry, httpMiddleware, ordersCreated };
}

// Pool state is read at scrape time; `collect` must stay cheap and never query the database.
export function registerPoolGauge(registry: client.Registry, name: string, stats: () => PoolStats): void {
  new client.Gauge({
    name: 'resource_pool_connections',
    help: 'Connections in a pool, by state',
    labelNames: ['pool', 'state'] as const,
    registers: [registry],
    collect() {
      const s = stats();
      this.set({ pool: name, state: 'idle' }, s.idleCount);
      this.set({ pool: name, state: 'busy' }, s.totalCount - s.idleCount);
      this.set({ pool: name, state: 'waiting' }, s.waitingCount);
    },
  });
}
```

### Wiring and protecting `/metrics`

```ts
// src/app.ts (excerpt): the middleware is registered before the routes so it sees every request
app.use(metrics.httpMiddleware);

// src/metrics-server.ts: /metrics on its OWN port, never published through the load balancer
import express from 'express';
export function startMetricsServer(registry: client.Registry, port: number) {
  const app = express();
  app.disable('x-powered-by');
  app.get('/metrics', async (_req, res) => {
    res.set('Content-Type', registry.contentType);
    res.end(await registry.metrics());
  });
  return app.listen(port, '0.0.0.0');
}
```

Why a second port: `/metrics` exposes route names, error rates, versions and memory sizes, which help an attacker and help nobody outside your platform. The simplest protection is **network separation**: the metrics port (`9464`) is reachable only from the monitoring network (not mapped in compose for the public side, a separate `Service` or a `NetworkPolicy` in Kubernetes), while the public port serves the API. The alternative is `/metrics` on the main port with a shared bearer token or an allowlist; it works, but depends on every proxy rule staying correct. Do not let the Day 66 CORS or Day 67 rate-limit middleware sit in front of it, and exclude it from the request logger (Day 78): a scrape every 15 s per instance is noise.

Scrape config (Prometheus), from its documentation:

```yaml
scrape_configs:
  - job_name: stockroom
    scrape_interval: 15s
    static_configs:
      - targets: ['api:9464']
```

### Queries you will write (PromQL, not run)

```text
# Rate: requests per second over 5 minutes
sum(rate(http_request_duration_seconds_count[5m]))

# Errors: share of server errors
sum(rate(http_request_duration_seconds_count{status_class="5xx"}[5m]))
  / sum(rate(http_request_duration_seconds_count[5m]))

# Duration: p95 per route, aggregated across all instances
histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket[5m])))
```

Notice `sum by (le, …)` **before** `histogram_quantile` (merge buckets, then estimate), and `rate()` around every counter: the raw counter value only says how long the process has been up.

### What the same arithmetic gives from two scrapes (run)

Without a Prometheus server you can compute RED from two scrapes with a small script: read `/metrics` twice, subtract (a counter's difference over the window is what `increase()` returns), divide by seconds (`rate()`), and interpolate in the buckets (`histogram_quantile`). I ran it against a test service with 20 concurrent clients, 5% of requests taking 400 ms and 2% returning `500`:

```text
{"windowSeconds":5,"ratePerSecond":259.1,"errorRatio":0.0162,"p50":0.0568,"p95":0.2748,"p99":0.455}
```

The expected rate was about 296 requests per second (20 clients ÷ a mean of 67 ms), and the observed 259 is within the overhead of the test client; the error ratio 1.6% matches the 2% injected within sampling noise; p99 is estimated at 455 ms when the slow requests were exactly 400 ms (the estimate lands inside the `0.3–0.5` bucket: the bucket width is the error). The script is the Build task below.

## Build (20 min)

**Goal:** Stockroom exposes RED metrics per route pattern, resource gauges and business counters on a protected `/metrics` port.

**Steps**

1. Add `prom-client` (the library named in the roadmap). Create `src/lib/metrics.ts` as above; add `METRICS_PORT` (default `9464`) to the validated config and start the metrics server from `src/server.ts` next to the API (close it in the shutdown routine of Day 80, after the API server).
2. Register `app.use(metrics.httpMiddleware)` before the routes and the error handler. Make sure thrown errors that become `500` through the error handler are counted as `5xx` (the status is read at `finish`).
3. Increment `ordersCreated.inc({ channel })` **after the transaction commits** in `OrdersService.create` (a counter bumped inside a rolled-back transaction lies). Inject the counter or an `onCreated` hook through the constructor: the service must not import the metrics module (it would not be testable with the `UnitOfWork` fakes of Day 72).
4. Register pool gauges: PostgreSQL pool (`pg.Pool` exposes `totalCount`, `idleCount`, `waitingCount`; if you use Prisma, its pool is internal and you do not have these numbers: note this in `docs/operations.md` and monitor query time instead) and, for Redis, the client status as 0/1.
5. Write tests (Day 71–73 style): the route label for a matched route with a parameter, for an unmatched path (`unmatched`), and for a nested router (no trailing slash); the 500 path counts as `5xx`; an aborted request lands in `aborted_total` and not in the histogram; two distinct ids produce **one** series.
6. Write a **cardinality test**: send requests to 200 distinct unknown URLs and 200 distinct product ids, then assert that the number of lines in `registry.metrics()` containing `http_request_duration_seconds_count` is below 10.
7. Write `scripts/red.mjs` (the script above, `url` and `windowMs` as arguments) and run it during an `autocannon` run against `/v1/products` (`npx autocannon -c 20 -d 15 localhost:3000/v1/products`). Compare its p95 with autocannon's own p97.5 and explain any difference (buckets and interpolation versus exact values).
8. Experiment: temporarily change the label from `route` to `req.originalUrl`, repeat step 6 and record the number of series and the size of the `/metrics` response. Revert.
9. Experiment: replace the bucket list with `[0.1, 1, 10]`, run `scripts/red.mjs` again, and note how the estimated p95 changes (this is the table above on your own service).
10. Write the **alerts you would configure**, as text in `docs/operations.md`: error ratio above 2% for 5 minutes; p95 above the SLO for 10 minutes; pool `waiting` above 0 for 2 minutes; `nodejs_eventloop_lag_p99_seconds` above 0.1 for 5 minutes. For each, say which person it should wake and why it is based on a symptom (users affected) or a saturation signal (about to be), not a cause.

**Acceptance criteria**

```bash
curl -s localhost:9464/metrics | grep -c '^http_request_duration_seconds_bucket'   # a few dozen lines, not thousands
curl -s localhost:9464/metrics | grep 'http_request_duration_seconds_count' | grep -c 'route="/v1/products/:id"'   # 1 (or one per method/status), never one per id
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/metrics          # 404: not on the public port
curl -s localhost:9464/metrics | grep -E 'orders_created_total|resource_pool_connections|nodejs_eventloop_lag_p99'
node scripts/red.mjs http://localhost:9464/metrics 10000                  # prints rate, errorRatio, p50/p95/p99 as JSON
npm test                                                                   # route label, aborted, 5xx and cardinality tests pass
```

<details>
<summary>Solution notes</summary>

- **Why the label is read at `finish`.** The router sets `req.route` while dispatching. Before `next()` it is `undefined` for every request, which would label everything `unmatched`: a bug that looks like a quiet traffic pattern instead of an error.
- **Custom `Router` mounts.** `req.baseUrl` holds the mount path for the router that handled the request. For a route defined directly on `app`, `baseUrl` is the empty string. Check it with a nested router and a router mounted at `/v1`.
- **Express 4 versus 5.** The same properties exist in both. In Express 5 path patterns follow `path-to-regexp` 8 (wildcards must be named). Measured: a request to `/files/a/b` gives `req.route.path === '/files/*splat'`, the pattern and not the URL, so it is safe as a label. A route that fails with `next(err)` after matching keeps `req.route` (measured: `/err` was labelled `/err` with status `500`); a request that matched nothing has no `req.route` and, in Express 5.3, `req.baseUrl` is `undefined`, which is why the helper tests `req.route` first. The Express 4 spelling of the same wildcard (`*`) is not valid in Express 5.
- **Not found and error handlers.** A request handled by the 404 fallback or the error handler without a route has no `req.route`, so it is `unmatched` even when the status is `500`. If the error handler runs after a route matched, `req.route` is still set. Both behaviours are fine; what matters is that no raw URL gets in.
- **Status class, not status code.** `2xx/3xx/4xx/5xx` keeps series low. If you need a specific code (`429`, `401`) for a dashboard, add it as a separate counter such as `http_rate_limited_total` rather than widening the histogram's labels.
- **Pre-bound labels.** `histogram.labels('GET', '/x', '2xx')` is a small speed-up (365 versus 399 ns measured), not worth the loss of readability on request paths.
- **Default labels.** `setDefaultLabels({ service })` adds the same label to every series of the registry; do not put the instance or pod name there, the scraper adds it (`instance`).
- **Cardinality guardrail.** Prometheus can drop a scrape that exceeds `sample_limit`; set it so a mistake fails one target instead of the whole database. This is from its documentation and was not run.
- **Pushing metrics.** Short-lived jobs (a one-off migration) may exit before a scrape; they push to a gateway. Long-running servers and workers should be scraped.
- **Cluster mode.** If you ever run several Node processes in one container (`cluster`), each has its own registry and a scrape reaches only one of them; `prom-client` has a cluster helper for that. One process per container (Day 90) avoids the issue.

</details>

## Pitfalls

- **Label values from user input or ids** (URL, user id, order id, error message): unbounded series, huge scrapes, a monitoring system that falls over.
- **Using `req.path` or `req.originalUrl` as the route label**, and giving unmatched paths their own label values.
- **Reading `req.route` before the router ran**, so every request looks `unmatched`.
- **Alerting on the raw counter** instead of `rate()`, or on an average instead of a percentile.
- **Averaging percentiles of several instances** instead of adding histogram buckets first.
- **Bucket edges not matched to the SLO or the timeout**, producing a p99 that is wrong by a factor of three, or one stuck at the top finite bucket.
- **Counting client aborts as fast successful requests**, or not counting them at all.
- **`/metrics` on the public port**, unauthenticated, behind the CORS and rate-limit middleware.
- **Incrementing a business counter before the transaction commits.**
- **Heavy work in a gauge's `collect()`** (a database query), making every scrape slow and putting load on the database.
- **A registry created per request** or metrics defined inside a handler, so the second request throws `already been registered`.
- **Using `Date.now()` for durations** instead of a monotonic clock.
- **Alerting on causes** (CPU 80%) instead of symptoms (users see errors or slowness).

## Interview corner

**1. [J] What are the four Prometheus metric types and when do you use each?**
Counter (only increases: requests, errors), gauge (up and down: in-flight requests, queue depth), histogram (distribution in buckets: durations, sizes), summary (percentiles computed in the process, not mergeable). Counters are read through `rate()`, histograms through `histogram_quantile()`.
*Follow-up: why not just store the average latency?* An average hides the tail: 1% of requests at 10 s barely moves it, and users feel the tail.

**2. [M] What do RED and USE mean?**
RED (Rate, Errors, Duration) describes services from the caller's view; USE (Utilization, Saturation, Errors) describes resources like pools, CPU and queues. RED shows who is affected, USE shows what is exhausted. Saturation (waiting work) is the early warning.
*Follow-up: give a saturation metric for a Node service.* Event-loop lag (`nodejs_eventloop_lag_p99_seconds`), pool `waiting`, queue depth.

**3. [M] What is label cardinality and why can it take down a monitoring system?**
Each unique combination of label values is a time series that is stored and indexed. A label with unbounded values (a user id, a URL) multiplies the series count, memory and scrape size; the process spends time rendering them and the server runs out of memory. Keep label values to a small fixed set; put detail in logs or traces.
*Follow-up: how did you label HTTP routes?* With the route pattern (`/v1/products/:id`) read at response finish, and a constant `unmatched` when no route matched.

**4. [M] How does a Prometheus histogram let you compute a p99, and how accurate is it?**
It stores cumulative counts per bucket; the query finds the bucket containing the percentile's rank and interpolates linearly inside it. The error is bounded by the bucket width, so bucket edges must be chosen around the SLO and timeout; values above the top finite bucket are reported as the top edge.
*Follow-up: why can you aggregate histograms from many instances but not p99 values?* Bucket counts add; percentiles do not (the p99 of the merged data is not any function of the instances' p99s).

**5. [M] How do you measure request duration in Express correctly?**
A middleware records a monotonic start time, increments an in-flight gauge, and on `finish` (and `close` for aborted requests) reads the route pattern, method and status class and observes the duration. Observe only completed responses, count aborts separately, and guard against double counting.
*Follow-up: why not label with the URL?* Unbounded series, and every scanner hitting random paths would create new ones.

**6. [M] Why should `/metrics` not be on the public port, and how do you protect it?**
It leaks internals (routes, error rates, versions, memory) and a scrape is expensive when abused. Serve it on a separate port reachable only from the monitoring network (network policy or firewall), or protect it with an allowlist or token; keep it out of the logger and the rate limiter.
*Follow-up: what if the scrape response grows to tens of megabytes?* Rendering blocks the event loop and scrapes time out; the cause is nearly always a high-cardinality label, so fix the label.

**7. [S] After a deploy, p99 doubled but the error rate and average did not change. How do you investigate with metrics?**
Break the histogram down by route and status class to see whether one route or all of them regressed; compare the buckets before and after to see whether a slow tail appeared; check saturation (pool `waiting`, event-loop lag, GC duration, CPU) and dependency timings; check whether a bucket edge change distorted the estimate; then use traces (Day 82) and logs with request ids to inspect actual slow requests and find the cause.
*Follow-up: how would you be sure the percentile itself is trustworthy?* Look at the bucket layout around the value: if it lands in a wide bucket the estimate has a wide error, and the dashboard should use finer buckets.

## In a real codebase

This repository has no metrics at all: a search of `src/` and `package.json` finds no `prom-client`, no `/metrics` route and no `monitorEventLoopDelay`. What it has is the **problem metrics would catch**. [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) exists because large synchronous loops starved other requests (a `yielder()` that gives the loop back after 20 ms), and the project notes in `CLAUDE.md` describe measured stalls of 0.15–0.2 s in specific exports and cold loads; today those measurements were one-off experiments by a developer with a profiler. A `nodejs_eventloop_lag_p99_seconds` gauge from `collectDefaultMetrics()` and the per-route histogram above would show the same stalls **continuously in production**, per route, and the cache warm-up in [src/cache-warmup.ts](../../../../src/cache-warmup.ts) could be seen to coincide with latency spikes instead of being inferred.

The request logger ([src/middlewares/request-logger.ts](../../../../src/middlewares/request-logger.ts), `pinoHttp({ logger })`) records a `responseTime` per line (the default of `pino-http`), so durations exist, but only as log lines: computing a p95 per route from logs means parsing and aggregating millions of lines, which is the work a histogram does as the requests happen. Two cautions apply to this codebase specifically. First, the public analytics routes under `/api/analytics/*` take many query parameters and ids, which is exactly where a naive label like the URL would explode the series count: label with the route pattern only. Second, the cache memoization in `analytics-core/analytics-cache.ts` is the place where a **counter pair** (`cache_hits_total` / `cache_misses_total`, labelled with a small fixed set of cache names) would answer "is the 6-hour memo working?" with a number; adding it is a change in a working module, so propose it rather than doing it. No change was made to this repository.

## Further reading

- Prometheus documentation, "Metric and label naming" and "Instrumentation": https://prometheus.io/docs/practices/naming/
- Prometheus documentation, "Histograms and summaries" (quantile estimation and its error): https://prometheus.io/docs/practices/histograms/
- `prom-client` README (registry, `collect`, default metrics, cluster mode): https://github.com/siimon/prom-client
- Tom Wilkie, "The RED Method: key metrics for microservices architecture" and Brendan Gregg, "The USE Method": https://www.brendangregg.com/usemethod.html
- Google SRE book, "Monitoring Distributed Systems" (the four golden signals): https://sre.google/sre-book/monitoring-distributed-systems/
- Node.js documentation, `perf_hooks.monitorEventLoopDelay`: https://nodejs.org/api/perf_hooks.html#perf_hooksmonitoreventloopdelayoptions

Next: [Day 82: distributed tracing with OpenTelemetry](day-082-tracing.md)
