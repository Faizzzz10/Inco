# Incotronic Documents

A single-page web app for **Incotronic Sdn Bhd** (Lot 7, 1st Floor, Block A, Jalan Haji Ahmad, Asia City, 88000 Kota Kinabalu, Sabah). It creates quotations, invoices and delivery orders for government supply projects.

Everything is in `index.html`: plain HTML, CSS and JavaScript, with no build step.

## Features

- Quotation (QT), Invoice (INV) and Delivery Order (DO). Numbers run per type and per year, in the form `QT-2026-0001`.
- A saved quotation can be turned into an invoice or a delivery order; a saved invoice can be turned into a delivery order. The new document copies the customer and items.
- Totals: subtotal, discount (RM), SST (%), total, and the amount in words ("RINGGIT MALAYSIA … ONLY").
- A4 PDF output through jsPDF 2.5.1 and jspdf-autotable 3.8.2, loaded from cdnjs. Delivery orders print without prices and with signature lines.
- A customer list of government departments, which fills in the customer on new documents.
- An overview page: amount invoiced this year, amount paid, amount outstanding, quotations awaiting a reply, and a chart of invoices by month.
- Company settings: SSM number, address, phone, email, SST number, logo, bank details, default terms, and the signatory.
- CSV export of the document list, plus JSON backup and restore.

## Data model

| Store | Contents |
|---|---|
| `docs/{id}` | `{id, type: QT/INV/DO, no, date (YYYY-MM-DD), status, cname, caddr, cattn, cphone, ref, subject, days, disc, sst, items:[{desc, qty, unit, price}], notes, from, total, updated}` |
| `customers/{id}` | `{id, name, addr, attn, phone, email}` |
| `meta/company` | Company settings, including `logo` (a PNG data URL), `logoW` and `logoH` |

Statuses by type:

- QT: Draft, Sent, Accepted, Rejected
- INV: Draft, Sent, Paid, Cancelled
- DO: Draft, Sent, Received

## Changes needed to run it outside claude.ai

The app was built as a claude.ai artifact and uses two platform capabilities, both reached through `window.claude.use(...)`:

1. **`db`**, a shared online document store. It is used in `put()`, `del()`, `putCompany()` and the `onSnapshot` subscriptions at the end of the script. When `window.claude` is missing, the app already falls back to `localStorage` under the key `incotronic_docs_v1`. Data saved that way stays in one browser only.
2. **`downloads`**, used for saving files. It is used in `savePdf()` and `saveFile()`. Outside claude.ai, `dl` is null, so the PDF, CSV and backup buttons only show a message. Replace these calls with a normal browser download, such as `URL.createObjectURL(blob)` and an `<a download>` link, or with `pdf.save(filename)`.

Suggested next steps for a standalone deployment:

- Replace the storage layer with a real backend (for example Supabase, Firebase or a small Node/Express API with SQLite or Postgres), and add user logins.
- Assign document numbers on the server, so that two users cannot take the same number.
- Optionally add an audit trail and a payments ledger to record partial payments.
