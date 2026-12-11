# Volant Manticore Expands Espionage Operations Against Cyprus and Saudi Arabia

![Volant Manticore Expands Espionage Operations Against Cyprus and Saudi Arabia](volant-manticore-expands-espionage-operations-against-cyprus-and-56f1b4.png)

## Executive summary

Check Point Research has identified Volant Manticore as a suspected Iran-nexus espionage cluster operating against Cyprus and Saudi Arabia. The campaign began with activity associated with Cyprus in September 2025 and expanded into Saudi healthcare targets in September 2026.

Rather than exploiting a disclosed software flaw, the group relies on social engineering. Its toolkit includes a fake resume delivered through a Catbox link, credential-themed phishing pages, malicious Office macros, the IPFS-based KuboShell backdoor, the staged Homa Framework, and legitimate remote-management products such as NetLock RMM, N-able RMM, and MeshCentral.

The primary risk is intelligence collection and unauthorized remote access. The supplied intelligence does not confirm ransomware, destructive behavior, patient-safety disruption, the scale of data exfiltration, or the number of compromised systems. The attribution to Iran and any historical connection to Iran’s MOIS spy agency remain analytical assessments rather than publicly established facts.

## Who is Volant Manticore?

Volant Manticore is the name assigned by Check Point Research to a suspected Iran-nexus spy group. Researchers report several links to MuddyWater, including similarities between the Homa Framework’s third stage and MuddyWater’s earlier MuddyC2Go code. Check Point Research assesses with medium confidence that Volant Manticore may include former MuddyWater operators operating as a separate cluster.

