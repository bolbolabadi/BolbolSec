# Flashpoint 2026 Review: State-Aligned Threats and Critical Infrastructure Risk in 2027

![Flashpoint 2026 Review: State-Aligned Threats and Critical Infrastructure Risk in 2027](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-ba90bf31b3-State-Backed-Cyber-Threats.webp/Featuredimage)

# Flashpoint 2026 Review: State-Aligned Threats and Critical Infrastructure Risk in 2027

## Executive summary

Flashpoint's 2026 in Review, as relayed by the [GBHackers report](https://gbhackers.com/state-backed-cyber-threats/), is a strategic retrospective and forecast rather than a vulnerability disclosure. According to the report, geopolitical conflict drove hacktivist and state-linked activity through 2026, and Flashpoint expects similar dynamics in 2027 with greater risk to critical infrastructure. The material covers named actors and personas, claimed OT/ICS intrusions, influence operations, destructive wiper activity, control-system sabotage, cryptocurrency theft, and developer-toolchain compromise.

The source contains no CVE identifier, no vendor advisory, no affected product version, no patch, and no technical indicators such as hashes, domains, IP addresses, YARA rules, or Sigma rules. Its value is in sector exposure prioritisation and adversary-trend awareness, not in vulnerability ticketing. Where technical detail appears, it is at the level of capability and tradecraft: internet-exposed industrial systems, compromised routers used as relay infrastructure, malicious developer tooling, and abuse of AI coding assistant configurations.

## What Flashpoint assessed

According to the GBHackers report, Flashpoint's 2026 in Review was published on December 23, 2026. The assessment found that geopolitical conflict shaped hacktivist and state-linked cyber activity throughout 2026 and expects the same dynamics to continue in 2027, with a greater risk to critical infrastructure.

The report organises activity around several streams: China-aligned influence operations and state-sponsored intrusions; pro-Russian and pro-Russian-aligned hacktivism; Iran-aligned persona operations; and financially motivated or espionage-related campaigns. Attribution is presented as claims from named authorities or from Flashpoint's own assessment, not as established fact.

## Campaign timeline

| Date | Reported activity | Source framing |
|---|---|---|
| July 2025 | Europol-led Operation Eastwood takedown | According to Flashpoint, NoName057(16) later recovered from the takedown and continued retaliatory DDoS activity. |
| 2025 | Bybit theft of $1.5 billion | The report later identifies TraderTraitor as the unit behind this theft when discussing the Binance case. |
| December 2025 to July 2026 | Contagious Interview campaign | According to the report, the campaign compromised at least 30,000 devices in more than 100 countries. |
| February 28, 2026 | Iran-aligned activity surge after US-Israeli strikes | Researchers recorded more than 100 DDoS attacks against 110 organisations in 16 countries within days; most were low-impact or unverified. |
| March 2026 | Handala and Stryker | The US Department of Justice linked Handala to Iran's Ministry of Intelligence and Security (MOIS), according to the report; Handala is said to have wiped devices at medical technology company Stryker. |
| April 2026 | CyberAv3ngers warnings | The group drew US warnings, according to the report. |
| July 2026 | CyberAv3ngers and US water systems | The group was tied to attacks on more than 100 US water systems, though competing channels issued contradictory statements. |
| October 2026 | Binance theft and French refrigeration sabotage | The FBI attributed the roughly $6.3 billion cryptocurrency theft from Binance to TraderTraitor, according to the report. French authorities attributed refrigeration-controller sabotage at roughly 700 retail locations to the IRGC-linked Shahid Kaveh, although US intelligence reportedly had only low confidence in Iranian responsibility. |
| December 23, 2026 | Flashpoint publishes 2026 in Review | The vendor's year-end intelligence series. |
| December 31, 2026 | GBHackers publishes its report | Secondary reporting on Flashpoint's assessment. |

## Actors, attribution claims, and confidence

### China-aligned activity

According to Flashpoint, there was no significant self-identified pro-China hacktivism in 2026. Beijing instead relied on influence operations and state-sponsored intrusions. The Spamouflage network is said to have impersonated US voters before the midterm elections, although its personas drew little authentic engagement. Taiwanese authorities reportedly warned military personnel about a Facebook page suspected of mapping their social networks for future targeting.

Leaked CyberPeace documents are said to describe Expedition Cloud, a cyber range that simulates attacks on replicas of adversaries' energy and transportation infrastructure. Flashpoint also reported that UAT-7810 expanded an operational relay box network of compromised routers, giving other China-aligned groups infrastructure to hide behind. Flashpoint expects this preference for deniable operations to continue in 2027.

### Russia-aligned and pro-Russian hacktivism

According to Flashpoint, NoName057(16) recovered from the July 2025 Europol-led Operation Eastwood takedown and kept up a retaliatory DDoS campaign. Together with Z-Pentest Alliance, it increasingly claimed intrusions into OT and ICS environments. The claims covered water treatment, power generation, and food cold-storage systems across Europe, the United States, and Australia.

The report states that these claims were not necessarily independently verified, but characterises them as a shift in how the groups present their activity. The groups also deepened ties with pro-Iranian and pro-Palestinian hacktivists, which amplifies claims and complicates attribution. Flashpoint expects this to persist even if a ceasefire or settlement ends the war in Ukraine, because the groups will reframe their grievances.

### Iran-aligned activity

According to the report, Iran-aligned activity surged after the US-Israeli strikes on February 28, 2026. Researchers recorded more than 100 DDoS attacks against 110 organisations in 16 countries within days, most of which were low-impact or unverified. More serious operations came from personas fronting state entities.

