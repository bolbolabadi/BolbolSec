# December 2026 AI-Assisted Attack Wave: Confirmed Intrusions, Uncertain Technical Scope

![December 2026 AI-Assisted Attack Wave: Confirmed Intrusions, Uncertain Technical Scope](https://securityboulevard.com/wp-content/uploads/2026/12/ai-attack-wave-december-2026-1024x538.jpg)

## Executive summary

The December 2026 intelligence describes 18 publicly reported cyberattacks in which artificial intelligence or autonomous agents were alleged to have assisted attacker operations. The claims vary materially in evidentiary strength. In 10 cases, a victim organization or government authority stated that AI was used; in two, security researchers reportedly assessed that AI was involved; and in six, an on-record source described AI use as likely, possible, or suspected.

“Confirmed” in this reporting means that an accountable organization publicly stated that AI was used. It does not mean that forensic proof or a complete technical account was published. Several statements did not explain the role played by AI, and the source notes that some organizations supplied no evidence.

The practical consequences went beyond attempted access. The reporting cites a nearly month-long outage in Maryland’s unemployment portal, the temporary shutdown of Interbank’s digital channels, and a shift to paper workflows at Orlando Health. Kansas reportedly said an AI agent obtained some personal information from its unemployment system.

## Actors and groups

The source does not identify a single named threat group behind the December incidents. It refers instead to criminal actors using AI-enabled tooling and to researchers examining individual cases. The most concrete recurring artifact is ARTEX, an open-source AI tool designed for authorized security testing.

According to the FBI, criminals had used ARTEX since at least August 2026. The source also reports that copies continued circulating after the original developer removed the project in October. The reporting does not establish that ARTEX was used in every incident, nor does it attribute the broader cluster to a named criminal organization or state-sponsored actor.

## Campaign timeline

- **August 2026:** The FBI reportedly began observing criminal use of ARTEX by at least this point.
- **October 2026:** The original developer removed ARTEX, but modified copies and replicas continued to circulate.
- **December 8, 2026:** Maryland’s unemployment portal went down and remained unavailable into a fourth week, according to the source.
- **December 2026:** Eighteen attacks were made public with claims linking attacker activity to AI. Ten contained statements from victims or governments, two relied on security-research findings, and six were described as likely, possible, or suspected.
- **December 31, 2026:** SCN Security Creators Network published its review of the evidence and the broader AI Attack Atlas covering 64 attacks since January 2025.

The article does not provide a common launch date, coordinated intrusion sequence, or evidence that the incidents formed one centrally managed campaign.

## Targets, sectors, and geographies

### Government and public services

Affected public-sector targets included Kansas and Maryland unemployment systems, 81 unnamed US government web servers, unnamed company payment links in China, several unnamed Singaporean organizations, the Korea Customs Service, and Taiwan’s MyData platform.

Kansas and Maryland publicly confirmed AI use in relation to their unemployment systems. Infrawatch reportedly concluded that an AI agent performed work against 81 US government web servers and assessed ARTEX as highly likely. SOCRadar’s examination of files from the same campaign produced only low-to-moderate confidence that AI was responsible.

A separate claim that AI-assisted attacks affected 17 US states was not substantiated by the source. It originated with one unnamed official speaking to the Associated Press, while comparable public statements were identified only for Kansas and Maryland.

### Healthcare

Orlando Health confirmed that AI was used in its incident, which resulted in staff temporarily moving to paper workflows. NHG Health was also included, but the Singaporean health minister characterized AI use as suspected rather than confirmed.

### Financial services and insurance

The sector included Vaudoise, Interbank, an unnamed nonbank lender in South America, Principal Financial, and Woori Bank. Vaudoise and Interbank confirmed AI use; Group-IB made the researcher finding involving the unnamed South American lender. AI use involving Principal Financial and Woori Bank was described as suspected.

Interbank disabled its digital channels for approximately two days. The available intelligence does not establish the extent of data theft or financial loss in any of these incidents.

### Consumer, mobility, and commercial services

DoorDash confirmed AI use in a US incident. The Parking.sg operator confirmed AI use in a Singapore incident. Allstate’s CEO said the company believed AI tools were used in attacks, and an SEC filing reportedly used similar language, but Allstate did not clarify whether an attacker obtained access.

James Cook University was also listed, with AI use described as suspected.

## Malware and infrastructure: ARTEX

ARTEX is the principal recurring technical indicator identified in the source. It is an open-source AI tool built for authorized security testing and was named in connection with the Ivanti cloud help desk, Orlando Health, the Parking.sg operator, Singaporean authorities, and Peru’s banking superintendent.

Its reported persistence is significant. The FBI says that criminals have used ARTEX since at least August 2026 and that copies continued spreading after the original project was taken down in October. This illustrates a broader operational problem: removing an original repository does not remove already-obtained copies, forks, modified versions, or functionally similar tools.

The source does not provide ARTEX file hashes, command syntax, network endpoints, repository locations, capability documentation, or a complete technical analysis. It therefore does not support a conclusion that ARTEX represents malware, that it was present in every environment, or that its use alone establishes compromise. The Ivanti reference identifies the Ivanti cloud help desk as an affected organizational service; it does not identify a vulnerable Ivanti product release or vulnerability.

## Evidentiary assessment

The evidence supports three levels of confidence across the cluster:

1. **Institutional confirmation:** Ten cases include statements from victims or government authorities that AI was used. This is the strongest category in the source, although it still does not necessarily include published technical proof.
2. **Researcher findings:** Infrawatch and Group-IB reportedly concluded that AI was involved in the attacks they examined.
3. **Suspected involvement:** Six cases rely on statements using qualified language such as “likely,” “appears,” or “may have,” including claims involving Principal Financial, James Cook University, Woori Bank, NHG Health, the Korea Customs Service, and Taiwan’s MyData platform.

The reporting also warns that some unnamed Singapore incidents could overlap with the separately identified Singaporean organizations, so the apparent total should not be treated as a perfectly deduplicated count of 18 distinct victims.

## Scope not established by the source

The available intelligence does not identify initial-access vectors, exploited vulnerabilities, CVE identifiers, affected software versions, credential-theft methods, persistence mechanisms, lateral movement, exfiltration channels, stolen-record counts, financial losses, or the specific functions performed by AI in each incident.

Consequently, this cluster should not be described as exploitation of a single vulnerability class or mapped to a common exploit chain. The evidence instead suggests that AI or autonomous agents operated as an additional layer capable of supporting reconnaissance, tool selection, workflow execution, adaptation to defenses, or collection and summarization of results. The source does not assign those functions to individual cases.

The distinction between attempted and successful compromise also remains important. Allstate reported near-continuous attacks using AI tools but did not state whether anyone gained access.

## Defender-relevant indicators as reported

The most actionable reported indicator is ARTEX, together with evidence of copies continuing to circulate after the October takedown. The source does not provide hashes, domains, filenames, or other traditional indicators of compromise, so defenders cannot rely on the article alone to identify the tool.

The broader behavioral signal is unusual automated or agent-like administration in exposed environments, including activity that may resemble authorized security testing but occurs outside approved windows, accounts, or change-management processes. Because the source does not document specific commands or artifacts, this is an investigative direction rather than a supplied detection rule.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=december-2026-ai-assisted-attack-wave-confirmed-intrusions-uncer-5862c3)

#ARTEX #AI_agents #Cyberattacks #ThreatIntelligence #Incident_Response #AI_Security