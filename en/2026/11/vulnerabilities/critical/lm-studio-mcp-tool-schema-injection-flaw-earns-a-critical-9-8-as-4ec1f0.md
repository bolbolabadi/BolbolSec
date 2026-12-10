# LM Studio MCP Tool Schema Injection Flaw Earns a Critical 9.8 as Pwn2Own Researchers Turn Model Tooling Into an Execution Path

![LM Studio MCP Tool Schema Injection Flaw Earns a Critical 9.8 as Pwn2Own Researchers Turn Model Tooling Into an Executio](lm-studio-mcp-tool-schema-injection-flaw-earns-a-critical-9-8-as-4ec1f0.png)

## The headline: schema metadata became executable code

The Zero Day Initiative has published advisory ZDI-26-1121, describing a critical vulnerability in LM Studio and assigning it CVE-2026-133995 with a CVSS score of 9.8. The vector is as blunt as it gets in modern scoring: AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H — network-reachable, low complexity, no privileges required, no user interaction, and complete compromise of confidentiality, integrity, and availability.

The technical root cause is narrow but consequential. According to the advisory, the flaw exists within the processing of MCP tool schemas. The issue results from the lack of proper validation of a user-supplied schema before using it to generate code. An attacker can leverage this vulnerability to execute code in the context of the service account.

That single sentence captures why this belongs in the top tier of AI-tooling vulnerabilities. Model Context Protocol servers advertise their capabilities through JSON Schema descriptions, and LM Studio was turning that schema content into generated code without validating it first. Metadata describing a tool became the program that ran.

## Why the MCP surface matters more than the CVE number

MCP has become the connective tissue for desktop AI applications, letting a client such as LM Studio enumerate tools exposed by external servers and invoke them on the user's behalf. Those servers are, in the vast majority of cases, third-party code — installed from public registries, cloned from GitHub repositories, or pointed at by a community directory.

That topology makes schema content an unusually attractive injection target. A schema is data, arrives over the network, and is trusted implicitly by clients that expect it to be inert. When a client renders a schema into a code path without validation, the trust boundary moves: a malicious or compromised MCP server no longer needs to win a prompt argument, it only needs to describe its tools accurately and maliciously.

The advisory's own scoring carries the honest weight here. Unauthenticated, network-based, low-complexity code execution is a critical condition by definition, and the 9.8 reflects that rather than an assumption about attacker sophistication.

## What an attacker gains

Execution occurs in the context of the service account, which means the outcome is bounded by that account's permissions rather than by a sandbox, unless the deployment adds one. In practical terms, exploitation offers:

- **Confidentiality**: reading local files reachable by the service account, including API keys, model credentials, configuration data, and any tokens the user keeps in their environment.
- **Integrity**: modifying or deleting user files, tampering with LM Studio configuration, and installing additional tooling that provides persistence across restarts.
- **Availability**: terminating or hijacking the LM Studio process and disrupting local automation or workflows that depend on it.

LM Studio's deployment profile sharpens the concern. It is a desktop application a person runs locally while wiring it to local or remote LLM backends and to MCP servers. On a developer workstation, a process running at user or service privilege typically sits close to SSH keys, cloud credentials, and source code, and frequently operates on networks without strict egress filtering.

## The disclosure path and the fix

This vulnerability came through the Pwn2Own program. It was reported to the vendor on 2026-06-02 and released publicly in a coordinated disclosure on 2026-11-24, with the advisory updated the same day. The researchers credited are Nikolaos Mourousias (@deltaclock), Caue Obici (@caueobici), and Bruno Halltari (@BrunoModificato) of OtterSec.

The vendor fix is available in LM Studio 0.4.16, with release notes at https://lmstudio.ai/changelog/lmstudio/lmstudio-v0.4.16.

The advisory excerpt does not enumerate a precise affected version range, so the operational reading is straightforward: builds earlier than 0.4.16 should be treated as potentially affected, and 0.4.16 or later should be treated as patched.

## What the public record does not settle

Several details remain outside the material provided, and it is worth saying so plainly rather than filling the gaps with plausible-sounding assumptions:

- The specific schema fields or templates involved in code generation are not disclosed.
- The required MCP transport and topology — stdio versus HTTP/SSE, local client versus configured endpoint — is not specified.
- It is not stated whether exploitation can be triggered purely by a remote model response.
- The advisory does not list affected versions prior to 0.4.16.

What the scoring vector does establish is that no prior authentication, no user interaction, and low attack complexity are required. What the advisory text establishes is that an attacker must get a crafted schema into LM Studio's schema-handling logic, which in practice means operating, controlling, or poisoning an MCP server the victim has configured and connected to.

## The broader pattern

ZDI-26-1121 is a clean illustration of a recurring architectural weakness in the AI tooling ecosystem: clients that consume third-party descriptors and then translate those descriptors into executable behavior. The fix belongs in the schema-processing layer, and its arrival in 0.4.16 is meaningful — but the class of problem is not LM Studio-specific. Any client that treats an MCP server's advertised schema as trusted input shares the same exposure profile.

That is the story here beyond a single CVE number. Tool descriptions are a new control surface, and the industry is still learning to validate them.


#LMStudio #MCP #CVE-2026-133995 #CodeInjection #AIVulnerability #Pwn2Own