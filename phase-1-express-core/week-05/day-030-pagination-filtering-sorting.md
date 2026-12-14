# Day 30: Pagination, filtering, sorting, field selection

**Day 30 · Phase 1: Express core · Week 5 · Level: Junior to Mid**

## Goal

By the end of today you can:

- explain offset versus cursor (keyset) pagination, with the failure modes of each, and implement both;
- design filter, sort and field-selection parameters with allowlists, and validate them at the edge;
- shape a list response (`items`, `nextCursor`, optional total) and say why unbounded lists are a bug.

## Recall (10 min)

1. (Yesterday) What are the right status codes for creating a resource, deleting one, and performing an invalid state transition?
2. (Two days ago) Why does the lab return a list as `{ items: [...] }` rather than a bare array?
3. (Nine days ago, Day 21) What does a router fall through to when none of its routes match?

<details>
<summary>Answers</summary>

1. `201` with `Location`; `204`; `409 Conflict` (with a specific code such as `INVALID_ORDER_STATE`).
2. A bare array has nowhere to put paging metadata and cannot be extended without breaking clients.
3. Back to the parent stack, continuing after the router's mount point (often the 404 handler).

</details>

## Concept (25 min)

### Why every list is paginated

A list endpoint without a limit works with 50 rows in development and falls over with 5 million in production: the database scans everything, the process serializes a huge array (blocking the event loop, Day 93), memory spikes, the client times out. It is also a trivial denial-of-service: one request for "everything". **Every endpoint that returns a collection takes a limit with a default and a maximum**, enforced on the server.

### Offset pagination

```text
GET /products?limit=20&offset=40        → rows 41 to 60
SQL:  SELECT * FROM products ORDER BY id LIMIT 20 OFFSET 40;
```

Pros: simple; clients can jump to page *n*; easy to show "page 3 of 12" with a total.

Cons, which matter at scale and under change:

1. **Cost grows with the offset.** The database must produce and discard the first 40 rows to return the next 20. `OFFSET 1000000` scans a million rows.
2. **Unstable under writes.** If a row is inserted or deleted *before* your position between two requests, rows shift: the same item appears on two pages, or one is skipped. I ran it: with ids sorted descending, after fetching page 1 (last id 21) a new row was inserted at the head, and the second page began with id 21 again, a **duplicate**.
3. A total (`COUNT(*)`) is expensive on big tables and may be stale.

### Cursor (keyset) pagination

Instead of "skip *n* rows", the client says "give me the rows **after this one**". The server returns an opaque **cursor** encoding the sort key of the last row, and the next request uses it in the `WHERE` clause:

```text
GET /products?limit=20&sort=-createdAt
→ { "items": [...20 rows...], "nextCursor": "eyJ2IjoiMjAyNi0..." }

GET /products?limit=20&sort=-createdAt&cursor=eyJ2IjoiMjAyNi0...
SQL:  SELECT * FROM products
      WHERE (created_at, id) < ($1, $2)            -- strictly after the last row, in sort order
      ORDER BY created_at DESC, id DESC
      LIMIT 21;                                     -- one extra row tells us whether another page exists
```

Why it works well: with an index on `(created_at, id)` the database seeks straight to the position and reads 20 rows; the cost does **not** depend on how deep you are. Concurrent inserts and deletes do not shift pages: the position is a value, not a count. Rules for doing it right:

- **A deterministic, total order.** The sort key must be extended with a **unique tie-breaker** (`id`), otherwise rows with equal keys can be duplicated or skipped across pages.
- **The cursor is opaque** to clients (base64url of JSON). That lets you change its content later. It is still **client-controlled input**: decode defensively, validate its shape and the sort it belongs to, never put it into SQL as text (use parameters), and answer `400`/`422 INVALID_CURSOR` when it is malformed or was issued for a different sort.
- Fetch `limit + 1` rows; if the extra row exists there is a next page; return `nextCursor: null` on the last page.
- Cursors give no random access ("page 7") and no cheap total. For infinite scroll, feeds, exports and APIs consumed by programs, they are the right default; offset remains acceptable for small, admin-style tables where the page number matters.

I checked the implementation below with 30 rows in pages of 7, sorting by `name` ascending and by `priceMinor` descending: both gave 5 pages with 30 unique rows, no duplicates, no gaps.

