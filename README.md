# Store sales against the bank statement, in Arabic

An Arabic page for a small online store owner who cannot tell which orders were actually paid: upload the store's order report and the bank statement, and it shows what should have arrived, what did, and where the gap is. Built for a Salla store, where the export is an order report rather than a card-settlements file.

## What it does

- Reads the order report and the statement you give it, in the browser, and lets you choose which column holds the amount and which holds the reference in each file.
- Matches each order to a statement line by order number or reference, and uses each statement line once.
- Splits the orders into matched in amount, amount short, never arrived and refund, then lists every gap with its likely reason: a short amount, a store amount with no bank movement, a bank movement with no order, or a refund.
- Shows the difference between the two totals.

## What is simulated

- The sample data on the page is invented. No store's real orders or bank statement are in this repo.
- Nothing is uploaded anywhere: the files are read in the page.

## What it is not

- Not connected to Salla, to any bank, or to a payment provider. It reads exports, it does not sync.
- No tests.
- The `older-versions/` folder holds `v1-old.html`, `v2-old.html` and `v3-old.html`, earlier versions kept for comparison. `index.html` is the current page.

Demo build by the5vs. Not a client deliverable, and not used by any store.
