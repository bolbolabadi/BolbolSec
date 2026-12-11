# Trojanized 'Authenticator' Apps on the Microsoft Store: A Signed-Path MFA Trap

![Trojanized 'Authenticator' Apps on the Microsoft Store: A Signed-Path MFA Trap](https://gbhackers.com/wp-content/uploads/2026/12/2244345d-30ee-4a76-b78b-80cb26991894.jpg)

## Background

Between September and November 2026, four malicious applications reached the Microsoft Store under the cover of routine utility software. Two of them — **2FA Code Engine** (v93.11.1, Store ID `XP8C94NJ9JQ6B9`), **Velora Auth** and **Vespera Auth** — masqueraded as time-based one-time-password (TOTP) authenticators. A fourth, **Ascalora**, pretended to be a Real-ESRGAN image upscaler. The 2FA Code Engine listing stayed live from 22 September to 15 October 2026 before being delisted; the three Electron-based apps were subsequently removed as well.

What makes this case noteworthy is not a memory-corruption bug but the delivery channel: every package was signed by Microsoft, advertised through genuine `apps.microsoft[.]com` pages, and answered search queries on a Microsoft-controlled domain. The Microsoft-signed installer stub also evaded SmartScreen. The familiar heuristic of "if it is on the official store, it is safe" does not survive this attack.

## Anatomy of the kill chain

The first-wave installer, 2FA Code Engine, exposed a `WindowsPackageManagerServer.exe` binary that fetched an Advanced Installer package signed by **FILIP KOZJAK** and **Caphyon SRL** from `dir.sonikjp[.]org`. That package dropped a **Go/Wails** loader, which read a Telegram dead drop, contacted `load.kokas4d[.]org`, and launched `%TEMP%\vxhpejAggregate.ps1` to retrieve Stage-2 payloads from `lodercheck[.]xyz`.

After the original listing was removed, the operator migrated to **MSIX/Electron** packaging for Velora Auth, Vespera Auth and Ascalora. The Electron wrapper is approximately 182 MB, with the malicious logic embedded inside `resources\app.asar`. The bulk comes from the bundled Chromium/V8 runtime, which doubles as an anti-analysis advantage: automated sandbox detonations routinely time out before the code inside `app.asar` executes.

Three details make the second stage particularly unwelcome.

1. **Sandbox escape via `runFullTrust`.** All Electron packages request the `runFullTrust` capability, which lets them run as an unsandboxed desktop process with the user's full token. Velora Auth's own listing nominally justifies the request by saying it runs as an Electron desktop process — a technically correct but operationally devastating privilege grant.
2. **Endpoint-aware detonation.** The implant queries `root/SecurityCenter2` via WMI/CIM before it does anything else. If it finds third-party products such as CrowdStrike Falcon or SentinelOne, it aborts and sends the string `dont send payload`. If only Windows Defender is present, it issues an obfuscated `Add-MpPreference` call to **exclude `C:\`** from scanning and then requests UAC elevation.
3. **TOTP generation as a trigger.** Generating a code through the apps' decoy UI is what triggers the first C2 check-in. The moment a user believed they were protecting an account, the implant began operating.

## C2 infrastructure and dead drops

The operators did not hardcode live command-and-control (C2) into the binaries. Instead, the malware fetches Telegram preview pages at `149.154.167[.]99` and parses three invite channels — `t[.]me/+klbTf424YgcyYmJh`, `+1YlPQRrP18o2MWZh` and `+finyIS99lt80MGIx` — whose payloads are wrapped in the XOR marker `h4y5`. The malware extracts the live gateways from these dead drops: `yg2gh9erfyh5f4g[.]top`, `fruwertrwasq23[.]top` and `lodertech[.]xyz`. Rotating infrastructure therefore does not require republishing the apps.

Once active, the implant fingerprints the host through WMI/CIM (collecting `MachineGuid`, motherboard UUID, CPU model, hostname and username), hashes them with SHA-256 and Keccak-256 into an EIP-55 style `0x` identifier, and transmits it in an `X-Instance-Id` header. It beacons to `lodertech[.]xyz/ghx/` every 180 seconds with TLS validation disabled, exfiltrating device ID, computer name, username and a license key. Configuration arrives over `GET /config` as AES-256-GCM traffic, decrypted with a hardcoded master key — a weak design that protects against passive inspection but not against reverse engineering.

Persistence is achieved through Scheduled Tasks, Registry Run keys and Electron's `app.setLoginItemSettings`. Stage-2 stagers include `2fa2610GoGit.ps1` (SHA-256 `ab0bf52dd02d0264acd22f7ce916c1d90f7490f09a81bbe81684ca1fe4e40860`), which pulls `boost-2fa-Go.zip` from `hxxps://github[.]com/Mikepreston1/pssw13/releases/`, with `boost.zip` and `github_cliner.zip` available from `lodercheck[.]xyz` as fallbacks. The final payload is a trojanized Electron shell disguised as `Boost Note.exe` or `GitHubDesktop.exe` — additional brand impersonation. A Stage-3 implant, a tampered `Fileside.exe`, polls `lodereservehost[.]xyz/ghx/`, and the corresponding admin panel was reportedly left with default credentials.

## What users and administrators should do

Accounts enrolled in any of the four apps should be considered compromised. Re-bind multi-factor authentication to a trusted authenticator on a clean device, then rotate the underlying passwords. Hosts that installed these apps should be considered for full rebuild rather than cleanup: the implant runs with full user privileges, requests UAC elevation and has instruments for deliberately blinding Defender.

For enterprises, the CIS **"Disable all apps from Microsoft Store"** setting remains the cleanest lever to remove the store as an initial-access vector on managed endpoints. Where the store must stay enabled, restricting it through Store app ID allow-listing and flagging new `runFullTrust` approvals materially reduces the attack surface. Network defenders should block the domains and IPs listed above and alert on the `X-Instance-Id` header as well as on `GET /config` requests directed at the staging infrastructure.

## Open questions

The source does not specify how the Advanced Installer signing identity for "Caphyon SRL" was obtained — through certificate compromise, third-party signing-as-a-service abuse or a fraudulently issued certificate is not clarified. The Microsoft Store delisting dates for the three Electron apps are not given, nor is a victim count. These gaps do not change the immediate response, but they do shape how confidently one can describe this as an isolated campaign versus an ongoing operation.


#Microsoft_Store #MFA #Authenticator #Windows_Security #Supply_Chain_Threats #Malware