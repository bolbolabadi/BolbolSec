# Node.js 27 آلفا؛ اصلاح اشتراک اتصال HTTP و کاهش تدریجی renegotiation در TLS 1.2

![Node.js 27 آلفا؛ اصلاح اشتراک اتصال HTTP و کاهش تدریجی renegotiation در TLS 1.2](https://gbhackers.com/wp-content/uploads/2026/11/e4eb4aa9-aa26-41c6-8904-95859dd993cb-1.webp)

Node.js نسخه `27.0.0-alpha.0.2.0` را در ۲۶ نوامبر ۲۰۲۶ منتشر کرد. این انتشار آلفا، اصلاح `CVE-2026-105481` را به شاخه توسعه‌ای Node.js 27 آورده است. همچنین قابلیت TLS 1.2 renegotiation زیر شناسه `DEP0213` منسوخ شده و گزینه `allowRenegotiation` معرفی شده است. این گزینه در این نسخه هنوز به‌صورت پیش‌فرض فعال است و TLS 1.2 نیز حذف نشده. اهمیت اصلی خبر برای محیط تولید، ارتقا به آخرین نسخه وصله‌شده شاخه پشتیبانی‌شده است. نسخه `27.0.0-alpha.0.2.0` بیشتر برای آزمون سازگاری TLS و HTTP/2 مناسب است.

[متن کامل](https://bolbolabadi.ir/fa/writeup.php?slug=node-js-27-http-renegotiation-tls-1-2-6a935f)

#Node.js #CVE_2026_105481 #HTTPKeepAlive #TLS_Renegotiation #DependencySecurity