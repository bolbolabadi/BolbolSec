# Orlando Health Confirms ARTEX AI-Driven Cyberattack Took Systems Offline — Recovery Could Take Weeks

![Orlando Health Confirms ARTEX AI-Driven Cyberattack Took Systems Offline — Recovery Could Take Weeks](orlando-health-confirms-artex-ai-driven-cyberattack-took-systems-09bccd.png)

## What happened

Orlando Health, a healthcare delivery system operating across Florida, has confirmed that a disruption affecting its IT environment was caused by a cyberattack involving a tool it identifies as **ARTEX**, described in its own public notice as "an AI-enabled hacking tool affecting organizations worldwide." The organization states that on the evening of **December 20, 2026** it made a deliberate decision to take a set of technology systems offline in order to protect patients, staff and the organization itself.

The acknowledgement was published on Orlando Health's website and has been updated repeatedly since, including on **December 24**, **December 25** and **December 26, 2026**. The organization has framed the outage as a containment measure it chose to take, rather than an uncontrolled failure of its infrastructure.

There is no CVE identifier, no affected software version, and no vendor patch associated with this event. ARTEX is described as an offensive framework rather than a flaw in a specific product, so the incident is an availability and containment story rather than a vulnerability-disclosure story.

## Affected systems and users

According to the reporting, the affected surface is Orlando Health's own internally operated IT estate. Named systems include:

- **Epic** electronic health record (EHR) software, as deployed by Orlando Health. Nothing in the available material suggests Epic's software was the entry point; Epic is referenced as a system taken down and later scheduled for restoration.
- The **MyChart** patient portal, which was partially restored. Patients can currently view some of their health information, but appointment scheduling, bill payment and prescription refill requests remain unavailable.
- Clinical ordering and prescribing workflows, which have moved to manual processes.

Users affected are patients and clinicians across the Orlando Health system. The organization states that patient care continues and that all of its Florida emergency rooms remain open. Healthcare workers have reverted to pen-and-paper processes.

Specific operational consequences disclosed so far:

- Patients visiting Orlando Health Imaging Centers are asked to bring **paper copies of their imaging orders**, or to have staff contact the referring physician for a verbal order.
- Orlando Health has received approval from government agencies to temporarily use **specially watermarked paper prescription forms**, implying that the normal electronic prescribing path was unavailable and a substitute had to be formally authorized.
- Electronic health record vendor **Epic** is providing the healthcare system with **400 Chromebooks** to support staff during the disruption, indicating a temporary browser-based workaround for clinical access.
- Employee **password resets** have been required as part of containment.

The organization has warned that restoration could take anywhere from **a few days to several weeks**.

## How it was detected and how the response unfolded

The available material does not describe the detection mechanism — there is no account of which monitoring tool, alert or external tip surfaced the intrusion. What is documented is the response timeline as published by the organization:

- **Evening of December 20, 2026** — Orlando Health purposefully takes select technology systems offline.
- **December 24, 2026** — Partial restoration of MyChart is announced; some patient health information is again reachable, while scheduling, billing and refill functions stay down.
- **December 25, 2026** — The organization states its IT teams are continuing to make progress containing the ARTEX threat and that employee password resets are being enforced.
- **December 26, 2026** — Orlando Health states it believes the cyberattack has been contained and that it is working with cybersecurity specialists to verify systems are secure. Only after that verification, it says, will it begin bringing affected systems back online, starting with electronic health records through Epic.

External cybersecurity experts are engaged, and the organization has said it will verify security before reconnection rather than restoring on a fixed schedule.

## Confirmed versus unconfirmed

**Confirmed by Orlando Health:**

- The disruption is attributable to an attack the organization names as ARTEX.
- Systems were taken offline deliberately on December 20, 2026.
- Emergency rooms remain open and patient care continues.
- MyChart is partially restored, with scheduling, billing and refill functions still unavailable.
- Employee password resets are in effect.
- The organization believes the attack is contained but is still verifying that before full restoration.
- Recovery could take days to weeks.

**Not disclosed, and therefore unresolved:**

- How the attackers obtained access.
- Which specific weakness or weaknesses were exploited.
- Whether any patient or employee data was accessed or stolen.
- How many individuals, if any, are affected.
- Whether extortion was attempted. Ransomware is not mentioned anywhere in the reporting and should not be assumed.
- The forensic basis for the ARTEX attribution itself. Orlando Health named the tool publicly, but the technical reasoning behind that attribution has not been published, so the tool-level attribution should be treated as the victim's assertion rather than an independently corroborated finding.

## The ARTEX context

Per the source reporting, **ARTEX** is an AI-powered penetration-testing framework that was released as an open-source project in **July 2026**. It is described as coordinating stages of an intrusion — vulnerability discovery and exploitation, privilege escalation, and data theft — through AI agents with limited human involvement.

In **November 2026**, the **FBI** warned that multiple threat actors were using ARTEX in attacks worldwide, naming government, healthcare, technology, defense and financial organizations as targets. Earlier in December 2026, the FBI issued a further warning urging organizations to automate incident response processes in order to keep pace with the tempo of ARTEX and comparable AI-driven offensive frameworks.

Danny Jenkins, CEO and co-founder of endpoint security company **ThreatLocker**, told BleepingComputer that his own company has also been targeted during the current wave. He said ThreatLocker has seen more unsuccessful attempts against it in a few days than over the past several years, that the firm has been contacted by multiple organizations that were impacted, and that it has observed roughly a thirty-fold increase in exploit alerts being ringfenced on servers. He characterized the attacks themselves as not particularly sophisticated. The quoted passage in the source is truncated, so his full point of concern is not recoverable from this material and is not inferred here.

## Official statements

Orlando Health's published notice states: "Orlando Health is actively defending against a cyberattack by Artex, an AI-enabled hacking tool affecting organizations worldwide," and that "On the evening of Dec. 20, the organization purposefully took select technology systems offline to protect our patients, team members and the organization."

The organization has not issued any statement in this material regarding data access, data theft, affected patient counts, or the identity of the attackers beyond the tool name.

## What to watch

The next meaningful disclosure points are the completion of the security verification and the restoration of Epic-based electronic health records. Whether Orlando Health subsequently reports any data access will determine if this becomes a breach-notification event with regulatory consequences, or remains an availability incident. Until then, the confidentiality impact is genuinely unknown and should be described as such.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=orlando-health-confirms-artex-ai-driven-cyberattack-took-systems-09bccd)

#ARTEX #Orlando_Health #healthcare_security #AI_powered_attacks #incident_response #cyberattack