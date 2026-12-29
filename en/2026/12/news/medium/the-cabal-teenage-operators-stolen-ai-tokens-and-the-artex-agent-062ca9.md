# The Cabal: Teenage Operators, Stolen AI Tokens and the ARTEX Agentic Framework Behind Five Enterprise Extortion Claims

![The Cabal: Teenage Operators, Stolen AI Tokens and the ARTEX Agentic Framework Behind Five Enterprise Extortion Claims](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261225-fa9f075e69-The-Cabal-Hackers-Abuse-ARTEX.webp/Featuredimage)

## The short version

A group that began advertising itself as **The Cabal** in November 2026 has spent the following weeks naming large enterprises on a leak site and asserting that an artificial-intelligence framework called **ARTEX**, combined with stolen AI tokens, carried it into at least one of them. The most detailed public account of the activity comes from a **22 December** threat intelligence report by **KELA**, which the security press covered on **25 December 2026**.

The reporting describes a small, young crew that buys access rather than engineering it, and that leans on automation to compress the work between initial foothold and extortion demand. Two of the five claims can be partially checked against victim statements; one has independent data validation; the rest rest on the group's word alone.

## Who KELA says is behind the leak site

The report identifies two suspected operators, both tracked as personas rather than confirmed identities:

- **KivuliFox** — linked by KELA to an operator in **Turkey**, assessed to be **no older than 18**.
- **Santa** — linked to an operator in **Australia**, assessed to be **approximately 16**.

According to KELA, both personas trace back to earlier activity in fraud, stolen-data handling and access brokerage, and both have sought cloud and API credentials in volume. The age and location judgments are analytical assessments by KELA, not confirmed facts, and the source material provides no legal-identity attribution and no law-enforcement confirmation.

KELA's core judgment is directional: automation and purchased access let these operators attempt targets that their documented intrusion experience would not otherwise support. The same report is careful to say that automation is not the source of initial access — it is a multiplier applied after access exists.

## Campaign timeline

| Date (2026) | Event as reported |
|---|---|
| November | The Cabal surfaces as a data extortion brand |
| 17 November | Bell Canada says an "agentic threat actor" reached its systems |
| 22–23 November | Earliest leak-site entries dated |
| 4 December | First public claims made by the group |
| 7 December | Nestlé says it is investigating a cybersecurity incident |
| 11 December | Fnatic confirms a breach; by this date DoorDash, Bell Canada, Komatsu, Nestlé and Fnatic have all been named |
| 22 December | KELA publishes its threat intelligence report |
| 25 December | Reporting on the KELA assessment is published |

The compression is notable: five named organisations in under three weeks from a group with no prior enterprise track record in the supplied material. The report stresses that the five disclosures differ in scope and certainty and do not demonstrate a shared toolset or a shared access path across victims.

## Claimed victims and how much is verified

**DoorDash — the most substantiated case.** The Cabal claimed to hold more than **300 million rows** and released a sample of **6.9 million rows**. **Have I Been Pwned** validated **273.9 million unique email addresses** connected to the breach. That figure counts distinct addresses, not people and not database rows, and it does not confirm every field in the alleged dataset. Separately, DoorDash acknowledged that attackers used AI tools to exploit a vulnerability, but that statement does not independently verify the group's claims about ARTEX or stolen tokens.

**Bell Canada.** The company stated that an "agentic threat actor" accessed its systems on **17 November**. The Cabal attributed the exposed enterprise customer data to a network ordering platform.

**Fnatic.** Confirmed a breach on **11 December** and characterised it as AI-assisted; the group's claims about the volume of stolen material exceed what the company confirmed.

**Nestlé.** Stated on **7 December** that it was investigating a cybersecurity incident.

**Komatsu.** The alleged theft of **1.1 terabytes** remains the group's claim, without independent corroboration in the supplied reporting.

The pattern is a familiar one in extortion reporting: a verified data corpus anchors credibility for a set of surrounding claims that have not been tested.

## ARTEX and the automation question

ARTEX is described in the reporting as an **agentic framework** — a system that lets an AI model plan and carry out tasks with limited human supervision. The supplied material does not name a maintainer, a release, a version, or an affected-product matrix, and it does not treat ARTEX as defective software. Nothing in the record suggests a CVE, a vendor advisory or a patch.

Two distinct vectors appear in the reporting and should not be merged. The first is a vulnerability exploited with AI tooling, as acknowledged by DoorDash; the specific flaw, the affected software and the exploited version are not disclosed in the material provided. The second is credential abuse: the operators' appetite for bulk cloud and API credentials aligns with earlier reporting on ARTEX-linked activity in cloud environments, where exposed application credentials were implicated in the theft of cloud secrets. KELA did not establish that purchased credentials were the entry path into every named victim — so the credential route is a well-supported hypothesis for part of the campaign, not a confirmed universal method.

## Infrastructure and tradecraft as described

The supplied reporting contains **no file hashes, no domains, no IP addresses and no detection signatures**. What it describes instead is a working style:

- Acquisition and reuse of **cloud and API credentials**, including AI tokens, rather than weaponised exploits as the primary currency.
- Operation through **identities, integrations and service accounts the target already trusts**, which is why intrusion detection can lag.
- Use of **agentic automation** to increase the volume of work a very small team can handle.
- **Publication-driven leverage** on a leak site, with partial data samples released to pressure victims.

There is no evidence in the material of destructive capability, ransomware deployment or service disruption; the harm model is disclosure and reputational pressure.

## Attribution: what is claimed and how firm it is

Attribution here is layered, and the layers carry different weight.

- **The Cabal's own claim** — that ARTEX and stolen AI tokens were used against DoorDash. This is an assertion by the extortion group, repeated in the reporting, and it remains unverified.
- **KELA's assessment** — that KivuliFox and Santa are the operators, that they are located in Turkey and Australia, that they are aged roughly 16 and no older than 18, and that automation plus purchased access enabled larger targeting. According to KELA, this is an analytical judgment built from persona tracing and prior activity, not a legal identification.
- **Victim statements** — Bell Canada's reference to an "agentic threat actor", Fnatic's confirmation of an AI-assisted breach, Nestlé's investigation notice and DoorDash's acknowledgement of AI-assisted exploitation. These corroborate that something AI-related occurred; they do not corroborate the ARTEX narrative.

No government or law-enforcement body is cited in the supplied material as attributing this campaign to any named individual or state entity, and no link to an established ransomware brand is asserted.

## What defenders should take from it

The uncomfortable lesson is that the entry point in this reporting is trust, not code. Credentials issued to applications, integrations and automation pipelines are exactly the kind of asset that survives perimeter hardening and phishing training, and an agentic tool that can act on those credentials scales an intruder's reach without requiring deep tradecraft. The absence of a CVE does not mean the absence of exposure.

The material ends mid-sentence in its mitigation section, so the defensive guidance it offers should be read as partial rather than complete.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=the-cabal-teenage-operators-stolen-ai-tokens-and-the-artex-agent-062ca9)

#ARTEX #agentic_AI_threats #data_extortion #credential_theft #cloud_security #threat_intelligence