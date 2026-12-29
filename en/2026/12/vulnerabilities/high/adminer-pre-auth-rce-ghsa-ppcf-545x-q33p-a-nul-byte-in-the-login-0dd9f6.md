# Adminer Pre-Auth RCE (GHSA-ppcf-545x-q33p): A NUL Byte in the Login Form Turns Into Code Execution

![Adminer Pre-Auth RCE GHSA-ppcf-545x-q33p: A NUL Byte in the Login Form Turns Into Code Execution](adminer-pre-auth-rce-ghsa-ppcf-545x-q33p-a-nul-byte-in-the-login-0dd9f6.png)

## Executive summary

Adminer, the widely deployed single-file database administration front end, mishandles the order of operations on its login form. According to the exploit documentation published under advisory identifier **GHSA-ppcf-545x-q33p**, the application opens a connection to the database server typed into the login page *before* it verifies the supplied password, and it passes the database name into the PDO PostgreSQL DSN without rejecting NUL bytes. That combination lets an unauthenticated visitor cut the DSN short and have the remainder of the connection string — including the attacker-controlled username field — interpreted by libpq as connection option keywords.

From there the documented path uses the `sslkey` connection option to make OpenSSL load an uploaded file as a shared library. The library's constructor runs as the web server user, which in the official Docker image is the unprivileged account `adminer` (uid 100). Post-exploitation, the source notes that an attacker can alter Adminer's own files and capture the database credentials the instance handles.

The source states that Adminer through 6.3.3 is affected, that 6.3.4 contains the fix, and that the issue carries a CVSS 3.1 base score of 9.8. The individual metric components and the vector string are not reproduced in the available material, so that score cannot be independently reconstructed here. No CVE identifier has been minted, and the context contains no vendor advisory text, no NVD record and no reports of exploitation in the wild — only a public exploit and checker tool.

## Affected systems

Per the source, the vulnerability is present in **Adminer through 6.3.3** and is remediated in **Adminer 6.3.4**.

Reachability of the vulnerable code path depends on a set of conditions that the source enumerates explicitly. An instance is exposed only where all of the following hold:

- The Adminer login page offers the **pgsql** driver (deployments that expose only MySQL or other drivers do not reach the affected connection path as described).
- The PHP environment has **`pdo_pgsql`** available.
- **OpenSSL 3.x** is installed with **engines** support enabled.
- The web server can open an **outbound TCP connection** back to an attacker-controlled host; the source is explicit that an HTTP tunnel will not suffice.
- The temporary directory is **not mounted `noexec`**.

That combination is common in containerised Adminer deployments built from the official image, but it is not universal — each precondition removes part of the population.

## Technical analysis

The defect is best understood as an ordering flaw compounded by insufficient input sanitisation in the connection-string builder.

**Ordering.** Adminer initiates the database handshake from the login form before password validation completes. No valid credentials and no prior session are needed; the login endpoint itself is the attack surface.

**Truncation.** The database-name field is interpolated into the PDO PostgreSQL DSN. Because a NUL byte is accepted rather than rejected, the attacker controls where the DSN ends. Everything the attacker placed in the following field — the username — is then handed to libpq, which reads it as a sequence of connection option assignments rather than as an identity.

**Pivot to code execution.** Among the libpq options now under attacker control is `sslkey`. Pointing it at a file the attacker caused to be present on disk makes OpenSSL load that file as a shared library, and the constructor fires in the context of the web server user.

**Impact boundary.** The demonstrated outcome is code execution as an unprivileged application account, not a root shell, and the source states that no Docker host escape was shown. The practical consequences are still serious: arbitrary command execution as the web user, tampering with Adminer's files, and disclosure of every database credential the instance is configured to use.

## Exploitation and tooling

The source is itself an exploit publication, and the tooling it documents is fully weaponised rather than a proof of concept: a Python script, `exploit.py`, that handles enumeration, payload compilation, delivery and output retrieval end to end.

