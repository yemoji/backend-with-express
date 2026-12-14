# Day 76: Coverage, flaky tests and a CI pipeline

**Day 76 · Phase 4: Production quality · Week 11 · Level: Mid**

## Goal

By the end of today you can:

- measure **coverage** with V8, set thresholds that fail the build, and say what coverage does and does not prove (a measured example of 100% coverage with zero assertions);
- diagnose and fix **flaky tests**: order dependence, time zones, floating promises, retries that hide bugs; reproduce them on purpose with shuffled order and a changed time zone;
- write a **CI workflow** that runs lint, type check, tests with coverage, build, integration tests and a dependency audit, in a sensible order, with caching and timeouts.

## Recall (10 min)

1. (Day 75) Why is a contract test with `additionalProperties: false` able to catch a data leak?
2. (Day 74) Why do integration test files share one database only if they run serially?
3. (Day 68) What does `npm audit --audit-level=high --omit=dev` return as exit code when a high-severity finding exists?

<details>
<summary>Answers</summary>

1. An extra field in a response (an internal note, a hash) is not described by the schema, so the validator reports it as "not documented"; without the flag the extra field passes unnoticed.
2. Parallel files each truncate and seed the same tables, so they delete each other's rows mid-test; serializing the files (or a database per worker) removes the interference.
3. `1` (non-zero); with a critical-only threshold it would be `0`.

</details>

## Concept (25 min)

> Run today in a scratch project with the same suite built on Days 71–75 (112 tests in 10 files): Vitest 5.1.2 with `@vitest/coverage-v8`, ESLint 10 with `typescript-eslint` 8.75, TypeScript 5.9 and Node 22.20 on Windows. The GitHub Actions workflow below was **parsed** (YAML syntax and structure checked) but **not run** on GitHub; every command in it was run locally.

### Coverage: a map of the code your tests do not touch

