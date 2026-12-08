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
  - [10. Pitfalls, Staff-Level Harness Grill \& Cheat Matrix](#10-pitfalls-staff-level-harness-grill--cheat-matrix)
    - [Critical Pitfalls \& Anti-Patterns](#critical-pitfalls--anti-patterns)
    - [Staff-Level "Harness Grill"](#staff-level-harness-grill)
      - [Q1: A user clicks "Pay" twice or the gateway times out on a UPI/Card charge. How do you prevent double charging?](#q1-a-user-clicks-pay-twice-or-the-gateway-times-out-on-a-upicard-charge-how-do-you-prevent-double-charging)
      - [Q2: Why can a webhook arrive _before_ your synchronous `POST /payment_intents` HTTP response returns?](#q2-why-can-a-webhook-arrive-before-your-synchronous-post-payment_intents-http-response-returns)
      - [Q3: How does Netflix keep charging your card after your old plastic card expires?](#q3-how-does-netflix-keep-charging-your-card-after-your-old-plastic-card-expires)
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

## 10. Pitfalls, Staff-Level Harness Grill & Cheat Matrix

### Critical Pitfalls & Anti-Patterns

> [!WARNING]
> **Void vs. Refund Cost Trap:** Never issue a Refund for an uncaptured authorization. Always **Void** (`0420` / release hold) before settlement so you avoid losing non-refundable 1.5%-3.0% interchange and MDR fees.

- **Anti-Pattern:** Checking `idempotency_key` with a `SELECT` before `INSERT` -> **Remedy:** Insert the key atomically with `ON CONFLICT DO NOTHING` in `IN_PROGRESS` state before calling the gateway.
- **Anti-Pattern:** Fulfilling orders from frontend redirect URLs -> **Remedy:** Wait for a constant-time `HMAC-SHA256` verified webhook or server-side `GET /status` check.
- **Anti-Pattern:** Updating a single `balance` integer on a merchant account at 10K+ TPS -> **Remedy:** Use an append-only double-entry ledger and shard hot settlement accounts across 64+ sub-accounts.

### Staff-Level "Harness Grill"

#### Q1: A user clicks "Pay" twice or the gateway times out on a UPI/Card charge. How do you prevent double charging?

**Answer:** Acquire an atomic `IN_PROGRESS` lock on `idempotency_key` in the database before calling the gateway. Pass the same `Idempotency-Key` to the gateway. If the call times out (> 5 s), keep the order in `PENDING` and resolve it via webhook or polling.

#### Q2: Why can a webhook arrive _before_ your synchronous `POST /payment_intents` HTTP response returns?

**Answer:** Gateways dispatch webhooks in parallel as soon as the bank responds (`0110`, typically 300-800 ms), before your HTTP response finishes serializing. Your webhook handler **MUST** run idempotent state updates (`WHERE status IN ('CREATED', 'PENDING')`).

#### Q3: How does Netflix keep charging your card after your old plastic card expires?

**Answer:** Gateways use **Network Tokens** (Visa VTS / Mastercard MDES) or **Account Updater (VAU/ABU)**. When an issuer replaces a card, it pushes the update to the scheme, which refreshes the Network Token or stored PAN automatically.

### Summary Cheat Matrix

| Engineering Problem              | Recommended Pattern                                     | Fallback / Safety Net                              |
| :------------------------------- | :------------------------------------------------------ | :------------------------------------------------- |
| **PCI-DSS Scope Reduction**      | Gateway Hosted Iframes + CSP/SRI + Token Vault          | Never log raw PAN or CVV2 in app logs.             |
| **Concurrent Clicks & Timeouts** | Atomic `IN_PROGRESS` Idempotency Lock + `PENDING` state | Async webhook + `GET /status` reconciliation cron. |
| **Order Fulfillment Trust**      | Constant-time `HMAC-SHA256` + 5-min replay window       | Never fulfill orders from frontend redirect URLs.  |
| **Financial Accuracy at Scale**  | Append-only Double-Entry Ledger + Sharded Hot Accounts  | Daily T+1 settlement file reconciliation.          |
| **Recurring Card Churn**         | Network Tokens (VTS/MDES) + MIT + Account Updater       | Smart Dunning retries on Soft Declines (`51`).     |
