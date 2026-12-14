# Day 31: Validation at the edge with Zod

**Day 31 · Phase 1: Express core · Week 5 · Level: Junior to Mid**

## Goal

By the end of today you can:

- explain why TypeScript types do not validate input, and how a Zod schema gives you both a runtime check and a static type;
- write schemas for bodies, path parameters and query strings, including coercion, defaults, cross-field rules and strictness;
- turn validation failures into a stable `422` error with a field list that does not leak internals or input values.

## Recall (10 min)

1. (Yesterday) Why does a cursor-paginated sort need a unique tie-breaker?
2. (Two days ago) How do you represent money and 64-bit ids in a JSON API?
3. (Twenty-three days ago, Day 8) Which two things must a long-poll handler do so that its listeners do not leak?

<details>
<summary>Answers</summary>

1. Sort keys are not unique. Without a total order, rows with equal keys have no defined position across queries, so they can be repeated or skipped between pages.
2. Money as integer minor units (plus currency); ids above 2^53 as strings, because JSON numbers are doubles.
3. Remove the listener when the response closes (`res.on('close', …)`) and use a one-shot listener that removes itself once it has answered.

</details>

## Concept (25 min)

### Types are not validation

Day 6 said it: TypeScript types are erased at run time. `const body = req.body as ProductInput` tells the compiler to believe you; the data that arrives is whatever the client sent. Everything from outside the process is `unknown` until proven otherwise: JSON bodies, path parameters, query strings, headers, cookies, messages from queues, responses from other services, environment variables.

The disciplined approach is **parse, don't validate**: a function that takes `unknown` and returns either a value of the exact type you want or an error. After that point the rest of the code works with trusted, typed values and never re-checks them.

**Zod** gives you this with one declaration, the **schema**, which is both the run-time parser and the source of the static type:

```ts
import { z } from 'zod';

export const productCreateSchema = z.object({
  sku: z.string().trim().min(1).max(40),
  name: z.string().trim().min(1).max(200),
  priceMinor: z.number().int().min(0).max(100_000_000),
});

export type ProductCreate = z.infer<typeof productCreateSchema>;   // { sku: string; name: string; priceMinor: number }

const result = productCreateSchema.safeParse(req.body);
if (!result.success) { /* result.error.issues */ } else { /* result.data: ProductCreate */ }
```

The course (like this repository) uses **Zod 3** (`zod@^3.24`). Zod 4 is a newer major version with a changed error API (`z.flattenError`, top-level formats such as `z.email()`) and the same core ideas. **Security note:** `npm audit` flags Zod versions before 4.6.6 for a memory-exhaustion issue with very large arrays, and the fix exists only in Zod 4; Day 68 measures it on Zod 3 and shows the mitigation (small body limits and an array-length pre-check).

> Verify: the API names in this lesson (`error.issues`, `flatten()`, `z.string().uuid()`, `z.nativeEnum`) are for Zod 3; in Zod 4 some are deprecated or renamed. Check the Zod changelog before upgrading.

### The pieces you need

| Need | Zod |
| ---- | --- |
| Primitives | `z.string()`, `z.number()`, `z.boolean()`, `z.bigint()`, `z.date()` |
| Constraints | `.min()`, `.max()`, `.length()`, `.regex()`, `.int()`, `.positive()`, `.trim()`, `.toLowerCase()`, `.email()`, `.uuid()`, `.datetime()` |
| Objects | `z.object({...})` (unknown keys are **stripped** by default); `.strict()` (unknown keys are an error); `.passthrough()` (keep them) |
| Optional, nullable, default | `.optional()`, `.nullable()`, `.default(20)` |
| Arrays and sets of options | `z.array(item).min(1).max(50)`, `z.enum(['a','b'])`, `z.nativeEnum(MyEnum)` |
| Alternatives | `z.union([...])`, `z.discriminatedUnion('type', [...])` |
| Reuse | `.pick()`, `.omit()`, `.partial()`, `.extend()`, `.merge()` |
| Cross-field rules | `.refine(fn, { message, path })`, `.superRefine` |
| Conversion | `.transform(fn)`, `z.coerce.number()` |
| Parse | `.parse(x)` (throws `ZodError`), `.safeParse(x)` (returns `{ success, data | error }`) |

