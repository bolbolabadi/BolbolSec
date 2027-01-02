# EUVD-2026-172660: Remote Out-of-Bounds Read Reported in GPAC 26.07.0

![EUVD-2026-172660: Remote Out-of-Bounds Read Reported in GPAC 26.07.0](http://vulners.com/static/img/euvd.png)

## Overview

GPAC 26.07.0 is affected by an out-of-bounds read tracked as EUVD-2026-172660. The advisory places the defect in the MPEG Form Layout Constraint Handlers, specifically the `shapply/svapply` implementation in `src/compositor/mpeg4form.c`.

The available record describes the attack vector as remote and says that a public exploit is available and might be used. It does not explain the delivery mechanism, provide proof-of-concept details, or document active exploitation. It also assigns no CVE ID or CVSS vector. The fix is described as a pull request awaiting acceptance, so the record does not identify a patched release.

## Affected systems

| Field | Details |
|---|---|
| Product | GPAC |
| Affected version | 26.07.0 |
| Vulnerability identifier | EUVD-2026-172660 |
| Component | MPEG Form Layout Constraint Handlers |
| Function | `shapply/svapply` |
| Source file | `src/compositor/mpeg4form.c` |
| Vulnerability class | Out-of-bounds read |
| Stated attack vector | Remote |

Potential exposure is limited to workflows that process attacker-influenced MPEG form or layout content with GPAC 26.07.0. The source does not enumerate applications embedding GPAC, exposed network services, or specific delivery protocols. The remote classification therefore cannot be interpreted as proof of direct, unauthenticated network access to a standalone GPAC installation.

## Technical analysis

The advisory associates the defect with the `shapply/svapply` path in `src/compositor/mpeg4form.c`. An out-of-bounds read generally occurs when software accesses memory beyond the bounds of an intended buffer. In this case, the supplied record does not include the source diff, malformed input sample, allocation context, or full parser path. It is therefore not possible to determine which bound is violated or whether the faulty access is reached through a single input, a sequence of operations, or a particular layout configuration.

The available evidence does not establish a deterministic crash, disclosure of process memory, reliable code execution, or data exfiltration. Those outcomes remain unverified possibilities rather than documented impact. The precise security consequence depends on how the invalid read is handled by the affected build and surrounding execution environment.

## Exploitation status and risk assessment

The source explicitly states that a public exploit is available and might be used. It does not provide the exploit itself, a proof-of-concept hash, reproduction steps, telemetry, or evidence of exploitation in the wild. This statement raises the relevance of the issue but does not establish the reliability or impact of an attack.

The record's technical score of 0/100 reflects the absence of a linked vulnerability record for scoring, not a verified determination that the behavior is harmless. This advisory assesses the real-world severity as **informational** because the available material confirms an out-of-bounds read while leaving exploitation, exposure, and consequences largely uncharacterized. This classification reflects the evidence currently available rather than a guarantee that broader effects are impossible.

## Mitigation

No fixed GPAC version is identified because the source says the corrective pull request awaits acceptance. Remediation closure therefore depends on confirmation of the accepted change and the first official release containing it.

Interim exposure can be reduced by keeping untrusted media away from affected GPAC workflows where practical. Remaining processing can be confined to sandboxed containers or virtual machines with restricted file-system access, limited privileges, and strict resource controls. Monitoring for GPAC processes terminated by memory-safety errors, including segmentation faults, can provide an early indication that malformed input is reaching the affected path. Relevant media and process logs should be retained when such an event occurs because the missing diff and sample currently limit root-cause validation.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-172660-remote-out-of-bounds-read-reported-in-gpac-26-0-a778f9)

#GPAC #OutOfBoundsRead #MediaSecurity #VulnerabilityManagement