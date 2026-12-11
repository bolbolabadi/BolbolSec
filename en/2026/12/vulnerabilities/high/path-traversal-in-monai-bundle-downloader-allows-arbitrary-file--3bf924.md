# Path Traversal in MONAI Bundle Downloader Allows Arbitrary File Overwrites (CVE-2026-145083)

![Path Traversal in MONAI Bundle Downloader Allows Arbitrary File Overwrites CVE-2026-145083](path-traversal-in-monai-bundle-downloader-allows-arbitrary-file--3bf924.png)

## Overview

CVE-2026-145083 targets the bundle ingest pathway of MONAI, an open-source framework widely used in medical imaging research and deep learning workflows. The root cause is missing or insufficient validation of paths declared inside a bundle's `large_files.yml` metadata, processed by the `download_large_files` helper. Because absolute paths and traversal sequences (`../`) are not normalized or constrained to the bundle root, an attacker who supplies a hostile bundle can redirect downloads and writes to arbitrary filesystem locations.

The flaw is not a memory corruption issue. It is a logic defect in path handling, and its severity stems from what an attacker can do after the traversal succeeds: overwrite authentication material, scheduler entries, or configuration files used by the host running the MONAI workflow.

## Affected systems

- **MONAI** versions **through 1.5.2** (inclusive).
- Any deployment in which MONAI bundles are downloaded or processed, either programmatically or via the tooling's interactive workflows.
- Hosts where the account invoking `download_large_files` holds write permission on sensitive filesystem paths (notably home-directory SSH configuration and system cron directories).
- Research and clinical pipelines that ingest bundles from external contributors, registries, or shared repositories without strict provenance checks.

The advisory does not specify whether later releases contain the fix; the patch status is recorded as unknown at the time of writing.

## Technical details

The vulnerable function extracts target paths directly from `large_files.yml` and feeds them into the downloader. Three path shapes are problematic:

1. Absolute paths (e.g., `/home/user/.ssh/authorized_keys`).
2. Paths containing traversal segments (e.g., `../../etc/cron.d/payload`).
3. Symbolic link chains that resolve outside the bundle root after the initial raw-string check passes.

Because `large_files.yml` also carries hash attributes, the attacker can both choose the destination and control the bytes written there. The combination transforms a metadata parser into a primitive for placing attacker-chosen content on disk. Whether that primitive escalates to code execution depends on which file is overwritten: a cron entry or an SSH key leads toward a foothold; an arbitrary config file typically yields integrity violations and downstream failures rather than direct code execution.

Network delivery is straightforward. A malicious bundle can be hosted on a registry, shared through collaboration platforms, or distributed via direct links. The victim does not need to interact with MONAI internals; merely importing or downloading the bundle is sufficient to trigger the unsafe write.

The CVSS base score is 8.1, indicating high theoretical impact. The supplied metric vector confirms a network attack vector (`AV:N`), but the remaining components are not fully detailed in the available context.

## Threat activity and exploitability

No public exploit code, active campaign, or malware sample tied to CVE-2026-145083 has been identified at the time of writing. The vulnerability is not listed on the CISA Known Exploited Vulnerabilities catalog, and no honey-pot or telemetry data corroborates exploitation in the wild. These negative findings reduce the immediate risk but do not eliminate the underlying defect, which remains straightforward to weaponize by anyone with bundle-distribution access.

The realistic attack chain requires three conditions: a victim who imports or downloads an untrusted MONAI bundle, a benign-looking distribution channel to deliver it, and a process identity whose filesystem rights permit writing to the attacker's chosen target. The first condition is common in collaborative medical-imaging research; the third is less common but not rare on shared compute nodes.

## Mitigation

1. **Treat bundle intake as untrusted input.** Implement a pre-flight check that opens `large_files.yml`, enumerates declared paths, resolves each to its canonical form, and rejects any entry whose resolved target lies outside the designated bundle root. Reject absolute paths and any path containing traversal segments before any download begins.
2. **Isolate bundle processing.** Run `download_large_files` (and the broader ingest workflow) in a sandboxed user account or container whose writable filesystem excludes SSH directories, cron directories, shell profiles, and other sensitive locations. Avoid root or privileged identities.
3. **Restrict bundle provenance.** Prefer bundles from authenticated, signed, or otherwise attested sources. When external bundles are unavoidable, mirror them through an internal staging environment where the path validation step above runs before the artifact enters the production pipeline.
4. **Monitor out-of-directory writes.** Alert on any write by the bundle-processing identity that targets locations outside the approved bundle base directory, with particular attention to `.ssh`, `cron.d`, profile files, and startup hooks. Where supported, enable file-integrity monitoring on those paths.
5. **Handle symbollink resolution.** Validation must operate on the canonical (real) path after symbolic link resolution, not on the raw string from `large_files.yml`, to prevent bypass through link chains.
6. **Plan upgrade verification.** When a vendor advisory or release notes confirm a fix for CVE-2026-145083 in a later MONAI version, validate the fix in a staging environment before rolling it broadly, because bundle-handling changes can have downstream effects on existing pipelines.

## Detection guidance

Operators can hunt for evidence of attempted or successful exploitation by reviewing bundle-processing logs for absolute paths in `large_files.yml`, `../` sequences, and write operations that resolve outside the bundle root. File-integrity monitoring on `~/.ssh/authorized_keys`, `/etc/cron.d/`, and profile directories will flag successful overrides. Comparing hash attributes in `large_files.yml` against verified values from the bundle manifest will expose attacker-supplied content.

## Vendor response and patch status

The supplied advisory and linked sources do not identify a fixed release. Operators should consult the MONAI release notes and GitHub repository for an explicit fix note before relying on version numbers as a remediation marker.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=path-traversal-in-monai-bundle-downloader-allows-arbitrary-file--3bf924)

#MONAI #path_traversal #medical_imaging_AI #CVE_2026_145083 #bundle_security #vulnerability_disclosure