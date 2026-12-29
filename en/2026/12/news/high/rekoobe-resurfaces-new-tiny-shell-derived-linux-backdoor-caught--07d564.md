# Rekoobe Resurfaces: New Tiny SHell-Derived Linux Backdoor Caught During Incident Response

![Rekoobe Resurfaces: New Tiny SHell-Derived Linux Backdoor Caught During Incident Response](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261226-897f591824-New-Rekoobe-Backdoor-Targets-Linux-Systems-to-Execute-Remote-Commands-_1_.webp/Featuredimage)

## Overview

A variant of the Rekoobe Linux backdoor has been recovered and analyzed, according to a Kaspersky report dated December 18, 2026, as summarized by GBHackers on December 26, 2026. The finding came out of an incident response investigation rather than a vulnerability disclosure: there is no CVE associated with this activity, no exploited defect and no patchable component. What exists is a fully functional remote-access implant found on a compromised Linux host.

The analyzed sample is a 64-bit ELF (Executable and Linkable Format) binary whose code lineage traces back to the open-source Tiny SHell backdoor. In the recovered configuration it bound TCP port 35895 on all IPv4 interfaces and gave an authenticated operator three primary functions: an interactive shell, execution of individual commands, and file transfer in both directions. Other configurations referenced in the reporting used an outbound connect-back mode instead of a listener — a detail that widens the hunting problem considerably.

### At a glance

| Attribute | Detail |
|---|---|
| Malware family | Rekoobe (variant), derived from open-source Tiny SHell |
| Binary type | 64-bit ELF |
| Default listener (recovered sample) | TCP port 35895, all IPv4 interfaces |
| Alternate mode | Outbound connect-back (other recovered configurations) |
| Process aliases observed | `iscsistatd`, `rpcbind`, `nscd` |
| Built-in persistence | None identified in the analyzed implant |
| Reported attribution | Rekoobe associated with APT31 (per source) |
| Reported by | Kaspersky report dated December 18, 2026; GBHackers summary December 26, 2026 |
| CVE | None |

## Campaign timeline as reported

The available material describes an investigation rather than a campaign chronology. The two anchor dates are the Kaspersky report of December 18, 2026 and the GBHackers summary of December 26, 2026. The reporting does not disclose when the host was compromised, how long the implant was resident, whether other victims exist, or how many samples were recovered. Any reconstruction of a broader operational timeline would go beyond what the sources support.

What the reporting does place in historical context is lineage. Earlier Rekoobe deployments were linked to the Syslogk Linux kernel rootkit; Kaspersky did not report Syslogk in this incident. That absence should be read narrowly — it means the kernel rootkit was not reported here, not that the host kernel was verified clean.

## Target profile: sectors, geographies, victims

The sources name no victim sectors, no geographies and no victim counts. The only defensible statement about affected surface is platform-level: Linux systems capable of executing a 64-bit ELF binary. No distributions, kernel versions, or architecture variants beyond "64-bit" are specified. Claims of sectoral or regional targeting for this specific incident would be speculation.

Historically, Rekoobe activity has been reported against Linux server infrastructure, which is consistent with an implant designed for shell access, relay and traffic manipulation — but the material at hand does not quantify that.

## Malware capabilities

Beyond the interactive shell, the command handler described in the reporting can:

- enumerate network interfaces, routing entries and running processes;
- relay traffic onward to another host, providing a pivot path deeper into a network;
- open a raw packet socket to capture or inject network traffic.

Taken together this is a general-purpose foothold and lateral-movement enabler rather than a narrowly scoped utility. The relay and raw-socket functions are the most consequential from a scoping standpoint: a single confirmed host can imply additional compromised systems, and the implant itself can be used to obscure or manipulate traffic in transit.

The listener does not transmit a service banner. It waits for the connecting party to initiate an authenticated handshake before any encrypted traffic is exchanged. Operationally this means a silent port is not evidence that a port is unused — an external scan that receives no greeting cannot distinguish a closed port from an active implant. The reporting does not characterize the handshake mechanism or the encryption scheme.

## Evasion and anti-forensic behavior

The sample was built to be quiet on disk and in memory:

- **No section header table.** The ELF lacks the section header table that conventional static tooling relies on for metadata.
- **Moderate entropy.** This is consistent with a binary that was not packed in the usual way, which means packer signatures are unlikely to be the detection path.
- **XOR-encoded configuration.** Decoding the embedded configuration revealed the listening endpoint and the process alias `iscsistatd`.
- **Spoofed argument vector.** The implant re-executes itself with a fabricated argv, so the alias shows up in process listings while the real operational parameters stay concealed. Other samples used `rpcbind` and `nscd` — familiar-looking process names are explicitly not sufficient to clear a host.
- **Core dumps disabled.** Setting `RLIMIT_CORE` to zero reduces the forensic artifacts left behind after a crash.
- **SELinux domain transition attempt.** The implant tries to move into an unconfined SELinux domain; whether it succeeds depends entirely on the host's policy configuration.
- **Mount namespace abuse when root.** Running with root privileges, it can place a tmpfs mount inside a separate mount namespace.
- **Abstract Unix-domain socket.** Single-instance execution is enforced via an abstract Unix-domain socket, which avoids creating a lock file that could be spotted on disk.

## Initial access and persistence: the open questions

The reporting is explicit that the implant does not exploit the host. It is a post-compromise tool, and how the operator obtained initial access was not established. There is therefore no vulnerable product to match against a version inventory and no privilege-escalation chain identified here.

Equally important, Kaspersky found no built-in persistence in the analyzed implant. This does not mean the compromise is transient. It means persistence lives outside the binary — in a systemd unit, a cron entry, a startup script, or a separate launcher — and must be located independently. A host that is rebooted after the implant is killed, without the launcher being found, is likely to be re-infected. Determining which account started the process is part of that work.

## Attribution: a claim, not a conclusion

According to the reporting, Rekoobe has been associated with APT31. That association should be treated as a claim carrying the confidence of its source, and it is further complicated by the tool's ancestry: because Rekoobe descends from Tiny SHell, which is publicly available, identifying the malware family does not establish who deployed it. Shared code is not shared intent.

Separately, the absence of Syslogk in this incident is an absence of reporting, not a finding of cleanliness. Analysts should not upgrade an unobserved rootkit into a verified-clean kernel.

Confidence is high on the described capabilities, evasion techniques and detection approach, since those are stated directly in the source. Confidence is low on victimology, delivery vector, persistence mechanism, companion tooling, and the precise state of the kernel.

## Detection opportunities

Kaspersky published a YARA rule for scanning ELF files on disk and the memory of running processes, combining binary patterns with strings tied to argument parsing and runtime behavior. That combination is more durable than any single indicator, and it is the recommended anchor for hunting.

Hunting on TCP port 35895 alone is unreliable — listening endpoints and process aliases both vary across samples. So is hunting on process names alone. Redirecting the effort toward correlation is more productive: match YARA hits against socket ownership, then inspect the executable referenced by `/proc/<PID>/exe` and preserve a copy before terminating the process so the sample survives for analysis.

On the host side, the SELinux transition attempts and the mount namespace and tmpfs behavior under root are all visible in policy and audit telemetry on appropriately instrumented systems. Windows the implant creates to hide its own socket activity via raw-packet injection are harder to see from the network edge and favour host-level collection.

## Indicators of compromise

SHA-1 file hashes as listed in the source:

- `b1862e1f31e79fa2388da314f50146761e3a7b64`
- `95cac022787ff610c593d4cf5f903e49f3e4d1da`
- `284e8a0b6b8d5bd7fd657fbe011137914ec1fb61`
- `517a4f1c197b1c757df23a57b85562dd07e13d4e`
- `3f6f9c376c6049131374aaaf2518c91db28501a8`
- `a7a1b6191ca1c3` — appears truncated in the source material and should be treated as a partial value until verified against the original report.

Host and network indicators described in the text:

- TCP port 35895 as a listener (varies across samples; not reliable in isolation)
- Process aliases `iscsistatd`, `rpcbind`, `nscd`
- An abstract Unix-domain socket used for single-instance locking (name not specified in the source)
- Outbound connect-back sessions in configurations using the alternate mode

## What the reporting does not say

The handshake and encryption scheme are not characterized. The delivery vector, dwell time, victim count, sectoral and geographic targeting, and companion tooling are all unstated. Any operational decision should be validated against the original Kaspersky publication and the YARA rule itself before deployment.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=rekoobe-resurfaces-new-tiny-shell-derived-linux-backdoor-caught--07d564)

#Linux #Rekoobe #ELF_Malware #APT31 #Threat_Intelligence #Backdoor