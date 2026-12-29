# MERCUSYS MR80X v2.20 TDDPv2 Flaw: Unauthenticated Root Command Injection Built on a Predictable DES Key (CVE Pending)

![MERCUSYS MR80X v2.20 TDDPv2 Flaw: Unauthenticated Root Command Injection Built on a Predictable DES Key CVE Pending](mercusys-mr80x-v2-20-tddpv2-flaw-unauthenticated-root-command-in-7e6565.png)

## Executive summary

A researcher has published a working proof-of-concept for an unauthenticated command injection in the TDDPv2 service bundled with MERCUSYS router firmware. The confirmed target is the MR80X v2.20 running firmware 1.3.2 Build 20260127 rel.69349, where the vulnerable component is `/usr/bin/tddp` listening on UDP port 1040. The advisory notes that the same shared image also supports the MR3000X v2, MR70X v2 and MR1800X v2, although validation was performed only against the MR80X image.

The researcher rates the issue High at CVSS 4.0 base 7.7 (AV:A/AC:L/AT:P/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N). No CVE identifier exists — the report lists "CVE: pending" — and no vendor fix appears in the disclosed material. The only documented condition that blocks the attack is leaving factory-default configuration by setting an administrator password.

## Two independent defects

**A key that is not a secret.** On a device where no administrator password has been set, TDDPv2 derives its DES key from MD5(username || password), with the username `admin` and the empty password substituted by `admin`. The result is a fixed constant: `MD5("adminadmin")[0:8] = f6fdffe48c908deb`. Because that value is computable by anyone, the encryption layer offers no authentication whatsoever in the default state. Once an administrator password `P` is configured, the key becomes `MD5("admin" || P)[0:8]` and a genuine secret re-enters the derivation.

**Shell interpolation of handler input.** The `setProductVer` (subtype 0x54) and `setProductName` (subtype 0x52) handlers pass a 64-byte payload into a `sed` invocation that rewrites a line in `/tmp/cc-tmp`. The input filter rejects backticks, pipes, ampersands and semicolons, but not dollar-parenthesis command substitution. A payload such as `'$(id > /tmp/tddp_pwned)'`, padded to 64 bytes, executes with the privileges of the tddp process — the PoC returns `uid=0(root) gid=0(root) groups=0(root),65534(nogroup)`.

A third, separate weakness sits in the same command builder: a full 64-byte payload causes `vsprintf` to write 276 bytes (`setProductVer`) or 280 bytes (`setProductName`) into a 256-byte stack buffer, overwriting the saved frame pointer and return address and crashing tddp with SIGSEGV (exit status 139). The advisory characterises this as a crash/denial-of-service and stack-corruption primitive, not demonstrated controlled code execution, because the overflow bytes originate from the fixed command suffix.

## Affected systems

- MERCUSYS MR80X v2.20, firmware 1.3.2 Build 20260127 rel.69349 — confirmed in emulation.
- MERCUSYS MR3000X v2, MR70X v2 and MR1800X v2 — reported to share the same image and therefore the same code path, but not independently verified in the disclosed material.
- Vulnerable component: `/usr/bin/tddp`, the TDDPv2 service on UDP port 1040.
- Build identification: firmware BIN SHA-256 `a5c8bfe4d8762f82fd578772a5e3147f6037efeff0c2170015d6c7720571e040`.
- Precondition: the device is still in factory-default configuration with no administrator password set.

No other firmware branches and no v1 hardware revisions are discussed in the source material.

## Protocol and attack path

TDDPv2 frames begin with a 0x1c-byte header: byte 0 is 0x02, byte 1 is 0x03 (special command), bytes 4–7 carry a big-endian 32-bit payload length, byte 10 holds the subtype, and bytes 12–27 carry an MD5 checksum computed over the header with the MD5 field zeroed, concatenated with the plaintext payload. The payload at offset 0x1c is encrypted with single DES in ECB mode under the derived key. A handler reply with status byte 0 indicates success.

