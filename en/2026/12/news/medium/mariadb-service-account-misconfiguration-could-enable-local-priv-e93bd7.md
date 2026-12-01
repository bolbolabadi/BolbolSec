# MariaDB Service Account Misconfiguration Could Enable Local Privilege Escalation

![MariaDB Service Account Misconfiguration Could Enable Local Privilege Escalation](http://vulners.com/static/img/redhat.png)

A flaw in how some MariaDB deployments configure the dedicated database service account opens a code-execution path when specific conditions line up. The issue, tracked as CVE-2026-107814 and addressed in Red Hat advisory RHSA-2026:104719-CVE-2026-107814, stems from placing the service account's home directory inside the database data directory. An authenticated database user with file-writing privileges can drop a malicious startup script that later executes with the service account's privileges once an administrator opens an interactive login shell. The exploitation chain is conditional and the public intelligence around impact is thin, but the underlying misconfiguration is straightforward to audit and fix.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=mariadb-service-account-misconfiguration-could-enable-local-priv-e93bd7)

#MariaDB #CVE-2026-107814 #privilege_escalation #misconfiguration #database_security #Linux