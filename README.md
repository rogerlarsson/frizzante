# frizzante

This is alpha software. Needs testing.

A calm, single-file, zero-dependency Kanban board inspired by Fizzy—built for one person. Use it directly online at [xyz](xyz)

## Quick Start

1. Download or copy `index.html`.
2. Open it directly in any modern browser.

No build step, server, or external dependencies required. Everything saves automatically to `localStorage` (`frizzante.board.v1`).

## Features

- **Auto-folding accordion columns:** Click any folded vertical rail to expand it and automatically fold other unpinned columns.
- **Colored folded rails:** Each rail uses a soft tint of its column accent color so you can scan your board at a glance.
- **Pin toggle (`📍` / `📌`):** Keep one or more columns open side-by-side (e.g., *Inbox* pinned next to *Next*).
- **Bubble up mode:** Checked by default. Sorts untouched older cards to the top of each column, highlights `7d+` idle cards, and adds a **Bump** button on hover. Uncheck it to switch back to fixed manual drag-and-drop ordering.
- **Search as a temporary column:** Typing in the search box opens a dashed **Search Results** virtual column with live matches and source-column badges. Close it via **× Close**, clearing the input, or pressing `Esc`.
- **Drag-and-drop:** Drag cards between columns, reorder within a column, or hover over a folded rail for `~0.45s` to auto-expand it. Quick-move arrows (`←` / `→`) also appear on hover.
- **JSON Export & Import (`⇅ JSON`):** Download or copy a `frizzante.v1` snapshot, validate/preview before replacing, and restore from an automatic pre-import backup or **Undo**.

## Default Columns

- **Inbox** (pinned by default)
- **Next** (focused by default)
- **Done**
- **Not Now**

You can add, rename, recolor, reorder, or delete columns anytime via `⋯` in a column header.

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `1 – 9` | Focus column by position |
| `n` | Quick-add a card to the focused column |
| `Esc` | Close open modal or dismiss search results |

## Documentation

See [`DESIGN.md`](./DESIGN.md) for architecture notes, fold rules, and the `frizzante.v1` JSON schema.