The US Department of Justice linked Handala to Iran's Ministry of Intelligence and Security (MOIS), according to the report. Handala is said to have wiped devices at medical technology company Stryker in March. CyberAv3ngers drew US warnings in April and was tied to attacks on more than 100 US water systems in July, though competing channels issued contradictory statements. Ababil of Minab claimed the Los Angeles Metro breach and was later linked to MOIS-associated Black Shadow.

French authorities attributed the October sabotage of refrigeration controllers at roughly 700 retail locations to the IRGC-linked Shahid Kaveh, although US intelligence reportedly had only low confidence in Iranian responsibility. Flashpoint expects Tehran to keep using personas to obscure state involvement, with internet-exposed industrial systems remaining prominent targets.

### Financial and espionage operations

The FBI attributed the roughly $6.3 billion cryptocurrency theft from Binance in October to TraderTraitor, the unit behind the $1.5 billion Bybit theft in 2025, according to the report. Authorities and stablecoin issuers froze or recovered a significant portion of the assets.

The Contagious Interview campaign compromised at least 30,000 devices in more than 100 countries between December 2025 and July 2026, according to the report. It used malicious plugins, development environments, and AI coding assistant configurations. Operation Lonestar Roundup uncovered 187 laptops across more than 40 Texas residences, and Japan dismantled its first known laptop farm. The report also mentions Lazarus's Operation Dream Job targeting European entities, but the supplied text is truncated before the full sentence.

## Targeted sectors and geographies

The source describes affected surface in sector and asset-class terms rather than product-level terms. Named sectors and environments include water treatment, power generation, food cold-storage and refrigeration controllers, medical technology endpoints, Los Angeles Metro systems, cryptocurrency exchange infrastructure, and developer endpoints and toolchains.

Geographies named in the report include Europe, the United States, and Australia in the OT/ICS claims; 16 countries in the post-February 28 DDoS wave; more than 100 countries in the Contagious Interview campaign; Taiwan in the warning about suspected social-network mapping; Japan in the laptop-farm disruption; and Texas in Operation Lonestar Roundup.

No affected products or versions are specified. No vendor, product name, firmware level, or version range is given for any intrusion or sabotage event described.

## Malware, infrastructure, and tradecraft

The source names campaigns and infrastructure sets but does not provide malware hashes, payload names, domains, IP addresses, or detection rules. Reported infrastructure and tradecraft include:

- UAT-7810's operational relay box network built on compromised routers, described as deniable infrastructure for other China-aligned groups.
- Spamouflage personas used for influence operations, including impersonation of US voters.
- Expedition Cloud, a cyber range described in leaked CyberPeace documents as simulating attacks on replicas of adversaries' energy and transportation infrastructure.
- Personas fronting state entities in Iran-aligned activity, including Handala, CyberAv3ngers, Ababil of Minab, Black Shadow, and Shahid Kaveh as named in the report.
- Contagious Interview's use of malicious plugins, development environments, and AI coding assistant configurations.
- Laptop farms, including the Japan disruption and the 187 laptops found across more than 40 Texas residences in Operation Lonestar Roundup.
- Recruiting-themed targeting associated with Lazarus's Operation Dream Job, though the supplied text is truncated.

## Impact assessment

The report describes several impact patterns. First, availability disruption: DDoS against public-facing services and, in the claimed OT/ICS cases, against operational technology supporting water treatment, power generation, and cold storage. Second, destructive wiper activity: the Handala and Stryker incident is described as device wiping, which destroys data and endpoint function rather than stealing it. Third, control-system tampering: the French refrigeration-controller sabotage attributed to Shahid Kaveh is the most consequential class in the report because manipulated cooling setpoints in retail food storage carry direct safety and spoilage implications. Fourth, financial theft: the Binance and Bybit cases illustrate billion-dollar crypto-sector losses, with partial recovery through freezing actions.

Attribution quality is also an impact surface. The report's emphasis on personas, operational relay boxes, and cross-movement hacktivist alliances means attribution confidence, and therefore the credibility of public attributions, can be degraded. The French and US confidence divergence on the refrigeration incident is a concrete illustration.

This article assesses severity as medium. The described activity is consequential and touches critical infrastructure, but the source is a secondary strategic review with hedged attribution, unverified OT/ICS claims, and no exploitable vulnerability or patchable defect.

## Defender-relevant indicators as reported

No technical indicators were published. The source provides no hashes, domains, IP addresses, YARA or Sigma rules, CVE identifiers, affected version ranges, or patches. The defender-relevant observables are behavioural and sector-level:

- Internet-exposed industrial systems remain a stated target preference for Iran-aligned personas.
- Compromised routers are used as operational relay boxes, providing reusable and deniable infrastructure.
- Malicious plugins, development environments, and AI coding assistant configurations appear in the Contagious Interview activity.
- Recruiting-themed lures and laptop farms appear in the Lazarus and Operation Lonestar Roundup context.
- Hacktivist OT/ICS claims are often unverified, and some channels issue contradictory statements.

## Confidence and limitations

Confidence in the report's specifics should be moderate at best. Several claims are explicitly hedged in the source: OT/ICS claims are not necessarily independently verified; US intelligence reportedly held low confidence on Iranian responsibility for the French refrigeration incident; and CyberAv3ngers channels issued contradictory statements. The sourcing is secondary, consisting of a news outlet relaying a vendor's year-end series rather than the primary Flashpoint publication.

The supplied text also contains a garbled passage around the NoName057(16) section and is truncated before the full Operation Dream Job sentence, so exact wording and possibly omitted detail cannot be relied upon. No CVE, affected version, patch, or technical IOC is present.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=flashpoint-2026-review-state-aligned-threats-and-critical-infras-3a0293)

#critical_infrastructure #OT_ICS #DDoS #hacktivism #state_sponsored_threats #threat_intelligence