# V10.2 — Earnings source attribution

Based on V10.1. Dashboard and Activity presentation unchanged. No replacement dataset needed. Existing encrypted vault and schema version retained; on unlock, save and sync, the app adds optional `earningsSourceAccount`, `earningsKind` and `earningsAttribution` metadata to confirmed income transactions. This migration is idempotent and never rewrites amounts, dates, account postings, transfers, positions or classification metadata. A virtual Lending source points to the underlying Coinbase account. Portable JSON exports map source account identifiers to names and remap on import. Explicit reviewed attribution is supported in JSON; no new Activity form controls. Back up your vault before deploying and update all devices to V10.2. Existing sync conflict protection remains enabled; no remote sync was performed in testing.

Recognized earnings: bank/broker interest, brokerage dividends, explicit Coinbase staking income, and explicit Coinbase lending reward descriptions. Promotions, generic rewards and untracked settlements are not treated as investment growth. Reinvested distributions are counted once as income; reinvestment itself is not earnings. Lending detail separates vault yield and distributed rewards. Investment gain history remains the existing trading-only history; the account-list lifetime net growth adds attributed income. Archived account interest is attributed but excluded from active group totals.

December 12 master audit: 92 interest receipts $258.22 (including closed/other accounts), 42 dividends $27.33, 135 staking receipts $19.51, 39 lending rewards $29.43. Total 308 records. All staking receipts have matched in-kind acquisitions. Lending net growth $53.27 ($23.84 estimated vault yield + $29.43 distributed rewards); active savings growth $291.39, active investment growth -$511.39. Three generic Coinbase reward receipts $0.88 remain unassigned. Existing price/rounding limitations remain. The master JSON file itself has not been modified.

Tests: `node tests/v102-earnings.cjs /path/to/master.json`, `node tests/v101-growth.cjs`, `node tests/v101-accounts.cjs /path/to/master.json`, `python tests/v101-accounts-browser.py`, `python tests/activity-date-headers.py /path/to/master.json /tmp/activity.png`. Real-device and live GitHub sync tests pending.

---

# V10.1 — Accounts net growth

Approved account list: collapsed by default, dashboard group balances retained, closed accounts under Other accounts. Savings/HYSA and Investments show lifetime growth below balance, both group and individual rows. Savings = recorded interest or estimated vault yield. Investments = average-cost realized and unrealized gains (trade fees already included) + classified cash dividends − separately recorded financial fees. Separately paid rewards, taxes, untracked investment settlements and deposits/withdrawals/transfers are excluded. Group growth is the sum of displayed individual growth; archived accounts are excluded. Last recorded quotes may be stale. No changes to ledger, Dashboard or Activity.

# V10.0 — Account groups

- Based on V9.3.2. Dashboard and Activity are locked.
- Accounts uses Checking, Savings & HYSA, Credit cards, Investments, and Other accounts; the first four match the Dashboard Account balances groups. All groups remain collapsed by default.
- Archived non-loan accounts appear only in Other accounts, labeled Closed / historical; active miscellaneous accounts remain in that group. Personal loans stay in the separate Loans & receivables section. The archived visibility toggle is no longer needed.
- No changes to transaction data, valuations, sync, encryption, or account detail functionality. Replace app files only; no dataset import required.

# V9.3.2 — Activity filter simplification

For the current classified master dataset, Activity has four tabs: All, Income, Expenses, Other Movements. Loans remain under Other Movements → Category: Loans, with loan subcategory filtering, Record loan, and loan treemap preserved. Legacy datasets without the current hierarchy retain their legacy navigation. No changes to data schema, Dashboard, or date headers.

# V9.3.1 — Compact Activity date headers

Based on V9.3, not V9.4. Only Activity date headings have been restyled: flat neutral background, normal text color, compact calendar icon. Transaction rows, Dashboard, ledger, vault, import/export and sync are unchanged. Deploy to the same site/origin to retain the existing vault; no dataset reimport is required. Service-worker cache version bumped to load the new assets.

# Folio V9.1 — Interactive Activity treemap

- Adds an optional, initially collapsed Category Distribution card immediately before Transactions.
- Category selector, treemap and legend share the same selection. Tap the selected category again or Clear selection to restore the full category list without resetting period or account filters. Other tiles remain visible but dimmed. The Loans tab distributes by loan subcategory.
- All existing month, year, account, owner, activity type and advanced scope filters are respected. The category overview deliberately retains the full category context when a category or subcategory is selected. Rectangle areas reflect absolute monetary values, including trade fees where applicable, not transaction counts or net movement. In All, identically named categories are combined.
- No database migration or reimport required for an existing V6 vault. Back up first, replace the application files at the existing hosting URL, reopen and verify V9.1. Update all devices. The app archive contains no private database.
- Dashboard rendering, financial engine, encrypted vault and sync code are unchanged. Script URLs and service-worker cache version updated.
- Chromium sample-vault regression tests passed at 320, 375 and 430 px: bidirectional category selection, legend, clear selection, month/year/account/owner filtering, loans, and existing editor/undo flows. V6 classification checks and all 14 financial reconciliation tests passed. Live iPhone and synchronization not tested.
- New regression test: `python tests/v91-browser.py <V6.json> <screenshots-directory>`.

---

# Folio V9.0 — V6 Activity classification

## Upgrade
1. Back up the existing vault using the encrypted recovery export and finish synchronization. Update every device before editing new V6 data.
2. Replace all application files at the same hosting URL (index.html, app.js, finance.js, v7.js, vault.js, sync.js, sw.js, manifest and icons). The V9.0 service worker refreshes the shell. Do not reset the live vault or publish a financial JSON file to your application repository.
3. If the vault already contains V6, unlock normally. If it contains the exact reviewed V5 ledger, import `Folio_Reviewed_2026-12-07_v6_Complete_Classification.json` through More > Import & export, review the account mapping and import preview, and confirm. The importer checks prior transaction IDs, amounts, dates, accounts, audit records and prior category definitions before replacing classification fields, including the one approved description correction. It preserves existing workspace settings and account balances. A divergent or older ledger is rejected; do not reset it. Export a private backup for reconciliation instead. An empty separate vault also accepts V6.
4. Check the V9.0 version label and the all-years Activity counts. Do not import V6 a second time just to upgrade the app.

