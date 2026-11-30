# زنجیره نفوذ ROMULUS: از طعمه ClickFix تا سرقت داده با Warden Stealer

![زنجیره نفوذ ROMULUS: از طعمه ClickFix تا سرقت داده با Warden Stealer](romulus-clickfix-warden-stealer-d75f77.png)

این رخداد یک زنجیره نفوذ چندمرحله‌ای علیه کاربران Windows است که با فریب ClickFix آغاز می‌شود. طعمه، کاربر را ترغیب می‌کند فرمانی را در کادر Run ویندوز paste کند. سپس یک بسته MSI مخرب، اسکریپت‌های PowerShell و VBScript، بارگذارهای C# و shellcode را اجرا می‌کند. در ادامه، LegionLoader با سرور فرماندهی ارتباط می‌گیرد و Warden Loader را تحویل می‌دهد. این مرحله از راه process hollowing اجرا می‌شود و به سرقت داده مرورگر، wallet و messenger می‌رسد. عامل تهدید هنوز شناسایی نشده و تحلیل ارائه‌شده فقط یک intrusion را پوشش می‌دهد.

[متن کامل](https://bolbolabadi.ir/fa/news-article.php?slug=romulus-clickfix-warden-stealer-d75f77)

#بدافزار #ClickFix #LegionLoader #WardenStealer #بدافزار_چندمرحله_ای #امنیت_ویندوز