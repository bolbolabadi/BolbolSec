# Com Vishing Campaign Turns Help-Desk Calls Into Cloud Data Theft

![Com Vishing Campaign Turns Help-Desk Calls Into Cloud Data Theft](com-vishing-campaign-turns-help-desk-calls-into-cloud-data-theft-6acbd1.png)

## Executive Summary

A Com-linked threat campaign is combining voice phishing with adversary-in-the-middle (AiTM) phishing to compromise cloud accounts across healthcare, finance, and legal sectors. Unit 42 reports that callers impersonate internal IT help-desk personnel, explain a fabricated login problem, and direct employees to a phishing site tailored to the organization.

The fraudulent pages relay authentication traffic in real time, allowing attackers to intercept passwords, one-time codes, and session tokens. After gaining access, the actors enroll their own multi-factor authentication (MFA) devices, abuse cloud administration capabilities, install malicious browser extensions in some cases, locate sensitive files, and exfiltrate data. Unlike ransomware operations, these campaigns prioritize rapid data acquisition and non-encryption extortion.

The supplied intelligence does not identify a software vulnerability, CVE, affected product versions, or a vendor patch. The affected security surfaces are organizational identity workflows, MFA enrollment and recovery, session management, browser extensions, cloud sharing tools, and repositories containing customer, patient, hiring, legal, and other sensitive records.

## How the Attack Chain Works

The campaign begins with a phone call rather than an exploit against a vulnerable system. An attacker posing as IT support tells an employee that there is a problem with the employee’s account and provides a custom web address for troubleshooting.

That page functions as an AiTM proxy. It forwards the employee’s interaction with the genuine identity service while also capturing the authentication material. According to the report, the actors can obtain:

- Passwords entered on the fake page
- Live MFA codes or passkey-related authentication activity
- Session tokens that may allow access without a fresh MFA prompt

After authentication, the attackers seek a durable foothold. Unit 42 reports that they enroll attacker-controlled MFA devices and misuse legitimate cloud utilities to discover and export organizational data. In some cases, they deploy malicious browser extensions or initiate extortion through email, Microsoft Teams, and Tor-hosted chat sites.

This approach makes the call itself an initial-compromise vector. The resulting damage depends heavily on the compromised account’s permissions and the sensitivity and scale of the data available through it. A broadly privileged or extensively synchronized account could expose large volumes of information without requiring conventional endpoint malware.

## Shared Tools and Campaign Infrastructure

The available reporting indicates that Com-linked actors share infrastructure, phishing kits, and post-compromise tooling across multiple clusters. Push Security reportedly identified an Okta variant of Doko’s Panel with a custom backend path, and Unit 42 subsequently observed the same path across multiple Com domains.

Microsoft also flagged passkey lure domains linked to Cloudflare Pages. These examples show how attackers adapt familiar authentication experiences to different identity providers and cloud services while reusing underlying infrastructure.

One crew reportedly distributed a fake browser extension named “Google Chrome” through browser Developer Mode. Its reported capabilities included:

- Recording keyboard input
- Stealing Microsoft and Google cookies
- Scanning QR codes used for MFA tokens
- Streaming webcams

Installing such an extension could give attackers access to information beyond the credentials entered during the initial AiTM session. The combination of session-cookie theft, QR-code capture, and webcam access increases the potential for account takeover and surveillance.

## From Initial Access to Cloud-Scale Collection

The reported tactics show an operational progression beyond ordinary credential phishing. Vortex reportedly reused a phone identified as “Pixel 10a” when enrolling rogue MFA methods. Cinder reportedly replayed Duo session tokens to avoid MFA prompts and used Python scripts to operate on SharePoint and OneDrive.

These behaviors indicate that the actors are moving toward identity persistence, token replay, automated cloud interaction, and bulk collection. They are not merely seeking a single authenticated session; they are attempting to make access repeatable and scalable across cloud resources.