**Coverage** measures which parts of the code were executed while the tests ran. The metrics: **lines**/**statements** (was this line run?), **branches** (was each side of an `if`, `?:`, `&&`, `switch` taken?), **functions** (was this function called?). With the V8 provider it comes from the JavaScript engine's own counters, with no instrumentation step.

```bash
npm i -D @vitest/coverage-v8
npx vitest run --coverage
```

My suite produced:

```text
File               | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
All files          |   98.22 |    97.05 |   97.87 |   99.17 |
 src/mailer.ts     |       0 |      100 |       0 |       0 | 1
 src/money.ts      |   88.88 |    89.47 |     100 |     100 | 8,22
 src/http/errors.ts|     100 |     92.3 |     100 |     100 | 12
```

(Files at 100% are hidden by default; `mailer.ts` is 0% because Day 72 replaced it with a mock; the uncovered branches in `money.ts` lines 8 and 22 are the `amount too large` guard and a `Math.sign` case nobody tested.) The reporters you want: `text` for the terminal, `lcov`/`html` for browsing (open `coverage/lcov-report/index.html`), `json-summary` for scripts.

**What coverage proves, and what it does not.** It proves only that a line *ran*. I wrote the worst possible test for a discount function:

```ts
it('runs', () => { applyDiscount(1000, 10); });                      // executes the lines, asserts nothing
it('also runs the error branch', () => { try { applyDiscount(1000, 101); } catch { /* ignored */ } });
```

Coverage report for that file: **lines 100%, branches 100%, functions 100%.** Then I changed `totalMinor - Math.round(…)` to `totalMinor + Math.round(…)`, a bug that charges customers more when they have a discount: **both tests still passed.** Coverage said "fully tested"; the assertions said nothing. That is why Days 71–72 insisted on mutation checks: they measure whether tests *detect* bugs, which coverage cannot. (Tools such as Stryker automate mutation testing; the manual version is "break it, see red".)

How to use coverage well:

- **As a map of gaps**, not a score: read the uncovered lines of important modules and decide whether a test is missing.
- **Thresholds as a floor to prevent decay**: `thresholds: { lines: 85, branches: 80, 'src/orders/**': { lines: 95, branches: 90 } }`. When below, the run fails with an explicit message and a **non-zero exit code** (I set lines to 100: `ERROR: Coverage for lines (99.17%) does not meet global threshold (100%)`, exit code 1). Higher floors for the code that matters (orders, auth, money), lower for glue.
- **Branches over lines**: a line like `a ? b : c` is "covered" by one side; branch coverage shows the other side was never taken.
- **Exclude what is not worth testing**: the composition root (`server.ts`), type-only files (`ports.ts`), generated code. Do not exclude to reach a number.
- **Never write tests to satisfy a number.** A team that mandates 100% gets assertion-free tests (the example above). Ask instead: "which behaviour would I be afraid to change?"

### Flaky tests: causes, reproduction, cures

A **flaky test** passes and fails on the same code. It is worse than a failing test: it teaches the team to ignore red. The common causes, with the minimal fix:

| Cause | Symptom | Fix |
| --- | --- | --- |
| **Order dependence and shared state** (a module-level counter, a shared database row, a mock that was never restored) | passes alone, fails in the full run or in another order | fresh state per test; no assumptions about absolute ids; reset or inject |
| **Time**: current date/time, midnight, month ends, **time zones** | fails at certain hours or on another machine | inject a clock or use fake timers; compare in UTC |
| **Floating promises** (a missing `await`) | passes although the assertion fails later; "unhandled rejection" | `await` everything; lint rule `no-floating-promises` |
| **Real timers and sleeps** | fails under CPU load | fake timers, or wait for a condition (poll with a timeout) |
| **Randomness** and generated ids | fails rarely | a seeded generator or an injected id source |
| **Network and external services** | fails when the service is slow or down | fakes; containers; no real network in tests |
| **Shared resources** (ports, files, the same database) | fails in parallel runs | serial files, a database per worker, unique temp paths |
| **Resource limits** (CI machine is slower, less memory) | timeouts | measure; raise the timeout only after understanding |

I **planted** four of these in a file and ran it. Results:

| Planted flake | How I reproduced it | What happened |
| --- | --- | --- |
| A and B: `expect(newId()).toBe(1)` then `…toBe(2)` against a module-level counter | `vitest run --sequence.shuffle` repeated 12 times | **10 of 12 runs failed** both tests; the 2 passes happened when the shuffled order was A then B. In the default order they always pass: the bug is invisible until the order changes |
| C: the date of `2026-03-01T22:30:00Z` through *local* getters, expected `2026-03-01` | set `process.env.TZ` to `Asia/Tehran` before any `Date` is used | passes in UTC, **fails in Tehran** (local date is the 2nd): green on the CI machine, red for the developer, or the reverse |
| D: `void slowDouble(2).then((v) => expect(v).toBe(5))` (wrong on purpose, not awaited) | default run | the test is reported **passed** (7 of 7) and Vitest adds `Errors 1 error` (an unhandled rejection) that still fails the run: the failure surfaces in the wrong place |

> On the machine where I measured this, `TZ=Asia/Tehran node …` typed in Git Bash on Windows did not reach the Node process (`process.env.TZ` was `undefined`), while assigning `process.env.TZ` inside the process worked. Put `process.env.TZ = 'UTC'` in a Vitest `globalSetup`/setup file to make the whole suite independent of the machine, and reproduce time-zone bugs with an in-process assignment. Verify the behaviour on your platform and shell.

**Retries hide, they do not cure.** Vitest has `--retry=N`. I ran the shuffled file five times with `--retry=3`: in two runs the order-dependent tests failed all three retries (the counter does not reset between attempts), in three runs the final summary said **7 passed** even though the first attempts had failed. A suite that retries until green is a suite that cannot tell you when it got worse. If you allow retries in CI, report **which tests needed them** and treat each as a bug with an owner.

**A policy that works:** (1) reproduce locally with shuffle, repetition (a shell loop, or the `repeats` test option), different time zones and CPU stress; (2) find the shared state, the clock, the missing `await`; (3) fix the cause; (4) if it cannot be fixed today, **quarantine** it (skip with a ticket and a deadline, never silently delete or retry forever); (5) track the flake rate; (6) run the suite shuffled in CI from time to time to catch order dependence early.

The fixed versions: A and B compare relative ids (`b === a + 1`) and never assume an absolute start; C asks for the UTC day explicitly (`toISOString().slice(0, 10)`); D awaits the promise (`expect(await slowDouble(2)).toBe(4)`). All passed in every time zone and in shuffled order.

### Continuous integration

**CI** runs your checks automatically on every push and pull request, on a clean machine, so "works on my machine" stops being an argument. The goals: fast feedback, reproducibility, and a merge gate. A sound order puts the **cheap, likely-to-fail checks first**:

```text
install (npm ci)  ->  lint  ->  type check  ->  unit tests (+ coverage)  ->  build  ->  integration tests (Docker)  ->  audit
        |                |            |                 |                      |                    |
     seconds          seconds      seconds           seconds              seconds             a minute or two
