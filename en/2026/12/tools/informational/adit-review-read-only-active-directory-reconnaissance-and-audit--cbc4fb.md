# adit Review: Read-Only Active Directory Reconnaissance and Audit over ADWS

![adit Review: Read-Only Active Directory Reconnaissance and Audit over ADWS](adit-review-read-only-active-directory-reconnaissance-and-audit--cbc4fb.png)

# adit Review: Read-Only Active Directory Reconnaissance and Audit over ADWS

`adit` is an Active Directory reconnaissance and read-only auditing utility built for authorized security assessments. Unlike conventional directory tooling that communicates over LDAP, it queries a Domain Controller through Active Directory Web Services (ADWS) on TCP/9389. The result is a compact operational tool that can inventory directory objects, evaluate security-sensitive configurations, and produce reports without modifying Active Directory.

The supplied material describes a Go implementation with no external runtime dependencies. It implements the ADWS transport stack, including MC-NMF framing, the MS-NNS handshake, MC-NBFS/NBFSE binary XML, and WS-Enumeration and WS-Transfer SOAP. Authentication supports NTLMv2 and Kerberos, including NTLM signing and sealing, ccache and keytab authentication, and RFC 4121 sealed GSS mechanisms.

## Practical Use Cases

`adit` combines three related functions:

- **Recon:** 31 collectors export Active Directory data into per-module CSV files, a styled multi-sheet XLSX workbook, and a self-contained HTML dashboard.
- **Audit:** 27 read-only rules evaluate directory relationships and configurations, producing severity-ranked findings in `Adit-Audit.json` and, when collection is enabled, an audit-findings section that leads the dashboard.
- **Reach:** HTTP CONNECT, SOCKS4/4a, and SOCKS5/5h proxy options support Domain Controllers reachable only through an administrative jump host or proxy.

The collectors cover forests, domains, trusts, sites, subnets, users, groups, computers, service principals, organizational units, Group Policy objects and links, password policies, fine-grained policies, DNS zones and records, Kerberos and AS-REP roastability indicators, `krbtgt`, ADCS, CAS, LAPS, protected groups, group membership, gMSA, dMSA, printers, and BitLocker-related directory objects.

Several collectors have particular defensive value. `adcs` flags ESC1–ESC4/ESC9 conditions, `laps` identifies who can read each LAPS password, and `protectedgroups` evaluates membership in Protected Users. The available module list can be checked with:

```bash
adit -list-modules
```

The audit engine reports a rule identifier, severity, affected objects, evidence, and remediation guidance. Documented checks include DCSync rights assigned outside Tier 0, dangerous control over privileged objects, unexpected control or ownership of `AdminSDHolder`, and vulnerable ADCS certificate-template conditions.

The engine is designed to remain read-only. It does not read secret values such as LAPS, gMSA, or BitLocker secrets, even though the corresponding reconnaissance collectors can retrieve associated directory metadata.

## Installation

The source characterizes `adit` as a single-binary Go tool without external runtime dependencies. It does not provide a verified release version, installation command, or package-manager instructions, so no version-specific installation path can be stated from the available material.

The binary should be obtained from its verified project distribution and placed in an administrative workstation's executable path. Because the tool can export sensitive directory information, installation should be restricted to systems designated for authorized Active Directory assessments.

No official GitHub repository URL is supplied in the context. The GitHub-related identifier in the source page is not sufficient to construct a repository address without guessing.

## Configuration and Usage

The available material identifies the operating concepts but does not publish a complete command-line reference. The following capabilities are documented:

- `-list-modules` displays the current collector list.
- `-audit` runs the read-only audit rules.
- Combining `-audit` with `-collect` includes audit findings in the reporting workflow.

This establishes the following general forms:

```bash
adit -list-modules
adit -audit
adit -collect -audit
```

The context does not establish every required flag for connecting to a Domain Controller, selecting authentication material, or configuring a proxy. It does confirm support for NTLM and Kerberos credentials, ccache files, keytabs, proxy authentication, and remote DNS through the supported proxy modes.

