# Elevate-System-Trusted-BOF: Cobalt Strike Windows Privilege Escalation

![Elevate-System-Trusted-BOF: Cobalt Strike Windows Privilege Escalation](http://vulners.com/static/img/kitploit.png)

## What Elevate-System-Trusted-BOF Is

Elevate-System-Trusted-BOF is a Cobalt Strike Beacon Object File (BOF) created by Mr.Un1k0d3r of the RingZer0 Team. It is designed for post-exploitation scenarios in which an operator already controls a Cobalt Strike beacon running under a less-privileged Windows account.

The tool's stated functions are to elevate the current beacon to `NT AUTHORITY\SYSTEM` and obtain the privileges associated with the `TrustedInstaller` group. Its documented impersonation mechanism uses the `SetThreadToken` Windows API.

This is offensive security tooling rather than a vulnerability or a patched product issue. No CVE, affected vendor product, or fixed software version is identified in the available source material.

## Practical Use

In an authorized assessment, the BOF can support local privilege escalation after an initial foothold has been established. A Cobalt Strike beacon must already be running under a user or service account whose token can be replaced with a more privileged token.

The BOF operates in the context of the existing beacon. Based on the supplied commands, it is compiled as a Windows x64 object file and then loaded directly into the beacon with `inline-execute`. This can reduce on-disk persistence requirements, although the tool still depends on an already-established and operator-controlled Cobalt Strike session.

The source excerpt identifies `SetThreadToken` as the impersonation API but does not disclose the complete token-acquisition procedure. In Windows token impersonation, obtaining a usable SYSTEM or TrustedInstaller token generally depends on access to a privileged process or service token. The provided context does not establish whether this BOF contains that token-capture logic or expects another utility in the operator's toolkit.

## Installation and Compilation

The source provides the following GCC compilation command:

```bash
gcc elevatex64.c -c -o elevatex64.o
```

This produces the x64 Beacon Object File named `elevatex64.o`. The source material does not provide a package manager, installation framework, or release version, so the artifact must be obtained through its published tooling channel and compiled according to the available source.

## Usage

After compilation, the object file is loaded into a running beacon:

```text
inline-execute C:\elevatex64.o
```

The path shown is the location from the provided listing and should correspond to the file on the operator's system. The command does not itself create a beacon; it operates only after a suitable Cobalt Strike beacon session is available.

The supplied context indicates x64 support because the documented artifact and filename are `elevatex64.o`. It does not provide a separate x86 build, supported Windows version range, or fallback procedure.

## Notable Advanced Features

### SYSTEM impersonation

The tool can change the beacon's execution identity to `NT AUTHORITY\SYSTEM`. This higher-privilege context may expand access to local processes, protected operating-system resources, registry operations, and other sensitive Windows objects.

### TrustedInstaller group privileges

The listing specifically says the BOF can obtain the `TrustedInstaller` group privilege. In Windows servicing operations, TrustedInstaller is commonly used to modify protected operating-system files and resources. The exact implementation and the distinction between acquiring the group privilege and impersonating a TrustedInstaller token are not detailed in the excerpt.

### Thread-level token application

Using `SetThreadToken` associates a token with the calling thread. That makes the behavior observable as a token-impersonation event and allows endpoint telemetry to focus on unusual token changes made by processes that do not normally perform Windows service impersonation.

### In-memory beacon execution

The documented `inline-execute` workflow loads an object file into the existing beacon instead of relying on a separately installed executable. Defenders should therefore correlate token APIs with in-memory code execution and beacon-like behavior rather than searching only for a persistent file.

## Defensive Considerations

Because this is a tool rather than a vulnerable product, there is no vendor patch to apply. Defensive measures focus on reducing the likelihood of a privileged beacon, detecting token manipulation, and limiting initial execution paths:

- Monitor `SetThreadToken` calls in processes that do not normally impersonate Windows service identities.
- Correlate token impersonation with suspicious in-memory object-file execution, writable-and-executable memory, and access to privileged processes.
- Review custom Windows services and scheduled tasks that run with unusually powerful identities.
- Apply least privilege to service accounts and constrain which applications and scripts may execute through controls such as WDAC or AppLocker.
- Use process-access telemetry to identify access to SYSTEM or TrustedInstaller processes where token acquisition may occur.
- Investigate established Cobalt Strike activity with priority, because the BOF requires an already-running beacon and inline-execution capability.

Hardening such as LSA protection may make token theft more difficult, but the supplied source does not claim that it directly prevents `SetThreadToken` operation.

## Comparison With Alternatives

The source supports comparison at the level of purpose, but it does not provide equivalent details about competing BOFs. Compared with a conventional executable privilege-escalation program, this artifact can be loaded directly into an existing beacon and may avoid installing a separate persistent binary. Compared with operator workflows that enumerate and impersonate privileged tokens manually, the BOF packages part of that process into a beacon-compatible object file.

The source does not establish whether its token-acquisition implementation is broader than alternative BOFs, whether it has additional anti-detection behavior, or whether it supports architectures and operating-system versions unavailable from the provided information.

## Limitations and Unknowns

The available material does not verify the complete token-capture implementation, exact Windows compatibility, x86 support, release version, detection features, or the reliability of the listed publication date. The tool should therefore be evaluated as an x64, post-exploitation BOF with documented SYSTEM and TrustedInstaller objectives rather than as a universally compatible privilege-escalation solution.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=elevate-system-trusted-bof-cobalt-strike-windows-privilege-escal-c8978b)

#CobaltStrike #CybersecurityTools #PrivilegeEscalation #WindowsSecurity #RedTeam