# You, But Not You: A Basecamp Disclosure Where a Crafted Email Reply Appears to Be Written by the Person Opening It

![You, But Not You: A Basecamp Disclosure Where a Crafted Email Reply Appears to Be Written by the Person Opening It](you-but-not-you-a-basecamp-disclosure-where-a-crafted-email-repl-0c6c42.png)

## Executive summary

A bug bounty disclosure published through the Basecamp programme on HackerOne and submitted by the researcher known as **0fflin3** is titled, in full: *"A crafted message or email reply could act as the person opening it."* That single sentence is the entire substantive technical content available in the source material for this article. There is no report body, no proof-of-concept, no CWE classification, no CVE identifier, no CVSS vector, no affected version or build number, no fix date, and no vendor statement to work from.

What the title does say is specific enough to be interesting. It describes an **identity-attribution problem** rather than a memory-safety issue or an access-control break: a message, or a reply delivered by email, can be crafted so that the collaboration product renders it as though it had been authored by the very person reading it. Everything beyond that — the exact mechanism, the affected surface, the programme's severity rating, the bounty outcome — is not established by the available record and is treated below as inference, clearly labelled as such.

This is an analyst's reading of a thin public record, not a retelling of a fully documented research narrative. Where the story is missing, this article says so rather than filling the gap.

## What the public record actually contains

The source material for this writeup is a single aggregated feed entry on **Red Packet Security**, which points to a HackerOne disclosure made through the **Basecamp** programme at `https://hackerone.com/basecamp`.

The fields that are present:

- **Programme / vendor:** Basecamp (`https://hackerone.com/basecamp`)
- **Researcher handle:** 0fflin3
- **Report title:** "A crafted message or email reply could act as the person opening it"
- **Aggregator entry:** the Red Packet Security post carrying the disclosure

The fields that are absent — and their absence matters for how much weight this article can carry:

- The report body and any reproducer steps
- Any CWE classification or vulnerability taxonomy label
- Any CVE identifier or vendor advisory
- Any CVSS vector, or a severity rating assigned by the programme or by the researcher
- Affected product line, plan tier, version range, or fixed build
- Disclosure timeline, remediation confirmation, and bounty amount

One further caveat on the metadata: the aggregator timestamp associated with the item is **2026-12-31 19:01:02**, which is anomalous for a live disclosure and is most plausibly a placeholder or a feed-parsing artifact. The real publication date should be confirmed at the HackerOne source before the item is used in any timeline or prioritisation work.

## The recon and methodology dimension

A conventional bug bounty narrative would describe the recon that surfaced the target surface, the hypotheses the researcher formed, and the experiments that confirmed or killed them. None of that is present here, and reconstructing it would mean inventing it.

What can be said is structural. The title's phrasing — "a crafted message or email reply" — points at a surface that is reachable by an outsider who does not hold credentials on the target account: the inbound email path that collaboration products expose so that users can post into a project, board, or channel by replying to a notification. Testing that surface is a recognised recon pattern: enumerate the addresses the product will accept mail from, observe how the resulting artefact is rendered in the workspace, and vary the sender-controlled fields to see which of them survive into the rendered output. The disclosure title is consistent with exactly that style of experiment, but the source material does not describe it, and this article does not claim the researcher performed those specific steps.

## The discovery thought process, as far as it can be reconstructed

The thought process has to be inferred from a nine-word problem statement. Read literally, the title asserts a mismatch between **who a post appears to be from** and **who actually sent it** — and it anchors the effect on "the person opening it," which is a strong hint that the recipient's own context, rather than the sender's identity, is what ends up in the author field.

In a collaboration product, the author of an inbound item is normally expected to come from a server-side binding between the transport identity and a verified account. A researcher looking at this surface would ask a simple question: what decides the author of a post that arrived by email? If the answer is anything the sender controls — a display name in a `From` header, a `Reply-To` value, an in-body marker — or anything derived from the recipient's session or thread position, then the author field is attacker-influenced display data masquerading as an identity assertion.

