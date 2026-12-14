# Protopterus: Targeted Windows Spyware Adds Audio Capture to Civil-Society Surveillance Toolkit

![Protopterus: Targeted Windows Spyware Adds Audio Capture to Civil-Society Surveillance Toolkit](https://gbhackers.com/wp-content/uploads/2026/12/e37e6531-e4cc-4b61-aa47-0a5ad0e07955.jpg)

## Executive Summary

Citizen Lab has documented **Protopterus**, a previously undisclosed Windows remote-access tool designed for covert surveillance. The malware targets Azerbaijani civil society through tailored phishing messages distributed over email, Facebook Messenger, and WhatsApp. It can record application audio, capture screenshots, log keystrokes, collect clipboard data, steal files, and execute arbitrary commands.

The campaign relies on political and social-engineering lures, including purported appeals to the European Commission concerning political prisoners and a project proposal. A shortened link redirects through an open redirect to a password-protected archive hosted on a compromised website. Decoy documents and a malicious script are used to retrieve the Windows payload.

According to Citizen Lab, no specific operator was identified. Its Analysis of Competing Hypotheses assessed the campaign as most likely tied to an actor that is part of, or takes direction from, the Azerbaijani government. The assessment is based on the narrow targeting, small victim set, and absence of a financial motive; it remains an analytical attribution rather than a confirmed identification.

## Campaign Timeline

- **30 October 2023:** `pcstroretimmyfor4[.]com` was registered, according to Citizen Lab.
- **1 November 2024:** The first Protopterus sample appeared on VirusTotal.
- **2017 and January 2020:** Earlier human-rights phishing campaigns documented by Amnesty and Quurium used similar impersonation themes and delivery patterns. These historical campaigns were not identified as Protopterus operations.
- **Late 2025 to March 2026:** Lure messages targeting Azerbaijani civil society were sent.
- **19 March 2026:** The second known Protopterus sample was compiled.
- **May 2026:** Access Now supplied two samples to Citizen Lab.
- **2 December 2026:** The source article reported Citizen Lab's technical findings and attribution assessment.

## Targeting and Delivery

The identified victims were associated with Azerbaijani civil society. The context does not provide a complete victim count, list of organizations, or geographic breakdown beyond Azerbaijan.

Attackers sent lures through email, Facebook Messenger, and WhatsApp. Messages presented purported European Commission-related material, including appeals concerning political prisoners or a project proposal. The delivery chain used a shortened URL and an open redirect to reach a password-protected ZIP or RAR archive on a compromised website.

The archive contained decoy documents alongside a malicious script. That script fetched the Protopterus payload, adding a second stage after the user interacted with the initial lure. No exploit chain, zero-day vulnerability, drive-by download, or non-user-interaction route was identified.

## Malware Capabilities

Protopterus is a native C++ Windows implant using Windows APIs without process injection or packing. Its 2026 build introduced application-audio capture through Windows COM interfaces, including `MMDeviceEnumerator`, `IAudioSessionManager2`, and `IAudioSessionControl2`, and captured sound through `waveIn` functions.

Other documented capabilities include:

- Stealing files and supporting remote file search.
- Logging keystrokes through low-level keyboard hooks.
- Collecting clipboard data approximately once per second.
- Capturing screen contents.
- Profiling the host system.
- Executing arbitrary commands.
- Retrying privilege elevation through `runas`.
- Downloading files from a URL.
- Deleting staging directories.
- Maintaining persistence through a registry key.

The source states that the 2024 sample lacked the newly documented audio-capture capability, but it does not provide a complete function-by-function comparison of the two builds.

## Command and Control and Evasion

Both samples communicated over HTTPS POST requests using randomized User-Agent values. The malware accepted untrusted or expired certificates and allowed TLS 1.1 or TLS 1.2, weakening certificate validation and potentially making its traffic easier to inspect.

Known command-and-control infrastructure includes:

- `pcstroretimmyfor4[.]com`
- `needtowatchthelist[.]com`
- URI paths `/aboutcurrenttask` and `/mldkent`

Both domains were fronted by Cloudflare, limiting direct host fingerprinting. Each sample reportedly contained one hardcoded domain and had no fallback, so domain blocking can address known access but cannot provide comprehensive coverage.

Protopterus also checks for debuggers such as `ida64` and `x64dbg`, sleeps for extended periods, creates junk files larger than 300 MB, performs CPU-intensive calculations, and tests internet connectivity. Strings are decoded at runtime through a rolling XOR using different static keys at nearly every call site.

## Staging and Forensics

Collected data is placed under `%TEMP%\edge_diagnostics`. A dedicated thread attempts to remove this staging area approximately every 2.5 hours using a ping-delayed `rmdir` command. Known mutexes are `derrorcount` for the 2024 sample and `edge_diagnostics` for the 2026 sample.

These artifacts can support endpoint hunting, but their removal and the malware's operational noise may limit their persistence on a live system. Investigators should preserve registry persistence data, process execution history, script and archive downloads, the `%TEMP%\edge_diagnostics` area, and command-and-control connections before remediation.

## Attribution Assessment

Citizen Lab did not identify a specific operator. A WHOIS pivot from `needtowatchthelist.com` led to `needtowatchthelist.online`, which exposed a Proton Mail address, but the investigation could not extend the trail further.

Citizen Lab's Analysis of Competing Hypotheses assessed the activity as **most likely** connected to an actor that is part of, or takes direction from, the Azerbaijani government. The cited reasoning was the small number of victims, consistent targeting of civil society, and lack of an evident financial motive. The report does not establish whether those criteria prove state involvement, and it does not name an individual operator or unit.

The transition from earlier AutoIt and Python tooling to C++ was interpreted as evidence of increased investment. That transition reflects capability development, but it does not independently identify the actor behind the operation.

## Detection Indicators

The following indicators were reported in the context and should be treated as hunting leads rather than a complete signature set:

- Mutexes: `derrorcount`, `edge_diagnostics`
- Staging path: `%TEMP%\edge_diagnostics`
- URI paths: `/aboutcurrenttask`, `/mldkent`
- Domains: `pcstroretimmyfor4[.]com`, `needtowatchthelist[.]com`
- HTTPS POST traffic with randomized User-Agent values
- Registry-based persistence
- Low-level keyboard hooks, screen capture, and high-frequency clipboard access
- Junk-file creation larger than 300 MB
- Delayed `rmdir` cleanup behavior
- Debugger checks involving `ida64` and `x64dbg`

## Expert Insight

Protopterus is not a vulnerability-based mass-exploitation campaign. Its impact comes from targeted social engineering and the implant's combination of passive collection and interactive control. The addition of audio capture in the 2026 build expands the risk from keystroke, clipboard, file, and screen collection to the interception of sensitive conversations or virtual meetings.

Its reliance on native APIs and the absence of packing or injection mean that memory-only scanning may miss meaningful context. More durable detection opportunities lie in script execution, registry persistence, unusual filesystem behavior, clipboard and keyboard APIs, staging artifacts, and HTTPS requests using the reported URI paths. Cloudflare fronting further means that proxy monitoring based solely on destination host reputation may not reveal the underlying infrastructure.

The severity is assessed as **high** because successful execution can enable broad surveillance, file theft, and arbitrary command execution against selected civil-society targets. It is not critical because the available evidence describes a narrowly targeted, user-interaction-dependent campaign rather than a broadly exploitable vulnerability affecting the Windows population.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=protopterus-targeted-windows-spyware-adds-audio-capture-to-civil-af1644)

#Microsoft_Windows #Spyware #Audio_Capture #Social_Engineering #Threat_Intelligence