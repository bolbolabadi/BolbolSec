# State-Aligned Hacktivists Target Water and Power OT — but 2026 Claims Still Outrun Evidence

![State-Aligned Hacktivists Target Water and Power OT — but 2026 Claims Still Outrun Evidence](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-f75a0df6c5-State-Linked-Hacktivists-Target-Water-and-Power-Systems-as-Cyber-Threats-Rise-Ahead-of-2027.webp/Featuredimage)

## What the reporting actually establishes

This is not a vulnerability disclosure. It is a threat-landscape report published by [Cybersecurity News](https://cybersecuritynews.com/state-linked-hacktivists/) on 31 December 2026, summarizing Flashpoint's 2026 threat intelligence review published on 30 December. The item contains no CVE, no vendor advisory, no firmware or product version identifiers, and no detection indicators that defenders can operationalize directly.

The affected surface is described at category level: internet-facing programmable logic controllers (PLCs), water treatment and wastewater utilities, power generation infrastructure, and food cold-storage systems. Geographic claims span Europe, the United States, and Australia. Because no controller manufacturer, model, or firmware baseline is disclosed, asset-specific mapping would require independent inventory and scanning rather than reliance on this report alone.

## Actors, claims, and attribution quality

Three actor clusters appear in the reporting:

- **NoName057(16)** — described as a pro-Russian group whose activity is characterized as a largely low-impact DDoS campaign, continuing after it recovered from Europol's July 2025 Operation Eastwood takedown.
- **Z-Pentest Alliance** — named as a partner with which NoName057(16) issued additional claims of industrial intrusions. The two clusters named water-treatment facilities, power-generation infrastructure, and food cold-storage systems in Europe, the United States, and Australia, according to the report.
- **CyberAv3ngers** — described as an Iranian-affiliated industrial-targeting campaign flagged in an April federal warning for targeting internet-facing PLCs. After July attacks affecting more than 100 U.S. water systems, competing channels using the CyberAv3ngers name issued contradictory statements, which the report says made responsibility harder to determine.

Flashpoint cautioned that the claimed breaches and claimed physical effects were not necessarily independently verified, according to the report. The report also notes that authorities had not publicly attributed the July campaign to a named group. That is the central analytic caveat: a group's screenshot demonstrates a claim, not control of plant equipment.

## Timeline as reported

- **July 2025:** Europol's Operation Eastwood takedown targeted NoName057(16); the group later recovered and continued its DDoS activity, according to the report.
- **April:** U.S. federal agencies warned that actors described as Iranian-affiliated were targeting internet-facing PLCs, pointing to the CyberAv3ngers industrial-targeting campaign and the risk of controllers being directly reachable online.
- **Starting July 27:** water and wastewater utilities in at least seven states reported attacks involving internet-facing industrial controllers, according to the report.
- **July attacks:** the campaign affected more than 100 U.S. water systems, as reported, with competing CyberAv3ngers channels issuing contradictory statements afterward.
- **30 December 2026:** Flashpoint published its year-end threat intelligence review.
- **31 December 2026:** Cybersecurity News published the summary article.

## Two attack classes that should not be merged

The reporting draws a distinction that matters operationally. A distributed denial-of-service (DDoS) attack floods an online service with traffic and can make a public website unavailable without touching plant equipment. An intrusion into operational technology (OT), the systems that monitor and control physical processes, is different: it can leave operators unable to see what equipment is doing or allow settings to be changed from a control room.

A screenshot posted by a hacking group cannot by itself establish that operators lost control or that customers lost service. The report states plainly that the evidence does not show confirmed outages rising in step with claims. NoName057(16)'s baseline activity sits in the DDoS category, which the report characterizes as low impact; the 2026 industrial claims cluster around OT access, where the consequences would be materially higher if verified.

## Malware, tooling, and the project-file finding

The same Flashpoint review noted destructive malware aimed at Iranian infrastructure but did not name the malware or connect it to the water and power incidents discussed in the same document. That should be treated as a separate finding rather than merged into the water and power narrative.

Separate research into Iran-linked industrial intrusions, cited in the report, found that the attackers likely used legitimate engineering software instead of custom malware. That is consistent with a PLC-targeting pattern in which engineering workstations and project files are the natural vector: abuse of vendor tooling leaves fewer malware artifacts than a bespoke implant, and signature-based detection is a weak control in that scenario.

The strongest verifiable artifact in the report is forensic: at least one organization found modified controller project files and differences in the logic that governs a physical process. An altered project file can show that a controller was changed; it cannot show who changed it. The report confirms at least one instance of this pattern but does not describe the physical result.

## Defender-relevant indicators and limits

The report does not provide network indicators, file hashes, malware names, or a list of affected controller vendors and models. The defender-relevant observations it does supply are:

- Internet-facing PLCs and industrial controllers as the described exposure surface.
- Modified controller project files and control-logic differences at at least one organization.
- July 27 reports from water and wastewater utilities in at least seven states.
- Claims affecting more than 100 U.S. water systems, alongside claims against water-treatment, power-generation, and food cold-storage systems in Europe, the United States, and Australia.
- Contradictory statements from competing channels using the CyberAv3ngers name, which lowers attribution confidence.

The supplied excerpt ends before the report's defensive-priority sentence is complete, so the mitigation points below are analyst inference from the exposure described, not a source quotation.

## 2027 outlook

Flashpoint expects pro-Russian hacktivist activity to continue into 2027 even if Russia's war against Ukraine moves toward a ceasefire or political settlement, according to the report. The review also expects Tehran to continue using hacktivist personas to obscure state involvement, according to the report. For defenders, that means the claim-to-fact gap will likely remain wide and may be exploited deliberately.

## Assessment

The real-world severity is best assessed as medium: critical-infrastructure targeting and at least one confirmed controller-logic alteration are significant, but the reporting does not confirm physical impact, customer loss of service, or a named public attribution for the July campaign. The item is strategic and contextual rather than tactical.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=state-aligned-hacktivists-target-water-and-power-ot-but-2026-cla-0ce3da)

#critical_infrastructure #operational_technology #hacktivism #PLC_security #water_utilities