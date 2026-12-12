# ShopLedger: Invoice & GST Mismatch Fix

ShopLedger is an Express app for shop billing, inventory, customer credit (Khata) and reports. It was provided as a GeeksforGeeks "Build with Codex" workshop project. My work is **ticket 1: Invoice & GST mismatch**, completed with Codex.

<p align="center">
  <img src="Geeksforgeeks_image1.gif" alt="Bug Bounty Challenge poster" width="800">
</p>

![Before and after summary](gfg_image2.png)

## The bug
The invoice recalculated GST separately from the order, using the 18% default instead of each item’s HSN rate. For order 1001, the ledger recorded ₹66.90 GST but the invoice showed ₹109.80.

## The fix
`lib/invoice.js` now uses the saved order totals, and the shared logic in `lib/pricing.js` for line calculations and missing values.

| Order 1001 | Before | After |
|---|---|---|
| GST | ₹109.80 | ₹66.90 |
| Invoice total | ₹719.80 | ₹676.90 |

<p align="center">
  <img src="screenshot_geekforgeeks.png" alt="Corrected invoice for order 1001" width="500">
</p>
## Run it

```bash
npm install
npm start
```

Then open <http://localhost:3000/orders/1001/invoice>.

## Test it

```bash
npm test
```

7 tests passed, 0 failed.

## Open question
HSN lookup in `lib/tax.js` matches exact codes only. Longer HSN codes may need prefix matching; the current data uses four-character codes.
