# Stored XSS in Spina CMS Navigation Items Enables Privilege Escalation (CVE-2026-147290)

![Stored XSS in Spina CMS Navigation Items Enables Privilege Escalation CVE-2026-147290](stored-xss-in-spina-cms-navigation-items-enables-privilege-escal-023cb8.png)

## Overview

CVE-2026-147290 documents a stored cross-site scripting (XSS) flaw in Spina CMS, a Ruby on Rails-based content management system. The vulnerability is rooted in the custom URL field used to build navigation entries: the field accepts arbitrary URI schemes and does not enforce an allow-list of web-safe protocols.

The advisory states that any authenticated non-administrator user can submit a `javascript:` URI as the target of a custom navigation item. Once stored, the payload fires whenever an administrator clicks the entry inside the admin navigation editor, or whenever a public visitor clicks the corresponding menu item on the front-end site. Execution happens in the victim's browser session, in the origin of the Spina CMS deployment.

## Affected systems

- **Product:** Spina CMS
- **Affected versions:** 2.16.0 through 2.21.0 (inclusive)
- **Vulnerable component:** Custom URL navigation items
- **Required privilege:** Authenticated user without administrator rights
- **Trigger:** Victim (administrator or public visitor) clicks the malicious navigation entry
- **Recorded severity:** Medium (CVSS 5.4 per the advisory)

The advisory does not specify a patched version. Version 2.16.0 is the lower bound and 2.21.0 is the upper bound explicitly listed; deployments outside that range were not described as affected in the source material and should not be assumed safe without vendor confirmation.

## Technical details

The root cause is insufficient input validation on the custom URL field of navigation items. Most navigation link pickers accept full URIs and need to enforce a strict scheme allow-list (for example, `http:` and `https:`) while rejecting executable or data-carrying schemes such as `javascript:`, `data:`, and `vbscript:`. Spina CMS 2.16.0–2.21.0 does not appear to perform that filtering before persisting the value.

When the navigation entry is later rendered, the stored URI is emitted as the `href` attribute of the anchor element without sanitising the scheme. Clicking the link therefore navigates the browser to the supplied scheme, executing attacker-controlled JavaScript in the context of the Spina CMS origin.

The advisory describes two exploitation paths that both rely on the same stored payload:

1. **Administrative escalation path.** A low-privilege editor crafts a navigation item with a `javascript:` URI. An administrator reviewing or rearranging navigation in the back office clicks the link. The script runs with the administrator's session and can read the CSRF token, then issue a privileged request to create a new administrator account under the attacker's control.
2. **Public visitor path.** The same malicious entry is rendered on the public site as part of a menu. Any visitor who clicks it executes the script in the CMS origin, enabling session theft, credential capture from in-page forms, or staged requests against authenticated functionality still attached to the visitor's cookies.

The recorded CVSS score of 5.4 sits in the medium band. The supplied context does not include the full CVSS vector, and the editorial risk assessment accompanying the advisory rates the technical score as 0/100 because no corroborated vulnerability record was linked. The discrepancy is worth noting when prioritising remediation.

## Mitigation

The supplied advisory does not identify a vendor-issued patch or fixed version. Defenders should therefore combine compensating controls with active monitoring while waiting for an upstream fix:

- **Restrict navigation editing.** Limit the ability to create or modify custom URL navigation items to trusted administrator roles until validation is enforced upstream.
- **Validate schemes server-side and client-side.** Reject `javascript:`, `data:`, `vbscript:`, and any other non-web schemes when persisting navigation URLs. A strict allow-list of `http:` and `https:` (plus `mailto:` and `tel:` if explicitly required) is the safer baseline.
- **Audit existing navigation items.** Inspect every custom URL in the navigation configuration for unexpected schemes, including URL-encoded variants such as `javascript%3A`. Remove any entries that fail the audit.
- **Review administrator accounts.** Cross-reference recent administrator-account creation events against authorised change tickets. Investigate and roll back any unexplained additions.
- **Harden CSRF and session handling.** Confirm CSRF tokens are bound to session cookies with appropriate `SameSite` attributes, are rotated on privilege changes, and are invalidated on suspicious activity. These controls reduce blast radius but do not eliminate the stored XSS.
- **Monitor and detect.** Search application and admin activity logs for navigation-item edits containing `javascript:`, `data:`, `vbscript:`, or encoded equivalents. Alert on new administrator accounts created shortly after such edits.
- **Plan the upgrade path.** Track the Spina CMS release notes and security advisories for a fixed version. Do not assume any version outside 2.16.0–2.21.0 is safe without confirmation from the vendor.

## Caveats

The advisory was published on 2026-12-08 and the supplied context does not mention public exploit code, mass scanning, or exploitation in the wild. The CVSS vector is also not provided, so the 5.4 score should be treated as a starting point rather than a definitive measurement. Defenders in regulated environments may wish to escalate the priority above the medium rating because the described impact chain (admin account creation) is structurally severe.

## Disclosure timeline

- **2026-12-08** — Vulnerability record published (CVE-2026-147290).

No earlier dates, vendor acknowledgements, or patch releases are documented in the supplied material.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=stored-xss-in-spina-cms-navigation-items-enables-privilege-escal-023cb8)

#SpinaCMS #storedXSS #XSS #CMSsecurity #websecurity #CVE_2026_147290