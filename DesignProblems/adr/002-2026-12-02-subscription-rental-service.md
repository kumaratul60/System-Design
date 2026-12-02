# ADR-002: OTT Subscription Rental and Pass-Sharing Service

| Attribute | Details |
| :--- | :--- |
| **Status** | **PROPOSED** (Awaiting Engineering Review) |
| **Date** | 2026-12-02 |
| **Domain** | Subscription Entitlements, UPI Split Ledger, Expiry Scheduler, DRM Control |
| **Target Scale** | 50M MAU OTT Platform (15M Paid Subscribers, 200K Active Passes, 2,500 QPS Burst) |
| **Scope** | Frontend Clients, API Gateway, 6 Backend Services, PostgreSQL, Redis, Kafka |

---

## Chunk 1: Big Picture (Problem, Scope, and High-Level Flow)

### 1.1. Context
Subscribers on a first-party OTT platform (for example, Disney+ Hotstar or Netflix) want to share temporary access to a show, movie, or live match with a friend. They must share this access without sharing account credentials.

### 1.2. High-Level User Journey

```mermaid
flowchart LR
    Sub["1. Subscriber<br/>Pick Time or Content Pass<br/>(Gift or UPI Paid)"] --> Gen["2. Share and Entitlement<br/>Validate Plan, Rights, Limit=1<br/>Create Secure Link"]
    Gen --> Claim["3. Friend<br/>Open Link, Authenticate<br/>Pay via UPI or Claim Gift"]
    Claim --> Watch["4. Playback and Expiry<br/>Stream with DRM Lock<br/>Push Alert + Extend (+1h/+1d)"]
```

### 1.3. Functional Requirements (FR)
1. **Pass Types:** Support **Time-Based Passes** (`1h`, `6h`, `24h`, `48h` catalog access) and **Content-Based Passes** (one movie, show, match, or team).
2. **Sharing Limit:** Allow at most `1` active or pending pass per subscription at any time (`Limit = 1`).
3. **Payment Modes:** Support **Gift Mode** (subscriber pays upfront) and **UPI Paid Mode** (friend pays via UPI, platform keeps a `15%` to `20%` cut, subscriber receives the rest).
4. **Secure Invite Link:** Generate a signed, single-use token. Validate subscription health, content rights, geo-eligibility, optional friend binding, and `Limit = 1` before activation.
5. **Expiry Warnings and Extension:** Send push and in-player alerts before expiry (`T - 15m` for hourly, `T - 2h` for daily). When content is longer than the pass (for example, a `1h30m` show on a `1h` pass), prompt the user to buy an extension (`+1h` or `+24h`) before the pass ends so playback continues.
6. **Playback Control:** Limit playback to `1` concurrent stream and revoke DRM keys at expiry.

### 1.4. Out of Scope and Non-Functional Requirements (NFR)
- **Out of Scope:** Multi-hop re-sharing by a friend, cross-platform aggregation, and offline downloads on rented passes.
- **Latency:** Invite Claim `P99 < 150ms`; Playback Entitlement Check `P99 < 20ms`.
- **Consistency:** ACID transactions in PostgreSQL for claims (`Limit = 1`) and ledger writes; Redis Cluster (`99.99%` availability) for playback reads.
- **Idempotency:** Require `Idempotency-Key` on pass creation, claims, extensions, and UPI webhooks.

### 1.5. Scale and Capacity Estimates

```text
================================================================================
                TRAFFIC AND CAPACITY ESTIMATION (50M MAU OTT)
================================================================================

1. PASS VOLUME:
   - MAU: 50,000,000 | Paid Subscribers: 15,000,000
   - Daily Pass Creations (1% of subscribers): 150,000/day (~1.7 avg QPS)
   - Peak Match-Day Spike (500x burst): ~1,000 to 2,500 QPS

2. PLAYBACK HEARTBEAT AND ENTITLEMENT READS:
   - Peak Concurrent Active Passes: 200,000
   - Heartbeat Interval: every 60s -> ~3,333 avg QPS (Peak: ~10,000 QPS)

3. STORAGE (5 YEARS) AND REDIS CACHE:
   - Pass Records (~500 B/row): 75 MB/day -> ~137 GB (5 Years)
   - Double-Entry Ledger (3 rows/paid pass): ~450,000 rows/day -> ~250 GB (5 Years)
   - Redis Active Entitlements (200K * 512 B): ~100 MB | Expiry ZSET: ~13 MB
```

---

## Chunk 2: Share, Claim, and Pass Lifecycle

