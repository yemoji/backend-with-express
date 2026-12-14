# Day 108: Server-Sent Events in Express

**Day 108 · Phase 5: Performance and scale · Week 16 · Level: Senior**

## Goal

By the end of today you can:

- build an SSE endpoint in Express that resumes correctly from `Last-Event-ID` while changes keep arriving (subscribe first, replay, de-duplicate), and explain the race that loses events otherwise;
- protect the process from its streams: per-client send limits, the real cost of fanning one event out to thousands of streams, heartbeats, and a shutdown that does not hang;
- connect the endpoint to several instances through Redis pub/sub with the database as the source of truth for resume.

## Recall (10 min)

1. (Day 107) Why did `ws.close(1013)` fail to remove a client that had stopped reading, and what removed it?
2. (Day 102) A shared cache's entry expires and 50 clients ask for it in the same second. What happens to the origin, and what are two fixes?
3. (Day 79) A request handler running inside an `AsyncLocalStorage` context creates a `setInterval`. Does the interval's callback see the request's context?

<details>
<summary>Answers</summary>

1. A close frame is queued behind the data already waiting in the send buffer; a peer that does not read never receives it, so the close handshake never completes and the socket stays. `terminate()` destroys the socket immediately.
2. Without collapsing, all 50 go to the origin at once (a stampede). Request collapsing lets one fetch while the others wait; `stale-while-revalidate` answers them from the stale copy while one request refreshes it. A reconnect storm after a deploy is the same shape for streams: everyone comes back at once and asks for "everything since my id".
3. Yes: timers created inside the context keep it (Day 79 measured propagation through timers, `setImmediate`, `nextTick` and promises). That is useful for logging a stream's heartbeats with its request id, and a reason to keep the stored context small: it lives as long as the stream.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0; the browser-side behaviour (`retry`, `Last-Event-ID`, `204`) with **Node's own `EventSource`**, available in Node 22 behind `--experimental-eventsource`. Server and clients on the same machine. No Redis server was available: the multi-instance part reuses Day 107's stand-in reasoning and the ioredis code is not run here.

Day 106 compared SSE with the alternatives; today is about running it in production in Express.

### The endpoint, piece by piece

```text
GET /v1/stream/stock                       Authorization: Bearer ...   (or a cookie; EventSource cannot set headers)
Last-Event-ID: 3                           sent by the client on reconnect

HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache, no-transform      <- no caching, and no proxy may re-encode (compress) the stream
X-Accel-Buffering: no                      <- nginx: do not buffer this response

retry: 1000                                <- reconnect delay for this client, ms

id: 4
event: stock
data: {"id":4,"productId":1,"onHand":3}

: keep-alive                               <- every 15 s
```

In Express:

- **Headers first, then `res.flushHeaders()`**, so the client sees the `200` immediately rather than with the first event.
- **Never `res.json` or `res.send`**: they end the response. Use `res.write` for every frame.
- **Exclude the route from `compression`** (Day 97: it buffers `text/event-stream` by default), from response-time or body-logging middleware that waits for `finish`, and from the request deadline of Day 104 (the stream is long on purpose).
- **Authenticate like any GET** (middleware runs once, at the start), and remember that the token can expire while the stream lives: end the stream at the token's expiry and let the client reconnect with a fresh one.
- **Clean up on `res.on('close')`**: heartbeat timer, subscription, counters. It fires for a normal end and for a client that went away.

### What `EventSource` does, measured

A Node `EventSource` connected, received three events, then the server ended every stream; two more changes were published while the client was disconnected:

```text
received ids 1,2,3,4,5; reconnected after 1021 ms; Last-Event-ID headers the server saw: ["3"]
after the server answered 204: readyState 2 (2 = CLOSED); streams opened in total 2
```

- It reconnected on its own after the `retry: 1000` the server had sent (1,021 ms), and sent `Last-Event-ID: 3`, the last `id:` it had received. The server replayed 4 and 5, so the client missed nothing.
- When the server answered the reconnect with **`204 No Content`**, the client moved to `CLOSED` and stopped retrying (no third stream opened in the next three seconds). `204` is how a server tells an `EventSource` "stop", for example for a user whose access was revoked. A `5xx` or a network error makes it retry; a non-`200` status or a wrong `Content-Type` makes it fail without retrying (`> Verify:` the exact error rules in the HTML standard for the clients you support).

