# Day 109: GraphQL essentials vs REST; N+1 and DataLoader

**Day 109 · Phase 5: Performance and scale · Week 16 · Level: Senior**

## Goal

By the end of today you can:

- explain how a GraphQL server executes a query (parse, validate, execute field by field through resolvers) and what that model changes compared with REST: one endpoint, client-chosen shape, errors next to data, no HTTP caching by URL;
- show the N+1 problem in resolvers with numbers and fix it with DataLoader, and explain why loaders must be **per request** and why batching depends on the event loop's ticks;
- serve GraphQL from Express with graphql-js alone, with the protections a public graph needs: depth and size limits, introspection off in production, authorization in resolvers, correct status codes.

## Recall (10 min)

1. (Day 108) In an SSE resume, why must the server subscribe to live changes **before** running the replay query?
2. (Day 102) Why can a CDN cache `GET /v1/products?limit=20` but not a `POST` that asks for the same data?
3. (Day 75) What does a contract test from an OpenAPI document check, and what does it not check?

<details>
<summary>Answers</summary>

1. The replay is asynchronous; a change committed after the query started is neither in its result nor delivered live if the subscription comes later, and the client's cursor moves past it forever (13 of 428 changes lost in the Day 108 test). Subscribing first and buffering, then de-duplicating by id, closes the gap.
2. HTTP caches key responses by method and URL (plus `Vary` headers); `POST` is not cacheable by default because it may change state and its meaning is in the body, which the cache key does not include. That is why GraphQL over `POST` gets no CDN caching unless you add `GET` with persisted queries.
3. That the implementation's requests and responses match the documented schema: paths, methods, status codes, required fields and types, so clients can rely on the shape. It does not check business correctness (the right numbers), performance, or behaviour the document does not describe.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0, **graphql-js 17.1.0** and **dataloader 2.2.3**; no GraphQL server framework. The "database" is in memory but behaves like one where it matters: a pool of 10 concurrent queries, a fixed latency per round trip (2 ms requested; Windows timers stretch short sleeps towards 15 ms, so read the **round-trip counts** first and the times second), and fresh copies of rows on every query.

### What GraphQL is, from the server's side

GraphQL is a query language and an execution model, not a transport or a database. The server publishes a **schema** (types, fields, arguments) and the client sends a document that selects exactly the fields it wants:

```graphql
{
  orders(limit: 20) {
    id
    customer { email }
    items { quantity product { name onHand } }
  }
}
```

The server runs three steps for every request:

1. **Parse** the text into an AST. A syntax error stops here.
2. **Validate** the AST against the schema: every field exists on its type, arguments have the right types, fragments are used correctly, plus any rules you add (depth, cost, no introspection). A validation error stops here; nothing has executed.
3. **Execute**: starting from the root type (`Query`, `Mutation`), call each selected field's **resolver** with `(parent, args, context, info)`. A resolver returns a value or a promise; for object fields the executor descends into the returned object and calls the resolvers of the sub-selection. Sibling fields are resolved concurrently (`Query` fields and object fields in parallel; mutations' top-level fields in series).

The result is `{ data, errors }`. If a resolver throws, that field becomes `null`, an entry with a `path` goes into `errors`, and everything else still resolves: **partial success is normal**.

### GraphQL vs REST: what actually changes for a backend

| | REST (Days 29–34) | GraphQL |
| --- | --- | --- |
| Endpoints | one per resource and operation | one (`/graphql`), operations in the body |
| Response shape | chosen by the server, versioned | chosen per request by the client, within the schema |
| Over- and under-fetching | a fixed shape; several requests for related data | exactly the fields asked; related data in one request |
| Status codes | per resource and outcome | `200` with `errors` for execution failures; `4xx` only for request errors |
| HTTP caching | by URL; `ETag`, CDNs (Day 102) | `POST` is not cached; `GET` + persisted queries to get it back |
| Cost of a request | bounded by the endpoint you wrote | chosen by the client: depth, breadth, list sizes |
| Authorization | per endpoint (middleware) | per field and per object, in resolvers or the layer below |
| Evolution | versions (Day 34, Day 127) | add fields, deprecate (`@deprecated`), rarely version |
| Data loading | you write the queries per endpoint | resolvers per field: **N+1 by default** |
| Tooling | OpenAPI | the schema itself, introspection, typed clients |

GraphQL is strong where many clients need different shapes of a richly connected model (several apps, one graph; a gateway over several services). It costs more on the server: query cost control, per-field authorization, batching, and the loss of HTTP caching. For a small API with one client, REST is usually simpler.

### Experiment 1: N+1, then DataLoader

The query above: 20 orders, each with a customer and 3 items, each item with its product. Plain resolvers call the database once per field instance:

```text
plain resolvers (N+1)       round trips  101   time 155.5 ms
DataLoader per request      round trips    4   time  47.5 ms
```

