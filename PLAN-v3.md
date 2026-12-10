# To-Do v3: Implementation Spec

Target file: `index.html` (started as a copy of the old v2 file, now removed; see git history). Constraints: one file, no dependencies, `textContent` only (never `innerHTML`), no inline `onclick`.

Features: (1) repeating tasks, (2) search/filters/quick views, (3) export/import, (4) subtasks/notes/tags, (5) undo + shortcuts + stats.

## 1. Data model and storage

Storage key `todo.tasks.v3` (JSON array). Fall back to reading `todo.tasks.v2`, then `todo.tasks.v1`. Tags have no registry: a tag is a normalized string whose colour comes from a hash of the name into 8 palette slots.

```
{ id, text, status, priority, createdAt, reminderAt, reminderAck, completedAt,  // unchanged from v2
  notes: "",                  // string, max 5000
  tags: [],                   // lowercase strings, max 8, each max 24, deduped
  subtasks: [{id, text, done}],  // max 100, text max 200
  repeat: null | "daily"|"weekly"|"weekdays"|"monthly",
  repeatDay: null | 1..31,    // original day-of-month anchor (Jan 31 -> Feb 28 -> Mar 31)
  repeatFrom: null | ms,      // scheduled time of THIS occurrence; snooze does not change it
  nextId: null | string }     // id of the occurrence spawned when this one was completed
```

Constants: `REPEATS` (daily, weekly, weekdays, monthly with labels); `TAG_COLORS` = 8 classes `tag-c0..c7` defined as light and dark CSS variables in both theme blocks.

### normalize(t)
Single validation function shared by `load()` and import. Returns `null` if `t` is not an object, `text` is not a non-empty string, or `id` is not a string. Applies v2 defaults (status, priority, `createdAt` via `guessCreated`, `completedAt` only when done). Normalizes: `notes` (string else ""), `tags` via `normTag()` (trim, lowercase, strip leading `#`, truncate, dedupe, cap), `subtasks` (keep entries with string `text`, generate id if missing, coerce `done` to boolean), `repeat` (kept only if in `REPEATS` and `reminderAt !== null`), `repeatFrom` (default `reminderAt`), `repeatDay` (default `new Date(repeatFrom).getDate()`), `nextId` (string else null). Strict-id mode for import: ids must match `/^[\w-]{1,40}$/` else generate a new id. Text clamped to 500 chars. Build results from explicit fields only (drops unknown keys).

### load() migration
1. Read v3; if absent read v2, then v1. 2. No key: `[]`. 3. JSON parse failure on v3: copy raw string to `todo.tasks.v3.corrupt` before returning `[]`. 4. Map through `normalize`, drop nulls. 5. If data came from v2/v1, `save()` immediately to write v3. Never delete old keys (rollback path).

### UI state (in memory only)
`filters = {q:"", prio:"all", status:"all", tag:"all", view:"all"}`, `expanded = {}`, `undoStack = []`, `pendingFocus = null`.

## 2. UI layout

- **Header:** h1, then `Stats`, `Data`, `?`, theme (ghost buttons).
- **Add form:** existing row plus a second `.row` with a Repeat `<select>` ("Does not repeat" + 4 rules, disabled while the reminder field is empty; re-evaluated on reminder `input`/`change` and on Clear), a Tags text input (`placeholder="tags, comma separated"`, `list="tagList"`) and `<datalist id="tagList">` rebuilt in `render()`.
- **Toolbar** `<section id="toolbar">` between add form and alerts. Line 1: search `<input type="search" id="q">`, priority select (All + PRIORITIES), status select (All + STATUSES), tag select (All tags + union), `Clear filters` ghost button visible only when a filter is active. Line 2: view tabs `All | Today | Overdue | Upcoming` as `<button aria-pressed>` with count badges (counts computed from all tasks, ignoring other filters).
- **Task item:** tag chips after the text in `.top` (button, hash-coloured, click sets `filters.tag`). Meta row gains the repeat select (active tasks) or `🔁 Weekly` text (done tasks), and a `.tgl` button at the end: `▸ ☑ 2/5` if subtasks exist, else `▸ Details`; toggles `expanded[id]`. Expanded `.details` block: checklist (checkbox, text, small ×) with progress bar, "Add subtask" input (Enter adds), notes `<textarea>`, tags input (comma-joined; commits on change/Enter).
- **Dialogs:** native `<dialog>` with shared CSS and an `openDialog(dlg)` helper: `#dlgData` (Export JSON, Export CSV, Import chooser, import preview), `#dlgHelp` (shortcuts), `#dlgStats`.
- **Toast:** `<div id="toast" role="status" aria-live="polite">` fixed bottom-center with message span, `Undo` button, × button.