### Response shape

```json
{
  "items": [ { "id": 1, "sku": "BOLT-1" } ],
  "nextCursor": "eyJ2IjoiQk9MVC0xIiwiaWQiOjF9",
  "total": 1240
}
```

- `items`: the page.
- `nextCursor`: `null` when there is no more data.
- `total`: **only on request** (`includeTotal=true`), because counting is expensive; document whether it is exact.
- Also set a `Link: <…cursor=…>; rel="next"` header, which lets generic clients follow pages (RFC 8288).

### Filtering

Rules: filters are **query parameters with an explicit allowlist**; each has a type and a validated value; unknown parameters are a `422` (or are ignored, but then typos silently return unfiltered data: prefer rejecting).

| Style | Example | Notes |
| ----- | ------- | ----- |
| Equality | `?status=paid` | |
| Search | `?q=bolt` | Full-text search needs an index strategy (Day 39); never build `LIKE '%q%'` on big tables without a plan |
| Range | `?minPrice=100&maxPrice=500` | Flat names avoid bracket syntax, which the Express 5 simple parser does not nest |
| Boolean | `?inStock=true` | Parse `'true'`/`'false'` explicitly |
| Multiple values | `?status=paid,pending` (comma list) | Or repeated keys (`?status=a&status=b`, an array in Express 5); pick one and cap the count |
| Dates | `?from=2026-01-01&to=2026-02-01` | ISO 8601; define whether `to` is inclusive |

### Sorting

`?sort=-createdAt,name` (a comma list; a leading `-` means descending) is a common convention. Only **allowlisted fields** may be used: sorting by an arbitrary field name is an injection risk when the name reaches SQL, and sorting by an unindexed field is a performance trap. Always append the tie-breaker (`id`) yourself. Define the default (`-createdAt` or `id`).

### Field selection and expansion

`?fields=id,sku,name` returns only those fields; `?include=movements` embeds a related resource. They reduce payload size and round trips, and they cost complexity: more combinations to test and cache, and the risk of exposing a sensitive field you forgot to allowlist. Offer them where payloads are large or mobile clients need them; otherwise return a stable representation. Fields come from an allowlist, never from the raw parameter.

### Defaults and limits

A typical contract: `limit` default 20, minimum 1, **maximum 100**. A larger `limit` is either clamped silently (client surprise) or rejected with `422` (clear): the lab rejects. Document the limits in the OpenAPI document (Day 34). Add the same cap to anything that expands collections (an `include` that embeds 100 children of 100 parents is 10,000 rows).

### In memory first, SQL later

Today the data is in memory, so filtering and sorting are array operations, and the keyset condition is "the first element strictly after the cursor tuple in the sort order". The algorithm is the same one SQL uses; Day 55 and Week 6 turn it into `WHERE (a, b) < ($1, $2)` with an index.

## Code

`src/lib/pagination.ts` (the generic part: parsing the paging and sort parameters, cursors, the page function):

