# Windows 11 Update Boot Loops Linked to Legacy PxHlpa64.sys Driver

![Windows 11 Update Boot Loops Linked to Legacy PxHlpa64.sys Driver](https://cybersecuritynews.com/wp-content/uploads/2026/12/Windows-11-PCs-Keep-Restarting.webp)

Microsoft has confirmed that recent Windows 11 updates can trigger endless boot loops on systems carrying an outdated version of the legacy PxHlpa64.sys driver. Affected computers may restart repeatedly, freeze at the Windows logo, or enter Automatic Repair or the Windows recovery screen.

The originating update was KB5127936, released on December 2, 2026, which moved Windows 11 26H2 to OS build 26300.9818. Microsoft lists Windows 11 26H2, 26H1, 25H2, and 24H2 as affected. No Windows Server versions are identified as affected in the supplied information.

## What causes the failure?

The condition requires PxHlpa64.sys version 3.1.16 or earlier on a system with virtualization-based security (VBS) enabled. After the relevant update chain, Windows attempts to load the incompatible driver during startup but cannot do so successfully. Driver versions 3.1.17 and later are not affected.

The legacy driver can be installed with Adobe Photoshop Elements 9 and certain disc-burning or media applications from Roxio, Corel, and Sonic. The supplied information does not identify exact package or application build numbers, so the application name alone is not sufficient to determine whether a particular installation is vulnerable. The driver's file version provides the relevant test.

This is fundamentally a compatibility incident rather than a software vulnerability. There is no CVE, evidence of remote exploitation, malicious code, credential theft, or attacker-controlled execution. The main consequence is loss of system availability, although the recovery process can be complicated on encrypted devices that require a BitLocker recovery key.

## Symptoms and operational impact

Reported symptoms include:

- Repeated restarts without reaching the Windows desktop
- Freezing at the Windows logo
- Automatic Repair launching during startup
- The Windows recovery screen appearing after an update

The impact can be significant for organizations that depend on managed workstations, kiosks, point-of-sale systems, or other endpoints that cannot tolerate prolonged downtime. A dependency associated with legacy consumer software can prevent the operating system from starting even when VBS and other modern security features are correctly enabled.

A separate BitLocker prompt may appear during recovery. Although this can interrupt the repair process, it is not the root cause of the boot failure. A recovery-key prompt is also a reminder that organizations need reliable access to their encryption recovery credentials before performing endpoint recovery procedures.

## How Microsoft recommends resolving it

Microsoft's preferred repair is to update or remove the outdated driver rather than disable VBS. If Windows still starts, the driver version can be checked by opening `C:\Windows\System32\drivers` in File Explorer, selecting `PxHlpa64.sys`, and reviewing Properties > Details.

If the file is version 3.1.16 or earlier, the associated application should be updated to provide a compatible driver. If the application is no longer used, it can be removed under Settings > Apps > Installed apps. The computer should then be restarted and checked for updates under Settings > Windows Update.

For computers that cannot start normally, Microsoft documents a Windows Recovery Environment procedure:

1. Open Windows Recovery Environment and select Troubleshoot > Advanced options > Command Prompt.
2. If the system is encrypted, provide the appropriate BitLocker recovery key when requested.
3. Identify the drive containing the Windows installation. It may appear as `D:` or `E:` rather than `C:`.
4. Run the following discovery command:

```bat
for %d in (C D E F G H I J K L M N O P Q R S T U V W Y Z) do @if exist %d:\Windows\System32\drivers\PxHlpa64.sys echo ren %d:\Windows\System32\drivers\PxHlpa64.sys PxHlpa64.sys.old
```

The command prints a rename command for each matching drive and does not itself change any files. Only the command corresponding to the intended Windows installation should be run.

5. Run the matching command to rename `PxHlpa64.sys` to `PxHlpa64.sys.old`, preventing Windows from loading it during startup.
6. Enter `exit`, press Enter, and select Continue.
7. After Windows starts, verify the renamed driver's version and update or uninstall the application that supplied it.

If the discovery command returns no result, the workaround does not apply. Microsoft advises contacting support if the computer continues restarting.

Renaming the driver only unblocks startup; it does not install a compatible replacement. As of December 3, 2026, Microsoft was reportedly working on a broader fix for release in the coming days, but no firm date was provided.

## Enterprise response

Managed environments can use software inventory, endpoint telemetry, and file-version queries across `C:\Windows\System32\drivers` to identify endpoints containing `PxHlpa64.sys` version 3.1.16 or earlier. The most important variables are the driver's version and whether VBS is enabled.

Organizations should also validate access to BitLocker recovery keys, test the recovery procedure against deployment images before broad use, and monitor endpoint telemetry for repeated startup failures following KB5127936 and related updates. Where operationally feasible and consistent with Microsoft's guidance, update deployment can be paused for affected systems while legacy applications are upgraded or removed.

Blanket VBS disablement would reduce the platform's security protections and is not the recommended remediation.


#Windows11 #PxHlpa64 #DriverCompatibility #VirtualizationBasedSecurity #EndpointAvailability #MicrosoftSecurity