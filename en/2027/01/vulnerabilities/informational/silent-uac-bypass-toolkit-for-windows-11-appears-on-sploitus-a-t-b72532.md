# Silent UAC Bypass Toolkit for Windows 11 Appears on Sploitus — a TTP Story With No CVE Attached

![Silent UAC Bypass Toolkit for Windows 11 Appears on Sploitus — a TTP Story With No CVE Attached](silent-uac-bypass-toolkit-for-windows-11-appears-on-sploitus-a-t-b72532.png)

## Executive summary

The supplied material consists of a single source: a Sploitus listing whose content is the README of a tool named `Bypass_UAC_Elevate`. There is no CVE identifier, no MSRC case, no CVSS vector, no vendor advisory, no affected version range, and no patch reference anywhere in the context. The feed's own scoring agrees — technical score 0/100 with the note that no vulnerability records are linked, and an overall severity of informational.

What the README does describe is a working-style implementation of several long-standing Windows elevation paths, packaged into one silent, fallback-capable binary targeting Windows 11 x64 (build 26200 is cited as the tested environment). Two preconditions are stated by the author and frame the entire risk discussion: the running user must already belong to the local Administrators group, and UAC must be enabled (`EnableLUA=1`).

That combination means this is not a route from a standard user to administrator. It is a route from a filtered administrator token at Medium integrity to High integrity, `SYSTEM`, or `TrustedInstaller` — without the consent prompt that would normally accompany that step.

## What the listing actually is

`Bypass_UAC_Elevate` is presented as a single-file C++/Win32 project with no third-party dependencies, buildable with MinGW-w64/TDM-GCC or MSVC, and documented as intended for local or explicitly authorized security testing, research, and teaching. The README documents switches including `--system`, `--ti`, `--verify`, `--verbose`, and `--clean`; with no arguments the tool is described as spawning a visible elevated `cmd.exe`. Return code `42` is documented for a quick mode in which the parent process exits immediately after launching the elevated child, and technical logging is suppressed unless `--verbose` is supplied.

The listing metadata carries a publication timestamp of 2027-01-02 02:53:14.000. That date cannot be corroborated from anything in the supplied context and should not be relied upon.

## Affected systems

No versioned product defect with a fixed affected range is described. The behaviour being abused is in Windows itself, and the README scopes itself explicitly:

- **Windows 11 x64** — build 26200 is named as the environment in which the tool was tested. No other build range is claimed.
- **Applicability to Windows 10, Windows Server, or non-x64 architectures is unknown** from this source. The README makes no claim either way.
- **Local Administrators membership is required.** The tool operates from an existing but filtered administrator context.
- **UAC must be enabled** (`EnableLUA=1`), because the bypass targets the auto-approval decision itself.
- The specific Windows components referenced — the elevated COM object `{3E5FC7F9-9A51-4367-9063-A120244FBEC7}` (CMSTPLUA), the auto-elevating `fodhelper.exe`, and the `HKCR` merge behaviour between `HKLM\Software\Classes` and `HKCU\Software\Classes` — are long-standing parts of the platform, not features introduced in build 26200.

## Mechanics as documented

The README presents a primary route and a fallback, then two post-elevation steps.

**Primary route — elevated COM object.** The tool instantiates the registered elevation COM object `Elevation:Administrator!new:{3E5FC7F9-9A51-4367-9063-A120244FBEC7}` and calls `ICMLuaUtil::ShellExec` to run its payload. For the caller to be auto-approved rather than prompted, the tool rewrites its own PEB profile immediately beforehand — `ImagePathName`, `CommandLine`, and the LDR module `FullDllName`/`BaseDllName` — to point at `C:\Windows\explorer.exe`, and closes other processes' handles into itself using `NtQuerySystemInformation(SystemExtendedHandleInformation)` paired with `DuplicateHandle(DUPLICATE_CLOSE_SOURCE)`. The README states this path writes nothing to the registry.

