# Day 9: Buffers and encodings

**Day 9 · Phase 0: The server runtime · Week 2 · Level: Junior**

## Goal

By the end of today you can:

- explain what a `Buffer` is, how bytes relate to characters, and how UTF-8, hex, base64 and base64url encodings work;
- read a request body safely as bytes with a size limit and decode it correctly, including multi-byte characters split across chunks;
- avoid the classic Buffer bugs: unsafe allocation, shared views and per-chunk string decoding.

## Recall (10 min)

1. (Yesterday) What happens if an `EventEmitter` emits `'error'` and has no listener?
2. (Two days ago) Why do you write `./x.js` in a TypeScript import under `NodeNext`?
3. (A week ago, Day 2) Name three status codes in the 4xx range and when you use each.

<details>
<summary>Answers</summary>

1. Node throws the error; if nothing catches it, it is an uncaught exception and the process exits.
2. An ESM import must name the file that exists at runtime, which after compilation is `x.js`. TypeScript maps it back to `x.ts` for type checking.
3. For example 404 (no such resource), 409 (conflict with current state, such as a duplicate SKU), 422 (valid syntax but fails validation). Also 400, 401, 403, 405, 413, 415, 429.

</details>

## Concept (25 min)

### Bytes, not characters

Networks and files carry **bytes** (integers 0–255). A string is an abstraction: a sequence of characters that needs an **encoding** to become bytes and back. Everything a server receives, an HTTP body, a file, a TCP packet, a database wire message, arrives as bytes first. Decoding it into a string is a separate step that can go wrong.

JavaScript strings are sequences of UTF-16 code units, so `'a'.length` is 1, but `'😀'.length` is 2 and `'سلام'.length` is 4. The number of **bytes** the same text occupies depends on the encoding:

| Text | Characters (code points) | UTF-8 bytes | UTF-16 bytes |
| ---- | ------------------------ | ----------- | ------------ |
| `abc` | 3 | 3 | 6 |
| `é` | 1 | 2 | 2 |
| `سلام` | 4 | 8 | 8 |
| `😀` | 1 | 4 | 4 |

### The Buffer

A `Buffer` is Node's type for a fixed-length sequence of bytes. It is a subclass of `Uint8Array` (the standard typed array), with extra methods for encodings and for reading and writing numbers. Its memory is allocated outside the V8 heap (it counts under `external`/`arrayBuffers` in `process.memoryUsage()`), so a large buffer does not appear in `heapUsed`, but it does count against the process's RSS and a container's memory limit.

Creating buffers:

```ts
const a = Buffer.from('héllo', 'utf8');          // from a string: 6 bytes
const b = Buffer.from([0x48, 0x69]);             // from an array of bytes: "Hi"
const c = Buffer.alloc(16);                      // 16 bytes, all zero (safe)
const d = Buffer.allocUnsafe(16);                // 16 bytes with OLD MEMORY CONTENTS (fast, dangerous)
const e = Buffer.concat([a, b]);                 // join several
```

`Buffer.allocUnsafe` skips zero-filling for speed, so the buffer may contain leftovers from memory used earlier in the process: secrets from other requests, for example. Use it only when you overwrite every byte before anyone can read it. Default to `Buffer.alloc`. The old `new Buffer(n)` constructor is deprecated for exactly this reason; never use it.

Working with them:

```ts
a.length;                       // 6, the number of BYTES
a.toString('utf8');             // 'héllo'
a.subarray(0, 2);               // a VIEW of the same memory, not a copy
Buffer.from(a.subarray(0, 2));  // a copy
a.equals(Buffer.from('héllo')); // true
a.indexOf('l');                 // search
a.readUInt16BE(0);              // read numbers; also readUInt32LE, readBigUInt64BE, writeUInt32BE ...
```

Two gotchas with views: `slice` and `subarray` return a **view**. Changing the view changes the original, and the view keeps the entire original memory alive (a 10-byte view of a 100 MB buffer pins 100 MB). Copy with `Buffer.from(view)` when you want to keep a small piece beyond the lifetime of the large one.

Small buffers (under about 4 KiB, from `Buffer.from` or `allocUnsafe`) are cut from a shared 8 KiB pool, so two unrelated small buffers can share an `ArrayBuffer`. This is why `buf.buffer` is not a safe way to get "just my bytes".

