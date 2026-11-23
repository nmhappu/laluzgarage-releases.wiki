# Components

The Android app builds every screen from a small set of shared components in `ui/components/` (under `compose-app/app/src/main/java/dev/appu/laluzgarage/`). Several are M3 Expressive widgets that Flutter has no stock equivalent for, so this page gives each one's purpose, API, look, states and a suggested Flutter build.

Colours are [Design System](Design-System) roles; sizes are dp. Motion names such as *fastSpatial* and *defaultEffects* are explained in [Motion and Transitions](Motion-and-Transitions). Where components sit in the shell: [App Shell and Navigation](App-Shell-and-Navigation).

---

## Top bars

| Component | Purpose | API | Look | In Flutter |
|---|---|---|---|---|
| `LaluzTopBar` | Base bar for every screen | `scrolled, startPadding=16, container=surface, height=64, content` | Background also behind the status bar; row padding start `startPadding`, end 8, gap 8. Colour never changes on scroll (`scrolled` is ignored) | `Container` + `SafeArea(bottom:false)` + `Row` |
| `LaluzSyncTopBar` | Top bar with sync chrome | `sync, scrolled, height, startPadding, content` | `SyncPill` centred over the bar; a strip under the bar animates 0 ↔ 16dp while syncing, holding the progress bar | `Stack` + `AnimatedSize` |
| `DetailTopBar` | Detail screens with back | `title, backDescription?, onBack, container, actions` | 48dp `ArrowBackShort` button, titleLarge title, actions. Start padding 4 with back, else 24 | `AppBar`-like custom `Row` |
| `ScreenHeader` | Large in-list header | `title, summary` | displaySmall title over bodyMedium summary; padding 24 sides, 16 bottom | `Column` |
| `TopBarTitle` | Small title that appears once the header scrolls away | `title, summary, visible, alpha` | Fades in and slides up from +50% when `firstVisibleItemIndex > 0` | `AnimatedSwitcher` / `AnimatedSlide` |
| `TopBarTitleSearch` | Title + search button that expands into a field | | Search button fades/scales in once the header is gone; tap expands to a 48dp `LaluzSearchField` + close. Back, close or scrolling to the top collapses it; query kept | `AnimatedSwitcher` + `SizeTransition(axis: horizontal)` |
| `PinnedBand` | Sticky filter band | | Opaque `surface`, inner column max 640, bottom 8 | `SliverPersistentHeader(pinned: true)` |
| `BarIconButton` | Icon action in bars | `icon, description, onClick` | 48dp, tint onSurfaceVariant | `IconButton` with `tooltip` |
| `TabletTopBar` | Tablet list header | `title, summary, sync, account, query?, placeholder, actions` | 96dp; title + summary, search (max 400), actions, avatar | custom `Row` |

### Sync pill and progress

`SyncUiState(phase, progress)`; phases `IDLE, SYNCING, LOADING, DONE, OFFLINE`.

| Phase | Label | Pill colours | Icon |
|---|---|---|---|
| SYNCING | "Syncing data" | surfaceContainerHigh / onSurfaceVariant | Morphing `LoadingIndicator` 24dp |
| LOADING | "Loading data" | same | same |
| DONE | "All set" | secondaryContainer / onSecondaryContainer | `CheckBold` 18dp (pops in from 0.2) |
| OFFLINE | "Offline · saved data" | surfaceContainerHigh / onSurfaceVariant | `Warning` 16dp |

- Pill: 36 tall, stadium, padding 8 start / 16 end. Appears with fade + scale from 0.8; leaves with fade + scale to 0.9. Label changes roll upward; width animates. Polite live region.
- Callers fade their title out while the pill shows (`syncTitleAlpha`).
- `SyncProgressBar`: wavy determinate linear indicator, `primary` (`outline` offline) on `secondaryContainer` track. While active a "creep" value inches toward 0.92 every 60 ms so the bar never stalls; the wave flattens as progress reaches 100%.
- Timing (sync manager): SYNCING at least 700 ms, LOADING at least 550 ms, DONE/OFFLINE held 1200 ms then IDLE. See [Sync, Updates and Preferences](Sync-Updates-and-Preferences).

