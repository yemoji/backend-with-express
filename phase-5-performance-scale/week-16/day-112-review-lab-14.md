# Day 112: Review and Lab 14 (Week 16), Phase 5 close

**Day 112 · Phase 5: Performance and scale · Week 16 · Level: Senior**

Today you consolidate Days 106–111 and close **Phase 5**. Lab 14 finishes Stockroom's live stock updates: an SSE stream that delivers every change from every instance, resumes from `Last-Event-ID` without losing what happened during the reconnect, and is not broken by compression or idle proxies. A checker audits it from the outside. The day ends with the **senior mock interview** for Phase 5: performance, scaling, real time and service boundaries.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–45 | Lab 14: run the checker, fix what fails, the two-instance check |
| 45–75 | The mock interview (Phase 5), out loud, with a timer |
| 75–85 | Score yourself, write down the three weakest answers |
| 85–90 | Self-assessment |

## Goal

By the end of today you can:

- choose a real-time transport for a feature and defend it with numbers (delay, requests, bytes, memory per connection, fan-out cost), and name each one's failure modes;
- prove that a live feed is correct across instances and reconnects, not just "it works on my laptop": resume, the subscribe-before-replay rule, backpressure, heartbeats, shutdown;
- answer senior questions on performance and scale with a method (measure, find the saturated resource, fix the cheapest thing, protect the service) rather than a list of tools.

## Explain these out loud (60–90 seconds each)

1. Short polling, long polling, SSE and WebSockets: what each costs per client and per event, and when each is right (Day 106).
2. A WebSocket server next to Express: the handshake, authentication and Origin checks on the upgrade, heartbeats, send buffers, and fan-out across instances (Day 107).
3. An SSE endpoint you would run in production: headers, heartbeat, `retry`, `Last-Event-ID`, the resume race, per-client limits, fan-out cost, shutdown (Day 108).
4. GraphQL against REST: execution model, N+1 and DataLoader, cost control, errors and caching (Day 109).
5. gRPC: Protobuf contracts and field numbers, deadlines and cancellation, status codes, load balancing over HTTP/2 (Day 110).
6. Gateway, BFF and service-to-service authentication: who verifies what, and how an injected identity becomes trustworthy (Day 111).
7. A five-minute story: "live stock levels for 50,000 users", from the transport choice to the alert you would add.

## Quiz (15 questions)

**1. [J]** Why does short polling every second still have up to a second of delay, and what does it cost the server with 100 clients?

<details><summary>Answer</summary>

A change waits until the client's next poll: half the interval on average, the whole interval at worst (Day 106 measured p50 466 ms, p99 1,013 ms). With 100 clients it is about 100 requests per second through the whole middleware stack, nearly all returning "nothing new" (2,943 requests for 14 changes in 30 s).

</details>

**2. [J]** What does a WebSocket handshake look like, and why does Express middleware not run for it?

<details><summary>Answer</summary>

An HTTP/1.1 `GET` with `Upgrade: websocket`, `Connection: Upgrade`, `Sec-WebSocket-Key` and `Sec-WebSocket-Version: 13`, answered by `101 Switching Protocols` with `Sec-WebSocket-Accept`. Node emits it as an `'upgrade'` event on the HTTP server; it is not a request routed through the Express app, so authentication, logging and limits must be done in the upgrade handler.

</details>

**3. [J]** What do `id:`, `retry:` and a line starting with `:` mean in an SSE stream?

<details><summary>Answer</summary>

`id:` sets the event id the client will send back as `Last-Event-ID` when it reconnects; `retry:` sets the reconnect delay in milliseconds; a line starting with `:` is a comment, ignored by clients and used as a heartbeat to keep proxies from closing an idle stream.

</details>

**4. [M]** Why did long polling make 11,100 requests for 110 changes with a busy feed?

<details><summary>Answer</summary>

Every change wakes every waiting client; each gets one response and immediately sends a new request, so it is one full request per change per client, plus a reconnect herd after each change. Short polling batches changes into one response per interval; SSE writes each change into an open response. Batch on the server (wait 50–100 ms before answering) or switch to SSE for busy feeds.

</details>

**5. [M]** A WebSocket client stopped reading. What happens on the server, and why did `close(1013)` not remove it?

<details><summary>Answer</summary>

Every `send()` adds to the connection's buffer (`bufferedAmount`), which grew to 32 MB for one client on Day 107. A close frame is queued behind that buffer and a client that does not read never receives it, so the graceful close never completes. Check `bufferedAmount` and `terminate()` stuck clients above a limit.

