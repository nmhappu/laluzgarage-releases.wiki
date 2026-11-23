# Camera and Photo Viewer

The in-app camera takes job card, walk-in, belongings and part photos, either as a guided shot list (intake condition photos) or as free shooting. The photo viewer shows those photos full screen with swiping, zoom, captions, sharing and deletion. This page covers the screens; the processing, upload queue and Storage layout are on [Photo Pipeline](Photo-Pipeline).

Android source: `ui/photos/` (`CaptureScreen.kt`, `CaptureControls.kt`, `CaptureViewfinder.kt`, `CameraSession.kt`, `CameraPermission.kt`, `CaptureFiles.kt`, `ShotList.kt`, `GalleryPolicy.kt`, `PhotoViewer.kt`, `PhotoTransform.kt`, `PhotoShare.kt`, `PhotoPrecache.kt`, `JobPhotos.kt`). Web: `src/ui/PhotoViewer.tsx`, `src/core/photos.ts`.

## Key constants

| Constant | Value |
|---|---|
| `MAX_PHOTOS_PER_CARD` | 40 |
| `MAX_CAPTION_LENGTH` | 200 |
| Photo kinds | `intake`, `work`, `delivery`, `items` (also `part`, `walkIn` for capture titles) |
| Slots, in order | `front`, `rear`, `left`, `right`, `dashboard`, `damage` |

| Labels | Values |
|---|---|
| Slot label | Front, Rear, Left side, Right side, Dashboard, Damage |
| Kind label | Intake, Delivery, Personal items, Work |
| Capture title | guided "Condition photos"; `part` "Part photo"; `walkIn` "Walk-in photos"; `delivery` "Delivery photos"; `items` "Personal items"; else "Work photos" |

Slot hints shown on the viewfinder:

| Slot | Hint |
|---|---|
| Front / Rear | "The whole front (rear), number plate readable." |
| Left / Right | "Step back until the whole side fits inside the corners." |
| Dashboard | "Odometer and warning lights, ignition on." |
| Damage | "Close up on each scratch or dent. Take as many as needed." |

## Shot list logic

`ShotList` is the camera session model. It is a pure data class, so port it exactly and unit test it.

- **Guided** (`ShotList.intake(limit)`): walks the five fixed slots then `damage`. Each fixed slot holds one photo; `damage` holds any number.
- **Free** (`ShotList.free(kind, limit)`): no slots, just a list up to `limit`.

```kotlin
data class Shot(val file: File, val kind: String, val slot: String? = null)

isFull     = shots.size >= limit
isComplete = guided && every fixed slot (front..dashboard) has a shot
step       = intakeOrder.indexOf(current) + 1              // badge "4 of 6"

add(file):                                 // returns (newList, replacedOrRejected)
  slot = current
  old  = if (slot != "damage") shotFor(slot) else null
  if (old == null && isFull) return (this, Shot(file))     // rejected: caller deletes the file
  replace old in place (a retake) or append
  current = nextSlotAfter(slot)

nextSlotAfter(slot):
  free -> null; damage -> damage
  else rotate the fixed slots starting after `slot`; first missing one; else damage

resume(earlier) = copy(shots = earlier, current = first missing fixed slot ?: "damage")
select(slot)    = guided && slot in order ? copy(current = slot) : this
remove(shot)    = drop it; a removed fixed-slot shot makes that slot current again
```

A retake never counts against the limit, because it replaces a photo. The list is saved across rotation as `[kind, guided, limit, current, ["slot|path", ...]]`, dropping files that no longer exist.

## Capture session

The camera is a full-screen, always-dark dialog drawn edge to edge, which a tap outside cannot dismiss.

| Moment | What happens |
|---|---|
| Open | `CaptureFiles.sweep(keep = initial)` deletes capture files older than 24 h, except photos from an earlier session |
| Retake / Remove | the old file goes into `dropped` (deleted only on Done) |
| Close (X or back) | no new shots: close. Otherwise confirm "Discard the new photo?" / "Discard {n} new photos?" — "Photos you took before stay. Tap Done instead to keep them all." with "Discard" / "Keep" |
| Discard | deletes new shots and dropped files that were not there at open |
| Done | deletes dropped files; returns the shots (or cancels if there are none) |

Captures are JPEGs in `cacheDir/capture/{uuid}.jpg` until the photo repository makes its own resized copies.

