# Out-of-Bounds Write in hostapd's Multi-Link Association Path Tracked as CVE-2026-49929

![Out-of-Bounds Write in hostapd's Multi-Link Association Path Tracked as CVE-2026-49929](out-of-bounds-write-in-hostapd-s-multi-link-association-path-tra-97051a.png)

CVE-2026-49929 is an early-stage advisory for a potential out-of-bounds write in the hostapd wireless daemon. The defect is described in the `hostapd_process_ml_assoc_req` function inside `ieee802_11_eht.c` and stems from an incorrect bounds check during Multi-Link association handling. The original advisory frames it as remotely reachable, without additional execution privileges and without user interaction, and lists a possible remote escalation of privilege outcome. The published source does not identify specific affected builds, a fixed release, exploit prerequisites, or any observed exploitation, so the picture remains incomplete and the appropriate near-term step is to watch vendor and project channels for authoritative scope information.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=out-of-bounds-write-in-hostapd-s-multi-link-association-path-tra-97051a)

#hostapd #CVE_2026_49929 #out_of_bounds_write #wifi_security #wireless #access_point