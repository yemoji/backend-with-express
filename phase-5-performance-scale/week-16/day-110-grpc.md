# Day 110: gRPC and Protobuf

**Day 110 · Phase 5: Performance and scale · Week 16 · Level: Senior**

## Goal

By the end of today you can:

- explain what gRPC is on the wire (Protobuf messages over HTTP/2 streams), the four call types, and why `.proto` field numbers are a compatibility contract;
- call and serve gRPC from Node with `@grpc/grpc-js` and `@grpc/proto-loader`: metadata for auth, status codes, **deadlines** that both sides honour, cancellation, and a server stream with resume;
- decide where gRPC fits next to REST, and map gRPC failures to HTTP answers in an Express service that calls a gRPC backend.

## Recall (10 min)

1. (Day 109) Why does GraphQL answer `200` when a resolver fails, and what must monitoring do about it?
2. (Day 104) What is deadline propagation, and why pass the **remaining** time rather than an absolute timestamp?
3. (Day 83) Why can a long-lived connection through a load balancer fail with a reset after a quiet period, and what keeps it alive?

<details>
<summary>Answers</summary>

1. Execution has started and other fields succeeded; the failed field is `null` and an `errors` entry carries its path, so the client can use the partial data. Monitoring must count GraphQL errors from the response body (by path and code), because HTTP status codes stay green.
2. Each hop passes along how much of the original caller's budget is left, so downstream work stops when the caller would stop waiting. A remaining duration needs only each machine's own clock; an absolute time compares clocks across machines. gRPC does exactly this with its `grpc-timeout` header.
3. Intermediaries (load balancers, NAT, proxies) drop connections that carry no traffic for longer than their idle timeout; the next use of the connection fails. Keep-alive traffic shorter than the shortest idle timeout on the path (HTTP/2 PING frames for gRPC) or idle timeouts ordered so that the client closes first.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**: `@grpc/grpc-js` 1.14.7, `@grpc/proto-loader` 0.8.1 (protobufjs 7.6.6), server and client on the same machine over plaintext HTTP/2 (`createInsecure`). This repository uses the same two libraries (`^1.12.6` in its `package.json`).

### What gRPC is

gRPC is an RPC framework: you define **services** and **messages** in a `.proto` file (Protocol Buffers, "Protobuf"), and clients call remote methods as if they were local functions. Underneath:

- **Transport: HTTP/2.** Every call is one HTTP/2 stream on a long-lived TCP connection; many calls run concurrently on one connection (multiplexing), with flow control per stream. The request is `POST /stockroom.v1.StockService/GetStock` with `content-type: application/grpc`.
- **Messages: Protobuf.** A compact binary encoding: each field is written as its **field number** and wire type followed by the value; names are not on the wire. Messages are length-prefixed inside the HTTP/2 DATA frames.
- **Metadata**: HTTP/2 headers (`authorization: Bearer ...`, your request id).
- **Status**: every call ends with **trailers** carrying `grpc-status` (a code 0–16) and `grpc-message`, independent of the HTTP status (which is `200` for any call that reached the server).
- **Deadline**: the client sends `grpc-timeout` (the remaining time); the server can read it and stop when it passes.

Four call types: **unary** (one request, one response), **server streaming** (one request, a stream of responses), **client streaming**, and **bidirectional streaming**.

### The contract: field numbers

```protobuf
message Stock {
  int32 product_id = 1;
  string sku = 2;
  int32 on_hand = 3;
  int64 version = 4;
  string updated_at = 5;
}
```

Because only numbers travel, the rules for evolving a `.proto` are strict and worth reciting in an interview:

- **Never change a field's number or type**, never reuse a number. Removing a field: delete it and mark `reserved 4; reserved "version";` so nobody reuses it.
- **Adding a field is safe**: old readers skip unknown numbers; new readers see the default value (`0`, `""`, `false`, empty) when old writers omit it.
- In **proto3**, a scalar field with its default value is not sent, so "absent" and "zero" look the same; use `optional` (or a wrapper type) when you must distinguish them.
- **64-bit integers do not fit a JavaScript number**: with `longs: String` the loader gives `'9007199254740993'` exactly; with `Number` it would round it. Choose `String` (or `BigInt`-aware handling) for ids and money.

### Measured: the calls

