# Harvest-Now, Decrypt-Later: Why an Encrypted Breach Keeps Costing Years After the Incident Closes

![Harvest-Now, Decrypt-Later: Why an Encrypted Breach Keeps Costing Years After the Incident Closes](harvest-now-decrypt-later-why-an-encrypted-breach-keeps-costing--d70a8e.png)

## The breach closure is not the end of the exposure

When an incident response team restores the network, resets credentials and patches the entry point, the visible part of a breach tends to fade. The exfiltrated copy does not. Files that left the perimeter sit on attacker infrastructure, still encrypted under whatever public-key scheme protected them at the time. From the defender's point of view, the question is not whether the attacker can read the data today, but whether today's cryptography will outlast the period for which the data must remain confidential.

This is the framing behind the *harvest now, decrypt later* (HNDL) threat model. Adversaries, including nation-state-aligned groups, have reportedly been collecting encrypted traffic and stored data for years on the assumption that a future quantum computer will weaken the asymmetric primitives (RSA, ECC, DH) currently used to protect keys, signatures and key exchange. The stolen copy is the reason to start preparing now: encryption deployed in a future year cannot retroactively protect a copy stolen this year.

## What changes is the cryptographic foundation

The cryptographic community's response is the post-quantum cryptography (PQC) standardization effort at the National Institute of Standards and Technology, which finalized its first post-quantum standards in 2024. Those standards are built predominantly on structured-lattice problems and hash-based signature constructions — mathematical assumptions that, as currently understood, do not admit efficient quantum algorithms.

The HackerNoon piece describes a research effort from SaltGrain in collaboration with the NTT Research Cryptography and Information Security (CIS) Lab that applies that same family of lattice-based mathematics inside an attribute-based encryption (ABE) construction. Two design choices stand out:

1. **Rule-based access instead of recipient lists.** ABE replaces an enumerated set of recipients with a logical rule over attributes. The published example is a document encrypted so that only a principal holding both a Finance credential and a Manager credential can decrypt it. A copied file is therefore not made readable simply by leaving the network; the decrypting system or user must still satisfy the rule.
2. **Late-bound attribute labels.** The construction allows new attribute labels to be added after initial setup. This matters for organizations that expect acquisitions, reorganizations or new partner relationships: an access model that hardcodes every future role at setup time ages badly.

Reported performance figures from the source are narrow-scope: decryption measured between 5.6 and 33.5 milliseconds for access rules containing one to four attributes, on an Apple M4 Pro MacBook Pro, against a 256-bit AES key wrapped by the defined cryptographic operation. The source is explicit that these numbers are not product-level benchmarks and not end-to-end enterprise workflow figures. It also notes that, depending on design and configuration, keys and encrypted output can occupy several megabytes of storage.

## The exposure that ABE does not close

Even a well-engineered ABE + PQC layer leaves gaps the source is careful to call out:

- **Pre-migration ciphertext.** Anything encrypted before the new system is in place remains protected only by the old key establishment. The most valuable data on the threat model is whatever was already exfiltrated.
- **Post-decryption exfiltration.** ABE protects the ciphertext. Once an authorized employee, or an AI agent with legitimate credentials, decrypts a file, a different control set must govern the plaintext.
- **Credential issuance and revocation.** The source frames it bluntly: a strong lock does not help if the wrong person receives the right badge. Attribute provisioning, lifecycle and revocation become the practical attack surface.

## Practical prioritization: the lifespan of the data

The operational starting point the source recommends is not a bet on the quantum timeline but an inventory of the data, sorted by how long it must remain confidential. The article names payroll records, product plans, patient records, long-term business agreements and merger documents as examples whose confidentiality horizon differs materially.

From there, an organization can apply a simple prioritization:

- **Long horizon, weak today.** Trade secrets, clinical trial data, geopolitical reporting — anything with a multi-decade confidentiality window under current public-key protection is the leading edge for migration.
- **Mid horizon.** Customer contract archives, financial forecasts, designs with a multi-year relevance.
- **Short horizon.** Operational telemetry, transient logs, anything that loses sensitivity in months rather than years.

This prioritization can begin without predicting when a cryptographically relevant quantum computer will arrive. The piece draws a clean line: once a file is gone, the organization cannot call it back and encrypt it again.

## Open questions the source does not answer

Two technical claims would benefit from the underlying publication or NIST submission details and are not present in the material provided:

- The specific lattice-based algorithm or parameter set used in the SaltGrain / NTT Research CIS Lab construction.
- The concrete quantum-resistant security level claimed (for example, alignment to NIST PQC levels 1, 3 or 5).

Until those details are public, the construction's claim of quantum resistance rests on family-level reasoning, that is, on cryptography's general confidence in structured-lattice hardness assumptions, rather than on a verifiable parameter-by-parameter security proof.


#post_quantum_cryptography #harvest_now_decrypt_later #attribute_based_encryption #data_security #lattice_based_cryptography #quantum_computing