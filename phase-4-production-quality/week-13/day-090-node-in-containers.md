# Day 90: Node in containers: PID 1, signals and memory

**Day 90 · Phase 4: Production quality · Week 13 · Level: Senior**

## Goal

By the end of today you can:

- explain why a Node process running as **PID 1** behaves differently with signals and orphaned children, and how `init: true`, exec-form commands and an `exec` in the entrypoint script fix it;
- read the three ways a container's memory ends (V8 heap limit, cgroup OOM kill, your own limit), the exit codes they leave, and set limits so that the **diagnosable** one happens first;
- size `--max-old-space-size` from a container memory limit and say what the heap flag does **not** bound;
- measure the memory of a Node process in pieces (RSS, heap, external, arrayBuffers) and recognise garbage-collection pressure.

## Recall (10 min)

1. (Day 80) What is the order of events in a graceful shutdown, and what is the hard deadline for?
2. (Day 88) Why is the exec form of `CMD` preferred, and what runs between the platform and Node if you write `npm start`?
3. (Day 81) Which default metrics describe the memory and the event loop of a Node process?

<details>
<summary>Answers</summary>

1. Readiness off, drain, stop accepting, finish in-flight work, close consumers and pools, exit 0; the deadline forces exit 1 so a stuck request cannot keep the container alive until the platform's `SIGKILL`.
2. The exec form makes Node the process that receives signals directly; with `npm start` there is `npm` (and possibly a shell) in between, and signals may not be forwarded.
3. `process_resident_memory_bytes`, `nodejs_heap_size_used_bytes` / `nodejs_heap_size_total_bytes`, `nodejs_external_memory_bytes`, and `nodejs_eventloop_lag_*`.

</details>

## Concept (25 min)

> Run today on Node 22.20 on **Windows**, which matters: Windows has neither POSIX signals nor cgroups, so **nothing about PID 1, `SIGTERM` delivery, cgroup limits or the container OOM killer was executed**; those parts come from documentation and are marked. What I measured, and what does not depend on Linux: V8 heap limits and their flags, the V8 out-of-memory crash (output and exit code), the heap snapshot written near the limit, memory outside the heap (Buffers), the resident memory of idle processes, garbage-collection time under a tight limit, and a cgroup-limit reader tested against fake files. The compose file and the signal-check script were validated with `docker compose config` and `bash -n` only (no Docker daemon).

