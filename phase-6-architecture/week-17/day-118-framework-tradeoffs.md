# Day 118: Express vs Fastify vs NestJS vs Koa vs Hono: trade-offs

**Day 118 · Phase 6: Architecture · Week 17 · Level: Senior**

## Goal

By the end of today you can:

- describe what each of the five frameworks decides for you (middleware model, request and response objects, validation and serialization, structure and DI, runtimes) and where each one's costs show up;
- compare them on the same two routes with numbers you measured (throughput, server CPU per request) and with the behaviours that differ (errors, 404s, validation, post-processing);
- choose a framework for a given team and system, write that choice as an ADR, and plan a migration without a rewrite, because the business code does not depend on the framework (Day 114).

## Recall (10 min)

1. (Day 117) How does Express decide whether a middleware is an error handler, and what breaks that?
2. (Day 113) Why does wiring a DI container "by type" fail under `tsx`?
3. (Day 103) Why is server CPU time per request a better framework comparison than requests per second on a laptop?

<details>
<summary>Answers</summary>

1. By `fn.length`: exactly four declared parameters. A default value on a parameter (`next = noop`, length 3) or a `(...args)` wrapper (length 0) makes it a normal middleware that error mode skips.
2. TypeScript types do not exist at run time. Containers that inject "by type" read the constructor parameter types from `design:paramtypes` metadata, which the compiler writes only with `emitDecoratorMetadata`. `tsc` and SWC emit it; esbuild, and therefore `tsx`, do not, so the injected value is `undefined`.
3. On one machine, throughput depends on the load generator, the kernel and the scheduler as much as on the server and moves by large factors between runs. CPU per request is a property of the server's code: it bounds throughput per core (1 / CPU time) and is stable between runs.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows (16 logical processors), with Express 5.3.0, Fastify 5.12.9, Koa 3.3.0, Hono 5.0.2 with `@hono/node-server` 2.1.11, and NestJS 12.6.3 on its Express adapter. Each server ran in its own process; autocannon ran in another on the same machine, 50 connections, 3 s warm-up and 10 s measured, two rounds. Numbers on your machine will differ; compare the ratios.

### What a framework decides for you

Every Node HTTP framework sits on `node:http` (or, for Hono, on the Web-standard `Request`/`Response` objects that it adapts to Node). They differ in a handful of decisions, and those decisions are what you compare:

| Decision | Express | Fastify | Koa | Hono | NestJS |
| -------- | ------- | ------- | --- | ---- | ------ |
| Middleware model | linear chain, `next()` | lifecycle **hooks** + encapsulated **plugins** | async **onion**, `await next()` | onion, `await next()` | guards, pipes, interceptors, filters around controllers |
| Request/response | Node's objects + methods on their prototypes | its own `request`/`reply` wrapping Node's | one `ctx` wrapping Node's | Web `Request` / `Response` (`c.req`, `c.json`) | the underlying platform's (Express or Fastify) |
| Routing | linear stack of layers | radix tree (`find-my-way`) | none in core (`@koa/router`) | its own routers (trie / regexp based) | decorators, compiled to the platform's router |
| Validation | none built in (you add Zod) | JSON Schema via Ajv, per route | none | validators per route (Zod via middleware) | pipes (`ValidationPipe` + class-validator) |
| Serialization | `JSON.stringify` | compiled from the **response schema** (`fast-json-stringify`) | `JSON.stringify` | `JSON.stringify` | the platform's |
| Structure / DI | none | plugins and decorators on the instance | none | none | modules + a DI container |
| Logging | none (pino-http) | pino built in | none | none (middleware) | its own logger |
| Runtimes | Node | Node | Node | Node, Bun, Deno, Cloudflare Workers and other edge runtimes | Node |
| Test injection | supertest / light-my-request | built-in `inject()` | supertest | `app.request()` | `@nestjs/testing` |

### Express

Minimal and unopinionated: a router, a middleware chain and helpers on `req`/`res` (Day 117). Its strength is the **ecosystem and familiarity**: almost every Node developer knows it, and almost every HTTP-related package has an Express middleware. Express 5 removed the oldest complaint, by forwarding rejected promises to the error handler. What it does not give you: validation, typed requests, response shaping, structure. You add those (Zod, Day 31; the layering of Days 32 and 114). It is also the slowest of the four light frameworks on CPU per request (about 155 µs here, about 4× Fastify), which matters only for services whose routes are cheap and whose cost is CPU.

### Fastify

Designed around performance and **schemas**. A route declares JSON Schemas for params, query, body, headers and responses. Ajv compiles the validators, and `fast-json-stringify` compiles a serializer from the response schema. Two consequences the measurements show:

- **The response schema is also a filter.** A handler that returns a user object with `passwordHash` sends only the properties listed in the schema; without a schema the hash goes out (verified below). It is an output-shaping defence for free, and it also means a field you forgot to add to the schema silently disappears from responses.
- **Errors have their own paths.** Schema validation fails before your handler with `statusCode: 400`, `code: 'FST_ERR_VALIDATION'` and `validation`/`validationContext` on the error. My shared error mapper turned anything it did not know into a 500, so `/products/abc` returned **500** on Fastify: a custom `setErrorHandler` must keep `error.statusCode` for client errors (or test `error.validation`).

