# Job Lists

Job Lists is an Android-only feature where admins put open job cards into each technician's numbered queue, and technicians see their own queue as "Your Assignments". Each entry's document id is the job card id, so a job sits with only one technician at a time. Cloud Functions keep the job card's assigned technician in sync and remove entries when jobs finish.

Source: `ui/joblists/`, `data/repository/JobListRepository.kt`, `data/model/JobLists.kt`; `functions/jobLists.js`. Related: [Services and Job Cards](Services-and-Job-Cards), [Statistics](Statistics), [Dashboard](Dashboard).

## Who uses it

- `usesJobLists = role == ADMIN || role == TECHNICIAN`.
- Queues belong to users whose effective role is Technician. Admins never get a queue. Anyone who still holds entries (for example lost the role) also appears.
- Only admins add (for anyone), reorder or remove. A technician can add a job **to their own queue** ("take" a job).

## Data model

`jobListItems/{jobId}`, with exactly these fields:

| Field | Type | Notes |
| :--- | :--- | :--- |
| `assigneeId` | string | Technician's uid |
| `position` | int ≥ 0 | Order in the queue |
| `addedBy` | string | Writer's uid |
| `createdAt` | Timestamp | Server timestamp |
| `updatedAt` | Timestamp | Server timestamp |

On the job card, `assignedToId` and `assignedToName` record who works on it. They are written by the function below, not by the app (except the admin "worked by" path).

## Security rules

| Operation | Allowed when |
| :--- | :--- |
| read | Any active role |
| create | Admin, or a technician creating for themselves; valid keys; `addedBy == auth.uid`; timestamps equal `request.time`; the card's status is **pending, in-progress or completed**; `users/{assigneeId}` exists |
| update | Admin only, and only `position` and `updatedAt` change |
| delete | Admin only |

> **Note:** CLAUDE.md says admins assign "open job cards (pending or in progress)", but the rules and the app also allow **completed** cards (finished but not yet delivered). The pick list and `take` use the same three statuses.

Because the id is the card id, writing an entry for a job that is already queued is an update, which only allows position changes, so a job can't be taken from someone else.

## Cloud Functions

| Function | Trigger | Effect |
| :--- | :--- | :--- |
| `jobListFree*` (live and testing) | `serviceRecords` write | Deletes `jobListItems/{id}` when the card is deleted or just became delivered or cancelled |
| `stampAssignment` | `jobListItems` write | New entry or new assignee: writes `assignedToId` and `assignedToName` on the card. Entry removed: clears them only if the card is not completed/delivered/cancelled and still names that technician. Reorders do nothing |

See [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

## Repository

| Method | What it does |
| :--- | :--- |
| `itemsStream()`, `usersStream()` | Live listeners; errors emit an empty list; restarted when the signed-in uid changes |
| `assign(assigneeId, jobIds, nextPosition, actorId)` | One batch of `set`s with positions `nextPosition + index`; over 450 writes → "That's too many jobs to change at once." |
| `reorder(items, orderedIds)` | Batch `update({position, updatedAt})` only for entries whose position changed |
| `remove(jobId)` | Deletes the entry; the card is untouched |
| `setWorkedBy(jobId, techId?, name)` | Admin only: sets or deletes `assignedToId`/`assignedToName` on a finished card with no entry |

Writes wait for the server for up to 20 seconds when online (a timeout is not an error). Offline, they stay queued and the listener already shows them.

> **In Flutter:** don't `await` the batch commit while offline; use `batch.commit().timeout(const Duration(seconds: 20), onTimeout: () {})`.

## Building the UI model

`buildJobListsUi(items, users, records, vehicles, customers)`:

1. Ignore entries whose job card no longer exists.
2. Group by assignee; sort by `(position, jobId)`.
3. For each person build a `TechnicianQueue`: name (or "Former team member"), photo, role label ("No longer on the team" if the user is gone), and rows numbered from 1 with plate, vehicle name, customer and status.
4. Pickable jobs: records with status pending, in-progress or completed, newest `date` first, each with its holder (if queued).

Helpers: `firstName("ARJUn C p")` → "Arjun"; title "Arjun's Jobs"; "1 job" / "{n} jobs".

## Screens

| Screen | Content |
| :--- | :--- |
| HOME ("Job List") | "Employees" row; "Tasks" row, "Coming soon" (disabled) |
| EMPLOYEES | One row per queue: avatar, name, role, job count. Empty: "No technicians yet" |
| QUEUE | Admin: "{First}'s Jobs"; technician: "Your Assignments". Summary "{n} jobs · {k} in progress · {m} pending". Rows: number tile, vehicle, plate, customer, status chip; tap opens the job card |
| PICK_JOBS ("Assign jobs") | Search (plate, vehicle, customer), status chips with counts, date range and sort, grouped by arrival day. Pick order sets positions. Jobs held by another technician are disabled with "Assigned to {First}" |

Technicians start on their own QUEUE and only ever see it. Admins start on HOME (or a given technician's QUEUE when opened from a vehicle page). No two-pane layout on tablets; content is centered at max width.

Admin-only controls on QUEUE: a "+" FAB to PICK_JOBS, an "x" per row ("Remove {plate}?" confirm; the card stays), and a drag handle.

## Reordering

- Long-press the handle for **600ms** (longer than the system default), with haptic feedback; the row lifts and follows the finger.
- It swaps with a neighbor once past half the neighbor's height; the list auto-scrolls near the edges.
- On drop, if the order changed, call `reorder`. Server updates don't overwrite the local order mid-drag.
- Accessibility actions "Move up" and "Move down".

> **In Flutter:** `ReorderableListView.builder(buildDefaultDragHandles: false, ...)` with a `ReorderableDelayedDragStartListener` on the handle. For the 600ms delay, subclass it and override `createRecognizer` to return `DelayedMultiDragGestureRecognizer(delay: Duration(milliseconds: 600))`. Recompute numbers from index and apply the new order optimistically before writing.

## "Your Assignments" and other entry points

- **Dashboard card:** admins see "Job List" with "{n} technician(s) · {jobs}" (or "Assign jobs to your technicians."); a technician with a non-empty queue sees "Your Assignments" at the top of the dashboard with their job count and in-progress/pending dots. See [Dashboard](Dashboard).
- **Job card "take" button:** shown to a technician when the card has no `assignedToId` and is open; adds it to the end of their queue ("Added to your queue").
- **Job card people section (admin):** pick a technician. Finished cards with no entry use `setWorkedBy`; otherwise the old entry is removed and the job is appended to the new queue.
- **Vehicle page card:** shows which queue holds the vehicle's job, or "Not assigned" with an "Assign" sheet for admins. See [Vehicles](Vehicles).

## Not built yet

The "Tasks" section (problem categories) is planned and shown as "Coming soon".
