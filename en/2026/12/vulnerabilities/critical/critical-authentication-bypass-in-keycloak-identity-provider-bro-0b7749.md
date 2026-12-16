# Critical Authentication Bypass in Keycloak Identity-Provider Broker Login (CVE-2026-127227)

![Critical Authentication Bypass in Keycloak Identity-Provider Broker Login CVE-2026-127227](critical-authentication-bypass-in-keycloak-identity-provider-bro-0b7749.png)

## Overview

CVE-2026-127227 is a critical authentication-bypass flaw in the Keycloak identity and access management platform. The vulnerability is rooted in how Keycloak records state in the authentication session when an identity-provider (IdP) broker login flow finishes: the flow is marked as completed, but the session does not retain a reliable binding to the user who actually completed it. Because of that missing binding, a remote attacker who already controls a valid brokered account can manipulate which local user the session is treated as, effectively logging in as anyone in the realm—including a realm administrator—without presenting the victim's password or one-time MFA factor.

The vulnerability is rated CVSS 9.6 (critical). The cited advisory does not include the vector breakdown, exploit code, or a public proof of concept, and there is no indication of active exploitation in the supplied intelligence. That said, the attack path is conceptually simple for any actor able to obtain an account at a configured external identity provider, which makes the issue severe in federated environments.

## Technical Details

When a Keycloak realm is configured with an identity-provider broker, an external user authenticates at the external IdP, Keycloak creates or links a local account, and the session is expected to carry the authenticated identity forward. CVE-2026-127227 disrupts that contract: the completion state is set, but the identity associated with that completion is not properly tracked. A remote attacker who controls the brokered account can therefore influence which local principal the in-flight session resolves to once the broker flow is deemed complete.

The consequences of a successful exploit include:

- Authentication bypass for arbitrary local users, including realm administrators.
- Bypass of password and MFA requirements, because the victim is never asked to authenticate locally.
- Potential escalation to full administrative control of the affected realm, depending on what that realm protects.

The attack requires network reachability to the Keycloak service and a valid account at a configured external identity provider. It does not require prior compromise of any local account, knowledge of any local credential, or interaction with the victim.

## Affected systems

- Keycloak deployments that use **identity-provider broker login** and that exhibit the vulnerable authentication-session handling described in the advisory.
- Realms in which external identities can be created, registered, or otherwise obtained by an untrusted party—self-service registration at a configured IdP, an open corporate IdP, an academic federation, or any environment that brokers identities from low-trust providers are particularly exposed.
- Realms whose broker login is reachable without additional gating such as network allowlists, strong IdP-side controls, or strict account-link policies.
- The cited advisory does not specify exact affected or fixed Keycloak version numbers; deployments on any Keycloak release that performs broker login cannot be assumed safe without consulting the official Keycloak security advisory for version boundaries.
- Deployments that do not use identity-provider broker login, or whose brokered IdPs are tightly controlled, are less exposed but should still be validated against the vendor advisory.

## Mitigation

Because the supplied context does not name a concrete fixed release, exact patching guidance must come from the corresponding official Keycloak security advisory. The following actions reflect what can be stated from the available information:

- Consult the official Keycloak security advisory to confirm affected and fixed versions, then upgrade to a fixed release as soon as operationally feasible.
- Until patching is possible, disable or strictly restrict identity-provider broker login for untrusted or self-service account populations where feasible.
- Where broker login must remain enabled, harden the trust boundary at the identity provider: limit which external identities may participate, enforce strong controls at the IdP, and review account-linking policies so that a brokered identity cannot quietly assume a different local principal.
- Monitor broker-login completions and the immediately following events in Keycloak authentication and administrative logs for signs that the active local principal changed relative to the externally authenticated identity.
- After applying the fix, invalidate existing authentication sessions, because vulnerable sessions may still carry the unsafe flow-completion state.
- Re-evaluate any federated trust assumption in the realm: an authentication-bypass that lands on realm administration effectively compromises every application behind Keycloak.

## Detection guidance

Detection should focus on the relationship between a completed broker login and the local principal that subsequently accesses the realm, rather than on the success of a single login event. Useful patterns to look for include:

- A broker flow completing for one external identity, followed by access under a different local account.
- Session or token issuance events in which the local principal does not match the broker-authenticated identity.
- Realm-administrator activity, role changes, or client configuration changes shortly after a broker login from an external account.
- Anomalous links between low-privilege brokered accounts and high-privilege local users.

Because the supplied context does not name the specific audit event types or log fields, these patterns should be validated against the deployed Keycloak logging configuration.

## Indicators and exposure assessment

No indicators of compromise, exploit code, or reports of in-the-wild exploitation are included in the supplied intelligence. Treat that as an absence of evidence rather than evidence of absence: a critical, remotely triggerable authentication bypass of this kind is typically valuable to attackers, and any deployment with federated identities is a realistic target until a fix is applied.

## What remains unconfirmed

The supplied context does not provide exact affected or fixed version numbers, a vendor patch URL, a vendor-recommended workaround, or a list of specific audit events. Administrators should rely on the official Keycloak security advisory to confirm these before finalising remediation decisions.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=critical-authentication-bypass-in-keycloak-identity-provider-bro-0b7749)

#Keycloak #CVE_2026_127227 #AuthenticationBypass #IdentityProvider #IdentityAndAccessManagement #Cybersecurity