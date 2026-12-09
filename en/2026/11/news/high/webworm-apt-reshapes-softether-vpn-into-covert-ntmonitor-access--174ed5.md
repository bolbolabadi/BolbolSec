# Webworm APT Reshapes SoftEther VPN into Covert NtMonitor Access Tool

![Webworm APT Reshapes SoftEther VPN into Covert NtMonitor Access Tool](webworm-apt-reshapes-softether-vpn-into-covert-ntmonitor-access--174ed5.png)

## Executive summary

The Webworm APT is using a custom build of SoftEther VPN Bridge version 4.44 to maintain covert access to compromised government networks. Rapid7, which analyzed the only public sample known to it, identifies the modified tool as **NtMonitor** and links it to Webworm with moderate confidence.

Unlike conventional malware that adds a new command-and-control implant, NtMonitor retains the core capabilities of a legitimate VPN bridge. Its operators use it to connect a remote network with a victim’s internal environment, creating a path for lateral movement and intelligence collection. Modifications to product strings, configuration handling, embedded resources, web endpoints, and protocol markers make the tool harder to recognize through conventional antivirus and network signatures.

The report does not identify an initial delivery mechanism or establish that a SoftEther vulnerability was exploited. Instead, the activity follows an earlier Webworm tactic involving stock SoftEther VPN installations in already compromised networks. NtMonitor appears to be an evolution of that tactic: rather than adding novel capabilities, it reduces the visibility of an otherwise effective access tool.

## A legitimate VPN rebuilt for stealth

NtMonitor is based on the open-source **SoftEther VPN Bridge (version 4.44)**. Rapid7 did not find evidence that the upstream code was trojanized with an added backdoor or separate command-and-control mechanism. The modifications instead rebuild and rebrand the software to weaken its familiar detection profile.

The binary presents itself as “Network Monitor Software” associated with a fictitious company, “Network Systems Solutions Inc.” References to “SoftEther VPN” are replaced with “NtMonitor VPN” in multiple locations, including service names, registry keys, error pages, and firewall rules.

The rebrand is not complete. Some service and registry artifacts still identify the **SoftEther Project**, creating a potentially useful investigative lead. Rapid7 also reports that version data matching SoftEther builds can remain visible in binaries described as network monitoring software.

This approach illustrates how an adversary can repurpose trusted dual-use software without introducing an obvious exploit. The malicious function resides in the unauthorized deployment and use of the tool, while technical changes concentrate on operational security.

## Resource embedding and configuration protection

A standard SoftEther deployment includes a resource archive near the executable. NtMonitor removes that companion-file clue by trimming the archive and embedding it within the binary as a Windows resource. Custom code loads the embedded resource at runtime.

The stock product also stores configuration data in plaintext. NtMonitor renames the configuration file and encrypts it with a custom RC4-like cipher. Rapid7 recovered and decrypted these files and released a script for defenders to do the same.

Recovered configuration data contributed to the attribution, including a remote endpoint hosted on infrastructure associated with **The Constant Company**, the parent company of **Vultr**. The source notes that previous Webworm activity frequently used the same provider.

The absence of the normal SoftEther resource archive therefore should not be interpreted as evidence that a server is clean. Instead, defenders may find an embedded archive and an encrypted configuration alongside a renamed “network monitor” binary.

## Covert bridging and disguised protocol traffic

NtMonitor operates as a bridge, allowing the operator’s remote network to cascade into the victim’s local network. This creates a direct path into internal systems without requiring a separate implant on every destination host.

That architecture is especially significant in segmented environments. A single compromised bridge can provide access across systems that may not be directly reachable from the internet. The bridge also carries encrypted VPN traffic, making routine content inspection more difficult.

The actor also modified recognizable SoftEther protocol details. Web endpoints were changed to resemble unremarkable update paths, while the standard SoftEther handshake watermark was replaced with a custom byte pattern based on a truncated Windows logo image.

As a result, known SoftEther fingerprints no longer match and stock SoftEther clients cannot connect. The report describes this as disguising traffic and defeating familiar detection methods rather than adding new backdoor functionality.

The practical lesson is that endpoint reputation alone is insufficient. A tunnel associated with a mainstream cloud hosting provider may represent an ordinary remote-access service or an adversary’s covert bridge. Defenders need an inventory of authorized VPN software and expected outbound destinations to distinguish the two.

## From stock SoftEther to NtMonitor

Earlier reporting from **ESET** described Webworm shifting away from custom malware and installing stock SoftEther VPN in compromised networks for long-term access. According to the source, defenders became more attentive to that technique after it became public.

Rapid7 believes NtMonitor represents the actor’s response: the same general access model, but with the recognizable traits reduced. The source characterizes the approach as using software that already provides the required capability instead of writing a new implant.

This is a defender-evasion cycle. Public disclosure of one operational technique prompted the actor to alter that technique while preserving its value. The result remains operationally consistent with Webworm’s established pattern of using legitimate administrative tools for persistent access.

## Detection challenges

The sample has reportedly been public since January, yet only one antivirus engine on VirusTotal flagged it. That low detection rate illustrates the limitations of signature-based scanning when a legitimate application is rebuilt from source and renamed.

NtMonitor also complicates software inventory. Product names, service paths, registry keys, and configuration filenames may no longer align with the software responsible. An endpoint can therefore appear to host an ordinary monitoring utility while quietly functioning as a VPN bridge.

The protocol changes further reduce the usefulness of network rules written around standard SoftEther behavior. Detection based solely on SoftEther traffic signatures can miss NtMonitor, while rules based on residual product naming may not generalize to future builds that correct those inconsistencies.

These limitations make behavioral and administrative controls especially important: inventory approved VPN infrastructure, identify unexplained binaries and services, examine outbound encrypted tunnels, and validate configuration artifacts against expected deployment patterns.

## Attribution and confidence

Rapid7 attributes NtMonitor to the **Webworm APT**, a China-aligned group, with moderate confidence. The assessment combines several indicators:

- Tactical overlap with ESET’s earlier reporting on Webworm.
- Decrypted configuration data recovered from the sample.
- Infrastructure associated with **The Constant Company**, a provider frequently used in prior Webworm activity.

The attribution is not based on a newly disclosed exploit, a uniquely malicious code payload, or a definitive public admission. It remains an intelligence assessment based on behavior, infrastructure, and historical reporting.

The target set is reported as government organizations, especially in Europe. The report does not identify the initial delivery vector, required privileges, or the number of deployed instances. Rapid7’s analysis is also limited to the single public sample known at the time of publication.

## Risk assessment

This is not a CVE-based vulnerability and does not call for a SoftEther version upgrade. The relevant security failure is the presence of unauthorized software that provides persistent network access within a compromised environment.

The operational risk is substantial because NtMonitor combines government targeting with encrypted bridging, altered protocol fingerprints, incomplete renaming artifacts, and low antivirus visibility. At the same time, the available evidence does not support claims of mass exploitation or a newly discovered software flaw.

The most credible interpretation is a **post-compromise access tool** used to strengthen stealth and maintain access after an attacker has already entered a victim network. Its significance lies in the successful transformation of a visible, well-understood administrative application into a much less recognizable persistence mechanism.


#SoftEther_VPN #NtMonitor #APT #ThreatDetection #NetworkSecurity #CyberEspionage