```

Measured locally in the scratch project (each number includes about a second of `npm` start-up): lint 1.5 s, type check 1.9 s, tests 1.6 s, build 1.6 s, audit 1.5 s. If the first stages are that fast, there is no reason not to run them on every push.

Practical points:

- **`npm ci`** installs exactly the lockfile and fails if `package.json` disagrees (Day 68). Cache the npm download cache (`setup-node` with `cache: npm`), not `node_modules`.
- **Pin the Node version** to what you deploy (this repository's Dockerfile uses Node 24; the course targets 22+), and keep the lockfile committed.
- **A matrix** (several Node versions or operating systems) multiplies time; use one version unless you support several.
- **`timeout-minutes`** on every job so a hung test cannot burn hours; **`concurrency` with cancel-in-progress** so a new push cancels the old run; **`permissions: contents: read`** (least privilege for the token).
- **Required checks and branch protection**: CI is advice until the main branch refuses merges without it.
- **Secrets** are never printed or available to pull requests from forks; the integration job needs none because Testcontainers creates the database.
- **Artifacts**: upload the coverage report so a failing threshold can be inspected.
- **Fail loudly**: the integration job runs only if the fast job passed (`needs`), the audit job reports without blocking only because of a documented exception (below).

Three things my local runs of the pipeline found, all worth knowing (the third came from Day 77's checker: my own workflow's `audit` job had no `timeout-minutes`):

1. **ESLint's default `no-unused-vars` flagged exactly one error in the whole code base:** the unused `_next` parameter of the Express error handler (`src/http/errors.ts`, `(err, req, res, _next)`). Express identifies error middleware by its **four-argument signature**, so the parameter is required even though unused. The cure is configuration, not deleting it: `'@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }]`. (This repository's `eslint.config.js` already has that rule.)
2. **A peer-dependency conflict:** `typescript-eslint` 8.75 declares `typescript >=4.8.4 <6.1.0`, so installing the newest TypeScript (7.0.2, which Day 71 used for the tests alone) next to it fails with `ERESOLVE`. Pin TypeScript to a version your lint tooling supports (I used 5.9; this repository uses `^5.7.3`). CI is where such mismatches are discovered, so run `npm ci` with the real lockfile there.

3. **Plain scripts need their own lint treatment.** `scripts/*.mjs` use Node globals (`process`, `require` in `.cjs` files), which the default config reports as `no-undef`; either ignore `scripts/**` (as above) or add a block with `globals`.

And one finding from Day 68 that CI makes visible: `npm audit --audit-level=high --omit=dev` returns **exit code 1** for the Zod advisory. Do not delete the audit step to get green. Either gate on `critical` for now, or keep the high gate and mark the job `continue-on-error` with a comment naming the decision and its date, so the finding stays visible in every run until Zod is upgraded.

> Verify: the current major versions of `actions/checkout`, `actions/setup-node` and `actions/upload-artifact` (the workflow uses `v4`), and the Docker availability of your CI runners for Testcontainers.

## Code (20 min)

### Coverage configuration

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'node',
    include: ['test/**/*.test.ts', 'src/**/*.test.ts'],
    exclude: ['**/*.int.test.ts', '**/node_modules/**'],
    restoreMocks: true,
    setupFiles: ['test/support/setup.ts'],                // sets process.env.TZ = 'UTC' before anything uses Date
    coverage: {
      provider: 'v8',
      include: ['src/**/*.ts'],
      exclude: ['src/server.ts', 'src/**/ports.ts'],      // the composition root and type-only files
      reporter: ['text', 'json-summary', 'lcov'],
      thresholds: { lines: 85, branches: 80, functions: 85, 'src/orders/**': { lines: 95, branches: 90 } },
    },
  },
});
```

```ts
// test/support/setup.ts
process.env.TZ = 'UTC';
```

```json
{ "scripts": {
  "lint": "eslint .",
  "typecheck": "tsc --noEmit",
  "test": "vitest run",
  "test:coverage": "vitest run --coverage",
  "test:int": "vitest run --config vitest.integration.config.ts",
  "build": "tsc -p tsconfig.build.json",
  "audit": "npm audit --audit-level=high --omit=dev",
  "ci": "npm run lint && npm run typecheck && npm run test:coverage && npm run build"
} }
```

`npm run ci` runs locally exactly what the fast CI job runs, so a developer can reproduce a red build in one command.

### ESLint flat config

```js
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';

