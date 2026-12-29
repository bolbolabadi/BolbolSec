# Lazarus Rebuilds BLINDINGCAN: Rewritten Backdoor Turns a Japanese Host Into a Browser-Credential Theft Platform

![Lazarus Rebuilds BLINDINGCAN: Rewritten Backdoor Turns a Japanese Host Into a Browser-Credential Theft Platform](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261225-9bd1fb39a9-Lazarus-Hackers-Deploy-Rewritten-BLINDINGCAN-Backdoor.webp/Featuredimage)

## Overview

A Windows endpoint in Japan was used in November 2026 as a staging ground for a rebuilt version of the BLINDINGCAN backdoor, according to a Gen Threat Labs investigation published on December 23 and reported by GBHackers on December 25, 2026. The implant did not act as a standalone espionage tool in this intrusion. It functioned as a delivery and orchestration layer for a toolkit built around one objective: extracting reusable credentials and live browser sessions.

The reporting attributes the activity to Lazarus. That attribution originates with Gen Threat Labs as relayed by the outlet and should be treated as a claim rather than an established fact; no independent corroboration appears in the material reviewed here.

Two things make this case worth attention beyond the actor label. First, the implant was rewritten at the code level while preserving its earlier command vocabulary — a design choice that points toward continuity of operator infrastructure rather than a new toolchain. Second, the tooling deliberately targets the layer beneath stored passwords: the encryption keys that protect browser data and the session cookies that survive a password reset.

## Campaign timeline

The sequence below reflects the artifacts and detections described by Gen Threat Labs. All dates fall in 2026 unless otherwise noted.

| Date | Event as reported |
|---|---|
| September | A related loader is identified on a machine in the Philippines. The finding widens the loader family's known footprint but does not establish that the full chain executed there. |
| November 9 | Earliest artifact recorded on the primary machine in Japan. |
| November 11 | Memory telemetry shows a stager executing inside the WmdmPmSp Windows service, hosted under `svchost.exe`. The stager downloads the 64-bit backdoor and loads it into the same process. |
| November 12 | ChromElevator credential stealer is captured in memory inside a signed Microsoft executable in the `DnsCache` directory. |
| November 16 | BLINDINGCAN writes a separate pair of tools designed to recover the App-Bound Encryption key used by Chrome and Edge. |
| December | A second machine in Japan yields related loaders; the full chain is not confirmed there. |
| December 23 | Gen Threat Labs publishes its investigation. |
| December 25 | GBHackers publishes its report. |

The chain was traced backward only as far as an already-persistent Windows service. How the attackers first obtained a foothold is not established in the reporting, and neither is the volume or identity of data ultimately removed.

## The rewritten implant

Gen Threat Labs reports finding no shared code between the November 2026 implant and the BLINDINGCAN variant documented in October 2025. What carried over is behavioral: the same commands and response formats for routine tasks such as enumerating drives, browsing directories and transferring files.

That combination — new code, old protocol — suggests the rewrite was built to remain compatible with the operators' existing server-side tooling. This is an inference drawn from the reported continuity, not something the source states outright, but it is the most economical explanation for preserving an otherwise incidental interface.

Underneath, the implant uses a conventional modern stack: X25519 for key agreement, ChaCha20 for session encryption, LZMA for compression and libcurl for network transport. None of these components is exotic; the significance lies in the operational discipline around them. Configuration is stored in files named to resemble Windows code-page tables, one of which is `C_27098.NLS`.

The implant also performs common administrative actions without launching the corresponding Windows utilities. That removes the separate process-creation events such tooling would normally generate, which means host-based detection anchored solely to process creation will miss a meaningful share of the backdoor's activity.

## Sideloading infrastructure

Delivery of secondary tooling relied on three DLL sideloading arrangements placed in directories named `OpenAI`, `DnsCache` and `LINE` under `%LOCALAPPDATA%`. The technique lets malicious code execute inside a legitimate, signed process image, mirroring other Lazarus operations that abuse signed executables.

The directory names are camouflage, and the reporting is explicit on this point: they do not establish that any of the named products was compromised. Reading brand attribution into a folder name would be a mistake.

What ran through the `OpenAI` and `LINE` loaders was not determined. The `DnsCache` directory is the one with concrete telemetry behind it.

## Browser data theft

On November 12, researchers captured the publicly available ChromElevator credential stealer executing in memory inside a signed Microsoft executable located in the `DnsCache` directory. The assessment is that the adjacent malicious library most likely loaded it. That build could collect cookies, saved passwords, payment information and tokens from several Chromium-based browsers. The encrypted payload files were not recovered, so the specific targets of that run remain unconfirmed.

Four days later, the backdoor wrote a second, purpose-built pair of tools directed at the key material Chrome and Edge use to protect stored browser data — specifically, recovery of the App-Bound Encryption key.

The distinction between the two efforts matters operationally. ChromElevator extracts stored data directly. The custom pair goes after the protection layer itself. And a stolen live session cookie can preserve access to an account even after the password is changed, because it bypasses the re-authentication step entirely. Combined with three keylogger builds that recorded keystrokes and clipboard contents — writing to `ThumbCaches.db` and `ClipCaches.db`, filenames styled to look like ordinary Windows cache artifacts — the toolkit is oriented toward durable, reusable access across personal and enterprise accounts, including SaaS sessions reachable from the browser.

## Targeted sectors and geographies

The reporting does not name victim sectors. Geographically it documents one confirmed host in Japan, a second Japanese machine in December where related loaders but not the full chain were observed, and a machine in the Philippines in September where loaders were also detected. That is the extent of what the sources support; broader sectoral or regional targeting patterns cannot be derived from this material.

## Attribution and confidence

Attribution to Lazarus is a claim made by Gen Threat Labs as relayed by GBHackers. The supporting elements described are the reuse of BLINDINGCAN command and response formats, the DLL sideloading pattern consistent with previously reported Lazarus operations, and the tooling's focus on browser secrets. None of these is dispositive on its own, and no hashes, domain list or raw telemetry accompany the material available here.

Confidence in the described mechanics is moderate. The narrative is technically coherent and internally consistent, but it rests on a single upstream investigation relayed by a single outlet. Explicit unknowns include the initial access vector, what was actually exfiltrated, what the `OpenAI` and `LINE` loaders executed, and whether the Philippine and second Japanese detections represent the same full chain.

## Detection opportunities

The reporting points defenders toward artifact correlation rather than any single familiar filename. The combinations it highlights are unexpected Windows service registrations alongside outbound traffic to the reported domains, and signed Microsoft executables loading unexpected libraries from user-writable directories. Anomalous `.NLS` files in unexpected locations and the appearance of `ThumbCaches.db` or `ClipCaches.db` outside their expected system paths are additional leads. Memory telemetry is a primary sensor here: both the stager and the ChromElevator sample were observed in memory inside legitimate processes, not as standalone binaries on disk.

The domains referenced in the reporting are not enumerated in the material available for this article. Defenders seeking concrete network indicators will need the original Gen Threat Labs publication.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=lazarus-rebuilds-blindingcan-rewritten-backdoor-turns-a-japanese-995640)

#Lazarus_Group #BLINDINGCAN #DLL_sideloading #browser_credential_theft #session_cookie_theft #APT_malware