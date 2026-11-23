# Data Model

LaluZ Garage stores everything in Cloud Firestore as top-level collections inside one selected database (`laluzgarage-live` or `laluzgarage-testing`, see [Sync, Updates and Preferences](Sync-Updates-and-Preferences)). The web app and the Android app read and write the same document shapes, and the Firestore rules only accept the fields listed here. This page lists every collection, its fields and the constants the apps share.

Related pages: [Firestore Repositories](Firestore-Repositories) · [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules) · [Photo Pipeline](Photo-Pipeline) · [Billing and Bills](Billing-and-Bills)

---

## General rules

| Rule | Detail |
| --- | --- |
| Document id | Each model's `id` is the **document id**, not a stored field. The only exception is `users`, which also stores `id`. |
| Timestamps | `createdAt` and `updatedAt` are server timestamps. Creates set both; **every update must set `updatedAt`** or the rules refuse it. |
| Pending timestamps | A server timestamp not yet confirmed reads as `null`. Some code (walk-in summary) treats `null` as "just now". |
| Unknown collections | Anything not listed below is denied by the rules. |
| Int vs double | Rules check `is int` on `stockQuantity`, `minStockLevel`, `battery`, `position` and part quantities. Money fields only need `is number`. |

> **In Flutter:** use `cloud_firestore`. Write counts as Dart `int` and money as `double`. When reading, always cast through `num`: `(data['price'] as num?)?.toDouble() ?? 0`, because Firestore returns `int` for whole numbers. Keep `ServerTimestampBehavior.none` (the default) so pending timestamps read as `null`.

Collections at a glance:

| Collection | What it holds | Page |
| --- | --- | --- |
| `customers` | Customer name and phone | [Vehicles](Vehicles) |
| `vehicles` | Vehicles, linked to a customer | [Vehicles](Vehicles) |
| `parts` | Inventory parts and services | [Inventory](Inventory) |
| `partCosts` | Purchase prices (admins only) | [Inventory](Inventory) |
| `serviceRecords` | Job cards | [Services and Job Cards](Services-and-Job-Cards) |
| `walkIns` | Walk-in sales and repairs | [Walk-ins](Walk-ins) |
| `jobListItems` | Technician job queues (Android only) | [Job Lists](Job-Lists) |
| `users` | Team profiles and roles | [Team Management](Team-Management) |
| `userPins` | Intake PINs | [Auth, Roles and App Gates](Auth-Roles-and-App-Gates) |
| `activity` | Server-written audit log | [Activity Log](Activity-Log) |
| `settings/*` | Shared settings (e.g. `settings/whatsapp`) | [Settings](Settings) |
| `config/android` | Minimum required app version | [App Updates](App-Updates) |
| `config/maintenance` | Maintenance switch and message | [Maintenance and Databases](Maintenance-and-Databases) |

---

## customers/{id}

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| name | String | `""` | 1–100 chars, trimmed |
| phone | String | `""` | 1–30 chars, trimmed |
| technicianId | String | `""` | uid of the creator (rules require `== auth.uid`) |
| createdAt, updatedAt | Timestamp? | null | |

## vehicles/{id}

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| customerId | String | `""` | links to `customers` |
| make | String | `""` | 1–50 chars |
| model, color | String | `""` | |
| plateNumber | String | `""` | stored trimmed and UPPERCASE, 1–30 chars |
| passwordOrPin | String | `""` | the vehicle's unlock code, free text |
| technicianId | String | `""` | creator uid |
| createdAt, updatedAt | Timestamp? | null | |

## parts/{id}

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| name | String | `""` | |
| kind | String | `"part"` | `"part"` or `"service"`; missing means part |
| brand | String | `""` | manufacturer it fits |
| category | String | `""` | |
| stockQuantity | int | 0 | ≥ 0; always 0 for services |
| price | double | 0.0 | selling price, ≥ 0 |
| minStockLevel | int | 5 | always 0 for services |
| location | String | `""` | always `""` for services |
| photo | PartPhoto? | null | set only by the single-photo upload ([Photo Pipeline](Photo-Pipeline)) |
| sku | String? | — | allowed by rules, unused by Android |
| createdAt, updatedAt | Timestamp? | null | |

Computed: `isService = kind == "service"`; `isLowStock = !isService && stockQuantity <= minStockLevel`.

### Part kinds

| Value | Meaning |
| --- | --- |
| `part` | A stocked item. Walk-ins move its stock. |
| `service` | A priced service with no stock (picked from "Add part"). Never moves stock. |

