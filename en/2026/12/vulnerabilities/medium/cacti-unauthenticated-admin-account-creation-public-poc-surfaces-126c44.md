# Cacti Unauthenticated Admin Account Creation: Public PoC Surfaces for GHSA-qpc4-4j9q-wc9g

![Cacti Unauthenticated Admin Account Creation: Public PoC Surfaces for GHSA-qpc4-4j9q-wc9g](cacti-unauthenticated-admin-account-creation-public-poc-surfaces-126c44.png)

## Executive summary

A remote proof-of-concept script for what its repository describes as an **unauthenticated admin account creation vulnerability in Cacti** is now circulating through the Sploitus exploit aggregator. The repository carries the identifier **GHSA-qpc4-4j9q-wc9g** and is credited to Darío Clavijo, who states that the code itself was produced by prompting "several LLMs" and describes the project as a collection of experimental PoC scripts.

The important caveat is one of evidence, not of tone. Despite a widely used identifier format, the material reviewed contains **no CVE ID, no CVSS vector or score, no enumerated affected version range, no root-cause description and no patch or fixed-release information**. The Sploitus listing's automated scoring returns technical=0/100 and severity=informational, with the explicit justification "no vulnerability records linked — nothing to score." That zero reflects the absence of an upstream advisory record in the scoring pipeline, not a judgement that the underlying flaw is harmless.

For defenders running Cacti, the takeaway is that a class of weakness with a very high consequence ceiling — pre-authentication acquisition of administrative rights — now has openly available attack tooling, while the version scoping needed to act on it precisely is still missing.

## What the source actually documents

The repository is modest in scope: a single script, `GHSA-qpc4-4j9q-wc9g.py`, plus supporting text. The stated usage is:

```bash
pip install requests
python3 GHSA-qpc4-4j9q-wc9g.py --target https://host/cacti
```

Two operational details follow from that. First, the tool is a pure HTTP client — it depends only on the Python `requests` library, so the barrier to entry is a Python interpreter. Second, the author explicitly notes the script drives the attack against an **already-running Cacti instance** and "does not build a container," meaning it is positioned as an end-to-end remote exploit rather than a lab harness or a crash generator. The example target path `/cacti` matches a conventional deployment prefix, though that path is configurable per installation.

The repository includes a standard disclaimer restricting use to systems the operator owns or is authorised to test. That is boilerplate; it does not constrain anyone else's use of the code.

## Why the weakness class deserves attention

Pre-authentication administrative account creation differs qualitatively from a plain authentication bypass. A bypass typically yields a session that can be terminated by invalidating tokens, rotating secrets or restarting services. A newly created administrator identity is **state written into the application's own data model**: it survives restarts, survives credential rotation on other accounts, and in many environments survives the patch that closed the original entry point. Cleanup requires someone to notice an unexpected account and remove it.

That makes the durability of the compromise a bigger operational problem than the initial access vector. In a Cacti deployment the administrative tier is not a narrow surface either — it sits above the polling and graphing infrastructure and typically reaches the database and, often, credentials used to query monitored network devices. This is why an unauthenticated path to that tier warrants attention well before formal scoring catches up.

## Affected systems

- **Product:** Cacti (the open-source network monitoring and graphing platform); vendor is the Cacti project itself.
- **Identifier:** GHSA-qpc4-4j9q-wc9g, as carried by the PoC repository. No CVE identifier is present in the reviewed material.
- **Versions:** **Unknown.** No release numbers, branches or commit ranges appear in the source. The GHSA advisory that presumably defines the affected and patched ranges is not included in this context and was not available for review.
- **Exposure profile:** any Cacti web interface reachable over HTTP or HTTPS by an untrusted network. The example target `https://host/cacti` implies a web-accessible deployment, and internet-facing installations represent the widest exposure.
- **Authentication required:** none, per the source description.

Statements about specific vulnerable or fixed Cacti releases cannot be made from the available evidence and are deliberately omitted rather than inferred.

## Mitigation

**Patch status: unresolved in this context.** The primary action is to pull the full text of advisory GHSA-qpc4-4j9q-wc9g from the Cacti project's GitHub security advisories and apply whichever release the vendor designates as fixed. No version can be named here without fabricating one. Establish the deployed Cacti version first, then compare it against the advisory's affected range.

**Interim controls**, appropriate while the fix mapping is unresolved:

- Constrain reachability of the Cacti web tier to management networks, a VPN or an authenticating reverse proxy. The attack surface is the unauthenticated HTTP endpoint; removing network reachability removes the vector for anyone outside the trusted path.
- Where the web server or a WAF sits in front of Cacti, consider request allow-listing against account-administration functionality.
- Treat internet-exposed Cacti installations as the highest-priority cohort for isolation.

**Detection.** The success criterion of this exploit is a new administrative identity, which is visible in the application's own user listing. Reconcile the current set of Cacti administrator accounts against a known-good inventory and investigate anything unexplained. Review available authentication, user-management and web access logs for requests to account-creation functionality originating from unauthenticated sessions or unfamiliar source addresses. Because the tool is a scripted HTTP client, artefacts may include terse or unusual user-agent strings and tight sequential request bursts — useful heuristics, not reliable signatures. A confirmed unauthorised administrator account should be handled as a full compromise: rotate credentials, invalidate sessions and audit actions taken by that identity.

## Open intelligence gaps

CVE assignment, CVSS vector, affected and fixed version ranges, root-cause mechanics and any exploitation telemetry are all absent from the reviewed material. Until the GHSA advisory text is available, detection engineering against this flaw is necessarily heuristic. The significance of the current news is not that exploitation has been observed — it has not, in this context — but that the tooling is public and free while the defensive scoping is missing.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=cacti-unauthenticated-admin-account-creation-public-poc-surfaces-126c44)

#Cacti #authentication_bypass #proof_of_concept #privileged_access #vulnerability_management