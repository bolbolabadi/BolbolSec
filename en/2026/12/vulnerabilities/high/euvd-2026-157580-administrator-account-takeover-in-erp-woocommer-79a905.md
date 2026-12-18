# EUVD-2026-157580: Administrator Account Takeover in ERP WooCommerce CRM Plugin

![EUVD-2026-157580: Administrator Account Takeover in ERP WooCommerce CRM Plugin](http://vulners.com/static/img/euvd.png)

## Executive summary

EUVD-2026-157580 describes a privilege-escalation vulnerability in the ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce plugin for WordPress. The issue affects all versions up to and including 2.0.1 and permits an authenticated user with CRM Agent-level access, or any role holding the `erpcrmaddcontact` capability, to target another user's ERP record.

The flaw lies in the `createcontact` handler for the `POST /erp/v1/crm/contacts` REST endpoint. The handler accepts an attacker-controlled `id` from the raw JSON request body and checks only the `erpcrmaddcontact` capability. It neither verifies ownership of the referenced ERP record nor prevents the request from changing the linked WordPress user's email address.

This behavior can be chained with WordPress's normal password-reset workflow. If the targeted record belongs to the site Administrator, the attacker may replace the administrator's email address with an address they control and request a password reset. The resulting impact is takeover of a distinct, already-privileged account rather than a direct promotion of the attacker's original account.

The provided source contains no linked vulnerability records, fixed version, public exploit code, or evidence of exploitation in the wild. Its `informational` metadata therefore should not be interpreted as evidence that the underlying attack chain is harmless.

## Affected systems

- **Product:** ERP: Complete HR, Accounting & CRM Suite Built for WooCommerce
- **Platform:** WordPress
- **Affected versions:** All versions up to and including `2.0.1`
- **Vulnerable endpoint:** `POST /erp/v1/crm/contacts`
- **Handler:** `createcontact`
- **Required access:** An authenticated account with CRM Agent-level access or another role carrying the `erpcrmaddcontact` capability
- **Fixed version:** Not identified in the provided advisory

No separate unauthenticated attack path is described. Exploitation requires authentication and possession of the relevant capability.

## Detailed vulnerability analysis

The `createcontact` handler permits a caller to supply an `id` value identifying an existing ERP people record. Its authorization check verifies only that the caller possesses the `erpcrmaddcontact` capability. It does not determine whether the referenced record belongs to the caller or whether the caller is permitted to modify the associated WordPress account.

The request is passed to `erpinsertpeople`, which performs an upsert. When the supplied `id` matches an existing people record, that record is loaded and its linked WordPress user is resolved. The critical difference from the `updatecontact` handler is that `createcontact` does not strip the `email` field before invoking this operation. An attacker can therefore include an attacker-controlled email address in the request and cause `wpupdateuser` to replace the email address associated with the targeted WordPress user.

The endpoint schema labels `id` as readonly, but that restriction does not enforce the intended behavior. `WPRESTRequest` still exposes raw JSON body parameters, allowing the attacker to include `id` in the request body despite its schema designation.

Once the administrator's email address has been changed, the attacker can use WordPress's standard password-reset flow to receive a reset message at the attacker-controlled address. This creates a practical chain from limited authenticated CRM access to control of an existing Administrator account.

### Attack preconditions

The documented chain requires:

1. A vulnerable plugin installation at version `2.0.1` or earlier.
2. An authenticated WordPress account with the `erpcrmaddcontact` capability.
3. Knowledge or discovery of the `id` associated with an ERP people record linked to the target user.
4. A target WordPress account that can be reached through the password-reset flow.

The available information does not clarify whether target record identifiers are readily discoverable through other plugin endpoints or whether an attacker needs prior knowledge of a specific identifier.

### Impact

The primary impact is unauthorized control of a WordPress account. A successful attack against an Administrator record could expose administrative functions, site content, user management, plugin controls, and any information accessible to that account. The vulnerability changes the identity associated with an existing privileged account; it does not directly alter the permissions of the attacker's original account.

No evidence in the supplied source indicates active exploitation, exploitation in the wild, public exploit code, or a specific campaign targeting this plugin.

## Mitigation

The provided advisory does not identify a patched release. Operators should therefore verify the plugin changelog and vendor security notice before assuming that any particular release resolves the issue.

Until a verified fix is available, practical containment options include:

- Review every WordPress role assigned the `erpcrmaddcontact` capability and remove that capability from accounts that do not require CRM contact creation.
- Disable the plugin's CRM contact functionality, or block access to `POST /erp/v1/crm/contacts`, where operationally acceptable.
- Apply a temporary server-side control that rejects or sanitizes body-supplied `id` and `email` values on `createcontact` requests before they reach `erpinsertpeople`. Compatibility testing and reliable backups should precede such a deployment.
- Review REST API, WordPress user-profile, email-change, and password-reset logs for unexpected administrator email updates and subsequent reset requests.
- Compare ERP people records with WordPress users to identify inconsistencies in linked user IDs, account ownership, or email addresses.
- If unauthorized administrator email changes are found, restore the legitimate email address, invalidate relevant sessions and authentication cookies, rotate affected credentials and recovery credentials, and inspect the account for persistent unauthorized changes.

### Detection guidance

Detection should focus on authenticated requests to `POST /erp/v1/crm/contacts` that contain a body-level `id`, an unexpected `email`, or both. Particular attention is warranted for requests from accounts whose only relevant privilege is `erpcrmaddcontact`.

Useful correlation points include:

- The requesting WordPress account and REST authentication token.
- The ERP people record and linked WordPress user affected by the request.
- A subsequent `wpupdateuser` event changing an administrator email address.
- A password-reset request for the same account shortly afterward.
- Other profile changes, new administrator sessions, or sensitive configuration changes following the reset.

WordPress or plugin audit logging may be necessary because the request can originate from an otherwise legitimate authenticated user.

## Expert insight

This issue illustrates why schema annotations are not a substitute for server-side authorization. Marking `id` as readonly may improve API documentation or generated-client behavior, but it does not prevent `WPRESTRequest` from accepting the same parameter in a raw JSON body. Security controls must therefore be enforced inside the handler and in the data-access path.

The core design problem is broader than a missing capability check. The `createcontact` operation shares an upsert function with a path capable of modifying a linked WordPress user, while failing to constrain ownership and the fields that may cross the CRM-to-user trust boundary. A robust fix should validate the relationship between the authenticated actor and the referenced record, reject sensitive fields where they are not required, and prevent contact creation from becoming an indirect user-profile modification primitive.

The provided intelligence lacks a fixed version and exploitation telemetry, so the operational priority should be driven by account privilege and reachable capability rather than by the source's technical score. A low-privileged account with `erpcrmaddcontact` should not be able to influence an Administrator identity, and the combination of an arbitrary record selector, an unfiltered email field, and a standard reset workflow makes that boundary failure consequential.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-157580-administrator-account-takeover-in-erp-woocommer-79a905)

#WordPress #CVE #PrivilegeEscalation #AccountTakeover #RESTAPI #WooCommerce