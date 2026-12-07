# Two Critical Database Flaws: CouchDB Role Escalation and OrientDB Server-Side Code Execution

![Two Critical Database Flaws: CouchDB Role Escalation and OrientDB Server-Side Code Execution](two-critical-database-flaws-couchdb-role-escalation-and-orientdb-367897.png)

## Overview

Two database management vulnerabilities, both disclosed in 2017 and both rated critical, continue to describe a realistic risk for organizations running outdated builds of Apache CouchDB and OrientDB. The weaknesses are unrelated to each other and live in different products, yet they share a shape: both exploit a feature that software is expected to police — role assignment in CouchDB, server-side scripting in OrientDB — and both are reachable over the network with little more than a crafted HTTP request and, in one case, default credentials.

This analysis draws on two exploit write-ups published on sploitus.com, one per CVE. Neither document describes a novel discovery; each packages a public, already-fixed weakness into a repeatable detection artifact and a proof-of-concept flow. That is still worth examining closely, because the practical questions — who can reach these systems, what the detection actually proves, and what changes once the patch is applied — are where most of the ambiguity sits.

## CVE-2017-12635: Duplicate JSON Keys Break CouchDB Role Assignment

### What the vulnerability is

CVE-2017-12635 is an improper privilege-management flaw (CWE-269) in Apache CouchDB's handling of `_users` documents. The root cause is a disagreement between two JSON parsers in the CouchDB stack: the Erlang-based decoder used when the document is written, and the resolution logic applied later when authorization decisions are made for the newly created account.

When a `_users` document contains two `roles` keys, the two code paths pick different ones. The write is authorized against the *second* `roles` value, while the effective role set stored for the account comes from the *first*. The result is that a user who is not permitted to assign themselves roles can submit a document whose authorized-looking `roles` value is empty while the value actually attached to the account is `["_admin"]` — the special role that denotes a CouchDB administrator.

The shape of the payload is simple: a `PUT` request to `/_users/org.couchdb.user:poc` with a body carrying `"roles": ["_admin"]` followed by `"roles": []` in the same JSON object.

### What it means in practice

On its own, CVE-2017-12635 is privilege escalation, not operating-system command execution. A caller who can already create or update a `_users` document — potentially an unauthenticated or ordinary low-privileged account — gains administrative standing inside CouchDB. From there the practical consequences include unauthorized administrative operations, access to protected databases, server-side design and function administration, manipulation of server configuration through administrative APIs, and a general breach of the authorization boundary that the `_admin` role is meant to represent.

The escalation becomes a server-compromise path when the same deployment is also affected by CVE-2017-12636, the CouchDB remote-code-execution issue in the `_query` server. With `_admin` in hand, an attacker can reach server-side query execution and run commands as the database system user. The two issues are distinct: patching only CVE-2017-12635 does not leave CVE-2017-12636 unpatched, and an organization should verify the second issue separately rather than assuming the privilege fix covers it.

### What the detection proves — and what it does not

The published scanner sends a single request and scores the response. A first insertion returns HTTP 201; every repeat run returns HTTP 409 with a "Document update conflict" body. The verdict logic requires three conditions simultaneously: the status is 201 or 409, a response header carries `application/json` or `Location:`, and the body contains `org.couchdb.user:poc`, `conflict`, or `Document update conflict`. A target that never answers is scored as an error rather than as not-vulnerable, and there is no partial pass.

That is a meaningful signal, but it is worth being precise about its limits. The matcher observes the *write* response, not the authorization state that follows it. A 201 confirms the server accepted a `_users` document containing duplicate `roles` keys; it does not independently confirm that a later authenticated request successfully exercises administrative privileges. Confirming effective `_admin` membership — for instance by attempting an administrative operation with the resulting account — is the stronger evidence, and it is a reasonable validation step after an upgrade or in a verification workflow.

### Affected versions and fix

The affected release lines are Apache CouchDB before 1.7.0 and the 2.x line before 2.1.1. The fixed releases are:

- **Apache CouchDB 1.7.0** for the 1.x line
- **Apache CouchDB 2.1.1** for the 2.x line

The remedy is a decoding change in `src/couch/src/couch_util.erl`, where the parser is invoked as `jiffy:decode(V, [dedupe_keys])`. With duplicate keys collapsed consistently to the last value, both authorization paths agree, matching the behavior of the JavaScript parser and removing the mismatch that made the escalation possible.

### Interim hardening

While an upgrade is pending, the context supports a set of concrete controls: restrict network access to the CouchDB HTTP API, keep administrative and user-management endpoints away from untrusted clients, review `_users` documents for unexpected `_admin` role assignments, rotate credentials if unauthorized administrative accounts may exist, and audit administrative and server-side execution activity. Determining separately whether the deployment is exposed to CVE-2017-12636 matters just as much, since privilege restrictions alone are not a substitute for that fix.

## CVE-2017-11467: Groovy Functions Execute Inside the OrientDB JVM

