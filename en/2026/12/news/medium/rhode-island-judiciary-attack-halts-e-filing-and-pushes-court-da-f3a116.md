# Rhode Island Judiciary Attack Halts E-Filing and Pushes Court Dates to January 6

![Rhode Island Judiciary Attack Halts E-Filing and Pushes Court Dates to January 6](http://cms.therecord.media/uploads/Providence_county_courthouse_Rhode_Island_1_ebada5c62c.jpg)

## What happened

The Rhode Island Judiciary is operating under an emergency posture after a cyberattack disrupted core court technology services. According to reporting by Recorded Future News, the incident began on Sunday, December 27 and took down the judiciary's website, its email platforms and its electronic filing systems.

The disruption was serious enough that the court's Chief Justice issued an executive order suspending court dates until January 6. The suspension applies to the state's Supreme Court, Superior Court, Family Court, District Court and Workers' Compensation Court. The Rhode Island Traffic Tribunal is not covered by the order.

Alongside the cancelled appearances, the public portal that provides access to court documents is inaccessible, and the platform used to communicate with jurors is down.

## Affected systems and users

The confirmed technical footprint is availability-focused and spans several distinct services:

- **Public-facing judiciary website** — offline.
- **Email platforms** — disrupted.
- **Electronic filing (e-filing) systems** — unavailable, blocking normal submission and processing of court documents.
- **Public court-document portal** — inaccessible to the public and to practitioners who rely on it for case information.
- **Juror communication platform** — down, disrupting summons and reporting instructions.

No commercial product, vendor, operating system or version has been named in connection with the incident, and no vulnerability identifier has been published. The affected surface is described in operational terms only: judicial IT services rather than a specific software product.

The human impact is broad. Litigants, attorneys, witnesses, jurors and court staff all depend on the suspended and disrupted services. A lawyer in Rhode Island told Recorded Future News that an alternate recording system was being used to track people who are detained across the state — an indication that continuity workarounds were in place for at least some detention-related functions, while normal systems were not functioning.

## How it was detected

The source material does not describe how the intrusion was detected. It states when the incident began — Sunday, December 27 — and describes the resulting service outages, but it does not disclose whether the disruption was identified through monitoring, through system failure, through a third-party notification, or by other means. No indicators of compromise, malware family, command-and-control detail or initial access vector have been released.

## The response

The confirmed response measures are operational and procedural rather than technical:

1. The Chief Justice issued an executive order suspending court dates until January 6 for five courts.
2. Courts were kept open for emergency matters. A court spokesperson said: "Courts have been and will continue to be open and able to address emergency matters, as well as matters impacting liberty interests and public safety."
3. Federal agencies and private-sector experts were brought into the recovery effort, according to the judiciary's statement.
4. An alternate recording system was used to track detained individuals, per a local attorney.

No information has been published about containment steps such as network isolation, credential rotation, forensic imaging, backup restoration timelines, or data-breach notification. No affected-population count has been given.

## Confirmed versus unconfirmed

**Confirmed by the judiciary or reported as fact:**

- A cyberattack began on Sunday, December 27.
- The website, email platforms and e-filing systems were taken down.
- Court dates were suspended until January 6 for the Supreme Court, Superior Court, Family Court, District Court and Workers' Compensation Court, but not the Traffic Tribunal.
- The public document portal and juror communication platform were unavailable.
- Courts remained open for emergency and public-safety matters.
- Federal agencies and private-sector experts are involved in recovery.

**Unconfirmed or unknown:**

- Whether the incident is a ransomware attack. State officials did not respond to questions on this point.
- Whether any data was exfiltrated, whether personal information was exposed, and how many people may be affected.
- Whether a ransom was demanded or paid.
- The identity of the attacker. No hacking group had claimed responsibility as of Wednesday.
- The initial access vector and the specific systems or software compromised.

## Context: a pattern, not a proven link

The report notes that Rhode Island's state government dealt with a wide-ranging ransomware attack in the prior year that had a severe impact on state services, and that several other court systems have recently been hit. A September cyberattack on Arizona's court system exposed sensitive information belonging to more than 1.3 million people, including thousands of children in foster care. Cook County, Illinois — the second-most-populous county in the United States — said systems used by its Circuit Court were disrupted after a cyberattack on Thanksgiving, and the court spent weeks recovering.

Those references are background. The available material does not establish any connection between those events and the Rhode Island incident, and no attribution should be inferred from the pattern alone.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=rhode-island-judiciary-attack-halts-e-filing-and-pushes-court-da-f3a116)

#Rhode_Island_Judiciary #ransomware #court_systems #public_sector_security #incident_response