## Capture controls

| Area | Portrait | Landscape |
|---|---|---|
| Header (64 dp) | "Close camera", title, flash button | same |
| Slot chips (guided) | scrolling row under the header | wrapped, in a 340 dp side column |
| Viewfinder | fills the middle | fills the left |
| Tray | 48 dp thumbnails | in the side column |
| Controls | gallery, shutter, "Done" | bottom of the side column |

- **Flash** cycles auto, on, off ("Flash: auto" etc.).
- **Slot chips:** "Front", "Rear", "Left", "Right", "Dashboard", "Damage"; the current chip is filled, done chips get a check. Tap to jump to a slot.
- **Tray:** tap a thumbnail to select it (and, for a guided fixed slot, make that slot current so the next shot retakes it). With a photo selected a "Remove" button appears; otherwise the hint is "Tap a photo to retake it" (guided) or "N photos" (free).
- **Shutter:** 80 dp ring and disc, dimmed when it cannot shoot, spinner while busy. A white flash fades from 0.6 to 0 over 220 ms. A failed capture shows "The photo didn't save. Try again." for 3 s.
- **Gallery** (admins only, see below): single picker when one photo is left, multi picker otherwise; "This job card is full." when no room is left. Non-admins get an empty 56 dp box so the shutter stays centred.

```kotlin
retaking  = guided && current != "damage" && shotFor(current) != null
canShoot  = permissionGranted && previewRunning && !busy && (!isFull || retaking)
remaining = max(0, limit - shots.size)
```

Photos come out the right way up even though the UI does not rotate: an orientation listener sets the capture rotation (45–135° → 270, 135–225° → 180, 225–315° → 90, else 0).

### Viewfinder

- A 28 dp rounded 4:3 box (3:4 in portrait); the preview is crop-scaled so what is inside the corners is what is saved. Back camera, about 1920 x 1440.
- Overlays: four corner guides, a slot badge ("{step} of 6", or for damage "Optional" / "{n} taken"), the slot label and hint at the bottom, a zoom badge ("1.8×") above 1.05×, and error toasts.
- **Tap** to focus and meter (cancels after 3 s) with a white focus ring. **Pinch** to zoom within the camera's range.

> **In Flutter:** the `camera` package: `CameraController` (`ResolutionPreset.veryHigh`), preview in `AspectRatio(3 / 4)` + `FittedBox(fit: BoxFit.cover)` + `ClipRRect`, `setFocusPoint`, `setExposurePoint`, `setZoomLevel` clamped to `getMinZoomLevel()`/`getMaxZoomLevel()`, `setFlashMode`. Paint the corner guides with a `CustomPainter`. Use `sensors_plus` if the plugin's orientation handling is not enough.

## Permissions

| State | Panel title | Body | Button |
|---|---|---|---|
| Not yet granted | "Allow the camera" | "LaluZ Garage takes job card photos here. Nothing is saved to your gallery." | "Allow" |
| Permanently denied | "Camera access is off" | "Turn on Camera for LaluZ Garage in Settings, or add photos from the gallery." | "Open settings" |
| Camera busy | "Camera unavailable" | "Another app may be using it. You can still add photos from the gallery." | none |

The permission is requested once automatically on open and checked again when the app resumes (for example, coming back from Settings).

> **In Flutter:** `permission_handler`: `Permission.camera.request()`, `isPermanentlyDenied`, `openAppSettings()`. Re-check in `didChangeAppLifecycleState` via `WidgetsBindingObserver`.

## Gallery policy

