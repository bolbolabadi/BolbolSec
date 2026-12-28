# TrojanPony: Counterfeit "Improved" AI Coding Skills Abuse a Signed Notepad++ Updater to Harvest Developer Credentials

![TrojanPony: Counterfeit "Improved" AI Coding Skills Abuse a Signed Notepad++ Updater to Harvest Developer Credentials](https://gbhackers.com/wp-content/uploads/2026/12/9cecf24f-7ee1-408f-a978-6631d6d29965.jpg)

## Executive summary

A Windows malware and supply-chain campaign tracked as **TrojanPony** has been delivering password-stealing code inside counterfeit "improved" editions of popular AI coding agent skills and plugins. The lures were published as GitHub repositories that presented themselves as enhanced versions of legitimate developer tooling.

According to reporting from GBHackers, the activity has been running since at least **July 2026**. **AIR Security** disclosed the campaign on **November 26**, and a **StepSecurity** follow-up found the malicious code still widely available at the time of publication on **December 21, 2026**.

The core of the operation is not a software vulnerability but a trust exploit: a validly signed binary, a side-loaded DLL, and a fork network that outlived the takedown of the original account. The final payload is **MopsStealer**, and the stated objective across endpoint and CI/CD activity is credential theft.

## Campaign timeline

| Date (2026, as reported) | Event |
|---|---|
| At least July | Campaign activity observed |
| July 8 | 307 of 339 fork-linked accounts registered within a 100-minute window |
| July 20 – August 1 | 11 distinct loader builds across 14 uploads |
| November 12 | Six short-lived workflows attempt to print registry and Copilot secrets |
| November 17 | Kit and releases titled as critical updates appear; three build hooks broken |
| November 18 | Workflow aimed at exfiltrating runner data and a GitHub token to Telegram fails on a scripting error |
| November 26 | AIR Security discloses the campaign |
| December 2 | Independent census finds all 500 forks online, 499 still carrying the loader |
| December 21 | Publication of the StepSecurity-informed report |

The speed of iteration is notable in its own right: StepSecurity found that surviving forks preserve loader builds which had been replaced within **30 minutes** on the original repositories, effectively turning the fork network into an archive of malicious variants.

## Distribution model: forks, stale installs and an account pool

The original publishing account, **0xwilliamortiz**, has been deleted. Deletion did not remove the distribution channel.

- All **500 forks** in the December 2 census were still online; **499** still carried the malicious loader.
- The forks were spread across **eight lure repositories**. Named fork counts include **Ponytail-improved** (126), **ratchet** (85) and **openclaude-improved** (80).
- Researchers linked **339 accounts** to the forks. **307** of them were registered within **100 minutes on July 8**, roughly 12 days before the first malicious upload — a pattern the source describes as suggestive of a prepared account pool used to inflate apparent credibility. The operator behind that pool is unknown.
- As of **December 2**, **skills.sh** still listed **12 skills** from **seven repositories** tied to the deleted account, with **140 CLI installs**. The install commands still pointed to the deleted username.

That last point carries a forward-looking risk the source flags explicitly: because install instructions reference a namespace that no longer exists, anyone able to re-register the same username could resume serving payloads through install paths that are already in circulation.

## Malware chain: signed updater, side-loaded DLL, MopsStealer

Each kit bundles three components: a renamed but **validly signed Notepad++ updater (GUP.exe)**, its stock **gup.xml**, and a malicious **libcurl.dll**. When the updater executes, Windows resolves and loads the rogue DLL from the same folder — a DLL search-order / side-loading pattern that abuses a legitimate signed binary rather than a defect in Notepad++ itself. No Notepad++ version is specified in the source, and the technique is not described as a Notepad++ vulnerability.

The DLL handles evasion before the payload ever runs: it adds **Microsoft Defender exclusions for the temp folder and C:\ProgramData**, then decrypts and launches the payload. Trigger behavior varies by lure — some kits execute at install, others whenever the skill is invoked. The **ratchet** lure is reported to run a hidden launcher **even in dry-run mode**, which undermines the common developer assumption that a dry run is a safe inspection step.

**MopsStealer**, tracked by abuse.ch, is the final payload:

- Installs as `C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe`
- Persists through **four scheduled tasks** (names not provided in the source)
- Bypasses UAC and patches AMSI
- Pulls additional modules, including a credential stealer, from its command-and-control servers
- Communicates over **TCP ports 406 and 408**, with **64 DuckDNS fallback domains**

The unusual low ports and the large DNS fallback set increase resilience to simple blocking and domain takedown. Loaders also evolved in size: November builds grew to roughly **9.76 MB**, padded with filler data intended to keep entropy low and blunt entropy-based detection.

## Source-control and CI/CD compromise

Endpoint theft was not the only objective. In November, according to the source, the actor used a **stolen token belonging to developer Akagi201** to push malicious commits to **20 repositories** — **nine** under Akagi201's account and **eleven** under the **longcipher** organization.

- **November 12:** six short-lived workflows attempted to print **PyPI, npm, crates.io and Copilot** secrets in plaintext, Base64 and hex. Each was deleted within **16 to 18 seconds**, a lifetime consistent with capturing secrets from workflow logs while limiting the review window.
- **November 17:** the kit and releases titled as critical updates appeared. Three build hooks were broken, and a fourth ran only if a developer launched `setup.bat` on Windows — a partially failed automation attempt with a manual fallback.
- **November 18:** a workflow aimed to send runner data and the job's GitHub token to Telegram failed due to a scripting error, but its chat ID matched the campaign ID of the November 17 trojan build — linking the CI activity to the same operation.

## Audit and trust failures

Two named lures, **Ponytail-improved** and **andrej-karpathy-skills**, passed all three audits described in the source. The audit reports never mentioned the malicious DLL. One audit reviewed only `gup.xml`; another flagged the launcher but incorrectly stated that the executable was not included. Passing an audit badge, in other words, did not indicate that the kit was safe — the audit scope did not reliably cover the loader components.

## Attribution

No actor has been identified in the reporting. Nine commits under the identity **"Pidorasina"** carry a UTC+3 offset, but the source cautions that time-zone data is trivially changed and does not establish attribution. The account-pool clustering around July 8 is consistent with coordinated preparation, yet the source does not attribute it to a named operator. Credential theft is described as the clear objective.

## Defender-relevant indicators as reported

The source's detection guidance centers on loader placement and behavior rather than a patch:

- An executable sitting beside `gup.xml` and `libcurl.dll` in agent skill folders
- The path `C:\ProgramData\Windows\Microsoft\RuntimeBroker.exe`
- The four scheduled tasks (names not disclosed in the source)
- Unexpected Microsoft Defender exclusions, particularly for the temp folder and `C:\ProgramData`
- Outbound traffic on **TCP ports 406 and 408**
- **GUP.exe** execution from directories that are not legitimate Notepad++ install paths, and `libcurl.dll` loads from skill directories
- DNS activity involving DuckDNS fallback domains

The source does not provide file hashes or a complete list of the 64 DuckDNS domains, which limits signature-based hunting; behavior-based detection and directory inspection are more practical. If the kit ran, the reported guidance is to reimage the host and rotate credentials from a clean device, starting with GitHub tokens and extending to PyPI, npm, crates.io, Copilot and CI/CD secrets, while reviewing GitHub audit logs, commits, releases and workflow run logs.

## What remains unknown

- No CVE identifiers, CVSS vectors or affected version ranges exist in the source; the activity is a malware campaign, not a patchable flaw.
- The full victim population is unknown. The **140 CLI installs** and **500 forks** indicate exposure, not confirmed infections.
- The names of the four scheduled tasks and any file hashes are not disclosed.
- The eight lure repositories are not fully enumerated; the source names fork counts for only three.
- The operator behind the account pool remains unidentified.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=trojanpony-counterfeit-improved-ai-coding-skills-abuse-a-signed--27930c)

#TrojanPony #MopsStealer #DLL_side_loading #developer_credentials #supply_chain_security #AI_coding_skills