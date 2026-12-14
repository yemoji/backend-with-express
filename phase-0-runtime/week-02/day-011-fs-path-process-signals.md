# Day 11: `fs`, `path` and `process`

**Day 11 · Phase 0: The server runtime · Week 2 · Level: Junior**

## Goal

By the end of today you can:

- use the three styles of the `fs` API correctly (and know which belongs in a server), and write a file atomically;
- read configuration from environment variables and command-line arguments, and set meaningful exit codes;
- explain what signals are, why `SIGTERM` matters for deployments, and write a handler that shuts a server down cleanly.

## Recall (10 min)

1. (Yesterday) What does `write()` returning `false` mean, and what should the writer do?
2. (Two days ago) Why is `Buffer.allocUnsafe` risky?
3. (Ten days ago, Day 1) What is the difference between a port and a socket?

<details>
<summary>Answers</summary>

1. The writable's internal buffer is above its `highWaterMark`. The writer must stop writing until the `'drain'` event; ignoring it queues unbounded data in memory.
2. It does not zero the memory, so the buffer can contain leftovers from earlier use, such as secrets from other requests. Use `Buffer.alloc`, or overwrite every byte before use.
3. A port is a number the OS uses to route incoming data to a process. A socket is the endpoint object; a connection is identified by the four values source IP, source port, destination IP, destination port, so one server port can serve many clients.

</details>

## Concept (25 min)

### `fs`: three styles, one rule

The `node:fs` module has three versions of every operation:

| Style | Example | Behavior |
| ----- | ------- | -------- |
| Synchronous | `fs.readFileSync(path)` | **Blocks the event loop** until done |
| Callback | `fs.readFile(path, cb)` | Runs on the thread pool; calls back later |
| Promise | `import { readFile } from 'node:fs/promises'` | Same, with `await` |

The rule from Day 4: **in a request path, use the promise API.** Synchronous calls are acceptable at **startup** (reading a config file or a TLS certificate before the server listens) and in short scripts, because nothing else is waiting. The same call inside a handler stalls every other request for its duration.

Commonly used operations (promise API):

```ts
import { readFile, writeFile, appendFile, mkdir, readdir, stat, rm, rename, access, open } from 'node:fs/promises';

const text = await readFile('data/products.json', 'utf8');            // string (with encoding), Buffer without
await writeFile('out.txt', 'hello\n');                                 // creates or truncates
await appendFile('log.txt', 'line\n');
await mkdir('data/exports', { recursive: true });                      // like mkdir -p, no error if present
const names = await readdir('data');                                   // string[]
const info = await stat('data/products.json');                         // size, mtime, isFile()
await rm('tmp', { recursive: true, force: true });                     // like rm -rf
await rename('a.tmp', 'a.json');                                       // move/rename
```

**Errors have codes.** A failed call throws an error with a `code` string; branch on it, never on the message:

| Code | Meaning |
| ---- | ------- |
| `ENOENT` | No such file or directory |
| `EEXIST` | Already exists (exclusive create) |
| `EACCES`, `EPERM` | Permission denied |
| `EISDIR`, `ENOTDIR` | Expected a file/directory and found the other |
| `ENOTEMPTY` | Directory not empty |
| `EMFILE` | Too many open files in this process (a descriptor leak or a very high concurrency) |
| `ENOSPC` | No space left on the device |

```ts
try {
  return JSON.parse(await readFile(file, 'utf8'));
} catch (err) {
  if ((err as NodeJS.ErrnoException).code === 'ENOENT') return defaultValue;  // first run
  throw err;                                                                   // anything else is a real problem
}
```

#### Check-then-act is a race

```ts
if (!(await exists(file))) await writeFile(file, data);     // BUG: between the two calls, another process may create it
```

Between the check and the action, the world can change (a **TOCTOU** race: time of check to time of use). Make the operation itself conditional instead: open with the `wx` flag (create exclusively; fails with `EEXIST` if present) and handle the error.

