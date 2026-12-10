# My To-Do v3

A single-page to-do tracker. The whole app is one file, `index-v3.html` (HTML, CSS and vanilla JavaScript). No build step, no dependencies, no server.

v3 adds to v2: repeating tasks, search/filters/quick views, JSON/CSV export and JSON import, subtasks/notes/tags, undo, keyboard shortcuts, a stats dialog and a dark/light theme.

## 1. How to run

- Double-click `index-v3.html` (or open it in any modern browser). That is all.
- Data lives in the browser's `localStorage`, so it is **per browser, per device, per file location/origin**. A different browser, a different profile, a private window, or a different device sees an empty list. Use Export JSON (Data button) to move or back up your tasks.
- Opening the file from a different path or via a local server can count as a different origin and show different (empty) data.

## 2. User guide

### 2.1 Adding tasks
Type in "Add a task...", optionally set Priority, a reminder (`Remind me`), a Repeat rule and comma-separated tags, then press Add or Enter. Text is trimmed; the field stops at 500 characters (`maxlength`). If filters hide the new task, a toast says "Added (hidden by filters)" and the filters stay as they are. Pressing Add with empty or whitespace-only text adds nothing and leaves the reminder, repeat and tags as typed; the text field is refocused, marked `aria-invalid` and a short message appears until you type. A reminder date outside 1970..9999 is refused the same way.

Edit a task's text inline by double-clicking it, or by focusing it with Tab and pressing Enter or F2 (the text is a focusable button labelled "Edit task: ..."). Enter saves and returns focus to the text, Escape cancels, blur saves; empty text is ignored; the edit field is limited to 500 characters. Priority and Status are dropdowns on each task; the x button deletes it. Every per-task control has an accessible name that includes the task text (for example "Priority for Buy milk", "Delete Buy milk").

Ordering: active tasks sort by priority (High, Medium, Low), then earliest reminder (no reminder last), then insertion order. Completed tasks sit in a "Completed (n)" section, most recently completed first. The section is hidden when empty.

### 2.2 Reminders
- Set a reminder with the date-time field on the add form or on any active task. "Clear" on the add form empties it.
- When a reminder time has passed on a task that is not done, the task turns red with an "overdue" label, and a banner appears at the top with three buttons:
  - **Snooze 10 min**: sets the reminder to now + 10 minutes. It does not change a repeating task's schedule.
  - **Dismiss**: hides the banner (the reminder is marked acknowledged). The task still shows as overdue in the list. Editing the reminder time later un-acknowledges it.
  - **Mark done**: completes the task (and spawns the next occurrence if it repeats).
- Banners ignore search/filters.
- **Desktop notifications**: if the browser has not yet been asked, an "Enable desktop notifications" button appears. Once granted, each due task triggers one "Reminder" notification per page session. If you deny, banners still work.
- **Reminders only fire while the page is open.** The page checks every 5 seconds. A closed tab sends nothing; reminders that came due while it was closed appear as overdue banners (and one notification each) the next time you open the page.

### 2.3 Created and completed dates
Every task shows "Created: ...". Done tasks also show "Completed: ..." and "Reminder was: ..." if one was set. Tasks migrated from v1 get a creation time recovered from their id when possible; otherwise "unknown". Old done tasks without a completion time show "Completed: unknown". Reopening a task clears its completion time.

### 2.4 Repeating tasks
Rules: Daily, Weekly, Weekdays, Monthly. A repeat **requires a reminder**: the Repeat dropdown is disabled until a reminder exists, and clearing a task's reminder turns repeat off.

How it works: repeating tasks do not recur on their own. When you **complete** one, the app creates a **new task** (fresh id, status To Do, same text/priority/notes/tags, subtasks copied unticked, new "Created" time) with the next reminder. The completed original stays in Completed.

