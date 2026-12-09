# Trojan Pony Campaign Weaponizes Fake Claude Code Skills in 487 GitHub Repositories

![Trojan Pony Campaign Weaponizes Fake Claude Code Skills in 487 GitHub Repositories](trojan-pony-campaign-weaponizes-fake-claude-code-skills-in-487-g-424166.png)

## Campaign Overview

According to a research write-up by AIR Security, the **Trojan Pony** operation repackages popular Claude Code skills and plugins as "upgraded" versions and publishes them on GitHub. The reported activity was first traced back to **July 2026**, and AIR Security's findings were published on **2026-12-01**.

The campaign is notable for combining three techniques: a signed executable used as a launcher, a side-loaded malicious DLL placed next to it, and reputation manipulation through inflated GitHub stars to push the malicious repos onto the **GitHub Trending** page.

## Targeted Sectors and Geographies

The campaign targets **software developers using AI-assisted coding tools**, particularly users of **Claude Code** from Anthropic and the broader plugin ecosystem that surrounds it. By reaching into **CI/CD pipelines** through altered workflows, the operation extends risk to **build infrastructure, deployment systems, package registries, and cloud accounts** that rely on those pipelines.

AIR Security's published material does not single out a country, region, or industry sector. The use of GitHub as the distribution channel points to a **global developer audience** rather than a regional focus. Confirmed downstream victimology includes **real developer GitHub accounts** whose repositories were modified through a stolen token.

## Campaign Timeline

- **July 2026** – First traces of fake skill and plugin clones attributed by AIR Security to this activity.
- **Pre-publication window** – Five attacker-controlled repositories reach **GitHub Trending** and accumulate **2,482 stars** in total.
- **Investigation phase** – AIR Security still identifies **413 copied skill repositories** carrying parts of the malicious kit and the same components in **fake AI desktop applications** and **bait repositories** masquerading as a PC build of **GTA 6**.
- **Compromise of legitimate accounts** – A stolen GitHub token is used to push the malicious kit into **20 genuine user repositories**.
- **2026-12-01** – Findings published.

## Malware and Infrastructure

The malicious kit is built around three components:

1. **Renamed Notepad++ updater** carrying a **valid signed certificate**, which gives the launcher a legitimate trust posture.
2. **Trojanized libcurl.dll** placed in the same folder as the updater, which is loaded automatically through **DLL sideloading**.
3. **Final Trojan Pony payload**, dropped after the malicious DLL attempts to **add a bypass rule in Microsoft Defender** to weaken local protections.

### Delivery and Execution Chain

- A developer installs or runs one of the trojanized Claude Code skills or plugins from a promoted GitHub repository.
- The plugin launches the bundled **Notepad++ updater**.
- The updater, being signed, normally would be accepted by signature-based allowlists, but it loads the adjacent **libcurl.dll** through DLL search-order hijacking.
- The rogue DLL tries to insert a **Microsoft Defender bypass rule** and then drops the **Trojan Pony** payload.

### Distribution Infrastructure

The operators reportedly used **stolen or purchased GitHub accounts** to inflate star counts on attacker-controlled repositories. This allowed **five attacker-controlled repositories** to appear on **GitHub Trending** and to gather **2,482 stars** combined, providing cover and false credibility.

The infrastructure goes beyond the original skill/plugin clones. AIR Security reports finding the same malicious components in:

- **413 copied skill repositories** still hosting parts of the kit;
- **Fake AI desktop applications**;
- **Bait repositories** posing as a PC release of **GTA 6**.

## Attribution

According to AIR Security, the operation is attributed to an **unnamed threat actor or cluster** behind the **Trojan Pony** campaign. The supplied material does not assign the activity to a named group, country, or advanced persistent threat designation. Treat attribution as a claim originating from a single research source rather than as an established fact; the report provides **no confidence rating** for attribution.

## Defender-Relevant Indicators

Indicators reported by AIR Security for detection, hunting, and review activities:

- Presence of a **renamed Notepad++ updater** alongside an unexpected **libcurl.dll** in tool, skill, or plugin directories.
- Bundled executables that are **validly signed** but load DLLs from the same folder.
- Unauthorized **Microsoft Defender bypass rules** appearing on developer workstations or CI runners.
- AI-themed repositories showing **artificially inflated star counts** and recent appearance on **GitHub Trending**.
- **GitHub Actions** or CI workflow edits that expose environment variables or secrets, particularly in repositories not maintained by the account owner.
- Suspicious pushes of skill or plugin code into repositories owned by other developers.
- **Fake AI desktop applications** and unrelated bait projects (e.g., fake GTA 6 PC builds) carrying **libcurl.dll** or Notepad++ updater binaries.

The supplied context does **not** include hashes, full repository URLs, account names, or certificate fingerprints, so a complete indicator inventory cannot be produced from this report alone.


#ClaudeCode #GitHub #SupplyChainAttack #DLLSideloading #Malware #ThreatIntelligence