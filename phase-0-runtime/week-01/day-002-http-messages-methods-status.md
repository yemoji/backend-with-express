# Day 2: HTTP messages: methods, safe vs idempotent, status codes

**Day 2 · Phase 0: The server runtime · Week 1 · Level: Junior**

## Goal

By the end of today you can:

- explain the structure of an HTTP request and response and how a receiver knows where a message ends;
- define *safe* and *idempotent* precisely, classify every standard method, and explain why retries depend on it;
- choose the right status code for the common situations, including the confusing pairs (401/403, 400/422, 502/503/504).

## Recall (10 min)

Only Day 1 exists so far, so all three questions come from it.

1. (Yesterday) List the steps of a cold HTTPS request in order and say what each costs in round trips.
2. (Yesterday) What is the difference between "connection refused" and a connection timeout?
3. (Yesterday) Why is the `Host` header mandatory in HTTP/1.1?

<details>
<summary>Answers</summary>

1. DNS lookup (about 1 RTT to the resolver, cached afterwards), TCP handshake (1 RTT), TLS 1.3 handshake (1 RTT), then the HTTP request and the first response byte (1 RTT plus server time).
2. Refused: a host answered with a reset because nothing listens on that address and port. Timeout: no reply at all, so something drops the packets (firewall, wrong IP, dead host).
3. Because one IP address can serve many host names. The server picks the site (virtual host) by reading `Host`.

</details>

## Concept (25 min)

### The shape of a message

Both requests and responses have the same four parts:

```text
start line            GET /v1/products/7 HTTP/1.1        or      HTTP/1.1 404 Not Found
header fields         Host: api.example.com                      Content-Type: application/json
                      Accept: application/json                   Content-Length: 61
empty line            (CRLF)                                     (CRLF)
body (optional)       {"sku":"BOLT-1"}                           {"error":{"code":"PRODUCT_NOT_FOUND", ...}}
```

The **request line** is `METHOD SP request-target SP HTTP-version`. The **status line** is `HTTP-version SP status-code SP reason-phrase`. The reason phrase (`Not Found`) is informational; clients act on the number. HTTP/2 and HTTP/3 drop the reason phrase altogether.

**How does the receiver know where the body ends?** TCP is a stream with no message boundaries, so HTTP must say. In HTTP/1.1, in order of precedence:

1. `Transfer-Encoding: chunked`: the body is a series of length-prefixed chunks ending in a zero-length chunk (Day 3).
2. `Content-Length: N`: exactly N bytes follow.
3. Neither, on a response: the body ends when the server closes the connection.
4. Neither, on a request: there is no body.

This framing is also the source of a security class called *request smuggling*: if a proxy and a server disagree about where a message ends (for example, when both `Content-Length` and `Transfer-Encoding` are present), an attacker can hide a second request inside the first. Node's HTTP parser is strict about such messages by default; never enable its lenient options on a public server.

### Methods: what the client wants to do

The method describes the **semantics** of the request, and the semantics decide what proxies, caches and clients may do with it without asking you.

| Method | Meaning | Body in request | Body in response | Safe | Idempotent | Cacheable |
| ------ | ------- | --------------- | ---------------- | ---- | ---------- | --------- |
| GET | Retrieve a representation | No meaning | Yes | Yes | Yes | Yes |
| HEAD | GET without the body (headers only) | No | No | Yes | Yes | Yes |
| OPTIONS | Ask what is allowed (also CORS preflight, Day 66) | Rare | Optional | Yes | Yes | No |
| POST | Process this: create, run an action | Yes | Yes | No | **No** | Rarely |
| PUT | Replace the target resource with this representation | Yes | Optional | No | Yes | No |
| PATCH | Apply a partial modification | Yes | Optional | No | **Not guaranteed** | No |
| DELETE | Remove the resource | Rare | Optional | No | Yes | No |

(CONNECT creates a tunnel through a proxy; TRACE echoes the request and should be disabled. You will rarely write handlers for either.)

#### Safe

