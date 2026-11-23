# Motion and Transitions

The Android app uses a small, consistent motion system: M3 emphasized easing, fixed durations per transition type, and M3 Expressive springs for small UI changes. There are five screen transitions (fade through, forward/back, sheet, container transform, predictive back), and each maps to something in Flutter's `animations` package or a small custom widget.

Source: `Motion` tokens in `ui/theme/`, `ui/LayerTransitions.kt`, `ui/LaluzApp.kt`, `ui/MainShell.kt` (under `compose-app/app/src/main/java/dev/appu/laluzgarage/`). Where these transitions are used: [App Shell and Navigation](App-Shell-and-Navigation). Per-component motion: [Components](Components).

---

## 1. Easing curves

| Token | Cubic bezier | Use | Flutter |
|---|---|---|---|
| emphasized | (0.2, 0, 0, 1) | Slides, rail/toolbar width, side sheet, container bounds | `Cubic(0.2, 0, 0, 1)` (define it; it is **not** `Easing.emphasizedDecelerate`) |
| emphasizedDecelerate | (0.05, 0.7, 0.1, 1) | Sheet enter | `Cubic(0.05, 0.7, 0.1, 1)` |
| emphasizedAccelerate | (0.3, 0, 0.8, 0.15) | Sheet exit | `Cubic(0.3, 0, 0.8, 0.15)` |
| standardDecelerate | (0, 0, 0, 1) | Predictive back progress | `Cubic(0, 0, 0, 1)` |

**Fades in screen transitions are linear in time**, so the "gap" in a fade through always lands at the same moment.

```dart
abstract final class LaluzEasing {
  static const emphasized = Cubic(0.2, 0, 0, 1);
  static const emphasizedDecelerate = Cubic(0.05, 0.7, 0.1, 1);
  static const emphasizedAccelerate = Cubic(0.3, 0, 0.8, 0.15);
  static const standardDecelerate = Cubic(0, 0, 0, 1);
}
```

## 2. Durations

| Token | ms | Used by |
|---|---|---|
| TOP_LEVEL | 300 | Fade through (gates, tabs, side-sheet detail switch) |
| FORWARD | 400 | Forward slide |
| BACK | 300 | Back slide |
| SHEET_ENTER | 400 | Intake / PIN rising |
| SHEET_EXIT | 200 | Intake / PIN closing |
| CONTAINER_OPEN | 450 | Card → screen |
| CONTAINER_CLOSE | 350 | Screen → card |
| SHAPE_MORPH | 250 | Button press shape |
| COLOR | 150 | Colour changes (theme picker) |
| FADE_THROUGH | fraction 0.35 | Point where outgoing is gone and incoming starts |

Other fixed timings: floating toolbar expand/collapse 350 (emphasized); rail width 250 (emphasized); side sheet 300 in / 250 out (emphasized); skeleton pulse 1600; sync result hold 1200; cookie badge 20 s per turn; logo draw-on 200 delay + 1400.

## 3. Springs (M3 Expressive motion scheme)

Used for small component changes (indicator width, pill size, icon pops). "Spatial" springs move position/size/scale and may overshoot; "effects" springs change colour/alpha and never overshoot.

| Spec | Damping ratio | Stiffness | Duration approximation |
|---|---|---|---|
| fastSpatial | 0.6 | 800 | ~350 ms with slight overshoot |
| defaultSpatial | 0.8 | 380 | ~400–500 ms |
| slowSpatial | 0.8 | 200 | ~500 ms |
| fastEffects | 1.0 | 3800 | ~150 ms |
| defaultEffects | 1.0 | 1600 | ~200 ms |
| slowEffects | 1.0 | 800 | ~300 ms |

**In Flutter:** `SpringDescription.withDampingRatio(mass: 1, stiffness: s, ratio: d)` driven by `AnimationController.animateWith(SpringSimulation(...))`. For a first version, implicit animations (`AnimatedContainer`, `AnimatedOpacity`) with the approximate durations are fine; use `Curves.easeOutBack` for the overshooting fast spatial ones.

---

## 4. Fade through (top level)