That is the hypothesis the title supports. It is not confirmed. The underlying report could equally describe a threading or `In-Reply-To` parsing issue, a display-name spoofing problem in the web interface, or something else entirely that the title compresses into a single line. The mechanism is unknown; only the effect described by the title is on the record.

## Technical root cause: what the wording supports and what it does not

The safe reading is a **trust-boundary confusion in author attribution**. Sender-supplied metadata is untrusted input. Recipient-side context is not an identity. If either is used to populate the field that the interface presents as "who wrote this," the product converts untrusted data into an apparent statement of provenance.

What the title does **not** support, and what the available context gives no indication of:

- Remote code execution
- Authentication bypass that grants account access
- Cross-tenant or cross-workspace data exposure
- Privilege escalation

Any of those would be a materially different and more serious finding. Nothing in the source material suggests them, and the title's own framing — authorship of a rendered message — points away from them.

## Exploitation context and preconditions

Two preconditions follow from the title's structure, and both are inferences:

1. **Delivery.** The attacker must be able to get a crafted email or message into the target workspace. Depending on how the product's inbound addresses are constructed, this might require knowing a per-project or per-user secret address, or it might be as simple as sending mail to a known or guessable dropbox alias. The source does not state which. If the address is secret and per-project, the barrier is meaningful; if it is shared or guessable, the barrier is low.
2. **Interaction.** A victim must open or reply within the resulting thread. The title explicitly frames the effect around "the person opening it," so user interaction is central rather than incidental.

In the email-in scenario there is no indication that authentication against the victim's account is required — the attacker's leverage is the inbound mail path, not the victim's credentials. That reading cannot be verified from the available text.

There is **no evidence in the context** of exploitation in the wild, opportunistic scanning against the affected surface, or a public proof-of-concept. The finding should be treated as a reported and disclosed issue, not as an active threat.

## Impact

Within the inferred class, the impact lands on **integrity of the collaboration record**. Realistic consequences described at that level:

- **Corrupted audit trail.** A workspace that records authorship as a trust signal now contains entries whose apparent author is wrong, which complicates later review, dispute resolution, and any compliance process that leans on in-product attribution.
- **Intra-workspace social engineering.** A message that appears to have been written by the recipient — or that sits convincingly inside a trusted thread — is more likely to be acted on than an obviously external one. That is the practical value of the bug to an attacker.
- **Planted statements.** Text inserted this way can later be pointed at as the victim's own words or commitments.

There is no confidentiality or availability dimension indicated. The severity of the issue in practice depends entirely on how convincingly the spoofed authorship renders and how much trust a given customer places in in-product authorship — both of which are unknown from the public record.

## Disclosure and bounty outcome

The source material states that the report was submitted through the Basecamp programme and attributes it to researcher 0fflin3. It does not state the programme's severity rating, whether the report was triaged, whether it was resolved, whether a bounty was awarded or how much, or on what date any of this occurred.

HackerOne disclosures are frequently made public after remediation, and the existence of a public disclosure page is consistent with the report having gone through triage. That is an assumption about platform practice, **not** a fact established by the provided context, and it should not be reported as a confirmed fix.

## Severity note

The automated risk assessment attached to this item recorded `technical=0/100` and `severity=informational`, with the explicit reason "no vulnerability records linked — nothing to score." That zero reflects the **absence of a linked CVE or structured vulnerability record**, not an evaluation of the bug's real-world risk. The accompanying editorial score of 44/100 likewise measures newsworthiness, not exploitability.

Nothing here should be read as a vendor-assigned or researcher-assigned severity. This analysis assesses the issue as **low** on the available evidence — a plausible integrity and social-engineering primitive requiring attacker delivery plus victim interaction, with no code execution, no access-control break, and no observed threat activity — while flagging that the assessment rests on a title alone.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=you-but-not-you-a-basecamp-disclosure-where-a-crafted-email-repl-0c6c42)

#basecamp #author_spoofing #social_engineering #bug_bounty #hackerone #collaboration_security