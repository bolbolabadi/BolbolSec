# Eurostar Confirms Supplier Application Breach Exposed Passenger Booking Data Days Before Christmas

![Eurostar Confirms Supplier Application Breach Exposed Passenger Booking Data Days Before Christmas](https://cybersecuritynews.com/wp-content/uploads/2026/12/Eurostar-Hacked.webp)

## What happened and when

Eurostar has confirmed a security incident involving a software application operated by one of its suppliers. According to the disclosure, the unauthorised access occurred on **17 December 2026**, and the company went public on **20 December 2026**, days before the Christmas travel peak. The story was reported by Reuters and subsequently covered by trade and national press.

The affected system is described as a supplier's software application that holds passenger and booking information. The disclosure does **not** establish that Eurostar's public booking website, its customer-facing app, or its train and operational systems were breached. No product, vendor, software version or platform name has been published, and the supplier remains unnamed.

## Affected systems and users

The confirmed affected surface is a third-party application used in the booking and travel workflow — not Eurostar's customer estate and not rail operations. Because the supplier is not identified, nothing can be said about its hosting model, authentication design or data-retention posture from the available information.

On the user side, the affected population is Eurostar passengers whose records sat in that supplier application. Eurostar has not disclosed how many passengers are involved, and the source material does not allow an estimate.

## What passenger data may have been exposed

The data elements reported as potentially exposed are:

- Passenger names
- Email addresses
- Travel dates
- Routes
- Booking references
- Seat numbers

Some records may additionally contain phone numbers, dates of birth, or requests for travel assistance. Citing French newspaper Le Parisien via the Daily Mail, reporting states that the assistance information did not include specific health details. The same reporting cautions that it has not been established that every affected passenger had an identical set of fields exposed — the breach should be treated as a variable exposure rather than a uniform one.

Eurostar stated that **payment information, passport details and passwords were not compromised**. That statement describes what sits in scope of the supplier application; it is not a guarantee about data held in other systems, nor does it protect a customer who later volunteers card details or credentials to a fraudulent party.

## How it was detected

The available information does not describe the detection mechanism. It is not known whether the access was identified through monitoring, a supplier notification, an internal review or a third-party tip, and no dwell time between initial access and discovery has been published. The roughly three-day gap between the reported access date of 17 December and the public disclosure on 20 December is the only timing detail available, and it does not by itself indicate how or when the intrusion was found.

## Response and notification

According to the disclosure, Eurostar:

- Took immediate action to contain the incident
- Opened an investigation with its internal cybersecurity team
- Notified all affected customers

No technical containment measures have been described — no mention of credential rotation, supplier access revocation, logging review or additional controls. None should be assumed. The company has also not published a root-cause statement, a supplier identity, or an affected-passenger count.

## Confirmed facts versus unconfirmed claims

**Confirmed by the company:** an incident on 17 December 2026 involving a supplier's software application; potential exposure of passenger personal and booking information; containment action, an investigation, and notification of affected customers; payment information, passport details and passwords not compromised.

**Reported by media, not confirmed by the company:** the specific data fields potentially exposed, including assistance-request information, and the detail — attributed to Le Parisien — that no specific health information was included.

**Unknown or unresolved:** the supplier's identity, the number of affected passengers, the access vector, whether any records were actually copied, and whether the data has been used for fraud. Reporting explicitly does not establish that the exposed information has already been abused.

## Why booking metadata carries practical risk

No exploitation has been demonstrated. The best-supported impact is downstream social engineering rather than account takeover: a genuine booking reference paired with a real route, travel date and seat number is exactly the corroborating detail that makes a fake journey update, refund notice or rebooking message read as authentic.

The timing compounds this. Disclosure landed days before Christmas, when travel volume and the number of legitimate-looking booking communications are both elevated and recipients are more likely to act quickly on a message about a disrupted journey. Because passwords were not part of the exposure, credential-stuffing risk arising directly from this event is low; the risk materialises when a customer hands credentials or card data to an attacker in response to a convincing pretext.

The source draws a parallel to earlier reporting on hotel booking scams that used genuine reservation details in fake payment messages, while noting that campaign was separate. It also contrasts this event with a distinct Booking.com supplier breach in which identity-check information may have been exposed — Eurostar specifically excluded passport data, whereas the Booking.com notice covered information from identity documents. The two share a supplier-mediated exposure pattern but differ in the class of data involved.

The general lesson is that an outside application can hold sensitive records even when it does not process payments or store passwords, so supplier scope reviews should account for booking and assistance metadata, not only payment and credential data.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=eurostar-confirms-supplier-application-breach-exposed-passenger--12f207)

#Eurostar #supplier_breach #data_exposure #phishing #travel_security #third_party_risk