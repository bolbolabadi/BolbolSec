# Sashiko and Gemini 4 Neon 2 Surface a Model-Supported Linux Kernel Deadlock

![Sashiko and Gemini 4 Neon 2 Surface a Model-Supported Linux Kernel Deadlock](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-243d01fe69-Gemini-4-Neon-2-Linux-kernel-deadlock.webp/Featuredimage)

## Executive summary

Sashiko, an open-source system for reviewing changes submitted to Linux kernel mailing lists, reportedly uncovered a potential deadlock in Intel CATPT during a blind pilot involving 14 kernel commits and Google’s unreleased `gemini-4-neon-2-high` model.

The finding is notable for two reasons. First, the affected commit was selected as a control with no known corrective commit linked through a `Fixes` tag; the researchers did not target it because they already suspected a concurrency defect. Second, Sashiko used a formal model written in TLA+ and checked by TLC, which explores possible orderings of events described by that model. The resulting CATPT hypothesis was reportedly still present in the mainline Linux v7.4-rc1 source tree.

The result demonstrates the potential value of combining an AI model with explicit behavioral modeling for concurrency review. It does not, however, demonstrate a confirmed kernel vulnerability. TLC validates the model it receives rather than the Linux kernel itself, and a separate code-level or runtime review is still required to establish that the modeled three-operation sequence occurs in the real implementation.

No CVE, affected distribution list, hardware inventory, corrective patch, remote trigger, or exploitation activity is identified in the available material. The practical security impact is therefore best assessed as informational and availability-focused: if the sequence is reachable, the expected consequence is a kernel-level hang rather than privilege escalation, data disclosure, or code execution.

## Research question

The central research question was whether Sashiko could combine an AI model with TLA+ and TLC to identify concurrency defects in Linux kernel patches that conventional review or earlier Sashiko analysis had missed.

This matters because concurrency bugs frequently depend on the interaction among several operations. Reviewing each function or lock operation in isolation can make a deadlock appear impossible even when a particular interleaving allows all participating operations to wait indefinitely. Formal modeling offers a way to state assumptions about blocking and ordering explicitly, while TLC can enumerate states under that model.

The CATPT result was not the pilot’s only output. Across 14 commits, the workflow recovered four known issues that earlier Sashiko reviews had missed and raised five additional concerns. The model also missed a known scheduler issue after checking 371,189 states because its blocking assumption was wrong. Together, these outcomes show both the usefulness and the limits of model-assisted kernel analysis.

## What the researchers reported

According to the Sashiko design document summarized by the source, the pilot reviewed 14 Linux kernel commits on December 28 using `gemini-4-neon-2-high`. The CATPT commit was one of four controls selected because it had no known follow-up fix linked by a `Fixes` tag.

The resulting concern involved Intel CATPT, part of the Linux ALSA System on Chip audio subsystem. Sashiko characterized it as a timing-dependent deadlock involving three operations. The three-way interaction was central to the finding: an isolated review of each operation would not necessarily reveal how they could block one another.

The project checked the concern against the mainline Linux v7.4-rc1 source and reported that it remained unfixed in that tree. The available account does not identify a corrective commit, a fixed release, affected processors, device IDs, Linux distributions, or a complete affected-version range.

### What was demonstrated

The evidence presented in the source supports several narrower claims:

- The workflow generated a concrete deadlock hypothesis for Intel CATPT without selecting the commit as a known-bad example.
- The hypothesis involved a timing-dependent interaction among three operations.
- TLC confirmed a suspicion in all 10 pilot cases that ended in a finding.
- The workflow recovered four previously missed known issues involving kernel memory walks, slab memory allocation, a BPF hash table, and SRCU.
- It raised five other concerns, including one matching a separate upstream io_uring fix; four of those concerns had not been individually verified against the latest upstream code.
- A scheduler case demonstrated a false negative: TLC checked 371,189 states but missed the known issue because the model encoded the wrong condition for when an operation could block.

These are reported results from a bounded pilot, not broad proof that the method finds all kernel concurrency defects.

### What was not demonstrated

The report does not establish several points often associated with a confirmed exploitable kernel vulnerability:

- It does not provide a CVE.
- It does not show that the deadlock is remotely reachable.
- It does not identify an attacker-controlled trigger.
- It does not establish whether ordinary userspace activity, particular audio operations, privileged actions, or specific hardware configurations are required.
- It does not demonstrate privilege escalation, elevated access, information disclosure, data corruption, or arbitrary code execution.
- It does not provide a runtime reproduction against the real kernel implementation.
- It does not establish a comprehensive affected-version or affected-distribution range.
- It does not identify an upstream fix.

The CATPT result is distinct from GhostLock, the separate Linux kernel issue associated with privilege escalation that the source explicitly distinguishes it from.

## Methodology

Sashiko is an open-source code-review system for changes sent to Linux kernel mailing lists. In the pilot, it paired an AI model with two formal-method components:

1. **TLA+** was used to describe software behavior, including assumptions about which operations may block and how they interact.
2. **TLC** checked possible event orderings within that TLA+ model.
3. **The reviewer** interpreted the checker output and assessed whether the modeled behavior warranted further investigation.

This division of labor is important. TLC does not inspect the Linux kernel directly. It explores a model supplied by the reviewer or AI-assisted workflow. A model may omit a relevant blocking condition, impose an incorrect one, or fail to represent the implementation accurately. Formal checking can therefore strengthen a hypothesis without independently proving that the real code is vulnerable.

The source notes that TLC confirmed suspicions in the cases that produced findings, but it did not make the discoveries independently. The reviewer remained responsible for evaluating and filtering the results. One control initially produced an incorrect result that the reviewer rejected.

