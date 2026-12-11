# HtmlSanitizer Catalog Entry: A .NET XSS Defense Reviewed, Not a Vulnerability

![HtmlSanitizer Catalog Entry: A .NET XSS Defense Reviewed, Not a Vulnerability](htmlsanitizer-catalog-entry-a-net-xss-defense-reviewed-not-a-vul-06cfd8.png)

## What the source actually is

The single piece of intelligence behind this item is a project listing on Kitploit describing **HtmlSanitizer**, a .NET library for sanitizing HTML fragments and documents using **AngleSharp**. The listing is dated 2026-12-03 and is attributed to kitploit.com, with the original project page at https://kitploit.com/en/tools/github/mganss/htmlsanitizer.

That framing matters. This is a catalog entry for a security-oriented tool, not a vulnerability report, incident write-up, or disclosure. The associated assessment records no vulnerability records at all, and no technical signal was available to score. There is no CVE identifier, no affected version range, no proof-of-concept, no fixed release, and no patch guidance anywhere in the context.

## How the library works

By design, HtmlSanitizer addresses a familiar problem in web applications: untrusted HTML entering a page and being interpreted by a browser as script. Rather than attempting to detect bad input after the fact, the library applies configurable allowlists — a positive-list model in which only explicitly permitted constructs survive sanitization. Four policy dimensions are named in the source:

- **Tags** — which HTML elements may remain in the output.
- **Attributes** — which attributes may be attached to allowed elements.
- **CSS properties** — which style declarations are permitted.
- **URI schemes** — which URL protocols are accepted in `href`, `src`, and similar attributes.

The parser underneath is AngleSharp, a standards-oriented HTML5 parser for .NET. Pairing an allowlist filter with a compliant parser is a sensible combination, because the parser normalizes markup the way a browser will, which reduces the gap between what the sanitizer inspects and what the browser ultimately executes.

## Why no severity can be assigned

Assigning a severity here would require at least one of the following: a named CVE, a version range shown to be vulnerable, a working bypass of the allowlist, or evidence of exploitation. None is present. The metadata carries an automated `severity=informational` label and a publication timestamp in the future, but neither of those fields is evidence of a weakness — administrative metadata is not a technical finding.

The threat scenario that would make this library security-relevant is conditional rather than confirmed. It applies to an application that relies on HtmlSanitizer as its primary boundary between untrusted HTML and rendered output, and that either:

1. deploys an overly permissive policy — for instance allowing broad attribute sets, permissive URI schemes, or inline style and script-adjacent constructs; or
2. ships a configuration that leaves dangerous markup contexts unhandled, including SVG and MathML content, event-handler attributes, or `style` blocks that can carry expression-like or URL-based payloads.

Neither condition is demonstrated in the source. The listing cannot establish that such a weakness exists, let alone that it has been used in the wild.

## Configuration as the actual attack surface

The most useful takeaway from a reference entry like this is that the security posture of the library is decided by the application that embeds it, not by the library alone. A sanitization layer is a policy, and policies differ in strength.

Consider a policy that permits a wide range of HTML elements but restricts attributes carefully and limits URI schemes to `http` and `https`. Compare that with a policy that allows a broad element set, a wide attribute list, and unrestricted scheme handling on `href` and `src`. The first configuration has a narrow gap; the second inherits every parsing quirk of the browser and every ambiguity in the URL handling of the scheme filter. The library's default posture and any per-application override materially change the outcome, and the source provides no configuration detail to evaluate.

Context also matters. Sanitizing HTML destined for an email body is a different problem from sanitizing HTML that will be injected into a page already governed by a restrictive `Content-Security-Policy`. The same allowlist produces different risk depending on what surrounds it.

## Affected products and versions

The intelligence names only the .NET library HtmlSanitizer and the HTML parser AngleSharp. It does not state an HtmlSanitizer version, a NuGet package version, a target framework, a release range, or whether any specific build is vulnerable. Consequently, no upgrade path, fixed version, or mitigation tied to a release can be confirmed from this material, and none should be implied.

## What would change the assessment

A defensible determination would need the project's advisory history, the release notes around the parser and allowlist logic, the actual sanitizer configuration used by the application, and — critically — a reproducible bypass demonstrating that disallowed content survives sanitization and executes in a browser. Until one of those surfaces, the correct classification remains an informational catalog record.


#HtmlSanitizer #XSS #HTMLSanitization #AngleSharp #DotNetSecurity #ContentSecurityPolicy