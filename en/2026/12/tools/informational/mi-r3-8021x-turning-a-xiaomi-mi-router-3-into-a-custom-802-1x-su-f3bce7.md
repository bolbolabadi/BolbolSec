# mi-r3-8021x: Turning a Xiaomi Mi Router 3 into a Custom 802.1X Supplicant Gateway

![mi-r3-8021x: Turning a Xiaomi Mi Router 3 into a Custom 802.1X Supplicant Gateway](mi-r3-8021x-turning-a-xiaomi-mi-router-3-into-a-custom-802-1x-su-f3bce7.png)

## Overview

mi-r3-8021x is a published toolkit built around a single, narrow goal: make a Xiaomi Mi Router 3 (R3) authenticate to an 802.1X-protected wall port on behalf of every device behind it, so that a shared room reaches the network through one set of credentials instead of one client per machine. The project is distributed as a Chinese-language README with an accompanying repository tree, surfaced through a Sploitus listing dated 2026-12-28 at https://sploitus.com/exploit?id=003C2689-C845-535F-A9C5-440DC3B11638.

What makes it interesting as a security tool is not the router work — it is the supplicant. The author states that `wpa_supplicant` cannot be configured to satisfy the target authenticator, and therefore wrote an EAPOL state machine from scratch in C, cross-compiled it for a MIPS target without a floating-point unit, and shipped the deployment and verification tooling alongside it.

### Target hardware profile

| Item | Value as documented |
|---|---|
| Device | Xiaomi Mi Router 3 (R3) |
| SoC | MT7620A, MIPS 24KEc V5.0, no FPU |
| Wireless | 2.4 GHz via the SoC radio (`platform/10180000.wmac`); 5 GHz via a separate MT76x2E card at PCI `01:00.0` (802.11ac) |
| Build target | `mipsel_24kc` / `mipsel-linux-musl` |
| Storage | NAND with dual images: kernel0/1, rootfs0/1 and an overlay |
| Firmware | x-wrt 26.10 (OpenWrt-derived) |
| Management | `192.168.15.1`, root password set during flashing |
| Authentication port | `eth0.2` — switch port 0, the blue WAN jack |

The stated protocol precondition is plain 802.1X with EAP-MD5, where the authenticator solicits identity roughly every 30 seconds and no vendor-specific keepalive is required from the client.

## What ships in the repository

```
mi-r3-8021x/
├── firmware/     dev image + x-wrt images (not committed)
├── flash/        one-shot injection chain to enable SSH
├── authd/        the 802.1X client (core component)
├── tools/        SSH helpers, reboot verification, host-side EAPOL probe
└── backup/       per-device partition dumps (not committed)
```

Three directories are deliberately excluded from the repository and must be reconstructed by the user: `firmware/` (large binaries that the author considers unsuitable for redistribution), `backup/` (contains device-private data such as MAC addresses and Factory calibration, and is the only pre-flash safety net), and the two credential files `authd/local.env` and `tools/router.env`, which are supplied only as `.example` templates. The README explicitly notes that values such as `X-WRT_xxxx`, `172.18.x.y` and `28:6c:07:xx:xx:xx` are redacted placeholders.

## The design problem: a second challenge that stock clients refuse

The README's core technical finding comes from a packet capture of the target network. After the ordinary MD5 exchange, the authenticator issues a second `EAP-Request/MD5` carrying roughly 197 bytes of vendor-private attributes, and only returns `EAP-Success` if the supplicant answers that second round as well:

```
client  ->  EAPOL-Start
server  ->  EAP-Request/Identity
client  ->  EAP-Response/Identity "<NETID>"
server  ->  EAP-Request/MD5-Challenge (16-byte challenge)
client  ->  EAP-Response/MD5  04 10 <16-byte digest>
server  ->  EAP-Request/MD5 id=3  + 197 bytes of vendor-private attributes
client  ->  (wpa_supplicant declares failure here and disconnects)
```

Two behavioural differences are identified as decisive. First, `wpa_supplicant` omits the identity from the MD5 response, while `dot1xd` appends it after the digest. Second, `wpa_supplicant` treats the repeated challenge as a duplicate and abandons the exchange, whereas `dot1xd` replies unconditionally. Because both behaviours are baked into the stock client's state machine rather than exposed as configuration, the author's conclusion is that no `wpa_supplicant` configuration can satisfy this authenticator — raw EAPOL frames have to be generated directly.

The decoded private attributes are said to contain campus support contact details and a billing group named `internet`, which places the deployment in a university residential network context.

## Flashing path: stock firmware to a working gateway

The first half of the toolkit is a one-shot chain for obtaining shell access on the stock firmware before replacing it:

- `hack_r3.py` — combines a chunked upload primitive (`c_upload`) with command injection in the `netspeed` code path.
- `probe_rce.py` — the same approach with callback verification, intended for troubleshooting a device that does not respond as expected.
- `invade.py` — described as a dependency-free rewrite of the publicly known OpenWRTInvasion tool, offered as an alternative route.
- `open_ssh.py` — targets a `set_wifi_ap` injection, but is documented as blocked by firmware-side validation on this model and is retained only for reference.
- `payload_r3/` — a `dropbearmulti` binary plus a startup script.

