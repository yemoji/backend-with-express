# Phase 3: Authentication and security

**Weeks 9–10 · Days 57–70 · Level: Mid**

Stockroom gets users and learns to defend itself. In Week 9 you store passwords correctly, build cookie sessions and a JWT access/refresh flow with rotation and reuse detection, understand OAuth 2.0 and OIDC, and enforce authorization (roles, ownership, API keys, a trusted gateway header). In Week 10 you map the service against the OWASP API Security Top 10 and close the gaps: injection, CORS and CSRF, security headers, rate limits and timeouts, SSRF, file handling, secrets, dependencies and signed webhooks. Almost every lesson ends with a script that attacks your own implementation, so "secure" means "the attack script fails".

## Goals

1. Store passwords with a slow, salted hash (argon2id), migrate old hashes on login, and keep login responses and timings uniform.
2. Implement cookie sessions with the right attributes, session-id regeneration and a Redis store, and say what they cost and what they give compared with tokens.
3. Issue and verify JWTs with a pinned algorithm and the full set of claim checks; know the classic attacks (`alg: none`, algorithm confusion, missing `exp`/`aud`).
4. Run refresh tokens as opaque, hashed, rotating credentials in families with reuse detection, logout and logout-all, and a grace window you can defend.
5. Explain OAuth 2.0 and OIDC (authorization code with PKCE, `state`, `nonce`, discovery and JWKS) and link external identities by `(iss, sub)`.
6. Enforce authorization in the right layer: roles for functions, ownership in the query for objects (BOLA), property-level control, hashed API keys, and a signed gateway identity.
7. Use the OWASP API Top 10 as a map, and audit your own service against it with a written findings list.
8. Prevent injection (SQL, operator objects, shell commands, prototype pollution), configure CORS and CSRF correctly, set security headers, and limit rates, sizes and time.
9. Make server-side fetches (SSRF), file serving and uploads safe; keep secrets out of code and logs; read `npm audit` and reduce supply-chain risk.
10. Receive webhooks safely: raw-body HMAC, timestamp window, dedupe table, idempotent state changes.

## Weeks

| Week | Theme | Days |
| ---- | ----- | ---- |
| 9 | Authentication and authorization | [57: password storage](week-09/day-057-password-storage.md), [58: sessions and cookies](week-09/day-058-sessions-and-cookies.md), [59: JWT](week-09/day-059-jwt.md), [60: refresh tokens](week-09/day-060-refresh-tokens.md), [61: OAuth 2.0 and OIDC](week-09/day-061-oauth-oidc.md), [62: authorization](week-09/day-062-authorization.md), [63: review and Lab 7](week-09/day-063-review-lab-7.md) |
| 10 | Hardening against the OWASP API Top 10 | [64: OWASP API Top 10](week-10/day-064-owasp-api-top-10.md), [65: injection](week-10/day-065-injection.md), [66: CORS, CSRF, headers](week-10/day-066-cors-csrf-headers.md), [67: rate limiting and timeouts](week-10/day-067-rate-limiting-and-timeouts.md), [68: SSRF, traversal, uploads, supply chain](week-10/day-068-ssrf-traversal-uploads-supply-chain.md), [69: webhooks](week-10/day-069-webhooks.md), [70: review, Lab 8, security mock interview](week-10/day-070-review-lab-8.md) |

## What "done" means

You are done with Phase 3 when all of these are true:

- Passwords are argon2id hashes (with a rehash path for older ones); login answers identically for unknown and wrong accounts, in status, body and (within noise) timing.
- You can explain a cookie session and a JWT flow side by side: what is stored where, how each is revoked, what attack each invites (CSRF versus XSS), and when you would choose which.
- Your verifier rejects `alg: none`, a swapped algorithm, a tampered payload, a missing or past `exp`, and a wrong `aud`; each rejection is covered by a script.
- A stolen and reused refresh token revokes its family; two parallel refreshes behave as designed; logout-all works.
- You can walk through the authorization code flow with PKCE and say what `state`, `nonce` and the PKCE verifier each stop.
- A customer cannot read, list, cancel or download another customer's objects (the answer is a `404` identical to "does not exist"), cannot call manager functions, and cannot set `role` through any body.
- `docs/security-findings.md` lists at least ten findings against the OWASP API Top 10 with evidence, severity, owner and a decision; the cheap ones are fixed and the rest are dated.
- Hostile inputs are boring: injection payloads return `4xx` with no database text; operator objects and `__proto__` keys are rejected by schemas; `ORDER BY` comes from an allowlist and `LIKE` input is escaped.
- CORS is an exact allowlist with `Vary: Origin`; cookie routes are CSRF-protected; `helmet` is tuned for a JSON API; the 404 and error bodies share one envelope with no stack traces.
- Login attempts are throttled by IP, account and pair without letting an attacker lock others out; bodies, headers, pages and request time are bounded; the server has explicit header and request timeouts, and a request deadline actually cancels work.
- Server-side URL fetches cannot reach internal addresses (including through redirects and DNS rebinding); file names never come from clients; uploads are decided by their bytes; logs redact credentials and identity headers.
- `npm audit` is part of the routine, with every finding either fixed or recorded with a mitigation and a date; you have read the advisory behind each.
- A forged, replayed or duplicated webhook cannot change an order twice.
- **Labs 7 and 8 pass**: `lab7-check.mjs` and `lab8-check.mjs` report no failures against your running Stockroom.
- You scored at least 28 of 40 in the Day 70 mock interview.

## Lab checkpoint

Stockroom after this phase: `users` with argon2id hashes, `refresh_tokens` with families, `external_identities` and `api_keys`; `/v1/auth/*` (register, login, refresh, logout, logout-all, session routes, OIDC callback against a mock provider); roles and ownership enforced from one policy module; a route inventory; allowlisted sorts and strict schemas; exact CORS, `helmet`, CSRF on session routes; a multi-key login throttle, body limits and server timeouts; an SSRF-safe fetcher and a safe image upload; redacted logs and an `audit` script; a signed, deduplicated payment webhook. Details: [lab/checkpoints.md, W9 and W10](../lab/checkpoints.md#w9--day-63-lab-7-authentication-and-roles).

## Interview material for this phase

- Question banks: [authentication and security](../interview/question-bank-auth-and-security.md), plus the security-related sections of [Express](../interview/question-bank-express.md) and [HTTP and the Node runtime](../interview/question-bank-http-and-node-runtime.md)
- [Tricky questions](../interview/tricky-questions.md) (JWT pitfalls, `404` versus `403`, CORS misconceptions, rate-limit keys)
- [Live coding](../interview/live-coding.md) (the auth middleware and rate limiter tasks)
- [System design](../interview/system-design.md) (authentication service, rate-limiter service, webhook ingestion)

## What comes next

[Phase 4: Production quality](../phase-4-production-quality/README.md). A service that is correct and defended still has to be proven and operated. You will build a test pyramid with Vitest and `supertest`, test against real databases, add structured logging with correlation ids, health checks and graceful shutdown, metrics and tracing, and then run work outside the request with queues, scheduled jobs, containers and deployments. The attack scripts of Phase 3 become the first regression tests of Phase 4.
