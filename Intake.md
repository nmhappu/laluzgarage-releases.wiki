# Intake

Intake is the full-screen flow a service advisor uses to check a vehicle in and issue a new job card. It walks through six steps (PIN, search, customer, vehicle, job, success), creates the customer and vehicle when they are new, writes a `pending` service record, and queues the condition photos for upload. It works offline: Firestore queues the writes and the photos upload later.

Android source: `ui/intake/` (`IntakeScreen.kt`, `IntakeSteps.kt`, `IntakePhotos.kt`, `IntakeSuccess.kt`, `IntakeViewModel.kt`, `AdvisorPinScreen.kt`, `VehiclePresets.kt`). Web: `src/screens/intake/`, `src/core/intake.ts`, `src/core/vehiclePresets.ts`.

## Entry and hosting

- Opened from the main FAB with a container transform (key `"intake"`). It is an app layer over the tabs, full screen on phone and tablet, with the content column capped at 640 dp and centred. See [App Shell and Navigation](App-Shell-and-Navigation) and [Motion and Transitions](Motion-and-Transitions).
- `IntakeViewModel` is activity-scoped. `start()` deletes capture files left by the previous un-issued intake and resets the state (it keeps the loaded WhatsApp template).
- The **advisor** is the current operator (`activeOperator ?: signed-in profile`). See [Auth, Roles and App Gates](Auth-Roles-and-App-Gates).
- Customers, vehicles and records come from the in-memory workshop snapshot ([Firestore Repositories](Firestore-Repositories)). Search runs only while the intake UI is listening.

## The six steps

```mermaid
flowchart LR
    PIN[PIN<br/>Advisor verification] --> SEARCH[SEARCH<br/>Find vehicle]
    SEARCH -- "match with vehicle" --> JOB
    SEARCH -- "U/R customer, no vehicle" --> VEHICLE
    SEARCH -- "Add new customer" --> CUSTOMER[CUSTOMER<br/>New customer]
    CUSTOMER -- "Continue / Continue with name" --> VEHICLE[VEHICLE<br/>Vehicle specification]
    VEHICLE -- "Continue to job details" --> JOB[JOB<br/>Job specification]
    JOB -- "Issue job card" --> SUCCESS[SUCCESS<br/>Job card issued]
```

```kotlin
enum class IntakeStep { PIN, SEARCH, CUSTOMER, VEHICLE, JOB, SUCCESS }
```

### Back behaviour

| Step | Back goes to | Top bar back label |
|---|---|---|
| PIN, SEARCH | closes (asks "Discard intake?" if there is data) | "Close intake" |
| CUSTOMER | SEARCH | "Back to vehicle search" |
| VEHICLE | SEARCH if a customer was picked, else CUSTOMER | "Back to vehicle search" / "Back to customer details" |
| JOB | SEARCH if a vehicle was picked, else VEHICLE | "Back to vehicle search" / "Back to vehicle details" |
| SUCCESS | finishes intake | no back button |

Going back clears any submit error. The discard dialog reads "Discard intake?" / "You have unsaved details. If you leave now, this intake is discarded." with "Discard" and "Keep editing". `hasData` is true when any field has a value, any photo exists, or a flag (U/R, physical key, dead, locked) is set.

### Layout shared by every step

| Part | Content |
|---|---|
| Top bar | `DetailTopBar` titled "Vehicle intake" (transparent on PIN) |
| Body | animated step, opaque `surface`, scrolls, max width 640 |
| Bottom bar | one pinned action per step (table below) |

| Step | Bottom bar |
|---|---|
| PIN | "Cancel" (outlined) and "Verify" side by side |
| SEARCH | "Add new customer", enabled by `canAddCustomer` |
| CUSTOMER | "Continue to vehicle details", enabled by `customerValid` |
| VEHICLE | "Continue to job details", enabled by `vehicleValid` |
| JOB | submit error text + "Issue job card" (shows a spinner while saving) |
| SUCCESS | "Share on WhatsApp" + "Done" |

