# SME Ledger

A small-business ledger for sales, expenses, profit and HST, with CRA tax
documents. Web app first, no account, no server: everything is stored in the
browser on the device (localStorage). Currency is CAD; HST defaults to the
Ontario rate of 13% and is editable in Settings.

Live: https://pappyakins.github.io/sme-ledger/

## What is in v1.0

### Free
- Add a sale: date, product/item, channel (Marketplace, Website, In person,
  Other), amount (incl. HST), HST collected, note.
- Add an expense: date, category (Materials, Fees, Shipping, Supplies,
  Other), amount (incl. HST), HST paid, optional product link, note.
- Dashboard: revenue, expenses, profit and net HST for the selected month
  plus all-time totals, month picker, recent transactions.
- HST tracking: HST collected on sales, HST paid on expenses, net HST.
- Transactions list with edit and delete, filter by sales/expenses and month.
- Monthly summary and CSV export of the month's transactions.

### Pro (one-time unlock)
- Profit per product: product revenue (net of HST) minus product-linked
  expenses, units sold. Expenses with no product link are reported
  separately and are never guessed into a product.
- Monthly summary PDF.
- CRA tax documents pack: a year-end summary laid out like the T2125
  (gross sales, cost of goods sold, gross profit, expenses by category, net
  income) plus an HST summary, as a PDF. It is a document to give to an
  accountant; it does not file taxes.

The store purchase flow comes with the Android build. On the web, Settings
has a clearly marked demo unlock for preview only.

## Run it

Open `index.html` in any browser. It works offline from `file://` — the
PDF library (`jspdf.umd.min.js`) is bundled locally.

## Self-test

Open `index.html?selftest=1`. It checks the dashboard math, product
breakdown, T2125 summary, CSV rows, the Pro gate and PDF building against
synthetic in-memory data (never saved), and prints PASS/FAIL at the bottom
of the page. No sample data is ever stored: the app starts empty.

## Notes

- Amounts are entered tax-inclusive. The T2125 summary and product revenue
  are net of HST, as CRA asks.
- Cost of goods sold on the T2125 summary is the Materials category (net
  of HST). Fees, Shipping, Supplies and Other are operating expenses.
- JakinsCraft purple/black theme, same house style as UV Print Pricing.
