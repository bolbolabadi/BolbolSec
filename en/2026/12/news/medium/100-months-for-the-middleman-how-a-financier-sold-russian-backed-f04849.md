# 100 Months for the Middleman: How a Financier Sold Russian-Backed SCADA Sabotage to the Highest Bidder

![100 Months for the Middleman: How a Financier Sold Russian-Backed SCADA Sabotage to the Highest Bidder](100-months-for-the-middleman-how-a-financier-sold-russian-backed-f04849.png)

## Executive summary

A hacker who served as financier and commercialization partner to a Russian state-aligned intrusion group has been sentenced to 100 months in U.S. federal prison, according to a Department of Justice press release reported by BleepingComputer on December 20, 2026.

The defendant, Artem Vladimirovich Revenskii, operated under the handles "Digit," "Digits," and "." Between February and October 2025, he worked with a group the reporting names **Sector16**, described as backed by the Russian government and focused on oil and gas infrastructure in the United States and various European countries. His role, per the DOJ, was not to break in himself but to bankroll the group's operations and help it sell its capabilities to third parties.

There is no vulnerability at the center of this story. No CVE, no product, no version, no patch. The relevant intelligence is about an actor, a monetization layer, and a targeting preference — and about what happens when destructive industrial capability is packaged for sale.

## What the case alleges

The criminal conduct described in the reporting splits into two distinct strands that share a defendant rather than an infrastructure.

### Strand one: funding and marketing ICS disruption

Revenskii reportedly met Sector16's leader in early 2025 and subsequently agreed to fund the group's attack operations and to help commercialize its hacking activity. According to the DOJ, he drafted an aggressive pitch for the group to present to prospective customers that emphasized its ability to cause **fires, explosions, and even loss of life** at targeted facilities.

That language should be read as marketing by the actors, not as a verified capability. It is nevertheless significant: it describes a market in which physical destruction at industrial sites is a product feature.

Two operational examples appear in the reporting:

- **Ukraine, October 2025.** Sector16 allegedly manipulated SCADA settings at a natural gas facility, triggering a critical system error. The stated objective was to cause at least $600,000 in damage; the source explicitly notes it is unclear how much of that was achieved.
- **United States.** The group is said to have compromised between four and seven SCADA systems, including at an oil and gas facility in North Dakota.

The attacks primarily targeted industrial control systems (ICS) and supervisory control and data acquisition (SCADA) environments.

### Strand two: credential-driven travel fraud

Between October 2024 and October 2025, Revenskii worked with accomplices — including members of a group referred to as **22C** — to make fraudulent hotel reservations using stolen credentials and payment information. He obtained and distributed a spreadsheet containing tens of thousands of credentials for travel booking websites.

Per the DOJ, a co-conspirator attempted to log in to victim accounts to check whether payment information was stored. Where credentials failed, brute-force guessing of common passwords was used. Bribed hotel employees forwarded proceeds from the fraudulent bookings. In parallel, Revenskii created fake travel websites that infected visitors with malware, giving him access to their computers and, by extension, their personal and financial information.

Authorities state the financial goal of the fraud scheme was around $150,000.

## Procedural posture

Revenskii has been in federal custody since November 2025. He pleaded guilty on May 14 to conspiracy to commit wire fraud, conspiracy to intentionally damage a protected computer without authorization, and aggravated identity theft.

## What is actually known about the tradecraft

The reporting is thin on mechanics, and that gap matters.

What the source supports: the ICS activity involved **direct manipulation of SCADA settings** rather than destructive malware or ransomware, producing a process-level fault. What it does not support: any statement about initial access, tooling, dwell time, or whether the settings changes were made through legitimate interfaces with valid credentials, through remote-access paths, or through an exploited software defect. There is no basis in the material for assuming a vulnerability was involved.

The fraud strand, by contrast, is well characterized and thoroughly commodity: large-scale credential reuse against travel portals, automated checks for stored payment methods, brute-force fallback against weak passwords, monetization through colluding insiders, and malware distribution via lookalike travel sites.

The link between the two strands is the person, not the infrastructure. Nothing in the reporting asserts that fraud infrastructure was used to reach energy-sector systems, and treating the two as a single campaign would be an unsupported inference.

The analytically interesting element is the **commercialization layer**. A brokered or franchise arrangement in which access and destructive capability are sold onward widens the potential victim set well beyond whatever targeting preferences the group itself holds.

## Affected surface

No products, vendors, or versions are identified anywhere in the source. The surface can only be described by sector and asset class:

- Oil and gas infrastructure in the United States and Europe
- ICS and SCADA environments at those facilities, including at minimum a U.S. oil and gas site in North Dakota and a Ukrainian natural gas facility
- For the fraud strand: consumer accounts on travel booking platforms, and visitors to fraudulent travel websites

Because no vendor, model, firmware, or protocol is named, no defensible statement can be made about which specific control-system products are exposed, nor about whether the intrusions relied on a software flaw, a misconfiguration, weak authentication, or insider access.

## Open questions

Several unknowns materially affect risk assessment and are not answered in the available material:

- How Sector16 obtained access to the SCADA systems
- Whether any exploited software defect exists and remains unpatched
- The identity of the prospective customers to whom destructive capability was pitched
- Whether the 22C credential corpus intersects with critical-infrastructure accounts

None of these are resolved by the reporting.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=100-months-for-the-middleman-how-a-financier-sold-russian-backed-f04849)

#ICS_SCADA #energy_sector #Sector16 #OT_security #cybercrime_prosecution #state_sponsored