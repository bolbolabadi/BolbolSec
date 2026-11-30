# افزونه Adobe Acrobat در Chrome؛ عامل پنهان نوشتن ۳۰۰ گیگابایتی روی SSD

![افزونه Adobe Acrobat در Chrome؛ عامل پنهان نوشتن ۳۰۰ گیگابایتی روی SSD](adobe-acrobat-chrome-ssd-3916a5.png)

یک کاربر Windows 11 دریافت Google Chrome در زمان بی‌کاری حجم بالایی روی دیسک می‌نویسد. بررسی‌های او نشان داد Service Worker افزونه Adobe Acrobat PDF در چرخه‌ای endless، فایل‌های CacheStorage را می‌نویسد، پاک می‌کند و دوباره ایجاد می‌کند. حجم تجمعی نوشتن از زمان آخرین راه‌اندازی مجدد بیش از 300GB بود، در حالی که کش تنها 3.5GB داده نگه داشت. پس از حذف افزونه، ثبت Service Worker، پاک‌سازی داده‌های سایت و راه‌اندازی مجدد Chrome، نرخ نوشتن از 730MB در هر پنج دقیقه به 135MB رسید. این رخداد یک آسیب‌پذیری امنیتی کلاسیک نیست. Adobe نیز هنوز درباره گستره مشکل یا وجود نسخه اصلاح‌شده بیانیه‌ای منتشر نکرده است.

[متن کامل](https://bolbolabadi.ir/fa/writeup.php?slug=adobe-acrobat-chrome-ssd-3916a5)

#AdobeAcrobat #GoogleChrome #ServiceWorker #SSD #DiskWrites #BrowserSecurity