A method is **safe** if the client does not request, and does not expect, any state change on the server. Safe methods are essentially read-only. This is a contract about *intent*, not about whether the server also writes a log line or a view counter. Why it matters: browsers, crawlers, link-preview bots, antivirus scanners and caches freely send safe requests, including ones nobody clicked. A `GET /orders/42/cancel` **will** be triggered by a prefetcher or a corporate security scanner that follows every link in an email. Never change state on GET.

#### Idempotent

A method is **idempotent** if sending the same request N times has the same *effect on the server's state* as sending it once. Note the wording: the effect, not the response.

- `PUT /products/7 {…}` ten times leaves product 7 in the same state as once. Idempotent.
- `DELETE /products/7` once deletes it. The second time the product is already gone and the server may return 404 instead of 204. The state (product 7 does not exist) is the same, so DELETE is idempotent even though the responses differ.
- `POST /orders` ten times creates ten orders. Not idempotent.
- `PATCH`: `{"name":"Bolt"}` is idempotent in effect, but `{"op":"increment","field":"stock"}` is not. The spec does not guarantee it, so treat PATCH as non-idempotent unless you design it to be.

All safe methods are idempotent. Not all idempotent methods are safe (PUT, DELETE).

**Why idempotency is the most useful word in this table: retries.** Networks lose responses. A client that sent a request and got a timeout cannot know whether the server processed it. If the method is idempotent, the client, a proxy or a library can simply send it again. If it is not (POST), a blind retry might charge a customer twice. This is why payment APIs introduce an `Idempotency-Key` header, which turns a POST into a safely retryable operation (Day 34).

### Status codes: what the server says happened

The first digit is the class. Learn the classes first; then the codes you will use daily.

| Class | Meaning | Who is at fault |
| ----- | ------- | --------------- |
| 1xx | Informational (`100 Continue`, `101 Switching Protocols` for WebSockets) | n/a |
| 2xx | Success | n/a |
| 3xx | Redirection: further action needed | n/a |
| 4xx | **Client error**: the request is wrong; retrying it unchanged will fail again | Client |
| 5xx | **Server error**: the request may be fine; the server failed | Server |

The 4xx/5xx split matters operationally: monitoring alerts on 5xx; a rising 4xx rate means clients are misbehaving or you changed a contract. If you return 500 for a validation error, your error-rate alert fires for something that is not an outage. Conversely, returning 200 with `{"error": …}` hides failures from every tool that reads status codes.

#### Success

| Code | Name | Use it when |
| ---- | ---- | ----------- |
| 200 | OK | Success with a body: GET, or a PUT/PATCH/POST that returns the result |
| 201 | Created | A new resource was created. Include a `Location` header with its URL |
| 202 | Accepted | Work was queued, not finished. Return how to check on it (Days 85, 138) |
| 204 | No Content | Success with **no body**: typical for DELETE and PUT |
| 206 | Partial Content | A range request succeeded (`Range` header; large downloads, Day 87) |

#### Redirection

| Code | Meaning | Method on the follow-up request |
| ---- | ------- | ------------------------------- |
| 301 | Moved permanently | Clients may change POST to GET (historical) |
| 302 | Found (temporary) | Clients may change POST to GET (historical) |
| 303 | See Other | Always GET: the right answer after a POST that created something |
| 307 | Temporary redirect | Method and body preserved |
| 308 | Permanent redirect | Method and body preserved |
| 304 | Not Modified | Not a redirect: "your cached copy is still good" (Day 52) |

Use 307/308 when you must keep the method; 301/302 are ambiguous for non-GET requests for historical reasons.

#### Client errors

