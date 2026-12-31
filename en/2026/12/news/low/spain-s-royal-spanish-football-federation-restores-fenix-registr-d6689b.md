# Spain's Royal Spanish Football Federation Restores Fenix Registration Platform After Cyberattack Ahead of Winter Transfer Window

![Spain's Royal Spanish Football Federation Restores Fenix Registration Platform After Cyberattack Ahead of Winter Transfe](http://cms.therecord.media/uploads/Spain_WC_557cb184e2.jpg)

## What happened

The Royal Spanish Football Federation (RFEF), the governing body for soccer in Spain and a member of FIFA and UEFA, has disclosed a cyberattack against **Fenix**, the digital platform it uses to register players and issue licenses. The disclosure was reported on December 31, 2026.

In its statement, the federation warned that users could experience temporary disruptions over the coming days as Fenix is brought back online gradually rather than switched on in one step. The RFEF did not say whether hackers had accessed personal information, did not identify who was behind the attack, and did not describe how the intrusion occurred — no mention of malware, ransomware, credential abuse or exploitation of the platform itself.

The federation said the incident was reported to Spain's data protection regulator and to other relevant authorities.

## Affected systems and users

The impacted asset is a single named application. Fenix is used by regional soccer federations and clubs across Spain to register players, coaches, referees and club officials, issue licenses, and carry out administrative work including match scheduling and disciplinary sanctions. It is a workflow-of-record system sitting between clubs, regional federations, the national federation and the professional league's registration process — not a fan-facing or marketing site.

The population whose records sit in the platform is substantial. Reporting on the incident cites the federation's annual equality report as recording approximately **1.13 million athlete licenses during the 2025–2026 season**. That figure describes the size of the potential data universe, not a confirmed exposure count, and it covers a completed season — the current licensing cycle may differ. The source explicitly states it is unclear how many individuals may be affected.

The data the platform is designed to hold is more sensitive than a generic "personal information" label suggests. According to the federation's licensing rules, a player applying for a first license must submit a copy of a national identity card or passport, and minors must provide authorization from a parent or legal guardian. Identity-document images and guardian-consent records for minors carry elevated consequences for fraud and impersonation, and attract distinct handling obligations under European data-protection rules. Whether any of this material was actually taken is unknown.

## How it was detected

The source material does not describe how the intrusion was discovered — whether through internal monitoring, a third-party report, or an extortion contact. No detection timeline, dwell time, or forensic provider is named. This is a material gap, because detection method often indicates whether an actor was present for hours or months.

## Response

Confirmed actions, per the reporting:

- The RFEF publicly disclosed the incident.
- It warned users of temporary disruptions over the coming days.
- It is restoring Fenix incrementally rather than all at once.
- It notified Spain's data protection regulator and other relevant authorities.

Incremental restoration is consistent with a cautious recovery where the integrity of restored data is not yet certain, since it allows validation before full exposure to users. The federation has not published any technical remediation detail — no credential resets, patching guidance, monitoring rules or third-party forensic findings.

On the operational side, Spanish sports publication Mundo Deportivo reported that continued disruption could complicate the registration of newly signed professional players, a process the federation handles in coordination with Spain's professional league, LaLiga. The country's winter transfer window opens on January 1. As of the report, no transfer delays and no match cancellations had been reported in connection with the attack.

## Confirmed versus unconfirmed

**Confirmed by the federation:** a cyberattack occurred; Fenix is affected; users may see disruption during a gradual restoration; the incident was reported to Spain's data protection regulator and other authorities.

**Not confirmed:** whether personal data was accessed or exfiltrated; who carried out the attack and why; the initial access vector; whether Fenix itself or an adjacent system was the entry point; whether any extortion demand was made; the current integrity of registration and disciplinary records; and how many people are affected. The RFEF has been silent on all of these points, and none should be inferred from the disclosure language.

## Wider context: football as a recurring target

The RFEF incident lands inside a documented pattern of cyber activity against the sport. Less than a month earlier, LaLiga disclosed a separate attack: in a statement published on December 11, the league said a hacker had infiltrated a technology platform providing digital services to the league and several Spanish clubs in November. LaLiga said it had since contained the attack but did not disclose how many fans were affected. **There is no confirmed connection between the two Spanish incidents.** Proximity in time and sector is a pattern observation, not attribution.

Elsewhere, FIFA confirmed in November that hackers had gained unauthorized access to some personal and business information stored on its systems, and Dutch police arrested a 35-year-old man suspected of hacking into the computer systems of Ajax. The French Football Federation disclosed a cyberattack in 2025, and the Dutch federation suffered a ransomware attack in 2023. Bologna FC and Paris Saint-Germain are named among European clubs targeted in recent years.

## What to watch

The most consequential open question is whether the LaLiga November intrusion and this event share infrastructure, credentials or a common supplier. A confirmed link would reframe two isolated sector incidents as a coordinated targeting pattern against Spanish soccer administration. Also unresolved: whether identity-document images and minors' records left the platform, which would change the regulatory and notification picture substantially.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=spain-s-royal-spanish-football-federation-restores-fenix-registr-d6689b)

#RFEF #Fenix_Platform #Football_Cybersecurity #Data_Protection #Spain