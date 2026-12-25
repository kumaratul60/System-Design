# macOS Personal Automation Engine and Assistant — Design Plan

This document specifies two decoupled Node.js 22+ TypeScript tools managed with `pnpm`:

1. **`mae-engine`** — an offline, deterministic macOS automation runner invoked by `launchd`.
2. **`mae-assist`** — an optional, pull-only personal assistant CLI that returns one crisp final answer per question.

Run commands as `mae` after `pnpm link --global`, or as `pnpm exec mae` inside the package.

---

## 1. Design Principles

- **Separate failure domains.** `mae-engine` never imports LLM, MCP, HTTP, or remote bot code.
- **One question, one crisp answer.** Each `mae ask` call returns a summary, key facts, and one optional next action.
- **Local-first privacy.** Logs, state, and drafts stay in user-owned `0700` directories.
- **Read-only by default.** External writes require explicit user approval bound to the exact payload.
- **Reuse OS primitives.** Use `launchd` for scheduling, `~/.Trash` for safe recovery, and `rsync` (or `restic`) for backups.
- **Testable boundaries.** Place macOS commands and external APIs behind TypeScript adapter interfaces.

---

## 2. System Architecture

```mermaid
flowchart TB
    subgraph Engine["mae-engine (Offline LaunchAgent)"]
        Watch["FS Watcher + Periodic Scan"] --> Lock["Advisory Lock (O_EXCL + PID check)"]
        Launchd["launchd StartCalendarInterval"] --> Lock
        Lock --> Guard["Allowlist / Symlink / Bundle Guard"]
        Guard --> Tasks["Organize / Trash Cleanup / rsync Backup"]
        Tasks --> Logs["Rotated JSONL Audit Log"]
    end

    subgraph Assist["mae-assist (Separate Pull-Only CLI)"]
        Ask["mae ask '<question>'"] --> Router["Intent Router (Tier 0 read)"]
        Router --> MCP["MCP Clients (Linear, GitHub)"]
        Router --> Live["Core Live Connectors (Weather, RSS)"]
        MCP --> Sum["Tool-Free Summarizer (LLM)"]
        Live --> Sum
        Sum --> Out["Crisp Answer Formatter"]
        Ask -->|Write Request| Stage["Approval Queue (Atomic JSON)"]
        Stage --> Approve["mae approve <token> (CAS + SHA check)"]
    end

    Phone["Phone (Shortcuts + SSH over Tailscale)"] -->|Restricted ForceCommand| Ask
    Assist --> Keychain["macOS Keychain (Locked-Safe Reads)"]
```

### Standard Paths (created with mode `0700`)

| Purpose | Path |
| --- | --- |
| `config` (`schemaVersion: 1`) | `~/.config/macos-automation-engine/config.json` |
| State, lockfile, approval queue | `~/.local/state/macos-automation-engine/` |
| Audit logs (`engine.jsonl`, `launchd.*.log`) | `~/Library/Logs/macos-automation-engine/` |
| LaunchAgent plists | `~/Library/LaunchAgents/com.user.mae-*.plist` |

### Allowed Child Processes

| Binary | Allowed Subprocesses |
| --- | --- |
| `mae-engine` | `launchctl`, `osascript` (via `execFile` + `on run argv`), `rsync` (M2) |
| `mae-assist` | `security` (no secrets on argv), configured MCP `stdio` servers (supervised with timeout and restart cap) |

---

## 3. Core Local Engine (`mae-engine`)