| Code | Name | Use it when |
| ---- | ---- | ----------- |
| 400 | Bad Request | The request cannot be parsed or is malformed: invalid JSON, wrong types, missing mandatory header |
| 401 | Unauthorized | **Not authenticated**: no credentials or invalid credentials. Send `WWW-Authenticate` |
| 403 | Forbidden | Authenticated, but **not allowed**. Re-authenticating will not help |
| 404 | Not Found | No such resource (or you choose to hide that it exists) |
| 405 | Method Not Allowed | The path exists but not for this method. Include an `Allow` header |
| 406 | Not Acceptable | Cannot produce a representation the `Accept` header allows |
| 409 | Conflict | The request conflicts with current state: duplicate unique key, edit of a stale version |
| 410 | Gone | Existed once, intentionally removed |
| 412 | Precondition Failed | `If-Match` / `If-Unmodified-Since` did not hold (Day 34) |
| 413 | Content Too Large | Body exceeds your limit |
| 415 | Unsupported Media Type | The body's `Content-Type` is not one you accept |
| 422 | Unprocessable Content | The syntax is fine, but the content is semantically invalid: failed validation rules |
| 428 | Precondition Required | You require `If-Match` and it was missing |
| 429 | Too Many Requests | Rate limited. Include `Retry-After` |

Confusing pairs, decided once:

- **401 vs 403.** 401 means "I do not know who you are" (despite its name, it is about *authentication*). 403 means "I know who you are, and the answer is no" (*authorization*).
- **400 vs 422.** 400 is for a request that is not well-formed (cannot be parsed, wrong shape). 422 is for a request that is well-formed but breaks business or validation rules (`priceMinor` is negative). Many APIs use 400 for both; pick one convention and apply it everywhere. This course uses 400 for unparseable input and 422 for validation failures.
- **404 vs 403 for someone else's resource.** Returning 403 reveals that the resource exists. Returning 404 hides it. Decide per resource (Day 62).
- **404 vs 405.** `/products/7` exists but `DELETE` is not supported: 405 with `Allow: GET, PUT`. An unknown path is 404.
- **409 vs 422.** 409 is about the state of the server (a product with that SKU already exists). 422 is about the content itself.

#### Server errors

| Code | Name | Meaning |
| ---- | ---- | ------- |
| 500 | Internal Server Error | An unexpected failure: a bug, an unhandled exception |
| 501 | Not Implemented | The method or feature is not supported at all |
| 502 | Bad Gateway | A proxy got an invalid or no response from the server behind it |
| 503 | Service Unavailable | Temporarily cannot serve: overloaded, shutting down, dependency down. Add `Retry-After` |
| 504 | Gateway Timeout | A proxy waited too long for the server behind it |

When your service sits behind a load balancer, the three gateway codes tell you where to look: **502**: your process closed the connection, crashed or sent garbage. **503**: nobody healthy to send to, or you deliberately shed load. **504**: the process is alive but too slow.

### Reading the request target

The request target usually takes one of two forms you will meet: **origin-form** (`/v1/products?limit=5`, the path and query, used for normal requests to a server), and **absolute-form** (`http://example.com/path`, used when talking to a proxy). Your Node server sees origin-form in `req.url`. The query string is part of `req.url`; Express parses it for you (Day 17).

## Code

A raw Node server that returns different codes depending on method and path. File `src/day02-status.mjs` (in your lab repo):

```js
import http from 'node:http';

const products = new Map([[1, { id: 1, sku: 'BOLT-1', name: 'Bolt' }]]);

function send(res, status, body, headers = {}) {
  const payload = body === undefined ? '' : JSON.stringify(body);
  res.writeHead(status, {
    ...(payload ? { 'Content-Type': 'application/json' } : {}),
    ...headers,
  });
  res.end(payload);
}

const server = http.createServer((req, res) => {
  const url = new URL(req.url ?? '/', `http://${req.headers.host}`);
  const match = /^\/products\/(\d+)$/.exec(url.pathname);

  if (url.pathname === '/products') {
    if (req.method === 'GET') return send(res, 200, [...products.values()]);
    if (req.method === 'POST') return send(res, 201, { id: 2 }, { Location: '/products/2' });
    return send(res, 405, { error: 'method not allowed' }, { Allow: 'GET, POST' });
  }

  if (match) {
    const id = Number(match[1]);
    const product = products.get(id);
    if (req.method === 'GET' || req.method === 'HEAD') {
      return product ? send(res, 200, product) : send(res, 404, { error: 'not found' });
    }
    if (req.method === 'DELETE') {
      products.delete(id); // idempotent: deleting twice leaves the same state
      return send(res, product ? 204 : 404);
    }
    return send(res, 405, { error: 'method not allowed' }, { Allow: 'GET, HEAD, DELETE' });
  }

  return send(res, 404, { error: 'no such route' });
});

