# LM Studio MCP Tool Schema Injection Flaw Earns a Critical 9.8 as Pwn2Own Researchers Turn Model Tooling Into an Execution Path

![LM Studio MCP Tool Schema Injection Flaw Earns a Critical 9.8 as Pwn2Own Researchers Turn Model Tooling Into an Executio](lm-studio-mcp-tool-schema-injection-flaw-earns-a-critical-9-8-as-4ec1f0.png)

ZDI advisory ZDI-26-1121 documents a critical code-injection vulnerability in LM Studio, assigned CVE-2026-133995 with a CVSS 3.1 score of 9.8 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H). The flaw sits in the processing of MCP (Model Context Protocol) tool schemas: user-supplied schema data is not properly validated before being used to generate code, and that generated code runs in the context of the LM Studio service account. No authentication and no user interaction are required. The issue was reported to the vendor on 2026-06-02 and published publicly on 2026-11-24, with the fix shipping in LM Studio 0.4.16.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=lm-studio-mcp-tool-schema-injection-flaw-earns-a-critical-9-8-as-4ec1f0)

#LMStudio #MCP #CVE-2026-133995 #CodeInjection #AIVulnerability #Pwn2Own