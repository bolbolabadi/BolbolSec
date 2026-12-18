# From Periodic Patching to Continuous Validation: What Really Changes Between VM, RBVM, and CTEM

![From Periodic Patching to Continuous Validation: What Really Changes Between VM, RBVM, and CTEM](https://www.picussecurity.com/hubfs/CTEM-Blog-Images-Nov2026/picus-vuln-mngmnt-rbvm-CTEM-blog-preview-dec8.png)

## Research question

Practitioners frequently treat **vulnerability management (VM)**, **risk-based vulnerability management (RBVM)**, and **continuous threat exposure management (CTEM)** as interchangeable labels or as competing vendor offerings. The Picus Security blog post under review reframes the relationship: each tier is presented as a superset of the previous one, and adoption means *adding* capability rather than replacing tooling. This article examines that claim, characterises what changes at each step, and asks whether the described progression is supported by the evidence presented.

## Background

- **Vulnerability Management (VM)** — scheduled scanning for known vulnerabilities (CVEs), patched in order of CVSS severity.
- **RBVM** — same scanning cadence, ranked instead by predicted risk: EPSS score, CISA KEV listing, and asset criticality.
- **CTEM** — a continuous five-stage program introduced by Gartner in 2022 that finds, validates, and fixes exposures against a business-agreed scope.

The Picus post argues that the three differ on four axes: **scope**, **trigger**, **prioritization**, and **success metric**, with **validation** as the decisive new capability at the CTEM layer.

## Methodology

The source uses a structured comparison rather than an empirical experiment. It enumerates the attributes of each program in a side-by-side table and walks a single worked example through all three tiers to illustrate how the same finding is treated differently depending on the program in which it is processed. The framing aligns with a Gartner research note the post references — "How to Grow Vulnerability Management Into Exposure Management" (2024) — but the note itself is not linked, so its full content is not verifiable from the context provided.

Inputs cited for prioritization at the RBVM and CTEM tiers include:

- **EPSS score** — the Exploit Prediction Scoring System output.
- **CISA KEV listing** — the Known Exploited Vulnerabilities catalogue maintained by CISA.
- **Asset criticality** — typically derived from business impact analysis rather than the scanner itself.
- **Threat intelligence reports** and **CISA or ISAC advisories** — used as change triggers rather than as static inputs.

## Evidence and data

The Picus comparison attributes the following capabilities and outputs to each tier:

| Dimension | VM | RBVM | CTEM |
|---|---|---|---|
| Scope | Every asset the scanner reaches | Same as VM | Business-agreed scope per CTEM cycle (e.g. crown jewels, one critical application) |
| What it looks for | CVEs, missing patches | Same as VM | CVEs, misconfigurations, weak security controls, identity and cloud exposures |
| Trigger | Periodic scan | Periodic scan; ranking refreshed when threat intel changes | Change-driven: new CVE, new CISA KEV entry, new campaign, configuration change, EDR agent that stops reporting |
| Prioritization | CVSS severity | EPSS + CISA KEV + asset criticality | Validated exploitability + business impact |
| Validation | Rare | Rare (risk estimated from data, not tested against controls) | Security control validation, exploitability validation, agentic pentesting |
| Response | Patch | Patch in predicted-risk order | Patch / mitigate / monitor / accept with evidence |
| Success metric | Vulnerability count, patch compliance | Risk-score reduction, high-risk vulns patched by deadline | Time to validated answer, time to validate mitigation, time to permanent remediation, residual exposure |
| CTEM stages covered | Discovery (CVEs only) | Discovery + prioritization (CVEs only) | All five |

The post states explicitly that **CTEM covers all five Gartner-defined stages** at the top tier, while VM covers one (Discovery) and RBVM covers two (Discovery + Prioritization). It does not enumerate the five stage names inside the excerpt, although they are conventionally Discovery, Prioritization, Validation, Mobilization, and Measurement (the source refers to Discovery, Prioritization, Validation, and Mobilization explicitly).

## What the researchers demonstrated vs. interpretation

**Demonstrated by the source:** a side-by-side attribute comparison across three named programs, citing specific inputs (EPSS, CISA KEV, ISAC advisories) and tracing one worked example through all three. The article explicitly positions CTEM as a Gartner-defined framework from 2022.

**Analyst interpretation (not present in the source):** the comparison is a vendor-published framing rather than a peer-reviewed evaluation. No benchmark data, no measured time-to-validate numbers, no comparison against alternative frameworks (FAIR, NIST CSF 2.0, ISO 27005), and no controlled study of CTEM outcomes versus RBVM outcomes are provided. The claim that CTEM "covers all five stages" while VM and RBVM cover one and two respectively is a property of the framework as defined by Gartner and reproduced by Picus; it is not an independent finding.

## Limitations

1. **Single vendor perspective.** Picus Security sells exposure-validation tooling, which is positioned in the source as central to the CTEM validation stage. The framing of validation as the decisive new capability may reflect commercial positioning as much as methodological necessity.
2. **No empirical data.** No metrics, case studies, ROI numbers, or measured reductions in time-to-remediation are reported.
3. **Unverifiable secondary citation.** The Gartner 2024 research note "How to Grow Vulnerability Management Into Exposure Management" is referenced but not linked; its contents cannot be checked against the context provided.
4. **Scope of evidence.** The comparison describes program design, not program outcomes. It cannot answer whether organisations that adopt CTEM actually remediate faster, have lower breach probability, or reduce residual exposure.
5. **Concept overlap.** The lines between "weak security controls," "identity and cloud exposures," and "misconfigurations" are not operationally defined in the source, which complicates consistent application of the framework across heterogeneous estates.
6. **English-language vendor framing.** Although the source is in English, its framework taxonomy is being marketed globally; translation or local regulatory overlays (e.g. NIS2, DORA) are not discussed.

## Practical implications for defenders

For a security team evaluating which tier to operate at, the source's framing implies several concrete operational consequences:

- **Switching from VM to RBVM is a data-layer change, not a tooling change.** Adding EPSS and CISA KEV feeds, plus an asset-criticality register, to an existing scanner workflow is the described minimum transition.
- **Switching from RBVM to CTEM requires validation infrastructure.** Without a way to test attacker techniques against live controls and to confirm per-asset exploitability, the "validated exploitability" prioritization signal cannot be produced.
- **Success metrics shift from counts to time.** A CTEM-aligned programme is judged on time-to-validated-answer, time-to-validate-mitigation, and time-to-permanent-remediation, not on vulnerability totals or patch percentages.
- **Scope discipline is mandatory.** CTEM's business-agreed scope per cycle is the mechanism that prevents the programme from collapsing back into a CVSS-ranked backlog; without it, CTEM degenerates into RBVM with extra steps.
- **Acceptance is a first-class outcome.** The framework explicitly treats findings blocked by existing controls as candidates for evidence-backed acceptance, which has audit and governance implications that need to be aligned with internal risk policy.

## Conclusion

The source positions VM, RBVM, and CTEM as a layering rather than a competition. For defenders, the meaningful distinction is not which framework to adopt but which layer of capability to add next, and whether the operational infrastructure to support the new layer (threat-intel feeds, validation tooling, business-aligned scope, evidence-backed acceptance) actually exists inside the organisation. The vendor framing is useful as a planning vocabulary but should be cross-checked against independent sources before being used to justify tooling spend.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=from-periodic-patching-to-continuous-validation-what-really-chan-bcff22)

#CTEM #VulnerabilityManagement #RBVM #ExposureManagement #CISAKEV #EPSS