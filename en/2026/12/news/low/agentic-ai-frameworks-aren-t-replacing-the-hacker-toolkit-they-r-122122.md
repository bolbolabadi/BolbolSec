# Agentic AI Frameworks Aren't Replacing the Hacker Toolkit — They're Wrapping It

![Agentic AI Frameworks Aren't Replacing the Hacker Toolkit — They're Wrapping It](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261226-fb5b67fa1e-Hackers-Combine-Agentic-AI-Frameworks-With-Traditional-Hacking-Tools-to-Automate-Cyberattacks.webp/Featuredimage)

## Executive Summary

Research published by ExtraHop Threat Labs, and reported by GBHackers on 26 December 2026, describes how agentic AI attack frameworks are being deployed on publicly reachable infrastructure alongside the same conventional offensive utilities that defenders already track. The study, attributed to analyst Angela Wilson, drew on directory listings collected by Hunt.io's AttackCapture platform between 31 October 2026 and 30 November 2026.

Three numbers frame the finding. Of 984 servers initially tagged with at least one of nine agentic offensive frameworks, 228 on a single U.S. hosting network were excluded as resembling bulk deployment or decoy infrastructure, leaving a working set of 756. Recognizable offensive tools were staged on 237 of those 756 hosts. ARTEX appeared on 551 of the remaining servers and CyberStrikeAI on 176, with 53 servers carrying tags for more than one framework.

The most important caveat is methodological: the research measured which files sat together in directories, not which binaries were executed, and it cannot establish who controlled a given server. No threat actor, victim organization, sector or geography is named in the source material.

## What the Study Actually Measured

Directory listings on internet-facing hosts reveal what an operator left readable — a window into staging habits, not into intent or action. Wilson's approach was to start from servers carrying framework tags, then catalog the neighboring files. That design produces a picture of co-location. It does not produce proof that a given tool ran, that a given server belonged to a specific operator, or that the frameworks and the traditional tools were used in the same intrusion.

The 228 hosts dropped from the initial 984 were set aside because their concentration on one U.S. hosting network looked more like mass deployment or deliberate decoy activity than genuine operational infrastructure. The source presents that judgment as a resemblance, not a proven conclusion.

## The Frameworks Observed

Nine frameworks were used as tagging criteria in total, but the supplied reporting enumerates only three by name: **ARTEX**, **CyberStrikeAI** and **Cairn**. The remaining six are not identified in the available text and should not be guessed at. Throughout the dataset ARTEX was by far the most prevalent tag, appearing on 551 servers against 176 for CyberStrikeAI.

It is worth stating plainly that these are tooling labels, not actor names. The source does not attribute the infrastructure to any named group, and no actor name should be attached to this activity on the basis of directory tags alone.

## Tooling: Reconnaissance First, Then Tunnels

Reconnaissance scanners formed the most frequently staged category, followed by tunneling and proxy utilities. The specific utilities recorded were:

- **Nmap** and **ffuf** on infrastructure associated with six of the nine frameworks
- **Nuclei** on infrastructure associated with five of the nine
- **Chisel** for tunneling
- **Mimikatz** for credential access
- **Impacket** utilities for remote execution

## The Control Comparison and a Negative Result Worth Noticing

Conventional tools appeared on 31% of framework-associated servers, compared with 37% of 7,248 other exposed-directory servers captured during the same window. After deduplication, 140 of 213 deployments had staged tools from only a single category.

That comparison cuts against the intuitive reading. The data does not show that agentic-framework infrastructure is unusually densely packed with offensive tooling; if anything, the rate was slightly lower than on unrelated exposed hosts. What the research establishes is presence, not concentration — agentic frameworks are showing up in the wild with an ordinary offensive toolkit beside them, and defenders now face both signals at once.

## Beacons, NukeRat and Unverified Payloads

Wilson identified possible CyberStrikeAI command-and-control beacons on 21 servers. The filenames pointed to Windows and Linux builds across multiple processor architectures, which the reporting describes as consistent with the framework's Go-based payload generation.

Separately, two servers carrying tags for ARTEX, CyberStrikeAI and Cairn held matching Windows archives and Linux AppImages bearing the **NukeRat** name. Identical SHA-256 hashes confirmed the files matched across both hosts. That hash match establishes file identity between the two servers and nothing further — the researchers did not validate either suspected payload family through binary analysis, and the source says so explicitly.

## Tempo: Initial Access in Under Four Minutes

The reporting situates these findings next to previously reported ARTEX intrusions, in which responders observed initial access completing in under four minutes in some cases. Separately, the FBI has reported AI-enabled intrusions spanning the chain from reconnaissance through data exfiltration.

The practical consequence is compression of the detection window. The minutes-to-hours gap between an initial scan and a follow-on authentication attempt — the interval that human-paced triage relies on — is exactly what automated agents erode. Responses that depend on an analyst noticing an alert, pivoting across consoles and correlating by hand will routinely land after the operator has already moved.

The FBI also warns, according to the reporting, that operators can spoof HTTP user-agent strings after the reconnaissance phase. That warning directly weakens detection strategies built on matching framework names or their characteristic request signatures in web logs. Framework attribution is a fragile control; behavioral correlation is the more durable one.

## Attack Surface, Victims and Geography

There is no product version range to enumerate here because no vulnerability is involved. The exposed surface described is internet-reachable infrastructure hosting agentic offensive frameworks — directories that were publicly listable, which is itself an operational security failure on the operators' side and the reason the research was possible at all. From a defensive standpoint the surface that matters is the victim side: application servers, API endpoints, identity systems and cloud control planes.

The source does not name victim organizations, targeted sectors or geographies, and none should be inferred from the infrastructure hosting locations described.

## Defender-Relevant Indicators as Reported

- Possible CyberStrikeAI C2 beacons observed on 21 servers, with filenames indicating Windows and Linux builds across multiple processor architectures consistent with Go-based payload generation
- Matching Windows archives and Linux AppImages named NukeRat on two servers tagged ARTEX, CyberStrikeAI and Cairn, confirmed identical by SHA-256 hash but not validated through binary analysis
- Staging of Nmap, ffuf, Nuclei, Chisel, Mimikatz and Impacket on framework-associated infrastructure
- The FBI's caution that user-agent strings can be spoofed after reconnaissance, limiting the reliability of framework-name signatures

## Confidence and Open Questions

Confidence in the descriptive findings is moderate: the methodology is sound for what it claims, and the researchers were explicit about the limits of directory-based observation. Confidence in any attribution is low — directory co-location does not identify who controlled a server, and no binary analysis was performed on the suspected NukeRat files. Six of the nine framework names are absent from the available text, and the relationship between the 228 excluded hosts and the main cluster is asserted as resembling mass deployment or decoy activity rather than proven. Anyone converting this research into blocking decisions should treat framework names as weak indicators given the FBI's user-agent spoofing warning.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=agentic-ai-frameworks-aren-t-replacing-the-hacker-toolkit-they-r-122122)

#agentic_AI #AI_threat_actors #offensive_security_tooling #threat_intelligence #CyberStrikeAI #ARTEX