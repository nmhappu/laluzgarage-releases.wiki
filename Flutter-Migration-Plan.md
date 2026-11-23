# Flutter Migration Plan

The Flutter app in `flutter/` is a full port of the Android app. It is a third client on the same Firebase project and changes nothing in `compose-app/`, `src/` or the rules. This page sets out the structure, the packages and the order of work. It is a plan; nothing has been built yet.

## Ground rules

- **Same data, same rules.** The Flutter app writes exactly the fields the Android app writes, because `firestore.rules` rejects anything else. [Data Model](Data-Model) and [Firestore Repositories](Firestore-Repositories) are the contract.
- **Start on the testing database.** Point debug builds at `laluzgarage-testing` until the port is trusted.
- **Logic first, UI second.** Billing, filters, statistics and the shot list are plain Dart with unit tests, so they can be checked without a device.
- **Port behaviour, then fix it.** Known quirks (listed on each feature page) are ported as they are and marked with a `// QUIRK:` comment, so fixes can be made on purpose later.

## Proposed structure

```text
flutter/
  lib/
    main.dart                 # Firebase init, ProviderScope, app gates
    app/                      # shell, layers, adaptive layout, router
    core/                     # pure Dart: billing, formatting, filters, statistics, shot list
    data/
      models/                 # Customer, Vehicle, Part, JobCard, WalkIn, WorkshopUser, ...
      repositories/           # service, auth, walk-in, job list, settings, activity, photos
      sync/                   # connectivity and sync state
      photos/                 # compression, upload queue
      update/                 # GitHub release check, APK install bridge
    features/
      auth/ dashboard/ intake/ services/ walkin/ inventory/
      vehicles/ photos/ settings/ joblists/
    ui/
      theme/                  # ColorScheme, TextTheme, ThemeExtension tokens
      components/             # buttons, chips, fields, sync indicator, skeletons, ...
  test/                       # mirrors lib/
  analysis/                   # porting specs (source for this wiki)
  wiki/                       # this wiki
```

## Packages

| Need | Package | Android equivalent |
| :--- | :--- | :--- |
| State and DI | `flutter_riverpod` | ViewModel, StateFlow, Hilt |
| Firebase | `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_storage`, `cloud_functions`, `firebase_crashlytics` | Firebase BoM |
| Google sign-in | `google_sign_in` | Credential Manager + googleid |
| Preferences | `shared_preferences` | DataStore |
| Background uploads | `workmanager` | WorkManager |
| Camera | `camera`, `permission_handler` | CameraX |
| Gallery (admins) | `image_picker` | Photo picker |
| Image compression | `flutter_image_compress` | `PhotoProcessor` |
| Photo viewer | `photo_view` or `extended_image` | `PhotoViewer` / `PhotoTransform` |
| Cached images | `cached_network_image` | Coil |
| Share and links | `share_plus`, `url_launcher` | Intents |
| Bill PDF | `pdf`, `printing` | WebView print / `BillPdf` |
| Charts | hand-drawn `CustomPainter` (or `fl_chart`) | `StatChart` |
| Dynamic colour | `dynamic_color` | Material You |
| Transitions | `animations` | Compose transitions |
| Formatting | `intl` | `Formatters.kt` |
| Version info | `package_info_plus` | BuildConfig |
| Connectivity | `connectivity_plus` | `NetworkMonitor` |

**Navigation:** the Android app is not a route stack (see [App Shell and Navigation](App-Shell-and-Navigation)). The port uses an `IndexedStack` for the four tabs and a small layer controller for full-screen screens, rather than go_router.

## Pieces that need Android-specific code

| Feature | Why | Plan |
| :--- | :--- | :--- |
| Installing a downloaded APK | Uses the package installer | Platform channel ([App Updates](App-Updates)) |
| Sending a bill PDF straight into a WhatsApp chat | Uses an undocumented intent extra | Platform channel, with `wa.me` text as the fallback ([WhatsApp Messages](WhatsApp-Messages)) |
| Battery and permissions screens | System settings | `permission_handler` plus a little native code |

## Order of work

```mermaid
flowchart TD
    P0[0. Project scaffold, lints, Firebase config] --> P1[1. Theme, tokens, fonts, core components]
    P0 --> P2[2. Models and pure-Dart logic + tests]
    P2 --> P3[3. Repositories and auth]
    P1 & P3 --> P4[4. App gates and shell]
    P4 --> P5[5. Services and job cards, billing]
    P4 --> P6[6. Intake]
    P4 --> P7[7. Inventory and vehicles]
    P5 --> P8[8. Walk-ins and dashboard]
    P6 --> P9[9. Camera, photos, upload queue]
    P4 --> P10[10. Settings, team, statistics, activity]
    P5 --> P11[11. Job Lists]
    P10 --> P12[12. Updates, maintenance, database switch]
```

| Phase | Done when |
| :--- | :--- |
| 0–2 | `flutter analyze` is clean and the billing, filter and statistics tests pass |
| 3–4 | Can sign in on the testing database and see the right gate per role |
| 5–8 | Can take a job from intake to delivered and bill it, matching the Android app |
| 9 | Photos upload offline-first and show up in the Android and web apps |
| 10–12 | Admin features at parity |

## Learning notes

| Kotlin / Compose idea | Flutter idea |
| :--- | :--- |
| `data class` with `copy()` | Immutable class with a `copyWith()` (or the `freezed` package) |
| `StateFlow` collected in Compose | `ref.watch(provider)` in a `ConsumerWidget` |
| `LaunchedEffect` | `initState` or `ref.listen` |
| `remember { mutableStateOf() }` | `StatefulWidget` state or a hook |
| `Modifier.padding()` | `Padding` widget |
| `LazyColumn` | `ListView.builder` |
| `Scaffold`, `TopAppBar`, `NavigationBar`, `NavigationRail` | Same names in Flutter Material 3 |
| `suspend fun` | `Future` with `async`/`await` |
| `Flow` | `Stream` |
