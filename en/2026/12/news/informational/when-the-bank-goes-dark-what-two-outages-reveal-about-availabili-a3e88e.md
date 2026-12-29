# When the Bank Goes Dark: What Two Outages Reveal About Availability Risk — and Why Deposit Insurance Won't Help

![When the Bank Goes Dark: What Two Outages Reveal About Availability Risk — and Why Deposit Insurance Won't Help](https://securityboulevard.com/wp-content/uploads/2026/12/when-your-bank-goes-offline-1024x538.jpg)

## Executive summary

Two bank outages, neither of them a cyberattack, both instructive. On 16 November 2026, customers of JPMorgan Chase found transactions stalling, and the disruption spread to account holders at other institutions wherever a payment routed through Chase. The bank's position, reported via AP (carried by OPB), was that the event was not cyber-related and stemmed from a software bug in an on-premise hardware system; FOX 5 New York reported transactions processing normally again by that evening. Earlier, in January 2025, Capital One customers reported missing direct deposits. Capital One attributed the impact to a technical issue at a third-party vendor affecting some account services, deposits and payment processing across portions of its consumer, small business and commercial bank. That vendor, FIS, described an outage caused by a local area power loss and a hardware failure, and stated it was not a cyberattack. Capital One later reported account functionality restored for all customers, several days after the problem was first flagged.

There is no CVE here, no advisory, no patch. What this material carries is availability and concentration risk — and one underappreciated control surface: the pre-set limits that decide whether a debit card still works while the bank behind it does not.

## What actually breaks, and why it differs by channel

A retail bank is not a single system. It is a core ledger, a card authorization estate, a payments gateway, a mobile app, an ATM network, and a set of external suppliers — each capable of failing on its own. The failing component determines the symptom the customer experiences.

| Channel | Typical outage behavior | Underlying reason |
|---|---|---|
| App and website | Often first to degrade; stale or absent balances | The front end reads from systems behind it and surfaces old or no data when they slow |
| Debit card | May still authorize smaller purchases while larger ones decline | Card networks can approve on the issuer's behalf within limits the issuer set in advance |
| Direct deposit | Paycheck arrives late or does not appear as pending | The bank must receive and post the incoming file; stalled posting leaves funds in transit |
| Autopay and bill pay | Payments execute late, twice, or not at all | Scheduled jobs run in batches; a stalled batch runs late or needs replay |
| Transfers and Zelle | Delays, including for customers at other banks | Any payment with the affected institution on one side waits for it |
| ATMs | May work, may cap withdrawals, may be unavailable | Depends on whether the terminal can reach the bank for a balance check |
| Branch and call center | Staff see the same broken state as the customer | Branches and contact centers run on the same core systems |

Two of these rows deserve separate treatment.

## Stand-in processing: the control surface nobody can see from outside

Visa's rules define a fallback mechanism called Stand-In Processing, which provides authorization services on an issuer's behalf when the issuer or its VisaNet processor is unavailable. According to the Visa Interlink rules, October 2026 edition, an issuer must establish stand-in processing parameters, including maximum purchase amount limits. The practical consequence is significant: whether a card keeps working during an outage is a function of thresholds the institution configured in advance, and those thresholds are not observable by the cardholder. A coffee purchase may clear while a larger transaction declines, and the customer has no way to predict which side of the line they land on. That asymmetry is the reason a second card from a *different* institution carries more resilience value than a second card from the same one — stand-in parameters and core systems are institution-specific.

For risk and resilience teams, the implication is that stand-in parameter review belongs in a periodic resilience control cycle rather than being treated as a set-and-forget configuration item.

## The concentration problem: when the supplier's power fails

The Capital One case is the more analytically useful of the two, precisely because the bank was not the root cause. A local area power loss and a hardware fault at FIS produced a multi-day degradation of deposit visibility at a top-tier US institution. The failure lived in the physical layer and in the supply chain, not in the bank's own software estate.

That reframes vendor risk. Supplier power redundancy and hardware fault tolerance sit in the same conversation as supplier software security, and the amplifier is concentration — how many institutions depend on the same processor for the same function. A single facility-level event at a shared provider can surface as a customer-facing incident across multiple brands simultaneously.

## What deposit insurance does not cover

Deposit insurance responds to institutional failure. It does not respond to operational stall. When a bank's systems freeze, the money is generally still there; what disappears is access — the app, the website, sometimes the card, sometimes the paycheck that was expected that morning. That gap is uninsured by design, and it is measured in days rather than dollars.

The documented customer-side posture is preparation before an incident rather than reaction during one: diversify card issuers rather than duplicating within one, understand that a missing direct deposit may be in transit and invisible rather than lost, and review autopay behavior for duplication or replay after an outage window closes.

## Where the attribution stops

Both named institutions affirmatively attributed their events to non-malicious causes, and nothing in this material indicates otherwise. That should be stated plainly, because the alternative would be fabrication.

It should also be qualified. "Not cyber-related" is a unilateral characterization by the affected party. In availability incidents, distinguishing a genuine software defect from a disruptive action can require time and forensic access to settle, and this material contains no independent technical corroboration in either direction. Confidence in the factual record as reported is moderate to high; confidence in the causal attributions is low to moderate.

A second open question: the source does not examine whether outages of this kind create exploitable windows — for example, phishing that trades on the premise that a bank is unreachable. Treating that as established would be unsupported. It remains an unaddressed question rather than a documented threat.

## Intelligence gaps

- The specific on-premise system and software component behind the 16 November 2026 Chase event are not identified.
- Timeline granularity for the Capital One/FIS event is limited to "January 2025" and "several days."
- Neither event is linked to a vulnerability disclosure or an affected-version matrix.
- The source references a compilation titled "Six Outages in Six Days" and a Chase incident record, but those URLs were not supplied in this context and could not be reviewed.

## Bottom line

This belongs in the availability and third-party resilience file, not the vulnerability register. Its lasting value is the concrete demonstration that a top-tier bank's customer-facing services can degrade for days because of a supplier's power and hardware fault, and the reminder that card availability during an outage is governed by issuer limits fixed long before the incident began.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=when-the-bank-goes-dark-what-two-outages-reveal-about-availabili-a3e88e)

#banking_resilience #operational_resilience #third_party_risk #payments_infrastructure #availability #VisaNet