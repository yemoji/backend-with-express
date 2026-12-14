# Day 68: SSRF, path traversal, uploads, secrets and the supply chain

**Day 68 · Phase 3: Authentication and security · Week 10 · Level: Mid**

## Goal

By the end of today you can:

- explain **SSRF** and write a URL fetcher that cannot be aimed at internal addresses, including the traps (redirects, odd IP spellings, DNS rebinding);
- serve and store files without **path traversal**, and accept **uploads** safely (size, type by content, server-chosen names);
- keep **secrets** out of code, logs and responses, and finish the mass-assignment story from Days 31 and 62;
- read an `npm audit` report, decide what to do about it, and reduce **supply-chain** risk.

## Recall (10 min)

1. (Day 65) Why must a user-controlled file name never reach a shell command line, and what do you use instead of `exec`?
2. (Day 62) What is mass assignment, and which Zod method turns it from "silently dropped" into a `422`?
3. (Day 33) When should a missing required environment variable stop the process, and what must the error message avoid?

<details>
<summary>Answers</summary>

1. The shell interprets metacharacters in it, so input becomes commands; use `execFile`/`spawn` with an argument array and no shell (and validate the name).
2. Copying request fields straight into a model so the caller sets fields they should not (`role`, `price`). `.strict()` on the input schema rejects unknown keys with `422`.
3. At startup, before listening (fail fast). The message may name the variable but must never print secret values.

</details>

## Concept (25 min)

> Measured today (Node 22.20 on Windows, Express 5.3, `pino` 10, `pino-http` 11, Zod 3.25.76): URL parsing quirks, a `BlockList`-based SSRF guard against local test servers and a fake resolver, path handling with `node:path` and `res.sendFile`, a raw-body image upload with signature sniffing, log redaction, a real `npm audit` run on my scratch project, and the memory behaviour of Zod arrays. **Not run:** symlink escape (creating symlinks needs elevated rights on this Windows machine, so that test was skipped), `npm audit signatures` (the download failed in my environment), cloud metadata services (no cloud host), and any antivirus scanner.

### SSRF: when your server makes the request

**Server-side request forgery** happens when the server fetches a URL that the attacker influences: an image-by-URL feature, a webhook target, a link preview, an import-from-URL, a PDF renderer. The attacker aims the server at things only the server can reach:

- cloud **metadata services** (`http://169.254.169.254/…` returns instance credentials on AWS-style platforms, which is how many large breaches happened);
- internal services with no authentication because "the network is private" (databases, Redis, admin panels, the `localhost:9229` inspector);
- the loopback interface, or other tenants' hosts;
- non-HTTP schemes: `file:///etc/passwd`, `gopher://` against Redis.

Even when the response is never shown to the attacker (*blind* SSRF), side effects (a `GET` that triggers an action) and timing (port scanning) leak information.

**Why a denylist of strings does not work.** I parsed hostile spellings with the WHATWG `URL` class:

| Input | `new URL(…).hostname` |
| --- | --- |
| `http://2130706433/` | `127.0.0.1` |
| `http://0x7f.1/`, `http://127.1/`, `http://0177.0.0.1/` | `127.0.0.1` |
| `http://[::ffff:127.0.0.1]/` | `[::ffff:7f00:1]` |
| `http://user@127.0.0.1:80@evil.test/` | `evil.test` (the userinfo trick: the host is what the parser says) |
| `http://127.0.0.1.nip.io/` | `127.0.0.1.nip.io`: **an ordinary hostname that resolves to 127.0.0.1** |

Two lessons: (1) `URL` normalizes numeric tricks, so check the **parsed** host, never the raw string; (2) a hostname can point anywhere, so checking the text of the URL is not enough: you must check the **IP address the connection will use**.

**The defense, in layers** (each one needed):

1. **Allowlist if you can.** If only three partner domains are ever needed, accept only those hosts (exact match on the parsed hostname) and stop reading here.
2. **Scheme and port allowlist**: `https:` (and `http:` if you must), ports 443/80.
3. **No credentials in the URL**; no redirects followed blindly: **re-validate every hop** (a public URL can `302` to `http://169.254.169.254/`).
4. **Resolve the name and check every address** against a deny list: loopback `127.0.0.0/8`, `::1`; private `10/8`, `172.16/12`, `192.168/16`, `fc00::/7`; link-local `169.254/16`, `fe80::/10`; carrier-grade NAT `100.64/10`; `0.0.0.0/8`; multicast and reserved ranges; IPv4-mapped IPv6 (`::ffff:a.b.c.d`). Node's `net.BlockList` does this, including the mapped form: `check('::ffff:7f00:1', 'ipv6')` returned `true`. Refuse if **any** returned address is internal.
5. **Connect to the address you checked.** The classic bypass is **DNS rebinding**: the attacker's DNS server answers a public address for your check and an internal one for the real connection (TTL 0). If you validate with one lookup and then call `fetch(url)` (which resolves again), the second answer wins. I simulated this with a resolver that flips its answer: the "validate, then fetch" approach validated `127.0.0.1` and would have connected to `10.0.0.5`. The fix is to do the check **inside the lookup that the socket uses** (the `lookup` option of `http.request`): one lookup, checked at connect time, nothing to race. In my test the whole request performed exactly one lookup and the internal server received zero hits.
6. **Limit the damage**: a short timeout, a maximum response size, an allowlist of response content types, no response body returned to the user unless it is the thing you meant to fetch, and an egress firewall or proxy that blocks internal ranges at the network level. Network controls are the strongest layer; code checks are the second.
7. **Metadata hardening** on the platform side (token-required metadata endpoints such as IMDSv2 on AWS) reduces the prize, and should be on regardless.

