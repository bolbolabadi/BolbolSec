# ASUS Control Center Express Authentication Bypass: Hard-coded Cryptographic Key Exposes Two CVEs Rated 9.0 and 10.0

![ASUS Control Center Express Authentication Bypass: Hard-coded Cryptographic Key Exposes Two CVEs Rated 9.0 and 10.0](asus-control-center-express-authentication-bypass-hard-coded-cry-9476bd.png)

Two Zero Day Initiative advisories published on November 24th, 2026 describe authentication bypass vulnerabilities in ASUS Control Center Express caused by a hard-coded cryptographic key used when handling authentication tokens. ZDI-26-1155 (CVE-2026-114202) carries a CVSS score of 10.0 with low attack complexity, while ZDI-26-1156 (CVE-2026-114204) scores 9.0 with high attack complexity. Both are marked Scope:Changed with high confidentiality, integrity and availability impact, require no authentication and no user interaction, and ASUS has issued an update. The shared root cause is a static embedded secret that allows an attacker to mint accepted tokens rather than steal them.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=asus-control-center-express-authentication-bypass-hard-coded-cry-9476bd)

#ASUS #ControlCenterExpress #AuthenticationBypass #HardCodedKey #CVE_2026_114202 #VulnerabilityDisclosure