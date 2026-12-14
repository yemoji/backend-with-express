# Day 18: The `res` object

**Day 18 · Phase 1: Express core · Week 3 · Level: Junior**

## Goal

By the end of today you can:

- choose the right `res` method for each kind of response (`json`, `send`, `status`, `set`, `type`, `location`, `redirect`, `sendStatus`, `end`);
- state the Express 5 behavior of the methods that changed, including the ones that now fail *silently*;
- respond exactly once on every code path, and explain what happens when you do not.

## Recall (10 min)

1. (Yesterday) What does `trust proxy` do, and what happens to `req.ip` if it is `true` on a service reachable by clients?
2. (Two days ago) Which pattern replaces `/:id?` in Express 5, and how do you restrict an id to digits now?
3. (Ten days ago, Day 8) Why must every emitter that can fail have an `'error'` listener?

<details>
<summary>Answers</summary>

1. It tells Express which proxy hops to trust for `X-Forwarded-*`. With `true`, `req.ip` is the leftmost `X-Forwarded-For` entry, which the client controls, so IP-based limits and logs can be forged.
2. `{/:id}` for the optional segment. Regex constraints were removed from patterns; validate with a param callback or a schema and answer 400.
3. Without a listener, an emitted `'error'` is thrown as an uncaught exception and ends the process.

</details>

## Concept (25 min)

### `res` is Node's `ServerResponse`, extended

Everything from Phase 0 still works on `res` (`writeHead`, `write`, `end`, `headersSent`, being a Writable stream you can `pipeline` into). Express adds friendlier methods. Most return `res`, so they chain: `res.status(201).location(url).json(body)`.

| Method | Does |
| ------ | ---- |
| `res.status(code)` | Sets the status code. Chainable. Validates the code |
| `res.json(value)` | Serializes with `JSON.stringify`, sets `Content-Type: application/json; charset=utf-8`, sends |
| `res.send(body)` | Sends a string, Buffer, object or array; chooses `Content-Type` from the body type |
| `res.end([data])` | Node's own: ends the response, no `Content-Type` guessing, no ETag |
| `res.sendStatus(code)` | Sets the code and sends its reason phrase as plain text (`Not Found`) |
| `res.set(name, value)` / `res.header` | Sets a header (or an object of headers) |
| `res.append(name, value)` | Adds a value to a header without replacing |
| `res.type(t)` | Sets `Content-Type` from a short name (`'csv'`, `'json'`) or a full type |
| `res.location(url)` | Sets `Location` |
| `res.redirect([status,] url)` | `Location` plus a 3xx (default 302) and a short body |
| `res.cookie`, `res.clearCookie` | `Set-Cookie` helpers (Day 58) |
| `res.sendFile(absPath)`, `res.download` | Stream a file with correct headers, ranges and ETag |
| `res.format({ … })` | Content negotiation: pick a handler by `Accept`, or 406 |
| `res.vary(field)` | Adds to the `Vary` header |
| `res.locals` | An object that lives for this request, shared by middleware |

### Status codes: `res.status`

```ts
res.status(201).json(product);
res.status(204).end();
```

`res.status` accepts an integer from 100 to 999. Anything else throws `RangeError: Invalid status code: 99. Status code must be greater than 99 and less than 1000.` (verified on Express 5.2.1; in Express 4 an invalid value was passed through to Node). In Express 5 that throw inside a handler goes to the error handler, so a bug like `res.status('ok')` becomes a visible 500 rather than a mangled response.

The default status is 200. You must set another one **before** the call that sends the response: `res.json(x)` sends immediately.

### `res.json`

```ts
res.json({ id: 7, name: 'Bolt' });
```

It runs `JSON.stringify(value)` (honouring the app settings `json replacer` and `json spaces`), sets `Content-Type`, computes `Content-Length` and, through `res.send`, an **ETag**, and sends.

What `JSON.stringify` does to values matters:

