# Fake Adobe Update Emails Deploy Remote Access Trojans at Scale

![Fake Adobe Update Emails Deploy Remote Access Trojans at Scale](https://gbhackers.com/wp-content/uploads/2026/12/f64083f6-1933-4c4b-ab66-c9fada9545b8.jpg)

## Executive Summary

Cofense researchers have documented a surge in fake software-update campaigns that impersonate Adobe, Zoom, Microsoft, Google, DocuSign, and tax-related brands. According to the supplied reporting, fake software-update lures increased more than fivefold from 2025 to 2026, while Adobe accounted for 57% of campaigns that spoofed a brand.

The lures are not tied to a vulnerability in Adobe products. They use phishing emails, plausible business pretexts, and landing pages that instruct recipients to install what is presented as a required software update. The installer delivers legitimate remote administration software, including ScreenConnect, which Cofense identifies as ConnectWise RAT. Once installed, the tool can provide attackers with persistent access to the endpoint.

The reporting indicates that ScreenConnect appeared in 60% of campaigns and was the only payload in 51%. Other observed tools include GoTo RAT, Datto RMM, FleetDeck, Splashtop, and Itarian RAT. The campaign’s operational importance comes from its ability to bypass trust-based controls, blend malicious sessions with ordinary help-desk traffic, and potentially transfer compromised systems to ransomware operators.

## Campaign Timeline and Growth

The available source describes the period from January 31, 2025, through October 31, 2026, based on fake software-update reports published by Cofense. It states that fake software-update lures rose more than fivefold from 2025 to 2026.

Cofense Intelligence expects the activity to remain at or above current levels through the end of 2026 and into 2027. This is the source’s assessment rather than a confirmed forecast, and the reporting does not provide a victim count, financial loss total, or confirmed number of downstream ransomware deployments.

## Targeted Brands, Sectors, and Geographies

The campaign primarily targets employees through workplace-themed lures involving shared documents, video meetings, and tax matters. Adobe was the most impersonated software brand:

- Adobe accounted for 57% of campaigns that spoofed a brand.
- Adobe appeared in 31% of all reported software-update campaigns, according to the supplied reporting.
- Zoom and Microsoft each accounted for 10%.
- Google accounted for 7%.
- DocuSign accounted for 6%.
- Tax-related brands, including the IRS, Canada Revenue Agency, and TurboTax, collectively accounted for 9%.

These percentages describe Cofense’s reporting sample and should not be treated as a measure of global prevalence. The source does not establish a reliable breakdown by industry, country, or victim organization. References to the IRS and Canada Revenue Agency indicate that some lures were tax-themed, but they do not demonstrate that either agency’s systems or email infrastructure were compromised.

## Attack Chain

### 1. Initial contact

The phishing message uses a familiar sender name and a plausible business purpose. Reported lures ask the recipient to open a shared document, join a video meeting, or deal with a tax matter. In one case identified under ATR 425200, a TurboTax-themed email linked to an Adobe-spoofing site that delivered ConnectWise RAT.

### 2. Fake update landing page

The link opens a page that claims the visitor must update Adobe, Zoom, DocuSign, or similar software to view the document or join the meeting. The page offers an installer and may first require the visitor to interact with a CAPTCHA box. According to the source, a CAPTCHA interaction appeared in 55% of reports.

### 3. Evasion and fingerprinting

Some landing pages fingerprint visitors or attempt to block defenders. The supplied reporting states that this behavior occurred in 66% of campaigns. In some cases, delivery was adapted to the visitor’s platform: Windows users received malware, Mac users received credential phishing, and Android users received Android malware.

### 4. Remote access payload delivery

Remote access tools were delivered in 99% of the reported campaigns. The principal payload was ScreenConnect, labeled ConnectWise RAT by Cofense. It appeared in 60% of campaigns and was the sole payload in 51%. Additional tools included:

- GoTo RAT in 10%
- Datto RMM in 8%
- FleetDeck in 5%
- Splashtop in 4%
- Itarian RAT in 3%

These figures describe the campaigns covered by the source and should not be extrapolated beyond the dataset.

### 5. Redundant access

About 39% of reports involved more than one remote access tool or credential-phishing component in the same campaign. This redundancy can preserve an access path if the initial payload is detected and removed. Multi-tool installations also complicate endpoint triage because a legitimate administrator tool may appear alongside an unauthorized instance.

## Malware and Infrastructure

The reported “malware” consists primarily of abused remote administration software rather than a newly disclosed exploit or bespoke trojan family. The tools may carry valid digital signatures and can be obtained as free or trial products. As a result, attackers gain a trusted binary without investing heavily in malware development or code-signing infrastructure.

Their network behavior may resemble a normal support session. A security scanner finding ConnectWise on a machine cannot determine whether an IT team or an attacker installed it. This ambiguity makes software allowlisting, installation-source monitoring, and contextual endpoint telemetry essential.

The source does not identify malicious versions of the named tools, specific command-and-control infrastructure, compromised Adobe update systems, or exploitable Adobe products. No Adobe product versions, operating-system ranges, CVE identifiers, exploit code, or update-mechanism bypasses are associated with this activity.

## Potential Impact

After the installer executes, the attacker may gain extensive control over the endpoint. The reporting describes the ability to:

- View screens and monitor user activity
- Capture administrator logins and financial records
- Deploy information stealers or ransomware
- Move laterally across the network
- Maintain access for months
- Upload additional malware
- Retain a second access route through additional remote tools or credential phishing

Initial access brokers may sell or transfer a foothold to ransomware groups. If that occurs, the original phishing email may become only the first link in a longer intrusion chain, making attribution and incident reconstruction more difficult.

## Attribution Claims and Confidence

No named threat actor, criminal group, or state-sponsored organization is identified in the supplied source. The reporting attributes its observations to Cofense and refers to relevant material in Cofense Active Threat Reports 411304, 425200, 424010, 424041, 425066, and 425087.

The campaign’s use of ConnectWise RAT, or the abusive deployment of legitimate remote administration tools, is a behavioral pattern rather than a sufficient basis for linking the activity to a specific actor. Any broader attribution would require infrastructure, operator, malware, or victim evidence not included in the context.

## Defender-Relevant Indicators

The source points to Cofense Active Threat Reports 411304, 425200, 424010, 424041, 425066, and 425087 as relevant sources of curated indicators. The context does not reproduce the underlying indicators, so specific file hashes, domains, IP addresses, or command-line patterns cannot be listed here without inventing information.

Observable behaviors supported by the reporting include:

- Remote administration installers launched from links in unsolicited or unexpected email
- Unapproved instances of ScreenConnect, GoTo RAT, Datto RMM, FleetDeck, Splashtop, or Itarian RAT
- Multiple remote access tools installed during a single incident
- Signed binaries running outside an approved deployment path or help-desk workflow
- Landing pages that combine brand impersonation, a CAPTCHA interaction, browser fingerprinting, and an installer download
- Platform-specific delivery involving malware, credential phishing, or Android malware

## Assessment Scope

This is a social-engineering-led delivery operation, not a software vulnerability campaign. There is no evidence in the context that Adobe’s update infrastructure was compromised or that an Adobe product was exploited. User interaction and installer execution are required for the described endpoint compromise.

The real-world impact can nevertheless be severe because a successful payload can open a privileged, persistent access channel on the victim’s computer. Exposure then depends on the user’s account privileges, endpoint controls, credential hygiene, segmentation, persistence mechanisms, and any subsequent malware deployment.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=fake-adobe-update-emails-deploy-remote-access-trojans-at-scale-0a8410)

#AdobePhishing #ScreenConnect #RemoteAccessTrojan #PhishingCampaign #RATMalware #CyberSecurity