# Day 91: Review and Lab 11 (Week 13), Phase 4 close

**Day 91 · Phase 4: Production quality · Week 13 · Level: Mid**

Today you consolidate Days 85–90 and close **Phase 4**. Lab 11 leaves Stockroom with a queue and a worker (retries, backoff, dead-letter queue, a scheduled snapshot), a streaming CSV import behind `multer`, a multi-stage non-root image, and a compose file that starts the whole system in the right order. The checker below audits the **repository and the compose model** (no daemon needed) and, with `--live`, the running stack. The day ends with the **mid-level mock interview** for Phase 4: testing, observability, jobs and containers.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–45 | Lab 11: run the checker, fix what fails, do the live checks |
| 45–75 | The mock interview (Phase 4), out loud, with a timer |
| 75–85 | Score yourself, write down the three weakest answers |
| 85–90 | Self-assessment |

## Goal

By the end of today you can:

- show a Stockroom that runs from `docker compose up`: migrated once, healthy, jobs processed by a separate worker, imports streamed, containers non-root and stopped cleanly;
- explain what each reliability mechanism guarantees and what it cannot (at-least-once, idempotency, backoff, dead letters, health-gated start-up, backward-compatible migrations);
- answer a 30-minute mid-level interview on Phase 4 (Weeks 11–13) at or above the pass mark.

## Explain these out loud (60–90 seconds each)

1. Why work leaves the request, and what a queue does and does not guarantee (Day 85).
2. A job that sends an email must survive retries: how you make it effectively once (Day 85).
3. Why a nightly job must not run from `setInterval`, and how you make it idempotent per date (Day 86).
4. Importing a million-row CSV: parsing, validation, batching, reporting, backpressure (Day 87).
5. How a multi-stage image is ordered for the cache, why it runs as non-root, and what `.dockerignore` protects (Day 88).
6. A deploy in order: image by tag, migration, health-gated start, smoke test, rollback; and an expand/contract change (Day 89).
7. What happens to a Node process in a container when it gets `SIGTERM`, and when it runs out of memory (Day 90).

## Quiz (15 questions)

**1. [J]** What does at-least-once delivery mean for a job handler?

<details><summary>Answer</summary>

A job can run more than once (a retry, a crash after the effect, stalled-job recovery), so the handler must be idempotent: a provider idempotency key, a unique constraint, or an "already done" marker.

</details>

**2. [J]** In BullMQ, does `attempts: 5` mean five retries?

<details><summary>Answer</summary>

No: it is the total number of tries (one try plus up to four retries).

</details>

**3. [M]** Why add jitter to a backoff?

<details><summary>Answer</summary>

So that many failing jobs do not retry in lockstep against a recovering dependency. BullMQ's own function showed an exponential base-1-second policy with `jitter: 0.5` giving third retries between 2,000 and 3,999 ms instead of exactly 4,000.

</details>

**4. [M]** Which errors should skip the remaining attempts, and how?

<details><summary>Answer</summary>

Permanent ones (the order does not exist, invalid input, a `4xx` other than `429`): throw `UnrecoverableError`, so the job fails at once and goes to the dead-letter path. Transient errors (timeouts, `5xx`, connection resets) are retried.

</details>

**5. [M]** What is a stalled job and how can your code cause one?

<details><summary>Answer</summary>

An active job whose lock was not renewed. Blocking the event loop longer than the lock duration (CPU-heavy work) or a dead process stops the renewal; another worker then takes the job, so it runs again.

</details>

**6. [M]** The order is committed but no confirmation job exists. Why, and what is the durable fix?

<details><summary>Answer</summary>

The enqueue after the commit failed or the process died between them (the dual-write problem). The fix is a transactional outbox: write the job to a table in the same transaction and relay it to the queue; until then, a reconciliation query finds orders without confirmations.

</details>

**7. [M]** Why is a "claim the date, then do the work" scheduled job fragile?

<details><summary>Answer</summary>

A crash between the claim and the work leaves a claim with no work and every retry sees "already claimed". Make the work itself idempotent (`INSERT … ON CONFLICT DO NOTHING` keyed by the business date) and use a claim only with a lease for expensive, non-idempotent work.

</details>

**8. [M]** What does `0 0 1 * 1` mean in cron, and what does a daylight-saving change do to `30 2 * * *` in a local zone?

<details><summary>Answer</summary>

The 1st of the month **or** every Monday (the two day fields combine with OR). A local time that does not exist (spring forward) is shifted or skipped and one that repeats (fall back) may run once or twice depending on the scheduler; in the parser I used it ran once, shifted. Schedule in UTC unless the business requires local time, and test the changeover dates.

</details>

**9. [M]** Why is `multer.memoryStorage()` dangerous for a 100 MB CSV?

<details><summary>Answer</summary>

It keeps the whole upload in memory (I measured +763 MB for a 100 MB upload against +15 MB with a streaming engine), and memory then scales with the client's upload and with concurrency. Stream to a parser or to disk and set `limits.fileSize`.

