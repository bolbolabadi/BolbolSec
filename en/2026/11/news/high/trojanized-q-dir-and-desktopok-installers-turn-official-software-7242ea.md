# Trojanized Q-Dir and DesktopOK Installers Turn Official SoftwareOK Downloads into a RAT Delivery Channel

![Trojanized Q-Dir and DesktopOK Installers Turn Official SoftwareOK Downloads into a RAT Delivery Channel](https://gbhackers.com/wp-content/uploads/2026/11/a3d2c815-1e57-4061-9a26-a3bc7a1a9218.jpg)

## A trusted download path became the attack path

The compromise of Q-Dir and DesktopOK did not depend on a vulnerability in either utility. Instead, attackers tampered with installer wrappers distributed through SoftwareOK's official channel. The wrappers retained the genuine, validly signed application, allowing the expected program to launch normally while a remote access trojan was installed in the background.

AhnLab Security Intelligence Center (ASEC) reported the affected versions on November 26, 2026:

- Q-Dir 12.83.0.0
- Q-Dir 12.84.0.0
- Q-Dir 12.85.0.0
- DesktopOK 12.82.0.0
- DesktopOK 12.85.0.0

The supplied intelligence does not identify WinScan2PDF as affected. It should not be considered compromised based on the available evidence alone.

## The update channel widened the potential exposure

The malicious installers reportedly appeared through the official distribution path rather than through third-party mirrors or advertisements. More importantly, malicious files also appeared when already installed copies updated themselves. Users who never visited the SoftwareOK website could therefore have received the tampered package through an application update.

That distinction turns the incident into more than a drive-by download campaign. A trusted update mechanism delivered code to endpoints that may not have shown any obvious warning sign. The visible Q-Dir or DesktopOK window provided no indication that a separate implant had been installed.

ASEC has not determined how the legitimate installers were replaced, and the supplied source does not establish the beginning or end of the malicious distribution period. The exact population of exposed systems therefore remains uncertain.

## How the hidden RAT was installed

The tampered wrapper placed the legitimate application in `C:\Users\Public` and launched it. That created the expected user experience while the installer continued its malicious activity in the background.

The wrapper contacted `mail.c1a2[.]top` and retrieved two components:

- `7zr.exe`, described as a legitimate 7-Zip extractor
- `dsv2_py39_agent.7z`, a package containing a Python 3.9 runtime and the RAT

The archive was extracted to `C:\ProgramData\Microsoft\DeviceSync\b2`, with `C:\Users\Public` used as a fallback. Bundling its own interpreter allowed the malware to run on systems that did not have Python installed.

For persistence, the installer created a scheduled task named:

`\UPnp\MicrosoftEdge_dcntel`

The task launched `pythonw.exe` against `py_client_dsv2.py`. The implant then communicated with `8.210.69[.]51:9876` for command-and-control activity.

## Capabilities created a broad endpoint risk

Once installed, the RAT offered capabilities associated with interactive remote access:

- Shell command execution
- Arbitrary Python execution
- File upload and download
- Screenshot capture
- System profiling
- Running-process enumeration
- Staging or delivery of additional malware

This functionality creates risks to credentials, business documents, browser data, work files and other sensitive information. The ability to download and execute additional payloads also means the visible installer compromise may represent only the first stage of a wider intrusion.

The RAT reportedly enumerated running processes and compared them with 1,206 security-product process names. The list included AhnLab V3, ALYac, CrowdStrike Falcon, SentinelOne, Kaspersky, ESET and Microsoft-adjacent EDR stacks. Results were sent to the command-and-control server, allowing an operator to assess the host's defensive posture.

That behavior is consistent with an attempt to adapt or evade detection, but the supplied intelligence does not demonstrate that any named security product was successfully bypassed.

## Why ordinary signature checks were insufficient

The executable embedded inside the malicious installer was the genuine Q-Dir or DesktopOK program and carried a valid signature from developer Nenad Hrg. Examining only that inner executable could therefore produce a misleading result.

The observable tampering signal was at the wrapper level: its SHA-256 hash did not match the value published on the download page. This distinction demonstrates why validating the visible or embedded application is not a substitute for validating the complete installer package.

The source also notes Chinese-language comments in the malware and a product list. Those details may help investigators prioritize leads, but ASEC does not formally attribute the campaign. They are insufficient on their own to identify an operator or country.

## More than an application defect

This was a software supply-chain compromise involving trusted download and update channels. The impact was amplified by the normal behavior of the affected software: the legitimate utility still worked, while the malicious wrapper concealed a separate remote-control implant in the background.

The available reporting establishes a serious endpoint-compromise scenario and potential data-access or exfiltration risk. It does not establish how many systems were affected, whether data was actually exfiltrated, whether additional payloads ran, or whether the campaign successfully evaded particular security tools.

The incident also demonstrates the scale advantage of compromising trusted software distribution. When a malicious package arrives through an official channel and can be pushed through automatic updates, defenders may receive it on systems that never interacted with the relevant website.


#SoftwareSupplyChain #RemoteAccessTrojan #QDir #DesktopOK #WindowsSecurity #CWE506