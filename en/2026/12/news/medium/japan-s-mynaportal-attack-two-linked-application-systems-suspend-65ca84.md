# Japan's Mynaportal Attack: Two Linked Application Systems Suspended After Unauthorized Access, Roughly 300,000 People Potentially Affected

![Japan's Mynaportal Attack: Two Linked Application Systems Suspended After Unauthorized Access, Roughly 300,000 People Po](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261225-9330f2e64c-Mynaportal-Breach-Exposed.webp/Featuredimage)

## What happened and when

Japan's Digital Agency issued an incident notice on 25 December 2026 stating that a cyberattack on two application systems connected to Mynaportal — the national portal for My Number–linked administrative services — may have exposed personal information belonging to approximately 300,000 people.

The timeline given by the agency is compact. On 19 December 2026, operators observed several errors in the affected application systems. An investigation identified unauthorized access originating from outside the organization, and both services were suspended that same day. The public disclosure followed six days later, on 25 December. The agency says it intends to restore the services as early as possible in January 2027, once investigators have established the full scope of the incident.

The agency has not published the intrusion technique, the initial access vector, how long unauthorized access persisted before detection, or whether data was actually taken rather than merely reachable. The reporting describes "several errors in the application systems" without clarifying whether these were application faults noticed by operators, signs of tampering, or something else. That ambiguity remains unresolved in the available material and should not be filled in by assumption. No CVE identifier, affected software product, version number, indicator of compromise or threat-actor attribution appears in the agency's statement.

## Affected systems and users

The two suspended systems handle (a) online applications submitted to local governments and (b) a one-stop service for setting up companies and completing the associated paperwork.

The agency's provisional estimate of potentially exposed data breaks down as follows:

- **Names and addresses** — the majority of the roughly 300,000 affected people.
- **National identification numbers (My Number IDs)** — approximately 9,000 people.
- **Bank account numbers** — approximately 11,000 people. These were entered by applicants on forms intended for local authorities.
- **Email addresses and telephone numbers** — the agency is still counting these, and has said explicitly that the estimates may change.

Two scope details affect how the exposure should be read. First, some of the records derive from applications that users started but never submitted, which means people who abandoned a form partway through may still be affected despite never formally filing a request. Second, the agency states that bank balances were not exposed and that accounts already registered to receive government payments were unaffected — the roughly 11,000 account numbers are those written on individual application forms, a different data set from the payment-account registry.

The agency also drew a boundary around what was not compromised: Mynaportal itself and the electronic identity verification system used by My Number cards were not affected. The compromise is described as confined to the two connected application systems.

The suspension had a concrete availability impact. Online applications for passports, pensions and moving-related procedures were interrupted, as was company registration. Users could not register or change a government payment account through the portal while the services were down. Health insurance and medical expense information reportedly remained accessible, so the outage was partial rather than portal-wide.

## How it was detected

Detection came from within the affected systems: the agency reports observing several errors on 19 December 2026, then investigating and confirming external unauthorized access. The source does not describe monitoring tooling, alerting thresholds, third-party forensic involvement, or how long the access had been in place before the errors appeared. The six-day interval between service suspension and public notice is a matter of record; the agency has not explained the timing.

## Response

- Both affected application systems were taken offline on 19 December 2026 and remained suspended at the time of disclosure.
- Restoration is gated on investigators establishing the full scope, with a target of early January 2027.
- The agency plans to notify individuals as they are identified.
- The agency stated that, as of 25 December 2026, it had not confirmed any misuse of the exposed data.
- It warned that the information could be used in phishing emails, text messages or calls appearing to come from government offices, and stated that it will not ask for passwords or credit card details by email or telephone.
- It advised people to apply in person or by post where those channels are available, and to contact the office handling an existing application directly if a deadline is approaching.
- It noted that a My Number ID alone cannot be used to verify someone's identity or retrieve personal records.

The source says nothing about credit monitoring, notification of financial institutions regarding the exposed account numbers, or any remediation beyond service suspension. Those points are unknown.

## Confirmed versus suspected

**Confirmed by the Digital Agency:** unauthorized external access to two application systems connected to Mynaportal; suspension of both services on 19 December 2026; a provisional estimate of about 300,000 potentially affected people, including roughly 9,000 national identification numbers and about 11,000 bank account numbers; names and addresses making up most of the records; inclusion of some never-submitted applications; no compromise of Mynaportal itself or the My Number card verification system; no exposure of bank balances or of accounts already registered for government payments; no confirmed misuse as of 25 December 2026.

**Unconfirmed or unknown:** whether data was exfiltrated or only accessible; the intrusion vector and dwell time; final counts for email addresses and phone numbers; the identity and motivation of the intruders; the nature of the "errors" that triggered detection; and any technical remediation beyond the shutdown.

## Separating this from the September incident

The agency distinguishes this event from a September breach of Japan's Government Solution Service, which reportedly put about 246,000 records linked to government staff, contractors and businesses at risk. That incident did not involve My Number IDs or bank account details. The two events involve different systems, different data classes and different stated scope, and should not be aggregated into a single figure.

The facts above rest on a single source, the agency's notice as reported by Cybersecurity News. No independent corroboration was available in the provided context.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=japan-s-mynaportal-attack-two-linked-application-systems-suspend-65ca84)

#Mynaportal #My_Number #data_breach #Japan_Digital_Agency #phishing #government_services