## Changes
- V6 metadata (`activity_type`, `activity_category`, `activity_subcategory`) is the Activity source of truth. Three types; 18 categories; 69 subcategories. All, Income, Expenses, Other Movements and Loans tabs. Loans are a subset of Other Movements and display a single account filter without collapsing counterparty balances internally. Market observations remain outside Activity.
- Category and subcategory filters are dependent on the tab. New and edited activities use the three required classification fields. Optional original expense detail for reimbursements remains optional. Transfers retain technical source/destination posting dates and trade operations retain asset units/prices. Historical cash-only investment entries do not create holdings merely by opening or saving their details.
- Compact transaction rows, signed amounts, full detail, confirmation and guarded Undo retained. Bulk classification works for matching income or expense types; split expenses require complete classifications. Ambiguous legacy imports lacking a valid V6 classification are rejected. Existing legacy categorization rules remain stored but cannot be run in V6 until they support required subcategories. The pre-V6 screens remain usable until V6 data is loaded.
- Budget and income reporting use the new classification: reimbursement reversals reduce reimbursements, and principal repayments are not expenses. Core ledger, vault, sync and locked Dashboard layout functions unchanged. No private dataset bundled.

## Validation
- `node tests/v90-classification.cjs <V5.json> <V6.json>`: all five tab counts, dependent filters, exact V5 upgrade, changed amount/audit rejection, retained settings and account balances; all passed.
- `node tests/reconciliation.cjs <V6.json>`: all 14 checks passed; monthly/yearly wealth bridge, portable roundtrip, unchanged cash arithmetic.
- `python tests/v90-browser.py <V6.json> <screenshots-directory>`: Chromium sample vault, widths 320/375/430, Activity, edit/add/undo, loans, Dashboard smoke checks. Actual iPhone, encrypted live-vault recovery and GitHub synchronization were not tested.

---

# Folio V8.5 — Vertical dashboard balances

- Replaces four horizontal account balance tabs with independently expandable vertical rows. Totals are always visible and all groups start collapsed on entry to Dashboard; Back restores the previous expansion state.
- Direct account drill-down, owner filtering, chart tabs, navigation and financial engine unchanged. No database migration.
- Browser regression (sample data, stub vault): 320/375/430 px, expansion/collapse, independent group state, account details, Activity and Undo. Owner, cumulative dashboard and navigation checks passed. Live iPhone and sync not tested.

# Folio V8.4 — Credit cards and owner filters

- Dashboard adds a Credit cards tab with signed balances, combined total and direct account detail. Other Dashboard and Activity features unchanged.
- Owner filter is populated from actual non-loan accounts. Joint and Unassigned do not appear in everyday views unless ordinary accounts have those owners; loan-only owners remain available in Loans and all historical records remain in All owners. No owner assignments or ledger records are changed.
- Versioned service worker and scripts refreshed to V8.4. No database migration needed.
- Tests passed: `node tests/v84-owners.cjs <reviewed-v3.json>`, `node tests/v83-dashboard.cjs <reviewed-v3.json>`, navigation, reconciliation and `python tests/v83-browser.py <reviewed-v3.json> <screenshots-dir>` (including credit-card detail and owner options, 320/375/430 px). Browser uses sample data; live iPhone and synchronization not tested.

# Folio V8.3 — Dashboard and Activity

## Current release (supersedes earlier navigation descriptions below)
- Five direct destinations: Dashboard, Activity, Accounts, Investments, horizontal three-dot More.
- Dashboard shows current net worth and a shared chart for net worth, lifetime cumulative classified income, and lifetime cumulative net expenses (reimbursements deducted). Range buttons select the displayed interval, not a new cumulative starting balance. Account tabs: Checking, Savings & HYSA (includes CDs), and Investments. Cards and other accounts remain in Accounts.
- Activity opens with the current month/year, four transaction-type tabs, account/category/subcategory filters, and native month/year selectors. Month All means the entire selected year; All years shows the whole history. Market-price observations remain in Investments/Asset prices. Advanced filters, bulk edits, split expense and other existing tools remain available. Budget and analytics links preserve their exact date ranges.
- Tap a compact transaction row for original description, details, Edit and Delete. Edit uses dependent categories/subcategories and an explicit Reimbursement UI type stored as an income record with a reimbursement category. Both edit and delete require confirmation. Undo uses the existing guarded in-session snapshot: it will refuse if an intervening save or sync changes the ledger, and is not persistent across app restarts.
- Account detail keeps tabbed balance/gain charts, allocation, asset drill-down and direct View transactions. Investments retains daily/weekly comparisons, latest prices and advanced portfolio tools.
- No data migration required from V8.2. Vault, sync.js, finance.js, v7.js unchanged. No personal data in the app archive.
- Testing: `node tests/v83-dashboard.cjs /path/to/simplified-v3.json`; `python tests/v83-browser.py /path/to/simplified-v3.json /path/to/screenshots` (Playwright + Chromium). Also ran category-hierarchy.cjs, reconciliation.cjs (14 checks), navigation.cjs, account-groups.cjs, account-investments.cjs, account-gain-history.cjs, active-prices.cjs, transfer-dates.cjs, v8-performance.cjs, render-smoke.cjs, category-browser.py and v8-browser.py. Browser tests use sample data and a stub vault; actual iPhone and live GitHub synchronization not tested.

---

## Earlier release notes (historical)
# Folio 7.5 — Compact navigation and collapsed accounts

