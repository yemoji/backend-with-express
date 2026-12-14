# Day 111: API gateway and BFF patterns; service-to-service auth

**Day 111 · Phase 5: Performance and scale · Week 16 · Level: Senior**

## Goal

By the end of today you can:

- explain what an API gateway does and does not do, and build the one piece that most often goes wrong: **identity injected by the gateway** that a service can trust (stripping, signing, network boundaries);
- design a **BFF** (backend for frontend) endpoint that aggregates several services with parallel calls, per-call deadlines and partial responses, and say when a BFF is better than a generic API or GraphQL;
- authenticate **service to service** with short-lived tokens bound to an audience or with mutual TLS, and explain the confused-deputy problem they prevent.

## Recall (10 min)

1. (Day 110) Why should every gRPC call carry a deadline, and what happens without one?
2. (Day 104) A page calls three dependencies. How do you divide the request's time budget between them?
3. (Day 62) What is a gateway-injected identity header, and what must be true for a service to trust it?

<details>
<summary>Answers</summary>

1. Without a deadline a call waits as long as the server takes (3 s in the Day 110 test, forever for a hung server), holding the caller's request and resources. A deadline bounds it, is sent to the server as `grpc-timeout` so the server can stop work, and should come from the caller's remaining budget.
2. Run independent calls in parallel, so the budget is the slowest call, not the sum; give each call `min(its own limit, remaining − margin)`; decide which calls are required and which are optional, and give optional ones a short timeout so the page can be served without them.
3. A gateway authenticates the user and forwards the identity to internal services in a header. The service may trust it only if nobody else can set it: the gateway removes any client-supplied copy, the service is not reachable except through the gateway (network policy), and ideally the header is signed or the hop is authenticated (mTLS) so that a service can verify it came from the gateway.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0, in one process with several HTTP servers on different ports; certificates from OpenSSL 3.5.5 (a throw-away CA). The gateway is a 20-line Node proxy written for the demonstration, not a product.

### What an API gateway is

A gateway is the single entry point in front of a set of services. It concentrates the **cross-cutting** work that every request needs and that you do not want in every service:

