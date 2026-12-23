# Alleged Murder-for-Hire Plot Tied to ShinyHunters Lands in Rotterdam Court — and It Is Not a Vulnerability Story

![Alleged Murder-for-Hire Plot Tied to ShinyHunters Lands in Rotterdam Court — and It Is Not a Vulnerability Story](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiCMXVPKY25uI2p5ASZTF2LrYI758sOKRWycLs3Y5ziHfkmINKDhCRk4eKkX2kg2GGr-p7odZMPXNYIuS4M4tUJa6OMTvGHDjY9q2OZDQOrUygJgPPcZBfJQOic22VP2VCnsovn16C_-gM2taUvup_hqvsFECWGpzZb7O7uAerMza5qGVAYcDeLAthsAXI/s1600/hackersss.jpg)

## Executive summary

A criminal proceeding in the Netherlands has produced an unusually stark example of where cybercrime investigations can lead: allegations of planned physical violence against the people who study the attackers. At the first public hearing in Rotterdam, Dutch prosecutors named two alleged targets for the first time — **Austin Larsen**, described as a threat intelligence specialist who worked at **Google** until the month of publication and who had investigated the ShinyHunters data-theft group, and **Adel E.**, described in court as a former ShinyHunters member from France currently detained there.

The accused is **Pepijn van der Stap**, 24, characterized in reporting as a convicted hacker. Prosecutors say he offered payment for the killings and passed on information about the targets; the intermediary he allegedly approached was referred to as "Alex," and **WIRED** is credited with first reporting Larsen's name. Van der Stap denies the allegations, and his lawyer told the court the exchange was a nonsensical conversation kept alive to draw the other party out, part of an effort to identify someone he believed belonged to ShinyHunters. Van der Stap has described the instructions as "not seriously intended," a remark translated from Dutch reporting by **RTL Nieuws**.

There is no software flaw, misconfiguration, protocol weakness, or exploit chain anywhere in this material. No product, vendor, version range, or deployment model is implicated. The only organizations named are Google, as a former employer of one alleged target, and Dutch prosecutorial and police authorities — neither is described as suffering a security compromise here. This is threat-actor and personnel-security news, and should be filed accordingly.

## What is actually alleged

The prosecution's account, as relayed in reporting, rests on three elements: an offer of payment, the sharing of details about the intended targets, and the involvement of an intermediary identified only as "Alex." Nothing in the material indicates whether any funds changed hands, what evidentiary basis underpins the charges beyond the communications themselves, or how the intermediary is characterized by investigators.

Procedural timeline as reported:

- **15 September** — van der Stap is detained by Dutch police.
- **29 September** — the arrest is publicized, describing a 24-year-old Amsterdam man suspected of a ShinyHunters role and of inciting two murders, without naming him.
- **December** — the first public hearing in Rotterdam, where the two alleged targets are named for the first time.

## Why this does not fit a vulnerability template

Analysts under time pressure tend to reach for familiar scaffolding when a story mentions a well-known criminal group. That instinct misfires here. There is no attack vector in the conventional sense, no CVSS-relevant surface, no vulnerable component, and no version boundary. Nothing in the material creates exposure for any organization, and no patch, configuration change, detection rule, or indicator of compromise follows from it.

The exploitation context is social and criminal rather than technical: an alleged attempt to commission physical violence, reportedly involving payment offers and the disclosure of personal details about the intended targets to a third party. Mapping that onto a vulnerability record would produce a misleading artifact — a fabricated CVE-shaped object attached to a court case.

## Second-order implications, stated precisely

The defensible takeaways are narrow, and it is worth keeping them narrow rather than inflating them:

**Retaliation risk for investigators.** The account depicts researchers who publicly attribute or investigate ShinyHunters as potential targets of retaliation. That is a personnel-protection consideration for threat intelligence and investigations teams — a matter of existing personal-security and doxxing-response practice — not a product control gap.

**Internal pressure inside the group.** One alleged target is described as a former member, and the accused reportedly sought to identify a person he believed to be a member. This is consistent with a group under internal strain. The material does not establish any effect on ShinyHunters' operations, capability, or tempo, and no such inference should be drawn from it.

**Convergence of online crime and offline coercion.** The story illustrates that convergence, but supplies no evidence of a broader campaign, no victim organizations, and no technical indicators.

## Sourcing caveats

Two constraints should temper any reading of this item:

1. **Effectively one source.** Both supplied items are the same underlying article — The Hacker News original and a Vulners syndication of THN content. Independent corroboration is absent from the material.
2. **Untested allegations.** The suspect denies the charges; his counsel offers an alternative explanation for the communications; and the prosecution's case, as described, hinges on communications and an intermediary about whom little is public. Court proceedings have not concluded.

## What remains unknown

The outcome of the Rotterdam proceedings; the identity, role, and reliability of "Alex"; whether any funds were transferred; the current status of Adel E. in French detention; and any connection between these allegations and ShinyHunters' operational activity. The context does not address any of these questions, and no conclusion should be inferred from silence.

## Assessment

Severity for defenders: **informational**. Technical risk is not identifiable from the provided context. The item carries editorial and threat-landscape value — it documents an alleged escalation from data theft into violent retaliation and hints at pressure dynamics inside a prominent cybercrime group — but it has no vulnerability record, no affected surface, and no remediation content.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=alleged-murder-for-hire-plot-tied-to-shinyhunters-lands-in-rotte-f51a52)

#ShinyHunters #threat_intelligence #cybercrime #insider_threat #law_enforcement #researcher_safety