# Day 65: Injection: SQL, operators, shell commands, prototype pollution

**Day 65 · Phase 3: Authentication and security · Week 10 · Level: Mid**

## Goal

By the end of today you can:

- explain **injection** as one idea (data crossing into an interpreter as code) and recognize its forms in a Node service: SQL, operator objects (NoSQL-style and ORM filters), shell commands, prototype pollution, header and log injection, and catastrophic regular expressions;
- write database access that cannot be injected, including the two cases parameters cannot cover (`ORDER BY` identifiers and `LIKE` wildcards);
- run a payload script against Stockroom and read its result.

## Recall (10 min)

1. (Day 43) What does a parameterized query send to PostgreSQL that string concatenation does not, and why does that separation matter?
2. (Day 31) Where in a request do you validate input, and what happens to a field a `z.object` does not mention?
3. (Day 12) Why is `JSON.parse` of untrusted text safe from code execution but not automatically safe to use?

<details>
<summary>Answers</summary>

1. The statement text and the values travel separately (a prepared statement with `$1`, `$2` and a list of values), so the server parses the SQL once and treats the values only as data; a value can never change the structure of the statement.
2. At the edge (the controller or a validation middleware) with a schema. A plain `z.object` strips unknown keys; `.strict()` rejects them.
3. `JSON.parse` only builds data (objects, arrays, strings, numbers); it never runs code. But its result can have any shape and any keys (including `__proto__` as an own key), so it must be validated before use.

</details>

## Concept (25 min)

> Everything numbered "measured" below was run: PostgreSQL behaviour on PGlite (a WebAssembly PostgreSQL), Prisma 6.19 against it, Express 5.3 and Zod 3.25 scratch apps, and Node 22 on Windows. MongoDB was **not** run; the operator-injection section uses an in-memory matcher and the Prisma equivalent instead.

### One idea, many interpreters

**Injection** happens when untrusted input is concatenated into text that another program *interprets*, and the input changes what that program does. The interpreter may be a SQL engine, a shell, a query language, a template engine, an HTTP parser or the JavaScript object model itself. The defense is the same each time: **keep code and data separate** (parameters, argument arrays, schemas) and **validate the shape** of input at the edge. Escaping is the last resort, not the first tool.

| Interpreter | Attack | Primary defense |
| --- | --- | --- |
| SQL | `' OR '1'='1`, `UNION SELECT`, stacked statements | parameters; allowlists for identifiers |
| Query objects (Mongo, Prisma filters) | `{"$ne": null}`, `{"not": ""}` | type validation: a string is a string |
| Shell | `file; rm -rf …`, `$(…)`, `&` | no shell: `execFile`/`spawn` with an argument array |
| JavaScript objects | `{"__proto__": {"isAdmin": true}}` | strict schemas; safe merge; `Object.create(null)` |
| HTTP headers | CRLF in a value | Node rejects it; validate anyway |
| Logs | newlines and fake entries | structured JSON logging (pino) |
| Regular expressions | catastrophic backtracking (ReDoS) | linear patterns, input length limits |

### SQL injection (measured)

I created a `products` and a `users` table and ran the same inputs through three constructions.

| Construction | Input | Result |
| --- | --- | --- |
| `` `... WHERE sku = '${sku}'` `` | `A-1` | 1 row (works) |
| same | `x' OR '1'='1` | **3 rows** (every product) |
| same | `x' UNION SELECT email, password_hash, 0, '', '' FROM users--` | **1 row containing `ana@x.co` and her hash** |
| `WHERE sku = $1` with `[value]` | both payloads above | 0 rows, both times |
| concatenated number `WHERE id = ${id}` | `1 or 1=1` | **3 rows** |
| `WHERE id = $1` with the same string | `1 or 1=1` | error `invalid input syntax for type integer` (a harmless 4xx or 500 you control) |

Two more findings that matter in practice:

- **Stacked statements.** `exec("select 1; drop table users; select 2")` (the simple protocol) ran all three statements and dropped the table. `query("select 1; drop table users", [])` (the extended protocol used when parameters are sent) answered `cannot insert multiple commands into a prepared statement`. Parameterization therefore also removes a whole class of attacks. Prisma's raw calls use the extended protocol: `$executeRawUnsafe("update …; select 1")` was refused with PostgreSQL error `42601`.
- **A parameter is a value, never an identifier.** `ORDER BY $1` with `'price'` did **not** sort by the price column; the result stayed in insertion order because the database sorted by a constant string. Table names, column names and the sort direction cannot be parameters.

