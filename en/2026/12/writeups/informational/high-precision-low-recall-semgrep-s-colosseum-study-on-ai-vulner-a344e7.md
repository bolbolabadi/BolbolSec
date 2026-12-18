# High Precision, Low Recall: Semgrep’s Colosseum Study on AI Vulnerability Detection

![High Precision, Low Recall: Semgrep’s Colosseum Study on AI Vulnerability Detection](high-precision-low-recall-semgrep-s-colosseum-study-on-ai-vulner-a344e7.png)

## Research question

General-purpose model benchmarks often emphasize reasoning, mathematics, and coding. Those scores do not directly answer whether an AI system can inspect an existing codebase and identify security defects with acceptable precision, recall, reliability, and cost.

Semgrep’s Colosseum Model Study was designed around that operational gap. Its questions included which configurations identify real vulnerabilities, how many reference vulnerabilities they miss, what successful analysis costs, and how dependable the resulting findings are. The unit of evaluation was a model-and-harness configuration rather than an isolated model, reflecting the way AI is commonly used in application-security workflows.

The study was conducted in November 2026, with results discussed in Semgrep’s December 2026 *State of AI Code Security: Benchmark Report* and its article published on December 16, 2026.

## Scope and methodology

The benchmark covered five vulnerability classes commonly encountered in application security:

- Insecure direct object reference (IDOR)
- Server-side request forgery (SSRF)
- SQL injection
- NoSQL injection
- Cross-site scripting (XSS)

Semgrep tested 11 configurations involving providers including OpenAI, Anthropic, Google, xAI, Z.ai, and DeepSeek. The material available for this analysis does not identify the exact model versions, harness versions, prompt designs, or individual configuration-to-provider mapping. The results should therefore be treated as measurements of combined configurations, not as intrinsic properties of the providers’ underlying models.

Each configuration ran three times against the same 16 combinations of repositories and vulnerability classes. This produced 528 attempts:

| Evidence | Reported result |
|---|---:|
| Configurations | 11 |
| Repository and vulnerability-class combinations | 16 |
| Runs per configuration | 3 |
| Total attempts | 528 |
| Scorable attempts | 505 |
| Attempts that failed to complete | 23 |

The 23 incomplete attempts were retained as failures rather than discarded and replaced. This is an important methodological strength because it exposes operational incompleteness instead of hiding it behind a best-of-run selection process.

The primary metrics were precision, recall, and F1 score. Precision captures how often reported findings were valid, while recall captures how many vulnerabilities in the reference dataset were identified. Results were averaged across vulnerability classes so that strong performance in one class could not conceal weakness in another.

Finding validation combined reference labels, agentic adjudication supported by Semgrep’s analysis tooling, and human review. The researchers also examined individual agent traces to understand how investigations proceeded and where they failed. Operational cost was measured through cost per successful scan and cost per scored true positive. Although those measures were part of the design, the available material does not provide numerical cost results or a configuration-level cost ranking.

## Core findings

The central result was a pronounced difference between precision and recall:

| Metric | Median macro result | Interpretation |
|---|---:|---|
| Precision | 95.4% | Reported findings were classified as valid at a high rate. |
| Recall | 11.4% | The configurations identified only a small share of the reference vulnerabilities. |

The interpretation is not that every configuration behaved identically or that every deployment will miss exactly the same proportion of vulnerabilities. The figures are medians of macro-averaged results across selected vulnerability classes and repositories. They also cannot be converted directly into a universal miss rate for arbitrary production code.

What the figures do show is a meaningful asymmetry. A configuration can produce a short and apparently reliable list of findings while leaving most labeled vulnerabilities undiscovered. Precision evaluates the quality of claims made by the system; recall evaluates how much of the known problem set those claims cover. Treating those metrics as interchangeable creates a false sense of completeness.

The benchmark also recorded 23 failures among 528 attempts. That is not merely a secondary statistic in an AI-assisted security workflow. A scan that does not complete provides no detection value, while failed work may still consume time, tokens, and reviewer attention. The study’s inclusion of failed runs makes its reliability assessment more representative than an evaluation based only on successful executions.

## What the researchers demonstrated

Based on the supplied study results, the following points are directly supported:

1. Across the 11 tested configurations, median macro precision was 95.4% and median macro recall was 11.4%.
2. The benchmark consisted of 528 attempts, of which 505 were scorable and 23 failed to complete.
3. Each configuration was evaluated three times across 16 repository and vulnerability-class combinations.
4. The test covered IDOR, SSRF, SQL injection, NoSQL injection, and XSS.
5. Results were evaluated using reference labels, agentic adjudication with Semgrep’s tooling, and human review.
6. The analysis considered agent traces, cost per successful scan, and cost per scored true positive.
7. Remediation quality, exploit generation, and model refusal behavior were outside the study’s scope.
8. The research was explicitly exploratory rather than an exhaustive evaluation of security-engineering tasks.

No configuration-level accuracy table, numerical cost comparison, repository-selection criteria, or exact model and harness inventory is present in the material summarized here. The available results support conclusions about the overall precision-recall pattern, but not a complete vendor or model ranking.

## Interpretation for defenders

The following conclusions are analytical implications of the reported results rather than additional experimental findings:

- **AI output should not be interpreted as a completeness measure.** A high precision result establishes that reported findings tend to be valid, not that the scan covered the codebase or its security defects.
- **Recall is critical for coverage-oriented workflows.** If AI-assisted review is used to discover unknown issues, low recall limits its value even when false positives are uncommon.
- **Configuration results are system results.** Model behavior, harness behavior, tool access, and repeated-execution reliability are combined in each measurement. Ranking models in isolation would discard part of the evaluated system.
- **Failure rates belong in procurement criteria.** Cost per successful scan and completion rate can materially change the economics and coverage of a deployment.
- **Aggregate scores can conceal class-specific weaknesses.** Macro averaging reduces the effect of one exceptionally strong class, but defenders still need per-class results to understand where a workflow is most or least effective.
- **Finding a weakness is not the same as reducing it.** Because remediation and exploit generation were not evaluated, the benchmark cannot establish end-to-end risk reduction.

A plausible operational role for these systems is high-confidence triage or review assistance. The study does not directly test that workflow, however, so it would be an extrapolation to treat the results as proof of that use case.

## Limitations

Several boundaries limit how far the findings can be generalized:

- **Exploratory scope:** Semgrep characterizes the work as exploratory rather than comprehensive.
- **Limited vulnerability coverage:** Only five application-security classes were tested.
- **Limited repository matrix:** Sixteen repository and vulnerability-class combinations do not represent the full diversity of languages, frameworks, architectures, and defect patterns found in production.
- **Configuration-level attribution:** Because model and harness were evaluated together, the results cannot cleanly isolate the contribution of either component.
- **Incomplete implementation details in the available summary:** Exact model versions, harness versions, repository characteristics, and cost values are not supplied, limiting independent reproduction from this material alone.
- **No end-to-end security outcome:** Remediation quality, exploit generation, and refusal behavior were excluded.
- **No broad production-behavior evidence:** The study evaluates controlled repository analysis rather than continuous operation across heterogeneous enterprise estates.
- **Metric limitations:** Precision does not reveal the absolute number of findings or total reviewer workload, while the macro median does not show the full spread between configurations.
- **Unspecified failure causes:** The 23 incomplete attempts are counted, but the available material does not attribute them to model behavior, harness behavior, infrastructure, or another cause.

The benchmark’s use of reference labels, adjudication, and human review strengthens its grounding, but it remains dependent on the quality and representativeness of that reference process. The available summary does not report inter-rater agreement or uncertainty intervals.

## Practical implications for defenders

For organizations evaluating AI-assisted application security, the study supports a conservative interpretation of benchmark results. A model may be well suited to producing a precise review queue while still being unsuitable as the sole control for discovering security issues.

Security teams can use the study as a model for their own evaluations rather than as a ready-made ranking. Internal repositories and vulnerability classes should form the test set, with both reported and missed findings independently adjudicated. Failed runs should remain visible, class-level results should be retained, and cost should be measured against useful outcomes rather than attempted runs alone.

The study also reinforces a separation between detection and remediation. A workflow that identifies a precise set of issues but generates weak fixes, overlooks exploitability, or refuses difficult cases may produce less risk reduction than its detection score suggests. Those capabilities require separate evaluation before deployment decisions are made.

Finally, the low recall median is a reminder that AI should not displace complementary discovery mechanisms. Static analysis, testing, threat modeling, manual review, and other controls can address different parts of the vulnerability landscape. The value of AI-assisted analysis depends on how its precision, incomplete recall, operational failures, and cost fit into that broader system.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=high-precision-low-recall-semgrep-s-colosseum-study-on-ai-vulner-a344e7)

#AI_Code_Security #Vulnerability_Detection #Application_Security #Security_Benchmarking #IDOR_SSRF