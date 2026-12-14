# Day 69: Webhooks: signatures on the raw body, replay protection and idempotent handling

**Day 69 · Phase 3: Authentication and security · Week 10 · Level: Mid**

## Goal

By the end of today you can:

- explain what a **webhook** is and why the receiver must treat it as untrusted input from the internet;
- verify an **HMAC signature over the raw request bytes** in Express 5, in constant time, with a timestamp window and secret rotation;
- make the handler **idempotent** with a dedupe table and a conditional state change, so retries, duplicates, parallel deliveries and out-of-order events cannot double-apply an effect;
- choose correct **status codes** (what makes the provider retry and what does not) and keep the handler fast.

## Recall (10 min)

1. (Day 22) Why must a raw-body route be mounted before `express.json()`, and what is `req.body` for a `Content-Type: application/json` request that reached the raw parser?
2. (Day 57) Which function compares two secrets in constant time, and what must be true of its arguments?
3. (Day 34) What does an idempotency key let a server do when the same request arrives twice?

<details>
<summary>Answers</summary>

1. Body parsers consume the request stream once; if `express.json()` ran first, the original bytes are gone and `req.body` is a parsed object. Mounted on the route before the global parser, `express.raw({ type: 'application/json' })` leaves `req.body` as a `Buffer` of the exact bytes received.
2. `crypto.timingSafeEqual`, with two `Buffer`s of the same length (compare fixed-size digests, and check the lengths first because it throws on a mismatch).
3. Recognize the repeat and return the stored result (or do nothing) instead of applying the effect again.

</details>

## Concept (25 min)

> Everything numbered below was run: an Express 5.3 route with `express.raw`, HMAC-SHA256 from `node:crypto`, and Prisma 6.19 transactions against PGlite (WebAssembly PostgreSQL) with a one-connection pool, so the parallel-delivery test shows the logic but **not** true multi-connection lock waiting (I describe what PostgreSQL does there). No real payment provider was used; the signature format is modelled on common providers (a timestamp plus one or more `v1=` HMACs), and I give it my own header name.

### What a webhook is

A **webhook** is an HTTP request that *another system sends to you* when something happens: "payment succeeded", "shipment delivered", "user unsubscribed". You publish a URL, give the provider a secret, and the provider calls you. Compared with polling it is cheap and fast, but it reverses the trust picture of everything so far:

- the caller is **not authenticated by a token** you issued; anyone on the internet can `POST` to your URL;
- the request triggers **side effects** (mark an order as paid, ship goods, grant a subscription), so a forged webhook is a free purchase;
- the provider **retries** on failure, so you will receive the same event more than once, sometimes **in parallel** and sometimes **out of order**.

Three questions therefore decide the design: *Is this really from the provider and unmodified?* (signature), *Is this a fresh message or a recorded one being replayed?* (timestamp and dedupe), *Have I already done this?* (idempotency).

### Signatures: HMAC over the raw body

The provider and you share a secret. For every delivery the provider computes `HMAC-SHA256(secret, signedPayload)` and sends it in a header. You recompute and compare. The format used here (modelled on common providers):

```text
X-Signature: t=1760000000,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
signedPayload = `${t}.${rawBody}`          (timestamp, a dot, the exact bytes received)
```

Why each part matters:

- **The raw bytes.** HMAC covers bytes, not meaning. If you let `express.json()` parse the body and then `JSON.stringify` it again, whitespace, key order and number formatting can differ and the signature will not match; worse, people "fix" that by loosening the check. I measured both failure modes: (a) a route behind a global `express.json()` receives `req.body` as an **object** (`rawAvailable: false`), and (b) a perfectly valid event re-serialized with two-space indentation was rejected with `401` (the signature was computed over the original bytes). Mount the webhook route with `express.raw({ type: 'application/json', limit: '256kb' })` **before** any global JSON parser (Day 22), or capture the bytes with the `verify` callback of `express.json`.
- **The timestamp inside the signed payload.** If the timestamp were only a separate header, an attacker who records one valid request could replay it forever. Because `t` is part of what is signed, it cannot be changed without invalidating the signature, so you can reject deliveries older than a **tolerance** (5 minutes is typical). In my test a correctly signed request with `t` ten minutes in the past answered `401 stale`.
- **Constant-time comparison** (`timingSafeEqual`, Day 57) on decoded digests of equal length; `===` on hex strings leaks how many leading characters matched.
- **Several `v1=` values and several secrets** support **rotation**: during a change the provider signs with both the old and new secret, or you accept two secrets for a while. My test accepted the previous secret (`200`) and rejected an unknown one (`401`).
- **Your own secret per endpoint/provider**, stored like any secret (Day 68), never in the repository, and never logged. Distinguish a *signing secret* (verifies inbound webhooks) from an API key (authenticates your outbound calls).

Some providers sign with asymmetric keys (a public key you fetch, like JWKS, Day 59) or require **mutual TLS** or an **IP allowlist**. IP allowlists and secret URL paths are extra layers, not substitutes for a signature: IP ranges change and paths leak in logs.

### Replay protection: three layers

| Layer | Stops | How |
| --- | --- | --- |
| Signature | forgery and tampering | HMAC over `t.rawBody` |
| Timestamp tolerance | replaying an old captured request | reject `|now − t| > 300 s` (needs reasonably synchronized clocks, NTP) |
| **Dedupe on the event id** | replay *inside* the tolerance window and the provider's own retries | a table with the provider's event id as primary key |

The timestamp check alone cannot stop a replay five seconds later; only remembering **which events you have processed** does. Keep dedupe rows at least as long as the provider's longest retry horizon (often days) plus the tolerance; for payments many teams simply keep them forever.

### Idempotent handling

**At-least-once delivery** is the standard promise: the provider sends until it gets a `2xx`, so duplicates are normal. Make the handler idempotent with **two** independent guards:

1. **Dedupe table**: `INSERT INTO payment_events (provider_event_id, …) VALUES (…) ON CONFLICT (provider_event_id) DO NOTHING RETURNING …`. If a row came back, this delivery is new; if not, it is a duplicate, answer `200` and do nothing.
2. **Conditional state change**: the business update itself is guarded by the state: `UPDATE orders SET status = 'paid' … WHERE id = $1 AND status = 'pending' RETURNING id`. If the order is not pending (already paid, cancelled), nothing changes. This protects when the same payment arrives under a **different event id** (providers sometimes re-emit), or when two different events race.

Put both in **one database transaction** so there is no state in which "the event is recorded but the effect is not" (a crash between them would drop the payment forever, because the retry would be seen as a duplicate) or the reverse. Under concurrency PostgreSQL makes the second `INSERT ... ON CONFLICT DO NOTHING` on the same key **wait** for the first transaction to finish; if it commits, the second sees the conflict and does nothing, if it rolls back, the second proceeds. That is why the unique key, not an application-level "SELECT then INSERT", is the guard (the check-then-act race of Day 41).

My handler and what it answered (Express 5.3 + Prisma 6.19 + PGlite, one connection):

| # | Delivery | Response |
| --- | --- | --- |
| 1 | valid signed event | `200 order-paid` |
| 2 | exactly the same event again (a retry) | `200 duplicate`, no second effect |
| 3 | body edited (`1000` to `1`), old header | `401 bad-signature` |
| 4 | signed with an unknown secret | `401 bad-signature` |
| 5 | correct signature, timestamp 10 minutes old | `401 stale` |
| 6 | no signature header | `401 malformed` |
| 7 | signed with the *previous* secret (rotation) | `200 order-paid` |
| 8 | **new** event id for an already paid order | `200 no-op-order-not-pending` |
| 9 | the same JSON re-serialized with indentation | `401 bad-signature` |
| 10 | five **parallel** deliveries of one new event | one `order-paid`, four `duplicate` |

