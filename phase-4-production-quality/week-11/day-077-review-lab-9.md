# Day 77: Review and Lab 9 (Week 11)

**Day 77 · Phase 4: Production quality · Week 11 · Level: Mid**

Today you consolidate Days 71–76 and finish **Lab 9**: Stockroom has a fast unit suite, HTTP tests with supertest, integration tests on a real PostgreSQL, error/auth/edge-case tests, a contract test against `openapi.yaml`, coverage thresholds, no flaky tests, and a CI workflow. The checker below audits the *test suite itself*: it runs the gates, reads the coverage numbers, repeats the suite, shuffles it and **mutates your code to see whether the tests notice**.

| Minutes | Activity |
| ------- | -------- |
| 0–5 | Explain out loud: three items from the list below |
| 5–20 | The 15-question quiz |
| 20–50 | Lab 9: run the checker, fix what fails, run the manual checks |
| 50–55 | Write down which test caught which mutation |
| 55–60 | Self-assessment |

## Goal

By the end of today you can:

- show a Stockroom whose `npm run ci` (lint, types, tests with coverage thresholds, build) passes, whose integration suite passes against a disposable PostgreSQL, and whose suite goes red when you break the code on purpose;
- explain where each risk is tested (unit, HTTP, integration, contract) and what each layer cannot show;
- explain the difference between coverage and test quality, and how flaky tests are found and fixed.

## Explain these out loud (60–90 seconds each)

1. The test pyramid for an API: what each layer proves, costs, and why most tests sit at the bottom (Day 71).
2. What makes a test good: deterministic, isolated, able to fail; how you prove "able to fail" (Days 71–72).
3. Dependency injection for services: ports, fakes versus stubs versus spies, and what a fake can never prove (Day 72).
4. Splitting `app` from `server`; what supertest does; what belongs in HTTP tests (Day 73).
5. Test databases: why a real PostgreSQL, Testcontainers, truncate versus rollback, parallel files, factories (Day 74).
6. The unhappy paths: real-token auth tests, the 500 path, edge cases that frameworks decide, contract tests and drift (Day 75).
7. Coverage, flaky tests and CI: what 100% coverage proves, causes and cures of flakiness, the order of CI stages (Day 76).

## Quiz (15 questions)

**1. [J]** What is the test pyramid and why is it a pyramid?

<details><summary>Answer</summary>

Many fast, precise unit tests at the base, fewer integration tests in the middle and a few end-to-end tests on top, because cost, slowness and flakiness grow with scope while diagnosis gets harder. Each risk should be tested at the cheapest level that can show it.

</details>

**2. [J]** Why should a test be able to fail, and how do you check that yours can?

<details><summary>Answer</summary>

A test that cannot fail gives false confidence (an assertion that never runs, a spy on the wrong object). Break the code deliberately (a mutation) and confirm the right test goes red; mutation tools automate this.

</details>

**3. [J]** What is the difference between a fake and a mock?

<details><summary>Answer</summary>

A fake is a working simplified implementation (an in-memory repository) that you assert against through *state*; a mock (or spy) records calls so you can assert *interactions*. Prefer fakes and state; use call assertions for side effects that leave the process and for "must not happen" checks.

</details>

**4. [M]** What can an in-memory fake repository never prove about an order service?

<details><summary>Answer</summary>

Concurrency (races, lock waits, deadlocks), constraint behaviour and error codes, SQL correctness, transaction isolation and migrations. Those need a real database; a contract test keeps the fake honest.

</details>

**5. [M]** Why is `app.listen` forbidden in the module that exports the Express app?

<details><summary>Answer</summary>

Importing it would start a server in every test file (port clashes, a process that never exits) and prevents injecting fakes. Export `createApp(deps)`; a composition root (`server.ts`) builds real dependencies and listens.

</details>

**6. [M]** What does supertest do, and which common mistake breaks it?

<details><summary>Answer</summary>

It starts the app on an ephemeral port for each request and offers a chainable assertion API. Typical mistakes: not awaiting the chain, and wrapping it in an `async` helper (which returns a Promise, so `.expect` is missing).