### Encodings

| Encoding | What it is | Typical use |
| -------- | ---------- | ----------- |
| `utf8` | Unicode, 1–4 bytes per code point; ASCII is one byte. The default and the right choice for text | Everything: JSON, HTTP bodies, files |
| `utf16le` | 2 or 4 bytes per code point, little-endian | Windows protocols (NTLM, see below) |
| `latin1` | One byte per character, code points 0–255 | Legacy protocols, binary-to-string tricks |
| `ascii` | 7-bit; high bit stripped on decode | Avoid; use `utf8` or `latin1` |
| `hex` | Each byte as two characters `0`–`f` | Hashes, ids, debugging; output is 2× the size |
| `base64` | 3 bytes → 4 characters from `A–Z a–z 0–9 + /`, padded with `=` | Binary in text: emails, Basic auth, data in JSON; ~33% larger |
| `base64url` | base64 with `-` and `_` instead of `+` and `/`, no padding | Tokens in URLs and headers: JWT, cursors, ids |

Examples you can verify:

```ts
Buffer.from('Hi').toString('hex');             // '4869'
Buffer.from('Hello').toString('base64');       // 'SGVsbG8='
Buffer.from([0xfb, 0xff]).toString('base64');  // '+/8='
Buffer.from([0xfb, 0xff]).toString('base64url'); // '-_8'
Buffer.from('SGVsbG8=', 'base64').toString();  // 'Hello'
```

**Encoding is not encryption.** Base64 is trivially reversible. `Authorization: Basic dXNlcjpwYXNz` carries `user:pass` in the clear to anyone who sees the header. Never use it to "protect" data.

### Decoding bytes that arrive in pieces

A request body arrives as a sequence of **chunks**. Chunk boundaries are arbitrary: they depend on packet sizes, not on your data. If a multi-byte character is split across two chunks, converting each chunk to a string separately **corrupts it**:

```ts
const bytes = Buffer.from('سلام');           // 8 bytes: d8 b3 d9 84 d8 a7 d9 85
const chunk1 = bytes.subarray(0, 3);         // ends in the middle of the second character
const chunk2 = bytes.subarray(3);

chunk1.toString() + chunk2.toString();       // 'س��ام'  (U+FFFD replacement characters)
Buffer.concat([chunk1, chunk2]).toString();  // 'سلام'  (decode once, after joining the bytes)
```

Two correct strategies:

1. **Collect `Buffer` chunks, concatenate, decode once.** Simple and right for bounded bodies such as JSON requests.
2. **Use a streaming decoder** that carries incomplete bytes over to the next chunk: `new StringDecoder('utf8')` from `node:string_decoder`, or `stream.setEncoding('utf8')`, which uses one internally. Right when you process text incrementally (Day 10).

The bug "works in tests, garbles Persian or emoji in production under load" is nearly always the per-chunk decoding mistake.

### Reading request bodies safely

The raw `http` module hands you the body as a readable stream of `Buffer` chunks. A safe reader does four things:

1. Accumulates chunks as buffers.
2. **Enforces a size limit while reading**, not after: counting the bytes as they arrive, and stopping as soon as the limit is exceeded, so an attacker sending 5 GB cannot fill your memory. Respond `413 Content Too Large`.
3. Checks `Content-Length` early when it is present, and rejects at once if it exceeds the limit. (Do not trust it as the only check: chunked bodies have none.)
4. Decodes once, then parses, and maps failures to 400.

Express's `express.json({ limit: '100kb' })` does exactly this; today you build the mechanism by hand so you understand what it does and what the limit protects against.

### Binary protocols and number encoding

Some protocols define bytes by position: "bytes 0–3 are a length, bytes 4–7 an offset". You read them with `readUInt32BE` and friends. The suffix matters: **BE** = big-endian (most significant byte first; network byte order) and **LE** = little-endian (least significant first; x86 memory order). Reading with the wrong endianness yields a plausible but wrong number, a bug that survives casual testing when values are small. JavaScript numbers cannot represent every 64-bit integer exactly, so use the `BigInt` variants (`readBigUInt64LE`) for 64-bit fields.

