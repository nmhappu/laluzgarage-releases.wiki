# Activity Log

The activity log is an admin-only, newest-first feed of who created, edited or deleted job cards, vehicles, customers, parts, team members and settings. Entries are written only by the `logActivity` Cloud Function; the apps only read them. The server pre-formats values, so the client mostly arranges and labels what it receives.

Source: `data/repository/ActivityRepository.kt`, `ActivityEntry`, and the activity screens in `ui/settings/`; server side `functions/activity.js`. Related: [Settings](Settings), [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

## Who writes it

`logActivity` triggers on every document write in the logged collections. Rules: read admin only, write never.

| Collection | Kind |
| :--- | :--- |
| `serviceRecords` | job |
| `vehicles` | vehicle |
| `customers` | customer |
| `parts` | part |
| `users`, `userPins` | team |
| `settings`, `config` | settings (`settings/admin_lock` ignored) |

## Entry schema (`activity/{eventId}`)

| Field | Type | Notes |
| :--- | :--- | :--- |
| `action` | string | `created`, `edited`, `status`, `deleted` |
| `kind` | string | `job`, `vehicle`, `customer`, `part`, `team`, `settings` |
| `collection`, `docId` | string | The changed document |
| `subject`, `subjectSub` | string | E.g. plate and vehicle name |
| `summary` | string | Short description |
| `changes` | array | See below |
| `at` | Timestamp | |
| `actorId` | string or null | |
| `actorName` | string | Name or email, or "System" |
| `actorType` | string | |

Each change is either a **diff** `{field, from, to}` or a **line** `{field, mark, text, meta}` where `mark` is `"+"`, `"−"` or `"•"`. The minus is Unicode U+2212, not a hyphen.

Server formatting (displayed as is): money "₹" with en-IN grouping, missing values "—", "12,345 km", status and role labels. PINs are never shown. `action` is `status` when the only changes are Status, Odometer out or Remarks for the customer.

**Parsing is forgiving:** `at` may be a Timestamp or milliseconds; unknown action becomes EDITED; unknown kind becomes SETTINGS; missing actor becomes "Someone".

## Paging

```mermaid
flowchart LR
  A[Open log] --> B["Live listener: orderBy at desc, limit 50"]
  B --> C{Page full?}
  C -- yes --> D[cursor = last doc]
  C -- no --> E[No more]
  D --> F["Load older: startAfter cursor, limit 50, get()"]
  F --> G[Append to older, dedupe by id]
```

- The first page is live, so new entries appear at the top. A new entry pushes the oldest of the first page out, so the displayed list is first page + older entries not already in it.
- On a listener error, show the error state and cancel; reopening the screen retries.

## Filters

Client-side chips: "All", "Job cards" (job), "Vehicles" (vehicle or customer), "Parts" (part), "Team & settings" (team or settings).

## Display rules

**Headline** (`who` = actor name or "Someone"; noun = "a job card", "a vehicle", "a customer", "a part", "a team member", "a setting"):

| Action | Headline |
| :--- | :--- |
| CREATED | "{who} issued a job card" (job), else "{who} added {noun}" |
| DELETED | "{who} deleted {noun}" |
| STATUS | "{who} marked a job card {new status}", fallback "{who} changed a job card's status" |
| EDITED, settings | "{who} edited {subject}" |
| EDITED, `userPins` | "{who} set / changed / removed an intake PIN" (from the end of `summary`) |
| EDITED, team with one "Role" change | "{who} changed a role" |
| EDITED, other | "{who} edited {noun}" |

- **Subline:** `[subject, summary]` joined with " · ", skipping blanks; plates are formatted for job and vehicle kinds.
- **Day groups:** "Today", "Yesterday", else "Sat, 17 Oct". Times are 24-hour "HH:mm".
- **Action tiles:** Created (plus, green), Edited (pencil, blue), Status changed (check, amber), Deleted (trash, red). Fixed hex tones, see [Design System](Design-System).

## Screens

**Log:** intro line, filter chips, day groups of rows (action tile, headline, subline, time), and an outlined "Load older" button. States: spinner, error ("Couldn't load the activity log. Check your connection and try again."), empty ("Nothing here yet").

**Detail ("Activity"):** large action tile, headline, `"Today, Sat, 17 Oct 2026 · 14:05"`-style time and "by {actor}", a subject card, then changes under "Details" (created), "What it held when deleted" (deleted) or "Changes".

- Diff rows: old value struck through, arrow, new value.
- Line rows: a small mark box ("+" green, "−" red, "•" neutral), text and optional meta.
- The subject card is tappable unless deleted: "Open job card", "Open vehicle", "Open part" call `onOpenActivityItem(kind, docId)`; "Open member" opens [Team Management](Team-Management). Deleted subjects show an `errorContainer` card labelled "{kind} · deleted".

> **In Flutter:** `query.orderBy('at', descending: true).limit(50).snapshots()` for the live page and `.startAfterDocument(cursor).limit(50).get()` for older pages. Use `ListView.builder` with section headers (or `SliverList` per day), `FilterChip` in a horizontal `SingleChildScrollView`, `TextDecoration.lineThrough` for old values, and `DateFormat('HH:mm')`. Keep headline and grouping logic in pure Dart with tests.
