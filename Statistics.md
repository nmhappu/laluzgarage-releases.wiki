# Statistics

Statistics (admin only) shows revenue, jobs completed and arrivals over a week, month, custom range or all time, plus per-technician figures. Everything is computed on the device from the in-memory list of all `serviceRecords`; there is no server aggregation and no profit figure (purchase costs in `partCosts` are not used). Dates use the device time zone.

Source: `ui/settings/` (statistics files). Related: [Settings](Settings), [Billing and Bills](Billing-and-Bills), [Job Lists](Job-Lists).

## Metrics

| Metric | Title | Unit | Counts | Day used |
| :--- | :--- | :--- | :--- | :--- |
| REVENUE | Revenue | money | `totalCost` of delivered cards | completion date |
| COMPLETED | Jobs completed | "jobs" | delivered cards, +1 each | completion date |
| ARRIVALS | Arrivals | "arrivals" | every card not cancelled, +1 each | `date` (arrival) |

## Core formula

```kotlin
fun completionDate(r): LocalDate? =
    (r.deliveredAt ?: r.updatedAt)?.toLocalDate(zone) ?: parseRecordDate(r.date)

dailyTotals(records, metric):           // Map<LocalDate, Double>
  ARRIVALS:  skip status "cancelled" (any case); day = parseRecordDate(r.date); +1
  COMPLETED: only status "delivered";  day = completionDate(r); +1
  REVENUE:   only status "delivered";  day = completionDate(r); + r.totalCost
```

- `parseRecordDate(raw)` = first 10 characters parsed as `yyyy-MM-dd`, else null.
- `deliveredAt` is stamped by the `stampDelivered` Cloud Function when a card becomes delivered, and cleared if it stops being delivered. `updatedAt` is the fallback for older cards.
- `totalCost = laborCost + partsCost`.

## Formatting

| Helper | Rule | Example |
| :--- | :--- | :--- |
| `formatInrWhole` | "₹" + en-IN grouping of `round(value)` | ₹1,23,456 |
| `formatCount` | Round to 1 decimal, drop ".0" | 8.0 → "8", 8.34 → "8.3" |
| `formatWithUnit` | Money as is; counts with unit | "9 jobs" |
| `inTotal` caption | Money "in total"; counts "{unit} in total" | "jobs in total" |
| `axisStep` | Money 5000, counts 4 | |
| `axisLabel` | Counts via `formatCount`; money 0 → "0", else "₹{k}k" | "₹12.5k" |
| `span(a, b)` | Same day, same month, or across months | "9 Oct", "8–14 Oct", "31 Aug – 14 Oct" |

## Periods

`buildPeriod(totals, metric, range, offset, customFrom, customTo, today)`. `offset` pages back (0 = now). `earliest` = smallest date in the totals.

| Range | Window | Bars | Average | Rows |
| :--- | :--- | :--- | :--- | :--- |
| Week | `end = today - 7*offset`, `start = end - 6` | 7 days | sum / 7, per day | Each day, newest first ("Today" sub) |
| Month | Calendar month `today - offset` | Every day; future days blank | sum over days up to today / that count | Week rows |
| Custom | Default last 12 days; clamp to today; swap if reversed; max 366 days; pages by its own length | One per day | sum / days | Days, or week rows if longer than 7 days |
| All | Earliest month to this month | One per month | total / months, per month | Months newest first ("Month to date") |

Details worth knowing:

- **Previous period:** for day ranges it is the same number of days just before `start`; for Month it is the whole previous month. `comparisonText` gives `"+12% vs previous 7 days"` (null when previous is 0). It is computed but **not rendered** today.
- **Paging:** `canGoBack = earliest != null && start > earliest`; `canGoForward = offset > 0`. All has no paging.
- **Week rows:** days grouped by Monday-start week, newest first, titled with `span`.
- **Axis labels:** ≤14 bars: narrow weekday letter; dense (>14): day-of-month on Mondays only; Month: days 1, 5, 10, 15, 20, 25, 30; All: "Jan 26" for January, short name for Apr/Jul/Oct.
- **Row headings:** "Daily {noun}", "Weekly {noun}" or "Monthly {noun}"; column "Revenue", "Completed", "Arrived" or "Total".

