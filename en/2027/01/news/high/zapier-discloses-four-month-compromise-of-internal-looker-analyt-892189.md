# Zapier Discloses Four-Month Compromise of Internal Looker Analytics Access, Flags Secrets Pasted Directly into Zap Steps

![Zapier Discloses Four-Month Compromise of Internal Looker Analytics Access, Flags Secrets Pasted Directly into Zap Steps](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20270101-8cb382e1f9-Zapier-Data-Breach.webp/Featuredimage)

## Zapier discloses unauthorized access to internal analytics tooling

Zapier has published a security bulletin describing an incident in which an unauthorized third party used a compromised Zapier team member's account to gain access to Looker, the company's internal analytics platform. Once inside, the actor ran queries against customer records and Zap configuration data, according to the bulletin published on December 31, 2026.

Zapier states that the activity ran from **March 30 to July 27, 2026** — a window of roughly four months. The disclosure was made approximately five months after the activity is said to have ended, and the company's investigation is described as still in progress, meaning the final scope of the incident has not been finalized.

This was not a product vulnerability. No CVE, software defect, or affected product version has been identified in connection with the incident. The actor is reported to have operated through a valid employee identity and the permissions that identity already carried in Looker, rather than through any flaw in the Zapier platform itself.

## Affected systems and data

The confirmed unauthorized queries, as described by Zapier, involved:

- **Customer names**
- **Email addresses**
- **Hashed passwords**
- **A subset of customer support ticket content**
- **Zap configuration data**

Zapier's bulletin does not state the strength of the password hashing, whether any hashes are recoverable, or whether the queried data was exfiltrated in bulk or reviewed in part. The exact query volume is not disclosed.

The more consequential element for many customers concerns how secrets were stored. According to Zapier, exposure depends on the way credentials were entered. Values typed directly into Zap steps — specifically **API keys, bearer tokens, authorization headers, or passwords** — reside in the Zap configuration data rather than in Zapier's encrypted credential store, and Zapier says such values should be treated as exposed. The bulletin names **Webhooks steps**, **Code by Zapier steps** (including the **StoreClient** utility), and **URLs** as the places where those values can sit.

Two details sharpen the risk. First, the queried configuration data included Zaps that had been **paused or deleted**, so deactivating or removing a workflow does not retroactively remove the secrets it contained. Second, Zapier's bulletin states that it has **no evidence that credentials held in standard App Connections were affected** — a category covering official app integrations, **API by Zapier**, and private apps. Zapier indicates customers do not need to rotate those unless the same values were also pasted into a Zap step.

Zapier also says it has **no evidence that customer records or payloads processed during Zap execution were accessed**, nor that individual customer Zapier accounts were accessed — the actor is not believed to have logged into those accounts directly. Read carefully, that statement concerns the runtime data passing through Zaps; it does not withdraw the confirmed finding that account-level fields such as customer names and email addresses were queried from the analytics platform.

## How the activity was detected

The supplied report does not describe how the unauthorized access was discovered, when the compromised employee account was identified, or whether detection came from internal monitoring, an external tip, or a third party. Zapier's bulletin, as summarized in the report, notes an intention to improve alerting for unusual data activity, but the report does not state that such alerting surfaced this incident. Any account of the detection path beyond that would be speculation.

## Zapier's response

Zapier has described a set of containment and remediation measures:

- Suspension of the compromised team member's account access and revocation of its sessions.
- A forensic review of the queried datasets and of internal systems.
- Enforcement of SSO and multi-factor authentication on its internal analytics tools, described in the bulletin as being applied **"without exceptions."**
- Tightening of access to internal analytics tooling more broadly.
- Improved alerting for unusual data activity.
- In-product checks and defaults intended to prevent credentials from being pasted into Zap steps, along with documentation updates.
- Direct notification to customers and organizations where Zapier identified credentials that may have been entered directly into Zap steps, plus coordination with external advisers and integration partners whose customers may be affected.

Zapier has additionally released a **Credential Cleanup Tool** that flags Zap steps containing likely plain-text secrets and guides users toward moving them into App Connections. The company cautions that a clean scan is not proof of safety: the tool can miss secrets embedded in a web address or an unusual header, and it does not check deleted Zaps or older versions.

Zapier also states that it will never ask for passwords or API keys by email, phone, or chat.

## Confirmed versus unconfirmed

**Confirmed by Zapier:** unauthorized access to Looker via a compromised team member account; the March 30 to July 27, 2026 activity window; unauthorized queries touching customer names, email addresses, hashed passwords, a subset of support ticket content, and Zap configuration data including paused and deleted Zaps; the containment and hardening steps listed above.

**Stated as an absence of evidence, not a guarantee:** no evidence of App Connection credential exposure; no evidence that Zap execution payloads or customer records processed during execution were accessed; no evidence that individual customer Zapier accounts were logged into. Because the forensic review is ongoing, these findings could be revised.

**Not established in the available reporting:** how the employee account was compromised (credential theft, session hijacking, MFA bypass, or otherwise); the volume and nature of any exfiltration; whether any exposed third-party secret was subsequently used against an external system; the strength of the password hashes; and the total number of customers affected. The report does not contain any confirmed case of downstream compromise at a third-party service, and none should be inferred from the credential exposure warning alone.

## Why the configuration-data angle matters

Storing a credential inside a workflow definition moves it outside the protections of a dedicated, encrypted credential store. That design choice means the secret inherits the visibility of the workflow's configuration — which, as this incident shows, can be read in bulk by an internal analytics identity with no operational need for those secrets. It also means the secret's lifetime is decoupled from the workflow's lifetime: a deleted Zap can still leave a live API key recorded in historical configuration data.

The four-month gap between the first unauthorized queries and the end of activity also highlights the exposure created by broad query permissions on internal business-intelligence tooling. A single employee identity with wide read access to a centralized analytics platform is, in practice, a bulk data access path.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=zapier-discloses-four-month-compromise-of-internal-looker-analyt-892189)

#Zapier #Looker #credential_exposure #data_breach #SaaS_security #account_compromise