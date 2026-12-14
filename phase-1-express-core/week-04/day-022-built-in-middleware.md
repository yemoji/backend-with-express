# Day 22: Built-in middleware

**Day 22 · Phase 1: Express core · Week 4 · Level: Junior**

## Goal

By the end of today you can:

- configure `express.json`, `express.urlencoded`, `express.raw`, `express.text` and `express.static` with the options that matter (limits, types, verification, caching);
- explain what body parsers do when the content type does not match or the body is too large, and map their errors;
- mount a raw-body route (a webhook) correctly next to a JSON API, and explain why the order matters.

## Recall (10 min)

1. (Yesterday) Which request flows would you trace to prove your pipeline order is right?
2. (Two days ago) What are the four things a middleware can do, and what happens if it does neither of the last two?
3. (Seventeen days ago, Day 5) What does `process.nextTick` do relative to a promise callback in CommonJS vs ESM?

<details>
<summary>Answers</summary>

1. A normal request through to a route; a request that fails validation or throws (to see the error handler); an unmatched path (to see 404); and a request that a guard rejects (to see it never reaches the route).
2. Run code, change `req`/`res`, end the cycle by responding, or call `next()`. If it neither responds nor calls `next()`, the request hangs.
3. CommonJS: nextTick first, then promises. ESM top level: promise callbacks first, then nextTick. Inside callbacks both run nextTick first.

</details>

## Concept (25 min)

### What "built-in" means

Since Express 4.16 the body parsers of the `body-parser` package are exposed on the `express` function itself, and Express 5 ships `body-parser` 2.x. Together with `express.static` they are the middleware you use in nearly every service. All five are **factories**: you call them with options and mount the returned function.

```ts
app.use(express.json({ limit: '16kb' }));
app.use(express.urlencoded({ extended: false, limit: '16kb' }));
```

### What a body parser does

On each request it checks whether it should act, then reads the stream and sets `req.body`:

1. **Does the request have a body?** (a `Content-Length` or `Transfer-Encoding` header). If not, skip.
2. **Does `Content-Type` match the parser's `type`?** If not, **skip silently**: `req.body` stays `undefined` and no error occurs (verified: `text/plain` sent to a JSON parser gave `{"body":"undefined"}`).
3. Check the declared length against `limit`; read the stream while counting; decode (decompress if `Content-Encoding` is `gzip`/`deflate`/`br`; `inflate: true` by default).
4. Parse and set `req.body`. On failure, call `next(err)` with an error that carries `status`, `statusCode` and `type`.

The errors I got from Express 5.2.1 (`status` and `type` are properties of the error object, which is why a custom error handler should honor `err.status`):

| Situation | `err.status` | `err.type` |
| --------- | ------------ | ---------- |
| Invalid JSON (`{bad`) or, in strict mode, a top-level primitive like `42` | 400 | `entity.parse.failed` |
| Body larger than `limit` | 413 | `entity.too.large` |
| Unsupported `Content-Encoding` | 415 | `encoding.unsupported` |
| Aborted request while reading | 400 | `request.aborted` |

Because a **non-matching type is skipped, not rejected**, a client posting `Content-Type: text/plain` to your JSON endpoint reaches your handler with `req.body === undefined`. If you validate afterwards you will answer 422 or 400, while the more precise answer is `415 Unsupported Media Type`. A small guard fixes it (below).

### `express.json`

```ts
express.json({
  limit: '100kb',            // default. Always set it deliberately.
  strict: true,              // default: only objects and arrays at the top level
  type: 'application/json',  // default: what content types to parse (also takes a function or array)
  inflate: true,             // default: accept gzip/deflate request bodies
  verify: (req, res, buf, encoding) => { /* inspect the raw bytes; throw to reject */ },
});
```

