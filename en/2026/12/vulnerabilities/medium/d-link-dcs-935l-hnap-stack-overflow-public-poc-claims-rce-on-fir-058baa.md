# D-Link DCS-935L HNAP Stack Overflow: Public PoC Claims RCE on Firmware 1.10.01 and Earlier — No CVE Assigned

![D-Link DCS-935L HNAP Stack Overflow: Public PoC Claims RCE on Firmware 1.10.01 and Earlier — No CVE Assigned](d-link-dcs-935l-hnap-stack-overflow-public-poc-claims-rce-on-fir-058baa.png)

A researcher-style proof-of-concept write-up circulating on the exploit aggregator sploitus.com describes a stack-based buffer overflow in the HNAP service of the D-Link DCS-935L network camera, with the stated outcome of remote code execution. The document is a README-style technical narrative rather than a coordinated disclosure record: it carries no CVE identifier, no CVSS vector, no vendor advisory reference, no fixed firmware version, and no independent confirmation of the finding.

Because of that gap, the item sits in an awkward category that security teams see frequently — a technically detailed claim about an embedded device that no vulnerability database currently tracks. The analysis below separates what the write-up actually asserts from what remains unverified.

## Affected systems

| Attribute | Detail per the source |
|---|---|
| Vendor | D-Link (`http://www.dlink.com/`) |
| Product | DCS-935L network camera |
| Affected firmware | DCS-935L ≤ 1.10.01 (1.10.01 and earlier) |
| Vulnerable component | `/web/cgi-bin/hnap/hnap_service` |
| Architecture implied | MIPS (payload and return-address discussion references `$ra`) |

The source says nothing about later firmware releases, about other DCS-series models that may share the same HNAP handler, or about whether the vulnerable code is common across the family. Treating sister models as affected would be speculation, not analysis.

## What the write-up describes

The claimed execution path is straightforward. The HNAP handler enters through `sub_402280`; the submitted XML must indicate that authentication is required; the service completes login and retrieves a "Private Key"; control then passes to `sub_4021EC`, where the `SetDeviceSettings` business logic runs. Inside that handler the service extracts the `<AdminPassword>` element, zeroes a fixed-size stack buffer with `memset`, and calls `AESDecrypt` with the private key, the extracted value, and that stack buffer as the destination.

`AESDecrypt` in turn delegates to a conversion routine, `sub_41B20C`, which writes the converted bytes into the caller's fixed-size buffer. According to the write-up, that routine performs no length validation at all — an arbitrarily long `<AdminPassword>` value is copied past the end of the buffer. That is a textbook unbounded-copy stack overflow, and the write-up states that the saved `$ra` can be overwritten so that control flow is redirected when `AESDecrypt` returns.

## Why the hex conversion is the interesting part

Delivering binary shellcode through an XML field is normally impractical: parsers reject raw binary, and a NUL byte alone will typically break parsing. The write-up argues that `sub_41B20C` converts a printable hexadecimal string into the corresponding raw bytes in memory. If accurate, that means an attacker can submit nothing but alphanumeric characters and still have executable MIPS machine code reconstructed inside the target process — a filter bypass that arrives as a side effect of the vulnerable function itself. Combined with the missing length check, the two defects form a single exploitation chain rather than two separate issues.

## Preconditions that gate real-world exploitation

The write-up is explicit that authentication must succeed and the private key must be retrieved before the vulnerable branch is reached. That is a significant practical constraint: an attacker needs default, weak, reused, or otherwise obtained credentials, or a separate authentication bypass that this document does not describe. HNAP endpoint reachability is the second gate — the camera's management interface must be exposed to the attacker, whether through port forwarding, a UPnP-created mapping, DMZ placement, or adjacency on the same network segment.

If both conditions are met and the primitive behaves as described, the consequence is code execution with the privileges of the `hnap_service` process: full compromise of the camera and a foothold on the network it sits on.

## Verification status and caveats

Several details argue for caution before treating this as a confirmed high-severity vulnerability in reporting workflows:

- **No CVE and no vendor record.** Nothing in the supplied material ties this to a D-Link advisory, a patch release, or a vulnerability database entry. Automated scanners keyed to CVE identifiers will not flag these devices.
- **Truncated exploit narrative.** The supplied text ends mid-sentence at the point where the overwritten return address is about to be used. Whether a complete, reliable exploit has been published is not established.
- **Unaddressed mitigations.** The write-up does not discuss ASLR, NX, stack canaries, or any other hardening present in the binary, nor how the AES decryption step affects payload bytes. On embedded MIPS targets these factors strongly influence reliability.
- **Draft-quality metadata.** The author field is a placeholder ("[Your Username]") and the published timestamp reads 2026-12-27, which is inconsistent and suggests unreliable feed metadata rather than a meaningful disclosure date.
- **Automated scoring artifact.** A pipeline assessment attached to this item rated technical 0/100 and severity informational with the reasoning "no vulnerability records linked — nothing to score." That reflects the absence of a database record, not a judgement that the underlying bug is harmless.

## Detection opportunities

Network monitoring can be pointed at HTTP POST requests to `/cgi-bin/hnap/hnap_service` that carry unusually long `<AdminPassword>` values or long contiguous hexadecimal strings inside XML bodies, and at `SetDeviceSettings` calls with anomalous payload sizes. On the device side, `hnap_service` crashes, watchdog reboots, and repeated service restarts are the ordinary side effects of failed overflow attempts and are worth alerting on if the camera's logs are collected. A successful compromise would more likely show up as unexpected outbound connections from camera IPs, new listening services, or anomalous processes. Because no CVE exists here, asset inventory — not scanning — is the reliable way to find DCS-935L units and record their firmware versions.

## Mitigation

No fix, fixed version, or vendor advisory is identified in the source. D-Link's support pages for the DCS-935L should be checked directly for firmware newer than 1.10.01 and for any security advisory covering the HNAP service; a patch should not be assumed to exist. If no fix is available, the device should be treated as an end-of-support risk.

Exposure reduction measures that follow from the described attack path:

- Eliminate internet exposure for the camera — no port forwarding, no DMZ placement, and no UPnP-initiated mappings; confirm UPnP is disabled on the router.
- Restrict management access to a trusted VLAN or dedicated management network and block inbound access to the camera's HTTP/HNAP port from untrusted segments.
- Replace default credentials with unique, strong passwords. The described exploit requires successful authentication, so credential hygiene is a direct control rather than a general hygiene recommendation.
- Segment IoT and camera traffic, and deny camera-initiated outbound internet connections except where operationally required.
- Where the device's functionality permits, disable HNAP and remote management features entirely.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=d-link-dcs-935l-hnap-stack-overflow-public-poc-claims-rce-on-fir-058baa)

#D-Link_DCS-935L #stack_buffer_overflow #IoT_security #remote_code_execution #vulnerability_research #embedded_devices