For Kerberos-based operation, credentials can be supplied through a ccache, keytab, or password according to the documented authentication support. Passwords, ccache files, and keytabs are sensitive artifacts and should be protected accordingly.

Proxy routing is available through HTTP CONNECT, SOCKS4/4a, and SOCKS5/5h. The exact command-line syntax is not included in the supplied source, so it should be taken from the tool's built-in help rather than inferred.

## Reporting and Offline Analysis

The reporting workflow supports three principal formats:

| Output | Intended use |
|---|---|
| CSV | Per-module collection data and offline processing |
| XLSX | Styled, multi-sheet workbook for structured review and sharing |
| HTML | Self-contained dashboard with search, sorting, severity badges, and scroll-spy navigation |
| JSON | Severity-ranked audit results with evidence and remediation details |

The offline reporting mode can rebuild XLSX and HTML output from previously collected CSVs without a live Domain Controller connection. That separation is useful when collection happens in a restricted administrative network and review occurs elsewhere.

Each report should be handled as sensitive security data. It may describe privileged principals, delegation settings, certificate infrastructure, ACL exposure, password-policy configuration, and other information useful for attack-path analysis.

## Comparison with Conventional LDAP Reconnaissance

`adit`'s principal technical distinction is its transport. Traditional Active Directory enumeration usually uses LDAP, commonly associated with TCP/389 and LDAP over SSL. `adit` instead uses ADWS over WCF `net.tcp` framing on TCP/9389.

This difference can have operational consequences. Networks and security tools that focus on LDAP may not provide equivalent visibility into ADWS traffic. However, a less common port does not make the activity inherently safe or invisible; Domain Controllers still expose the service, and the assessment account still requires suitable credentials and permissions.

The source does not provide enough detail to benchmark `adit` against a named LDAP collection suite on query speed, completeness, output fidelity, or Active Directory version coverage. Its differentiators are instead architectural: ADWS transport, native proxy support, self-contained Go packaging, and an integrated audit-reporting workflow.

## Scope and Limitations

`adit` is not presented as an exploitation framework. The supplied context identifies no vulnerability, exploit chain, malware, anonymous access, write capability, or confirmed privilege-escalation mechanism. Practical use generally depends on valid NTLM or Kerberos credentials, network reachability to TCP/9389, and sufficient Active Directory permissions.

The exact permission required by each collector and audit rule is not specified. Results should therefore be validated against the directory's intended security model and corroborated with other identity-governance and exposure-management controls before remediation decisions are made.

## Defensive Considerations

Because ADWS may receive less scrutiny than LDAP in some environments, organizations using `adit` should coordinate its operation with monitoring and change-management teams. Domain Controller connections to TCP/9389, associated NTLM and Kerberos authentication, and bulk WS-Enumeration activity are the most relevant operational signals.

Useful safeguards include:

- Restricting TCP/9389 to approved management and audit systems where practical.
- Using dedicated, monitored assessment identities with narrowly scoped permissions.
- Reviewing ADWS logs for unusual hosts, service accounts, repeated enumeration, and bulk retrieval.
- Protecting generated CSV, XLSX, HTML, and JSON files as sensitive assets.
- Prioritizing the reported DCSync, dangerous ACL, `AdminSDHolder`, and ADCS ESC1–ESC4/ESC9 findings.
- Treating `adit` output as a starting point for investigation rather than the sole basis for remediation.

## Conclusion

`adit` offers a distinctive combination of Active Directory reconnaissance, read-only security auditing, and ADWS transport in one binary. Its strongest features are the breadth of its collectors, integrated audit rules, flexible authentication and proxy support, and multiple reporting formats, including offline regeneration from CSV data.

The same capabilities make operational controls important. A tool that can export extensive directory metadata and expose attack paths over TCP/9389 should be governed as sensitive administrative software and deployed only within clearly authorized assessment workflows.

[Full story](http://127.0.0.1:8090/cice-sync.php/en/tool.php?slug=adit-review-read-only-active-directory-reconnaissance-and-audit--cbc4fb)

#adit #Active_Directory #ADWS #Cybersecurity_Tools #Security_Auditing #Identity_Security