### The resume race

Resuming means two things happen for one client: the **replay** of changes after its `Last-Event-ID`, read from the database, and the **subscription** to live changes. The replay is asynchronous (a query), and changes keep being published while it runs:

```text
naive:  [ query: id > 3 ... result ]  [ subscribe ]
                     ^ change 6 committed here: not in the query result (it started earlier), not live yet -> LOST

safe:   [ subscribe, buffer live ] [ query: id > 3 ... result ] [ send result ] [ flush buffer, skip ids <= last sent ]
```

Measured with a change published every 5 ms and a client forced to reconnect 20 times, the replay query taking 50 ms:

```text
REPLAY=naive: received 415 events up to id 428; missing 13; duplicates 0; out of order 0
REPLAY=safe:  received 428 events up to id 428; missing 0;  duplicates 0; out of order 0
```

The naive order lost 13 changes, silently: the client's next `Last-Event-ID` was already past them, so no later reconnect could recover them. The safe order subscribes first, buffers live changes while the query runs, sends the query result, then flushes the buffer, skipping any id it has already sent (the overlap between the query and the buffer is normal). The rule generalises to any "catch up, then follow" consumer: **start following before you catch up, and de-duplicate by position**.

My first version of this experiment showed **no** loss for the naive order: the simulated database applied its filter *after* its delay, so it saw changes committed during the "query". A real query sees what was committed when it started. A test double that is too kind hides exactly the bug the test was written to catch.

### Backpressure per client

`res.write` returns `false` when the response's buffer is over its high-water mark, and `res.writableLength` says how many bytes are waiting. A client that stops reading (a stuck tab, a client behind a congested link) while 400 changes of 4 KB are published:

```text
no limit         largest unsent queue 1,440 KB, the stream stays
limit 256 KiB    the stream was destroyed when its queue passed 257 KB
```

Disconnecting a slow client is safe with SSE because the client resumes from its `Last-Event-ID` when it is able to read again; that is the advantage of having ids and a replayable log. Without a limit, a few thousand slow clients are an out-of-memory crash.

### The cost of fan-out

One change must be written to every subscribed stream. Raw clients that read and discard everything, 20 changes each:

```text
streams   strategy                              JS loop per broadcast   max event-loop delay   RSS
1,000     one loop                                    6.8 ms                   117 ms           106 MB
4,000     one loop                                   46.0 ms                   414 ms           149 MB
4,000     batches of 500, setImmediate between       (522 ms wall)             165 ms           151 MB
```

The JavaScript loop is cheap (7–12 µs per stream), but the **event loop was blocked far longer** than the loop itself: each `res.write` to a socket ends in a system call and its completion, and those run in the same thread, after the loop. On this machine one broadcast to 4,000 streams cost about 0.4 s of event-loop time, so 4,000 subscribers and **two** changes per second would saturate a core. Yielding between batches of 500 cut the worst delay from 414 to 165 ms (other requests and heartbeats get a turn) but did not reduce the total work, and stretched one broadcast over half a second.

What actually reduces the cost:

- **Send less**: subscriptions per product, so a change goes only to the streams that asked for that product; and **coalesce**: if product 17 changes ten times in 200 ms, send its latest state once (a per-product "dirty" set flushed every 200 ms–1 s). For stock levels the latest value is what matters.
- **Fewer streams per instance**: plan capacity by connections and events per second, not requests per second; cap streams per instance and shed new ones with `503` + `Retry-After` (Day 104).
- **Measure on Linux** before planning: the per-write cost is the operating system's, and Windows is not your production platform.

### Several instances

