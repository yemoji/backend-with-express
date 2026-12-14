# Day 71: The test pyramid for APIs and Vitest with TypeScript and ESM

**Day 71 · Phase 4: Production quality · Week 11 · Level: Mid**

## Goal

By the end of today you can:

- explain what each layer of an API test strategy (unit, integration, contract, end-to-end) is for, what it costs, and why most tests belong near the bottom;
- set up **Vitest** in a strict TypeScript ESM project, write readable tests (arrange, act, assert), and use table-driven tests, fake timers and an injected clock;
- say what a test must be (deterministic, isolated, fast, able to fail), and prove that yours can fail by breaking the code on purpose.

## Recall (10 min)

1. (Day 9) What does `decodeCursor` return for malformed input, and why does it not throw?
2. (Day 6) With `"type": "module"` and `moduleResolution: NodeNext`, which file extension must a relative import of `./money.ts` carry in the source, and why?
3. (Day 36) Why is money stored as an integer number of minor units and not as a floating-point number?

<details>
<summary>Answers</summary>

1. `undefined`: a cursor comes from a client, so a bad one is an expected input error, not a programmer error; the caller turns it into a `400`/`422`.
2. `./money.js`. TypeScript does not rewrite import specifiers, and Node resolves the path that exists at run time, so you write the extension of the *output* file; the compiler maps `.js` to `money.ts`.
3. Binary floating point cannot represent most decimal fractions (`0.1 + 0.2 = 0.30000000000000004`); integers in minor units add and compare exactly.

</details>

## Concept (25 min)

> Everything numbered below was run today: Vitest 5.1.2, TypeScript 7.0.2 and Node 22.20 on Windows, in a scratch project with the same strict settings as Stockroom. Jest is described from its documentation and was not run.

### Why automated tests

A test is an executable claim about behaviour. A suite of them lets you change code and learn within seconds whether something that used to work broke. For a back-end service the payoff is largest where mistakes are expensive and silent: money arithmetic, authorization rules, concurrency, serialization, and everything you were afraid to touch last month. Tests also document the contract of a module better than a comment, because they cannot go out of date without turning red.

Tests are **not** proof of correctness, and "100% coverage" is not a goal (Day 76). A good suite is one where the failures point at real problems and a real bug is likely to turn *something* red.

### The pyramid for an API

```text
            /\            few: end-to-end (real HTTP, real database, real deploy)   slow, broad, brittle
           /  \
          /----\          some: contract tests (the API matches openapi.yaml)
         /      \
        /--------\        more: integration tests (HTTP -> app -> real database, via supertest)
       /          \
      /------------\      most: unit tests (pure functions, services with fake collaborators)   fast, narrow, precise
```

| Layer | What it runs | What it proves | Speed | Typical failures it finds |
| --- | --- | --- | --- | --- |
| **Unit** | one function or class, collaborators replaced | the logic of a rule: `allocate(100, 3)`, "expired at the boundary", order total with a discount | microseconds to milliseconds | wrong arithmetic, off-by-one, missing branch |
| **Integration** | your app with its real wiring and a real PostgreSQL (and Redis) | the pieces fit: routes, validation, SQL, transactions, error mapping | tens to hundreds of ms per test | wrong SQL, missing constraint, wrong status code, middleware order |
| **Contract** | responses compared with the OpenAPI document | the API still promises what the documentation says | like integration | renamed field, changed type, undocumented status |
| **End-to-end** | the deployed system through its public interface | the whole path works in an environment | seconds | configuration, networking, deployment mistakes |

Two alternative shapes are worth knowing by name. The **testing trophy** argues for fewer unit tests and more integration tests, because integration tests catch more real bugs per test; the **honeycomb** (common for microservices) emphasizes integration and contract tests between services. They agree on the principle: *test each risk at the cheapest level that can actually show it*. Money arithmetic is cheap to test as a unit; "the order transaction never oversells" can only be tested against a real database with real concurrency (Lab 5 already did that with a script, and Day 74 makes it a test).

