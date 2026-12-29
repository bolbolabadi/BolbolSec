# mailcow Ships Emergency Release 2026-12b to Close Unauthenticated File-Read Flaw in Bundled SOGo

![mailcow Ships Emergency Release 2026-12b to Close Unauthenticated File-Read Flaw in Bundled SOGo](mailcow-ships-emergency-release-2026-12b-to-close-unauthenticate-5c34f9.png)

## Executive summary

The mailcow project released emergency version **2026-12b** on **28 December 2026** to address a flaw in the **SOGo** groupware component that ships inside the mailcow stack. According to the project's description, the defect lets unauthenticated users read files located inside the SOGo container. Public coverage of the release characterises the flaw as exploited.

Several facts that normally anchor a patch advisory are absent from the material available: there is no CVE identifier, no stated vulnerability class or root cause, no CVSS score, no affected version range for either mailcow or SOGo, and no published exploitation evidence beyond the characterisation itself. The vendor's fixed release is unambiguous — **2026-12b** — and that is the supported remediation path. The rest of the picture, including how far back the vulnerable SOGo build was shipped, remains to be confirmed against the primary mailcow advisory and any upstream SOGo security notice.

The practical takeaway is narrow and clear: mailcow installations that have not moved to **2026-12b** are running a mail-facing groupware component with a defect the project considered serious enough to warrant an emergency release during the holiday period.

## What the vendor announced

mailcow issued version **2026-12b** as an emergency update on **28 December 2026**. The release exists specifically to remediate a security flaw in SOGo, the groupware component (mail, calendar, contacts) that mailcow deploys alongside its own services inside a container.

The project's characterisation, as relayed in the available summary, is that the flaw allows unauthenticated users to read files inside the SOGo container. The source sentence describing the consequence is truncated mid-clause, so the full impact statement the project issued cannot be reconstructed from the material at hand.

The coverage labels the issue as reported to be exploited. No threat actor, campaign, targeting pattern, indicator of compromise or observation date accompanies that characterisation in the available text, and it is not possible to tell from the summary whether exploitation was vendor-confirmed in the wild or assessed as feasible.

## Affected products and versions

Established from the source:

- **mailcow** is affected.
- The flaw resides in the bundled **SOGo** component rather than in mailcow-authored code.
- The fixed mailcow release is **2026-12b**, published **28 December 2026**.

Not established from the source:

- Which earlier mailcow releases or release series ship the vulnerable SOGo build.
- The affected SOGo version or version range.
- Whether the vulnerable build arrived through a specific mailcow release or was inherited from upstream SOGo.
- Whether standalone SOGo deployments outside mailcow are affected.

Operators should not assume that only the immediately preceding mailcow tag is impacted, and should not assume that a SOGo installation outside mailcow is unaffected, until the primary advisory addresses both questions. Neither point can be resolved from the summary alone.

## What changed with this release

What the source supports: release **2026-12b** is the version mailcow shipped to remediate the SOGo file-read flaw, and installing it is the supported route to a fixed state. Because the defect sits in the bundled SOGo component, any supported mechanism for substituting a patched SOGo build would address the same root cause — but the source documents no such procedure, so the mailcow release should be treated as the vendor-supported path rather than one option among several.

What the source does not support: any statement about the specific code change, configuration adjustment, endpoint restriction or access-control fix that **2026-12b** applies. No changelog, diff or technical write-up was available for review, and none should be inferred.

## Severity: why the numbers in circulation understate the issue

The threat-intelligence cluster that surfaced this item carries a technical score of **0/100** and an editorial score of **47/100**, with a severity label of *informational*. The cluster states its own rationale: *no vulnerability records linked — nothing to score*. That is a record-matching gap in a scoring pipeline, not a judgement that the flaw is harmless, and it should not be read as one.

The source-supported facts point the other way. An unauthenticated file-read primitive requires no credentials and no user interaction, which removes the usual prerequisite of a valid mailbox account. If the SOGo interface is reachable from the internet — a common configuration for a deployment that serves webmail and mobile sync clients — then the vulnerable code path is reachable by any internet host. The source does not state which deployment shapes are exploitable, so exposure is conditional on architecture, but the condition is met in many real installations.

## Impact

The direct, source-supported impact is confidentiality loss: unauthenticated parties can read files from inside the SOGo container.

For a mail system, the contents of that container are high-value by nature. Configuration holding service credentials and database connection details, session or key material, and mailbox-adjacent data are all plausible residents of such a container — although the source does not enumerate what is actually readable, and this should be established locally rather than assumed.

Two escalation paths follow logically from a file-read primitive. First, harvested secrets such as database or mail-store credentials, DKIM or TLS private keys and API tokens can convert a read-only exposure into broader compromise of mail flow, authentication, or neighbouring containers on the same host. Second, if the readable surface includes anything writable or executable in a request path, the primitive could extend toward code execution. The truncated clause in the source may have been pointing at one of these, but that is unverified. Integrity and availability impact are not described and cannot be asserted.

## Recommended action

The vendor has shipped a fixed release; the steps below follow from that and from the pre-authentication nature of the described flaw.

1. **Move mailcow installations to 2026-12b** — the release published on 28 December 2026 specifically for this flaw.
2. **Treat the exposure window as a possible credential compromise.** Identify what secrets are reachable from inside the SOGo container and rotate those that an unauthenticated request could have read before patching.
3. **Review SOGo access logs** for anomalous unauthenticated requests to file-serving or static paths, particularly around the days preceding publication of the release.
4. **Reduce reachability of the SOGo interface** where the deployment model allows — restricting to trusted networks, fronting it with an authenticating reverse proxy, or limiting by source address. These are defensible hardening measures rather than vendor-stated requirements.
5. **Track the open questions** — CVE assignment, vulnerability class, affected version ranges for mailcow and SOGo, applicability to non-mailcow SOGo deployments, and the basis for the exploited characterisation — against the primary advisory.

## What remains unknown

No CVE identifier was assigned or linked in the material reviewed. The vulnerability class and root cause are not stated; an unauthenticated file read in a web-facing groupware component is commonly realised as path traversal, an unauthenticated static-serve endpoint, a mis-scoped proxy route or an information-disclosure API, but the source does not say which applies here and no claim about the underlying mechanism can be made. The full text of the project's impact statement, the affected ranges on both the mailcow and SOGo sides, the basis for the exploitation claim, and any detection guidance are likewise unavailable.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=mailcow-ships-emergency-release-2026-12b-to-close-unauthenticate-5c34f9)

#mailcow #SOGo #information_disclosure #email_security #patch_management #vulnerability_management