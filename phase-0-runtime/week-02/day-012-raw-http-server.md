# Day 12: The raw `http` module: routing and body parsing by hand

**Day 12 · Phase 0: The server runtime · Week 2 · Level: Junior**

## Goal

By the end of today you can:

- describe exactly what Node hands your code for each request (`IncomingMessage`) and what you must do to answer it (`ServerResponse`);
- build a small router (method + path pattern + parameters, 404 vs 405) and a JSON body parser from nothing;
- explain what a web framework adds, because you will have written the core of one.

## Recall (10 min)

1. (Yesterday) Why do you write a file to a temporary name and rename it, instead of writing the target directly?
2. (Two days ago) How do you read a request body safely, and what does the size limit protect against?
3. (A week ago, Day 5) What is the order of `process.nextTick`, a promise `then` and `setImmediate` inside an I/O callback?

<details>
<summary>Answers</summary>

1. A crash in the middle of `writeFile` leaves a truncated file. Rename within a filesystem is atomic, so readers see either the whole old file or the whole new one.
2. Collect the chunks as buffers with a running byte count, reject early if `Content-Length` is too big, stop and answer 413 when the received bytes exceed the limit, join, decode once, parse. The limit protects memory: without it a client can send an unbounded body.
3. `nextTick`, then the promise callback, then `setImmediate`.

</details>

## Concept (25 min)

### What the `http` module gives you

```ts
import http from 'node:http';

const server = http.createServer((req, res) => {
  // req: http.IncomingMessage (a Readable stream)
  // res: http.ServerResponse  (a Writable stream)
});
server.listen(3000);
```

The callback is a listener of the server's `'request'` event (Day 8). Node has already done the heavy lifting: accepted the TCP connection, parsed the request line and the headers with a fast C parser (llhttp), and decided where the body ends. You receive:

**`req` (`IncomingMessage`)**

| Property | Meaning |
| -------- | ------- |
| `req.method` | `'GET'`, `'POST'`, ... (upper case) |
| `req.url` | The request target as sent: path **and query string**, e.g. `/products?limit=5`. No scheme or host |
| `req.headers` | Object of lower-cased header names to strings (arrays for `set-cookie`) |
| `req.httpVersion` | `'1.1'` |
| `req.socket` | The underlying `net.Socket`: `remoteAddress`, `remotePort`, `encrypted` |
| the stream itself | The body, as `Buffer` chunks, consumed once |

**`res` (`ServerResponse`)**

| Member | Meaning |
| ------ | ------- |
| `res.statusCode` / `res.statusMessage` | Set before headers are sent (default 200) |
| `res.setHeader(name, value)` | Queue a header; can be changed until the headers are sent |
| `res.writeHead(status, headers)` | Send the status line and headers now |
| `res.write(chunk)` | Send part of the body (switches to chunked encoding if no `Content-Length`) |
| `res.end([data])` | Send the final data and finish the response |
| `res.headersSent` | `true` once the status line and headers went out |
| `res.writableEnded` / `res.writableFinished` | The response has been ended / fully flushed |

**Your obligations**, which a framework hides from you:

1. **Respond exactly once.** Every code path must end the response, and none may end it twice. A request that never gets `res.end()` hangs until a timeout. Writing after `end()` throws `ERR_STREAM_WRITE_AFTER_END`; setting headers after they were sent throws `ERR_HTTP_HEADERS_SENT`.
2. **Handle errors.** An exception in a plain synchronous handler is an uncaught exception (the process crashes). A rejected promise from an `async` handler is an unhandled rejection (Day 13). Node does not catch either for you and does not send a 500.
3. **Choose the status, headers and body yourself**, including `Content-Type` and `Content-Length`.
4. **Consume or discard the request body**, or the connection may stall for the next request.

### Parsing the URL

`req.url` is a string like `/products/7?limit=5&sort=name`. Parse it with the WHATWG `URL` class, giving a fixed dummy base because the URL has no origin:

```ts
const url = new URL(req.url ?? '/', 'http://localhost');
url.pathname;                    // '/products/7'
url.searchParams.get('limit');   // '5'
url.searchParams.getAll('tag');  // for ?tag=a&tag=b
```

