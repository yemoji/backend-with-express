# Day 17: The `req` object

**Day 17 · Phase 1: Express core · Week 3 · Level: Junior to Mid**

## Goal

By the end of today you can:

- read everything a handler needs from `req`: params, query (and its Express 5 behavior), body, headers, URL parts, content negotiation helpers;
- explain `trust proxy`, and say exactly how `req.ip`, `req.protocol` and `req.hostname` change with it, and what breaks when it is wrong;
- treat every `req` field as untrusted input.

## Recall (10 min)

1. (Yesterday) A request to `/products/export` is rejected as "invalid id". What happened and how do you fix it?
2. (Two days ago) What does Express do about HEAD requests and about 405?
3. (Nine days ago, Day 8) Why does a long-poll handler that registers an emitter listener need `res.on('close', …)`?

<details>
<summary>Answers</summary>

1. `/products/:id` was registered before `/products/export`, so `export` was captured as an id. Register fixed paths before parameterized ones.
2. A GET route also answers HEAD (Node drops the body). Express does **not** generate 405; a wrong method on a known path falls through to the 404 handler unless you add a `.all(methodNotAllowed(...))`.
3. To remove the listener when the client disconnects before the event; otherwise listeners accumulate and hold the response objects (a leak).

</details>

## Concept (25 min)

### `req` is Node's `IncomingMessage`, extended

Express adds properties and methods to the object Node passes to the request listener. All of Node's own members still exist (`req.headers`, `req.method`, `req.socket`, the readable stream interface). The ones Express adds are what you use daily:

| Field | Type | Meaning |
| ----- | ---- | ------- |
| `req.params` | `Record<string, string>` (wildcards: `string[]`) | Path parameters, URL-decoded |
| `req.query` | parsed object | The query string, parsed |
| `req.body` | `unknown`/`undefined` | Set by body-parsing middleware; **`undefined` if nothing parsed it** (Express 5) |
| `req.get(name)` / `req.header(name)` | `string \| undefined` | A header, case-insensitive |
| `req.method` | `string` | Upper-case method |
| `req.path` | `string` | Path without the query string, relative to where the current router is mounted |
| `req.originalUrl` | `string` | The original path **and query**, never rewritten |
| `req.baseUrl` | `string` | The mount path of the current router (Day 19) |
| `req.url` | `string` | The URL as seen by the current middleware (mount prefix removed) |
| `req.ip`, `req.ips` | `string`, `string[]` | Client address(es), see `trust proxy` below |
| `req.protocol`, `req.secure` | `'http' \| 'https'`, `boolean` | Scheme, see `trust proxy` |
| `req.hostname`, `req.host` | `string` | Host name without / with the port |
| `req.cookies`, `req.signedCookies` | object | Only after `cookie-parser` (Day 27) |
| `req.is(type)` | `string \| false \| null` | Does the body's `Content-Type` match? |
| `req.accepts(types)` | `string \| false` | Best match for the `Accept` header |
| `req.fresh`, `req.stale` | `boolean` | Is the client's cached copy still valid (conditional GET)? |
| `req.app`, `req.res`, `req.route` | | The app, the response, the matching route |

### Route parameters

`req.params` comes from the matched pattern (Day 16). Always strings, already decoded, and wildcards give arrays. Convert and validate before using.

### The query string

```text
GET /products?q=bolt&limit=10&tag=a&tag=b&sort[by]=name
```

Express 5's default **query parser is `simple`**, built on Node's `querystring`:

```ts
req.query;  // { q: 'bolt', limit: '10', tag: ['a', 'b'], 'sort[by]': 'name' }
```

Three facts, all verified on Express 5.2.1:

