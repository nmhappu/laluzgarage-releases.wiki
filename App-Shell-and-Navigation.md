# App Shell and Navigation

The Android app decides its top-level screen with a fixed chain of **gates** (update, maintenance, auth, approval, theme), then shows the signed-in app. The signed-in app is **not a route stack**: it is an always-present tabs layer with full-screen layers stacked over it, driven by flags in an `AppNavigator`. On tablets, details open in a side sheet instead of as layers.

Source: `ui/LaluzApp.kt`, `ui/SignedInApp.kt`, `ui/SignedInScreens.kt`, `ui/MainShell.kt`, `ui/LayerTransitions.kt`, `ui/navigation/*`, `ui/layout/*` (all under `compose-app/app/src/main/java/dev/appu/laluzgarage/`). Related: [Auth, Roles and App Gates](Auth-Roles-and-App-Gates), [Sign-in and Gate Screens](Sign-in-and-Gate-Screens), [Motion and Transitions](Motion-and-Transitions).

---

## 1. Startup

| Concern | Android | In Flutter |
|---|---|---|
| Splash | `installSplashScreen()`; Android 12+ animated wordmark (800 ms, held at least 800 ms); 8–11 static. Background = theme `surface` (`#F1F5F9` light / `#07080A` dark) so the hand-off to the in-app loading logo is seamless | `flutter_native_splash` with `color`/`color_dark`; `FlutterNativeSplash.preserve()` then `remove()` after 800 ms |
| Orientation | Smallest width < 600dp → portrait lock; tablets rotate | Read shortest side at startup, `SystemChrome.setPreferredOrientations([portraitUp])` |
| Edge-to-edge | Transparent status and nav bars; icon brightness follows theme | `SystemUiMode.edgeToEdge` + `AnnotatedRegion<SystemUiOverlayStyle>`; screens handle insets with `SafeArea` / `MediaQuery.paddingOf` |
| Theme | `ThemeMode {SYSTEM, LIGHT, DARK}` + `dynamicColor` flag, persisted | `MaterialApp(themeMode:)`; see [Design System](Design-System) |
| Session check | `authViewModel.verifySession()` on every lifecycle START (server re-check, at most every 30 min) | `AppLifecycleListener(onResume:)` plus one initial call |
| Keyboard dismiss | Root `clearFocusOnTapOutside()`: unconsumed tap or a vertical scroll start unfocuses | Translucent `GestureDetector` calling `FocusManager.instance.primaryFocus?.unfocus()`, plus `NotificationListener<ScrollStartNotification>` (`dragDetails != null`). `TextField.onTapOutside` alone is not equivalent |

## 2. Gate sequence

One `AnimatedContent` in `LaluzApp.kt` switches between top-level screens with a 300 ms **fade through**. The target is computed in this order:

```mermaid
flowchart TD
    A[App start] --> U{updateRequired != null?}
    U -- yes --> UR[UpdateRequiredScreen]
    U -- no --> M{maintenance.active<br/>and gated?}
    M -- yes --> MS[MaintenanceScreen]
    M -- no --> L{auth loading?}
    L -- yes --> LO[Logo on surface]
    L -- no --> S{user signed in?}
    S -- no --> LG[LoginScreen]
    S -- yes --> R{effective role?}
    R -- none --> PA[PendingApprovalScreen]
    R -- yes --> T{uid in themeChosenBy<br/>on this device?}
    T -- no --> TP[ThemePickerScreen]
    T -- yes --> APP[SignedInApp]
```

"Gated" for maintenance depends on the auth state:

| Auth state | Maintenance gates? |
|---|---|
| LOADING | never |
| UNAUTHENTICATED | unless the user tapped "Admin sign in" (`adminSignIn` flag; back on the login resets it) |
| anything signed in | unless `profile.isAdmin` |

| State | Screen | Notes |
|---|---|---|
| UPDATE_REQUIRED | `UpdateRequiredScreen(minimum)` | Blocks everything, login included. `minimum` held "last non-null" so it stays drawn while fading out |
| MAINTENANCE | `MaintenanceScreen` | Leaves by itself when maintenance turns off |
| LOADING | `LaluzLogo` 128x64 centred on `surface` | Matches the splash |
| UNAUTHENTICATED | `LoginScreen` | |
| PENDING_APPROVAL | `PendingApprovalScreen` | Offers "Use default database" if on a non-default DB |
| CHOOSE_THEME | `ThemePickerScreen` | Once per account per device |
| AUTHENTICATED | `SignedInApp` | |

Screen details: [Sign-in and Gate Screens](Sign-in-and-Gate-Screens). Role resolution: [Auth, Roles and App Gates](Auth-Roles-and-App-Gates). Maintenance and databases: [Maintenance and Databases](Maintenance-and-Databases).

**In Flutter:** a root `AppGate` widget that watches a derived `GateState` enum (Riverpod or Bloc) and renders it through an `AnimatedSwitcher` with fade through. Do not model gates as go_router routes. If go_router is mandated, use `redirect` + `refreshListenable` in the same order and wrap pages in a fade-through `CustomTransitionPage`.

