# Day 3: Headers

**Day 3 · Phase 0: The server runtime · Week 1 · Level: Junior**

## Goal

By the end of today you can:

- explain how the body of an HTTP message is described and delimited: `Content-Type`, `Content-Length`, chunked transfer;
- explain content negotiation, `Cache-Control`, `ETag` with `304`, `Authorization` and every `Set-Cookie` attribute from the server's side;
- build a response that is correct and cacheable on a raw Node server.

## Recall (10 min)

Days 1 and 2 exist. Questions come from them.

1. (Yesterday) What is the difference between safe and idempotent? Give one method of each kind.
2. (Yesterday) When do you return 401 and when 403?
3. (Two days ago) What does `Host` do and what does `Connection: keep-alive` save you?

<details>
<summary>Answers</summary>

1. Safe: no state change is requested (GET, HEAD, OPTIONS). Idempotent: repeating has the same effect on state as sending once (PUT, DELETE, and every safe method). POST is neither.
2. 401: not authenticated (no or invalid credentials). 403: authenticated but not allowed.
3. `Host` selects the site when one IP serves many names. Keep-alive reuses the TCP (and TLS) connection, saving the setup round trips for later requests.

</details>

## Concept (25 min)

### What a header is

A header field is a line `Name: value`. Rules that matter in code:

- **Names are case-insensitive.** `Content-Type`, `content-type` and `CONTENT-TYPE` are the same field. Node lowercases every name in `req.headers`. In HTTP/2 names are lowercase on the wire.
- **The same name can appear more than once.** For most headers, repeated lines are equivalent to one line with the values joined by commas. The big exception is `Set-Cookie`, which must stay as separate lines because cookie values may contain commas. Node gives you `req.headers['set-cookie']` as an array and joins duplicates of most other headers with `, `. `req.rawHeaders` keeps the exact original list.
- **A header is client input.** Everything in a request header, including `Host`, `X-Forwarded-For`, `User-Agent` and `Content-Length`, is controlled by whoever sent it. Treat it like a query parameter: validate before trusting.
- **Limits exist.** Node limits the total header size (16 KiB by default in current versions; configurable with `--max-http-header-size` or the `maxHeaderSize` server option). Larger requests get a `431` response. This protects against memory abuse.

> Verify: Node's default maximum HTTP header size is 16 KiB in recent Node versions (it was 8 KiB before v13.13/v12.17). Check `http.maxHeaderSize` in your installed version.

### Describing the body

#### Content-Type

`Content-Type` says what the bytes of the body are, as a media type with optional parameters:

```text
Content-Type: application/json
Content-Type: text/html; charset=utf-8
Content-Type: application/x-www-form-urlencoded
Content-Type: multipart/form-data; boundary=----abc123
Content-Type: text/csv; charset=utf-8
```

The server uses it to choose a parser for the request body: JSON parser for `application/json`, form parser for `application/x-www-form-urlencoded`, a streaming multipart parser for `multipart/form-data` (the `boundary` parameter separates parts). If a client sends something you do not accept, answer `415 Unsupported Media Type`. If a response has no `Content-Type`, clients guess, and guessing is a security problem (a text file interpreted as HTML). Always set it, and for downloads of user-provided content add `X-Content-Type-Options: nosniff` (Day 66).

For JSON, `application/json` has no charset parameter: JSON is always UTF-8 in practice. For text types, always state the charset.

#### Content-Length

`Content-Length: 1234` says the body is exactly 1234 **bytes** (not characters). Mistakes here have real effects:

- **Too small:** the receiver stops reading early and interprets the rest as the *next* message on the connection, which corrupts the connection.
- **Too large:** the receiver waits for bytes that never come, until a timeout.
- Computing it from `string.length` is wrong for non-ASCII text, because `length` counts UTF-16 code units. Use `Buffer.byteLength(string)`.

If you call `res.end(body)` in Node with the whole body at once, Node sets `Content-Length` for you.

#### Chunked transfer encoding

When the server does not know the length up front (it is streaming a large export, or generating output as it goes), it cannot send `Content-Length`. HTTP/1.1 solves this with `Transfer-Encoding: chunked`: the body is sent as chunks, each prefixed with its length in hexadecimal, ending with a zero-length chunk:

