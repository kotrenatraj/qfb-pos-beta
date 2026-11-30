# QFB POS – Restaurant Billing

A single-file restaurant billing app that runs in any modern browser, on desktop and mobile. No server and no installation.

## Open it

1. Download `restaurant-billing.html`.
2. Double-click it (Chrome or Edge recommended).
3. The first time it needs internet to load the PDF and Excel libraries.

## What it does

- **Billing** – tap menu tiles (with pictures), set quantities, add customer or company name, phone and GSTIN.
- **Bill date** – pick any date (default today) when creating a bill.
- **Invoices** – QFB logo on top, items in Qty / Item / Price columns, saved as PDF and printed on 2-inch (58 mm), 3-inch (80 mm) or A4 paper, with CGST/SGST, round-off and amount in words.
- **Settings** – company name, GSTIN, address, FSSAI number, seal and signature, menu items (quick add + Excel/CSV import), invoice numbering, invoice folder.
- **Reports** – daily, weekly, monthly, yearly (April–March) and custom periods, with an Excel export.
- **Corrections** – edit or cancel a past bill with a reason; a WhatsApp/SMS message is prepared for the hotel (or alert) number in Settings. A change log is kept.
- **Customer Summary** – one numbered Summary Invoice (PDF) per customer or company for a date or period, listing every item of every invoice.
- **Master Excel** – `Master_Invoices.xlsx` (invoices, GST rate-wise, items, change log, summary invoices) for GST filing.
- **Menu in Excel** – import items from Excel/CSV and export the menu; every menu change also updates `Master_Menu.xlsx` in the invoice folder.

## Where your data lives

Everything is stored in the browser you use (localStorage). It is **not** stored in this repository.
Use **Settings → Backup** regularly, especially before clearing browser data or changing computers.

## Invoice folder

In Chrome or Edge on a computer, choose a folder once under **Settings → Choose folder**. PDFs and `Master_Invoices.xlsx`
are then saved there automatically. On phones and other browsers, files go to the Downloads folder.

## Notes

- Assumes sales within your own state (CGST + SGST). IGST for interstate sales is not included.
- PDFs print the rupee as "Rs." because the built-in PDF font has no ₹ symbol.
- On first print, pick the matching roll size (for example 80 mm) in the print dialog.

## Server mode (shared data across devices)
Run `QFB_PASSWORD=... node server.js` and open the address in any browser. See [DEPLOY.md](DEPLOY.md).
Opening `restaurant-billing.html` directly as a file still works as a single-device app.
Tests: `node test/server.test.js` and (needs jsdom, jspdf, xlsx) `node test/e2e.test.js`.

## Billing notes
- **Parcel / packing charges are GST-inclusive.** Use the "Parcel charge ₹" box on the Billing screen, or tick "Price already includes GST" on a menu item (items named parcel/packing/package are ticked by default). The GST is taken out of the amount, never added on top.
- **Paid / Unpaid** is set per bill (Invoices → Mark paid / Mark unpaid, filter "Show"). **Inhouse hotel guest** bills carry a room number and default to Unpaid.