</details>

**6. [M]** Why must an Origin check protect a WebSocket endpoint that authenticates with cookies?

<details><summary>Answer</summary>

CORS does not apply to WebSocket handshakes, and the browser sends the user's cookies with them, so any page the user visits could open an authenticated socket (cross-site WebSocket hijacking). The server must compare `Origin` with an allowlist before completing the upgrade (Day 107 measured `403` for a foreign origin).

</details>

**7. [M]** Describe the SSE resume race and its fix.

<details><summary>Answer</summary>

Resuming needs a replay of changes after `Last-Event-ID` (an asynchronous query) and a live subscription. If the stream subscribes after the replay, a change committed while the query ran is in neither and the client's cursor moves past it forever (13 of 428 lost in Day 108's test). Subscribe first and buffer, replay, then flush the buffer skipping ids already sent.

</details>

**8. [M]** Why did one broadcast to 4,000 SSE streams block the event loop for about 0.4 s when the loop itself took 46 ms?

<details><summary>Answer</summary>

The loop only queues writes; each write to a socket then costs a system call and a completion handled on the same thread after the loop. Reduce the work (subscriptions per product, coalescing per product per interval, fewer streams per instance) and yield between batches so other requests get a turn (it cut the worst delay to 165 ms but not the total).

</details>

**9. [M]** What is DataLoader's batch function contract, and why must loaders be per request?

<details><summary>Answer</summary>

Given N keys it returns N values in the same order (or an error per key), usually from one query. Its cache has no expiry or invalidation and ignores who is asking: shared across requests it serves stale data and can leak one user's data to another; per request it only de-duplicates within one execution.

</details>

**10. [M]** How do you stop a GraphQL client from sending a query that ties up the database?

<details><summary>Answer</summary>

Validation rules before execution (depth limit, cost analysis with list multipliers, query size), caps on every list argument, timeouts and rate limiting by cost; persisted queries (an allowlist) for first-party clients. Day 109's depth-10 query through a schema cycle cost 294 round trips without loaders and was rejected by a depth limit before any resolver ran.

</details>

**11. [M]** A gRPC call without a deadline hits a hung server. What happens, and what should both sides do?

<details><summary>Answer</summary>

The client waits as long as the server takes, indefinitely for a hung one (Day 110: a 3 s call waited 3 s). The client sets a deadline from its remaining budget; the server reads it (`call.getDeadline()`), stops work on `'cancelled'`, and passes the remaining time to its own downstream calls.

</details>

**12. [M]** Why does an L4 load balancer send all of a client's gRPC calls to one backend?

<details><summary>Answer</summary>

It balances TCP connections, and gRPC multiplexes every call over one long-lived HTTP/2 connection. Use L7 balancing (a proxy or mesh that understands HTTP/2) or client-side balancing over the backends' addresses, and a maximum connection age so new backends receive load.

</details>

**13. [S]** Your gateway injects `X-User-Info`. Describe two ways a non-admin could become admin, and the three defences.

<details><summary>Answer</summary>

The gateway forwards the client's own `X-User-Info` (it adds its header only when missing, or appends a second value), or the service is reachable without the gateway. Defences: the gateway strips every identity header and sets its own; services are reachable only through the gateway; services verify that the identity came from the gateway (a signature over the header bound to timestamp, method and path, a gateway-minted short JWT, or mTLS). Day 111 measured a forged admin header succeeding in both bypasses and failing with the signature.

</details>

**14. [S]** A dashboard page calls three services; one is optional and sometimes takes a second. Design the BFF call.

<details><summary>Answer</summary>

Parallel calls with `Promise.allSettled`, each with a timeout from the request budget; required parts fail the page (or that section) explicitly, the optional one gets a short timeout and the page renders without it, saying so in a `partial` list. Day 111: parallel took the p50 from 140 to 47 ms; a 200 ms timeout on the optional call took the p99 from 1,018 to 215 ms, with 19 of 200 pages missing the optional part. Add a circuit breaker and caching for the optional part.

</details>

**15. [S]** Stock updates must reach 50,000 dashboards within a second across 10 instances. Choose the transport and describe the delivery path and the three things you would monitor first.

<details><summary>Answer</summary>

