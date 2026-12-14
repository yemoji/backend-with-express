# Day 55: Data at scale: keyset batching and streaming query results to CSV

**Day 55 · Phase 2: Data · Week 8 · Level: Mid**

## Goal

By the end of today you can:

- read a table of any size in constant memory with a **keyset batch loop** written as an async generator, and choose a batch size from measurements;
- stream those rows to the client as CSV with `pipeline`, with correct backpressure, quoting, a UTF-8 BOM and protection against spreadsheet formula injection;
- explain what happens when the stream fails after the headers were sent, and when the client disconnects, and what a long export does to consistency, connections and the event loop.

## Recall (10 min)

1. (Yesterday) Why is a Redis lock not a correctness guarantee for moving stock?
2. (Day 30) Why must a keyset cursor's sort key end with a unique tie-breaker?
3. (Day 10, 45 days ago) Name two things `stream.pipeline` does that `a.pipe(b)` does not.

<details>
<summary>Answers</summary>

1. The lock's TTL can expire while the holder is paused or slow, or a failover can lose it, so two holders can overlap. The database (constraints, conditional updates, row locks) must enforce the invariant; the lock only reduces duplicate work.
2. Rows with equal sort keys have no defined relative order, so a page boundary that falls between them can duplicate or skip rows. A unique tie-breaker (`id`) makes the order total, so "strictly after this row" is well defined.
3. It forwards an error from any stage to all the others and destroys them (no leaked file handles or sockets), and it returns a promise (or calls a callback) that settles when the whole chain has finished or failed. `.pipe()` leaves the other streams open when one fails.

</details>

## Concept (25 min)

> The numbers below were measured with Node 22 and Prisma against an in-process PGlite database holding 200,000 `stock_movements` rows (PGlite runs inside the same Node process, so the **baseline memory** is large and absolute times are not PostgreSQL times; compare the numbers with each other, not with production). The error and disconnect behavior was run against Express 5.

### Why "just `findMany` and send it" stops working

```ts
const rows = await prisma.stockMovement.findMany({ where });      // every row, in one array
res.send(toCsv(rows));                                             // and then one giant string
```

This is the pattern behind most "the export crashed production" incidents. Three things grow with the table size:

1. **Memory.** The driver's result, the Prisma objects, the joined `product` object, the string pieces, then the final string: several copies of the data at once. In my run, 200,000 rows (a 9 MB CSV) pushed the process from a 415 MB baseline to about **970 MB** peak (+555 MB, roughly 60× the size of the output; measured after the streamed run in the same process, so read it as approximate). Ten concurrent exports mean ten times that.
2. **The event loop.** Prisma parses a response in one synchronous step (CLAUDE.md §6 says exactly this), and `join` over millions of items is a synchronous loop. While it runs, no other request is served (Day 4).
3. **Time to first byte.** The client sees nothing until the whole result is built, so proxies and browsers time out, and the user clicks again.

