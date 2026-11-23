# Settings

Settings is a self-contained area of the Android app with its own small back stack, reached from the app shell. It hosts the profile header, theme, WhatsApp templates, app updates and permissions for everyone, plus admin-only tools (team, statistics, activity log, maintenance, testing and database switching). On tablets it becomes a two-pane layout with the menu always visible on the left.

Source: `compose-app/app/src/main/java/dev/appu/laluzgarage/ui/settings/`.

## Routes

Settings keeps one `route` variable (saved across process death) instead of using the main navigator.

```
HOME, TEAM, MEMBER, STATS, STAT_DETAIL, TECHNICIANS, TECHNICIAN_DETAIL, ACTIVITY,
ACTIVITY_DETAIL, WHATSAPP, UPDATES, THEME, TESTING, DATABASE, MAINTENANCE, PERMISSIONS, VEHICLES
```

Host inputs: all service records (shared workshop stream), the signed-in profile, theme state and callbacks, `onLogOut`, `onClose`, `onOpenActivityItem(kind, id)`, a `vehiclesPage` builder (the Vehicles page is drawn by the shell, see [Vehicles](Vehicles)), and `startRoute` (HOME, or UPDATES when opened from a dashboard update card).

On open, `SettingsViewModel.onOpen()` starts the team listener and loads the WhatsApp templates.

## Home entries and role gating

| Route | Title | Supporting text | Who |
| :--- | :--- | :--- | :--- |
| VEHICLES | Vehicles | Every vehicle on file, with its owner & service history | Everyone |
| TEAM | Team Management | Advisors, technicians & role permissions | Admin |
| THEME | Theme | Live summary, e.g. "System · Material You" | Everyone |
| STATS | Statistics | Workshop throughput, financials & business intelligence | Admin |
| ACTIVITY | Activity log | Who created, edited or deleted job cards, vehicles, parts & team | Admin |
| WHATSAPP | WhatsApp | Vehicle intake & delivery notification templates | Everyone (save is admin-only by rules) |
| UPDATES | App Updates | GitHub release channels, APK installation & build information | Everyone |
| PERMISSIONS | Permissions | Camera and app updates: what's on and why | Everyone |
| MAINTENANCE | Maintenance | Pause the app for the team while you work on data | Admin |
| TESTING | Testing | (none) | Admin |

The App Updates row shows a "New" chip when an update is Available, Downloading or Installing. A final separate row, "Log out" (error tint), asks "Log out?" before calling `onLogOut()`.

**Admin lock.** If a non-admin ends up on any admin route (for example after a role change restores old state), Settings shows HOME and resets the route. MEMBER with no form falls back to TEAM.

Related pages: [Team Management](Team-Management), [Statistics](Statistics), [Activity Log](Activity-Log), [App Updates](App-Updates), [Maintenance and Databases](Maintenance-and-Databases), [WhatsApp Messages](WhatsApp-Messages).

## Profile header

An 88dp avatar circle (initials under the photo, a 2dp role-colored ring), the name, email and a role pill: "Workshop Admin", "Technician", "Assistant", or "Awaiting a role". The top bar has a sun/moon button that only flips light and dark; the full choice is on the Theme screen.

## Back navigation

| Current route | Back goes to |
| :--- | :--- |
| HOME, or the `startRoute` it opened on | Close Settings |
| MEMBER | Clear the member form, then TEAM |
| WHATSAPP | Discard the template draft, then HOME |
| STAT_DETAIL, TECHNICIANS | STATS |
| TECHNICIAN_DETAIL | TECHNICIANS |
| ACTIVITY_DETAIL | Clear selection, then ACTIVITY |
| DATABASE | TESTING |
| Anything else | HOME |

On phones each page slides; it slides "forward" when the target route's enum ordinal is greater than the current one.

## Tablet two-pane layout

- Left pane: fixed 473dp, always HOME. Its back arrow closes Settings.
- Right pane: fills the rest, inside a raised card, with a fade-through transition. When the route is HOME it shows TEAM for admins and THEME for others.
- Top-level pages in the right pane close Settings on back; nested pages (MEMBER, STAT_DETAIL, TECHNICIANS, TECHNICIAN_DETAIL, DATABASE, ACTIVITY_DETAIL) use the table above.

