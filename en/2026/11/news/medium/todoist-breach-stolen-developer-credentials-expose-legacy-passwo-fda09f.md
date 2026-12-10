# Todoist Breach: Stolen Developer Credentials Expose Legacy Password Hashes, API Tokens and Outlook Data

![Todoist Breach: Stolen Developer Credentials Expose Legacy Password Hashes, API Tokens and Outlook Data](todoist-breach-stolen-developer-credentials-expose-legacy-passwo-fda09f.png)

Todoist has disclosed a data breach in which intruders entered its live systems using a stolen developer credential, then pivoted through build infrastructure into cloud environments and production databases.

According to the company, the intrusion began between November 22 and November 23, 2026. The attackers used a stolen login tied to Todoist's version-control setup, altered build workflows across three code repositories to harvest fresh keys, and used one of those keys to change how staff authenticate to internal tools. That modification allowed a staff account takeover, which in turn granted access to Todoist's cloud systems and live databases. Todoist reports that intruders were able to read private source code during the window, but found no evidence that application code itself was altered.

## Legacy account records affect roughly 6% of users

The largest exposed group consists of around 6% of Todoist users. The stolen files for these accounts contain email details, password hashes, and signup dates.

Todoist stresses that the leaked records hold salted SHA-1 hashes rather than plaintext passwords. Salting raises the cost of bulk cracking and prevents a single cracked hash from being reused across many accounts, but SHA-1 remains comparatively weak against offline password guessing. Todoist moved away from this format for new passwords years ago, yet long-term users who never changed their credentials left the service holding their old hashes on file. Following the breach, the company says it has fully retired the salted SHA-1 system.

The practical exposure concentrates on accounts with weak, reused, or predictable passwords — particularly where the same password appears in other services, or where the associated email address is now known to an attacker.

## Three smaller cohorts with token and content exposure

Beyond the legacy records, the attackers reached three narrow slices of the user base:

- **About 0.003% of users** had Todoist API tokens and Slack link tokens stolen.
- **About 0.001% of users** had tasks, notes, or filenames scanned for embedded API keys or access tokens.
- **About 0.001% of users** had private email data accessed through the Todoist for Outlook add-in.

Stolen API and Slack link tokens create a distinct authentication risk: depending on each token's permissions and revocation status, an attacker may act as the legitimate holder against connected resources. The pattern of scanning task notes and filenames for secrets indicates that credentials parked in user content were hunted as well, extending the blast radius beyond Todoist into third-party services. Outlook add-in access exposes mailbox content, along with any credentials, links, or sensitive material reachable from that mail environment.

## Containment and open questions

Todoist states that the attack path has been blocked, that the salted SHA-1 password-hash system has been retired, and that direct email alerts will go to all impacted users. Those are meaningful steps, but the published notice as summarized here does not indicate whether every exposed API token, Slack link token, and harvested third-party key has been revoked or rotated. It also does not specify whether affected users were required to reset passwords, whether sessions were invalidated, whether two-factor authentication was enabled, or whether historical mailbox data received separate forensic review.

## Why this is a pipeline story, not an application bug

Nothing in the disclosure points to a flaw in the Todoist end-user application. There is no identified Todoist CVE, no affected product version, and no user-facing software patch attached to this event. The root cause sits upstream: compromised developer credentials, weaknesses in internal authentication and access control, and build-pipeline abuse that converted one stolen login into production access.

That distinction matters for how organizations read the incident. The lesson is not that a task-management client had a software defect, but that a single reusable version-control credential, exposed to workflows capable of rewriting how staff authenticate, could reach internal tooling, source code, cloud resources, and live databases without a single vulnerable product in the chain.

For affected individuals, the response centers on the exposed categories: change any reused or weak password, invalidate active sessions where possible, enable multifactor authentication, review Todoist API and Slack integrations for unexpected activity, revoke unfamiliar tokens, rotate secrets stored in task content, and check connected Outlook accounts for suspicious access. Todoist's original notice remains the authoritative source for the final notification list and any token-revocation or credential-reset instructions.


#Todoist #DataBreach #SHA1 #SupplyChainSecurity #APITokens #CI_CD_Security