# Payload Ransomware: مسیر ورود با اعتبارنامه‌های سرقت‌شده و اختلال دامنه‌ای

![Payload Ransomware: مسیر ورود با اعتبارنامه‌های سرقت‌شده و اختلال دامنه‌](https://www.picussecurity.com/hubfs/picus-threat-research-preview-payload-ransomware-nov20.png)

Payload یک عملیات باج‌افزار و اخاذی داده است که فعالیت ثبت‌شده آن از ۱۷ فوریه ۲۰۲۶ آغاز شده و میزبان‌های Windows، Linux/ESXi و زیرساخت Windows domain را هدف قرار می‌دهد. برخلاف حمله‌ای مبتنی بر یک آسیب‌پذیری مشخص، مسیر ورود اصلی آن استفاده از اعتبارنامه‌های دامنه معتبر و سرقت‌شده در سرویس‌های راه دور است و هیچ بهره‌برداری ثبت‌شده‌ای از طریق CVE در منبع تحلیل نشده است. این عملیات علاوه بر رمزنگاری فایل‌ها، با حذف Shadow Copy، توقف سرویس‌های پشتیبان‌گیری و امنیتی، پاک‌کردن Event Log، patching در ETW و در برخی موارد ایجاد Group Policy Object مخرب، امکان پاسخ به رخداد و بازیابی را مختل می‌کند. بنابراین ارزیابی عملیاتی این تهدید high است؛ هرچند در سطح یک رخداد جاری، جزئیات بهره‌برداری از آسیب‌پذیری و میزان دقیق خسارت مالی در منبع ارائه نشده است.

[متن کامل](https://bolbolabadi.ir/fa/news-article.php?slug=payload-ransomware-70d285)

#PayloadRansomware #BabukRansomware #CredentialStuffing #DataExfiltration #RansomwareDefense #IncidentResponse