Do **not** build the base from `req.headers.host`: it is client-controlled, and an invalid `Host` would make `new URL` throw. Percent-encoding is decoded for you in `searchParams`, but **not** in `pathname`: `/products/a%20b` stays encoded, and you decode path segments yourself with `decodeURIComponent`, which throws `URIError` on malformed sequences like `%E0%A4%A`, a request that must become a 400, not a crash.

### Routing

A **router** maps `(method, path)` to a handler and extracts **path parameters** (`/products/:id`). The idea: compile each pattern to a regular expression once, then test requests against the list.

```text
'/products/:id'  →  /^\/products\/([^/]+)$/   with keys ['id']
```

Behavior a correct router has:

- **404 vs 405.** If *no* pattern matches the path, answer `404`. If a pattern matches the path but not the method, answer `405 Method Not Allowed` with an `Allow` header listing the methods that exist for that path (Day 2).
- **HEAD** is GET without a body. Node already omits the body of a response to a HEAD request, so routing HEAD to the GET handler is enough.
- **Trailing slashes and case.** `/products/` and `/products` are different paths unless you decide otherwise. Choose a rule and apply it (Express treats them as the same by default, and is case-insensitive; Day 16).
- **Order matters** when patterns overlap (`/products/new` vs `/products/:id`): the first match wins, so put specific routes first.
- **Matching is a linear scan** in this simple design. That is fine for dozens of routes; Express does the same (Day 117), while some frameworks use a radix tree to make lookup independent of the route count (Day 103).

### Parsing a JSON body

You did the hard parts on Day 9: collect `Buffer` chunks with a limit, check `Content-Type`, decode as UTF-8 once, `JSON.parse`, map failures to 400, 413 or 415. Today it becomes a method on the request context, `ctx.json()`, which parses lazily (only handlers that need a body pay for it) and caches nothing, because the body can be read only once.

### Handlers as functions that return replies

Writing `res.writeHead(...); res.end(...)` in every handler repeats the same code and invites double responses. A cleaner shape: a handler **returns** a description of the reply (`{ status, body, headers }`) or throws an `HttpError`, and **one** function turns that into bytes on the socket. That single exit point is what makes "respond exactly once" enforceable:

```text
request → router → handler → Reply | thrown HttpError → sendReply(res, …) → bytes
                                           ↓
                         unknown error → log it, send generic 500
```

This is, almost literally, the structure of an Express application plus its error-handling middleware.

### Server-level events and settings

- `server.on('clientError', (err, socket) => …)`: the client sent a malformed HTTP message. The default handler writes `400 Bad Request` and closes the socket; keep it unless you have a reason.
- `server.keepAliveTimeout` (default 5 s): how long an idle keep-alive connection stays open. Must be **longer** than the load balancer's idle timeout (Day 83).
- `server.headersTimeout`, `server.requestTimeout` (default 300 s in Node 18+): how long a client may take to send headers / the whole request. They defend against slow-client attacks (Day 67).
- `server.maxHeadersCount`, and the header size limit from Day 3.
- `server.listen(port, host?)`: with no host Node listens on all interfaces; pass `'127.0.0.1'` to accept local connections only.

## Code

A small router and server, complete and runnable. Files go in `src/`.