- **Daily** = next calendar day, **Weekly** = +7 days, **Weekdays** = next day that is not Saturday/Sunday (Friday goes to Monday). All keep the same clock time, computed on local calendar fields (not +24h).
- **Monthly** keeps the original day of month and clamps to short months, then recovers: Jan 31 -> Feb 28 (29 in leap years) -> Mar 31; Jan 30 -> Feb 28 -> Mar 30.
- **Early completion**: advances exactly one step from the scheduled time.
- **Overdue completion**: after one step, it keeps stepping until the result is in the future (no small step cap; timestamps are range-checked, so even a rule anchored in 1970 resolves, and a final fallback always returns a slot after now). Completing a daily task 3 days late gives the first slot after now, with no catch-up clones.
- **Snooze** never moves the schedule: snooze, then complete, still uses the original scheduled time. Manually editing the reminder time does reset the schedule (and the monthly day anchor) to the new time.
- Changing the Repeat rule on an existing task changes only the rule.
- **Guards**: completing a task that already has a live spawned occurrence does not spawn again. Reopening a done task (via Status) removes its spawned occurrence **only if it is untouched**: still To Do, with the same text, reminder, priority, notes, tags and subtasks (text and ticks) as when it was spawned (a fingerprint, `nextSig`, is stored on the original). Otherwise the spawn is kept and the link (`nextId`) is also kept, so completing the original again cannot create a duplicate. A toast says which happened ("Removed the untouched next occurrence" or "Kept the next occurrence ..."). Older data without a fingerprint is treated as touched (kept). Undo of a completion removes the spawn.
- Completing shows a toast "Completed. Next: <date>" for repeating tasks.

### 2.5 Search, filters and views
- **Search box**: case-insensitive substring over task text, notes, tags and subtask text. A leading `#` searches tags only (`#wor` matches `work`). A task matched only by its notes or subtasks auto-expands its details once per query change (you can collapse it); when the search is cleared, only the details that search opened collapse again, never ones you opened or toggled. A whitespace-only query is not a filter (no "Clear filters" button, nothing hidden).
- **Dropdown filters**: priority, status, tag (the tag list is built from existing tags). A tag that disappears resets the filter to "All tags". Clicking a tag chip on a task filters by that tag.
- **Views**: All, Today, Overdue, Upcoming, each with a count badge. Views use the task's own reminder and never include done tasks or tasks without a reminder.
  - Today: reminder between 00:00 and 23:59 today (may include times already passed, so Today and Overdue can overlap).
  - Overdue: reminder time has passed.
  - Upcoming: reminder after the end of today.
  - Badge counts ignore the search and other filters; the All badge counts every task, done included.
- Everything combines with AND. "Clear filters" appears when anything is active. Empty states: "No tasks yet. Add one above.", "No tasks match your filters.", "Nothing left to do."
- Today/Upcoming roll over automatically at midnight.

### 2.6 Subtasks, notes and tags
Click the toggle at the end of a task's meta row (`Details`, or `[checkbox] done/total` when subtasks exist) to expand:
- **Subtasks**: type in "Add subtask" and press Enter (up to 100, 200 chars each; at 100 a toast says "Subtask limit reached"). Tick, rename (commits on change or Enter), or delete with x. A progress bar and `n/m` show completion. Subtasks never change the parent's status.
- **Notes**: free text, up to 5000 characters (`maxlength`), saved as you type.
- **Tags**: comma-separated. Each tag is trimmed, lowercased, stripped of a leading `#`, cut to 24 characters, deduplicated; max 8 per task. When something is cut or dropped a toast says "Tags trimmed ...". A tag always gets the same colour (hash into 8 palette slots, per theme).
- The Tags field's list refresh is postponed while another field in the lists has focus, so it never steals focus from Notes or the subtask input; chips update as soon as focus leaves the fields.

