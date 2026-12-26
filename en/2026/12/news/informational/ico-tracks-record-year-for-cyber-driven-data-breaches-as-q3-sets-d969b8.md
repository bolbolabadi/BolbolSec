# ICO Tracks Record Year for Cyber-Driven Data Breaches as Q3 Sets a New High

![ICO Tracks Record Year for Cyber-Driven Data Breaches as Q3 Sets a New High](ico-tracks-record-year-for-cyber-driven-data-breaches-as-q3-sets-d969b8.png)

## Executive summary

The UK's data protection regulator has published figures showing that 2026 is on course to become the worst year on record for cyber-related compromise of personally identifiable information (PII). Between January and September, the Information Commissioner's Office (ICO) logged **3,270 cyber incidents that resulted in breaches of personal data** — a total only 49 short of the standing annual record of **3,319**, recorded in 2023. Because the final quarter is not yet reflected in the count, that record is expected to fall.

The quarterly picture is the sharper signal. The ICO recorded **1,371 cyber incidents between July and September 2026**, the highest single-quarter total since its current record-keeping began in 2019.

This is regulatory statistics, not a vulnerability disclosure. No CVE, product version, vendor advisory or attacker infrastructure appears in the source, and the exposure it describes is organisational rather than tied to any technology stack. The two data points worth carrying forward are the trajectory of reported PII loss and the regulator's explicit repositioning of security as a board-level responsibility.

## The numbers

| Metric | Value |
|---|---|
| Cyber incidents causing personal data breaches, Jan–Sep 2026 | 3,270 |
| Current annual record (2023) | 3,319 |
| Gap to record, with Q4 still to count | 49 |
| Incidents reported in Q3 2026 (Jul–Sep) | 1,371 |
| Q3 2026 significance | Highest quarterly total since current records began in 2019 |

Announced on 18 December and reported by Infosecurity Magazine on 21 December 2026, the figures cover notifications made to the regulator. That is an important qualifier: every incident in the dataset has already crossed the threshold of a reportable personal data breach, meaning the count is a measure of realised harm to data subjects, not merely of attempted attacks.

## What the ICO says is driving it

The regulator ranked the causes of PII theft during the period as follows: **phishing first**, followed by its broad "other cyber incidents" category, then **ransomware**, then **malware**. No further granularity was published — there is no breakdown of phishing sub-types, no separate category for exploitation of unpatched software, no sectoral split, no organisation-size split, and no figures for the number of records or data subjects affected per incident.

That absence matters for anyone trying to use these numbers to prioritise spending. The dominant reported path to data loss is social engineering leading to credential or session compromise, but the second-largest bucket is a catch-all label that resists interpretation.

Ian Hulme, the ICO's group director for regulatory assurance and cyber, characterised the statistics as a warning to UK organisations and argued that resilience-building is the priority for the year ahead. His framing was notable for where it places responsibility: security, he said, is not purely an IT matter but a leadership one, with senior leaders expected to understand the threat, fund appropriate safeguards and be ready to act during an attack. He also attributed a large share of successful attacks to basic protections that were either absent or allowed to lapse, while acknowledging that no system can be made entirely risk-free.

## The enforcement context

The statistics did not arrive in isolation. In the week before the article, the ICO fined **NHS Dumfries and Galloway** following a series of security failings that led to the compromise of data on nearly **half a million people**. The findings the regulator cited are instructive because they describe failure modes rather than exotic attack technique:

- inadequate password security and no multi-factor authentication
- accounts holding access rights beyond what their role required
- monitoring too weak to detect anomalous activity, which continued unaddressed for days

Read alongside the phishing-first ranking, the case illustrates a coherent pattern: credentials obtained or reused, over-permissioned accounts widening the blast radius, and detection gaps extending dwell time. The aggregate trend and the individual enforcement action point at the same controls.

## Guidance the regulator has restated

The ICO used the release to reiterate a best-practice control set for protecting personal information:

- strong passwords combined with multi-factor authentication (MFA) or passkeys
- security updates applied in a timely manner
- effective vulnerability management
- identity and access management
- regular threat monitoring
- clear and tested incident response plans
- staff training so employees can recognise and report suspicious activity
- Cyber Essentials certification

These are programme-level controls, not remediations for a named defect. Nothing in this intelligence corresponds to a patch, workaround or detection signature.

## How to read the figures

Two interpretive caveats should accompany these numbers wherever they are cited.

First, the dataset is built from self-reported breach notifications. It therefore reflects reporting behaviour, regulatory awareness and sector-specific disclosure culture as much as it reflects underlying attack frequency. A rise in the count can mean more attacks, better detection, stronger reporting habits, or some combination — and the source does not attempt to normalise for any of these.

Second, the category taxonomy is coarse. "Other cyber incidents" as the second-largest bucket absorbs a great deal of unknown activity, and the absence of an explicit unpatched-software category means exploitation of known vulnerabilities cannot be quantified from this release even though the regulator's own guidance emphasises timely patching.

Neither limitation is discussed in the article itself; both are analytical considerations for anyone using the statistics downstream.

## What is not in scope

No product, operating system, application, appliance, firmware level or version range is implicated. No supply-chain or third-party component is identified. The reporting population is any UK organisation processing personal data, in any sector, on any stack. Any attempt to map this item onto a patchable asset class would be invention rather than analysis.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ico-tracks-record-year-for-cyber-driven-data-breaches-as-q3-sets-d969b8)

#ICO #data_breach #phishing #UK_data_protection #cyber_resilience #MFA