</details>

**10. [M]** How do you import a large CSV safely and idempotently?

<details><summary>Answer</summary>

Streaming parser, per-row validation, batched transactions with upserts, backpressure, a bounded error report, a status that tells the truth (`200`, `207` with rejected rows, `422` for an unusable file), a dry-run option, and a size limit mapped to `413`.

</details>

**11. [M]** Order a `Dockerfile` for the build cache and say why `COPY . .` first is wrong.

<details><summary>Answer</summary>

Lock file and manifest, then install dependencies, then config, then source: one changed layer invalidates every later layer, so the install must not depend on the source files that change on every commit. A broad `COPY . .` also puts `.env` and junk into a layer.

</details>

**12. [M]** Why is the migration a one-shot service, and how does compose order it?

<details><summary>Answer</summary>

One run per deploy instead of one per replica, no race, a failure stops the rollout before any server changes, and the runtime image needs no schema rights. `depends_on` with `service_healthy` for the database and `service_completed_successfully` for the migration orders start-up by health, not by container start.

</details>

**13. [M]** Walk through expand/contract for renaming a column.

<details><summary>Answer</summary>

Add the new nullable column and make the old one nullable; write both (trigger or code); deploy code that uses the new column; backfill in batches; later, when no old code runs, drop the old column. Each step works with both versions that coexist during a rolling deploy.

</details>

**14. [S]** A container takes 10 seconds to stop and exits with 137. Diagnose.

<details><summary>Answer</summary>

`SIGTERM` never reached a handler: Node is PID 1 without an init and without a `SIGTERM` handler (the kernel ignores unhandled signals for PID 1), or the command is in shell form, runs through `npm`, or an entrypoint script lacks `exec`. After the grace period the platform sends `SIGKILL` (137). Fix with `init: true`, exec form, `exec "$@"` and a handler that drains; verify with a `docker stop` check for exit code 0.

</details>

**15. [S]** A service in a 512 MB container restarts every few hours, with nothing in the logs. What do you check?

<details><summary>Answer</summary>

Exit code 137 and `OOMKilled` (the kernel killed it, so Node logged nothing); RSS over time split into heap, external and the rest; unbounded caches, buffered uploads or exports, native memory; whether V8's heap limit is above the container limit. Set `--max-old-space-size` below the container limit (about 384 MB here) so a leak ends with a diagnosable V8 error and optionally a snapshot; bound the cache or stream; alert on RSS ÷ limit.

</details>

## Lab 11: the proof

