# Eurostar Confirms Supplier Application Breach, With Passenger Booking Data Potentially Exposed

![Eurostar Confirms Supplier Application Breach, With Passenger Booking Data Potentially Exposed](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/b141e641-2b51-43a6-c8ff-63d52c4cab00/public)

## What happened, and when

Eurostar, the high-speed rail operator serving routes between the United Kingdom and continental Europe, has confirmed a security incident involving a software application run by one of its suppliers. The company disclosed the event publicly on 20 December 2026, three days after it is reported to have occurred — placing the incident itself at around 17 December 2026.

The system at the centre of the disclosure is the supplier's application, not Eurostar's own customer-facing estate. Eurostar has stated that it has found no evidence that its public booking website, its customer app or its train systems were breached.

This is a third-party data exposure, not a vulnerability disclosure. No CVE identifier, affected version range, vendor advisory or patch reference has been published in connection with the incident, which means defenders cannot currently check inventories or scanning results against a named product.

## Affected systems and users

Eurostar has confirmed that the following categories may have been exposed:

- Passenger names
- Email addresses
- Travel dates and routes
- Booking references
- Seat numbers

A subset of records may additionally contain phone numbers, dates of birth, or travel assistance requests. The Daily Mail, citing the French newspaper Le Parisien, reported that the assistance information did not include specific health details.

Eurostar has stated that payment card information, passport details and passwords were **not** compromised.

The reporting does not establish which fields were exposed for any individual passenger. The affected dataset should therefore be treated as one of unknown per-record composition rather than as a uniform breach set — a distinction that matters when assessing how convincing a follow-up phishing message could be. The number of affected passengers has not been disclosed.

## How it was detected

The source material does not describe the detection route. It is not publicly known whether the activity was identified by the supplier, by Eurostar's own monitoring, or by a third party, and no timeline of internal detection latency has been published. The only timing established is the gap between the reported occurrence and the public disclosure on 20 December 2026.

## Response

According to the reporting, Eurostar stated that it took immediate action to contain the incident, launched an investigation with its cybersecurity team, and notified affected customers. The company also issued passenger-facing guidance warning travellers to be alert to unexpected emails, text messages and calls about their journeys.

That guidance rests on a single underlying point: a correct booking reference or seat number does not authenticate the sender, because that is precisely the data that may have been exposed. Passengers are advised to verify any refund offer, payment request or journey update by opening the Eurostar app or navigating to the company's website directly rather than through a link in a message, and to avoid clicking links or dialling numbers supplied in an unsolicited message. Where a caller asks for card details, a password or a one-time security code, the guidance is to end the call and re-contact Eurostar through official contact details obtained independently. Anyone who has already entered card information on a suspicious page is directed to contact their bank promptly.

## Confirmed versus unconfirmed

**Confirmed by Eurostar (as relayed by the outlet):**

- An incident occurred involving a supplier's software application.
- The disclosure was made on 20 December 2026, three days after the incident.
- Payment card information, passport details and passwords were not compromised.
- Containment action was taken, an investigation was opened, and affected customers were notified.
- No evidence was found that the public booking website, customer app or train systems were breached.

**Stated by the outlet but not established by the company:**

- That the incident occurred three days before disclosure (the specific occurrence date).
- The precise list of potentially exposed fields, which is described as potential rather than confirmed per passenger.

**Unconfirmed or unknown:**

- The identity of the supplier.
- The number of passengers affected.
- The technical mechanism by which the supplier application was accessed — credential compromise, an application flaw, an integration weakness, or misuse of legitimate access all remain open hypotheses.
- Whether any information was copied, as opposed to merely rendered accessible.
- Whether any of the data has since been used for fraud. No public reporting reviewed establishes that it has.

## Related incidents that are not linked

The reporting draws two comparisons that should not be conflated with this event. A separate supplier breach at Ryanair, in which a payment provider incident exposed names, contact details and booking references for approximately 500,000 passengers, with Ryanair stating that payment information was not accessed. And a Booking.com phishing campaign in which fraudsters embedded genuine reservation details in fake payment messages.

The source explicitly states that there is no established link between the Eurostar and Ryanair incidents. Neither should be treated as a shared campaign or a common actor without further evidence.

## What remains open

The core questions for anyone assessing downstream risk — supplier identity, record count, access mechanism, and whether exfiltration occurred — are all unresolved in the public record. What is established is narrower and still meaningful: an outside application holding itinerary metadata was the exposure point, and the data classes involved are the raw material of travel-themed social engineering.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=eurostar-confirms-supplier-application-breach-with-passenger-boo-92827e)

#Eurostar #supply_chain #data_exposure #third_party_risk #phishing #rail_security