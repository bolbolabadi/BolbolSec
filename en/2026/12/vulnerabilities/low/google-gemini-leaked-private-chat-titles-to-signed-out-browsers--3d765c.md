# Google Gemini Leaked Private Chat Titles to Signed-Out Browsers Through a Notification Feed Flaw

![Google Gemini Leaked Private Chat Titles to Signed-Out Browsers Through a Notification Feed Flaw](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/dcf72845-02b8-48b1-2a87-6b367e52da00/public)

A privacy defect in the Google Gemini web application allowed the titles of users' private conversations to reach web browsers that had no signed-in account, with no action required from the person whose chat was exposed. Google marked the flaw fixed on November 19, 2026, and the researcher who reported it, Paul Koeck, published his account on December 19, 2026.

The case is unusual in how little it resembles a conventional data breach. Nothing was injected, no victim was phished, and no conversation content was disclosed. Instead, a notification channel that Gemini depends on for ordinary user-interface updates had been told, in effect, that its per-user messages were not private — and the authorization layer believed it.

## Affected systems

- **Product:** the Google Gemini web app, specifically its live task/status notification feed.
- **Underlying component:** Punctual, an internal Google service that pushes task status changes to the browser so the interface can show progress without a page refresh.
- **Affected versions:** not stated in the disclosure. Nothing in the available reporting indicates whether the behaviour was confined to a particular rollout, region or release channel.
- **Affected population and exposure window:** both undisclosed. The material does not establish how many accounts were affected, how long the feed behaved this way, or when the misconfiguration was introduced.
- **Identifiers:** no CVE ID, no CVSS vector, no CWE mapping and no publicly available vendor technical advisory appear in the source material. Tracking anchors are limited to the fix date, the disclosure date and the reward payout.
- **Explicitly distinct from:** a previously reported Gemini API key exposure, which concerned access to files and cached data through the developer API. This finding sits in the web app's notification path and did not grant access to conversations themselves.

## Root cause: a privacy label the producing application set for itself

Gemini routes task-progress updates through Punctual. Punctual did implement a working access check — but it applied only to records flagged as private. Gemini had classified its per-user task notifications as public, so the check had nothing to act on, and the title-bearing updates flowed onto a feed reachable without authentication.

The detail that makes this instructive is what the payload did and did not contain. An account identifier was present and was used to route each update to the correct subscriber. It played no role in deciding who was entitled to receive that update. Routing identity and authorization identity were treated as the same thing, when in practice the first is a delivery mechanism and the second is a security decision.

The classification step is where the failure originated. Punctual's enforcement behaved as designed; the security-relevant judgement was made one layer up, by the application that produced the records, and it was self-attested.

## What travelled on the feed

According to the disclosure, individual updates could carry:

- the conversation title Gemini generated from the user's prompt;
- a stable identifier that allowed several titles to be linked to the same account without revealing a name;
- conversation and turn identifiers;
- task status and timing information.

Titles alone are fragments. Linked by a persistent identifier, they become a sequence — and sequences support inference. Koeck illustrated the point with deliberately fictional examples involving train travel, salary and a notice period, showing how a run of separate titles could suggest that an unnamed person was weighing a job change. Those examples were demonstrations, not real user chats.

Two scope limits are worth keeping in view. Only conversations that produced a title-bearing update on the affected feed could appear at all, and a single conversation could generate more than one update, so the number of notifications does not map one-to-one onto the number of exposed conversations.

## Exploitability and threat activity

Reaching the feed required no credentials, no tooling beyond a browser, and no cooperation from the victim. In terms of ease, the barrier was close to zero; in terms of depth, the ceiling was low, because conversation bodies, prompts and model responses were never in the payload.

The post-fix retest is the most operationally interesting artifact in the disclosure. Nine days after Google marked the issue fixed, Koeck found that the notification subscription still opened while signed out — but delivered no conversation updates. That indicates remediation at the data-supply layer rather than a lockdown of the channel itself, and it means the endpoint's reachability is not a reliable indicator of whether the underlying problem was addressed.

Nothing in the material indicates exploitation in the wild. The disclosure does not say whether anyone other than the researcher collected titles, does not quantify exposed accounts, and reports no telemetry, no affected-user notification and no introduction timeline. Absence of reported exploitation here is an absence of reporting, which is a different thing.

The residual risk is inference rather than compromise. There was no credential theft, no access to chat content and no path into a victim's account. What persists is the stable correlator: anyone who retained data during the exposure window holds a key for linking fragments historically.

## Timeline

| Date | Event |
| --- | --- |
| September 7, 2026 | Koeck reports the issue |
| September 10, 2026 | Google accepts the report |
| November 19, 2026 | Google marks the issue fixed |
| Late November 2026 | Signed-out retest returns no conversation updates, nine days after the fix |
| December 3, 2026 | Google's Vulnerability Reward Program confirms a $31,337 reward |
| December 19, 2026 | Koeck publishes his disclosure |

Google paid more than $17 million in vulnerability rewards across its programs in 2025, according to earlier Cyber Security News reporting.

## Mitigation

Remediation was entirely server-side, and Google has not described what it changed — not in Gemini's classification of notifications, not in Punctual's access enforcement, and not in how account identifiers are validated before delivery. No interim customer workaround appears in the source material, and there is no client-side patch to apply; for end users of the Gemini web app, the practical position is that nothing was required of them and nothing was available to them.

For the engineering teams that operate comparable systems, the transferable control is straightforward in principle and easy to get wrong in practice: a notification payload should carry the same access decision as the record it describes. A privacy classification set by the producing application should not be able to override enforcement at the delivery layer, and the identifier used to route a message should also be the identifier checked for entitlement to it.

Three practices follow from the mechanism, offered as general engineering guidance rather than as published vendor remedies:

1. Derive the privacy classification of notification records at the shared bus, or from the source record's access control, rather than trusting the application that emits them.
2. Keep routing keys and authorization checks separate, so that holding a valid account identifier confers no delivery entitlement on its own.
3. Strip or replace stable cross-event identifiers on any externally reachable feed, since persistent correlators convert low-sensitivity fragments into trackable profiles.

## A verification lesson worth adopting

One testing observation from the disclosure applies well beyond Gemini. Observing an empty feed from an unauthorized browser proves only that the unauthorized client received nothing during that specific test; it does not prove that the legitimate owner still received the update. A regression test that asserts both conditions — unauthorized subscriber gets nothing, authorized subscriber still gets the expected message — is the only version that actually validates the fix.

On the detection side, the material supplies no indicators of compromise, log signature or detection rule, and there is no indication that delivery logs for the affected feed were retained in a form customers could query. The realistic defensive signal is narrower: anomalous unauthenticated subscription or connection activity against a notification endpoint, and server-side records of title-bearing payloads delivered to sessions with no authenticated user context.

## Caveats

Two boundaries should not be crossed. First, with no CVE, no CVSS score and no vendor technical advisory in the available record, this issue cannot be meaningfully ranked against formally scored vulnerabilities. Second, the source is a single secondary news report summarising a researcher's disclosure; the underlying write-up, Google's own statement and any incident telemetry were not available. Affected population size, exposure duration and whether harvested data exists all remain unknown, and are better recorded as unknown than estimated.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=google-gemini-leaked-private-chat-titles-to-signed-out-browsers--3d765c)

#Google_Gemini #broken_access_control #privacy #AI_security #vulnerability_disclosure