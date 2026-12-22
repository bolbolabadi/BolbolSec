# Quantum Confirms CatDV Server Incident: Two Undisclosed Flaws Used to Create Admin Accounts and Inject SQL

![Quantum Confirms CatDV Server Incident: Two Undisclosed Flaws Used to Create Admin Accounts and Inject SQL](quantum-confirms-catdv-server-incident-two-undisclosed-flaws-use-ec7a3a.png)

## Executive summary

Quantum has confirmed that two previously unknown vulnerabilities in its CatDV Server product were exploited during a security incident at a customer environment running **CatDV Server 10.8.0**. According to the incident record, the exploitation led to the creation of administrator accounts and to SQL injection. The source item is dated **2026-12-21**.

The record is short and does not contain CVE identifiers, a vendor advisory number, CVSS scoring, affected code paths, authentication requirements, or a description of how the two flaws relate to each other. It also provides no remediation guidance and no indicators of compromise. What it does establish is that this is **confirmed in-the-wild exploitation of previously unknown flaws in a server-side product**, rather than a theoretical vulnerability report — a combination that carries more operational weight than the sparse detail might suggest.

## What happened

According to the cluster entry, Quantum acknowledged an incident involving CatDV Server after two vulnerabilities that had not previously been disclosed were used against a customer deployment. The record's headline characterizes the outcome of that exploitation as the creation of administrator accounts and the injection of SQL.

The material does not specify:

- whether administrator-account creation was a direct consequence of the SQL injection, the result of a separate flaw, or the product of chained behavior;
- the sequence or timing of the attacker's actions, or how long the activity persisted;
- the initial access vector, or whether any credentials, interfaces or trust relationships were required;
- whether a threat actor, campaign or motivation has been attributed.

Those details are absent from the available record and should not be inferred.

## Affected systems and users

The only product and version explicitly named are **Quantum CatDV Server** and **CatDV Server 10.8.0**. It is not established whether 10.8.0 is the only vulnerable release, whether earlier or later versions are affected, or whether any fix exists for any version. No build number, patch level, operating-system dependency or deployment configuration is given.

CatDV Server is a media asset management application server, and the two reported outcomes are consequential for that kind of system:

- **Administrator-account creation** implies unauthorized access to privileged application functionality. In a media asset management deployment that could in principle extend to configuration changes, access to stored media and metadata, and a persistence foothold inside the application.
- **SQL injection** implies attacker-controlled database queries, which can lead to disclosure or modification of application data and, depending on database permissions and server architecture, potentially wider compromise of the server or adjacent systems.

The record contains no evidence about data exfiltration, lateral movement, service downtime, the number of affected accounts, or whether other customers were targeted. The full incident scope is therefore unknown.

## How it was detected

The available material does not state how the incident was discovered. It is unclear whether the activity was identified through customer reporting, through a vendor investigation, or through external research, and no detection signature or log-based indicator is provided.

## Response

No response detail has been published in the record. There is no vendor remediation guidance, no fixed version or patch, no workaround, no configuration hardening step and no detection signature. The only defensible position supported by the source is that authoritative guidance must come from Quantum, and that operators of CatDV Server deployments need to establish whether version 10.8.0 requires urgent action.

## Confirmed versus unconfirmed

**Confirmed according to the record:**

- Quantum has acknowledged a security incident involving CatDV Server.
- Two previously unknown vulnerabilities were exploited.
- The affected customer environment was running CatDV Server 10.8.0.
- The reported outcomes were administrator-account creation and SQL injection.

**Unconfirmed or unknown:**

- Any CVE identifier or vendor advisory reference.
- The technical root cause of either flaw and the relationship between them.
- Whether exploitation requires authentication, user interaction or access to a specific interface, and what network exposure the application server had.
- The affected-version matrix and whether a patch exists.
- Whether customer data was accessed, altered or removed.
- Attribution, initial access vector, timeline and indicators of compromise.

## Official statements

The record attributes to Quantum only the confirmation summarized above: that two previously unknown CatDV Server vulnerabilities were exploited during a security incident at a customer running version 10.8.0. No direct quotation, advisory text or spokesperson comment is available in the supplied material, and none should be reconstructed.

## A note on the risk scoring

The cluster metadata assigns the record a technical risk of **0/100**, an editorial risk of **39/100**, and a severity of **informational**, with the stated technical reason that no vulnerability records are linked and therefore nothing can be scored. That is a data-completeness limitation rather than evidence that the incident is benign. Where no CVE records exist, automated technical scoring has no inputs at all. Confirmed exploitation against a live customer — with administrative and database-level impact reported — should be read as materially more serious than the "informational" label implies, while keeping in mind that the underlying technical facts remain unverified in the supplied material.

## Bottom line

The intelligence indicates confirmed exploitation of two previously undisclosed CatDV Server vulnerabilities against a customer on version 10.8.0, with reported outcomes of administrator-account creation and SQL injection. It is a credible high-concern incident signal, but the record lacks the identifiers, root-cause detail, affected-version matrix and remediation information needed for a complete technical assessment. Any statement that other versions are affected, that a patch exists, or that specific data was compromised would be speculation at this stage.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=quantum-confirms-catdv-server-incident-two-undisclosed-flaws-use-ec7a3a)

#Quantum_CatDV #SQL_Injection #Vulnerability_Exploitation #Media_Asset_Management #Security_Incident