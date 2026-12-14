# Day 8: EventEmitter

**Day 8 · Phase 0: The server runtime · Week 2 · Level: Junior**

## Goal

By the end of today you can:

- explain the EventEmitter pattern, and that `emit` is synchronous;
- explain why an `'error'` event with no listener crashes the process, and handle it correctly;
- recognise, reproduce and fix a listener leak, including the `MaxListenersExceededWarning`.

## Recall (10 min)

1. (Yesterday) What does `tsc` do that `tsx` does not, and which do you use in CI?
2. (Two days ago) In what order do `process.nextTick`, a promise `.then` and `setImmediate` run, from inside an I/O callback?
3. (A week ago, Day 1) What is the difference between "connection refused" and a timeout?

<details>
<summary>Answers</summary>

1. `tsc` type-checks (and can emit JavaScript); `tsx` only strips types and runs. CI uses `tsc --noEmit` (and `tsc` to build).
2. `nextTick` first, then the promise callback, then `setImmediate` (the check phase follows poll).
3. Refused: a host replied with a reset because nothing listens on that address and port. Timeout: no reply at all, so something drops the packets.

</details>

## Concept (25 min)

### The pattern

An **event emitter** is an object that lets other code say "tell me when X happens". It holds a map from **event names** to lists of **listener functions**. Calling `emit('x', args…)` calls every listener of `x`, in the order they were registered, passing the arguments. This is the *observer* pattern, and it is the backbone of Node's core APIs:

| Object | Events you already use or will use |
| ------ | ---------------------------------- |
| `http.Server` | `request`, `connection`, `close`, `error` |
| `IncomingMessage` (request) | `data`, `end`, `error`, `close` |
| `ServerResponse` | `finish`, `close` |
| Streams | `data`, `end`, `error`, `drain`, `finish` |
| `process` | `SIGTERM`, `SIGINT`, `uncaughtException`, `unhandledRejection`, `exit` |
| `net.Socket` | `connect`, `data`, `end`, `error`, `close`, `timeout` |
| `child_process` | `exit`, `error`, `message` |

When you write `http.createServer((req, res) => …)`, the function is registered as a listener of the server's `request` event.

### The API

```ts
import { EventEmitter } from 'node:events';

const bus = new EventEmitter();

bus.on('greet', (name: string) => console.log(`hello ${name}`));     // add a listener
bus.once('greet', (name: string) => console.log(`first time: ${name}`)); // runs at most once, then removed
const handler = (): void => console.log('handler');
bus.on('greet', handler);
bus.off('greet', handler);                                            // remove it (alias of removeListener)

const hadListeners: boolean = bus.emit('greet', 'Ada');              // returns true if there was any listener
console.log(bus.listenerCount('greet'));                              // 1 (the once listener is gone)
```

Details you must know:

- **`emit` is synchronous.** It calls the listeners one after another, **inside the `emit` call**, and returns only after all have run. Nothing is deferred to the event loop. (Day 5, drill 10.) If a listener takes 200 ms, `emit` takes 200 ms and blocks the loop.
- **Order.** Listeners run in registration order. `prependListener` puts one first.
- **`this` inside a listener** is the emitter, if you use a regular function. Arrow functions keep their lexical `this`.
- **A synchronous exception in a listener** propagates out of `emit` to whoever called it, and the remaining listeners do **not** run.
- **Async listeners are not awaited.** `emit` ignores the returned promise. If an `async` listener rejects, you get an *unhandled rejection* (and by default the process crashes, Day 13), unless you create the emitter with `{ captureRejections: true }`, which routes rejections to the emitter's `'error'` event.
- **Arguments** are passed as given; by convention an event name is a string describing what happened (`'stock-changed'`), and the payload is the arguments.

### Promises and iterators over events

Sometimes you want to wait for one event with `await`:

```ts
import { once } from 'node:events';

const [port] = await once(server, 'listening');       // resolves with the array of event arguments
```