**300 ms.** Outgoing fades out over 0–105 ms (35%), incoming fades in over 105–300 ms. No slide, no scale. Outgoing is drawn below.

Used by: the root gate switch, tab switches, and switching details inside the tablet side sheet.

```dart
AnimatedSwitcher(
  duration: const Duration(milliseconds: 300),
  transitionBuilder: (child, anim) => FadeTransition(
    // incoming: Interval(0.35, 1); AnimatedSwitcher runs the outgoing
    // child's animation in reverse, so the same curve fades it out in the first 35%
    opacity: CurvedAnimation(parent: anim, curve: const Interval(0.35, 1)),
    child: child,
  ),
  child: KeyedSubtree(key: ValueKey(state), child: screen),
)
```

Note: with a single `Interval(0.35, 1)` the outgoing child fades over its last 65% in reverse time, i.e. the first 65% of real time, not 35%. To match exactly, give the outgoing child `Interval(0.65, 1)` by checking `child.key != currentKey` in the builder.

`animations` package: `FadeThroughTransition` also scales the incoming view 0.92 → 1; the app does not scale, so prefer the custom switcher above.

---

## 5. Forward and back

Between levels (tabs → detail → deeper detail). **Forward 400 ms, back 300 ms.** The slide is only **30dp**, a hint rather than a full push, with emphasized easing; fades follow fade-through timing (linear).

| | Incoming | Outgoing | On top |
|---|---|---|---|
| Forward | slides +30 → 0, fades in after 35% | slides 0 → −30, fades out by 35% | incoming |
| Back | slides −30 → 0, fades in after 35% | slides 0 → +30, fades out by 35% | outgoing |

Direction rule: `isForward(from, to) = from == TABS || (to != TABS && to.ordinal > from.ordinal)`.

Used by: JOB, PART, VEHICLE, JOB_EDIT, SETTINGS and JOB_LISTS layers, and the login Start ↔ Mail views.

The tabs layer, when covered, also slides left by up to 30dp and fades out over the first 35% (and reverses on return).

**In Flutter:** `animations` package `SharedAxisTransition(transitionType: SharedAxisTransitionType.horizontal)` is very close (30dp slide + fade through). Set the duration to 400 forward and 300 back; in a `PageTransitionSwitcher` set `duration` per change.

---

## 6. Sheet layers (Intake, PIN)

| | Motion | Duration | Easing |
|---|---|---|---|
| Enter | Slides up from its full height to 0 | 400 ms | emphasizedDecelerate |
| Exit | Slides down to its full height | 200 ms | emphasizedAccelerate |

The screen below does not move: it stays visible until the sheet covers it, then is removed; on close it is revealed in place. The sheet is drawn on top.

**In Flutter:** `SlideTransition(position: Tween(begin: Offset(0, 1), end: Offset.zero))` with the two curves; keep the layer below mounted until the animation completes.

---

## 7. Container transform (card or FAB → screen)

When a layer opens from a card that was **just tapped**, the card grows into the screen. Sources register with keys: `job:<id>` (job cards), `vehicle:<id>`, `part:<id>`, and `intake` (the FAB or rail FAB). A screen opened any other way, or whose card scrolled off, uses the normal forward/back transition.

**Open 450 ms, close 350 ms.** With linear time `u` from 0 to 1, the container's bounds and corner radius go from the card (its window rect, radius, fill colour) to full screen (radius 0) with `emphasized(u)`. A black scrim behind is `0.32 × openness`. The container is opaque throughout.

| Phase | Card snapshot alpha | Screen content alpha | Container colour |
|---|---|---|---|
| Opening | `1 − ramp(u, 0, 0.2)` | `ramp(u, 0.2, 0.5)` | card → surface over `ramp(u, 0, 0.35)` |
| Closing | `ramp(u, 0.35, 0.65)` | `1 − ramp(u, 0.15, 0.35)` | surface → card over `ramp(u, 0.25, 0.6)` |

`ramp(v, a, b) = clamp((v − a) / (b − a), 0, 1)`. The tabs underneath do not move.

