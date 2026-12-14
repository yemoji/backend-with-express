# Day 6: Modules and TypeScript for Node

**Day 6 · Phase 0: The server runtime · Week 1 · Level: Junior**

## Goal

By the end of today you can:

- explain how CommonJS and ES modules differ in loading, syntax, caching and scope, and how they interoperate;
- read and write the `package.json` fields that control modules (`type`, `exports`, `imports`, `main`, `engines`);
- set up a strict TypeScript + ESM Node project, run it with `tsx` and type-check it with `tsc`, and say exactly what each tool does.

## Recall (10 min)

1. (Yesterday) What does this print in an ES module: `process.nextTick(() => console.log('a')); Promise.resolve().then(() => console.log('b'));`? And in CommonJS?
2. (Two days ago) Which phase runs `setImmediate` callbacks, and which tasks use the libuv thread pool?
3. (Four days ago) What is the difference between a strong and a weak ETag?

<details>
<summary>Answers</summary>

1. ES module: `b`, then `a` (the module runs inside a promise job, so microtasks drain first). CommonJS: `a`, then `b`.
2. The check phase. The thread pool serves most `fs` operations, `dns.lookup`, async `crypto` such as `pbkdf2`/`scrypt`, and `zlib`; sockets do not use it.
3. A strong ETag (`"abc"`) means the bytes are identical; a weak one (`W/"abc"`) means the content is semantically equivalent, though bytes may differ.

</details>

## Concept (25 min)

### Why modules exist

A module is a file with its own scope. Without modules every script shares one global namespace, and names collide. Node has two module systems, because JavaScript got its official one (ES modules) about a decade after Node invented its own (CommonJS). You will meet both in real projects, in dependencies and in interviews, so you need to know both.

### CommonJS (CJS)

```js
// math.cjs
const PI = 3.14159;
function area(r) { return PI * r * r; }
module.exports = { area };

// app.cjs
const { area } = require('./math.cjs');
console.log(area(2));
console.log(__dirname, __filename);     // available, injected by Node
```

How it works: Node wraps each file in a function `(exports, require, module, __filename, __dirname) => { … }` and calls it. `require` is an ordinary **synchronous function**:

1. Resolves the path (relative file, or a package in `node_modules`).
2. Reads, compiles and runs the file (once).
3. Stores `module.exports` in a **cache** keyed by the resolved filename and returns it. A second `require` of the same file returns the cached object without running the file again.

Consequences:

- Loading is synchronous. It blocks while reading from disk, which is fine at startup and a bug inside a request handler.
- `require` can be called anywhere, with computed strings (`require(\`./plugins/${name}\`)`).
- Imports are **copies of the value at that moment** (for primitives). If `math.cjs` later changes `module.exports.count`, a previously destructured `count` does not change.
- **Circular dependencies** give you a partly filled `module.exports` of the module still loading, so you get `undefined` where you expect a function. This is a classic bug.
- Files are in sloppy mode unless you write `'use strict'`.

### ES modules (ESM)

```js
// math.js  (with "type": "module" in package.json)
export const PI = 3.14159;
export function area(r) { return PI * r * r; }

// app.js
import { area } from './math.js';          // the extension is REQUIRED in Node
import fs from 'node:fs';                  // built-ins: use the node: prefix
console.log(area(2), import.meta.dirname, import.meta.filename);
const config = await loadConfig();         // top-level await
```

How it differs:

