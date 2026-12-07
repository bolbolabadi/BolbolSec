# Public Toolkit Enables Bootloader Unlocking and Rooting on the Realme C53

![Public Toolkit Enables Bootloader Unlocking and Rooting on the Realme C53](public-toolkit-enables-bootloader-unlocking-and-rooting-on-the-r-981866.png)

## Executive summary

A public GitHub-based toolkit presents an end-to-end method for unlocking the bootloader, installing root, and relocking a **Realme C53 (RMX3760)** smartphone. The device uses the **Unisoc T612** platform, and the toolkit attributes the unlock procedure to **CVE-2022-38694**, an existing SPRD/Unisoc bootloader-unlock bypass.

According to the supplied source, the unlock process and Magisk root have been verified on both **Android 14** and **Android 15**. **KernelSU LKM** reportedly works only on the listed Android 15 kernel because the Android 14 kernel enforces signed-module loading. The project also provides a documented route back to a stock, locked state by restoring both boot slots and issuing `fastboot flashing lock`, with a lower-level `miscdata` fallback if that command is unsupported.

This is more than a collection of rooting commands. It combines exploitation, flexible root options, and a re-securement procedure in one accessible package. That combination can benefit legitimate owners seeking control over their devices, but it also enables actors to bypass vendor controls and, when the relock procedure is used, remove the obvious signs of prior modification.

The real-world severity is assessed as **medium** based on the supplied evidence. The affected surface is a physical device that an attacker must possess, and the source shows no remote attack path, automated exploitation, or active abuse campaign. Conversely, the workflow appears technically complete, uses a known CVE rather than an unknown vulnerability, and can produce persistent privileged access.

## What the toolkit does

The project describes a complete workflow for the **Realme C53 (RMX3760)**:

1. Obtain or build the toolkit, including scripts and root-related artifacts.
2. Unlock the bootloader through the **CVE-2022-38694** path associated with SPRD/Unisoc devices.
3. Install one of the supported root configurations.
4. Optionally restore stock boot images, relock the bootloader, and return the device to a verified state.

The source identifies **Windows PC** or **Linux VM** support for the unlock stage because the listed `spd_dump.exe` utility runs on Windows. It also lists **Python 3.10+**, **ADB**, **Fastboot**, a data-capable USB cable, and a GitHub account for building a device-specific **kernelsu.ko** through GitHub Actions. A prebuilt Release ZIP is presented as an alternative that does not require a local Python setup.

The repository says its fork-generated GitHub release is a personal build that can be reused when the same device needs to be rooted again. That design is notable because it turns a one-time exploit into a reusable local setup workflow.

## Android 14 and Android 15 behavior

The supplied material differentiates behavior according to the installed kernel:

| Firmware and kernel | Bootloader unlock | Magisk | KernelSU LKM |
|---|---:|---:|---:|
| Android 15, `5.15.178-android13-8` | Reported working | Reported working | Reported working |
| Android 14, `5.4.254-android12-9` | Reported working | Reported working | Blocked by signed-module enforcement |

On Android 14, the source reports that `MODULE_SIG_FORCE=y` causes the kernel to reject unsigned modules with `Key was rejected by service`. Magisk remains available because that path uses patched boot images rather than a separately loaded unsigned module. For the listed Android 15 kernel, `MODULE_SIG_FORCE=n` allows the **KernelSU LKM** approach, while Magisk is also available.

These claims are internally consistent with the different kernel configurations shown in the source. They are nevertheless self-reported project results rather than findings independently confirmed by the supplied material.

## The relock capability matters

The relock procedure is a central part of the toolkit rather than an afterthought. The source reports that restoring the original stock images to both boot slots, running `fastboot flashing lock`, and rebooting produces these expected states:

- `ro.boot.flash.locked=1`
- `ro.boot.verifiedbootstate=green`
- `ro.boot.vbmeta.device_state=locked`

The need to restore both `boot_a` and `boot_b` is important. Leaving a patched image in either slot could cause Android Verified Boot to fail or prevent the device from returning cleanly to its locked state.