---

## 3. Signed-in model: tabs + layers

```
Stack
 ├─ TabsLayer        (always composed; 4 tabs; floating toolbar or nav rail)
 ├─ LayerHost        (the single top full-screen layer, plus the outgoing one while animating)
 ├─ Side sheet       (tablets only: job / part / vehicle details)
 └─ PartFormSheet    (modal bottom sheet "Add part", nav.isAddingPart)
```

### 3.1 The four tabs

| Enum | Route | Label | Icon |
|---|---|---|---|
| DASHBOARD (default) | `dashboard` | Dashboard | Grid |
| WALK_IN | `walk-in` | Walk-in | Tag |
| INVENTORY | `inventory` | Inventory | Inventory |
| SERVICES | `services` | Services | Wrench |

All four show for every role. **Settings is not a tab**: the avatar button in each top bar opens it. An unknown saved route (e.g. the removed "vehicles" tab) falls back to DASHBOARD.

Tab host behaviour:

- Visited tabs stay alive; only the current one is drawn and hit-tested. 800 ms after launch, unvisited tabs are pre-built one at a time, 250 ms apart.
- Tab switch = 300 ms fade through, no slide. Changing tab clears focus and, on tablets, closes any side-sheet detail.
- Each tab keeps its own scroll position. When the current list is at the top, the toolbar is forced expanded.
- Phone toolbar collapses on scroll: only user drags count (not flings), accumulated in one direction; more than 32dp of content moving up collapses, 32dp the other way expands.
- The toolbar hides entirely while Inventory is in multi-select mode.

**In Flutter:** an `IndexedStack`-like widget with lazy pre-warm, `TickerMode(enabled: false)` and `ExcludeSemantics` for hidden tabs. For toolbar collapse, `NotificationListener<ScrollUpdateNotification>` filtering `dragDetails != null`.

### 3.2 Layers

Lowest first; a higher layer covers a lower one:

`TABS < SETTINGS < JOB_LISTS < VEHICLE < PART < JOB < JOB_EDIT < INTAKE < PIN`

`topLayer` picks the one visible layer:

| Condition (first match) | Layer | Screen |
|---|---|---|
| `isSwitchingOperator` | PIN | `AdvisorPinScreen` ("Switch operator") |
| `isIntakeOpen` | INTAKE | `IntakeScreen` ([Intake](Intake)) |
| `editingRecordId != null` | JOB_EDIT | `JobEditScreen` |
| job open and phone | JOB | `JobCardScreen` ([Services and Job Cards](Services-and-Job-Cards)) |
| part open and phone | PART | `PartDetailScreen` ([Inventory](Inventory)) |
| vehicle open and phone | VEHICLE | `VehicleDetailScreen` ([Vehicles](Vehicles)) |
| `isJobListsOpen` | JOB_LISTS | `JobListsHost` ([Job Lists](Job-Lists)) |
| `isSettingsOpen` | SETTINGS | `SettingsHost` ([Settings](Settings)) |
| otherwise | TABS | |

Rules:

- Only the top layer is built (plus the outgoing one during a transition). TABS is always built underneath.
- SETTINGS and JOB_LISTS keep their inner state while covered by a detail opened from them; state is dropped when the layer closes.
- Every non-TABS layer blocks touches to the tabs and removes them from the accessibility tree. A layer change clears focus. Returning to TABS forces the toolbar expanded.
- On tablets, opening an item from Settings or Job Lists first closes that layer (tablet details live in the side sheet *under* it). On phones the detail opens over Settings and back returns to it.
- Direction: `isForward(from, to) = from == TABS || (to != TABS && to.ordinal > from.ordinal)`. INTAKE and PIN rise as sheets; the rest slide. See [Motion and Transitions](Motion-and-Transitions).

### 3.3 `AppNavigator` state

Saved across process death (dropped on sign-out):

```
currentDestination = DASHBOARD    isSwitchingOperator    isIntakeOpen
openVehicleId?   openPartId?      isAddingPart           isSettingsOpen
settingsStartRoute = HOME         editingRecordId?       toolbarExpanded = true
railExpanded (default: width >= 1200)                     isJobListsOpen
// not saved: jobListsStartTechnicianId?, focusServicesSearch
```

The open job card is not in the navigator; it is `jobCardViewModel.uiState.activeEditingRecord`.

Methods: `navigate(dest)`, `showServices(focusSearch)`, `openSettings(route)`, `openJobLists(technicianId?)`, `closePartAndVehicle()`, `finishIntake()` (close intake + part + vehicle, go to SERVICES).

**In Flutter:** keep this model literally: a `ChangeNotifier` (or Riverpod notifier) with these fields, persisted with `RestorationMixin` or shared_preferences, a computed `topLayer`, and a custom `LayerSwitcher` that keeps the outgoing child during its exit and picks the transition from `(from, to)`. go_router is a poor fit (tabs never unmount, transition depends on the layer pair). If you must use it, put the tabs in one `StatefulShellRoute.indexedStack` and drive layers as state inside it.

