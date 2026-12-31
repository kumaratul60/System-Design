# Payment Concurrency, Edge Cases & Providers (Part 3)

> **Quick Summary:** How production payment systems prevent double-booking and double-charging across hot seats, multiple tabs, dropped networks, late timer clicks, and third-party providers (Stripe, Razorpay, Paddle, Adyen).

> **Navigation**: **[Part 1: Cards, UPI, Gateways & Switching](Payment_Systems_Part1_Cards_UPI_Gateways_and_Switching.md)** | **[Part 2: Engineering, Security & Operations](Payment_Systems_Part2_Engineering_Security_and_Operations.md)** | **[Part 3: Concurrency, Edge Cases & Providers](Payment_Systems_Part3_Concurrency_Edge_Cases_and_Providers.md)**

---

## Table of Contents

- [1. Slot Locking \& Concurrency: Optimistic, Pessimistic \& Multi-Window](#1-slot-locking--concurrency-optimistic-pessimistic--multi-window)
  - [Why Air Flight Booking Is Different](#why-air-flight-booking-is-different)
  - [Optimistic vs. Pessimistic vs. Distributed Lease Matrix](#optimistic-vs-pessimistic-vs-distributed-lease-matrix)
  - [Two-Layer Slot-Locking Architecture](#two-layer-slot-locking-architecture)
  - [Same User, Same Seat (`A1`): Multi-Tab, Multi-Window \& Multi-Device](#same-user-same-seat-a1-multi-tab-multi-window--multi-device)
  - [Production Fencing Pattern (Redis Hold + SQL Guard)](#production-fencing-pattern-redis-hold--sql-guard)
- [2. End-to-End Flow: Disconnects, Closed Tabs \& The 4:58 Timer Edge Case](#2-end-to-end-flow-disconnects-closed-tabs--the-458-timer-edge-case)
  - [Complete Slot and Payment State Machine](#complete-slot-and-payment-state-machine)
  - [What Happens When the Tab Closes or Internet Drops](#what-happens-when-the-tab-closes-or-internet-drops)
  - [The 4:58 / 5:00 Timer Edge Case (Late Click vs. Hard Cutoff)](#the-458--500-timer-edge-case-late-click-vs-hard-cutoff)
  - [Late-Authorization Resolution Outcomes](#late-authorization-resolution-outcomes)
- [3. Duplicate-Payment Defense \& Third-Party Providers (Stripe, Razorpay, Paddle, Adyen)](#3-duplicate-payment-defense--third-party-providers-stripe-razorpay-paddle-adyen)
  - [Seven-Layer Duplicate-Payment Defense](#seven-layer-duplicate-payment-defense)
  - [Provider Comparison Matrix](#provider-comparison-matrix)
  - [Provider-Specific Flows and Caveats](#provider-specific-flows-and-caveats)
- [4. Retries, Abnormal Scenarios, Pitfalls \& Cheat Matrix](#4-retries-abnormal-scenarios-pitfalls--cheat-matrix)
  - [Retry Rules: What to Retry and When to Stop](#retry-rules-what-to-retry-and-when-to-stop)
  - [Abnormal Scenarios and Recovery Checkpoints](#abnormal-scenarios-and-recovery-checkpoints)
  - [Critical Pitfalls \& Anti-Patterns](#critical-pitfalls--anti-patterns)
  - [Edge-Case Q\&A](#edge-case-qa)
    - [Q1: The same user opens Seat `A1` in two tabs and clicks "Pay" in both. What happens?](#q1-the-same-user-opens-seat-a1-in-two-tabs-and-clicks-pay-in-both-what-happens)
    - [Q2: The hold timer shows 5:00 minutes. The user clicks "Continue" at 4:58, and the bank takes 8 seconds. Do you sell the seat?](#q2-the-hold-timer-shows-500-minutes-the-user-clicks-continue-at-458-and-the-bank-takes-8-seconds-do-you-sell-the-seat)
    - [Q3: Why must the server not cancel a payment when a user closes the tab?](#q3-why-must-the-server-not-cancel-a-payment-when-a-user-closes-the-tab)
    - [Q4: A `POST /transactions` call to Paddle times out. Why must you not blindly retry it?](#q4-a-post-transactions-call-to-paddle-times-out-why-must-you-not-blindly-retry-it)
  - [Summary Cheat Matrix](#summary-cheat-matrix)

---

## 1. Slot Locking & Concurrency: Optimistic, Pessimistic & Multi-Window

**Running Example (Sections 1 and 2):** User `U1` tries to buy **Movie Seat `A1`** (USD 15) with a **5:00 hold (`H1`)**, **Order `O1`**, and `Idempotency-Key: K1`. User `U2` is a competing buyer.

Every flow below uses this same Seat `A1` story. The table below shows only what changes for flights or flash sales.

| Domain                             | Inventory Unit                    | Hold Mechanism & Window                                          | What Changes vs. Movie Seat `A1`                               |
| :--------------------------------- | :-------------------------------- | :--------------------------------------------------------------- | :------------------------------------------------------------- |
| **Movie Seat (`A1`, Primary)**     | Single unique row (`show_seat`)   | Redis lease (5 to 10 min) + SQL `FOR UPDATE`                     | Fixed seat price; no external inventory system                 |
| **Flight Seat (Airline PNR)**      | Seat + fare class in external GDS | Amadeus/Sabre PNR hold (10 to 20 min)                            | Fare can change before ticket issuance; external sync required |
| **Flash-Sale SKU (`stock = 100`)** | Counter column (`quantity`)       | Atomic `UPDATE ... SET stock = stock - $qty WHERE id = $skuId AND stock >= $qty` | No seat map; quantity decrement replaces single-row lock |

Related blueprints: [Movie Booking System](../Prep/07-Problem-Bank/E-commerce%20&%20Booking%20Systems/02-Design-Movie-Booking-System.md) and [Payment Gateway Blueprint](../Prep/07-Problem-Bank/Financial%20&%20Payment%20Systems/02-Design-Payment-Gateway.md).

### Why Air Flight Booking Is Different

Air flight booking is harder than movie seats or flash sales because you do not own the inventory database, and booking is separate from ticketing.

```mermaid
flowchart TD
    accTitle: Air flight booking and ticketing flow
    accDescr: Linear 6-step flight flow separating fare re-price, external GDS PNR hold, card authorization, e-ticket issuance, and BSP settlement or void.
    F1["1. Search returns cached fare (may be stale)"]
    F2["2. Re-price API verifies live fare bucket (RBD) before payment"]
    F3["3. Create external PNR hold in GDS (Amadeus, Sabre) or NDC API"]
    F4["4. Authorize card payment (hold funds, do NOT capture blindly)"]
    F5["5. Call GDS/NDC ticketing API -> issue 13-digit e-ticket number"]
    F6["6. Capture card payment (PSP) and settle ticket via IATA BSP or ARC"]

    F1 --> F2 --> F3 --> F4 --> F5 --> F6
    F2 -. "Fare jumped" .-> FR["Ask user to accept new price"]
    F5 -. "Ticketing timed out" .-> FT["TICKETING_PENDING: retry safely or void auth"]
```

| Dimension               | Movie Seat (`A1`)              | Air Flight Booking (Airline / OTA)                            |
| :---------------------- | :----------------------------- | :------------------------------------------------------------ |
| **Inventory owner**     | Your own Redis + PostgreSQL       | External airline or GDS (Amadeus, Sabre, Travelport) or NDC XML API                            |
| **Lock unit**           | Exact seat (`A1`)                 | Fare bucket (RBD) count — seat `12A` is assigned separately                                    |
| **Overbooking**         | Never (200 seats = 200 max)       | Intentional overbooking (resolved at check-in)                                                 |
| **Booking vs. Ticket**  | One step: pay -> `CONFIRMED` + QR | Two steps: **PNR hold** -> pay -> **13-digit e-ticket**                                        |
| **Price stability**     | Fixed during 5:00 hold            | Can jump mid-checkout (requires re-price + user consent)                                       |
| **Multi-leg failure**   | Single screen commit              | Interline/codeshare legs need Saga rollback if one leg fails                                   |
| **Void & refund rules** | Simple gateway void or refund     | IATA BSP (same calendar day) / US ARC (next business day for straight sales) vs. fare penalties |

**Three flight-only failure cases:**

1. **Paid, PNR created, e-ticket failed:** Keep status `TICKETING_PENDING`. Retry ticketing safely without re-charging, or void the card auth before the PNR time limit expires.
2. **Stale cache / phantom availability:** Live GDS returns `NO_AVAILABILITY` or a higher fare after search. Always re-price before calling the PSP.
3. **Duplicate PNR auto-cancel:** Airlines auto-cancel duplicate PNRs for the same passenger on overlapping flights. Check for active PNRs before creating a new one.

### Optimistic vs. Pessimistic vs. Distributed Lease Matrix

| Locking Strategy              | Mechanism                                                             | Best For                                                    | Pros                                                            | Cons & Risks                                          |
| :---------------------------- | :-------------------------------------------------------------------- | :---------------------------------------------------------- | :-------------------------------------------------------------- | :---------------------------------------------------- |
| **Optimistic Locking**        | `UPDATE ... SET version = version + 1 WHERE id = $1 AND version = $2` | Low-contention edits, cart price updates, profile writes    | No lock wait; high read throughput                              | High retry rate on hot seats (concert drops)          |
| **Pessimistic Locking**       | `SELECT ... FROM seats WHERE id = $1 FOR UPDATE` inside SQL TX        | Final booking commit, wallet debit, flight PNR issuance     | Prevents concurrent row writes inside the DB                    | Holds DB connections; fails under 50K QPS hold storms |
| **Distributed Lease (Redis)** | Atomic `SET seat_key hold_token NX EX 300` (Lua for owner-checked extend/delete) | Temporary 5 to 10 min holds for movies, flights, and events | Sub-2 ms latency; auto-expires via TTL | Volatile memory; needs DB fencing at commit time |
| **Hybrid (Recommended)**      | Redis hold lease + SQL `FOR UPDATE` + `lock_version` at confirm       | Production ticketing and airline checkout                   | Protects DB from read storms and guarantees zero double-booking | Extra code to reconcile hold and DB state             |

> [!NOTE]
> **Why Separate Hold and Booking:** A temporary Redis hold (`H1`) protects the database during browsing. The permanent PostgreSQL booking (`O1`) commits only after payment succeeds.

### Two-Layer Slot-Locking Architecture

```mermaid
flowchart TD
    accTitle: Two-layer slot-locking architecture
    accDescr: Linear 8-step flow from Redis Lua hold lease through payment submission, PSP charge, and PostgreSQL FOR UPDATE commit.
    L1["1. U1 requests hold on Seat A1"]
    L2["2. Booking API runs atomic Redis SET slot:A1 H1 NX EX 300"]
    L3["3. API returns hold H1 + server expires_at and broadcasts SEAT_HELD"]
    L4["4. U1 pays USD 15 with hold H1 + Idempotency-Key K1"]
    L5["5. Checkout API verifies H1 and marks Seat A1 IN_PAYMENT"]
    L6["6. Checkout API charges Payment Gateway (PSP) USD 15"]
    L7["7. PostgreSQL SELECT FOR UPDATE + lock_version commits CONFIRMED (O1)"]
    L8["8. Backend deletes Redis hold H1 and confirms Seat A1"]

    L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7 --> L8
    L2 -. "U2 already holds A1" .-> LR["Return HTTP 409 Seat Taken"]
```

### Same User, Same Seat (`A1`): Multi-Tab, Multi-Window & Multi-Device

User `U1` can open Seat `A1` in Tab A, Tab B, a second browser window, or a phone. Each context has different coordination limits.

| Scope                          | Same Origin?      | Frontend Mechanism                                     | Backend Guarantee                                                         | Result for User                                                               |
| :----------------------------- | :---------------- | :----------------------------------------------------- | :------------------------------------------------------------------------ | :---------------------------------------------------------------------------- |
| **Two Tabs (Same Browser)**    | Yes               | `BroadcastChannel` + `navigator.locks` (Web Locks API) | Shared `hold_token` bound to `(user_id, slot_id)`                         | Tab B syncs live, shows "Active in another tab", or resumes the same checkout |
| **Two Windows (Same Profile)** | Yes               | `BroadcastChannel` + `localStorage` `storage` event    | Same `hold_token` and `order_id`                                          | Window B disables duplicate "Pay" or offers "Take over checkout"              |
| **Incognito Window**           | Isolated          | None (storage and channels are isolated)               | Backend enforces `UNIQUE(slot_id)` + checks `held_by_user_id`             | Backend recognizes owner or returns HTTP 409                                  |
| **Phone + Laptop (Same User)** | Different devices | None (no shared browser API)                           | Backend returns existing `hold_token` OR issues a new fenced `attempt_id` | Only one `order_id` and `Idempotency-Key` can win                             |
| **Two Different Users**        | No                | None                                                   | Atomic Redis `SET NX` + SQL `FOR UPDATE`                                  | First writer wins; second gets HTTP 409 immediately                           |

> [!IMPORTANT]
> **Frontend Locks Are UX Only.** `BroadcastChannel`, `localStorage`, and `navigator.locks` never prevent double-booking across incognito windows, phones, or modified clients. The backend MUST enforce ownership and idempotency.

```mermaid
flowchart TD
    accTitle: Multi-tab and multi-device same-user flow
    accDescr: Linear 8-step flow showing BroadcastChannel UX sync and backend partial unique index preventing duplicate checkout across tabs and devices.
    M1["1. Tab A calls POST /holds (slot A1, user U1)"]
    M2["2. Redis saves hold H1 (TTL 300s) and returns orderId O1"]
    M3["3. Tab A broadcasts LOCK_ACTIVE on BroadcastChannel (same profile)"]
    M4["4. Tab B or Phone still calls POST /holds for slot A1"]
    M5["5. Backend inspects owner: resume hold H1 or return HTTP 409"]
    M6["6. Both tabs submit POST /checkout for order O1"]
    M7["7. DB partial UNIQUE index accepts first writer only"]
    M8["8. Winner proceeds to PSP; second tab opens live order status"]

    M1 --> M2 --> M3 --> M4 --> M5 --> M6 --> M7 --> M8
```

### Production Fencing Pattern (Redis Hold + SQL Guard)

Use a monotonically increasing `lock_version` (fencing token) to block stale workers or expired tabs from committing a booking after another user claims the seat.

```sql
-- Two separate partial unique indexes:
-- 1. One active booking per seat in multi-row bookings (blocks two orders from booking Seat A1).
CREATE UNIQUE INDEX uq_active_slot_booking
  ON bookings (slot_id)
  WHERE status IN ('IN_PAYMENT', 'CONFIRMED');

-- 2. One active payment attempt per order (blocks double-charging Order O1, including PENDING_RECON).
CREATE UNIQUE INDEX uq_active_order_payment
  ON payment_attempts (order_id)
  WHERE status IN ('IN_PAYMENT', 'PENDING_RECON', 'CONFIRMED');
```

```typescript
// Mirror holds and lock_version bumps in Postgres so silent Redis TTL expiry cannot steal a seat.
// Note: inventory_slots.status stays 'IN_PAYMENT' while payment_attempts.status is 'PENDING_RECON'.
async function confirmSlotBooking(
  tx: DbTx,
  input: { slotId: string; userId: string; holdToken: string; lockVersion: number; orderId: string; paymentId: string },
) {
  const seat = await tx.query(
    `SELECT status, held_by_user_id, hold_token, lock_version, (grace_expires_at >= NOW()) AS grace_valid, booked_order_id, payment_id
     FROM inventory_slots
     WHERE id = $1
     FOR UPDATE`,
    [input.slotId],
  );
  const row = seat.rows[0];
  if (!row) throw new Error('SLOT_NOT_FOUND');

  // Same order and same payment (retry or webhook replay): return success.
  if (row.status === 'CONFIRMED' && row.booked_order_id === input.orderId && row.payment_id === input.paymentId) {
    return { status: 'ALREADY_CONFIRMED' as const };
  }

  // Same order confirmed by a DIFFERENT payment ID: flag duplicate charge for refund!
  if (row.status === 'CONFIRMED' && row.booked_order_id === input.orderId) {
    return { status: 'DUPLICATE_PAYMENT_REFUND_REQUIRED' as const };
  }

  // Enforce ownership, exact state, fencing token, and DB-clock grace deadline.
  const isOwnerValid =
    row.status === 'IN_PAYMENT' &&
    row.held_by_user_id === input.userId &&
    row.hold_token === input.holdToken &&
    row.lock_version === input.lockVersion &&
    Boolean(row.grace_valid);

  if (!isOwnerValid) {
    return { status: 'SLOT_LOST_REFUND_REQUIRED' as const };
  }

  await tx.query(
    `UPDATE inventory_slots
     SET status = 'CONFIRMED',
         booked_order_id = $1,
         payment_id = $2,
         hold_token = NULL,
         hold_expires_at = NULL,
         grace_expires_at = NULL,
         lock_version = lock_version + 1
     WHERE id = $3`,
    [input.orderId, input.paymentId, input.slotId],
  );
  // Transition matching bookings and payment_attempts rows to CONFIRMED inside this same SQL transaction.
  return { status: 'CONFIRMED' as const };
}
```

> [!TIP]
> **Same-Browser Guard:** Pair the server fencing token with `navigator.locks.request('checkout-' + orderId, { ifAvailable: true }, ...)` inside Tab A. If Tab B opens on the same browser profile, it detects the lock immediately without hitting the API.

---

## 2. End-to-End Flow: Disconnects, Closed Tabs & The 4:58 Timer Edge Case

Payments fail cleanly only when the **hold**, the **order**, and the **payment attempt** run as separate state machines with server-owned timestamps.

### Complete Slot and Payment State Machine

```mermaid
flowchart TD
    accTitle: Slot and payment state machine
    accDescr: Linear overview marking owning entities (inventory_slots, payment_attempts, orders) from AVAILABLE through CONFIRMED with rollback and late-refund exits.
    ST1["1. Slot: AVAILABLE"]
    ST2["2. Slot: HELD (Redis lease, TTL 300s)"]
    ST3["3. Slot + Attempt: IN_PAYMENT (add 120s card / 180s UPI grace)"]
    ST4["4. Attempt: PENDING_RECON (slot stays IN_PAYMENT until grace ends)"]
    ST5["5. Slot + Attempt + Order: CONFIRMED / PAID (payment succeeded + hold valid)"]
    ST6["6. Attempt: VOIDED (uncaptured) or REFUNDED (captured) if slot lost"]

    ST1 --> ST2 --> ST3 --> ST4 --> ST5
    ST2 -. "Cancel / TTL expired" .-> ST1
    ST3 -. "Hard decline" .-> ST1
    ST3 -. "Sync success" .-> ST5
    ST4 -. "Attempt: FAILED / expired" .-> ST1
    ST4 -. "Late auth + slot re-sold" .-> ST6
```

### What Happens When the Tab Closes or Internet Drops

The outcome depends on **where** the drop occurs relative to the backend commit point. The frontend MUST NOT assume success or failure from a dropped connection.

```mermaid
flowchart TD
    accTitle: Tab close and network drop recovery flow
    accDescr: Linear 8-step flow showing how backend processing, async webhooks, and polling recover a payment after the browser closes or drops offline.
    D1["1. U1 clicks Continue to Pay for Seat A1 (hold H1, key K1)"]
    D2["2. Backend marks Seat A1 IN_PAYMENT and adds 120s grace TTL"]
    D3["3. Backend charges PSP USD 15 -> Bank starts auth / UPI / 3DS2"]
    D4["4. U1 closes the browser tab or Wi-Fi drops (HTTP socket dies)"]
    D5["5. Bank still finishes auth and sends result to PSP"]
    D6["6. PSP sends async webhook (payment.succeeded for order O1)"]
    D7["7. Backend verifies HMAC, deduplicates event_id, books Seat A1"]
    D8["8. U1 receives Seat A1 ticket by email, SMS, or push notification"]

    D1 --> D2 --> D3 --> D4 --> D5 --> D6 --> D7 --> D8
    D1 -. "Drop before server" .-> X1["No charge; H1 expires at 05:00"]
    D6 -. "Webhook delayed" .-> X2["Worker polls GET /status (30s, 2m, 10m)"]
```

| Drop Point                                            | Money Debited? | Slot State                           | What Happens Next                                          | User Experience on Return                                    |
| :---------------------------------------------------- | :------------- | :----------------------------------- | :--------------------------------------------------------- | :----------------------------------------------------------- |
| **Before `POST /checkout/start` hits BE**             | No             | `HELD` until 05:00, then `AVAILABLE` | Hold expires cleanly via TTL                               | Shows "Session expired — select seats again"                 |
| **During `POST /checkout/start` (after BE receives)** | Maybe          | `IN_PAYMENT` (grace TTL)             | BE keeps running; client retry uses same `Idempotency-Key` | Polls `GET /orders/{id}/status` and shows live result        |
| **During 3DS2 / UPI app switch**                      | Pending        | `IN_PAYMENT` (grace TTL)             | Bank sends result to PSP; PSP fires webhook                | Deep link or "My Bookings" shows `PENDING`, then `CONFIRMED` |
| **After bank debit, before HTTP response**            | Yes            | `IN_PAYMENT` -> `CONFIRMED`          | Webhook or recon worker fulfills booking server-side       | Ticket appears in "My Bookings" plus email/SMS               |
| **After hold grace expires, bank approves late**      | Yes            | Re-sold to `U2`                      | Server detects `SLOT_LOST_REFUND_REQUIRED`                 | Auto-void or auto-refund triggers; `U1` notified             |

> [!WARNING]
> **Do not cancel a payment on `beforeunload`, `pagehide`, or `visibilitychange`.** On mobile, switching to Google Pay, PhonePe, or an OTP app triggers those events. Canceling the order there releases a slot while the user approves the debit.

### The 4:58 / 5:00 Timer Edge Case (Late Click vs. Hard Cutoff)

Suppose the checkout screen shows a **5:00 countdown** for Seat `A1`. User `U1` clicks **Continue** at **04:58**, leaving 2 seconds on the clock. Bank authorization takes 5 to 15 seconds.

```mermaid
flowchart TD
    accTitle: 4 minute 58 second timer edge case flow
    accDescr: Linear vertical timeline showing Seat A1 hold creation, warning, server admission gate at 04:58, one-time grace extension to 07:00, and late-approval fallback.
    T1["00:00 Hold H1 created for Seat A1 (server sets expires_at = T0 + 300s)"]
    T2["04:50 UI shows warning (U1 clock may lag 1-2s)"]
    T3["04:58 U1 clicks Continue -> server checks NOW() < expires_at"]
    T4["04:58.4 Passes gate -> mark A1 IN_PAYMENT (+120s card / +180s UPI, max 08:00)"]
    T5["04:59 to 05:08 Bank auth or OTP runs for USD 15"]
    T6["Approved before 07:00 -> Seat A1 CONFIRMED for U1"]

    T1 --> T2 --> T3 --> T4 --> T5 --> T6
    T3 -. "Arrives at 05:00.2" .-> TR["HTTP 409 HOLD_EXPIRED (do NOT call PSP)"]
    T5 -. "Approved after 07:00" .-> TL["If A1 free -> book U1. If sold to U2 -> auto-void or auto-refund U1"]
```

Follow four strict rules for timer cutoffs:

1. **Trust only the server clock.** Client clocks drift or can be edited (`04:58` locally may hit the server at `05:00.2`). Send `expiresAt` and `serverNow` and compute the UI countdown from their offset.
2. **Use a hard admission gate at the backend.** If `serverNow >= holdExpiresAt`, reject the request with `409 HOLD_EXPIRED` before calling the PSP.
3. **Extend once on valid payment start.** If `serverNow < holdExpiresAt` (such as 04:58.4), change `HELD` to `IN_PAYMENT` atomically. Anchor the grace window to `GREATEST(hold_expires_at, NOW()) + grace` (120 s card / 180 s UPI) so an early click never shrinks the 5:00 hold.
4. **Never extend infinitely.** Enforce a hard cap (`max_hold_time = 8 min`) so bots or stalled tabs cannot lock seats forever.

### Late-Authorization Resolution Outcomes

If the bank approves a charge **after** the `IN_PAYMENT` grace window expires, execute this exact decision table:

**Standard timer constants:** `base_hold = 300s`, `card_grace = 120s` (total 420s), `upi_grace = 180s` (total 480s), `max_hold_time = 480s`.

| Slot State When Late Auth Arrives         | Action                                     | Financial Operation                                                         |
| :---------------------------------------- | :----------------------------------------- | :-------------------------------------------------------------------------- |
| **Still `AVAILABLE` (nobody bought it)**  | Re-acquire atomically and mark `CONFIRMED` | Capture (or keep) the funds and issue the ticket                            |
| **`HELD` by another user (`U2`, unpaid)** | Do **not** steal `U2`'s active hold        | Auto-void or auto-refund `U1` immediately                                   |
| **`CONFIRMED` by another user (`U2`)**    | Mark order `FAILED_SLOT_UNAVAILABLE`       | Issue **Void** (if uncaptured) or **Auto-Refund** (if captured) immediately |
| **Showtime/flight already departed**      | Mark order `EXPIRED_LATE_PAYMENT`          | Issue **Auto-Refund** immediately and send alert                            |

---

## 3. Duplicate-Payment Defense & Third-Party Providers (Stripe, Razorpay, Paddle, Adyen)

### Seven-Layer Duplicate-Payment Defense

No single check prevents duplicate charges across browsers, retries, networks, and PSPs. Combine seven independent layers:

```mermaid
flowchart TD
    accTitle: Seven-layer duplicate-payment defense
    accDescr: Linear vertical stack of seven independent idempotency and reconciliation guards from UI click disable to end-of-day 3-way reconciliation.
    L1["1. UI Guard: Disable button + navigator.locks"] --> L2["2. Client Key: UUID Idempotency-Key per checkout attempt"]
    L2 --> L3["3. Backend Lock: Atomic INSERT IN_PROGRESS + SHA-256 payload hash"]
    L3 --> L4["4. Two DB Constraints: UNIQUE(slot_id) + UNIQUE(order_id) active"]
    L4 --> L5["5. PSP Key: Forward Idempotency-Key to gateway API"]
    L5 --> L6["6. Webhook Dedup: UNIQUE(provider, provider_event_key) + HMAC check"]
    L6 --> L7["7. EOD Recon: 3-way match (Internal DB, PSP Settlement, Bank)"]
```

> [!IMPORTANT]
> **Always Hash the Request Body.** Store `sha256(canonical_payload)` alongside the `idempotency_key` (see [Part 2, Production Code Patterns](Payment_Systems_Part2_Engineering_Security_and_Operations.md#production-code-patterns)). If a client reuses the same key with a different amount or `order_id`, reject it with HTTP `422` or `409`.

### Provider Comparison Matrix

| Capability                    | Stripe (v1 / v2)                                                                          | Razorpay                                                                                                                               | Paddle Billing                                                                               | Adyen                                                                          |
| :---------------------------- | :---------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------- |
| **Idempotency Mechanism**     | Header `Idempotency-Key` on `POST`                                                        | Payouts/Refunds/Transfers: `X-Payout-Idempotency`, `X-Refund-Idempotency`, `X-Transfer-Idempotency` (none on standard Orders/Payments) | **No** client-supplied `Idempotency-Key` header on arbitrary `POST` calls                    | Header `idempotency-key` on `POST` (max 64 chars, UUID, **per region**)        |
| **Key Retention (TTL)**       | API v1: at least **24 hours**. API v2: **30 days**                                        | Varies by endpoint (not a single global TTL; anchor checkout on `order_id`)                                                            | N/A — call `GET` / list before retrying a timed-out `POST`                                   | **7 to 14 days** (longer than Stripe v1)                                       |
| **Payload Mismatch**          | Blocks request and returns error if params differ                                         | Rejects with `BAD_REQUEST` error                                                                                                       | Prevented by checking existing resource state first                                          | Returns error on conflicting payload reuse                                     |
| **Checkout / Order Expiry**   | Checkout Session `expires_at`: **30 min min, 24 hr max** (default 24 hr)                  | Orders API anchors amount (`created` -> `attempted` -> `paid`); supports order expiry                                                  | Open checkouts and links expire; create a new transaction after expiry                       | Configurable payment session expiry (up to **24 hr**)                          |
| **Late Auth / Async Payment** | Webhooks: `checkout.session.async_payment_succeeded`, `.async_payment_failed`, `.expired` | Polls bank up to **72 hours** for late auth; auto-refunds if order is closed or resolved                                               | Multiple payment attempts attach to one `Transaction`; once `completed`, cannot charge again | Async webhooks with `pspReference`; auto-cancel or refund on expired inventory |
| **Webhook Dedup Anchor**      | `event.id` (`evt_...`)                                                                    | `X-Razorpay-Event-Id` (or composite `(payment.id, event)`)                                                                             | `event_id` (`evt_...`)                                                                       | `pspReference` + `eventCode`                                                   |

### Provider-Specific Flows and Caveats

- **Stripe:** For 5-minute seat holds, call **PaymentIntents directly** with `capture_method: 'manual'` and release expired auths with `paymentIntents.cancel()`. Reserve Checkout Sessions (`expires_at` minimum is **30 min**) for checkouts without tight seat locks.
- **Razorpay:** Anchor checkout to an `order_id` created on the backend. When a bank lags during OTP or UPI, Razorpay initially shows the payment as failed (after roughly 10 min) and polls the bank for up to **72 hours**. Subscribe to `payment.authorized` and `order.paid` so late debits fulfill the order or trigger an auto-refund.
- **Paddle Billing:** Paddle separates `Transaction` (tax, total, items) from `Payment` (each card attempt). Do **not** blindly retry a timed-out `POST /transactions` request because Paddle accepts no client `Idempotency-Key` header. First call `GET /transactions` filtered by `customer_id`/`status` (paginating via `after` cursor if needed) and match `custom_data.order_id` client-side. Deduplicate webhooks on `event_id`.
- **Adyen:** Send a UUID in `idempotency-key` on every `POST /payments`, `/captures`, and `/refunds` call. Adyen retains keys for 7 to 14 days per regional endpoint, which safely covers weekend retries and dead-letter queue replays.

---

## 4. Retries, Abnormal Scenarios, Pitfalls & Cheat Matrix

### Retry Rules: What to Retry and When to Stop

```mermaid
flowchart TD
    accTitle: Safe payment retry flow
    accDescr: Linear 5-step flow showing error classification, exponential backoff with jitter, status lookup before re-charge, and dead-letter alert after max attempts.
    RT1["1. Outbound PSP call fails or times out"]
    RT2["2. Classify error: transient (network, 429, 5xx) vs. terminal (400, 402, 51)"]
    RT3["3. If timeout or 5xx: call GET /status first (do NOT blindly re-POST)"]
    RT4["4. Retry transient errors with exponential backoff + full jitter (max 3 to 5 tries)"]
    RT5["5. After max tries: move to DEAD_LETTER queue and alert ops team"]

    RT1 --> RT2 --> RT3 --> RT4 --> RT5
    RT2 -. "Hard decline (54, 05, 400)" .-> RTS["Stop immediately — show user error"]
```

| Error / Condition                                         | Safe to Retry?         | Same `Idempotency-Key`?    | Required Action                                                        |
| :-------------------------------------------------------- | :--------------------- | :------------------------- | :--------------------------------------------------------------------- |
| **HTTP `429` or `503` (before PSP processes)**            | Yes                    | Yes                        | Exponential backoff with full jitter (for example, 1 s, 2 s, 4 s, 8 s) |
| **Network timeout / TCP reset on `POST`**                 | **Query first**        | Yes (if provider supports) | Call `GET /status` (or `ReqChkTxn` for UPI) before retrying            |
| **HTTP `500` / `502` from PSP**                           | **Query first**        | Yes                        | Keep order in `PENDING_RECON`; do not tell user "Card not charged"     |
| **Soft card decline (`51` Insufficient Funds)**           | Only for subscriptions | New key per retry          | Dunning schedule (wait 24 to 72 h); do not loop immediately            |
| **Hard decline (`54` Expired, `05` Do Not Honor, `400`)** | No                     | N/A                        | Stop immediate retry loop (wait for Account Updater on `54`)           |
| **Idempotency key payload mismatch (`409` / `422`)**      | No                     | Fix bug                    | Never reuse a key when amount, currency, or `order_id` changes         |

### Abnormal Scenarios and Recovery Checkpoints

Use these checkpoints before shipping any payment or booking flow:

| Abnormal Event                                            | Risk if Unhandled                          | Required Checkpoint / Guard                                                                             |
| :-------------------------------------------------------- | :----------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **Duplicate webhook arrives**                             | Double ticket, double wallet credit        | `UNIQUE(provider, provider_event_key)` table + idempotent state update                                  |
| **Out-of-order webhook (`CAPTURED` before `AUTHORIZED`)** | State reverts backward or throws error     | Allow forward-only transitions; ignore stale earlier states                                             |
| **Server crashes right after PSP approves debit**         | Charge exists, local order stays `PENDING` | Delayed status worker + webhook replay + transactional outbox                                           |
| **Redis restarts or evicts hold lease**                   | Two users lock the same seat               | Re-verify ownership in PostgreSQL with `FOR UPDATE` + `lock_version`                                    |
| **Primary PSP goes down (100% 5xx)**                      | Checkout stops completely                  | Circuit breaker opens; route **new** attempts to secondary PSP (never double-charge in-flight attempts) |
| **Stale `IN_PROGRESS` lock (worker crashed)**             | Order stuck forever                        | Reclaim lock only when `expires_at < NOW()` using a fresh `lock_token`                                  |
| **Amount or currency tampered on client**                 | User pays USD 1 for a USD 100 ticket       | Recompute total on the server; reject if webhook amount or currency != DB order                         |
| **Partial refund / double-debit complaint**               | Revenue loss or unresolved dispute         | Enforce `sum(refunds) <= captured_amount` inside SQL TX; link to UTR / `pspReference`                   |
| **Clock skew across app servers**                         | Wrong timer cutoff (`04:58` vs `05:00`)    | Use DB `NOW()` / NTP-synced UTC timestamps at the admission gate                                        |
| **Webhook signature invalid or older than 5 min**         | Spoofed "payment succeeded" attack         | Constant-time `HMAC-SHA256` + timestamp replay check; log and drop                                      |

### Critical Pitfalls & Anti-Patterns

> [!WARNING]
> **Void vs. Refund Cost Trap:** Never issue a Refund for an uncaptured authorization. Always **Void** (`0420` / release hold) before settlement so you avoid losing non-refundable 1.5%-3.0% interchange and MDR fees.

- **Anti-Pattern:** Checking `idempotency_key` with a `SELECT` before `INSERT` -> **Remedy:** Use conditional `ON CONFLICT (key) DO UPDATE ... WHERE expires_at < NOW()` with `lock_token` (see [Part 2](Payment_Systems_Part2_Engineering_Security_and_Operations.md#production-code-patterns)).
- **Anti-Pattern:** Fulfilling orders from frontend redirect URLs -> **Remedy:** Wait for a constant-time `HMAC-SHA256` verified webhook or server-side `GET /status` check.
- **Anti-Pattern:** Updating a single `balance` integer on a merchant account at 10K+ TPS -> **Remedy:** Use an append-only double-entry ledger and shard hot settlement accounts across 64+ sub-accounts.
- **Anti-Pattern:** Releasing a seat hold immediately when `beforeunload` fires -> **Remedy:** Keep the `IN_PAYMENT` lease until the server grace window expires or the PSP confirms failure.
- **Anti-Pattern:** Enforcing the 5-minute countdown only in React/JS -> **Remedy:** Gate payment admission with the server clock (`NOW() < hold_expires_at`).

### Edge-Case Q&A

#### Q1: The same user opens Seat `A1` in two tabs and clicks "Pay" in both. What happens?

**Answer:** On one browser profile, `BroadcastChannel` and `navigator.locks` warn Tab B immediately. Across incognito or two devices, the backend enforces **two separate partial `UNIQUE` indexes**: `UNIQUE(slot_id)` on bookings and `UNIQUE(order_id)` on active payments. One request proceeds to the PSP, and the second returns `409 Conflict` or opens the live status screen.

#### Q2: The hold timer shows 5:00 minutes. The user clicks "Continue" at 4:58, and the bank takes 8 seconds. Do you sell the seat?

**Answer:** No, if the request reaches the server before `hold_expires_at`. The server atomically moves the slot from `HELD` to `IN_PAYMENT` and grants a single capped grace window (+120 s card / +180 s UPI). If bank approval arrives inside the grace window, the slot commits. If approval arrives after `U2` buys the seat, the server issues an automatic void or refund.

#### Q3: Why must the server not cancel a payment when a user closes the tab?

**Answer:** Closing the tab or switching to a UPI app does not abort the bank authorization already in flight. Canceling the order risks releasing the seat while the bank debits the account. Keep the order in `IN_PAYMENT`, wait for the HMAC-verified webhook or status poll, and deliver the ticket by email or SMS.

#### Q4: A `POST /transactions` call to Paddle times out. Why must you not blindly retry it?

**Answer:** Paddle Billing does not accept a client-supplied `Idempotency-Key` header on arbitrary `POST` calls. The timed-out request may have succeeded on Paddle's servers. Call `GET /transactions` filtered by `customer_id`/`status` and match `custom_data.order_id` client-side before issuing a new `POST`.

*(For idempotency lock, webhook-before-sync-response, and recurring Network Token Q&As, see [Part 2, Section 10](Payment_Systems_Part2_Engineering_Security_and_Operations.md#10-edge-case-qa--summary-cheat-matrix).)*

### Summary Cheat Matrix

| Engineering Problem              | Recommended Pattern                                       | Fallback / Safety Net                              |
| :------------------------------- | :-------------------------------------------------------- | :------------------------------------------------- |
| **Hot Seat / Slot Locking**      | Hybrid: Redis `SET NX EX` + SQL `FOR UPDATE`              | Fencing `lock_version` + `UNIQUE(slot_id)`.        |
| **Same User, Multiple Tabs**     | `BroadcastChannel` + `navigator.locks` (UX only)          | Server `UNIQUE(slot_id)` + `UNIQUE(order_id)`.     |
| **4:58 Timer Click Race**        | Server clock admission gate + one-time `IN_PAYMENT` grace | Late auth auto-void / auto-refund if slot is lost. |
| **Closed Tab / Dropped Network** | Decoupled BE execution + webhook (`provider_event_key`)   | Delayed polling worker (30 s, 2 m, 10 m) + email.  |
| **Paddle Timed-Out `POST`**      | `GET /transactions` + match `custom_data.order_id`        | Deduplicate webhooks on `event_id`.                |
| **Air Flight Booking**           | Re-price -> GDS PNR hold -> Auth -> E-ticket -> Capture   | `TICKETING_PENDING` retry or void before PNR TTL.  |
