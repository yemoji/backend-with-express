# Day 61: OAuth 2.0 and OpenID Connect

**Day 61 · Phase 3: Authentication and security · Week 9 · Level: Mid**

## Goal

By the end of today you can:

- name the four OAuth roles, the three token types, and say precisely what OAuth 2.0 does (delegated *authorization*) and what OpenID Connect adds (an *authentication* result, the ID token);
- walk the authorization code flow with **PKCE** step by step and say what `state`, `nonce`, the exact `redirect_uri` match and the code verifier each defend against;
- build a mock identity provider and a relying-party client in Node, verify an ID token with discovery and JWKS, and link external identities to local users safely.

## Recall (10 min)

1. (Day 59) Which three claims must a token verifier check besides the signature, and what attack does pinning the algorithm prevent?
2. (Day 60) Why is a refresh token an opaque database row and not a JWT?
3. (Day 58) What is session fixation and what is the fix?

<details>
<summary>Answers</summary>

1. `exp` (required), `iss` and `aud` (plus `nbf` when present). Pinning the algorithm prevents `alg: none` and the RS256-to-HS256 confusion attack, where the token chooses how it is verified.
2. Because you must look it up anyway to check revocation and rotation, so a signed structure adds nothing, and a stateful row lets you revoke it, detect reuse and list sessions.
3. An attacker plants a session id the victim then authenticates with, so the attacker's copy becomes authenticated. Regenerate the session id on login and on privilege changes.

</details>

## Concept (25 min)

> The flows below were executed: a mock identity provider (discovery, JWKS, authorize, token endpoint) and a client written with `jose` 6.3.1 on Node 22, including the failing cases. Names of standards (RFC numbers, draft status) are from memory; see the `> Verify:` note.

### OAuth 2.0 is about *authorization*, OIDC adds *authentication*

Before OAuth, to let an app read your photos you gave it your password. **OAuth 2.0** (RFC 6749) lets a user grant an application *limited, revocable access* without sharing credentials: the app receives an **access token** scoped to what the user approved. It says nothing about *who the user is*. **OpenID Connect (OIDC)** is a thin identity layer on top: it adds an **ID token** (a JWT that says "this user authenticated, at this time, for this client"), a standard `userinfo` endpoint, discovery, and agreed scopes (`openid`, `profile`, `email`). "Log in with Google" is OIDC.

| Role | In our lab |
| --- | --- |
| **Resource owner** | the user |
| **Client** (relying party, RP) | the Stockroom web app (or Stockroom's backend acting for it) |
| **Authorization server** (identity provider, IdP) | `tools/mock-idp.ts` (in real life Keycloak, Auth0, Google, Entra ID, Casdoor…) |
| **Resource server** | an API that accepts the IdP's access tokens (Stockroom's `/v1` API, with `aud = stockroom-api`) |

| Token | For whom | Contents | Rule |
| --- | --- | --- | --- |
| **Access token** | the resource server (API) | authorizes calls; JWT (RFC 9068) or opaque | the client must not parse it; the API checks `aud`, `scope` |
| **ID token** | the client | who authenticated (`sub`, `iss`, `aud` = client id, `nonce`) | **never** send it to an API as a credential |
| **Refresh token** | the authorization server | obtains new access tokens | confidential; stored by the client securely (Day 60) |

### The flows (grants)

