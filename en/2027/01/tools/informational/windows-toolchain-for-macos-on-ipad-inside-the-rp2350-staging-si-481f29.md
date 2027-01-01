# Windows Toolchain for macOS on iPad: Inside the RP2350 Staging, Signing and Boot Workflow

![Windows Toolchain for macOS on iPad: Inside the RP2350 Staging, Signing and Boot Workflow](windows-toolchain-for-macos-on-ipad-inside-the-rp2350-staging-si-481f29.png)

## What this toolchain is

The Windows toolchain for [nfzerox/macOSOniPad](https://github.com/nfzerox/macOSOniPad) is a deployment, personalization, flashing and boot utility set for running bare-metal macOS — referred to in the project documentation as *macOS Golden Gate 27* — on A12X and A12Z iPad Pro hardware, alongside an untouched stock iPadOS installation.

It is not a vulnerability disclosure and it ships no CVE. It is a Windows 10 / 11 front end for an existing upstream research project, and the source material is the project's own README (English, with a `README.zh-CN.md` translation). That distinction matters for how the tool should be read: the documentation describes *how to operate the pipeline*, not *why the pipeline is possible*. The underlying boot-chain primitive that makes the workflow viable is not described in the supplied material at all.

What the documentation does establish is a clean architectural split that is the real engineering contribution here — and the reason the tool is worth analysing as a security utility rather than as a headline.

## Architecture: two phases with different trust requirements

The toolchain divides the process into a one-time, iPad-independent phase and a per-device, Windows-native phase.

### Phase 1 — Generic per-board system staging (one-time, no iPad attached)

Three upstream steps in `macOSOniPad` depend on proprietary Apple tooling that has no Windows or Linux equivalent:

- Sealing the AuthAPFS `SystemCryptex` (`os.dmg` plus a 208-byte Merkle `root_hash`) using `/System/Library/Filesystems/apfs.fs/Contents/Resources/apfs_prepare_cryptex`
- Mounting `RestoreRamDisk.dmg` read-write via `hdiutil` to inject `ipad_ramdiskd`
- Compiling 30+ Objective-C, Swift, Metal and DriverKit shims against Apple's macOS and iPhoneOS SDKs, then bundle-sealing the result with `/usr/bin/codesign`

The property the README emphasises is that none of these outputs embed device-specific material — no ECID, no serial number, no personal APTicket. A script named `export-mac-bundle.sh` produces a generic board bundle:

```bash
# One-time staging on any borrowed or cloud-rented Apple Silicon Mac
./export-mac-bundle.sh
```

Because the artifact is device-independent, it can be generated once per `BOARD` code and reused by every owner of a matching configuration, without the target iPad ever being connected to the generating Mac.

### Phase 2 — Device-facing flashing, signing and boot (native Windows)

Every step that touches the iPad runs on Windows 10 / 11:

- Flashing `usbliter8-t8027` firmware to an RP2350 board, or compiling it locally against pinned Arm GCC `15.2.rel1`
- Fetching the device's live Apple TSS `apticket.im4m` directly from Apple's servers, without downloading a full IPSW
- Personalizing all IMG4 payloads — `iBEC`, `DeviceTree`, `TrustCache`, `KernelCache` (including non-64-byte-aligned LZFSE padding), six coprocessor firmwares, and `Multitouch.img4` for touchscreen and Apple Pencil — through Windows `ipsw.exe`
- Streaming the split dual-boot APFS volumes (`Macintosh HD`, `Data`, `Preboot`, `VM`) over USB through Apple Mobile Device Service, using `usbmuxd` on TCP `127.0.0.1:27015` — the README states no `iproxy` is required, and stock iPadOS is left untouched
- Staging NVMe `fsboot` onto `Preboot` and flashing the standalone RP2350 USB-stick firmware, so a prepared device can boot macOS without any PC or Mac attached

The documentation does not print full command lines with flags for the personalization or flashing stages; it names the components and the transport endpoint. Anyone reproducing the workflow should take the exact invocations from the upstream repository rather than infer them.

## Supported hardware and BOARD codes

The README supplies an explicit lookup table and warns emphatically that bundles must not be mixed across different `BOARD` codes: screen size, cellular capability, and the 1 TB (6 GB RAM) versus 64/256/512 GB (4 GB on 2018 A12X) distinction change DRAM training in `iBSS`/`iBEC`, `DeviceTree` hardware nodes, touchscreen firmware, and audio/Wi-Fi tunings. Storage tiers within a model, however, share the same `BOARD`.

| Model | SoC | Connectivity | Storage / RAM | Product ID | BOARD |
| :--- | :--- | :--- | :--- | :--- | :--- |
| iPad Pro 11" (2nd gen, 2020) | A12Z | Wi-Fi | All tiers (6 GB) | `iPad8,9` | `j417` |
| iPad Pro 11" (2nd gen, 2020) | A12Z | Wi-Fi + Cellular | All tiers (6 GB) | `iPad8,10` | `j418` |
| iPad Pro 12.9" (4th gen, 2020) | A12Z | Wi-Fi | All tiers (6 GB) | `iPad8,11` | `j420` |
| iPad Pro 12.9" (4th gen, 2020) | A12Z | Wi-Fi + Cellular | All tiers (6 GB) | `iPad8,12` | `j421` |
| iPad Pro 11" (1st gen, 2018) | A12X | Wi-Fi | 64/256/512 GB (4 GB) | `iPad8,1` | `j317` |
| iPad Pro 11" (1st gen, 2018) | A12X | Wi-Fi | 1 TB (6 GB) | `iPad8,2` | `j317x` |
| iPad Pro 11" (1st gen, 2018) | A12X | Wi-Fi + Cellular | 64/256/512 GB (4 GB) | `iPad8,3` | `j318` |
| iPad Pro 11" (1st gen, 2018) | A12X | Wi-Fi + Cellular | 1 TB (6 GB) | `iPad8,4` | `j318x` |

The row for the iPad Pro 12.9" (3rd gen, 2018), A12X, Wi-Fi is truncated in the supplied excerpt, so its product identifier and `BOARD` code cannot be stated here.

Host and accessory prerequisites named in the documentation: Windows 10 or 11, an RP2350 development board, an Apple Silicon Mac (borrowed or cloud-rented) only for the one-time bundle generation, network access to Apple's TSS endpoint, and Apple Mobile Device Service installed on the Windows host.

## Notable advanced features

**Per-board artifact reuse.** The single most consequential design decision is that the hardest engineering — SDK compilation, codesign sealing, cryptex preparation — happens once per `BOARD` code and is then shareable. The documentation treats this as a convenience; from an assurance standpoint it is a distribution channel for pre-built boot artifacts.

**Live ticket retrieval without a full IPSW.** Pulling `apticket.im4m` straight from Apple's TSS removes the bandwidth and storage cost of full firmware images and shortens the operator loop.

**No `iproxy` dependency.** The pipeline reaches the device through Apple Mobile Device Service and `usbmuxd` on `127.0.0.1:27015`, which removes a common moving part from Windows-based Apple device workflows.

**Offline standalone boot.** Reflashing the RP2350 into a USB-stick form factor means the device can be booted into the alternate OS with no computer present. Combined with untouched stock iPadOS volumes, the documentation implies the modification is not necessarily visible during ordinary device use.

**Explicit hardware gating.** The `BOARD`-code discipline in the README is, in effect, a compatibility contract that prevents a mismatched bundle from being applied to a device with different DRAM training or hardware nodes.

## How it compares to the alternatives

The supplied material supports only a narrow comparison. The upstream project is macOS-hosted; this toolchain is the Windows-native counterpart that moves the device-facing half of the workflow off Apple hardware. Its distinguishing claim is that the Apple-only steps have been isolated into a single generic staging phase, so a Windows operator never needs a Mac attached to the target iPad. The documentation also positions it against the usual Apple-device-on-Windows plumbing by eliminating `iproxy` in favour of the stock Apple Mobile Device Service stack. No comparison with other boot-chain research tooling, and no performance or reliability figures, are present in the source.

## Limits and unknowns

- No vulnerability identifier, vendor acknowledgement or coordinated-disclosure record accompanies the project.
- The exploit primitive, the affected boot stage, and whether the effect is persistent are not described in the README.
- No statement of which iPadOS or firmware versions the target devices must run, or whether the technique is version-constrained.
- No integrity, attestation or detection guidance is offered.
- The README's claims about macOS "Golden Gate 27" behaviour and completeness are self-reported by the project and unverified in this material.
- Command-level detail for the `ipsw.exe` personalization and RP2350 flashing stages is not included in the excerpt.

The workflow's reliance on Apple's TSS issuing a personalized ticket implies that the APNonce/generator constraint is either satisfied or bypassed beneath the components being personalized. That is an inference from the pipeline's structure, not a claim made by the source.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=windows-toolchain-for-macos-on-ipad-inside-the-rp2350-staging-si-481f29)

#macOSOniPad #iPadOS #boot_chain #RP2350 #firmware_flashing #security_tooling