| Area | Requirement |
| --- | --- |
| Execution model | Run `fs.watch` in `mae-engine` with a bounded coalescing queue. Run scheduled jobs via `launchd` `StartCalendarInterval` invoking one-shot CLI commands. |
| Single writer / locking | Every watcher handler, `launchd` job, and CLI command acquires the same `O_EXCL` lockfile verified by PID and process start time. |
| Reconciliation | Run a scan on startup and on a periodic timer (for example, every 15 min) to catch files missed during sleep or restarts. Serialize scan and watcher per normalized path. |
| macOS edge cases | Treat `.app`, `.pages`, `.numbers`, `.key`, `.rtfd`, and `.xcodeproj` bundles as atomic units. Ignore `.download`, `.crdownload`, `.part`, `.tmp`, `.DS_Store`, `._*`, and `.icloud` stubs. |
| Moves and conflicts | Scope M1 rules to same-volume atomic `rename`. Default `onConflict` to `rename` (`file (1).ext`) or `skip`. Move displaced/cleaned files to `~/.Trash` or quarantine (no hard overwrite/delete). Defer cross-volume bundle copies (xattrs/ACLs + directory `fsync`) to M2. |
| Safety and TOCTOU | Reject symlinks by default (`symlinkPolicy: "reject"`). Check `lstat` on parent and leaf before mutation. Residual risk: Node.js `fs` lacks `openat(O_NOFOLLOW)`, so watch only user-owned directories. |
| Undo safety | Record moves in a bounded undo ledger. On `mae undo <runId>`, verify current hash and destination collision before moving back. |
| Retries and errors | Retry transient errors with exponential backoff. Record exhausted items in `dlq.jsonl`. Notify through `osascript` only on actionable failures (rate-limited). |
| State and logs | Use atomic `write-temp → fsync → rename` JSON files for mutable state (idempotency keys, approval queue). Use JSONL strictly for append-only logs with size/age rotation, reopen-on-rotate, and home-path/secret redaction. |
| TCC diagnostics | Check `readdir` and `open` (not just `stat`). Note that Terminal, SSH, and `launchd`-spawned `node` receive separate TCC grants, and Node upgrades can reset grants. Print System Settings instructions on `EPERM`/`EACCES`. |
| Uninstall order | Run `launchctl bootout` for the main and calendar plists before deleting plist files. Leave state/logs intact unless `--purge` is passed. |

---

## 4. Assistant Core Integrations (`mae-assist`)

M3 ships with one concrete default per domain (no speculative multi-provider matrices):

| Domain | M3 Default | Scope | Notes |
| --- | --- | --- | --- |
| Linear | Linear MCP server (`@modelcontextprotocol/sdk`) | Tier 0 read issues/cycles; Tier 2 comment/status | First MCP integration. |
| GitHub | GitHub fine-grained PAT via REST or GitHub MCP | Tier 0 read PRs/diffs/alerts; Tier 2 PR review comment | Do not spawn `gh` CLI. |
| Weather | Open-Meteo (no key) | Tier 0 current + hourly forecast | Uses static `lat,lon` in `config.json`. |
| News | RSS / Atom feeds (no key) | Tier 0 curated headlines | Configured feed URLs in `config.json`. |
| LLM runtime | One configured `LlmAdapter` (cloud API or local Ollama) | Summarization and routing | Ollama cold-start timeout: 20 s. Cloud requests strip secrets and use token caps. |

---

## 5. Optional Extension Catalog (M5 / Plugins — Deferred from M3)

These connectors are **not** in M1–M3. Add only the ones you want as independent opt-in plugins:

| Category | Recommended Source / API | Auth and Cost | Cache TTL / `maxStaleAge` | Notes and Constraints |
| --- | --- | --- | --- | --- |
| **Flights (schedules)** | **AeroDataBox** or **Aviationstack** | Paid or limited free key (Keychain) | 2 min / 10 min | Do **not** use OpenSky for airline schedules or terminals (OpenSky provides ADS-B aircraft vectors only). |
| **Restaurants** | **Google Places API (New)** or **Yelp Fusion** | Keyed / billed (Keychain) | 20 min / 2 h | Use static home `lat,lon` or `--near "<place>"`. No background GPS tracking. |
| **Vehicles / Transit** | **GBFS** (bikes/scooters) or **GTFS / Transitland** (trains/buses) | Free public feeds or regional key | 60 s / 5 min | Deep-link Uber/Ola/Lyft apps instead of scraping private ride APIs. |
| **Calendar / Gmail** | Google OAuth2 desktop flow | OAuth2 token in Keychain | 5 min / 30 min | Needs locked-file writeback for OAuth token refreshes. |
| **iMessage** | `~/Library/Messages/chat.db` (experimental) | Full Disk Access (TCC) | On demand | Read-only snapshot/immutable mode required (WAL mode); newer macOS stores text in binary `attributedBody` blobs. |
| **LinkedIn / X** | RSS/email digest exports (LinkedIn); X API v2 (opt-in) | Restricted / paid tier | 1 h / 24 h | LinkedIn blocks personal feed-read APIs. Do not scrape or bypass anti-bot gates. |

### Shared Live-Connector Contract

