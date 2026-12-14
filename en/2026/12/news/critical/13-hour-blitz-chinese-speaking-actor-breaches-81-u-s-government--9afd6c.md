# 13-Hour Blitz: Chinese-Speaking Actor Breaches 81 U.S. Government Servers via NemesIIS Exploit

![13-Hour Blitz: Chinese-Speaking Actor Breaches 81 U.S. Government Servers via NemesIIS Exploit](https://cybersecuritynews.com/wp-content/uploads/2026/12/NemesIIS-exploit.webp)

## Executive Summary

According to research published by Infrawatch and reported by Cyber Security News on December 14, 2026, a Chinese-speaking threat actor exploited the **NemesIIS** vulnerability (**CVE-2026-142748**) to gain access to **81 servers** operated by U.S. government bodies in less than 13 hours. The actor installed web shells on a broad subset of those hosts and reached full Windows system-level control on 31 of them. Infrawatch attributes the campaign — with moderate confidence — to an operator of the AI-assisted **ARTEX** framework, or a modified version of it, based on recovered operational artifacts.

## Vulnerability Background

Microsoft released the fix for **CVE-2026-142748** on **December 8, 2026**, and rated the issue **9.8 out of 10** on the CVSS scale. The vulnerable code resides in **classic ASP.NET on .NET Framework**, not in the IIS web server itself. According to the source, Searchlight Cyber reproduced the issue against a fresh Windows installation with IIS and ASP.NET enabled and the default website otherwise unchanged, using a single HTTP request. A successful exploit runs code under the web application's permissions; system-level access is not granted automatically and was instead obtained separately by the actor on 31 servers.

## Campaign Timeline

- **December 8, 2026** — Microsoft releases the patch for CVE-2026-142748.
- **December 9, 2026, 07:28 UTC** — Infrawwatch sensors observe the first exploitation attempt. Researchers do not tie that initial attempt to the ARTEX operator described in the report.
- **December 9, 2026, 13:24 UTC** — The earliest recovered record shows a working web shell on a city server.
- **December 10, 2026, 02:09 UTC** — The operator's register shows working access on all 81 government servers.
- **December 14, 2026** — Infrawwatch and Cyber Security News publish their findings.

The 12-hour, 45-minute window between the first and last recovered entries describes how rapidly the operator progressed across the estate, not how long every individual server remained exposed.

## Targeted Sectors and Geographies

The campaign hit **65 federal, state and local government bodies** in the United States:

- **Federal** — 11 servers across seven agencies and three courts, including a U.S. circuit court. Six of the agencies sat within three Cabinet departments; three agencies had national-security responsibilities.
- **State** — 16 servers across ten state agencies.
- **Local** — 54 servers across 45 government bodies. Some hosted public-facing services such as land records, document archives and public mapping portals.

Infrawatch also recorded failed attempts against at least **1,386 U.S. military servers**, and Huntress's separate reporting cited by the source tallied more than **1,579 IIS servers** targeted more broadly. The campaign is therefore best understood as part of a wider wave of NemesIIS exploitation, with the government-server breach being the most fully reconstructed incident.

## Malware and Infrastructure

The operator's post-exploitation toolkit revolved around **web shells** — small programs that allow remote command execution through a compromised web server. The register Infrawatch recovered from a publicly readable directory on the actor's staging server listed **144 web shells across 92 servers**; at least one shell on each of the 81 U.S. government servers responded to the operator's own tests, yielding **123 working backdoors**. The same recovered logs showed a task counter that advanced by 928 during the observed window — more than one task per minute — and evidence that a large language model had been used to adapt public exploit tooling. In one documented follow-on action, the operator extracted database secrets from a county land-records server.

## Attribution

Infrawatch attributes the operation — with moderate confidence — to the user of **ARTEX**, or a modified derivative of it, based on:

- Terminology used in the recovered logs
- Folder layouts on the staging server
- Recurring helper scripts
- The presence of a task counter consistent with ARTEX-style automation

The operator left Chinese-language notes in the recovered material. As the source explicitly cautions, Chinese-language notes alone do not establish nationality, citizenship or government affiliation, and attribution to any specific state-sponsored program is not made.

## Defender-Relevant Indicators

Reported indicators useful for hunting and response include:

- Web shells deployed under internet-facing classic ASP.NET applications on IIS
- Web shells appearing on default IIS/ASP.NET installations as well as customized sites
- Suspicious ASP.NET artifacts, newly created scripts, and unauthorized scheduled tasks or services following exploitation
- Privilege-escalation and lateral-movement activity on a subset of compromised hosts
- Database-secret access on hosts running public-facing land-records or document-archive applications
- HTTP traffic patterns consistent with a single-request exploit against classic ASP.NET on .NET Framework
- Outbound connections or staged tooling tied to the ARTEX folder layout and helper scripts
- Broader NemesIIS probing activity from December 9, 2026 onward, including failed attempts against military and other government targets

## What Remains Unclear

The source does not specify which exact ASP.NET or .NET Framework releases are affected, which IIS versions differ in exposure, the precise configuration prerequisites, the update package that contains the fix, or the linked Microsoft advisory. The technical root cause and the exact HTTP request used for reproduction are also not described in the provided material. The 928 task counter is not equivalent to 928 distinct intrusions, and wholesale data exfiltration from all 81 servers has not been established.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=13-hour-blitz-chinese-speaking-actor-breaches-81-u-s-government--9afd6c)

#NemesIIS #CVE-2026-142748 #ASPNET #IIS #CyberSecurity #ThreatIntelligence