1. **Values are strings, or arrays of strings** when a key repeats. `?limit=10` gives `'10'`, never `10`. `?tag=a&tag=b` gives an array, and a client can force an array into a place where your code expects a string (`?q=a&q=b`), which is a classic source of `TypeError` and of validation bypasses. Always check the type.
2. **Bracket notation is not nested** under the simple parser: `sort[by]` is the literal key `'sort[by]'`. Express 4's default "extended" parser (the `qs` library) turned it into `{ sort: { by: 'name' } }`. You can restore it with `app.set('query parser', 'extended')`, but nested query objects (and deeply nested arrays) widen your attack surface and make validation harder (Day 65); most APIs should keep `simple` and use flat parameters.
3. **`req.query` is a read-only getter** in Express 5. Assigning to it (`req.query = {...}`, a trick some middleware used in Express 4 to replace the parsed query) throws `TypeError: Cannot set property query of #<IncomingMessage> which has only a getter`. And **it re-parses the URL on every access** (the Express 5 source runs the parser inside the getter), so read it once into a local variable in hot paths. A validation middleware therefore stores its result somewhere else (`res.locals.query`, a typed `req.validated`), not back on `req.query` (Day 31).

TypeScript types `req.query.limit` as `string | ParsedQs | (string | ParsedQs)[] | undefined`: honest, and a nudge to validate.

### The body

`req.body` is filled by **body-parsing middleware** (`express.json()`, `express.urlencoded()`, `express.raw()`, `express.text()`; Day 22). In Express 5 it is `undefined` until a parser has run and found something to parse. Express 4 initialised it to `{}` after `express.json()` even without a body, so `if (req.body.name)` "worked" then and throws a `TypeError` now. Parsers read the body **once**: a second parser or a webhook that needs the raw bytes must be mounted **instead of**, not after, the JSON parser for that route (Day 69).

### Headers

```ts
req.get('Authorization');            // string | undefined, case-insensitive
req.headers['x-request-id'];         // string | string[] | undefined  (Node's raw view, lower-case keys)
```

Prefer `req.get()` for single values: it returns `string | undefined`. `req.headers[...]` can be an array for some headers, and the type forces you to handle it. As always, headers are client input.

### URL pieces in a mounted router

```text
app.use('/api', router);   router.get('/products/:id', …);    request: GET /api/products/7?x=1

in the handler:
  req.originalUrl  '/api/products/7?x=1'     full, as received
  req.baseUrl      '/api'                    where this router is mounted
  req.path         '/products/7'             path within the router, no query
  req.url          '/products/7?x=1'         path within the router, with query
```

Use `req.originalUrl` for logging and for building redirects or links; `req.path` for matching logic inside a router.

### Where is the client? `trust proxy`

Your service almost never talks to the end user directly: a load balancer, CDN or gateway sits in front and opens a **new** TCP connection to you. So `req.socket.remoteAddress` is the proxy's address, and the TCP connection is plain HTTP even if the user used HTTPS. Proxies pass the original facts in headers:

```text
X-Forwarded-For:   203.0.113.9, 10.0.0.2      client, then each proxy that appended the previous hop
X-Forwarded-Proto: https
X-Forwarded-Host:  api.example.com
```

Each proxy **appends** the address it received the request from to `X-Forwarded-For`. But the header is just text, and **a client can send its own** `X-Forwarded-For: 1.2.3.4`. If you believe it blindly, anyone can pretend to be any IP address.

Express resolves this with the **`trust proxy` setting**: it decides which hops you trust to have told the truth. With the default (`false`, no proxy trusted) Express ignores the forwarded headers completely. I ran the same request, with the three headers above, against one app under four settings (the connecting socket was `::1`, loopback):

| `app.set('trust proxy', …)` | `req.ip` | `req.ips` | `req.protocol` | `req.hostname` |
| --------------------------- | -------- | --------- | -------------- | -------------- |
| not set (`false`) | `::1` | `[]` | `http` | `localhost` |
| `'loopback'` | `10.0.0.2` | `['10.0.0.2']` | `https` | `api.example.com` |
| `1` | `10.0.0.2` | `['10.0.0.2']` | `https` | `api.example.com` |
| `true` | `203.0.113.9` | `['203.0.113.9','10.0.0.2']` | `https` | `api.example.com` |

How to read it:

- **Not set:** you see the proxy, not the user. Behind a load balancer, `req.ip` is the same for every client: per-IP rate limiting (Day 67) throttles *everyone* at once, and audit logs are useless.
- **`'loopback'`** (also `'linklocal'`, `'uniquelocal'`, an IP, a subnet like `'10.0.0.0/8'`, or a list): trust the hop if the connecting address is in that set. Express walks `X-Forwarded-For` from the **right**, skipping trusted addresses, and takes the first untrusted one as the client. Here `10.0.0.2` is not loopback, so it is the first untrusted address, and the stricter answer is that the *left* entry `203.0.113.9` cannot be proven.
- **A number `n`:** trust exactly the `n` closest hops. With one load balancer in front, `1` is the usual correct setting: the address the balancer saw is the client.
- **`true`:** trust everything, so the **leftmost** entry of `X-Forwarded-For` is taken as the client, and that is the value the client typed. This is the setting you must **not** use on a service that is reachable without a proxy, or behind a proxy that does not overwrite the header, because it makes `req.ip` attacker-controlled.

Rules of thumb:

1. Know your topology: how many proxies sit between the client and your process, and which addresses they come from.
2. Configure the **smallest** trust that matches it: a hop count or the proxies' CIDR range.
3. Make sure the outermost proxy **overwrites or appends** `X-Forwarded-*`, and that the service is **not reachable except through the proxy** (network rules).
4. Settings affect more than IPs: `req.protocol` and `req.secure` decide whether cookies marked `secure` are set by libraries (`express-session` with `proxy`), and what scheme generated absolute URLs use.

`req.host` (Express 5) includes the port (`localhost:9905` in the run above); `req.hostname` strips it. Express 4's `req.host` removed the port, a small change that breaks code comparing it to a bare host name.

### Content helpers

```ts
req.is('json');                          // 'json' if Content-Type is application/json, else false (null if no body)
req.accepts(['json', 'html']);           // best match for the Accept header, or false
req.accepts('text/csv');
req.fresh;                               // true when If-None-Match/If-Modified-Since says the client's copy is current
```

You rarely call `req.fresh` yourself: `res.send`/`res.json` use it to produce 304s automatically.

## Code

A dev-only endpoint that shows what Express sees. `src/day17/inspect.ts`:

```ts
import express from 'express';

const proxy = process.env.TRUST_PROXY;
const app = express();
if (proxy !== undefined) app.set('trust proxy', /^\d+$/.test(proxy) ? Number(proxy) : proxy === 'true' ? true : proxy);

const REDACTED = new Set(['authorization', 'cookie', 'proxy-authorization']);

app.get('/inspect/:id', (req, res) => {
  const query = req.query; // read once: the getter parses on every access
  res.json({
    params: req.params,
    query,
    ip: req.ip,
    ips: req.ips,
    socketAddress: req.socket.remoteAddress,
    protocol: req.protocol,
    hostname: req.hostname,
    host: req.host,
    originalUrl: req.originalUrl,
    path: req.path,
    accepts: req.accepts(['json', 'html']),
    headers: Object.fromEntries(
      Object.entries(req.headers).map(([k, v]) => [k, REDACTED.has(k) ? '[redacted]' : v]),
    ),
  });
});

app.listen(3000, () => console.log(`listening on :3000, trust proxy = ${proxy ?? 'false'}`));
```

Try the three settings (stop and restart between them):

```bash
H1='X-Forwarded-For: 203.0.113.9, 10.0.0.2'
H2='X-Forwarded-Proto: https'

npx tsx src/day17/inspect.ts &                                         # not set
curl -s "localhost:3000/inspect/7?x=1&x=2" -H "$H1" -H "$H2" | jq '{ip,ips,protocol,query}'
# { "ip": "::1", "ips": [], "protocol": "http", "query": { "x": ["1","2"] } }

TRUST_PROXY=1 npx tsx src/day17/inspect.ts &
curl -s localhost:3000/inspect/7 -H "$H1" -H "$H2" | jq '{ip,ips,protocol}'
# { "ip": "10.0.0.2", "ips": ["10.0.0.2"], "protocol": "https" }

TRUST_PROXY=true npx tsx src/day17/inspect.ts &
curl -s localhost:3000/inspect/7 -H 'X-Forwarded-For: 1.2.3.4' | jq .ip
# "1.2.3.4"    <- spoofed: the client chose its own IP
```

On Windows or in Docker you may see `::ffff:127.0.0.1` instead of `::1` for a local client.

## Build (20 min)

**Goal:** make `GET /products` read validated query parameters, configure `trust proxy` from the environment, and add the dev-only request inspector.

