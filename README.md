# SME Ledger

A small-business ledger for sales, expenses, profit and HST, with CRA tax
documents. Web app first, no account, no server: everything is stored in the
browser on the device (localStorage). Currency is CAD; HST defaults to the
Ontario rate of 13% and is editable in Settings.

Live: https://pappyakins.github.io/sme-ledger/

## What is in v1.1

### Free
- Add a sale: date, product/item, channel (Marketplace, Website, In person,
  Other), amount (incl. HST), HST collected, note. A sale can be linked to
  a customer and to a cash/bank account.
- Add an expense: date, category (Materials, Fees, Shipping, Supplies,
  Other), amount (incl. HST), HST paid, optional product link, note. An
  expense can be linked to a cash/bank account.
- Dashboard: revenue, expenses, profit and net HST for the selected month
  plus all-time totals, month picker, recent transactions.
- Statistics charts on the dashboard: revenue vs expenses and profit trend
  over the last 12 months, sales by channel and expenses by category for
  the selected month. Drawn on canvas, no network calls, and they show a
  friendly empty message when there is no data yet.
- Cash & bank: accounts with an opening balance. Balance = opening balance
  + sales into the account - expenses out of it + manual adjustments.
- Invoicing: create an invoice from items, track unpaid / paid / overdue,
  mark paid (which records the sale in your ledger) or unpaid (which
  removes that sale). Invoice numbers run INV-0001, INV-0002, ...
- Customers: name, phone and email, with totals (sales revenue, paid
  invoices, outstanding) and a per-customer history of sales and invoices.
- HST tracking: HST collected on sales, HST paid on expenses, net HST.
- Transactions list with edit and delete, filter by sales/expenses and month.
- Monthly summary and CSV export of the month's transactions.

### Pro (one-time unlock)
- Profit per product: product revenue (net of HST) minus product-linked
  expenses, units sold. Expenses with no product link are reported
  separately and are never guessed into a product.
- Monthly summary PDF.
- Invoice PDF.
- CRA tax documents pack: a year-end summary laid out like the T2125
  (gross sales, cost of goods sold, gross profit, expenses by category, net
  income) plus an HST summary, as a PDF. It is a document to give to an
  accountant; it does not file taxes.

The store purchase flow comes with the Android build. On the web, Settings
has a clearly marked demo unlock for preview only.

## Run it

Open `index.html` in any browser. It works offline from `file://` — the
PDF library (`jspdf.umd.min.js`) is bundled locally.

## Android

Capacitor 7.6.9 wrap of the same web app. App ID `com.jakinscraft.smeledger`,
version 1.1.0 (versionCode 1), minSdk 24, targetSdk 36. Launcher icon and
splash use the SME Ledger artwork.

Build on rserver (Gradle 8.11.1, JDK 21, keystore
`~/apk-builds/keystore/jakinscraft.keystore`, password from `storepass.txt`):

```sh
git clone https://github.com/Pappyakins/sme-ledger.git
cd sme-ledger
npm install
npx cap sync
export KEYSTORE_PASS="$(cat ~/apk-builds/keystore/storepass.txt)"
cd android && ./gradlew bundleRelease assembleRelease
```

Release outputs: `android/app/build/outputs/bundle/release/app-release.aab`
(for Play) and `android/app/build/outputs/apk/release/app-release.apk`
(universal, for sideloading). The web demo unlock is still in place in the
APK; Play billing is not wired up yet. The packaged `index.html` is
byte-identical to the live web build.

## Self-test

Open `index.html?selftest=1`. It checks the dashboard math, product
breakdown, T2125 summary, CSV rows, the Pro gate and PDF building, plus
the v1.1 chart data, invoice and customer math, account balances and the
v1.0-to-v1.1 data migration, against synthetic in-memory data (never
saved), and prints PASS/FAIL at the bottom of the page. No sample data is
ever stored: the app starts empty.

## Notes

- Amounts are entered tax-inclusive. The T2125 summary and product revenue
  are net of HST, as CRA asks.
- Cost of goods sold on the T2125 summary is the Materials category (net
  of HST). Fees, Shipping, Supplies and Other are operating expenses.
- JakinsCraft purple/black theme, same house style as UV Print Pricing.