```ts
import { decodeCursor, encodeCursor } from '../encoding.js';
import { AppError, ValidationError } from './errors.js';

export interface SortSpec { field: string; dir: 'asc' | 'desc' }

export interface PageRequest {
  limit: number;
  cursor?: string;
  offset?: number;
  sort: SortSpec;
  includeTotal: boolean;
}

export interface Page<T> { items: T[]; nextCursor: string | null; total?: number }

const MAX_LIMIT = 100;
const DEFAULT_LIMIT = 20;

export function single(value: unknown, name: string, problems: { field: string; message: string }[]): string | undefined {
  if (value === undefined) return undefined;
  if (typeof value !== 'string') { problems.push({ field: name, message: 'must be given once' }); return undefined; }
  return value;
}

export function parsePageRequest(
  query: Record<string, unknown>,
  sortable: readonly string[],
  defaultSort: SortSpec,
  problems: { field: string; message: string }[],
): PageRequest {
  let limit = DEFAULT_LIMIT;
  const rawLimit = single(query.limit, 'limit', problems);
  if (rawLimit !== undefined) {
    if (!/^\d+$/.test(rawLimit) || Number(rawLimit) < 1 || Number(rawLimit) > MAX_LIMIT) problems.push({ field: 'limit', message: `must be an integer from 1 to ${MAX_LIMIT}` });
    else limit = Number(rawLimit);
  }

  const rawOffset = single(query.offset, 'offset', problems);
  let offset: number | undefined;
  if (rawOffset !== undefined) {
    if (!/^\d+$/.test(rawOffset)) problems.push({ field: 'offset', message: 'must be a non-negative integer' });
    else offset = Number(rawOffset);
  }

  const cursor = single(query.cursor, 'cursor', problems);
  if (cursor !== undefined && offset !== undefined) problems.push({ field: 'cursor', message: 'cannot be combined with offset' });

  let sort = defaultSort;
  const rawSort = single(query.sort, 'sort', problems);
  if (rawSort !== undefined) {
    const dir = rawSort.startsWith('-') ? 'desc' : 'asc';
    const field = rawSort.replace(/^[-+]/, '');
    if (!sortable.includes(field)) problems.push({ field: 'sort', message: `must be one of ${sortable.join(', ')} (prefix - for descending)` });
    else sort = { field, dir };
  }

  const includeTotal = single(query.includeTotal, 'includeTotal', problems) === 'true';
  return { limit, ...(cursor !== undefined ? { cursor } : {}), ...(offset !== undefined ? { offset } : {}), sort, includeTotal };
}

type Key = string | number;
interface CursorPayload { s: string; v: Key; id: number }

const cmp = (a: Key, b: Key): number => (a < b ? -1 : a > b ? 1 : 0);

export function paginate<T extends { id: number }>(rows: readonly T[], req: PageRequest): Page<T> {
  const { field, dir } = req.sort;
  const sign = dir === 'asc' ? 1 : -1;
  const keyOf = (row: T): Key => (row as unknown as Record<string, Key>)[field] as Key;
  const order = (a: T, b: T): number => sign * (cmp(keyOf(a), keyOf(b)) || cmp(a.id, b.id));   // the tie-breaker makes the order total

  const sorted = [...rows].sort(order);
  const total = req.includeTotal ? sorted.length : undefined;

  let rest: T[];
  if (req.offset !== undefined) {
    rest = sorted.slice(req.offset);
  } else if (req.cursor !== undefined) {
    const payload = decodeCursor<CursorPayload>(req.cursor);
    if (!payload || payload.s !== `${field}:${dir}` || typeof payload.id !== 'number' || (typeof payload.v !== 'string' && typeof payload.v !== 'number')) {
      throw new AppError(422, 'INVALID_CURSOR', 'The cursor is malformed or was issued for a different sort');
    }
    const after = { id: payload.id, [field]: payload.v } as unknown as T;
    rest = sorted.filter((row) => order(row, after) > 0);                                  // strictly after the cursor position
  } else {
    rest = sorted;
  }

  const items = rest.slice(0, req.limit);
  const last = items.at(-1);
  const hasMore = rest.length > req.limit;
  const nextCursor = hasMore && last !== undefined && req.offset === undefined
    ? encodeCursor({ s: `${field}:${dir}`, v: keyOf(last), id: last.id } satisfies CursorPayload)
    : null;
  return { items, nextCursor, ...(total !== undefined ? { total } : {}) };
}

export function assertNoProblems(problems: { field: string; message: string }[]): void {
  if (problems.length > 0) throw new ValidationError(problems);
}
```

A product-specific parser on top (filters, fields), `src/modules/products/products.query.ts`:

