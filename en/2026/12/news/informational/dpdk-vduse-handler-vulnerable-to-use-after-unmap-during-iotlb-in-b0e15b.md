# DPDK VDUSE Handler Vulnerable to Use-After-Unmap During IOTLB Invalidation

![DPDK VDUSE Handler Vulnerable to Use-After-Unmap During IOTLB Invalidation](http://vulners.com/static/img/redhat.png)

A flaw in DPDK's `lib/vhost` VDUSE handler can leave cached vring pointers active after their underlying mappings are invalidated, creating a use-after-unmap condition. The issue is tracked as CVE-2026-86567 and addressed by Red Hat advisory RHSA-2026:105492. The supplied intelligence contains no corroborating exploit details, affected-version range, CVSS data, or evidence of active exploitation, so its practical impact remains uncertain beyond the structural memory-safety risk.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=dpdk-vduse-handler-vulnerable-to-use-after-unmap-during-iotlb-in-b0e15b)

#DPDK #VDUSE #UseAfterUnmap #IOMMU #Virtio #MemorySafety