# ADR-003: Real-Time Multi-Sport Scorecard & Reusable WebSocket Wrapper

| Attribute | Details |
| :--- | :--- |
| **Status** | **PROPOSED** (Awaiting Engineering Review) |
| **Date** | 2026-12-04 |
| **Domain** | Real-Time Streaming, WebSocket Gateway, Multi-Sport Polymorphic Schema, Frontend Transport Wrapper |
| **Target Scale** | 10M DAU, 1M Peak Concurrent Viewers on Flagship Match, ~50K Gateway Connections/Node |
| **Scope** | External Feed Ingestion, Match Service, Pub/Sub, WebSocket Gateway, Frontend Layered SDK (Layers A–D) |

---

## 1. Context and Problem Statement

Users viewing live sports need a real-time scorecard across multiple sports (**Cricket**, **Football**, **Badminton**, **Kabaddi**, etc.) with minimal latency and zero manual refreshes. Users frequently switch between live matches and browse a live match list simultaneously.

We must decide:
1. **Which real-time transport protocol** best supports live scorecard delivery and frequent match switching.
2. **How to structure the frontend real-time client** so connection lifecycle, subscriptions, retries, and error handling are reusable across features (live scores, notifications) and decoupled from sport-specific UI logic.
3. **How to model multi-sport payloads** so the transport and wrapper remain sport-agnostic.

### 1.1. Functional Requirements (FR)
1. **Match List:** View live, upcoming, and completed matches across multiple sports.
2. **Match Scorecard:** Open a match to view sport-specific live data (e.g., Cricket: runs, wickets, overs, batting/bowling; Football: score, clock, cards; Badminton: sets, points, server; Kabaddi: raid timer, score, all-outs).
3. **Real-Time Updates:** Stream live score updates automatically as match events occur.
4. **Match Switching:** Switch seamlessly from Match A to Match B (cleanly unsubscribing from Match A and subscribing to Match B without leaking listeners or rendering stale frames).

### 1.2. Non-Functional Requirements (NFR) & Scale Estimates
* **Latency:** End-to-end propagation `P99 < 200ms` from feed ingestion to UI render.
* **Network Availability:** Survive flaky mobile networks via jittered auto-reconnect, offline detection, and REST snapshot resync on packet gaps.
* **Performance:** Prevent React re-render storms via reference-counted subscriptions, sequence deduplication, and selector-based UI updates.
* **Reliability:** Enforce monotonic `sequence` ordering per match to drop stale/duplicate packets.

```text
================================================================================
                  TRAFFIC AND CAPACITY ESTIMATION (10M DAU)
================================================================================
- Peak Concurrent Viewers (Flagship Match): 1,000,000 WebSocket connections
- Gateway Fan-out Nodes (50K conns/node):   20+ WebSocket Gateway instances
- Score Event Rate (Cricket/Badminton):     1 update every 2–15s per live match
- Frame Size (JSON Envelope):               ~350 Bytes
- Peak Egress Bandwidth (1M conns @ 0.2Hz): ~70 MB/s (~560 Mbps) across cluster
```

---

## 2. Decision Drivers

1. **Bi-directional Control & Low Latency:** Switching matches must send `subscribe`/`unsubscribe` commands over an existing channel without HTTP handshake overhead.
2. **Network Resilience & Ordering:** Mobile clients drop connections frequently; the client must recover cleanly without missing or reordering score ticks.
3. **Multi-Sport Evolvability:** Adding a new sport (e.g., Tennis or F1) must not require changes to the WebSocket gateway or frontend transport wrapper.
4. **Re-render Isolation & Reusability:** Multiple UI widgets (header ticker, detailed scorecard, notifications) must share one connection without duplicating subscriptions.

---

## 3. Considered Options (Transport Protocol)

| Approach | Direction | Latency | Frame Overhead | Match Switching | Verdict |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Short Polling** | Client → Server (2–4s) | High (seconds) | High (HTTP headers + empty responses) | Trivial | ❌ Rejected |
| **Long Polling** | Client → Server (10–20s hold) | Medium | High (re-establish HTTP per event) | Abort + reopen | ❌ Rejected |
| **SSE (Server-Sent Events)** | Server → Client (1-way) | Low | Low (HTTP/2 multiplexed) | Requires separate REST/reconnect | ⚠️ Viable fallback |
| **WebRTC** | Peer-to-Peer | Ultra-Low | High signaling complexity | Complex | ❌ Rejected |
| **Push Notifications** | Server → OS/Device | High (seconds) | Low | N/A | ⚠️ Background alerts only |
| **WebSocket** | **Full-Duplex (2-way)** | **Low (<50ms)** | **2–14 Bytes** | **Instant frame over same socket** | ✅ **Chosen** |