### Standard web equivalents

`TextEncoder` and `TextDecoder` (available globally in Node) convert between strings and `Uint8Array`. `TextDecoder` has a streaming mode and an option to throw on invalid UTF-8 (`fatal: true`), which is useful when you must reject malformed input instead of silently inserting `U+FFFD`. `atob`/`btoa` exist for base64 but operate on binary strings; in Node use `Buffer`.

### Comparing secrets

Comparing two byte strings with `===` or `Buffer.equals` can stop at the first difference, so the time taken leaks how many leading bytes match: a **timing attack** on tokens and signatures. Use `crypto.timingSafeEqual(a, b)`, which takes constant time. It requires equal-length buffers and throws otherwise, so compare lengths first (or hash both sides to a fixed length). Day 57 and Day 69 use it. Generate secrets with `crypto.randomBytes(n)` or `crypto.randomUUID()`, never `Math.random()`.

## Code

### Encoding tour

`src/day09/encodings.ts`:

```ts
import { StringDecoder } from 'node:string_decoder';

const text = 'سلام';
const bytes = Buffer.from(text, 'utf8');

console.log('length (UTF-16 units):', text.length);            // 4
console.log('byteLength (UTF-8):', Buffer.byteLength(text));   // 8
console.log('hex:', bytes.toString('hex'));                    // d8b3d984d8a7d985
console.log('base64:', bytes.toString('base64'));
console.log('base64url:', bytes.toString('base64url'));

// per-chunk decoding bug vs. correct approaches
const chunk1 = bytes.subarray(0, 3);
const chunk2 = bytes.subarray(3);
console.log('wrong  :', chunk1.toString() + chunk2.toString());
console.log('concat :', Buffer.concat([chunk1, chunk2]).toString());

const decoder = new StringDecoder('utf8');
console.log('decoder:', decoder.write(chunk1) + decoder.write(chunk2) + decoder.end());

// views share memory
const original = Buffer.from('abcdef');
const view = original.subarray(0, 3);
view[0] = 0x5a;                                // 'Z'
console.log('original after editing view:', original.toString()); // 'Zbcdef'

// number encoding
const frame = Buffer.alloc(6);
frame.writeUInt16BE(513, 0);   // 0x0201 -> bytes 02 01
frame.writeUInt32LE(513, 2);   // bytes 01 02 00 00
console.log('frame:', frame.toString('hex'));          // 020101020000
console.log('read BE as LE:', frame.readUInt16LE(0));  // 258 (wrong on purpose)
```

Run it:

```bash
npx tsx src/day09/encodings.ts
```

Expected output (base64 values shown for your verification):

```text
length (UTF-16 units): 4
byteLength (UTF-8): 8
hex: d8b3d984d8a7d985
base64: 2LPZhNin2YU=
base64url: 2LPZhNin2YU
wrong  : س��ام
concat : سلام
decoder: سلام
original after editing view: Zbcdef
frame: 020101020000
read BE as LE: 258
```

(The `wrong` line may show different numbers of replacement characters depending on your terminal font.)

### A safe body reader

`src/body.ts`:

```ts
import type { IncomingMessage } from 'node:http';

export class HttpError extends Error {
  constructor(
    readonly status: number,
    readonly code: string,
    message: string,
  ) {
    super(message);
    this.name = 'HttpError';
  }
}

export interface ReadBodyOptions {
  limitBytes: number;
}

export async function readBody(req: IncomingMessage, { limitBytes }: ReadBodyOptions): Promise<Buffer> {
  const declared = Number(req.headers['content-length']);
  if (Number.isFinite(declared) && declared > limitBytes) {
    req.resume(); // drain so the client can read our error response
    throw new HttpError(413, 'PAYLOAD_TOO_LARGE', `Body exceeds ${limitBytes} bytes`);
  }

  const chunks: Buffer[] = [];
  let received = 0;
  for await (const chunk of req) {
    const buf = chunk as Buffer;
    received += buf.length;
    if (received > limitBytes) {
      req.resume();
      throw new HttpError(413, 'PAYLOAD_TOO_LARGE', `Body exceeds ${limitBytes} bytes`);
    }
    chunks.push(buf);
  }
  return Buffer.concat(chunks, received);
}

export async function readJson(req: IncomingMessage, options: ReadBodyOptions): Promise<unknown> {
  const contentType = req.headers['content-type'] ?? '';
  if (!contentType.toLowerCase().startsWith('application/json')) {
    throw new HttpError(415, 'UNSUPPORTED_MEDIA_TYPE', 'Content-Type must be application/json');
  }
  const body = await readBody(req, options);
  if (body.length === 0) throw new HttpError(400, 'EMPTY_BODY', 'Request body is empty');
  try {
    // TextDecoder with fatal:true rejects invalid UTF-8 instead of inserting U+FFFD
    const text = new TextDecoder('utf-8', { fatal: true }).decode(body);
    return JSON.parse(text) as unknown;
  } catch {
    throw new HttpError(400, 'INVALID_JSON', 'Body is not valid UTF-8 JSON');
  }
}
```