`events.once(emitter, name)` resolves when the event fires, and **rejects if the emitter emits `'error'` first**, which is exactly what you want. It accepts an `AbortSignal` to cancel waiting. Its sibling `events.on(emitter, name)` returns an async iterator of events:

```ts
import { on } from 'node:events';

for await (const [chunk] of on(socket, 'data')) {
  process(chunk);       // loop ends on 'close' or an error is thrown
}
```

### The special `'error'` event

`'error'` has a rule that no other event has: **if an emitter emits `'error'` and has no listener for it, Node throws the error**. If nothing catches it, that is an *uncaught exception* and the process exits:

```ts
const e = new EventEmitter();
e.emit('error', new Error('boom'));
// throws: Error: boom   (uncaught, process crashes with exit code 1)
```

The reason: Node cannot know what to do with a failure that nobody is handling, and silently ignoring it would hide bugs. For you, it means: **every emitter that can fail needs an `'error'` listener**. A TCP socket, an HTTP request to another service, a read stream, a child process: if the network drops or the file is missing, they emit `'error'`. A single missing `.on('error', …)` on an outgoing request has taken down many production services when a remote host reset a connection at the wrong moment.

```ts
const req = http.get(url, onResponse);
req.on('error', (err) => handleFailure(err));      // without this line, a connection reset crashes the process
```

If you pass something other than an `Error` to `emit('error', x)`, Node wraps it in an error with code `ERR_UNHANDLED_ERROR`. Always emit `Error` instances.

### Listener leaks

Each `on` call adds a function to an array. If something keeps adding listeners and never removes them, memory grows, and each `emit` gets slower. This is a **listener leak**, one of the most common memory leaks in Node services. The classic form:

```ts
// BUG: a long-lived emitter, a listener added per request, never removed
app.get('/wait', (req, res) => {
  store.on('changed', (value) => res.json(value));   // after the client disconnects, the listener stays forever
});
```

Every request adds a listener holding a reference to `res` (and everything it references), so none of them can be garbage collected.

Node warns you: when more than **10 listeners** are added for the *same event name* on one emitter, it prints

```text
(node:1234) MaxListenersExceededWarning: Possible EventEmitter memory leak detected.
11 changed listeners added to [ProductStore]. MaxListeners is 10. Use emitter.setMaxListeners() to increase limit
```

The default (`EventEmitter.defaultMaxListeners`) is 10. **Do not silence the warning by raising the limit** unless you have a legitimate reason to have many listeners (and then set it on that emitter, not globally). The warning is a symptom: find the code that registers per-request or per-item listeners, and make sure each one is removed:

| Fix | When |
| --- | ---- |
| `emitter.once(...)` | The listener is needed for one event only |
| `emitter.off('x', fn)` in a cleanup path | The listener's owner ends first (client disconnect, timeout, abort) |
| `events.once(emitter, 'x', { signal })` | You are waiting for an event with a possible cancellation |
| Restructure: one listener, a registry (`Map`) of waiters | Many waiters for one event |

In an HTTP handler the cleanup event is `res.on('close', …)` (or `req.on('close')`): it fires when the connection is gone, whether or not the response finished.

### Extending EventEmitter

The usual way to make a domain object observable is to extend the class:

```ts
import { EventEmitter } from 'node:events';

interface StockEvents {
  'stock-changed': [productId: number, onHand: number];
  'low-stock': [productId: number];
}

export class Inventory extends EventEmitter<StockEvents> {
  private readonly onHand = new Map<number, number>();

  adjust(productId: number, delta: number): number {
    const next = (this.onHand.get(productId) ?? 0) + delta;
    this.onHand.set(productId, next);
    this.emit('stock-changed', productId, next);
    if (next < 5) this.emit('low-stock', productId);
    return next;
  }
}
```

Recent type definitions for Node let `EventEmitter` take a map of event names to argument tuples, so `emit('stock-changed', 'oops')` becomes a compile error and listener parameters are inferred.

> Verify: the generic `EventEmitter<T>` signature exists in `@types/node` 20.x and 22.x; check the `events` module typings of the version you install.

