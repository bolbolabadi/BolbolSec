# Volant Manticore Targets Airlines and Hospitals with KuboShell Backdoor

![Volant Manticore Targets Airlines and Hospitals with KuboShell Backdoor](https://cybersecuritynews.com/wp-content/uploads/2026/11/Iran-Linked-Volant-Manticore-Hackers-Target-Airlines-and-Hospitals-With-New-KuboShell-Backdoor.webp)

## Executive Summary

Volant Manticore, a cyberespionage group assessed by Check Point Research as having strong Iranian ties, is targeting organizations in aviation, healthcare, telecommunications, and critical infrastructure with carefully tailored phishing campaigns. The group delivered KuboShell, a newly documented 64-bit Windows backdoor, through a fake résumé linked to an airline in Cyprus and later through healthcare-themed archives in Saudi Arabia.

The activity is not associated with a specific product vulnerability or CVE. Its entry point is social engineering: a recipient must download and execute a malicious archive. Once launched, KuboShell polls IPFS infrastructure through the Pinata service approximately every 60 seconds and executes instructions through PowerShell. Command history reviewed by researchers shows operators enumerating logged-in users and examining network settings before deploying Homa, a broader post-compromise toolkit.

The public findings do not establish that the airline was breached, that hospital systems were disrupted, or that passenger or patient records were stolen. The demonstrated risk is the capability of the malware and the intrusion technique, not confirmation of those downstream outcomes.

## From Aviation Lure to Healthcare Campaign

The first identified lure appeared in July 2026 and targeted a Cyprus-based airline. It introduced “Athena Marinou,” an AI-generated travel and tourism professional purportedly working in Cyprus. A link appeared to lead to a full CV hosted on a legitimate recruitment site, but the destination was an archive containing KuboShell.

Check Point believes the intended target was connected to an airline whose business centers on flights between Cyprus and Israel. Similar aviation-focused recruitment lures have appeared in earlier reporting, but those incidents were attributed to Nimbus Manticore, a separate group.

By late September, Volant Manticore had shifted to a healthcare theme in Saudi Arabia. One archive, `AI_Healthcare_Seminar.zip`, contained a KuboShell executable disguised as PDF-related software. A similarly named archive carried N-able remote monitoring and management software.

Researchers believe both lures targeted the same organization. Leaked credentials may have provided access to a private Saudi hospital mailbox, allowing the attackers to distribute the second lure from a trusted internal email account. The available reporting does not establish that this mailbox compromise occurred, only that it is the researchers' likely explanation.

## How KuboShell Operates

KuboShell is a 64-bit Windows backdoor designed for command execution after successful payload launch. It receives instructions through the InterPlanetary File System, or IPFS, a distributed network that locates files by their content rather than a conventional server location.

The malware relies on Pinata, a legitimate commercial service that keeps files available through IPFS. KuboShell checks for new instructions roughly every 60 seconds and passes them to PowerShell for execution.

The use of IPFS does not mean Pinata was compromised. The more relevant detection opportunity is the behavior surrounding legitimate infrastructure: an unexpected Windows binary contacts IPFS-related services, retrieves content, and launches a script interpreter. This command-and-control method is less conventional than direct contact with an attacker-operated web server, but its polling, retrieval, and PowerShell execution remain visible to endpoint and network telemetry.

## Discovery of Homa and Post-Compromise Activity

After launching KuboShell, Volant Manticore used its command access to identify logged-in users and inspect network configuration. The operators then deployed Homa, a more capable framework for post-compromise activity.

Homa includes a JavaScript backdoor whose client closely resembles the client from MuddyWater's older MuddyC2Go framework. This code similarity, combined with tactics such as abusing a compromised mailbox for phishing, led Check Point to assess with medium confidence that former MuddyWater operators formed Volant Manticore. The researchers did not find evidence of ongoing cooperation between the two groups.

The combination of KuboShell, Homa, compromised email infrastructure, and legitimate administration products suggests a targeted intrusion strategy rather than indiscriminate malware distribution. Depending on the privileges and network access available on an infected endpoint, the operators could inspect local and network data, manipulate files, collect credentials, maintain access, and extend their reach into other systems. The supplied reporting does not confirm that each of these actions occurred in the described campaigns.

## Attribution and Campaign Scope

Check Point traces Volant Manticore activity back to at least September 2025. Its targets also included telecommunications companies and critical infrastructure in Cyprus, the group's primary geographic focus before the Saudi healthcare campaign.

The company assesses the group's Iranian ties with high confidence. Its historical link to Iran's Ministry of Intelligence and Security is assessed with medium confidence, while the group's current reporting relationship remains unclear. The assessment that former MuddyWater operators formed Volant Manticore is also held with medium confidence.

## Defensive Detection Priorities

The most useful defensive signals come from the execution chain rather than a software vulnerability:

- Monitor for unexpected Windows processes contacting IPFS infrastructure, especially when the same process or a child process invokes PowerShell. The reported interval of approximately 60 seconds is a useful behavioral lead but not a fixed indicator.
- Alert on PowerShell launched by binaries extracted from email attachments or downloaded archives, particularly executables disguised as PDF-related software.
- Review the use of NetLock RMM and MeshCentral. Unauthorized installation, activation, or connection to these tools can indicate misuse of legitimate administration software.
- Hunt for sequences involving user-session enumeration, network-configuration inspection, and the deployment of additional JavaScript or PowerShell tooling.
- Inspect email accounts for unusual outbound messages, new forwarding rules, suspicious OAuth integrations, and archive or link distribution to external recipients.
- Investigate endpoints for Homa- or MuddyC2Go-like JavaScript behavior, persistence, credential access, and command-and-control activity. The supplied context does not include file hashes or complete indicators of compromise.
- Preserve endpoint telemetry, email records, and relevant memory before remediation where execution is suspected, allowing investigators to establish the extent of persistence, credential exposure, and lateral movement.

## Security Significance

Volant Manticore's campaigns show how targeted phishing can combine a believable professional pretext, malicious archives, compromised email accounts, and legitimate remote-management tools to create a difficult-to-detect intrusion chain. The absence of a CVE does not reduce the operational significance of a backdoor capable of command execution, but it shifts the defensive emphasis toward user interaction controls, endpoint behavior monitoring, email security, and governance of administrative software.


#KuboShell #VolantManticore #WindowsBackdoor #CyberEspionage #Phishing #ThreatIntelligence