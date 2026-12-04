# نقض خواندن یک‌باره secret در OTS با رقابت هم‌زمان Redis

![نقض خواندن یک‌باره secret در OTS با رقابت هم‌زمان Redis](http://vulners.com/static/img/osv_ghsa.png)

در Redis storage backend محصول OTS، خواندن و حذف secret با عملیات جداگانه `GET` و `DEL` انجام می‌شود. درخواست‌های هم‌زمان روی یک `secret ID` می‌توانند پیش از حذف، مقدار یکسان را بازیابی کنند. این رفتار خاصیت «یک‌بارخوانی» را نقض می‌کند، اما افشای عملی secretهای ناشناخته عملی نیست. شدت واقعی رخداد **informational** ارزیابی می‌شود؛ زیرا مهاجم به شناسه secret، دسترسی شبکه و زمان‌بندی دقیق نیاز دارد. در محیط واقعی، این مسئله بیشتر یک نقص تضمین عملکردی در شرایط رقابتی است تا یک آسیب‌پذیری دوردست قابل‌بهره‌برداری.

[متن کامل](https://bolbolabadi.ir/fa/news-article.php?slug=secret-ots-redis-2ed224)

#OTS #Redis #RaceCondition #SecretManagement #ConcurrencyIssue