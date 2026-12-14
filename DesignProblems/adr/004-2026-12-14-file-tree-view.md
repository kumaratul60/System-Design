# Interactive File Tree View Architecture & Implementation Plan

_Status_: Proposed (Revised after Adversarial Review)
_Date_: 2026-12-14
_Deciders_: Frontend Engineering
_Confidence_: High (WAI-ARIA TreeView pattern + pure immutable tree state + explicit edge-case contracts)

---

## Context and Problem Statement

We need to design and implement an interactive **File Tree View** web application and deploy it to **Netlify** or **Vercel**.

### Requirements
- **Bare Minimum:**
  - Render a hierarchical file/folder tree from nested JSON.
  - Host the built application on Netlify or Vercel.
- **Required Icons (Font Awesome Classic Solid):**
  - File: `fa-file` (`https://fontawesome.com/icons/file?s=solid&f=classic`)
  - Folder: `fa-folder` (`https://fontawesome.com/icons/folder?s=solid&f=classic`)
  - Open Folder indicator: `fa-chevron-down` (`https://fontawesome.com/icons/chevron-down?s=solid&f=classic`)
  - Closed Folder indicator: `fa-chevron-right` (`https://fontawesome.com/icons/chevron-right?s=solid&f=classic`)
- **Input Data Format:**
  ```json
  {
    "type": "folder",
    "name": "afsd",
    "items": [
      { "type": "folder", "name": "fas", "items": [] },
      { "type": "file", "name": "sfd" }
    ]
  }
  ```
- **Bonus Tasks:**
  - Add file
  - Add folder
  - Rename functionality
  - Toggle folders open/close using keyboard arrow keys
  - Menu on right click (context menu)

### Key Technical Constraint
The input JSON schema does **not** include unique node `id`s. Using `name` or array indices as React keys or expansion-state identifiers breaks when renaming nodes or when different folders contain identically named items.

---

## Decision Drivers

Ordered by repository priority (**Accessibility > UX > Performance > Maintainability > Speed**):

1. **Accessibility (WAI-ARIA TreeView):** Full keyboard navigation (`ArrowUp`/`Down`/`Left`/`Right`, `Home`/`End`, `Enter`/`Space`, `Shift+F10`, `F2`, `Escape`), roving `tabindex`, focus restoration, and `role="tree"`, `role="treeitem"`, `role="group"`, `aria-level`, `aria-posinset`, `aria-setsize`, `aria-expanded`, `aria-selected`.
2. **UX & Data Integrity:** Race-free inline creation/renaming, IME composition safety, viewport-clamped right-click context menu, and strict sibling name validation.
3. **Maintainability & Testability:** Pure tree transformation/selector functions in `utils.ts` decoupled from React rendering, unit-tested via a TypeScript test runner.
4. **Performance & Reliability:** Zero external icon dependencies (inline Font Awesome Solid SVGs), memoized `parentById` / `getVisibleNodeIds` indexes, and `React.memo` row rendering.

---

## Considered Options

### Option A — Immutable Normalized Tree + `useReducer` + Recursive `TreeNode` with Roving `tabindex`
Normalize raw JSON on load by assigning stable synthetic `id`s (`crypto.randomUUID()` with fallback). Store `tree`, `expandedIds`, `focusedId`, `selectedId`, `editingId`, `creatingState`, and `contextMenu` in a single `useReducer`. Keep all tree mutations and visibility/parent selectors in pure `utils.ts`, and render nested `role="treeitem"` / `role="group"` elements recursively.

- **Pros:**
  - Native semantic WAI-ARIA nesting (`role="group"` inside `role="treeitem"`).
  - Pure `utils.ts` functions are 100% unit-testable without React or DOM.
  - Decoupled `id`s make rename, add, and expansion tracking safe.
  - Memoized `getVisibleNodeIds` + `parentById` makes cross-folder `ArrowUp`/`ArrowDown`/`ArrowLeft` navigation O(1)/O(N) without tree-walking per keypress.
- **Cons:**
  - Recursive DOM depth for extreme trees (10,000+ deeply nested nodes), though easily sufficient for standard file trees.
- **Reversibility:** High — state and pure selectors are isolated from the view layer.