**Cost grows with scope.** A unit test failure points at one function. An end-to-end failure says "something in the system" and may be a flaky network. Slow tests are run less often and are eventually ignored, so the base of the pyramid must stay large and fast: the target for the unit layer is the whole suite in a few seconds, and for the integration layer a minute or two.

### The anatomy of a good test

**Arrange, act, assert** (AAA): set up the inputs, call the unit under test, check one behaviour.

```ts
it('splits an amount so the shares add up exactly', () => {
  const shares = allocate(100, 3);                       // act
  expect(shares).toEqual([34, 33, 33]);                  // assert the behaviour
  expect(shares.reduce((a, b) => a + b, 0)).toBe(100);   // ... and the invariant
});
```

Properties of a useful test (the old mnemonic is **FIRST**: fast, isolated, repeatable, self-validating, timely):

- **Deterministic.** The same input always gives the same result. The usual sources of non-determinism are the clock, random numbers and ids, the network, the order of tests, shared state and timing. You remove each by **injecting** it (a `Clock`, an id generator) or **faking** it (fake timers), never by sleeping and hoping.
- **Isolated.** A test does not depend on another test having run first, and does not leave state behind. Tests must pass in any order and in parallel.
- **Able to fail.** A test that cannot fail is worthless. After writing one, break the code on purpose and watch it go red (I did this below).
- **Named for the behaviour**, not the method: `'rejects amounts with three decimals'`, not `'test parseMoney 2'`.
- **One reason to fail.** Several asserts are fine if they check one behaviour; a test that checks five unrelated things gives a vague failure.
- **No logic in tests** (no loops that compute the expected value with the same algorithm as the code): the expected value is written down as a literal.
- **Test behaviour, not implementation.** If renaming a private function breaks a test, the test knows too much.

**Test doubles**, the vocabulary (Day 72 uses them): a **dummy** fills a parameter; a **stub** returns canned answers; a **spy** records how it was called; a **mock** is a spy with expectations; a **fake** is a working lightweight implementation (an in-memory repository). Prefer fakes and real objects over heavy mocking: tests coupled to call sequences break whenever you refactor.

### Vitest: what it is and what it does not do

**Vitest** is a test runner built on the Vite toolchain. It understands TypeScript and ES modules without configuration, runs test files in parallel workers, offers a Jest-like API (`describe`, `it`, `expect`, `vi`), and has a watch mode that re-runs affected tests. The facts that matter in practice, all measured:

| Fact | Measurement |
| --- | --- |
| Speed | 24 tests in 3 files: `Duration 210ms` in total |
| It **does not typecheck** | a test calling `parseMoney(12)` (a number for a `string` parameter) ran, and failed at run time with `TypeError: text.trim is not a function`; `tsc --noEmit` reported `error TS2345: Argument of type 'number' is not assignable to parameter of type 'string'`. Run both in CI (Day 76) |
| ESM imports | `import { parseMoney } from '../src/money.js'` works and resolves to `money.ts`. With `.ts` in the specifier, `tsc` complains (`TS5097`) unless `allowImportingTsExtensions` is on, so use `.js` in source |
| Filtering | `vitest run -t "allocate"` ran 3 tests and skipped 21 |
| Alternatives | Node's built-in runner (`node --test`) ran one TypeScript test file with type stripping in about 95 ms, with no dependency; it is capable but has fewer conveniences (watch UI, snapshot ergonomics, module mocking). Jest is the incumbent; with native ESM and TypeScript it needs extra configuration (a transform or the `--experimental-vm-modules` flag) |

> Verify: the exact Jest ESM/TypeScript configuration requirements for your Jest version; this lesson ran only Vitest and `node --test`.

