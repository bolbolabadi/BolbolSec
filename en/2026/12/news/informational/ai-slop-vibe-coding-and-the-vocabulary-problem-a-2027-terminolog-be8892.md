# AI Slop, Vibe Coding, and the Vocabulary Problem: A 2027 Terminology Post That Isn't Threat Intelligence

![AI Slop, Vibe Coding, and the Vocabulary Problem: A 2027 Terminology Post That Isn't Threat Intelligence](https://danielmiessler.com/images/two-ai-rules-for-2027.webp)

## Executive summary

On 2026-12-26, danielmiessler.com published a brief blog post titled *Two AI Rules for 2027*. It is a terminology argument, not a security advisory. The post asks readers to separate two ideas that are frequently conflated: the **quality** of AI-generated output and the **engineering ownership** behind AI-assisted work.

The first rule holds that AI involvement alone does not make something "AI Slop" — slop is a quality judgment, so poor AI output qualifies while high-quality AI output is just content. The second rule holds that "Vibe Coding" should not mean "built with AI"; it should mean the creator did not spend time designing and engineering the result, does not understand how or why it works, and invested little effort. The author then notes that a further term is missing for the opposite case: substantial human effort invested, with AI used to carry out the implementation.

There is no vulnerability content here. The post names no product, version range, component, protocol, attack vector or exploitation status, and references no CVE. Any attempt to score it technically would be invention rather than analysis. The appropriate handling is **informational**: potentially useful as context for how practitioners describe AI-assisted development, and of no use to detection engineering, patch management or incident response.

## What the source actually says

The post is short and consists of two definitional claims plus one request.

- **Quality over mechanism.** The author argues that AI-generated material should be judged by whether it is good, not by the fact that a model was involved. Under this framing, "slop" is a label for low quality only; good AI-assisted output is simply content.
- **Ownership, not tooling.** "Vibe Coding" is redefined away from tool choice. In the author's usage it describes a creator who did not invest in designing or engineering the artifact, and who has no working understanding of why it functions. Using AI is not the defining characteristic.
- **A missing word.** The author observes that English currently lacks a concise term for the case where someone puts extraordinary effort into a project and then has AI build it — the constructive counterpart to vibe coding.

A closing disclosure states that the author wrote the post while an AI assistant supplied the title, subtitle, bold emphasis, link, formatting and header image. The piece also references the author's "AI Influence Level (AIL)" concept and links to several related essays by title. That is the whole of the substantive content.

## Why this is not vulnerability intelligence

Technical assessment requires a minimum set of facts: an identifier, an affected product or component, a version range, a mechanism of failure, preconditions for exploitation, and some indication of real-world status. None of these are present.

Specifically, the post contains:

- no CVE ID or other vulnerability identifier;
- no vendor, product, component or protocol name in a security context;
- no affected or fixed version information;
- no description of a software defect, misconfiguration, supply-chain compromise or operational incident;
- no proof-of-concept, exploitation status or threat-actor reference;
- no indicators of compromise, advisory or patch reference, and no disclosure timeline.

Without those elements, questions of exploitability, exposed surface, blast radius and mitigation cannot be answered from this context at all. The only URL in scope is the post itself: https://danielmiessler.com/blog/two-ai-rules-for-2027

## The one tangential thread, stated carefully

The concept the author calls vibe coding — code shipped by someone who did not design it, does not understand why it works, and did not invest much engineering effort — is a sociological observation about how software gets produced. It is not a security finding.

The post makes no claim about defect rates, vulnerability density, license contamination or supply-chain exposure in AI-assisted code, and it presents no data that could support such a claim. The terminology may prove useful as a shared label in future conversations about engineering rigor, but it should not be read as evidence of any security condition. Likewise, the AIL concept referenced in the post is described by the author as a way of characterising how much AI contributed to an output, not as a risk-scoring model for software.

## Reconciling with the supplied scoring

The accompanying risk assessment records a technical score of 0/100, an editorial score of 46/100 and a severity of informational, with the stated reason "no vulnerability records linked — nothing to score." That reading is correct, with one nuance worth preserving: the technical zero means *not applicable*, not *proven harmless*. Nothing was assessed because nothing technical was submitted.

The editorial score reflects the item's relevance and quality as intelligence rather than any security property. Informational severity is the right classification — the piece may be worth keeping as background on how the industry is naming things, but it maps to no asset, no patch cycle and no detection opportunity.

## Handling

This item belongs in low-priority open-source commentary. Against a vulnerability or threat-intelligence collection requirement, it should be filtered at triage rather than escalated: there is no affected system to inventory, no fix to schedule and no observable behaviour to detect. Where the requirement instead covers discourse around AI-assisted software development — for instance, to inform policy wording, code-review standards or internal conventions for labelling AI involvement — the item has modest value, and the definitional distinction it draws is the takeaway. No mitigation guidance follows from it, and no defensive action is warranted on the basis of this source alone.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ai-slop-vibe-coding-and-the-vocabulary-problem-a-2027-terminolog-be8892)

#ai_slop #vibe_coding #ai_assisted_development #software_engineering #tech_culture