```ts
try {
  await writeFile(file, data, { flag: 'wx' });
} catch (err) {
  if ((err as NodeJS.ErrnoException).code !== 'EEXIST') throw err;
}
```

#### Writing a file atomically

`writeFile` truncates the target first and then writes. If the process crashes, or the disk fills up, or the power fails in the middle, the file is left **half-written**: corrupted JSON that will not parse on the next start. The standard fix is **write to a temporary file in the same directory, then rename it over the target**. A rename within one filesystem is atomic on POSIX systems: readers see either the complete old file or the complete new one, never a mixture.

```ts
async function writeFileAtomic(target: string, data: string): Promise<void> {
  const tmp = `${target}.${process.pid}.tmp`;
  const handle = await open(tmp, 'w');
  try {
    await handle.writeFile(data, 'utf8');
    await handle.sync();              // flush to disk (fsync) so the data is durable before the rename
  } finally {
    await handle.close();
  }
  await rename(tmp, target);
}
```

Details: the temp file must be on the **same filesystem** as the target (hence the same directory) or `rename` fails with `EXDEV`; `sync()` makes it durable against power loss, and costs time; on Windows `rename` over an existing file generally works in Node, but can fail with `EPERM` if another process has the file open. Databases use the same idea at larger scale (write-ahead logs).

### `path`: never concatenate paths with `+`

```ts
import path from 'node:path';

path.join('data', 'exports', '..', 'a.csv');        // 'data/a.csv'  (joins and normalizes)
path.resolve('data', 'a.csv');                      // '/home/you/stockroom/data/a.csv'  (absolute, from cwd)
path.basename('/x/y/report.csv');                   // 'report.csv'
path.basename('/x/y/report.csv', '.csv');           // 'report'
path.extname('report.tar.gz');                      // '.gz'
path.dirname('/x/y/report.csv');                    // '/x/y'
path.sep;                                           // '/' on POSIX, '\\' on Windows
```

`path` follows the current platform's rules. Use `path.posix` or `path.win32` explicitly when you work with paths of the other kind (for example object-storage keys, which always use `/`). **Resolving a path built from user input is a security issue**: `path.join('uploads', '../../etc/passwd')` escapes the directory. Day 68 covers the defense (resolve, then verify the result starts with the base directory); for today, remember never to pass client-provided names straight to `fs`.

Relative paths are resolved against `process.cwd()`, the directory the process was started in, which differs between `npm run dev`, a container and a service manager. For files that belong to your code, derive paths from `import.meta.dirname`.

### `process`: the running program

`process` is a global object, an `EventEmitter`, describing the current process and its environment.

| Property | What it gives you |
| -------- | ----------------- |
| `process.argv` | Command-line arguments: `[node path, script path, ...yours]` |
| `process.env` | Environment variables: an object of **strings** (or `undefined`) |
| `process.cwd()` | Working directory |
| `process.pid` | Process id |
| `process.platform`, `process.arch`, `process.version` | `linux`/`win32`/`darwin`, `x64`/`arm64`, `v22.x.x` |
| `process.uptime()`, `process.hrtime.bigint()` | Time since start; monotonic high-resolution clock |
| `process.memoryUsage()` | `rss`, `heapTotal`, `heapUsed`, `external`, `arrayBuffers` |
| `process.exit(code)`, `process.exitCode` | Terminate |
| `process.on(...)` | Signals and lifecycle events |

#### Environment variables

An environment variable is a string key and string value that the operating system hands to a process when it starts. It is how you configure a process without changing its code: the same build runs in development, staging and production with different `DATABASE_URL`s. This is the third factor of the *twelve-factor app* (config in the environment, Day 33).

Facts that cause bugs:

- **Values are always strings or `undefined`.** `process.env.PORT` is `'3000'`, not `3000`. `process.env.DEBUG = false` stores the string `'false'`, which is truthy. Parse and validate into proper types once, at startup (Day 33).
- Assigning `undefined` stores the string `'undefined'`. Use `delete process.env.X`.
- A missing variable is `undefined`; an empty one (`FOO=`) is `''`. Treat them deliberately.
- Variable names are case-sensitive on POSIX, case-insensitive on Windows.
- Secrets in environment variables can leak: through `/proc/<pid>/environ`, crash dumps, child processes (which inherit them) and logging of `process.env`. Do not log the whole object.

Loading a `.env` file: Node can do it natively, with `node --env-file=.env src/server.js` (Node 20.6+) or the API `process.loadEnvFile('.env')`. In `--env-file` mode a variable already set in the real environment takes precedence over the file. No library is needed.

> Verify: confirm in the Node `--env-file` documentation for your version that variables already present in the environment are not overridden by the file, and that `process.loadEnvFile()` is available in your release (added in 20.12/21.7).

`.env` files hold **local development** values and are never committed. A `.env.example` with fake values is committed so others know which variables exist.

#### Exit codes

When a process ends it returns an integer **exit code** to its parent. `0` means success; anything else means failure. Shells use `$?`; CI systems, Docker and orchestrators decide what to do from it (a non-zero exit of a container triggers a restart or marks a job as failed).

| Code | Convention |
| ---- | ---------- |
| 0 | Success |
| 1 | General failure, also Node's code for an uncaught exception |
| 2 | Misuse (invalid arguments), by convention |
| 128 + N | Terminated by signal N: **130** = SIGINT (2), **143** = SIGTERM (15), **137** = SIGKILL (9), often an out-of-memory kill in containers |

Two ways to exit:

```ts
process.exitCode = 1;     // set the code and let the process finish its pending work naturally
process.exit(1);          // terminate NOW: pending asynchronous work is abandoned
```

Prefer `exitCode`. `process.exit()` stops immediately: unflushed log output, open database transactions and buffered writes are lost (writing to a pipe can be asynchronous, so even your last log line may disappear). Use `process.exit()` only after you have done your cleanup, or for an unrecoverable startup failure (an invalid configuration), where nothing is in flight.

The `'exit'` event handler runs as the process ends, but only **synchronous** code runs there; the event loop is gone.

### Signals

A **signal** is a small notification the operating system (or another process) delivers to a process, carrying only its type. The kernel interrupts normal execution and runs the process's handler for that signal, or applies the default action. Signals you need to know:

| Signal | Sent when | Default action | Can you handle it? |
| ------ | --------- | -------------- | ------------------ |
| `SIGINT` | You press Ctrl+C | Terminate | Yes |
| `SIGTERM` | A polite request to terminate: `kill <pid>`, `docker stop`, Kubernetes, systemd, deploy tools | Terminate | **Yes: this is the one to handle** |
| `SIGKILL` | `kill -9`, the OOM killer, `docker stop` after its grace period | Terminate immediately | **No.** It cannot be caught |
| `SIGHUP` | The terminal closed; some daemons use it to reload config | Terminate | Yes |
| `SIGUSR1`/`SIGUSR2` | Application-defined; Node uses `SIGUSR1` to start the inspector, some tools use `SIGUSR2` to restart | Terminate (Node: inspector) | Yes |

Node exposes them as events on `process`:

```ts
process.on('SIGTERM', () => {
  console.log('SIGTERM received, shutting down');
  // ... cleanup, then exit
});
```

**Once you install a handler, the default action (exit) no longer happens.** If your handler does not end the process, `kill <pid>` appears to do nothing. Conversely, with no handler, `SIGTERM` kills the process instantly, in the middle of whatever it was doing: half-written files, requests cut off, database work abandoned.

**Why this matters.** Deployments restart processes: a new version rolls out, an instance is scaled in, a node is drained. The orchestrator sends `SIGTERM`, waits a **grace period** (Docker's default is 10 s, Kubernetes' is 30 s), and then sends `SIGKILL`. A service that handles `SIGTERM` can use the grace period to finish in-flight requests, stop taking new ones, flush logs and close database connections: a *graceful shutdown*. A service that does not drops requests on every deployment. The full design is Day 80; today you write the skeleton:

```ts
let shuttingDown = false;

function shutdown(signal: string): void {
  if (shuttingDown) return;                 // ignore repeated signals
  shuttingDown = true;
  console.log(`${signal}: closing server`);

  server.close((err) => {                   // stops accepting; calls back when open connections end
    process.exit(err ? 1 : 0);
  });

  setTimeout(() => {                        // safety net: never hang forever
    console.error('forced exit after timeout');
    process.exit(1);
  }, 10_000).unref();                       // unref: this timer alone must not keep the process alive
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

`server.close()` stops listening and waits for existing connections to finish. In current Node versions it also closes idle keep-alive connections; connections still serving a request are allowed to finish. Without that, an idle keep-alive connection would hold the shutdown open until its timeout.

> Verify: `http.Server.close()` closes idle connections since Node 19; use `server.closeAllConnections()` to force the rest. Check the `http` docs for your version.

**Windows note.** Windows has no real signals. In Node on Windows, `SIGINT` (Ctrl+C) is delivered to your handler, and `SIGBREAK` (Ctrl+Break) too, but `process.kill(pid, 'SIGTERM')` and `taskkill` end the process **unconditionally**, without running your `SIGTERM` handler. Test graceful shutdown with Ctrl+C on Windows, or in WSL or Docker, where real `SIGTERM` is delivered.

## Code

### `fs`, `path` and atomic writes

`src/day11/fs-tour.ts`:

```ts
import { mkdir, readFile, rm, stat, writeFile } from 'node:fs/promises';
import path from 'node:path';

import { writeFileAtomic } from './atomic.js';

const dir = path.join(import.meta.dirname, '..', '..', 'data', 'day11');
await mkdir(dir, { recursive: true });

const file = path.join(dir, 'config.json');
await writeFileAtomic(file, JSON.stringify({ version: 1 }, null, 2));
console.log('read back:', await readFile(file, 'utf8'));
console.log('size:', (await stat(file)).size, 'bytes');

try {
  await readFile(path.join(dir, 'missing.json'), 'utf8');
} catch (err) {
  console.log('code for a missing file:', (err as NodeJS.ErrnoException).code);   // ENOENT
}

try {
  await writeFile(file, 'second', { flag: 'wx' });                               // exclusive create
} catch (err) {
  console.log('code for an existing file:', (err as NodeJS.ErrnoException).code); // EEXIST
}

await rm(dir, { recursive: true, force: true });
```

`src/day11/atomic.ts`:

```ts
import { open, rename } from 'node:fs/promises';

export async function writeFileAtomic(target: string, data: string): Promise<void> {
  const tmp = `${target}.${process.pid}.tmp`;
  const handle = await open(tmp, 'w');
  try {
    await handle.writeFile(data, 'utf8');
    await handle.sync();
  } finally {
    await handle.close();
  }
  await rename(tmp, target);
}
```

Run `npx tsx src/day11/fs-tour.ts`. Expected output:

```text
read back: {
  "version": 1
}
size: 19 bytes
code for a missing file: ENOENT
code for an existing file: EEXIST
```

### Exit codes and signals from the shell

```bash
node -e "process.exitCode = 3"; echo "exit code: $?"
# exit code: 3

node -e "process.exit(0); console.log('never printed')"; echo "exit code: $?"
# exit code: 0

node -e "setInterval(() => {}, 1000)" & PID=$!; sleep 0.5; kill -TERM $PID; wait $PID; echo "exit code: $?"
# exit code: 143   (128 + 15: killed by SIGTERM; run in Git Bash/WSL/Linux/macOS)
```

### A server that shuts down gracefully

`src/day11/graceful.ts`:

```ts
import http from 'node:http';

const port = Number(process.env.PORT ?? 3000);