Configuration used throughout the course:

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    environment: 'node',
    include: ['test/**/*.test.ts', 'src/**/*.test.ts'],
    globals: false,        // import { describe, it, expect } explicitly: no hidden globals, no type pollution
    restoreMocks: true,    // spies and mocks are reset between tests
  },
});
```

`globals: false` keeps `describe`/`it` imports explicit, so the type checker and the reader both know where they come from. Keep tests in `test/` (mirroring `src/`) and exclude them from the production build (`tsconfig.build.json` includes only `src`), while the editor and the `typecheck` script include both.

### Table-driven tests, fake timers and an injected clock

`test.each` runs one test body over a table; failures name the failing row (`rejects "1.234"`). Use it for pure functions with many cases.

For time, prefer **injection**: `isExpired(expiresAt, clock)` takes a `Clock` with `now()`, so a test passes `{ now: () => new Date('2026-01-01T00:10:00Z') }` and checks the boundary exactly. Where the code under test calls `new Date()` or `setTimeout` directly, **fake timers** (`vi.useFakeTimers()`, `vi.setSystemTime(...)`, `vi.advanceTimersByTime(ms)`) control the clock; always restore real timers in `afterEach`. Both approaches ran green below, and with fake timers advancing 15 minutes took no real time.

## Code (20 min)

### Project setup (Stockroom)

```bash
npm i -D vitest typescript @types/node
```

```json
{ "scripts": { "test": "vitest run", "test:watch": "vitest", "typecheck": "tsc --noEmit" } }
```

`tsconfig.json` (strict, as in the lab since Day 6) plus `"include": ["src", "test", "vitest.config.ts"]`. Installed in my scratch project: Vitest 5.1.2 and TypeScript 7.0.2.

### Pure functions under test

```ts
// src/money.ts
export function parseMoney(text: string): number {
  const m = /^(-?)(\d+)(?:\.(\d{1,2}))?$/.exec(text.trim());
  if (!m) throw new RangeError(`not a money amount: ${JSON.stringify(text)}`);
  const cents = Number(m[2]) * 100 + Number((m[3] ?? '').padEnd(2, '0'));
  if (!Number.isSafeInteger(cents)) throw new RangeError('amount too large');
  return m[1] === '-' ? -cents : cents;
}

export function formatMoney(minor: number): string {
  if (!Number.isInteger(minor)) throw new TypeError('minor units must be an integer');
  const sign = minor < 0 ? '-' : '';
  const abs = Math.abs(minor);
  return `${sign}${Math.floor(abs / 100)}.${String(abs % 100).padStart(2, '0')}`;
}

/** Split `total` into `parts` shares that add up exactly. */
export function allocate(total: number, parts: number): number[] {
  if (!Number.isInteger(total) || !Number.isInteger(parts) || parts < 1) throw new RangeError('bad arguments');
  const base = Math.trunc(total / parts), rest = total - base * parts;
  return Array.from({ length: parts }, (_, i) => base + (i < Math.abs(rest) ? Math.sign(rest) : 0));
}
```

```ts
// src/session-clock.ts
export interface Clock { now(): Date }
export const systemClock: Clock = { now: () => new Date() };

export function isExpired(expiresAt: Date, clock: Clock = systemClock): boolean {
  return clock.now().getTime() >= expiresAt.getTime();           // expired AT the instant, not after it
}
export function nextExpiry(lastUsed: Date, ttlMs: number): Date { return new Date(lastUsed.getTime() + ttlMs); }
```

(`encodeCursor`/`decodeCursor` are Day 9's `src/encoding.ts`.)

### The tests

```ts
// test/money.test.ts
import { describe, expect, it, test } from 'vitest';
import { allocate, formatMoney, parseMoney } from '../src/money.js';

describe('parseMoney', () => {
  it('parses whole and fractional amounts into minor units', () => {
    expect(parseMoney('12.34')).toBe(1234);
    expect(parseMoney('12.3')).toBe(1230);
    expect(parseMoney('12')).toBe(1200);
    expect(parseMoney('-0.05')).toBe(-5);
  });

  it('is exact where floating point is not', () => {
    expect(0.1 + 0.2).not.toBe(0.3);                  // documents why we avoid floats
    expect(parseMoney('0.10') + parseMoney('0.20')).toBe(parseMoney('0.30'));
  });

  test.each(['', 'abc', '1.234', '1,50', '--1', '1e3'])('rejects %j', (bad) => {
    expect(() => parseMoney(bad)).toThrow(RangeError);
  });
});

