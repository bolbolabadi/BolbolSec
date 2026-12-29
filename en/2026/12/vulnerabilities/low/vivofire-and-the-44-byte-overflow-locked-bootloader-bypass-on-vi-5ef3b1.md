# VivoFire and the 44-Byte Overflow: Locked-Bootloader Bypass on vivo Y35m 5G

![VivoFire and the 44-Byte Overflow: Locked-Bootloader Bypass on vivo Y35m 5G](vivofire-and-the-44-byte-overflow-locked-bootloader-bypass-on-vi-5ef3b1.png)

## Overview

On 28 December 2026 an entry appeared on Sploitus containing a long Chinese-language tutorial for **VivoFire 2.0**, a purpose-built Android application that unlocks the bootloader of a **vivo Y35m 5G** and pushes **Magisk v31.1** onto it, driven entirely from a second phone over USB OTG. The document is written as a how-to, but the substance underneath it is a memory-safety defect in the bootloader: the `oem getinfo` command handler in LK (Little Kernel, the stage that implements fastboot on this platform) copies its argument into a fixed-size stack buffer with `strcpy` and no bounds check, and — critically — that handler remains reachable while the device is in the locked state.

The listing's own automated scoring reads `technical=0/100`, `editorial=43/100`, `severity=informational`, with the stated reason "no vulnerability records linked — nothing to score." That zero is a mapping artifact, not a judgement about the code: the write-up describes a concrete, address-level stack overwrite with a working control-flow redirection. What the material genuinely lacks is an identifier — there is no CVE, no CVSS vector, no MediaTek or vivo advisory, and no fixed firmware version to point at. Any tracking of this issue therefore has to proceed without a canonical handle.

## Affected systems

- **Device:** vivo Y35m 5G, model designators **V2230A** / **PD2230K**.
- **Firmware:** **PD2230_A_13.0.23.18.W10.V000L1**, build **13.0.23.18.W10**.
- **Incremental build:** **eng.compil.20261112.104905**.
- **LK build stamp:** **k6833v1_64_k419-526aecb1-20261111154944-20261112105532**.
- **Kernel:** the 4.19 branch referenced throughout the tutorial, which carries the vendor's own `su` and mount-path checks.

Scope discipline matters here. Every hard-coded address in the document is tied to that one build stamp, and the author explicitly warns that an earlier ".13" document used different LK addresses and different boot kernel offsets, so the two cannot be mixed. Nothing in the provided context states whether other vivo models, other MediaTek platforms, or other firmware revisions of the same handset carry the same defect; the confirmed surface is the exact build above and nothing wider.

## Inside the overflow

The reverse-engineering notes pin the defect down precisely:

- Handler entry: file offset **0x2dfac**, virtual address **0x4822ddac** (Thumb **0x4822ddad**).
- Recognised command prefix: **`oem getinfo `** — 13 bytes including the trailing spaces.
- Vulnerable copy: **`strcpy`** at file offset **0x3a820**, called from **0x2e112**.
- Destination is **`sp + 0x18`**; the source is the command buffer plus 13 bytes.
- The saved link register sits **44 bytes** past the destination.

In practical terms, a 44-byte argument is survivable and a 45-byte one is not: the extra byte lands on the return address. The author's own control case, 35 `A` characters plus a NUL, deliberately stops short of the saved registers to prove the boundary.

## The payload flips a flag rather than running code

What makes this write-up interesting is that the exploit does not attempt to execute injected shellcode. The overwritten return address is set to a gadget already present in LK at file offset **0x71444**, virtual address **0x48271244** (Thumb **0x48271245**, little-endian `45 12 27 48`). That gadget performs `movs r0,#3` and then branches through a thunk at **0x71268**, which writes `seccfg+0xc` and commits it to storage. Lock state 3 is the unlocked value.

So the overflow is a control-flow hijack into the bootloader's own trusted writer — a narrow, surgical reuse of existing code. The visible consequences are exactly what that writer implies: userdata is wiped as a deliberate security policy when the lock state changes (the document stresses this is expected behaviour, not a failed flash), and the device comes back with `ro.boot.verifiedbootstate=orange` and `ro.boot.flash.locked=0`.

## Root needs two more steps, and both are separate

