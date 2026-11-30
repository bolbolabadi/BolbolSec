# کراش BSOD با کد 0x139 در Windows Server 2025 بعد از KB5131077؛ hotpatch بدون ری‌استارت در KB5138318

![کراش BSOD با کد 0x139 در Windows Server 2025 بعد از KB5131077؛ hotpatch بدون ری‌استارت د�](bsod-0x139-windows-server-2025-kb5131077-hotpatch-kb5138318-2c71ba.png)

مایکروسافت به‌روزرسانی KB5138318 را به‌عنوان hotpatch غیرامنیتی برای Windows Server 2025 منتشر کرد. این بسته ایراد پایداری‌ای را برطرف می‌کند که پس از نصب به‌روزرسانی امنیتی KB5131077 در نوامبر ۲۰۲۶ و روی میزبان‌هایی با IPv6 و Route Advertisements فعال دیده شد. نشانه خطا، توقف با کد 0x139 و پیام KERNEL_SECURITY_CHECK_FAILURE است که معمولاً نه بلافاصله بعد از نصب، بلکه هنگام انقضای تایمر یک مسیر IPv6 رخ می‌دهد. نصب از طریق Windows Update انجام می‌شود و برای همین بسته نیازی به راه‌اندازی مجدد سرور نیست، اما دو پیش‌نیاز دارد. این رویداد یک نقص عملیاتی و در دسترس‌پذیری است، نه یک آسیب‌پذیری امنیتی قابل بهره‌برداری.

[متن کامل](https://bolbolabadi.ir/fa/writeup.php?slug=bsod-0x139-windows-server-2025-kb5131077-hotpatch-kb5138318-2c71ba)

#WindowsServer2025 #KB5138318 #hotpatch #IPv6 #BSOD #availability