**Steps**

1. Add `TRUST_PROXY` to `src/config.ts`: unset or `false` means `false`; `true`; a non-negative integer means that many hops; any other value is passed through as a string (for example `loopback` or `10.0.0.0/8`). Apply it in `createApp({ trustProxy })` with `app.set('trust proxy', …)`. Add it to `.env.example` with a comment explaining the danger of `true`.
2. In `GET /products`, read `q` and `limit` from the query. `q` must be a string of at most 100 characters if present; if a client sends `?q=a&q=b` (an array), respond `400 BAD_QUERY`. `limit` defaults to 20, must be an integer from 1 to 100; otherwise `400 BAD_QUERY` with a message naming the parameter. Apply both to the list result (`limit` truncates the list for now; Day 30 builds real pagination). Read `req.query` once.
3. Add `GET /_debug/request` (only when `NODE_ENV !== 'production'`) that returns the fields from the inspector above, with `authorization`, `cookie` and `x-api-key` redacted.
4. In `notes/day-017.md`, record the output of `/_debug/request` under `TRUST_PROXY` unset, `1` and `loopback`, with the same forwarded headers, and write which setting you would use behind (a) one load balancer, (b) a CDN plus a load balancer, (c) no proxy.

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/products?limit=abc"        # 400
curl -s "localhost:3000/products?limit=abc" | jq -r .error.code                      # BAD_QUERY
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/products?q=a&q=b"          # 400
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/products?limit=0"          # 400
curl -s "localhost:3000/products?limit=1" | jq length                                # 1
curl -s "localhost:3000/products?q=BOLT" | jq length                                 # case-insensitive match

curl -s localhost:3000/_debug/request -H 'Authorization: Bearer secret' | jq -r .headers.authorization   # [redacted]
TRUST_PROXY=1 npm run dev &
curl -s localhost:3000/_debug/request -H 'X-Forwarded-For: 203.0.113.9, 10.0.0.2' | jq -r .ip           # 10.0.0.2
TRUST_PROXY=abc,def npm run dev           # still starts; Express reads it as a list of names (check what happens and write it down)
```

<details>
<summary>Solution</summary>

`src/config.ts` addition:

```ts
export type TrustProxySetting = boolean | number | string;

export function parseTrustProxy(raw: string | undefined): TrustProxySetting {
  if (raw === undefined || raw === '' || raw === 'false') return false;
  if (raw === 'true') return true;
  if (/^\d+$/.test(raw)) return Number(raw);
  return raw; // 'loopback', '10.0.0.0/8', 'loopback, 10.0.0.0/8'
}
```

`src/app.ts`:

```ts
export interface AppDeps {
  store: ProductStore;
  trustProxy?: TrustProxySetting;
  nodeEnv?: NodeEnv;
}

export function createApp({ store, trustProxy = false, nodeEnv = 'development' }: AppDeps): express.Express {
  const app = express();
  app.disable('x-powered-by');
  app.set('trust proxy', trustProxy);
  app.use(express.json({ limit: '16kb' }));

  app.get('/products', (req, res) => {
    const query = req.query;                       // read once
    const q = parseSingleString(query.q, 'q', 100);
    const limit = parseLimit(query.limit);
    res.json(store.list(q).slice(0, limit));
  });

  if (nodeEnv !== 'production') {
    const REDACTED = new Set(['authorization', 'cookie', 'proxy-authorization', 'x-api-key']);
    app.get('/_debug/request', (req, res) => {
      res.json({
        ip: req.ip, ips: req.ips, socketAddress: req.socket.remoteAddress,
        protocol: req.protocol, hostname: req.hostname, originalUrl: req.originalUrl,
        headers: Object.fromEntries(Object.entries(req.headers).map(([k, v]) => [k, REDACTED.has(k) ? '[redacted]' : v])),
      });
    });
  }
  return app;
}

function badQuery(message: string): AppError {
  return new AppError(400, 'BAD_QUERY', message);
}

function parseSingleString(value: unknown, name: string, max: number): string | undefined {
  if (value === undefined) return undefined;
  if (typeof value !== 'string') throw badQuery(`${name} must be a single string`);
  if (value.length > max) throw badQuery(`${name} must be at most ${max} characters`);
  return value;
}