| Value | Result |
| ----- | ------ |
| `Date` | ISO 8601 string (`toJSON`) |
| `undefined`, functions, symbols | property omitted (in arrays: `null`) |
| `NaN`, `Infinity` | `null` |
| **`BigInt`** | **throws `TypeError: Do not know how to serialize a BigInt`** (verified: the route returned a 500) |
| `Map`, `Set` | `{}` (no data!) |
| objects with `toJSON()` | its return value |

The BigInt behavior bites real services: Prisma returns `BigInt` for big integer columns, and one such field turns a working endpoint into a 500. Two fixes: convert at the boundary (map the value to a string), or install a replacer once:

```ts
app.set('json replacer', (_key: string, value: unknown) => (typeof value === 'bigint' ? value.toString() : value));
```

### `res.send`: the type depends on the argument

| Argument | `Content-Type` | Body |
| -------- | -------------- | ---- |
| string | `text/html; charset=utf-8` | the string |
| `Buffer` | `application/octet-stream` | the bytes |
| object or array | `application/json` | `JSON.stringify` |
| number, boolean | `application/json` | `404` or `true` as JSON text |

Two Express 5 consequences, both verified and both **silent**:

```ts
res.send(404);           // Express 4: sends status 404.   Express 5: status 200, JSON body "404"
res.json(200, { a: 1 }); // Express 4: status 200 + body.  Express 5: status 200, body "200"; the second argument is ignored
```

If you copy old snippets you get a successful-looking response with the wrong content and no error. Use `res.status(n).json(body)` and `res.sendStatus(n)`. `res.send` with a string is `text/html`: for plain text call `res.type('text')` first, or use `res.json` for JSON.

### 204 and 304 have no body

`res.status(204).json({ x: 1 })` sends a `204` with an **empty body** (Node strips the payload for 204 and 304; verified). Do not rely on it: for no-content responses use `res.status(204).end()` so the intent is clear.

### Redirects

```ts
res.redirect('/products/7');            // 302 Found, Location: /products/7, small text body
res.redirect(301, '/new');              // permanent
res.redirect(303, '/orders/9');         // after a POST: "go and GET this"
```

A redirect is a normal response with a `Location`. An API rarely redirects (it returns 201 + `Location`, or 303/307/308 for moved resources; Day 2). `res.redirect('back')` was removed in Express 5; use `res.redirect(req.get('Referer') ?? '/')` and validate it (an unvalidated redirect target is an **open redirect** vulnerability).

### Setting headers

```ts
res.set('Cache-Control', 'private, max-age=60');
res.set({ 'X-Total-Count': '120', 'Content-Language': 'fa' });
res.append('Link', '</products?page=2>; rel="next"');
res.vary('Accept-Encoding');
res.type('text/csv').attachment('stock.csv');   // Content-Disposition: attachment; filename="stock.csv"
```

Headers must be set **before** the first byte of the body leaves. After `res.json(...)`, `res.send(...)`, `res.end()` or the first `res.write()`, `res.headersSent` is `true` and `res.set` throws `ERR_HTTP_HEADERS_SENT`.

### Automatic ETag and 304

`res.send` and `res.json` compute a weak ETag from the body (the `etag` setting, default `weak`) and, if the request's `If-None-Match` matches and the request is fresh, send `304 Not Modified` with no body. I verified it with curl: the second request with the ETag returned 304. Two details: a request carrying `Cache-Control: no-cache` always gets the full 200 (browsers send it on a forced reload), and the 304 saves bandwidth, not the work of producing the response.

> Verify: the JavaScript `fetch` implementation in Node adds cache-control behavior when a request has `If-None-Match` (per the Fetch specification it behaves as `no-store`), so a conditional request made with `fetch` may get a 200 where `curl` gets a 304. In my test with `fetch` the conditional request returned 200. Use `curl` or `supertest` when testing 304s.

### Responding exactly once

Every request must receive **one** response. The two failure modes:

1. **No response**: a branch that neither responds nor calls `next`. The request hangs until the client or a server timeout gives up.
2. **Two responses**: the second `res.json` throws `ERR_HTTP_HEADERS_SENT` (verified: the client received the first body and the server logged the error). In Express 5 that exception is forwarded to the error middleware, which cannot send another response either, so the connection is simply closed.