Its architecture is **hooks** (`onRequest`, `preParsing`, `preValidation`, `preHandler`, `preSerialization`, `onSend`, `onResponse`, `onError`) plus **encapsulated plugins**: a plugin registered in one context does not leak hooks or decorators into its siblings, so each module can have its own auth hook. Logging (pino) and `inject()` are built in. The costs: more concepts than Express (plugins, encapsulation, `fastify-plugin` to break encapsulation on purpose), and Express middleware needs a compatibility plugin (`@fastify/express` or `@fastify/middie`, Day 103).

### Koa

Written by the people who started Express, as a smaller core built on `async` functions. Middleware is an **onion**: `await next()` runs everything downstream, and the code after it runs on the way back out. That makes post-processing natural. The `X-Response-Time` middleware in the experiment is three lines in Koa, while Express needs to hook `res.end` or listen for `finish`. Errors are caught by a `try/catch` around `await next()` in an outer middleware. Koa ships **no router, no body parser and no static files**: you assemble them (`@koa/router`, `@koa/bodyparser`), which is the point and the cost. It measured about 48 µs per request with a hand-written route match. Since Express 5 handles async errors, Koa's main advantage today is the onion model and its small core.

### Hono

Built on **Web standards**: handlers receive a context with a Web `Request` and return a Web `Response`. The same app runs on Cloudflare Workers, Deno, Bun and Node. On Node it runs through `@hono/node-server`, which builds a `Request` from Node's `IncomingMessage` and writes the `Response` back to `ServerResponse`. That translation is why Hono measured about **85 µs** per request on Node, between Express and Fastify, although Hono's own router is very fast; on runtimes that are natively Web-standard, the translation does not exist. Choose it for **edge and multi-runtime** deployments, or when the same code must run in a Worker and in Node. Note the engine requirement: Hono 5 declares `node >= 22.12.0`.

### NestJS

Not a router but an **application framework** on top of one: Express by default, Fastify through `@nestjs/platform-fastify`. It gives a decorator-driven structure: modules, a DI container (Day 113), controllers with decorators, pipes for validation and transformation, guards for authorization, interceptors around handlers, exception filters, and first-party integrations for queues, GraphQL, WebSockets, microservice transports and OpenAPI generation. For a large team it removes many decisions and makes services look alike. The costs:

- **CPU**: Nest on Express measured about 185 µs per request against Express's 155 µs, about 20 % more for the same work. On the Fastify adapter the gap to raw Fastify is the comparison to make (not measured here).
- **Decorator metadata.** Injection by type needs `emitDecoratorMetadata`. Under `tsx` the controller's service was `undefined` and every request failed with 500 (measured below; Nest 12.6 also prints a clear warning naming tsx and esbuild). Compiled with `tsc`, the metadata exists and it works; with `@Inject(ProductsService)` it works under `tsx` too.
- **Indirection and lock-in**: behaviour lives in decorators and the container, the framework's lifecycle owns your code, and leaving Nest later is a larger change than leaving Express.

### The measurement

The same two routes in all five: `GET /products/:id` (an async "service" that throws a typed not-found error) and `GET /boom` (throws), one shared error-to-body mapper, and an `X-Response-Time` header added the idiomatic way in each. Behaviour first:

- Express, Hono and Nest pass `abc` to the service, which looks up `NaN` and answers 404. Fastify's schema rejects it before the handler, and Koa's hand-written regex does not match, so it falls through to Koa's default 404. Neither is wrong; the difference is **where validation lives**.
- Every framework has a **different default 404**: Express an HTML page, Fastify JSON `{"message":"Route GET:/nope not found",...}`, Koa and Hono plain text, Nest (through my filter) my shape. A not-found handler of your own is part of "one error body shape everywhere" in all five.
- Fastify's `/products/abc` returned 500 because of the error-handler mistake described above.

Throughput and CPU on the happy path: Fastify ≈ 38 µs per request, Koa ≈ 48, Hono on Node ≈ 85, Express ≈ 155, Nest on Express ≈ 185. The ordering matches Day 103's Express-vs-Fastify measurement; the absolute numbers differ because the routes and the run differ.

**Put the numbers in proportion.** A route that runs a 3 ms query and serializes a page of products spends its latency in the database and its throughput in the pool (Day 103, Day 100). There, 120 µs of framework CPU is a few percent of the request, and switching frameworks changes nothing users notice. The framework's cost dominates only for cheap, CPU-bound routes at high volume: gateways, proxies, auth checks, cache hits.

### Choosing

