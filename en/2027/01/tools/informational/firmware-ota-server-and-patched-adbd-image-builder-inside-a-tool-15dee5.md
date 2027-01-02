# Firmware OTA Server and Patched ADBd Image Builder: Inside a Toolkit for Auditing Embedded Update Chains

![Firmware OTA Server and Patched ADBd Image Builder: Inside a Toolkit for Auditing Embedded Update Chains](firmware-ota-server-and-patched-adbd-image-builder-inside-a-tool-15dee5.png)

## What the toolkit is

Among the exploit and research publications indexed by Sploitus is a package titled *Firmware OTA Server and Patched ADBd Image Builder for Embedded Device*, listed at https://sploitus.com/exploit?id=ABCCEBCA-8582-5F01-B342-892CEDA54D69&utm_source=rss&utm_medium=rss. It is not a CVE report and no vulnerability record is linked to it; the accompanying risk metadata scores technical risk at 0/100 explicitly because there is "no vulnerability records linked — nothing to score," and overall severity is informational.

What the publication actually delivers is a small, self-contained **firmware update-chain research toolkit**: a local OTA delivery server, a set of Python builders that reconstruct and repack an official vendor OTA image, a one-instruction binary patch for `adbd`, and documentation covering findings, reproduction and rollback. The research target is the Youdao (NetEase) Dictionary Pen **YDPX8-1 / Y18**, on system version **4.61.2** with the official full OTA **99.99.91** as the baseline. The researcher reports obtaining persistent ADB root, verified on one device and one firmware family.

## Repository components

The published package is organised as documentation, tooling, sanitised examples and evidence:

| Path | Role |
|---|---|
| `docs/FINDINGS.md` | Full technical report: OTA trust, installer execution chain, `adbd` disassembly, v1–v5 comparison |
| `docs/REPRODUCE.md` | Steps to build from the official full package, stand up a local OTA environment, test and clean up |
| `docs/ROLLBACK.md` | How to restore the official state and remove the persistent root, including limitations |
| `tools/patch_adbd.py` | Strictly validates the stock `adbd` and writes the correct NOP |
| `tools/build_root_ota.py` | Builds the final image and OTA response directly from the official 99.99.91 full package |
| `tools/extract_stock_rootfs.py` | Extracts the `system_a` EROFS from the official package using known offsets |
| `tools/ota_server.js` | Local OTA lab server: HTTPS API plus Range-based firmware download |
| `tools/gen-cert.js` | Generates a temporary self-signed certificate for the local lab |
| `examples/` | Sanitised official response, final response and the official package manifest |
| `evidence/` | Sanitised execution logs and `adbd` disassembly excerpts |

## Why the tool works: the installer is root

The mechanism the toolkit exploits is a trust-chain gap, not a memory-safety bug. According to the source, the OTA update path executes `update_engine` from `install.img` **as root**. The researcher never modifies the official EROFS rootfs; instead, two file data regions inside `install.img` within the OTA package are replaced:

1. `/update_engine` is swapped for a wrapper script, while the genuine `update_engine` is stashed in the same image in the `/hpatchz` slot.
2. The wrapper writes a patched `/usr/bin/adbd` and a boot hook into `/userdisk/skip_re`, then hands control back to the original `update_engine`, so the device completes an apparently normal upgrade and reboot.
3. Persistence comes from the vendor's own boot script `/etc/init.d/S99_run_test_scripts`, which on every start executes `/userdisk/skip_re/skip_login.sh`. That hook bind-mounts the patched binary over `/usr/bin/adbd` and launches it.

Because the artefacts live on the writable user data partition and the trigger is a production init script, the change survives reboots and, per the tested path from 99.99.91 to 99.99.95, a subsequent official OTA upgrade. The signed rootfs stays byte-identical, which is precisely why rootfs integrity mechanisms such as dm-verity do not catch it.

## The single-instruction `adbd` patch

The authentication bypass is one instruction change. At **file offset `0xDA54`** (virtual address `0x1DA54`) the branch `beq 0x1dbcc` that gates the ADB authentication path is replaced with the ARM NOP encoding `00 f0 20 e3`.

The source documents an instructive near-miss: earlier iterations (v3 and v4) patched offset `0xDA64` instead, which is `movt r1, #2` loading the `"tcp:"` service string. That 16-byte error broke network ADB service matching rather than disabling authentication, producing the misleading symptom of "hook executed but ADB still asks for a password."

| Decimal | File offset | Actual instruction | Effect |
|---:|---:|---|---|
| 55908 | `0xDA64` | `movt r1, #2 "tcp:"` | v3/v4 wrote NOP here, breaking `tcp:` service matching |
| **55892** | **`0xDA54`** | **`beq 0x1dbcc`** | **Correct authentication branch, the position that needs the NOP** |

A second self-inflicted failure was a stale bind mount left behind by v3, which made `/usr/bin/adbd` already resolve to the wrong file on the next run (`bind_fail`). Both issues are corrected in the final v5 build.

## Installation and prerequisites