Notes on the choices: the limit is checked **both** against the declared `Content-Length` (cheap early exit) and against bytes actually received (protects chunked uploads); `req.resume()` discards the rest of the body so the connection is not stuck; the JSON is decoded once from the joined buffer; `fatal: true` rejects malformed UTF-8.

## Build (20 min)

**Goal:** give the lab a safe body reader and the encoding helpers you will reuse for ids and cursors.

**Steps**

1. Add `src/body.ts` from above to the lab. Use `readJson` in your Day 8 `POST /products/:id/stock` route in place of the quick reader, with a limit of 16 KiB. Map `HttpError` to its status in a small `try`/`catch` in the handler (a central error handler comes with Express on Day 24).
2. Create `src/encoding.ts` exporting:
   - `toBase64Url(input: Buffer | string): string` and `fromBase64Url(text: string): Buffer`;
   - `randomId(bytes = 16): string` returning `crypto.randomBytes(bytes).toString('hex')`;
   - `encodeCursor(value: unknown): string` (JSON → UTF-8 → base64url) and `decodeCursor<T>(cursor: string): T | undefined` returning `undefined` for malformed input instead of throwing.
3. Create `scripts/split-utf8.mjs`, which opens a TCP socket to your server and sends one POST whose JSON body contains Persian text, **splitting the TCP write in the middle of a multi-byte character** with a 100 ms pause between the parts. Print the server's reply.
4. Create `scripts/big-body.sh` (or run by hand) to send 1 MiB of data and observe the 413.

**Acceptance criteria**

```bash
# body limit with declared length
head -c 100000 /dev/zero | tr '\0' 'a' | curl -s -o /dev/null -w '%{http_code}\n' \
  -X POST localhost:3000/products/1/stock -H 'Content-Type: application/json' --data-binary @-
# 413

# wrong content type
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products/1/stock \
  -H 'Content-Type: text/plain' -d '{"delta":1}'
# 415

# invalid JSON
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/products/1/stock \
  -H 'Content-Type: application/json' -d '{bad'
# 400

# chunked upload (no Content-Length) that exceeds the limit is cut off too
head -c 100000 /dev/zero | tr '\0' 'a' | curl -s -o /dev/null -w '%{http_code}\n' \
  -X POST localhost:3000/products/1/stock -H 'Content-Type: application/json' \
  -H 'Transfer-Encoding: chunked' --data-binary @-
# 413

node scripts/split-utf8.mjs
# prints the server's reply including the intact Persian text

npx tsx -e "import {encodeCursor,decodeCursor} from './src/encoding.ts'; const c=encodeCursor({id:42,at:'x'}); console.log(c, decodeCursor(c), decodeCursor('%%%'))"
# prints a base64url string, {id:42,at:'x'}, undefined
```

<details>
<summary>Solution</summary>

`src/encoding.ts`:

```ts
import { randomBytes } from 'node:crypto';

export function toBase64Url(input: Buffer | string): string {
  return (typeof input === 'string' ? Buffer.from(input, 'utf8') : input).toString('base64url');
}

export function fromBase64Url(text: string): Buffer {
  return Buffer.from(text, 'base64url');
}

export function randomId(bytes = 16): string {
  return randomBytes(bytes).toString('hex');
}

export function encodeCursor(value: unknown): string {
  return toBase64Url(JSON.stringify(value));
}

export function decodeCursor<T>(cursor: string): T | undefined {
  try {
    if (!/^[A-Za-z0-9_-]+$/.test(cursor)) return undefined;
    return JSON.parse(fromBase64Url(cursor).toString('utf8')) as T;
  } catch {
    return undefined;
  }
}
```

