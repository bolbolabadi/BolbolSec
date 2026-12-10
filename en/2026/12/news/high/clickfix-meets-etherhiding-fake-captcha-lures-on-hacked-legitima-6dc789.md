# ClickFix Meets EtherHiding: Fake CAPTCHA Lures on Hacked Legitimate Sites Deliver Cross-Platform Infostealers

![ClickFix Meets EtherHiding: Fake CAPTCHA Lures on Hacked Legitimate Sites Deliver Cross-Platform Infostealers](https://cybersecuritynews.com/wp-content/uploads/2026/12/Fake-CAPTCHA-Checks-on-Hacked-Websites-Trick-Windows-and-Mac-Users-Into-Installing-Malware.webp)

## Background

Researchers from Point Wild's Lat61 Threat Intelligence team published a December 2 report describing a cross-platform malware delivery campaign that abuses trusted, already-compromised websites. One identified victim property is **4cprocessing[.]com**, a Joomla-based small-business site for a livestock processing company in Newcastle, Texas. Visitors to that page see a blurred version of the legitimate site overlaid with a fake "I'm not a robot" widget, while the genuine domain remains in the address bar.

The campaign combines two well-documented techniques:

- **ClickFix** — a social engineering pattern that prompts the visitor to copy a command from the web page and run it locally as part of a fake verification step.
- **EtherHiding** — the use of public blockchain smart contracts to store the JavaScript payloads and delivery configuration so defenders cannot simply take down a hosted script.

## How the Lure Works

A single small `<script>` tag is injected into the `<head>` of the compromised site. The script is padded with junk code and contains roughly fifteen lines of real logic. It builds a per-victim URL using the host's hardware UUID, then queries smart contracts on the BNB Smart Chain testnet through `eth_call` requests, rotating across several public RPC nodes.

The first contract performs environment checks:

- Screens out headless browsers and sandboxed automation tools. When automation is detected, the script prints the string **"stop watching us :)"**.
- Real visitors are split between two follow-on contracts that serve Windows or macOS instructions.

Both Windows and macOS lure contracts share the same owner wallet, linking the two branches to a single operator. The contracts return GZIP-compressed payloads that are decompressed in the browser and run through `eval`, so no readable JavaScript ever appears in network traffic. The operator pushes new builds through frequent `Set` transactions, sometimes several in a single day.

## Windows Infection Chain

A Windows visitor is told to press Win+X, open PowerShell, and paste a command. Execution proceeds through multiple in-memory stages:

1. A hidden 32-bit PowerShell process is launched with wildcard-obfuscated arguments.
2. A roughly 6 MB second-stage script is fetched from a GitLab repository path the operator can rotate via smart contract.
3. The script uses the literal string **AMSI_RESULT_NOT_DETECTED** as a XOR key to defeat string-based AMSI sinks.
4. A third stage resolves Windows APIs by FNV-1a hash and uses APC injection to place shellcode into a suspended `MicrosoftEdgeUpdate.exe` process.
5. The shellcode unpacks a 731,648-byte PE file in memory using aPLib decompression with a second XOR key.

The final payload is **RtkAudioService**, an infostealer masquerading as a Realtek audio component. It uses no import table, performs indirect syscalls, and communicates through a custom TLS client built on Windows Schannel. C2 is resolved over DNS-over-HTTPS to **build.ultranetqwm[.]cc**, with a fallback IP retrieved by reading a public Telegraph article.

Data targeted by the stealer:

- Saved passwords, cookies, and browsing history across approximately **66 browser products**.
- Cryptocurrency wallet extension data.
- Steam sessions.
- Access and refresh tokens from the Cursor IDE.

A subsequent payload acts as a DLL sideloading kit built around `gvim.exe` paired with a malicious `vim64.dll`, drops IOMap kernel drivers, and injects into the genuine `smartscreen.exe` process. The presence of both a user-mode foothold and a kernel-mode component raises the cost of clean remediation.

Because session tokens are stolen alongside passwords, accounts can be hijacked even after the user rotates credentials.

## macOS Infection Chain

A macOS visitor is told to paste a `curl | bash` command into Terminal. The pipe returns a Base64-wrapped AppleScript that runs through `osascript` without touching disk.

Persistence is established through a LaunchAgent named **com.Apple.pmtclmnidslogzzw**, configured with `RunAtLoad` and `KeepAlive` so it survives reboots.

The persistence loader stores no hardcoded C2 address. Instead it reads the current endpoint from an operator-controlled contract on Polygon mainnet, which at the time of reporting resolved to **bigstake[.]club**. The operator can redirect every infected Mac with a single transaction.

The backdoor presents a fake System Settings dialog to phish the user's login password and resets privacy permissions (TCC). Additional modules are then fetched from the server using the campaign ID and the URL keyword **bmodule**.

## Why the Blockchain Hosting Matters

Storing payload URLs and delivery logic in public smart contracts changes the defender's calculus:

- Blocking a single download address stops that one version of the lure but does not remove the injected script from the compromised site.
- The operator can rotate Windows GitLab download paths and macOS delivery domains multiple times per day through on-chain `Set` transactions.
- The campaign rotates across several RPC nodes, so blocking one endpoint is ineffective.

The implication is that endpoint and user-awareness controls carry more weight than network takedowns for this style of attack.

## Affected Surface

No specific software versions are at risk. The attack relies on user execution rather than a vulnerable patch level, and impacts:

- Any browser running on Windows or macOS, including the ~66 products enumerated by the stealer.
- The Microsoft Edge Update process (`MicrosoftEdgeUpdate.exe`), abused as an injection target.
- PowerShell on Windows (32-bit hidden instance).
- macOS Terminal and `osascript`.
- CMS platforms where a single `<script>` injection into the head section is sufficient, observed here on Joomla.
- Cryptocurrency wallet browser extensions, Steam, and Cursor IDE for token and session theft.

## Indicators of Compromise

Verbatim from the source material:

- SHA-256: `216a6676473205986a9c57f943ea39ad8647fa80a0b2b86246448453f68fda73`
- SHA-256: `49567f01dc09c25992fe2475bb3428663fcb5c898c6f8d46b35ac1006ffc2114`
- SHA-256: `bd59d06e747789f766e8231f172813ee866a107cb3ec1b493239bf518aa3fb5b`
- SHA-256: `efcb64b8d09efaaecc58aed1359499ef15ad25e70b5abc83d60207ee56d7cfcb`
- Compromised site: `4cprocessing[.]com`
- Windows C2: `build.ultranetqwm[.]cc`
- macOS C2 (current Polygon contract value): `bigstake[.]club`
- macOS persistence LaunchAgent: `com.Apple.pmtclmnidslogzzw`
- Literal XOR key / AMSI lure: `AMSI_RESULT_NOT_DETECTED`

## Closing Observations

The campaign's technical design is more sophisticated than a typical phishing operation: blockchain-stored instructions, environment-aware delivery, deliberate AMSI evasion, and clearly differentiated Windows and macOS toolchains linked through a shared operator wallet. The single point of failure for defenders is the wrong assumption that the user will notice the red flag of being asked to leave a browser and paste a command into PowerShell or Terminal. Treating that single behavior as the boundary condition — for both defensive training and incident response — is what makes this campaign tractable to defend.


#ClickFix #EtherHiding #Infostealer #SocialEngineering #Blockchain #Cybersecurity