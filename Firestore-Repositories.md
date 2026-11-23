# Firestore Repositories

There is no app server: each app talks to Firestore directly through a set of repository classes, and the Firestore rules decide what is allowed. This page describes each Android repository (`data/repository/`), what it reads and writes, and the patterns they share, so you can port them one by one to Dart. Field shapes are on [Data Model](Data-Model).

Related pages: [Data Model](Data-Model) · [Auth, Roles and App Gates](Auth-Roles-and-App-Gates) · [Photo Pipeline](Photo-Pipeline) · [Sync, Updates and Preferences](Sync-Updates-and-Preferences)

---

## Shared patterns

### Offline-first writes and waiting for the server

Firestore applies a write to the local cache immediately and sends it to the server later. The repositories only wait for the server when it makes sense:

```mermaid
flowchart LR
  W[Issue write] --> C{Online?}
  C -- no --> R[Return success now<br/>SDK keeps it queued]
  C -- yes --> A[Await server ack]
  A -- ack --> R2[Success]
  A -- 20 s timeout --> R2
  A -- error --> E[Failure]
```

| Setting | Value |
| --- | --- |
| Normal ack timeout (`WRITE_ACK_TIMEOUT_MS`) | 20 000 ms |
| Photo repository ack timeout | 3 000 ms, and it does not check online |
| "Online" means | the network has internet **and** is validated (see [Sync, Updates and Preferences](Sync-Updates-and-Preferences#network-monitor)) |

A timeout counts as success because the SDK will still deliver the write.

> **In Flutter:**
> ```dart
> final f = ref.set(data);
> if (online) await f.timeout(const Duration(seconds: 20), onTimeout: () {});
> ```

### Results and errors

- Every write returns a `Result<T>`. All errors are caught, except coroutine cancellation, which is rethrown. In Dart, return a `Result`/`Either` or throw, but never report a cancelled operation as an error.
- Listener errors are logged and sent as non-fatal crash reports. Core collections keep their last value; walk-ins, job lists and part costs emit an empty list or map.

### Write rules every repository follows

| Rule | Why |
| --- | --- |
| Every update sets `updatedAt: FieldValue.serverTimestamp()` | Rules require `updatedAt == request.time` |
| Creates set `createdAt` and `updatedAt` to the server timestamp, and `technicianId = uid` | Rules check "new record by me" |
| Counts use `FieldValue.increment(int)`, money uses `increment(double)` | Rules check `is int` on counts |
| Dotted paths (`parts.<key>.quantity`, `photos.<id>`) use `update()` | `set(merge)` does not treat dots as paths |
| Stock and totals move by `increment`, not transactions | Works offline; the queued writes add up on the server |

---

## ServiceRepository: core workshop data

File: `data/repository/ServiceRepository.kt`. Owns customers, vehicles, parts and job cards.

### Streams

Each stream is a snapshot listener. After each delivery it tells the [SyncManager](Sync-Updates-and-Preferences#sync-indicator) which collection arrived.

| Method | Query |
| --- | --- |
| `getServiceRecordsStream()` | `serviceRecords` orderBy `date` DESC, no limit. Each doc reads `photos` forgivingly, then fills `partsUsed` from the `parts` map. |
| `getVehiclesStream()` | `vehicles`, no order |
| `getCustomersStream()` | `customers`, no order |
| `getPartsStream()` | `parts` orderBy `name` ASC |

> **Important:** the listener query and the SyncManager's server fetch must be identical (`SyncCollections.query()`), because Firestore caches results per query.

### Writes

| Method | Firestore call |
| --- | --- |
| `createCustomer(name, phone, technicianId)` | `set` new auto-id doc: `{name, phone (trimmed), technicianId, createdAt, updatedAt}` |
| `createVehicle(...)` | `set` new doc: `plateNumber` trimmed and uppercased, other strings trimmed, plus `technicianId`, timestamps |
| `createServiceRecord(record)` | `set` new doc with intake fields, `status: "pending"`, `laborCost/partsCost/totalCost: 0.0`, `parts: {}`, timestamps |
| `updateServiceRecord(id, JobUpdate)` | `update()` (fails if the card was deleted). See next section. |
| `updateVehicle(v)` | `update {make, model, color, plateNumber, passwordOrPin, updatedAt}` |
| `deleteVehicle(id)` | delete |
| `savePart(part)` | new or reserved id: `set(partData + createdAt)`; existing: `set(partData, merge)` |
| `newPartId()` | reserves an auto id in memory so an admin can save a purchase price before the part exists |
| `deletePart(id)` / `deleteParts(ids)` | delete (parallel) |
| `setPartsField(ids, field, value)` | bulk edit, field must be `brand`, `category` or `location` |
| `deleteServiceRecord(id)` | delete, then delete the card's photos ([Photo Pipeline](Photo-Pipeline#cleanup)) |

`partData` never writes `photo`. For a service it forces `stockQuantity: 0`, `minStockLevel: 0`, `location: ""`.

> **Job cards never move stock.** Only [walk-ins](#walkinrepository) change `stockQuantity`.

### Job card save diff (`jobChanges`)

Saving a job card does not rewrite the whole document. `jobChanges(before, after, now)` (Android `data/model/JobChanges.kt`, web `src/core/jobs.ts`) builds a `JobUpdate { set, add, remove }`:

- `set`: fields to overwrite
- `add`: fields to move by `FieldValue.increment`
- `remove`: fields to delete

`updateServiceRecord` turns that into one `update()` call, adds `updatedAt`, and does nothing if the update is empty. **Port this function exactly**: both apps must agree, and rules check that totals add up (±0.01) unless the money fields are unchanged.

Editable fields (set only when changed): `status, description, remarks, finalRemarks, workDone, mileage, completionMileage, isDeadVehicle, isUnknownMileage, battery, personalItems, expectedDeliveryDate`.

```mermaid
flowchart TD
  S[Save job card] --> L{before.parts == null?<br/>legacy card}
  L -- yes --> LC{Anything changed?}
  LC -- no --> N[Empty update, no write]
  LC -- yes --> M[Convert: write full parts map,<br/>set laborCost, partsCost, totalCost,<br/>remove partsUsed]
  L -- no --> D[Per line: quantity delta<br/>and discount change]
  D --> U[set new lines / discounts<br/>add parts.key.quantity delta<br/>add partsCost, totalCost delta]
```

**Legacy card** (stored `partsUsed` array, no `parts` map): duplicate parts are merged by key (quantities and discounts summed). The whole map is written, totals are set outright, and `partsUsed` is removed.

**Map card** (current format), for each key in before ∪ after:

```text
delta = (after?.quantity ?? 0) - (before?.quantity ?? 0)
if delta == 0 and discount unchanged: skip
new line         -> set parts.<key>.partId/name/unitPrice/addedAt/discount
discount changed -> set parts.<key>.discount
delta != 0       -> add parts.<key>.quantity = delta        (int increment)
partsDelta += delta * unitPrice - (discountNow - discountBefore)
```

Then: if labour changed, `set laborCost`; if `partsDelta != 0`, `add partsCost`; if `partsDelta + labourDelta != 0`, `add totalCost`. **Removed lines are never deleted from the map**: their quantity drops to 0 and readers skip them.

Why increments? Two devices editing the same card offline both send deltas, and the server adds them up instead of one overwriting the other.

---

## WorkshopData: the shared snapshot

`WorkshopData.kt` combines the four streams into one `WorkshopSnapshot { records, vehicles (by id), customers (by id), parts, isLoading }`.

- Listeners are keyed by the signed-in uid. When the uid changes they restart; when it is null the snapshot is empty. A listener rejected while signed out never recovers, which is why the restart matters.
- Kept alive for 5 s after the last subscriber leaves.

> **In Flutter:** a Riverpod `StreamProvider` driven by `authStateChanges().map((u) => u?.uid).distinct()`, combining the four streams with `Rx.combineLatest4` (rxdart). Use `ref.keepAlive()` with a 5 s delayed close.

---

## AuthRepository

Signs users in, creates and watches the `users/{uid}` profile, watches `userPins/{uid}`, and runs the session check. Covered in full on [Auth, Roles and App Gates](Auth-Roles-and-App-Gates).

| Reads | Writes |
| --- | --- |
| `users/{uid}` listener, `userPins/{uid}` listener, all `users` (admin PIN migration) | create profile, `status` online/offline, `photoURL`, PIN migration batch |

---

## WalkInRepository

Collection `walkIns`. The only place that moves stock.

| Method | What it does |
| --- | --- |
| `walkInsStream()` | `walkIns` orderBy `createdAt` DESC; error ⇒ `[]` |
| `newId()` | reserves an auto id first, because photos are uploaded under it |
| `create(id, kind, fields, ...)` | **batch**: `set walkIns/{id}` (with `kind`, `status: "received"` for repairs, `collectedAt: null`, `createdAt`) + stock moves |
| `updateRepair(repair, fields, ...)` | **batch**: `update` fields + stock moves for the difference |
| `setStatus(repair, status)` | `update {status, collectedAt: collected ? serverTimestamp : null, updatedAt}` |
| `delete(target, ...)` | **batch**: delete + put the stock back |

Field map written on create and edit: `customerName`, `customerPhone`, `description` (trimmed or null), `items`, `laborCost`, `partsCost = Σ unitPrice × quantity`, `totalCost = labour + parts`, `photos`, `updatedAt`.

### Stock moves

```text
stockChanges(prev, next): per partId, Σ next.qty − Σ prev.qty, zeros dropped
moveStock: for each (partId, used) where the part is stocked and still exists:
  batch.update(parts/{id}, { stockQuantity: increment(-used), updatedAt: TS })
```

Services and deleted parts are skipped. Rules refuse a write that would take `stockQuantity` below zero.

---

## SettingsRepository

| Method | Reads / writes |
| --- | --- |
| `usersStream()` | listens to `users` and `userPins` (the second only works for admins; its errors are ignored). Emits users sorted by lowercase name with their PIN merged in. |
| `saveUser(id, name, email, role, pin, tags)` | 1. PIN: empty ⇒ delete `userPins/{id}`, else `set {pin, updatedAt}`. If that is `PERMISSION_DENIED`, fall back to the legacy `users.pin`. 2. `users/{id}.set(merge)` with `name`, lowercase `email`, `role`, `tags`, `pin` (deleted unless falling back), `updatedAt`. |
| `deleteUser(id)` | best-effort delete `userPins/{id}`, then delete `users/{id}` |
| Custom tags | stored locally (pref `workshop_custom_tags`). Deleting a tag also updates every member's `tags`. |
| `getWhatsAppPresets()` / `saveWhatsAppPresets()` | `settings/whatsapp` `{intakeTemplate, deliveryTemplate, updatedAt}`; blank or missing ⇒ defaults |

When a role is saved, the role tags (`admin`, `tech`, `technician`, `assistant`) are removed from `tags` and the matching one is added back, so the legacy tag and `role` agree. See [Team Management](Team-Management).

---

## JobListRepository (Android only)

| Method | Reads / writes |
| --- | --- |
| `itemsStream()` | all `jobListItems`; the client sorts by `position`. Error ⇒ `[]`. |
| `usersStream()` | all `users`. Error ⇒ `[]`. |
| `assign(assigneeId, jobIds, nextPosition, actorId)` | batch `set jobListItems/{jobId}` with `position = nextPosition + index` (int). Max 450 writes, else "That's too many jobs to change at once." |
| `reorder(items, orderedJobIds)` | batch `update {position, updatedAt}` only for entries that moved |
| `remove(jobId)` | delete |
| `setWorkedBy(jobId, technicianId?, name)` | admin: `serviceRecords/{jobId}.update {assignedToId, assignedToName}` (or delete both) on a finished card not in a queue |

See [Job Lists](Job-Lists).

---

## PartCostRepository (admins)

| Method | Reads / writes |
| --- | --- |
| `costsStream()` | `partCosts` as a map partId → `purchasePrice` (values ≥ 0). Error ⇒ `{}`. |
| `setPurchasePrice(partId, price?)` | null ⇒ delete; else `set {purchasePrice: whole rupees, updatedAt}` |

Job profit (admins) = labour + Σ line totals − Σ (purchase price × quantity), counting lines without a cost as "missing".

---

## ActivityRepository

| Method | Query |
| --- | --- |
| `firstPage()` | live listener: `activity` orderBy `at` DESC, `limit(50)`. Emits entries plus a cursor (the last doc when the page is full). |
| `pageAfter(cursor)` | one-shot `startAfterDocument(cursor).limit(50).get()` |

Admins only. See [Activity Log](Activity-Log).

---

## Config repositories

| Repository | Document | Notes |
| --- | --- | --- |
| `MaintenanceRepository` | `config/maintenance` | listener for the whole process lifetime, started before sign-in |
| `RequiredVersionRepository` | `config/android` | same, for `minVersion` |

Both are described on [Sync, Updates and Preferences](Sync-Updates-and-Preferences).

---

## Porting checklist

1. Create the Firestore instance once for the chosen database and set persistence before the first read.
2. Set `updatedAt` on every update; set `createdAt`, `updatedAt` and `technicianId` on creates where rules require.
3. Write `int` for stock, positions, quantities, battery and mileage.
4. Read numbers through `num`; read `photos` and `users` forgivingly.
5. Use `update()` for dotted paths and sanitise map keys (`[^A-Za-z0-9_-]` → `_`).
6. Do not await acks offline; cap at 20 s online.
7. Keep listener and sync queries identical.
8. Restart listeners when the uid changes; close them on sign-out.