## V7.1 update
- Active assets are symbols with at least one open position in the current ledger, using the existing dust tolerance. Partial sales and holdings across multiple accounts remain active; repurchases reactivate the symbol.
- The latest saved prices screen and its selector show active symbols only, with the latest saved market or trade observation. Market refreshes and new manual prices from that screen are limited to active symbols.
- Closed assets stay in the ledger and historical price/performance data, including full portable exports. No records are removed or moved, and no vault or synchronization migration is required. No watchlist has been added.
- The historical asset detail screen remains accessible through investment performance.
- Test: `node tests/active-prices.cjs /path/to/database.json`.

## V7.0 — Financial accuracy & data integrity

## Upgrade an existing installation
1. Export an encrypted backup and finish synchronization in the current app.
2. Replace the application files in the existing GitHub Pages repository with **all** files in this package, including `app.js`, `finance.js`, `v7.js`, `index.html`, `sw.js`, `vault.js`, and `sync.js`. Do not upload your financial JSON or backup to a public repository.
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
`index.html` contains the shell, bundled React, and styling. `app.js` contains the existing ledger, validation, import and rendering code plus V6 views. `finance.js` is a standalone pure reporting module. `vault.js` and `sync.js` retain the existing data format and encryption code. `sw.js` manages the offline shell. V7 does not rewrite the core ledger or require a database migration. `v7.js` adds portable exchange and reporting helpers. Vault and sync financial storage logic is unchanged from V6.1; V7.6 changes only the service-worker registration option in vault.js.

## Asset prices (retained from V6.1)
The Asset prices screen displays only the most recent saved valuation per symbol (as of today), with its observation date. Historical observations remain in the vault, feed the unchanged chart and valuation engine, and can be downloaded as JSON. Tap a latest price to edit it. Manual refresh works from Asset prices as well as Investments. This is a presentation-only change with no ledger migration.


## V7 changes
- Home → Net worth attribution: select all history or a year. The household-wide bridge separates operating surplus, non-operating cash, review cash and trading/valuation changes. Opening balances are included in opening net worth. A nonzero residual is reported, never hidden. Historical external investment settlements remain non-operating cash; this is not a return-rate calculation.
- Budget → Trends → Annual & monthly comparisons: select two periods. Owner filtering applies to source accounts. Partial years/months are explicitly marked and raw totals are not annualized.
- Invest → Valuation coverage: share of recorded holdings value with a trade or saved price within seven calendar days; stale and missing positions can be inspected and exported. This is not a live-market guarantee.
- Settings → Database health: separate structural checks, duplicate candidates, unresolved review flags, accepted exceptions, missing purchase links, audit records without transactions, and negative cash. Existing statement reconciliation and guarded patches remain. Results are read-only; nothing is automatically corrected.
- Settings → Import & export: full, unfiltered V7 JSON preserves transaction IDs, account definitions (including opening balances and inactive accounts), the category registry, and classification metadata. Partial exports omit opening balances and full-file audit summary and include only selected transaction metadata. Existing matching accounts and metadata are not silently overwritten; conflicts are listed in the import preview. Reimports retain distinct source IDs and skip identical records. CSV remains a transaction-only interchange format. Filtered investment files may require their earlier trades to be present in the destination ledger.
- Choose **Compressed JSON (.gz)** for lossless, smaller portable files. Compression and decompression occur locally. If browser compression is unavailable, use plain JSON; if decompression is unavailable, unzip locally first. Both JSON variants are **unencrypted** and must be kept private. Use encrypted vault backups for complete recovery (budgets, goals, targets, rules and other workspace settings are not included in transaction exchange). Live encrypted storage and sync formats are intentionally unchanged for backward compatibility; compression applies to portable exports only. Historical price and classification data are not removed.

## Regression tests (Node.js 22+)
From the unpacked folder, run:
```
node tests/reconciliation.cjs
node tests/reconciliation.cjs /private/path/to/audited-database.json
node tests/render-smoke.cjs /private/path/to/audited-database.json
```
The test suite exercises the actual ledger and exchange engine: independent account cash arithmetic, period attribution, category/metadata preservation, reimport idempotence, matching source IDs, gzip byte equality, and valuation cutoffs. The optional audited file enables full database tests. The render smoke test checks generated React element trees, not real browser layout. Test output may contain private financial figures; do not publish it or your JSON database. All 14 reconciliation tests and seven element-tree checks passed against the December 8 audited export. Browser navigation was blocked in the test environment; live synchronization, real Safari/iPhone layout, and encrypted backup recovery still need device-level verification. No live database or repository was modified.


## V7.2 — Independent cash transfer posting dates

- A cash transfer is still one transaction. `date` is the source account withdrawal/posting date; optional `destinationDate` is the receiving account posting date. Omitted receipt dates default to the source date, so all existing transfers continue to work without migration. Either account may post first.
- Edit an existing transfer to set the second date. The transfer is never recorded as income or expense. Account balances and account-specific activity use their own posting dates; consolidated net worth includes a signed clearing adjustment during the gap. A positive adjustment represents money sent but not received; a negative adjustment offsets early credit. This is a calculated adjustment, not a bank account or extra transaction.
- This also works across month and year boundaries. The actual cash movement report, investment funding totals, portable JSON and CSV exports/imports support both dates. Investment asset transfers (units rather than cash) are unchanged.
- Dates must be actual posting dates, not future estimated dates. An unknown or pending receipt date is not supported yet; blank means same day. Update all devices to V7.2 before editing transfers with separate dates. Vault and sync code are unchanged; older clients do not calculate dual dates correctly.
- Coinbase example: edit the existing $1,000 OnePay-to-Coinbase transfer, keep source date 2026-11-16 and set receipt date to 2026-11-14. Do not create another transfer. On the audited data this corrects the November 14 Coinbase Crypto balance from -$723.19 to $276.81 without changing either the source balance or household net worth on that day. The app does not silently modify existing transfers or infer receipt dates from notes.
- Regression checks: `node tests/transfer-dates.cjs [path-to-audited-json]`; `node tests/reconciliation.cjs [path-to-audited-json]`; `node tests/active-prices.cjs [path-to-audited-json]`; `node tests/render-smoke.cjs [path-to-audited-json]`. 39 total checks passed against the audited December 8 database and synthetic cases. These are calculation and element-tree tests, not live mobile or GitHub sync tests.

