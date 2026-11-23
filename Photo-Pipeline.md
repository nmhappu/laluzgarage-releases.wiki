# Photo Pipeline

Job card photos must work in a workshop with poor signal, so Android saves each photo to disk first and uploads it later from a background queue that survives app restarts. Every photo is compressed into a full image and a thumbnail, uploaded to the `laluzgarage-photos-mumbai` bucket, and then recorded on the job card as a `photos.<id>` entry. Part, walk-in and profile photos use a simpler direct upload that needs a connection.

Related pages: [Camera and Photo Viewer](Camera-and-Photo-Viewer) · [Data Model](Data-Model#jobphoto-entry-in-photosphotoid) · [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules#storage-rules-summary) · [Walk-ins](Walk-ins)

Android code: `data/photos/`.

---

## Processing (`PhotoProcessor`)

| Output | Long edge | JPEG quality | Typical size |
| --- | --- | --- | --- |
| Full | ≤ 1600 px | 80 | 250–400 KB |
| Thumbnail | ≤ 360 px | 70 | about 25 KB |

Steps:

1. Read the image bounds; fail with "Not an image" if they are zero.
2. Read the EXIF orientation.
3. Decode with a power-of-two sample size so the decoded long edge stays ≥ 1600.
4. Apply the orientation (all 8 EXIF cases, including flips) and scale to ≤ 1600. Never upscale.
5. Write the full JPEG, then scale that upright image to ≤ 360 for the thumbnail.
6. Write **no metadata**: GPS and other EXIF are stripped.
7. Return the upright width and height.

> **In Flutter:** run it in an isolate (`Isolate.run`) with the `image` package:
> ```dart
> var im = img.decodeImage(bytes)!;
> im = img.bakeOrientation(im);
> final full = img.copyResize(im, width: im.width >= im.height ? min(im.width, 1600) : null,
>     height: im.height > im.width ? min(im.height, 1600) : null);
> final fullJpg = img.encodeJpg(full, quality: 80);   // writes no EXIF
> // thumb: copyResize(full, long edge 360), encodeJpg(quality: 70)
> ```
> `flutter_image_compress` (`keepExif: false`, `autoCorrectionAngle: true`) is a faster native alternative.

---

## Storage paths

All paths start with the **database id**, so live and testing photos never mix.

| Use | Path |
| --- | --- |
| Job card photo | `{db}/serviceRecords/{recordId}/{photoId}.jpg` and `{photoId}_thumb.jpg` |
| Part photo | `{db}/parts/{partId}/{id}.jpg` and `{id}_thumb.jpg` |
| Walk-in photo | `{db}/walkIns/{walkInId}/{id}.jpg` and `{id}_thumb.jpg` |
| Profile photo | `{db}/users/{uid}/{id}_thumb.jpg` (thumbnail only) |

Every upload sets `contentType: image/jpeg` and custom metadata `uploadedBy: <uid>`, and must be under 3 MB. Photo ids are UUIDs without dashes (32 hex characters).

### Role claim refresh

Storage rules check the role in the ID token (`claims.roles[db]`). Before each upload the app reads the current claims and, if `roles[db]` is missing, calls `getIdToken(true)`. Errors are ignored.

> **In Flutter:** `final r = await user.getIdTokenResult(); if ((r.claims?['roles'] as Map?)?[db] == null) await user.getIdToken(true);`

---

## Job card photos: the offline queue

```mermaid
flowchart TD
  Cam[Camera / gallery] --> Room{room left on card?<br/>40 − on card − waiting}
  Room -- no --> Err[PhotoLimitException:<br/>'A job card holds at most 40 photos']
  Room -- yes --> Proc[Process to full + thumb]
  Proc --> Store["Save to disk:<br/>{id}.jpg, {id}_thumb.jpg, then {id}.json"]
  Store --> Q[Enqueue upload work<br/>network: CONNECTED]
  Q --> W[PhotoUploadWorker]
  W --> Up[Upload full, then thumb<br/>skip if already in Storage]
  Up --> FS["serviceRecords/{rec}.update<br/>photos.{id} = entry, updatedAt"]
  FS --> Rm[Remove local files]
```

### Local store (`PhotoStore`)

Root: `filesDir/photos/{database}/{recordId}/`

| File | Contents |
| --- | --- |
| `{photoId}.jpg` | full image |
| `{photoId}_thumb.jpg` | thumbnail |
| `{photoId}.json` | metadata: `id, kind, slot, width, height, takenAt, takenBy, takenByName, caption` |

- A photo is **waiting** exactly when its `.json` exists. The JSON is written **last** (via `.tmp` and an atomic rename) and removed **first**.
- If a JSON is unreadable but both JPEGs exist, it is rebuilt as `kind=work`, with size from the JPEG and `takenAt` from the file time.
- `sweep(now, 1 h)` deletes `.tmp` files and JPEGs with no JSON once they are older than an hour, and removes empty folders.

> **In Flutter:** use `path_provider`'s `getApplicationSupportDirectory()`, `File.rename` for the atomic swap, and the same file layout.

### PhotoRepository operations

| Method | Behaviour |
| --- | --- |
| `add(recordId, source, kind, slot?, ...)` | check room, process, save to store, enqueue upload. On any failure, remove the partial files. |
| `addAll(recordId, files, ...)` | background, one after another, deleting each source file; failures are logged and skipped (used after intake) |
| `roomLeft(recordId)` | `max(0, 40 − photos on card (read from cache) − waiting)` |
| `reconcile()` | at app start: sweep, then re-enqueue any waiting photo that has no queued work |
| `waiting(recordId)` | stream of waiting photos with a `failed` flag |
| `retry(recordId, photoId)` | re-enqueue, replacing the old work |
| `setCaption(...)` | waiting: rewrite the JSON; uploaded: `update {photos.<id>.caption, updatedAt}` (wait ≤ 3 s) |
| `discard(recordId, photoId)` | remove from store, then cancel the work |
| `delete(recordId, photo)` | `update {photos.<id>: delete, updatedAt}`, then enqueue cleanup of both files |
| `deleteAllFor(recordId)` | cancel all work for the card, remove the local folder, enqueue cleanup of the Storage folder |

### Upload worker (`PhotoUploadWorker`)

WorkManager job, unique name `photo-upload:{db}/{recordId}/{photoId}`, tags `photo-upload`, `photos:{db}/{recordId}`, `photo:{photoId}`. Needs a network, exponential backoff from 30 s, **max 10 attempts**.

1. Missing input ⇒ fail. Photo no longer waiting (discarded) ⇒ succeed.
2. Unreadable metadata or missing JPEGs ⇒ remove and fail. Blank `takenBy` ⇒ current uid.
3. Refresh the role claim.
4. For full, then thumb: if the file already exists in Storage (a previous partial attempt; uploads are write-once), skip it; else upload. Get the download URL.
5. If the photo was discarded meanwhile, delete the uploaded files and succeed.
6. Write the entry (with the latest caption) to `serviceRecords/{rec}` in **the photo's own database**, opening that database separately if it is not the active one.
7. Remove local files and succeed.

| Error | Result |
| --- | --- |
| Firestore `NOT_FOUND` (card deleted) | remove local copy, delete uploaded files, fail |
| Firestore `PERMISSION_DENIED` (card full, role removed) | delete uploaded files, fail permanently, keep local copy as "failed" |
| Other Firestore error | retry |
| Storage `NOT_AUTHORIZED` | fail permanently |
| Other Storage / IO error | retry |
| 10th attempt | fail |

A photo is shown as **failed** when all its runs have finished and at least one failed. The user can retry or discard it.

> **In Flutter:** `workmanager` (Android) can run the job, but it does not expose an attempt count. Keep an `attempts` counter and a `failed` flag in the `.json` metadata instead. The background isolate must call `Firebase.initializeApp()` and create its own Firestore and Storage instances. An in-app queue driven by `connectivity_plus` is a simpler alternative while the app is open.

### Cleanup

`PhotoCleanupWorker` (unique name `photo-delete:{db}/{rec}/{id}` or `photo-delete:{db}/{rec}`, network required, max 10 attempts):

- Deletes each listed path; "object not found" counts as success.
- For a folder, lists everything under it and deletes each file.
- Storage `NOT_AUTHORIZED` ⇒ fail; other errors retry.

When a job card is deleted, the `cardPhotos*` Cloud Function also deletes its Storage folder, which covers the web app.

---

## Direct uploads (`SinglePhotoRepository`)

Parts, walk-ins and profile photos upload straight away and need a connection. Each upload uses a new UUID name, because download URLs are cached by URL. Temp files go in `cacheDir/single/` and are deleted after.

| Method | Path | Firestore write |
| --- | --- | --- |
| `setPartPhoto(partId, source, previous?)` | `{db}/parts/{partId}/` | `parts/{id}.update {photo, updatedAt}`; on failure delete the new files; then delete the previous files |
| `removePartPhoto(partId, photo)` | | `update {photo: delete, updatedAt}`, delete files |
| `setProfilePhoto(source, previousUrl?)` | `{db}/users/{uid}/` (thumb only) | `users/{uid}.update {photoURL, updatedAt}`; deletes the previous file only if it is in the same folder. Email accounts only. |
| `uploadWalkInPhotos(walkInId, sources)` | `{db}/walkIns/{walkInId}/` | none (the walk-in save writes them); all or nothing |
| `deleteWalkInPhotos(photos)` | | delete files |

`uploadPair` uploads the thumbnail first, then the full image; if the full upload fails it deletes the thumbnail. A Storage path is recovered from a download URL by taking the text after `/o/` and before `?`, URL-decoded.

---

## Limits

| Limit | Value |
| --- | --- |
| Photos per job card | 40 (local waiting photos count too) |
| Caption | 200 characters |
| Walk-in photos | 1–6 |
| Upload size | under 3 MB |
| File name | `^[a-zA-Z0-9_-]{1,64}\.jpg$` |
| Upload / cleanup attempts | 10 |
| Orphan file age before sweep | 1 hour |
| Uploader may delete own job photo | within 1 hour |
