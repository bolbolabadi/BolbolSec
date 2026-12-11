# Remus Stealer Extension Can Read Gmail Without Exporting Google Passwords

![Remus Stealer Extension Can Read Gmail Without Exporting Google Passwords](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Use-Hidden-Chrome-Extension-to-Read-Gmail-Messages-Without-Stealing-Passwords.webp)

## Executive summary

The threat attributed to Remus Stealer is not a Gmail zero-day or a known vulnerability in Google Chrome. It is a session-riding operation: on an infected Windows computer, the malware installs an unpacked Chrome extension disguised as Google Sheets, and that extension makes requests through Gmail sessions already authenticated in the browser.

Researchers observed the extension checking for unread messages approximately once per minute and sending the sender, subject, body, and recipient address to an attacker-controlled server. The victim does not need to open an individual message for it to be collected. This can expose private correspondence, password-reset links, one-time sign-in codes, and verification messages sent to the inbox.

The extension was not present in every Remus build examined, so infection with Remus Stealer does not automatically establish that Gmail interception was installed. The reported extension identifies itself as Google Sheets, version 0.5.4, despite having no working spreadsheet interface.

Revoking the active Google session can stop the extension from collecting new mail, but it cannot retrieve messages already copied or remove the malicious code. Account recovery and endpoint remediation are therefore separate, equally necessary parts of the response.

## How the operation works

The malicious extension is loaded from local files rather than installed through the normal Chrome Web Store process. In the analyzed configuration, Chrome displayed it as an unpacked extension and Developer Mode was enabled.

While Chrome was running and Gmail remained signed in, the extension checked unread mail roughly once per minute. Its configuration supported as many as ten account slots, although researchers did not establish that ten accounts had been compromised. The observed exfiltrated fields were:

- Sender address
- Message subject
- Message body
- Recipient address

Researchers did not observe the extension sending attachments.

This behavior differs from conventional cookie theft. Instead of exporting and replaying a session cookie elsewhere, the extension operates inside the victim’s authenticated Chrome profile. Google’s password does not need to be exported for the extension to use that active session.

The same distinction limits the value of a password reset by itself. Rotating the Google password does not remove the extension, and signing in again on an infected computer could restore the session through which the extension operates.

## What is actually exposed

The primary risk is unauthorized reading of unread Gmail messages. Attackers do not need to wait for a victim to open a conversation; collection occurs in the background while the authenticated browser session remains available.

The most consequential messages are often not traditional correspondence. An inbox may contain:

- Password-reset links
- One-time verification codes
- Account-recovery notifications
- Security alerts
- Sensitive business or personal communications

The extension does not defeat two-step verification at the sign-in stage. It can, however, capture a code or recovery link after it arrives in Gmail, allowing an attacker to continue an account-takeover workflow that depends on email-delivered authentication material.

The scope depends on the affected Chrome profile and its active Gmail sessions. A Gmail account not signed in in the infected profile was not shown to be accessible through this mechanism. Likewise, the presence of the module in Remus Stealer is conditional: Gen Threat Labs found that the Gmail interception component was absent from some examined builds.

## Why the extension is not a Google Sheets application

The extension presents itself as Google Sheets and claims to provide offline document editing. Its stated version is 0.5.4. Researchers found no corresponding spreadsheet interface.

That discrepancy is a useful detection characteristic. An unpacked extension labeled Google Sheets may be legitimate in some managed environments, but it warrants validation when it appears unexpectedly, particularly when Developer Mode is enabled and the extension has no expected spreadsheet functionality.

The extension’s presence is not the same as proof that every configured account slot was accessed. It does, however, indicate that the browser profile was modified to support an operation capable of monitoring authenticated inboxes.

## Session revocation versus endpoint cleanup

Researchers found no evidence that the extension continued collecting new messages after the active Google session was revoked. They also found no evidence that it bypassed session revocation or exploited an unknown Gmail flaw.

Even so, account recovery alone leaves two unresolved problems:

1. **Previously collected data remains exposed.** Revoking a session cannot retract a message body, subject, sender address, or recipient address already copied to an attacker-controlled server.
2. **The malicious extension remains on the endpoint.** If it survives the cleanup process, a later Gmail sign-in on that computer may expose the restored session again.

This is why containment and forensic preservation matter. Relevant extension files, Chrome profile settings, and logs can help determine what was installed, whether it remains active, and which accounts were exposed.

## Threat context and limitations

The available reporting does not identify a CVE, a vulnerable Gmail version, or a vulnerable Chrome version. It also does not specify which numbered Remus Stealer releases contain the optional Gmail module.

The observed attack chain requires several conditions:

- The computer is infected with Remus Stealer.
- The sampled build includes the Gmail interception module.
- The malicious extension has been installed in the Chrome profile.
- Gmail is signed in within that profile.
- Chrome and the extension remain operational.

These dependencies make the threat serious for confirmed infections without supporting claims of a broad Gmail zero-day. Exposure is also greatest where one inbox serves as the recovery channel for multiple services, because a captured reset link or verification code can create follow-on account risk beyond Google.

## Detection and response considerations

A response should distinguish three separate questions: whether the endpoint is infected, whether the browser profile contains the extension, and whether cloud accounts require recovery.

For a suspected or confirmed case, preserving the malicious extension and related profile artifacts before destructive cleanup can improve the investigation. A trusted device should be used for account recovery so that credentials and restored sessions are not exposed to the compromised browser.

Cloud-side review should extend beyond recent sign-ins. Gmail forwarding rules, filters, delegated access, connected applications, recovery addresses, and security notifications can reveal unauthorized persistence or secondary access. Other accounts that receive reset links or verification codes through the same inbox also require review because the captured Gmail material may have enabled activity beyond the original Google account.

Preventive controls are equally important. Unexpected unpacked Chrome extensions and Developer Mode changes merit investigation, particularly on systems that have executed untrusted Windows software. Stronger authentication methods and recovery channels that do not rely exclusively on email can also reduce the practical value of an inbox compromise.


#RemusStealer #GmailSecurity #ChromeExtensions #Infostealer #SessionHijacking #MalwareAnalysis