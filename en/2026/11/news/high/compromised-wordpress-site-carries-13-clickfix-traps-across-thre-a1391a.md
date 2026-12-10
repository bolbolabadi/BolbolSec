# Compromised WordPress Site Carries 13 ClickFix Traps Across Three Malware Kits

![Compromised WordPress Site Carries 13 ClickFix Traps Across Three Malware Kits](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Plant-13-ClickFix-Traps-on-Compromised-WordPress-Site-to-Trick-Visitors-Into-Running-Malware.webp)

## A Compromised Site Becomes a Malware Delivery Hub

A single compromised WordPress site was discovered hosting 13 distinct ClickFix traps associated with three different malware kits. The affected site, academicpipelinedatabase[.]net, appears to have been compromised on multiple occasions by separate actors. The result was not a coordinated attack built around one WordPress flaw, but a contested malicious site where competing loaders, pages, and scripts repeatedly reused the same compromised environment.

Researchers at URLScan identified the activity while testing a feature that captures clipboard content during live browsing. A scan of the site carried a ClickFix label even though the scan itself did not write anything to the clipboard. The page displayed a fake reCAPTCHA interface over a blurred Cloudflare screen and contained more than twenty hidden script blocks, many of them obfuscated to conceal their purpose.

The practical risk is high for visitors who interact with the lure, even though the incident is not a WordPress vulnerability.

## How ClickFix Turns Verification into Command Execution

ClickFix does not exploit a software vulnerability. It presents a fabricated human-verification interface, copies a malicious command to the clipboard when the visitor clicks the apparent check, and then instructs the visitor to paste and run it.

This approach changes the point of detection. The victim, rather than an attacker, executes the payload through a local command interpreter. Browser download controls, URL reputation, and network filters may never see a conventional malicious file being downloaded because the command retrieves and launches it from the operating system.

The described commands were tailored to the operating system. On Windows, a PowerShell command could download and run a script from an attacker-controlled server. One LOM variant also included a Mac command that piped a downloaded script into zsh. A separate working payload launched a hidden PowerShell window, downloaded a ZIP archive, extracted it into a hidden directory, and created a startup registry entry named `nurture_river_mountain`.

The fake “I am not a robot” message reinforced the impression that the verification had succeeded, making the subsequent execution request appear routine.

## LOM Dominates the Trap Inventory

Nine of the 13 traps were attributed to the kit that researchers named LOM, based on the `/lom` element found in its web addresses. Each trap included a distinct token and tracking link, while its copied command could vary by operating system.

One Windows command reportedly sent a special user-agent and header when retrieving its payload. The server was described as responding only when the request matched the real lure environment, helping the payload avoid generic crawlers and automated scanners. This behavior may reduce visibility, but it does not make the traffic reliably benign.

The LOM code was distributed through five delivery methods. Some instances appeared directly in pages, others were encoded with base64, and others were concealed as plugin-style elements such as `wordpress-defender`. Additional variants used blob loaders.

Two LOM loaders also used EtherHiding. Under that technique, a Polygon blockchain contract stores the address of the next server. The operator can update the contract and redirect the loader without changing the code already implanted on the compromised site. Blocking only the currently observed domain therefore leaves a significant gap in containment.

Two LOM traps also attempted to remove code that resembled competing loaders. That behavior suggests an ecosystem in which criminals share access to already compromised sites and then compete for control of the injected content.

The researchers reported that LOM first appeared during the week of September 21, 2026 and added more than 700 new sites the following week. That figure indicates rapid campaign growth, although it does not establish that every added site remained compromised or served the same payload.

## Competing Kits Produce Conflicting Behavior

The second malware kit also displayed a fake Cloudflare CAPTCHA and used EtherHiding. Three of its loaders read hidden server names from Polygon contracts, decoded them, and loaded a script after detecting a Windows browser. The researchers noted that its indicators overlap with ErrTraffic, a threat actor tracked by Sekoia and Censys.

Only one of these three loaders served a working payload during analysis. In addition to the hidden PowerShell window and startup registry entry described above, another loader was inserted into eight theme and plugin files on disk. Database cleanup alone would therefore have left part of the infection in place.

The kits also disrupted one another. Two copies of the same loader defined a function named `decode()` with different keys, and the later definition replaced the earlier one. Such collisions illustrate why multiple actors can degrade the reliability of a compromised site without eliminating its value for malware distribution.

## Why the WordPress Installation Is Not the Root Vulnerability

The available report does not identify a vulnerable WordPress component, a CVE, or an affected WordPress, theme, plugin, or server-software version. Initial access required the site to have already been compromised. The reported abuse involved injected pages, scripts, and file-level modifications.

The affected surface is therefore broader than a single software update. Remediation must cover web-server content, WordPress database records, theme and plugin files, administrator accounts, credentials, sessions, and other mechanisms that could permit reinfection.

For visitors, the decisive trust boundary is the instruction to paste and execute a command copied from a website. A technically patched WordPress installation cannot protect a user who deliberately runs attacker-selected code in PowerShell, zsh, or another command interpreter.

## Resilience Comes from Layered Infrastructure and Local Persistence

The campaign combines several techniques that can reduce visibility and complicate cleanup:

- Fake CAPTCHA and Cloudflare verification interfaces make the lure appear legitimate.
- Clipboard instructions shift execution to the visitor's device.
- OS-specific commands target the visitor's platform.
- Obfuscated, base64-encoded, and blob-based loaders complicate static inspection.
- EtherHiding allows infrastructure addresses to change without updating implanted pages.
- Theme and plugin modifications persist outside the WordPress database.
- The `nurture_river_mountain` startup registry entry allows one payload to survive a reboot.
- Rival loaders remove or overwrite one another as different actors reuse the compromised site.

This combination creates meaningful operational risk even though the supplied technical risk assessment contains no linked vulnerability records.


#ClickFix #WordPress #Malware #EtherHiding #SocialEngineering #Cybersecurity