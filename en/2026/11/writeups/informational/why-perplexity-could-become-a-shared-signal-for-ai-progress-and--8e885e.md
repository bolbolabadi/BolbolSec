# Why Perplexity Could Become a Shared Signal for AI Progress and Safety

![Why Perplexity Could Become a Shared Signal for AI Progress and Safety](why-perplexity-could-become-a-shared-signal-for-ai-progress-and--8e885e.png)

## Executive summary

OpenAI researcher Jakub Pachocki proposes using perplexity as a shared measure of progress in foundation-model pretraining and as an input to industry safety standards. Perplexity reflects how accurately a model predicts the next token on average; lower values indicate stronger predictive performance. The proposal offers a potentially stable signal across model generations, while also requiring caution because predictive performance does not directly measure every capability or safety property.

This is a research and governance development rather than a cyber vulnerability. The supplied article does not identify an affected endpoint, vulnerable version, threat actor, exploit, or offensive use of the capabilities described.

## A common yardstick for model progress

The source frames modern AI development around training a large model—described as a compressor or predictor—on a substantial dataset. Broad latent capabilities are created during pretraining, after which prompting, finetuning, and reinforcement learning can be used to elicit specific behaviors.

That distinction matters because downstream benchmarks may age quickly. A task designed to identify early progress can become saturated once systems consistently exceed it, making it less useful for comparing subsequent generations. Perplexity, measured on a held-out dataset, has remained relevant across a longer span of model development.

Lower perplexity means that, on average, a model assigns more probability to the next token. The article also discusses log-perplexity and cross-entropy loss as equivalent measurement approaches. Publishing internal measurements would allow other model developers to compare trajectories on a common quantitative basis, although meaningful comparisons would depend on shared datasets, reporting methods, and metric definitions.

## Capability transitions associated with lower perplexity

The article presents several historical observations:

- GPT‑2 was described as capable of consistently formulating coherent paragraphs.
- GPT‑3 demonstrated in-context learning from a small number of task examples.
- GPT‑3.5, at a log-perplexity of approximately 0.99 on OpenAI's current main evaluation dataset, supported fluent conversation and formed the basis for the original ChatGPT.
- GPT‑4, at approximately 0.91, was described as proficient at using chain-of-thought reasoning productively.
- At losses below 0.8, the source reports the emergence of transformative capabilities in areas including cybersecurity and mathematics.

These observations support the idea that major capabilities can emerge as pretraining improves. They do not establish exact thresholds for individual abilities: Pachocki explicitly notes that the emergence of those capabilities was not clear in advance and that no precise threshold had been identified from the outset.

## Why perplexity may help safety coordination

The proposed value of perplexity is not that it serves as a complete capability test. Its purpose is to offer a durable signal for the underlying “intelligence substrate” and to help identify when new capabilities may become accessible through targeted elicitation.

OpenAI says it considered the competitive cost of disclosing its internal perplexity measurements before publishing them. According to the source, that transparency concern was outweighed by the urgency of establishing shared safety measures across the industry. The proposal therefore reflects a tradeoff between competitive visibility and coordinated governance.

For that coordination to work, the industry would still need comparable evaluation data and reporting practices. Safety testing, task-specific evaluations, and other capability assessments would remain necessary because a lower aggregate prediction loss does not reveal how a system behaves in a particular domain.

## The bounded cybersecurity relevance

The source mentions transformative cybersecurity capabilities appearing below a loss threshold of 0.8. That is significant for understanding how model progress may affect security research and defense, but it is not evidence of a software flaw or active exploitation.

No exploitability chain appears in the article. It provides no mapping from a perplexity value to a reliable attack technique, no affected API or infrastructure component, no proof of concept, and no indication that a particular model has been used offensively. GPT‑2, GPT‑3, GPT‑3.5, and GPT‑4 are cited as historical examples of capability progression, not as vulnerable releases.

The appropriate interpretation is therefore forward-looking: as predictive performance improves, previously latent capabilities may become easier to elicit, which increases the importance of evaluation and governance before deployment. Perplexity alone cannot determine whether a model is secure or unsafe in any specific context.

## Expert insight

Perplexity is attractive as a coordination metric because it targets the pretraining process that produces general capabilities rather than a short list of downstream tasks. That makes it less vulnerable to benchmark saturation and more useful for comparing broad development trajectories. However, cross-model comparability is the central implementation challenge. Differences in tokenizer design, data composition, preprocessing, context length, and evaluation datasets can make raw perplexity values incomparable. A practical shared framework would need standardized reporting and disclosure rules alongside capability-specific evaluations.


#Perplexity #CrossEntropyLoss #AIModelEvaluation #AI_safety #FoundationModels