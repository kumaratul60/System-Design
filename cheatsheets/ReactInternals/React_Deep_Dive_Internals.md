# React Deep Dive: Core Engine & Architecture (Navigation Hub)

> **Note:** This large document was split into focused, scannable modules for readability. Start from **[index.md](index.md)** or jump directly to the module you need:

| Module                                                                                               | Topics Covered                                                                                            |
| :--------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| **[01. Fiber, Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)**                                | Stack -> Fiber, Double Buffering, `beginWork` / `completeWork`, `MessageChannel` time-slicing             |
| **[02. Hooks, State & Refs](02_Hooks_State_and_Refs_Internals.md)**                                  | `useRef`, `useSyncExternalStore`, `useState` batching, Strict Mode double-calls                           |
| **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | Context `React.memo` bypass, `createPortal`, Error Boundaries, Complete Lifecycle                         |
| **[04. Reconciliation, Keys & JSX](04_Reconciliation_Keys_and_JSX_Under_The_Hood.md)**               | $O(N)$ VDOM diffing, keys, JSX `$$typeof` XSS protection, event delegation, Hooks vs HOCs vs Render Props |
| **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)**                         | Suspense internals, Streaming SSR, React Server Components (RSC)                                          |
