# Day 100: The database under load: pools, replicas and PgBouncer

**Day 100 · Phase 5: Performance and scale · Week 15 · Level: Senior**

## Goal

By the end of today you can:

- explain a connection pool as a **queue** (Little's law), predict its throughput and latency from the hold time, and recognise the four causes of exhaustion: a connection held across a slow call, a leak, a long transaction, and too many instances;
- do the **connection arithmetic** (`instances × processes × pool size` against `max_connections`) and say what a pooler such as PgBouncer changes, and what it breaks;
- say what read replicas buy and what they cost (replication lag, read-your-writes, monotonic reads), and why you try caching and query tuning first.

## Recall (10 min)

1. (Day 99) Name four kinds of hidden state that break the moment you run two instances, and where each one belongs instead.
2. (Day 43) A `pg` pool has `max: 10` and eleven requests ask for a connection at the same moment. What happens to the eleventh, and what happens if it waits too long?
3. (Day 46) What do `maxWait` and `timeout` mean in a Prisma interactive transaction, and which error appears when `timeout` passes?

<details>
<summary>Answers</summary>

1. Sessions or login state (signed token or Redis), rate-limit counters (Redis, atomic), uploaded files on local disk (object storage or a shared volume), in-process caches that are the only copy (Redis, or a cache invalidated from a shared signal), cron or `setInterval` jobs in the API (one worker process), SSE/WebSocket subscriber lists (Redis pub/sub).
2. It waits in the pool's queue (`pool.waitingCount` goes up) until a client is released. If `connectionTimeoutMillis` is set and passes first, `pool.connect()` rejects with `timeout exceeded when trying to connect`. With the default of `0` it waits forever.
3. `maxWait` is how long to wait for a connection to *start* the transaction (default 2 s); `timeout` is how long the transaction may run (default 5 s). After `timeout` Prisma rolls back and the next call on `tx` fails with `P2028` "Transaction already closed" (Day 46).

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0, `pg` 8.23.1. There is no PostgreSQL server here, so the database in the experiments is **PGlite** (PostgreSQL compiled to WebAssembly) behind a socket server in its own process. It executes **one query at a time**, so it behaves like a one-core database and says nothing about real PostgreSQL concurrency. What it does reproduce faithfully is everything on the **client side of the pool**: queueing, waiting, timeouts and leaks, which is what this lesson measures. PgBouncer and replication were not run; the lag experiment is a **simulation** and says so. Those parts are from the documentation and marked `> Verify:`.

### A pool is a queue

Day 43 introduced the pool as a limit. Think of it as a **queue with `max` servers**. A request occupies a server (a connection) from the moment it checks one out until it releases it, and that **hold time** `W` is what matters. Little's law relates the three quantities in any stable system:

```text
connections in use  =  arrival rate  ×  hold time          (L = λ · W)
pool throughput limit  =  max / hold time
```

With `max = 10` and a hold time of 200 ms, the pool can serve at most `10 / 0.2 = 50` requests per second, **whatever the database can do**. Offer more and the excess waits.

The question to ask of every handler is therefore: **what happens while this request holds its connection?** The hold time is the database time *plus everything the code awaits while the connection is checked out*. I built two handlers that do the same two queries and one 200 ms call to another service (a payment API, say) in between:

```ts
// BAD: the connection is checked out for the whole request
const client = await pool.connect();
try {
  await client.query('select ...');
  await callPaymentApi();                 // 200 ms of network wait, with a connection in your pocket
  await client.query('update ...');
} finally { client.release(); }

// GOOD: nothing is checked out while we wait for the network
await pool.query('select ...');
await callPaymentApi();
await pool.query('update ...');
```

Pool of 10, 40 closed-loop clients, 8 seconds, queries taking about a millisecond:

```text
route (200 ms external call)       req/s   latency p50 / p99    time waiting for a connection
/hold   connection held across it    47     839 / 880 ms         p50 621 ms, p99 645 ms
/tight  connection held per query   176     222 / 266 ms         none
```

`/hold` reached 47 requests per second (the ceiling is 50) and the average request spent **621 ms of its 839 ms waiting for a connection** while the database sat idle. Little's law predicts the latency too: 40 clients at 47 req/s is `40 / 47 ≈ 0.85` s, which is what was measured. `/tight` holds a connection for about 2 ms per request, so ten connections could serve thousands of requests per second; it was limited by the 40 clients each waiting 200 ms for the "external call" (`40 / 0.222 ≈ 180` req/s, measured 176). **Same database, same pool, almost four times the throughput, by changing what is awaited while holding.**

Pool size versus throughput on `/hold` (the 200 ms call, queries about a millisecond): throughput follows `max / 0.2 s` closely and latency follows `clients / throughput`.

```text
pool max   clients   ceiling (max / 0.2 s)   measured     latency p50
   5         80            25 req/s            23 req/s      3,302 ms
  10         40            50 req/s            47 req/s        839 ms
  20         80           100 req/s            87 req/s        885 ms
  40         80           200 req/s           175 req/s        443 ms
```

**Do not read this as "make the pool bigger".** It scales only because the held time here is *idle waiting*. With real queries the database runs out of cores long before the pool does, and past that point extra connections only move the queue from your pool (cheap, visible, bounded by a timeout) into the database (expensive, invisible).

### How exhaustion looks, and what causes it

| Cause | How it looks | Fix |
| ----- | ------------ | --- |
| **Held across a slow call** (the experiment above) | Pool size reached, `waiting > 0`, database CPU low, every route that uses the database slows together | Do not await the network while holding a connection; keep transactions short |
| **Long transactions** (a lock wait, a big batch, an interactive Prisma transaction with logic inside) | `idle in transaction` sessions, lock waits, growing queue | Smaller transactions, `lock_timeout`, `idle_in_transaction_session_timeout` |
| **Leak** (a path that never releases) | Pool total = max, **idle = 0**, waiting grows, never recovers | `try / finally`, or `pool.query` which releases for you |
| **Too many concurrent requests for the size** | Steady queue at peak, wait time p99 is the symptom | Right-size, shed load (Day 104), cache, make queries cheaper |
| **Too many instances × pools** | The database refuses connections (`too many clients`) before any pool is full | Connection arithmetic, a pooler |
| **A slow query** | One query holds its connection for seconds | Day 39: `EXPLAIN`, index; `statement_timeout` |

The leak is the nastiest because it does not recover. `/leak` forgets `release()` when it throws, every 5th request. With 8 clients and a 1 s connect timeout:

```text
per second (ok / errors):  40/10   0/8   0/8   0/8   0/8   0/8   0/8   0/8   0/8   0/8
pool at the end:           total 10, idle 0
```

The first second served 40 requests, then the ten leaked connections were gone and **every request after that failed after waiting a full second**, forever, until the process restarts. The pool did not fail loudly; it simply stopped, and the error is `timeout exceeded when trying to connect`, which says nothing about the cause.

**A timeout is load shedding, not capacity.** `/hold` with `connectionTimeoutMillis: 500`:

```text
                     goodput    errors            latency p99
no timeout           47 req/s   0                 880 ms   (every request waits its turn)
timeout 500 ms       46 req/s   160 of 560 (29%)  713 ms
```

The useful work did not change (about 47 req/s), but 29% of requests were refused after at most 500 ms instead of queueing for about 620 ms. That is usually the right trade for an overloaded service, as long as the refusal is a fast, honest `503` with `Retry-After` (Day 104) and not a 500 with a driver message, and as long as the client does not retry in a storm.

**What to measure.** A pool exports four numbers (Day 81): `total`, `idle`, `waiting`, and the **wait time for a connection**. The wait-time histogram is the early warning: it is 0 when the pool is healthy and grows long before errors appear (`p50 0 ms` with 5 clients on a pool of 10; `p50 621 ms` when saturated). On the database side `pg_stat_activity` shows the other half:

```sql
-- how many connections, in which state, per application (run it through a read-only role)
select application_name, state, count(*)
from pg_stat_activity
where datname = current_database()
group by 1, 2
order by 3 desc;

-- who has been "idle in transaction" for more than 5 seconds (a held connection that is doing nothing)
select pid, usename, now() - state_change as idle_for, left(query, 80) as last_query
from pg_stat_activity
where state = 'idle in transaction' and now() - state_change > interval '5 seconds';
```

> Verify: these two queries are from the PostgreSQL documentation for `pg_stat_activity` and were not run here (PGlite has no useful `pg_stat_activity`). Many `idle in transaction` rows are the signature of "held across a slow call".

### Sizing, and the arithmetic nobody does

How big should a pool be? Two limits meet:

1. **What the application needs**, from Little's law: `needed = peak queries per second per instance × average hold time`. 100 requests per second that each hold a connection for 20 ms need `100 × 0.02 = 2` connections on average; allow for bursts, a handful is plenty.
2. **What the database can use.** PostgreSQL runs a separate server process per connection, and a machine does useful parallel work only up to roughly its cores and disks. Day 43 quoted the HikariCP guidance (`cores × 2 + effective spindles` is often better than hundreds); treat it as a starting point and **measure** with your own queries.

Then multiply, because every process has its own pool:

```text
total connections = (API instances × workers per instance × API pool max)
                  + (background worker processes × their pool max)
                  + migrations, admin tools, BI users, monitoring
must stay below   max_connections − superuser_reserved_connections   (defaults 100 and 3)
```

| Scenario | Calculation | Total |
| -------- | ----------- | ----- |
| Today: 1 API, Prisma default pool (see below), 1 worker | `1 × 33 + 1 × 33` on a 16-core host | 66, under 97 |
| Scale out to 4 APIs (Day 99) | `4 × 33 + 33` | **165: over 97** |
| Same, but each pool set to 10 | `4 × 10 + 10` | 50 |
| 10 APIs × 8 `cluster` workers × pool 10 | `10 × 8 × 10` | **800** |

(The 33 is Prisma's documented default pool formula applied to a 16-core machine, `cores × 2 + 1`; the real number depends on the Prisma version and the host, `> Verify:` on yours.) The fix is rarely "raise `max_connections`": each connection costs memory (several MB) and the database slows with hundreds of them. The fixes are a **smaller pool per instance** (a Node process rarely benefits from more than 10 to 20), fewer processes, or a **pooler**.

### PgBouncer: many client connections, few server connections

A pooler sits between the applications and PostgreSQL. Applications open as many connections to it as they like (cheap: it is an event-driven proxy, not a process per connection); it keeps a small set of real connections to the database and lends them out. Its **pool modes** decide *when* a real connection is lent:

| Mode | A server connection is yours for | Notes |
| ---- | -------------------------------- | ----- |
| `session` | the whole client connection | safest, saves little |
| **`transaction`** | one transaction (or one statement outside a transaction) | the mode that multiplies capacity: 1,000 clients can share 20 server connections |
| `statement` | one statement | no multi-statement transactions; rarely used |

With transaction pooling, ten instances of 10 connections each (100 client connections) can share, say, 20 server connections, because a connection that is *idle between transactions* is not holding a server connection. It does **not** help the `/hold` problem above if you hold a *transaction* open across the slow call: then the server connection is held too. The pooler fixes "many idle connections", not "long transactions".

**What transaction pooling breaks** (because the next statement may run on a different server connection):

- **Session state:** `SET` (use `SET LOCAL` inside a transaction), session-level advisory locks (`pg_advisory_lock`; the transaction-level `pg_advisory_xact_lock` is fine), `LISTEN`/`NOTIFY`, temporary tables, `WITH HOLD` cursors.
- **Prepared statements:** a statement prepared on one server connection does not exist on the next. Older PgBouncer versions cannot support protocol-level prepared statements in transaction mode; newer ones have a setting for it. `> Verify:` your PgBouncer version. Prisma's answer is `?pgbouncer=true` in the connection string, which turns its prepared statements off (Day 44).
- **Migrations and anything using session locks** must connect **directly** to PostgreSQL: Prisma Migrate is documented to use an advisory lock (`> Verify:` on your version, as on Day 45) and advisory locks belong to one server connection, so give it a second URL (`directUrl` in the Prisma datasource) that bypasses the pooler.

The costs: one more hop to run, monitor and secure (its `SHOW POOLS` and `SHOW STATS` admin commands are the equivalent of the pool metrics above), a queue of its own (`query_wait_timeout`), and a new single point of failure unless you run several. Managed offerings exist (cloud database proxies); the concepts are the same.

The configuration, validated with `docker compose config` but **not started** (no Docker daemon here, every setting is from the PgBouncer documentation and marked `> Verify:`):

```ini
[databases]
stockroom = host=postgres port=5432 dbname=stockroom

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20
reserve_pool_size = 5
reserve_pool_timeout = 3
query_wait_timeout = 30
server_idle_timeout = 600
ignore_startup_parameters = extra_float_digits
admin_users = stockroom
```

```yaml
# docker compose -f compose.yaml -f compose.pooler.yaml up -d
services:
  pgbouncer:
    image: edoburu/pgbouncer:latest         # Verify the image, a pinned tag and its config path
    volumes:
      - ./ops/pgbouncer.ini:/etc/pgbouncer/pgbouncer.ini:ro
      - ./ops/userlist.txt:/etc/pgbouncer/userlist.txt:ro
    depends_on: [postgres]
    restart: unless-stopped
  api:
    environment:
      # the app talks to the pooler; the pool inside the app stays small
      DATABASE_URL: postgresql://stockroom:${POSTGRES_PASSWORD}@pgbouncer:6432/stockroom?pgbouncer=true&connection_limit=10
      DIRECT_DATABASE_URL: postgresql://stockroom:${POSTGRES_PASSWORD}@postgres:5432/stockroom
  migrate:
    environment:
      DATABASE_URL: postgresql://stockroom:${POSTGRES_PASSWORD}@postgres:5432/stockroom   # migrations bypass the pooler
```

### Read replicas: more reads, not more writes

A replica is another PostgreSQL server that applies the primary's write-ahead log and answers read-only queries (streaming replication with a hot standby). It scales **reads** (reports, search, dashboards) and gives a failover target. It does nothing for writes, and it costs a new kind of bug: replication is normally **asynchronous**, so a replica is behind the primary by the **replication lag**, from milliseconds to minutes under load.

Two anomalies follow. I simulated them with two in-memory "databases" and timers (**not PostgreSQL**: it shows the consequences of lag, not its size). Alice receives 50 units (100 → 150) and refreshes the page every 100 ms. One replica applies changes after 50 ms, the other after 400 ms:

```text
replicas, round robin, no rules       pin to primary 1 s after a write     user sticks to one replica
t=  0ms fast  onHand=100              t=  0ms primary onHand=150           t=  0ms fast onHand=100
t=100ms slow  onHand=100              t=100ms primary onHand=150           t=100ms fast onHand=150
t=200ms fast  onHand=150              t=200ms primary onHand=150           t=200ms fast onHand=150
t=300ms slow  onHand=100   ← back!    ...                                  ...
t=400ms fast  onHand=150
t=500ms slow  onHand=150
```

1. **Read-your-writes** is broken: Alice saves a change and her next page still shows the old value (first column, `t=0`).
2. **Monotonic reads** is broken: the value goes 100, 100, 150, **100**, 150, 150, because consecutive requests hit replicas with different lag (`t=300`).

The rules that fix them, each with a price:

- **After a write, send that user's reads to the primary for a while** (longer than the typical lag, 1 s above), or until the replica has reached the write's log position (`pg_current_wal_lsn()` on the primary against `pg_last_wal_replay_lsn()` on the replica; `> Verify:` not run). The "last write" marker must be **shared state** (a Redis key or a signed cookie), not a `Map` in one instance, or Day 99's audit fails again.
- **Pin each user (or session) to one replica** gives monotonic reads (third column) but not read-your-writes: the first read was still stale.
- **Send reads that must be fresh** (anything that decides a write: stock checks, balance checks) **to the primary**, always. A replica read followed by a write based on it is a race.
- **Route by purpose, not by default:** long reports and exports to a replica, the request path to the primary.

Operational costs: monitoring lag (`pg_stat_replication.replay_lag` on the primary, `now() - pg_last_xact_replay_timestamp()` on the replica; `> Verify:`), **query conflicts**: a long query on a hot standby can be cancelled because replay needs to remove rows it is reading (`canceling statement due to conflict with recovery`; the standby settings `max_standby_streaming_delay` and `hot_standby_feedback` trade that against lag and bloat on the primary; `> Verify:`), and a second set of connection limits and pools.

**Before a replica, try the cheaper things:** the connection that is never used cannot be exhausted. Cache hot reads (Days 51, 102), fix N+1 (Day 46), paginate with keyset (Day 30), move heavy exports to streams and background jobs (Days 55, 85), add the missing index (Day 39). A replica is the right answer when the *read volume* is the problem and the reads are tolerant of staleness.

### Timeouts that protect the database

Set all of them (Day 43): the pool's `connectionTimeoutMillis` (fail fast instead of queueing forever), and in PostgreSQL `statement_timeout` (a runaway query is cancelled), `lock_timeout` (a lock wait is bounded) and `idle_in_transaction_session_timeout` (a client that opened a transaction and went away is disconnected). All of them are `0` (off) by default; set them per role or per connection (`SET LOCAL statement_timeout = '3s'` inside a transaction is safe with PgBouncer). A request deadline (Day 104) should be shorter than the statement timeout so that the application gives up first and tells the client.

## Code (20 min)

Everything runs with Node's type stripping and type-checks under `tsc --strict` and `erasableSyntaxOnly` (which rejects constructor parameter properties, hence the explicit fields). Install: `npm i express pg @electric-sql/pglite @electric-sql/pglite-socket` and `npm i -D typescript @types/node @types/express @types/pg`.

### A database process (PGlite behind a socket)

```ts
// db.ts: a Postgres-protocol server on port 5544 (PGlite behind a socket). One query runs at a time, like a one-core database.
import { PGlite } from '@electric-sql/pglite';
import { PGLiteSocketServer } from '@electric-sql/pglite-socket';

const db = await PGlite.create();
await db.exec('create table if not exists product (id serial primary key, name text, on_hand int default 0)');
await db.exec("insert into product (name, on_hand) select 'p' || g, 100 from generate_series(1, 100) g");
const server = new PGLiteSocketServer({ db, port: 5544, host: '127.0.0.1', maxConnections: 500 });
await server.start();
console.log('db on 5544');
```

### An app that uses the pool four ways

```ts
// pool-app.ts: four ways to use a pool. POOL_MAX, EXTERNAL_MS and CONNECT_TIMEOUT_MS come from the environment.
import express from 'express';
import pg from 'pg';
import { setTimeout as sleep } from 'node:timers/promises';

const POOL_MAX = Number(process.env.POOL_MAX ?? 10);
const EXTERNAL_MS = Number(process.env.EXTERNAL_MS ?? 200);            // a call to another service (a payment API, say)
const CONNECT_TIMEOUT_MS = Number(process.env.CONNECT_TIMEOUT_MS ?? 0); // 0 = wait forever, pg's default

const pool = new pg.Pool({
  host: '127.0.0.1', port: 5544, user: 'postgres', database: 'postgres',
  max: POOL_MAX,
  connectionTimeoutMillis: CONNECT_TIMEOUT_MS,
});

const waits: number[] = [];                                             // how long each request waited for a connection
async function acquire(): Promise<pg.PoolClient> {
  const t = performance.now();
  const client = await pool.connect();
  waits.push(performance.now() - t);
  return client;
}

const app = express();

// BAD: the connection is checked out for the whole request, including the slow call to another service
app.get('/hold', async (_req, res) => {
  const client = await acquire();
  try {
    const a = await client.query('select count(*)::int as n from product');
    await sleep(EXTERNAL_MS);
    await client.query('update product set on_hand = on_hand where id = 1');
    res.json({ n: a.rows[0].n });
  } finally {
    client.release();
  }
});

// GOOD: the connection is used only while a query runs; the slow call happens with nothing checked out
app.get('/tight', async (_req, res) => {
  const a = await pool.query('select count(*)::int as n from product');
  await sleep(EXTERNAL_MS);
  await pool.query('update product set on_hand = on_hand where id = 1');
  res.json({ n: a.rows[0].n });
});

// BUG: release() is not in a finally; every 5th request throws and leaks its connection
let leakCounter = 0;
app.get('/leak', async (_req, res) => {
  const client = await acquire();
  await client.query('select 1');
  if (++leakCounter % 5 === 0) throw new Error('boom');
  client.release();
  res.json({ ok: true });
});

app.get('/debug/pool', (_req, res) => {
  const sorted = [...waits].sort((a, b) => a - b);
  const q = (p: number) => (sorted.length ? Math.round(sorted[Math.min(sorted.length - 1, Math.floor(sorted.length * p))]!) : null);
  res.json({ total: pool.totalCount, idle: pool.idleCount, waiting: pool.waitingCount, waitMs: { n: sorted.length, p50: q(0.5), p99: q(0.99) } });
});

app.listen(3100, () => console.log(`pool-app on 3100 (max ${POOL_MAX}, external ${EXTERNAL_MS} ms, connect timeout ${CONNECT_TIMEOUT_MS} ms)`));
```

`/hold`, `/tight` and `/leak` are the experiments above; `/debug/pool` returns the pool counters and the percentiles of the time each request waited for a connection.

### The load generator

```js
// load.mjs: closed-loop generator. Throughput counts only requests that finished inside the window; latency uses all of them.
import http from 'node:http';
export async function run({ port = 3100, path, conc, seconds }) {
  const agent = new http.Agent({ keepAlive: true, maxSockets: conc });
  const start = performance.now();
  const stop = start + seconds * 1000;
  const ok = []; let inWindow = 0, errors = 0; const codes = {}; const timeline = [];
  const bucket = (t) => (timeline[Math.floor((t - start) / 1000)] ??= { ok: 0, err: 0 });
  const worker = async () => {
    while (performance.now() < stop) {
      const t0 = performance.now();
      await new Promise((resolve) => {
        http.get({ host: '127.0.0.1', port, path, agent }, (res) => {
          codes[res.statusCode] = (codes[res.statusCode] ?? 0) + 1;
          res.resume();
          res.on('end', () => {
            const t1 = performance.now();
            const good = res.statusCode === 200;
            if (good) { ok.push(t1 - t0); if (t1 <= stop) inWindow++; } else errors++;
            if (t1 <= stop) bucket(t1)[good ? 'ok' : 'err']++;
            resolve();
          });
        }).on('error', () => { errors++; resolve(); });
      });
    }
  };
  await Promise.all(Array.from({ length: conc }, worker));
  agent.destroy();
  const s = [...ok].sort((a, b) => a - b);
  const q = (p) => (s.length ? Math.round(s[Math.min(s.length - 1, Math.floor(s.length * p))]) : null);
  return { rps: Math.round(inWindow / seconds), errors, codes, p50: q(0.5), p99: q(0.99), timeline };
}
```

Throughput counts only requests that finished inside the window (counting the stragglers inflated my first numbers). It is closed-loop (Day 92), fine for comparing pool settings and not a capacity claim.

### The runner

```js
import { start, sleep, stopAll, waitUp, children } from './lib.mjs';
import { run } from './load.mjs';
start('db.ts'); await sleep(2500);
async function scenario(label, env, path, conc, seconds = 8, warm = true) {
  start('pool-app.ts', env); await waitUp(3100);
  if (warm) await run({ path, conc: 2, seconds: 1 });                       // warm-up (not for /leak: it would use up the leaks)
  const before = await (await fetch('http://127.0.0.1:3100/debug/pool')).json();
  const r = await run({ path, conc, seconds });
  const pool = await (await fetch('http://127.0.0.1:3100/debug/pool')).json();
  console.log(label.padEnd(44), `ok ${String(r.rps).padStart(4)} req/s  p50 ${r.p50} p99 ${r.p99} ms  errors ${r.errors} ${JSON.stringify(r.codes)}  pool ${JSON.stringify({ total: pool.total, idle: pool.idle, waiting: pool.waiting })}  conn-wait(ms) n=${pool.waitMs.n - before.waitMs.n} p50=${pool.waitMs.p50} p99=${pool.waitMs.p99}`);
  if (!warm) console.log('   per second (ok/err):', r.timeline.map((b) => (b ? b.ok + "/" + b.err : "-")).join("  "));
  children.splice(children.indexOf(children.at(-1)), 1)[0].kill(); await sleep(500);
}
const E = { POOL_MAX: '10', EXTERNAL_MS: '200' };
await scenario('/hold  max=10, 40 clients, 200 ms call', E, '/hold', 40);
await scenario('/tight max=10, 40 clients, 200 ms call', E, '/tight', 40);
await scenario('/hold  max=10, 40 clients, timeout 500 ms', { ...E, CONNECT_TIMEOUT_MS: '500' }, '/hold', 40);
await scenario('/hold  max=10, 5 clients (below the pool)', E, '/hold', 5);
for (const max of [5, 20, 40]) await scenario(`/hold  max=${max}, 80 clients`, { ...E, POOL_MAX: String(max) }, '/hold', 80, 6);
await scenario('/leak  max=10, 8 clients, timeout 1000 ms', { ...E, CONNECT_TIMEOUT_MS: '1000' }, '/leak', 8, 10, false);
stopAll(); await sleep(500); process.exit(0);
```

`lib.mjs` is the small process helper from Day 99 (`start`, `waitUp`, `stopAll`); its `waitUp` takes a path here. Run it with `node exp-1.mjs`; the lines starting with `/` are the table above. It takes about two and a half minutes. If the numbers differ from mine by 10%, that is machine noise; if `/hold` is not far below `/tight`, check that the external call really is awaited while the connection is held.

### Replication lag, simulated

```ts
// replica-sim.ts: a SIMULATION of replication lag (two in-memory "databases" and timers), not real PostgreSQL.
// It shows the read-your-writes and monotonic-reads problems and the routing rules that fix them.
import { setTimeout as sleep } from 'node:timers/promises';

interface Opts { pinAfterWriteMs: number; pinUserToReplica: boolean }
interface Reader { name: string; read(key: string): number | undefined }

class Primary implements Reader {
  name = 'primary';
  data = new Map<string, number>();
  replicas: Replica[];
  constructor(replicas: Replica[]) { this.replicas = replicas; }
  write(key: string, value: number): void {
    this.data.set(key, value);
    for (const r of this.replicas) r.receive(key, value);       // shipped to every replica, applied after its lag
  }
  read(key: string): number | undefined { return this.data.get(key); }
}

class Replica implements Reader {
  data = new Map<string, number>();
  name: string;
  lagMs: number;
  constructor(name: string, lagMs: number) { this.name = name; this.lagMs = lagMs; }
  receive(key: string, value: number): void { setTimeout(() => this.data.set(key, value), this.lagMs); }
  read(key: string): number | undefined { return this.data.get(key); }
}

// Routing policy. `lastWriteAt` must be shared state (a Redis key or a signed cookie), NOT a per-instance Map: see Day 99.
class Router {
  rr = 0;
  primary: Primary;
  replicas: Replica[];
  opts: Opts;
  lastWriteAt: Map<string, number>;
  constructor(primary: Primary, replicas: Replica[], opts: Opts, lastWriteAt: Map<string, number>) {
    this.primary = primary; this.replicas = replicas; this.opts = opts; this.lastWriteAt = lastWriteAt;
  }
  write(user: string, key: string, value: number): void {
    this.lastWriteAt.set(user, Date.now());
    this.primary.write(key, value);
  }
  reader(user: string): Reader {
    const last = this.lastWriteAt.get(user) ?? 0;
    if (Date.now() - last < this.opts.pinAfterWriteMs) return this.primary;                     // read-your-writes
    if (this.opts.pinUserToReplica) return this.replicas[[...user].reduce((a, c) => a + c.charCodeAt(0), 0) % this.replicas.length]!;  // monotonic reads
    return this.replicas[this.rr++ % this.replicas.length]!;                                      // plain round robin
  }
}

async function scenario(label: string, opts: Opts): Promise<void> {
  const fast = new Replica('replica-fast(50ms)', 50);
  const slow = new Replica('replica-slow(400ms)', 400);
  const primary = new Primary([fast, slow]);
  primary.data.set('onHand', 100); fast.data.set('onHand', 100); slow.data.set('onHand', 100);
  const router = new Router(primary, [fast, slow], opts, new Map());
  const lines: string[] = [];
  router.write('alice', 'onHand', 150);                          // alice receives 50 units
  for (let i = 0; i < 6; i++) {                                  // alice refreshes the page every 100 ms
    const r = router.reader('alice');
    lines.push(`t=${String(i * 100).padStart(3)}ms ${r.name.padEnd(20)} onHand=${r.read('onHand')}`);
    await sleep(100);
  }
  console.log(`--- ${label}\n${lines.join('\n')}`);
}

await scenario('replicas, round robin, no rules', { pinAfterWriteMs: 0, pinUserToReplica: false });
await scenario('pin to primary for 1 s after a write, then round robin', { pinAfterWriteMs: 1000, pinUserToReplica: false });
await scenario('no pin after write, but each user sticks to one replica', { pinAfterWriteMs: 0, pinUserToReplica: true });
process.exit(0);
```

## Build (20 min)

**Goal:** reproduce pool exhaustion in Stockroom, fix it, do the connection arithmetic for your compose file, and put PgBouncer in front of the API.

**Steps**

1. **Make the pool explicit.** Put `connection_limit` and `pool_timeout` in the `DATABASE_URL` the API uses (Day 44) through config (Day 33): `?connection_limit=10&pool_timeout=5`. Record in `docs/perf/db-load.md` which values you chose and why.
2. **Reproduce exhaustion.** Add a lab-only route (mounted only when `LAB13=1`): `GET /_lab/hold` runs `prisma.$transaction(async (tx) => { await tx.product.count(); await sleep(300); await tx.product.count(); }, { maxWait: 2000, timeout: 5000 })` and `GET /_lab/tight` does `prisma.product.count()`, then `sleep(300)`, then `prisma.product.count()`. Temporarily start the API with `connection_limit=3&pool_timeout=2` so that three transactions fill the pool. Run `npx autocannon -c 30 -d 10 localhost:3000/_lab/hold`, then `/_lab/tight`. Record req/s, p99, the error count and the error text (expected for `/_lab/hold`: Prisma error `P2024`, "Timed out fetching a new connection from the connection pool", `> Verify:` on your version) next to the prediction `connection_limit / 0.3 s ≈ 10 req/s`.
3. **Look from the database side.** While `/_lab/hold` runs: `docker compose exec postgres psql -U stockroom -c "select state, count(*) from pg_stat_activity where datname = 'stockroom' group by 1"` and paste the two queries from the Concept section. You should see `idle in transaction` for `/_lab/hold` and almost none for `/_lab/tight`.
4. **The leak.** Add `GET /_lab/leak` using `pg` directly through a small dedicated `pg.Pool` (max 3) that forgets `release()` on an error path. Show that after three failures every request fails after `connectionTimeoutMillis` and the pool never recovers; then fix it with `try / finally` and show that it does.
5. **Arithmetic.** In `docs/perf/db-load.md` write the connection budget table for *your* compose file: API replicas (Day 99) × pool, worker × pool, `migrate`, your own `psql` sessions, against `max_connections` (`docker compose exec postgres psql -U stockroom -c "show max_connections"`). Include the case `--scale api=4`.
6. **PgBouncer.** Add `ops/pgbouncer.ini`, `ops/userlist.txt` and `compose.pooler.yaml` from the Code section (choose an image you trust and pin its tag; add `directUrl` to the Prisma datasource for migrations). Start the stack, then check: the API still works through port 6432 with `pgbouncer=true`, `migrate` still works through the direct URL, and `docker compose exec pgbouncer psql -p 6432 -U stockroom pgbouncer -c "show pools"` shows the client connections and the server connections (`> Verify:` the admin console syntax and that your `admin_users` is allowed).
7. **A replica decision, in writing.** In `docs/perf/db-load.md` list which Stockroom reads could tolerate lag (the stock-movement report, the product list) and which could not (the stock check inside `place order`), and which cheaper step you would try first for each.

**Acceptance criteria**

```bash
# explicit pool settings are in the configured URL, never hard-coded in code
grep -R "connection_limit" src/config .env.example | head -3
# exhaustion reproduced, with the numbers recorded
LAB13=1 npx autocannon -c 30 -d 10 localhost:3000/_lab/hold  | grep -E "Req/Sec|Latency|errors"
LAB13=1 npx autocannon -c 30 -d 10 localhost:3000/_lab/tight | grep -E "Req/Sec|Latency|errors"
# idle-in-transaction visible while /_lab/hold runs
docker compose exec postgres psql -U stockroom -tAc "select count(*) from pg_stat_activity where state = 'idle in transaction'"   # > 0 during the hold test
# PgBouncer in the path
docker compose exec postgres psql -U stockroom -tAc "show max_connections"     # the number you used in the budget table
test -f docs/perf/db-load.md && grep -c -i "budget\|max_connections" docs/perf/db-load.md    # at least 2
```

<details>
<summary>Solution notes</summary>

- **Why the numbers should match Little's law.** `/_lab/hold` holds a connection for about 300 ms plus overhead, so `3 / 0.3 ≈ 10` requests per second at most. If you see far more, the transaction is not holding a connection while it sleeps (check that you sleep *inside* the callback and use `tx`). If you see errors instead of slow responses, `pool_timeout` is shorter than the queue wait: that is the shedding behaviour from the Concept section.
- **`maxWait` versus `pool_timeout`.** In Prisma the pool's wait is `pool_timeout` (URL); the interactive transaction has its own `maxWait` for *starting*; and `timeout` bounds the transaction itself. Three limits, three different errors. `> Verify:` which error you get first on your Prisma version.
- **Step 4.** The leak route must fail only on one path; `pool.query` never leaks, `pool.connect()` can. A test: five failing calls, then a healthy call still succeeds after the fix.
- **Step 5 example (not your numbers).** `api` replicas 2 × 10, `worker` 1 × 10, `migrate` 1 (briefly), `psql` 1, Prisma Studio 1 → 33 of 97 usable. With `--scale api=4`: 53. With Prisma's default pool on a 16-core host the same compose gives `2 × 33 + 33 + 2 = 101`: over the limit, which is the reason to set the number.
- **Step 6, what to expect (not run).** Client connections can exceed server connections: `cl_active` and `cl_waiting` against `sv_active` and `sv_idle` in `show pools`. If `cl_waiting` grows while `sv_active` is at `default_pool_size`, the pooler's pool is the new bottleneck: the same Little's law applies to it.
- **Step 7.** A reasonable answer: the movement report and product list tolerate seconds of lag; the stock check in `place order` must read the primary (it runs inside the transaction with `FOR UPDATE` or a conditional `UPDATE`, Day 41/42, which cannot run on a replica anyway). Cheaper first steps: an index and keyset pagination for the report, a short cache (Day 51) for the product list.

</details>

## Pitfalls

- **Holding a connection (or a transaction) across a network call**: the pool becomes the throughput limit, with an idle database. In my test, the same two queries gave 47 or 176 requests per second depending on one line.
- **A leak without a `finally`**: the pool silently dies and a misleading `timeout exceeded when trying to connect` is the only symptom. Prefer `pool.query` and Prisma's own calls.
- **A bigger pool as the first reaction**: it moves the queue into the database, past its cores. Fix the hold time first.
- **No pool timeout** (the `pg` default is to wait forever): requests queue until the client gives up, and the queue outlives the clients that wanted it.
- **Forgetting the multiplication**: instances × workers × pools, plus the worker process, plus migrations, against `max_connections`.
- **Scaling the API to the database's limit** with Prisma's CPU-based default (`cores × 2 + 1` per process).
- **PgBouncer in transaction mode with session features**: `SET`, session advisory locks, `LISTEN`, prepared statements (version-dependent), and migrations through the pooler.
- **Long transactions** that include a wait (an interactive transaction with a network call): they hold a *server* connection even behind a pooler.
- **Reading from a replica and then writing based on it**, or showing a user stale data right after they saved it.
- **Round robin between replicas** for one user's requests: values go backwards.
- **A "last write" marker kept in a per-instance `Map`.**
- **Ignoring replica lag in monitoring**, and long reports on a standby that get cancelled by replay conflicts.
- **Treating a timeout as a fix**: it sheds load (29% of requests refused in my test) but does not add capacity.

## Interview corner

**1. [J] What is a connection pool and why do we need one?**
Opening a PostgreSQL connection is expensive (a TCP and TLS handshake, authentication, and a server process on the other side), so the application keeps a few open and lends them to requests. It also **limits** concurrency to what the database can handle. When all are in use, further requests wait in the pool's queue, up to `connectionTimeoutMillis`.
*Follow-up: how many connections should a pool have?* Few: enough for `arrival rate × hold time`, and small compared with the database's cores. Ten to twenty per Node process is usual; measure.

**2. [J] The service is slow, the database CPU is low, and `pool.waitingCount` is above zero. What is going on?**
The requests are waiting for a connection, not for the database. Look for what holds connections: a slow call inside a transaction (many `idle in transaction` sessions in `pg_stat_activity`), a leak (idle count 0, total at max, never recovering), or genuinely too much concurrency for the pool size. In my test, awaiting a 200 ms call while holding the connection gave 47 req/s with 621 ms of every request spent waiting for a connection; releasing it first gave 176.
*Follow-up: how do you confirm it's a leak?* The pool total is at max with `idle = 0` and `waiting` keeps growing after the load stops.

**3. [M] Use Little's law to predict a pool's limit.**
Connections in use = arrival rate × hold time, so the maximum throughput of a pool is `max / hold time`. Ten connections held for 200 ms is 50 requests per second, whatever the database could do; the latency of an overloaded closed system is `clients / throughput` (40 clients at 47 req/s gave 0.85 s, as measured). So you shorten the hold time before you enlarge the pool.
*Follow-up: when does a bigger pool stop helping?* When the database's own capacity (cores, disk, locks) is the limit; extra connections then queue inside the database.

**4. [M] What does PgBouncer's transaction mode give you, and what does it break?**
It lets many client connections share a few server connections, lending one only for the duration of a transaction, so ten instances × ten connections need only tens of real connections. It breaks anything that relies on the same server connection across transactions: `SET` (use `SET LOCAL`), session advisory locks, `LISTEN`/`NOTIFY`, temporary tables, and protocol-level prepared statements depending on the version. Migrations connect directly. And it does not help with long transactions: an open transaction holds a server connection.
*Follow-up: how does Prisma handle it?* `pgbouncer=true` in the URL disables prepared statements, and a separate direct URL is used for migrations.

**5. [M] What do read replicas give you, and what goes wrong?**
More read capacity and a failover target, not more write capacity. Replication is asynchronous, so a replica lags: after a write the user's next read can show the old value (read-your-writes), and consecutive reads from different replicas can go backwards (monotonic reads). In my simulation, plain round robin returned 100, 100, 150, 100, 150, 150. Fixes: read from the primary for a short time after a write, pin a user to one replica, and always read the primary for reads that decide a write.
*Follow-up: how would you know the lag?* `pg_stat_replication.replay_lag` on the primary or `now() - pg_last_xact_replay_timestamp()` on the replica, exported as a metric and alerted on.

**6. [M] What happens when a connection timeout fires, and is it a good thing?**
`pool.connect()` rejects, the handler fails and, if unhandled, the client gets a 500. It is a good thing as load shedding: with a 500 ms timeout 29% of requests were refused quickly and the p99 dropped from 880 to 713 ms, while goodput stayed about the same, 46 against 47 req/s. It is not capacity. I would turn the error into a 503 with `Retry-After`, and alert on the rate of these errors.
*Follow-up: what is the risk?* Retries: clients that retry immediately turn shedding into a storm. Use jittered back-off (Day 125).

**7. [S] You go from 2 to 20 API instances. What happens to the database, and what do you do?**
Connections: `20 × pool max` plus workers and tools against `max_connections` (default 100): at pool 10 that is 200, so the database starts refusing connections before any pool is full. I set the per-instance pool from the budget (a handful, not the ORM's default), introduce PgBouncer in transaction mode with a direct URL for migrations, check for session state that it breaks, add `statement_timeout`, `lock_timeout` and `idle_in_transaction_session_timeout`, alert on pool wait time and `idle in transaction`, and verify with a load test that p99 and the database's CPU behave. Reads that tolerate staleness can go to a replica with read-your-writes handling; cheaper options (cache, N+1, indexes) come first.
*Follow-up: what is the next bottleneck after the pooler?* The database's cores and locks: hot rows (counters, stock), long transactions and write throughput, which need schema or design changes (Days 41, 124), not more connections.

**8. [S] A production incident: all requests fail with "timeout exceeded when trying to connect", the database is idle, and a restart fixes it for an hour. Diagnose.**
A connection leak: some code path acquires a client and does not release it on error, so the pool loses a connection each time that path fails; after `max` failures it is dead and everything times out, and a restart resets it. I would look at the pool metrics (idle falling to 0 and total at max while waiting rises), at `pg_stat_activity` for connections `idle` or `idle in transaction` from this application that never end, and search the code for `pool.connect()` without `try / finally` (or a Prisma interactive transaction that never ends). Fix the path, add `idle_in_transaction_session_timeout` as a safety net, add the wait-time and pool-exhausted alerts, and a test that forces the error path and checks the pool recovers.
*Follow-up: why a restart "fixes" it for an hour?* The leak happens at a rate (here one in five failing requests); the pool of ten is exhausted after about fifty such requests, whenever that is at your traffic.

## In a real codebase

This service has one Prisma client per process: [src/lib/prisma.ts](../../../../src/lib/prisma.ts) is `export const prisma = new PrismaClient();`, with no `connection_limit` or `pool_timeout` in code (I did not read `.env`, so any value in the URL is not known to me). So the pool size is whatever Prisma's default is for the host (`cores × 2 + 1` in the Prisma documentation, `> Verify:` for `@prisma/client ^6.1.0`), and the API and the Temporal worker are separate processes in [docker-compose.yaml](../../../../docker-compose.yaml), each with its own pool: on a 16-core host that is up to 66 connections for the pair, before a second API instance (Day 99). The code is also written to be gentle with it, which is the part to learn from. The analytics cache's version probe in [analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) runs five aggregate queries in one `Promise.all` and is reused for one second (`VERSION_PROBE_TTL_MS`), so a burst of requests costs one probe, not one per request; `CLAUDE.md` section 6 says large loads are read in batches ("queried 75 funds at a time") and yield to the event loop between them, which keeps each query short and each connection's hold time small; and the loads go through one shared memo, so concurrent requests share an in-flight load instead of each taking connections. The risk is the same as in the experiment: a request that held a connection while waiting for something else would show up as pool wait time, and this code does not export that number (there is no `/metrics`, Day 81). I read these files and did not run the service.

## Further reading

- Prisma documentation, "Connection pool" (`connection_limit`, `pool_timeout`, the default size formula) and "PgBouncer" (`pgbouncer=true`, `directUrl`): https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/databases-connections
- PgBouncer documentation (pool modes, `default_pool_size`, `max_client_conn`, features not supported in transaction mode): https://www.pgbouncer.org/features.html
- PostgreSQL documentation, "High Availability, Load Balancing, and Replication" (hot standby, query conflicts, replication lag): https://www.postgresql.org/docs/current/high-availability.html

Next: [Day 101: Rate-limit algorithms and distributed limits](day-101-rate-limit-algorithms.md)
