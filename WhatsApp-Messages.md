# WhatsApp Messages

The app talks to customers through WhatsApp: an intake message when a vehicle arrives and a delivery message when the job is done, usually with the bill PDF attached. Messages are built from editable templates with `{placeholders}`, then sent by opening WhatsApp itself; the app has no WhatsApp API or server.

Android source: `ui/common/WhatsAppMessages.kt` (building and sending), `data/model/WhatsAppTemplates.kt` (defaults). Web twin: `src/core/whatsapp.ts`.

Related pages: [Billing and Bills](Billing-and-Bills), [Services and Job Cards](Services-and-Job-Cards), [Intake](Intake), [Settings](Settings).

---

## Templates

Stored in Firestore at `settings/whatsapp`:

| Field | Used for | Fallback |
|---|---|---|
| `intakeTemplate` | Message after [Intake](Intake) | `DEFAULT_INTAKE_TEMPLATE` |
| `deliveryTemplate` | Bill and delivery photos from the job card | `DEFAULT_DELIVERY_TEMPLATE` |

A missing or blank value uses the default. The job card loads the delivery template after each sign-in. Admins edit templates in [Settings](Settings).

The default delivery template, in short: a bold "Service Completed - LaluZ Garage" title, a greeting, the vehicle and plate, job details, the parts list, labour, final amount and a thank-you. The default intake template greets the customer, confirms registration of the vehicle, lists job details and says "*Status:* Pending". The exact text is in `WhatsAppTemplates.kt`; copy it verbatim. `*text*` is WhatsApp bold.

---

## Placeholders

`formatDeliveryMessage(template, record, vehicle, customerName)` does a plain replace-all of each placeholder:

| Placeholder | Value |
|---|---|
| `{customer_name}` | Each word capitalized ("ravi KUMAR" becomes "Ravi Kumar"); empty gives "Customer". |
| `{vehicle_title}` | `"make model"` trimmed, or "Vehicle". |
| `{vehicle_make}`, `{vehicle_model}` | Raw values, or empty. |
| `{vehicle_plate}` | Plate uppercased **as typed** (not spaced like `formatPlate`), or "No Plate". |
| `{job_description}` | Task texts joined by newlines, without `[x]` markers, or "Service Maintenance". |
| `{parts_list}` | One line per part (see below), or "• General Inspection & Maintenance". |
| `{labor_cost}` | `formatInr(laborCost)`, two decimals, e.g. "₹600.00". |
| `{total_cost}` | `formatInr(totalCost)` from the record. |

Parts list lines:

```
1. Brake pads (x2) - ₹1,500.00 (₹200.00 off)
2. Engine oil (x1) - ₹450.00
```

A discounted line shows its total after discount with the discount in brackets; an undiscounted line shows its gross. After replacing, if `finalRemarks` (the job card's Notes) is not blank, `"\n\n*Remarks:* {notes}"` is appended.

`formatIntakeMessage(...)` fills `{customer_name}`, `{vehicle_make}`, `{vehicle_model}`, `{vehicle_plate}` and `{job_description}` with the same rules.

Money in messages keeps 2 decimals (`formatInr`), unlike the bill which uses whole rupees.

---

## Phone numbers and links

```dart
String whatsAppDigits(String phone) {
  final d = phone.replaceAll(RegExp(r'\D'), '');
  return d.length == 10 ? '91$d' : d;
}
// "https://wa.me/$digits" or "https://wa.me/$digits?text=${Uri.encodeComponent(text.trim())}"
// no digits → no link
```

The customer card's WhatsApp button opens `wa.me/{digits}` with no text.

---

## How messages are sent

| Message | Trigger | How |
|---|---|---|
| Intake | After saving an intake | The filled intake template, sent from the intake flow. See [Intake](Intake). |
| Bill | "Send bill on WhatsApp", then pick the business | PDF attached straight into the customer's chat (below). |
| Delivery photos | "Send with N delivery photos" on the job card | Downloads the photos and opens the system share sheet with the delivery message as the caption. The user picks WhatsApp and the chat. |

### The bill: PDF straight into the chat (Android quirk)

1. Build the text with `formatDeliveryMessage`.
2. Write the bill PDF to `cache/shared/{billFileName}` (see [Billing and Bills](Billing-and-Bills)).
3. For each installed app among `com.whatsapp` and `com.whatsapp.w4b` (WhatsApp Business), build an `ACTION_SEND` intent:
   - type `application/pdf`, `EXTRA_STREAM` = a FileProvider URI, `EXTRA_TEXT` = the message;
   - the **undocumented extra** `jid = "{digits}@s.whatsapp.net"`, which makes WhatsApp open that customer's chat directly instead of its contact picker.
4. If both apps are installed, show a chooser titled "Send the bill with".
5. If the PDF failed or neither app is installed, open the `wa.me` link with the text only. When the PDF failed, the snackbar says "Couldn't make the bill PDF. Sent the message alone."

The `jid` extra is not a public API. WhatsApp could drop it at any time, and then the user would simply land on the contact picker.

> **In Flutter:** generate the PDF bytes with `printing` / `pdf`, write them with `path_provider`, and expose the file through a FileProvider. For the targeted intent with `jid`, use a small platform channel in `MainActivity.kt` (or `android_intent_plus` if it can pass a content URI with read permission). Fall back to `share_plus` (`Share.shareXFiles([XFile(path)], text: message)`) when the targeted intent is not possible, and to `url_launcher` with the `wa.me` link when there is no PDF. Delivery photos use `share_plus` directly. On iOS (if ever) only the share sheet and `wa.me` work.

---

## Known quirks

- `{total_cost}` reads the stored `totalCost`, while the bill computes its total from the lines. They agree unless the stored value drifted.
- `{vehicle_plate}` is the raw uppercase plate, not the spaced `formatPlate` version.
- The default intake template hard-codes "*Status:* Pending".
- The bill PDF route relies on the undocumented `jid` intent extra.
- Delivery photos go through the generic share sheet, so the user must pick WhatsApp and the chat by hand ("Opens the share sheet: pick WhatsApp, then the customer's chat.").
