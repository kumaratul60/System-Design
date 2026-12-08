# 03. Lifecycle, Portals, Context & Error Boundaries

> **Navigation:** **[Index](index.md)** | **[01. Lanes & Scheduling](01_Fiber_Lanes_and_Scheduling.md)** | **[02. Hooks & State](02_Hooks_State_and_Refs_Internals.md)** | **[03. Lifecycle, Portals, Context & Errors](03_Lifecycle_Portals_Context_and_Error_Boundaries.md)** | **[04. Reconciliation & JSX](04_Reconciliation_Keys_and_JSX_Under_The_Hood.md)** | **[05. Suspense, SSR & React 19](05_Suspense_SSR_Hydration_and_React19.md)** | **[06. Performance & Telemetry](06_Performance_Diagnostics_and_Telemetry.md)**

---

## 1. Complete Start-to-End React Lifecycle Mapping

| Phase                 | Step / Purpose                 | Class Component Method                 | Functional Component (Hooks)                               |
| :-------------------- | :----------------------------- | :------------------------------------- | :--------------------------------------------------------- |
| **1. Mounting**       | Initialize state               | `constructor(props)`                   | `useState(initialValue)`                                   |
|                       | Sync state with props          | `static getDerivedStateFromProps()`    | Derive directly in render body (or `useMemo`)              |
|                       | Generate UI (JSX)              | `render()`                             | Function body `return (...)`                               |
|                       | Measure DOM before paint       | _(None on mount)_                      | `useLayoutEffect(() => { ... }, [])`                       |
|                       | Run side effects (API, timers) | `componentDidMount()`                  | `useEffect(() => { ... }, [])`                             |
| **2. Updating**       | Sync state with updated props  | `static getDerivedStateFromProps()`    | Derive directly in render body                             |
|                       | Skip unnecessary re-renders    | `shouldComponentUpdate()`              | `React.memo()` / `useMemo()`                               |
|                       | Re-generate UI (JSX)           | `render()`                             | Function body re-executes                                  |
|                       | Read DOM before commit         | `getSnapshotBeforeUpdate()`            | `useLayoutEffect(() => { ... }, [deps])`                   |
|                       | React to state/prop changes    | `componentDidUpdate()`                 | `useEffect(() => { ... }, [deps])`                         |
| **3. Unmounting**     | Clean up timers, listeners     | `componentWillUnmount()`               | `useEffect(() => () => cleanup(), [])`                     |
| **4. Error Handling** | Update state for fallback UI   | `static getDerivedStateFromError(err)` | _No Hook equivalent (wrap in Class Error Boundary)_        |
|                       | Log error & component stack    | `componentDidCatch(err, info)`         | _No Hook equivalent (use Class or `react-error-boundary`)_ |

---

## 2. Parent-Child Execution Order

React renders **top-down (Parent -> Child)** during the Render Phase. It fires effects **bottom-up (Child -> Parent)** during the Commit Phase so child DOM nodes are ready for parent effects.

```mermaid
sequenceDiagram
    autonumber
    participant Parent as Parent Component
    participant Child as Child Component
    participant Browser as Browser Paint

    Note over Parent,Child: Mounting Phase
    Parent->>Child: 1. Parent Render -> 2. Child Render (Top-Down)
    Child-->>Child: 3. Child useLayoutEffect (Bottom-Up)
    Parent-->>Parent: 4. Parent useLayoutEffect
    Child->>Browser: 5. Browser Paints Screen
    Child-->>Child: 6. Child useEffect (Bottom-Up)
    Parent-->>Parent: 7. Parent useEffect

    Note over Parent,Child: Unmounting Phase (Top-Down Cleanup)
    Parent-->>Parent: 1. Parent useEffect cleanup
    Child-->>Child: 2. Child useEffect cleanup
```

| Lifecycle Event | Exact Execution Sequence                                                                                                                                                                                                                                                          |
| :-------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mounting**    | 1. Parent Render -> 2. Child Render -> 3. Child `useLayoutEffect` -> 4. Parent `useLayoutEffect` -> _(Paint)_ -> 5. Child `useEffect` -> 6. Parent `useEffect`                                                                                                                    |
| **Updating**    | 1. Parent Render -> 2. Child Render -> 3. Child `useLayoutEffect` cleanup then setup -> 4. Parent `useLayoutEffect` cleanup then setup -> _(Paint)_ -> 5. Child `useEffect` cleanup -> 6. Parent `useEffect` cleanup -> 7. Child `useEffect` setup -> 8. Parent `useEffect` setup |
| **Unmounting**  | 1. Parent `useEffect` cleanup -> 2. Child `useEffect` cleanup _(Top-down during unmount)_                                                                                                                                                                                         |

