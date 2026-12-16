# Form.io 2FA Bypass via Password Reset JWT Token Reuse

![Form.io 2FA Bypass via Password Reset JWT Token Reuse](form-io-2fa-bypass-via-password-reset-jwt-token-reuse-18bf07.png)

## Executive Summary

A proof-of-concept repository circulating on exploit-tracking channels describes a multi-step authentication flaw against the hosted Form.io service at `formio.form.io` and `api.form.io`. The chain abuses the way Form.io issues and validates JSON Web Tokens: a token issued for the forgot-password flow is accepted as a general session token, and that same token is sufficient to disable two-factor authentication through `/2fa/turn-off` without supplying any second-factor material. After the turn-off call succeeds, the attacker logs in with the password alone, leaving the account in a permanently weakened authentication posture.

No CVE identifier, CVSS vector, vendor advisory, or affected-version range appears in the supplied context. The source's own risk scoring lists `technical=0/100` and `severity=informational` because no vulnerability record is linked. That score reflects missing documentation rather than a judgment that the behavior is benign; the underlying design weakness — accepting a reset token as a session token and letting that token alone disable 2FA — is genuine. Whether it is reachable against arbitrary targets depends on how reset tokens are exposed, which the provided context does not address.

## What the Flaw Actually Does

Form.io carries authenticated requests with an `x-jwt-token` header. The proof of concept shows that a JWT produced by the forgot-password endpoint passes the same session-validation checks as a normal login token. The token alone grants:

- Full session authority when presented against `/current`, returning the account profile as if the holder were the legitimate authenticated user.
- The ability to invoke `/2fa/turn-off` and remove the enrolled factor without supplying a TOTP code, recovery code, or recent re-authentication.

The end state is an account that can subsequently be authenticated with the password alone. The downgrade persists after the reset flow completes.

## Affected Systems

- **Product:** Form.io, the hosted form-builder and form-processing service.
- **Endpoints referenced in the source:** `formio.form.io`, `api.form.io`, the `/current` user endpoint, and the `/2fa/turn-off` management endpoint.
- **Header used by the exploit:** `x-jwt-token`.
- **Affected versions:** unknown. The supplied context contains no version range, no release tags, and no vendor advisory. Statements about whether the self-hosted or open-source Form.io server shares the same JWT handling cannot be made from this source.
- **CVE:** none provided in the context.

## Root Cause

The described behavior points to two compounding weaknesses in Form.io's authentication layer:

1. **Inadequate JWT purpose scoping.** A token minted for one authorization purpose (resetting a password) is not rejected by endpoints that expect a general session token. There is no effective separation between reset-token and session-token audiences.
2. **Missing second-factor proof on the 2FA lifecycle endpoint.** `/2fa/turn-off` removes the enrolled factor on the strength of whatever credential is presented at the session layer, without requiring proof of possession of the factor being removed.

Together, these defects turn a low-privilege reset artifact into a complete account takeover primitive.

## Attack Chain as Published

The repository ships a single shell script `poc.sh` plus a `README.md` and an evidence directory of four captured responses. The script accepts `EMAIL`, `PASSWORD`, and `RESET_JWT` as environment variables, with hardcoded defaults for a specific target account. The chain runs as follows:

1. Attempt a standard password login to confirm that 2FA is enforced.
2. The operator is instructed to obtain a password-reset JWT through the forgot-password flow and set `RESET_JWT`.
3. Call `/current` with header `x-jwt-token: <reset JWT>` — the response demonstrates that the reset token is treated as a fully privileged session.
4. Call `/2fa/turn-off` with the same header — no TOTP or recovery code is provided, and the response indicates 2FA has been disabled.
5. Attempt a password-only login — the script's final response (described in the source as a "final login lockout message") is captured as evidence that the account is now reachable without the second factor.

The PoC's most important limitation: the script does not demonstrate how the reset token is acquired in real-world conditions. It assumes the operator can obtain it. Token acquisition is the decisive dependency for real-world exploitability.

## Mitigation

No vendor patch information is present in the supplied context. The mitigations below are derived from the behavior the PoC demonstrates; they describe what a remediation would have to enforce rather than a confirmed fix.

**Vendor-side:**

1. Enforce JWT purpose separation. Reset-minted tokens must carry a distinct claim or scope and must be rejected by session-validating endpoints such as `/current`. A reset token presented as a session token should fail closed.
2. Gate the 2FA lifecycle endpoints behind a proof of possession of the enrolled factor or a fresh re-authentication. `/2fa/turn-off` should require a valid TOTP code, a recovery code, or a recently issued session token before removing the factor.
3. Audit every place where a `RESET_JWT`-class token is currently accepted and tighten the audience.

**Operator-side, applicable today:**

4. Treat password-reset tokens as secrets. In self-hosted deployments, ensure reset tokens are not logged, not placed in URLs that travel through `Referer` headers, and not exposed to third-party analytics or error-reporting scripts.
5. Monitor `/2fa/turn-off` calls and correlate them with forgot-password events on the same account. A reset followed immediately by a 2FA turn-off for the same user is a high-signal detection pattern.
6. Where the deployment allows it, place an identity provider with phishing-resistant MFA in front of the application so the application's own JWT logic is not the sole gate.
7. For accounts that may have been targeted, verify whether 2FA is still enabled and whether recovery codes were regenerated unexpectedly.

## Gaps in the Available Intelligence

- No CVE, no CVSS vector, no vendor advisory, no affected-version range, no patch version.
- No confirmation of whether self-hosted Form.io server shares the flaw.
- No information on reset-token lifetime, single-use enforcement, IP or user-agent binding, or transport.
- No evidence of in-the-wild exploitation.
- The PoC's hardcoded defaults target a specific account; whether the vendor was informed is not stated in the source.

## References

- Form.io 2FA Bypass via Password Reset JWT Exploit — https://sploitus.com/exploit?id=5841BDD3-7E9B-58ED-9220-60FA78066E23&utm_source=rss&utm_medium=rss

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=form-io-2fa-bypass-via-password-reset-jwt-token-reuse-18bf07)

#Form.io #JWT #two_factor_authentication #authentication_bypass #password_reset #account_security