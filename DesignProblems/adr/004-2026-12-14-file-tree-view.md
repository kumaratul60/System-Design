# Interactive File Tree View Architecture & Implementation Plan

_Status_: Proposed
_Date_: 2026-12-14
_Deciders_: Frontend Engineering
_Confidence_: High (standard WAI-ARIA TreeView pattern + pure immutable tree state)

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

1. **Accessibility (WAI-ARIA TreeView):** Full keyboard navigation (`ArrowUp`/`Down`/`Left`/`Right`, `Home`/`End`, `Enter`/`Space`, `F2`, `Escape`), roving `tabindex`, and semantic `role="tree"`, `role="treeitem"`, `role="group"`, `aria-expanded`, `aria-selected`.
2. **UX & Data Integrity:** Smooth inline creation/renaming, viewport-clamped right-click context menu, and lossless round-trip serialization back to the `{ type, name, items? }` schema.
3. **Maintainability & Testability:** Pure tree transformation/selector functions decoupled from React rendering so core logic can be unit-tested without DOM mounting.
4. **Performance & Reliability:** Bundled SVG icons (zero FOUC/CDN dependency) and minimal re-renders on expand/collapse or rename.

---

## Considered Options

### Option A — Immutable Normalized Tree + `useReducer` + Recursive `TreeNode` with Roving `tabindex`
Normalize raw JSON at ingestion time by assigning stable synthetic `id`s (`crypto.randomUUID()`). Store `tree`, `expandedIds`, `focusedId`, `editingId`, and `contextMenu` in a single `useReducer`. Keep all tree mutations and visibility selectors (`getVisibleNodeIds`, `getParentId`) in pure `utils.ts`, and render nested `role="treeitem"` / `role="group"` elements recursively.

- **Pros:**
  - Native semantic WAI-ARIA nesting (`role="group"` inside `role="treeitem"`).
  - Pure `utils.ts` functions are 100% unit-testable without React or DOM.
  - Decoupled `id`s make rename, add, and expansion tracking safe.
  - `getVisibleNodeIds(root, expandedIds)` makes cross-folder `ArrowUp`/`ArrowDown` navigation an O(N) array lookup.
- **Cons:**
  - Recursive DOM depth for extreme trees (10,000+ deeply nested nodes), though easily sufficient for typical file trees.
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
  - Fragments right-click context menu coordination (multiple menus open simultaneously) and global JSON export.
- **Reversibility:** Low — requires a full state lift to support bonus tasks.

---

## Decision Outcome

**Chosen Option: Option A — Immutable Normalized Tree + `useReducer` + Recursive `TreeNode` with Roving `tabindex`.**

We will normalize the raw JSON into `TreeNode` objects with synthetic `id`s, manage all interactive state in a single `useReducer`, and borrow the `getVisibleNodeIds` flat-projection selector from Option B to power O(N) keyboard navigation across folder boundaries.

### Consequences
- **Positive:** Clean WAI-ARIA compliance, deterministic state transitions, TDD-friendly pure `utils.ts`, and zero coupling between node identity and display name.
- **Negative:** Slightly more initial boilerplate (`types.ts` + `utils.ts`) than local component state, mitigated by clear atomic slices.

---

## Architecture & Component Design

```text
DesignProblems/src/problems/file-tree/
├── types.ts                  # RawTreeNode, TreeNode, TreeState, TreeAction, ContextMenuState
├── utils.ts                  # Pure functions: normalizeTree, serializeTree, CRUD, visibility, validation
├── data.ts                   # Sample initial JSON matching the required schema
├── styles.css                # Layout, indentation, :focus-visible rings, context menu styling
├── index.tsx                 # Problem entry point + toolbar (Expand/Collapse All, Add Root File/Folder)
└── components/
    ├── TreeIcon.tsx          # Atom: Font Awesome Solid SVG icons
    ├── InlineRenameInput.tsx # Atom: Controlled input for rename / new-item naming
    ├── TreeRow.tsx           # Molecule: Chevron + Folder/File icon + Label or InlineRenameInput
    ├── ContextMenu.tsx       # Molecule: Right-click menu (New File, New Folder, Rename)
    └── FileTree.tsx          # Organism: useReducer, keyboard handler, focus & menu orchestration
```

### Data Model (`types.ts`)
```ts
export type RawTreeNode =
  | { type: 'file'; name: string }
  | { type: 'folder'; name: string; items: RawTreeNode[] };

export type TreeNode =
  | { id: string; type: 'file'; name: string }
  | { id: string; type: 'folder'; name: string; items: TreeNode[] };
```

### Icon Integration
Bundle `@fortawesome/fontawesome-svg-core`, `@fortawesome/free-solid-svg-icons`, and `@fortawesome/react-fontawesome` (`faFile`, `faFolder`, `faChevronDown`, `faChevronRight`). Tree-shaken inline SVGs eliminate CDN latency, FOUC, and offline failures.

### Keyboard & Right-Click Specification
| Input | Behavior |
| --- | --- |
| `ArrowDown` | Focus next visible node |
| `ArrowUp` | Focus previous visible node |
| `ArrowRight` | Closed folder -> expand; Open folder with children -> focus first child; File -> no-op |
| `ArrowLeft` | Open folder -> collapse; Closed folder or file -> focus parent folder |
| `Enter` / `Space` | Toggle folder open/close (when not editing) |
| `Home` / `End` | Focus first / last visible node |
| `F2` | Enter inline rename mode for focused node |
| `Escape` | Cancel inline rename or close context menu |
| Right-click (`onContextMenu`) | Prevent native menu, focus target node, open viewport-clamped `ContextMenu` (New File, New Folder, Rename) |

---

## Implementation Plan (Atomic Slices)

1. **Slice 1 — Contracts & Pure Logic (TDD First)**
   - Define `types.ts`.
   - Write unit tests for `normalizeTree`, `serializeTree`, `addNodeToTree`, `renameNodeInTree`, `getVisibleNodeIds`, `getParentId`, and `validateNodeName`.
   - Implement `utils.ts` until all unit tests pass.
2. **Slice 2 — Atoms & Molecules**
   - Install Font Awesome packages and implement `TreeIcon.tsx`.
   - Implement `InlineRenameInput.tsx` (auto-focus, select-all, `Enter`/`Escape`/`onBlur`).
   - Implement `TreeRow.tsx` and `ContextMenu.tsx` (viewport clamping, keyboard/outside-click dismissal).
3. **Slice 3 — State Orchestration & Keyboard Navigation**
   - Implement `FileTree.tsx` with `useReducer`, roving `tabindex`, arrow-key navigation, `F2` rename, and right-click context menu.
   - Wire into `index.tsx` and `DesignProblems/src/problems/index.ts`.
4. **Slice 4 — Styling, Accessibility & Verification**
   - Add `styles.css` with WCAG AA contrast (>= 4.5:1) and `:focus-visible` indicators.
   - Run `pnpm check:all` (`tsc --noEmit`, `eslint`, `prettier --check`, `test`) and `pnpm build`.

---

## Deployment Plan (Netlify / Vercel)

- **Build Command:** `pnpm build` (outputs static bundle to `dist/`).
- **Vercel:** Connect repo (or `vercel --prod`), Framework Preset `Vite`, Output Directory `dist`.
- **Netlify:** Connect repo (or `netlify deploy --prod --dir=dist`), Publish Directory `dist`, add `_redirects` (`/* /index.html 200`) if client-side routing is used.
