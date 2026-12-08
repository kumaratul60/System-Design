# 01. Fiber Architecture, Lanes & Concurrent Scheduling

> **Navigation:** **[Index](index.md)** | **[01. Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)** | **[02. Hooks & State](02_Hooks_State_and_Refs_Internals.md)** | **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | **[04. Reconciliation & JSX](04_Reconciliation_Keys_and_JSX_Under_The_Hood.md)** | **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)** | **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)**

---

## 1. Fiber Architecture & Double Buffering

| Question                        | Answer                                                                                                                                                                                    |
| :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What is Fiber?**              | A mutable JS object representing a component instance, its state/hooks, DOM pointer, and priority lane bitmasks.                                                                          |
| **Why is it needed?**           | React 15's recursive stack did not pause mid-render. Fiber turns rendering into an interruptible linked-tree traversal (`child`, `sibling`, `return`).                                    |
| **What is the internal magic?** | **Double Buffering & $O(1)$ Bailouts:** React keeps `current` and `workInProgress` trees. During `beginWork`, if `oldProps === newProps` and `childLanes` is empty, React bails out in $O(1)$ time. At commit, `root.current = workInProgress` swaps atomically. |
| **Commit Sub-Phases**           | 1. **Before Mutation** (`getSnapshotBeforeUpdate`) -> 2. **Mutation** (Deletions -> Placements -> Updates) -> 3. **Layout** (`useLayoutEffect`, `ref.current` assignment).               |
| **Edge cases**                  | If a higher-priority lane interrupts an in-progress `workInProgress` tree, `prepareFreshStack()` discards the partial WIP tree and restarts from root. It reuses memoized fibers.        |

```mermaid
flowchart LR
    SetState["setState() / Dispatch"] --> ReqLane["requestUpdateLane()"]
    ReqLane --> Bubble["Bubble childLanes up to FiberRoot"]
    Bubble --> Sched["Scheduler (5 ms slices)"]
    Sched --> Begin["beginWork() - Top-Down"]
    Begin --> Complete["completeWork() - Bottom-Up"]
    Complete --> Swap["Commit: root.current = workInProgress"]
```

---

## 2. How Lanes Decide Priority (`requestUpdateLane` & `getNextLanes`)

| Question                           | Answer                                                                                                                                                                                                                                            |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **What is a Lane?**                | A 31-bit bitmask priority bucket (`0b0001` beats `0b0100`).                                                                                                                                                                                       |
| **Why is it needed?**              | Replaces rigid FIFO queues and single expiration numbers so React can group, merge, or preempt updates by urgency in $O(1)$ bitwise math.                                                                                                         |
| **How does React pick a lane?**    | `requestUpdateLane(fiber)` checks `flushSync` -> `SyncLane`, `requestCurrentTransition()` -> `TransitionLane`, else DOM event priority.                                                                                                           |
| **How does React pick next work?** | `getNextLanes(root, wipLanes)` filters out `suspendedLanes` (unless `pingedLanes`), isolates the highest bit via `lanes & -lanes`, and merges `entangledLanes`.                                                                                   |
| **Edge cases**                     | **Starvation:** Continuous `InputContinuousLane` typing can starve `TransitionLanes`. `markStarvedLanesAsExpired` moves overdue lanes into `expiredLanes`, and `performConcurrentWorkOnRoot` disables time-slicing so they flush synchronously. |

```mermaid
flowchart TD
    SetState["setState() Called"] --> CheckSync{"Is flushSync() active?"}
    CheckSync -->|Yes| SyncLane["SyncLane (syncQueue + Microtask)"]
    CheckSync -->|No| CheckTrans{"Is requestCurrentTransition() active?"}
    CheckTrans -->|Yes| TransLane["claimNextTransitionLane() (16 rotating bits)"]
    CheckTrans -->|No| EventPrio["getCurrentUpdatePriority()"]

    EventPrio -->|click, keydown| SyncLane
    EventPrio -->|mousemove, scroll| ContLane["InputContinuousLane (250 ms)"]
    EventPrio -->|fetch, setTimeout| DefLane["DefaultLane (5000 ms)"]

    ContLane & DefLane & TransLane --> Root["FiberRoot.pendingLanes"]
    Root --> Next["getNextLanes(): lanes & -lanes + entangledLanes"]
```

### Lane-to-Scheduler Priority Mapping

