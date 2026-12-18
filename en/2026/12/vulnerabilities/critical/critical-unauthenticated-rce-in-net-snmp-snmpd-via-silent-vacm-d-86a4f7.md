# Critical Unauthenticated RCE in Net-SNMP snmpd via Silent VACM Drop (CVE-2026-151973)

![Critical Unauthenticated RCE in Net-SNMP snmpd via Silent VACM Drop CVE-2026-151973](critical-unauthenticated-rce-in-net-snmp-snmpd-via-silent-vacm-d-86a4f7.png)

## Background

Net-SNMP is a widely deployed open-source implementation of the Simple Network Management Protocol used to monitor and manage routers, switches, servers, storage arrays, printers, and a long tail of networked appliances. The `snmpd` daemon answers SNMP requests on UDP/161 by default and exposes Management Information Bases (MIBs) that operators rely on for telemetry, configuration, and, in the case of the `NET-SNMP-EXTEND-MIB`, executing helper scripts.

Access to those MIBs is supposed to be governed by VACM (View-Based Access Control Model). When VACM is active, community strings in SNMPv1/SNMPv2c traffic are matched against configured views, and MIB subtrees can be restricted to read-only, write-protected, or entirely hidden. CVE-2026-151973 is a defect in how that gating is wired in on a specific Linux build configuration.

## Vulnerability Details

CVE-2026-151973 is a missing authorization vulnerability in Net-SNMP snmpd affecting version 5.10.pre2 up to (but not including) 5.10.rc2. On Linux build hosts that do not provide the `netlink/route/addr.h` header, the mibII VACM access control modules fail to compile in a way that surfaces as a hard error. Instead, the modules are silently skipped during the build. When `snmpd` is started from that build, it runs without the mibII VACM modules registered, so the access-control configuration that is supposed to police SNMPv1/SNMPv2c community string access is never enforced.

The attack flow is straightforward and entirely remote:

1. The attacker reaches `snmpd` over UDP (typically UDP/161) from the network.
2. The attacker sends an SNMPv1 or SNMPv2c GET or SET request carrying any arbitrary community string. Because VACM is not active for the mibII subtree, the community string is not checked for authority.
3. The attacker targets `NET-SNMP-EXTEND-MIB::nsExtendConfigTable` and issues a SET to register an `extend` directive that points at a shell command or executable.
4. When `snmpd` processes the extend entry (which the attacker can trigger by polling the relevant OID), it executes the configured command under the security context of the snmpd user, producing remote command execution.

In effect, an unauthenticated SNMP SET becomes unauthenticated remote code execution. The only precondition is that the targeted `snmpd` was built on a Linux host that lacked `netlink/route/addr.h`, an unusual but not impossible state on stripped embedded toolchains, legacy build hosts, or environments that compile Net-SNMP against minimal kernel-headers packages.

## Affected Systems

- **Product:** Net-SNMP `snmpd` (the `net-snmp` package).
- **Vulnerable versions:** 5.10.pre2 prior to 5.10.rc2. The fix lands in 5.10.rc2.
- **Build-time precondition:** Linux builds where the build environment does not provide the header `netlink/route/addr.h`. Mainstream distributions typically ship that header, so packaged builds are normally not affected; however, custom or minimally provisioned build hosts can produce vulnerable binaries.
- **Runtime exposure:** Any reachable `snmpd` on the network whose installed binary is in the vulnerable version window and was built against a minimal header set, and which listens on UDP/161 (or any non-default configured port) without network-level restriction.

## Mitigation

The primary remediation is to remove the defect at its source:

- **Upgrade Net-SNMP to 5.10.rc2 or later** so that the mibII VACM modules are reliably registered regardless of the build host's header set. For packaged distributions, apply the vendor security update that backports the fix to the supported release line and restart `snmpd`.

Where immediate patching is not possible, the following compensating controls reduce exposure but do not by themselves eliminate the underlying flaw:

- **Restrict network access to `snmpd`** at the firewall or network ACL level so that only known monitoring hosts can reach UDP/161 (and any non-default listening ports). This sharply reduces the attacker surface for the unauthenticated SET path.
- **Rebuild against a complete header set** so that `netlink/route/addr.h` is present during compilation, ensuring the mibII VACM modules are actually compiled in. This is a workaround, not a substitute for upgrading: future rebuilds on a minimal header set reintroduce the silent failure.
- **Disable `NET-SNMP-EXTEND-MIB`** if it is not needed in the environment. Removing the extend MIB blocks the documented exploitation route via `nsExtendConfigTable`, although other unauthorized GETs/SETs against the now-unprotected mibII subtree remain possible.
- **Migrate to SNMPv3** with authentication and privacy. SNMPv3 uses a separate access-control path that is not subject to the silent-drop behavior described in this advisory and removes the community-string model entirely.

## Detection Guidance

- **Inventory Net-SNMP deployments** and identify the installed version. Binaries at 5.10.pre2 through 5.10.rc1 are in the vulnerable window.
- **Verify access-control enforcement** by attempting an SNMPv2c GET against a restricted OID from an unprivileged source using a bogus community string. A successful response indicates that VACM is not active and the host is exposed.
- **Watch for unexpected modifications** to `nsExtendConfigTable` in `snmpd` logs and for child processes spawned by the snmpd user that correspond to extend directives; both indicate active exploitation.
- **Alert on anomalous `snmpset` traffic** at the network layer, particularly SET requests targeting `nsExtendConfigTable` OIDs from sources that are not part of the authorized monitoring infrastructure.

## Outlook

The provided advisory does not document public exploit code or observed in-the-wild exploitation. However, exploitation by anyone with network reachability to a vulnerable `snmpd` is technically simple and uses standard SNMP tooling, so defenders should treat the window between disclosure and broad scanning as short. Operators of appliances, monitoring hosts, and any device that ships a 5.10.pre2-era Net-SNMP built against minimal headers should act on the assumption that exposure is possible until the binary is replaced.

## References

- NVD entry for CVE-2026-151973: https://nvd.nist.gov/vuln/detail/CVE-2026-151973

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=critical-unauthenticated-rce-in-net-snmp-snmpd-via-silent-vacm-d-86a4f7)

#net-snmp #snmpd #missing_authorization #rce #network_monitoring #vulnerability