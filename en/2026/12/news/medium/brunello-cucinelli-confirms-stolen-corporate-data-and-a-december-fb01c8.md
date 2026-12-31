# Brunello Cucinelli Confirms Stolen Corporate Data and a December 30 Ransom Demand

![Brunello Cucinelli Confirms Stolen Corporate Data and a December 30 Ransom Demand](http://cms.therecord.media/uploads/brunello_cucinelli_0641ef1e89.jpg)

## What happened and when

Brunello Cucinelli, the Milan-listed luxury fashion house known for high-end cashmere, confirmed that attackers stole corporate data from its systems and issued a ransom demand in exchange for not publishing the material. The company said the demand was received on **December 30**. The disclosure was reported at the end of December; the source's publication metadata and the December dates cited in its body should be checked against the company's own filings before being used in any formal timeline.

The reported sequence is:

- **December 16** — Brunello Cucinelli initially disclosed a cyberattack involving a server that hosted its investor relations website.
- **December 21** — In a breach notification, the company confirmed that hackers had stolen personal information belonging to customers, job applicants and subscribers to its investor relations communications.
- **December 30** — The company received a ransom demand tied to the stolen data.
- **Days after** — The company says it detected additional security incidents and attempted intrusions, and that it suspects these involved the use of artificial intelligence tools.

Despite containment efforts, the company confirmed that corporate files were exfiltrated. It said it is investigating whether the event is connected to a breach disclosed earlier in December, when a ransomware group claimed to have stolen data from four major Italian luxury brands, naming Gucci, Prada and Loro Piana among them.

## Affected systems and users

No product, version or software component has been identified in the reporting, and there is no CVE associated with this incident. The affected surface is organisational rather than a specific piece of software:

- A server hosting the investor relations website, named in the December 16 disclosure.
- Corporate file stores from which data was taken.
- Three distinct populations of individuals whose data was confirmed compromised: retail customers, job applicants, and investor relations subscribers.

The company specified the categories of data involved: customers' names, delivery addresses, shipment tracking numbers, and order and invoice details; job applicants' personal information; and subscribers' professional and contact details. Brunello Cucinelli stated that credit card information, banking details and login credentials did not appear to have been compromised. That assessment is the company's own and has not been independently corroborated in the source.

The full extent of the breach is described as unclear, and the article notes that the stolen information likely also included personal data belonging to employees. The number of affected individuals has not been disclosed. For scale, Brunello Cucinelli operates more than 160 boutiques worldwide and employs more than 3,300 people.

## How it was detected and how the company responded

The source does not describe the detection mechanism behind the initial discovery, nor does it provide indicators of compromise or technical detail on the intrusion. What is confirmed is that the company investigated, attempted containment, and issued a formal breach notification on December 21 covering the three affected populations.

Brunello Cucinelli said it found no evidence that hackers had altered its data, and that production, logistics, sales and e-commerce operations continued to function normally. It did not disclose the amount of the ransom demand and did not identify the hackers behind the attack. The article notes the company had not responded to a request for comment at the time of publication.

## Confirmed versus unconfirmed

**Confirmed by the company:** corporate data was stolen; a ransom demand was received on December 30; personal data of customers, job applicants and investor relations subscribers was taken in the earlier incident; the named data categories; no evidence of data alteration; business operations unaffected; card data, banking details and login credentials did not appear compromised.

**Unconfirmed or suspected:**

- Whether the December 30 demand and the December 16/21 incident are the same intrusion. The company says it is investigating a possible link.
- Whether the actor behind the earlier multi-brand claims — a group tracked as **Emperador** — is responsible for the Brunello Cucinelli theft. The company declined to identify the hackers.
- The company's suspicion that artificial intelligence tools were used in the recent attempted intrusions. The source gives no detail on what was observed; this is a victim-side hypothesis, not a technical finding.
- The likely involvement of employee personal data, which the article describes as probable but which has not been confirmed.
- The ransom amount and the number of affected individuals, neither of which has been disclosed.

## Threat actor context

Earlier in December, Brunello Cucinelli and fellow Italian luxury house Loro Piana launched investigations after a ransomware group known as **Emperador** claimed to have stolen data from major fashion brands and demanded a combined ransom of about **$1.6 million**. Emperador is described as a relatively new ransomware operation active since at least August, with more than 70 claimed victims.

According to research by Symantec cited in the reporting, Emperador operates a ransomware-as-a-service business, supplying other cybercriminals with malware capable of encrypting corporate files, deleting backups and disabling security protections. The malware is reportedly designed to avoid encrypting computers configured for Russia, Ukraine and 10 other former Soviet countries — a common geofencing trait that offers weak, easily spoofed signal about actor origin.

Importantly, the source does not establish that Emperador carried out the Brunello Cucinelli theft or sent the December 30 demand. The connection remains an open question in the company's investigation.

## What the reporting does not establish

Several material questions remain unanswered in the source: the initial access vector; whether any encryption occurred or was contained; the identity of the actor behind the December 30 demand; the ransom amount; the number of affected individuals; whether the December 16/21 incident and the December 30 demand are one campaign; and what, specifically, prompted the company's suspicion of AI-assisted intrusion attempts. None of these gaps should be filled by inference.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=brunello-cucinelli-confirms-stolen-corporate-data-and-a-december-fb01c8)

#Brunello_Cucinelli #ransomware #data_breach #Emperador #luxury_retail #double_extortion