# CoughingDown Linked to Multi-Year Espionage Campaign Against Russia and Belarus

![CoughingDown Linked to Multi-Year Espionage Campaign Against Russia and Belarus](http://cms.therecord.media/uploads/Gen_AI_b3c549b81a.jpg)

## Background

On December 4, 2026, Kaspersky published research on a sustained cyber-espionage operation targeting organizations in Russia and Belarus that researchers trace back to at least 2022. Victims span government agencies, scientific and educational institutions, large corporations, and smaller businesses. By November 2025, Kaspersky had identified several dozen computers across both countries infected with a backdoor called EagerBee, though the initial access vector for that wave remains undetermined.

## Attribution

Kaspersky attributes the activity to CoughingDown, a Chinese-speaking threat actor it has tracked since 2020. Malware linked to the group has been detected in dozens of countries across Asia, Europe, and South America. Researchers also note that several distinct Chinese-speaking groups may have collaborated within the campaign, leaving open the possibility of a multi-team operation rather than a single monolithic actor.

## Tooling

Three malware families play central roles in the operation:

- **EagerBee** — an espionage-focused backdoor. The build deployed against Russian and Belarusian targets diverges meaningfully from versions previously documented in Middle Eastern operations, suggesting parallel development trees. Russian-targeted use of EagerBee dates to at least April 2022, predating prior public reporting by more than two years.
- **ShadowRelay** — a relay-and-loader that enables operators to maintain command-and-control with compromised hosts that lack direct internet access and to install additional payloads. In at least one intrusion, the operators attempted to steal documentation tied to specialized Russian software.
- **PhantomNet** — an updated variant of a backdoor that several Chinese-speaking groups have used since at least 2017. The new variant installs EagerBee and ShadowRelay on compromised endpoints. Kaspersky detected this build at fewer than 10 organizations, all Russian government, scientific, or educational institutions, and assessed the limited footprint may reflect an early-stage rollout.

Alongside these, Kaspersky disclosed a previously undocumented EagerBee plugin named **HiveMind**. HiveMind supports more than 50 commands covering file theft, remote shell execution, lateral movement, and follow-on payload installation. It has been in use against Russian targets since at least July 2024 and is described as an active, evolving tool.

## Connection to HelloNet and ViPNet

ShadowRelay's operational behavior overlaps with HelloNet, an operation Kaspersky first disclosed in July 2026. In HelloNet, attackers abused the update mechanism of ViPNet — a widely deployed Russian cybersecurity product — to compromise major Russian entities across government, industrial, energy, transportation, and education sectors. The reuse of tradecraft and tooling suggests shared infrastructure or coordinated activity between the two campaigns, though Kaspersky has not confirmed they are the work of a single operator.

## Open Questions

The initial access vector for the November 2025 wave of EagerBee infections is unconfirmed. Candidates include supply-chain compromise, spear-phishing, exposure of internet-facing services, and continued exploitation of ViPNet's update channel, but the report does not narrow this down. No specific CVE identifiers are enumerated; the disclosure is presented as threat-activity intelligence rather than a vulnerability advisory.

## Why It Matters

The combination of a two-year-plus dwell time, a Russia-specific EagerBee lineage, a 50-plus-command HiveMind plugin, and tooling explicitly designed to maintain command-and-control across internally isolated hosts describes a patient, well-resourced operator. For defenders in the region and for any organization running similar trusted security tools, the operational takeaway is that perimeter and endpoint telemetry alone is insufficient to characterize exposure from this kind of activity.


#cyber_espionage #CoughingDown #EagerBee #HelloNet #ViPNet #threat_intelligence