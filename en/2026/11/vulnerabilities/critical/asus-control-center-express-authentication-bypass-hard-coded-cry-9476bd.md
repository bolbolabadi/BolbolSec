# ASUS Control Center Express Authentication Bypass: Hard-coded Cryptographic Key Exposes Two CVEs Rated 9.0 and 10.0

![ASUS Control Center Express Authentication Bypass: Hard-coded Cryptographic Key Exposes Two CVEs Rated 9.0 and 10.0](asus-control-center-express-authentication-bypass-hard-coded-cry-9476bd.png)

## Two advisories, one design mistake

The Zero Day Initiative published two advisories on November 24th, 2026 covering ASUS Control Center Express, and both trace back to the same underlying problem: the product's token handling relies on a cryptographic key that is hard-coded into the shipped software.

| Advisory | CVE | CVSS | Vector |
|---|---|---|---|
| ZDI-26-1155 | CVE-2026-114202 | 10.0 | `AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H` |
| ZDI-26-1156 | CVE-2026-114204 | 9.0 | `AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` |

Both entries name ASUS as the affected vendor and Control Center Express as the affected product, and both credit 0x0dee. ZDI-26-1156 describes the flaw specifically as residing "within the handling of JWT authentication tokens," while ZDI-26-1155 refers more generally to "the handling of authentication tokens." In both cases the stated consequence is identical: an attacker can bypass authentication on affected installations, and no authentication is required to exploit the flaw.

The two advisories were reported to the vendor on different dates — 2026-08-20 for ZDI-26-1156 and 2026-09-02 for ZDI-26-1155 — and released together on the coordinated disclosure date of 2026-11-24, with the advisories updated the same day. Read together, they look like two separate instances of the same embedded-secret pattern rather than two unrelated bug classes.

## Why a hard-coded key is worse than a leaked credential

Most authentication weaknesses require an attacker to acquire something first: a password, a stolen session cookie, an intercepted token. A hard-coded key removes that step entirely. The secret ships inside the binary, so anyone who obtains a copy of the software can extract it and generate tokens that the target service will verify and accept. The attack becomes deterministic and repeatable rather than a race against a legitimate user session, and it does not decay over time — the key does not expire, rotate, or depend on anything the victim does.

For the affected product, that shifts the attacker position to effectively anyone who can reach the service. Both vectors carry `PR:N` and `UI:N`, meaning exploitation is fully programmatic: no credentials, no user interaction, no phishing step.

## Reading the scoring

The two advisories differ mainly in attack complexity. CVE-2026-114202 is scored `AC:L`, reflecting a flaw that is directly usable once the service is reachable. CVE-2026-114204 is scored `AC:H`, which indicates that additional conditions were identified in that variant — though the advisory text does not describe what those conditions are.

Both entries are marked `S:C`, Scope:Changed. That is a meaningful signal for a local control utility: the vulnerable component's own security authority does not properly bound the impact, which is consistent with software that brokers access to broader system or hardware functions.

The `AV:N` component in both vectors asserts network attackability. If Control Center Express exposes a listener that is reachable beyond the local host — a local HTTP or WebSocket endpoint on a loopback or LAN-reachable interface, for example — remote exploitation becomes plausible, and the Scope:Changed rating becomes easier to justify. The provided material does not disclose the protocol, port, or bind address of the affected service, so the true remote exploitability cannot be confirmed from the advisories alone; that determination rests on the vendor's and ZDI's own scoring.

## What an attacker could reach

Control Center Express sits in a category of ASUS utilities that expose system and device controls — fan curves, lighting and RGB configuration, power and performance profiles, and related hardware settings. Authentication bypass in that context is effectively a privilege escalation by default, because the utility's own operations typically require elevated rights to manipulate hardware-level state. If those privileged operations are carried out against a local IPC or service endpoint, an attacker who bypasses authentication inherits the elevated privilege of the service that performs them.

The impact triple of `C:H/I:H/A:H` in both advisories reflects that assessment: complete loss of confidentiality, integrity and availability is within the theoretical envelope of the flaw.

## Affected versions and remediation

ASUS has issued an update to correct both vulnerabilities, and points to its own advisory page as the authoritative reference:

https://www.asus.com/security-advisory/

The ZDI entries in the supplied material do not enumerate version numbers, build identifiers, or an affected-version range, so the specific fixed release for Control Center Express has to be confirmed against the ASUS advisory directly.

Until an update is applied, exposure is largely gated by network reachability. Restricting the utility's local service or interface so that only trusted local processes can reach it, and keeping it off untrusted networks, materially narrows the attack path even without the patch. Any integration that depends on token validation performed by this utility should also be treated as untrustworthy on unpatched builds, since the shared secret is equally available to an attacker. And because the flaw permits unauthorized configuration changes, a review for unexpected modifications to hardware and system settings is worth performing where exposure is suspected.

## What remains unconfirmed

Several details cannot be resolved from the advisory material and should not be assumed: specific affected and fixed versions; the protocol, port and bind address of the vulnerable service; whether a working proof-of-concept is publicly available; the technical difference driving the `AC:H` rating on CVE-2026-114204 versus `AC:L` on CVE-2026-114202; and which specific devices or products ship with Control Center Express. Any claim beyond the two advisories is inference rather than established fact.


#ASUS #ControlCenterExpress #AuthenticationBypass #HardCodedKey #CVE_2026_114202 #VulnerabilityDisclosure