`Buffer.from(text, 'base64url')` is lenient: it ignores characters it does not understand, so the regular expression check is what rejects `%%%`. A cursor is **client-controlled input**: a decoded cursor must still be validated (shape and types) before use; Day 30 does that with Zod.

`scripts/split-utf8.mjs`:

```js
import net from 'node:net';

const body = Buffer.from(JSON.stringify({ delta: 1, note: 'سلام دنیا' }), 'utf8');
const splitAt = body.indexOf(Buffer.from('سلام')) + 1; // one byte into a two-byte character

const head =
  'POST /products/1/stock HTTP/1.1\r\n' +
  'Host: localhost:3000\r\n' +
  'Content-Type: application/json\r\n' +
  `Content-Length: ${body.length}\r\n` +
  'Connection: close\r\n\r\n';

const socket = net.connect(3000, 'localhost', () => {
  socket.write(head);
  socket.write(body.subarray(0, splitAt));
  setTimeout(() => socket.write(body.subarray(splitAt)), 100);
});
socket.on('data', (d) => process.stdout.write(d));
socket.on('error', (e) => console.error(e.message));
```

To see the text come back intact, make the stock route echo `note` in its JSON response (`{ id, onHand, note }`), and compare with the broken per-chunk approach by temporarily building the body as `body += chunk.toString()`.

</details>

## Pitfalls

- **Decoding each chunk separately.** Corrupts multi-byte characters at chunk boundaries. Join first, or use `StringDecoder`/`setEncoding`.
- **`Buffer.allocUnsafe` for something you send out.** Leaks memory contents. Use `alloc`.
- **Treating `slice`/`subarray` as copies.** Edits propagate, and memory is pinned.
- **`string.length` as a byte count.** Wrong for non-ASCII text (`Content-Length`, size limits, database column sizes).
- **Size limit after the full read.** The memory is already spent. Enforce while streaming.
- **Trusting `Content-Length` alone.** Chunked requests have none, and a client can lie. Count the bytes you actually receive.
- **Base64 as security.** It is an encoding. Also, standard base64 contains `+`, `/` and `=`, which are troublesome in URLs; use `base64url`.
- **Wrong endianness.** Plausible numbers that are wrong; test with values greater than 255.
- **Storing a JWT-sized or cursor-sized value as a Buffer slice of a large buffer**: keeps the large buffer alive.
- **Comparing secrets with `===`.** Use `timingSafeEqual`.

## Interview corner

**1. [J] What is a Buffer in Node.js, and when do you need one?**
A fixed-length sequence of bytes (a `Uint8Array` subclass) for handling binary data: network packets, files, request bodies before decoding, hashes and cryptographic output. I need it whenever I deal with bytes rather than text, or when the encoding matters, such as base64, hex or UTF-16.
*Follow-up: what is the difference between `Buffer.alloc` and `Buffer.allocUnsafe`?* `alloc` zero-fills; `allocUnsafe` does not, so it can expose old memory contents. Use it only when every byte is overwritten before use.

**2. [J] What is the difference between base64 and encryption?**
Base64 only changes representation, turning bytes into text, and anyone can reverse it. Encryption needs a secret key to reverse. Base64 is used to carry binary data in text channels; it provides no confidentiality.
*Follow-up: why `base64url`?* It uses `-` and `_` and drops padding, so the result is safe in URLs, headers and filenames, as in JWTs and pagination cursors.

**3. [J] Why can `Content-Length` computed with `str.length` be wrong?**
`length` counts UTF-16 code units, `Content-Length` counts bytes. For non-ASCII text they differ, so the header would be too small and the client would truncate the response. Use `Buffer.byteLength(str)`.
*Follow-up: how many bytes is a Persian letter in UTF-8?* Two, for the common Arabic-script range; emoji take four.

