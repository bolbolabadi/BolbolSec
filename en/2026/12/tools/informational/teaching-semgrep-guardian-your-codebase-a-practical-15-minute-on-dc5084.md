# Teaching Semgrep Guardian Your Codebase: A Practical 15-Minute Onboarding Walkthrough

![Teaching Semgrep Guardian Your Codebase: A Practical 15-Minute Onboarding Walkthrough](teaching-semgrep-guardian-your-codebase-a-practical-15-minute-on-dc5084.png)

## Overview

Semgrep Guardian is positioned as a real-time scanning layer for AI-assisted coding workflows. Files written by a coding agent are inspected at the moment of creation, before any commit, and findings are surfaced in time for the agent (or the developer) to address them on the spot. The recently published setup guide from Semgrep walks through how to move Guardian beyond its default behavior so that it reflects the specific helpers, conventions, and historical risk profile of a given codebase.

## What Guardian does by default

Out of the box, Guardian runs Semgrep's `guardian-default` ruleset. According to the source, the ruleset covers common vulnerability classes and is described as particularly effective against issues that AI-generated code tends to introduce, including authorization flaws such as BOLA and IDOR. A SQL injection dropped into a route by a coding agent is offered as a representative example of the type of finding Guardian is designed to interdict before the change reaches version control.

Defaults, however, are by definition codebase-agnostic. They cannot know whether a helper such as `sanitizeFilename()` already neutralizes a path traversal risk, whether MD5 was banned across the organization last quarter, or whether a recently reported SSRF finding should now be encoded as a custom pattern. The article frames this gap as the motivation for the two additional configuration layers beneath the defaults.

## The three-tier rule architecture

| Layer | Scope | Location | Intended use |
|---|---|---|---|
| Default rules | Every Guardian user | `guardian-default` in Semgrep | Common vulnerabilities irrespective of codebase |
| Organization custom rules | Every repository in the org | Semgrep organization settings | Patterns that recur across repos: risky library calls, banned crypto functions |
| Developer rules | A single repository | `.semgrep/guardian-rules/` in that repo | Helpers, paths, and conventions unique to that codebase |

The article argues that useful coverage depends on filling in the lower two rows. The author also observes that coding agents have proven capable writers of Semgrep rules, an observation that motivates the article's center-piece: a single prompt that bootstraps both rows in roughly fifteen minutes.

## Validating the installation

The recommended verification target is OWASP Juice Shop, the deliberately insecure reference application maintained by OWASP. The article's procedure forks `juice-shop/juice-shop`, creates a `guardian-testing` branch, and installs the official Semgrep plugin through Claude Code:

```
gh repo fork juice-shop/juice-shop --clone --default-branch-only -- --depth 1
cd juice-shop
git switch -c guardian-testing
claude plugin install semgrep@claude-plugins-official
```

The excerpt cuts off before the full validation commands appear in the supplied material. The article's stated intent is that the operator can return, observe that Guardian has absorbed the codebase's security context, and answer the practical question "is this actually working?" with concrete evidence rather than a green install indicator. The same prompt is presented as compatible with Copilot, Codex, and Antigravity, although the author notes that most personal testing was performed in Claude Code.

## The role of the Semgrep MCP server

The Semgrep MCP server sits alongside Guardian in the described workflow, supporting the customization process by exposing Semgrep capabilities directly to the coding agent. From the supplied material, the MCP integration is treated as a means to incorporate prior bug bounty findings and penetration test reports into the ruleset, rather than as an enforcement mechanism in its own right.

## What the article does not provide

The piece is a setup and validation guide, not a vulnerability disclosure. It supplies no CVE identifier, no affected-version range, no indicators of compromise, no demonstrated bypass of Guardian, and no quantitative metric such as detection rate or false-positive rate. Findings produced against OWASP Juice Shop are, by design, against an intentionally vulnerable training target; they are not evidence of how Guardian performs against a production application. Compatibility claims for coding agents other than Claude Code are not coupled with a supported-version matrix in the supplied text.

## Takeaways for security teams

The article is most useful as a blueprint for operationalizing an in-editor static analysis layer in front of AI-generated code. Its strongest message is that a completed installation is not the same as a working detection pipeline: the ruleset has to be made aware of internal helpers, past findings, and team conventions before it can credibly answer the question "did Guardian catch what matters?" Treat the defaults as scaffolding, expect to invest in the organization and repository layers, and validate against a controlled target before trusting the output against production code.


#Semgrep #Guardian #SAST #AI_Coding_Security #OWASP_Juice_Shop #DevSecOps