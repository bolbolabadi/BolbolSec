# Krakow City Hall Pulls Its Systems Offline After December Cyberattack Cripples Municipal Services

![Krakow City Hall Pulls Its Systems Offline After December Cyberattack Cripples Municipal Services](http://cms.therecord.media/uploads/Krakow_Poland_ec19b40baf.jpg)

## What happened

Krakow, Poland's second-largest city, is working to restore electronic services after a cyberattack on its city hall IT environment. Mayor Lukasz Gibala acknowledged the incident publicly on X on Monday, writing that "Krakow is dealing with the aftermath of a cyberattack. We are working to restore electronic services and systems used to serve residents." According to city authorities, the attack itself occurred on 23–24 December; the report of the incident carries a publication timestamp of 28 December.

In a separate statement, the city said it had disconnected its IT infrastructure from the internet in order to protect data and prevent further damage. That containment decision is central to understanding the scale of the disruption: authorities stated that the vast majority of municipal IT systems remain technically operational, and that the service outages residents experienced were largely the result of the security measures introduced in response to the intrusion rather than of destructive activity inside the environment.

## Affected systems and users

The incident is an availability event concentrated on citizen-facing digital channels. According to the city, the following were affected:

- **Official documents and administrative acts** — issuance of documents, certificates and administrative decisions was disrupted.
- **Payments** — payment processing at municipal offices was impaired.
- **Communications** — contact with residents by email and telephone was degraded, to the point that the city asked residents to use traditional mail.
- **The mKraków mobile app** — residents lost the ability to pay for parking, access certain municipal benefit programmes, purchase public transportation passes, and check transit schedules through the app.

Residents were urged to visit municipal offices only for urgent matters. In practice, the city has temporarily regressed from digital service delivery to in-person and postal administration, with the associated queues, processing delays and interruption to parking and transit revenue collection.

No figure has been published for the number of residents whose records or personal data may have been involved. The source does not provide one, and none should be inferred.

## How it was detected and how the city responded

The source does not describe the detection mechanism — there is no statement about how or by whom the intrusion was identified, whether through internal monitoring, an external tip, or service failure. What is documented is the response sequence:

1. **Isolation.** The city severed its IT infrastructure from the internet to protect data and prevent escalation.
2. **Impact assessment.** Officials opened an investigation into whether residents' personal information was stolen, alongside checks for destructive activity. The city said it has so far found no evidence of data encryption or widespread data destruction.
3. **Service fallback.** Residents were directed to limit visits to municipal offices to urgent matters and to use traditional mail while email services were unavailable.
4. **Public communication.** The mayor's social media account and official city statements served as the disclosure channel.

The city has not provided a timeline for fully restoring its systems.

## Confirmed facts versus open questions

**Confirmed by the city:**

- A cyberattack occurred on 23–24 December against city hall systems.
- The city disconnected its IT infrastructure from the internet in response.
- Most systems remained technically operational; the disruption was largely attributable to the response measures.
- Document issuance, municipal payments, email and telephone contact, and the mKraków app were affected.
- No evidence of data encryption or widespread data destruction has been found so far.

**Unresolved or unconfirmed:**

- **Whether personal data was exfiltrated.** City hall stated: "At this stage, we do not have clear confirmation of whether, and to what extent, the information sent included residents' personal data. However, we cannot rule out this possibility."
- **Who is responsible.** No threat actor, sponsorship or motivation has been named.
- **How the intrusion was achieved.** No initial access vector, malware family, tooling or persistence mechanism has been disclosed.
- **Recovery timeline.** Not published.
- **Any link to other recent incidents in Poland.** Not established.

The absence of observed encryption is a positive indicator, but the city's own language explicitly leaves data theft open. Staging and exfiltration can precede ransomware encryption by a considerable margin, and no confirmation of safety has been issued.

## Broader context in Poland

The Krakow incident sits within a dense cluster of recent attacks against Polish organizations described in the same reporting. Poland's national electricity grid operator confirmed a cyberattack that forced it to temporarily take its corporate website offline; the company said its internal systems, electricity transmission infrastructure and electricity market data exchange systems were unaffected. Days earlier, cyberattacks hit two of Poland's largest energy companies, Orlen and Tauron — the Orlen incident disrupted fuel retail operations across several European countries, while the Tauron incident potentially exposed customers' personal information. In mid-December, Poland's government portal for businesses was taken offline following a cyberattack that potentially compromised the personal data of about 5,000 people. Earlier in the month, LOT Polish Airlines disclosed a data breach following a cyberattack on a third-party service provider handling passenger complaints and compensation claims.

The source states explicitly that it remains unclear whether these incidents are connected and who is behind them. Temporal clustering is not attribution, and no linkage should be assumed.

## What defenders of comparable environments should take from it

There is no CVE, product or version to act on here: the target was a municipal IT estate described only by function. The instructive element is the response pattern. Isolation bought protection at the cost of digital service delivery, and the exfiltration question remained open well after containment. For similar citizen-facing estates, an unresolved data-theft question is an open risk that requires continued hunting across identity, endpoint and backup tiers — not a closed finding once services come back online.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=krakow-city-hall-pulls-its-systems-offline-after-december-cybera-43e61a)

#Krakow #municipal_government #public_sector_security #incident_response #Poland_cyberattacks #data_breach