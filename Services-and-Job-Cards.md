# Services and Job Cards

The Services tab lists every job card (one `serviceRecords` document per vehicle visit) and opens each one for work and billing. This page covers the list on phone and tablet, the Job Card screen, the Edit Job Card screen, the status lifecycle and how a save reaches Firestore. Billing has its own page: [Billing and Bills](Billing-and-Bills).

Android source: `compose-app/app/src/main/java/dev/appu/laluzgarage/ui/services/` and `ui/common/`. Porting spec: `flutter/analysis/02-services-walkins-dashboard.md` sections 0 to 5.

Related pages: [Data Model](Data-Model), [Firestore Repositories](Firestore-Repositories), [Job Lists](Job-Lists), [Photo Pipeline](Photo-Pipeline), [Intake](Intake), [Components](Components).

---

## Shared helpers (port these first)

These are pure functions in `ui/common/JobPresentation.kt`, `JobAssignment.kt` and the formatters. Every screen depends on them, so port them first and unit-test them.

| Helper | Rule |
|---|---|
| `JobStatus.of(raw)` | Compares `raw.trim()` case-insensitively. Anything unknown becomes **Pending**. |
| `isOpen` | Pending, In progress **or Completed**. A completed job is still open because the vehicle waits for pickup. |
| `formatPlate` | Uppercase, strip spaces and dashes. `KL07CB4521` becomes `KL 07 CB 4521`. Empty becomes "NO PLATE". |
| `formatPhone` | 10 digits, or 12 starting with 91, becomes `+91 XXXXX XXXXX`. Anything else is shown as typed. |
| `displayName()` | The trimmed customer name, or "Walk-in customer". |
| `dueFlag(today)` | Open jobs only. "Nd overdue" after the expected delivery date, "Due today" on it, otherwise none. |
| `deliveredDate()` | Only for delivered jobs: `deliveredAt` (stamped by a Cloud Function), falling back to `updatedAt`. |
| `work()` | Who has the job: "Working · Anu", "Worked by · Anu" (job finished) or "Unassigned". |

Two people fields are easy to mix up:

| Field | Meaning |
|---|---|
| `technicianId`, `technicianName` | The **advisor**: the person who took the vehicle in. |
| `assignedToId`, `assignedToName` | The **technician** doing the work. Copied from the Job List by the `stampAssignment` Cloud Function. See [Job Lists](Job-Lists). |

### The task checklist

Problems live in the `description` field as one task per line, in a format shared with the web app:

```
[x] Brake noise
[ ] Oil change
```

Parsing strips leading bullets (`-`, `•`, `*`), reads `[x]` (case-insensitive) as done and `[ ]` as not done, and drops empty lines. Serializing writes `[x] ` or `[ ] ` before each text and joins with `\n`.

> **In Flutter:** put these in a plain Dart file (`lib/core/jobs.dart`) with no Flutter imports, so `flutter test` can cover them without widgets. Use `intl`'s `NumberFormat.currency(locale: 'en_IN', symbol: '₹')` for money.

---

## Services list

### What the user can do

- Search by plate, customer name, phone or vehicle model.
- Filter by status: All, Pending, In progress, Completed, Delivered (tablet also has **Needs billing**).
- Filter by a date or date range, by arrival or by delivery.
- Sort newest first (default) or oldest first.
- Switch between compact and detailed cards (phone).
- Switch between list and board (large tablet).

### Filtering, in order

The list is rebuilt once per Firestore snapshot into an index with normalized search keys, then filtered on every query change.

| Step | Rule |
|---|---|
| 1. Status | `all` shows everything. `needs-billing` shows cards with no amount that are completed or delivered. Any other key matches the status value. **Cancelled jobs appear only under All.** |
| 2. Search | Lowercased and trimmed. Plate and phone match with spaces removed; name and model match as typed. |
| 3. Date | `[from, to]` inclusive, `to` defaults to `from`. Checks the delivered date when "by delivery" is on, otherwise the arrival date. |
| 4. Order | The repository streams newest first; oldest first just reverses the list. |

The header summary reads `"{open} open · {delivered} delivered · {arrivedToday} arrived today"`. "Open" includes completed jobs.

### What a card shows

| Item | Rule |
|---|---|
| Plate and vehicle | Formatted plate; model with colour (detailed) or model only (compact). |
| Status chip | Plus a red overdue chip ("3d overdue") when late. "Due today" is not shown on list cards. |
| Battery and photo badges | From the record. |
| Customer, Security, Advisor | Detailed cards only. Security is a PIN badge, "Physical key" or "Not recorded". |
| Work line | "Working · Name", "Worked by · Name" or "Unassigned". |
| Problems | Compact: always listed. Detailed: behind a "View problems" / "Hide problems" toggle. |
| Footer | Progress bar with "2 of 5 tasks" (warning colour if pending), or "Delivered Mon, 12 Oct", or "Cancelled". |
| Amount | "Estimate ₹12,780" or "Billed ₹12,780" when delivered. With no amount: "Not billed", or "No bill" when delivered. |

### Day grouping