| Concern | At the gateway | Still in each service |
| ------- | -------------- | --------------------- |
| TLS termination, HTTP/2 to clients | yes | internal TLS if the network is not trusted |
| Routing (`/v1/orders/*` -> orders service) | yes | |
| Authentication (validate the token, session or API key) | yes | verify the identity it receives |
| Authorization | coarse (is this route allowed for this client?) | **fine-grained** (may this user see *this* order? Day 62) |
| Rate limiting, quotas, load shedding | per client and per route (Day 101) | per resource (Day 104) |
| Request id, tracing headers | creates them | propagates them (Days 79, 82) |
| Request/response size limits, timeouts | yes | yes |
| CORS, security headers | often | for anything reachable directly |
| Aggregation across services | **no** (that is a BFF's job) | |
| Business logic | **no** | yes |

The two most common mistakes are opposite: a gateway so thin that every service re-implements authentication differently, and a gateway that grows business rules and becomes a monolith that every team must change.

### Identity injection: the trust problem

The gateway validates the user's token once and forwards `X-User-Info: {"id":"alice","isAdmin":false}` to the service, which reads it instead of validating tokens itself (this repository works exactly this way, see the end). The header is plain text. Who else can set it? Measured with an API that requires `isAdmin` for a report, and Alice, who is not an admin, sending her own forged header `{"id":"alice","isAdmin":true}`:

```text
alice through a gateway that forwards client headers           200 {"report":"top secret","for":"alice"}
alice through a gateway that strips them                       403 {"error":"admins only"}
alice straight to the API (bypassing the gateway), trust       200 {"report":"top secret","for":"alice"}
alice straight to the API, signed identity required            401 {"error":"bad identity signature"}
alice through the signing gateway                              403 {"error":"admins only"}
```

Three defences, and you need more than one:

1. **The gateway strips every client-supplied identity header** before adding its own. My first gateway only added the header when it was missing, so the client's forged copy won: one line, full privilege escalation.
2. **The service is reachable only through the gateway**: network policy, private subnets, a firewall. If an attacker (or a compromised neighbour) can reach the service directly, a stripping gateway does not help (line 3).
3. **The service verifies that the identity came from the gateway**: a signature over the header (HMAC with a shared secret, or the gateway's private key, plus a timestamp against replay, Day 62 and Day 69), a signed JWT minted by the gateway, or an authenticated hop (mTLS, below). Line 4 shows the forged header rejected even when the service is reached directly.

### BFF: backend for frontend

A **BFF** is a server-side service owned by (or for) one client type, such as the web app, a mobile app or a partner integration, that shapes the API for that client: one endpoint per screen, aggregating several services, trimming fields, adapting to the client's release cycle. It sits behind the gateway (or is part of it) and in front of the domain services.

Aggregation is where BFFs earn their keep and where they create latency. A page needs orders (40 ms), stock (30 ms) and recommendations (40 ms, but 10 % of calls take 1 s); 200 page loads:

```text
sequential                                       p50 140 ms  p99 1,110 ms  pages without recommendations 0/200
parallel                                         p50  47 ms  p99 1,018 ms  pages without recommendations 0/200
parallel + 200 ms timeout on the optional call   p50  47 ms  p99   215 ms  pages without recommendations 19/200
```

- **Parallel** calls turn the sum into the maximum (140 → 47 ms at the median) but leave the tail to the slowest dependency: one slow recommendations call in ten makes the p99 a full second.
- **Required vs optional**: orders and stock are required (fail the page or return an error for that part); recommendations are optional. A short timeout on the optional call and `Promise.allSettled` cut the p99 from 1,018 to 215 ms; 19 of 200 pages were served without recommendations, which is a product decision you make explicitly ("render the page without the carousel") rather than an accident.
- The response says which parts are missing (`{ recommendations: null, partial: ["recommendations"] }`), so the client can render a placeholder and monitoring can count degraded pages.

When to choose what:

| Situation | Choice |
| --------- | ------ |
| One client, one team, a modest model | a plain REST API, maybe with `include`/`fields` parameters |
| Several client types with different screens, each team owning its client | **a BFF per client type** |
| Many clients that need flexible shapes over a connected model | GraphQL (Day 109), possibly as the BFF layer |
| Partners and public consumers | a stable, versioned public REST API (Day 127), not a BFF |

A BFF that starts containing business rules (prices, stock decisions) is a second domain service in disguise; keep it to composition and presentation.

### Service-to-service authentication

Inside the system, a service receiving a call must know **which service is calling** (and, separately, on behalf of which user). Two mainstream mechanisms:

**1. Short-lived service tokens** (OAuth 2.0 client credentials, Day 61, or an internal token service): the calling service obtains a signed token with `sub` = its own identity, `aud` = the target service, and a short `exp`, caches it until shortly before expiry, and sends it as `Authorization: Bearer`. The receiver verifies signature, issuer, **audience** and expiry. Measured with Ed25519-signed JWTs:

```text
orders-svc receives a token for orders-svc    -> ok, caller api
payments-svc receives the same token          -> wrong audience (orders-svc)
an expired token                              -> expired
a tampered payload                            -> bad signature
cost: verify 111.7 µs, sign 47.3 µs per token
```

The **audience check** prevents the *confused deputy*: without it, a token that service A was given to call orders could be replayed by orders (or anyone who sees it) to call payments with A's authority. Verification cost about 0.1 ms per request here; cache verified tokens by their signature for their lifetime if that matters, and cache *issued* tokens on the caller (signing one per request is wasteful).

**2. Mutual TLS**: both ends present certificates issued by an internal CA, and each verifies the other. The service's identity is the certificate's subject (or a SPIFFE ID in its SAN, in service meshes). Measured:

```text
api with its client certificate     -> 200 {"hello":"api"}            (the server read CN=api from the peer certificate)
a client without a certificate      -> error: ERR_SSL_TLSV13_ALERT_CERTIFICATE_REQUIRED
a client that does not trust our CA -> error: SELF_SIGNED_CERT_IN_CHAIN
```

mTLS authenticates the **connection** and encrypts it; tokens authenticate the **request** and can carry claims (scopes, the end user). Meshes (Istio, Linkerd) give you mTLS between every pair of services without code changes, including certificate rotation, which is the hard part when you do it yourself (certificates expire; the Day 6 rule "secrets rotate" applies). Many systems use both: mTLS for the transport, a token for the caller's permissions and the end user's identity.

**The end user's identity across hops**: forward it explicitly, signed (the gateway's signed header, or a token exchange that produces a token for the downstream audience on behalf of the user). Never let a service accept "act on behalf of user X" from a caller it has not authenticated, or the internal network becomes one trust zone where any compromised service is every user.

### Express 4 vs 5

Nothing differs here, except the usual: in Express 4 an `async` middleware that verifies a token and throws after an `await` does not reach the error handler without a wrapper (Day 24).

## Code (20 min)

Install: `npm i express` and `npm i -D typescript @types/node @types/express`; OpenSSL for the certificates. Type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`); run with `node exp.ts` (Node 22.18+) or `npx tsx exp.ts`.

### A throw-away internal CA

```bash
mkdir certs && cd certs
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout ca.key -out ca.crt -days 30 -subj "/CN=stockroom-internal-ca"
for n in api orders-svc; do
  openssl req -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout $n.key -out $n.csr -subj "/CN=$n"
  printf "subjectAltName=DNS:localhost,DNS:$n,IP:127.0.0.1\n" > $n.ext
  openssl x509 -req -in $n.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out $n.crt -days 30 -extfile $n.ext
done
cd ..
```

In Git Bash on Windows prefix the `openssl` commands with `MSYS_NO_PATHCONV=1`, or the `-subj "/CN=..."` argument is rewritten into a Windows path. Never commit `*.key`.

### The four experiments

```ts
// exp.ts: gateway identity injection, a BFF aggregation, service tokens and mTLS (all in one process for the demo)
import http from 'node:http';
import https from 'node:https';
import fs from 'node:fs';
import crypto from 'node:crypto';
import express from 'express';
import { setTimeout as sleep } from 'node:timers/promises';

const listen = (app: http.RequestListener, port: number) => new Promise<http.Server>((r) => { const s = http.createServer(app); s.listen(port, '127.0.0.1', () => r(s)); });
const b64url = (b: Buffer | string) => Buffer.from(b).toString('base64url');

// ======================================================================================================================
console.log('--- E1: identity injected by a gateway');
const GATEWAY_SECRET = crypto.randomBytes(32);
const sign = (payload: string, ts: number) => crypto.createHmac('sha256', GATEWAY_SECRET).update(`${ts}.${payload}`).digest('base64url');

// the API: MODE=trust believes X-User-Info; MODE=signed also requires X-User-Info-Signature over (timestamp, payload)
function makeApi(mode: 'trust' | 'signed'): express.Express {
  const api = express();
  api.get('/v1/admin/report', (req, res) => {
    const raw = req.get('x-user-info');
    if (!raw) { res.status(401).json({ error: 'no identity' }); return; }
    if (mode === 'signed') {
      const ts = Number(req.get('x-user-info-ts')); const sig = req.get('x-user-info-signature') ?? '';
      const expected = sign(raw, ts);
      const fresh = Math.abs(Date.now() - ts) < 30_000;
      if (!fresh || sig.length !== expected.length || !crypto.timingSafeEqual(Buffer.from(sig), Buffer.from(expected))) { res.status(401).json({ error: 'bad identity signature' }); return; }
    }
    const user = JSON.parse(raw) as { id: string; isAdmin: boolean };
    if (!user.isAdmin) { res.status(403).json({ error: 'admins only' }); return; }
    res.json({ report: 'top secret', for: user.id });
  });
  return api;
}

// the gateway: verifies the user's token (stand-in: a lookup), then forwards with the identity header.
// strip=false reproduces the bug where a client-supplied X-User-Info survives.
function makeGateway(upstreamPort: number, opts: { strip: boolean; sign: boolean }): http.RequestListener {
  const TOKENS: Record<string, { id: string; isAdmin: boolean }> = { 'tok-alice': { id: 'alice', isAdmin: false } };
  return (req, res) => {
    const user = TOKENS[(req.headers.authorization ?? '').replace('Bearer ', '')];
    if (!user) { res.writeHead(401); res.end(); return; }
    const headers: http.OutgoingHttpHeaders = { ...req.headers };
    if (opts.strip) for (const h of Object.keys(headers)) if (h.startsWith('x-user-info')) delete headers[h];
    delete headers.authorization;                                          // the user's token stops at the edge
    const payload = JSON.stringify(user);
    if (!headers['x-user-info']) headers['x-user-info'] = payload;          // without stripping, a client's header wins
    if (opts.sign) { const ts = Date.now(); headers['x-user-info-ts'] = String(ts); headers['x-user-info-signature'] = sign(String(headers['x-user-info']), ts); }
    const up = http.request({ host: '127.0.0.1', port: upstreamPort, path: req.url, method: req.method, headers }, (r) => { res.writeHead(r.statusCode ?? 502, r.headers); r.pipe(res); });
    req.pipe(up);
  };
}

const forged = JSON.stringify({ id: 'alice', isAdmin: true });
async function probe(label: string, url: string, headers: Record<string, string>) {
  const r = await fetch(url, { headers });
  console.log(label.padEnd(62), r.status, await r.text());
}
{
  const apiTrust = await listen(makeApi('trust'), 4101);
  const apiSigned = await listen(makeApi('signed'), 4102);
  const gwPass = await listen(makeGateway(4101, { strip: false, sign: false }), 4201);
  const gwStrip = await listen(makeGateway(4101, { strip: true, sign: false }), 4202);
  const gwSign = await listen(makeGateway(4102, { strip: true, sign: true }), 4203);
  await probe('alice through a gateway that forwards client headers', 'http://127.0.0.1:4201/v1/admin/report', { authorization: 'Bearer tok-alice', 'x-user-info': forged });
  await probe('alice through a gateway that strips them', 'http://127.0.0.1:4202/v1/admin/report', { authorization: 'Bearer tok-alice', 'x-user-info': forged });
  await probe('alice straight to the API (bypassing the gateway), trust', 'http://127.0.0.1:4101/v1/admin/report', { 'x-user-info': forged });
  await probe('alice straight to the API, signed identity required', 'http://127.0.0.1:4102/v1/admin/report', { 'x-user-info': forged });
  await probe('alice through the signing gateway', 'http://127.0.0.1:4203/v1/admin/report', { authorization: 'Bearer tok-alice', 'x-user-info': forged });
  for (const s of [apiTrust, apiSigned, gwPass, gwStrip, gwSign]) s.close();
}

// ======================================================================================================================
console.log('--- E2: a BFF page that needs three services (orders 40 ms, stock 30 ms, recommendations 40 ms, 10% at 1 s)');
{
  const svc = (ms: () => number, body: object) => { const a = express(); a.get('/', async (_q, r) => { await sleep(ms()); r.json(body); }); return a; };
  const s1 = await listen(svc(() => 40, { orders: 3 }), 4301);
  const s2 = await listen(svc(() => 30, { stock: 'ok' }), 4302);
  const s3 = await listen(svc(() => (Math.random() < 0.1 ? 1000 : 40), { recs: ['p1', 'p2'] }), 4303);
  const get = (port: number, signal?: AbortSignal) => fetch(`http://127.0.0.1:${port}/`, { signal }).then((r) => r.json());
  const strategies: Record<string, () => Promise<{ complete: boolean }>> = {
    sequential: async () => { await get(4301); await get(4302); await get(4303); return { complete: true }; },
    parallel: async () => { await Promise.all([get(4301), get(4302), get(4303)]); return { complete: true }; },
    'parallel + 200 ms timeout on the optional call': async () => {
      const [o, s, r] = await Promise.allSettled([get(4301), get(4302), get(4303, AbortSignal.timeout(200))]);
      if (o.status === 'rejected' || s.status === 'rejected') throw new Error('required part failed');
      return { complete: r.status === 'fulfilled' };                    // recommendations are optional: render without them
    },
  };
  for (const [name, fn] of Object.entries(strategies)) {
    const lat: number[] = []; let partial = 0;
    for (let i = 0; i < 200; i++) { const t0 = performance.now(); const r = await fn(); lat.push(performance.now() - t0); if (!r.complete) partial++; }
    lat.sort((a, b) => a - b);
    console.log(name.padEnd(48), `p50 ${Math.round(lat[100]!)} ms  p99 ${Math.round(lat[197]!)} ms  max ${Math.round(lat[199]!)} ms  pages without recommendations ${partial}/200`);
  }
  for (const s of [s1, s2, s3]) s.close();
}

// ======================================================================================================================
console.log('--- E3: service tokens (Ed25519-signed JWT with audience and expiry)');
{
  const { privateKey, publicKey } = crypto.generateKeyPairSync('ed25519');
  const issue = (sub: string, aud: string, ttlS: number) => {
    const h = b64url(JSON.stringify({ alg: 'EdDSA', typ: 'JWT' }));
    const p = b64url(JSON.stringify({ iss: 'stockroom-auth', sub, aud, exp: Math.floor(Date.now() / 1000) + ttlS, iat: Math.floor(Date.now() / 1000) }));
    return `${h}.${p}.${b64url(crypto.sign(null, Buffer.from(`${h}.${p}`), privateKey))}`;
  };
  const verify = (token: string, expectedAud: string): string => {
    const [h, p, s] = token.split('.');
    if (!h || !p || !s) return 'malformed';
    if (JSON.parse(Buffer.from(h, 'base64url').toString()).alg !== 'EdDSA') return 'wrong alg';
    if (!crypto.verify(null, Buffer.from(`${h}.${p}`), publicKey, Buffer.from(s, 'base64url'))) return 'bad signature';
    const c = JSON.parse(Buffer.from(p, 'base64url').toString()) as { aud: string; exp: number; sub: string; iss: string };
    if (c.iss !== 'stockroom-auth') return 'wrong issuer';
    if (c.aud !== expectedAud) return `wrong audience (${c.aud})`;
    if (c.exp * 1000 < Date.now()) return 'expired';
    return `ok, caller ${c.sub}`;
  };
  const forOrders = issue('api', 'orders-svc', 300);
  console.log('orders-svc receives a token for orders-svc    ->', verify(forOrders, 'orders-svc'));
  console.log('payments-svc receives the same token          ->', verify(forOrders, 'payments-svc'));
  console.log('an expired token                              ->', verify(issue('api', 'orders-svc', -5), 'orders-svc'));
  const [h, , s] = forOrders.split('.');
  const tampered = `${h}.${b64url(JSON.stringify({ iss: 'stockroom-auth', sub: 'admin', aud: 'orders-svc', exp: 9999999999 }))}.${s}`;
  console.log('a tampered payload                            ->', verify(tampered, 'orders-svc'));
  let t = performance.now(); for (let i = 0; i < 20000; i++) verify(forOrders, 'orders-svc');
  const vUs = (performance.now() - t) / 20000 * 1000;
  t = performance.now(); for (let i = 0; i < 20000; i++) issue('api', 'orders-svc', 300);
  const sUs = (performance.now() - t) / 20000 * 1000;
  console.log(`cost: verify ${vUs.toFixed(1)} µs, sign ${sUs.toFixed(1)} µs per token`);
}

// ======================================================================================================================
console.log('--- E4: mutual TLS between two services');
{
  const read = (f: string) => fs.readFileSync(`certs/${f}`);
  const server = https.createServer({ key: read('orders-svc.key'), cert: read('orders-svc.crt'), ca: read('ca.crt'), requestCert: true, rejectUnauthorized: true }, (req, res) => {
    const peer = (req.socket as import('node:tls').TLSSocket).getPeerCertificate();
    res.end(JSON.stringify({ hello: peer.subject?.CN }));
  });
  await new Promise<void>((r) => server.listen(4443, '127.0.0.1', r));
  const call = (opts: https.RequestOptions) => new Promise<string>((resolve) => {
    https.get({ host: '127.0.0.1', port: 4443, path: '/', ca: read('ca.crt'), servername: 'localhost', agent: false, ...opts }, (res) => { let b = ''; res.on('data', (c) => (b += c)); res.on('end', () => resolve(`${res.statusCode} ${b}`)); })
      .on('error', (e: NodeJS.ErrnoException) => resolve(`error: ${e.code ?? e.message}`));
  });
  console.log('api with its client certificate     ->', await call({ key: read('api.key'), cert: read('api.crt') }));
  console.log('a client without a certificate      ->', await call({}));
  console.log('a client that does not trust our CA ->', await call({ ca: undefined, key: read('api.key'), cert: read('api.crt') }));
  server.close();
}
process.exit(0);
```

`node exp.ts` prints the blocks quoted in the Concept. The JWT code is hand-rolled to show what is verified; in Stockroom use `jose` (Day 59), which also handles key rotation through a JWKS. The HMAC signature covers the timestamp and the exact header string; a production version also binds the method and path, so a captured header cannot be replayed against another route within its freshness window.

## Build (20 min)

**Goal:** Stockroom runs behind a small gateway that authenticates users and injects a signed identity; the api accepts only that identity; a second internal service is called with a short-lived service token.

**Steps**

1. **`gateway/` (a separate entry point, port 8080).** It validates the access token (Day 59/60, with `jose`), strips every incoming header that starts with `x-user-` or `x-internal-`, removes `Authorization`, adds `X-User-Info` (`{ id, role }`), `X-User-Info-Ts` and `X-User-Info-Signature` (HMAC-SHA256 over `ts.method.path.payload` with `GATEWAY_SIGNING_SECRET`), adds `X-Request-Id` if absent, applies the Day 101 per-client rate limit, and proxies to the api (`http.request` with a keep-alive agent and the Day 104 timeouts). Public routes (`/v1/auth/*`, `/health/*`) pass without a token.
2. **The api's `requireAuth` gets a second mode**: `AUTH_MODE=gateway` verifies the signature (timing-safe compare), the 30-second freshness window and that the signed method and path match the request, then sets `req.user` from the header. `AUTH_MODE=jwt` keeps Day 59's behaviour for local development. Missing or invalid identity is `401`.
3. **Network boundary.** In `compose.yaml` the api no longer publishes its port; only the gateway does. Document in `docs/adr/003-gateway-identity.md` why the signature is still required (defence in depth: a compromised neighbour on the internal network).
4. **A service token.** The worker (Day 85) calls the api's internal endpoint `POST /internal/stock/snapshot`. It obtains an Ed25519-signed token (`iss: stockroom-auth`, `sub: worker`, `aud: stockroom-api`, `exp` 5 minutes) from a tiny token module with a private key from env, caches it until 30 s before expiry, and sends it as `Authorization: Bearer`. The api's `/internal/*` routes accept only service tokens with `aud: stockroom-api` and `sub` in an allowlist, and are not routed by the gateway at all.
5. **A BFF endpoint** in the gateway (or a `bff/` module behind it): `GET /bff/dashboard` calls the api's orders summary, stock alerts and (optional) recommendations in parallel with `Promise.allSettled`, a 300 ms timeout on the optional part, and returns `{ orders, alerts, recommendations, partial: [...] }`.

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/v1/orders -H "Authorization: Bearer $TOKEN"                                  # 200 through the gateway
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080/v1/admin/products -H "Authorization: Bearer $CUSTOMER" -H 'X-User-Info: {"id":"x","role":"admin"}'   # 403: the forged header was stripped
docker compose exec api wget -qO- --header 'X-User-Info: {"id":"x","role":"admin"}' http://localhost:3000/v1/orders; echo " -> $?"   # 401 (non-zero exit): unsigned identity refused
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/orders                                                                  # connection refused: the api port is not published
curl -s localhost:8080/bff/dashboard -H "Authorization: Bearer $MGR" | jq '.partial'                                              # [] normally; ["recommendations"] when that part is slow
```

<details>
<summary>Solution notes</summary>

- **What to sign**: `${ts}.${method}.${path}.${payload}`. The service recomputes it from `req.method`, `req.originalUrl` (the path the gateway forwarded) and the header; a mismatch means the header was replayed onto another request. Keep the window short (30 s) and the clocks synchronised (NTP); for longer chains, the gateway mints a short JWT instead (`aud` = the api), which carries its own expiry.
- **Rotation**: accept two secrets during a rotation (`GATEWAY_SIGNING_SECRETS=new,old`), sign with the first, verify against either; the same pattern as Day 69's webhook secrets.
- **The service-token cache**: refresh 30 s before expiry, single-flight the refresh (one in-flight promise shared by concurrent callers), and on `401` from the api refresh once and retry once.
- **Do not forward the user's access token downstream** by default: a token meant for the gateway's audience should not be usable at every service. If a downstream service needs the user, pass the signed identity, or exchange the token for one with the downstream audience.
- **Health checks** of the api come from the orchestrator inside the network, not through the gateway; keep `/health/*` unauthenticated but not routed publicly if they reveal anything.

</details>

## Pitfalls

- **A gateway that adds the identity header without removing the client's copy**: any user becomes anyone (line 1 of E1).
- **Services reachable around the gateway** while trusting plain identity headers (line 3).
- **Identity headers without signature, timestamp or binding to the request**: replayable and forgeable from inside the network.
- **Fine-grained authorization only at the gateway**: the gateway does not know that order 42 belongs to Bob; BOLA checks stay in the service.
- **Business logic creeping into the gateway or the BFF**.
- **Sequential calls in an aggregation**, or parallel calls without per-call timeouts: the page is as slow as the slowest dependency, every time it is slow.
- **No distinction between required and optional parts**: one optional dependency takes the whole page down.
- **Service tokens without an audience**, long-lived, or signed per request instead of cached.
- **Forwarding users' access tokens to every internal service**: one leaked log line is a token valid everywhere.
- **mTLS without a rotation plan**: certificates expire on a Saturday.
- **A dev-only authentication bypass that is on by default** and only off when an environment variable is set correctly.

## Interview corner

**1. [J] What does an API gateway do?**
It is the single entry point for clients: TLS termination, routing to services, authentication, coarse authorization, rate limiting, request ids and tracing headers, size limits and timeouts. Services behind it then trust the identity it forwards. It should not hold business logic or fine-grained authorization, which stay in the services.
*Follow-up: what is the risk of a gateway?* A single point of failure and a bottleneck for changes; run several instances, keep it thin, and keep its configuration in code with tests.

**2. [J] What is a BFF?**
A backend for one specific frontend (web, mobile, partner) that shapes the API for that client's screens: it aggregates calls to domain services, trims fields and adapts to the client's release cycle. It avoids a generic API that suits nobody and chatty clients that make ten calls per screen.
*Follow-up: how is it different from a gateway?* The gateway is shared and generic (cross-cutting concerns); a BFF is per client and does composition.

**3. [M] Your services trust an `X-User-Info` header set by the gateway. What can go wrong, and how do you make it safe?**
If the gateway forwards a client's own copy of the header, or if a service is reachable without going through the gateway, anyone can claim any identity: in my test a non-admin read an admin report both ways. Make the gateway strip all identity headers and set its own; make services unreachable except through the gateway; and have services verify that the identity came from the gateway, with a signature over the header, a timestamp and the request's method and path, or an authenticated hop (mTLS), or a short-lived JWT minted by the gateway.
*Follow-up: why both network isolation and a signature?* Defence in depth: a misconfigured network rule or a compromised neighbour should not be enough to impersonate users.

**4. [M] How do you aggregate three backend calls in a BFF without making the page slow?**
Call them in parallel, so latency is the slowest call rather than the sum; give each call a timeout from the request's budget; decide which parts are required (fail or error that part) and which are optional (short timeout, render without it); use `Promise.allSettled` and report missing parts in the response. In my test parallel calls took the median from 140 to 47 ms, and a 200 ms timeout on the optional call took the p99 from about 1,000 ms to 215 ms, at the cost of 19 of 200 pages without recommendations.
*Follow-up: what else protects the BFF?* Circuit breakers and bulkheads per dependency (Day 125), caching of slow optional parts, and load shedding (Day 104).

**5. [M] How do services authenticate each other?**
With short-lived tokens or mutual TLS. Tokens (OAuth client credentials or an internal issuer) carry the calling service as `sub`, the target as `aud` and a short `exp`; the receiver checks signature, issuer, audience and expiry, and callers cache tokens until near expiry. mTLS authenticates both ends of the connection with certificates from an internal CA and encrypts the traffic; service meshes automate it, including rotation. Many systems use both: mTLS for the channel, tokens for permissions and the end user.
*Follow-up: why the audience claim?* To prevent the confused deputy: a token minted for one service must not be accepted by another, or anyone who receives it can reuse it elsewhere (my test rejected a token for orders at payments).

**6. [S] Design authentication and authorization for 30 internal services behind one public API.**
At the edge: a gateway (several instances) that terminates TLS, authenticates users (OIDC tokens validated against the IdP's keys), applies per-client rate limits, strips identity headers and forwards a signed, short-lived identity (a gateway-minted JWT with the downstream audience, or a signed header bound to the request). Inside: mTLS everywhere through a mesh for transport identity and encryption, plus service tokens (client credentials) with audiences and scopes for service-level permissions, and the end user's identity propagated only in signed form. Authorization: coarse route policies at the gateway, fine-grained object checks in each service, backed by shared policy libraries or a policy engine, and audit logs of denied requests. Operations: key and certificate rotation automated, short lifetimes, clock sync, and contract tests that every service rejects unsigned identities.
*Follow-up: what is the most likely real-world failure?* A service added later that trusts a plain header or is exposed directly; catch it with a platform default (the mesh denies unauthenticated traffic) rather than a convention.

**7. [S] When would you put GraphQL in the BFF role instead of writing BFF endpoints?**
When many screens across several clients need different combinations of the same connected data and the teams change those screens often: GraphQL lets the client choose the shape without a new endpoint per change. The costs are those of Day 109: query cost control, per-field authorization, batching, no HTTP caching by URL and new monitoring. With few client types and stable screens, hand-written BFF endpoints are simpler, cacheable and easier to secure.
*Follow-up: can both coexist?* Yes: a GraphQL layer for the flexible product UI and plain REST BFF endpoints for hot, cacheable pages or partners.

## In a real codebase

This repository is a service **behind** exactly such a gateway. [src/middlewares/auth.ts](../../../../src/middlewares/auth.ts) reads the `x-user-info` header that the platform's API gateway injects (CLAUDE.md §7), parses it as JSON, validates its snake_case shape with Zod (booleans arrive as `true`/`false` or the strings `"True"`/`"False"`, normalised by `boolLike`) and sets `req.user`; a missing header is `401 MISSING_USER_HEADER`, an invalid one `401 INVALID_USER_HEADER`. The header is **not signed**, so the service's safety rests on the first two defences of today: the gateway must strip any client-supplied `x-user-info`, and the service must not be reachable except through the gateway; it would be worth confirming both, and a signature (or a gateway-minted JWT) would make the trust explicit. The **development bypass** deserves attention too: when the header is missing and `config.isProduction` is false, the middleware injects a fake user with `isAdmin: true`. `isProduction` is `NODE_ENV === 'production'`, and `NODE_ENV` defaults to `'development'` in [src/config/env.ts](../../../../src/config/env.ts); the production image sets `ENV NODE_ENV=production` in the `Dockerfile`, so the bypass is off there, but any deployment that runs the code another way and forgets the variable would treat every header-less request as an admin. A safer default is a bypass that must be switched **on** explicitly. Finally, [src/app.ts](../../../../src/app.ts) mounts `/api/admin` before `auth` with a TODO saying it is intentionally open for now, which makes the network boundary the only protection of the sync controls. These are observations from reading the code; I did not run the service.

## Further reading

- Sam Newman, "Backends For Frontends" (the pattern's original description): https://samnewman.io/patterns/architectural/bff/
- RFC 8705, OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens: https://www.rfc-editor.org/rfc/rfc8705
- OWASP Microservices Security Cheat Sheet (edge and service-to-service authentication): https://cheatsheetseries.owasp.org/cheatsheets/Microservices_Security_Cheat_Sheet.html

Next: [Day 112: Review + Lab 14](day-112-review-lab-14.md)
