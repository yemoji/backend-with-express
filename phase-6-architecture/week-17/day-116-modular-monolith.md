# Day 116: Modular monolith: module boundaries, shared kernel

**Day 116 · Phase 6: Architecture · Week 17 · Level: Senior**

## Goal

By the end of today you can:

- explain what a modular monolith is, how it differs from a layered monolith and from microservices, and why it is a common senior recommendation for a new system;
- give each Stockroom module a **public entry point**, private internals and its own tables, and **enforce** it: a lint rule that catches deep imports (including the ones the built-in rule misses) and a check that the module graph has no cycles;
- decide how modules talk (direct calls, in-process events, shared read models), what belongs in a **shared kernel**, and what the path to extracting a module into a service looks like.

## Recall (10 min)

1. (Day 115) What is a bounded context? Name two of Stockroom's and what "product" means in each.
2. (Day 113) What is a composition root, and which file plays that role in Stockroom?
3. (Day 85) Why must a job handler be idempotent, and what makes a job run twice?

<details>
<summary>Answers</summary>

1. A boundary inside which one model and one vocabulary are consistent. In Catalog a product is a sellable item (SKU, name, current price); in Inventory it is a quantity on a shelf with a movement ledger; in Ordering it is a line with the price at the time of ordering.
2. The single place near the entry point that creates the long-lived objects and wires them together (config, clients, repositories, services, routers), and closes them on shutdown. In Stockroom, `src/composition.ts`, called by `src/server.ts` (and a smaller root for `src/worker.ts`).
3. Queues deliver at least once: a worker can crash after doing the work and before acknowledging, a lock can expire while a slow job is still running (stalled job), or a retry follows a timeout that actually succeeded. The handler must produce the same effect when it runs again, for example by recording a processed key or making the write conditional.

</details>

## Concept (25 min)

> Measured on Node 22.20 on Windows with ESLint 10.17, typescript-eslint 8.75 and TypeScript 6.0, on a three-module skeleton (catalog, inventory, orders).

### Three ways to organise one deployable

```text
layered monolith               modular monolith                     microservices
(by technical layer)           (by business capability)             (by capability, separate processes)

src/controllers/*              src/modules/catalog/   index.ts      catalog-svc   (own DB)
src/services/*                 src/modules/inventory/ index.ts      inventory-svc (own DB)
src/repositories/*             src/modules/orders/    index.ts      orders-svc    (own DB)
one schema, anyone joins       src/shared/  (shared kernel)         network calls, events, sagas
                               one process, one database
```

- A **layered monolith** groups code by kind. Every feature touches every folder, and any service can call any repository or join any table. After a few years it becomes a "big ball of mud": everything depends on everything, and nobody can say what a change will break.
- **Microservices** (Day 120) give hard boundaries through separate processes and databases, at the price of network calls, partial failure, distributed data and operational load.
- A **modular monolith** takes the boundaries and leaves out the distribution. Code is grouped by business capability (the bounded contexts of Day 115). Each module exposes a small public API and hides the rest, owns its data, and depends on other modules only through their public APIs and without cycles. It is still one process and one deployment.

Why seniors often recommend it for a new system:

| Property | Modular monolith | Microservices |
| -------- | ---------------- | ------------- |
| Call between modules | a function call (nanoseconds; no serialization, no partial failure) | a network call (milliseconds; timeouts, retries, versioning) |
| Consistency across modules | one ACID transaction when you really need it | sagas and eventual consistency |
| Moving a boundary you got wrong | a refactor in one repository | an API migration across deployables and teams |
| Deploy | one pipeline | one per service, plus contract testing |
| Independent scaling and failure isolation | no: one process scales and fails as a whole | yes |
| Team autonomy | good up to a few teams with clear module ownership | high, once the platform exists |

Boundaries are hard to get right before you know the domain. The modular monolith lets you find them while moving them is still cheap, and extract a module later (Day 120) when a real force asks for it: a different scaling profile, an isolation requirement, a team that must deploy on its own schedule.

### The rules of a module

