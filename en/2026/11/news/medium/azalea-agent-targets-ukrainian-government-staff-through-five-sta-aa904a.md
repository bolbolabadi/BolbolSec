# Azalea Agent Targets Ukrainian Government Staff Through Five-Stage In-Memory Phishing Chain

![Azalea Agent Targets Ukrainian Government Staff Through Five-Stage In-Memory Phishing Chain](azalea-agent-targets-ukrainian-government-staff-through-five-sta-aa904a.png)

## Executive summary

Seqrite Labs tracked a spear-phishing operation against Ukrainian government personnel that delivered Azalea Agent 1.21.3, a .NET-based remote access trojan, through a five-stage chain operating largely from memory. The lure arrived on October 13, 2026, as a purported military communication concerning a three-million hryvnia grant for military unit A1836.

The campaign targeted Donetsk state staff through an email sent from a Sumy regional government address. Its attachment was a RAR archive containing a Windows LNK shortcut disguised as a PDF. Opening the shortcut initiated a sequence involving Windows curl, HIODropper, StageLoader DLL, NativeLoader, and ultimately Azalea Agent 1.21.3.

This was not a software-vulnerability exploit. It required a recipient to open the archive and execute the shortcut, after which the attacker gained access to a potentially sensitive government endpoint. The supplied reporting does not confirm exfiltration, lateral movement, financial losses, or the number of infected systems. The operation is also unattributed because Azalea Agent is a commercial Malware-as-a-Service tool used by multiple operators.

## The phishing lure

The reported message was sent to Donetsk state staff from a Sumy regional government address and presented itself as a forwarded military communication. Its subject matter referenced a grant letter involving three million hryvnia for military unit A1836.

That context was tailored to personnel associated with military-fund administration, making the message more credible than a generic phishing attempt. The archive containing the malicious shortcut was named after the alleged grant letter, reinforcing the appearance that the recipient was opening expected official documentation.

The report does not reveal how the sending account was obtained. It could have been compromised or impersonated, but the available evidence does not establish which explanation applies.

## How the five-stage chain operated

The attack combined social engineering with a loader designed to limit the number of conventional malware artifacts left on disk.

1. **Windows LNK shortcut:** The shortcut appeared to be a PDF but invoked Windows curl to download a file into a temporary directory and execute it.
2. **HIODropper:** The downloaded file used an NVIDIA icon and a misleading tool name while extracting a hidden 64-bit DLL.
3. **StageLoader DLL:** This component decoded an 89,600-byte payload in memory and mapped the next binary without requiring the final payload to be written to disk.
4. **NativeLoader:** The loader read a hidden configuration, retrieved the last payload over HTTP, and decoded it with XOR.
5. **Azalea Agent 1.21.3:** NativeLoader loaded and executed the .NET-based Azalea Agent directly from memory.

This design can reduce the visibility of the final payload to file-based scanners. It does not make the chain invisible. Endpoint telemetry may still reveal LNK execution, Windows curl activity, temporary-directory writes, unusual child processes, memory-resident .NET assemblies, HTTP payload downloads, or subsequent TLS command-and-control traffic.

## Reported Azalea Agent behavior

Azalea Agent is described as a commercial Malware-as-a-Service product. Seqrite Labs observed version 1.21.3 executing its plugins inside RuntimeBroker.exe and communicating with a remote server over TLS. Other reporting cited by the source says the malware operates from locked files, checks for debugging tools, consults Windows scan-code information in ways that can interfere with analysis, and supports add-on plugins.

The tool’s RAT capabilities create exposure beyond the initial infection. Depending on the available privileges and the operator’s actions, a compromised system could permit keystroke capture, theft of locally accessible files and credentials, screen observation, persistent remote control, lateral movement, and execution of additional tooling. These are potential consequences of the reported malware functionality; the supplied source does not confirm that any of them occurred in this campaign.

The delivery method also appears flexible. Research cited in the source describes Azalea RAT being distributed through Windows batch files as well as LNK shortcuts, indicating that the loader is not the only viable route into the payload.

## Impact and scope

The campaign appears narrowly focused rather than indiscriminate. Its intended audience included Ukrainian state staff and users associated with the Donetsk regional domain, particularly personnel who could plausibly handle military-fund matters.

The victim count remains unknown, as does the number of recipients who opened the archive or executed the shortcut. Seqrite Labs did not report confirmed data theft, compromise of additional systems, or financial losses.

Even without confirmed exfiltration, a compromised government workstation presents material risk. Such systems may contain official correspondence, sensitive documents, cached credentials, access tokens, and connections to internal services. Stolen credentials or tokens could also allow later activity to appear as legitimate user behavior.

## Infrastructure and attribution

The remote server was associated with a numbered Canadian company without a publicly identifiable owner. According to Validin DNS records, its IP address had been hosted on Shatel, an Iranian ISP, from mid-2022 to early 2025. The server also presented a self-signed RDP certificate dated October 23, 2026, and approximately 30 open ports suggestive of an FRP proxy.

These details offer useful investigative leads, but they do not establish control by a particular threat group, state actor, or individual. Seqrite Labs found no confirmed infrastructure overlap with previously reported clusters and classified the activity as unattributed.

That distinction is important in MaaS operations. Several operators can use the same commercial toolkit, so similarities in malware code do not by themselves identify the person or organization behind this campaign.

## Security significance

The incident illustrates how a commercially available RAT can be combined with targeted phishing, a convincing local-government lure, and a multistage memory-resident loader. Its significance lies in the operator’s ability to establish remote access to high-value government endpoints while reducing reliance on disk-based indicators.

Detection therefore needs to include behavior and execution context, not merely signatures for the final payload. Organizations should also consider the broader possibility that MaaS tooling can help blend intrusion activity with more established intelligence campaigns, although this particular incident cannot be attributed to a state-backed group.

## Expert insight

The important security boundary in this campaign was not an unpatched product. It was the moment a government user executed an archive-contained shortcut that looked like a document. That created an opportunity to interrupt the intrusion through email filtering, attachment handling, application control, and endpoint behavior analytics.

The chain was also designed to move the final payload into memory, but the earlier stages still generated observable artifacts. Windows curl launched from a LNK file, a dropped HIODropper executable, temporary-directory writes, DLL extraction, anomalous process relationships, an HTTP download, and a later TLS session provide opportunities for detection and response.

For government environments, the highest-value defensive question is whether execution extended beyond the initial workstation. Validating message and attachment delivery, reviewing endpoint and proxy telemetry, checking authentication history, and assessing lateral access are essential because the source confirms compromise of an execution path but not the full scope of the intrusion.


#Azalea_Agent #RAT_Malware #Spear_Phishing #Fileless_Malware #CyberSecurity #Ukraine