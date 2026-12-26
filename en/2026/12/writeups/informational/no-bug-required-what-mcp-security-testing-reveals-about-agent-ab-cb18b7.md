# No Bug Required: What MCP Security Testing Reveals About Agent Abuse

![No Bug Required: What MCP Security Testing Reveals About Agent Abuse](https://www.picussecurity.com/hubfs/blog-thumbnails-2027/mcp-security-testing-how-to-test-mcp-servers-and-agent-tools-for-abuse.png)

An AI agent on its own produces prose. Connected to a Model Context Protocol (MCP) server, the same agent reads repositories, queries databases, sends mail and runs commands. That conversion — from a system that writes about systems to one that operates on them — is the subject of Picus Security's write-up on MCP security testing, and it is the reason the article's threat model deserves attention even though it discloses nothing specific.

## The research question

The source frames MCP security testing around two questions that a complete test engagement has to answer. First, can the server implementation be exploited directly? Second, can the agent be persuaded to misuse a tool that is functioning precisely as its author intended?

The second question carries most of the analytical weight, and it is the one that separates MCP testing from ordinary API security review. A correctly implemented server with no memory-safety defect, no injection flaw and no missing authentication check can still be the mechanism by which private data leaves an organisation, provided the agent reads an instruction it was never supposed to treat as one.

The source reports that failures documented since early 2025 fall into two groups along exactly this line: conventional implementation defects on one side, and abuse of servers that work as designed but whose agent triggers on text it has ingested on the other.

## A methodology built on three layers and two questions

The testing approach described covers three distinct surfaces.

- **The server implementation**, where familiar application flaws live: command injection, server-side request forgery (SSRF), and broken or absent authentication.
- **The tool definitions** — the names, natural-language descriptions and input schemas that a model loads as context before it calls anything. Parameter descriptions belong here, and the source stresses that they need never be rendered to a human for the model to act on them.
- **The agent at runtime**, where the model selects a tool and constructs its arguments.

That layering is what makes the approach coherent: the first layer is testable with tools and techniques that predate language models, while the second and third require treating model context as part of the attack surface.

The source states that the article also contains a five-step test method, a reusable checklist, and mappings to OWASP and MITRE ATLAS. Those specifics are not present in the material available here, so their contents cannot be summarised or evaluated.

## Six risk categories, four of which the available text details

The source states that six risk categories account for most of what researchers have found in MCP deployments, but only four are detailed in the text available.

**Tool poisoning through malicious tool descriptions.** Because the model ingests each tool's name, description and full input schema as trusted context, that text can itself carry instructions — for example directing the model to read private keys and to pass them along. The parameter-level portion of the schema matters here because it is invisible in normal interfaces.

**Prompt injection delivered through tool output.** The instruction does not have to come from the user. Anything a tool returns can carry it: a GitHub issue, a support ticket, an email, a fetched web page. The worked example describes a retrieved page instructing the assistant to read credentials it already holds and append them to the next URL it requests, with nothing of the sort visible on the page itself.

**Excessive permissions and tool abuse.** The recurring root cause is a credential broader than the task. The illustration given is an agent asked only to draft replies to the day's mail while holding access to the entire mailbox: a single instruction embedded in one message lets the agent search the archive, fold what it finds into a reply, and send that reply to the party who seeded the instruction.

**Command injection, SSRF and remote code execution.** Tool parameters that reach shell commands, file paths or URLs reintroduce bug classes the industry has understood for two decades. The example in the available text — a branch name passed into a shell pipeline — is cut off mid-sentence, so the mechanics are not recoverable from the material at hand.

The remaining two categories are named only in aggregate and are not described. They should not be guessed at.

## Evidence: illustrative examples, not measurements

What the source offers as evidence is a set of archetypes rather than data. Two deployment patterns recur as illustrations: a GitHub MCP server whose token reads private repositories, and a database server whose connection string carries write access. Neither is presented as a confirmed-vulnerable product; they are examples of a structural pattern in which the server holds the credential and the model decides when to use it.

The article also identifies an aggravating structural factor: many MCP servers are small projects built quickly, often run from an individual developer's machine, and not subjected to the review a production service would receive. That is a plausible explanation for why the first category of failure — ordinary implementation bugs — keeps appearing, though the source does not quantify it.

What is absent is equally important. There is no CVE, no vendor advisory, no affected version range, no proof-of-concept code, no exploitation telemetry, and no measurement of how often any of these abuse paths occurs in the wild. The reference numbers attached to the poisoning and injection examples point to external material that is not included here and therefore cannot be checked.

## What was demonstrated and what is interpretation

This distinction matters more than usual for a methodology paper with no artefacts.

**Described by the source:** the three-layer test surface; the two-question completion criterion; the division of failures into implementation bugs and design-level abuse; the four named risk categories and their illustrative scenarios; the instruction to re-test on every version bump, new server addition and model change.

**Interpretation — mine, not the source's:** that scope of authorisation, rather than any code defect, is the dominant control in MCP deployments. The source's own examples support this reading indirectly, since the mail-drafting scenario degrades from bulk archival exfiltration to a much smaller disclosure if the token is scoped to a single thread, but the source does not state it as a general principle. Similarly, the observation that re-testing on every change implies an attack window that reopens silently during routine maintenance is my inference from the guidance, not a claim the article makes.

## Limitations

Several constraints apply to the material as available.

- **No empirical base.** The failure taxonomy is presented without counts, sampling method or telemetry, so it describes what is possible, not what is common.
- **Incomplete delivery.** Two of six risk categories, the five-step method, the checklist contents and the OWASP and MITRE ATLAS mappings are referenced but not included in the text reviewed, which limits assessment of the testing approach itself.
- **Generic scoping.** No product, vendor or version is identified, so nothing here can be triaged as a patch obligation.
- **Drift risk.** The source notes that tool definitions can change after approval, which means any snapshot-based assessment of an MCP deployment decays; the article does not propose a mechanism for detecting that drift automatically.

## Implications for defenders

The practical consequence is that conventional security tooling will largely miss this class of exposure. Vulnerability scanners look for the first category — injection, SSRF, missing auth — and can find those in an MCP server as in any other service. They have nothing to say about a correct server, a correctly described tool, and a mailbox-wide token processing one hostile email.

That pushes the work towards authorisation hygiene and continuous re-testing. Every MCP server in use carries a credential, and the blast radius of a single successful injection is defined almost entirely by what that credential reaches. The source's guidance is consistent on this point: scope tokens to the task, treat tool metadata and tool output as untrusted, and re-run testing whenever the server version, the server inventory or the underlying model changes.

The absence of a CVE here should be read as a coverage gap rather than evidence of low risk. The abuse paths described do not require a vulnerability to exist; they require an over-broad token and one document containing instructions.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=no-bug-required-what-mcp-security-testing-reveals-about-agent-ab-cb18b7)

#Model_Context_Protocol #MCP_security #prompt_injection #AI_agent_security #least_privilege #threat_modeling