- **Authorization code + PKCE**: the standard for browser apps, mobile apps and server-side web apps. Everything else below is a special case.
- **Client credentials**: a service authenticates **as itself** (client id and secret, or a signed assertion) to call another service; there is no user. The right tool for service-to-service and for batch jobs.
- **Refresh token grant**: exchange a refresh token for new tokens (Day 60's mechanism, standardized).
- **Device authorization**: input-constrained devices (TV, CLI) show a code the user types on another device.
- **Implicit** (tokens in the URL fragment) and **resource owner password** (the app collects the password) are **removed** from OAuth 2.1 and discouraged by the security best practice: do not implement them.

> Verify: OAuth 2.1 is an IETF draft consolidating these rules and RFC 9700 is the current security best-practice RFC; confirm the numbers and status before citing them in a design document.

### Authorization code with PKCE, step by step

```text
1. Client creates:  code_verifier (random, 43+ chars), code_challenge = base64url(sha256(verifier)), state (random), nonce (random)
                    and remembers them (server-side session or short-lived store) keyed by state.
2. Browser → IdP:   GET /authorize?response_type=code&client_id=…&redirect_uri=…&scope=openid email
                                  &state=…&nonce=…&code_challenge=…&code_challenge_method=S256
3. IdP authenticates the user (password, MFA, SSO) and asks for consent, then redirects:
   302 Location: <redirect_uri>?code=<one-time code>&state=<same state>
4. Client checks state matches what it stored; then calls the IdP from its BACK channel:
   POST /token  grant_type=authorization_code & code & redirect_uri & client_id & code_verifier
5. IdP checks: code valid, unused, not expired, issued to this client and redirect_uri,
   and sha256(code_verifier) == the stored code_challenge.  → returns { access_token, id_token, refresh_token?, expires_in }
6. Client verifies the ID token (signature via JWKS, iss, aud = client id, exp, nonce) and treats `sub` as the user.
```

What each piece defends against (all reproduced in my run):

| Piece | Attack it stops | What I saw |
| --- | --- | --- |
| **Exact `redirect_uri` match** against a registered list | code or token delivered to an attacker's URL (open redirect) | the IdP answered `400` for `http://evil.example/cb` and did **not** redirect |
| **`state`** | CSRF on the callback: an attacker makes your browser finish *their* login (login CSRF) | a tampered `state` made my client abort before the token call |
| **PKCE** (`code_verifier`/`code_challenge`) | an intercepted authorization code being exchanged by someone else | a code obtained without the verifier got `400 invalid_grant: PKCE verification failed`; a wrong verifier failed the same way |
| **One-time, short-lived code** | replaying a captured code | exchanging the same code twice returned `200` then `400` |
| **`nonce`** in the ID token | replaying an ID token issued for another login | a different `nonce` made the client reject the ID token |
| **`aud` and `iss` checks** | tokens issued for another client or by another IdP | ID token `aud` is the *client id*, access token `aud` is the *API*: different audiences, checked separately |

PKCE was invented for public clients (mobile and single-page apps that cannot keep a secret), but current guidance (RFC 9700) recommends it for **every** authorization code flow, including confidential server-side clients, because it also protects against code injection.

### Discovery and JWKS

An OIDC provider publishes `GET /.well-known/openid-configuration`: the `issuer`, the endpoints (`authorization_endpoint`, `token_endpoint`, `jwks_uri`), and what it supports. A client configured with only the issuer URL can discover everything else. Verifying an ID token or a JWT access token means fetching the key set from `jwks_uri` and selecting the key by the token's `kid` (Day 59). `jose.createRemoteJWKSet(url)` does this with caching and a cooldown on unknown-`kid` refetches, which both keeps you from hammering the IdP and handles key rotation: when the IdP adds a new key, the first token signed by it triggers a refetch. > Verify: the default cache and cooldown values of `createRemoteJWKSet` in the installed `jose` version.

### Scopes, consent, audience

A **scope** is a coarse permission string the client requests (`openid email`, `stockroom:read`, `stockroom:write`) and the user (or policy) approves. The access token carries the granted scopes; the API checks them (`scope` claim) **in addition to** its own authorization (Day 62): a token with `stockroom:read` must not be able to cancel an order, and a token for another API must not work here. Keep scopes few, named by capability, and never use them as a substitute for per-resource checks.

### Linking external identities to local users (where real systems break)

When a user logs in through an IdP, your service must decide which local account that is. The safe rule:

- The stable identity is the pair **(`iss`, `sub`)**. `sub` is unique only *per issuer* and never changes.
- **Do not use the email as the key.** Emails change, can be recycled, and some IdPs let users register unverified ones. An attacker who creates an account at a lenient IdP with the victim's email would take over the victim's local account if you link by email.
- If you auto-link by email at all, only when the ID token has `email_verified: true` **from an IdP you trust to verify**, and preferably only after the user proves ownership of the local account (log in with the password, then link).
- Store the link in its own table, `external_identities (user_id, issuer, subject, email_at_link_time, created_at)`, with a unique index on `(issuer, subject)`.
- Treat the IdP's claims as input: validate types (some IdPs send `email_verified` as a string; this repository's gateway does exactly that, see the end of the lesson).

### Where OIDC sits relative to tokens you already built