The source identifies Com-linked actors including Bling Libra, also known as ShinyHunters, along with Redact, Pink, Falcon, Helix, Vortex, and Cinder. Google reportedly tracks some activity involving Helix, Vortex, and Cinder as UNC6671. Unit 42 assesses with moderate confidence that Helix developed the fake Chrome extension, although the tool may also be shared by other crews.

## Who Is Being Targeted

The campaign primarily targets healthcare, finance, and legal organizations in the US, UK, and Australia. English-speaking businesses with remote personnel and substantial reliance on cloud applications appear prominently represented in the supplied intelligence.

The targeting mix changed during the reported period. Finance firms were targeted twice as often as healthcare organizations in August, while healthcare became the leading victim category in September and October. US organizations represented 76.2% of tracked subdomains in October. The source excerpt ends at that point, so it does not support a reliable comparison for the remaining geography.

The exposed data categories are especially consequential. Unit 42 reports that some compromises involved tens of millions of customer relationship management (CRM) and hiring records. No complete victim count or aggregate financial loss was disclosed, so the campaign’s full financial impact remains unknown.

## Why the Cloud Environment Matters

The attack does not depend on a server-side software flaw. Instead, it abuses valid authentication, enrollment, administration, and sharing functions that are designed to help organizations work remotely. That distinction matters for defensive planning because traditional vulnerability-based prioritization may miss the relevant controls.

A successful compromise can create several secondary risks:

- Stolen session tokens may permit continued access without repeating the usual MFA prompt.
- Rogue MFA enrollment can provide attackers with persistent access that survives a password reset.
- Cloud utility abuse may enable broad file discovery, sharing changes, bulk downloads, or administrative actions.
- Malicious browser extensions may expose credentials, session cookies, MFA data, and other sensitive browser content.
- Webcam capture and QR-code scanning extend collection beyond standard phishing inputs.
- Extortion through trusted collaboration channels can increase pressure and reduce the victim’s ability to assess the threat independently.

For healthcare, finance, and legal organizations, a compromised cloud identity may therefore affect far more than the account holder. Shared drives, CRM systems, hiring repositories, collaboration platforms, and administrative connections can turn one successful social-engineering interaction into a broad disclosure event.

## Law-Enforcement Activity

The campaign has not operated beyond the reach of law enforcement. Unit 42 reports arrests connected to Bling Libra, including suspected members named “Rey” and “Umbreon,” as well as an alleged operator of a Bling Libra leak site.

These actions may disrupt personnel, extortion infrastructure, or campaign support. They do not, however, eliminate the underlying weaknesses exploited by the activity. The same social-engineering approach, AiTM kits, identity-enrollment abuse, and cloud abuse techniques can remain useful to other actors.

## Defensive Priorities

Organizations can reduce exposure by treating every unsolicited help-desk request as a potential security event. Help-desk calls that lead to authentication pages, MFA enrollment, passkey setup, session troubleshooting, browser extension installation, QR-code disclosure, or remote webcam access require independent verification.

Identity controls are particularly important. MFA enrollment and recovery should be restricted to approved administrative workflows and protected by strong verification. Alerts should fire when a new authentication method or device is registered, particularly if registration follows a phone-based support interaction.

Cloud telemetry can help expose the next stage of the attack. Relevant signals include new device enrollment, unusual session creation, token replay, consent changes, mailbox or file access patterns, bulk downloads, sharing modifications, and use of administrative tools. Session revocation, unauthorized MFA removal, credential rotation, OAuth-grant review, and browser-device registration review may be necessary after a suspected compromise.

Browser controls also matter. Browser-device management and extension allowlisting can reduce the chance that an unapproved Developer Mode extension gains persistent access. Least-privilege policies for users, service accounts, and cloud integrations can limit the amount of data reachable from a compromised identity.

No patch is available because no vulnerable product or CVE is identified in the supplied source. Defensive value instead comes from stronger identity assurance, enrollment governance, session monitoring, extension control, and limits on bulk cloud access.


#CloudSecurity #Vishing #AiTMPhishing #IdentitySecurity #HealthcareSecurity #FinancialSecurity