describe('formatMoney', () => {
  test.each([[0, '0.00'], [5, '0.05'], [1234, '12.34'], [-5, '-0.05'], [100000, '1000.00']])('%i -> %s', (minor, text) => {
    expect(formatMoney(minor)).toBe(text);
  });
  it('refuses non-integers', () => expect(() => formatMoney(1.5)).toThrow(TypeError));
  it('round-trips', () => { for (const minor of [-999, -1, 0, 1, 99, 100, 123456]) expect(parseMoney(formatMoney(minor))).toBe(minor); });
});

describe('allocate', () => {
  it('shares add up exactly', () => {
    const shares = allocate(100, 3);
    expect(shares).toEqual([34, 33, 33]);
    expect(shares.reduce((a, b) => a + b, 0)).toBe(100);
  });
  it('handles negative totals', () => expect(allocate(-100, 3)).toEqual([-34, -33, -33]));
  it('property: the sum is always the total', () => {
    for (let total = -250; total <= 250; total += 7) for (let parts = 1; parts <= 9; parts++) {
      expect(allocate(total, parts).reduce((a, b) => a + b, 0)).toBe(total);
    }
  });
});
```

```ts
// test/cursor.test.ts
import { describe, expect, it } from 'vitest';
import { decodeCursor, encodeCursor } from '../src/encoding.js';

describe('cursor encoding', () => {
  it('round-trips objects, including non-ASCII text', () => {
    const value = { id: 42, name: 'قفسه', at: '2026-01-02T03:04:05Z' };
    expect(decodeCursor<typeof value>(encodeCursor(value))).toEqual(value);
  });
  it('is URL-safe', () => expect(encodeCursor({ a: '??>>' })).toMatch(/^[A-Za-z0-9_-]+$/));
  it('returns undefined, never throws, for text that is not base64url JSON', () => {
    for (const bad of ['', '%%%', 'bm90LWpzb24']) expect(decodeCursor(bad)).toBeUndefined();
  });
  it("decodes ANY valid JSON: checking the shape is the caller's job (Day 30)", () => {
    expect(decodeCursor('e30')).toEqual({});               // "e30" is the base64url of "{}"
    expect(decodeCursor(encodeCursor(null))).toBeNull();
  });
});
```

```ts
// test/clock.test.ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { isExpired, nextExpiry } from '../src/session-clock.js';

describe('isExpired with an injected clock', () => {
  const expiresAt = new Date('2026-01-01T00:10:00Z');
  it('is false before and true at or after the instant', () => {
    expect(isExpired(expiresAt, { now: () => new Date('2026-01-01T00:09:59.999Z') })).toBe(false);
    expect(isExpired(expiresAt, { now: () => new Date('2026-01-01T00:10:00.000Z') })).toBe(true);
  });
});

