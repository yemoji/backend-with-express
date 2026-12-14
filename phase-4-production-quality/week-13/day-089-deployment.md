# Day 89: Deployment: environments, migrations and rolling deploys

**Day 89 · Phase 4: Production quality · Week 13 · Level: Mid → Senior**

## Goal

By the end of today you can:

- explain **build once, deploy many**: one immutable image promoted through environments, with configuration injected from outside;
- run database migrations as part of a deploy without breaking the version still running (expand/contract), and name the DDL that locks or fails;
- compare deploy strategies (recreate, rolling, blue-green, canary) with numbers: what each does to requests in flight;
- write a deploy script that migrates first, waits for health, smoke-tests and rolls back, and read someone else's pipeline critically.

## Recall (10 min)

1. (Day 88) Why is the migration a separate one-shot stage, and what does `service_completed_successfully` guarantee?
2. (Day 80) What does readiness do that liveness does not, during a deploy?
3. (Day 45) What does `prisma migrate deploy` do that `migrate dev` and `db push` do not?

<details>
<summary>Answers</summary>

1. One migration per deploy instead of one per replica, and no server starts against an unmigrated schema; the dependent services wait until the job exited with code 0.
2. Readiness tells the load balancer when an instance can take traffic (not before warm-up, not while draining), so a deploy can add and remove instances without sending requests to the wrong ones.
3. It applies the committed migration files in order and never generates or resets anything: it is the command for production.

</details>

## Concept (25 min)

> Run today on Node 22.20 (Windows): a **rolling-deploy simulation with real HTTP servers** (a round-robin balancer and four load generators, four strategies, request time 40 ms and 300 ms), expand/contract and awkward DDL on PGlite (an embedded PostgreSQL; a single connection, so **lock waits and concurrent sessions were not exercised**), a configuration drift checker run on sample files, `bash -n` on the deploy script, and `docker compose config` on the compose files (it validates without a daemon). **Not run:** any real deployment, Kubernetes, a real reverse proxy, a real `docker compose up --wait` (no Docker daemon), and Prisma's own migration runner.

### One image, many environments

