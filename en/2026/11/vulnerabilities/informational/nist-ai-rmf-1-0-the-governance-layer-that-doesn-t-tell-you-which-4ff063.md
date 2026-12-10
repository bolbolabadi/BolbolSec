# NIST AI RMF 1.0: The Governance Layer That Doesn't Tell You Which Attacks to Test For

![NIST AI RMF 1.0: The Governance Layer That Doesn't Tell You Which Attacks to Test For](https://www.picussecurity.com/hubfs/picus-NIST-AI-RMF-blog-preview.png)

## Executive Summary

The material circulating here is not a vulnerability advisory. It is an explainer of the NIST AI Risk Management Framework, document identifier **NIST AI 100-1**, released **January 26, 2023**. Scoring engines that expect a CVE, an affected product, or a patch will find nothing to score here, and that absence is correct rather than a gap in the analysis.

What the framework actually delivers is a common structure for identifying, measuring, and managing AI system risk across an AI system's lifecycle. NIST designed it to be voluntary, sector-agnostic, and use-case agnostic. There is no certification or audit scheme attached to it, so it functions as a reference artifact: regulators, customers, and auditors use its four Core functions and 72 subcategories as the yardstick when evaluating whether an organization manages AI risk.

Two boundaries matter more for security teams than the feature list. The framework does not prescribe risk tolerance — each organization defines its own. And it does not tell you which attacks to test against. Appendix B of AI RMF 1.0 concedes that guidance available before the framework could not comprehensively address evasion, model extraction, membership inference, availability, and the broader attack surface of AI systems. The division of labor is deliberate: the governance layer defines process and trust characteristics, while attack taxonomies come from elsewhere.

## What the Framework Is — and What It Isn't

NIST also publishes the Risk Management Framework for federal information systems (**SP 800-37**), commonly called the NIST RMF. The two documents have different scopes and different audiences. AI RMF 1.0 addresses AI systems; SP 800-37 addresses federal information systems. Deliverables that mention "NIST RMF" should distinguish them explicitly, because conflating the two is a recurring source of confusion in assessments.

Beyond that, the framework has no badge to obtain. Because no certification or audit scheme exists, adoption is a decision rather than a compliance obligation — non-adoption becomes a compliance question only when a regulator, customer, or contract references it.

## Anatomy of the Document

AI RMF 1.0 runs 48 pages and splits into two parts.

**Part 1 — Foundational Information** covers concepts: what risk means for AI, who the framework is written for, and what makes an AI system trustworthy. **Part 2 — Implementation** covers the four functions of the Core and the Profiles that adapt them to a specific setting. Three companion resources sit outside the framework document and follow their own update schedule; the source material does not name them, so they are left unnamed here.

### Framing Risk

Risk is defined in probabilistic-consequential terms: how likely an event is, combined with how bad the consequences would be. Harm is sorted into three tiers:

- Harm to people
- Harm to organizations
- Harm to ecosystems

Four challenges follow:

**Measurement** — complicated by third-party components, emergent risks, scarce metrics, the gap between lab and production conditions, and inscrutable models.

**Risk tolerance** — NIST does not prescribe it; each organization defines its own.

**Prioritization** — development and deployment should cease safely if risk is unacceptable, until the risk can be sufficiently managed.

**Organizational integration** — AI risk folded into existing enterprise risk management alongside cybersecurity and privacy, rather than run as a parallel silo.

### Audience and Lifecycle

The primary audience is *AI actors* — the people and organizations that design, develop, deploy, evaluate, or use AI systems — distributed across six lifecycle stages: plan and design, collect and process data, build and use model, verify and validate, deploy and use, operate and monitor.

The framework deliberately separates those who build models from those who verify and validate them, and introduces **TEVV** — Test, Evaluation, Verification, and Validation — as a cross-cutting activity spanning every stage rather than a pre-deployment gate.

A secondary audience — researchers, advocacy groups, civil society organizations, end users, and affected communities — *informs* the primary audience rather than using the framework directly. Informing here means supplying context, norms, and boundary conditions: the conditions under which AI risk gets managed.

### Trustworthiness Characteristics

AI RMF 1.0 defines a trustworthy AI system as one that is:

- valid and reliable
- safe
- secure and resilient
- accountable and transparent
- explainable and interpretable
- privacy-enhanced
- fair, with harmful bias managed

NIST draws Valid and Reliable as the base layer — a necessary condition for the rest.

## Where the Actual Technical Risk Lives

Because the framework is not an attack surface, there is no adversary, no trigger, no asset, and no precondition to exploit. The risk it discusses is organizational and operational risk arising from AI systems, not a specific exploitable flaw. There are no affected products, vendors, version ranges, platforms, or configurations — AI RMF 1.0 applies to any AI system in any sector by design.

The substantive threat content sits in what the framework points outward to. The attack classes named in the source — evasion, model extraction, membership inference, availability, and the wider AI attack surface — are practitioner knowledge that exists outside the document. The division is explicit: the framework asks teams to prove that AI systems were tested for security and resilience, while **OWASP LLM Top 10** and **MITRE ATLAS** supply the attack taxonomy to test against and the technique-level enumeration for adversary emulation.

The measurement challenge deserves a second look, because it is effectively a list of reasons why attacker behavior is harder to detect in AI than in classical infrastructure. Third-party components sit outside direct visibility. Emergent risks do not reduce to known-bad inputs. Metrics are scarce. Lab conditions diverge from production. Models are inscrutable. Those conditions are exactly why extraction, inversion, membership inference, evasion of safety tuning, large-scale data poisoning, and interface-level prompt injection succeed or persist unnoticed in practice. The framework treats them as measurement problems; they read just as naturally as reasons blue teams struggle to build reliable detection.

## Practical Impact on Security Teams

The impact is indirect but structural. A repeatable vocabulary and audit trail now exist for a domain that previously lacked shared terminology. An auditor asks for evidence mapped to the four Core functions and the 72 subcategories, and the organization supplies it — which reshapes what evidence security teams are expected to produce, and in turn influences engineering priorities and procurement language.

The first gap a reviewer is likely to find is the absence of an internally documented risk tolerance threshold. Since NIST does not supply one, an empty slot where a threshold should be is a structural hole in the evidence trail, not a minor omission.

## Practical Applications

The most defensible use of AI RMF is as an evidence-mapping spine rather than a compliance shortcut. Mapping existing AI testing and governance artifacts to the four Core functions and 72 subcategories reveals where coverage is genuinely demonstrated and where a claim is only asserted.

The Appendix B gap list is the highest-value item for a security team, because it identifies the classes the framework knowingly left open. Each of those classes — evasion, model extraction, membership inference, availability — requires a dedicated testing program; none is covered by adopting the framework itself.

## Where the Framework Stops

Because there is no certification or audit scheme, an organization cannot point to a badge, certificate, or external attestation as evidence of conformance. Its evidence is self-generated, and its credibility rests on whether a regulator, customer, or auditor accepts the mapping. That makes the framework useful as shared scaffolding and weak as proof.

## Expert Insight

The most consequential line in the source material is the Appendix B concession. It is easy to read AI RMF 1.0 as an AI security standard and therefore as a coverage claim — as though adopting it addresses model extraction or evasion. It does not. The document is explicit that pre-existing guidance could not comprehensively cover evasion, model extraction, membership inference, availability, or the wider AI attack surface, and it declines to prescribe risk tolerance or attack selection. So the framework governs the *process of reasoning about* AI risk while leaving the *threat model itself* entirely to the adopter.

That boundary is why the measurement challenge deserves more attention than it usually gets. The five obstacles NIST lists — third-party components, emergent risks, scarce metrics, the lab-to-production gap, and inscrutable models — are not administrative friction. They are the structural reasons AI attack techniques evade detection: if you cannot inspect the components, cannot enumerate emergent failure modes, cannot obtain metrics, cannot replicate production conditions, and cannot explain model behavior, then a passing test result is weak evidence regardless of how many tests were run. Organizations that map their evidence to the 72 subcategories without solving measurement first will produce an impressive document with a hollow center.

For that reason, AI RMF works best as a document spine — a way to make AI risk legible to governance functions that otherwise have no vocabulary for it — rather than as a technical control. The technical control set still lives in OWASP LLM Top 10, MITRE ATLAS, and the organization's own risk-tolerance decisions.

## Recommendations

- Map existing AI testing and governance artifacts to the four Core functions and 72 subcategories, so evidence is demonstrable rather than asserted.
- Document an explicit, organization-defined risk tolerance threshold, since NIST deliberately supplies none.
- Stand up dedicated testing programs for the Appendix B gaps — evasion, model extraction, membership inference, and availability — because adoption of the framework does not cover them.
- Use OWASP LLM Top 10 to select which attacks to test for and MITRE ATLAS for technique enumeration and adversary emulation.
- Run TEVV across all six lifecycle stages instead of as a pre-deployment gate, and preserve separation between model building and model verification.
- Fold AI risk into existing enterprise risk management alongside cybersecurity and privacy rather than operating it as a parallel silo.
- Adapt the Core through Profiles for the specific setting; the generic Core alone will not cover a domain-specific case.
- Apply the prioritization rule — cease development and deployment safely when risk is unacceptable until it can be sufficiently managed.
- Label every deliverable with the correct document identifier (NIST AI 100-1 for AI, SP 800-37 for federal information systems) to avoid scope confusion.

## Conclusion

NIST AI RMF 1.0 is a mature, well-structured governance artifact with an honest statement of its own limits. Its significance for the security community is not that it makes AI systems safer by itself, but that it codifies a shared vocabulary for AI risk at a moment when auditors and customers are beginning to ask for it — and that it explicitly declines to pretend the open attack classes are already solved.


#NIST_AI_RMF #AIRiskManagement #AI_Security #OWASP_LLM_Top10 #MITRE_ATLAS #AI_Governance