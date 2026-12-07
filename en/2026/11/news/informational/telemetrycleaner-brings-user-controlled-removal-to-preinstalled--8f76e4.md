# TelemetryCleaner Brings User-Controlled Removal to Preinstalled Carrier Telemetry on Chinese-Market Android Devices

![TelemetryCleaner Brings User-Controlled Removal to Preinstalled Carrier Telemetry on Chinese-Market Android Devices](telemetrycleaner-brings-user-controlled-removal-to-preinstalled--8f76e4.png)

## The problem: preinstalled components users cannot see or remove

A long-standing friction point on Chinese-market Android hardware is the carrier component baked into the firmware: no launcher icon, no entry in the normal uninstall flow, and a system-level privilege that keeps it running in the background. The concern is not that these components necessarily do something wrong in the abstract, but that their data-collection behavior is largely invisible to the person holding the device.

Based on the source material, these components may collect and transmit:

- Phone number information
- Device unique identifiers
- SIM card details
- Base-station location data
- Geolocation information
- The list of applications installed on the device
- Network traffic broken down per application

That combination is more revealing than any single item. An installed-application inventory discloses a user's interests, the identity-linked services they use, workplace tooling, financial applications, and other personal choices. Layered with location data, persistent device and SIM identifiers, and traffic measurements, the result can support profiling or correlating a device with an individual.

## Prior research and a developer's own finding

The privacy dimension is not purely anecdotal. The source references work presented at ACM WiSec 2023 by researchers from the University of Edinburgh and Trinity College Dublin, which examined privacy data collection on Chinese-market Xiaomi, realme, and OnePlus handsets. One reported finding was that certain China Mobile components on some tested devices uploaded the installed-application list, though the researchers could not establish what the collected data was ultimately used for.

Separately, the TelemetryCleaner developer observed on an own OPPO handset that a preinstalled China Unicom component named SystemHelper read and uploaded geolocation, device and SIM identifiers, the installed-application list, and per-application traffic statistics.

What the available material does not provide is equally important: affected firmware builds, package versions, transmission endpoints, encryption state, retention periods, or proof that every listed model behaves the same way. The picture that emerges is consistent and plausible, but it is not a complete device matrix.

## What TelemetryCleaner actually does

TelemetryCleaner is positioned as a detection and remediation utility rather than an exploit or a privacy attack tool. Its workflow is deliberately simple:

1. Install the app and grant it elevated authorization through Shizuku (or Dhizuku for device-owner privileges).
2. Scan the device for known carrier telemetry components.
3. Review the system permissions each detected component requests.
4. Uninstall selected components.
5. Restore components later if the phone misbehaves.

The utility also handles multi-user setups, allowing components in the main Android user profile and in a system clone (secondary space) to be treated separately. An optional periodic check-and-remove routine is included, disabled by default.

Operationally, no Root and no bootloader unlock are required. On already-rooted devices, a Root mode is available so Shizuku can be skipped. For Android 11 and later, Shizuku can be started over wireless debugging, which removes the need to connect to a computer at all.

The removal model is the most reassuring part of the design. In non-Root mode, TelemetryCleaner uninstalls packages only for a targeted Android user profile, leaving the original APK in the read-only system partition intact. That is what makes restoration possible and keeps the change away from a permanent system-image modification. It also means the tool cannot necessarily clear every component — some resist removal through this path.

## Device and carrier coverage

The built-in detection catalog maps carrier components across a range of domestic Android brands:

| Brand | Operators covered |
|---|---|
| OPPO, OnePlus, realme | China Unicom, China Mobile, China Telecom |
| Xiaomi, Redmi, POCO | China Mobile, China Telecom |
| Huawei and legacy Honor | China Mobile, China Telecom |
| Honor | China Mobile, China Telecom |
| Meizu | China Mobile, China Telecom |
| vivo | China Mobile, China Telecom |
| First-generation RedMagic | China Telecom |

Some components receive additional protection from the operating system. The source specifically calls out `com.vivo.devicereg` on vivo and `com.oplus.olc` on ColorOS, which may need the device-owner privileges Dhizuku provides or a Root-mode session before they can be removed.

## Why carrier functions still matter

There is a legitimate side to this story. Operators do need to collect certain data for handset activation, network self-registration, and network operations, and stripping components out indiscriminately can break calling, activation, roaming, or network registration on affected handsets. The framing here is not that every catalogued telemetry function is malicious, but that a user cannot presently see what a component collects or ask for it to stop. TelemetryCleaner converts an opaque default into an informed choice: scan, read the permission list, remove the components whose behavior is unacceptable, and keep a restore route ready.

## Adoption and maturity

TelemetryCleaner launched on 11 November, and within a little over a month it had accumulated close to 3,800 GitHub stars. The project is free, released under the MIT license, and supports Android 10 and later. Rapid uptake this early says more about the demand for user control over preinstalled software than about the tool's long-term reliability, which is still being established across the wide device matrix its catalog targets.


#Android #TelemetryCleaner #PreinstalledApps #Privacy #Shizuku #CarrierTelemetry