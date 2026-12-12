# Ticket 1: Invoice & GST mismatch

- **Bug:** The invoice showed different GST and totals from the order ledger.
- **Root cause:** `lib/invoice.js` recalculated tax and coupons separately from `lib/pricing.js`, using a default GST rate when a line had no saved `gstRate`.
- **Fix:** Invoice line calculations now use `lib/pricing.js`; saved order subtotal, discount, tax, and total take precedence when present.
- **Order 1001:** Before: ledger GST ₹66.90; invoice GST ₹109.80 and total ₹719.80. After: invoice GST ₹66.90 and total ₹676.90, matching the recorded order.
- **Files changed:** `lib/invoice.js`, `test/invoice.test.cjs`, `package.json`, `docs/ticket1-report.md`.
- **Test:** `npm test` — passed, 7 tests; 0 failures. The order 1001 test reads a disposable copy of `data/db.json`.
- **Unresolved:** HSN prefix matching. `lib/tax.js` performs exact-key lookup; the current data uses four-character HSN values, so prefix behavior for longer codes is unverified. `lib/tax.js` was not changed.
