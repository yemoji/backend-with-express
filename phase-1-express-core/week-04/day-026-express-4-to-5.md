# Day 26: Express 4 to 5

**Day 26 · Phase 1: Express core · Week 4 · Level: Mid**

## Goal

By the end of today you can:

- list what changed between Express 4 and Express 5 (removed APIs, changed defaults, new behavior), with the silent failures called out;
- demonstrate each difference by running the same code on both versions;
- plan and run a migration of a real codebase, and answer the interview question "what changed in Express 5?" at every level.

## Recall (10 min)

1. (Yesterday) Why do you keep `code` and `message` separate in an error response?
2. (Two days ago) What does Express 5 do with a rejected promise from an `async` handler, and what did Express 4 do?
3. (Fifteen days ago, Day 11) What does `server.close()` do, and why can a shutdown still hang?

<details>
<summary>Answers</summary>

1. `code` is a stable identifier for programs; `message` is human-oriented prose that may change and must not be parsed. Clients branch on the code and own the user-facing wording.
2. Express 5 forwards it to the error-handling middleware. Express 4 ignored it: the request hung and the rejection was unhandled.
3. It stops accepting new connections and calls back when open ones end. Idle keep-alive connections or long-lived ones (SSE, WebSockets) can keep it open, so use a timeout and close idle connections.

</details>

## Concept (25 min)

### Why a whole lesson

Express 5 was in development for about ten years and released in 2024; since March 2025 it is what `npm install express` gives you. Most existing services, tutorials and Stack Overflow answers are still Express 4, and interviewers ask about the differences because the answer shows whether you have really used both. This lesson gives you the list *and* a way to prove each item yourself.

### The changes, in groups

I ran each of these on Express 4.22.3 and Express 5.2.1.

#### 1. Async errors are forwarded (the headline change)

| | Express 4 | Express 5 |
| - | --------- | --------- |
| `app.get('/x', async () => { throw new Error('x') })` | The request **hangs** and an `unhandledRejection` is emitted | The rejection is passed to the error handler → 500 |
| Wrappers (`asyncHandler`, `express-async-errors`) | Required | Unnecessary |

#### 2. Path syntax (path-to-regexp 8)

| Pattern | Express 4 | Express 5 |
| ------- | --------- | --------- |
| `app.get('*', h)` | registers | **throws at registration**: `Missing parameter name at index 1: *`. Use `/*splat` (or `/{*splat}` to include `/`) |
| `/opt/:id?` | optional param | throws `Unexpected ?`. Use `/opt{/:id}` |
| `/num/:id(\\d+)` | regex constraint | throws `Unexpected (`. Validate in code |
| `/ab?cd`, `/ab+cd`, `/ab*cd` | regex-like operators | removed |
| wildcard value | a string | an **array** of segments |

#### 3. `req` changes

| | Express 4 | Express 5 |
| - | --------- | --------- |
| `req.body` with no body parsed | `{}` after `express.json()` | `undefined` |
| `req.query` | writable property; default **extended** parser (`qs`): `?y[z]=3` → `{ y: { z: '3' } }` | **read-only getter**, re-parsed on every access; default **simple** parser: `'y[z]'` stays a flat key. Assigning throws in strict mode |
| `req.host` | hostname without port (deprecated alias of `hostname`) | includes the port; `req.hostname` strips it |
| `req.param(name)` | looks in params, body, query | **removed**: read `req.params`, `req.body` or `req.query` explicitly |
| `req.acceptsCharset()` etc. | singular and plural forms | only plural forms remain (`acceptsCharsets`, `acceptsEncodings`, `acceptsLanguages`) |

I checked the prototypes on 5.2.1: `req.acceptsCharset` and `req.acceptsEncoding` are `undefined`, the plural forms are functions, and `req.param`, `app.del` and `res.sendfile` are all `undefined` (so calling them is a `TypeError`, not a silent change).

#### 4. `res` changes

| | Express 4 | Express 5 |
| - | --------- | --------- |
| `res.send(404)` | status 404, body `Not Found` (with a deprecation warning) | **silent**: status 200, JSON body `404` |
| `res.json(201, { a: 1 })` | status 201, body `{"a":1}` (deprecation warning) | **silent**: status 200, body `201`; the object is ignored |
| `res.status(99)` | no error from `status()`; Node throws later, at write time | `status()` throws `RangeError: Invalid status code: 99…` immediately |
| `res.sendfile()` | deprecated alias | removed; use `res.sendFile()` |
| `res.redirect('back')` | go back to the Referer | removed; use `req.get('Referer') ?? '/'` (and validate it) |
| `res.clearCookie` | honours `maxAge`/`expires` options | ignores them |

