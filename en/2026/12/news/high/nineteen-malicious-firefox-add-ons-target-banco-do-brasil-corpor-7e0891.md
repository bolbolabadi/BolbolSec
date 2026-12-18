# Nineteen Malicious Firefox Add-ons Target Banco do Brasil Corporate Banking Credentials

![Nineteen Malicious Firefox Add-ons Target Banco do Brasil Corporate Banking Credentials](nineteen-malicious-firefox-add-ons-target-banco-do-brasil-corpor-7e0891.png)

## Executive summary

According to Socket's Threat Research Team, 19 malicious add-ons were discovered on Mozilla's official add-ons site, AMO (addons.mozilla.org), where they were distributed as Firefox extensions with credential-stealing functionality.

The reported target was corporate users of Banco do Brasil, one of Brazil's largest financial institutions. The extensions reportedly collected internet banking credentials, session cookies, and one-time codes. Such data could allow attackers to authenticate as victims or reuse active banking sessions, although the source does not provide evidence of successful account takeover, transaction fraud, or a known victim count.

This incident is best characterized as a trusted-distribution and browser-extension supply-chain campaign. It does not rely on a vulnerability in Firefox and no CVE identifier is associated with the activity in the supplied source.

## Campaign timeline

- **15 December 2026:** The cited ThreatCluster report was published, summarizing Socket's Threat Research Team findings.

No earlier discovery date, campaign start date, extension publication timeline, removal date, or subsequent response timeline is provided. The available material therefore supports only a single dated reporting event.

## Targeted sectors and geographies

The reported victim population is limited to **corporate users of Banco do Brasil** in **Brazil**. No other banks, sectors, countries, or browser platforms are identified as targets in the source.

The focus on a named financial institution and corporate banking credentials suggests a financially motivated collection campaign. That is a threat characterization rather than an actor attribution: the source does not identify an operator or establish the motivation of any named group.

## Malware and distribution model

The source describes **19 malicious Firefox add-ons** hosted on AMO. Their apparent purpose was to harvest:

- Corporate internet banking credentials;
- Session cookies; and
- One-time authentication codes.

Malicious browser extensions can access sensitive information when granted broad site-access permissions, including page content, form inputs, and authentication material. In this campaign, installation of the add-on would be the infection prerequisite; no Firefox exploit or drive-by exploitation chain is reported.

Using the official Mozilla add-ons portal as the distribution channel likely increased user trust and made the threat harder to recognize than a plainly suspicious download from an unknown website. The source does not describe the add-on names, publisher accounts, obfuscation methods, permission sets, persistence mechanisms, or update behavior.

## Infrastructure and data exfiltration

No command-and-control servers, domains, IP addresses, hosting providers, exfiltration endpoints, or other technical infrastructure are identified in the available source. The add-ons likely required an external destination to transmit collected banking data, but no such infrastructure can be responsibly named from the material provided.

Likewise, there are no reported indicators of compromise in the conventional sense of hashes, URLs, domains, or file paths. Defender teams would need the individual add-on identifiers or extension artifacts to create precise blocking and hunting rules.

## Attribution assessment

No threat actor, criminal group, malware family, or country-state attribution is provided. Socket's Threat Research Team is the **research source**, not an attribution for the campaign operator.

Accordingly, the attribution confidence is **very low**: there is insufficient evidence to connect the activity to any named actor or group. Any claim that the campaign was conducted by a particular organization would go beyond the supplied source.

## Defender-relevant observations

The reported collection of credentials, cookies, and one-time codes creates several potential consequences:

- **Credential theft:** Stolen usernames and passwords may enable direct account access.
- **Session hijacking:** Captured session cookies may permit reuse of an authenticated banking session.
- **One-time-code interception:** Theft of a one-time code may weaken transaction authorization or multi-factor authentication, depending on how the bank implements and validates the code.
- **Financial fraud risk:** A compromised corporate banking session may expose payment workflows and transaction capabilities.

The source does not confirm whether transactions were initiated, whether additional banking data was accessed, or whether any one-time code was successfully submitted by the attacker.

## Scope and limitations

The evidence is limited to a short report and does not disclose the 19 add-ons' identifiers, publishers, removal status, or forensic artifacts. It also does not establish how many users installed the extensions or whether Banco do Brasil issued an incident notification. The absence of a CVE reflects the nature of the campaign, which abused the legitimate extension installation and permission model rather than exploiting a software vulnerability.

This lack of technical scoring data should not be interpreted as proof of low operational impact. The potential impact on an affected corporate account is significant, while the actual realized impact cannot be quantified from the available source.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=nineteen-malicious-firefox-add-ons-target-banco-do-brasil-corpor-7e0891)

#FirefoxAddons #BrowserExtension #CredentialTheft #SupplyChainSecurity #BancoDoBrasil #ThreatIntelligence