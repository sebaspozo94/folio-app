# Folio V10.11 — Dashboard growth & account management

Application baseline: V10.10. Database baseline: `Folio_V7_Ownership_Corrected_2026-12-12.json` (unchanged; not bundled).

## Changes
- Dashboard distribution: tap either a chart segment or its legend to highlight both without leaving the Dashboard. Tap again or Clear selection to reset. Assets and liabilities have independent selections. Selected account, balance and share appear above the chart. Works in treemap and donut mode. Account and asset detail navigation elsewhere is unchanged.
- Holdings: use the same muted asset palette as Dashboard assets; a deterministic symbol-based color is shared by chart and legend, independent of rank. The palette is finite, so some symbols share a color. Custom expense/category colors are retained.
- Appearance → Dashboard growth period: Current year (YTD, default) or Lifetime. Applies simultaneously to net worth and all four Dashboard account groups and expanded account rows. YTD = current balance minus prior December 31 balance. Lifetime = current balance minus opening balance. Net worth uses the existing transfer-clearing treatment and owner scope. Coinbase lending is split out for displayed balances. Account group growth includes contributions/withdrawals and is not investment profit. Account detail and Accounts page retain their existing lifetime earnings/trading performance metrics. History chart range is independent.
- Appearance → Account visibility: optional hide zero-balance active accounts in Dashboard and Accounts lists; totals and growth do not change; archived and closed records remain accessible in Other accounts. Both preferences are local to each device.
- Manage account: Active, Archived, Closed. Existing archived accounts remain archived. Closing date is optional; nonzero closure requires confirmation. No automatic adjustment or deletion. Closed and archived use the existing inactive-account filtering. Historical activities and balances remain included in the ledger. Status and date are saved in existing account records.
- Last balance reconciliation: manually enter the statement date and signed balance, compared to the recorded account value on that date. Save only if matched to the cent. For Coinbase, verification refers to the entire stored account including the virtual lending view. A saved verification documents the balance at verification time; later edits can require re-verification. No financial transaction is created.
- Stale investment price: show last recorded valuation or trade price date for holdings and asset detail; flag no price or a price older than 7 calendar days. This is a recorded-price freshness indicator, not a live-market availability guarantee.

## Installation
1. Export an encrypted backup from the current application.
2. Extract the ZIP and replace the application files in the existing deployment/repository. No private JSON is included. Preserve the existing encrypted vault and sync settings.
3. Deploy, reopen online, and verify V10.11. The service worker cache and script query versions are bumped.
4. Select the preferred growth period and zero-balance setting in Appearance. No database reimport is needed.

## Tests performed
- `node tests/v111-growth-status.cjs <baseline.json>`: YTD and lifetime for all owners, Sebastian and Claudia; every display-account delta and transfer clearing; lifecycle and reconciliation round-trip; stable colors; price age boundary; unchanged original data.
- `python tests/v110-charts-browser.py <baseline.json>`: treemap/pie selection, holdings drilldown, account analysis and activity filters; 32 width/theme combinations; persistent chart preference and unchanged sample data.
- `python tests/v111-browser.py <baseline.json>`: synchronized Dashboard labels, unchanged balances, zero visibility, close warning/cancel, status transitions, balance reconciliation, stale indicators.
- `node tests/v107-baseline.cjs <baseline.json>`: all 11,464 records and valid ownership; 311 earnings attributions; ledger, metadata, export/reimport, repeated import.
- `node tests/v109-source.cjs <baseline.json>`: 41 lending rewards ($30.29), source filtering and unchanged postings.
- `node tests/reconciliation.cjs`: eight synthetic financial integrity tests.
- `node tests/v88-treemap.cjs`: geometry and proportions.
- `node tests/v106-vault-unit.cjs`: WebCrypto, session expiry and revoke using simulated IndexedDB/DOM.
- `node --check app.js`; compared finance.js, v7.js, vault.js, sync.js byte-for-byte against V10.10.

Local Chromium and Node tests, not live deployment, iPhone Safari, or real GitHub synchronization. Not a full rerun of every historical migration test. The input baseline was not modified. New lifecycle/reconciliation fields are only written when the user saves them. Advanced report charts that previously used a fixed chart format retain their original format.