The pilot was also designed to investigate attribution. The project still needed to rerun the same cases with the same model and instructions but without TLC, then compare the results with Sashiko v0.9.11. Until that comparison is complete, the available results cannot show whether the strongest contribution came from the Gemini model, the focused instructions, the act of writing the TLA+ model, TLC, or their combination.

## Evidence and performance data

The pilot reviewed 14 commits:

- 10 contained known issues that earlier Sashiko reviews had missed.
- Four of those known issues were recovered: kernel memory walks, slab memory allocation, a BPF hash table, and SRCU.
- Five additional concerns were raised; one matched a separate upstream io_uring fix, while four remained unverified against the latest upstream code.
- The remaining known-issue case, involving the kernel scheduler, produced a false negative after TLC examined 371,189 states because the model used the wrong assumption about when an operation could block.
- The CATPT deadlock emerged from a control commit rather than from the known-issue set.

Across 65 TLC calls, the reported checker timings were:

| Outcome | Reported TLC time | Additional detail |
|---|---:|---|
| Finding | 0.9–9 seconds | Applied to calls that ended in a finding |
| No finding | 15.3–86.1 seconds | Measured across attempts |
| Timeout | 30 seconds | Three calls reached the limit |

These measurements cover only the TLC checker, not the complete review workflow. They therefore should not be interpreted as end-to-end latency. Nor does a fast negative result establish safety: the scheduler false negative shows that an extensive state search can still miss a defect when the model itself encodes the wrong assumptions.

## The CATPT finding: impact and boundaries

A deadlock occurs when each participating operation waits for progress that another operation must provide. If the reported CATPT sequence is reproduced in the actual driver, an affected task could remain blocked indefinitely. Because the component is in the kernel audio subsystem, the plausible consequence is an availability problem such as a kernel thread or task hang, potentially requiring process or system recovery.

That consequence is an interpretation based on the nature of the defect, not a documented exploitation result. The source contains no live reproduction, production incident, attack trace, or evidence that attackers are exercising the path.

The affected surface is also insufficiently defined for a vulnerability record. The material identifies Intel CATPT and Linux v7.4-rc1, but it does not specify supported Intel processors, platform layouts, device IDs, audio configurations, or distribution kernels. It is therefore not possible to determine the exposed population from the available evidence.

## Limitations

The most important limitation is the gap between formal-model validation and implementation validation. A TLC-confirmed state sequence proves that the sequence is possible within the supplied model. It does not prove that the model faithfully represents every precondition, lock ordering, interrupt context, or hardware-dependent path in Intel CATPT.

Several additional constraints affect the findings:

- The pilot covered only 14 commits, including a small number of controls.
- Four newly raised concerns were not individually verified against the latest upstream code.
- The CATPT concern was not validated through a documented runtime reproduction.
- The scheduler false negative demonstrates sensitivity to modeling errors rather than simple coverage limitations.
- The ablation needed to isolate the contribution of the model and TLC was not complete.
- The available source does not provide raw prompts, TLA+ specifications, TLC configurations, complete logs, or independent reproduction artifacts.
- Runtime limits affected three TLC calls.
- The reported timing data does not represent the full review process.
- “No finding” cannot be treated as evidence that a patch is correct.

Accordingly, the research is best understood as a promising demonstration of hybrid AI-assisted formal analysis rather than a completed assessment of a Linux kernel vulnerability.

## Practical implications for defenders

For defenders and kernel maintainers, the immediate need is technical validation rather than emergency remediation based on an unconfirmed remote-exploitation claim. The relevant questions are whether the modeled sequence can occur in the actual implementation, which hardware and workloads exercise it, whether later upstream revisions already address it, and whether the condition can cause a system-wide denial of service.

Organizations operating Linux systems should not assume that the public review service’s optional new stage provides protection. The stage is disabled by default and enabled selectively, and upstream review automation does not constitute a runtime control for systems already deployed.

The wider defensive lesson is that AI-generated concurrency findings need traceable evidence: the triggering operation sequence, assumptions about blocking, mapping to concrete source lines, affected configurations, a reproduction method, and a confirmed remediation path. Without those elements, a model-checker result is best handled as a strong triage lead rather than a production security incident.

## Expert insight

The strongest insight from this work is not that an AI model independently discovered a Linux kernel bug. It is that structured behavioral representations can expose cross-operation failure modes that are difficult to see through local code inspection.

The pilot’s most instructive counterexample is the scheduler case. TLC explored 371,189 states and still missed the known defect because the model assumed the wrong blocking condition. This demonstrates that formal verification operates on the quality of its premises, not merely on the breadth of its search. The CATPT finding is therefore credible precisely because the workflow produced a specific, testable sequence and reviewers could compare it with real code—but not proven merely because TLC accepted the sequence.

Another important distinction is between discovery and confirmation. The reviewer rejected one incorrect control result, and TLC confirmed suspicions rather than originating discoveries. Human or expert review remained the component that connected model-generated behavioral descriptions to plausible kernel behavior. The most credible near-term role for this methodology is likely to be high-recall triage that directs maintainers toward suspicious interleavings, rather than autonomous patch acceptance.

For the broader research community, the work also illustrates why “checked N states” should not be used as a standalone reliability metric. A precise but inaccurate model can be less informative than a smaller search over a validated abstraction. Progress will depend on better links between TLA+ models and kernel implementation artifacts, richer ways to express blocking and interrupt behavior, and reproducible benchmarks that separate the contributions of the language model, prompting strategy, and model checker.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=sashiko-and-gemini-4-neon-2-surface-a-model-supported-linux-kern-0d26b2)

#LinuxKernel #IntelCATPT #ConcurrencyBug #FormalVerification #AIForSecurity #Sashiko