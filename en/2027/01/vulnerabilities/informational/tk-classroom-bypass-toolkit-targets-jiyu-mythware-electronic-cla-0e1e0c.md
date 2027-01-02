# TK工具 Classroom Bypass Toolkit Targets JiYu (Mythware) Electronic Classroom — No CVE, No Vendor Advisory

![TK工具 Classroom Bypass Toolkit Targets JiYu Mythware Electronic Classroom — No CVE, No Vendor Advisory](tk-classroom-bypass-toolkit-targets-jiyu-mythware-electronic-cla-0e1e0c.png)

## Overview

The item under review is not a vulnerability disclosure. It is a single exploit-aggregator listing on Sploitus whose body is the project README for **TK工具**, a Chinese-language toolkit aimed at the **极域 (JiYu / Mythware) Electronic Classroom** teaching environment. The README introduces the project as "a set of auxiliary tools for computer-lab teaching scenarios" that addresses "common student-side operational problems" in the JiYu environment, and states that it is intended for classroom demonstration and study.

No CVE identifier, CVSS score, CWE classification, vendor security advisory, affected-version statement or patch reference appears in the source. The accompanying risk assessment reflects that gap directly: technical score 0/100 with the reason "no vulnerability records linked — nothing to score," an editorial score of 40/100, and an overall severity of informational. Everything below that moves past the README's own text is labelled as inference.

One metadata anomaly deserves note: the listing carries a published timestamp of **2027-01-01 12:39:06**, which is inconsistent with the copyright years of the bundled components (one of which is dated 2026). The timestamp should be treated as unreliable.

## What the toolkit contains

According to the README, TK工具 supports **Windows 10 / 11**, requires no runtime libraries, and ships as an extract-and-run archive distributed through two third-party file-hosting links alongside a maintainer contact address. It is published under **Apache License 2.0** with an explicit NOTICE-based attribution requirement.

The project discloses the following bundled or referenced third-party components, which are more informative than the feature list itself:

- **JiYuTrainer** (Copyright (c) 2019 Mengyu / 梦欤, MIT) — credited for converting screen broadcasts into a window and for reading the JiYu unlock password.
- **Dzjs-Trainer** (Copyright (c) 2019 Mengyu, Copyright (c) 2026 yunsjxh / 云散皆星河, MIT) — credited for a "teacher-end simulated backend" located at `3.4/third_party/TeacherEndpoint`, plus ideas around keyboard/mouse unlock, window handling and screen-capture substitution.
- **Boost.Asio 1.18.0** (Boost Software License 1.0) at `3.4/third_party/asio` — the networking layer for the simulated teacher component.
- **mhook** (Copyright (c) 2007-2008 Marton Anka, MIT) with bundled disasm-lib (Copyright (C) 2002-2004 Matt Conover) — a well-known user-mode API hooking library.

The lineage is the story: this is a derivative of classroom-control bypass tooling that has circulated since at least 2019, extended here against the `3.4` generation of the classroom product.

## Affected systems

The only product surface named in the source is the **极域 (JiYu / Mythware) Electronic Classroom** student client running on **Windows 10 / 11**. The directory layout references `3.4` throughout, and the bundled `TeacherEndpoint` component is tied to that version line, which implies the toolkit was built against the 3.4 generation of the classroom software.

The README does not state a precise vendor product name and version matrix, does not enumerate supported or unsupported builds, and does not identify a vulnerable version range. **No affected-version statement can responsibly be derived from this context.** Readers should not assume that any specific build is or is not impacted on the basis of this listing alone.

## Mechanism, as inferred from the advertised features

Because no defect was disclosed, no root cause is documented. What the capability list suggests is the *class* of weakness being exploited — all of the following are inferences from feature descriptions and dependency names, not vendor-confirmed facts:

1. **Client-side enforcement of classroom policy.** The controls being defeated — screen broadcast display, keyboard/mouse locking, window focus restriction — appear to be enforced by the student-side agent rather than by a hardened, mutually authenticated channel. Software running with sufficient local privilege can therefore subvert them.
2. **API hooking as the mechanism.** The presence of **mhook** points to interception of function calls inside the classroom client or its rendering and input path. "Screen broadcast to window" and "screen-capture substitution" are consistent with hooking capture or presentation routines so the agent believes it is operating normally.
3. **Impersonation of the teacher endpoint.** The **Boost.Asio**-based `TeacherEndpoint`, described as a simulated teacher backend, suggests the student client accepts commands or sessions from a party that is not strongly authenticated — allowing a local or network-adjacent actor to stand in for the instructor console.
4. **Local secret disclosure.** "JiYu unlock password reading" implies the credential used to release student locks is recoverable from the client host, i.e. stored or derivable locally rather than verified server-side.
5. **Input-state manipulation.** "Keyboard/mouse unlock" implies the input-blocking state can be cleared locally, again pointing to client-side-only enforcement.

The practical attack vector is **local, requiring the ability to execute code on the managed student endpoint**, with likely local-network reachability to the client for the teacher-endpoint simulation. This is a control-bypass and policy-evasion issue, not remote code execution or memory corruption.

## Exploitability and known exploitation

- **Availability:** the toolkit is publicly listed on an exploit aggregator and downloadable from two hosting links, with the archive password published in the README. The acquisition barrier is effectively zero.
- **Skill required:** low. The README emphasises extract-and-run operation on Windows 10/11 with no runtime installation.
- **Confirmed exploitation:** none is established by this context. There is no vendor confirmation, incident report or telemetry showing use against any organisation. The project's stated purpose is classroom demonstration and study, and its README asks that it not be used improperly.
- **Realistic impact where used:** in a lab or exam setting, successful use would allow a student to view broadcast material in a window, escape input locks, and potentially interact with the client as though a teacher console were present — undermining assessment integrity and classroom supervision. Nothing in the source indicates data exfiltration, persistence or lateral movement, and none should be assumed.
- **Secondary risk:** because the archive ships an API-hooking engine and a network server component, its mere presence on a managed endpoint is a hygiene concern independent of whether the classroom bypass succeeds.

## Mitigation

No vendor patch, fixed version or official workaround appears in the supplied material. The points below are analyst recommendations, not vendor guidance.

**Containment and policy**

- Treat the classroom agent's controls as advisory on any host where students hold local administrative rights or can freely run unsigned binaries. Pair enforcement with privilege restriction and application allow-listing so unapproved executables cannot launch.
- Limit the ability to run arbitrary downloaded archives on lab machines, allow-listing the classroom client and required teaching software.

**Technical hardening (to validate with the vendor)**

- Ask the classroom software vendor whether the teacher-to-student channel is authenticated and encrypted, and whether input locks and broadcast state are enforced or verified server-side. Client-side-only enforcement is the structural weakness this tool appears to target.
- Establish whether the unlock credential can be rotated and whether it is stored on student hosts in recoverable form; seek vendor guidance on protecting or eliminating it.

**Detection**

- Hunt for processes exhibiting user-mode API hooking behaviour on student endpoints, and for unexpected local listening services on lab machines consistent with a simulated teacher endpoint.
- Monitor for the hosting domains named in the README (`wwbvh.lanzouc.com`, `zip1.io`) and for archive downloads matching the published password convention.
- **No file hashes, filenames, mutexes or network indicators are provided in this context**, so signature-based detection cannot be authored from this source alone. Any indicator set would need to be derived from an actual sample.

**Response**

- Where the toolkit is found, remove it, review whether classroom sessions or assessments on that host were affected, and check for other software installed alongside it.
- Escalate to the classroom software vendor with the README details, including the referenced `3.4` version line and the `TeacherEndpoint` component, so the vendor can determine whether a genuine security defect exists and issue an advisory.

## Bottom line

This is a publicly distributed, low-skill classroom-control bypass utility for the JiYu/Mythware student client on Windows 10/11, built on user-mode API hooking and a simulated teacher endpoint, and derived from tooling in circulation since 2019. In the supplied material it is informational in severity, with no CVE, no CVSS score, no confirmed exploitation and no vendor patch. The defensible conclusion is architectural: any classroom-management product that enforces broadcast, input-lock and unlock-secret handling purely on the student endpoint should be assumed bypassable by a local user with execution rights.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=tk-classroom-bypass-toolkit-targets-jiyu-mythware-electronic-cla-0e1e0c)

#JiYu_Electronic_Classroom #Mythware #client_side_enforcement_bypass #API_hooking #classroom_management_security #endpoint_hardening