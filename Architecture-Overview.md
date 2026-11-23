# Architecture Overview

LaluZ Garage has no backend server of its own. Each client app reads and writes Firestore and Cloud Storage directly. The security rules decide what each signed-in user may do, and a handful of Cloud Functions react to changes or answer one callable request. This page shows how the pieces connect and where each one lives in the repository.

## The big picture

```mermaid
flowchart TB
    subgraph Clients
        W[Web app<br/>React 19 + Vite + Tailwind v4<br/>src/]
        A[Android app<br/>Kotlin + Compose + Hilt<br/>compose-app/]
        F[Flutter app - in progress<br/>flutter/]
    end
    subgraph Firebase
        AU[Firebase Auth<br/>email and Google]
        FS[(Firestore<br/>laluzgarage-live<br/>laluzgarage-testing)]
        ST[(Cloud Storage<br/>photos bucket, Mumbai)]
        CF[Cloud Functions<br/>Node 22, asia-south1]
        R{{firestore.rules<br/>storage.rules}}
    end
    GH[GitHub Releases<br/>APK downloads]
    WA[WhatsApp]

    W & A & F --> AU
    W & A & F -->|reads and writes| R --> FS
    W & A & F -->|photos| R --> ST
    FS -->|triggers| CF
    CF -->|role claims| AU
    CF -->|activity, stamps, cleanup| FS
    CF -->|delete photos| ST
    A & F -->|update check| GH
    W & A & F -->|wa.me links, bill PDFs| WA
```

## Repository layout

| Path | What it is |
| :--- | :--- |
| `src/` | Web app (React 19, TypeScript, Vite, Tailwind v4). Tests sit beside the code as `*.test.ts`. |
| `compose-app/` | Android app (Kotlin, Compose, Material 3 Expressive, Hilt). minSdk 26. |
| `flutter/` | Flutter port (new). `analysis/` holds the porting specs, `wiki/` holds this wiki. |
| `functions/` | Cloud Functions (Node 22, JavaScript). |
| `firestore.rules`, `storage.rules` | The security boundary, with `*.rules.test.ts` tests that run on the emulator. |
| `docs/` | Design system, feature status, photo notes. |
| `.github/workflows/` | `release.yml` (APK on version tag), `docker-publish.yml` (web image), `android-tests.yml`, `web-checks.yml`. |

## Firestore collections

`customers`, `vehicles`, `parts`, `partCosts` (purchase prices, admins only), `serviceRecords` (job cards), `users`, `userPins`, `activity`, `jobListItems`, `walkIns`, `settings/*`, `config/android`, `config/maintenance`. Every other path is denied. See [Data Model](Data-Model).

There are two databases in the same project. Stable builds use `laluzgarage-live`, `-dev` builds use `laluzgarage-testing`, and admins can switch per device. See [Maintenance and Databases](Maintenance-and-Databases).

## Cloud Functions

Each trigger is deployed twice, once per database.

| Function | Kind | What it does |
| :--- | :--- | :--- |
| `roleClaims*` | Firestore trigger on `users` | Copies the user's role into their auth token claims |
| `cardPhotos*` | Trigger | Deletes a job card's photos from Storage when the card is deleted |
| `activity*` | Trigger | Writes `activity` entries; clients never write the log |
| `delivered*` | Trigger | Stamps the delivery time when a job becomes `delivered` |
| `jobListFree*` | Trigger | Removes a Job List entry when its job is delivered, cancelled or deleted |
| `jobListAssign*` | Trigger | Stamps assignment details on Job List entries |
| `storageUsage` | Callable | Reports Storage usage to the Settings screen |

Details: [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

## Roles

| Role | In short |
| :--- | :--- |
| `admin` | Everything: team, statistics, activity, maintenance, database switch, purchase prices, Job List assignment |
| `technician` | Works job cards; sees their own Job List queue ("Your Assignments") |
| `assistant` | A narrower staff role; the exact limits are in the per-role tables on each feature page |
| none | Signed in but waiting for approval (pending approval screen) |

The role is read from `role`, then from the legacy `tags`, and otherwise the user is unassigned. The web app, Android app and rules all use the same order. See [Auth, Roles and App Gates](Auth-Roles-and-App-Gates) and [Team Management](Team-Management).

## Core business rules

- **Job status:** `pending` → `in-progress` → `completed` → `delivered`, or `cancelled`. See [Services and Job Cards](Services-and-Job-Cards).
- **Billing:** `partsCost = sum(unitPrice × quantity)` minus line discounts, and `totalCost = laborCost + partsCost`. See [Billing and Bills](Billing-and-Bills).
- **Partial updates, not transactions:** totals and stock move with `FieldValue.increment`. Saving a job card writes only the fields that changed. See [Firestore Repositories](Firestore-Repositories).
- **Stock:** only [Walk-ins](Walk-ins) move `stockQuantity`. Job cards do not. Services (a part `kind`) are never stocked.
- **Locale:** INR and `+91` phone numbers.

## Android app internals

```mermaid
flowchart LR
    UI[Compose screens] --> VM[ViewModels<br/>StateFlow]
    VM --> REPO[Repositories<br/>ServiceRepository, AuthRepository, ...]
    REPO --> FB[Firebase SDKs]
    REPO --> DS[DataStore preferences]
    WM[WorkManager<br/>photo upload, cleanup] --> FB
    HILT[Hilt DI] -.provides.-> VM & REPO & WM
```

- **Gates:** `ui/LaluzApp.kt` decides between update required, maintenance, sign-in, pending approval, theme choice and the signed-in app.
- **Signed-in app:** `ui/SignedInApp.kt` keeps four tabs (Dashboard, Walk-in, Inventory, Services) alive, with full-screen "layers" on top. See [App Shell and Navigation](App-Shell-and-Navigation).
- **Background work:** WorkManager uploads queued photos and cleans up. See [Photo Pipeline](Photo-Pipeline).

## How the Flutter port maps onto this

| Android | Flutter |
| :--- | :--- |
| Compose `@Composable` | `Widget` (StatelessWidget, StatefulWidget) |
| ViewModel + StateFlow | Riverpod `Notifier` / `StreamProvider` |
| Hilt | Riverpod providers |
| Firebase Android SDKs | FlutterFire (`firebase_auth`, `cloud_firestore`, `firebase_storage`, `cloud_functions`) |
| DataStore | `shared_preferences` |
| WorkManager | `workmanager` |
| CameraX | `camera` |
| Material 3 theme | `ThemeData(useMaterial3: true)` plus a `ThemeExtension` |

See [Flutter Migration Plan](Flutter-Migration-Plan).
