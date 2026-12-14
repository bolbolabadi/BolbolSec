# Stored XSS Risks in Groundhogg, Geo Mashup, and Simple Product Options for WooCommerce Plugins

![Stored XSS Risks in Groundhogg, Geo Mashup, and Simple Product Options for WooCommerce Plugins](http://vulners.com/static/img/cve.png)

# Stored XSS Risks in Groundhogg, Geo Mashup, and Simple Product Options for WooCommerce Plugins

Three WordPress plugins have been identified with stored cross-site scripting vulnerabilities affecting versions before their respective fixed releases. The flaws span marketing automation, map functionality, and WooCommerce product configuration, creating browser-side risks wherever attacker-influenced data is stored and later displayed.

The strongest documented rating applies to CVE-2026-144016, which affects Pektsekye's Simple Product Options for WooCommerce plugin before version 1.0.2. The advisory reports CVSS 3.1 7.1 HIGH and remote exploitability. CVE-2026-148624 and CVE-2026-144101 do not have comparable scores in the supplied records, but they also permit persisted script execution and require version remediation.

No evidence in the provided context indicates active exploitation, inclusion in the CISA Known Exploited Vulnerabilities catalog, or a confirmed working public exploit. That absence does not make the flaws harmless: stored XSS can remain effective until malicious content is removed, and the impact depends on which users can submit data, where it appears, and which authenticated visitors load it.

## Affected systems

### Groundhogg — CVE-2026-148624

Groundhogg versions before 4.14 are affected by a CWE-79 stored XSS vulnerability. The available records consistently identify 4.14 as the fixed release, although one truncated Patchstack description refers to versions beginning at 4.14 and introduces ambiguity about the lower boundary.

The affected input field, endpoint, shortcode, administrative workflow, and rendering path are not identified in the supplied material. In general, stored XSS here means that attacker-influenced content is persisted by the plugin and later inserted into generated WordPress output without adequate output encoding or context-appropriate sanitization.

Successful exploitation depends on access to a content-entry workflow that stores data subsequently rendered by Groundhogg. The context does not establish whether a subscriber, contributor, editor, administrator, or another role is sufficient. A victim viewing the affected page may experience script execution in an authenticated browser, potentially exposing session-related data or enabling actions under the victim's privileges.

### Geo Mashup — CVE-2026-144101

Geo Mashup versions before 1.13.28 are affected by another CWE-79 stored XSS vulnerability. Version 1.13.28 is the stated fixed release. One truncated Patchstack entry appears to describe discovery in versions 1.13.28, but the CVE description and affected-version title identify 1.13.28 as the remediation boundary.

The supplied sources do not name the vulnerable map annotation, location attribute, shortcode, frontend component, or administrative screen. Exploitation therefore requires a content path that stores attacker-influenced map or location data and later displays it. The exact WordPress privilege level and victim interaction are also unspecified; a public map page could provide broad exposure, but the available material does not confirm that public viewing is sufficient.

If exploited, the script executes when the stored content is rendered. Possible consequences include browser-side data theft, unauthorized actions performed with a victim's session, and compromise of administrative functionality.

### Simple Product Options for WooCommerce — CVE-2026-144016

Pektsekye's Simple Product Options for WooCommerce plugin is identified as product-options-for-woocommerce and simple_product_options_for_woocommerce. Versions before 1.0.2 are affected, and 1.0.2 is the documented fixed release.

The issue is also classified as CWE-79 and permits stored XSS. The exact option field, request path, hook, and template are not disclosed in the provided records. Product-option data entered through an affected workflow may persist until it is sanitized or removed and may execute when a shopper or administrator views the relevant WooCommerce output, although the precise triggering route is not established.

The source records a CVSS 3.1 score of 7.1 HIGH, with an exploitability score of 2.8 and an impact score of 3.7. The displayed CVSS vector is the opaque identifier `21595511-bba5-4825-b968-b78d1f9984a3`, not a readable vector string, so its individual attack and impact components cannot be independently interpreted from the context.

The advisory lists several CAPEC classifications, including Stored XSS, DOM-Based XSS, Reflected XSS, MIME Type Mismatch, and AJAX Footprinting. These are associated attack-pattern categories, not confirmation that every listed technique is independently exploitable in the plugin. The GitHub proof-of-concept section contains no repository results, and no active exploitation is reported.

## Mitigation

### Groundhogg

- Update Groundhogg to 4.14 or later and verify the deployed version and plugin files.
- Until the update is applied, limit plugin-related content-entry workflows to fully trusted administrators; disable the plugin if it is not required.
- Review stored Groundhogg records and rendered pages for script elements, event-handler attributes, suspicious URLs, and unnecessary HTML.
- Review account activity and administrative actions involving Groundhogg data for unauthorized changes.
- Use a restrictive Content-Security-Policy as defense in depth where practical, without treating it as a substitute for updating.

### Geo Mashup

- Update Geo Mashup to 1.13.28 or later and confirm the installed version.
- If immediate updating is not possible, disable the plugin or restrict map-producing pages and content-management capabilities.
- Inspect stored locations, map descriptions, titles, and related fields for unauthorized script or HTML payloads.
- Audit editor and administrator activity for suspicious changes to map data.
- Apply a restrictive Content-Security-Policy where operationally feasible.

### Simple Product Options for WooCommerce

- Update Simple Product Options for WooCommerce to 1.0.2 or later and verify that the update was applied.
- Review stored product-option values for script tags, event-handler attributes, dangerous URL schemes, and unexpected markup. Preserve relevant evidence before removing malicious values.
- Restrict product and product-option editing privileges to trusted users until the fixed version is confirmed active.
- Review WooCommerce product changes and administrative activity for unauthorized edits, especially newly introduced unusual option content.
- Disable the plugin on affected storefronts if it is unnecessary or a timely update is not possible.
- Purge relevant page, object, and CDN caches after cleanup so cached pages do not continue serving malicious content.
- Review browser-side indicators such as unexpected outbound requests, unauthorized administrative actions, and suspicious changes to product or order data.

## Expert insight

Patching these plugins is necessary, but it does not automatically remove payloads that may already have been stored. Each vulnerability uses a persistence mechanism, so a fixed release can continue to display malicious content until affected records are cleaned or sanitized. Version verification, stored-content review, privilege review, cache invalidation, and retrospective activity monitoring are therefore important companion controls.

The products also illustrate how stored XSS risk depends on workflow design. Groundhogg and Geo Mashup handle operational content in marketing and mapping environments, while Simple Product Options for WooCommerce sits directly in product rendering. The supplied sources do not establish the precise vulnerable fields or required roles, so real-world exposure should be determined through configuration and permission testing rather than assumptions.

For CVE-2026-144016, the explicit 7.1 HIGH rating and remote-exploitability statement make it the most clearly documented urgency signal in this group. That said, none of the three CVEs should be characterized as actively exploited based on the current evidence.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=stored-xss-risks-in-groundhogg-geo-mashup-and-simple-product-opt-2a9f1e)

#WordPressSecurity #StoredXSS #CVE_2026_144016 #CVE_2026_148624 #CVE_2026_144101 #WooCommerce