I ran these against Zod 3.25 and kept the exact outputs below.

#### Unknown keys: strip or reject

```text
z.object({ sku, name, priceMinor }).safeParse({ sku: ' A ', name: 'n', priceMinor: 5, isAdmin: true })
  → OK {"sku":"A","name":"n","priceMinor":5}                      (default: isAdmin silently dropped, sku trimmed)
.strict()
  → ERR unrecognized_keys: "Unrecognized key(s) in object: 'isAdmin'"
```

Stripping protects you from **mass assignment** (a client setting `isAdmin` or `onHand` by sending extra fields, Day 68), because the parsed value has only the known fields. `.strict()` is better for write inputs: the client learns it sent something the API does not accept, instead of believing it was applied. Use `.strict()` on request bodies; for query strings reject unknown parameters (Day 30).

#### Coercion: handle with care

Query and path values are strings. `z.coerce.number()` converts them, and does it more liberally than you want:

```text
z.coerce.boolean().safeParse('false')   → OK true        ← every non-empty string is truthy: NEVER use coerce.boolean for flags
z.coerce.number().safeParse('')          → OK 0           ← empty becomes zero
z.coerce.number().safeParse(null)        → OK 0
z.coerce.number().safeParse(['5'])       → OK 5           ← a one-element array becomes a number
z.coerce.number().safeParse('abc')       → ERR Expected number, received nan
z.coerce.date().safeParse(12)            → OK            ← any number becomes a Date
```

(Also `'1e3'` becomes 1000 and `'0x10'` becomes 16.) For ids and flags, spell the rule out:

```ts
const positiveInt = z.string().regex(/^[1-9]\d{0,14}$/, 'must be a positive integer').transform(Number);
const flag = z.enum(['true', 'false']).transform((v) => v === 'true');
```

`z.string()` as the base also rejects arrays, which is what protects against `?q=a&q=b` (Day 17).

#### Cross-field rules and partial updates

```ts
const range = z.object({ minPrice: z.number(), maxPrice: z.number() })
  .refine((v) => v.minPrice <= v.maxPrice, { message: 'minPrice must not exceed maxPrice', path: ['minPrice'] });

const productPatchSchema = productCreateSchema.partial().strict()
  .refine((v) => Object.keys(v).length > 0, { message: 'at least one field is required' });
```

`.partial()` makes every field optional, which is exactly `PATCH`. The `refine` rejects an empty patch (verified: `{}` fails with a root-level custom error, `{ name: 'x' }` passes).

#### Limits are validation too

Every string gets a `max`, every array a `max`, every number a range. Without them a client can send a 10 MB name or a 10,000-item order within the body limit, and a validator that accepts it makes the rest of the system pay.

### Where to validate

At the **edge**, in the controller, before anything else touches the data. For one request that is up to four inputs, each with its own schema:

```ts
const params = parse(idParamsSchema, req.params);
const query = parse(listQuerySchema, req.query);
const body = parse(productPatchSchema, req.body);
const result = await service.update(params.id, body);       // the service receives typed values, never `req`
```

Two common shapes: a `parse` helper called in the controller (this repository's `parseWithSchema`), or a `validate({ params, query, body })` middleware that stores the parsed result for the handler. The controller call is simplest, is easy to type, and avoids the Express 5 wrinkle that `req.query` is read-only (Day 17): a middleware cannot put the parsed query back where it came from.

### Turning failures into a response

A `ZodError` holds a list of **issues**: `{ path, code, message }`. For example, validating `{ sku: '', priceMinor: -1.5 }`:

```json
[
  { "path": "sku",        "code": "too_small",    "message": "String must contain at least 1 character(s)" },
  { "path": "name",       "code": "invalid_type", "message": "Required" },
  { "path": "priceMinor", "code": "invalid_type", "message": "Expected integer, received float" },
  { "path": "priceMinor", "code": "too_small",    "message": "Number must be greater than or equal to 0" }
]
```

Return **all** issues at once (the user fixes everything in one go), as `422 VALIDATION_ERROR` with `details` being a flat list. Do not return Zod's internal structure (`flatten()` output shape belongs to the library; tomorrow's upgrade changes it) and **do not echo the input values** back (a rejected `password` field would otherwise be in the response and in logs):

