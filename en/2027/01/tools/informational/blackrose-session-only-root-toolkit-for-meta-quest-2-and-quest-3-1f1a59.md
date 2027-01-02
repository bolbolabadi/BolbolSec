# BlackRose: Session-Only Root Toolkit for Meta Quest 2 and Quest 3

![BlackRose: Session-Only Root Toolkit for Meta Quest 2 and Quest 3](blackrose-session-only-root-toolkit-for-meta-quest-2-and-quest-3-1f1a59.png)

# BlackRose: Session-Only Root Toolkit for Meta Quest 2 and Quest 3

## At a glance

BlackRose is a compact Windows desktop application — Python 3.10+, a tkinter interface rendered in a fixed 400×400 window — that automates a temporary root pipeline for Meta Quest headsets over Android Debug Bridge (ADB). Instead of unlocking the bootloader or flashing modified images, it fingerprints the connected device (model codename, firmware build incremental, kernel release string and bootloader lock state) and, only when every attribute matches a hard-coded profile exactly, pushes files and launches a device-specific kernel privilege-escalation chain that yields root until the headset reboots.

The toolkit was observed through a public listing on Sploitus. The available material does not state a version number, licence, author identity or package hash, and the excerpt contains README text only rather than the exploit payloads or kernel modules it references. Everything below therefore describes documented behaviour and the author's design claims; none of the safety claims in the README are independently corroborated by the supplied context.

## Documented device profiles

BlackRose ships a fixed allow-list. Root is only enabled when the connected model, firmware build incremental, kernel release and locked/green bootloader state all match one entry.

| Device | Codename | Backend | OS label | Firmware build incremental | Kernel release | Elevation chain |
|---|---|---|---|---|---|---|
| Quest 3 | `eureka` | `exegol` | `210.0.0.232` | `53145330047400520` | `5.10.252-g7372e2d97607` | `io_uring` temporary root + `brose` agent, RAM-only, no loadable kernel module; described as hardware-tested |
| Quest 2 | `hollywood` | `k3` | `210.0.0.220` | `52371960030000150` (stated default profile) | `4.19.325-cip132-st16-g54e66a0d196d` | `uinput` temporary root + hidden `k3rw` LKM, SELinux Enforcing |
| Quest 2 | `hollywood` | `k3` | `210.0.0.182` | `52371960023100150` | `4.19.325-cip132-st16-g78e749c3966f` | Same `k3` + `k3rw` flow |

Per the README, any Quest 2 firmware build or kernel string outside the listed entries is rejected during preflight: no files are pushed and no exploit is launched. The Quest 2 kernel strings indicate a CIP 4.19.325 baseline with vendor suffixes, while the Quest 3 kernel is a 5.10.252 derivative — both Android-based kernels with vendor backports, which is consistent with `io_uring` and `uinput` being reachable local attack surface. The README does not name the specific defects, the bug classes beyond those subsystem references, or any fix commit.

## Prerequisites

The documented setup requires:

- **Python 3.10 or newer** from the standard Windows installer, including `tkinter`. `pyelftools` is optional; the project includes a pure-Python ELF reader as a fallback.
- **Google Android platform-tools (`adb`)**, which is *not* bundled. The official package is available from https://developer.android.com/tools/releases/platform-tools and, per the README, can either be extracted so that `adb.exe` sits at `bin/platform-tools/adb.exe` relative to the tool, or be placed on `PATH`, or be pointed at explicitly through the `BLACKROSE_ADB` environment variable holding the full path to `adb.exe`.
- **A headset in Developer Mode with USB debugging enabled**, connected over USB-C, with the RSA fingerprint prompt accepted on the device itself.

Because the host must already hold an authorised ADB relationship with the headset, the tool cannot bootstrap itself from a cold, unauthorised connection.

## Running the tool

Launch is a single entry point. Double-clicking `BlackRose.bat` or invoking the interpreter directly both start the GUI:

```bash
python BlackRose.py
```

Once a headset is attached, the interface enters one of three states:

1. **Fingerprint and gating.** BlackRose reads model, build, kernel and bootloader lock state, then decides whether the device matches a profile. A hard preflight check runs before any file is pushed.
2. **Already rooted.** If a root channel from an earlier session is still alive (for example a running `brose` agent), the tool detects it, relabels its action button to `rooted`, and populates status rows with the live root channel, SELinux state, lock state and agent health. It explicitly will not layer a second exploit over a live one.
3. **Stock and ready.** When the device is unrooted and the preflight reports `ready_to_root`, the tool proceeds with the matched backend chain.

