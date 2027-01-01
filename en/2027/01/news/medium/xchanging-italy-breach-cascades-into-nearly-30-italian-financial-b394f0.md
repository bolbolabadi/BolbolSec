# Xchanging Italy Breach Cascades into Nearly 30 Italian Financial Firms — What the Record Actually Shows

![Xchanging Italy Breach Cascades into Nearly 30 Italian Financial Firms — What the Record Actually Shows](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-09e90bfc27-Cyberattack-on-IT-Service-Provider-Hits-Nearly-30-Italian-Financial-Firms.webp/Featuredimage)

## What happened, and when

A cyber intrusion at **Xchanging Italy**, a shared IT services provider owned by **DXC Technology**, has been linked in reporting to the theft of personal data held on behalf of around 30 Italian financial firms. The reported compromise window is **late September to early October 2026**. Customer notifications, however, only began arriving at the end of the year: brokerage **Saxo SIM** issued its notice on **December 21**, and Reuters reported the wider picture on **December 30**, with the GBHackers write-up following on **December 31, 2026**.

That is a gap of roughly two to three months between the reported intrusion and public notification. According to a person familiar with the matter cited by Reuters, part of the delay came from discussions with Italy's data protection authority about whether the affected firms would issue a joint disclosure. The regulator ultimately decided against a joint announcement, the same person said.

The reporting is explicit about the limits of the public record. Reuters did not identify the attackers, did not describe how they gained access, and did not report whether ransomware was involved. Nothing in the available material establishes a root cause.

## Affected systems and users

The affected surface, as described, is the outsourced record-keeping and processing layer used by regulated financial entities — not the institutions' own production systems. Named organisations in the reporting include:

- **Xchanging Italy** — the shared IT services provider described as the locus of the intrusion; owned by **DXC Technology**.
- **Deutsche Bank** — its Italian operations are listed among the affected businesses. The bank declined to comment, and the reporting did not establish what data, if any, was taken.
- **Saxo SIM** — a brokerage whose December 21 notice said some current and former clients were affected. The stolen information included **addresses and social security numbers**. The broker stated that customer accounts and login credentials were not directly affected.
- **Eurizon** — Intesa Sanpaolo's asset management unit, which manages €419 billion in assets. It told customers that some personal data relating to **mutual fund holdings** had been stolen from a subcontractor of **Eurizon Capital SGR**. The notice reviewed by Reuters did not name the subcontractor.
- **Intesa Sanpaolo** — stated that its own systems had not been breached.

The data categories are not uniform across the disclosures. Saxo SIM described specific personal identifiers; Eurizon described information tied to fund holdings. The notices do not establish that the same categories of data were taken from every firm, nor what data — if any — was taken from Deutsche Bank's Italian operations. None of the disclosures established how many individuals were affected in total across the firms.

A separate detail worth holding carefully: Eurizon's notice referred to an unnamed subcontractor of Eurizon Capital SGR. The reporting frames Xchanging Italy as the provider at the centre of the incident, but the public notices do not by themselves map every affected firm's disclosure onto a single named entity.

## How it was detected

The available reporting does not describe how the intrusion was discovered — no detection mechanism, monitoring alert, law-enforcement notification or threat-actor contact is disclosed. What is documented is the sequence of notification: individual firms began informing customers in the second half of December, roughly three months after the reported compromise window.

## The response

Response activity visible in the public record breaks into four strands:

1. **Firm-level notifications.** Saxo SIM and Eurizon issued customer notices describing the categories of data involved and, in Saxo SIM's case, explicitly stating that accounts and credentials were not directly compromised.
2. **Scope-limiting statements.** Intesa Sanpaolo said its own systems had not been breached, drawing the distinction between records held by a supplier and a compromise of a financial firm's internal infrastructure.
3. **Regulatory engagement.** Italy's data protection authority confirmed it had been notified and said it was investigating. It did not comment on the reported discussions about a joint disclosure and did not identify the affected firms.
4. **Press handling.** Deutsche Bank declined to comment. DXC Technology did not respond to requests for comment.

No technical remediation detail — no indicator publication, no patch, no containment timeline — has been made public.

## Confirmed versus unconfirmed

**Reported as confirmed by the parties involved:**

- Saxo SIM acknowledged that some current and former clients were affected and that addresses and social security numbers were among the stolen data, while stating accounts and login credentials were not directly affected.
- Eurizon told customers that personal data tied to mutual fund holdings was taken from a subcontractor of Eurizon Capital SGR.
- Intesa Sanpaolo stated that its own systems were not breached.
- Italy's data protection authority confirmed it was notified and is investigating.

**Reported but not officially confirmed by the named companies:**

- The attribution of the incident to Xchanging Italy as the shared provider, and the figure of approximately 30 affected financial firms, rest on reporting by Reuters citing a person familiar with the incident. DXC Technology, the owner of Xchanging Italy, did not respond to requests for comment.
- The claim that regulatory discussions delayed notifications comes from an unnamed person cited by Reuters; the authority declined to comment on it.

**Not established anywhere in the record:** the identity or motivation of the attackers, the initial access vector, whether ransomware or extortion was involved, the total number of individuals affected, whether the data has been offered for sale, and whether any affected firm's internal infrastructure was reached.

## Why this case matters beyond the headline

The incident is a concentration-risk case study. A single supplier failure produced simultaneous disclosure obligations across competing institutions. The reporting situates it alongside other supplier-side exposures — a breach at **Marquis Software Solutions** affecting customers of U.S. banks and credit unions without compromising those institutions' internal systems, a **Santander** incident involving a third-party hosted database, and a **JPMorgan Chase** disclosure concerning outside vendors — as analogues rather than as evidence of a common actor.

One quantitative data point in the reporting: ECB supervisor **Frank Elderson** said in December that around 40 percent of major incidents reported by significant banks under the **Digital Operational Resilience Act** originate at third-party providers, and that some of those incidents affect several banks at once.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=xchanging-italy-breach-cascades-into-nearly-30-italian-financial-b394f0)

#Third_Party_Breach #Financial_Services #DXC_Technology #Data_Breach #DORA #Concentration_Risk