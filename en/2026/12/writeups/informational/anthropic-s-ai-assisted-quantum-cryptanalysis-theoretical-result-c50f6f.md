# Anthropic's AI-Assisted Quantum Cryptanalysis: Theoretical Result, No Practical Threat to ML-KEM and ML-DSA

![Anthropic's AI-Assisted Quantum Cryptanalysis: Theoretical Result, No Practical Threat to ML-KEM and ML-DSA](http://cms.therecord.media/uploads/Screenshot_2026_12_01_at_11_24_06_63935185ef.png)

## Background

In December 2026, Anthropic published a coordinated set of four research papers stemming from an internal discovery process in which an internal research version of its Claude model identified new theoretical methods that a future quantum computer might use against two standardized post-quantum cryptographic algorithms: **ML-KEM** (Module-Lattice-Based Key-Encapsulation Mechanism) and **ML-DSA** (Module-Lattice-Based Digital Signature Algorithm). One paper describes the new attack pathways, while the other three present supporting mathematical results that strengthen confidence in the security of lattice-based cryptography overall.

The disclosure was preceded by roughly two weeks of speculation on social media, including false claims that **RSA encryption** had been broken. Cryptographer Nadim Kobeissi publicly referenced a "very significant" result while clarifying it did not concern RSA, which helped set expectations before the actual papers appeared.

## What the Result Actually Says

The work targets the **structured-lattice** constructions used by ML-KEM and ML-DSA, both of which are NIST-standardized post-quantum primitives that rely on the assumed hardness of module-learning-with-errors (M-LWE) and module-short integer solution (M-SIS) style problems. Anthropic's contribution is a proposed attack pathway that exploits additional structure in these specific lattice constructions rather than treating a generic worst-case lattice problem.

The critical quantitative observation comes from the Cryptography Incident Review Group (CIRG), an ad hoc expert panel convened to evaluate the result prior to publication. CIRG classified the proposed quantum attack as **"galactic"** — a term of art in computer science for algorithms whose theoretical complexity advantage is offset by an operation count so large that practical execution is implausible. Even when aimed at the lowest security parameter sets of the affected standards, the attack would require more than **2^1000 operations**, a figure that dwarfs the number of atoms in the observable universe and would still dwarf it if every one of those atoms itself contained an entire universe.

CIRG's separate findings, drawn from the other three Anthropic papers, are reassuring for the broader lattice ecosystem: they describe no new ways for conventional (classical) computers to break widely used lattice-based cryptography, and they identify no quantum improvement against encryption built on simpler, less structured lattices.

## Why the Standards Remain Unbroken

Cryptographers maintain an infamously low bar for declaring a cryptographic standard defeated — usually a meaningful reduction in the work factor required to recover a secret key. By that bar, ML-KEM and ML-DSA remain unbroken. Three independent conditions must all be true before the disclosed result has any operational relevance, and today none of them are met:

1. **A cryptographically relevant quantum computer (CRQC)** capable of running the relevant quantum subroutines at scale does not exist and is not expected in the foreseeable future.
2. **Refinements to the attack** would need to bring the operation count from above 2^1000 down into a feasible range; CIRG warns that researchers will likely find ways to make the attack more efficient, but provides no indication that such refinements will cross the practical threshold.
3. **Deprecation of hybrid constructions** pairing post-quantum primitives with classical algorithms would be required; today's deployments overwhelmingly use such hybrids specifically because they preserve classical security even if a quantum attack improves.

## Deployment Context

Although the result is purely theoretical, the affected standards are already deeply embedded in production infrastructure. Cloudflare's published measurement indicates that approximately **70% of browser traffic reaching its network** is currently protected by ML-KEM, typically paired with a classical key-exchange algorithm (commonly X25519) that retains security against today's computers. The standard is intended to protect sensitive information for decades, which is precisely why even theoretical efficiencies attract attention from the cryptographic community.

## Mitigations and Recommendations

Because no software defect, version range, or vendor advisory accompanies this disclosure, the recommendations are strategic rather than tactical:

- **Continue the planned transition to post-quantum cryptography.** Both CIRG and the United Kingdom's National Cyber Security Centre (NCSC) reiterated this as the primary objective. An NCSC spokesperson stated that "the primary goal for the management of cryptography should be to design and execute a plan for migration to post-quantum cryptography."
- **Use the highest security parameter level** that deployed systems can support. Higher parameter levels raise the operation cost any future quantum attack must overcome, widening the safety margin against any efficiency improvements that future research (including AI-assisted methods) might produce.
- **Hybridize schemes built on different mathematical foundations.** Pairing lattice-based primitives with classical algorithms such as X25519, ECDH, or RSA-based exchanges ensures that a future break in one family does not single-handedly compromise the system.
- **Prioritize long-lived secrets in migration planning.** Traffic captured today could still be sensitive when (and if) a CRQC eventually materializes, so data with longer secrecy lifetimes warrants earlier coverage.
- **Track ongoing research output** on lattice cryptanalysis, including any follow-on work building on Anthropic's structured-lattice observation, so that parameter and scheme choices can be revisited if efficiency improvements accumulate.

## Bottom Line

This disclosure is a research signal inside an ongoing post-quantum migration program, not an incident requiring immediate defensive action. The proposed attack is theoretical, classified as galactic in cost, and confirmed by independent expert review as offering no practical path against current deployments. Organizations already executing crypto-agility plans should continue them; those still in early planning should treat this as further reinforcement of the urgency of post-quantum migration rather than as a specific vulnerability to patch.


#post_quantum_cryptography #ML_KEM #ML_DSA #quantum_cryptanalysis #crypto_agility #lattice_cryptography