describe('isExpired with fake timers', () => {
  beforeEach(() => { vi.useFakeTimers(); vi.setSystemTime(new Date('2026-01-01T00:00:00Z')); });
  afterEach(() => { vi.useRealTimers(); });
  it('follows the faked system time', () => {
    const exp = nextExpiry(new Date(), 15 * 60_000);
    expect(isExpired(exp)).toBe(false);
    vi.advanceTimersByTime(15 * 60_000);
    expect(isExpired(exp)).toBe(true);
  });
});
```

All 24 tests passed. The first draft of the cursor test **failed**, and the failure is instructive: I had listed `'e30'` among "garbage" inputs, but it is valid base64url for `{}`, so `decodeCursor('e30')` returns `{}`, not `undefined`. The *test* was wrong, not the function: its contract is "returns `undefined` when the text cannot be decoded as JSON", and checking that the value has the right shape belongs to the caller (Day 30 validates `payload.s` and the types). The fix was to move `'e30'` into a test that documents this boundary. When a test fails, decide first which side holds the wrong assumption.

**Proving a test can fail.** I changed `i < Math.abs(rest)` to `i < Math.abs(rest) - 1` in `allocate`: three tests went red (`shares add up exactly`, `handles negative totals`, `property: the sum is always the total`). I reverted the change. This is a small hand-made *mutation test*; tools exist that automate it (Stryker), but the habit of "break it and watch it fail" is the part that matters.

## Build (20 min)

**Goal:** Stockroom has a working Vitest setup with fast tests for its pure logic, a typecheck script, and a written test strategy.

**Steps**

1. Install Vitest, add `vitest.config.ts`, the `test`, `test:watch` and `typecheck` scripts, and a `tsconfig.build.json` that includes only `src`. Run `npm test` on an empty `test/` folder and read the "No test files found" message.
2. Create `src/money.ts` (the three functions above; if Stockroom already has money helpers from Day 36, move them here) and write `test/money.test.ts` with at least 20 cases, including `Number.MAX_SAFE_INTEGER` boundaries for `parseMoney`.
3. Write `test/cursor.test.ts` for Day 9's `encodeCursor`/`decodeCursor`, including one case with Persian text and one with tampered text.
4. Add `src/session-clock.ts` and tests with both an injected clock and fake timers. Add a third test that shows what happens if you forget `vi.useRealTimers()` (put it in a `describe` run before another file's test and observe, or reason about it in `notes/day-071.md`).
5. Write tests for two more pure functions that already exist in your project (for example the keyset-pagination token builder, the CSV field escaper `csvField` from Day 55, or a Zod schema via `safeParse`). Use `test.each` at least twice.
6. **Break the code on purpose.** For each of your three test files, introduce one small bug, confirm at least one test fails with a readable message, and revert. Record the three mutations and the failing test names in `notes/day-071.md`.
7. Run `npx tsc --noEmit` and then deliberately pass a wrong argument type in a test to see that Vitest runs it and `tsc` rejects it; remove the line.
8. Write `docs/testing-strategy.md` (one page): for each Stockroom risk (money arithmetic, authorization, order placement concurrency, webhook idempotency, cache invalidation, CSV output), name the cheapest layer that can show the failure and the tool you will use. Use the pyramid table as the template.
9. Time the suite (`npm test`); the target is under 2 seconds so far.

**Acceptance criteria**

```bash
npm test                         # all green; at least 30 tests across at least 4 files; total duration under 2 s
npx vitest run -t "allocate"     # runs only the allocate tests
npm run typecheck                # exit code 0
test -f docs/testing-strategy.md && grep -c "unit\|integration\|contract" docs/testing-strategy.md
```

<details>
<summary>Solution notes</summary>

- **Why `.js` in test imports.** The test files are TypeScript, but they import source modules the same way production code does; `NodeNext` resolution requires the output extension, and Vitest maps it back to the `.ts` file.
- **`restoreMocks: true`** resets `vi.fn()`/`vi.spyOn()` implementations after each test (details Day 72); it does not restore fake timers, so keep `vi.useRealTimers()` in `afterEach`.
- **A test that checks `0.1 + 0.2 !== 0.3`** looks odd but is deliberate documentation of why the module exists. Keep such tests rare.
- **What `toEqual` vs `toBe` mean.** `toBe` is `Object.is` (identity for objects); `toEqual` compares structure recursively and ignores `undefined` properties; `toStrictEqual` also checks types and `undefined`.
- **Why the property-style loop is acceptable.** It computes the *expected* sum from the input (`total`), not with the algorithm under test, so it asserts an invariant. A real property-testing library (fast-check) generates inputs and shrinks failures; it is outside this course's library list.
- **Where the first failing test came from.** If your decode test fails on `'e30'`, read the failure: `expected {} to be undefined`. Decide whether to change the function (return `undefined` unless the value is an object with the expected keys) or the test; the course keeps the function simple and validates shape in the caller.

</details>

## Pitfalls

- **Testing the framework or the language** (`expect(1 + 1).toBe(2)`), or asserting what the code *is* instead of what it must *do*.
- **Tests that cannot fail** (no assertion, an assertion inside a callback that never runs, `expect(promise)` without `await`).
- **Real time, real randomness, real network** inside unit tests, then "fixing" flakiness with `setTimeout` sleeps.
- **Test order dependence** and shared mutable module state between tests.
- **Over-mocking**: tests that restate the implementation call by call and break on every refactor.
- **Computing the expected value with the code under test** (or the same formula), so the test can never disagree.
- **Treating coverage as the goal** (Day 76), or deleting a failing test to get green.
- **Not typechecking tests**: Vitest will happily run code that `tsc` rejects.
- **Forgetting to restore fake timers**, which makes later tests hang or see a frozen clock.
- **Giant test files with shared fixtures** that nobody dares to touch; prefer small builders that create exactly the data a test needs.
- **A slow unit layer** (database calls, `sleep`) that makes people stop running tests.
- **Snapshot tests of large objects** accepted blindly with `-u`.

## Interview corner

**1. [J] What is the test pyramid?**
A model that recommends many fast, cheap unit tests at the base, fewer integration tests in the middle, and few end-to-end tests at the top, because cost, slowness and flakiness grow with scope. Each risk should be tested at the cheapest level that can show it.
*Follow-up: what is wrong with an inverted pyramid ("ice-cream cone")?* Slow, flaky, expensive suites whose failures are hard to diagnose, so people stop trusting or running them.

**2. [J] What is the difference between a unit test and an integration test?**
A unit test exercises one piece of logic in isolation with collaborators replaced; an integration test exercises several real components together (HTTP layer, validation, database). Unit tests are fast and precise; integration tests find wiring and configuration problems.
*Follow-up: is a service test with an in-memory fake repository unit or integration?* Usually called a unit (or "sociable unit") test: the database is not involved. The label matters less than what risk it covers.

**3. [M] What makes a test good or bad?**
Good tests are deterministic, isolated, fast, named for behaviour, check one behaviour, and fail for the right reason; they test public behaviour, not implementation. Bad ones depend on order, time or network, over-mock, duplicate the implementation's logic, or cannot fail.
*Follow-up: how do you check that a test can fail?* Break the code deliberately (or run mutation testing) and watch the test go red.

**4. [M] How do you test code that depends on the current time?**
Inject a clock (`now()`) so the test controls it, or use fake timers (`vi.useFakeTimers`, `vi.setSystemTime`, `advanceTimersByTime`) and restore real timers afterwards. Avoid sleeping. Test the boundaries (just before, exactly at, just after).
*Follow-up: why injection over fake timers where possible?* It makes dependencies explicit, works in any runner, and avoids global state.

**5. [M] Why do you run both a type checker and the tests?**
Vitest strips types and runs the code; it does not check them. The type checker catches contract mismatches (a wrong argument type) before run time and also checks test code. CI runs `tsc --noEmit`, the linter and the tests.
*Follow-up: what does a type error look like if you only run Vitest?* Sometimes nothing (the code works by accident) or a run-time `TypeError` far from the cause.

**6. [M] Vitest, Jest or `node:test`: how do you choose?**
`node:test` has no dependency and is enough for small libraries; Jest is established with a large ecosystem but needs extra setup for native ESM and TypeScript; Vitest runs TypeScript and ESM out of the box, is fast, has a Jest-compatible API and a good watch mode. For a new TypeScript ESM service, Vitest is a good default; consistency inside a team matters more than the specific tool.
*Follow-up: what would make you stay on Jest?* A large existing suite and plugins that are expensive to migrate.

**7. [S] Your team has 600 unit tests, almost no integration tests, and production bugs keep happening in SQL and middleware. What do you do?**
Look at the bugs: they live in the seams that unit tests with fakes cannot see. Add integration tests with a real PostgreSQL (container) through the real HTTP stack for each critical flow (orders, auth, webhooks), add contract tests against the OpenAPI document, keep unit tests for pure logic, and delete unit tests that merely mirror implementations. Measure escaped defects by layer to steer where tests go; keep the whole pipeline fast with parallelism and per-file databases.
*Follow-up: how do you keep integration tests from becoming flaky?* Deterministic data per test, isolation (truncate or transaction rollback), no sleeps, controlled time and ids, and retries only as a diagnostic, not as a cure.

## In a real codebase

This repository has **no automated tests**: there is no `test` script or test runner in [package.json](../../../../package.json), no `*.test.ts` file, and [azure-pipelines.yml](../../../../azure-pipelines.yml) has a `Build` stage (a Docker image) and a `Deploy` stage but nothing in between that runs tests, a linter or the type checker. That is a recorded decision, not an oversight: CLAUDE.md §10 says "No tests unless explicitly requested". What stands in for tests is worth studying. [scripts/perf-golden.ts](../../../../scripts/perf-golden.ts) is a **golden-file regression harness**: it records the serialized responses of fixed cases as a baseline and later diffs against them, running every case in a fresh process and **freezing `new Date()`** to the instant recorded with the baseline because the freshness verdict depends on the clock; that is the "control the clock" rule of today's lesson applied to a different kind of test, and its stated precondition ("the database must not change between baseline and compare") is exactly the isolation requirement that integration tests solve with disposable databases (Day 74).

The code is also unusually easy to unit test where it is pure. [src/modules/analytics-core/analytics-metrics.ts](../../../../src/modules/analytics-core/analytics-metrics.ts) is documented as "pure, no queries" (CLAUDE.md §12) and starts with small numeric helpers. I copied `round2`, `ratio`, `pct`, `pp` and `toBillionRial` verbatim into my scratch project and wrote 17 table-driven tests (all passed after I corrected one expectation of my own): `ratio(5, 0)`, `ratio(0, 0)` and `ratio(5n, 0n)` are `null` (never `Infinity`, `NaN` or `0`: the "no data is never 0" rule of §12), `ratio(0, 5)` is a real `0`, `round2(1.005)` is `1.01` (the `Number.EPSILON` nudge) and `round2(-1.005)` is `-1`, not `-1.01` (`Math.round` rounds negative halves toward positive infinity and the floating-point error of `-1.005` adds to it, so negatives round differently from positives, unlike `toBillionRial`, which explicitly rounds half away from zero: a difference only a test makes visible), and `toBillionRial(5_000_000n)` is `0.01` while `toBillionRial(-5_000_000n)` is `-0.01`. The first draft of that last test had a wrong expected value (I mis-divided a number above `2^53`), and the code was right; the same "which side is wrong?" question as in the cursor example. A project with this much documented arithmetic is a candidate for exactly the kind of fast unit suite built today, and `yielder()` in [src/lib/event-loop.ts](../../../../src/lib/event-loop.ts) is a ten-line function that fake timers or an injected clock could verify in milliseconds.

## Further reading

- Vitest documentation, "Getting started", "Test API reference" and "Vi utilities" (fake timers): https://vitest.dev/guide/
- Martin Fowler, "The Practical Test Pyramid": https://martinfowler.com/articles/practical-test-pyramid.html
- Martin Fowler, "Mocks Aren't Stubs" (the vocabulary of test doubles): https://martinfowler.com/articles/mocksArentStubs.html
- Kent C. Dodds, "The Testing Trophy and Testing Classifications": https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications
- Node.js documentation, the test runner (`node:test`): https://nodejs.org/api/test.html
- TypeScript handbook, "Modules reference" (`NodeNext` and import extensions): https://www.typescriptlang.org/docs/handbook/modules/reference.html

Next: [Day 72: unit tests for services, stubs, mocks and dependency injection](day-072-unit-tests-and-di.md)
