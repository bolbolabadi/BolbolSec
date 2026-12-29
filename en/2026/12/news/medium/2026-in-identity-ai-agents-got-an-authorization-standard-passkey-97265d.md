# 2026 in Identity: AI Agents Got an Authorization Standard, Passkeys Got the Default, SAML Got Another Signature Bug

![2026 in Identity: AI Agents Got an Authorization Standard, Passkeys Got the Default, SAML Got Another Signature Bug](https://securityboulevard.com/wp-content/uploads/2026/12/cover-identity-trends-2026-b2b-saas-1024x576.webp)

## Executive summary

Identity and access management rarely produces a dramatic year. 2026 was an exception in one specific respect: the way enterprises authorise AI agents stopped being an improvisation and acquired a shape. Between May and August, a stack of related specifications and products landed — the ID-JAG draft revision, MCP's Enterprise-Managed Authorization extension, Okta Cross App Access, Okta Agent SSO, and Anthropic's enterprise-managed authentication for MCP connectors — all pointing at the same architectural idea: the customer's identity provider, not the end user's clipboard, decides what an agent may reach.

The same twelve months also delivered a forced migration away from SMS and voice authenticators at Microsoft, a new W3C Recommendation in WebAuthn Level 3, a SCIM 2.0 profile draft that tries to pin down what deprovisioning must revoke, and — per the roundup's own framing — another cycle of SAML signature-handling defects, of which exactly one is named: CVE-2026-47201 in authentik, rated CVSS 8.5.

Two caveats frame everything below. First, the source is an editorial year-in-review written for vendors selling into enterprises, not a disclosure or incident report; no vulnerability records are attached to it, and its technical risk score is zero — consistent with that absence. Second, the report supplies one CVE identifier and essentially nothing that would allow an exploitability judgement on it. This analysis therefore treats the piece as a set of dated standards and roadmap signals, and separates hard claims from absent detail.

## What kind of material this is

The roundup is a catalogue of dates, product milestones, and standards status. It contains no proof-of-concept, no telemetry from exploitation, no affected-version ranges, and no vendor advisories. Its central value for defenders is contextual rather than operational: it shows where authentication and authorisation architecture is converging, and which dependencies in that architecture are not yet finished.

That distinction matters when reading the single vulnerability reference. A named CVE at CVSS 8.5 inside a roundup is a lead, not a finding. It identifies a product and a severity band; it does not identify the defect.

## The one named vulnerability: CVE-2026-47201 in authentik

The roundup lists CVE-2026-47201 against authentik, scored CVSS 8.5, and groups it with a broader observation that SAML libraries spent 2026 shipping variations on the same class of signature-handling bug.

What the source supports:

- **Identifier:** CVE-2026-47201
- **Product:** authentik
- **Class as described:** SAML signature handling
- **Severity:** CVSS 8.5 (high band)

What the source does not supply, and what should not be assumed:

- No description of the underlying defect — whether it is signature wrapping, canonicalisation handling, ordering in assertion validation, or something else.
- No CVSS vector string, so the split between confidentiality, integrity, and availability impact is unknown.
- No affected versions and no fixed versions.
- No exploitation status: no proof-of-concept, no reported in-the-wild use, no targeting data.
- No prerequisites, such as whether exploitation requires a signed assertion from any tenant, control of an identity provider, or only network reach to a SAML endpoint.

Why the class is consequential regardless: the signature-checking path in a SAML implementation is the trust anchor for federated authentication into the product. Defects in that path tend, generically, to produce assertion manipulation, authentication bypass, or identity spoofing. That is a statement about the class, not a finding sourced from this roundup — the article asserts the pattern without documenting the mechanics, and the other CVEs it implies cannot be enumerated from the text.

Treating CVE-2026-47201 as a high-severity item is reasonable given the CVSS 8.5 band, but confirming the defect, the affected range, the fix, and any workaround requires the vendor's own advisory. This source cannot substitute for it, and the absence of exploitation reporting here is an absence of evidence, not evidence of absence.

## AI agent authorisation moves to the customer's IdP

The year's most substantive shift is architectural. In January 2026, wiring an AI assistant into a SaaS product commonly meant a user clicking through an OAuth consent screen or pasting a long-lived API key into a configuration file — neither of which gives a customer security team any say. By December, an alternative existed in which the customer's identity provider holds the decision.

The pieces, as dated in the source:

- **ID-JAG.** The Identity Assertion JWT Authorization Grant allows an application to exchange a user's SSO assertion at the enterprise IdP for a short-lived grant scoped to another application. Revision -04 was published in the IETF OAuth working group on May 21, 2026, and it remains an Internet-Draft.
- **MCP Enterprise-Managed Authorization.** The MCP maintainers declared this extension stable on June 18, applying ID-JAG to MCP clients and servers so that an organisation can provision server access centrally through its IdP.
- **Okta Cross App Access.** Announced June 23 with more than 25 early adopters, among them Anthropic, Atlassian, Cloudflare, Cursor, Figma, Slack, VS Code, WorkOS and Zoom.
- **Okta Agent SSO.** Generally available on August 24, registering Cross App Access-capable agents in Universal Directory and issuing them short-lived tokens. The source states it is included in core Okta SSO plans at no additional cost.
- **Anthropic's Claude connectors.** Enterprise-managed authentication for MCP connectors, announced June 18 and updated to generally available on August 24.

Security significance: static, long-lived bearer credentials are easy to exfiltrate, hard to scope down, and awkward to revoke. The GitGuardian figures cited later in the roundup measure one slice of that failure mode — secrets committed to public repositories — rather than exfiltration from a running system. An IdP-mediated model moves the authorisation decision to infrastructure the customer already governs and shortens credential lifetime, which reduces what a leaked agent credential is worth.

The qualification that matters most: much of this chain traces back to ID-JAG, which the source states is applied to MCP clients and servers by the enterprise-managed authorization extension, and ID-JAG is not a finished standard. The source does not document that dependency for every product listed, Anthropic's connectors included. Vendor labels such as "stable" and "generally available" describe product readiness, not normative maturity, and interoperability between an enterprise IdP and a given resource server should be validated rather than assumed. The source's guidance to SaaS vendors about accepting the RFC 7523 JWT bearer grant flow is truncated in the excerpt available for this analysis, so the full requirement cannot be reported here.

## Passkeys become the default; SMS and voice get an end date

Four dates describe the trajectory:

- **July 13, 2026:** Microsoft announces passkeys as the default in Entra ID.
- **August 25, 2026:** WebAuthn Level 3 becomes a W3C Recommendation.
- **September 1, 2026:** Entra ID begins auto-enabling passkeys for users registered with SMS and voice.
- **September 23, 2026:** Microsoft updates the SMS retirement schedule to February 1, 2027 for most users and July 1, 2027 for Global Administrators and external users.

This is a pre-planned deprecation of a weaker authenticator factor rather than a reaction to a specific disclosed defect. The operational exposure is change management: enrolments, recovery flows, and — notably — Global Administrator and external-user accounts still relying on SMS or voice will stop working on their respective deadlines, and the later July 1, 2027 date for those populations signals that they need more attention than a bulk switch. Auto-enablement on September 1 also means some tenants had passkey registration behaviour changed without a per-tenant action being taken, which is worth auditing in hindsight.

## Deprovisioning becomes a checkable requirement

On July 6, 2026, the SCIM 2.0 IPSIE profile draft (`draft-schreiber-scim-ipsie-profile-00`) appeared, spelling out what deprovisioning must revoke. It is a draft, so it is not yet a compliance yardstick, but it addresses a persistent gap: a disabled user record does not necessarily terminate live sessions, refresh tokens, or downstream application access. Enterprise buyers, according to the roundup, have started asking for revocation guarantees in terms a standard can express.

## Credential sprawl as the backdrop

The roundup cites GitGuardian's count of roughly 29 million new hardcoded secrets on public GitHub during 2025, with leaks tied to AI services up 81%. These are vendor-published aggregate figures reproduced without methodology in the source, so they should be read as directional. They are nonetheless the metric that explains the rest of the year's direction: long-lived embedded keys remain the dominant failure mode, and the agent-authorisation work described above is aimed squarely at it. The source does not claim any of those secrets were used maliciously.

## Risk framing

The roundup carries an informational rating, which fits the material as a whole — it is trend, roadmap, and standards-maturity content with no attacker-actionable specifics. The exception is the pointer to CVE-2026-47201: an identifier, a product, a class, and a CVSS 8.5 band, in a component that sits in the authentication path for a self-hosted identity provider. For organisations running authentik, that combination is more than background reading, even though the source gives nothing that supports an exploitability determination. A medium assessment applies to that item alone and reflects the split: real severity signal attached to an identity component, with no exploitation activity, no technical detail, and no confirmed patch information in the context.

## What to watch into 2027

- Whether ID-JAG advances from Internet-Draft to something with normative standing, which would settle the interoperability question the current stack leaves open.
- Whether the SCIM 2.0 IPSIE profile draft progresses toward a form that procurement actually can cite.
- The February 1 and July 1, 2027 Entra ID SMS and voice cut-offs, and how many external and privileged accounts are still on the retiring factors when they arrive.
- Whether the 2026 SAML signature-handling pattern continues into 2027, and whether a vendor advisory for CVE-2026-47201 appears with the version and defect detail this roundup omits.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=2026-in-identity-ai-agents-got-an-authorization-standard-passkey-97265d)

#Identity_Management #SAML_Signature_Handling #authentik #Passkeys #AI_Agent_Authorization #CVE_2026_47201