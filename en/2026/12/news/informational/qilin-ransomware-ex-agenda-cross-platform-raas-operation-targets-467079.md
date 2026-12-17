# Qilin Ransomware (ex-Agenda): Cross-Platform RaaS Operation Targets Windows, Linux and VMware ESXi

![Qilin Ransomware ex-Agenda: Cross-Platform RaaS Operation Targets Windows, Linux and VMware ESXi](qilin-ransomware-ex-agenda-cross-platform-raas-operation-targets-467079.png)

## Background and Naming History

As reported by ThreatCluster on 2026-12-14, citing CYFIRMA, **Qilin** is a Ransomware-as-a-Service (RaaS) operation that was first publicly tracked in 2022 under the name **Agenda** before adopting its current brand. Rebranding is a common pattern among RaaS operators, who frequently recycle or repackage leaked and rented builders under new identities to complicate reputation tracking, disrupt detection engineering, and shed baggage associated with prior public leak-site activity.

## Operating Model

The operation follows a classic RaaS structure: a core development and maintenance team produces the encryptor and operates the leak-site infrastructure, while affiliates — typically recruited or brokered through underground forums — conduct intrusions independently and pay the operators a share of any ransom collected. According to the source, this affiliate-driven distribution model is central to how Qilin reaches victims.

The practical consequence of the affiliate model is that individual incidents attributed to Qilin can vary significantly in tooling, initial-access tradecraft and victimology, even when the encryptor delivered to the endpoint is the same. Defenders should therefore treat any single 'Qilin incident' as indicative of one affiliate's tradecraft rather than as a definitive picture of the core group's capabilities.

## Campaign Timeline

The only temporally specific claim in the source is that Qilin was first known under the Agenda name in 2022. No further dates — such as the rebranding itself, peak activity periods, or victim disclosures — are provided in the context. Any additional timeline detail would require sourcing beyond what is available here.

## Targeted Platforms and Sectors

The platforms explicitly named in the source as targets of Qilin encryption are:

- **Microsoft Windows** — version range not specified
- **Linux** — distribution or version not specified
- **VMware ESXi** — version range not specified

No industry verticals or geographic victimology are disclosed in the source summary. The ESXi focus is operationally significant: encrypting a hypervisor can simultaneously take down large numbers of virtualized workloads, expanding the blast radius per incident relative to single-host ransomware.

## Tactics, Techniques and Procedures

The behaviors explicitly attributed to Qilin affiliates in the source are limited to:

- **Data exfiltration prior to encryption** — consistent with a double-extortion posture
- **Encryption of Windows, Linux and VMware ESXi hosts**
- **Threatened publication of stolen data** to coerce payment

The source does not specify initial-access vectors, privilege escalation chains, lateral movement techniques, encryption algorithms, persistence mechanisms, or affiliate tooling. These common RaaS initial-access patterns — phishing, exposed RDP/VPN, exploitation of edge-device vulnerabilities, stolen credentials, and Initial Access Broker (IAB) buy/lease — cannot be attributed to Qilin specifically on the basis of this context.

## Infrastructure

The source describes the existence of a leak-site infrastructure used for the publication threat but does not enumerate any infrastructure indicators (onion/onion-Lite addresses, payment portals, C2 domains, or staging infrastructure). No defender-relevant infrastructure indicators can therefore be cited from this context.

## Attribution

All statements about Qilin's history, structure and behavior in this article are attributed to CYFIRMA via the ThreatCluster publication dated 2026-12-14. No independent attribution assessment is made here, and no link between Qilin and any named threat-actor cluster is asserted beyond what the source provides.

## Defender-Relevant Indicators

The source summary does not enumerate specific indicators of compromise — no file hashes, C2 addresses, YARA rules, or domain indicators are provided. The defender-relevant signal at the IOC level is therefore limited to:

- The platform targeting profile (Windows, Linux, VMware ESXi)
- The operational sequence (exfiltration followed by encryption, coupled with a leak-site threat)

Converting this profile-level intelligence into actionable detection content would require a follow-up source providing concrete IOCs, exploited CVE(s), or version-specific affected builds.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=qilin-ransomware-ex-agenda-cross-platform-raas-operation-targets-467079)

#ransomware #RaaS #Qilin #VMware_ESXi #double_extortion #threat_intelligence