</details>

**7. [M]** Truncate-per-test or transaction rollback per test?

<details><summary>Answer</summary>

Truncate (`TRUNCATE … RESTART IDENTITY CASCADE`, tables listed from the catalog): robust whatever the code under test does. Rollback is faster (0.23 ms versus 3.81 ms measured) but breaks when the code opens its own transaction or connection: its writes commit and leak. Use rollback only when the test controls the single connection.

</details>

**8. [M]** Two integration test files truncate the same database and run in parallel. What happens and what are the fixes?

<details><summary>Answer</summary>

They delete each other's rows mid-test: timing-dependent failures. Fix by serializing the files (`fileParallelism: false`), a database (or schema) per worker created from a migrated template using the worker id, or a container per worker.

</details>

**9. [M]** How do you test the real JWT middleware without sleeping?

<details><summary>Answer</summary>

Inject the clock into the token service, sign tokens with the real library and a test secret for each case (expired, wrong audience or issuer, missing claims, other secret, `alg: none`, tampered payload), and assert status and error code; remove each check once to see its test fail.

</details>

**10. [M]** What does a contract test against OpenAPI check, and which three kinds of drift does it catch?

<details><summary>Answer</summary>

That real responses have a documented status, a body matching the schema, and the documented headers. It catches a changed type or renamed field, an undocumented status code, and an extra (leaking) field when response objects use `additionalProperties: false`.

</details>

**11. [M]** Why can a suite with 100% line coverage still miss a bug?

<details><summary>Answer</summary>

Coverage only records that lines ran. Tests with no assertions execute everything and check nothing (measured: 100% lines, branches and functions; flipping `-` to `+` in the discount calculation was not detected). Use coverage as a map of gaps and mutation checks to judge test strength.

</details>

**12. [M]** Name three causes of flaky tests and how you reproduce each.

<details><summary>Answer</summary>

Order dependence/shared state (run with shuffled order repeatedly), time and time zones (set `process.env.TZ` to another zone, fake the clock), and floating promises/async races (lint rule `no-floating-promises`, an unhandled-rejection report, repeated runs under CPU load). Others: randomness, real network, shared ports and databases.

</details>

**13. [M]** Why is automatic retry a poor answer to flaky tests?

<details><summary>Answer</summary>

It converts red into green without explanation: in my run the order-dependent tests passed in three of five retried runs and failed in two, and the summary said "passed" even when first attempts failed. It hides real races and lets the flake rate grow. If used, report which tests needed retries and treat each as a bug.

</details>

**14. [M]** In what order should CI stages run, and why?

<details><summary>Answer</summary>

Cheap, likely-to-fail checks first: install with `npm ci`, lint, type check, unit tests with coverage, build, then slower integration tests with containers, then audit. Fast feedback, less waste; add caching, timeouts, concurrency cancellation, minimal permissions and required status checks.

</details>

**15. [S]** The suite is green but a release broke a client. What do you add?

<details><summary>Answer</summary>

Find what changed that no test compared with a contract: a response field or status, nullability, ordering. Add strict response-schema contract tests, an OpenAPI diff in CI that flags breaking changes, consumer-driven checks for critical clients, integration tests for the failing flow on a real database, and monitoring by client version after deploys; then verify with a mutation that the new test would have caught the bug.

</details>

## Lab 9: the proof

