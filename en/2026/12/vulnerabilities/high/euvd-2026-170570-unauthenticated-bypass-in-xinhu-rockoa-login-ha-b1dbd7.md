# EUVD-2026-170570: Unauthenticated Bypass in Xinhu RockOA Login Handler Ships With a Public Exploit

![EUVD-2026-170570: Unauthenticated Bypass in Xinhu RockOA Login Handler Ships With a Public Exploit](http://vulners.com/static/img/euvd.png)

## Executive summary

Xinhu RockOA, a collaborative office (OA) platform widely deployed in Chinese-speaking environments, carries an authentication bypass in its third-party/OAuth login model. According to the EUVD record EUVD-2026-170570, the affected code is the `Login` function in `webmain/model/reimplat/oauthModel.php`, and the trigger is manipulation of the `platsign` argument. The advisory classifies the outcome as "authentication bypass by spoofing" and states the attack can be initiated remotely.

Three facts shape the risk picture. First, the bypass requires no credentials by definition — it is a mechanism for skipping the authentication check rather than defeating a password. Second, exploit code is described as publicly available and potentially in use. Third, the vendor was contacted early but did not respond, and no fixed version appears in the available material. That combination — remote, unauthenticated, publicly weaponizable, unfixed — is materially more serious than the accompanying automated severity label of "informational" suggests.

## Vulnerability details

The weakness is a trust-placement error. The login path appears to base an authorization decision on a client-supplied parameter (`platsign`) that is not cryptographically bound to a trusted identity, which is the standard precondition for a spoofing-based bypass. Because the component is an OAuth/third-party login model, a successful bypass would place the attacker inside the application's authenticated session context.

What that session context yields — ordinary user data, administrative functions, or full platform control — is not documented in the available record and depends on the deployment's role model. That is an assessment gap, not a reassurance.

Observable characteristics from the record:

- **Access vector:** network, remotely initiable.
- **Authentication required:** none; the flaw exists to circumvent it.
- **User interaction:** none described.
- **Preconditions:** none described in the source.
- **Scoring:** no CVSS vector string is provided, so confidentiality, integrity, and availability weightings cannot be quoted and are not inferred here.

## Affected systems

- **Product:** Xinhu RockOA.
- **Versions:** all releases "up to 2.7.7" per the advisory. The record names no lower bound, so the practical reading is that every release at or below 2.7.7 should be treated as exposed until the vendor states otherwise.
- **Vulnerable component:** `webmain/model/reimplat/oauthModel.php`, `Login` function, `platsign` argument.
- **Fixed version:** none identified in the available context.
- **Exposure profile:** instances reachable from the internet, particularly those with the third-party/OAuth login path enabled. OA platforms are a frequently scanned and frequently targeted asset class because they concentrate document storage, workflow approvals, and internal messaging.

## Exploitability and threat activity

The advisory states that a public exploit exists and "might be used." Public availability of working exploit code lowers the barrier to opportunistic scanning and mass exploitation considerably. However, the source does not confirm observed in-the-wild exploitation, does not name a proof-of-concept repository or exploit identifier, and does not attribute activity to any threat actor. The accurate characterization is: exploit code is public, weaponization is plausible, confirmed compromise is not established by this record.

## A note on the severity label

The accompanying automated assessment returns technical=0/100, editorial=46/100, and an overall severity of "informational," with the stated technical reason being that no vulnerability records are linked and therefore nothing can be scored. That is a pipeline artifact: the technical score reflects missing CVE/NVD enrichment data, not a judgment that the bug is harmless. An unauthenticated remote authentication bypass with public exploit code is, on its face, a high-impact condition. Triage decisions should not be driven by the "informational" string, and neither figure substitutes for an environment-specific assessment.

## Mitigation

### Vendor remediation

No fixed version is identified in the available context, and the vendor did not respond to the reporter, so there is no confirmed patch to reference. Where Xinhu is used under a commercial or support agreement, obtaining a fixed build or an official statement through those channels is the primary path. The EUVD entry should be monitored for updates. If 2.7.7 is the current release and no fix exists, the product is effectively unfixed.

### Compensating controls

With no patch available, exposure reduction has to be architectural:

- **Remove internet-facing access** to RockOA login endpoints. A VPN, zero-trust access proxy, or IP allowlist limits who can reach the login flow and the vulnerable handler at all.
- **Disable or block the third-party/OAuth login path** at the reverse proxy or WAF where it is not actively used, leaving local authentication as the only route.
- **Segment the network** so that a bypassed session cannot pivot into adjacent internal systems.
- **Evaluate server-side validation of `platsign`** against a trusted registry of platform keys as a stopgap. This is a design-level workaround rather than a substitute for a vendor fix, and its feasibility has to be confirmed against the actual code.

### Detection

Because the bypass targets a specific parameter on a specific handler, detection can be tightly scoped:

- Alert on requests to the OAuth login handler carrying unexpected, absent, or malformed `platsign` values, and on values that fall outside the baseline seen in normal traffic.
- Flag sessions created without a preceding credential exchange, or logins that succeed with no corresponding local or OAuth authentication event.
- Hunt for authentication events from unfamiliar source IPs, especially cloud and hosting-provider ranges, and for rapid sequential attempts against the endpoint consistent with scanning.
- Review web server and application logs for probing of `webmain/model/reimplat/oauthModel.php` and neighboring paths.
- Watch post-authentication activity — new administrative accounts, changes to authentication configuration, unusual data export — that could indicate a bypassed session in use.

### Verification

With public exploit code in circulation, exposure validation is straightforward: confirm from an external vantage point whether the login endpoint is reachable, and check the deployed version against 2.7.7. Instances confirmed at or below 2.7.7 with internet exposure warrant priority isolation.

## Intelligence gaps

The available material leaves several items unresolved, and they should not be filled in by assumption: no CVE mapping, no CVSS vector or impact subscores, no fixed version, no confirmed in-the-wild exploitation, no proof-of-concept reference, no root-cause detail beyond the parameter and file, and no vendor statement. The publication timestamp (2026-12-30 03:33:29) is recorded as published in the source. Operational decisions should be revisited when the EUVD entry is updated or the vendor issues guidance.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-170570-unauthenticated-bypass-in-xinhu-rockoa-login-ha-b1dbd7)

#Xinhu_RockOA #authentication_bypass #spoofing #vulnerability_management #OA_security