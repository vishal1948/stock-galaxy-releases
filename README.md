# Stock Galaxy App

**Offline inventory and billing for garment shops** - Windows desktop app.

**[Try the live demo in your browser](https://vishal1948.github.io/stock-galaxy-demo/)** (sample shop, no install)
&nbsp;·&nbsp; **[Download for Windows](https://github.com/vishal1948/stock-galaxy-releases/releases/latest/download/Stock-Galaxy-App-Setup.exe)**

## What it does
- **Billing** with barcode scanning, customer name and mobile suggestions, discounts, split payments and the shop's own payment modes
- **Garments**: every size and colour is its own item with its own barcode, shown on the bill
- **GST billing** (one switch): tax invoices with HSN, CGST + SGST or IGST, rates that include GST, the garment rule (5% up to Rs 2,500 a piece, 18% above) worked out on every bill, and a GSTR-1 style GST report
- **Printed bills**: two copies on A4 (the shop's logo and colour) or a **thermal receipt** (80 mm / 58 mm), saved as PDF and sent to the customer on **WhatsApp**
- **Owner and salesman logins** with PINs: salesmen can only make and find bills
- **Stock**: stock in by scanning the barcode, **Excel import** of a whole product list (with a preview of every row), adjustments with reasons
- **Returns and exchanges**: items that come back get a credit note (stock goes back, GST reversed); an exchange on the billing screen pays only the difference
- **Udhaar (pay later)**: what each customer owes, credit limits, payments received with a printed receipt
- **Barcode stickers** on A4 sticker sheets: shop name, item, size, colour, MRP and a scannable barcode
- **Reports**: sales by period, salesman, barcode or bill range; stock movement; GST report; print or save as **Excel**
- **Excel files that keep themselves up to date** (customers, stock, monthly sales) and hourly backups, all in one data folder
- **Works offline** and updates itself from this page
- **Built-in licensing**, ready for rollout: trial period, one PC per licence key, tamper-checked install

## Built with
Electron · Node.js · SQLite (better-sqlite3) · plain HTML/CSS/JavaScript (no framework) · a self-written Excel (.xlsx) writer · Express + PostgreSQL licence and monitoring server with Ed25519-signed replies ·
GitHub Actions for tested builds and automatic updates · the web demo runs the same business code on SQLite in WebAssembly (sql.js).

## Install
[Download the latest installer](https://github.com/vishal1948/stock-galaxy-releases/releases/latest/download/Stock-Galaxy-App-Setup.exe) (or any version from [Releases](https://github.com/vishal1948/stock-galaxy-releases/releases)) and run it.
Windows may show "Windows protected your PC" because the installer is not code-signed yet: **More info > Run anyway**.

Source code is private. Contact: [github.com/vishal1948](https://github.com/vishal1948)
