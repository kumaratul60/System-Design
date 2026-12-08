# 06. Performance Diagnostics, Telemetry & Staff Cheat Matrix

> **Navigation:** **[Index](index.md)** | **[01. Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)** | **[02. Hooks & State](02_Hooks_State_and_Refs_Internals.md)** | **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | **[04. Reconciliation & JSX](04_Reconciliation_Keys_and_JSX_Under_The_Hood.md)** | **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)** | **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)**

---

## 1. The 6-Layer Performance Diagnostic Model

When a React app feels slow, isolate which layer is blocking the frame budget (**16.6 ms at 60 Hz**).

```mermaid
flowchart TD
    Slow["UI Slow / Jank Reported"] --> CheckNet{"1. Network / RSC<br/>Waterfalls?"}
    CheckNet -->|Yes| FixNet["Preload / Parallelize / Streaming SSR"]
    CheckNet -->|No| CheckSched{"2. Long Tasks > 50 ms<br/>in Main Thread?"}
    CheckSched -->|Yes| FixSched["Move heavy state to startTransition / Web Worker"]
    CheckSched -->|No| CheckRec{"4. Excessive Re-renders<br/>in React Profiler?"}
    CheckRec -->|Yes| FixRec["Split Context / React.memo / Virtualize Lists"]
    CheckRec -->|No| CheckCommit{"5. Frame Drops in<br/>useLayoutEffect?"}
    CheckCommit -->|Yes| FixCommit["Move non-layout work to useEffect"]
    CheckCommit -->|No| CheckDOM{"6. Forced Reflow /<br/>Layout Thrashing?"}
    CheckDOM -->|Yes| FixDOM["Batch DOM reads before writes / CSS transform"]
```

| Layer                       | Symptom in DevTools                   | Root Cause                                         | Fix                                                                  |
| :-------------------------- | :------------------------------------ | :------------------------------------------------- | :------------------------------------------------------------------- |
| **1. Network / RSC**        | Blank screen or waterfall bars        | Sequential `useEffect` fetches                     | Parallelize queries, prefetch routes, use Streaming SSR              |
| **2. JS Engine**            | Solid red Long Task (> 50 ms)         | Heavy sync JSON parse or loop                      | Offload to Web Worker or chunk via `startTransition`                 |
| **3. Scheduler / Lanes**    | Input typing lags during filter       | Urgent input shares `SyncLane` with heavy list     | Separate `input` state (`SyncLane`) from `list` (`TransitionLane`)   |
| **4. Reconciler**           | Hundreds of unnecessary Fiber renders | Inline Context `value={{}}` or unstable props      | Memoize Context `value`, split providers, use `useSyncExternalStore` |
| **5. Commit / Effects**     | Frame drops before paint              | Heavy work in `useLayoutEffect`                    | Move non-layout side effects to `useEffect`                          |
| **6. Browser Layout/Paint** | Purple "Layout" spikes                | Reading `offsetHeight` in a write loop (thrashing) | Batch reads first, animate only `transform` / `opacity`              |

---

## 2. Telemetry & Production Monitoring

| Tool / Metric                       | What It Measures                                                                                | Key Thresholds & Best Practices                                                                                |
| :---------------------------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------- |
| **`<React.Profiler>`**              | `actualDuration` (render + commit time) and `baseDuration` (unmemoized worst-case)              | Sample 1%–5% in production. If overhead matters, strip it or gate it behind feature flags.                     |
| **INP (Interaction to Next Paint)** | Full latency from user click/tap to next visual paint (input delay + processing + presentation) | **Good: <= 200 ms**. Poor INP usually means `SyncLane` Long Tasks or heavy `useLayoutEffect`.                  |
| **LCP / CLS**                       | Largest Contentful Paint / Cumulative Layout Shift                                              | **LCP <= 2.5 s**, **CLS <= 0.1**. Use `useLayoutEffect` for tooltip positioning and explicit image dimensions. |
| **Error Telemetry**                 | Uncaught render errors (`componentDidCatch`) + async rejections (`window.onunhandledrejection`) | Attach component stack + release version in Sentry/LogRocket.                                                  |

---

## 3. Master Staff-Level Cheat Matrix

| Problem / Requirement                             | Use This Pattern                                 | Why (Internal Mechanism)                                                                    |
| :------------------------------------------------ | :----------------------------------------------- | :------------------------------------------------------------------------------------------ |
| **Typing lags while filtering 10K rows**          | `useTransition` or `useDeferredValue`            | It schedules the heavy list on `TransitionLane` (5 ms slices) and keeps input on `SyncLane`. |
| **Need immediate DOM height after state change**  | `flushSync` or `useLayoutEffect`                 | `flushSync` forces a sync DOM commit. `useLayoutEffect` reads DOM before browser paint.     |
| **Modal clipped by parent `overflow: hidden`**    | `createPortal`                                   | Mounts DOM node in `document.body` while preserving Fiber Context and event bubbling.       |
| **Inline Context value re-renders memoized tree** | `useMemo` + split State/Dispatch Contexts        | Prevents `!Object.is` trigger from walking `fiber.dependencies` and bypassing `React.memo`. |
| **External store tears during concurrent render** | `useSyncExternalStore`                           | Verifies snapshot consistency and falls back to sync render if store mutates mid-slice.     |
| **Third-party widget crashes checkout page**      | Granular Class `<ErrorBoundary>`                 | Catches render/lifecycle errors in `getDerivedStateFromError` and isolates fallback UI.     |
| **Flex/Grid child grows instead of scrolling**    | `min-h-0` + `overflow-y-auto overscroll-contain` | Overrides default `min-height: auto` and traps scroll delta inside the panel.               |
