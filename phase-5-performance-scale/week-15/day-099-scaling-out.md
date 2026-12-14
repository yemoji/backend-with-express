# Day 99: Scaling out: stateless services, `cluster` and load balancers

**Day 99 · Phase 5: Performance and scale · Week 15 · Level: Senior**

## Goal

By the end of today you can:

- explain what "stateless" means for a Node service, **find the hidden state** that breaks the moment you run a second instance, and move each piece to the place where it belongs;
- choose a **load-balancing algorithm** (round robin, random, least connections, hash) from the shape of your traffic, and say what sticky sessions cost;
- use Node's `cluster` module, explain how it hands connections to workers, and say when you would rather run one process per container.

## Recall (10 min)

1. (Day 98) The two planted bugs of Lab 12: what did each one do to the server, and which measurement exposed each?
2. (Day 92) A load generator sends the next request only after the previous one is answered. What does it do to the latency numbers when the server stalls, and what is this effect called?
3. (Day 54) Why does an in-memory rate-limit counter stop working when you run two instances? What does the fix look like?

<details>
<summary>Answers</summary>

1. One burned CPU on the main thread, so every other route slowed down: a bystander probe on `/health/live` showed the latency, and the CPU profile showed the function. The other held memory: the heap floor after a forced GC (and RSS with stalled readers) rose instead of staying flat.
2. A closed-loop generator stops sending while the server is stalled, so the stall is counted once instead of for every request that would have arrived: the tail looks better than it is. That is **coordinated omission**. (Today's load-balancer experiment is closed-loop on purpose, to compare strategies; its absolute numbers are not a capacity claim.)
3. Each instance counts only the requests it saw, so the real limit becomes `limit × instances`, and it changes when instances are added or restarted. The counter must live in a store all instances share, updated atomically (Redis `INCR` with an expiry, or a Lua script), as on Day 54.

</details>

## Concept (25 min)

> Measured on Node 22.20 on **Windows** (16 logical processors), Express 5.3.0. There is no Docker daemon and no nginx on this machine, so the load balancer in the experiments is a 60-line proxy I wrote (`proxy.ts`, below); the load generator, the proxy and the backends all share the same CPUs. nginx and Compose behaviour is from the documentation and marked `> Verify:`. The shapes matter, not the digits.

### Why more than one instance

One Node process runs your JavaScript on **one thread** (Day 4), so one process uses about one core however big the machine is. More processes give you more throughput. They also give you **availability**: with two instances a crash, a deploy or an out-of-memory kill takes half of the capacity, not all of it (Day 89's rolling deploy needs at least two instances to have anything to roll). Scaling *up* (a bigger machine) has a ceiling and a single point of failure; scaling *out* (more instances behind a load balancer) has neither, **if the instances are interchangeable**. That condition is the whole lesson.

```text
                       ┌──────────────┐        ┌──────────────┐
 clients ──► (TLS) ──► │ load balancer│ ─────► │  api #1      │──┐
                       │ health checks│        └──────────────┘  │     ┌──────────────┐
                       │ algorithm    │        ┌──────────────┐  ├───► │ PostgreSQL   │
                       └──────────────┘ ─────► │  api #2      │──┤     │ Redis        │
                                                └──────────────┘  │     └──────────────┘
                                                ┌──────────────┐  │      shared state
                                         ─────► │  api #N      │──┘
                                                └──────────────┘
```

### Stateless means "any instance can answer any request"

A service is **stateless** when nothing a later request depends on lives only in the memory (or on the disk) of the process that handled an earlier one. The database is state, Redis is state; they are *shared*. The test is simple: kill an instance, or send the next request to another one, and nothing is lost.

Here is what happens when it is not true. Two instances, a proxy in round-robin mode, and a shopping cart kept in a `Map` inside each process (the cookie holds only the session id). The client adds `apple`, `pear`, `plum`:

```text
--- memory carts, round-robin
POST apple -> {"instance":"B","items":["apple"]}
POST pear  -> {"instance":"A","items":["pear"]}
POST plum  -> {"instance":"B","items":["apple","plum"]}
GET cart   -> {"instance":"A","items":["pear"]}
GET cart   -> {"instance":"B","items":["apple","plum"]}
```

Every instance has a different truth, and the *same user* sees a different cart on each refresh. It works perfectly with one instance, in every test, and in staging if staging has one replica. Moving the cart into a shared store (here a small separate process standing in for Redis) fixes it:

```text
--- shared store, round-robin
POST apple -> {"instance":"B","items":["apple"]}
POST pear  -> {"instance":"A","items":["apple","pear"]}
POST plum  -> {"instance":"B","items":["apple","pear","plum"]}
GET cart   -> {"instance":"A","items":["apple","pear","plum"]}
GET cart   -> {"instance":"B","items":["apple","pear","plum"]}
```

**The audit.** State hides in more places than "sessions". Walk through this list for every service you scale:

| Hidden state | What goes wrong with N instances | Where it belongs |
| ------------ | -------------------------------- | ---------------- |
| Sessions, login state | "Logged out" when the balancer picks another instance | Signed token (JWT) or Redis session store (Days 58-60) |
| Rate-limit counters | Real limit is `limit × N` | Redis, atomic (Days 54, 101) |
| In-process caches (`Map`, `lru-cache`) | N copies of the memory, N cold starts, **stale reads after a write on another instance** | Redis, or keep the cache but invalidate from a shared signal (Day 53) |
| Uploaded files on local disk | Upload lands on A, download is routed to B: 404 | Object storage or a shared volume (Day 87) |
| Idempotency keys, locks held in memory | Two instances both think they are first | Database unique constraint or Redis (Days 34, 54) |
| `setInterval` / cron inside the API | The job runs N times | One worker process, or a scheduler with a lock (Day 86) |
| WebSocket / SSE subscriber lists | A message published on A never reaches a client connected to B | Redis pub/sub or a broker (Days 107-108) |
| Counters, "last seen" values, feature flags in module variables | Each instance has its own value | Database, Redis, or config reloaded from one source |
| Temp files, local queues, in-memory job lists | Lost on restart; invisible to the other instance | Database / queue |

Not all in-memory data is a bug: a **cache of derived data** that can be rebuilt, is bounded and expires is fine. It becomes a bug when it holds the **only copy** of something, or when a stale copy is not tolerable.

### What a load balancer does

A load balancer (nginx, HAProxy, an AWS ALB, a Kubernetes Service) sits in front of the instances and does four jobs: **distribute** requests, **detect** dead instances (health checks, Day 80), **terminate TLS** and **hide** the topology. There are two layers:

- **L4 (TCP):** it forwards connections and does not read HTTP. Cheap and fast; it balances *connections*, so with HTTP keep-alive (Day 83) one busy client connection stays on one instance.
- **L7 (HTTP):** it reads each request, so it can balance *requests*, route by path or header, retry, add `X-Forwarded-For`, and compress or cache (Day 97). nginx `proxy_pass` is L7.

**Algorithms.** The choice only matters when the cost of requests differs, and it does:

| Algorithm | Rule | Good for | Breaks when |
| --------- | ---- | -------- | ----------- |
| Round robin | next backend in turn | similar requests, equal backends | a few heavy requests pile up on an instance that is "next" |
| Weighted round robin | turns in proportion to weights | unequal machines | the weights go stale |
| Random | uniform random | many balancers that must not synchronize | same as round robin, with variance |
| **Least connections** | fewest requests in flight | uneven request cost, long requests | idle connections count as load (keep-alive pools) |
| Power of two choices | pick two at random, take the less loaded | many balancers with partial information; avoids herding | needs a load signal |
| IP / key hash (consistent hash) | `hash(key) mod N` | cache affinity, stickiness | one client or key dominates; changes in N move keys (consistent hashing moves only about `1/N` of them) |

**Experiment B.** Three single-threaded backends, 9 closed-loop client connections, a request mix in which 10% of the requests burn 150 ms of CPU and 90% burn 5 ms (the same seeded mix for every strategy). The average work is `0.9 × 5 + 0.1 × 150 = 19.5 ms`, so three backends can do at most `3 / 0.0195 ≈ 154` requests per second: that is the ceiling to compare against.

```text
                    run 1                          run 2 (different mix)
strategy      req/s  fast p50 / p99 ms        req/s  fast p50 / p99 ms
round robin     101   20.1 / 433                112   16.1 / 399
random          103   22.6 / 340                110   20.7 / 334
least-conn      145   16.6 / 307                157   16.6 / 163
```

Round robin and random reached about 70% of the ceiling; least connections reached the ceiling, with a lower tail for the *fast* requests. The reason: round robin hands a request to the next instance even if that instance is in the middle of a 150 ms request, so quick requests queue behind slow ones (Day 93's head-of-line blocking, now across instances); least connections sees that the instance is busy and sends the request elsewhere. (One request in about 1,300 failed in the second round-robin run and is counted under no instance; I did not investigate it. A closed-loop generator understates tails, see the recall question, so read the *ranking*, not the milliseconds.)

### Sticky sessions: a bandage with side effects

When state is stuck in memory you can make the *balancer* send the same client to the same instance: by client IP, by a cookie the balancer sets, or by hashing a header. In experiment A, with a sticky mode, the cart worked after the first request:

```text
--- memory carts, sticky cookie
POST apple -> {"instance":"B","items":["apple"]}     ← before the cookie existed: round robin
POST pear  -> {"instance":"A","items":["pear"]}      ← now hashed by cookie: always A
POST plum  -> {"instance":"A","items":["pear","plum"]}
GET cart   -> {"instance":"A","items":["pear","plum"]}
```

Note the first line: the apple stayed on B and is gone. That is an artifact of *my* proxy, which hashes the cookie the *application* sets; a real balancer inserts its own affinity cookie on the first response, so affinity starts with the first request. It still shows why stickiness is fragile: any request that arrives before or without the affinity key loses the state.

What stickiness costs even when it works:

1. **Uneven load.** Affinity follows clients, not work. Everyone behind one corporate NAT shares an IP, and one heavy user pins one instance. Balancing is no longer in your hands.
2. **State dies with the instance.** A crash, a deploy or a scale-in loses every session pinned there (Day 89's rolling deploy becomes a mass logout).
3. **Scaling out does not rebalance.** New instances get new clients only; the old ones stay hot.
4. **Hides the bug.** The code is still stateful, and the next feature that needs cross-instance state (a push message, a rate limit) hits the same wall.

Accept stickiness when you must: a legacy session store you cannot change this quarter, or a protocol that needs it (a long-polling fallback that makes several requests for one logical connection; WebSockets need no stickiness after the upgrade because the connection itself is the affinity). Make it a *documented* exception with a plan to remove it, and prefer a short-lived affinity to a permanent one. `> Verify:` in nginx, cookie-based `sticky` is a commercial (Plus) feature; the open-source options are `ip_hash` and `hash $variable consistent`.

### `cluster`: several processes behind one port

Node's `cluster` module is a load balancer *inside the machine*. A **primary** process forks **workers** (child processes, each with its own V8, event loop and memory); all of them can listen on the same port. The primary does not handle requests; it creates the listening socket and the workers receive connections, each in its own process, so one machine uses all its cores.

There are two ways to hand out connections (`cluster.schedulingPolicy`, or the environment variable `NODE_CLUSTER_SCHED_POLICY=rr|none`, which must be set before the first fork):

- **`SCHED_RR` (round robin):** the primary accepts each connection and passes the handle to the next worker in turn. This is the default on every platform **except Windows**.
- **`SCHED_NONE`:** the primary shares the listening socket and the **operating system** decides which worker accepts.

**Experiment C.** A route that burns 10 ms of CPU (one process can do at most about 100 req/s), 32 keep-alive connections for 8 seconds:

```text
setup                                    req/s   p50 / p99 ms   requests per worker
no cluster                                  99    337 / 353      one process
cluster 4 workers, default policy           99    336 / 359      789 to ONE worker, 0 to the other three
cluster 8 workers, default policy           99    336 / 361      789 to ONE worker, 0 to the other seven
cluster 8 workers, NODE_CLUSTER_SCHED_POLICY=rr
                                           738     43 / 47      739 / 739 / 738 / 738 / 738 / 737 / 737 / 737
```

On this Windows machine `cluster.schedulingPolicy` printed `SCHED_NONE` (the documented Windows default), and the result is the worst case: **the cluster added eight processes and not one request per second**, because the operating system gave every connection to the same worker (twice, with 4 and with 8 workers). With round robin forced, eight workers gave 7.5 times the throughput and the load was even to within two requests. `> Verify:` I did not establish *why* Windows behaves this way; on Linux (your containers) the default is round robin. The lesson to keep is not about Windows: **after you add workers or instances, measure the distribution** (requests per worker or per instance), not only the total.

Round robin balances **connections**, not requests. With few long-lived keep-alive connections the workers are not all used:

```text
 2 keep-alive connections, 8 workers:  183 req/s, 2 workers used
 4 keep-alive connections, 8 workers:  364 req/s, 4 workers used
 8 keep-alive connections, 8 workers:  712 req/s, 8 workers used
32 keep-alive connections, 8 workers:  740 req/s, 8 workers used
```

This matters when a reverse proxy sits in front of the cluster: nginx with `keepalive 32` reuses a small pool of connections to the upstream, so the cluster sees at most that many connections however many clients there are, and a few busy connections can pin a few workers. The same arithmetic applies to any L4 balancer.

**Crash handling.** A worker is an ordinary process: an uncaught exception kills it, and the primary must start a replacement (`cluster.on('exit', () => cluster.fork())`). I killed four workers under load and the primary logged each death and forked a replacement each time (`worker 25456 died (1); forking a replacement`, then `w9 listening ...`). Requests in flight on the dead worker fail; I did not separate those from slow ones. Add a restart limit or a back-off in production, or a crash loop will fork forever.

**What `cluster` does not give you:**

- **Shared memory.** Each worker has its own copy of every cache, pool and module variable: eight workers hold eight caches and eight database pools (Day 100 does the arithmetic). This repository's analytics memo is bounded at about 190 MB per process (see below), so eight workers on one machine could hold about 1.5 GB of it.
- **A cluster-wide anything:** counters, locks and rate limits in memory are per worker, so the audit above applies *inside one machine* too.
- **Isolation of failure:** workers share the host's memory and its network port; one container with 8 workers is one failure domain.

**`cluster` or more containers?** In containers the usual answer is **one process per container and more replicas**: the orchestrator already restarts crashed processes, routes traffic, health-checks and rolls deploys (Days 89-90); the memory limit and CPU limit apply per replica and `cluster` inside a container hides which worker used the memory; and a single OOM kill takes the whole cluster with it. `cluster` (or PM2's cluster mode, which uses it) is reasonable on a plain VM without an orchestrator, or when one machine is the deployment. `worker_threads` (Day 94) is something else: parallel CPU work *inside* a request, with shared memory options and no shared port.

### A reverse proxy in practice (nginx)

> Verify: nginx was not run here; every directive below is from the nginx documentation.

- **Upstream:** `upstream stockroom_api { least_conn; server api:3000; keepalive 32; }` and `proxy_pass http://stockroom_api;`. If a hostname in a `server` line resolves to several addresses, all are used (round robin); with Docker Compose `--scale api=2` the service name resolves to both containers. nginx resolves upstream names **when it loads its configuration**, so containers recreated with new addresses are not picked up until `nginx -s reload`, unless you use a `resolver` and a variable in `proxy_pass` (which gives up the `upstream` features).
- **Keep-alive to the upstream** needs `proxy_http_version 1.1;` and `proxy_set_header Connection "";`, otherwise nginx opens a new connection per request and sends `Connection: close`.
- **Health checks:** open-source nginx has *passive* checks only (`max_fails`, `fail_timeout`: after failures the server is skipped for a while); active health checks are a Plus feature. A passive check means some real user request pays for discovering that an instance is dead, so instances should leave the rotation *before* they die (Day 80: readiness fails first, then drain).
- **Retries:** `proxy_next_upstream error timeout;` retries on another instance after a connect or read error. By default a **non-idempotent** request (`POST`, `PATCH`, `LOCK`) is not retried once it was sent to an upstream (`non_idempotent` overrides this). That is the right default: a retried `POST /orders` can create two orders unless it carries an idempotency key (Day 34).
- **Forwarded headers:** the app sees the proxy's address unless you send `X-Forwarded-For` and `X-Forwarded-Proto` **and** tell Express to trust the proxy with `app.set('trust proxy', ...)` (Day 17). Trust exactly the number of hops you have, or a client can forge its own address.

### What breaks next

Scaling out the API moves the bottleneck. N instances each hold a connection pool, so the database sees `N × pool size` connections (Day 100); shared caches and Redis become hot (Day 102); one instance's slow start or warm-up now matters during every deploy (Day 89); and logs, metrics and traces must carry the instance id to be readable (Days 78-82). Before you add instances, find the real bottleneck (Days 92-95): if the database is the limit, a second API instance makes things worse.

## Code (20 min)

Everything in this section was type-checked with `tsc --strict` and `erasableSyntaxOnly` and run with Node's type stripping. Install: `npm i express && npm i -D typescript @types/node @types/express`.

### The backend: one "instance" with a deliberate flaw

```ts
// backend.ts: one "api instance". PORT and INSTANCE come from the environment.
import express from 'express';
import { randomUUID } from 'node:crypto';

const app = express();
const PORT = Number(process.env.PORT ?? 3001);
const INSTANCE = process.env.INSTANCE ?? `i${PORT}`;
const STORE = process.env.STORE_URL;                      // set => carts live in the shared store

const memoryCarts = new Map<string, string[]>();          // per-process state: the thing that breaks scaling out
let hits = 0;

app.use((_req, res, next) => { hits++; res.set('X-Instance', INSTANCE); next(); });

function sid(req: express.Request, res: express.Response): string {
  const cookie = /sid=([\w-]+)/.exec(req.headers.cookie ?? '')?.[1];
  if (cookie) return cookie;
  const id = randomUUID();
  res.append('Set-Cookie', `sid=${id}; Path=/; HttpOnly`);
  return id;
}

async function load(id: string): Promise<string[]> {
  if (!STORE) return memoryCarts.get(id) ?? [];
  return (await (await fetch(`${STORE}/${id}`)).json()) as string[];
}
async function save(id: string, items: string[]): Promise<void> {
  if (!STORE) { memoryCarts.set(id, items); return; }
  await fetch(`${STORE}/${id}`, { method: 'PUT', body: JSON.stringify(items) });
}

app.post('/cart/:item', async (req, res) => {
  const id = sid(req, res);
  const items = await load(id);
  items.push(String(req.params.item));
  await save(id, items);
  res.status(201).json({ instance: INSTANCE, items });
});
app.get('/cart', async (req, res) => {
  const id = sid(req, res);
  res.json({ instance: INSTANCE, items: await load(id) });
});

app.get('/whoami', (_req, res) => { res.json({ instance: INSTANCE, pid: process.pid, hits }); });

// CPU-bound work: the single thread is busy for `ms` milliseconds
app.get('/cpu', (req, res) => {
  const ms = Number(req.query.ms ?? 10);
  const end = performance.now() + ms;
  while (performance.now() < end) { /* spin */ }
  res.json({ instance: INSTANCE, pid: process.pid });
});

// crash drill: reply, then die like an uncaught exception would kill the process
app.get('/die', (_req, res) => { res.json({ dying: process.pid }); setTimeout(() => process.exit(1), 20); });

app.listen(PORT, () => console.log(`${INSTANCE} listening on ${PORT} (pid ${process.pid})`));
```

`memoryCarts` is the hidden state; `STORE_URL` switches the cart to a shared store. `/cpu` burns CPU on the single thread, `/die` kills the process (for the crash drill).

### A shared store standing in for Redis

```ts
// store.ts: a stand-in for Redis (a shared key-value service) so that two processes can share state.
import http from 'node:http';
const data = new Map<string, string>();
http.createServer((req, res) => {
  const key = req.url ?? '/';
  if (req.method === 'PUT') {
    let body = '';
    req.on('data', (c) => (body += c));
    req.on('end', () => { data.set(key, body); res.end('ok'); });
  } else {
    res.setHeader('Content-Type', 'application/json');
    res.end(data.get(key) ?? '[]');
  }
}).listen(3900, () => console.log('store on 3900'));
```

### A small proxy with five strategies

```ts
// proxy.ts: a minimal reverse proxy with five balancing strategies. Not production code: it shows the algorithms.
import http from 'node:http';
import crypto from 'node:crypto';

const PORT = Number(process.env.PORT ?? 8080);
const STRATEGY = process.env.STRATEGY ?? 'round-robin';   // round-robin | random | least-conn | ip-hash | cookie
const backends = (process.env.BACKENDS ?? '3001,3002').split(',').map((p) => ({ port: Number(p), active: 0, served: 0 }));
const agent = new http.Agent({ keepAlive: true, maxSockets: 512 });

let rr = 0;
function pick(req: http.IncomingMessage): (typeof backends)[number] {
  switch (STRATEGY) {
    case 'random': return backends[Math.floor(Math.random() * backends.length)]!;
    case 'least-conn': {
      let best = backends[0]!;
      for (const b of backends) if (b.active < best.active) best = b;
      return best;
    }
    case 'ip-hash': {                                       // the same client address always lands on the same backend
      const ip = req.socket.remoteAddress ?? '';
      return backends[crypto.createHash('md5').update(ip).digest()[0]! % backends.length]!;
    }
    case 'cookie': {                                        // sticky session by cookie value
      const id = /sid=([\w-]+)/.exec(req.headers.cookie ?? '')?.[1];
      if (id) return backends[crypto.createHash('md5').update(id).digest()[0]! % backends.length]!;
      return backends[rr++ % backends.length]!;
    }
    default: return backends[rr++ % backends.length]!;
  }
}

http.createServer((req, res) => {
  const b = pick(req);
  b.active++; b.served++;
  const up = http.request({ host: '127.0.0.1', port: b.port, path: req.url, method: req.method, headers: req.headers, agent }, (upRes) => {
    res.writeHead(upRes.statusCode ?? 502, upRes.headers);
    upRes.pipe(res);
    upRes.on('end', () => { b.active--; });
  });
  up.on('error', () => { b.active--; if (!res.headersSent) { res.writeHead(502); res.end(); } });
  req.pipe(up);
}).listen(PORT, () => console.log(`proxy ${STRATEGY} on ${PORT} -> ${backends.map((b) => b.port).join(',')}`));

process.on('SIGINT', () => { console.log(JSON.stringify(backends.map((b) => ({ port: b.port, served: b.served })))); process.exit(0); });
```

This is a teaching tool: no timeouts, no health checks, no retry, hop-by-hop headers copied through. Use nginx, HAProxy or your cloud's balancer in real life.

### A cluster entrypoint

```ts
// cluster-server.ts: node cluster-server.ts   (WORKERS=4 by default; WORKERS=0 runs without cluster)
import cluster from 'node:cluster';

const WORKERS = Number(process.env.WORKERS ?? 4);

if (WORKERS > 0 && cluster.isPrimary) {
  console.log(`primary ${process.pid}: policy ${cluster.schedulingPolicy === cluster.SCHED_RR ? 'SCHED_RR' : 'SCHED_NONE'}, forking ${WORKERS}`);
  for (let i = 0; i < WORKERS; i++) cluster.fork();
  cluster.on('exit', (w, code, signal) => {
    console.log(`worker ${w.process.pid} died (${signal ?? code}); forking a replacement`);
    cluster.fork();                                        // a crashed worker must not leave the node with fewer workers
  });
} else {
  process.env.INSTANCE = cluster.isWorker ? `w${cluster.worker!.id}` : 'solo';
  process.env.PORT = process.env.PORT ?? '3001';
  await import('./backend.ts');                            // the same app; every worker listens on the same port
}
```

### Run it

```bash
# terminal 1: two instances, the store and a round-robin proxy
node store.ts &
STORE_URL=http://127.0.0.1:3900 PORT=3001 INSTANCE=A node backend.ts &
STORE_URL=http://127.0.0.1:3900 PORT=3002 INSTANCE=B node backend.ts &
STRATEGY=round-robin BACKENDS=3001,3002 PORT=8080 node proxy.ts &

# terminal 2: add three items through the proxy, then read the cart twice
curl -s -c jar -b jar -X POST localhost:8080/cart/apple
curl -s -c jar -b jar -X POST localhost:8080/cart/pear
curl -s -c jar -b jar localhost:8080/cart
curl -s -c jar -b jar localhost:8080/cart
```

Expected: `instance` alternates `A`, `B`, and every response lists all items. Remove `STORE_URL` from both backends and the lists diverge, as in the first listing above. For the cluster:

```bash
WORKERS=8 NODE_CLUSTER_SCHED_POLICY=rr PORT=3001 node cluster-server.ts
# in another terminal
npx autocannon -c 32 -d 8 "http://localhost:3001/cpu?ms=10"
curl -s localhost:3001/whoami        # run it a few times: different pid values
```

(Autocannon prints totals; to count requests per worker use the `X-Instance` response header, or the `loadgen.mjs` below.) Stop everything with `kill %1 %2 %3 %4 %5` or by closing the terminals; on Windows stop each `node` process by its PID, never by image name, because that would stop every Node process on the machine.

### The load generator used for the strategy and cluster tables

```js
// loadgen.mjs: closed-loop generator. `conc` workers, each sends the next request when the previous one answers.
import http from 'node:http';
export async function run({ port, conc, seconds, pick, seed = 1 }) {
  const agent = new http.Agent({ keepAlive: true, maxSockets: conc });
  const lat = { fast: [], slow: [] }; const per = {};
  const stop = performance.now() + seconds * 1000;
  let n = 0;
  const worker = async (w) => {
    let s = seed + w * 7919;
    const rnd = () => ((s = (s * 1664525 + 1013904223) >>> 0) / 4294967296);   // seeded LCG: the same request mix for every strategy
    while (performance.now() < stop) {
      const { path, kind } = pick(rnd);
      const t0 = performance.now();
      await new Promise((resolve) => {
        http.get({ host: '127.0.0.1', port, path, agent }, (res) => {
          const inst = res.headers['x-instance']; per[inst] = (per[inst] ?? 0) + 1;
          res.resume(); res.on('end', resolve);
        }).on('error', resolve);
      });
      lat[kind].push(performance.now() - t0); n++;
    }
  };
  await Promise.all(Array.from({ length: conc }, (_, i) => worker(i)));
  agent.destroy();
  const q = (a, p) => { const b = [...a].sort((x, y) => x - y); return b.length ? b[Math.min(b.length - 1, Math.floor(b.length * p))] : NaN; };
  return { rps: Math.round(n / seconds), fastP50: q(lat.fast, 0.5), fastP99: q(lat.fast, 0.99), slowP50: q(lat.slow, 0.5), per };
}
```

It is closed-loop (see the recall question) and uses a seeded generator so that every strategy sees the same request mix. Its per-instance counts come from the `X-Instance` header.

## Build (20 min)

**Goal:** run two Stockroom API instances behind nginx, prove nothing breaks when the balancer alternates between them, remove the state that does, and measure what `cluster` gives you on your machine.

**Steps**

1. **Instance marker.** Add `src/middlewares/instance.ts` (solution below), mount it first in `src/app.ts`, and add `DEBUG_HEADERS` to the config schema (boolean, default `false`, **never** true in production). It prints `X-Instance` only when the request has `X-Debug: 1`.
2. **Compose for scale.** Add `compose.scale.yaml` and `ops/nginx.conf` (below). The Day 88 `api` service publishes `3000:3000`, which two replicas cannot share, so the override removes it and only nginx publishes `8080`. Start with `docker compose -f compose.yaml -f compose.scale.yaml up -d --build --scale api=2`.
3. **Prove the spread.** Six requests to `/health/live` with `X-Debug: 1` must show both instance ids.
4. **The statelessness audit.** Search `src/` for module-level `Map`, `Set`, arrays and `let` that are written by requests (`grep -rnE "^(const|let) \w+ = new (Map|Set)|^let " src`) and for `setInterval`, `setTimeout` loops, `fs.writeFile` and `multer({ dest` . For each hit write one line in `docs/perf/scaling.md`: *what it holds, what breaks with two instances, decision* (move, keep as a rebuildable cache, or move to the worker). Fix the ones that are real bugs. The most likely in Stockroom: local-disk uploads (Day 87), the in-process product cache (Day 53) and any scheduler started inside the API.
5. **Cross-instance tests.** (a) Log in, take the access token, send ten authenticated `GET /v1/products` through nginx: all `200`, both instances seen. (b) Send `POST /v1/auth/login` with a wrong password until the first `429` and count the `401`s before it: with a shared limiter the count equals the limit; with a per-instance limiter it is about double. (c) Upload a file and download it ten times: every download must succeed. (d) Post a stock movement and read the product ten times: `onHand` must be the new value on every response, whichever instance answered (this fails if a per-process product cache has no shared invalidation).
6. **Kill one instance.** `docker compose stop` one `api` container (get the id from `docker compose ps`), keep sending requests for 20 seconds with `curl` in a loop and record how many fail and for how long. Compare with nginx's `max_fails` / `fail_timeout`, and with the `proxy_next_upstream` retry (GET succeeds, POST does not retry).
7. **`cluster` experiment.** Copy `cluster-server.ts` into `experiments/cluster.ts` pointing at Stockroom's `app` (do not touch `src/server.ts`). Add a CPU-bound route used only by the experiment (a `GET /_lab/cpu?ms=10` like `/cpu` above, mounted only when `LAB13=1`). Fill in the table `workers = 0, 2, 4, 8` (req/s, p99, requests per worker) with `NODE_CLUSTER_SCHED_POLICY` both unset and `rr`. On Linux or Docker the unset row should already equal `rr`; on Windows it may not.
8. **Write `docs/perf/scaling.md`:** the audit table, the cross-instance test results, the failover measurement, the cluster table, and a one-paragraph decision: cluster or replicas for your deployment, and why.

**Acceptance criteria**

```bash
docker compose -f compose.yaml -f compose.scale.yaml up -d --build --scale api=2
docker compose ps api | grep -c running                                                    # 2
for i in $(seq 1 6); do curl -s -o /dev/null -D - -H 'X-Debug: 1' localhost:8080/health/live | grep -i '^x-instance'; done | sort -u | wc -l     # 2
curl -s -o /dev/null -D - localhost:8080/health/live | grep -ci '^x-instance'              # 0: no header without X-Debug
# a token issued through one request is accepted by every instance
TOKEN=$(curl -s -X POST localhost:8080/v1/auth/login -H 'Content-Type: application/json' -d '{"email":"manager@stockroom.test","password":"..."}' | jq -r .accessToken)
for i in $(seq 1 10); do curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $TOKEN" localhost:8080/v1/products; done | sort | uniq -c     # 10 x 200
test -f docs/perf/scaling.md && grep -c -i "sticky\|cluster" docs/perf/scaling.md          # at least 2
```

(Use the credentials of your seeded manager account. The later checker on Day 105 repeats these checks.)

<details>
<summary>Solution notes</summary>

`src/middlewares/instance.ts`, run and type-checked (the test prints `null` without `X-Debug` in both modes, and the container id with it when enabled):

```ts
// src/middlewares/instance.ts: tell a debugging client which replica answered. Off unless explicitly enabled.
import os from 'node:os';
import type { RequestHandler } from 'express';

export const INSTANCE_ID = process.env.INSTANCE_ID ?? os.hostname();   // in Docker the hostname is the container id

export function instanceHeader(enabled: boolean): RequestHandler {
  if (!enabled) return (_req, _res, next) => next();                    // production default: no topology leaks
  return (req, res, next) => {
    if (req.get('x-debug') === '1') res.set('X-Instance', INSTANCE_ID);
    next();
  };
}
```

`compose.scale.yaml` (validated with `docker compose config`: the merged file shows no published port for `api`, `8080` for `nginx`; not started, no Docker daemon was running):

```yaml
# docker compose -f compose.yaml -f compose.scale.yaml up -d --build --scale api=2
services:
  api:
    ports: !reset []                  # replicas cannot share one host port; nginx is the only entrance
    expose: ["3000"]
    environment:
      DEBUG_HEADERS: "1"              # lab only: lets `X-Debug: 1` print the instance id; never in production
  nginx:
    image: nginx:1.27
    volumes:
      - ./ops/nginx.conf:/etc/nginx/conf.d/default.conf:ro
    ports: ["8080:80"]
    depends_on: [api]
    restart: unless-stopped
```

`ops/nginx.conf` (not run):

```nginx
upstream stockroom_api {
    least_conn;
    server api:3000 max_fails=2 fail_timeout=10s;
    keepalive 32;
}

server {
    listen 80;

    location / {
        proxy_pass http://stockroom_api;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 1s;
        proxy_read_timeout 30s;
        proxy_next_upstream error timeout http_503;
    }
}
```

- **`--scale` and `container_name`:** a service with a fixed `container_name` cannot have two replicas, and neither can one with a fixed host port. This is the usual reason `--scale` "does nothing" or fails. `> Verify:` the exact error text on your Compose version.
- **Why `Connection ""`:** without it nginx talks HTTP/1.0-style to the upstream and opens a connection for every request (`keepalive 32` then has no effect).
- **Step 5(b), expected numbers.** With a Redis counter and a limit of 5 you see five `401` and then `429`. With an in-memory counter and two instances, roughly ten `401` before the first `429`, and the number changes with which instance gets the next request.
- **Step 5(d).** If it fails, you cached product state per process. Either drop the cache for that read, or invalidate through a shared signal (a version key in Redis checked on read, or pub/sub), as this repository's analytics memo does with a data version read from the database (see "In a real codebase").
- **Step 6, what to expect.** nginx without active checks sends the first requests after the stop to the dead instance; `max_fails=2 fail_timeout=10s` takes it out of rotation after two failures for ten seconds, and `proxy_next_upstream error timeout` retries the idempotent `GET`s on the other instance, so the client sees few or no errors on `GET` and some on `POST`. `> Verify:` measure it; do not trust this paragraph.
- **Step 7.** If `rr` and unset give different numbers, you are on a platform whose default is `SCHED_NONE`. Do not use `cluster` for the Stockroom container in Compose: use `--scale`. The experiment is for understanding the module and for VM deployments.
- **If you have no Docker:** run two `tsx src/server.ts` processes on ports 3001 and 3002 and put the `proxy.ts` from this lesson in front (`BACKENDS=3001,3002`). Steps 3 to 5 work the same way; step 6 is `kill` of one PID.

</details>

## Pitfalls

- **A second instance "works" in development and fails in production**, because development has one process. Run two instances behind a balancer in CI or staging, always.
- **Sessions or carts in process memory**, with sticky sessions added as a patch (the cart is lost on every deploy).
- **In-memory rate limits** (real limit is `limit × N`, and it changes when you scale).
- **Local-disk uploads**, local temp files that a later request reads, and `fs`-based "queues".
- **Cron or `setInterval` jobs in the API process**: they run N times. Put them in the worker (Day 86) or take a lock.
- **A cache with no shared invalidation**: read-your-writes fails depending on which instance answers.
- **Adding workers or replicas without checking the distribution**: all traffic on one worker (SCHED_NONE on Windows here), or a few keep-alive connections pinned to a few workers.
- **Balancing on connections when the cost is per request** (L4, or keep-alive pools): one connection can carry most of the load.
- **Round robin with very uneven requests** (a few heavy ones): quick requests queue behind slow ones. Least connections or splitting heavy work into another service (or a queue) fixes it.
- **No `trust proxy`** (or too much of it): `req.ip`, `req.protocol` and any IP-based limit are the proxy's, or are forgeable.
- **Retrying non-idempotent requests at the balancer** without idempotency keys: duplicate orders.
- **Stale upstream addresses in nginx** after containers are recreated (names resolved at load time).
- **Crash loops**: a `cluster` primary that forks a replacement for a worker that dies at startup forks forever.
- **Forgetting the multiplier**: N instances × pool size × workers = connections to PostgreSQL (Day 100).
- **Scaling the API when the database is the bottleneck.**

## Interview corner

**1. [J] What does "stateless" mean for a web service, and why does it matter for scaling?**
The server keeps nothing between requests that only one instance knows: any instance can serve any request, because everything it needs comes with the request (a token, a session id) or lives in a shared store (database, Redis). That is what allows a load balancer to send each request anywhere, to add or remove instances freely and to survive a crash. A cart kept in a `Map` gave me a different cart on every refresh as soon as two instances alternated.
*Follow-up: is a service with a database stateless?* Yes, in this sense. The *service* holds no per-client state; the state is in the shared database.

**2. [J] Vertical versus horizontal scaling?**
Vertical: a bigger machine. Simple, no code change, but it has a ceiling, a single point of failure, and Node uses one core per process anyway. Horizontal: more instances behind a load balancer, which also gives availability, but it requires stateless instances and moves the bottleneck to shared resources such as the database. In practice you do both: size the instance sensibly, then run at least two.
*Follow-up: when is scaling up the right first move?* When the bottleneck is a single big resource, such as memory for a large in-process dataset or the database server itself, and when the code cannot yet run as several instances.

**3. [M] Name five ways a Node service silently becomes stateful.**
Sessions or auth state in memory; in-memory rate-limit counters; in-process caches that are the only copy or that cannot be invalidated across instances; files written to local disk (uploads, exports); schedulers (`setInterval`, cron) inside the API; WebSocket or SSE subscriber lists; module-level variables used as counters or flags; in-memory locks and idempotency tables. The test is to run two instances behind a balancer and alternate requests.
*Follow-up: which of those is hardest to find?* A cache. It is a performance feature, it works with one instance, and its failure is a *stale* answer rather than an error.

**4. [M] Round robin, least connections or IP hash: how do you choose?**
Round robin is fine when requests cost about the same. When cost varies, least connections adapts to the instance that is busy: in my test with 10% of requests burning 150 ms, three backends reached 145 to 157 req/s with least connections against 101 to 112 with round robin, out of a ceiling of about 154. Hash-based choices give affinity (caches, stickiness) at the price of uneven load and key movement when the instance count changes (consistent hashing limits that to about `1/N`). Random, or "power of two choices", works well when several balancers act without shared state.
*Follow-up: when does least connections mislead?* When idle keep-alive connections are counted as load, or when the load signal is stale.

**5. [M] Are sticky sessions acceptable?**
As a temporary bridge, yes; as a design, no. Load follows clients, not work, so one NAT or one heavy user skews an instance; the state is lost when that instance dies or is deployed; new instances do not take load from old ones; and the code stays stateful. The fix is to store the session in Redis or use a signed token. A legitimate case is a protocol that needs it, such as a long-polling fallback that makes several requests for one logical connection.
*Follow-up: how does the balancer implement it?* By client IP hash, by hashing a header, or by inserting its own cookie that names the instance. Cookie-based `sticky` is an nginx Plus feature (`> Verify:`); HAProxy and cloud balancers offer it.

**6. [M] What does `cluster` do, and would you use it in a container?**
A primary process forks workers that share one listening port, so one machine can use all its cores. By default the primary accepts connections and passes them round-robin to the workers (`SCHED_RR`; on Windows the default is `SCHED_NONE`, where the operating system chooses). Each worker is a separate process with its own memory, cache and pool. In containers I would normally run one process per container and let the orchestrator scale replicas, restart and route; `cluster` suits a plain VM or a single-machine deployment.
*Follow-up: what did you see when you measured it?* On Windows, with the default policy, all connections went to one worker and 8 workers gave 99 req/s, the same as one process; with round robin forced they gave 738 req/s evenly spread. I would always measure requests per worker after adding workers.

**7. [S] Your API runs on one instance and you must run ten. What breaks, in what order, and how do you check?**
First the hidden state (sessions, rate limits, caches, local files, in-process schedulers, SSE subscribers), found with an audit and a two-instance test in CI that alternates requests. Second, the database: ten instances × pool size must stay under `max_connections`, with a pooler (PgBouncer) if not (Day 100). Third, the cold start: ten instances each warm their own cache and start with the same migrations and the same deploy (Day 89), so stagger and make warm-up cheap. Fourth, the observability: instance id in logs and metrics, per-instance latency and error rate, and a check that the balancer's distribution is even. Fifth, shared resources: Redis, downstream APIs and their rate limits see ten times the connections. Finally, a rolling deploy, with readiness gates and connection draining, so that a deploy removes no capacity.
*Follow-up: how do you know ten is the right number?* Measure per-instance capacity under the latency target (Day 92), add headroom for losing one or two instances and for a deploy, and let load, not guesswork, decide; check that the database and Redis can take ten.

**8. [S] After you added a second instance, one of them gets 90% of the traffic. How do you diagnose it?**
Look at the distribution first (per-instance request counts from the balancer, or an `X-Instance` header), then at the layers: the algorithm (IP hash or cookie stickiness with one dominant client or NAT), keep-alive (an L4 balancer or a small upstream connection pool pins long-lived connections to one instance; `cluster` with round robin balances *connections*), health checks (the other instance marked unhealthy, passive checks with a long `fail_timeout`), DNS (name resolved once to one address, a stale upstream), and the platform default (on Windows `cluster` gave all connections to one worker in my test). Fix the cause, then verify by counting requests per instance under load.
*Follow-up: and if the split is even but one instance is slower?* Least connections, outlier detection or ejection, and a look at per-instance CPU and event-loop lag (Day 93): a noisy neighbour or a different memory limit looks exactly like this.

## In a real codebase

This service runs as **one container**, and a few details show what scaling it out would involve. [docker-compose.yaml](../../../../docker-compose.yaml) defines `competitor-analysis-backend` with a fixed `container_name`, which blocks `--scale`, and a separate `competitor-analysis-worker` service for the Temporal worker, so the periodic sync already lives outside the HTTP process; that is the right shape for "run two APIs, one scheduler". [src/app.ts](../../../../src/app.ts) has no `trust proxy`, and `req.ip` is used once, in [diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts) line 34, which records `req.header('x-forwarded-for') ?? req.ip` for the audit: a client-supplied header with a fallback to the proxy's address, fine for an internal log, not for rate limiting. Identity comes from the gateway's `X-USER-INFO` header, not from process memory, so authentication is already instance-independent. The in-process state is the analytics memo: [analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts) caps it at `MAX_WEIGHT = 1_600_000` rows (about 190 MB at its stated 120 bytes per row) per process, and `server.ts` starts [the warm-up](../../../../src/cache-warmup.ts) when the server listens. With N instances each would hold its own cache and warm it, so the database would see N warm-ups after every data change. The design choice that makes this safe: invalidation does not depend on one process, because the **data version is read from the database** (latest AUM date, sync-run stamps, fund, manager and category stamps), so every instance notices a change within the one-second probe, with a six-hour TTL as a backstop for writers outside the version. I read these files and did not run the service; `cluster` is not used anywhere in `src/`.

## Further reading

- Node.js documentation, `cluster` (scheduling policies, `NODE_CLUSTER_SCHED_POLICY`, worker lifecycle): https://nodejs.org/api/cluster.html
- nginx documentation, `ngx_http_upstream_module` (algorithms, `keepalive`, `max_fails`) and `ngx_http_proxy_module` (`proxy_next_upstream`): https://nginx.org/en/docs/http/ngx_http_upstream_module.html
- The Twelve-Factor App, "Processes" and "Concurrency": https://12factor.net/processes

Next: [Day 100: Database under load: pools, replicas, PgBouncer](day-100-database-under-load.md)
