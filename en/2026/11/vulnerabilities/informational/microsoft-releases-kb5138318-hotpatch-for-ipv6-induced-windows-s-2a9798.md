# Microsoft Releases KB5138318 Hotpatch for IPv6-Induced Windows Server 2025 Crashes

![Microsoft Releases KB5138318 Hotpatch for IPv6-Induced Windows Server 2025 Crashes](microsoft-releases-kb5138318-hotpatch-for-ipv6-induced-windows-s-2a9798.png)

Microsoft has shipped Windows Server 2025 hotpatch KB5138318 to address unexpected server crashes associated with the November 2026 security hotpatch KB5131077. According to the supplied reporting, the regression affects hosts that accept IPv6 route advertisements containing finite expiration timers. When one of those routes expires, the server may terminate with a Blue Screen of Death displaying stop code 0x139 and `KERNEL_SECURITY_CHECK_FAILURE`.

## What Caused the Failure?

The problem was linked to KB5131077, which introduced a faulty condition in specific IPv6 routing scenarios. It is not limited to every IPv6 deployment: the supplied context points to servers that accept time-limited routes when Route Advertisements are enabled.

The trigger may not produce an immediate failure. A server can remain operational after KB5131077 is installed and appear healthy until an accepted IPv6 route reaches its expiration time. This delayed behavior complicates incident analysis because the original patch installation may not coincide with the eventual crash.

The affected condition can arise through ordinary routing activity. There is no evidence in the supplied intelligence of a malicious exploit, attacker-controlled exploitation path, remote code execution, privilege escalation, authentication bypass, data corruption, or data loss.

## Why This Availability Risk Matters

Although the defect is not established as a security vulnerability, a Windows Server crash can interrupt the services and applications hosted on that machine. The resulting disruption could affect business workloads until the server is restarted and service health is confirmed.

The practical risk is greatest on systems that:

- Run Windows Server 2025.
- Have KB5126646 installed as the required baseline.
- Use servicing stack update version 26100.33634 or newer.
- Accept dynamic IPv6 routes with finite expiration timers.
- Operate production services where an unexpected host restart would have material consequences.

The broader technical significance is not the stop code itself, but the way a routing event can expose a kernel failure long after the update that introduced it.

## KB5138318 Availability and Installation Path

Microsoft distributes KB5138318 through Windows Update as a non-security cumulative hotpatch. The supplied source states that, at the time of publication, the package was not hosted on the Microsoft Update Catalog or WSUS. Eligible administrators therefore needed to run a direct update check through Windows Update on each host to retrieve it.

The source also reports that the hotpatch can be installed without rebooting the server and without the downtime normally associated with applying a traditional cumulative update. That feature reduces operational disruption, but it does not remove the need to verify deployment status, monitor system events, and confirm that dependent services remain healthy.

### Required Prerequisites

Windows Update is expected to offer KB5138318 only when both of the following conditions are met:

1. The server has baseline update KB5126646 installed.
2. The host has servicing stack update version 26100.33634 or newer installed.

These requirements make prerequisite validation an important part of the rollout. An update scan alone may not confirm that a host is eligible for the hotpatch.

## Operational Assessment

KB5138318 should be treated as a high-priority reliability update for qualifying systems, especially where IPv6 route advertisements or dynamic time-limited routes are in use. Delayed route expiry means that a lack of recent crashes does not demonstrate that a host is unaffected.

The supplied context identifies no Microsoft-supported workaround for situations in which the hotpatch is unavailable or deployment must be postponed. Disabling IPv6 or route advertisements could alter exposure in some configurations, but it may also disrupt required network behavior. It should not be treated as the primary response without careful validation and a supported configuration plan.

Overall, KB5138318 corrects an availability regression rather than closing a demonstrated exploitable vulnerability. Its significance lies in preventing predictable network activity—route expiration—from crashing production Windows Server 2025 hosts.


#Windows_Server_2025 #KB5138318 #IPv6 #BSOD #Patch_Management #Availability