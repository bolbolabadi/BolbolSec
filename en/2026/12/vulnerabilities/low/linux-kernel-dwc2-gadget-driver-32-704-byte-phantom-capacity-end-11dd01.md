# Linux Kernel DWC2 Gadget Driver: 32,704-Byte Phantom Capacity Ends in Out-of-Bounds Write

![Linux Kernel DWC2 Gadget Driver: 32,704-Byte Phantom Capacity Ends in Out-of-Bounds Write](linux-kernel-dwc2-gadget-driver-32-704-byte-phantom-capacity-end-11dd01.png)

# Linux Kernel DWC2 Gadget Driver: 32,704-Byte Phantom Capacity Ends in Out-of-Bounds Write

## Executive summary

A Full Disclosure post by Daniel Owens, dated 27 December 2026, describes a deterministic out-of-bounds write in the Linux kernel's USB DesignWare Hi-Speed OTG (DWC2) gadget driver. The defect is not reached through a malformed USB packet or a race. It arises because two internal helpers calculate the byte capacity of the same fixed sixty-four-entry Descriptor Direct Memory Access (DDMA) chain differently, and the mismatch leaves a narrow transfer-size window in which the fill path writes a sixty-fifth descriptor past the end of a 512-byte DMA-coherent allocation.

The discloser lists Linux kernel ranges including `6.1.0<=6.1.196`, `6.6.0<=6.6.166`, `6.12.0<=6.12.123`, `6.18.0<=6.18.71`, `7.3.0<=7.3.11`, and `7.4.0`. No CVE identifier, CVSS vector, upstream commit, stable backport, vendor advisory, public proof-of-concept, or in-the-wild exploitation report appears in the supplied material. Exposure is limited to DWC2 controllers running in descriptor-DMA peripheral mode with a function driver that queues an unusually large single contiguous bulk or interrupt request rather than chunking it.

## What the flaw is

The bug lives in the non-isochronous DDMA path of the DWC2 gadget driver. A single contiguous `usb_request` with `num_sgs == 0` can be sized so that the driver's own descriptor fill routine computes `hs_ep->desc_count = 65` for a chain that physically holds only sixty-four entries. The resulting write lands at `hs_ep->desc_list[64]`, eight bytes beyond the real fixed 512-byte, sixty-four-entry DMA-coherent `desc_list` allocation.

This is not a hostile-USB-packet issue. The source states that no malformed USB packet, no attacker-side protocol violation, and no race window are required. The trigger is internal to the driver's normal gadget-mode data path when a function driver queues an oversized single contiguous transfer instead of splitting it.

## Root cause: two ways to count the same chain

`dwc2_gadget_get_chain_limit()` advertises the chain's total capacity as `DEV_DMA_NBYTES_LIMIT * MAX_DMA_DESC_NUM_GENERIC`. `DEV_DMA_NBYTES_LIMIT` is `0xffff` (65,535) and `MAX_DMA_DESC_NUM_GENERIC` is 64, so the helper reports `65,535 * 64 = 4,194,240` bytes.

The routine that actually fills descriptors, `dwc2_gadget_fill_nonisoc_xfer_ddma_one()`, asks `dwc2_gadget_get_desc_params()` for the real per-descriptor limit. That path rounds down with `desc_size -= desc_size % mps;`. Because 65,535 is odd and every standard USB bulk or interrupt `wMaxPacketSize` is a power of two, the round-down always removes a remainder. The chain-limit query does not apply that rounding, so it overstates capacity.

For the common high-speed case with `mps = 512`, the real per-descriptor limit is `65,535 - (65,535 % 512) = 65,024` bytes. The real sixty-four-descriptor capacity is `65,024 * 64 = 4,161,536` bytes, while `dwc2_gadget_get_chain_limit()` reports `4,194,240` bytes. The difference is a 32,704-byte phantom capacity. The source states that narrower capacity gaps exist for every other standard power-of-two `mps` but does not quantify them.

## Trigger conditions and impact

For `mps = 512`, a single contiguous (`num_sgs == 0`) non-isochronous `usb_request` whose length falls in `(4,161,536, 4,194,240]` bytes drives `hs_ep->desc_count = 65`. The fill routine then writes a sixty-fifth eight-byte descriptor at `hs_ep->desc_list[64]`, immediately past the fixed 512-byte, sixty-four-entry DMA-coherent `desc_list` allocation. The controller hardware reads that descriptor memory as its chain, so the overwrite is in memory that hardware consumes, not merely a software array.