The unit you deploy is an **image built once** from a commit and tagged immutably (the commit's short SHA). The same bytes run in staging and production; only **configuration** differs, and it arrives from outside (environment variables, mounted secret files, a platform secret store). Why this matters:

- what you tested is what you ship (a rebuild for production can pull different dependency versions or a different base layer);
- rollback means "run the previous tag", with no build;
- a secret never touches the build.

`latest` is a moving label, not a version: deploy by tag (or digest) and record which tag runs where. Avoid environment names inside the code path (`if (env === 'staging')`): express differences as **configuration values** (URLs, limits, flags). `NODE_ENV` stays at three values (`development`, `test`, `production`; the schema in the sample below rejects `staging`, with all violations reported at once), and "staging" is a production-mode deployment with other values.

### Keeping the example file honest

`.env.example` is the documentation of what the service needs, and it drifts: a variable added to the schema but not to the example, a removed one left behind, a real-looking secret pasted into it. A 40-line check (below) compares the schema's keys to the example's keys. On my sample it reported:

```text
missingFromExample: LB_IDLE_TIMEOUT_MS, OTEL_ENABLED
unknownInExample:   OLD_FLAG, SMTP_PASSWORD
secretLooksReal:    SMTP_PASSWORD         (a value that is neither empty nor an obvious placeholder)
```

Run it in CI. A schema of types alone cannot say "production must not point at localhost" or "the signing key must not be a placeholder": add **environment rules** on top (`productionProblems` below: placeholder secret and localhost database were each caught, a good configuration passed). Production validation failing at start-up is the point: the process refuses to run misconfigured, and the deploy's health wait fails (Day 80), so the rollback happens before users see it.

### Migrations during a deploy

During a rolling deploy there is a window in which **both versions of the code run against one database**. A migration therefore has to work for the old code *and* the new code, which splits risky changes into steps (expand/contract, Day 45). I ran both versions' queries against the schema after each step, with a column renamed from `name` to `title`:

```text
one migration that renames the column, deployed before the new code:
  after RENAME (old code still running)     v1 read FAILS (column "name" does not exist)   v1 write FAILS   v2 ok

expand / contract:
  1 expand: add nullable `title`             v1 ok   v2 read ok   v2 write FAILS (null value in column "name")
  2 dual write (trigger) + `name` nullable   v1 ok   v2 ok                      <- both versions work from here
  3 backfill `title` from `name` (0 rows left without a title)   v1 ok   v2 ok
  4 contract: drop `name` (after v1 is retired)   v1 FAILS (by design)   v2 ok
```

Step 1 alone is not enough: the new code's write failed because the old column was still `NOT NULL`; step 2 fixes it. The **order of deploys** is: migrate step 1–2, deploy new code, backfill, and only when no old code runs, migrate step 4. A rename, a type change, dropping a column or adding `NOT NULL` is never one step on a live system.

DDL that hurts (measured on PGlite):

```text
ADD COLUMN b int NOT NULL (no default), 1000 rows   ERROR: column "b" of relation "t" contains null values
ADD COLUMN c int NOT NULL DEFAULT 0                 ok
CREATE INDEX CONCURRENTLY inside a transaction      ERROR: CREATE INDEX CONCURRENTLY cannot run inside a transaction block
CREATE INDEX CONCURRENTLY on its own                ok
ADD CONSTRAINT ... CHECK ... NOT VALID, then VALIDATE CONSTRAINT   ok
```

What the single-connection setup cannot show, and you must know: an `ALTER TABLE` needs a lock that **waits behind any open transaction** that touched the table, and while it waits it **blocks every later query** on the table, so a harmless migration can stall production. Mitigation: `SET lock_timeout = '2s'` in the migration (it fails fast instead of queueing everyone), retry later, and keep migrations short; `CREATE INDEX CONCURRENTLY` avoids the long write lock but cannot run in a transaction (so the migration tool must run it outside one: check how yours wraps files); `NOT VALID` constraints validate later without a long lock. Large backfills run as batched jobs (Day 129), never inside the migration transaction.

> Verify: whether Prisma wraps each migration file in a transaction on PostgreSQL (this decides how you write `CREATE INDEX CONCURRENTLY`), how it takes the migration lock when two runners start, and the lock behaviour of each `ALTER TABLE` form on your PostgreSQL version.

**Migrate before the new code, and make it backward compatible, always.** Rolling back code is easy (run the previous tag); rolling back a schema is usually not (data written in the new shape). So the schema must stay compatible with the previous version for at least one release.

### Deploy strategies, measured

I ran three server instances of "v1" behind a round-robin balancer, sent continuous requests from four loops, and deployed "v2" four ways (new instances need 600 ms before they can serve; each request takes 40 ms, then 300 ms):

```text
                                                        deploy      requests ok   failed   v1 / v2 served
A recreate all (stop old, then start new)               1,188 ms        68          176    40 / 28      (176 had no backend at all)
B rolling, balancer sends to any open port               1,356 ms       112           64    50 / 62      (requests hit instances still warming up)
C rolling, wait for readiness, kill the old (no drain)   1,875 ms       160            0    100 / 60     with 40 ms requests
                                                                          28            4    17 / 11      with 300 ms requests (in-flight requests cut)
D rolling, wait for readiness, drain the old             2,374 ms       192            0    111 / 81     with 40 ms requests
                                                                          40            0    23 / 17      with 300 ms requests
```

- **A (recreate)** is what `docker compose up -d` does to a **single** container whose image changed: it stops the old one and starts the new one, so for the start-up time there is *no backend*. The service is down for the deploy's duration (here 176 failed requests, 72% of the attempts in the window).
- **B**: starting new instances before the old ones go is not enough if the balancer routes to any open port: the new instance listens before it is ready and answers `503` (64 failures). **Readiness is what makes rolling safe.**
- **C versus D**: with short requests the kill happened to hit nothing in flight (0 failures); with 300 ms requests, 4 were cut. **Draining** (flip readiness, stop sending, wait for in-flight, close) is the difference between "usually fine" and "never". D takes longer (2.4 s versus 1.9 s): safety costs deploy time.

The orchestrator settings that express this: **`maxSurge`** (how many extra instances may start before old ones stop) and **`maxUnavailable`** (how many may be missing); with `maxUnavailable: 0` and `maxSurge: 1` each step starts a new instance, waits for readiness, then removes an old one (scenario D). Capacity during the deploy is `replicas + maxSurge`, so a database pool must tolerate the extra instance's connections (Day 43).

| Strategy | What it is | Cost / risk |
| --- | --- | --- |
| Recreate | stop all, start all | downtime; simplest; fine for a batch worker |
| Rolling | replace instances gradually, readiness-gated | two versions live at once (schema and API compatibility); slow rollback |
| Blue-green | run the full new environment beside the old, switch the balancer, keep old for rollback | double capacity; fast switch and rollback; the database is still shared |
| Canary | send a small share of traffic to the new version, watch metrics, widen | needs good metrics (Day 81) and routing; catches problems with little exposure |

### Version skew beyond the database

During a rolling deploy clients can talk to v1 and v2 alternately: **API responses and cached values must be compatible both ways** (an added field is safe, a renamed one is not), queue messages written by v2 must be readable by v1 workers still running, and **cache entries** written in a new shape must not break the old reader (version the key, Day 51). The same expand/contract thinking applies to every shared thing: schema, queue payloads, cache keys, API.

### A deploy is a procedure, not a command

The script below does what the table of failures above demands: pull by tag, run the **migration first** as a one-shot (a failure stops the deploy before any server changes), start the new containers and **wait for health** (`up --wait` blocks until the services with a healthcheck are healthy or the timeout expires), run a smoke test through the public route, record the deployed tag, and on any failure print the logs and **roll back to the previous tag** (the schema stays: it was backward compatible). The flags exist in the installed Compose (`up --wait`, `--wait-timeout`, `--no-build`, `run --rm`); I checked them with `--help` and parsed the script with `bash -n`, but **did not run a deployment**.

Also record **what is running**: put the image tag in an environment variable (`APP_VERSION`, Day 82's `service.version`), return it from a non-public status endpoint or in a log line at boot, and in your metrics as a label on a gauge (`app_info{version="abc1234"} 1`). "Which version is running where" must never be a guess.

## Code (20 min)

### Image by tag, production overrides

```yaml
# compose.prod.yaml: used as `docker compose -f compose.yaml -f compose.prod.yaml ...`; images come from the registry by immutable tag
services:
  postgres:
    ports: !reset []                                 # the database is not published on the host in production
  migrate:
    image: ${REGISTRY:?set REGISTRY}/stockroom-migrate:${IMAGE_TAG:?set IMAGE_TAG}
    build: !reset null
  api:
    image: ${REGISTRY:?set REGISTRY}/stockroom:${IMAGE_TAG:?set IMAGE_TAG}
    build: !reset null
    ports: !override ["127.0.0.1:3000:3000"]         # only a reverse proxy on the host may reach it
  worker:
    image: ${REGISTRY:?set REGISTRY}/stockroom:${IMAGE_TAG:?set IMAGE_TAG}
    build: !reset null
```

`docker compose -f compose.yaml -f compose.prod.yaml config` with `POSTGRES_PASSWORD`, `REGISTRY` and `IMAGE_TAG` set rendered `registry.example.test/stockroom:abc1234` for the API and worker, `stockroom-migrate:abc1234` for the migration, the API port bound to `127.0.0.1:3000`, no `build` section and no published database port; without `REGISTRY` it stopped with `required variable REGISTRY is missing a value`. (`!reset` and `!override` are Compose merge tags; check that your Compose version supports them.)

### The deploy script

```bash
#!/usr/bin/env bash
# ops/deploy.sh <image-tag>: deploy one immutable tag, migrate first, wait for health, roll back on failure.
set -euo pipefail

TAG="${1:?usage: ops/deploy.sh <image-tag>}"
STATE_FILE="${STATE_FILE:-.deployed-tag}"
BASE_URL="${BASE_URL:-http://localhost:3000}"
PREVIOUS="$(cat "$STATE_FILE" 2>/dev/null || true)"

log() { printf '%s %s\n' "$(date -u +%FT%TZ)" "$*"; }

smoke() {
  # readiness, then one real read through the public route; fail loudly with the response
  curl -fsS --max-time 5 "$BASE_URL/health/ready" >/dev/null
  curl -fsS --max-time 5 "$BASE_URL/v1/products?limit=1" -H "Authorization: Bearer ${SMOKE_TOKEN:?SMOKE_TOKEN is required}" >/dev/null
}

rollback() {
  if [ -z "$PREVIOUS" ]; then log "no previous tag recorded: nothing to roll back to"; return 1; fi
  log "rolling back to $PREVIOUS (schema is NOT rolled back: migrations must be backward compatible)"
  IMAGE_TAG="$PREVIOUS" docker compose up -d --no-build --wait --wait-timeout 120
}

export IMAGE_TAG="$TAG"
log "deploying $TAG (previous: ${PREVIOUS:-none})"
docker compose pull api worker migrate

log "running migrations (one-shot)"
docker compose run --rm migrate           # a failing migration stops the deploy before any server changes

log "starting new containers and waiting for health"
if docker compose up -d --no-build --wait --wait-timeout 120 && smoke; then
  echo "$TAG" > "$STATE_FILE"
  log "deploy of $TAG succeeded"
else
  log "deploy of $TAG FAILED"
  docker compose ps || true
  docker compose logs --tail 50 api worker || true
  rollback
  exit 1
fi
```

### Configuration drift and production rules

```ts
// scripts/check-config.ts: .env.example and the config schema must describe the same variables
import { z } from 'zod';

export const schema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.coerce.number().int().min(1).max(65535).default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  LB_IDLE_TIMEOUT_MS: z.coerce.number().int().default(60_000),
  OTEL_ENABLED: z.enum(['true', 'false']).default('false'),
});

export function parseEnvExample(text: string): Map<string, string> {
  const out = new Map<string, string>();
  for (const raw of text.split(/\r?\n/)) {
    const line = raw.trim();
    if (!line || line.startsWith('#')) continue;
    const m = /^([A-Z][A-Z0-9_]*)=(.*)$/.exec(line);
    if (m) out.set(m[1]!, m[2]!);
  }
  return out;
}

export interface DriftReport { missingFromExample: string[]; unknownInExample: string[]; secretLooksReal: string[] }

export function checkDrift(example: Map<string, string>, shape: Record<string, z.ZodTypeAny>): DriftReport {
  const keys = Object.keys(shape);
  return {
    missingFromExample: keys.filter((k) => !example.has(k)),
    unknownInExample: [...example.keys()].filter((k) => !keys.includes(k)),
    // a "secret" in the example file that is neither empty nor an obvious placeholder is probably a real one
    secretLooksReal: [...example].filter(([k, v]) => /SECRET|PASSWORD|TOKEN|KEY/.test(k) && v !== '' && !/^(change-me|replace-me|<.*>|x+)$/i.test(v)).map(([k]) => k),
  };
}

/** Production rules that a schema of types alone cannot express. */
export function productionProblems(env: z.output<typeof schema>): string[] {
  const p: string[] = [];
  if (env.NODE_ENV === 'production') {
    if (/localhost|127\.0\.0\.1/.test(env.DATABASE_URL)) p.push('DATABASE_URL points at localhost in production');
    if (/^(.)\1+$/.test(env.JWT_SECRET) || /change-?me/i.test(env.JWT_SECRET)) p.push('JWT_SECRET is a placeholder');
  }
  return p;
}
```

### The rolling-deploy simulation

```js
// Rolling deploy simulation with real HTTP servers: a round-robin load balancer in front of N instances, a client sending ~100 req/s.
import http from 'node:http';
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const STARTUP_MS = 600;     // time a new instance needs before it can serve (migrations, warm-up)
const REQ_MS = Number(process.env.REQ_MS ?? 40);          // time one request takes
const INSTANCES = 3;

function startInstance(version, { slowStart = STARTUP_MS } = {}) {
  const inst = { version, ready: false, shuttingDown: false, inflight: 0, server: null, port: 0, url: '' };
  inst.server = http.createServer(async (req, res) => {
    if (req.url === '/health/ready') { res.statusCode = inst.ready && !inst.shuttingDown ? 200 : 503; return res.end(); }
    if (!inst.ready) { res.statusCode = 503; return res.end('warming up'); }       // listening but not ready: the classic bad window
    inst.inflight++; await sleep(REQ_MS); inst.inflight--;
    if (inst.shuttingDown) res.setHeader('Connection', 'close');
    res.end(version);
  });
  return new Promise((resolve) => inst.server.listen(0, () => { inst.port = inst.server.address().port; inst.listeningAt = Date.now(); setTimeout(() => { inst.ready = true; }, slowStart); resolve(inst); }));
}
async function stopInstance(inst, { graceful }) {
  if (graceful) { inst.shuttingDown = true; await sleep(150); inst.server.close(); const t = setInterval(() => inst.server.closeIdleConnections(), 50); while (inst.inflight > 0) await sleep(20); clearInterval(t); }
  else { inst.server.closeAllConnections(); inst.server.close(); }       // SIGKILL-like: in-flight requests are cut
  inst.gone = true;
}

async function scenario(name, strategy) {
  const pool = []; for (let i = 0; i < INSTANCES; i++) pool.push(await startInstance('v1', { slowStart: 0 })); await sleep(50);
  let rr = 0; const lbMode = strategy.lb;                              // 'ports' = route to any open port, 'ready' = only to instances whose readiness passed
  const pick = () => { const candidates = pool.filter((i) => !i.gone && (lbMode === 'ports' ? true : i.ready && !i.shuttingDown)); return candidates.length ? candidates[rr++ % candidates.length] : null; };
  const stats = { ok: 0, err: 0, v1: 0, v2: 0, noBackend: 0 }; let running = true;
  const client = (async () => { while (running) { const inst = pick(); if (!inst) { stats.noBackend++; stats.err++; } else { await fetch(`http://127.0.0.1:${inst.port}/`).then(async (r) => { if (r.ok) { stats.ok++; stats[await r.text()]++; } else stats.err++; }).catch(() => stats.err++); } await sleep(10); } });
  const loaders = Array.from({ length: 4 }, client); await sleep(300);
  const t0 = Date.now();
  await strategy.run({ pool, startInstance, stopInstance });
  const took = Date.now() - t0; await sleep(300); running = false; await Promise.all(loaders);
  for (const i of pool) if (!i.gone) { i.server.closeAllConnections(); i.server.close(); }
  console.log(`${name.padEnd(52)} deploy ${String(took).padStart(4)} ms | requests ok=${String(stats.ok).padStart(4)} failed=${String(stats.err).padStart(3)} (no backend: ${stats.noBackend}) | served v1=${stats.v1} v2=${stats.v2}`);
}

await scenario('A recreate all (stop old, then start new)', { lb: 'ready', async run({ pool, startInstance, stopInstance }) { for (const i of pool.slice()) await stopInstance(i, { graceful: true }); for (let k = 0; k < INSTANCES; k++) pool.push(await startInstance('v2')); await sleep(STARTUP_MS + 100); } });
await scenario('B rolling, LB routes to open ports (no readiness)', { lb: 'ports', async run({ pool, startInstance, stopInstance }) { for (const old of pool.slice(0, INSTANCES)) { const n = await startInstance('v2'); pool.push(n); await stopInstance(old, { graceful: true }); } await sleep(STARTUP_MS + 100); } });
await scenario('C rolling, wait for readiness, kill old (no drain)', { lb: 'ready', async run({ pool, startInstance, stopInstance }) { for (const old of pool.slice(0, INSTANCES)) { const n = await startInstance('v2'); pool.push(n); while (!n.ready) await sleep(20); await stopInstance(old, { graceful: false }); } } });
await scenario('D rolling, wait for readiness, drain old', { lb: 'ready', async run({ pool, startInstance, stopInstance }) { for (const old of pool.slice(0, INSTANCES)) { const n = await startInstance('v2'); pool.push(n); while (!n.ready) await sleep(20); await stopInstance(old, { graceful: true }); } } });
```

### The expand/contract experiment

```js
import { PGlite } from '@electric-sql/pglite';
const db = new PGlite(); console.log('server:', (await db.query('show server_version')).rows[0].server_version);
await db.exec(`CREATE TABLE products (id serial PRIMARY KEY, name text NOT NULL, price_minor int NOT NULL); INSERT INTO products (name, price_minor) SELECT 'p' || g, g FROM generate_series(1, 1000) g;`);
// the two versions of the application code, as the queries they run
const v1 = { read: `SELECT name FROM products WHERE id = 1`, write: `INSERT INTO products (name, price_minor) VALUES ('x', 1)` };
const v2 = { read: `SELECT title FROM products WHERE id = 1`, write: `INSERT INTO products (title, price_minor) VALUES ('y', 1)` };
const works = async (q) => { try { await db.query(q); return 'ok'; } catch (e) { return 'FAILS (' + e.message.slice(0, 40) + ')'; } };
const row = async (step) => console.log(`${step.padEnd(46)} v1 read ${(await works(v1.read)).padEnd(44)} v1 write ${(await works(v1.write)).padEnd(44)} v2 read ${(await works(v2.read)).padEnd(40)} v2 write ${await works(v2.write)}`.replace(/\s{2,}/g, '  '));
console.log('\n--- breaking: rename the column in one migration, then deploy code');
await db.exec(`ALTER TABLE products RENAME COLUMN name TO title`); await row('after RENAME (old code still running)');
await db.exec(`ALTER TABLE products RENAME COLUMN title TO name`);
console.log('\n--- expand / contract');
await db.exec(`ALTER TABLE products ADD COLUMN title text`); await row('1 expand: add nullable column');
await db.exec(`CREATE FUNCTION sync_title() RETURNS trigger AS $$ BEGIN NEW.title := COALESCE(NEW.title, NEW.name); NEW.name := COALESCE(NEW.name, NEW.title); RETURN NEW; END $$ LANGUAGE plpgsql; CREATE TRIGGER t BEFORE INSERT OR UPDATE ON products FOR EACH ROW EXECUTE FUNCTION sync_title();`);
await db.exec(`ALTER TABLE products ALTER COLUMN name DROP NOT NULL`); await row('2 dual write (trigger) + name nullable');
await db.exec(`UPDATE products SET title = name WHERE title IS NULL`); const nulls = (await db.query(`SELECT count(*)::int n FROM products WHERE title IS NULL`)).rows[0].n; console.log('3 backfill done; rows still without title:', nulls);
await row('3 after backfill (v1 and v2 both running)');
await db.exec(`ALTER TABLE products ALTER COLUMN title SET NOT NULL`);
await db.exec(`DROP TRIGGER t ON products; ALTER TABLE products DROP COLUMN name`); await row('4 contract: drop old column (v1 retired)');
console.log('\n--- DDL that hurts');
const db2 = new PGlite(); await db2.exec(`CREATE TABLE t (id serial PRIMARY KEY, a int); INSERT INTO t (a) SELECT g FROM generate_series(1, 1000) g;`);
const tryq = async (label, sql) => { try { await db2.exec(sql); console.log(label.padEnd(50), 'ok'); } catch (e) { console.log(label.padEnd(50), 'ERROR:', e.message.slice(0, 80)); } };
await tryq('ADD COLUMN ... NOT NULL (no default), 1000 rows', `ALTER TABLE t ADD COLUMN b int NOT NULL`);
await tryq('ADD COLUMN ... NOT NULL DEFAULT 0', `ALTER TABLE t ADD COLUMN c int NOT NULL DEFAULT 0`);
await tryq('CREATE INDEX CONCURRENTLY inside a transaction', `BEGIN; CREATE INDEX CONCURRENTLY ix ON t (a); COMMIT;`);
await db2.exec('ROLLBACK').catch(() => {});
await tryq('CREATE INDEX CONCURRENTLY on its own', `CREATE INDEX CONCURRENTLY ix2 ON t (a)`);
await tryq('SET lock_timeout / statement_timeout', `SET lock_timeout = '2s'; SET statement_timeout = '60s';`);
await tryq('ADD CONSTRAINT ... NOT VALID then VALIDATE', `ALTER TABLE t ADD CONSTRAINT a_pos CHECK (a > 0) NOT VALID; ALTER TABLE t VALIDATE CONSTRAINT a_pos;`);
```

## Build (20 min)

**Goal:** a reproducible deploy of Stockroom by immutable tag, with migrations first, health-gated start, smoke test and rollback.

**Steps**

1. Add `compose.prod.yaml`, `ops/deploy.sh` and the CI step that builds and pushes `stockroom:<short-sha>` and `stockroom-migrate:<short-sha>` (the same commit, two targets). Never push `latest` as the deployed reference.
2. Add `scripts/check-config.ts` (the drift check plus `productionProblems`) to CI and as a unit test; extend `productionProblems` with two rules of your own (for example "`LB_IDLE_TIMEOUT_MS` must be set explicitly in production", "`OTEL_SAMPLE_RATIO` must be ≤ 0.5").
3. Show the config validation failing the deploy: start the production container with a placeholder `JWT_SECRET`; confirm the process exits non-zero at start-up and that `up --wait` times out and triggers the rollback path.
4. Write a **two-step migration** on Stockroom by hand: rename `products.name` to `title` with expand/contract. Write the four migrations, the code for both versions, and a test that runs both versions' queries after each step (as `experiments/expand-contract.mjs` above does) against your real PostgreSQL.
5. Write a migration that adds an index with `CREATE INDEX CONCURRENTLY` and find out how your migration tool handles the transaction rule (the `Verify` item); record the answer.
6. Add `SET lock_timeout = '3s'` (or the tool's equivalent) to your migration process, then provoke the failure with two `psql` sessions: one holds a transaction that read `products`, the other runs `ALTER TABLE products ADD COLUMN x int`; observe the wait, then the timeout. Record both timings.
7. Run `experiments/rolling-deploy.mjs`. Change `STARTUP_MS` to 3,000 and `REQ_MS` to 1,000; explain every change in the table. Then decide your own `maxSurge`/`maxUnavailable` (or the compose equivalent) and justify it with the pool arithmetic: (replicas + surge) × pool size ≤ the database's connection limit minus headroom.
8. Expose the running version: `APP_VERSION` from the image tag into config, a log line at boot, a `service.version` resource attribute (Day 82) and an `app_info` gauge (Day 81). Verify with one command that tells you which tag runs.
9. Deploy twice with `ops/deploy.sh` (needs Docker): a good tag, then a broken one (a startup crash); verify the rollback restores the first and the script exits non-zero. Record `docker compose ps` after each.
10. Write `docs/deploy.md`: the pipeline stages, the tag policy, the order (migrate, start, wait, smoke, record), the rollback procedure and its limits (schema), the strategy choice and why, and who approves a production deploy.

**Acceptance criteria**

```bash
node --experimental-strip-types scripts/check-config.ts      # exits 0; non-zero when .env.example and the schema disagree
docker compose -f compose.yaml -f compose.prod.yaml config -q    # exits 0 with REGISTRY, IMAGE_TAG, POSTGRES_PASSWORD set; fails with "required variable" otherwise
bash -n ops/deploy.sh                                       # no syntax errors
./ops/deploy.sh abc1234 && cat .deployed-tag                # abc1234, all services healthy
./ops/deploy.sh broken0 ; echo "exit=$?"                    # exit=1, and the previous tag is running again
npm test                                                    # both-versions migration test and config tests pass
```

<details>
<summary>Solution notes</summary>

- **Why migrate before starting new code, but contract after.** New code needs the new columns to exist; old code needs the old ones to keep existing. Expand first (compatible with both), deploy, then contract once nothing old runs. Contract is a **later release**, not the same deploy.
- **Backfills.** Do them in batches from a job (Day 129), idempotent, with throttling and progress; run `UPDATE … WHERE title IS NULL LIMIT n`-style loops, not one statement over 100 million rows.
- **`NOT NULL` safely.** Add the column nullable, backfill, then `ADD CONSTRAINT … CHECK (col IS NOT NULL) NOT VALID`, `VALIDATE CONSTRAINT`, and only then `SET NOT NULL` (recent PostgreSQL versions use a validated check constraint to skip the table scan; verify on yours).
- **Single host, one container.** Without an orchestrator, `docker compose up -d` recreates containers, which is scenario A. Options: run two API replicas behind a local reverse proxy and update one at a time, or blue-green with two compose projects and a proxy switch, or accept a short, announced gap for a low-traffic internal service. Choose and document it.
- **Health waits.** `--wait` needs a `healthcheck` on the services it waits for (Day 88); without one it waits only for "running".
- **Smoke test content.** Hit readiness, one authenticated read, and one cheap write in a test tenant if you can; keep it under 10 seconds. A smoke test that only checks `200` on `/health/live` proves the process started and nothing else.
- **Secrets on the server.** The `.env` or secret files must be created by a controlled step, with restricted permissions, never printed in the pipeline log, and never in the repository. Rotate when someone who had access leaves.
- **Database backups.** Before a risky migration, confirm that a recent restorable backup exists (restored at least once in a drill). A migration you cannot undo needs a backup you can restore.
- **Approvals and windows.** Production deploys for risky changes need a reviewer and a quiet window; routine ones should be boring and frequent: small deploys are easier to roll back.
- **Feature flags.** Ship code dark and enable it later; deploying and releasing become separate decisions (Day 129).

</details>

## Pitfalls

- **Rebuilding per environment**, so production runs a different artifact from the one tested; deploying `latest`.
- **A migration that breaks the running version** (rename, drop, `NOT NULL` in one step), discovered only during the rollout.
- **Running migrations from every replica at start-up**, racing; or a deploy that starts servers before the migration finished.
- **No `lock_timeout`**: a migration queues behind a long transaction and blocks all traffic on the table.
- **`CREATE INDEX` without `CONCURRENTLY` on a big table**, or `CONCURRENTLY` inside a transaction.
- **A balancer that routes to instances that are listening but not ready**; no readiness, no drain.
- **Recreate-style deploys of a user-facing service** (a single container replaced in place).
- **No smoke test and no rollback path**; a rollback that assumes the schema goes back.
- **Environment-specific code branches** (`if (staging)`) instead of configuration; `NODE_ENV=staging`.
- **Configuration drift**: `.env.example` out of date, secrets that look real in examples, production values with placeholders.
- **An unrecorded "what is running"**: nobody can say which tag is in production.
- **Capacity forgotten during a rollout**: surge instances exhaust the database connection limit.

## Interview corner

**1. [J] What does "build once, deploy many" mean?**
One immutable image, built from a commit, is promoted through environments; only configuration differs and it is injected at run time. You test exactly what you ship, rollback is "run the previous tag", and secrets are not in the build.
*Follow-up: why not deploy `latest`?* It moves, so you cannot say what runs or roll back to it reliably.

**2. [M] How do you change a database column's name without downtime?**
Expand/contract: add the new column (nullable), write to both (trigger or code), backfill, deploy code that reads the new one, and only in a later release drop the old column. Every step works with both the old and new code, because both run during a rolling deploy.
*Follow-up: why not rename in one migration?* The running old version fails immediately.

**3. [M] Why do migrations run before the new code, and who runs them?**
New code may need new columns; old code is still running, so the migration must be backward compatible. A single one-shot job runs them once per deploy so replicas do not race, and a failure stops the deploy before any server changes.
*Follow-up: how do you roll back a deploy that included a migration?* Run the previous code; the schema stays, which is why it had to be compatible.

**4. [M] A migration took a table lock and the site stalled. Why can a short `ALTER TABLE` do that?**
It waits for a lock behind any open transaction using the table, and while it waits it blocks every later query behind it. Use `lock_timeout` to fail fast and retry, keep transactions short, use `CONCURRENTLY` for indexes and `NOT VALID` plus `VALIDATE` for constraints.
*Follow-up: why can't `CREATE INDEX CONCURRENTLY` run in a transaction?* It needs several transactions of its own; PostgreSQL refuses it inside a transaction block.

**5. [M] Compare recreate, rolling, blue-green and canary deploys.**
Recreate: simple, downtime. Rolling: gradual, readiness-gated, two versions at once. Blue-green: full parallel environment, instant switch and rollback, double capacity. Canary: a small slice of traffic first, needs metrics. All share the database, so schema compatibility applies to all.
*Follow-up: what makes a rolling deploy safe at the instance level?* Readiness gating on the way in and a drain (readiness off, wait for in-flight requests, close) on the way out.

**6. [M] What do `maxSurge` and `maxUnavailable` control?**
How many extra instances may exist during the rollout and how many may be missing. `maxUnavailable: 0` with `maxSurge: 1` keeps full capacity: start a new instance, wait for readiness, then stop an old one. The extra instance needs database connections.
*Follow-up: what breaks if the pool limit is tight?* The surge instance cannot connect, fails readiness, and the rollout stalls.

**7. [S] Review this pipeline: build, push `latest`, copy compose and a `.env` to a server over SSH, `docker compose pull && up -d`.**
Gaps: no tests or checks before deploy, a moving tag with no rollback target, the secret file copied around from the pipeline, no migration gate or ordering, `up -d` recreates containers (downtime) with no health wait, no smoke test, no record of what runs, and a single host. Fixes: test stage, SHA tags, a one-shot migration step, `up --wait` with health checks, a smoke test and automatic rollback, secrets from a store, a version endpoint, and a plan for zero-downtime (two replicas behind a proxy).
*Follow-up: what would you change first?* The one that reduces blast radius cheapest: tag by SHA and add the health wait with rollback.

## In a real codebase

The repository's pipeline, [azure-pipelines.yml](../../../../azure-pipelines.yml), is a compact real example to apply question 7 to. It has two stages. **Build** computes a short commit SHA, builds the Docker image and pushes it with **two tags, `latest` and the short SHA**. **Deploy** (an environment named `Production`, run on every push to `main`) downloads an SSH key and a `.env` as secure files, creates the remote directory, copies `docker-compose.yaml` and the `.env` to the server with `scp`, logs in to the registry with credentials passed through environment variables and `--password-stdin`, then runs `docker compose pull && docker compose up -d` over SSH. Against today's lesson: the SHA tag exists, which is good, but the compose file refers to the `latest` tag ([docker-compose.yaml](../../../../docker-compose.yaml)), so what runs is "whatever `latest` was at pull time" and a rollback means re-tagging or editing the file; there is no test or lint stage in the pipeline (the repository has no tests, per `CLAUDE.md` §10); there is no health wait or smoke test after `up -d`, which also **recreates** the changed containers in place (scenario A of the simulation: a gap while the new container starts, plus the migration the entrypoint runs first); and the `.env` is copied to the server on every deploy from a secure file, which is a reasonable use of the platform's secret store but means the server's configuration is replaced by the pipeline's copy each time.

The one **strong** point is the migration discipline described in `CLAUDE.md` §6: the production schema changes only through `prisma migrate deploy` in the entrypoint, every schema change ships with a committed migration in the same commit, a DB-free drift check (`.claude/hooks/check-prisma-migrations.mjs`) runs in a hook before commits, and `db push` is forbidden for anything bound for production, born of a documented incident (`AkhzaYtmQuote`). That is "migrations are code reviewed and deployed in order" already in place; what the lesson adds is the **backward-compatibility rule** (a migration must work with the previous release) and the lock discipline (`lock_timeout`), which are not described in the notes. I did not run or modify the pipeline; the points above are from reading it, and a change to it would be the team's decision.

## Further reading

- Kubernetes documentation, "Deployments" (rolling update, `maxSurge`, `maxUnavailable`) and "Deployment strategies": https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-update-deployment
- PostgreSQL documentation, "Explicit locking" and `ALTER TABLE` (lock levels), `CREATE INDEX CONCURRENTLY`: https://www.postgresql.org/docs/current/explicit-locking.html
- Prisma documentation, "Deploying database changes with Prisma Migrate" (`migrate deploy`, production workflow): https://www.prisma.io/docs/orm/prisma-migrate/workflows/deploying-database-changes
- Docker documentation, `docker compose up --wait` and merge/override files: https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/
- The Twelve-Factor App, "Config", "Build, release, run", "Dev/prod parity": https://12factor.net/
- Martin Fowler, "BlueGreenDeployment" and "CanaryRelease": https://martinfowler.com/bliki/BlueGreenDeployment.html

Next: [Day 90: Node in containers: PID 1, signals, memory](day-090-node-in-containers.md)
