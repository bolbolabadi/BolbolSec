# PS5 M.2 Gen 4 Check Bypassed on Jailbroken Firmware 13.40 via AI-Generated Payload

![PS5 M.2 Gen 4 Check Bypassed on Jailbroken Firmware 13.40 via AI-Generated Payload](ps5-m-2-gen-4-check-bypassed-on-jailbroken-firmware-13-40-via-ai-94c8c2.png)

## Executive summary

A project published as `ps5-m2-gen4-bypass` provides a payload that disables the M.2 Gen 4 drive requirement enforced on jailbroken PlayStation 5 consoles. According to its README, the tool is scoped to firmware **13.40 ONLY**, and its practical effect is narrower than the name suggests: the NVMe device becomes accessible under Linux, but remains unusable inside Sony's game OS.

There is no CVE identifier, CVSS vector, CWE classification, Sony advisory, fixed-version reference, or evidence of in-the-wild exploitation in the supplied material. This is an exploit/tooling release announcement — a modding aid for hardware the owner already controls — rather than a coordinated vulnerability disclosure. It is therefore treated here as informational.

## What the payload actually changes

The console's storage validation logic refuses to accept an M.2 drive that does not satisfy the Gen 4 link requirement, parking the unit on an "incompatible M.2 drive" screen. The payload patches the routines responsible for that decision so the check no longer blocks operation, and the console boots normally with the non-conforming drive installed.

The listing title attributes the check to **SceShellCore**, the system shell. The README body does not name that component itself; it states only that the author located "all the M.2 related functions that needed to be patched" in IDA. The individually patched functions are not documented in the available text.

## Root cause: a validation check, not a memory-safety flaw

Nothing in the source describes a buffer overflow, use-after-free, type confusion, or similar defect class. The mechanism is in-memory patching of a logic/validation routine. No crash primitive, privilege-escalation primitive, or code-execution primitive is claimed as part of the bypass itself — code execution is a precondition, not an outcome.

## Prerequisites and delivery

The tool is strictly post-exploitation and local in nature:

- The console must already be jailbroken. The instructions use `ps5-blu-point` (https://github.com/Gl0ttis/ps5-blu-point) to obtain execution as early as possible during startup.
- A custom ELF loader, `wobkot-elfldr.elf` from the project's `resources/` directory, replaces the stock loader. The author explains the reason: `SceRedisServer`, the process the loader normally attaches to, is unavailable while the console sits in the incompatible-drive state, so the modified build attaches to `SceRemotePlay` instead. The author explicitly records uncertainty about whether that substitution is sound.
- The payload is delivered over the network to TCP port **9021** with `nc <ps5-ip> 9021 < gen4-bypasser.elf`, after invoking `python3 exploit.py --iface eth0 --target-ip <ip> --firmware 13.40 --payload relapse`.

Two operational caveats come directly from the README: the payload has no effect inside the game OS, and debug notifications are not visible while the console is on the "incompatible M.2 drive" screen, which removes in-band feedback during use. The author also discloses that the payload code is entirely AI-generated, with human effort limited to identifying the functions to patch in IDA — a material reliability and auditability consideration.

## Affected systems

- PlayStation 5 consoles running system software **13.40**, and only that revision according to the author.
- A jailbreak is mandatory; unmodified consoles are out of scope for the tool as described.
- The M.2/NVMe storage validation path associated in the listing title with **SceShellCore**.
- Post-bypass, the NVMe device is reachable from a Linux environment on the console. Sony's game OS continues to reject the drive.

## Mitigation

No patch, fixed version, or vendor mitigation is present in the supplied material, and none should be inferred. What follows is derived strictly from the prerequisites the source states:

- **Platform integrity.** Because the bypass depends on a pre-existing jailbreak plus a swapped ELF loader, the effective control boundary is jailbreak prevention and current system software. Whether Sony has hardened early-boot loader attachment points — including non-standard targets such as `SceRemotePlay` — is unknown from this context.
- **Trust assumptions.** Environments that treat consoles as trusted endpoints should not extend that trust to jailbroken units, since this payload widens what such a device can do with attached storage. For most enterprise estates the item is not applicable; PS5 hardware is not a typical managed asset.
- **Behavioural detection, low confidence.** A listener or accepted inbound connection on TCP 9021 on the console's interface; artefacts named `wobkot-elfldr.elf`, `gen4-bypasser.elf`, or `ps5-blu-point`; `exploit.py` invocations carrying `--payload relapse` and `--firmware 13.40`; and the end state of a Gen 4-non-compliant NVMe drive operating on firmware 13.40 without the incompatibility screen. These are drawn from the tool's own usage instructions, not from a vendor signature set, and should be treated as heuristic only.

## What remains unconfirmed

The listing carries a publish timestamp of 2026-12-27 20:31:26, which reads as anomalous and should not be used for timeline reconstruction without independent confirmation. No vendor response, no exploitation telemetry, and no independent technical review of the payload were available.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=ps5-m-2-gen-4-check-bypassed-on-jailbroken-firmware-13-40-via-ai-94c8c2)

#PS5 #SceShellCore #jailbreak #M2_NVMe #validation_bypass #console_security