## 3. Function changes

New helpers: `normalize`, `normTag`, `tagClass(name)`, `newSubId`, `startOfDay`, `endOfDay`, `daysInMonth(y,m)`, `matches(t,f,now)`, `visibleTasks()`, `viewCounts()`, `nextOccurrence(from,rule,day,now)`, `spawnNext(t)`, `snapshot(t)` (JSON deep copy), `pushUndo`, `undo`, `showToast`, `exportJSON`, `exportCSV`, `csvCell`, `download(name,mime,text)`, `parseImport(text)`, `applyImport(mode)`, `buildDetails(task)`, `focusSoon(selector)`, `computeStats()`, `renderStats()`.

Changed:
- `load()`/`save()` as above.
- `addTask(text, priority, reminderAt, repeat, tags)`: `repeat` only if `reminderAt` set; `repeatFrom = reminderAt`, `repeatDay = new Date(reminderAt).getDate()`. If the new task is hidden by filters, toast "Added (hidden by filters)" and do not auto-clear filters.
- `setReminder(id, ms, snooze)`: user edit sets `repeatFrom = ms`, `repeatDay` from `ms`; `ms === null` sets `repeat = null`. Snooze passes `true` and leaves `repeatFrom`/`repeatDay` alone (the snooze button in `renderAlerts` must pass `true`).
- `setStatus(id, value)`: to done: set `completedAt`; if `t.repeat` and `t.nextId` does not point to an existing task, `spawnNext(t)`. From done to other: clear `completedAt`; if `nextId` points to an existing task that is not done, remove it; clear `nextId`. Spawn happens before `pushUndo`. Keep the completion path as one clearly marked block with a `// UNDO HOOK` comment.
- `removeTask`: records index + snapshot for undo (batch C).
- `buildItem`: chips, repeat select, toggle, `.details`; textContent/createElement only; keeps `li.overdue`.
- `render()`: compute `visibleTasks()`, split active/done, sort with existing `sortActive`/`sortDone`. Completed section shown only if filtered done tasks exist; count is the filtered count. Empty text "No tasks match your filters." when `tasks.length > 0` and nothing visible. Rebuild toolbar tag select and datalist only when the tag-set signature changed (so an open select keeps focus). Reset selected tag to All if it no longer exists. Apply `pendingFocus` after building.
- `tick()`: change-detection signature also includes `startOfDay(now)` so Today/Upcoming roll over at midnight.
- `renderAlerts`: unchanged except snooze flag. Alerts ignore filters.

## 4. Feature specs and edge cases

### Repeats
`nextOccurrence(from, rule, day, now)` works on local calendar fields via `new Date(y, m, d, h, mi)`; never add 86400000 ms.
- daily: day+1. weekly: day+7. weekdays: day+1 repeated while Sat/Sun (Friday -> Monday). monthly: `new Date(y, m+1, min(repeatDay, daysInMonth(newY,newM)), h, mi)`; never `setMonth`.
- Advance rule: one mandatory step from `repeatFrom`, then keep stepping while result `<= now` (cap 1000). Early completion advances exactly one step; a task 3 days overdue skips missed slots to the first slot strictly after now. `repeatDay` carried through each step prevents drift.
- `spawnNext(t)`: new id, `createdAt = now`, same text/priority/notes/tags/repeat/repeatDay, subtasks copied with `done:false` and new ids, `status = "todo"`, `reminderAck = false`, `completedAt = null`, `nextId = null`, `reminderAt = repeatFrom = next`. Push to end of array. Set `t.nextId = newTask.id`.
- Double-spawn guard: do not spawn if `nextId` refers to an existing task.
- Repeat requires a reminder; clearing the reminder resets repeat to none and disables the dropdown. Changing the rule on a live task changes `repeat` only. Known limitation: DST spring-forward gap may shift the hour by one.

