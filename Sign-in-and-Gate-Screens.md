# Sign-in and Gate Screens

Before the signed-in app appears, the user may see one of five full-screen "gate" screens: **Login**, **Pending approval**, **Maintenance**, **Update required** and the **Theme picker**. This page describes each one's layout, exact copy and behaviour so the Flutter port can match them.

Which gate shows, and in what order, is covered in [App Shell and Navigation](App-Shell-and-Navigation#2-gate-sequence) and [Auth, Roles and App Gates](Auth-Roles-and-App-Gates). Source: `ui/auth/` under `compose-app/app/src/main/java/dev/appu/laluzgarage/`. Components named here are in [Components](Components); colours in [Design System](Design-System).

---

## Shared gate layout

Pending approval, Maintenance, Update required and Theme picker share one layout:

| Part | Spec |
|---|---|
| Background | `surface` plus a radial **glow** (except the theme picker) |
| Container | Scrollable column, min height = viewport, safe-area padding, max width 560 |
| Padding | 24 sides, 72 top (theme picker 56), 24 bottom |
| Badge | `SpinningCookieBadge` 120dp (theme picker 104dp), rotating once per 20 s |
| Title | headlineMedium, 32 below the badge (theme picker 24), marked as heading |
| Body | bodyLarge `onSurfaceVariant`, 12 below (theme picker 8) |
| Buttons | Pushed to the bottom by a flexible spacer (min 24) |

**Glow:** a radial gradient centred at `(cx·width, cy·height)`, radius = distance to the farthest corner, stops `0 → colour`, `0.55 → transparent`.

**In Flutter:** `LayoutBuilder` + `SingleChildScrollView` + `ConstrainedBox(minHeight: viewport)` + `IntrinsicHeight`/`Column` with a `Spacer`. Paint the glow in a `CustomPainter` (to get the exact farthest-corner radius) or approximate with `RadialGradient`.

```dart
final r = [Offset.zero, Offset(w, 0), Offset(0, h), Offset(w, h)]
    .map((c) => (c - center).distance).reduce(math.max);
final paint = Paint()..shader = RadialGradient(
  colors: [color, color.withValues(alpha: 0)], stops: const [0, 0.55],
).createShader(Rect.fromCircle(center: center, radius: r));
```

---

## Login

Two views, animated with the forward/back transition ([Motion and Transitions](Motion-and-Transitions#5-forward-and-back)): **Start** and **Mail**. Each paints its own `surface` + glow (`primary` at 10% dark / 7% light, centre 0.20 w, 0.38 h), so the incoming view fully covers the outgoing one.

State: `authMethod (IDLE | EMAIL)`, email, password, isPasswordVisible, isAuthenticating, isGoogleAuthenticating, errorMessage, emailError, passwordError.

### Start view

| Area | Content |
|---|---|
| Header (64 tall) | "LaluZ Garage" bodyLarge **bold**; theme toggle 48dp filled `surfaceContainerHigh`: `Moon` "Switch to light theme" in dark, `Sun` "Switch to dark theme" in light. Sets the opposite explicit mode |
| Hero (max 560, 24 sides) | `LaluzLogo` 128x64 left-aligned with draw-on; **"Welcome to LaluZ Garage"** (headlineSmall, LH 36, 32 top); "Sign in to manage vehicle records and inventory." + new line + "Internal use only." (bodyMedium, LH 24, onSurfaceVariant) |
| Buttons (32 top, 12 gap) | `TonalRowButton("Continue with Google")` with a 24dp white circle holding the 14dp Google "G" (loading while Google sign-in runs; disabled while email sign-in runs). `TonalRowButton("Continue with mail")` with `Mail` icon → Mail view |
| Error | errorMessage in bodyMedium `error`, polite live region |
| Footer | "Created with ♥ by **Prince Santhosh**" (heart = `Heart` 14dp `error`, described "love"); "© 2026 LaluZ Garage · License" where License opens `https://github.com/nmhappu/laluzgarage/blob/master/LICENSE` |

Vertical spacing: spacer weight 3 above the hero, weight 4 below the buttons.

**Logo draw-on:** 200 ms delay, then 1400 ms. Plays once per visit to the login screen; not replayed when returning from the Mail view or rotating; skipped when system animations are off.

### Mail view

| Area | Content |
|---|---|
| Top row (64) | Back `IconButton` (`ArrowBack`, "Back") → Start view |
| Title | **"Sign in with mail"** (headlineMedium); "Use the email and password for your account." |
| Email | `LaluzFilledField("Email", placeholder "name@example.com", email keyboard)`; error = emailError |
| Password | `LaluzFilledField("Password")`, obscured, IME Done signs in; trailing eye toggle: `EyeOff` "Hide password" / `Eye` "Show password" |
| Error | errorMessage, bodyMedium `error` |
| Button | `TonalRowButton("Sign in")`, loading while authenticating |

The view adds keyboard (IME) padding. System back returns to Start.

### Behaviour

- Google: Credential Manager Google ID token → Firebase Auth. Email/password: Firebase Auth directly.
- Editing a field clears its own error and errorMessage.
- A session rejected by the server check returns to Start and shows the reason as errorMessage.
- Sign-out clears the credentials state, email and password.

**In Flutter:** `firebase_auth` plus `google_sign_in` (or `signInWithProvider`). Use the forward/back switcher for the two views and `PopScope` so back in Mail returns to Start.

---

## Pending approval

Shown when the user is signed in but has no role yet.

| Part | Content |
|---|---|
| Glow | `WarningGlow` (`#FFD60A`) at 10% dark / 14% light, centre (0.22, 0.16) |
| Badge | `Clock`, warningContainer / onWarningContainer |
| Title | "Waiting for approval" |
| Body | "An admin needs to approve your account before you can use LaluZ Garage." |
| Card (radius 20, `surfaceContainerLow`, 16 padding) | Row: 40dp avatar (initials + photo), name (titleMedium) and email, `StatusChip("Pending", PENDING)`. Divider. Row: `DetailField("Signed in with", "Google" or "Email")`, `DetailField("Requested", "EEE, d MMM" of profile.createdAt or account creation, else "Today")` |
| Buttons | Optional `TonalRowButton("Use default database")` if the device is on a non-default Firestore database (switches and restarts); `TonalRowButton("Sign out")` |

Name fallback: profile.name, displayName, email local part, "Team member". Approval itself: [Team Management](Team-Management). Databases: [Maintenance and Databases](Maintenance-and-Databases).

---

## Maintenance

Shown when maintenance mode is on and the user is not a signed-in admin.

| Part | Content |
|---|---|
| Glow | Same as pending approval |
| Badge | `Wrench`, warningContainer |
| Title | "Down for maintenance" |
| Body | "LaluZ Garage is paused while an admin works on it. It opens again by itself when they're done." |
| Admin message (optional card) | "From your admin" (labelLarge, onSurfaceVariant) over the message (bodyLarge) |
| Buttons | Signed out: `TonalRowButton("Admin sign in")` (shows the login over maintenance; back returns here). Signed in: `TonalRowButton("Sign out")` |

The screen leaves by itself when maintenance turns off. See [Maintenance and Databases](Maintenance-and-Databases).

---

## Update required

Shown when the installed version is below the required minimum. It blocks everything, including login.

| Part | Content |
|---|---|
| Glow | `ErrorGlow` (`#FF6B5A`) at 10% dark / 12% light |
| Badge | `ArrowDownToLine`, errorContainer / onErrorContainer |
| Title | "Update required" |
| Body | "This version of LaluZ Garage is no longer supported. Install version <minimum> or newer to keep using the app." |
| Version card | Rows: "This version" (value in `error`), "Required" (onSurface), "Available" (`primary`, only if a release was found). Values in `monoValue` |
| Notices (card, polite live region) | Error (`AlertTriangle`, error). Install permission: `ShieldAlert`, warning, "Permission needed to install" / "Turn on "Install unknown apps" for LaluZ Garage in Android settings, then come back." Installing: `ArrowDownToLine`, primary, "Installing…" / "The app will close to finish. Open it again afterwards." |
| Progress | "Downloading update" + "NN%"; 8dp stadium track `surfaceContainerHighest` with `primary` fill (250 ms) |
| Secondary | `TonalRowButton("View releases on GitHub")` |

Primary `PillButton` (full width) label by state:

| State | Label |
|---|---|
| Install permission missing | "Open Android settings" |
| Release found, downloading | "Cancel download" |
| Installing | "Installing…" (disabled) |
| Downloaded | "Install" |
| Release found, not downloaded | "Download and install" (icon Download) |
| No release found | "Try again" (icon Refresh; loading while checking) |

On show it calls `prepareRequiredUpdate(minimum)`; it notifies the view model on resume/pause (to recheck the install permission). See [App Updates](App-Updates).

**In Flutter:** APK self-update needs `REQUEST_INSTALL_PACKAGES` plus a package such as `ota_update` or `open_filex`; or simply link to a store listing.

---

## Theme picker

Shown once per account per device after approval (the uid is added to `themeChosenBy`).

| Choice | Mode | Label | Hint | Icon |
|---|---|---|---|---|
| SYSTEM | SYSTEM | Match my phone | Switches between light and dark automatically | Smartphone |
| LIGHT | LIGHT | Light | Bright background | Sun |
| DARK | DARK | Dark | Dim background, easier on the eyes at night | Moon |
| MATERIAL_YOU | SYSTEM + dynamic | Material You | Colours picked from your wallpaper | Palette |

Material You is listed only on Android 12+.

| Part | Content |
|---|---|
| Background | `surface`, animated 150 ms, no glow |
| Badge | 104dp, the selected choice's icon, secondaryContainer (animated 150 ms) |
| Title / body | "How should the app look?" / "Pick one. You can change it any time in Settings." |
| Options (radio group, gap 8) | Min 64 tall, radius 20, `surfaceContainerLow`; border 2dp `primary` selected / 1dp `outlineVariant` (150 ms). 36dp disc (`primary` or `surfaceContainerHigh`) with 20dp icon; label (labelStrong) + hint (bodySmall); selected shows a 20dp primary circle with `CheckBold` |
| Button | `PillButton("Continue", icon ArrowForward, primary)`, full width, **56 tall** → `finishThemeChoice()` |

Selection rules: selected = MATERIAL_YOU if dynamic colour is on and supported, otherwise the choice whose mode matches. Choosing sets `dynamicColor = (choice == MATERIAL_YOU)` and `themeMode = choice.mode`, and applies live.

**In Flutter:** `RadioGroup`-like column of `AnimatedContainer` tiles with `Semantics(inMutuallyExclusiveGroup: true, checked: ...)`. Theme storage: [Sync, Updates and Preferences](Sync-Updates-and-Preferences); later changes: [Settings](Settings).