**Rule 1: every value is a parameter.** With `pg`: `client.query('… WHERE sku = $1', [sku])` (Day 43). With Prisma's client methods (`findMany`, `create`, …) values are always parameters. With Prisma raw SQL there are two families, and the difference is the whole lesson:

| Call | Behaviour | Measured with `evil = "x' OR '1'='1"` |
| --- | --- | --- |
| `` prisma.$queryRaw`… = ${evil}` `` (tagged template) | every `${}` becomes a parameter | `[]` |
| `prisma.$queryRawUnsafe('… = $1', evil)` | parameters passed separately | `[]` |
| `prisma.$queryRawUnsafe(\`… = '${evil}'\`)` | the string **is** the SQL | **both users returned** |
| `` prisma.$queryRaw`… ORDER BY ${'price_minor'}` `` | the value is a parameter, not a column | unsorted (no error, silently wrong) |
| `` prisma.$queryRaw`… ORDER BY ${Prisma.raw(x)}` `` | `x` is inserted as SQL text | executed (a `(select 1)` ran) |

`Unsafe` in the name means "you are responsible for the text", not "never use". Use the tagged template by default; reach for `Prisma.sql` fragments and `Prisma.join(list)` for `IN (...)`; use `Prisma.raw` only for text that **never** comes from a request.

**Rule 2: identifiers come from an allowlist, never from input.** Map the public name to SQL you wrote:

```ts
const SORTS = {
  price: Prisma.sql`price_minor`,
  name: Prisma.sql`name`,
  newest: Prisma.sql`created_at DESC`,
} as const;                                   // the keys are what clients may send
const sort = z.enum(['price', 'name', 'newest']).default('newest').parse(req.query.sort);   // 422 for anything else
const rows = await prisma.$queryRaw`SELECT id, sku FROM products ORDER BY ${SORTS[sort]} LIMIT ${limit}`;
```

I checked that a hostile key such as `price; drop table users` is not in the map (`allow[key] ?? default`), and that `z.enum([...]).safeParse('price; drop table users').success` is `false`. A Zod enum doubles as validation and allowlist.

