# Let’s Encrypt Prepares MTC Certificates as Chrome Plans ECDSA P-256 Distrust

![Let’s Encrypt Prepares MTC Certificates as Chrome Plans ECDSA P-256 Distrust](let-s-encrypt-prepares-mtc-certificates-as-chrome-plans-ecdsa-p--153b44.png)

## A coordinated shift in browser-trusted cryptography

Let’s Encrypt has outlined two linked changes that could reshape certificate deployment ahead of 2027: the introduction of Merkle Tree Certificate (MTC) offerings based on ML-DSA and a recommendation to move away from P-256 defaults.

The certificate authority reportedly plans to issue its first MTC certificates in February 2027. MTC is intended to support post-quantum signatures while introducing a different certificate-validation model from the conventional chain approach. Let’s Encrypt is building the required issuance software and infrastructure and intends to use ML-DSA for the digital signatures.

The date remains a target rather than a firm service commitment. Browser vendors, operating-system vendors, the CA/Browser Forum, and root-program participants must coordinate their support before MTC certificates can be trusted and deployed consistently across client platforms.

Cloudflare is separately planning to begin issuing MTC certificates in January or February 2027, but the source indicates that its timetable has the same dependency on broad ecosystem coordination.

## Chrome’s planned ECDSA P-256 distrust creates a separate migration deadline

Google reportedly plans for Chrome to stop trusting ECDSA P-256 roots and intermediates on March 15, 2027. Leaf certificates issued through those chains would also lose trust, creating browser warnings or connection failures for affected sites.

Let’s Encrypt’s existing ECDSA hierarchy is not expected to be affected by that policy. Its root and intermediate certificates use 384-bit ECDSA keys, while its leaf certificates have been available with both 256-bit and 384-bit key sizes. Because the signing intermediate uses P-384 rather than P-256, Let’s Encrypt says its certificates remain outside the direct scope of the planned Chrome change.

That distinction limits immediate exposure for Let’s Encrypt users, but it does not remove the need for inventory work. Sites using P-256 chains issued by other certificate authorities face the clearest deadline, and heterogeneous environments may include servers, appliances, or legacy endpoints with different chain requirements.

## Recommended key-strength changes

Despite the lack of direct impact, Let’s Encrypt recommends changing default certificate-request behavior:

- Use P-384 rather than P-256 for ECDSA leaf certificates.
- Prefer RSA3072 or RSA4096 rather than RSA2048 for RSA certificates.

The certificate authority is also considering an upgrade to its own RSA intermediate, which currently uses a 2048-bit key. Potential replacements include 3072-bit and 4096-bit keys, but no final decision or implementation schedule has been announced. Its RSA root already uses a 4096-bit key.

Larger RSA keys can add some computational and handshake overhead. The source characterizes this effect as modest, but organizations should still validate performance in high-volume or latency-sensitive deployments before broad rotation.

## MTC deployment remains an ecosystem project

The significance of MTC issuance extends beyond the immediate P-256 policy transition. Long-lived encrypted traffic faces the well-known “harvest now, decrypt later” concern: an adversary may collect encrypted data now and attempt to decrypt it after sufficiently capable quantum computing becomes available. Post-quantum signatures are one component of a broader response to that risk.

A certificate is only useful when clients trust its public key and can validate its certificate structure. That makes browser, operating-system, and root-program coordination central to MTC adoption. The announced issuance windows should therefore be treated as milestones that may move as the ecosystem converges on implementation and compatibility requirements.

## Operational significance

This announcement is informational rather than a vulnerability disclosure. There is no linked exploit, attacker capability, or evidence of active abuse. The practical risk is operational: an affected website that leaves a P-256 chain in place could present an untrusted certificate in Chrome after March 15, 2027, disrupting access and potentially damaging customer transactions.

The transition also illustrates why cryptographic agility matters. Certificate algorithms, key sizes, trust stores, and client behavior can change even without a conventional software flaw. Organizations that depend on ECDSA P-256 chains, RSA2048 defaults, embedded TLS stacks, or long-lived sensitive sessions need a current inventory rather than assumptions based on their primary certificate authority.

The source does not identify a corresponding Chrome version, and it does not provide equivalent implementation details for every browser or operating system. The March 15, 2027 date should therefore be tracked against subsequent official client and policy announcements.


#LetsEncrypt #PostQuantumCryptography #ML-DSA #ECDSA #CertificateManagement #CryptographicAgility