At the end of the run 3 orders were paid in the database and exactly 4 event rows existed for the 4 distinct accepted events of that script; no order was paid twice. (The standalone simulator in the code section produced the same picture with 12 checks.)

### Status codes: what makes the provider retry

| Situation | Respond | Provider's reaction |
| --- | --- | --- |
| Valid, processed | `200` (or `204`) with a tiny body | done |
| Duplicate | `200` | done; **never** answer a duplicate with an error, or it retries forever |
| Bad or missing signature, stale timestamp | `401` (or `400`) | usually **no** retry or alerts you; do not reveal why in detail |
| Malformed but correctly signed payload | `400`/`422` | provider's bug; log loudly (retrying will not help) |
| Event type you do not handle | `200` (acknowledge and ignore) | done; otherwise the provider retries events you will never handle |
| Your database is down, a dependency failed | `5xx` (`503`) | **retries** with backoff: exactly what you want for transient errors |

Answer **fast**, within a few seconds (providers time out and retry): verify, record, apply the small state change, and **hand heavy work to a queue** (send the e-mail, generate the invoice): Day 85 covers queues, and Day 123 the transactional outbox, which solves "update the database *and* publish a job atomically". If you do the heavy work inline and time out, the provider retries and your dedupe row (committed or not) decides what happens: another reason to commit the dedupe row and the state change together and enqueue after commit.

### Ordering and semantics

Events can arrive **out of order** (`payment.failed` after `payment.succeeded` for a retried charge, or `order.updated` v2 before v1). Do not assume order: make transitions **monotonic** (a state machine that refuses illegal moves), compare an event's version or `created` timestamp with what you store, or fetch the current state from the provider's API when an event looks stale. Treat the event as a **notification** when in doubt: some designs ignore the body and re-fetch the resource by id from the provider over an authenticated API call, which also removes the need to trust the payload contents.

Also validate the **payload** (Zod, Day 31) after the signature check: a validly signed event can still have a shape you did not expect, and a signed amount must be compared with *your* record of the order (never trust `amount` from the webhook to decide what the customer owes).

An **anomaly** such as "payment succeeded for an order that is already cancelled" (my case 8 with a cancelled order) needs a human or a compensating action (refund), so record it and alert rather than throwing: an exception would turn into `500`, and the provider would retry something that can never succeed.

### Sending webhooks yourself (briefly)