Consecutive cards with the same arrival date are grouped under a header: "Today · 14 Oct", "Yesterday · 13 Oct", "Mon, 12 Oct" or "No date". Because only *consecutive* cards group, the sort order decides the groups.

### Phone layout

```
Top bar (title fades in once the in-list header scrolls away)
Scrolling list
├─ "Services" header + summary      (scrolls away)
├─ Search field                      (scrolls away)
├─ Pinned filter band: status chips · [date chip] · Compact · Calendar · Sort
├─ Day header, cards, day header, cards …
└─ Skeleton while loading, or an empty message
```

Empty messages: `No jobs match “query”.`, "No jobs arrived in this date range.", "No jobs delivered in this date range." or "No jobs with this status."

Detailed cards have an **Edit** button (opens the Edit Job Card screen) and, for admins, a **Delete** button with a confirm dialog. Deleting also removes the job's photos from Storage.

> **In Flutter:** `CustomScrollView` with `SliverPersistentHeader(pinned: true)` for the filter band. Open the job card with `OpenContainer` from the `animations` package for the "card grows into the screen" effect. Cross-fade skeleton and list with `AnimatedSwitcher`.

### Tablet layout (width 600 and up)

The open job card shows in a side sheet on the right; the selected row is highlighted. The content area picks one of these, first match wins:

| Condition | Shows |
|---|---|
| Loading with no data | Skeleton |
| Width 1200+, board chosen, panel 640+ wide | **Board**: 4 columns (Pending, In progress, Completed, Delivered), each scrolling on its own. Status filter is forced to All. |
| No results | Empty message |
| Width 840+ | **Table** |
| Otherwise | **Card grid** (adaptive, min 280 wide) |

Table columns depend on the panel width:

| Column | Full (1000+) | Mid (700+) | Min |
|---|---|---|---|
| Vehicle, Customer, Status, Amount | yes | yes | yes |
| Arrived | yes | yes | no |
| Problems, Delivered | yes | no | no |

The board/list choice is saved in the preference `laluz_services_board`. Breakpoints come from `ui/layout/Adaptive.kt`; see [App Shell and Navigation](App-Shell-and-Navigation).

> **In Flutter:** `LayoutBuilder` for the breakpoints and panel width, `Wrap` for chip rows, `GridView` with `SliverGridDelegateWithMaxCrossAxisExtent` for the grid, `shared_preferences` for the board flag.

---

## Job Card screen

One job card for work and billing. On phone it is a full-screen layer; on tablet it is the side sheet. **Edits stay local until the user taps Update.**

### Sections, top to bottom

| Section | Contents |
|---|---|
| Top bar | Back, Share (screenshot of the header and customer), Edit (tablet only, disabled while dirty), Delete (admin only). |
| Header | Big plate, intake cover photo, Model, Colour, Security (tap to edit PIN), Battery, status chip, due chip. |
| Customer | Name with Call and WhatsApp buttons. |
| Advisor & technician | Advisor name; technician name or "Not assigned". "Take this job" for unassigned technicians; "Assign technician" for admins. See [Job Lists](Job-Lists). |
| Dates, odometer & battery | Arrived, Estimated delivery, Odometer in, Delivered. Battery slider. Odometer out when completed or delivered. "Take delivery photos" when delivered. |
| Problems & requests | Read-only numbered list. |
| Work done | One text field per line; Next on the last filled row adds a row. Saved as lines joined by `\n`, blank saved as null. |
| Photos | See [Photo Pipeline](Photo-Pipeline) and [Camera and Photo Viewer](Camera-and-Photo-Viewer). |
| Parts & spares | Lines with quantity steppers; quantity 0 removes the line. "+ Add part" opens the part picker. |
| Notes | Multi-line field bound to `finalRemarks` (not `remarks`). |
| Job status | 4-way segmented button: Pending, In progress, Completed, Delivered. |
| Bill | Discounts, labour, total, Print and Send. See [Billing and Bills](Billing-and-Bills). |
| Bottom bar | "Unsaved changes" / "All changes saved", **Discard** and **Update**. |

Leaving with unsaved changes asks "Discard changes?" with "Discard" and "Keep editing".

### The part picker (Add part)

A full-height bottom sheet, shared with [Walk-ins](Walk-ins). A Parts / Services switch, a search field, category chips, then rows with photo, brand, name, stock ("4 in stock · Shelf B2", warning colour when low) and price. When the user may create parts, a "+ Create" button opens the inventory part form (see [Inventory](Inventory)). **Job cards never check or move stock.**

### Odometer rules

```dart
final readable = !isDeadVehicle && !isUnknownMileage;
final showsOut = (status == completed || status == delivered) && readable;
final needsOut = status == delivered && readable;
final outValid = needsOut
    ? (completionMileage ?? -1) >= mileage
    : !showsOut || completionMileage == null || completionMileage! >= mileage;
// Update is enabled when isDirty && outValid
```

So delivering a readable vehicle needs an odometer-out reading at least equal to the odometer-in.

