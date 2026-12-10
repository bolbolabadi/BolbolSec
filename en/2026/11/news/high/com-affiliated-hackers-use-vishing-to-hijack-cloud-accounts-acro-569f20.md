# Com-Affiliated Hackers Use Vishing to Hijack Cloud Accounts Across Targeted Industries

![Com-Affiliated Hackers Use Vishing to Hijack Cloud Accounts Across Targeted Industries](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgoCQn2zL8-RpfdhDeb1Zmyn46vLk1s9lerpXtGlcMkN5IGF9nlhEejtwoOXwhznjS7JVrix_FeG_G6yJ6Jb8mI31CU4Mi2dndKvLp-4nG4wWsqMaBpI60HFIk5d8_5uIxj6XEjSt4sixJYkJN8Xeqs4OrgSzOPK48esNtXbQ_FgtVe67B_WZkfpuUSEiD7/s1600/vishing.jpg)

## Executive Summary

A Com-affiliated threat group is conducting a sustained voice-phishing campaign to seize legitimate access to organizational cloud accounts, according to Palo Alto Networks Unit 42. The attacks have progressed beyond initial credential theft: reported outcomes include cloud-account hijacking, data theft, and extortion attempts.

The campaign has targeted financial services, healthcare, and legal services organizations in the United States, United Kingdom, and Australia. Construction is also mentioned as a target sector, although the supplied source excerpt does not provide the remainder of that target list. The activity began no earlier than August 2026 and remained active during the reporting period covered by the November 25, 2026 source.

Rather than exploiting a flaw in a cloud platform or other software product, the attackers are using vishing—voice-based social engineering—to persuade victims to disclose credentials, approve an attacker-controlled login, or otherwise provide access. The central risk is misuse of valid identities and sessions, potentially exposing email, files, collaboration platforms, and administrative functions.

## A Campaign Built Around Legitimate Access

The reported entry path centers on direct interaction with employees or account holders. By impersonating a trusted party through a phone call, attackers may obtain credentials, induce an authentication approval, or manipulate an account-recovery process. The available intelligence does not specify which of these methods appeared in each incident.

That distinction matters. A compromised cloud identity can give an attacker a trusted position inside the victim organization without requiring malware deployment or exploitation of a technical vulnerability. It may also grant access to shared data and business applications that the account holder can reach.

The combination of successful account hijacking, data theft, and attempted extortion indicates that the operation was not limited to harvesting credentials. At least some intrusions progressed to data access and attempted monetization.

## Industries and Geography at Risk

The confirmed target categories include:

- Financial services
- Healthcare
- Legal services

These sectors frequently depend on cloud-based communication, document collaboration, customer records, and privileged workflows. The supplied context also identifies construction as a target category, but it does not contain enough text to establish the complete list.

Victims are reported across the United States, United Kingdom, and Australia. The geographic reach makes the campaign relevant to organizations operating distributed or international workforces, particularly where employees may rely on phone-based support or identity-verification procedures.

The number of compromised accounts, affected organizations, cloud providers, and data sets is not disclosed in the supplied material. It is therefore not possible to quantify the campaign's financial impact, estimate the volume of stolen data, or attribute the activity to a particular SaaS tenant.

## What Remains Unknown

The available report excerpt does not provide several details essential for a complete technical assessment:

- The precise mechanism used in each successful takeover
- The cloud service providers or identity platforms involved
- Whether malicious OAuth consent, push approval, account recovery, or session theft was used
- Whether multifactor authentication was absent, disabled, defeated, or successfully approved by victims
- The volume of compromised accounts and exfiltrated data
- The malware or post-access tooling deployed
- Specific defensive configurations used by affected organizations

These omissions prevent the campaign from being classified as an MFA bypass, a cloud-provider vulnerability, or a zero-day. The defensible description is an identity-compromise operation in which social engineering enables attackers to obtain or misuse legitimate access.

## Why Cloud Identity Expands the Blast Radius

Cloud account takeover can become more consequential than the initial impersonation. A hijacked account may retain access to email, shared files, collaboration services, and administrative capabilities. If the account holds elevated privileges, attackers may extend their reach to other identities or sensitive resources.

The source excerpt does not establish whether any particular victim account had administrator rights or whether attackers accessed entire cloud environments. Nevertheless, the observed progression to data theft and extortion shows that the operation produced tangible security outcomes, not merely successful social-engineering calls.

Unit 42 has tracked and responded to the activity. No specific vendor guidance or confirmed mitigation steps appear in the supplied excerpt, however, so the defensive measures below are derived from the stated attack path rather than attributed to Unit 42.

## Defensive Priorities

Voice-based requests involving passwords, authentication approvals, recovery actions, or access to sensitive resources should be treated as untrusted even when the caller appears to know organizational details. Independent verification through a previously established trusted channel reduces dependence on the caller's identity claims.

Organizations can also limit the usefulness of a stolen identity through phishing-resistant MFA, restricted administrative privileges, and controls around account recovery and consent grants. Reviewing sign-in and audit logs can help identify unusual access, while promptly invalidating exposed sessions and credentials can contain an incident after voice-based social engineering.

Because the reported campaign includes data theft and attempted extortion, response planning must also address potential notification, legal, data-preservation, and extortion-management considerations. The source does not indicate whether any specific dataset was publicly disclosed or whether extortion payments were made.

## Expert Insight

This campaign illustrates that identity risk cannot be evaluated solely through software vulnerability management. Attackers who successfully manipulate people can acquire valid authentication without exposing a vulnerable version or introducing conventional malware. The technical control score of 0/100 reflects the absence of linked vulnerability records, not the absence of operational risk.

The most important analytical distinction is between account compromise and software compromise. Here, cloud providers may provide correctly functioning authentication and authorization controls while attackers persuade users to act against their interests. Defensive effectiveness therefore depends partly on how authentication requests, recovery operations, and support interactions are designed and verified.

The evidence also argues against overstating the technical details. Without confirmation of MFA bypass, OAuth abuse, malicious push approval, or a particular cloud provider weakness, the incident should remain categorized as a targeted social-engineering and account-takeover campaign. Its severity comes from observed data theft and extortion attempts, not from a technical exploit.


#CloudAccountTakeover #Vishing #SocialEngineering #IdentitySecurity #MultifactorAuthentication #DataExtortion