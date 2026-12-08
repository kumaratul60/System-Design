# React Deep Dive: Advanced Concurrency, Hooks & React 19 (Navigation Hub)

> **Note:** This large document was split into focused, scannable modules for readability. Start from **[index.md](index.md)** or jump directly to the module you need:

| Module                                                                         | Topics Covered                                                                                               |
| :----------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| **[01. Fiber, Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)**          | Concurrent Transitions (`startTransition`, `useTransition`, `useDeferredValue`), Lanes bitmasks, `flushSync` |
| **[02. Hooks, State & Refs](02_Hooks_State_and_Refs_Internals.md)**            | `memoizedState` hook linked list, `useState` / `useReducer` queues, eager bailout, `useEffect` pitfalls      |
| **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)**   | React 19 `use()`, `useActionState`, `useOptimistic` rollback engine, React Compiler, Selective Hydration     |
| **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)** | `<Profiler>`, INP/LCP/CLS telemetry, 6-layer performance triage                                              |