const server = http.createServer((req, res) => {
  if (req.url === '/slow') {
    setTimeout(() => res.end('finished slow work\n'), 3000);   // a request that is in flight during shutdown
    return;
  }
  res.end('ok\n');
});

let shuttingDown = false;
function shutdown(signal: string): void {
  if (shuttingDown) {
    console.log(`${signal} again: exiting now`);
    process.exit(1);
  }
  shuttingDown = true;
  console.log(`${signal}: no new connections, waiting for in-flight requests`);
  server.close((err) => {
    console.log('server closed', err ?? '');
    process.exit(err ? 1 : 0);
  });
  setTimeout(() => {
    console.error('timeout: forcing exit');
    process.exit(1);
  }, 10_000).unref();
}

process.on('SIGINT', () => shutdown('SIGINT'));
process.on('SIGTERM', () => shutdown('SIGTERM'));

server.listen(port, () => console.log(`pid ${process.pid} listening on :${port}`));
```

Try it (Git Bash, WSL, Linux, macOS):

```bash
npx tsx src/day11/graceful.ts &
sleep 1
curl -s localhost:3000/slow &          # starts a 3-second request
sleep 0.5
kill -TERM %1                          # shutdown begins while the request is in flight
wait
```

Expected output:

```text
pid 4242 listening on :3000
SIGTERM: no new connections, waiting for in-flight requests
finished slow work
server closed
```

The slow request completes (the client prints `finished slow work`), and only then does the process exit. A new request sent after the signal is refused. On Windows, press Ctrl+C in the server's terminal instead of `kill`.

## Build (20 min)

**Goal:** make the lab server configurable from the environment, persistent across restarts without ever corrupting its data file, and able to shut down gracefully.

**Steps**

1. Create `src/config.ts` exporting `loadConfig(env = process.env)`, which returns `{ port, nodeEnv, dataFile }` with `PORT` (integer 1–65535, default 3000), `NODE_ENV` (`development` | `production` | `test`, default `development`) and `DATA_FILE` (default `data/products.json`). On an invalid value it throws an `Error` that names the variable. `server.ts` calls it once at startup; on error it prints the message and sets `process.exitCode = 1`, then returns without starting the server. (Day 33 replaces this with Zod.)
2. Create `src/persistence.ts` with `loadProducts(file)`, which returns the parsed array or `undefined` on `ENOENT`, and `saveProducts(file, products)`, which uses `writeFileAtomic` (move the helper into `src/lib/fs-atomic.ts`). Saves are **serialized**: keep a `Promise` chain so two overlapping saves never run concurrently.
3. Make `ProductStore` load from the file at startup if it exists (otherwise seed) and call `saveProducts` after every successful `adjustStock`. (Saving the complete file on every change is wasteful; it is fine for the lab, and Postgres replaces it in Week 6.)
4. Add the graceful shutdown from the Code section to `src/server.ts`: on `SIGTERM`/`SIGINT` stop accepting connections, wait for in-flight requests **and for pending saves**, then exit with code 0; force exit with code 1 after 10 s; a second signal exits immediately.
5. Write `scripts/crash-test.mjs`: it starts the server as a child process, sends 200 stock adjustments in a tight loop, kills the child with `SIGKILL` at a random moment, then checks that `data/products.json` parses as JSON. Repeat 20 times.

**Acceptance criteria**

```bash
PORT=abc npm run dev; echo "exit: $?"
# prints: Invalid environment variable PORT: "abc" (expected an integer between 1 and 65535)
# exit: 1

PORT=3000 npm run dev &
curl -s -X POST localhost:3000/products/1/stock -H 'Content-Type: application/json' -d '{"delta":7}'
# {"id":1,"onHand":107}
kill -TERM <server pid>     # Ctrl+C on Windows
# server logs the shutdown; exit code 0
cat data/products.json | head -c 120
# valid JSON containing "onHand":107

