# Hostile Harbor Phishing Kit Automates 2,800 Microsoft 365 Account Takeovers

![Hostile Harbor Phishing Kit Automates 2,800 Microsoft 365 Account Takeovers](hostile-harbor-phishing-kit-automates-2-800-microsoft-365-accoun-fc5ca8.png)

## Executive summary

The Hostile Harbor phishing kit is an automated adversary-in-the-middle operation targeting Microsoft 365 identities. According to Huntress, the kit was used in more than 2,800 account takeovers across 265 organizations, with persistent access established through a fraudulent TOTP authenticator named ‘NO_DEVICE.’

The activity was identified by Huntress in September 2026, although the campaign reportedly dates back to February. Its infrastructure reportedly overlaps with RedLogin, a phishing operation uncovered by Push Security, but Huntress assessed that Hostile Harbor represents significant developments in the attack chain.

This is not a documented software flaw in Microsoft 365. The attack targets the identity, authentication, OAuth, and collaboration ecosystem through phishing, token theft, malicious application registration, and post-compromise access.

## Campaign timeline

- **February 2026:** The earliest activity associated with the campaign was reportedly observed.
- **September 2026:** Huntress researchers identified malicious activity involving Hostile Harbor.
- **December 15, 2026:** BleepingComputer reported that the kit had enabled more than 2,800 Microsoft 365 account takeovers across 265 organizations.

The rapid progression from initial access to a follow-on attacker sign-in is a defining feature of the campaign. Huntress observed a quickest interval of 18 seconds and a median of 3.5 minutes. Approximately 80% of the observed incidents followed the fully automated takeover path.

## Initial access and lure themes

The attacks begin with malicious messages sent from previously compromised business contacts. The messages use themes associated with invoices, electronic-signature requests, and document-sharing notifications, making them appear to originate from familiar business workflows.

The links abuse legitimate services such as SendGrid, Google, Smartsheet, OneDrive, and Microsoft’s authentication platform to redirect victims to phishing pages. This approach places the initial redirect within services often trusted by defenders and may reduce the likelihood of domain- or URL-based alerts.

Before using a trusted service in the flow, the attacker registers applications in Microsoft tenants and generates legitimate-looking Microsoft authentication URLs. Huntress associated 11 applications with Hostile Harbor activity, with each application reportedly used for up to nearly two weeks.

## Phishing kit and anti-analysis features

Hostile Harbor uses PHP-based pages designed to resemble a normal Microsoft sign-in interface. Before presenting the credential form, the kit applies several mechanisms intended to exclude researchers, bots, and automated scanners:

- Cloudflare Turnstile
- IP filtering
- Additional anti-analysis controls

After a victim submits credentials, the kit relays the password through residential proxies located in the victim’s area. According to Huntress, this geographic proximity is intended to evade Conditional Access policies that might block sign-ins from unusual locations.

The victim is then prompted to approve an MFA request. When approval occurs, the resulting token is sent to the attacker’s infrastructure. The kit uses the captured authentication material to register the attacker-controlled TOTP authenticator ‘NO_DEVICE,’ allowing continued access after a password reset or session revocation.

The campaign can therefore produce durable account compromise rather than a short-lived authenticated session.

## Post-compromise activity

After obtaining account access, the attackers attempt to:

- Access victim mailboxes.
- Create inbox rules that conceal selected emails.
- Access SharePoint and other Microsoft 365 services.
- Reach Microsoft 365 administrative services where the compromised account’s permissions allow it.

These actions support both collection of information and concealment of the intrusion. Inbox rules are particularly important because they can hide messages that might prompt an administrator or user to report suspicious activity.

## Targeted sectors and geographies

The supplied intelligence identifies 265 affected organizations but does not name specific sectors. It also does not provide a breakdown of targeted industries or victim geographies.

The use of residential proxies near each victim suggests that the operation was not dependent on one fixed geographic origin. The proxy selection appears intended to adapt authentication attempts to the victim’s location, but it does not establish where the attackers themselves were located.

## Attribution and infrastructure claims

No named threat actor or criminal group is identified in the supplied intelligence. The established naming is limited to the tools and campaigns:

- **Hostile Harbor:** The phishing kit and attack chain documented by Huntress.
- **RedLogin:** A separate phishing operation uncovered by Push Security whose infrastructure reportedly overlaps with Hostile Harbor.

According to Huntress, the infrastructure overlap connects Hostile Harbor with RedLogin at the operational level. However, the supplied intelligence does not identify a common operator, state sponsor, criminal organization, or individual. Any broader attribution beyond infrastructure overlap would be unsupported by the available source.

The confidence assessment for the reported activity is therefore **high**, based on Huntress telemetry and analysis, while confidence in a specific actor attribution is **low** because no actor is named and the source only discusses overlap with RedLogin.

## Defender-relevant indicators and behaviors

The supplied report highlights the following observable indicators:

- Unexpected registration of a TOTP authenticator, particularly one named ‘NO_DEVICE’
- Multiple account sign-ins from the same datacenter IP address
- Unusual OAuth authentication failures
- Rapid session handoffs
- Suspicious inbox rules
- Application registrations and authentication URLs associated with 11 attacker-created Microsoft applications
- Password relay traffic routed through residential proxies near the victim
- A short gap between the victim’s initial sign-in and a subsequent attacker sign-in
- Post-compromise access to mailboxes, SharePoint, and Microsoft 365 administrative services

These behaviors provide better detection opportunities than the phishing URL alone because trusted hosting services are used throughout the chain and the phishing page is designed to resist automated analysis.

## Expert insight

Hostile Harbor demonstrates why session revocation and password resets alone may be insufficient response measures. The fraudulent ‘NO_DEVICE’ TOTP registration can survive both actions because it remains attached to the account as an authentication method. Recovery therefore requires a broader identity review that covers authenticators, OAuth applications, delegated permissions, sessions, inbox rules, and other potential persistence mechanisms.

The campaign also illustrates a weakness in approval-based MFA: a user can be induced to approve a legitimate-looking request, allowing the phishing operator to intercept the resulting token. Phishing-resistant FIDO2 security keys and passkeys address that specific gap by binding authentication to the legitimate user’s device rather than relying on an approval prompt that can be socially engineered.

Trusted-service URL abuse further reduces the value of basic URL filtering. Defenders should combine identity analytics, OAuth governance, conditional access, mailbox-rule monitoring, and authenticator lifecycle auditing rather than treating suspicious links as the sole detection layer.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=hostile-harbor-phishing-kit-automates-2-800-microsoft-365-accoun-fc5ca8)

#Microsoft365 #Phishing #AdversaryInTheMiddle #OAuth #IdentitySecurity #AccountTakeover