### Option B — Flattened Visible List + Virtualization + `useReducer`
Flatten expanded nodes into a 1D array with `depth`, `aria-level`, `aria-posinset`, and `aria-setsize`, rendered inside a virtualized scroll container.

- **Pros:**
  - Constant DOM node count for 50,000+ items.
- **Cons:**
  - Higher complexity for computing `aria-posinset` / `aria-setsize`, nested guide lines, and inline creation row insertion.
  - Over-engineered for the problem scope.
- **Reversibility:** Medium.

### Option C — Recursive Components with Local `useState` per Folder
Each folder component manages its own `isOpen` and `items` state locally.

- **Pros:**
  - Fastest to prototype the bare-minimum view.
- **Cons:**
  - Breaks cross-folder keyboard arrow navigation (`ArrowUp`/`ArrowDown`/`ArrowLeft` to parent).
  - Fragments right-click context menu coordination (multiple menus open simultaneously).
- **Reversibility:** Low — requires a full state lift to support bonus tasks.

---

## Decision Outcome

**Chosen Option: Option A — Immutable Normalized Tree + `useReducer` + Recursive `TreeNode` with Roving `tabindex`.**

We will normalize the raw JSON into `TreeNode` objects with synthetic `id`s, manage all interactive state in a single `useReducer` (avoiding split-state races between edit/create/menu transitions), and borrow the `getVisibleNodeIds` flat-projection selector from Option B to power keyboard navigation across folder boundaries.

---

## Architecture & Component Design

```text
DesignProblems/src/problems/file-tree/
├── README.md                 # Problem FRs/NFRs, 5-Buckets State Architecture, trade-offs
├── types.ts                  # RawTreeNode, TreeNode, TreeState, TreeAction, ContextMenuState
├── utils.ts                  # Pure functions: normalizeTree, addNodeToTree, renameNodeInTree, buildTreeIndexes, validateNodeName
├── styles.css                # Layout, indentation, truncation, :focus-visible rings, context menu
├── index.tsx                 # Entry point, initial sample JSON, root Add File/Folder controls
└── components/
    ├── TreeIcon.tsx          # Atom: 4 inline Font Awesome Solid SVGs (zero extra npm deps)
    ├── InlineRenameInput.tsx # Atom: Controlled input with blur/escape/IME guards
    ├── TreeRow.tsx           # Molecule: Memoized row (chevron + icon + label or InlineRenameInput)
    ├── TreeNode.tsx          # Organism/Recursive: Renders TreeRow + nested role="group" + draft row
    ├── ContextMenu.tsx       # Generic Primitive: Viewport-clamped role="menu" accepting ContextMenuItem[]
    └── FileTree.tsx          # Organism: useReducer, keyboard handler, focus restoration, menu orchestration
```

### Data Model & Action Contracts (`types.ts`)
```ts
export type RawTreeNode =
  | { type: 'file'; name: string }
  | { type: 'folder'; name: string; items?: RawTreeNode[] };

export type TreeNode =
  | { id: string; type: 'file'; name: string }
  | { id: string; type: 'folder'; name: string; items: TreeNode[] };

export interface CreatingState {
  parentId: string;
  type: 'file' | 'folder';
}

export interface ContextMenuState {
  targetId: string;
  x: number;
  y: number;
}

export interface TreeState {
  tree: TreeNode;
  expandedIds: Set<string>;
  focusedId: string;
  selectedId: string | null;
  editingId: string | null;
  creatingState: CreatingState | null;
  contextMenu: ContextMenuState | null;
}

export type TreeAction =
  | { type: 'TOGGLE_FOLDER'; id: string }
  | { type: 'EXPAND_FOLDER'; id: string }
  | { type: 'COLLAPSE_FOLDER'; id: string }
  | { type: 'FOCUS_NODE'; id: string }
  | { type: 'SELECT_NODE'; id: string }
  | { type: 'START_CREATE'; parentId: string; nodeType: 'file' | 'folder' }
  | { type: 'COMMIT_CREATE'; name: string }
  | { type: 'CANCEL_CREATE' }
  | { type: 'START_RENAME'; id: string }
  | { type: 'COMMIT_RENAME'; id: string; name: string }
  | { type: 'CANCEL_RENAME' }
  | { type: 'OPEN_CONTEXT_MENU'; targetId: string; x: number; y: number }
  | { type: 'CLOSE_CONTEXT_MENU' };
```