An attacker on the same LAN sends a single crafted UDP datagram to port 1040 with no credentials and no user interaction. The published PoC sends the `setProductVer` packet by default and accepts `52` as an optional subtype argument to target `setProductName`. The sample packet in the advisory is:

```
02030200000000000000540045be346af567dbd6d4cf6b4f34fdf21e
```

Single DES in ECB mode is a weak-cryptography finding on its own, but in the default state the attacker does not even need to attack the cipher — the key is a published constant and the frame layout is now public.

## Exploitability and status

Within the precondition, the barrier to exploitation is close to zero: a constant key, a documented packet format and a distributed `poc.py`. Two constraints bound confidence. First, validation was performed in `qemu-arm` against the unmodified vendor tddp binary and the extracted official rootfs, explicitly not on physical hardware, and cross-model behaviour on the MR3000X v2, MR70X v2 and MR1800X v2 is inferred rather than demonstrated. Second, the material contains no honeypot telemetry, scanning data, malware association or vendor confirmation of attacks — any claim of active exploitation would be unsupported.

The realistic threat model is opportunistic abuse of default-configured routers on shared, guest or small-office networks, followed by use of root access to read configuration, credentials and the Wi-Fi PSK, inspect traffic, and push firmware.

## Mitigation

No vendor patch is documented. The advisory's remediation section is a list of recommendations to MERCUSYS rather than a shipped fix, and the referenced firmware download points at the affected build, not a corrected one. All listed versions should be treated as unpatched until a fixed release is published.

The one measure the advisory states actually blocks the attack is setting an administrator password so the device leaves factory-default configuration. That changes the TDDPv2 key from the fixed `MD5("adminadmin")` value to `MD5("admin" || P)[0:8]`, so unauthenticated attackers can no longer forge valid packets. It is a real mitigation but not a complete fix: the derivation stays predictable to anyone who learns the password, and the injection flaw persists for anyone able to derive the key.

Compensating controls include restricting UDP 1040 at network boundaries and between VLANs or guest segments, and disabling TDDP after initial setup where the firmware permits it.

On the vendor side, the advisory recommends deriving the TDDPv2 key from a per-device random secret provisioned at manufacture; disabling TDDP after setup or gating it behind an authenticated enable; removing shell interpolation in favour of direct nvram writes or a strict allowlist such as `[A-Za-z0-9._-]`; replacing `vsprintf` with `snprintf`; and stripping factory and test-mode handlers from production firmware. A patch that merely extends the injection denylist would leave the deterministic-key problem intact and should be regarded as incomplete.

## Detection

Configuration audit is the highest-value check: enumerate affected models and confirm whether an administrator password has been set. Devices still on factory defaults form the exposed population, and firmware inventory against the published SHA-256 identifies the confirmed-vulnerable build.

On the network, TDDPv2 traffic on UDP 1040 arriving from unexpected hosts is the primary signal, particularly frames with byte 0 = 0x02, byte 1 = 0x03 and subtype 0x52 or 0x54. Because payloads are single-DES-ECB encrypted, inspection is limited to header fields, subtype, packet size and frequency anomalies.

Where shell or log access exists, indicators include the presence of `/tmp/tddp_pwned`, unexpected changes to `/tmp/cc-tmp`, and tddp crashes with SIGSEGV or exit status 139, which point at the stack-overflow path. Repeated crash-restart cycles of tddp on a device are a plausible probing signal.

## Timeline

- 2026-12-22: reported to security@mercusys.com
- 2026-12-29: public disclosure (CVE pending)

## Open questions

The provided material does not establish whether the flaw reproduces on physical hardware, whether the other three models are affected in practice, or whether MERCUSYS has issued or plans a fixed build. These should be confirmed with the vendor rather than assumed.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=mercusys-mr80x-v2-20-tddpv2-flaw-unauthenticated-root-command-in-7e6565)

#Mercusys_MR80X #command_injection #TDDPv2 #router_security #IoT_security #firmware_vulnerability