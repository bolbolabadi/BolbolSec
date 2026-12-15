# Dell at Security Field Day 16: Why 29 Minutes to Breakout Reshapes the SecOps Playbook

![Dell at Security Field Day 16: Why 29 Minutes to Breakout Reshapes the SecOps Playbook](https://securityboulevard.com/wp-content/uploads/2026/12/sfd16-minding-the-seams-with-dell-technologies-1600x900-1-1024x576.jpg)

## Setting the Clock: Why Speed Now Defines the Fight

A late-night alert landing at 2 a.m. is the kind of routine that exposes how much of a security operation is still manual. A defender needs time to wake up, log in, locate the right console, and confirm whether the notification is genuine. By the twenty-minute mark, a seasoned analyst may finally understand what they are looking at. The framing delivered by **Steve Kenniston** of **Dell Technologies** at **Security Field Day 16** was built around a single uncomfortable comparison: an attacker may need only **twenty-nine minutes** to break out of wherever they started. Whether or not that exact figure applies to a specific environment, the underlying point — that response timelines have collapsed — is the practical takeaway.

## The Numbers Behind the Argument

Kenniston opened with figures that should give any security leader pause, drawn from Dell's own research as presented at the event:

- **41 percent** of organizations say they need better security and resilience before they can scale AI at all.
- Only **one in five** can actually see what their AI agents are doing — meaning most teams have written policies for humans and are hoping autonomous systems will read them too.
- Approximately **80 percent** of attacks now present themselves with legitimate identities, which means a SIEM rule built around obviously invalid logins or spoofed credentials is looking in the wrong place.

The funding angle was equally pointed. Kenniston described AI initiatives that reach the ten-yard line before security is even discussed, at which point the business unit hands the security team a list of requirements and the project stalls. His suggested remedy is to put security inside the AI project budget from day one. The security team still owns the tooling, but the funding is not extracted from operational headcount to support another department's initiative.

## Three Practice Areas, Judged by All Three

Dell frames resilience around three practice areas: **reduce the attack surface, detect and respond, and recover**. Individually none of these are novel. What Kenniston pressed on is the evaluation method: every product should be judged against all three lenses, not just one. He used **PowerProtect** as the example.

For PowerProtect, the attack-surface reductions include MFA, role-based access control, and dual authentication on the backup plane. Integrations with **CrowdStrike** and **Index Engines** are positioned to surface threats inside the backups themselves, so that a restore does not quietly reintroduce compromised data into a clean environment. On the recovery side, vaulting, immutability, and clean-room recovery are the mechanisms that get a business back to operational state.

## The Seams, Not the Tiles

The most quotable part of the session was the analogy that security rarely fails inside a product. It fails between products, in the seams where servers, storage, and networking feed different telemetry into different consoles. Kenniston called Dell's partner ecosystem the grout between the tiles — a metaphor drawn directly from home renovation, where the tile gets all the visual attention but the grout is what keeps water away from the subfloor.

For a SecOps team juggling alerts across half a dozen consoles, fewer seams translate into fewer false positives and a clearer signal-to-noise ratio when a real incident unfolds.

## Agentic AI as the Fastest-Growing Attack Surface

Agentic AI received substantial discussion. Kenniston called it the **fastest-growing attack surface** that security teams are currently staring at. His recommended posture treats agents like new hires rather than trusted insiders:

- Assign every agent an identity.
- Start with low autonomy.
- Scope exactly what each agent can touch.
- Route broader permissions through approval gates.
- Keep a human in the loop and a kill switch within reach.

The failure modes he listed are the ones SecOps teams should be modeling today: an agent deletes data, a runaway loop burns through a token budget overnight, or an agent reaches out to the wrong parties and damages the organization's reputation before anyone notices.

## What the Session Did Not Address

It is worth being explicit about what the presentation did not contain. There was no disclosure of a specific vulnerability in Dell PowerProtect, CrowdStrike, Index Engines, or any other named product. There was no CVE, no affected version range, and no proof-of-concept. The 29-minute breakout figure, the 41 percent statistic, the one-in-five visibility claim, and the roughly 80 percent identity-based attack figure are all attributed to Dell's research as represented by the speaker, but the underlying methodology is not laid out in the source material. Readers should treat these as directional warnings rather than as reproducible measurements.

## The Closing Argument

Kenniston closed by conceding that Dell is not the first name many practitioners associate with security. The session's pitch was less about a specific product and more about a posture: run a real recovery test, measure how long it actually takes, and close the telemetry gaps between tools before the next alert arrives.

For security teams who have inherited a fragmented stack, that closing argument is the part most worth carrying into the next planning meeting.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=dell-at-security-field-day-16-why-29-minutes-to-breakout-reshape-9eaaad)

#Dell #PowerProtect #AI_Agents #Incident_Response #Cybersecurity #Resilience