SSE over HTTP/2 at the edge (one-way feed, resume by id, normal HTTP auth), about 5,000 streams per instance. Committed movements (or an outbox) are published on Redis pub/sub; every instance fans out to its local streams by product subscription, coalesced per product every 250–500 ms; resume reads the database after the client's id, subscribing first; per-stream buffer caps; heartbeats under the proxy idle timeout; compression off for the stream; jittered `retry:` before closing streams on deploys. Monitor: open streams per instance and reconnect rate, broadcast duration and event-loop delay, and slow clients dropped (plus end-to-end delay from commit to delivery if you can stamp it).

</details>

## Lab 14: live stock updates

Reference: [lab/checkpoints.md, W16](../../lab/checkpoints.md#w16--day-112-lab-14-live-stock-updates).

**State.**

- `GET /v1/stream/stock` (Day 108): authenticated, `text/event-stream`, `Cache-Control: no-cache, no-transform`, a heartbeat comment every 15 s, `retry:`, events `id: <movement id>` / `event: stock` / `data: {"id","productId","onHand"}`, resume from `Last-Event-ID` with subscribe-first replay from the database, per-stream buffer cap, per-instance and per-user limits, streams ended on `SIGTERM`.
- Changes reach every instance through Redis pub/sub (Day 107's bus), with a periodic catch-up from the database.
- The long-poll feed (Day 106) still answers as a fallback; the `ws` endpoint (Day 107), the GraphQL experiment (Day 109) and the gRPC experiment (Day 110) live in `experiments/`; the gateway (Day 111) is in front.
- `scripts/lab14-check.mjs` (below) passes against one instance and with `--other` against two.

**1. Run the checker** against one instance, then against two, through the ports that bypass the gateway (or through the gateway with tokens it accepts):

```bash
node scripts/lab14-check.mjs --url http://localhost:3000 --token "$TOKEN" --mgr "$MGR" --verbose
node scripts/lab14-check.mjs --url http://localhost:3000 --other http://localhost:3001 --token "$TOKEN" --mgr "$MGR" --verbose
```

**`scripts/lab14-check.mjs`**

```js
#!/usr/bin/env node
// scripts/lab14-check.mjs: Lab 14 checker (live stock updates over SSE).
//
//   node scripts/lab14-check.mjs --url http://localhost:3000 --token $TOKEN --mgr $MGR [--other http://localhost:3001]
//        [--product 1] [--heartbeat-wait 16000] [--verbose]
//
// Audits GET /v1/stream/stock from the outside: headers and compression, authentication, heartbeat, live delivery,
// delivery across two instances (--other), resume with Last-Event-ID, and resume while movements keep arriving.
// It creates stock movements (delta +1, reason "adjustment") on --product. Exit code 0 only when nothing failed.
import { setTimeout as sleep } from 'node:timers/promises';

const args = Object.fromEntries(process.argv.slice(2).reduce((acc, a, i, all) => (a.startsWith('--') ? [...acc, [a.slice(2), all[i + 1]?.startsWith('--') || all[i + 1] === undefined ? 'true' : all[i + 1]]] : acc), []));
const A = (args.url ?? 'http://localhost:3000').replace(/\/$/, '');
const B = args.other ? args.other.replace(/\/$/, '') : null;
const PRODUCT = Number(args.product ?? 1);
const HEARTBEAT_WAIT = Number(args['heartbeat-wait'] ?? 16000);
const auth = (t) => ({ authorization: `Bearer ${t}` });

let passed = 0, failed = 0, skipped = 0;
const ok = (n, d) => { passed++; console.log(`  PASS  ${n}${d && args.verbose ? `   [${d}]` : ''}`); };
const bad = (n, why) => { failed++; console.log(`  FAIL  ${n}\n        ${why}`); };
const skip = (n, why) => { skipped++; console.log(`  SKIP  ${n}: ${why}`); };
const check = (n, c, why, d) => (c ? ok(n, d) : bad(n, why));
const section = (t) => console.log(`\n${t}`);

// a small SSE client on fetch: collects frames, exposes waitFor(predicate, ms)
function openStream(base, { lastEventId, headers = {} } = {}) {
  const ac = new AbortController();
  const frames = [];
  const waiters = new Set();
  const st = { status: 0, headers: null, frames, comments: 0, ended: false };
  const notify = () => { for (const w of [...waiters]) if (w.pred()) { waiters.delete(w); w.resolve(true); } };
  st.ready = (async () => {
    try {
      const res = await fetch(`${base}/v1/stream/stock`, { headers: { accept: 'text/event-stream', ...auth(args.token), ...(lastEventId ? { 'last-event-id': String(lastEventId) } : {}), ...headers }, signal: ac.signal });
      st.status = res.status; st.headers = res.headers;
      if (res.status !== 200 || !res.body) return;
      (async () => {
        const dec = new TextDecoder(); let buf = '';
        try {
          for await (const chunk of res.body) {
            buf += dec.decode(chunk, { stream: true });
            let k;
            while ((k = buf.indexOf('\n\n')) >= 0) {
              const raw = buf.slice(0, k); buf = buf.slice(k + 2);
              const f = { id: null, event: 'message', data: null, comment: false };
              for (const line of raw.split('\n')) {
                if (line.startsWith(':')) f.comment = true;
                else if (line.startsWith('id:')) f.id = line.slice(3).trim();
                else if (line.startsWith('event:')) f.event = line.slice(6).trim();
                else if (line.startsWith('data:')) f.data = (f.data ?? '') + line.slice(5).trim();
              }
              if (f.comment && f.data === null) st.comments++;
              else if (f.data !== null) { try { f.json = JSON.parse(f.data); } catch { /* not JSON */ } frames.push(f); }
              notify();
            }
          }
        } catch { /* aborted */ }
        st.ended = true; notify();
      })();
    } catch { st.ended = true; }
  })();
  st.waitFor = (pred, ms) => (pred() ? Promise.resolve(true) : new Promise((resolve) => { const w = { pred, resolve }; waiters.add(w); setTimeout(() => { if (waiters.delete(w)) resolve(false); }, ms); }));
  st.close = () => ac.abort();
  return st;
}
const stockEvents = (st) => st.frames.filter((f) => f.event === 'stock' && f.json && f.json.productId === PRODUCT);
const move = (base) => fetch(`${base}/v1/products/${PRODUCT}/movements`, { method: 'POST', headers: { 'content-type': 'application/json', ...auth(args.mgr) }, body: JSON.stringify({ delta: 1, reason: 'adjustment' }) }).then(async (r) => ({ status: r.status, body: await r.json().catch(() => null) }));
const current = async () => (await (await fetch(`${A}/v1/products/${PRODUCT}`, { headers: auth(args.token) })).json()).onHand;

// 0 ----------------------------------------------------------------------------------------------------------------
section('0. Preflight');
if (!args.token || !args.mgr) { console.log('  FAIL  pass --token (any user) and --mgr (a manager) access tokens'); process.exit(1); }
const p0 = await fetch(`${A}/v1/products/${PRODUCT}`, { headers: auth(args.token) });
if (p0.status !== 200) { console.log(`  FAIL  GET /v1/products/${PRODUCT} answered ${p0.status}`); process.exit(1); }
ok(`product ${PRODUCT} is readable`);

// 1 ----------------------------------------------------------------------------------------------------------------
section('1. The stream answers like an event stream');
{
  const s = openStream(A, { headers: { 'accept-encoding': 'gzip, br' } });
  await s.ready;
  check('200 with Content-Type text/event-stream', s.status === 200 && /^text\/event-stream/.test(s.headers?.get('content-type') ?? ''), `status ${s.status}, content-type ${s.headers?.get('content-type')}`);
  check('Cache-Control contains no-cache', /no-cache/.test(s.headers?.get('cache-control') ?? ''), `cache-control: ${s.headers?.get('cache-control')}`);
  check('not compressed even when the client accepts gzip (compression buffers events)', !s.headers?.get('content-encoding'), `content-encoding: ${s.headers?.get('content-encoding')}`);
  s.close();
  const anon = await fetch(`${A}/v1/stream/stock`, { headers: { accept: 'text/event-stream' } });
  check('401 without a token', anon.status === 401, `got ${anon.status}`);
  try { await anon.body?.cancel(); } catch { /* ignore */ }
}

// 2 ----------------------------------------------------------------------------------------------------------------
section('2. Heartbeat');
if (!HEARTBEAT_WAIT) skip('a comment line arrives while nothing happens', '--heartbeat-wait 0');
else {
  const s = openStream(A); await s.ready;
  const got = await s.waitFor(() => s.comments > 0, HEARTBEAT_WAIT);
  check(`a comment line (": ...") arrives within ${HEARTBEAT_WAIT} ms of silence`, got, 'no heartbeat: proxies will cut idle streams');
  s.close();
}

// 3 ----------------------------------------------------------------------------------------------------------------
section('3. Live delivery');
{
  const s = openStream(A); await s.ready; await sleep(200);
  const t0 = performance.now();
  const m = await move(A);
  check('the movement is accepted (201)', m.status === 201, `got ${m.status} ${JSON.stringify(m.body)}`);
  const got = await s.waitFor(() => stockEvents(s).length > 0, 1000);
  const ev = stockEvents(s).at(-1);
  check('an event for the product arrives within 1 s', got, 'nothing arrived: is the stream subscribed to changes made by this instance?', `${Math.round(performance.now() - t0)} ms`);
  if (ev) {
    check('the event has id:, event: stock and data with productId and onHand', ev.id !== null && typeof ev.json.onHand === 'number', JSON.stringify(ev));
    check('onHand in the event equals the product after the movement', ev.json.onHand === (await current()), `event ${ev.json.onHand}, product ${await current()}`);
  }
  s.close();
}

// 4 ----------------------------------------------------------------------------------------------------------------
section('4. Across instances');
if (!B) skip('a movement made through the other instance reaches this stream', 'pass --other http://localhost:3001');
else {
  const s = openStream(A); await s.ready; await sleep(200);
  const before = stockEvents(s).length;
  const t0 = performance.now();
  await move(B);
  const got = await s.waitFor(() => stockEvents(s).length > before, 1500);
  check('a movement made through --other arrives on a stream held by --url within 1.5 s', got, 'it did not: the fan-out is in-process only (Redis pub/sub, Day 107/108)', `${Math.round(performance.now() - t0)} ms`);
  s.close();
}

// 5 ----------------------------------------------------------------------------------------------------------------
section('5. Resume with Last-Event-ID');
{
  const s = openStream(A); await s.ready; await sleep(200);
  await move(A);
  await s.waitFor(() => stockEvents(s).length > 0, 1000);
  const lastId = stockEvents(s).at(-1)?.id;
  s.close();
  if (!lastId) bad('resume', 'no event received to resume from (section 3 failed?)');
  else {
    for (let i = 0; i < 3; i++) await move(A);                         // made while the client is away
    const truth = await current();
    const r = openStream(A, { lastEventId: lastId }); await r.ready;
    const got = await r.waitFor(() => stockEvents(r).at(-1)?.json.onHand === truth, 2000);
    check('after reconnecting with Last-Event-ID the stream catches up to the current onHand', got, `last event onHand ${stockEvents(r).at(-1)?.json.onHand}, product ${truth}`);
    check('nothing at or before Last-Event-ID is sent again', !stockEvents(r).some((f) => BigInt(f.id) <= BigInt(lastId)), 'an old event was replayed');
    r.close();
  }
}

// 6 ----------------------------------------------------------------------------------------------------------------
section('6. Resume while movements keep arriving (10 reconnects, each with a movement made during the reconnect)');
{
  let lastId; let misses = 0; const ids = [];
  for (let i = 0; i < 10; i++) {
    const s = openStream(A, { lastEventId: lastId });
    await sleep(10);                                                    // the server is now replaying what we missed
    const m = await move(A);                                            // ...and this movement is committed meanwhile
    await s.ready;
    const target = m.body?.onHand;
    const got = await s.waitFor(() => stockEvents(s).some((f) => f.json.onHand === target), 1000);
    if (!got) misses++;
    for (const f of stockEvents(s)) ids.push(BigInt(f.id));
    lastId = stockEvents(s).at(-1)?.id ?? lastId;
    s.close();
  }
  const increasing = ids.every((v, k) => k === 0 || v > ids[k - 1]);
  console.log(`        ${ids.length} events over 10 reconnects; movements made during a reconnect and never delivered: ${misses}`);
  check('every movement made while the stream was reconnecting was delivered', misses === 0, `${misses} of 10 lost: the stream subscribes after replaying (subscribe first, buffer, replay, de-duplicate)`);
  check('event ids only increase across reconnects (no duplicates, no replays)', increasing, 'an id repeated or went backwards');
}

console.log(`\n${passed} passed, ${failed} failed, ${skipped} skipped`);
process.exit(failed ? 1 : 0);
```

**2. Fix what fails, one cause at a time.** The checker's messages name the usual causes. Section 6 is the one that finds the resume race; it needs the replay to take a few milliseconds, which a real database query does.

**3. Manual checks** (what the checker cannot do from outside):

- **Slow client**: a raw socket that requests the stream and stops reading (Day 108's E3) while you post 2,000 movements in a loop; `sse_dropped_slow_total` increases and RSS stays flat.
- **Shutdown**: with 100 streams open, `docker compose stop api` finishes in well under the grace period, and the clients reconnect to the other instance and resume.
- **Gateway**: through port 8080 with a customer token, `curl -N` the stream; through the api's port directly, the stream is refused (Day 111's network boundary).
- **Coalescing**: post 20 movements on one product within 200 ms; the stream shows at most a few events for that product and the last one carries the final `onHand`.

**4. Write `docs/perf/realtime.md`**: the transport decision (Day 106's table, your numbers), streams per instance you can afford (memory per connection and broadcast cost measured on your machine, Day 108's method), the fan-out path, the resume rules (retention window, reset event), and the alerts: open streams per instance above 80 % of the limit; reconnect rate spikes; broadcast duration p99 above 100 ms; event-loop delay p99 above 100 ms; slow clients dropped per minute.

Commit: `git add . && git commit -m "day-112: lab 14 complete"`.

<details>
<summary>Notes on the checker and common failures</summary>

- **Section 1, compression**: with the `compression` middleware in front of the route and only `Cache-Control: no-cache`, the stream was compressed (`Content-Encoding: br` for a client accepting `br`) and, because the compressor buffers, **no event arrived at all** within the checker's time limits (sections 3, 5 and 6 failed with it). Either exclude `text/event-stream` in the filter (Day 97) or send `no-transform`, which the middleware also respects; my first stand-in sent `no-cache, no-transform` in its "broken" mode and was therefore not compressed: the checker only found the problem after the header was made realistic.
- **Section 6, the race**: an earlier version of this section posted movements continuously and checked only the final `onHand`. Because each event carries the absolute `onHand`, a later event repaired the client's view and the naive implementation **passed** while losing 13 of 100 events. The current version makes one movement during each reconnect and requires that exact value to arrive; the naive order (replay, then subscribe) lost 9 of 10.
- **Coalescing and ids**: if you coalesce per product, the event id is the newest movement id for that product, so ids still increase; the checker only requires the value made during the reconnect to arrive.
- **Two instances**: section 4 passing while section 6 fails on `--other` usually means the replay reads only this instance's memory; resume must read the database.

</details>

> I ran the checker (Node 22.20 on Windows, Express 5.3.0, compression 1.8) against a stand-in for this slice of Stockroom: an Express app with the stream, the movement and product endpoints, static tokens, an in-memory movement log and a 30 ms replay delay, with two instances connected through the Day 107 TCP bus standing in for Redis. **Good version, two instances:** `15 passed, 0 failed, 0 skipped` (live delivery 25 ms, across instances 23 ms, 0 movements lost over 10 reconnects). **Naive version** (compression on without `no-transform`, no heartbeat, replay then subscribe): `6 passed, 5 failed, 1 skipped` (`Content-Encoding: br`, no heartbeat, no event delivered at all because of buffering, 10 of 10 lost). **Race only** (everything right except the replay order): `13 passed, 1 failed, 1 skipped` (9 of 10 lost). The two checker weaknesses described in the notes were found and fixed during this validation. **Not run:** a real Stockroom with PostgreSQL and Redis, the gateway path, the manual checks.

## Mock interview: senior, Phase 5 (about 30 minutes)

Rules: no notes, speak, 30–90 seconds per answer, the interviewer interrupts with the follow-up. Score each 0–2. **28 or more of 40 is a pass.** Cover the model answers while you speak.

1. [M] How do you load-test an API so the numbers mean something? What are coordinated omission and the knee?
2. [M] One route blocks the event loop. How do you detect it in production and what is the ladder of fixes?
3. [M] Read a CPU profile: self time vs total time, and what can mislead you in a flame graph?
4. [M] `heapUsed` is flat after GC but RSS grows. Where do you look?
5. [M] Streaming a 2 GB export to many clients: what can go wrong, and what does `pipeline` give you?
6. [S] You must go from one instance to ten. What breaks, in what order?
7. [S] Pool exhaustion with an idle database: three causes, and how you tell them apart.
8. [M] Token bucket, sliding window and GCRA: choose one for a public API and justify it; why Lua in Redis?
9. [S] Design the caching for a product page whose origin is the database, across browser, CDN, Redis and process; what is the worst-case staleness?
10. [M] Where does an Express request's CPU go, and when is moving to Fastify worth it?
11. [S] At 2× capacity your service serves almost nobody. Explain congestion collapse and the fix, including CPU-bound overload.
12. [S] Design timeouts and retries for client → gateway → service → gRPC backend → PostgreSQL.
13. [M] Short polling, long polling, SSE, WebSockets: pick one for live stock levels and defend it.
14. [S] Scale WebSockets from one to fifty instances; what fails first?
15. [S] The SSE resume race: explain it and the fix; then the sequence-gap problem with database ids.
16. [M] N+1 in GraphQL and DataLoader; why per request; how do you stop expensive queries?
17. [M] gRPC in front of an Express edge: deadlines, status-code mapping, load balancing.
18. [S] Your services trust a gateway-injected identity header. Attack it, then defend it.
19. [S] Code reading: what is wrong with this broadcast code?

```ts
const clients: Response[] = [];
app.get('/stream', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  clients.push(res);
});
export function onStockChange(change: { productId: number; onHand: number }) {
  for (const res of clients) res.write(`data: ${JSON.stringify(change)}\n\n`);
}
```

20. [S] Scenario: "After a deploy, p99 of every API route doubles for ten minutes, then recovers. The service holds 20,000 SSE streams across 4 instances." What happened, and what do you change?

<details>
<summary>Model answers</summary>

1. Warm up, run long enough, ramp to find the knee (throughput stops rising while latency climbs), report p50/p95/p99 with throughput and the number of samples, generator on another machine. A closed-loop generator waits for responses and under-reports latency when the server stalls (coordinated omission); use an open-loop generator for latency under a fixed arrival rate (Day 92, Day 104).
2. Event-loop delay (`monitorEventLoopDelay`) and utilisation as metrics, a bystander probe latency, CPU profiles under load. Ladder: do less (algorithm, caching), use the async API, chunk with `setImmediate`, move to a worker pool, then another process or service (Days 93–94).
3. Self time is the function's own code, total includes callees; look for large self time, then walk up to the caller that makes it frequent. Misleading: sampling misses short functions, inlining merges frames, async work appears detached from its cause, idle and GC show as their own entries (Day 95).
4. Outside the JS heap: Buffers and external memory (`external`, `arrayBuffers`), native addons, socket buffers of slow clients, memory fragmentation, too many threads; compare `process.memoryUsage()` fields, check stream backpressure and per-client buffers, take a heap snapshot to rule out retained JS (Days 96–97).
5. Whole-file buffering, ignoring backpressure (memory per slow client), compression buffering, proxy buffering, a slow reader holding a database cursor forever, a client disconnect not stopping the source. `pipeline` wires backpressure, destroys all streams on error or close, and reports one error (Day 97).
6. Hidden state first (sessions, in-memory caches and limits, local files, in-process schedulers, subscriber lists), then database connections (instances × pool against `max_connections`, a pooler), then start-up (migrations as a separate step, cold caches), then distribution (algorithm, keep-alive pinning, health checks), then shared dependencies' limits (Days 99–100).
7. A connection held across slow non-database work (hold time ≫ query time), a leak (pool at max, idle 0, never recovers, `idle in transaction`), too much concurrency for the pool (many instances, a burst). Compare hold time with query time, watch `waiting` after load stops, read `pg_stat_activity` (Day 100, Lab 13).
8. Token bucket (or GCRA) for a public API: allows a bounded burst after quiet periods and a sustained rate, O(1) memory per client; sliding window counter when the limit must look like "N per minute" exactly enough. Lua makes read-decide-write atomic across instances; declare keys for Cluster; use the server's clock consistently (Day 101).
9. Browser: `private`/`max-age=0` with ETag for per-user parts; CDN: `public, s-maxage=30, stale-while-revalidate=60, stale-if-error=300` with tags; Redis or in-process memo for expensive origin parts; invalidate after commit, inner layers first. Worst-case staleness is the sum of the layers' lifetimes plus the SWR window (Day 102).
10. Router walk (linear in layers before the match), middleware work (logging most), `res.json` (stringify plus ETag hashing), then the socket writes. Fix cheaply first: prefix routers, narrow middleware, ETag off where you have your own, cached serialized bodies. Switch only if a profile shows framework code dominating CPU on a CPU-bound service; a database-bound route gains nothing (Day 103).
11. Unbounded queues make every request wait longer than the client's timeout, so the server works only for clients who left (Day 104: 11 served per second out of 90). Refuse early with `503` + jittered `Retry-After` using a concurrency or queue-time limit; for CPU-bound overload use event-loop lag, because in-flight counts stay at 1 and the backlog sits in the kernel. Exempt probes, shed by priority, count it.
12. One budget from the client, nested inward; propagate the remaining time (`X-Request-Timeout-Ms`, gRPC deadlines); `statement_timeout` from the remaining time; cancel on client disconnect; retries at one layer only, for transient errors, with backoff, jitter, idempotency keys and a budget; map own-budget expiry to 503, upstream timeout to 504, garbage to 502 (Days 104, 110).
13. SSE: a one-way feed with ids and automatic resume over plain HTTP, one request per client per session, normal auth, HTTP/2 multiplexing; long polling as a fallback for rare events; WebSockets only when the client also sends frequently; short polling for slow dashboards with caching (Day 106).
14. A bus for fan-out (Redis pub/sub, NATS), messages with ids and resume from a durable log because pub/sub drops; capacity by connections (memory and send buffers), heartbeats, buffer caps, Origin checks and tickets on upgrade, least-connections balancing, jittered reconnects on deploys. First failures: reconnect storms on deploys and the fan-out of very large rooms (Day 107).
15. Replay is asynchronous; subscribing after it loses changes committed during the query; subscribe first, buffer, replay, de-duplicate by id (Day 108). Sequence ids are assigned at insert but visible at commit, so a lower id can appear after a higher one has been read; read rows older than a small lag, re-read a window and de-duplicate, or produce events through a single-writer outbox (Days 106, 123).
16. Resolvers per parent cause 1 + N queries per level (101 round trips for one page on Day 109); DataLoader batches keys per tick into one query and de-duplicates; per request because its cache never expires and ignores the caller. Depth and cost limits, list caps, persisted queries, cost-based rate limits.
17. Deadlines on every call from the request budget, cancellation propagated; map `UNAVAILABLE` → 503, `DEADLINE_EXCEEDED` → 504, `RESOURCE_EXHAUSTED` → 429, `NOT_FOUND` → 404 when it is the user's resource, `INVALID_ARGUMENT` → 400 only for passed-through input, else 502; reuse channels, configure keepalive (off by default in grpc-js), balance per call with L7 or client-side balancing (Day 110).
18. Attack: send your own `X-User-Info` through a gateway that does not strip it, or call the service directly. Defend: strip and set at the gateway, network isolation, and verification at the service (signature bound to time and request, a gateway-minted JWT, or mTLS); fine-grained authorization stays in the service (Day 111).
19. No `res.on('close')` cleanup (dead responses accumulate and writes go to closed sockets: a leak); no `flushHeaders`, no `Cache-Control`, no heartbeat; no `id:` (no resume) and no replay on reconnect; no backpressure check (a slow client grows memory); every change to every client (no subscriptions, no coalescing); a synchronous loop over all clients on the event loop; in-process only (fails with two instances); no authentication shown. A compression middleware in front would buffer it.
20. The deploy closed every stream on the old instances; 20,000 clients reconnected almost at once (same `retry:`), each with a `Last-Event-ID` replay query: a reconnect storm hitting the database and the event loops of the new instances, while the new instances also started cold. Fix: jittered `retry:` before closing (2–10 s spread), drain instances one at a time, cap replay size and coalesce, limit new streams per second per instance (shed with `503` + `Retry-After`), warm caches before readiness, and watch reconnect rate and replay query time during deploys.

</details>

**Scoring.** 0 = could not answer, 1 = partial (missing the mechanism, the failure mode or the follow-up), 2 = complete with a concrete example or number. Below 28: reread the day of each weak answer (performance Days 92–98, scaling Days 99–105, real time and APIs Days 106–111) and repeat in two days with the questions you scored 0 or 1.

## Self-assessment

- [ ] I can explain Phase 5 as one method: measure, find the saturated resource, fix the cheapest cause, protect the service, and prove it with before/after numbers.
- [ ] The Lab 14 checker passes against one instance and against two (`--other`), including section 6.
- [ ] I can say why the naive resume order loses events and why a check of the final value alone would not notice.
- [ ] I can choose between polling, SSE and WebSockets for a feature with numbers, and list each one's failure modes.
- [ ] I can explain N+1 in GraphQL and DataLoader's per-request rule without notes.
- [ ] I can design deadlines, retries and status-code mapping across an Express edge and a gRPC backend.
- [ ] I can attack and defend a gateway-injected identity.
- [ ] I scored at least 11/15 on the quiz and 28/40 on the mock interview, and wrote down my three weakest answers with the day to reread.
- [ ] My `docs/perf/` has the week's write-ups: `realtime.md`, `graphql.md` and the Phase 5 reports.

Next: [Phase 5 summary](../README.md), then [Day 113: SOLID in services; dependency injection](../../phase-6-architecture/week-17/day-113-solid-and-di.md).
