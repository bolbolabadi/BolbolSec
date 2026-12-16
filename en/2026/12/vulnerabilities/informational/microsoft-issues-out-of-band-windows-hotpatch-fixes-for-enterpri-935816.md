# Microsoft Issues Out-of-Band Windows Hotpatch Fixes for Enterprise Startup Failures

![Microsoft Issues Out-of-Band Windows Hotpatch Fixes for Enterprise Startup Failures](https://gbhackers.com/wp-content/uploads/2026/12/2f020ac8-9245-4ce3-8917-bd383a0f57f2-1.webp)

## Executive summary

Microsoft has issued out-of-band hotpatch updates for Windows 11 and Windows Server 2025 after a limited number of enterprise devices failed to boot following the December 2026 hotpatch rollout. The failure was associated with error `0xC0000428` during startup after a hotpatch released on or after December 8 had been installed.

The corrective packages are non-security updates delivered through Windows Update and take effect without requiring a restart. The incident primarily represents an availability risk rather than a conventional vulnerability, and the supplied information identifies no attacker activity, exploitation, or compromise.

## What Microsoft announced

Microsoft released two corrective hotpatches:

- **KB5144098** for eligible Windows 11 devices enrolled in hotpatching.
- **KB5143994** for eligible Windows Server 2025 systems enrolled in hotpatching.

These updates were released on December 14, 2026, after Microsoft observed the startup failures within its own enterprise environment. At publication, Microsoft had received no reports from outside the company.

The packages install automatically through Windows Update on eligible devices that can still receive updates. Microsoft states that the corrective update does not require a reboot to take effect, although a controlled restart may still be necessary to validate that a device can boot normally with the correction applied.

## Affected products and versions

### Windows 11

Microsoft’s release notes for **KB5144098** list these Windows 11 versions:

- Windows 11 26H2 — build **26300.10191**
- Windows 11 25H2 — build **26200.10191**
- Windows 11 24H2 — build **26100.10191**

The package requires baseline **KB5127648**.

### Windows Server 2025

Microsoft released **KB5143994** for eligible systems, bringing them to build **26100.33923**. The package requires:

- Baseline **KB5126646**
- Servicing stack version **26100.33634** or later

## What changed with the release

The affected systems could install a hotpatch without an immediate disruption and then encounter the failure at a later restart. During startup, Windows could not verify the digital signatures of certain hotpatched drivers that load during boot, resulting in error `0xC0000428`.

Microsoft’s corrective packages address the startup regression by incorporating fixes from the three earlier Windows 11 hotfixes identified in the release description:

- **KB5135659**
- **KB5143587**
- **KB5143900**

The drivers involved in the December startup failure were not named. This is distinct from earlier Windows 11 boot failures associated with outdated versions of `PxHlpa64.sys`.

## Scope and operational impact

The confirmed issue was limited to a specific hotpatch servicing path. Its primary consequence is loss of system availability: a device may install the affected update successfully but fail to start when it is subsequently restarted. Workloads hosted on an affected system may therefore experience an unplanned interruption.

The delayed failure can complicate triage because deployment may initially appear successful. Enterprise environments that postpone restarts may remain operational until a scheduled or manual reboot exposes the problem.

The automatic rollout does not extend to machines receiving standard cumulative updates. Microsoft also states that the corrective release is a preventive measure for enrolled devices that can still receive updates, not a recovery procedure for a machine that already cannot start.

## Expert insight

This incident illustrates why update deployment status and successful update installation are not always equivalent to verified system health. In a hotpatching model, the absence of an immediate reboot can also defer the failure condition until a later maintenance event.

The available intelligence supports a narrow interpretation of the risk. There is no CVE, evidence of malicious exploitation, or indication that attackers can trigger the signature-verification failure. The practical exposure is operational: inaccessible systems, service interruption, and recovery work for devices that fail during startup.

Verification by KB identifier is particularly important. Microsoft notes that a hotpatched device can report a lower build number than a system on the standard update track while still containing the intended fix.

## Recommended actions

1. Deploy **KB5144098** to eligible Windows 11 devices and **KB5143994** to eligible Windows Server 2025 systems through Windows Update.
2. Confirm that the required baseline updates and servicing stack are installed before treating deployment as complete.
3. Verify installation by checking update history for **KB5144098** or **KB5143994**, rather than relying exclusively on build numbers.
4. Use a staged rollout where practical, beginning with systems that can tolerate restart-related operational risk.
5. Restart corrected systems in a controlled manner and confirm successful boot, driver initialization, and application or service availability.
6. Keep tested recovery media, backup, restore, and enterprise recovery procedures available for systems that cannot start.
7. Use separate startup-recovery procedures for devices already affected, because Microsoft says the corrective hotpatch is not an on-device recovery mechanism.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=microsoft-issues-out-of-band-windows-hotpatch-fixes-for-enterpri-935816)

#Windows11 #WindowsServer2025 #Hotpatching #UpdateManagement #AvailabilityRisk