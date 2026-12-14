# Day 10: Streams

**Day 10 · Phase 0: The server runtime · Week 2 · Level: Junior to Mid**

## Goal

By the end of today you can:

- explain what streams are for, name the four kinds and give an example of each from Node's core;
- explain backpressure: how it arises, what `write()` returning `false` and `'drain'` mean, and why `pipeline()` handles it for you;
- build a `Transform`, and stream a large result to an HTTP client with constant memory and correct cleanup when the client leaves.

## Recall (10 min)

1. (Yesterday) Why must you decode a request body after joining the chunks, not chunk by chunk?
2. (Two days ago) How do you stop a listener leak in a long-poll handler?
3. (Nine days ago, Day 1) What does keep-alive save on the second request over the same connection?

<details>
<summary>Answers</summary>

1. A multi-byte UTF-8 character can be split across two chunks. Decoding each chunk alone turns the halves into replacement characters. Concatenate the buffers (or use a `StringDecoder`) and decode once.
2. Remove the listener when the response closes (`res.on('close', …)`), and use a one-shot listener that removes itself after answering.
3. The TCP handshake and the TLS handshake (setup round trips).

</details>

## Concept (25 min)

### The problem streams solve

Suppose a client asks for a 2 GB export. The naive handler reads the whole file (or builds the whole result) into memory, then sends it. That has three costs: memory proportional to the data (a few concurrent requests exhaust the process), latency (the first byte leaves only after the last is ready), and wasted work if the client disconnects midway.

A **stream** processes data **in pieces**, as it flows: read 64 KiB, send 64 KiB, read the next. Memory use is constant, the first byte leaves immediately, and work stops when the consumer stops. Streams are how Node moves bytes everywhere: files, network sockets, HTTP bodies, compression, child process pipes.

### Four kinds

| Kind | You... | Core examples |
| ---- | ------ | ------------- |
| **Readable** | read from it | `fs.createReadStream`, an HTTP **request** on the server (`req`), an HTTP response on the client, `process.stdin` |
| **Writable** | write to it | `fs.createWriteStream`, an HTTP **response** on the server (`res`), `process.stdout`, a request body on the client |
| **Duplex** | both, independently | `net.Socket` (TCP), a WebSocket |
| **Transform** | write in, read transformed out (a Duplex whose output depends on its input) | `zlib.createGzip()`, `crypto.createHash()`, parsers |

All streams are `EventEmitter`s (Day 8): they emit `data`, `end`, `error`, `close`, `drain`, `finish`. By default they work on `Buffer` (or string) chunks. In **object mode** the chunks are arbitrary JavaScript values (one object per chunk), which is how you stream database rows.

### Reading: the three ways

A Readable has an internal buffer filled from its source. You can consume it in three styles; **prefer the last**:

```ts
// 1. flowing mode with events (the old way)
readable.on('data', (chunk) => handle(chunk));
readable.on('end', () => done());

// 2. paused mode with 'readable' and read() (low-level)
readable.on('readable', () => { let chunk; while ((chunk = readable.read()) !== null) handle(chunk); });

// 3. async iteration (clean, handles errors and ends)
for await (const chunk of readable) handle(chunk);
```

Attaching a `data` listener switches the stream into flowing mode: it starts emitting data immediately, as fast as the source provides it, whether or not you can keep up. Async iteration pulls one chunk at a time, so it applies backpressure naturally, and an error in the stream becomes an exception in the loop.

### Backpressure

Backpressure is the mechanism that stops a fast producer from drowning a slow consumer. Without it, the producer keeps adding data to an in-memory queue until the process runs out of memory.

A concrete case: you read a file from a fast SSD (1 GB/s) and write it into an HTTP response to a client on a slow mobile connection (1 MB/s). The response's socket can send only 1 MB each second. If you keep calling `res.write(chunk)` regardless, Node queues the unsent data in memory: after a minute, about 1 GB is buffered.

The Writable's contract tells you what to do:

- Each Writable has a **`highWaterMark`**, a threshold for its internal buffer (16 KiB by default for byte streams, 16 objects in object mode).
- **`writable.write(chunk)` returns a boolean.** `true` means "the buffer is below the threshold, you may continue". `false` means "the buffer is full, **stop writing** until the `'drain'` event".
- When the buffer has emptied enough, the stream emits **`'drain'`**, and you resume.

