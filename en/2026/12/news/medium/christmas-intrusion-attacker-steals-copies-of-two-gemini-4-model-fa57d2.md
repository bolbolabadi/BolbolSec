# Christmas Intrusion: Attacker Steals Copies of Two Gemini 4 Models From Google Testing Environment

![Christmas Intrusion: Attacker Steals Copies of Two Gemini 4 Models From Google Testing Environment](http://cms.therecord.media/uploads/Google_1_86308e03b0.jpg)

## What happened, and when

According to a report published by The Record on December 29, 2026, an intruder accessed a Google testing environment on Christmas Eve and Christmas Day and exfiltrated copies of two artificial intelligence models: **Gemini 4 Hydrogen** and **Gemini 4 Carbon**. Google described the entry point as "a vulnerability involving a Google employee credential" and disclosed the matter on Monday, per the report.

The same report states that Alphabet, Google's parent company, also reported the incident on an 8-K form with the U.S. Securities and Exchange Commission. The company did not name the attacker, did not describe the vulnerability, and did not say whether AI hacking tools played any role.

This is an incident report rather than a vulnerability disclosure. No CVE identifier, affected build number, patch reference, or indicator of compromise appears in the source material, and Google has not published a technical advisory describing the flaw.

## Affected systems and users

- **Gemini 4 Hydrogen** — described in the report as publicly available, having been rolled out in November.
- **Gemini 4 Carbon** — also described as publicly available and rolled out in November.
- **The testing environment** — the specific internal system from which the model copies were taken. Google has not described its architecture, its segmentation, or which teams or services had access to it.

On exposure to customers, Google's statement is unambiguous: "There are no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data." The company further stated that it has "seen no indication that the perpetrator accessed our other models — including our unreleased, next-generation offerings," and that "our products and operations continue to operate normally."

Because both affected models are publicly available, the report does not indicate that any user-facing service was taken offline or degraded. No information has been published about how many employees, teams, or systems were implicated in the credential path that was abused.

## How it was detected

The source does not describe the detection mechanism. It does not state whether the intrusion was caught by identity anomaly detection, egress monitoring, artifact-store alerting, an internal report, or a third party. The only related statement is Google's assertion that "our security teams blocked the attacker's access to the testing environment."

The report also does not establish the sequence between containment and exfiltration. Because the source describes copies of the models as having been stolen, the disclosure indicates that data left the environment at some point; the timeline relative to the blocking action is not public.

## Response

Confirmed elements of the response, as reported:

1. Google's security teams blocked the attacker's access to the testing environment.
2. Google says it is working with law enforcement to investigate the incident.
3. Alphabet filed an 8-K form with the SEC, giving the incident a formal material-event disclosure trail.
4. Google stated an intent to keep collaborating with other AI companies, saying it will "keep doing our part by sharing threat intelligence, coordinating with partners, restricting misuse, strengthening our defenses, and helping to raise the bar across the industry."

The report does not indicate whether the employee credential at the center of the incident has been rotated, whether the employee or employees involved have been identified, whether any access controls have been changed, or whether the stolen artifacts have been recovered or otherwise neutralized.

## Confirmed versus unconfirmed

**Confirmed by Google, per the report:**

- An intruder accessed a testing environment on Christmas Eve and Christmas Day.
- Copies of Gemini 4 Hydrogen and Gemini 4 Carbon were stolen.
- The entry point involved a vulnerability tied to a Google employee credential.
- Access to the testing environment was blocked.
- No signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data were found.
- No indication that other models, including unreleased next-generation offerings, were accessed.
- Products and operations continue to operate normally.
- The company is working with law enforcement.

**Not disclosed or unconfirmed:**

- The identity, affiliation, or motive of the attacker.
- The technical class of the vulnerability — whether it was a software defect such as a broken access control or privilege escalation, a compromised credential obtained through phishing, session theft or infostealer malware, or an excessive-entitlement design issue. The source does not disambiguate these, and no CVE has been assigned.
- Whether multi-factor authentication or conditional access controls were defeated.
- Whether AI-assisted tooling was used in the intrusion.
- Dwell time, the volume of data taken, and whether anything beyond model artifacts was exfiltrated.
- Whether the stolen checkpoints are identical to the publicly available models or differ in configuration or tuning.
- Whether any customers, partners, or downstream users are affected in ways not covered by the company's statement.

## Why timing and target selection matter

Two contextual details are analytically notable, though neither is confirmed as intentional. First, the activity spanned Christmas Eve and Christmas Day, a period when many organizations run reduced security-operations staffing — consistent with deliberate targeting of a low-oversight window, but that is inference rather than a stated fact. Second, the target was a **testing environment** rather than production. Pre-production environments frequently carry looser network segmentation, broader service-account permissions, and less mature logging than production systems. The source does not describe Google's specific controls in that environment.

What the report does not suggest is equally relevant: there is no indication of a model-level attack, prompt-injection path, supply-chain compromise, or exploitation of the model-serving stack itself. The described entry vector is conventional identity-centric access abuse against an internal system.

## What remains unresolved

The largest open question is whether the underlying issue is an internal-only entitlement or configuration problem, or a product defect that could affect customers of Google Cloud, Workspace, or other services. Google's characterization — "a vulnerability involving a Google employee credential" — does not settle this, and the absence of a CVE means downstream defenders have nothing to patch or detect against. If a CVE is later issued for a flaw reachable by customer credentials, the impact profile of this incident would change substantially.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=christmas-intrusion-attacker-steals-copies-of-two-gemini-4-model-fa57d2)

#Gemini #credential_compromise #AI_security #model_theft #incident_response