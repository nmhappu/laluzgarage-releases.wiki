# Billing and Bills

Every job card carries its own bill: parts with optional per-line discounts plus a labour charge. From the job card's Bill section the user prints the bill or sends it as a PDF on WhatsApp, choosing each time whether it is headed **Prince Traders** or **LaluZ Garage**. The bill is a plain bill, not a GST tax invoice.

Android source: `ui/services/JobCardBill.kt` (the Bill section), `BillPrint.kt` (bill data and HTML), `BillPdf.kt` (PDF file). Web twin: `src/core/bill.ts`, which produces the identical HTML and CSS.

Related pages: [Services and Job Cards](Services-and-Job-Cards), [WhatsApp Messages](WhatsApp-Messages), [Data Model](Data-Model), [Walk-ins](Walk-ins).

---

## The maths

Each part line:

```
gross           = quantity × unitPrice
discountApplied = clamp(discount, 0, gross)
total           = gross − discountApplied
```

The bill:

```
partsGross = Σ line.gross
discount   = Σ line.discountApplied
total      = partsGross − discount + laborCost
```

The stored fields follow the domain rule `totalCost = laborCost + partsCost`, where `partsCost` is the sum of line totals (after discount). See [Data Model](Data-Model).

### Worked example

| Line | Qty | Rate | Gross | Discount | Amount |
|---|---|---|---|---|---|
| Brake pads | 2 | ₹850 | ₹1,700 | ₹200 | ₹1,500 |
| Engine oil | 1 | ₹450 | ₹450 | — | ₹450 |
| Labour charge | | | | | ₹600 |

```
partsGross = 1,700 + 450        = ₹2,150
discount   = 200                = ₹200
partsCost  = 2,150 − 200        = ₹1,950   (stored)
total      = 2,150 − 200 + 600  = ₹2,550   (stored as totalCost)
words      = "Rupees Two Thousand Five Hundred Fifty Only"
```

The Bill section shows "Parts ₹2,150", "Discount − ₹200", "Labour ₹600", "Total ₹2,550" with "Saves ₹200" under it.

---

## Discounts

- Discounts are **per part line, in whole rupees**. Input is digits only, at most 7.
- A discount is truncated to a whole number and clamped to `[0, gross]`. Lowering the quantity re-clamps it.
- On the job card each line has a "Discount" button. Tapping it opens a small "− ₹" field; the ✕ beside it removes the discount.
- Labour has no discount. [Walk-ins](Walk-ins) have no discounts at all.

---

## Amount in words

`rupeesInWords(amount)` uses the Indian system (crore, lakh, thousand):

```dart
// n = round(max(amount, 0)); 0 → "Rupees Zero Only"
// crore = n ~/ 10000000; lakh = (n % 10000000) ~/ 100000;
// thousand = (n % 100000) ~/ 1000; rest = n % 1000
// each part spelled with belowHundred / belowThousand, empty parts dropped
// 125400 → "Rupees One Lakh Twenty Five Thousand Four Hundred Only"
```

Note there is no "and" between hundreds and tens ("Five Hundred Fifty"). Unit-test it against the Kotlin outputs.

---

## The Bill section on the job card

| Part | Behaviour |
|---|---|
| Part lines | Name, struck-through gross if discounted, line total; `"2 × ₹850"` and the Discount control. |
| Totals box | Parts, Discount (if any), Labour field ("₹", digits only, max 7), Total in large type. |
| Print bill | Enabled when the total is above 0. |
| Send bill on WhatsApp | Enabled when the total is above 0, the customer has a phone, and no send is running. |
| Business chooser | Tapping either button swaps both for "Print the bill from" / "Send the bill from" with **Prince Traders**, **LaluZ Garage** and Cancel. |
| Hints | "Add parts or a labour charge to send a bill." or "This customer has no phone number." |
| Delivery photos | "Send with the delivery photo" / "Send with N delivery photos" shares the photos with the delivery message. See [WhatsApp Messages](WhatsApp-Messages). |

---

## Prince Traders or LaluZ Garage

| Choice | Name on bill | Logo colours |
|---|---|---|
| Prince Traders | PRINCE TRADERS | blue `#0258a1` and green `#03c754` bolt |
| LaluZ Garage | LALUZ GARAGE | navy `#121259` and green `#4caf1a` |

Only three things change between them: the `<h1>` name, the "For {NAME}" signature line and the logo. Both share one address block (Cherthala, Alappuzha). **The choice is never remembered**; the user picks every time.

The logo SVGs are in `BillPrint.kt` (and `public/princetraders-logo-clean.svg`, `public/laluzgarage-logo-print.svg` on the web). The analysis doc reproduces them in Appendix A.

---

## Bill layout

Built by `billHtml(bill, company)` in `BillPrint.kt` from a `Bill` made by `billOf(record, vehicle, customer, today)`.

| Field | Source |
|---|---|
| Bill number | First 8 characters of the record id, uppercased. |
| Date | Delivered date, or today, as `"d MMM yyyy"`. |
| Odometer in / out | Shown only when the vehicle is readable and the value is above 0. |
| Work done | The non-empty lines of `workDone`. |

Top to bottom:

1. **Head**: logo, business name and address on the left; "BILL", "No." and "Date" on the right; a heavy rule under it.
2. **Parties**: Customer (name, phone) and Vehicle (plate · model, odometer in and out).
3. **Work done**: bulleted list, only if any.
4. **Table**: `# | Item | Qty | Rate | [Discount] | Amount`. The Discount column appears only if some line has one. Labour is the last numbered row. With no rows: "No parts or labour on this job card."
5. **Sum box**: Parts, Discount, Labour, Total.
6. **Amount in words**, right-aligned.
7. **Signature row**: "Customer signature" and "For {NAME}".
8. **Thanks**: "Thank you for choosing us, See you again soon!"

Money uses whole rupees (`₹12,780`). All text is HTML-escaped. The CSS is laid out for A4 with a compact `@media (max-width:160mm)` variant for A5; `@page { margin: 0 }` stops the print dialog adding its own header and footer. The full HTML builder and CSS are in `compose-app/app/src/main/java/dev/appu/laluzgarage/ui/services/BillPrint.kt` (Appendices B and C of the analysis doc).

---

## Print and PDF

| Action | Android today |
|---|---|
| Print | `printHtml(billHtml(...), jobName = "Bill {number} {plate}")` lays the HTML out in an off-screen WebView and opens the Android print dialog. |
| PDF | `writeBillPdf` renders the same HTML to an A4 PDF (300 dpi, no margins, 15 s timeout) in `cache/shared/`. |
| File name | `"Bill {number} {plate}.pdf"`, keeping only letters, digits and spaces. |

> **In Flutter:** use the `printing` package. The most faithful port keeps the HTML string and calls `Printing.layoutPdf(onLayout: (f) => Printing.convertHtml(format: f, html: html), name: jobName)`. `convertHtml` support varies by platform, so check it on Android first. The alternative is to rebuild the bill with `package:pdf` widgets and `pw.SvgImage(svg: ...)` for the logos. Write the PDF bytes to `getTemporaryDirectory()` (`path_provider`) before sending.

---

## Known quirks

- The Bill section computes its total from the lines and does not read `record.totalCost`, while the WhatsApp `{total_cost}` placeholder reads the stored field.
- The bill number is just the first 8 characters of the Firestore id, so it is not sequential.
- The business choice is not remembered between prints.
- The bill's address and email are Prince Traders' even when headed LaluZ Garage.