```ts
function writeAll(out: Writable, chunks: Iterator<Buffer>): void {
  for (;;) {
    const next = chunks.next();
    if (next.done) return void out.end();
    if (!out.write(next.value)) {            // buffer full: pause the producer
      out.once('drain', () => writeAll(out, chunks));
      return;
    }
  }
}
```

The write call itself never fails when the buffer is full; it only returns `false`. Ignoring the return value is legal and is the cause of the "memory grows when clients are slow" bug.

The same applies in the other direction: a Readable pauses itself when its consumer cannot accept more.

### `pipe()` and why `pipeline()` replaces it

`readable.pipe(writable)` connects the two, calling `write`, pausing on `false` and resuming on `'drain'`. That handles backpressure but **not errors or cleanup**: if the destination errors or closes (a client disconnects), the source is **not destroyed**, so file descriptors and buffers leak. Chaining `.pipe().pipe()` leaves each link with its own unhandled error.

**`stream.pipeline`** does the same plumbing and also:

- forwards an error from any stream to the callback or rejected promise;
- **destroys all streams in the chain** when one fails or closes early, releasing resources;
- accepts async generator functions as steps.

```ts
import { pipeline } from 'node:stream/promises';
import { createReadStream, createWriteStream } from 'node:fs';
import { createGzip } from 'node:zlib';

await pipeline(
  createReadStream('big.log'),
  createGzip(),
  createWriteStream('big.log.gz'),
);                                   // resolves when everything is flushed, rejects on any error
```

Use `pipeline` from `node:stream/promises` whenever you connect streams. Do not use `.pipe()` in new code.

### Transform streams

A Transform receives chunks, may produce zero, one or many output chunks per input chunk, and can flush leftovers at the end. The classic example: splitting a byte stream into lines. Because chunk boundaries fall anywhere, you must carry a partial line over to the next chunk (and decode UTF-8 carefully, Day 9):

```ts
import { Transform, type TransformCallback } from 'node:stream';
import { StringDecoder } from 'node:string_decoder';

export class LineSplitter extends Transform {
  private readonly decoder = new StringDecoder('utf8');
  private rest = '';

  constructor() {
    super({ readableObjectMode: true });          // emits one string per line
  }

  override _transform(chunk: Buffer, _enc: BufferEncoding, done: TransformCallback): void {
    this.rest += this.decoder.write(chunk);
    const lines = this.rest.split('\n');
    this.rest = lines.pop() ?? '';                // the last piece may be an incomplete line
    for (const line of lines) this.push(line);
    done();
  }

  override _flush(done: TransformCallback): void {
    this.rest += this.decoder.end();
    if (this.rest.length > 0) this.push(this.rest);
    done();
  }
}
```

For simple cases, an **async generator** as a pipeline step is shorter and respects backpressure automatically, because `yield` waits until the consumer asks for more:

```ts
async function* toNdjson(source: AsyncIterable<unknown>): AsyncGenerator<string> {
  for await (const row of source) yield JSON.stringify(row) + '\n';
}
```

### Streams over HTTP

On a server, `req` is a Readable and `res` is a Writable. Streaming a response is `pipeline(source, res)`. Four points:

1. **Headers first.** Set `Content-Type` before the first write. The status line and headers go out with the first chunk. Without a `Content-Length`, Node uses chunked encoding (Day 3).
2. **After the first byte, the status code cannot change.** If the source fails halfway, you cannot send a 500; you can only destroy the connection so the client sees a truncated response. Validate everything you can *before* streaming starts, and design the format so truncation is detectable (a final record, a trailer).
3. **Client disconnects.** When the client goes away, `res` closes. `pipeline` sees the premature close, **destroys the source** (the database cursor, the file) and rejects with `ERR_STREAM_PREMATURE_CLOSE`. That rejection is normal for an aborted download; catch it and do not log it as an error.
4. **Backpressure is end-to-end**: the slow client slows `res`, which slows your source read, which slows the database cursor.

```ts
import http from 'node:http';
import { pipeline } from 'node:stream/promises';
import { createReadStream } from 'node:fs';

http.createServer(async (req, res) => {
  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  try {
    await pipeline(createReadStream('big.log'), res);
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code !== 'ERR_STREAM_PREMATURE_CLOSE') console.error(err);
  }
}).listen(3000);
```

### Web streams

Node also implements the web-standard `ReadableStream`, `WritableStream` and `TransformStream` (used by `fetch` response bodies). They are converted with `Readable.toWeb()` / `Readable.fromWeb()`. Node's classic streams remain the main API on servers; use the conversions at the edges.

## Code

### Backpressure, measured

`src/day10/backpressure.ts`:

```ts
import { Writable } from 'node:stream';

function makeSlowSink(): Writable {
  return new Writable({
    highWaterMark: 16 * 1024,
    write(_chunk, _enc, done) {
      setTimeout(done, 5); // the consumer needs 5 ms per chunk
    },
  });
}

async function run(respectBackpressure: boolean): Promise<void> {
  const sink = makeSlowSink();
  let peakBuffered = 0;
  let pauses = 0;
  const chunk = Buffer.alloc(4096);

  for (let i = 0; i < 1000; i++) {
    const ok = sink.write(chunk);
    peakBuffered = Math.max(peakBuffered, sink.writableLength);
    if (!ok && respectBackpressure) {
      pauses++;
      await new Promise<void>((resolve) => sink.once('drain', resolve));
    }
  }
  sink.end();
  await new Promise<void>((resolve) => sink.once('finish', resolve));
  console.log(
    `${respectBackpressure ? 'respecting' : 'ignoring  '} backpressure: peak buffered = ${peakBuffered} bytes, pauses = ${pauses}`,
  );
}

await run(false);
await run(true);
```

Run it:

```bash
npx tsx src/day10/backpressure.ts
```

Expected output (the pause count varies a little):

```text
ignoring   backpressure: peak buffered = 4096000 bytes, pauses = 0
respecting backpressure: peak buffered = 16384 bytes, pauses = 250
```

Ignoring the signal buffers about 4 MB for 4 MB of data (all of it); respecting it never holds more than the high-water mark. Scale 1000 chunks to a 2 GB export and the first number is 2 GB.

### `pipeline` with a Transform

`src/day10/lines.ts`:

```ts
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

import { LineSplitter } from './line-splitter.js';

const text = 'first line\nsecond line\nthe third, with Persian: سلام\nlast without newline';
// emit in small, arbitrary pieces, including one that splits a two-byte character
const bytes = Buffer.from(text);
const pieces = [bytes.subarray(0, 13), bytes.subarray(13, 49), bytes.subarray(49)]; // the cut at 49 falls inside the first Persian letter

const lines: string[] = [];
await pipeline(
  Readable.from(pieces, { objectMode: false }),
  new LineSplitter(),
  async function (source: AsyncIterable<string>) {
    for await (const line of source) lines.push(line);
  },
);
console.log(lines);
```

(Put `LineSplitter` from the Concept section in `src/day10/line-splitter.ts`.) Output:

```text
[ 'first line', 'second line', 'the third, with Persian: سلام', 'last without newline' ]
```

Whatever the piece boundaries, the lines come out whole, including the multi-byte characters.

## Build (20 min)

**Goal:** stream the product catalogue as newline-delimited JSON (NDJSON) with constant memory, and prove that an aborted client does not leak a stream.

**Steps**

1. In `src/product-store.ts` add `async *iterateAll(): AsyncGenerator<StockItem>`, which yields every product. For this exercise, add a `seed(count)` method that fills the store with `count` generated products (`SKU-000001`, ...). Start the server with `SEED=200000`.
2. Add `GET /products.ndjson` to `src/server.ts`. Use `pipeline(Readable.from(store.iterateAll()), async function* (source) { … yield JSON.stringify(item) + '\n' }, res)`. Set `Content-Type: application/x-ndjson`.
3. Make the generator `await` a macrotask (`setImmediate`) every 1000 items so that the server stays responsive for other requests (Day 4).
4. Track `activeStreams` (increment before `pipeline`, decrement in `finally`) and expose it, with `process.memoryUsage().rss`, on `GET /_debug/streams`.
5. Handle `ERR_STREAM_PREMATURE_CLOSE` quietly. Log any other error.

**Acceptance criteria**

```bash
SEED=200000 npm run dev &

curl -s localhost:3000/products.ndjson | head -n 2
# {"id":1,"sku":"SKU-000001",...}
# {"id":2,"sku":"SKU-000002",...}

curl -s localhost:3000/products.ndjson | wc -l
# 200000

curl -s localhost:3000/products.ndjson --limit-rate 200k --max-time 1 > /dev/null; sleep 0.5
curl -s localhost:3000/_debug/streams
# {"activeStreams":0,"rssMb":<small and stable>}

curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/health    # 200, fast, even during an export
```

Run the first `wc -l` while watching `rssMb` from another terminal: it should stay roughly flat, not grow with the number of rows.

<details>
<summary>Solution</summary>

Additions to `src/product-store.ts`:

```ts
  seed(count: number): void {
    for (let id = 3; id < 3 + count; id++) {
      this.items.set(id, { id, sku: `SKU-${String(id).padStart(6, '0')}`, name: `Product ${id}`, onHand: id % 50 });
    }
  }

  async *iterateAll(): AsyncGenerator<StockItem> {
    let n = 0;
    for (const item of this.items.values()) {
      yield item;
      if (++n % 1000 === 0) await new Promise<void>((resolve) => setImmediate(resolve)); // let other requests in
    }
  }
```

Additions to `src/server.ts`:

```ts
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

let activeStreams = 0;
if (process.env.SEED) store.seed(Number(process.env.SEED));

async function* toNdjson(source: AsyncIterable<unknown>): AsyncGenerator<string> {
  for await (const row of source) yield JSON.stringify(row) + '\n';
}

// inside the request handler:
if (url.pathname === '/products.ndjson' && req.method === 'GET') {
  res.setHeader('Content-Type', 'application/x-ndjson; charset=utf-8');
  activeStreams++;
  try {
    await pipeline(Readable.from(store.iterateAll()), toNdjson, res);
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code !== 'ERR_STREAM_PREMATURE_CLOSE') console.error('export failed', err);
  } finally {
    activeStreams--;
  }
  return;
}

if (url.pathname === '/_debug/streams') {
  return sendJson(res, 200, { activeStreams, rssMb: Math.round(process.memoryUsage().rss / 1024 / 1024) });
}
```

`Readable.from(asyncGenerator)` creates an object-mode Readable that pulls from the generator only as fast as `pipeline` consumes, so a slow client slows the iteration: end-to-end backpressure with no extra code. If the client disconnects, `res` closes, `pipeline` destroys the Readable, which calls `return()` on the generator, so its `finally` blocks run: that is how a database cursor would be closed too.

</details>

## Pitfalls

- **`readFile` for large or user-sized data.** Memory proportional to file size. Stream it.
- **Ignoring the `write()` return value.** The memory bug that only appears with slow clients.
- **`.pipe()` without error handling.** An error or an early close leaves the source open: leaked file descriptors, leaked database cursors.
- **A `data` listener on a stream you also iterate.** Mixing consumption styles produces lost or duplicated chunks.
- **Writing after `end()`.** `ERR_STREAM_WRITE_AFTER_END`. Typical in code that responds from two branches.
- **Changing the status after streaming began.** Impossible; check preconditions first and make truncation detectable.
- **Not handling client aborts.** Expensive work (queries, compression) continues for a client that left; `pipeline` plus a cancellable source stops it.
- **A synchronous `for` loop that writes thousands of chunks.** Even with backpressure, a long synchronous stretch starves the loop; yield between batches.
- **Object-mode confusion.** Piping object-mode output straight into a byte stream throws `ERR_INVALID_ARG_TYPE`. Add a Transform that serializes (as `toNdjson` does).
- **Lines split by chunk boundaries.** Parsing each chunk as a complete line or JSON document works in tests and fails in production. Carry the remainder.

## Interview corner

**1. [J] What are streams and why use them?**
An abstraction for processing data piece by piece instead of all at once. They keep memory constant for large data, start producing output early, and let work stop when the consumer stops. Node's four types are Readable, Writable, Duplex and Transform; HTTP requests and responses, files, sockets and compression are streams.
*Follow-up: give an example where not streaming is a bug.* Reading a user-uploaded 1 GB file with `readFile` and then sending it back: memory grows with file size and a few concurrent requests crash the process.

**2. [J] What is backpressure?**
A feedback signal from a slow consumer to a fast producer so the producer slows down. In Node, `write()` returns `false` when the writable's buffer passes its `highWaterMark`; the producer should pause until `'drain'`. `pipe` and `pipeline` do this automatically.
*Follow-up: what happens if you ignore it?* Data queues in memory until the consumer catches up; with a slow client and a large source, that means large memory growth and possibly an out-of-memory crash.

**3. [J] What is the difference between `fs.readFile` and `fs.createReadStream`?**
`readFile` loads the entire file into one buffer, and calls back when it is all read. `createReadStream` reads it in chunks (64 KiB by default) so you can process or forward each chunk. Use `readFile` for small files (config), streams for large or unbounded data.
*Follow-up: how do you send a file as an HTTP response?* `pipeline(createReadStream(path), res)` with a `Content-Type`, and handle errors such as a missing file *before* streaming so you can still send a 404.

