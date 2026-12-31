# Payment Engineering: Data, Gateways, UPI & Operations (Part 2)

> **Quick Summary:** Production engineering patterns for payment systems. This guide covers card anatomy, frontend tokenization, idempotency, double-entry ledgers, 3DS2, chargebacks, STIP, and recurring mandates.

> **Navigation**: **[Part 1: Cards, UPI, Gateways & Switching](Payment_Systems_Part1_Cards_UPI_Gateways_and_Switching.md)** | **[Part 2: Engineering, Security & Operations](Payment_Systems_Part2_Engineering_Security_and_Operations.md)** | **[Part 3: Concurrency, Edge Cases & Providers](Payment_Systems_Part3_Concurrency_Edge_Cases_and_Providers.md)**

---

## Table of Contents

- [1. Anatomy of a Card (PAN, BIN, Luhn, 4 CVV Types)](#1-anatomy-of-a-card-pan-bin-luhn-4-cvv-types)
  - [PAN Breakdown (ISO/IEC 7812)](#pan-breakdown-isoiec-7812)
  - [The 4 Distinct Flavors of CVV / CVC](#the-4-distinct-flavors-of-cvv--cvc)
- [2. Frontend Engineering: Cards, Tokenization \& UPI Checkout](#2-frontend-engineering-cards-tokenization--upi-checkout)
  - [Frontend Rules and Production Validation](#frontend-rules-and-production-validation)
  - [Accessible Checkout and Payment Timer UX (WCAG 2.2 AA)](#accessible-checkout-and-payment-timer-ux-wcag-22-aa)
- [3. Backend Engineering: Idempotency, Ledgers \& Webhooks](#3-backend-engineering-idempotency-ledgers--webhooks)
  - [Flow 3A: Card \& Generic Gateway Backend Flow](#flow-3a-card--generic-gateway-backend-flow)
  - [Flow 3B: UPI / NPCI Backend Flow (Separate Rail)](#flow-3b-upi--npci-backend-flow-separate-rail)
  - [Production Code Patterns](#production-code-patterns)
- [4. Complete Data \& Protocol Translation Matrix](#4-complete-data--protocol-translation-matrix)
- [5. 3D Secure 2.0 (3DS2) \& SCA: Frictionless vs Challenge](#5-3d-secure-20-3ds2--sca-frictionless-vs-challenge)
- [6. Chargeback \& Dispute Lifecycle](#6-chargeback--dispute-lifecycle)
- [7. High Availability (STIP) \& Offline Modes (SAF)](#7-high-availability-stip--offline-modes-saf)
  - [Stand-In Processing (STIP)](#stand-in-processing-stip)
  - [Offline Floor Limits \& Store-and-Forward (SAF)](#offline-floor-limits--store-and-forward-saf)
- [8. Essential ISO 8583 Fields \& Payment Economics (MDR)](#8-essential-iso-8583-fields--payment-economics-mdr)
  - [Who Takes What on a USD 100 Card Purchase? (2.8% MDR)](#who-takes-what-on-a-usd-100-card-purchase-28-mdr)
- [9. Auto-Debit, Subscriptions \& Mandates (Card MIT \& UPI AutoPay)](#9-auto-debit-subscriptions--mandates-card-mit--upi-autopay)
  - [Gateway Vault Tokens vs. Network Tokens vs. Account Updater](#gateway-vault-tokens-vs-network-tokens-vs-account-updater)
  - [Card CIT vs. MIT \& UPI AutoPay](#card-cit-vs-mit--upi-autopay)
  - [End-to-End Auto-Debit Lifecycle (CIT Setup to MIT Renewal)](#end-to-end-auto-debit-lifecycle-cit-setup-to-mit-renewal)
  - [Handling Failed Auto-Debits (Dunning \& Account Updater)](#handling-failed-auto-debits-dunning--account-updater)
- [10. Edge-Case Q\&A \& Summary Cheat Matrix](#10-edge-case-qa--summary-cheat-matrix)
  - [Edge-Case Q\&A](#edge-case-qa)
    - [Q1: A user clicks "Pay" twice or the gateway times out on a charge. How do you prevent double charging?](#q1-a-user-clicks-pay-twice-or-the-gateway-times-out-on-a-charge-how-do-you-prevent-double-charging)
    - [Q2: Why can a webhook arrive before your synchronous payment-intent HTTP response returns?](#q2-why-can-a-webhook-arrive-before-your-synchronous-payment-intent-http-response-returns)
    - [Q3: How does Netflix keep charging your card after your old plastic card expires?](#q3-how-does-netflix-keep-charging-your-card-after-your-old-plastic-card-expires)
  - [Summary Cheat Matrix](#summary-cheat-matrix)

---

## 1. Anatomy of a Card (PAN, BIN, Luhn, 4 CVV Types)

A 13-to-19-digit card number (**PAN**) encodes the network, issuing bank, customer account, and a local checksum digit.

```mermaid
flowchart TD
    accTitle: PAN structure under ISO/IEC 7812
    accDescr: Breakdown of valid example PAN 4111 2200 1234 5676 into MII, BIN/IIN, account ID, and Luhn check digit.
    PAN["PAN: 4111 2200 1234 5676 (Luhn valid)"]
    MII["Digit 1: MII (4 = Visa)"]
    BIN["Digits 1-8: BIN / IIN (Bank & Card Tier)"]
    ACC["Digits 9-15: Account ID (Customer Sub-Account)"]
    LUHN["Last Digit: Luhn Checksum (6, Mod-10 valid)"]

    PAN --> MII --> BIN --> ACC --> LUHN
```

### PAN Breakdown (ISO/IEC 7812)

- **MII (Digit 1):** `3` = Amex/Diners, `4` = Visa, `5` or `2` (`2221`-`2720`) = Mastercard, `6` = Discover/RuPay/UnionPay (RuPay also uses `81`, `82`, and `508` prefixes).
- **BIN / IIN (First 6 to 8 digits):** Upgraded from 6 to 8 digits in April 2022. Identifies the issuing bank, card tier, and country.
- **Account Identifier (Middle digits):** Maps to the customer account inside the issuing bank Core Banking System (CBS).
- **Luhn Check Digit (Last digit):** Uses Mod-10 checksum math to catch typing errors locally before any network call.

### The 4 Distinct Flavors of CVV / CVC

| CVV Variant           | Where It Lives                              | Where It Is Used                 | How It Prevents Fraud                                                                     |
| :-------------------- | :------------------------------------------ | :------------------------------- | :---------------------------------------------------------------------------------------- |
| **CVV1 / CVC1**       | Encoded on **Magstripe Track 2**            | In-person swipe                  | Verifies that the magnetic stripe is unaltered.                                           |
| **CVV2 / CVC2 / CID** | **Printed ink** on back (or front for Amex) | Online Card-Not-Present checkout | Proves physical possession. **MUST NOT** be stored after auth (PCI-DSS v4.0 Req 3.3.1.2). |
| **iCVV**              | Inside **EMV Chip memory**                  | In-person chip insert            | Computed with Service Code `999`. If copied to magstripe, Track 2 validation fails.       |
| **dCVV / CVC3**       | Generated per tap by **NFC / Apple Pay**    | Contactless tap                  | One-time dynamic value tied to transaction counter (`ATC`).                               |

---

## 2. Frontend Engineering: Cards, Tokenization & UPI Checkout

Modern frontends never send raw card numbers to their own backend servers. They isolate card inputs inside gateway-hosted iframes to stay in **PCI-DSS SAQ-A** scope.

```mermaid
flowchart TD
    accTitle: Hosted iframe tokenization flow
    accDescr: Linear 5-step SAQ-A flow showing the gateway iframe validating BIN and Luhn internally, vaulting card data, and returning only a safe token to the merchant app.
    F1["1. Browser loads cross-origin Gateway iframe (PCI-DSS SAQ-A)"]
    F2["2. Gateway SDK inside iframe runs BIN lookup and Luhn check"]
    F3["3. Iframe emits safe metadata (brand, valid) via postMessage"]
    F4["4. Gateway vault tokenizes card and returns token pm_1N4..."]
    F5["5. App sends POST /checkout (orderId + token pm_1N4, zero raw PAN)"]

    F1 --> F2 --> F3 --> F4 --> F5
```

### Frontend Rules and Production Validation

1. **Hosted Fields & CSP/SRI (PCI-DSS v4.0.1):** Load gateway SDKs inside isolated cross-origin iframes. Under PCI-DSS v4.0.1 FAQ 1588, SAQ-A relies on gateway written confirmation or client-side script protections (`CSP`/`SRI`). Parent JS never reads raw PAN.
2. **Local Luhn Validation (SAQ-D / Custom Forms Only):** For SAQ-A hosted iframes, let the gateway SDK run Luhn inside the iframe. Use this helper only on server-side or PCI Level 1 custom inputs:

   ```javascript
   function isValidLuhn(rawPan) {
     const pan = String(rawPan).replace(/\D/g, '');
     if (!/^\d{13,19}$/.test(pan)) return false;

     let sum = 0;
     let alternate = false;
     for (let i = pan.length - 1; i >= 0; i--) {
       let n = parseInt(pan.charAt(i), 10);
       if (alternate) {
         n *= 2;
         if (n > 9) n -= 9;
       }
       sum += n;
       alternate = !alternate;
     }
     return sum % 10 === 0;
   }
   ```

3. **UPI Intent (Mobile):** Open a `upi://pay?pa=...&am=...&tr=...` deep link to launch the payer UPI app. Then poll `GET /orders/{id}/status` or subscribe to a WebSocket.
4. **UPI Dynamic QR (Desktop Web):** Render a single-use QR code tied to the order ID. Poll `GET /orders/{id}/status` every 2 to 3 seconds until the webhook updates the order.

### Accessible Checkout and Payment Timer UX (WCAG 2.2 AA)

1. **Label inputs and iframes.** Give every hosted card iframe a clear `title` attribute (for example, `title="Card number"`). Link validation errors to inputs with `aria-describedby` and `aria-invalid="true"`.
2. **Pair color with text and icons.** Do not mark checkout statuses or seat states (`AVAILABLE`, `HELD`, `CONFIRMED` — see Part 3) with color alone. Include a visible label or icon and meet 4.5:1 text contrast.
3. **Throttle timer announcements (WCAG 2.2.1).** Announce countdown updates with `aria-live="polite"` at key milestones only (60 s and 10 s). Cite the *Essential* real-time inventory exception or provide a time-extend control.
4. **Prevent duplicate clicks accessibly.** When payment starts, set `aria-busy="true"` and `aria-disabled="true"` (keeps focus). Ignore click/`Enter`/`Space` events on the button and guard the `<form>` `submit` handler while busy. Update the label (for example, `Processing payment...`).
5. **Trap focus inside 3DS2 and OTP modals.** Add `role="dialog"`, `aria-modal="true"`, and `aria-labelledby`. Move focus into the dialog, trap `Tab` inside it, and restore focus on close.
6. **Respect reduced motion.** Disable pulsing timer bars and spinning loaders when `prefers-reduced-motion: reduce` matches.

---

## 3. Backend Engineering: Idempotency, Ledgers & Webhooks

The backend acquires atomic locks to prevent double charges, writes double-entry ledger rows, and verifies webhooks with constant-time HMAC checks.

### Flow 3A: Card & Generic Gateway Backend Flow

```mermaid
flowchart TD
    accTitle: Card and generic gateway backend flow
    accDescr: Linear 8-step flow showing card tokenization, atomic idempotency lock, gateway call to card rail, database transaction, and asynchronous webhook reconciliation.
    S1["1. Frontend tokenizes card with Gateway -> token pm_1029"]
    S2["2. Frontend calls POST /checkout (orderId, pm_1029, Idempotency-Key)"]
    S3["3. Backend locks Idempotency-Key as IN_PROGRESS (atomic DB insert)"]
    S4["4. Backend calls Gateway POST /payment_intents (same key)"]
    S5["5. Gateway routes to Card Network (ISO 8583) or ACH -> Approved"]
    S6["6. Single DB TX: mark order PAID, write ledger, mark key COMPLETED"]
    S7["7. Backend returns 201 Created to Frontend"]
    S8["8. Async webhook arrives -> verify HMAC + dedup event_id -> reconcile DB"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    S3 -. "Key exists" .-> E1["Return 409 Conflict or cached response"]
```

### Flow 3B: UPI / NPCI Backend Flow (Separate Rail)

UPI does not use card tokenization or `pm_1029` tokens. The backend anchors each attempt to a unique merchant transaction reference (`tr` / `merchant_txn_id`) and resolves final status through NPCI callbacks plus `ReqChkTxn`.

```mermaid
flowchart TD
    accTitle: UPI and NPCI backend flow
    accDescr: Linear 7-step backend flow for UPI showing order anchor creation, QR or intent generation, NPCI XML switching, async UTR callback, and ReqChkTxn fallback.
    N1["1. Backend creates order with unique tr / merchant_txn_id (status PENDING)"]
    N2["2. Backend returns dynamic QR string or upi://pay intent link to client"]
    N3["3. Payer approves MPIN inside NPCI CL overlay (no raw credentials hit backend)"]
    N4["4. PSP Sponsor Bank sends signed XML ReqPay to NPCI switch"]
    N5["5. NPCI posts Remitter debit and Beneficiary credit -> RespPay + UTR"]
    N6["6. PSP sends signed webhook to backend (orderId, UTR, status)"]
    N7["7. Backend verifies HMAC, deduplicates UTR/event_id, writes double-entry ledger"]

    N1 --> N2 --> N3 --> N4 --> N5 --> N6 --> N7
    N6 -. "Callback missing or PENDING" .-> NQ["Call ReqChkTxn / GET status before retry"]
```

### Production Code Patterns

**1. Atomic Idempotency Lock (Payload Hash, Lock Reclamation & Safe Failure Handling):**

```typescript
type StatusTriple = {
  orderStatus: 'PAID' | 'PENDING_RECON' | 'FAILED';
  attemptStatus: 'CONFIRMED' | 'PENDING_RECON' | 'FAILED';
  keyStatus: 'COMPLETED' | 'PENDING_RECON';
};

const INTENT_STATUS_MAP = new Map<string, StatusTriple>([
  ['succeeded', { orderStatus: 'PAID', attemptStatus: 'CONFIRMED', keyStatus: 'COMPLETED' }],
  ['failed', { orderStatus: 'FAILED', attemptStatus: 'FAILED', keyStatus: 'COMPLETED' }],
  ['processing', { orderStatus: 'PENDING_RECON', attemptStatus: 'PENDING_RECON', keyStatus: 'PENDING_RECON' }],
  ['requires_action', { orderStatus: 'PENDING_RECON', attemptStatus: 'PENDING_RECON', keyStatus: 'PENDING_RECON' }],
]);

const PENDING_TRIPLE: StatusTriple = {
  orderStatus: 'PENDING_RECON',
  attemptStatus: 'PENDING_RECON',
  keyStatus: 'PENDING_RECON',
};

const PRE_CHARGE_FAILURES = new Set([400, 401, 403, 404, 422]);

function toSafeJsonb(value: unknown): string | null {
  if (value === null || typeof value !== 'object' || Array.isArray(value)) return null;
  try {
    return JSON.stringify(value).replace(
      /(\\\\)|\\u0000|(\\u[dD][89aAbB][0-9a-fA-F]{2}\\u[dD][c-fC-F][0-9a-fA-F]{2})|\\u[dD][89a-fA-F][0-9a-fA-F]{2}/g,
      (_m, bs, pair) => bs || pair || '',
    );
  } catch {
    return null;
  }
}

async function markAttemptPendingRecon(
  idempotencyKey: string,
  orderId: string,
  attemptId: string,
  lockToken: string,
  intent?: any,
) {
  const safePspRef = typeof intent?.id === 'string' && intent.id ? intent.id : null;
  const safeResponse = toSafeJsonb(intent);
  await db.transaction(async (tx) => {
    const marked = await tx.query(
      `UPDATE idempotency_keys
       SET status = 'PENDING_RECON', response = COALESCE($3::jsonb, response)
       WHERE key = $1 AND status = 'IN_PROGRESS' AND lock_token = $2`,
      [idempotencyKey, lockToken, safeResponse],
    );
    if (marked.rowCount !== 1) return; // Stale worker lost lock.

    // Strict lock order: idempotency_keys -> orders -> payment_attempts.
    const curOrder = await tx.query(`SELECT status FROM orders WHERE id = $1 FOR UPDATE`, [orderId]);
    const att = await tx.query(
      `UPDATE payment_attempts
       SET status = 'PENDING_RECON', psp_ref = COALESCE(psp_ref, $3)
       WHERE id = $1 AND lock_token = $2 AND status = 'IN_PAYMENT'`,
      [attemptId, lockToken, safePspRef],
    );
    if (att.rowCount === 1) {
      if (['CREATED', 'FAILED'].includes(curOrder.rows[0]?.status)) {
        await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
      }
      return;
    }

    // If a webhook already moved the attempt out of IN_PAYMENT, keep idempotency_keys quarantined in PENDING_RECON.
    const cur = await tx.query(`SELECT status FROM payment_attempts WHERE id = $1 FOR UPDATE`, [attemptId]);
    const curSt = cur.rows[0]?.status;
    if (curSt === 'FAILED') {
      const otherActive = await tx.query(
        `SELECT 1 FROM payment_attempts WHERE order_id = $1 AND id <> $2 AND status IN ('IN_PAYMENT', 'PENDING_RECON', 'CONFIRMED') LIMIT 1`,
        [orderId, attemptId],
      );
      if ((otherActive.rowCount ?? 0) === 0) {
        await tx.query(`UPDATE payment_attempts SET status = 'PENDING_RECON', psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
          safePspRef,
          attemptId,
        ]);
        if (['CREATED', 'FAILED'].includes(curOrder.rows[0]?.status)) {
          await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
        }
      } else {
        await tx.query(`UPDATE payment_attempts SET psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
          safePspRef,
          attemptId,
        ]);
        // Insert immutable recon/refund-watch outbox row here (psp_ref = safePspRef).
      }
      return;
    }
    if (curSt === 'PENDING_RECON') {
      if (safePspRef) {
        await tx.query(`UPDATE payment_attempts SET psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
          safePspRef,
          attemptId,
        ]);
        // Insert immutable dual-ref recon outbox row here if existing psp_ref differed from safePspRef.
      }
      if (['CREATED', 'FAILED'].includes(curOrder.rows[0]?.status)) {
        await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
      }
      return;
    }
    if (['CONFIRMED', 'REFUND_REQUIRED'].includes(curSt)) return;
    throw new ConflictError('Attempt state diverged during recon mark');
  });
}

async function processCheckout(orderId: string, idempotencyKey: string, token: string, amountCents: number, currency: string) {
  const lockToken = crypto.randomUUID();
  const normCurrency = currency.toUpperCase();
  const payloadHash = crypto
    .createHash('sha256')
    .update(JSON.stringify({ orderId, token, amountCents, currency: normCurrency }))
    .digest('hex');

  // Lock order everywhere: idempotency_keys -> orders (FOR UPDATE) -> payment_attempts (prevents 40P01 AB-BA deadlocks).
  // Step 1: Acquire locks atomically in ONE transaction.
  // Lock reclamation is safe only for PSPs supporting POST idempotency within key TTL (Stripe v1 24h, Adyen 7-14d).
  // On non-idempotent POSTs (Paddle, standard Razorpay Orders), move expired locks to PENDING_RECON instead.
  let lockResult: { cachedResponse?: unknown; attemptId?: string; isReclaim?: boolean; hasPspRef?: boolean };
  try {
    lockResult = await db.transaction(async (tx) => {
      const locked = await tx.query(
        `INSERT INTO idempotency_keys (key, order_id, payload_hash, status, lock_token, is_reclaim, expires_at)
         VALUES ($1, $2, $3, 'IN_PROGRESS', $4, FALSE, NOW() + INTERVAL '5 minutes')
         ON CONFLICT (key) DO UPDATE
           SET status = 'IN_PROGRESS',
               lock_token = EXCLUDED.lock_token,
               is_reclaim = (idempotency_keys.status = 'IN_PROGRESS'),
               expires_at = NOW() + INTERVAL '5 minutes'
           WHERE idempotency_keys.order_id = EXCLUDED.order_id
             AND idempotency_keys.payload_hash = EXCLUDED.payload_hash
             AND (
               idempotency_keys.status = 'FAILED'
               OR (
                 idempotency_keys.status = 'IN_PROGRESS'
                 AND idempotency_keys.expires_at < NOW()
                 AND idempotency_keys.created_at > NOW() - INTERVAL '20 hours' -- Safety margin inside Stripe v1 24h TTL
               )
             )
         RETURNING key, is_reclaim`,
        [idempotencyKey, orderId, payloadHash, lockToken],
      );
      if (locked.rowCount === 0) {
        const existing = await tx.query(`SELECT order_id, payload_hash, status, response FROM idempotency_keys WHERE key = $1`, [
          idempotencyKey,
        ]);
        if (!existing.rows[0]) throw new ConflictError('Retry request');
        if (existing.rows[0].order_id !== orderId || existing.rows[0].payload_hash !== payloadHash) {
          throw new UnprocessableEntityError('Idempotency-Key reused with different payload');
        }
        if (existing.rows[0].status === 'FAILED') {
          throw new ConflictError('Previous attempt failed; retry request');
        }
        if (existing.rows[0].status !== 'COMPLETED') {
          throw new ConflictError('Request in flight or pending reconciliation');
        }
        if (existing.rows[0].response == null) throw new ConflictError('Missing cached response; reconcile status');
        return { cachedResponse: existing.rows[0].response };
      }

      const order = await tx.query(
        `SELECT status, amount_cents, currency FROM orders WHERE id = $1 FOR UPDATE`,
        [orderId],
      );
      if (!order.rows[0]) throw new NotFoundError('Order not found');
      if (Number(order.rows[0].amount_cents) !== amountCents || order.rows[0].currency?.toUpperCase() !== normCurrency) {
        throw new UnprocessableEntityError('Order amount or currency mismatch');
      }
      if (!['CREATED', 'FAILED'].includes(order.rows[0].status)) {
        throw new ConflictError(`Order is not payable in state ${order.rows[0].status}`);
      }

      // Same-key reclaim/retry re-opens the row; a NEW key for an active order hits uq_active_order_payment (23505) and rolls back.
      const attempt = await tx.query(
        `INSERT INTO payment_attempts (id, order_id, idempotency_key, lock_token, status)
         VALUES ($1, $2, $3, $4, 'IN_PAYMENT')
         ON CONFLICT (idempotency_key) DO UPDATE
           SET lock_token = EXCLUDED.lock_token, status = 'IN_PAYMENT'
           WHERE payment_attempts.order_id = EXCLUDED.order_id
             AND payment_attempts.status IN ('IN_PAYMENT', 'FAILED')
         RETURNING id, (psp_ref IS NOT NULL) AS has_psp_ref`,
        [crypto.randomUUID(), orderId, idempotencyKey, lockToken],
      );
      if (attempt.rowCount === 0) throw new ConflictError('Attempt state is no longer retryable');
      return {
        attemptId: attempt.rows[0].id as string,
        isReclaim: Boolean(locked.rows[0].is_reclaim),
        hasPspRef: Boolean(attempt.rows[0].has_psp_ref),
      };
    });
  } catch (err: any) {
    if (err?.code === '23505') throw new ConflictError('Another payment attempt is active for this order');
    throw err;
  }

  if ('cachedResponse' in lockResult) return lockResult.cachedResponse;
  const attemptId = lockResult.attemptId!;
  const isReclaim = Boolean(lockResult.isReclaim);
  const hasPspRef = Boolean(lockResult.hasPspRef);

  // Step 2: Isolate gateway call so PRE_CHARGE_FAILURES never catches post-gateway DB errors.
  let intent: any;
  try {
    intent = await gateway.createPaymentIntent({ orderId, token, amountCents, currency: normCurrency }, { idempotencyKey });
  } catch (err: any) {
    if (!isReclaim && !hasPspRef && PRE_CHARGE_FAILURES.has(err?.statusCode)) {
      // Mark FAILED instead of DELETE so foreign keys from payment_attempts(idempotency_key) stay valid.
      await db.transaction(async (tx) => {
        const failed = await tx.query(
          `UPDATE idempotency_keys SET status = 'FAILED' WHERE key = $1 AND status = 'IN_PROGRESS' AND lock_token = $2`,
          [idempotencyKey, lockToken],
        );
        if (failed.rowCount === 1) {
          // Strict lock order: idempotency_keys -> orders -> payment_attempts.
          const curOrder = await tx.query(`SELECT status FROM orders WHERE id = $1 FOR UPDATE`, [orderId]);
          const att = await tx.query(
            `UPDATE payment_attempts
             SET status = 'FAILED'
             WHERE id = $1 AND lock_token = $2 AND status = 'IN_PAYMENT' AND psp_ref IS NULL`,
            [attemptId, lockToken],
          );
          if (att.rowCount !== 1) {
            const cur = await tx.query(`SELECT status, psp_ref FROM payment_attempts WHERE id = $1 FOR UPDATE`, [attemptId]);
            const curSt = cur.rows[0]?.status;
            if (
              ['CONFIRMED', 'PENDING_RECON', 'FAILED', 'REFUND_REQUIRED'].includes(curSt) ||
              (curSt === 'IN_PAYMENT' && cur.rows[0]?.psp_ref != null)
            ) {
              await tx.query(`UPDATE idempotency_keys SET status = 'PENDING_RECON' WHERE key = $1 AND lock_token = $2`, [
                idempotencyKey,
                lockToken,
              ]);
              if (curSt === 'IN_PAYMENT') {
                const moved = await tx.query(
                  `UPDATE payment_attempts SET status = 'PENDING_RECON' WHERE id = $1 AND lock_token = $2 AND status = 'IN_PAYMENT'`,
                  [attemptId, lockToken],
                );
                if (moved.rowCount === 1 && ['CREATED', 'FAILED'].includes(curOrder.rows[0]?.status)) {
                  await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
                }
              } else if (curSt === 'PENDING_RECON' && ['CREATED', 'FAILED'].includes(curOrder.rows[0]?.status)) {
                await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
              }
            } else {
              throw new ConflictError('Attempt state diverged on pre-charge cleanup');
            }
          }
        }
      });
    } else {
      await markAttemptPendingRecon(idempotencyKey, orderId, attemptId, lockToken, intent);
    }
    throw err;
  }

  // Step 3: Post-gateway validation & atomic commit (strict lock order: idempotency_keys -> orders -> payment_attempts).
  if (
    typeof intent?.id !== 'string' ||
    !intent.id ||
    typeof intent.amount !== 'number' ||
    intent.amount !== amountCents ||
    typeof intent.currency !== 'string' ||
    intent.currency.toUpperCase() !== normCurrency
  ) {
    await markAttemptPendingRecon(idempotencyKey, orderId, attemptId, lockToken, intent);
    throw new ConflictError('Gateway payload, amount, or currency mismatch');
  }

  const next = INTENT_STATUS_MAP.get(intent.status) ?? PENDING_TRIPLE;
  const safeIntent = toSafeJsonb(intent);
  const outcome = await db.transaction(async (tx) => {
    const keyRow = await tx.query(
      `SELECT key FROM idempotency_keys WHERE key = $1 AND status = 'IN_PROGRESS' AND lock_token = $2 FOR UPDATE`,
      [idempotencyKey, lockToken],
    );
    if (keyRow.rowCount === 0) throw new ConflictError('Lock lost');

    const curOrder = await tx.query(`SELECT status, payment_id FROM orders WHERE id = $1 FOR UPDATE`, [orderId]);
    if (!curOrder.rows[0]) throw new ConflictError('Order missing during commit');

    const attemptRes = await tx.query(
      `UPDATE payment_attempts
       SET status = $1, psp_ref = COALESCE(psp_ref, $2)
       WHERE id = $3 AND lock_token = $4 AND status = 'IN_PAYMENT' AND (psp_ref IS NULL OR psp_ref = $2)`,
      [next.attemptStatus, intent.id, attemptId, lockToken],
    );
    if (attemptRes.rowCount === 0) {
      // Handle every webhook-first terminal/in-flight state without rolling idempotency_keys back to IN_PROGRESS.
      const curAtt = await tx.query(`SELECT status, psp_ref, lock_token FROM payment_attempts WHERE id = $1 FOR UPDATE`, [attemptId]);
      const st = curAtt.rows[0]?.status;
      const sameRef = curAtt.rows[0]?.psp_ref === intent.id;
      if (st === 'CONFIRMED' && sameRef) {
        const finalized = { ...intent, status: 'succeeded' };
        await tx.query(
          `UPDATE idempotency_keys SET status = 'COMPLETED', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
          [toSafeJsonb(finalized), idempotencyKey, lockToken],
        );
        return { response: finalized };
      }
      if (st === 'REFUND_REQUIRED' && sameRef) {
        await tx.query(
          `UPDATE idempotency_keys SET status = 'PENDING_RECON', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
          [safeIntent, idempotencyKey, lockToken],
        );
        return { refundRequired: true as const };
      }
      if (st === 'FAILED' && next.attemptStatus === 'FAILED' && (curAtt.rows[0]?.psp_ref == null || sameRef)) {
        await tx.query(`UPDATE payment_attempts SET psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
          intent.id,
          attemptId,
        ]);
        await tx.query(
          `UPDATE idempotency_keys SET status = 'COMPLETED', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
          [safeIntent, idempotencyKey, lockToken],
        );
        return { response: intent };
      }
      if (st === 'FAILED' && next.attemptStatus !== 'FAILED') {
        // Premature FAILED webhook vs. succeeded/pending sync response: re-quarantine or persist REFUND_REQUIRED.
        const otherActive = await tx.query(
          `SELECT 1 FROM payment_attempts WHERE order_id = $1 AND id <> $2 AND status IN ('IN_PAYMENT', 'PENDING_RECON', 'CONFIRMED') LIMIT 1`,
          [orderId, attemptId],
        );
        const orderRefOk = curOrder.rows[0].payment_id == null || curOrder.rows[0].payment_id === intent.id;
        const orderPayable = ['CREATED', 'FAILED', 'PENDING_RECON'].includes(curOrder.rows[0].status) && orderRefOk;
        const samePaymentPaid =
          curOrder.rows[0].status === 'PAID' && curOrder.rows[0].payment_id === intent.id;
        if (next.attemptStatus === 'CONFIRMED' && !samePaymentPaid && ((otherActive.rowCount ?? 0) > 0 || !orderPayable)) {
          await tx.query(`UPDATE payment_attempts SET status = 'REFUND_REQUIRED', psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
            intent.id,
            attemptId,
          ]);
          // Insert immutable refund outbox row here (psp_ref = intent.id; flag dual-ref if existing psp_ref differed).
          await tx.query(
            `UPDATE idempotency_keys SET status = 'PENDING_RECON', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
            [safeIntent, idempotencyKey, lockToken],
          );
          return { refundRequired: true as const };
        }
        if ((otherActive.rowCount ?? 0) === 0) {
          await tx.query(`UPDATE payment_attempts SET status = 'PENDING_RECON', psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
            intent.id,
            attemptId,
          ]);
          if (['CREATED', 'FAILED'].includes(curOrder.rows[0].status)) {
            await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
          }
        } else {
          // Keep status='FAILED' (avoid 23505 on uq_active_order_payment), preserve existing psp_ref, and log recon outbox row.
          await tx.query(`UPDATE payment_attempts SET psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
            intent.id,
            attemptId,
          ]);
          // Insert immutable recon/refund-watch outbox row here (psp_ref = intent.id; flag dual-ref if existing psp_ref differed).
        }
        await tx.query(
          `UPDATE idempotency_keys SET status = 'PENDING_RECON', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
          [safeIntent, idempotencyKey, lockToken],
        );
        return { conflict: 'Attempt state diverged during commit' as const };
      }
      if (st === 'IN_PAYMENT' && curAtt.rows[0]?.lock_token === lockToken) {
        // Dual psp_ref while IN_PAYMENT: move both attempt and order to PENDING_RECON so recon sweeps catch it.
        await tx.query(
          `UPDATE payment_attempts SET status = 'PENDING_RECON', psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`,
          [intent.id, attemptId],
        );
        if (['CREATED', 'FAILED'].includes(curOrder.rows[0].status)) {
          await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
        }
        // Insert immutable dual-ref recon/refund-watch outbox row here (psp_ref = intent.id).
      }
      if (st === 'PENDING_RECON') {
        await tx.query(`UPDATE payment_attempts SET psp_ref = COALESCE(psp_ref, $1) WHERE id = $2`, [
          intent.id,
          attemptId,
        ]);
        if (['CREATED', 'FAILED'].includes(curOrder.rows[0].status)) {
          await tx.query(`UPDATE orders SET status = 'PENDING_RECON' WHERE id = $1`, [orderId]);
        }
      }
      const curRef = curAtt.rows[0]?.psp_ref;
      if (curRef != null && curRef !== intent.id) {
        // Insert immutable dual-ref recon/refund outbox row here (psp_ref = intent.id, existing_psp_ref = curRef).
        await tx.query(
          `UPDATE idempotency_keys SET status = 'PENDING_RECON', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
          [safeIntent, idempotencyKey, lockToken],
        );
        if ((st === 'CONFIRMED' || st === 'REFUND_REQUIRED') && next.attemptStatus === 'CONFIRMED') {
          return { refundRequired: true as const };
        }
        return { conflict: 'Attempt state diverged during commit' as const };
      }
      await tx.query(
        `UPDATE idempotency_keys SET status = 'PENDING_RECON', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
        [safeIntent, idempotencyKey, lockToken],
      );
      return { conflict: 'Attempt state diverged during commit' as const };
    }

    if (next.orderStatus === 'PAID') {
      const orderRefOk = curOrder.rows[0].payment_id == null || curOrder.rows[0].payment_id === intent.id;
      const canMarkPaid = ['CREATED', 'FAILED', 'PENDING_RECON'].includes(curOrder.rows[0].status) && orderRefOk;
      if (canMarkPaid) {
        await tx.query(`UPDATE orders SET status = 'PAID', payment_id = COALESCE(payment_id, $1) WHERE id = $2`, [
          intent.id,
          orderId,
        ]);
        // Insert immutable double-entry journal rows here, guarded by UNIQUE(journal_ref).
      } else if (!(curOrder.rows[0].status === 'PAID' && curOrder.rows[0].payment_id === intent.id)) {
        // Persist refund evidence BEFORE throwing so transaction commits (never rollback a charged payment).
        await tx.query(`UPDATE payment_attempts SET status = 'REFUND_REQUIRED', psp_ref = $1 WHERE id = $2`, [
          intent.id,
          attemptId,
        ]);
        await tx.query(
          `UPDATE idempotency_keys SET status = 'PENDING_RECON', response = $1::jsonb WHERE key = $2 AND status = 'IN_PROGRESS' AND lock_token = $3`,
          [safeIntent, idempotencyKey, lockToken],
        );
        // Insert immutable refund outbox row here (psp_ref = intent.id) inside the same transaction.
        return { refundRequired: true as const };
      }
    } else if (
      next.orderStatus === 'FAILED'
        ? ['CREATED', 'FAILED'].includes(curOrder.rows[0].status)
        : ['CREATED', 'FAILED', 'PENDING_RECON'].includes(curOrder.rows[0].status)
    ) {
      await tx.query(`UPDATE orders SET status = $1 WHERE id = $2`, [next.orderStatus, orderId]);
    }

    await tx.query(
      `UPDATE idempotency_keys SET status = $1, response = $2::jsonb WHERE key = $3 AND status = 'IN_PROGRESS' AND lock_token = $4`,
      [next.keyStatus, safeIntent, idempotencyKey, lockToken],
    );
    return { response: intent };
  });

  if ('refundRequired' in outcome) throw new ConflictError('REFUND_REQUIRED');
  if ('conflict' in outcome) throw new ConflictError(outcome.conflict);
  return outcome.response;
}
```

**2. Constant-Time Webhook Verification (Custom Header Scheme + Replay Protection):**

> [!NOTE]
> Provider headers differ: Stripe uses `Stripe-Signature: t=...,v1=...`, Razorpay signs the raw body without a timestamp prefix, and Paddle uses `ts=...;h1=...` (signing `${ts}:${rawBody}`). Pair timestamp validation with `UNIQUE(provider, provider_event_key)` deduplication.

```typescript
import crypto from 'crypto';

function verifyWebhook(rawBody: Buffer, sigHeader: string, timestampHeader: string, secret: string): boolean {
  if (!secret || !/^[0-9a-f]{64}$/i.test(sigHeader) || !/^\d+$/.test(timestampHeader)) return false;
  const deltaSeconds = Math.floor(Date.now() / 1000) - Number(timestampHeader);
  if (deltaSeconds > 300 || deltaSeconds < -60) return false; // Max 5 min old, max 60 s future skew

  const expected = crypto
    .createHmac('sha256', secret)
    .update(`${timestampHeader}.`)
    .update(rawBody)
    .digest();
  const received = Buffer.from(sigHeader, 'hex');
  return expected.length === received.length && crypto.timingSafeEqual(expected, received);
}
```

**3. Double-Entry Ledger Rules:**

- Record immutable debit and credit journal rows (`Debit: Buyer Wallet 500`, `Credit: Merchant Payable 500`) inside a single ACID transaction with `SERIALIZABLE` or row-level `SELECT ... FOR UPDATE`.
- At high scale (> 10K TPS), shard hot omnibus settlement accounts into $N$ sub-accounts (`payable_shard_0..63`) to avoid row-lock contention.

---

## 4. Complete Data & Protocol Translation Matrix

| Concept           | Frontend (UI / UX)                      | Backend (API / DB)                                     | Banking Wire (ISO 8583)                                 |
| :---------------- | :-------------------------------------- | :----------------------------------------------------- | :------------------------------------------------------ |
| **PAN**           | Masked input. Luhn check inside hosted iframe (SAQ-A). | Gateway Token (`pm_abc`) + last 4 digits (`**** 1234`) | **Field 2:** 16-19 digit account number                 |
| **BIN**           | Shows brand logo and EMI offers         | Routes to local acquirer for higher auth rate          | Used by switch to route to Issuing Bank                 |
| **CVV2**          | Isolated inside gateway iframe          | Never touches merchant server                          | **Field 126 (Visa) / DE 48 (MC):** Discarded after auth |
| **Chip ARQC**     | Handled by POS hardware                 | Encrypted via P2PE hardware                            | **Field 55:** EMV Tag `9F26` (ARQC) + `9F36` (ATC)      |
| **PIN Block**     | Encrypted on terminal PIN pad           | Never visible in app memory                            | **Field 52:** Encrypted PIN Block (ISO 9564)            |
| **Response Code** | Friendly message ("Insufficient funds") | Maps to enum (`insufficient_funds`)                    | **Field 39:** `00` Approve, `51` No Funds, `05` Decline |

---

## 5. 3D Secure 2.0 (3DS2) & SCA: Frictionless vs Challenge

**3DS2** authenticates the cardholder via device signals or OTP/biometrics and shifts fraud liability from the merchant to the issuing bank.

```mermaid
flowchart TD
    accTitle: 3DS2 frictionless and challenge flow
    accDescr: Linear 7-step 3DS2 flow with server-to-server RReq/RRes CAVV exchange and dashed frictionless skip path.
    T1["1. Customer clicks Pay -> Checkout sends AReq + device fingerprint"]
    T2["2. 3DS Server routes AReq through Directory Server (Visa/MC) to Issuer ACS"]
    T3["3. Issuer ACS calculates fraud risk score"]
    T4["4. Challenge: ACS sends ARes C + URL -> Customer enters OTP or biometric"]
    T5["5. ACS sends RReq + CAVV -> DS -> 3DS Server (returns RRes ack)"]
    T6["6. ACS sends CRes Y to browser (no CAVV inside browser)"]
    T7["7. Gateway attaches server-side CAVV and runs card authorization"]

    T1 --> T2 --> T3 --> T4 --> T5 --> T6 --> T7
    T3 -. "Low risk (Frictionless)" .-> F1["ARes Y + CAVV -> skip OTP -> step 7"]
```

> [!IMPORTANT]
> **Trust Boundary:** The `CAVV` cryptogram travels server-to-server (`ACS` -> `DS` -> `3DS Server`) via `RReq`. It is **never** returned to the browser in `CRes`.

---

## 6. Chargeback & Dispute Lifecycle

When a cardholder disputes a charge with their bank ("Unauthorized transaction" or "Item not received"):

```mermaid
flowchart TD
    accTitle: Chargeback and dispute lifecycle
    accDescr: Linear 7-step chargeback dispute flow from first chargeback through representment and scheme arbitration.
    C1["1. Cardholder files dispute at Issuer (First Chargeback)"]
    C2["2. Issuer gives provisional credit to cardholder"]
    C3["3. Issuer submits dispute to Card Scheme (Visa / Mastercard)"]
    C4["4. Acquirer debits Merchant + USD 15-25 dispute fee"]
    C5["5. Merchant submits proof within 7-14 days (Delivery, IP, 3DS CAVV)"]
    C6["6. Issuer reviews evidence (Representment)"]
    C7["7. If rejected: Pre-Arbitration -> Scheme Arbitration (USD 500 fee to loser)"]

    C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7
    C5 -. "Accept loss" .-> CA["Case closed (loss finalized)"]
    C6 -. "Proof accepted" .-> CW["Won (funds restored to merchant)"]
```

---

## 7. High Availability (STIP) & Offline Modes (SAF)

### Stand-In Processing (STIP)

If an issuing bank times out (> 2000 ms) or crashes, VisaNet or Mastercard Banknet approves low-risk transactions within issuer-configured caps.

```mermaid
flowchart TD
    accTitle: Stand-in processing STIP fallback flow
    accDescr: Linear decision flow when an issuing bank times out past 2000 ms and the card scheme applies STIP caps or hotlist declines.
    POS["POS Terminal"] --> Acq["Acquirer"]
    Acq --> Scheme["Card Scheme (VisaNet / Banknet)"]
    Scheme --> Timeout{"Issuer CBS responds within 2000 ms?"}

    Timeout -->|Yes| Issuer["Issuer CBS Approves or Declines"]
    Timeout -->|No - Timeout| STIP["Scheme STIP Engine"]

    STIP --> Rules{"STIP checks: under cap and not hotlisted?"}
    Rules -->|Pass| Approve["Approve 00 on Behalf of Bank"]
    Rules -->|Fail| Decline["Decline 05 Do Not Honor (or 41/43 Hotlist, 91 Unavailable)"]

    Approve -.->|Reconcile later via 0120 / 0220 Advice| Issuer
```

### Offline Floor Limits & Store-and-Forward (SAF)

Subway turnstiles and in-flight POS terminals authorize taps in **under 150 ms** offline by verifying the chip certificate (`CDA`/`DDA`).

```mermaid
flowchart TD
    accTitle: Offline floor limit store-and-forward flow
    accDescr: Terminal verifies chip certificate offline under the floor limit, stores the TC locally, and submits 0220 advice when back online.
    Tap["Tap at Subway Turnstile or In-Flight POS"] --> Check{"Amount <= floor limit and offline cert valid?"}

    Check -->|Pass| OfflineTC["Chip outputs TC (Transaction Certificate)"]
    OfflineTC --> Store["Store in Terminal Flash Memory (SAF)"]
    Store --> Open["Turnstile Opens in < 150 ms"]

    Open --> Sync["Terminal Connects at End of Day"]
    Sync --> Batch["Submit Batch via ISO 8583 0220 Advice"]
    Batch --> Post["Issuer Posts Charge Asynchronously"]

    Check -->|Fail| Reject["Force Online - Decline if No Signal"]
```

---

## 8. Essential ISO 8583 Fields & Payment Economics (MDR)

| Field        | Name                    | Example / Meaning                                                                         |
| :----------- | :---------------------- | :---------------------------------------------------------------------------------------- |
| **MTI**      | Message Type Identifier | `0100` Auth Req, `0110` Auth Resp, `0200` Financial Req, `0420` Reversal, `1240` Clearing |
| **Field 2**  | Primary Account Number  | `411122******1234` (16-19 digits)                                                         |
| **Field 3**  | Processing Code         | `000000` Purchase, `010000` Cash Withdrawal                                               |
| **Field 4**  | Transaction Amount      | `000000010000` (USD 100.00 in minor units)                                                |
| **Field 11** | STAN                    | `123456` (Systems Trace Audit Number)                                                     |
| **Field 22** | POS Entry Mode          | `051` Chip, `071` NFC Tap, `021` Magstripe, `012` Manual/CNP (no PIN; `81x`/`09x` e-comm), `100` CoF |
| **Field 38** | Auth ID Response        | `OK5821` (6-char approval code from Issuer)                                               |
| **Field 39** | Response Code           | `00` Approved, `51` No Funds, `05` Do Not Honor, `54` Expired                             |
| **Field 52** | PIN Block               | Encrypted 8-byte / 16-byte PIN Block                                                      |
| **Field 55** | EMV Chip Data (ICC)     | TLV Tags: `9F26` (ARQC), `9F36` (ATC), `9F37` (UN)                                        |

### Who Takes What on a USD 100 Card Purchase? (2.8% MDR)

| Component | Share of USD 100.00 | Recipient |
| :--- | :--- | :--- |
| **Merchant net payout** | USD 97.20 | Merchant bank account |
| **1. Interchange fee** | USD 1.80 - 2.20 | Issuing bank (rewards and fraud risk) |
| **2. Scheme fee** | USD 0.15 - 0.30 | Card network (Visa / Mastercard) |
| **3. Acquirer / Gateway fee** | USD 0.40 - 0.60 | Acquirer or gateway (Stripe / Adyen / Bank) |

---

## 9. Auto-Debit, Subscriptions & Mandates (Card MIT & UPI AutoPay)

### Gateway Vault Tokens vs. Network Tokens vs. Account Updater

| Mechanism                          | Who Issues It                     | Key Benefit                                                                                           |
| :--------------------------------- | :-------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **Gateway Vault Token (`pm_xxx`)** | Payment Gateway (Stripe/Razorpay) | Keeps merchant out of PCI scope. **Breaks** if you switch gateways or card expires without updater.   |
| **Network Token (VTS / MDES)**     | Card Scheme (Visa / Mastercard)   | Replaces PAN with merchant-locked token + per-tx `TAVV` cryptogram. Auto-updates on card replacement. |
| **Account Updater (VAU / ABU)**    | Card Scheme batch service         | Updates stored **PANs and expiry dates** in gateway vaults when banks reissue cards.                  |

### Card CIT vs. MIT & UPI AutoPay

| Dimension            | One-Time Payment (CIT)      | Card Auto-Debit (MIT)                 | UPI AutoPay                                   |
| :------------------- | :-------------------------- | :------------------------------------ | :-------------------------------------------- |
| **Initiator**        | Customer on checkout screen | Merchant billing cron job             | Merchant API trigger via NPCI                 |
| **2FA / CVV**        | CVV2 + 3DS2 OTP required    | **No CVV / OTP** (Exempt via Mandate) | MPIN entered **once** at setup (`ReqMandate`) |
| **Traceability**     | Standard Transaction ID     | Must include `Original Scheme Tx ID`  | Must include `UMRN` (Unique Mandate Ref)      |
| **Pre-Debit Notice** | None                        | Required in EU/India (24-48h prior)   | Mandatory NPCI pre-debit notice (24h prior)   |

### End-to-End Auto-Debit Lifecycle (CIT Setup to MIT Renewal)

```mermaid
flowchart TD
    accTitle: Auto-debit CIT setup to MIT renewal flow
    accDescr: Linear 7-step flow from Day 0 customer-initiated mandate consent and scheme token issuance through Day 30 merchant-initiated renewal.
    A1["Day 0 (CIT): User subscribes USD 20/month -> Merchant creates Setup Intent"]
    A2["Day 0 (CIT): Gateway runs 3DS2 challenge -> User approves OTP or biometric"]
    A3["Day 0 (CIT): Card scheme (VTS/MDES) issues Network Token nt_token_abc + Tx ID SCH_998877"]
    A4["Day 30 (MIT): Billing cron fires -> POST /charges (nt_token_abc, SCH_998877)"]
    A5["Day 30 (MIT): Gateway sends ISO 8583 0100 (Entry Mode 100, MIT, TAVV)"]
    A6["Day 30 (MIT): Issuer matches mandate and returns 0110 Approved 00"]
    A7["Day 30 (MIT): Gateway fires webhook invoice.payment_succeeded"]

    A1 --> A2 --> A3 --> A4 --> A5 --> A6 --> A7
```

### Handling Failed Auto-Debits (Dunning & Account Updater)

```mermaid
flowchart TD
    accTitle: Failed auto-debit dunning and account updater flow
    accDescr: Linear decision flow routing soft decline 51 to smart dunning retries and hard decline 54 to async Account Updater or card-replacement email.
    Fail["Auto-Debit Fails (51 No Funds or 54 Expired)"] --> Check{"Inspect Decline Code"}

    Check -->|Soft Decline 51 No Funds| Retry["Smart Retry (Dunning) - wait for payday (1st/15th) + backoff"]
    Retry --> ReAuth["Re-attempt MIT Auth"]
    ReAuth -->|Success| Recovered["Subscription Restored"]
    ReAuth -->|Retries Exhausted Day 14| Cancel["Send Dunning Email and Suspend Access"]

    Check -->|Hard Decline 54 Expired| ABU["Async Account Updater (Visa VAU / MC ABU)"]
    ABU -->|Updated card received| ReAuth
    ABU -. "No update / account closed" .-> Cancel
```

---

## 10. Edge-Case Q&A & Summary Cheat Matrix

### Edge-Case Q&A

#### Q1: A user clicks "Pay" twice or the gateway times out on a charge. How do you prevent double charging?

**Answer:** Acquire an atomic `IN_PROGRESS` lock on `idempotency_key` with `payload_hash` before calling the gateway. On timeout or `5xx`, move the row to `PENDING_RECON` (never delete it) and resolve via webhook or `GET /status`.

#### Q2: Why can a webhook arrive before your synchronous payment-intent HTTP response returns?

**Answer:** Gateways dispatch webhooks in parallel as soon as the bank responds (`0110`, typically 300-800 ms), before your HTTP response finishes serializing. Your webhook handler **MUST** run forward-only idempotent state updates (`WHERE status IN ('CREATED', 'FAILED', 'PENDING_RECON')`).

#### Q3: How does Netflix keep charging your card after your old plastic card expires?

**Answer:** Gateways use **Network Tokens** (Visa VTS / Mastercard MDES) or **Account Updater (VAU/ABU)**. When an issuer replaces a card, it pushes the update to the scheme, which refreshes the Network Token or stored PAN automatically.

### Summary Cheat Matrix

| Engineering Problem | Recommended Pattern | Fallback / Safety Net |
| :--- | :--- | :--- |
| **PCI-DSS Scope Reduction** | Cross-origin Hosted Iframes + CSP/SRI + Token Vault | Never read raw PAN/CVV2 in parent JS or logs. |
| **Concurrent Clicks & Timeouts** | Atomic `IN_PROGRESS` lock + `payload_hash` + `PENDING_RECON` | Async webhook + `GET /status` reconciliation cron. |
| **Order Fulfillment Trust** | Constant-time `HMAC-SHA256` + timestamp check + `event_key` dedup | Never fulfill orders from frontend redirect URLs. |
| **Financial Accuracy at Scale** | Append-only Double-Entry Ledger + Sharded Hot Accounts | Daily T+1 settlement file reconciliation. |
| **Recurring Card Churn** | Network Tokens (VTS/MDES) + MIT + Account Updater | Smart Dunning retries on Soft Declines (`51`). |

---

> **Continue to [Part 3: Concurrency, Edge Cases & Providers](Payment_Systems_Part3_Concurrency_Edge_Cases_and_Providers.md)** for slot locking, multi-tab races, closed-tab disconnects, the 4:58/5:00 timer cutoff, and third-party provider mechanics.
