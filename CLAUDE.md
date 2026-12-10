# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-page to-do tracker. The current version is `index-v3.html` (HTML + CSS + vanilla JS in one file). No build step, no dependencies, no server, no package manager, no test suite, not a git repo. To run it, open `index-v3.html` in a browser (note: `file://` pages may block `localStorage` in some embedded browsers; serve the folder with any static server if so).

Earlier versions are kept for reference and should not be edited unless asked: `index.html` (v1: tasks, priority, status) and `index-v2.html` (v2: adds created/completed dates, reminders, theme).

Docs: `README-v3.md` (user guide, data/storage reference, developer guide, known limitations, test checklist), `PLAN-v3.md` (the v3 implementation spec and manual test checklist), `PLAN.md` (scope summary). Check changes against the checklist in `PLAN-v3.md` section 6 / `README-v3.md` section 6, and keep `README-v3.md` accurate when behaviour changes.

Keep it dependency-free and in one file. Out of scope: sync/accounts, drag-to-reorder, importing CSV, background/push reminders (reminders fire only while the page is open).

## Architecture (index-v3.html)

All logic is one IIFE in the `<script>` block. Key points that span several functions:

- **State** is a single in-memory `tasks` array persisted as JSON in `localStorage` under `todo.tasks.v3`. Task fields: `id, text, status, priority, createdAt, reminderAt, reminderAck, completedAt, notes, tags, subtasks, repeat, repeatDay, repeatFrom, nextId, nextSig` (see the field table in `README-v3.md`). Times are epoch ms or null. UI state (`filters`, `expanded`, `undoStack`, …) is memory only. Theme is stored under `todo.theme`.
- **`normalize(t, strictId)` is the single validation/migration layer**, shared by `load()` and import. It builds tasks from explicit fields only (unknown keys dropped), clamps lengths, range-checks timestamps and defaults unknown values. If you add a field, status, priority or repeat value, update `normalize()`, the task literals in `addTask`/`spawnNext`, CSS, and consider a key bump (`todo.tasks.v4`) with the old key kept as a read-only fallback in `load()`. Old keys (v2, v1) are read, never deleted; a corrupt v3 value is copied to `todo.tasks.v3.corrupt`.
- **`STATUSES`, `PRIORITIES`, `REPEATS`** are the sources of truth for allowed values and labels; option lists, validation and sorting derive from them. CSS also keys off the values (`li.todo/.inprogress/.done`, `select.p-*`, `tag-c0..c7`).
- **Every mutation** goes through the mutator functions (`addTask`, `setStatus`, `setReminder`, `setRepeat`, `setTags`, `addSubtask`, `editText`, `removeTask`, `applyImport`), which call `save()` then `render()` (usually `tick()` too). `setStatus` is the single completion path: it spawns the next occurrence of a repeating task and records the undo entry.
- **`render()` rebuilds both lists from scratch** from `visibleTasks()` (filters, search and the Today/Overdue/Upcoming views applied to parents only). Because it rebuilds the DOM, every focusable control inside a task needs a `data-fk` key so `captureFocus`/`restoreFocus` can put focus back; `tick()` (every 5 s) skips re-rendering while a list field has focus.
- **Repeats** use local calendar fields (`stepOnce`/`nextOccurrence`), never `+86400000`; monthly keeps `repeatDay` so Jan 31 → Feb 28 → Mar 31.
- **Undo** (`pushUndo`/`undo`) covers delete, complete (including the spawned task) and import, up to 20 entries, memory only.
- **Safety**: all user text goes through `textContent`/`createElement`, never `innerHTML`; no inline `onclick`. Id- or tag-keyed lookup maps use `Object.create(null)`. Keep it that way.
