# Public 'Eureka/Cranberry' Root Kit Chains Meta Quest 3 and 3S Kernel Exploit With Runtime Magisk — No CVE Assigned

![Public 'Eureka/Cranberry' Root Kit Chains Meta Quest 3 and 3S Kernel Exploit With Runtime Magisk — No CVE Assigned](public-eureka-cranberry-root-kit-chains-meta-quest-3-and-3s-kern-86075b.png)

## Executive summary

A publicly distributed toolkit for Meta Quest 3 and Quest 3S packages a working kernel exploit — referred to by its author as the **Eureka / Cranberry** exploit and implemented through the symbols `wq7x_kprobe` and `wq7x_run` — together with an automated installer that deploys a runtime **HorizonX Magisk v30.7** layer. The kit is distributed as a Sploitus item (F8FE9159-8C84-53D3-BF62-81A971B39765) and is presented as verified on hardware for one device/build combination only.

Critically, this is **not a scored vulnerability disclosure**. The supplied material contains no CVE identifier, no CVSS base vector, no CWE classification, no vendor advisory and no patch reference. The scoring pipeline attached to the record logged technical=0/100 with the reasoning "no vulnerability records linked — nothing to score" and an overall rating of informational. Everything below therefore derives from the exploit author's own documentation; no statement about the underlying defect, Meta's position, or remediation status can be sourced from this context.

The feed timestamp on the record (2027-01-01 16:00:21) sits in the future and should be treated as a publication artefact rather than a verified disclosure date.

## What was released

The artefact is described as a "runtime root kit" with a Python entry point (`root.py`) and a PowerShell wrapper (`root.ps1`). It auto-detects a connected headset, validates it against a pinned compatibility profile, stages a payload into `/data/local/tmp`, runs the exploit, streams the log, and verifies that uid 0 was obtained. The author states that nothing is written to `/system`, `/vendor` or any block device, and that the root state does not survive a reboot.

The kit is intentionally narrow. Before pushing anything, it checks `ro.product.device`, `ro.build.version.incremental` and `uname -r`, and refuses to proceed outside its supported table. That pinning implies the underlying primitive is offset- or symbol-dependent rather than generically exploitable across the product line.

## Affected systems

| Device | Codename | Profile | OS / build | Kernel | Author-reported status |
|---|---|---|---|---|---|
| Meta Quest 3 | `eureka` | `quest3` | Horizon OS v2.10.0, incremental `53145330044500520` | `5.10.252-ge3ce31dc3774` | Verified on device |
| Meta Quest 3S | `panther` | `quest3s` | incremental `4183210031400610` | `5.10.252-ge3ce31dc3774` | Calibrated in payload; not hardware-verified |

Both entries share the kernel string `5.10.252-ge3ce31dc3774`, which suggests a common kernel build family rather than a device-specific bug. The source makes no claim about earlier or later Horizon OS builds, and it explicitly notes that separate KernelSU/4oot assets in the same workspace are not used by this kit — those should not be conflated with this exploit.

## Technical walkthrough, as documented

**1. KASLR defeat through a kernel log leak.** The display is put to sleep, then `wq7x_kprobe` is used to trigger a controlled kernel WARN at the symbol `process_preds+0x6c8`. The script reads register `x28` from `logcat -b kernel` and derives the KASLR slide as `x28 - ctype`, which must be positive and 2 MiB aligned. Independent of the memory-corruption primitive, the fact that an unprivileged ADB shell can recover a live kernel pointer from the log buffer is itself a meaningful hardening gap.

**2. Privilege escalation.** `wq7x_run` is invoked with per-profile arguments (plus the leaked slide for `quest3s`). On success the kernel executes `/system/bin/sh /data/local/tmp/cranberry_payload.sh` as uid 0, yielding kernel-level code execution that returns a root shell.

