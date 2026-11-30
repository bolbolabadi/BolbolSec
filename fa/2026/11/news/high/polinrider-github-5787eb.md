# بدافزار PolinRider در ۳۷۵ مخزن GitHub: وقتی اجرای تست، کد شما را اجرا می‌کند

![بدافزار PolinRider در ۳۷۵ مخزن GitHub: وقتی اجرای تست، کد شما را اجرا می‌ک�](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Hide-PolinRider-Malware-in-375-GitHub-Repositories-to-Execute-Malicious-Code.webp)

مهاجم‌ها کد مخربی با نام PolinRider را در سورس ۳۷۵ مخزن عمومی GitHub کاشته‌اند. این بار، برخلاف کامپROMISEهای قبلی PolinRider در npm، عامل مخرب سراغ فایل‌های پروژه رفته و یک loader پایتونی ۵۸ خطی را داخل فایل‌هایی به‌ظاهر عادی مانند `session.py` و `conftest.py` جا داده است. این loader کد جاوااسکریپت را از داده یک تراکنش Ethereum می‌خواند، با کیف پول دوم نشانی سرور فرماندهی و کنترل (C2) را پیدا می‌کند و آن را به یک فرایند جداگانه Node.js می‌سپارد. در بعضی پروژه‌ها صرفاً اجرای تست کافی است تا بارگذار فعال شود و در بعضی دیگر، import ماژول کاشته‌شده هنگام راه‌اندازی اپلیکیشن کد را فرا می‌خواند. کد مرحله دوم در جریان بررسی SafeDep بازیابی نشد، پس دامنه نهایی اثرگذاری هنوز روشن نیست. این رخداد آسیب‌پذیری قابل وصله نیست؛ کد از ابتدا در مخزن حضور دارد و با اجرای عادی فعال می‌شود، پس ابزارهای سنتی مدیریت آسیب‌پذیری آن را نمی‌بینند.

[متن کامل](https://bolbolabadi.ir/fa/news-article.php?slug=polinrider-github-5787eb)

#GitHub #PolinRider #Python #SupplyChainAttack #Malware #Blockchain