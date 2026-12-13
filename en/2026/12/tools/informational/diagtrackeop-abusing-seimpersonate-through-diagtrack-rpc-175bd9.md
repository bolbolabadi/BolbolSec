# DiagTrackEoP: Abusing SeImpersonate Through DiagTrack RPC

![DiagTrackEoP: Abusing SeImpersonate Through DiagTrack RPC](diagtrackeop-abusing-seimpersonate-through-diagtrack-rpc-175bd9.png)

## Overview

DiagTrackEoP is a Windows privilege-escalation proof of concept that demonstrates how an attacker holding the `SeImpersonate` privilege can obtain code execution as `SYSTEM` by abusing the local DiagTrack service RPC interface.

Rather than representing a standalone remote vulnerability, the technique is best understood as a post-exploitation chain. Its significance is that it provides an additional path for converting impersonation capability into full local administrative control.

The published PoC reports testing on Windows 10 and Windows 2019. The source does not identify exact builds, editions, cumulative-update levels, or a complete affected-version range.

## How the Exploit Chain Works

The technique relies on three connected operations:

1. **Start with an impersonation-capable token.** The attacker must already possess or obtain a local token containing the `SeImpersonate` privilege.
2. **Create an interactive-style token.** A call to the Secondary Logon service through `LogonUser` uses logon type 9, identified in the source as `NewCredentials`. According to the PoC, this operation creates a new session and copies the caller's token while adding the `NT AUTHORITY\INTERACTIVE` SID. The supplied credentials are not validated during token creation under this logon type.
3. **Invoke the DiagTrack RPC method.** The resulting token satisfies the authorization condition associated with the RPC interface, allowing the DiagTrack service to execute the operation in the `SYSTEM` context.

The service-account limitation is central to the design. The source reports that a session 0 service user such as `sqlserver` cannot directly call the relevant RPC method because its token does not contain the interactive SID. The Secondary Logon step addresses that token-state difference.

```text
Local token with SeImpersonate
        |
        v
Secondary Logon / LogonUser (logon type 9)
        |
        v
Token containing NT AUTHORITY\INTERACTIVE
        |
        v
DiagTrack RPC interface
        |
        v
Code execution as SYSTEM
```

## Practical Security Impact

A successful attack turns a local impersonation foothold into control over the `SYSTEM` security principal. That level of access can affect local services, processes, files, and security configuration, making the result materially more severe than the original limited service or application identity.

This matters in environments where identities receive `SeImpersonate` without needing it. Depending on the application architecture, service accounts, IIS application-pool identities, web-application workers, and custom Windows services may be able to impersonate other local accounts.

The technique does not itself provide:

- Remote access to the target
- Initial access to the Windows host
- An Internet-facing exploitation path
- Proof that every Windows installation is affected

Exploitation remains dependent on a suitable local foothold, access to the relevant Windows components, and the token characteristics enforced by the target configuration.

## Installation and Operational Requirements

DiagTrackEoP is published as proof-of-concept exploit code rather than a conventional software package. The supplied context does not provide a repository URL, a documented installation procedure, build system, or command-line interface that can be reproduced safely and accurately here.

Based on the documented chain, the environment requires:

- A supported Windows host where the DiagTrack service and its RPC interface are present
- A local token containing `SeImpersonate`
- Access to the Secondary Logon service and the `LogonUser` API
- A token state compatible with the RPC authorization check
- Permission to perform the local RPC invocation

Because the source identifies the tested platforms only as Windows 10 and Windows 2019, those names should not be interpreted as a tested matrix for every edition or build in those product families.

## Advanced Technical Details

### Why `NewCredentials` Matters

The exploit does not begin by obtaining a valid credential pair for a privileged account. Instead, it relies on the documented behavior of logon type 9 to construct a new logon session, copy the caller's token, and insert the `NT AUTHORITY\INTERACTIVE` SID.

This token property appears to be the deciding factor in the DiagTrack RPC access check. In other words, the exploit manipulates the identity context presented to the interface rather than directly supplying the exact account or token that the RPC method initially expects.

### Relationship to `AzureAttestService`

The source presents DiagTrack as an alternative to the `AzureAttestService` method for abusing `SeImpersonate`. The `AzureAttestService` approach is associated with recent SQL Server versions and has a separate PoC. That relationship does not establish SQL Server as the affected product in the DiagTrack technique, nor does it define a required SQL Server release for the DiagTrack chain.

### Reference Techniques

The published PoC credits `@crisprss` and references `PrintSpoofer` and `RunasCs` as related work. Those references provide technical context for the class of Windows impersonation-to-SYSTEM techniques, but the supplied material does not claim that those tools are required components of the DiagTrackEoP chain.

## Comparison with Related Approaches

The clearest comparison is with directly abusing a service or RPC path that accepts an impersonated token.

| Approach | Starting condition | Notable characteristic | Main limitation |
|---|---|---|---|
| DiagTrackEoP | Local token with `SeImpersonate` | Adds `NT AUTHORITY\INTERACTIVE` through Secondary Logon before invoking DiagTrack RPC | Requires the relevant services, token state, and RPC access |
| `AzureAttestService` method | Local token with `SeImpersonate` | Uses an RPC path associated in the source with recent SQL Server versions | Applicability depends on the corresponding service and configuration |
| Direct SYSTEM-token impersonation | Local token with suitable impersonation capability | Avoids the DiagTrack and Secondary Logon interaction | May require obtaining or locating a usable SYSTEM token |

This table is limited to relationships explicitly described or directly implied by the supplied source. It does not establish comparative reliability, patch status, or detection coverage for the alternative techniques.

## Defensive Recommendations

No vendor patch, fixed Windows build, security advisory, or formal remediation guidance appears in the supplied material. Defensive strategy therefore focuses on breaking the prerequisites and tightening the relevant local interfaces:

- Remove unnecessary `SeImpersonate` privilege from service and application identities.
- Audit local accounts, service accounts, IIS application-pool identities, SQL-related identities, and custom Windows services for `SeImpersonate` and `SeAssignPrimaryTokenPrivilege`.
- Review the security descriptors and reachability of the DiagTrack RPC interface.
- Minimize or disable the Secondary Logon service where it is not required.
- Monitor for unusual `LogonUser` activity involving logon type 9, token manipulation, and unexpected local RPC calls to DiagTrack.
- Treat unexpected `SYSTEM` execution, service-token manipulation, and suspicious Secondary Logon activity as potential incident indicators.
- Apply current Microsoft security updates and validate the behavior against the organization's exact Windows build, because the source does not establish which builds are fixed or affected.

## Expert Insight

The important innovation is not a new way to gain `SeImpersonate`; it is a way to reshape an already powerful token so that it satisfies a service-specific authorization check. By combining Secondary Logon with DiagTrack RPC, the PoC reduces the need for an attacker to locate a separate credential or direct `SYSTEM` token.

That does not make the technique an initial-access issue. Its real-world relevance depends on how many identities have unnecessary impersonation rights and whether an attacker can reach the local RPC path. Environments that carefully separate service identities, remove excess token privileges, and monitor token manipulation reduce the usefulness of this chain.

The absence of a CVE, affected build list, or vendor advisory in the supplied context also limits remediation certainty. Defenders should treat the reported behavior as environment-dependent and verify controls against their own Windows versions rather than assuming a universal exposure range.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=diagtrackeop-abusing-seimpersonate-through-diagtrack-rpc-175bd9)

#DiagTrackEoP #WindowsSecurity #PrivilegeEscalation #SeImpersonate #WindowsRPC #TokenManipulation