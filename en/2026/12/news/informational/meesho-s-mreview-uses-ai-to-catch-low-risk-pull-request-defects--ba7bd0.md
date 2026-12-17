# Meesho’s mReview Uses AI to Catch Low-Risk Pull Request Defects Before Merge

![Meesho’s mReview Uses AI to Catch Low-Risk Pull Request Defects Before Merge](meesho-s-mreview-uses-ai-to-catch-low-risk-pull-request-defects--ba7bd0.png)

## AI-assisted review becomes a pre-merge quality gate

Meesho has adopted an internal AI-assisted review system called **mReview**, built with **GPT‑6.1 Sol** and the **Codex SDK**. The initiative addresses a familiar engineering challenge: a small change may appear isolated while altering the behavior of code in dependent services. Rather than relying only on developers to identify those relationships manually, Meesho uses multiple agents to inspect the surrounding codebase and surface potential problems before a pull request is merged.

The system does not treat every suggested issue as authoritative. Instead, mReview combines broad candidate generation with evidence-based verification, prioritization, and risk-based routing. This design is notable because it addresses one of the central weaknesses of applying generative AI to software review: the tendency to produce plausible findings that are not grounded in executable code or concrete call paths.

## Specialized agents search for different failure modes

According to the case study, one mReview agent looks for functional errors, another searches for security issues, and a third evaluates performance implications. These agents may flag uncertain findings because the workflow initially treats a missed defect as more costly than a false alarm.

That broad detection phase is followed by a separate verification agent. The verifier traces the proposed change through the code that calls it and through the services it interacts with. Findings without supporting code are excluded from the pull-request comments. A further agent combines duplicate results and ranks the surviving findings, allowing only blockers and warnings to appear on the pull request.

The layered approach turns model output into a filtered review signal rather than an unreviewed stream of alerts. It does not eliminate the possibility of false positives or false negatives, but the source does not provide quantitative results against which to evaluate the system’s accuracy.

## A weak test produces false confidence

In the example described by Vibin Reddy, Meesho’s principal engineer, a pull request added product prices to an analytics report. It also introduced a test intended to verify that each price remained associated with the correct item on the page.

The test assigned the same price to every item. As a result, exchanging two items would not alter the test outcome. It could pass even when the price-to-item mapping was wrong, meaning the test did not actually exercise the behavior it was intended to protect.

mReview marked the finding as a blocker. The engineer gave each item a distinct price, added the missing check, and pushed the correction within a few seconds, before the change was merged. The incident is therefore a test-correctness defect that was prevented from reaching production; it is not evidence of an exploited vulnerability or a disclosed compromise.

This example also reflects a broader consequence of coding agents. As more code—and more of the tests validating that code—is generated automatically, tests that appear comprehensive but cannot detect the relevant failure become increasingly important to identify. A test that always succeeds against the faulty condition provides false assurance regardless of how polished it looks.

## Automatic approval remains conditional

mReview assigns each pull request a risk level. Uncertainty results in a higher rating, while changes that could affect other services receive greater scrutiny. Automatic approval is limited to pull requests rated low risk in which every generated blocker or warning has been resolved. Other changes remain subject to human review.

This control is more significant than simply adding an AI reviewer. It establishes explicit gates around model findings and limits the system’s authority. The article presents human involvement as both an escalation path for uncertain or cross-service changes and a way to validate whether developers find the comments useful enough to act on.

Meesho tracks the proportion of bugs mReview catches independently and the proportion of its comments that developers resolve. Reddy treats the second measure as the clearest indication of engineering trust. The source does not disclose either metric numerically, nor does it provide a comparison with the accuracy of human-only review.

## What the case study does—and does not—establish

The article provides a useful architectural example for teams evaluating AI-assisted review. It demonstrates a defense-in-depth pattern: use specialized agents to search broadly, verify findings against code, prioritize what reaches the developer, and retain human review for higher-risk changes.

However, it is a vendor-published customer story, not an independent evaluation or vulnerability advisory. It does not identify the relevant Meesho repository or service, specify the model snapshot or **Codex SDK** version, describe the agents’ prompting and tool-access controls, or disclose benchmark results. It also contains no **CVE**, affected product versions, exploitation details, signs of compromise, or threat activity.

For that reason, the development should not be characterized as a newly disclosed software vulnerability. Its significance is operational: it illustrates how an AI review layer can detect both ordinary coding mistakes and deceptive test coverage while preserving a controlled path to automated approval.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=meesho-s-mreview-uses-ai-to-catch-low-risk-pull-request-defects--ba7bd0)

#Meesho #AIReview #CodeReview #SoftwareTesting #OpenAI #ApplicationSecurity