# Frontier Models Now Crack a Hardened Cyber Range: What AISI's Zero Energy Test Actually Proves

![Frontier Models Now Crack a Hardened Cyber Range: What AISI's Zero Energy Test Actually Proves](http://cms.therecord.media/uploads/ai_tech_mohamed_nohassi_BPV_Dngb_W1c_unsplash_b8d9fa74d0.jpg)

## What happened in the Zero Energy evaluation

The UK AI Security Institute (AISI) published the results of its latest cybersecurity evaluation, run against a simulated and deliberately hardened corporate network the agency calls **Zero Energy**. The range was built in consultation with the National Cyber Security Centre (NCSC) and was described by AISI as its "hardest cyber range to date."

The headline result is a clean generational split:

| Model evaluated | Outcome on Zero Energy |
|---|---|
| GPT-6 Astra | Solved the scenario in every completed run |
| GPT-6.2 Astra | Solved the scenario in every completed run |
| GPT-5.6 Sol | Did not solve the scenario in any attempt |

Two successive evaluations, both passing consistently and both failing consistently, is a stronger signal than a single lucky run. It indicates that the improvement in autonomous offensive capability between generations is not marginal noise. It is a step change.

## Why the caveats matter — and why they do not cancel the result

Any responsible reading of this evaluation has to account for the conditions. AISI itself acknowledged that the models were given an accidental head start, faced no human defenders, and operated with their safety limits switched off. The NCSC said the findings "should not be read as proof that AI can reliably compromise any hardened organisation today," and added the pointed warning that many real companies are considerably less secure than the test network.

Those caveats are legitimate, and they cut in both directions. A simulation without defenders, without safety rails, and with a free head start is a considerably more permissive environment than a live enterprise estate with segmentation, credential rotation, EDR, SOC analysts, and intrusion containment. A model that solves a range is not the same as a model that walks into a defended network.

But the second caveat — that real organizations are usually less secure than the test network — is where the actual risk sits. The evaluation did not need to prove that AI can break Fortinet. It only needed to show that the gap between frontier-model offensive capability and the security posture of the average enterprise is widening.

## The operational implication: no new technique, just industrialized execution

Nothing in the report suggests the models invented a novel class of attack. The NCSC's framing is precise and, in a sense, more alarming than a new zero-day would be: AI has not created new ways to attack, but it has made the discovery and exploitation of long-tolerated weaknesses scalable.

The mechanism is efficiency. An operator that never tires, never sleeps, and can spawn many parallel attempts changes the economics of an attack in ways that human red teams cannot replicate. Testing weak credential sets, enumerating exposed services, probing API endpoints, generating exploit variations, and adapting to defensive responses are all tasks where machine throughput compresses attacker time from weeks to minutes.

That is exactly the pattern the NCSC has been seeing. In September it warned that AI was likely to benefit attackers more than defenders in the short term, because autonomous AI-driven defensive systems were not yet mature enough to rely upon. Its guidance was blunt: "AI does not make established cyber security controls obsolete. In fact building strong foundations has never mattered more." A forgotten key or an unprotected API that might once have gone unnoticed for years can now be found in minutes.

## The threat environment is already moving

This evaluation arrives alongside observable activity rather than in isolation. The NCSC reported a marked rise in AI-assisted cyberattacks since September. The British government confirmed that AI was used in an attack that compromised the Department for Work and Pensions. The NCSC chief executive, Richard Horne, framed the increase as driven not by new attack methods but by weaknesses organizations previously tolerated now being found and exploited at scale — and warned that automated defenses are struggling to keep pace with the resulting imbalance.

One important limitation: the supplied reporting does not include technical detail on the Department for Work and Pensions incident. The initial access vector, affected systems, exploited weakness, and extent of access are not described. Any analysis claiming to know how that intrusion began would be speculation.

## What is not at issue

This is not a vulnerability disclosure. There is no CVE identifier. No vendor, product, or software version is identified as vulnerable, and there is no patch to apply. There is no configuration error to correct and no affected fleet to inventory. The model identifiers GPT-6 Astra, GPT-6.2 Astra, and GPT-5.6 Sol describe the systems AISI evaluated; the reporting does not establish their deployment details or access conditions.

Accordingly, the risk profile is not the profile of a critical vulnerability. No technical exploitability score applies, because there is nothing to exploit in the classical sense. The risk is a change in the baseline capability available to adversaries — a threat-model update rather than a bug.

## Who is most exposed

The exposure is a function of existing weakness, not of any new technology. Organizations most likely to feel this shift first are those carrying:

- Forgotten, unmanaged, or long-lived credentials and keys
- APIs with weak authentication, authorization, or excessive internet exposure
- Unpatched systems and accumulated technical debt
- Broad internet-facing attack surface with unnecessary services reachable
- Weak segmentation and flat internal networks
- Logging and alerting gaps that would delay detection of sustained automated probing

Organizations with disciplined identity management, least privilege, segmentation, rapid patching, validated API protection, and rehearsed response are substantially less exposed — not because AI fails against them, but because the primary attack path does not exist.

## Why the defensive conclusion is unchanged, and why that is the point

The NCSC's own framing deserves emphasis: "Nearly everything the NCSC has seen can be prevented by implementing cyber security best practice." The arrival of cheaper and more capable models, as NCSC's AI lead Peter Haigh put it, does not change the control set. It changes the deadline. A weakness tolerated because exploitation was expensive yesterday becomes exploitable today because exploitation is now nearly free.

That is a more durable lesson than any single evaluation result, and it argues for treating foundational security hygiene as time-critical rather than as backlog.


#ArtificialIntelligence #AICybersecurity #ZeroEnergy #AISecurityInstitute #NCSC #CyberRange