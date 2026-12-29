# When the Countdown Hit Zero: Australia's December Extortion Wave, Breach by Breach

![When the Countdown Hit Zero: Australia's December Extortion Wave, Breach by Breach](https://www.picussecurity.com/hubfs/picus-threat-research-preview-Cyber-Attacks-Targeting-Australia-dec24.png)

## A month of deadlines, leaks and refusals

The campaign did not announce itself with a single advisory. It arrived as a sequence of separate disclosures, each with its own timeline, and by late December the Australian Signals Directorate (ASD) had counted more than 50 major businesses affected within roughly a month.

The clearest illustration of the operating model came first. An extortion site ran a countdown against Monash IVF; when the timer expired on a December morning, data attributed to the fertility provider was published alongside files belonging to other Australian organisations. The company refused to pay.

Australia Post was next into public view on 14 December, when customer and staff records were offered for sale by a seller operating under the name KrimCo — the same seller who had earlier advertised data attributed to Woolworths. On 16 December, Woolworths stated that its online shopping service would not return until the new year, and then only in stages.

The commercial ripple travelled quickly. Inghams, described as the country's largest chicken supplier, withdrew its profit outlook for the year to June 2027 and flagged an impact of up to A$20 million, attributed largely to the Woolworths attack — a breach at a retail customer converting directly into lost guidance for an upstream supplier.

## Who was affected

Named victim organisations in the reporting include Monash IVF, Australia Post, Woolworths, Inghams and Bunnings. Bunnings disclosed a vulnerability exposing data on approximately 70,000 customers and suppliers; the nature of that flaw has not been publicly specified. The Department of Home Affairs — the department that sets national cyber security policy — took forms and portals offline on 20 December following an intrusion into a public-facing system.

The exposure was not confined to organisations breached directly. A breach at Yotpo, a loyalty platform, surfaced simultaneously across numerous retailers, among them Rip Curl, Purebaby and David Jones. That pattern is the campaign's defining characteristic: a small number of shared platforms and providers sit behind thousands of businesses, so a single intrusion produces many downstream victims at once.

Separately, outages at Australian banks, NAB included, were denial-of-service events. The source is explicit that the banks were not compromised — a distinction worth preserving, because conflating availability attacks with data breaches distorts both the threat picture and the response.

## How it surfaced

Detection details are largely absent from the public record. The source does not describe how individual intrusions were discovered, and no technical root-cause analysis has been published for any named breach.

What is visible is the discovery pathway rather than the detection mechanism. In several cases, exposure became known through the extortion infrastructure itself — a countdown, a listing, a publication deadline — or through reporting. In the Australia Post case, the government stated on 9 December that it would examine whether notification rules had been breached, after the Attorney-General learned of the attack from the media rather than from the company. Woolworths, meanwhile, sought an emergency court order while it investigated whether its data had been posted at all.

On a national level, the volume signal is stark: ASD recorded 1,089 domestic incident reports between 1 July and 21 December, against 639 over the equivalent period a year earlier.

## The response

Responses varied by organisation. Monash IVF declined to pay and saw data published when the deadline passed. Woolworths kept its online shopping channel offline and communicated a staged return after the new year, while pursuing legal options. Home Affairs removed affected public-facing forms and portals from service on 20 December. Inghams withdrew financial guidance.

At the policy level, ASD characterised the actors behind the wave as well-resourced offshore criminals rather than state-sponsored operators. No arrests have been announced, and no government has attributed any of the named breaches to a specific group. The KrimCo name is a marketplace identity, not an established threat-group designation.

## Confirmed versus claimed

The gap between what victims have confirmed and what attackers or sellers assert widened throughout the month.

- **Woolworths:** the company has said its affected database held around 14 million customer and member records. It has *not* verified the seller's claim of 10.3 million records containing both an email address and a phone number.
- **Monash IVF:** the company confirmed that financial details belonging to 53 patients were affected and has published no total for the breach. Larger patient and donor counts circulating publicly originate from the extortion site, not from any official source.
- **Victim tallies:** the figure of more than 50 major businesses comes from the Prime Minister's press conference as reported. Higher numbers in circulation are media counts, not confirmed disclosures.
- **Australia Post notification timing:** formally open. The government said it would examine whether notification rules were breached; no findings have been published since.

## The blind spot in every tally

Businesses with annual turnover of A$3 million or less largely fall outside the Privacy Act and the notifiable data breach scheme. Every published victim count therefore describes only the subset of organisations obliged to disclose.

That would matter less if exempt businesses held their data in isolation, but they do not. The same plugins, platforms and providers serve organisations of every size — which is precisely why attackers concentrate on them. The large victims disclose; the small ones have no obligation to. The full extent of the campaign is therefore never established, and the incident count should be read as a floor, not a total.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=when-the-countdown-hit-zero-australia-s-december-extortion-wave--86d9f4)

#Australia_cyber_crisis #data_extortion #leak_site #shared_platform_risk #breach_notification #Yotpo