# Trojanized oCam Installer Unmasks Silver Fox's SEO-Poisoned Gh0stRAT Chain

![Trojanized oCam Installer Unmasks Silver Fox's SEO-Poisoned Gh0stRAT Chain](https://gbhackers.com/wp-content/uploads/2026/11/bdc2853d-a1b9-4209-9942-3eeac686c965.jpg)

Researchers at WatchGuard Red Cell analyzed a trojanized Windows installer that masquerades as OhSoft oCam, delivering Gh0stRAT through an embedded MSI and an Inno Setup dropper. The lure appeared to originate from a third-party download portal reached via a Google search in mid-September 2026, with the actual payload hosted on a Cloudflare Workers endpoint outside the portal. The chain sideloads DLLs, decodes hex-encoded payloads into memory, encrypts its command-and-control configuration, and plugins add screen, audio and video capture, keylogging, shell access and DDoS capability. Endpoint controls broke the chain roughly 90 seconds after the installer started, but the campaign shows how a fully functional legitimate application can hide a complete remote-control toolkit inside a working installer.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=trojanized-ocam-installer-unmasks-silver-fox-s-seo-poisoned-gh0s-29e656)

#Gh0stRAT #SilverFox #SEOPoisoning #MalwareAnalysis #SupplyChainSecurity #ThreatIntelligence