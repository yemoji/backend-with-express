# Day 33: Configuration

**Day 33 · Phase 1: Express core · Week 5 · Level: Mid**

## Goal

By the end of today you can:

- separate configuration from code according to the twelve-factor rules, and classify settings (plain config, secrets, feature flags);
- write a Zod-validated config loader that fails fast at startup with a complete, safe error message and exposes one typed, immutable object;
- handle secrets correctly: never in git, images or logs; injected at run time; rotatable.

## Recall (10 min)

1. (Yesterday) Which layer owns a transaction boundary, and why?
2. (Two days ago) What makes `z.coerce.number()` unsafe for ids, and what do you use instead?
3. (Nine days ago, Day 24) Why does Express treat a three-parameter function as ordinary middleware and not as an error handler?

<details>
<summary>Answers</summary>

1. The service: it knows the unit of work (an order spans several rows and aggregates); the repository supplies the means to take part in a transaction.
2. It accepts `''` (as 0), `null`, `'1e3'`, `'0x10'` and one-element arrays. Match a canonical string with a regex, then transform to a number.
3. Express identifies error handlers by their declared arity of four; with three parameters the function receives `(req, res, next)` in the wrong positions on normal requests.

</details>

## Concept (25 min)

### What counts as configuration

Configuration is everything that **varies between deployments** of the same code: database URLs, ports, credentials, API endpoints of other services, feature switches, log levels, allowed origins, timeouts. It is *not* code constants that never change (the number of days in a week, the HTTP status for "not found"), and it is not business data (prices, products).

The test is: *could I deploy the exact same build to staging and to production, changing only configuration?* If the answer is no, because of an `if (env === 'production')` in the code, or a hard-coded URL, the configuration has leaked into the code.

### The twelve-factor rules that matter

The twelve-factor app methodology (written for cloud services) says in its third factor: **store config in the environment**. Practical consequences:

1. **One build, many environments.** The artifact (a Docker image) is built once and promoted; only the environment differs. Never rebuild for production.
2. **Strict separation from code.** No config files for each environment committed with secrets; no environment-specific branches.
3. **Environment variables as the interface**: language-agnostic, not accidentally committed, easy for platforms (Docker, Kubernetes, systemd, hosting dashboards) to inject.
4. **No grouping by environment name** (`config.production.js`): that does not scale to many deployments. Each deployment simply has its own set of variables.

Environment variables are strings only, with flat names. A typed, structured config object in your code is built *from* them.

### Fail fast, and all at once

A service with a wrong or missing setting should **refuse to start**, loudly, naming every problem, not run for six hours and fail at the first request that needs the missing value. In a deployment, a failed start fails the health check and blocks the rollout, which is exactly the safety net you want.

The pattern:

```text
process.env  ──►  Zod schema  ──►  typed, frozen `config` object  ──►  imported/injected everywhere
                      │ errors
                      └──►  one readable message listing every problem, exit code 1
```

Rules for the loader:

- **Read `process.env` in exactly one place**, and pass the resulting object around. Business code never touches `process.env` (hidden inputs, untestable).
- **A function with the environment as a parameter** (`loadConfig(env = process.env)`) so tests can call it with any input and assert the result or the error, without mutating global state.
- **Parse into proper types**: numbers, booleans (an explicit `'true'|'false'` enum, never `coerce.boolean`), URLs, lists, enums.
- **Defaults only for harmless settings** (port, log level). **Never default a secret**, and never ship a default that is dangerous in production (`'changeme'` is a secret that everybody knows).
- **Cross-variable rules**: "in production a cookie secret is required", "if `S3_BUCKET` is set then `S3_REGION` is too".
- **Immutability**: `Object.freeze` the result so no module can modify shared configuration at run time.
- **Collect all errors**, print them without echoing secret values, then exit non-zero.

I ran a loader built this way against a set of inputs; the messages came out like this:

```text
defaults              OK  port 3000, trust proxy false
PORT=70000            PORT: must be 1-65535
TRUST_PROXY=true      TRUST_PROXY: TRUST_PROXY=true trusts every client-supplied X-Forwarded-For; use a hop count or an address list
TRUST_PROXY=abc,def   TRUST_PROXY: must be false, a hop count, or a comma list of loopback|linklocal|uniquelocal|IPv4[/mask]
CORS_ORIGINS=not a url  CORS_ORIGINS.0: Invalid url
COOKIE_SECRET=short   COOKIE_SECRET: String must contain at least 32 character(s)
NODE_ENV=production (no secret)  COOKIE_SECRET: required when NODE_ENV=production
PORT=0 LOG_LEVEL=loud ERROR_FORMAT=xml  three lines, one per variable
```

Notice that validating `TRUST_PROXY` turns the silent misconfiguration from Day 17 (`abc,def` accepted and trusting nothing) into a startup failure, and that the dangerous `true` is refused with an explanation.

### `NODE_ENV`

`NODE_ENV` is a convention (`development`, `test`, `production`) that libraries read: Express's default error page shows stacks outside production, many libraries enable caching or skip debug work in production. Set it to `production` in deployed environments. Do **not** use it as the way to select configuration (`config[NODE_ENV]`) or to name environments such as `staging`: `staging` should behave like production (`NODE_ENV=production`) with different variables. If you need a human-readable environment name for logs and dashboards, add a separate `APP_ENV` variable.

### `.env` files

A `.env` file (lines of `KEY=value`) is a convenience for **local development**: Node loads it with `--env-file=.env` (no dotenv package needed). Rules:

- `.env` is in `.gitignore`. **`.env.example`**, with every variable and a safe fake or empty value, is committed and kept in sync with the schema, since it is the documentation of what the service needs.
- In deployed environments variables come from the platform (a secret store, Kubernetes `Secret`/`ConfigMap`, CI), not from a file in the image.
- The `.env` syntax has quirks: `#` starts a comment unless the value is quoted (a password containing `#` is silently truncated: quote it, as this repository's `.env.example` warns), and variables already set in the real environment win over the file.
- A `.env` file with real production secrets on a laptop is a leak waiting to happen. Use separate, low-privilege credentials for development.

### Secrets

A **secret** is configuration whose exposure gives someone access: database passwords, API keys, signing keys, webhook secrets, session secrets, tokens.

| Do | Do not |
| -- | ------ |
| Keep out of git (pre-commit scanning with a secret scanner), out of Docker images, out of logs and error messages | Commit `.env`, bake secrets into images (`ENV PASSWORD=...` in a Dockerfile), print config at startup |
| Inject at run time from a secret manager (cloud provider, Vault) or the platform's secret object | Share one secret across environments or across services |
| Use a different secret per environment and per purpose; grant least privilege | Use secrets as defaults ("dev key" that works in production) |
| Rotate on a schedule and immediately after any suspected leak; design for rotation (accept **current and previous** values for a while: `JWT_SECRET` plus `JWT_SECRET_PREVIOUS`) | Treat rotation as impossible because a restart is needed |
| Compare secrets with `timingSafeEqual` (Day 9); hash stored API keys | Log request headers that carry secrets (Day 27) |

Delivering secrets to a process: as **environment variables** (simplest; visible to child processes, in crash dumps and `/proc/<pid>/environ` for the process owner, so do not spawn untrusted children or print `process.env`) or as **mounted files** (Docker/Kubernetes secrets as files, with the variable holding the path: the `*_FILE` convention, `DATABASE_PASSWORD_FILE=/run/secrets/db_password`), which avoids the exposure of environment variables. Both are widely used; the file form is the stronger default for high-value secrets.

If a secret leaks (committed, logged, pasted into chat): **assume it is compromised**. Rotate it first, then clean the history; removing it from git does not un-leak it.

### Logging configuration safely

It is useful to log the effective configuration at startup (which port, which environment, which log level), and dangerous to log all of it. Build a `describeConfig()` that returns a redacted view: secrets shown as `'[set]'` or `'[unset]'`, URLs with credentials stripped (`postgresql://user:***@host/db`).

### Configuration versus feature flags and dynamic settings

Boot-time configuration is read once and fixed for the life of the process. **Feature flags** and operational tunables (rate-limit levels, kill switches) often must change **without a restart**: they belong in a store you read at run time (a flag service, a database table, Redis) with a cache. Do not stretch environment variables for that. Day 129 covers flags.

## Code

`src/config/env.ts`:

```ts
import { z } from 'zod';

const emptyIsUndefined = <T extends z.ZodTypeAny>(schema: T) => z.preprocess((v) => (v === '' ? undefined : v), schema);
const flag = (fallback: boolean) => z.enum(['true', 'false']).default(fallback ? 'true' : 'false').transform((v) => v === 'true');
const csv = (item: z.ZodTypeAny) =>
  z.string().transform((s) => s.split(',').map((x) => x.trim()).filter(Boolean)).pipe(z.array(item).min(1));

const TRUST_NAMES = /^(loopback|linklocal|uniquelocal)$/;
const IPV4_CIDR = /^\d{1,3}(\.\d{1,3}){3}(\/\d{1,2})?$/;

const trustProxy = z.string().default('false').transform((raw, ctx): boolean | number | string[] => {
  if (raw === 'false') return false;
  if (raw === 'true') {
    ctx.addIssue({ code: 'custom', message: 'true trusts every client-supplied X-Forwarded-For; use a hop count or an address list' });
    return z.NEVER;
  }
  if (/^\d+$/.test(raw)) return Number(raw);
  const parts = raw.split(',').map((p) => p.trim());
  if (!parts.every((p) => TRUST_NAMES.test(p) || IPV4_CIDR.test(p))) {
    ctx.addIssue({ code: 'custom', message: 'must be false, a hop count, or a comma list of loopback|linklocal|uniquelocal|IPv4[/mask]' });
    return z.NEVER;
  }
  return parts;
});

export const envSchema = z.object({
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),
  PORT: z.string().regex(/^\d+$/, 'must be an integer').transform(Number).refine((n) => n >= 1 && n <= 65535, 'must be 1-65535').default('3000'),
  LOG_LEVEL: z.enum(['fatal', 'error', 'warn', 'info', 'debug', 'trace', 'silent']).default('info'),
  TRUST_PROXY: trustProxy,
  TRUST_INCOMING_REQUEST_ID: flag(false),
  CORS_ORIGINS: csv(z.string().url()).default('http://localhost:5173'),
  COMPRESSION_THRESHOLD: z.string().regex(/^\d+$/).transform(Number).default('1024'),
  REQUEST_TIMEOUT_MS: z.string().regex(/^\d+$/).transform(Number).default('10000'),
  COOKIE_SECRET: emptyIsUndefined(z.string().min(32).optional()),
  ADMIN_KEY: emptyIsUndefined(z.string().min(16).optional()),
  ERROR_FORMAT: z.enum(['envelope', 'problem']).default('envelope'),
  DATA_FILE: z.string().min(1).default('data/products.json'),
});

export type Env = z.infer<typeof envSchema>;

export class ConfigError extends Error {
  constructor(readonly problems: string[]) {
    super(`Invalid configuration:\n  - ${problems.join('\n  - ')}`);
    this.name = 'ConfigError';
  }
}

export function loadConfig(env: NodeJS.ProcessEnv = process.env): Readonly<Env> {
  const result = envSchema.safeParse(env);
  if (!result.success) {
    throw new ConfigError(result.error.issues.map((i) => `${i.path.join('.')}: ${i.message}`));
  }
  const cfg = result.data;
  const problems: string[] = [];
  if (cfg.NODE_ENV === 'production' && cfg.COOKIE_SECRET === undefined) problems.push('COOKIE_SECRET: required when NODE_ENV=production');
  if (problems.length > 0) throw new ConfigError(problems);
  return Object.freeze(cfg);
}

/** A copy that is safe to log: secrets are replaced by their presence. */
export function describeConfig(cfg: Readonly<Env>): Record<string, unknown> {
  const secrets = new Set(['COOKIE_SECRET', 'ADMIN_KEY']);
  return Object.fromEntries(Object.entries(cfg).map(([k, v]) => [k, secrets.has(k) ? (v === undefined ? '[unset]' : '[set]') : v]));
}
```

(Zod enums echo the rejected value in their message: fine for `LOG_LEVEL`, never use an enum or literal for a secret-bearing variable.)

`src/server.ts` startup:

```ts
import { ConfigError, describeConfig, loadConfig } from './config/env.js';

let config;
try {
  config = loadConfig();
} catch (err) {
  console.error(err instanceof ConfigError ? err.message : err);   // no logger yet: the config creates it
  process.exit(1);                                                    // fail fast, before listening
}
const logger = createLogger(config.LOG_LEVEL);
logger.info({ config: describeConfig(config) }, 'configuration loaded');
```

```bash
PORT=abc npm run dev
# Invalid configuration:
#   - PORT: must be an integer
echo "exit: $?"                   # 1
TRUST_PROXY=true npm run dev      # refuses with the explanation
COOKIE_SECRET=short npm run dev   # COOKIE_SECRET: String must contain at least 32 character(s)  (the value itself is not printed)
```

## Build (20 min)

**Goal:** put all Stockroom configuration behind one validated, typed, frozen, documented object.

**Steps**

1. Replace `src/config.ts` with `src/config/env.ts` (above); adapt the existing `PORT`, `TRUST_PROXY`, `TRUST_INCOMING_REQUEST_ID`, `CORS_ORIGINS`, `COOKIE_SECRET`, `COMPRESSION_THRESHOLD`, `ADMIN_KEY`, `ERROR_FORMAT`, `DATA_FILE`, `LOG_LEVEL` and `REQUEST_TIMEOUT_MS` usages to the new names. Delete every other `process.env` read: `grep -rn "process.env" src` must find only `src/config/env.ts`.
2. Make `createApp` and the container take config values as parameters (a `Config` object), not import a global.
3. Add `describeConfig` and log it once at startup through the pino logger.
4. Update `.env.example` with every variable, grouped and commented, with fake or empty values. Write `scripts/env-example-check.mjs`: load `envSchema`, take its keys, parse `.env.example` (including commented-out optional keys like `# COOKIE_SECRET=`), and fail if a key is missing in either direction.
5. Add a unit test script `scripts/config.test.mjs` (using `loadConfig(env)` with explicit objects, no global state) for: defaults; each invalid case in the table above (`PORT=abc`, `70000`, `TRUST_PROXY=true`, `abc,def`, bad origin, short secret, production without secret); all errors are reported together; the result is frozen; `describeConfig` never contains secret values.
6. Add a `*_FILE` convention for the one secret you have: if `COOKIE_SECRET_FILE` is set, read the secret from that file at startup (synchronously, once) and treat it as `COOKIE_SECRET`; reject both being set. Document it in `.env.example`.
7. Run `npm run dev` with deliberately broken values and record the output in `notes/day-033.md`.

**Acceptance criteria**

```bash
grep -rn "process.env" src | grep -v "src/config/env.ts" | wc -l              # 0
PORT=abc npm run dev; echo "exit: $?"                                         # message names PORT; exit: 1
PORT=0 LOG_LEVEL=loud ERROR_FORMAT=xml npm run dev                            # all three problems in one message
TRUST_PROXY=true npm run dev                                                  # refused with the explanation
NODE_ENV=production npm run dev                                               # refused: COOKIE_SECRET required
COOKIE_SECRET=tooshort npm run dev 2>&1 | grep -c tooshort                       # 0: the message names the variable, never its value
npm run dev 2>&1 | head -n 3 | grep -c 'COOKIE_SECRET'                         # the startup log shows COOKIE_SECRET as [set] or [unset], never a value
node scripts/env-example-check.mjs                                            # .env.example matches the schema
npx tsx scripts/config.test.mjs                                               # all assertions pass
```


<details>
<summary>Solution</summary>

`scripts/config.test.mjs`:

```js
import assert from 'node:assert/strict';
import { ConfigError, describeConfig, loadConfig } from '../src/config/env.ts';

const bad = (env) => { try { loadConfig(env); } catch (e) { return e; } assert.fail('expected a ConfigError'); };

const defaults = loadConfig({});
assert.equal(defaults.PORT, 3000);
assert.equal(defaults.TRUST_PROXY, false);
assert.deepEqual(defaults.CORS_ORIGINS, ['http://localhost:5173']);
assert.ok(Object.isFrozen(defaults));

assert.match(bad({ PORT: 'abc' }).message, /PORT: must be an integer/);
assert.match(bad({ PORT: '70000' }).message, /PORT: must be 1-65535/);
assert.match(bad({ TRUST_PROXY: 'true' }).message, /trusts every client-supplied/);
assert.match(bad({ TRUST_PROXY: 'abc,def' }).message, /TRUST_PROXY/);
assert.deepEqual(loadConfig({ TRUST_PROXY: 'loopback, 10.0.0.0/8' }).TRUST_PROXY, ['loopback', '10.0.0.0/8']);
assert.equal(loadConfig({ TRUST_PROXY: '1' }).TRUST_PROXY, 1);
assert.match(bad({ CORS_ORIGINS: 'not a url' }).message, /CORS_ORIGINS/);
assert.match(bad({ COOKIE_SECRET: 'short' }).message, /COOKIE_SECRET/);
assert.match(bad({ NODE_ENV: 'production' }).message, /COOKIE_SECRET: required/);

const many = bad({ PORT: '0', LOG_LEVEL: 'loud', ERROR_FORMAT: 'xml' });
assert.ok(many instanceof ConfigError && many.problems.length === 3, 'all problems reported together');

const secret = 'x'.repeat(40);
const cfg = loadConfig({ COOKIE_SECRET: secret, ADMIN_KEY: 'a'.repeat(20) });
const described = JSON.stringify(describeConfig(cfg));
assert.ok(!described.includes(secret) && !described.includes('a'.repeat(20)));
assert.match(described, /\[set\]/);
console.log('config: all assertions passed');
```

`*_FILE` support, before parsing:

```ts
import { readFileSync } from 'node:fs';

export function withFileSecrets(env: NodeJS.ProcessEnv): NodeJS.ProcessEnv {
  const out = { ...env };
  for (const key of ['COOKIE_SECRET', 'ADMIN_KEY']) {
    const file = env[`${key}_FILE`];
    if (file === undefined || file === '') continue;
    if (env[key] !== undefined && env[key] !== '') throw new ConfigError([`${key} and ${key}_FILE are both set`]);
    out[key] = readFileSync(file, 'utf8').trim();
  }
  return out;
}
// loadConfig(withFileSecrets(process.env))
```

A sync read at startup is fine (Day 11): nothing else is waiting. `.env.example` check:

```js
import { readFileSync } from 'node:fs';
import { envSchema } from '../src/config/env.ts';

const schemaKeys = new Set(Object.keys(envSchema.shape));
const exampleKeys = new Set(
  readFileSync('.env.example', 'utf8').split('\n').map((l) => /^#?\s*([A-Z][A-Z0-9_]*)=/.exec(l)?.[1]).filter(Boolean).filter((k) => !k.endsWith('_FILE')),
);
const missing = [...schemaKeys].filter((k) => !exampleKeys.has(k));
const extra = [...exampleKeys].filter((k) => !schemaKeys.has(k));
if (missing.length || extra.length) {
  if (missing.length) console.error('in the schema but not in .env.example:', missing.join(', '));
  if (extra.length) console.error('in .env.example but not in the schema:', extra.join(', '));
  process.exit(1);
}
console.log(`.env.example OK: ${schemaKeys.size} variables`);
```

</details>

## Pitfalls

- **`process.env.X` scattered through the code.** Untyped strings, duplicated defaults, untestable.
- **Defaults for secrets** or defaults that are unsafe in production.
- **Late failure.** Missing config discovered at the first request that needs it, hours after deployment.
- **Secrets in git** (committed `.env`, a test fixture with a real key), in images, in logs, in error messages, in CI output.
- **`coerce.boolean` and `parseInt` shortcuts** on env values: `'false'` becomes true; `PORT=abc` becomes `NaN` and listens on a random port or crashes oddly.
- **`NODE_ENV` as a config selector** (`config[NODE_ENV]`) and as the name of every environment.
- **`#` in `.env` values** silently truncating a password. Quote them.
- **A `.env.example` that has drifted** from the schema. New developers fight a startup failure for an hour.
- **Logging `process.env` or the full config** at startup.
- **No rotation story.** A secret that cannot be replaced without downtime is never replaced.
- **Sharing one database credential** between the app, migrations and humans. Use separate roles (Day 89).
- **Restart-only tunables.** Operational switches (kill switches, limits) that need a deploy to change.

## Interview corner

**1. [J] How should an application get its configuration?**
From the environment, validated once at startup into a typed object: the same build runs in every environment and only the variables differ. Secrets are injected at run time and never committed. Local development can use a git-ignored `.env` file with a committed `.env.example`.
*Follow-up: why validate at startup?* A bad configuration should stop the service from starting (and fail the deployment's health check) instead of failing later on a request.

**2. [J] What is wrong with `if (process.env.NODE_ENV === 'production')` all over the code?**
It scatters configuration decisions through business code, makes behavior differ between environments in ways tests do not cover, and hides what the service actually needs. Put the decision in config values (a flag or a URL) read from one module.
*Follow-up: what should `NODE_ENV` control?* Library behavior (Express error pages, caching); set it to `production` in every deployed environment.

**3. [J] How do you keep secrets out of a repository?**
`.gitignore` for `.env`, a committed `.env.example` with fake values, a secret scanner in pre-commit and CI, secrets injected by the platform at run time, and never baking them into images. If one is ever committed, rotate it immediately: removing it from history does not make it secret again.
*Follow-up: where do production secrets live?* In a secret manager or the orchestrator's secret store, with access control and audit.

**4. [M] Environment variables or mounted secret files: which and why?**
Both are used. Environment variables are simplest and universal, but are visible to child processes, in crash dumps and via `/proc` to the same user, and are easily printed by mistake. Mounted files (with the variable holding the path, the `*_FILE` convention) avoid those exposures and support rotation by replacing the file. For high-value secrets I prefer files or a direct secret-manager client; for non-secret settings, environment variables.
*Follow-up: how do you rotate without downtime?* Support two valid values at once (current and previous) for a window, deploy the new one, then retire the old.

**5. [M] How do you structure and test configuration code?**
A pure function `loadConfig(env)` that takes the environment as an argument, validates it with a schema, applies cross-field rules, returns a frozen typed object and throws one error listing all problems. Tests call it with explicit objects (valid, each invalid case, defaults) with no global state. The rest of the application receives config as a parameter instead of importing a global.
*Follow-up: why pass config down rather than import it?* Tests and multiple instances in one process can use different values, and dependencies become visible.

**6. [M] What belongs in boot-time config and what in dynamic config?**
Boot-time: things fixed for the life of a process (ports, credentials, URLs, pool sizes). Dynamic: values operators must change live (feature flags, rate-limit thresholds, kill switches, per-tenant settings), stored in a flag service or database with caching and audit. Using env vars for the second kind forces redeploys for operational changes.
*Follow-up: what are the risks of dynamic config?* Untested combinations, no review trail, and cache staleness, so changes are audited, validated and observable.

**7. [S] Design configuration management for 20 services across dev, staging and production, with secrets and rotation.**
A schema per service validated at boot (shared library), values supplied by the platform from a single source of truth (templated manifests in git for non-secrets, a secret manager for secrets with per-service identities and least privilege), automatic injection (mounted files or short-lived tokens), rotation by scheduled jobs with dual-valid windows, drift detection between declared and running config, audit logs of reads and changes, no secrets in CI logs, scanning for leaks, and a documented break-glass procedure. Config changes go through code review like code and are rolled out gradually.
*Follow-up: how do you prevent a bad value from taking down every service at once?* Staged rollout (canary, one environment at a time), validation in CI against each service's schema, and boot-time failure that the orchestrator catches before shifting traffic.

**8. [S] A secret was committed to a public repository 20 minutes ago. What do you do?**
Treat it as compromised: revoke or rotate it immediately at the provider (the single most important step), check provider and application logs for use of the credential since the commit, replace it in all environments, then remove it from the repository and history (rewrite and force-push, ask for cache purges on forks and mirrors where possible) knowing that this only reduces future exposure, notify the security owner and affected parties per policy, and add controls that would have prevented it (pre-commit and CI scanners, push protection, narrower credential scopes). Write a short post-incident review.
*Follow-up: why rotate first and clean second?* Automated scanners harvest public commits within minutes; cleaning history does nothing about copies already taken.

## In a real codebase

[src/config/env.ts](../../../../src/config/env.ts) is this lesson's design in one file. It declares a Zod `envSchema` (`NODE_ENV` as an enum with a default, `PORT` as `z.coerce.number().int().positive().default(3000)`, required `DATABASE_URL`, `MDH_GRPC_API_KEY`, Temporal settings, and optional values wrapped in `z.preprocess` so that an empty string means "unset"), runs `envSchema.safeParse(process.env)` once, and on failure prints the `fieldErrors` and calls `process.exit(1)` before the server starts: fail fast. It then exports a single typed `config` object grouped by concern (`config.mdhGrpc.address`, `config.seba.url`, `config.temporal.taskQueue`, …) declared `as const`, so the rest of the code reads `config`, never `process.env` (the CLAUDE.md rule "read `process.env` exactly once"). Secrets are required where needed (`MDH_GRPC_API_KEY`) or optional and disable a feature when absent (`DIAGNOSTICS_API_KEY`: empty means the endpoints are off, with a 16-character minimum), which is the "disabled, not default-open" pattern. The `.env` file is loaded by Node via `--env-file=.env` in the `dev` and `start` scripts, and `.env.example` documents every variable with a note that `SEBA_PASSWORD` must be quoted when it contains `#` because `node --env-file` treats the rest as a comment. Differences from the lesson's loader: it throws nothing testable (the validation runs at import time and exits, so a test cannot call it with a custom environment: a `loadConfig(env)` function would fix that), it prints `flatten().fieldErrors` (messages only, fine), and `config` is `as const` (compile-time readonly) rather than `Object.freeze`d at run time. One value is deliberately not configuration: `seba.allowInvalidTls` is hard-coded to `true` with a comment explaining why, which is the honest alternative to hiding a risky temporary decision in an environment variable.

## Further reading

- The Twelve-Factor App, III. Config: https://12factor.net/config
- Node.js docs, `--env-file`: https://nodejs.org/api/cli.html#--env-fileconfig
- OWASP Secrets Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