You now have three ways a request can be authenticated: a session cookie (Day 58), Stockroom's own JWT (Day 59/60), and an IdP-issued token (today). A common production shape: users authenticate **at the IdP** (OIDC), and your API either (a) verifies the IdP's access tokens directly (resource-server mode: JWKS, `iss`, `aud`, scopes), or (b) completes the code flow in its backend, maps the identity to a local user and issues its **own** short-lived tokens/session (what the lab does, so the rest of the API does not care how the user logged in). Option (a) is simpler when the IdP is the source of truth; option (b) decouples your API from the IdP's token format and lifetime.

## Code

### The mock identity provider (`tools/mock-idp.ts`)

For tests and the lab only: it auto-approves the user (a real IdP shows a login page) but implements the protocol checks.

```ts
import express from 'express';
import { createHash, randomBytes } from 'node:crypto';
import { exportJWK, generateKeyPair, SignJWT } from 'jose';

export interface MockIdpOptions { port: number; issuer: string; client: { id: string; redirect: string }; apiAudience: string }

export async function startMockIdp({ port, issuer, client, apiAudience }: MockIdpOptions) {
  const { publicKey, privateKey } = await generateKeyPair('RS256');
  const jwk = { ...(await exportJWK(publicKey)), kid: 'idp-1', alg: 'RS256', use: 'sig' };
  const codes = new Map<string, { challenge: string; nonce?: string; sub: string; email: string; exp: number; redirect: string }>();

  const app = express();
  app.use(express.urlencoded({ extended: false }));

  app.get('/.well-known/openid-configuration', (_req, res) => res.json({
    issuer, authorization_endpoint: `${issuer}/authorize`, token_endpoint: `${issuer}/token`, jwks_uri: `${issuer}/jwks.json`,
    response_types_supported: ['code'], code_challenge_methods_supported: ['S256'], id_token_signing_alg_values_supported: ['RS256'],
  }));
  app.get('/jwks.json', (_req, res) => res.json({ keys: [jwk] }));

  app.get('/authorize', (req, res) => {
    const q = req.query as Record<string, string | undefined>;
    if (q.client_id !== client.id || q.redirect_uri !== client.redirect) { res.status(400).send('invalid client or redirect_uri'); return; }   // never redirect to an unregistered URI
    if (q.response_type !== 'code' || q.code_challenge_method !== 'S256' || !q.code_challenge) { res.redirect(`${q.redirect_uri}?error=invalid_request&state=${q.state ?? ''}`); return; }
    const code = randomBytes(16).toString('base64url');
    codes.set(code, { challenge: q.code_challenge, nonce: q.nonce, sub: 'user-42', email: 'ana@x.test', exp: Date.now() + 60_000, redirect: q.redirect_uri });
    res.redirect(`${q.redirect_uri}?code=${code}&state=${q.state ?? ''}`);
  });

  app.post('/token', async (req, res) => {
    const b = req.body as Record<string, string | undefined>;
    const rec = b.code ? codes.get(b.code) : undefined;
    if (b.code) codes.delete(b.code);                                                  // single use, even when the exchange fails
    if (b.grant_type !== 'authorization_code' || !rec || rec.exp < Date.now() || rec.redirect !== b.redirect_uri) { res.status(400).json({ error: 'invalid_grant' }); return; }
    if (createHash('sha256').update(b.code_verifier ?? '').digest('base64url') !== rec.challenge) { res.status(400).json({ error: 'invalid_grant', error_description: 'PKCE verification failed' }); return; }
    const idToken = await new SignJWT({ nonce: rec.nonce, email: rec.email, email_verified: true })
      .setProtectedHeader({ alg: 'RS256', kid: 'idp-1' }).setIssuer(issuer).setAudience(client.id).setSubject(rec.sub).setIssuedAt().setExpirationTime('5m').sign(privateKey);
    const accessToken = await new SignJWT({ scope: 'openid email' })
      .setProtectedHeader({ alg: 'RS256', kid: 'idp-1', typ: 'at+jwt' }).setIssuer(issuer).setAudience(apiAudience).setSubject(rec.sub).setExpirationTime('10m').sign(privateKey);
    res.json({ token_type: 'Bearer', access_token: accessToken, id_token: idToken, expires_in: 600 });
  });

  const server = app.listen(port);
  return { server, close: () => new Promise<void>((resolve) => server.close(() => resolve())) };
}
```