**In Flutter:** `AnimatedSwitcher` (custom slide + fade), `AnimatedSize`, `AnimatedContainer`. The morphing loader and wavy bar need a `CustomPainter`; `CircularProgressIndicator` / `LinearProgressIndicator` are acceptable stand-ins at first.

### Avatar

**`OperatorAvatarButton(AccountActions)`**: opens Settings. 48dp tap target; 40dp circle with a 2dp ring (`error` for admins, `tertiary` otherwise), then a `tertiaryContainer` disc with initials (`labelTiny`) and the profile photo cross-faded on top. Description "<name>: open settings".

```dart
String initialsOf(String name) {
  final parts = name.trim().split(RegExp(r'\s+')).where((p) => p.isNotEmpty).toList();
  if (parts.isEmpty) return '?';
  if (parts.length == 1) return parts.first.characters.take(2).toString().toUpperCase();
  return (parts.first.characters.first + parts.last.characters.first).toUpperCase();
}
```

**`ProfilePhoto(url)`**: Google photo URLs (`googleusercontent.com`) are rewritten to 512px (`=s512-c`). Draws nothing until loaded, so initials show through on failure. Flutter: `CachedNetworkImage(errorWidget: (_, __, ___) => const SizedBox.shrink())`.

---

## Navigation

### Floating toolbar + FAB (phones) — `FloatingNavToolbar`

| Part | Spec |
|---|---|
| Placement | Bottom centre, max width 640, 16 side padding, toolbar bottom 24dp above the nav-bar inset |
| Toolbar | 64 tall stadium, `surfaceContainer`, 6dp shadow, 12 horizontal padding, 4 items spaced evenly |
| Item | 48 tall stadium; width 48 → 56 when active (fastSpatial); `secondaryContainer` indicator fades in (fastEffects); icon 24 `onSecondaryContainer` active / `onSurfaceVariant`. No visible label: tooltip + semantics (tab, selected) |
| FAB | 56x56, radius 16, `primary`/`onPrimary`, elevation 6, `Plus` icon, 8dp after the toolbar; description = the tab's FAB label |
| Collapsed | Toolbar shrinks toward the FAB; only the FAB stays. 350 ms emphasized, no bounce |

Flutter: `Row[ClipRect(AnimatedContainer toolbar, width → 0), SizedBox(width: 8), FAB]` in a centred 640 box; `Tooltip` per item.

### Navigation rail (tablets) — `LaluzNavRail`

| Part | Spec |
|---|---|
| Rail | Width 96 ↔ 220 (250 ms emphasized), `surfaceContainerLow`, 24 vertical padding, 4dp gaps |
| Order | Menu button (`Menu` / `MenuOpen`, "Expand/Collapse navigation rail") → `RailFab` → 8dp → destinations |
| `RailFab` | 56 tall, radius 16, `primary`, shadow 6, `Plus` + label (labelLarge) when expanded. Container-transform source for intake |
| Collapsed item | 80 wide column: 56x32 indicator pill with 24dp icon, then labelMedium label |
| Expanded item | 56 tall full-width stadium pill: icon 24, 12 gap, labelLarge |

Flutter: custom `AnimatedContainer` column; `NavigationRail(extended:)` only approximates it.

### Tablet containers

- **`RaisedCard`**: 28dp `surfaceContainerLow` card; inside, the scheme shifts one tone up (`surface := surfaceContainerLow`, `surfaceContainerLow := surfaceContainerHigh`, `surfaceContainer := surfaceContainerHigh`, `surfaceContainerHigh := surfaceContainerHighest`). Used for the side sheet. Flutter: `Theme(data: theme.copyWith(colorScheme: cs.copyWith(...)))`.
- **`TabletContentCard`**: 28dp `surfaceContainerLow`, margins 24 start/end/bottom, shrinks by the side-sheet inset. Items inside use `surfaceContainer`.

---

## Buttons (`Buttons.kt`)

All use M3 Expressive press-shape morph (corners shrink, e.g. stadium → about 8dp, while pressed). In Flutter, lerp the `BorderRadius` in an `AnimatedContainer` on press, or accept stock stadium buttons. Disabled = container onSurface 12%, content onSurface 38%.

