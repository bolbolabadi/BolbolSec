# Remus Stealer 1.3.9 Adds a Mailbox-Viewing Feature: Persistent Gmail Access Claims Remain Unverified

![Remus Stealer 1.3.9 Adds a Mailbox-Viewing Feature: Persistent Gmail Access Claims Remain Unverified](https://gbhackers.com/wp-content/uploads/2026/11/557f24a2-4bc8-4aa5-b9fc-bbfcd1582339.jpg)

## Executive summary

A new announcement from the operators of Remus Stealer describes a mailbox-access workflow attached to the infostealer's service panel. Version 1.3.9 is advertised as supporting email-code interception without collecting browser cookie files, and it adds shareable mailbox links. Screenshots show a webmail-style viewer listing senders, subjects and timestamps, with search and individual message viewing. A "Mail" action sits beside each compromised-device record, which turns stolen credentials into something closer to a standing mailbox subscription.

The headline claim is that access survives password changes and session revocation. Nothing in the supplied material demonstrates that. There is no malware analysis, no network telemetry, no identified cookie, token, API or injection method, and no controlled test showing a message delivered after revocation appearing in the panel. Google itself documents that changing a password invalidates both access and refresh tokens for mail scopes, with limited exceptions.

The framing matters: this is not a Gmail flaw, not a Google Sheets technique, and not a zero-day. It is a commercialized post-exploitation capability sold by an infostealer operator, and its practical significance depends on whether reusable authorization is genuinely captured.

## What was actually advertised

The version 1.3.9 announcement makes three distinct commercial claims:

- **Email-code interception without cookie collection.** The operator says the software captures verification codes without harvesting browser cookie files. That distinction is thinner than it sounds, since cookies resident in browser memory are still cookies in the ordinary sense.
- **A mailbox viewer.** The panel exposes a webmail-style interface with senders, subjects, timestamps, search and message viewing, including individual messages. A Pinterest verification message was reportedly visible in the advertised interception interface.
- **Shareable mailbox links.** Mailbox access can apparently be handed off through a link rather than remaining in the operator's own session.

The feature is restricted to the Enterprise tier, which the main sales thread lists at $1,000 per month. The developer told Hudson Rock that the capability works through "browser-memory interaction" and that the software "executes and exits," meaning the local process does not need to stay resident.

## Why the mailbox viewer changes the risk calculus

A conventional infostealer monetizes a narrow slice of the inbox: one-time authentication codes for cryptocurrency exchanges, YouTube, workplace platforms and similar services. A full mailbox viewer converts that into broad mailbox compromise. If the claim holds, the exposed content includes:

- Password-reset and account-recovery links for other services
- Verification codes for cryptocurrency exchanges and financial platforms
- YouTube and consumer-service authentication messages
- Workplace, financial and personal correspondence
- Message metadata useful for reconnaissance, spearphishing and fraud

Recovery links are the particularly awkward problem. A link captured before the victim rotates credentials can often be redeemed afterward, which means a password change alone may not close the gap. The same applies to code interception: a code observed in the panel can be typed into a live login prompt within its validity window.

The developer also claimed the service avoids Google's anti-fraud checks, but offered no technical detail. Without request samples, browser artifacts or traces, that statement should be read as marketing rather than an established bypass.

## Persistence claims versus documented token behaviour

This is the point where the marketing and the documentation diverge.

The public accounts come from a person who commercially vouched for the service and who reported that mail stayed visible after a session reset, after browser closure, and after a Google password change. He also reported seeing codes from several services and messages dating from the initial injection. Asked whether Remus must rerun at startup, he leaned toward a single execution being enough, but was tentative.

What he did not supply: account settings, timing data, revocation records, or controlled reproduction. He is a commercially interested party.

On the other side, Google documents that changing a password invalidates both access and refresh tokens for mail scopes. The documented exceptions are Apps Script applications and OAuth-authenticated IMAP sessions, and the latter are bounded by access-token lifetime, typically around one hour. Google also lists exceptions to being signed out everywhere after a password change.

Nothing shows Remus using any of those exceptions. Equally, several explanations remain open for what the vouched-for observer saw:

- A separate account-access or mail-routing path that was never revoked
- Incomplete revocation, such as signing out of some sessions but not all
- A Remus component still running on the endpoint
- A panel displaying mail collected earlier rather than newly delivered mail
- An earlier synchronization or cached view
- Exaggerated or inaccurate claims, or a recovery procedure that was not actually complete

The distinction between "access after the process exits" and "access after full recovery" is the crux. The first is plausible: a remote component can request mail using reusable authorization for as long as the service accepts it. The second requires the authorization to survive revocation of every session and application access, and nothing in the context establishes that.

## A workable validation standard

The reporting proposes a test that would settle the question, and it is a reasonable one:

1. Use an authorized mailbox and an instrumented endpoint.
2. Perform the password change, session revocation and application-access revocation from a separate clean device.
3. Confirm that a newly delivered message appears in the Remus panel.

Without that, the persistence claim remains a vendor and customer assertion. A controlled test would also need to identify the actual access path, because the phrasing of the claim leaves room for several very different implementations.

## What is not established

The Google Sheets framing in the headline is not backed by technical detail in the material. Nothing demonstrates a technique involving a legitimate Google Sheets document, a malicious add-on, or any exploitation path through Sheets.

There is also no affected Gmail version to patch, since Gmail is a hosted service. No vulnerable Google Sheets version, browser version, operating-system version or authentication API is identified. The precise endpoint configurations on which version 1.3.9 operates are unknown; the reporting mentions browser-memory interaction and a signed-in browser session, but no browser, OS, account or privilege detail.

Initial exploitation still depends on the endpoint being compromised in the first place. The context does not describe a delivery vector, social-engineering technique, privilege requirements, or whether user interaction is needed, so no conclusion on infection rates is supportable.

## Why it still matters

Stolen authentication material enabling later access is an established threat category. What is notable here is packaging: a paid, supported panel feature that turns infostealer output into a monitored mailbox with search, history and shareable links.

If the capability is genuine, the economic incentive structure of infostealer operations changes. Operators gain recurring value from each compromised browser session rather than a one-time credential dump, and the sale of shareable links suggests a resale and collaboration market on top of that.

The appropriate classification is therefore a credible but unverified infostealer service capability involving potentially persistent mailbox access. Not a Gmail zero-day. Not a Google Sheets vulnerability. Not a demonstrated bypass of Google's anti-fraud controls.


#RemusStealer #Infostealer #GmailSecurity #OAuthTokens #SessionHijacking #CyberThreatIntelligence