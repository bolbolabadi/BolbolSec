# Directly Responsible Agents: When Your Org Chart Becomes an Attack Surface

![Directly Responsible Agents: When Your Org Chart Becomes an Attack Surface](https://danielmiessler.com/images/directly-responsible-agents.webp)

## Executive summary

A first-person essay published on danielmiessler.com on 2026-12-26 introduces a management pattern the author calls a **Directly Responsible Agent (DRA)**. The idea borrows from Apple's **Directly Responsible Individual (DRI)** convention — the practice of attaching exactly one accountable name to any important piece of work, which the post also attributes to the **GitLab Handbook**. Under the DRA model, that single name belongs to an AI agent that permanently owns a slice of a business and answers for its results, while the human stays accountable for outcomes.

This is not vulnerability or incident intelligence. The material contains no CVE identifier, no vendor advisory, no product or version list, no threat actor, no indicators of compromise and no mitigation guidance. Nothing in it describes a flaw in any shipped system. What it does offer is a concrete, operational description of an agentic deployment pattern — and that makes it useful reading for security teams precisely because the architecture it sketches raises questions the post never addresses.

Any security commentary below is derived from the design as written. It is not a report of an observed weakness in the author's deployment or in any commercial product.

## What the DRA model actually proposes

The essay's core claim is structural rather than technical. Previously, the author handed an agent a task; the agent completed it and vanished, which meant an area like community only advanced when someone happened to ask about it. A DRA changes that by holding a permanent post.

The vocabulary is deliberately split into two levels:

- **Area** — a part of the business that never finishes, such as community, social, product surface or membership. The agent owns the area.
- **Campaign** — a bounded push inside an area, carrying a number that can be measured and a date by which it must happen. Campaigns come and go; the agent persists.

Responsibility is one-to-one. Every campaign has exactly one owning agent. Others may contribute, but there is a single name on the item, so one list can answer the question of who has what. The author is emphatic about the measurable number: an instruction like "grow the community" lets an agent stay busy indefinitely while reporting success, whereas a number paired with a date forces it to confront the gap on every wake cycle and decide what to do about it.

The post describes four such agents, all AI, each with a presented persona and name — Juno Vale (Community), Remy Laurent (Social), Tess Calder (Surface) and Cole Brandt (Human 3.0). Each is described as maintaining its own memory, its own sources and its own campaigns.

## The operating loop

All four wake roughly every fifteen minutes and repeat the same sequence: read the real numbers for their campaigns; review their previous plan, what has already been tried, and what the human rejected; check a shared forum for anything addressed to them; perform a unit of work if one is worth doing; and record what they learned and what comes next.

Two design details stand out. First, there is an **inter-agent forum** where the agents post findings and questions to one another. The author gives an early example: one agent noticed that two community members were struggling to use a product consistently outside of Claude, judged that the fix lay outside her area, and raised it on the forum with a suggestion for a future compatibility update instead of acting on it directly.

Second, **human rejections are written into agent memory**, along with the reasoning, on the assumption that future proposals will be conditioned on prior refusals and improve over time. The human is positioned as the accountable reviewer of finished decisions rather than as an approver of each action.

## Where the security questions land

Because there is no vulnerability to score, the only defensible analysis is of the architecture as described. The four items below are inferences about latent exposure — the questions a security reviewer would ask — not findings.

| Design element as described | Question the source leaves open |
|---|---|
| Shared forum where agents read and act on each other's posts | What authenticates a message on that channel, and what establishes provenance or validity before an agent treats a peer's post as instruction? |
| Persistent per-agent memory that includes human rejection rationales | How is that memory protected, reviewed, versioned or rolled back if it is corrupted or manipulated? |
| Work executed on a fifteen-minute timer without per-action approval | Which actions are bounded, which require sign-off before execution, and how is an erroneous or manipulated action halted? |
| Agents reading real business numbers and reporting across domains | How is access scoped, and who can see which metrics through the forum? |

The first item is the most consequential in principle. A shared space where autonomous agents consume one another's output is a lateral communication channel, and the classic concern for such a channel is instruction smuggling between agents — one agent's content being interpreted as another agent's command. Nothing in the source confirms that such controls exist, and nothing confirms they are absent. The same restraint applies to memory integrity and to the bounds on autonomous action: the post simply does not go into operational security.

## What the source does not say

It is worth being blunt about the gaps, because the temptation with agentic tooling is to read a design document as a threat model.

- **No affected products or versions.** The named entities are the author's own agent instances, not commercial offerings. Apple and GitLab appear only as the origin of the DRI management concept, not as affected parties.
- **No exploitation context.** There is no adversary, no vector, no observed activity and no vulnerability class identified by the author.
- **No mitigations.** Nothing in the material converts into a patch level, a hardening step or a detection rule.
- **No measurement.** The essay reports a working personal deployment in favourable terms only. It contains no testing, no security review and no failure data.

The publication date carried by the item, 2026-12-26, is reproduced as given and cannot be corroborated from the material. The piece is a first-person essay on business organisation and delegation, and should be read in that genre.

## Bottom line

The DRA concept is an interesting answer to a real coordination problem: agentic work that is nobody's job tends not to happen. Attaching a persistent owner with a measurable target and a deadline is a reasonable way to make autonomous delegation legible. But legibility for the business is not the same as control for security. The moment an agent has its own memory, its own data access, a timer and peers to talk to, it has acquired an identity, a data boundary, an execution path and a communication channel — four things that security programmes normally govern explicitly. Whether the author's deployment governs them is unknown, and this article does not claim otherwise.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=directly-responsible-agents-when-your-org-chart-becomes-an-attac-862161)

#AI_agents #agentic_AI #prompt_injection #AI_governance #security_architecture #least_privilege