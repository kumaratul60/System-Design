# 02. Hooks, State, Refs & Effect Timing Internals

> **Navigation:** **[Index](index.md)** | **[01. Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)** | **[02. Hooks & State](02_Hooks_State_and_Refs_Internals.md)** | **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | **[04. Reconciliation & JSX](04_Reconciliation_Keys_and_JSX_Under_The_Hood.md)** | **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)** | **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)**

---

## 1. How Hooks Work Internally (`memoizedState` Linked List)

| Question                                         | Answer                                                                                                                                                                   |
| :----------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What is a Hook internally?**                   | A node in a **singly-linked list** stored on `fiber.memoizedState`, pointing to the next hook via `.next`.                                                               |
| **Why can hooks never be called conditionally?** | React has **no hook names** at runtime — it matches hooks strictly by **call order index**. An `if` statement shifts `.next` pointers and corrupts state across renders. |
| **How does React separate mount vs update?**     | `ReactCurrentDispatcher` swaps `HooksDispatcherOnMount` (creates hook nodes) with `HooksDispatcherOnUpdate` (walks existing `.next` nodes).                              |

```mermaid
flowchart LR
    Fiber["Fiber.memoizedState"] --> H1["Hook 1: useState(0)<br/>next ->"]
    H1 --> H2["Hook 2: useRef(null)<br/>next ->"]
    H2 --> H3["Hook 3: useEffect(fn)<br/>next -> null"]
```

---

## 2. `useState`, `useReducer`, Batching & Eager Bailout

| Concept                            | What & Why                                                                          | Internal Magic                                                                                                                                | Edge Cases & Pitfalls                                                                                                                                                                        |
| :--------------------------------- | :---------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`useState` vs `useReducer`**     | `useState` is built on top of `useReducer` using `basicStateReducer`.               | Updates append to a circular linked list (`queue.pending`) processed on the next render.                                                      | **Object.is Bailout:** If `Object.is(nextState, prevState)` is `true`, React skips re-rendering children. Mutating an object/array in place keeps the same reference and fails to re-render. |
| **Eager State Bailout**            | Avoids scheduling a render when `setState(sameValue)` is called.                    | If the Fiber has no pending work (`lanes === NoLanes`), React computes `nextState` immediately. If `Object.is` matches, it aborts scheduling. | Only works when the queue is empty (`NoLanes`).                                                                                                                                              |
| **Automatic Batching (React 18+)** | Groups multiple `setState` calls into one render pass.                              | React 18 batches updates inside `setTimeout`, Promises, and native event listeners — not only React synthetic events.                         | **Stale Update Trap:** `setCount(count + 1)` twice adds `1` total. Use functional updates `setCount(c => c + 1)` to add `2`.                                                                 |
| **Strict Mode Double-Call**        | Calls component bodies, state updaters, and `useEffect` setup+cleanup twice in dev. | Intentionally exposes impure renders and missing `useEffect` cleanups.                                                                        | Never runs in production builds.                                                                                                                                                             |

---

## 3. `useRef` & `useSyncExternalStore`

| Hook                       | What It Solves                                                                                       | Internal Magic                                                                                                                                                       | Edge Cases & Pitfalls                                                                                                                                                                                                     |
| :------------------------- | :--------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`useRef(init)`**         | Stores a mutable `.current` value or DOM reference across renders **without** triggering re-renders. | Allocates `{ current: init }` once on mount in `hook.memoizedState` and returns the exact same object reference every render.                                        | **Do not read or write `ref.current` during render.** In React 19, `ref` is passed as a standard prop without `forwardRef`.                                                         |
| **Callback Refs**          | Runs custom setup or cleanup when a DOM node mounts or unmounts.                                     | React invokes `ref(node)` during the Commit Layout phase. On unmount, React calls `ref(null)` (or runs the returned cleanup function in React 19).                 | Always memoize or return a cleanup function in React 19 to avoid re-running on every render.                                                                                         |
| **`useSyncExternalStore`** | Prevents **visual tearing** when reading external stores (Redux, Zustand) during concurrent renders. | Takes `subscribe` and `getSnapshot`. During render, if the external store mutates mid-slice, React detects the snapshot mismatch and forces a synchronous re-render. | When data does not change, `getSnapshot` **must return a cached reference**. Returning a new `{}` every call causes an infinite loop.                                               |

