# Linux Kernel iwlwifi Firmware-Debug Size Overflow: A Debug TLV That Can Turn Into vmalloc Memory Corruption

![Linux Kernel iwlwifi Firmware-Debug Size Overflow: A Debug TLV That Can Turn Into vmalloc Memory Corruption](linux-kernel-iwlwifi-firmware-debug-size-overflow-a-debug-tlv-th-af1d3c.png)

## Executive summary

A Full Disclosure post published on 28 December 2026 (authored 25 December 2026) by Daniel Owens documents an integer-overflow-to-heap-overflow flaw in the Linux kernel's Intel Wireless (`iwlwifi`) driver. The bug lives in the firmware-debug dump machinery, not in the Wi-Fi data path, and is reached only when a firmware-debug configuration carries an `IWL_FW_INI_REGION_INTERNAL_BUFFER` region with an extreme size value.

The disclosure names no CVE identifier, no CVSS vector, no fixed kernel version and no upstream patch commit, and it reports no exploitation in the wild or public exploit code. Reachability requires the ability to plant or modify a file on the kernel firmware search path — the same privilege tier needed to swap any other kernel-loaded firmware blob — so the practical exposure is a firmware-integrity problem rather than a remote or unprivileged-local attack.

## Where the flaw sits

The affected code is the `iwlwifi` driver's firmware-debug configuration parser and dump engine. Two functions matter for the size calculation:

- `iwl_dump_ini_mon_smem_get_size()` derives the allocation size for a dump entry.
- `iwl_dump_ini_mem_prep()` allocates that entry's backing buffer with `vzalloc()`.

The getter reads `size = le32_to_cpu(reg->internal_buffer.size)` straight out of a `struct iwl_fw_ini_region_tlv` that originates in firmware-debug TLV data, without bounding the value, then adds the sizes of the monitor-dump structures using 32-bit arithmetic. Structurally similar sibling functions in the same source file guard their math with `check_add_overflow()` and `check_mul_overflow()`; this getter does not.

When the TLV's `internal_buffer.size` is set close to `U32_MAX`, the addition wraps and the function returns a very small number. The downstream allocation therefore succeeds at one page or thereabouts.

## From wrapped integer to out-of-bounds write

The overflow happens during iteration. `iwl_dump_ini_mon_smem_iter()` performs an MMIO-sourced read sized by the original, unwrapped `internal_buffer.size` — potentially close to four gigabytes — and copies it into the undersized buffer. The single capacity comparison in `iwl_dump_ini_mem()` that would catch a mismatch is evaluated only after that write has already happened.

The consequence is amplified by the allocator rather than by the driver: `vzalloc()` returns memory in `vmalloc` virtual address space, where neighbouring mappings on modern kernels can include other `vmalloc` allocations and kernel thread stacks when `CONFIG_VMAP_STACK` is enabled. An overrun past the allocation boundary therefore becomes a large out-of-bounds write across `vmalloc` space with the potential to corrupt adjacent kernel stacks.

## Reachability and preconditions

The disclosure is explicit that the primitive is gated by firmware-file integrity. An unprivileged local process that has no control over the firmware search path cannot reach it; the attacker needs root or control over the initramfs/firmware supply chain.

Two paths arrive at the vulnerable region type, and both share that precondition:

1. **Embedded debug-info TLVs in the ordinary firmware image.** `iwl-drv.c`'s firmware-TLV loop handles `IWL_UCODE_TLV_TYPE_DEBUG_INFO` and `IWL_UCODE_TLV_TYPE_REGIONS` by calling `iwl_dbg_tlv_alloc(drv->trans, tlv, false)` whenever `iwlwifi_mod_params.enable_ini` is set. The disclosure notes that `ENABLE_INI` (defined at `iwl-dbg-tlv.h:14`) is the compiled-in default for that module parameter, so this parsing runs against the standard firmware blob without any special configuration.
2. **The optional `iwl-debug-yoyo.bin` file.** `iwl_dbg_tlv_load_bin()` (`iwl-dbg-tlv.c:534-553`) probes for this file in the same firmware search path on every normal device probe and loads it if present, with identical downstream handling.

The first path being enabled by default matters for exposure, but it does not change who can influence the data being parsed.

## Affected systems

The disclosure lists the following Linux kernel versions as affected:

- 6.1.0 through 6.1.196
- 6.6.0 through 6.6.166
- 6.12.0 through 6.12.123
- 6.18.0 through 6.18.71
- 7.3.0 through 7.3.11
- 7.4.0

Affected components are the `iwlwifi` Intel Wireless driver and its firmware-debug dump code paths — `iwl_dump_ini_mon_smem_get_size()`, `iwl_dump_ini_mem_prep()`, `iwl_dump_ini_mon_smem_iter()` and `iwl_dump_ini_mem()` — together with the firmware-TLV parsing in `iwl-drv.c` and the optional `iwl-debug-yoyo.bin` loader in `iwl-dbg-tlv.c`. Systems without Intel Wireless hardware or without the `iwlwifi` module loaded do not carry the vulnerable code path in memory.

## Exploitation status

No in-the-wild exploitation, no public exploit and no complete proof-of-concept payload appear in the provided material. The sample-code discussion in the post is truncated before a full exploit is shown. The primitive itself is described as genuinely present once the firmware-file precondition is satisfied, which is a meaningful escalation for anyone who already holds firmware-path write access: it converts that access into kernel memory corruption. It does not, on the evidence supplied, extend the attacker's existing reach.

## Mitigation

### Patch status

No fixed kernel version, upstream commit or vendor advisory is identified in the provided context. The natural remediation is a distributor kernel update once one is available; when reviewing such an update, the specific detail to confirm is that `iwl_dump_ini_mon_smem_get_size()` now performs overflow checking on the `internal_buffer.size` arithmetic, consistent with the `check_add_overflow()`/`check_mul_overflow()` pattern already used by its sibling functions.

Until then, the controls below reduce exposure rather than eliminate the flaw.

### Exposure reduction

- Treat the firmware search path and initramfs as privileged supply-chain assets: restrict write access to firmware directories, use signed or measured boot and verified initramfs where the platform supports it, and watch for unauthorised firmware-file changes. Since the precondition is equivalent to arbitrary firmware substitution, this is the highest-value control.
- Where the file is not required, remove `iwl-debug-yoyo.bin` from firmware search paths and initramfs images, closing the second avenue described in the disclosure.
- Where operationally acceptable, setting the `iwlwifi` `enable_ini` module parameter to `0` suppresses the embedded debug-info TLV path. This is defence in depth for the first avenue only and does not affect the `iwl-debug-yoyo.bin` route if that file is present.
- Systems that do not need Intel Wireless functionality can avoid loading the driver entirely, at the cost of losing wireless connectivity.
- Firmware-debug configurations from untrusted sources are worth auditing for `IWL_FW_INI_REGION_INTERNAL_BUFFER` regions with an `internal_buffer.size` near `U32_MAX`.

### Detection and verification

- Inventory running kernels against the disclosed version ranges and confirm whether a corrected build has been deployed.
- Inspect firmware directories and initramfs contents for `iwl-debug-yoyo.bin`, and verify the provenance and integrity of the `iwlwifi` firmware blobs in use.
- Where tooling allows, parse firmware-debug TLVs and flag `IWL_FW_INI_REGION_INTERNAL_BUFFER` entries whose `internal_buffer.size` approaches `U32_MAX`.
- Monitor kernel logs and crash data for `iwlwifi` firmware-loading anomalies, `vmalloc` corruption or kernel stack corruption around device probe. The source supplies no specific detection signature, so firmware-path integrity monitoring is the more concrete control.

## Assessment

The technical defect is clear and the impact, if triggered, is severe: a large out-of-bounds write through `vmalloc` space that can reach kernel thread stacks. The precondition, however, is substantial. An attacker who can place a crafted debug TLV on the firmware search path already holds root or supply-chain control, and an attacker without it cannot reach the vulnerable region type at all. That places the issue in low-severity territory on a real-world basis even though the memory-safety primitive itself is serious — it is best read as a hardening gap in a debug path that silently widens the damage available to an already-privileged adversary.

The notable secondary signal is consistency: sibling functions in the same file already use `check_add_overflow()` and `check_mul_overflow()`, so the missing guard looks like an oversight in one accessor rather than a design decision. That makes the eventual fix easy to verify, and it also suggests other firmware-derived size fields are worth auditing the same way.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=linux-kernel-iwlwifi-firmware-debug-size-overflow-a-debug-tlv-th-af1d3c)

#Linux_kernel #iwlwifi #integer_overflow #buffer_overflow #firmware_security #kernel_security