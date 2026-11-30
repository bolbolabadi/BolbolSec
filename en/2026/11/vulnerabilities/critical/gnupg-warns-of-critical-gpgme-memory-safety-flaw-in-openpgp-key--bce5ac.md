# GnuPG Warns of Critical GPGME Memory-Safety Flaw in OpenPGP Key Parsing

![GnuPG Warns of Critical GPGME Memory-Safety Flaw in OpenPGP Key Parsing](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiTmX4ayWzvM0EzPttZ610B2837FppeU5AEmQmztLH2lai78EDQtjrp4wVI_bubSe2c2NGBE5sqBT9Py1mKkHQKN2faBkOzU70d7FntrpYD7Et2eeBxLNy2gzByAo1i8Aaw_VMBZD62RnBMY2md3iNfegK9M_NR5qTRDBw8s0uwKy1w7JoTV0zkDS_17Lse/s1600/pgp.jpg)

GnuPG has warned of CVE-2026-129975, a critical memory-safety vulnerability in GPGME that can be triggered when software processes a malicious OpenPGP key containing an unusually long user ID. The flaw affects GPGME versions before 2.3.0, with fixed releases reportedly available. Because GPGME acts as a cryptographic integration layer for many applications, exposure may extend beyond products that visibly feature OpenPGP. The available information does not establish which parsing operations are vulnerable, whether exploitation has occurred in the wild, or whether the defect enables arbitrary code execution. GnuPG's warning nonetheless makes prompt inventory and remediation important across software supply chains.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=gnupg-warns-of-critical-gpgme-memory-safety-flaw-in-openpgp-key--bce5ac)

#GPGME #GnuPG #OpenPGP #MemorySafety #SupplyChainSecurity #CVE_2026_129975