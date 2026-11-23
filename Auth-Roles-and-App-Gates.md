# Auth, Roles and App Gates

Users sign in with email and password or with Google through Firebase Auth. On first sign-in the app creates a `users/{uid}` profile with no role, so a new user waits on a pending approval screen until an admin gives them one. Before any screen is shown, the app runs a fixed list of gates (forced update, maintenance, sign-in, approval, theme choice).

Related pages: [Data Model](Data-Model#usersuid) · [Firestore Repositories](Firestore-Repositories) · [Sign-in and Gate Screens](Sign-in-and-Gate-Screens) · [Team Management](Team-Management) · [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules)

---

## Sign-in methods

| Method | Android | Flutter equivalent |
| --- | --- | --- |
| Email and password | `signInWithEmailAndPassword(email.trim(), pass)` | `firebase_auth`, same call |
| Google | Credential Manager `GetSignInWithGoogleOption` with the default web client id → Google ID token → `GoogleAuthProvider.getCredential(idToken)` → `signInWithCredential` | `google_sign_in` v7: `GoogleSignIn.instance.initialize(serverClientId: ...)`, `authenticate()`, then `GoogleAuthProvider.credential(idToken: ...)` |

After either sign-in succeeds, the session is marked verified now and any old "signed out" message is cleared.

**Sign-out:** best-effort `users/{uid}.update {status: "offline", updatedAt}`, clear session state, `auth.signOut()`, and clear Google credential state (`GoogleSignIn.instance.signOut()` in Dart).

### Login error messages

| Case | Message |
| --- | --- |
| Blank email / password | "Enter your email address." / "Enter your password." (no request sent) |
| Wrong credentials | "That email and password don't match. Check them and try again." |
| Other email error | the error's message, or "Couldn't sign in. Check your connection and try again." |
| Google cancelled | no message |
| No Google account | "No Google account on this device. Add one in Settings, then try again." |
| Other Google error | "Couldn't sign in with Google. Try again." |
| Session rejected by server | "This account was disabled or removed. Ask an admin." (shown once on the login screen) |

---

## Profile creation and sync

On every auth state change to a signed-in user, the app:

1. Starts a listener on `users/{uid}`.
2. Starts a listener on `userPins/{uid}`.
3. Runs `syncUserProfile(user)`.

`syncUserProfile` runs under a mutex, up to 3 attempts with `750 ms × attempt` between them:

```mermaid
flowchart TD
  A[get users/uid] --> B{exists?}
  B -- no, email present --> C["set {id, name, email (lowercase),<br/>status: online, tags: [], createdAt, updatedAt}"]
  B -- yes --> D{status == online?}
  D -- no --> E["update {status: online, updatedAt}"]
  D -- yes --> F
  C --> F[Publish photo:<br/>Google provider photo, else user.photoURL]
  E --> F
  F --> G{differs from stored photoURL?}
  G -- yes --> H["update {photoURL, updatedAt}<br/>(errors ignored)"]
  G -- no --> I[Re-read doc and return profile]
  H --> I
```

- Default name: the display name, else the email's local part, else "Team Member".
- Rules allow a self-create only with keys `id, name, email, status, tags, photoURL, createdAt, updatedAt`, empty `tags`, and `email` equal to the token email in lowercase. A user can never give themselves a role.
- A user may later change only their own `name`, `status`, `photoURL` (and `updatedAt`).

### Profile listener

| Event | Action |
| --- | --- |
| Doc exists | Parse it, merge the own PIN, publish. If the effective role changed, wait 10 s then force-refresh the ID token (so Storage sees the new role claim). If admin, run the PIN migration once per session. |
| Doc missing | Run `syncUserProfile` to create it. |
| Error | Log it and stop the loading state. |

---

## Role resolution

Roles live in the `users` document. The resolution order is the same in the apps (`effectiveRole`) and in `firestore.rules`:

```mermaid
flowchart LR
  R{"role field<br/>(or userRole / roleName)"} -- recognised --> Done[Use it]
  R -- missing/unknown --> T{tags contain?}
  T -- admin / owner / manager --> A[admin]
  T -- technician / tech / mechanic --> Te[technician]
  T -- assistant / helper / trainee --> As[assistant]
  T -- none --> U[Unassigned:<br/>pending approval]
```

Values are trimmed and lowercased before matching. Tag groups are checked in the order admin, technician, assistant. The rules also accept an ID-token claim `admin == true`.

| Role | Can do (summary) |
| --- | --- |
| `admin` | everything, including deletes, team, settings, purchase prices, activity log |
| `technician` | create and edit customers, vehicles, parts, job cards, walk-ins |
| `assistant` | create customers, vehicles and job cards; add photos to cards |

`isTechnician` is true for admins too. Full permissions per collection are on [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

Firestore rules read the role from the `users` doc. **Storage rules read it from an ID-token claim** (`roles: {database: role}`) that a Cloud Function sets, which is why the app refreshes the token after a role change and before photo uploads.

---

## Intake PINs (`userPins`)

The intake flow asks a technician for a PIN. PINs are kept out of `users` so other team members cannot read them.

| Item | Detail |
| --- | --- |
| Path | `userPins/{uid}` → `{pin: String, updatedAt}` |
| Who reads | the user (get) and admins (get and list) |
| Who writes | admins only; rules accept `^[0-9]{4,6}$`, the apps use 4 digits (`^[0-9]{4}$`) |
| Own PIN | a listener on `userPins/{uid}`; blank ⇒ null. If the listener errors, it falls back to the legacy `users.pin`. |
| Legacy migration | On an admin's first sign-in of a session, every `users` doc with a `pin` is moved: a batch sets `userPins/{id}` (if 4 digits) and deletes `users.pin`. Per-member errors are ignored. |

Rules forbid admins from setting or changing `users.pin` (they may only clear it). See [Intake](Intake) for where the PIN is used.

---

## Session check

A disabled or deleted account could otherwise stay signed in on a device forever, so the app re-checks the session.

| Item | Value |
| --- | --- |
| When | app start and every return to the foreground |
| Interval | at most every 30 minutes (always due if never verified) |
| Check | `user.reload()` then `getIdToken(true)` |

| Result | Meaning | Action |
| --- | --- | --- |
| No error | VALID | remember the time |
| Invalid user exception | REJECTED | set reason "This account was disabled or removed. Ask an admin." and sign out |
| Anything else | UNKNOWN (probably offline) | do nothing |

> **In Flutter:** use `AppLifecycleListener(onResume: ...)`. Treat `FirebaseAuthException` codes `user-disabled`, `user-not-found`, `user-token-expired` as REJECTED; `network-request-failed` and others as UNKNOWN.

---

## App gates

The top-level app (`ui/LaluzApp.kt`) picks one screen. Gates are checked in this order:

```mermaid
flowchart TD
  Start([App start]) --> U{"installed version older than<br/>config/android.minVersion?"}
  U -- yes --> UR[UPDATE_REQUIRED]
  U -- no --> M{config/maintenance.active?}
  M -- yes --> MS{auth state}
  MS -- LOADING --> Auth
  MS -- signed out, no 'Admin sign in' tapped --> MT[MAINTENANCE]
  MS -- signed in, not admin --> MT
  MS -- admin, or signed out after 'Admin sign in' --> Auth
  M -- no --> Auth{auth screen state}
  Auth -- loading --> L[LOADING: logo only]
  Auth -- no user --> Login[UNAUTHENTICATED: login]
  Auth -- no role --> P[PENDING_APPROVAL]
  Auth -- first sign-in on this device --> T[CHOOSE_THEME]
  Auth -- otherwise --> App[AUTHENTICATED: signed-in app]
```

| Gate | Shown when | Actions |
| --- | --- | --- |
| Update required | installed version is older than `minVersion`, whether signed in or not | update ([App Updates](App-Updates)) |
| Maintenance | `active` and the user is not an admin | shows `message`; "Admin sign in" when signed out, "Sign out" when signed in |
| Loading | auth state still loading | logo only |
| Login | no user | email or Google sign-in |
| Pending approval | profile has no effective role | "Check again" (re-runs profile sync), sign out, "Use default database" if the active database is not the build default |
| Choose theme | uid not in pref `theme_chosen_by` | pick theme; Continue marks it chosen |
| Signed-in app | otherwise | [App Shell and Navigation](App-Shell-and-Navigation) |

Screen designs are on [Sign-in and Gate Screens](Sign-in-and-Gate-Screens). Maintenance and version checks are on [Sync, Updates and Preferences](Sync-Updates-and-Preferences).

> **In Flutter:** compute the gate as a single Riverpod provider that combines the auth state, profile, maintenance doc, required version and preferences, and have the root widget `switch` on it. With `go_router`, the same provider can drive a `redirect`.