```ts
function toDetails(error: ZodError): { path: string; code: string; message: string }[] {
  return error.issues.map((i) => ({ path: i.path.join('.') || '(root)', code: i.code, message: i.message }));
}
```

The `message` strings are developer-facing English; clients should key on `path` and `code` (`too_small`, `invalid_type`, `invalid_string`, `custom`, ...). Custom messages can be supplied per rule (`z.string().min(1, { message: 'sku is required' })`).

### Types you get for free

`z.infer<typeof schema>` is the **output** type (after defaults and transforms); `z.input<typeof schema>` is the type before them (for example `limit` as a `string` that is transformed to a `number`). Service functions take the inferred types, so changing a schema produces compile errors at every caller: a refactoring tool you get from the same declaration that validates input.

### Performance and hygiene

- **Build schemas once** at module load. Constructing a schema per request wastes time.
- Parsing is fast (microseconds for small objects), but a huge array of objects is still work: bound the sizes.
- Keep schemas next to the module that owns them (`products.schema.ts`), not in one giant file.
- Validate **responses** only in tests (contract checks), not at run time in production paths: you control that code.
- The same schemas can validate environment variables (Day 33) and queue messages.

## Code

`src/lib/validate.ts`:

```ts
import type { ZodError, ZodTypeAny, z } from 'zod';

import { ValidationError } from './errors.js';

export interface FieldIssue { path: string; code: string; message: string }

export function toDetails(error: ZodError): FieldIssue[] {
  return error.issues.map((issue) => ({ path: issue.path.join('.') || '(root)', code: issue.code, message: issue.message }));
}

export function parse<S extends ZodTypeAny>(schema: S, data: unknown): z.output<S> {
  const result = schema.safeParse(data);
  if (!result.success) throw new ValidationError(toDetails(result.error));
  return result.data as z.output<S>;
}
```

`src/modules/products/products.schema.ts`:

```ts
import { z } from 'zod';

const sku = z.string().trim().min(1).max(40);
const name = z.string().trim().min(1).max(200);
const priceMinor = z.number().int().min(0).max(100_000_000);

export const productCreateSchema = z.object({ sku, name, priceMinor }).strict();
export const productReplaceSchema = productCreateSchema;
export const productPatchSchema = z.object({ sku, name, priceMinor }).partial().strict()
  .refine((v) => Object.keys(v).length > 0, { message: 'at least one field is required' });

export const idParamsSchema = z.object({
  id: z.string().regex(/^[1-9]\d{0,14}$/, 'must be a positive integer').transform(Number),
}).strict();

export type ProductCreate = z.infer<typeof productCreateSchema>;
export type ProductPatch = z.infer<typeof productPatchSchema>;
```

Controller using them:

```ts
router.post('/products', (req, res) => {
  const body = parse(productCreateSchema, req.body);        // ProductCreate, trimmed, no unknown keys
  const product = service.create(body);
  res.status(201).location(`/products/${product.id}`).json(product);
});

router.patch('/products/:id', (req, res) => {
  const { id } = parse(idParamsSchema, req.params);          // number
  res.json(service.update(id, parse(productPatchSchema, req.body)));
});
```