Design notes:

- Emitters are **in-process only**. Another process, or another instance of your service, never sees the event. Cross-process messaging needs Redis pub/sub, a queue or a broker (Days 54, 85, 121).
- Emitted events are **not durable**. If nobody listens at that moment, the event is lost.
- Using emitters for core business flow makes control flow hard to follow (who reacts to `order-placed`?). Use them for **notifications** ("this happened"), not as a replacement for calling functions.
- `emit` being synchronous means listeners can slow down or break the emitter's caller. If a listener does real work, hand it to a queue.

## Code

### A tiny emitter, step by step

`src/day08/basics.ts`:

```ts
import { EventEmitter, once } from 'node:events';

const bus = new EventEmitter();

bus.on('ping', () => console.log('listener 1'));
bus.once('ping', () => console.log('listener 2 (once)'));
bus.prependListener('ping', () => console.log('listener 0 (prepended)'));

console.log('before emit');
bus.emit('ping');
console.log('after emit');
bus.emit('ping');
console.log('listeners now:', bus.listenerCount('ping'));

// Waiting for an event with await
setTimeout(() => bus.emit('ready', 42), 50);
const [value] = await once(bus, 'ready');
console.log('ready with', value);
```

Run:

```bash
npx tsx src/day08/basics.ts
```

Expected output:

```text
before emit
listener 0 (prepended)
listener 1
listener 2 (once)
after emit
listener 0 (prepended)
listener 1
listeners now: 2
ready with 42
```

### The `error` event

`src/day08/error-event.ts`:

```ts
import { EventEmitter } from 'node:events';

const unsafe = new EventEmitter();
try {
  unsafe.emit('error', new Error('nobody is listening'));
} catch (err) {
  console.log('emit threw:', (err as Error).message);
}

const safe = new EventEmitter();
safe.on('error', (err: Error) => console.log('handled:', err.message));
safe.emit('error', new Error('somebody is listening'));
```

Output:

```text
emit threw: nobody is listening
handled: somebody is listening
```

In a real program the first `emit` would not be inside a `try`/`catch`; it would crash the process.

### Reproducing a leak

`src/day08/leak.ts`:

```ts
import { EventEmitter } from 'node:events';

const store = new EventEmitter();

for (let i = 1; i <= 12; i++) {
  store.on('changed', () => undefined);        // 12 listeners that are never removed
}
console.log('listeners:', store.listenerCount('changed'));
```

Output:

```text
(node:4242) MaxListenersExceededWarning: Possible EventEmitter memory leak detected. 11 changed listeners added to [EventEmitter]. MaxListeners is 10. Use emitter.setMaxListeners() to increase limit
(Use `node --trace-warnings ...` to show where the warning was created)
listeners: 12
```

Run with `node --trace-warnings` (or `npx tsx --trace-warnings`) to see the stack of the 11th `on` call: that is the line you need to fix.

## Build (20 min)

**Goal:** make the product store observable, then build a leaking long-poll endpoint and fix it.

**Steps**

1. Create `src/product-store.ts`: a `ProductStore` class that extends `EventEmitter` with typed events. It holds a `Map<number, { id: number; sku: string; name: string; onHand: number }>` seeded with two products. Methods: `get(id)`, `adjustStock(id, delta)` (throws if the result would be negative; emits `'stock-changed'` with `(id, onHand)` otherwise). Only the store emits events; it never knows about HTTP.
2. In `src/server.ts` add:
   - `POST /products/:id/stock` with body `{"delta": 5}`: calls `adjustStock` and returns `{"id":…, "onHand":…}`. Parse the JSON body with a small helper that collects chunks (a quick version: read the whole body into a string; Day 9 does it properly).
   - `GET /products/:id/wait-change`: a long-poll. The **naive** version registers `store.on('stock-changed', listener)` and responds when the matching product changes.
   - `GET /_debug/listeners`: returns `{ "stock-changed": store.listenerCount('stock-changed') }`.
