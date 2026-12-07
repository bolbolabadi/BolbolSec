# “combine” Targets Windows LSASS Memory Through Custom MiniDump Callbacks

![“combine” Targets Windows LSASS Memory Through Custom MiniDump Callbacks](combine-targets-windows-lsass-memory-through-custom-minidump-cal-cf0e6f.png)

## Executive summary

A newly published offensive-security tool named “combine” focuses on a familiar but consequential Windows attack path: extracting credentials from the memory of the Local Security Authority Subsystem Service, commonly represented by `lsass.exe`.

The tool is described as a Rust rework of the `safetydump` library. Its central technique uses `dbghelp!MiniDumpWriteDump` with a custom callback, reportedly allowing it to avoid behavior patterns detected by several endpoint detection and response products. Kaspersky EDR and TrendMicro are named as exceptions that detected the new activity, although the source does not provide independent results, affected product editions, engine versions, or policy details.

This is not a conventional vulnerability disclosure. There is no CVE, affected software release, or patch to deploy. It is better understood as a post-exploitation technique and a defensive-control assessment. Its significance is high because a working LSASS memory dump can expose reusable credentials and tokens, potentially turning limited access to one endpoint into broader lateral movement.

## How the technique works

The published artifact includes a graphical interface, a command-line interface, and support for decoding memory dumps through a separate project:

https://github.com/ruggi99/combine-decoder

The reported workflow begins with local access to a Windows system on which the operator can interact with `lsass.exe`. The tool uses `dbghelp!MiniDumpWriteDump`, a documented debugging API capable of writing process memory dumps. According to the source, incorporating a custom callback changes the recognizable execution pattern associated with earlier MiniDump-based approaches.

The author states that this technique had already been usable to evade many antivirus and EDR solutions approximately one year earlier, but that newer products began identifying the relevant system-API patterns in programs written in languages such as C++, Delphi, and C#. The author also mentions an undocumented `NtOpenProcessEx` as a possible alternative route. The supplied source does not provide a working implementation or independently establish whether that route improves detection resistance.

The project also links prior research and implementations involving duplicated handles:

https://rastamouse.me/dumping-lsass-with-duplicated-handles/

These references help place “combine” within an established category of LSASS-dumping techniques, but the source does not prove that every historical technique behaves identically across current Windows releases and security configurations.

## Detection concerns

The author reports that most EDR products fail to detect the custom-callback behavior, while Kaspersky EDR and TrendMicro identify it. That claim should be treated cautiously because the context contains no reproducible test matrix, endpoint configurations, product versions, detection names, or telemetry.

The report also says that observing the callback behavior inside `MiniDumpWriteDump` is difficult and that detection may depend heavily on machine learning. This is an author assessment, not an independently validated finding. Defenders should therefore focus on observable outcomes and related system activity rather than relying on a single signature.

Potentially relevant signals include:

- Execution of unapproved credential-dumping or debugging utilities.
- Use of `dbghelp!MiniDumpWriteDump` with custom callbacks.
- Attempts to open, duplicate, or obtain handles to `lsass.exe`.
- Unexpected access to LSASS memory by non-security tooling.
- Creation of crash dumps or files containing sensitive LSASS artifacts.
- Credential-backed activity that does not match the originating user’s normal behavior.

A dump file, debugger artifact, or credential-access sequence may provide a stronger investigation trail than a detection based only on the tool’s binary name.

## Security impact

The primary risk is unauthorized disclosure of authentication material resident in LSASS memory. Depending on the Windows version, credential type, process state, and protection configuration, recoverable material may include cached credentials, Kerberos-related data, tokens, or other secrets. The exact set of data extracted by “combine” is not established by the supplied intelligence.

On a successfully compromised endpoint, this can support:

- Impersonation of local or domain accounts.
- Reuse of credentials against other systems and services.
- Lateral movement within a Windows environment.
- Access to resources protected by harvested credentials or tokens.
- Expansion of a limited foothold into a broader compromise.

The tool is not described as providing remote code execution, privilege escalation, or an initial-access mechanism. Its effectiveness depends on an existing foothold and sufficient local privileges to execute the utility and access the target process. The context does not establish the exact minimum privilege level or whether standard users, administrators, or SYSTEM accounts are required in different environments.

## Why the absence of a CVE does not mean low impact

The source’s automated assessment is informational because no vulnerability record is linked. That classification is reasonable for vulnerability-management purposes but understates the possible operational consequences of the underlying capability.

A CVE normally identifies a defect in a specific product or version and points toward a remediation path. “combine” instead describes an attack tool that uses Windows APIs as intended to access process memory after sufficient access has been obtained. The relevant control objective is therefore to constrain credential access, detect suspicious behavior, and protect LSASS rather than patch a software vulnerability.

The largest unresolved questions concern required privileges, compatibility across Windows versions, extraction reliability, EDR coverage, and behavior against hardened configurations. The supplied source cannot answer those questions independently.

## Mitigations and hardening

The source identifies two primary controls:

- **RunAsPPL** for LSASS process protection.
- **CredentialGuard** for protecting or isolating security-sensitive LSASS material.

The author describes both as effective against this sub-technique and notes that they cannot always be enabled. The source does not claim that “combine” bypasses either control; instead, it presents them as effective mitigations where deployment requirements can be met.

These controls should be combined with least-privilege administration, application control, and behavioral monitoring. Organizations should also validate detection coverage using the exact EDR products, versions, and policies deployed in their environment, because the reported product behavior is not independently documented here.

## Expert insight

The important shift is not a new Windows vulnerability but a change in how an established credential-dumping behavior can be expressed. Security products that focus narrowly on known API sequences may miss a reimplementation using a legitimate API in an unusual flow. Endpoint telemetry should therefore connect process-memory access, dump creation, file characteristics, and subsequent authentication anomalies rather than treating any single event as decisive.

For incident responders, a suspected “combine” execution should trigger two parallel workstreams: containment of the affected endpoint and enterprise-wide hunting for credential misuse. Even if the initial dump is unsuccessful, the attempt may reveal a broader intrusion path, tooling inventory, or privilege misuse that warrants investigation.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=combine-targets-windows-lsass-memory-through-custom-minidump-cal-cf0e6f)

#Windows_Security #LSASS #Credential_Dumping #EDR_Evasion #Cyber_Defense #MITRE_ATT&CK