| Component | API | Look | States |
|---|---|---|---|
| `TonalRowButton` | `text, onClick, enabled, loading, leading?` | Full width, 48 tall, stadium, `surfaceContainerHigh`/`onSurface`; [leading] 12 gap [left-aligned labelLarge] | Loading: `WavySpinner` 20dp at the end, keeps full colours. Used for login options, Sign out |
| `PillButton` | `text, onClick, containerColor, contentColor, icon?, enabled, loading` | 48 tall stadium, centred; [icon 20, 8 gap] labelStrong | Loading: spinner only, keeps colours |
| `OutlinedPillButton` | `text, onClick, contentColor=primary, enabled, borderColor=outline` | 48 tall stadium, 1dp border, padding 24 | Disabled border onSurface 12% |
| `LaluzTextButton` | `text, onClick, style, icon?, contentDescription?` | 48 tall, `primary`, [icon 18, 8 gap] text | |
| `DialogTextButton` | `text, color, onClick` | 48 tall, labelStrong in `color` | |

Flutter: `FilledButton.tonal` / `FilledButton` / `OutlinedButton` / `TextButton` with `StadiumBorder` and `minimumSize: Size(0, 48)`; `TonalRowButton` is a custom `Material` + `InkWell` row.

### Connected segments — `ConnectedSegments<T>`

Segmented selector (M3 Expressive connected button group).

- API: `options, selected, onSelect, label(T), colors(T) → SegmentColors, height=40, fill=false, minSegmentWidth=48, horizontalPadding=12, textStyle=labelStrong`.
- 2dp gap between segments. Outer ends fully rounded, inner corners 8; the selected segment morphs to a full stadium.
- Haptic tick when changing selection; semantics radio group.

Flutter: a custom `Row` of `AnimatedContainer`s lerping the corners, `HapticFeedback.selectionClick()`. Stock `SegmentedButton` does not match.

---

## Text fields

| Component | Where | Look |
|---|---|---|
| `LaluzFilledField` | Login | Label (labelLarge) above a 56 tall, radius 16 `surfaceContainerHigh` box; 2dp ring `error` / `primary` when focused / none; supporting text (bodySmall) below |
| `LaluzOutlinedField` | Job card | Radius 12, 56 tall (nullable for multi-line). Border: error 2dp; focused or emphasized 2dp primary; filled with `fillColor` → 1dp primary 35%; rest 1dp outline. Prefix/suffix slots |
| `LaluzSearchField` | Lists, top bars | Stadium `surfaceContainerHigh`, 56 tall (48 in bars), leading `Search`, clear button "Clear search" when non-empty. IME Search just unfocuses (results filter live) |
| `IntakeField` | [Intake](Intake) | Like the filled field, plus leading/trailing slots, `onFocusLost`, `supporting` and `below` slots, capitalization option |
| `DateButton` | Forms | Label + 56 tall radius-16 button: `EEE, d MMM yyyy` or "Select date", `Calendar` icon at end |
| `StepHeading` | Intake steps | headlineMedium title, bodyLarge body |

Focus helpers: `clearFocusOnTapOutside` (root) and `clearFocusOnTouch` (cards unfocus on finger up, tap still delivered).

Flutter: `TextField` with `InputDecoration(filled: true, fillColor: ..., border: OutlineInputBorder(borderSide: BorderSide.none, borderRadius: 16), focusedBorder: ...2dp primary)` and `contentPadding` tuned to 56dp; or `InputDecoration.collapsed` inside a custom `DecoratedBox` driven by a `FocusNode`.

---

## Chips and badges

### `StatusChip(text, ChipTone)`

24 tall, radius 8, padding 8, labelMedium.

| Tone | Container / content | Used for |
|---|---|---|
| PENDING | warningContainer / onWarningContainer | `pending` jobs |
| IN_PROGRESS | tertiaryContainer / onTertiaryContainer | `in-progress` jobs |
| COMPLETED | primaryContainer / onPrimaryContainer | `completed` jobs |
| OVERDUE | errorContainer / onErrorContainer | "late" / overdue labels on job cards |
| DELIVERED | primary / onPrimary | `delivered` jobs |
| NEUTRAL | surfaceContainerHighest / onSurface | `cancelled` jobs, due dates not yet late, "Assigned to …" in Job Lists |

The status → tone mapping lives in `ui/common/JobPresentation.kt`.

### Others