### 2.7 Export and import (Data button)
- **Export JSON**: `todo-backup-YYYY-MM-DD.json`, shape `{app:"todo", version:3, exportedAt, tasks:[...]}` containing every field.
- **Export CSV**: `todo-export-YYYY-MM-DD.csv` with columns `id,text,status,priority,tags,created,reminder,completed,repeat,notes,subtasks`. Tags joined with `;`, subtasks as `[x] a | [ ] b`, ISO dates, CRLF line endings, UTF-8 BOM. Cells starting with `= + - @`, tab or CR get a leading `'` to prevent spreadsheet formula injection. CSV is export only; it cannot be imported.
- **Import** (JSON only): choose a file (max 5 MB). It accepts a bare array of tasks or an object with a `tasks` array (v1/v2/v3-shaped tasks are filled with defaults). Invalid entries are skipped and counted; a file with no valid tasks, bad JSON or a wrong shape shows an error and changes nothing. Ids not matching `/^[\w-]{1,40}$/`, and duplicate ids inside the file, get new ids. A preview shows the counts, then pick a mode and Confirm:
  - **Merge** (default): keeps your tasks, adds imported tasks whose id is not already present. Existing ids are skipped (your local copy wins); the preview says how many.
  - **Replace**: discards all current tasks and uses the imported list. A warning shows how many tasks will be replaced.
  - After import, links to occurrences that no longer exist are cleared, and a toast "Imported N tasks" offers Undo.

### 2.8 Undo
- Undoable: **delete**, **complete** (including from a banner; removes any spawned occurrence), **import** (restores the whole previous list). After you press the toast's Undo button, focus moves to the restored task's text (or the new-task field).
- Not undoable: status changes other than completing, edits, priority, reminders, subtasks, notes, tags.
- A toast with an Undo button appears for 6 seconds (paused while the pointer is over it or a toast button is focused). One toast at a time; a new one replaces the old.
- The stack holds the last 20 actions, in memory only (lost on reload). The toast Undo button, `z` and Ctrl/Cmd+Z all undo the **most recent** entry, which may not be the action shown in the toast. With nothing to undo, a "Nothing to undo" toast appears.

### 2.9 Keyboard shortcuts

| Key | Action |
|---|---|
| `n` | Focus the new-task field |
| `/` | Focus search |
| `z` or Ctrl/Cmd+Z | Undo (delete, complete, import) |
| `?` | Open the shortcuts dialog |
| `Enter` or `F2` | With a task's text focused (Tab to it): edit it inline. In the edit field: Enter saves, Esc cancels |
| `Esc` | In search: clear it and leave. In the new-task field: leave. In a dialog: close it |

Single-key shortcuts are off while typing in an input/textarea/select, while any dialog is open, or with Ctrl/Alt/Cmd held. Ctrl/Cmd+Z in a text field is the browser's native text undo.

**Focus is kept across redraws.** The lists are rebuilt on most actions, so every control inside a task carries a stable key (task id plus role, e.g. `tgl`, `prio`, `sc:<subtask>`, `chip:<tag>`). `render()` remembers the focused control and refocuses its equivalent afterwards, including caret position and a half-typed "Add subtask" draft. So Tab to Details and press Enter, tick or delete subtasks, change priority/status, or click a tag chip, and focus stays put. After deleting a subtask focus goes to the next one (or the add field); after deleting a task, to the neighbouring task's text (or the new-task field).

### 2.10 Stats
The Stats dialog shows Total, Active, Done and Overdue counts; completions per week for the last 8 weeks (weeks start Monday, labelled by the Monday date); and the average created-to-completed time (`Xd Yh`, `Xh Ym` or `Xm`). Done tasks with an unknown created or completed time (or completed before created) are excluded and counted ("n tasks, m excluded"); with none eligible it shows a dash.

### 2.11 Theme
The theme button toggles dark/light. First visit follows the OS `prefers-color-scheme`; once you click it, the choice is saved. The theme is applied before first paint to avoid a flash.

## 3. Data and storage

