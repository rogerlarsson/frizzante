# frizzante — Design Document

A calm, single-file, zero-dependency Kanban board inspired by Fizzy, designed for one person.

---

## 1. Goals & Constraints

- **Single file:** All HTML, CSS, and JavaScript live in `index.html`.
- **Zero dependencies:** No frameworks, build steps, or external network requests.
- **Single person:** No assignments, accounts, or collaboration chrome.
- **Single board:** One board per file/storage key (`frizzante.board.v1`).
- **No tags:** Keep cards minimal—title, plain-text notes, and timestamps.
- **Calm UI:** Flat, warm light-mode palette with auto-folding accordion columns.

---

## 2. Core UX Concepts

### 2.1 Auto-Folding Accordion Columns
- Clicking a folded vertical rail expands that column and automatically folds all other **unpinned** columns.
- **Pin toggle (`📍` / `📌`):** Users can pin one or more columns open side-by-side (e.g., *Inbox* pinned next to *Next*).
- **Colored folded rails:** Each folded rail uses a soft tint of its column accent color via `color-mix()` so columns remain recognizable at a glance.
- **Drag-over auto-expand:** Dragging a card over a folded rail expands that column after a `450ms` hover delay. Dropping directly onto the rail appends the card to that column.
- **Keyboard shortcuts:** `1–9` focuses a column by position; `n` focuses quick-add on the active column; `Esc` closes modals or dismisses active search.

### 2.2 Bubble Up Mode
- Controlled by a **Bubble up** checkbox in the status strip (checked by default, persisted in `ui.bubbleUp`).
- **Checked (ops mode):** Cards within each column sort by `updatedAt` ascending (oldest/stalest on top). Cards untouched for `7+` days get a subtle amber tint and a hover **Bump** button to reset `updatedAt`.
- **Unchecked (backlog mode):** Restores exact manual drag-and-drop card ordering.

### 2.3 Search as a Temporary Virtual Column
- Typing in the search box (or pressing `Enter`) opens a dashed **Search Results** virtual column showing live matches across card titles and notes.
- Integrates with auto-folding and supports pinning.
- Displays a color-coded **source column badge** on each matching card; clicking a card opens the real edit modal in place.
- Dismissed via **× Close**, clearing the search input, or pressing `Esc`.
- Stored strictly in transient UI state—never persisted to `localStorage` or exported to JSON.

---

## 3. Data Model & JSON Schema (`frizzante.v1`)

```json
{
  "schema": "frizzante.v1",
  "exportedAt": "2027-01-01T12:00:00.000Z",
  "ui": {
    "activeColumnId": "col-next",
    "pinnedColumnIds": ["col-inbox"],
    "bubbleUp": true
  },
  "board": {
    "title": "Personal Flow",
    "columns": [
      { "id": "col-inbox", "name": "Inbox", "color": "#5b7c99" },
      { "id": "col-next", "name": "Next", "color": "#c47d3b" },
      { "id": "col-done", "name": "Done", "color": "#6b8f71" },
      { "id": "col-not-now", "name": "Not Now", "color": "#6e706c" }
    ],
    "cards": [
      {
        "id": "card-1",
        "columnId": "col-inbox",
        "title": "Card title",
        "notes": "Optional plain text notes",
        "createdAt": "ISOString",
        "updatedAt": "ISOString"
      }
    ]
  }
}
```

### Persistence & Import Guardrails
- **Local storage:** Debounced writes (`180ms`) to `frizzante.board.v1` with `QuotaExceededError` feedback.
- **Validation:** Imports verify `schema === "frizzante.v1"`, non-empty `columns`, unique column IDs, and valid card shapes. Cards referencing missing columns fall back to the first column.
- **Safety:** Pre-import backup snapshot saved to `frizzante.board.backup.v1`, dry-run preview before replacing, and an in-memory **Undo** stack (up to 15 snapshots) for destructive actions.
- **XSS safety:** All user and imported strings are rendered via `textContent`.

---

## 4. Script Architecture (`index.html`)

1. **Constants & Seed Data:** Storage keys, schema version, default board (*Inbox*, *Next*, *Done*, *Not Now*).
2. **State & History:** In-memory `state`, transient search flags, undo stack.
3. **Persistence & JSON I/O:** `localStorage` load/save, strict schema validator, download/copy/upload.
4. **Fold Controller:** `isColumnExpanded`, `focusColumn`, `togglePinColumn`, search virtual column lifecycle.
5. **Drag & Drop:** HTML5 card drag, hover auto-expand timer, reorder/move logic.
6. **Modals & Actions:** Card editor, column settings (rename, color, move left/right, delete), JSON I/O modal, About/Schema modal.
7. **Renderer:** Safe DOM creation for search column, folded rails, expanded columns, and cards.
8. **Bootstrap & Events:** DOM wiring and keyboard shortcuts.