### 2.1. Share and Claim Sequence

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#dbeafe', 'actorBorder': '#2563eb', 'actorTextColor': '#0f172a', 'actorLineColor': '#64748b', 'signalColor': '#64748b', 'signalTextColor': '#3b82f6', 'sequenceNumberColor': '#ffffff'}}}%%
sequenceDiagram
    autonumber
    actor Sub as Subscriber
    participant App as OTT App (FE)
    participant Share as Share and Ent.
    participant Pay as Payment Ledger
    actor Friend as Friend

    Sub->>App: Select Pass (Match, 24h, Paid ₹49)
    App->>Share: POST /v1/passes (Idempotency-Key)
    Share-->>App: Validated (Limit=1) -> Invite Link
    Sub->>Friend: Send Invite Link

    Friend->>App: Open Link and Authenticate
    App->>Share: POST /v1/passes/{token}/claim
    Share->>Pay: Create UPI Order (₹49)
    Pay-->>App: Return UPI Intent URI
    Friend->>Pay: Pay via UPI (PSP Webhook)
    Pay->>Pay: Write Split (Platform ₹9, Sub ₹40)
    Pay->>Share: Activate Entitlement (TTL: 24h)
    Share-->>App: Playback Unlocked
```

### 2.2. Expiry Warning and Extend Sequence

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#dbeafe', 'actorBorder': '#2563eb', 'actorTextColor': '#0f172a', 'actorLineColor': '#64748b', 'signalColor': '#64748b', 'signalTextColor': '#3b82f6', 'sequenceNumberColor': '#ffffff'}}}%%
sequenceDiagram
    autonumber
    participant Sched as Expiry Scheduler
    participant App as OTT App (FE)
    participant Pay as Payment Ledger
    participant Ent as Entitlement
    actor Friend as Friend

    Sched->>Friend: Push Alert (Expires in 2h - Extend?)
    Friend->>App: Tap Extend (+24h)
    App->>Pay: POST /v1/passes/{id}/extend (UPI)
    Pay-->>App: UPI Payment Success
    Pay->>Ent: Add +24h to expires_at
    Ent->>Sched: Reschedule Warning and Expiry
    Ent-->>App: Continue Playback (No Interruption)
```

### 2.3. Pass Lifecycle State Machine

```mermaid
stateDiagram-v2
    [*] --> LINK_ACTIVE: Subscriber creates pass
    LINK_ACTIVE --> PENDING_PAYMENT: Friend initiates UPI payment
    PENDING_PAYMENT --> CLAIMED_ACTIVE: UPI webhook succeeds
    LINK_ACTIVE --> CLAIMED_ACTIVE: Friend claims Gift pass
    PENDING_PAYMENT --> LINK_ACTIVE: UPI fails or times out

    CLAIMED_ACTIVE --> EXPIRING_SOON: Scheduler fires T-15m / T-2h alert
    EXPIRING_SOON --> CLAIMED_ACTIVE: User extends pass
    CLAIMED_ACTIVE --> EXPIRED: Timer reaches expires_at
    EXPIRING_SOON --> EXPIRED: Timer reaches expires_at

    LINK_ACTIVE --> REVOKED: Subscriber cancels link or plan
    CLAIMED_ACTIVE --> REVOKED: Base plan cancelled or fraud
    LINK_ACTIVE --> EXPIRED: Unclaimed link reaches link_expires_at
    EXPIRED --> [*]
    REVOKED --> [*]
```

---

## Chunk 3: System Topology and Tech Stack

### 3.1. Tech Stack Summary

| Layer | Tech Stack |
| :--- | :--- |
| **Frontend (FE)** | React / Next.js (Web), Kotlin / Swift or React Native (Mobile), Shaka / ExoPlayer / AVPlayer (DRM), SSE + FCM / APNs |
| **Edge & Gateway** | Anycast CDN (HLS/DASH), Envoy / Kong (TLS, JWT, Rate Limiting) |
| **Backend (BE)** | Go / Node.js (Share, Notification), Go / Java (Entitlement, Payment Ledger, Expiry Scheduler), Go / Rust (Playback DRM) |
| **Data & Messaging** | PostgreSQL 16 (ACID), Redis Cluster (Hot Cache, Locks, ZSET), Apache Kafka (Events), Razorpay / Cashfree (UPI PSP) |
| **Observability** | OpenTelemetry (`X-Correlation-ID`), Prometheus, Grafana |

### 3.2. Lean System Topology