server.listen(3000, () => console.log('listening on :3000'));
```

Run it and try each:

```bash
node src/day02-status.mjs &
curl -i localhost:3000/products/1                  # 200 and the product
curl -i -X DELETE localhost:3000/products/1        # 204, no body
curl -i -X DELETE localhost:3000/products/1        # 404: same state as before, different answer
curl -I localhost:3000/products/1                  # HEAD: headers only. Now 404 since deleted
curl -i -X PUT localhost:3000/products             # 405 with "Allow: GET, POST"
curl -i -X POST localhost:3000/products            # 201 with "Location: /products/2"
```

Expected from the third command:

```text
HTTP/1.1 404 Not Found
Content-Type: application/json
Date: ...
Connection: keep-alive
Keep-Alive: timeout=5
Content-Length: 21

{"error":"not found"}
```

Two things to notice: HEAD must return the same headers GET would, without a body (Node does that for you: it drops the body of a response to a HEAD request); and a 204 must not carry a body, so the helper sends none.

## Build (20 min)

**Goal:** write the API contract for Stockroom before writing any code for it. Writing the contract first forces you to decide semantics once.

**Steps**

1. Create `docs/api-contract.md` in the lab repo. Use the routes in the final HTTP API table of [lab/README.md](../../lab/README.md) (section 4).
2. For every route record: method, path, **safe?**, **idempotent?**, success status, and every error status the route can return, with a one-line reason each (for example `POST /v1/products` → 201 on success; 400 malformed JSON; 409 duplicate SKU; 422 validation).
3. Add a short "decisions" section: 400 vs 422, 404 vs 403 for another customer's order, and what `DELETE` of an already deleted product returns.
4. Create `scripts/check-contract.mjs` (below) and run it. It reads your table and fails if any row breaks the rules from today's lesson.

**Acceptance criteria**

```bash
node scripts/check-contract.mjs
# contract ok: 24 routes checked
```

The script must exit non-zero if you set `POST` to idempotent, if any `GET` is marked unsafe, or if a route has no success status. Try breaking a row to see it fail.

<details>
<summary>Solution</summary>

`docs/api-contract.md` (excerpt; write every row of the lab's API table in this format):

```markdown
| Method | Path | Safe | Idempotent | Success | Errors |
| ------ | ---- | ---- | ---------- | ------- | ------ |
| GET | /health/live | yes | yes | 200 | - |
| POST | /v1/products | no | no | 201 | 400, 401, 403, 409, 413, 415, 422 |
| GET | /v1/products | yes | yes | 200 | 401, 422 |
| GET | /v1/products/:id | yes | yes | 200 | 401, 404 |
| PUT | /v1/products/:id | no | yes | 200 | 400, 401, 403, 404, 412, 422, 428 |
| PATCH | /v1/products/:id | no | no | 200 | 400, 401, 403, 404, 412, 422 |
| DELETE | /v1/products/:id | no | yes | 204 | 401, 403, 404, 409 |
| POST | /v1/orders | no | no | 201 | 400, 401, 403, 409, 422 |
| POST | /webhooks/payments | no | no | 200 | 400, 401 |
```

Decisions (example answers):

- 400 for requests that cannot be parsed (invalid JSON, wrong `Content-Type` is 415); 422 for validation rule failures.
- Another customer's order: 404, so ids cannot be probed.
- `DELETE` of a missing product: 404. The state is the same, which is what idempotent means.
- `PATCH` is marked non-idempotent because a patch may be relative; the lab's patch only sets fields, so it is idempotent in practice, but the contract stays conservative.

`scripts/check-contract.mjs`:

```js
import { readFileSync } from 'node:fs';

