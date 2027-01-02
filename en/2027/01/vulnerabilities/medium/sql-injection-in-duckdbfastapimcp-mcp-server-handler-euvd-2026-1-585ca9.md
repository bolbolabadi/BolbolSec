# SQL Injection in duckdbfastapimcp MCP Server Handler (EUVD-2026-173022): Rolling-Release Project Has No Confirmed Fix

![SQL Injection in duckdbfastapimcp MCP Server Handler EUVD-2026-173022: Rolling-Release Project Has No Confirmed Fix](http://vulners.com/static/img/euvd.png)

## Overview

A database-facing weakness has been recorded in the open-source project **zakryzoe duckdbfastapimcp**, an MCP (Model Context Protocol) server that exposes DuckDB table operations as tools. The entry, tracked as **EUVD-2026-173022**, describes SQL injection arising from manipulation of the `tablename` argument. The affected code sits in `mcpserver.py` within the **MCP Server Handler** component, specifically in the functions `getsampledata`, `gettablestatstool` and `readresource`.

The advisory states that the attack may be launched remotely. It does not describe the exact query-construction pattern at fault, so it is not possible to say from the available material whether the flaw is string concatenation, missing identifier quoting, or absent parameterization. What is clear is that a caller-supplied table name reaches SQL execution across three separate tool handlers.

The record is dated 2027-01-02 in the EUVD feed. No CVE ID has been assigned, and the supplied context contains no CVSS vector, no CWE mapping and no exploit code.

## Affected systems

- **Product:** zakryzoe duckdbfastapimcp
- **Component:** MCP Server Handler (`mcpserver.py`)
- **Vulnerable functions:** `getsampledata`, `gettablestatstool`, `readresource`
- **Vulnerable argument:** `tablename`
- **Affected state:** all code up to and including commit `6cc300ae388de460834bfe317eb3556df3e5b29d`
- **Version model:** rolling release with continuous delivery; the record provides no separate affected or updated release numbers
- **Fixed version:** none identified in the supplied context

Because the project ships on a rolling basis, conventional version strings are not a reliable way to determine exposure. Deployments should be assessed against the deployed commit rather than against a product version.

## Technical analysis

The vulnerable surface here is not a web page or a REST endpoint in the traditional sense — it is the set of MCP tool handlers that let an agent or client request data from DuckDB tables. The `tablename` argument is the pivot: the record states that manipulating it results in SQL injection. Three functions are named, which suggests the same unsafe handling pattern is repeated wherever table identifiers are accepted.

SQL injection through an identifier is a distinct problem from injection through a value. Values can be parameterized cleanly in most database drivers; identifiers such as table names generally cannot, which is why they are so often interpolated directly into query text. That pattern is a plausible explanation for what is described here, but the supplied material does not confirm it, and the precise root cause remains unverified.

Several factors that would sharpen a risk assessment are absent from the record:

- whether the MCP server requires authentication before tool invocation
- whether such servers are typically exposed to untrusted networks or bound to localhost
- the database privileges held by the account the server connects with
- attack complexity and any required privileges

## Exploitability and threat status

Remote attackability plus a user-controlled argument feeding SQL is a meaningful combination wherever the MCP endpoint is reachable by untrusted parties. That said, the supplied intelligence reports no public exploit code, no proof-of-concept, and no confirmed in-the-wild attacks. The advisory also states that the project was informed of the problem early through an issue report but has not responded, which means no fixed commit or release is identified in the available material.

The EUVD risk assessment field shows `technical=0/100` and `editorial=46/100`, with a severity label of informational. The technical score is explained solely by the fact that no vulnerability records are linked to the entry. That is a data-completeness signal, not evidence that the flaw is harmless, and it should not be read as a judgement on exploitability.

Practical exposure therefore hinges on deployment specifics that the record does not supply: whether the MCP server is internet-facing, what access controls front it, and how much database authority it holds.

## Mitigation

No fixed release or commit appears in the supplied context, so the first step is to establish a corrected upstream state rather than assume one exists. Track the project repository and the reported issue for a fix, and verify the deployed commit — a rolling-release project will not signal the change through a version number. Any deployment at or before commit `6cc300ae388de460834bfe317eb3556df3e5b29d` should be treated as affected until a verified fix is confirmed.

Compensating controls available in the interim:

- **Reduce the tool surface.** Where `getsampledata`, `gettablestatstool` and `readresource` are not needed, disable or remove them from the exposed MCP server.
- **Restrict reachability.** Place the MCP endpoint behind authentication and authorization, limit it to trusted hosts or networks, and avoid direct access from untrusted sources.
- **Limit database authority.** Run the MCP server with a least-privilege database account so that a successful injection cannot easily reach unrelated data or perform high-impact operations.
- **Fix the query construction.** The durable remedy is to stop embedding `tablename` directly in SQL text: parameterize values, and for identifiers that cannot be parameterized, validate table names against a strict allowlist and apply correct identifier quoting. Input filtering alone is not a substitute for safe query construction.

## Detection

Detection should focus on the MCP request path and on database activity. Review MCP server logs for requests to the three affected functions that carry suspicious `tablename` values — SQL metacharacters, comment sequences, UNION-style syntax, or unexpected table names. Correlate those requests with database query logs and watch for anomalous table access, unusual query volume, or query patterns inconsistent with normal MCP tool usage.

A code review of `mcpserver.py`, and of any deployed fork, will confirm whether `tablename` is validated or concatenated. The supplied context provides no vendor detection signature and no patch, so monitoring and compensating controls are the available options until an upstream fix is confirmed.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=sql-injection-in-duckdbfastapimcp-mcp-server-handler-euvd-2026-1-585ca9)

#duckdbfastapimcp #SQLInjection #MCPServer #DuckDB #VulnerabilityAdvisory