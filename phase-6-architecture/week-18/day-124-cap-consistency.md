# Day 124: CAP, eventual consistency, consistency inside one database vs across services

**Day 124 · Phase 6: Architecture · Week 18 · Level: Senior**

## Goal

By the end of today you can:

- explain what "consistency" means in ACID, in CAP and in replication, state the CAP theorem correctly (and PACELC), and show both trade-offs on a real PostgreSQL primary and replica: stale reads, the latency of synchronous replication, and writes that block when the synchronous replica is gone;
- name the session guarantees (read-your-writes, monotonic reads, causal) and implement read-your-writes with a position token, on a replica and on an event-fed projection;
- write a consistency map for an API: which reads must be strong, which may be stale and for how long, and where each invariant is enforced.

## Recall (10 min)

1. (Day 123) What does the transactional outbox guarantee, and what does it not?
2. (Day 115) What does a version column on an aggregate prevent, and what happens when the check fails?
3. (Day 100) Name the two anomalies a read replica causes and one routing rule against each.

<details>
<summary>Answers</summary>

1. No phantom events (a rolled-back change leaves no row) and no lost events (a committed row stays until relayed). It does not guarantee exactly once or order: a relay crash after the confirm republishes a batch, and parallel relays (or a republished batch) reorder events of one aggregate.
2. Lost updates between concurrent writers: each save is `UPDATE … WHERE id = $1 AND version = $2`, and zero rows updated means someone else saved first. The caller gets a conflict (409/412) or reloads and retries when the operation is safe to repeat.
3. Read-your-writes breaks (you save, the next read on a lagging replica shows the old value): send that user's reads to the primary for a while after a write, or until the replica has replayed the write's log position. Monotonic reads break (values go back in time across replicas with different lag): pin a session to one replica.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows with two PostgreSQL 18 servers in Docker (a primary and a streaming replica with `recovery_min_apply_delay = 200ms`, so the lag is visible and repeatable), `pg` 8.23, Express 5.3.0.

### Three meanings of "consistent"

| Where | Meaning | Example |
| ----- | ------- | ------- |
| **ACID** | a transaction moves the database from one valid state to another: constraints and invariants hold | `on_hand >= 0`, every order line references an existing product |
| **CAP** | **linearizability**: every read sees the latest completed write, as if there were one copy of the data | after "stock = 5" is acknowledged, nobody anywhere reads 6 |
| **Replication / distributed systems** | a spectrum of guarantees about what readers may see while copies catch up | "eventually all replicas agree", "you see your own writes" |

Interview answers go wrong when these are mixed up. ACID's C is about invariants and is mostly the application's job (with constraints helping, Day 38). CAP's C is about copies.

### Consistency inside one database

Inside one PostgreSQL server, writes and reads go to one copy. A committed transaction is visible to every transaction that starts afterwards; isolation levels (Day 40) decide what concurrent transactions see; row locks and conditional updates (Day 41) protect invariants under concurrency. This is the strongest, cheapest consistency you will ever have, which is why Stockroom keeps the place-order invariant ("stock never below zero, ledger equals `on_hand`") inside **one transaction in one database**.