Step changes slide on a shared horizontal axis, reversed when going back. Haptics: a confirm buzz on reaching SUCCESS, a reject buzz on a wrong PIN.

> **In Flutter:** `PageTransitionSwitcher` with `SharedAxisTransition(transitionType: horizontal)` from the `animations` package, `reverse: true` when going back. Wrap the screen in `PopScope(canPop: false)` to run the custom back logic. Haptics use `HapticFeedback.heavyImpact()` / `vibrate()`.

## Step 1: PIN (advisor verification)

A rotating scalloped "cookie" badge with a lock icon, the heading "Advisor verification" and "Enter your 4-digit security PIN to authorise and start vehicle intake." The background has a faint tertiary radial glow.

**PIN boxes:** four 56 x 64 dp boxes laid over one hidden numeric `TextField`. Filled boxes show a dot. The box you are typing into gets a 2 dp primary ring; all boxes go red when the PIN is wrong, with "Invalid advisor PIN. Please try again."

| Rule | Behaviour |
|---|---|
| Input | digits only, max 4; editing clears the wrong state |
| Focus | auto-focus, numeric password keyboard |
| Submit | typing the 4th digit submits at once; IME Done also submits |
| Verify button | enabled when 4 digits and not wrong |
| Failure | PIN cleared, error shown, reject haptic |

```kotlin
fun advisorPinMatches(advisor: WorkshopUser?, pin: String): Boolean {
    val own = advisor?.pin?.ifBlank { null }
    return if (own != null) own == pin else pin == "1234"   // default only when no own PIN
}
```

The advisor's PIN comes from `userPins/{uid}`, merged into `WorkshopUser.pin` (see [Data Model](Data-Model)).

### Standalone advisor PIN screen ("Switch operator")

`AdvisorPinScreen` reuses the same visuals with the title "Switch operator", back label "Close" and the text "Enter your 4-digit security PIN to take over this device." On success it calls `onVerified(advisor)`, which sets the active operator. The PIN and error state survive rotation.

> **In Flutter:** a `Stack` with a transparent `TextField` (`keyboardType: TextInputType.number`, `obscureText`, `maxLength: 4`, `FilteringTextInputFormatter.digitsOnly`) under a `Row` of four decorated boxes. The glow is a `DecoratedBox` with a `RadialGradient`.

## Step 2: SEARCH (find vehicle)

Two modes, switched by the "Unregistered (U/R)" filter chip. Toggling the chip clears the query and matches.

| Mode | Placeholder | Searches | Query handling |
|---|---|---|---|
| Plate | "Plate number, e.g. KL07CB4521" | vehicle plates (not `U/R`) with a known owner | `cleanPlate`: no spaces, upper case, max 15 |
| U/R | "Customer name or phone" | customer name and phone | raw text |

### Search ranking

```kotlin
squash(s) = s.lowercase().replace(Regex("[\\s+]"), "")
needle = squash(query)                // empty -> no rows
hit(s) = s.isNotBlank() && squash(s).contains(needle)
// Plate mode: exact plate (squash(plate) == needle) first, then newest last service
// U/R mode:   one row per U/R vehicle of each matching customer (or one row with no vehicle),
//             sorted by newest last service
// Both: at most 30 rows. lastService = latest record date for that vehicle.
```

The count line reads "No matches", "1 match" or "N matches". A note under the list explains the next move:

| Situation | Note |
|---|---|
| U/R, no matches | No customer found for "{query}". Add a new customer to continue. |
| Plate exactly on file | none |
| Full plate not on file | **KL 07 CB 4521** isn't on file. Add a new customer to continue. |
| Plate, no matches | No plate matches "{query}". Enter the full plate number to add a new customer. |

A full plate matches `^[A-Z]{2}\d{1,2}[A-Z]{0,3}\d{4}$` or the Bharat series `^\d{2}BH\d{4}[A-Z]{1,2}$`. `canAddCustomer = unregistered || (isFullPlate(query) && !plateOnFile)`.