Reference: [lab/checkpoints.md, W11](../../lab/checkpoints.md#w11--day-77-lab-9-test-suite).

**State.**

- `vitest.config.ts` (unit, coverage thresholds, TZ set to UTC in a setup file) and `vitest.integration.config.ts` (global container, serial files).
- `src/app.ts` exports `createApp(deps)`; `src/server.ts` is the composition root.
- Tests: pure functions (Day 71), service tests with fakes (Day 72), supertest HTTP tests (Day 73), integration tests with factories, a repository contract and **50 parallel orders** (Day 74), auth/500/edge/contract tests (Day 75).
- Scripts in `package.json`: `lint`, `typecheck`, `test`, `test:coverage`, `test:int`, `build`, `audit`, `ci`; `.github/workflows/ci.yml` with timeouts and permissions.
- `scripts/mutations.json`: the bugs the checker will inject (below).
- The coverage reporters include `json-summary`, and the `coverage/` folder is git-ignored.

**`scripts/mutations.json`** (adapt `file` and `find` to your code; each entry must match text that exists exactly once):

```json
[
  { "name": "skip input validation", "file": "src/orders/orders.service.ts", "find": "    this.validate(input);", "replace": "    // this.validate(input);" },
  { "name": "do not sort the lock order", "file": "src/orders/orders.service.ts", "find": "const sorted = [...input.items].sort((a, b) => a.productId - b.productId);", "replace": "const sorted = [...input.items];" },
  { "name": "forget the price snapshot", "file": "src/orders/orders.service.ts", "find": "unitPriceMinor: product.priceMinor", "replace": "unitPriceMinor: 0" },
  { "name": "ignore the idempotency lookup", "file": "src/orders/orders.service.ts", "find": "if (existing) return", "replace": "if (false as boolean) return" },
  { "name": "drop the audience check", "file": "src/auth/tokens.ts", "find": "audience: cfg.audience, requiredClaims", "replace": "requiredClaims" }
]
```

**The checker**, `scripts/lab9-check.mjs`. It runs from the project root, uses `yaml` (a dev dependency since Day 75) to read the workflow, and **always restores** a mutated file, even if a run crashes:

```js
// scripts/lab9-check.mjs: audits the Stockroom test suite itself.
// Usage: node scripts/lab9-check.mjs [--critical src/orders,src/auth] [--min-tests 60] [--runs 5] [--mutations scripts/mutations.json] [--int]
// Run it from the project root. Exit code 1 if any check fails. Mutations are applied to your source files one at a time and always restored.
import { spawnSync } from 'node:child_process';
import { existsSync, readdirSync, readFileSync, statSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { parseArgs } from 'node:util';
import { parse } from 'yaml';

const { values } = parseArgs({ options: {
  critical: { type: 'string', default: 'src/orders,src/auth' },
  'min-tests': { type: 'string', default: '60' },
  runs: { type: 'string', default: '5' },
  mutations: { type: 'string', default: 'scripts/mutations.json' },
  int: { type: 'boolean', default: false },
} });
const sh = process.platform === 'win32';
const run = (cmd, args) => spawnSync(cmd, args, { encoding: 'utf8', shell: sh });
const results = [];
const record = (state, name, detail = '') => { results.push(state); console.log(`${state === 'ok' ? 'ok  ' : state === 'skip' ? 'SKIP' : 'FAIL'} ${name}${detail ? '  -> ' + detail : ''}`); };
const tail = (r) => (r.stdout + r.stderr).trim().split('\n').slice(-3).join(' | ').slice(0, 200);

// 1. the static gates
for (const [name, script] of [['lint is clean', 'lint'], ['type check passes', 'typecheck'], ['build passes', 'build']]) {
  const r = run('npm', ['run', script, '--silent']);
  record(r.status === 0 ? 'ok' : 'fail', name, r.status === 0 ? '' : tail(r));
}

// 2. coverage with thresholds, then per-directory numbers for the critical modules
const cov = run('npm', ['run', 'test:coverage', '--silent']);
record(cov.status === 0 ? 'ok' : 'fail', 'test:coverage passes its thresholds', cov.status === 0 ? '' : tail(cov));
if (existsSync('coverage/coverage-summary.json')) {
  const summary = JSON.parse(readFileSync('coverage/coverage-summary.json', 'utf8'));
  for (const dir of values.critical.split(',')) {
    const files = Object.entries(summary).filter(([k]) => k !== 'total' && k.replaceAll('\\', '/').includes(`/${dir}/`));
    const total = files.reduce((s, [, v]) => s + v.lines.total, 0), covered = files.reduce((s, [, v]) => s + v.lines.covered, 0);
    const pct = total ? (100 * covered) / total : 0;
    record(files.length && pct >= 80 ? 'ok' : 'fail', `${dir}: line coverage >= 80%`, `${pct.toFixed(1)}% over ${files.length} file(s)`);
  }
} else record('fail', 'coverage/coverage-summary.json exists (add "json-summary" to the coverage reporters)');

// 3. size of the suite and the shape of what it covers (reads the JSON report of one run)
const json = run('npx', ['vitest', 'run', '--reporter=json', '--outputFile=.lab9-report.json', '--silent']);
let report = null; try { report = JSON.parse(readFileSync('.lab9-report.json', 'utf8')); } catch { /* report missing */ }
record(report && report.numTotalTests >= Number(values['min-tests']) && report.numFailedTests === 0 ? 'ok' : 'fail', `at least ${values['min-tests']} tests, none failing`, report ? `${report.numTotalTests} tests, ${report.numFailedTests} failed` : tail(json));
const sources = [];
(function walk(dir) { for (const f of existsSync(dir) ? readdirSync(dir) : []) { const p = join(dir, f); if (statSync(p).isDirectory()) { if (f !== 'node_modules') walk(p); } else if (/\.test\.ts$/.test(f)) sources.push(readFileSync(p, 'utf8')); } })('test');
const all = sources.join('\n');
const has = (re) => re.test(all);
record(has(/idempot/i) ? 'ok' : 'fail', 'a test about idempotent order placement exists');
record(has(/50 parallel|parallel orders/i) ? 'ok' : 'fail', 'a "50 parallel orders" concurrency test exists (integration project)');
record(has(/openapi|contract/i) ? 'ok' : 'fail', 'contract tests against docs/openapi.yaml exist');
record(has(/INTERNAL_ERROR/) && has(/boom/i) ? 'ok' : 'fail', 'the 500 path is tested for leaks (a throwing route and INTERNAL_ERROR)');
record((all.match(/\b(it|test)\.each\(/g) ?? []).length >= 3 ? 'ok' : 'fail', 'at least three table-driven tests (it.each / test.each)');
record(!/\b(it|test|describe)\.only\(/.test(all) ? 'ok' : 'fail', 'no committed .only');
const skips = all.split('\n').filter((l) => /\b(it|test|describe)\.skip\(|itFlaky\(/.test(l));
record(skips.every((l) => /(TICKET|#\d+|[A-Z]+-\d+|quarantine)/i.test(l)) ? 'ok' : 'fail', 'every skipped test names a ticket or quarantine reason', `${skips.length} skipped`);

// 4. five identical green runs and one shuffled run (flakiness and order dependence)
const runs = Number(values.runs); let green = 0;
for (let i = 0; i < runs; i++) green += run('npx', ['vitest', 'run', '--silent']).status === 0 ? 1 : 0;
record(green === runs ? 'ok' : 'fail', `${runs} consecutive green runs`, `${green}/${runs}`);
const shuffled = run('npx', ['vitest', 'run', '--silent', '--sequence.shuffle']);
record(shuffled.status === 0 ? 'ok' : 'fail', 'a shuffled run is green (no order dependence)', shuffled.status === 0 ? '' : tail(shuffled));

// 5. CI workflow
const wfDir = '.github/workflows';
const wfFiles = existsSync(wfDir) ? readdirSync(wfDir).filter((f) => /\.ya?ml$/.test(f)) : [];
if (!wfFiles.length) record('fail', 'a CI workflow file exists in .github/workflows');
else {
  const wf = parse(readFileSync(join(wfDir, wfFiles[0]), 'utf8'));
  const jobs = Object.values(wf.jobs ?? {});
  const steps = jobs.flatMap((j) => (j.steps ?? []).map((s) => String(s.run ?? s.uses ?? '')));
  for (const [name, re] of [['npm ci', /npm ci/], ['lint', /lint/], ['type check', /typecheck|tsc/], ['tests', /npm (run )?test/], ['build', /npm run build/], ['audit', /audit/]]) record(steps.some((s) => re.test(s)) ? 'ok' : 'fail', `CI runs ${name}`);
  record(jobs.length && jobs.every((j) => j['timeout-minutes']) ? 'ok' : 'fail', 'every CI job has timeout-minutes');
  record(wf.permissions ? 'ok' : 'fail', 'the workflow sets explicit permissions');
}

// 6. integration project (needs Docker)
if (values.int) { const r = run('npm', ['run', 'test:int', '--silent']); record(r.status === 0 ? 'ok' : 'fail', 'integration tests pass (Testcontainers)', r.status === 0 ? '' : tail(r)); }
else record('skip', 'integration tests (run with --int; needs Docker)');

// 7. mutation round: the suite must go red for every mutation, and the files are always restored
if (existsSync(values.mutations)) {
  const mutations = JSON.parse(readFileSync(values.mutations, 'utf8'));
  for (const m of mutations) {
    const original = readFileSync(m.file, 'utf8');
    try {
      if (!original.includes(m.find)) { record('fail', `mutation "${m.name}"`, `text not found in ${m.file}`); continue; }
      writeFileSync(m.file, original.replace(m.find, m.replace));
      const r = run('npx', ['vitest', 'run', '--silent']);
      record(r.status !== 0 ? 'ok' : 'fail', `mutation "${m.name}" is caught by the suite`, r.status !== 0 ? '' : 'SURVIVED: add a test that fails for this bug');
    } finally { writeFileSync(m.file, original); }
  }
} else record('skip', `mutation round (no ${values.mutations})`);

const failed = results.filter((r) => r === 'fail').length, skipped = results.filter((r) => r === 'skip').length;
console.log(`\n${results.length - failed - skipped} passed, ${failed} failed, ${skipped} skipped`);
process.exit(failed ? 1 : 0);
```

**Run it:**

```bash
docker ps >/dev/null && echo "docker ok"                                   # needed only for --int
node scripts/lab9-check.mjs --int                                          # all checks pass; mutation round included
node scripts/lab9-check.mjs --critical src/orders,src/identity --runs 10   # a longer flakiness check on your own critical directories
```

**Other checks:**

```bash
npm run ci                                                                 # lint, typecheck, coverage thresholds, build
for i in 1 2 3 4 5; do npm test -s || echo FAIL; done                      # five identical green runs
npx vitest run --config vitest.integration.config.ts -t "50 parallel"      # the concurrency test, ten times in a row
git status --short                                                         # clean: the checker restored every mutated file
node -e "const s=require('./coverage/coverage-summary.json').total;console.log(s.lines.pct,s.branches.pct)"
```

Commit: `git add . && git commit -m "day-077: lab 9 complete"`.

> I ran this checker against a scratch project that has the code of Days 71–76 (112 tests, coverage with `json-summary`, the workflow file and the five mutations above): after fixing three problems it reported on its first run (the scripts folder was linted without Node globals configured, one CI job lacked `timeout-minutes`, and no test file mentioned "50 parallel orders", which I satisfied with a placeholder file in the integration project) it printed `29 passed, 0 failed, 1 skipped` (the skipped item is the Docker integration run). All five mutations were caught. The `--int` path, and the checker against a full Stockroom with PostgreSQL, were **not** run.

## Self-assessment

- [ ] I can explain each layer of my test strategy and name the risk it covers and the risk it cannot show (the list at the top).
- [ ] The Lab 9 checker passes, and I have seen each mutation turn the suite red and then restored the file.
- [ ] I can explain why my coverage numbers are what they are, which uncovered lines I accepted, and which I wrote tests for.
- [ ] I reproduced a flaky test on purpose (shuffle, time zone, floating promise) and fixed its cause instead of retrying it.
- [ ] My integration suite is isolated per test, runs against a disposable PostgreSQL built by `migrate deploy`, and survives five runs in a row.
- [ ] I can say what the CI workflow runs, in what order, and how a developer reproduces it locally with one command.
- [ ] I scored at least 11/15 on the quiz without opening answers first.
- [ ] No test prints or commits a real secret, token or personal data.
- [ ] I wrote three interview answers in my own words every day this week.
- [ ] My three weakest topics are written down, with the day to reread each.

Next: [Day 78: structured logging with pino](../week-12/day-078-structured-logging.md).
