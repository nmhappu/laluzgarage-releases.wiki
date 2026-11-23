# Inventory

Inventory is the workshop's catalogue of stocked **parts** and billable **services**, both stored in the `parts` collection. Staff search, filter and sort it, edit items one at a time or in bulk, and pick from it when adding a bill line to a job card or walk-in. Admins also see and set each part's purchase price, which lives in a separate admin-only `partCosts` collection.

Android source: `ui/inventory/` (`InventoryScreen.kt`, `InventoryPresentation.kt`, `InventoryViewModel.kt`, `PartDetailScreen.kt`, `PartCostViewModel.kt`, `PartPhoto.kt`, `PartSelection.kt`) and `ui/services/AddPartSheet.kt`. Web: `src/screens/inventory/`, `src/core/catalog.ts`.

## Parts vs services

Both are `parts` documents; `kind` tells them apart.

| | Part (`kind: "part"`) | Service (`kind: "service"`) |
|---|---|---|
| Fields used | name, brand, category, stockQuantity, price, minStockLevel, location, photo | name, category, price |
| Stock | tracked; can be low | always 0; never low |
| Stock label | "{qty} in stock" or "Low stock · {qty}" | "Service" |
| Sort by stock | available | hidden |
| Bulk "Brand" / "Location" | available | hidden |

```
parts/{id}: name, kind, brand, category, stockQuantity, price (double), minStockLevel (default 5),
            location, photo {path, thumbPath, url, thumbUrl}, createdAt, updatedAt
partCosts/{partId}: purchasePrice (whole rupees, >= 0), updatedAt      // admins only
```

Job cards do not move stock; walk-ins do (see [Walk-ins](Walk-ins)). See [Data Model](Data-Model).

### Low-stock rule

```kotlin
isLowStock = !isService && stockQuantity <= minStockLevel   // "<=", so equal to the minimum is low
```

## Inventory list

### State

```kotlin
InventoryQuery(search = "", filter = "all", sort = NAME_ASC, services = false)  // reset on sign-out
PartFilter: "all" | "low" | "cat:<category>"
```

Switching between Parts and Services resets the filter to "all", and resets a stock sort to "Name A to Z" when switching to services. The list is split into two halves (parts and services) once per data snapshot.

### Filters

| Chip | Shows | Halves |
|---|---|---|
| All (count) | everything in the half | both |
| Low stock (count) | `isLowStock` | parts only |
| {Category} (count) | category matches, ignoring case | both |

Categories are grouped case-insensitively. The display spelling is the first one that is not ALL CAPS (else the first), and chips are sorted case-insensitively. Search matches the trimmed, lower-cased text in name, brand or category.

Summary line: parts "{n} part(s) · {low} low stock"; services "{n} service(s)".

### Sorting

| Option | Label | Order |
|---|---|---|
| `NAME_ASC` / `NAME_DESC` | "Name A to Z" / "Name Z to A" | name, lower case |
| `BRAND_ASC` | "Brand A to Z" | empty brands last, then brand, then name |
| `STOCK_ASC` / `STOCK_DESC` | "Lowest stock first" / "Highest stock first" | quantity, then name (parts only) |
| `PRICE_ASC` / `PRICE_DESC` | "Lowest price first" / "Highest price first" | price, then name |

The sort button shows the current label and opens a dropdown with the selected option in primary colour.

### Phone layout

| Part | Content |
|---|---|
| Top bar | "Inventory" with the summary; the search collapses into the bar when the header scrolls away. Swaps to the selection bar in select mode |
| Header + search | "Search parts, brand or category" or "Search services or category" |
| Pinned band | Parts/Services switch, scrolling filter chips, then count, "Select" and sort |
| Rows | connected 72 dp rows; tap opens part detail with a container transform (key `"part:{id}"`) |
| Loading | 8 skeleton rows |
| Empty | "No parts match." / "No services match." |

The shell FAB on the Inventory tab creates a new item of the half that is showing.

**Part row:** optional select mark, optional 48 dp photo, brand (primary) / name / "category · location", then price and stock. A low part shows a warning triangle. Long-press starts selection.

### Tablet layout

The top bar becomes `TabletTopBar`; chips wrap instead of scrolling; part detail opens in a side sheet instead of full screen. If a selected category filter disappears after loading, it resets to "all" (tablet only).

> **In Flutter:** `CustomScrollView` with a `SliverPersistentHeader(pinned: true)` for the band, `SliverList` for rows, and `Wrap` for the tablet chips. The Parts/Services switch is a `SegmentedButton`. Compute the derived lists in plain Dart from the snapshot stream (a provider or `compute`).

## Multi-select and bulk actions

Selection state is `active` plus a set of `ids`.

| Event | Effect |
|---|---|
| "Select" button | selection on, nothing picked |
| Long-press a row | selection on with that row |
| Tap while selecting | toggle; removing the last id ends selection |
| "Select all" / "Clear" | select every visible row / exit |
| Back, tab switch, Parts/Services switch | exit |
| Rows change | ids no longer visible are dropped (mode stays on) |

The selection top bar shows "Exit selection", "{count} selected" and "Select all"/"Clear". A floating actions bar slides up at the bottom; its items are disabled when nothing is picked.

| Action | Who | Does |
|---|---|---|
| Share | all | plain-text share: "Parts (N)" then one "• name — category, location — qty in stock, ₹price" line each |
| Brand | parts | value sheet: existing brands plus "No brand" |
| Category | all | value sheet: existing categories (no clear option) |
| Location | parts | value sheet: existing locations plus "No location" |
| Delete | admins | confirm "Delete {count} parts?" — "They are removed from inventory for everyone. Job cards that already used them keep their bill lines." |