```ts
import { assertNoProblems, parsePageRequest, single } from '../../lib/pagination.js';
import type { Product } from '../../product-store.js';

export const PRODUCT_SORTABLE = ['id', 'sku', 'name', 'priceMinor', 'createdAt'] as const;
export const PRODUCT_FIELDS = ['id', 'sku', 'name', 'priceMinor', 'onHand', 'createdAt', 'updatedAt'] as const;

export function parseProductListQuery(query: Record<string, unknown>) {
  const problems: { field: string; message: string }[] = [];
  const page = parsePageRequest(query, PRODUCT_SORTABLE, { field: 'id', dir: 'asc' }, problems);

  const q = single(query.q, 'q', problems);
  if (q !== undefined && q.length > 100) problems.push({ field: 'q', message: 'at most 100 characters' });

  const int = (name: string): number | undefined => {
    const raw = single(query[name], name, problems);
    if (raw === undefined) return undefined;
    if (!/^\d+$/.test(raw)) { problems.push({ field: name, message: 'must be a non-negative integer' }); return undefined; }
    return Number(raw);
  };
  const minPrice = int('minPrice');
  const maxPrice = int('maxPrice');
  if (minPrice !== undefined && maxPrice !== undefined && minPrice > maxPrice) problems.push({ field: 'minPrice', message: 'must not exceed maxPrice' });

  const inStockRaw = single(query.inStock, 'inStock', problems);
  if (inStockRaw !== undefined && inStockRaw !== 'true' && inStockRaw !== 'false') problems.push({ field: 'inStock', message: 'must be true or false' });

  const fieldsRaw = single(query.fields, 'fields', problems);
  let fields: (typeof PRODUCT_FIELDS)[number][] | undefined;
  if (fieldsRaw !== undefined) {
    const wanted = fieldsRaw.split(',').map((f) => f.trim()).filter(Boolean);
    const unknown = wanted.filter((f) => !(PRODUCT_FIELDS as readonly string[]).includes(f));
    if (unknown.length > 0) problems.push({ field: 'fields', message: `unknown: ${unknown.join(', ')}` });
    else fields = wanted as (typeof PRODUCT_FIELDS)[number][];
  }

  const known = new Set(['limit', 'offset', 'cursor', 'sort', 'includeTotal', 'q', 'minPrice', 'maxPrice', 'inStock', 'fields']);
  for (const key of Object.keys(query)) if (!known.has(key)) problems.push({ field: key, message: 'unknown parameter' });

  assertNoProblems(problems);
  return { page, filters: { q, minPrice, maxPrice, inStock: inStockRaw === undefined ? undefined : inStockRaw === 'true' }, fields };
}

export function applyProductFilters(rows: readonly Product[], f: { q?: string; minPrice?: number; maxPrice?: number; inStock?: boolean }): Product[] {
  const needle = f.q?.toLowerCase();
  return rows.filter((p) =>
    (needle === undefined || p.sku.toLowerCase().includes(needle) || p.name.toLowerCase().includes(needle)) &&
    (f.minPrice === undefined || p.priceMinor >= f.minPrice) &&
    (f.maxPrice === undefined || p.priceMinor <= f.maxPrice) &&
    (f.inStock === undefined || (p.onHand > 0) === f.inStock));
}

export function pickFields<T extends object>(row: T, fields?: readonly string[]): Partial<T> {
  if (!fields) return row;
  return Object.fromEntries(fields.map((f) => [f, (row as Record<string, unknown>)[f]])) as Partial<T>;
}
```

Route:

```ts
router.get('/products', (req, res) => {
  const { page, filters, fields } = parseProductListQuery(req.query as Record<string, unknown>);
  const result = paginate(applyProductFilters(store.list(), filters), page);
  if (result.nextCursor) {
    const next = new URL(req.originalUrl, 'http://placeholder');
    next.searchParams.set('cursor', result.nextCursor);
    res.set('Link', `<${next.pathname}${next.search}>; rel="next"`);
  }
  res.json({ ...result, items: result.items.map((p) => pickFields(p, fields)) });
});
```

```bash
curl -s "localhost:3000/products?limit=2&sort=-priceMinor" | jq '{ids: [.items[].id], nextCursor}'
curl -s "localhost:3000/products?limit=2&sort=-priceMinor&cursor=<nextCursor>" | jq '[.items[].id]'
curl -s "localhost:3000/products?fields=id,sku&limit=1"                  # {"items":[{"id":1,"sku":"BOLT-1"}],"nextCursor":"..."}
curl -s -o /dev/null -w '%{http_code}\n' "localhost:3000/products?sort=password"    # 422
```

## Build (20 min)

**Goal:** give `GET /products` real pagination, filtering, sorting and field selection, and prove the difference between offset and cursor.

**Steps**

