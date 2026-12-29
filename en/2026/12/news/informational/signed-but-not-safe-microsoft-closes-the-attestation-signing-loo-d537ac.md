# Signed but Not Safe: Microsoft Closes the Attestation-Signing Loophole for Windows Drivers

![Signed but Not Safe: Microsoft Closes the Attestation-Signing Loophole for Windows Drivers](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/9243d5c1-1b8f-4baa-1831-35bc94f5e600/public)

## Executive Summary

Microsoft will require new production drivers for retail Windows devices to pass Hardware Lab Kit (HLK) testing and obtain signing through the Windows Hardware Compatibility Program (WHCP) beginning in the second half of 2027, according to reporting by GBHackers published on December 21, 2026. Attestation signing — which confirms publisher identity and package integrity but does not certify a driver for Windows — will be reserved for testing and prerelease validation.

The change is a governance and supply-chain measure, not a vulnerability disclosure. There is no CVE, no affected version matrix, and no exploitation activity described against a specific product. Its significance lies in what it targets: a signing path that validates provenance without validating safety, and that has been observed in the wild being used to load kernel components capable of neutralizing endpoint defenses.

Three details matter most for planning. First, the requirement applies to new signing submissions and will not revoke signatures on drivers already signed and installed. Second, the scope explicitly covers non-Plug and Play software drivers, including antivirus drivers, file system and storage minifilters, and system utility drivers. Third, the HLK test surface for software and filter drivers expands from 22 to 41 applicable tests, materially raising the certification burden for vendors that have historically operated outside hardware-centric testing regimes.

## What Microsoft Is Changing

Under the announced policy, WHCP signing becomes the mandatory route to retail customers for new production drivers. Attestation signing remains available but is repositioned as a development and validation mechanism rather than a distribution pathway.

The timeline described in the source is staggered:

- **Second half of 2027** — new production drivers for retail Windows devices must pass HLK testing and obtain WHCP signing. New partners begin moving non-Plug and Play software drivers to WHCP. New Hardware Program accounts no longer receive attestation signing by default.
- **First half of 2028** — existing partners must complete the transition for software and filter drivers.

Attestation-signed drivers are already barred from retail distribution through Windows Update, but the source notes that vendors can still deliver them through other channels. That residual pathway is the gap the policy is designed to narrow. Partners needing to test attestation-signed drivers at scale are directed to approved release channels such as the Windows Insider Program.

Preproduction signing remains available for early development. Such drivers can load with Secure Boot enabled only on devices configured to trust the preproduction signature, rather than on retail systems by default — a meaningful containment property, since it prevents development-signed kernel code from loading on ordinary customer hardware.

For Hardware Program accounts created from the second half of 2027, attestation signing will not be granted by default; requesters will need to explain their testing scenario and describe how production drivers will migrate to WHCP.

## Scope: Beyond Traditional Hardware Drivers

The most consequential element of the announcement is the inclusion of non-Plug and Non-Plug and Play software drivers — specifically antivirus drivers, file system and storage minifilters, and system utility drivers. These components sit deep in the kernel, frequently at the same privilege level as the defenses they are supposed to complement, and they have historically relied on signing paths that did not require the full hardware certification regime.

Microsoft is asking software vendors to package these drivers as primitive drivers, which Windows can manage without binding them to a particular hardware device. The expanded HLK coverage — 41 tests replacing 22 — reflects the broader functional surface these drivers expose.

No specific Windows release, build number, driver name, or vendor is identified as affected in the source. The policy population is defined by signing category, not by version.

## Why the Trust Gap Matters

The rationale is straightforward: attestation signing verifies who published a driver and that the package has not been modified, but it does not certify the driver for Windows and says nothing about whether the code is safe or free of flaws. A valid signature is a statement about provenance, not benignity.

The source cites the Rapuncel infostealer campaign, in which malware used a Microsoft-attested kernel driver to turn off security tools, and alludes to prior reporting on signed drivers that disabled endpoint defenses. Both illustrate the same attacker pattern: obtain a legitimately signed kernel component, load it, and inherit its privileges to dismantle protections.

Notably, the reporting provides no technical detail on the Rapuncel driver itself — no file names, hashes, vendor identity, vulnerable code path, or affected Windows builds. Nothing in this cluster is actionable at the detection-engineering level, and no indicators of compromise are supplied.

## What the Policy Does Not Do

The boundaries of the change are as important as its provisions:

- **It does not revoke existing signatures.** Drivers already signed and installed retain their status, and the source states plainly that the new submission rules do not replace defenses against drivers already in circulation.
- **It does not guarantee future safety.** Certification is a pre-distribution gate. A driver that passes HLK testing can still contain vulnerabilities discovered after release.
- **It does not yet define client-side behavior.** Microsoft has not finalized how retail Windows clients will handle attestation-signed drivers and has committed only to publishing details before any client-side change takes effect. Assumptions about future enforcement should be treated as speculative.
- **It provides no fast lane for emergencies.** Drivers must obtain WHCP signing before reaching retail customers even for urgent security or reliability fixes, which removes the attestation-only shortcut from emergency driver releases.

## Operational Consequences

For organizations that build or ship Windows drivers, the practical effects are timeline compression and expanded test burden. Release engineering will need to account for WHCP as a hard gate rather than an optional badge, and emergency patching workflows that previously leaned on attestation signing will need to be re-examined.

For device manufacturers, the source points to fleet and image hygiene: inventorying attestation-signed drivers present in factory images and update channels, and establishing with hardware and software suppliers when WHCP-signed replacements will be available.

For security teams, the lesson is independent of the 2027–2028 calendar. A Microsoft signature on a kernel driver is not evidence that the driver is safe, and attestation-signed drivers may still arrive through channels other than Windows Update. Driver inventory and allow-listing decisions that treat signature validity as a safety signal inherit that false assumption.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=signed-but-not-safe-microsoft-closes-the-attestation-signing-loo-d537ac)

#Windows_Drivers #Driver_Signing #Kernel_Security #WHCP #Supply_Chain_Security #Microsoft