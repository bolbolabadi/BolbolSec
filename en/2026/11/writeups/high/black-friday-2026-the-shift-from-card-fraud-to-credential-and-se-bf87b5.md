# Black Friday 2026: The Shift from Card Fraud to Credential and Session Hijacking

![Black Friday 2026: The Shift from Card Fraud to Credential and Session Hijacking](https://cybersecuritynews.com/wp-content/uploads/2026/11/Black-Friday-or-Black-Fraud-Day.webp)

The retail calendar is doing what it always does: turning consumer attention into a delivery channel. Black Friday 2026 brings the usual armoury of discounts, exclusive offers, and limited-time deals across e-commerce platforms, and behind that surge sits a cybercrime ecosystem that has grown measurably louder over the past year.

The source material for this cluster, published by Cyber Security News, is not a vulnerability disclosure. There is no CVE, no affected product, no version string, and nothing to patch. What there is, however, is a useful snapshot of how consumer-facing fraud operations are evolving — and the direction is significant.

## What the numbers say

The reporting cited in the article comes from different research programmes with different datasets and observation windows, so the figures are directional rather than additive:

- **Kaspersky** blocked more than **19 million** phishing attempts targeting online shoppers, banking customers, and payment system users between January and October 2026, a **198.1%** year-over-year increase.
- **Check Point Research** identified more than **4,000** newly registered domains tied to November shopping events, retail brands, and delivery companies — with **nearly one in five** classified as risky.
- **Darktrace** recorded a **more than 1,200%** increase in daily Black Friday-themed phishing emails across monitored business environments during the first three weeks of November compared with October.
- The accompanying threat-research summary adds **4,400+** malicious holiday-related domains and **1.72 million** e-commerce-related infostealer log entries.

Taken together, these describe an operation with real industrial scale and real industrial logistics.

## The important change: the target moved

Card numbers were always the easy prize. They are also the most visible, most quickly reversed, and most obviously fraudulent. The more consequential move is upward, into the authentication chain itself.

The article puts it plainly: the objective is no longer limited to stealing credit card information. Attackers are now going after banking credentials, digital identities, authentication codes, and active shopping-account sessions.

That shift changes the shape of the damage:

- **A stolen one-time code** can complete an account takeover against a bank or retailer, not merely a fraudulent card charge.
- **A captured session cookie** lets an attacker transact after the victim believes the checkout flow is finished, often without triggering the same friction controls applied to a fresh login.
- **A reused shopping-account password** propagates laterally — one credential entry becomes access to every other service sharing that password, and to any stored payment method behind it.
- **Harvested personal data** supports follow-on fraud, or is simply resold into downstream fraud pipelines.

A disputed card transaction is an afternoon of paperwork. A compromised banking session with a valid OTP is a different category of problem entirely.

## Why generative AI matters here

AI is the force multiplier in this story, not the vulnerability. Generative tools lower the cost of producing convincing fraudulent storefronts — professional layouts, plausible product photography, coherent marketing copy — and of writing personalised lures in a victim's language. That compresses the operational window between domain registration and live scam page, and it means campaigns can scale to millions of touches without each one requiring skilled human authorship.

The result is what the source calls the most dangerous aspect of these attacks: they often look almost identical to legitimate shopping experiences. Human heuristics that normally separate a scam from a real merchant — sloppy design, broken grammar, odd checkout behaviour — degrade precisely when the attacker can regenerate them at scale.

## The delivery channels

**Typosquatting and lookalike domains.** Attackers register names that resemble legitimate brands through minor spelling changes, added words, or alternative domain extensions. The URL is the first and cheapest trust signal, and it is the one most easily manufactured.

**Cloned storefronts.** Fake sites reproduce logos, product images, navigation menus, customer reviews, and checkout interfaces. Once a consumer types payment details into a convincing replica, card numbers, billing addresses, passwords, and security codes are all collected in one pass.

**Phishing email and SMS lures.** Seasonal inboxes are already flooded with genuine promotional mail, so malicious messages impersonating retailers, banks, and payment providers hide in plain sight, using coupon-style bait to blend in.

**Malicious advertising.** Paid placements against shopping-intent keywords put the fraudulent domain in front of a consumer who is actively typed to purchase — the highest-intent audience available to an attacker.

**Infostealer malware.** The 1.72 million e-commerce-related infostealer log entries cited point to a delivery channel that operates upstream of the phishing page entirely: malware on an infected device harvesting stored credentials, session cookies, and payment data before the consumer ever reaches a fake checkout.

## Warning signs worth internalising

The consumer-side indicators in the source are a reasonable baseline: unrealistically large discounts on premium goods, unfamiliar or recently registered domains, missing company information, questionable refund policies, repetitive or implausibly positive customer reviews, and unusual payment requirements.

One point deserves restating because it is routinely misunderstood. HTTPS indicates an encrypted connection, not a trustworthy business. The padlock certifies transport security — it says the connection is not being read in transit. It says nothing about whether the operator on the other end is the retailer you intended to visit. Treating the padlock as an authenticity signal leaves the typosquatting vector essentially unmitigated.

## Who is carrying the cost

The primary victim surface is the individual consumer, with the secondary surface belonging to e-commerce platform operators and the brands whose identities are being borrowed.

For consumers, the realistic outcomes are unauthorised card charges, exposed banking credentials, intercepted one-time authentication codes, hijacked in-progress checkout sessions, and personal-data exposure.

For retailers and brands, the losses are not only direct. Brand impersonation creates persistent confusion over which site is authoritative, and the customer-support load generated by fraudulent orders lands on the legitimate merchant. The scale of synthetic surface area being reported suggests consumer-side vigilance alone cannot carry the mitigation burden.

## Where the controls belong

Some controls implied by the described attack chain go beyond what the article states directly:

- Verify the merchant through a known-good path rather than a link inside the message or ad, because the click path is the manipulated variable.
- Reach retailers through an app where possible, and treat any payment request arriving by SMS, email, or an ad landing page as suspect by default.
- Treat a request for a one-time authentication code as illegitimate. No legitimate merchant or bank asks a customer to relay a code that the customer initiated inside their own app.
- Prefer phishing-resistant multi-factor authentication — passkeys and hardware security keys — where available, since these resist the credential-replay and OTP-interception paths that dominate these campaigns.
- Contain infostealer-originated delivery at the browser and network layer, given the volume of e-commerce infostealer log entries in the reporting.
- Brand and trademark holders can monitor and pre-emptively register typosquatting variants, track newly registered domains in their category, and publish an authoritative list of official sites and affiliate domains for consumers to check against.
- Retailers can apply transaction-level anomaly detection to account takeover and session reuse, and publish clear order-confirmation and refund channels so a victim can validate a disputed order independently of the message that initiated it.

## Assessment

Exploitability is high in the sense that matters for this cluster: no software defect, no exploit development, no privileged access — only a crafted domain, a convincing page, and a clicked link. That is exactly why these campaigns scale to tens of millions of attempts per year.

There is no technical severity to assign to a CVE that does not exist. The defensible framing is a high-volume, well-resourced social-engineering and brand-impersonation campaign whose effectiveness is being amplified by generative AI, with the damage profile shifting from card fraud toward credential, OTP, and session compromise. The principal residual uncertainty is that the reporting windows, datasets, and vendors differ, so the figures characterise magnitude and direction rather than a single verifiable total.


#BlackFriday2026 #Phishing #BrandImpersonation #Typosquatting #CredentialTheft #AIphishing