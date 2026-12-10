# Anthropic’s Theoretical Cryptography Research Sparks RSA-2048 False Alarm

![Anthropic’s Theoretical Cryptography Research Sparks RSA-2048 False Alarm](anthropic-s-theoretical-cryptography-research-sparks-rsa-2048-fa-2eafe7.png)

## Executive summary

Anthropic has faced criticism after the company published four theoretical cryptography papers generated with unreleased Claude models. Before the papers appeared, social-media speculation claimed that Anthropic had cracked RSA-2048, potentially undermining authentication, communications, and other systems that depend on that algorithm.

The research does not support those claims. It concerns lattice-based mathematical problems associated with post-quantum standards, including ML-KEM (Kyber) and ML-DSA. Anthropic said one paper presents a theoretically more efficient approach for some of these problems, but only at key sizes much larger than those used in practice. At real-world key sizes, the method remains dramatically slower than existing techniques.

CIRG assessed the computational resources required to turn the theoretical result into an attack against current cryptographic standards as "galactic." No product flaw, vulnerable version, practical exploit, compromised key, or cryptographic bypass was disclosed. The principal impact was therefore operational and reputational: rumors prompted unnecessary preparations for a crisis that did not exist.

## What Anthropic disclosed

The four papers were based on work conducted with unreleased Claude models. They focus on mathematical problems connected to post-quantum cryptographic standards intended to withstand attacks from future quantum computers.

One paper describes a theoretical algorithm that can solve some of the underlying mathematical problems more efficiently than previously known methods. That result is important within lattice cryptanalysis, but it has a sharply limited practical scope:

- The apparent advantage applies only to key sizes substantially larger than those deployed.
- For real-world key sizes, Anthropic said the method is dramatically slower than existing methods.
- An improvement in solving a mathematical problem does not automatically translate into an efficient attack against a complete standardized protocol.
- The paper does not establish a break of RSA-2048.

Anthropic shared the findings with independent cryptographers on November 16 and with the US government before the public release. The company then stated that the work had no pressing consequences for current security systems.

## The RSA-2048 panic

The confusion began after the newly formed Cryptography Incident Review Group (CIRG) launched a website and indicated that a statement was forthcoming. A group of 21 prominent cryptographers established CIRG to review cryptanalytic advances and advise on disclosure, communication, and cryptographic resilience.

That announcement coincided with days of speculation that a frontier AI model had broken RSA-2048. Some posts claimed insider knowledge, and prominent figures amplified the narrative. Discussions reportedly included emergency infrastructure changes, communications exercises, and preparations for widespread disruption.

Germany’s Federal Office for Information Security (BSI) also said its cryptography experts were reviewing the unsubstantiated RSA claims. Although this was a reasonable due-diligence response, it helped demonstrate how quickly the rumor acquired institutional attention.

The criticism centered on the absence of an immediate public correction while the claims were spreading. Anthropic and CIRG did not publish a statement dispelling the RSA-2048 rumors before releasing the papers. Individual cryptographers, including MIT cryptography professor Vinod Vaikuntanathan, attempted to temper the speculation.

## Practical security impact

No technical compromise is described in the source material. There is no indication of:

- Recovered RSA private keys.
- Forged signatures or certificates.
- Decrypted communications.
- Authentication bypasses.
- Vulnerable cryptographic library code.
- A practical attack against deployed ML-KEM (Kyber) or ML-DSA parameters.
- A public proof of concept capable of attacking operational systems.

The main harm was the cost and disruption associated with a false alarm. Organizations and public institutions could have incurred unnecessary expenses while evaluating hypothetical emergency migrations. Premature infrastructure changes can also create availability and configuration risks of their own.

The episode also illustrates why theoretical research, an algorithmic advance, and a practical cryptographic break should be reported as distinct events. Confusing those categories can amplify fear more effectively than technical evidence warrants.

## Exploitation and threat context

No credible exploitation path is present. The theoretical work does not make RSA-2048 vulnerable, and the improved lattice-math method remains impractical at current key sizes. CIRG’s resource assessment places an attack on existing standards even farther out of reach than previously known attacks.

The use of unreleased Claude models makes the research notable, but it does not mean that an AI system autonomously cracked production cryptography. The relevant question is not whether AI assisted mathematical research; it is whether the resulting method can recover keys or undermine implementations within realistically available resources. According to the supplied assessment, it cannot.

The broader concern remains future quantum computing. CIRG recommended continuing the transition to post-quantum cryptography because postponing it would prolong reliance on current cryptographic systems that are more exposed to future quantum attacks. That recommendation concerns long-term migration, not an immediate response to the reported papers.

## Affected products and versions

No affected product or version is identified. The source contains no CVE, vulnerable release, affected cryptographic library, or exploitable configuration. RSA-2048 was the subject of an unsubstantiated claim, while ML-KEM (Kyber) and ML-DSA were the standards discussed in the underlying research. Their practical security was not shown to have been compromised.


#Anthropic #Claude #LatticeCryptography #RSASecurity #PostQuantumCryptography #Cryptography