`src/lib/http-error.ts` (move `HttpError` out of Day 9's `body.ts` into this file and make `body.ts` import it from here, so that exactly one class exists and `instanceof` checks work):

```ts
export class HttpError extends Error {
  constructor(
    readonly status: number,
    readonly code: string,
    message: string,
    readonly details?: unknown,
  ) {
    super(message);
    this.name = 'HttpError';
  }
}
```

`src/lib/router.ts`:

```ts
import type { IncomingMessage, ServerResponse } from 'node:http';

import { readJson } from '../body.js';
import { HttpError } from './http-error.js';

export interface Context {
  readonly req: IncomingMessage;
  readonly url: URL;
  readonly params: Readonly<Record<string, string>>;
  json(): Promise<unknown>;
}

export interface Reply {
  status: number;
  body?: unknown;
  headers?: Record<string, string>;
}

export type Handler = (ctx: Context) => Reply | Promise<Reply>;

interface Route {
  method: string;
  path: string;
  pattern: RegExp;
  keys: string[];
  handler: Handler;
}

const BODY_LIMIT_BYTES = 16 * 1024;

function compile(path: string): { pattern: RegExp; keys: string[] } {
  const keys: string[] = [];
  const source = path
    .split('/')
    .map((segment) => {
      if (segment.startsWith(':')) {
        keys.push(segment.slice(1));
        return '([^/]+)';
      }
      return segment.replace(/[.*+?^${}()|[\]\\]/g, '\\$&'); // escape regex characters in literal segments
    })
    .join('/');
  return { pattern: new RegExp(`^${source}$`), keys };
}

function decodeParam(value: string): string {
  try {
    return decodeURIComponent(value);
  } catch {
    throw new HttpError(400, 'BAD_PATH', 'Malformed percent-encoding in the path');
  }
}

export class Router {
  private readonly routes: Route[] = [];

  add(method: string, path: string, handler: Handler): this {
    const { pattern, keys } = compile(path);
    this.routes.push({ method: method.toUpperCase(), path, pattern, keys, handler });
    return this;
  }

  get(path: string, handler: Handler): this { return this.add('GET', path, handler); }
  post(path: string, handler: Handler): this { return this.add('POST', path, handler); }
  put(path: string, handler: Handler): this { return this.add('PUT', path, handler); }
  patch(path: string, handler: Handler): this { return this.add('PATCH', path, handler); }
  delete(path: string, handler: Handler): this { return this.add('DELETE', path, handler); }

  /** Resolves a request to a Reply. Throws HttpError for 404/405/400. */
  async dispatch(req: IncomingMessage): Promise<Reply> {
    let url: URL;
    try {
      url = new URL(req.url ?? '/', 'http://localhost');
    } catch {
      throw new HttpError(400, 'BAD_URL', 'Malformed request target');
    }

    const method = req.method === 'HEAD' ? 'GET' : (req.method ?? 'GET');
    const allowed = new Set<string>();

    for (const route of this.routes) {
      const match = route.pattern.exec(url.pathname);
      if (!match) continue;
      allowed.add(route.method);
      if (route.method !== method) continue;

      const params: Record<string, string> = {};
      route.keys.forEach((key, i) => {
        params[key] = decodeParam(match[i + 1] ?? '');
      });
      const ctx: Context = { req, url, params, json: () => readJson(req, { limitBytes: BODY_LIMIT_BYTES }) };
      return route.handler(ctx);
    }

    if (allowed.size > 0) {
      const allow = [...allowed, ...(allowed.has('GET') ? ['HEAD'] : [])].sort().join(', ');
      throw new HttpError(405, 'METHOD_NOT_ALLOWED', `Method ${method} not allowed here`, { allow });
    }
    throw new HttpError(404, 'NOT_FOUND', `No route for ${req.method} ${url.pathname}`);
  }
}

export function sendReply(res: ServerResponse, reply: Reply): void {
  if (res.headersSent) return; // never respond twice
  const payload = reply.body === undefined ? undefined : JSON.stringify(reply.body);
  const headers: Record<string, string | number> = { ...reply.headers };
  if (payload !== undefined) {
    headers['Content-Type'] = 'application/json; charset=utf-8';
    headers['Content-Length'] = Buffer.byteLength(payload);
  }
  res.writeHead(reply.status, headers);
  res.end(payload);
}

export function errorReply(err: unknown): Reply {
  if (err instanceof HttpError) {
    const headers = err.status === 405 && typeof (err.details as { allow?: string })?.allow === 'string'
      ? { Allow: (err.details as { allow: string }).allow }
      : undefined;
    return {
      status: err.status,
      body: { error: { code: err.code, message: err.message } },
      ...(headers ? { headers } : {}),
    };
  }
  console.error('unhandled error', err);                                   // log the detail ...
  return { status: 500, body: { error: { code: 'INTERNAL_ERROR', message: 'Internal server error' } } }; // ... hide it from the client
}
```

`src/server.ts` (the relevant part):

```ts
import http from 'node:http';

import { errorReply, Router, sendReply } from './lib/router.js';

const router = new Router()
  .get('/health', () => ({ status: 200, body: { status: 'ok' } }))
  .get('/echo/:word', (ctx) => ({ status: 200, body: { word: ctx.params.word, query: Object.fromEntries(ctx.url.searchParams) } }))
  .post('/echo', async (ctx) => ({ status: 201, body: { received: await ctx.json() } }));

const server = http.createServer(async (req, res) => {
  try {
    sendReply(res, await router.dispatch(req));
  } catch (err) {
    sendReply(res, errorReply(err));
  }
});

server.listen(3000, () => console.log('listening on :3000'));
```

Try it:

```bash
curl -s localhost:3000/health
# {"status":"ok"}

curl -s "localhost:3000/echo/a%20b?x=1&y=2"
# {"word":"a b","query":{"x":"1","y":"2"}}

curl -si -X DELETE localhost:3000/health | head -n 3
# HTTP/1.1 405 Method Not Allowed
# Allow: GET, HEAD
# Content-Type: application/json; charset=utf-8

curl -s -X POST localhost:3000/echo -H 'Content-Type: application/json' -d '{"a":1}'
# {"received":{"a":1}}

curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/echo/%E0%A4%A
# 400

curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/nope
# 404
```

Spend a minute on `dispatch`: it is a loop over routes with a regular expression each, the same shape as Express's router (Day 117), without middleware and without sub-routers.

## Build (20 min)

**Goal:** products CRUD on the raw `http` module with correct status codes, using your router.

**Steps**

1. Move the router code above into the lab (`src/lib/router.ts`, `src/lib/http-error.ts`). Keep `readJson` from Day 9.
2. Evolve `ProductStore` into a CRUD store: a `Product` is `{ id, sku, name, priceMinor, onHand }`. Methods: `list()`, `get(id)`, `create(input)` (throws `HttpError(409, 'DUPLICATE_SKU', …)` if the SKU exists), `update(id, input)`, `remove(id)`. IDs are auto-incrementing integers. Keep `adjustStock` and the `'stock-changed'` event.
3. Write a manual validator `parseProductInput(body: unknown, { partial }: { partial: boolean })` that returns a typed object or throws `HttpError(422, 'VALIDATION_ERROR', …, details)` listing every failing field: `sku` (non-empty string, at most 40 characters), `name` (non-empty string, at most 200), `priceMinor` (integer >= 0). In `partial` mode (PATCH) fields are optional but at least one must be present. (Day 31 replaces this with Zod; writing it by hand once shows you what Zod saves.)
4. Register the routes:

   | Route | Success | Errors |
   | ----- | ------- | ------ |
   | `GET /products` | 200 list; optional `?q=` filter on name or sku | |
   | `POST /products` | 201 + `Location: /products/<id>` + the product | 400/415 (body), 409 duplicate SKU, 422 |
   | `GET /products/:id` | 200 | 400 if `:id` is not a positive integer, 404 |
   | `PUT /products/:id` | 200 full replacement (all fields required) | 404, 409, 422 |
   | `PATCH /products/:id` | 200 partial update | 404, 409, 422 |
   | `DELETE /products/:id` | 204, no body | 404 |
   | `GET /health` | 200 | |

5. Keep the Day 8 and 11 routes (`stock`, `wait-change`) working: they now also go through the router (a handler that must respond later, like `wait-change`, needs access to `res`; add `res` to `Context` for this single use, or leave that route as a special case before routing, and note which you chose).

**Acceptance criteria**

```bash
curl -si -X POST localhost:3000/products -H 'Content-Type: application/json' \
  -d '{"sku":"BOLT-9","name":"Bolt M9","priceMinor":150}'
# HTTP/1.1 201 Created ... Location: /products/3 ... {"id":3,"sku":"BOLT-9",...}

curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products -H 'Content-Type: application/json' \
  -d '{"sku":"BOLT-9","name":"again","priceMinor":1}'
# 409

curl -s -X POST localhost:3000/products -H 'Content-Type: application/json' -d '{"sku":"","priceMinor":-5}'
# {"error":{"code":"VALIDATION_ERROR","message":"...","details":[{"field":"sku",...},{"field":"name",...},{"field":"priceMinor",...}]}}   (HTTP 422)

curl -s -o /dev/null -w '%{http_code}\n' -X PATCH localhost:3000/products/3 -H 'Content-Type: application/json' -d '{"priceMinor":175}'   # 200
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE localhost:3000/products/3     # 204
curl -s -o /dev/null -w '%{http_code}\n' -X DELETE localhost:3000/products/3     # 404
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products/abc             # 400
curl -si -X PUT localhost:3000/products | grep -i '^allow'                       # Allow: GET, HEAD, POST
curl -s -I localhost:3000/products | head -n 1                                    # HTTP/1.1 200 OK (HEAD works, no body)
curl -s localhost:3000/products?q=bolt                                            # filtered list
```

<details>
<summary>Solution</summary>

`src/product-store.ts` (full replacement):

```ts
import { EventEmitter } from 'node:events';

import { HttpError } from './lib/http-error.js';

export interface Product {
  id: number;
  sku: string;
  name: string;
  priceMinor: number;
  onHand: number;
}

export type ProductInput = Pick<Product, 'sku' | 'name' | 'priceMinor'>;

export class InsufficientStockError extends Error {
  constructor(readonly productId: number) {
    super(`Not enough stock for product ${productId}`);
    this.name = 'InsufficientStockError';
  }
}

interface StoreEvents {
  'stock-changed': [id: number, onHand: number];
}

export class ProductStore extends EventEmitter<StoreEvents> {
  private readonly items = new Map<number, Product>();
  private nextId = 1;

  constructor() {
    super();
    this.create({ sku: 'BOLT-1', name: 'Bolt', priceMinor: 125 });
    this.create({ sku: 'NUT-1', name: 'Nut', priceMinor: 40 });
  }

  list(q?: string): Product[] {
    const all = [...this.items.values()];
    if (!q) return all;
    const needle = q.toLowerCase();
    return all.filter((p) => p.sku.toLowerCase().includes(needle) || p.name.toLowerCase().includes(needle));
  }

  get(id: number): Product | undefined {
    return this.items.get(id);
  }

  private assertSkuFree(sku: string, exceptId?: number): void {
    for (const p of this.items.values()) {
      if (p.sku === sku && p.id !== exceptId) {
        throw new HttpError(409, 'DUPLICATE_SKU', `SKU ${sku} already exists`);
      }
    }
  }

  create(input: ProductInput): Product {
    this.assertSkuFree(input.sku);
    const product: Product = { id: this.nextId++, ...input, onHand: 0 };
    this.items.set(product.id, product);
    return product;
  }

  update(id: number, patch: Partial<ProductInput>): Product | undefined {
    const current = this.items.get(id);
    if (!current) return undefined;
    if (patch.sku !== undefined) this.assertSkuFree(patch.sku, id);
    const next: Product = { ...current, ...patch };
    this.items.set(id, next);
    return next;
  }

  remove(id: number): boolean {
    return this.items.delete(id);
  }

  adjustStock(id: number, delta: number): Product | undefined {
    const item = this.items.get(id);
    if (!item) return undefined;
    if (item.onHand + delta < 0) throw new InsufficientStockError(id);
    item.onHand += delta;
    this.emit('stock-changed', id, item.onHand);
    return item;
  }
}
```

`src/validation.ts`:

```ts
import { HttpError } from './lib/http-error.js';
import type { ProductInput } from './product-store.js';

interface FieldError {
  field: string;
  message: string;
}

export function parseProductInput(body: unknown, { partial }: { partial: boolean }): Partial<ProductInput> {
  if (typeof body !== 'object' || body === null || Array.isArray(body)) {
    throw new HttpError(422, 'VALIDATION_ERROR', 'Body must be a JSON object');
  }
  const input = body as Record<string, unknown>;
  const errors: FieldError[] = [];
  const out: Partial<ProductInput> = {};

  const text = (field: 'sku' | 'name', max: number): void => {
    const value = input[field];
    if (value === undefined && partial) return;
    if (typeof value !== 'string' || value.trim() === '' || value.length > max) {
      errors.push({ field, message: `must be a non-empty string of at most ${max} characters` });
    } else {
      out[field] = value;
    }
  };

  text('sku', 40);
  text('name', 200);

  const price = input.priceMinor;
  if (!(price === undefined && partial)) {
    if (typeof price !== 'number' || !Number.isInteger(price) || price < 0) {
      errors.push({ field: 'priceMinor', message: 'must be an integer >= 0' });
    } else {
      out.priceMinor = price;
    }
  }

  if (partial && errors.length === 0 && Object.keys(out).length === 0) {
    errors.push({ field: '*', message: 'at least one of sku, name, priceMinor is required' });
  }
  if (errors.length > 0) throw new HttpError(422, 'VALIDATION_ERROR', 'Validation failed', errors);
  return out;
}

export function parseId(raw: string | undefined): number {
  const id = Number(raw);
  if (!Number.isInteger(id) || id <= 0) throw new HttpError(400, 'BAD_ID', 'id must be a positive integer');
  return id;
}
```

Routes (in `src/server.ts` or `src/routes.ts`):

```ts
const router = new Router()
  .get('/health', () => ({ status: 200, body: { status: 'ok' } }))
  .get('/products', (ctx) => ({ status: 200, body: store.list(ctx.url.searchParams.get('q') ?? undefined) }))
  .post('/products', async (ctx) => {
    const input = parseProductInput(await ctx.json(), { partial: false }) as ProductInput;
    const product = store.create(input);
    return { status: 201, headers: { Location: `/products/${product.id}` }, body: product };
  })
  .get('/products/:id', (ctx) => {
    const product = store.get(parseId(ctx.params.id));
    if (!product) throw new HttpError(404, 'PRODUCT_NOT_FOUND', 'Product not found');
    return { status: 200, body: product };
  })
  .put('/products/:id', async (ctx) => {
    const input = parseProductInput(await ctx.json(), { partial: false }) as ProductInput;
    const product = store.update(parseId(ctx.params.id), input);
    if (!product) throw new HttpError(404, 'PRODUCT_NOT_FOUND', 'Product not found');
    return { status: 200, body: product };
  })
  .patch('/products/:id', async (ctx) => {
    const patch = parseProductInput(await ctx.json(), { partial: true });
    const product = store.update(parseId(ctx.params.id), patch);
    if (!product) throw new HttpError(404, 'PRODUCT_NOT_FOUND', 'Product not found');
    return { status: 200, body: product };
  })
  .delete('/products/:id', (ctx) => {
    if (!store.remove(parseId(ctx.params.id))) throw new HttpError(404, 'PRODUCT_NOT_FOUND', 'Product not found');
    return { status: 204 };
  });
```

Notes: (1) a `Reply` without `body` produces no `Content-Length` header, so for 204 Node sends none (correct). (2) `PUT` here replaces `sku`, `name` and `priceMinor`, and leaves `onHand` alone because stock is changed only through stock movements (a design point from Day 29). (3) The `wait-change` route needs the `res` object to respond later; simplest is to handle `/products/:id/wait-change` before the router in the server callback, as a documented special case. Express makes this unnecessary: every handler gets `res`.

</details>

## Pitfalls

- **Responding twice.** A `return` forgotten after `res.end()`, or an `if` whose `else` also responds. The single exit point (`sendReply`) with a `headersSent` guard prevents it.
- **No response at all.** A branch that returns without ending the response leaves the request hanging until the client or server times out.
- **Unhandled errors in async handlers.** With `http.createServer(async (req, res) => …)` a throw becomes an unhandled rejection, not a response. Wrap the dispatch in `try`/`catch` (Express 5 does it for you).
- **`decodeURIComponent` without a `try`.** A malformed escape crashes the handler; one `GET /%E0%A4%A` can become a 500.
- **Building the URL base from the `Host` header.** Attacker-controlled; may throw or poison links.
- **Treating `req.url` as a path.** It includes the query string.
- **Routes in the wrong order.** A generic `/products/:id` registered before `/products/export` swallows the specific one.
- **404 for a wrong method** (it should be 405 with `Allow`).
- **Not draining the request body** on an early error response: the unread body can block the next request on a keep-alive connection. Consume or discard it (`req.resume()`).
- **Mutating shared in-memory state without a plan for concurrency.** Safe here because one thread runs one handler at a time and the operations are synchronous; it stops being safe once you `await` between reading and writing (Day 41, the lost-update problem).

## Interview corner

**1. [J] What does a request handler on the raw `http` module have to do?**
Read what it needs from `req` (method, URL, headers, body), decide the status code and headers, and end the response exactly once with `res.end()`. It must also handle errors itself, because Node does not turn an exception into a response.
*Follow-up: what happens if it forgets to call `res.end()`?* The client waits until a timeout; the connection and resources stay tied up.

**2. [J] How do you get query parameters in plain Node?**
Parse `req.url` with the `URL` class and use `url.searchParams`, for example `new URL(req.url, 'http://localhost').searchParams.get('limit')`. Values are strings, so numbers need parsing and validation.
*Follow-up: why a fixed base URL?* `req.url` contains only the path and query. Using the `Host` header as the base would let a client influence the result and can throw on an invalid host.

**3. [J] What is the difference between 404 and 405 in a router?**
404 means no route matches the path; 405 means the path exists but not for this method, and the response must include an `Allow` header listing the methods that do exist.
*Follow-up: which method does `OPTIONS` return?* It can answer with `Allow` (and CORS headers when relevant) without hitting the business handler.

**4. [M] What does a web framework like Express add over the raw `http` module?**
Routing with parameters and sub-routers, a middleware pipeline (ordered functions that can handle, modify or reject requests), body parsers, helpers for responses (`res.json`, `res.status`, `res.redirect`), centralized error handling, static file serving, content negotiation and a large ecosystem of middleware. It is a thin layer: the same `req` and `res` objects, extended.
*Follow-up: what does it not add?* Validation, persistence, authentication, structure; those are application choices.

**5. [M] How would you make a hand-written router handle thousands of routes efficiently?**
A linear regex scan is O(routes) per request. For large route tables use a prefix tree (radix tree) keyed by path segments, with static segments checked before parameters, so lookup cost depends on the path length, not the number of routes. Some frameworks do this by default (Fastify's router); Express scans linearly but real apps rarely have enough routes for it to matter relative to I/O.
*Follow-up: when would you actually optimize it?* Only after profiling shows routing in the hot path; first suspects are middleware and serialization.

**6. [M] How do you avoid sending two responses for one request?**
Give each handler a single exit: return a reply object or throw, and have one function send it, guarded by `res.headersSent`. Avoid calling `res.end()` from nested callbacks; with `async`/`await` use `return` after each response, and make error handling central.
*Follow-up: what error appears when you do respond twice?* `ERR_HTTP_HEADERS_SENT` when setting headers or writing a status after the headers went out, or `ERR_STREAM_WRITE_AFTER_END` when writing after `end()`.

**7. [S] Why is mutating an in-memory `Map` from request handlers safe in one Node process but unsafe once you scale out or add `await`?**
Within one process, JavaScript runs one callback at a time, so synchronous read-modify-write sequences cannot interleave. Once the sequence spans an `await` (a query, a file write), another request can run in between, so a check followed by a write can use stale data, which is a race condition with no threads involved. Across multiple processes or instances the state is not shared at all, so each instance has its own copy. State that must be consistent belongs in a database with transactions or atomic operations (Weeks 6 and 7).
*Follow-up: give an example in Stockroom.* Two orders each read `onHand = 1`, await a save, then both decrement and succeed: oversell. The fix is an atomic conditional update in the database.

**8. [S] You are asked to expose a Node service directly to the internet without a reverse proxy. What do you need to handle that a proxy normally would?**
TLS termination and certificate renewal, HTTP/2 or 3 if wanted, request and header timeouts and size limits against slow-client attacks (`requestTimeout`, `headersTimeout`, `maxHeaderSize`), connection limits, graceful handling of malformed requests (`clientError`), compression, static file offload, rate limiting, IP forwarding semantics, DDoS absorption and request buffering. Most of that is better done by a proxy or a load balancer, which is why Node services usually sit behind one and trust it only for the forwarded headers it sets.
*Follow-up: what then must the app still do?* Everything about its own correctness: validation, authorization, its own limits as defense in depth, and graceful shutdown on `SIGTERM`.

## In a real codebase

[src/app.ts](../../../../src/app.ts) is the Express equivalent of the hand-written pipeline above. Compare the two. `app.use('/api', auth, router)` mounts a router under a path prefix with an authentication step in front, which is your `dispatch` loop plus an ordered list of steps; `app.use(notFound)` is your final `throw new HttpError(404, …)`; and `app.use(errorHandler)` (see [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts)) is your `errorReply` plus the `try`/`catch` around `dispatch`, the single exit that turns thrown errors into JSON replies. The 404 in [src/middlewares/not-found.ts](../../../../src/middlewares/not-found.ts) throws an `AppError` instead of writing a response, exactly the "throw, do not respond" style you used today. What Express gives for free, and you wrote by hand: path parameters, JSON parsing (`express.json()` in `app.ts`), `res.json`, method-aware routing, and, in Express 5, catching errors thrown or rejected from async handlers so that `async` controllers need no `try`/`catch` of their own.

## Further reading

- Node.js docs, `http`: https://nodejs.org/api/http.html
- MDN, URL API: https://developer.mozilla.org/en-US/docs/Web/API/URL
- RFC 9110, section on 405 and `Allow`: https://www.rfc-editor.org/rfc/rfc9110#name-405-method-not-allowed
