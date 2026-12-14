# Day 102: Caching at every layer, CDNs and invalidation

**Day 102 · Phase 5: Performance and scale · Week 15 · Level: Senior**

## Goal

By the end of today you can:

- draw the **layers of cache** between a client and the database, say what each one keys on, how long it keeps data and who invalidates it, and add up the **worst-case staleness** of a stack of them;
- set `Cache-Control` for a **shared cache** (CDN or reverse proxy): `s-maxage`, `stale-while-revalidate`, `stale-if-error`, `Vary`, `private`, and explain what request collapsing and "serve stale" do to the origin's load and to the tail latency;
- design an **invalidation plan** (TTL, versioned URLs, validators, purge by tag) and name the data leaks that a wrong cache key causes.

## Recall (10 min)

1. (Day 101) Which rate-limit algorithm lets a quiet client burst, and what makes it atomic in Redis?
2. (Day 52) What does a `304 Not Modified` save, and what does it not save?
3. (Day 66) Why must a response that depends on the request's `Origin` header carry `Vary: Origin`?

<details>
<summary>Answers</summary>

1. The token bucket (and GCRA, the same model in one number): up to `capacity` at once after a quiet period, then the refill rate. A Lua script makes the read, the decision and the write one uninterrupted step, so simultaneous requests cannot all see the same allowance.
2. It saves the **body** (the transfer and the client's parsing), and, if the server can answer from a version number, the work of building it. It does not save the round trip, the request headers or the connection: the client still asks.
3. A cache stores one response per URL unless told otherwise. Without `Vary: Origin`, the response generated for origin A (with `Access-Control-Allow-Origin: A`) would be served to origin B, which the browser then rejects, or worse, a response for a disallowed origin would be reused for an allowed one. `Vary` adds the named request headers to the cache key.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows**, Express 5.3.0. There is no nginx and no CDN on this machine, so the shared cache in the experiments is a small proxy I wrote (`cache-proxy.ts`, below) that implements the HTTP caching rules it demonstrates: `s-maxage`, `stale-while-revalidate`, `stale-if-error`, `Vary`, `private` / `no-store`, the `Authorization` rule, request collapsing and purge by tag. It shows what the *headers mean*; it is not nginx or a CDN, and their defaults and directive names are from documentation, marked `> Verify:`. The origin's work is a 100 ms `sleep`, so the origin-hit counts are the meaningful numbers, and the latencies are indicative.

### Layers

A response can come from many places. Each layer has its own key, lifetime and owner:

```text
client ─► browser/app cache ─► CDN / edge ─► reverse proxy ─► API (in-process memo) ─► Redis ─► database (buffer cache)
          private, per user    shared        shared           per instance (Day 53)   shared    pages in RAM
          Cache-Control        Cache-Control Cache-Control    your code               your code the database
```

| Layer | Key | Lifetime set by | Invalidated by | Danger |
| ----- | --- | --------------- | -------------- | ------ |
| Browser / app | URL + `Vary` headers | `max-age`, validators (Day 52) | expiry, a new URL | cannot be purged; a long `max-age` is forever |
| CDN / proxy | URL + `Vary` headers (the **cache key**) | `s-maxage` / `max-age`, `stale-*` | expiry, purge API | a wrong key serves one user's response to another |
| API in-process | your key (Day 53) | TTL, a data version | restart, version change | stale per instance (Day 99) |
| Redis | your key (Day 51) | TTL | delete, version bump | stampede, penetration (Day 51) |
| Database | pages | LRU | writes | cold after restart |

The top layers are the cheapest to hit and the hardest to invalidate; the bottom layers are the reverse. **Staleness adds up.** A response that went through a CDN with `s-maxage=60` from an API whose in-process cache keeps data for 60 seconds can be up to **120 seconds old**, plus whatever the browser keeps with `max-age`. Write the sum down; it is the number you promise when somebody asks "how fresh is this?".

### A shared cache and the headers it obeys

Day 52 covered the browser side: `max-age`, `ETag` and `304`. A **shared** cache serves *many users from one stored copy*, so it has extra rules and extra directives:

- **`private`** forbids a shared cache from storing the response (only the user's own browser may). **`no-store`** forbids everyone. **`public`** allows a shared cache to store a response that would otherwise be restricted (for example one to a request with `Authorization`).
- **`s-maxage=N`** is the freshness lifetime **for shared caches only** and overrides `max-age` there, so the browser and the CDN can have different lifetimes: `Cache-Control: public, max-age=0, s-maxage=60` means "browsers revalidate every time, the CDN may keep it for a minute".
- **`stale-while-revalidate=N`** (RFC 5861) lets a cache answer with a copy that is up to `N` seconds past its freshness **immediately** and refresh it in the background.
- **`stale-if-error=N`** lets it answer with a stale copy when the origin fails.
- **`Vary: X`** adds request header `X` to the cache key. `Vary: Accept-Encoding` (Day 97), `Vary: Origin` (Day 66), `Vary: Accept-Language`.
- **A request with `Authorization`** must not be stored by a shared cache unless the response says `public`, `s-maxage` or `must-revalidate` (RFC 9111). My proxy implements this check; real caches differ in how strictly they apply it, so never rely on it: mark per-user responses `private` yourself.
- **`Set-Cookie`** in a response often makes CDNs skip caching it, or (worse, if configured to cache anyway) hands one user's session cookie to the next. `> Verify:` your CDN's behaviour.

#### Experiment 1: what `s-maxage` and stale-while-revalidate do to the origin

20 closed-loop clients for 6 seconds against `/products`, whose origin takes 100 ms to generate it. The first row sends no caching headers:

```text
policy                                    requests  origin hits   p50    p99    max
no caching headers                           1,039       1,039    111    270    283 ms
s-maxage=2                                   3,997           3     28    123    152 ms
s-maxage=2 + stale-while-revalidate=10       4,198           3     28     39    146 ms
```

`s-maxage=2` took the origin from **1,039 calls to 3** (one per two-second expiry) and nearly quadrupled the requests served. Look at the tail: with plain `s-maxage` the p99 is 123 ms because at every expiry the requests that arrive while the cache refills **wait for the origin** (the proxy's tally shows 60 `MISS` responses, 20 of them at each of three refills: collapsed waiters count as misses). With `stale-while-revalidate=10` the same expiry is answered from the stale copy (168 `STALE` responses) while one background fetch refreshes it, so the **p99 fell from 123 ms to 39 ms** with the same three origin hits. The max (about 146 ms) is the very first request of all, which has nothing to serve. SWR trades a short, bounded staleness for removing the refill from the user's latency.

#### Experiment 2: request collapsing at the moment of expiry

50 clients, `s-maxage=1` (an expiry every second) for 6 seconds, with the proxy's collapsing off and on:

```text
collapsing    requests  origin hits   p99
off              4,042          293   214 ms
on               3,972            6   163 ms
```

Without collapsing, **every request that arrives during the refill goes to the origin**: 293 origin calls for 6 expiries, about 50 per expiry. That is the **cache stampede** of Day 51, now at the proxy. With collapsing (nginx: `proxy_cache_lock on`, `> Verify:`; Varnish and CDNs call it request coalescing) one request fetches and the others wait for it: 6 origin hits. For an origin that costs a 5-second database query, the difference is 50 queries versus 1.

**A first version of my proxy had a real bug that is worth knowing.** It collapsed requests for *any* response, including ones it could not store. The "no caching headers" run showed 960 requests but only 48 origin hits: concurrent clients were sharing one response that was never meant to be shared, and for a per-user endpoint that is a **data leak between users**. The fix is what Varnish calls *hit-for-pass* (`> Verify:`): when a response is not storable, remember that the key is uncacheable, and make waiting requests fetch their own copy. The final run (above) shows 1,039 requests and 1,039 origin hits for the uncacheable route, and a test of Alice and Bob asking `/me` at the same moment returned each their own data.

#### Experiment 3: the cache key, and the leak

A per-user endpoint `/me` that returns `{ user, secret }` based on a header `X-User`. Alice asks first, then Bob:

```text
mode=bug      (public, s-maxage=60, no Vary)   alice -> MISS balance-of-alice | bob -> HIT balance-of-alice   ← Bob sees Alice's data
mode=vary     (public, s-maxage=60, Vary: X-User)  alice -> MISS alice       | bob -> MISS balance-of-bob
mode=private  (private)                        alice -> MISS alice            | bob -> MISS balance-of-bob
```

With `public` and no `Vary`, **Bob received Alice's response from the cache.** `Vary: X-User` fixes it by putting the header into the key, but it fragments the cache (one entry per user, which is rarely worth it). `private` is the right answer for per-user data: it keeps the response out of every shared cache. The general rule: *everything the response depends on must be in the cache key, or the response must not be shared.* The same mistake with a header the app reflects (a `Host` or `X-Forwarded-Host` that ends up in a generated link) is **cache poisoning**: an attacker's request stores a response with the attacker's value, and everyone after gets it. Keep the key narrow and **normalise** it (drop tracking query parameters, sort the rest, ignore cookies that do not affect the body) so that equal requests share one entry.

#### Experiment 4: the origin goes down

`s-maxage=1, stale-if-error=4`; one request every 500 ms; the origin starts failing at t = 0:

```text
0.0s:200/HIT  0.5s:200/HIT  1.0s:200/STALE-IF-ERROR  ...  4.6s:200/STALE-IF-ERROR  5.1s:503/MISS  5.6s:503/MISS
```

For `s-maxage + stale-if-error` seconds (1 + 4 = 5) users kept getting `200` from the stale copy while the origin was returning `503`; after that the errors came through. This is the cheapest resilience feature you have: **a cache that serves stale on errors turns an origin outage into degraded freshness**, for the data that can tolerate it (a product list, not a balance).

### Invalidation

"There are only two hard things in computer science: cache invalidation and naming things." The options, from cheapest to most work:

1. **Wait for the TTL.** The staleness is bounded by the lifetime, which is the number to put in the contract. Measured: the origin changed at t = 0 and a client polling every 100 ms with `s-maxage=3` saw the old version until **3.1 s**, then the new one (the first request after expiry waited for the refill).
2. **Stale-while-revalidate adds one more stale answer.** With `s-maxage=3, stale-while-revalidate=10` the sequence was `v2 HIT` until 3.1 s, **`v2 STALE`** (the request that triggered the refresh is still served the old data), and then `v3 HIT` 100 ms later. Fast, and one extra stale response per expiry. Budget for it.
3. **Version the URL** for immutable content: `app.3f9a1c.js`, `/v1/catalog?rev=1042`. The URL changes when the content does, so the old copy is simply never asked for again, and you can set `max-age=31536000, immutable` (Day 52). This is invalidation by *naming*, and it is the strongest tool for assets and for API responses that carry a version you control.
4. **Validators** (`ETag`, `Last-Modified`): the cache or browser revalidates and the origin answers `304` cheaply when nothing changed. Freshness stays "always check" but the cost per check is small.
5. **Purge on write**, by URL, by prefix or, best, by **tag** (also called surrogate key or cache tag): the origin labels each response with the entities it was built from (`Surrogate-Key: products product-17`), and a write calls the cache's purge API with the tag. In my proxy: cached `v4` with `s-maxage=60`; after the change it was still served as `HIT v4`; after `purge tag=products` (1 entry) the next request was `MISS v5`. Purge is **fast but not transactional**: it can fail, can be delayed across a CDN's points of presence, and a request that was already in flight can refill the cache with the old data *after* the purge (the same race as in Day 51). Always keep a short TTL as the backstop, and purge *after* the database commit, never before.
6. **Don't invalidate; shorten.** For data that changes constantly (a stock level on a product page), a 2 to 5 second `s-maxage` with SWR gives most of the benefit with no purge machinery.

The order of operations on a write: commit to the database, then invalidate the inner layers (Redis, in-process), then purge the outer ones. The reverse order lets a request refill an outer cache from an inner cache that is still stale.

### What to cache publicly, and what never

| Response | Policy | Why |
| -------- | ------ | --- |
| Static assets with hashed names | `public, max-age=31536000, immutable` | the URL changes with the content |
| Public catalogue / list endpoints | `public, max-age=0, s-maxage=30, stale-while-revalidate=60, stale-if-error=300` + `Surrogate-Key` | same for everyone; origin shielded; tolerant of staleness |
| Per-user reads (`/me`, orders) | `private, max-age=0` + `ETag` | only the owner's browser may keep it; revalidation is cheap |
| Anything with a secret, tokens, exports | `no-store` | must never be stored anywhere |
| Responses to writes | not cached (POST, PUT, DELETE) | |
| Errors | `no-store` or a very short `s-maxage` | a cached 500 outlives the incident |

**Where nginx fits.** `proxy_cache_path`, `proxy_cache_key`, `proxy_cache_valid`, `proxy_cache_lock` (collapsing), `proxy_cache_use_stale ... updating` with `proxy_cache_background_update on` (stale-while-revalidate) and `error timeout http_502 ...` (stale-if-error), and `add_header X-Cache $upstream_cache_status` to see `HIT`/`MISS`/`STALE`/`UPDATING`. `> Verify:` all of these, including whether your nginx version honours `s-maxage` (the `X-Accel-Expires` response header or `proxy_cache_valid` are the documented ways to set nginx's own lifetime), and note that **purging is a commercial (Plus) feature** in nginx; open-source setups use short TTLs, versioned URLs, or `proxy_cache_bypass` with a secret header.

## Code (20 min)

Everything type-checks under `tsc --strict` and `erasableSyntaxOnly` and runs with Node's type stripping. Install: `npm i express` and `npm i -D typescript @types/node @types/express`. `lib.mjs` is the small process helper from Days 99 and 100.

### The origin

```ts
// origin.ts: the API behind the cache. Cache-Control is chosen per request with query parameters so that one run can compare policies.
import express from 'express';

const app = express();
app.set('etag', false);
let version = 1;
let hits = 0;
let failing = false;
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

app.use((req, _res, next) => { if (!req.path.startsWith('/control')) hits++; next(); });

// a public, shared list. ?smax=, ?swr=, ?sie= set the freshness; ?ms= is the cost of generating it
app.get('/products', async (req, res) => {
  if (failing) { res.status(503).json({ error: 'origin down' }); return; }
  await sleep(Number(req.query.ms ?? 100));
  const smax = Number(req.query.smax ?? 0), swr = Number(req.query.swr ?? 0), sie = Number(req.query.sie ?? 0);
  const cc = ['public', 'max-age=0', `s-maxage=${smax}`];
  if (swr) cc.push(`stale-while-revalidate=${swr}`);
  if (sie) cc.push(`stale-if-error=${sie}`);
  res.set('Cache-Control', smax ? cc.join(', ') : 'no-store').set('Surrogate-Key', 'products');
  res.json({ version, generatedAt: Date.now() });
});

// per-user data. ?mode=bug (public, no Vary), vary (Vary: X-User), private
app.get('/me', (req, res) => {
  const mode = String(req.query.mode ?? 'private');
  if (mode === 'bug') res.set('Cache-Control', 'public, s-maxage=60');
  else if (mode === 'vary') res.set('Cache-Control', 'public, s-maxage=60').set('Vary', 'X-User');
  else res.set('Cache-Control', 'private, max-age=0');
  res.json({ user: req.header('x-user') ?? 'anonymous', secret: `balance-of-${req.header('x-user') ?? 'anonymous'}` });
});

app.get('/control/bump', (_req, res) => { version++; res.json({ version }); });
app.get('/control/fail', (req, res) => { failing = req.query.on === '1'; res.json({ failing }); });
app.get('/control/stats', (req, res) => { const h = hits; if (req.query.reset) hits = 0; res.json({ hits: h, version }); });

app.listen(4001, () => console.log('origin on 4001'));
```

### The shared cache

```ts
// cache-proxy.ts: a small SHARED cache (the role of a CDN or nginx proxy_cache) that follows the HTTP caching rules.
// Teaching code: GET only, bodies in memory, no size limit, no Range, no conditional revalidation.
import http from 'node:http';

interface Entry {
  status: number;
  headers: Record<string, string>;
  body: Buffer;
  storedAt: number;
  freshMs: number;
  swrMs: number;
  sieMs: number;
  tags: string[];
}
interface Upstream { status: number; headers: http.IncomingHttpHeaders; body: Buffer }

const ORIGIN_PORT = Number(process.env.ORIGIN_PORT ?? 4001);
const PORT = Number(process.env.PORT ?? 4000);
const config = { collapse: true };                       // request collapsing: one origin fetch per key at a time
const entries = new Map<string, Entry>();
const varyByPath = new Map<string, string[]>();          // which request headers the origin said the response varies on
const inflight = new Map<string, Promise<Upstream>>();
const passUntil = new Map<string, number>();          // "hit-for-pass": keys whose last response was not storable are never collapsed
const stats = { hit: 0, miss: 0, stale: 0, staleIfError: 0, bypass: 0, originFetches: 0 };

function directive(cc: string, name: string): number | null {
  const m = new RegExp(`(?:^|[,\\s])${name}=(\\d+)`, 'i').exec(cc);
  return m ? Number(m[1]) : null;
}

function keyOf(req: http.IncomingMessage): string {
  const url = req.url ?? '/';
  const vary = varyByPath.get(url) ?? [];
  return url + '|' + vary.map((h) => `${h}=${req.headers[h] ?? ''}`).join('&');
}

function fetchOrigin(req: http.IncomingMessage): Promise<Upstream> {
  stats.originFetches++;
  return new Promise((resolve, reject) => {
    const up = http.request({ host: '127.0.0.1', port: ORIGIN_PORT, path: req.url, method: 'GET', headers: { ...req.headers, connection: 'close' } }, (r) => {
      const chunks: Buffer[] = [];
      r.on('data', (c: Buffer) => chunks.push(c));
      r.on('end', () => resolve({ status: r.statusCode ?? 502, headers: r.headers, body: Buffer.concat(chunks) }));
    });
    up.on('error', reject);
    up.end();
  });
}

// the rules of a shared cache: no-store and private are never stored; a request with Authorization is stored only if the response allows it
function storable(req: http.IncomingMessage, up: Upstream): Entry | null {
  const cc = String(up.headers['cache-control'] ?? '');
  if (up.status !== 200 || /no-store|private/i.test(cc)) return null;
  const smax = directive(cc, 's-maxage'), max = directive(cc, 'max-age');
  const hasAuth = Boolean(req.headers.authorization);
  if (hasAuth && !/public|s-maxage|must-revalidate/i.test(cc)) return null;
  const fresh = smax ?? max ?? 0;                       // a shared cache prefers s-maxage over max-age
  if (fresh <= 0) return null;
  const headers: Record<string, string> = {};
  for (const [k, v] of Object.entries(up.headers)) if (typeof v === 'string' && k !== 'connection' && k !== 'transfer-encoding') headers[k] = v;
  return {
    status: up.status, headers, body: up.body, storedAt: Date.now(), freshMs: fresh * 1000,
    swrMs: (directive(cc, 'stale-while-revalidate') ?? 0) * 1000, sieMs: (directive(cc, 'stale-if-error') ?? 0) * 1000,
    tags: String(up.headers['surrogate-key'] ?? '').split(/\s+/).filter(Boolean),
  };
}

async function load(req: http.IncomingMessage, key: string): Promise<Upstream> {
  const run = async () => {
    const up = await fetchOrigin(req);
    const vary = String(up.headers.vary ?? '').split(',').map((s) => s.trim().toLowerCase()).filter((s) => s && s !== '*');
    if (vary.length) varyByPath.set(req.url ?? '/', vary);
    const entry = storable(req, up);
    if (entry) { entries.set(keyOf(req), entry); passUntil.delete(key); }   // the key is recomputed: Vary may have just been learned
    else passUntil.set(key, Date.now() + 10_000);
    return up;
  };
  if (!config.collapse || (passUntil.get(key) ?? 0) > Date.now()) return run();
  const running = inflight.get(key);
  if (running) {
    const shared = await running;
    // the leader's answer may be private or per-user: only share it if it was stored; otherwise fetch our own
    return (passUntil.get(key) ?? 0) > Date.now() ? run() : shared;
  }
  const p = run().finally(() => inflight.delete(key));
  inflight.set(key, p);
  return p;
}

function send(res: http.ServerResponse, status: number, headers: Record<string, string | string[] | undefined>, body: Buffer, tag: string, age: number): void {
  const out: Record<string, string | string[]> = {};
  for (const [k, v] of Object.entries(headers)) if (v !== undefined && k !== 'content-length' && k !== 'connection') out[k] = v;
  res.writeHead(status, { ...out, 'x-cache': tag, age: String(Math.floor(age / 1000)), 'content-length': String(body.length) });
  res.end(body);
}

http.createServer(async (req, res) => {
  const url = new URL(req.url ?? '/', 'http://x');
  if (url.pathname === '/__stats') { res.end(JSON.stringify({ ...stats, entries: entries.size })); return; }
  if (url.pathname === '/__config') { config.collapse = url.searchParams.get('collapse') !== '0'; res.end(JSON.stringify(config)); return; }
  if (url.pathname === '/__reset') { entries.clear(); varyByPath.clear(); passUntil.clear(); for (const k of Object.keys(stats) as Array<keyof typeof stats>) stats[k] = 0; res.end('ok'); return; }
  if (url.pathname === '/__purge') {                      // purge by surrogate key (tag) or by URL prefix
    const tag = url.searchParams.get('tag'), prefix = url.searchParams.get('prefix');
    let n = 0;
    for (const [k, e] of entries) if ((tag && e.tags.includes(tag)) || (prefix && k.startsWith(prefix))) { entries.delete(k); n++; }
    res.end(JSON.stringify({ purged: n })); return;
  }
  if (req.method !== 'GET') { stats.bypass++; res.writeHead(405); res.end(); return; }

  const key = keyOf(req);
  const e = entries.get(key);
  const now = Date.now();
  try {
    if (e && now - e.storedAt < e.freshMs) { stats.hit++; send(res, e.status, e.headers, e.body, 'HIT', now - e.storedAt); return; }
    if (e && now - e.storedAt < e.freshMs + e.swrMs) {    // stale-while-revalidate: answer now, refresh in the background
      stats.stale++;
      send(res, e.status, e.headers, e.body, 'STALE', now - e.storedAt);
      load(req, key).catch(() => {});
      return;
    }
    stats.miss++;
    try {
      const up = await load(req, key);
      if (up.status >= 500 && e && now - e.storedAt < e.freshMs + e.sieMs) throw new Error('origin error');
      send(res, up.status, up.headers, up.body, 'MISS', 0);
    } catch {
      if (e && now - e.storedAt < e.freshMs + e.sieMs) { stats.staleIfError++; send(res, e.status, e.headers, e.body, 'STALE-IF-ERROR', now - e.storedAt); return; }
      res.writeHead(502); res.end('bad gateway');
    }
  } catch { res.writeHead(500); res.end(); }
}).listen(PORT, () => console.log(`cache on ${PORT} -> origin ${ORIGIN_PORT}`));
```

Teaching code: GET only, bodies in memory, no size limit, no `Range`, no conditional revalidation of stale entries. `PORT` and `ORIGIN_PORT` configure it (defaults 4000 and 4001).

### The experiments

```js
import { spawn } from 'node:child_process';
export const children = [];
export function start(file, env = {}) {
  const c = spawn(process.execPath, [file], { env: { ...process.env, ...env }, stdio: ['ignore', 'pipe', 'inherit'] });
  c.stdout.on('data', () => {});
  children.push(c);
  return c;
}
export const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
export function stopAll() { for (const c of children) c.kill(); }
export async function waitUp(port, path = '/__stats') {
  for (let i = 0; i < 100; i++) { try { await fetch(`http://127.0.0.1:${port}${path}`); return; } catch { await sleep(100); } }
  throw new Error('port ' + port + ' did not come up');
}
```

```js
import { start, sleep, stopAll, waitUp } from './lib.mjs';
import http from 'node:http';

const get = (port, path, headers = {}) => new Promise((resolve, reject) => {
  http.get({ host: '127.0.0.1', port, path, headers, agent: false }, (res) => {
    let b = ''; res.on('data', (c) => (b += c)); res.on('end', () => resolve({ status: res.statusCode, cache: res.headers['x-cache'], age: res.headers.age, body: b }));
  }).on('error', reject);
});
const J = async (port, path) => JSON.parse((await get(port, path)).body);

async function load({ path, conc, seconds }) {
  const stop = performance.now() + seconds * 1000; const lat = []; const tally = {};
  await Promise.all(Array.from({ length: conc }, async () => {
    while (performance.now() < stop) {
      const t0 = performance.now(); const r = await get(4000, path);
      lat.push(performance.now() - t0); tally[r.cache ?? r.status] = (tally[r.cache ?? r.status] ?? 0) + 1;
    }
  }));
  lat.sort((a, b) => a - b); const q = (p) => Math.round(lat[Math.min(lat.length - 1, Math.floor(lat.length * p))]);
  return { n: lat.length, p50: q(0.5), p99: q(0.99), max: Math.round(lat[lat.length - 1]), tally };
}
const reset = async () => { await get(4000, '/__reset'); await get(4001, '/control/stats?reset=1'); await get(4001, '/control/fail?on=0'); };

start('origin.ts'); start('cache-proxy.ts');
await waitUp(4000); await waitUp(4001, '/control/stats'); await sleep(300);

console.log('--- S1: 20 clients, 6 s, /products (the origin takes 100 ms)');
for (const [label, q] of [['no caching headers', 'smax=0'], ['s-maxage=2', 'smax=2'], ['s-maxage=2 + stale-while-revalidate=10', 'smax=2&swr=10']]) {
  await reset();
  const r = await load({ path: `/products?${q}`, conc: 20, seconds: 6 });
  const o = await J(4001, '/control/stats');
  console.log(label.padEnd(42), `requests ${String(r.n).padStart(5)}  origin hits ${String(o.hits).padStart(4)}  p50 ${r.p50} p99 ${r.p99} max ${r.max} ms`, JSON.stringify(r.tally));
}

console.log('--- S2: 50 clients, s-maxage=1, 6 s: what happens at every expiry');
for (const collapse of ['0', '1']) {
  await reset(); await get(4000, `/__config?collapse=${collapse}`);
  const r = await load({ path: '/products?smax=1', conc: 50, seconds: 6 });
  const o = await J(4001, '/control/stats');
  console.log(`collapsing ${collapse === '1' ? 'on ' : 'off'}`.padEnd(42), `requests ${String(r.n).padStart(5)}  origin hits ${String(o.hits).padStart(4)}  p50 ${r.p50} p99 ${r.p99} max ${r.max} ms`, JSON.stringify(r.tally));
}
await get(4000, '/__config?collapse=1');

console.log('--- S3: per-user data. Alice asks first, then Bob');
for (const mode of ['bug', 'vary', 'private']) {
  await reset();
  const a = await get(4000, `/me?mode=${mode}`, { 'x-user': 'alice' });
  const b = await get(4000, `/me?mode=${mode}`, { 'x-user': 'bob' });
  console.log(`mode=${mode}`.padEnd(14), `alice -> ${a.cache} ${a.body}`.padEnd(70), `| bob -> ${b.cache} ${b.body}`);
}

{ await reset(); const [a, b] = await Promise.all([get(4000, '/me?mode=private', { 'x-user': 'alice' }), get(4000, '/me?mode=private', { 'x-user': 'bob' })]); console.log('concurrent, private:'.padEnd(14), 'alice ->', a.body, '| bob ->', b.body); }
console.log('--- S4: origin goes down. s-maxage=1, stale-if-error=4; one request every 500 ms');
await reset(); await get(4000, '/products?smax=1&sie=4&ms=10');
await get(4001, '/control/fail?on=1');
const line = []; const t0 = Date.now();
for (let i = 0; i < 14; i++) { const r = await get(4000, '/products?smax=1&sie=4&ms=10'); line.push(`${((Date.now() - t0) / 1000).toFixed(1)}s:${r.status}/${r.cache ?? '-'}`); await sleep(500); }
console.log(line.join('  '));
await get(4001, '/control/fail?on=0');

console.log('--- S5: the data changes at the origin. How long until clients see it?');
for (const [label, q] of [['s-maxage=3', 'smax=3'], ['s-maxage=3 + swr=10', 'smax=3&swr=10']]) {
  await reset(); await get(4000, `/products?${q}&ms=10`);
  const bumped = Date.now(); await get(4001, '/control/bump');
  const seen = []; let last = '';
  while (Date.now() - bumped < 6000) {
    const r = await get(4000, `/products?${q}&ms=10`); const v = JSON.parse(r.body).version;
    if (`v${v} ${r.cache}` !== last) { last = `v${v} ${r.cache}`; seen.push(`${((Date.now() - bumped) / 1000).toFixed(1)}s: ${last}`); }
    await sleep(100);
  }
  console.log(label.padEnd(24), seen.join('  ->  '));
  await get(4001, '/control/stats?reset=1');
}
await reset(); await get(4001, '/control/bump');            // version is now 3 or higher: remember it
await get(4000, '/products?smax=60&ms=10');
const before = JSON.parse((await get(4000, '/products?smax=60&ms=10')).body).version;
await get(4001, '/control/bump');
const stale = await get(4000, '/products?smax=60&ms=10');
const purged = await J(4000, '/__purge?tag=products');
const fresh = await get(4000, '/products?smax=60&ms=10');
console.log(`s-maxage=60, then a purge by tag: cached v${before}; after a change still ${stale.cache} v${JSON.parse(stale.body).version}; purge ${JSON.stringify(purged)}; next request ${fresh.cache} v${JSON.parse(fresh.body).version}`);
stopAll(); await sleep(500); process.exit(0);
```

Run `node exp.mjs` (about 50 seconds). The lines above are its output; counts differ by a few percent between runs. Try by hand:

```bash
node origin.ts &                       # 4001
node cache-proxy.ts &                  # 4000
curl -si "localhost:4000/products?smax=5&swr=20" | grep -i -E '^(x-cache|age|cache-control)'   # MISS, then HIT with a growing Age
curl -s "localhost:4000/__stats"       # {"hit":..,"miss":..,"stale":..,"originFetches":..}
curl -s "localhost:4000/__purge?tag=products"
```

## Build (20 min)

**Goal:** give Stockroom's read endpoints a real caching policy for a shared cache, verify it against a proxy, protect per-user data, and write the invalidation plan.

**Steps**

1. **Policy middleware.** Add `src/middlewares/cache-policy.ts` exporting `publicList({ sMaxAge, swr, sie, tags })`, `privateRead()` and `noStore()`. `publicList` sets `Cache-Control: public, max-age=0, s-maxage=…, stale-while-revalidate=…, stale-if-error=…` and `Surrogate-Key`; `privateRead` sets `private, max-age=0`; `noStore` sets `no-store`. Apply them: `GET /v1/products` and `GET /v1/products/:id` public (30 s, SWR 60 s, SIE 300 s, tag `products` and `product-<id>`), `GET /v1/orders*` and `/v1/me` private, the CSV export, the auth routes and the debug routes `no-store`. A response that sets `Set-Cookie` must never be `public` (assert it in a test).
2. **Test the headers.** Vitest + supertest (Day 73): every route class gets exactly the expected header, and **no authenticated route can be public** (iterate over the router's registered routes behind `requireAuth` and assert none returns `public`).
3. **Put a cache in front.** Use the `cache-proxy.ts` from this lesson (`ORIGIN_PORT=3000 PORT=8080 node cache-proxy.ts`), or nginx with `proxy_cache` if you can run it (a sketch is in the solution notes; `> Verify:` it).
4. **Measure the origin.** `npx autocannon -c 50 -d 10 localhost:8080/v1/products` against `3000` directly and then through the cache; record requests per second, p99 and the number of requests that reached the API (count with a middleware counter or the access log).
5. **The leak test.** With two users' tokens, ask `/v1/orders` through the cache alternately and concurrently: each user must only ever receive their own orders and `X-Cache` must never be `HIT` for them. Then deliberately change the policy to `public` without `Vary` and show the leak in a test (and fix it back).
6. **Invalidation.** Make `POST /v1/products/:id/movements` and product updates call `purgeTags(['products', 'product-<id>'])` **after the transaction commits**. Without an nginx purge, implement it as a call to the proxy's `/__purge`. Write a test: warm, change, and show `HIT` with old data before the purge and `MISS` with new data after it; also show that with the purge removed, the new data appears within `s-maxage`.
7. **Staleness table.** In `docs/perf/caching.md` list every cached thing in Stockroom (browser, proxy, in-process memo from Day 53, Redis from Day 51): key, lifetime, how it is invalidated and the **worst-case age** of what a user can see, including the sum across layers. Add the incident plan: how to purge everything, and how to disable caching in one setting.

**Acceptance criteria**

```bash
curl -si localhost:8080/v1/products | grep -i -E '^(cache-control|surrogate-key|x-cache)'   # public, s-maxage=30, swr, sie ; tags ; MISS
curl -si localhost:8080/v1/products | grep -i '^x-cache'                                     # HIT
curl -si -H "Authorization: Bearer $ALICE" localhost:8080/v1/orders | grep -i -E '^(cache-control|x-cache)'   # private ; MISS (never HIT for a shared copy)
curl -si -H "Authorization: Bearer $BOB" localhost:8080/v1/orders | grep -c -i "alice"       # 0
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/products/1/movements -H "Authorization: Bearer $MGR" -H 'Content-Type: application/json' -d '{"delta":1,"reason":"receipt"}'   # 201, then the next GET through the cache is a MISS
test -f docs/perf/caching.md && grep -c -i "worst" docs/perf/caching.md                       # at least 1
```

<details>
<summary>Solution notes</summary>

- **`cache-policy.ts`** is a function returning middleware that calls `res.set('Cache-Control', …)` and `res.set('Surrogate-Key', tags.join(' '))`. Keep the numbers in config, not in the routes. `Surrogate-Key` is a convention of some CDNs (`> Verify:` the name your CDN reads; others use `Cache-Tag` or `xkey`).
- **Never `public` with `Authorization`.** The rule in RFC 9111 protects you only when the response lacks `public`; a developer who adds `public` "to make it faster" overrides it. The test in step 2 is the guard.
- **Step 4 expectation.** A list that takes a few milliseconds at the API will not change drastically in req/s on loopback; the number to watch is **requests that reached the API** (about one per 30 s per URL plus refills, against thousands). If your database is the bottleneck (Day 100) that count is the benefit.
- **Step 6, ordering.** Purge inside the transaction callback and you can purge before the commit, so a request refills the proxy with old data after the purge and before the commit. Purge after `await prisma.$transaction(...)` resolves. A background refill that started before the commit can still finish after the purge: that is why `s-maxage` stays short.
- **Combining with Redis (Day 51).** Invalidate Redis and the in-process memo first, then purge the proxy. If the proxy refills while Redis is still stale, the stale value is cached for another `s-maxage`.
- **nginx sketch (not run, `> Verify:` every directive and the version):**

```nginx
proxy_cache_path /var/cache/nginx keys_zone=api:10m max_size=200m inactive=10m use_temp_path=off;

server {
    listen 80;
    location /v1/products {
        proxy_pass http://stockroom_api;
        proxy_cache api;
        proxy_cache_key "$scheme$request_method$host$request_uri";
        proxy_cache_lock on;                                  # request collapsing
        proxy_cache_background_update on;                     # with `updating` below: stale-while-revalidate
        proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
        proxy_cache_valid 200 30s;                            # fallback when the origin sends no lifetime nginx understands
        add_header X-Cache $upstream_cache_status always;
    }
}
```

</details>

## Pitfalls

- **`public` on anything per-user** (or without `Vary` for what the response depends on): one user receives another's data. Per-user means `private`.
- **A cache key that is too wide** (cookies, tracking parameters in it): a near-zero hit ratio. **Too narrow** (a header that changes the body is missing): the leak above.
- **Reflecting request headers into the body or links** while the response is cacheable: cache poisoning.
- **Collapsing requests for responses that turn out to be uncacheable**: concurrent users share one response. Use hit-for-pass.
- **Caching errors**: a cached `500` or `404` outlives the incident.
- **Forgetting that staleness adds across layers** (CDN + in-process + browser).
- **Purging before the commit**, or with no TTL backstop: the purge fails or races and the stale copy lives on.
- **A very long `max-age` on a URL that is not versioned**: browsers cannot be purged.
- **`Set-Cookie` on a response that a CDN caches.**
- **No stale-if-error**: an origin blip becomes user-visible errors for data that could have been slightly old.
- **Treating the hit ratio as the goal**: measure origin load and user-visible freshness, not the ratio.
- **Cache warm-up and cold starts**: a purge-all (or a new proxy) sends the entire traffic to the origin at once; use collapsing and stagger.
- **Per-query `Vary: Cookie` on authenticated pages**: one entry per session, zero reuse.

## Interview corner

**1. [J] What is the difference between `max-age` and `s-maxage`?**
`max-age` applies to every cache, including the browser's; `s-maxage` applies only to **shared** caches (CDN, proxy) and overrides `max-age` there. `public, max-age=0, s-maxage=60` means browsers revalidate each time while the CDN keeps it for a minute.
*Follow-up: and `private`?* It forbids shared caches from storing the response; only the user's own browser may. Use it for per-user data.

**2. [J] What does `Vary` do?**
It adds the named request headers to the cache key, because the response depends on them: `Vary: Accept-Encoding` keeps the gzip and plain versions apart; `Vary: Origin` keeps CORS responses apart. In my test a `public` response with no `Vary` for an `X-User` header was served to a second user from the cache.
*Follow-up: why not `Vary: Cookie` for authenticated pages?* One entry per session: no reuse, and the cache fills with copies. Use `private`.

**3. [M] What do `stale-while-revalidate` and `stale-if-error` buy you?**
SWR answers from a slightly stale copy immediately and refreshes in the background, taking the refill out of the user's latency: in my run the same three origin hits gave a p99 of 123 ms without it and 39 ms with it. `stale-if-error` keeps serving the stale copy while the origin fails: with `s-maxage=1, stale-if-error=4`, users got `200`s for five seconds of a total outage. The price is bounded staleness, so use them for data that can tolerate it.
*Follow-up: what is the staleness bound?* `s-maxage` plus the SWR window, and the request that triggers the refresh is still served the old data.

**4. [M] What is a cache stampede at a CDN or proxy, and how do you stop it?**
When an entry expires, every request that arrives during the refill goes to the origin: 293 origin calls for 6 expiries in my test, about 50 per expiry with 50 clients. Request collapsing (nginx `proxy_cache_lock`) lets one request fetch while the others wait: 6. Serving stale while revalidating avoids the wait entirely. Also stagger or jitter TTLs and warm the cache after a purge-all.
*Follow-up: what is the danger of collapsing?* Sharing a response that was not meant to be shared: uncacheable or per-user responses must not be collapsed (hit-for-pass).

**5. [M] How do you invalidate a cached response when the data changes?**
Choose by how fresh it must be. Wait for the TTL (bounded staleness, simplest); version the URL for immutable content; use validators so revalidation is cheap; or purge, best by **tag** (a `Surrogate-Key` header on responses, a purge call on write). Purge after the database commit, never before, and keep a short TTL because a purge can fail or race with a refill that was already in flight.
*Follow-up: what is the order across layers?* Commit, then Redis and in-process, then the CDN: otherwise an outer cache refills from an inner one that is still stale.

**6. [M] A user reports seeing someone else's data. Where do you look?**
The cache key and the headers: a per-user response marked `public` or `s-maxage` without `Vary` for the user-identifying header; a CDN configured to cache despite `Set-Cookie` or `Authorization`; request collapsing sharing an uncacheable response; an app-level memo keyed without the user id. I reproduce with two users in a test, check `Cache-Control` and `X-Cache` on the responses, and then fix the policy (`private` or `no-store`), purge, and add a test that no authenticated route can be public.
*Follow-up: what does the incident need besides the fix?* Purging every cache layer, and finding out what was exposed and for how long (access logs with the cache status).

**7. [S] Your product page is slow under load and the origin is the database. Design the caching.**
Layer it by what each layer can give. At the edge, `public, s-maxage=30, stale-while-revalidate=60, stale-if-error=300` with collapsing for the list and detail pages, tagged by product so a stock change purges only that product. Per-user parts (cart, prices for logged-in customers) either come from separate `private` endpoints or are rendered client-side from a cacheable shell. In the API, a short in-process memo or Redis for what the origin computes. State the staleness budget as a sum across layers, purge after commit with a TTL backstop, and measure the **origin request rate**, the p99, the hit ratio per route and the error rate during a simulated origin outage. Do not cache anything whose staleness would cost money (balances, stock at checkout), which reads the database.
*Follow-up: how do you roll out a policy change safely?* Start with a short TTL and a header that shows the cache status, watch origin load and error rates, raise gradually, and keep a kill switch that disables caching without a deploy.

**8. [S] A purge-all happens at peak traffic and the origin falls over. Why, and what do you change?**
Every request becomes a miss at once, and without collapsing each one goes to the origin: a stampede across all URLs. Mitigate with collapsing, serving stale while revalidating (purge by marking entries stale rather than deleting them, where the cache supports it, `> Verify:`), rate-limiting or shedding at the origin (Days 101, 104), a warm-up of the hottest keys, and by purging by tag instead of everything. Practise it in staging.
*Follow-up: why not just a long TTL and rare purges?* The longer the TTL, the more the cache's contents matter when it is emptied, and the staleness you promised gets longer; a short TTL with SWR spreads refreshes evenly.

## In a real codebase

This service is an internal analytics API behind a gateway, and its caching lives **inside** the process, not in HTTP. [src/middlewares/diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts) is the only place that sets a caching header (`Cache-Control: no-store`, correct for a route that returns read-only SQL results); the other routes send none, so what a browser or proxy may do with them depends on defaults (Express adds a weak `ETag` to `res.json` responses unless the `etag` setting is turned off, `> Verify:` for this app) and on whatever sits in front. The real cache is [src/modules/analytics-core/analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts): a memo keyed by a **data version** read from the database, with a six-hour TTL as a backstop for writers outside the version, bounded by a weight (`MAX_WEIGHT`), plus a warm-up in [src/cache-warmup.ts](../../../../src/cache-warmup.ts) that loads the default requests of the overview pages 15 seconds after the version stops changing. Read it with today's vocabulary: the version token is **invalidation by naming** (a new key when the data changes, every cached value of the old version is simply never asked for again), the warm-up is **cache pre-population after a purge-all** (it avoids the cold stampede that Experiment 2 and Question 8 describe), and `memoize` shares one in-flight load between concurrent callers, which is **request collapsing**. What the service does not have is an HTTP validator: because the data version is a single cheap token (a probe reused for one second), it could be the `ETag` of every analytics read, so a repeat request from a dashboard would get a `304` without touching the memo or serialising the body. That is a suggestion, not something I measured. I read these files and did not run the service.

## Further reading

- RFC 9111, HTTP Caching (shared caches, `s-maxage`, the `Authorization` rule, `Vary`): https://www.rfc-editor.org/rfc/rfc9111
- RFC 5861, HTTP Cache-Control Extensions for Stale Content (`stale-while-revalidate`, `stale-if-error`): https://www.rfc-editor.org/rfc/rfc5861
- nginx documentation, `ngx_http_proxy_module` (`proxy_cache`, `proxy_cache_lock`, `proxy_cache_use_stale`, `proxy_cache_background_update`): https://nginx.org/en/docs/http/ngx_http_proxy_module.html

Next: [Day 103: Express performance and Express vs Fastify](day-103-express-performance-vs-fastify.md)
