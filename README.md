<div align="center">
  <img src="docs/logo.svg" width="110" height="110" alt="Varizban Logo" />
  <h1>Varizban &nbsp;|&nbsp; واریزبان</h1>
  <p>
    <strong>Instant, Privacy-First Bank Deposit Announcer for Bale Messenger</strong><br />
    <strong>دستیار هوشمند و ۱۰۰٪ لوکال اعلام آنی واریزی‌های بانکی در پیام‌رسان بله</strong>
  </p>

  <p>
    <a href="https://github.com/neeM4c/varizban/releases/latest">
      <img src="https://img.shields.io/badge/Download_Trial_APK-v1.9.2-10B981?style=for-the-badge&logo=android&logoColor=white" alt="Download Trial APK" />
    </a>
    <img src="https://img.shields.io/badge/Android-8.0%2B_(API_26)-3730A3?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0+" />
    <img src="https://img.shields.io/badge/Free_Trial-3_Deposit_SMS-F59E0B?style=for-the-badge" alt="3 Free SMS Trial" />
    <img src="https://img.shields.io/badge/Privacy-100%25_On--Device-161530?style=for-the-badge" alt="100% On-Device" />
    <img src="https://img.shields.io/badge/License-Proprietary-DC2626?style=for-the-badge" alt="Proprietary" />
  </p>
</div>

---

## Notice: Proprietary Trial Showcase / توجه: نسخه آزمایشی تجاری (غیرمتن‌باز)

> **English:** Varizban is a **commercial, closed-source** Android application. This repository serves exclusively as the official showcase, visual preview, and **3-SMS Free Trial APK** download hub. Unlimited usage (6-month, 1-year, and lifetime plans) is activated inside the app.
>
> **فارسی:** اپلیکیشن **واریزبان** یک محصول تجاری و **غیرمتن‌باز (Proprietary)** است و سورس‌کد آن در این مخزن منتشر نمی‌شود. این صفحه صرفاً برای **معرفی رسمی، مشاهده تصاویر واقعی برنامه و دانلود نسخه تستی رایگان (شامل ۳ پیامک واریزی هدیه)** ایجاد شده است؛ برای استفاده نامحدود پس از تست، اشتراک ۶ ماهه، ۱ ساله یا دائمی از داخل برنامه قابل تهیه است.

---

## Overview & How It Works / معرفی و نحوه عملکرد

### English
**Varizban** eliminates the hassle of sharing bank cards or checking SMS inboxes for stores, clinics, galleries, and sales teams. Whenever a customer deposits money into your business account, Varizban detects the bank SMS (or notification) **100% locally on your phone**, strips your private account balance, applies your custom filters, and posts a clean, formatted receipt to your **Bale Messenger** group in seconds.

### فارسی
**واریزبان** برای فروشگاه‌ها، گالری‌ها، مطب‌ها و تیم‌های فروش طراحی شده است تا بدون نیاز به اشتراک‌گذاری گوشی مدیر یا افشای موجودی حساب، تیم فروش در همان لحظه از واریز وجه مشتری باخبر شود. برنامه پیامک (یا اعلان) بانکی را **به‌صورت ۱۰۰٪ محلی روی گوشی خودتان** تحلیل می‌کند، **موجودی حساب را کاملاً مخفی نگه می‌دارد**، قوانین فیلترینگ شما را اعمال می‌کند و رسید مرتب واریز را در چند ثانیه به گروه یا کانال **بله** ارسال می‌نماید.

```
Bank SMS / Notification  ──▶  Local Dynamic Parser  ──▶  Balance Redaction & Filter Rules  ──▶  Bale Group Bot
 پیامک یا اعلان بانکی            موتور تحلیل محلی              حذف موجودی و بررسی قوانین              ارسال به گروه بله
```

---

