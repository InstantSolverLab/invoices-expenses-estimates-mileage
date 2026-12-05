# Offline Books

**Invoices, estimates, expenses, mileage and profit & loss for freelancers, trades and small businesses in the US and Canada, all in a single HTML file that runs offline in your browser.**

No account, no subscription, no server. Your data never leaves your device.

---

## Why

Most freelancers and sole proprietors pay a monthly subscription for accounting software, yet they only use a handful of its features: sending invoices, tracking expenses and seeing whether they made a profit. Offline Books does just those jobs in one free file you can keep forever.

## Features

**Invoices & estimates**
- Create, edit, duplicate and print invoices and estimates (or save them as PDF)
- Per-line sales tax, discounts, notes, terms and your logo
- Record full or partial payments; statuses update automatically (draft, sent, partial, paid, overdue)
- Turn an accepted estimate into an invoice in one click
- Send by email through your own mail app

**Clients**
- Client list with contact details and address
- Sent documents keep a snapshot of the client and tax details, so later edits don't change old invoices

**Expenses & receipts**
- Log expenses by category and payment method
- Attach a photo or PDF of the receipt (stored on your device)
- Canada: track recoverable GST/HST/PST/QST (input tax credits)

**Mileage log**
- Record business trips (one-way or round trip)
- Odometer readings for the year to work out your business-use percentage
- Built-in rate presets with support for rates that change mid-year and tiered rates

**Profit & loss**
- Cash or accrual basis, by month, quarter, year or custom range
- Monthly income and expense chart
- Sales tax summary: tax collected vs. tax paid
- Every expense total labelled with its tax form line (Schedule C or T2125)
- Print, save as PDF or export to CSV

**Your data**
- One-click backup to a JSON file and restore from it
- Export everything to CSV spreadsheets
- Sample data to explore, removable in one click
- Works on phones, tablets and desktops

## US and Canada support

During setup, choose your state, province or territory. You can change it later in **Settings → Region preset**.

| | United States | Canada |
|---|---|---|
| Currency & format | USD, en-US | CAD, en-CA |
| Sales tax preset | 2026 statewide rate (add your local rate) | GST, HST, PST, RST or QST by province |
| Expense categories | Schedule C lines | Form T2125 lines |
| Mileage | IRS standard mileage rate (70¢ for 2025; 72.5¢ from Jan 1, 2026; 76¢ from Jul 1, 2026), deducted in P&L | CRA per-km rates for the log; actual vehicle costs × business-use % in P&L |
| Extras | 1099-NEC check for contractors you paid ($600 threshold before 2026, $2,000 from 2026) | Input tax credits on expenses |

Choose **Elsewhere** to use any currency with no presets.

> **Not tax advice.** Rates and thresholds are 2026 values included to help you plan. Tax rules change and depend on your situation. Confirm with your tax authority (IRS, CRA, your state or province) or an accountant before you file.

## Getting started

1. Download `offline-books.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox or Safari).
3. Enter your business name, choose your region, and click **Start**. To look around first, click **Start with sample data**.

To use it online, host the file on any static host, such as GitHub Pages. It still works offline once loaded.

## Where your data is stored

Everything is saved in your browser's local storage (IndexedDB) on the device you're using.

- Nothing is uploaded, and the app makes no network requests. Its Content Security Policy blocks them.
- Your data stays in the browser and on the device where you entered it. To move it, download a backup and restore it in the other browser.
- **Clearing your browser data deletes your books.** Download a backup regularly (Settings → Your data) and keep it somewhere safe. The app reminds you if you haven't backed up in 14 days.
- If several tabs are open, they stay in sync.

## Privacy & security

- Single self-contained file with no external scripts, fonts, CDNs, analytics or trackers
- Strict Content Security Policy (`default-src 'none'`)
- CSV exports are protected against spreadsheet formula injection
- Works without an internet connection

## Building from source

The single HTML file is built from separate source files:

```
src/
  index.html   page shell, CSP and license header
  style.css    all styles, including print and mobile
  core.js      storage, settings, tax and mileage presets, calculations
  ui.js        app shell, dashboard, setup, settings, backup and restore
  docs.js      invoices, estimates and clients
  books.js     expenses, mileage, profit & loss
build.py       inlines the CSS and JS into dist/offline-books.html
test/          end-to-end Playwright tests (Canada, US, rates, mobile layout)
```

```bash
python3 build.py            # writes dist/offline-books.html
pip install playwright && playwright install chromium
python3 test/run.py         # Canadian end-to-end flow
python3 test/us.py          # US end-to-end flow
python3 test/calc.py        # rate edge cases and mobile widths
```

No frameworks or dependencies: plain JavaScript, HTML and CSS.

## Updating rates

Tax and mileage presets are in `src/core.js`:

- `CA_PROVINCES`: Canadian sales tax by province
- `US_STATES`: US statewide sales tax rates
- `MILEAGE_PRESETS`: IRS and CRA mileage rates
- `NEC_THRESHOLD`: the 1099-NEC reporting threshold
- `CAT_TABLE`: expense categories and their Schedule C and T2125 lines

Users can also edit taxes and mileage rates directly in Settings.

## Contributing

Issues and pull requests are welcome, especially:
- Rate updates when the IRS, CRA or states announce changes
- Translations (French for Quebec, Spanish)
- Bug reports with steps to reproduce

Please keep the app a single offline file with no external dependencies.

## License

[MIT](LICENSE). Free to use, modify and share.