The fix has two halves that you can use independently: **read in bounded batches** (this lesson's first half) and **write as you read** (second half). Together, memory depends on the batch size, not on the table size.

### The keyset batch loop

Day 30 used keyset pagination to serve pages to clients. A program reading the whole table is the same idea with no client in between: ask for "the next 2,000 rows after the last id I saw" until a batch comes back short.

```text
SELECT … FROM stock_movements WHERE id > $last ORDER BY id LIMIT 2000      -- repeated
```

Why this and not `OFFSET`? `OFFSET n` makes the database produce and throw away *n* rows each time, so the whole export is quadratic: batch 1,000 is cheap, batch 100,000 rescans a lot of data (Day 30). The keyset query seeks straight to the position through the primary key index (Day 39) and reads exactly one batch, whatever the depth. It is also stable when other transactions insert or delete rows during the export: the position is a value, not a count.

Writing it as an **async generator** gives the loop a shape consumers can use with `for await`, `Readable.from`, `pipeline` and `break`:

```ts
async function* movements(batch: number) {
  let after = 0n;
  for (;;) {
    const rows = await prisma.stockMovement.findMany({ where: { id: { gt: after } }, orderBy: { id: 'asc' }, take: batch });
    yield* rows;                                  // hand the rows over one at a time
    if (rows.length < batch) return;              // short batch: that was the last one
    after = rows[rows.length - 1].id;
  }
}
```

Two properties matter. The generator is **lazy**: it runs the next query only when the consumer asks for more, so a slow client slows the database reads down (backpressure, below) instead of piling rows up in memory. And it has a `finally` path: when the consumer stops early (`break`, an error, a closed connection), the generator's `finally` blocks run. I verified that when a pipeline was aborted after 1,200 rows, the generator's cleanup ran and no further queries were issued.

**Choosing the batch size.** Each batch costs one round trip plus one synchronous parse. Measured on 200,000 rows:

| Batch size | Total time | Longest event-loop stall |
| ---------- | ---------- | ------------------------ |
| 100        | 4,747 ms   | ~15 ms                   |
| 500        | 2,207 ms   | ~9 ms                    |
| 2,000      | 1,798 ms   | ~12 ms                   |
| 10,000     | 1,690 ms   | ~37 ms                   |
| 50,000     | 2,113 ms   | ~114 ms                  |

Tiny batches waste time on round trips; huge batches are not faster (memory and cache effects) and parse in one long synchronous step that stalls every other request. The sweet spot is a few thousand rows, and the stall column is why the real codebase reads funds "75 at a time" (see the end of the lesson). Treat the numbers as a shape, not a recommendation: measure on your own row width and database.

**The ordering column and the filter.** The loop above orders by the primary key and filters by date. If the date range is small compared with the table, the database walks the primary key and discards rows outside the range. For selective filters, page on the filter column plus a tie-breaker, `WHERE (created_at, id) > ($t, $id) ORDER BY created_at, id`, with a matching index on `(created_at, id)` (Day 39: the index must lead with the columns of the `WHERE` and `ORDER BY`). You will compare the two with `EXPLAIN` in the Build step.

**Alternatives you should know exist:**

- A **server-side cursor** (`DECLARE c CURSOR FOR …; FETCH 2000 FROM c;`) keeps one query open inside a transaction and fetches in chunks. It gives a consistent view but pins a connection and a transaction for the entire export.
- **`COPY (SELECT …) TO STDOUT WITH (FORMAT csv)`** makes PostgreSQL itself produce the CSV, which is the fastest option and needs no row objects at all; it is available through the `pg` driver with an extra helper package. > Verify: `pg-copy-streams` is the usual helper for `COPY ... TO STDOUT` from Node; it is not one of this course's libraries, so I did not run it.
- For very large or slow exports, do not hold an HTTP request at all: run an **export job** (a BullMQ queue, Day 85) that writes a file to object storage and notify or link when it is ready.

### Consistency of a long export

Each batch is a separate statement, and under the default `READ COMMITTED` isolation (Day 40) each statement sees the data committed *when it starts*. An export that takes a minute therefore sees a moving target: a row inserted during the export might be included or not, and an update to a row already exported is not reflected. For an append-only table read in `id` order this is usually acceptable (rows are never changed, and new rows appear at the end), and it is a reason the ledger design of Day 36 helps. If the export must be a **point-in-time snapshot**, wrap the loop in one `REPEATABLE READ` transaction (Day 40), or run it on a read replica. The price is a connection and a snapshot held open for the whole export, which prevents `VACUUM` from removing dead rows newer than that snapshot (table bloat) and consumes one of your few pool connections (Day 43). Choose deliberately, and write the choice in the code comment.

### Writing as you read: streams

Day 10 introduced `Readable`, `Writable`, backpressure and `pipeline`. An HTTP response is a `Writable`; a generator becomes a `Readable` with `Readable.from`:

```ts
await pipeline(Readable.from(toCsv(movements(2000))), res);
```

`Readable.from(generator)` pulls from the generator only while the response's buffer has room. When the client's connection is slow, `res.write()` returns `false`, the pipeline pauses reading, the generator stops asking the database for rows, and nothing accumulates. That is **backpressure end to end**: a slow browser slows the SQL reads.

Measured with the same 200,000 rows: the streamed CSV peaked at **482 MB** against the 415 MB baseline (**+67 MB**, independent of the table size) in about 2.2 s, versus +555 MB and about 2.3 s buffered. The streaming version is not slower; it just never holds more than a batch and a few chunks.

### What a CSV must get right

CSV looks trivial and is where exports go wrong in production. The rules (RFC 4180, plus the real world):

- **Quote** a field if it contains a comma, a double quote, a CR or an LF; inside a quoted field, double the quotes (`He said "hi"` becomes `"He said ""hi"""`).
- **Line ending:** `\r\n` (CRLF) per the RFC. Excel accepts `\n`, but CRLF is the standard.
- **Encoding and BOM:** UTF-8. Excel on Windows guesses the encoding of a `.csv` and mangles non-ASCII text (names, Persian text) unless the file starts with a UTF-8 **BOM** (`﻿`). Emit it once at the very start.
- **`null` is an empty field**, and never `0` or the text `null`. "No data" and "zero" are different facts (this is a codebase rule, §12).
- **Numbers and dates:** integers as they are; money in minor units as an integer, or formatted decimals documented in the header, never floating-point arithmetic; timestamps as ISO 8601 UTC (`2026-01-01T00:00:00.000Z`), which sorts and parses everywhere.
- **Formula injection** (CSV injection): a text cell that begins with `=`, `+`, `-`, `@`, a tab or a CR is interpreted by spreadsheet programs as a **formula** when opened (`=HYPERLINK(...)`, data exfiltration, in the worst cases command execution on some setups). If any text in the export is user-controlled (product names, reasons, free-text notes), prefix such cells with a single quote `'`. Apply it to **text** cells only, so a legitimate negative **number** such as `-5` stays a number. The prefix is the OWASP-recommended mitigation, it is imperfect (the apostrophe becomes visible in some tools), and it is a defense for the person who opens the file, not for your server.
- The **header row** is part of the contract: stable column names and order, because someone's spreadsheet formula depends on them.

### HTTP details of a streamed download

```ts
res.status(200);
res.setHeader('Content-Type', 'text/csv; charset=utf-8');
res.setHeader('Content-Disposition', `attachment; filename="stock-movements-${from}-${to}.csv"`);
res.setHeader('Cache-Control', 'no-store');
```

- With no `Content-Length` (you do not know the size in advance) Node uses `Transfer-Encoding: chunked` (Day 3, Day 12). That is correct and expected for streams; do not buffer just to compute a length.
- `Content-Disposition: attachment` makes browsers download instead of rendering; build the file name from validated values only (never raw user input: header injection and quotes). Day 18 covers `res.attachment()`.
- Do not use `ETag` or conditional requests on a body you generate on the fly (Day 52): there is nothing cheap to hash. `Cache-Control: no-store` is the honest answer for a report that contains data a user is allowed to see.
- Output compression (Day 27) is possible, but check that your compression middleware flushes streamed chunks; otherwise the "streaming" arrives in large lumps.

### When something goes wrong in the middle

Once the first chunk is written, the status line and headers have been **sent**; the status is `200` forever. There is no way to turn it into a `500`. I ran three cases against Express 5:

| Case | What the client sees | What the server does |
| ---- | -------------------- | -------------------- |
| Error **before** any byte was written | a normal `500` JSON body from the error handler | `res.headersSent` is `false`: your error middleware (Day 24) answers as usual |
| Error **after** some chunks | status `200`, then the connection is reset; `res.complete` is `false` (a truncated chunked response, `ECONNRESET`) | `pipeline` destroys the response and rejects; the error handler runs with `res.headersSent === true` and must call `next(err)` so the default handler closes the socket (it must not try to write JSON) |
| The **client disconnects** | the client already left | `pipeline` rejects with `ERR_STREAM_PREMATURE_CLOSE`; the generator's `finally` runs, so no more queries are issued |

Consequences for the design:

1. A truncated download must be **detectable** by the client. Chunked encoding without the final zero chunk does that at the HTTP level (curl exits with an error, browsers show "failed"), and for important exports you may also end the file with a trailer row (`# rows=200000`) or offer a checksum, so a human can verify a file that arrived "successfully".
2. Validate everything you can **before** the first byte: query parameters (Day 31), authorization, and even run the first batch query before writing headers, so the common failures (bad input, missing permission, database down) still produce a proper `4xx`/`5xx`.
3. A client disconnect is normal, not an error. Catch `ERR_STREAM_PREMATURE_CLOSE` in the controller and log it at `info`; otherwise every impatient user pages your error alerts.
4. Set a **row or time limit** for synchronous exports (for example 1,000,000 rows or 60 s) and send bigger requests to a job. A streamed request that runs for ten minutes still holds a connection, pool capacity and possibly a snapshot.

### Keep the event loop free

Streaming fixes memory, not CPU. A tight synchronous formatting loop over a 10,000-row batch can still block for tens of milliseconds. Keep batches small (the table above) and, if your per-row work is heavy, yield between rows with the helper pattern from the repository's `yielder()` (below): `await` a `setImmediate` when a slice of about 20 ms is used up. Prefer plain string concatenation per row over building intermediate arrays and objects.

## Code

`src/lib/csv.ts`:

```ts
// RFC 4180 quoting, CRLF line breaks, UTF-8 BOM, and spreadsheet formula protection.
export type CsvCell = string | number | bigint | Date | null | undefined;

const BOM = '﻿';
const EOL = '\r\n';
const FORMULA_PREFIX = /^[=+\-@\t\r]/;

export function csvField(cell: CsvCell): string {
  if (cell === null || cell === undefined) return '';            // "no data" is an empty cell, never 0
  if (cell instanceof Date) return cell.toISOString();
  if (typeof cell === 'number' || typeof cell === 'bigint') return String(cell);
  const safe = FORMULA_PREFIX.test(cell) ? `'${cell}` : cell;     // text only: numbers above are untouched
  return /[",\r\n]|^\s|\s$/.test(safe) ? `"${safe.replaceAll('"', '""')}"` : safe;
}

export const csvLine = (cells: CsvCell[]): string => cells.map(csvField).join(',') + EOL;

// Wraps any async iterable of rows into CSV text chunks: BOM + header first, then one chunk per row.
export async function* csvChunks<T>(headers: string[], rows: AsyncIterable<T>, toCells: (row: T) => CsvCell[]) {
  yield BOM + csvLine(headers);
  for await (const row of rows) yield csvLine(toCells(row));
}
```

`src/modules/reports/movements.repository.ts`:

```ts
import { prisma } from '../../lib/prisma.js';

export interface MovementRow {
  id: bigint;
  sku: string;
  delta: number;
  reason: string;
  createdAt: Date;
}

export interface MovementFilter {
  from: Date;   // inclusive
  to: Date;     // exclusive
  batchSize?: number;
}

// Keyset loop: constant memory, one query per batch, stops reading when the consumer stops.
export async function* iterateMovements({ from, to, batchSize = 2000 }: MovementFilter): AsyncGenerator<MovementRow> {
  let after = 0n;
  for (;;) {
    const rows = await prisma.stockMovement.findMany({
      where: { id: { gt: after }, createdAt: { gte: from, lt: to } },
      orderBy: { id: 'asc' },
      take: batchSize,
      select: { id: true, delta: true, reason: true, createdAt: true, product: { select: { sku: true } } },
    });
    for (const r of rows) yield { id: r.id, sku: r.product.sku, delta: r.delta, reason: r.reason, createdAt: r.createdAt };
    if (rows.length < batchSize) return;
    after = rows[rows.length - 1]!.id;
  }
}
```

`src/modules/reports/reports.controller.ts`:

```ts
import { Readable } from 'node:stream';
import { pipeline } from 'node:stream/promises';
import type { Request, Response } from 'express';
import { z } from 'zod';

import { csvChunks } from '../../lib/csv.js';
import { iterateMovements } from './movements.repository.js';

const querySchema = z
  .object({ from: z.coerce.date(), to: z.coerce.date() })
  .refine((q) => q.from < q.to, { message: 'from must be before to', path: ['from'] })
  .refine((q) => q.to.getTime() - q.from.getTime() <= 366 * 24 * 3600 * 1000, { message: 'range is at most 366 days', path: ['to'] });

export async function exportMovements(req: Request, res: Response): Promise<void> {
  const { from, to } = querySchema.parse(req.query);           // ZodError → 422 through the error middleware (Day 31)
  const stamp = `${from.toISOString().slice(0, 10)}_${to.toISOString().slice(0, 10)}`;

  res.setHeader('Content-Type', 'text/csv; charset=utf-8');
  res.setHeader('Content-Disposition', `attachment; filename="stock-movements-${stamp}.csv"`);
  res.setHeader('Cache-Control', 'no-store');

  const source = csvChunks(
    ['id', 'sku', 'delta', 'reason', 'createdAt'],
    iterateMovements({ from, to }),
    (m) => [m.id, m.sku, m.delta, m.reason, m.createdAt],
  );

  try {
    await pipeline(Readable.from(source), res);
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ERR_STREAM_PREMATURE_CLOSE') {
      req.log.info({ route: 'stock-movements.csv' }, 'client closed the download early');   // normal, not an error
      return;
    }
    throw err;   // Express 5 forwards it; the error middleware must check res.headersSent (Day 24)
  }
}
```

Mount it as `GET /v1/reports/stock-movements.csv`. Until `requireAuth` (Day 59) and `requireRole` (Day 62) exist, guard it with a temporary check you delete later (a header or an environment flag), so the route is not open by accident.

`src/middlewares/error-handler.ts` (the line that matters today):

```ts
export const errorHandler: ErrorRequestHandler = (err, req, res, next) => {
  if (res.headersSent) return next(err);   // too late for JSON: let Express close the connection
  // …map AppError / ZodError to the envelope as on Day 25…
};
```

## Build (20 min)

**Goal:** a constant-memory CSV export of the stock ledger, with correct CSV rules and behavior under failure.

**Steps**

1. Seed 200,000 `stock_movements` rows (a script with `generate_series`, as in Day 39) over products whose SKUs include a comma (`A,B`), a double quote (`say "hi"`) and a formula-looking text (`=HYPERLINK("http://x","y")`).
2. Implement `csv.ts`, `iterateMovements` and the controller above. Add a unit-style check (`scripts/csv-check.mjs`, plain `node:assert`) for `csvField`: a comma, a quote, a newline, an `=cmd` text, the number `-5` (unchanged), `null` (empty) and a `Date`.
3. Measure memory: run the server with `node --import tsx src/server.ts` (or your usual command), request the 200,000-row export and sample `process.memoryUsage().rss` (log it every 100 ms in a temporary debug interval). Then write a temporary **buffered** variant (`findMany` all, `join`) and compare the peaks. Record both numbers in `notes/day-055.md`.
4. **Batch size experiment:** time the generator alone (no HTTP) for batch sizes 100, 1,000, 5,000 and 20,000 and record total time and the longest event-loop gap (a 5 ms interval timer, as above). Pick a default and justify it in one sentence.
5. **Index experiment:** request a one-day range, run `EXPLAIN (ANALYZE, BUFFERS)` on the batch query, then add `CREATE INDEX … ON stock_movements (created_at, id)` through a migration (Day 45) and rewrite the loop to page on `(created_at, id)`. Compare plans and timings, and note when the original id-ordered version is still the better choice.
6. **Failure experiments** with `curl` and `node:http`: (a) an invalid range returns `422` JSON and no CSV; (b) make `iterateMovements` throw on the 5,000th row: confirm status `200` with a truncated body and a curl error, and that the error is logged once; (c) abort with Ctrl+C on a large export and confirm the server logs the disconnect at `info`, and that no further queries run (log each batch).
7. Decide and document snapshot behavior: write a short note in `notes/day-055.md` on whether this export needs `REPEATABLE READ`, and what the cost would be.

**Acceptance criteria**

```bash
curl -s -D - -o /tmp/m.csv "localhost:3000/v1/reports/stock-movements.csv?from=2026-01-01&to=2027-01-01" | grep -i -E '^(HTTP|content-type|content-disposition|cache-control|transfer-encoding)'
# HTTP/1.1 200 OK · text/csv; charset=utf-8 · attachment; filename="stock-movements-…csv" · no-store · chunked (no Content-Length)
head -c 3 /tmp/m.csv | xxd | head -1                          # ef bb bf: the UTF-8 BOM
wc -l /tmp/m.csv                                               # 200001 lines: the header plus one per row
grep -c ",\"'=HYPERLINK" /tmp/m.csv                              # at least 1: the formula-looking SKU was prefixed with ' and quoted
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/v1/reports/stock-movements.csv?from=2027-01-01&to=2026-01-01"   # 422
node scripts/csv-check.mjs                                     # all checks pass
```

<details>
<summary>Solution notes</summary>

- **Throwing mid-stream** for the failure test: add `if (n === 5000) throw new Error('boom')` inside the `for` loop of `iterateMovements` behind an environment flag. The client gets the first chunks, then `curl: (18) transfer closed with outstanding read data remaining` (or `(56)`/`(92)` depending on the platform). The server log shows one error with `headersSent: true`.
- **Page on `(created_at, id)`:** the `where` becomes `OR: [{ createdAt: { gt: t } }, { createdAt: t, id: { gt: id } }]` combined with the range, or a `$queryRaw` with a row comparison `WHERE (created_at, id) > ($1, $2)`; Prisma has no row-value comparison, so for this query raw SQL is the clean choice (Day 46 on `$queryRaw`).
- **Memory sampling:** `setInterval(() => peak = Math.max(peak, process.memoryUsage().rss), 100).unref()` and print `peak` when the request ends.
- **Which case favors the id-ordered loop:** a wide range (a big share of the table) where almost every row passes the filter; the primary key walk is then optimal and the extra index costs writes for nothing.

</details>

## Pitfalls

- **`findMany` without `take` on a table that grows.** Works in development, kills production.
- **`OFFSET` loops for exports.** Quadratic total work and unstable under concurrent writes.
- **Keyset on a non-unique column alone.** Duplicated or skipped rows at batch boundaries; always add the `id` tie-breaker.
- **Building the CSV with `array.join` "because it is only a few thousand rows".** Tables grow; the code outlives the assumption.
- **Ignoring backpressure** by calling `res.write` in a loop without waiting for `drain`: the response buffer grows without bound. Use `pipeline`.
- **Using `.pipe()`** and leaking the generator, the response and the connection when one side fails.
- **Trying to send a `500` after the first byte.** Check `res.headersSent`; design so the likely failures happen before it.
- **Treating `ERR_STREAM_PREMATURE_CLOSE` as an incident.** It is a user closing a tab.
- **Not quoting** commas, quotes and newlines, or hand-rolling quoting with a regex that misses `\r`.
- **No BOM** for Excel users with non-ASCII data; or a BOM in the middle because a second write added one.
- **Formula injection** from user-controlled text; and the opposite mistake of prefixing numbers, which turns `-5` into text.
- **Writing `0` or `null` for missing data.**
- **Floating-point money** in an export: print minor units as integers.
- **An unbounded synchronous export** that holds a pool connection and a snapshot for minutes. Limit it, or use a job.
- **Header values from raw user input** in `Content-Disposition` (quotes, CR/LF).
- **Compression middleware that buffers** the stream, so the user sees nothing for seconds.
- **`REPEATABLE READ` for convenience** on a long export without thinking about vacuum and pool capacity.

## Interview corner

**1. [J] How do you export a table with millions of rows without running out of memory?**
Read it in batches and write each batch to the output as you go: a keyset loop (`WHERE id > last ORDER BY id LIMIT n`) feeding a stream that goes to the HTTP response. Memory is bounded by the batch size, not the table size, and a slow client slows the reads through backpressure.
*Follow-up: why not `OFFSET`?* Each page rescans and discards all earlier rows, so the total work is quadratic, and rows shift if data changes during the export.

**2. [J] What is backpressure?**
A slow consumer telling a fast producer to pause. In Node, `write()` returns `false` when the buffer is full and the producer must wait for `drain`; `pipeline` and async iteration do this for you. Without it the data piles up in memory.
*Follow-up: where does it show up in an HTTP export?* The client's network speed pauses the response, which pauses the generator, which stops issuing database queries.

**3. [J] A CSV opened in Excel shows broken characters for non-English text. Why and what is the fix?**
Excel guesses the encoding of a `.csv` and does not assume UTF-8. A UTF-8 byte order mark (`EF BB BF`) at the start of the file makes it detect UTF-8.
*Follow-up: what else makes a CSV valid?* Quote fields with commas, quotes or line breaks, double the quotes inside, and use a consistent line ending.

**4. [M] What is CSV injection and how do you defend against it?**
When a cell's text begins with `=`, `+`, `-`, `@`, a tab or a CR, spreadsheet programs may evaluate it as a formula, which can exfiltrate data or run commands. If any exported text is user-controlled, prefix such text cells with a single quote (or otherwise neutralize them), while leaving real numbers alone. It protects the person opening the file.
*Follow-up: is escaping on export or validation on input the right place?* On export, because the same data is also legitimate in the database and in JSON; the danger belongs to the spreadsheet context.

**5. [M] The export fails after 200 MB were sent. What does the client see and what should the server do?**
The status line is already `200`, so no error status can be sent; the connection is closed mid-body (a truncated chunked response), and the client must detect the failure. The server destroys the response (`pipeline` does it), logs the error once, and the error handler must not try to write JSON when `res.headersSent` is true. To make failures rare, validate and authorize before the first byte and run the first query before sending headers.
*Follow-up: how can a user know a file is complete?* A trailer row with the row count, a checksum, or a manifest, because an intact-looking file can still have been cut at a line boundary by an intermediary.

**6. [M] How consistent is a streamed export of a table that is being written to?**
Each batch is its own statement and sees what is committed at its start (`READ COMMITTED`), so the export is not a point-in-time snapshot: late inserts may or may not appear and updates to already exported rows are missed. For an append-only ledger read by `id` that is often fine. For a true snapshot use one `REPEATABLE READ` transaction or a replica, accepting a long-lived connection and snapshot that delays vacuum.
*Follow-up: what does a long snapshot cost the database?* Dead rows newer than the snapshot cannot be removed, so tables and indexes bloat while it is open.

**7. [M] How would you choose a batch size?**
Measure. Too small wastes round trips (100 rows was about 2.6× slower than 2,000 in my test); too large parses a big result in one synchronous step that stalls the event loop and increases memory (50,000 rows stalled over 100 ms). A few thousand rows is a typical starting point.
*Follow-up: how does the row width change the answer?* Wide rows (text blobs, joins) need smaller batches; bound batches by bytes as well as rows if widths vary a lot.

**8. [S] Users export a year of data and it takes minutes, blocks a pool connection and sometimes times out at the proxy. Redesign it.**
Stop doing it inside the request. Accept the request, create an export job (idempotent, keyed by parameters and user), process it in a worker that streams batches to a file in object storage (using `COPY` or the keyset loop), and let the client poll or receive a notification with a signed, expiring download link. Add limits per user, a retention period for files, progress reporting, resumability by the last key written, and run it against a replica so the primary is untouched. Keep small exports synchronous and streamed for convenience.
*Follow-up: what guarantees do you give if the worker crashes at row 7 million?* Jobs are idempotent and resumable from the last committed batch key (or restart into a new temp file and swap the name on success); the user never sees a partial file as complete.

## In a real codebase

The CSV exports of this service are the opposite of today's design, on purpose and for good reasons, and reading them shows the trade-off. [src/modules/analytics-funds/analytics-funds.controller.ts](../../../../src/modules/analytics-funds/analytics-funds.controller.ts) (`exportFunds`) awaits the service, which returns the whole file as one string, and then calls `res.send(csv)` with `Content-Type: text/csv` and `Content-Disposition: attachment`. The writer, [src/modules/analytics-core/analytics-csv.ts](../../../../src/modules/analytics-core/analytics-csv.ts) (`buildCsv`), implements the same rules as today's `csv.ts`: a UTF-8 BOM "so Excel reads the Persian text", CRLF line breaks, RFC 4180 quoting, `null` as an empty cell ("no data is never written as 0") and a prefix for text starting with `= + - @` or a tab/CR to stop spreadsheet formulas. It builds `[headers, ...rows].map(...).join(...)` in memory, which is fine here because the exports are bounded by design: the funds table is a few hundred rows, and the brokerage history export notes its own size ("~60k rows, ~5.9 MB CSV" and that "serializing the body is one synchronous step (stalls up to ~0.2 s, over the §6 50 ms guideline — known, not optimized)", CLAUDE.md §12). That sentence is the cost side of the buffered approach, written down as a known limit; a stock ledger that grows without bound would not be allowed to accept it.

The same repository shows the other two tools of today. [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) exports `yielder()`: it returns a function to `await` once per iteration, and it only yields (through `setImmediate`) when the current 20 ms slice is used up, so a long loop lets other requests through without paying a yield per row. And [src/modules/fund-series/fund-series.store.ts](../../../../src/modules/fund-series/fund-series.store.ts) defines `FUNDS_PER_QUERY = 75` with the comment that "a read of every fund goes in batches of this many, one after the other: Prisma parses a response in one synchronous step, so small responses let other requests run in between". That is batch-size reasoning for the event loop, the same stall column as the table above, applied to reads rather than exports. CLAUDE.md §6 turns both into rules ("large reads go in batches ... a loop that can run more than ~50 ms awaits `yielder()`"). Notice what differs from today's keyset loop: that store reads by a list of fund ids (`IN` batches) rather than paging by key, because its unit of work is "a fund", not "the next rows of a log".

## Further reading

- PostgreSQL documentation, "COPY" (`COPY ... TO STDOUT`) and "Cursors" (`DECLARE`, `FETCH`): https://www.postgresql.org/docs/current/sql-copy.html
- Node.js documentation, "Stream" (`stream.pipeline`, `Readable.from`, backpressure) and "Backpressuring in Streams": https://nodejs.org/docs/latest/api/stream.html
- RFC 4180, "Common Format and MIME Type for CSV Files": https://www.rfc-editor.org/rfc/rfc4180
- OWASP, "CSV Injection": https://owasp.org/www-community/attacks/CSV_Injection
- Markus Winand, "We need tool support for keyset pagination" (use-the-index-luke.com): https://use-the-index-luke.com/no-offset
