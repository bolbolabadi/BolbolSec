# Microsoft Ships Out-of-Band Hotpatches to Fix Windows Boot Failures After December 2026 Hotpatch Rollout

![Microsoft Ships Out-of-Band Hotpatches to Fix Windows Boot Failures After December 2026 Hotpatch Rollout](microsoft-ships-out-of-band-hotpatches-to-fix-windows-boot-failu-1c84ce.png)

## Background

On December 15, 2026, Microsoft began distributing out-of-band (OOB) hotpatch updates to address startup failures that can occur on enterprise devices enrolled in Windows hotpatching. The failures are triggered by the December 2026 hotpatch updates already installed on those systems, specifically **KB5135659**, **KB5143587**, and **KB5143900**.

## What Microsoft announced

In a Monday message center update, Microsoft described the failure mode as follows: after installing the December 2026 Windows hotpatch update, a limited number of enterprise devices failed to start and displayed **error 0xC0000428**. The failure occurs when a device restarts and Windows cannot verify the signatures of certain hotpatched drivers that load during startup.

Microsoft stated that the issue has been observed only on a limited number of enterprise devices within Microsoft's own environment, with no reports of the issue outside that environment.

## Affected products and versions

The known issue affects only enterprise systems that meet both of the following conditions:

- Enrolled in Windows hotpatching.
- Running **Windows Server 2025** or **Windows 11 24H2 and later**.

The triggering updates already installed on affected devices are:

- KB5135659
- KB5143587
- KB5143900

## What changed with this release

Microsoft is now installing the following OOB hotpatches automatically on hotpatch-enrolled enterprise devices:

- **Windows 11, versions 26H2, 25H2, and 24H2**: Hotpatch **KB5144098**.
- **Windows Server 2025**: Hotpatch **KB5143994**.

These OOB packages replace the signature-verification behavior that caused the boot failure on the narrow set of devices where the December 2026 hotpatches had already been applied.

## Vendor's recommended action

Microsoft's recommended action is to allow the automatic delivery and installation of the relevant OOB hotpatch on hotpatch-enrolled enterprise devices. Administrators should confirm that the corrective package (KB5144098 for Windows 11, KB5143994 for Windows Server 2025) has been applied and that the affected systems have completed a successful restart.

## Related history

Microsoft's December hotpatch follow-up is the latest in a string of update-quality incidents affecting enterprise Windows systems:

- In early December, Microsoft resolved a separate known issue that caused boot problems on systems with outdated `PxHlpa64.sys` drivers after installing Windows 11 updates released since October 2026.
- In November, Microsoft pushed an earlier set of emergency hotpatches to fix Windows Server 2025 crashes triggered by the November 2026 security hotpatch update (KB5131077), one week after confirming that the same update was behind installation and launch issues affecting Office and third-party applications.

Hotpatching has been available for Windows Server 2022 Datacenter: Azure Edition since February 2022, entered public preview for Windows Server 2025 in September 2024, and became generally available for Windows 11 24H2 and Windows 365 in November 2024. Hotpatch updates have been available for Windows 11 Enterprise 24H2 on x64 (AMD/Intel) systems since April 2025.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=microsoft-ships-out-of-band-hotpatches-to-fix-windows-boot-failu-1c84ce)

#Microsoft #Windows #Windows_Server_2025 #Windows_11 #Hotpatch #Patch_Management