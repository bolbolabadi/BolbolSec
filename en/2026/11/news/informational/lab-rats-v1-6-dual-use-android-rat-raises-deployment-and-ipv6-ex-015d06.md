# Lab-RATS-v1.6: Dual-Use Android RAT Raises Deployment and IPv6 Exposure Concerns

![Lab-RATS-v1.6: Dual-Use Android RAT Raises Deployment and IPv6 Exposure Concerns](http://vulners.com/static/img/kitploit.png)

Lab-RATS-v1.6 is an open-source Android remote administration framework by K4N3CO that generates signed .apk payloads and provides real-time telemetry and remote control through a web-based C2 dashboard. The supplied sources do not identify a vulnerability, CVE, affected Android release, or confirmed incident, so this is not a vulnerable-product advisory. The security significance lies in how the framework could be abused after unauthorized installation, particularly through Direct IPv6 Mode, where NanoHTTPD listens on port 9191 and may enable direct C2 access without CGNAT or port forwarding. Authentication, encryption, access-control, and firewall behavior are not established by the available material.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=lab-rats-v1-6-dual-use-android-rat-raises-deployment-and-ipv6-ex-015d06)

#LabRATS #AndroidSecurity #RemoteAdministrationTool #IPv6Security #MobileSecurity