**Rule 3: wildcards in `LIKE` are not injection but are input.** `ilike $1` with `'%'` returned **all** rows: the parameter is safe, yet the user controls the pattern. Escape `\`, `%` and `_` when the user means a literal substring, and add the wildcards yourself: `'%' + escape(term) + '%'`. With the escaped value `\%` the same search returned 0 rows. (Pattern search over big tables is also a performance concern, Day 39.)

**Rule 4: least privilege makes mistakes cheaper.** The application's database role should not be a superuser or owner of the schema; migrations run with a different role (Day 45). A read-only role for reporting routes turns a leaked injection into a data leak instead of a data loss.

### Operator injection ("NoSQL injection") (measured with a stand-in)

Query objects have *operators* as keys. If the server builds the filter from request data without checking types, the attacker sends an object where a string was expected:

```json
{ "email": "ana@x.co", "password": { "$ne": "nope" } }
```

I implemented a tiny matcher that understands `$ne` and sent this body to a login route written naively (`find({ email: body.email, pw: body.pw })`): the answer was `{"ok":true}`, a login without the password. The same request to a route that checks `typeof email === 'string' && typeof pw === 'string'` returned `422`. MongoDB, Mongoose and many ORMs have the same shape of problem; **Prisma is exposed too** because its `where` accepts operator objects. Measured against PostgreSQL through Prisma 6:

| Call | Result |
| --- | --- |
| `findFirst({ where: { email: 'ada@example.test' } })` | ada |
| `findFirst({ where: { email: { not: '' } } })` (an attacker-supplied object) | **ada**, the first user |
| `findFirst({ where: { email: { startsWith: 'b' } } })` | **bob** |

So `where: { email: req.body.email }` is only safe if `req.body.email` is **proven to be a string**. The fix is not a Prisma setting; it is Day 31: parse the body with a Zod schema (`z.string()`), and use the parsed value. The measured Zod 3 results: `{password: {$ne:'x'}}` fails with `invalid_type` at `password`; an extra `role` key fails `unrecognized_keys` under `.strict()`.

> **Express 4 vs 5:** Express 4's default query parser (`extended`, based on `qs`) turns `?email[$ne]=x` into the **object** `{ email: { $ne: 'x' } }`, so query-string operator injection worked without a JSON body. Express 5's default parser is `simple` (`node:querystring`): in my run `GET /q?email[$ne]=x&tags[]=a&tags=b` produced the flat keys `{"email[$ne]":"x","tags[]":"a","tags":"b"}`. Express 5 removes that route, but JSON bodies can still carry objects, and anyone who sets `app.set('query parser', 'extended')` gets the old behaviour back. Validation is what protects you either way. The Express 4 behaviour is from its documentation and was not run here.

### Command injection (measured)

`child_process.exec(string)` starts a **shell** and passes it the whole string. Anything the shell treats as syntax in your input becomes a command:

```text
exec(`echo file=${name}`)   with name = 'a.txt & echo INJECTED'
-> "file=a.txt \r\nINJECTED\r\n"       (two commands ran; on Linux the separator is ; or $(...) or a newline)
execFile(node, ['-e', '…', name])
-> "file=a.txt & echo INJECTED\n"      (the whole string arrived as one argument; no shell)
```

Defenses, in order of strength: **do not run commands** (use a library or a native API: `fs`, an image library, `pg`); if you must, use `execFile` or `spawn` with `shell: false` (the default) and an **argument array**; allowlist the program and validate each argument; never pass user input as an option name (`--output=…`), and put `--` before user-controlled positional arguments so they cannot be read as options; run with the least privilege and a timeout. `exec`, `execSync` and `spawn(cmd, { shell: true })` with user input are always findings.

### Prototype pollution (measured)

JavaScript objects inherit from `Object.prototype`. If attacker-controlled keys reach a recursive merge, `__proto__` lets them write properties onto the prototype, and **every** object in the process then has them. `JSON.parse('{"__proto__":{"a":1}}')` creates an *own* property named `__proto__` (I checked: `Object.keys` returns `['__proto__']`); a naive merge then writes through it.

```ts
const merge = (t, s) => { for (const k of Object.keys(s)) {
  if (s[k] && typeof s[k] === 'object') { t[k] ??= {}; merge(t[k], s[k]); } else t[k] = s[k]; } return t; };
// POST {"__proto__":{"isAdmin":true}} → merge({}, body)
// then:   ({}).isAdmin === true      ← measured: true, for every object in the process, until restart
```

Impact ranges from denial of service (properties like `toString` replaced) to privilege escalation (`if (user.isAdmin)` on an object that never set it) and, with some libraries, remote code execution. Defenses:

1. **Validate with a strict schema** so `__proto__`, `constructor` and `prototype` are rejected as unknown keys (measured: `unrecognized_keys` for both payloads); non-strict Zod objects drop unknown keys, and the parse of `{"a":"x","__proto__":{…}}` returned `{a:'x'}` with `({}).isAdmin` still `undefined`.
2. **Do not write generic recursive merges** of untrusted data; if you must, skip the three dangerous keys (my `safeMerge` test: `isAdminOnFreshObject: false`), or use `Object.create(null)` objects / `Map`.
3. **Prefer `structuredClone`, spread of validated objects, and libraries that are patched**: old versions of `lodash.merge`, `lodash.set`, `minimist`, `qs` and others had pollution CVEs; `npm audit` (Day 68) finds known ones.
4. Defense in depth: `node --disable-proto=delete` removes `Object.prototype.__proto__` (it does not stop `constructor.prototype` paths), and `Object.freeze(Object.prototype)` at startup turns writes into errors in strict mode but can break libraries.

> Verify: `--disable-proto=delete` availability and exact effect in your Node 22 minor version.

### Header, log and template injection

- **Header injection (CRLF).** Putting `\r\n` into a header value would let an attacker add headers or split the response. Node's `res.set` / `setHeader` **throws** `ERR_INVALID_CHAR` for such a value: in my run `GET /redir?to=a%0d%0aSet-Cookie:%20x=1` made the handler's `res.set('X-Next', …)` throw, and the result was a `500`. So Node protects you, but validate the value first so the response is a `400`/`422`, not a 500. For redirects use an allowlist of destinations (open redirects, Day 66).
- **Log injection.** A user-agent or a name containing a newline can forge a log line in a plain-text log. Structured logging (pino writes JSON, which escapes newlines) solves it; do not `console.log` user text into a log pipeline that parses lines.
- **Template injection.** If you render server-side templates, never build the *template* from user input; pass values as template data.
- **ReDoS.** A regular expression with nested quantifiers can take exponential time. I measured `/^(a+)+$/.test('a'.repeat(n) + '!')`: about 60 ms at `n=20`, 291 ms at 26 and **1117 ms at 28**, roughly doubling per extra character, while the linear `/^a+$/` took 0 ms on a 100,000-character input. One request can freeze the event loop (Day 4). Avoid nested quantifiers, cap input length in the schema (`max(…)`), and prefer parsers or Zod formats over hand-written patterns for emails and URLs.

### What parameters and escaping can and cannot do

Parameters protect **values** in SQL. They do not protect identifiers, operators, `LIMIT` expressions you build as text, or the *meaning* of a value (a `LIKE` pattern, a regex, a URL). Escaping functions are error-prone because each interpreter has its own rules. When you cannot parameterize, **restrict to a closed set** (an enum) rather than trying to clean arbitrary text.

## Code (20 min)

### A validated list query with an allowlisted sort and a safe `LIKE`

```ts
// src/modules/products/products.schema.ts
export const listQuery = z.object({
  search: z.string().trim().max(50).optional(),
  sort: z.enum(['price', 'name', 'newest']).default('newest'),
  limit: z.coerce.number().int().min(1).max(100).default(20),
}).strict();

