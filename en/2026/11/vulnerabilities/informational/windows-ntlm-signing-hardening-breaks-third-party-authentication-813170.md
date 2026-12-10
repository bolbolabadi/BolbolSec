# Windows NTLM Signing Hardening Breaks Third-Party Authentication Proxies, SSO and Packaging Tools

![Windows NTLM Signing Hardening Breaks Third-Party Authentication Proxies, SSO and Packaging Tools](https://gbhackers.com/wp-content/uploads/2026/11/32b17535-4f6e-4703-9e71-18f7c81bf8c2-1.webp)

## What changed

Microsoft has confirmed that Windows security updates released **on or after November 10, 2026** can cause authentication failures in some third-party applications and devices that rely on NT LAN Manager (NTLM). Affected categories include authentication proxy servers, single sign-on (SSO) solutions, application packaging tools, and any other product or appliance that constructs, forwards or receives NTLM messages.

The change was documented by Microsoft in **KB5135557** after the first phase of its NTLM message-signing rollout was rolled out. The November update introduces a default setting for Windows clients that requires cryptographic signing on non-anonymous NTLM connections.

During this initial phase, Windows servers will still accept both signed and unsigned clients. Microsoft, however, intends to mandate signing by default on Windows servers **starting in May 2027**, at which point servers will reject clients that do not support signing. Failures may surface before that deadline, because updated clients already validate information received from third-party products during authentication. Remediation therefore should not be deferred until May 2027.

## Why the failure occurs

The hardening addresses **CVE-2026-118737** and reduces exposure to Windows authentication relay attacks. Two negotiation flags are frequently conflated:

- **NTLMSSP_NEGOTIATE_SIGN (0x00000010)** — negotiates message signing backed by a cryptographic session key.
- **NTLMSSP_NEGOTIATE_ALWAYS_SIGN (0x00008000)** — by itself produces only a legacy placeholder signature, offering no equivalent cryptographic protection. Despite its name, ALWAYS_SIGN does not establish that messages are genuinely protected.

The compatibility break stems from incomplete NTLM target information. A faulty proxy can advertise **NTLMSSP_NEGOTIATE_TARGET_INFO** in its CHALLENGE_MESSAGE while providing an empty or incomplete TargetInfo field. When NTLMv2 applies integrity or confidentiality, Windows requires two specific attribute-value pairs:

- **MsvAvNbComputerName (0x0001)** — the server's NetBIOS computer name
- **MsvAvNbDomainName (0x0002)** — the server's domain name

If either entry is missing, Windows rejects the authentication attempt with a **STATUS_LOGON_FAILURE** error. In effect, the update exposes a pre-existing protocol defect in the third-party component: deployments may have appeared healthy previously because the client did not enforce this validation as strictly.

## Where the impact lands

The observable effect is denial of legitimate authentication rather than unauthorized access. Depending on where the interoperability defect sits, users may be unable to sign in, establish application sessions, reach packaged applications, or traverse systems that depend on an affected NTLM proxy or SSO component. Enterprises that route Windows domain authentication through intermediary appliances — VPN concentrators, application delivery controllers, legacy SSO brokers — are the most likely to notice, since the client and the server never directly complete the NTLM exchange.

The source material does not enumerate exact Windows editions, builds, cumulative update packages, or versions of the affected third-party products. Precise scoping for a given deployment requires the Microsoft documentation in KB5135557 plus advisories from the relevant vendor.

## Diagnosis

Microsoft's recommended troubleshooting signals:

1. Capture a network trace of the failed connection and inspect the **NTLMSSP_CHALLENGE** for an empty target information list or missing computer-name and domain-name entries.
2. Review the **Microsoft-Windows-NTLM/Operational** log for client **Event ID 4021**. A "Not Found" result for the target machine or domain is a diagnostic clue rather than proof; the process name and target resource help identify the responsible application, appliance or proxy.
3. Before May 2027, review server **Event ID 4023** for the negotiated SIGN and KEY_EXCH flags and confirm the event reports a session key as present.
4. Treat the warning level alone as insufficient for distinguishing signed from unsigned sessions — that distinction matters for relay exposure.

Collecting the process name and target resource also prepares teams for Microsoft's broader plan to disable NTLM by default.

## Remediation options

Microsoft's guidance, in order of preference:

- **Vendor update.** Install a software or firmware update from the affected vendor that meets the NTLM protocol requirements and correctly constructs TargetInfo.
- **Protocol migration.** Switch the affected workflow to Kerberos where the product supports it. Kerberos is not affected by the signing change, and expanding Kerberos support is part of Microsoft's NTLM reduction strategy.
- **Vendor escalation.** If neither is available, contact the vendor for a compliant update.
- **Temporary registry override.** For confirmed compatibility failures, set the **ClientAllowUnsignedNtlm** DWORD to **1** under **HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa\MSV1_0** on affected Windows clients. This stops the client from offering signing and restores compatibility at the cost of the new protection. Microsoft notes it does not require a restart, and the exception should be removed once the workflow works with signing enabled or no longer uses NTLM.

The registry override is a narrow, risk-accepting measure rather than a durable state, because it removes precisely the relay resistance the update added.

## Security significance

The security concern here runs in the opposite direction from most update incidents. The hardening weakens a client's willingness to accept unsigned NTLM exchanges, which shrinks the attack surface for relay-based abuse. Relaxing a client to accommodate a broken server or proxy gives that protection back. The longer-term trajectory is the point: Microsoft is progressively retiring weak NTLM behavior, and organizations still bound to legacy implementations will meet escalating failures until vendors correct their protocol handling or users migrate to Kerberos.

The context contains no evidence of attacker-driven exploitation or public exploitation of this compatibility issue, and it links no new vulnerability records beyond the association with CVE-2026-118737. No active exploitation should be inferred.


#NTLM #WindowsUpdate #Kerberos #NTLMRelay #Authentication #MicrosoftSecurity