# New Zealand Police Says Attackers Pulled Data From a Vendor Platform in a Christmas Eve Intrusion

![New Zealand Police Says Attackers Pulled Data From a Vendor Platform in a Christmas Eve Intrusion](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261227-94c2f57eef-New-Zealand-Police-Cyberattack.webp/Featuredimage)

## Executive summary

New Zealand Police assess that attackers retrieved information from a vendor-supplied system during a cyberattack detected on Christmas Eve. Suspicious activity was noticed on December 24, and the platform was taken offline jointly by the vendor and the police Cyber Security Center, a step police credit with containing the intrusion. In public comments to RNZ, Police Chief Information Officer Matt Winter said the shutdown stopped the attack early but that the attackers still managed to retrieve some information in the window before the platform went dark. He stated that core police systems were not affected.

The platform was not named by police. RNZ identified it as RIOD — Real-time Intelligence Operational Deployment — citing the Police Technology Capabilities List, which describes it as a shared view of emerging issues and risks. Staff reportedly use it to consolidate and share intelligence, plan deployments, and coordinate activity during events and emergencies.

The article was published by Cyber Security News on December 27, 2026. Reporting does not specify the year of the intrusion beyond the Christmas Eve reference, and it does not establish when the attackers first gained access. Christmas Eve is the date activity was noticed, not necessarily the date of initial entry.

## What is confirmed

- New Zealand Police believe information was taken from a vendor-supplied system during a cyberattack.
- Suspicious activity was detected on December 24 (Christmas Eve).
- The vendor and the police Cyber Security Center shut down the affected platform.
- Police state that the shutdown contained the attack and that core police systems were not affected.
- The Chief Information Officer has stated publicly that attackers appear to have retrieved some information before the shutdown.
- Police are still working to confirm exactly what was obtained.
- Police Minister Mark Mitchell told RNZ he had been assured the force moved quickly to contain the threat.

## What is not confirmed

The gaps in the public record are substantial and should not be filled by inference:

- **The vendor** has not been publicly identified.
- **The entry path** has not been explained. Whether credentials were abused, a vulnerability was exploited, access came through the vendor's environment, or malware was deployed is unstated.
- **Dwell time** is unknown. Police have not said how long the attackers had access before the platform was shut down, so the December 24 detection cannot be treated as the start of the intrusion.
- **The data taken** has not been characterised. Police have not said whether it included personal details, internal reports, or deployment plans. The platform's function is not evidence that sensitive operational records were taken.
- **Whether the incident meets the serious-harm threshold** under New Zealand's privacy notification rules has not been stated.

One distinction the reporting is careful about: the involvement of an outside provider does not establish where the attack began. The presence of a vendor is not evidence that the vendor was the entry point, nor that police systems were reached through it.

## The affected platform and its users

RIOD, as described in RNZ's reporting, exists to give staff a shared operational picture — bringing together intelligence, supporting deployment planning, and coordinating work during events and emergencies. That function explains why the incident matters even with core systems reportedly untouched: the value of such a platform is the aggregated picture it holds, and the shutdown removed access to that capability for the duration of the outage.

The number of users, the deployment model (on-premises, hosted, or SaaS), the authentication architecture, integration points with police identity systems, and any software versions are all unknown from the available reporting and should not be assumed.

## Detection and response

Detection came from suspicious activity observed on the platform on December 24, leading the vendor and the police Cyber Security Center to shut it down. That is the only concrete control described in the reporting, and it is characterised as effective at containing the intrusion — a deliberate availability loss traded for stopping further access.

What the response has not yet produced, at least publicly, is a scoping answer. Shutting a platform down stops access; it does not by itself establish what left the environment beforehand. Until that determination is complete, the incident sits in the uncomfortable middle state where containment is done but impact assessment is not.

## The notification question

New Zealand's Office of the Privacy Commissioner expects agencies to report privacy breaches that have caused, or are likely to cause, serious harm, with notice expected within 72 hours of the agency learning that a breach meets that threshold — explicitly not within 72 hours of every security alert. Affected individuals generally must be told as soon as possible unless an exception applies.

Police have not said whether this incident reaches that threshold. Because the clock is keyed to the assessment outcome rather than to the December 24 detection, the notification timeline depends entirely on the still-pending determination of what data was held on the platform and what was retrieved from it.

## Related context, without a link

Earlier in December, New South Wales Police investigated a breach involving an outside service that users could reach through the force's website. Early findings there pointed toward insurance information rather than a confirmed compromise of internal police systems. No connection between the two incidents has been reported, and none should be inferred; the proximity is contextual, not evidentiary.

The New Zealand incident also follows household guidance issued days earlier by the country's emergency management agency on preparing for cyber disruption — advice covering outages that could interrupt services such as banking and communications. That guidance was not a warning about this incident.

## What remains open

The central unresolved question is whether anything taken could put people at risk. For a platform whose purpose is aggregating intelligence and coordinating deployments, the uncertainty itself carries weight: potential exposure of sources, operational patterns, or personnel details cannot be quantified while the data-scope review is incomplete, and notification decisions cannot be made until it is.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=new-zealand-police-says-attackers-pulled-data-from-a-vendor-plat-c3cb3a)

#New_Zealand_Police #RIOD #data_breach #third_party_risk #incident_response #privacy_notification