# Folio V10.9 — Quiet header and earnings-source views

Based on Folio V10.8, using the confirmed `Folio_V7_Ownership_Corrected_2026-12-12.json` as the test baseline. No dataset is included in this archive.

## Changes

- Fixed header: Back | + Activity | FOLIO. | + Earnings | Forward. The title is centered using symmetrical grid columns, even at 320px. Both actions use small, muted, unfilled text with 44px-high touch targets and a subtle hover/focus state. They open the same existing forms.
- Activity labels and account filters now use the effective earnings source for attributed investment earnings. This includes lending, interest, dividends and staking. Account income analysis uses the same matching logic as Activity drill-down. Non-earnings continue to use their original account rules. Actual posting destinations remain unchanged in transaction details and ledger computations.
- Lending rewards are distinct from Crypto earnings. Stablecoin vault yield calculations and actual account balances remain unchanged.
- Updated application and service-worker cache version to 10.9.

## Verification

- `node tests/v109-source.cjs <baseline>`: 41 Coinbase Lending rewards totaling $30.29, correct account labels and filters, no Crypto lending income, source attribution for all 311 earnings, unchanged data and posting destinations.
- `node tests/v107-baseline.cjs <baseline>`: import, 11,464 records, all owners, financial ledger, export/reimport, duplicate import protection.
- `node tests/v103-account-analysis.cjs <baseline>`: 200 account/date/type scopes; exact analysis and Activity drill-down parity.
- `python tests/v109-quick-actions.py <baseline>`: 24 width/theme combinations; centered title, button bounds, navigation and form opening.
- `python tests/v107-activity-browser.py <baseline>`: activity entry, owner, metadata, reimbursement linking, earnings routing.

Tests ran locally in Node and Chromium; real iPhone Safari and live synchronization were not tested. Ledger, Dashboard content, storage and sync modules are unchanged.

## Install

Make an encrypted backup. Extract this archive into the existing application repository, replacing the corresponding app files. Deploy to the same URL/origin. Close and reopen Folio online to obtain the new service-worker cache. Verify the version indicator shows V10.9. No database reimport is required.
