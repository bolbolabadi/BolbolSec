# Quest Diagnostics Confirms Quanum Lab Services Manager Breach Exposed Data of 2.45 Million Patients

![Quest Diagnostics Confirms Quanum Lab Services Manager Breach Exposed Data of 2.45 Million Patients](quest-diagnostics-confirms-quanum-lab-services-manager-breach-ex-2a7c3a.png)

## What happened

Quest Diagnostics, one of the largest clinical laboratory companies in the United States, has confirmed that a data breach first disclosed in October 2026 exposed the personal and medical information of roughly 2.45 million individuals. The confirmation came in a Form 8-K filing with the U.S. Securities and Exchange Commission (SEC), reported on December 18, 2026.

The company states that it discovered on October 21, 2026 that a threat actor had gained unauthorized access to its Quanum Lab Services Manager (LSM) system. Quanum LSM is an online platform that healthcare providers use to order laboratory tests, retrieve patient test results and manage laboratory services — a provider-facing portal positioned directly on top of test-order and results data.

At the time of the October disclosure, Quest Diagnostics believed patient records had been exposed but had not yet established which categories of information were involved or how many people were affected. The December filing resolves part of that uncertainty: the company says the hacker accessed sensitive patient information, and that it "is notifying approximately 2.45 million individuals affected by this incident via direct mailed notices as required by law." The filing's reference to 2.5 million people appears alongside the more precise 2.45 million figure used for notification, a minor inconsistency in the reporting that most likely reflects rounding.

## Affected systems and data

The named affected system is Quanum Lab Services Manager (LSM), a proprietary Quest Diagnostics platform. No software product, version range or patch level has been identified, and the source does not state whether the platform is hosted in-house or by a third party, nor how many provider accounts were involved.

According to the filing as reported, the information exposed varies by individual and may include:

- Names, contact information, gender and dates of birth
- Social Security numbers
- Laboratory tests ordered, diagnosis codes and test results
- Health insurance plan names and group or member identification numbers

The affected population is the approximately 2.45 million individuals whose records resided in the platform. Because Quanum LSM is used by ordering providers, the security of provider-side accounts is a relevant secondary question, but the source does not disclose how many provider accounts were affected or whether any were compromised.

The combination of data elements is significant: Social Security numbers and dates of birth form the core of a U.S. identity-verification profile, while insurance member identifiers, order records, diagnosis codes and results supply what would be needed for medical identity theft or fraudulent claims. Diagnosis codes and test results are also sensitive in their own right, since they can reveal health conditions to parties an individual never chose to inform.

## How it was detected

Quest Diagnostics states that it identified the unauthorized access on October 21, 2026, and disclosed the incident in October 2026. The source does not describe the detection mechanism — whether it came from monitoring, an internal review, a provider report or an external tip — and does not indicate when the unauthorized access began. The roughly two-month gap between detection and a confirmed population count is consistent with the investigative timelines typical of large healthcare incidents, but it also means the true exposure window cannot be bounded from the available information.

## Response

Confirmed response measures described in the reporting:

- Direct mailed notices to approximately 2.45 million affected individuals, described by the company as required by law
- Notification of regulators
- Arrangement of complimentary identity monitoring services for affected individuals through Kroll
- A Form 8-K filing with the SEC disclosing the scope of the incident

Quest Diagnostics states that the incident has not materially disrupted its business operations and that it does not currently expect the breach to have a material impact. The source does not quantify remediation costs, legal exposure or anticipated regulatory penalties. No technical controls, credential resets, forced multi-factor authentication or platform changes are described in the available material, and no notification timeline is given beyond the mailing itself.

## Confirmed versus unconfirmed

**Confirmed by the company (per the SEC filing as reported):** unauthorized access to Quanum LSM; detection on October 21, 2026; approximately 2.45 million individuals being notified by mail; the categories of data potentially exposed; regulator notification; Kroll identity monitoring; no material disruption to business operations.

**Not disclosed or unknown:** the initial access vector; whether credentials were stolen, guessed or otherwise abused; whether multi-factor authentication was in place on the platform; whether the access was human-driven or automated; how long the actor had access before October 21, 2026; whether data was exfiltrated or only viewed; whether the affected records have appeared in criminal markets.

**Not alleged in the available material:** ransomware, extortion, public release of the data, or any attribution to a named threat actor. Nothing in the reporting indicates that follow-on fraud tied to this breach has been observed.

## Why the scoring metadata reads differently

Accompanying risk metadata rates this item as technical risk 0/100 and severity "informational," noting that no vulnerability records are linked and therefore nothing can be scored. That is accurate in a narrow sense: there is no CVE, no affected version, no proof of concept and no disclosed technical defect. The incident is better characterized as unauthorized access to a production healthcare application — plausibly through an abused or compromised account on a provider-facing portal, though the source does not confirm this. The absence of a scorable technical artifact does not reduce the harm potential for the 2.45 million individuals whose identifiers and clinical details were exposed.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=quest-diagnostics-confirms-quanum-lab-services-manager-breach-ex-2a7c3a)

#Quest_Diagnostics #Quanum_LSM #healthcare_data_breach #data_breach #identity_theft