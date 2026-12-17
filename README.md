<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0b1a,50:5b21b6,100:06b6d4&height=220&section=header&text=SUB%20SCANNER&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=NEO%20EDIT%20%E2%80%A2%20Real%20Xray%20Exit-IP%20Verifier%20for%20Windows&descAlignY=60&descSize=16&animation=fadeIn" alt="Sub Scanner Neo Edit Banner"/>

<img width="1203" height="717" alt="image" src="https://github.com/user-attachments/assets/3a530399-6b85-4359-87f2-b877d74a802e" />


<a href="https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=17&duration=2800&pause=900&color=A855F7&center=true&vCenter=true&width=680&lines=Real+Xray-Core+Tunnel+Verification+%E2%9A%A1;Accurate+Exit-IP+%26+Country+Detection+%F0%9F%8C%8D;Zero+Duplicates+%E2%80%A2+Original+Configs+Preserved+%F0%9F%94%92;Built+for+Windows+10+%26+11+by+NeoTenet+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

<p>
  <a href="https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases">
    <img src="https://img.shields.io/github/v/release/NeoTenet/Sub-Scanner-Neo-Edit?include_prereleases&style=for-the-badge&color=7c3aed&label=RELEASE" alt="Release" />
  </a>
  <a href="https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases">
    <img src="https://img.shields.io/github/downloads/NeoTenet/Sub-Scanner-Neo-Edit/total?style=for-the-badge&color=0891b2&label=DOWNLOADS" alt="Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/Closed%20Source-Freeware-dc2626?style=for-the-badge" alt="Freeware" />
  <a href="https://t.me/NeoTenet">
    <img src="https://img.shields.io/badge/Telegram-@NeoTenet-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
</p>

<br/>

<a href="https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases">
  <img src="https://img.shields.io/badge/%E2%AC%87%EF%B8%8F%20%20DOWNLOAD%20INSTALLER%20(SETUP.EXE)%20%20-7c3aed?style=for-the-badge&logo=windows&logoColor=white" height="40" alt="Download Setup" />
</a>

<br/><br/>

<p>
  <a href="#-english-documentation"><b>🇬🇧 English</b></a> &nbsp;•&nbsp;
  <a href="#-راهنمای-فارسی"><b>🇮🇷 فارسی</b></a> &nbsp;•&nbsp;
  <a href="#-supported-protocols--transports"><b>🔌 Protocols</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases"><b>📦 Releases</b></a> &nbsp;•&nbsp;
  <a href="https://t.me/NeoTenet"><b>📢 Channel</b></a>
</p>

</div>

---

## 🇬🇧 English Documentation

> **Sub Scanner — Neo Edit** is a high-speed Windows desktop scanner that validates V2Ray subscriptions through a **real Xray-core tunnel**, detects each node's **true Exit IP & Country**, eliminates duplicate servers, and exports clean, untouched configs live during the scan.

<!-- Upload your screenshot to assets/preview.png and uncomment below:
<div align="center">
  <img src="assets/preview.png" alt="Sub Scanner Neo Edit UI" width="88%" />
</div>
-->

### ⚡ Core Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔬 Real Two-Stage Verification</h4>
      Fast async TCP pre-check filters dead endpoints first, then real traffic passes through <code>xray.exe</code> to verify genuine connectivity, real latency, and true Exit IP.
    </td>
    <td width="50%" valign="top">
      <h4>🧹 Smart Exit-IP Deduplication</h4>
      Removes duplicate configs before scanning and deduplicates verified nodes by unique <b>Exit IP</b> — automatically keeping only the fastest config per server.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔒 Zero Config Tampering</h4>
      Preserves every working config's exact original protocol, parameters, and <code>#remark</code> name untouched. Brand tags apply only to exported <code>.txt</code> filenames.
    </td>
    <td width="50%" valign="top">
      <h4>🌐 Universal Sub & Repo Parser</h4>
      Accepts Raw links, Base64 subscriptions, direct GitHub raw/blob links, and full GitHub repositories (automatically discovers all <code>.txt</code> files).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>💾 Live Atomic Export</h4>
      Output files update in real time as working configs are found — even if you hit <b>Stop &amp; Save</b> mid-scan, every verified result is already safely written.
    </td>
    <td width="50%" valign="top">
      <h4>🎨 Neo-Brutalism Desktop UI</h4>
      Features <b>Dark / Light Mode</b>, 5 accent colors, 3 layout densities, live terminal logs, 1-click <code>Xray-core</code> installer, and built-in country management.
    </td>
  </tr>
</table>

---

### 🔄 Verification Pipeline

| Stage | Process | Result |
| :---: | :--- | :--- |
| **01** | **Fetch & Deduplicate** | Parses Raw, Base64, and GitHub Repos; strips broken or duplicate configs before testing |
| **02** | **Async TCP Pre-Check** | Rapidly filters unreachable hosts using configurable concurrency (`10`–`300`) |
| **03** | **Real Xray-Core Tunnel** | Routes requests through `xray.exe` to verify Exit IP & Country (`ip-api.com` + `ipwho.is` fallback) |
| **04** | **Live Geo Export** | Groups unique Exit IPs by country, sorts by lowest ping, and saves live `.txt` files |

