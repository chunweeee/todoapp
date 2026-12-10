# To-Do App: Plan

## Goal
A personal task tracker as a single HTML page. No install, no server, no build step. Data stays in the browser (`localStorage`).

## Versions
| File | Scope |
|---|---|
| v1 (in git history) | Tasks with priority (Low/Medium/High) and status (To Do/In Progress/Done); Completed section; edit, delete. |
| v2 (in git history) | v1 plus created date, completed date, date/time reminders (banner, snooze, optional desktop notifications), dark/light theme. |
| `index.html` (v3, current, the only app file) | v2 plus the five features below. |

## v3 scope
1. **Repeating tasks:** daily, weekly, weekdays, monthly. Completing a task spawns the next occurrence; month-end safe; skips missed slots when overdue.
2. **Search, filters, views:** text search (text, notes, tags, subtasks; `#tag`), priority/status/tag filters, All / Today / Overdue / Upcoming views with counts.
3. **Backup:** JSON export/import (Merge or Replace, with validation and preview) and CSV export.
4. **Subtasks, notes, tags:** checklist with n/m progress, notes, coloured tags.
5. **Undo, shortcuts, stats:** undo for delete/complete/import; shortcuts `n`, `/`, `z`/Ctrl+Z, `?`; stats dialog (completed per week, average created-to-completed time).

Out of scope: sync/accounts, drag-to-reorder, CSV import, background or push reminders (reminders fire only while the page is open).

## Documents
- `PLAN-v3.md`: full implementation spec (data model, function changes, edge cases, build order, manual test checklist).
- `README-v3.md`: user guide, storage/field reference, developer guide, known limitations, test checklist.
- `CLAUDE.md`: guidance for Claude Code working in this folder.

## Data model (v3)
Stored as a JSON array under `todo.tasks.v3`; v2 and v1 data are migrated on first load (old keys are kept untouched). See the field table in `README-v3.md`.

## Testing
Run the checklist in `PLAN-v3.md` section 6 (condensed in `README-v3.md` section 6) after any change: migration, repeats, filters, subtasks/notes/tags, export/import, undo and shortcuts, stats, both themes, 375px width, keyboard-only use, no console errors.

## Known limitations
See `README-v3.md` section 5 (browser-local storage, reminders need the page open, DST hour shift on repeats, undo can overwrite later edits, no cross-tab sync).
