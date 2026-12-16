# EUVD-2026-157578: Authorization Bypass in FunnelKit Plugin Exposes WordPress WooCommerce Opt-In Contact Data

![EUVD-2026-157578: Authorization Bypass in FunnelKit Plugin Exposes WordPress WooCommerce Opt-In Contact Data](http://vulners.com/static/img/euvd.png)

## Executive Summary

The FunnelKit – Funnel Builder Plugin for WooCommerce Checkout plugin for WordPress contains an authorization bypass affecting all versions up to and including 3.19.0.4. The flaw allows unauthenticated attackers to view a victim's opt-in contact record — including first name, last name, email address, phone number, and internal contact ID — by exploiting a session-handling weakness that does not properly verify whether the requesting user is authorized to access that record.

## Technical Details

The root cause is insufficient authorization verification in the plugin's request handling logic. When a victim is lured to a funnel page via a URL containing an attacker-controlled `wffn-si` session key, and the victim subsequently submits an opt-in form while bound to that key in the same browser session, the plugin renders the resulting opt-in contact record into the `wffnOptinData` JavaScript object. The data is exposed on the front-end page and is reachable through the attacker-supplied session key, enabling the attacker to retrieve personal contact details without authentication.

The advisory does not specify a CVE identifier, a CVSS vector, a fixed version, or vulnerability classification metadata. No in-the-wild exploitation, proof-of-concept code, or threat-actor attribution is reported in the available source, and the underlying technical record contains no linked vulnerability references.

## Affected Systems

- Product: FunnelKit – Funnel Builder Plugin for WooCommerce Checkout (WordPress plugin)
- Affected versions: All versions up to and including 3.19.0.4
- Platform: WordPress sites running WooCommerce with the FunnelKit plugin installed and using public-facing opt-in funnel pages

## Mitigation

- Update the FunnelKit – Funnel Builder Plugin for WooCommerce Checkout plugin to a version the vendor explicitly identifies as fixing this authorization bypass. The advisory does not name a fixed version, so administrators should consult the vendor's release notes or support channels rather than assuming that any newer version is safe.
- Until a vendor-confirmed fix is installed, disable or remove the plugin on sites where public funnel pages and opt-in forms are in use.
- Restrict access to funnel pages and their `wffn-si` session handling where feasible, and avoid loading funnel pages containing attacker-supplied `wffn-si` values on trusted origins.
- Review front-end pages and browser responses for unexpected `wffnOptinData` objects, particularly on funnel pages associated with unfamiliar `wffn-si` values, and treat any exposed contact fields as potentially disclosed.
- Inspect server, proxy, and application logs for requests containing unusual or repeated `wffn-si` values and for anomalous funnel-page or opt-in-form access patterns. These should be treated as investigative leads rather than confirmed signatures.
- If unauthorized exposure is suspected, identify which contact records may have been rendered and follow applicable privacy-breach notification and remediation procedures.

## Real-World Impact Assessment

The described vulnerability requires victim interaction: the victim must visit an attacker-supplied funnel URL and submit an opt-in form. That prerequisite raises the exploitation bar relative to fully self-contained, unauthenticated attacks. The disclosed fields, however, include personal contact information, and the access path does not require credentials or prior access to the victim's environment. The advisory does not include evidence of active exploitation or a fixed release, and the source's stated informational severity rating is inconsistent with the described unauthenticated exposure of personal data.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-157578-authorization-bypass-in-funnelkit-plugin-expose-7c3fe2)

#FunnelKit #WordPress #WooCommerce #Authorization_Bypass #PII_Exposure #Web_Security