```text
HTTP/1.1 200 OK
Transfer-Encoding: chunked
Content-Type: text/plain

5\r\n
hello\r\n
6\r\n
 world\r\n
0\r\n
\r\n
```

In Node, if you call `res.write()` before `res.end()` and have not set `Content-Length`, Node uses chunked encoding automatically for HTTP/1.1. The client sees the response grow over time, which is how streaming CSV exports and Server-Sent Events work. HTTP/2 and HTTP/3 have their own framing and do not use `Transfer-Encoding: chunked`.

#### Content-Encoding (compression)

If the client sends `Accept-Encoding: gzip, br`, the server may compress the body and say so with `Content-Encoding: gzip`. The `Content-Length` then refers to the compressed bytes. Compressing costs CPU, so do it for text-like content (JSON, HTML, CSV), not for already compressed formats (images, zip). Because the response now depends on a request header, the server must add `Vary: Accept-Encoding` so that caches store the variants separately.

### Content negotiation

The client states preferences; the server chooses a representation of the same resource:

| Request header | Response header | Meaning |
| -------------- | --------------- | ------- |
| `Accept: application/json, text/csv;q=0.5` | `Content-Type` | Which media types the client can use. `q` is a preference weight from 0 to 1 |
| `Accept-Language: fa, en;q=0.8` | `Content-Language` | Preferred languages |
| `Accept-Encoding: gzip, br` | `Content-Encoding` | Which compressions it accepts |

If you cannot produce anything the client accepts, answer `406 Not Acceptable`, or fall back to a default. Whenever a response varies on a request header, list that header in `Vary`, otherwise a shared cache will serve the CSV to a client that asked for JSON.

### Caching headers (the server's side)

A response can be reused without contacting the server again if it is **fresh**, and checked cheaply if it is **stale**. You control this with response headers. Day 52 goes deep; today you need the vocabulary.

```text
Cache-Control: max-age=60                      fresh for 60 seconds, then must revalidate
Cache-Control: no-store                        never store (sensitive data)
Cache-Control: no-cache                        may store, but must revalidate every time
Cache-Control: private, max-age=300            only the end client's cache, not shared caches or CDNs
Cache-Control: public, max-age=31536000, immutable    static, content-hashed assets
Cache-Control: s-maxage=60                     override max-age for shared caches (CDNs) only
```

Common confusion: `no-cache` does **not** mean "do not cache". It means "cache it, but check with me before reusing". `no-store` is the one that forbids storing.

**Validation** is the cheap check. The server attaches a validator to the response, either an `ETag` (an opaque identifier of this version of the resource, usually a hash) or `Last-Modified`. When the copy is stale, the client sends the validator back:

```text
1st response:   200 OK        ETag: "a1b2c3"
2nd request:    GET /products  If-None-Match: "a1b2c3"
2nd response:   304 Not Modified   (no body; the cached copy is still valid)
```

A 304 saves the body transfer, not the server's work to find out whether it changed. An ETag is **strong** (`"abc"`: byte-for-byte identical) or **weak** (`W/"abc"`: semantically equivalent, e.g. only the formatting differs). `If-None-Match` can contain several ETags, `*`, and weak markers; a correct implementation compares them with the weak comparison function.

### Authorization

```text
Authorization: Basic dXNlcjpwYXNz              base64("user:pass"), NOT encryption
Authorization: Bearer eyJhbGciOi...            the token itself; whoever holds it can use it
```

The request carries credentials in `Authorization`. On failure the server answers `401` with `WWW-Authenticate: Bearer realm="stockroom"`, which tells the client how to authenticate. Basic is encoded, not encrypted: anyone who sees the header can read the password, so it is acceptable only over TLS. Never put tokens in the URL: URLs end up in logs, proxies and referrer headers; headers are less often logged. When you do log requests, redact `Authorization` and `Cookie` (Day 78).

### Cookies, from the server

Cookies are a header pair. The server sets one with `Set-Cookie`, the client sends back matching cookies in a single `Cookie` header on later requests:

```text
Set-Cookie: sid=abc123; Path=/; Max-Age=3600; HttpOnly; Secure; SameSite=Lax
...
Cookie: sid=abc123; theme=dark
```