| Situation | A sound default | Why |
| --------- | --------------- | --- |
| An existing Express codebase that works | **Stay on Express 5**; optimise measured hot spots (Day 103) | a rewrite buys nothing users see; risk and cost are real |
| A new JSON API where CPU per request matters (high volume, cheap routes) or schemas are wanted anyway | **Fastify** | 3–4× less framework CPU; validation, serialization, OpenAPI from schemas; encapsulation |
| A large organisation wanting one structure across many services and teams | **NestJS** (consider the Fastify adapter) | conventions, DI, integrations; pay with indirection and lock-in |
| Edge functions, Workers, or one codebase across Node, Bun and Deno | **Hono** | Web-standard API; tiny; on Node only, it has no special advantage |
| A small service whose authors want a minimal async core and the onion model | **Koa** | small and composable; fewer batteries, smaller ecosystem today |

The criteria to say out loud in an interview: the team's experience, the ecosystem you need (auth, metrics, tracing integrations), what the workload's bottleneck really is (measure), maintenance and release cadence of the project, runtime targets, and **the cost of switching later**, which depends on your architecture more than on the framework.

### Switching without a rewrite

Day 114's architecture is what makes a framework choice reversible. If routes only parse input, call use cases and map results, then moving one endpoint to Fastify means writing a new adapter (a Fastify route with schemas) over the **same** use case, running both side by side behind the gateway, comparing responses, and moving traffic route by route. The Build does exactly that for two routes. A codebase whose services take `req` and call `res` cannot do this; its "framework migration" is a rewrite.

### Express 4 vs 5

The comparison changed with Express 5. Express 4's biggest gap was async error handling: a rejected promise hung the request unless you wrapped every handler. That gap was a main argument for Koa and for Fastify. Express 5 closed it. Express 4's routing (path-to-regexp 0.1.x, case-insensitive regular expressions, `*` and `?` in paths) also differed from Express 5's stricter syntax, which matters when you port routes to Fastify's `find-my-way` or Hono's router: their path syntaxes differ from both Express versions.

## Code (20 min)

Install (in a scratch folder, not in Stockroom): `npm i express fastify koa hono @hono/node-server @nestjs/core @nestjs/common @nestjs/platform-express reflect-metadata rxjs autocannon` and `npm i -D typescript tsx @types/node @types/express @types/koa`. Koa, Hono and NestJS are used only in this experiment; Stockroom adds only Fastify (Day 103). The `tsconfig.json` needs `experimentalDecorators` and `emitDecoratorMetadata` for the NestJS part, and `allowImportingTsExtensions` for the `.ts` imports.