Each instance holds its own streams, so a change committed through instance A must reach streams on B (Day 107's fan-out). For SSE the clean split is:

- **The database is the source of truth and the replay log**: `Last-Event-ID` is the movement id; any instance can replay from `stock_movements` after any id. Nothing about resume depends on which instance the client reconnects to, so no sticky sessions.
- **Redis pub/sub is only the wake-up signal**: after the movement transaction commits, publish `{ id, productId, onHand }` on a channel; every instance delivers it to its local streams. If an instance misses a message (pub/sub is fire-and-forget), its clients get the change on their next reconnect through the replay, or you add a periodic catch-up: every few seconds each instance reads `id > highest id it delivered` and sends what it missed.
- The **sequence-gap** caveat of Day 106 applies to the replay query: read rows older than a short safety lag, or produce events through the outbox (Day 123).

### Shutdown

`server.close()` stops accepting connections and waits for the open ones; since Node 19 it also closes **idle** keep-alive connections (Day 11, Day 80), but an SSE stream is never idle and never ends. With 100 open streams:

```text
server.close() only:                    still waiting after 3 s (3,011 ms)
end the streams, then server.close():   closed (13 ms)
```

On `SIGTERM`: stop accepting new streams (readiness fails, Day 80), write a `retry:` with a few seconds plus jitter so the fleet does not reconnect in the same instant, end every stream, then close the server. Clients reconnect to the remaining instances and resume from their ids.

### Limits that come from HTTP/1.1

Over HTTP/1.1 a browser opens only a handful of connections per origin, and each open `EventSource` holds one for as long as the page is open; a user with several tabs can block their own API calls. Serving the API over **HTTP/2** at the edge (one TCP connection, many streams) removes the problem; Node and Express can stay on HTTP/1.1 behind the proxy. One stream per tab is still one server-side stream per tab: some applications share one stream between tabs on the client side.

## Code (20 min)

Install: `npm i express` and `npm i -D typescript @types/node @types/express`. Type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`); run with `node sse.ts` (Node 22.18+) or `npx tsx sse.ts`.

```ts
// sse.ts: a production-shaped SSE endpoint on Express.
// - the change log lives in a "database" read asynchronously (REPLAY_MS of latency), as it would be in Stockroom
// - REPLAY=naive replays the missed changes and THEN subscribes; REPLAY=safe subscribes first, buffers, replays,
//   then flushes the buffer, skipping ids already sent
// - per-client backpressure: a client whose unsent data exceeds MAX_QUEUED_BYTES is disconnected
// - broadcast in batches of BATCH clients, yielding to the event loop between batches
// - /admin/drop closes every stream (clients reconnect with Last-Event-ID); /admin/gone makes new streams answer 204
import express from 'express';
import type { Response } from 'express';
import { setTimeout as sleep } from 'node:timers/promises';
import { monitorEventLoopDelay } from 'node:perf_hooks';

const loop = monitorEventLoopDelay({ resolution: 5 });
loop.enable();

interface Change { id: number; productId: number; onHand: number; note?: string }
const REPLAY = process.env.REPLAY ?? 'safe';
const REPLAY_MS = Number(process.env.REPLAY_MS ?? 50);
const MAX_QUEUED_BYTES = Number(process.env.MAX_QUEUED_BYTES ?? 256 * 1024);
const BATCH = Number(process.env.BATCH ?? 500);

const table: Change[] = [];                                       // the "stock_movements" table
async function changesAfter(id: number): Promise<Change[]> {      // SELECT ... WHERE id > $1 ORDER BY id
  const rows = table.filter((c) => c.id > id);                     // the query sees the rows committed when it starts
  await sleep(REPLAY_MS);                                          // ...and the result reaches us REPLAY_MS later
  return rows;
}

interface Stream { res: Response; lastSent: number; pending: Change[] | null }   // pending != null while replaying
const streams = new Set<Stream>();
const stats = { opened: 0, droppedSlow: 0, broadcasts: 0, maxBroadcastMs: 0, maxQueuedKB: 0, lastEventIdsSeen: [] as string[] };
let gone = false;

function frame(c: Change): string { return `id: ${c.id}\nevent: stock\ndata: ${JSON.stringify(c)}\n\n`; }

function sendTo(s: Stream, c: Change): void {
  if (c.id <= s.lastSent) return;                                  // already sent (replay and live overlap)
  if (s.res.writableLength > MAX_QUEUED_BYTES) {                   // the client is not reading: drop it, it will resume later
    stats.droppedSlow++;
    s.res.destroy();
    return;
  }
  s.res.write(frame(c));
  s.lastSent = c.id;
  stats.maxQueuedKB = Math.max(stats.maxQueuedKB, Math.round(s.res.writableLength / 1024));
}

async function broadcast(c: Change): Promise<void> {
  const t0 = performance.now();
  let n = 0;
  for (const s of streams) {
    if (s.pending) s.pending.push(c); else sendTo(s, c);
    if (++n % BATCH === 0) await new Promise((r) => setImmediate(r));   // let other work run between batches
  }
  stats.broadcasts++;
  stats.maxBroadcastMs = Math.max(stats.maxBroadcastMs, performance.now() - t0);
}

const app = express();
app.use(express.json());

app.get('/v1/stream/stock', async (req, res) => {
  if (gone) { res.status(204).end(); return; }                     // 204: tells EventSource to stop reconnecting
  res.set({ 'Content-Type': 'text/event-stream', 'Cache-Control': 'no-cache, no-transform', 'X-Accel-Buffering': 'no' });
  res.flushHeaders();
  res.write('retry: 1000\n\n');                                    // reconnect after 1 s (the client's default is a few seconds)
  stats.opened++;
  const header = req.get('last-event-id');
  if (header !== undefined && stats.lastEventIdsSeen.length < 20) stats.lastEventIdsSeen.push(header);
  const last = Number(header ?? NaN);
  const s: Stream = { res, lastSent: Number.isFinite(last) ? last : 0, pending: null };
  const heartbeat = setInterval(() => res.write(': keep-alive\n\n'), 15_000);
  res.on('close', () => { clearInterval(heartbeat); streams.delete(s); });

  if (!Number.isFinite(last)) { streams.add(s); return; }          // a new client: live events only
  if (REPLAY === 'naive') {
    for (const c of await changesAfter(last)) sendTo(s, c);        // anything published during this await is lost
    streams.add(s);
  } else {
    s.pending = [];
    streams.add(s);                                                // subscribe FIRST: live events are buffered
    const missed = await changesAfter(last);
    for (const c of missed) sendTo(s, c);
    const buffered = s.pending; s.pending = null;
    for (const c of buffered) sendTo(s, c);                        // ids already sent are skipped in sendTo
  }
});

let nextId = 1;
app.post('/publish', async (req, res) => {
  const c: Change = { id: nextId++, productId: Number(req.body.productId ?? 1), onHand: Number(req.body.onHand ?? 0), ...(req.body.note ? { note: String(req.body.note) } : {}) };
  table.push(c);                                                   // "commit"
  await broadcast(c);                                              // then notify
  res.status(201).json(c);
});
app.post('/admin/drop', (_req, res) => { const n = streams.size; for (const s of [...streams]) s.res.end(); res.json({ closed: n }); });
app.post('/admin/gone', (_req, res) => { gone = true; for (const s of [...streams]) s.res.end(); res.json({ gone }); });
app.get('/stats', (req, res) => {
  res.json({ ...stats, streams: streams.size, maxLoopDelayMs: Math.round(loop.max / 1e6), rssMB: Math.round(process.memoryUsage().rss / 1048576) });
  if (req.query.reset) loop.reset();
});

const server = app.listen(Number(process.env.PORT ?? 3600), (err) => { if (err) throw err; console.log(`ready replay=${REPLAY}`); });

// graceful shutdown: end the streams ourselves, or server.close() waits for them forever
process.on('message', async (m) => {
  if (m !== 'shutdown') return;
  const t0 = performance.now();
  if (process.env.END_STREAMS === '1') for (const s of [...streams]) { s.res.write('retry: 3000\n\n'); s.res.end(); }
  const closed = new Promise<string>((r) => server.close(() => r('closed')));
  const result = await Promise.race([closed, sleep(3000).then(() => 'still waiting after 3 s')]);
  process.send?.({ result, ms: Math.round(performance.now() - t0) });
  process.exit(0);
});
```

The shutdown is driven over IPC (`process.on('message')`) because on Windows a `SIGTERM` sent to a Node process does not reach its handlers (Day 80); in Stockroom the same code runs from your `SIGTERM` handler.

### Watching it with Node's `EventSource`

```js
// watch.mjs: node --experimental-eventsource watch.mjs   (Node 22; a stable global in later versions, > Verify:)
const es = new EventSource('http://127.0.0.1:3600/v1/stream/stock');
es.onopen = () => console.log('open');
es.addEventListener('stock', (e) => console.log('stock', e.lastEventId, e.data));
es.onerror = () => console.log('error; readyState', es.readyState);   // 0 = reconnecting, 2 = closed for good
setInterval(() => {}, 60_000);   // keep the process alive: the reconnect wait alone did not (Node 22.20)
```

Without the last line my watcher printed `error; readyState 0` after the drop and then the process **exited**: while it waits to reconnect, Node's `EventSource` holds nothing that keeps the event loop alive, so a script with no other work ends. In a server process (which always has a listening socket) you will not notice; in a small CLI consumer you will. With it, the run printed (times from start):

```text
28 ms open
808 ms stock 1 {"id":1,"productId":1,"onHand":5}
1127 ms error; readyState 0          <- /admin/drop
2133 ms open                          <- reconnected after retry: 1000, with Last-Event-ID: 1
3642 ms stock 2 {"id":2,"productId":1,"onHand":5}
4160 ms error; readyState 0          <- /admin/gone ended the stream
5176 ms error; readyState 2          <- the reconnect got 204: closed for good
```

```bash
node sse.ts &
node --experimental-eventsource watch.mjs &
curl -s -X POST localhost:3600/publish -H 'Content-Type: application/json' -d '{"productId":1,"onHand":5}'   # watch.mjs: stock 1 {...}
curl -s -X POST localhost:3600/admin/drop        # watch.mjs: error; readyState 0, then open again ~1 s later
curl -s -X POST localhost:3600/admin/gone        # watch.mjs: error; readyState 0, then error; readyState 2 and no more reconnects
curl -N -H 'Last-Event-ID: 0' localhost:3600/v1/stream/stock   # (before /admin/gone) replays every change, then waits
```

### The experiment driver

```js
// exp.mjs (part): the resume race. node --experimental-eventsource exp.mjs
import { spawn } from 'node:child_process';
import { setTimeout as sleep } from 'node:timers/promises';
const BASE = 'http://127.0.0.1:3600';
const post = (path, body = {}) => fetch(BASE + path, { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify(body) }).then((r) => r.json());

for (const mode of ['naive', 'safe']) {
  const srv = spawn(process.execPath, ['sse.ts'], { env: { ...process.env, REPLAY: mode, REPLAY_MS: '50' }, stdio: ['ignore', 'pipe', 'inherit'] });
  await new Promise((r) => srv.stdout.on('data', (d) => String(d).includes('ready') && r()));
  const es = new EventSource(`${BASE}/v1/stream/stock`);
  const ids = [];
  es.addEventListener('stock', (e) => ids.push(Number(e.lastEventId)));
  await new Promise((r) => (es.onopen = r));
  let publishing = true;
  const pub = (async () => { while (publishing) { await post('/publish'); await sleep(5); } })();
  for (let i = 0; i < 20; i++) { await sleep(250); await post('/admin/drop'); }      // force 20 reconnects
  await sleep(1500); publishing = false; await pub; await sleep(1500);
  es.close();
  const max = Math.max(...ids); const set = new Set(ids);
  let missing = 0; for (let i = 1; i <= max; i++) if (!set.has(i)) missing++;
  console.log(`REPLAY=${mode}: received ${ids.length} events up to id ${max}; missing ${missing}; duplicates ${ids.length - set.size}`);
  srv.kill(); await sleep(300);
}
process.exit(0);
```

Expected (your counts will differ; `missing` must be 0 for `safe` and is usually above 0 for `naive`):

```text
REPLAY=naive: received 415 events up to id 428; missing 13; duplicates 0
REPLAY=safe: received 428 events up to id 428; missing 0; duplicates 0
```

The other experiments of the Concept (slow reader, fan-out to 1,000/4,000 raw sockets, shutdown with 100 streams) use raw `net` sockets that send `GET /v1/stream/stock HTTP/1.1\r\nHost: x\r\n\r\n` and then either read and discard (`s.on('data', () => {})`) or stop reading after the headers (`s.once('data', () => s.pause())`).

## Build (20 min)

**Goal:** `GET /v1/stream/stock` delivers stock changes to authenticated clients on every instance, resumes from `Last-Event-ID` without losing changes, and cannot take the process down.

**Steps**

1. **The route** in `src/modules/events/stock-stream.ts`, mounted under `/v1/stream/stock` behind `requireAuth`, **before** `compression` (or excluded in its filter) and outside the Day 104 deadline. Query: `productIds` (csv, optional, at most 100; absent = all products the user may see). Headers as above, `flushHeaders()`, `retry: 2000`, a 15 s heartbeat comment.
2. **Resume from the database.** `Last-Event-ID` (header, or `?lastEventId=` for clients that cannot set it) is a movement id. Subscribe first, then `SELECT id, product_id, delta, created_at FROM stock_movements WHERE id > $1 AND created_at < now() - interval '1 second' ORDER BY id LIMIT 1000` joined with the product's `on_hand`, send, flush the buffer with de-duplication by id. If more than 1,000 changes were missed, send `event: reset` and continue live (the client reloads the list).
3. **Fan-out.** The Day 107 Redis bus on the channel `stock-changes` (the same message as the WebSocket path; one publish feeds both). Each instance delivers to its streams whose `productIds` match. Add a catch-up timer: every 5 s, read movements after the highest id this instance has delivered and send what is missing (it covers lost pub/sub messages).
4. **Coalescing.** Keep a per-product "latest change" map; flush it to the streams every 250 ms, so ten changes of one product in that window become one event (the newest id carries the newest `onHand`).
5. **Limits.** Per stream: destroy when `res.writableLength` exceeds 256 KiB. Per instance: `SSE_MAX_STREAMS` (default 5,000) and per user 5; beyond them `503` + `Retry-After`. Metrics: `sse_streams`, `sse_dropped_slow_total`, `sse_broadcast_seconds` (histogram, Day 81).
6. **Shutdown and revocation.** On `SIGTERM`: write `retry: <2000–5000 random>`, end every stream, then `server.close()`. End a stream when the access token that opened it expires (a timer set from the token's `exp`). A user whose role no longer allows the stream gets `204` on reconnect.

**Acceptance criteria**

```bash
curl -N -H "Authorization: Bearer $TOKEN" localhost:3000/v1/stream/stock &           # prints "retry: 2000" and ": keep-alive" every 15 s
curl -s -X POST localhost:3001/v1/products/1/movements -H "Authorization: Bearer $MGR" -H 'Content-Type: application/json' -d '{"delta":5,"reason":"receipt"}'
# the stream on :3000 prints  id: <n> / event: stock / data: {"id":<n>,"productId":1,"onHand":...}   (written through :3001)
curl -N --max-time 3 -H "Authorization: Bearer $TOKEN" -H "Last-Event-ID: $((n-1))" localhost:3001/v1/stream/stock   # replays id n first, from the other instance
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' --max-time 2 -H "Authorization: Bearer $TOKEN" -H 'Accept-Encoding: gzip' localhost:3000/v1/stream/stock   # 200 text/event-stream (and no Content-Encoding header)
curl -s localhost:9464/metrics | grep -E '^sse_(streams|dropped_slow_total)'
```

Plus an integration test: publish a change every 5 ms while a client reconnects 20 times with `Last-Event-ID`; assert no id is missing and none is duplicated (today's `exp.mjs` loop, against Stockroom's endpoint and a test database).

<details>
<summary>Solution notes</summary>

- **Ordering of the subscription and the replay** is the whole point of step 2: `streams.add(s)` with `s.pending = []` *before* `await repository.changesAfter(last)`. Everything delivered while `pending` is an array is buffered; after the replay, flush and set `pending = null`. `sendTo` skips ids `<= s.lastSent`, which removes the overlap.
- **Coalescing and ids.** When ten changes of product 17 collapse into one event, the event's `id` is the newest movement id. A client resuming from that id gets everything after it from the replay, which is correct because the replay sends current `on_hand` values too. Do not coalesce across products into one id that skips another product's change.
- **Per-user limit across instances**: a Redis counter per user (`INCR` on open with a TTL refreshed by the heartbeat, `DECR` on close); exact limits across instances are not worth much here, an approximate cap is fine.
- **Token expiry**: `setTimeout(() => res.end(), (exp * 1000) - Date.now())`, cleared on close. The client reconnects (with the cookie or a fresh ticket), and the server checks permissions again.
- **Testing the fan-out without Redis**: the bus is a dependency (`deps.bus`); integration tests use an in-memory bus shared by two app instances in one process, and the compose stack tests the real one.
- **Load test**: 2,000 streams with `node` raw sockets (as in today's E4) and 10 changes per second; record `sse_broadcast_seconds` p99 and the event-loop delay p99 (Day 93). With coalescing at 250 ms, the number of broadcasts per second is bounded by 4 × products changed, not by the number of movements.

</details>

## Pitfalls

- **Replay first, subscribe second**: every change committed during the replay query is lost, silently and permanently for that client.
- **A test double that reads data after its delay**: it hides the race above; make the fake behave like a snapshot.
- **`compression` or a buffering proxy in front of the stream**: events arrive late and in batches.
- **No per-client limit on unsent data**: slow clients turn into memory growth.
- **Assuming a broadcast costs what the loop costs**: the socket writes after the loop blocked the event loop several times longer in my measurement.
- **Broadcasting every change to every stream**: no subscriptions, no coalescing.
- **`server.close()` without ending the streams**: shutdown waits until the forced-exit timer.
- **Reconnecting the whole fleet at the same second** after a deploy: jitter the `retry:` you send before closing.
- **Treating `Last-Event-ID` as trusted**: it is client input; validate it as a non-negative integer and cap the replay.
- **Forgetting that authorization can change during a stream**: tokens expire, roles change; end the stream and let the client reconnect.
- **Using SSE for client -> server messages**: it is one-way; sends go through normal HTTP requests (which is often an advantage: they get your whole middleware stack).

## Interview corner

**1. [J] How do you implement SSE in Express?**
Set `Content-Type: text/event-stream`, `Cache-Control: no-cache`, flush the headers, then `res.write` frames of the form `id: …\nevent: …\ndata: …\n\n` for each event and a comment line as a heartbeat; never call `res.json`/`res.send`. On `res.on('close')` remove the subscription and the timer. Exclude the route from compression and from request deadlines.
*Follow-up: how does the client know which event it saw last?* The `id:` field; on reconnect the browser sends it as `Last-Event-ID`.

**2. [J] How does a server tell an `EventSource` to reconnect later, or to stop?**
`retry: <ms>` sets the reconnect delay (measured: the client came back after 1,021 ms with `retry: 1000`). Ending the response makes it reconnect after that delay; answering a reconnect with `204 No Content` makes it close for good (measured: `readyState` 2, no more attempts).
*Follow-up: why jitter the delay before a deploy?* So the clients of the closed instances do not reconnect in the same second.

**3. [M] What is the race in resuming from `Last-Event-ID`, and how do you avoid it?**
Replaying from the database is asynchronous; if you subscribe to live changes only after the replay, any change committed during the query is neither in the result nor delivered live, and the client's cursor moves past it. Subscribe first and buffer, replay, then flush the buffer skipping ids already sent. In my test the naive order lost 13 of 428 changes over 20 reconnects; the safe order lost none.
*Follow-up: is the database replay free of gaps?* Not with sequence ids under concurrent transactions (a lower id can commit later); read rows older than a short lag or use an outbox (Day 123).

**4. [M] How do you run SSE behind a load balancer with several instances?**
No sticky sessions needed if resume reads a shared log: the client's `Last-Event-ID` is a database id that any instance can replay from. Live changes reach every instance through a bus (Redis pub/sub), each delivering to its local streams. Pub/sub can drop messages, so a periodic catch-up from the database (or reconnect replay) closes the gap. The balancer and proxies need long idle timeouts, buffering off, and HTTP/2 to browsers.
*Follow-up: what does a deploy do?* Every stream on the old instances ends; clients reconnect to others with their ids; jittered `retry:` spreads the load.

**5. [M] One slow client: what can it do to your SSE server?**
Its unsent data accumulates in the response buffer (`res.writableLength`): in my test 1.4 MB for one client that stopped reading while 1.6 MB of changes were published. Thousands of them exhaust memory. Cap the per-stream queue and destroy the stream above it; the client resumes from its last id when it can read again.
*Follow-up: why not just skip messages for it?* You can, if the client can detect the gap (ids) and resync; destroying the stream forces exactly that resync.

**6. [S] 50,000 dashboard users watch stock levels; 200 products change about 20 times per second in total. Design the delivery.**
SSE over HTTP/2 at the edge, about 5,000 streams per instance across 10+ instances, sized by measured connection memory and fan-out cost (my measurement: one write per stream cost on the order of 100 µs of event-loop time on Windows; measure on the production OS). Subscriptions per product so a change goes only to its watchers, and coalescing per product every 250–500 ms so the broadcast rate is bounded by products, not movements. Changes come from the database (outbox or committed movements) to Redis pub/sub; each instance fans out locally with batches that yield to the loop, per-stream queue caps, heartbeats under the proxy idle timeout, and resume from the database by id with a reset beyond the retention window. Shedding of new streams when an instance is full, jittered reconnects, and metrics for streams, dropped slow clients, broadcast time and event-loop delay.
*Follow-up: what would make you switch to WebSockets?* A genuinely two-way feature with frequent client messages; for this feed, SSE plus ordinary HTTP for writes is simpler.

**7. [S] Your SSE service's p99 for ordinary API requests jumps whenever a popular product changes. Why, and what do you do?**
The broadcast to thousands of streams runs on the same event loop as the API: the loop and, even more, the socket writes after it block other requests (in my test, 4,000 streams blocked the loop for about 0.4 s per broadcast). Fix by sending less (subscriptions, coalescing), splitting fan-out into batches that yield (it cut the worst delay from 414 to 165 ms in my test), capping streams per instance, and if needed moving the streams to their own processes or service so API requests do not share their event loop.
*Follow-up: how would you confirm it?* Event-loop delay and the broadcast-duration histogram on the same dashboard as API p99, correlated with change events of popular products.

## In a real codebase

This service has no event stream, but it has the same "catch up, then follow" structure in its sync pipelines: each pipeline resumes from the database rather than from memory, with every step idempotent so that a stopped run continues where the data says it is (CLAUDE.md §6, "Sync layout": "every step is idempotent, so a pipeline resumes from the DB"), and the umbrella-fund history uses the latest stored `FundNav` date as its backfill marker. That is today's resume rule applied to a batch job: the position lives in durable storage, the resumer reads from the position, and duplicate work is harmless because writes are upserts. The difference from SSE is the race: a pipeline is the only writer of its tables, so there is no live stream to subscribe to while catching up. I read CLAUDE.md for this and did not run the service.

## Further reading

- HTML Living Standard, Server-sent events (`retry`, `Last-Event-ID`, reconnection and the `204` rule): https://html.spec.whatwg.org/multipage/server-sent-events.html
- Node.js documentation, `response.writableLength` and `response.flushHeaders()`: https://nodejs.org/api/http.html#class-httpserverresponse
- Node.js CLI options, `--experimental-eventsource`: https://nodejs.org/api/cli.html

Next: [Day 109: GraphQL essentials vs REST](day-109-graphql.md)
