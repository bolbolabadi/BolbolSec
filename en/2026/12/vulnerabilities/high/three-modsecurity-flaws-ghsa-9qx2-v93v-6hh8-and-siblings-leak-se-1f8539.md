# Three ModSecurity Flaws (GHSA-9qx2-v93v-6hh8 and Siblings) Leak Server Secrets and Crash Apache

![Three ModSecurity Flaws GHSA-9qx2-v93v-6hh8 and Siblings Leak Server Secrets and Crash Apache](https://gbhackers.com/wp-content/uploads/2026/12/168cd8f0-d6a0-4dc3-bf80-abc071349b9e-1.webp)

## Executive Summary

On December 15, 2026, the maintainers of OWASP ModSecurity disclosed three independent security defects affecting two distinct components of the open-source web application firewall. No CVE identifiers were assigned at the time of disclosure; analysis here uses the GitHub Security Advisory identifiers that were published alongside the advisories.

GHSA-9qx2-v93v-6hh8 scores 9.1 on the Common Vulnerability Scoring System and stems from a double-expansion bug in the redirect-handling code path. When a custom ModSecurity redirect rule incorporates client-supplied data, the second pass interprets that input as a firewall variable expression, which lets Apache return transaction values, server filesystem paths, and process environment variables in the HTTP `Location` header. The same defect can terminate the Apache child process servicing the request.

GHSA-q8jp-jrgg-wq7w scores 8.6 and is a memory-safety defect caused by a length/buffer mismatch: a copied value is truncated at a NUL byte while the original length is preserved, producing out-of-bounds reads. Researchers confirmed that a single unauthenticated request against the recommended configuration plus OWASP Core Rule Set 4.30.0 at paranoia level 1, under both the threaded event and worker MPMs, can crash an Apache child; sibling requests handled by that child can also fail. Specific Lua transformations trigger out-of-bounds writes, and response-content actions driven by request data can return fragments of worker memory. The advisory did not demonstrate code execution.

GHSA-36c5-qm92-2fc5 scores 8.2 and affects libModSecurity 3.0.17 and earlier. Custom rules that store persistent data using client-influenced keys and later search the same collection via a regular expression fail to escape the key, broadening the match beyond the requesting client's records and exposing other users' authentication counters or rate-limiting state. The reporter traced the issue through source code and did not document disclosure or a suspected crash in a live deployment.

## Affected Systems

| Advisory | Component | Affected Versions | Fixed In | CVSS |
|---|---|---|---|---|
| GHSA-9qx2-v93v-6hh8 | mod_security2 | 2.7.0-rc1 through 2.9.15 | 2.9.16 | 9.1 |
| GHSA-q8jp-jrgg-wq7w | mod_security2 | 2.5.0 through 2.9.15 | 2.9.16 | 8.6 |
| GHSA-36c5-qm92-2fc5 | libModSecurity | up to 3.0.17 | 3.0.18 | 8.2 |

Two of the defects ship in the same Apache module release, while the third is resolved independently in the underlying library. Deployments that consume both codebases require both upgrades; the firewall engine must be inventoried separately from the Apache HTTP Server itself.

Reachability varies across the three advisories:

- **GHSA-9qx2-v93v-6hh8** is exploitable only when the deployed rule set includes an active redirect rule that mixes client input into the redirect target. The recommended ModSecurity configuration and the OWASP Core Rule Set do not ship with such a rule by default, so out-of-the-box deployments are not affected by this specific defect.
- **GHSA-q8jp-jrgg-wq7w** is the most broadly concerning because the default CRS 4.30.0 configuration at paranoia level 1 is sufficient to trigger an Apache child crash from a single unauthenticated request. Memory disclosure requires response-content actions driven by request data, a less common pattern.
- **GHSA-36c5-qm92-2fc5** requires deliberately authored custom rule logic and is not present in stock CRS rules.

No in-the-wild exploitation, proof-of-concept code beyond what the maintainers published, or active scanning activity was documented in the source material. Because no CVE identifiers were assigned at the time of publication, downstream vulnerability scanners will not yet have signatures keyed on CVE numbers; detection must rely on advisory identifiers, version checks, and behavioral indicators such as unexpected Apache child exits.

## Mitigation

**Primary remediation:** Upgrade mod_security2 to 2.9.16 to resolve GHSA-9qx2-v93v-6hh8 and GHSA-q8jp-jrgg-wq7w, and upgrade libModSecurity to 3.0.18 to resolve GHSA-36c5-qm92-2fc5. Where a deployment uses both components, both upgrades should be applied, and the running version should be verified after the restart.

**Workarounds (partial, when patching is not immediately possible):**

- For GHSA-9qx2-v93v-6hh8: replace any redirect action that incorporates request data with a fixed destination, or deny matching requests. This workaround does not mitigate GHSA-q8jp-jrgg-wq7w.
- For GHSA-q8jp-jrgg-wq7w: removing deprecated response content actions closes only one of the disclosed memory-disclosure paths and leaves other memory-safety paths unpatched.

**Detection guidance:**

- Review Apache error logs for unexpected child process exits, particularly on internet-facing hosts using the recommended rules with no custom redirect configuration; such exits signal possible GHSA-q8jp-jrgg-wq7w exploitation or crash attempts.
- Audit custom rule sets for redirect actions that interpolate client-supplied data, to identify potential prior exposure via GHSA-9qx2-v93v-6hh8.
- Audit custom rule sets for collection-key persistence followed by regex searches, to identify potential exposure via GHSA-36c5-qm92-2fc5.
- Where plausible prior exposure of credentials is identified through the redirect flaw, rotate the affected credentials and audit their subsequent use.

**Operational prioritization:** Internet-facing Apache deployments using the recommended rules should be prioritized even if no custom redirects are in place, because GHSA-q8jp-jrgg-wq7w is reachable against the default configuration. Hosts running purely with stock CRS and paranoid custom rules should still be patched, but at lower urgency than public-facing production gateways.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=three-modsecurity-flaws-ghsa-9qx2-v93v-6hh8-and-siblings-leak-se-1f8539)

#ModSecurity #OWASP #Apache #WAF #Memory_Safety #Web_Security