```ts
// servers.ts: the same two routes in five frameworks. GET /products/:id -> 200 JSON or 404 in Stockroom's error shape;
// every app also adds X-Response-Time and turns an unexpected throw into a 500 with the same shape.
import 'reflect-metadata';
import http from 'node:http';
import express from 'express';
import Fastify from 'fastify';
import Koa from 'koa';
import { Hono } from 'hono';
import { serve } from '@hono/node-server';
import { Controller, Get, Inject, Injectable, Module, Param, Catch, HttpException } from '@nestjs/common';
import type { ArgumentsHost, ExceptionFilter } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';

const PRODUCTS = new Map([[1, { id: 1, sku: 'A-1', name: 'Bolt', priceMinor: 120, onHand: 5 }]]);
class NotFound extends Error { code = 'PRODUCT_NOT_FOUND'; status = 404; }
async function findProduct(id: number) {           // the "service": async, throws a typed error
  const p = PRODUCTS.get(id);
  if (!p) throw new NotFound(`Product ${id} not found`);
  return p;
}
const errorBody = (e: unknown) => e instanceof NotFound
  ? { status: 404, body: { error: { code: e.code, message: e.message, details: null } } }
  : { status: 500, body: { error: { code: 'INTERNAL', message: 'Internal error', details: null } } };
const ms = (t: bigint) => `${(Number(process.hrtime.bigint() - t) / 1e6).toFixed(3)}ms`;

export async function start(fw: string, port: number): Promise<() => Promise<void>> {
  if (fw === 'express') {
    const app = express();
    app.disable('x-powered-by'); app.set('etag', false);
    app.use((_req, res, next) => {
      const t = process.hrtime.bigint();
      const end = res.end.bind(res);                       // Express has no "after the handler" hook: wrap res.end
      res.end = ((...a: Parameters<typeof res.end>) => { if (!res.headersSent) res.setHeader('x-response-time', ms(t)); return end(...a); }) as typeof res.end;
      next();
    });
    app.get('/products/:id', async (req, res) => { res.json(await findProduct(Number(req.params.id))); });
    app.get('/boom', async () => { throw new Error('boom'); });
    app.use((err: unknown, _req: express.Request, res: express.Response, _next: express.NextFunction) => { const { status, body } = errorBody(err); res.status(status).json(body); });
    const s = app.listen(port); await new Promise((r) => s.once('listening', r));
    return () => new Promise((r) => s.close(() => r()));
  }
  if (fw === 'fastify') {
    const app = Fastify();
    app.addHook('onRequest', async (req) => { (req as any).t0 = process.hrtime.bigint(); });
    app.addHook('onSend', async (req, reply) => { reply.header('x-response-time', ms((req as any).t0)); });
    app.get('/products/:id', {
      schema: {
        params: { type: 'object', properties: { id: { type: 'integer' } }, required: ['id'] },
        response: { 200: { type: 'object', properties: { id: { type: 'integer' }, sku: { type: 'string' }, name: { type: 'string' }, priceMinor: { type: 'integer' }, onHand: { type: 'integer' } } } },
      },
    }, async (req) => findProduct((req.params as { id: number }).id));
    app.get('/boom', async () => { throw new Error('boom'); });
    app.setErrorHandler((err, _req, reply) => { const { status, body } = errorBody(err); reply.status(status).send(body); });
    await app.listen({ port, host: '127.0.0.1' });
    return () => app.close();
  }
  if (fw === 'koa') {
    const app = new Koa();
    app.use(async (ctx, next) => {                         // the onion: code after `await next()` runs on the way out
      const t = process.hrtime.bigint();
      try { await next(); } catch (e) { const { status, body } = errorBody(e); ctx.status = status; ctx.body = body; }
      ctx.set('x-response-time', ms(t));
    });
    app.use(async (ctx) => {                               // Koa has no router in core: match by hand (or @koa/router)
      const m = /^\/products\/(\d+)$/.exec(ctx.path);
      if (ctx.method === 'GET' && m) { ctx.body = await findProduct(Number(m[1])); return; }
      if (ctx.method === 'GET' && ctx.path === '/boom') throw new Error('boom');
    });
    const s = http.createServer(app.callback()).listen(port); await new Promise((r) => s.once('listening', r));
    return () => new Promise((r) => s.close(() => r()));
  }
  if (fw === 'hono') {
    const app = new Hono();
    app.use(async (c, next) => { const t = process.hrtime.bigint(); await next(); c.header('x-response-time', ms(t)); });
    app.get('/products/:id', async (c) => c.json(await findProduct(Number(c.req.param('id')))));
    app.get('/boom', async () => { throw new Error('boom'); });
    app.onError((err, c) => { const { status, body } = errorBody(err); return c.json(body, status as 404 | 500); });
    const s = serve({ fetch: app.fetch, port, hostname: '127.0.0.1' });
    await new Promise((r) => (s as http.Server).once('listening', r));
    return () => new Promise((r) => s.close(() => r()));
  }
  if (fw === 'nest') {
    @Injectable() class ProductsService { find(id: number) { return findProduct(id); } }
    @Controller() class ProductsController {
      constructor(@Inject(ProductsService) private readonly products: ProductsService) {}
      @Get('products/:id') get(@Param('id') id: string) { return this.products.find(Number(id)); }
      @Get('boom') boom() { throw new Error('boom'); }
    }
    @Catch() class Filter implements ExceptionFilter {
      catch(e: unknown, host: ArgumentsHost) {
        const res = host.switchToHttp().getResponse<express.Response>();
        const { status, body } = e instanceof HttpException ? { status: e.getStatus(), body: { error: { code: 'HTTP', message: e.message, details: null } } } : errorBody(e);
        res.status(status).json(body);
      }
    }
    @Module({ controllers: [ProductsController], providers: [ProductsService] }) class AppModule {}
    const app = await NestFactory.create(AppModule, { logger: false });
    app.useGlobalFilters(new Filter());
    app.use((_req: express.Request, res: express.Response, next: express.NextFunction) => {
      const t = process.hrtime.bigint(); const end = res.end.bind(res);
      res.end = ((...a: Parameters<typeof res.end>) => { if (!res.headersSent) res.setHeader('x-response-time', ms(t)); return end(...a); }) as typeof res.end;
      next();
    });
    await app.listen(port, '127.0.0.1');
    return () => app.close();
  }
  throw new Error(`unknown framework ${fw}`);
}

if (process.argv[1]?.endsWith('servers.ts') && process.argv[2]) {
  await start(process.argv[2], Number(process.argv[3] ?? 3000));
  process.send?.('ready');
}
process.on('message', (m) => { if (m === 'cpu') { const u = process.cpuUsage(); process.send?.({ cpu: u.user + u.system }); } });
```

The behaviour check (`npx tsx behaviour.ts`):

