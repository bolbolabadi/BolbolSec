# Gmail Will End Third-Party “Send as”, Gmailify and Web POP Support in January 2027

![Gmail Will End Third-Party “Send as”, Gmailify and Web POP Support in January 2027](gmail-will-end-third-party-send-as-gmailify-and-web-pop-support--6af140.png)

## What changes in January 2027

Google is retiring three Gmail capabilities that integrate Google accounts with non-Google mailboxes:

- **“Send as”** — replying from Gmail using a third-party address such as an Outlook, Yahoo or custom-domain identity.
- **Gmailify** — applying Gmail's spam filtering, categorization and inbox features to a non-Google account.
- **Web-based POP retrieval** — pulling mail from a third-party mailbox directly into the Gmail web interface.

According to Google's support documentation, the change takes effect **from January 2027**. Notification was issued in **2026 Q3**, and **Q3 and Q4 of 2026** serve as a transition period during which existing configurations continue to function. New configurations, however, may already be restricted. Gmailify and web-based POP retrieval reportedly stopped accepting new users after **Q1 2026**, with Google citing a maintenance burden disproportionate to usage.

## Who is actually affected

The affected workflow is specific: treating Gmail as a unified inbox and sending replies under a non-Gmail identity. In practice, the user selects the third-party address in the Gmail web or mobile interface, and the outgoing message carries that address. Once the capability is removed, replies sent from Gmail fall back to the user's **@gmail.com** address.

That shift matters for more than a label. The sending identity drives reply routing, the sender name and signature recipients see, which filtering and auto-replies apply, and whether downstream systems treat the message as originating from the expected domain. A reply that quietly arrives from a different address can also prompt recipients to reply to the wrong target or trigger mail-flow rules that key on the original domain.

Developers deserve particular attention here. A common pattern is to use **Cloudflare Email Routing** to forward mail for a custom domain into Gmail. Because Cloudflare Email Routing is a forwarding layer and not a mailbox provider, it offers no IMAP login, and Gmail therefore treats the forwarded custom-domain address as a third-party address. Forwarded mail keeps arriving, but the reply identity disappears.

## What is not affected

The following remain in place, per the same documentation:

- Receiving messages that are forwarded into Gmail, including via Cloudflare Email Routing
- Retrieving Gmail mail through IMAP or POP in a desktop or third-party client
- Gmail's own addresses
- Google-hosted aliases in Workspace

The Gmail mobile app is also described as still able to add non-Google accounts over **IMAP** for receiving mail. This preserves inbox access, but it does not restore the affected “Send as” sending path, and it offers no help to Cloudflare Email Routing users, since that service exposes no login-capable mailbox to add.

## Why this is not a security issue

Nothing in this change involves an authentication bypass, credential exposure, malicious code, or an attacker-controlled path. There is no associated vulnerability record and no threat activity. The consequence is a loss of functionality and a migration requirement — a policy decision, not an incident.

That said, “informational” should not be read as “ignore it.” Two operational failure modes are worth planning around. First, teams that never audited their Gmail identities may keep sending replies from the wrong address for some time after the cutoff, creating deliverability and reputational problems that surface only when someone notices a misrouted reply. Second, workflows that depend on the custom domain for automated replies, ticket confirmations or support macros will keep producing mail from an address some systems do not accept.

## Migration shape

The migration is less a technical project than an inventory project. The first step is enumerating every “Send as” entry in Gmail — across personal accounts, Workspace tenants and shared mailboxes — and recording which are third-party. The second is deciding, per domain, whether the custom domain is only a receiving front end (forwarding suffices) or whether it must be the literal sending address (a dedicated mail provider with IMAP and matching sender identity is required). The third is testing representative flows in both the Gmail web interface and the mobile app before the January 2027 cutoff, since those surfaces are where third-party “Send as” was offered in the first place.

Google's referenced support documents (`#17101213` and `#16604719`) should be treated as the authoritative source for transitional exceptions, and the available summary does not spell out version-level applicability or specific edge cases.

## Bottom line

Gmail is narrowing its scope to Google-managed identity. For most users this is a non-event. For the developers, small teams and administrators who built a single-inbox workflow around a custom domain, it is a dated architectural change with a 2027 January deadline — and the mail continues to arrive either way.


#Gmail #EmailRouting #SendAs #Deprecation #EmailSecurity #GoogleWorkspace