### The relying party (`src/modules/oidc/oidc.service.ts`)

```ts
import { createHash, randomBytes, randomUUID } from 'node:crypto';
import { createRemoteJWKSet, jwtVerify } from 'jose';
import type Redis from 'ioredis';

import { config } from '../../config/env.js';
import { InvalidTokenError } from '../../lib/errors.js';

interface Discovery { issuer: string; authorization_endpoint: string; token_endpoint: string; jwks_uri: string }
const s256 = (verifier: string): string => createHash('sha256').update(verifier).digest('base64url');

export class OidcService {
  private discovery?: Discovery;
  private jwks?: ReturnType<typeof createRemoteJWKSet>;
  constructor(private readonly redis: Redis) {}

  private async meta(): Promise<Discovery> {
    if (!this.discovery) {
      const res = await fetch(`${config.OIDC_ISSUER}/.well-known/openid-configuration`);
      if (!res.ok) throw new Error(`discovery failed: ${res.status}`);
      const doc = (await res.json()) as Discovery;
      if (doc.issuer !== config.OIDC_ISSUER) throw new Error('issuer in the discovery document does not match the configured issuer');   // mix-up defense
      this.discovery = doc;
      this.jwks = createRemoteJWKSet(new URL(doc.jwks_uri));
    }
    return this.discovery;
  }

  /** Step 1-2: build the authorize URL and remember what the callback needs, for 10 minutes. */
  async begin(): Promise<string> {
    const meta = await this.meta();
    const verifier = randomBytes(32).toString('base64url');
    const state = randomUUID();
    const nonce = randomUUID();
    await this.redis.set(`stockroom:v1:oidc:${state}`, JSON.stringify({ verifier, nonce }), 'EX', 600);
    const url = new URL(meta.authorization_endpoint);
    for (const [k, v] of Object.entries({
      response_type: 'code', client_id: config.OIDC_CLIENT_ID, redirect_uri: config.OIDC_REDIRECT_URI, scope: 'openid email',
      state, nonce, code_challenge: s256(verifier), code_challenge_method: 'S256',
    })) url.searchParams.set(k, v);
    return url.toString();
  }

  /** Steps 4-6: validate the callback and return the verified identity. */
  async complete(query: { code?: string; state?: string; error?: string }): Promise<{ issuer: string; subject: string; email?: string; emailVerified: boolean }> {
    if (query.error || !query.code || !query.state) throw new InvalidTokenError();
    const stored = await this.redis.getdel(`stockroom:v1:oidc:${query.state}`);          // one use; a replayed or unknown state finds nothing
    if (!stored) throw new InvalidTokenError();
    const { verifier, nonce } = JSON.parse(stored) as { verifier: string; nonce: string };

    const meta = await this.meta();
    const res = await fetch(meta.token_endpoint, {
      method: 'POST', headers: { 'content-type': 'application/x-www-form-urlencoded' },
      body: new URLSearchParams({ grant_type: 'authorization_code', code: query.code, redirect_uri: config.OIDC_REDIRECT_URI, client_id: config.OIDC_CLIENT_ID, code_verifier: verifier }),
    });
    if (!res.ok) throw new InvalidTokenError();
    const tokens = (await res.json()) as { id_token?: string };
    if (!tokens.id_token) throw new InvalidTokenError();

    const { payload } = await jwtVerify(tokens.id_token, this.jwks!, { issuer: meta.issuer, audience: config.OIDC_CLIENT_ID, algorithms: ['RS256'], requiredClaims: ['exp', 'sub'] });
    if (payload.nonce !== nonce) throw new InvalidTokenError();                           // replayed ID token
    return { issuer: meta.issuer, subject: payload.sub!, email: typeof payload.email === 'string' ? payload.email : undefined, emailVerified: payload.email_verified === true || payload.email_verified === 'true' };
  }
}
```

### Linking and the routes

Migration (Day 45):

```sql
CREATE TABLE "external_identities" (
  "id"         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  "user_id"    UUID NOT NULL REFERENCES "users"("id") ON DELETE CASCADE,
  "issuer"     TEXT NOT NULL,
  "subject"    TEXT NOT NULL,
  "email"      TEXT,
  "created_at" TIMESTAMPTZ(6) NOT NULL DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT "external_identities_issuer_subject_key" UNIQUE ("issuer", "subject")
);
CREATE INDEX "external_identities_user_id_idx" ON "external_identities" ("user_id");
```