---

## 4. FAB per tab and role

| Tab | Role | FAB label | Action |
|---|---|---|---|
| INVENTORY | all | "Create service" (if showing services) / "Create part" | Opens `PartFormSheet` |
| WALK_IN | admin, technician (`canEditWalkIns`) | "New walk-in" | `walkInViewModel.openNew()` ([Walk-ins](Walk-ins)) |
| WALK_IN | assistant | "New intake" | as below |
| DASHBOARD, SERVICES | all | "New intake" | `intakeViewModel.start()`, FAB registered as container source `"intake"`, `isIntakeOpen = true` |

On tablets the FAB first closes any open side-sheet detail.

Other role differences in the shell:

| Check | Who | Effect |
|---|---|---|
| `operatorIsAdmin` | admin | Delete jobs/parts, sees all job queues, **red** avatar ring (others blue) |
| `canEditVehiclePin` | admin, technician | Change vehicle PIN |
| Job card Edit button | admin, technician, tablets only | Opens JOB_EDIT |
| `usesJobLists` | admin, technician | Job Lists card on dashboard (on top for technicians) |

**Active operator:** after "Switch operator" (PIN layer), `activeOperator` overrides the signed-in profile for name, photo and role. Name fallback: profile.name, user.displayName, email local part, "Operator". See [Team Management](Team-Management).

---

## 5. Back handling

Newest registered handler wins (Compose `BackHandler`).

- Each layer screen handles its own back: close itself; intake goes back a step; a job card with unsaved edits asks to discard.
- Login mail view → start view. Admin sign-in over maintenance → maintenance screen. Expanded top-bar search → collapses. Tablet modal side sheet → closes.

**Predictive back** is added only for layers whose back simply closes them:

| Layer | Back target (first open) | On commit |
|---|---|---|
| JOB | none if job is dirty; else PART, VEHICLE, JOB_LISTS, SETTINGS, TABS | `jobCardViewModel.closeRecord()` |
| PART | VEHICLE, JOB_LISTS, SETTINGS, TABS | `openPartId = null` |
| VEHICLE | JOB_LISTS, SETTINGS, TABS | `openVehicleId = null` |
| others | none (screen's own handler) | |

The preview visual (scale 1 → 0.9, corners 0 → 28dp, scrim 0 → 0.32) is described in [Motion and Transitions](Motion-and-Transitions#8-predictive-back).

**In Flutter:** `PopScope(canPop: false)` at each layer, or one root back dispatcher that asks the navigator. For the preview on custom layers, use `WidgetsBindingObserver.handleStartBackGesture` / `handleUpdateBackGestureProgress` / `handleCommitBackGesture` / `handleCancelBackGesture` (Flutter 3.22+). Plain back without preview is an acceptable first version.

---

## 6. Adaptive layout

Width is the current window width in dp, recomputed on rotation (`layout/Adaptive.kt`).

| Width | Flag | Behaviour |
|---|---|---|
| < 600 | phone | Floating toolbar + FAB at bottom; details are full-screen layers; portrait locked |
| ≥ 600 | `isTablet` | Nav rail on the left (collapsed), no floating toolbar; job/part/vehicle open in a **side sheet** (modal); lists sit in a `TabletContentCard`; top bar 96dp |
| ≥ 840 | `showsJobTable` | Services renders as a table instead of cards |
| ≥ 1200 | `isLarge` | Rail starts expanded; side sheet is **coplanar** (content reflows beside it) |

- The rail's expanded default re-applies only when crossing 1200 (e.g. rotation); otherwise the user's toggle stands.
- Phone layouts cap content at `MaxContentWidth = 640dp`, centred.

### Tablet shell

Layout: `Row[ LaluzNavRail, Expanded(Stack[content, sheet]) ]` on `surface`.

| Part | Spec |
|---|---|
| Side sheet | 400dp wide `RaisedCard`; top offset = page top bar height (64 on Dashboard, 96 on list tabs) |
| Coplanar (≥1200) | Animated inset `open ? 424 : 0` (300 ms in / 250 out, emphasized); `TabletContentCard` shrinks by the inset so lists reflow; padding end/bottom 24 |
| Modal (600–1199) | Black scrim 0 → 0.32, tap closes; sheet slides in from the right, no fade; 24dp padding all round |
| Switching details | Fade through 300 ms keyed `job:<id>` / `part:<id>` / `vehicle:<id>`; job wins over part over vehicle |
| `TabletTopBar` | 96dp; title (displaySmall) + summary, optional search (max 400 wide), actions, avatar |
| `TabletContentCard` | 28dp radius, `surfaceContainerLow`, margins 24 start/end/bottom |

Components: [Components](Components#navigation).

**In Flutter:** an `Adaptive` `InheritedWidget` (or a small provider) computed from `MediaQuery.sizeOf(context).width`, exposing `isTablet`, `isLarge`, `showsJobTable`. Build the toolbar and rail as custom widgets; stock `NavigationBar`/`NavigationRail` metrics differ.