After elevation, BlackRose starts what the README calls a *socket-free root command agent* — a root command channel that does not open network sockets — and then removes its exploit trace files from the device.

## Backend architecture

The two device families use materially different chains:

- **Quest 3 — `exegol`.** An `io_uring`-based temporary root paired with the `brose` agent. The README states this path is RAM-only and loads no kernel module, which is consistent with an in-memory corruption primitive rather than a persistent kernel extension.
- **Quest 2 — `k3`.** A `uinput`-based temporary root paired with a hidden loadable kernel module named `k3rw`, with SELinux left in Enforcing. The README attributes the pinned Quest 2 profiles to the Quest2Unlocker project; no code provenance or licensing relationship is documented in the available material.

The important architectural observation is that both chains start from the `shell` UID context that ADB provides and escalate to root inside the running kernel — no userland application exploit is delivered, and no remote vector exists.

## Notable features and design constraints

The README makes a set of strong design claims that are central to how the tool should be assessed:

- **Nothing is flashed.** `boot`, `vbmeta`, `system`, RPMB and the Keymaster unlock path are stated never to be touched or included in the package.
- **Integrity flags stay intact.** `ro.boot.flash.locked=1` and `verifiedbootstate=green` are preserved, enforced by a hard preflight check before any file transfer.
- **RAM-only persistence.** A full reboot or power cycle returns the headset to clean, unrooted stock software.
- **Game-agnostic.** The package contains no game package names, hooks or game-specific logic, according to its author.
- **Idempotent session detection.** The tool refuses to re-exploit a device that already has a live root channel and instead surfaces live agent telemetry.
- **Trace cleanup.** Exploit artefacts are deleted after the session starts — an operational hygiene feature that doubles as an anti-forensic capability.

Each of these is an author assertion. Nothing in the supplied context confirms that the published package excludes persistent writes, that the preflight is enforced in code as described, or that trace removal is complete.

## Where it sits among rooting approaches

Compared with the conventional Android rooting route that the README positions itself against — unlocking the bootloader and flashing a modified boot image — BlackRose trades durability for stealth and reversibility. An unlock-based approach survives reboots and tends to trip verified-boot warnings; BlackRose does neither, but it is scoped to a single boot session and to an exact firmware fingerprint, which makes it brittle against any OS update.

Relative to Quest2Unlocker, whose pinned profiles the README credits for the Quest 2 `k3` path, the distinction described is packaging and automation: BlackRose adds device auto-detection, preflight gating, live session status and a GUI on top of profile data attributed to that project. The context does not establish how much code the two share.

Broader comparisons to general-purpose Android root management frameworks are not supported by the supplied material, because BlackRose explicitly avoids the partition-level modifications those toolchains depend on.

## Security significance

The security-relevant property is not root itself but the context in which it is obtained. A root session that coexists with a locked bootloader and a green verified-boot state undermines any downstream trust decision that treats those flags as sufficient evidence of an unmodified software stack — at least for the listed build incrementals and at least until the next reboot. Session-only residence in RAM also slips past integrity models that inspect persistent partitions, and the documented trace-file removal degrades conventional on-device artefact review after the fact.

Secondary impacts during an active session include full read/write reach into application data and process memory, the ability to instrument or tamper with installed applications, and potential extraction of device-resident credentials and tokens. The README states the Keymaster unlock path is never touched, and nothing in the context demonstrates attestation key extraction.

Counterweights are real: the requirement for physical USB access, an already-authorised ADB pairing, Developer Mode being enabled, an exact build match, and the absence of persistence all narrow practical abuse. A reboot ends the session.

## Open questions

The specific kernel defects are unnamed and carry no CVE identifier in the available material, so it is not possible to determine whether they are known-and-patched, known-and-unpatched, or n-day techniques assembled from public research. Also unknown: whether Meta has addressed the underlying issues, the author's identity and reputation, whether the distributed package actually contains the referenced binaries and LKMs, any hashes or signatures for verification, and the true code lineage relative to Quest2Unlocker. The publication timestamp in the feed metadata reads `2027-01-02`, which is inconsistent with the referenced OS releases and should be treated as a data-quality artefact rather than a reliable chronology.

## References

- Sploitus listing: https://sploitus.com/exploit?id=CF405F82-DCC4-5467-B0F7-C771DCAB24F6&utm_source=rss
- Google Android platform-tools (ADB): https://developer.android.com/tools/releases/platform-tools

[Full story](https://bolbolabadi.ir/en/tool.php?slug=blackrose-session-only-root-toolkit-for-meta-quest-2-and-quest-3-1f1a59)

#BlackRose #Meta_Quest #Android_rooting #kernel_exploitation #mobile_security #ADB