**In Flutter:** `animations` package `OpenContainer` (`closedBuilder` = card, `openBuilder` = screen, `transitionDuration: 450ms`, `closedShape` = card radius, `closedColor` = card colour, `openColor` = surface, `transitionType: ContainerTransitionType.fadeThrough`). `OpenContainer` pushes a route, but the app's layers are not routes, so an exact port needs a custom overlay: capture the card's `RenderBox` rect and a `RepaintBoundary` snapshot, then animate a clipped `RRect` in an `Overlay`.

---

## 8. Predictive back

For JOB, PART and VEHICLE layers (when back simply closes them; see [App Shell and Navigation](App-Shell-and-Navigation#5-back-handling)), the back swipe shows a live preview:

| Property | Change with progress |
|---|---|
| Progress | mapped through `standardDecelerate` |
| Scale | 1 → 0.9 |
| Corner radius | 0 → 28dp |
| Horizontal shift | away from the swiped edge, up to `width/20 − 8dp` |
| Vertical shift | follows the finger, up to `height/20 − 8dp` |
| Scrim under it | black 0 → 0.32 |

If the revealed target is TABS, the tabs show unmoved underneath. **Cancel:** spring back (stiffness 1500, damping 1). **Commit:** the layer closes from the preview's bounds, with a container transform into its card if it has one, otherwise the normal back transition.

**In Flutter:** `PredictiveBackPageTransitionsBuilder` works only for routes. For custom layers, use `PopScope(canPop: false)` and `WidgetsBindingObserver.handleStartBackGesture`, `handleUpdateBackGestureProgress`, `handleCommitBackGesture`, `handleCancelBackGesture` (Flutter 3.22+) to drive a `Transform` + `ClipRRect`. Plain back without a preview is an acceptable first version.

---

## 9. Other motion

| Motion | Spec |
|---|---|
| Tablet side sheet | 300 ms in / 250 ms out, emphasized. Coplanar: width inset animates. Modal: slides in from the right, scrim 0 → 0.32 |
| Floating toolbar collapse | 350 ms emphasized, no bounce |
| Toolbar / rail item indicator | Width fastSpatial, colour fastEffects |
| Rail width | 96 ↔ 220, 250 ms emphasized |
| Sync pill | Fade + scale in from 0.8; out to 0.9; label rolls upward |
| Skeleton pulse | 1600 ms loop, staggered rows; content fades in over 150 ms |
| Cookie badge | 360° per 20 s, linear, forever |
| Theme picker | Colours animate 150 ms |

### Logo draw-on

On the login screen, after a 200 ms delay, the logo draws on over 1400 ms (linear driver). Four "pen strokes" are each stroked along a centreline, trimmed to `length × eased(progress)` and clipped to their glyph:

| Stroke | Glyph | Time (ms) | Easing |
|---|---|---|---|
| 1 | "L" | 0–420 | easeInOutCubic |
| 2 | Bolt | 370–590 | easeOutCubic |
| 3 | "UZ" / G-wrench | 560–1200 | easeInOutCubic |
| 4 | Crossbar | 1150–1400 | easeOutCubic |

At the end all paths fill solid. Centreline paths and widths: `ui/components/LaluzLogo.kt`. Flutter: `CustomPainter` with `PathMetric.extractPath(0, length * e)` and `canvas.clipPath`; `Curves.easeInOutCubic` / `Curves.easeOutCubic`.

---

## 10. Reduced motion

When the system "remove animations" setting is on, the logo draw-on is skipped (logo drawn solid). In Flutter check `MediaQuery.disableAnimationsOf(context)`.

---

## Flutter mapping summary

| App transition | `animations` package | Exact match needs |
|---|---|---|
| Fade through (300) | `FadeThroughTransition` (adds 0.92 scale) | Custom `AnimatedSwitcher` without scale |
| Forward / back (400 / 300, 30dp) | `SharedAxisTransition` horizontal | Per-direction durations |
| Sheet (400 / 200) | none | `SlideTransition` with emphasized curves |
| Container transform (450 / 350) | `OpenContainer` | Overlay-based transform for non-route layers |
| Predictive back | none for non-routes | Back-gesture callbacks + `Transform` |

See also [Flutter Migration Plan](Flutter-Migration-Plan).
