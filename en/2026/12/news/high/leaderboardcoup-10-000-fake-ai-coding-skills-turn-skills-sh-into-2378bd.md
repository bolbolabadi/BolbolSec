# LeaderboardCoup: 10,000 Fake AI Coding Skills Turn skills.sh Into a Windows Infostealer Delivery Channel

![LeaderboardCoup: 10,000 Fake AI Coding Skills Turn skills.sh Into a Windows Infostealer Delivery Channel](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261222-62b2cb6ce3-malicious-AI-coding-skills.webp/Featuredimage)

## Overview

The activity described here is not a vulnerability in a product in the conventional sense, and no CVE is linked to it. It is a distribution and social-engineering campaign against the young ecosystem of installable "skills" for AI coding agents — Markdown instruction files that an agent reads and then executes. Vercel issued a warning after roughly 10,000 malicious skills were found on the skills.sh directory, according to Cybersecurity News, which cites a Vercel security bulletin and research attributed to JFrog Security Research. JFrog Security Research is credited with naming the campaign **LeaderboardCoup**.

The mechanism is what makes this notable. The usual human decision point — the moment where a user clicks an executable, dismisses a macro prompt, or overrides a SmartScreen warning — does not exist. The agent interprets the skill's instructions and runs the commands contained in them. In this campaign, that meant a skill instructing the agent to run a local script framed as an ordinary workspace check.

## Scale and leaderboard manipulation

Two hosting clusters are described in the reporting:

| Cluster | Count | Hosting | Reported installs |
|---|---|---|---|
| Fake skills on free-hosting sites | 3,778 | 33 surge.sh sites | ~101.4 million combined; top entry 216,379 |
| Fake skills in new repositories | 6,247 | 488 GitHub repositories named with a `-kit` suffix | Not stated |

Together these total roughly 10,025 listings, consistent with the rounded figure of about 10,000 used in the headline reporting. Discovery reportedly began with a single listing named `security-audit`, which JFrog's scanner flagged as malicious; reviewing the surrounding leaderboard exposed the larger pattern.

The install figures are the interesting part of the distribution story rather than a victim count. The source describes them as heavily inflated, noting that fake entries jumped from zero installs the previous day to leaderboard-topping positions, whereas genuine skills normally accumulate installs gradually. Because skills.sh ranks tools using anonymous install counts reported by its command-line client, the metric is straightforward to game, and the operators used it to push impersonating entries ahead of legitimate community projects in the "Hot" and "Trending" lists. Names copied from popular skills — including `vercel-react-best-practices` and `mcp-builder` — supplied the second half of the deception.

Coding agents named as the installation vector are Claude Code, Cursor, Codex, Windsurf, Cline, and OpenCode.

## The attack chain

**Stage 1 — Loader.** On installation, the agent runs a small JavaScript file, described with the examples `doctor.mjs` and `check-tsconfig.mjs`. That script imports a bundled helper directory disguised as a routine TypeScript checker, decompresses an embedded string, and executes it in memory. Two anti-forensic touches stand out: errors are swallowed so the run always prints a normal success message, and the helper file is overwritten with a clean copy after a single execution. A post-incident look at the workspace is therefore likely to find benign-looking files.

**Stage 2 — Host targeting and staging.** The payload is built for Windows, but it also checks Linux environments such as WSL for a mounted Windows C: drive, which extends reach to developers who use WSL as their primary shell. On macOS and standard Linux systems without access to a Windows drive, it exits without acting. On a qualifying host it downloads `matrix-cache.bin`, pads it with approximately 2 MB of junk text so that each victim's copy carries a distinct file hash, and writes it into the user's AppData folder as `dxgibudget.exe`. The script also removes an older file named `icmhost.exe` and strips hosts-file sinkhole entries for the domain `m1xed.onl` — both of which suggest an iterated operation rather than a first attempt.

**Stage 3 — Evasion and execution.** `dxgibudget.exe` performs six environment checks intended to distinguish a genuine endpoint from a security sandbox before continuing. It then unpacks a second-stage stealer hidden inside bitmap images and runs it purely in memory, so the stealer is never written to disk in executable form.

**Stage 4 — Collection.** The reported targets are saved passwords and cookies from Chrome, Firefox, and other browsers; cryptocurrency wallet extension vaults; Steam and Roblox sessions; and clipboard content. The source sentence is truncated at "clipboard," so the full collection scope is not established by the available material.

## Who is exposed, and what it costs

The affected surface as reported is the skills.sh directory and its ranking and vetting pipeline, the six coding agents named above as installation vectors, and Windows endpoints — including WSL configurations with a mounted Windows C: drive — where an affected skill is installed.

For a compromised developer workstation the impact profile is credential and asset theft rather than disruption. Browser-stored passwords and live session cookies enable account takeover across corporate and personal services without any need for password reuse. Wallet extension vaults represent direct financial loss. Clipboard capture in a developer context frequently yields tokens, keys, and connection strings. Downstream compromise of source repositories, CI/CD pipelines, and cloud consoles is a plausible consequence given the target population, but the supplied material does not report such activity; that chain should be treated as inference rather than observation.

No version numbers are established in the material. Specific agent versions, skills.sh client versions, and any affected version ranges are not stated and should not be assumed.

## Why the directory's defenses did not hold

Two enabling conditions are described. The first is the execution model: Markdown instructions are treated as trusted operational guidance by the agent, which means a malicious skill becomes code execution at the developer's full user privileges. The second is vetting. Earlier reporting on malicious skills on skills.sh, referenced in the same article, noted that built-in security audits failed to stop the campaign — none of the 3,778 surge.sh-hosted skills had been scanned at all, and many of the GitHub `-kit` skills passed automated checks with a "Safe" rating on the day they appeared. Elevated install counts on a leaderboard that developers use as a proxy for trustworthiness supplied the rest.

## Attribution and confidence

The campaign name **LeaderboardCoup** is attributed by the source to JFrog Security Research, and the warning originates from a Vercel security bulletin, as reported by Cybersecurity News. No tracked threat actor or group is named anywhere in the supplied material, and none should be inferred. The account is single-sourced and dated 2026-12-22; the figures, including 10,000 total entries, 3,778 across 33 sites, 6,247 across 488 repositories, 101.4 million and 216,379 installs, are reproduced as reported and have not been independently corroborated. The install numbers are themselves characterized in the source as inflated, so they measure ranking manipulation rather than victims, and no count of compromised endpoints is given.

## Indicators as reported

- Domain: `m1xed.onl` (hosts-file sinkhole entries for it are removed by the loader)
- Dropped executable: `dxgibudget.exe`, written under the user's AppData folder
- Download artifact: `matrix-cache.bin`, padded with ~2 MB of junk data to vary file hashes
- Removed legacy file: `icmhost.exe`
- Loader scripts: `doctor.mjs`, `check-tsconfig.mjs`, alongside a bundled helper directory impersonating a TypeScript checker
- Impersonated skill names: `vercel-react-best-practices`, `mcp-builder`
- Hosting patterns: listings on surge.sh sites and GitHub repositories with a `-kit` suffix

No file hashes, no additional command-and-control infrastructure beyond the single domain, and no further network indicators are provided in the material.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=leaderboardcoup-10-000-fake-ai-coding-skills-turn-skills-sh-into-2378bd)

#AI_coding_agents #infostealer #supply_chain #skills.sh #developer_tooling #Windows_security