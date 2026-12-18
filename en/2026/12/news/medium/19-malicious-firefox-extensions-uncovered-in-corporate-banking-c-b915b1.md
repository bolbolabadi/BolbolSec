# 19 Malicious Firefox Extensions Uncovered in Corporate Banking Credential Theft Campaign

![19 Malicious Firefox Extensions Uncovered in Corporate Banking Credential Theft Campaign](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgORTbmcy7dgZ2SWIc3xUqA-fbcJNza8i-a6JFY9wSp9R_BhLIp0-g7hCbgrrhtZAsO3RXvdhKJ_JHf658CSSUTyn50AW1o1UE1Ny8vyqu4wCIV6A074_SnMEpM9H2h2fxdRoNDKadvLkYQ0GDEFHaWpkW5mXmJtSZjbbGjFfbSkJPx08KJ-rAOuwM7KdBZ/s1600/firefox-malware.jpg)

## Campaign Overview

A cluster of 19 malicious Firefox browser extensions has been identified in a campaign explicitly aimed at corporate banking users. According to a report published on 2026-12-15 by The Hacker News, the extensions are designed to harvest three categories of high-value data from infected endpoints: corporate banking passwords, authentication session cookies, and one-time passcodes (OTPs) used to satisfy multi-factor authentication (MFA) challenges.

The reporting describes this as a malicious-extension campaign, not a vulnerability in Firefox itself. There is no CVE identifier, no patchable flaw, and no affected version range in the supplied material — the attack surface is the browser as a host for attacker-controlled add-ons rather than the browser as a piece of vulnerable software.

## Targeted Assets and Sectors

The headline specifically references **corporate banking**, distinguishing this cluster from consumer-focused infostealer extensions. This targeting implies monetization paths typical of business banking compromise:

- Payment diversion fraud against business accounts
- Business email compromise chained from a trusted, authenticated session
- Resale of harvested corporate banking sessions on criminal marketplaces
- Lateral reuse of harvested credentials against internal SSO-protected services

The geographic scope, named institutions, and install counts are not disclosed in the supplied material and remain unknown at the time of writing.

## Capability Breakdown

The three data categories imply three distinct attacker capabilities, each addressed at a different layer of the authentication stack:

| Data captured | Likely mechanism | Attacker capability |
|---|---|---|
| Passwords | Form-grabbing or keystroke capture on banking pages | Credential theft for offline reuse or resale |
| Session cookies | Cookie-store access via extension storage/cookies API | Replay of an already-authenticated session, bypassing the login event |
| One-time codes | Page-content interception of OTP/MFA fields | Defeat of step-up authentication, enabling full account takeover |

The OTP-and-cookie pairing is the critical combination. A live session cookie alone extends access until the session expires; combined with a captured OTP, an attacker can complete a fresh authentication challenge and act as the legitimate user, including initiating transactions. Because the user typically sees no failed-login event, prompt fraud-detection callbacks are unlikely to fire.

## Distribution and Detection Posture

Although the source material does not describe the delivery vector, malicious Firefox extensions in this class are typically distributed through:

- Curated listings or clone add-ons mimicking legitimate tools
- Search-result poisoning and sponsored placement
- Affiliate or social-engineering campaigns directing users to install a "helpful" banking, productivity, or security-themed extension
- Side-loaded installs bypassing the official add-on directory

Detection is primarily behavioral rather than signature-based. An extension reading page content on financial domains, injecting scripts on banking portals, or exfiltrating captured values to a remote endpoint can resemble legitimate add-on activity, and endpoint products that do not inventory or control browser extensions may not surface the activity at all.

## Attribution

No actor, group, or threat-cluster name is named in the supplied reporting. Attribution is therefore **unknown on the basis of the available material**. Any linkage to a previously tracked campaign — for example, clusters previously observed targeting Latin American or European corporate banking via browser add-ons — would require additional corroborating reporting and cannot be asserted from the present context.

## Reporting Gaps

The supplied material does not include the following operational details, all of which are necessary for a complete defender assessment:

- Extension names, addon.mozilla.org IDs, and SHA-256 hashes
- Requested permission sets, host permissions, and Manifest V2 vs. Manifest V3 status
- Obfuscation methods and exfiltration endpoints
- Install counts and geographic distribution of victims
- Campaign start date and dates of activity
- Confirmation of independent verification versus researcher assertion of functionality
- Mozilla's removal status for any of the listed extensions

Without these inputs, it is not possible to confirm whether any of the extensions remain live, whether the theft functionality has been independently verified, or whether the campaign is still active. This article should be read as an early-warning summary based on headline-level reporting.

## Defender-Relevant Indicators (as reported)

The supplied context provides no technical indicators of compromise (extension IDs, hashes, URLs, IPs, or JA3 fingerprints). Defenders should therefore treat the campaign as a class to hunt rather than a list to block, and prioritize the following behavioral signals:

- Outbound HTTPS traffic from Firefox to unfamiliar domains immediately following visits to corporate banking portals
- Extension processes reading from `cookies.sqlite` or interacting with the browser cookie store
- Newly installed extensions requesting `<all_urls>` or wide financial-domain host permissions
- OTP field reads or DOM mutations on banking login pages originating from extension content scripts

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=19-malicious-firefox-extensions-uncovered-in-corporate-banking-c-b915b1)

#Firefox #BankingTrojan #Infostealer #BrowserSecurity #OTPTHEFT #CyberCrime