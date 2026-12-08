# Vishing Relay Pages and Stolen Sessions: How Attackers Reach Microsoft 365 Data Without Breaking MFA

![Vishing Relay Pages and Stolen Sessions: How Attackers Reach Microsoft 365 Data Without Breaking MFA](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Bypass-MFA-Through-Phone-Scams-to-Access-Microsoft-365-OneDrive-and-SharePoint-Data.webp)

## The short version

Multifactor authentication is doing its job in these campaigns — and still losing. Researchers at Palo Alto Networks' Unit 42 describe two activity clusters, Vortex and Cinder, identified in September 2026, in which attackers did not crack, disable or weaken MFA. They simply gave employees a fraudulent portal to sign in on, watched the victim complete a genuine authentication flow, and took the authenticated session that came out the other side.

The result was unauthorized collection of Microsoft 365 mailbox data and OneDrive and SharePoint files, followed by extortion sent from the victim's own account over email and Microsoft Teams.

## What a vishing relay page actually does

The entry point is a phone call. The caller claims to be internal IT support, says an account setting needs attention, and walks the employee to a sign-in page built to resemble the target company's portal. The page is not a copy of the login form — it is a relay. The victim's keystrokes, the phishing-resistant ceremony if any, and the MFA prompt are forwarded to the real Microsoft login service in real time. The attacker harvests the authentication response and the session that the real service issues.

That distinction matters. Adversary-in-the-middle phishing succeeds precisely because the victim does everything correctly. The MFA prompt that the employee approves is real, the notification is real, the login is real. What is real is also, briefly, the attacker's.

Vortex targeted employees on both corporate computers and personal phones, which broadens the exposure well beyond managed endpoints and company VPN access.

## Two clusters, two persistence mechanisms

### Vortex: enroll a second device

Within minutes of a successful sign-in, Vortex operators enrolled an unauthorized MFA device. Unit 42 observed a device named Pixel 10a reused across multiple compromised accounts — an identifier that is unremarkable on its own but becomes a meaningful lead when the same one shows up on unrelated identities. The enrollment gave the operators a durable path into the account after the original sign-in was gone.

Scripts were then used to pull Microsoft 365 mailbox data and OneDrive and SharePoint files.

### Cinder: keep the session alive

Cinder took a different route. It reused a persistent "keep me signed in" session token without triggering another Duo MFA prompt, then queried Microsoft Graph — the interface for accessing Microsoft cloud services — to collect SharePoint and OneDrive files. The operational implication is uncomfortable: revoking the MFA method alone may not close the door, because a valid token can simply be replayed without a second challenge.

Cinder later used a compromised account to send extortion messages by email and Teams, which also gave the operators a credible pretext to contact other employees — the compromised identity becomes the next lure.

## The Helix extension: a second, separate risk

In a related investigation, Unit 42 identified malware distributed as a browser extension masquerading as Google Chrome. The extension was not listed in the Chrome Web Store, and Unit 42 found no evidence that other Com-affiliated groups used it — a useful caveat, since it means the extension is not currently described as a widespread ecosystem tool.

Two versions were identified, 1.6.111 and 1.6.112, both communicating with the same remote server. Reported capabilities include logging keystrokes, stealing authentication cookies, reading clipboard contents and capturing screenshots. All four are directly relevant to the vishing scenario: a victim who is asked to "install something" during a call may be handing over a far better credential-harvesting tool than a fake login page.

The context does not establish that the extension was used in the Vortex or Cinder compromises, so it should be treated as a parallel risk rather than a confirmed link.

## Why MFA was never the weak link

Nothing in the research points to a cryptographic defect. No Microsoft 365, OneDrive, SharePoint, Duo, Edge or Chrome product version is implicated, and no vendor advisory or patch is tied to these campaigns. The exploitation path is entirely human-mediated: the attacker needs someone to answer a call and follow the instructions. The attack succeeds when the employee authenticates through the attacker-controlled relay.

So the defensive priority is not a stronger prompt. It is breaking the chain between the victim's authentication event and the attacker's use of the session.

## What to look for

Timing is more useful than any single alert. The pattern worth hunting is: an unusual sign-in, then a newly registered authentication method, then heavy Microsoft Graph activity, then bursts of file downloads. Each element is common; the sequence is not.

A phone model or software identifier appearing on an account means little by itself. The reuse of the Pixel 10a identifier across several compromised accounts is a stronger investigative lead than the device name itself.

Audit logs worth reviewing include new MFA methods and authentication-method registrations, session creation, token reuse and high-volume file access. Extension inventory matters too: if an employee recalls being asked to install software during a call, the browser profile and endpoint deserve examination rather than assumption.

## The broader pattern

Earlier reporting on Microsoft 365 session theft makes the same point — a successful MFA prompt does not mean the person who approved it is the only one who can use the resulting session. The Vortex and Cinder clusters are that lesson made concrete, in healthcare, pharmaceutical and other medical organisations and beyond.

What makes these campaigns notable is not a new exploit but a well-executed abuse of a trust assumption: that a portal reached through a phone call, an internal-IT voice, and a familiar MFA prompt is a portal the employee can rely on. It isn't. The authentication was genuine; the destination was not.


#Microsoft365 #MultiFactorAuthentication #VoicePhishing #SessionHijacking #MicrosoftGraph #CyberSecurity