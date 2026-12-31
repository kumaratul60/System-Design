# Payment Modes, Cards, UPI, Gateways & Switching (Part 1)

> **Quick Summary:** How money moves across Cards, UPI, Payment Gateways, ATMs, and Vouchers, including the actors, protocols, and tech stacks.

> **Navigation**: **[Part 1: Cards, UPI, Gateways & Switching](Payment_Systems_Part1_Cards_UPI_Gateways_and_Switching.md)** | **[Part 2: Engineering, Security & Operations](Payment_Systems_Part2_Engineering_Security_and_Operations.md)**

---

## Table of Contents

- [Payment Modes, Cards, UPI, Gateways \& Switching (Part 1)](#payment-modes-cards-upi-gateways--switching-part-1)
  - [Table of Contents](#table-of-contents)
  - [1. Payment Modes Comparison Matrix](#1-payment-modes-comparison-matrix)
  - [2. Core Actors \& Tech Stack](#2-core-actors--tech-stack)
  - [3. How Card Payments Work (Magstripe, EMV Chip, NFC)](#3-how-card-payments-work-magstripe-emv-chip-nfc)
    - [How Each Card Interface Works](#how-each-card-interface-works)
    - [End-to-End Card Authorization Flow (300 ms to 800 ms)](#end-to-end-card-authorization-flow-300-ms-to-800-ms)
  - [4. How UPI Works (Real-Time A2A)](#4-how-upi-works-real-time-a2a)
    - [The 4-Party UPI Architecture](#the-4-party-upi-architecture)
    - [UPI Protocol and Security](#upi-protocol-and-security)
    - [End-to-End UPI Payment Flow (1 to 3 Seconds)](#end-to-end-upi-payment-flow-1-to-3-seconds)
  - [5. How a Payment Gateway Works](#5-how-a-payment-gateway-works)
    - [Core Gateway Functions](#core-gateway-functions)
  - [6. Payment Providers: Gateways, MoR, Orchestrators \& Switches](#6-payment-providers-gateways-mor-orchestrators--switches)
    - [Who Manages What Across the Stack](#who-manages-what-across-the-stack)
    - [Key Architectural Differences](#key-architectural-differences)
  - [7. Dual-Message vs Single-Message \& ATM Cash Withdrawals](#7-dual-message-vs-single-message--atm-cash-withdrawals)
    - [Dual-Message System (DMS) vs Single-Message System (SMS)](#dual-message-system-dms-vs-single-message-system-sms)
    - [ATM Cash Withdrawal Flow (Single-Message + Auto-Reversal)](#atm-cash-withdrawal-flow-single-message--auto-reversal)
  - [8. Closed-Loop vs Open-Loop Vouchers \& Gift Cards](#8-closed-loop-vs-open-loop-vouchers--gift-cards)
  - [9. Security, Cryptography \& Staff-Level Harness Grill](#9-security-cryptography--staff-level-harness-grill)
    - [Staff-Level "Harness Grill"](#staff-level-harness-grill)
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
| **UPI (India Real-Time A2A)**           | Push (QR/Intent) or Pull (Collect) | REST/XML over private MPLS, NPCI CL SDK  | Account post 1 - 3 s. Interbank DNS cycles. | 0% (P2M). PPI 1.1%     | Instant mobile checkout, P2P, QR        |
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
flowchart LR
    Buyer["Buyer / Cardholder"] -->|Tap, Insert, or Web Form| Merchant["Merchant POS or App"]
    Merchant -->|REST/JSON or Encrypted ISO| Gateway["Payment Gateway / Acquirer"]
    Gateway -->|ISO 8583 or XML Switch| Network["Scheme / Central Switch<br/>(Visa, Mastercard, NPCI)"]
    Network -->|Routed Auth Request| Issuer["Issuing Bank CBS<br/>(Customer Account)"]
    Issuer <-->|Verify PIN / Cryptogram| HSM["Hardware Security Module<br/>(FIPS 140-2 Level 3)"]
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
sequenceDiagram
    autonumber
    actor Customer as Customer
    participant POS as POS Terminal
    participant Chip as Card Chip or NFC
    participant Acq as Acquirer Gateway
    participant Switch as Card Scheme (Visa/MC)
    participant Issuer as Issuing Bank CBS
    participant HSM as Issuer HSM

    Customer->>POS: Tap (NFC) or Insert (EMV)
    POS->>Chip: SELECT AID + GET PROCESSING OPTIONS
    Chip-->>POS: Return AIP and AFL
    POS->>Chip: READ RECORD (Fetch PAN, Expiry, Certificates)
    Chip-->>POS: Return Card Data + Certificates
    POS->>Chip: GENERATE AC (Amount, Unpredictable Number)
    Chip-->>POS: Return Dynamic ARQC + ATC Counter

    opt PIN Required
        Customer->>POS: Enter 4-6 digit PIN
        POS->>POS: Encrypt PIN Block under DUKPT key
    end

    POS->>Acq: ISO 8583 0100 (PAN, Amount, ARQC, PIN Block)
    Acq->>Switch: Route 0100 by BIN (First 6-8 digits)
    Switch->>Issuer: Forward 0100 to Issuing Bank

    Issuer->>HSM: Verify ARQC and Decrypt PIN Block
    HSM-->>Issuer: Valid + Generate ARPC Response Cryptogram
    Issuer->>Issuer: Check Balance and Fraud Velocity

    alt Approved
        Issuer-->>Switch: ISO 8583 0110 (Code 00 Approved + ARPC)
        Switch-->>Acq: 0110 Approved
        Acq-->>POS: 0110 Approved + ARPC
        POS->>Chip: Validate ARPC and Generate TC Certificate
        POS-->>Customer: Approved - Print Receipt
    else Declined
        Issuer-->>Switch: ISO 8583 0110 (Code 51 Insufficient Funds)
        Switch-->>Acq: 0110 Declined
        Acq-->>POS: 0110 Declined
        POS-->>Customer: Declined
    end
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
  - **Pull (Collect Request):** The merchant enters the user VPA. NPCI sends a collect notification to the user UPI app for MPIN approval.

### End-to-End UPI Payment Flow (1 to 3 Seconds)

```mermaid
sequenceDiagram
    autonumber
    actor User as Payer
    participant App as Payer UPI App + NPCI CL
    participant NPCI as NPCI Central Switch
    participant Remitter as Payer Bank CBS
    participant Beneficiary as Merchant Bank CBS

    User->>App: Scan Merchant QR or Open UPI Intent
    App->>NPCI: ReqValAdd (Resolve merchant@icici VPA)
    NPCI->>Beneficiary: Verify VPA Status
    Beneficiary-->>NPCI: RespValAdd (Account + IFSC + Verified Name)
    NPCI-->>App: Display Verified Merchant Name

    User->>App: Enter MPIN inside NPCI CL Overlay
    App->>App: NPCI CL encrypts MPIN + Device Fingerprint
    App->>NPCI: ReqPay (Payer VPA, Payee VPA, Amount, Encrypted MPIN)

    NPCI->>Remitter: ReqPay (Debit Request + Encrypted MPIN)
    Remitter->>Remitter: Decrypt MPIN in HSM + Debit Payer Account
    Remitter-->>NPCI: RespPay (Debit Success)

    NPCI->>Beneficiary: ReqPay (Credit Request)
    Beneficiary->>Beneficiary: Credit Merchant Account Immediately
    Beneficiary-->>NPCI: RespPay (Credit Success)

    NPCI-->>App: RespPay (Transaction SUCCESS + UTR Number)
    App-->>User: Payment Successful!
```

> [!IMPORTANT]
> **Why UPI Can Have a `PENDING` State:** If the Beneficiary Bank times out after the Remitter Bank debits the user, NPCI marks the transaction `PENDING`. Automated `ReqChkTxn` status checks or T+1 NPCI settlement cycles resolve the state.

---

## 5. How a Payment Gateway Works

A **Payment Gateway** (Stripe, Razorpay, Adyen, PayU) sits between a merchant app and banking rails. Merchants integrate **one REST API** instead of separate Visa ISO 8583, NPCI UPI XML, and ACH integrations.

```mermaid
flowchart LR
    App["Merchant Web / Mobile App"] -->|1. Hosted Iframe / SDK| Vault["Tokenization Vault<br/>(PCI Level 1)"]
    App -->|2. Create Payment + Idempotency Key| API["Gateway API & Risk Engine"]
    Vault -->|Token pm_123| API
    API -->|3. Smart BIN / Success Router| Translator["Protocol Translator"]
    Translator -->|ISO 8583| CardRail["Card Acquirer / VisaNet"]
    Translator -->|NPCI XML| UPIRail["UPI Sponsor Bank"]
    Translator -->|ISO 20022 / NACHA| BankRail["ACH / NetBanking"]
    API -->|4. Atomic Write| Ledger["Double-Entry Ledger DB"]
    API -->|5. Signed HMAC Webhook| MerchantBE["Merchant Backend"]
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
    Merchant["Merchant / SaaS Business"] -->|Option A Direct API| Gateway["Payment Gateway / Processor<br/>(Stripe, Razorpay, Adyen)"]
    Merchant -->|Option B Multi-Gateway| Orch["Payment Orchestrator<br/>(Juspay, Primer)"]
    Merchant -->|Option C Tax & Legal Offload| MoR["Merchant of Record - MoR<br/>(Paddle, Cleverbridge, FastSpring)"]

    Orch -->|Smart Routing| Gateway
    MoR -->|Resells & Collects Tax| Gateway
    POS["Physical Terminal<br/>(Verifone, Ingenico)"] -->|P2PE Encrypted| Acq["Acquirer Bank"]
    Gateway --> Acq
    Acq -->|Card Rails| CardNet["Card Scheme<br/>(Visa, Mastercard)"]
    Gateway -->|UPI Rails| NPCI["NPCI Switch<br/>(UPI, RuPay, IMPS)"]
    CardNet --> Reg["Central Bank & Regulators<br/>(RBI, Fed, PCI-SSC)"]
    NPCI --> Reg
```

### Who Manages What Across the Stack

| Provider / Entity | Category                         | Legal Seller of Record                          | Who Manages Tax, Fraud, Routing & Uptime                                                                |
| :---------------- | :------------------------------- | :---------------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **Stripe**        | Global Gateway & Processor       | **Merchant**                                    | Stripe manages PCI vault, Radar fraud, 3DS2, and acquirer routing. Merchant files local VAT/GST.        |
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
> **Idempotency, Expiry & Duplicate Payments:** For how Stripe, Razorpay, Paddle, and Adyen handle idempotency keys, checkout expiry, and late authorizations, see [Part 2, Section 12](Payment_Systems_Part2_Engineering_Security_and_Operations.md#12-duplicate-payment-defense--third-party-providers-stripe-razorpay-paddle-adyen).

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
    Auth["Phase 1: Real-Time Auth (0100 / 0110)<br/>Issuer places HOLD on Available Balance"] -->|End of Day Batch Close| Clear["Phase 2: Batch Clearing (1240 / Base II / IPM)<br/>Acquirer submits final amounts + tips"]
    Clear --> Netting["Card Scheme Multilateral Netting"]
    Netting --> RTGS["Central Bank RTGS / Fedwire<br/>Net Funds Move: Issuer to Acquirer"]
    RTGS --> Payout["Acquirer Credits Merchant minus MDR"]
```

### ATM Cash Withdrawal Flow (Single-Message + Auto-Reversal)

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Customer
    participant ATM as ATM Terminal
    participant Switch as Interbank Switch (Cirrus/Plus/NFS)
    participant Issuer as Issuing Bank CBS
    participant Dispenser as Cash Dispenser Unit

    Customer->>ATM: Insert Card + Enter PIN + Select USD 100
    ATM->>ATM: Read Chip + Encrypt PIN Block (ISO Format 0)
    ATM->>Switch: ISO 8583 0200 (Single-Message Debit USD 100)
    Switch->>Issuer: Route to Customer Bank
    Issuer->>Issuer: Verify PIN + Balance + Daily ATM Limit
    Issuer-->>Switch: ISO 8583 0210 (Approved 00)
    Switch-->>ATM: Dispense Command

    alt Dispense Succeeded
        ATM->>Dispenser: Pick notes and check thickness sensors
        Dispenser-->>Customer: Dispense USD 100 Cash
        ATM->>Switch: ISO 8583 0220 (Completion Advice)
        Switch->>Issuer: Confirm Final Debit
        ATM-->>Customer: Return Card + Receipt
    else Bill Jam or Cash Not Taken
        Dispenser-->>ATM: Sensor Error - Divert notes to Reject Bin
        ATM->>Switch: ISO 8583 0420 (Reversal Request)
        Switch->>Issuer: Credit Back USD 100 Immediately
        Issuer-->>Switch: 0430 Reversal Acknowledged
        ATM-->>Customer: Dispense Failed - No Charge
    end
```

---

## 8. Closed-Loop vs Open-Loop Vouchers & Gift Cards

Gift cards use different architectures depending on whether they run on private brand servers or public card networks.

```mermaid
flowchart TD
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

## 9. Security, Cryptography & Staff-Level Harness Grill

```mermaid
flowchart LR
    subgraph Terminal["1. Point of Interaction"]
        T1["PCI-PTS Certified Hardware"]
        T2["P2PE (Point-to-Point Encryption)"]
        T3["DUKPT (Unique Key Per Tx)"]
    end

    subgraph Transit["2. In-Transit Network"]
        N1["TLS 1.3 / Private MPLS"]
        N2["ISO 8583 Field 52 (PIN Block)"]
    end

    subgraph IssuerZone["3. Issuing Core & HSM"]
        I1["FIPS 140-2 Level 3 HSM"]
        I2["AES-DUKPT / 3DES Key Derivation"]
        I3["ML Fraud Scoring"]
    end

    T3 --> N1
    N2 --> I1
```

### Staff-Level "Harness Grill"

#### Q1: Why do cards settle in 1 to 2 days, while UPI posts in 1 to 3 seconds?

**Answer:** Cards use a **Dual-Message System (DMS)** built for credit and tips. Auth (`0100`) places a hold, and batch clearing (`1240`) settles via RTGS at T+1 or T+2. UPI posts customer debits and credits synchronously in 1 to 3 seconds, then settles net interbank balances in daily NPCI Deferred Net Settlement (DNS) cycles.

#### Q2: If an attacker steals the encrypted PIN block from transaction $N$, why can they not decrypt transaction $N+1$?

**Answer:** Terminals use **DUKPT (Derived Unique Key Per Transaction)** and migrate from 3DES to AES-DUKPT. The terminal derives a one-time session key from a Base Derivation Key (`BDK`) and a Key Serial Number (`KSN`), then erases it. Compromising one key reveals nothing about past or future transactions.

#### Q3: How does an Issuer detect a chip card copied onto a magnetic stripe?

**Answer:** The chip computes `iCVV` with Service Code `999`, while Track 2 carries the card's real service code (such as `201`). When a fraudster copies chip data onto a magstripe, the HSM computes the expected `CVV1` against `201` instead of `999`. The mismatch fails validation, and the issuer declines with code `05`.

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