### Icon Integration
Embed the 4 exact Font Awesome Classic Solid SVG paths (`fa-file`, `fa-folder`, `fa-chevron-down`, `fa-chevron-right`) directly in `TreeIcon.tsx` with `aria-hidden="true"`. Zero new npm dependencies, zero CDN latency, zero FOUC.

---

## Edge Cases & Hard-Level Engineering Contracts

### 1. State Races & Input Lifecycle
- **Creation vs. Rename Separation:** `creatingState` is kept separate from `editingId`. New items are **not** inserted into `tree` until `COMMIT_CREATE`; pressing `Escape` or blurring with an empty or invalid name dispatches `CANCEL_CREATE` / `CANCEL_RENAME`, leaving zero ghost nodes or invalid state.
- **`onBlur` vs. `Escape` Race:** `InlineRenameInput` maintains a `settledRef` (`boolean`). Pressing `Escape` sets `settledRef.current = true` before cancelling, while `Enter` sets `settledRef.current = true` **only when validation passes** (so invalid `Enter` keeps the input active and subsequent `onBlur` still cancels/reverts safely).
- **IME Composition Safety:** Ignore `Enter` in `onKeyDown` when `e.nativeEvent.isComposing` is `true` so CJK/accented input confirmation does not prematurely submit a rename.
- **Keystroke Isolation:** `InlineRenameInput` calls `e.stopPropagation()` on `onKeyDown`, `ContextMenu` renders outside the `role="tree"` DOM subtree, and `FileTree` guards its `onKeyDown` handler when `editingId !== null || creatingState !== null || contextMenu !== null`.

### 2. Data Integrity & Normalization
- **Defensive Normalization (`normalizeTree`):**
  - Missing `items` on a folder defaults to `[]`.
  - Unexpected `items` on a file is stripped.
  - `crypto.randomUUID()` uses a deterministic counter fallback if executed in a non-secure HTTP context (`http://` LAN testing).
