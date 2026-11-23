# Maintenance and Databases

Admins can pause the app for everyone else with maintenance mode, and can switch a device between the live and testing Firestore databases (or a custom one). Both settings are per database: each database has its own `config/maintenance`, and switching databases restarts the app because the Firestore instance is created once per process.

Source: `data/repository/MaintenanceRepository.kt`, `ui/auth/MaintenanceScreen.kt`, `DatabasePreferences`, `DatabaseProber`, and the Maintenance, Testing and Database screens in `ui/settings/`. Related: [Settings](Settings), [Auth, Roles and App Gates](Auth-Roles-and-App-Gates).

## Maintenance mode

Stored at `config/maintenance`:

| Field | Type | Notes |
| :--- | :--- | :--- |
| `active` | bool | |
| `message` | string or null | Up to 300 characters |
| `updatedAt` | Timestamp | Server timestamp |

Anyone can read it. Both apps listen from launch; a listener error counts as "off". While active, everyone except signed-in admins sees the maintenance screen on Android and web. The gate lives in the app shell, see [Sign-in and Gate Screens](Sign-in-and-Gate-Screens).

### Screen

- Status card: "Maintenance mode is on" ("Only admins can use the app on {databaseId}...") in warning colors, or "Maintenance mode is off".
- Switch "Maintenance mode" (edits a draft).
- Optional note field "Note to the team (optional)", max 300, with a counter.
- "Save", enabled when the draft differs from the saved value.

The draft resets whenever the saved value changes (for example another admin saved). Turning it **on** first asks "Turn on maintenance mode?", warning that phones on 2.1.6 or older aren't stopped.

```dart
db.doc('config/maintenance').set({
  'active': active,
  'message': note.trim().isEmpty ? null : note.trim().substring(0, min(300, note.trim().length)),
  'updatedAt': FieldValue.serverTimestamp(),
});
```

## Live vs testing databases

| Database | Used by | Chip |
| :--- | :--- | :--- |
| `laluzgarage-live` | Stable builds by default | Live |
| `laluzgarage-testing` | `-dev` builds by default | Testing |
| Custom ids | Added by an admin on this device | Custom |

All share one Firebase project and the photos bucket `laluzgarage-photos-mumbai` (paths are prefixed with the database id). Users, roles, rules config and maintenance are separate per database, so an admin must have a profile in the target database.

| Preference | Meaning |
| :--- | :--- |
| `firestore_database_id` | Selected id (default is a build constant) |
| `firestore_custom_database_ids` | String set of custom ids, validated and sorted |

Valid id: `^[a-z][a-z0-9-]{2,61}[a-z0-9]$`. The active id is fixed for the life of the process.

## Switching flow

Reached through Settings › Testing › Database (admins). The Database screen shows the active id, the [storage usage card](Settings), the database list, "Add database" and "The app restarts when you switch."

```mermaid
flowchart TD
  A[Tap a non-active database] --> B{"Switch to {id}?"}
  B -- Cancel --> Z[Stay]
  B -- "Switch & restart" --> C[Save id to prefs synchronously]
  C --> D[Relaunch with NEW_TASK and CLEAR_TASK]
  D --> E[Kill process after 150ms]
  E --> F[New process opens Firestore with the saved id]
```

The dialog for live warns "Changes you make will be real." Both remind "Your admin profile must exist there too."

### Adding a custom database

The "Add database" sheet takes an id, then "Test" probes it by reading `users/{uid}` **from the server**:

| Result | Message |
| :--- | :--- |
| Success | "Connected" / "Database found." ("Add to list" becomes enabled) |
| NOT_FOUND | Database not found. |
| PERMISSION_DENIED | No access to this database. |
| Not signed in | Sign in again to test. |
| Already listed | Already in the list. |
| Other | Couldn't reach the database. |

## Testing hub

Settings › Testing (admins) holds "Database" plus two camera trial rows ("Camera: intake shot list", "Camera: free shooting") that open the capture flow and discard the photos afterwards. See [Camera and Photo Viewer](Camera-and-Photo-Viewer).

> **In Flutter:** build every repository from `FirebaseFirestore.instanceFor(app: Firebase.app(), databaseId: id)`, chosen once at startup from `shared_preferences`. To switch, save the id and either restart (`restart_app` plugin) or tear down and rebuild the root widget with a new instance (a Riverpod `ProviderScope` rebuild works). Probe with `doc.get(const GetOptions(source: Source.server))` and catch `FirebaseException.code`. See [Firestore Repositories](Firestore-Repositories).