```bash
curl -s -X POST localhost:3000/products -H 'Content-Type: application/json' -d '{"sku":"","priceMinor":-1.5,"isAdmin":true}' | jq .
```

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "requestId": "…",
    "details": [
      { "path": "sku", "code": "too_small", "message": "String must contain at least 1 character(s)" },
      { "path": "name", "code": "invalid_type", "message": "Required" },
      { "path": "priceMinor", "code": "invalid_type", "message": "Expected integer, received float" },
      { "path": "priceMinor", "code": "too_small", "message": "Number must be greater than or equal to 0" },
      { "path": "(root)", "code": "unrecognized_keys", "message": "Unrecognized key(s) in object: 'isAdmin'" }
    ]
  }
}
```

## Build (20 min)

**Goal:** replace all hand-written validation in Stockroom with Zod schemas, keep one error format, and let types flow from the schemas.

**Steps**

1. `npm install zod@^3.24`. Add `src/lib/validate.ts` (above). Make `ValidationError` accept the `FieldIssue[]`.
2. Write schemas, each in the module that owns it:
   - **products**: create, replace, patch (above), `idParams`, and the list query: `listQuerySchema` built from Day 30's rules (`limit` regex then `Number`, range 1 to 100; `cursor` string; `offset`; `sort` as an enum of allowed fields with optional `-` prefix transformed to `{ field, dir }`; `q` max 100; `minPrice` and `maxPrice` non-negative integer strings with a cross-field `refine`; `inStock` `'true'|'false'`; `fields` comma list of allowed names; `includeTotal` flag; `.strict()` to reject unknown parameters). Each value is `z.string()` so repeated parameters fail.
   - **movements**: `{ delta: int, non-zero, between -1,000,000 and 1,000,000; reason: 'receipt' | 'adjustment' }.strict()`; `productId` params.
   - **orders**: `{ items: array(1..50) of { productId: int >= 1, quantity: int 1..1000 } }` with a `superRefine` that reports duplicated `productId`s with the path of the duplicate (`items.2.productId`); an order id param as `z.string().uuid()`.
3. Replace `src/validation.ts`, `parsePageRequest`'s manual checks and the inline checks in routes with `parse(schema, …)`. Delete the hand-written validators. Derive service parameter types with `z.infer`.
4. Validate the **cursor payload** with a Zod schema too (`{ s: string, v: string | number, id: number | string }`), so `INVALID_CURSOR` comes from the same mechanism.
5. In the error handler, make sure `VALIDATION_ERROR` bodies contain `details` exactly as in the example, and that **no input values** are echoed (test with a body containing a `password` field).
6. Write `scripts/validation.test.mjs` with `node:assert`: valid product trims whitespace; unknown key is rejected; negative price and empty name produce two issues with the right paths; empty patch is rejected; `id` of `'0'`, `'1e3'`, `'abc'`, `'007'` and `' 7'` all fail while `'7'` passes; the order schema reports a duplicated product id at `items.1.productId`; coercion pitfalls are *not* present (`inStock=false` yields boolean `false`).

**Acceptance criteria**

```bash
curl -s -X POST localhost:3000/products -H 'Content-Type: application/json' -d '{"sku":"  S1  ","name":" Name ","priceMinor":10}' | jq '{sku,name}'   # {"sku":"S1","name":"Name"} (trimmed)
curl -s -X POST localhost:3000/products -H 'Content-Type: application/json' -d '{"sku":"S2","name":"n","priceMinor":10,"onHand":999}' | jq -r '.error.details[0].code'   # unrecognized_keys
curl -s -X PATCH localhost:3000/products/1 -H 'Content-Type: application/json' -d '{}' | jq -r '.error.details[0].message'      # at least one field is required
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/products/1e3                                                             # 422 (id params), not 404
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/products?limit=5&limit=6"                                               # 422
curl -s -X POST localhost:3000/orders -H 'Content-Type: application/json' -d '{"items":[{"productId":1,"quantity":1},{"productId":1,"quantity":2}]}' | jq -r '.error.details[0].path'   # items.1.productId
curl -s -X POST localhost:3000/products -H 'Content-Type: application/json' -d '{"sku":"x","name":"y","priceMinor":1,"password":"hunter2"}' | grep -c hunter2   # 0: input values are not echoed
npx tsx scripts/validation.test.mjs                                                                                              # all assertions pass
npm run typecheck                                                                                                                # passes; breaks if a service call passes a wrong shape
```

<details>
<summary>Solution</summary>

`src/modules/products/products.query.ts` (the Zod version of Day 30's parser):

```ts
import { z } from 'zod';