| Key | Contents |
|---|---|
| `todo.tasks.v3` | JSON array of tasks (current) |
| `todo.tasks.v2`, `todo.tasks.v1` | Older data, read only as a fallback; never modified or deleted (rollback path) |
| `todo.tasks.v3.corrupt` | Raw text copy of an unreadable v3 value |
| `todo.theme` | `"light"` or `"dark"` |

**Loading** (`load()`): read v3; if missing read v2, then v1. If nothing exists, start empty. Every entry goes through `normalize()`; invalid entries are dropped, and entries sharing an id get a fresh id for the later ones. If the data came from v2/v1, v3 is written immediately. If v3 is not valid JSON, or parses to something other than an array, the app starts empty and copies the raw text to `todo.tasks.v3.corrupt`; the next save overwrites `v3`, so recover from `.corrupt` by hand (DevTools, Application, Local Storage) before making changes.

UI state (filters, expanded panels, undo stack) is memory only.

### Task field reference

| Field | Type | Notes |
|---|---|---|
| `id` | string | Required. Unique |
| `text` | string | Required, trimmed, max 500 |
| `status` | `todo` / `inprogress` / `done` | Unknown values become `todo` |
| `priority` | `high` / `medium` / `low` | Unknown values become `medium` |
| `createdAt` | ms epoch or null | Recovered from v1 ids when missing |
| `reminderAt` | ms epoch or null | |
| `reminderAck` | boolean | Banner dismissed |
| `completedAt` | ms epoch or null | Kept only when status is `done` |

All time fields (`createdAt`, `reminderAt`, `completedAt`, `repeatFrom`) must be finite numbers between 0 and year 9999 (253402300799999); anything else becomes null on load/import, so Invalid Date cannot arise.
| `notes` | string | Max 5000 |
| `tags` | string[] | Lowercase, max 8, each max 24, deduped |
| `subtasks` | `{id,text,done}[]` | Max 100, text max 200 |
| `repeat` | null / `daily` / `weekly` / `weekdays` / `monthly` | Kept only if `reminderAt` is set |
| `repeatDay` | 1..31 or null | Day-of-month anchor for monthly |
| `repeatFrom` | ms epoch or null | Scheduled time of this occurrence; snooze does not change it. Defaults to `reminderAt` |
| `nextId` | string or null | Occurrence spawned when this one was completed |
| `nextSig` | string or null | Fingerprint of that occurrence as spawned; used on reopen to tell whether it was edited. Only kept when `nextId` is set |

## 4. Developer guide

Everything is in one IIFE in the `<script>` block of `index-v3.html`. Keep it dependency-free and one file.

**State**: a single in-memory `tasks` array, plus `filters`, `expanded`, `autoOpened`, `undoStack`, `notified`, `pendingFocus`, `pendingImport`. Id- or tag-keyed maps (`expanded`, `autoOpened`, `notified`, and the `seen` maps) are `Object.create(null)`, so ids such as `constructor` or a tag `__proto__` are safe. Mutations call `save()` then `render()` (and usually `tick()`).

**Key functions**
- `normalize(t, strictId)`: the single validation layer, shared by `load()` and import. Builds a clean task from explicit fields only (unknown keys are dropped) or returns `null`.
- `load()` / `save()` / `writeTasks()`: storage and migration. A failed write shows one toast ("Could not save — storage full or blocked") per failure streak; a later successful write re-arms it.
- `captureFocus` / `restoreFocus` / `focusSoon(id, fk)` / `focusTask`: focus preservation. Give any new focusable control inside a task a `data-fk` key. `renderSoon(force)` is the deferred render (skipped while a list field has focus unless forced; it runs when focus leaves the lists).
- `addTask`, `setStatus` (the single completion path, marked `UNDO HOOK`), `setReminder(id, ms, snooze)`, `setRepeat`, `setTags`, `addSubtask`, `editText`, `removeTask`.
- `stepOnce` / `nextOccurrence` / `spawnNext`: repeat logic on local calendar fields.
- `matches(t, f, now)`, `visibleTasks()`, `viewCounts()`: search, filters, views.
- `render()`: **rebuilds both lists from scratch** every time via `buildItem` / `buildDetails`, then applies `pendingFocus`. `syncToolbar()` rebuilds the tag select only when the tag set changed so an open select keeps focus.
- `tick()`: runs every 5 s; builds due banners, sends notifications, and re-renders when the overdue set or the calendar day changes (skipped while typing in a list field).
- `pushUndo` / `undo` / `showToast`; `exportJSON` / `exportCSV` / `parseImport` / `applyImport`; `computeStats` / `renderStats`; one document-level `keydown` handler.