The classic way to cause the second one:

```ts
app.get('/products/:id', async (req, res) => {
  const product = await store.get(id);
  if (!product) {
    res.status(404).json({ error: 'not found' });       // responds...
  }                                                      // ...but does not return
  res.json(product);                                     // ...and responds again
});
```

Rules that prevent it:

- Put `return` on every early response: `return res.status(404).json(...)` or respond then `return;`. Decide on one style for the project. In TypeScript with a `void` handler return type, `return res.json(…)` is accepted by Express's types.
- Better: **throw** for failures (`throw new NotFoundError(...)`) and let the central error handler be the only place that sends error responses (Days 24–25). Handlers then respond once, at the end, in the success path.
- Never respond inside a `.then` or event callback if the handler may also respond synchronously.
- Check `res.headersSent` in code that may run after a response started (error handlers: if headers are already sent, you can only `next(err)` to let Express close the connection).

### Streaming and files

`res` is a Writable: `pipeline(readable, res)` streams with backpressure (Day 10). `res.sendFile` streams a file with `Content-Type`, `ETag`, `Last-Modified` and **Range** support, but needs an absolute path (or the `root` option) and must never receive a path built from user input without validation (Day 68).

### `res.format`

```ts
res.format({
  'application/json': () => res.json(products),
  'text/csv': () => res.type('csv').send(toCsv(products)),
  default: () => res.status(406).json({ error: { code: 'NOT_ACCEPTABLE' } }),
});
```

It picks the handler by the client's `Accept` header and adds `Vary: Accept`.

### Choosing status codes per operation (preview)

| Operation | Success | Notes |
| --------- | ------- | ----- |
| `GET /products` | `200` + list | |
| `GET /products/:id` | `200` | 404 if absent |
| `POST /products` | `201` + `Location: /products/<id>` + the created resource | 409 duplicate, 422 invalid |
| `PUT`/`PATCH /products/:id` | `200` + the updated resource | or 204 without a body |
| `DELETE /products/:id` | `204` no body | 404 if absent |
| Accepted for later work | `202` + a status URL | Day 85 |

Day 29 completes this table.

## Code

`src/day18/responses.ts`:

```ts
import express from 'express';

const app = express();
app.set('json replacer', (_key: string, value: unknown) => (typeof value === 'bigint' ? value.toString() : value));

app.get('/created', (_req, res) => {
  res.status(201).location('/products/9').json({ id: 9 });
});

app.get('/gone', (_req, res) => {
  res.status(204).end();
});

app.get('/bigint', (_req, res) => {
  res.json({ totalMinor: 9_007_199_254_740_993n }); // beyond Number.MAX_SAFE_INTEGER, as a string
});

app.get('/csv', (_req, res) => {
  res.type('csv').attachment('stock.csv').send('sku,onHand\nBOLT-1,100\n');
});

app.get('/negotiate', (req, res) => {
  res.format({
    json: () => res.json({ hello: 'world' }),
    text: () => res.type('text').send('hello world'),
    default: () => res.status(406).json({ error: { code: 'NOT_ACCEPTABLE' } }),
  });
});

app.get('/bad-status', (_req, res) => {
  res.status(42 as number).end(); // RangeError → 500 in Express 5
});

app.listen(3000, () => console.log('listening on :3000'));
```

```bash
npx tsx src/day18/responses.ts &

curl -si localhost:3000/created | head -n 8
# HTTP/1.1 201 Created
# Location: /products/9
# Content-Type: application/json; charset=utf-8
# ETag: W/"8-..."
# {"id":9}

curl -si localhost:3000/gone | head -n 3                    # HTTP/1.1 204 No Content (no Content-Length, no body)
curl -s localhost:3000/bigint                               # {"totalMinor":"9007199254740993"}
curl -si localhost:3000/csv | grep -i -E '^(content-type|content-disposition)'
# Content-Type: text/csv; charset=utf-8
# Content-Disposition: attachment; filename="stock.csv"
curl -s -H 'Accept: text/plain' localhost:3000/negotiate    # hello world
curl -s -o /dev/null -w '%{http_code}\n' -H 'Accept: image/png' localhost:3000/negotiate   # 406
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/bad-status   # 500
```