---

### 🔌 Supported Protocols & Transports

<div align="center">

| Layer | Supported Standards |
| :---: | :--- |
| **Protocols** | ![VLESS](https://img.shields.io/badge/VLESS-7c3aed?style=flat-square) ![VMess](https://img.shields.io/badge/VMess-6d28d9?style=flat-square) ![Trojan](https://img.shields.io/badge/Trojan-0284c7?style=flat-square) ![Shadowsocks](https://img.shields.io/badge/Shadowsocks-0891b2?style=flat-square) ![Hysteria2](https://img.shields.io/badge/Hysteria2-059669?style=flat-square) |
| **Transports** | ![TCP](https://img.shields.io/badge/TCP%20%2F%20Raw-334155?style=flat-square) ![WS](https://img.shields.io/badge/WebSocket-334155?style=flat-square) ![XHTTP](https://img.shields.io/badge/XHTTP%20%2F%20SplitHTTP-334155?style=flat-square) ![HTTPUpgrade](https://img.shields.io/badge/HTTPUpgrade-334155?style=flat-square) ![gRPC](https://img.shields.io/badge/gRPC-334155?style=flat-square) ![H2](https://img.shields.io/badge/HTTP%2F2-334155?style=flat-square) |
| **Security** | ![Reality](https://img.shields.io/badge/XTLS%20Reality-ea580c?style=flat-square) ![TLS](https://img.shields.io/badge/TLS-16a34a?style=flat-square) ![None](https://img.shields.io/badge/None-64748b?style=flat-square) |

</div>

---

### 📦 Download & Quick Start

1. Open the [**Releases Page**](https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases) and download **`V2RaySubScanner_Setup.exe`**.
2. Run the installer (Windows 10/11 x64 — no administrator privileges needed).
3. Launch **V2Ray Sub Scanner** and click **`Download Xray Core`** on the Dashboard until the top badge turns **`XRAY: READY ✓`**.
4. Open the **`Links`** tab, paste your subscription URLs or GitHub repository links (one per line), and click **`▶ Scan`**.
5. Click **`Open Output Folder`** anytime to access your verified lists:

```text
Documents/V2Ray_Scanner_Output/
├── All_Countries_NeoTenet.txt       # Combined list grouped by country & sorted by ping
└── By_Country/
    ├── NL_NeoTenet.txt              # Netherlands unique Exit-IP configs
    ├── DE_NeoTenet.txt              # Germany unique Exit-IP configs
    ├── US_NeoTenet.txt              # United States unique Exit-IP configs
    └── ...
```

<details>
<summary><b>❓ FAQ & Troubleshooting (Click to expand)</b></summary>
<br/>

* **Why is the source code not in this repository?**
  This software is released as a free **closed-source** Windows application. Official builds are published exclusively in the [Releases](https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases) section.
* **Windows SmartScreen shows a warning on first launch — is it safe?**
  Yes. Independent unsigned installers commonly trigger SmartScreen on Windows. Click **More info → Run anyway** (only download from the official GitHub Releases link above).
* **Can I stop a scan early without losing results?**
  Yes. Every batch of verified configs is written live, and clicking **■ Stop & Save** cleanly halts workers and preserves all verified countries.

</details>

---

<div dir="rtl">

## 🇮🇷 راهنمای فارسی

> **Sub Scanner — Neo Edit** یک نرم‌افزار دسکتاپ سریع و اختصاصی برای ویندوز است که لینک‌های ساب V2Ray را از طریق **تونل واقعی Xray-core** تست می‌کند، **آی‌پی خروجی واقعی (Exit IP)** و **کشور دقیق** هر کانفیگ را تشخیص می‌دهد و لیست‌های سالم و بدون تکرار را به‌صورت زنده ذخیره می‌کند.

### ⚡ ویژگی‌های کلیدی

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🔬 تست واقعی دو مرحله‌ای</h4>
      ابتدا کانفیگ‌های خاموش با پیش‌بررسی سریع TCP حذف می‌شوند و سپس ترافیک واقعی از داخل <code>xray.exe</code> عبور می‌کند تا پینگ واقعی و کشور دقیق تایید شود.
    </td>
    <td width="50%" valign="top">
      <h4>🧹 حذف هوشمند IPهای تکراری</h4>
      کانفیگ‌های تکراری قبل از تست حذف می‌شوند و در خروجی نیز بر اساس <b>Exit IP یکتا</b> فیلتر می‌گردند تا فقط سریع‌ترین کانفیگ هر سرور ذخیره شود.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔒 حفظ کامل ساختار و اسم اصلی</h4>
      پروتکل، تنظیمات و اسم (<code>#remark</code>) اصلی کانفیگ‌ها بدون کوچک‌ترین دستکاری حفظ می‌شود و نام <code>NeoTenet</code> فقط روی اسم فایل‌های خروجی اعمال می‌گردد.
    </td>
    <td width="50%" valign="top">
      <h4>🌐 پشتیبانی از انواع ساب و ریپو</h4>
      پشتیبانی کامل از لینک‌های متنی (Raw)، ساب‌های Base64، لینک مستقیم فایل‌های گیت‌هاب و آدرس کامل مخازن گیت‌هاب (استخراج خودکار فایل‌های <code>.txt</code>).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>💾 ذخیره‌سازی زنده (Real-Time)</h4>
      هم‌زمان با پیدا شدن کانفیگ‌های سالم در طول اسکن، فایل‌های خروجی فوراً آپدیت می‌شوند و حتی با توقف دستی، تمام نتایج تا آن لحظه ذخیره هستند.
    </td>
    <td width="50%" valign="top">
      <h4>🎨 رابط کاربری مدرن Neo-Brutalism</h4>
      دارای حالت <b>شب و روز</b>، ۵ رنگ تم قابل تغییر، ۳ حالت چیدمان، ترمینال لاگ زنده، دانلود خودکار <code>Xray-core</code> با یک کلیک و مدیریت لیست کشورها.
    </td>
  </tr>
</table>

---

### 📦 دانلود و راهنمای شروع سریع

1. وارد صفحه [**انتشارها (Releases)**](https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases) شوید و فایل نصبی **`V2RaySubScanner_Setup.exe`** را دانلود کنید.
2. فایل نصبی را اجرا کنید (سازگار با ویندوز ۱۰ و ۱۱ نسخه ۶۴ بیتی — بدون نیاز به دسترسی ادمین).
3. پس از اجرای برنامه، در صفحه **Dashboard** روی دکمه **`Download Xray Core`** کلیک کنید تا نشانگر بالای صفحه به **`XRAY: READY ✓`** تغییر کند.
4. وارد تب **`Links`** شوید، لینک ساب‌ها یا مخازن گیت‌هاب خود را (هر لینک در یک خط) وارد کنید و دکمه **`▶ Scan`** را بزنید.
5. برای مشاهده فایل‌های تفکیک‌شده بر اساس کشور، در صفحه اصلی روی **`Open Output Folder`** کلیک کنید.

### 📂 ساختار پوشه خروجی

</div>

```text
Documents/V2Ray_Scanner_Output/
├── All_Countries_NeoTenet.txt       # تمام کانفیگ‌های سالم تفکیک‌شده بر اساس کشور و مرتب‌شده بر اساس پینگ
└── By_Country/
    ├── NL_NeoTenet.txt              # کانفیگ‌های یکتا و سالم هلند
    ├── DE_NeoTenet.txt              # کانفیگ‌های یکتا و سالم آلمان
    ├── US_NeoTenet.txt              # کانفیگ‌های یکتا و سالم آمریکا
    └── ...
```

<div dir="rtl">

<details>
<summary><b>❓ سوالات متداول (برای مشاهده کلیک کنید)</b></summary>
<br/>

* **چرا سورس‌کد در مخزن قرار داده نشده است؟**
  این برنامه به‌صورت **رایگان و غیرمتن‌باز (Closed-Source)** منتشر می‌شود و فایل نصبی رسمی آن فقط از بخش [Releases](https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases) قابل دریافت است.
* **اگر وسط اسکن دکمه Stop را بزنم کانفیگ‌های پیداشده پاک می‌شوند؟**
  خیر؛ فایل‌ها هم‌زمان با اسکن به‌صورت زنده ذخیره می‌شوند و با زدن **■ Stop & Save** آخرین لیست سالم بدون افت اطلاعات ذخیره می‌ماند.
* **اگر ویندوز موقع نصب پیام SmartScreen نشان داد چکار کنم؟**
  به دلیل نداشتن امضای دیجیتال پولی، ویندوز روی فایل‌های نصبی مستقل این پیام را نشان می‌دهد. روی **More info ← Run anyway** کلیک کنید.

</details>

---

### 📜 لایسنس و حقوق نشر

**تمامی حقوق محفوظ است — Freeware (Closed-Source).**
دانلود و استفاده شخصی از فایل نصبی رسمی (`V2RaySubScanner_Setup.exe`) کاملاً رایگان است. هرگونه مهندسی معکوس، دیکامپایل، دستکاری فایل‌های اجرایی یا انتشار مجدد نسخه تغییریافته بدون اجازه **NeoTenet** مجاز نیست.

</div>

---

<div align="center">

### 📢 Stay Connected

<a href="https://t.me/NeoTenet">
  <img src="https://img.shields.io/badge/Join%20Telegram%20Channel-@NeoTenet-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Join NeoTenet" />
</a>
<a href="https://github.com/NeoTenet/Sub-Scanner-Neo-Edit/releases">
  <img src="https://img.shields.io/badge/Get%20Latest%20Version-Releases-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="Releases" />
</a>

<br/><br/>

<sub>Made with ⚡ by <b><a href="https://t.me/NeoTenet">NeoTenet</a></b> • All Rights Reserved</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,50:5b21b6,100:0d0b1a&height=110&section=footer" alt="Footer"/>

</div>
