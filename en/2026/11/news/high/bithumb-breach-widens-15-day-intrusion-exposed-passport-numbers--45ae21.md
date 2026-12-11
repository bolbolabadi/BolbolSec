# Bithumb Breach Widens: 15-Day Intrusion Exposed Passport Numbers, Bank Details and Wallet Addresses

![Bithumb Breach Widens: 15-Day Intrusion Exposed Passport Numbers, Bank Details and Wallet Addresses](https://cybersecuritynews.com/wp-content/uploads/2026/11/Bithumb-Hacked-for-15-Days-Customer-Passport-Numbers-Bank-Details-and-Wallet-Addresses-Stolen.webp)

## What Bithumb's revised notice says

Bithumb published an update on November 25 stating that its investigation found more people and more categories of personal data affected than it had reported on October 29. The company was explicit that these findings belong to the same breach rather than a second attack, which means the original notification understated how long an attacker had access to internal systems by about two weeks.

The exposure window was October 12 to October 27, according to the update — the initial disclosure had described a single attack of roughly one hour on October 27. Bithumb said it has blocked the IP addresses associated with the intrusion, suspended the DaouOffice collaboration system, worked with the software developer on the investigation, fixed the security flaw, and is reviewing its internet-facing services. Neither the notice nor the update identifies the attacker or explains how the flaw was used to gain entry.

## Data classes exposed

The stolen records included copies of identity documents, South Korean resident registration numbers, driver's license numbers, bank account numbers, crypto wallet addresses, transaction histories and contact details such as email addresses and phone numbers. The data taken varied by individual.

Affected groups included Bithumb customers, employees of partner companies, and both current and former staff. Yonhap News Agency reported that the initial disclosure covered approximately 7,100 customers and employees; Bithumb published no updated total in the November notice, so the true figure remains unknown. Roughly 7,100 should be read as a floor rather than a ceiling.

## Why the collaboration layer matters

DaouOffice is an office-collaboration product, and the compromised surface here is document sharing and collaboration rather than the exchange's core trading infrastructure. Bithumb says DaouOffice is separate from its trading systems and that its investigation found no evidence of a direct breach of the exchange or its customer database.

That separation claim is plausible but carries a caveat: it is the exchange's own assertion, and the same investigation that initially missed a two-week dwell window is the one supporting it. The more significant detail is collateral reach. Because the platform hosted collaboration for external partners and for personnel who had left the company, records belonging to third-party organizations and people with no direct relationship with the exchange were caught in the same sweep. That expansion is what prompted the revision from the October 29 notice.

## Fraud potential rather than direct theft

A wallet address on its own grants no ability to move funds. The value of this dataset lies in what it assembles: a chain, an address, an asset history, a transaction record, a verified name and a contact number — the raw material for a convincing impersonation call. The source draws a parallel to the Coinbase customer support record breach, where stolen records enabled exactly this pattern, and contrasts it with the Bybit heist, in which crypto was taken directly. On the available evidence, Bithumb sits on the Coinbase side of that line: enabling fraud rather than stealing from exchange wallets.

The identifier mix compounds the concern. Resident registration number, driver's license number and bank account number together approach a complete KYC composite, which materially widens what an attacker can attempt downstream — bank account takeover, exchange account takeover, identity document misuse in financial onboarding, and number-based social engineering such as SIM-swap attempts.

## What remains unknown

Entry vector, attacker identity and motivation are all unstated. It is not known whether the actor was financially motivated, state-linked or opportunistic; whether access began with stolen credentials, an unpatched DaouOffice flaw, an insider or an exposed API; or whether the data was exfiltrated in bulk or collected piecemeal over the 15 days. No CVE, version or technical detail has been published, and the flaw is described only as fixed.

Two open questions deserve tracking: the final affected-party count, and whether the compromised DaouOffice deployment shared infrastructure, credentials or network segments with trading systems.

## Bithumb's response and customer guidance

The exchange is notifying affected customers by email and text, telling each person which records were taken, and providing a personal data breach checker on its website. It is monitoring unusual logins and withdrawals around the clock and requiring extra identity verification for significant transactions. Customers whose ID copies were stolen are to receive separate guidance, including replacing documents and monitoring bank accounts. Bithumb warns users not to share passwords or one-time codes, not to install applications at a caller's request, and not to move crypto to a purported "safe wallet," and advises verifying alerts through the official app or customer center rather than following links in messages. Its support team will review compensation for breach-related losses — a review, not a confirmed reimbursement framework. Support line: 1661-5566. The Korea Internet & Security Agency's privacy reporting center can be reached at 118.


#Bithumb #DaouOffice #DataBreach #CryptocurrencyExchange #IdentityTheft #Phishing