---

## 4. `useEffect` vs `useLayoutEffect` vs `useInsertionEffect`

```mermaid
sequenceDiagram
    autonumber
    participant React as React Commit Phase
    participant DOM as Browser DOM
    participant Paint as Browser Paint

    React->>DOM: 1. useInsertionEffect (Before DOM mutations - CSS-in-JS)
    React->>DOM: 2. commitMutationEffects (Apply DOM Changes)
    React->>DOM: 3. useLayoutEffect runs SYNCHRONOUSLY (Blocks Paint)
    opt If useLayoutEffect calls setState()
        React->>DOM: Re-render & Mutate DOM Before Paint (Zero Flicker)
    end
    DOM->>Paint: 4. Browser Paints Final Frame to Screen
    Paint-->>React: 5. useEffect runs ASYNCHRONOUSLY via MessageChannel
```

| Hook                     | Execution Timing                            | Use It When                                                                | Real-World Example                                        |
| :----------------------- | :------------------------------------------ | :------------------------------------------------------------------------- | :-------------------------------------------------------- |
| **`useInsertionEffect`** | **Before** DOM mutations                    | Injecting dynamic `<style>` tags (CSS-in-JS libraries)                     | Styled-components / Emotion injecting rules before layout |
| **`useLayoutEffect`**    | After DOM mutation, **before** paint (Sync) | Measuring DOM (`getBoundingClientRect()`) or fixing layout without flicker | Positioning a tooltip above/below an anchor button        |
| **`useEffect`**          | **After** browser paint (Async)             | Side effects that do not affect initial pixel layout                       | API fetching (`AbortController`), WebSockets, analytics   |

---

## 5. `useEffect` Pitfalls: Infinite Loops & Stale Closures

| Pitfall           | Root Cause                                                                                                                                                                        | How to Fix                                                                                                                                                                                 |
| :---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Infinite Loop** | 1. Missing dependency array (`useEffect(fn)` runs every render).<br/>2. Updating a dependency inside the effect.<br/>3. Unstable object/array/function in `[deps]` (`{} !== {}`). | Always pass a dependency array. Move static objects outside the component or memoize with `useMemo` / `useCallback`.                                                                       |
| **Stale Closure** | Effect captures old state/props from an older render because variables were omitted from `[deps]`.                                                                                | 1. Use **functional updates** (`setCount(c => c + 1)`).<br/>2. Add the variable to `[deps]` so cleanup + re-subscribe run.<br/>3. Store latest value in `useRef` (`latest.current = val`). |

```tsx
// Fix Stale Closure without resetting an interval timer
const latestCount = useRef(count);
latestCount.current = count;
useEffect(() => {
  const id = setInterval(() => logCount(latestCount.current), 1000);
  return () => clearInterval(id);
}, []);
```

---

## 6. Browser & React Timing APIs (`rAF` vs `setTimeout` vs Microtask)

```mermaid
flowchart TD
    Need{"What are you waiting for?"} -->|Before next paint - measure or focus| CheckReact{"Inside React render<br/>needing zero flicker?"}
    CheckReact -->|Yes| LayoutEff["useLayoutEffect (Sync before paint)"]
    CheckReact -->|No - next frame animation or focus| RAF["requestAnimationFrame (16 ms at 60 Hz)"]
    Need -->|Right after current JS call stack| Micro["queueMicrotask / Promise.then"]
    Need -->|Real wall-clock delay or debounce| Timer["setTimeout (4 ms min when nested)"]
    Need -->|Side effects after user sees UI| Effect["useEffect (Async after paint)"]
```

> [!WARNING]
> **Two Timing Cautions:**
>
> 1. **`requestAnimationFrame` pauses in background tabs.** Never use `rAF` for critical work like autosave. Use `setTimeout` instead.
> 2. **Always cancel in effect cleanup** (`cancelAnimationFrame(id)` or `clearTimeout(id)`) so callbacks never run after unmount.
