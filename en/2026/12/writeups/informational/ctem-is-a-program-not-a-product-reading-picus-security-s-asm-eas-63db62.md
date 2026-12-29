# CTEM Is a Program, Not a Product: Reading Picus Security's ASM/EASM/CAASM Taxonomy With a Skeptical Eye

![CTEM Is a Program, Not a Product: Reading Picus Security's ASM/EASM/CAASM Taxonomy With a Skeptical Eye](https://www.picussecurity.com/hubfs/enes-blog-automation-blog-images/ctem-vs-caasm-easm-and-asm-how-discovery-tools-feed-the-program-featured.png)

## Executive summary

Picus Security has published a comparison of four terms that security teams routinely conflate: Continuous Threat Exposure Management (CTEM), Attack Surface Management (ASM), External Attack Surface Management (EASM) and Cyber Asset Attack Surface Management (CAASM). Its thesis is structural rather than technical. CTEM, described in the source as a five-stage program introduced by Gartner in 2022 — scoping, discovery, prioritization, validation and mobilization — is the whole cycle. ASM, EASM and CAASM are discovery instruments that feed the second stage. They tell you which assets and exposures exist; they do not, on their own, establish whether an attacker can actually exploit any of them against the controls you have deployed.

It is important to be precise about what this source is, because the distinction governs how much weight the rest of this article can carry. **It is not original security research.** There is no experiment, no dataset, no measurement study, no reverse engineering and no vulnerability disclosure anywhere in the supplied text. No CVE identifier appears. No product version is named as affected. No exploit, proof-of-concept or attack chain is described. The publication is an educational vendor blog post comparing management frameworks.

That does not make it useless. It makes it a source of *claims to be evaluated*, not findings to be reported. What follows separates the two.

## The research question the source is actually asking

Stripped of marketing framing, the Picus piece poses a design question that many exposure-management programs answer badly:

> When does an exposure stop being an exposure?

The article's answer is that the answer depends on which of the four things you are running. ASM, EASM and CAASM are positioned as inventory and enumeration capabilities with differing vantage points and blind spots. CTEM is positioned as the governing loop that decides what to do with what those tools produce. Everything else in the source — the comparison table, the "choose it when" guidance, the discussion of overlap — follows from that single distinction.

## The comparison, as the source constructs it

The article organises the four concepts along seven axes. Presented as the source presents them:

| Axis | ASM | EASM | CAASM | CTEM |
|---|---|---|---|---|
| What it is | Practice of finding and monitoring exposed assets; EASM and CAASM are tool types within it | Tool finding internet-facing assets from the outside, as an attacker would | Tool merging asset records from tools already deployed | Five-stage program that finds, validates and fixes exposures |
| What it finds | Internal and external assets plus known exposures | Domains, IPs, certificates, exposed services, cloud storage, including unregistered assets | Assets recorded in EDR, CMDB, Active Directory and cloud platforms, with owners and controls | Exploitable exposures within agreed scope, and controls that fail to stop an attack |
| What it misses | Whether controls actually stop an attack on those assets | Internal assets; post-compromise behaviour | Assets no connected tool has recorded; whether a deployed control works | Assets outside the current cycle's scope |
| What you get | Monitored inventory of the attack surface | List of exposed assets to assign to an owner | One inventory exposing gaps such as missing agent or missing owner | Validated exposures with owner, evidence and a decision: patch, mitigate, monitor or accept |
| Role in CTEM | Supplies assets and exposures to discovery | Adds unknown assets to discovery, internet exposure to prioritization | Adds inventory to discovery, criticality to prioritization, owners to mobilization | Runs all five stages, including validation |
| Choose it when | You need one view of internal and external assets | You cannot list your internet-facing assets | Your tools disagree on how many assets you have | You have more findings than you can fix and cannot tell which are exploitable |

The taxonomy is coherent, and the "choose it when" column is the most practically useful part of it: it turns an abstract maturity debate into a diagnostic. If your problem is that you cannot enumerate what faces the internet, EASM is the entry point. If your problem is that your CMDB, your EDR console and Active Directory disagree about how many servers you own, CAASM is the entry point. If your problem is that you have thousands of findings and no way to rank them, none of the discovery tools solve it — that is the validation gap CTEM is meant to close.

## The three claimed differences between ASM and CTEM

The source isolates three axes on which ASM and CTEM diverge. These are assertions about process design, not empirical results, and should be read as such:

1. **Scope.** ASM attempts to cover everything it can discover. A CTEM cycle, in the source's description, covers a scope negotiated with the business — crown jewels, or a single critical application together with the servers, data and identities supporting it.
2. **Validation.** ASM reports that an exposure exists and often attaches a risk score. CTEM, as characterised here, tests whether an attack actually succeeds against that asset with your controls in place.
3. **Closure condition.** In ASM, an exposure generally leaves the list when a rescan no longer finds it. In CTEM, a finding is closed only when revalidation confirms the fix or the mitigation works.

The third is the sharpest and the most portable. It is also the one most easily verified against a real program, which makes it the useful takeaway even for teams that never adopt the CTEM label.

## Where the source concedes its own taxonomy blurs

The article does not claim clean separation. It notes that Gartner's description of the EASM market includes risk scoring, ticketing and verification that a fix was made — capabilities the source elsewhere assigns to CTEM's later stages. An ASM or EASM product can therefore support parts of the CTEM loop without being a CTEM program.

This concession matters more than the vendor framing around it. It means the four-way split is a **conceptual map, not a market segmentation**, and that feature overlap between categories is expected. Buyers evaluating tooling on the basis of the table alone risk assuming capabilities are exclusive to one category when the source itself says they are not.

## Methodology, evidence and data — or the absence of them

This is where a Research-category treatment has to be blunt.

- **Methodology:** none stated. The article is a conceptual synthesis. There is no described sampling frame, no scanning methodology, no ground truth, no control group, no reproduction package.
- **Evidence:** the evidence offered is definitional and taxonomic — a table of categories and a set of stakeholder questions. No counts, rates, benchmarks, false-positive ratios, time-to-remediation figures or comparative tool evaluations appear in the supplied text.
- **Data:** none. No datasets, no telemetry, no measurements of asset-discovery coverage or validation accuracy.

The consequence is that nothing in the source can be used to support a quantitative claim — for example, that CTEM reduces exploitable exposure by any particular margin, or that EASM discovers some proportion of unknown assets. The source does not make such claims either, and it should not be read as implicitly making them.

## Limitations

Beyond the absence of empirical content, several limitations constrain how far this source can be pushed:

- **It is a vendor publication.** Picus Security sells security validation tooling, which sits adjacent to the validation stage the article elevates. That does not make the taxonomy wrong, but it does mean the framing aligns with the publisher's commercial position, and readers should weight accordingly.
- **The supplied excerpt is truncated.** The text cuts off mid-sentence during the ASM-versus-CTEM comparison. Conclusions about the full argument cannot be drawn from a partial excerpt.
- **Referenced third-party material is absent.** The article invokes Gartner's EASM market description and the 2022 origin of CTEM. Neither the Gartner material nor any primary documentation is present in the supplied context, so no independent verification of those attributions is possible here.
- **Publication metadata looks anomalous.** The recorded timestamp is 2026-12-28, which is inconsistent with the content's evident character. This should be treated as a metadata artefact pending verification; it does not affect the substance of the analysis.

## Practical implications for defenders

What can legitimately be drawn from this, clearly labelled as interpretation rather than as demonstrated result:

**The closure criterion is the transferable idea.** Whatever tooling a team runs, the question "did the rescan stop finding it, or did we prove it is fixed?" separates a genuine remediation record from a scanner artefact. Many findings disappear from dashboards because a scanner lost visibility — credential rotation, agent loss, network change — not because anything was fixed. The source's framing names that failure mode explicitly.

**Inventory disagreement is a signal, not just a nuisance.** The article's framing of CAASM as a reconciliation layer suggests a diagnostic use the source only implies: assets present in the CMDB or Active Directory but absent from endpoint detection tooling represent a control-coverage gap, not a data-quality chore. This is interpretation, but it follows directly from the source's stated outputs for CAASM.

**Validation is not the same as scoring.** Risk scores from discovery tools encode exposure presence and often asset criticality. They do not encode whether a specific control configuration blocks the specific attack. Treating a score as a validation verdict is a category error the source is explicitly arguing against.

**Scope negotiation is a governance act.** The claim that a CTEM cycle works on an agreed scope rather than the whole discovered surface implies that the hardest part of exposure management is political, not technical — someone has to say what matters. That framing is the source's; the observation that it matches how constrained remediation capacity actually behaves is interpretation.

## What was demonstrated versus what is interpretation

| Claim | Status |
|---|---|
| CTEM is a five-stage program; ASM/EASM/CAASM primarily feed discovery | Source's taxonomy — attributed to Gartner, not independently verified here |
| ASM findings usually close on rescan absence; CTEM findings close on revalidation | Source's assertion; not empirically tested in the supplied material |
| Gartner's EASM market description includes scoring, ticketing and fix verification | Source's assertion; the Gartner material is not in context |
| Tool categories overlap in practice | Source's concession; consistent with the rest of its argument |
| Missing-asset reconciliation reveals control gaps | Interpretation derived from the source's CAASM description |
| Closure criteria, not tool labels, are the real differentiator | Interpretation |
| Any quantitative benefit of CTEM adoption | **Not supported by anything in the source** |

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=ctem-is-a-program-not-a-product-reading-picus-security-s-asm-eas-63db62)

#CTEM #Attack_Surface_Management #EASM #CAASM #Exposure_Management #Vulnerability_Management