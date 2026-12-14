# Day 88: Docker for Node

**Day 88 · Phase 4: Production quality · Week 13 · Level: Mid**

## Goal

By the end of today you can:

- explain images, containers, layers and the build cache, and order a `Dockerfile` so that a source change does not reinstall dependencies;
- write a **multi-stage** `Dockerfile` for a TypeScript/Prisma service: dependencies, build, production dependencies, a one-shot migration image and a small non-root runtime;
- keep secrets and junk out of the image and out of the build context (`.dockerignore`, build secrets);
- describe a compose file for the whole system (database, cache, one-shot migration, API, worker) with health-gated start-up, and validate it without running it.

## Recall (10 min)

1. (Day 80) Which signal does a container platform send to stop a container, and why does the process need a handler for it?
2. (Day 33) Where do configuration and secrets come from in a twelve-factor service, and what must never be baked into code or an image?
3. (Day 83) What must be true about `keepAliveTimeout` when a load balancer sits in front of the container?

<details>
<summary>Answers</summary>

1. `SIGTERM`, then `SIGKILL` after the grace period. Without a handler Node exits at once and cuts requests; with one it drains and closes cleanly.
2. From the environment (or a secret store) at start-up, validated once. Secrets must never be in the source, the image layers or the build context.
3. It must be longer than the load balancer's idle timeout, or idle connections race with it and produce sporadic `502`s.

</details>

## Concept (25 min)

> **Docker could not build or run anything in this session**: the Docker daemon was not running (only the client and `docker compose` were available). What I did measure: `docker compose config` (it validates and renders a compose file **without** a daemon: interpolation, anchors, the `${VAR:?message}` guard and `depends_on` conditions), and the real dependency footprint of this repository's lock file with and without dev dependencies (`npm ci` in a scratch directory, scripts disabled so no Prisma engine download). The `Dockerfile` below was **not built**: its behaviour, layer-cache claims, image sizes and the Prisma client copy are from documentation and reading and are marked.

