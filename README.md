# Folio V10.12 — clean deployment

This is the complete production package. It contains no personal data or tests. All V10.11 functionality is retained, with version labels and update handling corrected.

## Upgrade from V10.10 or V10.11
1. Export an encrypted backup from Folio first. Do not clear website data, delete the vault or change the deployment URL.
2. Extract the ZIP. Upload all its files to the existing repository's deployment directory on the same branch and path. Overwrite the existing files. In particular, upload index.html, app.js and sw.js together in the same commit. All five JS dependencies must be present.
3. After the deployment has succeeded, open the usual URL in Safari while online (append `?refresh=10.12` once if there is no query string already). Close and reopen the installed Folio app; use the Update ready · Reload prompt when shown, after saving any unfinished edits. Settings/footer should report V10.12. Appearance should contain Dashboard growth period and Hide zero-balance active accounts.
4. Once verified, remove obsolete RELEASE_V10.7.md through RELEASE_V10.11.md, icon-192-v514.png, icon-512-v514.png and tests/ if present (the tests are development files). GitHub upload does not delete files that are absent from a new ZIP. Keep any deployment configuration or separate encrypted data repository intact.

No JSON import is necessary. This uses the existing origin's encrypted IndexedDB vault and existing synchronization configuration. Do not clear Safari Website Data: it can remove the vault and trusted unlock. If the new version is not visible after redeploying and refreshing, verify the hosting service's active deployment, branch and publish directory; a GitHub commit alone does not prove the live website has updated.

## Files
- index.html: UI, embedded styles, update prompt
- app.js: application and activity logic
- finance.js, v7.js: financial calculations and integrity helpers
- vault.js, sync.js: encrypted storage and synchronization
- sw.js: versioned offline cache
- manifest.webmanifest, icon-192.png, icon-512.png: installed app metadata and icons
- README.md, CHANGELOG.md: documentation (not required at runtime)

## Verification
Node tests against the official ownership-corrected baseline: 11,464 records, 42 accounts, 311 earnings attributions, repeat import, growth calculations for both owners, and metadata round-trip. Chromium UI tests passed for both chart formats, account lifecycle and verification, stale prices, and 32 chart width/theme combinations. Worker logic tested in a simulated environment; real localhost navigation was blocked by the browser environment, so a live service-worker upgrade, installed iPhone app and hosting deployment are not verified. Financial and vault/sync modules are byte-identical to V10.11; only visible version strings changed in app.js. The baseline was not modified.
