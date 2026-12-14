# Day 97: Streaming responses, HTTP backpressure and compression trade-offs

**Day 97 · Phase 5: Performance and scale · Week 14 · Level: Senior**

## Goal

By the end of today you can:

- follow a response from `res.write()` to the client's socket through **every buffer on the way**, and show with numbers why a slow client cannot grow your memory when the stream is wired with `pipeline`, and why it can when it is not;
- choose a **write size** and a **compression policy** (what to compress, where, which codec and level) from measurements instead of defaults;
- stream *and* compress without losing live delivery, and say what the `compression` middleware does and does **not** compress.

## Recall (10 min)

1. (Day 96) How do you tell a memory leak from normal heap growth?
2. (Day 90) Which memory number does a container limit count, the V8 heap or the whole process? What exit code does the kernel's out-of-memory kill give, and can your code handle it?
3. (Day 67) Which Node server timeouts protect you from a client that sends a request slowly? Do they say anything about a client that *reads* the response slowly?

<details>
<summary>Answers</summary>

1. Read `heapUsed` after a forced garbage collection, across repeated rounds of the same load. A leak is a staircase (the post-GC floor rises every round); a plateau, or a sawtooth with a flat floor, is normal because V8 collects only when it has to.
2. The whole process (resident set size: heap, buffers, native memory, code). The kernel kills it with SIGKILL, exit code 137 (128 + 9); no JavaScript handler runs. (Day 90's explanation; it was not executed on Windows.)
3. `headersTimeout` (60 s by default) and `requestTimeout` (300 s) bound how long the server waits for the *request*. They say nothing about the response: a client that starts a download and then reads slowly is not covered. The section "Slow readers" below shows what does cover it.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0, `compression` 1.8.2, body-parser 2.4.0, autocannon 9.0.0, with the load generator on the same machine. Loopback has no real latency or bandwidth limit, so the CPU and memory figures are meaningful and the transfer-time effects are computed, not measured. The shapes matter, not the digits.

### A response is a chain of buffers

`res.write(chunk)` sends nothing by itself. The bytes enter a chain of queues, each with a size and a rule:

```text
your source (DB rows, a file, a generator)      you decide how much to produce at a time
   ▼
res (a Writable)          buffer with highWaterMark 16 KiB     ← write() returns false above it
   ▼
[ compression stream ]    only if the compression middleware wraps res; zlib has its own state
   ▼
the socket (a Writable)   16 KiB highWaterMark, then libuv's write queue
   ▼
kernel send buffer ──TCP──► kernel receive buffer of the client ──► the client reads
```

The kernel buffers are not yours, which is why the first megabytes always "work", even for a client that is not reading. When the client's receive buffer is full the TCP window closes, the kernel stops accepting bytes, the queues above fill and `res.write()` returns `false`. **From then on your process is the only place the rest of the data can wait.** Whether it waits in a small bounded buffer or in an ever-growing heap is decided by your code. Node 22.20 printed 16,384 for `getDefaultHighWaterMark(false)`, `res.writableHighWaterMark` and `socket.writableHighWaterMark` (`fs.createReadStream` uses 65,536). `> Verify:` newer Node majors raised the default stream mark to 64 KiB; this course states 22. A 10-byte `write` returned `true`; a 200 KB `write` returned `false` with `res.writableLength` 200,127 and `writableNeedDrain` `true`, then `'drain'` fired when the queue emptied.

### Experiment 1: a slow client, with and without backpressure

I streamed a 307 MB CSV from an async generator (one "database call" per 1,000 rows) to a client reading about 1 MB/s through a paused socket.

```text
producer                           client had read   server heapUsed   rss      producer finished after
naive loop of res.write()              5.7 MB            258 MB        379 MB    816 ms (all 307 MB, in memory)
pipeline(Readable.from(gen), res)      5.7 MB             10 MB         62 MB    never (6 MB produced)
```

The naive version produced the **whole export in 0.8 s** and parked 307 MB in the heap for a client that had taken 6 MB. The `pipeline` version produced about 1 MB more than the client had read: `Readable.from` pulls the next item only when the response has room, so **the slow client throttles the database reads**. When the client left, `pipeline` destroyed the source and no more queries ran (Day 55).

At scale, 200 clients each reading 100 KB/s through `pipeline`: idle RSS 59 MB, with the 200 downloads open 270 to 290 MB, about **1 MB per slow connection** with 1,000-row (about 100 KB) batches, and 0.3 to 0.4 MB (RSS 116 to 135 MB) with 100-row batches. `/debug/mem` still answered in 2 to 5 ms. So memory per slow client is **bounded and proportional to your chunk size**, not to the file size. Backpressure protects memory, not the **pool**: with a database cursor every slow client also pins a connection (Day 55).

### Experiment 2: how much to write at a time

Day 55's handler gives `Readable.from(source)` one CSV line per chunk, so every row becomes its own `res.write()` and its own chunked-encoding frame. I streamed 1,000,000 rows (101 MB) to `curl -o NUL`, recording the server's CPU (`process.cpuUsage()`). The generator awaits once per 2,000 rows, standing in for a keyset query.

```text
chunk written to res    time        server CPU     |  with gzip: time     server CPU    wire
one row (~100 B)        1.1-1.4 s   1.2-1.4 s      |             13.2-14.5 s  13.8-14.5 s   27.6 MB
4 KiB                   0.34 s      407 ms         |             2.01 s       2.3 s
16 KiB                  0.28 s      265 ms         |             1.82 s       2.0 s
64 KiB                  0.20 s      200-220 ms     |             1.72 s       1.9 s
1 MiB                   0.29 s      296 ms         |             1.75 s       1.8 s
```

(Three runs for the per-row and 64 KiB rows, one for the rest.) Per-row writes cost **6 times** the CPU of 64 KiB writes, and with gzip **8 times** the time, because each tiny write is dispatched to the zlib thread pool on its own. The curve is flat from 16 KiB to 1 MiB: **batch rows into 16 to 64 KiB chunks before they reach `res`** (the `chunked()` generator in the Code section). Bigger chunks only raise per-connection memory (experiment 1).

### Compression: bytes saved, CPU spent, latency added

The client sends `Accept-Encoding: gzip, br`; the server picks one, sets `Content-Encoding` and `Vary: Accept-Encoding`, and drops `Content-Length` (the compressed size is unknown, so the body goes out chunked).

**Experiment 3a: codecs** on seeded, non-repetitive stock-movement data (one-shot `zlib`, median of many runs):

```text
payload                      codec                           size       ratio   compress    MB/s
JSON, 2,000 rows (360 KiB)   gzip 1                          80.0 KiB   22%     1.7 ms      207
                             gzip 6                          70.1 KiB   20%     3.8 ms      93
                             gzip 9                          68.8 KiB   19%     8.5 ms      42
                             brotli q4 (compression's pick)  52.1 KiB   14%     2.0 ms      179
                             brotli q11 (Node's default)     41.8 KiB   12%     340 ms      1
CSV, 100,000 rows (10.2 MiB) gzip 1                          3.03 MiB   30%     76 ms       134
                             gzip 6                          2.77 MiB   27%     144 ms      70
                             gzip 9                          2.74 MiB   27%     226 ms      45
                             brotli q4                       1.72 MiB   17%     90 ms       112
                             brotli q11                      1.49 MiB   15%     12,249 ms   1
```

1. **The gain is in the first levels.** gzip 6 to 9 shaves 1 to 2% off the size for 1.6 to 2.2 times the time; gzip 1 to 6 gains 9 to 12% for about twice the time.
2. **Brotli's default quality is a trap.** `zlib.createBrotliCompress()` with no parameters uses quality **11**: 340 ms for 360 KiB and **12 s for a 10 MB export**. It is meant for compress-once build steps. The `compression` package pins quality **4** (I read its source), and on the two larger payloads q4 was both faster and smaller than gzip 6 (the same speed ranking appeared in the load test below). Brotli's window is larger (up to 4 MiB against gzip's 32 KiB), and my data has 300 UUIDs that repeat, so the *size* advantage is data-dependent. The streamed CSV with q4 came out at 19.6% against 17.0% for the one-shot call, which also had a size hint; I did not isolate which difference matters.
3. **Tiny bodies are not worth it:** a 9 KiB JSON page went to 2.3 KiB in 0.06 ms (fine), but a 300-byte body saves almost nothing. The middleware's `threshold` (default 1 KiB) exists for that.

**Experiment 3b: the effect on a running server.** A 360 KiB JSON body (pre-built, `etag` off), 32 connections for 8 s, and a second process probing `/health` 50 times a second. Two full runs; req/s differed by under 5% between them, p99 columns by up to 14%.

```text
scenario                           req/s   p99 ms   wire MB/s   /health p99
no compression                     2,912     21      1,024        17 ms
compression() gzip 6                 770     69         53         4 ms
compression({level: 1})              802     65         63         2 ms
compression() brotli (q4)          1,079     42         55         3 ms
gzipSync inside the handler          212    195         15       181 ms (max 241)
pre-compressed gzip, cached        1,072     38         74         1 ms
pre-compressed brotli q11, cached  1,822     27         75         2 ms
```

- Compression cut throughput about 4 times on loopback, where bytes are free. On a real link it reverses: 360 KiB at 1 MB/s is 360 ms, 70 KiB is 70 ms, and gzip's 3.8 ms is noise. **Compress when the wire is the slow part**, not when you are CPU-bound on a free link. (The plain route is also the one that slowed `/health` to 17 ms: pushing 1 GB/s through sockets keeps the loop busy.)
- Asynchronous zlib runs on the **libuv thread pool** (Day 4), so other routes stayed fast. The **synchronous** call is the disaster: `gzipSync` in the handler gave `/health` a p50 of 74 ms and p99 of 181 ms (Day 93). The pool has 4 threads shared with `fs`, `crypto` and DNS; compression competes with password hashing for them.
- **Pre-compress and cache** what rarely changes: paying quality 11 once made brotli the fastest row. It needs `Vary: Accept-Encoding`, one cached variant per encoding and an invalidation rule (Day 51).
- Compression costs **memory**: 500 live gzip streams held about **226 KB each** (RSS +110 MB, but `external` only +5 MB, so `heapUsed` does not show it; Day 96). 1,000 slow compressed downloads are 226 MB outside the heap. I did not measure Brotli's per-stream memory.

**Where to compress.** For a busy public API, **at the edge**: the proxy or CDN compresses, Node sends plain bytes over a fast local link, the proxy caches the variants, and one configuration serves every service. Compress in Node when nothing sits in front, when you need per-route control, or for responses you pre-compress yourself. `> Verify:` your proxy's defaults (nginx has `gzip` off by default and compresses only the types in `gzip_types`).

### Experiment 4: what the `compression` middleware does *not* do

1. **It decides by `Content-Type` through the `compressible` module** (2.0.18, mime-db 1.54.0). `application/json`, `text/csv`, `text/plain`, `text/event-stream`, `application/xml` and `image/svg+xml` are compressible; `application/octet-stream` counts as compressible too; `application/zip`, `application/gzip`, `application/pdf` and `image/png` do not. **`application/x-ndjson`, `application/ndjson` and `application/jsonl` are unknown** (the answer is `undefined`), so `compression({ threshold: 0 })` sent my NDJSON stream uncompressed: 5,552 bytes, no `Content-Encoding`. Write a `filter` for types that matter to you.
2. **It buffers a stream until zlib emits.** One 190-byte row every 100 ms for 3 s:

   ```text
   no compression                         30 chunks  5,552 B   a row every ~110 ms
   gzip, no flush                          2 chunks  1,537 B   a 10 B header at 9 ms, EVERYTHING else at 3,295 ms
   gzip + res.flush() per row             32 chunks  4,704 B   a row every ~110 ms, 85% of the raw size
   brotli + res.flush() per row           31 chunks  2,213 B   a row every ~110 ms, 40% of the raw size
   ```

   `text/event-stream` is compressed **by default**: three events 50 ms apart arrived together, in one 308-byte chunk at 195 ms. For event streams skip compression in the `filter` (what Day 27's Build does) or flush after each event.
3. **`res.flush()` trades ratio for latency, so flush per batch, not per row.** On the 10 MiB export, flushing every 100 rows (about 10 KB) grew the output by 1% with gzip and 3% with Brotli q4; every 1,000 rows or less often cost nothing measurable.
4. **Backpressure survives compression.** `pipeline(source, res)` through `compression()` with a 1 MB/s reader: the source produced about 3.9 times what the client read (the compression ratio), RSS stayed at 67 MB, and the source stopped when the client left. The middleware forwards `drain` and pauses its zlib stream when `res.write` returns `false` (I read the code).

### Compressed requests, and slow readers

- **Request bodies can be compressed.** `express.json({ limit: '100kb' })` answered **413 `entity.too.large`** to a body that inflates to 50 MB (48 KB as gzip or deflate, 94 bytes as Brotli): the limit applies to the *decompressed* size. A body labelled `zstd` that was not zstd gave a 400 (`ZSTD_error_prefix_unknown`), so this body-parser evidently decodes zstd. Do not raise the limit for convenience.
- **Slow readers.** `server.timeout` (socket inactivity; `0`, off, by default) with 2000 ms and a 6 GB download: a client that stopped reading and one reading about 10 KB/s were both disconnected at **2.0 s**; clients reading 100 KB/s and 500 KB/s survived the 12-second test. It is a crude **minimum-progress guard**, not a total-time limit, and I did not derive its exact threshold (it depends on write sizes and buffers). `pipeline` rejected with `ERR_STREAM_PREMATURE_CLOSE`, the normal "client left" signal. Add your own maximum duration per download.

### Streaming costs, and a proxy that can undo it

- The status line is fixed after the first chunk, so an error becomes a truncated chunked response (Day 55); validate, authorize and run the first query *before* the first write. A chunked body ends with an explicit final chunk, so truncation is detectable. For files of known size, prefer `Content-Length` and `Range` (Day 87).
- **A reverse proxy may buffer your stream.** nginx buffers upstream responses by default and honours the response header `X-Accel-Buffering: no` (or `proxy_buffering off`). `> Verify:` for your proxy and version. If "live" output arrives in lumps in production but not locally, check this and compression first.
- HTTP/2 and HTTP/3 have no chunked encoding (frames carry lengths) and use per-stream flow control; the rules above (write size, backpressure, flushing) do not change.

### A decision rule

1. Text-like body over about 1 KiB and a slow or metered client? Compress; otherwise don't. Already compressed (images, archives, PDFs)? Never.
2. Proxy or CDN in front? Compress there. Otherwise gzip level 1 to 6 or Brotli quality 4, never `brotliCompress`'s default.
3. Same body for many requests? Compress once at a high level and cache each variant.
4. Streamed? Batch to 16 to 64 KiB, use `pipeline`, skip compression for event streams, flush per batch only if live delivery matters.
5. Always `Vary: Accept-Encoding`, no `*Sync` calls in a request path, a limit on the way in.

## Code (20 min)

### Slow-client harness: producer, batching and memory

```ts
// server.ts: the two ways to produce the same CSV. Run: node --expose-gc server.ts
import express from 'express';
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';
import { setImmediate as tick } from 'node:timers/promises';

const app = express();
const ROWS = Number(process.env.ROWS ?? 3_000_000);
const line = (i: number) => `${i},SKU-${i % 5000},receipt,${i % 17},2026-12-01T10:00:00Z,user-${i % 300}\n`;

// one "database call" per 1,000 rows, yielding a batch of lines
async function* batchesOfLines(): AsyncGenerator<string> {
  for (let i = 0; i < ROWS; i += 1000) {
    await tick();
    let chunk = '';
    for (let j = i; j < Math.min(i + 1000, ROWS); j++) chunk += line(j);
    yield chunk;
  }
}

// WRONG: ignores the return value of res.write(); the slow client's data piles up in memory
app.get('/naive', async (_req, res) => {
  res.type('text/csv');
  for await (const chunk of batchesOfLines()) res.write(chunk);
  res.end();
});

// RIGHT: pipeline pauses the source while res has no room, and destroys it when the client leaves
app.get('/safe', async (_req, res) => {
  res.type('text/csv');
  try {
    await pipeline(Readable.from(batchesOfLines(), { objectMode: false }), res);
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code !== 'ERR_STREAM_PREMATURE_CLOSE') throw err;   // the client left: normal
  }
});

app.get('/debug/mem', (_req, res) => {
  const m = process.memoryUsage();
  const mb = (n: number) => Math.round(n / 1048576);
  res.json({ rss: mb(m.rss), heapUsed: mb(m.heapUsed), external: mb(m.external) });
});

app.listen(3101, () => console.log('listening on 3101'));
```

```ts
// slow-client.ts <path> <kBps> <seconds>: opens one download and reads it slowly through a raw socket
import net from 'node:net';

const [, , path = '/naive', kbpsArg = '1024', secondsArg = '8'] = process.argv;
const kbps = Number(kbpsArg);
const seconds = Number(secondsArg);

const sock = net.connect(3101, '127.0.0.1', () => {
  sock.write(`GET ${path} HTTP/1.1\r\nHost: x\r\nConnection: close\r\n\r\n`);
});
sock.on('readable', () => {});            // a 'readable' listener keeps the socket in paused mode: we pull by hand
sock.on('error', () => {});

let got = 0;
const reader = setInterval(() => {         // 20 reads a second of kBps/20 KiB each
  const chunk = sock.read(Math.round((kbps * 1024) / 20));
  if (chunk) got += chunk.length;
}, 50);

const started = Date.now();
const poll = setInterval(async () => {
  const mem = await (await fetch('http://127.0.0.1:3101/debug/mem')).json();
  console.log(`t=${((Date.now() - started) / 1000).toFixed(1)}s client read ${(got / 1048576).toFixed(1)} MB | server`, mem);
}, 1000);

setTimeout(() => { clearInterval(reader); clearInterval(poll); sock.destroy(); process.exit(0); }, seconds * 1000);
```

Run in two terminals. On Git Bash for Windows put `MSYS_NO_PATHCONV=1` in front of the client command, or `/naive` is rewritten into a Windows path (as on Day 92):

```bash
node --expose-gc server.ts
node slow-client.ts /naive 1024 8
node slow-client.ts /safe 1024 8
```

Expected shape (my run with this exact code; yours will differ in size, not in shape): for `/naive`, `heapUsed` jumps to 165 MB and `rss` to 324 MB within a second and stays there while the client has read 3 MB; for `/safe`, `heapUsed` stays at 12 to 14 MB and `rss` near 60 MB for the whole run (idle: 11 and 59). The lines here are shorter than in the 307 MB experiment above, so the naive heap is smaller.

### Batching rows into chunks

```ts
// src/lib/stream-chunks.ts: group small string pieces into chunks of about `bytes` characters before they reach the response
export async function* chunked(source: AsyncIterable<string>, bytes = 32 * 1024): AsyncGenerator<string> {
  let buffer = '';
  for await (const piece of source) {
    buffer += piece;
    if (buffer.length >= bytes) {
      yield buffer;
      buffer = '';
    }
  }
  if (buffer) yield buffer;                // the tail
}
```

### One place that decides what is compressed

```ts
// src/middlewares/compress.ts
import compression from 'compression';
import type { Request, Response } from 'express';

const STREAM_TYPES = /(?:^|\/)(?:x-)?(?:ndjson|jsonlines|jsonl)\b/i;   // known to us, unknown to the `compressible` module

export function compress(threshold: number) {
  return compression({
    threshold,                                       // bytes; below this the body is sent as is
    filter: (req: Request, res: Response) => {
      if (req.headers['x-no-compression']) return false;
      const type = String(res.getHeader('Content-Type') ?? '');
      if (type.startsWith('text/event-stream')) return false;     // live events must not be held back by the compressor
      if (STREAM_TYPES.test(type)) return true;                   // ndjson is not in the default table
      return compression.filter(req, res);
    },
    // Brotli's quality defaults to 4 in this package; keep it unless you measured something better.
    // level: 1 would trade about 10% of the size for about half the gzip CPU (see the table).
  });
}
```

### Pre-compress a hot response once

```ts
// src/lib/precompressed.ts: compress a rarely changing body once, serve the right variant per request
import zlib from 'node:zlib';
import type { Request, Response } from 'express';

export interface Variants { raw: Buffer; gzip: Buffer; br: Buffer; type: string }

export function precompress(body: string, type = 'application/json; charset=utf-8'): Variants {
  const raw = Buffer.from(body);
  return {
    raw,
    type,
    gzip: zlib.gzipSync(raw, { level: 9 }),                                                    // paid once, at startup or refresh
    br: zlib.brotliCompressSync(raw, { params: { [zlib.constants.BROTLI_PARAM_QUALITY]: 11 } }),
  };
}

export function sendVariant(req: Request, res: Response, v: Variants): void {
  res.type(v.type).set('Vary', 'Accept-Encoding');
  const best = req.acceptsEncodings('br', 'gzip', 'identity');      // Express parses Accept-Encoding, q values included
  if (best === 'br') { res.set('Content-Encoding', 'br').send(v.br); return; }
  if (best === 'gzip') { res.set('Content-Encoding', 'gzip').send(v.gzip); return; }
  res.send(v.raw);
}
```

Run the synchronous compression only at startup or on refresh, never per request. All of these files type-check with `tsc --strict` and `erasableSyntaxOnly`, and the server and the client run with Node's type stripping.

## Build (20 min)

**Goal:** make Stockroom's stock-movement export safe for slow clients and cheap to serve, and prove each decision with numbers.

**Steps**

1. Add `src/lib/stream-chunks.ts`. In the Day 55 handler (`exportMovements`) wrap the source: `Readable.from(chunked(csvChunks(...), 32 * 1024), { objectMode: false })`. The file must still start with the BOM and header (Day 55) and still be a valid CSV when rows are grouped.
2. Seed 1,000,000 stock movements (a script from Day 39/55; 200,000 is acceptable on a small machine). Measure **before** (one row per chunk) and **after** with `curl -s -o /dev/null -w '%{time_total} %{size_download}\n'`, plus the server CPU between two calls to a small `/_debug/cpu` route (`process.cpuUsage()` delta, non-production only, like Day 95).
3. **Slow-client test.** Copy `slow-client.ts`, point it at `/v1/reports/stock-movements.csv?from=...&to=...` and add an `Authorization` header to the raw request. Record `/_debug/mem` every second for 20 s with 1 client and with 50 clients (a shell loop with `&`). RSS should grow by well under 1 MB per slow client, and the database pool must not run dry (the pool gauge from Day 81, or `pg_stat_activity`).
4. Add `src/middlewares/compress.ts` and mount it after `helmet`/`cors` and before the routers (Day 27's order), with `COMPRESSION_THRESHOLD` from config. With curl, check that a small response is plain, that a large JSON list is `Content-Encoding: br` for `Accept-Encoding: br` and `gzip` for gzip, and that `Vary: Accept-Encoding` is present on both.
5. **The `.ndjson` check.** Day 27's acceptance line expected gzip for `/products.ndjson` with the default filter; that is wrong (the default filter does not know the type; Day 27 is corrected). Show with curl that it is not compressed without your `filter` and is compressed with it. (Use the path your products router exposes; after Day 34 it is under `/v1`.)
6. **Codec table on the real export.** `curl -s -H 'Accept-Encoding: gzip' -o /dev/null -w '%{size_download} %{time_total}\n'` for `gzip`, `br` and `identity`, on a 1,000-row and a 200,000-row range, plus server CPU. Write the **break-even link speed** for the 200,000-row export: the bandwidth below which the compressed download finishes sooner (bytes saved ÷ extra compression time).
7. **Compression must not break streaming.** Add a temporary route that writes one `text/csv` line every 200 ms and measure when the first line arrives with and without the middleware (as in experiment 4). Then `res.flush()` once per five lines and record the size cost.
8. Write `docs/perf/streaming.md`: the memory table of step 3, the chunk-size table of step 2, the codec table of step 6, the decision for each route type (JSON list, export, event stream, static report), and the alerts you would add (concurrent open downloads, p99 export duration, RSS against the container limit).

**Acceptance criteria**

```bash
# the export streams: first byte quickly, constant memory
curl -s -o /dev/null -w '%{time_starttransfer}\n' -H "Authorization: Bearer $MGR" "localhost:3000/v1/reports/stock-movements.csv?from=2026-01-01&to=2026-12-31"   # well under 1 s even for 1M rows
curl -s localhost:3000/_debug/mem | jq .rss        # before and after 50 slow readers: growth under 1 MB per client; record both
# compression policy
curl -si -H 'Accept-Encoding: br' "localhost:3000/v1/products?limit=500" | grep -i -E '^(content-encoding|vary)'    # br, Accept-Encoding
curl -si -H 'Accept-Encoding: gzip' localhost:3000/products.ndjson | grep -ci '^content-encoding: gzip'            # 1 with the compress() filter, 0 without
test -f docs/perf/streaming.md && grep -c "break-even" docs/perf/streaming.md                                       # at least 1
```

(On Day 108, when the SSE route exists, add the check that `curl -si -N --max-time 2 -H 'Accept-Encoding: gzip' localhost:3000/v1/stream/stock` shows no `Content-Encoding`.)

<details>
<summary>Solution notes</summary>

- **Why the chunk size matters twice.** Every `res.write()` is a call into the stream machinery, a chunked frame and, with compression, a dispatch to the thread pool. A million of them cost 1.2 to 1.4 s of CPU for 101 MB against 0.2 s with 64 KiB chunks; with gzip 14 s against 1.7 s. Memory per slow connection is roughly the chunk size times a small constant, so do not go past 64 KiB.
- **The "streamed" export that loads everything first.** If the handler builds an array of all rows and then writes it, the slow client costs nothing extra but the *export* still costs the whole table in memory. The generator must pull from a keyset loop (Day 55).
- **Step 3 sanity.** If RSS grows by tens of MB per slow client, check that you used `pipeline` (or `for await` with `await once(res, 'drain')`) and not a bare `res.write` loop, and check the chunk size.
- **Break-even.** For my 10.2 MiB CSV, gzip 6 saves 10.2 − 2.77 = 7.4 MiB for about 144 ms of CPU, so on any link slower than about 7.4 MiB ÷ 0.144 s ≈ 51 MiB/s (about 430 Mbit/s) the compressed download finishes sooner, provided the compressor keeps pace with the sender. Brotli q4 saved 8.5 MiB for 90 ms. Compute your own from your table; it depends on your data.
- **Event streams.** Skipping the compressor for `text/event-stream` in the filter is the cleanest fix. `Cache-Control: no-transform` also makes this middleware skip compression, but it has a wider meaning for caches and proxies; use it on purpose.
- **Event-loop check.** Run `lag-probe.ts` (Day 93) against the export while 20 clients download: `/health` p99 should stay under 50 ms. If not, look for synchronous work inside the generator (a large `JSON.stringify` or CSV building per row) and yield between batches (`yielder()` in this repository's `src/lib/event-loop.ts`).
- **Proxy.** Once an nginx is in front (Day 99), repeat step 7: if the lines arrive together, check `proxy_buffering` and `X-Accel-Buffering` (> Verify on your version).

</details>

## Pitfalls

- **Ignoring the return value of `res.write()`** (or a `for` loop that never awaits `drain`): fine in every test, a memory incident with the first slow client.
- **One write per row**: 6 to 8 times the CPU of 16 to 64 KiB writes, and far worse with compression.
- **`gzipSync` (or any `*Sync` call) in a handler**: it blocks the loop for every other request (`/health` p99 181 ms in my run).
- **`zlib.createBrotliCompress()` or `brotliCompressSync()` with no quality**: quality 11 is for compress-once build steps; 12 s for a 10 MB response.
- **Assuming `compression()` knows your content type**: `application/x-ndjson` and its relatives are not compressed by default.
- **Compressing an event stream without flushing**: the events arrive all at once, at the end or when a buffer fills.
- **Flushing after every row**, then wondering why the compressed size is 85% of the original.
- **Compressing already-compressed or tiny bodies**: CPU for nothing.
- **Forgetting `Vary: Accept-Encoding`** when you set `Content-Encoding` yourself; a cache will serve a gzipped body to a client that cannot read it.
- **Counting only `heapUsed`**: a live gzip stream held about 226 KB outside the heap.
- **A proxy that buffers streams**, and a test environment without one, so you never see it.
- **No limit on download duration or concurrency**: a few slow readers can hold every pooled connection of a cursor-based export.
- **Raising `express.json({ limit })` "because requests are compressed"**: the limit applies to the decompressed size, which is what protects you.

## Interview corner

**1. [J] What is backpressure, and what happens when you ignore it in an HTTP response?**
A signal from a slow consumer to a fast producer: `res.write()` returns `false` when its buffer is over the high-water mark and the producer should wait for `drain`. Ignore it and whatever the client has not read yet accumulates in your memory. In my test a loop of `res.write()` finished producing a 307 MB export in 0.8 s and held about 250 MB of heap for a client that had read 6 MB; `pipeline` kept the heap near 10 MB.
*Follow-up: how do you get backpressure for free?* `pipeline(Readable.from(asyncGenerator), res)`: the generator is pulled only when the response has room and is stopped when the client disconnects.

**2. [J] Why does `Content-Length` disappear when a response is compressed?**
The compressed size is unknown until the compressor has run, and the middleware streams its output, so the response goes out with `Transfer-Encoding: chunked` (HTTP/1.1) and `Content-Encoding: gzip` or `br`. It also adds `Vary: Accept-Encoding` so caches keep the variants apart.
*Follow-up: can the client tell a chunked response was cut off?* Yes: a complete chunked body ends with a zero-length final chunk; a truncated one does not, so curl reports an error and browsers mark the download as failed.

**3. [M] gzip or Brotli, and which level?**
For on-the-fly compression: gzip level 1 to 6, or Brotli quality around 4, which I measured as faster than gzip 6 and smaller on JSON and CSV (the size gap is data-dependent). Higher levels buy a percent or two for a multiple of the CPU: gzip 9 saved 1 to 2% over gzip 6 for 1.6 to 2.2 times the time. Brotli's default quality 11 is for assets compressed once at build time; on a 10 MB export it took 12 seconds.
*Follow-up: where would you use quality 11?* On static or rarely changing responses, compressed once and cached per encoding with `Vary: Accept-Encoding`.

**4. [M] Does compression hurt a Node server's latency?**
Asynchronous zlib runs on the libuv thread pool, so other routes stayed fast in my test (`/health` p99 4 ms while 32 connections downloaded compressed 360 KiB bodies). But loopback throughput fell about 4 times, the pool's 4 threads are shared with `fs` and `crypto`, and each live gzip stream held about 226 KB of native memory. `gzipSync` in a handler blocks the loop: `/health` p99 181 ms. For a busy public API I would compress at the reverse proxy or CDN.
*Follow-up: when does compression make a response faster overall?* When bytes saved ÷ link speed exceeds the compression time: 7.4 MiB saved at 100 Mbit/s is about 600 ms, against about 144 ms of gzip.

**5. [M] A streaming endpoint works locally but arrives in one lump in production. What do you check?**
Compression (the compressor holds data until its buffer fills or `flush` is called, and `text/event-stream` is compressed by the middleware by default), a buffering proxy (nginx reads the upstream response unless `proxy_buffering off` or the `X-Accel-Buffering: no` response header is set), a CDN that buffers, and the application itself (producing everything before writing). I reproduced the first: 30 rows written 100 ms apart through `compression()` arrived as a 10-byte header and then everything at 3.3 s.
*Follow-up: what does `res.flush()` cost?* Compression ratio: flushing every row gave 85% of the original size with gzip against 28% without; flushing every 1,000 rows cost nothing measurable.

**6. [M] Why is writing a streamed CSV one row at a time a bad idea?**
Each `res.write` is a trip through the stream machinery, a chunked frame and, with compression, a dispatch to the thread pool. For 1,000,000 rows (101 MB), per-row writes took 1.2 to 1.4 s of CPU against 0.2 s with 64 KiB chunks, and with gzip about 14 s against 1.7 s. The gain is flat from 16 KiB to 1 MiB, and memory per connection grows with chunk size, so 16 to 64 KiB.
*Follow-up: how do you batch?* An async generator that accumulates strings until a size threshold and yields them, between the query loop and `pipeline`.

**7. [S] Your export endpoint has 300 concurrent downloads at peak and the pool has 20 connections. Design it.**
Do not hold a database connection for the whole transfer: read in short keyset batches so the pool is shared, write through `pipeline` so memory is bounded (about the chunk size per connection, plus roughly 226 KB of gzip state if Node compresses), cap concurrent exports with a semaphore and answer `503` with `Retry-After` beyond it, enforce a maximum download duration and a minimum read rate (`server.timeout` dropped stalled and 10 KB/s readers in my test), prefer compression at the proxy, and send very large or slow exports to a background job that writes a file to object storage and returns a presigned link (Days 55 and 87). Watch concurrent downloads, export duration p99, pool wait time and RSS against the limit.
*Follow-up: what breaks first?* Usually the pool (a cursor per slow client), then memory if backpressure was missed, then the thread pool if compression runs in Node.

**8. [S] How do you protect a server from slow-read attacks?**
Request timeouts do not apply to the response, so: bound the time per download in application code; set `server.timeout` (off by default) so a connection with no progress is closed (stalled and 10 KB/s readers were dropped at 2 s in my test, 100 KB/s readers survived; the exact threshold depends on buffers); limit concurrent connections per client and overall; keep per-connection buffers small (chunk size, `highWaterMark`); terminate and rate-limit at the proxy; and abort work (queries, compression) when `res` closes.
*Follow-up: why does compression make it worse?* Each live gzip stream held about 226 KB of native memory in my measurement, so many slow compressed downloads cost memory that `heapUsed` does not show.

## In a real codebase

This repository neither compresses in Node nor streams its exports. [src/app.ts](../../../../src/app.ts) mounts `cors`, the request logger and `express.json()`; `compression` is not in the pipeline or in `package.json`, so whether responses are compressed depends on something in front of the service that I cannot see from the repository. The CSV exports build the whole body, then send it: [analytics-funds.controller.ts](../../../../src/modules/analytics-funds/analytics-funds.controller.ts) awaits `exportFunds`, sets `Content-Type` and `Content-Disposition` and calls `res.send(csv)`; the brokers history export does the same through `sendExport` in `analytics-brokers.controller.ts`, with `JSON.stringify` or `buildHistoryCsv` over every row in [analytics-brokers.history.ts](../../../../src/modules/analytics-brokers/analytics-brokers.history.ts). `CLAUDE.md` is candid about the cost: the default history export is about 5.9 MB of CSV or 10.9 MB of JSON in about 0.15 s, it yields between markets, but "serializing the body is one synchronous step (stalls up to ~0.2 s, over the §6 50 ms guideline — known, not optimized)". That is today's trade-off in a real service: a bounded, internal-analytics export computed from an in-process cube, where building the string is simple and a 0.2 s stall was accepted. The measurements above say where it would hurt first: many concurrent exports, since each holds its whole string until the client has read it (a slow client keeps that memory alive), with no `pipeline` to bound it. A streamed variant would cut the rows into 32 KiB pieces and write them with `pipeline`; whether to compress depends on the proxy in front, which I did not find in the repository. I read these four files; I did not run the service.

## Further reading

- Node.js documentation, "Backpressuring in Streams" (and `stream.pipeline`, `writable.write()`, the `'drain'` event): https://nodejs.org/en/learn/modules/backpressuring-in-streams
- Node.js documentation, `zlib` (compressing HTTP responses, flushing, the Brotli parameters): https://nodejs.org/api/zlib.html
- Express documentation, `compression` middleware (options, `filter`, `res.flush()`, the default threshold): https://expressjs.com/en/resources/middleware/compression.html

Next: [Day 98: Review + Lab 12: fix two planted performance bugs](day-098-review-lab-12.md)
