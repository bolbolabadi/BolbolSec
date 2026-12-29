# Prompt Injection Isn't a Bug You Can Patch: Inside Picus Security's Framework for Validating LLM and Agent Controls

![Prompt Injection Isn't a Bug You Can Patch: Inside Picus Security's Framework for Validating LLM and Agent Controls](https://www.picussecurity.com/hubfs/picus-how-to-validate-ai-security-controls-blog-preview-dec23.png)

## A methodology argument, not a vulnerability record

The source examined here is a vendor blog post from Picus Security, dated 2026-12-26 in the supplied metadata and scored by the feed's own risk engine as `informational` with a technical score of 0/100 for the straightforward reason that it links no vulnerability records. That classification is correct and shapes everything that follows: there is no CVE, no affected-version matrix, no vendor advisory, no exploit chain, and no incident telemetry in the material. It is guidance content about how to test AI systems, not a disclosure about a specific broken one.

That distinction matters for how the article should be read. The affected surface is architectural — LLM-backed applications and tool-using agents — rather than a named product at a named version. Anyone looking for a patch-management action item will not find one, and the analysis below deliberately does not manufacture one.

## The research question

Stripped to its core, the question the source poses is this: if you cannot read a model the way you read source code, cannot patch it the way you patch a library, and cannot rely on a single test result because the same prompt can produce different answers, how do you establish that the controls around an AI application actually constrain it?

The answer offered is programmatic. Test the AI system with real adversarial input, prioritise the layer the defending team can actually change — guardrails, system prompts, tool permission scopes — and convert the exercise from a point-in-time assessment into a repeatable programme. Everything else in the source supports that argument.

## The technical framing: three failure classes

The load-bearing technical claim is a design property rather than a defect. A language model does not maintain a built-in separation between data and instructions; untrusted content and operator intent occupy the same token stream. The source attributes to the UK NCSC the position that prompt injection may never be fully mitigated — an epistemic caveat worth taking seriously, because it reframes the defensive goal as containment and blast-radius reduction rather than elimination.

Three failure classes are described in the supplied excerpt:

- **Prompt injection**, tracked as **OWASP LLM01:2026 Prompt Injection**. The source distinguishes *direct* injection, where the user supplies the malicious instructions, from *indirect* injection, where the payload arrives through a document, web page, email, or tool response the model ingests on its own. The second variant is structurally more dangerous: the attacker needs no account and no session, only the ability to place content where the retrieval or tool pipeline will pick it up.
- **Hidden context exposure** — extraction or reconstruction of system prompts, developer instructions, retrieved policy text, and tool schemas. The source notes that OWASP widened this entry for the 2026 taxonomy and gives a blunt operational rule: treat hidden context as discoverable and never as a security boundary for authorization or filtering. Of everything in the material, this is the most immediately actionable constraint.
- **Jailbreaks and guardrail bypasses** — persuading the model to abandon its own restrictions. The source explicitly separates this from injection: injection hijacks the application's task or trust boundary so that data behaves as instructions, whereas a jailbreak targets the model's behavioural constraints.

Data leakage, tool misuse, poisoning, and unsafe output are named as adjacent categories but are not developed in the available text.

## Why conventional AppSec tooling does not transfer unchanged

The source identifies three properties that distinguish AI security testing from SAST, DAST, and a conventional penetration test:

1. **Non-determinism.** The same prompt can yield different output, so single-shot testing produces unreliable conclusions. A negative result is not evidence that a control exists.
2. **No patchable line.** There is no source location to remediate. Durable fixes live in the surrounding controls layer, not in the model.
3. **No readable behaviour.** The model cannot be audited the way code is read; the only way to characterise it is to stimulate it and observe the response. The source's operating heuristic is that if a model consumes untrusted input, it should be assumed capable of emitting arbitrary output.

Importantly, the source does not argue that traditional testing is obsolete — it positions AI security testing as additive to SAST, DAST, and penetration testing, layered on top rather than substituted for them.

## Evidence and data — and what is missing from it

Two quantitative claims carry the argument, and both arrive without the supporting apparatus a research reader would want.

**The 92% figure.** Among organisations that experienced an AI-related breach, 92% lacked proper access controls on their AI models and data. The underlying study, sample, sampling method, and time window are not supplied in the context, so the number should be used as a directional argument for control coverage, not as a measured base rate.

**The GPT-4.1 drift observation.** Refusal rates on a single topic reportedly moved from 20% to 60% across two weeks with no announced policy change. The source does not explain the mechanism, and no independent confirmation is available here. The detail is nonetheless the most interesting item in the material, because it implies that guardrail efficacy is a moving target: a control validated last month cannot be assumed to hold this month. This is offered as an observation, not a measured experiment with a published protocol.

**Standards references.** The source notes that the field has no unified definition or standardised approach. OWASP released its **AI Testing Guide v1** in **November 2025** and frames the activity as "trustworthiness" testing, while **NIST** uses **TEVV** — test, evaluation, verification, and validation. For reporting and audit purposes the source recommends mapping findings across **OWASP** (which enumerates weaknesses), **MITRE ATLAS** (which enumerates attacker techniques), **NIST AI RMF** (which enumerates organisational activities), with the **EU AI Act** as a regulatory overlay. The fragmentation of definitions is itself operationally relevant, since it makes third-party attestations difficult to compare.

## What was demonstrated versus what is interpretation

This distinction needs to be explicit, because the source is easy to mistake for a study.

**Reported as fact by the source:** the absence of a data/instruction boundary in language models; the NCSC position on prompt injection mitigation; the OWASP, NIST, and EU AI Act references; the 92% access-control statistic; the GPT-4.1 refusal-rate shift; and the claim that Picus AI Security Validation tests deployed guardrails, system prompts, and agent tool permissions with real adversarial attacks.

**Not demonstrated in the supplied material:** any measured success rate for prompt injection against a specific deployment, any comparative benchmark of guardrail effectiveness, any reproducible experimental protocol, any exploit artefact, and any evidence corroborating the two statistics. The article text is also truncated mid-sentence during the jailbreak discussion, so the later sections on testing approaches and programme design are incomplete here.

**Interpretation by this analysis:** that indirect injection is the more dangerous variant follows from the trust-boundary description in the source, not from an explicit ranking in it. That tool permissions are the most direct containment lever is an inference from the source's own prioritisation argument. That assurance decays quickly is a reading of the drift observation rather than a measured finding.

## Limitations

- **Single vendor source.** One blog post, written by a vendor whose commercial product performs the testing it recommends. That does not make the argument wrong, but it does mean the recommended approach and the recommended tool are not independent propositions.
- **Uncited statistics.** Neither the 92% figure nor the refusal-rate shift can be traced or verified from the supplied context.
- **No exploitation measurement.** The techniques discussed are well known and low cost to attempt, but the source provides no success-rate data against real deployments.
- **Truncated source.** Key sections are incomplete, so the coverage of testing methodologies and framework mappings is necessarily partial.
- **No product-level specificity.** No version, component, or configuration is identified as weak; the affected surface is described only at class level.

## Practical implications for defenders

The reported guidance converges on a small number of design decisions that do not depend on the model behaving well:

- **Never let hidden context serve as an authorization boundary.** Filtering or access decisions that depend on the secrecy of a system prompt, or on the model declining to reveal it, are decisions the model can be talked out of.
- **Scope tool permissions to least privilege.** Injection becomes real-world action only through the tools an agent can invoke, which makes permission scope the constraint that bounds the damage.
- **Exercise deployed controls, not proxies.** The source's argument is that testing the actual guardrail, prompt, and permission configuration is what produces meaningful results.
- **Treat validation as continuous.** Non-determinism plus observed behaviour drift over short windows means one-off assessments decay; the source advocates a repeatable programme.
- **Map findings to frameworks.** OWASP, MITRE ATLAS, NIST AI RMF, and the EU AI Act give results a communicable, auditable shape.
- **Keep conventional AppSec testing in place.** The source frames AI testing as additive.

The organising principle across all of these is that the model is not the control. The controls are the guardrails, the prompts, the permission scopes, and the architecture that surrounds an inherently non-deterministic component fed untrusted input.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=prompt-injection-isn-t-a-bug-you-can-patch-inside-picus-security-8023ec)

#LLM_security #prompt_injection #AI_security_testing #agentic_AI #OWASP_LLM_Top_10 #AppSec