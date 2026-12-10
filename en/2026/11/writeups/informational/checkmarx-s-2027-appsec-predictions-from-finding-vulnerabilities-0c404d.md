# Checkmarx’s 2027 AppSec Predictions: From Finding Vulnerabilities to Proving Security

![Checkmarx’s 2027 AppSec Predictions: From Finding Vulnerabilities to Proving Security](https://checkmarx.com/checkmarx.com/wp-content/uploads/2025/12/Frank-Emery2x-150x150.webp)

## Executive Summary

Checkmarx has published predictions for 2027 centered on a fundamental change in application security: teams will need to prove that the code they ship is sufficiently secure rather than simply demonstrate how many issues their tools can detect. The company’s experts argue that AI-assisted development, autonomous software agents, and increasingly selective vulnerability disclosure will make traditional security signals less dependable.

The central themes are governance for non-human identities, out-of-band validation of AI-generated code, continuous monitoring of software supply chains, and risk metrics that boards can evaluate. These are strategic predictions rather than descriptions of a specific vulnerability. No CVE, affected product, version, exploit, or patch is identified in the source.

## Proof Is Becoming the AppSec Success Metric

The most consequential prediction is that application security tools will be judged less by raw detection volume and more by their ability to establish which findings are genuine, relevant, and worth addressing. This changes the buying criteria for security platforms from the number of findings produced to the quality of validation, triage, and remediation evidence.

The rationale is especially relevant to AI-assisted software creation. As code generation increases the speed and volume of development, the number of scanner findings alone becomes less useful as a measure of risk. A high-volume result set can obscure which defects matter, encourage alert fatigue, and fail to demonstrate whether security controls actually prevented insecure code from reaching production.

Checkmarx frames this as a move from managing security debt toward preventing it. Security is expected to become more tightly integrated into the software creation process, with continuous validation occurring as developers and AI agents build rather than only after release.

## AI Agents Become First-Class Security Principals

Daniela Da Cruz, VP of R&D & Global Initiatives at Checkmarx, describes a potential “insider threat that is no longer a human one.” AI agents can access source code, infrastructure, credentials, customer data, and production environments. Treating them only as productivity tools leaves a major authorization and accountability gap.

Her proposed model assigns every agent a distinct identity, clearly defined permissions, operational boundaries, and an accountable owner. This aligns with non-human identity management: autonomous systems need controlled entitlements, credential lifecycles, audit trails, and the ability to limit what each agent can reach.

The source does not document a specific agent-related attack. Nevertheless, its architecture raises familiar threat-model questions. A model weakness becomes materially more serious when an agent can retrieve secrets, invoke privileged tools, alter infrastructure, or reach production data under broad permissions. Governance therefore matters independently of any disclosed exploit technique.

## Independent Verification of AI-Generated Code

Tessa Mero, Director of Developer Advocacy at Checkmarx, predicts that developers will stop treating the AI that generated a code change as an authority on whether that change is secure. Independent validation before a pull request is merged will become more important.

The proposed evidence includes what changed, which tests passed, what security checks discovered, and where human review is needed. This is a move toward out-of-band verification: the system that produced code should not also be the sole system certifying its security.

Such controls can add friction to development, especially when teams adopted AI to increase release speed. The likely result is a more deliberate split between code generation and security assurance, with human escalation reserved for decisions based on application sensitivity, authorization design, or unresolved findings.

## Supply-Chain Risk Can No Longer Be Measured by Public Disclosure

Frank Emery, VP of Product Management at Checkmarx, expects incentives around vulnerability disclosure to become less cooperative. According to his prediction, organizations will need to identify critical supply-chain issues themselves rather than rely on outside researchers revealing them.

That changes the operational meaning of a quiet vulnerability ecosystem. An absence of public disclosure no longer reliably indicates an absence of exploitable defects. Continuous internal discovery across dependencies, build artifacts, delivery pipelines, and downstream products becomes a more important assurance capability.

The prediction should be read as a strategic scenario, not evidence that a coordinated campaign of concealment is already underway. It nevertheless supports a defensible principle: public vulnerability feeds are useful inputs, but they cannot substitute for direct monitoring of an organization’s own software supply chain.

## Boards Need Measures That Reflect Residual Risk

Kobi Sivilya, CIO and CISO at Checkmarx, proposes tracking the number of vulnerabilities found in code that has already reached production. A declining trend can demonstrate that security controls are working, while an increase may indicate either insufficient tooling or business decisions overriding security gates.

The proposal is valuable because it focuses on realized exposure rather than completed projects or scanner throughput. However, the source does not define the measurement methodology. A useful implementation would need consistent definitions for what constitutes a vulnerability, when production exposure begins, how duplicates are handled, and which sources are included. Without those controls, the metric could be manipulated by shifting detection timing or narrowing the population being measured.

Sivilya also expects security to remain a standing board-level concern while AI receives greater attention. That is a reminder that governance around emerging systems does not replace established application, infrastructure, and identity risk management.

## Security Must Extend Beyond Traditional Code Testing

Jonathan Rende, Chief Product Officer at Checkmarx, previously argued that application security can no longer stop at the distinction between static and dynamic testing. The relevant expansion includes AI governance, model integrity, and agent-level risk.

This framing does not specify tools, controls, or implementation details, but it identifies three areas that conventional code analysis may not fully address:

- **AI governance:** how models are selected, deployed, monitored, and held accountable.
- **Model integrity:** how systems detect unauthorized changes, compromised artifacts, or unexpected behavior.
- **Agent-level risk:** how autonomous tools are authorized, constrained, observed, and audited.

The useful conclusion is not that existing AppSec practices become obsolete. Rather, code-level assurance remains necessary while gaining additional identity, governance, and behavioral controls for AI-enabled systems.

## What This Means for Security Leaders

The predictions collectively describe a transition from activity-based reporting to evidence-based assurance. Finding vulnerabilities remains necessary, but it no longer demonstrates that a release is safe. The stronger position is to connect findings with validation, remediation, release gates, and measurable outcomes in production.

At the same time, the source is commercially interested commentary from an application security vendor. Its emphasis on validation and proof is consistent with Checkmarx’s market position, so readers should distinguish directional market analysis from neutral technical evidence.

No immediate patch or emergency response follows from the article. Its significance lies in the governance model it anticipates: AI agents require first-class identity controls, generated code needs independent review, supply-chain assurance must be proactive, and security performance should be expressed through outcomes rather than activity counts.


#ApplicationSecurity #AISecurity #NonHumanIdentity #SoftwareSupplyChain #DevSecOps #AIGovernance