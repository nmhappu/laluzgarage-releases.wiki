# Vehicles

The Vehicles screens list every vehicle on file with its owner, service count and last visit, and open a detail page with the full service history. On Android the list lives under **Settings › Vehicles** (the web app has a Vehicles tab). From the detail page staff can call or message the owner, share a summary image, edit the vehicle or delete it.

Android source: `ui/vehicles/` (`VehiclesScreen.kt`, `VehiclesPresentation.kt`, `VehiclesViewModel.kt`, `VehicleDetailScreen.kt`). Web: `src/screens/vehicles/`.

## Data

```
vehicles/{id}: customerId, plateNumber (trim + UPPER, or "U/R"), make, model, color,
               passwordOrPin ("Physical Key", a PIN, or ""), technicianId, createdAt, updatedAt
```

Vehicles are created by [Intake](Intake). History comes from `serviceRecords` with the same `vehicleId`. See [Data Model](Data-Model).

| Helper | Result |
|---|---|
| `formatPlate("kl07cb4521")` | "KL 07 CB 4521"; empty gives "NO PLATE" |
| `modelWithColor()` | "Honda Activa 6G · Pearl White" (or "Vehicle") |
| `security()` | blank → Unknown; "Physical Key" or "key" (any case) → PhysicalKey; else Pin |
| `displayName()` | owner name, or "Walk-in customer" |

## Vehicle list

Built once per data snapshot:

| Card field | Source |
|---|---|
| Plate | `formatPlate` |
| Description | `modelWithColor` |
| Owner | owner display name |
| Services | number of records for the vehicle |
| Last service | "Today, 12 Oct", "Yesterday, 12 Oct", "Mon, 12 Oct", or "No services yet" |
| Cover | newest intake photo in the `front` slot, else newest intake photo |
| Status chip | status of the newest job (by date, then `createdAt`) |

**Sort:** last service newest first (no service last), then plate.

**Search** ("Search plate, vehicle, owner or phone"):

```kotlin
needle  = query.trim().lowercase(); compact = needle without spaces
match   = plateKey.contains(compact)                       // plate, lower case, no spaces
       || "$make $model $ownerName".lowercase().contains(needle)
       || ownerPhone.withoutSpaces().contains(compact)
```

Summary: "{total} vehicles on file". Empty: "No vehicles match your search." or "No vehicles on file yet." Skeleton rows while loading.

**Layout:** phone uses a single column of cards; tablet uses an adaptive grid (cards at least 280 dp wide). Each card shows the cover, plate, description, status chip and service count, then a divider and "Owner" / "Last service".

> **In Flutter:** `ListView.builder` on phone and `SliverGrid` with `SliverGridDelegateWithMaxCrossAxisExtent` on tablet. Date labels use `intl` (`DateFormat('EEE, d MMM')`).

## Vehicle detail

Opens as an app layer (or tablet side sheet) from the list, from job cards and elsewhere. Top bar "Vehicle" with "Back to vehicles" and a share button ("Share vehicle").

| Section | Content |
|---|---|
| Header | 16:9 cover, large plate, Make, Model, Colour, Security (PIN badge, "Physical key" or "Not recorded") |
| Owner card | owner name and phone with call (`tel:`) and WhatsApp (`wa.me`) buttons; "Total maintenance value" (sum of `totalCost`) and "Recorded jobs" |
| Job list card | for Job Lists users (admins, technicians); see [Job Lists](Job-Lists) |
| Service history | "Service history · N jobs", newest first, or "No jobs recorded for this vehicle yet." |
| Bottom bar | "Delete vehicle" / "Edit vehicle" |

Thumbnails of the newest 5 jobs' photos are precached in the background.

### History rows

Tapping a row opens the job card with a container transform (key `"job:{id}"`). See [Services and Job Cards](Services-and-Job-Cards).

| Part | Content |
|---|---|
| Date and status | weekday date and a status chip |
| Bill | "Billed ₹…" / "Estimate ₹…" when `totalCost > 0`; otherwise "No bill" (delivered) or "Not billed" |
| Notes | "Complaint and repair notes": checklist texts, or "No notes recorded" |
| Figures | Odometer ("Dead vehicle", "Unknown", or completion mileage else intake mileage in km), Labour, Parts |
| Parts used | "{name} × {qty}" lines, or "No parts used" |

## Share image

The share button captures the region from the plate down to the owner and summary card as a PNG, saves it as `vehicle-{plate letters and digits}.png` in `cache/shared` (folder cleared first), and opens the share sheet titled "Share vehicle".

> **In Flutter:** wrap the region in a `RepaintBoundary` with a `GlobalKey`, call `boundary.toImage(pixelRatio: ...)`, encode PNG bytes, write them to `getTemporaryDirectory()`, then `Share.shareXFiles([XFile(path, mimeType: 'image/png')])` from `share_plus`. The `screenshot` package wraps the same steps.

## Edit sheet

A bottom sheet titled "Edit vehicle":

| Field | Placeholder | Rules |
|---|---|---|
| Make | "e.g. Honda" | required |
| Model | "e.g. Activa 6G" | optional |
| Plate number | "MH12AB1234" | spaces removed, upper case, required |
| Colour | "e.g. Pearl White" | |
| Security | "4 to 6 digit PIN" | up to 6 digits; "Physical key" chip toggles and clears the PIN |

`valid = make.isNotBlank() && plate.isNotBlank() && (physicalKey || pin.isNotBlank())`.

"Save vehicle" updates `make`, `model`, `color` (trimmed), `plateNumber` (trimmed upper), `passwordOrPin` ("Physical Key" or the PIN) and `updatedAt`. Snackbar "Vehicle saved" or "Couldn't save the vehicle. ...".

## Delete

"Delete vehicle?" — "{plate} is removed from the vehicle list. Its job cards stay in Services." Then `vehicles/{id}.delete()` and the snackbar "Vehicle deleted" or "Couldn't delete the vehicle. ...". Job cards are not deleted.

## Known quirks

- The edit sheet opens with "Physical key" on when the saved security is blank (Unknown counts as a key), so saving without changes writes "Physical Key".
- Model is optional in the edit sheet but required in [Intake](Intake).
- Deleting a vehicle leaves its job cards pointing at a missing vehicle.