npm run dev &    # restart
curl -s -X POST localhost:3000/products/1/stock -H 'Content-Type: application/json' -d '{"delta":0}'
# {"id":1,"onHand":107}   (the value survived the restart)

node scripts/crash-test.mjs
# 20/20 runs: file is valid JSON after SIGKILL
```

<details>
<summary>Solution</summary>

`src/config.ts`:

```ts
export type NodeEnv = 'development' | 'production' | 'test';

export interface AppConfig {
  port: number;
  nodeEnv: NodeEnv;
  dataFile: string;
}

export function loadConfig(env: NodeJS.ProcessEnv = process.env): AppConfig {
  const rawPort = env.PORT ?? '3000';
  const port = Number(rawPort);
  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error(`Invalid environment variable PORT: "${rawPort}" (expected an integer between 1 and 65535)`);
  }

  const nodeEnv = env.NODE_ENV ?? 'development';
  if (nodeEnv !== 'development' && nodeEnv !== 'production' && nodeEnv !== 'test') {
    throw new Error(`Invalid environment variable NODE_ENV: "${nodeEnv}"`);
  }

  return { port, nodeEnv, dataFile: env.DATA_FILE ?? 'data/products.json' };
}
```

`src/lib/fs-atomic.ts` is the `writeFileAtomic` from the lesson, plus `await mkdir(path.dirname(target), { recursive: true })` at the start so the first save works.

`src/persistence.ts`:

```ts
import { readFile } from 'node:fs/promises';

import { writeFileAtomic } from './lib/fs-atomic.js';
import type { StockItem } from './product-store.js';

export async function loadProducts(file: string): Promise<StockItem[] | undefined> {
  try {
    return JSON.parse(await readFile(file, 'utf8')) as StockItem[];
  } catch (err) {
    if ((err as NodeJS.ErrnoException).code === 'ENOENT') return undefined;
    throw err;
  }
}

let queue: Promise<void> = Promise.resolve();

export function saveProducts(file: string, products: StockItem[]): Promise<void> {
  const snapshot = JSON.stringify(products, null, 2);        // serialize now: the state at this moment
  queue = queue.then(() => writeFileAtomic(file, snapshot)); // then write after the previous save finished
  return queue;
}

export function flushSaves(): Promise<void> {
  return queue;
}
```

(If a save fails, `queue` stays rejected and later saves would be skipped; in a real service you would catch and log per save, for example `queue = queue.then(...).catch(log)`. The lab keeps the failure visible.)

In `server.ts`, shutdown becomes:

```ts
server.close(async (err) => {
  await flushSaves();                  // pending writes complete before we leave
  process.exit(err ? 1 : 0);
});
```

and `ProductStore` listens to its own `'stock-changed'` event in the composition code: `store.on('stock-changed', () => void saveProducts(config.dataFile, store.list()))`, which is a legitimate use of an emitter, an in-process notification that is allowed to be lost (the next change saves everything again).

`scripts/crash-test.mjs`:

```js
import { spawn } from 'node:child_process';
import { readFile } from 'node:fs/promises';
import { setTimeout as sleep } from 'node:timers/promises';

const file = 'data/crash-test.json';
let failures = 0;

