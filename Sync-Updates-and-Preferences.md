# Sync, Updates and Preferences

This page covers the parts of the app that sit around the data: the sync indicator, switching between the live and testing Firestore databases, maintenance mode, the forced minimum version and the GitHub release update check, plus every saved preference key. Most of these are read before the user signs in, so they start at app launch.

Related pages: [Maintenance and Databases](Maintenance-and-Databases) · [App Updates](App-Updates) · [Settings](Settings) · [Auth, Roles and App Gates](Auth-Roles-and-App-Gates#app-gates) · [Firestore Repositories](Firestore-Repositories)

---

## App startup order

```mermaid
flowchart TD
  A[Firebase.initializeApp] --> B[Load preferences<br/>blocking, once]
  B --> C[Pick active database id]
  C --> D["Create Firestore for that id<br/>persistence on, 100 MB cache"]
  D --> E[Auth, Storage bucket,<br/>background work]
  E --> F[Reconcile photo queue]
  F --> G[Start config listeners:<br/>maintenance, required version]
  G --> H[Splash ≥ 800 ms, then gates]
```

Phones (smallest width under 600 dp) are locked to portrait; tablets rotate.

> **In Flutter:** do steps A–D in `main()` before `runApp`. Firestore settings must be applied before the first read:
> ```dart
> final db = FirebaseFirestore.instanceFor(app: Firebase.app(), databaseId: activeId);
> db.settings = const Settings(persistenceEnabled: true, cacheSizeBytes: 100 * 1024 * 1024);
> ```

---

## Network monitor

`NetworkMonitor.isOnline` is true only when the default network has internet **and is validated** (Android checked it can reach the internet). Repositories use it to decide whether to wait for a server ack.

> **In Flutter:** `connectivity_plus` only says a network is connected; add a reachability check such as `internet_connection_checker_plus` to match "validated".

---

## Sync indicator

The signed-in app shows a small sync status. `SyncManager` fetches the four core collections from the server, then waits until the live listeners have caught up.

| Phase | Label | Meaning |
| --- | --- | --- |
| `IDLE` | (hidden) | nothing to show |
| `SYNCING` | "Syncing data" | fetching from the server, progress 0–0.75 |
| `LOADING` | "Loading data" | waiting for listeners, progress 0.75–1 |
| `DONE` | "All set" | shown for 1.2 s, then back to idle |
| `OFFLINE` | "Offline · saved data" | the server could not be reached; cached data is shown |

```mermaid
stateDiagram-v2
  [*] --> SYNCING: onAppStart / refresh
  SYNCING --> OFFLINE: any server fetch failed
  SYNCING --> LOADING: all 4 fetched (min 700 ms)
  LOADING --> DONE: listeners reported all 4 (max 8 s, then min 550 ms)
  DONE --> IDLE: after 1200 ms
  OFFLINE --> IDLE
```

Algorithm (`runSync`, one run at a time):

1. Set `SYNCING, 0`.
2. In parallel, `get(Source.server)` the same queries the listeners use, for `serviceRecords`, `vehicles`, `customers`, `parts`. Progress = `0.75 × fetched / 4`.
3. Hold until at least 700 ms have passed.
4. If any fetch failed, finish as `OFFLINE`.
5. Set `LOADING, 0.75`. Wait up to 8 s until each listener has reported its collection. Progress 1, hold at least 550 ms.
6. Finish as `DONE`, show it for 1200 ms, then `IDLE`.

It runs once per process when the signed-in app first shows, and again on dashboard pull-to-refresh (ignored while running). Errors finish as `OFFLINE`; cancellation resets to `IDLE`.

---

## Databases: live and testing

One Firebase project has two Firestore databases.

| Id | Used by |
| --- | --- |
| `laluzgarage-live` | stable builds (default) |
| `laluzgarage-testing` | `-dev` builds (default) |

| Concept | Rule |
| --- | --- |
| Default | build version contains `-dev` ⇒ testing, else live |
| Active | pref `firestore_database_id` if set, else the default. **Fixed for the whole process.** |
| Valid custom id | `^[a-z][a-z0-9-]{2,61}[a-z0-9]$` |
| Switch | admins only: save the pref to disk now, then restart the app |
| Custom ids | added to pref `firestore_custom_database_ids` (built-ins and duplicates ignored) |
| Pending approval | offers "Use default database" when active ≠ default |

Firestore settings cannot change after first use, so switching means a process restart. Photo Storage paths also start with the database id ([Photo Pipeline](Photo-Pipeline#storage-paths)). Cloud Functions only run for the two built-in databases.

### Database probe

Before switching, `DatabaseProber.probe(id)` reads `users/{uid}` from the server in that database:

| Result | When |
| --- | --- |
| FOUND | read succeeded |
| NOT_FOUND | error `not-found` (database does not exist) |
| NO_ACCESS | error `permission-denied` |
| UNREACHABLE | any other error |
| SIGNED_OUT | no signed-in user |

> **In Flutter:** set the default with a flavor or `--dart-define=DEFAULT_DB=...`, or derive it from `package_info_plus`. To switch, persist the id and restart (`restart_app` on Android). Recreating the widget tree alone is not enough, because the Firestore instance keeps its settings.

The screens are on [Maintenance and Databases](Maintenance-and-Databases).

---

## Maintenance mode

Document `config/maintenance`, readable by anyone (even signed out), written by admins.

| Field | Type | Notes |
| --- | --- | --- |
| active | bool | `active == true` turns it on |
| message | String? | trimmed, max 300 chars, empty ⇒ null |
| updatedAt | Timestamp | |

- A listener runs for the whole process, starting before sign-in. On error it keeps the previous value (off at first).
- While active, everyone except admins sees the maintenance screen. Signed-out users can tap "Admin sign in". See [Auth, Roles and App Gates](Auth-Roles-and-App-Gates#app-gates).

---

## Required version

Document `config/android`, readable by anyone, written by admins: `{minVersion: String or null, updatedAt}`.

### Version format

`2.1.0` (stable), `2.1.0-dev`, `2.1.0-dev.2`. A leading `v` or `release-` is stripped. Unknown is `0.0.0`.

| Rule | Detail |
| --- | --- |
| Valid minimum | `^\d{1,3}\.\d{1,2}\.\d{1,2}(?:-dev(?:\.\d{1,3})?)?$` |
| Pre-release | contains `-dev`, `-alpha`, `-beta`, `-canary` or `-rc` |
| Compare | numeric major.minor.patch; a release is higher than its pre-releases; pre-release parts compare numerically (`dev.10 > dev.9 > dev`) |
| Blocks | minimum is valid, installed is known, and `installed < minimum` |

Admin input checks: blank clears it; invalid ⇒ "Use a version like 2.1.5 or 2.1.6-dev."; newer than this phone ⇒ "Newer than this phone ({installed}), so it would be locked out too."

Android version codes, for reference: `major×10,000,000 + minor×100,000 + patch×1,000 + (dev ? min(devN, 998) : 999)`.

---

## GitHub release update check

Android builds are published as GitHub releases. Pushing a tag like `2.1.0` makes a stable release; `2.1.0-dev` or `-dev.N` makes a dev one.

```mermaid
flowchart LR
  A[GET releases<br/>per_page=100] --> B[Drop drafts]
  B --> C{channel}
  C -- dev --> D[prerelease or<br/>pre-release tag]
  C -- stable --> E[the others]
  D --> F[Sort by version, newest first]
  E --> F
  F --> G[First with an .apk asset]
  G --> H{newer than installed?}
  H -- yes --> I[Update card on dashboard<br/>unless tag dismissed]
```

| Item | Value |
| --- | --- |
| Endpoint | `GET https://api.github.com/repos/nmhappu/laluzgarage-releases/releases?per_page=100` |
| Headers | `Accept: application/vnd.github.v3+json`, `User-Agent: LaluzGarage-Updater` |
| Timeouts | 15 s (API), 30 s (download) |
| Rate limit | HTTP 403/429 ⇒ "GitHub's hourly limit reached" |
| APK asset | name ends `.apk` or type `application/vnd.android.package-archive` |
| Launch check | once per process if auto-check is on; one request covers both channels |
| Revert offer | on the stable channel, when a dev build is installed and the latest stable is older |
| Release notes | trimmed lines, no headings, rules or CI boilerplate, bullets stripped, max 12 lines |

Download goes to `cacheDir/updates/<name>.apk` via a `.part` file, checks the byte count, and is installed through Android's PackageInstaller (needs "install unknown apps"). Details on [App Updates](App-Updates).

> **In Flutter:** `package_info_plus` for the installed version, `dio` or `http` for the API and download, `ota_update` or `open_filex` with `REQUEST_INSTALL_PACKAGES`, and `permission_handler` for `Permission.requestInstallPackages`.

---

## Saved preferences

All preferences live in one Android DataStore file, `laluz_prefs`. It is loaded once, blocking, at startup (the database id and the first-frame theme depend on it). Reads come from memory; writes go to disk in the background, except `setNow`, which waits (used before a restart). A corrupt file reads as empty.

| Key | Type | Default | Owner |
| --- | --- | --- | --- |
| `firestore_database_id` | String | build default | database selection |
| `firestore_custom_database_ids` | Set<String> | {} | database selection |
| `workshop_custom_tags` | String (JSON array) | `["tech"]` | team tags |
| `theme_mode` | `SYSTEM` / `LIGHT` / `DARK` | `SYSTEM` | theme |
| `dynamic_color` | bool | false | theme (Material You) |
| `theme_chosen_by` | Set<String> of uids | {} | first sign-in theme picker done |
| `laluz_ota_channel` | `"stable"` / `"dev"` | stable | updates |
| `laluz_ota_auto_check` | bool | true | updates |
| `laluz_ota_dismissed_stable` | String (tag) | null | updates |
| `laluz_ota_dismissed_dev` | String (tag) | null | updates |
| `laluz_services_board` | bool | — | Services screen layout |

> **In Flutter:** `await SharedPreferencesWithCache.create(...)` (or `SharedPreferences.getInstance()`) in `main()` before creating Firestore. Store sets as `List<String>`. Keep the same key names if you want to reason about the two apps side by side; Flutter cannot read the Android DataStore file directly, so existing installs start with defaults.
