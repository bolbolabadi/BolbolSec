# Zodia Custody Breach Exposes Institutional Client and Employee Contact Data

![Zodia Custody Breach Exposes Institutional Client and Employee Contact Data](https://gbhackers.com/wp-content/uploads/2026/11/e47ff2c7-c6de-4b73-b41f-97d657128622-1.webp)

## Executive summary

Zodia Custody confirmed a data breach involving information associated with some institutional clients and employees. According to reporting published in November 2026, the company detected attempts to probe its platform on Monday, November 23, then temporarily took its business-to-business application programming interface offline as a precaution.

Zodia restored the API after adding security measures and informed affected clients and regulators. By Thursday, the company’s investigation had found no unauthorized transactions. The disclosed data included publicly available client organizational details and, in a limited number of cases, business contact names and email addresses belonging to clients and employees.

No private keys were reported as exposed, and no theft of digital assets was reported. However, the incident creates a credible secondary risk: attackers may use legitimate contact information to impersonate Zodia personnel or known client organizations in phishing, business-email-compromise, and fraudulent support campaigns. The breach is therefore more than a basic contact-list exposure, even though its confirmed impact appears limited and no direct financial loss has been disclosed.

## What happened

Zodia Custody serves institutions that rely on a regulated provider to safeguard digital assets. Its regulated custody operations reportedly span Singapore, Hong Kong, Australia, the United Arab Emirates, and Luxembourg.

The company’s account of the incident began with attempts to probe its platform on November 23. It subsequently disabled the API used by institutional clients to connect their systems directly to the custody platform. The service was later restored after security measures were added.

Zodia characterized the outage as a precaution. The available reporting does not establish that the API was the attacker’s initial entry point, nor does it explain how the unauthorized party gained access. The API was an affected integration and a potential fraud channel, but not a confirmed root cause or vulnerable product.

By November 24, investigators had determined that an unauthorized party accessed organizational details. For a small number of clients and employees, the exposed information also included business contact names and email addresses. Zodia contacted affected clients and notified regulators.

## Confirmed exposure and impact

The confirmed impact was primarily a loss of confidentiality involving institutional and employee business-contact information. The available disclosure did not identify:

- An exact number of affected clients or employees;
- A publicly disclosed initial access vector;
- An affected software version, endpoint, or vulnerability;
- Exposure of private keys, cryptocurrency account credentials, or transaction-authorization data;
- Unauthorized custody transactions or direct theft of client funds.

The lack of unauthorized transactions should be interpreted narrowly. It reflects what investigators had found by Thursday, rather than proof that every system was uncompromised or that every access path had been reconstructed. Zodia also had not publicly ruled out the possibility that additional information beyond the categories initially identified was exposed.

The service interruption may have affected client operations, but the supplied reporting does not establish the API’s downtime duration or whether operational failures occurred.

## Why the exposed data matters

Attackers frequently gain greater credibility when a fraudulent message contains accurate organizational information. A real employee name, business email address, and client organization can make an impersonation attempt resemble routine correspondence rather than an obvious mass phishing campaign.

Possible follow-on attacks include:

- Messages requesting API reconnection or integration changes;
- Requests for credentials, API tokens, or configuration details;
- False instructions to approve a transaction or bypass an existing control;
- Business-email-compromise schemes involving known client contacts;
- Fraudulent calls or messages presented as support communications.

These are plausible consequences of the exposed data, not confirmed follow-on incidents. The reporting did not establish that phishing or fraud linked to the breach had already occurred.

The restored API and the absence of detected unauthorized transactions should therefore be treated as separate assurance questions. A service can be operating normally while follow-on risks remain, and an investigation can find no unauthorized transactions without yet proving that all attacker access has been identified.

## Response and unresolved questions

Zodia reported that it added security measures before restoring the API. It also contacted affected clients and notified regulators. The available sources did not describe the additional controls, so their effectiveness cannot be independently evaluated.

Important unanswered questions include:

1. How did the unauthorized party access the affected records?
2. Was the API involved in the initial compromise or only in the containment response?
3. Were credentials, API tokens, privileged operational information, or additional client records accessed?
4. How many clients and employees were affected?
5. Does the investigation cover all relevant identities, systems, and access paths?
6. Were any impersonation or fraud attempts detected after the disclosure?

These uncertainties limit the confidence that can be placed in any statement that the incident is fully contained.

## Broader business context

The disclosure came weeks after Standard Chartered increased its stake in Zodia Custody to 100%. The bank planned to bring Zodia’s regulated custody operations into its Securities Services business, while the software and professional services business would become a separate company under SC Ventures.

Neither Zodia’s account nor the Reuters reporting linked the intrusion to the acquisition or planned business integration. It would therefore be premature to characterize the breach as a result of the ownership change without additional evidence.


#Zodia_Custody #Data_Breach #Business_Email_Compromise #Cryptocurrency_Custody #Phishing