### What the vulnerability is

CVE-2017-11467 is a remote-code-execution issue in OrientDB's server-side function facility. The attack path runs through the `ofunction` record class: a client creates a function record whose `language` is `groovy` and whose `code` field carries attacker-supplied source, then invokes it through the function endpoint. The server compiles and runs that code inside its own JVM process.

The published proof of concept keeps the payload deliberately harmless — Groovy that computes the MD5 digest of an empty string and returns it — and the detector confirms execution by checking that the expected 32-character hex digest appears in the response body. Because the digest is produced by the server's own execution of the submitted code, it cannot be satisfied by a page that merely reflects the input back.

### What it means in practice

Unlike the CouchDB issue, this is direct server-side code execution rather than a step up a privilege ladder. The demonstration proves the ability to run arbitrary JVM-side logic; an attacker with the same access could read or manipulate data reachable by the OrientDB process, interact with the JVM, gather application and host information, and pursue more dangerous JVM or operating-system operations within the permissions of the service account. The exact privilege ceiling depends on the runtime configuration and host environment, which the source material does not specify — so the proof of concept establishes code execution, not a specific root-level outcome.

### The four-step flow

1. `GET /listDatabases` with administrative Basic authentication returns a database name, extracted from the response body.
2. `POST /document//-1:-1` creates the `ofunction` record; the record identifier is captured from the returned `@rid` value.
3. `POST /function//` invokes the function; the body must contain the expected MD5 digest for the verdict to hold.
4. `DELETE /document//` removes the created function. This cleanup step is internal and does not affect the public verdict.

The detector also derives a short MD5 token over the JSON result, giving an additional way to distinguish genuine execution from a reflected response.

### Exposure and the credential dependency

The HTTP API commonly listens on port 2480, with the binary protocol on port 2424. The supplied artifact probes only the HTTP API on 2480, so it says nothing about exposure or vulnerability through the binary port.

The sequence requires valid administrative credentials — the example uses the OrientDB default `admin/admin` — so exploitation of this exact flow is most direct wherever default or otherwise known credentials remain in place. Whether the function-creation endpoint can be reached by a lower-privileged authenticated user in other configurations is not established by the source material and would need separate testing. That said, the credential barrier is exactly the kind that weakens quickly in practice: default pairs get shipped, get documented, and get forgotten, particularly in internal or lab networks that were never hardened.

### Affected versions and fix

The NVD CPE data covers OrientDB through and including 2.2.22:

`cpe:2.3:a:orientdb:orientdb:*` up to (including) 2.2.22

OrientDB 2.2.23 and the patched 3.x line carry the fix. The primary remediation is therefore an upgrade to 2.2.23 or later, or to a compatible patched 3.x release.

### Supplemental controls

Beyond upgrading, the context establishes these practical measures: change the default `admin/admin` credentials, change the default `reader` and `writer` credentials, restrict access to HTTP port 2480, and restrict access to binary port 2424 so untrusted clients cannot reach the function and administrative APIs. Disabling or restricting the server-side function feature would logically reduce exposure, since the payload runs as Groovy inside the OrientDB JVM — but the source material identifies no specific supported configuration switch or documented hardening procedure for it, so network restriction and credential rotation are the concrete controls that can be named with confidence.

## Combined Risk Picture

Both flaws have high practical severity, and they fail in different ways.

CVE-2017-12635 is the quieter of the two. It requires a single crafted request, needs only the ability to submit a `_users` document, and silently converts an ordinary account into an administrator. Its detection is also the weaker of the two, since a 201 response confirms the write path rather than the resulting authorization state — a distinction worth keeping in mind when triaging scan output.

CVE-2017-11467 is louder and easier to demonstrate. It produces strong evidence of server-side code execution, because the verification depends on a value computed by the running code, and its cleanup step leaves little behind. Its weakness is the credential dependency, which is meaningful but frequently shallow in default deployments.

For both products, upgrading to the stated fixed versions is the definitive control. Scanners and proof-of-concept artifacts are useful for mapping exposed infrastructure and prioritizing patching; they are not a substitute for post-upgrade validation.

## Editorial Notes on the Evidence

Both source documents are third-party exploit packages rather than vendor advisories. Their technical claims are consistent with the publicly known characteristics of these CVEs, and the version boundaries they cite are internally coherent, but the score assigned to an individual finding should reflect what the artifact actually demonstrated. Where a step was not shown — effective `_admin` authorization in CouchDB, or privilege escalation from a non-administrator account in OrientDB — it remains unproven rather than merely unmentioned.

[Full story](http://127.0.0.1:8090/cice-sync.php/en/writeup.php?slug=two-critical-database-flaws-couchdb-role-escalation-and-orientdb-367897)

#Apache_CouchDB #OrientDB #CVE_2017_12635 #CVE_2017_11467 #Privilege_Escalation #Remote_Code_Execution