> Verify: everything under "PID 1 and signals", "cgroup limits" and the `docker stop` expectations. The docker-based check below must be run on Linux (or Docker Desktop's Linux VM) before you trust it.

### PID 1 is special

In a container the main process has **PID 1** in its own PID namespace, and on Linux PID 1 is treated differently by the kernel in two ways that matter:

1. **Signals without a handler are ignored.** For an ordinary process, `SIGTERM` with no handler terminates it. For PID 1 the kernel does **not** apply that default action: a `SIGTERM` that the process has not explicitly handled does nothing. So a container whose Node process has no `SIGTERM` handler does not stop on `docker stop`; it waits out the grace period (10 seconds by default) and is then killed with `SIGKILL`, which shows up as **exit code 137** and a slow deploy. (This is the case behind the Day 80 sentence "without a handler Node exits at once": that is true for a process that is *not* PID 1.)
2. **Orphans are re-parented to PID 1, which must reap them.** A process that spawns children (a shell script, `child_process`, a tool) and whose children outlive their parent leaves **zombies** unless PID 1 calls `wait`. Node does not reap arbitrary children it never spawned.

A tiny **init** process fixes both: it runs as PID 1, forwards signals to your process and reaps zombies. Docker's `--init` and compose's `init: true` insert one (`tini`). Alternatives are baking an init into the image, or making sure your own PID 1 handles signals (a Node process with a `SIGTERM` handler, as in Day 80, passes point 1; point 2 only matters if you spawn processes).

### The command chain: who receives the signal

```text
CMD ["node", "dist/server.js"]              node is the container's main process (or tini's child with init)
CMD node dist/server.js                     /bin/sh -c "node dist/server.js": the shell is PID 1; it may not forward signals
CMD ["npm", "start"]                        npm in between; signal forwarding is not something to rely on
ENTRYPOINT ["./entrypoint.sh"] + CMD [...]  the script is PID 1 unless it ends with  exec "$@"
```

The last line is the common one: an entrypoint script that does setup and then **`exec "$@"`** replaces the shell with the real command, so Node takes the script's place. A script that runs `node dist/server.js` without `exec` leaves the shell as PID 1 with Node as its child. The repository's entrypoint ends with `exec "$@"`, which is correct (see below).

The script `signal-check.sh` below tests it from outside: start the container, `docker stop`, and require **exit code 0 in well under the grace period**. Exit code **137** (128 + 9, `SIGKILL`) after about 10 seconds is the signature of a signal that never reached Node; **143** (128 + 15) means the process died of `SIGTERM` without graceful handling.

### How a container's memory ends

| What happens | Who does it | Evidence | Can your code react? |
| --- | --- | --- | --- |
| **V8 heap limit reached** | V8, inside the process | `FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory`, a "Last few GCs" block, exit code **134** | No (measured below) |
| **cgroup memory limit exceeded** | the Linux kernel's OOM killer | **no message from Node**; exit code **137**; `docker inspect` shows `OOMKilled: true` | No (`SIGKILL` cannot be caught) |
| **Your own limit** (restart at N MB, shed load) | your code or the supervisor | a log line you wrote | Yes |

I forced the first on this machine with a loop that keeps allocating live arrays under `--max-old-space-size=64`:

```text
<--- Last few GCs --->
 47 ms: Mark-Compact 60.5 (94.2) -> 60.5 (94.0) MB ... allocation failure; scavenge might not succeed
 52 ms: Mark-Compact 63.6 (97.1) -> 63.6 (97.1) MB ... allocation failure; scavenge might not succeed
FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory
exit code: 134
```

The `process.on('exit')` handler I registered **did not run** and the `try/catch` around the loop caught nothing: a V8 out-of-memory is an abort, not an exception. With `--heapsnapshot-near-heap-limit=1` the run still ended with exit code 134 but first **wrote a heap snapshot** (a 5 MB file for a 64 MB heap; open it in Chrome DevTools to see what is retaining memory).

**The principle that follows: make V8's limit hit before the kernel's.** If the container limit is below what V8 is allowed (`--max-old-space-size` too high, or left at its default, which depends on the machine's memory: **4,144 MB** on this 40 GB machine), the kernel kills the process with no explanation. If V8's limit is below the container limit, you get the `FATAL ERROR` text with the last GCs (and optionally a snapshot) in the logs, which is a diagnosable failure.

> Verify: how the default heap limit is derived inside a container (recent Node and V8 versions take the cgroup limit into account; `process.constrainedMemory()` returns it on Linux and returned `0` here, where there is none). Print `v8.getHeapStatistics().heap_size_limit` **inside** your container and do not assume.

### What the heap flag does not bound (measured)

`--max-old-space-size` limits V8's old generation. A Node process also holds **native memory, `Buffer`s and `ArrayBuffer`s outside the heap**, thread stacks, the compiled code, and libraries. With a 64 MB heap limit I allocated twelve 50 MB Buffers:

```text
after 600 MB of Buffers: rss 628 MB, heapUsed 3 MB, heapTotal 6 MB, external 601 MB, arrayBuffers 600 MB    (exit 0, no error)
```

The limit did not stop it, and resident memory (`rss`) was 628 MB. Uploads, response bodies read into Buffers, compression, crypto and native modules (the Prisma query engine and the Temporal core are native: Day 88) all live outside the heap limit. **A container memory limit must cover heap + external + native + headroom**, so the heap limit is a *share* of it.

Other numbers from this machine for orientation: an idle bare `node` process had about **30 MB** of RSS, and one that had loaded Express, pino and prom-client (with the default metrics) about **51 MB**; setting `--max-old-space-size=128` gave `heap_size_limit` of **176 MB** (the flag sets the old space; the limit V8 reports also includes the young generation); and `NODE_OPTIONS=--max-old-space-size=128` had the same effect as the command-line flag, which is how you set it in an image.

### Sizing the heap from the container limit

A rule of thumb, not a law: leave `max(96 MB, 25%)` of the container for everything that is not the JS heap.

```text
container 256 MB -> --max-old-space-size=160     container 1024 MB -> 768
container 512 MB -> 384                          container 2048 MB -> 1536
```

Refine it by measurement (Day 92 load test, steady state): watch `process_resident_memory_bytes` and `nodejs_external_memory_bytes`. If external memory is large (uploads, Buffers, compression), the heap share must shrink.

### Garbage collection under a tight limit (measured, one data point)

With a live set of about 104 MB and a churn of six million short-lived objects:

```text
--max-old-space-size    GCs    time in GC      share of the run
130 MB (tight)           58      65 ms            44%
150 MB                   42      32 ms            22%
200 MB / 512 MB / 2 GB   40-42   26-35 ms         19-23%
```

A limit barely above the live set roughly **doubled the share of time spent collecting** (44% against about 22%): the engine works harder and pauses more as it nears the limit, before it ever crashes. Tight limits show up first as **latency**, not as errors; watch `nodejs_gc_duration_seconds` (Day 81) next to the event-loop lag. This is one short run on one machine; the point is the direction, not the figures.

### Memory in this repository's world: bounded caches

Heap use is mostly *your data structures*. Two rules: every in-process cache needs a **bound** (entries or weight) and a **TTL**, and everything cached must be counted in the container budget. An unbounded `Map` used as a cache is a slow leak with an excuse.

### CPU limits and the event loop

A container CPU limit (a quota) throttles a process that tries to use more: the event loop simply gets less time, so latency rises while CPU graphs sit at the limit. `os.availableParallelism()` printed 16 here; in a container Node reads the processor count the OS reports (the affinity mask), **not** the CPU quota (documentation; not run here), so code that sizes a worker pool from it can over-provision. Size thread pools and `Worker` counts from configuration, and remember libuv's thread pool has 4 threads by default (`UV_THREADPOOL_SIZE`), shared by file system calls, DNS lookups and crypto.

### Reading the limit from inside the process

`process.constrainedMemory()` exists on Node 22 (it returned `0` on Windows), and the cgroup files are the other source (`/sys/fs/cgroup/memory.max` on cgroup v2, `memory/memory.limit_in_bytes` on v1). A small reader with the file access injected (tested here with fake file contents) is below; use it to log the effective budget at start-up and to export a gauge so a dashboard can show *RSS ÷ limit*.

## Code (20 min)

### Memory budget helper

```ts
// src/lib/memory-budget.ts: how much memory may this process use, and how much of it may the JS heap take?
import { readFileSync } from 'node:fs';

export type ReadText = (path: string) => string | undefined;
const defaultRead: ReadText = (p) => { try { return readFileSync(p, 'utf8'); } catch { return undefined; } };

/** Bytes the container may use, or undefined when there is no limit (or the files do not exist, e.g. on Windows/macOS). */
export function cgroupMemoryLimit(read: ReadText = defaultRead): number | undefined {
  const v2 = read('/sys/fs/cgroup/memory.max')?.trim();                      // cgroup v2: a number or "max"
  if (v2 !== undefined) return v2 === 'max' ? undefined : parseLimit(v2);
  const v1 = read('/sys/fs/cgroup/memory/memory.limit_in_bytes')?.trim();    // cgroup v1: a huge number means "unlimited"
  return v1 === undefined ? undefined : parseLimit(v1);
}

function parseLimit(text: string): number | undefined {
  const n = Number(text);
  return Number.isFinite(n) && n > 0 && n < 2 ** 52 ? n : undefined;        // v1 reports ~9.2e18 for "no limit"
}

/**
 * Suggest --max-old-space-size (in MB) for a container limit. The JS heap is only part of what the process uses
 * (native code, Buffers, thread stacks, the code itself), so leave headroom: the heap gets a share, never all of it.
 */
export function suggestOldSpaceMB(containerLimitBytes: number): number {
  const limitMB = containerLimitBytes / 1048576;
  const reserveMB = Math.max(96, limitMB * 0.25);          // at least 96 MB for everything that is not the heap
  return Math.max(64, Math.floor(limitMB - reserveMB));
}
```

Tested with fake files: v2 `536870912` → 512 MiB, v2 `max` → no limit, v1 `1073741824` → 1 GiB, v1 `9223372036854771712` (the "unlimited" value) → no limit, no files → no limit.

### Compose: limits and hardening

```yaml
services:
  api:
    image: stockroom:dev
    init: true                       # tini as PID 1: forwards signals, reaps zombies
    stop_grace_period: 40s
    mem_limit: 512m                  # the cgroup limit: the kernel kills the process above this (exit 137, OOMKilled true)
    memswap_limit: 512m              # no swap beyond the limit
    cpus: 1.0
    pids_limit: 200
    read_only: true                  # the image filesystem is read-only: writes go to declared volumes only
    tmpfs:
      - /tmp:size=64m
    environment:
      NODE_OPTIONS: --max-old-space-size=384 --heapsnapshot-near-heap-limit=1
    command: ["node", "dist/server.js"]
```

`docker compose config` rendered `mem_limit: "536870912"`, `memswap_limit` equal to it (no swap beyond the limit), `init: true`, `cpus: 1`, `pids_limit: 200`, `read_only: true`, the `tmpfs` and the `NODE_OPTIONS`. Three cautions: a **read-only** root filesystem means the process must write only to declared volumes or `tmpfs` (point heap snapshots, uploads and temp files there: a snapshot written near the limit to a read-only `/app` simply fails); taking a snapshot of a nearly full heap needs memory itself and can push the container over its limit (the `Verify` note applies: test it, and consider enabling the flag only while investigating); and `stop_grace_period` is the platform's wait before `SIGKILL`, to be set above your drain plus your longest job (Days 80, 85).

### The signal check

```bash
#!/usr/bin/env bash
# scripts/signal-check.sh <image>: does `docker stop` end the service quickly and with exit code 0?
# Needs Docker and a POSIX shell. Expected: stop time well under the 10 s default grace period, exit code 0.
set -euo pipefail
IMAGE="${1:?usage: scripts/signal-check.sh <image>}"
NAME="signal-check-$$"
trap 'docker rm -f "$NAME" >/dev/null 2>&1 || true' EXIT

docker run -d --name "$NAME" --init -e PORT=3000 -p 3999:3000 "$IMAGE" >/dev/null
for _ in $(seq 1 60); do curl -fsS http://localhost:3999/health/live >/dev/null 2>&1 && break; sleep 0.5; done

echo "PID 1 inside the container: $(docker exec "$NAME" cat /proc/1/cmdline | tr '\0' ' ')"
echo "node's parent process:      $(docker exec "$NAME" sh -c 'cat /proc/$(pgrep -o node)/stat | cut -d" " -f4')"

start=$(date +%s.%N)
docker stop "$NAME" >/dev/null                       # SIGTERM, then SIGKILL after the grace period (10 s by default)
elapsed=$(echo "$(date +%s.%N) - $start" | bc)
code=$(docker inspect -f '{{.State.ExitCode}}' "$NAME")
oom=$(docker inspect -f '{{.State.OOMKilled}}' "$NAME")
echo "stop took ${elapsed}s, exit code ${code}, OOMKilled ${oom}"

if [ "$code" = "0" ] && awk "BEGIN{exit !($elapsed < 8)}"; then echo "PASS"; else echo "FAIL: exit code 137 and ~10 s means SIGTERM never reached Node"; exit 1; fi
```

## Build (20 min)

**Goal:** the Stockroom containers stop quickly and cleanly, die informatively when they run out of memory, and their memory budget is written down.

**Steps**

1. Make sure the entrypoint (if you have one) ends with `exec "$@"`, the `CMD` is exec form, and compose has `init: true`. Run `scripts/signal-check.sh stockroom:dev` (Linux or Docker Desktop's Linux engine). Record the PID 1 line, the stop time and the exit code.
2. **Break it on purpose** and record the numbers: (a) remove the `SIGTERM` handler from `server.ts` and run without `--init`; (b) change `CMD` to the shell form; (c) change it to `npm start`. For each, run the check and write down stop time and exit code (expect 137 and ~10 s where the signal never arrives). Restore.
3. Write a test-only route `POST /v1/debug/leak?mb=` (only when `NODE_ENV=test`, behind the manager role) that retains `mb` megabytes of objects, and another that retains the same amount in `Buffer`s.
4. Run the container twice with `mem_limit: 512m`: once with `NODE_OPTIONS=--max-old-space-size=384` and once with `--max-old-space-size=2048`. Leak with the object route until it dies. Record exit code, `OOMKilled`, and what the last log lines say. Explain which failure was diagnosable and why.
5. Repeat with the Buffer route under the 384 MB heap setting: does V8 stop it? What kills it? (Compare with the 600 MB Buffer experiment above.)
6. Add `scripts/memory-budget.ts` (the helper above), log `{ limitMB, heapLimitMB, suggestedOldSpaceMB }` at start-up, and export two gauges (`process_memory_limit_bytes`, and the existing RSS) so a dashboard can show the ratio. Write the alert: RSS above 85% of the limit for ten minutes.
7. Run a load test (Day 92 preview: `autocannon -c 50 -d 60`) against the container and record steady-state RSS, `heapUsed`, `external`; use them to justify the heap/limit split in `docs/container.md`. Run it again at 70% of your memory limit and watch `nodejs_gc_duration_seconds`.
8. Enable `--heapsnapshot-near-heap-limit=1` in a staging-like run with a writable `tmpfs` directory, reproduce the leak, and open the snapshot in Chrome DevTools; write what the largest retainer was.
9. Decide CPU: set `cpus: 1.0`, load test, and compare p99 and event-loop lag with no limit. Read `os.availableParallelism()` inside the container and note it.
10. Write `docs/container.md` additions: signal handling (who is PID 1, exec forms), memory budget table (container limit, heap share, expected external, cache bounds), the exit codes you now know (0, 134, 137, 143) and what each means in an incident.

**Acceptance criteria**

```bash
bash scripts/signal-check.sh stockroom:dev                 # PASS: stop under 8 s, exit code 0
docker compose -f compose.yaml -f compose.limits.yaml up -d && docker inspect -f '{{.HostConfig.Memory}} {{.HostConfig.Init}}' $(docker compose ps -q api)   # 536870912 true
docker exec "$(docker compose ps -q api)" node -e "console.log(require('v8').getHeapStatistics().heap_size_limit/1048576|0)"   # about 384 + the young generation
# leak experiment with the heap below the container limit: logs end with "FATAL ERROR: Reached heap limit", exit 134, OOMKilled false
npm test                                                   # memory-budget tests pass
```

<details>
<summary>Solution notes</summary>

- **Why PID 1 ignores `SIGTERM`.** The kernel protects PID 1 in a namespace from signals it has not asked to handle, so that a stray signal cannot kill the namespace's init. A process that installs a handler (`process.on('SIGTERM', …)`) receives it. That is why Day 80's handler matters twice: it is the graceful path *and* it is what makes `docker stop` work at all when Node is PID 1 without an init.
- **`tini` and exec.** With `init: true`, tini is PID 1 and your `exec`'d Node process is its child; tini forwards `SIGTERM`/`SIGINT` and reaps zombies. If your entrypoint script does not `exec`, the chain is tini, then the shell, then Node, and the shell may not pass the signal on.
- **`docker stop` timing.** The default grace period is 10 seconds; compose's `stop_grace_period` overrides it; Kubernetes uses `terminationGracePeriodSeconds` (30 s by default). The drain, the longest job and cleanup must fit inside.
- **Exit codes.** 0 clean; 1 your own forced exit or an uncaught error; 134 V8 abort (out of memory, with the message); 137 `SIGKILL` (cgroup OOM kill, or the grace period expired); 143 `SIGTERM` without graceful handling. Read `docker inspect`'s `OOMKilled` to separate 137 causes.
- **Why a leak may look like an OOM kill without a V8 message.** When a process grows through external memory (Buffers, native), V8's heap limit never triggers and the kernel kills it. Look at RSS versus heap in the metrics before the death.
- **Swap.** With `memswap_limit` equal to `mem_limit` a container cannot swap; a process that would have swapped is killed instead, which is usually what you want for latency.
- **Node's `--max-semi-space-size`.** Young-generation size affects GC frequency for allocation-heavy services; raising it can reduce GC cost at the price of memory. Not measured here; tune only against a load test.
- **Worker threads** have their own heap limits (`resourceLimits`); the container limit still covers the sum.
- **Do not catch your way out.** `process.on('uncaughtException')` cannot rescue an out-of-memory abort; the right response is a bounded cache, a fix for the leak, and a supervisor that restarts the process.
- **Multiple processes per container.** If you run several Node processes (cluster) in one container they share the limit; one process per container with several replicas is simpler to size and to reason about.
- **Windows hosts.** On Windows you cannot reproduce PID 1 behaviour natively; use Docker Desktop's Linux engine or WSL for the signal check.

</details>

## Pitfalls

- **Node as PID 1 without a `SIGTERM` handler and without `--init`**: every stop waits for `SIGKILL`; every deploy is slow and cuts requests.
- **Shell-form `CMD`, `npm start`, or an entrypoint script without `exec`**: the signal stops at the wrong process.
- **No container memory limit**, so one leak takes the host; or a limit with **V8's limit left above it**, so the kernel kills the process with no explanation.
- **Setting `--max-old-space-size` equal to the container limit**: no room for external memory, native code and stacks.
- **Assuming the heap flag bounds RSS** while buffering uploads, exports or compression in memory.
- **Unbounded in-process caches** and `Map`s that grow with traffic or time.
- **Catching "out of memory"**: it cannot be caught; relying on `uncaughtException` to survive a leak.
- **A read-only filesystem with no writable path** for temp files and snapshots; or a snapshot flag that pushes a nearly full process over the limit.
- **Sizing worker pools from `availableParallelism()`** inside a CPU-limited container.
- **Reading a memory graph as "heap"**: always split RSS into heap, external and the rest.
- **Not alerting on `OOMKilled` and restart counts**; a crash loop that looks like normal restarts.

## Interview corner

**1. [J] What is PID 1 in a container and why does it matter for Node?**
The first process of the container's PID namespace. The kernel does not apply default signal actions to it, so unhandled `SIGTERM` is ignored and `docker stop` waits for `SIGKILL`; it must also reap orphaned children. Use an init (`--init`/tini) and/or handle signals in Node.
*Follow-up: how do you spot the problem?* Stop takes about 10 seconds and exits with code 137.

**2. [M] Why `exec "$@"` at the end of an entrypoint script?**
It replaces the shell with the command, so the real process receives the signals instead of the shell staying as PID 1 and holding the child.
*Follow-up: and `CMD node server.js` versus `CMD ["node", "server.js"]`?* The shell form wraps the command in `sh -c`; the exec form runs it directly.

**3. [M] A container exits with code 137. What are the possible causes?**
`SIGKILL`: the kernel's OOM killer (check `OOMKilled`), or the platform killing it after the grace period because it ignored `SIGTERM`. Look at memory trends and at how long the stop took.
*Follow-up: and 134?* A V8 abort, most often out of memory ("Reached heap limit"), logged with the last GCs.

**4. [M] How do you set Node's memory for a 512 MB container?**
Set `--max-old-space-size` (via `NODE_OPTIONS`) to a share of the container limit, leaving room for external memory, native code and stacks (for 512 MB about 384 MB with a 25% reserve), and verify by measuring RSS under load. The V8 limit should be lower than the container limit so a leak ends with a diagnosable V8 error, not a silent kill.
*Follow-up: what does the flag not control?* Buffers, native modules and thread stacks.

**5. [M] What happens in Node when it runs out of heap, and can you handle it?**
V8 aborts the process after printing "Reached heap limit Allocation failed" and the last GCs; exit code 134 on the platforms I ran. It is not an exception, and `exit` handlers do not run. Prevent it with bounds and fix leaks; use `--heapsnapshot-near-heap-limit` to capture evidence.
*Follow-up: why is a tight heap limit bad before it crashes?* Garbage collection takes a growing share of time (about 44% against 22% in my run), raising latency.

**6. [M] How do you tell a heap leak from a native/Buffer leak?**
Split memory: `heapUsed` versus `external`/`arrayBuffers` versus total RSS. A growing heap points at retained JS objects (snapshots show them); growing external or RSS with a flat heap points at Buffers or native code. A V8 limit never triggers in the second case.
*Follow-up: which metrics would you chart?* `process_resident_memory_bytes`, `nodejs_heap_size_used_bytes`, `nodejs_external_memory_bytes`, GC duration.

**7. [S] Pods are restarted every few hours with no errors in the logs. Investigate.**
Check the termination reason and exit code (`OOMKilled`, 137), compare RSS to the limit over time, split RSS into heap/external, look for unbounded caches, large buffered bodies or exports, native modules, and connection or listener leaks; check whether V8's limit exceeds the container limit; reproduce under load with the heap flag below the limit to get a snapshot; bound the cache or stream the data; then set alerts on RSS ÷ limit.
*Follow-up: how do you prevent a recurrence?* Memory budgets in the design, bounded caches, streaming for large payloads, load tests with memory graphs, and an alert before the limit.

## In a real codebase

The signal handling here is mostly **right already**. [Dockerfile](../../../../Dockerfile) ends with an exec-form `ENTRYPOINT ["./docker-entrypoint.sh"]` and `CMD ["node", "dist/server.js"]`; [docker-entrypoint.sh](../../../../docker-entrypoint.sh) runs `npx prisma migrate deploy` and then `exec "$@"`, so Node replaces the shell; and the Dockerfile's own comment explains that PID 1 and zombie reaping are left to the runtime, which [docker-compose.yaml](../../../../docker-compose.yaml) provides with `init: true` on both services. The worker overrides the entrypoint with `node` directly. So the chain is `tini` → `node`, as in the lesson. One gap to note: the migration step runs **before** the `exec`, in the shell, so a `SIGTERM` arriving during a long migration reaches a shell that is running `npx`; that is acceptable for a short migration and worth knowing for a long one. And [src/server.ts](../../../../src/server.ts) installs `SIGINT`/`SIGTERM` handlers (Day 80), which is what makes the process stop on a signal at all when it is the init's child; I did not run any of it on Linux.

On memory, a search of `Dockerfile`, the compose file, `package.json` and `src/` finds **no `--max-old-space-size`, no `NODE_OPTIONS` and no container memory limit**. Two facts from `CLAUDE.md` and the code make that worth a decision. The service keeps heavy loads **in process** on purpose (the analytics memo, [analytics-cache.ts](../../../../src/modules/analytics-core/analytics-cache.ts)): the file documents its own bound, `MAX_WEIGHT = 1_600_000` rows at about 120 bytes each, "about three 730-day entries (~65 MB each)", i.e. roughly 190 MB of evictable entries, plus **pinned** entries (the shared fund series) that do not count against that weight, a six-hour TTL, and a warm-up that loads the default requests at start. That is a well-reasoned bound, and it also means this service's steady-state heap is in the hundreds of megabytes by design, so a container limit and a heap limit chosen without measurement would either waste memory or kill the process. The second fact is that Prisma and the Temporal core are native components whose memory sits **outside** the JS heap (Day 88). The practical proposal is the lesson's one: measure RSS, heap and external under the warm-up and a normal load, set a container limit with headroom, set `--max-old-space-size` below it, and alert on RSS ÷ limit. No change was made to the repository.

## Further reading

- Node.js documentation, CLI options `--max-old-space-size`, `--heapsnapshot-near-heap-limit`, and `process.constrainedMemory()`: https://nodejs.org/api/cli.html#--max-old-space-sizesize-in-mib
- Docker documentation, "Run your app in production: resource constraints" (memory, CPU, OOM behaviour) and `docker run --init`: https://docs.docker.com/engine/containers/resource_constraints/
- Linux man page `pid_namespaces(7)` (the init process of a namespace and signals) and `signal(7)`: https://man7.org/linux/man-pages/man7/pid_namespaces.7.html
- `tini` project README (why a container needs an init): https://github.com/krallin/tini
- Node.js Docker team, "Handling Kernel Signals": https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md#handling-kernel-signals
- Kubernetes documentation, "Pod lifecycle: termination" and "Resource management for pods and containers": https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination

Next: [Day 91: review and Lab 11](day-091-review-lab-11.md)
