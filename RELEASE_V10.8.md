# Folio V10.8 — Top navigation quick actions

Based on V10.7 Activity and Ownership. The official ownership-corrected JSON database remains unchanged and is not included in this archive.

- Moved the general Add action from the page heading to the fixed top navigation row.
- Added two distinct shortcuts: **+ Activity** opens the general entry form; **+ Earnings** opens the existing earnings event form (interest, dividends, staking and lending).
- Back and forward remain next to each other on the left; the two shortcuts are on the right. At widths of 350px or less, the wordmark is hidden to preserve space.
- With no accounts yet, either shortcut opens account setup first. Existing save, ownership, classification, earnings, vault, sync and dashboard content logic remain unchanged.
- Bumped the asset and service worker cache version to 10.8.

## Upgrade
Back up the existing vault, replace the deployed root-level app files with those in this archive, keep the existing site origin and reload online. No database reimport or reset is needed. Tests and release notes need not be deployed. Close/reopen the installed PWA if the prior version is cached.

## Verification
- Navigation unit test passed (updated expected cache and Add label).
- V10.7 mobile activity regression test passed using the official baseline category registry.
- V10.8 Chromium test passed at 320, 350, 375, 390, 430 and 1000 px in four themes, including both shortcut destinations, back/forward, removal of the old Add button, no overflow and no saved data changes.
- Actual iPhone Safari and live deployment/sync were not tested.
