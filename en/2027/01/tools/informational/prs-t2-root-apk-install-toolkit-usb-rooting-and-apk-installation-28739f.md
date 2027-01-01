# PRS-T2 Root & APK Install Toolkit: USB Rooting and APK Installation on Sony's E-Reader

![PRS-T2 Root & APK Install Toolkit: USB Rooting and APK Installation on Sony's E-Reader](prs-t2-root-apk-install-toolkit-usb-rooting-and-apk-installation-28739f.png)

## Overview

The **PRS-T2 Root & APK Install Toolkit** is a Python script collection published through the Sploitus exploit feed (listing: https://sploitus.com/exploit?id=128549FB-63D9-5037-B0FC-2F020CF17D17&utm_source=rss&utm_medium=rss). It targets one specific device build — the Sony PRS-T2 e-reader on firmware 1.0.03.09110 — and does two things: it obtains persistent root over a USB connection from a host machine, and it installs Android APK packages on a platform whose stock package manager no longer works.

The publication is an operator's README rather than a vulnerability advisory. The provided material contains no CVE identifier, no vendor statement, no patch reference and no root-cause analysis of the USB-handling defect the toolkit exercises. The core library appears in the README's repository map as `scripts/core/prs_t2_pwn.py`, described as the USB exploit core library; the defect itself is not characterised in the available text.

The README is bilingual. The substantive technical content in the extract is Japanese, with an English section that is truncated, so nuances specific to the English instructions could not be verified from this source.

## The three-stage chain

### Stage 1 — persistent root

`scripts/root/prs_t2_oneshot.py --root-only` is documented as the one-time setup step. According to the README it copies `/system/bin/sh` to `/system/bin/su` and applies `chmod 4755`, granting the setuid bit so root can be regained after a reboot. The documented success output includes a line reading `root: OK (/system/bin/su 4755)`.

Verification is a single command through the execution helper:

```bash
python3 scripts/core/t2_exec.py 'id'
# uid=0(root) gid=0(root) groups=...
```

### Stage 2 — command execution

- `scripts/core/t2_exec.py` runs one command per invocation, for example `python3 scripts/core/t2_exec.py 'ls -l /system/app'`.
- `scripts/root/usb_shell.py` provides a pseudo-interactive shell over USB.
- `scripts/root/start_httpd_shell.py` starts an HTTP command endpoint on the device; the README illustrates it with a POST request to the `/cgi-bin/sh` path on TCP port 8080. The source does not state whether that endpoint requires authentication.

### Stage 3 — APK installation

The README states plainly that `pm install` is broken on firmware 1.0.03.09110. The recommended installer therefore stages the APK into `/data/app` and reboots the reader, transferring the package over Wi-Fi and reporting progress back to the host over an HTTP callback (documented callback paths include `/t2/ready-0-1`, `/t2/download-ok` and `/t2/placed-45231123`). In the worked example the host side listens on TCP port 8901.

## Host requirements

| Component | Requirement per the README |
|---|---|
| Device | Sony PRS-T2 on firmware 1.0.03.09110 |
| Cable | USB **data** cable — charge-only cables do not work |
| Runtime | Python 3.8+ |
| Library | `pip install pyusb` |
| Metadata tool | `aapt` (`apt install aapt` on Debian-based systems, or `brew install android-sdk`) |
| Network | Wi-Fi only for the `t2_install.py` transfer path and the HTTP shell |

Device preparation is three steps: tap the screen to wake it, connect USB and choose 'No (charge only)' when the mode dialog appears so the reader does not mount as mass storage, and join Wi-Fi if the APK transfer path will be used.

## Usage walkthrough

Root once:

```bash
python3 scripts/root/prs_t2_oneshot.py --root-only
```

Install an APK with the recommended installer:

```bash
python3 scripts/install/t2_install.py /path/to/app.apk
```

Frequently used options:

```bash
# pin the host IP when auto-detection fails
python3 scripts/install/t2_install.py app.apk --host 192.168.1.50
# APK already on the device's SD card — no Wi-Fi transfer
python3 scripts/install/t2_install.py app.apk --device-path /sdcard/Download/app.apk
# print the plan without touching the device
python3 scripts/install/t2_install.py app.apk --dry-run
# adjust boot and hang timeouts
python3 scripts/install/t2_install.py app.apk --boot-wait 60 --hang-timeout 600
```

A documented run reports the APK path, byte size, package name, version, `minSdk` and transfer source before the device-side callback sequence, then waits for the reader to leave and re-appear on USB, and finally verifies the placed file size against the expectation and inspects `packages.xml`. The README's worked example uses `com.kobo.reader` version 4.28.15921 (code 15921, minSdk 10) and ends with a success message for that package.

## Advanced features

- **Batch install with a single reboot** — `scripts/install/install_apk_multi.py` takes repeated `--apk package=path` pairs: `python3 scripts/install/install_apk_multi.py --apk org.zeam=/path/Zeam.apk --apk com.kobo.reader=/path/Kobo.apk`.
- **System-app placement** — `python3 scripts/install/install_apk_multi_sys.py --system-apk com.android.vending=/path/PlayStore.apk` places the package on the system partition; the README explicitly frames this as surviving a factory reset.
- **HTTP shell** — `scripts/root/start_httpd_shell.py` exposes command execution over the network on port 8080.
- **Windows flasher** — the repository includes `tools/minimal-root-zeam/`, described as a flasher for Windows.
- **Pre-extracted binaries** — `firmware/p10root/` holds extracted system binaries.
- **Documentation set** — `docs/README_OVERVIEW.md`, `ROOT_GUIDE.md`, `APK_INSTALL_GUIDE.md`, `TECHNICAL_REFERENCE.md` (a USB protocol specification) and `TROUBLESHOOTING.md`.

## Failure modes the README documents

| Symptom | Documented remedy |
|---|---|
| `PRS-T2 not found` | Check the data cable, wake the screen, hold power for 10 seconds to reset |
| `trigger status != 0` | Hold power for 10 seconds to force a restart, then re-run (described as resolving most cases) |
| `script too large` | Handled automatically by `t2_install.py`; manual runs need a bootstrap pattern |
| Stalls at preflight | Verify Wi-Fi, allow port 8901 through the firewall, or use `--device-path` |
| APK transfer size mismatch | Lower to `--chunk-size 2048` and try a different cable |
| Package installed but not visible | Reboot manually with `python3 scripts/core/t2_exec.py 'reboot'` |

## Constraints and caveats

- The toolkit is narrow by design: the README names firmware 1.0.03.09110 in the title, in the prerequisites and in the backup image filename (`T2_NAND_dump_1.0.03.09110.dd`). No other firmware revision is claimed, and applicability to related Sony Reader models is not addressed.
- The platform is API Level 10 (Android 2.3.4); only APKs with `minSdkVersion <= 10` can be installed.
- The README warns that the procedure can brick the device and recommends a full NAND backup beforehand.
- The documented troubleshooting patterns — forced restarts, chunk-size reduction, bootstrap workarounds — suggest the chain is timing- and size-sensitive. The source quantifies no reliability figure.

## Defensive relevance

The README doubles as an indicator list. A rooted unit may show `/system/bin/su` with mode 4755, unexpected packages or size mismatches under `/data/app`, unexpected entries in `packages.xml`, or a listener on TCP 8080. On the host side, a Python process loading `pyusb` and enumerating the reader, or outbound traffic to port 8901 during an install, are visible artefacts.

Two persistence properties deserve emphasis for anyone inventorying this hardware: a setuid `su` binary that survives reboot, and system-partition APK placement that the README describes as surviving a factory reset.

## How it compares

The only comparison the provided material supports is internal: the toolkit exists because `pm install` does not work on this firmware, and `t2_install.py` is recommended over the lower-level `/data/app` scripts because it adds HTTP-callback progress reporting and automatic handling of the script-size limit. The README does not benchmark this toolkit against any other PRS-T2 rooting project, and the source provides no data on success rates, speed or compatibility with alternative approaches.

## What the source does not establish

The technical nature of the USB flaw, whether other firmware builds are affected, exploit reliability, whether the port-8080 endpoint is authenticated, the USB vendor and product identifiers needed for endpoint detection, and whether any vendor response occurred are all absent from the provided context. The record's own timestamp reads 2027-01-01, which is almost certainly a feed or record artefact; the true publication date is unknown.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=prs-t2-root-apk-install-toolkit-usb-rooting-and-apk-installation-28739f)

#PRS_T2 #Sony_Reader #Android_Rooting #USB_Exploit #eReader_Security #Mobile_Security