| Component | Purpose | Look | States |
|---|---|---|---|
| `LaluzFilterChip(label, selected, onClick, count?, tone)` | List filters | 40 tall stadium, 1dp border, labelLarge, optional count (labelTiny 80%) | Unselected transparent + outline. Selected: SECONDARY secondaryContainer, ERROR errorContainer, WARNING warning at 14–16% with warning text/border; leading `CheckBold` 18 |
| `PinBadge(pin, onClick?)` | Vehicle security PIN | 28 tall, radius 8, `secondaryContainer`, `LaluzType.pin`; 6 digits shown "123 456" | Click label "Change security PIN"; spoken digit by digit |
| `DateRangeChip(from, to?, onClear, prefix?)` | Active date filter | 32 tall stadium `secondaryContainer`, "9 Oct – 11 Oct" + `Close` 16 | Tap clears |
| `BatteryBadge(percent?)` | Battery level | 24 tall, radius 8, glyph + "60%" or "~" | Colour: none → onSurfaceVariant, ≤20 error, ≤50 warning, else primary |
| `BatteryField(percent?, onChange)` | Battery slider in intake/job card | Header + value chip; custom slider with 106 stops (0 = "~" unknown, 5..105 = 0..100%), hatched "~" zone, 4x44 handle, haptic tick per step | |

Flutter: `Container` + `Text` for chips; `FilterChip` can be themed close. `BatteryField` needs a `Slider` with custom `SliderTrackShape` and `SliderComponentShape`, or a `GestureDetector` + `CustomPainter`.

---

## Data display

| Component | Purpose | Look |
|---|---|---|
| `DetailField(label, value?, ...)` | Label over value | bodySmall onSurfaceVariant label, titleMedium value, ellipsis |
| `DetailGrid(rows, rowGap=16, columnGap=16)` | Two-column fields | Two equal columns |
| `SectionCard(title?, contentPadding=20, gap=16, titleTrailing?)` | Grouped content | Radius 20 `surfaceContainerLow`; titleSmall onSurfaceVariant heading |
| `ContactRow(label, name, phone, onCall, onWhatsApp)` | Customer contact | Text column + 48dp round Call (`surfaceContainerHighest`) and WhatsApp (`whatsapp` green) buttons; disabled without phone. See [WhatsApp Messages](WhatsApp-Messages) |
| `IconTile(icon, container, content, iconSize=20)` | Icon in a list row | 40x40, radius 12 |
| `SpinningCookieBadge(icon, container, content, size=120)` | Gate-screen badge | Scalloped "cookie" shape rotating once every 20 s; upright icon at 40% size |
| `WavyDivider(color=outlineVariant)` | Decorative divider | 12 tall wave of 20 half-waves, 1.5dp stroke |
| `BottomActionBar` | Sticky bottom actions | `surfaceContainer`, nav-bar inset, inner max 640 |
| `DeleteEditBar(deleteLabel, editLabel, onDelete, onEdit)` | Detail actions | Error-coloured `OutlinedPillButton` + primary `PillButton`, equal widths |

The cookie shape is a 48-unit polygon: copy its path from `ui/components/` (search `CookieShape`). Flutter: `path_drawing`'s `parseSvgPathData` in a `CustomClipper<Path>` scaled by `w/48, h/48`, inside a `RotationTransition`.

### Formatting helpers

| Helper | Output | Flutter (`intl`) |
|---|---|---|
| `formatInr(x)` | ₹12,780.00 | `NumberFormat.currency(locale: 'en_IN', symbol: '₹')` |
| `formatInrWhole(x)` | ₹1,23,456 (lakh grouping) | `NumberFormat.currency(locale: 'en_IN', symbol: '₹', decimalDigits: 0)` |
| `formatGrouped(n)` | 1,23,456 | `NumberFormat.decimalPattern('en_IN')` |
| `shortLabel` / `weekdayLabel` | "9 Oct" / "Thu, 9 Oct" | `DateFormat('d MMM')` / `DateFormat('EEE, d MMM')` |

---

## Dialogs, sheets, snackbars

