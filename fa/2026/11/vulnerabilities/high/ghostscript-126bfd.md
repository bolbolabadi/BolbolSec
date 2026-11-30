# فرار از محیط محدودشده در Ghostscript: تهدید اجرای کد از راه دور هنگام پردازش فایل‌های بارگذاری‌شده

![فرار از محیط محدودشده در Ghostscript: تهدید اجرای کد از راه دور هنگام پر�](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg1BiCJUIrSJXNfKPZEkM46ynK6Rs7gba2xMaTUdoJ7yOK6Y8kcKMqJ_6PhbUIog_U1E8gRCpbj2HrkQ9UEpbPi1HOvkxdxCE5Afa5LbkNhUPvgU7Sa60IVHAWqSvgJaX1p6frMAN335QncL5UTZ3a4v1-agyb8ZXIlMGZTOtzsC0Gll2qRI0NJNMHTsf8/s1600/ghostscript.jpg)

گزارشی از یک آسیب‌پذیری در Ghostscript خبر می‌دهد که با بارگذاری یک فایل دست‌کاری‌شده می‌تواند محیط محدودشدهٔ اجرای برنامه را دور زده و اجرای کد از راه دور روی سرور پردازش‌کننده را ممکن کند. Ghostscript در بسیاری از زیرساخت‌های لینوکسی برای تبدیل و رندر PDF، PostScript و برخی قالب‌های تصویری به‌کار می‌رود؛ بنابراین سامانه‌های بارگذاری اسناد ممکن است بدون فراخوانی مستقیم آن در معرض این مسیر حمله قرار گیرند. نقص گزارش‌شده اکنون وصله شده است، اما شناسهٔ CVE، نسخه‌های آسیب‌پذیر، شمارهٔ وصله و جزئیات فنی exploit در منبع ارائه‌شده مشخص نشده‌اند. با توجه به امکان بالقوهٔ اجرای دستور در سطح دسترسی worker و گسترش کاربرد Ghostscript در پردازش فایل، ارزیابی واقع‌بینانهٔ این رخداد در سطح high قرار می‌گیرد.

[متن کامل](https://bolbolabadi.ir/fa/writeup.php?slug=ghostscript-126bfd)

#Ghostscript #RCE #SandboxEscape #FileUpload #DocumentProcessing #LinuxSecurity