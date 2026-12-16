# RadNet and DeepHealth Disclose Three Intrusions Affecting eRAD, Patient Data, and Clinical Services

![RadNet and DeepHealth Disclose Three Intrusions Affecting eRAD, Patient Data, and Clinical Services](http://cms.therecord.media/uploads/mri_radiology_curated_lifestyle_unsplash_242cf2a055.jpg)

## Overview

RadNet, a Chicago-based diagnostic imaging company, disclosed a series of three cyber intrusions affecting systems used by the company and its subsidiary DeepHealth. The incidents occurred in October, November, and December 2026, according to the company’s filings with the Securities Exchange Commission (SEC).

The three events involved separate technical surfaces: a vulnerability in eRAD radiology software, a compromised third-party server used for eRAD data exchange, and an intrusion into the cloud environment used by DeepHealth. Patient-data exposure was confirmed for the first two incidents, while RadNet said the impact of the third incident on patient information remained unclear.

RadNet described the activity as an increase in "AI-driven attempted cybersecurity intrusions." The available information does not explain how artificial intelligence was used or establish that AI created or introduced any of the weaknesses involved.

## Timeline and affected systems

### October: eRAD vulnerability exploited

RadNet said hackers exploited a vulnerability in eRAD, radiology software used by DeepHealth to help physicians automate diagnostic scans. The company did not disclose the nature of the weakness, its technical root cause, whether it could be exploited remotely, or whether access required valid credentials.

RadNet’s filings indicated that the incident likely exposed patient data. No affected eRAD versions, CVE identifier, patient count, or record categories were published.

### November: Third-party integration server breached

A second incident involved a third-party integration server used for eRAD data exchange in on-premises deployments. RadNet isolated the server and transferred some services to a different system.

The subsequent investigation found that patient data had been exposed. The company did not disclose how many people were affected or whether the exposed records were acquired, merely accessible, or encrypted.

### December: DeepHealth cloud environment targeted

RadNet reported a third attack involving the cloud environment used by DeepHealth. The company contained the incident by isolating the environment and taking certain services offline.

Those measures interrupted operations for a limited set of DeepHealth customers and disrupted some clinical and workflow operations at RadNet-owned and managed centers. RadNet said it was working directly with affected customers and centers to restore services safely. Its investigation was still ongoing, and the effect on patient information had not yet been established.

## How the intrusions were detected

The supplied reporting does not describe the specific detection methods, such as security monitoring, endpoint alerts, identity-provider logs, anomaly detection, or third-party notification. It is clear that RadNet became aware of each incident and initiated investigations.

For the November event, RadNet identified a breach involving the eRAD integration server. For the December event, the company detected unauthorized activity in the DeepHealth cloud environment and contained it through isolation. The available context does not establish how the October eRAD exploitation was first identified or whether any incident was discovered through responsible disclosure.

## Confirmed impact

RadNet confirmed or reported the following:

- Patient data was exposed during the investigation into the November integration-server incident.
- The October eRAD incident likely exposed patient data, according to the company’s filings.
- The December cloud incident caused limited service interruptions for some DeepHealth customers and certain clinical and workflow operations.
- RadNet isolated the compromised integration server and moved some services to another system.
- RadNet isolated the affected cloud environment and took certain services offline.
- The company engaged cybersecurity incident responders.
- Overall company operations were not disrupted, and RadNet characterized the operational impact as limited to particular customers, solutions, and deployments.

A RadNet spokesperson said the three attacks "varied in nature, scope and impact" but declined to disclose the number of affected patients or customers.

## Unconfirmed and unresolved questions

Several important elements remain unconfirmed:

- The number of affected patients and customers is not known.
- The types of patient records exposed are not known.
- The scope of possible exposure in the December cloud incident remains under investigation.
- The source does not establish whether all three incidents involved the same threat actor, initial-access infrastructure, identity system, or exploit chain.
- It does not explain whether AI was used for reconnaissance, vulnerability discovery, phishing, credential access, malware development, or data processing.
- No CVE identifier, affected-version list, proof of concept, or technical root-cause analysis is included in the available information.
- The reporting does not establish whether sensitive information was encrypted, whether credentials were exposed, or whether downstream regulatory notification or patient notification requirements were triggered.

Although RadNet operates 439 sites in the United States and dozens more across 50 countries through DeepHealth, the available information does not identify specific affected locations, deployments, or customer groups.

## Response and recovery

RadNet’s disclosed response included containment, service migration, external incident-response support, and customer coordination. The company said it was working directly with affected and potentially affected customers to assess implications, coordinate necessary actions, provide updates, and restore services safely.

These measures addressed immediate operational risk, but the source does not identify permanent remediation for a named vulnerability. Because no CVE or vulnerable software versions have been published, organizations operating related eRAD and DeepHealth deployments cannot use this report alone to determine whether they are running an affected release.

## Broader healthcare-security context

The incidents occurred as healthcare organizations continued to face a high volume of security incidents and regulatory disclosures. The source notes that more than 1.8 million people had sensitive information leaked following an attack on MPOWERHealth, while nearly 2 million patients were affected by an attack on Proliance Surgeons. Those separate cases provide context for the sensitivity of healthcare data, but they do not establish any link to the RadNet and DeepHealth incidents.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=radnet-and-deephealth-disclose-three-intrusions-affecting-erad-p-163a46)

#RadNet #DeepHealth #eRAD #HealthcareCybersecurity #PatientData #CloudSecurity