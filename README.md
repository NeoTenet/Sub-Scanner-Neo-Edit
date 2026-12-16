<div align="center">

<!-- Replace the path below with your logo or banner image if uploaded to the repo -->
<!-- <img src="assets/logo.png" alt="NeoTenet V2Ray Sub Scanner" width="110" /> -->

# ⚡ NeoTenet V2Ray Sub Scanner

**Fast, Real-Tunnel V2Ray Subscription Scanner & Exit-IP Geo-Verifier for Windows**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=for-the-badge&logo=windows)](https://github.com/USERNAME/REPO/releases)
[![Release](https://img.shields.io/github/v/release/USERNAME/REPO?style=for-the-badge&color=ff6b1a&label=Latest%20Release)](https://github.com/USERNAME/REPO/releases/latest)
[![License](https://img.shields.io/badge/License-Freeware%20(Closed%20Source)-111111?style=for-the-badge)](#license)
[![Telegram](https://img.shields.io/badge/Telegram-@NeoTenet-26A5E4?style=for-the-badge&logo=telegram)](https://t.me/NeoTenet)

<p>
  <a href="#-english"><b>🇬🇧 English</b></a> •
  <a href="#-فارسی"><b>🇮🇷 فارسی</b></a> •
  <a href="https://github.com/USERNAME/REPO/releases/latest"><b>⬇️ Download Setup</b></a> •
  <a href="https://t.me/NeoTenet"><b>📢 Telegram Channel</b></a>
</p>

</div>

---

## 🇬🇧 English

### Overview

**NeoTenet V2Ray Sub Scanner** is a native Windows desktop application built to scan, filter, and verify V2Ray subscription links through an actual **Xray-core** tunnel. Instead of relying on unreliable ping-only checks, it routes traffic through each candidate config to measure real latency and detect the true **Exit IP** and **Country**, then exports clean, deduplicated lists sorted by country.

> **Preview:** Add a screenshot of your app in `assets/preview.png` and uncomment the line below.
> <!-- ![App Preview](assets/preview.png) -->

---

### ✨ Key Features

* **Two-Stage Real Verification** — Fast concurrent TCP pre-check followed by real `Xray-core` tunnel verification with Exit-IP GeoIP lookup (`ip-api.com` with `ipwho.is` automatic fallback).
* **Smart Deduplication** — Strips duplicate configs before testing and deduplicates results by unique **Exit IP**, keeping only the lowest-latency config per server.
* **Zero Config Tampering** — Preserves the original protocol, transport parameters, and remarks (`#name`) from your subscriptions exactly as-is.
* **Flexible Subscription Inputs** — Supports Raw links, Base64-encoded subscriptions, direct GitHub file URLs, and full GitHub repository links (automatically discovers `.txt` files).
* **Live Real-Time Export** — Automatically updates combined and per-country `.txt` output files during the scan, even if you stop early.
* **1-Click Xray-Core Installer** — Automatically downloads and sets up the latest official `xray.exe` right from the app.
* **Modern Neo-Brutalism UI** — Includes **Light / Dark Mode**, 5 customizable accent colors, 3 layout density presets (`Compact`, `Cozy`, `Roomy`), live terminal logs, and country management.
* **Auto-Scan Scheduler** — Configurable scan interval, timeout, concurrency (`10–300`), and custom output directory.

---

### 🔌 Supported Protocols & Transports

| Category | Supported Options |
| :--- | :--- |
| **Protocols** | `VLESS`, `VMess`, `Trojan`, `Shadowsocks (SS)`, `Hysteria2 (hy2)` |
| **Transports** | `TCP (Raw / HTTP)`, `WebSocket (WS)`, `XHTTP / SplitHTTP`, `HTTPUpgrade`, `gRPC`, `HTTP/2 (H2)` |
| **Security** | `Reality`, `TLS`, `None` |

---

### ⬇️ Download & Installation

> This project is distributed as a **free closed-source binary** for Windows. Source code is not published in this repository.

1. Go to the [**Releases**](https://github.com/USERNAME/REPO/releases/latest) page.
2. Download **`V2RaySubScanner_Setup.exe`**.
3. Run the installer and follow the setup wizard (no admin privileges required).
4. Launch **V2Ray Sub Scanner** from your Desktop or Start Menu.

**System Requirements:** Windows 10 / 11 (64-bit) with internet connection.

---

### 🚀 Quick Start

1. Click **Download Xray Core** on the Dashboard (one-time setup) until the top badge shows `XRAY: READY ✓`.
2. Open the **Links** tab and paste your subscription URLs or GitHub repository links (one per line).
3. Click **▶ Scan** to begin real-tunnel testing and monitor progress in **Logs** or **Countries**.
4. Click **Open Output Folder** on the Dashboard to access your verified config files.

---

### 📂 Output Structure

By default, results are saved to `Documents\V2Ray_Scanner_Output`:

```text
V2Ray_Scanner_Output/
├── All_Countries_NeoTenet.txt      # All verified configs grouped & sorted by ping
└── By_Country/
    ├── NL_NeoTenet.txt             # Netherlands verified configs
    ├── DE_NeoTenet.txt             # Germany verified configs
    └── ...
```

---

### 📜 License

**All Rights Reserved — Proprietary Freeware.**
You may download and use the official compiled installer (`V2RaySubScanner_Setup.exe`) for personal use free of charge. Reverse engineering, decompiling, modifying, or redistributing modified copies without permission from **NeoTenet** is prohibited.

---

<div dir="rtl">

## 🇮🇷 فارسی

### معرفی برنامه

**NeoTenet V2Ray Sub Scanner** یک نرم‌افزار دسکتاپ ویندوزی برای اسکن، فیلتر و راستی‌آزمایی واقعی کانفیگ‌های V2Ray است. این برنامه به‌جای پینگ‌های نمایشی و غیرواقعی، هر کانفیگ را از طریق هسته اصلی **Xray-core** تونل می‌کند، **آی‌پی خروجی واقعی (Exit IP)** و **کشور دقیق** آن را تشخیص می‌دهد و در نهایت کانفیگ‌های سالم را بدون تکرار و تفکیک‌شده بر اساس کشور ذخیره می‌کند.

---

### ✨ ویژگی‌های کلیدی

* **تست واقعی دو مرحله‌ای:** ابتدا بررسی سریع اتصال (TCP Precheck) و سپس تست واقعی عبور ترافیک از داخل هسته `Xray-core` با تشخیص کشور از روی Exit IP واقعی (پشتیبانی از `ip-api.com` و پشتیبان خودکار `ipwho.is`).
* **حذف هوشمند تکراری‌ها:** حذف کانفیگ‌های تکراری قبل از تست و فیلتر کردن بر اساس **Exit IP یکتا** در خروجی (نگه‌داشتن سریع‌ترین کانفیگ برای هر سرور).
* **حفظ کامل کانفیگ اصلی:** هیچ تغییری در پروتکل، تنظیمات یا اسم اصلی کانفیگ‌ها اعمال نمی‌شود و دقیقاً همان کانفیگ سالم موجود در ساب ذخیره می‌گردد.
* **پشتیبانی از انواع لینک ساب:** ساب‌های متنی (Raw)، ساب‌های کدگذاری‌شده (Base64)، لینک مستقیم فایل‌های گیت‌هاب و لینک کامل مخازن گیت‌هاب (شناسایی خودکار فایل‌های `.txt`).
* **ذخیره‌سازی زنده (Real-Time):** هم‌زمان با پیدا شدن کانفیگ‌های سالم در طول اسکن، فایل‌های خروجی فوراً آپدیت می‌شوند.
* **نصب خودکار Xray-Core:** دانلود و آماده‌سازی آخرین نسخه رسمی `xray.exe` تنها با یک کلیک از داخل برنامه.
* **رابط کاربری مدرن Neo-Brutalism:** دارای حالت **شب و روز (Dark / Light)**، انتخاب رنگ تم (۵ رنگ)، تنظیم تراکم چیدمان، لاگ زنده ترمینال و مدیریت لیست کشورها.
* **تنظیمات کامل اسکنر:** قابلیت تنظیم بازه اسکن خودکار، تایم‌اوت، تعداد ترد هم‌زمان (`10` تا `300`) و مسیر دلخواه ذخیره خروجی‌ها.

---

### 🔌 پروتکل‌ها و ترنسپورت‌های پشتیبانی‌شده

| دسته‌بندی | موارد پشتیبانی‌شده |
| :--- | :--- |
| **پروتکل‌ها** | `VLESS`, `VMess`, `Trojan`, `Shadowsocks (SS)`, `Hysteria2 (hy2)` |
| **ترنسپورت‌ها** | `TCP (Raw / HTTP)`, `WebSocket (WS)`, `XHTTP / SplitHTTP`, `HTTPUpgrade`, `gRPC`, `HTTP/2 (H2)` |
| **امنیت** | `Reality`, `TLS`,
