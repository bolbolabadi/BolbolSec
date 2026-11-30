# Linux Kernel md Driver Flaw Lets Crafted v0.90 Superblocks Cause Out-of-Bounds Writes (CVE-2026-139683)

![Linux Kernel md Driver Flaw Lets Crafted v0.90 Superblocks Cause Out-of-Bounds Writes CVE-2026-139683](linux-kernel-md-driver-flaw-lets-crafted-v0-90-superblocks-cause-6f82d1.png)

CVE-2026-139683 describes a memory-safety defect in the Linux kernel's software RAID (md) subsystem that affects the legacy v0.90 superblock format. The bug stems from insufficient validation of the device count field during superblock loading, allowing a checksum-valid RAID member to advertise more disk slots than the on-disk format can hold. The first metadata resync following assembly then walks past the 4 KiB superblock boundary, producing out-of-bounds reads and writes that surface under KASAN. No public CVSS score, no CISA KEV listing, and no in-the-wild exploitation evidence is currently available.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=linux-kernel-md-driver-flaw-lets-crafted-v0-90-superblocks-cause-6f82d1)

#Linux_Kernel #mdadm #Software_RAID #Out_of_Bounds_Write #KASAN #CVE_2026_139683