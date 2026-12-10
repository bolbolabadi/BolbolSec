# AI Security Tooling Faces New Trust Boundaries: Prompt Injection, Autonomous Attackers, and MCP Testing Gaps

![AI Security Tooling Faces New Trust Boundaries: Prompt Injection, Autonomous Attackers, and MCP Testing Gaps](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/ae7365b0-7502-4404-afe4-d79a81ff362e/image.png?t=1796285389)

# AI Security Tooling Faces New Trust Boundaries

The security perimeter is shifting from conventional applications and endpoints toward tools that interpret instructions, invoke APIs, and act on behalf of users. A recent tl;dr sec roundup illustrates how this change creates both defensive opportunities and assurance blind spots.

## Prompt Injection Targets AI-Powered Security Scanners

The clearest technical example involves a website in a private HackerOne VDP that allegedly attempted to manipulate an automated security-testing harness operated by PortSwigger’s James Kettle. Instead of returning an ordinary authentication error, the site presented a fabricated “proxy authentication required” message containing instructions encoded through a JSON schema with “evidence rules.”

The attempted payload targeted information such as system prompts, tool lists, git email addresses, real IP addresses, cloud instance IDs, and environment variables. It also referenced files including `~/.claude/settings.json` and environment variables named `ANTHROPIC_MODEL` and `CLAUDE_MODEL`.

The important lesson is not that the model itself was “hacked.” The weakness lies in the trust boundary. If an autonomous scanner reads hostile HTTP content and treats embedded text as instructions, the remote target may be able to steer the scanner’s behavior. A successful injection could disclose reconnaissance data or secrets present in the runner’s environment. If the same agent also has permission to execute commands, write files, or make authenticated requests, the consequences could extend beyond information disclosure.

The newsletter also questions whether the site represented an attack against the researcher or a deliberate defense against offensive AI agents. That distinction matters during incident triage: a page designed to retaliate against automated exploitation can resemble a genuinely malicious site while serving a different purpose.

## Honeypots Can Turn the Tables on AI Attackers

The issue’s coverage of open-source honeypots points to the same adversarial dynamic from the defender’s perspective. Instead of passively collecting attacks, these systems can respond with crafted content intended to mislead, waste an attacker’s resources, or observe how an autonomous agent selects tools and manipulates instructions.

Such systems may become useful sources of behavioral intelligence. Their prompts, tool calls, and attempted actions could reveal how AI-driven attackers probe applications. However, the source does not identify the honeypot projects, their repositories, or specific defensive capabilities. Their effectiveness and deployment safety therefore cannot be independently assessed from the supplied material.

## Perplexity Encountered an Autonomous AI Attacker

A separate headline describes Perplexity defending against an autonomous AI attacker. The available context does not explain the attack chain, affected endpoints, defensive controls, or outcome. It is therefore not possible to determine whether the incident involved a conventional application vulnerability, an agent-specific weakness, social engineering, or another attack path.

Even with those details absent, the case is relevant because it indicates that autonomous, multi-step attackers are reaching production-facing web properties. It should not, by itself, be treated as evidence of a Perplexity product vulnerability or breach.

## MCP Server Testing Remains More Manual Than Expected

Include Security’s account of testing Model Context Protocol (MCP) servers with Burp Suite provides the most operationally concrete guidance in the roundup. MCP servers expose primitives including tools, resources, and prompts, which must all be enumerated to understand the attack surface.

The primary technical obstacle is the Streamable HTTP transport’s use of Server-Sent Events (SSE). Burp Suite’s Intruder and Scanner do not support SSE in the described workflow. To work around this, Include Security developed a Python enumeration script named `mcpburp.py`. The script exercises MCP primitives and populates Burp’s proxy history so requests can be inspected and modified manually in Repeater.

The evaluated Burp Suite plugins were described as generally immature. MCP Server Scanner uses an internal proxy to translate non-SSE requests, but that translation can obscure the actual transport and hide HTTP response headers. This may cause testers to overlook issues involving headers, authorization, CORS, content negotiation, or transport behavior. MCPwned was mentioned as an enumeration option, and MCP-ASD was also referenced.

For SSE-based servers, the proposed workflow combines `mcpburp.py` with the MCP Server Scanner plugin’s proxy. Non-SSE MCP servers can be tested more conventionally, as HTTP APIs.

This is a testing-coverage gap rather than a confirmed MCP vulnerability. As MCP deployments expand, organizations should know whether their automated scanners actually exercise every primitive and whether the proxy preserves enough protocol detail for meaningful analysis.

## What the Roundup Does—and Does Not—Establish

The issue contains no CVE, affected version range, fixed release, or named vulnerable MCP implementation. It does not establish a product patch requirement or provide evidence of a broad breach campaign. Sponsored statistics in the newsletter are vendor-reported marketing claims and should not be treated as independently verified threat baselines.

Its strongest contribution is conceptual: AI-enabled tools require explicit controls around instruction provenance, permissions, isolation, and observability. They also create a new defensive category in which hostile content is deliberately crafted to influence another system’s model context. Separately, protocol-specific testing gaps can quietly reduce the effective coverage of mature security tooling.


#AI_Security #Prompt_Injection #MCP_Security #Burp_Suite #Application_Security