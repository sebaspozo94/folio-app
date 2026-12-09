# Folio 6.1 — Private ledger

## Upgrade an existing installation
1. Export an encrypted backup and finish synchronization in the current app.
2. Replace the application files in the existing GitHub Pages repository with **all** files in this package, including `app.js`, `finance.js`, `sw.js`, `vault.js`, and `sync.js`. Do not upload your financial JSON or backup to a public repository.
3. Open the same URL and reload. The service worker cache name is new; your existing IndexedDB vault, appearance preference and sync configuration remain unchanged. Unlock normally. Do not reset or reimport just to upgrade.
4. Check a few account balances and the portfolio before making edits. Keep the encrypted backup until you verify the update. If a cached version remains visible, close and reopen the installed app while online.

## Navigation
- **Home:** net worth and balance history, monthly income/spending/net savings, cash and investments, quick entry. Settings can expose optional spending/income breakdowns.
- **Accounts:** expandable groups, account detail, separate personal loans, merge/archive tools.
- **Activity:** search, quick type filters, expandable advanced filters, compact transaction rows, edit/delete/split, select and bulk actions.
- **Budget:** monthly limits and expandable categories; Trends shows expense, income and net-savings history, selected-month drill-down, CSV exports and cash movements.
- **Invest:** account selector, holdings value and gains, value/performance history, holdings and individual asset detail, latest saved prices and targets. Coinbase High Yield remains a virtual view of SIRLOINUSDC; never counted twice.
- **Settings:** appearance, sync, goals, health, categories, database checks, import/export, recovery.

## Financial conventions and limitations
- Net savings = classified income minus net expenses; reimbursements offset expenses. Transfers and loan principal do not count as operating income/spending.
- Account cash movements include buys, sales and fees, and both sides of cash transfers. Market prices and asset transfers do not themselves move cash.
- Investment performance uses recorded prices, average-cost bookkeeping and identifiable distributions; not tax reporting. Missing prices are carried forward. Recorded net cash transfers measure transfers across the selected investment account boundary, not necessarily total lifetime contributions. Virtual lending is valued from its token position.
- Household owner selection filters account ownership and source-account operating flows, not the beneficiary of spending. Monthly limits remain household-wide. Activity may show either side of a transfer belonging to the selected owner.
- Recurring expense candidates are inferred from similar housing, utilities and subscription descriptions across at least three of the prior six months. No due dates are inferred. Cash coverage uses recorded liquid cash and average expenses from broad essential groups over the prior three calendar months; discretionary purchases in those groups can affect the estimate.
- Duplicate candidates are exact-match groups, not confirmed duplicates. Review before deleting; unmatched links use existing review flags. No automatic corrections.
- Goals may optionally link to an actual account balance. Multiple goals linked to the same account overlap; they do not reserve funds. Manual goals remain supported.
- Category merge/delete, guarded reconciliation patches, four themes, portfolio clearing, encrypted backup and GitHub synchronization remain supported. Portfolio clearing can affect history and synced balances; back up before clearing.

## Technical structure
`index.html` contains the shell, bundled React, and styling. `app.js` contains the existing ledger, validation, import and rendering code plus V6 views. `finance.js` is a standalone pure reporting module. `vault.js` and `sync.js` retain the existing data format and encryption code. `sw.js` manages the offline shell. This release does not rewrite the core ledger or require a database migration.

## V6.1 asset prices
The Asset prices screen displays only the most recent saved valuation per symbol (as of today), with its observation date. Historical observations remain in the vault, feed the unchanged chart and valuation engine, and can be downloaded as JSON. Tap a latest price to edit it. Manual refresh works from Asset prices as well as Investments. This is a presentation-only change with no ledger migration.