Reference: [lab/checkpoints.md, W13](../../lab/checkpoints.md#w13--day-91-lab-11-jobs-and-compose).

**State.**

- `src/queues.ts`, `src/confirm.ts`, `src/worker.ts`, the producer and the scheduler (Days 85–86): `order-confirmation` with attempts, jittered backoff, `UnrecoverableError`, a dead-letter queue, deterministic job ids; a nightly snapshot registered with a job scheduler and idempotent per business date.
- `POST /v1/products/import` (Day 87): `multer` with limits, a streaming CSV parser, batched upserts, a bounded report, statuses `200`/`207`/`422`/`413`; a storage interface with signed URLs.
- `Dockerfile` (multi-stage, non-root, healthcheck), `.dockerignore`, `compose.yaml` with `postgres`, `redis`, one-shot `migrate`, `api`, `worker` (Days 88–90), and `compose.prod.yaml` plus `ops/deploy.sh` (Day 89).
- Tests for the processor, the dead-letter decision, the parser (every chunk split), the importer and the storage adapter.

**`scripts/lab11-check.mjs`**

```js
#!/usr/bin/env node
// scripts/lab11-check.mjs: Lab 11 checker (queues, uploads, container, compose).
//
//   node scripts/lab11-check.mjs [--dir .] [--url http://localhost:3000] [--token <manager bearer token>] [--live]
//
// Static checks (always): Dockerfile, .dockerignore, compose file (through `docker compose config`, which needs no daemon),
// worker and queue code, tests present.
// Live checks (only with --live and a running Docker engine): bring the stack up, check health, a job, the import endpoint,
// the non-root user and `docker compose stop`. They are skipped, and reported as skipped, when Docker is not available.
// Exit code 0 only when nothing failed.
import { execFileSync, spawnSync } from 'node:child_process';
import fs from 'node:fs';
import path from 'node:path';
import { setTimeout as sleep } from 'node:timers/promises';

const argv = process.argv.slice(2);
const opt = (name, fallback) => { const i = argv.indexOf(`--${name}`); return i >= 0 && argv[i + 1] && !argv[i + 1].startsWith('--') ? argv[i + 1] : fallback; };
const DIR = path.resolve(opt('dir', '.'));
const URL_BASE = opt('url', 'http://localhost:3000').replace(/\/$/, '');
const TOKEN = opt('token', process.env.MANAGER_TOKEN);
const LIVE = argv.includes('--live');

let passed = 0, failed = 0, skipped = 0;
const ok = (n) => { passed++; console.log(`  PASS  ${n}`); };
const bad = (n, why) => { failed++; console.log(`  FAIL  ${n}\n        ${why}`); };
const skip = (n, why) => { skipped++; console.log(`  SKIP  ${n}: ${why}`); };
const check = (n, cond, why) => (cond ? ok(n) : bad(n, why));
const section = (t) => console.log(`\n${t}`);
const read = (...p) => { try { return fs.readFileSync(path.join(DIR, ...p), 'utf8'); } catch { return undefined; } };
const walk = (dir, out = []) => { for (const e of fs.readdirSync(dir, { withFileTypes: true })) { if (['node_modules', '.git', 'dist', 'coverage'].includes(e.name)) continue; const p = path.join(dir, e.name); e.isDirectory() ? walk(p, out) : out.push(p); } return out; };
const sh = (cmd, args, o = {}) => spawnSync(cmd, args, { cwd: DIR, encoding: 'utf8', timeout: o.timeout ?? 120_000, env: process.env });

// 1. Dockerfile ------------------------------------------------------------------------------------------------
section('1. Dockerfile');
const dockerfile = read('Dockerfile');
if (!dockerfile) bad('Dockerfile exists', `no Dockerfile in ${DIR}`);
else {
  const lines = dockerfile.split('\n').map((l) => l.trim()).filter((l) => l && !l.startsWith('#'));
  const froms = lines.filter((l) => /^FROM\s/i.test(l));
  check('multi-stage build (at least 3 FROM lines)', froms.length >= 3, `${froms.length} FROM line(s): use deps/build/runtime stages`);
  check('base images are pinned (no :latest, no untagged)', froms.every((l) => { const img = l.split(/\s+/)[1] ?? ''; return img.startsWith('$') || /^\w+$/.test(img) || (/:[^:]+$/.test(img) && !/:latest$/.test(img)) || /\bAS\b/i.test(l) && /^[a-z-]+$/i.test(img); }), `unpinned base image in: ${froms.join(' | ')}`);
  const users = lines.filter((l) => /^USER\s/i.test(l)).map((l) => l.split(/\s+/)[1]);
  check('the final image runs as a non-root user', users.length > 0 && !['root', '0'].includes(users.at(-1)), `last USER is ${users.at(-1) ?? '(none: root)'}`);
  check('no `COPY . .` (copy only what is needed)', !lines.some((l) => /^COPY\s+(--\S+\s+)*\.\s+\.?\/?\S*\s*$/i.test(l) && !/--from=/.test(l)), 'a broad COPY puts the whole context in a layer');
  check('dependencies are installed with npm ci', lines.some((l) => /npm ci/.test(l)) && !lines.some((l) => /npm install(\s|$)/.test(l)), 'use `npm ci` (lock-file exact)');
  const cmd = lines.filter((l) => /^(CMD|ENTRYPOINT)\s/i.test(l));
  check('CMD/ENTRYPOINT use the exec (JSON array) form', cmd.length > 0 && cmd.every((l) => /^(CMD|ENTRYPOINT)\s+\[/i.test(l)), `shell form found: ${cmd.filter((l) => !/\[/.test(l)).join(' | ')}`);
  check('no secrets in ARG/ENV lines', !lines.some((l) => /^(ARG|ENV)\s+\S*(SECRET|PASSWORD|TOKEN|KEY)\S*=\S+/i.test(l)), 'a secret-looking ARG/ENV with a value is stored in the image metadata');
  check('has a HEALTHCHECK (or compose provides one)', lines.some((l) => /^HEALTHCHECK\s/i.test(l)) || /healthcheck:/.test(read('compose.yaml') ?? read('docker-compose.yaml') ?? ''), 'no HEALTHCHECK anywhere');
  check('a separate migration stage or service exists', /AS\s+migrate/i.test(dockerfile) || /migrate:/.test(read('compose.yaml') ?? ''), 'migrations should be a one-shot step, not part of the API start-up');
}
const di = read('.dockerignore');
check('.dockerignore excludes .env, node_modules and .git', !!di && ['.env', 'node_modules', '.git'].every((x) => di.split('\n').some((l) => l.trim() === x || l.trim() === `${x}/`)), 'add .env, node_modules and .git to .dockerignore');

// 2. Compose ------------------------------------------------------------------------------------------------------
section('2. Compose file');
const composeFile = ['compose.yaml', 'compose.yml', 'docker-compose.yaml', 'docker-compose.yml'].find((f) => fs.existsSync(path.join(DIR, f)));
let compose;
if (!composeFile) bad('compose file exists', 'no compose.yaml');
else {
  const env = { ...process.env, POSTGRES_PASSWORD: process.env.POSTGRES_PASSWORD ?? 'checker-only-not-a-secret', REGISTRY: process.env.REGISTRY ?? 'registry.invalid', IMAGE_TAG: process.env.IMAGE_TAG ?? 'check' };
  const r = spawnSync('docker', ['compose', '-f', composeFile, 'config', '--format', 'json'], { cwd: DIR, encoding: 'utf8', env, timeout: 60_000 });
  if (r.error || r.status !== 0) bad('`docker compose config` accepts the file', (r.stderr || String(r.error)).split('\n').filter((l) => !/level=warning/.test(l)).slice(0, 2).join(' '));
  else {
    ok('`docker compose config` accepts the file');
    compose = JSON.parse(r.stdout);
    const s = compose.services ?? {};
    check('services postgres, redis, api, worker and migrate exist', ['postgres', 'redis', 'api', 'worker', 'migrate'].every((n) => n in s), `have: ${Object.keys(s).join(', ')}`);
    const dep = (svc, on) => s[svc]?.depends_on?.[on]?.condition;
    check('api and worker wait for the migration to complete successfully', dep('api', 'migrate') === 'service_completed_successfully' && dep('worker', 'migrate') === 'service_completed_successfully', 'depends_on migrate with condition service_completed_successfully, on both');
    check('migrate runs once (restart: no)', s.migrate?.restart === 'no' || s.migrate?.restart === undefined, `restart is ${s.migrate?.restart}`);
    check('postgres and redis have healthchecks', !!s.postgres?.healthcheck && !!s.redis?.healthcheck, 'add healthcheck to both');
    check('migrate waits for a healthy postgres', dep('migrate', 'postgres') === 'service_healthy', 'depends_on postgres with condition service_healthy');
    check('api and worker use init: true and a grace period', s.api?.init === true && s.worker?.init === true && !!s.api?.stop_grace_period && !!s.worker?.stop_grace_period, 'set init: true and stop_grace_period on both');
    const literal = Object.entries(s).flatMap(([n, v]) => Object.entries(v.environment ?? {}).filter(([k, val]) => /PASSWORD|SECRET|TOKEN/.test(k) && val && val !== 'checker-only-not-a-secret' && !/checker-only/.test(String(val))).map(([k]) => `${n}.${k}`));
    check('no password-like variable is a literal in the compose file', literal.length === 0, `literal values for: ${literal.join(', ')} (use ${'${VAR:?message}'})`);
    check('the same image serves api and worker (different command)', !!s.worker?.command || !!s.worker?.entrypoint, 'worker needs its own command, e.g. ["node","dist/worker.js"]');
  }
}

// 3. Queue and worker code ------------------------------------------------------------------------------------------------
section('3. Queue and worker code');
const files = fs.existsSync(path.join(DIR, 'src')) ? walk(path.join(DIR, 'src')) : [];
const text = (f) => fs.readFileSync(f, 'utf8');
const all = files.filter((f) => /\.(ts|js|mjs)$/.test(f));
const grep = (re) => all.filter((f) => re.test(text(f)));
check('src/worker.ts exists and uses bullmq', fs.existsSync(path.join(DIR, 'src', 'worker.ts')) && /bullmq/.test(read('src', 'worker.ts') ?? ''), 'the worker must be its own entrypoint using BullMQ');
check('jobs have attempts and a backoff with jitter', grep(/attempts\s*:/).length > 0 && grep(/backoff\s*:[^}]*jitter/s).length > 0, 'set attempts and backoff: { type, delay, jitter } on the queue defaults');
check('permanent errors use UnrecoverableError', grep(/UnrecoverableError/).length > 0, 'throw UnrecoverableError for errors a retry cannot fix');
check('there is a dead-letter path', grep(/dlq|dead[-_ ]?letter/i).length > 0, 'copy final failures to a dead-letter queue');
check('worker connection uses maxRetriesPerRequest: null', grep(/maxRetriesPerRequest\s*:[^,\n}]*\bnull\b/).length > 0, 'a blocking worker connection needs maxRetriesPerRequest: null');
check('the worker has an error listener and a close() in shutdown', grep(/\.on\(\s*['"]error['"]/).length > 0 && grep(/worker\.close\(|\.close\(\)/).length > 0, 'add worker.on("error") and close the worker in the shutdown routine');
check('the job ids are deterministic (jobId)', grep(/jobId\s*:/).length > 0, 'pass a deterministic jobId so a double enqueue is a no-op');
check('a scheduled job is registered (upsertJobScheduler)', grep(/upsertJobScheduler|every\s*:|pattern\s*:/).length > 0, 'register the nightly snapshot with a job scheduler');

// 4. Import and storage code ------------------------------------------------------------------------------------------------
section('4. Import and uploads');
check('import route uses multer with limits', grep(/multer/).length > 0 && grep(/limits\s*:/).length > 0 && grep(/fileSize/).length > 0, 'multer with limits.fileSize');
check('multer errors are mapped (not a default 500)', grep(/MulterError|LIMIT_FILE_SIZE/).length > 0, 'map LIMIT_FILE_SIZE to 413 in the error handler');
check('no whole-file buffering (no memoryStorage)', grep(/memoryStorage/).length === 0, 'memoryStorage holds the whole upload in memory');
check('CSV parsing is streaming (no split on newline of the whole file)', !grep(/\.split\(\s*['"`]\\r?\\n['"`]\s*\)/).some((f) => /import|csv/i.test(f)), 'parse with a streaming parser');
check('the importer upserts in batches', grep(/batch/i).some((f) => /import|csv/i.test(f)) && grep(/ON CONFLICT|upsert/i).length > 0, 'batch the writes and make them idempotent (upsert)');
check('client file names are not used for storage', grep(/originalname/).every((f) => !/path\.join\([^)]*originalname/.test(text(f))), 'never build a path from originalname');

// 5. Tests ----------------------------------------------------------------------------------------------------------------------
section('5. Tests');
const testFiles = walk(DIR).filter((f) => /\.(test|spec)\.(ts|js|mjs)$/.test(f));
const testText = testFiles.map(text).join('\n');
check('tests exist', testFiles.length > 0, 'no *.test.ts files found');
check('a test covers the idempotent confirmation (duplicate run)', /duplicate|idempot|twice/i.test(testText), 'test that a second run of the same job does not send twice');
check('a test covers the dead-letter / permanent-failure decision', /dead|dlq|unrecoverable|final/i.test(testText), 'test the final-failure decision');
check('a test covers CSV edge cases (quotes, newline in a field, chunk splits)', /quote|"{2}|\\n.*"|chunk|split/i.test(testText) && /csv/i.test(testText), 'test quoted fields, embedded newlines and chunk boundaries');

// 6. Live ---------------------------------------------------------------------------------------------------------------------------
section('6. Live stack (--live)');
const docker = !LIVE ? { status: 1 } : spawnSync('docker', ['info', '--format', '{{.ServerVersion}}'], { encoding: 'utf8', timeout: 20_000 });
if (!LIVE) skip('live checks', 'pass --live (needs a running Docker engine and a manager token)');
else if (docker.status !== 0) skip('live checks', 'the Docker engine is not running');
else if (!composeFile) skip('live checks', 'no compose file');
else {
  const dc = (...a) => sh('docker', ['compose', '-f', composeFile, ...a], { timeout: 600_000 });
  const up = dc('up', '-d', '--build', '--wait', '--wait-timeout', '180');
  check('`docker compose up --wait` succeeds', up.status === 0, (up.stderr || '').split('\n').slice(-4).join(' '));
  if (up.status === 0) {
    const ps = JSON.parse(`[${dc('ps', '-a', '--format', 'json').stdout.trim().split('\n').filter(Boolean).join(',')}]`);
    const state = (n) => ps.find((p) => p.Service === n);
    check('migrate exited with code 0', state('migrate')?.ExitCode === 0, `migrate: ${JSON.stringify(state('migrate')?.State)} exit ${state('migrate')?.ExitCode}`);
    check('api, worker, postgres and redis are running', ['api', 'worker', 'postgres', 'redis'].every((n) => state(n)?.State === 'running'), ps.map((p) => `${p.Service}:${p.State}`).join(' '));
    const uid = dc('exec', '-T', 'api', 'id', '-u').stdout.trim();
    check('the api container does not run as root', uid !== '' && uid !== '0', `uid is ${uid || 'unknown'}`);
    if (!TOKEN) skip('order, job and import checks', 'pass --token <manager token> or set MANAGER_TOKEN');
    else {
      const auth = { authorization: `Bearer ${TOKEN}` };
      const rid = `lab11-${Date.now()}`;
      const order = await fetch(`${URL_BASE}/v1/orders`, { method: 'POST', headers: { ...auth, 'content-type': 'application/json', 'x-request-id': rid, 'idempotency-key': rid }, body: JSON.stringify({ items: [{ sku: process.env.LAB_SKU ?? 'ABC', qty: 1 }] }) }).catch(() => ({ status: 0 }));
      check('creating an order answers 201 immediately', order.status === 201, `status ${order.status} (set LAB_SKU to an existing sku)`);
      let completed = false; for (let i = 0; i < 30 && !completed; i++) { completed = /job completed/.test(dc('logs', '--no-color', '--since', '2m', 'worker').stdout); if (!completed) await sleep(500); }
      check('the worker logged a completed confirmation job', completed, 'no "job completed" line in the worker logs within 15 s');
      const post = async (csv, field = 'file', type = 'text/csv') => { const fd = new FormData(); fd.append(field, new Blob([csv], { type }), 'p.csv'); const r = await fetch(`${URL_BASE}/v1/products/import`, { method: 'POST', headers: auth, body: fd }).catch(() => ({ status: 0, json: async () => ({}) })); return [r.status, await r.json().catch(() => ({}))]; };
      const tag = Date.now().toString(36).toUpperCase();
      const [s1, b1] = await post(`sku,name,price,stock\nL11-${tag}-1,Good one,10.50,5\nbad sku,Bad,1,1\n`);
      check('import with one bad row answers 207 and reports it', s1 === 207 && b1.rejected === 1 && b1.created + b1.updated === 1, `status ${s1}, body ${JSON.stringify(b1).slice(0, 120)}`);
      const [s2] = await post('a,b\n1,2\n');
      check('import with a wrong header answers 422', s2 === 422, `status ${s2}`);
      const [s3] = await post('sku,name,price,stock\n' + 'bad sku,x,1,1\n'.repeat(2_000_000));
      check('an oversized import answers 413', s3 === 413, `status ${s3} (is the limit below 28 MB?)`);
      const [s4] = await post('sku,name,price,stock\nL11-X,x,1,1\n', 'file', 'application/pdf');
      check('a wrong content type is refused (400 or 415)', s4 === 400 || s4 === 415, `status ${s4}`);
    }
    const t0 = Date.now(); const stop = dc('stop', 'api'); const secs = (Date.now() - t0) / 1000;
    const code = Number(sh('docker', ['inspect', '-f', '{{.State.ExitCode}}', execFileSync('docker', ['compose', '-f', composeFile, 'ps', '-aq', 'api'], { cwd: DIR, encoding: 'utf8' }).trim()]).stdout.trim());
    check('`docker compose stop api` finishes in under 8 s with exit code 0', stop.status === 0 && secs < 8 && code === 0, `took ${secs.toFixed(1)} s, exit code ${code} (137 and ~10 s means SIGTERM never reached Node)`);
  }
}

console.log(`\n${failed === 0 ? 'PASSED' : 'FAILED'}: ${passed} passed, ${failed} failed, ${skipped} skipped`);
process.exit(failed === 0 ? 0 : 1);
```

**Run it:**

```bash
node scripts/lab11-check.mjs                                  # static checks: Dockerfile, compose model, code, tests
POSTGRES_PASSWORD=... node scripts/lab11-check.mjs --live --token "$MGR" --url http://localhost:3000    # also brings the stack up and tests it
```

**Manual checks:**

```bash
docker compose up -d --build && docker compose ps                  # api, worker, postgres, redis healthy; migrate exited 0
docker compose logs worker | grep '"job completed"'                # a confirmation ran in the worker
docker compose exec api id -u                                      # not 0
time docker compose stop api                                       # well under 10 s, exit code 0
docker compose exec redis redis-cli llen bull:order-confirmation-dlq:wait    # dead-letter queue depth after a forced failure
bash scripts/signal-check.sh stockroom:dev                         # PASS
```

Commit: `git add . && git commit -m "day-091: lab 11 complete"`.

> I ran the **static** part of this checker against two fixture projects I built from the code of Days 85–89: a "good" one (the lab `Dockerfile`, `.dockerignore`, `compose.yaml` and the TypeScript sources, plus a fixture test file) printed `37 passed, 0 failed, 1 skipped` (after I fixed the checker itself, whose first version wrongly failed the correct `maxRetriesPerRequest: role === 'worker' ? null : 1`), and a "naive" one (`FROM node:latest`, `COPY . .`, `npm install`, a password in `ENV`, shell-form `CMD`, a compose file with no health checks) printed `5 passed, 32 failed, 1 skipped`. The compose model checks use `docker compose config`, which needs no daemon. **Not run:** the `--live` path beyond its skip when the Docker engine is absent (it brings up a real stack, calls the API and stops containers; it has never been executed), BullMQ against a real Redis, and an image build.

## Mock interview: mid-level, Phase 4 (about 30 minutes)

Rules: no notes, speak, 30–90 seconds per answer, the interviewer interrupts with the follow-up. Score each 0–2. **28 or more of 40 is a pass.** Cover the model answers while you speak.

1. [J] What is the test pyramid, and where does each of unit, HTTP, integration and contract tests sit in it?
2. [M] What makes a test good, and how do you prove a test can fail?
3. [M] Fake, stub, spy, mock: what is the difference and when do you use each? What can a fake repository never show?
4. [M] How do you structure an Express app so it can be tested without a port, and what does supertest add?
5. [M] How do you run integration tests against a real database, keep them isolated and keep them fast?
6. [M] What does 100% coverage prove? What causes flaky tests and how do you find and fix one?
7. [M] What is structured logging, and what must never appear in a log line? How do you carry a request id through async code?
8. [M] Metrics: what are RED and USE, and why must a label never be a user id or a URL?
9. [M] What do liveness and readiness probes check, and what goes wrong if liveness checks the database?
10. [M] Describe a graceful shutdown of an HTTP service with a worker, in order.
11. [M] What is a trace and how does it continue across services? Why does the OpenTelemetry SDK have to start first?
12. [M] Explain the keep-alive `502` behind a load balancer and the fix.
13. [M] When do you move work to a queue? What delivery guarantee do you get and how do you live with it?
14. [M] Design retries for a job that calls a flaky email provider: attempts, backoff, errors, dead letters.
15. [M] How do you schedule a nightly job so it runs once with three instances, survives a crash and handles a missed night?
16. [M] How do you accept and process a 500 MB CSV upload without exhausting memory?
17. [M] Describe a good production `Dockerfile` for a TypeScript service and what each choice buys.
18. [S] Code reading: what is wrong with this Dockerfile and compose snippet?

```dockerfile
FROM node:latest
WORKDIR /app
COPY . .
RUN npm install
ENV JWT_SECRET=dev-secret-123
EXPOSE 3000
CMD npm start
```

```yaml
services:
  api:
    build: .
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgresql://admin:admin@db:5432/app
    depends_on: [db]
  db:
    image: postgres
```

19. [S] Scenario: "Deploys cause a burst of `502`s and a few lost requests every time. Find out why and fix it."
20. [S] Scenario: "The orders worker has a backlog of 200,000 jobs after a provider outage and customers got duplicate emails once the provider came back. What happened, and what do you change?"

<details>
<summary>Model answers</summary>

1. Many fast unit tests at the base, fewer HTTP/integration tests (real routes, real database), few end-to-end tests on top: cost, slowness and flakiness grow with scope. Unit: pure logic and services with fakes. HTTP (supertest): routing, validation, status codes, serialization, auth. Integration: SQL, transactions, constraints, concurrency on a real PostgreSQL. Contract: the API's shape against `openapi.yaml`, so drift fails a test. Each risk is tested at the cheapest level that can show it.
2. Deterministic, isolated, readable, asserting behaviour not implementation, fast. To prove it can fail: mutate the code (skip validation, drop a sort, return a wrong constant) and confirm the right test goes red; a spy on the wrong object or an assertion that never runs are the usual false passes.
3. A fake is a working simplified implementation asserted through state; a stub returns canned answers; a spy records calls; a mock is a spy with expectations. Prefer fakes and state; use call assertions for effects that leave the process and for "must not happen". A fake repository cannot show SQL correctness, constraints, locking, isolation or performance, so a contract test runs the same cases against the fake and the real database.
4. Export `createApp(deps)` (no `listen`) and keep the composition root in `server.ts`; tests build the app with fakes. supertest drives the app in process on an ephemeral port and gives a fluent request/assert API. HTTP tests assert status, headers, body shape and the error envelope, plus auth and validation paths.
5. A disposable PostgreSQL (Testcontainers) built with `migrate deploy`; isolation per test by truncating or by a rolled-back transaction (truncate was slower, rollback fast but leaks with nested transactions); parallel files each get their own database or schema; factories create data; one global container per run. Keep the unit suite separate so it stays instant.
6. 100% line coverage proves that every line ran, not that anything was asserted (a suite with no assertions can reach it). Flakiness comes from time, randomness, shared state and order, unawaited promises, time zones, and real network calls. Find it by repeating and shuffling the suite and running with `TZ` changes; fix the cause (inject a clock, isolate data, await everything); never mask with `--retry`.
7. One JSON object per event with level, timestamp, message and fields, so logs can be filtered and aggregated. Never passwords, tokens, full cards, personal data or whole request bodies; use redaction paths, and log errors under the `err` key so the stack is kept. A request id is stored in `AsyncLocalStorage` in a middleware, and the logger's `mixin` adds it to every line, including outgoing calls and job payloads.
8. RED for services: Rate, Errors, Duration (as histograms). USE for resources: Utilization, Saturation, Errors. Each distinct label combination is a time series; unbounded values multiply the series, the scrape size and memory. Label by route pattern, method, status class; detail belongs in logs and traces.
9. Liveness: is the process stuck (failure restarts it): trivial, no dependencies. Readiness: can it take traffic now (failure removes it from the load balancer): checks critical dependencies, warm-up and not-shutting-down, with timeouts and a cache. A database check in liveness makes every instance restart during a database outage (restart storm).
10. `SIGTERM`: readiness to 503, wait a drain period, stop accepting (`server.close`) and add `Connection: close`/close idle connections, wait for in-flight requests, stop the queue worker (let the current job finish), close the pools, flush logs, exit 0; a hard deadline forces exit 1; the grace period must exceed drain plus the longest job.
11. A trace is the tree of spans (timed operations) one request caused; each span has a trace id, parent and attributes. The `traceparent` header carries trace id, parent span id and sampled flag across HTTP; a queue needs inject/extract by hand. Instrumentations patch modules when they load (and ESM needs the loader hook), so the SDK must start before the application imports them, and `fetch` needs the undici instrumentation or the trace breaks.
12. The proxy reuses a pooled idle connection that Node closes at that moment (its `keepAliveTimeout` is shorter than the proxy's idle limit): the request meets a reset and the proxy returns 502 while the app sees nothing. Fix: server keep-alive above the proxy/load-balancer idle timeout (65 s against 60 s), validated at start-up; retries only mask idempotent requests.
13. When the caller need not wait and the work is slow, failure-prone or bursty. Guarantee: at-least-once. Live with it through idempotent handlers (provider idempotency key, unique constraint, marker), deterministic job ids, an outbox for the enqueue, and monitoring of depth and age.
14. Attempts from the outage length you must survive (exponential from a few seconds with jitter, minutes to hours in total, not 15 seconds); transient errors retried, permanent ones `UnrecoverableError`; a rate limiter to respect the provider; an idempotency key per email; final failures copied to a dead-letter queue with an alert and a replay tool; the handler sends first and marks after, relying on the provider key for the crash window.
15. A single shared schedule (a repeatable job with a scheduler id, a platform cron, or a workflow schedule), not a timer in each instance; the job derives the business date from the scheduled time in an explicit zone; the work is idempotent per date (`ON CONFLICT DO NOTHING`), so retries, duplicates and re-runs are safe; no claim-then-work without a lease; an alert for the missing output; missed nights are rebuilt only if derivable.
16. Never buffer: limit the size, stream the part into a streaming parser (or to disk or object storage), validate per row, write in batches with backpressure, bound the report, make the upsert idempotent, map the limit error to 413; for very large files use a presigned direct upload to object storage and a worker that streams from there.
17. Multi-stage: deps (cached on the lock file), build (compile and generate), production dependencies only, a one-shot migration image, a slim runtime that runs as `USER node` with `--chown` copies, exec-form `CMD`, a `HEALTHCHECK`, a pinned Node version, `npm ci`, a `.dockerignore` that excludes `.env`, `.git`, `node_modules`; secrets never in `ARG`/`ENV`; one process per container, logs to stdout.
18. Dockerfile: unpinned `latest`, `COPY . .` before install (no cache, `.env` risk), `npm install` instead of `npm ci`, a secret in `ENV` (visible in image history), root user, shell-form `CMD npm start` (signals do not reach Node), no healthcheck, dev dependencies and compiler shipped. Compose: credentials in the file (`admin:admin`), unpinned `postgres`, `depends_on` without a health condition, no volume for the database (data lost with the container), no migration step, no `init`, no resource limits, port published for everything.
19. Look at the sequence: does the pod get `SIGTERM`; does readiness fail before the listener closes; is there a drain delay longer than the probe interval; do keep-alive connections delay `close`; is the proxy's idle timeout above Node's `keepAliveTimeout` (sporadic 502 at fixed intervals); does the rollout start new instances and wait for readiness before stopping old ones (`maxUnavailable 0`); are requests retried idempotently. Reproduce with a load test during a rolling restart, count `ECONNRESET` versus `502`/`503`, fix the identified step (server keep-alive above the proxy's, readiness gating and drain, a grace period larger than the longest request), and verify with the same load test.
20. The provider outage exhausted the retry budget or the backoff was fixed and short, so jobs piled up; when the provider returned, jobs that had succeeded on the provider's side but were never acknowledged (timeouts, a crash after sending, stalled recovery) ran again and **sent twice** because the handler had no idempotency key. Changes: a provider idempotency key per order, a durable "sent" marker, jittered exponential backoff sized to the outage, a rate limiter so the recovery does not flood the provider, a dead-letter queue and an alert on backlog age, `UnrecoverableError` for permanent failures, and a replay procedure; drain the backlog with controlled concurrency and check for duplicates by the marker before sending.

</details>

**Scoring.** 0 = could not answer, 1 = partial (missing the guarantee, the failure mode or the follow-up), 2 = complete with a concrete example or number. Below 28: reread the day of each weak answer (testing Days 71–77, observability Days 78–84, jobs and containers Days 85–90) and repeat in two days with the questions you scored 0 or 1.

## Self-assessment

- [ ] I can explain at-least-once delivery and show, in my own handler, why running a job twice does no harm.
- [ ] My retries are sized to an outage I can name, use jitter, and separate permanent from transient errors; failed jobs land somewhere a person looks.
- [ ] My nightly job is idempotent per business date, derives the date from the scheduled time, and I know what it does after a missed night.
- [ ] The import streams in constant memory; I measured it against `memoryStorage` and can explain the difference.
- [ ] `docker compose up` brings the stack up healthy, migrated once, with a non-root image I can describe stage by stage.
- [ ] I can describe my deploy order, my rollback and what a backward-compatible migration is, with the expand/contract example.
- [ ] `docker stop` ends my service in seconds with exit code 0, and I can say what exit codes 134 and 137 mean.
- [ ] The Lab 11 checker passes, and I have run its `--live` part at least once.
- [ ] I scored at least 28 of 40 on the Phase 4 mock interview, and wrote down my three weakest answers with the day to reread.
- [ ] I wrote three interview answers in my own words every day this week.

Phase 4 is complete. Next: [Day 92: measuring performance](../../phase-5-performance-scale/week-14/day-092-measuring-performance.md), the first day of Phase 5.
