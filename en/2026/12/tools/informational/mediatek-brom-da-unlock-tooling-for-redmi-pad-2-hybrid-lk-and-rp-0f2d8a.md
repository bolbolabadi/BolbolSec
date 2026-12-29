# MediaTek BROM DA Unlock Tooling for Redmi Pad 2: Hybrid LK and RPMB State Forging

![MediaTek BROM DA Unlock Tooling for Redmi Pad 2: Hybrid LK and RPMB State Forging](mediatek-brom-da-unlock-tooling-for-redmi-pad-2-hybrid-lk-and-rp-0f2d8a.png)

The tooling reviewed here is the research package listed on Sploitus as D05722C9-3406-5A8F-B620-509FD2E0E7D2. Its README documents a Redmi Pad 2 (codename `taiko`, model `25040RP0AE`) bootloader-unlock method that avoids Xiaomi's official Mi Unlock signature, plus a Magisk root path and debloat lists. This is not a vendor advisory and no CVE is attached; the listing is best treated as a tool-and-method write-up whose reproducibility depends on the operator supplying firmware and a MediaTek Download Agent from their own device.

## At a glance

| Item | Detail |
|---|---|
| Target | Redmi Pad 2 (`25040RP0AE`, `taiko_eea`) |
| SoC | MediaTek MT6789 / MT8781V, 8 cores (2× A76 2.2 GHz + 6× A55 2.0 GHz) |
| Firmware | HyperOS 3 `OS3.0.304.0.WOVEUXM` / `BP2A.250605.031.A3`, Android 16, SPL 2026-10-01 |
| Storage and slots | 8 GB RAM / 256 GB, A/B slots, demonstrated boot slot `_b` |
| Reported unlock state | `fastboot getvar unlocked` = `yes`, `oem lks` = 0, `ro.boot.flash.locked=0`, `verifiedbootstate=orange` |
| Root | Magisk v31.1 on patched `vendor_boot_b` |
| Distribution | Text-only scripts, reports and instructions; no Xiaomi/MediaTek binaries, firmware images, APKs or decompiled listings |
| Vulnerability record | None in the supplied context; source metadata severity informational |

## What the package provides

The package is not a single binary. It is a set of scripts, reports and instructions with four functional parts:

- `scripts/unlock/scripts/build_hybrid_lk.py` builds the 4 MiB hybrid `lk_b` container.
- `scripts/unlock` is the pre-authentication DA exploit harness used to write `lk_b` and `seccfg`; it requires a MediaTek DA obtained from the operator's own firmware.
- A `seccfg` state-3 block and a UFS RPMB record are used to forge the lock state.
- A Magisk v31.1 root path patches `vendor_boot_b`, and debloat/minimal-Google app lists target EEA firmware.

The README explicitly states that no Xiaomi or MediaTek binaries, firmware images, APKs or decompiled listings are shipped. The repository references `docs/legal.md` for legal constraints.

## How the boot-chain bypass is constructed

### 1. Preloader scope

According to the README, the stock October-2026 preloader verifies only the `bl2_ext` sub-image inside the certificate chain of the selected `lk` slot, then jumps to it. The `bl2_ext` component, running as LK-as-BL2-EXT at EL3, is responsible for finding, verifying and loading the `lk` sub-image inside the same partition. That division of responsibility is the opening: the preloader does not cover the full slot contents.

### 2. Old versus new bl2_ext parser behavior

The April-2026 `bl2_ext` from `OS3.0.5.0` reportedly rescans the raw cert2 payload instead of rebasing its field parser onto the signed TBS after RSA verification. It therefore encounters attacker-prepended override hashes `.2.4`/`.2.1` before the legitimate ones, an `earth-sbc-bypass`-style parsing issue, and accepts a modified `lk` carrying an override cert2 block from `lk-unlock`. The October-2026 `bl2_ext` fixes this by rebasing to the signed TBS, ignoring the override block, and rejecting the patched `lk`, which the source says produces a boot loop.

### 3. Hybrid lk container

The workaround is a 4 MiB composite container: a patched October-2026 `lk` with Xiaomi's RSA modulus replaced by the researcher's key plus an override cert2, the genuine April-2026 `bl2_ext` group, and the remaining October-2026 sub-images. The stock preloader accepts the genuine old `bl2_ext`; the old `bl2_ext` accepts the patched `lk`; the patched LK then runs under the researcher's key. The build helper is identified at `scripts/unlock/scripts/build_hybrid_lk.py`.

### 4. Lock state across seccfg and RPMB

LK computes `resolved = (seccfg_state == rpmb_state) ? state : 4`, and the device is considered unlocked only when `resolved == 3`. Two stores must therefore agree:

- A `seccfg` block carries `lock_state` at offset `+0xc` with a SEJ/HACC digest at `+0x1c`.
- A UFS RPMB record at base block `0xffe0` contains magic `Jz8PNRUF` at `0xffe0`, a little-endian 32-bit `sig_len=256` at `0xffe1`, and a 256-byte RSA signature at `0xffe2` over the PKCS#1 v1.5 type-1 padded base64 token returned by `fastboot oem get_token`.

The source states that the `cold_verify` path checks only TLV tag 2, which covers CPUID and a UFS hash. That makes the binding per unit rather than portable across devices.

### 5. Writing and root path

The `lk_b` and `seccfg` artifacts are written through the pre-authentication DA exploit harness at `scripts/unlock`. The RPMB signature is installed either through temporary root using the `LSPrivilege` primitive with the `rpmb_bsg` helper, or through the patched LK itself; the README points to RUNBOOK §A, but the supplied excerpt is truncated at that point. Root is achieved with Magisk v31.1 on a patched `vendor_boot_b`, not `boot`, which the source associates with the RAM disk living in `vendor_boot` on this platform.

## Installation and configuration status

The supplied README does not publish a package-manager installation procedure, a dependency list, or an exact CLI invocation for `build_hybrid_lk.py`; only the script path is given. The build helper is a Python script by filename, but the source does not state an interpreter version or dependencies. The repository is text-only, so firmware, APKs and the MediaTek DA must be obtained independently by the operator. No configuration file or environment variable is described.

A working setup therefore depends on the following, as stated or implied by the README:

- The exact device model and firmware baseline, including the April-2026 `OS3.0.5.0` `bl2_ext` component used in the hybrid container.
- A MediaTek DA from the operator's own firmware.
- USB access in the pre-boot BROM/preloader download mode.
- The pre-authentication DA exploit harness under `scripts/unlock`.
- The hybrid LK build helper and an RPMB installation path, either temporary root with `LSPrivilege` and `rpmb_bsg` or the patched LK route described in RUNBOOK §A.
- Magisk v31.1 and a patched `vendor_boot` image for root.

## Usage commands present in the source

The excerpt does not contain a complete unlock command sequence. It contains these fastboot primitives and verification outputs:

```bash
fastboot getvar unlocked
fastboot oem get_token
```

Reported post-unlock values are `yes` for `fastboot getvar unlocked`, `oem lks` = 0, `ro.boot.flash.locked=0`, and `verifiedbootstate=orange`. The RPMB signature is computed over the token returned by `fastboot oem get_token`. The build step is identified by the path `scripts/unlock/scripts/build_hybrid_lk.py`; the source excerpt does not show its exact invocation, so no command line is reproduced here.

## Advanced features

- Hybrid container construction that imports a genuine April-2026 `bl2_ext` into an otherwise October-2026 `lk` slot, turning parser behavior into a signed-component downgrade primitive.
- Dual-store lock-state forgery that requires agreement between `seccfg` and RPMB, with a `cold_verify` path that the source says checks only TLV tag 2.
- RPMB signature installation through either temporary root or the patched LK itself.
- Root through `vendor_boot` rather than `boot`, matching the platform's RAM disk placement.
- Debloat and minimal-Google app lists for EEA firmware.

## Comparison with alternatives

Only two comparisons are supported by the supplied context. Against Xiaomi's official Mi Unlock flow, the source claims no Mi account, no 168-hour waiting period, and no Xiaomi-signed unlock token. Against a conventional Magisk installation, this root path patches `vendor_boot` rather than `boot` on the Redmi Pad 2. The context does not name or benchmark other BROM exploit frameworks, so a broader comparison would be speculation.

## Limits and risk assessment

The method is local and physical-presence oriented; nothing in the source suggests remote reachability. The MediaTek DA vulnerability being leveraged is not named, and no CVE is cited for it in the provided context. The RPMB token is bound to the unit's CPUID and UFS hash, so artifacts are not trivially portable between devices. The technique also depends on the older April-2026 `bl2_ext`; the October-2026 version rejects the naive patched `lk`. A permanently orange verified-boot state is commonly associated with degraded Play Integrity and DRM attestation, though the source does not quantify those effects.

The listing carries a 2026-12-26 timestamp, a technical score of 0/100, an editorial score of 42/100, and severity informational. The zero technical score reflects the absence of linked vulnerability records rather than a finding that the technique is harmless. Vendor confirmation of the preloader scoping, `bl2_ext` parser behavior, `cold_verify` TLV handling, and `seccfg`/RPMB layout is absent. The README is truncated at the RUNBOOK reference, and the XDA and Reddit discussion threads were not available for review here. No in-the-wild abuse or victim reports appear in the supplied context.

## Expert insight

The reusable lesson is not the device-specific unlock but the downgrade pattern: a signed older sub-image is imported into current firmware to bypass a parser fix, while the preloader checks only that sub-image and not the full slot. That pattern is more significant than the individual Redmi Pad 2 result. However, without MediaTek or Xiaomi confirmation or independent reproduction, it remains an unverified research claim. The toolkit is deliberately incomplete, since it omits the proprietary DA and firmware, and its RPMB binding makes it per-device work rather than a portable unlock. Defenders should focus on anti-rollback for `bl2_ext`, full-slot preloader verification, and complete token validation in `cold_verify`.

## Recommendations

- Treat the README as unverified research until MediaTek or Xiaomi confirms the described boot-chain behavior.
- For lab analysis, use owned hardware, review the scripts before execution, and verify artifact provenance.
- Preserve stock firmware and recovery images, and document the April-2026 `bl2_ext` dependency.
- Expect an orange verified-boot state and possible Play Integrity or DRM attestation impact.
- Do not assume cross-unit portability because the RPMB token is bound to CPUID and UFS hash.
- Track vendor hardening around `bl2_ext` anti-rollback, preloader full-slot verification, and `cold_verify` token validation.
- For production devices, use official unlock channels rather than a research exploit path.

## Sources

- [Sploitus listing D05722C9-3406-5A8F-B620-509FD2E0E7D2](https://sploitus.com/exploit?id=D05722C9-3406-5A8F-B620-509FD2E0E7D2&utm_source=rss&utm_medium=rss)
- [XDA — Redmi Pad 2 (taiko) unlock guide](https://xdaforums.com/t/guide-redmi-pad-2-taiko-free-bootloader-unlock-without-xiaomis-signature-no-mi-account-no-168h-wait.4815106/)
- [Reddit r/redmipad post](https://www.reddit.com/r/redmipad/comments/1yudv59/guide_free_bootloader_unlock_for_redmi_pad_2/)
- [Reddit r/XiaomiGlobal post](https://www.reddit.com/r/XiaomiGlobal/comments/1yudxk8/guide_free_bootloader_unlock_for_redmi_pad_2/)

[Full story](https://bolbolabadi.ir/en/tool.php?slug=mediatek-brom-da-unlock-tooling-for-redmi-pad-2-hybrid-lk-and-rp-0f2d8a)

#MediaTek_BROM #Bootloader_Unlock #Android_Security #Redmi_Pad_2 #RPMB #Security_Research