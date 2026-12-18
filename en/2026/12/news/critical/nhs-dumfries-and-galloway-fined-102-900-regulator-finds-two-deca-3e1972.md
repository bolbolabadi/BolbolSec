# NHS Dumfries and Galloway Fined £102,900: Regulator Finds Two Decades of Patient Data Stolen via Basic Security Failures

![NHS Dumfries and Galloway Fined £102,900: Regulator Finds Two Decades of Patient Data Stolen via Basic Security Failures](http://cms.therecord.media/uploads/Dumfries_and_Galloway_Royal_Infirmary_6f6ddbfb97.jpg)

## What happened and when

The Information Commission — the regulator formerly known as the Information Commissioner's Office — announced on Wednesday that it has fined NHS Dumfries and Galloway £102,900 (about $131,344) over what it described as "egregious" data protection failings connected to a ransomware-style data theft operation carried out by the INC Ransom cyber extortion group.

The intrusion began in **February 2024**, according to the regulator's penalty notice. Cybercriminals entered the health board's network through a virtual private network (VPN) using valid credentials belonging to an account that, by the board's own policy, should not have had remote access enabled. Two auditors had already warned the board in the preceding months about security shortcomings.

The National Crime Agency (NCA) alerted the board two days after the initial intrusion, but staff and external responders struggled to identify the malicious activity. The board did not detect the attacker activity for more than seven days.

A second intrusion followed on **14 March 2024**, when the attackers copied the Active Directory database. Investigators concluded that the files were most likely taken to crack passwords offline. The regulator found no evidence that the same actors carried out both attacks, though the board noted that credentials stolen during the first intrusion likely enabled the second.

After NHS Dumfries and Galloway refused the extortion demand, the attackers published 7.1 million of the more than 8.7 million stolen files online, a step the board's chief executive confirmed in May 2024.

## Affected systems and data

The affected surface was organisational rather than a specific product or version. It included:

- **The remote access VPN**, which did not require multifactor authentication.
- **Microsoft Active Directory**, whose database was exfiltrated during the March 2024 intrusion.
- **A network drive holding a backup** covering up to 459,254 patients — everyone recorded by the health board since 2004 or 2005 — including 78,913 people who had since died.

In total, the breach affected **at least 474,741 people**, more than triple the population of the region served. Attackers stole **4.7 terabytes** of data and uploaded it to the commercial file-hosting service MEGA, then covered their tracks.

The exposed file categories were unusually sensitive for a healthcare incident:

- Children's mental health records
- Genetic test results
- Sexual health information
- Copies of passports and driving licences
- National Insurance numbers, the British equivalent of U.S. Social Security numbers
- Home addresses
- Confidential workplace investigation records

## How it was detected

Detection in this case was a combination of external warning and delayed internal discovery. The NCA notified the board two days after the initial breach, but the health board's own staff and external responders struggled to identify the malicious activity, and it took more than seven days for the intrusion to be detected.

Critically, software capable of raising the alarm had already been purchased by the health board as part of a national contract in February 2024 — with installation due only days after the attackers had already gained access. Once installed, the tool did detect the second attack on 14 March 2024. The regulator also found the board lacked effective monitoring systems capable of detecting large-scale data theft, and had granted too many accounts extensive access rights.

## The regulator's findings

The Information Commission found that NHS Dumfries and Galloway had been negligent in protecting personal information and had violated data protection law for nearly six years, beginning when the General Data Protection Regulation (GDPR) took effect. Specifically, the regulator identified:

- Permission for passwords as short as **five characters**.
- No blocking of common passwords.
- Account lockout of only **one minute** after five failed login attempts.
- No multifactor authentication for remote access.
- No multifactor authentication for administrator accounts.
- Excessive access rights granted to too many accounts.
- A lack of effective monitoring capable of detecting large-scale data theft.
- Two prior auditor warnings that were not acted upon.

Because the Information Commission only issues fines against public bodies in the most serious cases, the penalty signals a serious-case determination. The board admitted the violations and agreed not to appeal.

"Behind every piece of information stolen in this attack is a person who trusted the NHS to keep their details safe," said David Doodson, interim head of investigations at the regulator. "For many, that included deeply sensitive information about their physical and mental health, which they would never expect to see exposed online."

## Confirmed versus suspected

**Confirmed by the regulator:** the February 2024 VPN entry using valid credentials for an account that should not have had remote access; the absence of MFA on remote access and on administrator accounts; five-character password policy and a one-minute lockout; the March 2024 exfiltration of the Active Directory database; a 4.7 terabyte theft uploaded to MEGA; the publication of 7.1 million of more than 8.7 million files after the ransom demand was refused; the affected population of at least 474,741; and the £102,900 fine.

**Not established:** the regulator found no evidence that the same hackers carried out both the February and March intrusions. The board's position is that credentials stolen in the first intrusion likely enabled the second — a plausible link rather than an attribution finding. The likely purpose of the stolen Active Directory files, as stated by investigators, was offline password cracking.

No figure for wider downstream harm — identity fraud, secondary victimisation or remediation cost — has been published in the material available, so none is stated here.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=nhs-dumfries-and-galloway-fined-102-900-regulator-finds-two-deca-3e1972)

#NHS_Dumfries_Galloway #Ransomware #Data_Breach #Multifactor_Authentication #Healthcare_Security #GDPR