101 = 1 (orders) + 20 (customers) + 20 (items, one query per order) + 60 (products, one per item).

My first version of the fake database had no pool limit, and N+1 came out **faster** (15.6 ms against 45.8 ms): 101 simulated queries all ran at once, while the loaders' 4 batches ran one level after another. A real database has a pool and a CPU; with the pool of 10 modelled, the honest picture above appeared. A benchmark of N+1 without the constraint that makes it expensive measures nothing. With a slower database (20 ms per round trip) it was 348 ms against 90 ms. The count is the real cost: every round trip takes a pool connection (Day 100), so one such request occupies the whole pool of 10 for a while and a few concurrent ones queue behind each other.

**DataLoader** collects the keys requested during one tick of the event loop and calls your **batch function** once with all of them:

```text
Order.customer resolver x20  -> customerLoader.load('c1'), .load('c2'), ...   (same tick)
DataLoader                   -> batch(['c1', ..., 'c10'])  -> SELECT ... WHERE id = ANY($1)   (one round trip)
```

The batch function's contract: given N keys, return an array of N values **in the same order** (or an `Error` per key), so the loader can resolve each `load()`. It also **caches** by key for its lifetime, so the same product requested by 6 items is fetched once. The four round trips are: orders; items for 20 orders and customers for 20 orders (in the same tick, so in parallel); products for 60 items (50 distinct keys at most, deduplicated by the loader's cache).

The same N+1 exists in REST code that loops over rows and queries per row (Day 46 with Prisma); GraphQL just makes it the default shape of the code, because each resolver knows only its parent.

### Batching is per tick

```text
await in a loop:  for (const id of [1,2,3,4,5]) await loader.load(id)   -> 5 round trips
Promise.all:      await Promise.all(ids.map((id) => loader.load(id)))     -> 1 round trip
```

DataLoader schedules the batch after the current job queue drains (a microtask/`process.nextTick`-based schedule; Day 5); `load()` calls made in the same synchronous run are batched, a `load()` made after an `await` of the previous one is a new batch. graphql-js calls sibling resolvers in the same pass, which is why loaders work inside resolvers; your own service code must collect keys before awaiting.

### Experiment 2: the query an attacker writes

The schema has a cycle (`Product.orders -> Order.items -> OrderItem.product -> Product.orders ...`), so a client can nest as deep as it likes:

```graphql
{ product(id: 1) { orders { items { product { orders { items { product { orders { items { product { name } } } } } } } } } } }
```

```text
depth 10, DataLoader          round trips  44   time 171.2 ms
depth 10, plain resolvers     round trips 294   time 519.4 ms
```

Each level multiplies the work; one more level or a larger `limit` and a single request ties up the pool for seconds. Defences, cheapest first:

- **A depth limit** as a validation rule: the document is rejected before any resolver runs. With a limit of 5, the normal orders query was accepted and the depth-10 query rejected with `Query is too deep: 6 > 5` (and the deeper levels).
- **A cost limit**: estimate cost from the AST (each field 1, list fields multiplied by their `limit` argument or a default), reject above a budget. More precise than depth.
- **Pagination limits on every list field** (`limit` capped, as `orders` does at 100).
- **Persisted queries** (an allowlist): clients send a hash of a query registered at build time, and the server refuses arbitrary documents. For first-party clients this removes the whole class of attack and gives back `GET` caching.
- **Timeouts and rate limits by cost**, not by request count (Day 101): one GraphQL request can be worth a thousand REST requests.

The validation rule I wrote counts `Field` ancestors; it does not follow fragment spreads into their definitions, so a determined client could hide depth in fragments. Production rules expand fragments (or compute depth on the executed operation). Know the limitation of what you write.

### Experiment 3: a loader shared across requests

```text
request 1, shared loader          round trips 1    -> onHand 2
(another request updates product 7: the database now says onHand = 999)
request 2, shared loader          round trips 0    -> onHand 2   (the cached value from request 1)
request 2, per-request loader     round trips 1    -> onHand 999
```

A loader's cache has no expiry and no invalidation; shared between requests it serves stale data forever, and if any loader applies the caller's permissions (or the rows differ by tenant or user) it **serves one user's data to another**. Create the loaders in the per-request context. DataLoader is a batching and de-duplication tool for one request, not a cache layer (Days 51–53 are).

### Errors, status codes and HTTP

Measured with the Express handler below:

```text
valid query                         200 {"data":{"product":{"name":"Product 3","onHand":14}}}
syntax error                        400 {"errors":[{"message":"Syntax Error: Expected Name, found <EOF>.",...}]}
unknown field                       400 {"errors":[{"message":"Cannot query field \"password\" on type \"Product\".",...}]}
a resolver throws (not admin)       200 {"errors":[{"message":"FORBIDDEN: admins only","path":["salesReport"]}],
                                         "data":{"salesReport":null,"product":{"name":"Product 3"}}}
too deep                            400 {"errors":[{"message":"Query is too deep: 7 > 6",...}]}
introspection, NODE_ENV=production  400 "GraphQL introspection has been disabled, but the requested query contained the field \"__schema\"."
GET with ?query=                    200 with a weak ETag (Express's default, Day 52), cacheable like any GET
```

- **Request errors** (no query, syntax, validation) mean nothing was executed: `400` is honest and lets gateways and monitoring see them. **Execution errors** come with partial data: `200`, and the client reads `errors`. The GraphQL over HTTP specification (a draft at the GraphQL Foundation, `> Verify:` its status) defines these rules precisely, including the `application/graphql-response+json` media type with which a server may use `4xx`/`5xx` more widely; with plain `application/json`, `200` for executed requests is the compatible choice.
- **Monitoring changes**: a dashboard of HTTP status codes shows everything green while half the fields fail. Count `errors` by `path` and by error code in your logs and metrics.
- **Error messages leak**: a resolver that throws a database error puts its message in the response. Map errors to safe codes in a `formatError`-style step (graphql-js lets you post-process `result.errors`), log the details server-side (Day 25's rule).
- **Authorization belongs in the domain or service layer**, called by resolvers, with the user in the per-request context; a resolver-level check like `salesReport` is fine for a field, but object-level rules (a customer sees only their orders) must be enforced wherever the object is loaded, including in batch functions (filter by owner in the SQL), or another path through the graph will reach it (BOLA, Day 62).
- **Introspection** lets anyone download the schema; turn it off in production for public endpoints (`NoSchemaIntrospectionCustomRule`) unless the API is meant to be public, and never treat it as security.

### Express 4 vs Express 5

In Express 5 the `async` handler's rejections reach the error handler; in Express 4 an exception thrown after an `await` in the GraphQL handler would hang the request (Day 24). `execute` itself does not throw for resolver errors (they go into `errors`); it throws for programming errors such as an invalid schema.

## Code (20 min)

Install: `npm i express graphql dataloader` and `npm i -D typescript @types/node @types/express`. Type-checks under `tsc --strict` (`module: nodenext`, `erasableSyntaxOnly`); run with `node file.ts` (Node 22.18+) or `npx tsx`.

### The schema, code first, with optional loaders

```ts
// schema.ts: a small Stockroom graph (orders -> items -> product, orders -> customer) on graphql-js, code first.
// The "database" counts round trips, allows POOL concurrent queries and takes DB_MS per round trip.
import {
  GraphQLSchema, GraphQLObjectType, GraphQLList, GraphQLNonNull, GraphQLInt, GraphQLString, GraphQLID,
} from 'graphql';
import DataLoader from 'dataloader';
import { setTimeout as sleep } from 'node:timers/promises';

// ---- data -------------------------------------------------------------------------------------------------------
interface Product { id: number; sku: string; name: string; priceMinor: number; onHand: number }
interface Customer { id: string; email: string }
interface OrderItem { orderId: string; productId: number; quantity: number }
interface Order { id: string; customerId: string; status: string; totalMinor: number }

const products: Product[] = Array.from({ length: 50 }, (_, i) => ({ id: i + 1, sku: `SKU-${String(i + 1).padStart(6, '0')}`, name: `Product ${i + 1}`, priceMinor: 1000 + i, onHand: (i * 7) % 40 }));
const customers: Customer[] = Array.from({ length: 10 }, (_, i) => ({ id: `c${i + 1}`, email: `user${i + 1}@example.test` }));
const orders: Order[] = Array.from({ length: 20 }, (_, i) => ({ id: `o${i + 1}`, customerId: `c${(i % 10) + 1}`, status: 'paid', totalMinor: 0 }));
const items: OrderItem[] = orders.flatMap((o, i) => [0, 1, 2].map((k) => ({ orderId: o.id, productId: ((i * 3 + k) % 50) + 1, quantity: k + 1 })));

const DB_MS = Number(process.env.DB_MS ?? 2);
const POOL = Number(process.env.POOL ?? 10);                    // like a connection pool: at most POOL queries at once
let busy = 0; const waiters: Array<() => void> = [];
export const db = {
  roundTrips: 0,
  async query<T>(rows: () => T): Promise<T> {
    this.roundTrips++;
    if (busy >= POOL) await new Promise<void>((r) => waiters.push(r)); else busy++;
    try { await sleep(DB_MS); return structuredClone(rows()); }       // a copy, like rows from a driver
    finally { const next = waiters.shift(); if (next) next(); else busy--; }
  },
  orders: (limit: number) => db.query(() => orders.slice(0, limit)),
  itemsByOrder: (orderId: string) => db.query(() => items.filter((x) => x.orderId === orderId)),
  itemsByOrders: (ids: readonly string[]) => db.query(() => ids.map((id) => items.filter((x) => x.orderId === id))),
  product: (id: number) => db.query(() => products.find((p) => p.id === id) ?? null),
  productsByIds: (ids: readonly number[]) => db.query(() => { const m = new Map(products.map((p) => [p.id, p])); return ids.map((id) => m.get(id) ?? null); }),
  customer: (id: string) => db.query(() => customers.find((c) => c.id === id) ?? null),
  customersByIds: (ids: readonly string[]) => db.query(() => { const m = new Map(customers.map((c) => [c.id, c])); return ids.map((id) => m.get(id) ?? null); }),
  setOnHand: (id: number, onHand: number) => { const p = products.find((x) => x.id === id); if (p) p.onHand = onHand; },   // an UPDATE by another request
  ordersByProduct: (productId: number) => db.query(() => [...new Set(items.filter((x) => x.productId === productId).map((x) => x.orderId))].map((id) => orders.find((o) => o.id === id)!)),
};

// ---- per-request context: loaders are created for EACH request ------------------------------------------------------
export interface Ctx { userId: string; loaders: ReturnType<typeof makeLoaders> | null }
export function makeLoaders() {
  return {
    itemsByOrder: new DataLoader<string, OrderItem[]>((ids) => db.itemsByOrders(ids)),
    product: new DataLoader<number, Product | null>((ids) => db.productsByIds(ids)),
    customer: new DataLoader<string, Customer | null>((ids) => db.customersByIds(ids)),
  };
}

// ---- types ------------------------------------------------------------------------------------------------------------
const ProductType: GraphQLObjectType = new GraphQLObjectType<Product, Ctx>({
  name: 'Product',
  fields: () => ({
    id: { type: new GraphQLNonNull(GraphQLID) },
    sku: { type: new GraphQLNonNull(GraphQLString) },
    name: { type: new GraphQLNonNull(GraphQLString) },
    priceMinor: { type: new GraphQLNonNull(GraphQLInt) },
    onHand: { type: new GraphQLNonNull(GraphQLInt) },
    orders: { type: new GraphQLList(OrderType), resolve: (p) => db.ordersByProduct(p.id) },   // makes cycles possible
  }),
});

const CustomerType = new GraphQLObjectType<Customer, Ctx>({
  name: 'Customer',
  fields: { id: { type: new GraphQLNonNull(GraphQLID) }, email: { type: new GraphQLNonNull(GraphQLString) } },
});

const OrderItemType = new GraphQLObjectType<OrderItem, Ctx>({
  name: 'OrderItem',
  fields: () => ({
    quantity: { type: new GraphQLNonNull(GraphQLInt) },
    product: { type: ProductType, resolve: (it, _a, ctx) => (ctx.loaders ? ctx.loaders.product.load(it.productId) : db.product(it.productId)) },
  }),
});

const OrderType: GraphQLObjectType = new GraphQLObjectType<Order, Ctx>({
  name: 'Order',
  fields: () => ({
    id: { type: new GraphQLNonNull(GraphQLID) },
    status: { type: new GraphQLNonNull(GraphQLString) },
    customer: { type: CustomerType, resolve: (o, _a, ctx) => (ctx.loaders ? ctx.loaders.customer.load(o.customerId) : db.customer(o.customerId)) },
    items: { type: new GraphQLList(OrderItemType), resolve: (o, _a, ctx) => (ctx.loaders ? ctx.loaders.itemsByOrder.load(o.id) : db.itemsByOrder(o.id)) },
  }),
});

export const schema = new GraphQLSchema({
  query: new GraphQLObjectType<unknown, Ctx>({
    name: 'Query',
    fields: {
      orders: {
        type: new GraphQLList(OrderType),
        args: { limit: { type: GraphQLInt, defaultValue: 20 } },
        resolve: (_r, args: { limit: number }) => db.orders(Math.min(args.limit, 100)),
      },
      salesReport: {                                                   // authorization inside a resolver: only this field fails
        type: GraphQLString,
        resolve: (_r, _a, ctx) => { if (ctx.userId !== 'admin') throw new Error('FORBIDDEN: admins only'); return 'report'; },
      },
      product: { type: ProductType, args: { id: { type: new GraphQLNonNull(GraphQLID) } }, resolve: (_r, a: { id: string }, ctx) => (ctx.loaders ? ctx.loaders.product.load(Number(a.id)) : db.product(Number(a.id))) },
    },
  }),
});
```

The batch functions return values **in the order of the keys** (`ids.map(...)`), with `null` for a missing key: that is DataLoader's contract, and getting it wrong attaches one row's data to another key.

### GraphQL over HTTP in Express

```ts
// server.ts: GraphQL over HTTP on Express with graphql-js only (no server library).
// - POST /graphql with JSON { query, variables?, operationName? }; GET /graphql?query=... for cacheable reads
// - request errors (no query, syntax, validation, too deep, introspection in production) -> 400, nothing executed
// - execution errors (a resolver threw) -> 200 with partial data and an errors array: that is GraphQL's model
// - one set of DataLoaders per request
import express from 'express';
import { parse, validate, execute, specifiedRules, NoSchemaIntrospectionCustomRule, GraphQLError, type DocumentNode, type ValidationRule, type ASTNode } from 'graphql';
import { schema, makeLoaders } from './schema.ts';

function depthLimit(max: number): ValidationRule {
  return (context) => ({
    Field: {
      enter(node, _key, _parent, _path, ancestors) {
        const depth = (ancestors as readonly (ASTNode | readonly ASTNode[])[]).filter((a) => !Array.isArray(a) && (a as ASTNode).kind === 'Field').length + 1;
        if (depth > max) context.reportError(new GraphQLError(`Query is too deep: ${depth} > ${max}`, { nodes: node }));
      },
    },
  });
}
const rules = [...specifiedRules, depthLimit(6), ...(process.env.NODE_ENV === 'production' ? [NoSchemaIntrospectionCustomRule] : [])];
const MAX_QUERY_BYTES = 10_000;

const app = express();
app.use(express.json({ limit: '50kb' }));

app.all('/graphql', async (req, res) => {
  const params = req.method === 'GET' ? req.query : req.method === 'POST' ? req.body : null;
  if (!params) { res.set('Allow', 'GET, POST').status(405).json({ errors: [{ message: 'Use GET or POST' }] }); return; }
  const query = typeof params.query === 'string' ? params.query : '';
  if (!query) { res.status(400).json({ errors: [{ message: 'Missing query' }] }); return; }
  if (Buffer.byteLength(query) > MAX_QUERY_BYTES) { res.status(400).json({ errors: [{ message: 'Query too large' }] }); return; }
  let document: DocumentNode;
  try { document = parse(query); } catch (e) { res.status(400).json({ errors: [e as GraphQLError] }); return; }
  const errors = validate(schema, document, rules);
  if (errors.length) { res.status(400).json({ errors }); return; }
  const isMutation = document.definitions.some((d) => d.kind === 'OperationDefinition' && d.operation !== 'query');
  if (req.method === 'GET' && isMutation) { res.set('Allow', 'POST').status(405).json({ errors: [{ message: 'Mutations must use POST' }] }); return; }
  const variables = typeof params.variables === 'string' ? JSON.parse(params.variables) : params.variables;
  const result = await execute({
    schema, document, variableValues: variables, operationName: params.operationName,
    contextValue: { userId: req.get('x-user') ?? 'anonymous', loaders: makeLoaders() },
  });
  res.status(200).json(result);
});

app.listen(Number(process.env.PORT ?? 3700), (err) => { if (err) throw err; console.log('ready'); });
```

`X-User` stands in for the authenticated user (Stockroom's `req.user` from Day 59); never trust such a header from the internet. A malformed `variables` string throws in `JSON.parse` and becomes a `500` through Express 5's error handling; validate it and answer `400` in your version.

```bash
node server.ts &
curl -s -X POST localhost:3700/graphql -H 'Content-Type: application/json' -d '{"query":"{ product(id: 3) { name onHand } }"}'
curl -s -w ' %{http_code}\n' -X POST localhost:3700/graphql -H 'Content-Type: application/json' -d '{"query":"{ salesReport product(id: 3) { name } }"}'   # 200, partial data
curl -s -w ' %{http_code}\n' -X POST localhost:3700/graphql -H 'Content-Type: application/json' -d '{"query":"query P($id: ID!) { product(id: $id) { sku } }","variables":{"id":"5"}}'
curl -s -i -G localhost:3700/graphql --data-urlencode 'query={ product(id: 3) { name } }' | grep -i -E '^(HTTP|etag)'
```

### The experiments

```ts
// exp.ts: N+1 with and without DataLoader, a nesting attack and a depth limit, and a loader shared across requests
import { graphql, parse, validate, specifiedRules, GraphQLError, type ValidationRule, type ASTNode } from 'graphql';
import DataLoader from 'dataloader';
import { schema, db, makeLoaders, type Ctx } from './schema.ts';

async function run(label: string, source: string, ctx: Ctx): Promise<unknown> {
  db.roundTrips = 0;
  const t0 = performance.now();
  const r = await graphql({ schema, source, contextValue: ctx });
  const ms = performance.now() - t0;
  const bytes = JSON.stringify(r).length;
  console.log(label.padEnd(44), `round trips ${String(db.roundTrips).padStart(4)}`, `time ${ms.toFixed(1).padStart(7)} ms`, `response ${bytes} B`, r.errors ? `errors ${JSON.stringify(r.errors.map((e) => e.message))}` : '');
  return r;
}

const ordersQuery = `{ orders(limit: 20) { id customer { email } items { quantity product { name onHand } } } }`;
console.log('--- E1: 20 orders, each with a customer and 3 items with their product');
await run('plain resolvers (N+1)', ordersQuery, { userId: 'u1', loaders: null });
await run('DataLoader per request', ordersQuery, { userId: 'u1', loaders: makeLoaders() });

console.log('--- E2: a nested query an attacker can write (the schema has a cycle product -> orders -> items -> product)');
const deep = `{ product(id: 1) { orders { items { product { orders { items { product { orders { items { product { name } } } } } } } } } } }`;
await run('depth 10, DataLoader', deep, { userId: 'u1', loaders: makeLoaders() });
await run('depth 10, plain resolvers', deep, { userId: 'u1', loaders: null });

function depthLimit(max: number): ValidationRule {
  return (context) => ({
    Field: {
      enter(node, _key, _parent, _path, ancestors) {
        const depth = (ancestors as readonly (ASTNode | readonly ASTNode[])[]).filter((a) => !Array.isArray(a) && (a as ASTNode).kind === 'Field').length + 1;
        if (depth > max) context.reportError(new GraphQLError(`Query is too deep: ${depth} > ${max}`, { nodes: node }));
      },
    },
  });
}
for (const [name, src] of [['orders query', ordersQuery], ['depth-10 query', deep]] as const) {
  const errors = validate(schema, parse(src), [...specifiedRules, depthLimit(5)]);
  console.log(`depth limit 5, ${name}:`.padEnd(44), errors.length ? errors.map((e) => e.message).join('; ') : 'accepted');
}

console.log('--- E3: a DataLoader shared across requests (a module-level cache)');
const shared = makeLoaders();
const q = `{ product(id: 7) { name onHand } }`;
await run('request 1, shared loader', q, { userId: 'u1', loaders: shared });
db.setOnHand(7, 999);                                      // another request changed the stock
const fresh = (await db.productsByIds([7]))[0];
console.log('the database now says onHand =', fresh?.onHand);
await run('request 2, shared loader', q, { userId: 'u2', loaders: shared });
await run('request 2, per-request loader', q, { userId: 'u2', loaders: makeLoaders() });

console.log('--- E4: batching is per tick: one load() per await in a loop gives no batching');
{
  db.roundTrips = 0;
  const loader = new DataLoader<number, unknown>((ids) => db.productsByIds(ids));
  for (const id of [1, 2, 3, 4, 5]) await loader.load(id);
  const sequential = db.roundTrips;
  db.roundTrips = 0;
  const loader2 = new DataLoader<number, unknown>((ids) => db.productsByIds(ids));
  await Promise.all([1, 2, 3, 4, 5].map((id) => loader2.load(id)));
  console.log(`await in a loop: ${sequential} round trips; Promise.all: ${db.roundTrips} round trip(s)`);
}
```

```text
--- E1: 20 orders, each with a customer and 3 items with their product
plain resolvers (N+1)                        round trips  101 time   155.5 ms response 4818 B
DataLoader per request                       round trips    4 time    47.5 ms response 4818 B
--- E2: a nested query an attacker can write (the schema has a cycle product -> orders -> items -> product)
depth 10, DataLoader                         round trips   44 time   171.2 ms response 6881 B
depth 10, plain resolvers                    round trips  294 time   519.4 ms response 6881 B
depth limit 5, orders query:                 accepted
depth limit 5, depth-10 query:               Query is too deep: 6 > 5; Query is too deep: 7 > 5; ...
--- E3: a DataLoader shared across requests (a module-level cache)
request 1, shared loader                     round trips    1 time    13.0 ms response 52 B
the database now says onHand = 999
request 2, shared loader                     round trips    0 time     0.7 ms response 52 B
request 2, per-request loader                round trips    1 time    15.3 ms response 54 B
--- E4: batching is per tick: one load() per await in a loop gives no batching
await in a loop: 5 round trips; Promise.all: 1 round trip(s)
```

(The 52-byte responses carry `"onHand":2`, the 54-byte one `"onHand":999`.)

## Build (20 min)

**Goal:** a GraphQL experiment in `experiments/graphql/` that serves a read-only graph over Stockroom's real services, with DataLoader, limits and a measured comparison against the REST endpoints.

**Steps**

1. **`experiments/graphql/schema.ts`**: types `Product`, `Order`, `OrderItem`, `Customer` (only `id` and `email`), `StockMovement`; queries `products(limit, cursor)`, `product(id)`, `orders(limit, cursor)`, `order(id)`. List fields take `limit` (max 100). No mutations: writes stay on REST.
2. **Resolvers call Stockroom's services** (Day 32), never Prisma directly, and pass the user from the context so ownership rules apply (a customer's `orders` are their own; `Order.customer` is visible to the owner and managers only).
3. **Batch functions** in the repository layer: `productsByIds(ids)`, `itemsByOrderIds(ids)`, `customersByIds(ids, viewer)`, each **one** SQL query (`WHERE id = ANY($1)` or Prisma `findMany({ where: { id: { in: ids } } })`) returning values in key order. Loaders are created in the per-request context.
4. **Mount it** at `/v1/graphql` behind `requireAuth`, with the depth limit (6), a query-size limit (10 KB), introspection disabled when `NODE_ENV=production`, and errors mapped to codes (`FORBIDDEN`, `NOT_FOUND`, `INTERNAL`) without internal messages.
5. **Count queries.** Use Prisma's query event (`$on('query')`, Day 44) or the `pg` pool's query counter to log the number of SQL statements per GraphQL request; add it to the response's `extensions` in development only.
6. **Compare** in `docs/perf/graphql.md`: the orders page as one GraphQL query vs the REST calls the same page needs (`GET /v1/orders` + `GET /v1/orders/:id` per order, or your `include` parameter if you built one): SQL statements, round trips from the client, bytes, p50 and p99 under `autocannon` (Day 92) with 20 connections.

**Acceptance criteria**

```bash
curl -s -X POST localhost:3000/v1/graphql -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"query":"{ orders(limit: 20) { id items { quantity product { name } } } }"}' | jq '.data.orders | length'        # up to 20, the caller's own orders only
curl -s -X POST localhost:3000/v1/graphql -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"query":"{ orders(limit: 20) { id items { product { name } } } }"}' | jq '.extensions.sqlStatements'              # a small constant (about 3-4), not 1 + 20 + 60
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/graphql -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"query":"{ products { orders { items { product { orders { items { product { name } } } } } } } }"}'               # 400 (too deep)
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/graphql -H 'Content-Type: application/json' -d '{"query":"{ products { name } }"}'   # 401
test -f docs/perf/graphql.md && grep -c -i "sql" docs/perf/graphql.md                                                  # at least 1
```

<details>
<summary>Solution notes</summary>

- **Ownership inside batch functions**: `itemsByOrderIds` is only reached through `orders`, which already filters by owner; but `order(id)` must check ownership too (return `null` or a `FORBIDDEN` error for another customer's order, consistently with REST's 404, Day 62). Put the check in the service method both REST and GraphQL call, not in each resolver.
- **Cursor pagination** (Day 30) maps naturally to GraphQL connections (`edges`, `pageInfo`), but plain `items` + `nextCursor` is fine for the experiment.
- **Counting SQL statements**: with Prisma, `new PrismaClient({ log: [{ emit: 'event', level: 'query' }] })` and `prisma.$on('query', ...)` increments a counter stored in the request's `AsyncLocalStorage` context (Day 79), so concurrent requests do not mix their counts.
- **Expected comparison**: one GraphQL request with loaders needs about 3–4 SQL statements for the orders page; the REST page needs one call for the list plus one per order (N+1 moved to the client and the network) unless you built an `include` parameter, in which case the server-side statement count is similar and the difference is bytes and round trips from the client. Write down which one your clients actually need; that is the decision, not a benchmark.
- **Why no mutations**: writes already have validation, idempotency keys, transactions and status codes in REST; duplicating them in GraphQL is where most of the cost of a GraphQL API lies. An experiment is allowed to say "reads only".

</details>

## Pitfalls

- **Resolvers that query per parent**: N+1 by default (101 round trips for one page in the test).
- **A DataLoader shared across requests**: stale data with no invalidation, and data leaking between users.
- **A batch function that returns rows in database order** instead of key order, or fewer values than keys: values attached to the wrong keys.
- **`await loader.load()` in a loop**: no batching.
- **No depth, cost or size limits on a public graph**: one request can tie up the database.
- **Authorization only at the endpoint** (or only in some resolvers): another path through the graph reaches the same object.
- **Monitoring only HTTP status codes**: execution errors return `200`.
- **Leaking internal error messages** in `errors`.
- **Assuming `POST /graphql` is cached by CDNs**: it is not; use `GET` with persisted queries for cacheable reads.
- **Treating introspection off as security**: it hides the schema from casual readers, nothing more.
- **Adopting GraphQL for one client and a small model**: most of its benefits need several clients with different needs.

## Interview corner

**1. [J] What is the difference between REST and GraphQL?**
REST exposes resources at URLs with fixed response shapes and uses HTTP methods, status codes and caching. GraphQL exposes one endpoint and a typed schema; the client sends a query selecting exactly the fields it needs, possibly across related objects, and gets `{ data, errors }`. GraphQL removes over- and under-fetching for clients; REST keeps HTTP caching, simple status codes and bounded cost per endpoint.
*Follow-up: does GraphQL replace the database or ORM?* No; resolvers call your services, which call the database. It is an API layer.

**2. [J] What is the N+1 problem in GraphQL?**
Each resolver runs for each parent object, so a list of N parents with a related field issues 1 query for the list plus N queries for the field (and more for each nested level). In my test one page of 20 orders with customers, items and products took 101 database round trips with plain resolvers and 4 with DataLoader.
*Follow-up: how does DataLoader fix it?* It collects the keys requested in the same tick and calls one batch function with all of them, and de-duplicates repeated keys within the request.

**3. [M] Why must DataLoader instances be created per request?**
Their cache has no expiry or invalidation and is keyed only by the key: shared across requests it serves stale values (in my test the second request saw the old stock level after an update) and, where results depend on the caller (permissions, tenant), it serves one user's data to another. Per request, the cache is only a de-duplication within one query execution.
*Follow-up: and if I want caching across requests?* Use a real cache layer (Redis, an in-process memo with a version, Days 51–53) under the loaders.

**4. [M] How do you protect a GraphQL API from expensive queries?**
Validation rules that reject documents before execution: depth limits and cost analysis (fields weighted, list fields multiplied by their limit), a maximum query size, caps on every list argument, timeouts, and rate limiting by computed cost rather than by request. For first-party clients, persisted queries (an allowlist of known operations) remove arbitrary queries altogether. In my test a 10-level query through a cycle in the schema took 294 round trips without loaders and was rejected by a depth limit of 5 before any resolver ran.
*Follow-up: what does a naive depth rule miss?* Fragments: depth must be computed with fragment spreads expanded.

**5. [M] What HTTP status code does a GraphQL server return when something fails?**
For request errors (no query, syntax error, validation error) nothing executes and a `400` is appropriate. When execution starts, the response is `200` with `data` (possibly partial, failed fields set to `null`) and an `errors` array with paths. That means monitoring must count GraphQL errors, not just HTTP status codes. The GraphQL over HTTP specification draft also defines a `application/graphql-response+json` media type that allows wider use of `4xx`/`5xx`.
*Follow-up: why not 500 when a resolver fails?* Because other fields succeeded; the client can render what it got.

**6. [S] Should a team with one web client and a REST API move to GraphQL?**
Usually not for that reason alone. GraphQL pays off with several clients that need different shapes of a connected model (web, mobile, partners), or as a gateway composing several services. The costs are real: N+1 handling, per-field authorization, query cost control, the loss of URL-based HTTP caching, new monitoring (errors inside `200`s), and the schema's governance. If the pain is over-fetching or chatty pages, `fields`/`include` parameters, composite endpoints for the screens that need them (a BFF, Day 111) or better pagination often solve it with less.
*Follow-up: and if they still want it?* Start read-only, over the existing services, with loaders, limits and persisted queries, and measure statements per request.

**7. [S] Design authorization for a GraphQL API over orders, customers and products.**
Authenticate once per request and put the user in the context. Enforce object-level rules (a customer sees only their orders, BOLA) in the service or repository layer that every resolver and batch function uses, so no path through the graph bypasses them; field-level rules (prices visible to managers only, `Customer.email` to the owner and staff) in resolvers or schema directives backed by the same policy functions as REST. Batch functions filter by the viewer in SQL, and loaders are per request so their caches cannot cross users. Return `null` plus a `FORBIDDEN` error for forbidden fields, not a whole-request failure, and log denied paths.
*Follow-up: how do you test it?* A table of (role, query path, expected visibility) run against the endpoint, including indirect paths such as `product { orders { customer { email } } }`.

## In a real codebase

This repository answers the same "one screen, many related figures" problem without GraphQL: §12 of CLAUDE.md states "**One endpoint per screen.** The **server computes every figure**; the client only formats", with DTO names fixed by a shared contract (`KpiMetric`, `RankedItem`, `PagedResult<T>`, ...). That is the BFF-style choice (Day 111): the server decides the shape per screen and keeps HTTP semantics, instead of letting clients compose shapes from a graph. It also shows the batching idea under another name: the fund history tables are read only through a store that "loads all funds once per version" and cuts each caller's view at its own `from` (CLAUDE.md §6), which is a data-version cache plus a batch load, the cross-request big brother of DataLoader, and exactly what a per-request loader must not be. I read CLAUDE.md for this and did not run the service.

## Further reading

- GraphQL specification (execution, errors, validation): https://spec.graphql.org/
- GraphQL over HTTP specification (status codes, media types): https://graphql.github.io/graphql-over-http/
- DataLoader README (batching, caching, the batch function contract): https://github.com/graphql/dataloader

Next: [Day 110: gRPC and Protobuf](day-110-grpc.md)
