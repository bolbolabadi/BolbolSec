# EUVD-2026-157574: Stored XSS in FunnelKit Payment Gateway for Stripe WooCommerce Plugin via `errormessage` Parameter

![EUVD-2026-157574: Stored XSS in FunnelKit Payment Gateway for Stripe WooCommerce Plugin via `errormessage` Parameter](http://vulners.com/static/img/euvd.png)

## Overview

EUVD-2026-157574 describes a stored cross-site scripting (XSS) weakness in the **FunnelKit Payment Gateway for Stripe WooCommerce** plugin for WordPress. The flaw exists in all versions up to and including **1.17.0** and is rooted in insufficient sanitization of attacker-controlled input together with inadequate escaping when the value is rendered back to the browser.

The vulnerable input is the `errormessage` parameter, which is handled as part of the plugin's checkout and order-processing flow. A value submitted there is persisted and later emitted into page output, where it is interpreted as script content rather than as plain text.

## Why the preconditions do not raise the bar

Two protections are documented in the advisory, and neither of them meaningfully blocks an anonymous attacker:

- **Nonce exposure.** The request that carries the vulnerable parameter is gated by a nonce, but that nonce is publicly emitted to anonymous visitors on the checkout page. Anything visible in page source to an unauthenticated visitor can be harvested and replayed.
- **Order ownership check.** The affected handler verifies that the requester owns the referenced order. An attacker can satisfy this trivially by placing a guest order themselves and then targeting that order.

The result is that when **guest checkout** and the **Stripe card gateway** are enabled in the plugin, the full chain — obtain nonce, create guest order, inject stored payload, await a visitor — is reachable by any unauthenticated visitor with no credentials at all.

## Impact

Stored XSS of this shape executes in the browser of whoever loads the affected page. In a WordPress storefront, that includes administrators viewing order or gateway records, which is the scenario that makes this class of bug materially more than a cosmetic issue: script execution in an authenticated administrator session can be used to perform administrative actions, exfiltrate session material, or stage further compromise of the site.

The blast radius depends on configuration. Stores that disable guest checkout, or that do not activate the Stripe card gateway, remove the preconditions described in the advisory. Stores with both enabled and with privileged users browsing order-related pages are the exposed case.

## What remains unknown

The source does not state whether a fixed release has been published, whether exploitation has been observed in the wild, or whether public proof-of-concept code exists. No CVE identifier is assigned in the provided material, and no linked technical vulnerability record is available from which a CVSS vector, severity score, or exploit-activity indicator could be drawn. The supplied risk assessment is informational and carries a technical score of zero precisely because nothing is linked to score.

Because no fixed version is named, version 1.17.0 and earlier should be treated as affected until the vendor explicitly documents a fix for the `errormessage` parameter. A version number alone is not evidence of remediation.

## Affected systems

| Item | Detail |
| --- | --- |
| Product | FunnelKit Payment Gateway for Stripe WooCommerce plugin for WordPress |
| Affected versions | All versions up to and including 1.17.0 |
| Vulnerability class | Stored cross-site scripting via the `errormessage` parameter |
| Attack vector | Network / web, unauthenticated |
| Preconditions | Guest checkout enabled and Stripe card gateway enabled |
| Fixed version | Not identified in the available source |
| Identifier | EUVD-2026-157574 (no CVE assigned in the source) |

## Mitigation

1. **Patch from a verified vendor release.** Update to a FunnelKit release that explicitly states the stored XSS in the `errormessage` parameter is fixed. Do not assume an unverified newer version resolves the issue; confirm the changelog wording before treating the deployment as remediated.
2. **Temporary workaround.** Where an immediate verified update is not possible, disable guest checkout and/or the Stripe card gateway in the plugin settings, since these are the preconditions the advisory describes for the unauthenticated chain. Restrict access to the affected checkout and order-processing functionality to the extent operationally feasible.
3. **Detection.** Review WordPress and web-server access logs for requests containing the `errormessage` parameter, with attention to requests tied to guest-created orders and to payloads containing script-like or event-handler syntax. Inspect stored order, checkout, and gateway data for anomalous `errormessage` values, and correlate suspicious requests with the subsequent page views by administrators and customers.
4. **Containment.** If malicious payloads are found in stored data, remove them from the database and from any cached or rendered output, invalidate relevant page and object caches, rotate administrative sessions, and review privileged accounts for unexpected activity before returning the site to normal operation.

## Expert insight

The interesting detail here is not the sanitization gap itself — stored XSS through an unescaped parameter is a familiar shape — but the authentication architecture around it. A nonce is frequently treated as an access control, yet a nonce that is printed into public page source is a client-visible token, and it defends only against cross-site request forgery, not against an attacker who can simply read the page. Pairing that with an ownership check that an attacker satisfies by creating the resource themselves produces a control that looks layered but collapses to a single anonymous request.

That pattern recurs in WooCommerce extensions generally. Order-scoped handlers are particularly prone to it, because order identifiers are attacker-provisionable: a guest order is a free ticket that passes an ownership test. Reviewers should treat "nonce plus ownership verification" as a weak barrier when both values are derivable by the same unauthenticated party, and should instead look for the actual defect — whether the persisted value is escaped at the point of output, in every context in which it is rendered, including administrative screens and emails.

The second point concerns severity framing. The absence of a CVE, a CVSS vector, and any exploitation telemetry does not make this benign, nor does it make it urgent in the way a pre-authentication remote code execution flaw would be. The realistic ceiling is browser-side script execution that can escalate to administrative session actions, while the realistic floor is a defacement-level nuisance if the payload never reaches a privileged session. The determining variables are configuration and who views the affected pages, which is why the guest-checkout and gateway toggles are the practical control points in the interim.

Finally, absence of exploitation data should be read for what it is: an evidence gap. The advisory excerpt offers no observation of active exploitation, no PoC availability, and no fixed version, which leaves defenders without a vendor-confirmed remediation path and without a clear picture of whether the flaw has been picked up by commodity scanning. That combination — plausible chain, unconfirmed exploitation, no named fix — is the configuration in which log review and configuration-based mitigation carry more weight than usual.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-157574-stored-xss-in-funnelkit-payment-gateway-for-str-7c8cc7)

#WordPress #WooCommerce #FunnelKit #StoredXSS #PaymentGateway #VulnerabilityDisclosure