```ts
router.get('/auth/oidc/login', async (_req, res) => { res.redirect(302, await oidc.begin()); });

router.get('/auth/oidc/callback', async (req, res) => {
  const id = await oidc.complete(req.query as Record<string, string>);
  const user = await users.findOrCreateFromExternal(id);        // (issuer, subject) is the key; email is never the key
  const access = await signAccessToken(user);                    // from here on, Stockroom's own tokens (Days 59-60)
  const refresh = await refreshes.start(user.id);
  res.setHeader('Cache-Control', 'no-store');
  res.json({ accessToken: access.token, refreshToken: refresh.token, tokenType: 'Bearer', expiresIn: access.expiresIn });
});
```

`findOrCreateFromExternal`: look up `(issuer, subject)`; if found return its user; otherwise create a **new** customer with a random unusable password hash and the link row in one transaction, **never** attach to an existing user by email (return `409 ACCOUNT_EXISTS` with instructions to log in and link, or implement the link-after-login flow).

Configuration: `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_REDIRECT_URI` (all required together or all absent; the routes are mounted only when present).

## Build (20 min)

**Goal:** a working authorization code + PKCE login against your own mock IdP, with each defense proven by a failing case.

**Steps**

1. Write `tools/mock-idp.ts` and `scripts/start-mock-idp.ts` (port 4100, client `stockroom-web`, redirect `http://127.0.0.1:3000/v1/auth/oidc/callback`, API audience `stockroom-api`). Check `curl localhost:4100/.well-known/openid-configuration | jq` and `…/jwks.json | jq`.
2. Add the three `OIDC_*` settings (with a refine that requires all or none), the migration, `OidcService`, `findOrCreateFromExternal` and the two routes.
3. **Happy path**: `curl -i localhost:3000/v1/auth/oidc/login` returns a `302` to the IdP; follow it with `curl -i` (without `-L`) and copy the callback URL from the `Location` header; request it and get Stockroom tokens. Then check the database: one new user and one `external_identities` row; run the flow again and show that no second user is created.
4. **Defense proofs** (`scripts/oidc-attacks.mjs`, one case each, expected result in brackets): `redirect_uri` not registered (IdP `400`, no redirect); callback with a wrong `state` (`401`, and the Redis key survives for the real one); the same `state` used twice (`401`); an authorization code exchanged without the verifier or with a wrong one (IdP `400`); the same code exchanged twice (`200` then `400`); an ID token with the wrong `aud` (client rejects); an ID token with a different `nonce` (client rejects).
5. **ID token versus access token**: show that sending the ID token as `Authorization: Bearer` to a protected route fails (different audience), and write two sentences in `notes/day-061.md` on why this matters.
6. **Account linking**: create a local user `ana@x.test` with a password, then run the OIDC flow for `ana@x.test` as `sub user-42`. The result must be `409 ACCOUNT_EXISTS`, **not** a login as the existing user. Then implement (or sketch in the notes) the safe link flow: login first, then `POST /v1/auth/oidc/link` with a fresh IdP proof.
7. **Key rotation**: change the mock IdP to sign with a new key (`kid: idp-2`) and publish both keys; show that a token signed with the new key verifies after the client's JWKS refetch, and that a token with an unknown `kid` is rejected.
8. **Discovery safety**: change the mock IdP's `issuer` value in the discovery document and show that the client refuses to continue (the mix-up defense).
9. In `docs/auth.md` add a table of the three ways to authenticate (session, Stockroom JWT, OIDC) and the routes each is accepted on.

**Acceptance criteria**

```bash
node --import tsx scripts/start-mock-idp.ts &
curl -s localhost:4100/.well-known/openid-configuration | jq -r '.issuer, .jwks_uri'
LOC=$(curl -si localhost:3000/v1/auth/oidc/login | awk 'tolower($1)=="location:"{print $2}' | tr -d '\r')
echo "$LOC" | grep -o -E 'code_challenge_method=S256|state=[0-9a-f-]+|nonce=[0-9a-f-]+' | sort | uniq | wc -l          # 3: PKCE, state and nonce are present
CB=$(curl -si "$LOC" | awk 'tolower($1)=="location:"{print $2}' | tr -d '\r')
curl -s "$CB" | jq 'keys'                                                                                          # ["accessToken","expiresIn","refreshToken","tokenType"]
psql "$DATABASE_URL" -c "select issuer, subject from external_identities"                                           # one row; a second login adds none
curl -s -o /dev/null -w '%{http_code}\n' "$CB"                                                                      # 401: the state was used up
node scripts/oidc-attacks.mjs                                                                                       # every attack case is rejected as listed
```

