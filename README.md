<div align="center">

<img src="./assets/app-icon.webp" alt="MoneyRecorder app icon" width="84" />

<h1>MoneyRecorder</h1>

<p>Automatic, on-device expense tracking for Android.</p>

<p>
  <a href="https://github.com/ZENDABISS/MoneyRecorder-Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/ZENDABISS/MoneyRecorder-Releases?style=flat-square&color=111318&label=Latest" alt="Latest Release" />
  </a>
  <a href="https://github.com/ZENDABISS/MoneyRecorder-Releases/releases">
    <img src="https://img.shields.io/github/downloads/ZENDABISS/MoneyRecorder-Releases/total?style=flat-square&color=1F6C9F&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Android-10%2B-346538?style=flat-square&logo=android&logoColor=white" alt="Android 10+" />
  <img src="https://img.shields.io/badge/EN%20%C2%B7%20%E4%B8%AD%E6%96%87%20%C2%B7%20BM%20%C2%B7%20%E6%97%A5%E6%9C%AC%E8%AA%9E-2B3142?style=flat-square" alt="Languages: EN, 中文, BM, 日本語" />
  <img src="https://img.shields.io/badge/Offline-100%25%20Local-956400?style=flat-square" alt="100% Local Offline" />
</p>

<p>
  <a href="https://github.com/ZENDABISS/MoneyRecorder-Releases/releases/latest">
    <img src="https://img.shields.io/badge/Download%20Latest%20APK-GitHub%20Releases-111318?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest APK" />
  </a>
</p>

</div>

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="./assets/screen-ledger-dark.png" alt="Ledger screen" width="205" /><br /><sub><strong>Ledger</strong></sub></td>
    <td align="center"><img src="./assets/screen-insights-dark.png" alt="Insights screen" width="205" /><br /><sub><strong>Insights</strong></sub></td>
    <td align="center"><img src="./assets/screen-budget-dark.png" alt="Budgets screen" width="205" /><br /><sub><strong>Budgets</strong></sub></td>
    <td align="center"><img src="./assets/screen-ledger-light.png" alt="Light Mode screen" width="205" /><br /><sub><strong>Light Mode</strong></sub></td>
  </tr>
</table>

---

## Features

### Auto-Capture
- Reads payment notifications from supported eWallets and banking apps automatically.
- Optional quick-tag popup after each payment so you can confirm or edit the category right away.
- Attach receipt photos from the camera, gallery, or share sheet with on-device OCR.

### Smart Organization
- Auto-categorizes entries locally using merchant history and optional location context.
- Pairs internal transfers (such as bank-to-eWallet top-ups) so moving money isn't counted as spending.
- Supports quick text/voice entry, custom categories, and recurring bills or income.

### Balances, Budgets & Insights
- Tracks balances across multiple wallets, bank accounts, and savings vaults.
- Sets monthly and per-category budgets with remaining daily pace and alerts.
- Breaks down cashflow, category totals, spending trends, and daily activity by week, month, year, or custom date range.

### Private & Offline
- Stores all data locally on your device — no account, no cloud, and no tracking.
- Includes one-tap balance hiding, Dark & Light themes, and 4 languages (`English`, `简体中文`, `Bahasa Melayu`, `日本語`).
- Exports to CSV, supports full JSON backup & restore, and checks this repo for SHA-256 verified updates.

---

## Supported Apps

<details>
<summary><strong>View supported eWallets (11) &amp; Banks (20 brands)</strong></summary>

<br />

**eWallets (11)**

| App | Label |
| :--- | :--- |
| Touch 'n Go eWallet | `TNG` |
| MAE by Maybank2u | `MAE` |
| Grab / GrabPay | `GrabPay` |
| Boost | `Boost` |
| ShopeePay | `ShopeePay` |
| BigPay | `BigPay` |
| Setel | `Setel` |
| Wise | `Wise` |
| Atome | `Atome` |
| Alipay | `Alipay` |
| PayPal | `PayPal` |

**Banks (20 brands)**

| Bank / App | Label |
| :--- | :--- |
| Maybank2u | `Maybank` |
| CIMB OCTO &amp; CIMB Clicks | `CIMB` |
| MyPB by Public Bank | `MyPB` |
| PB engage | `PBE` |
| HLB Connect | `HLB` |
| RHB Mobile Banking | `RHB` |
| AmOnline | `AmBank` |
| GXBank | `GXBank` |
| Boost Bank | `Boost Bank` |
| AEON Bank | `AEON Bank` |
| Ryt Bank | `Ryt Bank` |
| GO by Bank Islam | `Bank Islam` |
| AffinAlways | `Affin` |
| Alliance Online | `Alliance` |
| OCBC Malaysia | `OCBC` |
| UOB TMRW | `UOB` |
| HSBC Malaysia | `HSBC` |
| Standard Chartered | `SCB` |
| myBSN | `BSN` |
| iRakyat | `Bank Rakyat` |

Any other installed bank or payment app can also be enabled in **Settings**.

</details>

---

## Install

1. Download the latest APK from [GitHub Releases](https://github.com/ZENDABISS/MoneyRecorder-Releases/releases/latest) and install it on Android 10+.
2. Grant **Notification Access** and enable the eWallets or banking apps you use.
3. *(Optional)* Enable overlay access for the post-payment quick-tag popup and location for local category suggestions.

---

**Privacy & Releases:** All data stays locally on your device. Updates are verified with SHA-256 via [`MoneyRecorder-version.json`](https://github.com/ZENDABISS/MoneyRecorder-Releases/releases/latest/download/MoneyRecorder-version.json). Source code is kept in a private repository.