```text
unary                     { productId: 7, sku: 'SKU-000007', onHand: 7, version: '9007199254740993', updatedAt: '1970-01-01T00:00:00.000Z' }
bad argument              INVALID_ARGUMENT (3): productId must be positive
missing                   NOT_FOUND (5): product 5000 not found
wrong key                 UNAUTHENTICATED (16): missing or bad API key
```

Status codes are part of the API, like HTTP status codes. The ones you meet most:

| gRPC code | Meaning | Retry? | Typical HTTP mapping at your edge |
| --------- | ------- | ------ | --------------------------------- |
| `OK` (0) | success | | 200 |
| `CANCELLED` (1) | the caller cancelled | no | (client gone) 499-style, log only |
| `INVALID_ARGUMENT` (3) | bad request, independent of state | no | 400 |
| `DEADLINE_EXCEEDED` (4) | out of time | maybe, if idempotent and budget remains | 504 |
| `NOT_FOUND` (5) | | no | 404 |
| `ALREADY_EXISTS` (6) | | no | 409 |
| `PERMISSION_DENIED` (7) | authenticated but not allowed | no | 403 |
| `RESOURCE_EXHAUSTED` (8) | rate limit, quota, too large | after a backoff | 429 |
| `FAILED_PRECONDITION` (9) | the system is not in the state required | no | 409 / 412 / 422 |
| `ABORTED` (10) | concurrency conflict | yes, at a higher level | 409 |
| `UNIMPLEMENTED` (12) | method not served | no | 501 |
| `INTERNAL` (13) | server bug | no | 500 / 502 |
| `UNAVAILABLE` (14) | transient: server down, connection lost | **yes**, with backoff | 503 |
| `UNAUTHENTICATED` (16) | no or bad credentials | no | 401 |

When an Express API calls a gRPC backend, the error from the backend is an **upstream** failure: `INVALID_ARGUMENT` may be your bug in building the request rather than the user's, and `UNAVAILABLE` is "our dependency is down" (`503`), not "you sent something wrong".

### Deadlines

**A gRPC call has no timeout unless you set a deadline.** Measured:

```text
100 ms deadline, server needs 300 ms   DEADLINE_EXCEEDED after 101 ms; the server read 100 ms left from the call,
                                         stopped its work (workStopped 1) and never answered (finishedAfterDeadline 0)
no deadline, server needs 3 s          OK after 3,013 ms: the client waited as long as the server took
```

The first line shows the whole mechanism: the client sent `grpc-timeout`, the server's `call.getDeadline()` returned it (100 ms left), the client's own timer fired at 101 ms, the server got a `'cancelled'` event and cleared its work. The second line is what happens in code that never sets one: a slow or hung backend holds the caller's request (and whatever it holds: a pool slot, an Express response) for as long as it likes. Set a deadline on every call, from the request budget (Day 104): `deadline: Date.now() + Math.min(callLimit, remainingMs(req))`. Servers should check `call.cancelled` or listen for `'cancelled'` and pass the signal to their own downstream work.

### Failing fast vs waiting for a connection

```text
server not there, default         UNAVAILABLE after 2 ms
server not there, waitForReady    DEADLINE_EXCEEDED after 1,513 ms (deadline 1.5 s)
```

By default a call fails immediately with `UNAVAILABLE` when the channel cannot connect (*fail fast*). With **wait-for-ready**, the call waits for the channel to become ready until its deadline; useful at start-up or for a backend that restarts often, dangerous without a deadline. In grpc-js it is a **metadata option** (`new grpc.Metadata({ waitForReady: true })`), not a call option: my first attempt passed it in the call options, was silently ignored, and failed fast.

### Streaming and resume

```text
stream cancelled by the client after ids 101..110   -> the server got 'cancelled' and stopped its timer
resumed with after_id 110                            -> first id 111
```

A server stream is SSE's role in gRPC (Day 108), with the same obligations: messages carry ids and the request takes a resume position (`after_id`), the server stops when the client cancels, and `call.write()` returns `false` when the client does not keep up (respect it, as with `res.write`). Streams also outlive deploys poorly: every stream on a draining server ends (`UNAVAILABLE` or `CANCELLED`), and clients reconnect with their last id.

### Protobuf vs JSON

```text
the same Stock message:  protobuf 51 bytes, JSON 113 bytes
encode in Node:          protobuf 1.31 µs, JSON.stringify 0.41 µs per message
```