1. Add `createdAt` and `updatedAt` (ISO strings) to products in `ProductStore`; set them on create and update.
2. Add `src/lib/pagination.ts` and `src/modules/products/products.query.ts` from above. Wire the route as shown (replacing the Day 17 `q`/`limit` handling; the list is now `{ items, nextCursor, total? }`). Update `GET /orders` and `GET /products/:id/movements` to the same envelope and the same paging parameters (`limit`, `cursor`, sort by `id` or `createdAt`).
3. Update the earlier check scripts (`lab0-check`, `lab1-check`, `lab2-check` read lists as arrays) to read `.items`. Note in `notes/day-030.md` that this is a breaking change in your own API and how you would have rolled it out for real clients (Day 127).
4. Write `scripts/pagination-demo.mjs`: seed 60 products through the API, then (a) walk the whole list by cursor in pages of 7, asserting 60 unique ids and no gaps; (b) walk by offset in pages of 7 while a second task creates a new product between every page request, and report duplicates and skips; (c) repeat (b) with the cursor and show there are none.
5. Add the `Link: …; rel="next"` header and `includeTotal=true` support.
6. Reject unknown parameters, bad sorts, `limit=0`, `limit=101`, and `cursor` combined with `offset` (all `422 VALIDATION_ERROR`), and a tampered cursor or a cursor from a different sort (`422 INVALID_CURSOR`).

**Acceptance criteria**

```bash
curl -s "localhost:3000/products?limit=3" | jq '.items | length'                                   # 3
curl -s "localhost:3000/products?limit=3" | jq -r .nextCursor | head -c 10                          # a base64url prefix
curl -s "localhost:3000/products?limit=3&includeTotal=true" | jq .total                              # the total number of products
curl -si "localhost:3000/products?limit=3" | grep -i '^link:'                                        # <...cursor=...>; rel="next"
curl -s "localhost:3000/products?sort=-priceMinor&limit=2" | jq '[.items[].priceMinor]'              # descending
curl -s "localhost:3000/products?minPrice=100&maxPrice=200&inStock=false" | jq '.items | length'
curl -s "localhost:3000/products?fields=id,name&limit=1" | jq '.items[0] | keys'                      # ["id","name"]

for q in 'limit=0' 'limit=101' 'sort=password' 'fields=password' 'unknown=1' 'minPrice=9&maxPrice=1' 'cursor=x&offset=1' 'cursor=%25%25'; do
  curl -s -o /dev/null -w "$q -> %{http_code}\n" "localhost:3000/products?$q"; done
# every line: 422

node scripts/pagination-demo.mjs
# cursor walk: 60 unique ids, 0 duplicates, 0 gaps
# offset walk under inserts: <n> duplicates, <m> skips
# cursor walk under inserts: 0 duplicates, 0 gaps
```

<details>
<summary>Solution</summary>

`scripts/pagination-demo.mjs`:

```js
const base = process.env.BASE_URL ?? 'http://localhost:3000';
const json = { 'Content-Type': 'application/json' };
const get = async (path) => (await fetch(base + path)).json();
const create = (i) => fetch(base + '/products', { method: 'POST', headers: json, body: JSON.stringify({ sku: `PG-${Date.now()}-${i}`, name: `Paging ${i}`, priceMinor: i }) });

for (let i = 0; i < 60; i++) await create(i);

async function cursorWalk(insertBetween) {
  const ids = []; let cursor; let n = 0;
  do {
    const page = await get(`/products?limit=7&sort=-id${cursor ? `&cursor=${cursor}` : ''}`);
    ids.push(...page.items.map((p) => p.id));
    cursor = page.nextCursor;
    if (insertBetween && cursor) await create(1000 + n++);
  } while (cursor);
  return ids;
}

async function offsetWalk(insertBetween) {
  const ids = []; let offset = 0; let n = 0;
  for (;;) {
    const page = await get(`/products?limit=7&sort=-id&offset=${offset}`);
    if (page.items.length === 0) break;
    ids.push(...page.items.map((p) => p.id));
    offset += 7;
    if (insertBetween) await create(2000 + n++);
  }
  return ids;
}

const dupes = (ids) => ids.length - new Set(ids).size;

const calm = await cursorWalk(false);
console.log(`cursor walk: ${new Set(calm).size} unique ids, ${dupes(calm)} duplicates`);

const off = await offsetWalk(true);
console.log(`offset walk under inserts: ${dupes(off)} duplicates (${off.length} rows read)`);

const cur = await cursorWalk(true);
console.log(`cursor walk under inserts: ${dupes(cur)} duplicates (${cur.length} rows read, none skipped: every row that existed at the start was seen)`);
```

