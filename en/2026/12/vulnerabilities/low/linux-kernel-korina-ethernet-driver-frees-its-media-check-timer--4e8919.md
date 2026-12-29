# Linux Kernel Korina Ethernet Driver Frees Its Media-Check Timer Asynchronously on Close (No CVE Assigned)

![Linux Kernel Korina Ethernet Driver Frees Its Media-Check Timer Asynchronously on Close No CVE Assigned](linux-kernel-korina-ethernet-driver-frees-its-media-check-timer--4e8919.png)

## What was reported

A Full Disclosure post published on 25 December 2026 and archived on 28 December 2026 describes a teardown defect in `drivers/net/ethernet/korina.c`, the driver for the Korina Ethernet controller found on MikroTik RouterBOARD 500 and IDT RC32434 reference boards. The report is not backed by a CVE record: the supplied risk assessment explicitly notes that no vulnerability records are linked, assigns a technical score of 0/100 and an editorial score of 46/100, and lands on an overall severity of informational. No CVSS vector appears in the source, so none is reproduced here.

The claim is narrow and specific: `korina_close()` removes the driver's `media_check_timer` using the asynchronous delete primitive, then finishes the rest of the shutdown sequence without ever establishing that a callback already running on the timer softirq has drained.

## Technical root cause

The ordering inside `korina_close()` is the substance of the report. The asynchronous timer delete is the first action on the teardown path. After it, the driver disables its receive and transmit interrupt lines, aborts in-flight DMA, disables NAPI, cancels a separate work item synchronously, frees the descriptor rings and releases both interrupt handlers.

The problem is what the asynchronous primitive guarantees — and what it does not. As the report demonstrates with a synthetic test, `del_timer()` / `timer_delete()` can return `0` for a timer that has already started executing, because the timer was no longer pending. A return value of `0` therefore says nothing about whether the callback has finished; only the synchronous variants (`del_timer_sync()` / `timer_delete_sync()`) block until the callback has fully drained. On the Korina path, no such wait occurs.

The callback at issue, `korina_poll_media()`, reads `lp->phy_dev` and `lp->dev` and calls `mod_timer()` on the very timer being torn down. Two failure modes follow. A callback still running when the delete returns can continue touching driver state while `korina_close()` proceeds. And because the callback re-arms its own timer, a delete that does not synchronise cannot prevent a fresh expiry from being scheduled. If the device is unbound or the module unloaded immediately after `korina_close()` returns, those accesses can land on freed `korina_private` and `net_device` memory.

The report points to an internal inconsistency as evidence that this is an omission rather than a design decision: five lines below the timer delete, in the same function, the driver calls `cancel_work_sync(&lp->restart_task)` for a sibling work item. The synchronous idiom was already present in this teardown path and simply was not applied to the timer.

## Affected systems

The vulnerable code is present in the Linux kernel across the version ranges named in the advisory:

- 6.1.0 through 6.1.196
- 6.6.0 through 6.6.166
- 6.12.0 through 6.12.123
- 6.18.0 through 6.18.71
- 7.3.0 through 7.3.11
- 7.4.0

The source reports the code as identical across all of these apart from a rename: the primitive is `del_timer()` on the 6.1.y, 6.6.y and 6.12.y lines and `timer_delete()` from 6.15 onward, including 6.18.y, 7.3.y and 7.4.0. Any detection logic keyed to a specific kernel release will therefore not narrow the field.

Reachability is bounded by hardware. The driver's Kconfig dependency is given as `MIKROTIK_RB532 || COMPILE_TEST`, so it is built for the MIPS-based MikroTik RouterBOARD 500 and IDT RC32434 reference platform, or under compile testing. General-purpose x86 and arm64 fleets will typically not have this driver built at all.

## Attack surface and exploitability

This is a local, timing-dependent memory-safety defect, not a remotely reachable network flaw. Exercising it requires the ability to drive a rapid interface down/up cycle or a device-unbind on Korina hardware, and the report notes the race matters most on Symmetric Multiprocessing or preemptible builds where the callback can genuinely execute concurrently with teardown. Operationally that implies physical access to the board or a logical position sufficient to force the close and unbind path.

The empirical work in the report does not run against Korina — the MIPS platform was unavailable to the author. Instead it exercises the same generic kernel timer primitives that `korina.c` calls, giving the callback a fifty-millisecond busy wait (`mdelay`, valid in softirq context) to widen the in-flight window while the main thread performs the real asynchronous delete. The delete returned `0`, confirming the absence of a drain guarantee. That validates the mechanism; it is not a working exploit against the driver, and the report presents no end-to-end proof of concept.

## Known exploitation

None is reported. The supplied material contains no in-the-wild activity, no public exploit targeting Korina, and no vendor statement or CVE assignment. The testing described is a synthetic demonstration of the underlying timer-API behaviour.

## Mitigation

The provided context does not name an upstream fix, a commit hash or a fixed release, so no patched version can be stated. The change the analysis implies is substituting the synchronous delete in `korina_close()` — `del_timer_sync()` on 6.1.y, 6.6.y and 6.12.y, or `timer_delete_sync()` on 6.15 and later — so teardown blocks until any in-flight `korina_poll_media()` callback has completed. Because the callback can re-arm the timer, the re-arm must also be prevented, for example by setting a teardown state that the callback checks before calling `mod_timer()`. This is analyst inference drawn from the advisory's argument, not a documented patch, and should be verified against upstream before being relied on.

Given the narrow hardware base, the most practical containment is configuration hygiene: the `MIKROTIK_RB532` option has no reason to be enabled outside the intended RouterBOARD 500 / IDT RC32434 targets. Where the driver is genuinely needed, avoiding rapid down/up cycling and avoiding immediately unbinding or unloading the driver after an interface-down operation reduces the window in which teardown can overlap an in-flight callback.

## Detection guidance

The source offers no detection content. Reasonable analyst options, presented as suggestions rather than advisory claims, include building with KASAN under `COMPILE_TEST` to surface the use-after-free during testing, watching kernel logs for oopses or splats originating in `korina_poll_media()` or `korina_close()`, and treating interface-down-then-unbind sequences on affected boards as the events worth correlating.

## Open questions

Two facts are not established by the supplied material: whether an upstream fix has landed in the Korina driver, and whether a CVE identifier has since been assigned. Both remain open, and the absence of a CVE in this source should not be read as a judgement that the bug is invalid — only that no record was linked at the time of publication.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=linux-kernel-korina-ethernet-driver-frees-its-media-check-timer--4e8919)

#Linux_kernel #Korina #use_after_free #timers #kernel_security #embedded_linux