const SAFE = new Set(['GET', 'HEAD', 'OPTIONS']);

const lines = readFileSync('docs/api-contract.md', 'utf8').split('\n');
const rows = lines
  .filter((l) => l.startsWith('|') && !l.includes('---') && !l.includes('Method'))
  .map((l) => l.split('|').slice(1, -1).map((c) => c.trim()));

const problems = [];
for (const [method, path, safe, idempotent, success] of rows) {
  const where = `${method} ${path}`;
  if (SAFE.has(method) && safe !== 'yes') problems.push(`${where}: must be safe`);
  if (!SAFE.has(method) && safe === 'yes') problems.push(`${where}: must not be safe`);
  if (method === 'POST' && idempotent === 'yes') problems.push(`${where}: POST is not idempotent`);
  if (['PUT', 'DELETE'].includes(method) && idempotent !== 'yes') problems.push(`${where}: must be idempotent`);
  if (safe === 'yes' && idempotent !== 'yes') problems.push(`${where}: safe implies idempotent`);
  if (!/^[1-3]\d\d$/.test(success)) problems.push(`${where}: missing success status`);
}

if (problems.length > 0) {
  console.error(problems.join('\n'));
  process.exit(1);
}
console.log(`contract ok: ${rows.length} routes checked`);
```

</details>

## Pitfalls

- **State changes on GET.** Link scanners, prefetchers and crawlers will trigger them. Use POST (or DELETE) for anything with a side effect.
- **`200 OK` with an error in the body.** Clients, proxies and dashboards read the status code. If everything is 200, you cannot see failures in your metrics.
- **500 for client mistakes.** A malformed JSON body that ends in an unhandled `SyntaxError` becomes 500 unless something maps it to 400. This repository's error handler maps every error that is not an `AppError` to 500, so such errors surface as 500s. Day 25 covers designing the mapping so this cannot happen.
- **Retrying non-idempotent requests blindly.** A client library with default retries on POST can create duplicates. Make the operation idempotent (a key) before enabling retries.
- **Returning 401 when you mean 403.** A client that receives 401 will try to log in again, in a loop.
- **A body on 204 or 304.** It must not have one. Some clients hang or desynchronize the connection.
- **Treating redirects after POST casually.** 301/302 may turn the follow-up into a GET. Use 303 (go read the result) or 307/308 (repeat the same method).
- **Different status for the same mistake on different routes.** Clients cannot build generic handling. Fix the convention in the contract, as you did today.

## Interview corner

**1. [J] What is the difference between safe and idempotent methods?**
Safe means the request is read-only in intent: it asks for no state change on the server. Idempotent means repeating the same request has the same effect on server state as sending it once. GET is both; PUT and DELETE are idempotent but not safe; POST is neither. Safe implies idempotent, but not the other way round.
*Follow-up: is DELETE idempotent if the second call returns 404?* Yes. Idempotency concerns the resulting state, which is the same (the resource is gone); the response is allowed to differ.

**2. [J] When do you return 401 and when 403?**
401 when the caller is not authenticated: no credentials or invalid ones, and I include `WWW-Authenticate` or a clear code so the client can authenticate. 403 when the caller is known but is not permitted to do this, so logging in again will not change the outcome.
*Follow-up: what do you return when a user asks for another user's order?* Usually 404, so the existence of ids cannot be probed; 403 if revealing existence is acceptable. Whichever I choose, I apply it consistently.

**3. [J] What status code does a successful POST that creates a resource return?**
201 Created, with a `Location` header pointing to the new resource, and usually the representation in the body. If creation is asynchronous, 202 Accepted with a way to check progress.
*Follow-up: and for a successful DELETE?* 204 No Content, with no body, or 200 if I return a body such as the deleted resource.

**4. [M] Why can a client retry a PUT automatically but not a POST?**
A PUT replaces the resource with the given representation, so applying it twice leaves the same state: a retry after a lost response is harmless. A POST usually triggers a new effect each time, so a retry may duplicate it, for example create a second order or take a second payment. To make POST retryable I need an idempotency key that the server uses to recognise and de-duplicate repeats.
*Follow-up: how would the server store the key?* A table or cache keyed by (client, key) holding the request fingerprint and the stored response, written in the same transaction as the effect, with an expiry. Day 34 builds it.

**5. [M] 400 or 422 for a validation error?**
Both are defensible; consistency matters more. I use 400 when the request cannot be parsed at all (invalid JSON, wrong structure) and 422 when it parses but fails validation or business rules, because that lets clients and dashboards separate malformed traffic from rule violations. Whatever I pick goes in the API contract and an error body lists the fields that failed.
*Follow-up: where does 409 fit?* When the request is valid but conflicts with the current state, such as a duplicate SKU or a stale version.

**6. [M] A load balancer returns 502, 503 and 504 at different times. What does each suggest?**
502: the proxy got an invalid response or the connection was closed or reset by my process, for example after a crash, a restart, or an idle-timeout mismatch. 503: no healthy upstream, or my service deliberately refused work because it is overloaded or shutting down. 504: the process is alive but did not answer within the proxy's timeout, so I look at slow queries, a blocked event loop or a stuck dependency.
*Follow-up: how should a client react to 503?* Retry later with backoff, honouring `Retry-After`, because the failure is temporary and the request was not processed.

**7. [S] Design the status-code policy for a public API used by many teams.**
Document one rule set and enforce it centrally: 2xx only for success; 4xx only for caller-fixable problems with a stable machine-readable `code` in one error body shape; 5xx only for failures the caller cannot fix, never leaking internals. Separate 401/403/404 behaviors for protected resources, a 429 with `Retry-After` for limits, 409/412/428 for concurrency control, and 503 with `Retry-After` for load shedding. Enforce it in a single error middleware and verify it with contract tests, so individual handlers cannot invent new conventions. Changing the meaning of an existing code is a breaking change and follows the deprecation process.
*Follow-up: what do you alert on?* The 5xx rate and latency as the primary signals; a sudden change in 4xx by code, since it often means a client deploy or a contract change.

**8. [S] Why is returning 200 with an error body harmful?**
Every generic component (caches, retry logic, load balancer health checks, metrics, clients' error handling) uses the status code. A 200 can be cached and served again; it counts as success in error-rate metrics, so outages become invisible, and clients cannot use standard retry rules. The body can still carry details, but the status must tell the truth.
*Follow-up: what about batch endpoints where some items fail?* Return 200 (or 207) for the batch and report per-item results in the body, documenting it, since the request as a whole did succeed in processing.

## In a real codebase

This repository's central error mapping lives in [src/middlewares/error-handler.ts](../../../../src/middlewares/error-handler.ts) and [src/lib/app-error.ts](../../../../src/lib/app-error.ts). An `AppError` carries a `statusCode`, a machine-readable `code` and optional `details`, and the handler turns it into `{ error: { message, code, details? } }` with that status. Anything that is not an `AppError` becomes a 500 with `INTERNAL_ERROR`, and the real error is logged but not shown to the caller, which is the right way to avoid leaking internals. [src/middlewares/not-found.ts](../../../../src/middlewares/not-found.ts) throws a 404 `AppError` for unmatched routes, so unknown routes use the same body shape as every other error. The trade-off to notice: the mapping is binary (known error or 500), so errors thrown by Express itself, such as a body parser rejecting invalid JSON, do not carry an `AppError` and would be reported as 500. You will fix exactly that kind of gap on Day 25.

## Further reading

- RFC 9110, HTTP Semantics, sections on methods and status codes: https://www.rfc-editor.org/rfc/rfc9110
- MDN, HTTP request methods: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods
- MDN, HTTP response status codes: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status
