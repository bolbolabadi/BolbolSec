# Sompo Japan Says Breach at Outsourced Survey Platform May Have Exposed 27.6 Million Records

![Sompo Japan Says Breach at Outsourced Survey Platform May Have Exposed 27.6 Million Records](sompo-japan-says-breach-at-outsourced-survey-platform-may-have-e-417c77.png)

## Executive summary

Sompo Japan Insurance has warned that a cybersecurity incident at a third-party service provider may have exposed up to **27.57 million customer data records**. The unauthorized access was to servers hosting Sompo's "i-entry" survey system, which is operated by **Scala Communications**, not by the insurer itself.

According to the reporting, the breach at Scala occurred on **December 4, 2026**. Sompo first announced a potential leak of customer information on **December 7, 2026**, and the detailed record-count breakdown was published in an update reported on **December 22, 2026**.

The incident is distinct from an earlier 2026 event at the same vendor: a breach disclosed on **October 7, 2026** affected the "i-ask" customer inquiry system, also operated by Scala Communications. The recurrence at one outsourced provider within roughly two months is the most consequential operational detail in the disclosure.

Sompo states that its internal systems were not compromised and that its investigation has so far found no evidence the exposed data has been publicly disclosed or misused. No ransomware group had claimed responsibility at the time of the reporting.

---

## What happened and when

| Date | Event |
|---|---|
| October 7, 2026 | Sompo discloses an earlier incident involving the "i-ask" customer inquiry system, operated by Scala Communications |
| December 4, 2026 | Breach occurs at Scala Communications affecting servers hosting the "i-entry" survey system |
| December 7, 2026 | Sompo announces a potential leak of customer information |
| December 22, 2026 | Updated disclosure reports the record counts and data categories potentially affected |

Both incidents involve web-facing applications that process customer-submitted data and are hosted and operated outside Sompo's own estate. The two events hit different applications — a survey system and a customer inquiry system — but share the same third-party operator.

There is no CVE identifier, product version, or patchable component associated with this event in the available reporting. This is a supplier-side data exposure, not a software vulnerability disclosure.

---

## Affected systems and users

**Organizations named:**

- **Sompo Japan Insurance** — one of Japan's largest property and casualty insurers, offering automobile, property, liability, and other non-life products. The reporting cites approximately 20,000 employees, 37,000 insurance agencies, $46 billion in total assets, and a reported 24% share of Japan's non-life insurance market.
- **Scala Communications** — the third-party service provider that operates the affected systems.

**Systems named:**

- **"i-entry"** — the survey system at the center of this incident.
- **"i-ask"** — the customer inquiry system breached in the October 2026 incident.

**Not identified in the reporting:** the application stack, hosting provider, framework, or any affected version number for either system. Any claim about the specific technical weakness would be speculation.

**Affected individuals:** Sompo customers whose data was held in, or submitted through, the "i-entry" survey environment. The company says customers confirmed to be impacted will be notified directly.

---

## What data may have been exposed

Sompo's update lists the following categories as potentially affected, totalling approximately 27.57 million records:

| Records | Data described |
|---|---|
| 11.62 million | Policyholder names, contact information, dates of birth, and insurance policy numbers |
| 2.39 million | Policyholder names, contact information, and policy numbers |
| 2.28 million | Insured individuals' names, contact information, and policy numbers |
| 960,000 | Free-text survey responses, potentially including health information |
| 3,000 | Other combinations of personal information |
| 620,000 | Records with unknown policy numbers |
| 9.7 million | Information that cannot identify individuals without cross-referencing Sompo Japan's database |

Two qualifications matter when reading these figures.

First, the unit is **records, not distinct individuals**. A single policyholder could appear in more than one category, so the number of affected people is likely lower than the headline total.

Second, the 9.7 million records described as not individually identifying are pseudonymous rather than harmless: they cannot be attributed to a person without cross-referencing Sompo Japan's own database, which means anyone holding internal reference data could potentially deanonymize them.

Sompo stated that **bank account information, credit card details, and Japanese national identification numbers were not exposed** in the incident.

---