// src/lib/sql.ts
export const likeContains = (term: string): string => `%${term.replace(/[\\%_]/g, (m) => `\\${m}`)}%`;
```

```ts
// src/modules/products/products.repository.ts
const SORTS = { price: Prisma.sql`price_minor`, name: Prisma.sql`name`, newest: Prisma.sql`created_at DESC` } as const;

export function list(q: z.infer<typeof listQuery>) {
  const where = q.search ? Prisma.sql`WHERE name ILIKE ${likeContains(q.search)}` : Prisma.empty;
  return prisma.$queryRaw<ProductRow[]>(
    Prisma.sql`SELECT id, sku, name, price_minor AS "priceMinor" FROM products ${where} ORDER BY ${SORTS[q.sort]} LIMIT ${q.limit}`,
  );
}
```

Everything the client controls (`search`, `limit`) is a parameter or a validated number; the only text inserted comes from `SORTS`, which the source file defines.

### Running a program without a shell

```ts
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';
const run = promisify(execFile);

// Only if you truly must call a program. The file name is validated first; '--' ends option parsing.
const SAFE_NAME = /^[a-z0-9][a-z0-9._-]{0,63}$/i;
export async function thumbnail(name: string): Promise<void> {
  if (!SAFE_NAME.test(name)) throw new ValidationError([{ path: 'name', message: 'invalid file name' }]);
  await run('convert', ['--', `uploads/${name}`, '-resize', '200x200', `thumbs/${name}`], { timeout: 10_000 });
}
```

### Refusing prototype-polluting keys when you must merge

```ts
const FORBIDDEN = new Set(['__proto__', 'constructor', 'prototype']);
export function mergeInto(target: Record<string, unknown>, source: Record<string, unknown>): Record<string, unknown> {
  for (const key of Object.keys(source)) {
    if (FORBIDDEN.has(key)) continue;                               // or throw: dropping silently can hide an attack
    const value = source[key];
    if (value && typeof value === 'object' && !Array.isArray(value)) {
      const child = Object.hasOwn(target, key) && typeof target[key] === 'object' && target[key] !== null ? target[key] : {};
      target[key] = mergeInto(child as Record<string, unknown>, value as Record<string, unknown>);
    } else target[key] = value;
  }
  return target;
}
```

### The payload runner

`scripts/injection-check.mjs` fires attack payloads at the routes and checks that the answers are boring: `4xx`, no database text, no slowdown.

```js
// scripts/injection-check.mjs. Usage: node scripts/injection-check.mjs [baseUrl]
// Optional: CHECK_EMAIL / CHECK_PASSWORD (any registered user) enable the authenticated checks.
const BASE = process.argv[2] ?? 'http://localhost:3000';
let failed = 0;
const ok = (name, cond, extra = '') => { console.log(`${cond ? 'ok  ' : 'FAIL'} ${name}${cond ? '' : '  -> ' + extra}`); if (!cond) failed++; };