## V7.3 — More navigation
- More (three dots) is the sixth and final navigation item, opening the existing settings screen. All five existing tabs remain directly accessible. The top Settings shortcut is removed; + Add is unchanged.
- Mobile navigation uses six equal-width columns. Settings and its subpages retain the active More indicator.
- Only navigation, version labels, responsive column count and service-worker cache version changed. No database migration or reimport is needed. V7.2 independent transfer dates remain supported.
- Navigation regression: `node tests/navigation.cjs`.

## V7.4 — Icon-only Settings
- The last navigation item is now three vertical dots without a text label. It opens Settings and retains an accessible Settings name. No ledger, vault, or synchronization changes.

## V7.5 — Compact navigation and collapsed accounts
- The icon-only Settings slot is 44 CSS pixels wide on mobile, reserving the remaining space for the five labeled tabs. Side padding and inter-tab gaps are reduced; all labels remain visible, including Accounts.
- Accounts opens with every account group collapsed, showing group totals. Tap a group heading to expand or collapse it. Leaving and returning to Accounts resets the groups to collapsed.
- This is a presentation-only update; no database migration or reimport is required.
- Validation: navigation and all four account-group element-tree checks passed. Chromium CSS fixture checks passed at 320, 360, 375, 390 and 430 CSS pixels with no label overflow; this is not a live iPhone test. All 10 transfer-date tests passed on the original audited export; reconciliation, active-price and renderer tests passed on the corrected full database. The corrected database already contains the Coinbase adjustment, so the before/after transfer regression requires the original pre-correction export.

## V7.6 — Horizontal dots and reliable account collapse
- The unlabeled horizontal ellipsis opens Settings from the bottom navigation, leaving the top bar free of the old Settings button. Mobile labels are 9.5px (9px at widths up to 350px); the last slot remains a 44px touch target.
- Account groups use explicit React expansion state. All groups are closed on entry to Accounts, including a repeated Accounts-tab tap. Their totals stay visible. Each group can expand independently.
- The visible V7.6 marker next to the save status identifies the loaded app code. All script URLs have release-specific query parameters and the offline shell has a new cache name. This avoids an older service worker supplying a cached unversioned app.js to the new HTML. Vault registration requests service-worker updates without the HTTP cache; no encryption, ledger storage, or sync data format changed.
- Deploy all runtime files together at the existing URL, wait for the GitHub Pages deployment to finish, then close/reopen online. If V7.6 is not visible, open the existing app URL in Safari with `?v=7.6` (use `&v=7.6` if a query is already present) and refresh. Do not delete website data, reset the vault, or reimport the database merely to update the interface. Keep an encrypted backup.
- Validation: real Chromium DOM tests with synthetic accounts passed at 320, 350, 375, 390 and 430 CSS pixels, including navigation to Settings, expansion and collapse on return. 39 financial/element-tree checks and both navigation/account-group regression scripts also passed. Browser test (`python tests/mobile-browser.py`, requires Playwright and Chromium) substitutes a sample vault and renders the actual app; it does not test service-worker activation, Safari, live sync or real vault recovery. No private database is included.

## V7.7 — Individual investment account performance
- Open Accounts, expand Investments, and select an investment account. Its existing Balance history is followed by Holdings & performance: a market-value allocation wheel, total lifetime trading gain/loss, realized and unrealized gains, and compact holding rows with units, allocation, market value and both gains. Closed positions are separated into a collapsed realized-gain list. Cash is excluded from the allocation, but the original cash/balance summary remains.
- Uses the existing average-cost ledger and saved market prices. Realized gains include completed sales and trade fees; separately recorded dividends, rewards and interest are excluded from these trading gains. Gains do not depend on transfers or the selected balance-history period. Coinbase Crypto and High Yield follow the existing split-account ledger. No changes to storage, transaction data, encryption or synchronization.
- Validation: `node tests/account-investments.cjs [corrected-full-database.json]` passes four checks including the full audited data. Existing reconciliation, active-price, render, navigation, account-group and independent transfer-date checks pass (transfer-date correction test uses original uncorrected audit export). Actual Chromium DOM tests at 320, 375 and 430 CSS pixels pass for holdings rows and the investment detail view; existing five-width navigation and group-collapse tests pass. Uses a synthetic unlocked vault for browser tests; iPhone/Safari, live sync, and deployment caching have not been tested.
- Deploy all files to the same existing URL, close and reopen online and verify the V7.7 release indicator. No reimport or reset is needed. No financial database is included.

## V7.8 — Account historical gain / loss

Each investment account now includes a Gain / loss history card immediately after Balance history. Choose 7D, 30D, 90D, 1Y or All and Total, Realized or Unrealized. The chart slider and touch inspection show historical dates and values. Values are cumulative lifetime trading gains at each end-of-day, not rebased to the selected date range. The chart uses the same average-cost ledger and recorded prices as the current Holdings & performance card, includes fees and closed positions, and excludes cash transfers and separately recorded dividends, interest and rewards. Missing daily prices carry the last known quote forward. Coinbase Crypto and High Yield remain separate.

No vault format or database changes. Replace the app files and check the V7.8 release marker. No reset or import needed. All 1,292 audited account-days matched the existing ledger; historical mode, range and slider interactions were tested in Chromium at mobile widths. iPhone and live synchronization were not independently tested.

New regression test: `node tests/account-gain-history.cjs /path/to/Folio_V7_2_Full_Database.json`.

## V8.0 — Simplified navigation

