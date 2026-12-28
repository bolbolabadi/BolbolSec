# French Law Firm Darrois Villey Maillot Brochier Confirms Cyberattack After Anubis Claims Nearly a Terabyte of Stolen Data

![French Law Firm Darrois Villey Maillot Brochier Confirms Cyberattack After Anubis Claims Nearly a Terabyte of Stolen Dat](http://cms.therecord.media/uploads/Briefcase_b22e074260.jpg)

## What happened

Darrois Villey Maillot Brochier (DVMB), a Paris-headquartered independent business law firm, confirmed over a weekend that it had been the target of a cyberattack. The confirmation took the form of a cybersecurity notice published on the firm's own website, in which DVMB said it was working to resolve the incident and described the protection of client data and professional confidentiality as its top priorities.

The disclosure followed a claim by the ransomware and data-extortion group Anubis, which had posted its allegation two days earlier, on the Thursday preceding the notice. According to reporting on the incident, Anubis asserted that it had taken close to one terabyte of data, including documents related to criminal proceedings, confidential commercial contracts, financial transactions, and mergers and acquisitions, and threatened to publish the files on December 29.

The report carrying these details is dated December 28, which would place the group's stated publication deadline roughly one day out at the time of publication — an unusually short window that reads as pressure rather than as an invitation to negotiate.

## Affected systems and users

No product, vendor, version range or patch level is implicated. This is an organizational intrusion against a single law firm's IT estate, not a software defect with a remediation path.

The population at risk is defined by confidentiality rather than by technology. DVMB is described as one of France's leading independent business law firms, with practices spanning mergers and acquisitions, corporate litigation, financial transactions and high-profile criminal cases. Publicly reported clients named in the source include the luxury group Kering — parent of Gucci and Saint Laurent — and Telegram founder Pavel Durov, who was arrested in France in August 2024 and placed under formal investigation over allegations concerning his messaging platform.

The source explicitly states that it is unclear what role DVMB played in Durov's legal proceedings and whether any documents relating to that case were compromised. That question is unanswered, not answered in the negative.

For a practice built around M&A, transactional work and criminal defense, the categories Anubis claims to hold map directly onto attorney-client privilege and, in the deal context, onto market-sensitive information. The source does not quantify any of this, does not confirm that the described material exists, and does not indicate whether the firm's operations were disrupted.

## How it was detected

The source does not say how or when the intrusion was discovered, and no detection mechanism is described. The incident became publicly known through two channels: the extortion group's own claim, and the firm's subsequent cybersecurity notice. Whether the firm detected anomalous activity internally, was alerted by a third party, or learned of the matter from the attackers' public post is not disclosed.

No technical indicators are provided — no domains, file hashes, cryptocurrency wallet addresses or leak-site URLs appear in the reporting.

## The response

Confirmed actions by the firm, per the source:

- Publication of a cybersecurity notice on its website stating that it was working to resolve the incident.
- Direct outreach to clients, which the firm described in comments to French media.
- Filing of a criminal complaint.
- A public warning that unidentified individuals had been impersonating the firm's partners in attempts to obtain information or to induce recipients into signing documents.
- A refusal to provide further detail beyond those statements.

Confirmed actions by authorities:

- The Paris prosecutor's office confirmed to local media that a criminal investigation is underway.

The source does not mention regulatory notification, the involvement of France's data protection authority, contractual notification obligations, credit monitoring, ransom negotiation, or any statement about whether payment was demanded, discussed or refused. The firm's own account of contacting clients directly is the only remediation step described.

## Confirmed versus claimed

Keeping the two categories apart matters here, because the most dramatic numbers in circulation originate with the alleged attacker.

**Confirmed by the firm or by authorities:**

- A cyberattack occurred and the firm is responding to it.
- A criminal complaint was filed and a criminal investigation is open.
- Partners of the firm are being impersonated in approaches to third parties.

**Claimed by Anubis, not confirmed by the firm:**

- That approximately one terabyte of data was taken.
- That the material includes documents from criminal proceedings, commercial contracts, financial records and M&A files.
- That the files would be published on December 29.

**Explicitly unknown:**

- Whether client data was in fact exfiltrated — the firm has not publicly confirmed data theft.
- Whether the intrusion is attributable to Anubis, beyond the group's self-claim.
- How the attackers obtained initial access, how long they were present, and what tooling they used.
- Whether encryption was deployed, as opposed to data theft followed by a disclosure threat. The "ransomware" label derives from the group's classification and its extortion threat, not from any disclosed encryption event.
- The authenticity of any documents Anubis may hold, and the true volume of any data taken. Neither has been independently verified.
- Whether files were in fact published on December 29; the reporting does not state the outcome of that deadline.
- Whether the partner-impersonation attempts are connected to the intrusion. The source does not link them, and a shared actor should not be assumed without evidence.
- What role, if any, DVMB played in the Durov proceedings, and whether related material was affected.

## What is known about Anubis

The source characterizes Anubis as a financially motivated ransomware and data-extortion operation that emerged in early 2025. Security researchers have linked the group to an earlier operation called Sphinx and have suggested possible ties to the Russian-speaking cybercriminal ecosystem, though the identities and locations of its operators remain unknown.

In a report published in November, cybersecurity firm Symantec stated that Anubis had claimed about 96 victims over the preceding year, roughly half of them based in the United States. Previously alleged targets named in the source include Disneyland Paris, healthcare providers and other law firms.

No tooling, infrastructure, leak-site mechanics, negotiator behavior or affiliate structure is described in the available material, so nothing here supports detection engineering or signature development.

## Why the impersonation warning stands out

The firm's warning that its partners are being impersonated is the most operationally significant technical detail in the disclosure. Partner impersonation following a breach is a recognized pattern for converting stolen mailbox content, signatures and document templates into follow-on fraud — extracting additional information from clients, or obtaining signatures on documents the firm never issued.

The timing is notable: the impersonation warning was issued alongside the attack disclosure, which suggests either opportunistic exploitation of the publicity or a continuation of activity that predates it. The source establishes neither, and the distinction is not academic — if genuine documents and authentic letterhead are in hostile hands, the credibility of a fraudulent request rises considerably.

For counterparties, that creates a concrete authentication problem: any instruction purporting to come from the firm requires independent verification through a channel known before the incident, not through the message that delivered it.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=french-law-firm-darrois-villey-maillot-brochier-confirms-cyberat-fe4bf1)

#Ransomware #Data_Extortion #Law_Firm_Breach #Anubis #Third_Party_Risk #Cybercrime