async function call(method, path, { token, body, raw } = {}) {
  const headers = { ...(body !== undefined || raw ? { 'content-type': 'application/json' } : {}), ...(token ? { authorization: `Bearer ${token}` } : {}) };
  const t0 = performance.now();
  let res;
  try { res = await fetch(BASE + path, { method, headers, body: raw ?? (body === undefined ? undefined : JSON.stringify(body)) }); }
  catch (e) { return { status: 0, text: String(e.cause?.code ?? e.message), json: undefined, ms: performance.now() - t0 }; }   // 0 = connection reset (a WAF or endpoint-security tool may drop attack-looking requests)
  const text = await res.text();
  let json; try { json = JSON.parse(text); } catch { /* ignore */ }
  return { status: res.status, text, json, ms: performance.now() - t0 };
}
const DB_LEAK = /syntax error|unterminated|prisma|pg_|relation ".*" does not exist|SQLSTATE|at \S+ \(|node_modules/i;
const q = (s) => encodeURIComponent(s);

let token;
if (process.env.CHECK_EMAIL) {
  const r = await call('POST', '/v1/auth/login', { body: { email: process.env.CHECK_EMAIL, password: process.env.CHECK_PASSWORD } });
  token = r.json?.accessToken;
}

// 1. SQL injection payloads in every string input: never 500, never a database message, never slow
const sqlPayloads = ["' OR '1'='1", "'; select pg_sleep(3)--", "1) UNION SELECT email, password_hash FROM users--", '" OR ""="', '\\', "%", "_"];
for (const p of sqlPayloads) {
  const r = await call('GET', `/v1/products?search=${q(p)}`, { token });
  ok(`search=${JSON.stringify(p).slice(0, 34)} -> no 5xx, no DB text, fast`, r.status < 500 && !DB_LEAK.test(r.text) && r.ms < 2000, `status ${r.status}, ${Math.round(r.ms)} ms, ${r.text.slice(0, 80)}`);
}

// 2. ORDER BY is an identifier: only the allowlist works
for (const p of ['price;drop table users', 'price desc, (select 1)', 'name', '(case when 1=1 then price end)']) {
  const r = await call('GET', `/v1/products?sort=${q(p)}`, { token });
  const allowed = p === 'name';
  ok(`sort=${p.slice(0, 30)} -> ${allowed ? '200' : '4xx'}`, allowed ? r.status === 200 : r.status >= 400 && r.status < 500, `status ${r.status}`);
}

// 3. LIKE wildcards in user text are literal
const all = await call('GET', '/v1/products?limit=100', { token });
const pct = await call('GET', `/v1/products?limit=100&search=${q('%')}`, { token });
const n = (r) => (r.json?.data ?? r.json ?? []).length;
ok('search=% does not match everything', all.status === 200 && pct.status === 200 && n(pct) < n(all) || n(all) === 0, `all=${n(all)} pct=${n(pct)}`);

// 4. Operator objects where a string is expected (NoSQL-style and Prisma-style operators)
for (const body of [{ email: { $ne: null }, password: { $ne: null } }, { email: 'a@b.co', password: { not: '' } }, { email: ['a@b.co'], password: 'x' }, { email: "' OR '1'='1", password: "' OR '1'='1" }]) {
  const r = await call('POST', '/v1/auth/login', { body });
  ok(`login ${JSON.stringify(body).slice(0, 50)} -> 4xx, never 200/5xx`, r.status >= 400 && r.status < 500, `status ${r.status}`);
}

// 5. Prototype pollution keys are rejected (strict schemas) and do not change behaviour
for (const raw of ['{"email":"a@b.co","password":"x","__proto__":{"isAdmin":true}}', '{"email":"a@b.co","password":"x","constructor":{"prototype":{"isAdmin":true}}}']) {
  const r = await call('POST', '/v1/auth/login', { raw });
  ok(`login with ${raw.includes('__proto__') ? '__proto__' : 'constructor.prototype'} key -> 422`, r.status === 422, `status ${r.status}`);
}
const me = token ? await call('GET', '/v1/me', { token }) : null;
if (me) ok('/v1/me has no isAdmin after pollution attempts', !('isAdmin' in (me.json ?? {})) && me.json?.role !== 'admin', me.text.slice(0, 80));

// 6. Ids: a UUID parameter takes a UUID only
for (const id of ['1 or 1=1', "x'--", '%00']) {
  const r = await call('GET', `/v1/products/${q(id)}`, { token });
  ok(`product id ${JSON.stringify(id)} -> 4xx`, r.status >= 400 && r.status < 500 && !DB_LEAK.test(r.text), `status ${r.status}`);
}
console.log(`\n${failed ? 'FAILED' : 'PASSED'}: ${failed} failure(s)`);
process.exit(failed ? 1 : 0);
```

I ran this script against two stand-in Express 5 servers: a hardened one (Zod schemas, allowlisted sort, escaped `LIKE`, strict login body) printed `PASSED: 0 failure(s)` with 21 checks; a naive one (string-built queries that fail with a database message on a quote, a login that accepts operator objects, no `.strict()`) printed `FAILED: 13 failure(s)`. It has **not** been run against a real Stockroom.

> One surprise while testing: on this machine, requests whose path contained traversal signatures such as `..%2F..%2Fboot.ini` or `..%2Fetc%2Fshadow` were reset by something between the client and my server (the same path with a harmless name worked, and my server never answered). Endpoint-security software or a WAF can drop attack-looking requests before your code sees them. That is why the script maps a network error to status `0` instead of crashing, and why traversal tests (Day 68) are best written as unit tests of the path-handling function.

## Build (20 min)

**Goal:** Stockroom's list, search and login routes survive the payload script, and every raw SQL call in the code base is justified.

**Steps**

1. Add `listQuery` (strict, enum sort, limit `1..100`, `search` max 50) to the products list route and use the `SORTS` allowlist for `ORDER BY` in the repository. If the route uses `findMany`, use `orderBy: { priceMinor: 'asc' }` built from a lookup table; the principle is the same.
2. Implement `likeContains` in `src/lib/sql.ts` and use it for `search`. Write a unit test: `likeContains('50%_off')` is `'%50\\%\\_off%'`; a database test shows `search=%` returns fewer rows than no search.
3. Make the login body schema `.strict()` with `z.string()` for both fields and a max length (254 and 200). Prove with a test that `{"email":{"not":""},"password":"x"}` returns `422`, and add the same kind of test for the register route.
4. Search `src/` for `queryRawUnsafe`, `executeRawUnsafe`, `Prisma.raw` and `$queryRaw` (for example `grep -rn "RawUnsafe\|Prisma.raw\|queryRaw" src`) and write `docs/sql-inventory.md` listing every raw call with its inputs and why each is safe (parameter, allowlist, constant). Convert any `…Unsafe` call that concatenates input into a tagged template.
5. Add a rule to your lint or review checklist: no template literal passed to `$queryRawUnsafe`; no `exec` with input; no `req.body` passed straight into `where`, `data` or a merge.
6. Add `scripts/injection-check.mjs`; run it with `CHECK_EMAIL` and `CHECK_PASSWORD` of a test user. Save the output in `docs/audit/day-065.txt`. Fix any failures and re-run.
7. Write a unit test for `mergeInto` showing that `JSON.parse('{"__proto__":{"isAdmin":true}}')` merged into `{}` leaves `({}).isAdmin` undefined. In the test, delete `Object.prototype.isAdmin` in `afterEach` so a failure cannot poison other tests.
8. Add a finding or two to `docs/security-findings.md` (Day 64): what you fixed today and what remains.

**Acceptance criteria**

```bash
node scripts/injection-check.mjs http://localhost:3000        # PASSED: 0 failure(s)
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/v1/products?sort=price%3Bdrop%20table%20users"        # 422
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/auth/login -H 'Content-Type: application/json' -d '{"email":{"not":""},"password":"x"}'   # 422
curl -s "localhost:3000/v1/products?search=%25&limit=100" | jq '.data | length'                                  # fewer than without search
grep -rn "queryRawUnsafe\|executeRawUnsafe" src | grep '\${' | wc -l                                           # 0
```

<details>
<summary>Solution notes</summary>

- **`ORDER BY` with Prisma's client.** `orderBy: { [sortKey]: 'asc' }` with a key straight from the request is also an injection-like problem: the key must be one of the model's fields. Validate with `z.enum` and build `orderBy` from a lookup.
- **Where `search` is `contains`.** Prisma's `contains` filter escapes `%` and `_` for you (verify on your version); with raw `ILIKE` you must do it, as above. Test both against a row whose name contains `%`.
- **Why `.trim()` before `max`.** A 50-character limit counted after trimming prevents "50 spaces plus payload" from being cut in an odd place, and normalizes cache keys.
- **A flaky "slow query" check.** The `pg_sleep` payload only proves something if a vulnerable build would sleep; in a hardened build the payload is just text. Keep the timing assertion anyway: it fails loudly the day someone concatenates.
- **Zero `Unsafe` calls is not the goal.** `SET LOCAL statement_timeout = ${number}` with a constant, or an ops tool that deliberately runs reviewed SQL, can be correct; the goal is that each one is written down with its reason.
- **Do not "sanitize" by removing quotes.** Stripping characters breaks legitimate names (O'Brien) and is bypassable; parameters make it unnecessary.

</details>

## Pitfalls

- **String-building SQL** "just for this one query" (`ORDER BY`, `LIMIT`, an `IN` list) instead of an allowlist, `Prisma.join` or a validated integer.
- **`$queryRawUnsafe` with a template literal**: the word `Unsafe` is the warning.
- **Passing `req.body` or `req.query` fields straight into a Prisma `where`** without proving they are strings (operator objects).
- **Using `exec` with input**, or `spawn(..., { shell: true })`; forgetting `--` before user-supplied file names.
- **Recursive merge, `lodash.set` or "deep assign" on request data** without key checks; assuming `JSON.parse` output is safe to merge.
- **`Prisma.raw(userInput)`**: it inserts text into the SQL.
- **Trusting the client's types** because the frontend sends strings.
- **Error messages that show the SQL or a database error** to the caller, which helps the attacker (Day 25 hides them).
- **Blocklists** (`if (input.includes('DROP'))`) instead of allowlists and parameters.
- **Forgetting second-order injection**: a stored value (a name saved safely) later concatenated into a query or a command by another job.
- **Hand-written regular expressions** with nested quantifiers on user text, with no length limit.
- **A database role with owner or superuser rights** for the web application.
- **Believing an ORM makes SQL injection impossible**: raw escape hatches, operator objects and identifier building remain.

## Interview corner

**1. [J] What is SQL injection and how do you prevent it?**
Untrusted input is concatenated into SQL, so the input changes the statement. Prevent it with parameterized queries (values sent separately from the statement), an ORM or query builder used correctly, input validation, and a least-privilege database role.
*Follow-up: why do parameters work?* The statement is parsed with placeholders first and the values are bound afterwards as data, so a value cannot add keywords or operators.

**2. [J] Can you parameterize a table name, a column name or `ORDER BY`?**
No, a parameter is a value. Identifiers and keywords must come from your own code: map a validated public name (an enum) to a fixed SQL fragment.
*Follow-up: what happens if you send the column name as a parameter?* The statement still runs but sorts by a constant string; it silently does nothing useful.

**3. [M] What is NoSQL or operator injection and does it affect SQL databases?**
The attacker sends an object with operators (`{"$ne": null}`) where the code expected a string, changing the meaning of a filter. It is not specific to MongoDB: Prisma's `where` accepts `{ not: '' }` or `{ startsWith: 'b' }`, so `findFirst({ where: { email: req.body.email } })` matches any user if `email` is an object. The defense is to validate types (Zod `z.string()`) before building the query.
*Follow-up: how did Express 4's query parser make it worse?* It parsed `?email[$ne]=x` into a nested object by default; Express 5 uses the simple parser, which does not.

**4. [M] Why is `child_process.exec` dangerous and what do you use instead?**
`exec` runs the string through a shell, so metacharacters in input (`;`, `&`, `|`, `$()`, newlines) start extra commands. Use `execFile` or `spawn` without a shell and pass arguments as an array; validate arguments, use `--` before user paths, set a timeout, run with least privilege; better still, use a library.
*Follow-up: is `execFile` always safe?* Not if the program itself interprets arguments dangerously (options, `-exec`), so validate and separate options from data.

**5. [M] What is prototype pollution and how can a Node API be affected?**
An attacker adds properties to `Object.prototype` by supplying `__proto__` (or `constructor.prototype`) keys to a function that merges or assigns recursively; all objects then inherit the property. It can alter logic (`isAdmin`), crash the process or chain into code execution. Prevent it with strict schemas, safe merge functions that skip those keys, `Map` or null-prototype objects for dictionaries, patched libraries, and optionally `--disable-proto`.
*Follow-up: why can `JSON.parse` deliver `__proto__`?* It creates an own property with that name; the pollution happens when later code writes through it.

**6. [M] What is ReDoS?**
A regular expression whose matching time grows exponentially on crafted input (nested quantifiers like `(a+)+`) blocks the single-threaded event loop. Avoid ambiguous patterns, limit input length, use linear-time parsers or validated formats, and test patterns against long near-matching strings.
*Follow-up: how bad is it in Node?* One request can stall every request on that process (I measured 1.1 s at 28 characters and doubling per character).

**7. [S] Review: an endpoint `GET /reports?table=sales&sort=amount&dir=desc` builds SQL by string. What do you change?**
Replace `table` with an enum mapped to known tables, `sort` with an enum mapped to column fragments, `dir` with `asc|desc`; use parameters for all values including `LIMIT`/`OFFSET` (validated integers with maxima); run the query under a read-only role with a statement timeout; add the endpoint to the payload script; make errors generic; and consider whether the endpoint should exist at all or be a fixed set of reports.
*Follow-up: how do you roll it out safely?* Ship the validation first (it only rejects bad input), compare logs for rejected values, then remove the string building.

## In a real codebase

This service contains both the safe patterns and an intentional exception, which makes it a good reading exercise. In [src/modules/analytics-core/analytics-holders.ts](../../../../src/modules/analytics-core/analytics-holders.ts) the raw queries are `Prisma.sql` templates: `${from}` is a bound parameter and the list of instruments goes through `Prisma.join(batch)`, which is exactly the "IN list" rule above. In [src/modules/fund-series/fund-series.store.ts](../../../../src/modules/fund-series/fund-series.store.ts) `queryArrays` builds identifiers with `Prisma.raw` (`"${tableName}"` and the `array_agg(…)` list). That is the dangerous call, and it is safe here for the reason the lesson gives: every caller passes a string literal (`'FundAum'`, `'FundNav'`, …) and a column map written in the same file, so no request data can reach it; the values (`from`, the fund list) stay parameters. A future caller that passed a query parameter as `tableName` would turn it into an injection, so the function should stay private to the module.

The second exception is deliberate and documented. [src/modules/diagnostics/diagnostics.service.ts](../../../../src/modules/diagnostics/diagnostics.service.ts) runs ad-hoc SQL on purpose (an operations tool) and uses `$queryRawUnsafe`, because the SQL *is* the input. Its comment lists four layers instead of trusting one: the first keyword must be `SELECT`/`WITH`/`VALUES`/`TABLE`/`EXPLAIN`/`SHOW`; a denylist blocks functions that act even in a read-only transaction; Prisma's extended protocol makes PostgreSQL refuse a second statement (the behaviour I measured above for `$executeRawUnsafe`); and everything runs in a `READ ONLY` transaction with a statement timeout. The route is also behind its own key (Day 62). A denylist alone would be weak, which is why it is only the second of four layers; the real guarantee is the read-only transaction. Because the gateway pattern gives the service no per-user identity checks of its own, this endpoint's safety rests on its key and on network placement as much as on the SQL checks.

A search of `src/` finds no use of `child_process`, so the command-injection section has nothing to audit here; and the HTTP side validates with Zod at the edge (CLAUDE.md §8), which is the control that stops operator objects and unknown keys.

## Further reading

- OWASP, "SQL Injection Prevention Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- OWASP, "Query Parameterization Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html
- OWASP, "OS Command Injection Defense Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html
- Prisma documentation, "Raw queries" (tagged templates, `Prisma.sql`, `$queryRawUnsafe`): https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries
- Node.js documentation, `child_process.execFile` and `--disable-proto`: https://nodejs.org/api/child_process.html and https://nodejs.org/api/cli.html
- Snyk, "Prototype pollution" learning material: https://learn.snyk.io/lesson/prototype-pollution/

Next: [Day 66: CORS, CSRF and security headers](day-066-cors-csrf-headers.md)