Protobuf is less than half the size (no field names, varint integers), which matters on the network and for large volumes. But in Node, encoding through protobufjs (JavaScript) was **three times slower** than the native `JSON.stringify` for this small message. "gRPC is faster than REST" is a claim about connection reuse, HTTP/2 multiplexing, compact messages and generated clients, not about CPU per message in every runtime. Measure your messages.

### Connections, keepalive and load balancing

- **One channel per target, reused.** A client object owns a channel (and its HTTP/2 connections); create it once per process, not per call.
- **Keepalive is off on the client by default in grpc-js.** Reading `transport.js` in 1.14.7: `keepaliveTimeMs` is `-1` unless the channel option `grpc.keepalive_time_ms` is set. Without it, a connection that a NAT or load balancer dropped silently is discovered only when a call fails (or hits its deadline). Set `grpc.keepalive_time_ms` (and `grpc.keepalive_timeout_ms`) below the shortest idle timeout on the path, and agree on it with the server (servers reject clients that ping too often, with `ENHANCE_YOUR_CALM`/`GOAWAY`; `> Verify:` the server's minimum ping interval).
- **Load balancing is per call, not per connection, only if the client does it.** An L4 (TCP) load balancer in front of gRPC balances *connections*; one long-lived HTTP/2 connection then sends every call to one backend. Use an L7 proxy that understands HTTP/2 (Envoy, nginx `grpc_pass`, a cloud gRPC balancer), or client-side balancing over the resolved addresses (`grpc.service_config` with `round_robin`, `> Verify:` the option shape for your version).
- **Message size limits**: 4 MiB for received messages by default (`grpc.max_receive_message_length`, `> Verify:` for your version); large results need pagination or streaming, not a bigger limit.
- **Browsers cannot call gRPC directly** (they cannot control HTTP/2 framing and trailers): gRPC-Web through a proxy, or REST/JSON at the edge. That is why gRPC is mostly **service-to-service**.

### When to choose it

| Use gRPC | Prefer REST/JSON |
| -------- | ---------------- |
| internal service-to-service calls with a typed contract shared through `.proto` files | public APIs, browsers, partners with any tooling |
| many small calls between services (HTTP/2 multiplexing, small messages) | resources that benefit from HTTP caching and CDNs |
| streaming between services | simple CRUD with one client |
| polyglot teams that generate clients from one contract | debugging with curl and reading payloads by eye |

## Code (20 min)

Install: `npm i @grpc/grpc-js @grpc/proto-loader` and `npm i -D typescript @types/node`. Type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`); run with `node file.ts` (Node 22.18+) or `npx tsx`.

### The contract

```protobuf
// protos/stock.proto: the contract. Field NUMBERS are the wire format: never change or reuse them.
syntax = "proto3";

package stockroom.v1;

service StockService {
  rpc GetStock (GetStockRequest) returns (Stock);                   // unary
  rpc WatchStock (WatchStockRequest) returns (stream StockChange);  // server streaming
}

message GetStockRequest {
  int32 product_id = 1;
  int32 simulate_delay_ms = 2;          // for the experiments only
}

message Stock {
  int32 product_id = 1;
  string sku = 2;
  int32 on_hand = 3;
  int64 version = 4;                    // int64: loaded as a string (longs: String) so no precision is lost
  string updated_at = 5;
}

message WatchStockRequest {
  repeated int32 product_ids = 1;
  int64 after_id = 2;                   // resume position, like Last-Event-ID
}

message StockChange {
  int64 id = 1;
  int32 product_id = 2;
  int32 on_hand = 3;
}
```

### Loading it at runtime

```ts
// proto.ts: load the .proto at runtime (no code generation), like this repository's src/grpc/client.ts
import path from 'node:path';
import * as grpc from '@grpc/grpc-js';
import * as protoLoader from '@grpc/proto-loader';

const definition = protoLoader.loadSync(path.resolve('protos/stock.proto'), {
  keepCase: false, longs: String, enums: String, defaults: true, oneofs: true,
});
const loaded = grpc.loadPackageDefinition(definition) as unknown as {
  stockroom: { v1: { StockService: grpc.ServiceClientConstructor } };
};
export const StockService = loaded.stockroom.v1.StockService;
export const definitionFor = definition;
```

`keepCase: false` turns `product_id` into `productId` in JavaScript; `defaults: true` fills absent fields with their defaults (so `0` and "absent" both read as `0`). Loading at runtime keeps the build simple but gives you untyped objects; code generation (`protoc` with a TypeScript plugin, or `@grpc/proto-loader`'s type generator, `> Verify:` its command) gives typed clients.

### The server

```ts
// grpc-server.ts: StockService over HTTP/2. Auth by metadata, status codes, deadlines honoured, a server stream.
import * as grpc from '@grpc/grpc-js';
import { StockService } from './proto.ts';

const stats = { calls: 0, finishedAfterDeadline: 0, cancelledSeen: 0, workStopped: 0, streamWritesFalse: 0, lastDeadlineLeftMs: null as number | null };
const API_KEY = 'secret-key';

function authorized(md: grpc.Metadata): boolean {
  return md.get('authorization')[0] === `Bearer ${API_KEY}`;
}

const impl: grpc.UntypedServiceImplementation = {
  GetStock(call: grpc.ServerUnaryCall<{ productId: number; simulateDelayMs: number }, unknown>, callback: grpc.sendUnaryData<unknown>) {
    stats.calls++;
    if (!authorized(call.metadata)) { callback({ code: grpc.status.UNAUTHENTICATED, details: 'missing or bad API key' }); return; }
    const { productId, simulateDelayMs } = call.request;
    if (productId <= 0) { callback({ code: grpc.status.INVALID_ARGUMENT, details: 'productId must be positive' }); return; }
    if (productId > 1000) { callback({ code: grpc.status.NOT_FOUND, details: `product ${productId} not found` }); return; }
    const deadline = call.getDeadline();                                   // what the client asked for (Infinity if none)
    const at = deadline instanceof Date ? deadline.getTime() : Number(deadline);   // a Date or epoch ms; Infinity = no deadline
    stats.lastDeadlineLeftMs = Number.isFinite(at) ? at - Date.now() : null;
    let done = false;
    const timer = setTimeout(() => {
      done = true;
      if (call.cancelled) { stats.finishedAfterDeadline++; return; }        // nobody is waiting: do not answer
      callback(null, { productId, sku: `SKU-${String(productId).padStart(6, '0')}`, onHand: productId % 40, version: '9007199254740993', updatedAt: new Date(0).toISOString() });
    }, simulateDelayMs);
    call.on('cancelled', () => { stats.cancelledSeen++; if (!done) { stats.workStopped++; clearTimeout(timer); } });   // deadline passed or client cancelled: stop the work
  },

  WatchStock(call: grpc.ServerWritableStream<{ productIds: number[]; afterId: string }, unknown>) {
    if (!authorized(call.metadata)) { call.destroy({ name: 'auth', message: 'unauthenticated', code: grpc.status.UNAUTHENTICATED } as grpc.ServiceError); return; }
    let id = Number(call.request.afterId);
    const timer = setInterval(() => {
      for (const productId of call.request.productIds) {
        const ok = call.write({ id: String(++id), productId, onHand: id % 40 });
        if (!ok) stats.streamWritesFalse++;                                  // backpressure: the client is not reading
      }
    }, 20);
    call.on('cancelled', () => { stats.cancelledSeen++; clearInterval(timer); });
  },
};

const server = new grpc.Server();
server.addService(StockService.service, impl);
server.bindAsync('127.0.0.1:50051', grpc.ServerCredentials.createInsecure(), (err) => {
  if (err) throw err;
  console.log('ready');
});
process.on('message', (m) => { if (m === 'stats') process.send?.(stats); });
```

### The client experiments

```ts
// exp.ts: the Day 110 experiments (starts grpc-server.ts as a child process)
import { spawn } from 'node:child_process';
import * as grpc from '@grpc/grpc-js';
import { StockService, definitionFor } from './proto.ts';

const srv = spawn(process.execPath, ['grpc-server.ts'], { stdio: ['ignore', 'pipe', 'inherit', 'ipc'] });
await new Promise<void>((r) => srv.stdout!.on('data', (d) => String(d).includes('ready') && r()));
const serverStats = () => new Promise<Record<string, unknown>>((r) => { srv.once('message', (m) => r(m as Record<string, unknown>)); srv.send('stats'); });

const client = new StockService('127.0.0.1:50051', grpc.credentials.createInsecure()) as unknown as {
  GetStock(req: object, md: grpc.Metadata, opts: grpc.CallOptions, cb: (e: grpc.ServiceError | null, r: unknown) => void): void;
  WatchStock(req: object, md: grpc.Metadata): grpc.ClientReadableStream<{ id: string; productId: number; onHand: number }>;
  close(): void;
};
const md = (key = 'secret-key') => { const m = new grpc.Metadata(); m.set('authorization', `Bearer ${key}`); return m; };
function getStock(req: object, opts: grpc.CallOptions = {}, key?: string): Promise<{ ok: boolean; ms: number; value: unknown }> {
  const t0 = performance.now();
  return new Promise((resolve) => client.GetStock(req, md(key), opts, (e, r) => resolve({ ok: !e, ms: Math.round(performance.now() - t0), value: e ? `${grpc.status[e.code]} (${e.code}): ${e.details}` : r })));
}

console.log('--- E1: a unary call');
console.log(await getStock({ productId: 7 }));
console.log('--- E2: status codes');
console.log('bad argument ->', (await getStock({ productId: 0 })).value);
console.log('missing      ->', (await getStock({ productId: 5000 })).value);
console.log('wrong key    ->', (await getStock({ productId: 7 }, {}, 'nope')).value);
console.log('--- E3: a 100 ms deadline on a call that takes 300 ms');
const r3 = await getStock({ productId: 7, simulateDelayMs: 300 }, { deadline: Date.now() + 100 });
await new Promise((r) => setTimeout(r, 400));
console.log(r3, '| server:', await serverStats());
console.log('--- E4: no deadline on a call that takes 3 s');
console.log(await getStock({ productId: 7, simulateDelayMs: 3000 }));
console.log('--- E5: server not there');
const dead = new StockService('127.0.0.1:50999', grpc.credentials.createInsecure()) as unknown as typeof client;
const t5 = performance.now();
await new Promise<void>((r) => dead.GetStock({ productId: 1 }, md(), {}, (e) => { console.log(`fail fast: ${grpc.status[e!.code]} after ${Math.round(performance.now() - t5)} ms`); r(); }));
const t6 = performance.now();
const waitMd = new grpc.Metadata({ waitForReady: true });          // a metadata option in grpc-js, not a call option
waitMd.set('authorization', 'Bearer secret-key');
await new Promise<void>((r) => dead.GetStock({ productId: 1 }, waitMd, { deadline: Date.now() + 1500 }, (e) => { console.log(`waitForReady + 1.5 s deadline: ${grpc.status[e!.code]} after ${Math.round(performance.now() - t6)} ms`); r(); }));
dead.close();
console.log('--- E6: a server stream, cancelled by the client after 10 messages, then resumed');
{
  const stream = client.WatchStock({ productIds: [1, 2], afterId: '100' }, md());
  const got: string[] = [];
  await new Promise<void>((resolve) => {
    stream.on('data', (c) => { got.push(c.id); if (got.length === 10) stream.cancel(); });
    stream.on('error', (e: grpc.ServiceError) => { console.log(`stream ended: ${grpc.status[e.code]} after ids ${got[0]}..${got.at(-1)}`); resolve(); });
  });
  await new Promise((r) => setTimeout(r, 100));
  const s2 = client.WatchStock({ productIds: [1], afterId: got.at(-1)! }, md());
  const first = await new Promise<{ id: string }>((r) => s2.once('data', r));
  console.log(`resumed after ${got.at(-1)}: first id ${first.id}`);
  s2.cancel(); s2.on('error', () => {});
  await new Promise((r) => setTimeout(r, 100));
  console.log('server:', await serverStats());
}
console.log('--- E7: the same Stock message as protobuf and as JSON');
{
  const svc = (definitionFor['stockroom.v1.StockService'] as unknown as Record<string, { responseSerialize: (v: object) => Buffer; responseDeserialize: (b: Buffer) => unknown }>).GetStock;
  const value = { productId: 7, sku: 'SKU-000007', onHand: 7, version: '9007199254740993', updatedAt: '1970-01-01T00:00:00.000Z' };
  const pb = svc.responseSerialize(value);
  console.log(`protobuf ${pb.length} bytes, JSON ${Buffer.byteLength(JSON.stringify(value))} bytes; decoded back:`, svc.responseDeserialize(pb));
  const n = 200_000; let t = performance.now();
  for (let i = 0; i < n; i++) svc.responseSerialize(value);
  const pbEnc = (performance.now() - t) / n * 1000; t = performance.now();
  for (let i = 0; i < n; i++) JSON.stringify(value);
  const jsEnc = (performance.now() - t) / n * 1000;
  console.log(`encode: protobuf ${pbEnc.toFixed(2)} µs, JSON.stringify ${jsEnc.toFixed(2)} µs per message`);
}
client.close(); srv.kill();
process.exit(0);
```

`node exp.ts` prints the results quoted in the Concept (E3: `ok: false, ms: 101` and the server's `lastDeadlineLeftMs: 100, workStopped: 1, finishedAfterDeadline: 0`).

## Build (20 min)

**Goal:** a `StockService` gRPC experiment in `experiments/grpc/` over Stockroom's real stock data, with deadlines end to end and an Express route that calls it and maps its failures.

**Steps**

1. **Contract.** `experiments/grpc/protos/stock.proto` with `GetStock` (unary) and `WatchStock` (server streaming, `after_id` resume, ids = movement ids). Add a comment block at the top with the evolution rules (numbers never reused, `reserved` for removed fields).
2. **Server** (`experiments/grpc/server.ts`, port 50051): calls Stockroom's inventory service; authenticates `authorization: Bearer <service token>` metadata (the token from Day 111 later; a shared secret from env now); maps domain errors to codes (`NOT_FOUND`, `INVALID_ARGUMENT`, `PERMISSION_DENIED`); honours deadlines (stop on `'cancelled'`, pass the remaining time to Prisma as `statement_timeout`, Day 104); `WatchStock` reads movements after `after_id` from the database and then follows the Day 108 bus, with the same subscribe-first rule.
3. **Client wrapper** (`experiments/grpc/stock.client.ts`): one client per process; `getStock(productId, { signal, remainingMs })` sets `deadline: Date.now() + Math.min(1000, remainingMs)`, cancels the call when `signal` aborts (`call.cancel()`), and turns `ServiceError`s into `AppError`s with the table above (`UNAVAILABLE` → 503, `DEADLINE_EXCEEDED` → 504, `RESOURCE_EXHAUSTED` → 429, others → 502 unless they describe the caller's input).
4. **Channel options**: `grpc.keepalive_time_ms: 30000`, `grpc.keepalive_timeout_ms: 10000`, and `grpc.max_receive_message_length` set explicitly.
5. **An Express route** in the experiment app: `GET /x/stock/:id` → the client wrapper with `req.signal` and `remainingMs(req)` from Day 104.
6. **Prove the deadline.** Add a `slow` flag to the request (experiment only) that makes the server sleep 3 s; call the route with `X-Request-Timeout-Ms: 300` and check that the answer is `504` within about 300 ms and that the server logged a cancellation.

**Acceptance criteria**

```bash
node --import tsx experiments/grpc/server.ts &
curl -s localhost:3000/x/stock/1 -H "Authorization: Bearer $TOKEN" | jq .                                   # { productId: 1, sku, onHand, version (a string) }
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/x/stock/999999 -H "Authorization: Bearer $TOKEN"    # 404
curl -s -o /dev/null -w '%{http_code} %{time_total}\n' "localhost:3000/x/stock/1?slow=1" -H "Authorization: Bearer $TOKEN" -H 'X-Request-Timeout-Ms: 300'   # 504 ~0.3
kill %1; curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/x/stock/1 -H "Authorization: Bearer $TOKEN"   # 503 (UNAVAILABLE), immediately
```

<details>
<summary>Solution notes</summary>

- **Promisifying with cancellation**:

```ts
export function getStock(productId: number, opts: { signal: AbortSignal; remainingMs: number }): Promise<Stock> {
  return new Promise((resolve, reject) => {
    const call = client.GetStock({ productId }, authMetadata(), { deadline: Date.now() + Math.min(1000, opts.remainingMs) },
      (err: grpc.ServiceError | null, res: Stock) => (err ? reject(toAppError(err)) : resolve(res)));
    const onAbort = () => call.cancel();                           // the HTTP client went away: stop the gRPC call too
    opts.signal.addEventListener('abort', onAbort, { once: true });
    call.on('status', () => opts.signal.removeEventListener('abort', onAbort));
  });
}
```

- **Mapping**: `INVALID_ARGUMENT` from your own backend usually means *your* request was wrong (a bug), so log it as an error and answer `502` unless you validated the user's input already and passed it through unchanged, in which case `400` is honest. `CANCELLED` happens when your side cancelled: there is nobody to answer.
- **int64**: `version` arrives as a string with `longs: String`; send it to clients as a string in JSON too (Day 36's money/ids rule); never `Number()` it.
- **Retries**: only `UNAVAILABLE` (and `DEADLINE_EXCEEDED` for idempotent reads with budget left), once, with jitter (Day 125); grpc-js also supports retry policies in the service config (`> Verify:`), which keeps retries in one place.
- **Server shutdown**: `server.tryShutdown(cb)` waits for calls to finish; streams never do, so end them (Day 108) or use `forceShutdown()` after a timeout.

</details>

## Pitfalls

- **No deadline on a call**: it waits as long as the server takes (3 s in my test, forever for a hung server).
- **A server that ignores cancellation**: it keeps working for callers that left.
- **Treating `UNAVAILABLE` like `INVALID_ARGUMENT`** (or retrying everything): retry transient codes only, with backoff and a budget.
- **Changing or reusing a field number**: old and new versions silently misread each other.
- **`longs: Number` for int64 ids or money**: precision loss above 2^53.
- **A new client (channel) per call**: a new HTTP/2 connection and handshake each time.
- **Relying on default keepalive**: off on the grpc-js client; dead connections are found only by failing calls.
- **An L4 load balancer in front of gRPC**: all calls of a connection go to one backend.
- **`waitForReady` without a deadline**, or set in the wrong place (it is a `Metadata` option in grpc-js).
- **Assuming Protobuf is always faster in Node**: smaller on the wire, not necessarily cheaper on the CPU.
- **Exposing gRPC to browsers directly**: it does not work without gRPC-Web and a proxy.

## Interview corner

**1. [J] What is gRPC, and how is it different from REST?**
An RPC framework: services and messages defined in `.proto` files, binary Protobuf messages, HTTP/2 as transport with many concurrent calls per connection, generated or dynamically loaded clients, and four call types including streaming. REST is resource-oriented over HTTP with JSON, cacheable, browser-friendly and easy to inspect. gRPC fits internal service-to-service calls; REST fits public and browser-facing APIs.
*Follow-up: why can't a browser call it directly?* Browsers do not let scripts control HTTP/2 framing and trailers; gRPC-Web with a proxy or a REST/JSON edge is needed.

**2. [J] Why are field numbers important in Protobuf?**
They are what goes on the wire; names are not. Changing a number or reusing a removed one makes old and new code misinterpret each other's data. Adding new numbers is safe (old readers skip them); removed fields should be marked `reserved`.
*Follow-up: how do you tell a zero from a missing value in proto3?* Mark the field `optional` (or use a wrapper type); otherwise default values are not sent and both read as zero.

**3. [M] What happens when a gRPC deadline expires?**
The client fails the call with `DEADLINE_EXCEEDED` at the deadline; the server, which received the remaining time in `grpc-timeout`, sees the call cancelled and should stop its work. In my test a 100 ms deadline failed at 101 ms, the server had read 100 ms left and stopped without answering. Without a deadline the client waited the full 3 s of a slow server.
*Follow-up: how do you propagate it?* Compute each downstream call's deadline from the remaining budget of the incoming request (minus a margin), and pass cancellation along.

**4. [M] Which gRPC status codes would you retry?**
`UNAVAILABLE` (transient: connection lost, server restarting), with exponential backoff and jitter; `RESOURCE_EXHAUSTED` after the server's backoff hint; `DEADLINE_EXCEEDED` only for idempotent calls and only if budget remains; `ABORTED` at a higher level (re-run the transaction). Never `INVALID_ARGUMENT`, `NOT_FOUND`, `PERMISSION_DENIED`, `UNAUTHENTICATED`, `FAILED_PRECONDITION`. Retry at one layer, with a retry budget.
*Follow-up: what does "fail fast" mean?* By default a call fails immediately with `UNAVAILABLE` when there is no connection; `waitForReady` makes it wait for the channel until the deadline.

**5. [M] Your gRPC service runs on 4 pods behind a Kubernetes Service, but one pod gets all the traffic. Why?**
A Kubernetes ClusterIP Service balances TCP connections (L4); gRPC keeps one long-lived HTTP/2 connection per client and multiplexes every call over it, so all calls go to the pod that connection reached. Fix with client-side load balancing over the pods' addresses (headless Service + `round_robin`), or an L7 proxy/service mesh that balances per request.
*Follow-up: and when pods are added?* Existing connections stay where they are; set a maximum connection age on the server so clients reconnect and rebalance periodically (`> Verify:` the option name in your server library).

**6. [S] Design the boundary between a public REST API and internal gRPC services.**
REST/JSON at the edge (browsers, partners, caching, simple debugging), gRPC inside. The edge service owns authentication of users and translates to service-to-service identity (mTLS or a service token in metadata, Day 111); it sets a deadline on every gRPC call from its request budget and propagates cancellation; it maps gRPC codes to HTTP deliberately (`UNAVAILABLE` → 503, `DEADLINE_EXCEEDED` → 504, `NOT_FOUND` → 404 when it is the user's resource, `INVALID_ARGUMENT` → 400 only if it reflects user input, otherwise 502), and never forwards internal error messages. Contracts live in a shared `.proto` repository with lint and breaking-change checks; channels are reused with keepalive configured; load balancing is L7 or client-side; int64 values become strings in JSON.
*Follow-up: how do you evolve a message used by both?* Add fields with new numbers, keep old ones until no client reads them, `reserved` when removed, and contract tests at the edge.

**7. [S] A gRPC dependency is slow for ten minutes. What protects the calling service?**
Deadlines on every call (from the request budget), so requests fail in bounded time; no connection or pool slot held across the call (Day 105); a circuit breaker that stops calling after a failure rate and fails fast (Day 125); bulkheads (a concurrency limit for that dependency, so other dependencies keep working); retries only for transient codes with a budget; a fallback where one exists (cached last value, degraded response); load shedding at the edge (Day 104); and alerts on the dependency's latency and error codes rather than on the caller's overall error rate alone.
*Follow-up: what if the dependency is rate limited (`RESOURCE_EXHAUSTED`)?* A client-side limiter below the quota, backoff on the code, and queueing outside the request path for batch work.

## In a real codebase

This repository is a gRPC **client** of MarketDataHub, and its wrapper shows today's topics with real trade-offs. [src/grpc/client.ts](../../../../src/grpc/client.ts) loads the `.proto` files at runtime with `longs: String` (so int64 values stay exact, as recommended above), builds one client per service with plaintext credentials and no channel options, and puts `authorization: Bearer <key>` into the metadata of every call. [src/grpc/call.ts](../../../../src/grpc/call.ts) promisifies unary calls; every call first waits for a slot from [src/grpc/rate-limiter.ts](../../../../src/grpc/rate-limiter.ts), a single process-wide limiter of 60 calls per 61 seconds because MarketDataHub enforces its limit per API key across all services, and on `RESOURCE_EXHAUSTED` it retries up to 5 times with a backoff of 5 s × attempt. Errors become `AppError`s through [src/lib/grpc-error.ts](../../../../src/lib/grpc-error.ts), whose table matches the one in today's Concept (`INVALID_ARGUMENT` → 400, `NOT_FOUND` → 404, `RESOURCE_EXHAUSTED` → 429, `DEADLINE_EXCEEDED` → 504, `UNAVAILABLE` → 503, anything else 502). What `callOnce` does **not** pass is a deadline (`method.call(client, request, metadata, callback)` with no options), so by Experiment E4 a hung MarketDataHub call waits indefinitely, and with client keepalive off by default (read in grpc-js's `transport.js`) a silently dropped connection is found only when a call fails. The calls run inside Temporal activities (CLAUDE.md §6), whose own timeouts and retries bound them from the outside, which limits the damage; a per-call deadline of a few seconds and a keepalive setting would still make failures faster and clearer. That is a suggestion from reading; I did not run the service.

## Further reading

- gRPC documentation: core concepts, deadlines, status codes: https://grpc.io/docs/what-is-grpc/core-concepts/ and https://grpc.io/docs/guides/deadlines/ and https://grpc.io/docs/guides/status-codes/
- Protocol Buffers, proto3 language guide (field numbers, `reserved`, `optional`, updating messages): https://protobuf.dev/programming-guides/proto3/
- `@grpc/grpc-js` channel options (`grpc.keepalive_time_ms` and others): https://github.com/grpc/grpc-node/tree/master/packages/grpc-js

Next: [Day 111: API gateway and BFF patterns; service-to-service auth](day-111-gateway-bff-service-auth.md)
