# HiFi Dispatch Blast

Browser-based workspace for preparing and sending customer visit notifications for HiFi Technical Support. Customer data is processed locally in the browser; nothing is uploaded to a server.

## Features

- Import customer data from Excel (`.xlsx`, `.xls`) or CSV using the generated template
- Set a default visit date and time slot, or apply them to all rows at once
- Edit ticket ID, customer name, FH/customer ID, and two WhatsApp numbers per row
- Live preview of the WhatsApp message, sorted by customer
- Copy the message or the customer data (name, FH ID, ticket ID) to the clipboard
- Open `wa.me` links in a new tab and track which customers have been processed
- Progress tracking and session persistence via `sessionStorage`

## Usage

1. Open `index.html` in a browser (internet connection required to load the SheetJS library from jsDelivr).
2. Click **Template Excel** to download `Template_Dispatch_Blast_HiFi.xlsx`, or add customers manually with **Tambah pelanggan**.
3. Click **Import Excel** and select your filled file.
4. Adjust the date and slot per row, then use **Preview pesan** to review the generated message.
5. Click **Buka WhatsApp** to open the chat, send the message manually, then click the status button to mark it as processed.

### Template columns

| Column | Description |
| --- | --- |
| `TIKET ID` | Ticket / FH identifier |
| `NAMA CUSTOMER` | Customer name |
| `ID CUSTOMER` | Customer / FH ID |
| `NO WA 1` | Primary WhatsApp number (`628...` or `08...`) |
| `NO WA 2` | Alternate WhatsApp number |
| `SLOT` | `1`, `2`, or `3` |
| `TANGGAL` | Visit date (`YYYY-MM-DD` or `DD/MM/YYYY`) |

Time slots: `1` = 08.00–12.00 WIB, `2` = 12.00–16.00 WIB, `3` = 16.00–20.00 WIB.

## Files

- `index.html` — the complete single-page application (markup, styles, and logic)
- `Template_Dispatch_Blast_HiFi.xlsx` — sample Excel import template
