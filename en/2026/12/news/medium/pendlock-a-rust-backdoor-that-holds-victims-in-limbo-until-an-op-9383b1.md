# Pendlock: A Rust Backdoor That Holds Victims in Limbo Until an Operator Says Go

![Pendlock: A Rust Backdoor That Holds Victims in Limbo Until an Operator Says Go](pendlock-a-rust-backdoor-that-holds-victims-in-limbo-until-an-op-9383b1.png)

## Executive Summary

On December 15, 2026, Bitdefender published research on **Pendlock**, a Rust-based remote access trojan (RAT) deployed against at least two organizations, one in the United Kingdom and one in Italy. Pendlock is structured as a two-stage tool: a first-stage stager that profiles a victim host and submits its identity to a command-and-control (C2) server, and a second-stage payload that the server releases only after an operator approves the queued machine. This manual approval gate is the defining operational characteristic of the malware and the primary reason it resists sandbox-based analysis.

The UK victim was fully protected: endpoint security blocked every loader attempt across multiple rebuilds, including redeployments sent within 30 minutes and again nine days later. The Italian victim saw implants execute successfully on at least two machines; Bitdefender recovered memory dumps and supporting files from those hosts. Bitdefender treats the incident as profit-motivated rather than red-team, declined to attribute it to any country, and explicitly noted that Kaspersky's prior linkage of the related OpsAgent RAT to an extortion group called AuditTeam was not independently verified.

## Campaign Details

### Targets and Geography

- **United Kingdom:** At least one organization. Endpoint protection blocked all loader attempts, including rebuilds delivered within 30 minutes and again nine days later.
- **Italy:** At least one organization. Implants executed successfully on at least two machines; Bitdefender obtained memory dumps and files from those hosts.

### Timeline and Operator Workflow

The intrusion follows a deliberate, paced workflow:

1. The stager enumerates the host's **computer name**, **Active Directory (AD) domain**, and (in UK builds) the **MAC address** of a network interface.
2. That profile is encrypted and sent to the C2, which records the machine as **"pending."**
3. The stager polls the C2 every **15 to 25 seconds** while waiting for approval, and exits cleanly if its profile is refused.
4. When the operator approves the queued host, the C2 returns the second-stage payload, encrypted with a freshly generated key unique to that victim.

The per-victim re-encryption means no two implant copies share a hash, which systematically defeats hash-based and file-signature controls.

### Initial Access (UK)

The UK intrusion originated from an internal **AhsayCBS** backup server already inside the victim's network. Bitdefender stated it suspected the attackers exploited a flaw in that backup server to gain entry, but without the AhsayCBS server's logs it could not rule out that attackers entered elsewhere and moved laterally to the backup server. The article does not specify an AhsayCBS version, build number, or CVE identifier, so the precise exploited flaw remains an inferred vector rather than a confirmed one.

## Malware and Infrastructure

### Pendlock Design

Pendlock is a two-stage implant written in **Rust**. Bitdefender characterizes it as a **Rust rewrite of OpsAgent**, a C++ RAT. Both families drew C2 server addresses from the **same GitHub page**, providing a concrete technical link between the two tool sets.

Behavioral and design features:

- **Stage 1 (stager):** Collects identity data, transmits it encrypted, and idles while polling the C2.
- **Stage 2 (payload):** Delivered only after operator approval, providing interactive remote access.
- **Anti-analysis:** The pending-state model means sandboxes typically observe only polling traffic, not payload execution.
- **Per-victim encryption:** Every payload is re-encrypted with a fresh key, defeating hash-based detection.

### UK Variant Locking

The UK samples included two host-binding controls:

1. The loader decrypts its payload only when run inside the target's **AD domain**, blocking execution in unrelated environments.
2. The implant carries a fingerprint of one specific **computer name** and shuts down when executed on any other host.

### Italian Variant

Italian implants showed no host-binding controls. Bitdefender retrieved the implant by impersonating the stager protocol and waiting several minutes per copy, which it judged consistent with manual operator approval, while acknowledging that an automated delay could not be excluded.

### Attribution Claims