1. **One public entry point.** `modules/catalog/index.ts` exports what other modules may use: functions or a facade object, DTO types, events. Everything else (services, repositories, adapters, schemas) is internal, even if TypeScript would let you import it.
2. **No deep imports.** `orders` may import `../catalog/index.js`, never `../catalog/internal/catalog.repository.js`. This is the rule that decays first, because an IDE's auto-import happily picks the deep path. It must be enforced by a tool, not by review.
3. **A module owns its data.** Only Catalog reads and writes the `products` table's catalog columns; Orders asks Catalog for prices through Catalog's API. Joining another module's tables makes that module's schema part of your API without its owner knowing. In Postgres you can make ownership visible with one schema per module (`catalog.products`, `orders.orders`) and, if you want it enforced, one database role per module with grants only on its schema.
4. **No cycles between modules.** If Catalog imports Orders and Orders imports Catalog, they are one module in two folders: neither can change, be tested or be extracted alone. Cycles also cause real ESM trouble: in a cycle, one module's top-level code runs before the other's has finished, and using a not-yet-initialized `const` or `class` exported from it throws a `ReferenceError`.
5. **Communication is explicit.** Either a call through the public API (for queries and for commands that need an answer now) or an event (for "something happened, whoever cares may react"). Never shared mutable state: no module-level cache that two modules write.

### Enforcing the boundary: what the built-in rule misses

ESLint's built-in `no-restricted-imports` matches the **import string**. A pattern such as "anything under `modules/<name>/` except `index`" catches an alias import (`#modules/catalog/internal/catalog.service.js`). It cannot see that `../../catalog/internal/catalog.repository.js`, written from inside `inventory/internal/`, reaches into another module: the string contains no `modules/`. In the measurement below, the built-in rule found **1 of 3** violations. A 40-line local rule that **resolves each import against the importing file** and compares module folders found all three: the relative one, the alias and a dynamic `import()`.

Other enforcement layers, from soft to hard:

- **Package `exports`**: make each module a workspace package (`@stockroom/catalog`) whose `package.json` has `"exports": { ".": "./index.js" }`. Node itself then refuses a deep import by package name with `ERR_PACKAGE_PATH_NOT_EXPORTED` (verified on Node 22.20). It is the strongest guard, but relative paths into the folder still bypass it, and workspaces add build and tooling work.
- **TypeScript project references**: one `tsconfig` per module, and a module can only import projects it references, so an undeclared dependency is a compile error.
- **Architecture tests**: a test or CI script that builds the module dependency graph and fails on cycles or forbidden edges (the `module-graph.ts` script below; dependency-cruiser and Nx module boundaries are popular tools for the same job).

### How modules talk

**Synchronous calls through the public API** are the default for queries ("what is the price of products 1, 4 and 9?") and for commands whose answer the caller needs now. Keep the API coarse and in the provider's language (`getPrices(ids)`), not a leaked repository (`findMany(where)`).

**In-process events** decouple a module from the modules that react to it. Orders announces `order.placed`; Notifications and Reporting subscribe; Orders imports neither. A Node `EventEmitter` is the obvious implementation, and it comes with Day 8's warnings, which matter more here:

- `emit` calls the listeners **synchronously**, in the emitter's call stack. A slow listener slows the request, and a listener that throws makes `emit` throw into the publisher.
- If you emit **before the transaction commits**, listeners act on a change that may still roll back (a "phantom" event). If you emit **after** the commit and the process dies before the listener runs, the event is lost.
- The robust version of in-process events is the **transactional outbox** (Day 72 wrote the rows; Day 123 relays them): the event row is committed with the change, and a relay delivers it to subscribers at least once. That is also exactly what you need when a subscriber later moves to another process.

**Shared read models**: Reporting needs data from every module. Rather than joining everyone's tables, it consumes their events and maintains its own projection tables (Day 124). That costs some lag; in return, nobody's schema becomes Reporting's API.

### The shared kernel

Some code genuinely belongs to everyone: `Money` (Day 115), id types, the `DomainError` base class, the `Clock` and `IdGenerator` ports, the error body shape, the logger interface. That is the **shared kernel**: a small, deliberately owned module that the others may depend on, changed rarely and with care because a change touches everyone.

It degrades into a `common/` or `utils/` folder where anything shared by two modules goes, and soon the kernel is the biggest module and the hidden coupling between all the others. Two guards help: the kernel depends on no module, and anything that encodes a module's business rules (an order status, a stock reason) stays in that module even if another one needs to read it. The other module gets it through the public API or an event payload.