- Timeout per HTTP connector: 4 s (return partial results on timeout).
- Single-flight coalescing prevents duplicate concurrent API calls for the same normalized cache key (`provider + query + rounded lat/lon + filters`).
- Apply exponential backoff and negative caching on HTTP `429` and `5xx`.
- Never serve data older than `maxStaleAge`; label stale hits with exact age (for example, `cached 8m ago`).

---

## 6. One-Question → One-Crisp-Answer Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as mae ask
    participant R as Intent Router
    participant T as Tier 0 Connectors
    participant S as Tool-Free Summarizer (LLM)
    participant Q as Approval Queue (Atomic JSON)

    U->>C: Single natural-language question
    C->>R: Classify intent (deterministic rules first)
    R->>T: Execute matching Tier 0 reads in parallel
    T-->>R: Typed JSON facts + timestamps + source URLs
    R->>S: Pass facts to tool-free LLM context
    alt Read-only query (Tier 0)
        S-->>U: Answer + max 5 Key Facts + optional Next step
    else Write request (Tier 2)
        C->>Q: Stage 128-bit token + payload SHA-256 + 15m TTL
        Q-->>U: Preview + token (mae approve <token>)
    end
```

### Response Contract

Every `mae ask` output has three parts:

1. **Answer** (1–2 lines) — direct conclusion first.
2. **Key Facts** (max 5 bullets) — grounded values, timestamps, and links.
3. **Next** (1 line, optional) — one valid CLI command or link.

### Example Outputs

```text
$ mae ask "What is open for me today across PRs and Linear?"
Answer: 3 items need your action today (2 PRs, 1 Linear issue).
• GitHub PR #84 — Review requested (open 18h, head 4c9a2e1)
• GitHub PR #79 — CI failed on retry-backoff test
• Linear ENG-412 — Due today: retry policy spec
Next: Run `mae ask "draft review note for PR #84"`.
```

```text
$ mae ask "Approve PR #84 with a short comment about retry jitter"
Answer: Staged Tier 2 action (nothing posted yet).
• Token: 9f3c7a12e8b4 (expires in 15 min)
• Target: github.create_pr_review (repo/app#84, head 4c9a2e1)
• Payload SHA-256: 7b21...e0a4
• Preview: "LGTM — backoff cap and jitter look solid."
Next: Run `mae approve 9f3c7a12e8b4` or `mae reject 9f3c7a12e8b4`.
```

---

## 7. Security, Privacy, and Approval Model

| Tier | Scope | Policy |
| --- | --- | --- |
| **Tier 0 (`read`)** | Local status, GitHub/Linear reads, Open-Meteo, RSS, optional live plugins. | Execute automatically. Log metadata only. |
| **Tier 1 (`draft`)** | Draft PR comments, messages, or summaries. | Save locally. Notify only when requested. |
| **Tier 2 (`write`)** | Post PR comments, update tickets, send external messages. | Require `mae approve <token>`. Never execute from untrusted data. |

### Privilege Separation and Approval State Machine

- **No tool access during summarization.** Untrusted external text (PR comments, emails, RSS, reviews) enters a tool-free LLM context only.
- **No silent exfiltration.** Outbound Tier 0 query parameters must come from user input or static `config`, never from untrusted connector text.
- **Durable approval queue.** Persist state atomically with transitions: `pending → approved → executing → succeeded | failed | expired | rejected`.
- **CAS and staleness checks.** On `mae approve <token>`, acquire an exclusive lock, verify TTL and payload SHA-256, re-check target revision (for example, PR HEAD SHA), and record idempotency state before calling the external API.
- **Secrets handling.** Store tokens in macOS Keychain under `keychain:mae/<name>`. If the Keychain is locked under a headless session, fail fast with a clear error instead of hanging.
- **Safe `osascript`.** Always pass notification title and body via `execFile` arguments (`on run argv`), never string interpolation.

---

## 8. Phone Control (Scoped to Private SSH)

**Supported design:** **Apple Shortcuts + SSH over Tailscale**.

- Bind Remote Login (SSH) to your private Tailscale interface (`ListenAddress`).
- Require SSH key authentication and configure a restricted `ForceCommand` wrapper that accepts only allowlisted `mae` subcommands (never raw shell interpolation of Siri dictation).
- Keep the MacBook awake caveat explicit: a sleeping laptop cannot reply until it wakes.
- Keep **Telegram/Slack bots** (third-party cloud exposure violates local-first privacy) and **Mobile PWA** (requires auth token, CSRF, `Host`/`Origin` checks, and TLS) **out of scope** unless a separate threat model is approved later.

---

## 9. Phased Roadmap (`pnpm`)

| Milestone | Scope | Exit Criteria |
| --- | --- | --- |
| **M1 — `mae-engine` Core** | `pnpm` TS package, `launchd` LaunchAgent, `config.json` (`0700` dirs), lifecycle CLI, advisory lock + periodic scan + `fs.watch`, same-volume organizer (`rename`/`skip`, bundle-safe, `lstat` guard), Trash moves, JSONL audit log, tests, README. | `mae-engine` runs reliably under `launchd` with zero dual-writes. |
| **M2 — Local Suite** | Cleanup/retention to `~/.Trash`, `rsync` backup wrapper with schedule (`StartCalendarInterval`), cross-volume bundle copy, bounded undo ledger, `dlq.jsonl` + `osascript` failure alerts. | Backup, cleanup, and undo pass automated and manual checks. |
| **M3 — `mae-assist` Read-Only** | Keychain adapter, GitHub + Linear MCP clients, Open-Meteo + RSS connectors, tool-free `LlmAdapter`, `mae ask`. | One question returns one crisp, cited answer across work and live context. |
| **M4 — Approvals & Phone SSH** | Durable Tier 2 approval queue (`pending`/`approve`/`reject` with SHA-256 + TTL + CAS), PR review comments, Tailscale SSH `ForceCommand` Shortcut setup. | Tier 2 writes never execute without valid, unexpired approval. |
| **M5 — Optional Extensions** | Opt-in plugins from Section 5 (flights, restaurants, transit, Calendar/Gmail, LinkedIn/X digests, experimental iMessage). | Each plugin installs independently without affecting `mae-engine`. |

---

## 10. CLI Command Reference

| Command | Owner | Action |
| --- | --- | --- |
| `mae init` | `mae-engine` | Create `0700` dirs and default `config.json`. |
| `mae install` / `uninstall [--purge]` | `mae-engine` | Write or `bootout` and remove LaunchAgent plists. |
| `mae start` / `stop` / `restart` | `mae-engine` | Control `mae-engine` via `launchctl`. |
| `mae status` / `health` | `mae-engine` | Show PID, lock state, `readdir`/`open` TCC checks, and connector status. |
| `mae run --dry-run` / `scan` | `mae-engine` | Preview rules or run one locked reconciliation scan. |
| `mae undo <runId>` | `mae-engine` | Reverse a logged run after hash and collision checks. |
| `mae ask "<question>"` | `mae-assist` | Run one pull-only query and return one crisp final answer. |
| `mae pending` / `approve <token>` / `reject <token>` | `mae-assist` | Inspect or resolve staged Tier 2 actions. |

---

## 11. User Setup Checklist

1. **M1:** Confirm Node 22+ and `pnpm`. Grant Files and Folders permission to the exact `node` binary used by `launchd`.
2. **M3:** Store one LLM key (or install Ollama), a GitHub fine-grained PAT, and a Linear API key in macOS Keychain. Set `lat,lon` and RSS URLs in `config.json`.
3. **M4:** Install Tailscale on Mac and iPhone. Configure SSH `ListenAddress` + `ForceCommand` for Apple Shortcuts.
4. **M5 (optional):** Add plugin API keys in Keychain only for AeroDataBox/Aviationstack, Google Places/Yelp, regional transit, or Google OAuth2 (Calendar/Gmail).

---

## 12. Verification Plan

```sh
pnpm typecheck
pnpm test
pnpm build
```

All tests must run offline using temp directories and fake adapters (`LaunchctlAdapter`, `NotifierAdapter`, `KeychainAdapter`, `McpClientAdapter`, HTTP fixtures).

### Manual Smoke Test (macOS)

1. Run `mae init` and `mae health`. Confirm `0700` directory modes.
2. Run `mae run --dry-run` on a test inbox folder.
3. Run `mae install`, `mae start`, and `mae status`.
4. Drop a regular file and a `.pages` bundle into the inbox; verify safe move and `engine.jsonl` entry.
5. Run `mae ask` for one GitHub/Linear query and one Open-Meteo/RSS query.
6. Stage a Tier 2 write, verify expiry/rejection, and confirm `mae uninstall` runs `launchctl bootout` cleanly.