```mermaid
flowchart LR
    FE["FE Apps<br/>(Web / Mobile / Player)"] -->|"HTTPS / SSE"| GW["API Gateway<br/>(Envoy / Kong)"]
    FE -->|"Stream"| CDN["Anycast CDN"]

    GW --> Core["Share & Entitlement<br/>Services"]
    GW --> Pay["Payment & Split<br/>Ledger"]
    GW --> Play["Playback & DRM<br/>Gateway"]

    Core --> PG[("PostgreSQL 16<br/>(Passes & Ledger)")]
    Pay --> PG
    Pay <-->|"UPI + Webhook"| PSP["UPI PSP"]

    Play -->|"Read (<20ms)"| Redis[("Redis Cluster<br/>(Cache & ZSET)")]
    Core --> Redis

    Core & Pay --> Kafka[["Kafka Bus"]]
    Kafka --> Sched["Expiry Scheduler<br/>& Push (FCM/APNs)"]
    Sched -->|"Alerts"| FE
```

---

## Chunk 4: Deep Dive — UPI Split Ledger and Expiry Playback Loop

### 4.1. UPI Payment Split and Payout Flow

```mermaid
flowchart LR
    FriendPay["Friend Pays ₹100<br/>(UPI Intent)"] --> PSP["PSP Escrow<br/>DEBIT 10,000 paise"]
    PSP --> Split{"Split Ledger<br/>(ACID Tx)"}
    Split -->|"20% Cut"| Plat["Platform Revenue<br/>CREDIT 2,000 paise"]
    Split -->|"80% Payout"| SubW["Subscriber Wallet<br/>CREDIT 8,000 paise"]
    SubW -->|"T+1 / Instant"| SubUPI["Subscriber UPI VPA<br/>(Payout Worker)"]
    Split -->|"Kafka: pass.paid"| Act["Activate or Extend<br/>Entitlement (+TTL)"]
```

### 4.2. Expiry Warning, Extension, and DRM Playback Loop

```mermaid
flowchart LR
    Player["Player Heartbeat<br/>(Every 60s)"] --> Redis{"Redis Check<br/>pass:<id>"}
    Redis -->|"Valid"| DRM["Issue 5m Rotating<br/>DRM Key"]
    Redis -->|"T-15m / T-2h"| Push["Push + In-Player Alert<br/>(Pass Expiring: Buy +1h to Continue?)"]
    Push -->|"User Buys / Extends"| PayExt["UPI / Gift Order<br/>Add TTL + Continue Playback"]
    Redis -->|"T = 0 Expired"| Grace["2m Grace Overlay<br/>Stop Stream if Unpaid"]
```

### 4.3. DRM Control (Widevine, FairPlay, PlayReady)

CDN video segments are encrypted. The player must request a decryption key from the **Playback and DRM Gateway** before playback starts.

| Control | Mechanism |
| :--- | :--- |
| **Pass Validation** | The gateway checks `ent:pass:{passId}` in Redis (`< 20ms`) to verify pass status and content scope before it issues a key. |
| **Single-Stream Lock** | `lock:stream:{passId}` binds the license to `1` active `deviceId`. A second device either blocks or evicts the first session. |
| **Mid-Stream Expiry** | The gateway rotates keys every `5` minutes and checks `60s` heartbeats. At `T = 0` or `REVOKED`, key renewal stops and playback halts. |
| **Anti-Piracy** | Hardware DRM blocks screen recording and disables offline downloads on rented passes. |

---

## Chunk 5: Database Schema, ER Diagram, and API Contracts

