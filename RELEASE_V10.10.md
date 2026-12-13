# Folio V10.10 — Account layout and interactive chart preference

Based on V10.9. No database migration or reimport needed.

- Accounts: removed the prominent + Account block. Add account is now in Settings > Advanced account settings, also reachable from the small link at the bottom of Accounts.
- Holdings & performance: interactive treemap replaces the fixed donut. Select a holding to open its asset detail; the existing list, values and trading gains are preserved.
- Settings > Appearance > Chart style: Treemap (default) or Pie / donut. The preference is stored locally on each device. The switch applies to all existing interactive treemaps: Dashboard assets/liabilities, Activity category distribution, account income/expense analysis, and account holdings. Other chart types and legacy fixed graphs in advanced reports are unchanged.
- Both formats use the same selection callbacks, monetary weights, colors and accessible labels. Legends remain interactive, including for very small segments. Pie sectors support keyboard activation.
- The dashboard default layout, top navigation, financial calculations, encryption and synchronization remain unchanged. The only optional Dashboard visual change is its distribution chart format.

## Installation
Back up the existing encrypted vault, extract this archive into the existing application repository, deploy and reopen online. Confirm V10.10. Do not reimport the working database unless needed for recovery.

## Tests
- `node tests/v107-baseline.cjs <baseline.json>`: verified 11,464 transactions, 42 accounts, all ownership, earnings metadata, full export/reimport, repeat import, unchanged ledger.
- `node tests/v109-source.cjs <baseline.json>`: 41 lending rewards ($30.29), correct source attribution and unchanged postings.
- `node tests/v88-treemap.cjs`: area and layout geometry.
- `python tests/v110-charts-browser.py <baseline.json>`: advanced account entry, both chart modes, chart and legend selection, real pointer hit tests, keyboard interaction, four widths and four themes per mode, preference read/write using a localStorage test double, unchanged synthetic ledger. Browser tests use Chromium, not actual iPhone Safari. Live deployment and synchronization not tested.

The archive contains code and tests only, not personal financial data.