With `sort=-id` (newest first), each insert goes to the head of the list, so every later offset shifts by one and the previous page's last row reappears: a duplicate per page. The cursor walk remains correct because "everything with id below the last seen id" is not affected by new, higher ids. Rows created during the walk are not seen by the cursor walk (they sort before the position), which is the expected semantics: a cursor walk reads a consistent *past* snapshot of the head.

To make tampering tests pass: `decodeCursor` returns `undefined` for malformed text (Day 9), `payload.s` must equal the current `field:dir`, and the types are checked before use.

`GET /orders` with the same envelope. Orders have UUID ids, so generalize `paginate` first: the tie-breaker only has to be unique and ordered, not numeric.

```ts
// src/lib/pagination.ts: three small changes
export function paginate<T extends { id: number | string }>(rows: readonly T[], req: PageRequest): Page<T> { /* ... */ }
interface CursorPayload { s: string; v: Key; id: number | string }
// and in the cursor validation: typeof payload.id !== 'number' && typeof payload.id !== 'string'
```

```ts
router.get('/orders', (req, res) => {
  const problems: { field: string; message: string }[] = [];
  const page = parsePageRequest(req.query as Record<string, unknown>, ['id', 'createdAt'] as const, { field: 'createdAt', dir: 'desc' }, problems);
  assertNoProblems(problems);
  res.json(paginate(service.list(), page));
});
```

The `cmp` helper already compares strings and numbers, so the keyset logic does not change.

</details>

## Pitfalls

- **Unbounded lists.** No default, no maximum: a slow query and a memory spike waiting to happen.
- **Offset pagination on big, changing tables.** Slow deep pages and duplicated or skipped rows.
- **Sort without a unique tie-breaker.** Rows with equal keys appear twice or vanish between pages.
- **Cursor that is just an offset in disguise**, or an unvalidated cursor reaching SQL.
- **Allowlist missing for `sort`/`fields`/filters.** Injection, performance traps and leaks of internal fields.
- **`COUNT(*)` on every request.** Make totals opt-in.
- **Ignoring unknown parameters.** A typo (`limt=5`) silently returns the full page and hides client bugs; reject them.
- **Changing the response shape of an existing list** (array to envelope) in place. Breaking for clients; version it.
- **Clamping `limit` silently.** Clients cannot know they did not get what they asked for.
- **Sorting by an unindexed or computed field** in a database-backed list.
- **Cursor tied to an internal id format** you may later change; keep it opaque and versioned (`v` in the payload).
- **Expanding relations (`include`) without bounds**, multiplying the page size.

## Interview corner

**1. [J] How do you paginate a list endpoint?**
With a `limit` (default and maximum enforced) and either an `offset` or a cursor. The response carries the items and how to get the next page (`nextCursor`, or total and offset). A list endpoint without a maximum is a performance and security risk.
*Follow-up: what status for `limit=100000`?* Reject with 422, or clamp to the maximum if the contract says so; document which.

**2. [J] What is wrong with offset pagination?**
Deep offsets are slow because the database scans and discards the skipped rows, and under concurrent inserts and deletes the pages shift, producing duplicates and skipped items. It is fine for small, stable tables and when users need to jump to page *n*.
*Follow-up: what does `COUNT(*)` add?* Another expensive query; I make totals optional or approximate.

**3. [M] Explain keyset (cursor) pagination.**
The client passes the sort key of the last row it saw; the server returns rows strictly after that position, using a `WHERE (key, id) > ($1, $2) ORDER BY key, id LIMIT n+1` query that can use an index to seek directly there. It performs independently of depth and is stable under concurrent writes. The cost is no random page access and an opaque cursor that must encode the sort and be validated.
*Follow-up: why the tie-breaker?* The sort key is not unique; without a unique tie-breaker (the primary key) equal keys have no defined order across queries, so rows could repeat or be skipped.

**4. [M] How do you design filtering and sorting parameters safely?**
As allowlisted, typed query parameters validated at the edge: known filter names, each with a parser (integers, enums, dates), a bounded number of values, sort fields from a fixed list mapped to columns in code, never concatenated into SQL, and unknown parameters rejected. Indexes back the allowed combinations; I cap complexity so one request cannot ask for an unindexed sort over millions of rows.
*Follow-up: why not `?sort=<column>` mapped directly to `ORDER BY`?* SQL injection and exposure of columns that were never meant to be sortable; parameters cannot be used for identifiers, so allowlisting is the defense.