### 5.1. Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    USERS ||--o{ SUBSCRIPTIONS : owns
    SUBSCRIPTIONS ||--o| SHARED_PASSES : "Limit = 1 active"
    USERS ||--o{ SHARED_PASSES : claims
    SHARED_PASSES ||--o{ UPI_ORDERS : "paid via"
    UPI_ORDERS ||--|{ LEDGER_ENTRIES : "splits into"
    SHARED_PASSES ||--o{ PASS_EXTENSIONS : "extended by"

    SUBSCRIPTIONS {
        uuid subscription_id PK
        uuid owner_user_id FK
        string plan_tier
        string status
        timestamptz valid_until
    }
    SHARED_PASSES {
        uuid pass_id PK
        uuid subscription_id FK
        uuid claimed_user_id FK
        string token_hash UK
        enum scope_type
        enum status
        timestamptz link_expires_at
        timestamptz expires_at
    }
    UPI_ORDERS {
        uuid order_id PK
        uuid pass_id FK
        bigint amount_paise
        string psp_txn_id UK
        string status
    }
    LEDGER_ENTRIES {
        uuid entry_id PK
        uuid transaction_id
        string account_id
        string direction
        bigint amount_paise
    }
```

### 5.2. PostgreSQL Schema (`shared_passes` and `ledger_entries`)

```sql
CREATE TYPE pass_scope AS ENUM ('TIME_BASED', 'CONTENT_BASED');
CREATE TYPE payment_mode AS ENUM ('GIFT', 'UPI_PAID');
CREATE TYPE pass_status AS ENUM (
    'LINK_ACTIVE', 'PENDING_PAYMENT', 'CLAIMED_ACTIVE',
    'EXPIRING_SOON', 'EXPIRED', 'REVOKED'
);

CREATE TABLE shared_passes (
    pass_id            UUID PRIMARY KEY,
    subscription_id    UUID NOT NULL,
    owner_user_id      UUID NOT NULL,
    intended_friend_id UUID,                      -- Optional: binds link to one friend
    claimed_user_id    UUID,
    token_hash         VARCHAR(64) NOT NULL UNIQUE,
    scope_type         pass_scope NOT NULL,
    content_ref_type   VARCHAR(32),               -- 'MOVIE' | 'SHOW' | 'MATCH' | 'TEAM'
    content_ref_id     VARCHAR(128),              -- NULL for TIME_BASED
    duration_seconds   INT NOT NULL,
    payment_mode       payment_mode NOT NULL,
    price_paise        BIGINT NOT NULL DEFAULT 0,
    status             pass_status NOT NULL DEFAULT 'LINK_ACTIVE',
    link_expires_at    TIMESTAMPTZ NOT NULL,      -- Releases Limit=1 slot if unclaimed
    expires_at         TIMESTAMPTZ,               -- Set when pass is claimed
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version            INT NOT NULL DEFAULT 1
);

-- Enforce Limit = 1 active or pending pass per subscription_id
CREATE UNIQUE INDEX idx_one_active_pass_per_sub
ON shared_passes (subscription_id)
WHERE status IN ('LINK_ACTIVE', 'PENDING_PAYMENT', 'CLAIMED_ACTIVE', 'EXPIRING_SOON');

CREATE INDEX idx_passes_expiry_sweeper
ON shared_passes (expires_at, link_expires_at)
WHERE status IN ('LINK_ACTIVE', 'CLAIMED_ACTIVE', 'EXPIRING_SOON');

-- Double-Entry Split Ledger
CREATE TABLE ledger_entries (
    entry_id        UUID PRIMARY KEY,
    transaction_id  UUID NOT NULL,
    account_id      VARCHAR(64) NOT NULL,        -- 'PSP_ESCROW', 'PLATFORM_REV', 'SUB_WALLET:<uid>'
    direction       VARCHAR(6) NOT NULL CHECK (direction IN ('DEBIT', 'CREDIT')),
    amount_paise    BIGINT NOT NULL CHECK (amount_paise > 0),
    idempotency_key VARCHAR(128) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (idempotency_key, account_id, direction)
);
```

### 5.3. API Contracts, Interfaces, and Data Structures

```typescript
// --- Domain Types ---
export type PassScope = 'TIME_BASED' | 'CONTENT_BASED';
export type PaymentMode = 'GIFT' | 'UPI_PAID';
export type ContentRefType = 'MOVIE' | 'SHOW' | 'MATCH' | 'TEAM';
export type PassStatus =
  | 'LINK_ACTIVE'
  | 'PENDING_PAYMENT'
  | 'CLAIMED_ACTIVE'
  | 'EXPIRING_SOON'
  | 'EXPIRED'
  | 'REVOKED';

export interface ContentRef {
  type: ContentRefType;
  id: string;
}

// --- 1. POST /v1/passes (Header: Idempotency-Key) ---
export interface CreatePassRequest {
  subscriptionId: string;
  intendedFriendId?: string;
  scopeType: PassScope;
  contentRef?: ContentRef;       // Required when scopeType === 'CONTENT_BASED'
  durationSeconds: number;       // 3600 (1h), 86400 (24h), 172800 (48h)
  paymentMode: PaymentMode;
  pricePaise: number;
}

export interface CreatePassResponse {
  passId: string;
  inviteUrl: string;
  status: 'LINK_ACTIVE';
  linkExpiresAt: string;         // ISO-8601
}

// --- 2. POST /v1/passes/{token}/claim (Header: Idempotency-Key) ---
export interface ClaimPassResponse {
  passId: string;
  status: 'CLAIMED_ACTIVE' | 'PENDING_PAYMENT';
  expiresAt?: string;            // Set immediately for GIFT mode
  upiIntentUrl?: string;         // Set for UPI_PAID mode
  orderId?: string;
  paymentTimeoutSeconds?: number;
}

// --- 3. POST /v1/passes/{passId}/extend (Header: Idempotency-Key) ---
export interface ExtendPassRequest {
  additionalSeconds: 3600 | 86400;
  paymentMode: PaymentMode;
}

// --- Redis Hot-Path Data Structures ---
// Key: ent:pass:{passId} (TTL = remaining durationSeconds)
export interface ActivePassEntitlement {
  passId: string;
  claimedUserId: string;
  scopeType: PassScope;
  contentRef?: ContentRef;
  geoCountry: string;
  expiresAtEpochMs: number;
  maxConcurrentStreams: 1;
}
// Key: lock:stream:{passId} -> activeDeviceId (TTL: 90s, refreshed by 60s heartbeat)
// Key: sched:expiry -> Redis ZSET (score = triggerEpochMs, member = "{passId}:WARN|EXPIRE")
```

### 5.4. Core REST Endpoints

1. `POST /v1/passes` (`Idempotency-Key`): Validates subscription, content rights, and `Limit = 1`. Returns `CreatePassResponse`.
2. `POST /v1/passes/{token}/claim` (`Idempotency-Key`): Authenticates friend, checks geo-rights and `intended_friend_id`. Returns `ClaimPassResponse`.
3. `POST /v1/passes/{passId}/extend` (`Idempotency-Key`): Adds `+1h` or `+24h` to `expires_at` after payment and reschedules expiry jobs.

---

## Chunk 6: Edge Cases

| Failure Scenario | Defense and Mitigation |
| :--- | :--- |
| **Concurrent link claims** | Acquire a Redis `SET NX` lock and run `SELECT ... FOR UPDATE` in PostgreSQL. Return `409 Conflict` to the second caller. |
| **Base plan cancelled mid-pass** | Consume `sub.cancelled` from Kafka, set pass status to `REVOKED`, delete the Redis key, and trigger a pro-rata UPI refund. |
| **Expiry during live match** | Rotate DRM keys every `5` minutes and check Redis on `60s` heartbeats. At `T = 0`, show a `2m` grace overlay to extend before stopping playback. |
| **Delayed or duplicate UPI webhook** | Deduplicate ledger writes with `Idempotency-Key` (`psp_txn_id`). Poll the PSP Status API after `10s` and release stale locks after `5m`. |
| **Match-day read spike** | Serve all playback entitlement checks from Redis Cluster (`< 20ms`). Use `singleflight` coalescing on cache misses. |
| **Geo-rights mismatch** | Validate `friend_geo_ip` against `content_rights` before creating the UPI order. |
| **Clock drift or missed timers** | Compare `expires_at` and `link_expires_at` against database `NOW()`. Run a PostgreSQL sweeper every `30s` as a backup to Redis `ZSET` timers. |
| **Unclaimed link blocks Limit=1** | Set a short `link_expires_at` (for example, `24h`). The `30s` sweeper marks unclaimed links `EXPIRED` and frees the slot. |
| **Content longer than pass (`1h30m` on `1h` pass)** | Show an in-player warning and push alert at `T - 15m` ("Pass expires in 15m. Buy +1h to finish?"). Extend `expires_at` on UPI success with zero playback drop. |

---

## Chunk 7: Phased Implementation Plan

### Phase 1: Core Entitlement and Gift MVP
1. Build the `Share and Invite Service` and the `Entitlement Service`.
2. Deploy the `shared_passes` schema with the `Limit = 1` partial unique index.
3. Build the Web and Mobile UI for Gift link creation and claiming.
4. Run a parallel claim test to verify zero double-claims.

### Phase 2: UPI Paid Split and Ledger
1. Integrate the UPI PSP Intent flow and signed webhook handler.
2. Build the `Payment and Split Ledger` service with double-entry rows.
3. Add automated payout and pro-rata refund jobs.
4. Verify that `SUM(DEBIT)` equals `SUM(CREDIT)` across all retry and refund tests.

### Phase 3: Expiry Push and One-Tap Extend
1. Build the `Expiry Scheduler` with Redis `ZSET` and the `30s` PostgreSQL sweeper.
2. Connect the `Notification Service` to FCM, APNs, and SSE.
3. Add the in-player Extend modal for `+1h` and `+24h` extensions.
4. Verify `T - 15m` push delivery and uninterrupted playback after extension.

### Phase 4: DRM Hardening and Scale Test
1. Add `60s` playback heartbeats and `5m` DRM key rotation in the `Playback Gateway`.
2. Run a `2,500 QPS` match-day burst simulation.
3. Verify that entitlement checks stay under `20ms` at `P99` and expired streams stop within `60s`.