function parseLimit(value: unknown): number {
  if (value === undefined) return 20;
  if (typeof value !== 'string' || !/^\d+$/.test(value)) throw badQuery('limit must be an integer');
  const n = Number(value);
  if (n < 1 || n > 100) throw badQuery('limit must be between 1 and 100');
  return n;
}
```

Notes: `typeof value !== 'string'` is the check that rejects both arrays (`?q=a&q=b`) and, under the extended parser, objects (`?q[x]=1`); that single check is why query validation starts with the type, not the value. `?limit=` (empty) is a string that fails the digit test, so it is a 400 too. Passing `abc,def` as `TRUST_PROXY` makes Express interpret it as a comma-separated list of trusted address names; unknown names are treated as IPs and the app starts, but nothing matches, so nothing is trusted: a *silent* misconfiguration. Day 33 adds startup validation so such a value is refused.

</details>

## Pitfalls

- **Treating query values as numbers.** They are strings or arrays; `limit + 1` becomes `'101'` for `?limit=10`... or worse for `?limit=1&limit=2` (an array coerced to `'1,21'`).
- **Reading `req.query` in a loop or many times.** It re-parses each time in Express 5.
- **Assigning to `req.query` or `req.params` in middleware.** `req.query` throws in Express 5; set values on `res.locals` or a typed property.
- **`trust proxy = true` on a public service.** `req.ip` becomes whatever the client sends.
- **No `trust proxy` behind a load balancer.** Every request looks like it came from the balancer: broken rate limits, useless audit logs, `req.secure` false so `Secure` cookies are never set.
- **Wrong hop count.** Off by one means trusting the client's own `X-Forwarded-For` entry, or ignoring the real one.
- **Reading `X-Forwarded-For` yourself.** `req.header('x-forwarded-for')` gives the raw client-controlled string. Use `req.ip` with a correct `trust proxy`.
- **Logging whole headers.** `Authorization` and `Cookie` end up in logs. Redact.
- **Relying on `req.body` being an object** when no parser ran or the content type did not match: it is `undefined` in Express 5.
- **Using `req.hostname` for security decisions** (building password-reset links from it): with `trust proxy` or a spoofed `Host` it is attacker-influenced. Use a configured public base URL.

## Interview corner

**1. [J] How do you read path parameters, query parameters and the body in Express?**
`req.params` for `/products/:id`, `req.query` for `?limit=10`, and `req.body` once a body parser such as `express.json()` has run. Params and query values are strings (or arrays), and the body is `undefined` if nothing parsed it, so all three need validation.
*Follow-up: what is `req.body` if the client sends no body in Express 5?* `undefined` (Express 4 gave `{}`).

**2. [J] What is the difference between `req.path`, `req.url` and `req.originalUrl`?**
`originalUrl` is the full path and query as received and never changes; `url` is the path and query relative to the current mount point; `path` is the path without the query, relative to the router. Inside a router mounted at `/api`, `originalUrl` is `/api/products?x=1`, `url` is `/products?x=1` and `path` is `/products`.
*Follow-up: which one should logs use?* `originalUrl`, so the mount prefix is not lost.

**3. [J] A client sends `?tag=a&tag=b` and your code calls `req.query.tag.toLowerCase()`. What happens?**
`tag` is an array, so `toLowerCase` is not a function and the handler throws (a 500). I validate the query's type, or parse it with a schema that accepts a string or array and normalizes it.
*Follow-up: how is this a security issue?* Unexpected types bypass naive checks and can cause errors or logic flaws; arrays and nested objects (with the extended parser) are used to dodge validation.

**4. [M] What does `trust proxy` do, and what goes wrong when it is misconfigured?**
It tells Express which proxy hops to trust to have set `X-Forwarded-For`, `-Proto` and `-Host`; with it, `req.ip`, `req.protocol` and `req.hostname` reflect the original client, without it they show the proxy. Not set behind a balancer: all clients share one IP and `req.secure` is false. Set to `true`: the client can forge its IP by sending its own header. The right setting is the exact number of hops or the proxies' address range.
*Follow-up: how does Express choose the client address from `X-Forwarded-For`?* It starts at the right end, skipping addresses it trusts, and takes the first untrusted one; with `true` it takes the leftmost.

**5. [M] Why did Express 5 make `req.query` read-only, and what do you do instead of reassigning it?**
Assigning to it was a common way for middleware to replace the parsed query with a validated version, which made the origin of values unclear and fought the lazy parsing. In Express 5 it is a getter that parses the URL on access. Validation middleware should store the validated result separately (`res.locals`, or a typed `req.validated` via declaration merging) and handlers read from there.
*Follow-up: how do you restore nested query objects?* `app.set('query parser', 'extended')`, which uses `qs`; I avoid it unless the API needs it, since nested input widens the attack surface.

**6. [M] You rate-limit by `req.ip`, but all users get throttled together after a deploy behind a new load balancer. Why?**
`trust proxy` is not set (or the hop count is wrong), so `req.ip` is the balancer's address for every request, and all clients share one counter. Configure `trust proxy` with the number of hops (or the balancer's range), verify with a debug endpoint, and make sure the balancer overwrites `X-Forwarded-For` rather than passing a client-supplied one through.
*Follow-up: how do you test it?* An integration test that sends `X-Forwarded-For` with the setting on and off and asserts `req.ip`, plus a deployment smoke test against the real balancer.

**7. [S] Design the client-identification strategy for rate limiting and audit logging behind CDN → load balancer → gateway → service.**
Three trusted hops. Configure `trust proxy` to the exact count (or the CIDR ranges of the gateway, balancer and CDN), ensure each hop appends rather than trusts incoming forwarded headers (the CDN should set the true client IP in a dedicated header such as `CF-Connecting-IP` or overwrite `X-Forwarded-For`), and restrict network access so the service accepts connections only from the gateway. Rate limit by the authenticated principal first (API key or user id), by IP second, because IPs are shared (corporate NAT, mobile carriers) and spoofable when misconfigured. Log both the resolved IP and the full forwarded chain for audits, test the configuration with real requests, and re-verify after any infrastructure change.
*Follow-up: what if the gateway cannot be trusted to strip incoming headers?* Then trust only the specific header the CDN sets with a signature or shared secret, or verify a token the gateway adds; do not infer identity from addresses.

**8. [S] What validation do you apply at the very edge of a handler before using `req` data, and why before the service layer?**
Presence and type of every parameter (string versus array versus object), format and range (integer bounds, enumerations, lengths), and size, using a schema so the rules are declared once; then pass typed, trusted values to the service. The service layer should not have to know HTTP or defend against `req` oddities, and a single edge keeps error responses consistent (one 400/422 shape). It also contains security risk: injection, type confusion and resource-exhaustion inputs are stopped in one place.
*Follow-up: what do you do about values you cannot validate fully (free text)?* Bound length, normalize, store as data and encode on output, parameterize every query and never build commands or paths from it.

## In a real codebase

The repository has no `trust proxy` setting: [src/app.ts](../../../../src/app.ts) never calls `app.set('trust proxy', …)`, so Express reports `req.ip` as the address of whatever connects to the process, which in production is the API gateway. You can see the practical consequence in [src/middlewares/diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts), which logs `req.header('x-forwarded-for') ?? req.ip` for diagnostics access: it reads the forwarded header directly, because without `trust proxy` the value of `req.ip` would be the gateway. That works only if the gateway sets or sanitises the header; since the header is client-controlled text, the log line is evidence, not proof, of who called. Configuring `trust proxy` with the gateway's hop count would make `req.ip` correct and let you drop the manual header read. For query input the repository takes the stricter route recommended today: `parseWithSchema` in [src/lib/validate.ts](../../../../src/lib/validate.ts) runs a Zod schema over `req.query` and answers `400 VALIDATION_ERROR` with the flattened errors, so types and ranges are checked once at the edge, before any service code, and the handler receives typed values. Day 31 builds the same approach in Stockroom.

## Further reading

- Express documentation, "Express behind proxies": https://expressjs.com/en/guide/behind-proxies.html
- Express 5 API reference, `req`: https://expressjs.com/en/5x/api.html#req
- MDN, `X-Forwarded-For`: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For