### What stays global

Not everything is a module. Cross-cutting HTTP concerns (request id, logging, auth middleware, rate limiting, the error handler), configuration and the composition root live outside `modules/`. Identity (users and roles) is usually a module of its own whose public API the auth middleware uses.

### Express 4 vs 5

Each module exposes a router factory (`createCatalogRouter(deps)`) through its entry point, and `app.ts` mounts them: `app.use('/v1/products', catalog.router)`. Mounting works the same in both versions. The difference is in the paths inside a module's router: Express 5's `path-to-regexp` 8 rejects `*`, `?` and inline regular expressions in route strings (Day 16), so a module written for Express 4 may fail at registration time after an upgrade.

## Code (20 min)

Install: `npm i -D eslint typescript-eslint typescript tsx @types/node`. The skeleton has three modules; `inventory/internal/reserve.ts` and `orders/internal/{place-order,lazy}.ts` contain one deliberate violation each.

```text
d116/
  package.json            {"type":"module","imports":{"#modules/*":"./src/modules/*"}}
  eslint.config.js
  tools/eslint-module-boundaries.js
  scripts/module-graph.ts
  src/modules/
    catalog/   index.ts   internal/catalog.service.ts  internal/catalog.repository.ts
    inventory/ index.ts   internal/reserve.ts
    orders/    index.ts   internal/place-order.ts      internal/helpers.ts  internal/lazy.ts
```

The modules (the violations are commented):

```ts
// src/modules/catalog/index.ts: the public API of catalog
export { getProductSnapshot } from './internal/catalog.service.js';
export type { ProductSnapshot } from './internal/catalog.service.js';
```

```ts
// src/modules/inventory/internal/reserve.ts
import { getProductSnapshot } from '../../catalog/index.js';   // allowed: the public entry point
import { rows } from '../../catalog/internal/catalog.repository.js'; // forbidden: another module's internals
export async function reserve(id: number) { await getProductSnapshot(id); return rows.size; }
```

```ts
// src/modules/orders/internal/place-order.ts
import { reserve } from '../../inventory/index.js';
import { getProductSnapshot } from '#modules/catalog/internal/catalog.service.js';  // forbidden, via an alias
import { helper } from './helpers.js';                                            // allowed: own internals
export async function placeOrder(id: number) { await getProductSnapshot(id); return (await reserve(id)) + helper(); }
```

```ts
// src/modules/orders/internal/lazy.ts
export const lazy = () => import('../../inventory/internal/reserve.js');   // a dynamic import is checked too
```

The built-in rule, for comparison (`eslint.builtin.config.js`):

```js
// eslint.builtin.config.js: the built-in rule, matching import STRINGS
import tseslint from 'typescript-eslint';

export default tseslint.config(
  { files: ['src/**/*.ts'], languageOptions: { parser: tseslint.parser } },
  {
    files: ['src/**/*.ts'],
    rules: {
      'no-restricted-imports': ['error', {
        patterns: [{
          regex: '(^|[/#])modules/[^/]+/(?!index(\\.js)?$).+',
          message: 'Import another module through its public entry point (modules/<name>/index.js), not its internals.',
        }],
      }],
    },
  },
);
```

The local rule and the config that uses it:

```js
// tools/eslint-module-boundaries.js: a local ESLint rule. It resolves every relative or '#modules/' import against the
// importing file and reports one that enters ANOTHER module anywhere but its entry point (modules/<name>/index.ts).
import path from 'node:path';

/** 'catalog' for <modulesDir>/catalog/x/y.ts; null outside modulesDir */
function moduleOf(modulesDir, absPath) {
  const rel = path.relative(modulesDir, absPath);
  if (rel === '' || rel.startsWith('..') || path.isAbsolute(rel)) return null;
  return rel.split(path.sep)[0];
}

function resolveImport(modulesDir, fromFile, spec) {
  if (spec.startsWith('#modules/')) return path.join(modulesDir, spec.slice('#modules/'.length));
  if (spec.startsWith('.')) return path.resolve(path.dirname(fromFile), spec);
  return null;                                                 // a package: not this rule's business
}

/** @type {import('eslint').Rule.RuleModule} */
const rule = {
  meta: {
    type: 'problem',
    messages: { deep: "'{{spec}}' reaches into module '{{target}}'. Import '{{target}}' through its index (public API)." },
    schema: [],
  },
  create(context) {
    const modulesDir = path.resolve(context.cwd, 'src/modules');
    const file = context.filename;
    const own = moduleOf(modulesDir, file);
    function check(node) {
      const spec = node.source?.value;
      if (typeof spec !== 'string') return;                   // export {...} without "from", or a computed import()
      const target = resolveImport(modulesDir, file, spec);
      if (!target) return;
      const targetModule = moduleOf(modulesDir, target);
      if (!targetModule || targetModule === own) return;       // outside modules/, or our own module: allowed
      const inside = path.relative(path.join(modulesDir, targetModule), target).split(path.sep).join('/');
      if (inside === '' || /^index(\.[jt]s)?$/.test(inside)) return;   // modules/x, modules/x/index(.js|.ts)
      context.report({ node: node.source, messageId: 'deep', data: { spec, target: targetModule } });
    }
    return { ImportDeclaration: check, ExportNamedDeclaration: check, ExportAllDeclaration: check, ImportExpression: check };
  },
};

export default { rules: { 'module-boundaries': rule } };
```

```js
// eslint.config.js
import tseslint from 'typescript-eslint';
import boundaries from './tools/eslint-module-boundaries.js';

export default tseslint.config(
  { files: ['src/**/*.ts'], languageOptions: { parser: tseslint.parser } },
  { files: ['src/**/*.ts'], plugins: { stockroom: boundaries }, rules: { 'stockroom/module-boundaries': 'error' } },
);
```

The graph and cycle check:

```ts
// scripts/module-graph.ts: which module imports which, and is there a cycle? Uses the TypeScript compiler's own
// import scanner (ts.preProcessFile), so comments and strings that look like imports are not counted.
import fs from 'node:fs';
import path from 'node:path';
import ts from 'typescript';

const root = path.resolve('src/modules');
const modules = fs.readdirSync(root).filter((d) => fs.statSync(path.join(root, d)).isDirectory());
const edges = new Map<string, Set<string>>(modules.map((m) => [m, new Set()]));

function* files(dir: string): Generator<string> {
  for (const e of fs.readdirSync(dir, { withFileTypes: true })) {
    const p = path.join(dir, e.name);
    if (e.isDirectory()) yield* files(p); else if (p.endsWith('.ts')) yield p;
  }
}
const moduleOf = (abs: string) => { const r = path.relative(root, abs); return r.startsWith('..') ? null : r.split(path.sep)[0]!; };

for (const m of modules) for (const f of files(path.join(root, m))) {
  const { importedFiles } = ts.preProcessFile(fs.readFileSync(f, 'utf8'), true, true);
  for (const { fileName: spec } of importedFiles) {
    const abs = spec.startsWith('#modules/') ? path.join(root, spec.slice(9)) : spec.startsWith('.') ? path.resolve(path.dirname(f), spec) : null;
    const target = abs && moduleOf(abs);
    if (target && target !== m) edges.get(m)!.add(target);
  }
}
for (const [m, to] of edges) console.log(`${m.padEnd(10)} -> ${[...to].join(', ') || '(nothing)'}`);

// depth-first search with colours: grey = on the current path; meeting a grey node again is a cycle
const colour = new Map<string, 'grey' | 'black'>();
const cycles: string[][] = [];
function visit(m: string, trail: string[]) {
  colour.set(m, 'grey');
  for (const n of edges.get(m)!) {
    if (colour.get(n) === 'grey') cycles.push([...trail.slice(trail.indexOf(n)), m, n].filter((x, i, a) => i === 0 || x !== a[i - 1]));
    else if (!colour.has(n)) visit(n, [...trail, m]);
  }
  colour.set(m, 'black');
}
for (const m of modules) if (!colour.has(m)) visit(m, []);
if (cycles.length) { for (const c of cycles) console.log('CYCLE:', c.join(' -> ')); process.exit(1); }
console.log('no cycles');
```

Output:

```text
$ npx eslint -c eslint.builtin.config.js src

  src/modules/orders/internal/place-order.ts
  2:1  error  '#modules/catalog/internal/catalog.service.js' import is restricted from being used by a pattern. Import another module through its public entry point (modules/<name>/index.js), not its internals  no-restricted-imports

✖ 1 problem (1 error, 0 warnings)


$ npx eslint src     # eslint.config.js with the local rule

  src/modules/inventory/internal/reserve.ts
  2:22  error  '../../catalog/internal/catalog.repository.js' reaches into module 'catalog'. Import 'catalog' through its index (public API)  stockroom/module-boundaries

  src/modules/orders/internal/lazy.ts
  1:34  error  '../../inventory/internal/reserve.js' reaches into module 'inventory'. Import 'inventory' through its index (public API)  stockroom/module-boundaries

  src/modules/orders/internal/place-order.ts
  2:36  error  '#modules/catalog/internal/catalog.service.js' reaches into module 'catalog'. Import 'catalog' through its index (public API)  stockroom/module-boundaries

✖ 3 problems (3 errors, 0 warnings)


$ npx tsx scripts/module-graph.ts
catalog    -> (nothing)
inventory  -> catalog
orders     -> inventory, catalog
no cycles
exit code 0
```

Then add one file that makes catalog depend on orders (`catalog/internal/discontinue.ts` importing `../../orders/index.js`; a legal import, through the entry point):

```text
$ npx tsx scripts/module-graph.ts      # after adding catalog/internal/discontinue.ts
catalog    -> orders
inventory  -> catalog
orders     -> inventory, catalog
CYCLE: catalog -> orders -> inventory -> catalog
CYCLE: catalog -> orders -> catalog
exit code 1
```

The lint rule is satisfied, because each import goes through an index, but the graph now has cycles: the two checks are complementary. `ts.preProcessFile` is TypeScript's own import scanner, so an `import` inside a comment or a string is not counted, and both `import type` and dynamic `import()` are.

## Build (20 min)

**Goal:** Stockroom is organised into modules with public entry points and private internals; deep imports fail lint; the module graph is acyclic and checked in CI; each module owns its tables.

**Steps**

1. **Modules.** Arrange `src/modules/` as in lab/README.md section 6: `identity`, `catalog`, `inventory`, `orders`, `payments`, `reporting`, `events`. Inside each, the Day 114 layout (`domain/`, `application/`, `adapters/`, the routes file). Add `index.ts` to each, exporting only: the router factory, the use cases or a facade other modules may call, public DTO types and event types.
2. **Shared kernel.** `src/shared/` holds `money.ts` (Day 115), `domain-error.ts`, `clock.ts` and the id types. It imports nothing from `modules/`.
3. **Imports.** Add `"imports": { "#modules/*": "./src/modules/*", "#shared/*": "./src/shared/*" }` to `package.json` and replace cross-module relative imports with `#modules/<name>/index.js`. Check that `tsc` and `tsx` resolve them (TypeScript supports `imports` with `moduleResolution: nodenext`).
4. **Lint.** Copy `tools/eslint-module-boundaries.js` and enable `stockroom/module-boundaries` for `src/**/*.ts`. Fix every report by adding the needed export to the target's `index.ts`, or by moving the code to the module that owns it.
5. **Graph.** Copy `scripts/module-graph.ts` and add `"check:modules": "tsx scripts/module-graph.ts"` to `package.json`. Write the expected edges into `docs/architecture/modules.md` (for example `orders → catalog, inventory, payments`; `reporting → nobody`, because it consumes events).
6. **Data ownership.** List which module owns each table in `docs/architecture/modules.md`. Find every query that touches another module's table (`grep -rn "prisma\.\(product\|order\|stockMovement\)" src/modules`) and replace it with a call to the owner's public API. Reporting's CSV export may keep its direct read only if the document records it as a known exception, with the plan (a projection, Day 124).
7. **CI.** Run `npm run lint` and `npm run check:modules` in the CI workflow from Day 76.

**Acceptance criteria**

```bash
npm run lint                         # clean
echo "import { x } from '../../catalog/adapters/prisma-product.repository.js';" >> src/modules/orders/application/place-order.ts
npm run lint                         # fails: stockroom/module-boundaries on that line
git checkout src/modules/orders/application/place-order.ts
npm run check:modules                # prints the edges, "no cycles", exit code 0
npx vitest run && curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/v1/products -H "Authorization: Bearer $TOKEN"   # green, 200: behaviour unchanged
```

