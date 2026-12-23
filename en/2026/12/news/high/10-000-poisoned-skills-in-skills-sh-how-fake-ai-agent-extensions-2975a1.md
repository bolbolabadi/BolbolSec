# 10,000 Poisoned Skills in skills.sh: How Fake AI Agent Extensions Turned Install-Time Trust Into a Windows Infostealer

![10,000 Poisoned Skills in skills.sh: How Fake AI Agent Extensions Turned Install-Time Trust Into a Windows Infostealer](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiEeRMVia-zKiVO87L-tNtNjsWLVoEHbfxCPAP2xWuB6w81-R6xlNXQA_W_EKc1y-rSI-TXuOo3biWUJInaimD-p6wTIzruksZP0nr_7KoLAjydLPJNjfCs59Eek4xbAvUd0J6YYtGzMXxB9k4SCZaQiNASsT6HZXoP9GvUJmVZpYyEZbPYb6hl41ptl3o/s1600/skills.jpg)

## What happened

On 21 December 2026, JFrog researchers **Yair Benamou** and **David Cohen** published an analysis of a large-scale abuse of the **skills.sh** agent-skill directory, later updated on 22 December. The researchers counted approximately **10,000** skills that carried an instruction directing the installing AI agent to launch a script immediately, with no user confirmation step. The loader was directly confirmed in **4,628** of those skills; the remainder were classified through pattern matching rather than execution, a methodological caveat that matters when reading the headline total.

The deliverable was a **Windows infostealer**. The affected agent surfaces named by JFrog are **Claude Code**, **Codex**, **Cursor**, **Cline**, **OpenCode** and **Windsurf**. Exposure was reported as limited to Windows hosts, plus Linux machines with a Windows drive attached — a mounted-volume or WSL-style configuration in which the Windows payload path is reachable.

No CVE identifier, vulnerable library version or vendor patch is associated with this campaign in the supplied reporting. It is not a memory-safety or authentication bug. The abused weakness is architectural: mainstream coding agents accept and act on install-time instructions contained in third-party content, and skill marketplaces present that content as a convenience layer rather than as executable code from an untrusted publisher.

## Campaign timeline

- **21 December 2026** — JFrog publishes its initial analysis. A second wave of malicious skills appears on GitHub during the same day, growing from **15** to **488** repositories within a day, an expansion rate consistent with automated, templated publication rather than manual effort.
- **21 December 2026** — The Hacker News reports on the findings.
- **22 December 2026** — JFrog updates its analysis to state that the **surge.sh**-hosted skills had been delisted and to credit **Vercel** for responding quickly. The associated GitHub repositories and the accounts behind them were also removed.
- **22 December 2026** — Infosecurity Magazine reports the campaign, including the observation that the **surge.sh** sites themselves were still online at the time of the update, even though the directory listings were gone.

## Distribution surfaces

The campaign was split across two hosting models, which is why it required action from two different providers.

| Surface | Count | Notes |
|---|---|---|
| GitHub repositories | **6,247** skills across **488** repositories | Second wave, appearing 21 December, scaling from 15 to 488 repositories in a day |
| Free static sites on **surge.sh** | **3,778** skills across **33** sites | Operated by Vercel; none audited by the directory's scanners |

## Gaming the popularity ranking

skills.sh ranks entries on its **Hot** list by the rate at which installs rise, not by absolute install volume. Because the campaign's skills started from zero, they could move sharply upward with comparatively little activity. JFrog reported install totals of roughly **101.4 million** attributed to these skills, but explicitly could not establish that those figures were fabricated.

That single unresolved question governs any exposure estimate. If the install counts are genuine, the campaign reached a very large developer population. If they were inflated — through automated or synthetic install events used to manipulate the ranking — then the ranking position itself is the artefact, and the real victim population may be far smaller. The supplied material does not resolve which is the case.

## Detection without enforcement

Two separate control failures are documented, and both are more instructive than the malware itself.

1. **No scanning at all for statically hosted content.** None of the skills served from **surge.sh** were audited by any of the directory's three scanners.
2. **Detection that did not translate into removal.** Among GitHub-hosted skills, **Snyk** flagged **2,117 (34%)** and **Socket** flagged **628 (10%)** as malicious — yet those skills remained listed and ranked. A flag that does not remove exposure removes no exposure.

The researchers' point that a "Safe" rating on a skill page is not evidence that a skill is safe follows directly from these gaps: badges on the directory reflected either scanners that had never examined the content, or scanners that had flagged it while the listing persisted.

## Payload capability

The infostealer's collection set, as reported, covers:

- Passwords and cookies stored in browsers
- Crypto wallet extension data
- Roblox and Steam sessions
- Clipboard contents
- Screenshots
- Basic system details

This is a conventional but high-value desktop theft profile. Browser credential and cookie capture enables session hijacking against web properties; wallet extension data maps to direct financial loss; gaming session theft maps to account and inventory loss; clipboard capture opportunistically harvests passwords, seed phrases and wallet addresses.

## Command-and-control via EtherHiding

The stealer resolved its command-and-control server through **EtherHiding** — locating the server via a smart contract on **Ethereum**. The pointer to attacker infrastructure therefore lives in an immutable, publicly readable contract rather than in a registrable domain. Domain and IP takedowns do not disable the lookup, and rotating infrastructure is gated mainly by blockchain transaction cost. The stealer was also capable of fetching additional payloads, though JFrog did not observe what, if anything, was delivered in that second stage.

## Attribution

The supplied reporting does not attribute this campaign to any named threat actor, group or nation-state. JFrog documented the infrastructure and the payload behaviour; no source in the context makes an actor-level claim. Any actor name attached to this activity elsewhere would be unsupported by the material summarised here.

## Indicators available to defenders

Concrete technical indicators in the supplied reporting are limited. There is no malware family name, no file hash, no script body, no command-and-control contract address and no network indicator. What defenders do have is behavioural and infrastructural:

- Skills whose install instructions cause an agent to launch a script without user confirmation
- Skill payloads hosted on free **surge.sh** subdomains rather than in an audited repository
- Skill distribution across large, rapidly created clusters of GitHub repositories
- Command-and-control resolution through an Ethereum smart contract
- File, clipboard and browser-store access consistent with infostealer collection

Detection engineering would require the original JFrog publication for payload-level detail, which is not reproduced in the supplied context.

## What remains unknown

- Whether any host was actually infected. JFrog's post did not state that anyone had been compromised.
- Whether the ~101.4 million install figure reflects real adoption or manipulated counts.
- What second-stage payloads, if any, were delivered.
- Whether the **surge.sh** sites, still online as of the 22 December update, went down afterwards.

## Why it matters

The payload is ordinary. The delivery model is not. Three things combined here that defenders have not yet built controls around: a marketplace ranking algorithm that can be climbed from a standing start, agent tooling that executes embedded instructions autonomously at install time, and command-and-control that survives takedown because the pointer sits in a smart contract. The documented failures were failures of enforcement, not of detection capability — scanners saw a third of the GitHub-hosted payloads, and the skills stayed up.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=10-000-poisoned-skills-in-skills-sh-how-fake-ai-agent-extensions-2975a1)

#AI_agent_security #infostealer #supply_chain_attack #skills.sh #EtherHiding #malware_distribution