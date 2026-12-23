# WSE2 Exfiltration Toolkit: Browser Credential Harvesting, RSA-OAEP Sealing and a Token-Gated Collector

![WSE2 Exfiltration Toolkit: Browser Credential Harvesting, RSA-OAEP Sealing and a Token-Gated Collector](wse2-exfiltration-toolkit-browser-credential-harvesting-rsa-oaep-56a781.png)

# WSE2 Exfiltration Toolkit: Browser Credential Harvesting, RSA-OAEP Sealing and a Token-Gated Collector

## What this entry actually is

The material under review is a single Sploitus aggregator entry, identifier `D4353FD8-DF13-5A8E-8CDE-5D213E989001`, timestamped 2026-12-21 20:19:24. It describes a multi-component toolkit for post-compromise data theft: extracting saved browser secrets, sealing them under hybrid encryption, shipping them to an attacker-controlled listener, and decrypting them on the operator side. There is no CVE, no vendor advisory, no patch reference and no affected-version data attached to it.

Two framing points matter before anything else. First, the entry title refers to a "C2 collector exploit," but nothing in the description describes exploitation of a command-and-control product or any memory-corruption or remote-code-execution primitive. The "collector" in the text is the toolkit's own Python HTTP listener that receives stolen data. The title should be treated as aggregator noise rather than as evidence of an exploit against a C2 platform. Second, this is not a vulnerability disclosure in any sense: the toolkit is used *after* access is obtained, not to obtain it. Defensive work around it is threat-informed hardening and detection engineering, not patching.

## Component reference

The description enumerates a repository containing five files in an `exfil` directory, of which four are named. Their roles and the constants the source attaches to them are as follows.

| Component | Role | Technical detail given |
|---|---|---|
| `sealtool.cs` | Key generation and payload sealing (.NET) | Generates a 3072-bit RSA key pair; emits the public key as a BCrypt blob and the private key in both blob and JSON form. The `Seal` function draws a random 32-byte AES key and a 12-byte nonce via `BCryptGenRandom`, encrypts plaintext with AES-GCM, wraps the AES key with RSA-OAEP under the operator public key, and writes a `WSE2` blob. |
| `chromium_dump.py` | Offline credential and cookie parser | Parses a custom binary archive format, loads AES decryption keys from a harvest file, opens SQLite databases carried inside the archive, and decrypts saved passwords and cookies for Chrome, Edge, Brave, Yandex, Vivaldi and Chromium. |
| `decrypt.py` | Operator-side decryption | Loads an RSA private key from a JSON file holding base64-encoded `n`, `e`, `d`, `p`, `q` parameters, unwraps the 32-byte AES key from a `WSE2` blob with RSA-OAEP, then AES-GCM-decrypts the payload. |
| `collector.py` | Receiving HTTP server | Listens on a configurable port with optional TLS, authenticates submissions via an `X-Exfil-Token` header, and writes uploads as `.wse` files under a `loot` directory organised by date and source IP. |

The source also mentions "utilities for parsing custom archive formats and decrypting collected data" as separate items, so the fifth file is unaccounted for in the provided text. That gap should not be filled by inference.

## The WSE2 envelope

The sealing routine follows a conventional hybrid-encryption envelope. The field order given in the description is:

```
magic header (WSE2)
wrapped key length
wrapped AES key   (RSA-OAEP under the operator public key)
nonce             (12 bytes)
authentication tag
ciphertext        (AES-GCM)
```

This is cryptographically ordinary in its primitives and, as described, sound: fresh per-call AES key, fresh nonce from a platform CSPRNG, authenticated encryption, and asymmetric wrapping so that only the holder of the RSA private key can recover plaintext. The source does not state which OAEP hash is used, and it does not state whether nonce uniqueness is enforced beyond per-call randomness — a single nonce reuse under a shared key would break GCM confidentiality and integrity guarantees. Those are open questions, not findings.

## Pipeline stages

The description implies a four-stage flow. Key material is generated first with `sealtool.cs`, producing a public key for sealing and a private key that stays with the operator. On the compromised host, the `Seal` routine encrypts whatever the operator supplies — the routine is generic, so it is not limited to credential data — and emits `WSE2` blobs. Those blobs travel over HTTP POST to `collector.py`, which optionally validates a token and persists them to disk. Finally, `decrypt.py` unwraps and decrypts on the operator side.

One technically important distinction: `chromium_dump.py` is an *offline parser*. It operates on SQLite databases already extracted into a custom archive, together with AES keys supplied in a harvest file. It is not a live browser-API abuser. The step that actually lifts the SQLite profile databases and the encryption keys off an endpoint is not described anywhere in the source, which makes it simultaneously the least-understood stage and the most defender-relevant one.

## Collector design and its weaknesses

The listener is deliberately bare-bones. Authentication through `X-Exfil-Token` is described as optional, and TLS is described as optional, which means a sloppy deployment could accept unauthenticated submissions or transmit over cleartext HTTP. Because the RSA private key never leaves the operator, the collector host cannot decrypt what it stores — a deliberate operational-security choice by the toolkit's author. The source describes no retry, queueing, or persistence behaviour beyond writing files to disk.

The exposed-listener weakness is a property of the attacker's infrastructure, not a victim-side exposure. It is nonetheless useful: it gives defenders a low-false-positive artefact to hunt for and a rough indicator of operator sophistication.

## Installation, configuration and command usage

The source material contains no installation steps, dependency list, command-line flags, argument syntax, configuration file examples, or deployment instructions. None are reproduced here, and any that were would be invented rather than observed. The only operational parameters the description establishes are the configurable listening port, the optional TLS setting, the optional `X-Exfil-Token` header check, the `loot` output directory, the `.wse` file extension, and the `WSE2` blob magic. The RSA private key JSON schema (`n`, `e`, `d`, `p`, `q`, base64-encoded) is the one data-format detail concrete enough to be actionable for analysis tooling.

## How it compares

Comparisons here can only be drawn against the behaviour the source itself describes, not against named third-party tools.

- **Versus plaintext or symmetric-only exfiltration:** the envelope design means captured network traffic yields nothing without the operator's private key. A responder holding packet captures, or even the collector's disk, cannot read what was taken.
- **Versus live browser-API credential theft:** the offline parser approach works on databases and key material pulled separately, which decouples collection from decryption and makes the toolkit depend on an extraction step the source never documents. That dependency is a chokepoint defenders can attack.
- **Versus a purpose-built implant:** the collector is minimal — optional auth, optional TLS, no described retry or queueing — and the whole pipeline requires the operator to move data to the collector manually or via separate tooling. This is a toolkit of parts, not an integrated framework.

## What the source does not establish

No delivery method, initial access technique, persistence mechanism, staging behaviour, operator identity, targeting pattern, or observed campaign is described. No hashes, samples, build numbers, platform requirements or browser version ranges are given. Windows is implied only indirectly, through the use of `BCryptGenRandom` and BCrypt blob key export in the .NET component. Any claim about which browser releases remain susceptible to the underlying key-recovery step cannot be made, because that step is absent from the description. Confidence in the internals is therefore moderate: the text appears to derive from repository documentation, with no independent corroboration.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=wse2-exfiltration-toolkit-browser-credential-harvesting-rsa-oaep-56a781)

#WSE2 #Data_Exfiltration #Browser_Credential_Theft #Post_Exploitation #Malware_Analysis #Threat_Intelligence