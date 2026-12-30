# EUVD-2026-170562: Dataease SQLBot 1.10.4 Leaks Embedded Application Data Through the `appId` Argument

![EUVD-2026-170562: Dataease SQLBot 1.10.4 Leaks Embedded Application Data Through the `appId` Argument](http://vulners.com/static/img/euvd.png)

## What the record says

EUVD-2026-170562, published on 30 December 2026, describes an information disclosure weakness in **Dataease SQLBot 1.10.4**. The affected code is the `getApp` function in `backend/apps/system/api/assistant.py`, reachable through the product's **Embedded Application Authentication** component. Supplying or altering the `appId` argument is what triggers the disclosure. The advisory characterises the attack as remotely initiable and states that exploit details have been publicly disclosed.

Two points frame everything below. First, the entry carries an EUVD identifier only — no CVE has been assigned in the material available. Second, the vendor was contacted early about the finding and, according to the record, did not respond in any way. That silence means there is no coordinated fix timeline and no vendor advisory to corroborate or contradict the researcher's description.

The risk assessment attached to the record rates technical severity at 0/100 and editorial completeness at 46/100, with an overall 'informational' label. The stated reason for the technical score is that no vulnerability records are linked — in other words, the score reflects an absence of structured data (no CVSS, no CWE, no CPE) rather than an analysis finding the flaw harmless. That distinction matters when reading the label.

## Affected systems

- **Product:** Dataease SQLBot
- **Version named in the record:** 1.10.4
- **Component:** Embedded Application Authentication
- **Vulnerable code:** `backend/apps/system/api/assistant.py`, function `getApp`
- **Attack input:** the `appId` argument

The record names only version 1.10.4. It does not state whether earlier releases share the defect, whether a later 1.10.x build corrects it, or how wide the true affected range is. Nothing should be inferred about 1.10.3 or earlier, or about any subsequent release, without vendor confirmation. The file path suggests a Python-based backend, but the advisory gives no deployment specifics: no exposure prerequisites, no statement on whether authentication must be satisfied before `getApp` is reachable, and no default-configuration notes.

## Technical analysis

The description — user-controlled `appId` driving an information disclosure inside an authentication-oriented component — is consistent with a broken object-level authorization pattern, where an identifier supplied by the caller is used to retrieve an embedded application's data without a sufficient check that the caller is entitled to that object. That reading is an inference from the function and parameter names and from the advisory's phrasing, not a confirmed root cause. The record does not explain the underlying defect, does not name the data returned, and does not state the sensitivity of what leaks.

What the record does establish about the attack path:

- It is **remote**, with no local access requirement or user interaction described.
- The **`appId` value is the attack input**, meaning the flaw is exercised by substituting or crafting an identifier rather than through memory corruption or a file-borne payload.
- The described impact is **confidentiality only**; no integrity or availability effect is mentioned.

No proof-of-concept request, payload, or exploitation precondition is included in the supplied content.

## Exploitability and exposure

The advisory states directly that the exploit has been publicly disclosed and may be utilised. For a web-reachable parameter, that is a material signal: an adversary no longer needs to reverse-engineer the endpoint to attempt the attack. Combined with remote reachability, the practical exposure of an internet-facing SQLBot 1.10.4 deployment sits above what the 'informational' record label implies.

Counterweights worth holding in view:

- The record confirms **public disclosure of an exploit**, not observed exploitation in the wild. There is no mention of scanning activity, honeypot traffic, or incident reporting.
- It is **unknown whether the endpoint is reachable pre-authentication**. If a valid session is required, the pool of viable attackers narrows to authenticated users and anyone holding stolen credentials.
- With no CVSS vector present, no numeric exploitability sub-score can be quoted or compared.

Vendor non-response compounds the uncertainty. A silent vendor typically means no coordinated disclosure date and no authoritative remediation reference, which leaves defenders to reason from the flaw description alone.

## Mitigation

**Patch status:** no patch, fixed version, or vendor advisory appears in the supplied material. Because the vendor did not answer the disclosure contact, no confirmed remediation exists as of this record. A later 1.10.x release should not be assumed to contain a fix without direct verification.

**Containment options (analyst reasoning, not vendor guidance):** since no official workaround is documented, the practical measures are exposure-limiting:

- Taking SQLBot instances off direct internet exposure and placing them behind a reverse proxy or VPN, with reachability limited to trusted networks.
- Reviewing whether the Embedded Application Authentication feature is operationally required, and auditing which embedded applications are registered if it is.
- Placing strong authentication and least-privilege roles in front of the affected endpoint, so any residual object-level authorization gap is gated by a smaller identity population.
- Applying ingress and egress filtering and watching for enumeration-style traffic against the assistant API.

**Detection:** no signatures or indicators are provided. Approaches grounded in the described attack surface include:

- Reviewing web, proxy and application logs for requests to the assistant API where `appId` takes unusual, sequential, or out-of-range values, or where one identity requests many distinct `appId` values within a short window.
- Alerting on access to embedded application data by identities with no documented relationship to that application.
- Because the weakness is object-reference manipulation, comparing the requested `appId` against the caller's authorised application set produces the highest-fidelity signal available without a proof-of-concept; mismatches are the event of interest.
- Retaining logs covering any pre-patch exposure window for retrospective review, given that public exploit details exist.

**Verification:** any claim of a fix should be checked against vendor release notes or by directly testing `getApp` behaviour, because the supplied record offers no patch reference to validate against.

## Intelligence gaps

Several items that a full CVE deep-dive would normally supply are absent: whether a CVE will be assigned; the CVSS vector and score; the complete affected version range; the precise authorization or validation defect; whether authentication gates the endpoint; the nature and sensitivity of the disclosed data; any evidence of in-the-wild exploitation; and any vendor statement or fix. The mismatch between the 'informational' label and the stated availability of a public exploit is the item most worth revisiting once a CVE record or vendor response appears.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-170562-dataease-sqlbot-1-10-4-leaks-embedded-applicati-97a28b)

#Dataease #SQLBot #information_disclosure #web_security #vulnerability_disclosure #EUVD