**4. [M] How do you read a request body safely?**
Collect the chunks as buffers with a running byte count, reject early if `Content-Length` exceeds the limit, stop and respond 413 as soon as the received bytes exceed it (chunked bodies have no declared length), drain the rest, join the buffers, decode once as UTF-8, and parse with error handling that maps invalid input to 400. In Express this is what `express.json({ limit })` does.
*Follow-up: what happens without a limit?* A client can send a huge or endless body and exhaust memory: a cheap denial-of-service.

**5. [M] A service garbles Persian and emoji text only under load. Why?**
Likely the code converts each incoming chunk to a string and concatenates. Under load, chunk boundaries fall inside multi-byte characters; each partial character is decoded as a replacement character. The fix is to concatenate the buffers and decode once, or use a `StringDecoder`/`setEncoding('utf8')` on the stream.
*Follow-up: why did tests not catch it?* Small test bodies arrive in one chunk. A test that splits a body inside a multi-byte character reproduces it.

**6. [M] Why use `crypto.timingSafeEqual` to compare tokens?**
A normal comparison returns at the first mismatched byte, so response time reveals how much of a secret an attacker has guessed correctly, which allows incremental guessing. `timingSafeEqual` takes the same time regardless of where the difference is. It needs same-length inputs, so I compare lengths first, or compare digests (such as HMACs) of both values.
*Follow-up: is this realistic over a network?* Timing differences are small and noisy, but they have been exploited in practice, and the fix costs nothing.

**7. [S] Your service accepts file uploads up to 2 GB through a JSON-with-base64 endpoint. What is wrong, and what do you change?**
Base64 inflates the data by a third, the whole request must be buffered before parsing JSON, and decoding creates more copies: several multiples of the file size in memory per request, so a few concurrent uploads exhaust a container. Use a multipart or raw streaming upload piped to object storage (or a presigned URL so bytes never touch the service), with size limits, content-type checks and backpressure. Memory per request stays constant regardless of file size.
*Follow-up: where does buffer memory show up in monitoring?* In RSS and `external`/`arrayBuffers`, not in `heapUsed`, so a heap graph alone looks healthy while the container is killed for exceeding its memory limit.

**8. [S] What risks come from `Buffer` views and the shared pool?**
`subarray` returns a view into the same memory: mutations propagate, and a small view keeps a large parent alive, which is a memory leak when views are cached. Small buffers share a pool, so `buf.buffer` exposes neighbours' bytes: never send or hash `buf.buffer`, always use the buffer itself (or `byteOffset`/`byteLength` carefully). Unsafe allocation can leak memory contents. In long-lived structures such as caches I copy slices with `Buffer.from(view)` and use `alloc` for outgoing data.
*Follow-up: how would you detect such a leak?* Heap snapshots show retained `ArrayBuffer`s much larger than the data you intended to hold, and `process.memoryUsage().arrayBuffers` trends upward.

## In a real codebase

[src/lib/ntlm.ts](../../../../src/lib/ntlm.ts) implements the NTLM authentication handshake used to sign in to the SEBA report server, and it is a compact tour of this lesson, because NTLM messages are binary structures. `Buffer.from(text, 'utf16le')` converts passwords to the UTF-16 encoding the protocol requires; `writeUInt16LE`, `writeUInt32LE` and `writeBigUInt64LE` write the length, offset and timestamp fields in little-endian order (the code even builds a Windows FILETIME from `Date.now()` with `BigInt`, since the value exceeds 2^53); `readSecurityBuffer` reads a length and offset pair from a message and checks `offset + length > message.length` before slicing, which is precisely the bounds check a parser of untrusted bytes must make. In `parseChallengeMessage` the server challenge is copied with `Buffer.from(message.subarray(24, 32))`, so that the small field does not keep the whole message alive and later changes to the original cannot affect it. Also look at `src/lib/http-get.ts`, which collects response chunks into a `Buffer[]` and calls `Buffer.concat(chunks).toString('utf8')` once at the end, the correct "join, then decode" pattern.

## Further reading

- Node.js docs, Buffer: https://nodejs.org/api/buffer.html
- Node.js docs, `string_decoder`: https://nodejs.org/api/string_decoder.html
- MDN, TextDecoder: https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder
