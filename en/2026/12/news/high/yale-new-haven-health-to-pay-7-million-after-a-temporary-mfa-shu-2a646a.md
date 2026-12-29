# Yale New Haven Health to Pay $7 Million After a Temporary MFA Shutdown Opened the Door to a 5.83-Million-Patient Breach

![Yale New Haven Health to Pay $7 Million After a Temporary MFA Shutdown Opened the Door to a 5.83-Million-Patient Breach](http://cms.therecord.media/uploads/Yale_New_Haven_Hospital_1_a8b733c22b.jpg)

## What happened

Yale New Haven Health, an academic health system, has agreed to pay **$7 million** and to restructure its cybersecurity practices under a settlement announced jointly by the attorneys general of **New York, Connecticut and Massachusetts**. The action follows a breach disclosed in connection with **March 2025** that exposed data belonging to approximately **5.83 million people** — described in the announcement as "nearly six million."

According to the attorneys general, the intrusion did not hinge on a software flaw. New York Attorney General **Letitia James** alleged that a firewall engineer temporarily disabled the **multifactor authentication (MFA)** protecting the organization's **virtual private network** in **October 2024**. Before that point, the actor had repeatedly failed to get in. James's office said the attacker persisted over the course of a year, cycling through **28 different IP addresses** and credentials tied to **561 compromised accounts**.

Once MFA was out of the way, the actor gained access. Within two days, according to the press release, the intruder moved across the network, compromised several user accounts and installed ransomware that encrypted **20 different servers**.

### Timeline as described in the source

| When | What |
|---|---|
| October 2024 | A firewall engineer allegedly deactivates MFA protecting the health system's VPN |
| Over the preceding period | Repeated failed access attempts from 28 IP addresses using credentials from 561 compromised accounts |
| March 2025 | Breach date associated with the exposed patient data |
| Within two days of access | Lateral movement, multiple account compromises, ransomware encryption of 20 servers |
| Monday (announcement) | Settlement of $7 million plus mandated security reforms disclosed by the three-state coalition |

The source does not precisely reconcile the sequence between the year of failed attempts, the October 2024 MFA change and the March 2025 breach date, and it does not state how long the actor operated inside the network before the ransomware deployment. The published timestamp on the source item is inconsistent with the timeline it describes and should be treated as unreliable metadata rather than as evidence about the incident.

## Affected systems and users

- **Patients:** approximately 5.83 million individuals, based on the figure cited in the attorneys general's announcement.
- **Data categories named:** demographics, Social Security numbers, names, dates of birth, addresses, phone numbers and email addresses. The announcement also references a "numerical flag used to identify cancer patients for various healthcare and legal reporting purposes."
- **Infrastructure:** the health system's own VPN, which was protected by MFA at the firewall, and 20 servers encrypted by ransomware.

No VPN vendor, firewall vendor, product name, firmware version or third-party software component is identified in the source, and none should be inferred. The 561 compromised accounts are not attributed to any specific platform.

## How it was detected

The source does not describe how or when the intrusion was detected, nor does it state the length of the window between initial access and discovery. The encryption of 20 servers would necessarily have been visible to the organization, but the material does not confirm that ransomware was the detection trigger, and no other detection mechanism is named. This gap matters: a year of failed authentication attempts across 28 IP addresses is exactly the kind of distributed pattern that per-IP thresholds tend to miss, and the source gives no indication that those attempts were correlated or alerted on.

## Response

According to the source, Yale New Haven Health says it addressed the incident in collaboration with state and federal law enforcement and regulators. A spokesperson stated that the health, safety and privacy of patients are central to the organization's mission, that **all impacted patients were notified**, and that at no point did the incident compromise its ability to provide patient care. The spokesperson also said the system remains committed to safeguarding patient information and maintaining the trust of the communities it serves.

The settlement itself sets out the remediation obligations:

- Establish a "comprehensive" information security program.
- Train employees.
- Conduct annual security assessments for the next five years.
- Stand up a formal incident response plan.
- Implement safeguards covering password management, segmentation, penetration testing, intrusion detection, authentication controls and encryption.

## Confirmed versus alleged

**Confirmed by the source:** the existence and value of the settlement ($7 million); the three states involved; the reform mandates listed above; the health system's public statement, including patient notification and the assertion that care delivery was unaffected.

**Alleged by the attorneys general, as reported:** that a firewall engineer temporarily turned off VPN MFA in October 2024; that the actor used 28 IP addresses and credentials from 561 compromised accounts over roughly a year; that the actor traversed the network and compromised several accounts within two days; that ransomware encrypted 20 servers; and the specific categories of patient data exposed. The source does not indicate whether the health system admitted these allegations as part of the settlement, so they should be treated as the regulators' account.

**Not established in the source:** the identity or affiliation of the attacker; the ransomware family; whether extortion demands were made or paid; how the 561 credentials were originally obtained (phishing, infostealer logs, credential stuffing or third-party compromise); whether any unpatched vulnerability played a role; and whether notification obligations exist beyond the three states named.

## Reading the incident for what it is

This is a governance and control-failure case, not a vulnerability disclosure. There is no CVE, no vendor advisory and no patchable component, which is why it yields no indicators or signatures for detection engineering. Its value lies elsewhere: it is a documented example of MFA availability becoming a single point of failure, and of a credential-based intrusion that succeeded only because a maintenance exception removed the one control standing between an attacker and a flat internal network.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=yale-new-haven-health-to-pay-7-million-after-a-temporary-mfa-shu-2a646a)

#Yale_New_Haven_Health #healthcare_breach #MFA_bypass #ransomware #incident_response #data_privacy