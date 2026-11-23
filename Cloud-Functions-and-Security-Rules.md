# Cloud Functions and Security Rules

LaluZ Garage has no app server, so `firestore.rules` and `storage.rules` are the only security boundary: every client write is checked there. A small set of Cloud Functions (`functions/`, Node 22, region `asia-south1`) handles work clients must not do themselves, such as role claims, the activity log and server timestamps for delivery. This page lists every function and summarises the rules per collection and Storage path.

Related pages: [Data Model](Data-Model) · [Firestore Repositories](Firestore-Repositories) · [Auth, Roles and App Gates](Auth-Roles-and-App-Gates) · [Photo Pipeline](Photo-Pipeline)

---

## Cloud Functions

All functions run in **`asia-south1`** (the Firestore databases are there). Trigger functions are registered twice, once per built-in database, with a `Live` / `Testing` suffix. **Custom databases get no server-side side effects.**

| Function | Type | Trigger | What it does |
| --- | --- | --- | --- |
| `roleClaimsLive` / `roleClaimsTesting` | Firestore trigger | write on `users/{uid}` | Copies the user's resolved role into the custom claim `roles: {<database>: role}`. Skips users with no Auth account. |
| `cardPhotosLive` / `cardPhotosTesting` | Firestore trigger | delete of `serviceRecords/{id}` | Deletes everything under `{db}/serviceRecords/{id}/` in the photos bucket (the web app does not clean up Storage itself). |
| `activityLive` / `activityTesting` | Firestore trigger (with auth context) | write on any doc | For logged collections, writes `activity/{eventId}` with who changed what. The event id is the doc id, so retries cannot log twice. |
| `deliveredLive` / `deliveredTesting` | Firestore trigger | write on `serviceRecords/{id}` | Sets `deliveredAt` when a card becomes delivered, removes it when it leaves delivered. Leaves `updatedAt` alone. |
| `jobListFreeLive` / `jobListFreeTesting` | Firestore trigger | write on `serviceRecords/{id}` | Deletes `jobListItems/{id}` when the card is delivered, cancelled or deleted. |
| `jobListAssignLive` / `jobListAssignTesting` | Firestore trigger | write on `jobListItems/{jobId}` | Copies the assignee onto the card as `assignedToId` / `assignedToName`; clears them when an open job is taken off a list. Reorders are ignored. |
| `storageUsage` | **Callable** | client call | Returns `{database, files, bytes, areas: {<area>: {files, bytes}}}` for a database's photos. Admins of that database only. |

Collections the activity log covers: `serviceRecords` (job), `vehicles`, `customers`, `parts`, `users` and `userPins` (team), `settings` and `config` (settings).

```mermaid
sequenceDiagram
  participant App
  participant FS as Firestore
  participant Fn as Cloud Functions
  participant Auth as Firebase Auth
  App->>FS: update users/{uid}.role (admin)
  FS-->>Fn: roleClaims trigger
  Fn->>Auth: setCustomUserClaims(roles: {db: role})
  Fn->>FS: activity trigger writes activity/{eventId}
  Note over App: user's app waits 10 s,<br/>then getIdToken(true)
```

### Calling `storageUsage`

Errors: `invalid-argument` (bad database id) and `permission-denied` (not an admin of that database). Used in Settings › Database.

> **In Flutter:**
> ```dart
> final result = await FirebaseFunctions.instanceFor(region: 'asia-south1')
>     .httpsCallable('storageUsage')
>     .call({'database': databaseId});
> ```

Function changes need their own deploy (`firebase deploy --only functions`).

---

## Firestore rules summary

Shared helpers:

| Helper | Meaning |
| --- | --- |
| active role | signed in and the `users` doc resolves to admin, technician or assistant (or token `admin == true`) |
| technician | technician **or** admin |
| `isNewRecordByMe` | `technicianId == auth.uid` and `createdAt == updatedAt == request.time` |
| `isStampedEdit` | `updatedAt == request.time`, required on every update |

Each create and edit allows only the listed keys. **Adding a field means updating the rules and their tests too**, and deploying rules together with the client change.

| Collection | Read | Create | Update | Delete |
| --- | --- | --- | --- | --- |
| `users/{uid}` | get: self or active role; list: active role | self only, no role, email matches token | self: `name, status, photoURL`; admin: valid user, `createdAt` fixed, may only clear `pin` | admin, not self |
| `userPins/{uid}` | get: self or admin; list: admin | admin: `{pin: 4–6 digits, updatedAt}` | admin | admin |
| `partCosts/{partId}` | admin | admin: `{purchasePrice: 0–9,999,999, updatedAt}` | admin | admin |
| `customers` | active role | technician or assistant; name 1–100, phone 1–30 | technician: `name, phone` | admin |
| `vehicles` | active role | technician or assistant; make 1–50, plate 1–30 | technician: `make, model, color, plateNumber, passwordOrPin` | admin |
| `parts` | active role | technician; stock int ≥ 0, price ≥ 0 | technician; `createdAt` fixed | admin |
| `serviceRecords` | active role | technician or assistant; totals add up (±0.01); no `partsUsed`; `parts` ≤ 200 | see below | admin |
| `jobListItems/{jobId}` | active role | admin, or technician assigning self; card pending, in progress or completed; assignee exists | admin: `position` only | admin |
| `walkIns` | active role | technician | technician, open repairs only | admin |
| `activity` | admin | never | never | never |
| `settings/{id}` | active role | admin | admin | admin |
| `config/android` | anyone, even signed out | admin: `{minVersion: null or version, updatedAt}` | admin | — |
| `config/maintenance` | anyone, even signed out | admin: `{active, message ≤ 300 or null, updatedAt}` | admin | — |

### Job card updates

There are three separate ways a `serviceRecords` update can pass:

| Who | Allowed |
| --- | --- |
| Technician / admin | only editable keys change; money fields unchanged **or** `totalCost ≈ laborCost + partsCost`; no `partsUsed` left in the result |
| Assistant | only `photos` and `updatedAt`, and only **adding** photos |
| Admin "worked by" | only `assignedToId`, `assignedToName`, `updatedAt`, on a completed/delivered/cancelled card that is not in `jobListItems` |

`photos.size()` must stay ≤ 40.

Rules tests (`firestore.rules.test.ts`, `storage.rules.test.ts`) are not part of `npm test`; they need the Firestore emulator on `localhost:8080`.

---

## Storage rules summary

Bucket `laluzgarage-photos-mumbai`. Every path starts with the database id. Everything not matched is denied.

| Path | Read | Create | Delete |
| --- | --- | --- | --- |
| `{db}/serviceRecords/{recordId}/{file}` | active role | active role; write-once | technician/admin, or the uploader within 1 hour |
| `{db}/parts/{partId}/{file}` | active role | technician/admin | technician/admin |
| `{db}/walkIns/{walkInId}/{file}` | active role | technician/admin | technician/admin |
| `{db}/users/{uid}/{file}` | self or active role | self | self |

Upload requirements on every create:

| Requirement | Value |
| --- | --- |
| Content type | `image/jpeg` |
| Size | under 3 MB |
| File name | `^[a-zA-Z0-9_-]{1,64}\.jpg$` |
| Custom metadata | `uploadedBy: <uid>` |
| Database id | valid id format |

**Role source:** Storage rules cannot read Firestore cheaply, so they use the ID-token claim `roles[db]` set by `roleClaims*`, or the claim `admin == true`. A user whose role just changed must refresh their token (`getIdToken(true)`) before uploading; see [Photo Pipeline](Photo-Pipeline#role-claim-refresh).
