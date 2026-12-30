# EUVD-2026-170566: Path Traversal in Foxit PDF Editor for Android Opens App Storage to Co-Resident Malicious Apps

![EUVD-2026-170566: Path Traversal in Foxit PDF Editor for Android Opens App Storage to Co-Resident Malicious Apps](http://vulners.com/static/img/euvd.png)

## Executive summary

EUVD-2026-170566 is an EU Vulnerability Database record, published 2026-12-30 03:33:28, covering a path traversal weakness in **Foxit PDF Editor for Android**. According to the advisory text, the flaw sits in the product's document handling and allows a malicious application running on the same device to write attacker-controlled content to unintended files within the Foxit app's private storage. The stated consequences are overwrite or deletion of application data, with possible disruption of the app's normal behaviour.

The entry is unusually sparse. It has no associated CVE ID, no linked vulnerability records, no version range, no CVSS vector or score, no CWE classification, and no vendor statement. The supplied risk assessment scores it **technical 0/100, editorial 46/100, severity informational**, and explicitly justifies the zero with *"no vulnerability records linked — nothing to score."* That is a data-completeness signal, not a measurement of exploitability. Readers should treat the rating as provisional.

Nothing in the material indicates remote exploitation, public proof-of-concept code, or observed targeting in the wild.

## What the advisory actually says

The record names one vendor (**Foxit**), one product (**Foxit PDF Editor for Android**), and one weakness pattern: path traversal during document handling. The described attack path requires a second, hostile application already present on the same Android device. That app induces the Foxit editor to write outside its intended file target and into other locations inside Foxit's own storage sandbox.

The advisory frames the write destination as being *within the app's storage*. It does not describe traversal into other applications' data, into shared external storage, or into system paths. It also does not describe code execution, privilege escalation, or read access to documents the attacker should not see. The primitive described is integrity and availability loss against Foxit's own data, not a confidentiality breach.

## Affected systems

| Attribute | Value |
|---|---|
| Vendor | Foxit |
| Product | Foxit PDF Editor for Android |
| Affected versions | **Not stated in the available material** |
| Fixed versions | **Not stated in the available material** |
| Distribution channel in scope | **Not stated** (Google Play vs. direct APK builds unresolved) |
| Platform | Android |
| Identifier | EUVD-2026-170566 (no CVE assigned in the source) |

Because no version range is published, the practical triage position is that every Android build of Foxit PDF Editor currently deployed should be considered unconfirmed rather than presumed safe. That is a statement about missing data, not about a known vulnerability in every release.

## Root cause and attack surface

The advisory attributes the weakness to "document handling," which places the defect in the code that resolves or writes document-related files rather than in the PDF parsing or rendering engine. The traversal presumably arises from insufficient validation of a path derived from an inter-application input.

The specific exposure mechanism is not disclosed. It could be an exported activity, a content provider, an intent handler, or a shared file location, but the source does not say which, and guessing would be unhelpful. What can be said is that the precondition — a malicious co-resident app — means the flaw is a post-installation, secondary-stage primitive. It does not provide initial access to a device on its own.

Equally worth stating plainly: this is not described as a weaponised PDF delivered by email or web. The trigger is another app, not a document.

## Exploitability and threat activity

No exploitation has been reported in the supplied context. There is no mention of public tooling, no reference to an exploited-vulnerability catalogue, and no telemetry suggesting targeting.

Assessed on the described facts alone, the leverage available to an attacker is modest. The adversary must first convince a user to install hostile software, and must then reach whichever Foxit surface is exposed. The payoff is corruption or deletion of data inside one application's private storage — useful for sabotage, workflow disruption, or the destruction of records, but not a route to exfiltration or to control of the device.

## On the 'informational' label

The severity of informational assigned in the source carries an important caveat. The technical score of 0/100 is explained by the absence of linked vulnerability records, which means there was no CVSS vector, no CVE, and no vendor advisory to score against. It does not mean the underlying issue was assessed and found harmless.

Analysts should therefore resist two symmetric errors: treating informational as proof that nothing needs attention, and unilaterally re-rating the issue upward without a vector or vendor confirmation. Neither the CVSS data nor the vendor statement required to do the latter is present here.

## Mitigation

No patched release is identified in the available material. Because there is no CVE ID, vendor-advisory searches keyed on a CVE number will not resolve — tracking has to run on the product name and on **EUVD-2026-170566** until Foxit publishes version-specific guidance.

Given the described vector, the controls that matter are environmental rather than configuration-based:

- **Application population control.** On managed Android fleets, allowlisting or Managed Google Play reduces the number of untrusted apps that could act as the co-resident attacker.
- **Platform currency.** Inter-application attack surface depends heavily on OS-level component and storage isolation, so keeping Android platform protections current is relevant.
- **Component restriction, if confirmed.** Should Foxit's eventual advisory identify an exported component or content provider as the exposure point, restricting that component where the product permits would be the targeted workaround. This is inference, not a documented recommendation.
- **Independent backups.** Where document integrity matters, maintaining versioned copies of files held in Foxit's app storage makes overwrite or deletion events recoverable.

### Detection considerations

No signatures accompany the record. Reasonable, unvalidated approaches include inventorying devices that hold both Foxit PDF Editor and unexpected or unsigned applications with broad storage permissions; watching for anomalous modification or disappearance of files inside the Foxit private storage directory on instrumented devices; and correlating user reports of sudden document corruption or loss.

## Intelligence gaps

1. No CVE ID, which complicates scanner coverage and cross-referencing.
2. No affected or fixed version numbers, so remediation cannot be scoped.
3. No CVSS vector, score, or CWE mapping.
4. No root-cause detail identifying the exposed component.
5. No disclosure timeline, reporter credit, or vendor statement.
6. No exploitation telemetry — and absence of reporting does not establish absence of activity.

## Bottom line

A plausible but low-leverage local integrity issue in Foxit PDF Editor for Android, gated behind the presence of a malicious co-resident app and confined on the described facts to the application's own storage. It is not remotely reachable and shows no signs of active use. The 'informational' headline reflects missing data rather than a clean bill of health, and the priority is obtaining Foxit's advisory for version and patch specifics.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-170566-path-traversal-in-foxit-pdf-editor-for-android--8139a5)

#Foxit_PDF_Editor #path_traversal #Android_security #EUVD #vulnerability_management