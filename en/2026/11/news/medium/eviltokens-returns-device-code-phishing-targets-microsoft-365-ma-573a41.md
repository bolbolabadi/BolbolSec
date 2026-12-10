# EvilTokens Returns: Device-Code Phishing Targets Microsoft 365 Mailboxes After Takedown

![EvilTokens Returns: Device-Code Phishing Targets Microsoft 365 Mailboxes After Takedown](https://gbhackers.com/wp-content/uploads/2026/11/e4938b0f-d1ae-4f95-8f0d-46e745765a3e.jpg)

# EvilTokens Returns: Device-Code Phishing Targets Microsoft 365 Mailboxes After Takedown

A phishing operation associated with the EvilTokens kit has returned with new infrastructure capable of targeting Microsoft 365 mailboxes. The resurgence follows Microsoft’s September 22 disruption of the original service and demonstrates how a disrupted platform can reappear through migration, compromised websites, and changing delivery infrastructure.

## Why the renewed campaign matters

The activity is not a software vulnerability. Microsoft 365, Entra ID, OAuth, and the device authorization grant are not described as inherently defective. Instead, attackers are combining a legitimate sign-in workflow with convincing workplace-themed lures and an authorization step that users may mistake for an ordinary Microsoft login.

Microsoft reportedly says the kit compromised more than 12,000 inboxes across over 10,000 organizations. The supplied source also indicates that new device-code phishing hosts continued appearing after the September 22 takedown, with activity observed into mid-November.

For a compromised organization, the consequences can extend beyond initial mailbox entry. Stolen access and refresh tokens may provide continuing access to email, messages, attachments, contact relationships, and mailbox data. The kit’s reported AI-assisted mailbox-analysis capability can also identify business email compromise targets and help draft fraudulent correspondence.

## How the device-code attack works

The EvilTokens kit uses the OAuth device authorization grant as part of a credential-free account takeover chain:

1. A victim opens a themed lure page, such as an Adobe Acrobat Sign, construction bid, invoice, purchase order, or OneDrive “Shared Document” page.
2. The lure calls `/api/device/start` to initiate a Microsoft device authorization request.
3. The service returns a code that remains valid for roughly 15 minutes.
4. The page displays the code, copies it to the clipboard, and directs the victim to the genuine `microsoft.com/devicelogin` page.
5. The victim enters or approves the code through Microsoft’s legitimate flow.
6. The kit’s backend polls `/status/<uuid>` until the authorization completes.
7. The backend collects the issued access token and refresh token without receiving the victim’s password.

This sequence undermines advice centered only on checking whether a login page has a legitimate URL. The sensitive approval takes place on the real Microsoft domain, even though the authorization was initiated and harvested through attacker-controlled infrastructure.

## Infrastructure continues to evolve

Researchers have found that the operation has adapted rather than disappearing after the takedown. Many newer lure pages moved to Bunny CDN while their device-code backends continued to rely on `workers.dev`. Some legitimate domains also appear to have been compromised and repurposed to distribute the lures, although the supplied material does not identify those domains or explain how they were compromised.

The kit reportedly offered 44 lure themes and was sold through Telegram for $1,500 plus a $500 monthly fee. Microsoft tracks its developer and support operator as Storm-2992, while London’s Metropolitan Police reportedly arrested two men 11 days before the takedown.

## Reliable signals are behavioral, not static

Static fingerprints have deteriorated quickly as the infrastructure changed. Most March hosts used a default `-s-account` Cloudflare naming pattern, but its prevalence fell by about half by April. Newer Cloudflare-based hosts use worker names following an `xxxx-xxxx-xxxx` pattern and often serve OneDrive “Shared Document” lures. Two disposable domains named in the source, `dropoffs[.]org` and `dapons[.]com`, each reportedly hosted one host.

Researchers found more durable behavioral indicators:

- Requests to `/api/device/start`
- Polling of `/status/<uuid>`
- Clipboard writes involving the device code
- An unusual `X-Antibot-Token` CORS header
- A `devicelogin` link appearing alongside that header

The `__DESTINATION_URL` JavaScript variable can also expose the selected destination in newer versions of the kit when inspected through a urlscan DOM view. It remains a supplemental artifact, however, because attackers can change code and infrastructure faster than static indicators can be distributed.

## Business and security implications

The campaign places pressure on organizations that treat domain reputation and URL inspection as the primary defenses against credential phishing. Attackers no longer need to imitate Microsoft’s sign-in page or steal a password. They need a user to approve a device authorization and then rely on tokens that may preserve access after the initial interaction.

The operational risks include:

- Unauthorized mailbox access and message monitoring
- Persistence through refresh tokens
- Business email compromise and fraudulent correspondence
- Exposure of messages, attachments, and contact relationships
- Abuse of legitimate Microsoft device authorization workflows
- Distribution through compromised or coordinated legitimate sites
- Infrastructure migration among `workers.dev`, Cloudflare, and Bunny CDN

The exact token scopes, Microsoft’s token-revocation status, and the complete tenant-side remediation procedure are not specified in the supplied context.

## Toward authorization-aware defenses

Microsoft recommends blocking device code flow wherever possible. The source also references a Conditional Access policy in Entra ID under `Conditions > Aut`, but the configuration is truncated and cannot be reproduced reliably from the available material.

The broader lesson is that organizations need to evaluate device authorization as an access-control event rather than treating every `microsoft.com/devicelogin` interaction as trusted by default. Restrictions on device-code authentication, visibility into unusual token issuance, and identity-aware detection can address risks that URL-based phishing controls miss.


#EvilTokens #Microsoft365 #DeviceCodePhishing #OAuth #IdentitySecurity #BusinessEmailCompromise