### PartPhoto (embedded map)

Used for `parts.photo` and every walk-in photo.

| Field | Type | Notes |
| --- | --- | --- |
| path | String | Storage path, required, ≤ 300 chars |
| thumbPath | String | |
| url | String | download URL, required, ≤ 2048 chars |
| thumbUrl | String | |

No other keys are allowed.

## partCosts/{partId} (admins only)

| Field | Type | Notes |
| --- | --- | --- |
| purchasePrice | number | 0 to 9,999,999; saved as whole rupees |
| updatedAt | Timestamp | |

The document id matches the part id. Used for profit on job cards (see [Statistics](Statistics)).

---

## serviceRecords/{id} (job cards)

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| vehicleId, customerId | String | `""` | |
| technicianId | String | `""` | who took the car in (creator uid) |
| technicianName | String? | null | |
| date | String | `""` | intake date; the list is ordered by it, newest first |
| expectedDeliveryDate | String? | null | |
| mileage | int | 0 | |
| completionMileage | int? | null | |
| isDeadVehicle | bool | false | stored with the `is` prefix |
| isUnknownMileage | bool | false | stored with the `is` prefix |
| battery | int? | null | 0–100 % |
| personalItems | String? | null | items left in the vehicle |
| description | String | `""` | |
| remarks, finalRemarks | String? | null | |
| workDone | String? | null | one entry per line |
| status | String | `"pending"` | see Job statuses |
| laborCost, partsCost, totalCost | double | 0.0 | |
| parts | Map<String, PartUsed>? | null | current format; `null` means a legacy card |
| partsUsed | List<PartUsed> | [] | **legacy** array, removed on first save |
| photos | Map<String, JobPhoto>? | null | up to 40 entries |
| deliveredAt | Timestamp? | null | written only by a Cloud Function |
| assignedToId, assignedToName | String? | null | written by a Cloud Function (or admin "worked by") |
| createdAt, updatedAt | Timestamp? | null | |

### Job statuses

| Value | Meaning |
| --- | --- |
| `pending` | New card, work not started (default on create) |
| `in-progress` | Being worked on |
| `completed` | Work finished, not yet handed over |
| `delivered` | Handed back to the customer; a function stamps `deliveredAt` |
| `cancelled` | Job dropped |

Status checks compare case-insensitively.

### PartUsed (one line on a job card)

Stored under `parts.<key>`, where `key` is the part id with any character outside `A-Za-z0-9_-` replaced by `_` (or `line<index>` if there is no part id).

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| partId | String | `""` | falls back to the map key on read |
| name | String | `""` | |
| quantity | int | 1 | removed lines stay in the map at 0 |
| unitPrice | double | 0.0 | |
| addedAt | int (epoch ms) | 0 | orders the lines |
| discount | double | 0.0 | rupees off this line; written only when > 0 |

Line maths:

```dart
final gross = quantity * unitPrice;
final discountApplied = discount.clamp(0, max(gross, 0));
final total = gross - discountApplied;
```