## How it was detected

The available reporting does not describe how the unauthorized access was detected, how long it persisted, or whether the data was confirmed to have been exfiltrated. The disclosure timeline — breach at Scala on December 4, public announcement on December 7 — implies a short interval between detection and disclosure, but the source does not state what triggered the discovery or who identified it first.

These points remain unconfirmed and should not be assumed either way.

---

## Response

Confirmed elements of the response, per the reporting:

- Sompo published an initial announcement of a potential leak on December 7, 2026, followed by a detailed update reported on December 22, 2026.
- The company says it will notify customers confirmed to be affected directly.
- The investigation is described as ongoing.
- Sompo states that its internal systems were not compromised.
- Sompo states that, so far, its investigation has found no evidence that the exposed data has been publicly disclosed or misused.
- Following the October 2026 incident, Sompo says it reconsidered its security practices and asked Scala Communications to strengthen its security framework.

Not established in the reporting: whether the two incidents share an actor or a common access path, whether the corrective measures requested after October were implemented at Scala before December 4, and whether any regulatory filing beyond the public disclosure has been made.

---

## Confirmed versus suspected

**Confirmed by the company (as reported):**

- Unauthorized access to servers hosting the "i-entry" survey system, operated by Scala Communications.
- The date of the breach at Scala: December 4, 2026.
- The record counts and data categories listed above, described as *potentially* affected.
- That bank account information, credit card details, and Japanese national identification numbers were not among the exposed data.
- That Sompo's internal systems were not compromised.
- That no evidence of public disclosure or misuse of the data has been found so far.
- That the October 2026 incident involved the "i-ask" system at the same provider.

**Not confirmed / unknown:**

- The initial access vector and the specific weakness exploited.
- The duration of unauthorized access and whether data was exfiltrated.
- Whether the October and December incidents are related by actor or by infrastructure.
- Whether any data has been offered for sale, used in fraud, or otherwise circulated. The absence of a ransomware claim and the absence of observed misuse are not evidence that neither has occurred.
- The number of distinct individuals affected.

---

## Official statements

Sompo's published commitment, as quoted in the reporting: the company said it "will make every effort to strengthen further the security management frameworks of all external services we use and prevent recurrence."

That statement follows the company's earlier request, after the October 2026 event, that Scala Communications strengthen its security framework. The December incident occurred despite those efforts, a point Sompo's own disclosure acknowledges.

No statement from Scala Communications is included in the reporting, and no ransomware group had claimed responsibility for either incident at the time of writing.

---

## Why the second incident matters more than the first

A single breach at an outsourced provider is a vendor-risk event. A second breach at the same provider, in a different application, roughly two months after the client asked for security improvements, is a governance signal.

Two readings are plausible and the reporting does not resolve them. Either the corrective measures were insufficient or incompletely applied, or a common access path or persistence mechanism survived the first response and was reused against a second system. The fact that the two incidents involved different applications — "i-ask" and "i-entry" — leans toward broad access inside the provider's environment rather than a single vulnerable endpoint, but that is an inference, not a confirmed finding.

The wider pattern in the reporting's related coverage — breaches at KFC Japan, New Balance Japan, Casio (via Yotpo), OMEGA, and SBC Medical Group — places third-party operators of customer-data web applications among the more concentrated systemic risks for Japanese consumer-facing organizations.

---

## Impact assessment

The exposed field combination is well suited to impersonation: a name, a date of birth, contact details, and a valid policy number are exactly the attributes customer service workflows tend to accept as proof of identity. That makes targeted social engineering against policyholders the most plausible follow-on risk, alongside the sensitivity of the 960,000 free-text survey responses that may contain health information.

The absence of payment card data and Japanese national identification numbers limits direct financial fraud. However, the record volume, the presence of health-related free text, and the repeat-vendor dimension place the real-world impact above the low end of the scale, even though no misuse has been confirmed.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=sompo-japan-says-breach-at-outsourced-survey-platform-may-have-e-417c77)

#Sompo #data_breach #third_party_risk #PII_exposure #insurance_security #Japan_cybersecurity