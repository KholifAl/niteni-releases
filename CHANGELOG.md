# Changelog

All notable changes to **Niteni** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.1] - 2026-12-30

### Added
- **In-App Update Checker:**
  - Added **Check for Updates** in Settings powered by `GitHubReleaseChecker` against the public `niteni-releases` repository.
  - Displays current app version (`BuildConfig.VERSION_NAME`), detects newer releases with direct APK/release links, shows up-to-date status, and handles network/rate-limit errors gracefully.
  - Added unit tests in `GitHubReleaseCheckerTest`.

### Changed
- Enabled `BuildConfig` generation for accurate runtime version reporting.
- Bumped version to `0.8.1` (`versionCode 2`).

## [0.8.0] - 2026-12-30

Initial public pre-1.0 release of **Niteni** distributed as a signed, R8-obfuscated Android APK.

### Added
- **Dashboard (Daily & Monthly):**
  - Switch between Daily and Monthly summary views with bento summary cards.
  - Interactive weekly calendar strip with expense/income activity indicators and date picker.
  - Quick daily budget overview card linking directly to Planning.
- **Smart Cycle-Based Budgeting (`Perencanaan`):**
  - Guided budget setup popup with custom payday anchor day (1–31).
  - Support for **Static** (`Tetap`) and **Dynamic** (`Dinamis`) daily allowance modes.
  - 50%–80% living-pool guardrails with automatic feedback when savings or shopping exceed realistic bounds.
  - Weekly spending envelopes with prorated tail week and surplus/borrow tracking.
  - Recurring fixed costs, planned shopping items with multi-month recommendations, and over-allocation resolution.
- **Analytics & Mutations:**
  - Interactive category donut chart for both expenses and income.
  - Category drill-down screen and full mutation list filtering.
  - Instant search matching title, note, category, and amount (including word-prefix filtering).
- **Categories Management:**
  - Create, edit, and delete custom income/expense categories with pastel color swatches, Material icons, and default budget-inclusion settings.
- **Reports Export:**
  - Export daily or monthly financial reports as **PDF** or **Excel (`.xlsx`)**.
  - Save directly to device storage or share via Android share sheet (`FileProvider`).
- **Cloud Backup & Restore:**
  - Optional Google Drive backup stored privately in `appDataFolder` (schema v4).
  - Full backup and restore support for categories, transactions, budget cycles, planned items, and ledger entries.
  - Built-in APK SHA-1 fingerprint viewer in Backup & Restore settings for OAuth verification.
- **Onboarding, Privacy & Settings:**
  - First-launch onboarding with animated maroon backdrop and name setup.
  - One-tap privacy mode to mask Rupiah amounts across the app.
  - Editable user profile name and profile photo.
  - Toggles for quick actions, weekly calendar strip, and home budget card.
  - Safe full-data reset dialog requiring explicit confirmation.

### Changed
- Updated Niteni branding assets (`logo_niteni_brand.png` and launcher icons).
- Upgraded local Room database schema to version 4 with migrations preserving existing data.
- Refined navigation transitions, bottom sheets, and summary layouts across Dashboard, Planning, Analytics, Backup & Restore, and Settings.

### Security & Packaging
- Enabled R8 code shrinking, obfuscation, and resource shrinking (`isMinifyEnabled = true`, `isShrinkResources = true`) for release builds.
- Stripped verbose/debug `android.util.Log` calls in release builds via ProGuard rules.
- Added signed release APK packaging (`Niteni-v0.8.0.apk`) accompanied by `SHA256SUMS.txt` for integrity verification.
- Separated public release distribution (`niteni-releases`) from the private Android source repository.
