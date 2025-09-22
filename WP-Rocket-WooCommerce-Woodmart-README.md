# WP Rocket Optimization — WooCommerce + Woodmart (FA/EN)

> Import file: **wp-rocket-settings-komakyadak.com-2025-09-22-a4039b62d62e.json**

---

## 🇮🇷 راهنما (فارسی)

این پیکربندی برای یک سایت ووکامرسی با قالب **Woodmart** و صفحه‌ساز **Elementor** بهینه‌سازی شده و با رعایت موارد زیر، سرعت لود و Core Web Vitals را بهبود می‌دهد، بدون اینکه قابلیت ایجکسی «افزودن به سبد خرید» از کار بیفتد.

### نکات کلیدی
- **عدم تاخیر/تعویق اسکریپت‌های سبد خرید**: فایل‌های `wc-add-to-cart` و `wc-cart-fragments` از Defer و Delay خارج شده‌اند تا دکمه‌های «افزودن به سبد» و مینی‌کارت همیشه درست کار کنند.
- **jQuery خارج از Defer/Delay** برای جلوگیری از بریک‌شدن اسکریپت‌های قدیمی قالب/افزونه‌ها.
- **سفید‌لیست RUCSS (حذف CSS بی‌استفاده)** برای کلاس‌های پویا در ووکامرس/وودمارت/المنتور تا استایل‌های حالت‌دار حذف نشوند.
- **استثناهای Lazyload** برای تصاویر گالری محصول، اسلایدرها و لوگو جهت بهبود LCP و جلوگیری از FOUC.
- **کش موبایل فعال** و **وب‌پی (WebP) در کش** برای بهینه‌سازی تحویل تصویر.
- **بدون ادغام فایل‌های JS/CSS** (Concat) با توجه به HTTP/2/3؛ از مینیفای استفاده شده است.

### نحوه ایمپورت
1. وارد **WP Rocket → Tools → Import/Export** شوید.
2. فایل **wp-rocket-settings-komakyadak.com-2025-09-22-a4039b62d62e.json** را آپلود و Import کنید.
3. کش را پاکسازی کرده و صفحه محصول و دسته را تست کنید (افزودن به سبد، مینی‌کارت، کوییک‌شاپ).

### اگر مشکلی دیدید
- اگر دکمه‌های ایجکسی کار نکرد، نام اسکریپت/هندل مربوط به قالب را به لیست‌های **Delay/Defer Exclusions** اضافه کنید (مانند `woodmart`, `wd-add-to-cart`, `wd-quick-shop`).  
- اگر بخشی از استایل‌ها از بین رفت، کلاس/سِلکتور را به **RUCSS Safelist** اضافه کنید (مثلاً `.elementor-sticky--active`, `.wd-active`, `.added`).

---

## 🇬🇧 Guide (English)

This configuration targets a **WooCommerce** store using **Woodmart** + **Elementor**, tuned for speed and CWVs while **keeping AJAX add-to-cart intact**.

### Highlights
- **Cart/Fragments not deferred or delayed** (`wc-add-to-cart`, `wc-cart-fragments`) so add‑to‑cart & mini‑cart remain reliable.
- **jQuery excluded** from Defer/Delay to avoid legacy breakage.
- **RUCSS Safelist** includes dynamic classes from WooCommerce/Woodmart/Elementor to prevent accidental CSS removal.
- **Lazyload exclusions** for product gallery, sliders, and logo to improve LCP and avoid layout shifts.
- **Mobile cache enabled** and **WebP cached** for lighter image delivery.
- **No JS/CSS concatenation**, only minification (better for HTTP/2/3).

### How to import
1. Go to **WP Rocket → Tools → Import/Export**.
2. Upload **wp-rocket-settings-komakyadak.com-2025-09-22-a4039b62d62e.json** and import.
3. Purge cache; test product and category pages (add‑to‑cart, mini‑cart, quick‑shop).

### Troubleshooting
- If AJAX cart breaks, add your theme’s handles into **Delay/Defer Exclusions** (e.g., `woodmart`, `wd-add-to-cart`, `wd-quick-shop`).  
- If styles go missing, add the selector to the **RUCSS Safelist** (e.g., `.elementor-sticky--active`, `.wd-active`, `.added`).

---

### Notes
- Filename follows WP Rocket’s convention: `wp-rocket-settings-<domain>-YYYY-MM-DD-<hash>.json` so the plugin can import it smoothly.
- After any theme/plugin update, consider re‑testing and re‑generating critical CSS, then purge cache.
