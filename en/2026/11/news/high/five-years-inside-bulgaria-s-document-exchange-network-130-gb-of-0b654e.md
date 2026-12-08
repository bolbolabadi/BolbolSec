# Five Years Inside Bulgaria's Document-Exchange Network: 130 GB of State Records Exfiltrated

![Five Years Inside Bulgaria's Document-Exchange Network: 130 GB of State Records Exfiltrated](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Secretly-Spy-on-Bulgarian-Government-for-Five-Years-and-Steal-62-Million-Pages-of-Documents.webp)

## A five-year window into state administration

Bulgaria has broken up a cyberespionage operation that gave intruders covert access to the networks used by government offices to exchange official documents, according to statements by Innovation and Digital Transformation Minister Ivan Vasilev made on November 18.

The minister said the attackers illegally downloaded at least 130 gigabytes of government documents — a volume he equated to more than 62 million pages. He characterised it as the longest-running known cyberespionage case targeting Bulgarian institutions.

Two clarifications matter for anyone interpreting these figures. First, the page count is an estimate of volume, not a count of individual files, records, or documents. Second, the public timeline records when investigators traced activity; it does not establish that every group held identical access or remained continuously present inside Bulgarian networks for the entire five-year span.

## Why document exchange is a high-value target

The attackers went after the systems through which government offices exchange official documents. That choice explains the scale of the collection far better than the volume figure alone does. A shared workflow service sits between institutions, so an intrusion that starts through a single limited entry point can still expose material generated, handled, or archived by many different offices.

The Bulgarian News Agency's reporting, cited in the coverage, indicates that several hacking groups operated inside Bulgarian systems from 2021 onward, with additional cases of unauthorized access identified in 2022. The reporting does not name those groups, and Vasilev did not identify the countries from which they operated.

Notably, BTA did not attribute the operation to a malware family, nor did it explain how the groups first gained access. There is therefore no public evidence tying the intrusion to a specific software flaw, exploit chain, or vulnerable product release.

## What is confirmed, and what is still unknown

Confirmed findings are substantial: prolonged unauthorized access, targeting of shared government document-exchange infrastructure, and theft of at least 130 gigabytes of government information. Vasilev said investigators found no evidence so far that Bulgarian citizens' personal data was compromised. That finding does not mean the stolen material was harmless — the authorities have not released a full inventory of what was taken.

Open questions remain extensive. The government has not said which offices lost records, how many individual files were extracted, whether any of the documents carried classification levels, or which agencies' material ended up in the attacker's hands. Documents exchanged between government offices can carry policy, legal, procurement, administrative, and institutional information; the 130-gigabyte figure establishes scale, but scale and sensitivity are separate questions.

## The detection gap

Vasilev said the activity escaped detection across several successive governments because existing security measures did not work as a single system. That is the most transferable lesson in the story. A new national cybersecurity platform gave investigators a wider view of activity across government networks, and the intelligence assembled there is what allowed the operation to be traced at all.

The ministry first disclosed unauthorized access in August, while the national platform was still being rolled out; officials said then that the intrusion appeared to have lasted years but that scope was still under investigation. The November briefing set a lower bound on the volume taken.

The platform reportedly paid off in a way that conventional per-agency monitoring had not: investigators could compare activity across administrative domains and spot the same adversary operating in multiple places. Investigators worked with the Interior and Defence ministries, intelligence agencies, and the national incident response team, supported by Information Services JSC, private-sector specialists, and international partners including the European Union Agency for Cybersecurity.

## Containment and accountability

Responders reportedly cut the attackers' links to their infrastructure and removed the unauthorized actors from state systems. Findings were referred to prosecutors to examine what authorities did or failed to do during the five years, and a parliamentary committee agreed to hear further details behind closed doors. The government is extending its national monitoring system to 28 municipalities and regional administrations, introducing multifactor authentication, and tightening controls on administrator accounts.

## Technical transparency gaps

For defenders and researchers, the detail deficit is significant. The affected document-exchange platform is not identified by product name, vendor, or version, so there is no affected-version range, no CVE to map, and no basis for assuming that a patch would have prevented the intrusion. The report also does not disclose the initial intrusion endpoint, whether internet-facing or internal components were involved, how authentication and privilege escalation worked, or how attackers moved laterally. The affected surface was organizational and technical at once: shared document services, administrative identities, cross-ministry networks, and monitoring coverage.

Evidence of this pattern exists elsewhere. Government webmail espionage campaigns have shown how shared public-sector services become intelligence sources, and reporting on a government cloud data theft in Iraq's Kurdistan Region illustrates the same separation between bytes downloaded and records actually obtained.

## What defenders can take from this

The Bulgarian case is a demonstration rather than a vulnerability disclosure, so it does not hand the security community a patch. What it does provide is a set of architectural priorities for any organization running a shared document-exchange or workflow platform across multiple offices:

- **Centralize logging and correlation.** The investigation gained its edge from a platform able to compare activity across government networks, identities, and endpoints. Fragmented visibility is what allowed access to persist across administrations.
- **Enforce multifactor authentication**, especially on administrative and remote-access accounts, and prefer phishing-resistant factors where available.
- **Govern privileged identities rigorously.** Inventory administrator accounts, retire stale ones, review privilege assignments, and watch for changes to privileged roles.
- **Watch for bulk behaviour.** Large-volume collection of documents can be detectable through access, download, archiving, and transfer patterns even when each individual request looks legitimate.
- **Segment shared services.** Compromise of one office or account should not automatically yield broad access to a common document platform.
- **Preserve historical evidence.** Authentication records, administrative change logs, and egress data allow retrospective detection when real-time monitoring failed.
- **Classify by sensitivity, not by volume.** Retention, access, and exfiltration controls should follow document sensitivity.
- **Test coordinated response.** Shared platforms require containment playbooks spanning multiple agencies, with evidence preserved before remediation begins.


#CyberEspionage #GovernmentCybersecurity #DocumentManagement #DataExfiltration #SecurityMonitoring #Bulgaria