The **silent** rows are the dangerous ones: the app starts, tests that check only "it responds" pass, and clients receive the wrong content.

#### 5. App-level

| | Express 4 | Express 5 |
| - | --------- | --------- |
| `app.del()` | alias of `app.delete` | removed |
| `app.param(fn)` (one argument) | allowed | removed: throws `argument name must be a string` (`app.param(name, fn)` stays) |
| `express.urlencoded` | `extended` default `true` | default `false` |
| `app.listen(port, cb)` | `cb` never gets an error | `cb` receives the listen error (see Day 15's `> Verify:`) |
| Minimum Node.js | very old | 18 |

#### 6. Dependency majors

Express 5 bundles new majors of `body-parser` (2), `router` (2), `path-to-regexp` (8), `send`, `serve-static`, `finalhandler`, `qs`. Several behaviors above come from them, not from Express's own code. In your own `node_modules` you will find the Router implementation in a separate `router` package: `node_modules/router/lib/layer.js` was the first line of the stack trace on Day 15.

#### Unchanged

Routers, `mergeParams`, middleware order, `next('route')`, `res.locals`, `app.use`, `app.set`, static serving, the error-handler signature, ETag behavior and most of the API are the same, which is why migrations of ordinary apps are mostly a handful of mechanical fixes.

### Show it yourself: one script, two versions

The script below uses only the Express API, and runs unchanged on either version. Install each version in its own folder and run it in both.

```bash
mkdir -p experiments/express-versions/v4 experiments/express-versions/v5
(cd experiments/express-versions/v4 && npm init -y >/dev/null && npm install express@4)
(cd experiments/express-versions/v5 && npm init -y >/dev/null && npm install express@5)
```

`experiments/express-versions/compare.cjs`:

```js
const express = require('express');
const version = require('express/package.json').version;
console.log(`\n=== express ${version} ===`);

const app = express();
app.use(express.json());
process.on('unhandledRejection', (e) => console.log('   [process] unhandledRejection:', e.message));

const attempt = (label, fn) => {
  try { fn(); console.log(`registers   ${label}`); } catch (e) { console.log(`THROWS      ${label} -> ${e.message.split('\n')[0]}`); }
};
attempt("get('*')", () => app.get('*', (q, r, n) => n()));
attempt("get('/opt/:id?')", () => app.get('/opt/:id?', (q, r) => r.json({ id: q.params.id ?? null })));
attempt("get('/n/:id(\\\\d+)')", () => app.get('/n/:id(\\d+)', (q, r) => r.json({ id: q.params.id })));
attempt('app.del', () => { if (typeof app.del !== 'function') throw new Error('app.del is not a function'); });

app.get('/async-throw', async () => { throw new Error('async failure'); });
app.post('/echo', (req, res) => res.json({ body: req.body === undefined ? 'undefined' : req.body }));
app.get('/query', (req, res) => {
  let assign = 'allowed';
  try { req.query = { replaced: true }; } catch (e) { assign = `throws ${e.constructor.name}`; }
  res.json({ assign });
});
app.get('/query-parse', (req, res) => res.json({ query: req.query }));
app.get('/send404', (req, res) => res.send(404));
app.get('/json-status', (req, res) => res.json(201, { a: 1 }));
app.get('/host', (req, res) => res.json({ host: req.host, hostname: req.hostname }));
app.get('/status99', (req, res) => { res.status(99).end(); });
app.use((err, req, res, next) => res.status(500).json({ handled: err.message }));

const server = app.listen(0, async () => {
  const base = `http://localhost:${server.address().port}`;
  const call = async (label, path, init) => {
    const ctl = new AbortController();
    const timer = setTimeout(() => ctl.abort(), 800);
    try {
      const r = await fetch(base + path, { ...init, signal: ctl.signal });
      console.log(`${label.padEnd(20)} ${r.status} ${(await r.text()).slice(0, 80)}`);
    } catch { console.log(`${label.padEnd(20)} NO RESPONSE (hung; aborted after 800 ms)`); }
    clearTimeout(timer);
  };
  await call('async throw', '/async-throw');
  await call('POST without body', '/echo', { method: 'POST' });
  await call('assign req.query', '/query');
  await call('parse y[z]=3&x=1&x=2', '/query-parse?y[z]=3&x=1&x=2');
  await call('res.send(404)', '/send404');
  await call('res.json(201, obj)', '/json-status');
  await call('req.host', '/host');
  await call('res.status(99)', '/status99');
  server.close();
  process.exit(0);
});
```

```bash
(cd experiments/express-versions/v4 && node ../compare.cjs)
(cd experiments/express-versions/v5 && node ../compare.cjs)
```

My output (deprecation warnings from Express 4 omitted):

```text
=== express 4.22.3 ===                                =  === express 5.2.1 ===
registers   get('*')                                   =  THROWS      get('*') -> Missing parameter name at index 1: *; ...
registers   get('/opt/:id?')                           =  THROWS      get('/opt/:id?') -> Unexpected ? at index 8: ...
registers   get('/n/:id(\\d+)')                        =  THROWS      get('/n/:id(\\d+)') -> Unexpected ( at index 6: ...
registers   app.del                                    =  THROWS      app.del -> app.del is not a function
async throw          NO RESPONSE (hung; ...)           =  async throw          500 {"handled":"async failure"}
POST without body    200 {"body":{}}                   =  POST without body    200 {"body":"undefined"}
assign req.query     200 {"assign":"allowed"}         =  assign req.query     200 {"assign":"throws TypeError"}
parse y[z]=3&x=1&x=2 {"query":{"y":{"z":"3"},"x":["1","2"]}}  =  {"query":{"y[z]":"3","x":["1","2"]}}
res.send(404)        404 Not Found                     =  res.send(404)        200 404
res.json(201, obj)   201 {"a":1}                       =  res.json(201, obj)   200 201
req.host             {"host":"localhost","hostname":"localhost"}  =  {"host":"localhost:PORT","hostname":"localhost"}
res.status(99)       500 {"handled":"Invalid status code: 99"}   =  500 {"handled":"Invalid status code: 99. Status code must be greater than 99 and less than 1000."}
```

(The two columns are one run on each version, laid side by side for reading; your terminal shows them one after the other.) Every row of the lists above that you can run is demonstrated.

### How to migrate a real application

1. **Upgrade to the latest Express 4.x first**, and run the app and the test suite: Express 4.2x prints **deprecation warnings** for `res.send(status)`, `res.json(status, obj)`, `req.host`, `app.del` and others, with the file and line (visible in my run). Fix every warning before the major upgrade; they are the silent failures turned loud.
2. **Pin Node to 18 or newer** (this course targets 22).
3. **Search the code** for the idioms: `app.del(`, `req.param(`, `res.sendfile`, `res.send(<number>)`, `res.json(<number>,`, `redirect('back')`, `.get('*'`, `:param?`, `:param(`, `req.query =`, `req.body` used without checks, `req.host` compared to a bare host name, regex route paths.
4. **Remove wrappers** for async handlers (and `express-async-errors`) after confirming tests cover error paths.
5. **Check TypeScript types**: update `@types/express` to 5.x; `req.query`, `req.params` and handler return types are stricter.
6. **Review error handling**: an error in a previously "hanging" async handler now reaches your error handler; make sure it produces a good response.
7. **Run the full test suite and add tests** for each changed behavior you rely on (query parsing, 404 handling, params).
8. **Deploy behind a canary** and watch the 4xx/5xx rates and latency.

The Express team also publishes automated codemods for the mechanical parts of the migration.

> Verify: the codemod package name and command (documented in the Express 5 migration guide) before using it: the invocation has changed between releases.

## Code

Beyond the comparison script above, here is a small audit script to scan a codebase for Express 4 idioms. `scripts/express5-audit.mjs`:

```js
import { readFileSync, readdirSync, statSync } from 'node:fs';
import path from 'node:path';

const rules = [
  [/\bapp\.del\(/, 'app.del() was removed: use app.delete()'],
  [/\breq\.param\(/, 'req.param() was removed: read req.params, req.body or req.query'],
  [/\bres\.sendfile\(/, 'res.sendfile() was removed: use res.sendFile()'],
  [/\bres\.send\(\s*\d{3}\s*\)/, 'res.send(<status>) now sends the number as a body: use res.sendStatus()'],
  [/\bres\.(json|jsonp)\(\s*\d{3}\s*,/, 'res.json(<status>, body) now sends the status as the body: use res.status(n).json(body)'],
  [/redirect\(\s*['"]back['"]/, "res.redirect('back') was removed"],
  [/\.(get|post|put|patch|delete|all|use)\(\s*['"]\*['"]/, "a bare '*' path is invalid: use '/*splat'"],
  [/['"`][^'"`\n]*:[A-Za-z_]\w*\?/, 'optional parameter ":name?" is invalid: use "{/:name}"'],
  [/['"`][^'"`\n]*:[A-Za-z_]\w*\(/, 'regex parameter ":name(...)" is invalid: validate in code'],
  [/\breq\.query\s*=[^=]/, 'req.query is read-only in Express 5: store validated values elsewhere'],
  [/\breq\.host\b/, 'req.host now includes the port: did you mean req.hostname?'],
  [/express-async-errors/, 'express-async-errors is unnecessary in Express 5'],
];

function* walk(dir) {
  for (const name of readdirSync(dir)) {
    if (name === 'node_modules' || name === 'dist') continue;
    const p = path.join(dir, name);
    if (statSync(p).isDirectory()) yield* walk(p);
    else if (/\.(ts|js|mjs|cjs)$/.test(p)) yield p;
  }
}

let findings = 0;
for (const file of walk(process.argv[2] ?? 'src')) {
  readFileSync(file, 'utf8').split('\n').forEach((line, i) => {
    for (const [re, message] of rules) {
      if (re.test(line)) { findings++; console.log(`${file}:${i + 1}: ${message}\n    ${line.trim()}`); }
    }
  });
}
console.log(findings === 0 ? 'no Express 4 idioms found' : `${findings} finding(s)`);
process.exit(findings === 0 ? 0 : 1);
```

Run it on a scratch folder with the old idioms to see each rule fire, then on `src`.

## Build (20 min)

**Goal:** prove the Express 4 vs 5 differences with your own runs, and audit Stockroom for leftovers.

**Steps**

1. Set up `experiments/express-versions/` with both installs and `compare.cjs`; run both and save the two outputs in `notes/day-026-v4.txt` and `notes/day-026-v5.txt`.
2. Write `docs/express-4-vs-5.md` in the lab repo: a table with one row per difference above, with columns *What changed*, *How I proved it* (the `compare.cjs` line or a script), *Risk in an upgrade* (loud or silent) and *Fix*. Order the rows with the silent ones first.
3. Create `scripts/express5-audit.mjs` and a fixture file `scripts/fixtures/express4-idioms.js` containing one line for each rule. Run the audit on the fixture (it must report every rule) and on `src` (it must report none).
4. Add an `npm run audit:express` script. (Later it runs in CI, Day 76.)
5. Add dev-only routes that exercise the Express 5 behaviors in Stockroom: `GET /_debug/body-undefined` (POST, shows `req.body` when no body is sent), `GET /_debug/query-assign` (attempts to assign `req.query` and reports the error), `GET /_debug/status?code=99` (reports the thrown `RangeError` through your error handler as 500).
6. Write five sentences in `notes/day-026.md` answering "What changed in Express 5?" in 60 seconds, then say it aloud.

**Acceptance criteria**

```bash
(cd experiments/express-versions/v4 && node ../compare.cjs | grep -c 'registers')       # 4
(cd experiments/express-versions/v5 && node ../compare.cjs | grep -c 'THROWS')          # 4
node scripts/express5-audit.mjs scripts/fixtures; echo "exit $?"                         # reports 12 findings; exit 1
node scripts/express5-audit.mjs src; echo "exit $?"                                      # no Express 4 idioms found; exit 0
npm run audit:express                                                                     # exit 0
curl -s -X POST localhost:3000/_debug/body-undefined                                      # {"body":"undefined"}
curl -s localhost:3000/_debug/query-assign | jq -r .assign                                # throws TypeError
test -s docs/express-4-vs-5.md && echo "table written"
```

<details>
<summary>Solution</summary>

Dev routes:

```ts
if (nodeEnv !== 'production') {
  app.post('/_debug/body-undefined', (req, res) => {
    res.json({ body: req.body === undefined ? 'undefined' : req.body });
  });
  app.get('/_debug/query-assign', (req, res) => {
    let assign = 'allowed';
    try {
      (req as unknown as { query: unknown }).query = { replaced: true };
    } catch (e) {
      assign = `throws ${(e as Error).constructor.name}`;
    }
    res.json({ assign });
  });
  app.get('/_debug/status', (req, res) => {
    res.status(Number(req.query.code)).end();   // invalid code -> RangeError -> your error handler -> 500
  });
}
```

(The cast is only because TypeScript's `Request.query` is typed; the point of the route is to show the run-time behavior.) With the `body-undefined` route, note that you have to mount the JSON parser on `/_debug` routes (or globally in dev) for `req.body` to be touched by a parser at all; with no body and no `Content-Type`, the parser skips the request and `req.body` stays `undefined`, whereas Express 4 would have set it to `{}`.

A short `docs/express-4-vs-5.md` excerpt:

```markdown
| Change | How I proved it | Risk | Fix |
| ------ | --------------- | ---- | --- |
| `res.send(404)` sends JSON `404` with status 200 | compare.cjs "res.send(404)" row | **silent** | `res.sendStatus(404)` or `res.status(404).json(...)` |
| `res.json(201, obj)` sends `201` as the body | compare.cjs "res.json(201, obj)" row | **silent** | `res.status(201).json(obj)` |
| `req.body` is `undefined` without a body | compare.cjs "POST without body" | **silent** (code reading `req.body.x` now throws TypeError) | validate `req.body` first |
| `req.query` parser is `simple`; nested keys flat | compare.cjs "parse y[z]=3" | **silent** | flat parameters, or `app.set('query parser', 'extended')` |
| `req.host` includes the port | compare.cjs "req.host" | **silent** | use `req.hostname` |
| `*`, `:id?`, `:id(\\d+)` throw at registration | compare.cjs `THROWS` rows | loud (app does not start) | `/*splat`, `{/:id}`, validate in code |
| Async handler errors forwarded | compare.cjs "async throw" | loud→better (4: hang; 5: 500) | remove wrappers |
```

</details>

## Pitfalls

- **Upgrading without fixing deprecation warnings first.** You lose the clearest signal of the silent changes.
- **Assuming tests protect you.** A test that asserts only "returns something" passes while `res.send(404)` returns status 200.
- **Copying Express 4 snippets** into an Express 5 app (Stack Overflow, older tutorials, AI suggestions trained on old code).
- **Keeping `express-async-errors`** "just in case". It patches internals of a library that no longer needs it.
- **Relying on `req.body` being `{}`.** `req.body.name` now throws `TypeError` for bodiless requests.
- **Using `*` and `:id?` routes** from existing code in new projects.
- **Assuming `app.listen` errors still go to `server.on('error')` only.** Handle `EADDRINUSE` deliberately.
- **Forgetting the type packages.** `@types/express@5` is a separate upgrade.
- **Treating "mostly compatible" as "no testing needed".** The differences are small in number and large in effect.
- **Switching the query parser back to `extended` globally** to make an old client work, silently re-enabling nested input for every route.

## Interview corner

**1. [J] What are the main changes in Express 5?**
Rejected promises and thrown errors from async handlers and middleware are forwarded to the error handler; the path syntax moved to path-to-regexp 8 (named wildcards like `/*splat`, `{/:id}` for optional parts, no regex in params); `req.body` is `undefined` when not parsed; `req.query` is a read-only getter with the simple parser by default; several deprecated methods were removed (`app.del`, `req.param`, `res.sendfile`, the one-argument forms of `res.send` and `res.json` with a status); `res.status` validates its argument; and the minimum Node version is 18.
*Follow-up: which changes are silent?* `res.send(404)`, `res.json(status, body)`, `req.host` including the port and the query parser change: the app runs, but with different results.

**2. [J] How do you handle async errors in Express 4, and why is that no longer needed in 5?**
In 4, wrap each async handler (`Promise.resolve(fn(req, res, next)).catch(next)`) or use `express-async-errors`; otherwise a rejection leaves the request hanging. Express 5 awaits the promise a handler returns and forwards a rejection to the error middleware, so wrappers are unnecessary.
*Follow-up: what still escapes in 5?* Errors in callbacks, timers, event handlers and floating promises.

**3. [M] Why were wildcard and regex path patterns changed?**
The old patterns were regular expressions built from a loose syntax, with surprising semantics and the risk of catastrophic backtracking (ReDoS) on crafted URLs. Path-to-regexp 8 has a smaller, predictable grammar: named parameters, named wildcards, optional groups in braces, escapes. Constraints like `:id(\\d+)` are done by validation in code, which also gives a better error message than a 404.
*Follow-up: how do you write "match anything under /files"?* `/files/*splat`; `req.params.splat` is an array of segments.

**4. [M] Walk me through migrating a large Express 4 service.**
Upgrade to the latest 4.x and fix all deprecation warnings; pin Node 18+ (I target 22); grep for removed or changed APIs and invalid path syntax; update `@types/express`; remove async wrappers; review error handling since previously hung requests now produce errors; add or tighten tests for status codes, bodies and query parsing; run the app and suite on Express 5; canary deploy and watch error and latency dashboards; roll out gradually.
*Follow-up: how do you catch the silent changes?* Contract tests asserting exact statuses and bodies of every route, plus a code search for the specific idioms.

**5. [M] Why is `req.query` a getter in Express 5, and what do you do instead of assigning it?**
The parsed query is derived from the URL on access, which keeps it consistent and prevents middleware from replacing it in ways that hide the original. Assigning throws in strict mode. A validation middleware should store the validated value separately (for example `res.locals.query`), and handlers read that. Because it re-parses on each access, read it once into a variable.
*Follow-up: how do you get nested query objects back?* `app.set('query parser', 'extended')`; I avoid it unless required, since nested input increases attack surface.

**6. [S] You are asked whether to upgrade a revenue-critical Express 4 service to 5 now. What do you weigh?**
Benefits: native async error handling (fewer hangs and unhandled rejections), a safer router, security fixes and long-term support (Express 4 receives maintenance, but the ecosystem moves to 5), less wrapper code, alignment with Node 18+/22. Costs: audit and fix of removed and changed APIs, testing effort, risk from silent behavior changes, dependency compatibility (middleware that assumed 4 internals), retraining. I'd do it behind comprehensive tests, a canary rollout and a rollback plan, scheduling it when the team can watch it, and treat the 4.x deprecation-warning cleanup as a separate, low-risk first step.
*Follow-up: what if a critical middleware package is not compatible?* Check its repository, pin or fork temporarily, replace it, or wrap it; and avoid libraries that patch Express internals.

**7. [S] Which change in Express 5 can cause an outage after upgrade, not just wrong output, and how do you guard against it?**
Path syntax (a route like `app.get('*')` throws when the app starts, which fails the deploy at boot, a loud failure that a pre-deploy smoke test catches), an async error that used to hang now producing responses that trigger new alerts, and `req.body` being `undefined` turning a previously harmless bodiless request into a `TypeError` 500. I guard with a staging run of the real routes (start-up fails fast), contract tests for bodiless and malformed requests, and error-rate canary gates.
*Follow-up: why does the startup crash count as a good failure mode?* It happens before traffic is shifted, and a failed readiness check blocks the rollout instead of serving errors.

## In a real codebase

This repository is already on Express 5: [package.json](../../../../package.json) lists `"express": "^5.1.0"` and the installed version is 5.2.1, with `@types/express` `^5.0.0`. I ran the Express 4 idiom audit of this lesson over `src/` with a search for `app.del(`, `req.param(`, `res.sendfile`, `res.send(<status>)`, `res.json(<status>, …)`, bare `'*'` paths, `:param?`, `:param(…)`, `req.query =` and `req.host`: nothing matched, so the code is clean of Express 4 leftovers. Its routing uses plain named parameters (`/:profileId`, `/brokers/:brokerCode`) with validation in the controllers through Zod, and the controllers are `async` functions with no `try`/`catch` and no wrapper: for example `getFunds` in `src/modules/analytics-funds/analytics-funds.controller.ts` awaits the service and calls `res.json`, relying on Express 5 forwarding a rejection to `src/middlewares/error-handler.ts`. This is the idiom that was impossible in Express 4 without `express-async-errors`, and the codebase has no such dependency. The two differences that do matter for it are the ones from Days 22 and 24: a global `express.json()` and an error handler that maps non-`AppError` errors (including body-parser 400s and 413s) to 500.

## Further reading

- Express documentation, "Migrating to Express 5": https://expressjs.com/en/guide/migrating-5.html
- Express blog, "Introducing Express v5" and release notes: https://expressjs.com/2024/10/15/v5-release.html
- path-to-regexp v8 README (the new pattern syntax): https://github.com/pillarjs/path-to-regexp
