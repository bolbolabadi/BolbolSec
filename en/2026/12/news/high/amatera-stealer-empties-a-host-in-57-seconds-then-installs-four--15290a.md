# Amatera Stealer Empties a Host in 57 Seconds, Then Installs Four More Implants

![Amatera Stealer Empties a Host in 57 Seconds, Then Installs Four More Implants](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-8be903a0a0-Amatera-Malware-Attack.webp/Featuredimage)

## Executive summary

An intrusion chain built around **Amatera**, described in the source as a rebrand of **ACR Stealer**, was observed running end to end on a domain-joined **Windows 10** workstation inside a Deception pro environment. According to [gbhackers.com](https://gbhackers.com/amatera-malware-attack/), which attributes the research to **Deception** and to **Loader Insight Agency (LIA)**, the stealer pushed approximately **2.45 MB** of harvested material to its operator in **57 seconds** and then installed **four additional implants** within roughly three minutes.

The case matters less for the theft than for the sequencing. Amatera behaves here as a first-stage broker: credential and session theft is completed, and then persistence, browser-level session control and interactive remote access are layered on top — all inside the same short window. Every implant resolves its command-and-control address dynamically from a **BSC smart contract**, so seizing any single domain does not sever the chain.

No CVE identifier, vulnerable product version, or patch is associated with this reporting. The source's automated scoring returns a technical score of 0/100 and a severity of "informational" because no vulnerability record exists to score — a mechanical outcome, not a judgement that the activity is harmless.

## The sample and its delivery

| Attribute | Value as reported |
|---|---|
| Masqueraded filename | `RtkAudioService.exe` |
| File type | Unsigned 588,288-byte PE32 |
| Malware version string | Amatera 4.7.3-alpha1 |
| SHA-256 | `61a0cc354845e0a04e510df283df6f7e04b0d69fb7ef71a638f9f7145d74e092` |
| Delivery | ClearFake task captured by LIA, staged via a BSC smart contract |
| Task first observed | December 28 |
| Report date | December 31, 2026 |

Delivery came through a **ClearFake** task, a web-injection and social-engineering operation, with the payload staged through a blockchain smart contract. The provided material does not describe the specific user action that triggered execution, so the exact initial-access step remains unestablished.

## Execution timeline

- **10:28:12 UTC** — Execution begins. The sample resolves `ipv4.cgroupset[.]cfd` through DNS-over-HTTPS via `dns.google`, folding the lookup into ordinary encrypted resolver traffic.
- **Immediately after** — A **533,221-byte** collection configuration and associated modules are retrieved. Chrome and Edge are then launched against `accounts.google[.]com/CheckCookie`, the familiar pattern for validating live Google sessions rather than only stored credentials.
- **10:29:09 UTC** — The final POST of **fourteen** uploads lands, the largest at **2,221,671 bytes**. Total exfiltration is about 2.45 MB, elapsed time 57 seconds. A **Telegra.ph** article acts as a dead drop for C2 resolution.
- **During the uploads** — Obfuscated PowerShell loaders are fetched from `bbs.hostrack.in[.]net` and `johnb.semsdraw[.]lat`. They never touch disk: Base64 scripts are piped into `powershell.exe` through standard input and run as script blocks.
- **10:31:07 UTC** — The NetSupport RAT component registers with gateway `188.137.178[.]48:443`. By 10:31 the host carries five beaconing implants.
- **11:59:16 UTC** — After 136 empty handshakes, the server holds connection 137, sends 197 bytes of a custom binary protocol and pushes **165,813 bytes** in under two seconds.

## The four follow-on implants

**1. AutoIt chained to MSBuild.** Persistence is established through the `HKCU UserInitMprLogonScript` value, which causes `MSBuild.exe` to run against a rogue `.csproj` file that communicates with `5.35.33[.]103:443`. Abusing a signed, developer-expected build utility keeps activity inside binaries defenders rarely block.

**2. Signed binary with DLL sideload.** A **SignPath**-signed `gvim.exe` loads a malicious **5.3 MB** `vim64.dll` from alongside it. That DLL spawns `smartscreen.exe`, which beacons to `glowskinco[.]cc` every ten minutes. Using a security-branded system process as a beacon host is a deliberate trust abuse.

**3. Needle extension kit.** Shellcode is injected into `unregmp2.exe`, Chrome, Edge and WebView2 are terminated, the native messaging host `com.filelister` is registered, and a Manifest V3 extension named **"Google Docs Office"** is installed. It requests cookies, history, scripting and all-URL access, and strips `Content-Security-Policy` and `X-Frame-Options` headers. According to the researchers, its traits match Malwarebytes' April 2026 reporting on **Needle Stealer**. This converts the browser into a persistent attacker-controlled session layer that survives credential rotation far better than a one-time cookie dump.

**4. NetSupport RAT.** A renamed `client32.exe` — `iron.exe` — provides interactive remote control through the gateway noted above. Before retrieval, the loader generated decoy traffic to GitHub, npm, PyPI, NuGet, Docker Hub and PowerShell Gallery. The source notes that PowerShell contacting seven developer services inside a minute is itself a detection signal.

## Infrastructure tradecraft

No implant hardcodes its C2. ClearFake, `smartscreen.exe` and the MSBuild implant each resolve infrastructure from a separate BSC smart contract — **EtherHiding** — which places resolver data on a public blockchain so takedowns of individual domains do not break the chain. The researchers note the pattern matches a resolver approach **OPSWAT** described for a **RedLine**-lineage sample, but state that the published key did not decrypt this particular value. The blockchain-resolution layer is therefore only partially characterized here.

## The handshake that breaks pattern

After 10:31 the estate went quiet. NetSupport posted every 60 seconds with no operator ever connecting. `smartscreen.exe` received "ok" every ten minutes. The MSBuild implant connected to `5.35.33[.]103:443` **136 times over 90 minutes**, each time completing a handshake and closing with no data sent.

Attempt 137 differed. At 11:59:16 the server held the connection, delivered a 197-byte custom protocol message and pushed 165,813 bytes. MSBuild then launched Chrome with `--no-sandbox`, `--disable-gpu`, `--mute-audio` and a random user-data-dir. The source notes that this argument set has been used by hidden-desktop (hVNC) modules since **TinyNuke**. The implant returned 27,660 bytes. The provided text ends mid-sentence at this point, so the outcome of the session — including whether an operator actually took interactive control — is not established.

## Targeting

The only observed victim environment is a domain-joined Windows 10 workstation in a research setting, so the material does not support any statement about targeted sectors, industries or geographies. What can be said is directional: because the endpoint is domain-joined, the exposure an operator would gain in a real estate is domain identity material plus a remote-access implant sitting inside the perimeter. The source describes no lateral movement, so that risk is plausible but unconfirmed.

## Attribution and confidence

The reporting names no threat actor. Amatera's continuity with ACR Stealer is the source's assertion, as is the match to Malwarebytes' Needle Stealer findings; neither was independently verified in the provided material. ClearFake is named as the delivery operation and LIA as the party that captured the task. No BSC contract addresses, no complete IOC set and no victim counts are given. Analysis here rests on a single source and should be treated as provisional.

## Indicators as reported

**Network**

- `ipv4.cgroupset[.]cfd`
- `bbs.hostrack.in[.]net`
- `johnb.semsdraw[.]lat`
- `glowskinco[.]cc`
- `5.35.33[.]103:443`
- `188.137.178[.]48:443`
- `accounts.google[.]com/CheckCookie` (legitimate service, abused pattern)
- `dns.google` (legitimate resolver, abused for C2 lookup)
- Telegra.ph article used as C2 dead drop

**Host**

- SHA-256 `61a0cc354845e0a04e510df283df6f7e04b0d69fb7ef71a638f9f7145d74e092`
- `RtkAudioService.exe`, `gvim.exe` with adjacent `vim64.dll`, `iron.exe` (renamed `client32.exe`)
- `HKCU\...\UserInitMprLogonScript` persistence value
- Native messaging host `com.filelister`; MV3 extension "Google Docs Office"
- Chrome launched with `--no-sandbox` plus a random user-data-dir

## Open questions

The provided text is truncated mid-sentence, so the tail of the 11:59:16 session is unknown. The EtherHiding resolver for this specific sample was not decrypted by the researchers, the BSC contract addresses are not published, and the initial user action behind the ClearFake task is not described.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=amatera-stealer-empties-a-host-in-57-seconds-then-installs-four--15290a)

#Amatera #ACR_Stealer #ClearFake #infostealer #EtherHiding #session_hijacking