const str = z.string();                                               // rejects arrays: ?limit=1&limit=2 fails
const nonNegativeInt = str.regex(/^\d{1,12}$/, 'must be a non-negative integer').transform(Number);

export const PRODUCT_SORTABLE = ['id', 'sku', 'name', 'priceMinor', 'createdAt'] as const;
export const PRODUCT_FIELDS = ['id', 'sku', 'name', 'priceMinor', 'onHand', 'createdAt', 'updatedAt'] as const;

export const listQuerySchema = z.object({
  limit: nonNegativeInt.refine((n) => n >= 1 && n <= 100, 'must be between 1 and 100').optional(),
  offset: nonNegativeInt.optional(),
  cursor: str.max(500).optional(),
  sort: str.regex(/^-?[A-Za-z]+$/).refine((s) => (PRODUCT_SORTABLE as readonly string[]).includes(s.replace(/^-/, '')), `must be one of ${PRODUCT_SORTABLE.join(', ')}`)
    .transform((s) => ({ field: s.replace(/^-/, ''), dir: s.startsWith('-') ? ('desc' as const) : ('asc' as const) })).optional(),
  q: str.max(100).optional(),
  minPrice: nonNegativeInt.optional(),
  maxPrice: nonNegativeInt.optional(),
  inStock: z.enum(['true', 'false']).transform((v) => v === 'true').optional(),
  includeTotal: z.enum(['true', 'false']).transform((v) => v === 'true').default('false'),
  fields: str.transform((s) => s.split(',').map((f) => f.trim()).filter(Boolean))
    .refine((fs) => fs.every((f) => (PRODUCT_FIELDS as readonly string[]).includes(f)), `allowed: ${PRODUCT_FIELDS.join(', ')}`).optional(),
}).strict()
  .refine((q) => q.cursor === undefined || q.offset === undefined, { message: 'cursor cannot be combined with offset', path: ['cursor'] })
  .refine((q) => q.minPrice === undefined || q.maxPrice === undefined || q.minPrice <= q.maxPrice, { message: 'minPrice must not exceed maxPrice', path: ['minPrice'] });

export type ListQuery = z.output<typeof listQuerySchema>;
```

Notes: the transformed `sort` is an object, which is why `z.input` and `z.output` differ here; `includeTotal` has a default so the output always contains it; `.strict()` makes unknown query parameters an `unrecognized_keys` issue.

`src/modules/orders/orders.schema.ts`:

```ts
import { z } from 'zod';

export const orderCreateSchema = z.object({
  items: z.array(z.object({
    productId: z.number().int().min(1),
    quantity: z.number().int().min(1).max(1000),
  }).strict()).min(1).max(50),
}).strict().superRefine((order, ctx) => {
  const seen = new Set<number>();
  order.items.forEach((line, index) => {
    if (seen.has(line.productId)) ctx.addIssue({ code: 'custom', message: 'duplicate product', path: ['items', index, 'productId'] });
    seen.add(line.productId);
  });
});

export const orderIdParamsSchema = z.object({ id: z.string().uuid() }).strict();
export type OrderCreate = z.infer<typeof orderCreateSchema>;
```

`scripts/validation.test.mjs` (excerpt):

```js
import assert from 'node:assert/strict';
import { idParamsSchema, productCreateSchema, productPatchSchema } from '../src/modules/products/products.schema.ts';
import { orderCreateSchema } from '../src/modules/orders/orders.schema.ts';

