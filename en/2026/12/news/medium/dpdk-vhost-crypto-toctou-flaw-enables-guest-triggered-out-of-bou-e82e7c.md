# DPDK vhost-crypto TOCTOU Flaw Enables Guest-Triggered Out-of-Bounds Write

![DPDK vhost-crypto TOCTOU Flaw Enables Guest-Triggered Out-of-Bounds Write](http://vulners.com/static/img/redhat.png)

A newly disclosed vulnerability in the DPDK lib/vhost vhost-crypto backend allows a malicious guest to exploit inconsistent handling of a shared descriptor's next index, potentially causing an out-of-bounds write in the host backend. The issue is significant because it crosses the guest-to-host trust boundary, but the available source provides no affected-version range, CVSS score, confirmed exploitation, or patch details.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=dpdk-vhost-crypto-toctou-flaw-enables-guest-triggered-out-of-bou-e82e7c)

#DPDK #vhost_crypto #TOCTOU #out_of_bounds_write #virtualization_security #CVE_2026_86848