My guarded fetcher, tested against local servers and a fake resolver, gave these results:

| Case | Result |
| --- | --- |
| public host serving a PNG | fetched (8 bytes) |
| `file:///etc/passwd`, `gopher://…` | blocked (scheme) |
| `http://user:pw@…` | blocked (credentials) |
| literal `10.0.0.5`, `169.254.169.254`, the decimal spelling `167772165` | blocked (address) |
| hostname resolving to `10.0.0.5`; hostname with one public and one internal A record | blocked (resolved address) |
| public URL that redirects to a hostname resolving internal | blocked at the second hop |
| redirect loop | blocked (too many redirects) |
| port outside the allowlist; `text/html` response; 3 MB response against a 1 MB cap | blocked (port / content type / size) |
| rebinding resolver (public, then internal) | one lookup, public address used, 0 internal hits |

### Path traversal

If a path is built from user input, `../` walks out of the intended directory: `GET /files?name=../../.env`. Measured on Windows (separator `\`) with a temporary uploads folder:

| Input | `path.join(base, input)` | Check with `resolve` + prefix |
| --- | --- | --- |
| `a.png` | inside | allowed |
| `../outside-secret.txt` | **outside** (reading it returned `TOP SECRET`) | rejected |
| `..\outside-secret.txt` | **outside** (backslash works on Windows only) | rejected |
| `/etc/passwd` | `base\etc\passwd` (`join` does not treat it as absolute) but `path.resolve(base, '/etc/passwd')` **would** escape | rejected |
| `a.png\0.txt` (NUL byte) | `fs.readFile` throws `ERR_INVALID_ARG_VALUE` | rejected up front |

The safe pattern: **resolve first, then check the prefix**:

```ts
const full = path.resolve(base, name);
if (!full.startsWith(base + path.sep)) throw new NotFoundError();       // base itself is an absolute, normalized path
```

Better: **do not use client-supplied names at all.** Store files under server-generated ids (a UUID) with the original name kept only as metadata in the database; look files up by id. When you must serve by name, `res.sendFile(name, { root: base, dotfiles: 'deny' })` does the check for you: in my run `a.png` returned `200`, while `..%2foutside-secret.txt`, `%2e%2e/outside-secret.txt` and `.env` all returned `403 Forbidden`. For static assets `express.static(dir, { dotfiles: 'ignore', index: false })` has the same protection; never mount a directory that contains anything private (source, `.env`, uploads that should be authorized) as static.

Two more traps: **symlinks** (the lexical check passes but `realpath` points elsewhere: resolve with `fs.realpath` and re-check; I could not run this experiment on this machine), and **encodings** (decode once, then validate; double-decoding reintroduces `../`). Windows also has reserved names (`CON`, `NUL`) and alternate data streams (`file.txt:stream`): if you run on Windows, prefer id-based storage.

> On the machine where I wrote this, a local security tool reset TCP connections whose request path contained strings such as `..%2F..%2Fboot.ini` before my server saw them (Day 65). Test traversal logic as **unit tests of the path function**, and treat WAF or endpoint-security blocking as a bonus layer, not as the test.

### File uploads

An upload is untrusted bytes with untrusted metadata. The risks and the rules:

| Risk | Rule |
| --- | --- |
| Disk or memory exhaustion | enforce a **size limit while reading** (`express.raw({ limit })`, or the multipart library's `limits`); limit the number of files; stream to storage rather than buffering large files |
| Executable content served back to browsers (stored XSS) | **detect the type from the bytes** (magic numbers), allow a short list, store **outside** any served directory or on object storage, serve with `X-Content-Type-Options: nosniff` and a fixed `Content-Type`, and `Content-Disposition: attachment` where possible |
| The client's file name | never use it for the path; generate `uuid.ext` where `ext` comes from the *detected* type; keep the original name only as display metadata (escaped) |
| Lying `Content-Type` | ignore the header for decisions; it is attacker-controlled |
| Images carrying other payloads (polyglots, SVG with scripts, huge pixel dimensions) | **re-encode** images with an image library (this strips metadata and payloads) and cap dimensions; treat SVG as active content and do not accept it unless you sanitize |
| Malware | scan with an antivirus service for user-to-user sharing; quarantine until scanned |
| Overwrites | never write to a path derived from user data; use exclusive creation (`flag: 'wx'`) |

I tested a raw-body image endpoint (`PUT /v1/products/:id/image`, `express.raw({ type: () => true, limit: '1mb' })`) with a signature check for PNG, JPEG and WebP:

| Upload | Result |
| --- | --- |
| real PNG, `Content-Type: image/png` | `201`, saved as `<uuid>.png` |
| real PNG, `Content-Type: text/html` (a lying header) | `201`: the **bytes** decide |
| HTML text sent as `image/png` | `415` |
| SVG with a `<script>` | `415` |
| 8-byte PNG header followed by `<script>…` (a *polyglot*) | `201`, **accepted**: signature sniffing proves what the file *starts with*, not that it is safe; serve with `nosniff`, a fixed type and a separate origin, or re-encode |
| 2 MB body against a `1mb` limit | `413` |

Multipart (`multipart/form-data`) uploads need a parser: Day 87 uses `multer` (built on `busboy`); today I use a raw body to keep the dependency list short. The rules are the same: limits on file size, count and field size; stream to a temp file; validate; move.

### Mass assignment and excessive exposure (the loop closes)

Day 62 introduced property-level authorization. The code rules, repeated because they are the same bug as injection (`req.body` reaching a place where it means something):

- **Input**: a strict Zod schema per route; never `prisma.user.update({ data: req.body })`; separate schemas for create and update; fields like `role`, `isActive`, `priceMinor` on admin-only schemas.
- **Output**: a response mapper (`toPublicUser`) that names each field; never return ORM rows (they contain hashes, internal ids, soft-delete flags).
- **Test**: for each write route, a test that sends `role: 'admin'` (and `id`, `createdAt`, `passwordHash`) and expects `422` or no effect.

### Secrets

Secrets (database URLs, signing keys, API keys, webhook secrets) are the most valuable strings in the system.

- **Never in the repository**, including old commits (a deleted secret is still in git history: **rotate** it). Keep `.env` in `.gitignore` and commit `.env.example` with fake values. Run a secret scanner (Gitleaks, TruffleHog, GitHub secret scanning with push protection) as a pre-commit hook or in CI.
- **Never in logs, errors or responses.** Redact known paths in the logger. Measured with `pino`: with `redact: { paths: ['req.headers.authorization', 'req.headers.cookie', '*.password', 'body.refreshToken', 'config.DATABASE_URL'], censor: '[REDACTED]' }` those fields became `[REDACTED]`, but a secret inside a **free-text message** (`'token is Bearer abc.def.ghi'`) was **not** touched. Redaction works on paths, so log structured fields, not strings with secrets inside.
- **`pino-http` logs request headers by default.** In my run with `pino-http` 11 and no redaction, the log line contained the full `Authorization`, `Cookie` and `X-User-Info` values; with `redact` paths for those three they were `[REDACTED]`. Always configure it.
- **Validated at startup, typed, read once** (`config`, Day 33). Different secrets per environment; least privilege per secret (a read-only database URL for reporting).
- **Rotation**: design for it (two active keys, key ids `kid`, Day 59) and practise it.
- **Storage**: environment injected by the platform or a secret manager (cloud secret manager, Vault, Kubernetes secrets with encryption at rest), not baked into images (Day 88). Containers: do not put secrets in `ENV` instructions or build args (they stay in image layers).
- **Constant-time comparison** for secrets you check (Day 57), and **hash** stored API keys and tokens (Days 60 and 62).

### Dependencies and the supply chain

Your service is mostly other people's code. My scratch project with 12 direct dependencies had **122 installed packages** and a lockfile with 126 entries; two packages (`argon2`, `bcrypt`) run **install-time scripts** (`node-gyp-build`), which execute arbitrary code on `npm install`. Risks: a known vulnerability in a dependency, a malicious new version (account takeover of a maintainer), a typosquatted name, a compromised build script, and abandoned packages.

**`npm audit`** compares your lockfile against the advisory database. I ran it on the scratch project and it reported this **real** finding (the date of my run is the date this course was written):

```text
zod  <4.6.6
Severity: high
Zod can exhaust memory while validating oversized constrained collections - https://github.com/advisories/GHSA-mrhx-c7xc-m3w5
fix available via `npm audit fix --force`
Will install zod@4.6.7, which is a breaking change
```

This is useful as a case study because it concerns this course's own validator (the course and the repository use Zod 3). I read the advisory (published 2026-10-01, affects Zod up to 4.6.5, first patched version 4.6.6) and reproduced the behaviour on Zod 3.25.76: an array whose every element fails validation produces **one issue object per element**, and a length constraint does not stop it:

| Schema | Elements sent | Issues created | Time | Heap growth | Body size as JSON |
| --- | --- | --- | --- | --- | --- |
| `z.array(z.string())` | 50,000 | 50,000 | 29 ms | +13 MB | 100 kB |
| `z.array(z.string()).max(100)` | 50,000 | 50,001 | 26 ms | +12 MB | 100 kB |
| `z.array(z.string())` | 1,000,000 | 1,000,000 | 484 ms | **+250 MB** | 2 MB |
| `z.array(z.string()).max(100)` | 1,000,000 | 1,000,001 | 463 ms | **+250 MB** | 2 MB |

So in Zod 3 the `.max()` check does not protect: the **body-size limit** (Day 67) is what bounds the damage. With the `100kb` default, an attacker can make one request cost about 13 MB and 30 ms, which is survivable; with a `5mb` import route, one request can cost hundreds of megabytes. Practical response: (1) keep body limits small and raise them only on routes that need it; (2) for routes that accept large arrays, check `Array.isArray(body.items) && body.items.length > MAX` **before** calling Zod and answer `422`; (3) plan the move to a patched Zod (the fix is in Zod 4, a major version with API changes, see Day 31's note) and re-run `npm audit`; (4) record the decision in the findings list with the mitigation. This is exactly what the audit process is for: not "make the number zero at any cost", but know, mitigate, and decide.

> Verify: whether a patched Zod 3.x release exists by the time you read this (`npm view zod versions`, and the advisory page). The advisory text, versions and dates above are as I read them on the day of writing.

How to run audits sensibly:

| Command | What it does |
| --- | --- |
| `npm audit` | report against the lockfile; exit code 1 if any vulnerability |
| `npm audit --audit-level=high` | exit code 1 only for high or critical (my run: exit 1 with the high Zod finding; with `--audit-level=critical`: exit 0) |
| `npm audit --omit=dev` | only production dependencies |
| `npm audit fix` | applies non-breaking updates; `--force` allows major bumps: read the changelog first |
| `npm audit signatures` | verifies registry signatures and provenance attestations (my run failed to download in my environment, so I did not measure it) |
| `npm ci` | install exactly the lockfile, fail if `package.json` and the lockfile disagree: use it in CI and Docker builds |
| `npm ci --ignore-scripts` | skip install-time scripts (then run only the ones you trust, for example rebuilding native modules) |
| `npm ls <pkg>` / `npm explain <pkg>` | why a package is in the tree |

Policies that work: commit the lockfile; review dependency updates in pull requests (Dependabot or Renovate open them); pin exact versions for critical packages; prefer fewer, well-maintained dependencies; check a new package's maintainers, download history, repository and install scripts before adding it (typosquatting: `exress`, `lodahs`); run `npm audit --audit-level=high --omit=dev` in CI as a gate; build in CI with `npm ci`; use package provenance where available; keep the Node runtime and base image updated (Day 88); and generate an SBOM for compliance.

## Code (20 min)

### The guarded fetcher

`src/lib/safe-fetch.ts` (this is the tested file; Node 22's type stripping ran it directly):

```ts
import dns from 'node:dns';
import http from 'node:http';
import https from 'node:https';
import { BlockList, isIP } from 'node:net';
import type { IncomingMessage } from 'node:http';

export const defaultDeny = new BlockList();
for (const [net, prefix] of [['0.0.0.0', 8], ['10.0.0.0', 8], ['100.64.0.0', 10], ['127.0.0.0', 8], ['169.254.0.0', 16], ['172.16.0.0', 12], ['192.0.0.0', 24], ['192.168.0.0', 16], ['198.18.0.0', 15], ['224.0.0.0', 4], ['240.0.0.0', 4]] as const) {
  defaultDeny.addSubnet(net, prefix, 'ipv4');
}
defaultDeny.addAddress('::1', 'ipv6');
defaultDeny.addAddress('::', 'ipv6');
for (const [net, prefix] of [['fc00::', 7], ['fe80::', 10], ['ff00::', 8]] as const) defaultDeny.addSubnet(net, prefix, 'ipv6');

export type BlockReason = 'scheme' | 'credentials' | 'port' | 'address' | 'resolved-address' | 'content-type' | 'too-large' | 'too-many-redirects';

export class SsrfBlockedError extends Error {
  readonly reason: BlockReason;
  constructor(reason: BlockReason) {
    super('URL not allowed');
    this.reason = reason;
  }
}

type Lookup = (hostname: string, options: dns.LookupOptions, callback: (err: NodeJS.ErrnoException | null, addresses: dns.LookupAddress[] | string, family?: number) => void) => void;

export interface SafeFetchOptions {
  deny?: BlockList;
  lookup?: Lookup;
  maxBytes?: number;
  timeoutMs?: number;
  maxRedirects?: number;
  allowedPorts?: number[];
  allowedContentTypes?: string[];
}

const familyName = (family: number): 'ipv4' | 'ipv6' => (family === 4 ? 'ipv4' : 'ipv6');

export async function safeFetch(rawUrl: string, options: SafeFetchOptions = {}): Promise<{ type: string; body: Buffer }> {
  const { deny = defaultDeny, maxBytes = 2_000_000, timeoutMs = 5_000, maxRedirects = 3, allowedPorts = [80, 443], allowedContentTypes = ['image/png', 'image/jpeg', 'image/webp'] } = options;
  const lookup = options.lookup ?? (dns.lookup as unknown as Lookup);
  let url = new URL(rawUrl);

  for (let hop = 0; hop <= maxRedirects; hop += 1) {
    if (url.protocol !== 'https:' && url.protocol !== 'http:') throw new SsrfBlockedError('scheme');
    if (url.username || url.password) throw new SsrfBlockedError('credentials');
    const port = Number(url.port || (url.protocol === 'https:' ? 443 : 80));
    if (!allowedPorts.includes(port)) throw new SsrfBlockedError('port');
    const host = url.hostname.replace(/^\[|\]$/g, '');
    const literal = isIP(host);
    if (literal && deny.check(host, familyName(literal))) throw new SsrfBlockedError('address');

    // The address is chosen and checked here, at connect time: there is no second DNS lookup to race.
    const guardedLookup = (hostname: string, opts: dns.LookupOptions, cb: (err: NodeJS.ErrnoException | null, address: string | dns.LookupAddress[], family?: number) => void): void => {
      lookup(hostname, { ...opts, all: true }, (err, addrs) => {
        if (err) return cb(err, '');
        const list = Array.isArray(addrs) ? addrs : [{ address: addrs, family: isIP(addrs) }];
        const allowed = list.filter((a) => !deny.check(a.address, familyName(a.family)));
        if (allowed.length !== list.length || allowed.length === 0) return cb(Object.assign(new Error('blocked address'), { code: 'SSRF_BLOCKED' }), '');
        if (opts.all) return cb(null, allowed);
        cb(null, allowed[0]!.address, allowed[0]!.family);
      });
    };

    const response = await new Promise<IncomingMessage>((resolve, reject) => {
      const client = url.protocol === 'https:' ? https : http;
      const request = client.request(url, { method: 'GET', lookup: guardedLookup as never, timeout: timeoutMs, headers: { 'user-agent': 'stockroom-fetch/1', accept: allowedContentTypes.join(',') } }, resolve);
      request.on('timeout', () => request.destroy(Object.assign(new Error('timeout'), { code: 'TIMEOUT' })));
      request.on('error', reject);
      request.end();
    }).catch((error: NodeJS.ErrnoException) => {
      throw error.code === 'SSRF_BLOCKED' ? new SsrfBlockedError('resolved-address') : error;
    });

    const status = response.statusCode ?? 0;
    if (status >= 300 && status < 400 && response.headers.location) {
      response.resume();
      url = new URL(response.headers.location, url);          // the next loop iteration re-validates the new target
      continue;
    }
    if (status !== 200) {
      response.resume();
      throw new Error(`upstream status ${status}`);
    }
    const type = (response.headers['content-type'] ?? '').split(';')[0]!.trim().toLowerCase();
    if (!allowedContentTypes.includes(type)) {
      response.destroy();
      throw new SsrfBlockedError('content-type');
    }
    const chunks: Buffer[] = [];
    let size = 0;
    for await (const chunk of response as AsyncIterable<Buffer>) {
      size += chunk.length;
      if (size > maxBytes) {
        response.destroy();
        throw new SsrfBlockedError('too-large');
      }
      chunks.push(chunk);
    }
    return { type, body: Buffer.concat(chunks) };
  }
  throw new SsrfBlockedError('too-many-redirects');
}
```

Using it for "set a product image from a URL":

```ts
router.post('/products/:id/image-from-url', requireRole('manager'), async (req, res) => {
  const { url } = z.object({ url: z.string().url().max(2048) }).strict().parse(req.body);
  try {
    const { type, body } = await safeFetch(url, { allowedPorts: [443], maxBytes: 2_000_000 });
    const stored = await images.save(req.params.id, type, body);                 // sniff + re-encode + uuid name (below)
    res.status(201).json(stored);
  } catch (e) {
    if (e instanceof SsrfBlockedError) throw new ValidationError([{ path: 'url', message: 'This URL cannot be used' }]);   // one generic message: do not reveal which check failed
    throw new UpstreamError();                                                   // timeouts, 5xx from the remote site
  }
});
```

Log `e.reason` for the operators; return the same message for every block so the endpoint cannot be used to probe your network.

### The SSRF test

```ts
import http from 'node:http';
import { BlockList } from 'node:net';
import { safeFetch, SsrfBlockedError } from '../src/lib/safe-fetch.ts';
const png = Buffer.from('89504e470d0a1a0a', 'hex');
let hits = { public: 0, internal: 0 };
const mk = (h) => new Promise(r => { const s = http.createServer(h); s.listen(0, '127.0.0.1', () => r(s)); });
const pub = await mk((q, r) => { hits.public++; if (q.url === '/redir-internal') { r.writeHead(302, { location: `http://internal.test:${internal.address().port}/secret` }); return r.end(); } if (q.url === '/redir-loop') { r.writeHead(302, { location: '/redir-loop' }); return r.end(); } if (q.url === '/html') { r.writeHead(200, { 'content-type': 'text/html' }); return r.end('<h1>x</h1>'); } if (q.url === '/big') { r.writeHead(200, { 'content-type': 'image/png' }); return r.end(Buffer.alloc(3_000_000)); } r.writeHead(200, { 'content-type': 'image/png' }); r.end(png); });
const internal = await mk((q, r) => { hits.internal++; r.writeHead(200, { 'content-type': 'image/png' }); r.end(Buffer.from('SECRET')); });
// test deny list: pretend only 10/8 is internal; the machine's 127.0.0.1 plays "public" so we can serve from it. Ports allowed for the test:
const deny = new BlockList(); deny.addSubnet('10.0.0.0', 8, 'ipv4'); deny.addSubnet('169.254.0.0', 16, 'ipv4'); deny.addAddress('::1', 'ipv6');
const answers = { 'public.test': '127.0.0.1', 'internal.test': '127.0.0.1' };
let rebindCalls = 0;
const lookup = (host, opts, cb) => {
  if (host === 'rebind.test') { rebindCalls++; return cb(null, [{ address: rebindCalls === 1 ? '127.0.0.1' : '10.0.0.5', family: 4 }]); }
  if (host === 'mixed.test') return cb(null, [{ address: '127.0.0.1', family: 4 }, { address: '10.0.0.5', family: 4 }]);
  if (host === 'internal.test') return cb(null, [{ address: '10.0.0.5', family: 4 }]);
  cb(null, [{ address: answers[host], family: 4 }]);
};
const o = { deny, lookup, allowedPorts: [pub.address().port, internal.address().port], maxBytes: 1_000_000 };
const t = async (label, url, extra = {}) => { try { const r = await safeFetch(url, { ...o, ...extra }); console.log(label.padEnd(46), 'OK', r.type, r.body.length, 'bytes'); } catch (e) { console.log(label.padEnd(46), e instanceof SsrfBlockedError ? `BLOCKED (${e.reason})` : `error: ${e.code ?? e.message}`); } };
const P = pub.address().port;
await t('public image', `http://public.test:${P}/img.png`);
await t('file:// scheme', 'file:///etc/passwd');
await t('gopher://', 'gopher://public.test/');
await t('credentials in URL', `http://user:pw@public.test:${P}/`);
await t('literal 10.0.0.5', `http://10.0.0.5:${P}/`);
await t('literal metadata 169.254.169.254', `http://169.254.169.254:${P}/latest/meta-data`);
await t('decimal spelling of 10.0.0.5 (167772165)', `http://167772165:${P}/`);
await t('hostname resolving to internal address', `http://internal.test:${P}/`);
await t('hostname with one public + one internal A', `http://mixed.test:${P}/`);
await t('redirect to a hostname that resolves internal', `http://public.test:${P}/redir-internal`);
await t('redirect loop', `http://public.test:${P}/redir-loop`);
await t('disallowed port', `http://public.test:${P + 1}/`, { allowedPorts: [80] });
await t('wrong content-type (text/html)', `http://public.test:${P}/html`);
await t('response larger than maxBytes (3 MB)', `http://public.test:${P}/big`);
rebindCalls = 0; await t('DNS rebinding: 1st answer public, 2nd internal', `http://rebind.test:${P}/img.png`); console.log('   lookups performed for the whole request:', rebindCalls, '| internal server hits:', hits.internal);
// naive: validate with one lookup, then let fetch() resolve again
rebindCalls = 0;
const naive = async (u) => { const url = new URL(u); const [{ address }] = await new Promise(r => lookup(url.hostname, {}, (e, a) => r(a))); if (deny.check(address, 'ipv4')) return 'blocked'; const [{ address: again }] = await new Promise(r => lookup(url.hostname, {}, (e, a) => r(a))); return `validated ${address}, but the connection would go to ${again}`; };
console.log('naive validate-then-fetch ->', await naive(`http://rebind.test:${P}/`));
pub.close(); internal.close();
```

Run it with `node scripts/ssrf-test.ts` (Node 22.18 or later runs TypeScript files with type stripping; otherwise `npx tsx scripts/ssrf-test.ts`). The output I got is the table in the concept section.

> Verify: the Node version from which type stripping is enabled by default (I ran this on 22.20 without flags).

### Safe file serving and image upload

```ts
// src/lib/files.ts
export function resolveInside(base: string, name: string): string | null {
  if (name.includes('\0')) return null;
  const full = path.resolve(base, name);
  return full.startsWith(base + path.sep) ? full : null;
}

const SIGNATURES = [
  { type: 'image/png', ext: 'png', test: (b: Buffer) => b.length > 8 && b.subarray(0, 8).equals(Buffer.from('89504e470d0a1a0a', 'hex')) },
  { type: 'image/jpeg', ext: 'jpg', test: (b: Buffer) => b.length > 3 && b[0] === 0xff && b[1] === 0xd8 && b[2] === 0xff },
  { type: 'image/webp', ext: 'webp', test: (b: Buffer) => b.length > 12 && b.subarray(0, 4).toString('latin1') === 'RIFF' && b.subarray(8, 12).toString('latin1') === 'WEBP' },
];
export const sniffImage = (b: Buffer) => SIGNATURES.find((s) => s.test(b)) ?? null;
```

```ts
router.put('/products/:id/image', requireRole('manager'), express.raw({ type: () => true, limit: '1mb' }), async (req, res) => {
  const body = req.body as Buffer;
  const kind = Buffer.isBuffer(body) && body.length > 0 ? sniffImage(body) : null;
  if (!kind) throw new AppError(415, 'UNSUPPORTED_MEDIA_TYPE', 'Only PNG, JPEG and WebP images are accepted');
  const name = `${randomUUID()}.${kind.ext}`;                                    // never the client's name
  await fs.writeFile(path.join(UPLOAD_DIR, name), body, { flag: 'wx' });          // exclusive create; UPLOAD_DIR is not served statically
  await prisma.productImage.create({ data: { productId: req.params.id, file: name, type: kind.type, bytes: body.length } });
  res.status(201).set('X-Content-Type-Options', 'nosniff').json({ name, type: kind.type, bytes: body.length });
});

router.get('/images/:name', async (req, res) => {                                  // authorization check first if images are private
  res.sendFile(req.params.name, { root: UPLOAD_DIR, dotfiles: 'deny', headers: { 'X-Content-Type-Options': 'nosniff', 'Content-Security-Policy': "default-src 'none'" } });
});
```

### Redaction for the request logger

```ts
// src/lib/logger.ts
export const logger = pino({
  level: config.isProduction ? 'info' : 'debug',
  redact: { paths: ['req.headers.authorization', 'req.headers.cookie', 'req.headers["x-api-key"]', 'req.headers["x-user-info"]', 'res.headers["set-cookie"]', '*.password', '*.passwordHash', '*.refreshToken', '*.secret'], censor: '[REDACTED]' },
});
```

## Build (20 min)

**Goal:** Stockroom has an SSRF-safe URL fetch, safe file handling, redacted logs and an audit gate, each proven by a test.

**Steps**

1. Add `src/lib/safe-fetch.ts` and `scripts/ssrf-test.ts` and run the test. Add two cases of your own: an IPv6 literal (`http://[::1]:PORT/`) and a hostname that resolves to both IPv4 and IPv6 internal addresses.
2. Implement `POST /v1/products/:id/image-from-url` as shown (manager only). In `notes/day-068.md` list which of the seven layers are code and which belong to the network or platform.
3. Implement `resolveInside`, `sniffImage` and the `PUT` upload route. Write tests: traversal strings (`../x`, `..\x`, `a\0b`, an absolute path), a PNG with a lying header (`201`), HTML as `image/png` (`415`), and a 2 MB body (`413`).
4. Make `GET /v1/images/:name` use `sendFile` with `root` and `dotfiles: 'deny'`; show `403` for `.env` and a traversal attempt and `404` for a missing file.
5. **Polyglot experiment.** Upload the 8-byte PNG header followed by `<script>alert(1)</script>` and show that it is accepted; then show the response headers (`nosniff`, fixed `Content-Type`, CSP) that stop a browser from executing it. Write two sentences on why re-encoding with an image library is the stronger fix (the library is outside this course; describe it).
6. Add the `redact` configuration to the logger and a test that logs a request with `Authorization`, `Cookie` and `X-User-Info` headers and asserts none of the values appears in the output.
7. Add `"audit": "npm audit --audit-level=high --omit=dev"` to `package.json`, run it in your lab project, and write each finding into `docs/security-findings.md` with the decision (upgrade, mitigate, accept until a date). Use the Zod advisory as the worked example if it appears; if you installed Zod 3, record the mitigation (small body limits plus the array length pre-check) and add the pre-check to your import route.
8. Count the packages in your tree and the ones with install-time scripts (see the solution notes) and write down which packages run them and why you trust them.
9. Run all earlier check scripts (`audit-basics`, `injection-check`, `web-security-check`, `limits-check`) and save the outputs together in `docs/audit/day-068.txt`.

**Acceptance criteria**

```bash
node scripts/ssrf-test.ts                                  # every "BLOCKED" case blocked; the public image fetched; internal hits 0
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/products/$ID/image-from-url -H "Authorization: Bearer $MGR" -H 'Content-Type: application/json' -d '{"url":"http://169.254.169.254/latest/meta-data/"}'   # 422 (generic message)
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $MGR" "localhost:3000/v1/images/..%2f..%2f.env"      # 403 or 404, never 200
printf 'not an image' | curl -s -o /dev/null -w '%{http_code}\n' -X PUT -H "Authorization: Bearer $MGR" localhost:3000/v1/products/$ID/image --data-binary @-      # 415
npm run audit                                              # exit code 0, or every finding written down with a decision
```

<details>
<summary>Solution notes</summary>

- **Counting install scripts.** Loop over every `node_modules/**/package.json` and print the packages whose `scripts` contain `preinstall`, `install` or `postinstall`; in my scratch project this found two (`argon2` and `bcrypt`, both running `node-gyp-build`, which loads or compiles the native addon).
- **Why refuse when any address is internal.** A name with both a public and an internal A record is what a rebinding attacker serves; accepting "the public one" lets the OS pick the other.
- **Why only port 443.** Port allowlists stop scans of other services on a public host; relax to 80 only if you must.
- **The generic error.** Distinguishing "blocked" from "timeout" lets an attacker map which internal hosts exist (an error and timing oracle).
- **Network-level egress rules** (a proxy or firewall that denies internal ranges from the application's subnet) are the part code cannot do. Treat your code as the second wall.
- **Why `flag: 'wx'`.** With generated UUID names a collision is practically impossible, but exclusive creation turns an impossible overwrite into an error instead of silent data loss.
- **`sendFile` and authorization.** `sendFile` checks the path, not who may see the file; put the authorization query before it for private images.
- **Mass-assignment test.** Table-drive it: for each write route, send `{ role: 'admin', id: 'x', createdAt: '2000-01-01', passwordHash: 'x' }` plus valid fields and expect `422`.

</details>

## Pitfalls

- **Validating the URL string** (a regex for "no localhost") instead of the parsed host and the resolved address.
- **Validate-then-fetch with two DNS lookups** (rebinding), or following redirects automatically.
- **Returning the fetched content or distinct errors** to the caller, which turns blind SSRF into full SSRF.
- **A denylist of a few ranges** that misses IPv6, mapped addresses, `0.0.0.0`, link-local, CGNAT.
- **`path.join(base, userInput)`** without a prefix check; checking with `startsWith(base)` instead of `base + path.sep` (`/uploads-evil` starts with `/uploads`).
- **Using the client's file name or `Content-Type`**; saving uploads under a served directory; serving user content from your main origin without `nosniff`.
- **Accepting SVG or HTML "images"**, or believing a magic-number check proves the file is harmless.
- **Secrets in git history, logs, error messages, URLs, or Docker `ENV` and build args.**
- **Redacting only some paths**, or putting secrets in free-text log messages.
- **Ignoring `npm audit` entirely, or "fixing" it blindly with `--force`** (a major bump can break behaviour or introduce new issues).
- **`npm install` in CI** (it can change the lockfile) instead of `npm ci`; no lockfile in the repository.
- **Adding a dependency for something trivial**, without looking at its maintainers, size and install scripts.
- **Running install scripts of every transitive dependency on developer machines and CI with production secrets present.**
- **Assuming the vulnerable code path is unreachable** without checking: the Zod example is reachable by any route that validates an array from a request body.

## Interview corner

**1. [J] What is SSRF and why is it dangerous?**
The attacker makes your server send requests to a URL they choose, so the server's network position and credentials are used against internal systems: cloud metadata endpoints with credentials, internal admin services, databases without auth, or local files. It is dangerous because internal services often trust anything inside the network.
*Follow-up: what is the typical fix?* Prefer an allowlist of hosts; otherwise validate scheme and port, resolve and check the IP against private ranges, do not follow redirects blindly, and block egress to internal ranges at the network level.

**2. [M] Why is checking the hostname in a URL not enough to prevent SSRF?**
A hostname can resolve to an internal address (including via DNS you control, such as `127.0.0.1.nip.io`), redirects can lead to internal targets, numeric spellings like `2130706433` or `0x7f.1` are accepted by clients, and with DNS rebinding the address can change between your check and your connection. You must check the resolved IP of the actual connection.
*Follow-up: how do you defeat rebinding?* Resolve once, validate, and connect to that exact address (the `lookup` hook of the HTTP client), or use a proxy that does it.

**3. [M] What is path traversal and how do you prevent it in Node?**
User input containing `../` (or an absolute path) escapes the intended directory when joined to a base path. Resolve the full path and verify it starts with the base directory plus a separator, reject NUL bytes, prefer server-generated ids over client names, use `sendFile` with `root`, handle symlinks with `realpath`, and never serve a directory with private contents.
*Follow-up: why `base + path.sep` and not just `base`?* Otherwise `/data/uploads-evil` passes a `startsWith('/data/uploads')` check.

**4. [M] How do you handle file uploads securely?**
Enforce size and count limits while reading, determine the type from the bytes and allow a short list, generate the stored name yourself, store outside the web root or in object storage, serve with fixed content type and `nosniff` (preferably from a separate domain), re-encode images, scan for malware when needed, and authorize access to the files.
*Follow-up: why not trust `Content-Type` or the extension?* The client controls both.

**5. [M] How do you keep secrets out of logs?**
Do not log request bodies and headers wholesale; configure the logger's redaction for known paths (`authorization`, `cookie`, passwords, tokens), log structured fields rather than interpolating values into messages, avoid putting secrets in URLs, and review error handlers. Redaction by path does not catch a secret inside a message string.
*Follow-up: what does `pino-http` log by default?* The request headers, including `Authorization` and `Cookie`, unless you redact them.

**6. [M] `npm audit` reports a high-severity issue in a direct dependency whose only fix is a major version. What do you do?**
Read the advisory to see whether and how your code reaches the vulnerable path; apply mitigations that work now (input limits, pre-checks); schedule the upgrade with its changelog and tests; record the decision with an expiry date; and avoid `npm audit fix --force` in production branches without review. Keep the audit as a CI gate for high severity so new findings are noticed.
*Follow-up: what if there is no fix at all?* Replace or wrap the package, isolate it, or accept the risk explicitly and monitor.

**7. [S] Describe how you would reduce supply-chain risk for a Node service.**
Commit the lockfile and install with `npm ci`; minimize dependencies and review new ones (maintainers, install scripts, size); automated update pull requests with tests; `npm audit` and a secret scanner in CI; `--ignore-scripts` where possible; pin and verify provenance and signatures; separate build and runtime images (small base image, non-root user); restrict CI secrets to the steps that need them and use short-lived credentials; protect the registry publish path (2FA, tokens with least privilege); produce an SBOM; and have an incident plan to find which services use a compromised version quickly.
*Follow-up: how do you find where a compromised package is used?* Search lockfiles across repositories (and the SBOM inventory), then rebuild and redeploy with the fixed version.

## In a real codebase

The most interesting file for today is [src/lib/market-maker-http.ts](../../../../src/lib/market-maker-http.ts). It builds `https://<host><path>` (falling back to `http://`) from a **host derived from a stored `website` field** of funds (`siteHost` strips scheme and path; `prisma/schema.prisma` shows `website String?` on the fund models), and calls `fetch` with `redirect: 'follow'` and a timeout. That is an SSRF-shaped path: the URL's origin comes from data written by an upstream source, not by the code. Consider what is and is not there: no check of the resolved address, redirects followed automatically, and the whole response read into memory with `arrayBuffer()`; on the other side, the caller is a background sync worker (not an endpoint a user can point at will), the response goes into Zod-validated parsers (`siteGetParsed`, which fails loudly when the format changes), certificate verification is never disabled (stated in the file header), and the timeout is an `AbortSignal`. The honest finding is therefore *"the fetch target depends on the integrity of the upstream website field; severity depends on who can write it, and on whether the worker's network can reach metadata or internal services"*. The cheap hardening (a deny check on resolved addresses, a maximum body size) is the code in today's lesson, and network egress rules are the stronger control.

On secrets and logs: [.gitignore](../../../../.gitignore) excludes `.env`, which is the first rule. [src/lib/logger.ts](../../../../src/lib/logger.ts) creates a `pino` logger with only a level, and [src/middlewares/request-logger.ts](../../../../src/middlewares/request-logger.ts) is `pinoHttp({ logger })`, so no redaction paths are configured. In my measurement `pino-http` writes request headers by default (I tested version 11; this repository declares `^10.4.0`, which I did not run), so the `X-USER-INFO` header, which carries a user's name, phone number and e-mail (CLAUDE.md §7), plus any `Authorization` or `Cookie` header, would be present in the production logs. Whether that is acceptable depends on log access and retention policy, but personal data in logs is a classic finding; the fix is the `redact` block above.

For path handling, a search of `src/` finds no `sendFile`, `express.static`, upload library or `child_process` use, so traversal and upload risks are not present today. For dependencies, `package.json` declares `zod` as `^3.24.1`, the same range that today's `npm audit` finding concerns; the body limit of `express.json()` (100 kB default) is what bounds its impact here, which makes it a good example for the findings list.

## Further reading

- OWASP, "Server-Side Request Forgery Prevention Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP, "File Upload Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- OWASP, "Secrets Management Cheat Sheet": https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
- Node.js documentation, `net.BlockList`: https://nodejs.org/api/net.html#class-netblocklist
- npm documentation, `npm audit` and `npm ci`: https://docs.npmjs.com/cli/v10/commands/npm-audit
- GitHub Advisory Database, the Zod advisory used in this lesson: https://github.com/advisories/GHSA-mrhx-c7xc-m3w5
- Pino documentation, redaction: https://github.com/pinojs/pino/blob/main/docs/redaction.md

Next: [Day 69: Webhooks](day-069-webhooks.md)
