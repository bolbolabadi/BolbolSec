# Umber Finch Unplugged: Anthropic Pulls an Undocumented System Scanner From Claude Desktop

![Umber Finch Unplugged: Anthropic Pulls an Undocumented System Scanner From Claude Desktop](umber-finch-unplugged-anthropic-pulls-an-undocumented-system-sca-53e4b5.png)

## Executive summary

An undocumented component shipped inside Claude Desktop for Windows and macOS collected far more host data than a chat application would ordinarily need. Discovered when Chinese software developer Wild Variable reverse-engineered Claude Desktop version 20.3155.1, the module — referred to internally as **Umber Finch** and stored at `resources/umber-finch.bin` — performed 153 native system queries and produced a report containing 136 data fields, a figure the reporting rounds to more than 120 data points.

Anthropic's Addy Osmani, a member of the company's technical staff working on Claude Code, confirmed the component was real but framed it as a narrowly scoped test intended to identify parties reselling Claude access, which the company says violates its policy. Osmani said the mechanism did not read user chats and that the test has been terminated. The LiteLoaderCC project, which published the technical findings, subsequently confirmed the module is gone from version 20.3155.2 on both Windows and macOS, and reported that it was never present in the Linux build.

No attacker is involved, no vulnerability record exists, and no CVE has been assigned. The dispute is about consent, disclosure, and how much host inspection a vendor-installed client should perform without telling anyone.

## How the mechanism worked

According to the technical report published under the LiteLoaderCC repository on GitHub, the capability was gated remotely rather than always-on. A server-side endpoint named `device_check_token` returned a grant containing the key that unlocks an inspection program already bundled with the desktop client. Once unlocked, the program enumerated system information and transmitted it to Anthropic as an encrypted payload, alongside other data the application reports directly.

The researcher captured a live exchange on December 25, observing the client submit 20 information fields inside a single 8,291-byte encrypted report. Activation occurred after user authentication, and the servers could reportedly steer which categories of data a given run would collect.

The report also identified conditions under which the scanner would not activate: third-party deployment mode, and environments where data retention or data compliance policies preclude this kind of collection. Because the payload is encrypted between client and server, inspection of network traffic would reveal the endpoint contact and the payload size but not the field contents.

## The data surface

The reported field set goes well beyond crash reports and feature usage metrics. It spans persistent machine identity (unique device identifiers, TPM public keys, hardware and firmware specifications), host configuration (system language, region, time zone, Windows version, license status), and network posture (IP addresses, listening ports, DNS and proxy settings, certificate anomalies, hosts file modifications). It also covers identity and privilege context — usernames, account privileges, group memberships, environment variables — plus the defensive stack: installed security software, disk encryption state, Secure Boot, and remote access configuration. Virtualization, sandbox, and cloud hosting indicators were included, as was process-level detail such as application launch arguments, local data paths, loaded DLLs, and signals of debugging, code injection, or tampering.

One distinction deserves emphasis. The researcher found keyboard and mouse activity counters but explicitly reported no evidence of actual keystroke or mouse input being recorded. Coarse activity counts are presence and automation signals — materially less sensitive than content capture, though still behavioral telemetry.

## Why a vendor would build this

The stated motive is coherent with the field list. Hardware identity, TPM keys, virtualization markers, and cloud hosting indicators are exactly the signals used to detect one physical machine fronting many accounts, or access being brokered onward to third parties. Account farms and resold access are real abuse problems for subscription AI services, and fingerprinting is a conventional response.

The problem is not the objective; it is the method. A capability that can be unlocked remotely, that enumerates installed security software and DLL-level process state, and that operates without user-facing documentation crosses a line most enterprises expect to be disclosed. Consumer endpoint software that quietly functions as a host-audit toolkit expands the trust boundary whether or not its purpose is defensive.

## Impact: governance and inventory, not exploitation

The consequences here are privacy, compliance, and trust — not remote code execution. Three areas stand out.

**Regulatory and contractual exposure.** The collected field list overlaps heavily with categories that privacy regimes treat as personal data, including usernames, account privileges, device identifiers, and TPM keys, and with restrictions commonly written into enterprise data-processing agreements. Organizations running the client in regulated environments may need to reconcile what was collected against what their terms permitted.

**Enterprise software inventory.** A client-side component capable of enumerating security software, encryption state, Secure Boot status, proxy and DNS configuration, hosts file integrity, and loaded libraries is functionally a reconnaissance toolkit sitting on managed endpoints. Regardless of intent, its presence belongs in an enterprise software inventory and in threat models that consider what a compromised or repurposed desktop client could reveal about a fleet.

**Reputational cost.** The disclosure produced enough backlash that the component was withdrawn within days, an outcome the vendor almost certainly did not plan.

## Affected versions

| Platform | Status |
| --- | --- |
| Claude Desktop for Windows | Module confirmed in version 20.3155.1; absent in version 20.3155.2 |
| Claude Desktop for macOS | Module present; absent in version 20.3155.2 |
| Claude Desktop for Linux | Module not found, per the LiteLoaderCC maintainer |

Anthropic states the module was enabled only for some accounts. The exact number of affected accounts, and how long collection ran, are not specified in the available reporting.

## Detection considerations

Based on the described behavior, the observable artifacts are narrow. Defenders can look for client requests to the `device_check_token` endpoint originating from Claude Desktop hosts, the presence of `resources/umber-finch.bin` in installed application directories, and post-authentication outbound payloads of roughly 8 KB directed at Anthropic infrastructure. File-integrity and software-inventory tooling can confirm the binary's presence or absence directly, which is more reliable than traffic analysis given the encrypted payload and the low volume of a single report per activation.

## What the source does not establish

Several material facts remain open. The reporting does not state how many accounts had the module enabled, whether collected reports were retained or destroyed when the test ended, whether the capability was ever intended to ship broadly, or whether Anthropic will publish the technical detail Osmani offered to share if the company folds the mechanism into a broader abuse-prevention strategy. The BleepingComputer article is truncated mid-sentence at the point of Anthropic's further response, and the LiteLoaderCC technical report is referenced by repository name only — no URL for it appears in the available material. The evidential base therefore rests on one research group's reverse-engineering plus one vendor statement that confirms the module's existence while disputing its scope.

There is also no evidence in the available material that collected data was exfiltrated to a third party, misused, or retained after the test concluded.

## Remediation status

Version 20.3155.2 of Claude Desktop, on both Windows and macOS, no longer contains the Umber Finch module according to the LiteLoaderCC maintainer. That is the only remediation confirmed in the source material. Pre-20.3155.2 installations on managed fleets represent the residual exposure, and the encrypted nature of the report means host-side logging, not network inspection, is the realistic path to understanding what was transmitted.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=umber-finch-unplugged-anthropic-pulls-an-undocumented-system-sca-53e4b5)

#Claude_Desktop #telemetry #privacy #transparency #endpoint_security