# EUVD-2026-153678: Teleport Proxy Service Memory Exhaustion Through Unbounded TDP Messages

![EUVD-2026-153678: Teleport Proxy Service Memory Exhaustion Through Unbounded TDP Messages](http://vulners.com/static/img/euvd.png)

## Executive summary

The Teleport Proxy Service does not adequately limit the size of legacy Teleport Desktop Protocol (TDP) messages sent by desktop clients. The vulnerable behavior includes both an allocation based on a client-declared 32-bit length and an unbounded read from the desktop WebSocket. The affected scope includes Teleport 15.0.0 and later, with 19.0.2 and 18.11.14 explicitly identified in the available source.

An authenticated user who can access a Windows desktop can use the legacy TDP path to force the proxy to allocate and buffer arbitrarily large messages. If memory is exhausted, the proxy may crash, be terminated, or become unable to serve other users. This is primarily an availability issue rather than a confidentiality or integrity vulnerability.

No CVE ID, CVSS score, vendor severity rating, patch release, or known exploitation activity is identified in the supplied material. The absence of linked vulnerability records does not make the issue harmless; it limits the authority and completeness of the available scoring information.

## Technical analysis

### Affected processing paths

In the 19.x protocol negotiation path, the proxy decodes legacy TDP messages whenever the client does not request the newer TDPB protocol. That leaves the vulnerable decoder reachable through client-controlled protocol selection.

Two missing resource limits contribute to the issue:

1. **Unbounded declared-length allocation:** `decodeRDPResponsePDU` allocates a buffer according to the 32-bit length declared by the client. Without a maximum-size check, the declared value can approach the full 32-bit range, or approximately 4 GiB, for a single message.
2. **Unbounded WebSocket reading:** The desktop WebSocket is read without a read limit. This permits sustained or repeated buffer growth independently of the oversized-allocation path.

The first weakness is based on the declared message length, while the second concerns how much data the proxy accepts from the connection. Both must be addressed to restore a complete bound on memory use.

### Attack prerequisites and impact

The attack requires an authenticated Teleport user with access to a Windows desktop. No authentication bypass, privilege escalation, or unauthenticated attack path is described. The attacker appears to need only a valid desktop session and the ability to send crafted or oversized legacy TDP messages.

The relevant weakness class is uncontrolled resource consumption, analytically associated with the CWE-770 and CWE-400 families. This classification is an analytical mapping rather than an identifier stated by the source.

Memory exhaustion may affect the entire proxy instance, not merely the attacker's session. Because one proxy can serve multiple users, a user holding ordinary desktop access may be able to create a broader availability incident. The source describes memory exhaustion and disruption but does not establish code execution, data disclosure, or message forgery.

### Exploitability

For an attacker who already meets the stated prerequisite, the technique is direct: no authentication bypass, race condition, or complex exploit chain is described. A large declared length may cause a substantial allocation, while sustained WebSocket traffic may produce continuing growth.

The exact memory required to cause failure depends on the proxy's available memory, container or cgroup limits, operating-system behavior, and implementation details that are not quantified in the source. It is therefore unknown whether one oversized request or repeated traffic is necessary in a particular deployment.

The supplied material contains no proof-of-concept reference, exploit-status statement, campaign attribution, or evidence of exploitation in the wild. Its absence also prevents a conclusion that exploitation is not occurring.

## Affected systems

- **Product:** Teleport
- **Affected versions:** Teleport 15.0.0 and later, including 19.0.2 and 18.11.14
- **Component:** Teleport Proxy Service
- **Protocols or paths:** Legacy Teleport Desktop Protocol decoding and the desktop WebSocket read path
- **Authentication requirement:** An authenticated user with access to a Windows desktop
- **Primary impact:** Availability degradation through proxy memory exhaustion, potentially affecting every user of the affected proxy
- **Known fixed version:** Not identified in the available source
- **CVE:** No CVE ID is provided; the available identifier is EUVD-2026-153678

The source does not confirm whether Teleport 18.11.14 supports TDPB, so protocol enforcement cannot be assumed to be a valid mitigation for that release line.

## Mitigation

The authoritative fixed release is not identified in the supplied material. Teleport 19.0.2 and 18.11.14 should therefore not be treated as remediated unless official release notes or vendor guidance confirm that a relevant fix is present.

Where a fixed release is confirmed, upgrading is the primary remediation. The correction needs to enforce both a maximum size for legacy TDP decoding and a finite limit on desktop WebSocket reads.

Interim controls can reduce exposure and blast radius:

- Enforce or favor TDPB negotiation where the deployed version demonstrably supports it and clients cannot fall back to legacy TDP. The available material does not identify a specific configuration option for refusing legacy clients.
- Apply an enforced memory ceiling to the proxy process through systemd, container, or cgroup limits, with defined restart and health-check behavior.
- Distribute proxies across multiple instances and separate them by trust boundary or environment where practical. This limits the number of users exposed to a single proxy's failure.
- Restrict Windows desktop access through RBAC, MFA, short session lifetimes, and regular access reviews.
- Apply WebSocket frame, message, connection-duration, and rate limits at an upstream reverse proxy or load balancer when available. These controls limit wire traffic but do not by themselves prevent the Teleport proxy from honoring an oversized declared length.

Detection should correlate proxy memory trends, OOM events, unexpected restarts, and session-level traffic. Useful signals include resident-set-size growth, kernel or systemd OOM records, cgroup memory event counters, protocol-negotiation logs, and unusually large TDP message sizes.

## Expert insight

This issue is notable because the boundary that should constrain untrusted input is enforced by the sender rather than the receiving service. The client controls the legacy protocol choice and supplies the 32-bit length that influences server-side allocation. Even when a deployment has generous memory, one shared proxy becomes a concentrated availability dependency.

The practical severity is greater than the source's pipeline label of `informational` suggests: the supplied record has a technical score of 0/100 because no vulnerability records were linked, not because the described behavior is inconsequential. Exploitation still depends on valid Windows desktop access, and no active exploitation is known from the available evidence. The strongest assessment is therefore a high-impact authenticated denial-of-service issue with a shared-service blast radius, rather than an unauthenticated critical vulnerability.

The most important validation point is the fixed release. Because the supplied source names 18.11.14 and 19.0.2 but provides no patched build, remediation status should be confirmed against official Teleport documentation before version exposure is considered closed.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-153678-teleport-proxy-service-memory-exhaustion-throug-fda7f5)

#Teleport #EUVD_2026_153678 #DenialOfService #ResourceExhaustion #TDP #Cybersecurity