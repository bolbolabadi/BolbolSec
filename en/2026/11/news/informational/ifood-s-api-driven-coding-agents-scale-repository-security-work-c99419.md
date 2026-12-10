# iFood’s API-Driven Coding Agents Scale Repository Security Work

![iFood’s API-Driven Coding Agents Scale Repository Security Work](ifood-s-api-driven-coding-agents-scale-repository-security-work-c99419.png)

## Executive summary

iFood has moved repetitive repository maintenance from fragmented team-specific workflows to a centralized Remote Agents Platform. Teams submit a prompt and environment requirements through a REST API, the service schedules a dedicated remote runner, and the runner performs the task inside an isolated sandbox before producing a merge request and related artifacts.

The platform operates across more than 15,000 internal code repositories and has completed over 25,000 runs. iFood reports an average inference cost of US$0.04 per run and says vulnerability remediation through its internal security platform more than doubled.

This is not a vulnerability disclosure. No CVE, affected version, exploitation event, attacker activity, or compromised product is identified. The security relevance lies in how an enterprise architecture combines remote model execution, repository access, infrastructure integrations, and software-delivery workflows at substantial scale.

## A centralized execution layer for coding agents

Before adopting the platform, iFood’s teams developed separate solutions for recurring maintenance work. According to the case study, those implementations repeatedly encountered the same limitation: solving an individual repository task was straightforward, but standardizing execution across thousands of repositories required a common runtime.

The Remote Agents Platform supplies that shared layer. Its entry point is a REST API through which teams request an agentic coding task. The request includes a prompt and the environment requirements needed for execution. The platform then manages the run through three broad stages:

1. A dedicated remote runner is prepared in an isolated sandbox.
2. The coding agent performs the requested repository work.
3. The resulting merge request and generated artifacts are made available.

Progress can be monitored while the task is running. This design separates the business objective from the underlying execution machinery, allowing engineering teams to reuse the same scheduling, isolation, and result-publication model for different maintenance tasks.

## Deterministic work around model-driven execution

The runner combines deterministic operations with agentic behavior. Deterministic steps handle repository cloning, the import of available agent skills, and creation of the working branch. These operations frame the central model-driven phase, which the source says runs GPT-5.6 Luna inside the sandbox.

The workflow ends with another deterministic stage that publishes the merge request and exposes generated artifacts. This structure is significant because it places predictable setup and publication controls around a less predictable reasoning and code-generation phase.

The sandbox runs Ubuntu and includes toolchains for Python, Java, Kotlin, C#, TypeScript, Rust, JavaScript, and Go, as well as general-purpose tools. Beyond the sandbox boundary, agents can interact with Nexus, GitLab, Docker, Snyk, Kubernetes, and AWS. The platform therefore operates across several important trust boundaries: untrusted or semi-trusted repository content, model behavior, connected developer tools, cloud infrastructure, and the merge-request process.

## Workloads and reported scale

The platform is intended for recurring tasks that would otherwise create substantial coordination overhead across iFood’s repository estate. Examples include:

- Validating code against internal standards
- Remediating vulnerable dependencies
- Running code analysis
- Producing proposed code changes through merge requests

iFood reports more than 25,000 completed platform runs. The number illustrates operational throughput, but it does not establish how many repositories received changes, how many changes were merged, or whether every generated artifact received human review.

The cost figure is also notable. iFood reports an average inference cost of US$0.04 per run. At high volume, even a modest unit cost becomes an architectural constraint because tasks can consume tens of thousands of tokens. The company says it selected GPT-5.6 Luna based on a combination of intelligence, efficiency, and execution speed rather than benchmark performance alone.

## Security value: higher remediation throughput

The clearest reported security outcome is improved remediation productivity. According to the case study, vulnerabilities fixed through iFood’s internal security platform increased to more than twice the earlier level.

That metric should be interpreted carefully. It describes the volume of remediation work completed, not the severity of vulnerabilities addressed, the number of distinct issues, or proof that the platform introduced no new defects. Even so, it shows how agentic automation can increase the throughput of repetitive security maintenance when it is applied consistently across a large codebase portfolio.

The platform’s remote execution model can also reduce local inconsistency. Instead of relying on separate scripts, manual processes, and team-specific automation, iFood can apply common operational and isolation mechanisms to recurring work.

## Trust boundaries that shape the architecture

The source does not disclose a vulnerability, but it describes an architecture that inherently introduces security-sensitive trust boundaries.

### Prompts and repository content

A submitted prompt can influence what the agent attempts to do, while repository content may be read or modified during execution. Repository files can therefore become an input to the agent’s reasoning process. If source code, comments, documentation, dependency metadata, or generated files contain adversarial instructions, they may influence tool selection or proposed changes.

### Connectivity to engineering infrastructure

The agent environment can reach Nexus, GitLab, Docker, Snyk, Kubernetes, and AWS. These connections increase operational usefulness, but they also widen the potential impact of excessive permissions, compromised runner credentials, unintended tool calls, or unsafe network access. The case study does not specify the identities used, permitted actions, network restrictions, or secret-handling model.

### Merge requests

Generated changes ultimately flow into merge requests, making authorization, validation, and review critical to the delivery model. The source states that results are published, but it does not explain whether merges require human approval or whether automated policies can accept particular changes.

### API governance

The REST API is described as an internal service for legitimate task delegation. Its security depends on authentication, authorization, auditing, request validation, concurrency management, and resource controls. The materials do not provide enough detail to evaluate those controls or determine whether the API is publicly reachable.

## What the case study does—and does not—establish

The available material establishes a scaled deployment, an isolated-execution model, measurable run volume, a reported unit cost, and improved remediation throughput. It does not establish:

- A CVE or vulnerable product version
- A public attack path
- Exploitation by an external or internal threat actor
- A sandbox escape
- A weakness in the REST API
- The number or severity of vulnerabilities fixed
- The percentage of generated changes merged without modification
- The specific permissions assigned to connected services
- The strength of secret isolation or outbound network filtering

Accordingly, the absence of a technical vulnerability score reflects the lack of a vulnerability record, not a formal audit of the implementation. The platform should be viewed as an architectural case study rather than a security advisory.

## The enterprise significance of sandboxed agent execution

iFood’s approach illustrates a broader shift from standalone developer assistants toward managed agentic runtimes. The important innovation is not a single prompt or model choice, but the infrastructure layer that standardizes execution across thousands of repositories. API-based delegation, dedicated runners, isolated sandboxes, and deterministic result publication provide the backbone for repetitive engineering work.

The reported doubling of vulnerability remediation indicates practical value, while the US$0.04 average inference cost suggests that automation economics may support continued expansion. At the same time, access to repositories, developer platforms, cloud services, and merge-request workflows makes governance inseparable from scale. The case study’s lasting significance is a practical demonstration that secure-by-design agent execution can turn model capability into repeatable enterprise engineering throughput.


#iFood #CodingAgents #AI_Security #SoftwareSupplyChain #DevSecOps #RemoteAgents