The source also documents a fallback for devices that answer `Not implement.` when asked to relock. It describes zeroing a 64-byte `miscdata` marker at offset `8192` with the same **CVE-2022-38694** toolchain. This is a low-level device-state modification and should not be treated as equivalent to an ordinary firmware update.

A successful relock can restore the normal Verified Boot state, but it does not erase every possible forensic trace. Device-specific artifacts, account compromise, application-level persistence, or changes outside the documented boot slots may remain. The source itself supports this distinction by focusing its restoration claims on stock boot images and the reported boot-state properties.

## Security implications for owners and organizations

### A bootloader lock is not a complete security boundary

The toolkit demonstrates that the OEM's locked-boot state may be bypassable on this platform. Root privileges can enable access to data and processes protected by normal application sandboxing, changes to system behavior, interception of credentials, and interference with device-management controls.

For an organization issuing company phones, the availability of a simple public workflow can undermine policies that treat an unlocked bootloader as grounds for blocking deployment. Mobile-device-management systems commonly use device integrity signals, but the source does not document how the affected **RMX3760** model is evaluated by any specific management product.

### Relocking can conceal prior modification

The ability to return Verified Boot to a green and locked state may complicate incident triage. A stock-looking boot state does not prove that the operating system, applications, accounts, or device-local storage were never altered while the bootloader was unlocked.

### The vulnerability remains a device-takeover primitive

CVE-2022-38694 is not presented here as a remote code-execution flaw. The described workflow requires physical possession, a USB connection, and device interaction. That materially limits scale compared with a wormable vulnerability. It does not eliminate insider abuse, resale-fraud scenarios, theft workflows, or risks after a device is taken over.

### Root access can outlive the rooting procedure

Even after the documented relock steps, an attacker may retain credentials, alter enrolled accounts, install persistent components, or replace files outside the boot images. Recovery therefore requires more than checking `verifiedbootstate=green`.

## Scope and evidence limitations

The explicitly identified target is the **Realme C53 (RMX3760)** with a **Unisoc T612** SoC. The repository description refers more broadly to other Realme devices, but the supplied context does not identify additional models whose support has been verified.

The source also contains future-dated verification and publication stamps, including **2026-08-02**, **2026-08-05**, and **2026-11-29**. Those dates are reproduced from the supplied material and should not be interpreted as independent confirmation of their accuracy or as a current timeline.

No OEM advisory, firmware update, Unisoc statement, coordinated-disclosure record, independent reproduction report, or observed exploitation campaign is included. The source therefore demonstrates a credible attack workflow, but it does not establish that Realme has shipped a fix, that affected devices remain vulnerable to every firmware revision, or that the exploit is being used in the wild.

## Expert insight

The meaningful development is the packaging of the complete lifecycle: unlock, root, and relock. Unlocking alone already changes the device's trust model, while rooting grants sustained privileged control. Relocking adds a security-evasion layer because it can restore the ordinary Verified Boot indicators that many users and automated checks rely on.

The Android 14 and Android 15 split also illustrates why root tooling must be assessed at the kernel level rather than by operating-system label alone. `MODULE_SIG_FORCE=y` blocks the described unsigned **KernelSU LKM** route, but it does not prevent the **Magisk** boot-patching route. A future firmware update that tightens module-signature enforcement would therefore remediate only one branch of the workflow unless the broader bootloader flaw is also addressed.

Finally, a locked bootloader should be treated as one signal within a layered device-integrity model. The strongest assurance combines a hardware-backed boot state, current security patches, protected management enrollment, application attestation, secure credential storage, and incident-response procedures capable of identifying changes that occurred before relocking.

[Full story](http://127.0.0.1:8090/en/writeup.php?slug=public-toolkit-enables-bootloader-unlocking-and-rooting-on-the-r-981866)

#Realme_C53 #RMX3760 #Unisoc_T612 #CVE-2022-38694 #BootloaderUnlock #MobileSecurity