### Search, filters, views
- Search: `input` updates `filters.q`, calls `render()`. Case-insensitive substring over text, notes, tags and subtask text. A leading `#` matches tags only.
- Priority/status/tag filters are exact; all ANDed with the view.
- Views use the parent's `reminderAt` only; done tasks excluded from Today/Overdue/Upcoming. All = everything. Today = `startOfDay <= reminderAt <= endOfDay`. Overdue reuses `isDue()`. Upcoming = `reminderAt > endOfDay(now)`. Today and Overdue may overlap (intentional).
- Filters apply to parents only. A parent matching only via subtask/notes is shown with `expanded` auto-set. Subtask completion never changes parent status or overdue state.

### Subtasks, notes, tags
Subtask toggle/add/delete/rename call `save()` + `render()`. Notes textarea `input` writes `t.notes` and `save()` only (no render, keeps focus). After adding a subtask set `pendingFocus` to that task's subtask input. Tag commit: split on `,`, `normTag` each, dedupe, cap 8. Progress `n/m`; no badge when `m == 0`.

### Export / import
- JSON export: `{app:"todo", version:3, exportedAt:<ISO>, tasks:[...]}`, file `todo-backup-YYYY-MM-DD.json`; Blob + object URL + temporary `<a download>`, then `revokeObjectURL`.
- CSV export: columns `id,text,status,priority,tags,created,reminder,completed,repeat,notes,subtasks`; tags joined `;`; subtasks as `[x] a | [ ] b`; ISO dates or empty; CRLF line endings; BOM prefix; quote cells containing `"`, `,` or newline (`""` escaping); neutralize formula injection (cell starting with `= + - @` or tab/CR gets a leading `'`).
- Import: pick file; reject > 5 MB; `JSON.parse` in try/catch (inline error, change nothing); accept bare array or object with `tasks` array, else error; run each entry through `normalize` in strict-id mode; regenerate duplicate ids within the file; if zero valid from a non-empty file, error and change nothing; otherwise preview (valid count, skipped invalid count, for Merge how many ids exist locally); Merge/Replace radios (default Merge), Confirm button; Replace shows warning "Replaces all N current tasks (undoable)".
- Merge: append valid tasks whose ids are not present (local copy wins; count duplicates skipped). Replace: `tasks = imported`. After applying: null out dangling `nextId`, clear `notified`, `save()`, `render()`, `tick()`, close dialog, toast "Imported N tasks" with Undo (whole-array snapshot entry kind `all`).

### Undo (batch C)
`undoStack` up to 20 entries `{label, removed:[{task,index}], modified:[snapshot], added:[ids]}` plus `{all: prevTasks}` for import. `undo()` pops and reverses: remove `added` ids, replace `modified` by id, re-insert `removed` at stored index (clamped), delete `notified[id]` for affected ids, `save()`, `render()`, `tick()`, toast "Undone". Recorded: delete (`removed`); complete from any path including alert "Mark done" (`modified` pre-change snapshot, `added:[spawnedId]` if spawned); completion toast reads "Completed. Next: <date>" when spawned. Toast: one at a time, auto-hides after 6 s, timer pauses while pointer over it or a toast button focused; a new action replaces the toast but keeps older stack entries. Toast Undo and the Z shortcut both run `undo()`. Z works whenever the stack is non-empty; if empty show "Nothing to undo". Other edits are not undoable.

### Shortcuts
One `keydown` handler on `document`; return early if `e.isComposing`, a modifier held (except Ctrl/Cmd+Z), target is input/textarea/select/contenteditable, or a `<dialog>` is open. Ctrl/Cmd+Z in a text field falls through to native undo; outside, call `undo()` + `preventDefault()`.
`n` focus `#newTask` (preventDefault); `/` focus `#q` (preventDefault); `z` or Ctrl/Cmd+Z undo; `?` open help; Esc in `#q` clears query, re-renders, blurs; Esc in `#newTask` blurs.