> Verify: build the image on your machine before trusting any line of it, in particular the path Prisma writes its generated client to (it depends on the Prisma major version and on the `generator` block's `output`), the `HEALTHCHECK`, and the cache mounts (BuildKit syntax).

### Image, container, layer, cache

- An **image** is a stack of read-only **layers** (each `RUN`, `COPY`, `ADD` creates one) plus metadata (`CMD`, `ENV`, `USER`).
- A **container** is a running process (or a few) started from an image, with a thin writable layer on top, its own network and process namespaces. It is not a virtual machine: it shares the host kernel.
- The **build cache** reuses a layer if its instruction and everything before it are unchanged (for `COPY`, the content of the copied files). **One changed layer invalidates every layer after it.** That single rule drives the order of a `Dockerfile`: put what changes rarely (the lock file, the dependency install) before what changes often (your source).

```dockerfile
# slow: any source change reinstalls all dependencies
COPY . .
RUN npm ci

# fast: dependencies are cached until the lock file changes
COPY package.json package-lock.json ./
RUN npm ci
COPY src ./src
```

### Multi-stage builds

A build needs a compiler and dev dependencies; the running service does not. A multi-stage `Dockerfile` builds in one stage and **copies only the results** into a small final stage, so TypeScript, `eslint`, compilers and the build cache never reach production. The stages of the lab file below:

```text
base      the Node base image and WORKDIR (shared)
deps      npm ci                       (all dependencies; cached until the lock file changes)
build     deps + source -> tsc, prisma generate -> dist/
prod-deps npm ci --omit=dev            (only what runs)
migrate   deps + prisma/ -> `prisma migrate deploy`   (a one-shot job image, not the server)
runtime   base + prod-deps + dist      (what ships; USER node)
```

`docker build --target migrate .` builds only that stage: one `Dockerfile`, several images.

### What the footprint really is (measured on this repository's lock file)

I ran `npm ci` in a scratch directory with this repository's `package.json` and `package-lock.json` (scripts disabled, so no Prisma engine binaries were downloaded):

```text
all dependencies       512 MB   21,638 files   284 top-level packages
--omit=dev             470 MB   19,035 files   213 top-level packages
largest in the production set:
  @temporalio  173 MB     @prisma  77 MB     prisma (the CLI)  51 MB     effect  32 MB     @swc  28 MB     typescript  23 MB
```

Two lessons. `--omit=dev` saved only 42 MB here, because the heavy parts are **production** dependencies (the Temporal SDK with its native core, the Prisma client and CLI) and because `typescript` still appears (it is pulled in by a production dependency). "Prune dev dependencies" is not a size strategy by itself; look at what is actually big (`du -sm node_modules/* | sort -rn | head`). And the Prisma engine binaries, which the install scripts add, come on top of these numbers (not measured).

### Base image: slim, alpine, distroless

| Base | Size idea | Notes |
| --- | --- | --- |
| `node:<v>-bookworm` | large (compilers, tools) | build stages that compile native modules |
| `node:<v>-bookworm-slim` | smaller (Debian, glibc, no build tools) | the default runtime choice; works with native modules built for glibc |
| `node:<v>-alpine` | smallest of the common ones (musl libc) | native modules and engines built for glibc may not run or need special builds; Prisma needs the right engine target |
| distroless | no shell, no package manager | tiny attack surface; harder to debug (no shell in the container); pin carefully |

Pin the **Node version** exactly (`22.20.0`, not `latest` or `22`), because the image is the runtime: tests, CI and production must use the same one. Pinning by digest goes further (immutable), at the cost of manual updates.

### Non-root and file ownership

Containers run as root by default; a vulnerability in your process then has root inside the container. The official Node images include a `node` user: `USER node`. Files copied with `COPY` belong to root unless you say `--chown=node:node`; the process must be able to **read** what it needs, and anything it **writes** (a temp directory, an upload folder) needs a writable path owned by it. Do not run the application as root and fix permission errors by switching back.

### `.dockerignore`: smaller context, no leaked secrets

`docker build .` first sends the **build context** (the directory) to the builder, then applies the `COPY`s. `.dockerignore` decides what is sent. Why it matters:

- **Speed**: `node_modules`, `.git`, `dist`, test output and caches should not be uploaded.
- **Security**: `.env` files and keys must never enter the context; a `COPY . .` would put them in a layer that anyone with the image can read, **even if a later layer deletes them**.
- **Cache hits**: noise in the context (logs, coverage, notes) changes constantly and, with a broad `COPY`, invalidates the cache.

For a secret needed *during* the build (a private registry token), use a build secret (`RUN --mount=type=secret,id=npmrc …`), which is mounted for one instruction and never stored in a layer. `ARG` and `ENV` values **are** stored in the image metadata: never put secrets there.

### `CMD`, signals and PID 1 (a preview of Day 90)

Use the **exec form** (`CMD ["node", "dist/server.js"]`): Node becomes PID 1 and receives `SIGTERM` directly. The shell form (`CMD node dist/server.js`) runs `sh -c`, which may not forward the signal. `npm start` as the command adds `npm` between the platform and your process (`npm` does not reliably forward signals). Day 90 measures these; today, write exec form and call `node` directly.

### One process per container, logs to stdout

A container does one job: the API in one, the worker in another (the same image, a different `command`). Logs go to **stdout/stderr** as JSON (Day 78); the platform collects them. Do not write log files inside the container, and do not run an SSH server or a process manager in it.

### Compose: the whole system on one page

`docker compose config` renders the model without starting anything, and it is the cheapest check there is. I ran it on the lab's compose file below; it resolved the YAML anchor (`&app-env` / `*app-env`, shared by the API and the worker), interpolated `${POSTGRES_PASSWORD}`, and with the variable **unset** it stopped with exit code 1 and `required variable POSTGRES_PASSWORD is missing a value: set POSTGRES_PASSWORD in .env` (the `${VAR:?message}` form) instead of starting a database with an empty password. Without the `:?` guard a missing variable only prints a warning and **defaults to an empty string**, which is how a deployment quietly gets an empty password.

`depends_on` with conditions makes start-up ordered by **health**, not just by container start: `postgres: service_healthy`, `migrate: service_completed_successfully`. A container being "started" says nothing about the database accepting connections.

## Code (20 min)

### The Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
ARG NODE_VERSION=22.20.0

FROM node:${NODE_VERSION}-bookworm-slim AS base
WORKDIR /app

# 1. all dependencies, cached until the lock file changes
FROM base AS deps
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci

# 2. compile TypeScript (and generate the Prisma client)
FROM deps AS build
COPY tsconfig.json ./
COPY prisma ./prisma
COPY src ./src
RUN npx prisma generate && npm run build

# 3. production dependencies only
FROM base AS prod-deps
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev

# 4. one-shot migration image: has the Prisma CLI, never serves traffic
FROM deps AS migrate
COPY prisma ./prisma
USER node
CMD ["npx", "prisma", "migrate", "deploy"]

# 5. runtime: no compiler, no dev dependencies, not root
FROM base AS runtime
ENV NODE_ENV=production
COPY --from=prod-deps --chown=node:node /app/node_modules ./node_modules
COPY --from=build --chown=node:node /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=build --chown=node:node /app/dist ./dist
COPY --chown=node:node package.json ./
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=3 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/health/live').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
CMD ["node", "dist/server.js"]
```

Decisions to be able to defend: a cache mount for npm's cache (BuildKit; speeds repeated installs without keeping the cache in a layer); `migrate` as its own stage with the Prisma CLI (the runtime image has no CLI and cannot alter your schema); `USER node` and `--chown` on every copy; exec-form `CMD`; a `HEALTHCHECK` that uses Node itself (the slim image has no `curl`), calling the **liveness** route of Day 80 (a health check of the container runtime restarts nothing in Kubernetes, but compose and Docker use it for ordering and status); and no `COPY . .` anywhere.

> Verify: copying `node_modules/.prisma` from the build stage assumes the Prisma client is generated there (Prisma versions differ; newer ones can generate to a path you choose). The repository's own Dockerfile solves the same problem differently (see below). Whichever you use, run the image and import the client at start-up to prove it.

### `.dockerignore`

```text
.git
node_modules
dist
coverage
*.log
.env
.env.*
!.env.example
Dockerfile*
compose*.yaml
docs
notes
experiments
.github
```

### `compose.yaml`

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: stockroom
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      POSTGRES_DB: stockroom
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U stockroom -d stockroom"]
      interval: 5s
      timeout: 3s
      retries: 10
    ports: ["5433:5432"]

  redis:
    image: redis:7
    command: ["redis-server", "--appendonly", "yes", "--maxmemory-policy", "noeviction"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

  migrate:
    build: { context: ., target: migrate }
    environment:
      DATABASE_URL: postgresql://stockroom:${POSTGRES_PASSWORD}@postgres:5432/stockroom
    depends_on:
      postgres: { condition: service_healthy }
    restart: "no"

  api:
    build: { context: ., target: runtime }
    environment: &app-env
      NODE_ENV: production
      PORT: "3000"
      DATABASE_URL: postgresql://stockroom:${POSTGRES_PASSWORD}@postgres:5432/stockroom
      REDIS_URL: redis://redis:6379
    ports: ["3000:3000"]
    init: true
    stop_grace_period: 40s
    depends_on:
      migrate: { condition: service_completed_successfully }
      redis: { condition: service_healthy }
    restart: unless-stopped

  worker:
    build: { context: ., target: runtime }
    command: ["node", "dist/worker.js"]
    environment: *app-env
    init: true
    stop_grace_period: 40s
    depends_on:
      migrate: { condition: service_completed_successfully }
      redis: { condition: service_healthy }
    restart: unless-stopped

volumes:
  pgdata:
  redisdata:
```

Why these choices: the password is a required variable, never a literal; Redis runs with persistence and `noeviction` (Day 85: a queue store must not evict keys); the `migrate` service runs once and exits, and the API and worker wait for it (`service_completed_successfully`) so no server starts against an unmigrated schema and **two copies never migrate at once**; the API and worker share one image with a different `command`; both get `init: true` and a grace period longer than the longest job (Day 80/85).

## Build (20 min)

**Goal:** `docker compose up` brings Stockroom up from nothing, migrated, healthy, with a small non-root image.

**Steps**

1. Add the three files above to Stockroom (adapt the Prisma generate step to your version) and a `.env.example` with `POSTGRES_PASSWORD=change-me`, plus the real `.env` (never committed).
2. Run `docker compose config` with and without `POSTGRES_PASSWORD` set; record the error.
3. Build: `docker build --target runtime -t stockroom:dev .`. Record the image size (`docker images`) and the layers (`docker history stockroom:dev`); find the biggest layer and say why.
4. **Cache experiment**: rebuild with no changes (everything cached), then change one line in `src/` and rebuild, then change `package.json` (add and remove a dependency) and rebuild. Record the time of each and which steps were reused. Then temporarily replace the copies with `COPY . .` and repeat the source-change rebuild to see the difference.
5. **Context experiment**: `docker build --progress=plain` prints the context size it sends. Temporarily empty `.dockerignore`, rebuild, and compare the sent size; restore it.
6. **Leak check**: create a throwaway `.env` containing a dummy secret, build, then `docker run --rm stockroom:dev sh -c 'ls -la; grep -r "DUMMY-SECRET" / 2>/dev/null | head -3'` (the slim image has a shell) and confirm the dummy value is absent; then try `docker history --no-trunc` for any `ARG`/`ENV` with a secret.
7. **Non-root check**: `docker run --rm stockroom:dev id -u` is not `0`; try writing to `/app` inside the container and note what happens; list what your service writes at runtime and give each a writable path.
8. `docker compose up -d --build`; `docker compose ps` shows `postgres`, `redis`, `api`, `worker` healthy and `migrate` exited with code 0; `curl localhost:3000/health/ready`.
9. Run the migration twice (`docker compose run --rm migrate`), then change the schema with a new migration and watch only the migration run on the next `up`. Run `docker compose up -d --scale worker=2` and confirm there is still one migration.
10. Write `docs/container.md`: the stage list, why each exists, how to build each target, how secrets reach the container, the image size and where it comes from, and what a new developer runs on day one.

**Acceptance criteria**

```bash
docker compose config -q                              # exits 0 with POSTGRES_PASSWORD set; exits 1 with the "required variable" message without it
docker build --target runtime -t stockroom:dev .      # succeeds; second run is fully cached
docker run --rm stockroom:dev id -u                   # not 0
docker compose up -d --build && docker compose ps     # api, worker, postgres, redis healthy; migrate Exited (0)
curl -s localhost:3000/health/ready | jq -r .status   # ready
git ls-files | grep -E '(^|/)\.env$'                  # nothing: no real .env in git
```

<details>
<summary>Solution notes</summary>

- **Order of `COPY`.** Lock file and manifest first, then config files that change rarely (`tsconfig.json`, `prisma/`), then `src/`. The most volatile input goes last.
- **`npm ci` versus `npm install`.** `npm ci` installs exactly the lock file and fails if it disagrees with `package.json`: reproducible. Never use `npm install` in an image build.
- **Production dependencies in a runtime image.** Anything imported at runtime must be in `dependencies`: a library mistakenly in `devDependencies` works in your build stage and crashes in production. Test the runtime image, not just the build.
- **Native modules.** Packages with binaries must be installed for the platform that runs them (glibc versus musl, CPU architecture). Install them in a stage with the **same base family** as the runtime; do not copy `node_modules` from your laptop.
- **Image tags.** `latest` moves; use immutable tags (a version or a git commit) so a rollback means "run the previous tag". Keep the tag in the deployment manifest.
- **Scanning and SBOM.** Image scanners report known vulnerabilities in the OS packages and the `node_modules` of the image; run one in CI and treat findings like `npm audit` (Day 68): triage by reachability. Not run today.
- **Time zone, locale, CA certificates.** Slim images carry few of these. If your service calls HTTPS endpoints, check that CA certificates exist in the runtime base (the Node image includes them) and set `TZ` only if your code depends on it (prefer UTC, Day 86).
- **Healthcheck versus readiness.** A Docker `HEALTHCHECK` informs Docker and compose; Kubernetes ignores it and uses its own probes (Day 80). Keep both pointing at the same routes.
- **Layers and secrets.** Deleting a file in a later layer does not remove it from the earlier one. A secret copied in and removed is still in the image history.
- **Development compose.** A developer compose file usually mounts source and runs `tsx watch`; do not use it as the production definition. Keep one file for dependencies only (postgres, redis, jaeger) and run the app on the host if that is faster.

</details>

## Pitfalls

- **`COPY . .` before `npm ci`**, so every edit reinstalls everything; or one big stage that ships the compiler and dev dependencies.
- **No `.dockerignore`**: a slow context, and `.env` or keys baked into a layer.
- **Secrets in `ARG`, `ENV` or `RUN` lines** (they live in the image history).
- **Running as root**, or fixing a permission error by switching back to root.
- **`latest` for the base image or for your own tags**; unpinned Node.
- **Shell-form `CMD` or `npm start` as the entrypoint**, so the signal never reaches Node (Day 90).
- **Migrations inside the app's start-up** in every replica, racing each other; or a runtime image that can change your schema.
- **`depends_on` without health conditions**, then "connection refused" at start-up.
- **Missing variables silently becoming empty strings** (use `${VAR:?message}`).
- **Alpine without checking native modules and engines**, or distroless without a debugging plan.
- **Assuming `--omit=dev` makes the image small** without looking at what is large.
- **Never running the image** in CI: a Dockerfile that builds is not one that starts.

## Interview corner

**1. [J] What is the difference between an image and a container?**
An image is a read-only, layered template (filesystem plus metadata); a container is a running instance of it with a writable layer and isolated namespaces, sharing the host kernel.
*Follow-up: is a container a virtual machine?* No: no separate kernel, so it is lighter, and isolation is weaker.

**2. [M] How does Docker's build cache work, and how do you order a `Dockerfile` for it?**
A layer is reused when its instruction and all previous layers (and for `COPY` the file contents) are unchanged; a change invalidates everything after it. Copy the manifest and lock file and install dependencies first, then copy the source.
*Follow-up: why `npm ci`?* Exact, reproducible installs from the lock file.

**3. [M] Why multi-stage builds?**
To build with compilers and dev dependencies and ship only the output: smaller image, smaller attack surface, no build tooling in production, and several targets (such as a migration image) from one file.
*Follow-up: how would you build only the migration image?* `docker build --target migrate .`.

**4. [M] How do you keep secrets out of images?**
Keep them out of the context (`.dockerignore`), out of `ARG`/`ENV`/`RUN`, use BuildKit secret mounts for build-time secrets, and inject runtime secrets from the environment or a secret manager. Deleting a file in a later layer does not remove it from history.
*Follow-up: how would you find out if an image leaked one?* Inspect `docker history --no-trunc` and scan the layers.

**5. [M] Why run as a non-root user, and what does it change in the `Dockerfile`?**
It limits what a compromised process can do inside the container. Use `USER node`, `--chown` on copied files, and give the process writable paths for anything it writes.
*Follow-up: why not just use root in a container?* A container escape or a mounted volume then runs with root privileges.

**6. [M] Why should migrations be a separate one-shot step, not part of the API container's start-up?**
Each replica would run them (races, locks, a failed one blocks a start), the runtime image would need the CLI and schema rights, and a crash-looping server would retry migrations. A one-shot job runs once per deploy, before the servers, and its failure stops the rollout.
*Follow-up: what about backwards compatibility?* Migrations must work with the old and the new code during a rolling deploy (expand/contract, Day 45).

**7. [S] The image is 1.4 GB and builds take 12 minutes. What do you check?**
The base image and whether stages ship build tools; `du` of `node_modules` (which packages are big, are dev dependencies pruned, are native toolchains present); `docker history` for large layers and for `COPY . .`; the build context size and `.dockerignore`; cache order and whether CI persists the cache (cache mounts, registry cache); parallelism of independent stages; unnecessary assets such as test data or local baselines.
*Follow-up: how would you prove it got better?* Record image size, cold and warm build times and the context size before and after.

## In a real codebase

The repository's [Dockerfile](../../../../Dockerfile) is a good worked example, and the lesson's list of decisions can be checked against it. It is a four-stage build (`deps`, `build`, `prod-deps`, `runtime`) with the base image pinned to an exact Node version (a `bookworm` image for building and `bookworm-slim` for running, pulled through a private mirror), `npm ci` against the lock file, the compiled `dist/` copied into a runtime stage with **production dependencies only**, `NODE_ENV=production`, a dedicated system user (`USER app`), exec-form `ENTRYPOINT` and `CMD`, and a comment explaining that signal forwarding is handled by `init: true` in compose rather than a baked-in init binary. The notes in the file show the real-world friction the lesson warned about: Prisma's engines need system OpenSSL libraries that the slim image lacks, so the file copies `libssl` and `libcrypto` from the full image stage rather than ship the whole toolchain, and the Temporal worker bundles workflow code from TypeScript sources at run time, so the workflow `.ts` files are copied next to the compiled output. Those are exactly the cases where "it builds" is not "it starts", and the reason to run the image in CI.

Three things differ from today's lab file, as observations rather than criticism. First, [docker-entrypoint.sh](../../../../docker-entrypoint.sh) runs `npx prisma migrate deploy` before starting the process, so **migrations are part of the server container's start-up** (and the runtime image therefore carries the Prisma CLI, the `prisma` package of about 51 MB in my measurement); the worker service overrides `entrypoint` with `node` in [docker-compose.yaml](../../../../docker-compose.yaml), so only the API container migrates and the two never race, which is a deliberate-looking arrangement but one that depends on a single API replica. Second, the image has no `HEALTHCHECK` and the compose file has no `healthcheck` or `depends_on` (the database is external to this compose file), so start-up ordering is the platform's job. Third, [.dockerignore](../../../../.dockerignore) excludes `node_modules`, `dist`, `.env`, `.env.*`, logs, `.git`, `.vscode` and the Python client, but **not** `.perf-golden` (186 MB in my copy of the repository), `docs` (16 MB) or the editor folders; because the `Dockerfile` copies specific paths, those never reach the image, yet they are sent to the builder as part of the build context on every local build. I did not build the image to measure that cost, so it is an inference from how the context works; adding them to `.dockerignore` is a one-line, low-risk change to propose. No file in this repository was changed.

## Further reading

- Docker documentation, "Best practices for writing Dockerfiles" and "Multi-stage builds": https://docs.docker.com/build/building/best-practices/
- Docker documentation, "Build secrets" and "`.dockerignore` file": https://docs.docker.com/build/building/secrets/
- Docker documentation, Compose file reference (`depends_on`, `healthcheck`, interpolation, `init`): https://docs.docker.com/reference/compose-file/
- Node.js Docker team, "Docker and Node.js best practices": https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md
- Prisma documentation, deploying with Docker and binary targets: https://www.prisma.io/docs/orm/prisma-schema/overview/generators
- OWASP, "Docker Security Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html

Next: [Day 89: deployment and configuration per environment](day-089-deployment.md)
