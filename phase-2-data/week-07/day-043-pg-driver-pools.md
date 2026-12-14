# Day 43: The `pg` driver, connection pools and SQL injection

**Day 43 · Phase 2: Data · Week 7 · Level: Mid**

## Goal

By the end of today you can:

- connect Node to PostgreSQL with `pg`, run parameterized queries, handle results, types and errors, and run a transaction on one pooled connection;
- explain SQL injection precisely, show an attack, and apply the defenses (parameters for values, allowlists for identifiers);
- size and operate a connection pool, recognize pool exhaustion and connection leaks, and explain why a small pool is faster.

## Recall (10 min)

1. (Yesterday) Which two techniques make two concurrent orders for the last unit safe, and what does the loser observe?
2. (Two days ago) What does `FOR UPDATE SKIP LOCKED` give a job queue?
3. (Nine days ago, Day 34) What does a retry with the same `Idempotency-Key` and the same body return?

<details>
<summary>Answers</summary>

1. An atomic conditional update (`WHERE on_hand >= $1`) or locking the row (`FOR UPDATE`) before deciding; the loser sees zero rows updated (or waits, then finds insufficient stock) and gets `409`.
2. Several workers each claim a different queued row without waiting for each other.
3. The stored response of the first request (same status and body), marked `Idempotent-Replayed: true`, with no second effect.

</details>

## Concept (25 min)

### `pg` (node-postgres)

`pg` is the standard PostgreSQL client for Node. It speaks the PostgreSQL wire protocol over TCP, returns JavaScript objects, and has two classes you must tell apart:

- **`Client`**: one connection. A transaction lives on exactly one `Client`.
- **`Pool`**: a set of reusable connections. `pool.query(sql, params)` checks a connection out, runs one statement, and returns it. `pool.connect()` gives you a `PoolClient` that you keep for several statements (a transaction) and **must `release()`**.

