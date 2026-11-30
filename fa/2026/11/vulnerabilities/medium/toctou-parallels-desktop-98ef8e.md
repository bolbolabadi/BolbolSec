# نقص TOCTOU در Parallels Desktop؛ یک راه گریز کوچک از مهمان به میزبان

![نقص TOCTOU در Parallels Desktop؛ یک راه گریز کوچک از مهمان به میزبان](toctou-parallels-desktop-98ef8e.png)

یک آسیب‌پذیری افشای اطلاعات در Parallels Desktop شناسایی شده که از یک race condition در مسیر handle-based rename استفاده می‌کند. مهاجم با اجرای کد کم‌امتیاز در یک ماشین مجازی مهمان می‌تواند به اطلاعات حساس کاربر جاری روی میزبان دست پیدا کند. امتیاز CVSS برابر با ۶٫۵ گزارش شده و وصله امنیتی در نسخه‌های ۲۷٫۱٫۰ و ۲۶٫۵٫۰-۵۷۶۰۴ منتشر شده است.

[متن کامل](https://bolbolabadi.ir/fa/writeup.php?slug=toctou-parallels-desktop-98ef8e)

#Parallels_Desktop #TOCTOU #Race_Condition #Information_Disclosure #Virtualization_Security