- Four bottom navigation options: Balances, Invest, Activity, and an icon-only horizontal ellipsis for additional tools. The landing screen lists active accounts directly, while the optional Account management screen retains collapsed groups, archived accounts and management tools.
- Balances and Invest both open individual account details in one tap. Investment account detail displays end-of-day account balance history, open asset allocation, lifetime realized/unrealized trading P/L and cumulative gain history. Account activity, edit actions and management are collapsed. Selecting an asset opens its account-specific market value and lifetime trading P/L histories plus recorded unit price and observation date/source. Closed positions and historical observations remain stored.
- Invest compares 1-day and rolling 7-day trading P/L per account and in total, using saved market observations and the existing investment cash-flow engine, excluding separately recorded investment income. A star flags carried-forward prices at a comparison endpoint. These are not live returns. The account and asset cumulative charts use remaining average cost and realized trade gains. Asset transfers can shift lifetime cost-basis attribution between accounts; period comparisons adjust for transferred asset value.
- Existing budget, cash flow, allocation targets, advanced analytics, prices, and settings are available through the extra tools or investment links. The encrypted vault, synchronization, finance and reconciliation modules are unchanged; no reset or reimport required. Deploy every application file, open online and confirm V8.0.
- Mobile screenshots are from the actual V8 application running in Chromium with synthetic holdings and the Forest theme; not design mockups. Browser tests cover 320/375/390/430px widths, one-tap account/asset navigation, chart mode and range selection, and collapsed account groups. Automated ledger tests use the corrected December 8 database; the Coinbase correction test uses the original uncorrected database by design. Live iPhone/PWA caching, market APIs, and live synchronization not tested. Screenshots use a test vault adapter; no real personal financial data is included in the release.
- Run `node tests/v8-performance.cjs /path/to/corrected-db.json` for the new calculations; `python tests/v8-browser.py /path/to/screenshots` for actual browser screenshots. For `transfer-dates.cjs`, pass the original uncorrected audited file.

## V8.1 — Tabbed charts
- Investment account History panel: Balance / Gain or loss. Allocation and holdings remain below the chart.
- Asset History panel: Value / Gain or loss / Price. Latest saved quote and remaining cost basis stay in the asset summary.
- Shared date range persists while changing chart type; gain type (total, realized, unrealized) remains selectable. Only one chart is mounted per history panel. Back/forward preserves tab selection; opening a new detail starts on its default chart.
- Presentation-only release, with updated service worker and versioned script URLs. No database reset, migration or reimport. Deploy all app files and confirm V8.1.
- Tested with Chromium at mobile widths 320, 375, 390 and 430px; `python tests/v8-browser.py /path/to/screenshots` captures the actual sample-data screens. Financial regression scripts passed with the corrected database; historical transfer correction test used its original baseline. Actual iPhone and live synchronization are not independently verified.

## V8.2 — Simplified categories and subcategories

Deploy all application files, including the updated service worker, and verify that the release label shows V8.2. Back up the encrypted vault before importing the reviewed simplified dataset. Update all devices first. The approved hierarchy is activated by importing `Folio_Reviewed_2026-12-07_v3_Simplified_Categories.json`. A full import is supported in an empty vault or over the exact reviewed V2 source dataset (migration verifies the original financial fields and audit records before applying the new classification). A different or locally modified ledger may require a separate empty vault; never delete the original vault just to bypass an import conflict. Do not deploy the JSON database alongside the website.

- 11 expense categories, 5 income categories, 49 standard subcategories. Internal accounting labels and the reimbursement-to-expense convention remain distinct from operating income.
- Budget and Trends use the actual approved categories, with expandable subcategory totals, net reimbursements, and precise transaction drill-down. Income breakdown uses the same hierarchy. Transactions support dependent category/subcategory fields and retain classification history on edits. Single-option subcategories are selected automatically. Uncertain historical subcategories stay unspecified rather than invented.
- Old vaults remain supported. Approved category names in the new hierarchy are protected from ad hoc rename/delete/merge; a future reviewed migration can change them. Existing legacy budget limits are retained for review, not silently remapped. Ordinary category rules still apply; new subcategories can be assigned by editing a transaction.
- Financial ledger, encryption and synchronization implementation retained. Full portable JSON export continues to preserve the metadata and taxonomy. CSV remains a transaction interchange format, not a lossless taxonomy/audit backup. Live iPhone and GitHub synchronization not tested.

### V8.2 regression checks

From the app folder, run:

```
node tests/reconciliation.cjs /path/to/Folio_Reviewed_2026-12-07_v3_Simplified_Categories.json
node tests/category-hierarchy.cjs /path/to/Folio_Reviewed_2026-12-07_v2.json /path/to/Folio_Reviewed_2026-12-07_v3_Simplified_Categories.json
python tests/category-browser.py /path/to/Folio_Reviewed_2026-12-07_v3_Simplified_Categories.json
```

The last command uses Playwright and Chromium with a synthetic ledger; the reviewed database itself is not included in the app package. Confirmed 11,202 transactions and 36 accounts survive the import; the V2 and V3 ledger outputs are identical as of 2026-12-09. Unspecified classifications are not financial reconciliation errors.

## V8.6 — Optional balance distribution

Dashboard adds a collapsed Distribution card directly below Account balances. It opens two separate account-level wheels: positive balances and negative balances. Both use current signed display-ledger balances and the existing household owner filter, including the split Coinbase display accounts. All nonzero accounts are included, even archived accounts or loan accounts with a remaining balance; transfer clearing is excluded because it is not an account. Negative proportions use magnitudes, with signed amounts displayed. Each legend row opens its account or loan detail. Zero balances are excluded, and empty groups are handled explicitly. Returning to Dashboard collapses the panel by default; back navigation can restore its previous state. No financial data, vault or synchronization changes.

