# France Pulls Tax and Licence Services Offline as Cyberattacks Reach 'Unprecedented' Scale

![France Pulls Tax and Licence Services Offline as Cyberattacks Reach 'Unprecedented' Scale](http://cms.therecord.media/uploads/ANSSI_9afa0eb9cf.jpg)

## What happened

France's tax authority, the DGFiP, took its online taxpayer services offline and kept them suspended until January 5, citing a surge in cyberattacks against public and private sector institutions. During the closure, individual taxpayers and businesses could not reach their personal or business accounts and could not download administrative forms. The authority said "tolerance measures" would apply to procedures and payments delayed by the outage.

Separately, Interior Minister Laurent Nuñez confirmed that the government was suspending driver's licence applications following an intrusion into France Titres, the agency responsible for issuing passports, identity cards and driving licences. According to the reporting, this is the second intrusion at France Titres in the same year; an earlier breach in April was estimated by the Interior Ministry as potentially affecting 11.7 million accounts.

The tax authority also confirmed an intrusion into France's land registry website, detected on December 23, which it said resulted in user data being compromised, including account details and records of land parcels, buildings and their owners. It stated that personal and business tax accounts were not affected.

In a Christmas Eve statement, the Interior Ministry said it was also suspending the system used to manage officials' work phones after the national cybersecurity agency detected suspicious connections that allowed access to email inboxes. Most of the affected devices belonged to administrative staff, it said, and the police and gendarmerie operational systems were described as unaffected.

Over the same Christmas period, attacks were reported against other French public institutions, including the National Assembly's website.

## Affected systems and users

The affected surface, as described in the reporting, consists of named government services rather than vendor products:

- **DGFiP online tax services** — personal and business tax accounts, and downloadable administrative forms, unavailable to taxpayers for the duration of the suspension.
- **France Titres** — the driver's licence application process, suspended; the agency also handles passports and identity cards, though the reporting does not state that those processes were halted.
- **The land registry website** — user account details and records of land parcels, buildings and their owners compromised in the December 23 intrusion.
- **The National Assembly website** — reported as targeted during the Christmas period; the source gives no detail on impact.
- **An Interior Ministry system for managing officials' work phones** — suspended after suspicious connections were detected; access to email inboxes was reported, with police and gendarmerie operational systems said to be unaffected.

The users affected are therefore taxpayers, driving licence applicants and holders of land registry records, plus administrative staff whose work-phone management infrastructure was involved. The reporting provides no estimate of how many records were exposed in the land registry incident, and the figure of 11.7 million accounts refers to the earlier April breach at France Titres, not to the current wave.

No affected product, platform, version number or firmware level is named anywhere in the reporting. No CVE identifier appears, and the source does not describe how any of the systems were breached.

## How it was detected

Detection details are thin and differ by incident. The land registry intrusion was reported as detected on December 23, but the source does not describe the detection mechanism. The suspension of the officials' work-phone management system followed the national cybersecurity agency identifying suspicious connections that permitted access to email inboxes — the only detection path characterised in the reporting. The driver's licence suspension was announced by the Interior Minister after an intrusion at France Titres was established; the source does not say how that intrusion was found.

No indicators of compromise, malware family, initial access vector or detection signature are provided.

## Response

The response described is precautionary and organisational rather than technical:

- **Service suspension.** Prime Minister Sébastien Lecornu framed takedowns as a deliberate trade-off: when an attack is detected, certain digital services are suspended temporarily as a precaution while vulnerabilities are fixed and the attack is prevented from spreading.
- **Tolerance measures.** The DGFiP said it would apply leniency to procedures and payments delayed by the closure.
- **Suspension of work-phone management.** The Interior Ministry halted the system used to manage officials' work phones after the suspicious connections were detected.
- **Investigation.** No suspected perpetrator has been publicly identified, and prosecutors have opened an investigation into the incident.
- **Prior policy measures.** Lecornu referenced an action plan including €200 million ($211 million) in cybersecurity funding and a digital authority reporting directly to him, plus a November-announced requirement that every ministry dedicate at least 5% of its digital budget to security.

France's Cyber Crisis Coordination Center — which brings together the national cybersecurity agency, military cyber command and intelligence services — had separately warned of a rise in AI-driven incidents and called on organisations to apply basic security measures immediately to reduce the exposure of their systems and the impact of attacks.

## Confirmed versus unconfirmed

**Confirmed by officials, per the reporting:** the DGFiP suspension of online services until January 5 and the planned tolerance measures; the Interior Ministry's suspension of driver's licence applications; the land registry intrusion detected on December 23 and the compromise of user data including account details and property-ownership records; the statement that personal and business tax accounts were not affected; the suspension of the work-phone management system and the email inbox access; that police and gendarmerie operational systems were unaffected; that prosecutors have opened an investigation.

**Official characterisation rather than technical finding:** Lecornu's assertion that France faces a wave of attacks of unprecedented scale and intensity, and that artificial intelligence now enables attacks to be carried out on an industrial scale. The reporting supplies no evidence of specific AI tooling, no tooling names, no attribution and no technical mechanism behind that claim.

**Unconfirmed or unresolved:** who is responsible; how any of the systems were breached; the number of records exposed in the land registry incident; whether the various incidents are connected. The reporting also notes that less than three weeks before the land registry breach was detected, France's data protection regulator, the CNIL, had ordered the Ministry of Public Accounts — which is responsible for the tax authority — to improve its security within six months after uncovering "numerous shortcomings by the ministry in its security obligations." That sequencing suggests pre-existing control weaknesses, but the source does not establish causation, and it should not be read as a confirmed cause of any of these intrusions.

## Official statements

Lecornu said France is facing "a wave of cyberattacks of unprecedented scale and intensity," adding that artificial intelligence now enables attacks to be carried out on an industrial scale and that this is putting French cyberdefence capabilities and those of foreign partners under severe strain. He stated that when an attack is detected the government does not hesitate to suspend certain digital services temporarily as a precaution while vulnerabilities are fixed, and that such interruptions must be accepted because they prevent far greater damage. He had previously warned, in the context of the April France Titres breach, that France had recorded an average of three data breaches per day since the beginning of the year, and described the situation as "quite serious."

The Interior Ministry's Christmas Eve statement covered the work-phone management suspension and the scope of affected devices. The DGFiP commented on the service suspension and tolerance measures. No statement from a suspected or named threat actor exists, because none has been publicly identified.

## Timeline caveat

The source is timestamped 2026-12-31, while the article body refers to events around Christmas, a suspension running until January 5, and an April breach "this year" at France Titres without stating years explicitly. The precise calendar placement of these incidents should be verified against primary government and ANSSI publications before the item is used for timeline or trend analysis. The 11.7 million account estimate and the €200 million ($211 million) funding figure are reproduced as reported and cannot be independently confirmed from the supplied material.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=france-pulls-tax-and-licence-services-offline-as-cyberattacks-re-158755)

#France #public_sector_cybersecurity #data_breach #France_Titres #incident_response #AI_driven_attacks