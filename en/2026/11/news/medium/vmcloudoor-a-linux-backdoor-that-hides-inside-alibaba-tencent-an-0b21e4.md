# Vmcloudoor: A Linux Backdoor That Hides Inside Alibaba, Tencent and Huawei Cloud

![Vmcloudoor: A Linux Backdoor That Hides Inside Alibaba, Tencent and Huawei Cloud](https://cybersecuritynews.com/wp-content/uploads/2026/11/Vmcloudoor-Malware-Could-Let-Hackers-Secretly-Control-Linux-Cloud-Servers-and-Steal-Sensitive-Files.webp)

Exatrack researchers have documented Vmcloudoor, a two-module Linux backdoor discovered during threat hunting on cloud virtual machines. The implant impersonates legitimate cloud management agents (AliyunSysAssist, YunJingSysAssist, UniAgentSys) or masquerades as a kernel worker thread named kworker/0:2H, then polls an Alibaba Cloud storage bucket for per-host task files. Tasks include arbitrary command execution, file push, file exfiltration and host inventory collection. The implant fingerprints EDR and antivirus products and lengthens its check-in interval on protected hosts, and it never validates HTTPS certificates. No CVE exists and no product version is vulnerable: this is malware, not a vulnerability, and remediation is host eradication plus credential rotation. Researchers assess the Git metadata as consistent with a Chinese penetration tester or red-team operator, while treating that as an assumption rather than a conclusion.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=vmcloudoor-a-linux-backdoor-that-hides-inside-alibaba-tencent-an-0b21e4)

#Vmcloudoor #Linux_backdoor #cloud_security #Alibaba_Cloud #EDR_evasion #malware_analysis