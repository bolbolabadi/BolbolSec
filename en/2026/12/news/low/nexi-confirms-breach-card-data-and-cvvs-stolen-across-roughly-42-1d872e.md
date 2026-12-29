# Nexi Confirms Breach: Card Data and CVVs Stolen Across Roughly 42,000 Transactions

![Nexi Confirms Breach: Card Data and CVVs Stolen Across Roughly 42,000 Transactions](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261226-5784174389-Nexi-data-breach.webp/Featuredimage)

## What Happened

Nexi, an Italian payments group, has confirmed that unauthorized parties gained access to one of its systems and removed payment card data tied to approximately 42,000 transactions. According to the company's disclosure, the stolen records included card security codes — the CVV values requested at many online checkouts — in what Nexi describes as a limited number of cases, and contact details in fewer cases still.

Nexi states that it detected the intrusion on **10 December 2026** and moved immediately to contain it. A breach notice followed on **21 December 2026**, and the company disclosed the incident publicly on **25 December 2026**. Its investigation, per the notice, established with a high degree of certainty that payment transaction data had been exfiltrated.

This is an incident disclosure, not a vulnerability disclosure. No CVE, vendor advisory, affected version range or patch is associated with the event, and none should be inferred.

## Affected Systems and Users

The affected surface is described only as "one of its systems" within Nexi's own payment operations. Nexi has not named the platform, the card networks involved, the merchants served by the affected processing segment, or the issuing banks. It has not said whether the exposure sat in authorization, settlement, tokenization, a merchant-facing portal or a mail-order/call-centre entry path.

Nexi's reference to "the affected part of its operations" when describing its fraud-monitoring response implies a segmented function rather than the entire estate, but the segment itself is undefined in the source material. Any claim identifying a specific Nexi platform would be speculation.

On the population affected: Nexi has published only a transaction count. It has **not** published separate totals for unique cards, individual customers, merchants or confirmed fraudulent payments. The roughly 42,000 affected transactions are stated to equal approximately 0.0001% of the roughly 42 billion transactions the company processes annually — small at portfolio level, but not trivial for the individuals whose card details appear in the set.

Nexi said in its 25 December update that it had notified all affected customers.

## How It Was Detected

The source material states that Nexi detected the intrusion on 10 December 2026 but does not describe the detection mechanism — whether it came from internal monitoring, a third-party alert, a payment network notification or another channel. The interval between detection and the 21 December breach notice, and the timing of the regulatory notification relative to detection, are likewise unexplained.

## Response

Confirmed actions Nexi reports having taken:

- Immediate containment upon detection on 10 December 2026.
- Increased fraud monitoring across the affected part of its operations.
- Notification of Italy's data protection authority.
- Notification of the relevant payment networks so they could take further precautions with card issuers where needed.
- Notification of all affected customers, per the 25 December update.

The source does not state that card reissuance has been recommended, and provides no indicator-of-compromise list, access-vector description, affected-system inventory or merchant/issuer notification list.

## Confirmed Versus Unconfirmed

| Status | Detail |
| --- | --- |
| Confirmed by Nexi | Unauthorized access to one of its systems; theft of payment transaction data tied to approximately 42,000 transactions; CVVs present in a limited number of cases; contact details in fewer cases; detection on 10 December 2026; containment; notification of the Italian data protection authority, the payment networks and affected customers |
| Not disclosed | Which system was affected; how access was obtained; dwell time before detection; field-level composition of the stolen records beyond the CVV confirmation; breakdown by card, customer or issuer; whether reissuance is advised |
| Not confirmed | Whether any stolen data has been used for fraud; any link to other card-data breaches, including the separate Cleverbridge incident referenced in coverage |

## Why the CVV Component Matters

A CVV is the short verification code requested at online checkout. Its presence in a stolen record raises the practical utility of that record for card-not-present attempts, because the code can be paired with other card fields during a purchase. Under payment-card industry rules, card verification values are not meant to be retained after authorization, so their appearance in a breach narrows the plausible explanations: capture at entry or in transit before authorization, exposure of a system that legitimately handles pre-authorization data, or a storage-handling failure. The source does not choose among these, and Nexi has declined to explain how the codes were obtained.

Nexi's position is that stolen card details alone cannot complete payments protected by strong customer authentication, where a transaction may still require approval through a banking app or a fingerprint check. That framing is accurate but conditional: the protection applies to transactions that trigger the additional check, and Nexi's statements do not claim that every payment attempt will produce a prompt. Exemptions, low-value thresholds, merchant-initiated flows and recurring arrangements can create paths where the extra factor is not requested.

The inclusion of contact details alongside payment data in a smaller number of records is a secondary concern: it raises the plausibility of follow-on phishing that references a real recent transaction. Nexi's customer guidance addresses exactly this pattern, advising that an unexpected payment approval request be rejected and that any purported bank contact be verified through the bank's official app or the number printed on the card rather than through contact details supplied in the message. That guidance is precautionary and is not evidence that approval-prompt manipulation occurred in this incident.

## Open Questions

The severity of the event hinges on facts Nexi has withheld. If the compromise was an application-layer intrusion into a gateway or merchant-facing component with a long dwell time, the 42,000 figure may reflect only what investigators could scope, and the true exposure could be larger. If it was a narrow, short-lived interception, the published figure is likely close to complete. Without an access vector, a dwell-time estimate and a field-level data inventory, independent risk validation from open sources is not possible.

The separate Cleverbridge breach also involved stolen card details and security codes, but no link between the two events has been stated, and treating them as a single campaign would be unsupported.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=nexi-confirms-breach-card-data-and-cvvs-stolen-across-roughly-42-1d872e)

#Nexi #payment_card_breach #data_breach #CVV #card_not_present_fraud #strong_customer_authentication