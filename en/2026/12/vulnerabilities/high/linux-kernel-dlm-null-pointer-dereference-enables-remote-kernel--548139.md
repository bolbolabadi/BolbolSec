# Linux Kernel DLM NULL Pointer Dereference Enables Remote Kernel Crash via Crafted RCOM_LOOKUP (CVE-2026-139769)

![Linux Kernel DLM NULL Pointer Dereference Enables Remote Kernel Crash via Crafted RCOM_LOOKUP CVE-2026-139769](linux-kernel-dlm-null-pointer-dereference-enables-remote-kernel--548139.png)

## Background

CVE-2026-139769 describes a NULL pointer dereference in the Linux kernel's Distributed Lock Manager (dlm), a subsystem historically used by clustering filesystems and other cluster-aware applications, most notably GFS2 and OCFS2, to coordinate locking across nodes. The defect lives on the debug-dump code path that handles a special `RCOM_LOOKUP` cluster message requesting `rc_id == 0xFFFFFFFF`. When such a message is received, the kernel looks up a resource by name in the local RSB hash table and, because of an inverted error check, ends up dereferencing a NULL pointer regardless of the lookup outcome, producing a kernel panic.

The vulnerability was discovered by the Linux Verification Center (linuxtesting.org) using the SVACE static analyzer and has been assigned a CVSS 3.1 base score of 7.5, with the vector `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H`. The advisory explicitly states that the issue has been resolved upstream.

## Affected systems

- **Product**: Linux kernel
- **Subsystem**: Distributed Lock Manager (`dlm`)
- **Vulnerable functions**: `dlm_dump_rsb_name()`, `dlm_dump_rsb()`, called from `receive_rcom_lookup()`
- **Trigger condition**: receipt of an `RCOM_LOOKUP` message with `rc_id == 0xFFFFFFFF` referencing a resource name that is not present in the local RSB hash table
- **Likely exposed configurations**: Linux hosts participating in or reachable through DLM cluster communication; deployments running GFS2, OCFS2, or other DLM-based cluster stacks are the most directly exposed
- **Specific version range**: not enumerated in the provided advisory; operators should consult their distribution vendor or upstream stable kernels to determine whether their running kernel includes the fix

## Technical analysis

The defect is a small but high-impact inverted-error-check bug:

1. `dlm_search_rsb_tree()` returns `0` and stores a valid pointer in `r` when the requested RSB is found in the local hash table.
2. When the lookup fails, `dlm_search_rsb_tree()` returns `-EBADR` and leaves `r` set to `NULL`.
3. The original error handling in the surrounding code uses `if (!error) goto out;`, which causes the success path to skip the dump rather than the failure path.
4. As a result, `dlm_dump_rsb()` is called exactly when the lookup has failed and `r == NULL`, dereferencing the NULL pointer and crashing the kernel.

The attacker-controlled input is the resource name carried in the `RCOM_LOOKUP` message, and the trigger flag is `rc_id == 0xFFFFFFFF`, which requests the debug dump. Because the message itself is sufficient to enter the buggy code path, the bug is reachable in a single round trip and does not require the attacker to know any valid resource names in advance.

## Real-world exposure

The CVSS vector describes the issue as network-reachable, requiring no privileges and no user interaction. The impact, per the same vector, is limited to availability, with confidentiality and integrity unaffected. In practice, the exposure depends on whether an untrusted party can deliver a `RCOM_LOOKUP` message to a Linux host's DLM communication endpoint. DLM traffic typically runs over cluster-private networks, and nodes generally authenticate cluster peers through configuration rather than cryptography at the protocol layer, so practical reachability is deployment-dependent. Hosts that do not run DLM-based cluster stacks, or whose cluster communication is confined to a trusted management network, have materially lower exposure.

The provided context does not report exploitation in the wild, public weaponized code, or active threat-actor activity against this CVE.

## Mitigation

- **Patch**: apply the upstream kernel fix that corrects the inverted lookup-result check in the affected `dlm` path. Confirm inclusion of the fix against the distribution's advisory for stable kernels and enterprise backports; do not assume that a given upstream version number alone indicates coverage.
- **Exposure reduction**: where immediate patching is not feasible, restrict cluster communication to trusted hosts through host firewalls, network segmentation, or dedicated cluster VLANs. This reduces but does not eliminate the risk because the underlying kernel defect remains.
- **Configuration**: on systems that do not require DLM-based clustering, disable the `dlm` module and dependent cluster stacks (for example, GFS2 and OCFS2 filesystems built on top of `dlm`) where operationally feasible.
- **Vendor coordination**: track enterprise distribution advisories for backported fixes and apply them according to each vendor's published remediation timeline.

## Detection

- Watch kernel logs and crash telemetry for NULL pointer dereferences referencing `dlm_dump_rsb_name()`, `dlm_dump_rsb()`, or `receive_rcom_lookup()`.
- Investigate unexpected kernel panics, node evictions, or cluster fencing events that correlate with inbound DLM `RCOM_LOOKUP` activity.
- Where packet captures are available, look for DLM messages carrying `rc_id == 0xFFFFFFFF`, especially from hosts outside the trusted cluster membership set. Validate any candidate signature against the deployed DLM implementation before deploying it as a blocking rule.
- Preserve crash dumps and DLM network telemetry if exploitation is suspected, and accelerate patching of affected kernels.

## References

- https://nvd.nist.gov/vuln/detail/CVE-2026-139769

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=linux-kernel-dlm-null-pointer-dereference-enables-remote-kernel--548139)

#Linux_kernel #DLM #NULL_pointer_dereference #kernel_denial_of_service #CVE_2026_139769