# Day 107: WebSockets on an Express server (`ws`, socket.io) and scaling them

**Day 107 · Phase 5: Performance and scale · Week 16 · Level: Senior**

## Goal

By the end of today you can:

- explain the WebSocket handshake and framing, and attach a `ws` server to the same port as an Express app, with authentication and an Origin check **before** the upgrade completes;
- keep a fleet of long-lived connections healthy: heartbeats that find dead peers, a cap on each client's send buffer, message validation and size limits;
- explain what socket.io adds on top of WebSockets (and what it costs), and fan messages out across several instances through a shared bus.

## Recall (10 min)

1. (Day 106) Why did long polling make 11,100 requests for 110 changes with a busy feed, and what does SSE do instead?
2. (Day 100) Twenty instances each open a pool of 10 connections to PostgreSQL with `max_connections = 100`. What happens, and what is the arithmetic for WebSocket servers that each keep 10,000 client connections?
3. (Day 66) CORS lets a server say which origins may read its responses. Why does that not protect a WebSocket endpoint?

<details>
<summary>Answers</summary>

1. Each change wakes every waiting client, each client gets one response and immediately sends a new request through the whole middleware stack: one request per change per client, plus a reconnect herd after every change. SSE keeps one response open per client and writes each change into it: one request per client for the whole session.
2. 200 connections against a limit of 100: the database refuses connections before any pool is full; you size pools from the budget or put PgBouncer in front. For WebSockets the scarce resources are per instance: memory (about 14 KB per idle connection measured on Day 106, plus each client's send buffer), file descriptors, and the fan-out work per message (10,000 writes per broadcast).
3. CORS is enforced by browsers on responses that scripts read with `fetch`/XHR. A WebSocket handshake is not subject to CORS: the browser opens it to any origin and sends the page's cookies with it. The server must check the `Origin` header itself, or a malicious page can open an authenticated socket in the victim's name (cross-site WebSocket hijacking).

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**: Express 5.3.0, `ws` 8.23.2, socket.io and socket.io-client 4.8.4. **No Redis server was available**, so the two-instance experiment uses a 15-line TCP broker I wrote as a stand-in for Redis pub/sub; the ioredis version below is type-checked against ioredis 6.1.1 but **not run** against Redis.

### From HTTP to WebSocket: the handshake

A WebSocket starts as an HTTP/1.1 `GET` that asks to change protocol:

```text
GET /ws?ticket=t-alice HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==      <- 16 random bytes, base64
Sec-WebSocket-Version: 13
Origin: https://app.example.com                 <- browsers always send it

HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: <base64(SHA-1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"))>
```

After the `101` the same TCP connection carries **frames**, in both directions, at any time. Each frame has a 2–14 byte header (FIN bit, opcode, mask bit, payload length) and a payload. Opcodes: text (UTF-8), binary, close (with a status code), ping and pong. Frames from a client to a server are **masked** with a random 4-byte key (RFC 6455 requires it, to stop a malicious page from making a WebSocket's bytes look like a request to an intermediary cache); server-to-client frames are not. The `Sec-WebSocket-Accept` computation only proves that the server understood the handshake; it is not security.

What the protocol does **not** give you: request/response pairing, message ids, acknowledgements, reconnection, resume after a drop, authentication after the handshake, or any routing ("send to everyone watching product 17"). You build those, or you use a library such as socket.io that builds them.

### `ws` on an Express server

Express handles HTTP requests; the upgrade is an event on Node's `http.Server` that Express never sees. So the pattern is: create the HTTP server yourself, give it the Express app as the request handler, and handle `'upgrade'` with a `WebSocketServer` in `noServer` mode. That way you decide, **before** the handshake completes, whether to accept:

1. Check the path (`/ws`), else destroy the socket.
2. Check `Origin` against an allowlist (Recall 3). A missing `Origin` means a non-browser client, which you authenticate like any API client.
3. Authenticate. Browsers cannot set an `Authorization` header on a WebSocket, so either rely on a cookie (then the Origin check is mandatory) or exchange the user's token for a **short-lived, single-use ticket** at an authenticated HTTP endpoint and pass the ticket in the URL. Never put a long-lived token in a URL: URLs end up in logs.
4. Reject by writing a raw HTTP response (`401`, `403`) on the socket and destroying it; accept with `wss.handleUpgrade`.

Measured:

```text
HTTP/1.1 101 Switching Protocols | Upgrade: websocket | Connection: Upgrade | Sec-WebSocket-Accept: K3S4tZVi9JQWrTSY9cR4ytdDZls= | accept key valid: true
bad ticket                  -> HTTP/1.1 401 Unauthorized
Origin https://evil.example -> HTTP/1.1 403 Forbidden
Origin http://localhost:5173 -> HTTP/1.1 101 Switching Protocols
no Origin (a server client)  -> HTTP/1.1 101 Switching Protocols
Express middleware ran for the upgrade requests? no
```

The last line matters: **no Express middleware runs for an upgrade**: not your request id, not pino-http, not helmet, not the rate limiter, not the shedder. Everything those do for HTTP you must do again in the upgrade handler (log the connection with a request id, rate-limit connection attempts per IP and per user, cap connections per instance).

### Keeping connections honest

**Dead peers.** TCP has no traffic on an idle connection, so when a client disappears without closing (a laptop lid, a mobile network change, a crashed process behind NAT) the server can keep the connection "open" for a very long time. The fix is a heartbeat: the server sends a ping frame every N seconds; a client that has not answered the previous ping with a pong is terminated. With pings every second, a client that stopped responding was terminated after **1,866 ms**, between one and two intervals as designed. In production 15–30 s is typical; it also keeps proxies and load balancers from closing the idle connection.

**Slow consumers.** `ws.send()` never blocks: if the client reads slowly, the data waits in the socket's send buffer, visible as `ws.bufferedAmount`. A client that stopped reading while the server published 500 messages of 64 KB:

```text
no limit                                   buffer grew to 31,776 KB, client still connected, RSS 65 -> 128 MB
limit 1 MiB, then terminate()              buffer stopped at 1,025 KB, client removed after 20 messages
```

One such client per instance is 32 MB; a thousand is an outage. Check `bufferedAmount` before each send and drop clients above a limit (or skip messages to them, if your protocol tolerates gaps and the client can resync).

My first version closed slow clients with `ws.close(1013, 'too slow')`. The client stayed connected: a close frame is queued **behind** the full buffer, and a peer that does not read never receives it, so the graceful close never completes. `terminate()` destroys the socket at once. Use `close()` for healthy clients you want to send away politely (a deploy), `terminate()` for dead or stuck ones.

**Validate every message.** A WebSocket message is untrusted input exactly like a request body (Day 31): parse it with a schema, reject binary if you do not expect it, and cap its size (`maxPayload`; `ws` defaults to **100 MiB**, far too large for a JSON command channel, so set it, 64 KiB here). Close codes tell the client why: `1003` unsupported data, `1007` invalid payload (measured: invalid JSON closed with `1007 invalid JSON`), `1008` policy violation, `1009` message too big, `1011` server error, `1013` try again later.

**Authorization per message.** The handshake authenticated the user once; every message that does something (subscribe to a channel, place a reservation) must be authorized for that user, and long sessions must be re-checked when the token or permissions expire (close with `1008` and let the client reconnect with a new ticket).

**Compression.** `permessage-deflate` is **off by default** on a `ws` server. It saves bandwidth on large text messages but keeps a compression context per connection (memory) and costs CPU per message; it has also been the subject of memory problems in the past. Leave it off unless measurements show bandwidth is the constraint.

### socket.io: a protocol on top

socket.io is not a WebSocket implementation; it is its own protocol (Engine.IO underneath, socket.io packets on top) with a client library. What it adds, measured with a Node client:

```text
--- default client
  engine.io connection opened over: polling
  engine.io upgraded to: websocket
  transport now: websocket; HTTP long-polling responses before that: 4
  emitWithAck -> {"ok":true,"body":{"productId":1,"qty":2}}
  room broadcast -> {"productId":1,"onHand":9}
--- websocket-only client
  engine.io connection opened over: websocket
  long-polling responses: +0
--- bad token
  connect_error -> unauthorized
--- plain WebSocket clients
  first frame on /socket.io/: 0{"sid":"bYeeRrjQb9nSrcnYAAAD","upgrades":[],"pingInterval":25000,"pingTimeout":20000,"max
  plain ws to "/" -> socket hang up
```

- **Transport fallback.** By default the client starts with HTTP long polling and upgrades to WebSocket when it can (4 polling exchanges here). That gets through proxies that block upgrades, at a price: during the polling phase several HTTP requests of one session must reach **the same instance**, so with more than one instance socket.io needs **sticky sessions** at the load balancer (Day 99), unless clients use `transports: ['websocket']` only.
- **Acknowledgements** (`emitWithAck`): request/response over the socket, with timeouts.
- **Rooms and namespaces**: named groups of sockets to broadcast to (`io.to('product:1').emit(...)`), on one server.
- **Automatic reconnection** with backoff, buffering of events while disconnected, and heartbeats (`pingInterval` 25 s, `pingTimeout` 20 s by default, visible in the open packet).
- **Middleware for the connection** (`io.use`) where you authenticate from `socket.handshake.auth`.
- **It is not interoperable**: a plain WebSocket client gets Engine.IO packets (`0{"sid":...}`) and must speak the protocol; a socket.io client cannot talk to a plain WebSocket server.

Choose `ws` when you control both ends, want the smallest moving parts and are ready to write reconnection, resume and routing; choose socket.io when you want those features now and can accept its protocol, its client library and the sticky-session or websocket-only constraint.

### More than one instance

Every connection lives on one instance, and a broadcast on instance A only reaches A's clients:

```text
no fan-out:   client on A got 1 change(s), client on B got 0
with a bus:   client on A got 1 change(s), client on B got 1
```

The standard fix is a **bus** that every instance both publishes to and subscribes to: Redis pub/sub (one channel per topic, or one channel plus filtering), NATS, or a broker. Each instance delivers to its own local clients. Properties to know:

- **Redis pub/sub is fire-and-forget**: an instance that is disconnected or restarting when a message is published never receives it, and nothing is stored. For a feed where a missed message matters, put a sequence id in every message and let clients resume from a log (a Redis Stream, the database, Day 106's cursor), using pub/sub only as the "something changed" signal.
- **A subscribed Redis connection cannot run other commands** (only `SUBSCRIBE`-family commands, `PING`, `QUIT`): use one connection to publish and another to subscribe.
- **Every instance receives every message**, then filters. With N instances and M messages per second, the bus carries N × M deliveries; sharded pub/sub (Redis 7 `SPUBLISH`, `> Verify:` your version and client) or a topic-per-instance routing scheme helps at large scale.
- **socket.io** does this with an **adapter**: `@socket.io/redis-adapter` (and a sharded variant) makes `io.to(room).emit()` reach the room's members on every instance. `> Verify:` the package name and options for your socket.io version; it is not installed in this course.
- **Load balancing** WebSockets: connections are long, so a new instance receives almost none of the existing load (Day 99); use least connections, cap connections per instance, and rebalance by closing a fraction of connections gently (they reconnect elsewhere). Proxies must pass `Upgrade` and `Connection` headers and have an idle timeout longer than the heartbeat (nginx needs `proxy_http_version 1.1` and the two headers set explicitly, `> Verify:` the directives).
- **Deploys**: every deploy closes every connection on the old instances. Close them with `1001` (going away) or `1012` (service restart), and make clients reconnect with jitter, or the new instances receive the whole fleet in the same second.

## Code (20 min)

Install: `npm i express ws socket.io socket.io-client ioredis` and `npm i -D typescript @types/node @types/express @types/ws`. Everything type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`); run with `node file.ts` (Node 22.18+) or `npx tsx`.

### A `ws` endpoint next to Express

```ts
// ws-server.ts: a WebSocket endpoint on the same port as an Express app.
// - the upgrade is checked BEFORE the handshake completes: Origin (403) and a ticket (401), on the raw socket
// - every 10 s a ping; a client that did not answer the previous ping is terminated (dead peer detection)
// - a client whose send buffer passes MAX_BUFFERED is terminated (backpressure)
// - messages published on this instance go to local clients, and through the BUS (if set) to other instances
import http from 'node:http';
import net from 'node:net';
import express from 'express';
import { WebSocketServer, WebSocket } from 'ws';

const PORT = Number(process.env.PORT ?? 3500);
const INSTANCE = process.env.INSTANCE ?? `i${PORT}`;
const PING_MS = Number(process.env.PING_MS ?? 10_000);
const MAX_BUFFERED = Number(process.env.MAX_BUFFERED ?? 1_048_576);
const TOKENS = new Map([['t-alice', 'alice'], ['t-bob', 'bob']]);   // stand-in for real token verification
const ALLOWED_ORIGINS = new Set((process.env.ALLOWED_ORIGINS ?? 'http://localhost:5173').split(','));
const stats = { httpRequests: 0, upgrades: 0, rejected: 0, terminatedDead: 0, closedSlow: 0, delivered: 0, maxBufferedKB: 0 };

const app = express();
app.use((_req, _res, next) => { stats.httpRequests++; next(); });          // does this run for the upgrade request?
app.get('/stats', (_req, res) => { res.json({ instance: INSTANCE, clients: wss.clients.size, ...stats, rssMB: Math.round(process.memoryUsage().rss / 1048576) }); });
app.post('/publish', express.json(), (req, res) => { publish(req.body); res.status(202).json({ instance: INSTANCE }); });

const server = http.createServer(app);
const wss = new WebSocketServer({ noServer: true, maxPayload: 64 * 1024 });

interface Client extends WebSocket { user: string; alive: boolean }

server.on('upgrade', (req, socket, head) => {
  const url = new URL(req.url ?? '/', 'http://x');
  if (url.pathname !== '/ws') { socket.destroy(); return; }
  const origin = req.headers.origin;                                         // CORS does not apply to WebSockets: check it yourself
  if (origin !== undefined && !ALLOWED_ORIGINS.has(origin)) {
    stats.rejected++;
    socket.write('HTTP/1.1 403 Forbidden\r\nConnection: close\r\nContent-Length: 0\r\n\r\n');
    socket.destroy();
    return;
  }
  const user = TOKENS.get(url.searchParams.get('ticket') ?? '');            // browsers cannot set headers on a WebSocket: a short-lived ticket
  if (!user) {
    stats.rejected++;
    socket.write('HTTP/1.1 401 Unauthorized\r\nConnection: close\r\nContent-Length: 0\r\n\r\n');
    socket.destroy();
    return;
  }
  wss.handleUpgrade(req, socket, head, (ws) => {
    stats.upgrades++;
    const c = ws as Client;
    c.user = user; c.alive = true;
    c.on('pong', () => { c.alive = true; });
    c.on('message', (data, isBinary) => {
      if (isBinary) { c.close(1003, 'text only'); return; }
      let msg: unknown;
      try { msg = JSON.parse(String(data)); } catch { c.close(1007, 'invalid JSON'); return; }
      c.send(JSON.stringify({ type: 'ack', of: msg, user: c.user, instance: INSTANCE }));
    });
    c.send(JSON.stringify({ type: 'hello', user, instance: INSTANCE }));
  });
});

// dead peers: a connection can look open for minutes after the other side vanished (no FIN ever arrives)
const pinger = setInterval(() => {
  for (const ws of wss.clients) {
    const c = ws as Client;
    if (!c.alive) { stats.terminatedDead++; c.terminate(); continue; }
    c.alive = false;
    c.ping();
  }
}, PING_MS);
wss.on('close', () => clearInterval(pinger));

function deliverLocal(payload: string): void {
  for (const ws of wss.clients) {
    if (ws.readyState !== WebSocket.OPEN) continue;
    if (ws.bufferedAmount > MAX_BUFFERED) {
      // close(1013) would queue a close frame BEHIND the full buffer, and a peer that does not read never gets it:
      // the connection (and its buffer) would stay. terminate() destroys the socket at once.
      stats.closedSlow++;
      ws.terminate();
      continue;
    }
    ws.send(payload);
    stats.delivered++;
    stats.maxBufferedKB = Math.max(stats.maxBufferedKB, Math.round(ws.bufferedAmount / 1024));
  }
}

// ---- fan-out across instances through a bus (Redis pub/sub in production; a tiny TCP broker here) ----------------
let bus: net.Socket | null = null;
if (process.env.BUS_PORT) {
  bus = net.connect(Number(process.env.BUS_PORT), '127.0.0.1');
  let buf = '';
  bus.setEncoding('utf8');
  bus.on('data', (d: string) => {
    buf += d;
    let i;
    while ((i = buf.indexOf('\n')) >= 0) { const line = buf.slice(0, i); buf = buf.slice(i + 1); deliverLocal(line); }
  });
}
function publish(body: unknown): void {
  const payload = JSON.stringify({ type: 'stock', origin: INSTANCE, body });
  if (bus) bus.write(payload + '\n');     // the bus sends it back to every instance, this one included
  else deliverLocal(payload);
}

server.listen(PORT, () => console.log(`ready ${INSTANCE}`));
```

The stand-in bus (experiment only; Redis in production):

```js
// bus.mjs: a 15-line pub/sub broker over TCP, standing in for Redis PUBLISH/SUBSCRIBE in this experiment only.
// Every line a member writes is sent to every member (the sender included). No persistence, no acks: like Redis pub/sub,
// a member that is disconnected when a message is published never receives it.
import net from 'node:net';
const members = new Set();
net.createServer((s) => {
  members.add(s);
  let buf = '';
  s.setEncoding('utf8');
  s.on('data', (d) => { buf += d; let i; while ((i = buf.indexOf('\n')) >= 0) { const line = buf.slice(0, i + 1); buf = buf.slice(i + 1); for (const m of members) m.write(line); } });
  s.on('close', () => members.delete(s));
  s.on('error', () => {});
}).listen(Number(process.env.BUS_PORT ?? 6390), () => console.log('ready bus'));
```

The production bus with ioredis (type-checked, not run here):

```ts
// redis-bus.ts: the production version of bus.mjs. Type-checked against ioredis 6.1.1; NOT run against a Redis server here.
import { Redis } from 'ioredis';

export interface Bus { publish(payload: string): Promise<number>; close(): Promise<void> }

export function createRedisBus(url: string, channel: string, onMessage: (payload: string) => void): Bus {
  const pub = new Redis(url);
  const sub = new Redis(url);                 // a connection in subscriber mode can only run (P)SUBSCRIBE, UNSUBSCRIBE, PING, QUIT
  void sub.subscribe(channel);                // ioredis re-subscribes by itself after a reconnect
  sub.on('message', (ch: string, msg: string) => { if (ch === channel) onMessage(msg); });
  return {
    publish: (payload) => pub.publish(channel, payload),   // resolves with the number of subscribers that received it
    close: async () => { await sub.quit(); await pub.quit(); },
  };
}
```

### Driving it by hand

```bash
node ws-server.ts &                                              # port 3500
npx wscat -c "ws://localhost:3500/ws?ticket=t-alice"             # if you have wscat; or use the Node client below
curl -i -N -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' \
     -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' -H 'Origin: https://evil.example' "localhost:3500/ws?ticket=t-alice"   # 403
curl -s -X POST localhost:3500/publish -H 'Content-Type: application/json' -d '{"productId":1,"onHand":7}'
```

```js
// client.mjs: node client.mjs  (connects, sends one message, prints everything it receives)
import WebSocket from 'ws';
const ws = new WebSocket('ws://127.0.0.1:3500/ws?ticket=t-bob');
ws.on('open', () => ws.send(JSON.stringify({ hi: 1 })));
ws.on('message', (m) => console.log('<-', String(m)));
ws.on('close', (code, reason) => console.log('closed', code, String(reason)));
```

```text
<- {"type":"hello","user":"bob","instance":"i3500"}
<- {"type":"ack","of":{"hi":1},"user":"bob","instance":"i3500"}
<- {"type":"stock","origin":"i3500","body":{"productId":1,"onHand":7}}     (after the curl publish)
```

The experiments of today's Concept (`exp.mjs` with raw-socket clients for the dead and slow peers, two instances with and without the bus, and `sio.mjs` for socket.io) are built from these pieces; the raw handshake used to simulate a peer that never reads is:

```js
// a client that completes the handshake and then never reads a byte (a dead or stuck peer)
import net from 'node:net';
import crypto from 'node:crypto';
const key = crypto.randomBytes(16).toString('base64');
const s = net.connect(3500, '127.0.0.1', () => s.write(
  `GET /ws?ticket=t-alice HTTP/1.1\r\nHost: x\r\nUpgrade: websocket\r\nConnection: Upgrade\r\nSec-WebSocket-Key: ${key}\r\nSec-WebSocket-Version: 13\r\n\r\n`));
s.once('data', (d) => { console.log(String(d).split('\r\n')[0]); s.pause(); });   // print "101 Switching Protocols", then stop reading
```

### socket.io in 40 lines

```js
// sio.mjs: what socket.io adds on top of WebSockets, seen from the server
import http from 'node:http';
import { Server } from 'socket.io';
import { io as connect } from 'socket.io-client';
import WebSocket from 'ws';
import { setTimeout as sleep } from 'node:timers/promises';

const httpServer = http.createServer();
const ioServer = new Server(httpServer);
let polling = 0;
ioServer.engine.on('headers', (_h, req) => { if (req.url.includes('transport=polling')) polling++; });   // engine.io handles its own HTTP path
ioServer.engine.on('connection', (s) => {
  console.log(`  engine.io connection opened over: ${s.transport.name}`);
  s.on('upgrade', (t) => console.log(`  engine.io upgraded to: ${t.name}`));
});
ioServer.use((socket, next) => (socket.handshake.auth?.token === 't-alice' ? next() : next(new Error('unauthorized'))));
ioServer.on('connection', (socket) => {
  socket.join('product:1');                                        // a room: a named group of sockets on this server
  socket.on('reserve', (body, ack) => ack({ ok: true, body }));    // an acknowledgement: request/response over the socket
});
await new Promise((r) => httpServer.listen(3510, r));

console.log('--- default client');
const c = connect('http://127.0.0.1:3510', { auth: { token: 't-alice' } });
await new Promise((r) => c.on('connect', r));
await sleep(500);
console.log(`  transport now: ${c.io.engine.transport.name}; HTTP long-polling responses before that: ${polling}`);
console.log('  emitWithAck ->', JSON.stringify(await c.emitWithAck('reserve', { productId: 1, qty: 2 })));
const got = new Promise((r) => c.on('stock', r));
ioServer.to('product:1').emit('stock', { productId: 1, onHand: 9 });
console.log('  room broadcast ->', JSON.stringify(await got));
c.close();

console.log('--- websocket-only client');
const p0 = polling;
const w = connect('http://127.0.0.1:3510', { auth: { token: 't-alice' }, transports: ['websocket'] });
await new Promise((r) => w.on('connect', r));
console.log(`  long-polling responses: +${polling - p0}`);
w.close();

console.log('--- bad token');
const bad = connect('http://127.0.0.1:3510', { auth: { token: 'nope' }, transports: ['websocket'], reconnection: false });
console.log('  connect_error ->', await new Promise((r) => bad.on('connect_error', (e) => r(e.message))));

console.log('--- plain WebSocket clients');
const raw = new WebSocket('ws://127.0.0.1:3510/socket.io/?EIO=4&transport=websocket');
const first = new Promise((r) => raw.once('message', (m) => r(String(m))));
console.log('  first frame on /socket.io/:', (await first).slice(0, 90));
raw.close();
const plain = new WebSocket('ws://127.0.0.1:3510/');
console.log('  plain ws to "/" ->', await new Promise((r) => { plain.on('open', () => r('open')); plain.on('error', (e) => r(e.message)); }));
process.exit(0);
```

Its output is the block in the Concept section.

## Build (20 min)

**Goal:** Stockroom has an authenticated `ws` endpoint for stock changes that survives dead and slow clients, and a change made through either of two instances reaches clients on both.

**Steps**

1. **Tickets.** `POST /v1/realtime/tickets` (any authenticated user) returns `{ ticket, expiresIn: 30 }`: a random 32-byte value stored in Redis as `ws-ticket:<hash>` → `{ userId, role }` with a 30-second TTL, consumed (deleted) on first use (`GETDEL`, or a Lua `GET`+`DEL`). Never accept the access token itself in the URL.
2. **`src/realtime/ws.ts`.** `attachWebSocket(server, deps)`: `WebSocketServer({ noServer: true, maxPayload: 16 * 1024 })`; on `'upgrade'` for `/v1/ws`: check `Origin` against `CORS_ORIGINS` (Day 66) when present, consume the ticket, cap connections per instance (`WS_MAX_CONNECTIONS`, default 5,000) and per user (5), then `handleUpgrade`. Log each connection with a generated id (no Express request id exists here) and count `ws_connections` / `ws_rejected_total{reason}` (Day 81).
3. **Protocol.** Client messages: `{ "type": "subscribe", "productIds": [1, 2] }` and `{ "type": "unsubscribe", ... }`, validated with Zod (`.strict()`, at most 100 ids); anything else closes with `1008`. Server messages: `{ "type": "stock", "id": <movement id>, "productId", "onHand" }`, sent only to sockets subscribed to that product.
4. **Health of the fleet.** Ping every 20 s, terminate on a missed pong; terminate any socket with `bufferedAmount` over 512 KiB; on `SIGTERM`, close every socket with `1001` before `server.close()` (Day 80).
5. **Fan-out.** After the movement transaction commits, publish `{ id, productId, onHand }` on the Redis channel `stock-changes` with the `createRedisBus` above; each instance delivers to its local subscribers. A movement made on instance A must reach a client on instance B.
6. **Where the routes are mounted.** In `src/server.ts`: `const server = http.createServer(app); attachWebSocket(server, deps); server.listen(...)`. `createApp` stays free of sockets, so the Day 73 tests are unchanged.

**Acceptance criteria**

```bash
TICKET=$(curl -s -X POST localhost:3000/v1/realtime/tickets -H "Authorization: Bearer $TOKEN" | jq -r .ticket)
node -e "const W=require('ws');const w=new W('ws://localhost:3000/v1/ws?ticket=$TICKET');w.on('open',()=>w.send(JSON.stringify({type:'subscribe',productIds:[1]})));w.on('message',m=>console.log(String(m)))" &
curl -s -X POST localhost:3001/v1/products/1/movements -H "Authorization: Bearer $MGR" -H 'Content-Type: application/json' -d '{"delta":2,"reason":"receipt"}' >/dev/null
# the client on :3000 prints {"type":"stock","id":...,"productId":1,"onHand":...}   (the movement went through :3001)
node -e "const W=require('ws');const w=new W('ws://localhost:3000/v1/ws?ticket=$TICKET');w.on('unexpected-response',(q,r)=>console.log(r.statusCode));w.on('error',()=>{})"   # 401: the ticket was single use
node -e "const W=require('ws');const w=new W('ws://localhost:3000/v1/ws?ticket=x',{origin:'https://evil.example'});w.on('unexpected-response',(q,r)=>console.log(r.statusCode));w.on('error',()=>{})"  # 403
curl -s localhost:9464/metrics | grep -E '^ws_(connections|rejected_total)'                         # present
```

Add a test (Vitest, Day 73) that starts the server on an ephemeral port, connects a raw socket that completes the handshake and never answers pings, and asserts it is gone within two ping intervals (use a short interval in the test configuration).

<details>
<summary>Solution notes</summary>

- **Ticket consumption** in one atomic step: `GETDEL` (Redis 6.2+) or `EVAL "local v = redis.call('GET', KEYS[1]); if v then redis.call('DEL', KEYS[1]) end; return v"`. Store only a hash of the ticket (Day 62's API-key pattern) so a Redis dump does not contain usable tickets.
- **Rejecting on the raw socket:**

```ts
function reject(socket: import('node:stream').Duplex, status: 401 | 403 | 429 | 503, reason: string): void {
  const text = { 401: 'Unauthorized', 403: 'Forbidden', 429: 'Too Many Requests', 503: 'Service Unavailable' }[status];
  socket.write(`HTTP/1.1 ${status} ${text}\r\nConnection: close\r\nContent-Length: 0\r\n\r\n`);
  socket.destroy();
  wsRejected.inc({ reason });
}
```

- **Per-user cap**: a `Map<userId, Set<WebSocket>>` on the instance; across instances, a Redis counter with a TTL refreshed by the heartbeat, if the cap must be global.
- **Subscriptions** live on the socket (`c.products = new Set<number>()`); the fan-out handler loops over `wss.clients` and checks the set. With many products and clients keep an index `Map<productId, Set<WebSocket>>` instead, updated on subscribe, unsubscribe and close.
- **Ordering and gaps.** Redis pub/sub may drop a message for an instance that was reconnecting; carry the movement `id` and let the client ask `GET /v1/stock/changes?since=<id>` (Day 106) after a reconnect. That is the WebSocket version of `Last-Event-ID`, and the reason Day 108's SSE needs no extra endpoint for it.
- **Testing without Redis**: inject the bus (`deps.bus`) and use an in-memory fake in the unit tests; the two-instance test runs in the compose stack.
- **Why not socket.io here**: Stockroom's clients only receive; there is no two-way feature that needs acks or rooms beyond product subscriptions. If you prefer socket.io, use `transports: ['websocket']` on clients or sticky sessions in nginx, and the Redis adapter for fan-out (`> Verify:` its package and options).

</details>

## Pitfalls

- **Expecting Express middleware to run on the upgrade**: authentication, logging, rate limiting and shedding all have to be done in the `'upgrade'` handler.
- **No Origin check with cookie authentication**: cross-site WebSocket hijacking.
- **A long-lived access token in the WebSocket URL**: it lands in proxy and access logs; use a short-lived, single-use ticket.
- **No heartbeat**: dead connections accumulate, and proxies close idle ones silently.
- **No send-buffer limit**: one slow client grows memory without bound; `close()` on a stuck client does nothing, `terminate()` does.
- **The default `maxPayload` (100 MiB in `ws`)** on a JSON command channel; no schema validation on messages.
- **Broadcasting from one instance only**: works in development, fails silently with two instances.
- **Treating Redis pub/sub as reliable delivery**: messages published while an instance is reconnecting are gone; carry ids and resume from a log.
- **socket.io behind a round-robin balancer with polling enabled**: the polling requests of one session land on different instances and fail; use sticky sessions or WebSocket-only transport.
- **Deploying without a drain plan**: every client reconnects at the same moment to the new instances.
- **Authorizing only at connect**: permissions change and tokens expire while the socket stays open.

## Interview corner

**1. [J] How does a WebSocket connection start?**
With an HTTP/1.1 `GET` carrying `Upgrade: websocket`, `Connection: Upgrade`, a random `Sec-WebSocket-Key` and the version; the server answers `101 Switching Protocols` with `Sec-WebSocket-Accept` (a SHA-1 of the key and a fixed GUID), and from then on the TCP connection carries WebSocket frames in both directions. Client frames are masked; there are text, binary, ping, pong and close frames.
*Follow-up: does the `Sec-WebSocket-Accept` header secure anything?* No; it only proves the server understood the WebSocket handshake. Security comes from TLS (`wss://`), the Origin check and authentication.

**2. [J] Why doesn't my Express auth middleware protect my WebSocket endpoint?**
Because the upgrade is an `'upgrade'` event on Node's HTTP server, not a request that goes through the Express app; middleware never runs for it. Authenticate (and check `Origin`, rate-limit, log) inside the upgrade handler before calling `handleUpgrade`, and reject by writing a raw `401`/`403` response on the socket.
*Follow-up: how do browsers send credentials?* Cookies are sent automatically (so the Origin check is mandatory); custom headers cannot be set, so token-based apps exchange their token for a short-lived ticket passed in the URL.

**3. [M] How do you detect dead WebSocket connections?**
Application-level heartbeats: the server pings every N seconds and terminates a client that did not answer the previous ping. TCP alone can keep a connection that lost its peer "open" for a long time because nothing is sent. In my test, with a one-second ping, a silent client was terminated after 1.9 s. The heartbeat also keeps proxies from closing idle connections.
*Follow-up: `close()` or `terminate()`?* `terminate()` for dead or stuck peers: a close frame needs the peer to read it, and my test showed a stuck client staying connected after `close()`.

**4. [M] What is backpressure for a WebSocket server, and how do you handle it?**
`send()` never blocks; when a client reads slowly the data accumulates in the socket's buffer (`bufferedAmount`). A client that stopped reading grew a 32 MB buffer in my test. Check `bufferedAmount` before sending and drop (terminate) clients above a limit, or skip messages for them if the protocol tolerates it and the client can resync from a log.
*Follow-up: what about the client sending too much to you?* `maxPayload` caps message size (the `ws` default is 100 MiB), plus a per-connection message rate limit.

**5. [M] socket.io or plain WebSockets?**
socket.io gives automatic reconnection, acknowledgements, rooms and namespaces, event buffering while disconnected, a polling fallback, and an adapter for multi-instance broadcasts; the price is its own protocol (clients must use its library), the extra machinery, and sticky sessions when the polling transport is enabled. Plain `ws` is smaller and interoperable, and you build reconnection, resume and routing yourself. For a server-to-client feed, SSE often beats both.
*Follow-up: why does socket.io need sticky sessions?* The polling transport is several HTTP requests that belong to one session held in one instance's memory; a balancer that spreads them over instances breaks the session. With `transports: ['websocket']` there is one connection and no stickiness needed.

**6. [S] Scale a chat-like WebSocket service from one instance to fifty.**
Connections are pinned to instances, so broadcasts need a bus: each instance subscribes to Redis pub/sub (or NATS, a broker) and delivers to its local sockets; room membership is local, the bus carries messages, and messages carry ids so that clients can resume from a durable log after a drop because pub/sub is fire-and-forget. Capacity is planned by connections (memory per connection and per send buffer, file descriptors, fan-out CPU), with per-instance and per-user caps and a least-connections balancer. Heartbeats, send-buffer limits and message validation keep the fleet clean. Deploys drain gradually with `1001`/`1012` closes and jittered client reconnects; new instances fill through reconnections, so rebalance deliberately. At larger scale, shard rooms to instances (route by room id) so that every instance does not receive every message.
*Follow-up: what fails first?* Usually the fan-out of a very large room (one message × many sockets) and reconnect storms on deploys.

**7. [S] A WebSocket service's memory grows by a few hundred MB a day and is fine after a restart. Where do you look?**
Per-connection state that outlives the connection (listeners on a global emitter, entries in a `Map` of users to sockets, timers) not removed on `'close'`; sockets that are dead but never detected (no heartbeat, so `clients.size` keeps growing); send buffers of slow clients without a cap; and per-connection compression contexts if `permessage-deflate` is on. Compare `wss.clients.size` with the expected online users, chart `bufferedAmount` totals, and take heap snapshots a few hours apart and diff them (Day 96).
*Follow-up: how would you prevent recurrence?* A metric of connections and buffered bytes per instance with alerts, and a test that connects and disconnects thousands of clients and checks the heap returns to its floor.

## In a real codebase

This repository opens no WebSocket of its own, but it is a client of a long-lived, multiplexed protocol: gRPC over HTTP/2 to MarketDataHub. [src/grpc/client.ts](../../../../src/grpc/client.ts) loads the `.proto` files from `grpc-client/protos` once and builds one client per service (`Funds`, `TSEData`, `MajorShareholders`, and `SoorinMarketData`, which is constructed although its streaming RPC is out of phase 1 scope, CLAUDE.md §5), all with `grpc.credentials.createInsecure()` (plaintext HTTP/2, so the network between the services must be trusted) and no channel options; the API key travels as `authorization: Bearer …` metadata on every call (`createAuthMetadata`). In today's terms: many concurrent calls share HTTP/2 connections instead of opening one per request; with no options set, client keepalive pings are **off** (grpc-js 1.14's `transport.js` sets `keepaliveTimeMs = -1` unless `grpc.keepalive_time_ms` is given; read on Day 110), so a silently dead connection to MarketDataHub is noticed only when a call fails; and a server-streaming RPC like `SoorinMarketData` would bring exactly today's problems: backpressure, detecting a dead stream, reconnecting and resuming from a position. Day 110 reads this client in detail. I read the file and did not run the service.

## Further reading

- RFC 6455, The WebSocket Protocol (handshake, framing, masking, close codes): https://www.rfc-editor.org/rfc/rfc6455
- `ws` README (server options, `noServer` with `handleUpgrade`, ping/pong heartbeat example): https://github.com/websockets/ws
- socket.io documentation, "Using multiple nodes" (sticky sessions and adapters): https://socket.io/docs/v4/using-multiple-nodes/

Next: [Day 108: Server-Sent Events in Express](day-108-server-sent-events.md)
