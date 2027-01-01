# Root’s clamav Update Marks 10 CVEs as Fixed on Root:Debian:11

![Root’s clamav Update Marks 10 CVEs as Fixed on Root:Debian:11](http://vulners.com/static/img/osv_root.png)

## What Root reported

Root’s OSV package records, supplied through Vulners, mark ten vulnerabilities affecting the clamav package on Root:Debian:11 as patched:

- CVE-2026-20215
- CVE-2026-20244
- CVE-2026-20339
- CVE-2026-20243
- CVE-2026-20346
- CVE-2026-20217
- CVE-2026-20214
- CVE-2026-20213
- CVE-2026-20348
- CVE-2026-20347

Each entry indicates that Root has addressed the corresponding CVE and that more than one fixed package release is available. All ten records carry the publication timestamp `2027-01-01 06:08:45.000`. Their shared package, platform, and timestamp are consistent with one package-metadata maintenance cycle, but they do not establish that the vulnerabilities share a root cause or were fixed in a single upstream clamav release.

## Affected product and version scope

The available version information is limited:

| Field | Confirmed information |
|---|---|
| Affected platform | Root:Debian:11 |
| Affected package | clamav |
| Affected identifiers | The ten CVE-2026-* identifiers listed above |
| Fixed package releases | Multiple releases are reported as available |
| Exact fixed versions | Not identified in the supplied records |
| Exact vulnerable versions | Not identified in the supplied records |
| Upstream clamav version ranges | Not identified in the supplied records |
| Other affected operating systems | Not established by the supplied context |

This is the maximum affected-version scope supported by the evidence. It would be unsafe to infer a cutoff such as all versions before a particular build, or to claim that other distributions are affected. Any Root:Debian:11 host, image, or appliance carrying a vulnerable clamav build remains within the potential update scope until Root’s package metadata confirms otherwise.

## What changed in the release

The confirmed change is the availability of clamav package releases that Root associates with fixes for the ten listed CVEs. The records do not identify whether one package build contains every fix, whether the fixes were divided across several releases, or whether they originated from one or more upstream clamav releases.

No changelog or technical description is included. The context therefore does not establish which scanner components were modified or whether the changes concern file parsing, signature handling, memory safety, availability, access control, or another weakness class. It also does not show changes to detection behavior or service configuration. Those implementation details remain unresolved rather than confirmed.

## Exploitability and real-world impact

The supplied records provide no CVSS scores or vectors, affected functions, exposed interfaces, required privileges, authentication conditions, proof-of-concept availability, or evidence of exploitation in the wild. No information connects the ten CVEs to a common attack campaign or exploit chain.

Exploitability is therefore indeterminate. Deployments that process externally supplied or otherwise untrusted material may warrant earlier review because of their operational role, but the context does not establish that any of these particular CVEs are reachable through file scanning. Conversely, the absence of technical details is not evidence that the vulnerabilities are harmless.

The informational severity assessment reflects limited intelligence in the source material rather than a confirmed lack of impact. The package records establish that fixes exist; they do not establish how serious, reachable, or actively exploited the underlying flaws may be.

## Vendor action and operational response

The supplied Root entries do not include an explicit advisory instruction, upgrade command, or complete list of fixed build numbers. Their firm package-status statement is that the vulnerabilities have been patched and that multiple fixed versions are available.

The vendor-aligned response is to use Root’s supported package channel and select a clamav package release that Root’s package metadata confirms includes the required fixes. The exact target build should be determined from that metadata rather than inferred from the CVE identifiers or the publication timestamp. Persistent hosts, rebuilt images, and appliances that carry clamav should be included in the update review.

The records also provide no vulnerability-specific indicators of compromise. Operational monitoring is therefore limited to general signs of scanner instability, such as crashes, hangs, abnormal resource use, or unexplained changes in scanning behavior.

## Bottom line

Root has made package fixes available for ten tracked clamav CVEs on Root:Debian:11. The news demonstrates broad patch coverage across the CVE set, but it is not evidence of active exploitation or a coordinated attack campaign. Accurate exposure and severity assessment still depend on Root’s fixed-version mapping and the missing upstream technical records.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=root-s-clamav-update-marks-10-cves-as-fixed-on-root-debian-11-923bdf)

#clamav #Root_Debian_11 #vulnerability_management #security_patching #CVE_tracking