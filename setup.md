# Setup: toolchain and lab environment

Do this once, before Day 1. It takes about 45 minutes, most of it downloads. Everything here is reused for all 147 days.

## 1. What you need

| Tool | Version | Used for |
| ---- | ------- | -------- |
| Node.js | 22 LTS or newer (`22.x`) | Everything |
| npm | ships with Node | Package manager (the course uses npm everywhere) |
| Docker Desktop (or Docker Engine) | current | PostgreSQL, Redis, later RabbitMQ, nginx, the app image |
| curl | 7.x/8.x | Talking to your server by hand |
| Git | current | The lab repo (local only, no remote needed) |
| A terminal | Git Bash, WSL, macOS/Linux shell | See the Windows note below |
| An editor | VS Code or any | TypeScript support |

Check your versions:

```bash
node -v        # v22.x.x or newer
npm -v
docker --version
docker compose version
curl --version
git --version
```

Node 22 is the baseline of the whole course. If your version is older, install a newer one with the official installer from nodejs.org or a version manager (`fnm`, `nvm`, `nvm-windows`).

## 2. A note for Windows users

Every command in the lessons is written for a POSIX shell (bash/zsh). On Windows, use **Git Bash** or **WSL**. Two things break in plain PowerShell:

1. `curl` is an alias for `Invoke-WebRequest`, which has different flags. If you must use PowerShell, call `curl.exe` explicitly.
2. Quoting JSON in `-d '{"a":1}'` is different in PowerShell and `cmd`. In Git Bash and WSL the lessons' commands work as written.

Paths: the lessons say `~/express-lab/stockroom`. On Windows with Git Bash that is `/c/Users/<you>/express-lab/stockroom`. Keep the lab **outside** any work repository, and avoid paths with spaces.

## 3. Create the lab folder

```bash
mkdir -p ~/express-lab/stockroom
cd ~/express-lab/stockroom
git init
```

This folder is your lab project, called **Stockroom** (spec in [lab/README.md](lab/README.md)). It is a separate repository from this one. Commit to it as often as you like. Never commit anywhere else because of this course.

## 4. PostgreSQL and Redis with Docker

You will use Postgres from Week 6 and Redis from Week 8, but start them now so you can check they work.

Create `~/express-lab/stockroom/compose.yaml`:

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: stockroom
      POSTGRES_PASSWORD: stockroom
      POSTGRES_DB: stockroom
    ports:
      - "5433:5432"          # host 5433 so it does not collide with a Postgres you may already run
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U stockroom -d stockroom"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7
    ports:
      - "6380:6379"          # host 6380 for the same reason
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

Start and check them:

```bash
docker compose up -d
docker compose ps                                  # both "healthy" after a few seconds
docker compose exec postgres psql -U stockroom -d stockroom -c "select version();"
docker compose exec redis redis-cli ping           # PONG
```

Expected: a PostgreSQL 17 version string and `PONG`.

Useful commands you will use all course long:

```bash
docker compose logs -f postgres       # follow logs
docker compose stop                   # stop, keep data
docker compose down                   # remove containers, keep the volume
docker compose down -v                # remove containers AND data (a clean slate)
docker compose exec postgres psql -U stockroom -d stockroom     # open an SQL shell
```

Connection strings (used from Week 7):

```text
DATABASE_URL=postgresql://stockroom:stockroom@localhost:5433/stockroom
REDIS_URL=redis://localhost:6380
```

These are throwaway local credentials for the lab only. In the lessons, real secrets are never written into files you commit.

## 5. A first TypeScript file

You will set up the project properly on Day 6. For now, prove the toolchain works:

```bash
cd ~/express-lab/stockroom
mkdir -p scratch && cd scratch
npm init -y
npm install --save-dev tsx typescript @types/node
```

Create `hello.ts`:

```ts
const now: Date = new Date();
console.log(`Node ${process.version} says hello at ${now.toISOString()}`);
```

Run it:

```bash
npx tsx hello.ts
```

Expected output (the version and time differ):

```text
Node v22.20.0 says hello at 2026-12-10T08:00:00.000Z
```

`tsx` runs TypeScript directly, with no build step. It does **not** type-check; `tsc --noEmit` does. You will learn both on Day 6.

## 6. Talking to servers: curl cheat sheet

You will use these every day.

```bash
curl http://localhost:3000/health                          # GET, body only
curl -i http://localhost:3000/health                       # include response headers
curl -v http://localhost:3000/health                       # verbose: request AND response headers, connection info
curl -s http://localhost:3000/products | head              # silent: no progress meter
curl -X POST http://localhost:3000/products \
  -H 'Content-Type: application/json' \
  -d '{"sku":"A-1","name":"Bolt","priceMinor":125}'        # JSON body
curl -o /dev/null -s -w '%{http_code} %{time_total}s\n' http://localhost:3000/health   # only status + timing
curl -H 'Authorization: Bearer <token>' http://localhost:3000/me
```

`-i` shows headers with the body; `-v` shows the whole conversation and is the main tool of Day 1.

## 7. Optional but useful

- `jq` for reading JSON in the terminal (`curl -s ... | jq .`).
- `psql` installed locally (otherwise use `docker compose exec postgres psql`).
- `redis-cli` locally (otherwise `docker compose exec redis redis-cli`).
- `autocannon` for load testing from Week 14: `npx autocannon`, no install needed.

## 8. Troubleshooting

| Symptom | Cause | Fix |
| ------- | ----- | --- |
| `docker compose up` says port is allocated | Another service uses 5433 or 6380 | Change the left side of the port mapping |
| `docker: command not found` in Git Bash | Docker Desktop not running or not on PATH | Start Docker Desktop, reopen the terminal |
| `EADDRINUSE: address already in use :::3000` | A previous server process is still running | Find it (`lsof -i :3000`, or Task Manager on Windows) and stop it, or use another port |
| `curl` prints `Invoke-WebRequest` errors | You are in PowerShell | Use `curl.exe`, or Git Bash |
| `Cannot find module` after `tsx file.ts` | Missing `npm install` in that folder | Run `npm install` where `package.json` is |
| psql: `connection refused` | Container not healthy yet | `docker compose ps`, wait for "healthy" |

When all four checks pass (`node -v` is 22+, the two containers are healthy, `tsx hello.ts` prints, `curl --version` works), you are ready for [Day 1](phase-0-runtime/week-01/day-001-how-a-request-travels.md).
