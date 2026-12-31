<p align="center">
  <img src="assets/logo-icon.png" alt="Niteni Logo" width="96" height="96" />
</p>

<h1 align="center">Niteni</h1>

<p align="center">
  <strong>Offline-first personal finance, cycle-based budgeting, analytics, and reporting for Android.</strong>
</p>

<p align="center">
  <a href="https://github.com/kholifal/niteni-releases/releases/latest">
    <img src="https://img.shields.io/badge/release-v0.9.0-7A1E3A?style=flat-square" alt="Latest Release v0.9.0" />
  </a>
  <img src="https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/license-Proprietary-4A4A4A?style=flat-square" alt="Proprietary License" />
  <!-- vt-badge-start -->
  <a href="https://www.virustotal.com/gui/file/25ca8e04e8d9fcffd27431b03dcbf122661d7e02c37a7acb601cf78b786b9791">
    <img src="https://img.shields.io/badge/VirusTotal-0%2F67%20Clean-brightgreen?style=flat-square&logo=virustotal&logoColor=white" alt="VirusTotal Scan" />
  </a>
  <!-- vt-badge-end -->
</p>

<p align="center">
  <strong>English</strong> | <a href="README.id.md">Bahasa Indonesia</a>
</p>

---

> **Note:** `README.md` and [`CHANGELOG.md`](CHANGELOG.md) are the single source of truth for Niteni documentation and release history. Source code is kept private; this repository hosts official compiled releases, documentation, checksums, and issue tracking.

## Overview

**Niteni** helps you record daily income and expenses, plan cash flow around your actual payday cycle, analyze spending habits, export clean PDF/Excel reports, and optionally back up your data privately to Google Drive.

## Key Features

- **Daily & Monthly Dashboard** - Switch seamlessly between daily and monthly views with an interactive weekly calendar strip, activity dots, summary bento cards, and a daily budget overview.
- **Wallets & Transfers (`Wallet`)** - Track total money, monthly carryover, and cash flow across 18 preset wallets (banks, e-wallets, cash, savings) plus custom wallets, with wallet-to-wallet transfers, optional admin fees, and accumulation charts (`6M / 12M / All`).
- **Smart Cycle-Based Budgeting (`Perencanaan`)** - Set a custom payday anchor day (1–31), choose between **Static** and **Dynamic** daily allowance modes, and manage your budget with 50%–80% living-pool guardrails, weekly envelopes, recurring fixed costs, planned shopping with multi-month recommendations, and over-allocation resolution.
- **Analytics & Mutations** - Explore income and expense breakdowns with an interactive donut chart, category drill-down, and instant search across title, note, category, and amount (including word-prefix filtering).
- **Custom Categories** — Create, edit, and organize income and expense categories with custom colors, Material icons, and default budget-inclusion rules.
- **PDF & Excel (`.xlsx`) Report Export** - Generate daily or monthly financial reports and save them locally or share them directly.
- **Google Drive Cloud Backup & Restore** - Optional backup stored privately in your own Google Drive `appDataFolder` (schema v4, covering transactions, categories, and full budgeting data).
- **Privacy Mode, Updates & Personalization** - Mask Rupiah amounts with one tap, customize your profile name and photo, toggle home widgets, check/download/install updates directly in-app (with automatic daily check), and safely reset all local data with confirmation.

## Download & Installation

1. Go to the [GitHub Releases](https://github.com/kholifal/niteni-releases/releases) page.
2. Download `Niteni-v0.9.0.apk` (and optionally `SHA256SUMS.txt` to verify integrity).
3. On your Android device (**Android 8.0 / API 26 or newer**), allow **Install from unknown sources** for your browser or file manager when prompted.
4. Open the downloaded APK to install Niteni.

### Verify APK Integrity (SHA-256)

**Linux / macOS:**
```bash
sha256sum -c SHA256SUMS.txt
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\Niteni-v0.9.0.apk -Algorithm SHA256
```

Compare the output hash with the value listed in `SHA256SUMS.txt` from the same release.

## Privacy & Data Storage

- **Local-First Storage:** All transactions, categories, and budget plans are stored locally on your device using an on-device Room (SQLite) database.
- **Optional Cloud Backup:** Google Drive backup is strictly opt-in and uses Google Drive's private `appDataFolder` scope, meaning backups are only accessible by Niteni on your Google account.
- **Closed-Source Distribution:** Release APKs are built with R8 code shrinking/obfuscation and signed with Niteni's release key.

## Documentation & Support

- [Changelog](CHANGELOG.md) — Detailed history of releases and changes.
- [Ringkasan Bahasa Indonesia](README.id.md) — Concise Indonesian overview and quick-start guide.
- [Issue Tracker](https://github.com/kholifal/niteni-releases/issues) — Report bugs or request new features using the issue templates.
- [License](LICENSE) — Proprietary software terms.