Validation: `node tests/v86-distribution.cjs /path/to/reviewed-v3.json` checks signed totals, all accounts, proportions, owner scope, archived accounts, loans and empty groups. `python tests/v86-browser.py /path/to/reviewed-v3.json /path/to/screenshots` tests the actual UI in Chromium at 320, 375 and 430px with synthetic account balances. All 14 reconciliation tests and navigation checks pass. iPhone/Safari, live sync and deployment caching are not independently tested. Deploy all application files together and confirm V8.6; no reimport or reset is required.

## V8.7 — Final Dashboard layout

- Dashboard history now shows only net worth, with existing date range controls. The cumulative flow calculation helpers and detailed financial analytics remain available to the application; the two cumulative plot tabs were removed from Dashboard.
- Assets and Liabilities totals sit under the net worth plot, above the vertical account groups. They use the same owner-scoped, signed account balances as Distribution, including the separate lending display accounts. Liability totals are positive amounts owed; individual account balances retain their signs. If transfer clearing is nonzero, it is separately displayed below the totals and included in net worth.
- The optional Distribution wheels now use the titles Assets and Liabilities and the same total magnitudes. No database migration or reimport is required. Source files for the ledger, encryption and synchronization are unchanged apart from the dashboard rendering in app.js and cache revision.
- Validation: 14 reconciliation tests against the reviewed V3 database; distribution and navigation checks; Chromium browser tests at 320, 375 and 430 px, including owner filtering, account drill-down and Activity editing/undo. Live iPhone and sync not tested.

## V8.8 — Balance distribution treemaps

Replaces the two Dashboard Distribution wheels with separate Assets and Liabilities treemaps. Each rectangular tile represents one nonzero account; area is proportional to its balance magnitude within its own map. Assets use green tones and Liabilities use muted red tones. Totals are positive magnitudes, individual liability balances are signed. Both tiles and legend entries open account/loan detail; small tiles may omit their text, with full names, values and percentages retained in the legend and accessible labels. Distribution starts collapsed and continues to respect the owner filter. All other dashboard elements and other pages are unchanged. No external chart dependencies or database migration.

Validation: `node tests/v88-treemap.cjs` checks area proportions, bounds, coverage, overlap, tiny/single accounts and empty groups. `node tests/v86-distribution.cjs /path/to/reviewed-v3.json` and `node tests/reconciliation.cjs /path/to/reviewed-v3.json` pass; `python tests/v86-browser.py /path/to/reviewed-v3.json /path/to/screenshots` verifies treemap rendering, totals, navigation, collapse and owner filters at 320, 375 and 430px in Chromium. Screenshots use a synthetic ledger. iPhone/Safari and live sync are not independently tested. Deploy all app files together; verify V8.8. No database reimport or reset required.

## V8.9 — Activity only

- Dashboard implementation and treemaps are unchanged from V8.8. Other main screens remain unchanged.
- Compact transaction rows: category / subcategory and amount on the first line; account / short description on the second. Audit comments are excluded from the preview, and full notes plus Edit/Delete appear only in the transaction dialog. Advanced bulk controls remain optional.
- A single virtual Loans account option, a Loans activity tab and a Loans category group all principal movements, including historical loan reversals and debt principal repayments. Existing accounting categories and individual receivable/payable records are preserved internally, including zero-balance historical accounts. No database migration is performed. New loans can be entered directly from the Loans tab, with the existing loan/counterparty link (or a new internal record), separate posting dates, confirmation and Undo. Loan principal remains a transfer, not ordinary income or expense. Historical unlinked principal repayments retain their existing ledger treatment.
- Reimb. is a compact label for Reimbursement. Advanced filters and bulk editing are available behind Advanced filters. The shared release marker and cache URLs are bumped to 8.9.

Validation: `node tests/v89-activity.cjs /path/to/reviewed-v3.json` confirms 57 loan movements, 18 underlying loan records grouped into one Activity option, and no changes to source records. `node tests/reconciliation.cjs /path/to/reviewed-v3.json` passes 14 checks including portable round trip, monthly and annual reconciliation. `python tests/v89-browser.py /path/to/reviewed-v3.json /path/to/screenshots` exercises the actual Chromium UI at 320/375/430px with synthetic data and a long note, loan creation, confirmation, edit, deletion and undo. `node tests/v88-treemap.cjs` passes. Earlier browser test scripts remain historical and use old labels/version markers; use the V8.9 browser harness for this screen. Actual iOS and live synchronization have not been independently tested.

## V8.9.1 — Activity category filter correction

The approved hierarchy in the V3/V4 database is authoritative for the Income and Expenses Activity tabs and ordinary transaction editor. Internal accounting inflows and outflows remain visible under All, with their original labels and transaction details. Existing technical records retain their current category when opened for editing. Reimbursements and loans remain separate. Fixed opening a new transaction editor when no classification metadata record exists. No migration, balance, ledger, Dashboard, investment, encryption or synchronization logic was changed. The version and service worker cache were advanced to 8.9.1.

Validation: `node tests/v891-categories.cjs <V3.json> <V4.json>` verifies 642 income, 7,246 expense, 888 reimbursement and 57 loan activities on both databases, preserves all non-price records under All, and checks ordinary/editor categories. `node tests/reconciliation.cjs <V4.json>` verifies the full ledger and monthly/annual reconciliation. `python tests/v89-browser.py <V4.json> <screenshots-directory>` checks actual mobile-width rendering, loan flows, edit/delete/undo, and the corrected category filter and editor. Live iOS and synchronization have not been tested.

## V9.2 — Travel, stablecoin lending, and OnePay accounts

Use the separate V7.0 full JSON dataset derived from the reviewed V6.6 export. Back up your encrypted vault first. Install this application update, then import the V7.0 JSON through the existing exchange/import workflow. The guarded migration accepts only an unchanged V6.6 ledger and classification metadata (canonical checksums protect against accidental overwrites). It refuses changed or newer local records; do not reset your vault. A separate empty vault can import V7.0. Repeat imports of the same V7.0 file are idempotent. Existing workspace settings are retained on the guarded migration.