```ts
import { start } from './servers.ts';
let port = 4600;
for (const fw of ['express', 'fastify', 'koa', 'hono', 'nest']) {
  port++;
  const stop = await start(fw, port);
  const out: string[] = [];
  for (const p of ['/products/1', '/products/2', '/products/abc', '/boom', '/nope']) {
    const r = await fetch(`http://127.0.0.1:${port}${p}`);
    const body = (await r.text()).replace(/\s+/g, " ");
    out.push(`${p} ${r.status} ${r.headers.get('x-response-time') ? 'rt' : '--'} ${body.slice(0, 60)}`);
  }
  console.log(`== ${fw}\n  ` + out.join('\n  '));
  await stop();
}
process.exit(0);
```

```text
== express
  /products/1 200 rt {"id":1,"sku":"A-1","name":"Bolt","priceMinor":120,"onHand":
  /products/2 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product 2 no
  /products/abc 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product NaN 
  /boom 500 rt {"error":{"code":"INTERNAL","message":"Internal error","deta
  /nope 404 rt <!DOCTYPE html> <html lang="en"> <head> <meta charset="utf-8
== fastify
  /products/1 200 rt {"id":1,"sku":"A-1","name":"Bolt","priceMinor":120,"onHand":
  /products/2 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product 2 no
  /products/abc 500 rt {"error":{"code":"INTERNAL","message":"Internal error","deta
  /boom 500 rt {"error":{"code":"INTERNAL","message":"Internal error","deta
  /nope 404 rt {"message":"Route GET:/nope not found","error":"Not Found","
== koa
  /products/1 200 rt {"id":1,"sku":"A-1","name":"Bolt","priceMinor":120,"onHand":
  /products/2 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product 2 no
  /products/abc 404 rt Not Found
  /boom 500 rt {"error":{"code":"INTERNAL","message":"Internal error","deta
  /nope 404 rt Not Found
== hono
  /products/1 200 rt {"id":1,"sku":"A-1","name":"Bolt","priceMinor":120,"onHand":
  /products/2 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product 2 no
  /products/abc 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product NaN 
  /boom 500 rt {"error":{"code":"INTERNAL","message":"Internal error","deta
  /nope 404 rt 404 Not Found
== nest
  /products/1 200 rt {"id":1,"sku":"A-1","name":"Bolt","priceMinor":120,"onHand":
  /products/2 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product 2 no
  /products/abc 404 rt {"error":{"code":"PRODUCT_NOT_FOUND","message":"Product NaN 
  /boom 500 rt {"error":{"code":"INTERNAL","message":"Internal error","deta
  /nope 404 rt {"error":{"code":"HTTP","message":"Cannot GET /nope","detail
```

The benchmark (`npx tsx bench.ts`, about 2.5 minutes):

```ts
// bench.ts: each framework in its own process; autocannon here: 50 connections, 3 s warm-up, 10 s measured.
// Reports throughput, latency and the server's CPU time per request (process.cpuUsage over the measured run).
import { fork } from 'node:child_process';
import { fileURLToPath } from 'node:url';
import autocannon from 'autocannon';
const run = (url: string, duration: number) => autocannon({ url, connections: 50, duration });
const serverFile = fileURLToPath(new URL('./servers.ts', import.meta.url));
let port = 4700;
for (const round of [1, 2]) for (const fw of ['express', 'fastify', 'koa', 'hono', 'nest']) {
  port++;
  const child = fork(serverFile, [fw, String(port)], { execArgv: ['--import', 'tsx'] });
  await new Promise((r) => child.once('message', r));
  const cpu = () => new Promise<number>((r) => { child.once('message', (m: any) => r(m.cpu)); child.send('cpu'); });
  const url = `http://127.0.0.1:${port}/products/1`;
  await run(url, 3);
  const c0 = await cpu();
  const res = await run(url, 10);
  const c1 = await cpu();
  console.log(`round ${round} ${fw.padEnd(8)} req/s ${Math.round(res.requests.average).toString().padStart(6)}  server CPU ${((c1 - c0) / res.requests.total).toFixed(0).padStart(4)} µs/req  p50 ${res.latency.p50} ms  p99 ${res.latency.p99} ms  errors ${res.errors + res.non2xx}`);
  child.kill();
}
```

```text
round 1 express  req/s   6822  server CPU  156 µs/req  p50 5 ms  p99 18 ms  errors 0
round 1 fastify  req/s  22186  server CPU   37 µs/req  p50 1 ms  p99 16 ms  errors 0
round 1 koa      req/s  17442  server CPU   47 µs/req  p50 1 ms  p99 16 ms  errors 0
round 1 hono     req/s  10204  server CPU   88 µs/req  p50 3 ms  p99 17 ms  errors 0
round 1 nest     req/s   5815  server CPU  191 µs/req  p50 6 ms  p99 29 ms  errors 0
round 2 express  req/s   6497  server CPU  153 µs/req  p50 5 ms  p99 21 ms  errors 0
round 2 fastify  req/s  20920  server CPU   39 µs/req  p50 1 ms  p99 17 ms  errors 0
round 2 koa      req/s  17062  server CPU   49 µs/req  p50 1 ms  p99 17 ms  errors 0
round 2 hono     req/s  10997  server CPU   82 µs/req  p50 2 ms  p99 17 ms  errors 0
round 2 nest     req/s   5697  server CPU  180 µs/req  p50 6 ms  p99 29 ms  errors 0
```

The response schema as a filter (`npx tsx strip.ts`):

```ts
import Fastify from 'fastify';
const app = Fastify();
const user = { id: 'u1', email: 'a@example.com', role: 'customer', passwordHash: '$argon2id$v=19$...' };
app.get('/with-schema', { schema: { response: { 200: { type: 'object', properties: { id: { type: 'string' }, email: { type: 'string' }, role: { type: 'string' } } } } } }, async () => user);
app.get('/without-schema', async () => user);
for (const u of ['/with-schema', '/without-schema']) { const r = await app.inject({ url: u }); console.log(u.padEnd(16), r.body); }
```

```text
/with-schema     {"id":"u1","email":"a@example.com","role":"customer"}
/without-schema  {"id":"u1","email":"a@example.com","role":"customer","passwordHash":"$argon2id$v=19$..."}
```

NestJS under `tsx` (`nest.ts`, a controller that receives `ProductsService` by type):

```ts
// nest.ts: a NestJS app on the Express adapter; does constructor injection by type work under tsx?
import 'reflect-metadata';
import { Controller, Get, Injectable, Module, Param, ParseIntPipe, NotFoundException } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';

@Injectable()
export class ProductsService {
  private readonly rows = new Map([[1, { id: 1, sku: 'A-1', onHand: 5 }]]);
  find(id: number) { return this.rows.get(id); }
}

@Controller('products')
export class ProductsController {
  constructor(private readonly products: ProductsService) {}
  @Get(':id')
  get(@Param('id', ParseIntPipe) id: number) {
    const p = this.products.find(id);
    if (!p) throw new NotFoundException(`Product ${id} not found`);
    return p;
  }
}

@Module({ controllers: [ProductsController], providers: [ProductsService] })
class AppModule {}

const app = await NestFactory.create(AppModule, { logger: ['error', 'warn'] });
await app.listen(0);
const url = await app.getUrl();
for (const p of ['/products/1', '/products/2', '/products/abc']) {
  const r = await fetch(url.replace('[::1]', '127.0.0.1') + p);
  console.log(p.padEnd(15), r.status, await r.text());
}
console.log('design:paramtypes on ProductsController =', Reflect.getMetadata('design:paramtypes', ProductsController));
await app.close();
```

`npx tsx nest.ts` (colours and stack frames removed):

```text
[Nest] WARN [InjectorLogger] The ProductsController has no decorator metadata, so nothing says what to inject as the argument at index [0], and it will be undefined.

Potential solutions:
- Name the dependency with @Inject(), which needs no metadata:
  constructor(@Inject(SomeService) private readonly someService: SomeService) {}
- Or run the application with a compiler that emits the metadata, such as the Nest CLI, tsc or SWC, with "emitDecoratorMetadata" enabled in tsconfig.json. tsx and esbuild don't emit it.

For more common dependency resolution issues, see: https://docs.nestjs.com/faq/common-errors
[Nest] ERROR [ExceptionsHandler] TypeError: Cannot read properties of undefined (reading 'find')
/products/1     500 {"statusCode":500,"message":"Internal server error"}
[Nest] ERROR [ExceptionsHandler] TypeError: Cannot read properties of undefined (reading 'find')
/products/2     500 {"statusCode":500,"message":"Internal server error"}
/products/abc   400 {"message":"Validation failed (numeric string is expected)","error":"Bad Request","statusCode":400}
design:paramtypes on ProductsController = undefined
```

The same file compiled with `tsc` (`emitDecoratorMetadata: true`) and run with `node dist/nest.js`:

```text
/products/1     200 {"id":1,"sku":"A-1","onHand":5}
/products/2     404 {"message":"Product 2 not found","error":"Not Found","statusCode":404}
/products/abc   400 {"message":"Validation failed (numeric string is expected)","error":"Bad Request","statusCode":400}
design:paramtypes on ProductsController = [ [class ProductsService] ]
```

And under `tsx` again with `constructor(@Inject(ProductsService) private readonly products: ProductsService)`: all three requests answer as in the compiled run, while `design:paramtypes` stays `undefined`. The explicit token makes the metadata unnecessary.

## Build (20 min)

**Goal:** the Fastify server from Day 103 serves two more Stockroom routes, `GET /v1/products/:id` and `POST /v1/orders`, over the **same** use cases as Express; a parity test proves the two adapters answer alike; `docs/adr/004-http-framework.md` records the framework decision.

**Steps**

1. **In `experiments/fastify-products/server.ts`** (Day 103), build the use cases with the Day 113 composition root instead of constructing services by hand. Nothing in `src/modules/*/application` or `domain` may change today: if you need to change them, the Day 114 boundary is leaking.
2. **`GET /v1/products/:id`** with a params schema (`id` integer ≥ 1) and a response schema listing exactly the public product fields; set `ETag` from the product's `version` like the Express route (Day 34).
3. **`POST /v1/orders`** with a body schema equivalent to the Zod schema (1–50 items, `productId` and `quantity` positive integers), the `Idempotency-Key` header required, authentication by an `onRequest` hook that does what the Express `requireAuth` does (Day 111's gateway mode or Day 59's JWT mode), and the use case call.
4. **Errors.** One `setErrorHandler` that: maps the domain errors with the same table as the Express adapter (Day 114); turns `error.validation` into `422 VALIDATION_ERROR` with the Ajv messages in `details`, matching what the Express route returns for a Zod failure; keeps any other `error.statusCode < 500`; logs and hides the rest as 500. A `setNotFoundHandler` returns `404 NOT_FOUND` in Stockroom's error shape.
5. **Parity test** `test/integration/framework-parity.test.ts`: start the Express app and the Fastify app against the same test database (Day 74). For each case, call both and compare status, the `error.code`, and the body minus generated fields (`id`, `createdAt`): an existing product, a missing product, `id=abc`, a valid order, the same order replayed with its key, an order for more stock than exists, a body with 51 items, no `Idempotency-Key`, no token.
6. **The ADR** `docs/adr/004-http-framework.md`: context (team, workload, Day 103 and today's numbers), the options (Express 5, Fastify, NestJS, Koa, Hono), the decision, its consequences, and the trigger that would make you revisit it. The format comes on Day 131; for now keep it to one page.

**Acceptance criteria**

```bash
npx vitest run test/integration/framework-parity.test.ts          # every case: same status and error code from both
curl -s localhost:3001/v1/products/abc | jq .error.code            # "VALIDATION_ERROR" (422), not 500 and not Fastify's default 400 body
curl -s localhost:3001/v1/products/1 -H "Authorization: Bearer $TOKEN" | jq 'keys'   # exactly the public fields
curl -s localhost:3001/nope | jq .error.code                       # "NOT_FOUND"
git diff --stat HEAD~1 -- src/modules/*/application src/modules/*/domain   # empty: the core did not change
```

<details>
<summary>Solution notes</summary>

- **The error handler**:

```ts
// experiments/fastify-products/errors.ts
import type { FastifyError, FastifyReply, FastifyRequest } from 'fastify';
import { mapDomainError } from '../../src/modules/orders/adapters/http-error-map.js';   // the Day 114 table, shared by both adapters

export function errorHandler(err: FastifyError, req: FastifyRequest, reply: FastifyReply) {
  if (err.validation) {
    return reply.status(422).send({ error: { code: 'VALIDATION_ERROR', message: 'Invalid request', details: err.validation.map((v) => ({ path: `${err.validationContext}${v.instancePath}`, message: v.message })) } });
  }
  const mapped = mapDomainError(err);                       // { status, code } or null
  if (mapped) return reply.status(mapped.status).send({ error: { code: mapped.code, message: err.message, details: null } });
  if (err.statusCode && err.statusCode < 500) return reply.status(err.statusCode).send({ error: { code: err.code ?? 'BAD_REQUEST', message: err.message, details: null } });
  req.log.error({ err }, 'unhandled error');
  return reply.status(500).send({ error: { code: 'INTERNAL', message: 'Internal error', details: null } });
}
```

  Moving the Day 114 mapping table into a framework-free function (`mapDomainError(err) → { status, code } | null`) lets both adapters share it; each adapter only writes the response.
- **Parity of validation details**: Zod and Ajv word their messages differently. Compare `error.code` and the set of failing paths, not the messages.
- **Schema vs Zod drift**: two definitions of the same input will drift. Either generate the JSON Schema from the Zod schema (Zod 3 needs a separate package; Zod 4 has `z.toJSONSchema`), or let `openapi.yaml` (Day 34) be the source and test both against it.
- **What the ADR usually concludes for Stockroom**: stay on Express 5. The routes are database-bound (Day 103's arithmetic: a 3 ms query and a pool of 10 cap throughput long before either framework's CPU does; check it against your own Lab 13 report), the team knows Express, and the adapters keep the option open. Revisit if the gateway (Day 111) or a CPU-bound route becomes the measured bottleneck: those are the places Fastify's 3–4× lower CPU per request would pay.

</details>

## Pitfalls

- **Choosing on a hello-world benchmark**: framework CPU is a fixed cost per request that disappears next to a database query.
- **A Fastify error handler that turns validation errors into 500s** (measured: `/products/abc` → 500) or loses `statusCode` on client errors.
- **Forgetting that a Fastify response schema filters**: a field missing from the schema silently disappears from the response.
- **Different default 404 and error bodies** in every framework: without your own handlers, clients see several error shapes.
- **NestJS under `tsx`/esbuild without `@Inject` tokens**: injected dependencies are `undefined` (measured: every request 500).
- **Assuming Hono is fast on Node because it is fast on the edge**: on Node the adapter's Request/Response translation costs CPU (≈ 85 µs vs Fastify's ≈ 38 µs here).
- **Koa without the batteries**: no router, no body parser, no error handler until you add them; and Express middleware does not work in Koa unchanged.
- **Rewriting to change frameworks** instead of adding an adapter over unchanged use cases.
- **Comparing frameworks across different machines or runs** instead of ratios from one run.

## Interview corner

**1. [J] Why is Express still the most common Node framework?**
It is small, stable and familiar, and its ecosystem is the largest: almost every HTTP concern has an Express middleware, and most developers and tutorials use it. Express 5 removed its biggest historical weakness, async error handling. It does not provide validation, structure or schema-based serialization, which you add yourself.
*Follow-up: what is its weakest point today?* CPU per request: on cheap routes it costs several times what Fastify does (about 155 vs 38 µs in my measurement).

**2. [M] What makes Fastify faster than Express?**
A radix-tree router instead of a linear layer walk, serializers compiled from response schemas instead of generic `JSON.stringify`, validators compiled by Ajv, a hook lifecycle designed to avoid per-request allocations, and careful hot-path engineering. In my run Fastify used about 38 µs of server CPU per request against Express's 155 µs. The gain is real for CPU-bound cheap routes and negligible when the database dominates.
*Follow-up: what else does the response schema do?* It filters: properties not in the schema are not sent, which keeps internal fields such as a password hash out of responses, and also silently drops fields you forgot to declare.

**3. [M] Explain Koa's onion model and compare it with Express middleware.**
In Koa, each middleware is an async function that calls `await next()`; everything downstream runs inside that call, and the code after it runs on the way back, so a middleware can measure, modify or catch around the whole rest of the stack with ordinary `try/catch`. In Express the chain is linear: after `next()` returns, downstream work may still be pending, so post-processing uses response events (`finish`) or wrapping `res` methods, and errors use a separate four-argument handler.
*Follow-up: did Express 5 make Express an onion?* No. It forwards rejected promises to error handlers, but `next()` still does not return a promise for the rest of the chain.

**4. [M] When would you choose NestJS, and what does it cost?**
For a large organisation or a big codebase where consistent structure matters more than minimalism: modules, DI, decorators for routing, validation pipes, guards, interceptors and many integrations make services look alike and onboarding easier. Costs: more framework CPU per request (about 20 % over Express in my run), indirection through decorators and the container, build constraints (decorator metadata, which tsx/esbuild do not emit), and lock-in that makes leaving expensive.
*Follow-up: can you get Nest's structure with Fastify's speed?* Partly: Nest runs on a Fastify adapter, which removes Express's cost but keeps Nest's own layers.

**5. [M] What is Hono's niche?**
Web-standard handlers (`Request` in, `Response` out) that run unchanged on Cloudflare Workers, Deno, Bun and Node. It is the natural choice for edge functions and code shared across runtimes. On Node it needs an adapter that translates Node's request and response objects, which costs CPU: in my run it sat between Express and Fastify.
*Follow-up: what breaks when moving Express code to Hono?* Everything that uses Node's `req`/`res` directly (streams, `res.write`, Express middleware); the domain code moves unchanged if it was framework-free.

**6. [S] Your team runs a large Express codebase and someone proposes moving to Fastify for performance. How do you decide?**
Measure first: profile production-like load and see where CPU and latency go (Day 95, Day 103). If routes are database-bound, the framework is a few percent and the move buys nothing users notice. If some routes are CPU-bound and cheap (gateway, auth checks, cache hits) and CPU cost or latency there matters, move **those** routes, not the codebase: with framework-free use cases, write Fastify adapters for them, run both behind the gateway, compare responses with a parity test, and shift traffic gradually. Record it in an ADR with the measured numbers and the trigger for going further.
*Follow-up: what are the migration risks?* Middleware without Fastify equivalents, different defaults (404s, error bodies, body limits, validation status codes), and schema drift between Zod and JSON Schema.

**7. [S] What makes a framework choice reversible?**
Business logic that does not depend on the framework: routes that only parse, call use cases and map results; domain errors without status codes, mapped by a shared table; validation schemas that can be generated or shared; cross-cutting concerns (auth, request ids, tracing) built on platform primitives (headers, `AsyncLocalStorage`, OpenTelemetry) rather than framework-specific objects; and contract or parity tests that run against any adapter. Then a framework change is a new adapter, not a rewrite.
*Follow-up: which concern usually leaks first?* Request context: services that read `req.user` or `res.locals` instead of receiving an actor.

## In a real codebase

This repository's CLAUDE.md pins **Express 5** in its stack table and says not to swap it without asking (§2). The reason is visible in the code: the service sits behind a platform gateway that handles identity (§7), and its heavy routes are database- and cache-bound analytics reads, which spend their time in Prisma queries and in-process memoized loads (§6, «Read-path caching»), not in the router. Today's numbers say a framework change would not move those routes' latency. Where the code does care about CPU on the request path, the fixes are inside the handlers, not in the framework: [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) provides `yielder()` so long loops give the event loop back, and the read path keeps large Prisma reads in batches because Prisma parses a response in one synchronous step. Those are the Day 93/94 techniques, and they would be needed unchanged under Fastify, Koa or Nest.

## Further reading

- Fastify documentation, "Validation and Serialization": https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/
- Koa documentation (the cascading middleware model): https://koajs.com/
- NestJS documentation, "Providers" (injection by type and by token): https://docs.nestjs.com/providers

Next: [Day 119: Review + Lab 15: mini-Express](day-119-review-lab-15.md)
