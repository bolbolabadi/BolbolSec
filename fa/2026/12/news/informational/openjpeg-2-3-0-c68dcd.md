# OpenJPEG 2.3.0 در معرض تخصیص بیش از حد حافظه و انکار سرویس

![OpenJPEG 2.3.0 در معرض تخصیص بیش از حد حافظه و انکار سرویس](http://vulners.com/static/img/osv_dhi.png)

در OpenJPEG 2.3.0، پردازش یک ورودی دست‌کاری‌شده می‌تواند درخواست تخصیص بیش از حد حافظه ایجاد کند. مسیر گزارش‌شده از تابع opjtcdinittile در openjp2/tcd.c به opjcalloc در openjp2/opjmalloc.c می‌رسد و با 64-bit opjdecompress نمایش داده شده است. اثر اصلی، denial of service از راه فشار بر حافظه و در دسترس‌نبودن سرویس است؛ شواهد ارائه‌شده نشانه‌ای از اجرای کد از راه دور یا دسترسی به داده‌ها ندارد. برای سامانه‌هایی که فایل ناشناس را با OpenJPEG پردازش می‌کنند، شدت عملیاتی این ریسک medium ارزیابی می‌شود.

[متن کامل](https://bolbolabadi.ir/fa/news-article.php?slug=openjpeg-2-3-0-c68dcd)

#OpenJPEG #JPEG2000 #تخصیص_حافظه #انکار_سرویس #امنیت_پردازش_تصویر