### Option Analysis

#### Option A: WebSocket + Transport Adapter (Chosen)
* ✅ **Pro:** Full-duplex communication allows `subscribe`, `unsubscribe`, `ping`/`pong`, and `ack` frames over one persistent TCP/TLS connection.
* ✅ **Pro:** Minimal framing overhead (2–14 bytes) reduces mobile battery and bandwidth usage during long matches.
* ✅ **Pro:** Wrapping WebSocket behind an `IRealtimeAdapter` interface keeps the option reversible—an `SSEAdapter` can be swapped in for restrictive corporate proxies.
* ⚠️ **Con:** Stateful connections require sticky routing or Pub/Sub fan-out at the gateway tier and explicit heartbeat management.

#### Option B: Server-Sent Events (SSE) + REST Control Plane
* ✅ **Pro:** Native browser `EventSource` auto-reconnects and works seamlessly over HTTP/2 multiplexing.
* ⚠️ **Con:** Unidirectional only; changing match subscriptions requires either tearing down/reopening the stream or maintaining a separate REST session-mutation endpoint, introducing race conditions between REST `POST /unsubscribe` and in-flight SSE events.

#### Option C: Short / Long Polling
* ✅ **Pro:** Stateless backend; trivial CDN caching for short polling.
* ⚠️ **Con:** Unacceptable latency/battery drain for short polling; severe connection churn and header overhead for long polling at 1M concurrent users.

---

## 4. Decision Outcome

**We will adopt WebSockets as the primary real-time transport, encapsulated behind a 4-layer frontend SDK (`Adapter → Generic Wrapper → Feature Layer → UI`) and a Pub/Sub-backed WebSocket Gateway.**

---

## 5. High-Level Architecture & Data Flow

### 5.1. System Topology

```mermaid
flowchart LR
    subgraph Backend
        P["External Sports Feed"] --> MS["Match Service\n(Normalize & Sequence)"]
        MS --> PS[("Redis Pub/Sub or Kafka")]
        PS --> GW["WebSocket Gateway\n(Subscription Registry)"]
        MS --> REST["REST API\n(Match Snapshots)"]
    end

    subgraph Frontend
        GW <-->|"WSS Frames"| AD["C. Transport Adapter\n(WebSocketAdapter)"]
        AD <--> WR["B. Generic Realtime Wrapper\n(RealtimeClient / SocketProvider)"]
        WR --> FL["A. Feature Layer\n(useMatchScore, useMatchList)"]
        FL --> UI["D. UI Components"]
    end

    UI -->|"Initial Load & Gap Resync"| REST
```

### 5.2. Match Load, Live Update, and Match Switch Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as D. UI / Feature Layer
    participant WR as B. Realtime Wrapper
    participant GW as WebSocket Gateway
    participant REST as REST Snapshot API

    User->>UI: Open Match A (ind-eng-50)
    UI->>WR: subscribe("match:ind-eng-50", cb) [buffer frames]
    WR->>GW: { type: "subscribe", topic: "match:ind-eng-50" }
    UI->>REST: GET /matches/ind-eng-50
    REST-->>UI: Snapshot (seq=10, sport=cricket)
    UI->>UI: Apply snapshot, flush buffered frames (seq > 10)

    GW-->>WR: { type: "score-update", matchId: "ind-eng-50", sequence: 11, ... }
    WR-->>UI: Deliver seq=11 (11 === 10+1 -> Apply)

    User->>UI: Switch to Match B (aus-sa-12)
    UI->>WR: unsubscribe("match:ind-eng-50", cb)
    WR->>GW: { type: "unsubscribe", topic: "match:ind-eng-50" }
    UI->>WR: subscribe("match:aus-sa-12", cb2) [buffer frames]
    WR->>GW: { type: "subscribe", topic: "match:aus-sa-12" }
    UI->>REST: GET /matches/aus-sa-12
    REST-->>UI: Snapshot (seq=42, sport=football)
    UI->>UI: Apply snapshot, flush buffered frames (seq > 42)
