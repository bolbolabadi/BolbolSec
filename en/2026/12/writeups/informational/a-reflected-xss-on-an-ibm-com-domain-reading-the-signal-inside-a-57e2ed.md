# A Reflected XSS on an ibm[.]com Domain: Reading the Signal Inside a Metadata-Only HackerOne Disclosure

![A Reflected XSS on an ibm.com Domain: Reading the Signal Inside a Metadata-Only HackerOne Disclosure](a-reflected-xss-on-an-ibm-com-domain-reading-the-signal-inside-a-57e2ed.png)

## The short version

A researcher going by the handle Alan Khalid (HackerOne profile `alaxk`) submitted a report to IBM's bug bounty programme titled **"Reflected XSS found on ibm[.]com..."**. The report summary has since been republished by RedPacket Security, and that republication is the entire evidentiary basis for this article. It is a metadata stub — a programme name, a researcher name, and a title. Everything else is absent.

That absence is itself the story. Public disclosure feeds routinely carry these thin records, and the temptation is to either inflate them into a vulnerability advisory or dismiss them as noise. Neither is correct. What follows is an attempt to be precise about the boundary.

## What the disclosure actually contains

The record establishes the following, and no more:

- A report was submitted against the **IBM** programme on HackerOne (`https://hackerone.com/ibm`).
- The submitter is identified as **Alan Khalid** (`https://hackerone.com/alaxk`).
- The report title asserts a **reflected cross-site scripting** condition on an `ibm[.]com` domain.

The record does **not** contain:

- The affected subdomain, application, path, or vulnerable parameter.
- Any payload, request/response pair, or screenshot evidence.
- A CVSS vector, a severity rating assigned by the programme, or a CVE identifier.
- The triage outcome, the fix status, or whether a bounty was paid.

One data-quality note is worth recording for anyone archiving this item: the publication timestamp attached to the republication is given as **2026-12-29 19:01:12**, which is inconsistent with the surrounding chronology and most likely reflects a feed-parsing or metadata error. It should not be treated as a reliable date.

## Reconnaissance and methodology: not described

A typical bug bounty narrative would walk through the recon that surfaced the reflection — subdomain enumeration, crawling, parameter fuzzing, watching for input echoed into the response. **None of that is present here.** The source does not describe how the researcher found the issue, what tooling was used, how long it took, or whether the finding came from systematic asset discovery or an incidental observation while browsing.

Any reconstruction of the methodology would be invention, so this article does not offer one. What can be said is structural: reflected XSS findings on large corporate estates are usually the product of parameter discovery across a broad subdomain surface, and they are frequently found on secondary properties — regional marketing sites, legacy campaign pages, support portals — rather than on the flagship application. That is a general pattern in the class, not a claim about this specific report.

## The technical root cause, at class level

Because no endpoint is named, the root cause can only be described generically, and it is well understood. Reflected XSS occurs when an application takes input from the request — a query-string parameter, a form field, a path segment, an HTTP header — and writes it back into the response body without context-appropriate encoding. The victim's browser then parses the injected markup as part of the page and executes any script it contains, in the security context of the vulnerable origin.

The nuance that separates a theoretical finding from an exploitable one is **context**. A reflection landing inside an HTML text node requires different escaping than one landing inside an attribute value, a `<script>` block, a CSS block, or a URL. Modern frameworks with automatic output escaping close most of these by default, which means real-world reflections tend to survive in places where developers have deliberately bypassed escaping, concatenated strings manually, or handled a parameter that was never expected to carry user-controlled content.

None of this is confirmed for the IBM property in question. It is the shape of the bug class the title names.

## Exploitation context

Reflected XSS is a delivery-dependent vulnerability. The script does not execute on the attacker's machine; it executes when a victim's browser renders the crafted response. That means exploitation requires two things the source does not discuss: a reflection point that survives encoding, and a channel to get a crafted URL in front of a target — email, messaging, a forum post, an advertisement, or a redirect chain.

The delivery cost is low because the payload travels in the URL. The cost rises sharply when any of the following apply, all of which are unknown here:

- A **Content-Security-Policy** that blocks inline script and restricts script sources.
- Browser-side XSS mitigations that neutralise the payload.
- A reflection constrained to a context where markup cannot break out.
- An endpoint that requires an authenticated session the attacker cannot cause a victim to carry into the request.
- A WAF or CDN layer filtering the payload class.

There is no indication in the provided context of exploitation in the wild, of any targeted victim population, or of linkage to a broader campaign. This is a disclosure event, not an incident report, and it should not be characterised as one.

## Impact

The honest answer is that the impact range is wide and the source does not narrow it. At the class level, script execution within an `ibm[.]com` origin could enable session or token theft where cookies are not `HttpOnly`, scripted actions performed as the victim, credential harvesting through injected forms that inherit the legitimate domain and its TLS certificate, redirection to hostile infrastructure, and brand-trust damage given the prominence of the domain.

At the other end of the range, a reflected parameter on a static marketing page with a restrictive CSP and no authenticated state is close to a nuisance finding. Both ends are consistent with the title. Without the endpoint, the parameter, and the response headers, there is no defensible way to pick a point on that spectrum.

## The "informational" label is not a risk verdict

The aggregating feed attached an overall severity of **informational**, with a technical score of **0/100** and an editorial score of **44/100**. The stated technical reason is explicit: *"no vulnerability records linked — nothing to score."*

That is a data-completeness signal, not an assessment of the vulnerability. It means the pipeline found no CVE, no CVSS vector, and no structured record to score against. Reading it as "IBM's reflected XSS is informational" would be a category error — the label describes the feed item, not the bug. This distinction matters because these labels propagate: they get scraped into dashboards, quoted in summaries, and eventually treated as findings.

The absence of a CVE is unremarkable in this context. Web-property findings handled purely through a bug bounty channel frequently never receive one, since there is no commercial product release to attach it to. No IBM product, firmware level, or software version is named anywhere in the source, so this finding cannot be mapped to IBM's product security bulletins, to NVD, or to a CPE-based asset inventory — and it should not be conflated with any CVE-bearing IBM product vulnerability.

## Disclosure and bounty outcome: unknown

Publication through HackerOne's disclosure mechanism generally implies the report was triaged and that disclosure was sanctioned by the programme. Beyond that inference, the source is silent. Whether the issue was remediated, what severity IBM assigned, whether a bounty was awarded and at what amount — none of it appears. The report may have been resolved months before republication, or it may still have been open. The record does not say.

## What this record is good for

Treat this as a **lead requiring enrichment**, not a finished vulnerability record. The primary HackerOne report page under the IBM programme is the place to look for resolution state, weakness classification, and affected endpoint before any remediation or detection effort is allocated against it. Until that enrichment happens, the defensible statements are narrow: a reflected XSS was reported against an `ibm[.]com` property, by a named researcher, through a named programme, and the summary is now public.

For defenders, the more durable takeaway is process-level. Reflected XSS on a high-value brand domain remains a recurring finding class precisely because large web estates accumulate legacy pages, campaign microsites, and third-party integrations faster than escaping discipline can be audited. Public disclosure of one such report — even a thin one — is a reminder that the class persists on properties that users reasonably assume are safe because of the domain in the address bar.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=a-reflected-xss-on-an-ibm-com-domain-reading-the-signal-inside-a-57e2ed)

#Reflected_XSS #IBM #HackerOne #Bug_Bounty #Web_Security #Disclosure