<details>
<summary>Solution notes</summary>

- **Do not follow redirects automatically** in the scripts (`redirect: 'manual'` in `fetch`, no `-L` in curl): you need to inspect each `Location`.
- **`redis.getdel`** (Redis 6.2+) reads and deletes atomically, which makes `state` single-use without a race. With `ioredis-mock` or older Redis, use a small Lua script or a `MULTI` with `GET` and `DEL`.
- **Where to keep `verifier`/`nonce`.** A server-side store keyed by `state` (as here) is simplest. A single-page app that runs the flow itself keeps them in memory or `sessionStorage` instead, and must still verify `state` on return.
- **Why the client calls `/token` from the back channel.** The code travels through the browser (front channel) and is therefore exposed; the token response never does. That is the whole point of the code flow.
- **Verifying access tokens as a resource server.** For mode (a), reuse Day 59's `jwtVerify` with `createRemoteJWKSet(jwks_uri)`, `issuer`, `audience: 'stockroom-api'`, `algorithms: ['RS256']`, then check `scope`.
- **Clock skew** between your service and the IdP shows up as `iat`/`exp` failures; keep `clockTolerance` at a few seconds and run NTP.
- **Logout** is a separate protocol topic (RP-initiated logout, back-channel logout); the lab revokes your own tokens only, and notes that the IdP session lives on.

</details>

## Pitfalls