assert.deepEqual(productCreateSchema.parse({ sku: '  S1 ', name: ' n ', priceMinor: 5 }), { sku: 'S1', name: 'n', priceMinor: 5 });
assert.equal(productCreateSchema.safeParse({ sku: 'a', name: 'n', priceMinor: 5, extra: 1 }).success, false);
const bad = productCreateSchema.safeParse({ sku: '', priceMinor: -1.5 });
assert.deepEqual([...new Set(bad.error.issues.map((i) => i.path.join('.')))].sort(), ['name', 'priceMinor', 'sku']);
assert.equal(productPatchSchema.safeParse({}).success, false);
assert.equal(productPatchSchema.safeParse({ name: 'x' }).success, true);
for (const id of ['0', '1e3', 'abc', '007', ' 7', '-1', '']) assert.equal(idParamsSchema.safeParse({ id }).success, false, `id ${JSON.stringify(id)} must fail`);
assert.deepEqual(idParamsSchema.parse({ id: '7' }), { id: 7 });
const dup = orderCreateSchema.safeParse({ items: [{ productId: 1, quantity: 1 }, { productId: 1, quantity: 2 }] });
assert.deepEqual(dup.error.issues[0].path, ['items', 1, 'productId']);
console.log('validation: all assertions passed');
```

Why `' 7'` and `'007'` fail: the regex `^[1-9]\d{0,14}$` accepts only canonical decimal integers, so each resource has exactly one valid URL for an id. That avoids duplicate-URL issues (caches, authorization rules keyed on the path) and rejects `1e3` and hexadecimal that `Number()` would happily accept.

</details>

## Pitfalls

- **`z.coerce.boolean()` for flags.** `'false'` becomes `true`. Use an enum and a transform.
- **`z.coerce.number()` on ids and limits.** Accepts `''` (as 0), `null`, `'1e3'`, `'0x10'`. Use a regex first.
- **Default `strip` on write inputs.** The client believes extra fields were applied. Use `.strict()` and tell them.
- **No maximums.** Unlimited strings and arrays inside the body limit.
- **Echoing rejected input** in error details or logs. Return paths and codes, not values.
- **Returning Zod's `flatten()` structure** as your contract. Map to your own `{ path, code, message }` list.
- **Building schemas inside handlers.** Allocation per request.
- **Validating in the service layer** (too late: HTTP-specific input shapes leak into it) or **not at all in internal code paths** that receive data from queues.
- **Forgetting that `parse` returns a new object.** Use the result; keep using `req.body` and you use the unvalidated data.
- **Asserting types instead of parsing** (`as ProductCreate`) in a place that "obviously" gets valid data.
- **Using `z.string().email()` as proof an address exists.** It checks syntax only.
- **Relying on client-side validation.** It is a convenience; the server is the boundary.

## Interview corner

**1. [J] Why validate request data on the server if the frontend already validates?**
Because the frontend is not a trust boundary: anyone can call the API directly with any payload. Server validation protects data integrity and security (injection, mass assignment, resource exhaustion) and gives consistent errors. Client validation is only a user-experience aid.
*Follow-up: where do you put it?* At the edge of the controller, before any business logic, using a schema.

**2. [J] What is Zod and what do `parse` and `safeParse` do?**
A TypeScript-first schema library: you declare a schema once and get run-time validation plus an inferred static type. `parse` throws a `ZodError` on invalid data and returns the typed value otherwise; `safeParse` returns `{ success, data }` or `{ success: false, error }` so you can handle failures without exceptions.
*Follow-up: what happens to unknown keys by default?* They are stripped from the output; `.strict()` makes them an error.

**3. [J] What status code and body do you return for validation errors?**
`422` (or `400`, by convention) with the standard error body and a `details` list of `{ path, code, message }` for every failing field, never echoing the input values.
*Follow-up: why all errors at once?* One round trip for the user to fix everything.

**4. [M] Why is `z.coerce.boolean()` dangerous, and how do you parse query flags?**
`coerce.boolean` uses JavaScript truthiness, so every non-empty string including `'false'` becomes `true`. For query parameters I use `z.enum(['true','false']).transform(v => v === 'true')`, which rejects anything else with a clear error.
*Follow-up: what other coercions surprise people?* `coerce.number` turns `''` and `null` into 0, `'1e3'` into 1000 and `['5']` into 5; I validate the string with a regex first.

**5. [M] How do `strip`, `strict` and `passthrough` differ, and which do you use for write endpoints?**
Strip (default) removes unknown keys silently; `strict` rejects them; `passthrough` keeps them. For write endpoints I use `strict`, so clients get explicit feedback and mass-assignment fields never reach the service, and at minimum the parsed output only contains known fields. `passthrough` is only for proxying data I deliberately do not own.
*Follow-up: what is mass assignment?* A client sets fields it should not control (`role`, `onHand`, `isAdmin`) because the code copies the request body into a model.

**6. [M] How do you keep types and validation in sync?**
By deriving the type from the schema (`z.infer`) and never writing it separately, so that a change in the schema changes the type and the compiler shows every caller that needs updating. Input and output types can differ (`z.input` vs `z.output`) when transforms or defaults are involved; services use the output type.
*Follow-up: where can they still drift?* At database and external API boundaries; test those with contract tests, or generate types from the source of truth (Prisma, OpenAPI).

**7. [S] Design validation for a service that receives data from HTTP, a message queue and a third-party webhook.**
One schema per message kind, defined with the owning module and reused across entry points; each entry point parses at its boundary and converts to domain types; failures are handled according to the transport (422 for HTTP, dead-letter queue with a reason for messages, 400 plus an alert for webhooks, after authenticity is checked). Schemas are versioned with the message type, tolerant of unknown fields in consumers (additive changes) and strict in producers. Parsing never logs full payloads with personal data, and schema changes are contract-tested against recorded samples.
*Follow-up: strict or tolerant for incoming events from another team?* Tolerant of additions, strict about what you depend on; otherwise producers cannot evolve.

**8. [S] A malicious client sends a 2 MB array of tiny objects within your 5 MB body limit. What does validation have to do with it?**
The body limit stops large payloads but not a payload that is expensive per byte. Schemas need `max` on arrays and strings, depth limits for nested structures, and the parse step must be cheap before expensive work (database calls) starts. I also bound cost with per-route body limits and rate limits, and measure parse time. A schema that accepts 100,000 order items makes the next layers do 100,000 queries.
*Follow-up: how do you test for it?* Property or fuzz tests with oversized inputs, and a load test with large valid payloads to see latency and memory.

## In a real codebase

Zod is this repository's validation library, used exactly at the edge as in today's lesson. [src/lib/validate.ts](../../../../src/lib/validate.ts) exports `parseWithSchema(schema, data)`: it calls `safeParse` and, on failure, throws `AppError(400, 'VALIDATION_ERROR', 'Invalid request', result.error.flatten())`. Controllers call it first, for example `parseWithSchema(fundsQuerySchema, req.query)` in `analytics-funds.controller.ts`, and pass the typed result to the service, so services never see `req` or untyped input. Its comment explains the one generic wrinkle (the schema's `Input` type legitimately differs from `Output` for schemas using `.coerce()` or `.default()`), the `z.input`/`z.output` distinction from above. Shared schemas live in `src/modules/analytics-core/analytics-query.schema.ts`, with a `csvParam` helper (comma lists turned into validated arrays), `booleanParam(default)` for flags (not `z.coerce.boolean()`), and base schemas extended per endpoint, matching "one schema, reused". `src/config/env.ts` also validates the environment with Zod (`z.coerce.number()` for `PORT`, `z.preprocess` to turn empty strings into `undefined`), which Day 33 returns to. Differences from today's design: the repository answers `400` rather than `422`, and returns Zod's `flatten()` structure as `details`, which ties the response contract to the library's shape; mapping to a flat `{ path, code, message }` list, as above, is the more stable choice.

## Further reading

- Zod documentation: https://zod.dev/
- Alexis King, "Parse, don't validate": https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/
- OWASP, Input Validation Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
