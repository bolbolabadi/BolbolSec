# Slinky v2.4 'Zero Control': Embedded-JRE Windows RAT Packs Worm Spread, Infostealer and a Remote Wiper

![Slinky v2.4 'Zero Control': Embedded-JRE Windows RAT Packs Worm Spread, Infostealer and a Remote Wiper](slinky-v2-4-zero-control-embedded-jre-windows-rat-packs-worm-spr-138acb.png)

**Scope note:** no CVE identifier, CVSS vector, CWE mapping, affected-version range or vendor patch exists in the source material for this item. The intelligence describes a malware family and its analysis artifacts, not a patchable defect in a product, so where a conventional advisory would quote a severity score this article states plainly that none is available.

## Overview

A repository authored by lalaio1, timestamped 2026-12-30, documents the static reverse engineering, passive OSINT and Java-layer reconstruction of a Windows sample that identifies itself internally as `Slinkyv2.4`, project name "Zero Control". The author's verdict is malware confirmed, categorised as remote access trojan, infostealer, worm and wiper. The item surfaced through the Sploitus aggregator, but the published content is defensive research — strictly static analysis with no execution of the sample and no requests sent to the command-and-control server — rather than weaponised exploit code.

The work includes a compilable reconstruction of the Java component (45 source files producing 102 original classes, with a build script and a bytecode-comparison fidelity audit), text IOCs, YARA rules, a list of resolved obfuscated strings, and passive OSINT covering 48 indicators and 35 primary evidences drawn from RDAP, DoH, Certificate Transparency, URLScan, Hackertarget, the Wayback Machine and OTX.

## Sample identifiers

| Field | Value |
|---|---|
| Internal identity | `Slinkyv2.4` / "Zero Control" |
| Analysed file | `Slinkyv2.4-standalone.exe` |
| Size | 33,216,306 bytes |
| SHA-256 | `8d33642c1ccd7ffdaf4ba57af969f5ebf070a107853c741eb0ca8c1806f3cb5b` |
| MD5 | `251fb6913553c15d2135eee5031f3a94` |
| Format | PE32+ x86-64 (MinGW-w64) with overlay containing `app.jar` and JRE 21.0.12.1 |
| Configuration | `META-INF/vanilla.dat`, XOR-obfuscated with `zero::v1::fabric-jvm21` |
| Configured C2 | `wss://zerocontrol.online:443/agent/u-81ae078163e19c4e5f105efe` |

One small internal inconsistency is worth recording for analysts building detections from this material: the project's own badge advertises Java 17, while the sample description lists an embedded JRE 21.0.12.1. The README refers to the bundled runtime as JRE 21 in its overview and as JRE 21.0.12.1 in the summary table. This does not change the verdict, but it is the kind of detail that matters when writing version-based signatures.

## Architecture and command-and-control

The executable is a MinGW-w64 PE32+ launcher whose overlay carries an obfuscated `app.jar` and a complete Java runtime. The malicious logic lives in the Java layer and communicates with the operator over a WebSocket TLS channel on port 443, using the configured path `/agent/u-81ae078163e19c4e5f105efe` on `zerocontrol.online`. A helper referenced as `/api/h` appears in the source material as part of the analysed tooling; its behaviour is not described in the excerpt, and the project explicitly warns that it, the original sample and the reconstructed JAR must only ever be handled in an isolated, authorised laboratory.

Surveillance and interaction primitives are delegated to a native library, `zmedia.dll`, which the source associates with screen capture, camera, audio, microphone and input injection. Configuration is read from `META-INF/vanilla.dat` and deobfuscated with the XOR key `zero::v1::fabric-jvm21` — a static, file-embedded secret that defenders can use both for scanning and for decoding captured configuration blobs.

## Affected systems

There is no product-version matrix, because the sample is standalone commodity-style malware rather than an exploit against a specific application. The affected surface is Windows x86-64 endpoints on which the launcher is executed. Two architectural choices widen that surface in practice:

- **Embedded runtime.** Because a JRE is shipped inside the overlay, the implant does not require Java to be installed on the victim host, so standard inventory assumptions about Java absence do not function as a control.
- **Single-file packaging.** The whole capability set arrives as one 33 MB executable with a large overlay, which is convenient for distribution through chat platforms and mod-sharing channels.

The source also describes worm-like propagation, but the specific mechanism, the exact Minecraft mod lures and the Discord distribution steps are not reproduced in the available excerpt and remain unknown here.

## Delivery and propagation

According to the README, spread occurs through Minecraft mods and through Discord, placing the delivery vector in socially engineered, trojanised content aimed at gaming communities. The reconstruction and analysis were performed passively, so the C2's current liveness, the operator's identity and any infrastructure reuse are unverified in this material. Equally absent: victim counts, vendor campaign naming, attribution and telemetry-based confirmation of in-the-wild exploitation at scale.

## Detection opportunities

The published detection package is the most immediately useful part of the release. Hunting can begin with the hash pair above, then move to structural and behavioural indicators: PE32+ executables with unusually large overlays containing `app.jar` and a bundled runtime, the on-disk artifact `META-INF/vanilla.dat`, unexpected `zmedia.dll` loads, and processes capturing camera, microphone or screen content or injecting input. The resolved obfuscated-string list is intended to seed string-based signatures, and the YARA rules and IOC text files are published alongside the report.

## Mitigation

No patch applies, since no product vulnerability is described; detection, exposure reduction and containment are the available levers.

- **Endpoint hunting.** Search for the SHA-256 and MD5 values across endpoint telemetry and web or mail proxies, and deploy the YARA rules and IOC files from the repository.
- **Network control.** Block or sinkhole `zerocontrol.online` and alert on outbound WebSocket sessions over 443 to `/agent/u-81ae078163e19c4e5f105efe`, particularly from hosts with no business reason to reach that destination. Certificate Transparency and passive-DNS entries in the OSINT package support infrastructure pivoting.
- **Exposure reduction.** Treat executables and mod bundles obtained from Minecraft mod channels and Discord as untrusted content, apply application allowlisting in gaming-heavy environments, and remove unnecessary local administrative rights so a launcher cannot silently install itself.
- **Wiper resilience.** Because destruction can be triggered remotely, offline and immutable backups — with restore procedures validated in advance — are the only reliable protection for any host that may have run the sample.
- **Response.** On a hash or C2 hit, isolate the host, assume credential and session-token theft given the infostealer capability, rotate credentials and revoke Discord and gaming-account sessions from a clean device, and treat unexplained data loss as possible intentional wiper activity rather than hardware failure.

## Unresolved questions

C2 liveness, actor attribution, prevalence and confirmed in-the-wild exploitation cannot be established from a single self-published README. The publication timestamp of 2026-12-30 is reported as-is and has not been independently verified. Any severity statement about this family should be revisited once vendor threat-intelligence or telemetry sources become available.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=slinky-v2-4-zero-control-embedded-jre-windows-rat-packs-worm-spr-138acb)

#Zero_Control #Slinky_RAT #Java_RAT #Infostealer #Malware_Analysis