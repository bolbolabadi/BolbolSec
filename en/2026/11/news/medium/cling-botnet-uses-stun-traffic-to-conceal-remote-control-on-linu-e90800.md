# Cling Botnet Uses STUN Traffic to Conceal Remote Control on Linux Servers and IoT Devices

![Cling Botnet Uses STUN Traffic to Conceal Remote Control on Linux Servers and IoT Devices](https://gbhackers.com/wp-content/uploads/2026/11/6844b56f-3a52-4973-a671-aa937e2eccb0.jpg)

## Executive Summary

The Cling botnet has returned with a leaner design centered on covert remote control rather than broad propagation, proxying, or distributed denial-of-service activity. According to CNCERT, the variant infected approximately 5,600 devices in mainland China between November 9 and November 20, 2026. Daily active infections peaked at 2,730.

The campaign's defining feature is its command-and-control mechanism. Cling disguises communications inside STUN traffic on UDP port 3478, a protocol commonly used by devices behind network address translation to discover their public address and mapped port. By combining legitimate-looking destinations with malformed messages and structured Transaction IDs, the malware can make malicious activity less conspicuous to defenses that rely on port numbers, domain reputation, or the apparent source of a packet.

Although earlier Cling versions included vulnerability-propagation, proxy, and DDoS modules, this variant reportedly retains command execution, program download-and-execute, task termination, and node-update capabilities. Its practical significance is unauthorized control of compromised Linux servers and IoT devices, with the possibility of retrieving additional malware or establishing persistent access.

## How the Hidden Control Channel Works

The malware stores 13 server addresses encrypted with ChaCha20. Twelve belong to public STUN servers, while one is controlled by the attacker. Cling sends standard Binding Requests to all 13 addresses to determine the NAT-mapped port available to the infected host.

It then sends custom registration messages containing that mapped port and an infection tag. Public STUN servers are expected to discard these malformed packets, whereas the rogue server records them as registration attempts.

The command-and-control server sends instructions to the discovered mapped port. In the reported format, the first two bytes of the STUN Transaction ID act as a command marker, and the remaining 10 bytes contain encrypted task parameters. The server can also spoof its source address as a Google STUN server, increasing the appearance that traffic originated from a well-known service.

This campaign reportedly fixes weaknesses found in earlier builds. The older command-and-control server reportedly returned Transaction IDs that differed from those produced by genuine STUN servers. The newer variant uses encrypted sample configurations and a new command-and-control IP address, making signature matching based only on infrastructure less reliable.

## What the Variant Retains

The latest Cling variant is narrower than earlier versions because the vulnerability-propagation, proxy, and DDoS modules were removed. The remaining functions can still support a loader role:

- Execute remote commands
- Download and execute additional programs
- Terminate active tasks
- Update bot nodes
- Maintain long-term access to the compromised device
- Potentially operate the device as a remotely controlled proxy node under Fortinet's ClingSTUN classification

The available reporting does not establish that data was stolen, that destructive actions occurred, or that a particular second-stage payload was deployed. The confirmed capability is control and delivery, including the ability to introduce additional malicious code.

## Persistence and Evasion on Linux Hosts

Cling replaces the `wget` utility and adds startup entries to `/etc/inittab`, `/etc/init.d/rcS` and `/etc/rc.d/rc.boot`. It listens on port `58346` to enforce single-instance execution, a technique associated with Mirai-style malware families.

The malware also writes `-1000` to `/proc/self/oom_score_adj`, reducing the likelihood that the Linux OOM killer will terminate it during memory pressure. This behavior can help preserve the process when an administrator would ordinarily expect resource-constrained systems to shed memory-consuming processes.

These artifacts mean that killing the visible process or performing a routine restart may not restore the host's integrity. Cleanup must account for modified utilities, persistence entries, the single-instance listener, and the altered OOM adjustment before the system is restarted.

## Exploitation and Affected Surface

The primary spreading mechanism reported in the CNCERT text is associated with an identifier presented as `CVE-2021-3539 4`. The supplied context identifies this as an apparent typographical error, so the identifier should not be treated as confirmed without corroboration.

Earlier Cling campaigns reportedly exploited the Realtek Jungle SDK flaw and vulnerabilities including `CVE-2016-10372` affecting Eir D1000, `CVE-2023-41011` affecting FiberHome, `CVE-2014-8361` affecting the Realtek SDK, `CVE-2023-26801` affecting LB-LINK, `CVE-2024-3721` affecting TBK DVR, `CVE-2025-34037` affecting Linksys, and `CVE-2016-20016` affecting MVPower DVR.

These identifiers describe exploitation paths associated with earlier versions or reporting. The available material does not prove that every listed vulnerability remains exploitable across current product versions, and it does not provide complete affected-version ranges. Remediation must therefore follow vendor advisories for the exact deployed models and firmware builds.

The reported target surface is primarily Linux servers and IoT devices. The supplied information does not establish the exact network placement, product mix, or firmware versions behind the observed infections.

## Detection Opportunities

CNCERT recommends examining periodic registration traffic sent to multiple STUN nodes over UDP port `3478`. More specific indicators include:

- STUN Binding Requests with all-zero Transaction IDs
- Transaction IDs that are non-random or follow a fixed internal structure
- Malformed or non-standard STUN messages
- Registration packets containing an infection tag
- Commands or responses from unexpected infrastructure disguised as a Google STUN server
- Recurring UDP `3478` traffic to a mixture of public STUN servers and one anomalous endpoint
- A process listening on port `58346`
- Unexpected changes to `wget`
- Unauthorized entries in `/etc/inittab`, `/etc/init.d/rcS` or `/etc/rc.d/rc.boot`
- A process writing `-1000` to `/proc/self/oom_score_adj`

The command IP `74.125.250[.]129` identified in earlier reporting resolves to `stun.l.google.com`. Because it represents a legitimate and potentially shared service, blocking it indiscriminately could cause collateral disruption. Detection should emphasize malformed protocol behavior, recurring destinations, Transaction ID anomalies, and host-level indicators.

## Scale and Interpretation

CNCERT observed the campaign in mainland China from November 9 to November 20, 2026. The cumulative count reached approximately 5,600 devices, while daily active bots peaked at 2,730. These figures describe observed infections within mainland China and should not be interpreted as a global total.

The campaign also demonstrates why port-based controls alone are insufficient. UDP `3478` traffic may be entirely legitimate in environments that use STUN for voice, video, messaging, or other applications. The relevant distinction lies in whether messages conform to expected STUN behavior, use randomized Transaction IDs, and correspond to known application flows.

## Expert Insight

The importance of ClingSTUN lies less in the scale of the reported infection—approximately 5,600 observed endpoints—than in its ability to blend post-compromise control into an otherwise legitimate protocol. The campaign shows how attackers can use public services as both cover and registration infrastructure: most destinations are genuine STUN servers, while a single rogue endpoint silently receives malformed messages.

This design shifts the detection problem from infrastructure reputation to behavioral analysis. Transaction IDs, message validity, destination consistency, timing, and host-side persistence provide stronger signals than source IP alone. The campaign also illustrates the operational risk of relying on process termination: because the malware replaces a common utility and embeds itself in several startup paths, remediation requires integrity restoration and persistence removal rather than isolation of one running process.

There is no newly disclosed vulnerability at the center of this incident. The core issue is the combination of exposed devices, previously known exploitation paths, and a covert control channel capable of supporting follow-on attacks. The supplied evidence supports concern about remote control and payload delivery, but it does not quantify the probability of compromise or establish a precise set of affected versions.


#ClingBotnet #ClingSTUN #STUN #IoTSecurity #LinuxSecurity #CyberThreatIntelligence