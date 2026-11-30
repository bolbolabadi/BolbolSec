# آسیب‌پذیری حریم خصوصی Bitcoin Core: اتصال نشانی کیف پول به IP با پرداختی کمتر از ۳۵ سنت

![آسیب‌پذیری حریم خصوصی Bitcoin Core: اتصال نشانی کیف پول به IP با پرداختی ](https://cybersecuritynews.com/wp-content/uploads/2026/11/Bitcoin-Privacy-Flaw.webp)

رفتار wallet rebroadcast در Bitcoin Core می‌تواند نشانی عمومی بیت‌کوین را به نشانی IP گره‌ای وصل کند که آن نشانی را ردیابی می‌کند. این یافته در آزمون شبکه محلی ۳۰ بار از ۳۰ بار گره درست را شناسایی کرد، اما روی شبکه زنده اندازه‌گیری نشده است. مسئله نشت فراداده و کاهش حریم خصوصی است، نه سرقت مستقیم وجوه یا افشای کلید خصوصی. اپراتورهای کیف پول باید پیکربندی `-walletbroadcast=0` و اثر آن بر انتشار تراکنش‌های خروجی را بررسی کنند.

[متن کامل](https://bolbolabadi.ir/fa/writeup.php?slug=bitcoin-core-ip-c37a67)

#BitcoinCore #BitcoinPrivacy #AddressToIPLinkage #WalletRebroadcast #CryptocurrencySecurity