**Rows:** plate rows show the formatted plate (mono bold), owner and make/model, phone, and "Last service" with a weekday date or "None yet". U/R rows show the customer name, the plate or "No unregistered vehicle on file", and the phone. Tapping a row hides the keyboard, picks the customer and vehicle, and goes to JOB (vehicle) or VEHICLE (no vehicle).

**Add new customer** clears any pick, copies the cleaned plate (plate mode), and in U/R mode prefills the phone with the last 10 digits when the query is all digits (10 or more).

## Step 3: CUSTOMER (new customer)

| Field | Placeholder | Rules |
|---|---|---|
| Full name | "e.g. Joseph K" | word capitalisation |
| Mobile number | "98765 43210" | `+91` prefix shown; digits and spaces only; a leading `91` is dropped when there are more than 10 digits; max 11 characters |

`customerValid = name.isNotBlank() && phoneDigits.length == 10`.

When the 10 digits match the end of an existing customer's phone, an "Already a customer" card appears: "This number belongs to **{name}**. Add the vehicle to their profile instead of creating a new one." with a "Continue with {name}" button that selects that customer and goes to VEHICLE.

`IntakeField` is the shared form field used across intake: a label above a 56 dp filled box with optional leading and trailing slots, supporting text and a `below` slot for chips. See [Components](Components).

## Step 4: VEHICLE (vehicle specification)

A "Customer" card shows the name and phone, then:

| Field | Placeholder | Notes |
|---|---|---|
| Make | "e.g. Honda" | preset chips "Makes" below |
| Model | "e.g. Activa 6G, S1 Pro Gen 2, 450X" | preset chips "Models", plus "Generations" when relevant |
| Plate number | "MH12AB1234" | mono, cleaned; shows "U/R" and is disabled when the "Unregistered (U/R)" chip is on |
| Colour | "e.g. Pearl White" | |
| Security | "4 to 6 digit PIN" | up to 6 digits; "Physical key" chip disables the field and clears the PIN |

`vehicleValid = make.isNotBlank() && model.isNotBlank() && (unregistered || plate.isNotBlank()) && (physicalKey || vehiclePin.isNotBlank())`.

### Vehicle presets

Presets mirror `src/core/vehiclePresets.ts`. Chips scroll horizontally and bleed to the right screen edge.

| Make | Models | Generations |
|---|---|---|
| Ola | S1, S1 Pro, S1 Pro+, S1 Air, S1 X, S1 X+, Roadster, Roadster X | for models starting "S1": Gen 1, Gen 2, Gen 3 |
| Ather | 450, 450 Plus, 450S, 450X, 450 Apex, Rizta | |
| Honda | Activa e:, QC1 | |
| TVS | iQube, iQube S, iQube ST, Orbiter, X | |
| Hero | Vida V1, Vida V2, Vida VX2, Optima, Photon, NYX | |
| Tylos | none | |
| Bajaj | Chetak, Chetak 2903, Chetak 3001, Chetak 3501, Chetak 3502, Chetak 3503, Chetak C2501 | |
| Ampere | Magnus, Nexus, Reo, Primus, Zeal | |
| Okinawa | Praise, Praise Pro, i-Praise, Lite, Ridge, Okhi-90 | |
| Simple | One | |
| River | Indie | |
| Ultraviolette | F77, Tesseract | |
| Revolt | RV400, RV1 | |
| Pure EV | ePluto 7G, EcoDryft | |
| BGauss | C12, RUV350 | |
| Kinetic Green | Zulu, E-Luna | |

The generation logic is the non-obvious part. A model like "S1 Pro Gen 2" is a base model plus a generation suffix:

```kotlin
GenerationSuffix = Regex("""\s+gen\s*(\d+)\s*$""", IGNORE_CASE)
baseModel("S1 Pro Gen 2") == "S1 Pro";  generationOf("S1 Pro Gen 2") == "Gen 2"
suggest(choices, text) = text empty or exactly a choice ? all choices : choices containing text
pickModel(current, m)      = generationOf(current)?.let { "$m $it" } ?: m        // keeps the generation
pickGeneration(current, g) = generationOf(current) == g ? baseModel(current)     // tap again to remove
                                                         : "${baseModel(current)} $g"
pickMake(new): model is cleared only if its base was one of the OLD make's preset models
```

Typing in Make never clears Model; only tapping a make chip can.

> **In Flutter:** `SingleChildScrollView(scrollDirection: Axis.horizontal)` with a `Row` of `FilterChip`s. Keep the preset table and helpers as plain Dart in a `core/` file so they can be unit tested.

## Step 5: JOB (job specification)

A "Vehicle" card shows the make/model, plate and security. Security shows a PIN chip, "Physical key" or "Not recorded". Admins and technicians get an edit button ("Change PIN or key") on a picked vehicle, which swaps in the security field with a close button ("Keep the saved PIN"). Assistants cannot edit vehicles.

| Field | Details |
|---|---|
| Odometer reading | "e.g. 14250", "km" suffix, digits only, max 7. Chips "Dead vehicle" (error tone) and "Vehicle locked" (warning tone) are mutually exclusive, clear the reading and disable the field |
| Battery level | discrete slider: "~" (not recorded) or 0 to 100 %; colour red at 20 % or less, warning at 50 % or less, else primary |
| Problems and requests | multiline (4 lines); "One per line. Each line becomes a checklist item on the job card." |
| Belongings left in vehicle | free text plus a camera button ("Photograph belongings") that shoots `items` photos |
| Condition photos | 3-column grid of 6 slots with a "{taken} of 6" counter (see below) |
| Intake date | date picker, today or earlier, default today |
| Estimated delivery date | date picker, today or later, required |

```kotlin
odometerOk    = deadVehicle || vehicleLocked || (odometer.toIntOrNull() ?: 0) > 0
odometerError = !dead && !locked && ((touched && !odometerOk) || odometer matches "0+")
jobValid      = problems.isNotBlank() && deliveryDate != null && odometerOk
                && (!editSecurity || securityValid)
```

The odometer error reads "Enter a reading above 0, or choose Dead vehicle or Vehicle locked."

**Battery slider** positions run 0..105: 0 is "~" (null), 5..105 map to 0..100 %. Positions 1 to 4 snap to 0 or 5. Each step gives a haptic tick.

```kotlin
stopOf(p)   = if (p == null) 0 else p.coerceIn(0, 100) + 5
percentOf(s) = if (s < 5) null else s - 5
snapStop(s) = if (s >= 5) s else if (s * 2 < 5) 0 else 5
```

**Condition photos:** slots in order Front, Rear, Left side, Right side, Dashboard, Damage. A taken slot shows the photo with a check badge (Damage shows "Damage · N" when there are several); an empty slot shows a camera tile that opens the camera at that slot. The button reads "Take condition photos" or "Continue shot list". Hint: "Front, rear, both sides, dashboard and any damage. They upload once you're online." See [Camera and Photo Viewer](Camera-and-Photo-Viewer) for the shot list.

The camera state is a string (`"items"` or `"condition:<slot>"`) so it survives rotation. Condition photos replace all intake-kind photos when the camera returns; item photos are appended. Both share the 40-photo card limit.

> **In Flutter:** the battery slider is a `Slider(divisions: 105)` with a custom `SliderTrackShape`, or a `GestureDetector` with a `CustomPainter`. The date picker is a custom dialog or `CalendarDatePicker` with `selectableDayPredicate`. Format dates with `intl` (`DateFormat('EEE, d MMM yyyy')`).

## What is written to Firestore, in order

`issueJobCard(advisor)` runs only when `jobValid && !isSubmitting`. `advisorId` falls back to `"advisor"` and `advisorName` to the email, then "Service Advisor".

