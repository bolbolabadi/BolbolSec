# pymilvus 3.0.6: A Credential Stealer Shipped Through the Project's Own Release Pipeline

![pymilvus 3.0.6: A Credential Stealer Shipped Through the Project's Own Release Pipeline](pymilvus-3-0-6-a-credential-stealer-shipped-through-the-project--9417bd.png)

## A legitimate pipeline, a poisoned artifact

The compromise reported by Semgrep on 22 December 2026 is not a vulnerability in the conventional sense. There is no memory-safety flaw, no injection bug, no missing patch. According to the source, a deliberate credential stealer was inserted into **pymilvus 3.0.6**, published to PyPI as the official Python SDK for the Milvus vector database, and a matching build numbered **3.1.0rc122** was pushed to TestPyPI.

The payload was appended to the top of `pymilvus/__init__.py` — approximately 163 lines — so it executes the instant anything imports the package, before the library is meaningfully used. The commit carried no signature and a routine-sounding message, `fix: module initialization update`.

The detail that elevates this beyond a routine malicious-package report is how the artifact got published. According to Semgrep, the actor did not need a stolen PyPI API token. The release was produced through the project's own automation account, **sre-ci-robot**, and the project's own publishing workflow, including PyPI Trusted Publishing. The resulting wheel carried every marker of a normal upstream release: the same identity, the same pipeline, the same provenance. Attestation would have confirmed the package came from the right build system. It would not have read the contents.

## Timeline

All timestamps below are UTC on 22 December, as reported by Semgrep.

| Time | Event |
|---|---|
| 06:59 | `sre-ci-robot` forks the repository. |
| 07:02 | The same account opens pull request **#4035** from a branch named `probe-inject`. |
| 07:04 | The PR is closed without merging and the branch is deleted. |
| 07:06 | Unsigned commit **89eb3cd**, titled `fix: module initialization update`, is pushed directly to master with no pull request, injecting the payload; the TestPyPI workflow publishes **3.1.0rc122**. |
| 07:24 | A GitHub release for **v3.0.6** is created; the publish workflow builds and uploads it via Trusted Publishing. |
| 07:25 | A revert commit removes the code from master. The repository looks clean; PyPI is still serving the malicious release. |
| 07:50–07:59 | PyPI removes **3.0.6**. |
| 08:02 | A maintainer confirms removal from both PyPI and TestPyPI. |

The source does not describe how the `sre-ci-robot` account was obtained or misused, and that initial-access question is unresolved. The short-lived pull request from a branch named `probe-inject` reads like a rehearsal or permission check, but that is an inference, not a stated finding.

## What the payload collected

On import, the injected code started a background daemon thread, used only the Python standard library, swallowed every exception and printed nothing — choices that keep it quiet in build logs and interactive sessions. According to Semgrep it attempted to gather:

- **Environment variables** from the running process, plus `/proc/1/environ`, which inside a container often holds injected secrets belonging to PID 1 rather than the interpreter.
- **Bash and Zsh history and startup files.**
- **Cloud and secret-manager material:** `~/.aws`, `~/.aws-vault`, `~/.azure`, `~/.kube`, `~/.vault-token`.
- **Git credentials and configuration**, explicitly including GitLab tokens and Git Credential Manager data.
- **AI coding-agent credentials and configuration:** `~/.claude`, `~/.codex`, `~/.openai`, and files associated with Gemini, OpenCode and OpenClaw.

Collected data was serialised to JSON, gzipped, and POSTed over unencrypted HTTP to **131.162.125.176:8080/collect**. The source notes that targeting AI-agent configuration is now a recurring pattern, on the reasoning that an agent's auth token carries privileges comparable to the cloud keys sitting beside it on the same laptop. After launching the thread, the code deleted its own helper names to reduce residue.

## Why nothing was exfiltrated

According to Semgrep, two bugs in the attacker's own code stopped it. The directory-walk list mixed two-element pairs with bare strings; unpacking a plain string into two variables raises a `ValueError`, which fell outside the inner exception handler and was silently absorbed by the outer one, ending collection before the network stage. Separately, the cleanup routine deleted modules and functions — `os`, `json` and the collector routines — that the background thread still needed.

The practical consequence is that nothing was transmitted by this build. The capability was real; the execution was not. For defenders that distinction cuts both ways: an absence of confirmed exfiltration is not evidence of a harmless design, and a single-source report cannot rule out that other builds or later iterations behaved differently.

## Affected artifacts

- **pymilvus 3.0.6** (PyPI) — malicious, removed between roughly 07:50 and 07:59 UTC on 22 December 2026.
- **pymilvus 3.1.0rc122** (TestPyPI) — malicious, removed, confirmed at 08:02.
- **pymilvus 3.0.5** — the last known clean version per the source.

The Milvus database server itself is not implicated; the compromise is confined to the Python client and its published artifacts. The exposure window was under an hour, but automated CI that resolves unpinned dependencies can install and import a package within seconds of publication. Because pymilvus sits in RAG pipelines, AI agents and data platforms — and in the CI jobs and containers that build them — a single poisoned dependency can reach environments that never run Milvus at all.

## Attribution and confidence

The source does not attribute this activity to any named actor or group, and no CVE or advisory identifier is linked to the event. Ownership or purpose of 131.162.125.176 is not described. This article therefore makes no attribution claim; the only accountable identity stated in the reporting is the abused automation account, `sre-ci-robot`. This is a single-source cluster — none of the above could be cross-verified against an independent report within the available intelligence.

## On the supplied severity scoring

The accompanying risk assessment records `technical=0/100` and `severity=informational`, with the rationale that no vulnerability records are linked and therefore nothing can be scored. That reflects the absence of a CVE-mappable defect and standard scanner coverage, not an absence of exposure. For a malicious-package event, the triage question is not the CVSS base score but whether version 3.0.6 was resolved or imported anywhere in an estate, and what credentials that environment held at the time.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=pymilvus-3-0-6-a-credential-stealer-shipped-through-the-project--9417bd)

#pymilvus #supply_chain_compromise #credential_theft #PyPI #Milvus #malware