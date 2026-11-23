# Team Management

Team Management is the admin screen where new users are approved and existing members get their role, name, intake PIN and skill tags. There is no approval function: the admin client writes the role straight to `users/{uid}`, and a Cloud Function mirrors that role into the user's auth custom claims. Roles are resolved the same way on both clients and in `firestore.rules`.

Source: `ui/settings/` (team screens) and `data/repository/SettingsRepository.kt`. Related: [Auth, Roles and App Gates](Auth-Roles-and-App-Gates), [Settings](Settings).

## Data

`SettingsRepository.usersStream()` combines two live listeners:

| Listener | Notes |
| :--- | :--- |
| `users` (all docs) | Sorted by `name.lowercase()` |
| `userPins` (all docs) | Admins only; errors ignored |

Each user's `pin` comes from `userPins/{uid}.pin` when present, else the legacy `users.pin` field.

Reading a user is forgiving: name is `name` ?? `displayName` ?? ""; role is `role` ?? `userRole` ?? `roleName`; `pin` may be a number or a string; `tags` may be a list or a single string; `status` defaults to "offline".

## Roles

`effectiveRole` is resolved in this order (same as `src/types.ts` and `firestore.rules`):

1. The `role` string, with synonyms: admin/owner/manager are ADMIN; technician/tech/mechanic are TECHNICIAN; assistant/helper/trainee are ASSISTANT.
2. Otherwise the legacy `tags` (trimmed, lowercased), with the same synonyms.
3. Otherwise null: "awaiting a role", which shows the pending approval screen.

| Role | Description on the form |
| :--- | :--- |
| Admin | Full access, deletion rights and role management. |
| Technician | Full operations and parts intake. Cannot delete records or parts. |
| Assistant | Service intake access. Read-only dashboard and records. |

**Skill tags** are the user's tags minus the role tags (`admin, owner, manager, tech, technician, mechanic, assistant, helper, trainee`). The editor's tag list is device-local custom tags (key `workshop_custom_tags`, default `["tech"]`) plus every user's skill tags. Android has no tag-management screen; the empty text points to "Settings › Tags", which exists only on the web.

## Approving a user

Approving is just opening a pending user and picking a role, then saving.

```mermaid
sequenceDiagram
  participant Admin as Admin app
  participant FS as Firestore users/{uid}
  participant Fn as roleClaimsLive / roleClaimsTesting
  participant Auth as Firebase Auth
  Admin->>FS: set {role, ...} (merge)
  FS-->>Fn: onWrite trigger
  Fn->>Auth: setCustomUserClaims {roles: {"laluzgarage-live": "admin"}}
  Note over Auth: storage.rules and storageUsage read the claim
```

The claim is keyed by database id, so a user can be admin on testing and technician on live. Firestore rules read the role from `users/{uid}` directly; the claim is for Storage rules and functions. The Flutter app does nothing for claims. See [Cloud Functions and Security Rules](Cloud-Functions-and-Security-Rules).

## Team list screen

- Summary: `"{n} member(s)"` plus `" · {k} awaiting a role"` when any.
- One row per user: avatar (initials, photo on top), name (or the email's local part), email, a key icon when a PIN is set, and a shield icon: warning-filled when no role, error color for Admin, tertiary otherwise.
- Tap opens Edit member.

## Edit member screen

Fields: role (ChoiceGroup), "Full name", "Email address", "Advisor PIN" (4 digits, obscured, eye toggle), and skill tag filter chips. The bottom bar has "Delete member" and "Save changes".

- "Save changes" is enabled only when the form is dirty (role, name, email, PIN or tags differ from the original).
- "Delete member" is disabled when editing yourself; the rules forbid deleting your own account.

### Validation

| Condition | Message |
| :--- | :--- |
| Email blank | Email address is required. |
| PIN set and not 4 digits | Security PIN must be exactly 4 digits. |

### Save

1. `cleanEmail = email.trim().lowercase()`; name falls back to the email's local part.
2. Tags = selected skill tags (sorted) minus role tags, then the legacy role tag is appended: ADMIN "admin", TECHNICIAN "tech", ASSISTANT "assistant".
3. PIN: empty deletes `userPins/{id}`; otherwise `set({pin, updatedAt: serverTimestamp})`. If that fails with PERMISSION_DENIED (old rules), the PIN stays on the user doc instead.
4. Write the user:

```dart
users.doc(id).set({
  'name': finalName,
  'email': cleanEmail,
  'role': role?.value,              // 'admin' | 'technician' | 'assistant' | null
  'pin': (pinInUserPins || pin.isEmpty) ? FieldValue.delete() : pin,
  'tags': tags,
  'updatedAt': FieldValue.serverTimestamp(),
}, SetOptions(merge: true));
```

Success: "Member saved", back to the list. Failure: "Couldn't save the member. {message}".

### Delete

Dialog "Delete advisor?", then delete `userPins/{id}` (errors ignored) and `users/{id}`. The Firebase Auth account is **not** deleted. Success: `Advisor "{name}" deleted`.

## Intake PINs

PINs live in `userPins/{uid}` (admins read; see [Data Model](Data-Model)). They are asked when an advisor issues a job card during [Intake](Intake). The [Activity Log](Activity-Log) never shows PIN values, only "set", "changed" or "removed".

> **In Flutter:** combine the two snapshot streams with `rxdart`'s `CombineLatestStream` (or a Riverpod provider that watches both). Keep `effectiveRole` as a pure Dart function with unit tests. Use `TextField(keyboardType: TextInputType.number, obscureText: true, inputFormatters: [FilteringTextInputFormatter.digitsOnly, LengthLimitingTextInputFormatter(4)])` for the PIN and `FilterChip` in a `Wrap` for tags.
