# Xchanging Italy Breach Exposes Customer Data Across 30 Financial Firms — What Is Confirmed, What Is Not

![Xchanging Italy Breach Exposes Customer Data Across 30 Financial Firms — What Is Confirmed, What Is Not](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-f1270a907b-Hackers-Steal-Customer-Data-in-Cyberattack-on-Xchanging-Italy-Affecting-30-Italian-Financial-Firms.webp/Featuredimage)

## Executive summary

A cyberattack on **Xchanging Italy**, the Italian arm of U.S. services group **DXC Technology**, exposed customer records held on behalf of approximately **30 Italian financial firms**, including banks, brokers and asset managers. The reporting originates with Reuters on December 30, 2026, citing a person familiar with the incident, and was relayed by Cybersecurity News on December 31, 2026.

The intrusion window is given as late September and early October 2026. Affected institutions only began telling customers their data had been stolen in December — a gap of roughly two to three months. No initial access vector, malware family, exploited vulnerability or attacker identity has been disclosed by any named party.

This is a third-party data breach, not a product vulnerability. There is no CVE, no affected software build and no patch to reference. The analytically significant facts are organizational: concentration of regulatory-reporting data in a single outsourcer, the identity-data composition of what was copied, and the disclosure timeline.

## What happened

The clearest public account comes from Italian broker **Saxo SIM**, whose December 21 notice describes the mechanics inside the provider's network. According to Saxo SIM, Xchanging detected unauthorized access to a system used to exchange documents between **September 30 and October 2**. That system supports Saxo's submission of reports to regulators. During the breach, files containing personal data on some current and former customers were copied.

Saxo SIM stated that it found no evidence of unauthorized access to its own systems, and that the incident did not directly affect customer accounts or login credentials. As of December 21, the broker said it had no evidence that the copied data had been published or used for fraud. Its notice did not explain how the attackers gained entry.

Separately, **Eurizon**, the asset management arm of Intesa Sanpaolo, told a customer in a notice reviewed by Reuters that hackers stole personal data linked to mutual fund holdings from an unnamed subcontractor. Intesa said its own systems were not breached. The reporting does not state explicitly that the subcontractor named in Eurizon's notice is Xchanging Italy; the connection is an inference drawn from the clustering of the story, not a confirmed statement in the source.

## Affected systems and users

No product, platform or version string has been disclosed. The compromised asset is described only functionally: a document-exchange system used to transmit regulatory filings. The reporting does not establish whether it was commercial software, a managed file-transfer service or an internally built portal, and any claim to the contrary would be speculation.

The affected surface is therefore organizational rather than technical:

- Xchanging Italy's document-exchange infrastructure, used by client firms to submit regulatory reports.
- Customer records held by roughly 30 downstream institutions that had placed data in that shared workflow.
- Indirectly, the retail and institutional customers of those firms whose personal records sat in the copied files.

Named entities in the reporting are **Deutsche Bank's Italian operations**, **Eurizon** and **Saxo SIM**. The regulator has not confirmed the number of firms affected, and the total number of individuals whose data was stolen remains unknown.

## Data exposure profile

Saxo SIM's notice enumerates the fields that may have been taken: names, dates of birth, Italian tax identification codes, home addresses, and identity document types and numbers. The broker noted that the combination varied by individual. The reporting does not establish what was copied from other firms' files.

Notably absent from the described exposure are account balances, transaction histories and authentication secrets — consistent with Saxo SIM's statement that customer accounts and login credentials were not directly affected. That distinction matters: it lowers immediate account-takeover risk for the named broker's clients while leaving identity-abuse risk intact, since identity document numbers paired with tax codes, birth dates and addresses are the standard substrate for identity fraud and for defeating knowledge-based verification in account opening and customer service channels.

## How it was detected

The reporting does not describe the detection method. What is stated is that Xchanging detected unauthorized access to the document-exchange system during the September 30 to October 2 window. Whether detection came from monitoring, a third-party alert, an internal review or another source is not disclosed. No indicators of compromise, log artefacts or attacker tooling have been published, and nothing in the reporting supports technical detection content or a product advisory.

## Response

- **Xchanging Italy / DXC Technology:** did not respond to Reuters' requests for comment.
- **Saxo SIM:** issued a customer notice on December 21 describing the access window, the categories of data involved, and the absence of evidence of misuse or of compromise to its own systems.
- **Eurizon / Intesa Sanpaolo:** notified at least one customer; Intesa stated its own systems were not breached.
- **Deutsche Bank:** declined to comment.
- **Italy's privacy regulator:** told Reuters it had been notified and was investigating. It did not comment on reported discussions about a joint announcement, and did not confirm how many firms were affected.

A source told Reuters that talks with the regulator about a joint announcement delayed customer notifications, and that the authority ultimately decided against a joint release. The regulator has not confirmed those talks. Independent of cause, affected individuals learned of the exposure months after the intrusion window closed.

## Confirmed versus unconfirmed

**Confirmed by named parties or direct reporting:**

- Xchanging Italy, owned by DXC Technology, experienced unauthorized access to a document-exchange system used for regulatory filings.
- The access window described by Saxo SIM is September 30 to October 2; the broader incident is reported as late September to early October 2026.
- Files containing personal data on some current and former customers of at least one client firm were copied.
- The data categories in Saxo SIM's files could include names, dates of birth, Italian tax identification codes, addresses and identity document numbers.
- Intesa Sanpaolo states its own systems were not breached.
- Italy's privacy regulator was notified and is investigating.

**Unconfirmed, attributed to sources, or unknown:**

- The exact number of affected firms (approximately 30, per a source cited by Reuters; not confirmed by the regulator).
- The total number of affected individuals (unknown).
- The initial access vector and whether any vulnerability was exploited (undisclosed).
- The identity and motivation of the attackers (undisclosed).
- Whether any victim received extortion contact (not addressed in the reporting).
- Whether the unnamed subcontractor in Eurizon's notice is Xchanging Italy (inference, not confirmed).
- Whether systems or clients outside Italy were involved (not addressed).
- Whether the copied data has been published or misused (as of December 21, Saxo SIM had no evidence of either — a point-in-time observation, not a durable assurance).

## Regulatory context

The reporting places the incident alongside other third-party exposures — the Fidelity International breach via a customer email platform, and incidents involving Visa, Mastercard and JPMorgan Chase — to make a structural point: a firm's own perimeter can hold while records held by a supplier are lost.

The EU's **Digital Operational Resilience Act** requires financial firms to keep a record of their IT service contracts and to manage the risks those providers create. In practice, that obligation points at questions the public reporting does not answer for most of the affected firms: which supplier held which data category, how much identity-document content was placed in routine regulatory submissions, and what notification timelines were contracted.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=xchanging-italy-breach-exposes-customer-data-across-30-financial-9f8e98)

#Xchanging #data_breach #third_party_risk #DORA #financial_services #Italy