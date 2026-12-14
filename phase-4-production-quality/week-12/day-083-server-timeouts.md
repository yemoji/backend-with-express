# Day 83: Server timeouts behind a load balancer

**Day 83 · Phase 4: Production quality · Week 12 · Level: Senior**

## Goal

By the end of today you can:

- list every timeout between a client and a database row (client, load balancer, proxy, Node's three server timeouts, the request deadline, outbound calls, the statement timeout) and order them so the layer that knows the reason gives up first;
- explain the **keep-alive race** that produces sporadic `502`s behind a proxy, reproduce it, and fix it with numbers instead of folklore;
- state what Node's `headersTimeout`, `requestTimeout`, `keepAliveTimeout` and `maxRequestsPerSocket` really do on your Node version, because you measured them;
- make the timeout configuration validated at start-up, so a wrong combination fails the deploy instead of the users.

## Recall (10 min)

1. (Day 67) What are Node's default `headersTimeout`, `requestTimeout` and `keepAliveTimeout`?
2. (Day 80) Why does the shutdown routine add `Connection: close` to responses, and what does the server's `closeIdleConnections()` do?
3. (Day 81) The API's metrics show no errors, but users saw `502`. Where could the `502` have been produced?

<details>
<summary>Answers</summary>

1. `60000` ms, `300000` ms and `5000` ms (printed on Node 22.20 on Day 67).
2. `Connection: close` tells the client to drop the connection after the response so `server.close()` can finish; `closeIdleConnections()` closes keep-alive sockets with no request in flight.
3. By the proxy or load balancer (it could not reach the application, or the connection was reset). Your application's histogram only counts requests that reached Express, so a request that never arrived is absent from it. Compare the load balancer's counts with the application's.

</details>

## Concept (25 min)

> Run today on Node 22.20 (Windows) with Express 5.3: Node's printed defaults, how long an idle keep-alive connection really lives, what the `Keep-Alive` header advertises, the interplay of `headersTimeout`, `requestTimeout` and `keepAliveTimeout`, `maxRequestsPerSocket`, and a **reproduction of the keep-alive `502` using a small raw-socket reverse proxy I wrote** (with a 15 ms delay line between proxy and server). **nginx was not run: the Docker daemon was not running on this machine**, so the nginx and ALB statements below come from their documentation. The proxy reproduces the *mechanism*; it is not nginx and its numbers are not nginx's.

### Every timeout on the path

```text
client ──> CDN / load balancer ──> reverse proxy (nginx) ──> Node ──> Express handler ──> database / upstream APIs
  (1)            (2)                       (3)                (4)            (5)                    (6)
```

| # | Layer | Timeout | Typical default (documentation, verify yours) |
| --- | --- | --- | --- |
| 1 | client | connect / total request timeout | none in a browser; set one in every server-side client |
| 2 | load balancer | **idle timeout** (no bytes in either direction) | 60 s on an AWS ALB |
| 3 | nginx | `proxy_connect_timeout`, `proxy_send_timeout`, `proxy_read_timeout`; upstream `keepalive_timeout` | 60 s each |
| 4 | Node `http.Server` | `headersTimeout`, `requestTimeout`, `keepAliveTimeout`, `timeout` | 60 s, 300 s, 5 s (+1 s buffer), 0 |
| 5 | your code | request deadline (Day 67) | none until you add it |
| 6 | outbound / database | `AbortSignal.timeout`, `statement_timeout` (Days 41, 67) | none |

Two rules organise the table.

1. **Budget order (inside gives up first).** client > load balancer idle ≥ proxy read timeout > Node `requestTimeout` > request deadline > outbound call timeout > `statement_timeout`. When the database gives up first you get a precise error from the code that understands it; when the proxy gives up first you get an anonymous `504` while your server keeps working for nobody.
2. **Idle order (the proxy closes idle connections first).** An idle keep-alive connection must be closed by the side that **opens** it (the proxy), never by the side that receives it (Node), or the two will sometimes disagree. Today's main topic.

### What Node does on 22.20 (measured)

```text
keepAliveTimeout 5000   keepAliveTimeoutBuffer 1000   headersTimeout 60000   requestTimeout 300000
timeout 0   maxRequestsPerSocket 0   connectionsCheckingInterval 30000   maxHeaderSize 16384
http.globalAgent: keepAlive true, timeout 5000, scheduling 'lifo'     (client side: outgoing calls reuse sockets by default)
```

**An idle connection lives `keepAliveTimeout` plus a buffer.** I opened a raw connection, sent one request and measured when the server closed it:

```text
keepAliveTimeout=500   (buffer 1000) -> closed 1511 ms after the response; header: Keep-Alive: timeout=0
keepAliveTimeout=1000  (buffer 1000) -> closed 2021 ms after the response; header: Keep-Alive: timeout=1
keepAliveTimeout=2000  (buffer 1000) -> closed 3009 ms after the response; header: Keep-Alive: timeout=2
```

Two consequences. The header advertises the configured value in whole seconds (a hint to clients, which Node's own client agent honours; nginx does not read it), while the real close comes `keepAliveTimeoutBuffer` (default 1000 ms) later. For the experiment below I set the buffer to `0` to get a sharp boundary; in your own service leave it alone and treat the buffer as a margin, not as a fix.

> Verify: `keepAliveTimeoutBuffer` is new in recent Node 22/24 releases; on older versions there is no buffer and the idle connection is closed exactly at `keepAliveTimeout`. Print `server.keepAliveTimeoutBuffer` on the Node version you deploy.

### The keep-alive race

A proxy keeps connections to the upstream open and reuses them to save the TCP (and TLS) handshake. Nothing tells it when the upstream is about to close an idle one:

```text
  proxy                                  network                         Node server
    |  <-- response ---------------------------------------------------   (idle timer starts: 5 s)
    |        ... 4.99 s of silence ...
    |                                                    5.00 s: server decides to close, sends FIN ---->
    |  -- new request on the "idle" connection -->  (sent before the FIN has arrived)
    |                       <-- FIN arrives; the request meets a closed socket: RST --
    |  proxy: "upstream prematurely closed connection"  ->  502 Bad Gateway to the user
```

The request is not slow and not malformed; it hit a connection that was being closed. The **window** is about one network round trip wide, so it is rare at low traffic (hence "sporadic") and frequent at high traffic with a timing coincidence: for a proxy sending a request every few seconds, the unlucky ones are exactly those near the timeout. Nothing is logged by your application, because Node never received the request.

### The reproduction (measured)

`experiments/keepalive-502.mjs` (below) runs a Node server with `keepAliveTimeout` 300 ms, a delay line of 15 ms each way, and a tiny proxy that keeps **one** upstream connection and reuses it. For each trial: one request warms the connection, the client waits `d` ms, then sends a second request through the same connection. I swept `d` from 240 to 290 ms (6 trials each; one full run, scenario A repeated once):

```text
scenario                                          200   502   where the 502s were (delay d in ms: count)
A proxy keeps idle upstream forever                21    15   240:5  250:5  260:4  270:1        (a repeat run: 25 / 11)
B same, proxy retries an idempotent GET            36     0   (19 silent retries)
C same as B, but the request is a POST             20    16   240:5  250:5  260:4  270:1  280:1
D proxy closes idle upstream at 200 < server 300   36     0   (the proxy never reused a connection: 0 reused, 72 fresh)
E proxy closes idle upstream at 500 > server 300   20    16   240:6  250:5  260:4  280:1
```

What it shows:

- **The failures sit in a narrow band** (about 240–280 ms here, roughly one round trip around the boundary) and are nearly certain inside it. Outside the band every request succeeded: before the band the connection is still open, after it the proxy had already noticed the close and opened a fresh one.
- **Retrying hides the problem for `GET`, not for `POST` (B versus C).** A proxy that retries idempotent requests on a fresh connection turns the error into a silent extra attempt; a non-idempotent request must not be retried blindly (Day 34), so it fails. nginx's `proxy_next_upstream` has related rules (documentation; not run).
- **The fix is ordering (D versus E).** When the proxy's idle limit (200) is **shorter** than the server's (300), the proxy always closes first and never reuses a dying connection: zero failures. When the proxy's limit is longer than the server's (500 > 300), failures return, whatever the exact numbers. In real deployments the proxy's idle limit is a platform setting you do not control (an ALB's 60 s), so you raise the **server's** `keepAliveTimeout` above it (65 s, the usual advice).

Honest limits of this experiment: the proxy and the network are simulations, one upstream connection, one client; nginx's connection pool, `keepalive_requests` and its retry rules are not reproduced. Whether and how often your real proxy shows the race depends on its pooling and traffic pattern.

### Not what the folklore says (measured on 22.20)

Two statements you will read in blog posts did not reproduce here:

1. *"`headersTimeout` must be larger than `keepAliveTimeout`."* With `keepAliveTimeout` 1000 ms and `headersTimeout` 2000 ms, and also the reverse (2000 and 1000), an idle connection was closed at `keepAliveTimeout` plus the buffer (3016 ms and 2021 ms): the headers timeout played no part. On a connection that had idled 1500 ms with `headersTimeout` 1000 ms, the connection stayed open, and a second request whose headers never finished was answered with `408` **1028 ms after its first byte**, so the clock starts with the request, not with the idle period.
2. *"`headersTimeout` larger than `requestTimeout` is an error."* Setting `headersTimeout = 5000` with `requestTimeout = 1000` was **accepted silently**; unfinished headers got `408` after 1077 ms. The smaller deadline wins, so the larger number is a lie in your configuration. That is why the start-up check below rejects it.

> Verify: these two behaviours on the Node version you deploy; older Node 18 releases had a different interplay between the header and keep-alive timers, which is where the folklore comes from.

### `maxRequestsPerSocket`: recycling connections

With `server.maxRequestsPerSocket = 3` and a keep-alive client, the third response on each connection carried `Connection: close` and the next request opened a new connection (client local ports 5139 → 5140 → 5141, the advertised `Keep-Alive: timeout=5, max=3`). Long-lived connections otherwise stay on the instance they first reached: after you scale from 2 instances to 6, existing connections keep hitting the old two. A limit such as 1000 requests per connection spreads load over time at a negligible cost. Do not set it to a tiny number: every recycle is a new handshake.

### Who answers with which status

| Status | Produced by | Meaning in this topic |
| --- | --- | --- |
| `408` | Node | the client was too slow sending headers or body (`headersTimeout` / `requestTimeout`) |
| `413` / `431` | Express / Node | body or headers too large (Day 67) |
| `499` | nginx | the client closed before the response |
| `502` | proxy / load balancer | the upstream closed or reset the connection (the keep-alive race, a crash, a deploy) |
| `503` | proxy / your app | no healthy upstream (readiness, Day 80) or your own deadline middleware (Day 67) |
| `504` | proxy / load balancer | the upstream did not answer within the proxy's read timeout |

The practical consequence: **`502` and `504` are invisible to your Express metrics**. Alert on the load balancer's own counters and compare them with `http_request_duration_seconds_count` (Day 81); a growing difference is traffic that died before reaching you.

## Code (20 min)

### A timeout configuration that checks itself

```ts
// src/lib/server-timeouts.ts
import type { Server } from 'node:http';

export interface TimeoutConfig {
  headersTimeoutMs: number;        // time allowed to receive all request headers
  requestTimeoutMs: number;        // time allowed to receive the whole request (0 = off, not allowed here)
  keepAliveTimeoutMs: number;      // idle keep-alive connection lifetime (Node adds keepAliveTimeoutBufferMs on top)
  maxRequestsPerSocket: number;    // 0 = unlimited
  lbIdleTimeoutMs: number;         // the idle timeout of whatever sits in front (ALB, nginx, ...)
  requestDeadlineMs: number;       // Day 67: the handler deadline
}

export function assertTimeoutBudget(c: TimeoutConfig, bufferMs = 0): string[] {
  const problems: string[] = [];
  if (c.requestTimeoutMs <= 0) problems.push('requestTimeoutMs must be > 0 on an internet-facing server');
  if (c.headersTimeoutMs > c.requestTimeoutMs) problems.push('headersTimeoutMs is larger than requestTimeoutMs: the smaller one wins, so the larger value is a lie');
  if (c.keepAliveTimeoutMs + bufferMs <= c.lbIdleTimeoutMs) problems.push(`keepAliveTimeoutMs (${c.keepAliveTimeoutMs}) must exceed the load balancer idle timeout (${c.lbIdleTimeoutMs}) or idle connections race with it (sporadic 502)`);
  if (c.requestDeadlineMs >= c.requestTimeoutMs) problems.push('requestDeadlineMs should be shorter than requestTimeoutMs');
  return problems;
}

export function applyTimeouts(server: Server, c: TimeoutConfig): void {
  const problems = assertTimeoutBudget(c, server.keepAliveTimeoutBuffer);
  if (problems.length > 0) throw new Error(`Invalid timeout configuration:\n- ${problems.join('\n- ')}`);
  server.headersTimeout = c.headersTimeoutMs;
  server.requestTimeout = c.requestTimeoutMs;
  server.keepAliveTimeout = c.keepAliveTimeoutMs;
  server.maxRequestsPerSocket = c.maxRequestsPerSocket;
}
```

Wire it in `src/server.ts` next to the existing `listen` call, reading the values from the validated config:

```ts
const server = app.listen(config.port);
applyTimeouts(server, {
  headersTimeoutMs: config.HEADERS_TIMEOUT_MS,           // 15_000
  requestTimeoutMs: config.REQUEST_TIMEOUT_MS,           // 60_000
  keepAliveTimeoutMs: config.KEEP_ALIVE_TIMEOUT_MS,      // 65_000
  maxRequestsPerSocket: config.MAX_REQUESTS_PER_SOCKET,  // 1_000
  lbIdleTimeoutMs: config.LB_IDLE_TIMEOUT_MS,            // 60_000: what your platform uses; document where the number comes from
  requestDeadlineMs: config.REQUEST_DEADLINE_MS,         // 30_000
});
```

I ran `assertTimeoutBudget` with the good values (no problems), with Node's defaults against a 60 s balancer (it reports the keep-alive rule), with `headersTimeoutMs` larger than the request timeout, and with the request timeout disabled; `applyTimeouts` throws with the list of problems. The file was type-checked with `tsc --strict` and executed with Node's type stripping.

### The nginx side (documentation; not run)

```nginx
upstream api {
  server api:3000;
  keepalive 32;               # idle connections kept per worker
  keepalive_timeout 60s;      # idle upstream connection lifetime: must stay BELOW Node's keepAliveTimeout
  keepalive_requests 1000;
}
server {
  listen 80;
  location / {
    proxy_pass http://api;
    proxy_http_version 1.1;           # keep-alive to the upstream needs HTTP/1.1
    proxy_set_header Connection "";   # and an empty Connection header
    proxy_connect_timeout 5s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;           # a 504 comes from here
    proxy_next_upstream error timeout;   # retries idempotent requests only by default
  }
}
```

> Verify: directive names, defaults and availability depend on the nginx version (`keepalive_timeout` inside `upstream` is recent; `keepalive_requests` defaults changed); read the `ngx_http_upstream_module` and `ngx_http_proxy_module` pages for your version. A compose file that starts nginx in front of the API:

```yaml
# docker-compose.proxy.yml (not run)
services:
  nginx:
    image: nginx:stable-alpine
    ports: ["8080:80"]
    volumes: ["./nginx.conf:/etc/nginx/conf.d/default.conf:ro"]
    depends_on: [api]
```

### The experiment script

```js
// experiments/keepalive-502.mjs: a proxy that reuses an idle upstream connection the server is about to close.
// A raw-socket reverse proxy stands in for nginx (Docker was not available); a delay line adds 15 ms each way.
// Run: node experiments/keepalive-502.mjs      (about 3 minutes; each line is one scenario)
import http from 'node:http';
import net from 'node:net';

const LAT = 15; // one-way latency between proxy and upstream (ms)
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function startUpstream(keepAliveMs) {
  const srv = http.createServer((req, res) => res.end('ok'));
  srv.keepAliveTimeout = keepAliveMs; srv.keepAliveTimeoutBuffer = 0; // exact idle timeout for the experiment
  srv.headersTimeout = 60000;
  await new Promise((r) => srv.listen(0, r));
  // delay line standing in for a network
  const pipe = net.createServer((c) => {
    const up = net.connect(srv.address().port);
    const fwd = (from, to) => { from.on('data', (d) => setTimeout(() => to.writable && to.write(d), LAT)); from.on('end', () => setTimeout(() => to.end(), LAT)); from.on('error', () => to.destroy()); };
    fwd(c, up); fwd(up, c);
    c.on('close', () => up.destroy()); up.on('close', () => c.destroy());
  });
  await new Promise((r) => pipe.listen(0, r));
  return { srv, pipe, port: pipe.address().port };
}

// A tiny reverse proxy that pools ONE idle upstream connection, like a proxy with keep-alive upstreams.
async function startProxy({ upstreamPort, idleMs = 0, retryGet = false }) {
  let pooled = null; const stats = { reused: 0, fresh: 0, retries: 0 };
  function release(sock) { pooled = sock; sock.once('close', () => { if (pooled === sock) pooled = null; }); if (idleMs) { sock._t = setTimeout(() => { if (pooled === sock) pooled = null; sock.end(); }, idleMs); } }
  function exchange(sock, method) {
    return new Promise((resolve, reject) => {
      let buf = ''; let done = false;
      const fail = (e) => { if (done) return; done = true; sock.removeAllListeners('data'); reject(e); };
      sock.on('data', (d) => { buf += d; const i = buf.indexOf('\r\n\r\n'); if (i < 0) return; const len = Number(buf.match(/content-length: (\d+)/i)?.[1] ?? 0); if (buf.length >= i + 4 + len) { done = true; sock.removeAllListeners('data'); sock.removeAllListeners('close'); sock.removeAllListeners('error'); resolve(buf); } });
      sock.once('close', () => fail(new Error('upstream closed')));
      sock.once('error', (e) => fail(e));
      setTimeout(() => fail(new Error('timeout')), 1500).unref(); sock.write(`${method} / HTTP/1.1\r\nHost: up\r\nContent-Length: 0\r\n\r\n`);
    });
  }
  async function viaUpstream(method, allowRetry) {
    let sock = pooled; pooled = null; if (sock?._t) clearTimeout(sock._t);
    const reused = !!sock;
    if (!sock) { sock = net.connect(upstreamPort); sock.on('error', () => {}); stats.fresh++; } else stats.reused++;
    try { const raw = await exchange(sock, method); release(sock); return raw; }
    catch (e) { sock.destroy(); if (reused && allowRetry) { stats.retries++; return viaUpstream(method, false); } throw e; }
  }
  const srv = http.createServer(async (req, res) => {
    try { await viaUpstream(req.method, retryGet && req.method === 'GET'); res.end('ok'); } catch { res.statusCode = 502; res.end('bad gateway'); }
  });
  await new Promise((r) => srv.listen(0, r));
  return { port: srv.address().port, srv, stats };
}

const call = (port, method) => new Promise((resolve) => { const r = http.request({ port, method, agent: false }, (res) => { res.resume(); res.on('end', () => resolve(res.statusCode)); }); r.on('error', () => resolve(0)); r.end(); });

async function scenario(name, { serverKeepAlive, idleMs, retryGet, method = 'GET', trials = 6 }) {
  const up = await startUpstream(serverKeepAlive); const px = await startProxy({ upstreamPort: up.port, idleMs, retryGet });
  const results = { 200: 0, 502: 0, other: 0 }; const byDelay = {};
  const delays = []; for (let d = serverKeepAlive - 60; d <= serverKeepAlive - 10; d += 10) delays.push(d);
  for (const d of delays) for (let i = 0; i < trials; i++) {
    await call(px.port, 'GET');                                  // warms the upstream connection; the server's idle timer starts now
    await sleep(d);                                              // the client waits d ms, then reuses the same pooled connection
    const s = await call(px.port, method); (s === 200 ? results[200]++ : s === 502 ? (results[502]++, (byDelay[d] = (byDelay[d] ?? 0) + 1)) : results.other++);
    await sleep(serverKeepAlive + 80);                           // let the pooled connection die, so each trial starts clean
  }
  console.log(`${name.padEnd(44)} 200=${results[200]} 502=${results[502]} ${Object.keys(byDelay).length ? 'failed at delays(ms): ' + JSON.stringify(byDelay) : ''} stats=${JSON.stringify(px.stats)}`);
  px.srv.close(); up.pipe.close(); up.srv.close(); up.srv.closeAllConnections?.();
}

const K = 300;
await scenario('A proxy keeps idle upstream forever', { serverKeepAlive: K });
await scenario('B same, proxy retries idempotent GET', { serverKeepAlive: K, retryGet: true });
await scenario('C same as B, but the request is a POST', { serverKeepAlive: K, retryGet: true, method: 'POST' });
await scenario('D proxy idle timeout 200 < server 300 (the fix)', { serverKeepAlive: K, idleMs: 200 });
await scenario('E proxy idle timeout 500 > server 300 (the bug)', { serverKeepAlive: K, idleMs: 500 });
process.exit(0);
```

## Build (20 min)

**Goal:** Stockroom's timeouts are explicit, validated, documented as one budget, and the keep-alive race is reproduced and closed.

**Steps**

1. Add the six timeout settings to the validated config with the defaults above (and `LB_IDLE_TIMEOUT_MS` documented in `.env.example`). Create `src/lib/server-timeouts.ts` and call `applyTimeouts` from `server.ts`; the process must refuse to start with Node's defaults against a 60 s balancer.
2. Write tests for `assertTimeoutBudget`: the good case, each of the four failures alone, and the boundary (`keepAliveTimeoutMs + buffer === lbIdleTimeoutMs`: decide whether equality is a problem and document why).
3. Run `experiments/keepalive-502.mjs`. Record the five lines in `notes/day-083.md`. Change `LAT` to 5 and to 40 and describe how the failing band changes (width ≈ round trip).
4. Real nginx (needs Docker): run the API with `KEEP_ALIVE_TIMEOUT_MS=1000` and nginx with `keepalive_timeout 5s`, hammer `GET /v1/products` through the proxy with `autocannon` at a rate that puts requests near the 1 s boundary, and count `502`s in nginx's access log. Then set the server above the proxy (`65 s` / `60 s`) and repeat. If Docker is unavailable, say so in the notes and keep the Node reproduction.
5. Measure the advertised header: `curl -si localhost:3000/health/live | grep -i keep-alive` and confirm `timeout=65`; print `server.keepAliveTimeoutBuffer` on your Node version and write it down.
6. Verify the two folklore claims on **your** Node version with the small experiments of the lesson (idle connection with `headersTimeout` below and above `keepAliveTimeout`; `headersTimeout` above `requestTimeout`) and record what you saw.
7. Set `maxRequestsPerSocket` to 3 in a scratch run, call the API with a keep-alive client 7 times and watch the `Connection: close` on the third response; restore 1000.
8. Add `docs/timeouts.md`: the table of layers with the real values for your deployment, the budget order, and who to ask for the numbers you do not control (the platform's idle timeout, the gateway's request timeout).
9. Write a short runbook entry "sporadic 502 after deploy or at low traffic": check the proxy's access log versus your own logs, compare idle timeouts, check whether the failures cluster at a fixed interval, then change the server's keep-alive above the proxy's.
10. Add a cheap guard in CI: a test that starts the app through `server.ts`'s factory and asserts `server.keepAliveTimeout` exceeds `LB_IDLE_TIMEOUT_MS` from the config.

**Acceptance criteria**

```bash
node experiments/keepalive-502.mjs               # scenario A and E show 502s, B/D show none, C shows them again
curl -si localhost:3000/health/live | grep -i '^keep-alive'    # Keep-Alive: timeout=65
npm test                                          # budget tests pass; the app refuses defaults against a 60 s balancer
LB_IDLE_TIMEOUT_MS=60000 KEEP_ALIVE_TIMEOUT_MS=5000 npm start   # exits non-zero with "keepAliveTimeoutMs (5000) must exceed ..."
```

<details>
<summary>Solution notes</summary>

- **Why the opener closes.** The side that closes an idle connection first is the only one that knows it is closed *before* sending on it. The proxy, as opener and user of the connection, must be the one with the shorter idle limit.
- **What "65 s" assumes.** It assumes a 60 s balancer idle timeout and 5 s of margin. If the platform changes its timeout, your number silently becomes wrong, which is why the config holds `LB_IDLE_TIMEOUT_MS` and checks it.
- **The client side has the same race.** Your API calling other services over keep-alive reuses sockets (`http.globalAgent.keepAlive` is true by default on Node 22 with a 5 s timeout, measured above). A reused socket the other side just closed gives `ECONNRESET`. Fixes: retry idempotent calls once, keep the client's idle timeout shorter than the server's. `undici` (behind `fetch`) has its own keep-alive settings; read them before relying on defaults (not measured here).
- **Slow uploads.** `requestTimeout` covers headers plus body. A 200 MB upload over a slow link can legitimately exceed 60 s; give upload routes their own mechanism (Day 87) rather than raising the global value.
- **TLS terminated at the balancer** changes who is the client of Node (the balancer), not the rules.
- **HTTP/2 to the upstream.** Different mechanics (no per-connection idle race in the same way); do not transfer today's numbers to it.
- **Deploys.** During a rolling deploy, instances disappear while connections to them are open: this is a second source of `502` that the readiness/drain work of Day 80 reduces and today's work does not touch. Separate the two when you read the logs (a deploy-time burst versus a steady sporadic rate).
- **Timestamps.** When correlating, remember that the proxy's log time is when the request finished, not when it started.

</details>

## Pitfalls

- **Node's default `keepAliveTimeout` (5 s) behind a 60 s load balancer**, producing sporadic `502`s that no application log explains.
- **Fixing the race with retries only**, which hides `GET`s and still fails `POST`s.
- **Setting `headersTimeout` above `requestTimeout`** (or disabling `requestTimeout`) and believing the larger number is in force.
- **A deadline longer than the proxy's read timeout**, so the user gets a `504` while the server keeps working.
- **Treating the `Keep-Alive` header as the exact close time** (it is rounded down; the real close includes the buffer).
- **Copying "65 seconds" without knowing the balancer's number**, or forgetting it when the platform changes.
- **A tiny `maxRequestsPerSocket`**, creating a handshake storm; or none, leaving old instances overloaded after scale-out.
- **Reading only application metrics**, so errors produced by the proxy never appear.
- **Raising global timeouts for one slow route** instead of giving that route its own mechanism.
- **Ignoring the client side**: outgoing keep-alive sockets reset by the other server.
- **Testing the fix at low traffic only**: a rare race needs a deliberate boundary test.

## Interview corner

**1. [J] What does `keepAliveTimeout` do?**
It is how long the server keeps an idle HTTP connection open for reuse (5 s by default in Node, plus a small buffer on recent versions). After that the server closes it. It also appears in the `Keep-Alive` response header as a hint.
*Follow-up: why does the default cause trouble behind a load balancer?* The balancer's idle limit (often 60 s) is longer, so the balancer reuses connections the server has already started closing.

**2. [M] Explain sporadic `502`s that appear at low traffic behind nginx or an ALB.**
The proxy sends a request on a pooled idle connection at the same moment the server closes it after its idle timeout; the request meets a closed socket and the proxy reports a bad gateway. The application never sees the request, so its logs are clean.
*Follow-up: how do you prove it?* Failures cluster at a fixed idle interval, the proxy log says "upstream prematurely closed connection", the application has no matching request, and raising the server's keep-alive above the proxy's removes them.

**3. [M] How do you fix it?**
Make the proxy close idle connections first: set the server's `keepAliveTimeout` above the proxy/load-balancer idle timeout (for example 65 s against 60 s). Retrying idempotent requests is a mitigation, not a fix, because non-idempotent requests still fail.
*Follow-up: why not just disable keep-alive?* Every request pays a new connection (and TLS) handshake; latency and CPU rise.

**4. [M] What do `headersTimeout` and `requestTimeout` protect against, and how do they interact?**
Slow clients that send headers or bodies slowly (slowloris). `headersTimeout` bounds receiving the headers, `requestTimeout` the whole request; the smaller deadline in force wins, so the headers value must not exceed the request value. The clock starts with the request, not with the idle period of a kept-alive connection (measured on Node 22.20).
*Follow-up: why might a big upload hit `requestTimeout`?* The timeout covers the body too; uploads need a separate mechanism or a deliberate exception.

**5. [M] How do you order the timeouts in a request path?**
The outermost layer waits longest and the innermost gives up first: client, load balancer, proxy read timeout, server request timeout, handler deadline, outbound call timeouts, database statement timeout. Then each failure is reported by the layer that understands it, and no layer keeps working for a caller that has gone.
*Follow-up: what goes wrong if the proxy's read timeout is shorter than the handler deadline?* The user gets a `504` and the work continues, wasting capacity.

**6. [M] Why do `502`/`504` not show in your application's metrics, and what do you monitor?**
The application records only requests that reached it. The proxy produces them. Monitor the load balancer's metrics and logs and compare request counts with the application's.
*Follow-up: which status would your app emit for its own deadline?* `503` (or `504`) from the deadline middleware, counted in the histogram.

**7. [S] After scaling from 2 to 6 instances, two of them still run hot. Why, and what do you change?**
Keep-alive connections stay where they were opened, so existing clients and proxies keep their connections to the old instances. Recycle connections (`maxRequestsPerSocket`, or the proxy's `keepalive_requests`/connection lifetime), use a balancing algorithm that considers active connections, and check that readiness and warm-up let new instances take load. Validate with per-instance request rate metrics (Day 81).
*Follow-up: any downside to recycling aggressively?* More handshakes and connection churn; pick a high limit and measure.

## In a real codebase

[src/server.ts](../../../../src/server.ts) calls `app.listen(config.port, …)` and sets none of the settings above, so a deployment in front of a platform load balancer runs with Node's `keepAliveTimeout` of 5 s (plus the buffer) and the 60 s / 300 s header and request timeouts, exactly the combination that the reproduction showed to be risky. Whether the API gateway in front of this service reuses upstream connections, and with what idle limit, is not visible in the repository (the gateway is a separate platform component, per `CLAUDE.md`); the first action is therefore a question to whoever runs the gateway, followed by the `Keep-Alive` header check from today's Build step 5 against the real deployment. The deployment script runs the containers with `init: true` and no reverse proxy of its own ([docker-compose.yaml](../../../../docker-compose.yaml)), so today's nginx example is not a description of this repository.

There is also an asymmetry worth noting: this service is mostly a **client** of slow external systems (gRPC to MarketDataHub, HTTP to fipiran, SEBA and others). Those outbound paths already carry explicit timeouts ([src/lib/seba-client.ts](../../../../src/lib/seba-client.ts), [src/lib/market-maker-http.ts](../../../../src/lib/market-maker-http.ts), see Day 67), and two of the HTTP clients build their own sockets with `node:http`/`node:https`, where the client-side version of the keep-alive race (a reused socket reset by the far side) is a possibility to keep in mind when an `ECONNRESET` shows up in their logs. No change was made to this repository.

## Further reading

- Node.js documentation, `http.Server`: `keepAliveTimeout`, `keepAliveTimeoutBuffer`, `headersTimeout`, `requestTimeout`, `maxRequestsPerSocket`: https://nodejs.org/api/http.html#class-httpserver
- AWS documentation, Application Load Balancer "Idle timeout" and connection handling: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html
- nginx documentation, `ngx_http_upstream_module` (`keepalive`, `keepalive_timeout`) and `ngx_http_proxy_module` (`proxy_read_timeout`, `proxy_next_upstream`): https://nginx.org/en/docs/http/ngx_http_upstream_module.html
- RFC 9112, HTTP/1.1, section 9 "Connection Management" (persistent connections and closing): https://www.rfc-editor.org/rfc/rfc9112#section-9
- Node.js documentation, `http.Agent` (client-side keep-alive): https://nodejs.org/api/http.html#class-httpagent

Next: [Day 84: review and Lab 10](day-084-review-lab-10.md)
