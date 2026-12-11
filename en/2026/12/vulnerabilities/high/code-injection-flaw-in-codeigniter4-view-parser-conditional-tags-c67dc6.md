# Code Injection Flaw in CodeIgniter4 View Parser Conditional Tags (CVE-2026-142154)

![Code Injection Flaw in CodeIgniter4 View Parser Conditional Tags CVE-2026-142154](code-injection-flaw-in-codeigniter4-view-parser-conditional-tags-c67dc6.png)

## Executive Summary

CVE-2026-142154 describes a code injection vulnerability in the CodeIgniter4 PHP framework that affects every release prior to version 4.7.5. The flaw sits in the framework's View Parser, the templating engine used to render views such as emails and CMS pages. By abusing the conditional tag syntax, a user who is permitted to edit a template source can craft a payload that the parser evaluates as PHP code, leading to arbitrary code execution in the application's process context.

The linked vulnerability record carries a CVSS score of 8.8, placing impact in the high range. The provided risk metadata, however, tags severity as informational because no vulnerability record was linked for technical scoring; that classification is an editorial/ingest artefact rather than a statement that the underlying flaw is benign. No public exploit code, CISA KEV listing, or in-the-wild exploitation report was referenced in the source material supplied with this advisory.

## Affected Systems

- **Product**: CodeIgniter4 (PHP framework)
- **Vulnerable versions**: all releases before 4.7.5
- **Fixed in**: 4.7.5
- **Distribution scope**: framework-only and framework-bundle distributions as supplied upstream; the advisory does not distinguish between them

Practical exposure depends on whether a deployment allows semi-trusted users to author templates that the View Parser will later render. Applications that limit template editing to fully trusted administrators are exposed only to insider risk. Applications that allow broader communities (multi-tenant CMS, customer-managed email templates, marketing-user content editors) to edit parsed views face a wider attack surface.

## Mechanism and Attack Scenario

The View Parser supports conditional constructs analogous to `if`/`elseif`/`else`. In affected versions the parser does not restrict what tokens may appear inside a conditional, so template authors can substitute PHP-executing payloads for ordinary boolean tests. When the view is rendered - for example when a system sends an email based on a stored template - the injected conditional is evaluated and the attacker's PHP code runs inside the application's process.

The typical flow is:

1. The attacker has edit rights on a template source such as an online email template or a CMS page template.
2. The attacker inserts a crafted conditional whose body is PHP code rather than a plain test.
3. A downstream process renders the template and executes the injected code.
4. The attacker inherits the application's privileges, file-system access, database credentials, and outbound network reachability.

This places CVE-2026-142154 in the authenticated-RCE class: the attacker needs write access to a template, but no further capability.

## Mitigation

**Patch**: Upgrade CodeIgniter4 to 4.7.5 or later. After upgrading, audit stored templates for any conditional blocks that may have been injected before the patch was applied, because malicious code already saved will still execute until the template is cleaned.

**Workarounds (when an immediate upgrade is not feasible)**:

- Restrict template editing to the smallest set of fully trusted administrators and remove edit rights for semi-trusted roles such as marketing users, content editors, or third-party contributors.
- Where only simple variable substitution is required, render affected views through a parser mode that does not evaluate conditionals, or pre-process template source to strip directive-like syntax before it reaches the View Parser.
- Enforce a code-review or approval workflow on template changes so injected conditionals are caught by a human reviewer before production.
- Run the PHP process under a least-privileged service account, with file-system writes limited to expected directories and outbound network egress restricted, so successful code execution is contained.

**Detection**:

- Monitor web server and PHP-FPM logs for unexpected child processes spawned by the application worker (for example `curl`, `wget`, or shell interpreters) and for `eval()` or `assert()` traces originating from view-rendering call stacks.
- Search stored templates for parser conditional syntax that contains PHP function calls, base64 blobs, `system`/`exec`/`shell_exec` references, or unusual identifiers, and quarantine any hit as a likely compromise indicator.
- Diff templates against their last-reviewed versions and alert on additions that include conditional constructs.
- Instrument the View Parser call site to log the template identifier, the editor (where known), and a hash of the template body so injection incidents leave a clean forensic trail.

## Expert Insight

The operationally significant aspect of CVE-2026-142154 is that the attack surface is defined by people rather than by endpoints. The View Parser is not normally reachable by unauthenticated traffic; it is reached by whoever is allowed to author templates. In multi-tenant CMS or marketing-tooling deployments, that population can be large and poorly vetted, which is what makes a CVSS of 8.8 plausible even though no public exploit is referenced. Defenders should treat "who can save a template that will be parsed" as a privileged operation in its own right, and gate it accordingly.

## Recommendations

- Upgrade CodeIgniter4 deployments to 4.7.5 or later as soon as the change window allows.
- Audit stored templates for unusual conditional blocks and clean any injection that predates the patch.
- Restrict template authoring to the smallest set of fully trusted administrators possible.
- Render views through a constrained parser mode where full conditional evaluation is not needed.
- Add a review/approval step for template changes so injected conditionals are caught before production.
- Run the PHP process under a least-privileged service account with restricted egress.
- Monitor logs for unexpected child processes and `eval` traces from view-rendering call stacks.
- Log the template identifier, editor, and body hash at render time for forensic correlation.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=code-injection-flaw-in-codeigniter4-view-parser-conditional-tags-c67dc6)

#CodeIgniter4 #code_injection #RCE #PHP #CVE_2026_142154 #web_framework