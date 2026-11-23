# Walk-ins

The Walk-in tab is for customers served outside the Services lists, with no vehicle on file: someone buying a part over the counter, or bringing in a charger or motor to repair. A **sale** is billed at once and never edited; a **repair** moves through received, done and collected and can be edited until it is collected. Unlike job cards, saving a walk-in moves inventory stock.

Android source: `ui/walkin/` (`WalkInScreen.kt`, `WalkInFormSheet.kt`, `WalkInDetailSheet.kt`, `WalkInViewModel.kt`), `data/model/WalkIn.kt`, `data/repository/WalkInRepository.kt`. Web: `src/screens/walkin/`, `src/core/walkIns.ts`, `src/data/walkIns.ts`.

Related pages: [Data Model](Data-Model), [Inventory](Inventory), [Photo Pipeline](Photo-Pipeline), [Camera and Photo Viewer](Camera-and-Photo-Viewer), [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

---

## Sale vs repair

| | Sale | Repair |
|---|---|---|
| `kind` | `sale` | `repair` |
| `status` | null | `received`, `done`, `collected` |
| `item` | null | What is being repaired (required) |
| Needs | At least one part or a labour charge | An item description |
| Editable | Never | Until collected |
| Description label | "Work done" | "Complaint or work" |

Both need at least one photo (up to 6) and allow up to 50 part lines. Walk-ins have **no discounts**: `partsCost = Σ unitPrice × quantity`, `totalCost = laborCost + partsCost`.

---

## Repair flow

```mermaid
stateDiagram-v2
    [*] --> received: Save repair
    received --> done: Mark done
    done --> collected: Mark collected (needs a bill)
    collected --> [*]
```

Steps go forward only, one per tap, from the detail sheet. "Mark collected" is disabled with the note "Add the parts or labour charge before it is collected." when the repair has no parts and no labour. Collecting sets `collectedAt = serverTimestamp()`.

---

## Roles

| Action | Admin | Technician | Assistant |
|---|---|---|---|
| View the list and details | yes | yes | yes |
| New walk-in, edit repair, mark done or collected | yes | yes | no |
| Delete | yes | no | no |
| "Choose photos" from the gallery | yes | no | no |

On the Walk-in tab the shell's floating button reads "New walk-in" for admins and technicians; for assistants it starts an intake instead. See [App Shell and Navigation](App-Shell-and-Navigation).

---

## Stock movement

Saving moves `parts/{id}.stockQuantity` with `FieldValue.increment`, in the same batch as the walk-in document:

```dart
// per partId: Σ next quantities − Σ previous quantities, non-zero only
// positive change takes from stock:
batch.update(partRef, {
  'stockQuantity': FieldValue.increment(-used),
  'updatedAt': FieldValue.serverTimestamp(),
});
```

| Event | Stock change |
|---|---|
| Create | Takes every line's quantity. |
| Edit repair | Takes or returns the difference between old and new lines. |
| Delete | Puts every line's quantity back. |

Only stocked parts move; services (`isService`) never do. Firestore rules refuse a move that would take stock below 0. In the picker a part's limit is its `stockQuantity` (plus what this repair already holds, when editing); a service's limit is 99. See [Inventory](Inventory).

---

## Validation

`blocker(...)` returns the first problem, shown under the form; Save is disabled while there is one:

1. Sale with no lines and no labour: "Add a part or a labour charge."
2. Repair with no item: "Say what is being repaired."
3. Phone entered but not 10 digits: "Enter the full 10-digit number, or leave it empty."
4. No photos: "Add at least one photo."

Save is also disabled offline, because photos must upload first. The phone is stored as `+91` plus 10 digits, or empty; typed input passes through `phoneDigits`, which drops a leading 91 from longer numbers.

---

## Saving

1. Pre-generate the document id (or reuse the edited one).
2. Upload new photos to `{database}/walkIns/{id}/`. See [Photo Pipeline](Photo-Pipeline).
3. Write a batch: the walk-in document plus the stock moves. New documents get `technicianId` and `technicianName` from the signed-in profile, `createdAt` and `updatedAt` as server timestamps.
4. If the write fails, delete the photos just uploaded.
5. After an edit, delete the photos that were removed.
6. Snackbar: "Sale saved" / "Repair saved", or "Couldn't save the sale. {reason}".

Writes wait for the server (20 s) only when online; offline they queue.

---

## Screens

### List

| Part | Contents |
|---|---|
| Header | "Walk-in" with the summary `"₹4,250 today · 2 repairs open"`. Today's takings are sales created today plus repairs collected today. |
| Search | "Search customer, item or part": matches name, phone, item, description, technician or a line name. |
| Filter chips | All · Open repairs · Collected · Sales |
| Cards | First photo, customer, summary line ("Repair · Activa · Done" or "Sale · 3 parts · Labour"), total, `"d MMM, h:mm a"`. |
| Empty | "Nothing matches." or "No walk-ins yet. Sales and repairs for customers who stay out of the Services list." |

Phone shows a list; tablet shows an adaptive grid (min 280 wide).

### Form sheet ("New walk-in" / "Edit repair")

Kind chips (new only), What is being repaired, Customer, Phone (+91 prefix), Parts (steppers and "Add part", which opens the shared part picker from [Services and Job Cards](Services-and-Job-Cards) limited to parts in stock), description, Labour charge, Photos (required) with "Take photo" and "Choose photos", the Total, the blocker text and the Save button.

### Detail sheet

Customer as title, time and technician as subtitle, repair item and status ("Collected 14 Oct, 4:30 pm"), phone, description, a Bill card (lines, labour, total), photo tiles that open the [photo viewer](Camera-and-Photo-Viewer), then the next-step button, "Edit repair" and, for admins, "Delete sale" / "Delete repair" with the confirm "Its parts go back into stock and its photos are deleted. This can't be undone."

> **In Flutter:** both sheets are `showModalBottomSheet(isScrollControlled: true, useSafeArea: true)`. Keep the draft in a Riverpod `Notifier` so it survives rebuilds; closing the form deletes local photo files. Use `image_picker` for "Choose photos" and the app camera for "Take photo" ([Camera and Photo Viewer](Camera-and-Photo-Viewer)). `connectivity_plus` can drive the offline check.

---

## Known quirks

- A walk-in with no server time yet (just written offline) shows and counts as "now".
- "Choose photos" (gallery) is admin-only; others must use the camera.
- Sales have no edit path at all; a wrong sale must be deleted and re-entered by an admin.
- The search placeholder in the part picker mentions brand, but brand is not searched (same picker as job cards).
