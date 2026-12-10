# Does Prompt Order Change How Well LLMs Explain Hard Topics? A Look at the ELI5 Ordering Experiment

![Does Prompt Order Change How Well LLMs Explain Hard Topics? A Look at the ELI5 Ordering Experiment](does-prompt-order-change-how-well-llms-explain-hard-topics-a-loo-8ba753.png)

## Background

The republished piece on https://buaq.net/go-458841.html (originating from catchingphish.com, dated 2026-12-03) is a non-security write-up about prompt engineering for plain-language explanations. The acronym "ELI5" — "explain it like I'm 5" — is used as shorthand for requesting a simplified explanation of a complex topic. The author treats the question as an experimental problem rather than a vulnerability investigation.

## The Core Hypothesis

Large language models, whether frontier or open-weight, do not retain memory across turns of a conversation in the human sense. Each time a new message is sent, the application transmits the entire conversation history back to the model, which then re-reads it from scratch before producing the next response. From this architectural behaviour the author derives the hypothesis: if every follow-up answer is conditioned on the context that precedes it, then the *order* in which prompts appear should influence the quality of a downstream simplified answer.

## Models and Topics

Five models are exercised through OpenRouter:

- Anthropic Claude Haiku 5.5
- Anthropic Claude Sonnet 5.5
- Anthropic Claude Opus 5.5 (also tested at an "xhigh" reasoning effort; all other runs use a "medium" effort)
- OpenAI GPT-6.2 astra
- The open-weight gpt-oss-120b, which exposes raw reasoning traces

Fifteen technical topics were selected from roughly thirty candidates through small pre-trial runs. The retained topics are: Kerberos authentication, Containers, DMARC, CRDTs, how Git stores history, BGP, floating-point numbers, TCP congestion control, database transactions with MVCC, virtual memory, Diffie-Hellman, Bitcoin proof-of-work, OAuth, the Fourier transform, and garbage collection. Topics were filtered to those likely to expose mistakes or omissions, with cryptography topics capped to avoid over-representation and at least one candidate (transformer attention) swapped out because the judging model could not evaluate it consistently.

## The Four Approaches

Each model produced an ELI5 in a target length of 130 to 170 words under four prompt strategies:

1. **Cold** — a fresh conversation whose only message is the ELI5 prompt.
2. **Expert first** — a deep technical (~600-word) explanation is requested first in the same session, followed in the next turn by the standard ELI5 prompt.
3. **Pasted expert** — the same expert explanation, written by the same model, is wrapped in `<reference>` tags inside a fresh conversation together with the ELI5 request as a single prompt.
4. **Write, then fix** — the cold ELI5 is produced, then the model is instructed to audit it against technical reality and correct mistakes.

## Judging Methodology

An evaluator model (Qwen) is used to grade each ELI5 along three axes: did the key ideas come through, did anything factually wrong appear, and would a non-expert understand it. Candidate topics whose grading would not be stable across repeated runs were excluded. None of the trial explanations were reused in the reported results. The author discloses that Claude Code assisted with experimental design, test code, and analysis.

## Reported Findings (as Described in the Source)

The article frames the takeaway as evidence that *context conditioning matters*: simply having a high-quality technical explanation earlier in the session — or pasted into the prompt — tends to produce a more accurate ELI5 than a cold single-turn ask. The write-then-fix strategy is presented as a way to surface and patch mistakes in an existing simplified answer. The cross-model comparison suggests these effects are not unique to any single provider but apply across both closed and open-weight systems under test.

## What This Article Is Not

The content contains no CVE identifier, no vendor advisory, no claimed misbehaviour of a product in the security sense, and no exploit chain or patch guidance. The references to specific model names (Claude Haiku 5.5, Sonnet 5.5, Opus 5.5, GPT-6.2 astra, gpt-oss-120b) appear only as experimental subjects and should not be read as affected-version disclosures.

## Why It Matters Outside Security

For practitioners who regularly use LLMs to onboard onto unfamiliar technical domains, the practical signal is that investment in a short expert primer — produced in-session or pasted as a reference — can improve the downstream simplified explanation in measurable ways. The write-then-fix pattern adds a low-cost correctness loop on top of a baseline answer without changing the user's overall workflow.


#LLM #PromptEngineering #ELI5 #AIResearch #ConversationalAI