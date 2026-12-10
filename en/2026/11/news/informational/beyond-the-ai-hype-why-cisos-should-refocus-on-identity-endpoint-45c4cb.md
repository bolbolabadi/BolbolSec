# Beyond the AI Hype: Why CISOs Should Refocus on Identity, Endpoints, and Recovery

![Beyond the AI Hype: Why CISOs Should Refocus on Identity, Endpoints, and Recovery](https://www.picussecurity.com/hubfs/picus-thought-CISOs-4hings-over-AI-blog-preview-24nov%20(1).png)

AI has become the dominant narrative in cybersecurity conversations. Security vendors describe attackers as operating with nation-state capabilities, while automated and agentic frameworks such as ARTEX and CAIRN are presented as a fundamental change to the threat landscape. There is substance behind the attention: automation can improve attacker speed, scale, and adaptability.

But AI’s visibility in the attack chain does not make it the most useful lens for every security decision. A CISO facing a finite budget cannot treat every new CVE, offensive framework, or technical demonstration as an equally urgent reason to redirect resources. The more consequential question is whether the security program addresses the paths attackers actually use against the organization.

## CVE volume is not the same as risk

The article cites VulnCheck as counting 100,222 CVEs published during the year through November 13, while CISA added 297 vulnerabilities to its KEV catalog during the same period. It also describes Microsoft’s November 2026 Patch Tuesday as covering 1,094 CVEs, with only one reportedly exploited in the wild at release.

Those figures illustrate why disclosure totals are a poor prioritization metric. A large stream of CVEs naturally includes vulnerabilities that have no path to the affected asset, are not exposed to hostile actors, or have never been observed in exploitation. Conversely, an older vulnerability can remain operationally important when it is reachable and useful for privilege escalation or lateral movement.

The supplied context does not provide the CVE ID, affected builds, or patch details for the reported Outlook spoofing issue, so it cannot support product-level remediation analysis. The broader lesson remains: vulnerability management should rely on confirmed exploitation, external exposure, reachability, privilege impact, and business consequence rather than publication counts alone.

## AI changes attacker tempo more than attacker tradecraft

The source says the FBI issued an advisory concerning ARTEX on November 13 and describes agentic offensive frameworks as tools that can choose actions with limited human direction. Their importance should not be dismissed. They can lower operational friction and allow more repeated or adaptive activity than earlier automation.

Their techniques, however, are not automatically novel. The source says they rely heavily on established methods for which defenders already have controls, mitigations, and detections. In practical terms, AI may accelerate credential attacks, phishing, valid-account use, vulnerability exploitation, privilege escalation, and lateral movement without replacing the need to understand and interrupt those techniques.

That distinction matters for procurement and planning. Replacing a mature defensive capability merely because an attacker has wrapped it in an AI interface can produce cost without proportional risk reduction. AI-enabled execution is still most likely to succeed where identity protections, endpoint telemetry, configuration hardening, and recovery controls are weak.

## Exploitation is only one route to initial access

The article cites initial-access data from Mandiant’s 2026 M-Trends report, Microsoft IR data from MDDR, and the Q3 Talos report for 2026. Exploitation represented initial access in 32%, 24%, and 33% of the respective incident populations. In other words, the source characterizes at least two-thirds of those observations as beginning through something other than exploitation.

These percentages come from separate datasets and methodologies, so they should not be combined into a universal incident rate. They still provide a useful corrective to vulnerability-centered thinking: many compromises begin with identities, social interaction, or exposed systems rather than a newly disclosed flaw.

The source further reports that most exploit-related detections in Microsoft’s MDDR 2026 involved well-known CVEs disclosed years earlier, particularly in network-exposed services. Zerologon, described as a 2020 flaw, accounted for 58% of exploit-related detections and was presented as a means for attackers already inside a network to take over Active Directory domain controllers. That is a post-compromise threat model, not evidence that every environment faces unauthenticated exploitation. It reinforces the need to harden directory services and limit an attacker’s ability to move after gaining an initial foothold.

## Identity is the recurring pressure point

Identity-focused activity appears throughout the evidence cited in the source. Password spraying reportedly accounted for more than 99% of cloud initial-access attempts observed by Microsoft. In Microsoft Defender Experts data, user interaction with attacker-controlled content followed by login with valid accounts accounted for more than half of initial-access activity.

The source also highlights social engineering beyond email. Voice phishing rose to second place in Mandiant’s data at 11%, while email phishing declined from 14% to 6%. The operational implication is straightforward: a program focused primarily on email filters may miss attempts conducted by telephone, through help-desk conversations, or through other channels where users can be persuaded to disclose information, approve an action, or authenticate.

Valid credentials also create a detection challenge because suspicious activity can resemble normal work. Password spraying, impossible-travel alerts, unusual token use, and sign-ins from unfamiliar contexts need to be evaluated in context. Identity protection therefore requires both preventive controls, such as phishing-resistant MFA, and analytics capable of recognizing abuse of legitimate accounts.

## The fundamentals remain the durable investment

The article’s core recommendation is not to ignore AI, but to avoid allowing it to displace foundational controls. The cited baseline includes:

- Phishing-resistant MFA for identities.
- EDR coverage for every device.
- A clean and properly protected Active Directory environment.
- Isolated backups with tested restoration.
- Defenses against password spraying and valid-account misuse.
- Strong help-desk identity-verification procedures.
- User-execution and phishing protections spanning email and voice channels.
- Remediation of known vulnerabilities in network-exposed services.

These measures may appear familiar because they are foundational. Their continued relevance is a feature, not a weakness. They address the credential-centric, human-assisted, and post-compromise behavior described in the incident data, while also improving resilience to AI-assisted operations.

## Local incident history is the most relevant baseline

Industry reports are useful for identifying broad patterns, but they do not automatically match a particular organization’s threat profile, identity architecture, exposed services, or employee workflows. The source’s suggestion to examine how recent internal incidents began is especially relevant.

An organization can use its own incident and detection history to identify recurring paths, such as password spraying against a particular application, valid-account anomalies in Microsoft 365, voice-based social engineering, help-desk impersonation, or post-compromise Active Directory activity. Those observations can then inform control investment and validation efforts without pretending that aggregate percentages are a substitute for local evidence.

## AI deserves a measured response

AI-enabled offensive frameworks are strategically important, but the supplied evidence does not establish a new category of vulnerability or a product-specific technical weakness. The correct response is not to dismiss AI or rebuild the entire security program around it. It is to test whether existing controls withstand automation, improve visibility into identity and endpoint behavior, and ensure that attackers cannot turn a successful phishing attempt or credential leak into domain control or irreversible business disruption.

This is ultimately a prioritization argument. Security leaders should direct resources toward the vulnerabilities and control failures that are reachable and consequential, rather than equating novelty with risk. The durable advantage comes from an environment where phishing-resistant authentication, complete endpoint coverage, hardened directories, monitored valid-account activity, and recoverable backups make automation less profitable.


#CISO #ArtificialIntelligence #IdentitySecurity #VulnerabilityManagement #PhishingResistance #Cybersecurity