**3. Root layer and evasion.** `session.sh` starts a uid-0 fallback daemon (`rb_daemon` / `rb_su`), bootstraps `/data/adb` if absent, installs HorizonX Magisk v30.7 at runtime through tmpfs via `singularity_magisk.sh`, builds an in-memory bind-mount mirror of `/system/bin` so that `su` resolves to the live `magisk64`, sets SELinux to permissive, and starts `guard.sh`, described as a 12-hour supervisor that repairs drift in `magiskd` and the mirror. Root commands are then issued through `/debug_ramdisk/su -c '<command>'`. The author's `--hide` option removes or unmounts the `su` mirror specifically because apps and integrity checks may look for `su` or `magisk` under `/system/bin`.

**4. Reliability controls.** One attempt is permitted per boot ID, tracked via `/data/local/tmp/.hx_cranberry_boot_record`, and the default exploit timeout is 600 seconds. Distinct exit codes cover unsupported device/build/kernel (2), no or ambiguous device (3), already attempted this boot (4), exploit error or timeout (5), and exploit completion without verified uid 0 (6). The presence of a one-shot-per-boot guard and a long timeout is consistent with a non-deterministic kernel primitive that can destabilise the device.

## Root cause: not disclosed

The README does not describe the vulnerable code path. The symbol names hint at a kprobe-based primitive interacting with workqueue internals, but whether the underlying defect is an out-of-bounds write, a use-after-free, a type confusion, or a logic flaw in a kernel interface cannot be determined from this source and is not inferred here.

## Exposure and threat activity

The attack surface is local and physically adjacent. Preconditions are ADB drivers on a host, an unlocked headset in developer mode, USB debugging enabled with the host's RSA key authorised, Python 3 available, `adb` reachable, and the headset awake on the home environment. There is no remote path described. Anyone unable to obtain an authorised ADB session on an unlocked device gains nothing from this kit.

No source in the context reports exploitation in the wild, telemetry, or vendor confirmation of abuse. The material is an author's release note describing their own hardware testing. The practical consequence on a consumer XR device is integrity and trust erosion: SELinux forced to permissive, a within-boot root daemon and Magisk layer, and the deliberate defeat of app-level root and integrity checks — which maps to attestation and DRM tier bypass, tampering with paid content or anti-cheat, and exposure of account and payment material on a rooted Android surface. In a managed fleet it is a policy-violation vector, but it still requires developer mode and an approved debugging host.

## Detection indicators

Drawn from the kit's own mechanics, the described behaviour would leave: a kernel WARN/BUG trace referencing `process_preds+0x6c8` in `logcat -b kernel`, often preceded by display sleep; the presence of `/data/local/tmp/.hx_cranberry_boot_record` and staged payload files in `/data/local/tmp`; `getenforce` returning Permissive on a device that should be enforcing; `su` or `au` resolving under `/system/bin` as a bind mount onto tmpfs, along with unexpected tmpfs mounts over `/system/bin`; `magisk64` and `magiskd` processes and a `guard.sh` supervisor; a `/data/adb` directory on a headset where it should not exist; `/debug_ramdisk/su` present and callable; and host-side, adb connections from unfamiliar machines plus the sudden authorisation of a new RSA key.

## Mitigation

No patch is identified and no vendor statement is available, so no fixed Horizon OS build can be named on the basis of this material. Containment of the prerequisites is the only lever the source supports, since the exploit depends on them absolutely: disable developer mode and USB debugging where they are not required and confine them to test hardware where they are; audit and prune authorised ADB RSA keys and treat physical USB access as a privileged channel; apply fleet policy that disables debugging and flags configuration drift; and, because the kit is explicitly non-persistent, a reboot clears the in-boot root state — though it does not address the underlying kernel flaw and the kit can be re-run on the following boot. Where policy dictates, a period of suspected root is best handled as a credential-exposure event, with sessions invalidated and the device re-enrolled after a wipe or reflash.

## Open questions

The weakness class, CVSS score, vendor remediation timeline, bug-bounty scope, and whether other Horizon OS or kernel builds share the flaw are all absent from the supplied context. The Quest 3S path is calibrated but unverified on hardware, so its real-world reliability is unknown. This should be read as an assessment of a public exploit release, not of a scored vulnerability, until a corresponding CVE or vendor advisory can be linked.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=public-eureka-cranberry-root-kit-chains-meta-quest-3-and-3s-kern-86075b)

#Meta_Quest #kernel_exploit #privilege_escalation #Android_security #root_kit #XR_security