### Stats
`computeStats()`: counts (total, active, done, overdue); completed per week for last 8 weeks (weeks start Monday, local; label = Monday's date; bars are divs with width as % of max plus text count); average created-to-completed using only done tasks with both timestamps non-null and `completedAt >= createdAt`, formatted `Xd Yh` / `Xh Ym` / `Xm`, with "n tasks, m excluded (unknown dates)", and "—" when none eligible. Limitation: deleted tasks are not counted.

## 5. Build order

**Batch A:** retitle `My To-Do v3`, `KEY=todo.tasks.v3`; `normalize`/`normTag`/new-field defaults; rewrite `load()`/`save()`; dialog CSS, `openDialog`, `#dlgData`, `Data` button; export/import; toolbar markup/CSS, `filters`, `matches`, `visibleTasks`, `viewCounts`, event wiring, `render()` update with tag-select rebuild and empty-state text; midnight key in `tick()`. A also defines tag colour variables, `tagClass`, and the `tags` default. Contract: app behaves like v2 plus working toolbar; export includes every v3 field.

**Batch B:** `REPEATS`, `nextOccurrence`/`spawnNext`; change `setReminder` (+ snooze button), `addTask`, `setStatus` (with `// UNDO HOOK`); Repeat select and Tags input in add form; `buildItem` chips/repeat select/toggle/`buildDetails`; `expanded`, `pendingFocus`/`focusSoon`; search-match auto-expand; CSS for chips, progress bar, details.

**Batch C:** toast markup/CSS, `pushUndo`/`undo`/`showToast`; hook `removeTask`, the `// UNDO HOOK` in `setStatus`, and `applyImport`; keydown handler and help dialog; stats dialog with `Stats` and `?` header buttons; full regression pass.

## 6. Manual test checklist

**Migration/storage:** v2-only data loads and writes `todo.tasks.v3` with tasks intact; v1-only data migrates; corrupt v3 JSON starts empty and keeps raw copy in `todo.tasks.v3.corrupt`; v2/v1 keys untouched; reload preserves every field.

**Repeats:** daily/weekly/weekdays correct (Fri weekday -> Mon); monthly Jan 31 -> Feb 28/29 -> Mar 31, Jan 30 -> Feb 28 -> Mar 30; 3-days-overdue completes to first slot after now with no clones; early completion advances one step; snooze then complete does not shift schedule; complete/reopen/complete gives no duplicate and reopen removes the earlier spawn; clearing reminder resets repeat and disables dropdown; spawn has subtasks unticked and keeps tags/notes; alert "Mark done" also spawns.

**Search/filters/views:** query matches text, notes, tags, subtasks; `#tag` tags only; filters combine; Today/Overdue/Upcoming correct and counts update; vanished tag resets selection; typing in search keeps focus; matching subtask auto-expands parent; empty-state message; Clear filters resets; due banner shows even if filters hide the task.

**Subtasks/notes/tags:** add/tick/rename/delete update n/m; notes typing keeps focus and survives reload; chips coloured in both themes, same tag same colour; chip click filters; duplicates, leading `#`, mixed case normalize; `<script>` in text/notes/tag renders literally.

**Export/import:** JSON export then Replace import round-trips exactly; Merge skips existing ids with correct preview counts; non-JSON, wrong-shape, empty-valid and oversized files each error and change nothing; mixed valid/invalid imports valid ones and reports skipped; v2-shaped file imports with defaults; duplicate ids fixed; CSV quoting correct and `=` cell neutralized; undo import restores previous list.

**Undo/shortcuts:** delete shows toast and Undo restores position, subtasks, notes; undo of repeat completion removes the spawn and restores the original; toast pauses on hover and a second action replaces it; Z/Ctrl+Z work outside fields, native undo inside text fields; N and `/` focus without typing the character; shortcuts inert while typing, during inline edit, or with a dialog open; `?` opens help; Esc closes dialogs.

**Stats:** weekly bars match completion dates; average ignores unknown dates and shows excluded count; empty state shows "—" with no divide-by-zero.

**General:** both themes render all new elements; layout holds at ~375px; no console errors.