## Build (20 min)

**Goal:** every Stockroom endpoint returns the correct status, headers and a body shape you can defend, and none can respond twice.

**Steps**

1. Update the product routes:
   - `POST /products` → `201`, `Location: /products/<id>`, body is the created product.
   - `PUT /products/:id` and `PATCH /products/:id` → `200` with the updated product.
   - `DELETE /products/:id` → `204`, no body.
   - `POST /products/:id/stock` → `200` with `{ id, onHand }`.
   - `GET /products/:id` → `200`, with `Cache-Control: private, max-age=0, must-revalidate` (the automatic ETag does the rest).
2. Install the `json replacer` for `bigint` and add a dev-only `GET /_debug/bigint` that returns `{ value: 2n ** 60n }` to prove it works.
3. Add `GET /products.csv` (an extra representation) using `res.type('csv').attachment('products.csv')`; escape fields containing commas, quotes or newlines according to RFC 4180 (wrap in double quotes, double the quotes inside).
4. Add dev-only `GET /_debug/twice?fixed=0|1`: with `fixed=0` it responds twice (bug); with `fixed=1` it returns after the first response. Show the server log for the bug. Write in your notes why the *client* sees a normal response in the buggy case.
5. Write `scripts/status-check.mjs` asserting the status/headers table above for a fresh product. Run it.

**Acceptance criteria**

```bash
curl -si -X POST localhost:3000/products -H 'Content-Type: application/json' \
  -d '{"sku":"CSV,1","name":"Has \"quotes\"","priceMinor":5}' | grep -i -E '^(HTTP|location)'
# HTTP/1.1 201 Created
# Location: /products/<id>

curl -s localhost:3000/products.csv
# id,sku,name,priceMinor,onHand
# 1,BOLT-1,Bolt,125,0
# 3,"CSV,1","Has ""quotes""",5,0

curl -si localhost:3000/products.csv | grep -i content-disposition   # attachment; filename="products.csv"
curl -si -X DELETE localhost:3000/products/3 | head -n 1             # 204 and no Content-Length or body
curl -s localhost:3000/_debug/bigint                                 # {"value":"1152921504606846976"}
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/_debug/twice?fixed=0"   # 200 (first response)
node scripts/status-check.mjs                                        # all checks pass
```

<details>
<summary>Solution</summary>

CSV helper `src/lib/csv.ts`:

```ts
export function csvField(value: unknown): string {
  const text = value === null || value === undefined ? '' : String(value);
  return /[",\r\n]/.test(text) ? `"${text.replace(/"/g, '""')}"` : text;
}

export function toCsv(header: string[], rows: unknown[][]): string {
  return [header, ...rows].map((row) => row.map(csvField).join(',')).join('\r\n') + '\r\n';
}
```

(One more defense: a field that starts with `=`, `+`, `-` or `@` can be executed as a formula when the CSV is opened in a spreadsheet, **CSV injection**. For user-supplied text, prefix such fields with a single quote or a tab; Day 68 returns to this.)

Routes:

```ts
app.post('/products', (req, res) => {
  const product = store.create(parseProductInput(req.body, { partial: false }) as ProductInput);
  res.status(201).location(`/products/${product.id}`).json(product);
});

app.delete('/products/:id', (req, res) => {
  if (!store.remove(parseId(req.params.id))) throw new NotFoundError('product', req.params.id);
  res.status(204).end();
});

app.get('/products.csv', (_req, res) => {
  const rows = store.list().map((p) => [p.id, p.sku, p.name, p.priceMinor, p.onHand]);
  res.type('csv').attachment('products.csv').send(toCsv(['id', 'sku', 'name', 'priceMinor', 'onHand'], rows));
});