- **Static structure.** `import` and `export` declarations are analysed before any code runs. Node builds a graph of the whole program, then loads and links it, then evaluates it in dependency order. Because the structure is static, tools can detect unused exports and a missing export is an error *at link time*, not at call time.
- **Asynchronous loading.** The loader is async; the module graph is fetched without blocking per import. `import()` is a function-like expression returning a promise, for dynamic loading.
- **Live bindings.** An imported name is a read-only *view* of the exporting module's variable. If the exporter changes it, importers see the new value.
- **Strict mode always.** `this` at the top level is `undefined`.
- **No `require`, `module`, `__dirname`, `__filename`.** Use `import.meta.dirname` and `import.meta.filename` (available since Node 20.11 / 21.2) or `import.meta.url` with `fileURLToPath`.
- **File extensions and directory imports.** Relative imports must name the file with its extension (`./math.js`); `./utils` as a directory with an `index.js` does **not** resolve in ESM. This surprises people coming from bundlers.
- **Top-level `await`.** Allowed in ESM. A module that awaits delays modules that import it until it settles. Use it for startup work such as loading config, never for work that can hang without a timeout.
- **JSON.** `import data from './x.json' with { type: 'json' }`. The `with` import-attributes syntax is required for JSON in current Node. (TypeScript's `resolveJsonModule` also supports it.)

> Verify: the import-attributes syntax is `with { type: 'json' }` in Node 22; older Node 18/20 releases accepted `assert { type: 'json' }`. Check your version's `esm` documentation.

### How Node decides which system a file uses

| Signal | Result |
| ------ | ------ |
| File ends with `.mjs` | ESM |
| File ends with `.cjs` | CommonJS |
| File ends with `.js` | Look at the nearest `package.json`: `"type": "module"` → ESM; `"type": "commonjs"` or no field → CommonJS |
| No file (`--input-type`, stdin, `-e`) | CommonJS unless `--input-type=module` |

This course sets `"type": "module"` in every project. So do this repository and almost every modern Node service.

### Interoperability

- **ESM importing CJS** works. The CJS module's `module.exports` becomes the default import: `import pkg from 'cjs-package'`. Named imports from CJS work only when Node can detect them statically from the source, and the detection is a heuristic; when it fails, use the default import and destructure.
- **CJS requiring ESM** was impossible for years, because `require` is synchronous and ESM loading is not. Node 22 can `require()` an ES module **if the module graph has no top-level `await`**; the result is the module namespace object. Before that you had to use `await import()`.

> Verify: `require(esm)` is enabled by default from Node 22.12 (experimental warning) and stable in later releases. Check the Node docs for your installed version.

- **Dual packages** publish both builds, selected through the `exports` field. They are hard to get right (the same package loaded twice as two different instances), which is why many libraries now publish ESM only.

### The `package.json` fields that matter

```json
{
  "name": "stockroom",
  "private": true,
  "type": "module",
  "engines": { "node": ">=22" },
  "exports": {
    ".": { "types": "./dist/index.d.ts", "import": "./dist/index.js", "require": "./dist/index.cjs" },
    "./utils": "./dist/utils.js"
  },
  "imports": {
    "#config": "./src/config/env.js"
  },
  "scripts": { "dev": "tsx watch src/server.ts" }
}
```

- **`type`**: the module system for `.js` files, above.
- **`main`**: the legacy entry file of a package. Superseded by `exports`.
- **`exports`**: the **public API of a package**. If present, *only* the listed paths can be imported from outside; everything else is private, and `import 'pkg/dist/secret.js'` fails with `ERR_PACKAGE_PATH_NOT_EXPORTED`. Keys can be conditions (`import`, `require`, `types`, `default`, `node`) that select a file by how it is loaded.
- **`imports`**: private aliases starting with `#`, only visible inside the package (`import cfg from '#config'`). A standard way to get short import paths without a bundler.
- **`engines`**: documents the supported Node range. npm only warns unless `engine-strict` is set.
- **`private: true`**: prevents accidentally publishing an application to the npm registry.
- **`scripts`**: commands run with `npm run <name>`. npm adds `node_modules/.bin` to the path, so locally installed tools such as `tsx` can be called by name.

### `node:` prefix and built-ins

Write `import fs from 'node:fs'`. The `node:` prefix says "this is a built-in, not a package from `node_modules`", prevents a malicious or accidental package named `fs` from shadowing it, and for some modules (`node:test`, `node:sqlite`) is mandatory.

### TypeScript: what it is and what it is not

TypeScript is JavaScript with a **type layer** that exists only at development time. The compiler checks types and then *erases* them; the runtime never sees them. Therefore:

- A type annotation does **not** validate anything at runtime. `const body = req.body as Product` does not check `req.body`; incoming JSON can be anything. That is why you validate at the edge with Zod (Day 31), then derive static types from the schemas.
- "It compiled" means "the types are consistent with each other", not "the data is correct".

Three tools get involved, and confusing them causes most TypeScript setup trouble:

| Tool | What it does | Type checks? | Emits JS? |
| ---- | ------------ | ------------ | --------- |
| `tsc` | The official compiler | **Yes** | Yes (unless `noEmit`) |
| `tsx` | Runs `.ts` files directly by stripping types with esbuild, adds ESM/CJS interop and `tsconfig` path handling, has a `watch` mode | **No** | In memory |
| Node itself | Since 22.18 can run `.ts` files with only erasable syntax (type annotations), without a flag; earlier 22.x needs `--experimental-strip-types` | **No** | In memory |

> Verify: unflagged type stripping arrived in Node 22.18 (and 23.6). It supports only "erasable" syntax: `enum`, `namespace` with values and constructor parameter properties are not supported without `--experimental-transform-types`. Imports must use the `.ts` extension. Check `node --help` and the Node "TypeScript" documentation for your version.

The workflow you use for the whole course:

```text
development:   tsx watch src/server.ts        run instantly, no type checking
checking:      tsc --noEmit                   type check only (run in CI and before commits)
production:    tsc -p tsconfig.json  →  node dist/server.js     compile once, run plain JS
```

Why not run `tsx` in production? It adds startup cost and memory, and it checks nothing. Compiling to JavaScript gives you a type-checked artifact and plain Node at runtime.

### A `tsconfig.json` for a Node ESM service

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "lib": ["ES2023"],
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "src",
    "outDir": "dist",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "verbatimModuleSyntax": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "sourceMap": true
  },
  "include": ["src"]
}
```

What the key options do:

- **`module` and `moduleResolution`: `NodeNext`.** Makes TypeScript follow Node's real rules: the file's module system comes from `package.json`/extension, and relative imports must carry an extension. **You write `import { x } from './x.js'` in a `.ts` file**, and TypeScript understands that `./x.js` means `./x.ts`. It looks wrong at first; it is correct, because the extension must be the one that exists *after* compilation.
- **`strict: true`.** Turns on `strictNullChecks`, `noImplicitAny`, `strictFunctionTypes` and more. Always on for new code.
- **`noUncheckedIndexedAccess`.** `array[i]` and `record[key]` have type `T | undefined`, which matches reality.
- **`verbatimModuleSyntax`.** Forces you to write `import type { X }` for type-only imports, so the emitted JavaScript matches your source exactly.
- **`target`.** The JavaScript version to emit. Node 22 supports ES2023 and beyond; do not downlevel async/await.
- **`skipLibCheck`.** Skips checking `.d.ts` files in `node_modules`, which speeds up checks and avoids errors in dependencies you cannot fix.

Use `import type { Request } from 'express'` for types and `import express from 'express'` for values. With `verbatimModuleSyntax` this is enforced, and the type import is erased from the output.

## Code

### See the difference between CJS and ESM

`cjs-demo.cjs`:

```js
console.log(typeof require, typeof module, typeof __dirname);   // function object string
console.log(this === module.exports);                            // true
const a = require('./counter.cjs');
const b = require('./counter.cjs');
console.log(a === b);                                            // true: cached
```

`counter.cjs`:

```js
console.log('counter.cjs is evaluating'); // printed only once
module.exports = { count: 0 };
```

`esm-demo.mjs`:

```js
import { count, increment } from './counter.mjs';