```

### 5.3. Auth, Match List Fan-Out, and Gateway Backpressure
* **WebSocket Auth Handshake:** Browser `WebSocket` cannot set custom `Authorization` headers, and query-string JWTs leak in logs. Clients authenticate via `HttpOnly` session cookies or exchange a JWT for a short-lived, single-use ticket (`POST /v1/ws-ticket` → `wss://.../ws?ticket=<uuid>`).
* **Match List vs. Match Detail Topics:** The Match List view subscribes to a single coarse-grained `matches:live-summary` topic (gateway batches/throttles updates every `1–2s`) rather than subscribing to 50 individual `match:<id>` rooms.
* **Gateway Slow-Consumer Backpressure:** Each gateway connection maintains a bounded outbound send buffer (e.g., max 64 frames). If a slow consumer exceeds the cap, the gateway drops the connection so the client reconnects and resyncs via REST instead of exhausting gateway RAM.

---

## 6. Multi-Sport Polymorphic Data Contract

The transport envelope is **sport-agnostic**. A `sport` discriminator determines the `payload` shape so the wrapper and gateway remain generic.

### Client → Server (Control Frames)
```json
{
  "type": "subscribe",
  "topic": "match:ind-eng-t20-50"
}
```
*(Supported `type` values: `"subscribe"`, `"unsubscribe"`, `"ping"`.)*

### Server → Client (Score Update Envelope)
```ts
export type SportType = 'cricket' | 'football' | 'badminton' | 'kabaddi';

export interface ScoreUpdateMessage<T extends SportScorePayload = SportScorePayload> {
  type: 'score-update';
  matchId: string;
  sport: SportType;
  sequence: number;   // Monotonic per match (1, 2, 3...)
  timestamp: number;  // Epoch ms
  payload: T;
}

export type SportScorePayload =
  | { sport: 'cricket'; runs: number; wickets: number; overs: string; battingTeam: string; striker: string; nonStriker: string; bowler: string; runRate: number }
  | { sport: 'football'; homeScore: number; awayScore: number; clock: string; period: '1H' | 'HT' | '2H' | 'FT'; lastEvent?: string }
  | { sport: 'badminton'; sets: Array<[number, number]>; currentSet: number; server: 'home' | 'away' }
  | { sport: 'kabaddi'; homeScore: number; awayScore: number; half: 1 | 2; raidTimerSec: number; allOuts: [number, number] };
```

---

## 7. Frontend Reusable Wrapper Architecture (Layers A–D)

| Layer | Responsibility | Key Abstractions |
| :--- | :--- | :--- |
| **A. Feature Layer** | Domain state, sequence validation, gap resync, match switching | `useMatchScore(matchId)`, `useMatchList()`, `useNotifications()` |
| **B. Generic Wrapper** | Connection lifecycle, heartbeat, jittered reconnect, ref-counted topics | `RealtimeClient`, `SocketProvider` |
| **C. Transport Adapter** | Raw socket/stream I/O; zero domain or retry logic | `IRealtimeAdapter`, `WebSocketAdapter`, `LongPollingAdapter`, `ShortPollingAdapter`, `MockRealtimeAdapter` |
| **D. UI Layer** | Selector-driven rendering; sport-specific scorecard views | `CricketCard`, `FootballCard`, `BadmintonCard`, `KabaddiCard` |

### Transport Fallback Ladder & Polling Best Practices (Layer C)
When corporate firewalls or proxies block WebSocket upgrades (`101 Switching Protocols`), `RealtimeClient` falls back automatically: **`WebSocketAdapter` → `LongPollingAdapter` → `ShortPollingAdapter`**.

* **Long Polling (`LongPollingAdapter`):**
  1. **25s Hold Timeout:** Cap server hold duration at `20–30s` (below the `60s` idle timeout of AWS ALB / Cloudflare / NGINX) to avoid silent `504` drops. Return `204 No Content` on timeout.
  2. **Immediate Return via `sinceSeq`:** Client sends `GET /matches/:id/poll?sinceSeq=10`. If `currentSeq > 10`, server returns immediately (`0ms`); otherwise it parks on Redis Pub/Sub until an event or timeout.
  3. **Abort on Match Switch:** Call `AbortController.abort()` on the active poll immediately when switching matches to free the browser's 6-connection-per-domain HTTP/1.1 pool.
  4. **Error Backoff:** On `5xx` or network failure, apply jittered exponential backoff (`1s → 2s → 4s → ... → 30s`)—never tight-loop.
