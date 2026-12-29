# Adminer 6.3.4 Patches Pre-Authentication Remote Code Execution in PostgreSQL DSN Handling (GHSA-ppcf-545x-q33p)

![Adminer 6.3.4 Patches Pre-Authentication Remote Code Execution in PostgreSQL DSN Handling GHSA-ppcf-545x-q33p](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261226-75f60e9f94-Adminer-SQL-Injection-Vulnerability-Lets-Hackers-Execute-SQL-Commands-With-Admin-Privileges.webp/Featuredimage)

## Overview

Adminer is a compact, single-file PHP database administration interface that many teams drop into internal tooling because it is easy to deploy and speaks to MySQL, PostgreSQL and other engines through PDO. That convenience also places it directly on the network, often behind nothing more than a login form. A flaw disclosed in the vrana/adminer Composer package undermines the assumption that the login form is a meaningful barrier.

The issue is tracked as **GHSA-ppcf-545x-q33p**. No CVE identifier appears anywhere in the supplied source material, and the accompanying risk assessment notes that no vulnerability records were linked to the item, so this should be treated as an advisory-only record until a CVE is assigned. The publication is dated December 26, 2026.

### A note on the source headline

The reporting carries an "SQL injection" headline and a claim that attackers can execute SQL commands with administrator privileges. The article body contradicts both points, and the distinction matters for anyone building detection content or triage rules from the title alone. This is not SQL injection: untrusted input is not changing the meaning of a database query. And it does not deliver database administrator rights. The primitive is operating-system command execution under the account that runs Adminer's PHP process, which is a different and generally more durable foothold than a privileged query.

## Root cause

When Adminer builds a PostgreSQL data source name — the PDO connection string — the affected driver quotes the database name but does not reject a NUL byte embedded in that value. PDO terminates the string at the NUL, which removes the closing quote and moves the boundary between the database name and the fields that follow it. PostgreSQL's libpq client library can then interpret data the attacker influenced as connection options rather than as part of the database name.

Under the conditions the reporter documented, that mis-parsing reaches OpenSSL's native library-loading functionality, producing code execution. The advisory classifies the weakness under **CWE-88** (improper neutralization of argument delimiters) and **CWE-158** (improper neutralization of NUL byte).

The path runs through the **pdo_pgsql** driver, so exposure depends on PostgreSQL connectivity being configured rather than on the mere presence of Adminer on a host.

## Affected systems

- **Package:** vrana/adminer (Composer distribution), all versions through **6.3.3** inclusive.
- **Fixed version:** **Adminer 6.3.4**, which rejects NUL bytes in the shared PDO DSN handler before any connection is created.
- **Required component:** the pdo_pgsql driver path must be reachable in the deployment.
- **Demonstrated environments:** the official Docker image; Debian 13 running Apache with mod_php; Debian 13 running nginx with PHP-FPM. Code execution was validated, not merely theorized, in these configurations.
- **Deployment forms named in the source:** standalone PHP file installations, Composer-managed deployments, and container images. The source does not enumerate standalone-file build numbering beyond the Composer range, nor does it state whether every deployment exposing pdo_pgsql is equally exposed.

## Exploitation preconditions

The advisory assigns a CVSS 3.1 score of **9.8**, described as network reachable, low attack complexity, no privileges required and no user interaction. The full vector string is not reproduced in the source, so the exact metric sequence should be confirmed against the advisory itself rather than reconstructed.

The only precondition the source cites for reachability is that the attacker can reach the Adminer login page. Authentication is not part of the path because the connection attempt happens before Adminer finishes its login decision — the specific contrast drawn against the authenticated pgAdmin code execution flaw.

Two environmental conditions gate the demonstrated chain:

1. Outbound connectivity from the Adminer host.
2. Compatible OpenSSL engine support on that host.

Environments lacking either condition may not be exploitable through the path the reporter demonstrated. Both should be verified during exposure assessment rather than assumed in either direction.

One negative finding deserves attention: in the tested configuration, Adminer's **login-ip** plugin did not prevent execution. That plugin should not be treated as a compensating control for this issue.

## Impact

Impact is bounded by what the PHP service account can reach. The source is explicit that neither root access nor PostgreSQL superuser privileges follow automatically from a successful exploit.

In the official Docker image described by the reporter, the service account owns the web root. A compromised process could therefore modify Adminer itself and harvest database credentials from legitimate logins performed afterwards, and it could open connections to databases reachable from the container. Filesystem permissions, mounted secrets and network reachability determine how far a compromise spreads — the same variables that govern other PHP web-worker code execution flaws.

Persistence through a tampered Adminer installation is the more uncomfortable scenario. Credential capture at the application layer survives a database password rotation if the backdoored tooling stays in place.

## Mitigation

**Upgrade to Adminer 6.3.4 or later.** Remediation depends on deployment form:

- **Standalone PHP file deployments:** replace the affected file with the patched build.
- **Composer deployments:** update the vrana/adminer dependency to the fixed release.
- **Container deployments:** redeploy from a verified patched image rather than patching a running container in place.

If an immediate upgrade is not possible, the source describes two interim measures:

- Place authentication in front of Adminer at the reverse proxy, so unauthenticated requests never reach the application.
- Restrict Adminer's outbound connections to approved database endpoints, which removes the connectivity precondition the demonstrated chain relies on.

The login-ip plugin is not an adequate substitute, per the reporter's testing.

## Detection and hunting

The source recommends reviewing reverse-proxy and web-server logs for:

- Percent-encoded NUL bytes appearing in database parameters.
- Unexpected TLS option names appearing in username fields.

Those requests should be correlated against outbound connections originating from the PHP process, unexpected modifications to the Adminer web root, and subsequent database authentication events.

## If compromise is suspected

Isolate the instance, preserve logs and filesystem evidence, redeploy from a trusted image, and rotate potentially exposed database credentials from a clean system.

## Open questions

This analysis rests on a single source. The advisory's full text, its exact CVSS vector string, and any vendor statement are not included in the supplied material and should be retrieved directly before the item is used for prioritization. The demonstration is attributed to "Vrana" in the source without further identification of that individual or their relationship to the project. No active exploitation, scanning activity or public proof-of-concept distribution is mentioned; the absence of such reporting is not evidence of absence, but no claim of observed exploitation should be made either.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=adminer-6-3-4-patches-pre-authentication-remote-code-execution-i-0e90fa)

#Adminer #RCE #NUL_byte_injection #PHP_security #PostgreSQL #vulnerability_management