<details>
<summary>Solution notes</summary>

- **What a module's `index.ts` looks like**:

```ts
// src/modules/catalog/index.ts
export { createCatalogRouter } from './catalog.routes.js';
export { CatalogFacade } from './application/catalog.facade.js';   // getPrices(ids), exists(id): what other modules may ask
export type { ProductPrice, ProductSummary } from './application/dto.js';
export type { ProductPriceChanged } from './domain/events.js';
```

  `CatalogFacade` returns DTOs (`{ productId, price: Money }`), never Prisma rows or the internal `Product` entity.
- **Orders depends on a port, Catalog implements it**: Orders' `ProductPrices` port (Day 114) is implemented in the composition root by an adapter that calls `CatalogFacade.getPrices`. Orders then does not import Catalog at all; only the composition root knows both. This is the cleanest edge you can have between modules.
- **Inventory and Orders in one transaction** (Day 115): the unit of work spans both modules' repositories because they share one database. Keep that explicit, in one place (`PrismaUnitOfWork` in the composition root, built from repositories each module exports *for this purpose only*), and record it in `modules.md` as the coupling to remove if Inventory is ever extracted.
- **Typical cycle and its fix**: Catalog wants to refuse deleting a product that has orders (`409` in the API table), so it imports Orders, which already imports Catalog. Invert it: Catalog defines a `ProductUsage` port (`isReferenced(productId)`), Orders' adapter implements it, the composition root wires it. Or keep the check in a use case that belongs to neither module.
- **Postgres schemas**: optional for the lab. If you try it, Prisma's multi-schema support lets models declare `@@schema("catalog")` with the schemas listed in the `datasource` block.

  > Verify: whether your Prisma version still needs the `multiSchema` preview feature flag for this (it was a preview feature for several major versions; not run here).

</details>

## Pitfalls

- **Modules in name only**: folders per feature, but anyone imports anyone's internals because the IDE suggested it. Without a tool, the boundary is gone within months.
- **A lint rule that matches strings** and therefore misses relative deep imports (1 of 3 found above).
- **Cross-module joins**: another module's table schema becomes part of your API, and its owner cannot change it safely.
- **Cycles between modules** hidden behind entry points: lint is green and the modules are still one tangle. ESM cycles can also throw `ReferenceError` at startup when a module uses another's export before it is initialized.
- **A shared kernel that keeps growing**: `common/` and `utils/` full of business rules from several modules.
- **In-process events emitted before commit** (phantom events) or only after commit without persistence (lost events); throwing listeners breaking the publisher's request.
- **Facades that leak**: a public API returning ORM entities or accepting `where` objects.
- **Extracting a module into a service before its boundary is stable**: you turn a cheap refactor into a distributed migration.

## Interview corner

**1. [J] What is a modular monolith?**
One deployable application whose code is organised into modules by business capability, each with a public API, private internals and its own data, depending on each other only through those APIs and without cycles. You get clear boundaries and independent reasoning without network calls, distributed transactions or many deployments.
*Follow-up: how is it different from a layered monolith?* Layers group code by technical kind and let any feature reach any table; modules group by capability and hide their internals and data.

**2. [M] How do you stop developers from importing another module's internals?**
Give each module one entry point and enforce it with tooling: a lint rule that resolves imports and rejects paths into another module's folder other than its index; optionally workspace packages with an `exports` map, so Node refuses deep imports by package name; and a CI check of the module graph for cycles. The built-in `no-restricted-imports` only matches strings, and in my test it missed relative deep imports, two of three violations.
*Follow-up: why not rely on code review?* Auto-import produces deep imports silently, and reviewers miss one-line import changes; a rule never does.

**3. [M] How should modules communicate inside a monolith?**
Synchronous calls through a module's public API for queries and for commands that need an answer now; events for "this happened", so publishers do not know their subscribers. Persist events with the change through an outbox, because in-memory events emitted before commit can describe changes that roll back, and events emitted after commit are lost if the process dies. Never share mutable state or tables.
*Follow-up: what is wrong with Node's `EventEmitter` for this?* Listeners run synchronously in the publisher's stack, a throwing listener throws into the publisher, and nothing is persisted or retried.