> **In Flutter:** `PopScope(canPop: !isDirty, ...)` for the discard prompt. `RepaintBoundary` plus `toImage()` and `share_plus` for Share. `SegmentedButton` (styled) for the status picker. `showModalBottomSheet(isScrollControlled: true)` for the part picker.

---

## Edit Job Card screen

Edits the job as issued at intake: odometer reading (or "Dead vehicle" / "Vehicle locked"), battery, belongings and the estimated delivery date. The intake date is shown locked ("Locked. The intake date can’t be changed after the job card is issued."). Problems are not editable here.

It opens from the phone card's Edit button or the tablet job card's Edit button. "Save changes" is enabled when something changed; a missing reading shows "Enter a reading above 0, or choose Dead vehicle or Vehicle locked." On success the snackbar says "Job card updated" and the screen closes. It saves through the same `jobChanges` diff as the job card. Form fields are shared with [Intake](Intake).

---

## Status lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending: intake
    pending --> in_progress
    in_progress --> completed
    completed --> delivered: needs odometer out
    pending --> cancelled
    in_progress --> cancelled
    delivered --> [*]
    note right of delivered
        Cloud Function stamps deliveredAt
        and removes the Job List entry
    end note
```

The diagram shows the usual path, but **the client enforces no transitions**. Any role can pick any of the four statuses, including going backwards. The only client gate is the odometer rule when choosing Delivered. Cancelled cannot be picked from the job card segmented control; it comes from data written elsewhere. Server side, `deliveredAt` is stamped by a Cloud Function, and [Job Lists](Job-Lists) entries are removed on delivered, cancelled or deleted. See [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

| Status | Stored value | Chip colour | Counts as open |
|---|---|---|---|
| Pending | `pending` | warning container | yes |
| In progress | `in-progress` | tertiary container | yes |
| Completed | `completed` | primary container | yes (awaiting pickup) |
| Delivered | `delivered` | primary | no |
| Cancelled | `cancelled` | neutral | no |

---

## Permissions by role

The client shows controls as below; [Firestore rules](Cloud-Functions-and-Security-Rules) make the final decision on every write. Roles are explained in [Auth, Roles and App Gates](Auth-Roles-and-App-Gates).

| Action | Admin | Technician | Assistant |
|---|---|---|---|
| Open the job card, edit fields, status, parts, bill, Update | yes | yes | yes in the client; rules decide |
| Edit vehicle PIN | yes | yes | no |
| Edit Job Card (tablet top-bar Edit) | yes | yes | no |
| Edit Job Card (phone list Edit button) | yes | yes | shown, save gated by rules |
| Take this job | no | yes, when unassigned and open | no |
| Assign or change technician | yes | no | no |
| Delete job card | yes | no | no |

---

## How a save works

Only changed fields are written, and money moves by `FieldValue.increment` so two people editing the same card at once add up instead of overwriting each other. The diff function `jobChanges(before, after)` lives in `data/model/JobChanges.kt` and **must match the web app** (`src/data/repository.ts`).

1. Each changed scalar field (`status`, `description`, `remarks`, `finalRemarks`, `workDone`, `mileage`, `completionMileage`, `isDeadVehicle`, `isUnknownMileage`, `battery`, `personalItems`, `expectedDeliveryDate`) goes into a `set`.
2. Parts are stored as a **map** keyed by part id (non `[A-Za-z0-9_-]` characters become `_`; empty ids become `line{i}`). For each key:
   - a new line sets `partId`, `name`, `unitPrice`, `addedAt`, `discount`;
   - a changed discount sets `discount`;
   - a quantity change becomes `increment(delta)` on `parts.K.quantity`. A removed line stays in the map at quantity 0.
3. `partsCost` and `totalCost` get `increment(delta)` for the money that moved; `laborCost` is set when it changed.
4. Legacy cards (old `partsUsed` array, no `parts` map) are rewritten once into the map format and `partsUsed` is deleted.
5. `updatedAt = serverTimestamp()` is always set. An empty diff writes nothing.

On success the card closes with a confirm haptic. On failure the snackbar says "Couldn't save the job card. {reason}". See [Firestore Repositories](Firestore-Repositories) for how reads turn the map back into a sorted list.

> **In Flutter:** build the update as a `Map<String, Object?>` with `FieldValue.increment(...)` and `FieldValue.delete()` from `cloud_firestore`, then call `doc.update(map)`. Port the Kotlin unit tests for `jobChanges` along with it.

---

## Known quirks

- **Edit is shown for every role on the phone list**, including assistants. The tablet top-bar Edit hides it for assistants. Firestore rules decide whether the save succeeds.
- **A cancelled job shows "Pending" in the job card header**, because the header's chip maps Cancelled to Pending.
- **The part picker's placeholder mentions brand** ("Search parts, brand or category"), but brand is not searched, only name and category.
- Cancelled jobs appear only under the All filter.
- A record with no vehicle has the model search key `"null null"`.
- "Needs billing" is a tablet-only chip; shrinking or folding to phone width resets that filter to All.
- The job card total in the Bill section is computed locally from the lines, not read from `totalCost`.
- The task checklist helpers (`toggleTask`, `addTask`) exist in the view model but are not exposed in the UI.