Picking a value exits selection and runs `update({field: value.trim(), updatedAt})` on each doc in parallel. Snackbars: "{n} parts set to {value}", "{n} parts: {field} cleared", "{n} parts deleted", or "Couldn't update the parts. ..." with the error.

> **In Flutter:** `share_plus` `Share.share(text, subject: 'Parts')`. The value sheet is `showModalBottomSheet`. Run bulk writes with `Future.wait`.

## Part detail

Top bar "Part" or "Service" with back "Back to inventory". The name, category and a "Low stock" chip head the page, then:

| Section | Content |
|---|---|
| Photo | see [Part photo](#part-photo) |
| Stock (parts) | "In stock" and "Minimum stock"; when low, a banner "Stock is at or below the minimum of {min}." |
| Pricing | "Unit price" (or "Price") and "Stock value" (or "Category" for services). Admins on parts also see "Purchase price" ("Not set") and "Margin per unit" (price − cost) |
| Storage (parts) | Brand, Category, Location ("Not set") |

A bottom bar offers "Delete part" and "Edit part". Delete confirms "Delete part?" — "{name} is removed from inventory. Job cards that used it keep their bill lines." then shows "Part deleted" and closes.

## Create and edit sheet (PartFormSheet)

A full-height bottom sheet titled "Create part" / "Edit part" (or service). Edit mode shows "No changes yet" / "N unsaved changes" and a "Delete" button.

| Field | Part | Service | Notes |
|---|---|---|---|
| Name | "Part name" ("e.g. Oil filter") | "Service name" ("e.g. Battery charging") | required |
| Brand | yes | no | |
| Category | yes | yes | tablet shows up to 8 existing categories as chips |
| In stock, Minimum stock | yes | no | +/− steppers only, 0..9,999,999 |
| Price | "Unit price" | "Price" | whole rupees, digits only, max 7, required |
| Purchase price (admins only) | yes | no | "What the workshop pays" |
| Location | yes | no | "e.g. Cabinet B, Shelf 2" |
| Stock value | shown | no | price × stock |

`valid = name.isNotBlank() && price.toLongOrNull() != null`.

### Save order

1. When creating, an id is reserved first (`collection.doc().id`) so the purchase price can use the same id.
2. If an admin changed the cost: `partCosts/{id}` set `{purchasePrice, updatedAt}`, or **deleted** when cleared.
3. `parts/{id}`: name, kind, brand, category, stockQuantity (0 for services), price, minStockLevel (0 for services), location ("" for services), `updatedAt`. Create uses `set` with `createdAt`; edit uses `set(merge)`. `photo` is never written here.

Snackbars: "Part saved" / "Service saved", or "Couldn't save the part." plus the reason.

## Admin-only purchase price (`partCosts`)

- `isAdmin` = the operator's role is admin. See [Auth, Roles and App Gates](Auth-Roles-and-App-Gates).
- Only admins listen to `partCosts`; non-admins never subscribe because the rules deny the read ([Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules)).
- Values below 0 are ignored. Margin = price − purchase price.

> **In Flutter:** expose costs as a provider that returns an empty map unless the operator is an admin, so no listener is ever opened for other roles.

## Part photo

- Admins and technicians can edit. With no photo and no edit right, the section is hidden.
- The photo shows 4:3; tap opens the [photo viewer](Camera-and-Photo-Viewer) (label "Part", no delete or caption). Without a photo: "No photo yet. It helps to find the right part on the shelf."
- Buttons: "Take photo"/"Retake" (camera, kind `part`, limit 1); admins also get "Choose photo"/"Replace" (system picker); "Remove photo" in error colour.
- Upload is **immediate and online only**, unlike job card photos: process to full and thumb, upload to `{database}/parts/{partId}/{uuid}.jpg` and `_thumb.jpg`, then `update({photo: {...}, updatedAt})`. On a Firestore failure the new files are deleted; on success the old files are deleted. See [Photo Pipeline](Photo-Pipeline).
- Errors: "Couldn't save the photo. Check your connection and try again." / "Couldn't remove the photo."

## Add part picker sheet

`AddPartSheet` is how job cards ([Services and Job Cards](Services-and-Job-Cards)) and [Walk-ins](Walk-ins) add a bill line.

| Part | Behaviour |
|---|---|
| Header | "Add part" and an optional "+ Create" that opens `PartFormSheet` for the current half |
| Switch | Parts / Services; switching resets search and category |
| Search | same placeholder as Inventory |
| Category chips | "All" plus each trimmed category; tapping the selected chip goes back to All |
| Rows | photo, brand, name, then "Service · {category}" or "{qty} in stock · Shelf {location}" (warning colour when low), price |
| Empty | "No parts in inventory yet." or "No parts match." |
| Tap | `onPick(part)` |

Category matching here is exact (trimmed), and search covers name and category only.

## Known quirks

- **Picker search ignores brand.** The "Add part" sheet uses the Inventory placeholder ("Search parts, brand or category") but only searches name and category.
- The picker's category filter is an exact, case-sensitive match, while the Inventory list ignores case.
- Low stock uses `<=`: a part at exactly its minimum counts as low.
- Resetting a vanished category filter to "all" happens only on tablet.
- Bulk Category has no "clear" option, while Brand and Location do.
