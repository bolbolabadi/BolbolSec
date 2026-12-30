# DataEase SQLBot Workspace Membership API Exposes Data Through Unfiltered 'keyword' Argument (EUVD-2026-170563)

![DataEase SQLBot Workspace Membership API Exposes Data Through Unfiltered 'keyword' Argument EUVD-2026-170563](http://vulners.com/static/img/euvd.png)

## Executive summary

A vulnerability catalogued as **EUVD-2026-170563** has been identified in **DataEase SQLBot** through version **1.10.4**. The defect affects the `optionuser` function in `backend/apps/system/api/workspace.py`, which belongs to the product's Workspace Membership API component. Manipulating the `keyword` argument passed to that function results in information disclosure.

The record describes a remote, network-reachable attack path and states that a public exploit is available and "might be used." The vendor was contacted ahead of publication and did not respond, so no coordinated remediation timeline or vendor advisory accompanies the disclosure. No CVE identifier has been assigned in the material reviewed, and no CVSS vector or base score is present, which has a direct and misleading effect on how the entry has been scored downstream.

## Affected systems

- **Product:** DataEase SQLBot
- **Affected range:** version 1.10.4 and all earlier releases ("up to 1.10.4")
- **Vulnerable component:** Workspace Membership API
- **Vulnerable code:** `optionuser` function in `backend/apps/system/api/workspace.py`
- **Fixed version:** not identified in the available material
- **Identifier:** EUVD-2026-170563 (no CVE assigned in the supplied context)

## Technical analysis

The flaw is best characterised as an input-handling weakness in a lookup or search-style endpoint. The `keyword` argument supplied by a caller is not adequately constrained, and the resulting response returns data beyond what the endpoint was designed to expose. Because the vulnerable surface is a workspace membership API, the natural inference is that the disclosure involves records associated with workspace membership or user lookups — but the source material does not state what class of data is actually returned, how sensitive it is, or where the disclosure boundary lies. Those points remain unconfirmed.

The attack is described as remotely launchable with no stated local access requirement. The record does not specify whether authentication is needed to reach the `optionuser` endpoint, whether any privilege level is required, or whether user interaction plays a role. Any assessment that assumes the endpoint is unauthenticated would be speculation rather than analysis.

## Exploitability and threat activity

The one exploitation fact available is that a public exploit exists. The record offers no confirmation of in-the-wild abuse, no telemetry or honeypot observation, and no listing on a known-exploited-vulnerability catalogue. Public exploit availability and confirmed active exploitation are different thresholds, and only the first has been met here.

Two structural factors still raise the practical concern above what the published severity label suggests. First, the vulnerable endpoint is reachable over the network, which widens the pool of potential attackers considerably. Second, the absence of any vendor response means there is no confirmed fix to point to and no authoritative remediation guidance. The defensible working assumption is that the fix status is unresolved.

## Severity scoring caveat

The feed assigns this entry a severity of **informational**, an editorial score of 46/100, and a technical score of 0/100. The stated technical rationale is "no vulnerability records linked — nothing to score." That zero reflects the absence of linked vulnerability data — no CVE and no CVSS vector — rather than an evaluation that the flaw is benign. Readers who consume the severity label without the underlying rationale may under-rate a remotely reachable information disclosure with a public exploit. No quantitative severity can be independently derived from the material at hand.

## Mitigation

No fixed release is identified in the supplied material, and the vendor did not respond to the disclosure. Confirming with the vendor whether any build later than 1.10.4 corrects the `optionuser` keyword handling is the necessary first step; no such release should be assumed to exist.

Where a fixed build cannot be confirmed, exposure reduction becomes the primary control:

- Place the SQLBot backend behind an authenticating reverse proxy or API gateway.
- Restrict reachability of the Workspace Membership API to trusted networks or VPN ranges.
- Block external requests to workspace membership endpoints at the network perimeter.
- Disable or gate the `optionuser` lookup route where it is not operationally required.
- Apply keyword filtering at a proxy layer as best-effort hardening only — the record gives no specifics on the malformed input, so filtering cannot be treated as a guaranteed fix.

## Detection guidance

Because the weakness is argument manipulation on a named function, the highest-value detection signal is request logging on the Workspace Membership API, with attention to unusual or crafted `keyword` values and to callers that do not normally use workspace features. Anomalous request volume against workspace membership endpoints, access from unexpected geographies or ASNs, and retrieval of membership or user data inconsistent with the requesting account's role are all reasonable alert conditions. No public signature, scanner plugin, or CVE-based rule is referenced in the context, so detection content has to be built from the described endpoint behaviour. An inventory of SQLBot deployments and their versions is a prerequisite for applying any future patch or indicator quickly.

## Open questions

Several facts needed for a complete risk decision are missing from the available material and should not be guessed: whether authentication is required to exploit `optionuser`; the exact nature and sensitivity of the disclosed data; whether a CVE will be assigned; the CVSS vector and base score; the identity of any fixed release; and any confirmed in-the-wild exploitation. A vendor statement or an independent technical writeup of the `optionuser` handling would materially sharpen both the severity picture and the remediation plan.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=dataease-sqlbot-workspace-membership-api-exposes-data-through-un-757220)

#DataEase #SQLBot #information_disclosure #API_security #EUVD #vulnerability_management