**Safety rule**: all user text is written with `textContent` / `createElement`, never `innerHTML`, and there are no inline handlers. Keep it that way.

**How to extend**
- *Add a task field*: add it to the task literals in `addTask` and `spawnNext`, to `normalize()` (validation and default), to the field comment near the top, and to `exportCSV` if wanted. Consider bumping the key (`todo.tasks.v4`) and adding the old key as a fallback in `load()`. Old keys are read, never deleted.
- *Add a status*: add to `STATUSES`; add CSS (`li.<value>` border colour); check places that special-case `"done"` (`render`, `matches`, `isDue`, `setStatus`, stats).
- *Add a priority*: add to `PRIORITIES` (with `rank`) and a `select.p-<value>` CSS rule.
- *Add a repeat rule*: add to `REPEATS` (value and label), then add a branch in `stepOnce`. Validation, dropdowns and labels pick it up automatically.
- *Add a shortcut*: add a branch to the `keydown` handler (after the field/dialog guards), and a row in the `#dlgHelp` table.
- *Add a tag colour*: tags hash into 8 slots (`tag-c0..c7`), defined as CSS variables in both theme blocks.

## 5. Known limitations

- **Storage is browser-local only**: no sync, no cross-tab updates (two tabs overwrite each other; last write wins), and clearing site data deletes everything. Back up with Export JSON.
- A failed save (storage full or blocked) shows a toast once; the changes stay in memory only and are lost on reload.
- **Reminders and notifications need the page open** (5 s polling). No background or push delivery. A reload re-sends one notification for each still-due, un-dismissed task.
- **DST**: repeat times are built from local calendar fields, so a time that does not exist (spring-forward gap) can shift by an hour.
- **Deleted tasks are not in stats** (weekly counts and averages use current tasks only). Undoing a delete restores it to the stats.
- **Toast under dialogs**: the toast is a normal fixed element and a modal dialog sits above it, so toasts raised while a dialog is open (for example "Nothing to undo") are covered until it closes.
- Undo covers only delete, complete and import, holds 20 entries, and is lost on reload. The Undo button always undoes the newest entry.
- Reopening a done repeating task removes its spawned next occurrence only if it is untouched (see 2.4); otherwise it is kept. Reopening does not restore a changed reminder.
- Undo restores a whole earlier snapshot of the affected task, so it can overwrite edits made to that task since.
- A deferred tag-chip refresh waits until focus leaves the list fields, and a half-typed subtask in a field you have left is discarded when the list redraws.
- A reopened task whose reminder is in the past immediately shows as overdue.
- Reminder time cannot be edited on done tasks (shown as "Reminder was").
- CSV cannot be imported; JSON import has a 5 MB limit; import only reads JSON.
- Task/subtask/notes/tag limits (500 / 200 / 5000 / 8 tags x 24 chars / 100 subtasks): typed input is stopped by `maxlength`; tag and subtask overflow shows a toast. Pasted text is cut by the browser silently, and JSON import/load truncate silently.
- No due dates separate from reminders, no categories beyond tags, no drag-to-reorder.

## 6. Manual test checklist

