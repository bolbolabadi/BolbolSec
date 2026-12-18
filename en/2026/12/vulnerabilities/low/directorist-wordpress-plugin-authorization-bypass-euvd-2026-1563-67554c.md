# Directorist WordPress Plugin Authorization Bypass (EUVD-2026-156320) Enables Unauthenticated Subscriber Account Creation

![Directorist WordPress Plugin Authorization Bypass EUVD-2026-156320 Enables Unauthenticated Subscriber Account Creation](http://vulners.com/static/img/euvd.png)

## Background

Directorist is a WordPress plugin that adds directory and listing functionality to sites. According to a published advisory tracked as EUVD-2026-156320, versions up to and including 8.7.3 contain a missing authorization check in a REST API endpoint designed to create WordPress users. The flaw allows callers who are not logged in to create a new subscriber account on the affected site.

## Affected systems

- **Product:** Directorist plugin for WordPress
- **Affected versions:** 8.7.3 and earlier
- **Vulnerable endpoint:** `POST /wp-json/directorist/v1/users`
- **Exploitation prerequisite:** WordPress must be configured with the `users_can_register` option set (the "Anyone can register" membership setting)
- **Tracking identifier:** EUVD-2026-156320

## Root cause and attack path

The vulnerability stems from the use of a filter callback named `directoristallowreadcontextpermission` inside the REST route's permission logic. According to the advisory, this callback overrides the standard `promote_users` capability check that WordPress would normally apply to user-creation operations. With that check bypassed, the route accepts unauthenticated `POST` requests and processes them as legitimate user creation.

Because the endpoint accepts the account password directly in the request, an attacker does not need to wait for email confirmation, solve a CAPTCHA, or interact with a honeypot. The advisory also notes that the REST route is not protected by the same `registration_errors` filters or email verification that are commonly attached to the standard `wp-login.php` registration form, which makes automated account creation straightforward on sites that meet the prerequisite.

## Impact

The concrete outcome of a successful request is the creation of a new WordPress subscriber account whose credentials are fully controlled by the attacker. The advisory explicitly states that no privilege escalation beyond the subscriber role is possible through this flaw. Practical consequences therefore center on:

- Bulk creation of low-privilege accounts for spam, content injection as a subscriber, or as a foothold for follow-on attacks that exploit other vulnerabilities accessible to authenticated users.
- Circumvention of anti-automation and verification controls that site owners typically rely on for the default registration form.
- Pollution of the user database with attacker-created records.

The vulnerability does not, by itself, grant administrative access, access to other users' data, or the ability to modify site content beyond what a subscriber can normally do.

## Mitigation

1. **Update Directorist:** Upgrade to a release that addresses the missing authorization check. The advisory supplied with this article does not name the fixed version, so confirm the corrected release in the plugin's official changelog before deploying.
2. **Disable public registration:** If the site does not require open registration, turn off the WordPress "Anyone can register" option. This removes the exploitation prerequisite and neutralizes the issue until the plugin is patched.
3. **Restrict the route:** Until the patch is in place, block `POST /wp-json/directorist/v1/users` at the reverse proxy, web application firewall, or WordPress security layer. Deny the route outright rather than only rate-limiting it.
4. **Audit existing users:** Review the WordPress user list for subscriber accounts that were not created by the site owner, particularly those created close to the advisory publication date of 2026-12-15. Remove any accounts that cannot be accounted for.
5. **Inspect logs:** Search web server and WordPress logs for `POST` requests against `/wp-json/directorist/v1/users` from unauthenticated clients. High volumes of such requests are a strong indicator of attempted or successful exploitation.
6. **Apply defense in depth:** Ensure that any future REST endpoint capable of creating users enforces an explicit capability check, and that anti-automation controls (CAPTCHA, rate limiting, email verification) are uniformly applied to REST-based registration paths and not only to `wp-login.php`.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=directorist-wordpress-plugin-authorization-bypass-euvd-2026-1563-67554c)

#Directorist #WordPress #AuthorizationBypass #REST_API #AccountCreation