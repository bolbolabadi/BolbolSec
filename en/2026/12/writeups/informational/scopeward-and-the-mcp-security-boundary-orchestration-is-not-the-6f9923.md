# Scopeward and the MCP Security Boundary: Orchestration Is Not the Same as Scope Enforcement

![Scopeward and the MCP Security Boundary: Orchestration Is Not the Same as Scope Enforcement](scopeward-and-the-mcp-security-boundary-orchestration-is-not-the-6f9923.png)

## Executive Summary

The available intelligence does not describe a vulnerability in Scopeward. Instead, it describes a security-orchestration project designed to place multiple scanners behind a common scope, audit, normalization, and reporting layer.

That distinction matters because AI agents and MCP integrations expand both productivity and the potential impact of misconfigured security tooling. Scopeward attempts to address a real operational problem: an agent or operator may invoke more than one scanner, combine their results, and accidentally report findings against hosts that were never part of the authorized assessment.

The project documentation states that Scopeward's own tools validate targets against `scope.yaml`, refuse out-of-scope scans, remove third-party web findings from generated reports, and append scans, exports, and refusals to `logs/audit.jsonl`. It also treats scanner output as untrusted by escaping report content and applying a script-blocking Content Security Policy.

The important boundary is that the independently registered `zap`, `semgrep`, and `trivy` MCP servers do not read `scope.yaml`. Scopeward's reporting process can filter out-of-scope web findings, but filtering a report is not equivalent to preventing an underlying scanner from acting. This is an architectural risk consideration, not a demonstrated exploit: the supplied context does not show that Scopeward can be abused to bypass scope controls or that an unauthorized scan has occurred.

## Research Question

The relevant research question is not whether Scopeward contains a known exploit. The supplied sources do not support that question. Instead, they describe how Scopeward attempts to make multi-scanner, agent-assisted security assessments safer and more governable.

Three subquestions follow:

1. Can Scopeward centralize authorization and audit controls across OWASP ZAP, Nuclei, Semgrep, and Trivy?
2. Does Scopeward protect its reporting pipeline against hostile scanner output?
3. Where do Scopeward's controls end when AI-agent clients can invoke the underlying MCP servers directly?

The evidence answers these questions only at the level of documented product behavior and architecture. It does not include independent testing, source review results, measured bypass rates, adversarial experiments, or incident telemetry.

## What Scopeward Is

Scopeward is not presented as a replacement vulnerability scanner. It is a workflow layer around existing tools. According to the README, it connects open-source scanners to AI agents such as Claude Code through MCP while adding four main governance functions:

- **Scope enforcement:** Scopeward tools check target inputs against `scope.yaml` and refuse out-of-scope targets.
- **Auditability:** Scans, exports, and refusals are appended with timestamps to `logs/audit.jsonl`.
- **Finding consolidation:** Results from ZAP, Nuclei, Semgrep, and Trivy are normalized, deduplicated so that one finding can retain multiple locations, and ranked with CWE, OWASP Top 10, and CVSS data where available.
- **Safer report delivery:** HTML, PDF, Markdown, and JSON outputs are supported, with scanner output treated as untrusted and HTML reports using a script-blocking Content Security Policy.

The project also states that services bind to localhost and that Nuclei runs without interactsh by default. These defaults reduce accidental external interaction and limit unnecessary data exposure.

The example workflow uses OWASP Juice Shop as a local practice target. The documentation describes a conventional assessment flow: define scope, run web and code scans, import ZAP alerts, and generate a report.

## Documented Methodology

The sources do not describe a formal research methodology. They provide a product README containing architecture claims, feature descriptions, setup commands, sample scope configuration, tool registrations, and a roadmap.

The observable evidence therefore consists of:

- Claims that Scopeward checks scan targets against `scope.yaml`.
- A sample scope file containing engagement metadata, allowed hosts, wildcard subdomain rules, and CIDR ranges.
- Claims that out-of-scope requests are refused and third-party web findings are dropped from reports.
- A documented audit destination, `logs/audit.jsonl`.
- A described MCP tool set: `show_scope`, `nuclei_scan`, `zap_export`, `code_scan`, and `generate_report`.
- Documented output formats and report-hardening measures.
- An explicit warning that the `zap`, `semgrep`, and `trivy` MCP servers do not read `scope.yaml`.

No benchmark, test corpus, adversarial scan, bug bounty report, CVE record, exploit payload, or affected release is included. The label “Exploit Code README 107 lines” appears to be a catalog annotation rather than evidence of exploit code.

## Evidence and Architectural Analysis

### 1. Scope enforcement is strongest at the Scopeward tool boundary

The clearest documented control is that Scopeward's own tools enforce the contents of `scope.yaml`. This is a meaningful design improvement over giving an AI agent unrestricted access to several scanners independently. A shared policy can reduce accidental authorization drift and make refusal behavior visible.

The sample configuration also shows a distinction between exact hosts and wildcard hosts. For example, `"*.staging.acme.example"` is documented as covering subdomains but not the apex. Such rules require careful implementation and testing because boundary errors in wildcard, DNS, redirect, or CIDR matching could alter the authorized target set.

The README's claim that out-of-scope third-party web findings are removed from reports is also useful. However, this is a reporting-stage safeguard, not proof that the scanner never contacted or tested the third party.

### 2. Report filtering and action prevention are different security properties

