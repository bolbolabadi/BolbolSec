# Linux Bluetooth SMP Flaw Allows Silent Secure Connections Downgrade to Legacy Just Works

![Linux Bluetooth SMP Flaw Allows Silent Secure Connections Downgrade to Legacy Just Works](linux-bluetooth-smp-flaw-allows-silent-secure-connections-downgr-8fa175.png)

## Executive summary

A Full Disclosure post by Daniel Owens, dated Fri, 25 Dec 2026 and published 2026-12-28, describes a logic flaw in the Linux kernel Bluetooth Low Energy Security Manager Protocol (SMP) responder. The defect is not a memory-safety issue: the responder state machine can treat `SMP_CMD_PAIRING_CONFIRM` and `SMP_CMD_PUBLIC_KEY` as valid next commands before any Public Key exchange has occurred, so an injected Pairing Confirm can skip the Secure Connections confirm-check and restart negotiation through the legacy Temporary-Key path. Under a narrow set of conditions the pairing completes as legacy Just Works, while the stack still reports `BT_SECURITY_MEDIUM` to userspace.

The source lists Linux kernel `6.1.0<=6.1.196`, `6.6.0<=6.6.166`, `6.12.0<=6.12.123`, `6.18.0<=6.18.71`, `7.3.0<=7.3.11`, and `7.4.0`. No CVE identifier, CVSS vector, patch, fixed version, backport list, proof-of-concept, or exploitation report appears in the material. The feed metadata labels the item informational with technical=0/100, but the stated rationale is `no vulnerability records linked — nothing to score`; that label reflects missing record linkage, not a technical impact judgment. This analysis assesses real-world impact as medium because a successful downgrade requires a live pairing window, the responder role, and specific adapter and peer settings, and produces a confidentiality downgrade rather than code execution.

## Technical analysis

In `smp_cmd_pairing_req()`, the host unconditionally arms `SMP_ALLOW_CMD(smp, SMP_CMD_PAIRING_CONFIRM)` before the following `if (test_bit(SMP_FLAG_SC, &smp->flags))` block at line 1848 in 7.4.0. That SC block additionally arms `SMP_CMD_PUBLIC_KEY` and returns to await the public key exchange. The ordering leaves both `SMP_CMD_PAIRING_CONFIRM` and `SMP_CMD_PUBLIC_KEY` simultaneously acceptable for an SC pairing attempt before any Public Key has been exchanged.

If a Pairing Confirm arrives first, `smp_cmd_pairing_confirm()` takes the unexpected-command branch, logs `Unexpected SMP Pairing Confirm`, skips the normal SC confirmation check in `sc_check_confirm()`, and calls `fixup_sc_false_positive()`. That helper clears `SMP_FLAG_SC` and restarts negotiation via `tk_request()`, the pre-Secure-Connections Temporary Key path.

`tk_request()` rejects every authentication method other than plain Just Works while the pairing is in this fallback path. In most configurations the result is not a downgrade: the kernel logs `failed to fall back to legacy SMP` and returns `SMP_UNSPECIFIED`, aborting pairing. The Just Works success return is reached only when the peer's original `auth_req` lacks the man-in-the-middle (MITM) bit and the local host's `io_capability` is `HCI_IO_NO_INPUT_OUTPUT`. Because `fixup_sc_false_positive()` only permits the responder role, the initiator case does not apply.

Legacy Just Works derives the Short-Term Key from `TK = 0` using the cleartext nonces `Mrand` and `Srand`, so no Elliptic-Curve Diffie-Hellman exchange protects the link. A device that expected LE Secure Connections Just Works instead receives a pairing whose key material is recoverable from an over-the-air observation. The downgrade is silent in that the stack still reports `BT_SECURITY_MEDIUM` upward, so neither the application nor the user is told that ECDH protection was dropped.

## Affected systems

- Product: Linux kernel Bluetooth Low Energy Security Manager Protocol implementation in `net/bluetooth/smp.c`.
- Versions explicitly listed in the advisory: `6.1.0<=6.1.196`, `6.6.0<=6.6.166`, `6.12.0<=6.12.123`, `6.18.0<=6.18.71`, `7.3.0<=7.3.11`, and `7.4.0`.
- The advisory headline describes the issue as spanning all supported versions. The source does not provide data on versions before 6.1.0, branches outside the listed ranges, the introducing commit, or a fixed-version boundary.
- The practical exposure is greatest for Linux devices acting as the SMP responder in an LE pairing, particularly headless peripherals without keyboard or display that run with Secure Connections enabled rather than strict SC-only mode. The advisory names fitness trackers, sensors, and simple beacons as the typical profile.

## Impact

A successful downgrade removes ECDH passive-eavesdropping protection for that pairing. It does not by itself provide code execution or immediate key recovery; the attacker still needs Bluetooth LE proximity, a pairing window, and either a rogue-initiator or active man-in-the-middle position. Where the device has I/O capability and MITM protection is negotiated, the same injected Pairing Confirm tends to abort pairing with `SMP_UNSPECIFIED`, producing a disruption or denial-of-pairing outcome rather than a confidentiality break. The provided material reports no exploitation in the wild, no published proof-of-concept, and no vendor confirmation.

## Mitigation

The source identifies strict `HCI_SC_ONLY` as the configuration distinction from the vulnerable `HCI_SC_ENABLED` posture; enforcing SC-only removes the legacy Temporary-Key fallback path that the downgrade depends on. The advisory names the flag but does not document the userspace or management-interface procedure for setting it on a given distribution. No patch, upstream commit, stable-branch backport, or fixed version is supplied, so version numbers alone do not establish a fixed release.

Where SC-only cannot be enforced, the advisory notes that avoiding pairings with peers that omit the MITM bit while the local adapter reports `HCI_IO_NO_INPUT_OUTPUT` reduces exposure. That is a weak control rather than a fix, because the combination is the default posture of many headless peripherals.

Detection options described in the source include kernel log monitoring for `Unexpected SMP Pairing Confirm` and `failed to fall back to legacy SMP`, HCI/SMP capture analysis for a Pairing Confirm arriving before the Public Key exchange during an SC-negotiated pairing, and out-of-band verification that a completed pairing actually performed the ECDH exchange. `BT_SECURITY_MEDIUM` is reported even after a downgrade, so the userspace security level alone does not distinguish SC Just Works from legacy Just Works. Repeated `SMP_UNSPECIFIED` pairing failures on MITM-capable devices may indicate a rogue-initiator disruption attempt.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=linux-bluetooth-smp-flaw-allows-silent-secure-connections-downgr-8fa175)

#Linux_Kernel #Bluetooth_SMP #Secure_Connections_Downgrade #Legacy_Just_Works #Vulnerability_Advisory