* **Short Polling (`ShortPollingAdapter` & Match List Fallback):**
  1. **Conditional Requests:** Use `sinceSeq` or `ETag` (`If-None-Match`) so unchanged polls return empty `204` / `304` responses, cutting egress bandwidth by 90%+.
  2. **Jittered Adaptive Intervals:** Add `±20%` random jitter to prevent synchronized bursts, and back off intervals (`3s → 10s → 30s`) during innings breaks or when `document.hidden === true`.
  3. **Cancel In-Flight Requests:** Use `AbortController` to cancel stale requests on match switch or unmount.

### Key Wrapper Mechanics (Layer B)
1. **Lifecycle State Machine:** `IDLE → CONNECTING → CONNECTED → RECONNECTING → DISCONNECTED`.
2. **Pending Queue:** `subscribe()` calls made while `CONNECTING` are buffered and flushed immediately on `CONNECTED`.
3. **Reference-Counted Subscriptions:** `Map<topic, Set<listener>>` ensures that if 3 UI components subscribe to `match:123`, only **1** `subscribe` frame is sent; `unsubscribe` is sent only when the last listener detaches.
4. **Reconnect & Re-subscribe:** Uses exponential backoff with full jitter (`min(cap, base * 2^attempt) * random()`). On reconnect, automatically replays `subscribe` for all active topics in the registry.
5. **Heartbeat:** Sends `ping` every 20s; if `pong` is not received within 5s, forces socket close and transitions to `RECONNECTING`.

### Sequence & Gap Handling (Layer A)
* `incoming.sequence <= lastSequence` → **Drop** (stale/duplicate).
* `incoming.sequence === lastSequence + 1` → **Apply** update to store.
* `incoming.sequence > lastSequence + 1` → **Gap detected** → trigger `GET /matches/:id` REST snapshot to resync state.

---

## 8. Edge Cases & Mitigations

| Failure / Stress Scenario | Architectural Defense |
| :--- | :--- |
| **Match Switch Race Condition** | Feature layer checks `incoming.matchId === activeMatchId` before applying state, dropping late frames from the previous match while `unsubscribe` is in flight. |
| **Reconnect Storm (Gateway Restart)** | Full-jitter exponential backoff spreads client reconnects; REST snapshot resyncs are staggered only for clients with detected sequence gaps. |
| **Tab Backgrounded / Mobile Sleep** | `visibilitychange` listener triggers an immediate `ping` on tab focus; if stale or disconnected, reconnects and resyncs via REST. |
| **High-Frequency Burst Updates** | UI store coalesces rapid updates within a `100ms` / `requestAnimationFrame` window to prevent main-thread layout thrashing. |
| **Network Offline** | `window` `online`/`offline` events pause reconnect timers while offline and resume immediately when connectivity returns. |

---

## 9. Consequences & Phased Implementation Plan

### Consequences
* **Positive:** Clean separation of concerns; `RealtimeClient` is reusable for notifications, chat, and live odds without touching socket plumbing.
* **Negative / Risks:** Stateful WebSocket gateways require horizontal scaling with Redis Pub/Sub or Kafka fan-out and careful connection draining during deployments.

### Phased Rollout
1. **Phase 1 — Contracts:** Finalize `ScoreUpdateMessage`, `SportScorePayload` union, and `IRealtimeAdapter` TypeScript interfaces.
2. **Phase 2 — Layer C (`WebSocketAdapter`):** Implement browser WebSocket adapter + `MockRealtimeAdapter` for deterministic tests.
3. **Phase 3 — Layer B (`RealtimeClient`):** Implement state machine, heartbeat, jittered backoff, and ref-counted topic registry.
4. **Phase 4 — Layer A (`useMatchScore`):** Implement REST hydration, sequence deduplication, gap resync, and match-switch cleanup.
5. **Phase 5 — Layer D (Multi-Sport UI):** Build sport-specific scorecard components driven by the `sport` discriminator.