if (nodeEnv !== 'production') {
  app.get('/_debug/bigint', (_req, res) => { res.json({ value: 2n ** 60n }); });
  app.get('/_debug/twice', (req, res) => {
    res.json({ first: true });
    if (req.query.fixed === '1') return;
    res.json({ second: true });          // throws ERR_HTTP_HEADERS_SENT
  });
}
```

Remember to register `/products.csv` before `/products/:id`-style routes if you keep non-`route()` registrations (Day 16): here `/products.csv` and `/products/:id` cannot clash because of the dot, but a `/products{.:format}` route (Day 16 solution) already handles it, in which case add `csv` to its formats.

Why the client sees a normal response in the buggy case: the first `res.json` has already written the status line, headers and body. The second call throws before writing anything; Express forwards the error, the error handler sees `res.headersSent` and delegates to Node's default behavior, which is to close the connection. The client already has a complete response, so only the server log shows the bug. That is what makes it dangerous.

</details>

## Pitfalls

- **Responding twice** (missing `return`). The client sees the first response, the log shows `ERR_HTTP_HEADERS_SENT`.
- **Not responding at all.** A branch without a response or `next()`; the request hangs.
- **Setting a header after sending.** Throws `ERR_HTTP_HEADERS_SENT`. Set headers first.
- **Old Express 4 signatures** (`res.json(status, body)`, `res.send(404)`, `res.redirect('back')`, `res.sendfile`). In 5 some throw and some silently send the wrong thing.
- **BigInt, Map and Set in JSON bodies.** `BigInt` throws; `Map` and `Set` become `{}`.
- **`res.send(string)` for JSON text.** Sent as `text/html`. Use `res.json`.
- **Sending a body with 204/304.** Dropped, so make it explicit with `end()`.
- **`res.redirect` to user-supplied URLs.** Open redirect; validate against an allowlist.
- **Using `res.sendFile` with a path built from request data.** Path traversal (Day 68).
- **Treating the automatic ETag as a performance feature.** It saves bytes, not work, and costs a hash per response.
- **Returning HTML error pages from a JSON API** because the default handler runs. Day 25 fixes it.
- **Writing the response and then continuing to do work** (database writes) after `res.json`. The client may think the operation finished; make the order explicit.

## Interview corner

**1. [J] What is the difference between `res.send`, `res.json` and `res.end`?**
`res.json` serializes a value as JSON and sets the JSON content type. `res.send` accepts a string, Buffer, object or array and picks the content type by argument type (a string becomes `text/html`, an object is sent as JSON). `res.end` is Node's own method: it finishes the response without any content-type logic or ETag. For APIs I use `res.json`.
*Follow-up: how do you send a 204?* `res.status(204).end()`.

**2. [J] How do you send a 201 response for a created resource?**
`res.status(201).location('/products/' + id).json(product)`: status 201, a `Location` header pointing at the new resource and the created representation in the body.
*Follow-up: what status does a successful DELETE return?* 204 with no body (or 200 with a body if the API returns the deleted resource).

**3. [J] What error do you get if you send two responses for one request, and how do you avoid it?**
`ERR_HTTP_HEADERS_SENT`: Cannot set headers after they are sent. Typically a branch responds without `return` and the code continues to a second response. Return after every response, or better, throw errors for failures and respond once on the success path.
*Follow-up: what does the client see?* Usually just the first, complete response; the bug is visible only in the server logs.

**4. [M] What changed in `res` between Express 4 and 5?**
`res.status` validates its argument (it throws for a code outside 100 to 999). `res.send(status)` and `res.json(status, body)` were removed: in Express 5 the first sends a number as a JSON body with status 200, and the second silently sends the status number as the body. `res.sendfile` (lower-case f) became `sendFile`, `res.redirect('back')` was removed, and `res.clearCookie` ignores `maxAge` and `expires`. The silent ones are the dangerous ones, so I grep old code for these patterns when migrating.
*Follow-up: how would you catch them automatically?* Contract tests that assert status codes and bodies of every route, and the TypeScript types, which may flag some of the removed overloads (do not rely on them to catch all).

**5. [M] Why can `res.json` throw, and how do you handle BigInt values?**
`JSON.stringify` throws on `BigInt` (and on circular references). With Prisma and large integers this turns a working endpoint into a 500. I convert at the boundary (map to string or number where safe) or install a `json replacer` that stringifies bigint, and document that clients receive them as strings, since JSON numbers lose precision beyond 2^53.
*Follow-up: what about circular structures?* They throw `TypeError: Converting circular structure to JSON`; I never serialize ORM entities or request objects directly, only explicit DTOs.

**6. [M] Explain the automatic ETag in Express and its trade-offs.**
For `res.send`/`res.json` Express hashes the body into a weak ETag and compares it with `If-None-Match`; on a match and a fresh request it sends 304 with no body. It saves bandwidth, but the server still builds the response and pays the hash cost. For expensive endpoints I derive the validator from a version or timestamp and check it *before* doing the work; for static or cached responses I may disable the automatic one.
*Follow-up: why might 304 never occur in the browser?* The response varies on something (`Vary`), the request carries `Cache-Control: no-cache`, or the ETag changes each time because the body contains a timestamp.

**7. [S] How do you ensure a large codebase never double-responds or leaves a request hanging?**
Make the response path structural: handlers return data or throw; one layer (a wrapper or the controller) sends the response; one error middleware sends errors. Lint for floating promises and for handlers that neither respond nor call `next`; test each route for exactly one response, including error paths; add a request timeout middleware that answers 503/504 if no response was sent within a deadline, and a guard that logs when `res.headersSent` is true at error time. Prefer returning values from controllers to calling `res` in deep code.
*Follow-up: what does the timeout middleware do about the handler still running?* It cannot stop it; I tie work to an `AbortSignal` that fires on timeout or client disconnect so database and HTTP calls are cancelled (Days 104 and 125).

**8. [S] A service returns 200 for every error, with `{ "success": false }` in the body. What are the costs and how do you migrate without breaking clients?**
Status codes drive caching, retries, load-balancer health decisions, alerting and generic client behavior; always-200 makes failures invisible to all of them and can cause error pages to be cached. Migration: version the change; introduce correct statuses behind a new version prefix or an opt-in header; keep the old body fields for a deprecation period; communicate with a `Deprecation` header and metrics showing remaining legacy callers; then remove. Meanwhile add correct codes to *new* endpoints immediately.
*Follow-up: how do you measure readiness to remove the old behavior?* Count requests that still use the legacy contract (by header or version) and wait for it to reach zero or an agreed threshold.

## In a real codebase

The repository's controllers show the response patterns above. [src/modules/analytics-funds/analytics-funds.controller.ts](../../../../src/modules/analytics-funds/analytics-funds.controller.ts) answers JSON endpoints with `res.json({ data })`, wrapping every successful body in a `data` envelope, and its `exportFunds` sets `Content-Type: text/csv; charset=utf-8` and `Content-Disposition: attachment; filename="…"` before `res.send(csv)`, the same `type` + `attachment` + `send` shape you wrote for `/products.csv`. Controllers never send errors themselves: they validate with `parseWithSchema`, which throws an `AppError`, and the central handler in `src/middlewares/error-handler.ts` writes `res.status(error.statusCode).json({ error: … })`, which is the "respond once, at one place" design recommended above. Large integers are the BigInt problem in practice: [src/lib/serialize-bigint.ts](../../../../src/lib/serialize-bigint.ts) walks a value with `JSON.stringify` and a replacer that turns `bigint` into strings (`typeof val === 'bigint' ? val.toString() : val`), because, as its comment says, Prisma returns `BigInt` for large numeric columns which `res.json` cannot serialize. A global `json replacer` setting on the app would do the same without each module remembering to call it, at the cost of making the conversion invisible.

## Further reading

- Express 5 API reference, `res`: https://expressjs.com/en/5x/api.html#res
- Express 5 migration guide, "Removed methods and properties": https://expressjs.com/en/guide/migrating-5.html
- RFC 9110, `201 Created` and `Location`: https://www.rfc-editor.org/rfc/rfc9110#name-201-created