console.log(typeof require, typeof module, typeof __dirname);   // undefined undefined undefined
console.log(this);                                               // undefined
console.log(count);                                              // 0
increment();
console.log(count);                                              // 1: a live binding
console.log(import.meta.dirname);

const { default: os } = await import('node:os');                 // dynamic import + top-level await
console.log(os.platform());
```

`counter.mjs`:

```js
export let count = 0;
export function increment() { count++; }
```

Run them:

```bash
node cjs-demo.cjs
node esm-demo.mjs
```

Expected output for the first:

```text
function object string
true
counter.cjs is evaluating
true
```

Expected output for the second (the directory and platform differ):

```text
undefined undefined undefined
undefined
0
1
/home/you/express-lab/stockroom/day06
linux
```

### A strict TypeScript ESM project from zero

```bash
cd ~/express-lab/stockroom
npm init -y
npm pkg set type=module private=true
npm pkg set engines.node=">=22"
npm install --save-dev typescript tsx @types/node
mkdir -p src
```

`src/greet.ts`:

```ts
export interface Greeting {
  readonly name: string;
  readonly at: Date;
}

export function greet(name: string): Greeting {
  return { name, at: new Date() };
}
```

`src/index.ts`:

```ts
import { greet } from './greet.js';
import type { Greeting } from './greet.js';