- **Bitdefender:** Identified Pendlock as a Rust rewrite of **OpsAgent**. Judged the activity profit-driven rather than a red-team exercise. Declined to attribute it to any country.
- **Kaspersky (cited, not independently verified by Bitdefender):** Has linked OpsAgent to **AuditTeam**, an extortion group that brands its ransom as an "Audit & Consulting fee."

No ransomware was observed at either victim in the Bitdefender report.

## Why This Matters

The Pendlock design intentionally separates exploitation from operator engagement. The stager can run for hours or days inside a network without producing enough telemetry to trigger alert thresholds, and only when a human decides the host is interesting does any payload execute. This compresses the window of detectable activity to whatever the operator chooses to do on an approved host.

The **AhsayCBS** angle is significant for a separate reason: backup infrastructure is often trusted, has broad data access, and is rarely monitored as closely as production systems. When an attacker can pivot from a backup server into AD, the blast radius of a single approved implant is much larger than the implant itself.

## Defender-Relevant Indicators

The source emphasizes behavior over files because file indicators are systematically defeated. Reported observations and behavior patterns include:

- **Process behavior:** System processes that connect outbound but are otherwise stalled or minimally active, matching the stager's idle-but-polling posture.
- **Outbound cadence:** Periodic outbound connections in the **15 to 25 second** range from recently installed or unusual processes.
- **Egress destinations:** Connections to addresses listed on the GitHub-hosted infrastructure page shared between Pendlock and OpsAgent.
- **Backup-server focus:** Activity originating from or pivoting through **AhsayCBS** backup servers.
- **AD-domain-aware payload behavior:** Loaders that decrypt a payload only inside the target AD domain; defanged or honeypot AD environments will see these fail in a recognizable way.

The article does not provide hash, IP, or domain indicators.

---

## Expert Insight

> "What the operator cannot vary from victim to victim is behavior."

That sentence, from Bitdefender's report, is the operational summary of this campaign. Pendlock is engineered to make every victim-specific artifact unique: payloads are re-encrypted per host, UK variants are locked to a single computer name and AD domain, and C2 endpoints are drawn from a shared but mutable GitHub page. The single thing the attacker cannot randomize is the pattern of activity — the stager polling every 15 to 25 seconds, sitting idle while waiting for approval, and only then producing payload traffic.

For defenders, this inverts the usual detection priority. File-based controls are structurally bypassed. The detection budget has to move from signatures to behavior: outbound cadence from unusual processes, paused system processes that suddenly connect out, and anomalous activity originating from backup infrastructure. Backup servers should be treated as Tier-0, not Tier-2: in this campaign, the backup server was the launchpad, not a peripheral casualty.

The attribution picture is also worth reading carefully. Bitdefender linked Pendlock to OpsAgent through shared infrastructure and to AuditTeam only through Kaspersky's prior reporting, which Bitdefender explicitly did not verify. Treating "Pendlock equals AuditTeam" as established fact would overstate what the source supports.

---

## Recommendations

- Prioritize behavior-based detection over hash- and signature-based controls; re-encrypted payloads make file indicators systematically unreliable.
- Monitor for outbound connections in the 15 to 25 second cadence from unusual or recently created processes, the stager's idle polling posture.
- Treat backup infrastructure, including AhsayCBS, as Tier-0 assets: instrument, segment, patch, and audit as rigorously as the production systems they protect.
- Apply egress filtering and destination allowlists where feasible, to limit the stager's ability to reach C2 and to constrain any approved implant.
- Review AhsayCBS deployments for the latest vendor patches, restrict administrative interfaces, and analyze historical logs for unexplained activity, given the suspected (but unconfirmed) AhsayCBS exploitation in the UK incident.
- Run decoy or honeypot AD domains outside production; UK-variant payloads will fail to decrypt in those environments, which is itself a useful signal.
- Watch for staged approval workflows in incident response: a queued, pending host on the C2 should be treated as an active intrusion even when no payload has executed yet.

---

## References

- Pendlock Backdoor Waits for Attacker Sign-Off Before Deploying — Infosecurity Magazine, 15 December 2026.
URL: https://www.infosecurity-magazine.com/news/pendlock-rust-backdoor-attacker/

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=pendlock-a-rust-backdoor-that-holds-victims-in-limbo-until-an-op-9383b1)

#Pendlock #RustBackdoor #ActiveDirectory #AhsayCBS #ThreatIntelligence #OpsAgent