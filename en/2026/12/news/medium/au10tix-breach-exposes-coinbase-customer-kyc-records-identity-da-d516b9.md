# AU10TIX Breach Exposes Coinbase Customer KYC Records — Identity Data, Not Exchange Systems

![AU10TIX Breach Exposes Coinbase Customer KYC Records — Identity Data, Not Exchange Systems](au10tix-breach-exposes-coinbase-customer-kyc-records-identity-da-d516b9.png)

## Executive summary

Coinbase is notifying an undisclosed number of customers that their identity-verification records were accessed through a breach at AU10TIX, the third-party vendor that performs KYC (Know Your Customer) checks on its behalf. According to Coinbase's account, an unauthorized party exploited a vulnerability in one of AU10TIX's systems and used it to reach identity-verification records belonging to several of the vendor's client organizations, Coinbase among them.

The intrusion was confined to AU10TIX-operated infrastructure. Coinbase states plainly that the incident did not occur on, and was not related to, any Coinbase system. AU10TIX discovered the unauthorized access on **November 25, 2026** and publicly acknowledged on **December 5** that attackers had exploited a platform vulnerability to reach customer organizations' information. Coinbase sent breach-notification letters to affected individuals on the Friday before the December 21, 2026 report, and filed notice with the Office of the Texas Attorney General.

This is a fraud-enablement story, not a platform-compromise story. The stolen material is the kind of identity documentation that makes impersonation and targeted phishing convincing — but it does not, on the evidence disclosed, grant access to Coinbase accounts.

## What happened

| Element | Detail |
|---|---|
| Victim of the intrusion | AU10TIX (identity verification provider) |
| Downstream client named | Coinbase; AU10TIX records for "several" client organizations were accessed, others unnamed |
| Discovery | November 25, 2026, by AU10TIX |
| Vendor public statement | December 5, 2026 |
| Customer notification | Letters sent the Friday preceding the December 21, 2026 publication |
| Regulatory filing | Office of the Texas Attorney General — 17,382 Texas residents |
| Vector | Exploitation of a vulnerability in an AU10TIX system (class not disclosed) |
| Attribution | None published |

The sequence described by Coinbase is: AU10TIX detected unauthorized access on its own systems, assessed the scope internally, and then notified Coinbase that its customers' records were involved. That evaluation window — roughly from the November 25 discovery to Coinbase's late-December customer letters — is a notable feature of the incident in its own right, and one that client organizations have limited visibility into when verification is outsourced.

## Affected systems and users

The compromised system belongs to AU10TIX. Coinbase is a customer of that system, not the operator of it, which places this squarely in the third-party/supply-chain risk category.

**Data elements reported as exposed:**

- Names
- Government-issued ID details, including ID numbers and dates of birth
- Links to ID images and photographs submitted during identity verification

**Data Coinbase says it found no evidence was included in the accessed set:**

- Social Security numbers
- Credit card information
- Bank account numbers
- Usernames and passwords
- Other data that would directly permit access to a Coinbase account

The affected population is only partially quantified. The 17,382 figure in the Texas filing covers a single state and is not a global count. Coinbase did not publish a total, and the article notes that a company spokesperson was not immediately available when BleepingComputer requested comment. Because AU10TIX records for multiple client organizations were reached in the same intrusion, Coinbase's customers are a subset of a larger, still-undisclosed population spanning other AU10TIX clients.

No product name, component or version range for the affected AU10TIX system appears in the available reporting.

## How it was detected

Detection came from the vendor, not the client. AU10TIX identified the unauthorized access on November 25, 2026, investigated, and subsequently informed Coinbase that its customers' data was involved. The source material does not describe the detection mechanism — whether it came from monitoring, anomaly review, an internal report or external tip — nor does it state how long the intruder had access before discovery.

## Response

Confirmed elements of the response, drawn from the source:

- AU10TIX investigated the scope of the intrusion on its own systems and then notified affected client organizations.
- AU10TIX publicly acknowledged the platform vulnerability on December 5, 2026.
- Coinbase sent written breach notifications to affected individuals and filed with the Texas Attorney General.
- Coinbase stated that it had found no evidence of misuse of the accessed information at the time of disclosure.

Not confirmed in the source material: whether the ID-image links were revoked or expired, what remediation AU10TIX applied to the exploited vulnerability, whether complimentary identity-monitoring services were offered to notified individuals, and whether the data has since been offered for sale or published.

## Confirmed versus suspected

**Confirmed (per Coinbase and AU10TIX statements as reported):**

- Unauthorized access occurred on AU10TIX-owned and operated systems and did not involve any Coinbase system.
- The accessed records included names, government ID numbers, dates of birth and links to ID images for Coinbase customers.
- 17,382 Texas residents were reported to the state Attorney General.
- Passwords, SSNs, card data and bank account numbers were not, per Coinbase's findings, part of the accessed set.
- No misuse had been observed at the time of the notification letters.

**Unconfirmed, undisclosed or inferred:**

- The vulnerability class and the specific AU10TIX product or component affected. No CVE has been linked to this event.
- The total number of affected individuals globally, and the identities of the other AU10TIX client organizations involved.
- The identity, affiliation and motivation of the intruder. No attribution, extortion demand or data-publication claim appears in the source.
- Whether the image links remain resolvable, and whether the data has circulated since.
- Any technical remediation applied at the vendor.

The absence of a CVE should not be read as evidence that the flaw was trivial; it more plausibly reflects vendor non-disclosure at the time of writing.

## Context: a recurring pattern around Coinbase's extended ecosystem

The report situates this event among several recent Coinbase-related disclosures: an incident announced in May 2025 affecting 69,461 individuals after the theft of customer and corporate data; a same-month episode in which cybercriminals working with rogue support agents stole customer data and demanded a $20 million ransom to withhold publication; and a February disclosure that a contractor accessed data on approximately thirty customers without authorization in December 2025.

Unlike the 2025 extortion case, nothing in the current reporting points to an insider, a ransom demand or a threatened leak. What the series does illustrate is that Coinbase's third-party ecosystem — support, contracting and identity verification — has repeatedly been the entry point, rather than the exchange's own perimeter.

## What to watch

- Any AU10TIX advisory or CVE assignment describing the exploited flaw.
- Additional state Attorney General filings, which typically surface the true victim count over time.
- Notification activity from other AU10TIX clients, which would confirm the multi-tenant scope.
- Evidence of the stolen identity data appearing in phishing campaigns or fraud markets.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=au10tix-breach-exposes-coinbase-customer-kyc-records-identity-da-d516b9)

#AU10TIX #Coinbase #KYC_data_breach #third_party_risk #identity_fraud #supply_chain_security