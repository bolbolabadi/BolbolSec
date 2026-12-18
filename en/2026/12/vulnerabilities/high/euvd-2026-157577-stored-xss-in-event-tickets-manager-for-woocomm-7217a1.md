# EUVD-2026-157577: Stored XSS in Event Tickets Manager for WooCommerce Plugin Exposes Admin Sessions

![EUVD-2026-157577: Stored XSS in Event Tickets Manager for WooCommerce Plugin Exposes Admin Sessions](http://vulners.com/static/img/euvd.png)

## Overview

A Stored Cross-Site Scripting (XSS) flaw has been disclosed in the **Event Tickets Manager for WooCommerce** plugin for WordPress, affecting versions **up to, and including, 1.6.2**. The weakness sits in the plugin's cart and order-line-item workflow: values posted by an unauthenticated visitor through the `wpsetmfw` parameter are accepted by `wpsetmfwcartitemdata` and later stored as WooCommerce order item metadata by `wpsetmfwcreateorderlineitem`, with insufficient input sanitization and output escaping.

Because the injected script is persisted in order data rather than reflected on a single response, it runs in the browser of whoever opens that order next — typically an administrator or shop manager working in WooCommerce. The result is script execution in a privileged browser context, which can be leveraged to act with the victim's session rights.

The disclosure is tracked as **EUVD-2026-157577**. The context available for this article contains no CVE identifier, no CVSS vector, and no patch reference; those details are not inferred here.

## Root cause and attack path

### The nonce gate is not an authorization barrier

The save operation that persists the malicious values is protected by a public nonce, `wpsetwmfwatcnonce`. The advisory notes that this nonce is emitted to **every visitor** on the event product page. A visitor who never authenticifies can simply retrieve the nonce from the page markup and submit it alongside crafted ticket fields. The mechanism therefore functions as a CSRF-style freshness token rather than an access-control check, and it provides no meaningful barrier against anonymous attackers.

### `sanitizetextfield` is not an HTML sanitizer

The advisory describes the behavior of `sanitizetextfield` as removing certain bare sequences while leaving HTML entities and specific spacing constructs intact. That is sufficient to allow entity-encoded markup and script-like payloads to pass through unchanged into order item metadata. When that metadata is later rendered inside the WooCommerce admin order edit screen, the browser decodes the entities and the payload becomes live markup in a trusted origin.

### Where the script runs

The trigger is administrative rather than public: an administrator, shop manager, or another user who views the injected order on the WooCommerce order edit screen executes the stored script. Impact is therefore bounded by the victim's browser security context and by whatever the injected script attempts to do — but script execution in an authenticated back-office session is a well-established route to session theft, administrative action, and further persistence.

## Affected systems

- **Product:** Event Tickets Manager for WooCommerce (plugin for WordPress)
- **Affected versions:** up to, and including, **1.6.2**
- **Vulnerable surface:** public cart and order-line-item creation, reachable by unauthenticated visitors where guest checkout or cart-based order creation is enabled
- **Affected parameter / code path:** `wpsetmfw` → `wpsetmfwcartitemdata` → `wpsetmfwcreateorderlineitem` → WooCommerce order item metadata
- **Privilege impact:** stored script execution in an administrator or shop manager browser session when the poisoned order is opened
- **Identifier:** EUVD-2026-157577

The technical risk score shown in the source (`0/100`) reflects the fact that no vulnerability records were linked for scoring. That value is an artifact of the scoring pipeline and is not evidence that the issue is harmless or unexploitable.

## Mitigation

The available context does not name a fixed release, so no upgrade target can be stated with certainty. The following sequence reflects the confirmed weakness and the practical controls described in the advisory.

1. **Identify the installed version and move to a vendor-confirmed fix.** Check whether the site runs Event Tickets Manager for WooCommerce 1.6.2 or earlier, and upgrade to the release the vendor explicitly identifies as fixing this Stored XSS issue. Because the advisory in context names no fixed version, confirm the target release with the vendor before deploying.
2. **Remove or deactivate the plugin in the interim** on stores where unauthenticated customers can create carts or orders, since the vulnerable path is public-facing.
3. **Treat `wpsetmfw` ticket fields as untrusted input.** Reject or strip dangerous HTML constructs at the point of storage, and apply context-appropriate output encoding wherever order item metadata is rendered in both administrative and customer-facing views. `sanitizetextfield` alone does not neutralize entity-encoded markup.
4. **Do not treat `wpsetwmfwatcnonce` as access control.** Because the event product page renders it for all visitors, pair it with an explicit server-side authorization and validation check on the ticket fields themselves.
5. **Review existing order data.** Inspect recent WooCommerce orders and their order item metadata for unexpected tags, HTML entity sequences, or event-handler attributes, and review administrative account activity around any suspicious orders.
6. **Rotate privileged sessions and credentials** if script-bearing metadata is discovered, invalidate active WordPress and WooCommerce administrative sessions, and check for unauthorized administrator accounts, unexpected plugin installs, or rogue administrator actions.
7. **Monitor for probing activity.** Watch cart, checkout, and order-creation requests carrying `wpsetmfw` values that contain HTML entities, script-like markup, or encoded payloads, and review access logs for anomalous requests against event product pages and the WooCommerce order edit screen.
8. **Add a restrictive Content-Security-Policy** where operationally feasible. CSP is defense in depth that limits script execution impact; it does not replace the required server-side sanitization and output escaping.

## What remains unknown

The advisory context provides no patch version, no formal CVSS vector, no CVE identifier, and no confirmed exploitation data. There is no evidence in the available material of malicious campaigns, exploit repositories, or activity attributed to a specific threat actor. Stores should treat the issue as a live, publicly reachable input path rather than wait for exploitation telemetry that may never be published.

## Expert insight

What makes this disclosure notable is not the XSS class itself but the combination of two design choices. First, the plugin relies on a nonce that the public product page hands to every anonymous visitor, so the only nominally protective control in the save path is effectively transparent to an attacker. Second, the plugin delegates sanitation to a text-field filter that is not designed to neutralize HTML, meaning entity-encoded markup can be persisted verbatim into order metadata that WooCommerce later renders inside the administrative interface.

The stored nature of the flaw also shapes the response timeline. There is no window in which a payload is reflected and disappears; a successful injection lives in the database until an order is viewed, which can be days later and may happen during routine order management. That delay means remediation cannot stop at patching — historical order metadata has to be inspected, and any order opened by an administrator in the meantime may already have triggered script execution in a privileged session.

The realistic severity for a store running guest checkout is high, because the path is unauthenticated, the payload persists, and the execution context is the back office. It stops short of critical in the absence of any observed exploitation, no public exploit code and no confirmed attacker campaigns, plus the practical constraint that the flaw still requires an order to be created and then opened by staff. Risk assessment for any individual site should also weigh whether guest ordering is enabled at all, since several WooCommerce configurations require accounts for checkout and would remove the unauthenticated entry point.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-157577-stored-xss-in-event-tickets-manager-for-woocomm-7217a1)

#WordPress #WooCommerce #EventTicketsManager #StoredXSS #CrossSiteScripting