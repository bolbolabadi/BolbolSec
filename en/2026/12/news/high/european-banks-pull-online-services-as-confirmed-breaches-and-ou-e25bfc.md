# European Banks Pull Online Services as Confirmed Breaches and Outages Hit Six Countries

![European Banks Pull Online Services as Confirmed Breaches and Outages Hit Six Countries](http://cms.therecord.media/uploads/Screenshot_2026_12_31_at_10_20_54_baa74fd010.png)

## Overview

A cluster of service shutdowns and confirmed security incidents at European financial institutions came to light in the final two weeks of December, with at least 18 banks in six countries restricting online services, according to reporting by The Record published on 31 December. The institutions involved range from large retail banks to a state-owned municipal payments processor and a consortium that operates IT systems for 223 Italian banks.

The report draws a clear line between two categories of disruption: institutions that have confirmed a security incident, and institutions that withdrew or limited services without reporting a breach. No authority has established a common cause across the countries involved, and the underlying technical mechanism of any single event has not been publicly described.

## Affected systems and users

| Country | Institution | Reported status |
|---|---|---|
| Netherlands | BNG Bank | Confirmed security incident; investigating whether unauthorised access occurred; portal unavailable until at least 31 December; processes allowance payments for about 95% of Dutch municipalities |
| Netherlands | NIBC | Closed its savings platform for a second time (Wednesday) |
| Netherlands | ASN Bank | Stopped opening accounts for new customers |
| Netherlands | NWB Bank | Limited payments to working days; stated it had not suffered a security incident |
| Malta | Bank of Valletta | Confirmed a cyber incident affecting the confidentiality of customer information; stated no unauthorised transactions identified |
| Germany | Hanseatic Bank | Reported an anomaly in its IT infrastructure caused by a third-party provider; incident affecting personal data of a limited number of customers |
| Italy | CSE (consortium serving 223 banks) | Confirmed a cyberattack over Christmas that blocked about five million customers of various online banking services |

Additional incidents disrupting banking services in France and Italy were attributed to third-party providers in the reporting, though those providers were not named. Several other European banks restricted services without reporting a breach.

The most direct impact on individuals fell outside the banking sector itself. Because BNG Bank handles allowance payments on behalf of almost every Dutch municipality, the outage left some local authorities unable to disburse welfare benefits and living allowances. Public broadcaster NOS reported that 116 residents of Wageningen, a university town in the east of the country, could not receive their weekly allowance. Some councils distributed cash, while others routed transfers through different banks.

In Italy, the CSE disruption affected approximately five million customers across multiple institutions, including the country's largest banks — a scale that points to shared infrastructure rather than the compromise of a single lender.

## How it was detected

Reporting provides only limited detail on detection. Hanseatic Bank said it discovered an anomaly in its IT infrastructure in the preceding week and traced it to a third-party provider. BNG Bank confirmed a security incident but said it was still investigating whether its systems had been accessed without authorisation. Bank of Valletta confirmed an incident affecting the confidentiality of customer information and said it had found no unauthorised transactions. CSE confirmed the attack on its systems over the Christmas period.

No forensic detail, indicator of compromise, log artefact or attacker technique was disclosed for any of these events.

## The response

Response measures described in the reporting are operational containment rather than remediation of a known defect:

- BNG Bank kept its portal offline and stated it would remain unavailable until at least 31 December, acknowledging that the outage had far-reaching consequences for its customers and for people who depend on their payments.
- CSE planned to suspend online services until 4 January, according to La Repubblica.
- NIBC closed its savings platform for a second time; ASN Bank halted new account opening; NWB Bank restricted payment processing to working days.
- Municipalities worked around the Dutch payment outage by handing out cash and by arranging transfers through alternative banks.

No patch, signature, configuration change or root-cause fix has been published, because no technical root cause has been identified publicly.

## Confirmed versus unconfirmed causes

**Confirmed by the institutions concerned:** BNG Bank has confirmed a security incident but not that unauthorised access took place. Bank of Valletta has confirmed an incident affecting the confidentiality of customer information. Hanseatic Bank has confirmed a cyber incident affecting personal data of a limited number of customers and attributes the anomaly to a third-party provider. CSE has confirmed a cyberattack that blocked around five million customers.

**Unconfirmed or contested:** The cause of the events is not established in any case. CSE chief executive Vittorio Lombardi told Quotidiano Nazionale that the attack came "via AI from sites in Singapore and the Far East" — an executive assertion for which no technical mechanism or corroborating evidence has been published, and one that should be treated cautiously given the absence of forensic detail. Other incidents in France and Italy were blamed on third-party providers, none of which has been named.

**No linkage established:** The Dutch National Cyber Security Centre (NCSC) said it was "not clear" whether the incidents at Dutch banks were connected, and no authority has tied the disruptions across Europe together. Aggregating these events into a single campaign is not supported by the available evidence.

## Official statements and regulatory context

The disruptions emerged against a backdrop of official commentary on the threat tempo facing financial institutions.

Bank of England Governor Andrew Bailey, in a letter to the chair of the British Parliament's Treasury Committee, warned that "frontier technology may also be used by malicious actors to perpetrate cyberattacks, including against the financial sector," and suggested that patching could become more frequent as AI uncovers more vulnerabilities.

Anneli Tuominen, a member of the European Central Bank's Supervisory Board, told Handelsblatt that banks had reported 90 cyber incidents to the ECB in 2026, twice the number recorded in the same period the previous year, and said: "It's clear that we must be prepared for attacks at a completely different speed and in a much higher volume."

In Rome, the Italian government convened the country's intelligence agencies and its National Cybersecurity Agency after recording 1,422 cyber incidents between 1 October and December, according to the reporting; the excerpt does not state the closing date of that count.

## What is not known

The critical gaps are substantial. The identity of the third-party providers involved in the French, Italian and German events has not been disclosed. The access vector in each confirmed breach is unknown. Whether BNG Bank experienced unauthorised access remains under investigation by the bank itself. There is no published forensic basis for the Singapore and Far East attribution. And no technical indicators have been released that would allow defenders elsewhere to hunt for related activity.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=european-banks-pull-online-services-as-confirmed-breaches-and-ou-e25bfc)

#EuropeanBanking #ThirdPartyRisk #BankingOutages #CyberResilience #FinancialSector #IncidentResponse