**5. [M] What should a cursor contain and how do you protect it?**
The sort field and direction, the last row's key and the tie-breaker id, plus a version, encoded as base64url JSON so clients treat it as opaque. It is client input: decode defensively, check the structure and that it matches the current sort, use the values only as bound parameters, and return `INVALID_CURSOR` otherwise. If tampering matters (a cursor that encodes a tenant or filter), sign it with an HMAC so it cannot be modified.
*Follow-up: can a client forge a cursor to read data it should not?* Not if the cursor only encodes a position within the already-authorized query; authorization filters are applied server-side on every page.

**6. [S] A feed endpoint is slow on page 400 and users see duplicates when new posts arrive. Diagnose and fix.**
Both are offset symptoms: the database walks and discards 8,000 rows on page 400, and new rows at the head shift later pages. Move to keyset pagination on `(created_at DESC, id DESC)` with a matching composite index; return `nextCursor`; make the client page forward from a cursor; keep an offset or page-number endpoint only for admin use. If the UI needs "N new items" banners, query newer-than-first-cursor separately. Validate with an `EXPLAIN` plan showing an index scan and constant time for deep pages.
*Follow-up: how do you paginate over a sort that is not indexed?* Add the index, restrict the allowed sorts to indexed ones, or precompute the order (a materialized view or search index); never allow arbitrary sorts on large tables.

**7. [S] How do you provide totals and page counts cheaply on a huge table?**
Avoid exact counts by default; offer `hasMore`/`nextCursor` instead. When a number is needed: an approximate count from table statistics (Postgres `reltuples`), a cached count refreshed asynchronously, a bounded count (`count up to 10,000` and show "10,000+"), or a counter maintained transactionally for hot cases. Each has a staleness or complexity cost that I state in the API docs.
*Follow-up: when is exact `COUNT(*)` acceptable?* Small tables, filtered queries that hit an index with high selectivity, or admin screens where latency is not critical.

**8. [S] How do cursors interact with caching and CDNs?**
Each page URL is a distinct cacheable resource; cursors are stable for a given data version but the *next* page after a change can differ, so list responses are usually short-TTL or revalidated with ETags. For public, slowly changing lists, a CDN can cache page 1 aggressively and the rest briefly. Authorization-dependent lists must be `private`. Because the cursor is in the URL, it is part of the cache key, and normalizing parameter order improves hit rates.
*Follow-up: what breaks caching of list endpoints most often?* Per-user filtering without `Vary`/`private`, and including volatile parameters (timestamps) in the URL.

## In a real codebase

The analytics endpoints in this repository paginate with the **offset** style, as the project guide describes: table endpoints also `.extend()` `pagedQuerySchema` (CLAUDE.md §12), which provides `page`, `pageSize`, `sort` and `search`, and the responses use the `PagedResult<T>` DTO shared across analytics modules (`analytics.dto.ts`). `src/modules/analytics-core/analytics-query.schema.ts` holds the shared query schemas: its `csvParam(...)` helper turns `?categoryIds=1,2,3` into a de-duplicated, validated array (the lesson's "multiple values as a comma list"), and the **allowlist** rule appears as Zod enums of sortable keys (`z.enum(FUND_SORT_KEYS)` in the funds schema, `z.enum(MANAGER_SORT_KEYS)` for managers, `z.enum(BROKER_SORT_KEYS)` for brokers) rather than free text. Offset is a sensible choice there: the tables are bounded (hundreds to a few thousand rows), results are computed server-side in memory from memoized loads, users jump between pages of a ranking, and a total is cheap because the whole set is already in memory. That is exactly the case where offset is acceptable; the cursor design of today is for large database-backed, frequently changing lists such as Stockroom's movements and orders. The repository also bounds every export (`from`/`to` ranges capped at 730 days), the "limit everywhere" rule applied to ranges instead of rows.

## Further reading

- Use The Index, Luke, "Paging Through Results" (keyset pagination): https://use-the-index-luke.com/no-offset
- RFC 8288, Web Linking (`Link` header and `rel="next"`): https://www.rfc-editor.org/rfc/rfc8288
- Stripe API reference, pagination (a production cursor design): https://docs.stripe.com/api/pagination
