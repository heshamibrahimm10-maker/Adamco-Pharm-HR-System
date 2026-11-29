# Talent Management Fighters — Adamco Pharm

A team workspace for the OD, Talent Management, Performance Management, L&D and C&B sections.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole system in one file: HTML, CSS and JavaScript, with the logo embedded as base64 |
| `starter.json` | Starter data (382 records): employees, competencies, tasks, team and forms |
| `starter-sheets.json` | The 26 sheets from the four workbooks for the Sheets library (sensitive columns removed) |
| `README.md` | This file |

## Running it

- **On claude.ai (current setup):** the page runs on claude.ai, which provides 4 services through `window.claude.use(...)`:
  - `db`: the shared live database (collections and documents, `onSnapshot`)
  - `user`: identifies the current user (`id`, `isOwner`, `can`)
  - `sample`: the AI tool that checks and suggests KPIs (`sample.json(prompt)`)
  - `downloads`: saves Excel files to the computer
- **On your own server:** you need to replace these 4 services with your own API. See "Moving to your server" below.

## Code structure (`index.html`)

The JavaScript is a single `<script>` block at the end of the file, in this order:

1. **Helpers**: `esc` (prevents HTML injection), `fmtD`, `num`, `pct`, `norm`, `safeId`, `rid`.
2. **Constants**: `MODS` (OD, TM, PM, L&D, C&B), `COUNTRIES`, `LEVELS`, `TSTAT`, `PERSP` (BSC), `KSTAT`, `ODK` (the 6 Global Excellence deliverables).
3. **Data model `COL`**: the database collection names.

   | Key | Collection | Contents |
   |---|---|---|
   | tasks | `tasks` | Tasks: title, module, assignees[], priority, status, start, due, checklist[], comments[] |
   | emps | `employees` | Employees (document ID = code), with `od{}` (deliverables) and `tm{}` (talent) |
   | kpis | `kpis` | KPIs, with `ai{}` (the AI review result) |
   | kpir | `kpireviews` | AI review of a full KPI set per employee or job title |
   | tna | `tna` | Training needs |
   | trainings | `trainings` | Training plan: participants[] (codes), costs, month |
   | benefits | `benefits` | Benefits register |
   | forms / subs | `forms` / `submissions` | HR forms and their submissions |
   | team | `team` | Team members (`uid` links each one to their account) |
   | sheets | `sheets` + `sheets/{id}/chunks/c{n}` | Sheets library (rows split into chunks of about 180 KB) |
   | comps | `competencies` | Competency framework |
   | — | `data/users/{uid}/todo` | Private personal list for each user |
   | — | `meta/seed` | Flag that the starter data has been loaded |

4. **Modal and toast**: `modal()`, `close()`, `busy()`.
5. **Fields**: `F()` defines a field; `fld()` draws it; `readF()` reads and validates it. Field types: text, textarea, number, date, month, select, list, emp, team, mods, check, parts.
6. **Entities `ENT`**: the field definitions for each screen (emps, kpis, tna, trainings, benefits, team, tasks, odimp, tmimp). Entities that have `imp` use a custom function when importing.
7. **Saving `saveEnt()`**: a single save function for every entity. It fills in the employee details automatically and marks the AI review as stale when the KPI changes.
8. **Excel**:
   - `openImport`, `drawImport` and `runImport` handle uploading any sheet to any screen, with automatic column matching (`guess` + `ALIAS`).
   - `storeRows` saves the original sheet to the library.
   - `exportX` exports any table.
9. **AI**:
   - `aiKpi`: checks one KPI (SMART, formula, target, BSC perspective) and proposes an improved version.
   - `aiSet`: reviews the full set (weights = 100%, balance, duplicates, missing KPIs).
   - `openSuggest`: suggests KPIs for a job title.
   - The prompts are in `SYS` and inside these functions. You can edit them to match your policy.
10. **Screens `V`**: dashboard, tasks, employees, od, talent, performance, learning, cb, forms, library, team. Each is a function that returns HTML.
11. **Render and routing**: `render()` and `route()`. Each screen has its own `#hash` in the URL.
12. **Events `A`**: every button carries `data-a="actionName"`, and all buttons are handled by a single listener. There are also listeners for input, change and drag & drop on the task board.
13. **Startup**: connects the 4 services, subscribes to each collection live, and on the owner's first visit calls `maybeSeed()`, which loads `starter.json` and `starter-sheets.json`.

## Moving to your server (Windows Server + PostgreSQL + Flask)

1. Create a table for each collection, or one `documents(path TEXT PRIMARY KEY, data JSONB, updated_at)` table that works the same way.
2. Write a small `db` object in JS that has the same interface (`doc(path).get/set/update/delete`, `collection(path).onSnapshot`) and calls a Flask API. Live updates can use polling every few seconds or WebSocket.
3. `user`: from your own login (session).
4. `sample`: a Flask endpoint that calls the Claude API (`claude-sonnet-5-5` or `claude-opus-5-5`) with the same prompt and returns JSON.
5. `downloads`: replace it with a normal `<a download>` link.

The rest of the code (screens, import, export, rules) stays the same.

## Permissions on claude.ai

From the page's Share menu, give each team member **Contributor** or Editor access. Then add them in the Team screen, and each person presses "This is me".
