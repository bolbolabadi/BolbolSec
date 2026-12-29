# ZITADEL Login V2 Let Sessions Skip Required Password Changes (DHI-OB76-OWB6-ARR5-222A)

![ZITADEL Login V2 Let Sessions Skip Required Password Changes DHI-OB76-OWB6-ARR5-222A](http://vulners.com/static/img/osv_dhi.png)

## Executive summary

ZITADEL's hosted Login V2 UI performed its pending-password-change check at one point only: directly after the user submitted a password. When an existing browser session was reused to satisfy a login, that condition was never re-evaluated, and the login completed even though the credential was still supposed to be rotated. The flaw is documented in advisory **DHI-OB76-OWB6-ARR5-222A** (OSV record `OSV:DHI-OB76-OWB6-ARR5-222A`), published 2026-12-23.

The consequence is not unrestricted access — an attacker still needs a known password or control of a signed-in browser — but it quietly converts a credential the identity provider believes it has revoked into continuing access. The same shortcut is available to the legitimate user, and it produces no user-visible signal.

## What the defect actually does

Two distinct "must change password" states are affected:

- A password an administrator has set with the change-required flag.
- A password whose age has passed the maximum defined by the password expiry policy.

In both cases Login V2 relies on the state being caught during authentication. Because the check is bound to the password-submission event rather than to the login transaction as a whole, a session that already exists in the browser carries the login through untouched.

The advisory additionally describes second-factor state held inside the session being trusted on its own: where a session was created with password plus U2F, that U2F verification remained valid after an administrator assigned a new password and was accepted as sufficient on its own.

## Root cause

This is a check-placement problem rather than a logic flaw in the policy engine. The policy is evaluated once, at credential submission, and never again for the rest of the login. Session reuse effectively routes around the single enforcement point. The related U2F behaviour suggests the session's recorded authentication state was treated as authoritative without being invalidated when the credential backing it changed.

## Attack scenarios

**Expired password keeps working.** A session established with the password continues to complete new logins after the password exceeds the expiry maximum. The expiry policy is unenforced for the lifetime of that session.

**Mandated change is skipped silently.** After signing in with the administrator-set password, the user can leave the change-password page and restart the login, which completes on the session just created. The advisory notes the user is not alerted — this applies equally when the user does it deliberately.

**Forced reset fails to evict a session.** If the session was signed in with password and U2F, an administrator setting a new password does not invalidate the stored U2F state, which is then accepted by itself. An administrator's remedial action during suspected compromise may therefore leave an attacker-held session intact.

None of these is a pre-authentication compromise. The advisory frames the actor as someone who knows the user's current password or who controls a browser in which that user is signed in. The value of the bug to an attacker is persistence: it preserves access the identity provider believes it has withdrawn.

## Affected systems

- ZITADEL deployments exposing the hosted **Login V2** UI.
- Applications authenticating through Login V2 over **OIDC**, **SAML**, or **device authorization** flows that rely on a required password change or on the password expiry policy as an enforcement boundary.
- Deployments where sessions can be established with password plus U2F, given the failure to invalidate U2F state after an administrator-set password.

Affected and fixed version numbers are **not stated in the available material** — the advisory text is truncated before any version table. No specific release can be named here without inventing it.

## Mitigation

**Obtain the fixed release.** The context does not identify which ZITADEL version contains the fix. Consult the full OSV/DHI record and ZITADEL's release notes directly, and treat any Login V2 deployment depending on required-change or expiry enforcement as exposed until the fixed build is confirmed in place.

**No vendor workaround is documented** in the supplied text. The exploit primitive is session survival, so the controls that matter in the interim are those that shorten or revoke sessions:

- Invalidate a user's sessions at the moment an administrator sets a new password.
- Reduce session lifetime so an expired credential cannot be paired with a long-lived session.
- Where the relying application is able, refuse to authorise users carrying a pending credential-change flag at the application layer rather than trusting the identity provider flow alone.

## Detection

The behaviour leaves a recognisable trail: authentication events that complete for a user who carries a pending password-change flag or whose password is past the expiry maximum, particularly when the transaction is satisfied by a pre-existing session instead of a fresh credential submission. High-value patterns include a login completing shortly after a required-change page was abandoned, repeated authentications for an account beyond the expiry maximum, and any successful authentication from a session created before an administrator-set password event. Correlating administrator password-set events against later authentications from older sessions is the most direct way to surface the forced-reset case.

## Known exploitation

Nothing in the supplied context reports in-the-wild exploitation, public proof-of-concept code, or inclusion in any exploited-vulnerability catalogue. Whether the issue has been exploited is unknown from this material.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=zitadel-login-v2-let-sessions-skip-required-password-changes-dhi-f3642c)

#ZITADEL #authentication_bypass #password_policy #session_management #identity_and_access_management #security_advisory