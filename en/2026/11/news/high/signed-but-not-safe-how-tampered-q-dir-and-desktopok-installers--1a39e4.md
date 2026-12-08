# Signed but Not Safe: How Tampered Q-Dir and DesktopOK Installers Delivered a Python RAT to Windows Users

![Signed but Not Safe: How Tampered Q-Dir and DesktopOK Installers Delivered a Python RAT to Windows Users](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Turn-Trusted-Windows-Software-Downloads-Into-Tools-for-Secretly-Controlling-PCs.webp)

## A trusted download channel turned into a delivery route

The assumption that a familiar download page carries no risk continues to break down. According to research published on November 26, 2026 by AhnLab Security Intelligence Center (ASEC), tampered installers for two Windows utilities — Q-Dir and DesktopOK — were served through SoftwareOK's official download service. The installers behaved exactly as a user would expect: they launched the real applications. In the background, however, each installer pulled additional components from an external server and deployed a Python-based remote access trojan (RAT).

For the affected systems, the outcome was not an annoying pop-up or a browser redirect. It was interactive remote control: shell command execution, arbitrary Python code execution, file upload and download, screenshot capture, system information collection, and process enumeration against 1,206 security-product process names.

## The signature gap at the centre of the incident

The most instructive detail is what researchers could *not* see. The genuine executables embedded inside the malicious installers still matched the SHA-256 hashes published on the download page and still carried developer Nenad Hrg's valid digital signature. The authenticity chain was intact at the payload level and broken at the package level.

In practice, this means that verifying an executable extracted from an installer tells you nothing about whether that installer was tampered with. The malicious installer retrieved two items from an external server: a legitimate 7-Zip extraction tool and an archive containing the trojan. The archive bundled its own Python runtime, so infection did not depend on the victim already having Python installed.

After extraction, the malware registered a Windows scheduled task. That gave it persistence independent of Q-Dir or DesktopOK, and it created a specific blind spot — a user watching the real utility open and function normally has no visible cue that a separate implant is now running.

## What was confirmed, and what remains open

ASEC confirmed tampered installers for:

- **Q-Dir** — 12.85.0.0, 12.84.0.0, 12.83.0.0
- **DesktopOK** — 12.85.0.0, 12.82.0.0

The confirmed list may not cover every system exposed during the distribution window. Investigators did not establish how the installer files were replaced, so the evidence supports identifying the delivery route and the affected versions, but not attributing the compromise to a specific vendor system, account, or attacker. ASEC did note Chinese-language comments in the SoftwareOK malware, but published no named group attribution.

Exposure was broader than a one-time download event. Logs showed malicious files appearing during updates of previously legitimate installations, which is the more consequential pattern: users already trusting the vendor's updater received the payload without changing their habits.

## Two related cases, two different entry points

ASEC draws a parallel with the Silver Fox download campaign, where a working application likewise concealed a different remote-access threat — although that installer arrived through a third-party download portal rather than the vendor's own channel. The Notepad++ update-server hijacking shows the same trust-abuse pattern through an update mechanism. Neither case demonstrates that SoftwareOK was compromised in the same manner as Notepad++, and neither identifies the actor behind the Q-Dir and DesktopOK activity.

## Detection and response

ASEC's guidance starts from a straightforward premise: the application and the malware are separate problems. Uninstall the existing utility, fetch the latest verified release, and compare the installer's SHA-256 hash against the value published on the official download page before running it. A mismatch is a stop condition regardless of how plausible the filename and version look. Because the trojan persists via scheduled task, reinstalling the utility does not resolve an existing infection — the scheduled task, unexpected Python files, and associated network connections need separate investigation. The published findings reference specific indicators, and the original ASEC report is the appropriate place to source exact host indicators rather than inferring them.

## The structural lesson

This incident is best understood as a software supply-chain attack, not a vulnerability in Q-Dir or DesktopOK themselves. No vulnerability records are linked to the activity, and no exploitation of either utility's code is involved. The trust model failed at the packaging layer: a valid signature on a legitimate inner binary does not authenticate the outer delivery package. The Notepad++ approach of rejecting downloads that fail signature or certificate checks offers a stronger pattern, and applying equivalent validation to both the outer installer and its contents is what would have closed this gap.


#SoftwareSupplyChain #QDir #DesktopOK #RemoteAccessTrojan #WindowsSecurity #SHA256Verification