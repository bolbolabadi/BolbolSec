# Quantum-Safe Migration Turns Cryptographic Inventory into a Strategic Security Control

![Quantum-Safe Migration Turns Cryptographic Inventory into a Strategic Security Control](https://securityboulevard.com/wp-content/uploads/2026/12/sfd16-a-quantum-of-solace-with-fortinet-1600x900-1-1024x576.jpg)

## The transition is already an operational problem

Quantum-safe cryptography is commonly framed as a distant deadline. For organizations responsible for enterprise networks, VPNs, certificates, and long-lived sensitive data, it is already a migration and governance challenge.

The central concern is the *harvest now, decrypt later* model. Adversaries may collect encrypted traffic while it remains protected by classical cryptography, retain it, and attempt to decrypt it later when cryptanalytic capability improves. Data with extended confidentiality requirements—including medical records, source code, credentials, intellectual property, and strategic communications—may therefore warrant attention even though no immediate compromise is occurring.

The source cites Fortinet estimates that classical cryptography has a 15% probability of being broken by 2026 and approximately 75% by 2030. It also identifies US government targets of 2030 for quantum-safe key exchange and 2031 for digital signatures. These are planning assumptions and policy horizons, not evidence that the cited algorithms have already been broken.

## Visibility comes before algorithm selection

Choosing a post-quantum algorithm is only one part of a migration. The more difficult task is finding every certificate, protocol, key-exchange mechanism, signature algorithm, legacy appliance, embedded device, and hard-coded trust dependency that may require change.

FortiNDR Cloud is described as building that inventory by observing cryptographic negotiation without decrypting application content. Two endpoints disclose the algorithms they intend to use during a handshake, allowing the service to classify TLS and SSH sessions as quantum-safe or classical. It can also flag weak ciphers, identify servers that do not support post-quantum key exchange when offered, and provide visibility down to individual IP addresses.

That approach addresses a common weakness in cryptographic transformation projects: incomplete asset discovery. A policy can appear effective because the visible portion of the estate complies, while unmanaged certificates, forgotten appliances, or embedded systems remain outside the control boundary.

FortiManager extends the concept across the FortiGate fleet by maintaining a crypto inventory and monitoring configuration drift. The source illustrates the value of drift detection with an ML-KEM-only mandate: if an administrator re-enables a classical fallback after a VPN outage, the change can be detected before it creates a silent downgrade path.

FortiAnalyzer adds another verification layer by reporting TLS 1.3 source-and-destination pairs that are not using post-quantum algorithms. This can help security teams reconcile application-owner claims with observed network behavior, although the source does not specify deployment prerequisites or supported versions.

## IPsec exposes both performance and interoperability risks



IPsec VPN is a prominent migration surface because it sits at a widely used enterprise connectivity boundary. Fortinet combines classical Diffie-Hellman with ML-KEM in a hybrid key exchange. According to the cited presentation, ML-KEM-768 offered the strongest balance of security and speed in Fortinet's testing, while FrodoKEM and BIKE took about three times as long to establish tunnels.

That comparison is specific to Fortinet's testing and should not be treated as a universal benchmark. It nevertheless illustrates why algorithm selection must include operational performance rather than cryptographic status alone. Large SD-WAN estates may experience visible disruption when hundreds of branches reconnect and must repeat the more expensive handshake.

Authentication presents a different bottleneck. The source reports that ML-DSA certificate authentication reduced performance by approximately half compared with ECDSA on the same hardware. Fortinet's NP7 ASIC can offload traffic after key exchange completes, and a demonstration reportedly sustained more than 2,000 tunnels using ML-DSA authentication. The supplied context does not provide the testing methodology, so these results should not be generalized to every platform, certificate size, or workload.

Interoperability remains equally important. The source notes that Fortinet tests against strongSwan and does not fall back to classical cryptography when post-quantum operation is explicitly configured. It does not identify all tested versions or establish compatibility with every external IPsec implementation. A migration that fails during negotiation can still cause an outage even when the selected algorithms are sound.

## Configuration control is the near-term control point

The most concrete risk in the source is not a product vulnerability but migration-induced misconfiguration. An environment can intend to require post-quantum protection while unintentionally retaining a classical fallback. Other failure modes include incompatible peers, unexpectedly long tunnel establishment, certificate-validation problems, and application teams that believe they have enabled quantum-safe algorithms without matching the behavior visible on the network.

Inventory therefore needs to be continuous rather than a one-time project. It should cover network endpoints, applications, certificates, protocol versions, key-exchange methods, signature schemes, embedded systems, legacy infrastructure, and trust anchors. Configuration baselines should then be enforced, monitored, and tested against rollback attempts.

For data that must remain confidential for many years, organizations may also need to reassess whether currently stored ciphertext is adequate against future cryptanalytic advances. The source does not propose a specific evaluation method, but it clearly places long-retention data within the scope of the migration problem.

## What this announcement does—and does not—establish

No CVE, affected product version, exploit code, attack traffic, or confirmed misuse of a Fortinet implementation appears in the supplied material. The products discussed are primarily intended to provide discovery, monitoring, policy enforcement, and reporting around cryptographic adoption. Their appearance in this migration discussion does not make them vulnerable products.

The appropriate severity is therefore informational. The long-term confidentiality concern is credible within the source's stated threat horizon, while the immediate operational exposure comes from poor inventory, silent downgrade behavior, incompatible deployments, and performance-related disruption. The announcement is best understood as evidence that quantum-safe migration is becoming a product-management discipline, not as disclosure of a currently exploitable flaw.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=quantum-safe-migration-turns-cryptographic-inventory-into-a-stra-4cedfd)

#Fortinet #PostQuantumCryptography #QuantumSafeMigration #IPSEC #CryptographicInventory #Cybersecurity