Each attribute is an instruction to the client:

| Attribute | Effect | Why you set it |
| --------- | ------ | -------------- |
| `Max-Age=N` / `Expires=date` | Lifetime. Without either, it is a *session cookie* (dropped when the client session ends) | Control how long a login lasts |
| `Domain=example.com` | Cookie is sent to that domain **and its subdomains**. Without it, only the exact host | Omit it unless you need subdomain sharing: it widens exposure |
| `Path=/api` | Sent only for URLs under that path | Scope; not a security boundary |
| `Secure` | Sent only over HTTPS | Stops leaking the cookie on plain HTTP |
| `HttpOnly` | Not readable by scripts running in the page | Limits damage if script injection (XSS) happens: the session id cannot be stolen by script |
| `SameSite=Strict` | Never sent on cross-site requests | Strongest CSRF protection; breaks following a link from another site while logged in |
| `SameSite=Lax` | Sent on top-level navigation with safe methods, not on cross-site POSTs or sub-requests | A good default for session cookies |
| `SameSite=None` | Sent on all cross-site requests; **requires `Secure`** | Only when you need third-party use |

Two more details: the `__Host-` name prefix (`__Host-sid`) makes the client accept the cookie only if it has `Secure`, `Path=/` and no `Domain`, which prevents subdomain overwrites; and a cookie is deleted by setting it again with the same name, `Domain` and `Path` and `Max-Age=0`. Days 58, 66 build sessions and CSRF protection on these attributes.

### Other headers you will use constantly

| Header | Direction | Purpose |
| ------ | --------- | ------- |
| `Location` | Response | Where the new resource is (201) or where to go (3xx) |
| `Allow` | Response | Methods allowed on this path (405 and OPTIONS) |
| `Retry-After` | Response | Seconds or a date: when to try again (429, 503) |
| `Date` | Response | When the response was generated |
| `Origin` | Request | Set by a browser on cross-origin requests; basis of CORS (Day 66) |
| `User-Agent` | Request | Client identification; spoofable |
| `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Forwarded-Host` | Request (from a proxy) | Original client IP, scheme and host, added by proxies (Day 17) |
| `Content-Disposition` | Response | `attachment; filename="report.csv"` triggers a download |
| `X-Request-Id` | Both | Correlation id for tracing a request through logs (Day 23) |

Headers starting with `X-` are a historical convention for custom headers; the standard now says do not use the prefix for new headers, but you will still see it everywhere.

## Code

A raw server that sets the right headers and supports `ETag` / `304`. File `src/day03-headers.mjs`:

```js
import http from 'node:http';
import { createHash } from 'node:crypto';

const products = [
  { id: 1, sku: 'BOLT-1', name: 'Bolt', priceMinor: 125 },
  { id: 2, sku: 'NUT-1', name: 'Nut', priceMinor: 40 },
];

// Weak comparison of If-None-Match against our current ETag.
function etagMatches(ifNoneMatch, etag) {
  if (!ifNoneMatch) return false;
  if (ifNoneMatch.trim() === '*') return true;
  const strip = (tag) => tag.trim().replace(/^W\//, '');
  return ifNoneMatch.split(',').some((candidate) => strip(candidate) === strip(etag));
}

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/products') {
    const body = JSON.stringify(products);
    const etag = `"${createHash('sha1').update(body).digest('base64url')}"`;

    res.setHeader('ETag', etag);
    res.setHeader('Cache-Control', 'private, max-age=0, must-revalidate');
    res.setHeader('Vary', 'Accept-Encoding');

    if (etagMatches(req.headers['if-none-match'], etag)) {
      res.writeHead(304); // no body, no Content-Type
      return res.end();
    }

    res.writeHead(200, {
      'Content-Type': 'application/json; charset=utf-8',
      'Content-Length': Buffer.byteLength(body),
    });
    return res.end(body);
  }

  if (req.method === 'GET' && req.url === '/stream') {
    // No Content-Length: Node switches to Transfer-Encoding: chunked.
    res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
    let n = 0;
    const timer = setInterval(() => {
      res.write(`tick ${++n}\n`);
      if (n === 3) {
        clearInterval(timer);
        res.end();
      }
    }, 300);
    return;
  }

  if (req.method === 'GET' && req.url === '/cookie') {
    res.setHeader('Set-Cookie', [
      'sid=abc123; Path=/; Max-Age=3600; HttpOnly; SameSite=Lax',
      'theme=dark; Path=/; Max-Age=86400',
    ]);
    res.writeHead(200, { 'Content-Type': 'text/plain; charset=utf-8' });
    return res.end('cookies set\n');
  }

  res.writeHead(404, { 'Content-Type': 'text/plain; charset=utf-8' });
  res.end('not found\n');
});

server.listen(3000, () => console.log('listening on :3000'));
```