- **Implementing the implicit or password grant**, or putting tokens in a URL fragment or query string.
- **Skipping PKCE** "because the client is confidential".
- **Prefix or wildcard matching of `redirect_uri`**, or redirecting to unregistered URIs: open-redirect token theft. Compare exactly.
- **No `state` check** on the callback (login CSRF), or a `state` that is predictable or reusable.
- **No `nonce` check** on the ID token.
- **Sending the ID token to the API** as a bearer credential; or accepting an access token of another audience.
- **Trusting claims without verification**: decoding a JWT and reading `email` is not authentication.
- **Linking accounts by email** (account takeover), or trusting `email_verified` from an IdP that does not verify, or reading it without checking its type.
- **Using `email` as the primary identifier** instead of `(iss, sub)`.
- **Hardcoding keys** instead of using JWKS with `kid` rotation, or refetching JWKS on every request.
- **Not checking `iss`** (and the discovery document's `issuer`), which allows IdP mix-up.
- **Making scopes the only authorization**: they are coarse and describe the client's grant, not the user's rights on a specific resource.
- **Treating the OIDC login as the end of your session design**: you still need your own session or token lifetimes, revocation and logout.
- **Storing the client secret** in the front end, or committing it.
- **Long-lived authorization codes** or codes that survive a failed exchange.
- **Using OAuth for "authentication" without OIDC** (reading the `userinfo` of a random access token): the access token was not issued *for you*.

## Interview corner

**1. [J] What is the difference between OAuth 2.0 and OpenID Connect?**
OAuth 2.0 is a framework for delegated authorization: a client gets an access token to call an API on a user's behalf. OIDC adds authentication on top: an ID token that states who logged in, a userinfo endpoint, discovery and standard scopes. "Log in with Google" is OIDC; "let this app read my calendar" is OAuth.
*Follow-up: can an access token prove who the user is?* Not on its own; it was issued for an API, not to the client, and is not required to carry identity.

**2. [J] Walk me through the authorization code flow.**
The client redirects the browser to the IdP with `client_id`, `redirect_uri`, `scope`, `state` and a PKCE challenge; the user authenticates and consents; the IdP redirects back with a one-time `code` and the `state`; the client verifies the `state`, then exchanges the code plus the PKCE verifier at the token endpoint over the back channel for tokens, and validates the ID token.
*Follow-up: why a code instead of the token directly?* The front channel (URL, browser history, referrers) is exposed; the code is useless without the back-channel exchange and the verifier.

**3. [M] What is PKCE and what does it protect against?**
The client sends a hash of a random secret (the challenge) at the start and the secret itself (the verifier) when exchanging the code; the IdP checks they match. An attacker who intercepts the code cannot redeem it without the verifier. It is mandatory for public clients and recommended for all.
*Follow-up: how is it different from a client secret?* The secret is long-lived and shared by all instances of a client; the verifier is per-request and never leaves that client.

**4. [M] What are `state` and `nonce` for?**
`state` binds the callback to the browser session that started the flow, defeating login CSRF. `nonce` binds the ID token to that request, defeating replay of an ID token. Both must be unguessable, stored by the client and checked on return.
*Follow-up: what happens if `state` is omitted?* An attacker can make a victim's browser complete the attacker's login and silently sign the victim into the attacker's account.

**5. [M] How do you map an OIDC login to a user in your database?**
Key on `(issuer, sub)` in a separate table with a unique index, never on email. Create a new user on first login; link to an existing account only after the user proves control of it (and only trust `email_verified` from IdPs you trust to verify).
*Follow-up: what is the attack on email-based linking?* Register the victim's email at a lenient IdP; the service links the attacker's login to the victim's account.

**6. [M] Authorization code flow or client credentials?**
Code flow when a human user is involved and the app acts on their behalf; client credentials for a service acting as itself (jobs, service to service), where there is no user to redirect.
*Follow-up: how do you limit what a client-credentials token can do?* Narrow scopes and audience, short lifetimes, per-client secrets or signed assertions, rotation, and checks in the API for the client identity.

**7. [S] You are adding SSO with the customer's IdP to a multi-tenant API. What do you design?**
Per-tenant IdP configuration (issuer, client id/secret, allowed domains, attribute mapping) with discovery validation; code flow with PKCE, state and nonce; identity keyed by `(issuer, sub)` scoped to a tenant; just-in-time provisioning with role mapping from claims or groups, plus SCIM or an admin flow for deprovisioning; your own session or tokens after login; logout and session lifetime policy; handling key rotation; audit logs; a test IdP in CI; and clear failure modes (IdP down, clock skew, user removed at the IdP but still holding your session).
*Follow-up: how do you handle a user removed at the IdP?* Short session lifetimes, refresh tokens that re-check with the IdP (or back-channel logout/SCIM), and a way for admins to revoke immediately.

## In a real codebase

This service sits *behind* an identity system rather than inside one, and its identity shape tells you what that system sends. The `AuthenticatedUser` in CLAUDE.md §7 and [src/middlewares/auth.ts](../../../../src/middlewares/auth.ts) carries `owner`/`name`/`createdTime` on roles and permissions, `phone_number_verified`, `email_verified`, `is_active`, `groups`: an identity provider's full user record, flattened into a header by the gateway. Two details connect to today. First, `email_verified` and the other flags arrive as **strings** (`"True"`/`"False"`), so the file defines `boolLike`, a Zod `union([boolean, string])` transform that lower-cases and compares to `"true"`. That is the "validate the type of IdP claims" rule in code: a naive `if (user.email_verified)` would treat the string `"False"` as truthy and trust an unverified email, which is precisely the account-takeover input of the linking section. Second, the model is the *resource-server-by-gateway* variant: the gateway performs the equivalent of steps 1–6 and this service trusts the outcome, so there is no JWKS, no `aud` and no `nonce` to check here (the cost, discussed on Day 59, is that the network must be the trust boundary).

The outgoing side has the machine-to-machine counterpart. [src/grpc/client.ts](../../../../src/grpc/client.ts) authenticates to MarketDataHub with a static bearer key (`createAuthMetadata`), which is the weakest member of the OAuth family, a pre-shared API key; the client-credentials grant described above would give the same service-to-service call an expiring, scoped, rotatable token if MarketDataHub ever offered it.

## Further reading

- RFC 6749, "The OAuth 2.0 Authorization Framework": https://www.rfc-editor.org/rfc/rfc6749
- RFC 7636, "Proof Key for Code Exchange (PKCE)": https://www.rfc-editor.org/rfc/rfc7636
- OpenID Connect Core 1.0: https://openid.net/specs/openid-connect-core-1_0.html
- RFC 9700, "Best Current Practice for OAuth 2.0 Security": https://www.rfc-editor.org/rfc/rfc9700
- `jose` documentation, `createRemoteJWKSet`: https://github.com/panva/jose