- Restored Travel as an expense category, with Transportation, Accommodation, Dining, Activities, Shopping, and Other Travel. Explicit historical subcategories are retained; clearly identifiable merchants are classified by description. Ambiguous purchases remain Other Travel, not guessed. Travel reimbursements return to Travel.
- Coinbase Lending is a separate savings display account, labeled not insured, excluded from crypto portfolio and automatic market-price updating. The raw SIRLOINUSDC trades, shares, and conversion observations are retained. Balance uses last recorded redemption rate and assumes 1 USDC = $1. The rate is not necessarily live. Users can enter the actual redeemable USDC balance and record funding/redemption by underlying USDC amount. If actual shares are omitted, estimates use the last rate and are flagged provisional. Vault yield is balance plus withdrawals less deposits, exclusive of separately paid wallet rewards. Lending remains subject to loss and liquidity risk.
- OnePay Checking, Primary Savings, House and Pay Autosave are split as of the verified November 1, 2026 opening balances. The two opening allocations are bookkeeping only (excluded from Activity); ten observed internal pocket movements are restored. House and Pay Autosave are archived at zero as of December 11; pre-November combined history remains in an archived historical account. Earlier House deposits are preserved as evidence, not a reconstructed pocket ledger. Credit Builder and investments remain separate as before. December screenshot-based balances are ledger estimates, not independently verified current bank balances.
- Dashboard rendering/layout and vault/sync modules unchanged. The underlying existing account grouping now places lending in Savings & HYSA. No bank or brokerage API connection was added.

Tests: `node tests/reconciliation.cjs <v7-json>`; `node tests/v92-reorganization.cjs <v6.6-json> <v7-json>`; `python tests/v92-browser.py <v7-json>`; `python tests/v91-browser.py <v7-json> <screenshot-dir>`. Browser tests use sample data; live iPhone rendering and synchronization were not tested. Do not commit private JSON to a deployed site.

## V9.3 — V7.1 Travel review and reporting (2026-12-12)

- Travel uses seven subcategories including Health & Care. The full V7.1 dataset contains 11,249 ledger records and 40 stored accounts. The 697 previous Other Travel expenses are explicitly mapped by original transaction ID; two existing Travel classifications were corrected by merchant description. Seven administrative payments totaling $305.30 remain in Other Travel. The $1,263 payment is split into $757.80 Accommodation and $505.20 Transportation, with original payment evidence retained. Gross Travel remains $58,122.89; net reimbursements $19,110.03; net Travel $39,012.86. All 110 Travel reimbursement records remain intact. Existing daily financial totals and net worth are unchanged.
- Settings → Reports → Spending, savings & trips: everyday net expenses (all non-Travel expense categories), gross/reimbursements/net by category, savings earnings comparison, trip totals, and annual/monthly comparisons including Travel vs non-Travel. Existing date and household owner filters apply. Savings earnings show recorded interest for bank accounts and estimated change in vault yield for stablecoin lending, excluding separately paid rewards. Account-level comparisons cannot reconstruct pocket-level interest prior to the verified OnePay cutover; those records remain on the combined historical account.
- Optional trip labels are set in Travel expense and Travel reimbursement editors; they are saved as classification metadata, included in JSON export, and displayed in transaction detail. No historical destinations are invented. Choose all history in Analytics to include payments spanning different calendar periods. The existing archived-account toggle and historical Activity account selectors remain available.
- Investments includes the recorded-price coverage fold. No automatic external price fetching is added. Coinbase Lending and OnePay treatment from V9.2 is preserved. Current live balances are not independently verified. The earlier V7.0 statement-based OnePay split begins November 1, 2026; old pocket statements are needed to reconstruct earlier individual histories. Identical charges are not deleted on merchant/date/amount alone. Merchant-based classifications are estimates rather than receipt verification; see the supplied audit CSV for individual decisions.
- Protected migration from exact V7.0 (or exact V6.6 using the existing V7 migration), plus clean-vault import. Repeated identical import is a no-op; changed ledgers and downgrade imports are blocked. Export an encrypted backup before updating and importing. No changes to Dashboard layout or its rendering function, sync, vault encryption, or existing treemap. The app ZIP contains code and tests, not personal transactions; import the dataset separately.
- Tests: `node tests/v93-review.cjs /path/to/V7.0.json /path/to/V7.1.json` verifies new import, exact migration, historical balances, all classifications, split, reporting, repeat import and overwrite protection, OnePay and lending. `python tests/v93-browser.py /path/to/V7.1.json` tests the reports and trip editing on an independent fixture at 320/375/430 px. `python tests/v92-browser.py /path/to/V7.1.json` tests prior lending and savings functionality. Real iPhone and hosted synchronization were not tested.

## V10.3 — Shared navigation and account analysis

Built from V10.2. Replace the application files as a set; do not reimport your ledger. The service-worker cache is bumped to `folio-private-ledger-v10-3`. The vault schema, storage keys, synchronization and earnings-attribution rules are unchanged.

- A compact fixed header with a left-facing page-history arrow is shared across all app modules. The arrow restores the previous route, saved filters, account expansion, selected chart tabs, native disclosure state and scroll position within the current unlocked session. Transaction detail sheets have their own left-facing return arrow. Navigation history is session-local; it is not persisted after reload/lock, and does not preserve unsaved forms or chart hover cursors.
- Individual account screens retain their current balance, applicable lifetime net growth, balance history and investment holdings/history. The duplicate account transaction feed and redundant Activity filters action are removed; **View transactions** remains the single direct link to the account's Activity.
- Income and expense treemaps use independent Activity-style month and year selectors, including All and All years. Category/Subcategory toggles both maps; selecting a tile or legend opens the corresponding account/date/classification in Activity. Linked account analysis supports a specific month across all years without changing ordinary Activity's date selector behavior. Maps show gross posted income and expenses, excluding transfers, reimbursements, trades, loans and bookkeeping allocations. Earnings attribution remains distinct from the receiving account's posted cash flow.
- Dashboard content and the finalized Activity layout are preserved; the shared header, contextual linked date filtering and transaction-detail return arrow are the only navigation-related exceptions.

