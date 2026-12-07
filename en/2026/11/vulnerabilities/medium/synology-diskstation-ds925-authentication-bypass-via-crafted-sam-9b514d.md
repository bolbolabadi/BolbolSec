# Synology DiskStation DS925+ Authentication Bypass via Crafted SAML Response Header (CVE-2025-15716)

![Synology DiskStation DS925+ Authentication Bypass via Crafted SAML Response Header CVE-2025-15716](synology-diskstation-ds925-authentication-bypass-via-crafted-sam-9b514d.png)

## What happened

Synology DiskStation DS925+ is affected by an authentication-bypass flaw in its single sign-on implementation, tracked as **CVE-2025-15716** and published by the Zero Day Initiative as **ZDI-26-1116** (internal reference ZDI-CAN-28454). The public advisory was released on November 24th, 2026, after the vulnerability was reported to the vendor on November 18, 2025.

The researchers credited are Le Trong Phuc (chanze@VRC) and Cao Ngoc Quy (Chino Kafuu), who demonstrated the issue at Pwn2Own.

## Where the flaw lives

The bug sits in the handling of the `Issuer` parameter supplied to the `SYNO::SSO::SSOSAMLClient::VerifySamlResponse` endpoint. A crafted authentication header containing manipulated issuer data can cause the request to be accepted as authenticated, even though the caller never presented proper credentials.

That distinction matters. This is not an unauthenticated drive-by attack: the advisory explicitly states that authentication is required to exploit it, and that the existing authentication mechanism can be bypassed. The mechanism intended to *validate* an assertion from an identity provider can therefore be talked into accepting an assertion it should have rejected.

## The scoring in practical terms

ZDI assigned a CVSS 8.0 with the vector `AV:A/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`.

| Metric | Meaning for defenders |
|---|---|
| `AV:A` | Attack is network-adjacent — the attacker needs a foothold on the same network segment as the NAS |
| `AC:L` | No special conditions or timing tricks are needed |
| `PR:L` | Some existing authentication privilege or account access is required |
| `UI:N` | No interaction from another user is required |
| `S:U` | Scope is unchanged |
| `C:H / I:H / A:H` | High confidentiality, integrity and availability impact |

The high impact triad reflects the nature of the target: a DiskStation typically fronts shared file storage, backups, and administrative services. Once the authentication boundary is removed, what an attacker reaches depends on what the compromised session or account was already entitled to reach.

## What is not known

The available material leaves several questions open, and it is worth being explicit about them rather than filling the gaps with inference.

- **No vulnerable version range.** The advisory names the affected product as DiskStation DS925+ but does not state which DSM or firmware builds are vulnerable, and the vendor advisory is the authority on the fixed build.
- **No privilege ceiling.** The material does not describe which actions are possible after the bypass, whether access is limited to specific DSM services, or whether administrative rights are obtainable. A bypass that only restores low-privilege access and one that yields full DSM administration are very different outcomes.
- **No request format or proof of concept.** Exact header construction, required conditions and any exploit code are not part of the published record supplied here, so the successful-request conditions cannot be described independently.
- **No confirmed model spread.** Only DS925+ is named. Extending the finding to DS923+, DS1821+ or other Synology lines without vendor confirmation would be speculation.
- **No evidence of active exploitation.** The disclosure describes a research demonstration; the material contains no campaign telemetry.

## Exploitation context

Exploitation begins with a foothold: network adjacency plus some level of authenticated access, consistent with `PR:L`. A stolen or compromised user credential — or a low-value service account on the same segment — is a plausible starting position, after which the crafted header upgrades that access past the SSO validation step without user interaction.

The attack path is therefore plausibly attractive where NAS devices are reachable from broad internal segments, guest or contractor wireless, or other tenants' networks that share a broadcast domain with the storage array. In such layouts the `AV:A` rating understates real exposure, because "adjacent" is an administrative topology choice rather than a technical barrier.

## Remediation status

Synology has issued an update to correct the vulnerability, with details published in the vendor advisory **Synology_SA_25_14**:

https://www.synology.com/en-global/security/advisory/Synology_SA_25_14

That advisory is the authoritative source for which firmware build closes the issue; no specific fixed version number can be named from the material available here. Until the update is installed, restricting management and SSO interfaces to trusted network segments and reducing unnecessary authenticated access serve as compensating controls rather than a fix for the flaw itself.

## Deployment considerations

Applying the update is the direct remedy, but the surrounding configuration determines how much the flaw would have mattered. SSO endpoints on a DiskStation are typically exposed to identity providers and internal clients, which is what makes network segmentation of the management and authentication interfaces meaningful in the first place. Where SSO is enabled and the device is reachable from broad internal addressing, the difference between a patched and unpatched host is the difference between a validated assertion and an assertion the server is willing to accept regardless.


#Synology #DiskStation_DS925+ #CVE-2025-15716 #Authentication_Bypass #SAML #ZDI