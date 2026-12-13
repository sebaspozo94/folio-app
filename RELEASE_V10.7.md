# Folio V10.7 — Activity entry & reconciled database compatibility

**Source:** Folio V10.6 Asset Earnings and Daily Unlock. **Working data baseline:** `Folio_V7_Ownership_Corrected_2026-12-12.json` (the database export version is independent of the application version). The financial JSON is not included in this app archive.

## Upgrade
1. Finish syncing and export an encrypted backup from the current app. Keep the confirmed working JSON separately and private.
2. Replace the existing deployed app files with the corresponding root-level files in this archive. Keep the same website origin/path to retain IndexedDB, encrypted vault, and sync settings. Do not upload any personal financial JSON to the web repository. `tests/`, this file, and `README.md` are developer documentation/test files, not needed on the deployed web root.
3. Reload online; the service-worker cache is bumped to V10.7. Close and reopen the installed PWA if needed. Unlock normally if the existing 24-hour trusted session has expired.
4. If the ownership-corrected baseline is already imported, do not import it again just to upgrade. No reset is required. If using a new empty vault, import the confirmed JSON via the normal import preview. A different or locally edited vault retains existing import conflict safeguards; do not force a replacement.
5. Check account balances and try a small real entry only when ready; an activity save can be undone using the existing undo action.

## Activity workflow
- Required ordinary activity fields: type, category, subcategory, posting date, account, positive amount magnitude, description. Categories come from the loaded registry; one-option subcategories are automatically selected. Expense display and cash direction still use the existing ledger.
- Owner is shown from the chosen account. New/edited accounts require Sebastian or Claudia; newly created loan accounts inherit the bank account owner. A loan-origin repayment uses the receiving bank account for activity ownership.
- Expense spending purpose defaults to the normalized category rules, can be edited, and is marked Not applicable for other movements. Optional activity details are collapsed: beneficiary, frequency, project, location, life stage, reimbursable. Blank new values are omitted when not already present.
- Reimbursements default to money in, select the expense category and optional detail, and can link a recent original expense. The chooser shows up to 100 matching recent expenses, prioritizing an existing link. A new link is validated against category and date, and inherits the original expense subcategory.
- Income / Investments / Interest, Dividends, Staking or Lending routes new entries to the dedicated earnings form. Cash, in-kind receipt and reinvestment retain existing linked-event accounting; each generates income once. Historical automatic attribution now recognizes separate Staking and Lending labels, including the reviewed Coinbase corrections. Promotional rewards are ordinary Cashback & Bonuses income, not investment earnings.
- The existing transaction, purchase funding and loan workflows remain. Loan repayment reversals still require reconciliation using the existing tools rather than a new reversal wizard. Existing historical linked earnings events remain protected.

## Verification performed
Using the confirmed ownership-corrected baseline:
- `node tests/reconciliation.cjs /private/path/to/baseline.json` — 14 passes; full import/export and repeat-import, monthly and annual wealth reconciliation.
- `node tests/v107-baseline.cjs /private/path/to/baseline.json` — 11,464 transactions, all metadata and accounts retained; no ledger change on startup; all 311 earnings attributions preserved (92 interest, 42 dividends, 136 staking, 41 lending); full export/reimport and repeated import.
- `python tests/v107-activity-browser.py /private/path/to/baseline.json` — Chromium mobile viewport, synthetic entries using actual baseline category registry; tested expense, owner, spending purpose, optional metadata, linked refund, and staking routing.
- `python tests/v106-browser.py /private/path/to/baseline.json` — mobile Chromium test of staking reinvestment, linked editing, asset detail, deletion and undo.
- `node tests/v106-vault-unit.cjs` — existing 24-hour non-sliding trusted unlock, WebCrypto, lock/revocation and password opt-out in simulated IndexedDB/DOM.

Actual iPhone Safari, live GitHub synchronization and deployment were not tested. The Dashboard implementation was not changed; existing vault and synchronization scripts are byte-identical to V10.6. No baseline JSON or live vault was changed. Older historical tests may expect older snapshot data and are not claimed to have passed with this baseline.
