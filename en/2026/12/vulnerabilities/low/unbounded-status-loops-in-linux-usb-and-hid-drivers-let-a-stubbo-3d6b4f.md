# Unbounded Status Loops in Linux USB and HID Drivers Let a Stubborn Peripheral Wedge a Kernel Thread

![Unbounded Status Loops in Linux USB and HID Drivers Let a Stubborn Peripheral Wedge a Kernel Thread](unbounded-status-loops-in-linux-usb-and-hid-drivers-let-a-stubbo-3d6b4f.png)

## Executive summary

A mailing-list disclosure published to Full Disclosure on 2026-12-28 describes a resource-lifetime defect in four Linux kernel driver code paths. Each path waits for a status value written by an attached USB peripheral, and each does so inside a loop that terminates only when the peripheral itself clears the field. There is no retry counter, no iteration ceiling, and no elapsed-time budget.

The consequence is that a device which asserts the BUSY state indefinitely keeps the calling kernel thread suspended for as long as it stays plugged in. Because every loop iteration sleeps, the task sits in `TASK_UNINTERRUPTIBLE` (`D`) state between polls — beyond the reach of `SIGKILL` in the Roccat case — and eventually trips the kernel's hung-task detector. On hosts configured with `kernel.hung_task_panic=1`, that warning escalates into a full kernel panic.

The post is attributed to Daniel Owens and distributed via the Full Disclosure archive. It carries no CVE identifier, no upstream commit reference, and no fixed-version guidance. The attached risk metadata rates the item **informational** with a technical score of 0/100, on the stated basis that no vulnerability records are linked — a statement about database linkage, not about whether the loops can be reached.

## What the flaw is

The defect class here is an unbounded polling loop over untrusted device state. Driver code issues a request to the peripheral and then re-reads a status field in a loop until the device reports completion. That pattern is common and normally harmless, because real hardware does eventually complete. The problem in these four sites is the absence of any fallback: if the peripheral never reports completion, the loop never exits.

Because the wait is implemented with `msleep()`, the calling task is not spinning and consuming CPU. Instead it is parked in uninterruptible sleep. That distinction matters for the impact profile: the fault consumes no processor time, is invisible to ordinary load monitoring, and is easy to misattribute to a general storage or input stall.

## Affected systems

The post lists the following Linux kernel version ranges as affected, quoted verbatim:

- `6.1.0<=6.1.196`
- `6.6.0<=6.6.166`
- `6.12.0<=6.12.123`
- `6.18.0<=6.18.71`
- `7.3.0<=7.3.11`
- `7.4.0`

The submission title frames this as applying to all supported versions, and the author states the offending code is identical across the versions tracked. The four affected code paths are:

| File | Function | Loop shape |
|---|---|---|
| `drivers/hid/hid-roccat-common.c` | `roccat_common2_receive_control_status()` | `do { msleep(50); ... } while (1)`, with a further `msleep(500)` and `continue` on `ROCCAT_COMMON_CONTROL_STATUS_BUSY` |
| `drivers/hid/hid-roccat-kone.c` | `kone_send()` | same `do { msleep(50); ... } while (1)` structure |
| `drivers/usb/storage/alauda.c` | `alauda_init_media()` | `while (ready == 0) { msleep(20); ... }`, waiting on bit `0x10` of the media-status byte |
| `drivers/usb/storage/freecom.c` | transport status waiter in `freecom_transport()` | `while (fst->Status & FCM_STATUS_BUSY) { msleep(200); ... }` |

Builds that omit the `alauda`, `freecom`, and `hid-roccat` modules do not expose these paths. The supplied material does not examine distribution defconfig coverage or module autoloading policy, so the practical prevalence of the vulnerable code across deployed systems is not established here.

## Root cause

The drivers delegate loop termination entirely to state supplied by the device on the other end of the cable. A peripheral is an untrusted party in that relationship — it can be faulty, it can be counterfeit, and it can be deliberately hostile. Without a bounded retry policy, the kernel cedes control of thread lifetime to that untrusted party.

Two distinct downstream effects are described:

- **In the Roccat HID drivers**, the per-device mutex is held across the unbounded sleep loop. A user-space caller reaching the driver through `sysfs` or `ioctl` becomes unkillable while the device remains attached — the post states this holds even against `SIGKILL`.
- **In the two usb-storage drivers**, the per-device `usb-storage` control thread and the associated SCSI command queue stall instead, which is the failure mode a user would experience as a wedged block device.

## Attack vector and impact

The trigger is local and physically gated. The actor must be able to present a crafted or malfunctioning device — the post names "a malicious or malfunctioning Roccat input device, Alauda media reader, or Freecom Universal Serial Bus (USB)-to-ATAPI bridge" — that keeps the polled status bit asserted. No network vector and no path to code execution are described; the outcome is availability loss only.

The denial of service lasts exactly as long as the peripheral keeps reporting BUSY. Past `kernel.hung_task_timeout_secs` — 120 seconds by default — the kernel emits hung-task warnings. Where `kernel.hung_task_panic=1` is set, the post states those warnings escalate to a full panic. That escalation is configuration-dependent rather than universal.

The source does not analyze adjacent scenarios such as USB-over-IP, virtualized USB passthrough, or emulated device backends. Whether any of those would widen the reach of the trigger beyond physical proximity is therefore outside what the available material establishes.

## Exploitation status

No in-the-wild activity, public exploit, or third-party proof of concept is reported. The author describes dynamic testing in which `roccat_common2_receive_control_status()` was reached through its real caller `roccat_common2_send_with_status()`, resolved via kprobe, with two kretprobes standing in for the device interaction. The excerpt available ends at that point, so the test result is not captured and cannot be summarized.

## Patch status

The supplied context names no fix commit, no stable-branch backport, and no fixed release. The version ranges above describe the affected set only; they do not imply that any later version is clean. The upstream stable trees and the `linux-usb` and `linux-input` maintainer channels are the authoritative places to look for remediation, and the issue should not be assumed resolved in any particular release absent confirmation from those sources.

## Mitigation

No workaround is proposed in the source. The following measures follow from the mechanics described above rather than from vendor guidance, and they reduce exposure without fixing the loops:

- **Restrict peripheral trust at the port.** Deny or gate enumeration of untrusted USB devices — the kernel's USB authorization facility (`authorized_default`) or a userspace policy engine in the USBGuard mould — so a hostile device does not reach the `alauda`, `freecom`, or `hid-roccat` bind paths at all.
- **Remove the code paths from reachable surface.** On hosts with no legitimate use for these legacy peripherals, block or blacklist `usb-storage` (covering `alauda` and `freecom`) and `hid-roccat` / `hid-roccat-kone`.
- **Reconsider `kernel.hung_task_panic=1` on exposure-prone hosts.** Leaving it at `0` keeps the fault in the warnings column instead of converting it into a reboot, which limits blast radius but does not release the stuck thread. Detection of hung tasks must stay enabled either way.
- **Control physical port access** in kiosk, point-of-sale, and shared-workstation deployments, since the trigger requires hardware attachment.

## Detection

- Watch `dmesg` and `journald` for hung-task warnings naming `roccat_common2_receive_control_status`, `kone_send`, `alauda_get_media_status`, `alauda_init_media`, or `freecom_transport`, and for correlated block-layer or SCSI timeouts.
- Alert on processes lingering in `D` state at or beyond `kernel.hung_task_timeout_secs`, particularly user-space callers blocked in `sysfs` or `ioctl` against a `hid-roccat` device.
- Treat `usb-storage` control-thread stalls that coincide with a recently attached Alauda or Freecom device as a distinct signal.
- Correlate USB attach events with the driver that binds: an unexpected `alauda`, `freecom`, or `roccat` binding on a host with no business using that hardware is itself alertable.

## Caveats

Everything above derives from a single mailing-list submission. There is no CVE, no linked patch, no vendor statement, and the dynamic-testing section is truncated in the available excerpt. The version ranges, code-level detail, and impact description are the author's claims as reproduced in the source. Independent confirmation, exploit maturity, and remediation status are all unknown from the material provided.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=unbounded-status-loops-in-linux-usb-and-hid-drivers-let-a-stubbo-3d6b4f)

#Linux_kernel #denial_of_service #USB_security #kernel_security #hardware_security #unbounded_loop