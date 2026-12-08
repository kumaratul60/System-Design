# 05. Suspense, Streaming SSR, Hydration & React 19

> **Navigation:** **[Index](index.md)** | **[01. Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)** | **[02. Hooks & State](02_Hooks_State_and_Refs_Internals.md)** | **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | **[04. Reconciliation & JSX](04_Reconciliation_Keys_and_JSX_Under_The_Hood.md)** | **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)** | **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)**

---

## 1. Suspense Internals (`suspendedLanes` -> `pingedLanes`)

| Question                        | Answer                                                                                                                                                                                                                                                                                               |
| :------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What is Suspense?**           | A declarative boundary (`<Suspense fallback={<Spinner />}>`) that catches pending async work (lazy chunks or `use(promise)`).                                                                                                                                                                        |
| **What is the internal magic?** | When a child suspends, it throws a **Promise**. React unwinds the stack to the nearest `<Suspense>` boundary, marks the lane in `root.suspendedLanes`, renders the fallback, and attaches a `.then()` listener. When the Promise resolves, it marks `root.pingedLanes` and schedules a retry render. |
| **Edge cases**                  | **Waterfalls & Transitions:** Nesting `<Suspense>` around sequential fetches causes waterfalls. Wrapping a navigation `setState` in `startTransition` keeps the current UI visible instead of re-triggering an already-mounted `<Suspense>` fallback. Always wrap `<Suspense>` inside an `<ErrorBoundary>`. |

```mermaid
flowchart LR
    Render["Child Throws Promise"] --> Unwind["Unwind to Nearest Suspense Boundary"]
    Unwind --> Suspend["Mark Lane in suspendedLanes + Render Fallback"]
    Suspend --> Resolve["Promise Resolves (.then listener)"]
    Resolve --> Ping["Mark Lane in pingedLanes + Retry Render"]
```

---

## 2. Streaming SSR & Selective Hydration

| Question                         | Answer                                                                                                                                                                                                                                                 |
| :------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Why Streaming SSR?**           | Classic SSR blocks the whole page until the slowest API finishes. Streaming SSR (`renderToPipeableStream`) sends the shell HTML immediately and streams `<Suspense>` chunks as they resolve.                                                           |
| **What is Selective Hydration?** | React hydrates `<Suspense>` boundaries independently in small slices without blocking user clicks.                                                                                                                                                     |
| **What is the internal magic?**  | If a user clicks an **unhydrated** `<Suspense>` boundary, React catches the click, elevates that boundary's hydration lane to `SyncLane`, hydrates it **immediately**, and replays the user's click event.                                             |
| **Edge cases**                   | **Hydration Mismatch:** Rendering non-deterministic values (`Date.now()`, `Math.random()`, `window.innerWidth`) during initial render causes server HTML and client DOM to diverge. Defer client-only values to `useEffect` or `useSyncExternalStore`. |

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant Browser as Browser DOM (Static SSR HTML)
    participant React as React Hydrator

    React->>React: Hydrating Sidebar (Low Priority)
    User->>Browser: Clicks Unhydrated Comments Panel
    Browser->>React: Capture Click Event
    React->>React: Boost Comments Suspense Boundary to SyncLane
    React->>Browser: Hydrate Comments Panel Immediately
    React->>Browser: Replay User Click on Comments
```

---

## 3. React Server Components (RSC) & Flight Protocol

| Dimension                    | Traditional SSR                              | React Server Components (RSC)                                                                                                                                                       |
| :--------------------------- | :------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **JS Bundle Sent to Client** | Ships full component JS for hydration        | **Zero KB** of server component JS shipped                                                                                                                                          |
| **Direct Backend Access**    | Only in route loaders (`getServerSideProps`) | Direct `async/await` DB/FS queries inside components                                                                                                                                |
| **Output Format**            | Raw HTML string                              | **Flight Protocol** (compact serialized element stream)                                                                                                                             |
| **Edge cases**               | N/A                                          | Server Components cannot use `useState`, `useEffect`, or browser APIs. Client Components (`'use client'`) cannot import Server Components directly — pass them as `children` props. |

```mermaid
flowchart LR
    RSC["Server Component (DB Query)"] -->|Serializes| Flight["RSC Flight Payload"]
    Flight -->|SSR Generates| HTML["Initial HTML Stream"]
    Flight -->|Hydrates| Client["Client Component ('use client')"]
```

---

## 4. React 19: `use()`, Actions, `useOptimistic` & Compiler

| Feature                              | What & Why                                                                             | Internal Magic & Edge Cases                                                                                                                                                                                              |
| :----------------------------------- | :------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`use(resource)`**                  | Reads a Promise or Context **conditionally** inside `if` blocks or loops.              | Unlike `useContext` or other hooks, `use()` does not append to the `memoizedState` hook linked list. Promises passed to `use()` must be cached/memoized outside render to avoid infinite suspend loops.                  |
| **`useActionState` / Actions**       | Built-in async transition state (`[state, formAction, isPending]`) for form mutations. | Wraps async mutations in `startTransition`, automatically tracking pending state and progressive enhancement.                                                                                                            |
| **`useOptimistic(state, updateFn)`** | Shows instant optimistic UI while an async Server Action is in flight.                 | Creates a temporary optimistic branch during the active transition. When the transition settles (succeeds or fails), React **automatically discards** the optimistic state and reconciles against the real server state. |
| **React Compiler (Forget)**          | Build-time static analyzer that auto-memoizes components and hook dependencies.        | It eliminates manual `useMemo`, `useCallback`, and `React.memo` by compiling fine-grained reactive cache slots (`_c(n)`). It requires strict Rules of React purity.                     |
| **`<Activity mode="hidden">`**       | Preserves Fiber state and DOM nodes for hidden tabs without unmounting.                | Hides DOM nodes via `display: none !important`, cleans up effects, and defers renders until visible again.                                                                               |