Use DevTools, Application, Local Storage to inspect keys.

**Migration and storage**
- [ ] v2-only data loads and writes `todo.tasks.v3`; v1-only data migrates; v2/v1 keys untouched.
- [ ] Corrupt v3 JSON starts empty and keeps the raw text in `todo.tasks.v3.corrupt`.
- [ ] Reload preserves every field.

**Reminders**
- [ ] Past reminder shows red "overdue", banner, and (if permitted) one notification.
- [ ] Snooze moves it +10 min; Dismiss hides the banner; Mark done completes it.
- [ ] Banner still shows when filters hide the task.

**Repeats**
- [ ] Daily/weekly/weekdays correct (Friday weekday -> Monday).
- [ ] Monthly Jan 31 -> Feb 28/29 -> Mar 31; Jan 30 -> Feb 28 -> Mar 30.
- [ ] 3 days overdue completes to the first slot after now, no clones; early completion advances one step.
- [ ] Snooze then complete does not shift the schedule.
- [ ] Complete, reopen, complete gives no duplicate; reopen removes the earlier spawn only if untouched (edit the spawn's notes first: it is kept, with a toast).
- [ ] Clearing the reminder resets repeat and disables the dropdown.
- [ ] Spawn has subtasks unticked and keeps tags/notes. Banner "Mark done" also spawns.

**Search, filters, views**
- [ ] Query matches text, notes, tags, subtasks; `#tag` matches tags only.
- [ ] Filters combine; Today/Overdue/Upcoming correct; badge counts update.
- [ ] A vanished tag resets the tag filter; typing in search keeps focus.
- [ ] Subtask-only match auto-expands the parent; empty-state text; Clear filters resets.

**Subtasks, notes, tags**
- [ ] Add/tick/rename/delete update `n/m`.
- [ ] Notes typing keeps focus and survives reload.
- [ ] Chips coloured in both themes, same tag same colour; chip click filters.
- [ ] Duplicates, leading `#` and mixed case normalize.
- [ ] `<script>` in text, notes or tags renders literally.

**Export and import**
- [ ] JSON export then Replace import round-trips exactly.
- [ ] Merge skips existing ids with correct preview counts.
- [ ] Non-JSON, wrong shape, no valid tasks, and over 5 MB each show an error and change nothing.
- [ ] Mixed valid/invalid imports the valid ones and reports the skipped count.
- [ ] v2-shaped file imports with defaults; duplicate ids fixed.
- [ ] CSV quoting correct and a cell starting with `=` is neutralized.
- [ ] Undo after import restores the previous list.

**Undo and shortcuts**
- [ ] Delete toast, Undo restores position, subtasks, notes.
- [ ] Undo of a repeat completion removes the spawn and restores the original.
- [ ] Toast pauses on hover; a second action replaces it.
- [ ] `z` / Ctrl+Z work outside fields; native undo inside text fields.
- [ ] `n` and `/` focus without typing the character.
- [ ] Shortcuts inert while typing, during inline edit, or with a dialog open.
- [ ] `?` opens help; Esc closes dialogs and clears search.

**Stats**
- [ ] Weekly bars match completion dates.
- [ ] Average ignores unknown dates and shows the excluded count; empty state shows a dash with no divide-by-zero.

**Keyboard and focus**
- [ ] Tab to Details, Enter: focus stays on the toggle. Tick/delete subtasks, change priority/status, click a chip, toast Undo: focus is not lost.
- [ ] Tab to a task's text, F2 or Enter edits it; Enter saves and keeps focus on the text.
- [ ] Type tags, Shift+Tab to Notes and keep typing: focus and notes are not disturbed.
- [ ] Add with empty text keeps reminder/tags/repeat, refocuses and shows a hint.

**General**
- [ ] Both themes render all elements (including dialogs and tag chips).
- [ ] Layout holds at about 375 px wide.
- [ ] No console errors.
