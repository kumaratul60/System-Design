# React Fiber Lanes & Execution Model (Navigation Hub)

> **Note:** This large document was split into focused, scannable modules for readability. Start from **[index.md](index.md)** or jump directly to the module you need:

| Module                                                                                               | Topics Covered                                                                                                      |
| :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| **[01. Fiber, Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)**                                | Double buffering, `requestUpdateLane`, `getNextLanes`, `startTransition`, `flushSync`, `MessageChannel`, starvation |
| **[02. Hooks, State & Refs](02_Hooks_State_and_Refs_Internals.md)**                                  | `useEffect` vs `useLayoutEffect`, `rAF` vs `setTimeout` vs microtasks, `useRef`, `useSyncExternalStore`             |
| **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | Mounting/Updating/Unmounting, Parent-Child order, `createPortal`, Context & prop drilling, Error Boundaries         |
| **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)**                         | Suspense `suspendedLanes`/`pingedLanes`, Selective Hydration, RSC Flight                                            |
| **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)**                       | 6-layer diagnostics, DevTools profiling, Master Cheat Matrix                                                        |