The README explicitly states that the external `zap`, `semgrep`, and `trivy` MCP servers do not read `scope.yaml`. Scopeward can filter out-of-scope web findings when producing its own reports, but that behavior cannot by itself prevent an external server from scanning, crawling, analyzing, or exporting in the first place.

This creates an architectural separation of concerns:

| Layer | Documented responsibility | Does it enforce `scope.yaml`? |
|---|---|---|
| Scopeward MCP tools | Scan, import, generate, and report within the project workflow | Yes |
| `zap` MCP server | Spidering, active scanning, and alert retrieval | No |
| `semgrep` MCP server | Static analysis | No |
| `trivy` MCP server | Dependency, secret, and misconfiguration scanning | No |
| Report generator | Excludes out-of-scope web findings | Yes, as a report filter |

From a defender's perspective, this is the most consequential detail in the supplied material. It does not establish a vulnerability, but it identifies a policy-enforcement boundary that an operator could misunderstand. An AI-agent client with direct access to the separately registered MCP servers may be able to invoke tools outside Scopeward's policy path, depending on the tools' own credential and network restrictions.

### 3. Audit logging improves accountability but is not independently verified

Appending scans, exports, and refusals to `logs/audit.jsonl` supports engagement review and incident reconstruction. The supplied context does not describe tamper resistance, centralized retention, log integrity validation, synchronization across agents, or behavior after log rotation. It also does not clarify whether direct activity against the external MCP servers is visible in this file.

The feature is therefore valuable as documented, but it should not be interpreted as a complete audit boundary for every tool invocation in the environment.

### 4. Untrusted scanner output is handled as a reporting concern

The README says scanner output is escaped and reports use a script-blocking Content Security Policy. This addresses a realistic reporting risk: vulnerability titles, request data, response snippets, or other scanner-controlled strings may contain hostile HTML or script content.

The sources do not provide the policy details, supported-output test results, or evidence that every export format enforces equivalent protections. Markdown, JSON, PDF, and HTML can have different parser and rendering behaviors, so the effectiveness of the controls should not be generalized beyond the documented implementation without testing.

## What the Researchers Demonstrated

Strictly speaking, the sources do not demonstrate research results in the conventional sense. They document Scopeward's intended behavior and architecture. The demonstrated evidence supports the following limited conclusions:

- Scopeward is designed as a scope-, audit-, and report-oriented orchestration layer.
- Scopeward provides MCP-accessible tools that consult `scope.yaml`.
- The project separately registers MCP servers for ZAP, Semgrep, and Trivy that do not consult `scope.yaml`.
- The documentation claims report filtering, output escaping, localhost binding, and a script-blocking Content Security Policy.
- No vulnerability record, exploit, affected version, compromise, or security incident is supplied.

## Interpretation and Practical Implications for Defenders

The following is interpretation rather than a tested finding:

Scopeward may reduce operational risk when used as the only MCP-facing entry point for scanner operations and when agents cannot access the underlying integrations directly. In that model, scope checks and report filtering reinforce one another, while the audit log records activity.

The risk increases when the external MCP integrations are exposed alongside Scopeward without equivalent target restrictions. In that arrangement, Scopeward's report filter may conceal the consequence of an unauthorized action without reversing it. A defense-in-depth design would therefore place authorization, network egress, credential scope, and target restrictions at the scanner or MCP boundary as well as inside Scopeward.

The distinction also applies to AI agents. A natural-language request can combine multiple tools, and an agent may select a direct server rather than the Scopeward wrapper. A tool registry alone does not guarantee that every path is policy-aware. Operational governance therefore needs to match the actual tool graph, not just the intended workflow shown in `.mcp.json`.

## Limitations

This assessment is constrained by several factors:

- The two supplied entries are effectively duplicates of the same README rather than independent sources.
- They identify no Scopeward release, commit, tag, or affected version.
- They contain no code-level review, executable proof of concept, advisory, or incident report.
- They provide no measurements for scope-matching accuracy, report filtering, CSP enforcement, or MCP authorization.
- They do not establish whether direct access to the `zap`, `semgrep`, and `trivy` MCP servers bypasses any network or credential controls.
- They do not document how redirects, DNS changes, HTTP host-header differences, IPv6, proxy behavior, or ambiguous wildcard rules are handled.
- The repository path differs between the entries: one shows `https://github.com/FlologixAI/scopeward`, while the other shows `https://github.com/Flologix/scopeward`. The supplied context does not resolve which is canonical.
- The upstream maturity labels—alpha for the ZAP MCP add-on, beta for Semgrep MCP, and experimental for trivy-mcp—indicate development status, not known vulnerabilities.

Accordingly, the appropriate classification is informational. A more specific vulnerability assessment would require an advisory, affected-version range, reproducible behavior, source diff, or incident artifact.

## Conclusion

Scopeward's value is operational: it proposes a centralized policy, audit, and reporting model for security scanners exposed to AI agents. The supplied material does not support treating the project as vulnerable or compromised. Its most important documented caveat is equally practical: only Scopeward's own tools consume `scope.yaml`, while the separate ZAP, Semgrep, and Trivy MCP integrations do not. Effective use therefore depends on controlling every invocation path, not only the report and wrapper layer.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=scopeward-and-the-mcp-security-boundary-orchestration-is-not-the-6f9923)

#Scopeward #MCP #AI_agents #security_scanning #OWASP_ZAP #scope_enforcement