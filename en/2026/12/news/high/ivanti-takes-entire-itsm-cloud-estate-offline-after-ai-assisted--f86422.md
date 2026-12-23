# Ivanti Takes Entire ITSM Cloud Estate Offline After AI-Assisted Intrusion Spreads Beyond Washington Data Center

![Ivanti Takes Entire ITSM Cloud Estate Offline After AI-Assisted Intrusion Spreads Beyond Washington Data Center](ivanti-takes-entire-itsm-cloud-estate-offline-after-ai-assisted--f86422.png)

## Executive summary

Ivanti shut down its entire hosted IT Service Management (ITSM) cloud service on December 21, 2026, escalating from partial containment to a full suspension after attackers were observed operating in environments beyond the initially affected Washington (WAZ) data center region. The intrusion was first detected on the preceding Thursday, December 17, 2026, and spread to additional environments around December 20.

According to the company, the actor abused legitimate ITSM functionality and used AI tooling, including the ARTEX penetration testing framework, rather than exploiting a software vulnerability. Ivanti says it does not believe a zero-day was involved. No restoration timeline has been given.

A second thread runs alongside the outage: Ivanti customers reported that threat actors used stolen client secrets to authenticate to Microsoft Entra ID tenants, perform reconnaissance, search mailboxes and establish persistence. Microsoft, which tracks the campaign as Storm-3429 and dates it from December 19, confirmed the customer reports and said the activity used an agentic offensive framework (AOF). The source does not state that Ivanti has confirmed a link between the two sets of activity.

## What happened, and when

- **December 17, 2026 (Thursday):** Malicious activity is first detected in Ivanti's ITSM cloud environment, initially affecting the Washington (WAZ) data center region.
- **December 17–20:** Ivanti applies interim restrictions — VPN and service lockouts followed by broader access limits — in an attempt to contain the intrusion.
- **December 19:** Microsoft begins detecting a campaign against Ivanti service principals and application integrations created under Microsoft Entra ID tenants, later tracked as Storm-3429.
- **December 20:** Ivanti observes activity in additional environments, including suspicious logins initially originating from Hong Kong, China and Singapore.
- **December 21:** Ivanti suspends all service to ITSM cloud environments.
- **December 22:** The incident becomes publicly reported; no restoration estimate is issued.

Ivanti separately patched a maximum-severity ITSM flaw earlier in December 2026 that could be exploited for remote code execution. The context does not include a CVE identifier or affected version range for that flaw, and the company's stated position that no zero-day was involved implies — but does not explicitly confirm — that this flaw was not the entry point.

## Affected systems and users

**Ivanti ITSM cloud service:** All hosted ITSM environments across all data center regions, with Washington (WAZ) named as the initial region. Ivanti states the service runs in its own cloud environment, that the ITSM codebase is not shared with other Ivanti products, and that CI/CD environments and source code for Ivanti products are isolated from one another. On-premises ITSM deployments are not addressed in the available reporting.

**Customers:** Ivanti says it is "only aware of a handful of customers whose data may have been impacted" and that those customers have been contacted. No figure, data category or confirmation of exfiltration has been provided. The company has said it will notify affected customers directly if the investigation identifies additional exposure.

**Microsoft Entra ID tenants:** Tenants containing Ivanti service principals or application integrations used for Microsoft Graph access. Because the access described is tied to application credentials rather than user accounts, this form of persistence typically survives measures aimed at human identities. Mailbox search activity indicates deliberate targeting of correspondence.

No version numbers, build identifiers or CVE IDs appear in the source material; any claim of specific affected versions would be unsupported.

## How it was detected

The initial signal was Ivanti's own observation of malicious activity in the WAZ region on December 17. The expansion was detected when the company observed activity in additional environments around December 20, including suspicious login activity originating initially from Hong Kong, China and Singapore — with Ivanti warning that the actor may pivot to other regions, which means geographic indicators alone should not be treated as a durable detection signature.

The Entra ID campaign was surfaced through customer reports and corroborated by Microsoft, which said it detected the activity from December 19 onward: unauthorized access to and use of application credentials to reach Microsoft Graph, conduct reconnaissance, search mailboxes and establish persistent access.

## Response

Ivanti's response moved in stages: VPN and service lockouts, then broader access restrictions, then a complete suspension of all ITSM cloud service on December 21. The company has published indicators of compromise to help customers detect and contain related activity and has advised customers to suspend "Anonymous User" functionality in their ITSM environments.

On restoration, Ivanti stated: "We are working to restore functionality as quickly as possible. We do not yet have an estimated time for restoration, and we do not want to give you a date we cannot stand behind." The company said its teams are working continuously on the incident and that it will continue to share information as it becomes available.

Microsoft has published a Storm-3429 attack chain diagram alongside its description of the campaign.

## Confirmed versus suspected

**Confirmed by Ivanti or Microsoft:**

- All ITSM cloud environments were suspended on December 21, 2026, following activity first detected December 17 in the Washington (WAZ) region and observed in additional environments around December 20.
- Suspicious login activity initially originated from Hong Kong, China and Singapore.
- The attacker abused legitimate ITSM functionality; ARTEX AI tooling is named.
- Ivanti is aware of a handful of customers whose data may have been impacted and has contacted them.
- The ITSM service is hosted in Ivanti's own cloud environment and its codebase is not shared with other Ivanti products.
- Microsoft detected a campaign from December 19 against Ivanti service principals and application integrations in Entra ID tenants, tracked as Storm-3429, using application credentials for Graph access, reconnaissance, mailbox search and persistent access, automated via an agentic offensive framework.
- Ivanti patched a maximum-severity ITSM remote code execution flaw earlier in December 2026.

**Believed or asserted without full technical disclosure:**

- Ivanti's position that no zero-day exploit was involved.
- Ivanti's belief that no customer data beyond the handful already contacted has been affected — explicitly preliminary and self-reported.
- The actor's willingness to move to other source regions.

**Not established in the source material:**

- Any causal relationship between the ITSM cloud intrusion and the Storm-3429 Entra ID campaign. Storm-3429 is Microsoft's designation for the latter; the source does not assert the same actor is responsible for both.
- How the actor obtained its initial foothold in the WAZ region.
- How, or whether, compromised Ivanti infrastructure relates to the stolen customer client secrets.
- Volume or category of any data exposed.
- Any CVE identifier for the December RCE flaw, or affected version ranges for any Ivanti product.

## Context: AI-assisted offensive automation

The "AI-driven" label should be read precisely. The substantive novelty described is automation and acceleration — an agentic offensive framework executing reconnaissance and credential use at machine speed — layered onto conventional tradecraft: valid accounts, stolen secrets and abuse of intended product features. AI is not described as having discovered a novel vulnerability here.

The tooling is not unprecedented in official warning. The FBI issued a November FLASH advisory warning that malicious actors are using the ARTEX AI-powered penetration testing framework to automate attacks against organizations worldwide, and CISA warned earlier in December about threat actors using AI tools to target federal agencies. The United Kingdom's National Cyber Security Centre (NCSC-UK), the Canadian Centre for Cyber Security (Cyber Centre), the Google Threat Intelligence Group and Microsoft have issued similar advisories on AI-enabled offensive activity.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ivanti-takes-entire-itsm-cloud-estate-offline-after-ai-assisted--f86422)

#Ivanti_ITSM #Entra_ID #credential_theft #valid_account_abuse #AI_powered_attacks #incident_response