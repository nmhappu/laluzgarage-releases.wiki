# App Updates

The Android app updates itself from GitHub releases of a public APK-only repo, on a stable or development channel. It compares versions with its own semver-like rules, downloads the APK with progress, and installs it through `PackageInstaller`. Admins can also set a required minimum version per database that locks out older builds.

Source: `data/update/*`, `ui/settings/AppUpdatesScreen.kt`. Related: [Settings](Settings), [Sync, Updates and Preferences](Sync-Updates-and-Preferences), [Sign-in and Gate Screens](Sign-in-and-Gate-Screens).

## Source and channels

| Item | Value |
| :--- | :--- |
| API | `GET https://api.github.com/repos/nmhappu/laluzgarage-releases/releases?per_page=100` |
| Headers | `Accept: application/vnd.github.v3+json`, `User-Agent: LaluzGarage-Updater`; no token; 15s timeouts |
| Rate limit | HTTP 403 or 429 |
| Channel pref | `laluz_ota_channel` = "stable" (default) or "dev" |
| Auto-check pref | `laluz_ota_auto_check` (default true) |
| Dismissed launch card | `laluz_ota_dismissed_stable` / `laluz_ota_dismissed_dev` = tag name |

Tags like `2.1.0` are stable; `2.1.0-dev` or `2.1.0-dev.N` are dev. Pushing a version tag builds and publishes the APK (`release.yml`).

## Version comparison

Pure logic; port with unit tests.

```kotlin
isPreRelease(v) = regex "-(?:dev|alpha|beta|canary|rc)" (ignore case) found
normalize(raw)  = trim, drop leading v/V, drop leading "release-"
compare(a, b):
  split normalized at first '-' or '+'
  main = 3 ints (missing or non-numeric → 0); compare main
  both without pre → 0; no pre beats pre (2.1.0 > 2.1.0-dev)
  else compare pre parts split on '.', numbers numerically, else as strings;
  shorter list is smaller          // dev < dev.2 < dev.10
```

**Picking a release for a channel:** skip drafts; a release is dev if GitHub's prerelease flag is set or the tag is pre-release; keep those matching the channel; sort by version descending; take the first with an `.apk` asset (by name or content type `application/vnd.android.package-archive`).

**Evaluating:**

- `hasUpdate = compare(latest, installed) > 0`
- `revert = compare < 0 && channel == STABLE && installed is pre-release && latest is not` (moving a dev build back to stable).

Installed version = package `versionName` ("0.0.0" if unknown). Release notes are cleaned: drop headings, rules, blank lines, "Built automatically via GitHub Actions" and "Release Channel:" lines, strip bullets and `**`, keep the first 12.

> **In Flutter:** `package_info_plus` for the installed version; `http` or `dio` for the API.

## Launch check

At app start (outside Settings), if auto-check is on and not yet done this process: one request, evaluate both channels. Each channel with an update whose tag is not dismissed becomes a dashboard card ([Dashboard](Dashboard)). Failures are silent. The card's "x" saves the dismissed tag; tapping it switches to that channel and opens Settings at App Updates. At start the app also abandons leftover installer sessions and deletes old downloads.

## State machine

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Checking: screen opens / Check
  Checking --> Available: newer release (or revert)
  Checking --> UpToDate: nothing newer
  Checking --> Idle: error CHECK
  UpToDate --> Checking: Check
  Available --> PermissionNeeded: install permission missing
  PermissionNeeded --> Available: resume with permission granted
  Available --> Downloading: Download and install
  Downloading --> Available: cancel, or error DOWNLOAD
  Downloading --> AvailableDownloaded: done
  AvailableDownloaded --> Installing: Install (version code ok)
  AvailableDownloaded --> AvailableDownloaded: error DOWNGRADE
  Installing --> AvailableDownloaded: needs user confirm / aborted
  Installing --> Available: error INSTALL (file dropped)
  Installing --> [*]: success, Android restarts app
```

`AvailableDownloaded` is `Available(downloaded = true)`; `PermissionNeeded` is the `installPermissionNeeded` flag, not a separate state. Errors carry a kind (CHECK, DOWNLOAD, DOWNGRADE, INSTALL), title and message.

| Step | Behavior |
| :--- | :--- |
| Check | Held at least 700ms. Rate limit: "GitHub is limiting update checks from this network. Try again in an hour." |
| Change channel | Ignored while downloading or installing; saves the pref, resets to Idle, does not auto-check |
| Download | To `cache/updates/{apkName}` via a `.part` file; progress about every 120ms; byte count verified; earlier downloads deleted. Installs right away only if the updates screen is in front |
| Install | Read the APK's versionCode: unreadable → "The downloaded file is damaged."; lower than installed → DOWNGRADE "Can't install over this build" with "View on GitHub" |
| Install results | Storage, conflict, invalid and other failures map to friendly messages under "Couldn't install the update" |
| Retry | DOWNLOAD/INSTALL download again; CHECK checks; DOWNGRADE does nothing |

> **In Flutter:** stream the download with `dio` (`onReceiveProgress`) or `http.Client().send()`. Installing silently needs a small platform channel to `PackageInstaller` (with `setRequireUserAction(NOT_REQUIRED)` on Android 12+) and native `getPackageArchiveInfo` for the version code. `ota_update` or `open_filex` are simpler but always ask the user. Model the states as a Dart `sealed class`.

## Screen

1. "Check for updates" button (icon spins while checking).
2. Error notice with "Retry", "Retry download" or "View on GitHub".
3. Permission notice "Permission needed to install" with "Open Android settings".
4. Status card: title and body per state ("Not checked yet", "Checking for updates…", "You are up to date", "Update available", "Development build available", "Back to stable", "Installing version {v}…"), current and latest version, release details, notes, progress bar and the main action ("Download and install · {size}", "Install", "Install stable · {size}").
5. Release channel choice: "Stable releases" or "Development".
6. Switch "Check for updates on launch".
7. Admins: Required version.

Development-channel accents use warning colors; otherwise primary.

## Required minimum version (admins)

Stored at `config/android` as `{minVersion: string | null, updatedAt}`. Anyone can read it (listened to from launch, before sign-in, cached offline). Each database has its own.

- Valid format after normalize: `^\d{1,3}\.\d{1,2}\.\d{1,2}(?:-dev(?:\.\d{1,3})?)?$`.
- `blocks(installed, min) = min valid && installed != "0.0.0" && compare(installed, min) < 0`. When it blocks, the app shows the update-required gate ([Sign-in and Gate Screens](Sign-in-and-Gate-Screens)).
- The editor sheet rejects unparsable values ("Use a version like 2.1.5 or 2.1.6-dev.") and values newer than this phone ("...so it would be locked out too."). Blank clears it.
- Save: `config/android.set({minVersion, updatedAt: serverTimestamp})`.