3. **Reproduce the leak.** Open 15 `wait-change` requests that you abort after one second (`curl --max-time 1`). Check `/_debug/listeners` (should be 15, not 0), and note the warning in the server console.
4. **Fix it** with cleanup on `res.on('close')`, removing the listener, and use `once` semantics so the listener also removes itself after answering.
5. Add an `'error'` listener on the store in `server.ts` that logs, and write a short note on why.

**Acceptance criteria**

```bash
# before the fix: the count grows and the warning appears
for i in $(seq 1 15); do curl -s --max-time 1 localhost:3000/products/1/wait-change > /dev/null & done; wait
curl -s localhost:3000/_debug/listeners          # {"stock-changed":15}  (bug)

# after the fix
curl -s localhost:3000/_debug/listeners          # {"stock-changed":0}

# normal operation still works
curl -s localhost:3000/products/1/wait-change &  # waits
sleep 0.2
curl -s -X POST localhost:3000/products/1/stock -H 'Content-Type: application/json' -d '{"delta":5}'
# the waiting curl prints {"id":1,"onHand":<n>} and exits
curl -s localhost:3000/_debug/listeners          # {"stock-changed":0}

curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products/1/stock -d '{"delta":-9999}' -H 'Content-Type: application/json'   # 409
```

<details>
<summary>Solution</summary>

`src/product-store.ts`:

```ts
import { EventEmitter } from 'node:events';

export interface StockItem {
  id: number;
  sku: string;
  name: string;
  onHand: number;
}

interface StoreEvents {
  'stock-changed': [id: number, onHand: number];
}

export class InsufficientStockError extends Error {
  constructor(readonly productId: number) {
    super(`Not enough stock for product ${productId}`);
    this.name = 'InsufficientStockError';
  }
}

export class ProductStore extends EventEmitter<StoreEvents> {
  private readonly items = new Map<number, StockItem>([
    [1, { id: 1, sku: 'BOLT-1', name: 'Bolt', onHand: 100 }],
    [2, { id: 2, sku: 'NUT-1', name: 'Nut', onHand: 250 }],
  ]);

  get(id: number): StockItem | undefined {
    return this.items.get(id);
  }

  adjustStock(id: number, delta: number): StockItem | undefined {
    const item = this.items.get(id);
    if (!item) return undefined;
    if (item.onHand + delta < 0) throw new InsufficientStockError(id);
    item.onHand += delta;
    this.emit('stock-changed', id, item.onHand);
    return item;
  }
}
```

The relevant part of `src/server.ts` (the naive version, then the fix):

```ts
import http from 'node:http';

import { InsufficientStockError, ProductStore } from './product-store.js';
import { sendJson } from './http-helpers.js';

const store = new ProductStore();
store.on('error', (err) => console.error('store error', err));

async function readJson(req: http.IncomingMessage): Promise<unknown> {
  let raw = '';
  for await (const chunk of req) raw += chunk;
  return raw ? JSON.parse(raw) : undefined;
}

const server = http.createServer(async (req, res) => {
  const url = new URL(req.url ?? '/', 'http://localhost');
  const stockMatch = /^\/products\/(\d+)\/stock$/.exec(url.pathname);
  const waitMatch = /^\/products\/(\d+)\/wait-change$/.exec(url.pathname);

  if (url.pathname === '/_debug/listeners') {
    return sendJson(res, 200, { 'stock-changed': store.listenerCount('stock-changed') });
  }

  if (waitMatch && req.method === 'GET') {
    const id = Number(waitMatch[1]);

    // NAIVE (leaks): registers a listener and never removes it if the client leaves
    // store.on('stock-changed', (changedId, onHand) => {
    //   if (changedId === id) sendJson(res, 200, { id, onHand });
    // });

    // FIXED:
    const listener = (changedId: number, onHand: number): void => {
      if (changedId !== id) return;
      store.off('stock-changed', listener);
      sendJson(res, 200, { id, onHand });
    };
    store.on('stock-changed', listener);
    res.on('close', () => store.off('stock-changed', listener)); // client gone or response finished
    return;
  }

  if (stockMatch && req.method === 'POST') {
    try {
      const body = (await readJson(req)) as { delta?: unknown } | undefined;
      if (typeof body?.delta !== 'number' || !Number.isInteger(body.delta)) {
        return sendJson(res, 422, { error: 'delta must be an integer' });
      }
      const item = store.adjustStock(Number(stockMatch[1]), body.delta);
      return item ? sendJson(res, 200, { id: item.id, onHand: item.onHand }) : sendJson(res, 404, { error: 'not found' });
    } catch (err) {
      if (err instanceof InsufficientStockError) return sendJson(res, 409, { error: err.message });
      if (err instanceof SyntaxError) return sendJson(res, 400, { error: 'invalid JSON' });
      throw err;
    }
  }

  sendJson(res, 404, { error: 'not found' });
});

server.listen(3000, () => console.log('listening on :3000'));
```