**4. [M] Why is `pipeline` preferred over `pipe`?**
`pipe` connects streams and handles backpressure but not error propagation or cleanup: if one stream errors or closes, the others stay open, leaking file descriptors and memory. `pipeline` forwards errors, destroys every stream in the chain on failure or premature close, and gives a callback or promise for completion. It also accepts async generators.
*Follow-up: what error do you see when a client aborts a download?* `ERR_STREAM_PREMATURE_CLOSE`; it is expected, and I catch and ignore it (perhaps count it in a metric).

**5. [M] How would you stream a large database result as CSV or NDJSON over HTTP?**
Use a cursor or keyset-paginated batches, wrap it as an async generator or Readable in object mode, transform each row to a line, and `pipeline` it into the response with the content type and `Content-Disposition` set before the first byte. Validate input and permissions before streaming starts because the status line is sent with the first chunk. If the database fails midway, destroy the connection so the client sees truncation, and make truncation detectable (for example a final summary line). Cancel the query when the client disconnects.
*Follow-up: what is the downside versus a buffered response?* No total length for progress bars, errors after the first byte cannot change the status, and long streams hold a database connection (pool slot) for their whole duration.

**6. [M] What is object mode?**
Streams normally carry buffers or strings; in object mode each chunk is any JavaScript value, and `highWaterMark` counts objects (16 by default) rather than bytes. It is used to stream rows or parsed records between steps. A Transform can have different modes on each side, for example reading bytes and emitting objects (`readableObjectMode: true`).
*Follow-up: how do you write objects to `res`?* Not directly; convert them to bytes first, for example with a Transform or generator step that serializes to NDJSON.

**7. [S] A streaming export endpoint causes the database pool to run dry under load. What is happening and what are your options?**
Each stream holds a pooled connection for as long as the client takes to download, and slow clients make that long: a handful of slow downloads occupy the whole pool and all other requests wait. Options: read the data in short, separate keyset batches that release the connection between them; export from a read replica with its own pool; limit concurrent exports with a semaphore; cap the rate and duration; or generate the file asynchronously in a worker to object storage and give the client a download link, so the database work is decoupled from client speed.
*Follow-up: which would you choose first?* Batched keyset reads plus a concurrency limit, because they need no new infrastructure; I move to async file generation when exports are large or frequent.

**8. [S] Explain how backpressure propagates through `pipeline(source, transform, res)` and where it can break.**
A slow client fills the socket's send buffer, so `res.write` returns `false`; the pipeline stops pulling from the transform; the transform's readable buffer reaches its high-water mark and it stops reading from its writable buffer, which makes the source's `write` to it return `false`, so the source stops reading. It breaks when a step buffers unboundedly (collecting all rows before output, `Buffer.concat` of all chunks), when code writes with `res.write` in a loop that ignores the return value, when a step performs unbounded parallel work (`Promise.all` over many rows), or when compression or serialization buffers a very large internal queue. I check memory (`writableLength`, RSS) while testing with a throttled client (`curl --limit-rate`).
*Follow-up: how do you test it?* Run the endpoint with a rate-limited client and assert that RSS and `writableLength` stay bounded while the transfer progresses.

## In a real codebase

This repository does not use Node streams in its HTTP layer, and the contrast is instructive. The CSV exports are built whole and then sent: for example `exportFunds` in [src/modules/analytics-funds/analytics-funds.controller.ts](../../../../src/modules/analytics-funds/analytics-funds.controller.ts) awaits the service for `{ filename, csv }`, sets `Content-Type` and `Content-Disposition`, and calls `res.send(csv)`. That is the right choice for its data: the funds table and the broker exports are bounded (the broker history export is described in CLAUDE.md as about 5.9 MB), they must be consistent snapshots computed from memoized in-process data, and a buffered response has an exact `Content-Length` and a real status code if computation fails. The cost is visible in the same notes: serializing the largest export is one synchronous step that stalls the event loop for up to roughly 0.2 s, which is the problem streaming with backpressure (or chunked serialization with `yielder()`) avoids. When an export grows beyond what you are willing to hold in memory, or when rows come from a database cursor, it should move to the `pipeline(Readable.from(...), transform, res)` shape you built today; the lab does exactly that on Day 55.

## Further reading

- Node.js docs, Stream: https://nodejs.org/api/stream.html
- Node.js guide, "Backpressuring in Streams": https://nodejs.org/en/learn/modules/backpressuring-in-streams
- Node.js docs, `stream/promises` `pipeline`: https://nodejs.org/api/stream.html#streampipelinestreams-callback
