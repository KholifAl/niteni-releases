# Changelog

All notable changes to **Niteni** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.9.0] - 2026-12-31

Major pre-1.0 release introducing the **Wallet** system, a redesigned **multi-step Onboarding flow** (incorporating the internal `v0.8.3` onboarding milestone), and **Planning/balance accuracy improvements**.

### Added
- **Wallet Module (`Wallet` Tab):**
  - New **Wallet** tab in the bottom navigation bar (`Home · Wallet · Planning · Analytics · Account`) displaying **Total Money**, **Last Month Carryover**, and **This Month Cash Flow**.
  - 18 preset wallets with built-in logos (Tunai, BCA, BRI, Mandiri, BNI, BSI, SeaBank, Bank Jago, blu, CIMB Niaga, BTN, Permata, GoPay, OVO, DANA, ShopeePay, LinkAja, Tabungan) plus **Custom** wallet creation.
  - **Wallet Detail** screen with opening balance breakdown, total inflow/outflow, net transfers, primary wallet selection, direct balance adjustment, and per-wallet transaction/transfer history.
  - **Wallet-to-Wallet Transfers** with optional admin fee and live ending-balance simulation, without polluting income/expense records on Home, Planning, or Analytics.
  - **Monthly Accumulation Chart & History** (`6M / 12M / All`) to track balance carryover across months.
  - **App-wide Integration:** wallet selector in transaction forms (with **No Wallet** option), wallet labels on transaction rows, search indexing by wallet, **Wallet** column in PDF & Excel (`.xlsx`) exports, Google Drive backup/restore support (schema v5), and a compact **Total Wallet** summary card on the Home screen (Monthly mode).
- **Redesigned Multi-Step Onboarding (from `v0.8.3` + `v0.9.0`):**
  - Streamlined flow: **Name** (validated, 32-char max) → **Feature Intro** (3 short skippable slides) → **Remaining Balance** → **Select Wallets** (with type filter, custom wallet creation, and quick-fill balance) → **Categories** → **Ready**.
  - Decoupled onboarding logic and state into pure Kotlin (`OnboardingEngine`, `OnboardingStore`) with automatic JSON draft persistence and backward compatibility for legacy step names.
  - Added Home **Onboarding Reminder Banner** shown only when the user skips setup, launching directly into `COMPLETE_SETUP` mode.
  - Added `NiteniOnboardingTest` and `NiteniWalletTest` unit test suites.

### Changed
- **Planning & Income Accuracy:**
  - Planning no longer generates synthetic salary transactions; estimated monthly income is stored separately (`budget_cycles.plannedIncome` / `defaultPlannedIncome`) to keep Home clean and avoid double-counting in Wallet balances. Legacy synthetic `"Gaji Bulanan"` entries are migrated automatically on launch.
  - Monthly planned income can now be edited directly from **Planning Settings**.
  - Reversed the Planning progress bar to run from `100%` down to `0%` labeled **Sisa Saldo · X%**.
  - Aligned cycle salary recording dates to the cycle's `anchorDay`.
- **Transaction Form & Account Cleanup:**
  - Renamed the income input label from **Untuk Apa** to **Judul**.
  - Wallet selection on transactions and opening balance can be detached (**No Wallet**).
  - Removed onboarding/opening-balance configuration controls from the Account screen; profile name validation reuses `OnboardingValidator.validateName`.

### Fixed
- **Daily Budget Guardrail (from `v0.8.3`):** Added `HomeDailyBudgetSummary.shouldShowDailyBudget` so the Home screen continues showing the **Atur Rencana Bulanan** prompt until Planning is explicitly completed, even after an opening balance is recorded.

### Technical & Migrations
- Migrated Room database schema **v4 → v5 → v6** (added `wallets` and `wallet_transfers` tables, `transactions.walletId`, and `budget_cycles.plannedIncome`).
- Upgraded Google Drive backup schema to **v5** (backward-compatible with `v1–v4` backups).
- Bumped version to `0.9.0` (`versionCode 5`).

## [0.8.2] - 2026-12-31

### Added
- **Direct In-App Update Download & Install:**
  - Users can now download and install new APK releases directly inside the app via a single **Update Sekarang** action — no browser redirect required.
  - Added download progress indicator, cancel support, APK header/size integrity checks, local cache reuse, and guided Android install permission prompt (*Install unknown apps*) via `FileProvider`.
- **Daily Auto-Update Check (Dashboard Only):**
  - Automatically checks for updates once every 24 hours when opening the Dashboard to keep data usage minimal.
  - Strictly skipped during the Onboarding flow; silent when up to date or offline (failed checks are retried on the next launch).

### Changed
- **Resilient Update Checker:**
  - Switched primary version lookup to a lightweight GitHub web redirect (`releases/latest`) to avoid API rate limits and intermittent failures on mobile networks, with automatic retry and API/`expanded_assets` fallback.
  - Increased connection/read timeouts and disabled HTTP caching for more reliable checks.
- **Cleaner User-Facing Update & Backup Messages:**
  - Simplified the update dialog and removed `(rilis GitHub: v*)` and **Buka GitHub** clutter when already up to date.
  - Replaced technical Google Drive authorization error messages with user-friendly descriptions.

### Removed
- Removed the **Cek Package & SHA-1 APK** diagnostic button, OAuth configuration card, and Google Cloud setup instructions from the Backup & Restore screen so internal details are not exposed to end users.

### Security & Packaging
- Added `REQUEST_INSTALL_PACKAGES` permission and `FileProvider` `updates/` cache path for in-app APK installation.
- Restricted in-app update downloads and HTTP redirects strictly to HTTPS GitHub and `*.githubusercontent.com` hosts.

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