The LK overflow on its own yields an unlocked bootloader and an empty `/data`. Persistent root requires an additional, separately delivered kernel modification, which the document describes as **7 bytes** across three sites:

1. **Anti-`su` checks** — the kernel refuses to exec a binary whose basename is exactly `su`. Two code paths each compare the leading byte against `'s'` (**0x73**); changing that immediate to `'7'` (**0x37**) makes the comparison never match. Two bytes per site, four bytes total.
2. **`do_mount_check`** — the kernel looks for an obfuscated path string that decodes to `/system` and blocks the mount. Three bytes change the string to `/syswxl`, so the recogniser no longer fires.

The second item is the load-bearing one. Magisk's two-stage init finishes by calling `mount_overlay("/")` to place a patched `init.rc` under `/system/etc/init/`; if `do_mount_check` still recognises the path, that final step fails and the symptom is a device that boots normally, reports a valid ramdisk, shows Magisk as not installed, and has no `magiskd` running. Magisk's own patch touches only the boot ramdisk — it swaps `magiskinit` in for `/init` and adds its startup scripts — so it cannot compensate for the kernel-side gate.

## A transport quirk that shapes the tooling

LK's fastboot implementation on this build reads raw bytes into a 64-byte command buffer and treats the result as the command string. It does not first consume the 8-byte ASCII hexadecimal length header that the standard `fastboot` CLI and platform-tools emit. A normal client therefore burns part of the buffer on the header and never matches the command, which is why the write-up requires raw bulk transfers — for example `download:06000000` — issued by the custom APK, with a `pyusb`-based script (`fb_fire.py`) offered as a PC/Termux substitute for the unlock stage.

## Detection signals

The document is unusually helpful for defenders because it lists the exact state its own success criteria depend on. On a handset that is supposed to be locked:

- `ro.boot.flash.locked=0` and `ro.boot.verifiedbootstate=orange`.
- Magisk artefacts: a working `su`, `/debug_ramdisk/magisk`, `su -v` reporting `31.1:MAGISKSU`, `magiskd` present in the process table.
- An unexplained factory reset, or an unexpectedly empty `/data` on a device believed to have retained its content — the predictable by-product of the seccfg write.
- On the host side, fastboot bulk traffic that does not conform to the standard length-header protocol is a signature of this tool class, though observing it requires USB-level instrumentation.

## Mitigation

No patch exists in the provided context. There is no vendor response, no corrected firmware level and no CVE to track a fix against, so the defect should be treated as unpatched pending confirmation from MediaTek or vivo.

Defensive measures that follow directly from the material:

- Do not treat the locked-bootloader state on this firmware baseline as a standalone integrity control. Where the platform offers hardware-backed key attestation or an equivalent integrity verdict, prefer that signal over a lock bit.
- Treat physical custody as the real boundary, since the vector is local USB plus a reboot into fastboot. Devices that have been out of supervised hands long enough to be rebooted are candidates for re-verification.
- Where a device is found in the post-exploit state, re-provision it rather than attempting to re-lock it; the boot chain and userdata assumptions have already been invalidated.

## What the material does not establish

The source is a single exploit-database listing that carries a tutorial rather than an advisory. It offers no CVE, no CVSS, no vendor acknowledgement, no fixed build, no confirmation that sibling firmware or sibling vivo models are affected, no independent reproduction, and no in-the-wild telemetry. The author's verification output — `su -c id` returning `uid=0(root)` with `context=u:r:magisk:s0`, `su -v` returning `31.1:MAGISKSU`, and the boot state flags — is a self-reported single test dated 20 December 2026. There is also an internal inconsistency worth noting: the text insists VivoFire is private software with no public download, while the same document says a runnable `VivoFire-2.0.apk` is bundled and reproduces the full source in an appendix. Read practically, the technique and its code are disclosed, so tool obscurity is not a durable barrier.

Finally, the destructive nature of the exploit limits its utility. The seccfg write wipes userdata, so an attacker who wants the data on the handset cannot use this path to obtain it — which is why the realistic relevance sits with device owners pursuing root, forensic acquisition workflows, and adversaries who already hold the hardware.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=vivofire-and-the-44-byte-overflow-locked-bootloader-bypass-on-vi-5ef3b1)

#vivo_Y35m_5G #bootloader_unlock #stack_buffer_overflow #fastboot #android_security #MediaTek