| Component | Look and behaviour | In Flutter |
|---|---|---|
| `LaluzConfirmDialog(title, body, confirmText, dismissText, onConfirm, onDismiss, confirmColor=error, lead?)` | Full-width (24 side margin, max 560), 50% black scrim, radius 28 `surfaceContainerHigh`; titleLarge title, bodyMedium body; actions end-aligned: dismiss in `tertiary`, confirm in `confirmColor` | `showDialog(barrierColor: Colors.black54)` + `Dialog(insetPadding: EdgeInsets.symmetric(horizontal: 24), shape: radius 28)` |
| Modal bottom sheets (`rememberFullSheetState`) | Open straight to full height, no half-expanded stop | `showModalBottomSheet(isScrollControlled: true, useSafeArea: true)` |
| `SwipeSnackbarHost` | M3 snackbar swipeable left/right | `SnackBar(dismissDirection: DismissDirection.horizontal)` |

### Date pickers

**`DateRangePopup`** (list filters): 358 wide card, radius 28, shadow 6, `surfaceContainerHigh`.

- Header: "Arrival date" / "Delivery date", headline ("Select dates", a single day, or "9 Oct – 11 Oct"), optional `ConnectedSegments` [Arrived, Delivered].
- Month row with prev/next chevrons; Sunday-first grid; 48 tall day cells with a 40dp circle: range ends filled `primary`, today has a 1dp primary ring, in-range days sit on a `secondaryContainer` band; a 4dp dot marks days with jobs.
- Hint text changes with the selection; actions "Clear" and "Done".
- Pick logic: no start or a full range already set → start a new range; same day again → single day; else order the two days.
- Shown as a popup 52dp below its anchor (outside tap dismisses), or centred over a scrim.

**`IntakeDatePicker`**: dialog (max 420 wide) with the same grid, single selection, disabled days at 38%, actions "Cancel" / "OK".

Flutter: build both as custom widgets; stock `showDateRangePicker` looks different.

---

## Loading

| Component | Look | In Flutter |
|---|---|---|
| `WavySpinner(color=primary, strokeWidth=4)` | Indeterminate wavy circular indicator; 20dp/2dp inside buttons | `CustomPainter`; fallback `CircularProgressIndicator(strokeCap: StrokeCap.round)` |
| `SkeletonList(count=5, itemHeight=96, connected=false)` | `surfaceContainerLow` rows (radius 20, or connected shapes) with two `surfaceContainerHighest` bars (45% and 70% wide); rows pulse 0.55–1 alpha over 1600 ms, staggered. Loaded content cross-fades in over 150 ms | `AnimatedBuilder` over a repeating controller; `AnimatedSwitcher(duration: 150ms)` |

---

## Logo and icons

**`LaluzLogo(inkColor=logoInk, boltColor=logoBolt, drawProgress?)`**: default 128x64, four SVG paths (ink "L", green bolt, ink "UZ", tiny dot), semantics "LaluZ Garage logo". On the login screen it "draws on" with four pen strokes over 1400 ms (see [Motion and Transitions](Motion-and-Transitions#logo-draw-on)). Path data and stroke table: `ui/components/LaluzLogo.kt`.

**`LaluzIcons`**: about 80 custom 24x24 stroke icons (round caps/joins, stroke 1.75–3.5) plus a few filled ones (WhatsApp, Heart, ShieldFilled, multicolour Google "G"). Path data: `ui/components/LaluzIcons.kt`. Default size 24.

Flutter: store each icon as an SVG string and render with `flutter_svg` (`colorFilter` for tint), or parse with `path_drawing` into a `CustomPainter`. Logo: `CustomPainter` with `PathMetric.extractPath` for the draw-on.

---

## Other helpers

| Helper | Purpose | In Flutter |
|---|---|---|
| `Haptics.toggle(on)` | Switch feedback | `HapticFeedback.lightImpact()` / `selectionClick()` |
| `ShareCapture` | Render a widget subtree to PNG and share it (used by the job card and vehicle detail screens; see [Billing and Bills](Billing-and-Bills)) | `RepaintBoundary` + `toImage()` + `share_plus` |
| `rememberLastNonNull` | Keep a closing screen drawable while it animates out | Hold the last value in `State` |
| `WithContentColor` | Provide a content colour to children | `IconTheme.merge` + `DefaultTextStyle.merge` |
| `bleedEnd(amount)` | Let a trailing text button extend into the gutter | Negative `Transform.translate` or `Padding` |
| Glow (`authGlow`) | Radial gradient behind gate screens | `RadialGradient`, see [Sign-in and Gate Screens](Sign-in-and-Gate-Screens) |
