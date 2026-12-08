# System Design & Architecture Laboratory

A comprehensive repository for exploring, implementing, and documenting core System Design patterns, Networking protocols, and Communication strategies.

> **🌟 Key Feature:** This repository has been **"Grill-Hardened"** for Senior and Staff-level engineering roles. Each module contains a **"Harness Grill"** section covering architectural trade-offs, edge-case failures, and deep protocol nuances.

## Table of Contents

- [System Design \& Architecture Laboratory](#system-design--architecture-laboratory)
  - [Table of Contents](#table-of-contents)
  - [Project Structure](#project-structure)
  - [Prep](#prep)
  - [🚀 Key Modules](#-key-modules)
    - [1. Infrastructure \& Observability](#1-infrastructure--observability)
    - [2. Logging \& Monitoring](#2-logging--monitoring)
    - [3. Database \& Caching](#3-database--caching)
    - [4. Communication Strategies](#4-communication-strategies)
    - [5. Networking Protocols](#5-networking-protocols)
    - [6. Security Engineering](#6-security-engineering)
    - [7. Performance Optimization](#7-performance-optimization)
    - [8. Interview \& Concept Deep Dives](#8-interview--concept-deep-dives)
    - [9. Web Fundamentals \& Backend Fundamentals](#9-web-fundamentals--backend-fundamentals)
    - [10. Frontend Design Problems, HLD \& LLD Studio](#10-frontend-design-problems-hld--lld-studio)
    - [11. Web Accessibility (a11y) \& WCAG Architecture](#11-web-accessibility-a11y--wcag-architecture)
    - [12. ESLint \& Automated Quality Suite](#12-eslint--automated-quality-suite)
    - [13. Categorized Cheatsheets \& Master Reference](#13-categorized-cheatsheets--master-reference)
    - [14. Testing \& Quality Engineering Architecture](#14-testing--quality-engineering-architecture)
  - [🛠️ Quick Start \& Local Development](#️-quick-start--local-development)
    - [Development Scripts (`DesignProblems/`):](#development-scripts-designproblems)
  - [🤝 Contributing](#-contributing)
  - [🔗 Useful Resources](#-useful-resources)

---

## Project Structure

```text
├── Infrastructure/             # Traffic routing & Observability
├── Logging-Monitoring/         # Telemetry, Log Collection & Monitoring
│   ├── CorrelationID/           # Distributed tracing & Correlation ID setup
│   └── Logging_Monitoring_QA.md # 17 Core Logging & Monitoring Q&A Guide
├── Database&Caching/           # Distributed & Client-side Storage & Caching
│   ├── apiCaching/             # Client-side heap caches & fetch policies
│   ├── cookie/                 # Secure cookie policies & transmission
│   ├── httpCaching/            # Browser network caching & validation
│   ├── indexeddb/              # Transactional client databases & upgrades
│   ├── localstorage/           # Persistent synchronous client storage
│   ├── normalization/          # Normalized client-side state maps
│   ├── serviceWorker/          # Custom proxy interceptors & offline assets
│   ├── sessionstorage/         # Tab-isolated session storage
│   ├── stateManagement/        # Client state libraries & hook paradigms
│   └── Database_Caching_QA.md  # 21 Core Database & Caching Q&A Guide
├── Communication/               # Real-time & Event-driven patterns
│   ├── ShortPolling/            # Basic interval-based polling
│   ├── LongPolling/             # Optimized hanging requests
│   ├── Webhooks/                # Server-to-server POST callbacks
│   ├── ServerSentEvent/         # Unidirectional streaming (SSE)
│   ├── WebSocket/               # Full-duplex bidirectional streams
│   ├── WebRTC.md                # Peer-to-peer real-time connection
│   ├── Communication_QA.md      # 15 Core Communication Q&A Guide
│   ├── RealTime_BE_to_FE_Master_Cheatsheet.md # Master Hub for Real-Time BE-to-FE
│   ├── RealTime_Protocols_Cheatsheet.md       # 9 Protocols & Matrix Comparison
│   └── RealTime_Scorecard_And_WebSocket_Implementation.md # 5M CCU Scorecard & Code
├── Networking/                  # API Architectural Styles
│   ├── RestAPI/                 # Standard REST implementation
│   ├── Graphql/                 # Schema-driven query language
│   ├── gRPC/                    # High-performance RPC (Protocol Buffers)
│   └── Networking_QA.md         # 28 Core Networking Q&A Guide
├── Security/                    # End-to-End Security Architecture
│   ├── Auth/                    # Identity & Session Management
│   ├── CORS/                    # Cross-Origin Resource Sharing
│   ├── ClientSideStorage/       # Secure cookies, localStorage & sessionStorage
│   ├── FeatureFlags/            # Feature toggle management
│   ├── SecurityHeaders/         # Security headers (HSTS, CSP, X-Frame-Options)
│   ├── SubresourceIntegrity/    # SRI hashes verification
│   ├── Validation/              # Input validation and sanitization
│   ├── XSS/                     # Cross-Site Scripting & CSP
│   ├── CSRF.md                  # Detailed CSRF Mitigations
│   ├── SSRF&JI.md               # SSRF, Injection & XXE
│   ├── Compliance&Regulations.md # GDPR, HIPAA, SOC 2
│   └── Security_QA.md           # 33 Core Security Q&A Guide
├── Performance_Core_Web_Vitals/ # Web Performance & Core Web Vitals Optimization
│   ├── Metrics/                 # Web Vitals (LCP, FID/INP, CLS) & measurement
│   ├── Assets/                  # Image & font optimization
│   ├── Network/                 # Network optimization, HTTP/3, compression
│   ├── React/                   # React rendering lifecycle & memoization hooks
│   └── Rendering/               # SSR, CSR, SSG & ISR patterns
├── Accessibility/               # Web Accessibility (a11y) & WCAG Architecture
│   ├── README.md                # 10 Pillars Taxonomy Mindmap & Microsoft Inclusive Matrix
│   ├── KeyboardAccessibility.md # Master Keyboard Navigation, Roving tabindex & Focus Traps
│   ├── FocusManagement.md       # LIFO Focus Stack, SPA Route Announcers, inert attribute
│   ├── ColorContrast.md         # WCAG Ratios (4.5:1 / 3:1), APCA, Forced Colors Mode
│   ├── ScreenReader.md          # AccTree Compilation, NVDA/VoiceOver, aria-live regions
│   ├── AccessbilityTools.md     # 4-Tier Testing Pyramid (ESLint, Jest-axe, Playwright)
│   ├── WCAG_Accessibility.md    # 770+ Line WCAG 2.1/2.2 Spec & Staff Architect Interview Grill
│   └── demos/                   # 9 Standalone Interactive HTML Testbeds with Real-Time HUDs
├── cheatsheets/                 # Quick-Reference Cheatsheets & System Architecture
│   ├── README.md                # Master Categorized Index of all 47 Cheat Sheets
│   ├── Backend_System_Design_Fundamentals.md # Core Backend, OS primitives, ACID & concurrency
│   ├── Headers.md               # 12 Headers Worth Knowing, HTTP Status Codes & caching
│   ├── Scalability.md           # Golden Signals, LB, Caching & Consistent Hashing
│   ├── dbdecision.md            # Database decision framework & PACELC matrix
│   ├── RateLimiting_and_Deadlocks.md # Distributed rate limiting, Redis Lua & deadlock prevention
│   ├── Load_Balancing_Algorithms.md # L4/L7, Consistent Hashing, P2C & Maglev
│   ├── pagination.md            # Offset vs Keyset/Cursor pagination architecture
│   ├── package-managers.md      # pnpm vs yarn vs npm, CAS & monorepos (Turborepo vs Nx)
│   ├── state-management.md      # State buckets, execution lifecycles & decision tree
│   ├── state-management-advanced.md # Signals, Form state, Optimistic UI & cross-tab sync
│   ├── typescript.md            # TypeScript types vs interfaces & utility types
│   ├── Architecture_Scaling.md  # Frontend scaling, rendering (CSR/SSR/SSG/ISR) & MFEs
│   ├── Core_Engineering_Pillars.md # 12 Fundamental engineering pillars for senior developers
│   ├── eslint/                  # 10 Modular ESLint & Quality Gate Guides
│   └── eslint.md                # Consolidated Single-File ESLint Master Reference
├── Testing/                     # Testing & Quality Engineering Architecture
│   ├── README.md                # Master Hub, 16-Dimension Taxonomy Matrix & Quality Gates
│   ├── Unit_Testing.md          # Pure functions, fake timers, renderHook, AAA pattern
│   ├── Component_Testing.md     # RTL query hierarchy, data-testid rationale, act/waitFor
│   ├── Integration_Testing.md   # State flow integration & MSW network mocking
│   ├── E2E_Testing.md           # Playwright vs Cypress, Page Object Model, auth state
│   ├── TDD_BDD.md               # Red-Green-Refactor, Chicago vs London, TaskQueue walkthrough
│   ├── AB_Testing.md            # Client/Edge/Server bucketing, hashing, FOOC, telemetry
│   ├── Visual_Regression_Testing.md # DOM vs Pixel diff, Playwright screenshots, Percy
│   ├── Performance_Load_Testing.md  # Core Web Vitals CI, k6 API load, memory leaks
│   ├── Accessibility_Testing.md # Axe-core, jest-axe, 35% automated limit, manual a11y
│   ├── Security_Testing.md      # SAST/DAST, Snyk/npm audit, OWASP ZAP, CSP headers
│   ├── Cross_Browser_Testing.md # Blink/WebKit/Gecko, Playwright matrix, device clouds
│   ├── Localization_Testing.md  # Pseudo-localization, RTL mirroring, Intl formatting
│   ├── Contract_Mutation_Testing.md # Pact consumer-driven contracts & Stryker mutators
│   ├── Mocking_Strategy.md      # Test doubles, mockClear/Reset/Restore, mock drift
│   ├── Assertions_Expect_API.md # Jest/Vitest expect, matchers, soft assertions, poll
│   └── Testing_QA.md            # 29+ Staff/Senior Interview Questions & Live Coding Suites
├── DesignProblems/              # Frontend Machine Coding & LLD Studio (React + TS + Problems Hub)
└── Web/                         # Fundamentals & Web Infrastructure
    └── web.md                   # 17-step web touchpoints flow, browser pre-checks & CRP
```

---

## Prep

- **Low-Level Design (LLD):** [01-LLD](./Prep/01-LLD/README.md) (OOP, SOLID, Design Patterns, UML, Machine Coding, Concurrency)
- **High-Level Design (HLD):** [02-HLD](./Prep/02-HLD/README.md) (Architecture Patterns, Distributed Systems, Classic Systems)
- **Frontend System Design (80% Focus):** [03-Frontend-SD](./Prep/03-Frontend-SD/README.md) (Rendering, Web Vitals, Browser Internals, React Architecture)
- **Backend Awareness (20% Node/Express):** [04-Backend-Awareness](./Prep/04-Backend-Awareness/README.md)
- **Networks & Web Protocols:** [05-Networks-Web](./Prep/05-Networks-Web/README.md) (DNS → TCP → TLS → HTTP/3)
- **Interactive Q&A Bank:** [06-Interview-QA](./Prep/06-Interview-QA/README.md) (100+ Collapsed Q&A with Answers & Tradeoffs)

---

## 🚀 Key Modules

### 1. [Infrastructure & Observability](./Infrastructure/README.md)

Master the "Nervous System" of distributed systems. Covers L4/L7 Load Balancing, Service Mesh (Istio), the 3 Pillars of Observability (Metrics, Logs, Tracing), and advanced deployment strategies like Blue/Green and Canary.

### 2. [Logging & Monitoring](./Logging-Monitoring/README.md)

A deep dive into data collection and telemetry. Covers capturing user interactions, performance metrics (Web Vitals), resource errors, and utilization tracking. Access the [17 Core Logging & Monitoring Q&A Guide](./Logging-Monitoring/Logging_Monitoring_QA.md) directly.

### 3. [Database & Caching](./Database&Caching/README.md)

Full-stack storage and caching strategies. Covers PACELC database selection, distributed caching (Cache-Aside, Write-Through/Back), cache coherency, message idempotency, HTTP caching, client-side databases (IndexedDB, localStorage, sessionStorage, cookies), service worker proxy routing, API cache policies, state normalization, and client-side state management libraries (Redux, MobX, Context, Vuex, NgRx, Zustand, XState). Access the [21 Core Database & Caching Q&A Guide](./Database&Caching/Database_Caching_QA.md) directly.

### 4. [Communication Strategies](./Communication/README.md)

Explore how services talk to each other. Includes a decision tree for choosing between WebSockets, SSE, Webhooks, and Polling based on real-time requirements and scalability. Access the [15 Core Communication Q&A Guide](./Communication/Communication_QA.md) directly.

### 5. [Networking Protocols](./Networking/README.md)

Practical implementations of the three most common API styles (REST, GraphQL, gRPC). Access the [28 Core Networking Q&A Guide](./Networking/Networking_QA.md) directly.

- **REST:** Traditional stateless resource-based APIs.
- **GraphQL:** Client-specified data fetching to prevent over-fetching.
- **gRPC:** Binary protocol using Protocol Buffers for high-efficiency microservices communication.

### 6. [Security Engineering](./Security/README.md)

Comprehensive coverage of web and architectural security:

- **Browser Security:** CORS, HSTS, SameSite Cookies, and CSP.
- **Attack Mitigations:** In-depth guides on XSS, CSRF (vulnerabilities and tokens), SSRF, and SQLi.
- **Architecture:** Zero Trust, OAuth2/OIDC, and secure JWT management.
- **Compliance:** Practical insights into GDPR, SOC 2, and HIPAA.
- **Interview Q&A:** [33 Core Security Q&A Guide](./Security/Security_QA.md) covering web-security vulnerabilities, headers, and compliance.

### 7. [Performance Optimization](./Performance_Core_Web_Vitals/README.md)

A deep dive into the 8 pillars of web performance:

- **Metrics:** Core Web Vitals (LCP, FID, CLS).
- **Optimization:** Network, Asset, Build, and Framework-specific (React) techniques.
- **Patterns:** SSR, CSR, SSG, and ISR trade-offs.

### 8. [Interview & Concept Deep Dives](./cheatsheets/ques.md)

A curated collection of system design questions, architecture scaling strategies, and performance optimization techniques for senior engineering roles. Directly jump to detailed topics:

- **[React Internals Hub](./cheatsheets/ReactInternals/index.md)**: Master architecture hub, rendering pipeline, and browser CRP.
- **[React Internals Modular Series (01–06)](./cheatsheets/ReactInternals/01_Fiber_Lanes_and_Scheduling.md)**: Focused deep dives covering [01. Fiber, Lanes & Scheduling](./cheatsheets/ReactInternals/01_Fiber_Lanes_and_Scheduling.md), [02. Hooks, State & Timing](./cheatsheets/ReactInternals/02_Hooks_State_and_Refs_Internals.md), [03. Lifecycle, Portals, Context & Error Boundaries](./cheatsheets/ReactInternals/03_Lifecycle_Portals_Context_and_Error_Boundaries.md), [04. Reconciliation & JSX](./cheatsheets/ReactInternals/04_Reconciliation_Keys_and_JSX_Under_The_Hood.md), [05. Suspense, SSR & React 19](./cheatsheets/ReactInternals/05_Suspense_SSR_Hydration_and_React19.md), and [06. Performance & Telemetry](./cheatsheets/ReactInternals/06_Performance_Diagnostics_and_Telemetry.md).
- **[The Evolution of React](./cheatsheets/ReactInternals/evolutionReact.md)**: React 15–19 engine timeline, Class vs. Functional, and Dumb vs. Smart (Container) component patterns.
- **[React Deep Dive: Grill Questions & Timing Cheat Sheet](./cheatsheets/ReactInternals/React_Deep_Dive_Cheat_Sheet.md)**: 14 Senior/Staff-level "Grill" questions, Event Loop execution stages, and Double-rAF animation synchronization.
- **[Payment Systems Part 1 (Cards, UPI, Gateways & Switching)](./cheatsheets/Payment_Systems_Part1_Cards_UPI_Gateways_and_Switching.md)** & **[Part 2 (Engineering, Security & Operations)](./cheatsheets/Payment_Systems_Part2_Engineering_Security_and_Operations.md)**: End-to-end payment rails, ISO 8583, UPI/NPCI, Gateways (Stripe/Razorpay), MoR (Paddle/Cleverbridge), Orchestrators (Juspay), 3DS2, idempotency, and double-entry ledgers.
- **[Security Architecture](./cheatsheets/Security_Architect.md)**: Zero Trust, OAuth2/OIDC, XSS/CSRF mitigations, SSRF, SQLi, and compliance (GDPR, SOC 2, HIPAA).
- **[Architecture & Scaling](./cheatsheets/Architecture_Scaling.md)**: Scaling patterns, database sharding, CAP/PACELC theorems, and distributed caching.
- **[Performance Optimization](./cheatsheets/Performance_Optimization.md)**: Core Web Vitals diagnostic breakdown, image/font optimizations, and rendering patterns.
- **[Design Patterns](./Prep/01-LLD/04-Design-Patterns.md)**: Gang of Four design patterns, structural layouts, and object-oriented architectures.
- **[Browser, Build & Networking](./cheatsheets/Browser_Build_Networking.md)**: Module compilation, bundlers, tree-shaking, HTTP headers, and browser render pipelines.
- **[Machine Coding Preparation](./cheatsheets/machine_code.md)**: Guidelines, patterns, and templates for machine coding round success.
- **[Interviewer Reference Guide](./cheatsheets/Interviewer_Reference.md)**: High-level reference sheets and conceptual checks.

### 9. [Web Fundamentals](./Web/web.md) & [Backend Fundamentals](./cheatsheets/Backend_System_Design_Fundamentals.md)

Exhaustive documentation on the building blocks of the web and backend systems:

- **Protocols & Headers:** [HTTP Headers & Status Codes](./cheatsheets/Headers.md) and [Web Protocols & CRP Flow](./Web/web.md).
- **Backend Architecture:** [Backend & System Design Fundamentals](./cheatsheets/Backend_System_Design_Fundamentals.md) and [Scalability Blueprint](./cheatsheets/Scalability.md).
- **Developer Workflows:** [Git Internals](./cheatsheets/Git.md), [Terminal Mastery](./cheatsheets/terminal.md), and [Tech Acronyms](./cheatsheets/tech-acronyms.md).

### 10. [Frontend Design Problems, HLD & LLD Studio](./DesignProblems/README.md)

A comprehensive laboratory and studio combining High-Level Architecture ([HLD.md](./DesignProblems/HLD.md)) and Low-Level Design principles ([LLD.md](./DesignProblems/LLD.md)) with interactive, runnable React & TypeScript machine coding problem implementations:

```bash
cd DesignProblems
pnpm install       # Install dependencies (CAS hard links, 3x faster)
pnpm dev           # Start interactive studio on http://localhost:5173
pnpm check:all     # All-in-one verification (typecheck + lint + format + test)
pnpm build         # Production TypeScript compilation & Vite build
```

- **Interactive Problem Studio:** Multi-problem runner with a pluggable architecture (`src/problems/_template`) to scaffold and implement any machine coding problem in minutes.
- **Production Infinite Scroll:** Dual-implementation comparing `IntersectionObserver` sentinel observation vs. window scroll calculations with overfetch guards and deduplication.
- **Architecture Decision Records (ADRs):** Formal system design proposals in [`adr/`](./DesignProblems/adr/README.md) including Hotstar Clickstream Aggregator.
- **Core Elements:** Distinguishing Elements, Components, Documents, and Composition mechanisms.
- **SOLID & GoF Design Patterns:** Creational, Structural, and Behavioral patterns with real-world scenarios.
- **Advanced Concurrency & DDD:** Thread-safe architectures, object pooling, and domain boundary isolation.
- **High-Performance Primitives:** Lock-free structures (CAS), CPU cache lines, custom DSL engines, and LLD governance.

### 11. [Web Accessibility (a11y) & WCAG Architecture](./Accessibility/README.md)

Comprehensive enterprise guide for building 100% accessible, WCAG 2.1/2.2 AA compliant applications:

- **10 Core Pillars:** Taxonomy mindmap, Microsoft Inclusive Design Model (Permanent, Temporary, Situational), and Assistive Tech deep-dives.
- **[Keyboard Accessibility](./Accessibility/KeyboardAccessibility.md):** Complete event pipelines, `tabindex` decision engines, focus trapping hooks (`useFocusTrap`), Roving `tabindex` vs virtual focus (`aria-activedescendant`), and Playwright E2E suites.
- **[Focus Management](./Accessibility/FocusManagement.md):** LIFO Focus History stack, SPA client-side route announcers, and native `inert` isolation.
- **[Color Contrast & Themes](./Accessibility/ColorContrast.md):** WCAG formulas, APCA (WCAG 3.0), Forced Colors mode, and Color Vision Deficiencies.
- **[Screen Readers & AccTree](./Accessibility/ScreenReader.md):** AccTree compilation pipeline, NVDA/VoiceOver/JAWS/TalkBack heuristics, and live region queues.
- **[WCAG Interview Grill](./Accessibility/WCAG_Accessibility.md):** 770+ line spec and Staff-level scenario grill.
- **[Interactive HTML Demos](./Accessibility/demos/index.html):** 9 standalone, zero-dependency browser testbeds with real-time HUDs for testing keyboard traps, live regions, and contrast.

### 12. [ESLint & Automated Quality Suite](./cheatsheets/eslint/README.md)

Modular, production-ready linting and test-runner automation architecture:

- **[01. a11y Strict Mode](./cheatsheets/eslint/01-a11y-strict.md):** Non-negotiable WCAG error rules and standard AI code pitfalls.
- **[02. TypeScript Type-Checked](./cheatsheets/eslint/02-typescript-typechecked.md):** Type-aware linting (`projectService: true`), unhandled promise catches, zero-`any` rules.
- **[03. React & Compiler](./cheatsheets/eslint/03-react-hooks-compiler.md):** React 19 compiler rules, hooks dependency integrity, reconciliation key safety.
- **[04. Storybook a11y Pipeline](./cheatsheets/eslint/04-storybook-a11y-automation.md):** Storybook + Axe Test-Runner automated CI pipeline (`a11yParams.json`, `a11y-report.mjs`).
- **[09. Production Configs](./cheatsheets/eslint/09-production-configs.md):** Copy-paste Modern Flat Config (`eslint.config.mjs`) & Legacy (`.eslintrc.json`).

### 13. [Categorized Cheatsheets & Master Reference](./cheatsheets/README.md)

Quick-lookup architectural cheat sheets spanning Database Selection, Payment Systems (Cards, UPI, Gateways, MoR), React Internals (`01`–`06`), Modern CSS (`css/index.md` & `evolutionCSS.md`), WASM & Web SDKs, and Performance Optimization.

### 14. [Testing & Quality Engineering Architecture](./Testing/README.md)

An end-to-end guide to modern software quality engineering, frontend testing, test automation, and interview mastery:

- **[Master Hub & Quality Gates](./Testing/README.md):** 16-Dimension Master Testing Matrix, Testing Pyramid vs Testing Trophy vs Diamond, Top 10 Anti-Patterns, and CI/CD Quality Gates.
- **[Unit Testing Architecture](./Testing/Unit_Testing.md):** Pure functions, math, data transformers, custom hooks (`renderHook`), deterministic fake timers (`fakeTimers`), and AAA pattern.
- **[Component & DOM Testing](./Testing/Component_Testing.md):** RTL query hierarchy (`getByRole` $\to$ `getByTestId`), why `data-testid` is the last resort, `act()` mechanics, and `waitFor()` vs `findBy*`.
- **[Integration Testing & MSW](./Testing/Integration_Testing.md):** State flow integration with React Query/Redux, Mock Service Worker (MSW 2.0), and fault injection (500 errors, latency).
- **[End-to-End (E2E) Automation](./Testing/E2E_Testing.md):** Playwright vs Cypress vs Selenium, Page Object Model (POM), Auth state reuse (`storageState.json`), and auto-waiting.
- **[TDD & BDD Methodologies](./Testing/TDD_BDD.md):** Test-Driven Development (Red-Green-Refactor), Chicago vs London schools, and step-by-step Task Queue live walkthrough.
- **[A/B Testing & Experimentation](./Testing/AB_Testing.md):** Client vs Edge vs Server bucketing, deterministic hashing (`CRC32`), FOOC flicker elimination, and exposure telemetry.
- **[Visual Regression & Snapshots](./Testing/Visual_Regression_Testing.md):** DOM vs Pixel diffing, Playwright `toHaveScreenshot`, Dockerized font consistency, Percy, and Chromatic.
- **[Performance & Load Testing](./Testing/Performance_Load_Testing.md):** Core Web Vitals CI assertions (Lighthouse CI), API stress testing with k6 (VUs, p95/p99), and memory leak detection.
- **[Accessibility (a11y) Testing](./Testing/Accessibility_Testing.md):** Automated Axe (`jest-axe`, `@axe-core/playwright`), 35% automated detection limit, and manual keyboard focus traps.
- **[Security & Vulnerability Testing](./Testing/Security_Testing.md):** SAST vs DAST pipelines, `npm audit`/Snyk SCA, OWASP ZAP dynamic scanning, and CSP header assertions.
- **[Cross-Browser & Responsive](./Testing/Cross_Browser_Testing.md):** Blink vs WebKit vs Gecko engines, Playwright multi-engine matrix, and local emulation vs device clouds.
- **[Localization (i18n) Testing](./Testing/Localization_Testing.md):** Pseudo-localization text expansion ($+30\%-50\%$), Right-to-Left (RTL) mirroring, and `Intl` formatting.
- **[Contract & Mutation Testing](./Testing/Contract_Mutation_Testing.md):** Consumer-Driven Contracts (Pact) across microservices and Mutation Testing with Stryker Mutator.
- **[Mocking Strategy & Lifecycle](./Testing/Mocking_Strategy.md):** Test Doubles taxonomy (Dummies, Stubs, Spies, Mocks, Fakes, MSW) and `mockClear` vs `mockReset` vs `mockRestore`.
- **[Assertions & Expect API Mastery](./Testing/Assertions_Expect_API.md):** Jest/Vitest expect engine, `toBe` vs `toEqual` vs `toStrictEqual`, asymmetric matchers, soft assertions (`expect.soft`), `expect.poll`, and custom matchers.
- **[Scheduled Automation & SES Engine](./Testing/Scheduled_Automation_SES.md):** 24/7 synthetic browser health checks, step-by-step timers (`performance.now()`), failure screenshots, daily 08:00 AM Amazon SES reports.
- **[Autonomous QA (Zero Org Repo Access)](./Testing/Autonomous_QA_Zero_Access_Guide.md):** Complete guide for QA with no org repo/CI access. Free personal GitHub Actions engine, Daily 08:00 AM Cron + 1-Click Release Verification dropdowns, Linear Webhooks.
- **[Enterprise QA & Integrated CI/CD](./Testing/Enterprise_QA_Integrated_CI_CD.md):** Monorepo vs dedicated QA repo setup, PR Quality Gates, 4x Playwright matrix sharding, PR preview ephemeral testing, Bitbucket Pipelines, and Slack alerting gates.
- **[Testing Master Interview Bank](./Testing/Testing_QA.md):** 29+ Staff/Senior level interview questions, live coding suites (`debounce`, `throttle`, custom hooks), A/B testing engine, and E2E checkout scenarios.

---

## 🛠️ Quick Start & Local Development

This repository contains both theoretical documentation and an interactive, real-time **Frontend Machine Coding & LLD Studio** under the `DesignProblems/` directory.

To run the interactive laboratory and feature showcase locally:

1. **Prerequisites:** Make sure you have [Node.js](https://nodejs.org/) (v18+) and [pnpm](https://pnpm.io/) (`corepack enable pnpm` or `npm install -g pnpm`) installed.
2. **Navigate to the DesignProblems project folder:**
   ```bash
   cd DesignProblems
   ```
3. **Install dependencies:**
   ```bash
   pnpm install
   ```
4. **Start the local development server:**
   ```bash
   pnpm dev
   ```
5. **Open your browser:** Visit `http://localhost:5173` to interact with the problem implementations!

### Development Scripts (`DesignProblems/`):

- `pnpm dev` - Start local development server (Vite-powered showcase app on `http://localhost:5173`).
- `pnpm lint` - Run ESLint checks across the codebase (`pnpm lint:fix` to auto-fix).
- `pnpm typecheck` - Run TypeScript compiler checks (`tsc --noEmit`).
- `pnpm format:check` - Check code formatting with Prettier (`pnpm format` to auto-format).
- `pnpm test` - Run automated unit and logic test suites (`node test-logic.mjs`).
- `pnpm check:all` - All-in-one quality verification pipeline (`typecheck` + `lint` + `format:check` + `test`).
- `pnpm build` - Compile production-ready TypeScript bundles with Vite.

---

## 🤝 Contributing

We welcome contributions from the community! Whether you are fixing bugs, improving documentation, adding new design patterns, or introducing new interactive modules, please check out our [CONTRIBUTING.md](./CONTRIBUTING.md) guide to get started.

---

## 🔗 Useful Resources

- **Design Patterns:** [kumaratul60/design-patterns](https://github.com/kumaratul60/design-patterns)
- **React Web Development:** [kumaratul60/web-dev/Notes](https://github.com/kumaratul60/web-dev/tree/main/Notes)
- **JavaScript in Depth:** [kumaratul60/javascript-interview](https://github.com/kumaratul60/javascript-interview)
- **System Design:** [kumaratul60/System-Design](https://github.com/kumaratul60/System-Design)
- **Online JavaScript Editor:** [Runlet Practice Environment](https://runlet.vercel.app)
- **Frontend-Lab:** [Practice Machine Coding Questions](https://fe-battle.vercel.app)
- **React Playground:** [Practice pure React JS, HTML, and CSS (write component tests without libraries)](https://fe-battle.vercel.app/interview/playground)
- **Web Accessibility Course:** [web.dev / Learn Accessibility](https://web.dev/learn/accessibility)
- **Jest `expect` API:** [Jest Expect Documentation](https://jestjs.io/docs/expect)
- **Vitest `expect` API:** [Vitest Expect API Guide](https://vitest.dev/api/expect.html)
- **Cypress Testing Library:** [Testing Library for Cypress](https://testing-library.com/docs/cypress-testing-library/intro/)
