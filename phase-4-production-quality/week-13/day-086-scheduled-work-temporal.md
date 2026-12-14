# Day 86: Scheduled work: cron, queues and workflow engines (Temporal)

**Day 86 · Phase 4: Production quality · Week 13 · Level: Mid → Senior**

## Goal

By the end of today you can:

- explain why `setInterval` and a naive cron line are not a scheduler once you have two instances, deploys, crashes and time zones;
- write a **scheduled, idempotent, at-least-once** job: the nightly stock snapshot of Stockroom, safe to run twice, concurrently, late or after a crash;
- predict what a cron expression does around daylight-saving changes and in odd calendars, because you measured it;
- compare a repeatable queue job, an operating-system cron, and a workflow engine (Temporal, the tool this repository uses) and choose with reasons.

## Recall (10 min)

1. (Day 85) What delivery guarantee does a queue give, and what must a handler therefore be?
2. (Day 80) Why must a closer wait for the running job instead of exiting at once?
3. (Day 41) What does `INSERT … ON CONFLICT DO NOTHING` return when the row already exists?

<details>
<summary>Answers</summary>

1. At-least-once; the handler must be idempotent.
2. Killing a running job mid-way leaves partial work and, with a queue, makes the job reappear as stalled and run again.
3. No row (the `RETURNING` clause yields zero rows, the command's row count is 0), which is how code can tell "I inserted" from "it was already there".

</details>

## Concept (25 min)

> Run today on Node 22.20 (Windows): cron expressions evaluated with `cron-parser` 5.10.7 (the parser BullMQ installs as a dependency; used here read-only to evaluate expressions), three child processes standing in for three instances, and the snapshot logic against PostgreSQL semantics through PGlite (single connection: it shows the SQL behaviour, **not** real concurrent transactions). **Redis and Temporal were not run**: the BullMQ scheduler code is type-checked only, and every statement about Temporal comes from reading this repository's code and from its documentation.

### Why `setInterval` is not scheduling

`setInterval(snapshot, 24 * 3600e3)` looks like a scheduler and fails in five ways:

1. **It runs in every instance.** With three API containers the job runs three times.
2. **It forgets on restart.** A deploy at 02:29 restarts the timer: the 02:30 run is skipped, or the next run is 24 hours after the deploy, not at 02:30.
3. **It drifts and cannot say "at 02:30"**: it is a delay, not a clock time.
4. **It runs in the web process**, competing with requests (Day 85).
5. **It leaves no record**: no history, no retry policy, no way to see that it did not run.

I measured the first point with three child processes that each run a timer meant to fire once per half-second "tick" (the shared directory stands in for a database):

```text
naive   slots=6 executions=18 max per slot=3 min per slot=3     (three instances, three executions per tick)
locked  slots=6 executions=6  max per slot=1 min per slot=1     (an atomic "create the lock for this tick" first)
```

The fix for the *duplicate* is a shared, atomic claim per run (a unique row, an advisory lock, a queue job id), not a smarter timer. The fix for the *rest* is a real scheduler.

### Three places a schedule can live

| Option | How it works | Good at | Weak at |
| --- | --- | --- | --- |
| **OS or platform cron** (Kubernetes `CronJob`, a cron line) | the platform starts a short-lived process at the time | simple, isolated, no extra service; one process per run | no retries beyond the platform's, no shared state, history is the platform's logs |
| **Repeatable queue job** (BullMQ job scheduler) | a scheduler record in Redis creates the next job when the previous one is due; any worker takes it | reuses the queue you have: retries, backoff, concurrency, visibility; one scheduler id = one schedule across all instances | tied to Redis durability; long multi-step processes are hand-written state |
| **Workflow engine** (Temporal Schedules) | a server stores the schedule and starts a workflow per run; workflows keep their own state and retries | long multi-step work that must resume exactly where it stopped, overlap policies, backfill, pause, visibility | another service to run and learn; determinism rules for workflow code |

Choose by the shape of the work: a 10-second idempotent database snapshot is fine as a repeatable queue job or a `CronJob`; a ten-step pipeline that calls slow external systems for an hour and must resume after a crash is what a workflow engine is for.

### Cron expressions: what they really do (measured)

Evaluated with `cron-parser`:

```text
"30 2 * * *" in America/New_York around spring forward (2026-03-08, 02:30 does not exist)
   03-07T07:30Z, 03-08T07:30Z (that is 03:30 local), 03-09T06:30Z (02:30 local), ...   -> runs once, shifted

"30 1 * * *" around fall back (2026-11-01, 01:30 happens twice)
   10-31T05:30Z, 11-01T05:30Z (first 01:30), 11-02T06:30Z ...                          -> runs once, the first one

"30 2 * * *" in UTC: 02:30Z every day, no exceptions.
"30 2 * * *" in Asia/Tehran: 23:00Z the day before, every day (no daylight saving there since 2022).

"0 0 1 * 1"  -> 06-01, 06-08, 06-15, 06-22, 06-29, 07-01: the 1st OR every Monday, not "the 1st when it is Monday"
"0 0 31 * *" -> Jan, Mar, May, Jul, Aug, Oct, Dec: months without a 31st are skipped
"0 0 29 2 *" -> 2028-02-29, 2032-02-29
"61 * * * *" -> rejected: "Constraint error, got value 61 expected range 0-59"
```

Lessons: (1) **schedule in UTC unless a business rule says otherwise**; a local-time schedule with daylight saving can shift, skip or (in other schedulers) repeat a run, and *this parser's* choices are not universal (verify your scheduler); (2) the day-of-month and day-of-week fields combine with **OR** in classic cron; (3) a month-end job must be written as "run daily and decide inside" or with an explicit month-end rule, not `31`; (4) always test the next ten run times of an expression you write.

> Verify: how your scheduler treats nonexistent and repeated local times (skip, shift, run twice) and the OR rule for the two day fields; BullMQ passes the expression to `cron-parser`, whose behaviour is shown above for version 5.10.7.

### The business date: what a run is *for*

A nightly snapshot is "the stock at the end of day D". If the run starts late (queue backlog), is retried at 02:50, or is triggered by hand at 09:45, it must still produce **D's** snapshot. So derive the date from the **time the schedule meant** (`scheduledFor`), converted to the business time zone, never from `now()`:

```text
2026-12-11T22:30:00Z  -> UTC date 2026-12-11, Asia/Tehran date 2026-12-12, America/New_York date 2026-12-11
```

Decide the zone explicitly (the business's), store the date as a `date`, and keep timestamps as `timestamptz` (Day 36).

### Idempotent per date (measured with PostgreSQL semantics)

`stock_snapshots(snapshot_date, product_id, qty)` with primary key `(snapshot_date, product_id)` and:

```sql
INSERT INTO stock_snapshots (snapshot_date, product_id, qty)
SELECT $1::date, id, stock FROM products
ON CONFLICT (snapshot_date, product_id) DO NOTHING
RETURNING product_id;
```

```text
run 1                       inserted 3 rows (total qty 17)
run 2 (retry)               inserted 0
stock changes, run 3        inserted 0, total still 17   <- DO NOTHING keeps the FIRST snapshot of the date
DO UPDATE variant           total 22                      <- the LAST run wins; the "snapshot of the 10th" now describes a later moment
```

`DO NOTHING` freezes the first snapshot (right for a point-in-time record); `DO UPDATE` makes the job a *refresh*. Pick on purpose and name the table accordingly.

**Do not "claim then work".** My first version inserted a row into a `job_runs` table to claim the date and then took the snapshot. A crash between the claim and the work leaves a claim with no work, and every retry sees "already claimed" and skips the date forever; the row sat in `running`. The corrected version has **no check before the work**: the idempotent `INSERT` is itself the guard, so any crash, at any point, is repaired by running again:

```text
normal run          { date: '2026-12-11', inserted: 3 }
retry of same run   { date: '2026-12-11', inserted: 0 }
manual, later       { date: '2026-12-11', inserted: 0 }
crash after insert  -> process died after the insert
re-run after crash  { date: '2026-12-12', inserted: 0 }   (the rows were already there: nothing lost, nothing duplicated)
5 in parallel       [ 3, 0, 0, 0, 0 ]                     (PGlite serializes them; on real PostgreSQL a concurrent insert waits for the first transaction's outcome and then conflicts)
```

A claim is still right when the work is **expensive** and duplicates are costly (a 40-minute export): then use a claim with a **lease** (`claimed_until` timestamp that expires, extended by heartbeats) so that a dead worker's claim lapses and the run can be taken again. The ledger table (`job_runs`) is for people and dashboards (when did each date run, how many rows), not for deciding whether to run.

### Missed runs

If everything was down at 02:30, what happens when the system returns? Schedulers differ: some skip missed runs, some run the latest once, some backfill all (Temporal Schedules have a catch-up window and backfill, per its documentation; BullMQ creates the *next* job after a downtime, it does not replay each missed tick; verify both). Design the **job** to be self-healing instead of relying on the scheduler: "snapshot for every date from the last existing one up to today" reconstructs missing records **only when the data is derivable** (a past stock level is not: I counted four missing days with a `generate_series` query, and nothing in `products.stock` says what stock was on those days). If the snapshot cannot be rebuilt, treat a missed run as an incident (alert when yesterday's snapshot is absent), not as something to hide.

### BullMQ job schedulers (type-checked; Redis not run)

```ts
// src/scheduler.ts: register the repeatable job; safe to run on every start (upsert by scheduler id)
import { Queue } from 'bullmq';
import { redisConnection } from './queues.ts';

export async function ensureSchedules(redisUrl: string): Promise<void> {
  const queue = new Queue('maintenance', { connection: redisConnection(redisUrl, 'producer') });
  await queue.upsertJobScheduler(
    'nightly-stock-snapshot',                       // the scheduler id is the identity: same id, same schedule, updated in place
    { pattern: '0 30 2 * * *', tz: 'UTC' },         // 02:30:00 UTC every day (cron-parser accepts 5 or 6 fields)
    { name: 'stock-snapshot', data: {}, opts: { attempts: 3, backoff: { type: 'exponential', delay: 60_000, jitter: 0.5 }, removeOnComplete: { count: 30 }, removeOnFail: { count: 100 } } },
  );
  await queue.close();
}
```

The scheduler id is the identity: calling `upsertJobScheduler` with the same id on every start updates the schedule in place instead of creating duplicates, so each instance can safely call it at boot. Options include `pattern`, `every`, `tz`, `startDate`, `endDate`, `limit` and `immediately` (read from the type definitions). Retries, backoff and removal policies come from the job template (Day 85).

> Verify: how BullMQ computes the next run after a long downtime, how `tz` and `immediately` interact, and what happens when two workers start at once (documentation: Job Schedulers).

### Temporal Schedules in this repository

Read from [src/temporal/pipeline-schedules.ts](../../../../src/temporal/pipeline-schedules.ts) (and documented in `CLAUDE.md`, §6):

- A **Schedule** is a server-side object: `spec` says when (here `intervals: [{ every, offset }]`), `action` says what (`startWorkflow` with a workflow type, the task queue, and a workflow id equal to the schedule id), `policies.overlap` says what to do if the previous run is still going (`SKIP`: never two copies of the same pipeline).
- **Intervals count from the epoch**, and `offset` shifts them. I checked the arithmetic: `every` 24 h with `offset` 18 h 30 min fires at **18:30 UTC** every day (`2026-12-11T18:30:00Z`, then `2026-12-12T18:30:00Z`): a UTC time of day, no time zone, no daylight saving, which is how the SEBA pipeline's "daily at 18:30 UTC" in `CLAUDE.md` is expressed.
- **Create-or-update on start**: the worker calls `ensurePipelineSchedules` at startup; for each pipeline it first tries `handle.update(...)` and falls back to `schedule.create(...)` on `ScheduleNotFoundError`. The update **keeps runtime state** (`paused`, `note`, `remainingActions`) so a deploy does not un-pause something an operator paused in the UI. That is the same idea as `upsertJobScheduler`, with one extra care.
- **Cutover** (`deleteLegacySyncSchedule`): the old 12-hour schedule is deleted, its in-flight run is terminated and its `SyncRun` rows marked cancelled, because the external source breaks under concurrent use. Changing a schedule's *shape* is a migration, with an explicit step for the run in flight.
- The work itself (`src/temporal/workflows`, `activities`) is **idempotent per step and resumes from the database** (`CLAUDE.md`), which is today's rule at workflow scale.

What the engine adds over a queue scheduler, in this codebase: per-run history and retries in the Temporal UI, overlap policy, pause and trigger by API, and long multi-step runs that survive a worker restart. What it costs: a Temporal server, its task queues and the determinism rules for workflow code (not evaluated here).

## Code (20 min)

### The snapshot job

```ts
// src/snapshot.ts: the nightly stock snapshot, idempotent per business date
export interface SnapshotStore {
  /** INSERT ... ON CONFLICT DO NOTHING; returns how many rows were inserted (0 on a repeat). */
  takeSnapshot(date: string): Promise<number>;
}

export interface JobLedger {
  /** Upsert a record of the run for the date; for people and dashboards, not for deciding whether to run. */
  record(job: string, date: string, inserted: number): Promise<void>;
}

/** The calendar date in a time zone: the *business* date a run belongs to, independent of when it actually starts. */
export function businessDate(at: Date, timeZone: string): string {
  return new Intl.DateTimeFormat('en-CA', { timeZone, year: 'numeric', month: '2-digit', day: '2-digit' }).format(at);
}

export interface SnapshotResult { date: string; inserted: number }

export async function runNightlySnapshot(
  deps: { store: SnapshotStore; ledger: JobLedger },
  scheduledFor: Date,                // the time the schedule meant, NOT "now": a delayed or retried run keeps its date
  timeZone = 'UTC',
): Promise<SnapshotResult> {
  const date = businessDate(scheduledFor, timeZone);
  // No "has this date run?" check first: the INSERT itself is the guard, so a crash at any point is repaired by running again.
  const inserted = await deps.store.takeSnapshot(date);
  await deps.ledger.record('stock-snapshot', date, inserted);
  return { date, inserted };
}
```

### The experiment: three instances

```js
// Three "instances" each run the same in-process timer. Shared state is a directory; an atomic file create ('wx') stands in for a DB unique row / advisory lock.
import { fork } from 'node:child_process';
import fs from 'node:fs'; import path from 'node:path'; import os from 'node:os';
if (process.argv[2] === 'child') {
  const [, , , dir, mode] = process.argv; const slot = () => Math.floor(Date.now() / 500);   // one logical run per 500 ms "tick"
  let last = -1;
  const t = setInterval(() => {
    const s = slot(); if (s === last) return; last = s; if (mode === 'locked') { try { fs.writeFileSync(path.join(dir, `lock-${s}`), String(process.pid), { flag: 'wx' }); } catch { return; } }
    fs.appendFileSync(path.join(dir, 'runs.log'), `${s} ${process.pid}\n`);
  }, 100);
  setTimeout(() => { clearInterval(t); process.exit(0); }, 2600);
} else {
  for (const mode of ['naive', 'locked']) {
    const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'm86-')); const kids = Array.from({ length: 3 }, () => fork(process.argv[1], ['child', dir, mode]));
    await Promise.all(kids.map((k) => new Promise((r) => k.on('exit', r))));
    const lines = fs.readFileSync(path.join(dir, 'runs.log'), 'utf8').trim().split('\n'); const bySlot = {}; for (const l of lines) { const [s] = l.split(' '); bySlot[s] = (bySlot[s] ?? 0) + 1; }
    const counts = Object.values(bySlot); console.log(`${mode.padEnd(7)} slots=${counts.length} executions=${lines.length} max per slot=${Math.max(...counts)} min per slot=${Math.min(...counts)}`);
    fs.rmSync(dir, { recursive: true, force: true });
  }
}
```

## Build (20 min)

**Goal:** Stockroom takes a nightly stock snapshot exactly once per business date, from any number of instances, surviving crashes, delays and manual re-runs.

**Steps**

1. Add `stock_snapshots` (primary key `(snapshot_date, product_id)`, `qty`, `taken_at timestamptz`) and `job_runs(job, run_date, inserted, runs)` with a migration. Choose `DO NOTHING` or `DO UPDATE` and write the reason in `docs/operations.md`.
2. Implement `SnapshotStore` with the `INSERT … SELECT … ON CONFLICT` above in the repository, and `JobLedger.record` as an upsert that increments `runs`. Implement `businessDate` (tests: the table of three zones above, midnight edges, 29 February).
3. Unit-test `runNightlySnapshot` with fakes, then with PGlite or the Testcontainers PostgreSQL (Day 74): normal run, retry, manual later run for the same date, crash between insert and ledger (simulate by making `record` throw) followed by a re-run, and five parallel runs on a real PostgreSQL (use separate connections to see the real concurrent behaviour).
4. Register the schedule with `ensureSchedules` in the worker's start-up (a `maintenance` queue and a handler that calls `runNightlySnapshot(deps, intendedTime)`). The intended time is **not** the processing time; try `new Date(job.timestamp + (job.opts.delay ?? 0))` (creation time plus the delay the job was created with), print it for a few runs and confirm on your BullMQ version that it equals the schedule's tick; if it does not, put the tick into the job data yourself.
5. Write a script that prints the next ten run times for any cron expression and zone using the same parser, and use it to answer in `notes/day-086.md`: what happens on the two daylight-saving changes of your business zone, and what an expression meant for "the last day of the month" would do.
6. Run `experiments/multi-instance.mjs`; then change the lock directory to a database unique row in your own code and re-run with three real workers (Docker). Record both outputs.
7. Alert for absence: write the reconciliation query "no snapshot row for yesterday's business date" and expose it as a gauge `stock_snapshot_age_days` (Day 81, cached for a minute). Decide the alert threshold.
8. Re-read `src/temporal/pipeline-schedules.ts` and write a half-page comparison for the Stockroom snapshot: where each of the three options (platform cron, BullMQ scheduler, Temporal) would sit, what each would need installed, and which you would pick and why.
9. Add the snapshot job to the graceful shutdown (it is short; confirm that `worker.close()` waits for it) and to `docs/queues.md`.
10. Write a runbook entry "snapshot missing for date D": check the worker logs and the ledger, run the job by hand for D (the idempotent `INSERT`), and say what you cannot recover.

**Acceptance criteria**

```bash
npm test                                                             # businessDate, idempotency, crash-then-rerun tests pass
node scripts/cron-next.mjs "30 2 * * *" America/New_York 10          # prints ten ISO times; the DST dates behave as in notes/day-086.md
docker compose up -d --scale worker=3                                # three workers
docker compose logs worker | grep -c 'stock-snapshot'                # one execution per night, not three
psql "$DATABASE_URL" -c "select snapshot_date, count(*) from stock_snapshots group by 1 order by 1 desc limit 3"   # one row group per date
```

<details>
<summary>Solution notes</summary>

- **Why no claim.** The only guarantees you can rely on are the database's. A claim that is separate from the work creates a state between "not started" and "done" that needs recovery logic (leases, timeouts). An idempotent work step has no in-between state: it either added the rows or it did not, and running again is always safe.
- **When a claim is needed anyway.** Costly work, or work whose effect cannot be made idempotent (an external payment). Use a unique key per run, a lease, and heartbeats; and give the downstream system an idempotency key (Day 85).
- **Scheduled time versus processing time.** If the job is delayed past midnight, "now" gives the wrong date. A scheduler that keeps the intended time in the job record (BullMQ keeps timestamps in job data; Temporal passes the scheduled time to the workflow) lets you compute the right date. Check where your scheduler exposes it.
- **Month-end.** Run daily at the target time and let the code decide "is tomorrow the first?" in the business time zone, or use the scheduler's explicit calendar feature (Temporal has calendar specs; verify).
- **Cron in Kubernetes.** A `CronJob` has `concurrencyPolicy` (`Allow`, `Forbid`, `Replace`), `startingDeadlineSeconds` (how late a missed run may start) and its own time zone field in recent versions (documentation; not run). The same questions, different names.
- **Time zones in the database.** `now()` is the server clock in UTC for `timestamptz`; the **date** column is a business concept you compute once and store.
- **Overlap.** A run that takes longer than its interval needs an explicit policy: skip the next, queue it, or replace. Temporal calls it `overlap` (this repository uses `SKIP`); BullMQ would need a job id per date or a lock.
- **Do not put the schedule in the web process.** Besides duplication, a web instance can disappear at any time. The worker (or the platform) owns schedules.
- **What is never recoverable.** A snapshot of a past instant that you did not take. If you need historical stock, derive it from stock movements (an append-only ledger, Day 36 and later) instead of relying on a job having run.

</details>

## Pitfalls

- **`setInterval` or `node-cron` in the API process**: duplicates per instance, skipped runs on deploy, no history.
- **Schedules in local time with daylight saving**, with no test of the two changeovers; or assuming a scheduler runs a repeated hour twice (or once).
- **Day-of-month and day-of-week both set**, getting OR instead of AND.
- **Using `now()` to name the date** of a delayed or retried run.
- **"Claim, then work" without a lease**: a crash between them blocks the date forever.
- **`DO UPDATE` for a point-in-time snapshot**, or `DO NOTHING` for a refresh, chosen by accident.
- **No alert for the run that did not happen**; relying on the scheduler to tell you.
- **Assuming missed runs are replayed** (or not) without reading the scheduler's rule.
- **Long jobs that block the event loop** inside a repeatable queue job, causing stalled-job duplicates (Day 85).
- **Changing a schedule's shape** without handling the run in flight.
- **Forgetting that a schedule update can reset runtime state** (a pause set by an operator), unless the update preserves it (as the repository's code does).
- **Choosing Temporal (or any engine) for a ten-second job**, or a hand-rolled state machine for an hour-long pipeline.

## Interview corner

**1. [J] Why not run a nightly job with `setInterval` in the API?**
Every instance runs it, a restart resets it, it cannot say "at 02:30", it competes with requests, and nothing records whether it ran. Use a scheduler owned by the platform, a queue's repeatable job, or a workflow engine.
*Follow-up: how do you stop several instances running the same job?* One shared schedule record (a scheduler id) or an atomic claim in the database, plus an idempotent job.

**2. [M] How do you make a scheduled job idempotent?**
Give each run a business key (the date), make the effect idempotent on that key (`INSERT … ON CONFLICT DO NOTHING` with a unique constraint, or an upsert), and avoid a separate "claim" step that a crash can strand. Then retries, duplicate triggers and manual re-runs are safe.
*Follow-up: when do you still need a claim?* For costly or non-idempotent work, with a lease so dead claims expire.

**3. [M] What goes wrong with local-time cron schedules?**
Daylight saving: a time that does not exist (spring forward) or occurs twice (fall back) is skipped, shifted or run twice depending on the scheduler. Schedule in UTC unless the business needs local time, and test the changeover dates.
*Follow-up: what does `0 0 1 * 1` mean?* The 1st of the month or any Monday (OR semantics).

**4. [M] A nightly job was delayed past midnight and wrote the wrong date. Why, and how do you fix it?**
It used the current time to name the date. Pass the intended run time (the scheduled time) into the job and derive the business date from it in the business time zone.
*Follow-up: what if the run is triggered manually?* Accept an explicit date parameter, defaulting to the scheduled time.

**5. [M] What happens to runs missed during downtime?**
It depends on the scheduler: skip, run once, or backfill. Do not rely on it. Make the job able to derive what is missing when the data allows it, and alert when an expected output is absent.
*Follow-up: can a snapshot of a past day be reconstructed?* Only if it can be derived from other durable data such as a movements ledger.

**6. [M] Compare cron, a queue's repeatable jobs and Temporal.**
Cron: simple, one process per run, little visibility or retry. Queue scheduler: shares the queue's retries, workers and monitoring; tied to the queue's durability; multi-step flows are hand-built. Temporal: durable server-side schedules and workflows with state, retries, overlap policies and history; more infrastructure and rules (deterministic workflow code).
*Follow-up: which for a 10-second idempotent snapshot?* The simplest one you already operate.

**7. [S] Design the scheduling of a ten-step hourly data sync from external sources that must not overlap and must resume after a crash.**
A workflow per run started by a schedule with an overlap policy of skip; each step an activity that is idempotent and records progress in the database so a retry resumes; permanent failures marked non-retryable and recorded; per-step retry policies with jitter; a run ledger and alerts for age of last success; schedule updates that preserve operator state; and a plan for changing the schedule's shape (stop the run in flight). This is the shape of this repository's sync pipelines.
*Follow-up: what would you test?* Crash after each step and re-run, two triggers at once, a long run overlapping the next interval, and the daylight-saving dates if the schedule is local.

## In a real codebase

This repository's scheduler is Temporal, and the file to read is [src/temporal/pipeline-schedules.ts](../../../../src/temporal/pipeline-schedules.ts), summarised above: one Schedule per pipeline, `intervals` with an `offset` counted from the epoch (so a UTC time of day, no daylight saving to worry about), `overlap: SKIP`, create-or-update at worker start that preserves `paused`/`note`/`remainingActions`, and a cutover function that deletes the old 12-hour schedule and terminates its run. The sibling files [bond-schedules.ts](../../../../src/temporal/bond-schedules.ts), [market-index-schedules.ts](../../../../src/temporal/market-index-schedules.ts), [market-maker-schedules.ts](../../../../src/temporal/market-maker-schedules.ts) and [shareholder-history-schedules.ts](../../../../src/temporal/shareholder-history-schedules.ts) follow the same pattern, and [src/temporal/schedule.ts](../../../../src/temporal/schedule.ts) is the manual entrypoint (`npm run worker:schedule`) that runs the same functions. One schedule in `bond-schedules.ts` carries a custom retry (`initialInterval` and `maximumInterval` of six hours with coefficient 1), which is a **fixed** backoff chosen for a source that is only useful to retry slowly.

Three habits there are worth copying into any scheduler you write: the schedule is code reviewed with the pipeline registry (`pipelines.ts`) rather than clicked together in a UI; the update path preserves operator state; and every step is idempotent with progress in the database, so that "resume" is just "run again". One thing to question, as the course does for everything: the stop-the-legacy-run logic uses a visibility query on workflow type and status, which depends on Temporal's search attributes being enabled in the target environment; that is an operational assumption not visible in the code. No change was made to this repository.

## Further reading

- BullMQ documentation, "Job Schedulers" (`upsertJobScheduler`, cron patterns, `every`, time zones): https://docs.bullmq.io/guide/job-schedulers
- Temporal documentation, "Schedules" (spec, overlap policy, catch-up window, backfill, pause): https://docs.temporal.io/schedule
- `cron-parser` README (field semantics, time zones): https://github.com/harrisiirak/cron-parser
- Kubernetes documentation, "CronJob" (`concurrencyPolicy`, `startingDeadlineSeconds`, time zones): https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- PostgreSQL documentation, `INSERT … ON CONFLICT`: https://www.postgresql.org/docs/current/sql-insert.html
- Martin Kleppmann, "Designing Data-Intensive Applications", chapter 11 (batch and stream processing; fault tolerance and idempotence).

Next: [Day 87: file uploads and downloads](day-087-file-uploads-downloads.md)
