# Windows AWE Physical-Memory Use-After-Free: A Public PoC Reaches SYSTEM With No CVE Attached

![Windows AWE Physical-Memory Use-After-Free: A Public PoC Reaches SYSTEM With No CVE Attached](windows-awe-physical-memory-use-after-free-a-public-poc-reaches--2df44a.png)

## Executive summary

A researcher has published a proof-of-concept on sploitus.com describing a use-after-free condition in Windows' Address Windowing Extensions (AWE) subsystem. Per the accompanying README, one of the teardown paths in AWE's physical-memory handling fails to flush the TLB, leaving a stale virtual-to-physical translation in place after the underlying page frame has been released. Because the frame is considered free, it can be reallocated to another purpose while the attacker's virtual mapping still resolves to it — a use-after-free at the physical-frame level rather than the heap level.

The demo steers the recycled PFN into backing a page table, which converts the stale mapping into arbitrary physical memory read/write, and from there to SYSTEM. No CVE has been assigned, no vendor advisory exists, and the publication carries no CVSS vector, CWE mapping, or KB identifier. The aggregator's own automated scoring records "no vulnerability records linked — nothing to score" and rates technical risk at 0/100 with informational severity.

Two metadata details warrant caution before any operational use. The publication timestamp is 2026-12-31 21:20:44, and the README refers to "the latest stable version as of 31.12.2026." A future-dated, self-referential release is a common artifact of scheduled or backdated posts, and it is a reason to corroborate the material independently rather than act on it directly.

## Technical detail

AWE allows a process to map user-visible virtual address ranges onto physical page frames it has locked, a mechanism historically aimed at large-memory workloads. The reported defect sits in a free/teardown path: the CPU's cached virtual-to-physical translations are not invalidated when the mapping is released. The stale entry continues to resolve to a frame the memory manager now regards as available, so whichever subsystem receives that frame next shares it, unknowingly, with the attacker's mapping.

The PoC's chosen victim object is a page table, which is the step that upgrades a stale mapping into arbitrary physical memory read/write. The README does not document the specific kernel structure manipulated in the final escalation to SYSTEM, and the author describes the code as hastily written. Neither the discovery process nor the escalation chain is presented in reproducible detail.

## Affected systems

- **Platform:** Windows, kernel level only. No other operating system is implicated.
- **Build specificity:** The PoC is stated to be tailored to kernel version 9711. The author expects it to work on whatever the latest stable build is as of 31.12.2026 provided offsets match — a claim of broad applicability, not a demonstrated one. Hard-coded offsets make the exploit build-specific by construction, and no tested version matrix is supplied.
- **Patch status:** The README states the issue is "patched in Future Platforms," which reads as a reference to a future Windows platform release rather than any identifiable servicing update. No KB number, fixed build, or disclosure timeline is provided.
- **Enumeration:** No reliable affected-version list can be reconstructed from this source.

## Attack preconditions

The vector is local, post-authentication, and gated behind a specific privilege: SeLockMemoryPrivilege, the "Lock pages in memory" user right. That right is not held by standard users. It is typically assigned to administrative contexts or to service accounts configured for large-memory workloads.

The practical threat model is therefore narrow. This is an escalation available to a principal that already holds SeLockMemoryPrivilege — an administrator moving to SYSTEM, or a compromised service account whose token carries the right. It is not remote, not a browser or sandbox escape, and not reachable by an unprivileged local user absent that assignment.

## Exploitability and threat activity

Public exploit code exists in the form of this PoC. No in-the-wild exploitation, telemetry, or commercial tooling is referenced anywhere in the source material, and with no CVE assigned there is no vendor-confirmed vulnerability status to anchor a threat assessment. Three factors bound the realistic near-term risk: the SeLockMemoryPrivilege precondition, the offset dependence on a specific kernel build, and the absence of any vendor confirmation that the described free path is defective in shipping code.

## Mitigation

No patch can be specified from this material. No CVE, KB, or fixed build is identified, and "Future Platforms" is not an actionable patch reference. Any Microsoft servicing update that addresses AWE teardown paths would be the remediation path, and MSRC advisories are the place to watch for a matching record.

The most effective available control is to shrink the population of principals holding SeLockMemoryPrivilege. Auditing the "Lock pages in memory" user right assignment and removing it from accounts and services that do not genuinely require locked physical pages both closes the exploit's precondition and reduces the blast radius of any future AWE-related flaw. Standard least-privilege hygiene around local administrator membership applies as well, since administrative contexts are the likeliest holders of the right.

## Detection considerations

The observable behavior described in the source is a process invoking AWE allocation and locking APIs and then manipulating physical memory that backs kernel structures. Analyst-derived detection opportunities — offered as guidance, not vendor-prescribed signatures — include auditing changes to SeLockMemoryPrivilege assignments, alerting on AWE API usage by processes with no legitimate large-memory workload, and kernel-integrity monitoring for unexpected page-table modification. Because the final escalation step is not documented, no reliable behavioral signature for it can be derived here.

## Bottom line

A technically interesting but operationally constrained local privilege-escalation primitive, published only as an unverified PoC with no CVE, no CVSS, no vendor confirmation, and no patch identifier. It belongs in research tracking and in privilege-assignment hygiene, not in emergency response. The picture changes if a CVE is assigned or if Microsoft confirms a TLB-flush defect in an AWE free path.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=windows-awe-physical-memory-use-after-free-a-public-poc-reaches--2df44a)

#Windows_AWE #use_after_free #privilege_escalation #kernel_exploitation #proof_of_concept #memory_management