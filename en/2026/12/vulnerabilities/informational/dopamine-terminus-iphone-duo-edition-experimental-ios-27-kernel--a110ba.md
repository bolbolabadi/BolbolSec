# Dopamine + Terminus 'iPhone Duo Edition': Experimental iOS 27 Kernel R/W Fork Appears on Sploitus (No CVE)

![Dopamine + Terminus 'iPhone Duo Edition': Experimental iOS 27 Kernel R/W Fork Appears on Sploitus No CVE](dopamine-terminus-iphone-duo-edition-experimental-ios-27-kernel--a110ba.png)

## Overview

On 2026-12-28, an entry appeared on the exploit aggregator Sploitus carrying the full README of a project titled **Dopamine + Terminus — iPhone Duo Edition**. The document describes a self-styled "Experimental Research Build — Not for Daily Use" that merges two well-known iOS offensive tooling projects: the Dopamine rootless jailbreak by opa334 and the Terminus kernel exploitation framework maintained by Revealer-team.

Nothing in the supplied material constitutes a vulnerability disclosure. There is no CVE identifier, no CVSS vector, no CWE classification, no Apple security advisory and no fixed-version reference. The publication is best read as the surfacing of a repackaged jailbreak/exploit toolchain — a class of artifact that matters to defenders because of the capability it bundles, not because it announces a new defect.

## What the artifact contains

The README states the build is derived from `HHNiOS/Dopamine_Terminus`, itself based on `opa334/Dopamine` `3.x`, and is pinned to `Revealer-team/Terminus` `main` at commit `ab98ffe002422df52f26d3480f6e839ac982f51f` ("Resolve RemoteCall layouts dynamically").

Against the `HHNiOS` fork, the author lists several engineering corrections:

- A rebuilt `project.pbxproj` starting from clean upstream `opa334/Dopamine@85bbf53`, replacing a root commit that had spliced duplicate `PBX*` sections (254 duplicate object UUIDs), shared build phases across the `momentarius` and `terminus` targets, and folder synchronization pointing from `terminus` into `momentarius`.
- All 12 ANE `.hwx` templates (from `ab98ffe0`) bundled into both `terminus.framework/` and the main `Dopamine.app/` bundle, with a fallback lookup path in `krw.m`.
- Build fixes for a modern toolchain — `USE_HEADERMAP = NO` on `terminus.framework` to stop `libgrabkernel2`'s `#include "utils.h"` from colliding with other exploits' headers, `CLANG_ENABLE_EXPLICIT_MODULES = NO` to avoid module precompilation races, and universal `arm64` + `arm64e` output.
- Byte-identical synchronization of `krw/`, `kaslr/`, the 12 `.hwx` models, `libgrabkernel2` and `partial` with the pinned Terminus commit.
- Removal of third-party promotional link buttons present in the upstream fork.

The `momentarius` component is held at upstream `26.0.1`, which the README restricts to A12/A13 silicon (`CPUFAMILY_ARM_VORTEX_TEMPEST` and `CPUFAMILY_ARM_LIGHTNING_THUNDER`), states is unvalidated on iOS 27.x, and says is deliberately not offered on A20 Pro / iPhone Duo devices.

## Affected systems

Because no vendor advisory accompanies this artifact, the affected surface below is reconstructed from the README's own statements rather than from an authoritative version matrix:

- **Apple iOS 27.0 – 27.2.1** on A20 Pro hardware, identified in the document as "iPhone Duo" `iPhone19,4`. This is the primary target of the Terminus kernel read/write path.
- **A14-and-later devices running iOS 27.x** where, per the README, no public SPTM/PPL bypass exists. On these, stock Dopamine's `isSupported` logic reportedly disables full jailbreak on SPTM devices lacking a PPL/SPTM exploit.
- **A12/A13 devices** for the `momentarius` component only, capped at the upstream `26.0.1` line and explicitly not validated on iOS 27.x.
- **macOS build hosts** are implied by the Xcode-oriented build notes, though no specific macOS or Xcode version range is given beyond a reference to "modern Xcode (27)".

The document also mentions hardware validation of Terminus on `iPhone19,4` and on A20 Pro silicon described as "iPhone 18 Pro". Those are claims made by the artifact's author and are not independently corroborated by anything in the supplied material.

## Mechanism as described

The chain is entirely local and user-initiated. It requires sideloading a custom IPA onto a physically accessible device; no remote, network-adjacent or zero-click vector appears anywhere in the source.

Once running, the Terminus component is said to obtain kernel read/write and defeat KASLR through an Apple Neural Engine path using the bundled `.hwx` templates, operating on a 42-bit pointer / memory-tag addressing model. Rather than relying on static kernel profiles, the tool derives the runtime layout from the exact kernelcache for the installed build, fetched from Apple via AppleDB on first launch through `libgrabkernel2`.

The advertised proof of capability is deliberately non-destructive: a kernel read of `MH_MAGIC_64` at the computed kernel base, with `kernelBase` and `kernelSlide` written to the stage log. On devices where Terminus is supported but no PPL/SPTM bypass exists, the primary interface changes from a dead "Unsupported" button to a **Terminus KRW Lab** screen.

Lifecycle handling is also documented: `krw_deinit()` is invoked when leaving the lab screen, when the app is backgrounded under a background-task assertion, and on termination, described as restoring the socket queue cleanly and avoiding panics. That is a stability measure, not a security control.

## Mitigation

No patch can be cited here, because the supplied material identifies no vulnerability record and no vendor fix. The following points follow from the described mechanics and are offered as analysis rather than as a remediation plan tied to an advisory:

- The README positions the tool as unusable for a full rootless jailbreak on A20 Pro and other A14+ devices on iOS 27.x, since no public SPTM/PPL bypass is claimed. That bound is a property of the current public state of the art, not of Apple's hardening, and could change.
- Builds later than the 27.0–27.2.1 range named in the document are outside the stated scope of the tool, but the material provides no evidence that such builds are immune to the underlying ANE path.
- Because the described primitive is kernel read/write with KASLR defeat, a device on which such a tool has executed is best treated as integrity-compromised at the platform trust level. Restoration typically means wipe and re-enrollment rather than on-device cleanup.
- On managed fleets, the relevant controls are the ones that govern whether an unsigned or untrusted IPA can reach the device at all — supervision, MDM application restrictions, and developer-mode policy. The source does not evaluate the effectiveness of any of these against this specific build.
- No detection signatures, indicators of compromise or forensic artifacts are supplied in the material, and none are asserted here.

## Assessment

Weighing exploitability, affected surface and threat activity, this is an **informational** item. The tooling described is genuinely capable — kernel read/write and KASLR defeat on current Apple silicon is a high-value post-exploitation primitive — but three factors cap the practical severity: exploitation requires local, physical, user-consented sideloading; the toolchain deliberately stops short of a full jailbreak on the newest hardware; and the source reports no in-the-wild use, no campaign and no actor attribution.

The publication timestamp of 2026-12-28 15:03:24.000 is reproduced as given and is not corroborated by any other element of the material. The commit hashes, hardware identifiers and version numbers above are quoted verbatim from the README and have not been independently verified.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=dopamine-terminus-iphone-duo-edition-experimental-ios-27-kernel--a110ba)

#iOS #Jailbreak #KernelExploit #AppleSecurity #ExploitTooling #MobileSecurity