Why the fix works. `res.on('close')` fires when the underlying connection closes **or** after the response has finished, so cleanup always runs. `off` of a listener that was already removed is harmless. The listener also removes itself right after it answers, so a client that reuses the connection does not leave listeners behind.

Why `store.on('error', …)`: an emitter without an `'error'` listener turns any emitted error into an uncaught exception. The store never emits `'error'` today, but the habit costs one line, and a later change (for example a persistence failure) will not crash the process.

One more bug to avoid: `await readJson` inside an `async` request handler means a rejected promise is not caught by `http` (Node does not handle rejections from `createServer` callbacks). The `try`/`catch` is not optional here; Express 5 fixes this for you (Day 24).

</details>

## Pitfalls

- **No `'error'` listener on a request, socket or stream you create.** The first network hiccup crashes the process.
- **Listener per request on a long-lived emitter, never removed.** The leak above. Look for `.on(` inside request handlers.
- **Raising `setMaxListeners` to silence the warning.** That hides the leak; find the cause.
- **Assuming `emit` is asynchronous.** Listeners run immediately and in line, so a slow listener slows the emitter's caller, and a throwing listener stops the rest.
- **`async` listeners without error handling.** A rejection is unhandled and (by default) fatal.
- **Emitting events in a constructor.** Nobody had the chance to listen yet. Defer with `queueMicrotask` or `process.nextTick`.
- **Removing a listener with a different function instance.** `off('x', () => …)` does nothing, because it is not the same function. Keep a reference.
- **Treating emitters as a message bus between services.** They only work inside one process.

## Interview corner

**1. [J] What is an EventEmitter, and is `emit` synchronous?**
An object that maps event names to listener functions. `on` registers a listener, `emit` calls all listeners for that name, in registration order, passing the arguments. `emit` is synchronous: the listeners run inside the `emit` call before it returns.
*Follow-up: what happens if a listener throws?* The exception propagates out of `emit` to the caller and the remaining listeners do not run.

**2. [J] What happens when an emitter emits `'error'` and nobody listens?**
Node throws the error. If nothing catches it, it becomes an uncaught exception and the process exits. So any emitter that can fail (sockets, requests, streams, child processes) needs an `'error'` handler.
*Follow-up: how do you wait for an event and also get errors?* `await events.once(emitter, 'name')` rejects if the emitter emits `'error'` first.

**3. [J] What is `MaxListenersExceededWarning`?**
Node warns when more than 10 listeners are added to one event on one emitter, because that usually means listeners are being added repeatedly without removal, a leak. The right response is to find and fix the cleanup, not to raise the limit.
*Follow-up: when is raising the limit legitimate?* When the design really has many independent subscribers on one emitter, for example many streams piping from a single source. Set it on that emitter, with a comment.

