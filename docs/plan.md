# todui — CalDAV-backed terminal TODO app (C++ / FTXUI)

A simple terminal UI (TUI) for managing TODOs stored on a CalDAV server
(Nextcloud), interoperating with Apple Reminders (via existing CalDAV setup).
Built in C++ as a learning + portfolio project, with a clean separation between
sync logic and UI.

---

## 1) Context & goals

### Context

- Primary “phone client”: Apple Reminders on iPhone
- Primary “desktop client”: Linux terminal (Fedora 43)
- Server: self-hosted Nextcloud (CalDAV/WebDAV)
- Current working bridge: Apple Reminders ↔ Nextcloud via CalDAV (already
  functioning)
- We want: a terminal-first experience (TUI) that reads/writes the same tasks

### Goals

- TUI to browse lists, browse tasks, create/edit/complete/delete tasks
- Sync with Nextcloud over CalDAV
- Fast + responsive UI (local cache)
- Conflict-safe updates

### Out of scope

- recurrence rules (RRULE)
- alarms
- subtasks / task hierarchies
- attachments
- rich metadata and custom Apple fields

---

## 2) What we are syncing (mental model)

### Tasks on CalDAV

- Tasks are stored as iCalendar data containing `VTODO` components.
- Each task typically corresponds to a calendar object resource (a small `.ics`
  payload) in a CalDAV collection.

### Target interoperability subset

Start with the shared “lowest common denominator” that Apple Reminders +
Nextcloud already handle:

- UID (stable identifier)
- SUMMARY (title)
- STATUS (NEEDS-ACTION / COMPLETED)
- DUE (optional)
- DESCRIPTION / NOTES (optional)
- DTSTAMP / LAST-MODIFIED (if present)
- ETag (HTTP-level versioning)

---

## 3) CalDAV operations we need (minimum viable)

### Core WebDAV / CalDAV methods

- `PROPFIND`: discover principal + collections (task lists/calendars)
- `REPORT (calendar-query)`: retrieve VTODO objects from a collection
- `GET`: fetch a specific object (optional if REPORT returns calendar-data)
- `PUT`: create/update a task by uploading `.ics`
- `DELETE`: delete a task

### Concurrency control

- Use ETag values returned by server
- For updates: `If-Match: "<etag>"` on `PUT` / `DELETE`
- If ETag mismatch: mark conflict and require user decision (keep local vs keep
  remote)

### Incremental sync (later)

- Add sync-token based syncing if available (server-dependent)
- V1: ETag-based cache + “re-fetch collection list + tasks” is acceptable

---

## TUI UX proposal (using FTXUI)

### Layout

- Left: list selector (task lists / calendars)
- Middle: task list (filtered to selected list)
- Right: task detail/editor (optional)
- Bottom: status bar with key hints + sync state/errors

### Keybindings (suggested)

- Navigation:
  - `j/k` move up/down
  - `g/G` top/bottom
  - `Tab` switch panes (Lists ↔ Tasks ↔ Details)

- Actions:
  - `a` add task
  - `e` edit selected
  - `Space` toggle complete
  - `d` delete selected
  - `/` search/filter
  - `r` refresh / sync now
  - `q` quit

- Feedback:
  - status line: “Syncing…”, “Last sync: …”, “Auth failed”, “Conflict: …”

### Responsiveness strategy

- UI reads/writes local store immediately (“optimistic UI”)
- Sync runs in a worker thread
- Results/errors are sent back via a thread-safe event queue
- UI thread periodically drains queue and re-renders

---

## Configuration & secrets

### Config file (example)

Location:

- `~/.config/todui/config.toml`

Fields:

- `server_base_url` (e.g. `https://example.com`)
- `caldav_base_url` (optional override, e.g.
  `https://example.com/remote.php/dav`)
- `username`
- `password` (prefer an app password)
- `default_collection` (optional)
- `tls_verify` (default true)
- `sync_interval_seconds` (optional; 0 = manual)

### Credentials storage

- V1: allow password in config for convenience (warn users)
- Better: integrate with system keyring (optional milestone)
- Always use HTTPS

---

## Milestones (implementation plan)

### Milestone 0 — Validate with curl (1–2 hours)

Confirm endpoints + server behavior before coding:

- PROPFIND principal/collections
- REPORT calendar-query for VTODO
- PUT a test VTODO
- DELETE it

Outcome:

- Known-good requests/responses saved in `docs/http_samples/`

### Milestone 1 — Headless CLI (no TUI)

Implement:

- config load
- list collections
- pull tasks into memory
- add/complete/delete tasks remotely

CLI examples:

- `todui lists`
- `todui pull`
- `todui add "Buy chain lube" --due 2026-01-02`
- `todui done <uid>`
- `todui delete <uid>`

Outcome:

- Proves CalDAV + VTODO end-to-end

### Milestone 2 — Local cache + ETag correctness

Add SQLite store:

- persist tasks, href, etag
- update workflow uses `If-Match` with stored etag
- detect conflicts cleanly

Outcome:

- Fast local listing and correct remote update semantics

### Milestone 3 — FTXUI TUI

Build UI on top of local store + action dispatcher:

- list pane
- task pane
- add/edit modal
- status bar

Outcome:

- Usable daily driver in terminal

### Milestone 4 — Sync polish

- periodic sync / manual refresh
- improved conflict UI (diff view or simple “choose local/remote”)
- optional sync-token support if server supports it

---

## 10) Testing strategy

### Unit tests

- iCalendar codec:
  - parse minimal VTODO
  - serialize minimal VTODO
  - round-trip tests (parse → serialize → parse)

- Store:
  - insert/update/delete semantics
  - dirty flag and conflict flag behavior

### Integration tests

- Run against a test Nextcloud instance (local or staging)
- Record known-good HTTP samples for regression comparisons
- Optional: “record/replay” harness for deterministic tests

---

## 11) Logging & troubleshooting

### Debug logging

- Add a verbose HTTP log mode:
  - request method + URL
  - status codes
  - response headers (especially ETag)
  - XML bodies (when debugging PROPFIND/REPORT)

### Common issues to handle gracefully

- `401 Unauthorized`: wrong credentials / missing app password
- `207 Multi-Status`: normal for PROPFIND/REPORT; parse correctly
- TLS errors: misconfigured certs; do not disable verify by default
- Apple/Nextcloud field differences: restrict to minimal subset first

---

## 12) Known risks / open questions

### Risks

- Apple Reminders interop quirks: stick to fields already proven working in your
  existing setup
- Date/time handling (floating vs UTC): keep it simple at first (store UTC in
  VTODO)
- Server-specific behavior: CalDAV discovery and collection URLs can vary

### Open questions

- Do we need to support multiple collections (lists) in v1? (Probably yes)
- Should we be offline-first (outbox), or online-only initially?
- What’s the desired conflict UX? (simple prompt vs diff)

---

## 13) Definition of “done” for v1

A developer can:

- Configure server + credentials
- See all task lists
- Select a list
- View tasks
- Add/edit a task (title + due + notes)
- Mark complete/incomplete
- Delete a task
- Sync safely (no silent overwrites; conflict detection works)
- Use it daily from terminal without feeling laggy