| React Lane                | Trigger Source                                               | Flush / Scheduler Mechanism                         | Time-Sliced (5 ms)?               |
| :------------------------ | :----------------------------------------------------------- | :-------------------------------------------------- | :-------------------------------- |
| **`SyncLane`**            | `flushSync()`, `onClick`, `onKeyDown`                        | `syncQueue` + Microtask (bypasses `MessageChannel`) | **No** (Flushes before paint)     |
| **`InputContinuousLane`** | `onMouseMove`, `onScroll`, `onDrag`                          | `UserBlockingPriority` (250 ms timeout)             | **Yes**                           |
| **`DefaultLane`**         | `fetch().then()`, `setTimeout()`                             | `NormalPriority` (5000 ms timeout)                  | **Yes**                           |
| **`TransitionLanes`**     | `startTransition()`, `useTransition()`, `useDeferredValue()` | `NormalPriority` (5000 ms timeout)                  | **Yes** (Preempted by `SyncLane`) |
| **`IdleLane`**            | Low-priority background work                                 | `IdlePriority` (runs after higher tasks)            | **Yes**                           |

---

## 3. `startTransition`, `useDeferredValue` & `flushSync`

| API                         | What It Does                                                      | Internal Magic                                                                                                                           | Edge Cases & Pitfalls                                                                                                                                                      |
| :-------------------------- | :---------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`startTransition(fn)`**   | Marks updates inside `fn` as non-urgent `TransitionLanes`.        | `useTransition` fires a `SyncLane` update for `isPending = true`, then a `TransitionLane` update for the heavy UI + `isPending = false`. | **Do not wrap controlled text inputs** in `startTransition` — typing will lag. Keep input state urgent (`SyncLane`) and transition the filtered list.                      |
| **`useDeferredValue(val)`** | Returns a lagging copy of `val` updated on a `TransitionLane`.    | During urgent renders, it returns the previous value. It spawns a background `TransitionLane` render for the new value.                  | Wrap the heavy child in `React.memo` so it bails out during the urgent parent render.                                                                                      |
| **`flushSync(fn)`**         | Forces updates in `fn` to render and commit to DOM synchronously. | Sets sync execution context and runs `flushSyncCallbacks()` before returning.                                                            | **Kills batching and time-slicing.** Calling it inside render logs a warning. Use only for immediate DOM reads (for example, scrolling to a new item).                     |

### Concurrent Interruption Sequence (`TransitionLane` vs `SyncLane`)

```mermaid
sequenceDiagram
    autonumber
    actor User as User
    participant DOM as DOM Event
    participant Reconciler as React Reconciler
    participant Sched as Scheduler (MessageChannel)

    User->>DOM: startTransition(() => setFilter(q))
    DOM->>Reconciler: requestUpdateLane() -> TransitionLane
    Reconciler->>Sched: Schedule NormalPriority (5 ms slices)
    Sched->>Reconciler: Render 40% of Heavy List
    Sched-->>Reconciler: shouldYield() returns true (5 ms budget used)
    Reconciler->>Sched: Yield to Browser Main Thread

    User->>DOM: Types character in Input (or flushSync)
    DOM->>Reconciler: requestUpdateLane() -> SyncLane
    Reconciler->>Reconciler: prepareFreshStack() discards Transition WIP Tree
    Reconciler->>Reconciler: Render and Commit SyncLane Input Immediately
    Reconciler->>Sched: Reschedule TransitionLane from Root
    Sched->>Reconciler: Restart & Commit Heavy List (reuses memoized fibers)
```

---

## 4. Scheduler & `MessageChannel` Time-Slicing

| Question                                                     | Answer                                                                                                                                                                                                       |
| :----------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Why `MessageChannel` instead of `setTimeout(fn, 0)`?**     | HTML5 clamps nested `setTimeout(..., 0)` to **>= 4 ms** per iteration. Across 10 slices, that wastes 40 ms. `MessageChannel.postMessage` schedules a macro-task with **0 ms clamping**.                      |
| **How does `shouldYield()` work?**                           | Checks `performance.now() - startTime >= 5` (default 5 ms frame slice) or `navigator.scheduling.isInputPending()`. If true, React yields control back to the browser so paint and input events run smoothly. |
| **What is the difference between Microtask and Macro-task?** | Microtasks (`Promise.then`, `queueMicrotask`) drain **before** browser paint and can starve rendering if looped. `MessageChannel` is a macro-task that yields between frames.                                |