Other clues cited in the reporting include task logs that follow Iran’s UTC+3:30 working day and Thursday-Friday weekend, as well as a KuboShell build containing the path `F:\homa\`. These indicators support the attribution but do not constitute proof of government direction. No public arrests or formal charges were reported in the supplied context.

## Targets and operational scope

### Cyprus

Reported targets in Cyprus include:

- Airlines
- Telecommunications organizations
- State bodies

One lure was associated with a Cyprus airline flying to Israel. The message used the fabricated AI persona “Athena Marinou” and directed the recipient to a Catbox link containing KuboShell.

In January 2026, the group reportedly sent `Military Heritage Proposal.doc` to a likely Cypriot state target. The document relied on macros and used a Word task to conceal its activity while closing other Word windows, creating the appearance that the application had stopped working.

### Saudi Arabia

The reported Saudi targets include:

- Clinics
- Hospitals
- Healthcare organizations

The September 2026 campaign used broad lures, including `WhatsApp Images` and `AI_Healthcare_Seminar.zip`, to distribute combinations of NetLock RMM, N-able RMM, and KuboShell.

Check Point Research interpreted debug artifacts and the reuse of a Cyprus domain on Saudi hosts as signs of a rushed operational pivot. Such mistakes can create additional detection opportunities, but they do not indicate that the campaign ended.

These categories do not constitute a complete victim list. The supplied source does not provide confirmed compromise totals, affected organization counts, data volumes, or evidence that a particular product vulnerability enabled the intrusions.

## How the intrusions begin

The primary entry technique is phishing rather than exploitation of a newly disclosed vulnerability. Volant Manticore sends resumes, documents, archives, or messaging-themed files and then relies on the recipient to run a payload, enable macros, or enter credentials into a fraudulent page.

For the KuboShell path, the described sequence is:

1. A fake resume directs the victim to a Catbox-hosted link.
2. The link delivers a 64-bit Windows tool.
3. KuboShell uses the Pinata API with an embedded key rather than contacting a conventional command-and-control server.
4. The malware retrieves the host MAC address and uploads a short check-in file.
5. It polls Pinata approximately every 60 seconds for concealed PowerShell tasks.
6. Task results are returned to the operators.

KuboShell appears to function as an initial access check. Once operators determine that the host is suitable, they can deploy the more capable Homa Framework.

## Inside the Homa Framework

Homa is described as a three-stage PowerShell chain:

- **Stage 1:** Retrieves a loader into memory from `185.205.187[.]109:8000`.
- **Stage 2:** Decodes the script using XOR.
- **Stage 3:** Runs a web-request loop approximately every 10 seconds.

The available reporting does not identify the complete payload, persistence mechanism, data-transfer format, or exact command set available to the operators. Consequently, detection based only on a single file name or path would be fragile.

## Abuse of legitimate administration tools

The campaign also combines its custom malware with commercial remote-management products, including NetLock RMM, N-able RMM, and MeshCentral. These tools allow hands-on-keyboard access and may resemble ordinary administrative activity, making unusual deployments and unmanaged installations especially important detection signals.

The group also tested scenarios involving VirtualBox, VMware, and Azure labs with Fortinet SSL VPN applications. The reporting interprets this as possible preparation for using stolen VPN credentials to access victim networks. A successful VPN compromise was not confirmed by the supplied context.

## Impact assessment

The strongly supported consequences are compromised endpoints and unauthorized interactive remote access. Plausible espionage outcomes include:

- Collection of credentials, email, documents, and operational information
- Persistence through legitimate RMM clients
- Reconnaissance of internal networks
- Movement into connected infrastructure using stolen accounts
- Targeting of aviation, telecommunications, government, and healthcare information
- Reputational harm or disruption if malicious activity is detected

No ransomware, destructive behavior, wiper functionality, confirmed patient-safety impact, or quantified exfiltration was reported. The principal concern is therefore intelligence collection and sustained unauthorized access rather than operational destruction.

## Defensive priorities

### Control remote-management software

NetLock RMM, N-able RMM, and MeshCentral should be treated as privileged software. Organizations can maintain a centralized inventory, require approval before installation, prohibit shared administrator credentials, and alert on first use or unexpected installation of remote-management clients.

### Strengthen identity and remote access

Phishing-resistant multifactor authentication is important for email, VPN, RMM, cloud administration, and sensitive internal systems. VPN logs should be reviewed for unusual geography, device changes, impossible travel, and access inconsistent with the account’s established pattern.

### Monitor delivery infrastructure

Security teams can inspect and block connections involving `185.205.187[.]109:8000`, subject to local network requirements. DNS, proxy, and netflow records can also reveal unusual Pinata API activity, IPFS gateways, periodic polling, Catbox-hosted payloads, and connections involving the Cyprus domain mentioned in the reporting.

The named lures provide search and blocking opportunities, but filenames can change:

- `Military Heritage Proposal.doc`
- `WhatsApp Images`
- `AI_Healthcare_Seminar.zip`

### Restrict macros and scripts

Organizational policy can disable or restrict Word macros, especially for externally sourced documents. Application control and script-control mechanisms can limit unauthorized PowerShell execution. Endpoint hunting should look for XOR decoding, in-memory loader retrieval, recurring web loops, and concealed tasks received through files or network responses.

### Hunt for KuboShell and Homa behavior

Potential behavioral indicators include:

- An external tool collecting and transmitting the host MAC address
- Pinata API polling at approximately 60-second intervals
- IPFS-related network activity
- PowerShell receiving embedded tasks
- Connections to `185.205.187[.]109:8000`
- XOR-decoded PowerShell content
- Recurring web requests at approximately 10-second intervals
- Artifacts associated with `F:\homa\`

These signals require environmental validation because IPFS, remote-management tools, and scripting can also have legitimate uses.

### Reduce phishing exposure

Email controls should identify newly created domains, disguised archives, links to file-sharing services, and credential pages impersonating trusted services. High-value personnel in aviation, government, telecommunications, and healthcare should receive focused training on fake-resume and messaging-lure techniques. Suspicious attachments can be routed through sandboxing or detonation before delivery, while out-of-band verification can help validate unusual requests to install remote tools.

### Scope possible exposure

Targeted organizations can review email gateways, endpoint telemetry, RMM inventories, installation timestamps, Windows service creation, administrator approvals, VPN authentication, connections to the listed infrastructure, persistence mechanisms, scheduled tasks, and newly created administrative accounts. The sequence of a successful sign-in followed by RMM deployment deserves particular attention when it is unusual.

## Overall assessment

Volant Manticore represents an active, regionally focused espionage operation built around human interaction rather than a product vulnerability. Its use of multiple delivery methods, staged custom malware, and legitimate administration tools indicates operational capability, although its level of automation, current access, and precise post-compromise objectives remain unknown.

The strategic significance of this campaign is that it extends Iranian-linked intelligence activity into Cyprus’s aviation, telecommunications, and government sectors while extending the same campaign model into Saudi healthcare. The absence of a CVE does not reduce the operational risk; it means the defensive emphasis belongs on identity controls, RMM governance, phishing resistance, script monitoring, and retrospective threat hunting.


#Volant_Manticore #KuboShell #Homa_Framework #CyberEspionage #RemoteMonitoringTools #Phishing