**4. [M] A long-poll endpoint registers a listener on a shared emitter. What can go wrong and how do you fix it?**
If the client disconnects before the event, the listener stays registered and holds the response object, so memory grows and later events call listeners that write to dead connections. Fix: remove the listener on the response's `close` event, and use a one-shot listener that removes itself after answering. Better, keep a registry of waiters keyed by id so one listener serves many requests.
*Follow-up: how would you verify the fix?* Check `emitter.listenerCount(event)` after aborting clients (as in today's lab), and add an automated test that does the same.

**5. [M] How do `once()` from `node:events` and `emitter.once()` differ?**
`emitter.once(name, fn)` is a callback registered for the next occurrence. `events.once(emitter, name)` returns a promise that resolves with the array of event arguments, rejects if `'error'` is emitted first, and can be cancelled with an `AbortSignal`, so it composes with `await` and timeouts.
*Follow-up: how would you add a timeout?* Pass `{ signal: AbortSignal.timeout(5000) }`; the promise rejects with an `AbortError` when the time passes.

**6. [M] Why are `async` listeners dangerous, and what is `captureRejections`?**
`emit` does not await listener return values. If an async listener rejects, the promise rejection is unhandled, which can crash the process. With `new EventEmitter({ captureRejections: true })`, Node attaches a handler to promises returned by listeners and routes rejections to the `'error'` event (or a `Symbol.for('nodejs.rejection')` handler), where you can deal with them.
*Follow-up: would you rely on it?* I prefer explicit `try`/`catch` inside async listeners, and anything important goes to a queue, not an in-process listener.

**7. [S] When is an in-process EventEmitter the wrong tool in a service that runs several instances?**
When the subscriber may live in another process: a second instance or a worker will never see the event, and a restart loses unhandled events. For fan-out across instances I use Redis pub/sub for best-effort notifications (such as pushing live updates), or a queue or broker with persistence and acknowledgements for work that must not be lost. In-process emitters remain fine for decoupling inside one process, such as lifecycle hooks and metrics.
*Follow-up: how would you make the order-confirmation email reliable?* Write the order and an outbox row in one transaction, then have a worker deliver from the outbox with retries; never trigger the email from an in-memory emitter alone (Day 123).

**8. [S] You find a service whose memory grows 50 MB per hour and `process.listenerCount` or an emitter's count increases steadily. How do you find the leak?**
Take heap snapshots a few minutes apart and compare retained objects (Day 96); look for arrays of closures held by an emitter. In code, search for `.on(` calls inside request handlers, per-connection or per-job paths. Run with `--trace-warnings` to see the stack of the 11th registration. Fix by adding the missing `off`/`once`/abort handling, and add a regression test that asserts `listenerCount` returns to baseline after many requests.
*Follow-up: how can you detect this class of bug before production?* A soak test that exercises connect/disconnect cycles and asserts listener counts and heap size, plus a lint rule or code review checklist for listeners registered inside handlers.

## In a real codebase

Every outgoing HTTP call in this repository goes through [src/lib/http-get.ts](../../../../src/lib/http-get.ts), which is a clean example of today's `'error'` rule. It creates a request with `transport.request(...)`, which returns an `http.ClientRequest`, an emitter. The code registers `request.on('error', reject)` and inside the response callback `response.on('error', reject)`, converting the emitter's failure events into a rejected promise. Without those two lines, a DNS failure or a reset connection would emit `'error'` with no listener and crash the process; with them, the caller gets a normal rejection that the retry and fallback logic around `httpGet` can handle. It also shows the other pattern from today: `response.on('data', chunk => chunks.push(chunk))` with `response.on('end', …)` to collect a body from an event stream. `src/lib/seba-client.ts` uses the same pairing for its own transport. [src/server.ts](../../../../src/server.ts) registers `process.on('SIGINT', …)` and `process.on('SIGTERM', …)`, using `process` as the emitter of signal events, which Day 11 covers.

## Further reading

- Node.js docs, Events: https://nodejs.org/api/events.html
- Node.js docs, `events.once`, `events.on`: https://nodejs.org/api/events.html#eventsonceemitter-name-options
- Node.js docs, Error handling and `captureRejections`: https://nodejs.org/api/events.html#capture-rejections-of-promises