- **Name Validation (`validateNodeName`):**
  - Trims leading/trailing whitespace.
  - Rejects empty strings, `.`, `..`, and path separators (`/`, `\`).
  - Accepts optional `currentName?: string` during rename: if `trimmed === currentName`, treats it as an unchanged no-op (`CANCEL_RENAME`) rather than a duplicate error.
  - Rejects duplicate sibling names (case-sensitive) within the same parent folder, displaying an inline validation message while keeping the input active.
- **Target Resolution & Insertion Order:**
  - Triggering `New File` or `New Folder` on a **folder** targets that folder and auto-expands it (`expandedIds.add(parentId)`).
  - Triggering `New File` or `New Folder` on a **file** resolves to that file's `parentId` (creating a sibling).
  - Newly created items are appended to the target folder's `items` array.

### 3. Accessibility & Focus Restoration (WAI-ARIA TreeView)
- **Roving `tabindex` & Focus Restoration:** Only `focusedId` has `tabIndex={0}` (all other `treeitem`s have `tabIndex={-1}`). `FileTree` tracks `wasOverlayActiveRef` and restores DOM focus to `[data-node-id="${focusedId}"]` **only** when transitioning from an active input/menu to `editingId === null && creatingState === null && contextMenu === null` (skipping initial mount, outside-click dismissal, and `ContextMenu` → `InlineRenameInput` transitions).
- **Screen Reader Metadata:** Every `TreeNode` passes `aria-level`, `aria-posinset`, and `aria-setsize` to `role="treeitem"`, `aria-expanded` on folders only, and `aria-selected={selectedId === node.id}`.
- **Keyboard Matrix:**
  - `ArrowDown` / `ArrowUp`: Move focus to next / previous visible node via memoized `visibleIds`.
  - `ArrowRight`: Closed folder -> expand; Open folder with children -> focus first child; File or empty open folder -> no-op.
  - `ArrowLeft`: Open folder -> collapse; Closed folder or file -> focus `parentById.get(focusedId)` (no-op at root).
  - `Enter` / `Space`: Toggle folder open/close (or select file).
  - `Home` / `End`: Jump to first / last visible node.
  - `Shift+F10` / `ContextMenu` key: Open `ContextMenu` anchored to the focused `treeitem` (accessible `role="menu"` / `role="menuitem"` with `ArrowUp`/`ArrowDown`/`Enter`/`Escape`).
  - `F2`: Enter inline rename mode for `focusedId` (with ContextMenu -> Rename as the primary macOS/AT-friendly alternative).

### 4. Viewport, Layout & Performance
- **Context Menu Viewport Clamping:** Measure menu dimensions (or use a `ref` layout pass) to clamp `(x, y)` inside `window.innerWidth` / `window.innerHeight` with an `8px` margin, flipping left/up near edges. Dismiss on outside `pointerdown`, `Escape`, window `resize`, or container `scroll`.
- **Deep Nesting & Long Names:** Flex rows use `min-width: 0` and `text-overflow: ellipsis` with `title={node.name}` so deeply nested or long filenames never break horizontal layout.
- **O(N) Indexing & Memoization:** `buildTreeIndexes(tree, expandedIds)` computes `{ visibleIds, parentById, nodeById }` (with `parentById` and `nodeById` populated across the full tree even inside collapsed folders for O(1) keypress and menu target lookups), and a separate `useMemo` keyed only on `tree` computes `siblingNamesByParentId`. `FileTree` passes stable `id`-parameterized callbacks through `TreeNode` to `TreeRow` (`React.memo`) so `ArrowUp`/`ArrowDown` focus moves only re-render the 2 affected rows.

---

## Implementation Plan (Atomic Slices)

1. **Slice 1 — Test Runner, Contracts & Pure Logic (TDD First)**
   - Wire `vitest` into `DesignProblems/package.json` while preserving existing tests (`"test": "node test-logic.mjs && vitest run"`) so `pnpm check:all` executes both suites.
   - Define `types.ts` and write unit tests for `normalizeTree` (malformed inputs, UUID fallback), `addNodeToTree`, `renameNodeInTree`, `buildTreeIndexes` (`visibleIds`, `parentById`, `nodeById`), and `validateNodeName`.
   - Implement `utils.ts` until all tests pass.
2. **Slice 2 — Atoms & Generic Primitives**
   - Implement `TreeIcon.tsx` (4 inline Font Awesome Solid SVGs).
   - Implement `InlineRenameInput.tsx` (auto-focus, select-all, `settledRef` blur/escape guard, IME `isComposing` guard, `stopPropagation`).
   - Implement generic `ContextMenu.tsx` (`role="menu"`, `items: ContextMenuItem[]`, viewport clamping, keyboard navigation).
3. **Slice 3 — Recursive Tree, Reducer & Keyboard/Focus Orchestration**
   - Implement `TreeRow.tsx` (`React.memo`) and recursive `TreeNode.tsx` (`aria-level`, `aria-posinset`, `aria-setsize`, draft row rendering when `creatingState?.parentId === node.id`).
   - Implement `FileTree.tsx` with `useReducer`, roving `tabindex`, focus restoration `useEffect`, keyboard matrix, and `ContextMenu` wiring.
   - Wire into `index.tsx` (with sample JSON + root `New File` / `New Folder` buttons) and `DesignProblems/src/problems/index.ts`, plus `README.md`.
4. **Slice 4 — Styling, Routing & Verification**
   - Add `styles.css` (WCAG AA contrast >= 4.5:1, `:focus-visible` outline, truncation).
   - Add `?problem=file-tree` query-parameter routing in `DesignProblems/src/App.tsx` (synced via `history.pushState`/`popstate`) so deployed URLs can land directly on `file-tree` without custom server rewrite files.
   - Run `pnpm check:all` and `pnpm build`.

---

## Deployment Plan (Netlify / Vercel)

- **Monorepo Root Directory:** Set **Root Directory = `DesignProblems`** in both Vercel and Netlify (since `package.json` lives in `DesignProblems/`, not the repo root).
- **Build Command:** `pnpm build` | **Output Directory:** `dist`.
- **Direct Linking:** Shareable via `?problem=file-tree` query parameter (zero `_redirects` or `vercel.json` rewrite configuration required).
