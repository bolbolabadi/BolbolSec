# Synology DiskStation DS925+ Authentication Bypass via Crafted SAML Response Header (CVE-2025-15716)

![Synology DiskStation DS925+ Authentication Bypass via Crafted SAML Response Header CVE-2025-15716](synology-diskstation-ds925-authentication-bypass-via-crafted-sam-9b514d.png)

A network-adjacent, low-privileged attacker can bypass SAML single sign-on validation on Synology DiskStation DS925+ by sending a crafted authentication header with manipulated Issuer data to the SYNO::SSO::SSOSAMLClient::VerifySamlResponse endpoint. ZDI assigned CVSS 8.0 (AV:A/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H) and published the advisory as ZDI-26-1116 alongside CVE-2025-15716 on November 24th, 2026, crediting researchers Le Trong Phuc and Cao Ngoc Quy. Synology has issued a corrective update documented in advisory Synology_SA_25_14. The affected model, the endpoint and the disclosure timeline are clear; the vulnerable firmware range, the post-bypass privilege ceiling and any proof-of-concept detail are not disclosed in the available material.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=synology-diskstation-ds925-authentication-bypass-via-crafted-sam-9b514d)

#Synology #DiskStation_DS925+ #CVE-2025-15716 #Authentication_Bypass #SAML #ZDI