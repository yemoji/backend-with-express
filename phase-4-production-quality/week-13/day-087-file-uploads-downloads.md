# Day 87: File uploads and large downloads

**Day 87 · Phase 4: Production quality · Week 13 · Level: Mid**

## Goal

By the end of today you can:

- accept a multipart upload with `multer` using the right **storage** (memory, disk, or a streaming engine), with limits, and map `multer`'s errors to the right HTTP status;
- import a large CSV in **constant memory**: a streaming parser, row validation, batched upserts, a bounded error report;
- put files behind a **storage interface** (local disk now, object storage later) and serve them with signed, expiring URLs;
- serve large downloads correctly: streaming with backpressure, `Range` requests, `ETag`/`304`, and a safe `Content-Disposition`.

## Recall (10 min)

1. (Day 68) Why are client-supplied file names and `Content-Type` never trusted, and what do you use instead?
2. (Day 55) Why must a CSV export be streamed with `pipeline`, and what does backpressure mean?
3. (Day 69) Why compare signatures with `timingSafeEqual`, and what must be checked besides the signature on a signed webhook?

<details>
<summary>Answers</summary>

1. They are attacker-controlled. Use server-generated names (ids), detect the type from the bytes, keep the original name only as metadata.
2. Buffering a big export multiplies its size in memory and makes memory depend on the table; `pipeline` moves chunks as fast as the consumer accepts them, and backpressure means a slow consumer makes the producer pause instead of buffering.
3. A normal comparison leaks timing. Also check the timestamp window (expiry) and dedupe, so a captured request cannot be replayed.

</details>

## Concept (25 min)

> Run today on Node 22.20 (Windows), Express 5.3, `multer` 2.5.0 (it uses `busboy`), `zod` 3, PGlite for the SQL. Measured: memory use of three upload strategies with a 100 MB CSV, every `multer` limit error and Express's default reaction, the streaming CSV parser at every chunk boundary, the importer end to end through a real multipart request, a storage adapter with signed URLs, and `Range`/`ETag`/`Content-Disposition` behaviour of Express's file sending. **Not run:** object storage (S3 and its presigned URLs: no SDK and no cloud account; the signed-URL code below is the same idea written by hand), virus scanning, and a real multi-connection database import.

### What a multipart upload is

`multipart/form-data` is one HTTP body made of parts separated by a boundary: text fields and files, each with its own headers (`name`, `filename`, `Content-Type`). A parser (`busboy`, wrapped by `multer`) splits it as the bytes arrive. Everything in a part's headers is client data (Day 68).

### `multer`: three ways to store, one of them dangerous

`multer` takes a **storage engine**. I uploaded a 100 MB CSV (1.85 million rows, streamed by a client in another process) to three servers and sampled the process's resident memory every 20 ms:

```text
strategy                         growth in RSS    time    what it did
memoryStorage + parse buffer      +763 MB         4.9 s   the whole file in memory, then toString + split
diskStorage + stream the file      +37 MB         18.5 s  saved to a temp file, then parsed from disk
a custom engine that parses        +15 MB          5.8 s  the file stream goes straight into the parser: nothing is stored
 while receiving
```

