# WebRTC Skimmer Reportedly Lifted Card Data From 32,000+ Supré Shoppers — and the Reporting Leaves Big Gaps

![WebRTC Skimmer Reportedly Lifted Card Data From 32,000+ Supré Shoppers — and the Reporting Leaves Big Gaps](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjTelDWq9y4przbxE0Hw7powLII86BiEoAtNCkhy7eNEZ3VjeVB3tXHrSL98glQ3miIvvv8jyXM6mU9EMTrMmpKYBZLXXkrDjKeySOlBIC-dtabKtXGJVNdLoBgWfMTJKPT0sp99WICESP1d87anpzH8P33eRgzVA77yz_-T-L597YBLGX94T1kk8j2_w4J/s1600/1000132634.png)

## What happened and when

On 2026-12-26, The Hacker News published a report stating that a web-based payment-card skimmer built around **WebRTC** may have stolen card data belonging to more than 32,000 customers of the Australian fashion retailer **Supré**.

That headline-level claim is the entirety of what is verifiable in the material available for this analysis. The published page contains site navigation, webinar promotions, and unrelated article links, but no article body. Consequently, the following questions cannot be answered from the available record:

- When the skimming activity began, and how long it ran.
- Which component of the checkout flow was compromised.
- How the malicious code was injected.
- Who is responsible.
- What card fields were captured.
- Whether any official notification has been issued to customers or regulators.

Readers should treat every operational detail beyond the headline as unknown rather than assume silence implies absence.

## Affected systems and users

The affected surface, as described, is the **Supré** online storefront and, by extension, the customers who entered payment details into it. The reported figure of 32,000+ affected individuals is the only scale indicator in the source.

Several important specifications are missing:

- **The web platform is not named.** Whether the storefront runs on a hosted commerce platform, a self-managed CMS with payment plugins, or a custom stack is not disclosed, so the blast radius beyond Supré cannot be assessed.
- **The compromised component is not named.** Client-side skimming typically enters through a third-party script, a hijacked tag-manager container, a vulnerable plugin, or stolen administrative credentials. None of these is identified here.
- **The captured fields are not specified.** Card-number-only capture carries materially different fraud utility than number plus expiry, CVV, cardholder name, and billing address. This distinction is unreported.
- **No CVE, advisory, or version range exists.** This is an incident affecting a merchant's web property, not a product vulnerability, so there is nothing for customers or downstream organisations to patch.

## How it was detected

The detection path is **not reported** in the available material. No source in this cluster describes whether the activity surfaced through card-brand fraud alerting, issuer-side monitoring, customer complaints, a third-party script audit, or an internal security review.

This absence is itself notable. Client-side skimmers are notoriously difficult to catch from the network perimeter: injected script frequently blends into legitimate analytics and tag-manager traffic, and exfiltration over WebRTC does not resemble an HTTP request to a suspicious hostname. Defenders relying solely on domain blocklists or HTTP-layer inspection have a structural blind spot for this class of channel. Detection commonly arrives late, after an extended collection window.

## Response

No response details are present in the material. There is no official statement from Supré, no confirmation of a forensic investigation, no customer notification, and no indication of engagement with card brands, acquirers, or a privacy regulator.

This should be read as an information gap, not as evidence that no response occurred. Incidents of this type normally trigger a defined sequence — forensic scoping, card-brand notification, issuer-driven reissuance, and where applicable regulatory disclosure — but none of those steps can be confirmed from the sources available here.

## Confirmed versus suspected

Keeping the two categories cleanly separated is essential for this incident.

**Stated in the source:**

- A skimmer involving WebRTC was reported in connection with Supré.
- The reported exposure figure exceeds 32,000 customers.
- The data at issue is payment card data.

**Not confirmed — treat as unverified:**

- That WebRTC data channels specifically were used for exfiltration, as opposed to ICE/STUN/TURN negotiation being abused for covert signalling or the term being applied loosely. The mechanism is not described in the source.
- That any card data was in fact exfiltrated successfully, as distinct from collected but intercepted, or collected in a partially malformed form.
- The exact number of affected individuals. The hedged "may have stolen 32,000+" phrasing suggests forensic reconstruction or estimation rather than a verified count.
- That any specific threat group is responsible. No actor is named.
- That the same infrastructure has been observed on other merchants.

**Reasoned inference, not reported fact:** the described pattern is consistent with digital skimming — often grouped under the "Magecart" family — in which malicious JavaScript injected into a checkout flow captures payment fields as they are typed and relays them to an attacker-controlled endpoint. The source does not confirm this architecture; it is the most plausible reading of the terminology used.

## Why WebRTC matters as a channel

WebRTC is a browser API for real-time peer-to-peer communication. Its data channels differ from fetch, XHR, image beacons, and form posts in one operationally significant way: the traffic is not a conventional HTTP request to a named host. That property makes the API attractive to injected script seeking to move data outward while evading inspection that depends on HTTP parsing or outbound destination allowlisting.

This is a general characteristic of the technology, not a finding about this specific campaign. Whether the actors here exploited it precisely that way is unconfirmed.

## Business and regulatory exposure

The downstream chain for exposed payment card data is well established: card-not-present fraud, resale of validated card data on criminal markets, chargeback volume, and card-brand or acquirer penalties. For a retail brand, the investigative cost, notification obligations, and PCI DSS scope consequences generally outweigh the direct fraud loss.

None of this can be quantified for Supré on the current record, and no figure should be treated as established.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=webrtc-skimmer-reportedly-lifted-card-data-from-32-000-supre-sho-df762c)

#WebRTC #Magecart #DigitalSkimming #PaymentCardSecurity #EcommerceSecurity #ClientSideAttacks