const g: Greeting = greet('stockroom');
console.log(`hello ${g.name} at ${g.at.toISOString()}`);

const names = ['a', 'b'];
const first = names[0]; // type: string | undefined, thanks to noUncheckedIndexedAccess
console.log(first?.toUpperCase());
```

Add the scripts:

```bash
npm pkg set scripts.dev="tsx watch src/index.ts"
npm pkg set scripts.typecheck="tsc --noEmit"
npm pkg set scripts.build="tsc -p tsconfig.json"
npm pkg set scripts.start="node dist/index.js"
```

Create `tsconfig.json` with the content shown above, then:

```bash
npm run typecheck      # no output means success
npm run dev            # starts, prints the greeting, then waits for changes (Ctrl+C)
npm run build && npm start
```

Expected from `npm start`:

```text
hello stockroom at 2026-12-10T08:00:00.000Z
A
```

Now prove that `tsx` does not type-check. Change `greet('stockroom')` to `greet(42)` and run:

```bash
npm run dev     # still runs: tsx ignores the error
npm run typecheck
# src/index.ts(4,23): error TS2345: Argument of type 'number' is not assignable to parameter of type 'string'.
```

## Build (20 min)

**Goal:** convert the lab to TypeScript strict + ESM, move the Day 3 server into it, and add the scripts you will use for the rest of the course.

**Steps**

1. In `~/express-lab/stockroom`, set up the project as shown above: `package.json` (`type: module`, `private`, `engines`), `tsconfig.json`, and the scripts `dev`, `typecheck`, `build`, `start`.
2. Move the Day 3 server to `src/server.ts` in TypeScript. Split it into `src/products.ts` (the data and a typed `Product` interface), `src/http-helpers.ts` (`sendJson`, `etagFor`, `etagMatches`) and `src/server.ts` (the `http.createServer` and `listen`). Use `import type` where you import only types.
3. Add the `PORT` from `process.env.PORT` with a default of 3000, parsed to a number. (Day 11 and Day 33 improve this.)
4. Add `.gitignore` (`node_modules`, `dist`, `.env`, `data/*.tmp`) and `.nvmrc` containing `22`.
5. Run `npm run typecheck` and `npm run build`; run the compiled server with `npm start`.

**Acceptance criteria**

```bash
npm run typecheck        # exits 0
npm run dev &            # then:
curl -s localhost:3000/health                      # {"status":"ok"}
curl -si localhost:3000/products | grep -i etag    # an ETag header
npm run build && node dist/server.js &
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products    # 200 from the compiled output too
```

Also: `grep -R "require(" src` finds nothing, and every relative import in `src` ends with `.js`.

<details>
<summary>Solution</summary>

`src/products.ts`:

```ts
export interface Product {
  readonly id: number;
  readonly sku: string;
  readonly name: string;
  readonly priceMinor: number;
}

export const products: readonly Product[] = [
  { id: 1, sku: 'BOLT-1', name: 'Bolt', priceMinor: 125 },
  { id: 2, sku: 'NUT-1', name: 'Écrou', priceMinor: 40 },
];
```

`src/http-helpers.ts`:

```ts
import { createHash } from 'node:crypto';
import type { ServerResponse } from 'node:http';

export function sendJson(
  res: ServerResponse,
  status: number,
  value: unknown,
  extraHeaders: Record<string, string> = {},
): void {
  const body = JSON.stringify(value);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
    ...extraHeaders,
  });
  res.end(body);
}

export function etagFor(body: string): string {
  return `"${createHash('sha1').update(body).digest('base64url')}"`;
}

export function etagMatches(header: string | undefined, etag: string): boolean {
  if (!header) return false;
  if (header.trim() === '*') return true;
  const strip = (tag: string): string => tag.trim().replace(/^W\//, '');
  return header.split(',').some((candidate) => strip(candidate) === strip(etag));
}
```

`src/server.ts`:

```ts
import http from 'node:http';

import { etagFor, etagMatches, sendJson } from './http-helpers.js';
import { products } from './products.js';

const port = Number(process.env.PORT ?? 3000);

const server = http.createServer((req, res) => {
  if (req.method === 'GET' && req.url === '/health') {
    return sendJson(res, 200, { status: 'ok' }, { 'Cache-Control': 'no-store' });
  }

  if (req.method === 'GET' && req.url === '/products') {
    const body = JSON.stringify(products);
    const etag = etagFor(body);
    const headers = {
      ETag: etag,
      'Cache-Control': 'private, max-age=0, must-revalidate',
      Vary: 'Accept-Encoding',
    };
    if (etagMatches(req.headers['if-none-match'], etag)) {
      res.writeHead(304, headers);
      res.end();
      return;
    }
    res.writeHead(200, {
      ...headers,
      'Content-Type': 'application/json; charset=utf-8',
      'Content-Length': Buffer.byteLength(body),
    });
    res.end(body);
    return;
  }

  sendJson(res, 404, { error: 'not found' });
});

server.listen(port, () => console.log(`listening on :${port}`));
```

Details worth noticing: `req.headers['if-none-match']` has the type `string | undefined`, which is exactly what `etagMatches` accepts; the `return sendJson(...)` lines return `void` from a callback that is typed to return `void`, which is allowed; `readonly Product[]` stops code from mutating the sample data by accident.

</details>

## Pitfalls

- **Forgetting the `.js` extension in TypeScript relative imports** under `NodeNext`. The error is `TS2835`. Node will not find `./x` at runtime even if the editor does.
- **Mixing `require` into an ESM project.** `ReferenceError: require is not defined in ES module scope`. Use `import`, or `createRequire(import.meta.url)` as an escape hatch.
- **Using `__dirname` in ESM.** Same family of error. Use `import.meta.dirname`.
- **A `.js` file in an ESM project that is actually CommonJS**, or the other way around: `SyntaxError: Cannot use import statement outside a module`. Check `type` in the nearest `package.json`.
- **Believing types validate data.** `as Product` on `req.body` silences the compiler and checks nothing.
- **Running `tsx` in production and calling it "type-checked".** It is not.
- **Relying on a dependency's deep import path** that its `exports` field does not list. It breaks on upgrades.
- **Circular imports.** In ESM they produce `ReferenceError: Cannot access 'x' before initialization` (temporal dead zone); in CJS, `undefined`. Break the cycle by extracting shared code.
- **Top-level `await` that can hang** (a database that is down) with no timeout: the process neither starts nor fails.

## Interview corner

**1. [J] What are the differences between CommonJS and ES modules?**
CommonJS uses `require` and `module.exports`, loads synchronously and caches the exported object; ES modules use `import`/`export`, have a static structure analysed before execution, load asynchronously, support live bindings and top-level `await`, are always in strict mode and need file extensions in relative imports. Node chooses by file extension or the `type` field in `package.json`.
*Follow-up: how do you get `__dirname` in ESM?* `import.meta.dirname` in current Node, or `fileURLToPath(new URL('.', import.meta.url))`.

**2. [J] What does `tsc` do that `tsx` does not?**
`tsc` type-checks the code and can emit JavaScript. `tsx` strips the types and runs the code immediately for fast development, but does not check types. So I use `tsx` to run in development and `tsc --noEmit` in CI and before commits, and I build with `tsc` for production.
*Follow-up: do TypeScript types exist at runtime?* No, they are erased, so external data still needs runtime validation.

**3. [J] What is `package.json` `"type": "module"`?**
It tells Node to treat `.js` files in that package as ES modules instead of CommonJS. `.mjs` and `.cjs` always override it.
*Follow-up: how do you use a CommonJS-only library in such a project?* `import lib from 'lib'`; the whole `module.exports` becomes the default import.

**4. [M] What does the `exports` field do, and why is it important for library authors?**
It defines the package's public entry points and conditions: which file is loaded for `import` vs `require`, which types file applies, and which subpaths are allowed. Anything not listed cannot be imported by consumers, so internals stay private and can change without breaking users. Without `exports`, every file in the package is reachable and effectively public API.
*Follow-up: what is the dual package hazard?* A package that ships both an ESM and a CJS build can be loaded twice in one process as two separate module instances, with separate state, so `instanceof` checks and singletons break.

**5. [M] Why do you write `./x.js` when the file is `x.ts`?**
With `moduleResolution: NodeNext`, TypeScript models Node's real behavior: an ESM import must name the file that exists at runtime, and after compilation that file is `x.js`. TypeScript maps `./x.js` back to `./x.ts` during type checking. If you wrote `./x`, the compiled output would fail at runtime.
*Follow-up: and with a bundler?* Bundlers resolve extensionless paths themselves, so bundler-oriented configs (`moduleResolution: Bundler`) allow them; a plain Node service has no bundler, so use `NodeNext`.

**6. [M] What happens with circular imports in ESM versus CommonJS?**
In CommonJS, `require` returns the partially populated `module.exports` of the module that is still loading, so you may see missing properties. In ESM, bindings exist from link time but are uninitialized until their module evaluates, so touching one early throws a `ReferenceError` (temporal dead zone); functions declared with `function` are hoisted and usable. The remedy is the same in both: remove the cycle by extracting shared code into a third module, or by importing lazily inside functions.
*Follow-up: how do you find cycles?* A dependency-analysis tool in CI, or an ESLint rule that detects import cycles.

**7. [S] Your team wants to publish an internal library used by CJS and ESM services. What do you do?**
First check whether the consumers can all be ESM, since Node 22 can load synchronous ESM with `require`; a single ESM build is much simpler and avoids the dual package hazard. If CJS consumers cannot migrate, I ship two builds from one source, map them in `exports` with `import`/`require`/`types` conditions, keep state out of module scope (so loading both copies is harmless), test both entry points in CI, and publish type declarations for both. I document the supported Node range in `engines`.
*Follow-up: what breaks if you publish TypeScript source instead of compiled output?* Consumers need a compiler and matching `tsconfig`; type stripping in Node does not support all syntax and does not run for files inside `node_modules` by default.

> Verify: Node refuses to strip types from files under `node_modules`; confirm in the current Node "TypeScript" documentation.

**8. [S] Why compile TypeScript for production rather than run it with `tsx`?**
A compile step gives a checked artifact: `tsc` fails the build on type errors, the container runs plain JavaScript with lower startup time and memory, source maps give stack traces, and the production image does not need the TypeScript toolchain or a runtime transformer as a dependency. `tsx` is a developer convenience; it does not check and adds moving parts to production.
*Follow-up: what do you lose?* Edit-run speed in development (so use `tsx` there), and you must keep `tsconfig` output paths consistent with how the app finds assets such as `.sql` or `.proto` files, which `tsc` does not copy.

## In a real codebase

This repository's [tsconfig.json](../../../../tsconfig.json) is the same shape as the one in this lesson: `module` and `moduleResolution` are `NodeNext`, `strict` is on, and `noUncheckedIndexedAccess` and `verbatimModuleSyntax` are enabled. [package.json](../../../../package.json) declares `"type": "module"`, which is why source files import siblings with a `.js` extension, as in `src/server.ts` (`import { app } from './app.js'`). The scripts show the split from today: `dev` runs `tsx watch --env-file=.env src/server.ts` (fast, no type check), `build` runs `tsc -p tsconfig.json` (type check and emit to `dist`) and `start` runs `node --env-file=.env dist/server.js`, the compiled output with Node's built-in env-file loading. The `engines` field there says `>=20`, while this course targets Node 22; that is a reminder that `engines` is documentation of what you test on, and it is only as true as your CI.

## Further reading

- Node.js docs, Modules: ECMAScript modules: https://nodejs.org/api/esm.html
- Node.js docs, Modules: Packages (`exports`, `imports`, `type`): https://nodejs.org/api/packages.html
- TypeScript handbook, "Modules reference" (`NodeNext`): https://www.typescriptlang.org/docs/handbook/modules/reference.html