Run it and try:

```bash
node src/day03-headers.mjs &

curl -i localhost:3000/products
```

Expected (the ETag value differs):

```text
HTTP/1.1 200 OK
ETag: "Xk3...hash..."
Cache-Control: private, max-age=0, must-revalidate
Vary: Accept-Encoding
Content-Type: application/json; charset=utf-8
Content-Length: 113
Date: ...
Connection: keep-alive
Keep-Alive: timeout=5

[{"id":1,"sku":"BOLT-1","name":"Bolt","priceMinor":125},{"id":2,"sku":"NUT-1","name":"Nut","priceMinor":40}]
```

Now the conditional request, using the ETag you got:

```bash
curl -i -H 'If-None-Match: "<paste the etag here>"' localhost:3000/products
```

Expected: `HTTP/1.1 304 Not Modified` and no body.

See chunked encoding on the wire (`--raw` stops curl from decoding it):

```bash
curl -i --raw localhost:3000/stream
```

Expected:

```text
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Date: ...
Connection: keep-alive
Keep-Alive: timeout=5
Transfer-Encoding: chunked

7
tick 1

7
tick 2

7
tick 3

0

```

Each chunk is its length in hex (`7` bytes: `tick 1\n`), the data, then a zero chunk. And the cookie headers:

```bash
curl -i localhost:3000/cookie | grep -i set-cookie
```

Two separate `Set-Cookie` lines appear, not one combined line.

## Build (20 min)

**Goal:** make the product list on your Day 1 server correct, cacheable and observable.

**Steps**

1. Create `day03/server.mjs` (copy `day01/server.mjs`). Add a `GET /products` route returning the two products from the example above, with `Content-Type`, `Content-Length` (use `Buffer.byteLength`), `Cache-Control` and an `ETag`.
2. Support `If-None-Match` (weak comparison, a list, and `*`) and answer `304` with no body.
3. Add `GET /health` returning `{"status":"ok"}` with `Cache-Control: no-store`.
4. Make a request with a non-ASCII product name (for example `"Écrou"` or a Persian name). Show that `string.length` and `Buffer.byteLength` differ and that your `Content-Length` matches what `curl` receives (`curl -s ... | wc -c`).
5. Record in `notes/day-003.md` three requests with their headers: first 200, conditional 304, and the same request with a changed product (a different ETag).

**Acceptance criteria**

```bash
curl -si localhost:3000/products | grep -i -E '^(content-type|content-length|cache-control|etag):'
# all four headers present

ETAG=$(curl -si localhost:3000/products | grep -i '^etag:' | cut -d' ' -f2 | tr -d '\r')
curl -s -o /dev/null -w '%{http_code}\n' -H "If-None-Match: $ETAG" localhost:3000/products
# 304

curl -s -o /dev/null -w '%{http_code}\n' -H 'If-None-Match: *' localhost:3000/products
# 304

curl -s -o /dev/null -w '%{http_code}\n' -H 'If-None-Match: W/"nope"' localhost:3000/products
# 200

curl -si localhost:3000/health | grep -i cache-control
# Cache-Control: no-store

curl -s localhost:3000/products | wc -c   # equals the Content-Length value
```

<details>
<summary>Solution</summary>

`day03/server.mjs`:

```js
import http from 'node:http';
import { createHash } from 'node:crypto';

const products = [
  { id: 1, sku: 'BOLT-1', name: 'Bolt', priceMinor: 125 },
  { id: 2, sku: 'NUT-1', name: 'Écrou', priceMinor: 40 },
];

function etagFor(body) {
  return `"${createHash('sha1').update(body).digest('base64url')}"`;
}

function etagMatches(header, etag) {
  if (!header) return false;
  if (header.trim() === '*') return true;
  const strip = (t) => t.trim().replace(/^W\//, '');
  return header.split(',').some((t) => strip(t) === strip(etag));
}

function sendJson(res, status, value, extraHeaders = {}) {
  const body = JSON.stringify(value);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
    ...extraHeaders,
  });
  res.end(body);
}

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/health') {
    return sendJson(res, 200, { status: 'ok' }, { 'Cache-Control': 'no-store' });
  }

  if (req.method === 'GET' && req.url === '/products') {
    const body = JSON.stringify(products);
    const etag = etagFor(body);
    const headers = { ETag: etag, 'Cache-Control': 'private, max-age=0, must-revalidate', Vary: 'Accept-Encoding' };
    if (etagMatches(req.headers['if-none-match'], etag)) {
      res.writeHead(304, headers);
      return res.end();
    }
    res.writeHead(200, {
      ...headers,
      'Content-Type': 'application/json; charset=utf-8',
      'Content-Length': Buffer.byteLength(body),
    });
    return res.end(body);
  }

  sendJson(res, 404, { error: 'not found' });
});

server.listen(3000, () => console.log('listening on :3000'));
```

Why the lengths differ: `'Écrou'.length` is 5, but `Buffer.byteLength('Écrou')` is 6, because `É` takes 2 bytes in UTF-8. If you had used `.length` of the whole JSON string, `Content-Length` would be one short and the client would cut the response off one byte early, losing the closing `]`.

The ETag is a hash of the serialized body, so any change to the data changes the ETag, and an unchanged list always yields the same one.

</details>

## Pitfalls

- **`Content-Length` computed with `.length`.** Wrong for any non-ASCII character. Use `Buffer.byteLength`.
- **Setting a header after the body started.** Headers are sent with the first `write` or `end`. A later `setHeader` throws `ERR_HTTP_HEADERS_SENT`. This is the root of many "cannot set headers after they are sent" production errors (Day 18).
- **`no-cache` read as "no caching".** Use `no-store` for sensitive responses.
- **Missing `Vary`.** Compressed or negotiated responses get cached and served to clients who cannot use them.
- **Wide cookies.** A `Domain=` attribute shares the cookie with every subdomain, including ones you do not control. Omit it. A session cookie without `HttpOnly` and `Secure` is a finding in every security audit.
- **Logging `Authorization` and `Cookie`.** Tokens in logs are credentials in logs. Redact them.
- **Trusting `X-Forwarded-For` blindly.** Any client can send it. Only believe it from your own proxy (Day 17).
- **Expecting `Set-Cookie` in `req.headers`.** It is a response header; cookies arrive in the `cookie` request header.
- **Sending a body with 204 or 304.** It must be empty.
- **ETag from timestamps that change on every request.** A "validator" that never matches gives you the cost without the benefit.

## Interview corner

**1. [J] What is `Content-Type` for, and what happens if a client sends the wrong one?**
It names the media type of the body so the receiver can pick a parser. If a client sends JSON labelled as `text/plain`, a JSON-only body parser skips it and the handler sees no data. A correct server rejects unsupported types with 415 rather than guessing.
*Follow-up: what is `multipart/form-data`?* A body made of several parts separated by a boundary string, each with its own headers; used for file uploads and parsed as a stream.

**2. [J] What do the HttpOnly, Secure and SameSite cookie attributes do?**
`HttpOnly` hides the cookie from scripts in the page, so an XSS bug cannot read a session id. `Secure` makes the client send the cookie only over HTTPS. `SameSite` limits sending the cookie on cross-site requests: `Strict` never, `Lax` only on top-level navigations with safe methods, `None` always (and requires `Secure`). Together they reduce theft and CSRF.
*Follow-up: does SameSite replace CSRF tokens?* It is a strong defense for modern clients but not a complete one (for example, same-site subdomain attacks, older clients); critical state-changing endpoints usually keep additional protection (Day 66).