export default tseslint.config(
  { ignores: ['dist/**', 'coverage/**', 'scripts/**'] },      // plain .mjs tools use Node globals; lint them with their own config if you want
  js.configs.recommended,
  ...tseslint.configs.recommended,
  { rules: { '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_', varsIgnorePattern: '^_' }] } },
);
```

To catch floating promises (the planted flake D) enable the type-aware rule: `tseslint.configs.recommendedTypeChecked` with `languageOptions: { parserOptions: { projectService: true } }`, which turns `@typescript-eslint/no-floating-promises` on. It is slower (it needs the type checker); use it in CI and the editor.

### The workflow

```yaml
# .github/workflows/ci.yml
name: ci

on:
  push:
    branches: [main]
  pull_request:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  check:
    name: lint, types, unit tests, build
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test:coverage
      - run: npm run build
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage
          path: coverage/
          retention-days: 7

  integration:
    name: integration tests (PostgreSQL in Docker)
    needs: check
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run test:int            # Testcontainers starts postgres:17 through the runner's Docker

  audit:
    name: dependency audit
    runs-on: ubuntu-latest
    timeout-minutes: 10
    continue-on-error: true               # a recorded exception until the Zod 4 decision date (Day 68); remove when fixed
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm audit --audit-level=high --omit=dev
```

### The same idea in this repository's Azure Pipelines

The repository deploys with `azure-pipelines.yml` (stages `Build` and `Deploy`). The checks would be a new first stage that the others depend on:

```yaml
- stage: Test
  displayName: Lint, types, tests
  jobs:
  - job: Test
    pool: { name: default }
    steps:
    - script: npm ci
    - script: npm run lint
    - script: npm run typecheck
    - script: npm run test:coverage
- stage: Build
  dependsOn: Test            # no image is built (or deployed) from a red commit
