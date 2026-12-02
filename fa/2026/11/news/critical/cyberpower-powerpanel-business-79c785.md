# سوءاستفاده از CyberPower PowerPanel Business برای اجرای کد روی کنترلر دامنه

![سوءاستفاده از CyberPower PowerPanel Business برای اجرای کد روی کنترلر دامنه](cyberpower-powerpanel-business-79c785.png)

یک مهاجم از قابلیت اجرای اسکریپت در CyberPower PowerPanel Business استفاده کرد تا روی یک Windows domain controller با سطح دسترسی SYSTEM کد اجرا کند. اسکریپت‌های بارگذاری‌شده از طریق کنسول وب به پوشه فرمان‌های محصول راه یافتند و سرویس معتبر `ppbed.exe` آن‌ها را اجرا کرد. فعالیت مشاهده‌شده شامل دریافت ابزار، آزمایش بارگذاری بازتابی .NET، تلاش برای کپی `ntds.dit` و استقرار یک implant از طریق DLL side-loading بود. این رخداد یک نفوذ واحد بود و شواهدی از data exfiltration یا ransomware دیده نشد. بااین‌حال، دسترسی SYSTEM روی کنترلر دامنه و دسترسی احتمالی به پایگاه داده Active Directory، اثر بالقوه‌ای بحرانی دارد.

[متن کامل](https://bolbolabadi.ir/fa/news-article.php?slug=cyberpower-powerpanel-business-79c785)

#CyberPowerPowerPanelBusiness #ActiveDirectory #SYSTEMPrivilege #DomainController #DLLSideLoading #IncidentResponse