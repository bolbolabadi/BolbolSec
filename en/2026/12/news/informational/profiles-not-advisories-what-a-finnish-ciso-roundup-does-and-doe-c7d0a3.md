# Profiles, Not Advisories: What a Finnish CISO Roundup Does — and Doesn't — Tell Security Teams

![Profiles, Not Advisories: What a Finnish CISO Roundup Does — and Doesn't — Tell Security Teams](https://securityboulevard.com/wp-content/uploads/2026/12/tapio-haaja-XEjE_7wXAI8-unsplash-1024x768.webp)

## Executive summary

A year-end profile published by Security Boulevard on 2026-12-27 gathers three Finnish security leaders into a single "CISOs to Watch" feature. The piece covers Joonas Väyrynen at the Helsinki Region Environmental Services Authority (HSY), Petteri Ruohomäki at the insurance group LähiTapiola, and Jaiyashri Prakash at the Åland-licensed gaming operator Paf.

For a technical audience the important thing to state plainly is what the article is not. There is no CVE, no advisory identifier, no vendor bulletin, no affected product or version, no flaw mechanism, no proof of concept and no observed exploitation. None of the three organisations is described as having been breached. The source itself is truncated mid-sentence in its final profile, so even the editorial content is incomplete as delivered.

What remains is contextual: a snapshot of who holds security accountability in three regulated Finnish sectors and which themes they chose to speak about publicly during 2026. That has modest value for stakeholder mapping and sector awareness. It has no value in a patch queue.

## What the article actually contains

### Joonas Väyrynen — HSY

HSY provides municipal water supply and waste management for the Finnish capital region. Väyrynen, CISO since April 2022 after more than three years as a cybersecurity specialist at the same authority, is associated with **VESAKKO**, described as a 2026 training project coordinated by HSY that delivers six courses to automation, IT and electrical engineering staff at water organisations, completed alongside their day jobs. The stated goals are reliability of water services, stronger cybersecurity competence and closer cooperation and information sharing between utilities.

His public themes — the convergence of IT and operational technology, and securing critical infrastructure without disrupting operations — were the subject of a session attributed to CyberSec Finland in Helsinki on 23 September 2026. The conference organisers are cited as noting his participation in several national cybersecurity exercises. Earlier in his career he moved from IT specialist to vice CEO at Datakuja.

### Petteri Ruohomäki — LähiTapiola

LähiTapiola, known in English as LocalTapiola, serves its owner-customers through 19 regional mutual insurance companies. Ruohomäki has been CISO since June 2025, following three and a half years as CISO of the pension insurer Ilmarinen and almost 14 years at the Finnish bank S-Pankki, where he became CISO in May 2016.

His contribution to the piece is consumer-security advocacy rather than technical disclosure. A December 2025 opinion piece in *Kauppalehti* argued that buyers should be able to discuss a device's security as readily as its warranty, and posed a purchasing question about whether a refrigerator's smart features justify a small cyber risk. Separately, he has suggested that families pre-agree a verification phrase — a piece of shared personal knowledge — so that a caller impersonating a relative can be challenged. He spoke on managing security as a whole at Loihde Security Day on 22 October 2026.

### Jaiyashri Prakash — Paf

Paf is a gaming company founded on Åland in 1966 to generate funds for the benefit of society, licensed and controlled by the Government of Åland, with online games and operations on roughly 30 cruise ships. Prakash's remit covers governance, risk, compliance, awareness training and incident response, aligned with **ISO 27001:2022**, and she has coordinated external audits as the company extended certification toward **ISO 27017**.

She joined Paf as an information security specialist in November 2019 and became CISO in February 2024, having previously worked at the University of Southampton from 2013 — first as an application developer and then as a cybersecurity adviser from 2017 to 2019. At CyberSec Finland in September 2026 she presented alongside Jamie Douglas of Rapid7 on why preparation determines outcomes long before an attack begins, and on prioritising risk before, during and after a breach.

## Why no technical assessment is possible

A vulnerability analysis requires specific ingredients, and each is missing here:

- **No identifiers.** Nothing in the piece can be looked up in NVD or a vendor tracker.
- **No affected surface.** HSY, LähiTapiola and Paf are named as organisations, not as products, platforms, appliances or protocol implementations. Rapid7 and Loihde appear only as event participant and event host.
- **No mechanism.** There is no memory-safety defect, injection path, authentication bypass, deserialisation issue, privilege escalation or misconfiguration described.
- **No exploitation context.** No access vector, prerequisites, targeting observations or in-the-wild reporting.
- **No indicators.** No file hashes, domains, IP addresses, malware family names or command-and-control detail.
- **No impact data.** No affected population, breach disclosure, regulatory filing or confirmed data loss.

The absence is consistent rather than incidental: this is a leadership feature, and its subject matter is people and programme priorities, not defects.

## Exploitation and real-world impact

There is nothing for an adversary to exploit here, and therefore no exposure window to scope, no patch gap to track and no affected estate to enumerate. The profiled organisations are not reported as compromised, and reading a breach into the piece would be unsupported inference.

The only risk signal is editorial — the kind of keyword pull that critical-infrastructure, OT, incident-response and ISO-standard terminology tends to generate in topical collection. That mismatch between topical relevance and technical substance is precisely what makes such items worth flagging as a pipeline hygiene observation rather than as intelligence.

## Where the item does have value

Two narrow uses stand out. First, stakeholder mapping: the article names the security accountability holders at a capital-region water utility, a 19-company mutual insurance group and a state-licensed gambling operator, with career context that indicates how they arrived in those roles. Second, sector signalling: the stated 2026 priorities — OT/IT convergence in water, breach-readiness sequencing in regulated gambling, security-by-default messaging aimed at consumers — are a useful read on where Finnish critical-infrastructure and regulated-sector security attention is directed.

Both uses are situational awareness. Neither supports detection engineering, threat hunting or remediation planning.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=profiles-not-advisories-what-a-finnish-ciso-roundup-does-and-doe-c7d0a3)

#Finland #CISO #critical_infrastructure #OT_security #ISO_27001 #security_leadership