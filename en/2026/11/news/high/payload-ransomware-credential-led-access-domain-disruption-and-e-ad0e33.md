# Payload Ransomware: Credential-Led Access, Domain Disruption and ESXi Encryption

![Payload Ransomware: Credential-Led Access, Domain Disruption and ESXi Encryption](https://www.picussecurity.com/hubfs/picus-threat-research-preview-payload-ransomware-nov20.png)

## Executive summary

Payload surfaced on 17 February 2026 as a ransomware and data-extortion operation affecting Windows and Linux/ESXi environments. The supplied intelligence does not associate the campaign with exploitation of a known vulnerability. Instead, observed access begins with valid stolen domain credentials used against externally reachable remote services, shifting the defensive focus toward identity security, remote-access exposure and domain recovery.

The operation encrypts files with the `.payload` extension and reportedly creates a fresh Curve25519 key pair for every file. Its encryptors descend from the Babuk source code leaked in September 2021, but replace HC-128 with ChaCha20 and add recovery disruption, event-log clearing and ETW tampering. Some intrusions do not encrypt endpoints at all: attackers instead disrupt entire Windows domains through two malicious Group Policy Objects. This combination makes Payload broader than a conventional file-encryptor threat and gives incident-response teams multiple detection paths to validate.

## How Payload operates

Payload combines several stages that may independently disrupt an organization:

1. **Credential-based access:** Stolen domain credentials are used to access external remote services. The source does not identify the affected products, exposed ports or authentication protocols.
2. **Pre-encryption data theft:** Operators reportedly steal information before deploying the encryptor, then name victims on a dedicated leak site.
3. **Encryption and recovery disruption:** Files are encrypted, shadow copies are deleted, and backup and security services are terminated.
4. **Anti-forensic cleanup:** The Windows encryptor patches ETW-related functions, clears event-log channels and self-deletes by renaming a file through an NTFS alternate data stream to `:payload`.
5. **Extortion:** Each victim receives credentials for a separate Tor negotiation portal. The ransom note contains no cryptocurrency wallet address, so the available source does not establish how payment is requested or processed.

The Windows encryptor runs offline and has no command-and-control communication. This makes host telemetry especially important: network-only monitoring may not reveal the encryption phase.

## Encryption design and lineage

Payload's encryptors build on leaked Babuk source code. Shared components include service and process kill lists, the `curve25519-donna` implementation with its clamping logic, the constant `121665`, shadow-copy deletion commands and core directory and file exclusion behavior.

The operators made substantive changes:

| Capability | Babuk (2021) | Payload (2026) |
|---|---|---|
| Symmetric cipher | HC-128 | ChaCha20 |
| Key derivation | SHA-512 of the shared secret | Shared secret used directly |
| File footer | 104 bytes, plaintext, CRC32 | 56 bytes, RC4 encrypted, `payload\0` marker |
| Command-line format | Named arguments | 12 switches, mostly single letters |
| Mutex | A string taunting researcher Chuong Dong | `MakeAmericaGreatAgain` |
| Encrypted extension | `.babyk` | `.payload` |
| Ransom-note storage | Plaintext, patched by builder | RC4 encrypted and base64 encoded in `.rdata` |
| Large-file threshold | Tiers at 20 MB and 5 MB | Single threshold at 2 GB, with 20 percent encrypted |
| Self-deletion | Not present | NTFS ADS rename to `:payload` |
| ETW bypass | Not present | Four `ntdll` functions patched |
| Event-log wipe | Not present | Every channel enumerated and cleared |

Files below 2 GB are encrypted in full. Files above 2 GB reportedly receive 20 percent encryption. A newly generated Curve25519 key pair for each file makes generic decryption impractical and, according to the supplied assessment, leaves no recovery path without the operator's private key material.

This design increases the consequence of inadequate backups. It does not prove that every victim permanently loses all data: independent offline, immutable or separately administered backups may still provide recovery options. The important distinction is whether restoration can occur without relying on identities and systems compromised during the intrusion.

## Domain disruption without endpoint encryption

One of Payload's most consequential variants avoids deploying an endpoint encryptor. In some incidents, attackers disrupt an entire Windows domain through two malicious Group Policy Objects.

The source does not specify the GPO contents or quantify the resulting interruption. Nevertheless, the approach demonstrates that teams focused exclusively on `.payload` files and ransom notes could miss the operation. Defensive monitoring should treat suspicious GPO creation or modification as a high-consequence event, particularly when it occurs near abnormal domain authentication, remote-service access or mass endpoint changes.

Potential effects include forced policy propagation, administrative disruption and widespread configuration changes, but the exact impact requires incident-specific validation.

## Windows and Linux/ESXi behavior

The Windows encryptor targets Windows environments and uses NTFS-specific self-deletion through an alternate data stream. Its observable behaviors include:

- Shadow-copy deletion
- Termination of backup and security services
- Termination of relevant processes
- Recycle-bin emptying
- Patching of four `nndll` functions

More precisely, the supplied intelligence identifies the affected functions as being in `ntdll`; the apparent `nndll` spelling above should not be treated as a distinct identifier. The authoritative identifier is `ntdll`.

The Linux artifact is described as a 39 KB stripped ELF aimed at ESXi hosts. It links `libxml2` and parses `/etc/vmware/hostd/vmInventory.xml` with XPath to locate virtual-machine disk paths. This indicates that Linux/ESXi impact may center on virtualization infrastructure and guest disks rather than conventional Linux workstations. The excerpt does not provide the Linux command-line behavior, encryption scope or network indicators.

## Detection and response priorities

Payload's access model makes identity containment more urgent than emergency patching for a named CVE. There is no associated CVE ID in the supplied context, and no specific Windows, Linux, VMware ESXi or remote-service product version is listed.

Useful hunting signals include:

- Files ending in `.payload`
- Ransom notes named `RECOVER_payload.txt`, `RECOVERY-xx0001.txt` and `README-payload.txt`
- NTFS rename or alternate-data-stream activity involving `:payload`
- ETW tampering and four-function patching in `ntdll`
- Event-log channel enumeration and clearing
- Shadow-copy deletion
- Termination of backup or security services
- Recycle-bin emptying
- Suspicious GPO creation or modification
- Authentication to external remote services followed by GPO changes or ransomware execution

Detection logic should combine these behaviors with identity and administrative activity. A single file artifact may be insufficient, particularly in the GPO-focused variant.

## Recovery and validation considerations

A controlled simulation should cover at least the two principal paths: Windows endpoint encryption and domain-wide disruption through malicious Group Policy Objects. Environments operating ESXi should separately test virtualization-platform detection, guest-disk recovery and restoration from backups that do not inherit compromised domain trust.

The Picus Platform is identified as supporting simulations of Payload ransomware attacks for security-control validation. Simulation should validate both preventive controls and response actions, including identity revocation, GPO restoration, backup isolation and incident triage.

Data theft must be handled as a separate incident stream. Restoring encrypted systems does not remove the publication risk associated with information exfiltrated before encryption.

## Overall assessment

Payload is not presented as vulnerability-driven malware. Its significance comes from the combination of valid-account access, stolen domain trust, destructive encryption, anti-forensic behavior, service disruption and domain-control manipulation. The absence of CVE exploitation reduces its relevance to conventional vulnerability scoring, but it does not reduce defensive urgency. Security programs that depend mainly on patching and perimeter controls may be bypassed when attackers authenticate successfully with legitimate credentials.

The strongest priorities are therefore credential containment, remote-service restriction, GPO monitoring, host-based detection, protected backups and domain-level recovery testing.


#PayloadRansomware #Ransomware #Windows #ESXi #IdentitySecurity #CyberResilience