If *you* send webhooks to customers, you are the provider: sign with a per-customer secret, include a timestamp and a unique event id, retry with exponential backoff and jitter, give a delivery log and a manual replay button, time out your own calls (Day 67), and never send to internal addresses (SSRF, Day 68: the customer's URL is attacker-controlled input).

## Code (20 min)

### Signature verification

```ts
// src/lib/webhook-signature.ts
import { createHmac, timingSafeEqual } from 'node:crypto';

export type SignatureVerdict = 'ok' | 'malformed' | 'stale' | 'bad-signature';

export function verifySignature(raw: Buffer, header: string | undefined, secrets: string[], toleranceSeconds = 300, nowSeconds = Date.now() / 1000): SignatureVerdict {
  const items = (header ?? '').split(',').map((p) => p.trim());
  const t = Number(items.find((p) => p.startsWith('t='))?.slice(2));
  const signatures = items.filter((p) => p.startsWith('v1=')).map((p) => p.slice(3));
  if (!Number.isFinite(t) || signatures.length === 0) return 'malformed';
  if (Math.abs(nowSeconds - t) > toleranceSeconds) return 'stale';
  for (const secret of secrets) {
    const expected = createHmac('sha256', secret).update(`${t}.`).update(raw).digest();     // the exact bytes, not a re-serialized object
    for (const hex of signatures) {
      const got = Buffer.from(hex, 'hex');
      if (got.length === expected.length && timingSafeEqual(got, expected)) return 'ok';
    }
  }
  return 'bad-signature';
}
```

### The migration

```sql
-- prisma/migrations/…_payment_events/migration.sql
ALTER TABLE orders ADD COLUMN paid_at timestamptz;
CREATE TABLE payment_events (
  provider_event_id text PRIMARY KEY,                   -- the provider's event id: the dedupe key
  type              text NOT NULL,
  order_id          uuid,
  received_at       timestamptz NOT NULL DEFAULT now(),
  processed_at      timestamptz,
  outcome           text NOT NULL DEFAULT 'received'    -- 'order-paid', 'no-op-order-not-pending', 'ignored-type', …
);
CREATE INDEX payment_events_received_idx ON payment_events (received_at);   -- for retention jobs
```

### The route

```ts
// src/modules/webhooks/payments.webhook.ts
const eventSchema = z.object({
  id: z.string().min(1).max(128),
  type: z.string().min(1).max(64),
  data: z.object({ orderId: z.string().uuid(), amountMinor: z.number().int().nonnegative().optional() }).passthrough(),
});

// in app.ts: mounted BEFORE app.use(express.json())
router.post('/webhooks/payments', express.raw({ type: 'application/json', limit: '256kb' }), async (req, res) => {
  const raw = req.body;
  if (!Buffer.isBuffer(raw)) throw new AppError(400, 'EXPECTED_RAW_BODY', 'Content-Type must be application/json');   // Express 5: req.body is undefined if no parser matched
  const verdict = verifySignature(raw, req.get('x-signature'), config.PAYMENT_WEBHOOK_SECRETS);                         // current secret first, previous during rotation
  if (verdict !== 'ok') { logger.warn({ verdict }, 'webhook rejected'); throw new AppError(401, 'INVALID_SIGNATURE', 'Invalid signature'); }
  const parsed = eventSchema.safeParse(JSON.parse(raw.toString('utf8')));                                                // JSON.parse errors map to 400 in the error handler
  if (!parsed.success) throw new AppError(422, 'INVALID_EVENT', 'Unsupported event shape');
  const event = parsed.data;

  const outcome = await prisma.$transaction(async (tx) => {
    const inserted = await tx.$queryRaw<{ provider_event_id: string }[]>`
      INSERT INTO payment_events (provider_event_id, type, order_id)
      VALUES (${event.id}, ${event.type}, ${event.data.orderId}::uuid)
      ON CONFLICT (provider_event_id) DO NOTHING
      RETURNING provider_event_id`;
    if (inserted.length === 0) return 'duplicate';                                  // seen before: acknowledge, do nothing

    let result = 'ignored-type';
    if (event.type === 'payment.succeeded') {
      const updated = await tx.$queryRaw<{ id: string }[]>`
        UPDATE orders SET status = 'paid', paid_at = now(), updated_at = now()
        WHERE id = ${event.data.orderId}::uuid AND status = 'pending'
        RETURNING id`;
      result = updated.length ? 'order-paid' : 'no-op-order-not-pending';           // already paid or cancelled: record, do not fail
    }
    await tx.$executeRaw`UPDATE payment_events SET processed_at = now(), outcome = ${result} WHERE provider_event_id = ${event.id}`;
    return result;
  });

  if (outcome === 'order-paid') await jobs.enqueue('send-receipt', { orderId: event.data.orderId });        // after commit; Day 85, outbox Day 123
  if (outcome === 'no-op-order-not-pending') logger.warn({ eventId: event.id, orderId: event.data.orderId }, 'payment event for an order that is not pending');
  res.status(200).json({ received: true, verdict: outcome });
});
```

> **Express 4 vs 5:** in Express 5, if no body parser matched the request's content type, `req.body` is `undefined`; in Express 4 it defaulted to `{}`. The `Buffer.isBuffer` check above therefore catches a request sent with a wrong `Content-Type` instead of silently verifying an empty body (Day 26).

Secrets come from validated configuration: `PAYMENT_WEBHOOK_SECRETS` as a comma-separated list, newest first (Day 33). In logs record the verdict and the event id, never the signature header's value or the body.

### The provider simulator

```js
// scripts/webhook-sim.mjs: plays the payment provider. Usage:
//   WEBHOOK_SECRET=whsec_current node scripts/webhook-sim.mjs <orderIdA> <orderIdB> <orderIdC> [baseUrl]
// Each order id must belong to a PENDING order. Exit code 1 if any expectation fails.
import { createHmac } from 'node:crypto';
const [A, B, C, base = 'http://localhost:3000'] = process.argv.slice(2);
const SECRET = process.env.WEBHOOK_SECRET ?? 'whsec_current';
const OLD_SECRET = process.env.WEBHOOK_PREVIOUS_SECRET;           // set it to test rotation
if (!A || !B || !C) { console.error('usage: node scripts/webhook-sim.mjs <orderIdA> <orderIdB> <orderIdC> [baseUrl]'); process.exit(2); }
let failed = 0;
const sign = (body, { t = Math.floor(Date.now() / 1000), secret = SECRET } = {}) => `t=${t},v1=${createHmac('sha256', secret).update(`${t}.${body}`).digest('hex')}`;
const send = async (body, signature) => { const r = await fetch(`${base}/v1/webhooks/payments`, { method: 'POST', headers: { 'content-type': 'application/json', ...(signature ? { 'x-signature': signature } : {}) }, body }); return { status: r.status, json: await r.json().catch(() => ({})) }; };
const expect = (name, got, status, verdict) => { const ok = got.status === status && (verdict === undefined || got.json.verdict === verdict); console.log(`${ok ? 'ok  ' : 'FAIL'} ${name} -> ${got.status} ${got.json.verdict ?? got.json.error ?? ''}${ok ? '' : `  (wanted ${status} ${verdict ?? ''})`}`); if (!ok) failed++; };
const evt = (id, orderId, type = 'payment.succeeded') => JSON.stringify({ id, type, data: { orderId, amountMinor: 1000 } });
const run = Date.now().toString(36);                                // unique event ids per run

const e1 = evt(`evt_${run}_1`, A);
expect('valid event pays the order', await send(e1, sign(e1)), 200, 'order-paid');
expect('same event delivered again is a no-op', await send(e1, sign(e1)), 200, 'duplicate');
expect('tampered body with the old signature is rejected', await send(e1.replace('1000', '1'), sign(e1)), 401);
expect('wrong secret is rejected', await send(e1, sign(e1, { secret: 'whsec_attacker' })), 401);
expect('missing signature header is rejected', await send(e1, undefined), 401);
expect('timestamp 10 minutes old is rejected', await send(e1, sign(e1, { t: Math.floor(Date.now() / 1000) - 600 })), 401);
expect('re-serialized JSON no longer matches the signature', await send(JSON.stringify(JSON.parse(e1), null, 2), sign(e1)), 401);
const e2 = evt(`evt_${run}_2`, A);
expect('new event id for an already paid order changes nothing', await send(e2, sign(e2)), 200, 'no-op-order-not-pending');
const e3 = JSON.stringify({ id: `evt_${run}_3`, type: 'payment.succeeded' });
expect('well-signed but malformed event -> 422', await send(e3, sign(e3)), 422);
const e4 = evt(`evt_${run}_4`, B, 'customer.created');
expect('unknown event type is acknowledged and ignored', await send(e4, sign(e4)), 200, 'ignored-type');
const e5 = evt(`evt_${run}_5`, C);
const parallel = await Promise.all(Array.from({ length: 5 }, () => send(e5, sign(e5))));
const verdicts = parallel.map((r) => r.json.verdict).sort();
const okPar = parallel.every((r) => r.status === 200) && verdicts.filter((v) => v === 'order-paid').length === 1 && verdicts.filter((v) => v === 'duplicate').length === 4;
console.log(`${okPar ? 'ok  ' : 'FAIL'} five parallel deliveries -> exactly one order-paid, four duplicates (${verdicts.join(', ')})`); if (!okPar) failed++;
if (OLD_SECRET) { const e6 = evt(`evt_${run}_6`, B); expect('previous secret still accepted during rotation', await send(e6, sign(e6, { secret: OLD_SECRET })), 200); }
console.log(`\n${failed ? 'FAILED' : 'PASSED'}: ${failed} failure(s)`);
process.exit(failed ? 1 : 0);
```

I ran this simulator against a stand-in server built from the route above (Express 5.3, Prisma 6.19 and PGlite); it printed 12 `ok` lines and `PASSED: 0 failure(s)` (with the rotation case enabled), and the database then held 3 paid orders and 5 event rows. It has not been run against a real Stockroom, and the five parallel deliveries ran over a single database connection.

## Build (20 min)

**Goal:** Stockroom accepts payment webhooks safely: authentic, fresh, and applied exactly once.

**Steps**

1. Add the migration (`paid_at`, `payment_events`) and the matching Prisma model (or keep the raw SQL; the course's Day 45 rules apply: expand-only, committed migration folder). Add `PAYMENT_WEBHOOK_SECRETS` to the validated config and `.env.example` with a fake value.
2. Implement `verifySignature` and unit tests: valid, tampered body, wrong secret, stale, future timestamp (`t` ten minutes ahead is also stale), malformed header, two `v1` entries, two secrets, and an odd-length hex signature (must not throw).
3. Mount the webhook route **before** `express.json()`; implement the transactional handler above. Map `JSON.parse` failure on a signed body to `400 INVALID_JSON`.
4. Run `scripts/webhook-sim.mjs` against your server with three fresh pending orders. Fix anything that fails.
5. **Prove the transaction matters.** Temporarily split the handler into two separate statements outside a transaction (insert the event, *then* update the order) and make the second step throw once; show that a retry then reports `duplicate` while the order is still `pending` (a lost payment). Restore the transaction and show the retry succeeds. (This is the same lesson as Day 60's grace-window race.)
6. **Order of operations.** Add a cancelled order and send `payment.succeeded` for it; show the `no-op-order-not-pending` outcome, the warning log, and that the response is still `200`. Write in `notes/day-069.md` what a human or job should do with that anomaly (refund, ticket).
7. Add a retention job idea to `notes/day-069.md`: how long you keep `payment_events` rows and why that must exceed the provider's retry window.
8. Make the handler enqueue the receipt job after commit (a stub function is enough until Day 85) and explain which failure the outbox pattern of Day 123 will close.
9. Add the route to the route inventory (Day 64) as `public` with owner and tag `sensitive-flow`; run `scripts/audit-basics.mjs` and the authorization matrix to confirm nothing else became public.
10. Update `docs/security-findings.md`: webhook endpoint, secret rotation procedure, replay window, and what is **not** covered (IP allowlisting, provider re-fetch).

**Acceptance criteria**

```bash
node scripts/webhook-sim.mjs $A $B $C                       # PASSED: 0 failure(s)
psql "$DATABASE_URL" -c "select outcome, count(*) from payment_events group by 1 order by 1"   # order-paid x2, ignored-type x1, no-op-order-not-pending x1 (counts depend on the run)
psql "$DATABASE_URL" -c "select id, status, paid_at is not null as paid from orders where id in ('$A','$C')"     # both 'paid', each paid exactly once
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/webhooks/payments -H 'Content-Type: application/json' -d '{"id":"x"}'   # 401 (no signature)
curl -s -o /dev/null -w '%{http_code}\n' -X POST localhost:3000/v1/webhooks/payments -H 'Content-Type: text/plain' -d 'hi'                   # 400 or 401, never 200
```

<details>
<summary>Solution notes</summary>

- **Why `await` the transaction before enqueueing.** If you enqueue first and the transaction rolls back, a worker may process an event whose effect was never applied. Enqueue after commit; the remaining gap (a crash between commit and enqueue) is what the outbox closes.
- **`status = 'pending'` as part of the update.** The guard is the same pattern as Day 41's conditional `UPDATE`; it is what makes a *different* event id for the same payment harmless.
- **Which secret to try first.** Newest first; the loop tries both, and the comparison is constant time per secret. After the provider switches, remove the old one and deploy.
- **`timingSafeEqual` throws on unequal lengths.** That is why the code checks `got.length === expected.length` first; a short or odd-length hex string simply fails.
- **Do not log the raw body of payment events.** It can contain personal and financial data; log the event id, type and outcome.
- **Clock skew.** If your server clock is wrong by more than the tolerance, all webhooks fail with `stale`; monitor the rate of `stale` verdicts and keep NTP running.
- **Real concurrency.** With several connections PostgreSQL serializes the duplicate inserts on the primary key; to see it, open two `psql` sessions, `BEGIN; INSERT … ('evt_x')` in both, and watch the second block until the first commits.

</details>

## Pitfalls

- **Parsing the body before verifying**, then verifying a re-serialized object.
- **No timestamp check** (replay forever) or a timestamp that is not part of the signed payload.
- **Comparing signatures with `===`**, or letting `timingSafeEqual` throw into a `500`.
- **A single secret with no rotation plan**; secrets in the repository or logs.
- **No dedupe**, or dedupe with `SELECT` then `INSERT` (race), or dedupe in memory (lost on restart, wrong with several instances).
- **Dedupe row and effect in different transactions**, so a failure loses the event forever.
- **Answering duplicates or unknown event types with errors**, producing endless retries.
- **Doing slow work inline** until the provider times out and retries mid-processing.
- **Trusting the amount or the order id in the payload** instead of your own records.
- **Assuming event order** or that "created" implies "after".
- **Treating the endpoint as authenticated because the URL is secret.**
- **Returning detailed verification errors** (which part failed) to unauthenticated callers.
- **Using `req.body` from a global JSON parser** and "fixing" signature mismatches by loosening or skipping verification.

## Interview corner

**1. [J] What is a webhook and how does it differ from polling?**
A webhook is an HTTP callback: the provider sends your endpoint a request when an event happens. Polling means you repeatedly ask. Webhooks are faster and cheaper but require a public endpoint, authentication of the sender, and handling of retries and duplicates.
*Follow-up: how do you know the request is really from the provider?* Verify a signature (HMAC with a shared secret, or a public-key signature) over the raw body.

**2. [M] How do you verify a webhook signature in Express and what is the common pitfall?**
Read the raw body with `express.raw` (before any JSON parser), compute `HMAC-SHA256(secret, timestamp + '.' + rawBody)`, compare with the header value using `timingSafeEqual`, check the timestamp tolerance, then parse the JSON. The pitfall is verifying a parsed-and-re-stringified body, which differs from the bytes that were signed.
*Follow-up: what if I must keep a global `express.json()`?* Use its `verify` callback to store the raw buffer on the request, and verify against that.

**3. [M] How do you protect against replay attacks?**
Include a timestamp in the signed payload and reject messages outside a short window, and store processed event ids (unique key) so a replay inside the window is ignored. The signature alone proves authenticity, not freshness.
*Follow-up: how long do you keep the event ids?* Longer than the provider's retry window plus the tolerance; for financial events often indefinitely.

**4. [M] How do you make a webhook handler idempotent?**
Record the provider's event id under a unique constraint with `INSERT ... ON CONFLICT DO NOTHING` and skip duplicates; make the state change itself conditional (`UPDATE ... WHERE status = 'pending'`); do both in one transaction; return `200` for duplicates.
*Follow-up: why two guards?* The event-id guard handles retries of the same event; the conditional update handles the same business fact arriving under different ids or racing events.

**5. [M] When should the handler return a non-2xx status?**
`401` for a bad signature (no point retrying); `400`/`422` for a broken payload; `5xx` for transient failures such as a database outage, so the provider retries. A handled event, a duplicate, or an event type you ignore is `2xx`.
*Follow-up: what happens if you return `500` for a bug that never goes away?* The provider retries on a schedule, then gives up or disables the endpoint; alert on repeated failures.

**6. [S] Design the end-to-end flow for payment webhooks that must never double-ship or lose an order.**
Verify signature and timestamp on the raw body; validate the schema; in one transaction insert the event (unique id) and apply a guarded state transition (`pending` to `paid`) and write an outbox row for "ship order"; commit; respond `200` quickly; a worker reads the outbox and ships idempotently (a shipment keyed by order id); handle out-of-order and anomalous events with a state machine, alerts and a reconciliation job that compares your orders with the provider's records daily; rotate secrets with two active; monitor rates of `stale`, `bad-signature`, `duplicate` and processing latency.
*Follow-up: why reconcile if you have all of that?* Webhooks can be dropped, disabled or delayed beyond the retry window; a periodic comparison with the provider's list is the safety net.

**7. [S] You send webhooks to customers. What must your system guarantee and what can you not?**
You can guarantee signed, timestamped, uniquely identified deliveries with retries and backoff, delivery logs and manual replay; you cannot guarantee exactly-once or ordering. Customers must dedupe by event id. Protect your own infrastructure: SSRF-safe delivery to their URLs, timeouts, per-customer concurrency limits and circuit breakers for dead endpoints.
*Follow-up: why not wait for the customer's response before committing your own state?* Their latency and failures would become yours; deliver asynchronously from an outbox.

## In a real codebase

This service has **no inbound webhooks** (a search of `src/` finds none: its inputs are gRPC pulls from MarketDataHub, HTTP pulls from fipiran and SEBA, and the gateway-authenticated REST API), so the lesson's code has no direct counterpart, but three things in the repository are the same ideas in other clothes.

First, **idempotent, at-least-once processing**: CLAUDE.md §6 describes the sync pipelines as "every step is idempotent, so a pipeline resumes from the DB", with upserts and a `SyncRun` row per run; that is the same discipline as today's dedupe-plus-conditional-update, applied to jobs that Temporal may retry. Second, the **shared-secret check** in [src/middlewares/diagnostics-key.ts](../../../../src/middlewares/diagnostics-key.ts) (SHA-256 digests compared with `timingSafeEqual`, and the route answers `404` when no key is configured) is today's constant-time comparison and "fail closed when unconfigured" in 20 lines. Third, the body-parser order in [src/app.ts](../../../../src/app.ts): `express.json()` is mounted globally at line 17, **before** every router, so a future webhook route could not obtain the raw bytes without either mounting its own `express.raw` route above that line or switching the global parser to `express.json({ verify })` to keep the buffer; that ordering is exactly the trap of the signature check. Note also that `/api/admin` (sync triggers) is open by an explicit comment (Day 62): if an external system ever called it as a webhook, it would need all the checks above.

## Further reading

- Stripe documentation, "Check the webhook signatures" (a widely copied timestamp-plus-HMAC design): https://docs.stripe.com/webhooks#verify-events
- Standard Webhooks specification (an open signing standard): https://www.standardwebhooks.com/
- OWASP, "Webhook security" discussion in the API Security materials and the "Unsafe Consumption of APIs" item: https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/
- Node.js documentation, `crypto.createHmac` and `crypto.timingSafeEqual`: https://nodejs.org/api/crypto.html
- PostgreSQL documentation, `INSERT ... ON CONFLICT`: https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT
- GitHub documentation, "Validating webhook deliveries" (the `sha256=` HMAC header variant): https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries

Next: [Day 70: Review and Lab 8](day-070-review-lab-8.md)
