# Day 103: Express performance and Express vs Fastify

**Day 103 · Phase 5: Performance and scale · Week 15 · Level: Senior**

## Goal

By the end of today you can:

- explain where the CPU time of one Express request goes (the kernel and HTTP parsing, the router walk, each middleware, serialization, your code) and measure each part as **CPU per request** instead of guessing from requests per second;
- explain why Express's router cost grows with the number of routes and middleware in front of a match, why Fastify's does not, and what `res.json` does beyond `JSON.stringify`;
- decide with numbers whether a framework change is worth it for a given service, and name the cheaper fixes that come first.

## Recall (10 min)

1. (Day 102) A response passes a CDN with `s-maxage=60` and comes from an API whose in-process cache keeps data for 60 seconds. What is the worst-case age a user can see, and why?
2. (Day 95) In a CPU profile, what is the difference between *self time* and *total time*, and which one points at the function to fix?
3. (Day 73) Why does an integration test suite want `app` (the Express application) separate from `server` (the listening socket)?

<details>
<summary>Answers</summary>

1. Up to **120 seconds** (plus whatever the browser keeps with its own `max-age`). The in-process cache can hand the CDN a value that is already 60 seconds old, and the CDN may then keep it for another 60. Staleness adds up across layers.
2. Self time is the time spent in the function's own code; total time also includes everything it called. A function with a large total and a small self time is only a caller; the one with the large **self** time is where the CPU actually burns, so that is where you look first (then walk up the stack to find out why it is called so often).
3. Tests can then drive the application in process (with `supertest`, or any injector) without binding a port, without a race on start-up, and without a process that stays alive because something called `listen` at import time. The same separation is what lets today's script measure the framework without the network.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows** (16 logical processors), Express 5.3.0 (router 2.3.0, path-to-regexp 8.4.2), Express 4.22.3 for comparison, Fastify 5.12.9 (find-my-way 9.10.2, fast-json-stringify 7.4.1), autocannon 9.0.0, light-my-request (Fastify's injector) for in-process runs. Load generator and server on the same machine. Every in-process figure is the median of 3 runs, each in a fresh process; numbers moved by up to ±15 % between sessions, so read the **ratios**, not the absolute microseconds. Linux numbers will be different (lower kernel cost per request); the method is what you take away.

### Measure CPU per request, not requests per second

Day 92 taught you to read throughput and percentiles. For a framework question they are the wrong primary number: on a loopback benchmark, requests per second is limited by the load generator, the kernel and the scheduler as much as by your code, and it moves by 2× between runs on a laptop. Two numbers are stable:

- **Server CPU per request** = `(process.cpuUsage() after − before) / requests served`, read from inside the server during a load test. This includes the kernel time of the server's own system calls (accepting, reading, writing).
- **In-process cost per request**: call the request handler directly with an in-memory request and response (no socket, no kernel) thousands of times and divide the time. This isolates the framework and your code.

The relationship to throughput is direct: a process that spends 250 µs of CPU per request cannot serve more than 1 / 250 µs = **4,000 requests per second per core**, whatever the load generator does. That ceiling is the number to compare.

Over TCP, 10 connections, a 17-byte JSON body:

```text
                         server CPU per request   req/s (one process)
raw node:http                     68–76 µs           6,300–7,100
Fastify 5                         81–87 µs           5,800–5,900
Express 5                       232–253 µs           2,950
Express 5 + pino-http           330–342 µs           2,250
Fastify 5 + logger (pino)       114–131 µs           5,100–5,500
```

In process (no socket), the same routes:

```text
raw handler            16–17 µs
Fastify 5              18–19 µs
Express 4.22           44 µs
Express 5.3            50–54 µs
```

Two things to see. First, Express adds about **35 µs of JavaScript per request** over a bare handler in process; Fastify adds about **2 µs**. Second, over TCP on this machine Express's gap is larger than that (about 170 µs more than raw, not 35). A CPU profile of each server under load shows the system call that writes the response (`writev`) as the largest single entry for all three, and Express's extra time spread over the router's `next` and `handle`, header writing, listener registration and garbage collection; I did not establish why the gap over TCP is so much wider than in process. That is the honest state of the measurement, and it is also the lesson: **the in-process number is the one you can reason about; the on-the-wire number is the one your users get, and you must measure it on the platform you deploy to.**

Express 5 is about 15 % slower than Express 4 in process for this trivial route (50 vs 44 µs). Express 5's changes were about correctness and security (async error handling, the new path syntax, dropping old APIs), not speed.

### What one Express request does

```mermaid
flowchart LR
  A[socket readable] --> B["llhttp parses the request line and headers (C)"]
  B --> C["http.Server emits 'request'"]
  C --> D["app.handle: set req/res prototypes, init"]
  D --> E["router.handle: walk the stack"]
  E -->|"for each layer: layer.match(path)"| E
  E --> F[middleware 1 .. n]
  F --> G[route handler]
  G --> H["res.json: JSON.stringify, ETag, Content-Length"]
  H --> I["res.end: headers + body to the socket (writev)"]
```

The router is a **list**. `router.handle` keeps an index into `this.stack` and, on every `next()`, walks forward testing each layer's path matcher until one matches. A middleware mounted with `app.use(fn)` matches every path; a route layer matches by a regular expression compiled by `path-to-regexp`, and only then checks the method. Reading `router/index.js` (router 2.3.0) shows three details that matter for cost:

- **Every layer before the match is tested**, in order. A request for the last of 1,000 routes runs up to 1,000 regular expressions.
- **Every middleware is a function call plus a `next()` call** that re-enters the walk (it recomputes the pathname, restores `req.url` if a mount changed it, and so on).
- **After 100 synchronous `next()` calls the router yields**: `if (++sync > 100) return setImmediate(next, err)`. A very deep synchronous stack therefore adds a trip through the event loop's check phase (Day 4) in the middle of the request. It exists to stop the call stack from overflowing.

### Experiment 1: the cost of a middleware

No-op middleware `(req, res, next) => next()` in front of the route, in process:

```text
0 middleware      50 µs
10 middleware     55 µs
100 middleware    73–78 µs
200 middleware    90 µs      ->  about 200 ns per no-op middleware
```

A middleware that does nothing costs about **0.2 µs**. You will never fix a performance problem by deleting one. The cost is in what middleware *does*. Each one added alone in front of the same route:

```text
middleware (alone)                    added per request     self time before next()
pino-http (to /dev/null)                   +24 µs                 15 µs
helmet()                                   +15 µs                  7 µs
compression() (no Accept-Encoding)          +9 µs                  3 µs
cookie-parser (no cookies sent)             +7 µs                5.5 µs
express.json() (a GET, no body)             +5 µs                  4 µs
cors({ origin: [one] })                     +5 µs                2.8 µs
all six together                     122–149 µs per request (vs 50 bare)
```

The typical production stack **more than doubles** Express's per-request cost for a trivial route. Two columns because there are two ways to measure, and they disagree on purpose:

- **Self time before `next()`** (the `timed()` wrapper in today's Build) counts only what the middleware does synchronously before it passes the request on.
- **Added per request** (with versus without the middleware) also counts what it does **later**: `pino-http` builds and writes the log line when the response finishes, `helmet` set headers that must be serialized, `compression` replaced `res.write`/`res.end` with wrappers that run at send time. The difference between the columns is work hidden from a naive timer. Use the "added" column for decisions.

Practical consequences:

- **Logging is the most expensive middleware you have**, and it is the last one you would remove. Make it cheap instead: asynchronous destination (Day 78), no pretty-printing in production, no serializers that copy the whole request, and a lower level for health checks.
- **Mount narrowly.** `express.json()` on every GET does a content-type check for nothing; `cookie-parser` on an API that only reads one cookie on one route parses on every request. Put them on the routers that need them.
- **Order for rejection cost.** Middleware that rejects (rate limit, authentication, load shedding tomorrow) belongs **before** the expensive ones (body parsing of a 100 KB body, decompression), so that the requests you refuse are cheap to refuse.

### Experiment 2: route matching

Routes registered **before** the one requested (`/r0/:id` … `/rN/:id`, then `/items`):

```text
routes in front           Express 5           Fastify 5
0                          50 µs               18 µs
100                        57–62 µs
300                        84 µs
500                       144 µs
1,000                     282–308 µs           18–19 µs
1,000 as 10 routers of 100,
  mounted at /g0 .. /g9    56 µs
```

Express's cost grows with the number of layers the walk tests before it finds the match: in my runs about 75 ns per route up to a hundred, and more per route beyond that (the growth was not linear; I did not find out why). Fastify's router (`find-my-way`) is a **radix tree**: it walks the path character by character through a tree built from all routes at start-up, so the lookup cost depends on the length of the path, not on the number of routes. It stayed at 18–19 µs with 0 or 1,000 routes.

The cheap fix for Express is in the last row: **mount routers by prefix**. The 1,000 routes grouped into ten routers mounted at `/g0`…`/g9` cost 56 µs, because the walk tests ten prefix layers, skips nine routers without looking inside, and only walks one. This is also simply good structure (Day 19). Real services rarely have 1,000 flat routes; but a large app with a few hundred routes registered in one flat router, with the hottest route registered last, pays a measurable tax on every request.

Express 4 vs 5 with 1,000 flat routes: 249 vs 282 µs. Express 5's `path-to-regexp` 8 removed the regular-expression features of paths (Day 16), which fixed ReDoS-prone patterns rather than making matching faster.

### Experiment 3: serialization and `res.json`

`res.json(obj)` in Express does more than `JSON.stringify`. Reading `express/lib/response.js` (5.3.0):

1. `JSON.stringify(obj, replacer, spaces)` with the app's `json replacer` / `json spaces` settings.
2. `res.send(string)`: sets `Content-Type`, then, **if ETag generation is enabled (the default, `weak`)**, converts the string to a `Buffer` and hashes it with SHA-1 to build `ETag: W/"<len>-<hash>"`; computes `Content-Length`; checks `req.fresh` against `If-None-Match` and turns the response into a `304` if it matches.
3. `res.end(buffer)`.

With ETag off and a body under 1,000 characters, step 2 skips the `Buffer` conversion and just measures the string.

For a 200-item list (23.5 KB of JSON):

```text
                                      in process
Express res.json, ETag on (default)    172–180 µs
Express res.json, ETag off              149 µs
Fastify, no schema (JSON.stringify)    103–104 µs
Fastify, response schema               122–135 µs

the pieces, outside any framework:
JSON.stringify(list)                     41 µs
fast-json-stringify(list) (schema)     37.4 µs
weak ETag (SHA-1 of 23.5 KB)           12.5 µs
Buffer.from(body)                      10.3 µs
```

The default ETag costs about 25 µs per response of this size (the hash plus the buffer copy), and it is only useful if clients send `If-None-Match`. If you compute your own validator from a version number (Day 52, Day 34), turn the default off with `app.set('etag', false)` and set `ETag` yourself; Express skips its own when the header is already set.

**Fastify's response schema** compiles a serializer with `fast-json-stringify`. Measured alone it was 9 % faster than `JSON.stringify` for this shape; inside Fastify the route **with** the schema was slower than the one without (122–135 vs 103–104 µs), and I did not establish why. The well-known benchmark claims of 2× and more depend on the shape of the data and on the engine version: V8's `JSON.stringify` has become very fast for plain objects. The benefit of a response schema that you can count on is a different one: **it only writes the fields in the schema**. An object with an extra `passwordHash` field was serialized without it by the compiled serializer and with it by `JSON.stringify`. That is an allowlist at the edge (Day 68, mass assignment's mirror image), and it is the better reason to write one.

For large bodies, serialization is not a framework question at all: `JSON.stringify` of a 5 MB object blocks the event loop for tens of milliseconds in any framework (Day 93). The fixes are the ones you already know: paginate, cache the **serialized** string or buffer rather than the object when the same response is sent many times (Day 53), stream (Day 97).

### Small things Express does on every request

- **`req.query` is a getter in Express 5** that parses the query string again on every access (Day 26). Five parameters, read 10 times in a handler: 60 µs instead of 51 µs per request, about 1 µs per read. Read it once (you validate it with Zod at the edge anyway, Day 31, and then use the parsed result).
- **`X-Powered-By`** is one more header per response and a fingerprint (Day 64): `app.disable('x-powered-by')`.
- **`trust proxy`** compiles its setting once; it is not a per-request cost worth thinking about. Getting it wrong is a correctness problem (Day 17), not a speed one.

### Express vs Fastify

| | Express 5 | Fastify 5 |
| --- | --- | --- |
| Routing | ordered list of layers, regex per route, first match wins | radix tree (`find-my-way`), built once; lookup cost independent of the route count |
| Request pipeline | middleware `(req, res, next)`, all in one list | **hooks** at named stages: `onRequest`, `preParsing`, `preValidation`, `preHandler`, `preSerialization`, `onSend`, `onResponse`, `onError` |
| Validation | none built in (you add Zod, Day 31) | JSON Schema per route, compiled with Ajv at start-up |
| Serialization | `JSON.stringify` + ETag | `JSON.stringify`, or a compiled serializer from a response schema (an allowlist) |
| Logging | none built in (pino-http) | pino built in, off by default, per-request child logger with a request id |
| Modularity | routers, mounted by path | **plugins** with **encapsulation**: decorators and hooks registered inside a plugin are invisible to its siblings unless the plugin opts out (`fastify-plugin`) |
| Testing | supertest (a real socket on an ephemeral port) | `app.inject()` in process (light-my-request) |
| Async handlers | Express 5 forwards a rejected promise to the error handler; Express 4 did not (Day 24) | return a value or throw; both handled |
| Express middleware | native | through a compatibility plugin (`@fastify/express` or `@fastify/middie`, `> Verify:` which one fits your middleware), which gives up part of the speed |
| Ecosystem and hiring | the default; every tutorial, every middleware | large and mature, smaller than Express's |

Fastify's speed comes from **doing work at start-up instead of per request**: the radix tree is built once, schemas are compiled to validation and serialization functions once, hooks are arranged into arrays per route once. Express decides most things per request by walking its list. That is also why Fastify start-up is slower and why it wants to know your routes and schemas before `ready()`.

### When the framework matters: Amdahl's law

The framework's share is a **fixed cost per request**. Whether it matters depends on what else the request costs:

- A trivial route (health check, a cached response): the framework is most of the CPU. Express 240 µs vs Fastify 84 µs on the wire here: a 2.8× higher ceiling.
- The 23 KB list: 314–327 µs vs 153–161 µs: about 2× (serialization is now a big part, and it is the same `JSON.stringify` in both).
- A route that runs a 3 ms SQL query and serializes the result: the CPU of the framework is still 35–150 µs, but the **latency** is dominated by the database, and the **throughput** by the pool and the database (Day 100). Pool of 10 connections × 3 ms per query = at most about 3,300 queries per second for the whole service: both frameworks hit that limit long before their own CPU ceilings. Switching framework would change nothing users see.

So the order of work for a slow Express service is: **profile first** (Day 95). If the router, the middleware and `res.json` are a large share of the self time, fix that cheaply (mount narrowly, prefix routers, cheaper logging, ETag off where you have your own validator, cache serialized bodies). If the framework's own code is still the top of the profile on hot routes that do little else, and the service is CPU-bound (Day 99: scaling out costs money per core), then a framework change for that service can pay. Choose Fastify for a **new** service where its validation, serialization allowlist and plugin model are worth having anyway; migrate an existing Express service only with a profile that proves the gain and a test suite that proves the behaviour.

## Code (20 min)

Install in a scratch folder: `npm i express fastify light-my-request helmet cors compression cookie-parser pino pino-http autocannon` and `npm i -D typescript @types/node @types/express @types/cors @types/compression @types/cookie-parser`. Everything type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`) and runs with Node's type stripping (`node file.ts` on Node 22.18+; `npx tsx file.ts` otherwise). `light-my-request` is Fastify's own injector; it is installed with Fastify anyway, but import it as a dependency of your own rather than reaching into another package's dependencies.

### The framework's cost, without the network

```ts
// fw-cost.ts: the framework's CPU per request WITHOUT the network. light-my-request (Fastify's injector,
// usable with any (req, res) handler) builds an in-memory request/response pair and calls the handler.
// One configuration per process: node fw-cost.ts "<name>"
import type http from 'node:http';
import os from 'node:os';
import express from 'express';
import Fastify from 'fastify';
import inject from 'light-my-request';
import helmet from 'helmet';
import cors from 'cors';
import compression from 'compression';
import cookieParser from 'cookie-parser';
import pino from 'pino';
import { pinoHttp } from 'pino-http';

type Handler = (req: http.IncomingMessage, res: http.ServerResponse) => void;
const small = { hello: 'world' };
const list = {
  items: Array.from({ length: 200 }, (_, i) => ({
    id: i + 1, sku: `SKU-${String(i + 1).padStart(5, '0')}`, name: `Product ${i + 1}`,
    priceMinor: 1000 + i, onHand: i % 37, updatedAt: '2026-12-01T10:00:00.000Z',
  })),
  nextCursor: null,
};
const devNullLogger = () => pino({ level: 'info' }, pino.destination({ dest: os.devNull, sync: false }));

interface ExpressOpts { noop?: number; routes?: number; prefixed?: boolean; etag?: boolean; body?: object; ware?: express.RequestHandler[] }
function expressApp(o: ExpressOpts = {}): Handler {
  const app = express();
  app.disable('x-powered-by');
  app.set('etag', o.etag ?? true);
  for (const w of o.ware ?? []) app.use(w);
  for (let i = 0; i < (o.noop ?? 0); i++) app.use((_req, _res, next) => next());
  if (o.prefixed) {                                   // the same routes, grouped under 10 mounted routers
    for (let g = 0; g < 10; g++) {
      const r = express.Router();
      for (let i = 0; i < (o.routes ?? 0) / 10; i++) r.get(`/r${i}/:id`, (_req, res) => { res.json({ i }); });
      app.use(`/g${g}`, r);
    }
  } else {
    for (let i = 0; i < (o.routes ?? 0); i++) app.get(`/r${i}/:id`, (_req, res) => { res.json({ i }); });
  }
  const body = o.body ?? small;
  app.get('/items', (_req, res) => { res.json(body); });
  return app as unknown as Handler;
}

interface FastifyOpts { routes?: number; hooks?: number; schema?: boolean; log?: boolean; body?: object }
async function fastifyApp(o: FastifyOpts = {}): Promise<Handler> {
  const app = Fastify(o.log ? { loggerInstance: devNullLogger() } : {});
  for (let i = 0; i < (o.hooks ?? 0); i++) app.addHook('onRequest', (_req, _reply, done) => done());
  for (let i = 0; i < (o.routes ?? 0); i++) app.get(`/r${i}/:id`, async () => ({ i }));
  const body = o.body ?? small;
  const item = { type: 'object', properties: { id: { type: 'integer' }, sku: { type: 'string' }, name: { type: 'string' }, priceMinor: { type: 'integer' }, onHand: { type: 'integer' }, updatedAt: { type: 'string' } } };
  const schema = body === list
    ? { type: 'object', properties: { items: { type: 'array', items: item }, nextCursor: { type: ['string', 'null'] } } }
    : { type: 'object', properties: { hello: { type: 'string' } } };
  app.get('/items', o.schema ? { schema: { response: { 200: schema } } } : {}, async () => body);
  await app.ready();
  return app.routing as unknown as Handler;           // the exact (req, res) function Fastify's server calls
}

const raw: Handler = (_req, res) => {
  const b = JSON.stringify(small);
  res.writeHead(200, { 'content-type': 'application/json; charset=utf-8', 'content-length': Buffer.byteLength(b) });
  res.end(b);
};

const configs: Record<string, () => Handler | Promise<Handler>> = {
  'raw': () => raw,
  'express': () => expressApp(),
  'express etag-off': () => expressApp({ etag: false }),
  'express noop-10': () => expressApp({ noop: 10 }),
  'express noop-100': () => expressApp({ noop: 100 }),
  'express noop-200': () => expressApp({ noop: 200 }),
  'express +pino-http': () => expressApp({ ware: [pinoHttp({ logger: devNullLogger() })] }),
  'express +helmet': () => expressApp({ ware: [helmet()] }),
  'express +cors': () => expressApp({ ware: [cors({ origin: ['http://localhost:5173'] })] }),
  'express +compression': () => expressApp({ ware: [compression()] }),
  'express +cookie-parser': () => expressApp({ ware: [cookieParser()] }),
  'express +json': () => expressApp({ ware: [express.json()] }),
  'express full-stack': () => expressApp({ ware: [pinoHttp({ logger: devNullLogger() }), helmet(), cors({ origin: ['http://localhost:5173'] }), compression(), cookieParser(), express.json({ limit: '100kb' })] }),
  'express routes-100': () => expressApp({ routes: 100 }),
  'express routes-1000': () => expressApp({ routes: 1000 }),
  'express routes-1000 prefixed': () => expressApp({ routes: 1000, prefixed: true }),
  'express list': () => expressApp({ body: list }),
  'express list etag-off': () => expressApp({ body: list, etag: false }),
  'fastify': () => fastifyApp(),
  'fastify +logger': () => fastifyApp({ log: true }),
  'fastify hooks-10': () => fastifyApp({ hooks: 10 }),
  'fastify routes-1000': () => fastifyApp({ routes: 1000 }),
  'fastify list': () => fastifyApp({ body: list }),
  'fastify list schema': () => fastifyApp({ body: list, schema: true }),
};

const name = process.argv[2] ?? 'express';
const make = configs[name];
if (!make) throw new Error(`unknown config ${name}; one of: ${Object.keys(configs).join(', ')}`);
const handler = await make();
const once = () => inject(handler, { method: 'GET', url: '/items' });
const first = await once();
for (let i = 0; i < 3000; i++) await once();          // warm-up: let V8 optimise the hot paths
const N = 20_000;
const t0 = process.hrtime.bigint();
for (let i = 0; i < N; i++) await once();
const us = Number(process.hrtime.bigint() - t0) / 1000 / N;
console.log(`${name.padEnd(30)} ${us.toFixed(1).padStart(7)} µs/req  status ${first.statusCode}  body ${first.rawPayload.length} B`);
process.exit(0);
```

A long-running benchmark process drifts (its heap grows, the JIT's state changes), and the first numbers I took with every configuration in one process were up to 2× off for the later ones. So each configuration runs in a fresh process, several times, interleaved:

```js
// run.mjs: each configuration in a fresh process, ROUNDS times, interleaved; prints the median
import { execFileSync } from 'node:child_process';
const ROUNDS = Number(process.env.ROUNDS ?? 3);
const names = process.argv.slice(2);
const res = Object.fromEntries(names.map((n) => [n, []]));
for (let r = 0; r < ROUNDS; r++) for (const n of names) {
  const out = execFileSync(process.execPath, ['fw-cost.ts', n], { encoding: 'utf8', stdio: ['ignore', 'pipe', 'ignore'] });
  res[n].push(Number(/([\d.]+) µs\/req/.exec(out)[1]));
}
for (const n of names) {
  const s = [...res[n]].sort((a, b) => a - b);
  console.log(n.padEnd(30), `median ${s[Math.floor(s.length / 2)].toFixed(1).padStart(6)} µs/req`, `runs ${res[n].join(' / ')}`);
}
```

```bash
node run.mjs raw express "express noop-100" "express full-stack" "express routes-1000" "express routes-1000 prefixed" fastify "fastify routes-1000" "express list" "fastify list" "fastify list schema"
```

Expected shape of the output (my run; your microseconds will differ, the ratios should not):

```text
raw                            median   17.1 µs/req  runs 16.4 / 17.4 / 17.1
express                        median   53.9 µs/req  runs 52.0 / 55.4 / 53.9
express noop-100               median   78.0 µs/req  runs 85.6 / 78.0 / 77.7
express full-stack             median  149.1 µs/req  runs 157.0 / 149.1 / 140.8
express routes-1000            median  291.9 µs/req  runs 291.9 / 304.9 / 289.7
express routes-1000 prefixed   median   55.5 µs/req  runs 55.5 / 56.4 / 55.3
fastify                        median   18.6 µs/req  runs 18.6 / 18.8 / 18.3
fastify routes-1000            median   19.0 µs/req  runs 19.0 / 18.9 / 19.4
express list                   median  180.2 µs/req  runs 184.1 / 180.2 / 175.5
fastify list                   median  104.4 µs/req  runs 105.7 / 104.4 / 102.8
fastify list schema            median  134.7 µs/req  runs 143.4 / 134.7 / 131.7
```

### Server CPU per request over TCP

The same apps behind a real socket, with the server reporting its own CPU over the IPC channel:

```ts
// cpu-probe.ts: add to any server; answers the parent process with CPU used and requests served
import type http from 'node:http';

let served = 0;
export function cpuProbe(server: http.Server): void {
  server.on('request', () => { served++; });
  process.on('message', (m) => {
    if (m === 'exit') process.exit(0);
    process.send?.({ cpu: process.cpuUsage(), served });
  });
}
```

```js
// tcp-bench.mjs: start a server file as a child, warm up, measure with autocannon, read the server's CPU per request
import { spawn } from 'node:child_process';
import autocannon from 'autocannon';

export async function tcpBench(label, file, env = {}, connections = 10, seconds = 6) {
  const child = spawn(process.execPath, [file], { env: { ...process.env, PORT: '3100', ...env }, stdio: ['ignore', 'pipe', 'inherit', 'ipc'] });
  const probe = () => new Promise((resolve) => { child.once('message', resolve); child.send('cpu'); });
  await new Promise((resolve) => child.stdout.on('data', (d) => { if (String(d).includes('ready')) resolve(); }));
  const url = 'http://127.0.0.1:3100/items';
  await autocannon({ url, connections, duration: 2 });                          // warm-up, discarded
  const a = await probe();
  const r = await autocannon({ url, connections, duration: seconds });
  const b = await probe();
  child.send('exit');
  const cpuUs = (b.cpu.user + b.cpu.system - a.cpu.user - a.cpu.system) / (b.served - a.served);
  console.log(label.padEnd(28), `req/s ${Math.round(r.requests.average)}`, `server CPU ${cpuUs.toFixed(1)} µs/req`, `p99 ${r.latency.p99} ms`);
}
```

The server must print `ready` **only when it is really listening**. My first TCP runs printed numbers for a stale server left on the same port by an earlier experiment: the new Express server failed with `EADDRINUSE` and still printed `ready`, because in **Express 5** the callback of `app.listen(port, cb)` is also called **with the error** (`server.once('error', done)` in `application.js`). Every Express process was silently measuring the old raw server.

```js
// listen-error.mjs: what app.listen does when the port is taken
import http from 'node:http';
import express from 'express';            // Express 5.3
const blocker = http.createServer().listen(3199, () => {
  express().listen(3199, (err) => console.log('callback ran, err =', err?.code ?? err));
  setTimeout(() => { blocker.close(); process.exit(0); }, 300);
});
```

```text
Express 5.3:   callback ran, err = EADDRINUSE
Express 4.22:  node:events:497  throw er; // Unhandled 'error' event   Error: listen EADDRINUSE ... (process crashes)
```

So in Express 5, **always check the argument**: `app.listen(port, (err) => { if (err) throw err; log('ready'); })`. In Express 4 the callback runs only on success and an unhandled `'error'` event crashes the process, which at least is loud.

### Serialization alone

```js
// ser.mjs: JSON.stringify vs the serializer Fastify compiles from a schema, and the cost of Express's default ETag
import fjs from 'fast-json-stringify';
import etag from 'etag';
const list = { items: Array.from({ length: 200 }, (_, i) => ({ id: i + 1, sku: `SKU-${String(i + 1).padStart(5, '0')}`, name: `Product ${i + 1}`, priceMinor: 1000 + i, onHand: i % 37, updatedAt: '2026-12-01T10:00:00.000Z' })), nextCursor: null };
const item = { type: 'object', properties: { id: { type: 'integer' }, sku: { type: 'string' }, name: { type: 'string' }, priceMinor: { type: 'integer' }, onHand: { type: 'integer' }, updatedAt: { type: 'string' } } };
const stringify = fjs({ type: 'object', properties: { items: { type: 'array', items: item }, nextCursor: { type: ['string', 'null'] } } });
const withSecret = { items: list.items.map((x) => ({ ...x, passwordHash: 'argon2id$...' })), nextCursor: null };
function bench(label, fn) {
  for (let i = 0; i < 2000; i++) fn();
  const n = 20000; const t = process.hrtime.bigint();
  for (let i = 0; i < n; i++) fn();
  console.log(label.padEnd(40), (Number(process.hrtime.bigint() - t) / 1000 / n).toFixed(1).padStart(6), 'µs');
}
const s = JSON.stringify(list);
console.log('body bytes', Buffer.byteLength(s), 'same output:', stringify(list) === s);
bench('JSON.stringify', () => JSON.stringify(list));
bench('fast-json-stringify (schema)', () => stringify(list));
bench('weak ETag of the body (sha1)', () => etag(s, { weak: true }));
bench('Buffer.from(body)', () => Buffer.from(s, 'utf8'));
console.log('passwordHash in output: schema', stringify(withSecret).includes('passwordHash'), '| JSON.stringify', JSON.stringify(withSecret).includes('passwordHash'));
```

```text
body bytes 23553 same output: true
JSON.stringify                             41.0 µs
fast-json-stringify (schema)               37.4 µs
weak ETag of the body (sha1)               12.3 µs
Buffer.from(body)                          10.3 µs
passwordHash in output: schema false | JSON.stringify true
```

`fast-json-stringify` and `etag` are installed with Fastify and Express respectively; for this script add them to your scratch `package.json` explicitly (`npm i fast-json-stringify etag`).

## Build (20 min)

**Goal:** measure what Stockroom's own middleware and routing cost per request, fix what is cheap to fix, and build one Fastify endpoint over the same service to compare frameworks on a real route.

**Steps**

1. **A timing wrapper.** Add `scripts/perf/mw-timing.ts` exporting `timed(name, middleware)` and `report()`. `timed` records the synchronous time from entering the middleware until it calls `next()` (or returns, if it ended the response). It is for diagnosis only: never in the production build.
2. **The middleware table.** Add `scripts/perf/mw-cost.ts`. It builds the app through `createApp(deps)` (Day 73) with in-memory fakes for the repositories, but with every global middleware wrapped in `timed()`. Easiest: give `createApp` an optional `wrap?: (name, mw) => mw` that defaults to the identity, and pass `timed` from the script. Drive `GET /health/live` and `GET /v1/products` 20,000 times each with `light-my-request` (`npm i -D light-my-request`) after 3,000 warm-up calls, then print the whole-request time and `report()`.
3. **The "added" column.** For each global middleware, run the script once with that middleware removed (an env var `SKIP=helmet` read by the script and passed into `createApp`) and record the difference. Put both columns in `docs/perf/framework.md`, with the order of your middleware.
4. **Cheap fixes.** Apply what the table justifies, and record the before/after per request:
   - `express.json()` and `cookie-parser` mounted only on the routers that read a body or a cookie;
   - rejection middleware (rate limit, auth) before body parsing on the routes that have both;
   - `app.set('etag', false)` **if** every route that needs a validator sets its own `ETag` (products do, from `version`, Day 34/52); check that `GET /v1/products/:id` still answers `304` to `If-None-Match`;
   - `pino-http` with `autoLogging.ignore` for `/health/*` and `/metrics` (Day 78), and no per-request serializers that copy bodies;
   - routers mounted by prefix: no flat list of all routes on `app`.
5. **`app.listen` error.** Make `server.ts` handle the Express 5 listen callback's error argument (exit non-zero with a logged reason on `EADDRINUSE`).
6. **The Fastify comparison endpoint.** In `experiments/fastify-products/server.ts`, a Fastify 5 server on port 3001 that serves `GET /v1/products` by calling **the same** `ProductsService` (constructed with the same Prisma repository) as the Express route, with a JSON Schema for the query (`limit` 1–100, `cursor` string) and a **response schema** listing exactly the public product fields. `npm i fastify` in Stockroom; nothing else in `src/` changes. If your service layer depends on Express types, that is a layering bug (Day 32) to fix first.
7. **Compare on the real route.** Run both servers against the same database, `npx autocannon -c 20 -d 20` on each, and record requests per second, p50/p99 and server CPU per request (use the `cpuProbe` from today's Code, behind `PERF_PROBE=1`). Also run `GET /health/live` on both. Write the conclusion in `docs/perf/framework.md`: how much of a database-backed request is the framework, and whether a switch would be worth it for Stockroom.

**Acceptance criteria**

```bash
node --import tsx scripts/perf/mw-cost.ts          # prints "whole request" for both routes and one row per global middleware (µs/call)
SKIP=helmet node --import tsx scripts/perf/mw-cost.ts   # whole request drops by roughly the helmet row (or more: headers are written later)
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/products/1 -H "Authorization: Bearer $TOKEN" -H "If-None-Match: $(curl -s -D - -o /dev/null localhost:3000/v1/products/1 -H "Authorization: Bearer $TOKEN" | grep -i '^etag' | cut -d' ' -f2 | tr -d '\r')"   # 304: your own ETag still works
PORT=3000 node --import tsx src/server.ts          # while another process holds 3000: exits with code 1 and logs EADDRINUSE, never "listening"
curl -s "localhost:3001/v1/products?limit=2" -H "Authorization: Bearer $TOKEN" | jq '.items | length'   # 2, same items as the Express route
diff <(curl -s "localhost:3000/v1/products?limit=5" -H "Authorization: Bearer $TOKEN" | jq -S .) <(curl -s "localhost:3001/v1/products?limit=5" -H "Authorization: Bearer $TOKEN" | jq -S .)   # no output
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3001/v1/products?limit=500"    # 400 from the Fastify query schema
grep -c -i "cpu per request" docs/perf/framework.md                                 # at least 1
```

The Fastify endpoint has to authenticate too. Reuse the token verification function from your identity module (not the Express middleware) in an `onRequest` hook; if that is hard, your auth logic is tangled with Express and Day 114 will untangle it.

<details>
<summary>Solution notes</summary>

**`scripts/perf/mw-timing.ts`** (tested on an Express 5.3 app with the six middleware of Experiment 1: whole request ~140 µs in process; self time per call pino-http ~15 µs, helmet ~7, cookie-parser ~5.5, express.json ~4, compression ~3, cors ~2.8):

```ts
// mw-timing.ts: wrap each middleware to measure the synchronous time it spends before it calls next().
// That is the CPU a middleware adds to every request that passes it (async work after an await is not counted).
import type { RequestHandler } from 'express';

export interface Timing { name: string; calls: number; totalNs: bigint }
export const timings = new Map<string, Timing>();

export function timed(name: string, mw: RequestHandler): RequestHandler {
  const t: Timing = { name, calls: 0, totalNs: 0n };
  timings.set(name, t);
  return (req, res, next) => {
    const start = process.hrtime.bigint();
    let stopped = false;
    const stop = () => { if (!stopped) { stopped = true; t.calls++; t.totalNs += process.hrtime.bigint() - start; } };
    try {
      mw(req, res, (err?: unknown) => { stop(); next(err as Error | undefined); });
    } finally {
      stop();                                   // the middleware ended the response itself, or returned before next()
    }
  };
}

export function report(): string {
  const rows = [...timings.values()].filter((t) => t.calls > 0).sort((a, b) => Number(b.totalNs - a.totalNs));
  return rows.map((t) => `${t.name.padEnd(24)} ${(Number(t.totalNs) / t.calls / 1000).toFixed(2).padStart(7)} µs/call  (${t.calls} calls)`).join('\n');
}
```

Note the limits: the wrapper stops the clock when `next()` is **called**, which in Express runs the rest of the stack synchronously inside that call; that is why `stop()` runs before `next()`. Work a middleware schedules for later (`res.on('finish')`, wrapped `res.end`) is not counted, which is exactly why step 3 measures the "added" column.

**`createApp` with a wrapper**, the only change to the app:

```ts
type Wrap = (name: string, mw: RequestHandler) => RequestHandler;
export function createApp(deps: AppDeps, opts: { wrap?: Wrap; skip?: ReadonlySet<string> } = {}) {
  const wrap = opts.wrap ?? ((_n, mw) => mw);
  const use = (name: string, mw: RequestHandler) => { if (!opts.skip?.has(name)) app.use(wrap(name, mw)); };
  const app = express();
  app.disable('x-powered-by');
  use('request-id', requestId());
  use('pino-http', httpLogger);
  use('helmet', helmet());
  // ... the rest, each with a name
  return app;
}
```

**Expected findings.** Logging and helmet are the largest rows; a no-op-sized middleware (request id) is under 1 µs. Moving `express.json()` off the GET routes saves a few microseconds per GET; the biggest structural saving comes if any routes were registered flat on `app`. On a database-backed list, expect the Express and Fastify numbers to be **close** in requests per second (both limited by the pool and the database, Day 100) and different in server CPU per request; on `/health/live` expect a 2–3× difference in CPU per request. If you find that, the documented conclusion is "the framework is not Stockroom's bottleneck; the database is", which is the most common real outcome.

**`experiments/fastify-products/server.ts` sketch** (check the type provider and option names against your Fastify version):

```ts
import Fastify from 'fastify';
import { buildDeps } from '../../src/deps.js';              // the same composition as the Express app
import { verifyAccessToken } from '../../src/modules/identity/tokens.js';

const deps = await buildDeps();
const app = Fastify({ logger: { level: 'info' } });

app.addHook('onRequest', async (req, reply) => {
  const header = req.headers.authorization ?? '';
  const user = header.startsWith('Bearer ') ? await verifyAccessToken(header.slice(7)).catch(() => null) : null;
  if (!user) return reply.code(401).send({ error: { code: 'UNAUTHENTICATED', message: 'Missing or invalid token', details: null } });
});

const product = {
  type: 'object',
  properties: { id: { type: 'integer' }, sku: { type: 'string' }, name: { type: 'string' }, priceMinor: { type: 'integer' }, onHand: { type: 'integer' }, updatedAt: { type: 'string' } },
};
app.get('/v1/products', {
  schema: {
    querystring: { type: 'object', properties: { limit: { type: 'integer', minimum: 1, maximum: 100, default: 20 }, cursor: { type: 'string' } }, additionalProperties: false },
    response: { 200: { type: 'object', properties: { items: { type: 'array', items: product }, nextCursor: { type: ['string', 'null'] } } } },
  },
}, async (req) => {
  const q = req.query as { limit: number; cursor?: string };
  return deps.products.list({ limit: q.limit, cursor: q.cursor });
});

const address = await app.listen({ port: 3001, host: '0.0.0.0' });
app.log.info({ address }, 'fastify comparison server listening');
```

- Fastify's default Ajv settings **strip** unknown properties instead of rejecting them: with `additionalProperties: false` on the querystring, `?limit=5` gave 200, `?limit=500` and `?limit=abc` gave 400, but `?other=1` gave **200** with `other` removed (Fastify 5.12; the defaults in `@fastify/ajv-compiler` 4.0.9 are `removeAdditional: true`, `useDefaults: true`, `coerceTypes: 'array'`). Stockroom's Zod schemas reject unknown keys with `.strict()` (Day 31); if you want the same in Fastify, configure the Ajv options, and know that this is one more behaviour a switch changes.
- Fastify's default validation error is a 400 with its own body shape, for example `{"statusCode":400,"code":"FST_ERR_VALIDATION","error":"Bad Request","message":"querystring/limit must be <= 100"}`, not Stockroom's error shape (Day 25). Either accept it for the experiment, or add `app.setErrorHandler` that maps validation errors to `{ error: { code: 'VALIDATION_ERROR', ... } }`. That mapping is a real cost of a framework switch: every error shape, header and edge case your clients depend on has to be reproduced and tested.
- Dates: `JSON.stringify` writes a `Date` as an ISO string, and a `type: 'string'` field in a response schema wrote the same (`"2026-12-01T10:00:00.000Z"`) in my test; still check with the `diff` acceptance line. A nullable column needs `type: ['string', 'null']` (an `integer` field given `null` wrote `0`). A `bigint` field throws in `JSON.stringify` and must be converted explicitly in both.
- A response schema **drops** any field not listed. If the Express route returns more fields than the schema lists, the `diff` shows it: decide which is right, and remember that this is what protects you from leaking a new column.

</details>

## Pitfalls

- **Benchmarking hello-world and generalising.** The framework is a fixed cost per request; on a route that waits 3 ms for a database it is a small part of latency and usually irrelevant to throughput.
- **Reading requests per second on a laptop as the framework's speed.** It includes the load generator, the kernel and the scheduler. Measure CPU per request, in process and on the wire, on the platform you deploy to.
- **One long benchmark process for many configurations.** Later configurations inherit a grown heap and a different JIT state; my first single-process run had the same Express route at 45 µs at the start and 112 µs later.
- **A stale server on the benchmark port.** Combined with Express 5's `app.listen` callback receiving the error, a benchmark measures the wrong process and prints plausible numbers.
- **Global middleware for a few routes**: body parsers on GETs, cookie parsing on an API that reads one cookie, CORS on internal routes.
- **Expensive middleware before the cheap rejections**: parsing and decompressing bodies of requests you are about to refuse with 401 or 429.
- **Hundreds of routes in one flat router**, with the hottest one last.
- **Default ETag hashing of every large response** when no client sends `If-None-Match`, or when you already set your own `ETag`.
- **Reading `req.query` repeatedly in Express 5** (it re-parses each time) instead of validating it once.
- **Assuming a response schema makes Fastify faster for your data.** Measure; the guaranteed benefit is the field allowlist.
- **Schemas that coerce silently.** An `integer` response field turns `null` into `0` and `1.7` into `1`; a querystring with `additionalProperties: false` drops unknown keys instead of rejecting them under Fastify's default Ajv options.
- **Migrating frameworks to fix a database or serialization problem.** The profile decides, not the benchmark charts on a framework's home page.
- **A framework switch that silently changes behaviour**: error body shapes, 404 vs 405, trailing slashes and case sensitivity (Day 75), query parsing, header casing and order. Contract tests (Day 75) are the safety net.

## Interview corner

**1. [J] What does an Express middleware cost, and does the order matter for performance?**
A middleware that does nothing is a function call plus a `next()` that continues the router's walk, about 0.2 µs per request in my measurement. What costs is what middleware does: request logging, security headers, body parsing, compression. Order matters because Express runs the stack in sequence: put cheap rejections (rate limit, authentication) before expensive work (parsing a large body), and mount body and cookie parsers only on the routes that need them.
*Follow-up: how would you find which middleware is expensive?* A CPU profile under load (Day 95), or measure each one: per-request cost with and without it, in process, because a middleware also does work later (logging on `finish`, a wrapped `res.end`) that a timer around `next()` misses.

**2. [J] What does `res.json()` do besides `JSON.stringify`?**
It applies the app's `json replacer` and `json spaces`, sets `Content-Type: application/json`, and `res.send` then computes `Content-Length` and, by default, a weak `ETag` (a SHA-1 of the body), and answers `304` if the request's `If-None-Match` matches. For a 23 KB body the default ETag cost about 25 µs per response here, so `app.set('etag', false)` is worth it when you set your own validators.
*Follow-up: what happens if you call `res.json` twice?* The second call fails with "Cannot set headers after they are sent" (`ERR_HTTP_HEADERS_SENT`), because the first already wrote the response (Day 18).

**3. [M] Why does Express get slower as you add routes, and Fastify does not?**
Express's router is an ordered list: for each request it tests the layers in order with each route's compiled regular expression until one matches, so the cost grows with the number of layers before the match (in my run, 1,000 flat routes added about 230 µs per request). Fastify uses `find-my-way`, a radix tree built once at start-up; the lookup follows the path's characters, so its cost depends on the path length, not the route count (18–19 µs with 0 or 1,000 routes). In Express the fix is to mount routers by prefix: the same 1,000 routes in ten prefixed routers cost almost nothing extra.
*Follow-up: does route order change behaviour as well as speed?* Yes: the first matching route wins, so a parameterised route registered before a literal one (`/products/:id` before `/products/search`) captures it.

**4. [M] Is Fastify faster than Express? By how much, and when does it matter?**
On a trivial route, yes: in process Fastify added about 2 µs over a bare handler and Express 5 about 35 µs; on the wire on my machine, 84 vs 240 µs of server CPU per request, so about a 2.8× higher ceiling per core. With a 23 KB JSON body the gap narrowed to about 2×. For a database-backed route, the latency is the query and the throughput is the pool, so both frameworks hit the same ceiling. It matters for services that are CPU-bound on cheap routes (gateways, proxies, caches) and when you pay per core.
*Follow-up: where does Fastify's speed come from?* Doing work once at start-up: the radix router, schemas compiled into validators and serializers, hooks arranged per route; Express decides most things per request by walking its list.

**5. [M] A teammate wants to add a response schema to every Fastify route "for speed". What do you say?**
Measure it for our payloads: in my test the compiled serializer was 9 % faster alone and the route was not faster end to end. But I would still want the schemas, for a different reason: the compiled serializer only writes the fields in the schema, so a new column such as `passwordHash` cannot leak into a response by accident. The cost is keeping the schemas in step with the data, which contract tests catch.
*Follow-up: what does it do with a field of the wrong type?* It coerces, sometimes silently wrongly. With fast-json-stringify 7.4 and an `integer` field: `"12"` became `12`, `1.7` became `1` (truncated), `null` became `0`, and `"abc"` threw `The value "abc" cannot be converted to an integer`; a `string` field given `5` wrote `"5"`. So a nullable column needs `type: ['integer', 'null']`, and money must never be typed as `integer` if it can arrive as a decimal.

**6. [S] Your Express service's p99 is high and CPU is at 90 %. Walk through how you decide whether to switch to Fastify.**
First establish that the CPU is the framework and not my code: a CPU profile under realistic load. If the top self-time entries are JSON serialization, a regex, a sync crypto call or logging, a framework switch would not help: fix those (cache the serialized response, cheaper logging, offload CPU, Day 94). If the router walk, middleware and `res.send` are a large share, try the cheap fixes: prefix routers, narrower middleware, ETag off where we have our own, and measure again. Only if the framework's own code is still a top cost, on routes that do little else, and the service is CPU-bound and costly to scale out, is a switch worth it, and then for that service, with contract tests to prove identical behaviour (errors, headers, edge cases), behind a gradual rollout.
*Follow-up: what does the switch cost that benchmarks do not show?* Rewriting middleware as hooks or plugins (or running them through a compatibility layer that gives back part of the gain), a different error and validation model, the team's familiarity, and every undocumented behaviour clients rely on.

**7. [S] How would you make a large Express app's per-request overhead predictable as it grows?**
Structure: one router per module mounted by prefix, so matching stays cheap and local. Middleware placement as a rule: global only for what every request needs (request id, logging, security headers), everything else per router. A budget test in CI: an in-process benchmark of a few representative routes with a threshold on µs per request, run on a fixed runner, so a new global middleware or a flat route table shows up as a failure rather than as a slow decline. Plus production metrics of CPU per request (CPU seconds divided by requests) per instance.
*Follow-up: why not simply watch p99 in production?* p99 moves with the database, the traffic mix and the neighbours; CPU per request of a fixed route moves with your code, which is what you want to catch at review time.

**8. [S] What changed in Express 5 that matters in production, apart from async errors?**
Path syntax (no regular expressions in paths, so no ReDoS from route patterns; named wildcards), `req.query` as a re-parsing getter with a simpler default parser, `req.body` undefined without a body, `res.status` validating its argument, removed methods, and `app.listen`'s callback receiving errors: if you ignore the argument, a port conflict looks like a successful start. Performance was not the goal: a trivial route was about 15 % slower than on Express 4 in my measurement.
*Follow-up: how do you upgrade safely?* Run the test suite against both versions, grep for the removed APIs and path patterns, and treat the behaviour changes as a migration with contract tests (Day 26).

## In a real codebase

This repository's pipeline is in [src/app.ts](../../../../src/app.ts): three global middleware (`cors`, the pino-http `requestLogger`, `express.json()`), then the admin and diagnostics routers, then everything else as `app.use('/api', auth, router)`. [src/routes.ts](../../../../src/routes.ts) mounts one router per module by prefix (`/analytics`, `/funds`, `/managers`, …), so a request walks a handful of prefix layers and then one module's routes: the structure Experiment 2 found cheap. Two notes in today's terms. `express.json()` runs on every request although almost all routes are GETs that read no body; it is a few microseconds each and not worth a change on its own, but it is the pattern to avoid as the app grows. And `/analytics/seba-report` is mounted **before** `/analytics` on purpose: the first match wins, so the more specific prefix has to come first. The real per-request cost in this service is not the framework: CLAUDE.md §12 records that serializing the large brokerage history export is one synchronous step of up to about 0.2 s, and the analytics responses are large DTOs built from memoized data and serialized on every request. That is serialization (Experiment 3), and the fixes from today apply there (cache the serialized body for the memoized default requests, or stream it), not a framework change. I read these files and did not run the service.

## Further reading

- Express, "Production best practices: performance and reliability": https://expressjs.com/en/advanced/best-practice-performance.html
- Fastify documentation, Lifecycle and Hooks, and Validation and Serialization: https://fastify.dev/docs/latest/Reference/Lifecycle/ and https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/
- Node.js documentation, `process.cpuUsage()`: https://nodejs.org/api/process.html#processcpuusagepreviousvalue

Next: [Day 104: Load shedding, timeout budgets, 503 + Retry-After](day-104-load-shedding-timeout-budgets.md)
