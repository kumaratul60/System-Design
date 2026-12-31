# Payment Engineering: Data, Gateways, UPI & Operations (Part 2)

> **Quick Summary:** Production engineering patterns for payment systems. This guide covers card anatomy, frontend tokenization, idempotency, double-entry ledgers, 3DS2, chargebacks, STIP, and recurring mandates.

> **Navigation**: **[Part 1: Cards, UPI, Gateways & Switching](Payment_Systems_Part1_Cards_UPI_Gateways_and_Switching.md)** | **[Part 2: Engineering, Security & Operations](Payment_Systems_Part2_Engineering_Security_and_Operations.md)**

---

## Table of Contents

- [Payment Engineering: Data, Gateways, UPI \& Operations (Part 2)](#payment-engineering-data-gateways-upi--operations-part-2)
  - [Table of Contents](#table-of-contents)
  - [1. Anatomy of a Card (PAN, BIN, Luhn, 4 CVV Types)](#1-anatomy-of-a-card-pan-bin-luhn-4-cvv-types)
    - [PAN Breakdown (ISO/IEC 7812)](#pan-breakdown-isoiec-7812)
    - [The 4 Distinct Flavors of CVV / CVC](#the-4-distinct-flavors-of-cvv--cvc)
  - [2. Frontend Engineering: Cards, Tokenization \& UPI Checkout](#2-frontend-engineering-cards-tokenization--upi-checkout)
    - [Frontend Rules and Production Validation](#frontend-rules-and-production-validation)
  - [3. Backend Engineering: Idempotency, Ledgers \& Webhooks](#3-backend-engineering-idempotency-ledgers--webhooks)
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
    - [End-to-End Auto-Debit Lifecycle (CIT Setup -\> MIT Renewal)](#end-to-end-auto-debit-lifecycle-cit-setup---mit-renewal)
    - [Handling Failed Auto-Debits (Dunning \& Account Updater)](#handling-failed-auto-debits-dunning--account-updater)
  - [10. Slot Locking \& Concurrency: Optimistic, Pessimistic \& Multi-Window](#10-slot-locking--concurrency-optimistic-pessimistic--multi-window)
    - [Optimistic vs. Pessimistic vs. Distributed Lease Matrix](#optimistic-vs-pessimistic-vs-distributed-lease-matrix)
    - [Two-Layer Slot-Locking Architecture](#two-layer-slot-locking-architecture)
    - [Same User, Same Slot: Multi-Tab, Multi-Window \& Multi-Device](#same-user-same-slot-multi-tab-multi-window--multi-device)
    - [Production Fencing Pattern (Redis Hold + SQL Guard)](#production-fencing-pattern-redis-hold--sql-guard)
  - [11. End-to-End Flow: Disconnects, Closed Tabs \& The 4:58 Timer Edge Case](#11-end-to-end-flow-disconnects-closed-tabs--the-458-timer-edge-case)
    - [Complete Slot and Payment State Machine](#complete-slot-and-payment-state-machine)
    - [What Happens When the Tab Closes or Internet Drops](#what-happens-when-the-tab-closes-or-internet-drops)
    - [The 4:58 / 5:00 Timer Edge Case (Late Click vs. Hard Cutoff)](#the-458--500-timer-edge-case-late-click-vs-hard-cutoff)
    - [Late-Authorization Resolution Outcomes](#late-authorization-resolution-outcomes)
  - [12. Duplicate-Payment Defense \& Third-Party Providers (Stripe, Razorpay, Paddle, Adyen)](#12-duplicate-payment-defense--third-party-providers-stripe-razorpay-paddle-adyen)
    - [Seven-Layer Duplicate-Payment Defense](#seven-layer-duplicate-payment-defense)
    - [Provider Comparison Matrix](#provider-comparison-matrix)
    - [Provider-Specific Flows and Caveats](#provider-specific-flows-and-caveats)
  - [13. Pitfalls, Staff-Level Harness Grill \& Cheat Matrix](#13-pitfalls-staff-level-harness-grill--cheat-matrix)
    - [Critical Pitfalls \& Anti-Patterns](#critical-pitfalls--anti-patterns)
    - [Staff-Level "Harness Grill"](#staff-level-harness-grill)
      - [Q1: A user clicks "Pay" twice or the gateway times out on a UPI/Card charge. How do you prevent double charging?](#q1-a-user-clicks-pay-twice-or-the-gateway-times-out-on-a-upicard-charge-how-do-you-prevent-double-charging)
      - [Q2: Why can a webhook arrive _before_ your synchronous `POST /payment_intents` HTTP response returns?](#q2-why-can-a-webhook-arrive-before-your-synchronous-post-payment_intents-http-response-returns)
      - [Q3: How does Netflix keep charging your card after your old plastic card expires?](#q3-how-does-netflix-keep-charging-your-card-after-your-old-plastic-card-expires)
      - [Q4: The same user opens the same seat in two tabs and clicks "Pay" in both. What happens?](#q4-the-same-user-opens-the-same-seat-in-two-tabs-and-clicks-pay-in-both-what-happens)
      - [Q5: The hold timer shows 5:00 minutes. The user clicks "Continue" at 4:58, and the bank takes 8 seconds. Do you sell the seat?](#q5-the-hold-timer-shows-500-minutes-the-user-clicks-continue-at-458-and-the-bank-takes-8-seconds-do-you-sell-the-seat)
      - [Q6: Why must the server not cancel a payment when a user closes the tab?](#q6-why-must-the-server-not-cancel-a-payment-when-a-user-closes-the-tab)
      - [Q7: A `POST /transactions` call to Paddle times out. Why must you not blindly retry it?](#q7-a-post-transactions-call-to-paddle-times-out-why-must-you-not-blindly-retry-it)
    - [Summary Cheat Matrix](#summary-cheat-matrix)

---

## 1. Anatomy of a Card (PAN, BIN, Luhn, 4 CVV Types)

A 13-to-19-digit card number (**PAN**) encodes the network, issuing bank, customer account, and a local checksum digit.

```mermaid
flowchart LR
    PAN["PAN: 4111 2200 1234 5678"]
    PAN --> MII["Digit 1: MII (4 = Visa)"]
    PAN --> BIN["Digits 1-8: BIN / IIN<br/>(Bank & Card Tier)"]
    PAN --> ACC["Digits 9-15: Account ID<br/>(Customer Sub-Account)"]
    PAN --> LUHN["Last Digit: Luhn Checksum<br/>(Mod-10 Error Check)"]
```

### PAN Breakdown (ISO/IEC 7812)

- **MII (Digit 1):** `3` = Amex/Diners, `4` = Visa, `5` or `2` (`2221`-`2720`) = Mastercard, `6` = Discover/RuPay/UnionPay.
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
    subgraph Client["Frontend App (React / iOS / Android)"]
        UI["1. Hosted Card Input (Gateway Iframe)"] -->|First 6-8 digits| BIN["Client BIN Lookup"]
        BIN -->|Detect Visa/Amex, EMI, Surcharge| UI
        UI -->|Full PAN| Luhn["Local Luhn Check (Mod-10)"]
        Luhn -->|Valid| Tokenize["Send Raw Card to Gateway SDK"]
    end

    subgraph Gateway["Payment Gateway (PCI Level 1)"]
        Tokenize -->|Encrypted with Gateway Public Key| Vault["Tokenize in Vault (pm_1N4...)"]
    end

    subgraph MerchantBE["Merchant Backend"]
        AppAPI["POST /checkout (Order + Token pm_1N4)"]
    end

    Vault -->|Return Safe Token| UI
    UI -->|Zero Raw PAN| AppAPI
```

### Frontend Rules and Production Validation

1. **Hosted Fields & CSP/SRI (PCI-DSS v4.0):** Load gateway SDKs inside isolated iframes and enforce Content Security Policy (`CSP`) plus Subresource Integrity (`SRI`) against e-skimming.
2. **Local Luhn Validation:** Strip non-digits and reject invalid lengths before running Mod-10:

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

---

## 3. Backend Engineering: Idempotency, Ledgers & Webhooks

The backend acquires atomic locks to prevent double charges, writes double-entry ledger rows, and verifies webhooks with constant-time HMAC checks.

```mermaid
sequenceDiagram
    autonumber
    actor FE as Frontend
    participant BE as Merchant Backend
    participant DB as Orders & Ledger DB
    participant PG as Payment Gateway
    participant Bank as Card Network or UPI

    FE->>PG: Tokenize Card or Start UPI
    PG-->>FE: Return Token pm_1029
    FE->>BE: POST /checkout (cartId, pm_1029, Idempotency-Key)

    BE->>DB: INSERT idempotency_key (status = IN_PROGRESS)
    alt Key Exists (IN_PROGRESS or COMPLETED)
        BE-->>FE: Return 409 Conflict or Cached 200 Response
    else Lock Acquired
        BE->>PG: POST /payment_intents (Amount, Token, Idempotency-Key)
        PG->>Bank: ISO 8583 0100 or UPI ReqPay
        Bank-->>PG: Approved (00)
        PG-->>BE: 200 OK (status = succeeded)
        BE->>DB: Atomic Tx - Mark Order PAID + Write Ledger + Key COMPLETED
        BE-->>FE: 201 Created (Order Confirmed)
    end

    Note over PG,BE: Asynchronous Assurance (Crash Recovery)
    PG->>BE: POST /webhooks/payments (charge.succeeded)
    BE->>BE: Verify Timestamp + HMAC-SHA256
    BE->>DB: Reconcile Ledger (Idempotent Update)
    BE-->>PG: 200 OK
```

### Production Code Patterns

**1. Atomic Idempotency Lock (Reclaims Expired Locks & Handles Failures):**

```typescript
async function processCheckout(orderId: string, idempotencyKey: string, token: string) {
  const lockToken = crypto.randomUUID();
  // Atomic upsert reclaims expired IN_PROGRESS locks only for the same orderId.
  const locked = await db.query(
    `INSERT INTO idempotency_keys (key, order_id, status, lock_token, expires_at)
     VALUES ($1, $2, 'IN_PROGRESS', $3, NOW() + INTERVAL '5 minutes')
     ON CONFLICT (key) DO UPDATE
       SET status = 'IN_PROGRESS', lock_token = EXCLUDED.lock_token, expires_at = NOW() + INTERVAL '5 minutes'
       WHERE idempotency_keys.order_id = EXCLUDED.order_id
         AND idempotency_keys.status = 'IN_PROGRESS'
         AND idempotency_keys.expires_at < NOW()
     RETURNING *`,
    [idempotencyKey, orderId, lockToken],
  );
  if (locked.rowCount === 0) {
    const existing = await db.query(`SELECT order_id, status, response FROM idempotency_keys WHERE key = $1`, [
      idempotencyKey,
    ]);
    if (!existing.rows[0]) throw new ConflictError('Retry request');
    if (existing.rows[0].order_id !== orderId) throw new ConflictError('Key reused for another order');
    if (existing.rows[0].status === 'IN_PROGRESS') throw new ConflictError('Request in flight');
    return existing.rows[0].response;
  }

  try {
    const intent = await gateway.createPaymentIntent({ orderId, token }, { idempotencyKey });
    await db.transaction(async (tx) => {
      const updated = await tx.query(
        `UPDATE idempotency_keys SET status = 'COMPLETED', response = $1 WHERE key = $2 AND lock_token = $3`,
        [intent, idempotencyKey, lockToken],
      );
      if (updated.rowCount === 0) throw new ConflictError('Lock lost');
      await tx.query(`UPDATE orders SET status = $1 WHERE id = $2 AND status IN ('CREATED', 'PENDING')`, [
        intent.status,
        orderId,
      ]);
    });
    return intent;
  } catch (err) {
    // Delete only if this worker still owns the lock token.
    await db.query(`DELETE FROM idempotency_keys WHERE key = $1 AND status = 'IN_PROGRESS' AND lock_token = $2`, [
      idempotencyKey,
      lockToken,
    ]);
    throw err;
  }
}
```

**2. Constant-Time Webhook Verification (With Replay Protection):**

```typescript
import crypto from 'crypto';

function verifyWebhook(rawBody: Buffer, sigHeader: string, timestampHeader: string, secret: string): boolean {
  if (!/^[0-9a-f]{64}$/i.test(sigHeader)) return false;
  const ageSeconds = Math.abs(Math.floor(Date.now() / 1000) - Number(timestampHeader));
  if (!Number.isFinite(ageSeconds) || ageSeconds > 300) return false; // Reject > 5 min old replay

  const expected = crypto
    .createHmac('sha256', secret)
    .update(`${timestampHeader}.${rawBody.toString('utf8')}`)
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
| **PAN**           | Masked input. Local Luhn check.         | Gateway Token (`pm_abc`) + last 4 digits (`**** 1234`) | **Field 2:** 16-19 digit account number                 |
| **BIN**           | Shows brand logo and EMI offers         | Routes to local acquirer for higher auth rate          | Used by switch to route to Issuing Bank                 |
| **CVV2**          | Isolated inside gateway iframe          | Never touches merchant server                          | **Field 126 (Visa) / DE 48 (MC):** Discarded after auth |
| **Chip ARQC**     | Handled by POS hardware                 | Encrypted via P2PE hardware                            | **Field 55:** EMV Tag `9F26` (ARQC) + `9F36` (ATC)      |
| **PIN Block**     | Encrypted on terminal PIN pad           | Never visible in app memory                            | **Field 52:** Encrypted PIN Block (ISO 9564)            |
| **Response Code** | Friendly message ("Insufficient funds") | Maps to enum (`insufficient_funds`)                    | **Field 39:** `00` Approve, `51` No Funds, `05` Decline |

---

## 5. 3D Secure 2.0 (3DS2) & SCA: Frictionless vs Challenge

**3DS2** authenticates the cardholder via device signals or OTP/biometrics and shifts fraud liability from the merchant to the issuing bank.

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer
    participant FE as Checkout / 3DS SDK
    participant Server3DS as 3DS Server (Gateway)
    participant DS as Directory Server (Visa/MC)
    participant ACS as Access Control Server (Issuer)

    Customer->>FE: Click Pay USD 150
    FE->>Server3DS: AReq + Device Fingerprint (IP, OS, Screen)
    Server3DS->>DS: Route AReq via Card BIN
    DS->>ACS: Forward AReq + Risk Signals

    ACS->>ACS: Evaluate Fraud Risk Score

    alt Low Risk - Frictionless Flow
        ACS-->>DS: ARes TransStatus Y + CAVV
        DS-->>Server3DS: ARes Y + CAVV Cryptogram
        Server3DS-->>FE: Proceed to Auth (No OTP Needed)
    else High Risk or Mandate - Challenge Flow
        ACS-->>DS: ARes TransStatus C (Challenge Required)
        DS-->>Server3DS: ARes C + Challenge URL
        Server3DS-->>FE: Open Bank OTP / Biometric Modal
        Customer->>ACS: Enter OTP or Approve Biometric Push
        ACS-->>DS: RReq (Results Request + CAVV Cryptogram)
        DS-->>Server3DS: Forward RReq + CAVV Server-to-Server
        ACS-->>FE: CRes Y (Challenge UI Complete - No CAVV)
        FE->>Server3DS: Trigger Auth (Gateway Attaches Server-Side CAVV)
    end
```

> [!IMPORTANT]
> **Trust Boundary:** The `CAVV` cryptogram travels server-to-server (`ACS` -> `DS` -> `3DS Server`) via `RReq`. It is **never** returned to the browser in `CRes`.

---

## 6. Chargeback & Dispute Lifecycle

When a cardholder disputes a charge with their bank ("Unauthorized transaction" or "Item not received"):

```mermaid
stateDiagram-v2
    [*] --> FirstChargeback: Cardholder files dispute at Issuer
    FirstChargeback --> IssuerCredit: Issuer gives provisional credit
    IssuerCredit --> SchemeDispute: Issuer submits chargeback to Scheme
    SchemeDispute --> AcquirerDebit: Acquirer debits Merchant + Fee (USD 15-25)

    AcquirerDebit --> MerchantEvidence: Merchant has 7-14 days to respond

    state MerchantDecision <<choice>>
    MerchantEvidence --> MerchantDecision

    MerchantDecision --> Accepted: Merchant accepts loss
    MerchantDecision --> Representment: Merchant submits proof (Delivery, IP, 3DS CAVV)

    Representment --> IssuerReview: Acquirer forwards proof to Issuer

    state IssuerDecision <<choice>>
    IssuerReview --> IssuerDecision
    IssuerDecision --> Won: Issuer accepts proof (Funds restored)
    IssuerDecision --> PreArbitration: Issuer rejects proof

    PreArbitration --> Arbitration: Escalated to Scheme
    Arbitration --> SchemeRuling: Scheme rules (USD 500 fee to loser)
    SchemeRuling --> [*]
    Won --> [*]
    Accepted --> [*]
```

---

## 7. High Availability (STIP) & Offline Modes (SAF)

### Stand-In Processing (STIP)

If an issuing bank times out (> 2000 ms) or crashes, VisaNet or Mastercard Banknet approves low-risk transactions within issuer-configured caps.

```mermaid
flowchart TD
    POS["POS Terminal"] --> Acq["Acquirer"]
    Acq --> Scheme["Card Scheme (VisaNet / Banknet)"]
    Scheme --> Timeout{"Issuer CBS responds<br/>within 2000 ms?"}

    Timeout -->|Yes| Issuer["Issuer CBS Approves or Declines"]
    Timeout -->|No - Timeout| STIP["Scheme STIP Engine"]

    STIP --> Rules{"Check Issuer STIP Limits:<br/>1. Amount under cap?<br/>2. Card not on hotlist?"}
    Rules -->|Pass| Approve["Approve 00 on Behalf of Bank"]
    Rules -->|Fail| Decline["Decline 96 System Malfunction"]

    Approve -.->|Reconcile later via 0120 / 0220 Advice| Issuer
```

### Offline Floor Limits & Store-and-Forward (SAF)

Subway turnstiles and in-flight POS terminals authorize taps in **under 150 ms** offline by verifying the chip certificate (`CDA`/`DDA`).

```mermaid
flowchart TD
    Tap["Tap at Subway Turnstile or In-Flight POS"] --> Check{"Offline Check:<br/>1. Amount <= Floor Limit?<br/>2. Chip Offline Cert Valid?"}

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
| **Field 22** | POS Entry Mode          | `051` Chip, `071` NFC Tap, `021` Magstripe, `012` E-comm, `100` CoF                       |
| **Field 38** | Auth ID Response        | `OK5821` (6-char approval code from Issuer)                                               |
| **Field 39** | Response Code           | `00` Approved, `51` No Funds, `05` Do Not Honor, `54` Expired                             |
| **Field 52** | PIN Block               | Encrypted 8-byte / 16-byte PIN Block                                                      |
| **Field 55** | EMV Chip Data (ICC)     | TLV Tags: `9F26` (ARQC), `9F36` (ATC), `9F37` (UN)                                        |

### Who Takes What on a USD 100 Card Purchase? (2.8% MDR)

```mermaid
flowchart LR
    Total["Customer Pays USD 100.00"] --> MDR["MDR Deducted: USD 2.80"]
    Total --> Net["Merchant Receives: USD 97.20"]

    MDR --> Interchange["1. Interchange (USD 1.80 - 2.20)<br/>Goes to Issuing Bank (Rewards & Risk)"]
    MDR --> Scheme["2. Scheme Fee (USD 0.15 - 0.30)<br/>Goes to Visa / Mastercard"]
    MDR --> Gateway["3. Acquirer / Gateway (USD 0.40 - 0.60)<br/>Goes to Stripe / Adyen / Bank"]
```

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

### End-to-End Auto-Debit Lifecycle (CIT Setup -> MIT Renewal)

```mermaid
sequenceDiagram
    autonumber
    actor User as Cardholder
    participant Merchant as Merchant Billing Server
    participant Gateway as Payment Gateway
    participant Scheme as Card Scheme (Visa/MC)
    participant Issuer as Issuing Bank

    Note over User,Issuer: Day 0 - Initial Setup (CIT)
    User->>Merchant: Subscribe to USD 20/month plan
    Merchant->>Gateway: Create Setup Intent (Mandate)
    Gateway->>Issuer: 3DS2 Challenge (Customer consents to recurring)
    User->>Issuer: Authenticate with OTP or Biometric
    Issuer-->>Gateway: Mandate Approved + Scheme Tx ID SCH_998877
    Gateway-->>Merchant: Stored Network Token nt_token_abc

    Note over User,Issuer: Day 30 - Automated Renewal (MIT)
    Merchant->>Merchant: Billing Cron Fires (USD 20)
    Merchant->>Gateway: POST /charges (token nt_token_abc, mit recurring, ref SCH_998877)
    Gateway->>Scheme: ISO 8583 0100 (Entry Mode 100, MIT, Ref SCH_998877, TAVV)
    Scheme->>Issuer: Match Mandate + Debit Account
    Issuer-->>Scheme: 0110 Approved 00
    Scheme-->>Gateway: 0110 Approved
    Gateway-->>Merchant: Webhook invoice.payment_succeeded
```

### Handling Failed Auto-Debits (Dunning & Account Updater)

```mermaid
flowchart TD
    Fail["Auto-Debit Fails (51 No Funds or 54 Expired)"] --> Check{"Inspect Decline Code"}

    Check -->|Soft Decline 51 No Funds| Retry["Smart Retry (Dunning Engine)<br/>Wait for Payday (1st/15th) + Backoff"]
    Retry --> ReAuth["Re-attempt MIT Auth"]
    ReAuth -->|Success| Recovered["Subscription Restored"]
    ReAuth -->|Retries Exhausted Day 14| Cancel["Send Dunning Email and Suspend Access"]

    Check -->|Hard Decline 54 Expired| ABU["Account Updater (Visa VAU / MC ABU)"]
    ABU --> NewCard["Scheme Returns Updated PAN and Expiry"]
    NewCard --> ReAuth
```

---

## 10. Slot Locking & Concurrency: Optimistic, Pessimistic & Multi-Window

Inventory systems (movies, flights, concerts, and hotel rooms) separate a **temporary hold** from a **permanent booking**. The frontend improves user experience, but the backend database stays the single source of truth.

Related blueprints: [Movie Booking System](../Prep/07-Problem-Bank/E-commerce%20&%20Booking%20Systems/02-Design-Movie-Booking-System.md) and [Payment Gateway Blueprint](../Prep/07-Problem-Bank/Financial%20&%20Payment%20Systems/02-Design-Payment-Gateway.md).

### Optimistic vs. Pessimistic vs. Distributed Lease Matrix

| Locking Strategy | Mechanism | Best For | Pros | Cons & Risks |
| :--- | :--- | :--- | :--- | :--- |
| **Optimistic Locking** | `UPDATE ... SET version = version + 1 WHERE id = $1 AND version = $2` | Low-contention edits, cart price updates, profile writes | No lock wait; high read throughput | High retry rate on hot seats (concert drops) |
| **Pessimistic Locking** | `SELECT ... FROM seats WHERE id = $1 FOR UPDATE` inside SQL TX | Final booking commit, wallet debit, flight PNR issuance | Prevents concurrent row writes inside the DB | Holds DB connections; fails under 50K QPS hold storms |
| **Distributed Lease (Redis)** | Atomic Lua `SET seat_key hold_token NX EX 300` | Temporary 5 to 10 min holds for movies, flights, and events | Sub-2 ms latency; auto-expires via TTL | Volatile memory; needs DB fencing at commit time |
| **Hybrid (Recommended)** | Redis hold lease + SQL `FOR UPDATE` + `lock_version` at confirm | Production ticketing and airline checkout | Protects DB from read storms and guarantees zero double-booking | Extra code to reconcile hold and DB state |

> [!NOTE]
> **Airline Seats vs. Movie Tickets:** Airlines keep inventory inside Global Distribution Systems (GDS) such as Amadeus or Sabre. They issue a PNR time-limit hold (often 10 to 20 min) before ticket issuance. Movie platforms lock `show_seats` directly with Redis Lua scripts and PostgreSQL transactions.

### Two-Layer Slot-Locking Architecture

```mermaid
flowchart TD
    UI["Client UI (Web / App)"] -->|"1. Request hold (slotIds)"| API["Booking API"]
    API -->|"2. Atomic Lua SET NX EX 300"| Redis["Redis Lease Cache (Fast Filter)"]
    Redis -->|"Fail: key exists"| Reject["HTTP 409 Slot Taken"]
    Redis -->|"Pass: hold_token + expires_at"| API
    API -->|"3. Return hold_token + server clock"| UI
    API -->|"4. Broadcast SLOT_HELD"| WS["WebSocket / SSE Cluster"]
    UI -->|"5. Pay with hold_token + Idempotency-Key"| PayAPI["Checkout & Payment API"]
    PayAPI -->|"6. Verify lease + Extend IN_PAYMENT"| Redis
    PayAPI -->|"7. Charge PSP"| PSP["Payment Gateway"]
    PSP -->|"8. Success"| DB["PostgreSQL (SELECT FOR UPDATE + version)"]
    DB -->|"9. COMMIT BOOKED + Delete lease"| Redis
```

### Same User, Same Slot: Multi-Tab, Multi-Window & Multi-Device

A user can open the same movie seat or flight seat in Tab A, Tab B, a second browser window, or a phone. Each context has different coordination limits.

| Scope | Same Origin? | Frontend Mechanism | Backend Guarantee | Result for User |
| :--- | :--- | :--- | :--- | :--- |
| **Two Tabs (Same Browser)** | Yes | `BroadcastChannel` + `navigator.locks` (Web Locks API) | Shared `hold_token` bound to `(user_id, slot_id)` | Tab B syncs live, shows "Active in another tab", or resumes the same checkout |
| **Two Windows (Same Profile)** | Yes | `BroadcastChannel` + `localStorage` `storage` event | Same `hold_token` and `order_id` | Window B disables duplicate "Pay" or offers "Take over checkout" |
| **Incognito Window** | Isolated | None (storage and channels are isolated) | Backend checks `UNIQUE` active hold on `slot_id` and `user_id` | Backend recognizes owner or returns HTTP 409 |
| **Phone + Laptop (Same User)** | Different devices | None (no shared browser API) | Backend returns existing `hold_token` OR issues a new fenced `attempt_id` | Only one `order_id` and `Idempotency-Key` can win |
| **Two Different Users** | No | None | Atomic Redis `SET NX` + SQL `FOR UPDATE` | First writer wins; second gets HTTP 409 immediately |

> [!IMPORTANT]
> **Frontend Locks Are UX Only.** `BroadcastChannel`, `localStorage`, and `navigator.locks` never prevent double-booking across incognito windows, phones, or modified clients. The backend MUST enforce ownership and idempotency.

```mermaid
sequenceDiagram
    autonumber
    participant TabA as Tab A (Desktop)
    participant TabB as Tab B (Desktop / Phone)
    participant BC as BroadcastChannel (Same Profile)
    participant BE as Booking & Payment API
    participant Redis as Redis Lease Store
    participant DB as PostgreSQL

    TabA->>BE: POST /holds (slot A1, user U1)
    BE->>Redis: SET slot:A1 {user:U1, hold:H1, ver:1} NX EX 300
    Redis-->>BE: OK (expires_at = T0 + 300s)
    BE-->>TabA: 200 OK (holdToken H1, orderId O1, lockVer 1)
    TabA-->>BC: PostMessage (LOCK_ACTIVE, slot A1, hold H1)
    BC-->>TabB: Show "Checkout active in another tab"

    Note over TabB,BE: User still opens Tab B (or Phone) and clicks "Pay"
    TabB->>BE: POST /holds (slot A1, user U1)
    BE->>Redis: Inspect slot:A1 owner
    alt Policy: Resume Same Hold (Best UX)
        BE-->>TabB: 200 OK (same hold H1, order O1, remaining TTL)
    else Policy: Reject Duplicate Active Hold
        BE-->>TabB: 409 Conflict (slot already held by your session)
    end

    TabA->>BE: POST /checkout (order O1, hold H1, key K1)
    TabB->>BE: POST /checkout (order O1, hold H1, key K1 or K2)
    BE->>DB: INSERT orders_payment_attempt UNIQUE(order_id) WHERE state IN ('IN_PAYMENT','PAID')
    Note over BE,DB: Tab A wins unique constraint. Tab B gets existing state or 409.
    BE-->>TabA: Proceed to PSP with key K1
    BE-->>TabB: 409 or redirect to live status view (order O1)
```

### Production Fencing Pattern (Redis Hold + SQL Guard)

Use a monotonically increasing `lock_version` (fencing token) to block stale workers or expired tabs from committing a booking after another user claims the seat.

```sql
-- Only one active paid or in-flight booking per slot at any time.
CREATE UNIQUE INDEX uq_active_slot_booking
  ON slot_bookings (slot_id)
  WHERE status IN ('IN_PAYMENT', 'CONFIRMED');
```

```typescript
// Confirm only if the caller owns the exact hold_token and lock_version.
async function confirmSlotBooking(
  tx: DbTx,
  input: { slotId: string; userId: string; holdToken: string; lockVersion: number; orderId: string; paymentId: string },
) {
  const seat = await tx.query(
    `SELECT status, held_by_user_id, hold_token, lock_version, hold_expires_at, booked_order_id
     FROM inventory_slots
     WHERE id = $1
     FOR UPDATE`,
    [input.slotId],
  );
  const row = seat.rows[0];
  if (!row) throw new Error('SLOT_NOT_FOUND');

  // If the same order already succeeded (retry or webhook replay), return success.
  if (row.status === 'BOOKED' && row.booked_order_id === input.orderId) {
    return { status: 'ALREADY_CONFIRMED' as const };
  }

  // If the slot was re-sold or the fencing token changed, trigger auto-refund.
  if (row.status === 'BOOKED' || row.hold_token !== input.holdToken || row.lock_version !== input.lockVersion) {
    return { status: 'SLOT_LOST_REFUND_REQUIRED' as const };
  }

  await tx.query(
    `UPDATE inventory_slots
     SET status = 'BOOKED',
         booked_order_id = $1,
         payment_id = $2,
         lock_version = lock_version + 1
     WHERE id = $3`,
    [input.orderId, input.paymentId, input.slotId],
  );
  return { status: 'CONFIRMED' as const };
}
```

> [!TIP]
> **Same-Browser Guard:** Pair the server fencing token with `navigator.locks.request('checkout-' + orderId, { ifAvailable: true }, ...)` inside Tab A. If Tab B opens on the same browser profile, it detects the lock immediately without hitting the API.

---

## 11. End-to-End Flow: Disconnects, Closed Tabs & The 4:58 Timer Edge Case

Payments fail cleanly only when the **hold**, the **order**, and the **payment attempt** run as separate state machines with server-owned timestamps.

### Complete Slot and Payment State Machine

```mermaid
stateDiagram-v2
    [*] --> AVAILABLE
    AVAILABLE --> HELD: Acquire Redis Lease (TTL 300s)
    HELD --> AVAILABLE: User Cancels or Lease Expires (No Payment Started)
    HELD --> IN_PAYMENT: Click Continue before 05:00 (Add 120s Grace Cap)

    IN_PAYMENT --> CONFIRMED: Payment Succeeded + Hold Valid
    IN_PAYMENT --> PENDING_RECON: Network Timeout or Tab Closed
    IN_PAYMENT --> AVAILABLE: Hard Decline (Card Declined, Not Debited)

    PENDING_RECON --> CONFIRMED: Late Webhook Succeeded + Slot Still Free
    PENDING_RECON --> LATE_AUTH_REFUND: Late Webhook Succeeded + Slot Re-sold
    PENDING_RECON --> AVAILABLE: Provider Confirms Failed or Expired

    LATE_AUTH_REFUND --> REFUNDED: Auto-Void (Uncaptured) or Auto-Refund (Captured)
    CONFIRMED --> [*]
    REFUNDED --> [*]
```

### What Happens When the Tab Closes or Internet Drops

The outcome depends on **where** the drop occurs relative to the backend commit point. The frontend MUST NOT assume success or failure from a dropped connection.

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant FE as Browser / Mobile App
    participant BE as Merchant Backend
    participant Redis as Redis Hold Store
    participant PSP as Payment Gateway
    participant Bank as Bank / UPI Switch
    participant Worker as Recon Worker

    User->>FE: Click "Continue to Pay"
    FE->>BE: POST /checkout/start (holdToken, Idempotency-Key)

    alt Case A: Drop Before Request Reaches BE
        Note over FE,BE: No server record created
        Redis-->>Redis: Hold TTL expires at 05:00
        Note over User,Redis: Slot returns to AVAILABLE. Zero charge.
    else Case B: Drop After BE Starts PSP Call (Tab Closed / Wi-Fi Off)
        BE->>Redis: Transition slot to IN_PAYMENT (Grace TTL +120s)
        BE->>PSP: Create charge / PaymentIntent (same Idempotency-Key)
        PSP->>Bank: Auth / UPI ReqPay / 3DS2
        FE--xBE: Browser tab closed (HTTP socket dies)
        Bank-->>PSP: Approved (Money debited)
        PSP-->>BE: Async Webhook (payment.succeeded)
        BE->>BE: Verify HMAC + Deduplicate event_id
        BE->>BE: Run confirmSlotBooking() (idempotent)
        BE-->>User: Email / SMS / Push ticket confirmation
    else Case C: Both Sync Response AND Webhook Delayed
        Worker->>PSP: Poll GET /status after 30s, 2m, 10m
        PSP-->>Worker: Return terminal status (succeeded / failed)
        Worker->>BE: Apply same state transition (Confirm or Auto-Refund)
    end
```

| Drop Point | Money Debited? | Slot State | What Happens Next | User Experience on Return |
| :--- | :--- | :--- | :--- | :--- |
| **Before `POST /checkout/start` hits BE** | No | `HELD` until 05:00, then `AVAILABLE` | Hold expires cleanly via TTL | Shows "Session expired — select seats again" |
| **During `POST /checkout/start` (after BE receives)** | Maybe | `IN_PAYMENT` (grace TTL) | BE keeps running; client retry uses same `Idempotency-Key` | Polls `GET /orders/{id}/status` and shows live result |
| **During 3DS2 / UPI app switch** | Pending | `IN_PAYMENT` (grace TTL) | Bank sends result to PSP; PSP fires webhook | Deep link or "My Bookings" shows `PENDING`, then `CONFIRMED` |
| **After bank debit, before HTTP response** | Yes | `IN_PAYMENT` -> `CONFIRMED` | Webhook or recon worker fulfills booking server-side | Ticket appears in "My Bookings" plus email/SMS |
| **After hold grace expires, bank approves late** | Yes | Re-sold to User B | Server detects `SLOT_LOST_REFUND_REQUIRED` | Auto-void or auto-refund triggers; user notified |

> [!WARNING]
> **CAUTION: Do not cancel a payment on `beforeunload`, `pagehide`, or `visibilitychange`.** On mobile, switching to Google Pay, PhonePe, or an OTP app triggers those events. Canceling the order there releases a slot while the user approves the debit.

### The 4:58 / 5:00 Timer Edge Case (Late Click vs. Hard Cutoff)

Suppose the checkout screen shows a **5:00 countdown**. The user clicks **Continue** at **04:58**, leaving 2 seconds on the clock. Bank authorization takes 5 to 15 seconds.

```mermaid
flowchart LR
    T0["00:00 Hold Created<br/>(Server sets expires_at = T0 + 300s)"] --> T450["04:50 UI Warning<br/>(Client clock may lag 1-2s)"]
    T450 --> T458["04:58 User Clicks Continue<br/>(Server checks NOW() < expires_at)"]
    T458 -->|"Passes gate at 04:58.4"| Grace["04:58.4 -> IN_PAYMENT<br/>(One-time grace: +120s, hard cap 07:00)"]
    T458 -->|"Arrives late at 05:00.2"| Reject["HTTP 409 HOLD_EXPIRED<br/>(Do NOT call PSP)"]
    Grace --> Bank["04:59 - 05:08 Bank Auth / OTP"]
    Bank -->|"Approved before 07:00"| Book["CONFIRMED (Same Slot)"]
    Bank -->|"Approved after 07:00"| Race{"Slot still free?"}
    Race -->|"Yes"| Book
    Race -->|"No (sold to User B)"| Refund["Auto-Void or Auto-Refund"]
```

Follow four strict rules for timer cutoffs:

1. **Trust only the server clock.** Send `expiresAt` and `serverNow` in the hold response. Compute the UI countdown from the offset `expiresAt - (Date.now() + skew)`.
2. **Use a hard admission gate at the backend.** If `serverNow >= holdExpiresAt`, reject the request with `409 HOLD_EXPIRED` before calling the PSP.
3. **Extend once on valid payment start.** If `serverNow < holdExpiresAt` (such as 04:58.4), change `HELD` to `IN_PAYMENT` atomically. Add one non-renewable grace window (120 s for cards, 180 s for UPI).
4. **Never extend infinitely.** Enforce a hard cap (for example, `max_hold_time = 8 min`) so bots or stalled tabs cannot lock seats forever.

> [!NOTE]
> **Why Client Clocks Cannot Gate Payments:** A user's laptop clock can drift by seconds or be edited manually. A request clicked at "04:58" locally may reach the server at `05:00.2`. The server admission gate is always authoritative.

### Late-Authorization Resolution Outcomes

If the bank approves a charge **after** the `IN_PAYMENT` grace window expires, execute this exact decision table:

| Slot State When Late Auth Arrives | Action | Financial Operation |
| :--- | :--- | :--- |
| **Still `AVAILABLE` (nobody bought it)** | Re-acquire atomically and mark `CONFIRMED` | Capture (or keep) the funds and issue the ticket |
| **`HELD` by another user (not yet paid)** | Do **not** steal User B's active hold | Auto-void/refund User A, or wait only if business rules allow priority |
| **`BOOKED` by another user** | Mark order `FAILED_SLOT_UNAVAILABLE` | Issue **Void** (if uncaptured) or **Auto-Refund** (if captured) immediately |
| **Showtime/flight already departed** | Mark order `EXPIRED_LATE_PAYMENT` | Issue **Auto-Refund** immediately and send alert |

---

## 12. Duplicate-Payment Defense & Third-Party Providers (Stripe, Razorpay, Paddle, Adyen)

### Seven-Layer Duplicate-Payment Defense

No single check prevents duplicate charges across browsers, retries, networks, and PSPs. Combine seven independent layers:

```mermaid
flowchart TD
    L1["1. UI Guard: Disable button + navigator.locks"] --> L2["2. Client Key: UUID Idempotency-Key per checkout attempt"]
    L2 --> L3["3. Backend Lock: Atomic INSERT IN_PROGRESS + SHA-256 payload hash"]
    L3 --> L4["4. DB Constraint: UNIQUE(order_id) WHERE status IN ('IN_PAYMENT','CONFIRMED')"]
    L4 --> L5["5. PSP Key: Forward Idempotency-Key to gateway API"]
    L5 --> L6["6. Webhook Dedup: UNIQUE(provider, event_id) + HMAC check"]
    L6 --> L7["7. EOD Recon: 3-way match (Internal DB, PSP Settlement, Bank)"]
```

> [!IMPORTANT]
> **Always Hash the Request Body.** Store `sha256(canonical_payload)` alongside the `idempotency_key` (see [Section 3](#production-code-patterns)). If a client reuses the same key with a different amount or `order_id`, reject it with HTTP `422` or `409`.

### Provider Comparison Matrix

| Capability | Stripe (v1 / v2) | Razorpay | Paddle Billing | Adyen |
| :--- | :--- | :--- | :--- | :--- |
| **Idempotency Mechanism** | Header `Idempotency-Key` on `POST` | Endpoint-specific headers: `X-Payout-Idempotency`, `X-Refund-Idempotency`, `X-Transfer-Idempotency` | **No** client-supplied `Idempotency-Key` header on arbitrary `POST` calls | Header `idempotency-key` on `POST` (max 64 chars, UUID recommended) |
| **Key Retention (TTL)** | API v1: at least **24 hours**. API v2: **30 days** | Endpoint-scoped (exact retry tracking per payout, refund, or transfer) | N/A — use `GET` / list lookup before retrying a timed-out `POST` | **7 to 14 days** (longer than Stripe v1) |
| **Payload Mismatch** | Blocks request and returns error if params differ | Rejects with `BAD_REQUEST` error | Prevented by checking existing resource state first | Returns error on conflicting payload reuse |
| **Checkout / Order Expiry** | Checkout Session `expires_at`: **30 min min, 24 hr max** (default 24 hr) | Orders API anchors amount (`created` -> `attempted` -> `paid`); supports order expiry | Open checkouts and links expire; create a new transaction after expiry | Configurable payment session expiry (up to **24 hr**) |
| **Late Auth / Async Payment** | Webhooks: `checkout.session.async_payment_succeeded`, `.async_payment_failed`, `.expired` | Polls bank up to **72 hours** for late auth; auto-refunds if order is closed or resolved | Multiple payment attempts attach to one `Transaction`; once `completed`, cannot charge again | Async webhooks with `pspReference`; auto-cancel or refund on expired inventory |
| **Webhook Dedup Anchor** | `event.id` (`evt_...`) | `X-Razorpay-Event-Id` / `payment.id` | `event_id` (`evt_...`) | `pspReference` + `eventCode` |

### Provider-Specific Flows and Caveats

- **Stripe:** In current API versions, a Checkout Session creates the `PaymentIntent` only when the customer submits the page. Because `expires_at` has a **30-minute minimum**, use your own 5-minute Redis hold for movie or flight seats. Verify inventory inside your webhook handler or use manual capture (`capture_method: 'manual'`) and void if the slot expired.
- **Razorpay:** Always anchor checkout to an `order_id` created on the backend. When a bank lags during OTP or UPI, Razorpay initially shows the payment as failed (after roughly 10 min) and polls the bank for up to **72 hours**. Subscribe to `payment.authorized` and `order.paid` so late debits fulfill the order or trigger an auto-refund.
- **Paddle Billing:** Paddle separates `Transaction` (tax, total, items) from `Payment` (each card attempt). Do **not** blindly retry a timed-out `POST /transactions` request because Paddle does not accept a client `Idempotency-Key` header. First call `GET` / list to verify whether the transaction already exists, and deduplicate all webhooks on `event_id`.
- **Adyen:** Send a UUID in `idempotency-key` on every `POST /payments`, `/captures`, and `/refunds` call. Adyen retains keys for 7 to 14 days, which safely covers weekend retries and dead-letter queue replays.

---

## 13. Pitfalls, Staff-Level Harness Grill & Cheat Matrix

### Critical Pitfalls & Anti-Patterns

> [!WARNING]
> **Void vs. Refund Cost Trap:** Never issue a Refund for an uncaptured authorization. Always **Void** (`0420` / release hold) before settlement so you avoid losing non-refundable 1.5%-3.0% interchange and MDR fees.

- **Anti-Pattern:** Checking `idempotency_key` with a `SELECT` before `INSERT` -> **Remedy:** Insert the key atomically with `ON CONFLICT DO NOTHING` in `IN_PROGRESS` state before calling the gateway.
- **Anti-Pattern:** Fulfilling orders from frontend redirect URLs -> **Remedy:** Wait for a constant-time `HMAC-SHA256` verified webhook or server-side `GET /status` check.
- **Anti-Pattern:** Updating a single `balance` integer on a merchant account at 10K+ TPS -> **Remedy:** Use an append-only double-entry ledger and shard hot settlement accounts across 64+ sub-accounts.
- **Anti-Pattern:** Releasing a seat hold immediately when `beforeunload` fires -> **Remedy:** Keep the `IN_PAYMENT` lease until the server grace window expires or the PSP confirms failure.
- **Anti-Pattern:** Enforcing the 5-minute countdown only in React/JS -> **Remedy:** Gate payment admission with the server clock (`NOW() < hold_expires_at`).

### Staff-Level "Harness Grill"

#### Q1: A user clicks "Pay" twice or the gateway times out on a UPI/Card charge. How do you prevent double charging?

**Answer:** Acquire an atomic `IN_PROGRESS` lock on `idempotency_key` in the database before calling the gateway. Pass the same `Idempotency-Key` to the gateway. If the call times out (> 5 s), keep the order in `PENDING` and resolve it via webhook or polling.

#### Q2: Why can a webhook arrive _before_ your synchronous `POST /payment_intents` HTTP response returns?

**Answer:** Gateways dispatch webhooks in parallel as soon as the bank responds (`0110`, typically 300-800 ms), before your HTTP response finishes serializing. Your webhook handler **MUST** run idempotent state updates (`WHERE status IN ('CREATED', 'PENDING')`).

#### Q3: How does Netflix keep charging your card after your old plastic card expires?

**Answer:** Gateways use **Network Tokens** (Visa VTS / Mastercard MDES) or **Account Updater (VAU/ABU)**. When an issuer replaces a card, it pushes the update to the scheme, which refreshes the Network Token or stored PAN automatically.

#### Q4: The same user opens the same seat in two tabs and clicks "Pay" in both. What happens?

**Answer:** On one browser profile, `BroadcastChannel` and `navigator.locks` warn Tab B immediately. Across incognito or two devices, the backend enforces a partial `UNIQUE` index on `slot_id` and `order_id` where status is `IN_PAYMENT` or `CONFIRMED`. One request proceeds to the PSP, and the second returns `409 Conflict` or redirects to the live status screen.

#### Q5: The hold timer shows 5:00 minutes. The user clicks "Continue" at 4:58, and the bank takes 8 seconds. Do you sell the seat?

**Answer:** No, if the request reaches the server before `hold_expires_at`. The server atomically moves the slot from `HELD` to `IN_PAYMENT` and grants a single capped grace window (for example, +120 s). If bank approval arrives inside the grace window, the slot commits. If approval arrives after the seat was re-sold, the server issues an automatic void or refund.

#### Q6: Why must the server not cancel a payment when a user closes the tab?

**Answer:** Closing the tab or switching to a UPI app does not abort the bank authorization already in flight. Canceling the order risks releasing the seat while the bank debits the account. Keep the order in `IN_PAYMENT`, wait for the HMAC-verified webhook or status poll, and deliver the ticket by email or SMS.

#### Q7: A `POST /transactions` call to Paddle times out. Why must you not blindly retry it?

**Answer:** Paddle Billing does not accept a client-supplied `Idempotency-Key` header on arbitrary `POST` calls. The timed-out request may have succeeded on Paddle's servers. Run a `GET` or list lookup first to detect the created transaction before issuing a new `POST`.

### Summary Cheat Matrix

| Engineering Problem              | Recommended Pattern                                         | Fallback / Safety Net                              |
| :------------------------------- | :---------------------------------------------------------- | :------------------------------------------------- |
| **PCI-DSS Scope Reduction**      | Gateway Hosted Iframes + CSP/SRI + Token Vault              | Never log raw PAN or CVV2 in app logs.             |
| **Concurrent Clicks & Timeouts** | Atomic `IN_PROGRESS` Idempotency Lock + payload SHA-256     | Async webhook + `GET /status` reconciliation cron. |
| **Hot Seat / Slot Locking**      | Hybrid: Redis Lua lease (`SET NX EX`) + SQL `FOR UPDATE`    | Fencing `lock_version` + partial `UNIQUE` index.   |
| **Same User, Multiple Tabs**     | `BroadcastChannel` + `navigator.locks` (UX only)            | Server-side single active `order_id` per slot.     |
| **4:58 Timer Click Race**        | Server clock admission gate + one-time `IN_PAYMENT` grace   | Late auth auto-void / auto-refund if slot is lost. |
| **Closed Tab / Dropped Network** | Decoupled BE execution + webhook (`event_id` dedup)         | Delayed polling worker (30 s, 2 m, 10 m) + email.  |
| **Paddle Timed-Out `POST`**      | `GET` / list lookup before retry (no client key header)     | Deduplicate webhooks on `event_id`.                |
| **Order Fulfillment Trust**      | Constant-time `HMAC-SHA256` + 5-min replay window           | Never fulfill orders from frontend redirect URLs.  |
| **Financial Accuracy at Scale**  | Append-only Double-Entry Ledger + Sharded Hot Accounts      | Daily T+1 settlement file reconciliation.          |
| **Recurring Card Churn**         | Network Tokens (VTS/MDES) + MIT + Account Updater           | Smart Dunning retries on Soft Declines (`51`).     |
