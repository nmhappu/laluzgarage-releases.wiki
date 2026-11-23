# Design System

LaluZ Garage uses Material 3 (Expressive) with a custom brand palette: **Clean Slate** (light) and **Obsidian** (dark), green primary, blue tertiary. This page lists every token the Android app uses (colours, extended colours, type, shapes, spacing, elevation) so the Flutter port can match it exactly.

Source of truth: `ui/theme/Color.kt`, `Theme.kt`, `Type.kt` and the shape/spacing tokens in `ui/theme/` (under `compose-app/app/src/main/java/dev/appu/laluzgarage/`). `docs/DESIGN_SYSTEM.md` describes the same system, but **where it disagrees with the code, the code wins** (see [Out-of-date notes](#out-of-date-notes-in-docsdesign_systemmd)). Related: [Components](Components), [Motion and Transitions](Motion-and-Transitions).

All sizes are dp (= Flutter logical pixels); text sizes are sp (= Flutter `fontSize`).

---

## 1. Colour scheme

| M3 role | Light | Dark |
|---|---|---|
| primary | `#087A3C` | `#33E07D` |
| onPrimary | `#FFFFFF` | `#00230E` |
| primaryContainer | `#CFF7DC` | `#0E7A43` |
| onPrimaryContainer | `#00391B` | `#E2FFEC` |
| inversePrimary | `#33E07D` | `#087A3C` |
| secondary | `#4D6359` | `#B3CCBF` |
| onSecondary | `#FFFFFF` | `#1F352B` |
| secondaryContainer | `#D2EEDB` | `#1E5A36` |
| onSecondaryContainer | `#0A2414` | `#D3FBE0` |
| tertiary | `#1D4ED8` | `#5CB4FF` |
| onTertiary | `#FFFFFF` | `#172554` |
| tertiaryContainer | `#DBEAFE` | `#1E4FD6` |
| onTertiaryContainer | `#1E3A8A` | `#E3EEFF` |
| error | `#C4122F` | `#FF5A67` |
| onError | `#FFFFFF` | `#4C0519` |
| errorContainer | `#FFDCE0` | `#C81E35` |
| onErrorContainer | `#7A0016` | `#FFFFFF` |
| surface (= background) | `#F1F5F9` | `#07080A` |
| onSurface (= onBackground) | `#0F172A` | `#F8FAFC` |
| surfaceVariant (= surfaceContainerHigh) | `#E7ECF1` | `#171A20` |
| onSurfaceVariant | `#475569` | `#94A3B8` |
| surfaceTint (= primary) | `#087A3C` | `#33E07D` |
| inverseSurface | `#1E222A` | `#E2E8F0` |
| inverseOnSurface | `#F1F5F9` | `#0F172A` |
| outline | `#64748B` | `#64748B` |
| outlineVariant | `#E2E8F0` | `#1E232E` |
| surfaceBright | `#FFFFFF` | `#1E222A` |
| surfaceDim | `#E2E8F0` | `#07080A` |
| surfaceContainerLowest | `#FFFFFF` | `#040506` |
| surfaceContainerLow | `#FFFFFF` | `#0C0E12` |
| surfaceContainer | `#F8FAFC` | `#111318` |
| surfaceContainerHigh | `#E7ECF1` | `#171A20` |
| surfaceContainerHighest | `#E2E8F0` | `#1E222A` |

`scrim` and `shadow` use M3 defaults (black).

### Where each surface is used

| Role | Used for |
|---|---|
| surface | Page and top bars (never tinted on scroll) |
| surfaceContainerLow | Cards, tiles, list groups, nav rail, tablet content card |
| surfaceContainer | Floating toolbar, bottom action bar, menus |
| surfaceContainerHigh | Search pill, filled fields, tonal row buttons, dialogs |
| surfaceContainerHighest | Progress tracks, neutral chips, Call button |
| primary | FAB, focus rings, links |
| secondaryContainer | Selected filter chip, nav indicator, PIN badge |
| tertiary | In-progress, avatar, dialog text buttons |

**In Flutter:** build `ColorScheme(brightness: ..., ...)` with every field above (Flutter 3.22+ has all `surfaceContainer*`, `surfaceBright`, `surfaceDim`). Elevation tint is not used, so set `surfaceTintColor: Colors.transparent` on raised surfaces.

```dart
const lightScheme = ColorScheme(
  brightness: Brightness.light,
  primary: Color(0xFF087A3C), onPrimary: Color(0xFFFFFFFF),
  surface: Color(0xFFF1F5F9), onSurface: Color(0xFF0F172A),
  surfaceContainerLow: Color(0xFFFFFFFF),
  // ...every role from the table
);
```

---

## 2. Dynamic colour (Material You)

- Android 12+ only (SDK 31). Older devices ignore the flag and keep the brand palette.
- When on, the whole `ColorScheme` comes from the system. Typography and shapes do not change.
- Extended "hero" colours are re-derived from the dynamic scheme:

```
heroTop    = lerp(cs.surfaceContainerLowest, cs.primaryContainer, dark ? 0.35 : 0.7)
heroBottom = cs.surfaceContainerLowest
onHero     = dark ? cs.onSurface : cs.onPrimaryContainer
heroLine   = cs.primary
```

- Warning, WhatsApp and logo colours keep their brand values.
- Chosen in the [theme picker](Sign-in-and-Gate-Screens#theme-picker) or Settings; stored per device ([Sync, Updates and Preferences](Sync-Updates-and-Preferences)).

**In Flutter:** `dynamic_color` package (`DynamicColorBuilder`), `Color.lerp` for the hero colours.

---

## 3. Extended colours

Not part of M3; read via `LaluzTheme.extendedColors`.

| Token | Light | Dark |
|---|---|---|
| warning | `#8A6A00` | `#FFD60A` |
| warningContainer | `#FFE14D` | `#FFD60A` |
| onWarningContainer | `#3A2F00` | `#241D00` |
| heroTop | `#E6EEFF` | `#121A2C` |
| heroBottom | `#FFFFFF` | `#0A0C11` |
| onHero | `#1E3A8A` | `#F1F5FF` |
| heroLine | `#2563EB` | `#4A8CF7` |
| whatsapp | `#25D366` | `#25D366` |
| onWhatsapp | `#0B141A` | `#0B141A` |
| logoInk | `#0F172A` | `#FFFFFF` |
| logoBolt | `#78DF22` | `#78DF22` |

**In Flutter:** `class LaluzColors extends ThemeExtension<LaluzColors>` with `copyWith` and `lerp`; read with `Theme.of(context).extension<LaluzColors>()!`.

### Fixed colours (same in both themes)

| Name | Value | Use |
|---|---|---|
| WarningGlow | `#FFD60A` | Maintenance and pending-approval glow |
| ErrorGlow | `#FF6B5A` | Update-required glow |
| Viewfinder | `#15181E` | Camera preview background |
| CameraGuide | `#B3F8FAFC` | Camera framing guide |
| OnPhoto | `#F8FAFC` | Text/spinner over photos |
| OnPhotoMuted | `#CBD5E1` | Secondary text over photos |
| PhotoScrim | `#99000000` | Darkens a photo |
| CameraLabelScrim | `#CC07080A` | Label chip on camera |
| CameraCaptionFade | `#B3000000` | Fade under camera caption |

`AlwaysDarkTheme` forces the dark brand scheme (no dynamic colour) for the camera, without touching system bars. See [Camera and Photo Viewer](Camera-and-Photo-Viewer). In Flutter: wrap the camera in `Theme(data: darkBrandTheme, ...)` and keep these as `const` colours.

---

## 4. Typography

### Fonts

Bundled in `compose-app/app/src/main/res/font/`. Copy into Flutter assets.

| File | Kind | Weights used | Use |
|---|---|---|---|
| `plus_jakarta_sans.ttf` | variable (wght) | 400, 500, 600, 700, 800 | All UI text |
| `google_sans_flex.ttf` | subset (Basic Latin), wght 600–700 | 700 | Plate numbers |
| `jetbrains_mono.ttf` | variable | 500, 700 | Codes, PINs, phones, mono values |
| `jetbrains_mono_bold.ttf` | static | unused in code | Can serve as the static 700 in Flutter |

**In Flutter:** declare the families in `pubspec.yaml`. Because these are variable fonts, set `fontVariations: [FontVariation('wght', w)]` as well as `fontWeight` in every `TextStyle`. Line height is centred "CSS half-leading": use `height: lineHeight / fontSize` and `leadingDistribution: TextLeadingDistribution.even`.

```dart
const titleLarge = TextStyle(
  fontFamily: 'PlusJakartaSans', fontSize: 20, height: 28 / 20,
  fontWeight: FontWeight.w700,
  fontVariations: [FontVariation('wght', 700)],
  leadingDistribution: TextLeadingDistribution.even,
);
```

### M3 scale (Plus Jakarta Sans)

| Slot | Size / line height | Weight | Tracking | Used for |
|---|---|---|---|---|
| displayLarge | 57/64 | 800 | −1.5 | Total services number, stats total |
| displayMedium | 45/52 | 800 | −1 | Long stats total |
| displaySmall | 36/44 | 800 | −0.5 | Screen titles, KPI tiles, tablet top bar title |
| headlineLarge | 32/40 | 800 | −0.5 | Bill total |
| headlineMedium | 28/36 | 700 | 0 | Greeting, auth/theme titles, date headline |
| headlineSmall | 24/32 | 700 | 0 | Login welcome (LH overridden to 36) |
| titleLarge | 20/28 | 700 | 0 | Section titles, top bar title |
| titleMedium | 16/24 | 600 | 0 | List headlines, values |
| titleSmall | 14/20 | 700 | 0 | Card section headings |
| bodyLarge | 16/24 | 400 | 0 | Body |
| bodyMedium | 14/20 | 400 | 0 | Supporting text |
| bodySmall | 12/16 | 400 | 0 | Captions, helper |
| labelLarge | 14/20 | 600 | 0 | Buttons |
| labelMedium | 12/16 | 600 | 0 | Chips |
| labelSmall | 11/16 | 600 | +0.8 | Overlines |

### Extra styles (`LaluzType`)

| Name | Family | Size/LH | Weight | Tracking | Used for |
|---|---|---|---|---|---|
| plateLarge | Google Sans Flex | 36/44 | 700 | 2 | Job card / vehicle headers |
| plateCard | Google Sans Flex | 24/32 | 700 | 1 | Services cards |
| plateValue | Google Sans Flex | 16/24 | 700 | 1 | Plate in detail grids |
| plateDetail | JetBrains Mono | 28/36 | 700 | 0.5 | Tablet side-sheet headers |
| plate | JetBrains Mono | 18/24 | 700 | 0.5 | Job cards |
| plateSmall | JetBrains Mono | 14/20 | 700 | 0.5 | Compact cards, rows |
| pin | JetBrains Mono | 16/24 | 700 | 1 | PIN badge |
| monoValue | JetBrains Mono | 16/24 | 700 | 0 | Plate/odometer/version values |
| phone | JetBrains Mono | 16/24 | 500 | 0 | Phone numbers |
| labelStrong | Plus Jakarta | 14/20 | 700 | 0 | Emphasised buttons, segments |
| labelTiny | Plus Jakarta | 12/16 | 700 | 0 | Avatar initials, counts |
| valueLarge | Plus Jakarta | 28/36 | 800 | −0.5 | Vehicle summary figures |
| monoSmall | JetBrains Mono | 14/20 | 700 | 0 | Odometer in history rows |
| phoneSmall | JetBrains Mono | 14/20 | 500 | 0 | Phone in intake search rows |
| pinDigit | JetBrains Mono | 28/36 | 700 | 0 | Advisor PIN boxes |
| pinSmall | JetBrains Mono | 14/20 | 700 | 1 | Inline vehicle PIN chip |

**In Flutter:** put the M3 slots in `ThemeData.textTheme`, and the extras in a `LaluzType` `ThemeExtension` or a static class.

---

## 5. Shapes

| Token | Radius | Used for |
|---|---|---|
| xs | 4 | Inner corners of connected rows, skeleton bars |
| sm | 8 | Chips, PIN badge, checkboxes, segment inner corners |
| md | 12 | Icon tiles, outlined fields |
| lg | 16 | FAB, filled text fields |
| xl | 20 | Cards, tiles, list group ends |
| xxl | 28 | Hero card, dialogs, sheets, tablet cards, side sheet |
| full | circle / stadium | Pills, avatars, search |

- M3 `Shapes`: extraSmall 4, small 8, medium 12, large 16, **extraLarge 28** (there is no 20 slot, so cards use `LaluzShape.card`).
- `LaluzShape`: card 20, hero 28, chip 8, iconTile 12, fab 16, field 16, outlinedField 12, full circle.
- `connectedRowShape(index, count)`: a single row is 20 all round; the first row is 20 top / 4 bottom; the last is 4 top / 20 bottom; middle rows are 4. Rows are separated by 2dp gaps.

**In Flutter:** a `LaluzRadius` const class; `RoundedRectangleBorder(borderRadius: BorderRadius.circular(r))`, `StadiumBorder`, `CircleBorder`.

---

## 6. Spacing, touch targets and elevation

| Token | dp |
|---|---|
| xxs | 4 |
| xs | 8 |
| sm | 12 |
| md (gutter) | 16 |
| lg | 20 |
| xl | 24 |
| xxl | 32 |
| touch | 48 |

- **Gutter** is 16dp on phones; most screens pad content 24dp at the sides.
- **Touch targets** are at least 48dp: icon buttons, avatar button, row buttons, pill buttons, day cells.
- **Max content width** on phone-first layouts is 640dp, centred; gate screens cap at 560.
- **Elevation** is tonal. Only `level3 = 6dp` shadows exist: floating toolbar, FAB, rail FAB and the date-range popup. Cards have no borders or shadows.

**In Flutter:** `abstract final class Spacing { static const md = 16.0; ... }`. Use `Material(elevation: 6)` only for those four surfaces.

---

## 7. Theme assembly in Flutter

```dart
ThemeData(
  useMaterial3: true,
  colorScheme: dynamicOrBrandScheme,
  textTheme: laluzTextTheme,
  extensions: [LaluzColors.light, LaluzTypeExt.instance],
  // component themes: filledButton (stadium, min h 48), iconButton (48),
  // dialog (28, surfaceContainerHigh), bottomSheet (28 top, surfaceContainerLow),
  // snackBar (floating), divider (outlineVariant, 1)
);
```

`MaterialApp(themeMode:)` follows the saved `ThemeMode`; wrap it in `DynamicColorBuilder` for Material You.

---

## Out-of-date notes in docs/DESIGN_SYSTEM.md

| Doc says | Code does |
|---|---|
| "Tablets use the same floating toolbar; content and toolbar are capped at 640dp" | Tablets (≥600dp) use a **navigation rail**, see [App Shell and Navigation](App-Shell-and-Navigation#6-adaptive-layout) |
| Loading in `LaluzApp.kt` is an M3 Expressive `LoadingIndicator` | The loading state shows the **LaluZ logo** centred on `surface` |
