# StockAI — Clinical Supply Tracker for NZ Healthcare

StockAI is a browser-based clinical supply tracking app built for New Zealand medical clinics. Paste a clinical note, and StockAI automatically detects which supplies were used and deducts them from your inventory — no server, no login, no patient data stored.

## Live Demo

**[Try StockAI now](https://lunachisholm.github.io/medical-ai-applications/)**

No install required — runs entirely in your browser.

## Features

**Smart Note Parsing**
Paste free-text clinical notes and StockAI identifies supplies mentioned using natural language matching. Handles "x2", number words ("one", "two"), and common clinical shorthand. A review panel lets you confirm and edit detected items before stock is deducted.

**Stock Inventory Management**
Track stock levels with low and critical alerts, manual adjustments, and monthly targets. Fully editable inventory with categories, unit costs, and Amtech NZ product codes.

**Order Generation**
Generate professional order documents for Amtech NZ with clinic letterhead, product codes, GST (15%) calculations, and totals. Export as PDF, CSV, or open directly in your email client.

**Quick Order Tab**
Type what you need in plain English — StockAI matches items, calculates reorder quantities, and builds an order with costs.

**Manager View**
Price change alerts, alternative product suggestions with monthly savings estimates, and spend-by-category analysis.

**Privacy First**
Compliant with the NZ Privacy Act 2020 and Health Information Privacy Code 2020. PII detection blocks NHI numbers, dates of birth, and patient names. Clinical note text is cleared immediately after parsing. All data stays in your browser's localStorage — nothing is transmitted externally.

## How It Works

1. Open `stockai.html` in any modern browser (Firefox, Chrome, Edge)
2. Acknowledge the privacy notice
3. Paste a clinical note into the **Track Usage** tab
4. Review detected items, edit quantities if needed, and confirm
5. Check the **Order List** for items running low
6. Generate an order as **PDF**, **CSV**, or **email**

### Sample Clinical Note

Try pasting this into the Track Usage tab:

> Wound review — suture removal. Mild erythema and slight discharge noted. Area cleaned with saline. Sutures removed — 4 interrupted sutures without difficulty. Applied x1 silver nitrate dressing to infected area. Covered with one large Opsite. Used one dressing pack. Sterile gloves used throughout.

## Tech Stack

- Single self-contained HTML file (HTML + CSS + JavaScript)
- No frameworks, no build step, no server required
- localStorage for all data persistence
- jsPDF + jsPDF-AutoTable for PDF generation (loaded from CDN)
- NZD currency, 15% GST, Amtech NZ product codes

## Clinic Settings

Default example clinic is pre-configured. Click **Settings** to customise:
- Clinic name, address, and contact details
- GST number and Amtech account number
- Low stock and critical stock thresholds

## Screenshots

*Coming soon*

## Roadmap

- Import stock lists from spreadsheets
- Real Amtech product code database
- Monthly usage trend reports
- Multi-clinic support
- Desktop app (Electron/Tauri)

## Privacy & Compliance

- NZ Privacy Act 2020
- Health Information Privacy Code 2020
- No patient data stored — only item names and quantities
- PII detection: NHI numbers, DOB, patient names blocked
- All data stays in browser localStorage
- No external API calls (except CDN for PDF library)

## License

MIT License — free to use, modify, and distribute.

## Author

Built by [Luna Chisholm](https://github.com/LunaChisholm)