Opening a connection is expensive (TCP, TLS, authentication, a server process in PostgreSQL's process-per-connection model), so a service creates **one pool at startup**, shares it everywhere, and closes it on shutdown (Day 80).

I ran the real `pg` 8.23 driver against a PostgreSQL (PGlite) instance to confirm each behavior below.

```ts
import pg from 'pg';

export const pool = new pg.Pool({
  connectionString: config.DATABASE_URL,
  max: config.DB_POOL_MAX,                 // maximum connections held by this process
  idleTimeoutMillis: 30_000,               // close connections idle this long (default 10 s)
  connectionTimeoutMillis: 5_000,          // fail instead of waiting forever for a free connection (default 0 = wait forever)
  application_name: 'stockroom-api',       // visible in pg_stat_activity
  statement_timeout: 15_000,               // server-side limit per statement
  idle_in_transaction_session_timeout: 30_000,
});

pool.on('error', (err) => logger.error({ err }, 'idle database client error'));   // without this, an error on an idle connection crashes the process
```

Two settings people forget: **`connectionTimeoutMillis`** (the default of 0 means a request waits indefinitely for a connection when the pool is exhausted) and the **`'error'` listener on the pool** (an idle connection dropped by the server or a network device emits `'error'`; an unhandled `'error'` event is an uncaught exception, Day 8).

### Parameterized queries

```ts
const { rows, rowCount } = await pool.query(
  'SELECT id, sku, on_hand FROM products WHERE sku = $1 AND price_minor <= $2',
  ['BOLT-1', 500],
);
```

`$1`, `$2` are **placeholders**; the values travel separately (the *extended query protocol*: Parse, Bind, Execute). The database parses the SQL text *before* it knows the values, so a value can never change the structure of the query. This is the whole defense against SQL injection.

### SQL injection

**SQL injection** happens when untrusted input is concatenated into SQL text, so the input is parsed as SQL. The classic:

```ts
// VULNERABLE
const email = req.query.email;                                            // attacker sends:  x' OR '1'='1
const { rows } = await pool.query(`SELECT * FROM users WHERE email = '${email}'`);
// executed SQL:   SELECT * FROM users WHERE email = 'x' OR '1'='1'      → every row
```

I ran exactly that: the string-built query with `x' OR '1'='1` returned **2 rows (all users)**, while the parameterized version of the same input returned **0 rows**, because the whole string was compared as a literal email. Variants are worse: `'; DROP TABLE products; --` (modify data), `UNION SELECT password_hash FROM users` (exfiltrate), time-based blind injection (`pg_sleep`), reading files with privileged functions. Injection has been on the OWASP Top 10 for twenty years because it is easy to write and catastrophic when exploited (Day 65 explores it further).

**Rules:**

1. **Every value from outside goes through a placeholder.** Names, ids, search text, dates, numbers: all of it. "It's an integer, so it's safe" is wrong: it is a *string* until parsed; validate *and* parameterize.
2. **Placeholders work for values only**, not for identifiers or keywords. You cannot write `ORDER BY $1`, `FROM $1`, or `ASC/DESC $1`. For those, use an **allowlist** mapping client choices to fixed SQL fragments:

```ts
const SORT_COLUMNS = { id: 'id', sku: 'sku', name: 'name', priceMinor: 'price_minor', createdAt: 'created_at' } as const;
const column = SORT_COLUMNS[sort.field];                  // undefined for anything not in the list → reject earlier with 422
const direction = sort.dir === 'desc' ? 'DESC' : 'ASC';    // a ternary, never the raw string
const sql = `SELECT * FROM products ORDER BY ${column} ${direction}, id LIMIT $1`;
```

3. **`IN (list)`**: use `= ANY($1)` with an array parameter: `WHERE id = ANY($1::int[])` with `[[1, 2, 3]]`. Building `IN ($1, $2, …)` dynamically works but must generate placeholders, not values.
4. **`LIKE`**: the pattern is a value (`$1`), but `%` and `_` inside user text are wildcards: escape them (`text.replace(/[\\%_]/g, '\\$&')`) or you let users run expensive wildcard scans.
5. **Defense in depth**: a database role with the least privilege (the API user cannot `DROP`), no superuser, `statement_timeout`, read replicas for read-only endpoints. Validation at the edge (Day 31) blocks most bad input before it reaches SQL, but it is not the defense: placeholders are.

An aside from the real codebase: the ops endpoint of this repository executes SQL *supplied by the caller* (`diagnostics.service.ts`), the one legitimate case of "SQL from outside". Because no single check is enough, it layers: an allowed-first-keyword list, a denylist of dangerous server functions, the extended protocol (Postgres itself refuses a second statement), and, decisively, a **read-only transaction with a statement timeout**, so even a successful bypass cannot write. That is defense in depth when you cannot avoid dynamic SQL.

### Results, types and errors

```ts
result.rows         // array of objects (one per row)
result.rowCount     // rows affected (UPDATE/DELETE/INSERT) or returned (SELECT)
result.fields       // column metadata
```

**Type mapping** (what I observed): `int4` → `number`; **`int8` (bigint) → `string`** (`'9007199254740993'`, because a JS number cannot hold it exactly); **`numeric` → `string`**; `timestamptz` → `Date`; `jsonb` → parsed object; `date` → a JS `Date` at **local midnight** (a classic bug source: a `date` column of `2026-12-10` becomes a `Date` whose UTC value depends on the server's time zone; select `to_char(d, 'YYYY-MM-DD')` or `d::text` when you want the date string back). The conversions live in `pg.types`; `pg.types.setTypeParser(20, BigInt)` changes bigint parsing globally, which is rarely wise: convert in the repository where you know the column's meaning, and remember the BigInt-to-JSON problem (Day 18).

Errors are `DatabaseError`s with the fields you need: for a duplicate SKU I got `code: '23505'`, `constraint: 'products_sku_key'`, `table: 'products'`, `detail: 'Key (sku)=(BOLT-1) already exists.'` (Day 38's translation table). A text value for an integer parameter (`'1; drop table products'` for `id = $1`) failed with `22P02 invalid input syntax for type integer`: the injection attempt is just an invalid number.

### Transactions

All statements of a transaction go through **one** `PoolClient` (verified: after a failed second update the transaction rolled back, and both products kept their original stock):

```ts
export async function withTransaction<T>(pool: pg.Pool, fn: (client: pg.PoolClient) => Promise<T>, retries = 3): Promise<T> {
  for (let attempt = 0; ; attempt++) {
    const client = await pool.connect();
    try {
      await client.query('BEGIN');
      const result = await fn(client);
      await client.query('COMMIT');
      return result;
    } catch (err) {
      await client.query('ROLLBACK').catch(() => undefined);
      const code = (err as { code?: string }).code;
      if ((code === '40001' || code === '40P01') && attempt < retries) continue;      // retry the whole transaction
      throw err;
    } finally {
      client.release();                                       // ALWAYS, on every path
    }
  }
}
```

A missing `release()` on one error path leaks a connection each time; after `max` leaks the whole service stops answering: **pool exhaustion**.

### Pool sizing and behavior

How many connections? More is *not* better:

- PostgreSQL has a hard limit, `max_connections` (default 100), and each connection is a server process with its own memory (several MB). Hundreds of connections burn memory and make context switching and lock contention worse.
- A database can only do as much parallel work as it has CPU cores and disk. Past that point extra connections only **queue inside the database** instead of in your pool. The well-known guidance (from the HikariCP pool documentation) is that a pool of roughly `(core_count × 2) + effective_spindle_count` connections often outperforms a pool of hundreds: *"a small pool, with queued requests, beats a large pool"*.
- For **N instances of your service**, the total is `N × max`. 10 instances × `max: 20` = 200 connections, already over the default limit of 100. Plan the sum, leave room for migrations, admin sessions and workers, and consider a **connection pooler** such as PgBouncer when instances multiply (Day 100).
- Node's single thread means one process rarely benefits from more than 10 to 20 connections: JavaScript spends most of its time waiting for the database, but only has to *issue* queries.

When the pool is exhausted, new `pool.query` calls **wait in the pool's queue** (`pool.waitingCount`) up to `connectionTimeoutMillis`, then fail with `timeout exceeded when trying to connect`. Symptoms in production: requests that all slow down together, `waitingCount > 0`, database CPU low (so not the database's fault): either a **leak** (clients never released), **slow queries** holding connections, or **too many concurrent requests for the pool size**. Metrics to export (Day 81): `pool.totalCount`, `idleCount`, `waitingCount`, and the wait time for a connection.

### Other things worth knowing

- **Prepared statements**: `pool.query({ name: 'find-product', text: 'SELECT … $1', values: [id] })` makes the driver parse once per connection and reuse the plan: a small speed-up for hot queries, incompatible with some PgBouncer modes (Day 100).
- **`rowMode: 'array'`** returns rows as arrays (smaller, faster for big results).
- **TLS**: production databases require `ssl: { ca }` (or `sslmode` in the URL); never `rejectUnauthorized: false` in production.
- **Timeouts at three levels**: pool (`connectionTimeoutMillis`), server (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`) and client (`query_timeout`). Set them all.
- **Streaming large results** uses a cursor (`pg-cursor`, `pg-query-stream`, Day 55) instead of loading everything.
- **Graceful shutdown**: `await pool.end()` waits for checked-out clients to be released.

## Code

`src/db/pool.ts`:

```ts
import pg from 'pg';

export interface DbConfig { DATABASE_URL: string; DB_POOL_MAX: number; DB_CONNECT_TIMEOUT_MS: number; DB_STATEMENT_TIMEOUT_MS: number }

export function createPool(config: DbConfig, onError: (err: Error) => void): pg.Pool {
  const pool = new pg.Pool({
    connectionString: config.DATABASE_URL,
    max: config.DB_POOL_MAX,
    connectionTimeoutMillis: config.DB_CONNECT_TIMEOUT_MS,
    idleTimeoutMillis: 30_000,
    statement_timeout: config.DB_STATEMENT_TIMEOUT_MS,
    idle_in_transaction_session_timeout: 30_000,
    application_name: 'stockroom-api',
  });
  pool.on('error', onError);
  return pool;
}
```

`src/modules/products/products.repository.pg.ts`, the Postgres implementation of the Day 32 interface:

```ts
import type pg from 'pg';

import { translateDbError } from '../../lib/db-errors.js';
import type { NewProduct, Product, ProductRepository } from './products.repository.js';

const COLUMNS = 'id, sku, name, price_minor AS "priceMinor", on_hand AS "onHand", version, created_at AS "createdAt", updated_at AS "updatedAt"';

const toProduct = (row: Record<string, unknown>): Product => ({
  ...(row as unknown as Product),
  createdAt: (row.createdAt as Date).toISOString(),
  updatedAt: (row.updatedAt as Date).toISOString(),
});

export class PgProductRepository implements ProductRepository {
  constructor(private readonly db: pg.Pool | pg.PoolClient) {}

  async findById(id: number): Promise<Product | undefined> {
    const { rows } = await this.db.query(`SELECT ${COLUMNS} FROM products WHERE id = $1`, [id]);
    return rows[0] ? toProduct(rows[0]) : undefined;
  }

  async findBySku(sku: string): Promise<Product | undefined> {
    const { rows } = await this.db.query(`SELECT ${COLUMNS} FROM products WHERE sku = $1`, [sku]);
    return rows[0] ? toProduct(rows[0]) : undefined;
  }

  async insert(input: NewProduct): Promise<Product> {
    try {
      const { rows } = await this.db.query(
        `INSERT INTO products (sku, name, price_minor) VALUES ($1, $2, $3) RETURNING ${COLUMNS}`,
        [input.sku, input.name, input.priceMinor],
      );
      return toProduct(rows[0]);
    } catch (err) {
      translateDbError(err);                                 // 23505 products_sku_key → ConflictError('DUPLICATE_SKU')
    }
  }

  async delete(id: number): Promise<boolean> {
    try {
      const { rowCount } = await this.db.query('DELETE FROM products WHERE id = $1', [id]);
      return (rowCount ?? 0) > 0;
    } catch (err) {
      translateDbError(err);                                 // 23503: still referenced → 409
    }
  }

  // ... list(), update(): see the Build section
}
```

The SQL aliases (`price_minor AS "priceMinor"`) are the mapping layer between the database's `snake_case` and the API's `camelCase`: the **repository owns that translation**, so nothing above it knows column names.

Dynamic `list` with an allowlist and keyset pagination (the Day 30 algorithm, now in SQL):

```ts
const SORT = { id: 'id', sku: 'sku', name: 'name', priceMinor: 'price_minor', createdAt: 'created_at' } as const;

async list(opts: { sort: { field: keyof typeof SORT; dir: 'asc' | 'desc' }; limit: number; after?: { v: string | number; id: number }; q?: string }): Promise<Product[]> {
  const col = SORT[opts.sort.field];
  const dir = opts.sort.dir === 'desc' ? 'DESC' : 'ASC';
  const cmp = opts.sort.dir === 'desc' ? '<' : '>';
  const params: unknown[] = [];
  const where: string[] = [];
  const add = (value: unknown): string => { params.push(value); return `$${params.length}`; };

  if (opts.q) {
    const p = add(`%${escapeLike(opts.q)}%`);                 // one value, referenced twice
    where.push(`(sku ILIKE ${p} OR name ILIKE ${p})`);
  }
  if (opts.after) where.push(`(${col}, id) ${cmp} (${add(opts.after.v)}, ${add(opts.after.id)})`);

  const sql = `SELECT ${COLUMNS} FROM products ${where.length ? `WHERE ${where.join(' AND ')}` : ''}
               ORDER BY ${col} ${dir}, id ${dir} LIMIT ${add(opts.limit + 1)}`;
  const { rows } = await this.db.query(sql, params);
  return rows.map(toProduct);
}
```

The identifiers (`col`, `dir`, `cmp`) come from the allowlist and ternaries, never from the request; every value goes through `add()`, which appends to `params` and returns the next placeholder.

## Build (20 min)

**Goal:** back Stockroom's products with PostgreSQL through `pg`, demonstrate an injection failing, and watch a pool run out of connections.

**Steps**

1. `npm install pg` and `npm install --save-dev @types/pg`. Add `DATABASE_URL`, `DB_POOL_MAX` (default 10), `DB_CONNECT_TIMEOUT_MS` (5000) and `DB_STATEMENT_TIMEOUT_MS` (15000) to the config schema and `.env.example`. Add `REPOSITORY` (`memory` | `pg`, default `memory`) and build the container accordingly.
2. Add `src/db/pool.ts` and `src/db/with-transaction.ts` (above). The pool's `'error'` listener logs through pino. Close the pool on shutdown.
3. Implement `PgProductRepository` completely (`findById`, `findBySku`, `list` with filters, allowlisted sort and keyset cursor, `insert`, `update` with the version check from Day 41, `delete`), using `translateDbError` for violations. Note how the `q` filter adds its value once and references the same placeholder twice (`ILIKE $n` in two places is valid).
4. Run the Lab 3 checker against `REPOSITORY=pg`: it must still pass 10/10. Fix whatever differs (typically date handling, bigint, ordering).
5. **Injection**: create `experiments/injection/unsafe.ts` containing a deliberately vulnerable `findProductUnsafe(sku)` (string concatenation) and the safe version. Write `scripts/injection-demo.mjs` that, against a seeded DB, sends `x' OR '1'='1`, `'; DROP TABLE products; --` and `' UNION SELECT email, password_hash, ... FROM users --` to both and prints rows returned. Show the safe path returns nothing and that the table still exists. Then call the real API with `?q=' OR '1'='1`, `?sort=name;drop table products` (expect 422 from the allowlist) and `GET /v1/products/1%20OR%201=1` (422 from the id schema).
6. **Pool experiments** in `scripts/pool-demo.mjs` with a pool of `max: 2`: (a) run 6 concurrent `select pg_sleep(1)` queries and print each one's start-to-finish time (about 1 s, 1 s, 2 s, 2 s, 3 s, 3 s: they queue); (b) set `connectionTimeoutMillis: 500` and show `timeout exceeded when trying to connect`; (c) write a function that forgets `client.release()` on an error path, call it `max` times, and show the next query hangs until the timeout; print `pool.totalCount/idleCount/waitingCount` at each step.
7. Add a minimal `GET /health/ready` that runs `SELECT 1` through the pool and returns 503 if it fails (Day 80 completes health checks).

**Acceptance criteria**

```bash
REPOSITORY=pg npm run dev &
node scripts/lab3-check.mjs                                                         # 10/10 against Postgres
curl -s "localhost:3000/v1/products?q=%27%20OR%20%271%27%3D%271" | jq '.items | length'      # 0 (the quote is just text)
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/v1/products?sort=name;drop%20table%20products"   # 422
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/v1/products/1%20OR%201=1"                        # 422
docker compose exec postgres psql -U stockroom -d stockroom -c "\dt" | grep -c products                    # 1: the table is still there
node scripts/injection-demo.mjs
# unsafe: x' OR '1'='1       -> every row;   safe: -> 0 rows   (and the same for the UNION attempt)
node scripts/pool-demo.mjs
# concurrent pg_sleep(1) x6 on max=2 : ~1.0s ~1.0s ~2.0s ~2.0s ~3.0s ~3.0s
# timeout run                         : Error: timeout exceeded when trying to connect
# leak run                            : totalCount=2 idleCount=0 waitingCount=1 ... then the timeout error
curl -s localhost:3000/health/ready                                                                       # {"status":"ok"}
```

<details>
<summary>Solution</summary>

The `escapeLike` helper used by the `q` filter:

```ts
function escapeLike(text: string): string {
  return text.replace(/[\\%_]/g, '\\$&');   // escape the LIKE wildcards in user text
}
```

`update` with the version check (Day 41):

```ts
async update(id: number, patch: Partial<NewProduct>, expectedVersion?: number): Promise<Product | undefined> {
  const sets: string[] = [];
  const params: unknown[] = [];
  const add = (v: unknown): string => { params.push(v); return `$${params.length}`; };
  if (patch.sku !== undefined) sets.push(`sku = ${add(patch.sku)}`);
  if (patch.name !== undefined) sets.push(`name = ${add(patch.name)}`);
  if (patch.priceMinor !== undefined) sets.push(`price_minor = ${add(patch.priceMinor)}`);
  sets.push('version = version + 1');                       // updated_at is set by the trigger from Day 38
  const idP = add(id);
  const versionClause = expectedVersion === undefined ? '' : ` AND version = ${add(expectedVersion)}`;
  try {
    const { rows } = await this.db.query(`UPDATE products SET ${sets.join(', ')} WHERE id = ${idP}${versionClause} RETURNING ${COLUMNS}`, params);
    if (rows[0]) return toProduct(rows[0]);
  } catch (err) { translateDbError(err); }
  const exists = await this.findById(id);
  if (!exists) return undefined;
  throw new AppError(412, 'PRECONDITION_FAILED', 'The product was modified by someone else', { details: { currentVersion: exists.version } });
}
```

The column names in `SET` come from fixed strings in code, the values from `add()`: the pattern "build the structure from constants, pass the data as parameters".

`scripts/pool-demo.mjs`:

```js
import pg from 'pg';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL, max: 2 });
const stats = () => `total=${pool.totalCount} idle=${pool.idleCount} waiting=${pool.waitingCount}`;

const started = Date.now();
await Promise.all(Array.from({ length: 6 }, async (_, i) => {
  await pool.query('select pg_sleep(1)');
  console.log(`query ${i + 1} finished at ${((Date.now() - started) / 1000).toFixed(1)}s   ${stats()}`);
}));
await pool.end();

// timeout
const small = new pg.Pool({ connectionString: process.env.DATABASE_URL, max: 1, connectionTimeoutMillis: 500 });
const hold = small.query('select pg_sleep(2)');
await small.query('select 1').catch((e) => console.log('second query:', e.message));
await hold; await small.end();

// leak
const leaky = new pg.Pool({ connectionString: process.env.DATABASE_URL, max: 2, connectionTimeoutMillis: 1000 });
async function leak() { const c = await leaky.connect(); await c.query('select 1'); /* forgot c.release() */ }
await leak(); await leak();
console.log('after two leaks:', `total=${leaky.totalCount} idle=${leaky.idleCount} waiting=${leaky.waitingCount}`);
await leaky.query('select 1').catch((e) => console.log('third query:', e.message));
process.exit(0);
```

Why 6 queries on 2 connections finish at 1, 1, 2, 2, 3, 3 seconds: two run at once, the other four wait in the pool's queue for a connection. With `max: 6` they would all finish at 1 second, but PostgreSQL can only do so much concurrently, and in production the other requests would contend for the same CPU. The queue is the system telling you the true capacity.

</details>

## Pitfalls

- **String-built SQL.** One concatenated value is an injection. Parameterize every value.
- **Parameters for identifiers.** They do not work; use an allowlist, never the raw input.
- **`pool.query` inside a transaction.** Different connections: no transaction. Use one `PoolClient`.
- **Forgetting `client.release()`** on an error path: leaks until the pool is exhausted. Always `finally`.
- **No `'error'` listener on the pool**: an idle-connection error crashes the process.
- **Default `connectionTimeoutMillis: 0`**: requests wait forever for a connection and the service looks hung.
- **A pool per request** or per module. Create one pool per process.
- **Oversized pools**: `instances × max` exceeds `max_connections`, or hundreds of connections degrade the database.
- **Treating `numeric` and `bigint` as numbers.** They arrive as strings; convert deliberately.
- **`date` columns parsed into local-midnight `Date`s.** Time-zone-dependent off-by-one-day bugs.
- **Catching a database error and returning `err.message`** to the client (leaks schema and values).
- **Swallowing the result of an `UPDATE`**: check `rowCount`.
- **Long-held clients** (a connection checked out across an HTTP call or a `setTimeout`).
- **Disabling TLS verification** to "make the connection work".

## Interview corner

**1. [J] What is SQL injection and how do you prevent it?**
Untrusted input becomes part of the SQL text and changes the query's meaning, for example `' OR '1'='1` returning every row or `; DROP TABLE` destroying data. Prevent it with parameterized queries (placeholders; values sent separately from the SQL), allowlists for anything that cannot be a parameter (column names, sort direction), input validation, and least-privilege database accounts.
*Follow-up: can an ORM be injected?* Yes, through its raw-query escape hatches built from strings (`$queryRawUnsafe`, `sequelize.query` with interpolation); the safe forms (tagged templates, bound parameters) are equivalent to placeholders.

**2. [J] Why use a connection pool?**
Opening a database connection is slow and expensive for the database (TCP, TLS, authentication and a server process). A pool keeps a fixed number of connections open and lends them to requests, bounding concurrency against the database and amortizing the setup cost.
*Follow-up: what happens when the pool is exhausted?* Requests queue until a connection is free or `connectionTimeoutMillis` expires; without a timeout they wait indefinitely.

**3. [M] How do you run a transaction with `pg`?**
Check out one client with `pool.connect()`, run `BEGIN`, the statements, then `COMMIT` or `ROLLBACK` on that same client, and always `release()` it in a `finally`. `pool.query` for each statement would use different connections and would not form a transaction.
*Follow-up: how do you handle deadlocks and serialization failures?* Retry the whole transaction on `40P01` and `40001` with a bounded number of attempts and backoff.

**4. [M] How would you size a pool for 8 service instances against a database with 4 vCPUs?**
Start from the database: with `max_connections` 100 and a few reserved for migrations, admin and workers, perhaps 80 are available, so at most 10 per instance. And since 4 cores can only run a handful of queries truly in parallel, a pool of 5 to 10 per instance (40 to 80 total) is already generous. I'd load-test, watch pool wait time, database CPU and lock waits, and add PgBouncer if the instance count grows rather than increasing `max`.
*Follow-up: what are the signs of a pool that is too small or too large?* Too small: high pool wait time with idle database CPU. Too large: database CPU saturated, many active queries, rising latency for everyone, memory pressure and connection-limit errors.

**5. [M] A service freezes under load, all requests time out, but database CPU is idle. What do you suspect?**
Pool exhaustion: connections leaked (a path that does not release), held across slow calls, or held by stuck transactions. Check `pool.waitingCount`, `pg_stat_activity` for `idle in transaction` sessions with old `xact_start`, and the code for missing `finally` releases; fix with release discipline, timeouts (`idle_in_transaction_session_timeout`, `connectionTimeoutMillis`) and metrics.
*Follow-up: how would you prevent it from recurring?* Wrap checkout in a helper that always releases, forbid raw `pool.connect()` outside it, export pool metrics, and alert on waiting clients.

**6. [M] How do `bigint` and `numeric` come back from `pg`, and what do you do about it?**
As strings, because JavaScript numbers cannot represent them exactly. I convert in the repository where the meaning is known (`BigInt(value)`, `Number` when safe, or keep decimal strings) and I serialize them as strings in JSON (Day 18). A global type parser that changes the parse of `int8` affects every query and surprises other code.
*Follow-up: what about `timestamptz` and `date`?* `timestamptz` becomes a `Date` (an instant); `date` becomes a local-midnight `Date`, so I select it as text when the calendar date matters.

**7. [S] Design the database access layer for 20 service instances and a shared PostgreSQL primary with two read replicas.**
A pooler (PgBouncer in transaction mode) in front of the primary and each replica so the service uses small app-side pools and the database sees a controlled connection count; separate pools or clients for primary and replicas with the repository choosing by operation (reads that tolerate lag go to replicas, anything read-after-write stays on the primary or uses a freshness token); timeouts at every level; metrics on pool wait, query latency, replica lag; retries only for idempotent reads and for transactions that failed with retryable codes; prepared-statement settings compatible with the pooler; credentials per service with least privilege; and failover tests.
*Follow-up: what do you give up with PgBouncer transaction pooling?* Session state across statements: session-level advisory locks, `SET` without `LOCAL`, `LISTEN/NOTIFY`, and protocol-level prepared statements unless supported by the pooler version.

**8. [S] You must allow users to sort a report by any of 30 columns and filter on arbitrary fields. How do you do it safely and efficiently?**
Never pass names through: a server-side registry maps public field names to SQL expressions and types, with operators per type (equality, range, contains), and the query builder produces placeholders for values. Validate the request against that registry, reject unknown fields, cap the number of filters and the result size, require an indexed sort for large tables (or restrict sorts to indexed columns), add `statement_timeout`, and test generated queries with `EXPLAIN` for the most common combinations. For truly free-form analytics, route to a replica or a warehouse.
*Follow-up: why not allow any column "since it is validated against the table's columns"?* Even valid columns can be expensive (unindexed sorts on a huge table) or sensitive (password hashes); allowlisting is a product decision as much as a security one.

## In a real codebase

This repository uses Prisma rather than `pg` directly (Day 44), but the same two defenses show up, and so do the pool concerns. For **parameters**, raw queries are written with the tagged template `Prisma.sql` and `Prisma.join`, which bind values as parameters exactly like `$1` placeholders: `analytics-holders.ts` has `WHERE "tseCode" IN (${Prisma.join(batch)}) AND "date" >= ${from}`, where `batch` and `from` become bound values, never SQL text (the same idea as `= ANY($1)` above, with the placeholders generated for you). The unsafe variants (`$queryRawUnsafe`, `$executeRawUnsafe`) appear in only one file, [src/modules/diagnostics/diagnostics.service.ts](../../../../src/modules/diagnostics/diagnostics.service.ts), which is the *intentional* arbitrary-SQL ops endpoint, guarded by its own `X-Diagnostics-Key`, by a first-keyword allowlist, a denylist of dangerous functions, the extended protocol that refuses a second statement, and a `READ ONLY` transaction with a statement timeout: the layered defense described above, used where parameters cannot help because the SQL itself is the input. For the **pool**, `PrismaClient` owns a connection pool whose size defaults from the machine's CPU count and can be set in the `DATABASE_URL` (`connection_limit`, `pool_timeout`); CLAUDE.md §6's "keep the event loop free" rules for large reads exist partly because Prisma parses a result set in one synchronous step, a Node-side cost no pool setting fixes. The service also uses a single shared client created in `src/lib/prisma.ts` (`export const prisma = new PrismaClient()`), the "one pool per process" rule.

## Further reading

- node-postgres documentation (pooling, queries, transactions): https://node-postgres.com/
- OWASP, SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- HikariCP wiki, "About Pool Sizing": https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
