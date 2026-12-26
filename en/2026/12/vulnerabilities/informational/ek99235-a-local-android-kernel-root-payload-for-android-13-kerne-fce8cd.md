# ek99235: A Local Android Kernel Root Payload for Android 13 / Kernel 5.15 Surfaces Publicly

![ek99235: A Local Android Kernel Root Payload for Android 13 / Kernel 5.15 Surfaces Publicly](ek99235-a-local-android-kernel-root-payload-for-android-13-kerne-fce8cd.png)

## Executive Summary

ek99235 is a publicly catalogued Android kernel exploit and root payload rather than a newly disclosed CVE-backed vulnerability. The artifact is described as a static aarch64 binary built to escalate privileges on a running Android kernel, with the build script explicitly targeting Android 13 on kernel 5.15. Operationally, it walks kernel data structures using a kernel read primitive, alters SELinux enforcing state, loads a kernel module, and either spawns a root shell or hands control to KernelSU. Because no CVE identifier, CVSS vector, vendor advisory, or patch release is linked to the source, this advisory frames ek99235 as a tool of interest for defenders tracking local privilege-escalation techniques against recent Android kernels.

## Background

The published description covers the main source file `src/ek99235.c`, a duplicate at `vm/old.c`, a `build.sh` script invoking `aarch64-linux-gnu-gcc` with static linking, kernel source fragments under `src/kernel-src/` (including `trace_events.c` and `tracepoint.c`), helper test programs under `src/helpers/`, and evidence logs under `evidence/`. The implementation hard-codes kernel symbol offsets and defines a kernel read function `kr64`, task-list traversal helpers `find_task` and `find_task_pid`, ftrace interaction code reading paths such as `TRACEF` and `RSS`, and the kernel-write routines that drive privilege escalation.

## Technical Behaviour

According to the source write-up, the binary:

1. Uses a kernel read primitive to locate the init task and walk the task list, identifying its own `task_struct` by PID.
2. Reads kernel memory through ftrace synthetic events, parsing trace output for values prefixed with `hbv: s0=`.
3. Writes to the `selinux_state` symbol to manipulate SELinux enforcement.
4. Loads a kernel module via `insmod`, or by spawning `ksud` with arguments such as `late-load --kmi android13-5.15`.
5. Prints `ROOT-OK` on successful module load and optionally spawns a root shell via `execve` of `/system/bin/sh` with capabilities raised through `prctl PR_CAP_AMBIENT_RAISE`, parking in an infinite sleep loop.
6. Performs a second phase that clears kernel pointer checks and retries module loading if the first attempt is vetoed by vendor hooks.

The referenced on-device artifacts include `/data/local/tmp/ek99235.profile`, `/data/local/tmp/kernelsu-332.ko`, and `/data/local/tmp/ksud-late`, all of which are useful as detection indicators.

## Affected Systems

The only explicit target identified in the supplied context is **Android 13 running Linux kernel 5.15**. The source does not establish that every Android 13 / kernel 5.15 device is exploitable; successful execution depends on the specific kernel internals, symbol offsets, configuration, and the availability of the kernel read/write primitive used by the payload. No broader range of affected Android releases, kernels, vendors, or builds can be inferred from the available information, and the context does not specify whether initial execution requires ADB debugging, an unprivileged application context, or another delivery channel. The exploit also relies on a kernel weakness that supplies the read/write primitive; the underlying vulnerability class cannot be reliably assigned from the supplied material.

## Exploit Status and Real-World Impact

The artifact is described as a working exploit and root payload with detailed implementation, hard-coded symbol offsets, task-list traversal, ftrace-based reads, SELinux manipulation, module loading, and root-shell creation, suggesting more than a conceptual proof of concept. However, the supplied context does not state that ek99235 has been used in the wild, deployed against specific devices, or confirmed on a broad production population. Practical exploitation is constrained by the requirement for a compatible kernel build, the availability of the kernel read and write primitives, bypassable module-loading and SELinux restrictions, and the absence of vendor-hook vetoes. The context supports treating ek99235 as a credible local privilege-escalation tool for its intended target while not supporting any claim of mass deployment.

## Mitigation

No vendor patch, CVE-linked fix, or specific security update is associated with this artifact. Defenders should therefore focus on preventative controls, hardening, and detection rather than on a single remediation step.

- **Patch and harden the kernel**: Apply device-vendor and Android security updates that address the specific kernel weakness supplying the read/write primitive. Do not assume a generic Android 13 or kernel 5.15 update mitigates ek99235 without a vendor statement or reproducible validation. Reboot into a patched kernel; an installed userland update does not neutralise a payload or loaded kernel module by itself.
- **Restrict module loading and SELinux state**: Enforce Android's current module-loading restrictions and lockdown mechanisms, and prevent ordinary application or shell contexts from loading kernel modules. Ensure SELinux enforcement cannot be modified by unprivileged or semi-trusted processes.
- **Reduce local execution opportunities**: Disable ADB debugging on production devices where operationally feasible, restrict developer options and shell access, and protect access to writable locations such as `/data/local/tmp`.
- **Detect suspicious behaviour**: Monitor for attempts to write the `selinux_state` symbol, alert on `insmod` activity, flag execution of `ksud` with arguments like `late-load --kmi android13-5.15`, watch for creation or use of `/data/local/tmp/ek99235.profile`, `/data/local/tmp/kernelsu-332.ko`, and `/data/local/tmp/ksud-late`, and inspect ftrace synthetic-event interfaces for unexpected output containing values prefixed with `hbv: s0=`. Unexpected spawns of `/system/bin/sh` with elevated capabilities warrant review, as do KernelSU-related artifacts on managed fleets.
- **Incident response**: Treat suspected compromise as a potential loss of kernel integrity, identify loaded modules, collect logs from the listed temporary paths, and reboot into a known-good patched kernel. Where confidentiality or integrity cannot be re-established, reimage or replace the device according to organisational policy.

Detection signatures should be validated against the actual source and local Android implementation before deployment, because legitimate debugging, security testing, or KernelSU use may produce overlapping activity.

## Conclusion

ePublic availability of ek99235 raises the profile of an existing technique class for Android local privilege escalation rather than introducing a new CVE-backed flaw. Defenders benefit from treating it as a reference implementation when tuning detections around kernel read primitives, SELinux-state writes, and KernelSU module-loading flows on Android 13 / kernel 5.15 fleets.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=ek99235-a-local-android-kernel-root-payload-for-android-13-kerne-fce8cd)

#Android #KernelSecurity #PrivilegeEscalation #MobileSecurity #RootExploit #SELinux