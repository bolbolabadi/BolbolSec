# Hugging Face Spaces Became a Launchpad for AI-Built Brand Phishing

![Hugging Face Spaces Became a Launchpad for AI-Built Brand Phishing](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hugging-Face-AI-phishing-pages.webp)

## Overview

A coordinated phishing campaign used the reach and familiar domain of Hugging Face Spaces to distribute convincing fake login pages. Aikido Security identified 42 pages that impersonated 28 brands, including Microsoft, Google, PayPal, Chase, and Coinbase. Researchers associated 29 of those pages with DeepSite, Hugging Face’s AI website builder.

The pages appeared at `hf.space` addresses and were designed to collect passwords and other sensitive information. Some requested one-time sign-in codes, card details, or personal data. A Microsoft-themed clone redirected visitors to the genuine Outlook site after collecting their information, giving the interaction an added appearance of legitimacy.

This was not a vulnerability in Hugging Face’s AI models, datasets, or referenced sign-in services. The security issue was the use of a trusted development and demonstration platform to host attacker-controlled content.

## How the campaign operated

Hugging Face Spaces hosts applications from Git repositories. By publishing the phishing sites as Spaces, attackers placed them behind recognizable infrastructure without necessarily compromising the platform itself. A link to an `hf.space` host might not resemble a conventional suspicious domain, particularly when the landing page reproduced the branding and authentication workflow of a well-known service.

Aikido connected 29 pages to DeepSite using project tags, “Made with DeepSite” badges, and records of changes to the sites. One fake Microsoft login page had 15 recorded changes, 14 occurring within approximately 90 minutes. Those changes were expressed as plain-language instructions, and researchers found no indication that the operator manually wrote the underlying code.

This development pattern demonstrates how AI-assisted website generation can lower the time and skill required to produce multiple branded phishing flows. It does not, by itself, prove that every asset was AI-generated or establish who operated the campaign.

## What the pages attempted to collect

The observed pages used several data-collection tactics:

- Passwords for impersonated accounts
- One-time sign-in codes
- Card and bank details
- Personal information

The range of targets created risks beyond a single stolen password. Submitted information could support account takeover, session theft, financial fraud, phishing of other contacts, or identity-data abuse. A request for a one-time code was particularly concerning because such codes can help an attacker complete authentication beyond the initial password entry.

The presence of HTTPS did not change the nature of the threat. Encryption protected traffic between the visitor and the phishing page, but it did not verify that Microsoft, Google, PayPal, Chase, Coinbase, or another impersonated organization controlled the site.

## Timeline and response

Aikido found the pages on October 16, 2026, and reported them to Hugging Face the same day. At that point, 34 pages were still live and eight had already been paused. By October 29, all 42 were reportedly paused or no longer publicly reachable.

Researchers had no visitor records, so the number of people who opened the pages could not be established. The number of credential submissions and resulting account compromises also remains unknown. The absence of confirmed victim totals should not be interpreted as evidence that nobody was deceived.

Although the pages disappeared from public access, the information collected before takedown cannot be retrieved through a hosting-platform takedown. Retrospective investigation is therefore necessary wherever a device, email, or account may have interacted with the reported infrastructure.

## Why trusted-platform abuse matters

This campaign illustrates a broader distinction between a platform being technically compromised and an attacker using a legitimate platform for abuse. Visitors did not need to exploit a flaw in Hugging Face to reach the phishing content. They only needed to follow a link and trust a familiar host.

AI-assisted development may further accelerate this pattern. The ability to issue natural-language change requests and refresh multiple pages quickly allows attackers to adjust branding, data fields, and redirect behavior while reducing the time between campaign creation and distribution. Security controls therefore need to examine not only known malicious domains but also the use of otherwise legitimate services for unexpected authentication workflows.

## Detection and incident response

A retrospective review can use DNS, proxy, firewall, email-gateway, and authentication records to identify possible interactions with the campaign. Evidence should be interpreted carefully: an email-gateway match establishes that a message contained a link, while a network connection establishes that a device contacted the host. Neither alone proves that a person entered credentials.

Unexpected `hf.space` links associated with requests for passwords, one-time codes, payment details, or personal information warrant review. For Microsoft 365 environments, account activity should also be checked for unfamiliar authentication methods and unauthorized mailbox-forwarding rules, both of which are relevant indicators of mailbox compromise.

Completing an additional sign-in step does not necessarily rule out compromise. Stolen session cookies may remain valid even after a later authentication step. Password resets alone may therefore be insufficient without revoking active sessions and reviewing sign-in history.


#HuggingFace #DeepSite #Phishing #CredentialTheft #TrustedPlatformAbuse #CyberSecurity