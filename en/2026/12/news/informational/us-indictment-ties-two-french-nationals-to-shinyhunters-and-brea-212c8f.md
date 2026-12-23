# US Indictment Ties Two French Nationals to ShinyHunters and BreachForums v2

![US Indictment Ties Two French Nationals to ShinyHunters and BreachForums v2](us-indictment-ties-two-french-nationals-to-shinyhunters-and-brea-212c8f.png)

## Executive summary

The US Department of Justice has announced charges against two French nationals for their alleged participation in the ShinyHunters extortion group and for running the BreachForums cybercrime forum. According to reporting by BleepingComputer, the defendants are 23-year-old Adel Zohair El Mainy, who operated under handles including 'Yurosh' and 'ShinyHunters', and 27-year-old Rafael Lenoir, who used handles including 'Trihash' and 'Hollow'. Both were arrested in France in 2025 and also face prosecution there.

This is a law-enforcement and threat-actor story, not a vulnerability disclosure. There is no CVE, no affected product or version range, no patch and no indicator set attached to it. The intrusion vector described in court documents is credential compromise through phishing, not a software flaw. Defenders should read the item for what it says about the economics and durability of the data-extortion ecosystem, and not as an advisory requiring remediation.

## What the indictment alleges

A grand jury indictment charges each defendant with conspiracy and conspiracy to commit wire fraud; as reported, the counts carry statutory maximums of up to 10 and 27 years.

The alleged conduct falls into two periods. Between January 2020 and June 2021, the defendants are said to have worked with other ShinyHunters accomplices to enter victim networks using credentials obtained through phishing, take confidential data, and in some cases deface victim websites. The indictment identifies victims by category rather than by name — a US-based code hosting and development platform, a US-based business communication platform, and a US-based cloud computing service provider. Where ransoms were not paid, the stolen material was offered for sale on dark web forums and marketplaces including Empire Market and RaidForums; in May 2020 the group listed databases from more than twenty companies on RaidForums.

Acting U.S. Attorney Neil Floyd is reported as describing the two as key participants in a group that stole data and demanded ransoms from more than 60 companies, some in the Western District of Washington, and as stating that El Mainy subsequently adopted ShinyHunters as a personal moniker and continued extorting victims between 2023 and 2025.

The second period centres on BreachForums v2, which the defendants allegedly helped establish in June 2023. The forum is said to have grown to more than 292,000 members by March 2025 and to have served as a venue for buying and selling stolen databases and credentials, commissioning hacking services, and trading malware and intrusion tooling. El Mainy allegedly presented himself as the forum's owner under the ShinyHunters name, while Lenoir allegedly acted as an administrator under the 'Hollow' handle; both are said to have drawn income from membership upgrades, credits and transactions in stolen data.

Between July 2023 and June 2025, El Mainy is accused of targeting at least 30 victim organizations, demanding more than $30 million in ransom and receiving more than $6.9 million in return for undertakings to destroy or return stolen data.

## The deception allegations matter most for defenders

The indictment alleges a pattern of misrepresentation that ran in three directions at once. Stolen data was sometimes retained after payment was received. Attacks actually carried out by other hackers or criminal groups were presented as ShinyHunters operations. El Mainy is said to have kept a larger share of ransom payments than agreed and to have understated receipts to accomplices.

The operational lesson is narrow and uncomfortable: an attacker's assurance that data has been deleted is not evidence that it has been. Victim organizations and their advisers routinely record such assurances in negotiation records and settlement terms, and this case illustrates why those statements should be treated as unverified claims rather than as a control that has been satisfied.

The indictment also alleges advance planning for arrest. El Mainy is said to have expected detention and to have shared access to accounts operating under the ShinyHunters name so that activity would continue after his arrest, in the hope that overlapping activity would cast doubt on whether investigators had identified the person behind the persona.

## Law enforcement action and its limits

In October 2025 the FBI seized the BreachForums domain Breachforums.hn, which ShinyHunters had used as a data-leak extortion site, together with database backups going back to 2023 and archived databases from earlier iterations of the forum. The seizure banner shown in reporting is a familiar marker of infrastructure takedown.

Two limits should temper any conclusion that the problem has been closed. First, arrests and seizures remove individuals and infrastructure, not demand; the market for stolen credentials and access has repeatedly reconstituted after comparable disruptions. Second, the indictment itself alleges that attribution was deliberately muddied — attacks by unrelated actors were labelled ShinyHunters. Claims by third parties that a particular breach is the work of ShinyHunters should therefore be assessed as unverified assertions in a crowded and sometimes opportunistic marketplace for attention.

## What is not established

The supplied reporting is truncated mid-sentence while describing further charges against El Mainy, so the complete charge set cannot be stated here. Plea status, trial scheduling, sentencing outcomes and the French proceedings are not addressed in the available material. The victim organizations are not named, and inferring their identities from the categorical descriptions would be speculation. There are no indicators of compromise, no malware family names, no file hashes and no infrastructure list beyond the seized domain.

## Exposure question for most organizations

The relevant question for an organization reading this is not which software version it runs, because no vulnerability is identified. It is whether credentials belonging to its users or customers circulated in the 2020–2021 thefts, or were traded on BreachForums v2 between 2023 and 2025. That question cannot be answered from this source; it requires checking breach-corpus exposure for the organization's domains and reviewing authentication logs for logins made with credentials known to be compromised.

## Expert insight

The most consequential detail in this indictment is not the dollar figure or the membership count — it is the description of the entry point. Credentials harvested by phishing, reused to access victim systems, followed by exfiltration, defacement as leverage and extortion with dark-web sale as the fallback. That is a monetization-optimized intrusion model that requires no novel exploit and no zero-day. It scales because password-only access to remote services still exists at scale, and because a marketplace with hundreds of thousands of members lowers the transaction cost of converting stolen data and access into revenue.

For defenders, the implication is that the criminal infrastructure layer, not the exploitation technique, is what law enforcement can most readily attack — and what defenders can least directly influence. What defenders do control is the input: phishing-resistant authentication, detection of logins performed with credentials that appear in third-party breach corpora, and monitoring for the bulk retrieval patterns that precede extortion. The case also argues for treating attacker deletion claims as an unresolved fact in incident records, because a prosecution exhibit may one day show otherwise.

## Bottom line

An enforcement action against alleged operators of a major criminal marketplace and extortion brand. Informational severity: nothing to patch, no affected product, no indicators, and no quantitative exploitability assessment. Its value is contextual — it documents the persistence of a persona, the economics of a large stolen-data forum, and the unreliability of paid-for deletion promises.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=us-indictment-ties-two-french-nationals-to-shinyhunters-and-brea-212c8f)

#ShinyHunters #BreachForums #credential_theft #data_extortion #cybercrime