**4. [M] What is a shared kernel, and how does it go wrong?**
A small, explicitly owned set of code that several modules depend on: money, id types, the error base class, clock and id ports. It goes wrong when it becomes the place for anything two modules need, including business rules, and turns into the coupling it was meant to avoid. Keep it small, dependent on no module, and change it deliberately.
*Follow-up: an order status is needed by reporting. Kernel?* No: it is Orders' concept; Reporting gets it from Orders' event payloads or public DTOs.

**5. [S] Would you start a new product as microservices or as a modular monolith? Defend it.**
Usually as a modular monolith: early on the domain boundaries are guesses, and moving a boundary inside one repository is a refactor while moving it between services is a migration. It gives in-process calls, one transaction where needed, one deployment and simple debugging, while module rules keep the code from turning into a ball of mud. I would extract a module when a concrete force appears: a very different scaling or availability profile, a security isolation requirement, or a team blocked by a shared release cycle. The exceptions are organisations that already run a platform for services and teams that are already separate.
*Follow-up: what makes extraction easy later?* No shared tables, no cycles, a coarse public API that can become an HTTP or gRPC contract, and events already flowing through an outbox.

**6. [S] Two modules need data from each other and you have a cycle. How do you break it?**
Find what the dependency is really about. Often one direction can become an event (Catalog reacts to `order.placed` instead of Orders calling Catalog). Otherwise invert one edge with a port: the module that needs something defines the interface and the composition root wires the other module's implementation. Or the shared piece is really its own concept and becomes a third module, or a use case above both. Then add a graph check so the cycle cannot come back.
*Follow-up: why do cycles matter at run time in Node?* In an ESM cycle one module evaluates before the other has finished, so using its `const` or `class` exports at the top level throws a `ReferenceError`; the code works or fails depending on import order.

**7. [S] How do you enforce data ownership between modules in one Postgres database?**
Document the owner of each table; give each module its own schema; have each module access only its schema, optionally enforced with a role per module and grants. Replace cross-module joins with API calls or with projections built from events. Accept and document the exceptions (a reporting read, a transaction that spans two modules), each with the plan for removing it.
*Follow-up: what about a transaction across two modules?* Allowed in a monolith when an invariant needs it, built in one visible place (the unit of work in the composition root) and recorded as the coupling to remove before any extraction.

## In a real codebase

This repository already groups code by capability under [src/modules/](../../../../src/modules/) (27 folders such as `funds`, `analytics-brokers`, `major-shareholders`), and [src/routes.ts](../../../../src/routes.ts) and `src/app.ts` mount the modules' routers. It has the shape of a modular monolith without the enforcement. No module has an `index.ts`: other modules import specific internal files, for example `../analytics-core/analytics-cache.js`. `analytics-core` and `fund-series` act as a shared kernel (CLAUDE.md §12 asks every analytics module to reuse `analytics-core` rather than re-implement a metric), and 22 modules depend on one or both. Counting cross-module imports by folder shows two cycles: `fund-series` imports `memoize` from `analytics-core/analytics-cache.ts`, which imports `getAsOf` from `fund-series/fund-series.as-of.ts`; and `analytics-core/analytics-meta.ts` has a type-only import from `analytics`, which depends on `analytics-core`. The type-only edge disappears at run time. The first is a cycle between modules but not between files: `fund-series.as-of.ts` imports only Prisma, so nothing can fail at load time, and the two modules still cannot be understood, tested or extracted apart. Today's graph check works at module level and would flag it; the usual fix is to move the cache (or the as-of query) to a module both can depend on. All modules also share one Prisma client and one schema, so table ownership is a convention. That is a reasonable state for a single-team service; the counts come from reading imports, not from running a tool on the repository.

## Further reading

- Martin Fowler, "MonolithFirst" (why to start with a monolith and when to split): https://martinfowler.com/bliki/MonolithFirst.html
- Node.js documentation, package entry points and `exports` / `imports` (subpath imports): https://nodejs.org/api/packages.html#package-entry-points
- ESLint documentation, `no-restricted-imports` and custom rules: https://eslint.org/docs/latest/rules/no-restricted-imports

Next: [Day 117: Express internals](day-117-express-internals.md)