`memoryStorage` is the trap: a 100 MB upload cost **7.6 times** its size, and ten concurrent uploads would cost ten times that, all controlled by the client. Use it only for small files with a small `fileSize` limit (an avatar of 200 KB). For large files stream: to disk (simple, resilient, but you pay the disk and a second pass), or straight into a consumer with a small **custom storage engine** (an object with `_handleFile` and `_removeFile`; the `file.stream` it receives is the part's data). The disk variant was slow here mostly because of the second read and Windows file I/O; treat the times as indicative, the memory numbers as the point.

### Limits and their errors (measured)

```ts
multer({ storage, limits: { fileSize: 1_048_576, files: 1, fields: 2, fieldSize: 100, parts: 5 } })
```

With an upload route that has no error handler of its own, Express answered **`500` with an HTML error page and the stack trace in the server log** for every violation. The errors are `MulterError`s with a `code`:

| Case | `code` |
| --- | --- |
| file bigger than `fileSize` (3 MB sent, 1 MB allowed) | `LIMIT_FILE_SIZE` |
| a file in a field the route does not expect (`other`) | `LIMIT_UNEXPECTED_FILE` |
| more files than `files` | `LIMIT_FILE_COUNT` |
| a text field longer than `fieldSize` | `LIMIT_FIELD_VALUE` |
| more text fields than `fields` | `LIMIT_FIELD_COUNT` |

Map them in an error handler: `LIMIT_FILE_SIZE` → `413 Payload Too Large`, the others → `400`, and keep your error envelope (Day 25). Two more measured facts: a rejected oversize upload **left no partial file** in the destination folder, and the hostile name `../../evil\name.csv` arrived as `originalname: "name.csv"` (this `multer` version strips the path) while the declared `Content-Type` is stored as sent (`image/png` for HTML bytes). So: the name is still only metadata, and the type is still a claim.

A `fileFilter` that returns `false` makes `multer` **drop the file silently**, so the handler sees `req.file === undefined`; answer with a clear `400`/`415` for that case.

### Importing a CSV in constant memory

The import has five concerns, and each one is a place to fail:

1. **Parsing without loading.** A streaming parser keeps one record in memory. CSV looks trivial and is not (Day 55): quoted fields can contain commas, quotes (`""`) and **newlines**, a BOM may precede the header, lines end with `\r\n`, and **the chunks of a stream can split anything**: a quote pair, a `\r\n`, a multi-byte character. I wrote a small parser (below) and tested it by splitting each sample into two chunks at **every byte position** and into one-byte chunks (Persian text included): all 11 samples gave identical records in all splits. It rejects text after a closing quote, a quote inside an unquoted field, an unterminated quote at the end, too many fields, and a field longer than a limit (so one missing closing quote cannot swallow the whole file as one field: the limit stopped it at line 17 of a 40-line sample).
2. **Validating each row** with a schema (Zod, Day 31): types, ranges, patterns, with a message per problem.
3. **Writing in batches**, each batch in one transaction, so the database sees 500 rows at a time instead of one at a time or all at once. Backpressure does the rest: while a batch is being written the consumer does not ask for more, so the parser and the upload pause.
4. **Reporting** what happened with a **bounded** error list: `{ total, created, updated, rejected, errors[first 100], aborted? }`. An unbounded list of errors is its own memory leak.
5. **Deciding the policy**: partial success or all-or-nothing? A transaction around a million rows is a long transaction (locks, bloat, Day 40). I chose **partial success with batch transactions** and an honest status: `200` all rows applied, `207` some rows rejected and the rest applied, `422` when the file as a whole is unusable (wrong header, malformed CSV). A `dryRun=true` option validates everything and writes nothing. For all-or-nothing, load into a staging table and swap in one transaction.

Measured with the real `multer` and the importer behind a route: a file with one bad row returned `207` with the line and the reasons; a wrong header `422` and nothing written; a malformed file `422 CSV_INVALID (line 3)`; a wrong field name `400 LIMIT_UNEXPECTED_FILE`; a PDF content type `400 FILE_REQUIRED` (the filter dropped it); 150,000 valid rows `200` in **300 batches** of 500; 26 MB against a 20 MB limit `413 LIMIT_FILE_SIZE`. `line` counts **records**, not physical lines, so a quoted field with a newline shifts it: say so in the API documentation.

Idempotency: the upsert by `sku` makes re-uploading the same file safe (the second run reported `created: 0, updated: 3`). That matters because clients retry uploads.

### Where the file lives: a storage interface

Application code should not know whether bytes are on a disk or in object storage:

```text
put(stream, { maxBytes, ext })  -> { key, size }      get(key) -> { stream, size }
remove(key)                                           signedUrl(key, ttl) -> url
```

Rules that held in the measurements: keys are **server-generated** (a UUID plus a validated extension) and a regular expression guards every use of a key (`../etc/passwd`, `a.txt`, `..\x` and `<key>/../x` were all rejected before touching the file system); the file is created with the exclusive flag; the size limit is enforced **while writing** (a counting transform fails the stream), and a failed or oversized upload removes its partial file (one file in the folder after the oversize attempt: only the good one).

### Signed URLs

Serving every download through your API costs bandwidth and a connection per download. The usual answer on object storage is a **presigned URL**: a URL that carries its own authorization (the key, an expiry, a signature made with a secret only your service and the storage know), so the client downloads directly from storage for a short time. The idea is HMAC, as in the webhook lesson. I wrote it by hand for the local adapter:

```text
valid now: true | valid at +59 s: true | expired at +61 s: false
expiry extended by an hour (tampered): false | the same signature on another key: false
truncated signature: false | non-hex signature: false
```

The signature covers the key **and** the expiry; the verifier checks the key's shape, the expiry, and compares in constant time. Real presigned URLs on S3 or compatible storage are produced by the provider's SDK (not part of this course's libraries; read its documentation). Treat a presigned URL as a **bearer secret** that anyone holding it can use until it expires: short TTLs, never log full URLs, and decide whether a download needs to be one-time.

### Large downloads: what Express gives you (measured)

With `res.sendFile` on a 10 MB file:

```text
GET                200  10,000,000 bytes   Accept-Ranges: bytes, ETag: W/"989680-1a266445a34", Last-Modified, Cache-Control: public, max-age=0
If-None-Match      304  0 bytes
Range: bytes=100-199            206  100 bytes   Content-Range: bytes 100-199/10000000
Range: bytes=9999990-           206  10 bytes
Range: bytes=99999999-          416  Content-Range: bytes */10000000
Range: bytes=0-9,20-29          200 (a request for two ranges was answered with the whole file)
twelve overlapping ranges       206  16 bytes (merged into one)
HEAD               200  0 bytes, Content-Length: 10000000
```

A hand-written `pipeline(fs.createReadStream(f), res)` also moved all 10 MB with flat memory, but it sent **no `Content-Length`, no `Accept-Ranges`, no `ETag`**: a browser or a download manager cannot resume it, cannot show progress, and cannot revalidate. Prefer `res.sendFile`/`res.download` for files on disk (they use `send`, which implements conditional requests and ranges); stream by hand only for **generated** content, such as a CSV export built from a query, and say so in the headers (`Content-Type`, no pretending to support ranges).

### `Content-Disposition`

`res.download(path, name)` and `res.attachment(name)` build the header for you:

```text
report.csv      attachment; filename=report.csv
تقرير.csv        attachment; filename="?????.csv"; filename*=UTF-8''%D8%AA%D9%82%D8%B1%D9%8A%D8%B1.csv
résumé.csv      attachment; filename="r?sum?.csv"; filename*=UTF-8''r%C3%A9sum%C3%A9.csv
a"b;c.csv       attachment; filename="a\"b;c.csv"
```

Non-ASCII names get an ASCII fallback plus the RFC 5987/8187 `filename*` form. A hostile name with a line break (`evil\r\nSet-Cookie: x=1.csv`) through `res.attachment` was **encoded** (no `Set-Cookie` header appeared in the response), and putting the same string into a hand-built `setHeader('Content-Disposition', …)` made Node **throw** (`ERR_INVALID_CHAR`, a `500` from my handler): safe by refusal, but a bad experience. Always build the header with the helpers, and never take a download name from client input without sanitizing it. Also send `X-Content-Type-Options: nosniff` and a fixed `Content-Type` for user-uploaded content (Day 68).

## Code (20 min)

### A streaming CSV parser

```ts
// src/csv-stream.ts: a streaming RFC 4180 parser (no dependency). Emits one string[] per record.
import { Transform, type TransformCallback } from 'node:stream';
import { StringDecoder } from 'node:string_decoder';

export interface CsvOptions {
  maxFieldBytes?: number;   // guard against a single enormous field (an unterminated quote swallows the file)
  maxRecordFields?: number;
}

export class CsvParseError extends Error {
  readonly line: number;
  constructor(message: string, line: number) { super(`${message} (line ${line})`); this.name = 'CsvParseError'; this.line = line; }
}

export function csvParser(opts: CsvOptions = {}): Transform {
  const maxField = opts.maxFieldBytes ?? 64 * 1024;
  const maxFields = opts.maxRecordFields ?? 200;
  let field = '';
  let record: string[] = [];
  let inQuotes = false;
  let afterQuote = false;      // just closed a quote: only `,`, newline or another quote ("") may follow
  let line = 1;
  let first = true;
  let pendingCR = false;
  let started = false;         // has the current record any content (to ignore a trailing blank line)

  const decoder = new StringDecoder('utf8');   // a multi-byte character may be split across chunks
  const endField = (): void => { record.push(field); field = ''; afterQuote = false; if (record.length > maxFields) throw new CsvParseError('too many fields', line); };

  return new Transform({
    readableObjectMode: true,
    decodeStrings: false,
    transform(chunk: Buffer | string, _enc: BufferEncoding, cb: TransformCallback) {
      try {
        let text = typeof chunk === 'string' ? chunk : decoder.write(chunk);
        if (first) { text = text.replace(/^﻿/, ''); if (text.length > 0) first = false; }
        for (let i = 0; i < text.length; i++) {
          const ch = text[i]!;
          if (pendingCR) { pendingCR = false; if (ch === '\n') continue; }     // CRLF split across chunks
          if (inQuotes) {
            if (ch === '"') { inQuotes = false; afterQuote = true; } else { field += ch; if (ch === '\n') line++; }
          } else if (ch === '"') {
            if (afterQuote) { field += '"'; inQuotes = true; afterQuote = false; }  // "" inside a quoted field
            else if (field === '') { inQuotes = true; started = true; }
            else throw new CsvParseError('quote inside an unquoted field', line);
          } else if (ch === ',') { endField(); started = true; }
          else if (ch === '\n' || ch === '\r') {
            if (ch === '\r') pendingCR = true;
            if (started || field !== '' || record.length > 0) { endField(); this.push(record); }
            record = []; started = false; line++;
          } else {
            if (afterQuote) throw new CsvParseError('text after a closing quote', line);
            field += ch; started = true;
          }
          if (field.length > maxField) throw new CsvParseError('field too long (unterminated quote?)', line);
        }
        cb();
      } catch (e) { cb(e as Error); }
    },
    flush(cb: TransformCallback) {
      try {
        const rest = decoder.end();
        if (rest) throw new CsvParseError('invalid UTF-8 at the end of the file', line);
        if (inQuotes) throw new CsvParseError('unterminated quoted field', line);
        if (started || field !== '' || record.length > 0) { endField(); this.push(record); }
        cb();
      } catch (e) { cb(e as Error); }
    },
  });
}
```

Node's type stripping refused my first version (`constructor(readonly line: number)`: "TypeScript parameter property is not supported in strip-only mode"). The file therefore declares its fields explicitly. Enable `erasableSyntaxOnly` in `tsconfig.json` to get the same error at compile time if you plan to run TypeScript with `node` directly.

### The importer

```ts
// src/import-products.ts: stream a CSV into batched upserts with a bounded error report
import { pipeline } from 'node:stream/promises';
import type { Readable } from 'node:stream';
import { z } from 'zod';
import { csvParser } from './csv-stream.ts';

export const REQUIRED_HEADER = ['sku', 'name', 'price', 'stock'] as const;

const rowSchema = z.object({
  sku: z.string().regex(/^[A-Z0-9-]{1,32}$/, 'sku must be 1-32 characters of A-Z, 0-9 or -'),
  name: z.string().trim().min(1, 'name is required').max(200),
  price: z.string().regex(/^\d{1,9}(\.\d{1,2})?$/, 'price must look like 12 or 12.50').transform((p) => Math.round(Number(p) * 100)),
  stock: z.string().regex(/^\d{1,9}$/, 'stock must be a whole number >= 0').transform(Number),
});
export type ProductRow = z.output<typeof rowSchema>;

export interface ImportDeps {
  /** One transaction per batch: upsert by sku. Returns how many rows were created and how many updated. */
  upsertBatch(rows: ProductRow[]): Promise<{ created: number; updated: number }>;
}
export interface ImportOptions { batchSize?: number; maxRejects?: number; dryRun?: boolean }
export interface ImportReport {
  total: number; created: number; updated: number; rejected: number;
  errors: { line: number; messages: string[] }[];     // capped: the first maxRejects problems only
  aborted?: string;
}

export async function importProducts(input: Readable, deps: ImportDeps, opts: ImportOptions = {}): Promise<ImportReport> {
  const batchSize = opts.batchSize ?? 500;
  const maxRejects = opts.maxRejects ?? 100;
  const report: ImportReport = { total: 0, created: 0, updated: 0, rejected: 0, errors: [] };
  let batch: ProductRow[] = [];
  let line = 0;
  let headerSeen = false;

  const flush = async (): Promise<void> => {
    if (batch.length === 0) return;
    if (!opts.dryRun) { const r = await deps.upsertBatch(batch); report.created += r.created; report.updated += r.updated; }
    batch = [];
  };

  await pipeline(
    input,
    csvParser(),
    async function consume(records: AsyncIterable<string[]>) {
      for await (const rec of records) {
        line++;
        if (!headerSeen) {
          headerSeen = true;
          if (rec.length !== REQUIRED_HEADER.length || REQUIRED_HEADER.some((h, i) => rec[i]?.trim().toLowerCase() !== h)) {
            report.aborted = `header must be exactly: ${REQUIRED_HEADER.join(',')}`;
            return;                                   // stop reading: nothing was written yet
          }
          continue;
        }
        report.total++;
        const parsed = rowSchema.safeParse(Object.fromEntries(REQUIRED_HEADER.map((h, i) => [h, rec[i] ?? ''])));
        if (rec.length !== REQUIRED_HEADER.length || !parsed.success) {
          report.rejected++;
          if (report.errors.length < maxRejects) {
            report.errors.push({ line, messages: rec.length !== REQUIRED_HEADER.length ? [`expected ${REQUIRED_HEADER.length} columns, got ${rec.length}`] : parsed.error!.issues.map((i) => `${i.path.join('.')}: ${i.message}`) });
          }
          continue;
        }
        batch.push(parsed.data);
        if (batch.length >= batchSize) await flush();   // backpressure: the parser pauses while the database works
      }
      await flush();
    },
  );
  return report;
}
```

Run against PostgreSQL semantics (PGlite): 8 data rows with five different problems and `batchSize: 2` gave `created: 3, rejected: 5` in 2 batches (sizes 2 and 1); a rerun gave `created: 0, updated: 3`; a dry run wrote nothing; a bad header gave `aborted` and wrote nothing; 1,200 valid rows made batches of 500, 500 and 200; the price `10.50` was stored as `1050` minor units (Day 36).

### The route

```ts
// src/import-route.ts: POST /v1/products/import with multer, streaming the file straight into the importer
import express, { type ErrorRequestHandler, type Router } from 'express';
import multer, { MulterError, type StorageEngine } from 'multer';
import { importProducts, type ImportDeps, type ImportReport } from './import-products.ts';
import { CsvParseError } from './csv-stream.ts';

export const MAX_IMPORT_BYTES = 20 * 1024 * 1024;

declare global {
  // eslint-disable-next-line @typescript-eslint/no-namespace
  namespace Express { interface Multer { } namespace Multer { interface File { report?: ImportReport } } }
}

function importEngine(deps: ImportDeps, dryRun: (req: express.Request) => boolean): StorageEngine {
  return {
    _handleFile(req, file, cb) {
      importProducts(file.stream, deps, { dryRun: dryRun(req) }).then((report) => cb(null, { report } as Partial<Express.Multer.File>), cb);
    },
    _removeFile(_req, _file, cb) { cb(null); },     // nothing is stored
  };
}

export function importRouter(deps: ImportDeps): Router {
  const router = express.Router();
  const upload = multer({
    storage: importEngine(deps, (req) => req.query.dryRun === 'true'),
    limits: { fileSize: MAX_IMPORT_BYTES, files: 1, fields: 0, parts: 2 },
    fileFilter: (_req, file, cb) => cb(null, /^(text\/csv|application\/vnd\.ms-excel|text\/plain)$/.test(file.mimetype)),   // a hint only: the parser is the real validation
  });
  router.post('/import', upload.single('file'), (req, res) => {
    if (!req.file) return void res.status(400).json({ error: { code: 'FILE_REQUIRED', message: 'send a CSV in the "file" field (multipart/form-data)' } });
    const report = req.file.report!;
    res.status(report.aborted ? 422 : report.rejected > 0 ? 207 : 200).json(report);   // 207: some rows were rejected, the rest were applied
  });
  return router;
}

export const importErrors: ErrorRequestHandler = (err, _req, res, next) => {
  if (err instanceof MulterError) {
    const status = err.code === 'LIMIT_FILE_SIZE' ? 413 : 400;
    return void res.status(status).json({ error: { code: err.code, message: err.message } });
  }
  if (err instanceof CsvParseError) return void res.status(422).json({ error: { code: 'CSV_INVALID', message: err.message } });
  next(err);
};
```

The route is **synchronous** (the request waits for the import), which is right for files that finish in a few seconds. Past that, accept the upload, store it, enqueue a job (Day 85) and return `202` with a job id the client polls; the streaming importer is the same code in the worker.

### Storage and signed URLs

```ts
// src/storage.ts: a storage port, a local-disk adapter, and signed download URLs (the idea behind S3 presigned URLs)
import { createHmac, randomUUID, timingSafeEqual } from 'node:crypto';
import { createReadStream, createWriteStream, promises as fs } from 'node:fs';
import path from 'node:path';
import { Transform } from 'node:stream';
import { pipeline } from 'node:stream/promises';
import type { Readable } from 'node:stream';

export class TooLargeError extends Error {
  readonly limit: number;
  constructor(limit: number) { super(`upload exceeds ${limit} bytes`); this.name = 'TooLargeError'; this.limit = limit; }
}

export interface StoredObject { key: string; size: number }
export interface Storage {
  put(source: Readable, opts: { maxBytes: number; ext?: string }): Promise<StoredObject>;
  get(key: string): Promise<{ stream: Readable; size: number }>;
  remove(key: string): Promise<void>;
  /** A URL that works without our authentication until it expires. */
  signedUrl(key: string, ttlSeconds: number, now?: Date): string;
}

function limiter(maxBytes: number): Transform {
  let n = 0;
  return new Transform({ transform(chunk: Buffer, _e, cb) { n += chunk.length; n > maxBytes ? cb(new TooLargeError(maxBytes)) : cb(null, chunk); } });
}

const KEY = /^[0-9a-f-]{36}(\.[a-z0-9]{1,8})?$/;          // server-generated keys only: never a client-supplied name

export class LocalStorage implements Storage {
  private readonly root: string;
  private readonly secret: string;
  private readonly baseUrl: string;
  constructor(root: string, secret: string, baseUrl: string) { this.root = root; this.secret = secret; this.baseUrl = baseUrl; }

  async put(source: Readable, opts: { maxBytes: number; ext?: string }): Promise<StoredObject> {
    const key = `${randomUUID()}${opts.ext ? `.${opts.ext}` : ''}`;
    const file = this.path(key);
    try {
      await pipeline(source, limiter(opts.maxBytes), createWriteStream(file, { flags: 'wx' }));   // exclusive create
    } catch (error) {
      await fs.rm(file, { force: true });                                                          // never leave a partial file
      throw error;
    }
    return { key, size: (await fs.stat(file)).size };
  }

  async get(key: string): Promise<{ stream: Readable; size: number }> {
    const file = this.path(key);
    return { size: (await fs.stat(file)).size, stream: createReadStream(file) };
  }

  async remove(key: string): Promise<void> { await fs.rm(this.path(key), { force: true }); }

  signedUrl(key: string, ttlSeconds: number, now = new Date()): string {
    const expires = Math.floor(now.getTime() / 1000) + ttlSeconds;
    return `${this.baseUrl}/files/${key}?expires=${expires}&signature=${this.sign(key, expires)}`;
  }

  /** For the route that serves signed URLs. */
  verify(key: string, expires: string, signature: string, now = new Date()): boolean {
    if (!KEY.test(key) || !/^\d{1,12}$/.test(expires) || Number(expires) < Math.floor(now.getTime() / 1000)) return false;
    const given = Buffer.from(signature, 'hex'); const expected = Buffer.from(this.sign(key, Number(expires)), 'hex');
    return given.length === expected.length && timingSafeEqual(given, expected);
  }

  private sign(key: string, expires: number): string { return createHmac('sha256', this.secret).update(`${key}\n${expires}`).digest('hex'); }
  private path(key: string): string {
    if (!KEY.test(key)) throw new Error('invalid storage key');
    return path.join(this.root, key);
  }
}
```

## Build (20 min)

**Goal:** `POST /v1/products/import` ingests a large CSV safely; uploaded files live behind a storage interface; downloads are signed and resumable.

**Steps**

1. Install `multer` (the roadmap library) and add the files above. Add `MAX_IMPORT_BYTES` and a `STORAGE_DIR` setting to the validated config; mount the route under `/v1/products` with the **manager role** guard (Day 62) and the rate limit of Day 67.
2. Implement `upsertBatch` with the repository: one transaction per batch, `INSERT … ON CONFLICT (sku) DO UPDATE`, returning created and updated counts (the `xmax = 0` trick used in my PGlite run distinguishes an insert from an update on PostgreSQL; check it on your version).
3. Test the parser as I did: the table of samples, **every two-chunk split**, byte-by-byte, and the rejection cases. Add a Persian sample and a sample with `\r\n` split across chunks. These need no database.
4. Test the importer with fakes (batch sizes, report cap at 100, header abort, dry run), then with the real database: re-upload is idempotent, a bad row does not stop the others, a crash in the middle (make `upsertBatch` throw on the third batch) leaves the first two batches applied and the report truthful about it. Decide what the client sees on such a failure and write it in the API docs.
5. Test the route with supertest (Day 73): the six statuses above and the error envelope. Add a test that a 21 MB upload returns `413` **without** reading the whole body into memory (assert the peak memory growth stays under 60 MB, or at least that the process does not grow with file size).
6. Reproduce the memory table: write `experiments/upload-memory.mjs` for the three strategies, run it with 100 MB and record your numbers in `notes/day-087.md`. Explain why the disk variant is slower.
7. Add error mapping to the shared error handler (Day 25): `MulterError` codes → statuses, `CsvParseError` → `422`; make sure no stack trace reaches the client.
8. Implement `LocalStorage` use for another upload (a product image, `PUT /v1/products/:id/image`, with the signature sniffing of Day 68) and a route `GET /files/:key` that verifies a signed URL and calls `res.sendFile` with `nosniff`. Add the tests from the lesson table (expired, tampered, other key, truncated).
9. Download experiment: serve a 100 MB generated file once with `res.sendFile` and once with a hand-written pipeline; use `curl -r 0-99` and `curl -C -` against both; record which can resume. Then explain, in two sentences, when each is right.
10. Write `docs/uploads.md`: limits and their statuses, who may upload, where files live and for how long, the signed URL TTL, what is scanned (nothing yet: say so), and the policy for partial import success.

**Acceptance criteria**

```bash
curl -s -o /dev/null -w '%{http_code}\n' -F file=@products.csv -H "Authorization: Bearer $MGR" localhost:3000/v1/products/import          # 200
curl -s -F file=@with-bad-rows.csv -H "Authorization: Bearer $MGR" localhost:3000/v1/products/import | jq '{created,rejected,first:.errors[0]}'   # 207 body
curl -s -o /dev/null -w '%{http_code}\n' -F file=@too-big.csv -H "Authorization: Bearer $MGR" localhost:3000/v1/products/import          # 413
curl -s -o /dev/null -w '%{http_code}\n' -F file=@products.csv localhost:3000/v1/products/import                                         # 401 without a token
curl -s -r 0-99 -o /dev/null -w '%{http_code}\n' "$SIGNED_URL"                                                                          # 206
npm test                                                                                                                                # parser, importer, route and storage tests pass
```

<details>
<summary>Solution notes</summary>

- **Why not trust `mimetype`.** `multer` reports what the client declared. For a CSV the parser is the real validation (a file that is not CSV fails at the header). For images, sniff the bytes (Day 68).
- **`.xlsx` and `.xls`.** Spreadsheets are zip archives with their own formats; accept CSV for the import and export from the spreadsheet application. Parsing archives from users brings zip bombs and XML attacks (Day 68's supply chain and input rules apply).
- **Encoding.** The parser assumes UTF-8 and removes a BOM. A file saved in a legacy encoding produces replacement characters; if you must support one, say so and decode explicitly (`TextDecoder` with the label), do not guess.
- **Spreadsheet formula injection** applies to *exports* (Day 55). For imports, values beginning with `=`, `+`, `-`, `@` are stored as text and become dangerous only when exported again, so escape at export.
- **Fields in the form.** I set `fields: 0` so the route accepts only the file; a route that needs a text field must raise it and validate the value with Zod.
- **Ordering of parts.** Fields that arrive **after** the file are not available when the storage engine starts; put required options in the query string (as `dryRun`) or send them before the file.
- **Abort.** If the client disconnects, the file stream errors, `pipeline` rejects and the route's error handler runs; a batch in flight finishes. Make sure a half-imported file is a documented possibility, or use a staging table.
- **Disk temp files.** With `diskStorage`, delete the temp file in a `finally` and run a cleanup for orphans (a crash leaves files); with the streaming engine there is nothing to clean.
- **Presigned upload.** The same signing idea can authorize a **direct upload** to object storage (the client sends the bytes to the storage, your API only issues the URL and later records the key), so large uploads never pass through Node. The checks that Node did (size, type) then move to the storage's conditions, a post-upload verification step, and a scanner.
- **Large generated downloads.** A report that takes seconds to build is better as a job that writes a file and returns a signed URL (Day 85) than as one long request that the load balancer may cut (Day 83).
- **Express 4 versus 5.** `multer` and `res.sendFile` behave the same; in Express 5 a rejected promise in an `async` handler reaches the error handler by itself, which the importer route relies on only through the storage engine's callback (the engine reports errors with `cb(error)`).

</details>

## Pitfalls

- **`memoryStorage` for anything large**: memory proportional to the client's upload, times concurrency.
- **No `limits`**, or limits only at the proxy; **no error handler**, so every violation is a `500` with a stack trace.
- **Trusting `originalname`, `mimetype` or the extension**; storing under a served directory; using the client's name as the storage key.
- **Reading the whole CSV and splitting on `\n`**: breaks on quoted newlines, `\r\n`, BOMs and chunk boundaries; **no limit on field size**, so one missing quote swallows the file.
- **One giant transaction** for the whole import, or **one query per row**.
- **An unbounded error list** in the response.
- **Non-idempotent imports** (plain `INSERT`), so a retried upload fails or duplicates.
- **Hand-rolled downloads without `Content-Length`, `ETag` or ranges** for static files; or `sendFile` on a path built from user input (Day 68).
- **A hand-built `Content-Disposition`** with an unsanitized name.
- **Signed URLs with long lifetimes, in logs, or covering only the key** (not the expiry).
- **Doing a long import inside the request** past the load balancer's timeout (Day 83).
- **Skipping the content check for "internal" uploads**: the uploader is still a user.

## Interview corner

**1. [J] Why is `multer.memoryStorage()` risky?**
It holds the entire upload in memory, so memory use scales with the size and number of concurrent uploads, which the client controls. Use disk or streaming storage for anything large and always set `limits.fileSize`.
*Follow-up: what did you measure?* A 100 MB upload grew the process by about 760 MB with memory storage versus 15 MB with a streaming engine.

**2. [M] How do you secure an upload endpoint?**
Authenticate and authorize, set size/count/field limits, generate server-side names, detect the type from the bytes, store outside any served path (or in object storage), serve with `nosniff` and a fixed content type, scan if the risk warrants it, rate-limit, and clean up partial files.
*Follow-up: which `multer` error maps to `413`?* `LIMIT_FILE_SIZE`.

**3. [M] How do you import a million-row CSV without running out of memory?**
Stream the upload into a streaming parser, validate each row, write in batches inside transactions, apply backpressure, bound the error report, and make the upsert idempotent. Memory then depends on the batch size, not the file size.
*Follow-up: all-or-nothing or partial success?* Partial with a truthful report is simplest; all-or-nothing needs a staging table and one swap, because one huge transaction holds locks and grows the WAL.

**4. [M] What is a presigned (signed) URL and what are its risks?**
A URL carrying a signature over the resource and an expiry, made with a secret, so the holder can access it directly without your authentication until it expires. Anyone with the URL can use it: use short lifetimes, don't log it, and sign the expiry as well as the key.
*Follow-up: what are the benefits?* Bandwidth and connections go to the storage service instead of your API.

**5. [M] How does Express support resumable downloads?**
`res.sendFile`/`res.download` (through `send`) answer `Range` requests with `206` and `Content-Range`, `416` for an unsatisfiable range, `304` for matching `ETag`/`If-Modified-Since`, and advertise `Accept-Ranges: bytes`. A hand-written stream sends none of that.
*Follow-up: when do you stream by hand?* Generated content with no stable size or identity, such as a query exported as CSV.

**6. [M] A CSV export filename comes from user input. What can go wrong?**
Quotes and semicolons can break the header, line breaks are header injection (Node refuses them, but a framework helper encodes them), and non-ASCII names need the `filename*` form. Use `res.attachment`/`res.download` and sanitize or replace the name with a server-built one.
*Follow-up: which header protects user uploads from being rendered?* `X-Content-Type-Options: nosniff` plus a fixed `Content-Type` and `attachment`.

**7. [S] Users upload 2 GB files and the API dies. Redesign.**
Move the bytes off the API: issue a presigned upload URL, let the client upload directly to object storage (resumable or multipart), record the key, verify size and type after the fact, scan asynchronously, and process with a worker that streams from storage. The API stays small, scales independently, and the load balancer timeouts no longer matter.
*Follow-up: how do you prevent abuse of the presigned URL?* Short TTL, size and content-type conditions in the signature, per-user quotas, and a cleanup for objects that were never registered.

## In a real codebase

This repository has no upload path: a search of `src/` finds no `multer`, no `sendFile` and no static file serving (Day 68 recorded the same), so the import and the storage interface are new components here and, per the working agreement in `CLAUDE.md`, would need approval before a dependency is added. What it does have is the **download** half: the analytics controllers build CSV and JSON exports and send them as attachments, for example `sendExport` in [analytics-brokers.controller.ts](../../../../src/modules/analytics-brokers/analytics-brokers.controller.ts) sets `Content-Type` and `Content-Disposition: attachment; filename="…"` by hand and then `res.send(body)`, with the same three lines in the funds, managers and shareholders controllers. Measured above, that is fine **because the filenames are built on the server from validated parts** (a market id from a registry, dates), so none of the problems of a client-supplied name can occur; it would stop being fine the day a query parameter becomes part of the name, and `res.attachment(filename)` would then be the safer one-line change. `CLAUDE.md` also documents the cost of the whole-body approach: the history export of about 5.9 MB CSV and 10.9 MB JSON is sent as one body and "serializing the body is one synchronous step (stalls up to ~0.2 s)". Streaming it with `pipeline` (Day 55) would remove the stall; the project notes record the stall as known and not optimized, so treat it as a proposal, not a defect. Nothing was changed in this repository.

## Further reading

- `multer` README (storage engines, limits, error codes): https://github.com/expressjs/multer
- Express documentation: `res.download`, `res.attachment`, `res.sendFile`: https://expressjs.com/en/5x/api.html#res.download
- RFC 7233 / RFC 9110 section 14, HTTP range requests: https://www.rfc-editor.org/rfc/rfc9110#section-14
- RFC 6266 / RFC 8187, `Content-Disposition` and `filename*`: https://www.rfc-editor.org/rfc/rfc6266
- RFC 4180, CSV: https://www.rfc-editor.org/rfc/rfc4180
- OWASP, "File Upload Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- Amazon S3 documentation, "Sharing objects with presigned URLs": https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html

Next: [Day 88: Docker for Node](day-088-docker-for-node.md)
