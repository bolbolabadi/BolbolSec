# Fake IT Support Pretext Drives Reported 43.8 GB SynkLoader Data Theft

![Fake IT Support Pretext Drives Reported 43.8 GB SynkLoader Data Theft](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-a9e1ebdfbe-SynkLoader-Malware.webp/Featuredimage)

# Campaign overview

GBHackers Security reports that attackers used interactions presented as IT support to deliver multiple SynkLoader variants, establish access to staging and command-and-control infrastructure, and transfer approximately 43.8 GB of corporate data into cloud storage. Researcher Or Cohen tracked the activity from Nov. 20 through Dec. 10, 2026.

The available reporting identifies three confirmed intrusions at a single organization. Two other organizations showed apparent connections or lookups involving the same staging and command-and-control infrastructure, but the source does not describe them as confirmed compromises. The activity is therefore best described as a malware intrusion and data-exfiltration campaign rather than a vulnerability-specific exploitation event.

## Campaign timeline

- **Nov. 20, 2026:** The tracked activity began.
- **Dec. 10, 2026:** The researcher’s tracking window ended.
- **Dec. 31, 2026:** GBHackers Security published the report, with a listed publication timestamp of 13:29:45.000.

These dates describe the period observed by the researcher. The source does not establish when the broader campaign began, when each intrusion occurred, or whether malicious activity continued after Dec. 10.

## Actors and attribution

No named threat actor, criminal organization, state-sponsored group, or formal campaign alias appears in the available source. SynkLoader is identified as the malware family involved and should not be treated as the name of the operator behind it.

Or Cohen is identified as the researcher who tracked the activity. According to GBHackers Security, Cohen observed three confirmed intrusions at one organization and infrastructure overlap with two others. This supports campaign clustering at the infrastructure level, but it does not provide a basis for assigning the operation to a known threat group.

**Attribution confidence is low at the actor level.** The report does not provide malware samples, code analysis, operator artifacts, infrastructure ownership evidence, or other technical pivots that could support an actor assignment. Confidence in the general attack chain is moderate because the source describes concrete intrusions and infrastructure overlap, although the available material does not allow independent validation of the full chain.

## Targeted organizations, sectors, and geographies

The primary victim is described only as an organization holding corporate data. Three intrusions were confirmed at that organization. Two additional organizations exhibited connections or lookups associated with the same infrastructure, but the available reporting does not confirm that either organization was compromised.

No specific industry sector is identified. The available material also names no country, region, city, or other geography. It therefore cannot support conclusions about sector targeting, geographic focus, victim type, or a likely victim count beyond the one organization with confirmed intrusions.

The source also does not disclose the number of affected endpoints or users, the data categories accessed, or whether the three intrusions involved separate systems. Those details remain unknown.

## Malware and intrusion chain

According to the source, the reported sequence was:

1. Attackers initiated or continued contact with targets under the guise of IT support.
2. Multiple SynkLoader variants were delivered during the fake support interactions.
3. The malware communicated with staging and command-and-control infrastructure.
4. Approximately 43.8 GB of corporate data was transferred to cloud storage across the confirmed activity.

The precise delivery mechanism is not disclosed. The available reporting does not specify whether the victims received a download link, executable attachment, script, command, remote-access tool, or another payload format, nor does it state whether users were persuaded to execute the payload themselves.

The cloud destination is also unspecified. No cloud provider, storage account, domain, API endpoint, or authentication artifact is provided. The source characterizes the storage as attacker-controlled, but it does not describe how access was created, whether legitimate credentials were abused, or whether persistence in the cloud environment was established.

## Infrastructure and defender-relevant observations

The report identifies infrastructure overlap involving the same staging and command-and-control systems. Connections or lookups involving that infrastructure represent the principal observable indicator for scoping the two additional organizations. A lookup alone should not be treated as proof of malware execution or compromise because the source does not explain the distinction between its connection and lookup observations.

No usable indicators of compromise are disclosed. The available material contains no file hashes, domains, IP addresses, URLs, certificate details, file names, package names, mutexes, registry keys, command-line arguments, or YARA rules. As a result, exact block-list or detection-rule guidance cannot be derived from this report.

Other relevant behavioral observations include:

- Support-themed contact or interaction preceding malware delivery.
- Multiple SynkLoader variants associated with the same campaign.
- Communication with staging and command-and-control infrastructure.
- Large-scale outbound transfer of corporate data to cloud storage.
- A tracked activity window of Nov. 20 through Dec. 10, 2026.

## Impact assessment

The principal documented impact is loss of confidentiality. The source explicitly reports the theft of approximately 43.8 GB of corporate data, making this more consequential than a malware execution event without demonstrated data loss. The affected data categories are not disclosed, so the sensitivity of the information cannot be evaluated.

Potential organizational consequences include exposure of proprietary records, intellectual property, customer or employee information, operational material, or credentials if such data was accessible. Legal, contractual, notification, fraud, extortion, or follow-on access risks may follow depending on the data and the victim’s operating environment, but the source does not establish that any of those secondary outcomes occurred.

The absence of persistence details, privilege levels, endpoint counts, data categories, and evidence of continued access prevents a precise blast-radius assessment. The two infrastructure-linked organizations represent investigative leads, not confirmed additional data-loss victims.

## Intelligence gaps

This report should be handled as a limited malware-intelligence disclosure rather than a complete incident record. It does not identify a CVE, vulnerable product, affected software version, or technical root cause. There is also no vendor patch relevant to the described activity. The report’s informational severity reflects the absence of a vulnerability-specific exposure and the limited technical detail available, not an absence of potential harm to the victim.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=fake-it-support-pretext-drives-reported-43-8-gb-synkloader-data--c3f6a1)

#SynkLoader #SocialEngineering #DataExfiltration #CloudSecurity #ThreatIntelligence