It ends the moment you add a second copy (a replica, a cache, a projection, another service's database). From then on, someone can read a copy that has not caught up.

### The CAP theorem, stated correctly

In a system that keeps data on several nodes, when the network **partitions** (some nodes cannot reach others), each node that receives a request must choose:

- **Consistency (C)**: refuse or block the request rather than risk answering with stale data or accepting a write the other side cannot see;
- **Availability (A)**: answer anyway, possibly with stale data, possibly accepting writes that conflict with writes on the other side.

It is not "pick two of three". Partitions happen whether you like it or not (P is not optional in a distributed system), so the real statement is: **during a partition, choose C or A**. When there is no partition you can have both.

**PACELC** adds the part that matters every day: if there is a Partition, choose Availability or Consistency; **Else**, choose **Latency** or **Consistency**. Keeping copies in step costs round trips on every write, even when nothing is broken.

### Both trade-offs, measured on PostgreSQL

Today's Code section runs a primary and a replica that applies changes 200 ms late, writes on the primary and reads on the replica:

| Configuration | Stale replica reads right after a write | Commit time |
| ------------- | --------------------------------------- | ----------- |
| Asynchronous replication (the default) | **10 / 10** | about 4 ms |
| Asynchronous + read-your-writes token (wait until the replica has replayed the write's log position) | 0 / 10 | about 4 ms, then the **read** waits about 200 ms |
| `synchronous_commit = remote_apply` with the replica in `synchronous_standby_names` | 0 / 10 | **about 202 ms** |

That is PACELC's "else" in numbers: with no failure at all, consistency on the replica costs either the writer (every commit waits for the replica) or the reader (it waits for the replica), and asynchronous replication is fast because it gives up consistency.

Then the synchronous replica is stopped, which from the primary's point of view is a partition:

```text
write with the sync replica down: no answer after 3000 ms
  another session reads on_hand=906104 while the writer waits          (the old value)
  primary NOTICE/WARNING: canceling wait for synchronous replication due to user request |
    The transaction has already committed locally, but might not have been replicated to the standby.
  after cancel: committed after 3008 ms; another session now reads on_hand=424242
after switching to async: a write commits in 2.6 ms
```

- With synchronous replication, Postgres chose **C**: the write blocked rather than be acknowledged without a replica. For the business, that is an outage of every write.
- While the writer waited, other sessions still saw the **old** value: the commit record was on the primary's disk, but the transaction was not yet visible.
- Cancelling the wait made the client receive a **success** together with a warning that the transaction "has already committed locally, but might not have been replicated". If the primary died now and the replica were promoted, that acknowledged write would be gone. Most drivers and applications never look at that warning.
- Switching back to asynchronous replication (`synchronous_standby_names = ''`) restored writes in 2.6 ms: choosing **A**, at the price that a failover can lose the last acknowledged writes. Many production setups use two or more synchronous candidates with `ANY 1 (…)` so one replica can fail without blocking writes.

### Consistency models, from strong to weak

| Model | Guarantee | Typical source |
| ----- | --------- | -------------- |
| **Linearizable** (strong) | every read sees the latest acknowledged write | one primary; consensus systems (etcd, ZooKeeper); synchronous `remote_apply` |
| **Sequential** | everyone sees all writes in the same order, possibly late | a single replicated log |
| **Causal** | if B depends on A (a reply to a comment), everyone sees A before B | causal tokens, vector clocks |
| **Read-your-writes** | a client sees its own writes | a token with the write's position; reading the writer's own data from the primary |
| **Monotonic reads** | a client never sees time go backwards | sticky sessions to one replica |
| **Eventual** | if writes stop, all copies converge | asynchronous replicas, caches with TTL, event-fed projections |

The last four are **session guarantees**: they are what users notice ("I saved and it is not there", "it was there and now it is gone"), and they are much cheaper than linearizability because they only constrain one client's view.

### Across services: eventual consistency by design

Between services there is no shared transaction (Day 123), so every copy of another service's data is a projection fed by events, and it **lags**:

| Projection read | Stale right after the write | Wait for freshness |
| --------------- | --------------------------- | ------------------ |
| Without a token | **20 / 20** | none: stale answer |
| With `X-Min-Position` (the write's outbox position) | 0 / 20 | p50 202–215 ms, max 235–244 ms (three runs) |

The projector in the demo polls every 250 ms, standing in for relay + broker + consumer latency. The tools against stale reads are the same as on replicas:

1. **Return the result of the write in the write's response.** `POST /v1/orders` answers `201` with the order. The client needs no read at all, so nothing can be stale. This handles most "I saved and it is not there" complaints.
2. **Read-your-writes tokens.** The write returns a position (an outbox id, an aggregate version, a WAL LSN), the client sends it back, and the read waits until the copy has reached it, up to a limit, then falls back (to the owner, or a `503` with `Retry-After`, or a stale answer marked as such).
3. **Route reads that decide writes to the owner.** A stock check before reserving, a balance check before paying, an authorisation check: never from a projection or a replica (Day 100's rule).
4. **Show staleness honestly** where it is acceptable: "updated 2 minutes ago" on a report.

A projection's checkpoint (`projector_state.position` in the demo) must move **in the same transaction** as the projected rows; otherwise a crash between them re-applies or skips events. And a projector that reads "events with id greater than my position" has the sequence-gap problem of Day 106: a lower id that commits later is skipped forever. The demo writes sequentially, so it is safe there; Stockroom's projection consumes from the broker instead (the relay finds late rows because it polls `published_at IS NULL`) and uses version guards.

### Invariants live in one place

"Stock never goes below zero" cannot be enforced by two services that each see an eventually consistent copy of the other. Two customers ordering the last unit through two instances, each checking a slightly stale stock projection, both succeed. Rules:

- Every invariant has **one owner** that enforces it inside its own transaction (Day 115's aggregate: Inventory decrements stock with a conditional update).
- Other services **ask the owner** (a reservation command) or accept being corrected later (a compensation, Day 123).
- Where business allows, **relax the invariant** into a policy with a compensation: airlines overbook and compensate; a shop may accept the order and apologise. That is a product decision, not an engineering shortcut.

### Conflicts when several copies accept writes

Single-leader systems (Postgres with replicas) avoid write conflicts: only the primary accepts writes. Multi-leader and leaderless systems (Dynamo-style stores, multi-region active-active) must resolve concurrent writes:

- **Last write wins** by timestamp: simple, and it silently loses updates; machine clocks drift, so "last" may not be last.
- **Version vectors**: detect that two writes were concurrent, then merge or ask.
- **CRDTs** (conflict-free replicated data types): counters, sets and maps whose merge is mathematically defined, so replicas converge without coordination.
- **Quorums** (N replicas, write to W, read from R, with R + W > N): a read overlaps the latest write's replicas, which gives stronger reads at the price of latency and availability.

For Stockroom, the answer is to keep one leader for writes and use the techniques above only for read copies. Knowing these names is enough at most senior interviews; being able to say why you do not need them is better.

### Do not order events with clocks

Timestamps from different machines are not comparable to the millisecond: clocks drift and jump (NTP corrections, virtual machines pausing). Order events of one entity by a **version or sequence assigned by its owner** (Day 115's aggregate version, the outbox id within one database), not by `created_at` from several hosts.

## Code (20 min)

### 1. A real primary and replica

Create the pair once (Git Bash on Windows: `export MSYS_NO_PATHCONV=1` first). The replica's entrypoint takes a base backup on first start and adds a 200 ms apply delay:

```bash
docker network create pgrepl
docker run -d --name pg-primary --network pgrepl -p 5434:5432 -e POSTGRES_USER=lab -e POSTGRES_PASSWORD=lab -e POSTGRES_DB=lab \
  postgres:18-alpine -c wal_level=replica -c max_wal_senders=5
sleep 6
docker exec pg-primary sh -c 'echo "host replication repl all scram-sha-256" >> "$PGDATA/pg_hba.conf"'
docker exec pg-primary psql -U lab -d lab -c "create role repl with replication login password 'replpw'" -c "select pg_reload_conf()"
docker run -d --name pg-replica --network pgrepl -p 5435:5432 -e PGPASSWORD=replpw --entrypoint sh postgres:18-alpine -c '
  set -e; mkdir -p "$PGDATA"; chown -R postgres:postgres /var/lib/postgresql; chmod 700 "$PGDATA";
  if [ ! -s "$PGDATA/PG_VERSION" ]; then
    gosu postgres pg_basebackup -h pg-primary -U repl -D "$PGDATA" -R -X stream -c fast;
    echo "recovery_min_apply_delay = 200ms" >> "$PGDATA/postgresql.auto.conf";
    echo "primary_conninfo = '"'"'host=pg-primary user=repl password=replpw application_name=replica1'"'"'" >> "$PGDATA/postgresql.auto.conf";
  fi
  exec gosu postgres postgres'
sleep 8
docker exec pg-primary psql -U lab -d lab -Atc "select application_name, state, sync_state from pg_stat_replication"   # replica1|streaming|async
```

Notes: the `postgres:18` images keep data in `PGDATA=/var/lib/postgresql/18/docker` (earlier majors used `/var/lib/postgresql/data`), which is why the script uses `$PGDATA`; `pg_basebackup -R` writes `standby.signal` and a `primary_conninfo`, and the line appended after it sets `application_name`, the name `synchronous_standby_names` refers to. The `if` makes a restart of the replica container skip the base backup.

```ts
// d124/replica.ts: real PostgreSQL streaming replication (replica applies WAL 200 ms late).
// 1) async: read-your-writes on the replica; 2) an LSN token; 3) synchronous remote_apply; 4) the sync replica goes down.
import pg from 'pg';
import { execSync } from 'node:child_process';
import { setTimeout as sleep } from 'node:timers/promises';

const REPLICA_CONTAINER = process.env.REPLICA_CONTAINER ?? 'pg-replica';

const PRIMARY = process.env.PRIMARY_URL ?? 'postgresql://lab:lab@localhost:5434/lab';
const REPLICA = process.env.REPLICA_URL ?? 'postgresql://lab:lab@localhost:5435/lab';
const primary = new pg.Client(PRIMARY), replica = new pg.Client(REPLICA), admin = new pg.Client(PRIMARY);
await primary.connect(); await replica.connect(); await admin.connect();
replica.on('error', (e) => console.log(`  replica connection lost: ${e.message}`));   // without a listener, this error kills the process

await admin.query("alter system set synchronous_standby_names = ''"); await admin.query('select pg_reload_conf()');
await primary.query('drop table if exists d124_stock; create table d124_stock (id int primary key, on_hand int not null); insert into d124_stock values (1, 0)');
await sleep(500);                                                                   // let the replica create the table

const readReplica = async () => (await replica.query('select on_hand from d124_stock where id = 1')).rows[0]?.on_hand as number | undefined;
const ms = (t: bigint) => Number(process.hrtime.bigint() - t) / 1e6;

async function round(label: string, opts: { token?: boolean; syncApply?: boolean }) {
  await primary.query(`set synchronous_commit = ${opts.syncApply ? 'remote_apply' : 'on'}`);
  let stale = 0; const commitMs: number[] = []; const waitMs: number[] = [];
  for (let i = 1; i <= 10; i++) {
    const value = Math.floor(Math.random() * 1e6);
    const t = process.hrtime.bigint();
    await primary.query('update d124_stock set on_hand = $1 where id = 1', [value]);  // autocommit: one transaction
    commitMs.push(ms(t));
    if (opts.token) {                                                                // read-your-writes by log position
      const { rows } = await primary.query('select pg_current_wal_lsn()::text as lsn');
      const w = process.hrtime.bigint();
      while (!(await replica.query('select pg_last_wal_replay_lsn() >= $1::pg_lsn as ok', [rows[0].lsn])).rows[0].ok) await sleep(5);
      waitMs.push(ms(w));
    }
    if ((await readReplica()) !== value) stale++;
    await sleep(300);
  }
  const avg = (xs: number[]) => (xs.length ? (xs.reduce((a, b) => a + b, 0) / xs.length).toFixed(1) : '-');
  console.log(`${label.padEnd(34)} stale replica reads=${stale}/10  commit avg=${avg(commitMs).padStart(6)} ms  token wait avg=${avg(waitMs)} ms`);
}

await round('async replication', {});
await round('async + LSN token', { token: true });
await admin.query("alter system set synchronous_standby_names = 'replica1'"); await admin.query('select pg_reload_conf()');
await sleep(500);
console.log('sync_state:', (await admin.query('select sync_state from pg_stat_replication')).rows.map((r) => r.sync_state).join(','));
await round('synchronous_commit = remote_apply', { syncApply: true });

// 4) the synchronous replica goes down
execSync(`docker stop ${REPLICA_CONTAINER}`, { stdio: 'ignore' });
await primary.query('set synchronous_commit = remote_apply');
primary.on('notice', (n) => console.log(`  primary NOTICE/WARNING: ${n.message} | ${n.detail ?? ''}`));
const pid = (await primary.query('select pg_backend_pid() as pid')).rows[0].pid;
const t = process.hrtime.bigint();
const write = primary.query('update d124_stock set on_hand = 424242 where id = 1').then(() => `committed after ${ms(t).toFixed(0)} ms`);
const outcome = await Promise.race([write, sleep(3000).then(() => 'no answer after 3000 ms')]);
console.log(`write with the sync replica down: ${outcome}`);
console.log(`  another session reads on_hand=${(await admin.query('select on_hand from d124_stock where id = 1')).rows[0].on_hand} while the writer waits`);
await admin.query('select pg_cancel_backend($1)', [pid]);                          // give up waiting
console.log(`  after cancel: ${await write}; another session now reads on_hand=${(await admin.query('select on_hand from d124_stock where id = 1')).rows[0].on_hand}`);

// choose availability: drop back to asynchronous replication
await admin.query("alter system set synchronous_standby_names = ''"); await admin.query('select pg_reload_conf()');
const t2 = process.hrtime.bigint();
await primary.query('update d124_stock set on_hand = 7 where id = 1');
console.log(`after switching to async: a write commits in ${ms(t2).toFixed(1)} ms`);
execSync(`docker start ${REPLICA_CONTAINER}`, { stdio: 'ignore' });
await primary.end(); await replica.end().catch(() => {}); await admin.end();
```

Run: `npx tsx d124/replica.ts`. Output (the same within a few milliseconds in three runs):

```text
async replication                  stale replica reads=10/10  commit avg=   4.0 ms  token wait avg=- ms
async + LSN token                  stale replica reads=0/10  commit avg=   4.0 ms  token wait avg=199.9 ms
sync_state: sync
synchronous_commit = remote_apply  stale replica reads=0/10  commit avg= 202.3 ms  token wait avg=- ms
  replica connection lost: terminating connection due to administrator command
  replica connection lost: Connection terminated unexpectedly
write with the sync replica down: no answer after 3000 ms
  another session reads on_hand=906104 while the writer waits
  primary NOTICE/WARNING: canceling wait for synchronous replication due to user request | The transaction has already committed locally, but might not have been replicated to the standby.
  after cancel: committed after 3008 ms; another session now reads on_hand=424242
after switching to async: a write commits in 2.6 ms
```

The first version of the script had no `'error'` listener on the replica client. Stopping the replica terminated that connection, `pg.Client` emitted `'error'` with nobody listening, and the whole process crashed with `Unhandled 'error' event`. Every long-lived `pg.Client` (and `Pool`, Day 43) needs an `'error'` listener; a database restart must not kill your API.

### 2. A projection and a read-your-writes token

```ts
// d124/projection.ts: a read model built from events lags the source of truth. Measure the stale read, then fix
// read-your-writes with a position token: the write returns the event's position, the read waits until the projection has it.
import express from 'express';
import pg from 'pg';
import { once } from 'node:events';
import type { AddressInfo } from 'node:net';
import { setTimeout as sleep } from 'node:timers/promises';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL ?? 'postgresql://stockroom:stockroom@localhost:5433/stockroom' });
await pool.query(`
  drop table if exists d124_order_summary, d124_projector_state, d124_outbox_events, d124_orders;
  create table d124_orders (id bigint generated always as identity primary key, customer_id text not null, total_minor int not null);
  create table d124_outbox_events (id bigint generated always as identity primary key, type text not null, payload jsonb not null);
  create table d124_order_summary (customer_id text primary key, orders_count int not null, total_minor bigint not null);
  create table d124_projector_state (name text primary key, position bigint not null);   -- the projector's checkpoint
  insert into d124_projector_state values ('d124_order_summary', 0);
`);

// The projector: polls events after its position every 250 ms (stands in for relay + broker + consumer lag).
let stop = false;
async function projector() {
  while (!stop) {
    const c = await pool.connect();
    try {
      await c.query('begin');
      const pos = Number((await c.query("select position from d124_projector_state where name = 'd124_order_summary' for update")).rows[0].position);
      const { rows } = await c.query('select id, payload from d124_outbox_events where id > $1 order by id', [pos]);
      for (const r of rows) {
        await c.query(`insert into d124_order_summary as s values ($1, 1, $2)
                       on conflict (customer_id) do update set orders_count = s.orders_count + 1,
                         total_minor = s.total_minor + excluded.total_minor`,
          [r.payload.customerId, r.payload.totalMinor]);
      }
      // the checkpoint moves in the SAME transaction as the projection rows: a crash replays nothing twice
      if (rows.length) await c.query("update d124_projector_state set position = $1 where name = 'd124_order_summary'", [rows.at(-1).id]);
      await c.query('commit');
    } finally { c.release(); }
    await sleep(250);
  }
}
const projecting = projector();

const app = express();
app.use(express.json());
app.post('/orders', async (req, res) => {
  const c = await pool.connect();
  try {
    await c.query('begin');
    await c.query('insert into d124_orders (customer_id, total_minor) values ($1, $2)', [req.body.customerId, req.body.totalMinor]);
    const { rows } = await c.query("insert into d124_outbox_events (type, payload) values ('order.placed', $1) returning id", [req.body]);
    await c.query('commit');
    res.status(201).set('X-Position', String(rows[0].id)).json({ ok: true });   // the consistency token
  } catch (e) { await c.query('rollback'); throw e; } finally { c.release(); }
});
app.get('/customers/:id/summary', async (req, res) => {
  const min = Number(req.get('X-Min-Position') ?? 0);
  const deadline = Date.now() + 1000;
  for (;;) {
    const { rows } = await pool.query(
      `select coalesce(s.orders_count, 0) as orders_count, coalesce(s.total_minor, 0) as total_minor, p.position
         from d124_projector_state p left join d124_order_summary s on s.customer_id = $1 where p.name = 'd124_order_summary'`, [req.params.id]);
    const row = rows[0];
    if (Number(row.position) >= min) return res.json({ ordersCount: row.orders_count, totalMinor: Number(row.total_minor), position: Number(row.position) });
    if (Date.now() > deadline) return res.status(503).set('Retry-After', '1').json({ error: { code: 'NOT_YET_CONSISTENT', message: 'try again', details: null } });
    await sleep(25);
  }
});
const server = app.listen(0); await once(server, 'listening');
const base = `http://localhost:${(server.address() as AddressInfo).port}`;

async function post(n: number) {
  const r = await fetch(`${base}/orders`, { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ customerId: 'alice', totalMinor: n }) });
  if (r.status !== 201) throw new Error(`POST /orders answered ${r.status}`);
  return r;
}
let stale = 0;
for (let i = 1; i <= 20; i++) {                                        // write, then read immediately (no token)
  await post(1000);
  const s = (await (await fetch(`${base}/customers/alice/summary`)).json()) as { ordersCount: number };
  if (s.ordersCount < i) stale++;
  await sleep(37);
}
console.log(`read right after write, no token: ${stale}/20 reads were stale`);

await sleep(400);
const waits: number[] = []; let staleWithToken = 0;
for (let i = 0; i < 20; i++) {                                         // write, then read with the token
  const r = await post(500);
  const t = Date.now();
  const res = await fetch(`${base}/customers/alice/summary`, { headers: { 'X-Min-Position': r.headers.get('X-Position')! } });
  const s = (await res.json()) as { ordersCount: number };
  waits.push(Date.now() - t);
  if (res.status !== 200 || s.ordersCount < 21 + i) staleWithToken++;           // a 503 NOT_YET_CONSISTENT counts as stale
  await sleep(37);
}
waits.sort((a, b) => a - b);
console.log(`read with X-Min-Position: ${staleWithToken}/20 stale; wait p50=${waits[10]}ms max=${waits[19]}ms`);
stop = true; await projecting; server.close(); await pool.end();
```

Run: `npx tsx d124/projection.ts`. Output:

```text
read right after write, no token: 20/20 reads were stale
read with X-Min-Position: 0/20 stale; wait p50=215ms max=244ms
```

The demo uses its own `d124_*` tables. A projection that is behind answers with the old count; with the token, the read waits for the projector (one poll interval, about 200 ms here) and is always fresh; after 1 s it would give up with `503 NOT_YET_CONSISTENT` and `Retry-After`.

## Build (20 min)

**Goal:** Stockroom has a written consistency map of every read path, and a Reporting projection of orders per customer, fed by order events from RabbitMQ, idempotent and order-tolerant, with read-your-writes through a consistency token and a fallback to the owner.

**Steps**

1. **`docs/architecture/consistency.md`**: a table with one row per read endpoint (`GET /v1/products`, `/v1/products/:id`, `/v1/orders`, `/v1/orders/:id`, `/v1/me`, `/v1/reports/stock-movements.csv`, `/v1/stream/stock`, `/v1/stock/changes`, the new `/v1/me/order-summary`). Columns: source (primary, Redis cache, HTTP cache, projection, replica if you have one), maximum staleness (for example "TTL 30 s", "projection lag, normally < 1 s"), required guarantee (strong / read-your-writes / eventual), and the mechanism that provides it. Add a second table of **invariants** with their single owner and enforcement (`on_hand >= 0`: Inventory, conditional `UPDATE` + `CHECK`; one payment per order: Payments, provider idempotency key + `payment_events` dedupe; SKU unique: Catalog, `UNIQUE`).
2. **The projection table** (owned by Reporting): `customer_order_view (order_id uuid primary key, customer_id uuid not null, status text not null, total_minor int not null, version int not null, updated_at timestamptz not null)` with an index on `customer_id`.
3. **The consumer** `src/modules/reporting/order-summary.consumer.ts` on queue `order-summary` (bound to `order.#` since Day 121), through the Day 122 runner. It handles `order.placed`, `order.paid`, `order.cancelled`, `order.fulfilled` with **one** version-guarded upsert (`ON CONFLICT (order_id) DO UPDATE … WHERE v.version < excluded.version`), using the `aggregate-version` header the relay sets (Day 123). No inbox needed: the guarded upsert is naturally idempotent and order-tolerant. Write in a comment why.
4. **The consistency token.** `POST /v1/orders` and `POST /v1/orders/:id/cancel` add a response header `X-Consistency-Token: <orderId>:<version>` (the aggregate version after the change).
5. **`GET /v1/me/order-summary`** (Reporting's router): `{ ordersCount, paidCount, cancelledCount, totalPaidMinor, asOf }` computed from `customer_order_view` for the current user. If the request carries `X-Consistency-Token`, poll every 25 ms up to 500 ms (or the request's remaining budget from Day 104, if smaller) until the view has that order at that version or higher. If it is still behind, **fall back** to Orders' public API (a strong read from the owner), answer `200` and set `X-Consistency: owner-fallback`; otherwise `X-Consistency: projection`.
6. **Measure the lag** with a histogram `order_summary_lag_seconds` (now minus the event's `timestamp` property, observed in the consumer) and note its p95 in `consistency.md`.

**Acceptance criteria**

```bash
H=(-H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json')
curl -si -X POST localhost:3000/v1/orders "${H[@]}" -d '{"lines":[{"productId":1,"quantity":1}]}' | grep -i x-consistency-token   # X-Consistency-Token: <uuid>:1
TOKEN_HDR=$(curl -si -X POST localhost:3000/v1/orders "${H[@]}" -d '{"lines":[{"productId":1,"quantity":1}]}' | awk -F': ' 'tolower($1)=="x-consistency-token"{print $2}' | tr -d '\r')
curl -s localhost:3000/v1/me/order-summary -H "Authorization: Bearer $TOKEN"                                          # may not count the new order yet
curl -si localhost:3000/v1/me/order-summary -H "Authorization: Bearer $TOKEN" -H "X-Consistency-Token: $TOKEN_HDR" | grep -iE '^x-consistency|ordersCount'   # counts it; X-Consistency: projection
docker compose stop worker                                                                                             # projection frozen
TOKEN_HDR=$(curl -si -X POST … same as above …)
curl -si localhost:3000/v1/me/order-summary -H "Authorization: Bearer $TOKEN" -H "X-Consistency-Token: $TOKEN_HDR" | grep -i '^x-consistency:'   # owner-fallback, after ~500 ms
docker compose start worker
test -f docs/architecture/consistency.md && grep -c '|' docs/architecture/consistency.md                               # both tables present
npx vitest run                                                                                                         # green, including a test that delivers paid before placed and a duplicate placed
```

<details>
<summary>Solution notes</summary>

```ts
// src/modules/reporting/order-summary.consumer.ts
import { z } from 'zod';
import type { PrismaClient } from '@prisma/client';

export const OrderEvent = z.object({
  orderId: z.string().uuid(), customerId: z.string().uuid(),
  status: z.enum(['pending', 'paid', 'cancelled', 'fulfilled']), totalMinor: z.number().int(),
});

/** One guarded upsert handles every order event. Idempotent (a duplicate has the same version, so `<` fails)
 *  and order-tolerant (an older event has a lower version). That is why this consumer needs no inbox. */
export function orderSummaryHandler(prisma: PrismaClient) {
  return async (e: z.infer<typeof OrderEvent>, meta: { messageId: string; version: number }) => {
    const n = await prisma.$executeRaw`
      INSERT INTO customer_order_view AS v (order_id, customer_id, status, total_minor, version, updated_at)
      VALUES (${e.orderId}::uuid, ${e.customerId}::uuid, ${e.status}, ${e.totalMinor}, ${meta.version}, now())
      ON CONFLICT (order_id) DO UPDATE
        SET status = excluded.status, total_minor = excluded.total_minor, version = excluded.version, updated_at = now()
        WHERE v.version < excluded.version`;
    return n === 1 ? 'applied' : 'duplicate';
  };
}
```

- **Event payloads**: since `order.paid` and `order.cancelled` carry the status and total too (fat events, Day 123), every event can upsert the whole row. A thin `{ orderId }` event would force the consumer to call Orders, which defeats the projection.
- **The version comes from the message header** (`aggregate-version`), so extend the Day 122 runner to pass `msg.properties.headers` into `meta`. Validate it as a positive integer; a missing version is a permanent error.
- **The wait loop** is the demo's: `for (;;) { read; if fresh return; if (Date.now() > deadline) break; await sleep(25, undefined, { signal: req.deadlineSignal }) }`, then the fallback. Passing the request's signal (Day 104) stops waiting when the client is gone.
- **The fallback** is `OrdersFacade.getCustomerSummary(customerId)`, exported from the Orders module's index (Day 116), never a query on Orders' tables from Reporting. Note the trade-off in `consistency.md`: under a projection outage the fallback moves Reporting's load onto Orders.
- **The out-of-order test**: deliver `paid v2`, then `placed v1`, then `placed v1` again; expect one row, `paid`, version 2.

</details>

## Pitfalls

- **"CAP: pick two of three."** Partitions are not optional; the choice is C or A during a partition, and latency or C otherwise (PACELC).
- **Reading your own write from a replica or projection** without a token or a write-response body: "I saved and it's gone" bug reports.
- **Deciding a write from a stale copy**: a stock or balance check on a replica or projection, followed by a write, is a race that oversells.
- **Synchronous replication to a single replica**: one replica failure stops every write; use `ANY 1 (r1, r2)` or accept async.
- **Ignoring the "committed locally" warning** after a cancelled synchronous wait: the client believes the write is durable on two nodes.
- **No `'error'` listener on a long-lived `pg.Client`**: a database restart crashes the process (measured).
- **A projection checkpoint saved outside the projection's transaction**: crashes re-apply or skip events.
- **A projector reading "ids greater than my position"**: skips rows that commit late (Day 106's gap).
- **Ordering events by timestamps from different machines**: clock drift makes "last write wins" lose the wrong write.
- **Invariants split across services**, each checking an eventually consistent copy of the other.
- **Waiting forever for freshness**: every read-your-writes wait needs a limit and a fallback.

## Interview corner

**1. [J] What does eventual consistency mean?**
If writes stop, all copies of the data converge to the same value, but in the meantime a read may return an older value. Caches with a TTL, asynchronous replicas and projections built from events are eventually consistent. The questions to answer are how stale a read can be and which reads cannot tolerate it.
*Follow-up: give an example in an API.* A "my orders summary" built from events may not count an order placed a second ago.

**2. [M] State the CAP theorem correctly.**
In a distributed data store, when a network partition separates nodes, a node must either refuse or delay requests to stay consistent (linearizable), or answer them and risk stale reads or conflicting writes to stay available. Partitions are not optional, so it is a choice between C and A during a partition, not "two of three". PACELC adds that without a partition you trade latency for consistency.
*Follow-up: show me that trade-off in PostgreSQL.* Synchronous replication with `remote_apply`: replica reads were never stale, but every commit took about 202 ms instead of 4 ms, and when the synchronous replica stopped, writes blocked until I switched to asynchronous replication.

**3. [M] A user saves their profile and the next page shows the old data. Why, and how do you fix it?**
The read went to a copy that had not caught up: a replica, a cache or a projection. Fixes, in order of preference: return the updated resource in the write's response; for reads shortly after a write, route that user's reads to the primary or owner; or give the client a token (an LSN, an outbox position, a version) and make the read wait until the copy reaches it, with a limit and a fallback. Pinning a session to one replica gives monotonic reads but not read-your-writes.
*Follow-up: how did your token perform?* On a replica with 200 ms apply delay, 10 of 10 immediate reads were stale without it, 0 of 10 with it, at about 200 ms of wait.

**4. [M] Where do you enforce "stock never goes below zero" in a system with several services?**
In one place: the service that owns stock, inside its own transaction, with a conditional update and a database constraint. Other services ask it to reserve stock and get yes or no; they never check a projection of stock and then decide. If two services each checked an eventually consistent copy, two customers could both buy the last unit.
*Follow-up: and if the business wants to sell even when Inventory is down?* Then it is a policy, not an invariant: accept the order as pending and compensate (cancel or backorder) if the reservation later fails, which is a product decision.

**5. [S] You run PostgreSQL with one synchronous replica. The replica's host dies. What happens, and what would you configure?**
Every commit waits for a replica that will not answer, so writes hang: the system has chosen consistency over availability. If a client or operator cancels the wait, Postgres reports that the transaction committed locally but may not be replicated, and the client sees success. I would configure `synchronous_standby_names = 'ANY 1 (r1, r2)'` with two replicas so one can fail, alert on synchronous standby count, and have a runbook to drop to asynchronous replication with an explicit acceptance of possible loss on failover.
*Follow-up: what does the write's own session see while it waits?* Nothing yet; and other sessions still saw the old value in my test until the wait ended.

**6. [S] How do you make a projection safe against duplicates, reordering and crashes?**
Duplicates and reordering: carry the aggregate's version in each event and apply only newer versions with a guarded upsert, which makes the handler naturally idempotent; or use an inbox for effects that are not "latest state wins". Crashes: the projection's checkpoint, if it has one, moves in the same transaction as the projected rows. Gaps: do not read the source with "ids greater than my last id"; consume from the broker or read with a safety lag. Rebuilds: the projection can be dropped and replayed from the events or rebuilt from the owner.
*Follow-up: how do you know it is healthy?* A lag histogram (now minus event time) and an alert on its p95, plus a periodic reconciliation against the owner.

**7. [S] Your team wants active-active writes in two regions. What do you ask?**
What happens to concurrent writes to the same record in both regions: last-write-wins by timestamp silently loses one of them, and clocks are not reliable; version vectors detect conflicts but someone must merge; CRDTs work for counters and sets, not for "stock never below zero". Then: which data really needs local writes? Usually you keep a single leader per entity (home region per customer or tenant) and replicate reads, so each invariant still has one owner, and accept higher latency for the few cross-region writes.
*Follow-up: and quorums?* With N replicas, writing to W and reading from R with R + W > N gives reads that overlap the latest write, at the price of latency and of failing when too few replicas answer.

## In a real codebase

This repository reads and writes one PostgreSQL database through Prisma, so its consistency questions are about copies inside the process rather than replicas. [src/modules/analytics-core/analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) memoises heavy analytics loads and drops the whole memo when a **data-version token** changes. The token is built from the data's `asOf`, the count and latest `updatedAt` of `SyncRun` rows that have written something (not RUNNING, or with completed steps; SEBA runs excluded because they write tables the analytics do not read), and the count and latest `syncedAt` of the funds, managers and categories tables. That is today's position token applied to a cache: readers compare a cheap "how far has the data got" value instead of the data itself. The consistency budget is written down in two constants: a version probe is reused for `VERSION_PROBE_TTL_MS = 1_000`, so a reader can be up to about a second behind a change; and `ENTRY_TTL_MS` (6 hours) is the backstop for writers that do not move the token (a daily backfill, one-off scripts), whose changes can therefore stay invisible for up to six hours. For data that changes in batches from workflows that is a reasonable map; for per-user writes that need read-your-writes it would not be.

## Further reading

- PostgreSQL documentation, synchronous replication and `synchronous_commit` (`remote_apply`): https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION
- PostgreSQL documentation, `recovery_min_apply_delay` and WAL position functions (`pg_current_wal_lsn`, `pg_last_wal_replay_lsn`): https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-CONTROL
- Werner Vogels, "Eventually Consistent" (session guarantees from the practitioner's side): https://www.allthingsdistributed.com/2008/12/eventually_consistent.html

Next: [Day 125: Resilience: timeouts, retries, breakers, bulkheads](day-125-resilience.md)
