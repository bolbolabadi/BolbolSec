# Semgrep Preflight: AI-Driven Pre-Merge Code Review for Security and Logic Bugs

![Semgrep Preflight: AI-Driven Pre-Merge Code Review for Security and Logic Bugs](semgrep-preflight-ai-driven-pre-merge-code-review-for-security-a-c2fafa.png)

# Semgrep Preflight: Pre-Merge AI Code Review for Security and Logic Bugs

## What It Is
Semgrep Preflight is a new AI reviewer from Semgrep that runs on pull requests and merge requests and is available now in open beta. According to Semgrep, it reviews changes the way an experienced engineer would, reasoning about intent, tracing call paths, and challenging its own conclusions to surface security issues, logic bugs, and correctness problems before code merges.

## The Volume Problem It Targets
The announcement cites GitHub's 2026 report, which puts developer commits across public and private repositories at 34.3 billion for the year (more than three times the level two years prior) and notes that over 40% of pull requests are now drafted by an agent. With both volume and AI-authored code rising, automated pre-merge review is positioned as a necessary control layer.

## How It Works
Preflight first works out what a pull request is trying to do and what the author — human or agent — has already verified. It then digs into what the change touches, going deepest on risky areas such as authentication, infrastructure boundaries, and tenancy, to determine whether a real security or correctness problem exists.

### Two Review Scopes
Review scope can be switched between:

- **Focused Security Review**: the deepest security review, covering common vulnerabilities, authorization bugs, and tracing likely attack paths such as injection and broken access control through the codebase.
- **Full Code Review**: security and correctness in one pass, catching logic bugs, infrastructure misconfigurations, and performance problems alongside standard security checks.

### Adversarial Analysis
Before any finding reaches a developer, a second agent attempts to disprove the first pass's findings. Only findings that survive the challenge are reported, so what reaches a developer has already been tested from a second angle.

### Historical and Cross-Repo Context
Preflight searches past pull requests and branches to see how a feature evolved, so it reviews a change in light of earlier decisions, findings, and discussions. It can also follow a change across files, related pull requests, and repositories, catching issues a line-by-line diff would miss, such as a change in one file that breaks a caller in another.

## Practical Features in the Pull Request
- **Findings as comments**: each comment includes severity, the problem, how to fix it, code evidence, and a link back to the issue in Semgrep AppSec Platform.
- **Beyond the diff**: cross-file and cross-repo findings appear in a single comment that refreshes on every run, with resolved items struck through.
- **In-PR triage**: developers respond as they would to any reviewer. Threads close when the issue is fixed and reopen if it regresses.
- **Dismissal commands**: reply `/fp` with a reason to dismiss a false positive, or `/ar` to accept a risk; the decision syncs to Semgrep AppSec Platform.
- **Optional merge blocking**: configure a policy to block merges on high or critical findings until they are fixed or triaged.
- **Fail-open timeouts**: available so a failed Preflight run does not block the team.

## How It Compares Within the Semgrep Stack
Semgrep positions Preflight between two complementary offerings:

- **Semgrep Guardian** secures code as agents write it, so known issues never get authored in the first place.
- **Semgrep Preflight** reviews the change at the pull-request boundary, before merge.
- **Semgrep Agentic Workflows** hunts for vulnerabilities already in production codebases.

Each layer targets a different stage of the software lifecycle.

## Vendor-Supplied Effectiveness Signal
The announcement reports a replay over thousands of merged open-source pull requests in which 58% of findings Preflight flagged were issues that maintainers later fixed in subsequent pull requests. This is a vendor-supplied metric from an internal replay, not an independent benchmark, and should be weighed accordingly when assessing detection coverage.

## Caveats From the Source
The announcement also mentions that Preflight "discovered new vulnerabilities currently going through responsible disclosure." The source does not name an affected product, version, CVE identifier, weakness class, or timeline, so this fragment is not actionable on its own. It is best treated as a hint that public disclosures may follow through the normal Semgrep channels.

## Practical Usage Notes
Because Preflight operates inside the pull request workflow, day-to-day usage is largely through the in-PR comment thread rather than a CLI. Two interaction commands are explicitly documented in the source:

```
/fp <reason>   # dismiss a finding as a false positive
/ar <reason>   # accept a finding as a known risk
```

Both decisions sync to Semgrep AppSec Platform.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=semgrep-preflight-ai-driven-pre-merge-code-review-for-security-a-c2fafa)

#Semgrep #Semgrep_Preflight #AppSec #CodeReview #DevSecOps #AI