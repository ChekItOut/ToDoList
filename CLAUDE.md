# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Korean-language bucket list web app ("나의 버킷 리스트"). Pure client-side SPA with no build tools, no package manager, and no backend. Data persists in browser LocalStorage.

## Running the App

No build step. Open `bucket-list-main/index.html` directly in a browser, or serve with any static file server:

```bash
python -m http.server 8000   # then visit http://localhost:8000/bucket-list-main/
```

There are no tests, no linter, and no CI/CD pipeline configured.

## Architecture

Two-layer architecture with strict separation — all source lives under `bucket-list-main/`:

**Data layer — `js/storage.js`**
- `BucketStorage` object literal (singleton) owns all LocalStorage read/write operations
- Key: `'bucketList'` — stores JSON array of items `{id, title, completed, createdAt, completedAt}`
- IDs are `Date.now().toString()` strings
- Every mutation method (`addItem`, `updateItem`, `deleteItem`, `toggleComplete`) calls `load()` then `save()` — no in-memory cache

**UI layer — `js/app.js`**
- `BucketListApp` class manages DOM and user interactions
- Global `app` instance created on `DOMContentLoaded`
- `render()` is the single re-render entry point: updates stats, rebuilds list HTML via `innerHTML`
- Inline `onclick` attributes in generated HTML call methods on the global `app` instance (e.g. `app.handleToggle()`)
- `escapeHtml()` provides XSS protection for user input
- Edit functionality uses a modal (`#editModal`) with `editingId` state

**Styling — `css/styles.css` + Tailwind CSS (CDN)**
- Tailwind loaded via `<script src="https://cdn.tailwindcss.com">` (not npm)
- Custom CSS handles: filter button active states, slide-in/fade animations, scrollbar styling, mobile responsive overrides, basic dark mode via `prefers-color-scheme`

## Key Conventions

- All UI text is in Korean
- Script load order matters: `storage.js` must load before `app.js` (no module system)
- New items are prepended (`unshift`) so newest appears first
- Filter state is held in `BucketListApp.currentFilter` (values: `'all'`, `'active'`, `'completed'`)
