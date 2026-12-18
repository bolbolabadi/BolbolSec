# Microsoft Warns of Freezes and High CPU on TPM-Less Windows 11 Systems After November 2026 Updates

![Microsoft Warns of Freezes and High CPU on TPM-Less Windows 11 Systems After November 2026 Updates](microsoft-warns-of-freezes-and-high-cpu-on-tpm-less-windows-11-s-4799b5.png)

## Background

On December 15, 2026, Microsoft issued a service alert warning that Windows 11 systems without a Trusted Platform Module (TPM) 2.0 — including many virtual desktop infrastructure (VDI) deployments and some third-party virtual TPM (vTPM) configurations — can experience severe performance degradation after applying the November 2026 security updates. The vendor has linked the symptoms to a Windows servicing change introduced in those monthly rollups.

## What Microsoft Announced

Microsoft confirmed that affected devices may exhibit one or more of the following symptoms after the November 2026 updates are applied:

- High CPU usage, with Task Manager attributing the load to `svchost.exe`
- Slow startup or sign-in delays
- Applications and input that stop responding
- Repeated `KeyPreGenTask` failures in Event Viewer, surfacing error codes `0x80090010` or `0x80090030`

The vendor reiterated that TPM 2.0 is a hard requirement for Windows 11 and that the behavior is being investigated.

## Affected Products and Versions

According to the vendor advisory, the issue has been reported on:

- Windows 11 devices without a TPM
- Windows 11 VDI environments without a TPM
- Systems using certain third-party vTPM configurations

The Known Issue Rollback packages referenced in the alert apply to:

- `KB5132057` — Windows 11 24H2, Windows 11 25H2, Windows 11 26H2, and Windows Server 2025 (file name `261203_15272`)
- `KB5132265` — Windows 11 26H1 (file name `261203_15271`)

The same December 15 alert also acknowledged separate reports of December 2026 update installation failures — including a `0x800f081f` error tied to the `KB5135566` Windows 11 cumulative update — but the source does not establish that those install failures share a root cause with the TPM-related freezes.

## What Changed With the November Release

The November 2026 security updates introduced a servicing change that interacts with TPM-backed cryptographic key preparation. On endpoints where TPM 2.0 is absent or where a third-party vTPM does not match the configuration Windows 11 expects, `KeyPreGenTask` operations fail repeatedly, driving `svchost.exe` CPU consumption and producing the user-visible freezes.

## Vendor-Recommended Action

Microsoft's primary recommendation is to enable or restore a supported TPM 2.0 configuration on affected devices, including validating that VDI and third-party vTPM deployments meet Windows 11 requirements.

For environments that cannot remediate immediately, Microsoft published a temporary Known Issue Rollback (KIR) workaround. Administrators are instructed to:

1. Install and configure the applicable KIR Group Policy from the downloads listed above.
2. Set the corresponding policy setting to **Disabled**.
3. Restart the affected devices so the Group Policy takes effect.
4. If the device has installed a Hotpatch update, uninstall it and install the corresponding standard Windows cumulative update so the KIR can apply.
5. Plan to revert the workaround once a supported TPM configuration is restored, since the rollback disables the change causing the issue.

The vendor notes that broad rollbacks of security fixes should be balanced against the exposure they create, and that the KIR mechanism is the supported path for reversing the problematic change.

## Context for IT Teams

The TPM-less symptom set overlaps with two other Microsoft-tracked items: reported failures of the `KB5135566` Windows 11 cumulative update (error `0x800f081f`) and earlier November update failures on systems running the October preview update. Microsoft is investigating both, but the source does not confirm a shared root cause. Teams triaging tickets should distinguish install failures from post-install freezes before applying the KIR Group Policy.

Microsoft has framed TPM 2.0 as a non-negotiable baseline for Windows 11 since 2021, so endpoints that have been kept in service without a TPM — often through bypass tools or older hardware — are the population most exposed to this incident.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=microsoft-warns-of-freezes-and-high-cpu-on-tpm-less-windows-11-s-4799b5)

#Windows11 #Microsoft #TPM #WindowsUpdates #VDI #PatchManagement