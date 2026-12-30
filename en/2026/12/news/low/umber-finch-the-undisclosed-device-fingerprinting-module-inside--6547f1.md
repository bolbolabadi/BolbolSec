# Umber Finch: The Undisclosed Device Fingerprinting Module Inside Claude Desktop

![Umber Finch: The Undisclosed Device Fingerprinting Module Inside Claude Desktop](umber-finch-the-undisclosed-device-fingerprinting-module-inside--6547f1.png)

## Executive summary

Anthropic has confirmed that an encrypted component named **Umber Finch** — shipped as the file **umber-finch.bin** — operated inside its consumer Claude applications and gathered detailed device-identity data without prior public disclosure. The company describes the module as part of a fraud-prevention experiment that ran between **December 15 and 27**, aimed at countering mass registration of fake accounts and their resale to banned users or to users in unsupported regions.

The mechanism is now disabled for all users, the code is removed by updating to **Claude Code 20.3155.2**, and Anthropic says it is deleting the collected data except where legally required to retain it. The component was discovered by a Chinese software developer rather than surfaced through Anthropic's own disclosure or review process.

No CVE, advisory identifier or vulnerability record is attached to this event. Nothing in the reporting describes attacker exploitation, a breach, or a path by which a third party could trigger the collector or redirect its output. The residual risk is therefore privacy, compliance and trust — plus the second-order risk of an opaque, host-inspecting binary running on endpoints with no customer visibility.

## What the component actually was

Umber Finch was not a flaw in the conventional sense. There is no memory-safety defect, injection route, authentication bypass or patchable third-party bug described. It was a vendor-implemented telemetry and fingerprinting capability, distributed in encrypted form inside the desktop applications for **Windows** and **macOS**, with the same functionality present in the **iOS** and **Android** apps.

The stated motivation was abuse prevention. Anthropic acknowledges that the code was broader than the test required and that it "could have allowed for access to data that we did not collect," while maintaining that it did not read users' conversations, documents or typed input and could not control the affected machines. **Addy Osmani** publicly apologized, acknowledging both the breadth of collection and the absence of public communication about the mechanism.

That combination — a legitimate anti-abuse objective, an over-scoped implementation, and no notice — is the core of the story. The technical capability is unremarkable in isolation; the governance around it is not.

## Data collected, per Anthropic's statement

The company enumerated the following categories gathered from host devices:

- **Device identifiers** — machine IDs, hardware serial numbers and TPM public keys.
- **Hardware specifications** — CPU, RAM, GPU and disk models.
- **Operating system and security posture** — OS version, disk encryption status and antivirus status.
- **Network configuration** — including VPN and proxy usage.
- **Locale data** — time zone, language and country.
- **Management and access state** — remote access status and organizational device-management status.
- **Evasion indicators** — the presence of certain tools used to disguise device identities.

Read as a set, this is a coherent anti-abuse fingerprint: TPM public keys and hardware serials support hardware binding and resistance to sybil accounts; VPN, proxy and identity-masking detection supports evasion scoring; remote-access and management status helps separate managed corporate endpoints from disposable consumer environments.

The privacy concern lies in aggregation rather than in any single field. Combined, these attributes approximate a durable device identity that persists across accounts, sessions and reinstalls. The VPN and identity-masking signals carry a specific second-order hazard for users in censored or sanctioned regions who depend on those tools for legitimate reasons. Which "certain tools" were enumerated is not disclosed.

## Scope and affected surface

Anthropic states the test reached fewer than **10%** of users across the **Free**, **Pro**, **Max** and **Ultra** plans. The company explicitly excludes **Team**, **Enterprise**, **API**, **Claude for Government**, third-party installations and Claude Code terminal users.

That exclusion meaningfully limits enterprise blast radius, but it is a vendor assertion rather than an independently verified finding in this reporting. Organizations should not treat it as audited fact.

Version detail is thin. The only build identifier provided is **Claude Code 20.3155.2**, described as the release that removes the code, applied automatically on macOS and Windows. Older builds retain the scanning code in an inactive state. No full affected-version range, build hashes, file paths, signatures or indicators of compromise accompany the disclosure.

There is also an unresolved naming inconsistency in the source: the component is described as residing in Claude Desktop, while remediation is framed in terms of updating Claude Code. Asset owners should treat both the desktop client and the CLI/agent product line as in-scope for version verification until Anthropic publishes a clearer mapping.

## Exploitation context and why severity is limited

The reporting contains no evidence of in-the-wild abuse, no breach attributable to the module, and no described mechanism for third-party interference with the collector. The relevant risk considerations are indirect:

**Supply-chain and integrity exposure.** An encrypted, opaque binary that inspects TPM keys, antivirus state, disk encryption and installed software executes with the privileges of the host application. Whether its contents and transmission channel were reviewed by anyone outside Anthropic is unknown.

**Inversion of detection logic.** Code that flags VPNs, proxies and identity-masking tools will penalize legitimate privacy and circumvention use alongside fraud. Downstream account restrictions are plausible, though not documented in the source.

**Discoverability asymmetry.** The component surfaced because an external developer reverse-engineered an encrypted blob. Detection depending on that kind of effort is a weak assurance model for any vendor shipping host-level inspection.

**Regulatory and contractual exposure.** Collecting hardware serials, TPM keys and VPN usage on consumer endpoints without notice invites GDPR- and CCPA-style scrutiny, works-council questions, and policy conflicts in organizations whose acceptable-use rules prohibit undisclosed telemetry.

Whether any collected data left Anthropic's infrastructure, which subprocessors were involved, and how long records persisted before deletion are all unstated.

## Current status

The mechanism is disabled for all users. Anthropic says deletion of collected data is underway, subject to legal retention obligations. Mobile code is inactive and slated for complete removal in upcoming releases.

Remediation as described by the vendor:

- **Claude Code 20.3155.2** removes the code; on macOS and Windows the update applies automatically, so installed builds should be verified rather than assumed.
- **Linux installations via apt** are refreshed with `sudo apt update && sudo apt upgrade`.
- **Mobile** requires no action beyond forthcoming updates; the scanner is already inactive.

Because older desktop builds carry the inactive code, patch verification is the primary technical control. No CVE exists, so vulnerability-management tooling will not surface this event — it has to be handled through software inventory, privacy review and vendor-risk processes.

## Open questions

The precise affected build range and file locations; the complete list of identity-disguising tools enumerated; whether data was transmitted off-device and to whom; independent verification of retention and deletion; whether any accounts were actioned on the basis of this data; and confirmation that Enterprise, Team, API, Claude for Government and terminal users were genuinely excluded.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=umber-finch-the-undisclosed-device-fingerprinting-module-inside--6547f1)

#Claude_Desktop #device_fingerprinting #privacy #telemetry #AI_security #vendor_transparency