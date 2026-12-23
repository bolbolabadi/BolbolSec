# Wireshark 5.0.1 Closes 17 Vulnerabilities, Including an Untrusted-Code Path and a Windows NTLM Credential Leak

![Wireshark 5.0.1 Closes 17 Vulnerabilities, Including an Untrusted-Code Path and a Windows NTLM Credential Leak](https://cybersecuritynews.com/wp-content/uploads/2026/12/Wireshark-5.0.1-Addresses-17-Vulnerabilities.webp)

## What the vendor announced

The Wireshark project shipped version 5.0.1 of its open-source network protocol analyzer alongside a batch of 17 security advisories dated December 16, 2026. The release is a security and maintenance update rather than a feature release, and it follows the debut of the 5.0 branch, which introduced the ability to display which local application or service sent or received a packet when that information was recorded in a capture.

According to the project, the unusually large number of advisories reflects two drivers: an internal review of the codebase and a recent increase in AI-assisted vulnerability reports submitted by outside researchers. The 17 items are distributed across three functional areas — the application interface, packet decoding, and capture file handling.

The two issues that go beyond availability impact are **CVE-2026-152831** and **CVE-2026-153957**. The remaining fifteen are robustness defects: crashes, hangs, infinite loops, memory leaks and memory exhaustion.

## Affected products and versions

The vendor's guidance, as reported, is straightforward:

| Installed version | Recommended target |
| --- | --- |
| Wireshark 5.0.0 | 5.0.1 or later |
| Wireshark 4.6.0 through 4.6.10 | 4.6.11 or later, without switching release branches |

The source material does not map individual CVE identifiers to individual release branches, does not state whether all 17 issues are present in both branches, and does not address older or end-of-life branches. A one-to-one correspondence between the advisory list and the 4.6.11 fix set should not be assumed without consulting the project's own release notes and advisories.

## The two issues with impact beyond availability

### CVE-2026-152831 — potential code execution in the Export Objects preview

The affected component is the Preview feature inside the Export Objects dialog, which analysts use to inspect objects recovered from captured network traffic. Per the advisory, previewing an object taken from a malformed capture file could cause Wireshark to execute untrusted code.

The distinction the advisory draws is important: the source does not state that simply opening a capture file triggers execution. The preview action is the trigger. Wireshark reported that it was unaware of any exploits for this issue at the time of publication. No CVSS score, attack complexity or privilege requirement is provided in the available material, so the practical reliability of exploitation cannot be assessed from it.

### CVE-2026-153957 — potential NTLM credential disclosure on Windows

This issue affects the Capture File Properties dialog on Windows and is credited to researcher Digant Prajapati. The advisory states that the dialog could disclose NTLM authentication credentials, the Windows authentication protocol.

Two limits are explicit in the source: the advisory does not say that plaintext passwords are exposed, and the project reported no known exploits at publication. The underlying mechanism is not described in the available material — in particular, whether the exposure involves NetNTLM challenge/response material usable for relay or offline cracking, or something narrower. The form and reusability of any disclosed material should therefore be treated as unknown rather than assumed.

## The remaining fifteen advisories

These are denial-of-service class defects, overwhelmingly located in protocol dissectors — the components that translate raw packets into readable protocol fields — plus one capture file parser.

| CVE | Affected component | Potential impact |
| --- | --- | --- |
| CVE-2026-152845 | XMPP protocol dissector | Memory leak |
| CVE-2026-152844 | TCPCL protocol dissector | Application crash |
| CVE-2026-152843 | Multiple protocol dissectors | Application crashes |
| CVE-2026-152842 | Multiple protocol dissectors | Application hangs and memory leaks |
| CVE-2026-152841 | TTL capture file parser | Memory exhaustion |
| CVE-2026-152840 | Multiple protocol dissectors | Application crashes |
| CVE-2026-152839 | Multiple protocol dissectors | Application crashes |
| CVE-2026-152838 | Multiple protocol dissectors | Application crashes and infinite loops |
| CVE-2026-152836 | Multiple protocol dissectors | Memory leaks and memory exhaustion |
| CVE-2026-152837 | Multiple protocol dissectors | Application crashes |
| CVE-2026-152830 | Multiple protocol dissectors | Application crashes |
| CVE-2026-152834 | ESP protocol dissector | Application crash |
| CVE-2026-152835 | Multiple protocol dissectors | Infinite loops |
| CVE-2026-152833 | SPDY and IMF protocol dissectors | Application crashes |
| CVE-2026-152832 | SMPP protocol dissector | Infinite loop |

Individually these are low-impact. Collectively they matter operationally because Wireshark is routinely pointed at untrusted evidence: captures pulled from compromised hosts, submitted by third parties, or collected during live incident response. A crash, hang or memory-exhaustion condition mid-analysis can interrupt an investigation, disturb the analyst's working state, or force re-processing of large capture sets even where no code execution occurs. The TTL parser issue, CVE-2026-152841, sits in file parsing rather than protocol decoding, which means it can be reached during the initial load of a crafted file rather than requiring navigation to a specific packet.

## What the project recommends

The vendor's recommended action is to upgrade: 5.0.0 to 5.0.1 or later, and 4.6.0 through 4.6.10 to 4.6.11 or later. Because Wireshark is often installed as a portable or user-managed tool outside central patch management, the practical challenge is inventory — analyst workstations, jump hosts, forensic virtual machines and containerized tooling all need to be checked, not only managed endpoints.

## What the available material does not say

The source is a trade-press summary that references, but does not reproduce, the primary advisories. It provides no CVSS scores or vectors, no weakness classifications, no per-CVE affected-version matrix, no technical root-cause description for CVE-2026-152831, and no detail on how the NTLM disclosure in CVE-2026-153957 occurs. It also does not state whether exploitation of the fifteen availability issues has been observed. Patch-priority decisions should be based on the project's December 16, 2026 advisories and release notes directly.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=wireshark-5-0-1-closes-17-vulnerabilities-including-an-untrusted-88e97b)

#Wireshark #network_security #vulnerability_management #NTLM #protocol_analysis #patch_release