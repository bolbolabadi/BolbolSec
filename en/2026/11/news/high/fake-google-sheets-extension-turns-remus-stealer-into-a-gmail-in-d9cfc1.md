# Fake Google Sheets Extension Turns Remus Stealer into a Gmail Interceptor

![Fake Google Sheets Extension Turns Remus Stealer into a Gmail Interceptor](https://gbhackers.com/wp-content/uploads/2026/11/2e475b0c-6fb8-4181-b316-e872bffe1ce8.jpg)

## Executive summary

A malicious Chrome extension presented as Google Sheets is being used with Remus Stealer to intercept Gmail messages from an infected browser. According to Gen Threat Labs’ technical analysis, the extension relies on the victim’s existing authenticated browser session to query Gmail, retrieve message content, and send selected data to the attackers over HTTPS.

The campaign is significant because email often contains authentication codes, password-reset links, recovery information, and confidential business communications. However, the evidence supports a browser compromise rather than a flaw in Gmail itself. No independently verified Gmail vulnerability or demonstration of access persisting after comprehensive account recovery was identified.

## How the extension reaches Chrome

The Gmail-interception capability is delivered through Remus Stealer’s dynamic configuration rather than being permanently embedded in the core executable. Only some analyzed builds reportedly receive the module.

The command-and-control infrastructure provides encrypted configuration fragments using ChaCha20, with additional Base64 and XOR obfuscation on selected values. Once decoded, Remus maps a native DLL into its process. That DLL carries an unencrypted ZIP archive containing the malicious extension.

The installation process uses PowerShell to extract the archive into a temporary directory and then alters the victim’s Chrome profiles. It enumerates profiles, backs up their `Preferences` or `Secure Preferences` files, attempts to terminate Chrome, and registers the unpacked extension. It also enables Developer Mode and recalculates HMAC-SHA-256 integrity values, including `super_mac` where applicable.

This method bypasses the traditional command-line extension-loading route. The supplied analysis notes that Google removed the commonly abused `--load-extension` capability from official Chrome builds beginning with Chrome 137, making direct modification of browser-profile preferences a more relevant installation technique in the described chain.

## A Google Sheets look-alike with broad access

The extension impersonates Google Sheets and uses a description copied from Google Docs Offline. Its manifest requests access to all URLs along with `storage` and `alarms` permissions. A background service worker contains the interception logic.

Every minute, the worker queries Gmail’s Atom feed across account indexes zero through nine. These authenticated requests use the browser session already established for the victim. The extension can retrieve unread-message identifiers, senders, subjects, timestamps, and message snippets.

It then requests individual messages through Gmail’s attachment-view endpoint. After parsing raw MIME content, it extracts message headers and body text. Subjects, decoded message text, sender information, the victim’s address, and a campaign identifier are sent to the attackers through HTTPS POST requests.

Failed transmissions are placed into a retry queue with exponential backoff. Extension storage records messages that have already been transmitted, reducing duplicate collection.

The analyzed implementation records attachment filenames, but the available evidence does not show that it exfiltrates attachment names or file contents. That narrows the demonstrated collection scope, but it does not lessen the sensitivity of the email text, verification codes, and account-recovery messages that can be captured.

## What is established—and what is not

The central technical finding is not a Gmail zero-day. The extension acts through an authenticated session inside a Chrome profile that has already been modified to load it. That distinction changes the response: remediation must address both the malicious extension and the underlying browser or endpoint compromise.

The operators began promoting the feature on an underground forum on November 8, 2026. They reportedly claimed that mailbox access could continue after a password change and session revocation without stolen cookies. Hudson Rock documented those assertions, but the supplied intelligence contains no independently verified Gmail vulnerability or controlled test showing that access survives comprehensive account recovery.

Those persistence claims should therefore remain unverified. Logging out of Gmail, revoking active Google sessions, and changing credentials may make an installed extension less useful, but the available evidence does not show that these actions alone remove Remus Stealer or neutralize every persistence mechanism.

## Real-world impact

For an affected browser profile, the extension can expose sensitive correspondence while the user works normally in Gmail. The most consequential potential outcomes include:

- Theft of one-time verification codes, password-reset tokens, and authentication messages.
- Collection of confidential business communications and personal correspondence.
- Disclosure of security questions or account-recovery information.
- Collection across multiple Gmail accounts accessible through the compromised browser profile.
- Continued collection while the malicious extension retains a usable authenticated session.

The practical risk is therefore high when the extension has been successfully registered, even though no server-side Gmail vulnerability has been demonstrated. The source’s technical score of 0/100 reflects the absence of a linked vulnerability record, not the absence of operational impact.

## Affected products and scope

The supplied material does not identify a complete list of affected Remus Stealer versions, specific Chrome releases, or extension manifest versions. It also does not establish that every Chrome installation is vulnerable.

The relevant condition is successful modification of Chrome profile preferences and registration of the malicious unpacked extension. Remus Stealer is affected only in the analyzed builds that receive the dynamic module. Gmail is exposed through the authenticated browser session; it is not shown to contain a product vulnerability.

## Detection and response considerations

The visible indicator described in the analysis is an unexpected Google Sheets look-alike in Chrome’s extension interface. Detection should also cover Developer Mode activation, unauthorized extension registrations, and changes to `Preferences` or `Secure Preferences` files.

Because the extension is unpacked, organization-wide managed Chrome policies may provide stronger prevention than user-level review alone. Enterprise administrators can use browser-management logs to identify extension installation, Developer Mode changes, and profile modifications associated with the infection chain.

Cleanup must extend beyond deleting the extension. If Remus Stealer or its persistence components remain on the endpoint, reinstalling or restoring browser preferences can return the system to a compromised state. Known-good browser configurations and endpoint reimaging may be necessary when unauthorized changes cannot be confidently reversed and validated.

## Expert insight

This campaign illustrates why authenticated browser sessions are a high-value target. An attacker does not need to defeat Gmail’s server-side authentication when malware can operate inside a browser that already holds a valid session. The extension’s one-minute polling cycle, multi-account indexing, MIME parsing, retry queue, and duplicate tracking show a collection system designed for sustained operation rather than a one-time scrape.

At the same time, separating technical evidence from promotional claims is essential. The reported persistence behavior may sound alarming, but it has not been independently demonstrated in the supplied context. The proven risk is local profile tampering followed by session reuse—an endpoint-compromise problem with substantial account-takeover and confidentiality implications.


#RemusStealer #GoogleChrome #MaliciousExtensions #GmailSecurity #BrowserHijacking #CredentialTheft