The source does not demonstrate what happens after the write. It does not establish whether adjacent bytes belong to another DMA-coherent object, whether the overrun descriptor is consumed by the controller, or whether a privilege boundary is crossed. It is explicit that no malformed USB packet, attacker-side protocol violation, or race window is required.

## Affected systems

The discloser lists the following Linux kernel ranges:

- `6.1.0<=6.1.196`
- `6.6.0<=6.6.166`
- `6.12.0<=6.12.123`
- `6.18.0<=6.18.71`
- `7.3.0<=7.3.11`
- `7.4.0`

These ranges are reproduced as the discloser's claim. The source does not explain how the boundaries were derived and does not state which releases contain a fix. The range endpoints could suggest later point releases are fixed, but that is inference, not a claim made in the post.

The affected surface is a DWC2 controller instance operating in descriptor-DMA peripheral mode. Host-only configurations and DWC2 operation in buffer-DMA or slave mode sit outside the described path. The source does not enumerate affected hardware or list which gadget function drivers actually reach the trigger. It names function drivers, out-of-tree or vendor gadget functions, and function drivers willing to queue an unusually large single contiguous request. It notes that FunctionFS splits transfers exceeding `PAGE_SIZE` into 4,096-byte scatter-gather segments when `gadget->sg_supported` is enabled, which bypasses the single-buffer path. The source does not say whether `sg_supported` is typically enabled on affected hardware.

## Impact and exploitability

The write is deterministic once the transfer-size condition is met; no timing window is involved. Weaponization is not addressed by the source. No public proof-of-concept, exploitation, or in-the-wild activity is reported. The absence of a CVE, CVSS vector, patch reference, and vendor advisory should be treated as a disclosure-timing and record-linkage artifact, not as evidence that the arithmetic or code path is harmless.

The practical near-term risk is stability and memory corruption on embedded or OTG devices running custom or vendor gadget functions. The trigger window is narrow: 32,704 bytes at `mps = 512` against a transfer just over 4 MB. Most gadget function drivers use much smaller transfers and therefore avoid the gap in normal operation. What remains unresolved is who controls the request length: the source does not say whether an untrusted user-space process can supply the oversized length through a gadget interface, or whether reachability is confined to in-kernel or vendor function drivers under trusted configuration. That trust boundary matters more than a score would.

## Mitigation

The supplied source contains no fix, no upstream commit, no stable backport, and no vendor advisory. The following measures are derived from the bug mechanics; they are not claims from the disclosure.

At the code level, the two capacity calculations need to agree. A fix would either apply the same `mps` rounding in `dwc2_gadget_get_chain_limit()` that `dwc2_gadget_get_desc_params()` applies, or make the fill path reject or bound requests that exceed the true per-descriptor-rounded capacity. Verification against the current kernel stable tree is more reliable than treating the version ranges in the post as a fix boundary.

For exposed deployments, the described path is avoided when DWC2 is not operated in descriptor-DMA peripheral mode. Buffer-DMA or host-only configurations sit outside the trigger. Where DDMA peripheral mode is required, function drivers can be constrained to chunk bulk and interrupt transfers well below the multi-megabyte range, keeping single contiguous (`num_sgs == 0`) non-isochronous requests out of the `(4,161,536, 4,194,240]` byte window at `mps = 512` and away from the equivalent gaps at other `mps` values.

Scatter-gather paths are also relevant. FunctionFS splits transfers exceeding `PAGE_SIZE` into 4,096-byte segments when `gadget->sg_supported` is enabled, bypassing the single-buffer path. The source describes that behavior specifically for FunctionFS; other function drivers may not have equivalent splitting, so the behavior needs verification per driver. Out-of-tree and vendor gadget functions warrant particular review because the source names them as plausible sources of oversized requests and they are less likely to share mainline chunking behavior.

Detection options are not named in the source. Kernel-side instrumentation such as dynamic debugging for DWC2 descriptor handling, or KASAN and slab redzone checks that would flag a write past a 512-byte allocation, are practical candidates. Whether a given deployment's KASAN configuration covers DMA-coherent allocations, and whether such instrumentation is viable on the target SoC, requires local validation.

## Open questions

The source leaves several severity-driving questions unanswered: no CVE, no CVSS vector, no statement of who controls request length, no demonstration of consequence beyond the out-of-bounds write, no fix reference or backport information, and no enumeration of affected hardware or function drivers. The arithmetic and code-path description are detailed enough to be reproducible; the security impact is not established to the same degree.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=linux-kernel-dwc2-gadget-driver-32-704-byte-phantom-capacity-end-11dd01)

#Linux_Kernel #DWC2 #USB_Gadget #OutOfBounds_Write #Kernel_Security