**3. [J] What is the difference between `Cache-Control: no-cache` and `no-store`?**
`no-store` forbids storing the response at all. `no-cache` allows storing it but requires revalidation with the server before each reuse, typically with an ETag, so a 304 can avoid re-sending the body.
*Follow-up: when would you use `private`?* For responses specific to one user, so shared caches such as a CDN must not store them.

**4. [M] Explain ETag and `304 Not Modified`. What do they save?**
The server returns an `ETag` identifying the current version of the representation. On the next request the client sends `If-None-Match` with that value. If it still matches, the server answers 304 with no body and the client reuses its copy. It saves bandwidth and client parsing time, but the server still has to determine whether the resource changed, so it does not save that work unless the check is cheaper than producing the body.
*Follow-up: how would you make the check cheap?* Derive the ETag from a version number or `updated_at` column instead of hashing the full payload, so the server can answer 304 before building the body.

**5. [M] How does the receiver know where an HTTP/1.1 message body ends?**
By `Content-Length` (exact byte count), or by `Transfer-Encoding: chunked` (self-delimiting chunks ending with a zero-length chunk). A response with neither ends when the server closes the connection; a request with neither has no body. If a proxy and a server disagree on this, request smuggling becomes possible.
*Follow-up: when do you use chunked in practice?* When the length is unknown ahead of time: streaming exports, generated output, server-sent events.

**6. [M] Why must a server add `Vary`, and what happens if it forgets?**
`Vary` lists the request headers that influenced the response, such as `Accept-Encoding` or `Accept-Language`. Caches use it as part of the cache key. Without it a cache may serve a gzipped response to a client that cannot decode it, or a response in the wrong language, to everyone.
*Follow-up: why is `Vary: Cookie` or `Vary: Authorization` dangerous for CDNs?* It makes nearly every response a separate cache entry, which destroys the hit rate. Personalized responses are normally marked `private` instead.

**7. [S] Design the header policy for a JSON API behind a CDN.**
Each response type gets a deliberate policy. Public, shared data: `Cache-Control: public, max-age=…, s-maxage=…` plus an ETag and `stale-while-revalidate` if staleness is acceptable. Per-user data: `private, no-cache` or `no-store` for sensitive fields. Mutations: no caching. Always set `Content-Type` with charset where applicable, `Vary: Accept-Encoding` when compressing, and `X-Content-Type-Options: nosniff`. Cache keys exclude volatile headers, authenticated responses are never cached by shared caches, and I test the policy with real requests through the CDN rather than trusting the configuration.
*Follow-up: how do you invalidate?* Short TTLs plus validation for most data; explicit purge or surrogate keys for the few items that must change immediately; versioned URLs for static assets so invalidation is unnecessary.

**8. [S] A large JSON export makes the server run out of memory. What does this have to do with headers, and how do you fix it?**
Because the server builds the whole body to compute `Content-Length`. If the length is not needed, the server can start sending immediately with chunked encoding and write rows as they are produced, holding only one batch in memory, and honour backpressure from slow clients (Days 10 and 55). The trade-off is that the client cannot show a progress bar from the length, and mid-stream errors cannot change the status code, since the status line has already been sent.
*Follow-up: how do you signal a failure mid-stream?* Abort the connection so the client sees an incomplete response (no terminating chunk), and design the format so truncation is detectable, for example a trailing record count or a final marker line.

## In a real codebase

This repository reads identity from a header, which makes today's warning about headers as client input concrete. [src/middlewares/auth.ts](../../../../src/middlewares/auth.ts) defines the header name `x-user-info` (lowercase, because Node lowercases names) and reads it to build the authenticated user. The design is safe only because a gateway in front of the service sets the header and strips any client-supplied version; if the service were reachable directly, anyone could send `X-USER-INFO` and impersonate any user. Next to it, [src/middlewares/cors.ts](../../../../src/middlewares/cors.ts) sets `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods` and `Access-Control-Allow-Headers` on every response and answers `OPTIONS` with `204`. That is the server's half of CORS, a topic for Day 66, and it already shows why `X-USER-INFO` must be listed in `Allow-Headers` for cross-origin calls.

## Further reading

- MDN, HTTP headers reference: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers
- MDN, HTTP caching: https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
- RFC 9111, HTTP Caching: https://www.rfc-editor.org/rfc/rfc9111