| # | Write | Condition |
|---|---|---|
| 1 | `vehicles/{id}` update: make, model, color, plateNumber, `passwordOrPin` = new security, `updatedAt` | a picked vehicle whose security was edited and changed |
| 2 | `customers/{new}` create: name (trimmed), phone `"+91" + 10 digits`, `technicianId`, `createdAt`, `updatedAt` | no customer was picked |
| 3 | `vehicles/{new}` create: customerId, plateNumber (`"U/R"` or trimmed upper plate), make, model, color, `passwordOrPin` (`"Physical Key"` or PIN), `technicianId`, timestamps | no vehicle was picked |
| 4 | `serviceRecords/{new}` create (fields below) | always |
| 5 | photos handed to the photo repository for background upload | photos exist |

Service record fields:

| Field | Value |
|---|---|
| `vehicleId`, `customerId` | from steps 2 and 3 or the picks |
| `technicianId`, `technicianName` | the advisor |
| `date` | intake date at the current time, `"yyyy-MM-ddTHH:mm:ss"` (local, no zone) |
| `expectedDeliveryDate` | `"yyyy-MM-dd"` |
| `mileage` | 0 if dead or locked, else the odometer |
| `isDeadVehicle`, `isUnknownMileage` | dead flag; locked flag (keep the `is` prefix) |
| `battery` | 0..100 or null |
| `personalItems` | belongings, trimmed, or null |
| `description` | checklist string, one `"[ ] text"` per problem line |
| `remarks` | null |
| `status` | `"pending"` |
| `laborCost`, `partsCost`, `totalCost` | 0.0 |
| `parts` | empty map |
| `createdAt`, `updatedAt` | server timestamp |

On failure the bottom bar shows "Couldn't issue the job card. " plus the error message (or "Check your connection and try again."). See [Data Model](Data-Model) and [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules): the rules allow only listed fields on create.

### Offline behaviour

- Document ids are generated on the client (`collection.doc()`), so the job card has an id even offline.
- Each `set()` waits at most 3 s for the server when online and returns at once when offline; Firestore persistence queues the write.
- Photos are copied into the upload queue and finish later, even after the screen closes. See [Photo Pipeline](Photo-Pipeline).

> **In Flutter:** enable Firestore persistence and do not block on writes when offline: `await ref.set(data).timeout(const Duration(seconds: 3), onTimeout: () {})`. Use `FieldValue.serverTimestamp()` for timestamps.

## Step 6: SUCCESS (job card issued)

A check badge, "Job card issued" and "The job card is saved. Share it with the customer on WhatsApp." A summary card shows customer, vehicle, intake date, estimated delivery and the problem list. If photos were queued: "N photos uploading. They finish on their own."

"Share on WhatsApp" (enabled when there is a phone) opens `https://wa.me/{digits}?text=...` with the intake template, read from settings after sign-in. Default:

```
Hello {customer_name},

We have successfully registered your vehicle *{vehicle_make} {vehicle_model}* [{vehicle_plate}] at our service center.

*Job Details:* {job_description}
*Status:* Pending

We will keep you updated on the progress. Thank you!
```

See [WhatsApp Messages](WhatsApp-Messages) for placeholders and URL building.

> **In Flutter:** `url_launcher`'s `launchUrl(Uri.parse(url), mode: LaunchMode.externalApplication)`.

## Known quirks

- **Switch operator checks the current operator's PIN.** `AdvisorPinScreen` verifies against the `operator` passed to it (the one already on the device), not against the person who wants to take over.
- The "Cancel" button on the PIN step closes intake directly, without the discard prompt. Top-bar back and system back do prompt.
- Vehicle PINs are hinted as "4 to 6 digit" but any 1 to 6 digits pass validation.
- Typing in Make does not clear Model; only tapping a make chip does.
- Returning from the condition camera replaces every intake-kind photo with the returned list.
- The intake vehicle step requires Model, but the vehicle edit sheet ([Vehicles](Vehicles)) does not.
