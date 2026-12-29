# AdalFlow on PyPI: Nine Back-to-Back Releases Shipped an Import-Time Credential Stealer

![AdalFlow on PyPI: Nine Back-to-Back Releases Shipped an Import-Time Credential Stealer](adalflow-on-pypi-nine-back-to-back-releases-shipped-an-import-ti-7a286e.png)

## What happened

On **24 December 2026**, between **21:48 and 23:36 UTC**, nine consecutive releases of the Python package **AdalFlow** were published to **PyPI**: versions **1.1.5, 1.1.6, 1.1.7, 1.1.8, 1.1.9, 1.1.10, 1.1.11, 1.1.12 and 1.1.13**. According to reporting attributed to **StepSecurity**, all nine contain a backdoor that executes when the package is imported, and the payload is classified as a **credential stealer**.

The defining property is the trigger, not the malicious code itself. The backdoor is described as running *on import*, meaning a plain `import adalflow` — or any dependency resolution that pulls the library into a build, test run or notebook — is sufficient to reach it. No function needs to be called, no CLI entry point invoked, no feature enabled.

The nine releases landed inside a window of under two hours. That cadence is consistent with scripted or automated publication, the pattern normally associated with abuse of publishing credentials or an automated release pipeline. That reading is inference from the timestamps, not a finding stated in the reporting: **the intrusion vector has not been confirmed.**

No **CVE** is associated with this event, and the threat-intelligence cluster carrying the report has no linked vulnerability records. That is consistent with the nature of the incident — a malicious-package compromise is an event rather than a discrete code defect, and generally does not receive CVE assignment.

## Affected systems and users

**Directly affected:** anyone who installed or resolved AdalFlow at versions **1.1.5 through 1.1.13**.

**Indirectly affected, and the larger group:** any project, container image, virtual environment, cached wheel, internal package mirror, vendored dependency tree or CI workflow whose dependency resolution landed on one of those nine versions. Unpinned version ranges and lockfiles regenerated during or after the publication window are the highest-risk configurations, because in those cases the compromised release can be selected without a developer ever deciding to upgrade to it.

**The environments that matter most** are automation: build agents, packaging jobs, scheduled pipelines and release runners. Those are the processes that typically hold package-registry tokens, cloud provider credentials, source-control tokens and deployment secrets. A poisoned import inside a developer workstation leaks workstation-scoped secrets; the same import inside a pipeline can leak credentials that write to source control, artifact registries and production cloud accounts.

**Not established by the available material:** whether releases before 1.1.5 or after 1.1.13 are clean; whether the nine affected releases have been yanked, deleted or quarantined on PyPI; and whether the maintainer account or publishing identity has been recovered. Versions outside 1.1.5–1.1.13 should be treated as *unconfirmed* rather than assumed safe until verified against the upstream project and index metadata.

## How it was detected

The finding is attributed to **StepSecurity**, which is reported to have analysed the published releases and identified the import-time backdoor across the nine versions. The available material does not describe the detection method — whether it came from publication-cadence monitoring, dependency-diffing, sandboxed installation, or manual review.

The most visible structural signal is the release burst itself: nine versions of an otherwise slow-moving package published within 108 minutes. That pattern is the kind of anomaly that dependency-monitoring tooling watches for, but the sources provided do not state that this was the trigger.

The threat-intelligence cluster record carrying the report is dated **2026-12-28 22:49:56 UTC**, roughly four days after the malicious releases appeared.

## Response

**Confirmed in the available material:** the technical finding was published by StepSecurity and surfaced through a threat-intelligence cluster entry dated 28 December 2026.

**Not stated in the available material:** whether the AdalFlow maintainers have acknowledged the incident, published an advisory, or issued a clean release; whether PyPI has removed or quarantined the nine versions; whether any takedown, account suspension or token revocation has occurred; and whether any affected downstream project has issued guidance. No official statement from the AdalFlow project, its maintainers, or from PyPI appears in the sources provided.

## Confirmed versus unconfirmed

**Reported as established by the source**

- Nine AdalFlow releases — 1.1.5 through 1.1.13 — were published to PyPI on 24 December 2026 between 21:48 and 23:36 UTC.
- Those releases contain a backdoor that executes on package import.
- The payload is classified as a credential stealer.
- The finding is attributed to StepSecurity.

**Unconfirmed, unknown or not described**

- The intrusion vector: maintainer account takeover, stolen API token, compromised CI publishing identity, insider action, or another mechanism.
- What credentials the stealer targets, how the payload is obfuscated, and where exfiltrated data is sent (domains, IP addresses, command-and-control infrastructure).
- Whether the malicious logic sits in package initialisation code, build hooks, or both, and whether it persists beyond the importing process.
- Whether any organisation has been confirmed as compromised, and whether any exfiltration has been observed.
- Whether the nine releases remain available, have been yanked, or were deleted.
- Whether any other AdalFlow version is affected.
- Any statement from the maintainers or from PyPI.

## Why the associated risk scoring reads as it does

The cluster carrying this report is scored at **0/100 technical risk**, with a severity label of **informational** and an editorial score of **45/100**, alongside the explicit rationale "no vulnerability records linked — nothing to score."

That rationale describes a scoring artefact rather than a judgement about impact. The technical score is driven by the absence of a CVE or equivalent record in a linked-vulnerability graph. It does not reflect the substance of the event: an import-time credential stealer distributed across nine consecutive releases of a library consumed through the Python dependency graph. Readers of this cluster should weight the narrative and editorial signal over the technical number.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=adalflow-on-pypi-nine-back-to-back-releases-shipped-an-import-ti-7a286e)

#AdalFlow #PyPI #supply_chain_attack #credential_stealer #malicious_package #Python