# Decepticon Review: Autonomous Red Team Agent with Local Orchestration

![Decepticon Review: Autonomous Red Team Agent with Local Orchestration](decepticon-review-autonomous-red-team-agent-with-local-orchestra-d46136.png)

## What Decepticon Is

Decepticon is an open-source autonomous red-team agent from BitterSecurity. It provides an interactive CLI/TUI for planning and conducting security investigations through an AI-assisted workflow. Rather than acting only as a command wrapper, Decepticon is presented as an orchestration layer that coordinates models, agent skills, local services, and specialist security tools.

The project is currently available as an OSS CLI/TUI that runs its core stack locally with Docker Compose. A full port to Rust is in progress, and a desktop application for Windows, Linux, and macOS is being prepared.

Decepticon is dual-use software. In an authorized red-team environment, it may support reconnaissance, investigation planning, privilege-path analysis, command execution, and report generation. The same capabilities create significant governance concerns when the agent is connected to sensitive networks or credentials.

## Core Architecture

The default local stack starts the following services with Docker Compose:

- LiteLLM
- PostgreSQL
- Neo4j
- Skillogy
- LangGraph
- sandbox

Specialist workloads are started on demand rather than as part of the default stack:

- BloodHound CE for identity and Active Directory analysis
- Sliver C2 for command-and-control operations
- REA/Ghidra for reverse-engineering and binary-analysis workflows

This separation makes Decepticon more than a conventional chatbot interface. The repository includes agent skills, packages, clients, runtime components, containers, configuration, a telemetry gateway, examples, documentation, and a model catalog. The architecture therefore combines local infrastructure with external model access and specialized tooling.

## Supported Platforms

The current installation instructions support:

- macOS on Apple Silicon and Intel
- Linux on amd64 and arm64
- Windows on amd64 and arm64 through native PowerShell or WSL2 with Ubuntu or Kali

Docker and Docker Compose v2 are listed as prerequisites.

## Installation and Onboarding

For macOS, Linux, or WSL2, the documented installer command is:

```bash
curl -fsSL https://decepticon.red/install | bash
```

On native Windows with PowerShell, the documented command is:

```powershell
irm https://decepticon.red/install.ps1 | iex
```

After installation, the interactive setup wizard configures the model provider, API key, and model profile:

```bash
decepticon onboard
```

Starting Decepticon brings up the local core services and opens the terminal CLI:

```bash
decepticon
```

Because the installation path uses a remote script and onboarding stores provider credentials, organizations should review the installer and protect the resulting configuration according to their own software supply-chain and secret-management policies.

## CLI Usage

Typing `/` opens the command menu. Operators can move through the list with the Up and Down keys, press Enter to select a command, and use Tab for completion. Aliases are included in help and autocomplete.

The available excerpt documents several useful commands:

| Command | Purpose |
| --- | --- |
| `/help`, `/shortcuts` | Discover commands or keyboard shortcuts |
| `/model`, `/status` | Choose a configured model or inspect session connections |
| `/plan` | Enter optional Plan mode and provide a planning message |
| `/mode red`, `/mode blue` | Return to Red mode or select Blue investigation mode |
| `/new` | Start a fresh conversation in the same engagement and mode while idle |
| `/sessions`, `/resume` | Browse saved sessions |

The distinction between Red and Blue modes reflects Decepticon's red-team foundation while providing a separate investigation context. The supplied excerpt does not define the precise boundaries between these modes, so their operational behavior should be confirmed in the project documentation before use.

## Practical Security Workflows

Decepticon may be useful for teams that want to combine natural-language planning with repeatable security-tool operation. Plausible uses include:

- Organizing reconnaissance tasks and evidence
- Investigating Active Directory paths with BloodHound CE
- Coordinating Sliver C2 sessions within a controlled lab
- Supporting reverse-engineering analysis with REA/Ghidra
- Maintaining contextual state across investigation sessions
- Producing structured summaries of an engagement

The autonomous-agent model is the main differentiator. Compared with executing individual utilities manually, Decepticon can plan across tools and maintain an ongoing engagement context. Compared with a hosted security assistant, its local service stack may give operators more control over deployment and data paths, although model-provider connections and telemetry may still create outbound-data considerations.

## Advanced Features

Several design choices distinguish Decepticon from a basic command-line wrapper:

### Local orchestration

The default Docker Compose stack runs the agent's core services on the operator's machine. This supports local experimentation and gives red teams a repeatable environment for security-tool integrations.

### Demand-loaded specialist workloads

BloodHound CE, Sliver C2, and REA/Ghidra are available on demand. This can reduce unnecessary resource use during general investigation work while allowing teams to bring specialized tools into an engagement when needed.

### Plan and execution modes

Plan mode provides a separate phase for framing work before execution. Red and Blue modes offer different operational contexts, while `/status` and `/model` expose session and model state directly from the CLI.

### Session management

The `/new`, `/sessions`, and `/resume` commands indicate that conversations can be separated and restored. This is useful for long-running investigations where continuity and a traceable record matter.

### Extensible agent structure

The repository includes dedicated directories for skills, packages, clients, runtime code, configuration, models, and tests. This suggests an extensible framework rather than a fixed script collection, although the supplied excerpt does not document the plugin API or extension-development process.

## Operational Security Considerations

The tool's offensive capabilities make isolation and permission control central to deployment. A useful starting configuration places Decepticon in a segmented lab with dedicated targets and no unnecessary production access.

Container mounts, cloud identities, API tokens, directory-service accounts, and credentials should be limited to the engagement's approved scope. Command-and-control integrations such as Sliver C2 need especially strict containment because they can provide remote command execution. BloodHound CE collection should likewise remain limited to approved domains and accounts.

Human review is valuable before actions such as exploitation, credential access, persistence, lateral movement, or destructive commands. Prompts, plans, tool invocations, command output, approvals, and target changes should also be logged for auditability. Outbound access can be restricted to the required model APIs and package repositories, while installed skills, model profiles, retrieved content, and dependencies are reviewed before being trusted with execution privileges.

## Comparison With Conventional Security Tooling

Decepticon occupies a different position from tools such as nmap, BloodHound CE, or Sliver C2 used independently. Those utilities expose specific capabilities and generally require an operator to coordinate their use. Decepticon instead acts as an AI-assisted orchestration layer that can connect planning, model reasoning, local services, and specialist tools.

That abstraction improves efficiency and can make complex investigations more accessible, but it also expands the control surface. Errors in planning, tool selection, permissions, or model output may affect a multi-step workflow rather than a single command. For sensitive engagements, a controlled deployment with explicit approvals and comprehensive logging is therefore more important than merely selecting the strongest available model.

## Current Limitations and Unknowns

The supplied source does not identify a specific release number, so this review does not assign a version to the analyzed tool. It also does not provide enough implementation detail to conclude whether particular components have exploitable weaknesses.

The project is actively changing: Decepticon is being fully ported to Rust, while the current OSS CLI/TUI remains available for local Docker Compose use. Teams should therefore validate commands and integration behavior against their local checkout rather than assuming that the future desktop application will behave identically to the CLI.


#Decepticon #RedTeamTools #CybersecurityAutomation #AIAgents #OffensiveSecurity #DualUseSecurity