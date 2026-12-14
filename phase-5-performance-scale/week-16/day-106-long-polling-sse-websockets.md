# Day 106: Long polling vs SSE vs WebSockets

**Day 106 · Phase 5: Performance and scale · Week 16 · Level: Senior**

## Goal

By the end of today you can:

- explain how a server pushes data over a protocol built for request and response: short polling, long polling, Server-Sent Events and WebSockets, what each looks like on the wire and what it costs the server per client and per event;
- build a change feed with a **cursor** that never loses an event silently (resume after a disconnect, and an explicit "reset" when the client is too far behind);
- choose between the four for a given feature with a decision table, and name the failure modes each one brings (reconnect storms, proxy timeouts, buffering, state per instance).

## Recall (10 min)

1. (Day 105) In Lab 13 the route's throughput stopped at about 120 requests per second with a pool of 10 connections. What measurement pointed at the cause, and what was the arithmetic?
2. (Day 99) Why is a list of SSE subscribers kept in a process's memory a form of hidden state, and what breaks with two instances?
3. (Day 80) A graceful shutdown calls `server.close()`. Why can it wait forever when clients hold long-lived responses open, and what do you do about it?

<details>
<summary>Answers</summary>

1. The pool's hold time against its query time: connections were held about 92 ms for a 7 ms query, because the handler awaited the pricing call before releasing. Little's law: 10 connections ÷ 0.092 s ≈ 110 requests per second, matching the measured ceiling.
2. A subscriber is connected to one instance, so only that instance's in-memory list knows about it. A change made through the other instance is published on that instance's emitter and never reaches the first instance's subscribers. Fan-out across instances needs a shared channel (Redis pub/sub, PostgreSQL `LISTEN/NOTIFY`, a broker), Days 107 and 108.
3. `server.close()` stops accepting new connections and waits for the existing ones to finish; a long-poll or SSE response never finishes on its own, so the close never completes. On shutdown, end those responses yourself (send a final event or `204`, then `res.end()`), let clients reconnect to another instance, and keep the forced-exit timer as the backstop.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0, server and clients on the same machine (the clients' own parsing competes with the server for CPU, so the larger runs overstate delays). WebSockets need a library and are measured on Day 107; today they appear in the design discussion only.

### The problem: HTTP answers questions, it does not volunteer

HTTP/1.1 is request and response: the server speaks only when asked. A stock level that changes on the server reaches a client only when the client asks again, or when a response is kept open so the server can keep writing. Every "real-time" technique on the web is one of those two ideas:

```text
short polling   client: GET?  GET?  GET?  GET?  GET?        (every N seconds, mostly "nothing new")
long polling    client: GET? ............... answer  GET? ... answer   (the server holds each request until there is news)
SSE             client: GET  ->  one response that never ends: event, event, event ...   (server -> client only)
WebSocket       client: GET + Upgrade -> 101 -> a different protocol on the same TCP connection, both directions
```

- **Short polling**: `GET /changes?since=<cursor>` every N seconds. Trivial on the server, works through anything, but the delay is up to N seconds and most requests return nothing.
- **Long polling** (a "hanging GET"): the server **holds** the request until there is something newer than the cursor, or a timeout passes (then `204 No Content`), and the client immediately asks again. Near-real-time over plain HTTP.
- **Server-Sent Events** (the `text/event-stream` format, defined in the HTML Living Standard): one `GET`, a response that never ends, and the server writes framed events into it. One direction only. Browsers' `EventSource` reconnects automatically and sends the last `id:` it saw as the `Last-Event-ID` request header, so the server can resume.
- **WebSockets** (RFC 6455): an HTTP request with `Upgrade: websocket` becomes, after `101 Switching Protocols`, a framed, bidirectional protocol on the same TCP connection. Lowest overhead per message and both directions, but it is no longer HTTP: no status codes per message, no automatic reconnection or resume, no HTTP caching, and every proxy on the way must support the upgrade.

### The wire format of SSE

```text
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
X-Accel-Buffering: no

: keep-alive                                   <- a comment line: ignored by clients, keeps proxies from timing out

id: 1005                                       <- the cursor the client will send back as Last-Event-ID
event: stock                                   <- the event type (default "message")
data: {"id":1005,"productId":1,"onHand":1004}
                                               <- a blank line ends the event

retry: 5000                                    <- optional: reconnect delay the client should use, in ms
```

Lines are `field: value`; an event ends with an empty line; `data:` can repeat for multi-line payloads. It is text (UTF-8) only.

### Experiment 1: the same feed, three ways, with rare events

100 clients, 30 seconds, one change every 2 seconds (14 changes); short polling every second; long polling with a 25 s timeout; SSE with a 15 s heartbeat:

```text
                 delivered   delay p50 / p99 / max     requests   requests per event per client   server bytes out
short polling      14/14        466 / 1,013 / 1,014 ms   2,943              2.10                      820 KB
long polling       13/13         55 /   136 /   160 ms   1,400              1.08                      399 KB
SSE                14/14         10 /    26 /    28 ms     100              0.07 (one per client)     147 KB
```

Every client received every change in all three (the cursor did its job). The differences are delay and waste. Short polling's delay is half the interval on average and the whole interval at worst, and 2,943 requests carried 14 changes. Long polling cut the delay to tens of milliseconds and the requests to about one per change per client. SSE delivered in about 10 ms with **one request per client for the whole run** and the fewest bytes (no headers per event).

Long polling's delay (55 ms median against 10 ms for SSE) is the **reconnect herd**: when a change arrives, all 100 waiting requests are answered at once, and all 100 clients send a new request at once, through the whole Express stack again. On a single machine that burst is the delay.

### Experiment 2: busy feed

Same 100 clients, a change every 50 ms (20 per second) for 20 seconds:

```text
                 changes published   delivered   delay p50 / p99      requests    server bytes out
short polling          276            276/276      512 / 1,011 ms       1,976        2,120 KB
long polling           110            110/110       45 /   109 ms      11,100        3,403 KB
SSE                    271            271/271        6 /    17 ms         100        2,501 KB
```

Under a busy feed long polling **degenerates**: every change wakes every client, so it becomes one full request per change per client (11,100 requests for 110 changes) and costs more than short polling. It slowed the whole machine enough that the publisher only managed 110 changes in 20 seconds against 271–276 for the other two. Short polling, by contrast, batches naturally (each poll carries all changes since the last one: 0.07 requests per change per client) at the price of delay. SSE did both: low delay and no requests.

If you must long-poll a busy feed, make the server wait a little before answering (collect changes for 50–100 ms) so that each response carries a batch; that is a deliberate trade of delay for load.

### Experiment 3: 2,000 idle clients

```text
                 server RSS (start -> 2,000 connected)   delay p50 / p99 per change
long polling          58 -> 85 MB                           1,170 / 2,556 ms
SSE                   57 -> 86 MB                             192 /   435 ms
```

An idle open connection cost the server about **14 KB** of resident memory here (Node's socket, HTTP parser state, the Express request and response objects, the listener). 2,000 connections is cheap; 200,000 on one process is about 3 GB before any application state, which is why connection-heavy services size instances by connections, not by requests per second. The delays at 2,000 clients are dominated by fan-out on one shared machine (2,000 writes on the server and 2,000 parses on the client side for every change), and long polling paid again for the reconnect herd.

### Cursors, resume and "you are too far behind"

A push channel will drop. Clients sleep, networks change, instances restart during a deploy. The protocol must say **where to resume**, and the server must be honest when it cannot:

- Every change has an **increasing id** (a log position). The client keeps the last id it applied and sends it back: `?since=` for polling, `Last-Event-ID` for SSE (automatic in browsers), its own message for WebSockets.
- The server keeps a **bounded** buffer (here the newest 1,000 changes). A client whose cursor is older than the buffer has **missed changes that no longer exist**; sending it "what we still have" as if it were complete corrupts its view silently. My first version did exactly that. The fix: return `reset: true` (SSE: an `event: reset`), so the client reloads the full state (`GET /v1/products`) and continues from the new cursor.
- Delivery is **at least once**: after a reconnect the client may see an id it already applied; applying by id (or ignoring ids ≤ its cursor) makes that harmless.
- Ids taken from a database **sequence** are a trap for cursors: two transactions take ids 100 and 101, 101 commits first, a reader moves its cursor to 101, and 100 (committed a moment later) is behind the cursor forever. Mitigations: read only rows older than your longest transaction can be (a small time lag), read a small window behind the cursor and de-duplicate, or produce the feed from a single writer (the outbox relay on Day 123). Know the problem; it is a classic bug in change feeds.

### What each technique demands from the server

| | Short polling | Long polling | SSE | WebSocket |
| --- | --- | --- | --- | --- |
| Delay | up to the interval | one round trip | immediate | immediate |
| Direction | client pulls | client pulls | server -> client | both |
| Requests | one per interval per client | one per change (or timeout) per client | one per connection | one upgrade per connection |
| Open connections | none between polls | one per client | one per client | one per client |
| Through proxies, CDNs, firewalls | always | yes, if the timeout is under every idle timeout | yes, with heartbeats and buffering off | needs `Upgrade` support end to end |
| Resume after a drop | the cursor | the cursor | `Last-Event-ID` (automatic in browsers) | your own protocol |
| Auth | normal per request | normal per request | at connect (headers or cookie); the token can expire mid-stream | at upgrade; re-check on long sessions |
| Express middleware | runs per request | runs per request | runs once | runs only on the upgrade request, if at all (Day 107) |
| Fan-out across instances | not needed (reads the store) | needed for wake-ups, or recheck the store | needed | needed |

### Server-side traps

- **Timeouts.** Node's defaults do not cut a long response: `requestTimeout` (300 s) limits how long the server waits to **receive** the request, `headersTimeout` (60 s) the headers, `keepAliveTimeout` (5 s) the idle time *between* requests, and `server.timeout` is 0 (off) by default (Day 83). Proxies and load balancers are what cut idle responses: a long-poll timeout must be shorter than every idle timeout on the path (nginx's `proxy_read_timeout` is 60 s by default, `> Verify:` for your version and your cloud balancer), and an SSE stream needs a heartbeat comment more often than that (15 s here).
- **Buffering.** A proxy that buffers responses holds events back: send `X-Accel-Buffering: no` for nginx or turn `proxy_buffering` off for the location. The `compression` middleware compresses `text/event-stream` **by default and holds events until its buffer fills** (Day 97 measured three events arriving together after 195 ms): exclude event streams in its `filter`.
- **Backpressure.** `res.write` on a slow SSE client buffers in memory; a client that never reads grows without bound. Check `res.write`'s return value or `res.writableLength`, and drop clients whose buffer passes a limit (Day 108 builds it).
- **Listeners.** Each waiting request or stream adds a listener to the in-process emitter; remove it on `res.on('close')`, or every disconnected client leaks one (Day 8). `setMaxListeners(0)` silences the warning only because thousands are expected; the cleanup is what prevents the leak.
- **Reconnect storms.** After a deploy or a network blip, every client reconnects at once and asks for everything since its cursor. Browsers' `EventSource` waits a few seconds before reconnecting (`retry:` sets it); your own clients need backoff with jitter. Long polling has a herd on **every** change.
- **Shutdown.** End the open streams yourself on `SIGTERM` (Recall 3); otherwise the instance either never drains or drops clients mid-event.
- **Browsers' connection limit.** Over HTTP/1.1 a browser opens at most about six connections per origin, and each open SSE stream holds one: a user with several tabs can starve their own API requests. HTTP/2 multiplexes streams over one connection, which is the server-side fix (terminate HTTP/2 at the proxy). `> Verify:` the current per-origin limits of the browsers you support.

### Decision table

| Need | Choose | Why |
| ---- | ------ | --- |
| A dashboard that refreshes every 30–60 s, many clients, caches in front | short polling (with `ETag` / 304, Day 52) | simplest, cacheable, cheap per poll |
| Notifications that should arrive within a second, rare events, simple infrastructure | long polling or SSE | near-real-time over plain HTTP |
| A server -> client feed (stock levels, progress, logs), browsers and HTTP tooling, resume after drops | **SSE** | one connection, `Last-Event-ID`, works with normal auth and HTTP/2 |
| Two-way, high-frequency messages (chat with typing, collaborative editing, games, trading) | **WebSockets** | both directions, smallest overhead per message |
| Clients behind proxies you do not control that break long responses | short polling | the only one that never holds a connection |
| Mobile devices in the background | platform push notifications | an open connection drains the battery and is killed by the OS |

Stockroom's live stock levels are a server -> client feed with resume: SSE (Day 108). The long-poll endpoint you build today stays as the fallback for clients that cannot keep a stream open.

## Code (20 min)

Install: `npm i express` and `npm i -D typescript @types/node @types/express`. Type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`); run with `node server.ts` (Node 22.18+) or `npx tsx server.ts`.

```ts
// server.ts: one change log, three ways to read it.
//   GET /changes?since=<id>                    short poll: answers at once with whatever is newer than <id>
//   GET /changes/wait?since=<id>&timeoutMs=N   long poll: answers as soon as something newer exists, or 204 after N ms
//   GET /stream                                Server-Sent Events: one response that never ends; resumes from Last-Event-ID
//   POST /publish                              appends a change (the experiments call it); GET /stats reports counters
import express from 'express';
import { EventEmitter } from 'node:events';

interface Change { id: number; productId: number; onHand: number; at: number }

const log: Change[] = [];                 // the newest 1,000 changes; ids increase by one
let nextId = 1;
const bus = new EventEmitter();
bus.setMaxListeners(0);                   // one listener per waiting client: thousands are expected here
const stats = { shortPolls: 0, longPolls: 0, longPollTimeouts: 0, sseOpen: 0, sseMax: 0 };

// Changes newer than `id`. `reset` = the client is so far behind that changes it never saw were already dropped
// from the buffer: it must reload the full state instead of applying a partial list as if nothing were missing.
function since(id: number): { items: Change[]; reset: boolean } {
  const first = log[0]?.id ?? nextId;
  if (id < first - 1) return { items: log.slice(), reset: true };
  return { items: log.slice(Math.max(0, id - first + 1)), reset: false };
}

function publish(productId: number, onHand: number): Change {
  const c: Change = { id: nextId++, productId, onHand, at: Date.now() };
  log.push(c);
  if (log.length > 1000) log.shift();
  bus.emit('change', c);
  return c;
}

const app = express();
app.use(express.json());
app.post('/publish', (req, res) => { res.status(201).json(publish(Number(req.body.productId ?? 1), Number(req.body.onHand ?? 0))); });
// bytes on the wire (headers included), summed over every socket the server has had
const sockets = new Set<import('node:net').Socket>();
let closedBytes = 0;
app.get('/stats', (_req, res) => {
  let live = 0; for (const s of sockets) live += s.bytesWritten;
  res.json({ ...stats, bytesOut: closedBytes + live, connections: sockets.size, rssMB: Math.round(process.memoryUsage().rss / 1048576) });
});

app.get('/changes', (req, res) => {
  stats.shortPolls++;
  const after = Number(req.query.since ?? 0);
  const { items, reset } = since(after);
  res.json({ items, cursor: items.at(-1)?.id ?? after, reset });
});

app.get('/changes/wait', (req, res) => {
  stats.longPolls++;
  const after = Number(req.query.since ?? 0);
  const timeoutMs = Math.min(Number(req.query.timeoutMs ?? 25_000), 30_000);
  const ready = since(after);
  if (ready.items.length) { res.json({ ...ready, cursor: ready.items.at(-1)!.id }); return; }   // never wait if something is already there
  const onChange = () => {
    const next = since(after);
    if (!next.items.length) return;
    cleanup();
    res.json({ ...next, cursor: next.items.at(-1)!.id });
  };
  const timer = setTimeout(() => { cleanup(); stats.longPollTimeouts++; res.status(204).end(); }, timeoutMs);
  const cleanup = () => { clearTimeout(timer); bus.off('change', onChange); };
  bus.on('change', onChange);
  res.on('close', cleanup);                                // the client gave up: stop listening
});

app.get('/stream', (req, res) => {
  res.set({ 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache', Connection: 'keep-alive', 'X-Accel-Buffering': 'no' });
  res.flushHeaders();
  stats.sseOpen++; stats.sseMax = Math.max(stats.sseMax, stats.sseOpen);
  const send = (c: Change) => { res.write(`id: ${c.id}\nevent: stock\ndata: ${JSON.stringify(c)}\n\n`); };
  const last = Number(req.get('last-event-id') ?? req.query.since ?? NaN);
  if (Number.isFinite(last)) {                                         // resume: replay what the client missed
    const missed = since(last);
    if (missed.reset) res.write('event: reset\ndata: {}\n\n');        // too far behind: tell it to reload the state first
    for (const c of missed.items) send(c);
  }
  bus.on('change', send);
  const heartbeat = setInterval(() => res.write(': keep-alive\n\n'), 15_000);
  res.on('close', () => { clearInterval(heartbeat); bus.off('change', send); stats.sseOpen--; });
});

const server = app.listen(Number(process.env.PORT ?? 3400), (err) => { if (err) throw err; console.log('ready'); });
server.on('connection', (s) => { sockets.add(s); s.on('close', () => { sockets.delete(s); closedBytes += s.bytesWritten; }); });
```

The replay and the subscription happen in the same synchronous block, so no change can be published between them; if the replay read from a database (an `await`), a change published during the read would be missed or duplicated, and you would subscribe **first**, buffer, then replay and de-duplicate by id.

Try it by hand:

```bash
node server.ts &
curl -s -X POST localhost:3400/publish -H 'Content-Type: application/json' -d '{"productId":1,"onHand":5}'   # {"id":1,...}
curl -s "localhost:3400/changes?since=0"                       # {"items":[{"id":1,...}],"cursor":1,"reset":false}
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' "localhost:3400/changes/wait?since=1&timeoutMs=2000"   # 204 2.0...
curl -N localhost:3400/stream -H 'Last-Event-ID: 0'            # replays id 1, then waits; publish again in another terminal
```

What I saw while verifying the resume rules, after publishing 1,006 changes into the 1,000-change buffer:

```text
since=2 -> 1000 items, first id 6 reset true
since=1000 -> 5 items, reset false
long poll woke after 302 ms with id 1006          (a change was published 300 ms after the request)
long poll with nothing new: 204 after 509 ms      (timeoutMs=500)
SSE resume from 3, first frame: "event: reset\ndata: {}"
```

### The comparison harness

```js
// exp.mjs: node exp.mjs <short|long|sse> [clients] [seconds] [eventsPerSecond]
// Starts the server, connects N clients in the chosen mode, publishes changes at a fixed rate, and reports
// delivery delay (publish -> client), requests made, bytes the server sent and the server's RSS.
import { spawn } from 'node:child_process';
import { setTimeout as sleep } from 'node:timers/promises';

const [mode = 'long', clientsArg = '100', secondsArg = '30', rateArg = '0.5'] = process.argv.slice(2);
const CLIENTS = Number(clientsArg), SECONDS = Number(secondsArg), RATE = Number(rateArg);
const BASE = 'http://127.0.0.1:3400';
const srv = spawn(process.execPath, ['server.ts'], { stdio: ['ignore', 'pipe', 'inherit'] });
await new Promise((r) => srv.stdout.on('data', (d) => String(d).includes('ready') && r()));
const stats = async () => (await fetch(`${BASE}/stats`)).json();

const delays = []; const received = new Array(CLIENTS).fill(0); let errors = 0;
const stopAt = Date.now() + SECONDS * 1000;
const seen = (i, items) => { const now = Date.now(); for (const c of items) { delays.push(now - c.at); received[i]++; } };

async function shortPoller(i) {
  let cursor = 0;
  await sleep(Math.random() * 1000);                               // spread the clients over the polling interval
  while (Date.now() < stopAt) {
    try { const r = await (await fetch(`${BASE}/changes?since=${cursor}`)).json(); seen(i, r.items); cursor = r.cursor; } catch { errors++; }
    await sleep(1000);
  }
}
async function longPoller(i, signal) {
  let cursor = 0;
  while (Date.now() < stopAt) {
    try {
      const res = await fetch(`${BASE}/changes/wait?since=${cursor}&timeoutMs=25000`, { signal });
      if (res.status === 204) continue;                            // nothing new within the timeout: ask again
      const r = await res.json(); seen(i, r.items); cursor = r.cursor;
    } catch { if (!signal.aborted) errors++; }
  }
}
async function sseClient(i, signal) {
  try {
    const res = await fetch(`${BASE}/stream`, { signal });
    const dec = new TextDecoder(); let buf = '';
    for await (const chunk of res.body) {
      buf += dec.decode(chunk, { stream: true });
      let k;
      while ((k = buf.indexOf('\n\n')) >= 0) {
        const frame = buf.slice(0, k); buf = buf.slice(k + 2);
        const data = frame.split('\n').find((l) => l.startsWith('data: '));
        if (data) seen(i, [JSON.parse(data.slice(6))]);
      }
    }
  } catch { if (!signal.aborted) errors++; }
}

const before = await stats();
const ac = new AbortController();
const clients = Array.from({ length: CLIENTS }, (_, i) => (mode === 'short' ? shortPoller(i) : mode === 'long' ? longPoller(i, ac.signal) : sseClient(i, ac.signal)));
await sleep(1500);                                                 // let every client connect
const idle = await stats();
let published = 0;
const publisher = (async () => {
  while (Date.now() < stopAt - 1500) {
    await fetch(`${BASE}/publish`, { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ productId: 1 + (published % 50), onHand: published }) });
    published++;
    await sleep(1000 / RATE);
  }
})();
await publisher;
await sleep(Math.max(0, stopAt - Date.now()));
const after = await stats();
ac.abort();
await Promise.race([Promise.all(clients), sleep(2000)]);
srv.kill();
delays.sort((a, b) => a - b);
const q = (p) => delays[Math.min(delays.length - 1, Math.floor(delays.length * p))];
const reqs = mode === 'short' ? after.shortPolls - before.shortPolls : mode === 'long' ? after.longPolls - before.longPolls : CLIENTS;
console.log(JSON.stringify({
  mode, clients: CLIENTS, seconds: SECONDS, published, deliveredPerClient: Math.round(received.reduce((a, b) => a + b, 0) / CLIENTS * 10) / 10,
  delayMs: { p50: q(0.5), p99: q(0.99), max: delays.at(-1) }, requests: reqs, requestsPerEvent: Math.round((reqs / Math.max(1, published * CLIENTS)) * 100) / 100,
  serverKBOut: Math.round((after.bytesOut - before.bytesOut) / 1024), rssIdleMB: idle.rssMB, rssStartMB: before.rssMB, openConnections: idle.connections, errors,
}));
process.exit(0);
```

```bash
node exp.mjs short 100 30 0.5 && node exp.mjs long 100 30 0.5 && node exp.mjs sse 100 30 0.5   # Experiment 1
node exp.mjs long 100 20 20 && node exp.mjs sse 100 20 20                                        # Experiment 2
node exp.mjs sse 2000 15 0.5                                                                     # Experiment 3
```

Expected output, one line per run (my Experiment 1):

```text
{"mode":"short","clients":100,"seconds":30,"published":14,"deliveredPerClient":14,"delayMs":{"p50":466,"p99":1013,"max":1014},"requests":2943,"requestsPerEvent":2.1,"serverKBOut":820,...}
{"mode":"long","clients":100,"seconds":30,"published":13,"deliveredPerClient":13,"delayMs":{"p50":55,"p99":136,"max":160},"requests":1400,"requestsPerEvent":1.08,"serverKBOut":399,...}
{"mode":"sse","clients":100,"seconds":30,"published":14,"deliveredPerClient":14,"delayMs":{"p50":10,"p99":26,"max":28},"requests":100,"requestsPerEvent":0.07,"serverKBOut":147,...}
```

The long-polling client shares one `AbortController` across all its requests; with 2,000 clients Node printed `MaxListenersExceededWarning: Possible EventTarget memory leak detected. 1501 abort listeners added to [AbortSignal]` from the **client** process. It is the test harness's shortcut, not a server problem, and the same warning in a server is a real leak: one signal per request, or remove the listener when the request ends.

## Build (20 min)

**Goal:** Stockroom has a long-poll change feed over its stock movements that never loses a change silently, works with two instances, and a written decision for the live-update transport.

**Steps**

1. **The feed query.** In the inventory module, `listChangesSince(cursor, limit)` returns movements with `id > cursor` ordered by `id`, joined with the product's current `on_hand`: `{ id, productId, delta, reason, onHand, createdAt }`, at most `limit` (100). If `cursor` is older than the retention you promise (keep it simple: movements older than 24 hours are not served by the feed), answer `{ items: [], cursor: <latest id>, reset: true }`.
2. **`GET /v1/stock/changes?since=<id>&timeoutMs=<ms>`** (any authenticated user; Zod: `since` a non-negative integer, `timeoutMs` 0–25,000, default 20,000). If there are changes now, answer at once. Otherwise wait until there are, or until the timeout (then `204`). Response: `{ items, cursor, reset }`.
3. **Waking waiters across instances.** An in-process emitter only wakes waiters on the instance that wrote the movement. Do both: emit locally after the movement transaction commits (fast path), **and** recheck the database every second while a request waits (correct with any number of instances). Day 108 replaces the recheck with Redis pub/sub.
4. **Cleanup and limits.** Remove the listener and the timer on `res.on('close')`. Cap waiting requests per instance (`LONGPOLL_MAX_WAITERS`, default 1,000) with `503` + `Retry-After` beyond it (reuse the Day 104 shedder's response). Exclude the route from the request deadline of Day 104 (it waits on purpose) but give it its own budget of `timeoutMs + 5 s`.
5. **Shutdown.** On `SIGTERM`, answer every waiting long poll with `204` before `server.close()` (they reconnect to another instance).
6. **Decision table.** `docs/adr/002-live-stock-updates.md`, a short ADR in the format of `docs/adr/001-postgres-for-stockroom.md` (Day 48; Day 131 goes deeper): the options (short poll, long poll, SSE, WebSocket), the criteria (delay, direction, proxies, resume, auth, cost per client, fan-out), the decision (SSE for live updates, long poll as fallback) and the consequences.

**Acceptance criteria**

```bash
LAST=$(curl -s "localhost:3000/v1/stock/changes?since=0&timeoutMs=0" -H "Authorization: Bearer $TOKEN" | jq .cursor)
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' "localhost:3000/v1/stock/changes?since=$LAST&timeoutMs=2000" -H "Authorization: Bearer $TOKEN"   # 204 ~2.0
( sleep 1; curl -s -X POST localhost:3000/v1/products/1/movements -H "Authorization: Bearer $MGR" -H 'Content-Type: application/json' -d '{"delta":3,"reason":"receipt"}' >/dev/null ) &
curl -s -w '\n%{time_total}\n' "localhost:3000/v1/stock/changes?since=$LAST&timeoutMs=20000" -H "Authorization: Bearer $TOKEN"   # the movement within ~1 s, not after 20 s
curl -s "localhost:3000/v1/stock/changes?since=1&timeoutMs=0" -H "Authorization: Bearer $TOKEN" | jq .reset     # true if movement 1 is older than the retention, else false
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/v1/stock/changes?since=-1" -H "Authorization: Bearer $TOKEN"   # 400
test -f docs/adr/002-live-stock-updates.md && echo ok
```

With two instances (Day 99), a movement written through instance A must wake a long poll held by instance B within about one second (the recheck); test it with the two `curl` commands pointed at the two instances' ports.

<details>
<summary>Solution notes</summary>

```ts
// src/modules/inventory/stock-changes.controller.ts (sketch; names follow your Day 32 layers)
import type { Request, Response } from 'express';
import { EventEmitter } from 'node:events';
import { z } from 'zod';
import { inventoryService } from './inventory.service.js';

export const stockEvents = new EventEmitter();      // the service emits 'movement' AFTER its transaction commits
stockEvents.setMaxListeners(0);
const query = z.object({ since: z.coerce.number().int().min(0), timeoutMs: z.coerce.number().int().min(0).max(25_000).default(20_000) }).strict();
let waiting = 0;

export async function getStockChanges(req: Request, res: Response): Promise<void> {
  const { since, timeoutMs } = query.parse(req.query);               // read req.query once (Day 103)
  const first = await inventoryService.listChangesSince(since, 100);
  if (first.items.length || first.reset || timeoutMs === 0) { res.json(first); return; }
  if (waiting >= Number(process.env.LONGPOLL_MAX_WAITERS ?? 1000)) {
    res.set('Retry-After', '2').status(503).json({ error: { code: 'OVERLOADED', message: 'Too many waiting requests', details: null } });
    return;
  }
  waiting++;
  let done = false;
  const finish = (body: unknown | null) => {
    if (done) return;
    done = true; waiting--;
    clearTimeout(timer); clearInterval(recheck); stockEvents.off('movement', check);
    if (res.writableEnded || res.destroyed) return;
    if (body === null) res.status(204).end(); else res.json(body);
  };
  const check = async () => {
    try {
      const r = await inventoryService.listChangesSince(since, 100);
      if (r.items.length || r.reset) finish(r);
    } catch {
      // a failed recheck is tried again on the next tick; the timeout still ends the request with 204
    }
  };
  const timer = setTimeout(() => finish(null), timeoutMs);
  const recheck = setInterval(check, 1000);           // other instances' writes
  stockEvents.on('movement', check);                  // this instance's writes, immediately
  res.on('close', () => finish(null));
}
```

- **Where to emit.** After `await prisma.$transaction(...)` resolves, never inside it: a waiter woken before the commit reads the database and finds nothing (or worse, a reader at READ COMMITTED sees nothing and returns, while the cursor logic assumes it will).
- **The sequence gap.** Movements are inserted by concurrent transactions, so ids can become visible out of order (see Concept). For the lab, deliver only movements older than one second (`created_at < now() - interval '1 second'`), which is longer than your place-order transaction normally takes; write the limitation into the ADR. The outbox on Day 123 removes the problem with a single relay.
- **Per-request middleware.** Each long poll runs the whole Express stack (auth, logging) on every reconnect; with Experiment 2's numbers in mind, set the client's expectation: this endpoint is for low-rate feeds and fallbacks.
- **The shed limit and the deadline.** If the Day 104 deadline is global, mount the route before it or give it an exception; a long poll that is answered `503 REQUEST_TIMEOUT` after 3 s defeats its purpose.
- **ADR content** (a few lines each): *Context* (stock levels must reach dashboards within a second, mostly server -> client, through nginx, resume after deploys). *Options* with the table above. *Decision* SSE for browsers and services, long poll as a fallback, no WebSocket until a two-way feature exists. *Consequences*: fan-out through Redis (Day 108), a heartbeat under nginx's `proxy_read_timeout`, compression off for `text/event-stream`, connection-based capacity planning (about 14 KB per idle connection measured today), shutdown must end streams.

</details>

## Pitfalls

- **Short polling at one-second intervals "to be real-time"**: thousands of empty requests per minute and still up to a second of delay.
- **A long-poll timeout longer than a proxy's idle timeout**: the proxy answers `504` and the client retries in a loop.
- **Long polling a busy feed**: one full request per change per client; batch or switch to SSE.
- **A cursor that silently skips**: a buffer that dropped changes, ids that commit out of order, or a client that applies a partial list without a reset signal.
- **Not removing listeners and timers when the client disconnects**: a leak per disconnected client (and a `MaxListenersExceededWarning` that someone silences instead of fixing).
- **SSE behind `compression` or a buffering proxy**: events arrive in bursts or only when the buffer fills.
- **No heartbeat**: idle streams are cut by proxies after their idle timeout.
- **Ignoring backpressure on SSE writes**: one slow client grows the process's memory without bound.
- **Fan-out only in process**: works with one instance, silently fails with two.
- **No plan for shutdown and reconnect storms**: deploys drop every client at once and they all come back at the same second.
- **Choosing WebSockets for a one-way feed**: you lose HTTP semantics, automatic reconnection and resume, and gain nothing.

## Interview corner

**1. [J] What is the difference between short polling, long polling, SSE and WebSockets?**
Short polling asks every N seconds and gets mostly empty answers; long polling asks and the server holds the request until there is news or a timeout; SSE is one HTTP response that stays open and carries events from server to client; WebSockets upgrade an HTTP connection into a two-way message protocol. In my test with 100 clients and rare events, the delays were about 470, 55 and 10 ms for the first three, with 2,943, 1,400 and 100 requests.
*Follow-up: which ones are still HTTP?* The first three; a WebSocket is HTTP only for the upgrade handshake.

**2. [J] How does an SSE client resume after a disconnect?**
Each event carries an `id:`; the browser's `EventSource` reconnects automatically and sends the last id it received in the `Last-Event-ID` header; the server replays events after that id from a buffer or a log. The server can set the reconnect delay with `retry:`.
*Follow-up: and if the buffer no longer has those events?* Tell the client explicitly (a `reset` event) so it reloads the full state; sending only what is left would corrupt its view silently.

**3. [M] When is long polling worse than short polling?**
When events are frequent: every event wakes every waiting client, so each client makes one full request per event, plus the reconnect herd after each one. With a change every 50 ms my long-poll run made 11,100 requests for 110 changes and slowed the machine, while short polling batched changes into one response per second. Long polling suits rare events; batch on the server or switch to SSE for busy feeds.
*Follow-up: how would you batch?* After the first change arrives, wait a short window (50–100 ms) before answering so the response carries everything in that window.

**4. [M] What has to be configured on the server and the proxy for SSE to work in production?**
`Content-Type: text/event-stream`, `Cache-Control: no-cache`, headers flushed immediately, a heartbeat comment more often than the shortest idle timeout on the path, proxy buffering off (`X-Accel-Buffering: no` for nginx), compression excluded for the stream, backpressure handling for slow clients, listener cleanup on close, fan-out across instances, HTTP/2 at the edge for browsers with many tabs, and ending streams on shutdown.
*Follow-up: why does compression break it?* The compressor buffers output until its buffer fills or it is flushed, so events arrive late and in bursts.

**5. [M] How do you authenticate an SSE or WebSocket connection, and what about token expiry?**
At connection time: a cookie (same-origin, with CSRF considerations for the upgrade or the GET) or a bearer token; browsers' `EventSource` cannot set custom headers, so either cookies or a short-lived ticket obtained from an authenticated endpoint and passed in the URL (never a long-lived token in a URL, it ends up in logs). The connection outlives the token: re-check periodically and close the stream when the token or the user's permissions expire, so the client reconnects with a fresh one.
*Follow-up: does authorization stop at connect?* No; filter each event by what this user may see (a customer sees only their own orders' events).

**6. [S] Design live stock updates for 200,000 concurrent dashboard users across 20 instances.**
SSE over HTTP/2 at the edge; each instance holds about 10,000 connections (about 14 KB each when idle, so roughly 150 MB of connection memory, plus per-client buffers), with a per-instance connection limit and shedding. Changes come from the database through an outbox or change stream into Redis pub/sub (or a broker) and every instance fans out to its local subscribers, filtering per subscription. Events carry ids; each instance keeps a short replay buffer (or reads a stream such as a Redis Stream) for `Last-Event-ID`, with a reset event beyond it. Heartbeats under the proxy's idle timeout, compression off, backpressure with a per-client buffer cap that disconnects slow clients, jittered reconnects and a staggered drain on deploys. Monitor open connections, fan-out latency, dropped slow clients and reconnect rate.
*Follow-up: what breaks first?* Reconnect storms on deploys and the fan-out of a hot product to every client; spread deploys, coalesce updates per product per second.

**7. [S] Your change feed uses a database sequence as the cursor. A customer reports a missing update that is in the database. How?**
Ids from a sequence are assigned when the row is inserted, but rows become visible when their transaction commits, and those orders differ: a transaction holding id 100 commits after one holding id 101, a reader that saw 101 moves its cursor past 100, and 100 is never delivered. Fixes: read only rows older than the longest expected transaction, re-read a window behind the cursor and de-duplicate, or produce the feed from a single writer that assigns positions in commit order (an outbox relay or a logical replication stream).
*Follow-up: how would you detect it?* A periodic reconciliation that compares what the feed delivered with the table, and an alert on gaps.

## In a real codebase

This repository has no push channel: its consumers are dashboards that read analytics through the gateway with ordinary requests, and the data changes on a schedule (the Temporal sync pipelines, CLAUDE.md §6), not continuously. That makes **polling with cheap validation** the right fit, which is why Day 102's suggestion (the data version as an `ETag`) matters more here than SSE would: the version in [src/modules/analytics-core/analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) changes only when a sync step completes, so a dashboard polling every minute would get `304`s almost all the time. The one place where a push would help is the admin view of a running sync (`/api/admin/sync/*`, which triggers and lists pipeline runs): its progress is a server -> client feed of a few events per minute, a natural SSE stream with the `SyncRun` id and step as the event id. That is a design observation from reading, not something the service does. I read these files and did not run the service.

## Further reading

- HTML Living Standard, Server-sent events (the `text/event-stream` format, `Last-Event-ID`, `retry`): https://html.spec.whatwg.org/multipage/server-sent-events.html
- RFC 6455, The WebSocket Protocol: https://www.rfc-editor.org/rfc/rfc6455
- Node.js documentation, `http.Server` timeouts (`requestTimeout`, `headersTimeout`, `keepAliveTimeout`): https://nodejs.org/api/http.html#class-httpserver

Next: [Day 107: WebSockets on an Express server](day-107-websockets.md)
