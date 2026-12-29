# Kingdee EAS: Two Unauthenticated Request Chains That End in Command Execution

![Kingdee EAS: Two Unauthenticated Request Chains That End in Command Execution](kingdee-eas-two-unauthenticated-request-chains-that-end-in-comma-bc4d82.png)

## Executive summary

A publicly released exploit toolkit for Kingdee EAS describes two independent routes to unauthenticated remote command execution. Both routes converge on the same weakness: the management console's patch upload handler, exposed at `POST /easadmin/uploadPatch` on port 10688, resolves the supplied `filename` relative to `EAS_HOME/admin/patch/patchlist/` without adequately preventing `../` sequences. An attacker who can reach that handler can therefore write a JSP file into the physical directory that backs a deployed web application, and the application server will execute it on request.

The traversal is only half of the story. The material documents two separate ways to reach the handler without credentials, and each produces a working chain. The longer chain uses four requests and issues a token for an arbitrary user; the shorter one uses two requests and no cookie whatsoever.

The only version the author states as verified is Kingdee EAS V8.6.0 基础版 (base edition) under default configuration and without patches. No CVE has been assigned, no vendor advisory or fixed build is cited, and the supplied material contains no telemetry indicating in-the-wild exploitation. The strength of the public code and the default-configuration target make opportunistic abuse of internet-facing instances the realistic near-term concern.

## How the chains work

### Chain 1 — the token route (four requests)

Implemented in `poc.py`, this route exploits unauthenticated token issuance on the portal. A request to `GET /easportal/toGuiRelogin.jsp` on port 6888 returns a 60-character login token for an arbitrary username, with `admin` as the PoC default. That token is submitted to the console's single sign-on endpoint, `GET /easadmin/ssoLogin`, which responds with HTTP 302 to `/webmonitor/main.action` and a valid console session cookie. The upload then proceeds with a legitimate-looking session, and the planted JSP is reached through the console's own `/easadmin` context.

The author flags a path subtlety worth recording: the token is issued from `/easportal` (backed by `cp_web.war`), whereas `/portal/toGuiRelogin.jsp` is not on the unauthenticated list and does not return a token.

### Chain 2 — the login-filter bypass (two requests)

Implemented in `eas_rce_poc_chain2.py`, this route is the lower-noise option and the more uncomfortable one. The console's login filter matches on a substring, so a request URI that contains the string `login` — for example `POST /easadmin/uploadPatch;login` sent without any cookie — reaches the upload handler as an unauthenticated request. The written JSP is then fetched anonymously from the EAS application server on port 6888, using a `cmd` query parameter to supply the command.

The default command in both scripts is `whoami`, but the parameter is arbitrary. Execution occurs in the security context of the management console process or the EAS application server process, depending on which drop location is used, which means a service account rather than a sandbox.

## The underlying defect

Three weaknesses are in play, and only one of them is the well-understood traversal:

1. **Filename path traversal in patch upload.** The `filename` parameter is written relative to `EAS_HOME/admin/patch/patchlist/` and is not constrained against directory escapes, allowing a file to land inside a deployed WAR directory.
2. **Unauthenticated token issuance.** The portal's `toGuiRelogin.jsp` entry point mints a login token for a caller-supplied username without prior authentication.
3. **Substring-based login filtering.** The console filter treats any URI containing `login` as login-related, which can be abused by appending it to an otherwise protected endpoint using path parameters.

Together they produce a full unauthenticated execution primitive against a default install, using only the Python 3.6+ standard library — no third-party dependencies, no credentials, no user interaction, and no prior foothold.

## Affected systems

- **Product:** Kingdee EAS (金蝶 EAS).
- **Verified version:** Kingdee EAS V8.6.0 基础版, unpatched, default configuration. The author explicitly states that other versions were not tested; applicability elsewhere is unknown from this material.
- **Exposed services:** the management console on port 10688 (upload and console SSO) and the EAS application server on port 6888 (portal and SSO web applications, JSP execution). Both ports are the PoC defaults and can be changed via `--console-port` and `--portal-port`.
- **Known drop locations:** `server/deploy/eas.ear/sso_web.war` (reached anonymously at `/eassso`), `server/deploy/portal.ear/portal.war/res` (reached at `/portal/res`), and `admin/console_web.ear/easadmin.war`. The last combination, paired with a filename containing `login` for anonymous access, is described in the source as inferred from the filter logic rather than separately tested.

## Detection opportunities (analyst-proposed)

The supplied material contains no vendor detection content, so the following hunts are derived from the documented mechanics and should be treated as analyst proposals rather than approved signatures:

- Console access logs on 10688 showing `POST /easadmin/uploadPatch` with `../` sequences in the `filename` parameter, or with `filename` values ending in `.jsp`.
- Request URIs where `login` is appended to a console endpoint, such as `/easadmin/uploadPatch;login`, particularly when no session cookie accompanies the request.
- A short sequence from one source: `GET /easportal/toGuiRelogin.jsp` followed closely by `GET /easadmin/ssoLogin`, especially where the resulting SSO session resolves to `admin` or another privileged account from an unexpected network location.
- Access-log entries for `.jsp` files under `/eassso/`, `/portal/res/` or `/easadmin/` that are not part of the shipped application, especially when a `cmd=` parameter is present.
- Filesystem monitoring of `EAS_HOME/admin/patch/patchlist/` and of the deployed WAR directories, with baselines captured from known-good installations. The PoC writes files with a `relogin_` prefix and a random suffix — a convenient indicator that is trivial to change.
- Unexpected child processes spawned by the Java service account.

Because the PoCs leave the dropped JSP on the target after execution and require manual removal, a successful test run is itself a durable artefact that file-integrity monitoring should surface.

## Mitigation

No vendor patch, fixed version or official workaround appears anywhere in the supplied context. The measures below follow from the described mechanism and should be confirmed against Kingdee guidance before being relied upon:

- **Reduce reachability.** The console on 10688 and the application server on 6888 are administrative and application surfaces that rarely need exposure to untrusted networks. Restricting them to management networks or VPN, and fronting the console with an authenticating reverse proxy, breaks both chains regardless of patch state.
- **Fix the upload handler.** Constrain `filename` so it cannot escape the intended patch directory, and reject path separators, `../` sequences and executable extensions in uploaded names.
- **Fix both authentication weaknesses.** The unauthenticated token issuance at `/easportal/toGuiRelogin.jsp` in `cp_web.war` and the console filter's substring matching are each independently sufficient to enable a chain; the traversal is only dangerous because these routes exist.
- **Remove execute-on-write semantics where possible.** If the deployment allows it, deny write access from the application server account to directories it also serves as JSP, so a traversal write cannot land somewhere executable.
- **Treat suspected compromise as persistence, not a single file.** Rotating credentials for the console and application service accounts, reviewing service-account command and process history, and auditing WAR directories for additional artefacts are all warranted, because the write primitive is not limited to one filename.

## What remains unconfirmed

No CVE identifier, no CVSS score or vector, no vendor advisory, no patch, no affected-version matrix beyond the single tested build, and no exploitation telemetry are present in the source. The author also notes that one drop-location combination was inferred rather than tested. Risk decisions should therefore rest on the demonstrated mechanism and on the exposure of the specific installation, not on any feed-level severity label attached to the item.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=kingdee-eas-two-unauthenticated-request-chains-that-end-in-comma-bc4d82)

#KingdeeEAS #path_traversal #unauthenticated_RCE #ERP_security #exploit_PoC