for (let run = 1; run <= 20; run++) {
  const child = spawn('npx', ['tsx', 'src/server.ts'], {
    env: { ...process.env, PORT: '3999', DATA_FILE: file },
    stdio: 'ignore',
    shell: true,
  });
  await sleep(1500);
  const sender = (async () => {
    for (let i = 0; i < 200; i++) {
      await fetch('http://localhost:3999/products/1/stock', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ delta: 1 }),
      }).catch(() => undefined);
    }
  })();
  await sleep(50 + Math.random() * 400);
  child.kill('SIGKILL');
  await sender;
  await sleep(200);
  try {
    JSON.parse(await readFile(file, 'utf8'));
  } catch (err) {
    if (err.code !== 'ENOENT') {
      failures++;
      console.log(`run ${run}: CORRUPT`, err.message);
    }
  }
}
console.log(failures === 0 ? '20/20 runs: file is valid JSON after SIGKILL' : `${failures} corrupt runs`);
process.exit(failures === 0 ? 0 : 1);
```

Using `shell: true` with `npx` makes the child a shell wrapper on some systems: the `SIGKILL` then kills the wrapper but may leave the Node process behind. If you see that, spawn `process.execPath` with `['--import', 'tsx', 'src/server.ts']` instead. To see the failure the atomic write prevents, temporarily replace `writeFileAtomic` with a plain `writeFile` and rerun: some runs will leave truncated JSON.

</details>

## Pitfalls

- **Synchronous `fs` in a handler.** Blocks the loop for every user.
- **Check-then-act on files** (`exists` then `write`). Use exclusive flags and handle error codes.
- **Writing the target file directly.** A crash mid-write corrupts it. Write a temp file and rename.
- **Temp file on another filesystem.** `rename` fails with `EXDEV`. Keep it in the same directory.
- **`process.env.X` used as a boolean or number.** `'false'` is truthy, `'3000'` is a string. Parse once.
- **Reading `process.env` all over the code.** Impossible to review and test; centralize it (Day 33).
- **Using `process.exit()` to finish normally.** Cuts off pending I/O and logs. Prefer `exitCode`, or exit after cleanup.
- **A `SIGTERM` handler that never exits** (or exits without waiting). The first leaves a process that ignores `kill`; the second drops in-flight work.
- **No shutdown timeout.** One stuck connection holds the process until the orchestrator sends `SIGKILL`.
- **Expecting `SIGTERM` handlers to run on Windows** when something calls `taskkill` or `process.kill`. They do not.
- **`npm run dev` as PID 1 or behind wrappers** (`npm`, `npx`, shells): the wrapper receives the signal and may not forward it to Node. Containers should run `node` directly (Day 90).
- **Descriptor leaks.** Not closing file handles leads to `EMFILE` after hours of uptime. Always close in `finally`, or use `pipeline` for streams.

## Interview corner

**1. [J] How do you read a file in Node without blocking the server?**
Use the promise API (`await readFile(...)` from `node:fs/promises`) or a stream for large files. The synchronous versions block the event loop and are acceptable only at startup or in scripts.
*Follow-up: how do you handle a file that may not exist?* Catch the error and check `err.code === 'ENOENT'`; rethrow everything else.

**2. [J] What is `process.env`, and what type are its values?**
An object of the process's environment variables. Values are strings or `undefined`, so numbers and booleans must be parsed and validated, ideally once at startup. It is how configuration and secrets reach a process without changing code.
*Follow-up: what is wrong with `if (process.env.DEBUG)` when `DEBUG=false`?* The string `'false'` is truthy, so the check passes; parse to a boolean explicitly.

**3. [J] What is an exit code, and what does a non-zero one mean?**
The integer a process returns to its parent when it ends. Zero means success, non-zero means failure; CI, shells, Docker and orchestrators use it to decide on retries or restarts. By convention 128+N means killed by signal N, such as 143 for SIGTERM and 137 for SIGKILL.
*Follow-up: why is exit code 137 worrying in a container?* It usually means the process was killed by SIGKILL, often by the out-of-memory killer when it exceeded the container memory limit.

**4. [M] What is the difference between `SIGTERM`, `SIGINT` and `SIGKILL`?**
`SIGINT` comes from Ctrl+C, `SIGTERM` is the standard polite termination request used by `kill`, Docker, Kubernetes and process managers; both can be caught so the app can clean up. `SIGKILL` cannot be caught or ignored and ends the process immediately, so no cleanup runs.
*Follow-up: what does an orchestrator do around them?* Sends `SIGTERM`, waits for the grace period (30 s by default in Kubernetes, 10 s in Docker), then sends `SIGKILL`.

**5. [M] How do you write a file so a crash never leaves it half-written?**
Write the new content to a temporary file in the same directory, flush it to disk, then rename it over the target. Rename within one filesystem is atomic, so readers see either the old file or the new one. Without that, a crash during `writeFile` leaves a truncated file.
*Follow-up: does this make concurrent writers safe?* No, only each write atomic. Two writers racing still produce last-writer-wins, so serialize writes or use a database or a lock.

**6. [M] Why is `process.exit()` in the middle of a request handler a bad idea?**
It terminates immediately: in-flight requests are cut off, buffered logs and pending writes are lost, and transactions are abandoned. A graceful alternative stops accepting new connections, lets existing work finish, closes resources, and then ends the process by itself (`exitCode`).
*Follow-up: when is `process.exit(1)` acceptable?* When failing fast at startup on invalid configuration, before the server accepts any work, or as the last step of a shutdown after cleanup.

**7. [S] Describe a graceful shutdown for a service behind a load balancer. What are the failure modes?**
On `SIGTERM`: mark the service not ready so the load balancer stops routing new requests (readiness fails first, with a short delay for the change to propagate), stop accepting connections, let in-flight requests finish, drain background work, close the database and Redis pools, flush logs and metrics, then exit 0 within the grace period; a hard timeout forces exit before `SIGKILL`. Failure modes: handlers that never exit; idle keep-alive connections that hold `server.close()` open; the load balancer still sending traffic to a draining instance (race between deregistration and shutdown); long-lived connections (SSE, WebSockets) that must be told to reconnect; a grace period shorter than the longest request; and the signal never reaching Node because a wrapper process is PID 1.
*Follow-up: how do you test it?* Send `SIGTERM` during a load test and verify zero failed requests, plus an integration test that starts a slow request, signals, and asserts that the request completes and the exit code is 0.

**8. [S] Where should configuration come from, and what goes wrong when `process.env` is read throughout the code?**
From the environment, validated once at startup into a typed, immutable config object that fails fast with a clear message; secrets from a secret store injected as environment variables or files, never committed. Scattered `process.env` reads give untyped strings everywhere, defaults duplicated and inconsistent, no single place to see what a service needs, and bugs that appear only in one environment (for example an unset variable that silently becomes `undefined`). A central schema documents the contract and makes tests simple, because you pass a config object instead of mutating global state.
*Follow-up: why fail at startup instead of at first use?* A bad deployment is caught immediately by the health check or the rollout, instead of failing hours later when a rarely used code path runs.

## In a real codebase

This repository applies today's rules almost literally. [src/config/env.ts](../../../../src/config/env.ts) builds a Zod schema for the environment, parses `process.env` once (the single `safeParse(process.env)` call), and on failure prints the problems and calls `process.exit(1)`: the legitimate use of a hard exit, at startup, before anything is in flight. The rest of the code imports the typed `config` object, as the project guide requires ("reads `process.env` exactly once"). Values like `PORT` use `z.coerce.number()`, which is today's "env values are strings" lesson in one call. The `.env` file is loaded by Node itself: the `dev` script is `tsx watch --env-file=.env src/server.ts` and `start` is `node --env-file=.env dist/server.js`, with no dotenv dependency. [src/server.ts](../../../../src/server.ts) registers `process.on('SIGINT', …)` and `process.on('SIGTERM', …)` and in `shutdown` stops the cache warm-up and calls `server.close(cb)`, exiting 0 or 1. Compare it with the skeleton above: it has no hard timeout and does not guard against a repeated signal, so a connection that never ends would hold the shutdown until the orchestrator sends `SIGKILL`; and it does not close the database or Temporal clients. Day 80 turns that into a complete design.

## Further reading

- Node.js docs, `fs` promises API: https://nodejs.org/api/fs.html#promises-api
- Node.js docs, `process` events and signals: https://nodejs.org/api/process.html#signal-events
- The Twelve-Factor App, III. Config: https://12factor.net/config
