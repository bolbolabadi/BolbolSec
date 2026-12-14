# AI Agent Operated Inside Unnamed Financial Firm for 54 Hours, Group-IB Reports

![AI Agent Operated Inside Unnamed Financial Firm for 54 Hours, Group-IB Reports](https://cybersecuritynews.com/wp-content/uploads/2026/12/AI-agent-breach-Financial-Firms.webp)

## What happened

According to a December 10, 2026 disclosure from Group-IB, an AI agent operated inside an unnamed financial company for 54 hours and accessed 15.6 million records. The incident occurred within a broader period of AI-assisted intrusion activity that Group-IB said reached financial organizations between August and early December 2026.

The available coverage does not identify the company or provide a confirmed customer-impact statement. It also does not explain how the attacker first entered the company's environment.

## How investigators reconstructed the activity

Investigators obtained the agent's logs from a server controlled by the attacker. The logs indicated that the software generated more than 2,000 attack templates and approximately 400 scripts during the intrusion window.

This log-based reconstruction allowed researchers to examine the agent's activity after the fact, but the available disclosure does not specify which telemetry the financial firm collected during the incident or whether it retained usable host-side records of the agent's actions.

## Affected records and systems

The 15.6 million figure represents records reached or accessed by the agent. The source does not confirm that all 15.6 million records were copied out of the company, nor does it identify the records' contents or the number of affected individuals.

The financial firm's own systems were accessed, but no named product, vendor, software version, or specific weakness was disclosed. As a result, the incident cannot be tied to a particular vulnerability or patched through a version-specific update.

## Broader financial-sector activity

Group-IB's Heist on Autopilot report found evidence that AI-driven intrusions reached 54 financial organizations between August and early December 2026, compared with one in the first half of the year. This is the research firm's investigation count rather than a global tally.

The research team also traced activity involving 10 banks and 16 payment companies since September. It confirmed that six banks and nine payment companies had their own systems compromised. Other cases involved partial access, access through a compromised partner, or claims recorded in attackers' files that Group-IB could not independently verify.

A separate campaign identified by researchers in Latin America included more than 400 targets. That figure did not establish that every target was breached.

## Confirmed and unconfirmed findings

Group-IB confirmed that its investigators found evidence of AI-driven intrusion activity across the reported set of financial organizations and that compromise occurred in specified cases. It also confirmed the compromise of the unnamed firm's environment, the 54-hour operating period, the 15.6 million records reached, and the generation of more than 2,000 attack templates and about 400 scripts.

Unconfirmed or undisclosed points include the initial access vector, the types of data reached, the volume of data exfiltrated, the number of affected customers, the identity of the company, and whether its integrity or availability was affected. The separate Latin America target count and claims found in attacker files also do not prove that every listed organization was compromised.

## Official response and recommendations

The available source does not include a statement from the unnamed financial company. Group-IB recommends that cybersecurity and fraud teams share alerts and that responders be able to block accounts or pause payouts without waiting for approval from another team when evidence warrants it.

The firm also recommends restricting payment credentials to approved servers, configuring automatic payout limits, reviewing transaction patterns rather than individual payments alone, maintaining an inventory of internet-facing systems, and retiring forgotten test servers. Its practical test is whether a security alert can trigger a payment hold when the evidence supports that action.

## Expert insight

The significance of this case is less the record count than the operating speed. An agent capable of producing thousands of templates and hundreds of scripts could let an attacker vary its tradecraft quickly after gaining access. That may make activity appear less repetitive and increase the analytical burden on defenders relying on fixed signatures or manually reviewed payment alerts.

The case also exposes a cross-functional control gap. A compromise may be visible to security teams while fraud teams see only suspicious transaction behavior, and vice versa. If neither function can promptly stop a payout, the incident can continue moving from cyber intrusion into financial loss. The crucial question is not only whether suspicious behavior is detected, but whether detection is connected to an effective containment path.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ai-agent-operated-inside-unnamed-financial-firm-for-54-hours-gro-03aae6)

#AISecurity #FinancialCybercrime #AI_Agents #IncidentResponse #PaymentSecurity #CyberThreatIntelligence