The documented workflow proceeds by locating the login page, version string and CSRF token; compiling a shared library whose constructor runs the command supplied via `--cmd` (default `id`); then walking through common certificate paths and file descriptors (6, 5, 11 and onward) to find a loadable location. The success condition the tool looks for is the error text `could not bind to the requested symbol name`, which indicates the library loaded and the command executed. Output is then collected from a temporary file placed in the document root, though the reproduced README is truncated mid-sentence at that final step, so the complete retrieval mechanism is not fully described in the available material.

The script also stands up its own fake PostgreSQL listener in a Python thread bound to `0.0.0.0`, reading libpq's 8-byte SSLRequest, answering `S`, and closing — removing any dependency on netcat. Because the payload has to be pulled and the output collected over a raw TCP path, deployments behind NAT require port forwarding or a TCP tunnel (`ssh -R`, `ngrok tcp`, `socat`); an HTTP tunnel does not work.

The barrier to use is therefore low: public code, no credentials, no user interaction and a network-reachable attack surface. What the context does not establish is whether anyone has used it. Absence of exploitation reporting in a single aggregator entry is not evidence of absence, but neither does it support a claim of active campaigns.

## Detection

**Non-destructive validation.** The published checker runs two login probes against the pgsql driver, both aimed at an unresolvable host — one with a normal database name as a control, one with a NUL byte in the database name. A vulnerable server returns a libpq parse error of the form `missing "=" after ... in connection info string`; a patched server returns `Invalid credentials.` because the NUL byte is rejected before any connection attempt. Exit codes are 1 for VULNERABLE, 0 for NOT VULNERABLE and 2 for UNKNOWN, and the check sends no library and starts no listener.

**Log review.** Submissions to the Adminer login endpoint are the place to look: database-name fields containing encoded NUL bytes (`%00`), username fields carrying libpq keyword syntax such as `sslkey=` or `host=`, and appearances of the libpq parse-error string `missing "=" after` originating from the Adminer host. The success indicator `could not bind to the requested symbol name` is equally worth alerting on, since it only surfaces once a library has actually loaded.

**Network and file telemetry.** Outbound TCP connections from the Adminer host to unfamiliar external addresses on arbitrary high ports are anomalous for a database front end and map directly onto the callback requirement. Newly created files in the document root or in temporary directories, particularly shared objects, are the payload counterpart.

**Integrity and credential hygiene.** Because the source notes that an attacker can modify Adminer's files, file-integrity monitoring on the installation directory is a meaningful control. Where compromise is suspected, every database credential reachable from that instance should be treated as exposed and reviewed, and the connected databases checked for unauthorised changes.

## Mitigation

The only complete remediation described in the available material is an upgrade to **Adminer 6.3.4**.

Where that cannot happen immediately, the source's preconditions can be attacked directly as compensating measures — none of which substitutes for the patch:

- **Remove or restrict the pgsql driver** on the login page so the vulnerable connection path is unreachable, verifying the remaining driver set against actual need.
- **Apply egress filtering** on the Adminer host so the application cannot open outbound connections to arbitrary internet hosts, which breaks the payload-delivery and output-retrieval chain.
- **Mount temporary directories `noexec`.** This degrades one exploitation primitive rather than fixing the DSN truncation, so it is defence in depth only.
- **Disable OpenSSL 3.x engine support** where the deployment does not require it.
- **Restrict reachability of Adminer itself.** It is a database administration interface; placing it behind a VPN, an IP allowlist or an authenticating reverse proxy removes the pre-authentication exposure at the network layer.
- **Keep the web server account low-privileged** and the container and host boundary hardened. The demonstrated impact stops at the web server user and did not include host escape.

## Caveats

This analysis rests on a single source: a Sploitus exploit listing that reproduces a tool README. The affected and fixed version numbers, the CVSS 9.8 rating, the precondition list and the absence of a CVE ID all derive from that item and are worth confirming against the Adminer project's own advisory before being relied on for change control. The reproduced README text is truncated mid-sentence, and no independent corroboration, exploitation telemetry or attacker attribution is present in the context.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=adminer-pre-auth-rce-ghsa-ppcf-545x-q33p-a-nul-byte-in-the-login-0dd9f6)

#Adminer #GHSA_ppcf_545x_q33p #pre_auth_RCE #DSN_injection #OpenSSL_engines #database_security