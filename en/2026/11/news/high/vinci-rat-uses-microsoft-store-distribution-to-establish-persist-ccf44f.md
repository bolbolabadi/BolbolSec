# Vinci RAT Uses Microsoft Store Distribution to Establish Persistent Windows Access

![Vinci RAT Uses Microsoft Store Distribution to Establish Persistent Windows Access](https://gbhackers.com/wp-content/uploads/2026/11/85298df1-40ad-46a2-bf8c-b9a3709c0883.jpg)

## Executive summary

A newly reported malware campaign combines several familiar social-engineering techniques with a less conventional delivery path: a fraudulent Microsoft Store application displayed as “Setup Assistant.” According to the supplied eSentire investigation, a victim searching for a snipping tool was redirected to `snipp[.]codes-team[.]com`, downloaded a misleading file named `Snipping-Tool.exe`, and proceeded to install the Store application.

The application reportedly listed `ETPS Ltd` as its publisher and used an obfuscated Electron entry point named `main.js` to run Vinci RAT, a previously undocumented PowerShell backdoor. Once installed, the malware could retrieve instructions, maintain persistence, execute commands, open reverse shells, stage files, load DLLs, and run additional payloads from disk or memory.

The Microsoft signature is a significant feature of the distribution chain, but its meaning is narrow. It establishes that the Store installer was signed; it does not demonstrate that Microsoft reviewed or approved the application’s later behavior. The incident should therefore be treated as a malicious-application and social-engineering campaign, not as a vulnerability in Windows or Microsoft Store.

## How the infection chain worked

The reported intrusion began in early November 2026. A victim searching for a snipping tool encountered a fraudulent result that led to `snipp[.]codes-team[.]com`. The site downloaded `Snipping-Tool.exe`, which in turn directed the victim toward installation of “Setup Assistant” from the Microsoft Store.

Additional subdomains reportedly suggested software impersonation involving Microsoft Teams and Roblox, although the supplied source does not provide their exact names. The root domain was reported as registered on March 21, 2026, while package metadata indicated a June 1 release. Together with the November intrusion, those dates are consistent with a possible months-long distribution period. They do not, by themselves, prove uninterrupted malicious activity or establish how many people were affected.

The application’s `main.js` entry point was heavily obfuscated with Obfuscator.io. According to the report, researchers used ben-sb’s Obfuscator.io Deobfuscator to recover strings, simplify expressions, and reverse control-flow flattening without executing the untrusted code. This distinction matters: reverse engineering the obfuscation reveals how the malware operated, but it is not itself evidence of exploitation.

## How Vinci RAT operated

After initialization, the application generated a victim identifier from the computer name and username. It retrieved configuration from `setup-assistant[.]com/api/config`, reported the victim’s external IP address, and maintained command-and-control heartbeats.

The configuration monitored the Downloads directory for filenames including `MSTeamsSetup.exe` and `Reader_install.exe`. When a matching file appeared, the malware could send telemetry whose response supplied executable JavaScript or PowerShell. A separate update-status endpoint offered another route for attacker-directed execution. The available context does not show that the legitimate Teams or Reader files were compromised; rather, their presence appears to have served as a trigger for malicious activity.

The initial PowerShell stager communicated with `monkeysholder[.]info/api.php`. It reportedly hid its console window, generated a machine identifier from the `MachineGuid` registry value, and established persistence through a scheduled task configured to run every ten minutes. The stager also attempted to evade the Antimalware Scan Interface by replacing a runtime method-handle pointer associated with `ScanContent`.

That evasion technique targeted scanning inside the affected PowerShell process. The report does not demonstrate that all endpoint protection was disabled or that the method would bypass every security product. Recovery should not assume widespread antivirus failure; instead, it should draw on independent process, memory, scheduled-task, file, and network evidence.

Payload delivery used hexadecimal encoding and XOR-based encryption. Custom HTTP headers carried victim identifiers, request types, and values used to derive transport keys. For one command-and-control response, the reported XOR key was `a223605a`.

## Remote-control capabilities

The approximately 800-line Vinci RAT payload collected information about the host, operating system, domain, and installed security products. Its reported capabilities included:

- Remote command execution and hidden PowerShell execution.
- Reverse shells.
- File staging and DLL loading.
- Execution of payloads from disk or entirely in memory.
- Direct executable launches and process creation through WMI.
- Shellcode execution within the existing PowerShell process.

Command retrieval, registration, and result submission were handled through `monkeysholder[.]info/index.php`. These capabilities make a successful infection consequential even without evidence of a product vulnerability. Operators could inspect the system, manipulate files, execute additional malware, steal accessible data, or use the endpoint as a foothold for related intrusions.

Nevertheless, the supplied intelligence does not report confirmed data exfiltration from a named organization, a confirmed victim total, or quantified financial losses. Those outcomes should not be presented as established facts.

## Why the Microsoft Store link matters—and what it does not

The Store distribution path can create a misleading impression of legitimacy because users may interpret a signed installer as evidence that the application has been thoroughly vetted. The available report supports only a narrower conclusion: the Store installer carried a Microsoft signature.

It does not show that Microsoft validated the malicious payload, endorsed `ETPS Ltd`, or failed to secure a Windows product. No vulnerable Microsoft product or version is identified, and no conventional patch level can be assigned to the campaign.

For defenders, publisher metadata, code-signing status, distribution provenance, and runtime behavior should be evaluated independently. A valid signature can establish provenance and integrity for a signed artifact while saying little about whether the application’s behavior is safe. The fact that the malware used an Electron application and obfuscated JavaScript likewise did not make its activity invisible to all security controls.

## Exposure and exploitation assessment

The reported infection path was user-assisted. The supplied source does not describe a zero-click exploit against Windows, specify the exact social-engineering language used, or establish whether every victim manually completed the installation. It also does not clarify whether `Snipping-Tool.exe` contained an additional exploit.

The practical risk after installation was high because Vinci RAT offered broad command execution and persistence. However, the absence of a software vulnerability, the demonstrated need for user interaction, and the lack of confirmed widespread deployment make this more accurately a multi-stage malware campaign than a critical Windows vulnerability event.

The campaign should still receive serious incident-response attention. A system that executed the reported application may contain an active or historically active backdoor even if the original installer has since been removed. Persistence through a scheduled task, concealed PowerShell, command-and-control traffic, and possible credential collection can all extend the impact well beyond the initial download.

## Key detection opportunities

The strongest investigation lead is the combination of a recently installed Electron-based “Setup Assistant,” suspicious PowerShell behavior, and infrastructure-specific indicators. Relevant signals include:

- Scheduled tasks that execute PowerShell every ten minutes or reference hidden windows.
- Scripts that read the `MachineGuid` registry value.
- Traffic involving `setup-assistant[.]com/api/config`, `setup-assistant[.]com/api`, `monkeysholder[.]info/api.php`, or `monkeysholder[.]info/index.php`.
- Files named `Snipping-Tool.exe`, `MSTeamsSetup.exe`, or `Reader_install.exe` where their presence is unexpected.
- Electron application data containing obfuscated `main.js` code or references to the reported endpoints.
- Direct executable launches, WMI process creation, DLL loading, in-memory shellcode, reverse shells, and concealed PowerShell activity.

These behaviors are investigation leads rather than proof of compromise on their own. Infrastructure indicators can also change, and legitimate administrative activity may resemble some process patterns.

## Scope and limitations

The report identifies Windows as the targeted operating system but does not name specific releases, editions, or build numbers. It provides no CVE or vulnerability record, no defensible affected-version range, and no official vendor patch. The malicious artifacts described are the “Setup Assistant” Store application, the deceptive `Snipping-Tool.exe` download, the obfuscated Electron entry point, Vinci RAT, and its PowerShell stager.

The available reporting also does not provide the exact names of the additional Teams- and Roblox-themed subdomains. Those names should not be inferred or presented as confirmed indicators.


#VinciRAT #MicrosoftStore #PowerShell #MalwareCampaign #ThreatIntelligence #WindowsSecurity