# Windows November 2026 Update Exposes Incomplete NTLM Challenges in SSO and Third-Party Apps

![Windows November 2026 Update Exposes Incomplete NTLM Challenges in SSO and Third-Party Apps](https://cybersecuritynews.com/wp-content/uploads/2026/11/Microsoft-Updates-Break-SSO-and-Third-Party-App-Logins.webp)

## Executive summary

Microsoft has confirmed a compatibility regression associated with the November 2026 Windows security updates. The November 10, 2026 update, or a later update containing the same changes, enables NTLM signing by default on Windows clients. Products that construct or forward an incomplete NTLMSSP challenge may now fail to authenticate even when users provide valid credentials.

This is not a new authentication bypass or an independently exploitable vulnerability. It is a denial-of-service issue affecting selected NTLM authentication paths. The practical exposure is greatest in environments that depend on authentication proxies, single sign-on tools, third-party applications, application packaging products, appliances, or devices that participate in NTLM.

The change is part of the security update for CVE-2026-118737, a remote code execution vulnerability in Windows Remote Procedure Call Runtime. By requiring NTLM signing, Microsoft strengthens protection against authentication relay and message modification. The same stricter validation exposes malformed NTLM implementations that previously operated without visible failures.

## What changed

Updated Windows clients now offer NTLM signing by default. NTLM signing allows the client and server to verify that authentication messages have not been altered in transit, reducing exposure to relay attacks in which an attacker forwards authentication traffic to a different service.

Microsoft’s NTLM signing support bulletin, KB5135557, covers Windows client and server releases. The supplied information does not include a complete list of affected editions, build numbers, or cumulative update package identifiers.

Windows servers still accept both signed and unsigned NTLM connections by default during the current transition. The reported compatibility failures are therefore centered on the updated Windows client rejecting an invalid server challenge. Microsoft plans to require NTLM signing by default on Windows servers in May 2027, while its broader plan to disable NTLM by default remains a separate initiative.

## Why valid credentials are rejected

The failure occurs when an authentication proxy or other participating product returns an NTLMSSP_CHALLENGE message with these characteristics:

1. It sets the NTLMSSP_NEGOTIATE_TARGET_INFO flag.
2. It supplies an empty or incomplete TargetInfo field.
3. It omits one or both required target-name attributes.

When NTLMv2 uses signing or encryption, Microsoft’s protocol specification requires the TargetInfo field to contain:

- MsvAvNbComputerName ( 0x0001 )
- MsvAvNbDomainName ( 0x0002 )

These entries identify the target computer’s NetBIOS computer name and domain name. If either is absent, the updated Windows client rejects the authentication with STATUS_LOGON_FAILURE. The error can therefore resemble an incorrect password, disabled account, expired credential, or general SSO misconfiguration even though the credential itself may be valid.

The defect is expected to originate in the product or intermediary that creates the incomplete NTLMSSP_CHALLENGE. Windows is exposing the incompatibility by enforcing a stricter requirement rather than allowing the malformed exchange to proceed.

## Where the impact may appear

The affected surface includes updated Windows clients and any of the following when they participate in NTLM authentication:

- Authentication proxies
- SSO tools
- Third-party applications
- Application packaging products
- Devices and appliances

Affected users may be unable to access selected applications, devices, or application-launching workflows. Help-desk teams may see a rise in reports attributed to passwords or account problems. The disruption can also be uneven: Microsoft states that Kerberos authentication is unaffected, so one NTLM-dependent application may fail while services using the same identity and Kerberos continue to work.

For enterprise environments, this partial-outage pattern is important. An authentication failure affecting only one application is more likely to be caused by a product-specific protocol issue than by a general directory or identity-service outage.

## Why Microsoft tightened the requirement

The November change is associated with remediation for CVE-2026-118737. Although the compatibility regression creates an availability problem, the stricter signing behavior addresses a separate risk involving NTLM relay and in-transit modification.

The security trade-off is significant. Disabling client-side NTLM signing can restore compatibility with a malformed implementation, but it also removes a protection introduced for a reason. Any temporary exception should therefore be treated as a compatibility measure with a defined end point, rather than as a permanent configuration.

## Detection and investigation

Microsoft recommends capturing a network trace during a failed sign-in and inspecting the NTLMSSP_CHALLENGE message. The key validation points are the presence of both MsvAvNbComputerName ( 0x0001 ) and MsvAvNbDomainName ( 0x0002 ) within TargetInfo.

Where enhanced NTLM auditing is enabled, administrators can inspect the Microsoft-Windows-NTLM/Operational log:

- Event ID 4021 can report a Target Machine or Target Domain value of Not Found, providing a lead for identifying the product that sent the incomplete challenge.
- Event IDs 4022 and 4023 indicate whether signing was negotiated on the client and server sides, helping identify unsigned connections.

A practical investigation would correlate the first failure with installation of the November 10, 2026 update or a later cumulative update, confirm that the affected path uses NTLM, and identify the server, proxy, SSO platform, or packaged application that generated the challenge. Testing the same identity against a Kerberos-enabled service can help distinguish the compatibility issue from a broader credential or directory problem.

## Restoring authentication

The preferred resolution is to obtain and apply the relevant vendor update so that the product generates a complete NTLM response or challenge. Where the product supports Kerberos, moving the connection to Kerberos addresses the compatibility problem while avoiding the malformed NTLM path.

Microsoft also documents a temporary client workaround:

```text
ClientAllowUnsignedNtlm DWORD = 1
```

Registry location:

```text
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0
```

With this setting enabled, the client stops offering NTLM signing. That can restore access but removes the client-side protection against relay and modification attacks. The exception should be limited to confirmed affected connections, documented with the associated product or proxy, and removed after the vendor correction or Kerberos migration is deployed.

Microsoft’s May 2027 plan to require NTLM signing by default on Windows servers makes timely correction important. Event IDs 4022 and 4023 can also help inventory unsigned connections before that transition takes effect.


#Microsoft_Windows #NTLM #SSO #Authentication #Patch_Tuesday #CVE-2026-118737