> **In Flutter:** a `SettingsHost` `StatefulWidget` holding the route enum, wrapped in `PopScope` for system back. Phone: `AnimatedSwitcher` with a slide transition (or a nested `Navigator`). Tablet: `Row(children: [SizedBox(width: 473, child: home), Expanded(child: Card(child: AnimatedSwitcher(...)))])`. See [App Shell and Navigation](App-Shell-and-Navigation) and [Motion and Transitions](Motion-and-Transitions).

## Shared building blocks

| Name | What it is | Flutter |
| :--- | :--- | :--- |
| Row group | Rows 2dp apart; corners large on the outer ends, small inside (`connectedRowShape(i, n)`) | Helper returning `BorderRadius` |
| SettingsPage | Top bar with back, centered scrolling body capped at max width, optional bottom bar, snackbar | `Scaffold` + `SingleChildScrollView` + `ConstrainedBox` + `ScaffoldMessenger` |
| ChoiceRow / ChoiceGroup | Single-select radio rows; selected uses `secondaryContainer`; colors animate 250ms | Custom row, `AnimatedContainer` |
| SettingsNavRow | 40dp tone tile, title, supporting text, chevron | `ListTile`-like custom widget |
| SettingsDialog | Title, body, "Cancel" and a destructive confirm | `AlertDialog` |

Settings icon tiles use fixed tone colors (not Material You), chosen by whether `surface.computeLuminance() < 0.5`. See [Design System](Design-System) for the tone table and [Components](Components).

Every Firestore write that carries `updatedAt` must use `FieldValue.serverTimestamp()`: the rules check `updatedAt == request.time`.

## Theme screen

| Section | Content |
| :--- | :--- |
| Mode | ChoiceGroup: System ("Follow the device's dark theme setting"), Light, Dark |
| Colour | Switch "Material You" / "Use colours from your wallpaper instead of the LaluZ palette." Disabled with "Needs Android 12 or later." when unsupported |
| Preview | Six 32dp circles: primary, secondary, tertiary and their containers |

The home row summary reads `"<Mode> · Material You"` or `"<Mode> · LaluZ colours"`. The preference is held by the app, see [Sync, Updates and Preferences](Sync-Updates-and-Preferences).

> **In Flutter:** `dynamic_color` (`DynamicColorBuilder`) for Material You, `shared_preferences` to persist mode and the switch.

## Permissions screen (Android)

Two cards, each with an "Allowed" or "Off" chip and a full-width button. States are re-read on every resume.

| Card | Allowed when | Button |
| :--- | :--- | :--- |
| Install updates | `canRequestPackageInstalls()` (always true below API 26) | Opens `ACTION_MANAGE_UNKNOWN_APP_SOURCES` for the package |
| Camera | Camera permission granted | "Allow" (request), "Open Android settings" if permanently denied, else "Manage in Android settings" |

> **In Flutter:** `permission_handler` (`Permission.camera`, `Permission.requestInstallPackages`, `openAppSettings()`), and `AppLifecycleListener` to refresh on resume.

## Profile photo

- Only email/password accounts can change their photo. Google accounts get no camera button: their photo is copied from Google at sign-in.
- Pick an image, process it to the 360px thumbnail only, upload to Storage under `{database}/users/{uid}/...` (bucket `laluzgarage-photos-mumbai`), then `users/{uid}.update({photoURL, updatedAt: serverTimestamp})`.
- If the Firestore update fails, delete the uploaded file. On success, delete the old photo if it lives in the same folder.
- Error: "Couldn't change your photo. Check your connection and try again."

> **In Flutter:** `image_picker` with `ImageSource.gallery`. See [Photo Pipeline](Photo-Pipeline).

## Storage usage card

Shown on the Database screen for admins. It calls the callable function `storageUsage` in `asia-south1` with `{database: activeId}` and receives `{database, files, bytes, areas: {serviceRecords|parts|users: {files, bytes}}}`. The server checks that the caller is admin of that database through auth claims.

- Title line: `"{size} in {n} file(s)"`.
- Rows sorted by bytes: "Job card photos", "Part photos", "Profile photos", or the raw key.
- Footnote: "The free tier holds 5 GB across the live and testing databases."
- Size format: under 1024 is "N B"; otherwise KB, MB, GB, TB in 1024 steps, one decimal below 10.

> **In Flutter:** `FirebaseFunctions.instanceFor(region: 'asia-south1').httpsCallable('storageUsage')`. See [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).