Keep all of this as pure Dart with unit tests.

## Screens

**Statistics menu.** "Choose what to look at", then the three metrics, each with this week's average: `"{figure} per day · last 7 days"`. Below, a separate "Technicians" row.

**Statistic detail (`PeriodExplorer`).** Reusable over any `Map<LocalDate, double>`:

1. Four segmented tabs: Week, Month, Custom, All. Each range keeps its own offset.
2. Custom only: From and To date fields opening a date range picker.
3. Period title with "Previous period" and "Next period" buttons.
4. Big total (rolls vertically on change) with the "in total" caption.
5. Selected bar label and value, the chart, and an "Average" legend.
6. Period rows.

**Zoom rule:** switching to Week or Month keeps the selected day and jumps to the period containing it.

> **In Flutter:** `SegmentedButton` or a custom tab row, `showDateRangePicker`, `AnimatedSwitcher` for the title, and `intl` (`NumberFormat.decimalPattern('en_IN')`, `DateFormat('EEE, d MMM')`).

## Chart behavior

| Aspect | Rule |
| :--- | :--- |
| Size | Plot 176dp tall, 8dp top inset, 20dp for x labels, 48dp right gutter for y labels |
| Grid | Lines at 0%, 50%, 100% with `axisLabel(max * level)` on the right |
| Max | `max(step, ceil(maxBar / step) * step)` |
| Average | Dashed line (10/8), 2dp, behind bars, labelled "avg" |
| Bars | `primary`; width = slot − gap (10dp, 2dp when dense); rounded top; min 2dp tall when > 0; future days not drawn |
| Selection | 2dp `onSurface` outline; default is the last non-future bar |
| Tap | Index = `floor(x / plotW * n)`; future bars ignored |
| Swipe | Day ranges only: drag shows the neighbor period; pages if over 25% of width or fling > 600dp/s; 20% resistance where no neighbor |
| Animation | 450ms emphasized; week to month zooms, paging slides, All morphs bars; fresh chart grows from baseline |

Accessibility summary: `"Bar chart, {title}. Average {avg} per {day|month}. Selected {label}: {value}."`

> **In Flutter:** a `CustomPainter` is the faithful port. A simpler route is `fl_chart` `BarChart` with top-rounded rods, `ExtraLinesData` with `dashArray: [10, 8]` for the average, `BarTouchData` for selection, and a `GestureDetector(onHorizontalDragEnd: ...)` for paging. Wrap in `Semantics(label: ...)`.

## Technician stats

A card is credited to `assignedToId`, which the `stampAssignment` function sets from the [Job List](Job-Lists) (or an admin sets on a finished card). Empty means "unassigned". `technicianId` (who took the car in) is **not** used.

```kotlin
WINDOW_DAYS = 30; since = today - 29
isOpenJob = status not in {delivered, cancelled}
for delivered cards with completionDate >= since:
    delivered++; billed += totalCost; labour += laborCost
    durations += max(0, daysBetween(parseRecordDate(date), completionDate))
open = count(isOpenJob)            // not limited to the window
medianDays = median(durations)     // even count: mean of middle two; empty: null
```

Rows: every user whose role is Technician (admins excluded), plus any other id credited on cards (named from `assignedToName`, else "Former technician"), sorted by name; "Unassigned" last if any.

**Technicians screen:** each row shows `"{delivered} delivered · {₹billed} billed"` and `"{open} open"`.

**Technician detail:** four tiles for the last 30 days: "Open now", "Delivered", "Labour billed", "Arrival to delivery (median)" ("–", "Same day", "1 day", "{n} days"). Then chips "Jobs delivered", "Billed", "Labour", each driving its own `PeriodExplorer` (keyed so each keeps its state).