- **`limit`** is a size in bytes or a string (`'16kb'`, `'1mb'`). The default is `100kb`, big enough to be a memory risk when multiplied by concurrent clients, and too small for bulk imports. Set the smallest value that fits each route's needs; use a larger parser only on the one route that needs it (mount the bigger parser on that route's router).
- **`strict`** keeps `JSON.parse` from accepting `42` or `"hello"` as a body.
- **`verify`** receives the raw `Buffer` before parsing. It is the way to keep the raw bytes for a signature check **while still parsing JSON** (`(req, _res, buf) => { req.rawBody = buf; }`). Use it for webhooks when you cannot put the route first (see below).
- A prototype-pollution note: `JSON.parse` itself creates `__proto__` as a normal own property, which is safe on its own; the danger comes when you later merge parsed objects into other objects with a naive deep-merge (Day 65).

### `express.urlencoded`

Parses `application/x-www-form-urlencoded` (HTML form posts): `a=1&b=2`. In Express 5 `extended` defaults to **false** (Node's `querystring`): `b[c]=2` stays the flat key `'b[c]'` and repeated keys become arrays (verified: `a=1&b[c]=2&a=3` gave `{"a":["1","3"],"b[c]":"2"}`). `extended: true` uses `qs` and builds nested objects, with the same extra attack surface as the extended query parser (Day 17). A pure JSON API often does not need `urlencoded` at all: not mounting it removes a parser (and a route to request-smuggling-like confusion).

### `express.raw` and `express.text`

```ts
express.raw({ type: 'application/json', limit: '1mb' });   // req.body is a Buffer
express.text({ type: 'text/*' });                           // req.body is a string
```

`raw` leaves the body as the exact bytes the client sent. That is required when you must **verify a cryptographic signature of the body**, as webhooks do (Day 69): the signature is computed over the original bytes, and re-serializing parsed JSON would give different bytes (key order, whitespace, number formatting), so verification fails. `text` is for plain-text bodies.

### The order problem: webhooks and the global JSON parser

A request body is a stream and can be read **once**. The first matching parser consumes it. So if the global `app.use(express.json())` comes before a route that wants `express.raw`, JSON parsing has already happened, and the raw parser finds nothing to do. I verified it:

```text
app.post('/webhook-ok',   express.raw({ type: 'application/json' }), handler)    // registered BEFORE app.use(express.json())
app.use(express.json())
app.post('/webhook-late', express.raw({ type: 'application/json' }), handler)    // registered AFTER

POST /webhook-ok   {"a":1}  →  req.body is a Buffer, length 7
POST /webhook-late {"a":1}  →  req.body is an OBJECT (already parsed); the raw parser did nothing
```

Three ways to structure it:

1. Register the raw route **before** the global JSON parser, as above (fragile: someone inserts a middleware above it).
2. Don't use a global JSON parser at all: apply `express.json()` per router (`apiRouter.use(express.json())`) and give the webhook router `express.raw()`. This is the most robust.
3. Keep one global JSON parser and capture the raw bytes with the `verify` option for all routes (costs a retained buffer per request).

Day 69 builds the signature check on top of this.

### `express.static`

```ts
import path from 'node:path';

app.use('/docs', express.static(path.join(import.meta.dirname, '..', 'public'), {
  maxAge: '1h',          // Cache-Control: public, max-age=3600
  index: 'index.html',   // default
  dotfiles: 'ignore',    // default: files starting with "." are treated as missing
  fallthrough: true,     // default: a missing file calls next(), so later routes and the 404 handler run
}));
```

What it does: maps a URL path to a file under a **root directory**, sets `Content-Type` from the extension, `Content-Length`, `Last-Modified` and `ETag`, supports conditional requests (304) and byte **ranges**, and serves `index.html` for a directory. It streams the file; it does not load it into memory. Verified on Express 5.2.1: `/static/` returned the index page, `/static/a.txt` the file, and both `/static/.env` (a dotfile) and a missing file fell through to 404.

Security and correctness points:

- **Path traversal.** The underlying `send` module rejects paths that escape the root (`/..%2f..%2fetc/passwd`, `/../secret`). That protection is why you use `express.static` instead of reading `req.url` into `fs.readFile` yourself (Day 68).
- Use an **absolute path** for the root (`import.meta.dirname`), not a path relative to the current directory, which changes depending on where the process starts.
- **Do not serve the project root or a directory containing uploads of untrusted content** as static files: users could upload an HTML or SVG file that scripts on your origin.
- In production, static assets are better served by a CDN or reverse proxy, with long `max-age` and content-hashed file names (`Cache-Control: public, max-age=31536000, immutable`); the Express middleware is fine for small APIs, docs pages and development.
- `fallthrough: false` makes a missing file a 404 error right in the static middleware; the default lets later middleware answer.

### A guard for the wrong content type

```ts
import type { RequestHandler } from 'express';

export const requireJson: RequestHandler = (req, res, next) => {
  // req.is() returns null if the request has no body, false if the type does not match, the type if it matches
  if (req.is('application/json') === false) {
    res.status(415).json({ error: { code: 'UNSUPPORTED_MEDIA_TYPE', message: 'Content-Type must be application/json' } });
    return;
  }
  next();
};
```

Mount it where JSON is expected (before the parser, or on the router).

### Mapping body-parser errors

The errors above carry `status` and `type`, but they are not `AppError`s. The repository's `errorHandler` (and the Day 13 one) maps anything that is not an `AppError` to a generic 500, which would turn "invalid JSON" into a 500. On Day 24 you write the mapping: if `err.status` is a 4xx integer and the error comes from a parser, answer with that status and a stable code (`INVALID_JSON`, `PAYLOAD_TOO_LARGE`).

## Code

`src/day22/parsers.ts`:

```ts
import express from 'express';
import path from 'node:path';

const app = express();

// 1) the webhook gets raw bytes: registered BEFORE any global JSON parser
app.post('/webhooks/payments', express.raw({ type: 'application/json', limit: '256kb' }), (req, res) => {
  const body = req.body as Buffer;
  res.json({ bytes: body.length, sample: body.subarray(0, 20).toString('utf8') });
});

// 2) everything else is JSON with a small limit
app.use(express.json({ limit: '1kb' }));
app.post('/echo', (req, res) => {
  res.json({ body: req.body ?? null });
});

// 3) static files
app.use('/docs', express.static(path.join(import.meta.dirname, 'public'), { maxAge: '1h' }));

// 4) show what the parsers throw (a real handler comes on Day 24)
app.use((err: Error & { status?: number; type?: string }, _req: express.Request, res: express.Response, _next: express.NextFunction) => {
  res.status(err.status ?? 500).json({ status: err.status, type: err.type });
});

app.listen(3000, () => console.log('listening on :3000'));
```

Create `src/day22/public/index.html` with some text, then:

```bash
npx tsx src/day22/parsers.ts &

curl -s -X POST localhost:3000/webhooks/payments -H 'Content-Type: application/json' -d '{"id":1,  "b":2}'
# {"bytes":16,"sample":"{\"id\":1,  \"b\":2}"}      (whitespace preserved: raw bytes, not re-serialized)

curl -s -X POST localhost:3000/echo -H 'Content-Type: application/json' -d '{"a":1}'          # {"body":{"a":1}}
curl -s -X POST localhost:3000/echo -H 'Content-Type: application/json' -d '{bad'             # {"status":400,"type":"entity.parse.failed"}
head -c 3000 /dev/zero | tr '\0' 'a' | curl -s -X POST localhost:3000/echo -H 'Content-Type: application/json' --data-binary @-   # {"status":400,...}: not JSON
curl -s -X POST localhost:3000/echo -H 'Content-Type: application/json' -d "{\"x\":\"$(head -c 3000 /dev/zero | tr '\0' 'a')\"}"  # {"status":413,"type":"entity.too.large"}
curl -s -X POST localhost:3000/echo -H 'Content-Type: text/plain' -d '{"a":1}'               # {"body":null}   (skipped, no error)
curl -si localhost:3000/docs/ | head -n 8                                                       # 200, ETag, Last-Modified, Cache-Control: public, max-age=3600
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/docs/.hidden                           # 404
curl -s --path-as-is -o /dev/null -w '%{http_code}\n' "localhost:3000/docs/../parsers.ts"      # 404 or 403: cannot escape the root
```

## Build (20 min)

**Goal:** give Stockroom correct body handling: small limits, a 415 guard, a raw webhook route, and a static docs page.

**Steps**

1. Restructure `createApp` so that body parsing is **per router**, not global: `express.json({ limit: '16kb' })` is applied inside the router mounting for products and movements (`router.use(requireJson, express.json({ limit: '16kb' }))`). The webhook router at `/webhooks` uses `express.raw({ type: 'application/json', limit: '256kb' })`.
2. Create `src/middlewares/require-json.ts` (the guard above). Verify a `text/plain` POST to `/products` now returns 415.
3. Add `src/modules/payments/payments.routes.ts` with `POST /webhooks/payments`: for now it only checks that `req.body` is a `Buffer`, records `{ receivedAt, bytes, sha256 }` of the body in an in-memory array and returns `202 { "bytes": n, "sha256": "<hex>" }`. (Day 69 replaces this with signature verification.) `GET /webhooks/payments/received` (dev only) lists what was recorded.
4. Create `public/index.html` (a short API overview page listing the main endpoints) and serve it at `/docs` with `express.static` (absolute root from `import.meta.dirname`, `maxAge: '5m'`, `index: 'index.html'`). Check `ETag` and a conditional request.
5. Add a per-route override: `POST /products/import-json` (a placeholder route for the import in Day 87) uses `express.json({ limit: '1mb' })` while the rest stay at 16 KiB. Show with `curl` that a 100 KiB body is accepted there and rejected (413) at `/products`.
6. Write in `notes/day-022.md` why webhook signature verification needs the raw body, and what would break if you re-serialized `req.body` with `JSON.stringify`.

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products -H 'Content-Type: text/plain' -d '{}'     # 415
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products -H 'Content-Type: application/json' -d '{bad'   # 400
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products -H 'Content-Type: application/json' \
  -d "{\"sku\":\"X\",\"name\":\"$(head -c 20000 /dev/zero | tr '\0' a)\",\"priceMinor\":1}"                         # 413
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products/import-json -H 'Content-Type: application/json' \
  -d "{\"note\":\"$(head -c 100000 /dev/zero | tr '\0' a)\"}"                                                         # not 413 (200/202/404 by your handler)

curl -s -X POST localhost:3000/webhooks/payments -H 'Content-Type: application/json' -d '{"id":1,  "b":2}'
# {"bytes":16,"sha256":"..."}; the hash must equal:  printf '%s' '{"id":1,  "b":2}' | sha256sum

curl -si localhost:3000/docs/ | grep -i -E '^(HTTP|etag|cache-control)'
ETAG=$(curl -si localhost:3000/docs/ | grep -i '^etag:' | cut -d' ' -f2 | tr -d '\r')
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $ETAG" localhost:3000/docs/                                  # 304
```

<details>
<summary>Solution</summary>

`src/middlewares/require-json.ts`:

```ts
import type { RequestHandler } from 'express';

export const requireJson: RequestHandler = (req, res, next) => {
  if (req.is('application/json') === false) {
    res.status(415).json({ error: { code: 'UNSUPPORTED_MEDIA_TYPE', message: 'Content-Type must be application/json' } });
    return;
  }
  next();
};
```

`src/modules/payments/payments.routes.ts`:

```ts
import { createHash } from 'node:crypto';
import express, { Router } from 'express';

interface Received { receivedAt: string; bytes: number; sha256: string }
const received: Received[] = [];

export function paymentsRouter(): Router {
  const router = Router();

  router.post('/payments', express.raw({ type: 'application/json', limit: '256kb' }), (req, res) => {
    if (!Buffer.isBuffer(req.body)) {
      res.status(415).json({ error: { code: 'UNSUPPORTED_MEDIA_TYPE', message: 'Expected application/json' } });
      return;
    }
    const sha256 = createHash('sha256').update(req.body).digest('hex');
    received.push({ receivedAt: new Date().toISOString(), bytes: req.body.length, sha256 });
    res.status(202).json({ bytes: req.body.length, sha256 });
  });

  router.get('/payments/received', (_req, res) => { res.json(received); });
  return router;
}
```

`createApp` (the relevant lines):

```ts
const jsonParser = [requireJson, express.json({ limit: '16kb' })];

app.use('/webhooks', paymentsRouter());                                    // raw body: no JSON parser above it
app.use('/docs', express.static(path.join(import.meta.dirname, '..', 'public'), { maxAge: '5m' }));
app.post('/products/import-json', requireJson, express.json({ limit: '1mb' }), (req, res) => {
  res.status(202).json({ accepted: true });
});
app.use(jsonParser, createRoutes(deps));                                   // everything else: JSON, 16 KiB
```

Two things to check in your own wiring: `/products/import-json` must be registered **before** the generic product routes, otherwise the 16 KiB parser runs first and rejects the large body (and it would also be captured by `/products/:id` as `import-json`, hence a 400 `BAD_ID`); and mounting `jsonParser` as `app.use(jsonParser, router)` runs the parser for every path that reaches this point, including paths the router will 404; fine, the parser is cheap when there is no body.

Why signatures need raw bytes: the sender signs the exact byte sequence it transmitted. If your handler parses the JSON and calls `JSON.stringify(req.body)`, key order is preserved but whitespace, number formatting (`1.0` → `1`), unicode escapes and duplicate keys are not, so the bytes differ and an HMAC computed over them will not match the sender's, even though the payload is semantically identical. Your `sha256` check shows the same effect: hashing the raw body and hashing the re-serialized one give different digests for `{"id":1,  "b":2}`.

</details>

## Pitfalls

- **No `limit`, or the 100 KB default everywhere.** A memory risk on small routes, a 413 surprise on bulk routes. Set the limit per route family.
- **Global `express.json()` before a raw-body route.** The webhook receives a parsed object, and the signature check can never pass.
- **A body parser that silently skips a wrong content type**, with a handler that then reads `req.body.x` on `undefined`: a 500. Guard with `requireJson` or validate `req.body` first.
- **Mounting `urlencoded` and `json` globally "just in case".** More surface for parsing quirks and no benefit for a JSON API.
- **Forgetting that parser errors are not `AppError`s.** A naive error handler returns 500 for invalid JSON.
- **Serving `express.static` from a relative path.** It depends on the working directory; use `import.meta.dirname`.
- **Static directory that contains secrets or user uploads.** Anything under the root is public. Keep `.env`, source maps with secrets and untrusted uploads out.
- **Long `max-age` on non-fingerprinted files.** Clients keep stale assets; use short `maxAge` or content hashes.
- **`extended: true` without a reason.** Nested objects from form input and parameter-pollution tricks.
- **Letting very large `inflate`d bodies through.** A small gzip upload can expand a thousand-fold; keep `limit` tight and consider rejecting compressed request bodies (`inflate: false`) on public routes.

## Interview corner

**1. [J] What does `express.json()` do, and what is `req.body` if the content type is wrong?**
It reads a request body with a JSON content type, parses it and sets `req.body`. If the `Content-Type` does not match, the parser skips the request without error, so in Express 5 `req.body` is `undefined`; my validation or a content-type guard should answer 415 or 400.
*Follow-up: what status does an invalid JSON body get?* 400 from the parser (`entity.parse.failed`), which a custom error handler must pass through instead of turning into a 500.

**2. [J] Why set a `limit` on body parsers?**
To bound memory and parse time per request: without it a client can send very large bodies and exhaust the process. The default is 100 KB, and I set it explicitly per route family, with a larger limit only where a route truly needs it. Over the limit the parser rejects with 413.
*Follow-up: where else can big bodies hurt?* Reverse proxies and load balancers have their own body limits (nginx `client_max_body_size`), and compressed bodies can expand.

**3. [J] What does `express.static` do and what must you take care of?**
It serves files from a directory with proper content types, caching headers, conditional requests and range support. I pass an absolute root, never serve a directory with private files or untrusted uploads, and rely on a CDN or reverse proxy with long-cache, content-hashed assets in production.
*Follow-up: how does it protect against path traversal?* The `send` module normalizes the path and refuses any that would leave the root.

**4. [M] How do you receive a webhook that needs signature verification in an app that also uses `express.json()`?**
The signature is computed over the exact bytes, so I need the raw body. I mount `express.raw({ type: 'application/json' })` on the webhook route before the global JSON parser (or apply JSON parsing per router so the webhook router never sees it), compute the HMAC over the buffer, compare with `timingSafeEqual`, and only then parse the JSON myself. The alternative is `express.json({ verify })` storing the raw buffer on the request.
*Follow-up: why not `JSON.stringify(req.body)`?* It does not reproduce the original bytes (whitespace, number formatting, escapes), so the signature would not match.

**5. [M] What is the difference between `extended: true` and `false` in `express.urlencoded`?**
`false` uses Node's `querystring`: flat keys, repeated keys as arrays. `true` uses `qs`, which parses bracket notation into nested objects and arrays. The extended parser is more convenient for complex forms but widens the attack surface (deep nesting, parameter pollution); Express 5 defaults to `false`.
*Follow-up: does a JSON API need `urlencoded` at all?* Usually not; leaving it out removes a parser.

**6. [M] A client sends a gzip-compressed JSON body. What happens and what is the risk?**
`inflate: true` (the default) makes the parser decompress it before parsing and the `limit` applies to the decompressed size, so a small compressed body can expand a lot (a compression bomb) up to the limit. Keep limits tight, reject compressed request bodies where they are not needed (`inflate: false`), and let the reverse proxy enforce its own limits.
*Follow-up: how is that different from compressed responses?* Response compression is chosen by the server and costs CPU on the server; request decompression is chosen by the client and can be used to inflate the server's work.

**7. [S] You operate an API with a public JSON endpoint and an internal bulk import. How do you set up parsing and limits?**
Per-route configuration: a strict, small `express.json({ limit })` and a content-type guard on the public router; the bulk endpoint on a separate, authenticated router with a bigger limit, or better, a streaming upload (multipart or raw) that never buffers the whole body (Day 87) with a size cap enforced while reading; reverse-proxy limits consistent with the app's; request timeouts so a slow upload cannot hold a connection forever; metrics on 413 and 400 rates per route to spot abuse or a client bug. The bulk endpoint is also rate limited and requires authentication.
*Follow-up: what is the failure mode of using one big limit globally?* Every public route then accepts large bodies that it parses into memory, multiplying the cost of an attack.

**8. [S] How would you add request-body size accounting so that you can alert on abuse before parsers run?**
A tiny middleware ahead of the parsers that reads `Content-Length`, records it in a histogram per route, and rejects early above a global hard cap with 413 (the parser enforces the real limit for chunked bodies). Add per-client counters (by API key or IP) for bytes received per window, and alert on outliers. For chunked bodies with no declared length, count bytes in a `data` listener or a transform in front of the parser. The proxy should enforce the hard cap first, so the application is the second line of defense.
*Follow-up: why not rely on the parser's error alone?* It fires only after reading up to the limit; early rejection on a declared length avoids reading anything, and metrics let you see attacks that stay under the limit.

## In a real codebase

[src/app.ts](../../../../src/app.ts) mounts `app.use(express.json())` once, globally, with no options. That means the default 100 KB limit applies to every route and a webhook-style raw-body route could not be added after it without moving the parser, the exact ordering trap described above. For this service that is fine, since its inputs are small query-driven analytics requests and there are no signed webhooks, but the global parser is also why a wrong `Content-Type` is not rejected with 415 (the body is skipped and a validation error follows). [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts) handles `AppError` and treats everything else as a 500, so a parser error such as `entity.parse.failed` (status 400) or `entity.too.large` (413) reaches clients as a generic `INTERNAL_ERROR` 500. Mapping `err.status` for body-parser errors is the small fix covered on Day 24. There is no `express.static` use in this repository: it is an API with no assets, which is why this lesson's static and `raw` pieces are built in the lab rather than read from the code.

## Further reading

- Express 5 API reference, `express.json`, `express.urlencoded`, `express.raw`, `express.static`: https://expressjs.com/en/5x/api.html#express
- `body-parser` documentation (options and error types): https://github.com/expressjs/body-parser
- Express documentation, "Serving static files": https://expressjs.com/en/starter/static-files.html
