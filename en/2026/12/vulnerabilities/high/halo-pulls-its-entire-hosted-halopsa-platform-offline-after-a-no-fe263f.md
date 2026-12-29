# Halo Pulls Its Entire Hosted HaloPSA Platform Offline After a No-Login Exploit Goes Public

![Halo Pulls Its Entire Hosted HaloPSA Platform Offline After a No-Login Exploit Goes Public](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEha06vA6BBasZDCiERvA9os1_nkluJoICzjsEsB7EQMTJZf-jTEhC2h7IA-fozQxon21Jpn5tn4vWpJ6P7Tvm7kRqqZNEFiJTtW_tHDDE6W2ngTaqKKmyKPhVSUAqudsiGSBX2ju5yGmG1apLdtLLXQw4gZOshkN4WgKRCcgwZXprKHH5OXjvqjWa7B5cc/s1600/halo.jpg)

Halo has removed its hosted HaloPSA service from operation after a working exploit that requires no login became publicly available. The move affects the vendor's own cloud-delivered professional services automation platform rather than a single customer instance, which makes it one of the more disruptive vendor responses seen in a PSA product to date.

This write-up is based on a single report from The Hacker News dated 2026-12-28. The material available is largely headline-level, so what follows separates what is established from what is inference.

## What is established

* A publicly available exploit exists for **HaloPSA**, the PSA platform from **Halo**, and it is described as a **"no-login"** exploit.
* Halo responded by taking its **entire hosted PSA platform** offline.
* No CVE identifier, CVSS score, CWE mapping, affected version list, fixed version, or advisory URL appears in the reporting.
* The reporting does not state that the exploit has been used against any specific customer, nor that tenant data was accessed.

## What is not established

Everything an asset owner would normally use to make a patch decision is absent: the vulnerable component, the version boundary between affected and fixed builds, whether self-hosted or on-premises HaloPSA installations share the flaw, and the vendor's own characterisation of root cause. Any specific version number, score, or CVE ID circulating without a corresponding Halo advisory should be treated as unverified.

## Affected systems

* **HaloPSA (Halo)** — the professional services automation product.
* **Confirmed affected surface:** Halo's hosted/cloud PSA offering, which the vendor removed from service entirely.
* **Undetermined:** self-hosted and on-premises deployments. The reporting draws no distinction between delivery models, so neither safety nor exposure can be assumed for on-premises instances. Version ranges are likewise unknown, and no fixed release has been identified.

## Reading the phrase "no-login"

The only technically load-bearing detail in the reporting is that the exploit needs no login. Interpreted conservatively, that places the flaw in the access-control family: a code path reachable before any session exists, either because authentication middleware is missing on an endpoint, because a check can be skipped or spoofed, or because an interface was never intended to be anonymous-reachable.

That classification matters more than the exploit mechanics, because pre-authentication reachability removes the signals defenders normally rely on. There is no failed-login burst, no MFA challenge, and no anomalous session creation to alert on — the defining artefact is a request that reached application logic with no authentication event preceding it at all. The skill floor for opportunistic abuse is correspondingly low, and public pre-auth exploits against internet-facing software are typically absorbed into mass scanning within hours of release.

The remainder of this section is inference, not confirmed detail. The specific endpoint, the code defect, and the exploit's exact behaviour are all unknown.

## Why a PSA outage is not ordinary downtime

Professional services automation platforms sit at the centre of managed-service operations. They hold ticketing and customer records, and — more consequentially — they frequently hold the integration secrets that connect them to remote monitoring and management tooling, mobile device management, documentation systems, and identity providers. A pre-authentication foothold in such a platform is not an isolated compromise; it is a potential pivot into the estates of every customer whose endpoints those integrations reach. Until the opposite is demonstrated, the sensible planning assumption is that pre-auth reachability could expose configuration or stored secrets.

That reasoning also explains the scale of Halo's response. Suspending a multi-tenant hosted estate is expensive and reputationally costly; vendors generally do it only when a targeted patch or configuration change cannot be trusted to close the hole quickly, or when the affected population cannot be scoped with confidence.

## Exploit status and threat activity

The exploit is public, and publicisation is the event that triggered the outage. What the reporting does not establish is in-the-wild misuse. The gap between "exploit is public" and "tenants were compromised" is unbridged here, and it is worth resisting the assumption that disclosure followed prior quiet exploitation — that pattern is common but unproven in this case.

## Mitigation

No patch version or vendor advisory is identified in the available material. The observable remediation so far is the hosted service going offline.

* **Watch Halo's own channels.** Status pages, security notices, and direct vendor communication are the only reliable source for a fix version and advisory identifier; press coverage of this story does not carry them.
* **Remove anonymous reachability.** Where HaloPSA instances — hosted or self-hosted — are published directly to the internet for staff or customer access, fronting them with an authenticating reverse proxy, VPN, or zero-trust access broker closes the pre-authentication path an attacker would use. An endpoint that cannot be reached anonymously cannot be exploited without a session.
* **Consider a maintenance state for self-hosted instances** while scope is undefined, mirroring the calculation Halo applied to its hosted estate. This is a business-continuity trade-off and should be made deliberately rather than by default.
* **Rotate secrets held by the platform.** Integration credentials, RMM and MDM connectors, webhook and SMTP secrets, and any stored third-party API keys should be treated as potentially readable until the flaw is characterised and exposure is ruled out.
* **Audit identity trust.** If the PSA participates in single sign-on, review active sessions and tokens issued through it, and check for integration credentials or configuration changes created outside known change windows.
* **Hunt for the signature.** Correlate web and reverse-proxy access logs against authentication logs and flag requests to HaloPSA endpoints with no preceding authentication event. Surrounding reconnaissance — broad path enumeration, scanner user agents, request bursts from hosting-provider netblocks — narrows the search further.
* **Preserve logs covering the disclosure window** from mid-December 2026 onward, since disclosure timing and exploitation timing do not always coincide.

## Open questions

Converting this from an incident headline into an actionable vulnerability record requires a CVE ID, a CVSS vector, a CWE, affected and patched version ranges, the affected endpoint, a vendor advisory URL, and a vendor statement on exploitation or tenant data exposure. Until those exist, the defensible posture is to treat exposure as real, scope as unknown, and unauthenticated reachability as sufficient grounds for concern — without asserting details the reporting does not contain.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=halo-pulls-its-entire-hosted-halopsa-platform-offline-after-a-no-fe263f)

#HaloPSA #authentication_bypass #access_control #pre_auth_exploit #PSA_security #vulnerability_management