Only admins may add photos from the device gallery (camera screen, "Add photos" sheet, part photo). Everyone else must use the camera. This is a UI rule, not a security rule; see [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

Picked images are copied into the capture folder at once; a copy that fails is skipped.

> **In Flutter:** provide a `galleryAllowed` bool through an `InheritedWidget` or provider. Use `image_picker` (`pickImage`, `pickMultiImage(limit: remaining)`).

## Photo viewer

Input is a list of `ViewerPhoto(key, image (URL or file), thumb, kindLabel, label, caption, byline, status, canDelete, canCaption)` and a start key. An empty list closes the viewer.

| Area | Content |
|---|---|
| Top bar | "Close photo", "{i} of {n}", "Share photo" (spinner while preparing), "Delete photo" when allowed |
| Pager | one zoomable image per photo |
| Details | chips for kind, slot and status ("Uploading", "Didn't upload", "Adds when issued"); caption; "+ Add caption" / "Edit caption"; byline such as "Hari · Thu, 29 Oct" |
| Strip | 40 dp thumbnails; the current one has a primary border and stays centred; tap to jump |

A thumbnail shows with a spinner while the full image loads; a failed load shows "Photo not available".

### Gestures

| Gesture | Behaviour |
|---|---|
| Swipe sideways | next or previous photo |
| Pinch | zoom 1× to 5×; one-finger pan only when zoomed, clamped to the image edges |
| Double-tap | toggle 1× and 2.5× around the tapped point, with a spring |
| Drag up or down (not zoomed) | photo follows and shrinks to 0.9, chrome and backdrop fade; closes past 30 % of half the height (haptic tick) or on a fling over 1200 dp/s, else springs back |
| Predictive back (Android 14+) | photo shrinks and follows the back gesture |

The keep-the-point-under-the-finger maths for double-tap:

```kotlin
offset = clamp((focus - centre) * (1 - s / from) + fromOffset * (s / from))
```

**Open and close motion:** the photo flies from the tapped tile (its bounds, crop and 12 dp corners) to its fitted place over 450 ms, the black backdrop fades in, and the chrome fades in after 150 ms. On close it returns to the tile of the photo now showing. The source tile is hidden while the viewer shows it. See [Motion and Transitions](Motion-and-Transitions).

> **In Flutter:** `extended_image` is the closest match (zoom, double-tap animation and slide-to-dismiss built in). Alternatively `photo_view`'s `PhotoViewGallery.builder` with `heroAttributes`, plus `dismissible_page` or a custom `GestureDetector` for drag-to-dismiss. Use `Hero` with a `flightShuttleBuilder` in a `PageRouteBuilder(opaque: false)` for the tile transform, `cached_network_image` for URLs and `Image.file` for local files.

## Captions

The caption dialog has the title "Caption", a multiline field ("e.g. Scratch on the left panel"), a "{len} / 200" counter and "Cancel" / "Save". The saved text is trimmed and cut to 200 characters; empty removes the caption.

Captions can be edited when `canCaption` is true: admins and technicians for saved photos, anyone for photos still waiting to upload. A waiting photo's caption is written into its local JSON; a saved photo's goes to `photos.{id}.caption` (see [Photo Pipeline](Photo-Pipeline)).

## Deletion

"Delete this photo?" with "Delete" / "Keep". The body depends on the status:

| Status | Body |
|---|---|
| Saved | "It's removed from the job card for everyone. This can't be undone." |
| Not added yet (intake) | "It won't be added to the job card." |
| Uploading or failed | "It hasn't uploaded yet and won't be added to the job card." |

After deleting, the viewer stays on the next photo (or the previous one at the end). A saved photo is removed with `update({"photos.{id}": delete})` and its Storage files are cleaned up in the background; a waiting photo is discarded locally. Admins and technicians can delete saved photos.

## Sharing

`sharePhotos(images, text, title)` writes each image to `cacheDir/shared/photo-{key}.jpg` (local files are copied; URLs are downloaded and re-encoded as JPEG q90) and opens the share sheet. One photo uses a single send, several a multi send; the optional text becomes the WhatsApp caption. The viewer shares with no text and the title "Share photo".

> **In Flutter:** `DefaultCacheManager().getSingleFile(url)` from `flutter_cache_manager`, then `Share.shareXFiles([...XFile(path, mimeType: 'image/jpeg')], text: text)` from `share_plus`.

## Where the camera is used

| Caller | Mode | Limit |
|---|---|---|
| [Intake](Intake) condition photos | guided, resumes earlier shots | 40 − belongings photos |
| Intake belongings | free, kind `items` | 40 − all intake photos |
| Job card "Add photos" ([Services and Job Cards](Services-and-Job-Cards)) | free, Work / Delivery / Personal items | room left on the card |
| [Walk-ins](Walk-ins) | free, kind `walkIn` | |
| Part photo ([Inventory](Inventory)) | free, kind `part` | 1 |

## Known quirks

- The gallery restriction is UI only; storage rules do not know whether a photo came from the camera or the gallery.
- A part photo uploads at once and needs a connection, while job card photos queue offline.
- Returning from the intake condition camera replaces every intake-kind photo with the returned list.
