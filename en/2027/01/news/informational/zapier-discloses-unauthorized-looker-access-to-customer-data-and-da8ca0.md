# Zapier Discloses Unauthorized Looker Access to Customer Data and Configuration Records

![Zapier Discloses Unauthorized Looker Access to Customer Data and Configuration Records](http://vulners.com/static/img/thn.png)

## What happened

Zapier disclosed a security incident involving customer records and configuration data stored in its analytics environment. According to the company, an unauthorized third party used a Zapier team member’s account to gain access to Looker, Zapier’s analytics tool. The actor then abused the account’s existing permissions to query customer records and Zap configuration data between **March 30 and July 27, 2026**.

The available report does not identify a software vulnerability, CVE, malware, or technical flaw that enabled the initial takeover. It is therefore more accurately described as an **account-compromise and data-exposure incident** than as a confirmed vulnerability in Zapier or Looker. The method used to compromise the employee account remains unknown.

The March 30–July 27 window identifies the period of unauthorized Looker activity. The supplied information does not establish when the employee account was first compromised, whether access continued after July 27, whether other internal systems were reached, or whether any exposed credentials were subsequently used.

## Affected systems and data

The confirmed exposure concerns customer records and Zap configuration data that were accessible through Looker. Zapier did not disclose how many customers were affected, and the extent of credential exposure varies according to each customer’s configuration.

The principal risk involves sensitive values that customers entered directly into Zap steps rather than placing them in Zapier’s secure credential storage functionality. Potentially exposed value types include:

- API keys
- Bearer tokens
- Authorization headers
- Passwords
- Credentials embedded directly in URLs
- Secrets entered into Webhooks steps
- Secrets used in Code by Zapier steps, including the StoreClient utility

Zapier said it could not confirm which individual values were retained by the attacker or used afterward. Consequently, the evidence does not support a claim that every credential in these categories was stolen. At the same time, customers who placed secrets directly into affected configuration fields cannot assume that those values remained unseen.

No affected Zapier or Looker versions, connectors, releases, or code paths have been identified. Customers who exclusively used Zapier’s secure credential storage functionality have a materially different exposure profile, although the available report does not definitively establish that they were unaffected.

## How it was detected

The provided source does not describe the specific detection mechanism. It states that Zapier disclosed the incident after identifying unauthorized activity involving the team member’s account and its Looker access. The report does not indicate whether the activity was found through monitoring, internal review, customer reporting, an external disclosure, or another process.

## Response

According to Zapier, the company:

- Disabled the compromised access.
- Revoked associated sessions.
- Hardened authentication controls to enforce single sign-on SSO and multi-factor authentication MFA.
- Released a credential cleanup tool to help affected customers identify potentially exposed credentials.

The source does not provide the cleanup tool’s URL, detail its detection capabilities, or confirm whether Zapier completed a platform-wide credential-rotation effort.

## Confirmed facts, unconfirmed claims, and conditional risks

**Confirmed by Zapier:**

- An unauthorized third party used a team member’s account to access Looker.
- The actor abused existing permissions to query customer records and Zap configuration data between March 30 and July 27, 2026.
- Zapier disabled compromised access, revoked sessions, strengthened SSO and MFA requirements, and released a credential cleanup tool.

**Not established by the available report:**

- The initial method of account compromise
- The number of affected customers
- Whether any particular API key, bearer token, authorization header, password, or URL-embedded credential was retained
- Whether exposed credentials were used for secondary access
- Whether other Zapier or internal systems were accessed

If an exposed credential remains valid and grants access to a connected service, possible consequences include unauthorized data access, account modification, service impersonation, or additional access where the same credential is reused. These outcomes are conditional rather than confirmed, and their severity depends on each credential’s privileges, validity, and reuse.

## Official position

Zapier characterized directly embedded credentials as a configuration risk rather than a recommended security practice. Its position is that credentials entered directly into Zap steps are stored as part of the Zap configuration data instead of Zapier’s encrypted credential store. The company also stated that it cannot confirm which individual values were retained or used.

## Expert insight

This case illustrates that privileged analytics access can become a security boundary even when no vulnerable product is involved. The actor did not need to exploit a documented software flaw if a legitimate identity already provided sufficient permissions to query sensitive datasets. Organizations should therefore treat employee accounts, SSO enforcement, MFA, session governance, and analytics access as parts of the same control plane.

The incident also demonstrates why credential placement matters. A configuration platform can inadvertently become a secret repository when API keys, tokens, passwords, or authorization data are embedded in ordinary workflow fields. The absence of confirmed secondary misuse should not be interpreted as evidence that exposed credentials were harmless. The defensible conclusion is narrower: Zapier confirmed access to configuration data, but the exact secrets retained by the actor and any downstream exploitation remain unknown.

Investigators would need the affected-query logs, identity telemetry, and credential inventories to determine the full blast radius. Those materials are not described in the provided source, so the affected-user count and practical impact cannot yet be bounded reliably.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=zapier-discloses-unauthorized-looker-access-to-customer-data-and-da8ca0)

#Zapier #Looker #AccountCompromise #DataExposure #CredentialSecurity #IncidentResponse