---

## 3. Portals (`createPortal`): Escaping CSS Clipping

| Question                         | Answer                                                                                                                                                                                                                                                                                                 |
| :------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What does `createPortal` do?** | Renders children into an external DOM node (`document.body` / `#modal-root`) while keeping them in the **React Fiber tree**.                                                                                                                                                                           |
| **Why is it needed?**            | Nested `<div>` parents with `overflow: hidden`, `z-index`, or CSS `transform` clip or misalign modals, tooltips, and dropdowns.                                                                                                                                                                        |
| **What is the internal magic?**  | Host DOM insertion targets the portal container, while `fiber.return` still points to the logical React parent.                                                                                                                                                                                        |
| **Edge cases**                   | 1. **Event bubbling follows the Fiber tree, NOT the DOM tree** (call `e.stopPropagation()` on the dialog to stop parent `onClick` handlers).<br/>2. **Context works across portals** via the Fiber chain.<br/>3. Guard `document` access for SSR and trap keyboard focus + `Escape` for accessibility. |

```mermaid
flowchart LR
    subgraph Fiber["React Fiber Tree (Context & Event Bubbling)"]
        App["App (ContextProvider + onClick)"] --> Card["Card (overflow: hidden)"]
        Card --> ModalComp["Modal Component"]
    end

    subgraph DOM["Browser DOM Tree (Visual Rendering)"]
        Body["document.body > #modal-root"] --> ModalDOM["div.modal-dialog (Unclipped)"]
    end

    ModalComp -.->|createPortal mounts DOM node here| ModalDOM
```

---

## 4. Context (`createContext` / `useContext`): Solving Prop Drilling

| Question                        | Answer                                                                                                                                                                                                                                                                         |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **What does Context solve?**    | Eliminates prop drilling by letting any nested descendant read values from the nearest ancestor `<Provider>`, while `useState`/`useReducer` manages updates.                                                                                                                   |
| **What is the internal magic?** | `useContext` adds the context to `fiber.dependencies`. When `<Provider value={next}>` changes (`!Object.is`), React traverses down, finds subscribed fibers, and marks their Lanes pending — **bypassing `React.memo`** on intermediate parents.                               |
| **Edge cases & pitfalls**       | 1. **Inline `value={{ a, b }}`** creates a new object every render and re-renders **all** consumers -> memoize with `useMemo` or split `StateContext` and `DispatchContext`.<br/>2. **No selectors:** High-frequency updates belong in `useSyncExternalStore` (Zustand/Redux). |

```mermaid
flowchart TD
    Prov["ThemeContext.Provider (value changes)"] -->|Object.is fails| Scan["Traverse Fiber Subtree"]
    Scan -->|Skips Props Check| Memo["MemoizedParent (React.memo)"]
    Memo -->|Walks dependencies| Cons["DeepChild (useContext)"]
    Cons -->|Marks Lane Pending| Rerender["Re-render DeepChild Only"]
```

---

## 5. Error Boundaries: Catching & Recovering From UI Crashes

A class component becomes an **Error Boundary** when it defines `static getDerivedStateFromError` (Render phase: pure fallback state update) or `componentDidCatch` (Commit phase: logs error + component stack to Sentry/LogRocket).

| What Error Boundaries Catch                   | What Error Boundaries Do NOT Catch                                                |
| :-------------------------------------------- | :-------------------------------------------------------------------------------- |
| Errors during rendering                       | **Event handlers** (use `try / catch` inside `onClick` / `onChange`)              |
| Lifecycle methods (`componentDidMount`, `componentDidUpdate`) | **Asynchronous code** (`setTimeout`, `Promise`, `async/await` outside render)     |
| Constructors of child class components        | **Server-Side Rendering (SSR)** errors                                            |
|                                               | **Errors inside the boundary itself** (caught only by a parent boundary above it) |

```tsx
class WidgetErrorBoundary extends React.Component<
  { fallback: React.ReactNode; children: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };
  static getDerivedStateFromError() {
    return { hasError: true };
  }
  componentDidCatch(error: Error, info: React.ErrorInfo) {
    reportToSentry(error, info.componentStack);
  }
  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}
```

- **Class Component Limitation:** Hooks cannot catch render errors from child components. Wrap functional trees in a Class Error Boundary or use `react-error-boundary`.
- **Real-World Best Practice:** Use granular boundaries around third-party widgets (such as Stripe or PayPal embedded checkout) with a **Retry** fallback UI so one broken widget never crashes the entire app.
