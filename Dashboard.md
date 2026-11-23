# Dashboard

The Dashboard is the first tab after sign-in: a greeting, a hero card with the number of services and a trend line, open and delivered tiles, workshop totals and the five most recent jobs. A 7D / 45D / ALL switch sets the period for the hero and the tiles. Every number is computed on the device from the live Firestore snapshot; nothing is stored.

Android source: `ui/dashboard/` (`DashboardScreen.kt`, `DashboardStats.kt`, `DashboardPresentation.kt`, `DashboardBanners.kt`, `DashboardViewModel.kt`). Web: `src/screens/dashboard/`, `src/core/dashboard.ts`.

Related pages: [Services and Job Cards](Services-and-Job-Cards), [Job Lists](Job-Lists), [App Updates](App-Updates), [Maintenance and Databases](Maintenance-and-Databases), [Motion and Transitions](Motion-and-Transitions), [Statistics](Statistics).

---

## Layout

| Order | Section | Notes |
|---|---|---|
| 0 | Top bar | "LaluZ Garage", a Search icon (jumps to Services and focuses its search), account avatar. |
| | Banners | Offline ("You're offline"), Maintenance ("Maintenance mode is on", tap opens Settings › Maintenance). |
| 1 | Greeting | Date ("Wednesday, 14 October") and "Good morning, Anu" (morning before 12, afternoon 12 to 16, evening after). Update cards below it. |
| 2 | Hero | "Total services" with the 7D / 45D / ALL switch. |
| 3 | Status tiles | Open jobs and Delivered. |
| | Job Lists card | On top for technicians, below the tiles for admins. See [Job Lists](Job-Lists). |
| 4 | Workshop totals | 2 × 2 grid. |
| 5 | Recent jobs | Last five job cards. |

Tablets 760 wide or more use two columns: greeting, hero, tiles and totals on the left; Job Lists and recent jobs on the right. Pull to refresh calls `workshop.refresh()` and finishes at once; the top-bar sync pill is the only indicator.

---

## Tiles

| Tile | Value | Footer | Tap |
|---|---|---|---|
| Open jobs, {period} | pending + in progress + completed | Split bar (pending in warning, in progress in tertiary), "3 pending · 2 in progress · 1 completed" | Services filtered to Pending |
| Delivered, {period} | delivered in range | Progress bar, "60% of jobs this period" | Services filtered to Delivered |
| Vehicles | all vehicles | | Settings › Vehicles |
| Customers | all customers | | none |
| Parts fitted | Σ part quantities on jobs in range | | none |
| Low stock | "N part(s)", warning colour when above 0 | | Inventory tab |

`{period}` is "last 7 days", "last 45 days" or "all time". Low stock counts parts (not services) with `stockQuantity <= minStockLevel`. Vehicles and customers are all time whatever the range.

---

## Trend formulas

Every job is placed by its **arrival date** (`record.date`); records without a parseable date are skipped from the trend. The default range is **45D**, and it resets on sign-out.

### 7D and 45D (n days)

```
start     = today − (n − 1)
prevStart = start − n
inRange   = jobs with start ≤ date ≤ today
prev      = jobs with prevStart ≤ date < start
daily[i]  = jobs on day start + i          (the sparkline points)

pct = (prev == 0 && total == 0) ? 0
    : prev == 0 ? 100
    : round((total − prev) × 100 / prev)
deltaText = (pct ≥ 0 ? "+" : "−") + |pct| + "%"      (− is U+2212)
caption   = "vs previous n days · {total / n, 1 decimal} per day"
```

Example for 7D: 14 jobs this week, 10 the week before gives "+40%" and "vs previous 7 days · 2.0 per day".

### All

```
first  = earliest arrival date up to today (or today)
span   = days from first to today, inclusive
points = span ≤ 90 ? one point per day : one point per month
recent = jobs in the last 30 days
deltaText = "+{recent}"   (always shown as up)
caption   = "Since Mar 2024 · +{recent} in the last 30 days"
```

Then, over the jobs in range: `total`, `pending`, `inProgress`, `awaitingPickup` (completed), `completedInRange` (delivered) and `completedShare = round(delivered × 100 / total)`.

---

## Recent jobs

The first five records in stream order (newest first). Each row shows the vehicle model, compact plate in a monospace font, customer, status chip and short date. Tapping opens the job card with the container transform. "View all" goes to Services with the All filter. Empty: "No jobs yet. Tap + to add a new intake."

---

## Animations

| Animation | Behaviour | In Flutter |
|---|---|---|
| First-load entrance | Once per session, after data arrives (wait up to 1200 ms). Sections 0 to 5 fade in and rise 24 px, each starting 50 ms after the last, 350 ms each, 600 ms total, emphasized-decelerate easing. | One `AnimationController(600ms)`; per section `CurvedAnimation(curve: Interval(i*50/600, (i*50+350)/600, curve: Cubic(0.05, 0.7, 0.1, 1)))` driving `FadeTransition` and `SlideTransition`. |
| Count-up | Every number animates to its new value over 600 ms. | `TweenAnimationBuilder<double>` and `round()`. |
| Range switch | Hero content fades through: old fades out in 90 ms, new fades in over 210 ms after 90 ms while scaling from 0.96. A data refresh in the same range updates in place. | `AnimatedSwitcher` with `ValueKey(range)`, or `PageTransitionSwitcher` with `FadeThroughTransition` from `animations`. |
| Bars | Split bar weights and the delivered bar animate over 600 ms. | `TweenAnimationBuilder` on the fractions. |
| Update cards | Expand, fade and slide in; fade and shrink out. A spinning badge. | `AnimatedSize` with `AnimatedOpacity`, `RotationTransition`. |
| Pull to refresh | M3 Expressive morphing loading indicator; content follows the pull with a spring. | `RefreshIndicator`, or `custom_refresh_indicator`. |

The sparkline is a custom painter: points on a 300 × 72 grid, a smooth cubic through midpoints, filled below with a fading `heroLine` gradient and stroked at 3.5 px. In Flutter use `CustomPaint`; `fl_chart` is overkill for this. See [Motion and Transitions](Motion-and-Transitions) and [Design System](Design-System) for the hero colours.

---

## Known quirks

- Trends use the arrival date, so "Delivered, last 7 days" means jobs that **arrived** in the last 7 days and are now delivered, not jobs delivered in that window.
- Vehicles and Customers ignore the range.
- The greeting is worked out once when the screen is built, so it does not change from "Good morning" to "Good afternoon" while the screen stays open.
- 7D and 45D show "+100%" whenever the previous period had no jobs.
- Records with no valid arrival date are left out of the trend and tiles but still appear in Recent jobs.
- During maintenance mode only admins reach the dashboard; see [Maintenance and Databases](Maintenance-and-Databases).