When reading a card, lines with `quantity > 0` are sorted by `(addedAt, name)` into `partsUsed`. See [Billing and Bills](Billing-and-Bills) for totals and [Firestore Repositories](Firestore-Repositories#job-card-save-diff-jobchanges) for how lines are saved.

### JobPhoto (entry in `photos.<photoId>`)

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| id | String | `""` | equals the map key |
| kind | String | `"work"` | `intake`, `work`, `delivery`, `items` |
| slot | String? | null | intake slot: `front`, `rear`, `left`, `right`, `dashboard`, `damage` |
| path, thumbPath | String | `""` | Storage paths |
| url, thumbUrl | String | `""` | download URLs |
| width, height | int | 0 | upright size of the full image |
| takenAt | int (epoch ms) | 0 | photos are shown in `(takenAt, id)` order |
| takenBy | String | `""` | uid |
| takenByName | String? | null | |
| caption | String? | null | trimmed, max 200 chars |

Photos are read forgivingly: an entry that is not a map, or has no `path` and `url`, is skipped. Wrong field types fall back to defaults. The vehicle cover photo is the newest intake photo in slot `front`, else the newest intake photo.

---

## walkIns/{id}

| Field | Type | Default | Notes |
| --- | --- | --- | --- |
| kind | String | `"sale"` | `sale` or `repair` |
| status | String? | null | repairs only: `received` → `done` → `collected` |
| item | String? | null | repairs only: what is being repaired |
| customerName, customerPhone, description | String? | null | |
| items | List<WalkInLine> | [] | max 50 lines |
| laborCost, partsCost, totalCost | double | 0 | no discounts on walk-ins |
| photos | List<PartPhoto> | [] | 1 to 6 required |
| technicianId | String | `""` | |
| technicianName | String? | null | |
| collectedAt | Timestamp? | null | server-stamped when a repair is collected |
| createdAt, updatedAt | Timestamp? | null | |

**WalkInLine:** `{ partId, name, unitPrice: double, quantity: int = 1 }`.

A `sale` is billed at once and never edited. A `repair` is editable until `collected`. Saving moves `stockQuantity` on stocked parts. Details in [Walk-ins](Walk-ins).

## jobListItems/{jobId} (Android only)

The document id **is** the job card id, so a job sits in one technician's queue at a time.

| Field | Type | Notes |
| --- | --- | --- |
| assigneeId | String | technician uid |
| position | int | order in the queue |
| addedBy | String | admin (or self-assigning technician) uid |
| createdAt, updatedAt | Timestamp | |

See [Job Lists](Job-Lists).

---

## users/{uid}

Read forgivingly, because older documents used other field names.

| Field | Read from | Default | Notes |
| --- | --- | --- | --- |
| id | doc id (also stored) | | |
| name | `name`, else `displayName` | `""` | |
| email | `email` | `""` | stored lowercase |
| photoURL | `photoURL` | null | |
| status | `status` | `"offline"` | `online` / `offline` |
| role | `role`, else `userRole`, else `roleName` | null | |
| pin | `pin` (number or string) | null | legacy; the real PIN is in `userPins` |
| tags | `tags` (list, or single string) | [] | legacy role source |
| createdAt, updatedAt | | null | |

### Roles

| Role | Accepted spellings |
| --- | --- |
| `admin` | admin, owner, manager |
| `technician` | technician, tech, mechanic |
| `assistant` | assistant, helper, trainee |

`isTechnician` is true for technicians **and** admins. A user with no role is unassigned and sees the pending approval screen. Resolution order is on [Auth, Roles and App Gates](Auth-Roles-and-App-Gates#role-resolution).

## userPins/{uid}

| Field | Type | Notes |
| --- | --- | --- |
| pin | String | rules accept 4–6 digits; the apps write 4 |
| updatedAt | Timestamp | |

Readable by the user and admins only.

## activity/{eventId}

Written only by the `logActivity` Cloud Function; admins read it. Clients never write.

| Field | Type | Notes |
| --- | --- | --- |
| at | Timestamp | event time |
| actorId | String? | null for "System" |
| actorName | String | default "Someone" |
| actorType | String | unused by apps |
| action | String | `CREATED`, `EDITED`, `STATUS`, `DELETED` |
| kind | String | `job`, `vehicle`, `customer`, `part`, `team`, `settings` |
| collection, docId | String | the changed document |
| subject, subjectSub, summary | String | display text |
| changes | List | `{field, from?, to?, mark?, text?, meta?}` |

See [Activity Log](Activity-Log).

## settings/{id} and config/*

| Document | Fields | Who writes |
| --- | --- | --- |
| `settings/whatsapp` | `intakeTemplate`, `deliveryTemplate`, `updatedAt` | admin ([WhatsApp Messages](WhatsApp-Messages)) |
| `config/android` | `minVersion` (null or `2.1.0` / `2.1.0-dev.N`), `updatedAt` | admin; anyone can read |
| `config/maintenance` | `active` (bool), `message` (≤ 300 or null), `updatedAt` | admin; anyone can read |

---

## Constants

| Constant | Value | Where |
| --- | --- | --- |
| Max photos per job card | 40 | rules `photos.size() <= 40` |
| Max photo caption | 200 chars | |
| Max parts entries on a card | 200 | rules |
| Walk-in photos | 1–6 | |
| Walk-in lines | 50 | |
| Walk-in service quantity limit | 99 | |
| Maintenance message | 300 chars | |
| Activity page size | 50 | |
| Default `minStockLevel` | 5 | |
| Locale | INR (₹, en-IN grouping), phone `+91` + 10 digits | |
| Photos bucket | `laluzgarage-photos-mumbai` | |
| Functions region | `asia-south1` | |

WhatsApp templates use the placeholders `{customer_name} {vehicle_title} {vehicle_plate} {vehicle_make} {vehicle_model} {job_description} {parts_list} {labor_cost} {total_cost}`. The default text lives in `data/model/WhatsAppTemplates.kt`; copy it verbatim when porting.