Validation: `node tests/v103-account-analysis.cjs <master.json>` checks 200 account/date/kind scopes against Activity and confirms category/subcategory totals and unchanged data. `python tests/v103-browser.py <master.json>` checks all four date combinations, the linked drill, fixed header, transaction-detail return, multi-step history, restored filters/scroll/account expansion and 16 width/theme combinations. Existing V10.2 earnings attribution, V10.1 group layout and Activity date-header regression tests also passed. Actual iPhone PWA and live GitHub synchronization have not been tested.

## V10.4 — Bidirectional navigation and account chart selection

- Fixed header: Back on the left, Forward on the right. Forward restores pages after Back; navigating to a new page clears the forward branch.
- Account income/expense treemaps and legends now highlight locally, with independent selections, tap again to clear, and no route change. Date or classification changes clear the selection. Back/Forward restores selections with other account state.
- View transactions remains the explicit link to Activity. Dashboard and Activity content, earnings attribution, ledger data, storage and sync are unchanged.

## V10.5 — Account selectors and purchase funding

Based on V10.4. In the classified Add/Edit Activity form, account selectors use the same display labels and group membership as Accounts. New trades show investment accounts, while regular activities and cash/asset transfers use grouped real accounts. Closed accounts are hidden for new entry and retained for edits to existing records. Coinbase Lending is a virtual view, not a separate ledger account; use its dedicated lending workflow.

For a new investment Buy, choose an optional funding account if cash actually moves from another account on the trade date. The default is existing investment-account cash (no transfer). Choosing another eligible account records an internal cash transfer for units × price (rounded to cents) plus fee, and the purchase, in a single save. Confirmation states the amount, source and destination, and warns if recorded source cash is insufficient. Do not choose funding if a corresponding transfer was previously recorded. The generated records are ordinary classified transactions, editable/deletable independently; Undo immediately after the save reverses both. No schema changes or dataset import required. No automatic funding for sales, existing trade edits, or virtual lending. The native iOS select presentation may differ from Chromium's.

Validation: `node tests/v105-funding.cjs <master-json>` (master ledger and JSON round trip), `python tests/v105-browser.py <master-json>` (grouped selectors, cancel/confirm/undo/unfunded purchase), existing v102 earnings, v103 navigation/treemap and Activity date header regression tests. Actual iPhone and live sync not tested. Historical data remains unchanged until user records an activity.

## V10.6 — Asset earnings, reinvestment and daily unlock (December 12, 2026)

- Based on V10.5. Dashboard, Activity list and Accounts layout unchanged; the transaction-entry workflow and investment performance screens are extended.
- The user-supplied full transaction export is authoritative. 11,464 records, 42 accounts and 680 price observations; 361 existing rows gain metadata only. 135 staking receipts ($19.51), 42 dividends ($27.33), 39 lending rewards ($29.43), 92 interest payments ($258.22) retain original financial values. Lending attributed to SIRLOINUSDC, not MORPHO; 145 verified receipt/acquisition pairs are linked. Historical dividends rely on existing ledger descriptions (including the previously inferred SPGI ticker). Unclear rewards are not guessed. Existing rounding/statement limitations are preserved.
- Add activity > Register investment earnings: source account and source asset, cash/direct in-kind/reinvestment, partial reinvestment, purchase date and fee. Generates one income and only the necessary transfer/purchase records. Linked new events can be edited, deleted, undone as a group; historical linked pairs support source-only correction, not automatic financial reconstruction. Editing existing earnings attribution does not create new records.
- Asset detail and Investments include lifetime trading P/L plus attributed earnings. Trade fees already included in P/L; unallocated account fees/taxes not allocated to individual assets. Historical plots remain trading-only; no XIRR/TWR calculation in this release. Source asset values are recorded historical amounts, not current token values.
- Optional 24-hour trusted-device session (checked by default at unlock): stores a non-extractable AES-GCM CryptoKey in local IndexedDB, not the password or plaintext vault. Expiry is fixed from successful password unlock, not extended by use/reload. Explicit Lock vault removes saved grant. Each device/origin is independent. Anyone with access to the unlocked browser/device or same-origin malicious code could access data during the trusted session; expiration is enforced by the app, not hardware. Use only on private devices. If browser does not support CryptoKey persistence, password may be required after reload. Uncheck to avoid persistent unlock (5-minute session).
- On existing vaults, V10.6 migrates metadata automatically at unlock and sync. Do not replace a newer live vault with this snapshot. Backup encrypted vault before replacing app files. Updated JSON is for archival / empty-vault recovery; it is unencrypted and should be kept private. Do not import a full copy over an existing edited vault.
- Tests: full master ledger invariant, import/export, idempotence, sync merge, three receipt methods, partial reinvestment, fee cost basis, mobile entry/edit/group delete/undo, account-analysis and navigation regression. Vault unit harness uses real WebCrypto with simulated IndexedDB/DOM; real browser origin navigation blocked in this environment, so actual persistent IndexedDB across reloads, Safari/iPhone and live GitHub sync remain unverified. The browser-origin test is included for local use (serve from a real secure origin or loopback). No credentials or dataset embedded in app.

## V10.9
See [RELEASE_V10.9.md](RELEASE_V10.9.md) for the quiet header, earnings-source reporting fix, verification, and update instructions.

## V10.10
Account creation now lives in Advanced account settings. Appearance has a device-local Treemap / Pie (donut) switch for all existing interactive treemaps and account holdings. See RELEASE_V10.10.md for scope, installation, and tests.

## V10.11
See [release notes](RELEASE_V10.11.md) for Dashboard selection, shared growth period, account status, reconciliation and price freshness.
