# Payment Modes, Cards, UPI, Gateways & Switching (Part 1)

> **Quick Summary:** How money moves across Cards, UPI, Payment Gateways, ATMs, and Vouchers, including the actors, protocols, and tech stacks.

> **Navigation**: **[Part 1: Cards, UPI, Gateways & Switching](Payment_Systems_Part1_Cards_UPI_Gateways_and_Switching.md)** | **[Part 2: Engineering, Security & Operations](Payment_Systems_Part2_Engineering_Security_and_Operations.md)** | **[Part 3: Concurrency, Edge Cases & Providers](Payment_Systems_Part3_Concurrency_Edge_Cases_and_Providers.md)**

---

## Table of Contents

- [1. Payment Modes Comparison Matrix](#1-payment-modes-comparison-matrix)
- [2. Core Actors \& Tech Stack](#2-core-actors--tech-stack)
- [3. How Card Payments Work (Magstripe, EMV Chip, NFC)](#3-how-card-payments-work-magstripe-emv-chip-nfc)
  - [How Each Card Interface Works](#how-each-card-interface-works)
  - [End-to-End Card Authorization Flow (300 ms to 800 ms)](#end-to-end-card-authorization-flow-300-ms-to-800-ms)
- [4. How UPI Works (Real-Time A2A)](#4-how-upi-works-real-time-a2a)
  - [The 4-Party UPI Architecture](#the-4-party-upi-architecture)
  - [UPI Protocol and Security](#upi-protocol-and-security)
  - [Flow A: UPI Push via NPCI (QR or Intent, 1 to 3 Seconds)](#flow-a-upi-push-via-npci-qr-or-intent-1-to-3-seconds)
  - [Flow B: UPI Pull via NPCI (Collect Request — P2M Only)](#flow-b-upi-pull-via-npci-collect-request--p2m-only)
  - [Flow C: NPCI Pending and Timeout Recovery (`ReqChkTxn`)](#flow-c-npci-pending-and-timeout-recovery-reqchktxn)
- [5. How a Payment Gateway Works](#5-how-a-payment-gateway-works)
  - [Core Gateway Functions](#core-gateway-functions)
- [6. Payment Providers: Gateways, MoR, Orchestrators \& Switches](#6-payment-providers-gateways-mor-orchestrators--switches)
  - [Who Manages What Across the Stack](#who-manages-what-across-the-stack)
  - [Key Architectural Differences](#key-architectural-differences)
- [7. Dual-Message vs Single-Message \& ATM Cash Withdrawals](#7-dual-message-vs-single-message--atm-cash-withdrawals)
  - [Dual-Message System (DMS) vs Single-Message System (SMS)](#dual-message-system-dms-vs-single-message-system-sms)
  - [ATM Cash Withdrawal Flow (Single-Message + Auto-Reversal)](#atm-cash-withdrawal-flow-single-message--auto-reversal)
- [8. Closed-Loop vs Open-Loop Vouchers \& Gift Cards](#8-closed-loop-vs-open-loop-vouchers--gift-cards)
- [9. Security, Cryptography \& Edge-Case Q\&A](#9-security-cryptography--edge-case-qa)
  - [End-to-End Security Architecture](#end-to-end-security-architecture)
  - [Edge-Case Q\&A](#edge-case-qa)
    - [Q1: Why do cards settle in 1 to 2 days, while UPI posts in 1 to 3 seconds?](#q1-why-do-cards-settle-in-1-to-2-days-while-upi-posts-in-1-to-3-seconds)
    - [Q2: If an attacker steals the encrypted PIN block from transaction $N$, why can they not decrypt transaction $N+1$?](#q2-if-an-attacker-steals-the-encrypted-pin-block-from-transaction-n-why-can-they-not-decrypt-transaction-n1)
    - [Q3: How does an Issuer detect a chip card copied onto a magnetic stripe?](#q3-how-does-an-issuer-detect-a-chip-card-copied-onto-a-magnetic-stripe)
- [10. Summary Cheat Matrix](#10-summary-cheat-matrix)

---

## 1. Payment Modes Comparison Matrix

Different payment modes move money from buyer to seller over distinct rails, protocols, and settlement cycles.

| Payment Mode                            | Direction                          | Primary Protocol & Tech Stack            | Settlement Speed                            | Typical Fee (MDR)      | Best For                                |
| :-------------------------------------- | :--------------------------------- | :--------------------------------------- | :------------------------------------------ | :--------------------- | :-------------------------------------- |
| **Card Present (POS Tap/Insert)**       | Pull (Merchant initiates)          | EMV APDU, ISO 8583 over TCP/TLS, HSM     | Auth under 800 ms. Interbank T+1 to T+2.    | 1.5% - 3.0%            | Retail stores, restaurants, transit     |
| **Card Not Present (Online)**           | Pull (Gateway initiates)           | HTTPS REST/JSON -> 3DS2 -> ISO 8583      | Auth 1 - 3 s. Interbank T+1 to T+2.         | 2.0% - 3.5%            | E-commerce, SaaS subscriptions          |
| **UPI (India Real-Time A2A)**           | Push (QR/Intent) or Pull (Collect) | REST/XML over private MPLS, NPCI CL SDK  | Account post 1 - 3 s. Deferred Net Settlement (DNS). | 0% (bank P2M). Up to 1.1% (PPI > INR 2,000) | Instant mobile checkout, P2P, QR        |
| **Payment Gateway (Orchestrator)**      | Abstraction Layer                  | Hosted Iframe/SDK, Token Vault, Webhooks | Depends on underlying rail                  | +0.2% - 0.5% markup    | Unified API over Cards, UPI, NetBanking |
| **ATM Cash Withdrawal**                 | Pull (Single-Message)              | ISO 8583 `0200` / `0210` + HSM PIN Block | Instant ledger debit                        | Flat interbank fee     | Physical cash dispensing                |
| **Bank Transfer (ACH / IMPS / FedNow)** | Push or Pull                       | ISO 20022 XML, NACHA flat files          | ACH T+1 to T+3. FedNow/IMPS instant.        | Flat (USD 0.10 - 0.50) | Payroll, B2B invoices, high-ticket      |
| **Closed-Loop Voucher / Gift Card**     | Internal Ledger                    | Private REST/gRPC + ACID SQL DB          | Instant internal row update                 | 0% (No bank rails)     | Brand gift cards, store credits         |

> [!NOTE]
> **Push vs. Pull:** In a **Push** payment (UPI QR, FedNow), the buyer instructs the buyer bank to send money. In a **Pull** payment (Credit Card, ACH Debit), the seller sends a claim to pull funds from the buyer bank.

---

## 2. Core Actors & Tech Stack

Every card or gateway payment routes through five core layers. Each layer runs specialized hardware and network protocols.

```mermaid
flowchart TD
    accTitle: Five core payment layers
    accDescr: Linear vertical flow from buyer through merchant POS or app, gateway, card scheme or central switch, issuing bank CBS, and HSM.
    A1["1. Point of Interaction (Buyer -> Merchant POS or App)"]
    A2["2. Payment Gateway / Acquirer"]
    A3["3. Network / Central Switch (Visa, Mastercard, NPCI)"]
    A4["4. Issuing Bank CBS (Customer Account)"]
    A5["5. HSM (FIPS 140-2 Level 3 - PIN & ARQC)"]

    A1 --> A2 --> A3 --> A4 --> A5
```

| Layer                             | Responsibility                                                                     | Hardware & Software Tech Stack                                           |
| :-------------------------------- | :--------------------------------------------------------------------------------- | :----------------------------------------------------------------------- |
| **1. Point of Interaction**       | Captures card data, encrypts PIN, or renders checkout UI.                          | POS Terminal (Embedded Linux/RTOS, PCI-PTS), Mobile App, Browser Iframe. |
| **2. Payment Gateway / Acquirer** | Tokenizes PANs, checks fraud, and translates JSON to banking wires.                | Go / Java / Rust microservices, Redis (idempotency), PCI Level 1 Vault.  |
| **3. Network / Central Switch**   | Routes messages by BIN or VPA, runs Stand-In Processing (STIP), and nets balances. | Mainframe / High-throughput C++ switches, private MPLS leased lines.     |
| **4. Issuing Bank CBS**           | Checks account balance, credit limit, and velocity rules. Posts ledger entries.    | Core Banking System (CBS), ACID relational databases, event streams.     |
| **5. HSM**                        | Verifies dynamic chip cryptograms (ARQC) and decrypts PIN blocks in hardware.      | Dedicated tamper-resistant HSM appliances (Thales, Utimaco), AES / 3DES. |

---

## 3. How Card Payments Work (Magstripe, EMV Chip, NFC)

Physical cards store and transmit credentials differently across three hardware generations.

```mermaid
flowchart TD
    accTitle: Three card interface generations
    accDescr: Comparison of magnetic stripe static data, EMV contact chip dynamic ARQC, and contactless NFC DPAN.
    subgraph Magstripe["1. Magnetic Stripe (Swipe)"]
        M1["Static Magnetized Particles"] --> M2["Track 1 and Track 2 Plaintext"]
        M2 --> M3["Static CVV1 (Easily Cloned)"]
    end

    subgraph EMV["2. EMV Contact Chip (Insert)"]
        E1["Microcontroller (ISO 7816)"] --> E2["APDU Challenge-Response"]
        E2 --> E3["Dynamic ARQC Cryptogram per Tx"]
    end

    subgraph NFC["3. Contactless NFC (Tap)"]
        N1["13.56 MHz Radio (ISO 14443)"] --> N2["Wireless Induction Power"]
        N2 --> N3["Dynamic ARQC + Device Token (DPAN)"]
    end
```

### How Each Card Interface Works

- **Magstripe (ISO 7813 Track 2):** The stripe stores PAN, Expiry, Service Code, and static `CVV1` in plaintext. Attackers can clone the stripe because the data never changes.
- **EMV Chip (ISO 7816):** The chip runs JavaCard or Multos OS inside a secure microcontroller. The terminal sends a random Unpredictable Number (`UN`). The chip hashes `UN`, transaction counter (`ATC`), amount, and secret keys into a one-time **ARQC** cryptogram.
- **Contactless NFC (ISO 14443):** NFC operates within 4 cm at 13.56 MHz. Mobile wallets (Apple Pay, Google Pay) replace the real card number with a **DPAN (Device PAN)** inside the Secure Element (`eSE`) or Cloud HCE.

### End-to-End Card Authorization Flow (300 ms to 800 ms)

```mermaid
flowchart TD
    accTitle: End-to-end card authorization flow
    accDescr: Linear 8-step flow from tap or insert through EMV ARQC generation, ISO 8583 0100 routing, HSM verification, and 0110 approval or decline.
    C1["1. Customer taps (NFC) or inserts (EMV) card at POS terminal"]
    C2["2. POS reads chip data (SELECT AID, GET PROCESSING OPTIONS, READ RECORD)"]
    C3["3. Chip runs GENERATE AC and returns dynamic ARQC + ATC counter"]
    C4["4. If PIN is required, POS encrypts PIN block under DUKPT key"]
    C5["5. POS sends ISO 8583 0100 via Acquirer and Scheme (routed by BIN)"]
    C6["6. Issuer HSM verifies ARQC, decrypts PIN block, and creates ARPC"]
    C7["7. Issuer checks balance and fraud rules -> returns ISO 8583 0110 (00 Approved)"]
    C8["8. POS passes ARPC to chip; chip validates ARPC and generates TC"]

    C1 --> C2 --> C3 --> C4 --> C5 --> C6 --> C7 --> C8
    C7 -. "Insufficient funds (51)" .-> CD["ISO 8583 0110 Declined"]
```

---

## 4. How UPI Works (Real-Time A2A)

**UPI (Unified Payments Interface)** bypasses card networks completely. It moves money directly between bank accounts in 1 to 3 seconds by resolving a **Virtual Payment Address (VPA)** such as `alice@okaxis`.

### The 4-Party UPI Architecture

1. **UPI App (Payer / Payee App):** Consumer-facing app (Google Pay, PhonePe, Paytm) backed by a sponsor bank.
2. **NPCI Central Switch:** Central clearinghouse that resolves VPAs to bank accounts, routes XML messages, and nets interbank positions.
3. **Remitter Bank (Payer Bank):** Debits the buyer account after verifying the encrypted **MPIN**.
4. **Beneficiary Bank (Payee Bank):** Credits the merchant or receiver account immediately.

### UPI Protocol and Security

- **Protocol:** Asynchronous stateless **XML over HTTPS** (`ReqPay`, `RespPay`, `ReqValAdd`, `RespValAdd`) runs over private MPLS/VPN links between banks and NPCI.
- **NPCI Common Library (CL):** The tamper-proof **NPCI CL SDK** intercepts the MPIN on the phone. It encrypts the MPIN with the bank public key, device ID, and timestamp, then returns the encrypted payload to the UPI app.
- **Two Modes:**
  - **Push (Scan QR / Intent):** The user scans a `upi://pay?pa=...` QR or opens an intent deep link, then enters the MPIN.
  - **Pull (Collect Request):** Restricted mode (NPCI discontinued P2P collect requests on Oct 1, 2025, allowing P2M flows only). The merchant enters the user VPA, and the PSP bank sends a collect alert for MPIN approval.

### Flow A: UPI Push via NPCI (QR or Intent, 1 to 3 Seconds)

```mermaid
flowchart TD
    accTitle: UPI Push payment flow via NPCI
    accDescr: Linear 7-step UPI Push flow routed through the PSP sponsor bank, covering VPA lookup, NPCI CL MPIN encryption, bank debit, bank credit, and UTR confirmation.
    U1["1. Payer scans QR or opens UPI intent (upi://pay) in app"]
    U2["2. App -> PSP Sponsor Bank -> NPCI ReqValAdd -> Beneficiary Bank checks VPA"]
    U3["3. App shows verified merchant name from RespValAdd"]
    U4["4. Payer enters MPIN inside NPCI CL overlay (encrypted on device)"]
    U5["5. App -> PSP Bank -> NPCI routes ReqPay -> Remitter Bank debits payer"]
    U6["6. NPCI routes ReqPay -> Beneficiary Bank credits merchant immediately"]
    U7["7. NPCI -> PSP Bank -> App returns RespPay SUCCESS + UTR number"]

    U1 --> U2 --> U3 --> U4 --> U5 --> U6 --> U7
    U6 -. "Beneficiary timeout" .-> UP["PENDING (see Flow C below)"]
```

### Flow B: UPI Pull via NPCI (Collect Request — P2M Only)

```mermaid
flowchart TD
    accTitle: UPI Pull collect flow via NPCI
    accDescr: Linear 6-step UPI Collect flow from merchant VPA entry through NPCI collect notification, MPIN approval, bank routing, and RespPay confirmation.
    P1["1. Merchant enters payer VPA (for example, alice@okaxis) on checkout"]
    P2["2. PSP Sponsor Bank sends ReqPay (type COLLECT) to NPCI"]
    P3["3. NPCI routes collect alert to payer UPI app (with expiry timer)"]
    P4["4. Payer approves request and enters MPIN inside NPCI CL overlay"]
    P5["5. NPCI routes ReqPay debit to Remitter Bank, then credit to Beneficiary Bank"]
    P6["6. NPCI -> PSP Banks return RespPay SUCCESS + UTR to both apps"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6
    P3 -. "User declines or timer expires" .-> PX["DECLINED / EXPIRED (zero debit)"]
```

### Flow C: NPCI Pending and Timeout Recovery (`ReqChkTxn`)

```mermaid
flowchart TD
    accTitle: NPCI pending status recovery flow
    accDescr: Linear 5-step flow showing how NPCI resolves a debit timeout using PSP-initiated ReqChkTxn polling and T+1 Deferred Net Settlement reconciliation.
    R1["1. Remitter Bank debits payer, then Beneficiary Bank times out"]
    R2["2. NPCI marks transaction PENDING (do NOT tell user to retry blindly)"]
    R3["3. PSP Sponsor Bank runs ReqChkTxn status query with original txn ID"]
    R4["4. NPCI returns final state: SUCCESS, FAILED (auto-reverse), or DEEMED"]
    R5["5. Interbank net balances settle in NPCI T+1 DNS cycle"]

    R1 --> R2 --> R3 --> R4 --> R5
```

> [!IMPORTANT]
> **Why UPI Differs from Cards:** Card networks use a two-step **Hold (`0100`) then Batch Clear (`1240`)** cycle. NPCI UPI posts debits and credits immediately in 1 to 3 seconds and resolves timeouts through `ReqChkTxn` plus T+1 Deferred Net Settlement (DNS).

---

## 5. How a Payment Gateway Works

A **Payment Gateway** (Stripe, Razorpay, Adyen, PayU) sits between a merchant app and banking rails. Merchants integrate **one REST API** instead of separate Visa ISO 8583, NPCI UPI XML, and ACH integrations.

```mermaid
flowchart TD
    accTitle: Payment gateway architecture flow
    accDescr: Linear flow from merchant app and PCI tokenization vault through gateway API, smart router, protocol translator, banking rails, ledger, and webhook.
    G1["1. Merchant App loads hosted iframe -> Tokenization Vault returns token pm_123"]
    G2["2. Merchant App calls Gateway API (token pm_123 + Idempotency-Key)"]
    G3["3. Risk engine scores fraud; Smart Router selects best acquirer by BIN"]
    G4["4. Protocol Translator converts JSON to ISO 8583, NPCI XML, or ISO 20022"]
    G5["5. Double-entry Ledger DB records state atomically"]
    G6["6. Gateway sends signed HMAC webhook to Merchant Backend"]

    G1 --> G2 --> G3 --> G4 --> G5 --> G6
```

### Core Gateway Functions

1. **PCI Isolation:** Hosted iframes capture raw card numbers on the gateway domain so merchant servers never touch PAN or CVV data.
2. **Tokenization Vault:** The vault encrypts card data with HSM-backed AES-256 keys and returns a safe token (`pm_xxx`).
3. **Fraud & Risk Engine:** The engine scores device fingerprint, IP velocity, geolocation, and BIN rules in under 50 ms.
4. **Smart Routing:** The router inspects the card BIN and live acquirer health, then routes traffic to the acquirer with the highest approval rate.
5. **Protocol Translation:** The translator converts `JSON` requests into `ISO 8583` bitmaps, signed `XML` for UPI, or `NACHA` batch files for ACH.
6. **Ledger & Webhooks:** The ledger records every state transition (`CREATED` -> `AUTHORIZED` -> `CAPTURED` -> `SETTLED`) and pushes signed webhooks.

---

## 6. Payment Providers: Gateways, MoR, Orchestrators & Switches

Real-world payment stacks combine multiple provider types. Each layer has a distinct legal role, technical scope, and governing authority.

```mermaid
flowchart TD
    accTitle: Payment provider ecosystem layers
    accDescr: Shows merchants routing through gateways, orchestrators, or Merchants of Record down to acquirers, card schemes, NPCI, and regulators.
    Merchant["Merchant / SaaS Business"] -->|Option A Direct API| Gateway["Payment Gateway / Processor (Stripe, Razorpay, Adyen)"]
    Merchant -->|Option B Multi-Gateway| Orch["Payment Orchestrator (Juspay, Primer)"]
    Merchant -->|Option C Tax & Legal Offload| MoR["Merchant of Record - MoR (Paddle, Cleverbridge, FastSpring)"]

    Orch -->|Smart Routing| Gateway
    MoR -->|Resells & Collects Tax| Gateway
    POS["Physical Terminal (Verifone, Ingenico)"] -->|P2PE Encrypted| Acq["Acquirer Bank"]
    Gateway --> Acq
    Acq -->|Card Rails| CardNet["Card Scheme (Visa, Mastercard)"]
    Gateway -->|UPI Rails| NPCI["NPCI Switch (UPI, RuPay, IMPS)"]
    CardNet --> Reg["Central Bank & Regulators (RBI, Fed, PCI-SSC)"]
    NPCI --> Reg
```

### Who Manages What Across the Stack

| Provider / Entity | Category                         | Legal Seller of Record                          | Who Manages Tax, Fraud, Routing & Uptime                                                                |
| :---------------- | :------------------------------- | :---------------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **Stripe**        | Global Gateway & Processor       | **Merchant**                                    | Stripe manages PCI vault, Radar fraud, 3DS2, and acquirer routing. Merchant files local VAT/GST.        |
| **Adyen**         | Global Enterprise Acquirer       | **Merchant**                                    | Adyen combines gateway, risk engine, and direct local acquiring across global card schemes.             |
| **Razorpay**      | India Full-Stack Gateway         | **Merchant**                                    | Razorpay manages UPI, Cards, NetBanking, RBI tokenization, and AutoPay mandates.                        |
| **Paddle**        | Merchant of Record (MoR)         | **Paddle**                                      | Paddle resells the software, calculates and remits global VAT/GST/Sales Tax, and handles chargebacks.   |
| **Cleverbridge**  | Enterprise B2B MoR               | **Cleverbridge**                                | Cleverbridge manages global B2B tax compliance, invoicing, subscriptions, and multi-currency payouts.   |
| **Juspay**        | Payment Orchestrator & UPI Infra | **Merchant**                                    | Juspay sits above Stripe, Razorpay, and PayU to route traffic dynamically and power UPI switches.       |
| **Verifone**      | POS Hardware & 2Checkout MoR     | **Merchant** (POS) / **2Checkout** (Online MoR) | Verifone builds PCI-PTS terminals, runs EMV kernels, and injects P2PE/DUKPT keys.                       |
| **NPCI**          | Central Switch Operator (India)  | **N/A (National Rail)**                         | Non-profit owned by Indian banks under **RBI** oversight. Operates UPI, RuPay, IMPS, and NACH switches. |

### Key Architectural Differences

1. **Gateway (Stripe, Razorpay) vs. Merchant of Record (Paddle, Cleverbridge):**
   - With a **Gateway**, you are the legal seller and must register for VAT or sales tax in each jurisdiction.
   - With an **MoR**, the MoR buys the software from you and resells it to the buyer. The MoR handles global tax and chargebacks for ~5% + USD 0.50.
2. **Gateway (Razorpay, Stripe) vs. Orchestrator (Juspay):**
   - A **Gateway** connects you to banks and card schemes.
   - An **Orchestrator** connects you to multiple gateways through one SDK and fails over automatically when one gateway degrades.
3. **Who Governs the Rules:**
   - **RBI (India) / Federal Reserve (US) / ECB (EU):** Set settlement rules, KYC limits, and mandatory 2FA (RBI e-Mandates, EU PSD2).
   - **PCI-SSC:** Audits and enforces PCI-DSS v4.0 rules for storing and transmitting card data.
   - **NPCI / Visa / Mastercard:** Manage network uptime, BIN tables, interchange rates, and dispute arbitration.

> [!TIP]
> **Idempotency, Expiry & Duplicate Payments:** For how Stripe, Razorpay, Paddle, and Adyen handle idempotency keys, checkout expiry, and late authorizations, see [Part 3, Section 3](Payment_Systems_Part3_Concurrency_Edge_Cases_and_Providers.md#3-duplicate-payment-defense--third-party-providers-stripe-razorpay-paddle-adyen).

---

## 7. Dual-Message vs Single-Message & ATM Cash Withdrawals

Card networks separate **real-time authorization** from **actual money movement** across two models.

### Dual-Message System (DMS) vs Single-Message System (SMS)

- **Dual-Message (DMS — Credit Cards & Retail Tap/Insert):**
  - **Phase 1 (Real-Time Auth):** ISO 8583 `0100` / `0110` places a **Hold** on available balance. No money moves yet.
  - **Phase 2 (Batch Clearing & Settlement):** At End of Day, the acquirer submits batch clearing files (`1240` in ISO 8583:1993, or Visa Base II / Mastercard IPM). The scheme nets interbank balances, and central bank RTGS transfers funds at T+1 or T+2.
- **Single-Message (SMS — ATMs & PIN-Debit):**
  - Authorization and clearing happen in **one message** (`0200` Financial Request / `0210` Response). The ledger is debited immediately.

```mermaid
flowchart TD
    accTitle: Dual-message clearing and settlement flow
    accDescr: Linear 5-step flow from real-time 0100 hold through end-of-day batch clearing, multilateral netting, RTGS transfer, and merchant payout.
    Auth["Phase 1: Real-Time Auth (0100 / 0110) - Issuer places HOLD on balance"] -->|End of Day Batch Close| Clear["Phase 2: Batch Clearing (1240 / Base II / IPM) - Submit final amounts + tips"]
    Clear --> Netting["Card Scheme Multilateral Netting"]
    Netting --> RTGS["Central Bank RTGS / Fedwire - Net Funds Move: Issuer to Acquirer"]
    RTGS --> Payout["Acquirer Credits Merchant minus MDR"]
```

### ATM Cash Withdrawal Flow (Single-Message + Auto-Reversal)

```mermaid
flowchart TD
    accTitle: ATM cash withdrawal and auto-reversal flow
    accDescr: Linear single-message ISO 8583 0200 withdrawal flow with dashed 0420 auto-reversal path for bill jams or untaken cash.
    W1["1. Customer inserts card, enters PIN, and selects USD 100"]
    W2["2. ATM reads chip and encrypts PIN block (ISO Format 0)"]
    W3["3. ATM sends ISO 8583 0200 (single-message debit) via Switch to Issuer"]
    W4["4. Issuer verifies PIN, balance, and daily limit -> returns 0210 (00 Approved)"]
    W5["5. Dispenser picks notes, checks sensors, and dispenses USD 100"]
    W6["6. Where required by network spec, ATM sends ISO 8583 0220 completion advice"]
    W7["7. ATM returns card and prints receipt"]

    W1 --> W2 --> W3 --> W4 --> W5 --> W6 --> W7
    W5 -. "Bill jam / cash not taken" .-> WR["ATM sends 0420 Reversal -> Issuer credits back USD 100 (0430)"]
```

---

## 8. Closed-Loop vs Open-Loop Vouchers & Gift Cards

Gift cards use different architectures depending on whether they run on private brand servers or public card networks.

```mermaid
flowchart TD
    accTitle: Closed-loop versus open-loop gift card architecture
    accDescr: Compares single-brand closed-loop stored value ledger with open-loop prepaid card routed over Visa or Mastercard networks.
    subgraph ClosedLoop["Closed-Loop Gift Card (Starbucks, Amazon)"]
        CL_POS["Brand POS or Website"] -->|Private REST / gRPC API| CL_SVC["Retailer Stored Value Service"]
        CL_SVC -->|Atomic Row Lock| CL_DB[("Brand Gift Card Ledger DB")]
        CL_DB -->|Balance Deducted| CL_SVC
        CL_SVC -->|HTTP 200 OK - 0% Interchange| CL_POS
    end

    subgraph OpenLoop["Open-Loop Gift Card (Vanilla Visa, Prepaid)"]
        OL_POS["Any Merchant POS"] -->|ISO 8583 Tap/Swipe| OL_ACQ["Acquirer"]
        OL_ACQ -->|Network Switch| OL_SCHEME["Visa / Mastercard"]
        OL_SCHEME -->|BIN Match| OL_PREPAID["Prepaid Program Manager (InComm / Blackhawk)"]
        OL_PREPAID -->|Verify & Deduct| OL_CORE[("Prepaid Ledger DB")]
    end
```

| Dimension            | Closed-Loop Card (Retailer Voucher)                           | Open-Loop Card (Prepaid Visa / Mastercard)                        |
| :------------------- | :------------------------------------------------------------ | :---------------------------------------------------------------- |
| **Acceptance**       | Single brand or merchant group only                           | Any merchant accepting Visa or Mastercard                         |
| **Protocol**         | Private REST/JSON or aggregator API (SVS, Blackhawk)          | Standard Visa Base I/II or Banknet (ISO 8583)                     |
| **Interchange Fees** | 0% (Merchant owns the ledger)                                 | Standard 1.5% - 3.0% Interchange + Processing fees                |
| **Regulation**       | Gift certificate & escheatment laws                           | Full KYC/AML, FinCEN, and banking partner required                |
| **Activation**       | Inactive on rack. Activated at register via barcode (`POSA`). | Inactive on rack. Activated via `POSA` packet to Program Manager. |

---

## 9. Security, Cryptography & Edge-Case Q&A

### End-to-End Security Architecture

```mermaid
flowchart TD
    accTitle: End-to-end payment security architecture
    accDescr: Linear 5-step flow from PCI-PTS terminal and P2PE/DUKPT encryption through TLS/MPLS transit and ISO 8583 Field 52 to FIPS 140-2 Level 3 HSM decryption.
    S1["1. PCI-PTS terminal captures PIN and encrypts under P2PE / DUKPT key"]
    S2["2. ISO 8583 Field 52 carries encrypted PIN block"]
    S3["3. Message travels over TLS 1.3 or private MPLS network"]
    S4["4. Issuing core routes PIN block to FIPS 140-2 Level 3 HSM"]
    S5["5. HSM derives key (AES-DUKPT / 3DES) and verifies PIN in hardware"]

    S1 --> S2 --> S3 --> S4 --> S5
```

### Edge-Case Q&A

#### Q1: Why do cards settle in 1 to 2 days, while UPI posts in 1 to 3 seconds?

**Answer:** Cards use a **Dual-Message System (DMS)** built for credit and tips. Auth (`0100`) places a hold, and batch clearing (`1240`) settles via RTGS at T+1 or T+2. UPI posts customer debits and credits synchronously in 1 to 3 seconds, then settles net interbank balances in daily NPCI Deferred Net Settlement (DNS) cycles.

#### Q2: If an attacker steals the encrypted PIN block from transaction $N$, why can they not decrypt transaction $N+1$?

**Answer:** Terminals use **DUKPT (Derived Unique Key Per Transaction)** and migrate from 3DES to AES-DUKPT. The HSM keeps the Base Derivation Key (`BDK`) and injects only an Initial PIN Encryption Key (`IPEK`) derived from `BDK` plus the initial `KSN`. The terminal derives a one-time session key from its `IPEK` and current `KSN`, then erases it.

#### Q3: How does an Issuer detect a chip card copied onto a magnetic stripe?

**Answer:** During card personalization, the issuer HSM computes a static `iCVV` with Service Code `999` and stores it in chip memory, while Track 2 carries the card's real service code (such as `201`). When a fraudster copies chip data onto a magstripe, the HSM computes the expected `CVV1` against `201` instead of `999`. The mismatch fails validation, and the issuer declines with code `05`.

---

## 10. Summary Cheat Matrix

| Need / Scenario                       | Rail / Provider to Use                   | Key Mechanism                                                                   |
| :------------------------------------ | :--------------------------------------- | :------------------------------------------------------------------------------ |
| **In-person retail card payment**     | EMV Chip / NFC + ISO 8583 `0100`         | Dynamic `ARQC` verified by HSM. Batch `1240` clearing at EOD.                   |
| **Instant mobile checkout (India)**   | UPI Intent / QR + NPCI XML               | `ReqValAdd` resolves VPA. NPCI CL encrypts MPIN. `ReqPay` posts CBS.            |
| **Unified online checkout (Web/App)** | Payment Gateway (Stripe/Adyen/Razorpay)  | Hosted Iframe -> Token Vault (`pm_...`) -> Smart Router -> Protocol Translator. |
| **Global SaaS tax & compliance**      | Merchant of Record (Paddle/Cleverbridge) | MoR acts as legal reseller, remits VAT/GST, and absorbs chargebacks.            |
| **Multi-gateway uptime & routing**    | Payment Orchestrator (Juspay)            | Single SDK routes across Stripe, Razorpay, and PayU by live success rate.       |
| **ATM cash withdrawal**               | Single-Message ISO 8583 `0200`           | Immediate debit. Sensors trigger `0420` auto-reversal on jam.                   |
| **Zero-fee brand store credit**       | Closed-Loop Stored Value API             | Private REST/gRPC + ACID SQL ledger. No card network or interchange.            |

---

> **Continue to [Part 2: Engineering, Security & Operations](Payment_Systems_Part2_Engineering_Security_and_Operations.md)** or **[Part 3: Concurrency, Edge Cases & Providers](Payment_Systems_Part3_Concurrency_Edge_Cases_and_Providers.md)**.
