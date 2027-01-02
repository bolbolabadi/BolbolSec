# MAI Cyber 2 Flash: Microsoft's Low-Cost Security Model for Agentic Code Scanning in MDASH

![MAI Cyber 2 Flash: Microsoft's Low-Cost Security Model for Agentic Code Scanning in MDASH](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20270102-54b16a2e3e-Microsoft-Launches-MAI-Cyber-2-Flash-AI-Model-to-Find-Security-Vulnerabilities-at-11_-of-the-Cost12.webp/Featuredimage)

## What MAI Cyber 2 Flash is

MAI Cyber 2 Flash is a cybersecurity-focused AI model that Microsoft has added to its Multi-Model Agentic Scanning Harness (MDASH) preview, where it is applied to source-code analysis and remediation workflows. It is worth being precise about the product boundary: the model is a component inside an agentic scanning pipeline, not a standalone scanner application. Microsoft first presented it at Ignite 2026 and announced the regional MDASH rollout on December 31, with the model becoming available to preview customers at the start of January.

That framing matters for anyone slotting the tool into an application security programme. The model supplies candidate findings; the harness supplies orchestration, and — according to the source — a separate validation stage sits between candidate findings and escalation to engineering teams in Microsoft's Windows agentic scanning pipeline.

## Availability and configuration path

The rollout details published in the source are narrow:

- **Existing MDASH preview customers on the MAI profile** in Japan East, France Central, and West US receive the upgrade automatically. No manual configuration step is described.
- **Additional regions** are planned for January 2027.
- **New customers** can request access through the Microsoft Foundry integration.
- **Eligible customers** receive a 50% discount on applicable Flash inference charges through May 31, 2027.

One qualification is stated explicitly and is easy to misread: the promotional discount applies to model inference charges, not to the full cost of running an application security assessment. The source does not publish command-line syntax, configuration file formats, API parameters, or a model version identifier for MAI Cyber 2 Flash, so no installation walkthrough can be given here without inventing one. Access is described purely in terms of the Microsoft Foundry integration and the existing MDASH preview profile.

## The benchmark claims, and what they actually measure

Microsoft's internal evaluation in MDASH measured **recall** — the share of known security defects that a model identified across complex software projects. Two separate evaluations of the model are compared against different baselines, and the numbers should not be merged:

| Benchmark | Metric | MAI Cyber 2 Flash | Baseline | Cost claim |
|---|---|---|---|---|
| MDASH internal evaluation suite | Discovery recall of known defects | 85.14% | 90.70% (GPT-6 Cyber) | ~11% of benchmark model inference cost; ~5% during the promotion |
| Preliminary white-box web-app evaluation, 28 tasks | Verified exploit coverage | 53.6% combined with GPT 5.5 | 42.9% (GPT 5.5 alone) | Estimated 25–70x lower inference cost than GPT 5.5 across three testing scenarios, based on list pricing |

The first figure is a straight trade-off: the model trails GPT-6 Cyber by 5.56 percentage points on recall while incurring roughly 11% of the benchmark's model inference cost. The second is a coverage story about combination rather than substitution — independently verified results from GPT 5.5 and MAI Cyber 2 Flash together raised verified exploit coverage by 10.7 percentage points over GPT 5.5 working alone.

The source also notes that both models passed all 11 hard-boundary safety checks in the web application evaluation.

## Why recall alone is an incomplete buying signal

Several limits are stated in the source, and they deserve as much attention as the headline percentages:

- **False positives are not reported.** Recall quantifies how many known defects were found; it says nothing about how many findings were spurious, or how much engineering time was consumed validating them. A higher-volume, cheaper scan can shift cost into human triage rather than remove it.
- **The two comparisons use different baselines and task sets.** GPT-6 Cyber is the counterpart in the MDASH suite; GPT 5.5 is the counterpart in the 28-task web application evaluation, which used list pricing rather than billed totals.
- **Neither benchmark establishes total scan cost**, and preliminary coverage figures are not predictive of results for every application.
- **All figures are vendor-supplied internal evaluations.** No independent third-party replication is described.

There is also a related data point that should be read with care: in an open-source code remediation pilot, GitHub and Microsoft used an **earlier** MAI Cyber model in MDASH to propose patches alongside candidate findings, which helped maintainers fix 55 issues across six projects. The pilot demonstrates a detection-to-patch-review workflow, but because it used a predecessor model it does not independently corroborate Flash's recall or pricing claims.

## Advanced capabilities and the agentic roadmap

The differentiating feature set described in the source is architectural rather than command-level:

- **Inference economics gated by downstream validation.** With candidate findings passing through a separate validation stage before escalation, broader repository coverage becomes affordable — triage discipline is where the savings are protected, not in the model call itself.
- **Patch proposal inside the same loop.** The remediation pilot shows candidate findings accompanied by proposed patches, which moves reviewer attention from identifying issues toward judging patch correctness.
- **Planned integration with Microsoft Perception.** Microsoft is targeting the first quarter of 2027 for integration with the Web App Pen Test Agent in Perception's multi-agent security architecture. That integration is forward-looking and not shipped as of the source's publication; its white-box benchmark measures verified exploit coverage, a different metric from discovery recall.

## How it compares to the alternatives

The only alternatives the source supports a comparison against are the models Microsoft evaluated it beside: **GPT-6 Cyber** on the MDASH suite and **GPT 5.5** on web application testing. On the evidence available, the positioning is straightforward — MAI Cyber 2 Flash is the cost-optimised option, accepting a measurable recall gap on the MDASH suite relative to GPT-6 Cyber, and functioning in the web-application setting as a complement to GPT 5.5 rather than a replacement. The combination result (53.6% versus 42.9%) is the more interesting signal for teams already running multi-model pipelines.

No comparison against other agentic scanning harnesses, open-source scanners, or static analysis tools appears in the source, so any such ranking would be speculation.

## Cost economics in practice

Microsoft puts the promotional benchmark cost at approximately 5% of GPT-6 Cyber's, down from about 11% before the discount. The 50% discount runs through May 31, 2027 for eligible customers. Because the promotion covers model inference charges only, the budget line that grows — human validation of findings and review of proposed patches — sits outside the discount entirely. That is the most consequential commercial detail in the availability terms.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=mai-cyber-2-flash-microsoft-s-low-cost-security-model-for-agenti-548837)

#MAI_Cyber_2_Flash #MDASH #Agentic_Code_Scanning #Application_Security #AI_Code_Analysis #Static_Analysis