```

(Not run; the agent pool and registry settings of that file are specific to its environment.)

## Build (20 min)

**Goal:** coverage with thresholds, a deflaked suite, lint and type check clean, and a CI workflow file whose steps you have run locally.

**Steps**

1. Add `@vitest/coverage-v8`, the `coverage` block and `test/support/setup.ts` (TZ UTC). Run `npm run test:coverage`; open the HTML report; list the three least-covered files in `notes/day-076.md` and decide for each: test it, exclude it (with a reason), or accept.
2. Set thresholds just under your current numbers (a floor), and higher ones for `src/orders/**` and your auth code. Prove the gate works: raise one threshold above the current value and check the exit code is `1`; restore it.
3. **The assertion-free experiment.** Write `applyDiscount`, the two assertion-free tests, and show the coverage of that file is 100%; mutate `-` to `+`, show the tests still pass; then write real tests (`1000, 10 -> 900`, `0 -> 1000`, `100 -> 0`, rounding of `999, 15`) and show the mutation is now caught.
4. **Plant and cure the flakes.** Add the planted file (A/B counter, C time zone, D floating promise). Reproduce A/B with `--sequence.shuffle` in a loop of 12 and count failures; reproduce C by assigning `process.env.TZ`; observe D's "passed plus unhandled error". Fix each, then run the file shuffled 20 times in a loop with `TEST_TZ` set to three zones (UTC, Asia/Tehran, America/New_York): zero failures.
5. Run the shuffled **whole suite** 10 times (`vitest run --sequence.shuffle`). Fix any order dependence that appears in your Day 71–75 tests; record what you found.
6. Run `npm run lint` and fix everything, adding the `argsIgnorePattern` rule rather than renaming parameters away. Enable `no-floating-promises` through `recommendedTypeChecked` and fix what it finds.
7. Add the `ci` script, then write `.github/workflows/ci.yml` as above. Validate that it parses (`node -e "require('yaml').parse(require('fs').readFileSync('.github/workflows/ci.yml','utf8'))"`) and run every step locally in order. Record each step's time.
8. Decide the audit policy for the Zod finding (Day 68) and write it as a comment in the workflow: gate level, `continue-on-error` or not, the decision date.
9. Write `docs/ci.md` (one page): the order of stages and why, what is required for merge, how to reproduce CI locally, how flakes are handled (quarantine rule, owner, deadline).
10. Bonus: implement a "quarantine" helper (`itFlaky(name, ticket, fn)`) that skips the test unless `RUN_QUARANTINED=1` and prints the ticket, so skipped tests stay visible in the output.

**Acceptance criteria**

```bash
npm run ci                                          # lint, types, tests with coverage thresholds, build: all pass
npx vitest run --coverage --coverage.thresholds.lines=100 ; echo "exit $?"        # exit 1 and a clear threshold message
for i in $(seq 1 10); do npx vitest run --sequence.shuffle --silent || echo "FAIL $i"; done   # ten shuffled runs, no failures
test -f .github/workflows/ci.yml && node -e "const {parse}=require('yaml');const w=parse(require('fs').readFileSync('.github/workflows/ci.yml','utf8'));console.log(Object.keys(w.jobs).join(','))"   # check,integration,audit
grep -c "timeout-minutes" .github/workflows/ci.yml  # every job has a timeout
```

<details>
<summary>Solution notes</summary>

- **Where to set `TZ`.** Node picks up assignments to `process.env.TZ` at run time (I changed it three times inside one process and `getTimezoneOffset()` followed each change: 0, -210, 300), so a setup file works; set it once, before the tests, so that no test depends on a mid-run change.
- **Why `restoreMocks` and a shuffled run catch different things.** `restoreMocks` resets spies; shuffling reveals state that lives in modules (counters, caches, singletons) and in the database. Fix module state by exporting a `resetForTests()` or, better, by not keeping state in modules.
- **Coverage of `src/orders/**` at 95%.** The uncovered 5% should be unreachable defensive branches; if they are not, write the test.
- **A floating-promise lint rule** is the cheapest guard against flake D; the type-aware rules need `parserOptions.projectService`.
- **Do not cache `node_modules`.** Cache the npm download cache; `npm ci` removes and recreates `node_modules` anyway.
- **`concurrency` and deploys.** For a deployment workflow, use `cancel-in-progress: false` so a running deploy is not interrupted halfway; the CI workflow can cancel safely.
- **Why `permissions: contents: read`.** A compromised dependency in a CI step then cannot push to the repository with the default token.
- **Flake rate** = reruns with a different result divided by runs, per test. Even a crude count from CI logs identifies the worst offenders.

</details>

## Pitfalls

- **Chasing a coverage number**, writing assertion-free tests, or excluding files to look green.
- **Measuring only lines**, missing untaken branches.
- **Coverage thresholds set once and never raised**, or so high that people game them.
- **`--retry` as a cure**: tests pass in CI that fail in isolation; real bugs hide.
- **Ignoring flaky tests** ("just re-run") until nobody trusts the suite; deleting them without understanding.
- **Time zone and locale assumptions** (local date getters, `toLocaleString`) in tests and code.
- **Floating promises** in tests and in code; no lint rule to catch them.
- **Order dependence** hidden by always running in the same order.
- **A CI pipeline that is slow** (everything serial, no cache) so developers push without waiting; or one that runs the slowest checks first.
- **`npm install` instead of `npm ci`** in CI, or no committed lockfile.
- **No `timeout-minutes`**, so a hung integration test blocks the runner for hours.
- **CI that is not a required check**: red builds merged anyway.
- **Different commands in CI and locally**, so nobody can reproduce a failure; provide one `npm run ci`.
- **Deploying from a pipeline with no test stage** (a build that only compiles).

## Interview corner

**1. [J] What is code coverage and what are its limits?**
The percentage of lines, branches, statements or functions executed while the tests run. It shows what is *not* tested, but a line being executed says nothing about whether anything was asserted: a test with no assertions can give 100%.
*Follow-up: how would you measure test quality instead?* Mutation testing (do the tests fail when the code is broken?) and code review of the behaviours covered.

**2. [M] What coverage target would you set and how do you enforce it?**
Not a universal number: a floor that prevents decay (for example 80% lines and branches overall), higher on critical modules (orders, auth, money), enforced by thresholds that fail the build; plus review of uncovered lines in pull requests. The aim is risk coverage, not a percentage.
*Follow-up: why branches?* One side of an `if` can be unexecuted while the line is "covered".

**3. [M] What is a flaky test and how do you deal with it?**
A test that sometimes fails without a code change. Reproduce (repetition, shuffled order, different time zone, CPU stress), find the cause (shared state, time, randomness, async races, external dependencies), fix it, or quarantine it with an owner and deadline; track flake rates; do not rely on automatic retries.
*Follow-up: why are retries dangerous?* They turn red into green without explanation, hiding real race conditions and making the suite untrustworthy.

**4. [M] Give three common causes of flaky tests in Node services.**
Shared state or order dependence (module singletons, shared databases), time (clock, time zones, sleeps), and async problems (missing `await`, unhandled promises, racing timers); also real network, random data, and parallel tests sharing ports or files.
*Follow-up: how do you find order dependence?* Run with shuffled order repeatedly.

**5. [M] What does a good CI pipeline for a Node API contain?**
Install with `npm ci`, lint, type check, unit tests with coverage thresholds, build, integration tests against a real database (containers), dependency and secret scanning, caching, timeouts, concurrency control, and branch protection that requires it; fast checks first, slower ones after; one command to reproduce locally.
*Follow-up: where do deploys fit?* Only after the checks pass on the main branch, as a separate, protected stage.

**6. [M] Why use `npm ci` in CI instead of `npm install`?**
It installs exactly what the lockfile specifies, deletes `node_modules` first, and fails if `package.json` and the lockfile disagree, so builds are reproducible and cannot silently change dependencies.
*Follow-up: what do you cache?* The npm download cache, not `node_modules`.

**7. [S] The test suite takes 25 minutes and fails randomly about one run in five. How do you fix it?**
First measure: per-test and per-file durations, failure frequency per test, where CI spends time (install, containers, tests). Run the suite shuffled and repeated to find order and state problems; fix or quarantine the worst flakes with owners; parallelize safely (database per worker); move work down the pyramid (unit instead of integration); cache dependencies and Docker images; split jobs so fast checks fail first; add dashboards for flake rate and duration. Define a rule that new flakes block merges.
*Follow-up: how do you know it improved?* Track median duration and flake rate over time.

## In a real codebase

This repository has the pieces of a CI pipeline, split across two places, and no test stage. The root [package.json](../../../../package.json) defines `build` (`tsc -p tsconfig.json`) and `lint` (`eslint .`) scripts but no `test` and no `typecheck` script, and [azure-pipelines.yml](../../../../azure-pipelines.yml) has a `Build` stage (a Docker image build and push) and a `Deploy` stage (SSH, `docker compose pull && up -d`) that runs on every push to `main`. Where the checks happen today is the [Dockerfile](../../../../Dockerfile): its `build` stage runs `npx prisma generate` and `npm run build`, so a type error fails the image build (type checking is, in effect, the only gate), while linting is not run anywhere in the pipeline. The ESLint configuration in [eslint.config.js](../../../../eslint.config.js) already contains the rule found today (`argsIgnorePattern: '^_'`, which is what lets Express error handlers keep their unused `_next`), plus `eslint-config-prettier`. The cheapest improvement is exactly the `Test` stage sketched above: `npm ci`, `npm run lint`, a `typecheck` script (`tsc --noEmit`) and, once tests exist, `npm test`, with `Build` depending on it. Note the Node versions: the image uses Node 24 (`NODE_VERSION=24.22.1`), so CI should run the same major version as the image it protects, whatever the course's "22 or later" says.

On coverage and flakiness the repository offers an unusual case study. Its regression harness, [scripts/perf-golden.ts](../../../../scripts/perf-golden.ts), is a golden-file comparison that freezes `new Date()` because "the freshness verdict in `meta` depends on the current time", which is exactly the time-dependence flake class of today's table, handled the right way (control the clock) in a tool that is not a test runner. And `analytics-metrics.ts` is the sort of module where branch coverage would be informative: its helpers return `null` on missing data in many places (CLAUDE.md §12: "'No data' is `null`, never `0`"), so every `null` branch is a documented behaviour that a branch-coverage report would show as tested or untested at a glance.

## Further reading

- Vitest documentation, "Coverage" (providers, thresholds, reporters) and "Sequence" (`shuffle`, `seed`): https://vitest.dev/guide/coverage.html
- Martin Fowler, "Eradicating Non-Determinism in Tests": https://martinfowler.com/articles/nonDeterminism.html
- Google Testing Blog, "Flaky Tests at Google and How We Mitigate Them": https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html
- GitHub Actions documentation, workflow syntax (`concurrency`, `permissions`, `needs`): https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions
- typescript-eslint documentation, `no-floating-promises` and typed linting: https://typescript-eslint.io/rules/no-floating-promises/
- Stryker Mutator (mutation testing): https://stryker-mutator.io/

Next: [Day 77: review and Lab 9](day-077-review-lab-9.md)