**Fallback route — registry shadowing.** If the COM approach fails, the tool writes the default value of `HKCU\Software\Classes\ms-settings\shell\open\command` and then triggers an auto-elevating binary so that the hijacked command executes at High integrity. `fodhelper.exe` is the named trigger, with `computerdefaults` and `curver` mentioned in the technique summary. Because `HKCU\Software\Classes` takes precedence over `HKLM\Software\Classes` in the merged `HKCR` view, the per-user key overrides the system one. The README states pre-existing keys are backed up prior to writing and restored afterwards; a `--clean` switch is documented to remove the `HKCU` keys the tool created.

**High to SYSTEM.** With all privileges enabled, the tool opens `winlogon.exe`, duplicates its token via `OpenProcessToken(TOKEN_DUPLICATE)` and `DuplicateTokenEx`, and starts a child with `CreateProcessWithTokenW`.

**High to TrustedInstaller.** The tool impersonates the `winlogon.exe` token to obtain `SC_MANAGER_CONNECT`, opens or starts the `TrustedInstaller` service, waits for `SERVICE_RUNNING`, then duplicates the service process token. The README notes that the resulting token's `TokenUser` is still `SYSTEM`; the discriminator is an enabled group SID `S-1-5-80-956008885-3418522649-1831038044-1853292631-2271478464` (`NT SERVICE\TrustedInstaller`), verifiable with `CheckTokenMembership`. Verification guidance uses `whoami /groups` filtered for `S-1-16`, contrasting High Mandatory Level `S-1-16-12288` with System Mandatory Level `S-1-16-16384`.

## Exploitability assessment

From the material alone, the operational bar is low for anyone who already holds a non-elevated administrator session: the dependencies are documented Windows APIs, an inbox COM object, and inbox auto-elevating binaries. The silent-by-default design and the quick-mode exit pattern suit post-exploitation activity, where an intruder holding a Medium-integrity foothold on an administrative workstation can obtain `SYSTEM` or `TrustedInstaller` without presenting the user with a consent dialog.

Two caveats belong alongside that. First, the supplied context reports no exploitation in the wild — no threat actor, campaign, or telemetry reference appears. Second, the underlying techniques are not new; the README describes implementations of established Windows elevation behaviour, and the tool's apparent contribution is packaging and reliability (method fallback, selectable token target) rather than a previously unknown flaw.

## Detection opportunities

The source contains no detection content. The following is analyst-derived from the documented mechanics and is not vendor-published:

- Creation or modification of `HKCU\Software\Classes\ms-settings\shell\open\command` outside legitimate installer or settings activity, especially when followed by an elevated `fodhelper.exe` whose child process is not the expected settings UI.
- `TrustedInstaller` service start events that do not correlate with Windows Update servicing activity.
- `winlogon.exe` handle opens requesting token-duplication rights.
- Process ancestry in which a High-integrity or `SYSTEM` process descends from an interactive Medium-integrity parent.
- Image-path divergence between PEB contents and the on-disk binary — precisely the mismatch the primary route creates.
- Residual `HKCU` state from the fallback path, which the existence of the documented `--clean` switch implies may be recoverable during triage.

## Mitigation

No patch is identified in the material and none can reasonably be inferred: with no CVE there is no vendor fix to track and no fixed-version comparison to perform. The README offers no remediation beyond its own `--clean` switch, and the context does not address Microsoft's position on UAC as a security boundary or any vendor response to this tool.

Controls consistent with the stated preconditions include shrinking local Administrators group membership (which removes the precondition rather than the technique), application control to raise the cost of running purpose-built unsigned tooling, treating a Medium-integrity administrative session as an already-crossed tier boundary through separate admin workstations or just-in-time elevation, and alerting on the registry and token indicators listed above. Disabling UAC is not a mitigation for this class of behaviour — it eliminates the prompt without restoring any boundary, and the tool's documented preconditions assume UAC is on.

## What remains unknown

Not determinable from the provided context: any CVE or MSRC mapping; CVSS score or vector; the complete set of affected Windows builds; behaviour on Windows 10 or Windows Server; the author's or publisher's identity; whether the code has been independently reviewed; whether it has been used in any intrusion; and whether any detection signatures exist. All mechanics described above rest on the tool's own README — a self-description that has not been independently validated here.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=silent-uac-bypass-toolkit-for-windows-11-appears-on-sploitus-a-t-b72532)

#Windows11 #UAC_bypass #privilege_escalation #Windows_security #threat_intelligence