The publication ships as source, not as a packaged release, and the context contains no tagged version or dependency manifest. The tooling is written in Python (`patch_adbd.py`, `build_root_ota.py`, `extract_stock_rootfs.py`) and Node.js (`ota_server.js`, `gen-cert.js`); the source does not document required runtime versions or third-party packages. Reproduction steps are described in `docs/REPRODUCE.md`, which covers building from the official full package, setting up the local OTA environment, testing and cleanup. Exact command invocations are not reproduced in the material available here and are not invented below.

## Usage walkthrough as documented

The pipeline, as described by the source, runs in four stages:

1. **Extract the baseline.** `tools/extract_stock_rootfs.py` pulls the `system_a` EROFS out of the official full package using known offsets.
2. **Patch `adbd`.** `tools/patch_adbd.py` validates the stock binary strictly and applies the NOP at `0xDA54`.
3. **Build the image and response.** `tools/build_root_ota.py` produces the final image and OTA response from the official 99.99.91 full package plus the official response and the stock `adbd`.
4. **Serve it locally.** `tools/gen-cert.js` creates a temporary self-signed certificate and `tools/ota_server.js` provides an HTTPS API with Range-based firmware download for the lab environment.

Verification after reboot uses ordinary `adb` against both channels (serial numbers and IPs are placeholders in the source):

```text
$ adb -s <PEN_SERIAL> shell id
uid=0(root) gid=0(root) groups=0(root)
$ adb -s <PEN_IP>:5555 shell id
uid=0(root) gid=0(root) groups=0(root)
$ adb -s <PEN_SERIAL> shell md5sum /usr/bin/adbd /userdisk/skip_re/adbd
1a85dfde9484342da063892d4210fb85  /usr/bin/adbd
1a85dfde9484342da063892d4210fb85  /userdisk/skip_re/adbd
$ adb -s <PEN_SERIAL> shell grep /usr/bin/adbd /proc/mounts
/dev/mmcblk0p15 /usr/bin/adbd ext4 rw,relatime 0 0
```

## Notable engineering details

The final build is more defensive than a naive binary swap:

- The correctly patched `adbd` is gzip-compressed and embedded at a **16 KB offset inside the wrapper script** at packaging time.
- At install time the wrapper verifies the MD5 of the decompressed result against `1a85dfde9484342da063892d4210fb85`, falling back to a locally copied path only if that check fails.
- `build_root_ota.py` is reported to regenerate a **byte-identical** image (MD5 `bd12164cfc...`) from the official full package plus the official response plus the stock `adbd`, and to produce a response identical to the one actually used.
- Only **segment 0** of the OTA package differs from the official build; segment 12 MD5 `851e1d4b43c3c0272c63cb672a03eac8` matches the vendor package exactly.

Reference fingerprints from the source:

| Item | Value |
|---|---|
| Baseline OTA / system | `99.99.91` / `4.61.2` |
| Final tested build | OTA `99.99.95`, `deltaID=38389712` |
| Final image size | 1,360,312,332 bytes |
| Final image MD5 | `bd12164cfcb3c353df0885dfc0c1b05b` |
| Final image SHA256 | `5b29a2a529e0045f3a0a1e78b135f36610b152c14c4a5c4c4a76eeebdd049cd3` |
| Segment 0 MD5 | `3cdfcdfbbd039600a85cd789f5d805c0` |
| Segment 12 MD5 | `851e1d4b43c3c0272c63cb672a03eac8` (matches official) |
| Stock `adbd` MD5 | `fc06c81e38a9ca2a72d41d2abba84e8b` |
| Patched `adbd` MD5 | `1a85dfde9484342da063892d4210fb85` |
| Stock `update_engine` MD5 | `a8c2e40317949c56bb17dcf908da5363` |
| Official baseline image MD5 | `06a20f40f791a0035d8675e16005f273` |
| Official baseline image SHA256 | `c98b54eb4ef5b4b1773a4598653caee6099b3f163909e6ec39be32a984e0ba3d` |

Those fingerprints double as triage indicators: a hash mismatch on `/usr/bin/adbd`, a bind mount over `/usr/bin/adbd` sourced from the userdata block device, or the presence of `/userdisk/skip_re` and `/userdisk/Music/yd_v5_hook.log` are all consistent with this persistence model.

## What the package does not establish

The evidence is deliberately bounded, and several questions remain open in the source:

- Verification was performed on **one device and one firmware version**; behaviour on other Youdao models, other Y-series hardware or later firmware is not established.
- The tooling demonstrates a local OTA environment, but the source **does not state** whether the device accepted a self-signed certificate outright, whether pinning was bypassed, or whether package signature verification was absent or merely satisfied. Why the modified `install.img` was accepted is unknown from this context.
- No CVE, vendor acknowledgement or patch status is provided; whether Youdao has remediated the issue is unknown.
- Serial numbers and IPs in the README are placeholders and the evidence bundle is described as redacted.

## How it compares

The source does not benchmark this toolkit against other OTA tooling, rooting frameworks or firmware analysis suites, so no comparative performance or capability claims are made here. The one distinguishing property the material does support is architectural: the approach leaves the signed rootfs untouched and achieves persistence through the vendor's own writable-partition init hook, which is a different trade-off from modifying system partitions in place.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=firmware-ota-server-and-patched-adbd-image-builder-inside-a-tool-15dee5)

#Firmware_OTA #ADBd #Embedded_Security #Update_Chain_Security #Android_Security #Security_Research