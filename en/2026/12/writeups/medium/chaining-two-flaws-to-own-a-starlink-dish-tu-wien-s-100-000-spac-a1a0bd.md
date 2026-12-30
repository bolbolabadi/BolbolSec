# Chaining Two Flaws to Own a Starlink Dish: TU Wien’s $100,000 SpaceX Bounty

![Chaining Two Flaws to Own a Starlink Dish: TU Wien’s $100,000 SpaceX Bounty](http://cms.therecord.media/uploads/Wien_Space_X_1_395347c586.jpg)

Two students at the Vienna University of Technology (TU Wien) turned second-hand Starlink hardware into a research target, found a way to take control of a terminal’s operating system, and collected a $100,000 bounty from SpaceX. Georg Felber and Johannes Berndorfer presented the work at the Chaos Communication Congress in Hamburg, according to The Record. The report is a conference-derived account rather than a vendor advisory: it describes the outcome and the broad attack path, but it does not publish a CVE, a firmware version, an affected model list, or a root-cause analysis.

## The researchers, the target, and the timeline

Felber studies software and information engineering; Berndorfer studies electrical engineering and researches control algorithms for quantum experiments. The project grew out of a space-themed hacking challenge that Felber built for a European Space Agency competition. The pair bought second-hand Starlink dishes in November 2025 and found the bug around the end of the year. After his January exams, Felber spent the three weeks of his semester break writing the terminal exploit. The work will form the basis of his bachelor’s thesis.

The target was the Starlink user terminal — the dish — rather than the satellite constellation or SpaceX’s core network. The report does not identify which hardware revision or firmware build the pair tested, whether the two chained flaws affected all terminals or only a subset, or how the fix was distributed. Those omissions matter because they prevent independent verification of exposure.

## Recon and methodology

The source does not describe the specific recon tooling, reverse-engineering workflow, or lab configuration. What it does establish is a hardware-in-the-loop approach: the researchers owned the dishes, could inspect them directly, and had enough time to develop a multi-bug chain. Buying used hardware lowered the barrier to hands-on study, and it also highlights a lifecycle issue — decommissioned terminals circulate outside any vendor-controlled process.

The technical work drew on both skill sets. Berndorfer brought hardware expertise; Felber brought software engineering. Felber said the pair’s good working relationship mattered as much as the individual skills, and he doubted that a single attacker would typically combine both capabilities — while acknowledging that adversaries can scale resources. That assessment is about the difficulty of the research path, not a claim that the bug is unexploitable by a determined group.

## Discovery thought process

The source does not describe a eureka moment or a specific bug class. What it does show is that the terminal’s hardening shaped the research. Felber described the device as among the best embedded IoT security the pair had encountered, citing its firewall, protections against exploitation, and sandboxing. Instead of a single defect opening the door, the pair had to chain two vulnerabilities to bypass SpaceX’s security protections and gain control of the terminal operating system.

That is the central methodological point in the report: the target was hardened enough that the discovery process had to mature into an exploit chain. The public account stops short of naming the vulnerable component — whether a management interface, an exposed service, a boot path, or an update mechanism — so the root cause remains undisclosed.

## Technical root cause: what is known and what is not

According to the report, the researchers found an unauthenticated remote code execution flaw in the terminal’s operating system and chained two vulnerabilities to defeat SpaceX’s protections. No CVE identifier, vendor advisory, affected-version matrix, or technical write-up is provided. SpaceX did not immediately respond to the outlet’s request for comment.

There is an important nuance in the source. The flaw is described as unauthenticated remote code execution, yet the attack required access to the dish’s local network. Those statements are consistent if unauthenticated means no credentials are needed by a client that can already reach the terminal over the local segment, and remote means network-adjacent rather than internet-facing. Whether the vulnerable service was reachable from the wider internet, from a routed LAN, or only from the same Layer 2 segment is unresolved in the provided context. That reachability question is the primary open issue for exposure analysis.

It is also not known whether anyone else exploited the vulnerabilities before they were fixed. Felber said the pair had no visibility into whether state or state-sponsored actors had done so. The report presents no evidence of in-the-wild exploitation; that absence should be read as unverified rather than as confirmation of zero activity.

## Exploitation context

The reported preconditions were possession of a dish and access to its local network. The source describes no default credentials, no phishing, and no user interaction. The capability requirement was high: hardware access, software development, and enough time to build a two-bug chain. Felber’s view was that the combination of skills and collaboration was unusual for a single hacker, though he noted that adversaries can scale up.

No exploit code, payload detail, or step-by-step attack path is published in the source. The report therefore supports a high-level exploitation narrative — local network access, two chained vulnerabilities, bypass of protections, operating-system control — but not a reproducible technical account.

## Impact

Berndorfer said an attacker with the level of access the pair achieved could theoretically manipulate any information processed by the dish. He also qualified that assessment: checks elsewhere in SpaceX’s infrastructure could limit the harm a compromised terminal could cause. The report provides no evidence of lateral movement, service disruption, or a demonstrated compromise of the satellite constellation or the provider’s core network, and it does not quantify blast radius.

The second-order impact is more concrete for defenders. A Starlink terminal is an embedded system sitting inside a customer perimeter. Operating-system control converts a managed appliance into an attacker-controlled host on the local network — a supply-chain-adjacent risk for any organization that treats the dish as a sealed black box. The research also validates a broader point: a strongly hardened embedded device can still fall to a chained, multi-bug exploit given sufficient time and physical access to hardware. Hardened does not mean unbreakable, and vendor reputation should not create implicit trust in customer-premises equipment.

## Disclosure and bounty outcome

The pair reported the flaw to SpaceX in March — March 2026 by inference from the article’s December 2026 publication date. SpaceX patched it within hours. Berndorfer said the response speed was unusually fast in his experience. The company awarded a $100,000 bounty, which the researchers split evenly. Berndorfer noted that taxes in Austria would take a significant share.

SpaceX later flew the students to its offices in Redmond, Washington, to review their presentation ahead of the conference. The company has since given them research access, and they have reported other, less serious vulnerabilities. The report does not state whether the fix was pushed automatically or required user action.

## Open questions

Several questions remain unanswered in the public record: whether a CVE or vendor advisory will be issued; which terminal models and firmware trains were affected; whether the vulnerable service was reachable beyond the local segment; whether pre-patch exploitation occurred; and how the patch was distributed. Until a technical write-up, thesis publication, or vendor advisory appears, the public account is journalism rather than vulnerability intelligence.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=chaining-two-flaws-to-own-a-starlink-dish-tu-wien-s-100-000-spac-a1a0bd)

#Starlink #IoT_security #bug_bounty #embedded_security #RCE #satellite_security