## Screenshots / تصاویر واقعی برنامه

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/screenshots/filter-rules.jpg" width="210" alt="Filter & Per-Bank Rules" /><br />
      <strong>Per-Bank Filter Rules</strong><br />
      <sub>قوانین اختصاصی هر بانک و بخش‌های جمع‌شونده</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/manual-review.jpg" width="210" alt="Manual Review Queue" /><br />
      <strong>Manual Review Queue</strong><br />
      <sub>صف بررسی دستی پیامک‌های نیازمند تأیید</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/bale-settings.jpg" width="210" alt="Bale Bot Settings" /><br />
      <strong>Bale Bot Setup</strong><br />
      <sub>اتصال رمزنگاری‌شده به ربات و گروه بله</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/general-settings.jpg" width="210" alt="General Settings & Font Slider" /><br />
      <strong>General & Font Scale</strong><br />
      <sub>اسلایدر گرافیکی ۶ مرحله‌ای فونت و قفل بیومتریک</sub>
    </td>
  </tr>
</table>

---

## Key Features / امکانات کلیدی

| Feature (EN) | قابلیت (FA) |
| :--- | :--- |
| **Dynamic Iranian Bank Engine** (Mellat, BluBank, Melli, Saderat, Tejarat, Saman + Custom Banks & Live Tester) | **موتور هوشمند بانک‌های ایرانی** (ملت، بلوبانک، ملی، صادرات، تجارت، سامان + افزودن بانک دلخواه و تست زنده) |
| **Per-Bank & Named-Account Filtering** (e.g. BluBank named accounts, min/max amount, quiet hours, Dry Run) | **فیلترینگ اختصاصی هر بانک** (پشتیبانی از حساب‌های نام‌دار بلوبانک، کف و سقف مبلغ، ساعات سکوت و حالت آزمایشی) |
| **Strict Privacy & Balance Masking** (100% on-device Room DB, Android Keystore AES-256-GCM, zero telemetry) | **حریم خصوصی مطلق و مخفی‌سازی موجودی** (ذخیره‌سازی ۱۰۰٪ محلی، رمزنگاری با Android Keystore، بدون ارسال دیتا به سرور ما) |
| **Bale Group ID Auto-Discovery** & Custom Message Templates (`{مبلغ}`, `{بانک}`, `{زمان}`, `{شناسه}`, `{کارت}`) | **یافتن خودکار شناسه عددی گروه بله** و قالب‌ساز دلخواه پیام خروجی |
| **Anti-Duplicate & Manual Review Queue** (Prevents double-posting SMS + push notifications) | **ضدتکرار هوشمند و صف بررسی دستی** (جلوگیری از ارسال تکراری پیامک و نوتیفیکیشن هم‌زمان) |
| **Biometric App Lock & 6-Level Animated Font Slider** | **قفل اثرانگشت/پین گوشی و اسلایدر ۶ مرحله‌ای اندازه فونت** |

---

## Trial Download & Setup / دانلود نسخه تستی و راهنمای نصب

1. **Download / دانلود:** Get the latest signed trial APK from [**GitHub Releases**](https://github.com/neeM4c/varizban/releases/latest) (`Varizban-v1.9.2-release-signed.apk`).
2. **Trial Quota / سهمیه رایگان:** Includes **3 free deposit announcements** so you can test the full workflow with your real bank SMS and Bale group before purchasing a plan.
3. **Xiaomi / Android 13–16 Note (Sideloaded APK):**
   - If Android shows *"App was denied access to SMS"*, open **App Info (تنظیمات گوشی)** → tap **⋮ (top-right)** → **Allow restricted settings**, then grant SMS permission. *(Apps installed from Cafe Bazaar do not require this step.)*
   - Enable **Autostart** and set **Battery Saver** to *No restrictions* for instant background delivery.

---

## Contact & Support / پشتیبانی و ارتباط

- **Telegram / تلگرام:** [@neeMac](https://t.me/neeMac)
- **Bug Reports / گزارش خطا:** [Open an Issue](https://github.com/neeM4c/varizban/issues/new/choose)
- **License / مجوز:** Proprietary Commercial Software — See [LICENSE](LICENSE).
