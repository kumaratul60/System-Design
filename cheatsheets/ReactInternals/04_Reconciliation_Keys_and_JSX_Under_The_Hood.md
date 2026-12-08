# 04. Reconciliation, Keys, JSX & Event Delegation

> **Navigation:** **[Index](index.md)** | **[01. Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)** | **[02. Hooks & State](02_Hooks_State_and_Refs_Internals.md)** | **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | **[04. Reconciliation & JSX](04_Reconciliation_Keys_and_JSX_Under_The_Hood.md)** | **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)** | **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)**

---

## 1. $O(N)$ Virtual DOM Diffing & Reconciliation

| Question | Answer |
| :--- | :--- |
| **What is Reconciliation?** | React's algorithm for comparing the `current` Fiber tree against new React Elements to compute minimal DOM mutations. |
| **Why is it $O(N)$ instead of $O(N^3)$?** | React uses two heuristics. Different element types (`<div>` -> `<span>`) rebuild the entire subtree. Sibling lists use stable `key` props for matching. |
| **What is the internal magic?** | During `beginWork`, `reconcileChildFibers` tags Fibers with bitmask `flags` (`Placement`, `Update`, `ChildDeletion`). Only flagged Fibers execute DOM operations in the Commit Phase. |
| **Edge cases** | Never define a component _inside_ another component (`function Parent() { function Child() {} }`). `Child` gets a new function identity every render, which forces React to unmount and remount its DOM and state. |

```mermaid
flowchart TD
    Compare["Compare Old Fiber vs New Element"] --> TypeSame{"Same element.type?"}
    TypeSame -->|No| Rebuild["Unmount Old Subtree + Mount New DOM (Lost State)"]
    TypeSame -->|Yes| KeySame{"Same key?"}
    KeySame -->|No| Reorder["Match via Map by Key (Placement / Deletion)"]
    KeySame -->|Yes| Reuse["Reuse Fiber Instance + Patch Changed Props Only"]
```

---

## 2. Keys: Identity, Pitfalls & State Resetting

| Scenario | Behavior | Best Practice / Fix |
| :--- | :--- | :--- |
| **Using array `index` as `key` on dynamic lists** | Prepending or deleting an item shifts every index. React attaches old component state/inputs to the wrong item. | Always use a **stable, unique ID** (`item.id`). Use `index` only for static, never-reordered lists. |
| **Resetting a component's state intentionally** | Changing `<Form key={userId} />` forces React to unmount the old Fiber and mount a fresh one. | Cleanest way to reset form state when switching records without `useEffect`. |

---

## 3. JSX Under the Hood & XSS Protection

| Concept | What & Why | Internal Magic & Edge Cases |
| :--- | :--- | :--- |
| **JSX Transform** | JSX is syntax sugar compiled at build time into `jsx(type, props, key)` (React 17+ automatic runtime) or `React.createElement()`. | It returns an immutable object with `$$typeof: Symbol.for('react.transitional.element')` in React 19 (`Symbol.for('react.element')` in React 18). |
| **`$$typeof` XSS Protection** | Blocks JSON-injection attacks where an attacker tricks an API into returning a fake React element object. | JSON cannot serialize a `Symbol`. React rejects any element object missing that exact `Symbol` at render time. |

---

## 4. Synthetic Events & Root-Level Delegation

| Question | Answer |
| :--- | :--- |
| **What is a SyntheticEvent?** | A cross-browser wrapper around native DOM events that provides a consistent API (`stopPropagation`, `preventDefault`). |
| **How does Event Delegation work?** | Instead of attaching listeners to every `<button>`, React attaches one listener per event type at the **React Root container** (`#root` in React 17+, previously `document` in React 16). |
| **Edge cases** | 1. **React 16 vs 17+:** Calling `e.stopPropagation()` in React 16 did not stop native `document` listeners. React 17+ delegates at `#root`, which fixes micro-frontend conflicts.<br/>2. **Portals:** Event bubbling follows the **React Fiber tree**, not the DOM container. |

---

## 5. Logic Reuse: Custom Hooks vs. HOCs vs. Render Props

| Pattern | Best For | Trade-offs & Pitfalls |
| :--- | :--- | :--- |
| **Custom Hooks (`useX`)** | Sharing stateful logic, subscriptions, and effects cleanly | It avoids wrapper nesting. It cannot wrap JSX directly. |
| **HOCs (`withAuth(Comp)`)** | Cross-cutting wrappers (legacy codebases, analytics) | It causes deep wrapper nesting in DevTools, prop collisions, and requires `ref` forwarding. |
| **Render Props / Compound Components** | Sharing headless behavior while letting the caller control markup (`<Select><Option /></Select>`) | It uses Context internally to avoid prop drilling. |