The stated prerequisite is Xiaomi's development firmware image `miwifi_r3_dev_2.27.120.bin`, and the replacement system is an x-wrt image for `xiaomi_miwifi-r3` (filename containing `ramips-mt7620`) obtained from the x-wrt download page at https://downloads.x-wrt.com/.

Wiring is deliberately simple: the wall port connects to the blue WAN jack, and the operator's laptop joins over Wi-Fi. The README warns that the procedure wipes the original system and that losing the Bootloader or Factory partitions renders the device unrecoverable, so a partition dump (`mtd1_Bootloader.bin`, `mtd4_Factory.bin`, `mtd8_kernel0.bin` and the rest, with a `SHA256SUMS.txt`) is the mandatory first step. Plugging the uplink into a LAN port instead of the WAN port is called out as a functional error, since the authentication frames would then be bridged into the wrong interface.

## Configuring and deploying the client

Credentials and connection parameters are kept out of the repository and filled in from templates:

```bash
cp authd/local.env.example authd/local.env
cp tools/router.env.example tools/router.env
pip install paramiko
```

The client itself consists of `authd/src/dot1xd.c` (EAPOL encapsulation and state machine), a zero-dependency MD5 implementation in `md5.c`/`md5.h` attributed to RFC 1321, unit tests in `md5test.c` covering seven standard vectors, a procd service script (`dot1xd.init`), a UCI configuration template (`dot1x.config`), and a prebuilt 1.1 MB static MIPSEL binary in `dist/dot1xd`. Supporting scripts handle the operational side: `build.sh` for cross-compilation, `check_elf.py` to verify architecture and detect floating-point instructions that would fault on this FPU-less SoC, `deploy.py` for one-step deployment plus acceptance checks, and `tools/reboot_test.py` to confirm the service returns after a power cycle.

The author reports a successful result on the reference deployment, including automatic recovery after loss of power: authenticated state reached, an address in the `172.18.0.0/16` private range with a `172.18.x.254` gateway assigned by campus DHCP, 15–20 ms outbound latency with no packet loss, and unattended recovery within roughly one to two minutes (70 s and 110 s measured across two attempts).

## Advanced and reusable elements

- **Portability of the state machine.** The README states that on a PEAP/MSCHAPv2 network only the `etype == 4` (MD5) branch in `authd/src/dot1xd.c` would need rewriting, while the EAPOL framing and state machine can be reused as-is.
- **Host-side protocol probing.** `tools/eap_probe_win.py` captures and injects EAPOL frames from a Windows host, which the README frames as a diagnostic aid when moving to an unfamiliar network.
- **Build-target safety checks.** Because the MT7620A has no FPU, a soft-float mismatch shows up at runtime as an Illegal instruction fault; `check_elf.py` exists to catch that before deployment.
- **Self-contained crypto.** The MD5 implementation and its seven-vector test suite remove any external library dependency, which matches the constraint of shipping a single static binary to a musl-based router image.

## How it compares to alternatives

The comparison the source actually supports is narrow but decisive. Against `wpa_supplicant`, the project's argument is that the mainstream client cannot express the required response format or the unconditional second reply, so the choice is not a tuning question but a rewrite. Against OpenWRTInvasion, `invade.py` is presented as a dependency-free reimplementation of the same idea rather than a superset, and the `open_ssh.py` route is documented as failing on this specific model because of firmware-side validation. The source does not evaluate other supplicants, other router models, or other flashing toolchains, so no broader ranking can be drawn from it.

## Security observations embedded in the README

Two notes in the document have consequences well beyond the author's own use case, and both are presented as observations on one deployment rather than as general findings. The authenticator reportedly does not bind the authenticated session to the supplicant's MAC address, since both a host NIC and the router authenticated successfully. The access port is also said to lack isolation, so authentication frames from other residents on the same floor appear in a capture. The README's reassurance that the transmitted value is an MD5 digest and therefore irreversible holds only in the narrow sense: it does not make an EAP-MD5 challenge/response resistant to offline guessing.

The secondary exposure is to the device owner. The flashing chain exercises LAN-side command-injection paths in the stock firmware, and the README is explicit that a botched procedure can brick the hardware. The source gives no CVE identifiers for those injection paths, names no affected firmware range beyond the development image used, and does not state whether the vendor has addressed them.

## Limitations and unknowns

The document is a how-to artifact, not a disclosure: no vendor advisories, patch references or timelines accompany the injection techniques. Quantitative claims — authentication success, recovery timing, latency — come from a single deployment and cannot be generalised. The README does not describe how `deploy.py`, `build.sh`, `sshx.py` or `reboot_test.py` are parameterised, so their invocation syntax is not established by the source. The project itself carries no stated version number; the only version identifier in the material belongs to the firmware platform, x-wrt 26.10.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=mi-r3-8021x-turning-a-xiaomi-mi-router-3-into-a-custom-802-1x-su-f3bce7)

#802.1X #Xiaomi_Mi_Router_3 #x-wrt #EAP-MD5 #network_access_control #embedded_security