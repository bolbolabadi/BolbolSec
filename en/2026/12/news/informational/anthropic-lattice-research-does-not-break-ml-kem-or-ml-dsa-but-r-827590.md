# Anthropic Lattice Research Does Not Break ML-KEM or ML-DSA, but Reinforces the Case for Crypto Agility

![Anthropic Lattice Research Does Not Break ML-KEM or ML-DSA, but Reinforces the Case for Crypto Agility](anthropic-lattice-research-does-not-break-ml-kem-or-ml-dsa-but-r-827590.png)

## Rumors Meet a More Measured Assessment

Reports that Anthropic researchers might have found a way to defeat existing asymmetric encryption or NIST post-quantum cryptography algorithms triggered immediate concern across the security community. The initial discussion centered on a Cryptography Incident Review Group (CIRG) announcement warning of a significant cryptography incident and speculation that AI had produced a breakthrough capable of breaking established protections.

Subsequent reporting provided essential context. Anthropic released what it described as a set of theoretical papers on lattice cryptography, and CIRG assessed the underlying research. According to CIRG, the work presents a new method for solving certain lattice problems more efficiently. It does not constitute a current threat to the NIST-backed ML-KEM and ML-DSA algorithms, which are based on structured lattice problems.

The assessment therefore draws a clear distinction between a meaningful cryptanalytic development and an immediately exploitable vulnerability. No working attack against deployed systems was identified, and the reported method remains computationally expensive.

## Why Organizations Should Not Pause Their PQC Transition

CIRG recommended that organizations continue moving toward post-quantum cryptography rather than using the research as a reason to delay. Its reasoning is straightforward: the new result falls far short of compromising current NIST standards, while postponing migration would extend reliance on legacy systems that may require fewer quantum resources to break.

The recommendation also reflects a broader lesson in cryptographic risk management. Organizations often underestimate the time needed to inventory cryptographic assets, test replacement algorithms, update protocols, manage certificates, revise application dependencies, and coordinate changes across external parties. A research result that does not change the immediate threat does not remove the existing need to prepare for cryptographically relevant quantum computers.

CIRG advised researchers to continue evaluating whether the technique, or related methods, could eventually challenge the security assumptions behind current standards. It also urged NIST to prioritize diversity among PQC algorithm designs so that the ecosystem is not dependent on a small number of mathematical approaches.

## AI-Assisted Cryptanalysis Changes the Pace of Research

Shahar Tal, head of agentic security innovation at Check Point Software Technologies, characterized the Anthropic result as a genuine scientific milestone and evidence that AI is contributing original work to difficult mathematical problems. At the same time, the practical limitations remain substantial: the attack is too long to run with current capabilities, and no exploitable weakness has been found.

The important signal is the direction of travel. Cryptographic problems once regarded as stable are being reconsidered at greater speed, potentially with assistance from automated optimization. Future results may affect the assumptions behind widely used systems even if the present research cannot compromise them operationally.

A separate paper published on November 23 reportedly examined how AI-assisted optimization could improve the efficiency of a theoretical quantum attack on RSA-2048. The available information does not establish that RSA-2048 has been broken or quantify the reduction in required quantum resources. It nevertheless illustrates a broader concern: AI could shorten the path from theoretical cryptanalysis to attacks that require fewer resources than previously expected.

## The Strategic Priority: Crypto Agility

Chris Hickman, CSO of Keyfactor, emphasized crypto agility as the most practical way to prepare for uncertain future developments. That approach begins with knowing where cryptography is used throughout the enterprise, identifying accumulated cryptographic debt, and establishing a tested method for replacing algorithms without disrupting business operations.

Crypto agility turns an unknown future into a manageable operational capability. It reduces dependence on any single mathematical foundation and makes it possible to respond when a standard weakens, implementation flaws appear, or migration requirements change. CIRG supported this direction by recommending hybrid schemes that combine cryptographic approaches based on different mathematical foundations, as well as agile designs in which individual algorithms can be replaced quickly.

For long-lived secrets, the planning horizon may extend well beyond an ordinary technology refresh cycle. Secure communications, identity systems, software signing, document protection, and archival data can all involve public-key cryptography whose confidentiality depends on decisions made today. The exact migration priority for each system will vary according to data lifetime, regulatory obligations, threat models, and operational constraints.

## What the Finding Does Not Establish

The research should not be interpreted as proof that NIST post-quantum standards have failed. CIRG expressly found no current threat to ML-KEM and ML-DSA. The source also identifies no affected products, software versions, protocol implementations, or cryptographic libraries, and it describes no exploit chain, proof of concept, malicious tooling, or compromised deployment.

The practical computational cost of the new lattice attack also prevents it from being used against production systems at present. Its value is as an indicator of accelerating research progress and as input to long-term architecture and migration decisions rather than as an emergency patch requirement.

That distinction is important for defenders. Treating every cryptanalytic paper as an active incident can create noise, divert resources, and encourage premature changes. At the same time, treating theoretical research as irrelevant until it is directly exploitable can leave organizations without the inventories, test environments, and migration plans needed when risk becomes concrete.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=anthropic-lattice-research-does-not-break-ml-kem-or-ml-dsa-but-r-827590)

#PostQuantumCryptography #CryptographicAgility #AIAssistedCryptanalysis #LatticeCryptography #QuantumSecurity