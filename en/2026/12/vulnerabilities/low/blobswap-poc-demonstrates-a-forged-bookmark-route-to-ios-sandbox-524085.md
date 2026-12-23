# blobswap PoC Demonstrates a Forged-Bookmark Route to iOS Sandbox Extensions via VoiceShortcuts XPC

![blobswap PoC Demonstrates a Forged-Bookmark Route to iOS Sandbox Extensions via VoiceShortcuts XPC](blobswap-poc-demonstrates-a-forged-bookmark-route-to-ios-sandbox-524085.png)

# blobswap: forged bookmark data as an iOS sandbox-extension path

## Executive summary

A public exploit-code listing on Sploitus (published 2026-12-21) describes **blobswap**, an iOS proof-of-concept application whose stated goal is to obtain sandbox extension tokens that grant file access to arbitrary paths on a device. The mechanism it documents is a chain of three elements: a connection to the private VoiceShortcuts XPC service, a binary parser/rebuilder for Apple bookmark data, and consumption of the sandbox scope that the service returns.

The listing is exploit code, not a vendor advisory. **No CVE identifier, no CVSS vector, no affected-version matrix, no fixed-version statement and no vendor acknowledgement appear in the source material.** The listing's own scoring metadata records a technical score of 0/100 and an overall severity of "informational," with the explanation that there are no linked vulnerability records to score. That gap is the single most important fact about this release: the technique is described in detail, but its validity as a vulnerability — and the population of devices it applies to — remains unconfirmed.

What makes the write-up worth attention is the trust question it poses rather than the tooling it ships. If a privileged, Apple-signed service derives a sandbox extension from a file provider identifier embedded in client-supplied bookmark bytes, then the boundary between an app's container and the rest of the filesystem depends on how carefully that identifier is validated. The source does not demonstrate that validation is missing in shipping iOS builds; it demonstrates an implementation that assumes it is.

## What the source actually contains

The repository structure named in the listing is small and legible:

- `blobswap/exploit/blob_swap.m` — the exploit module, using `NSXPCConnection` against the `com.apple.siri.VoiceShortcuts.xpc` Mach service and calling `sandbox_extension_consume` with the returned token.
- `blobswap/exploit/bookmark.m` — a binary parser and rebuilder for Apple bookmark data structures, able to locate and replace the file provider identifier at key `0x2070` (`bm_replace_fpid`).
- `blobswap/views/ContentView.swift` and `blobswap/blobswap.swift` — a SwiftUI presentation layer showing generated tokens, a signing-requirements card, and a scrollable log.

No crash artifacts, kernel debugging output, or device/version test matrix accompany the description. There is no statement about which iOS releases were tried, whether the technique succeeded, or whether Apple treats the behaviour as intended design.

## Technical walkthrough

The chain described in the source proceeds in four movements.

**1. Connection.** `bs_connect` dynamically loads the private VoiceShortcuts framework and opens an `NSXPCConnection` to the `com.apple.siri.VoiceShortcuts.xpc` Mach service, using the `VCVoiceShortcutManagerXPCInterface` protocol as the remote interface.

**2. Carrier.** A function creates a bookmark for the iCloud Documents directory and resolves it through the XPC proxy. The service returns a sandbox scope token, which the app consumes via `sandbox_extension_consume`. At this stage the app holds a legitimate extension for a path it legitimately bookmarked.

**3. Substitution.** The bookmark module parses the binary bookmark structure and extracts the file provider identifier stored at key `0x2070`. That identifier is replaced with a forged string aimed at a relative path-traversal target, and the whole bookmark binary is rebuilt with `bm_replace_fpid`.

**4. Resolution.** The forged bookmark is sent back through the same XPC proxy. If the service derives the extension from the identifier inside the bookmark rather than from a value it validates independently against the caller's entitled container, the returned token can be consumed to reach the traversal target — arbitrary paths rather than the bookmarked container.

The weakness class, as characterised by the source, is a trust-boundary failure in bookmark resolution: a privileged service mints a capability from serialized data the client controls. The attack vector is strictly **local** — a malicious or specially provisioned app already running on the device. Nothing in the material suggests remote reachability or a network-facing component.

## Affected systems

iOS is the only platform identified in the source. The specific components implicated are:

- The private **VoiceShortcuts** service exposed as the Mach service `com.apple.siri.VoiceShortcuts.xpc`.
- The `VCVoiceShortcutManagerXPCInterface` protocol used to reach it.
- The bookmark-resolution path that returns sandbox extension tokens, including the file provider identifier field at key `0x2070`.

**Version coverage is unknown.** The listing contains no iOS version numbers, build numbers, device model constraints, or statements about which releases are vulnerable versus fixed. No reader should conclude that a particular iOS release is or is not affected on the basis of this document.

## Preconditions that constrain exploitation

Two conditions materially narrow the practical reach of this technique, and both are stated in the source rather than inferred.

First, the app's own UI displays signing instructions referencing the **`com.apple.developer.siri` entitlement**. That entitlement is not freely available to arbitrary developers, which points toward sideloaded, enterprise-signed, developer-signed, or otherwise specially provisioned distribution rather than ordinary App Store installation. Whether App Store review would reject such an app is not addressed in the material and remains unconfirmed.

Second, the UI references **Siri permission requirements**, implying that user-granted Siri permissions form part of the path. The minimum permission set actually needed in practice is not established by the source.

Together these preconditions place the technique well outside the profile of commodity iOS malware, which typically seeks no entitlements and no user-visible permission grants.

## Exploit maturity and threat activity

Maturity is **proof-of-concept**. The listing presents structured source files consistent with a working implementation, but nothing in the provided context indicates weaponisation, integration into a jailbreak or post-exploitation framework, or use against any target.

**No in-the-wild exploitation is reported.** No vendor, researcher, or incident response source in this material describes observed abuse. The listing's technical score of 0/100 with the note "no vulnerability records linked — nothing to score" reinforces that this has not been triaged as a scored vulnerability by the aggregator.

Impact, if the technique works as described on a given build, would be filesystem access outside the app's container — a meaningful confidentiality and integrity concern on a platform where cross-app data isolation is the core security property. The source does not demonstrate escalation to kernel compromise, persistence, or code execution in another process, so impact claims should stay scoped to file access.

## Mitigation

**Patch status: unknown.** No vendor advisory, fixed version, or remediation guidance accompanies this release. The architecturally correct fix sits with the service: validate the file provider identifier against the caller's entitled container and decline to issue a sandbox extension for a resolved path outside the caller's permitted scope. Whether Apple already performs such validation, or has changed it, is not stated anywhere in the source material and cannot be assumed in either direction.

Defensive options derived strictly from the described mechanics:

- **Entitlement inventory.** An app carrying `com.apple.developer.siri` without a genuine Siri or Shortcuts integration purpose is the clearest available signal. Enumerating holders of that entitlement across a managed fleet is the highest-value check this material supports.
- **Provisioning control.** Restricting installation sources through MDM, inventorying enterprise- and developer-signed apps, and limiting sideloading where policy permits all reduce the population of apps that could satisfy the signing precondition.
- **Surface reduction.** The described chain touches Siri permissions; devices and user populations that do not need Siri enabled present a smaller attack surface.
- **Data placement.** The exploit uses the iCloud Documents directory as its carrier. Reducing the volume of sensitive material held locally, and relying on cloud-side controls for data at rest, limits what a successful extension could reach.
- **Handling.** blobswap is functional exploit code and is not appropriate for production devices.

**Detection angles.** Telemetry on iOS is limited, but where visibility exists — jailbroken research devices, custom instrumentation, MDM app inventories — the strings this source provides are concrete: connections to `com.apple.siri.VoiceShortcuts.xpc` outside normal Siri/Shortcuts behaviour; repeated bookmark resolution against that proxy, particularly in loops; `sandbox_extension_consume` calls whose resulting scope extends beyond the consuming process's expected container; and bookmark structures whose file provider identifier at key `0x2070` carries traversal sequences or does not correspond to the bookmarked container.

## Intelligence gaps

Unresolved in the provided context, and not to be inferred: whether a CVE has been assigned or requested; CVSS scoring; affected and fixed iOS versions; whether the behaviour is a defect or a mis-scoped design; the minimum entitlement and permission set required in practice; whether App Store distribution is viable for such an app; whether any exploitation has occurred; and whether any patch exists. Closing these requires the original repository, Apple's security advisory feed, or independent reproduction — none of which are present in this source set.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=blobswap-poc-demonstrates-a-forged-bookmark-route-to-ios-sandbox-524085)

#iOS #sandbox_escape #XPC #VoiceShortcuts #bookmark_data #Apple_security