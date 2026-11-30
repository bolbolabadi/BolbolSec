# آسیب‌پذیری تزریق کد در LiteLLM؛ مسیر pass_through_endpoints دروازه‌ای به سوی اجرای کد از راه دور

![آسیب‌پذیری تزریق کد در LiteLLM؛ مسیر pass_through_endpoints دروازه‌ای به سوی ا�](litellm-pass-through-endpoints-fd8a43.png)

اخطار امنیتی ZDI-26-1084 از رقابت Pwn2Own یک نقص تزریق کد را در LiteLLM (متعلق به BerriAI) فاش می‌کند که به مهاجم‌های دارای دسترسی سطح‌بالا اجازه می‌دهد با سوءاستفاده از مسیر pass_through_endpoints به اجرای کد از راه دور برسند. امتیاز CVSS برابر ۷٫۲ است و وصله امنیتی در PR شماره 27801 مخزن BerriAI/litellm منتشر شده است.

[متن کامل](https://bolbolabadi.ir/fa/writeup.php?slug=litellm-pass-through-endpoints-fd8a43)

#LiteLLM #code_injection #remote_code_execution #PassThrough #Pwn2Own #BerriAI