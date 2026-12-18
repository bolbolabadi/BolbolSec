# Inside the Predator Pipeline: How a US Cybersecurity Firm Allegedly Fed Zero-Day Exploits to Intellexa's Spyware

![Inside the Predator Pipeline: How a US Cybersecurity Firm Allegedly Fed Zero-Day Exploits to Intellexa's Spyware](https://gbhackers.com/wp-content/uploads/2026/12/f37ac5d3-6a98-4d60-95c4-39c5e5ca7628-1.webp)

## Background: A New Look at an Old Supply Chain

On December 14, 2026, Lighthouse Reports and a consortium of media partners published an investigation alleging that **Kryptos Logic**, a California cybersecurity firm, supplied zero-day exploit code to **Intellexa**, the Greek-developed maker of the **Predator** mercenary spyware platform. The investigation, which incorporates source-code analysis by **Amnesty International's Security Lab**, court filings, internal company records, and interviews with industry sources, reconstructs a multi-year commercial relationship at the heart of one of the most documented commercial spyware operations of the past decade.

Kryptos Logic publicly acknowledged a prior business relationship with Intellexa but contested any implication that it bore responsibility for how customers used its code. The investigation does not allege that Kryptos Logic selected surveillance targets or operated Predator; instead, it frames the firm as an exploit supplier within the mercenary spyware supply chain.

## Named Actors and Their Roles

- **Kryptos Logic** — California-based cybersecurity firm; alleged supplier of iOS and Android exploit code to Intellexa. Its founder, **Salim Neino**, was reportedly among those present at a February 2020 meeting in Los Angeles.
- **Intellexa** — Greek-headquartered mercenary spyware vendor that integrates and deploys Predator. Founder **Tal Dilian** and affiliated entities were sanctioned by the U.S. Treasury Department in March 2024; Intellexa and affiliates were added to the U.S. Commerce Department's Entity List in July 2023.
- **Maor Shwartz** — Independent exploit broker alleged in a 2020 civil complaint to have negotiated exploit arrangements on Intellexa's behalf.
- **Avraham Rubinstein** — Former Intellexa consultant whose 2020 lawsuit produced the court filings that anchor much of the new reporting. The suit was later settled out of court.
- **Marcus Hutchins** — Researcher associated with Kryptos Logic's public profile after registering the WannaCry kill-switch domain in 2017. Kryptos Logic first entered wider public view through that episode.

## Campaign Timeline

| Date | Event |
|------|-------|
| 2017 | Kryptos Logic gains public attention via Marcus Hutchins' WannaCry kill-switch work. |
| February 2020 | Per Rubinstein's lawsuit, Kryptos Logic and Maor Shwartz meet in Los Angeles; revenue-sharing agreement covering iOS and Android exploits is reportedly reached. |
| 2020 | Google patches three vulnerabilities previously relied on by Predator; Intellexa reportedly seeks replacement exploits. |
| 2021 | Citizen Lab confirms Predator infection of exiled Egyptian politician Ayman Nour via a WhatsApp link. |
| January 2022 | An Apple iOS release is issued; Amnesty reports that one Kryptos-linked exploit artifact was updated to restore compatibility. |
| Mid-2023 | Amnesty reports continued updates to at least one Kryptos-linked exploit artifact. |
| July 2023 | U.S. Commerce Department adds Intellexa and affiliates to the Entity List. |
| 2023 (company statement) | Kryptos Logic states it ceased providing Intellexa with materials, products, or services after learning of U.S. restrictions. |
| March 2024 | U.S. Treasury Department sanctions Tal Dilian and associated entities. |
| Possibly into 2024 | Amnesty's Security Lab suggests Kryptos-supplied files were still in use by Intellexa after the Entity List designation, though investigators note that continued use does not by itself prove continued delivery. |
| December 14, 2026 | Lighthouse Reports and partners publish their joint investigation. |

## Targeted Sectors and Geographies

The Predator platform has been linked through prior reporting to targeting of:

- **Journalists** — including Greek financial journalist Thanasis Koukakis, reportedly compromised via a link disguised as a blog.
- **Politicians** — including exiled Egyptian politician Ayman Nour.
- **Academics and civil-society figures** — categories repeatedly named in earlier investigations of Predator's surveillance infrastructure.

Geographically, documented cases span at least Egypt and Greece, while broader reporting on Predator's customers points to multi-jurisdictional government use across the Middle East, Europe, Africa, and Asia.

## Malware and Infrastructure

Predator is delivered through a single-click, link-based infection model:

1. **Initial access** — A crafted URL is delivered to the target via a messaging channel such as WhatsApp or a disguised web destination.
2. **Exploitation** — The link triggers a zero-day exploit chain against the mobile browser, WebKit content renderer, or platform component to achieve initial code execution.
3. **Payload deployment** — Once code execution succeeds, the Predator implant is installed.
4. **Post-exploitation** — The implant performs on-device data collection, typically including communications, microphone/audio, location, photos, and credential material.

The exploits supplied by Kryptos Logic, according to Amnesty's Security Lab, were maintained as living artifacts: at least one was updated to track an iOS release in January 2022, and another was reportedly refreshed through mid-2023. This pattern is consistent with an exploit-subscription model rather than one-time delivery.

## Attribution Claims

| Claim | Source | Confidence (as reported) |
|-------|--------|---------------------------|
| Kryptos Logic supplied zero-day exploit code to Intellexa for Predator. | Lighthouse Reports / Amnesty Security Lab source-code analysis; corroborated by Rubinstein civil complaint. | High in the underlying source material; the company itself contests only the *implications* of supply, not the relationship. |
| A February 2020 Los Angeles meeting produced a revenue-sharing agreement covering iOS and Android exploits. | 2020 lawsuit filed by Avraham Rubinstein; later settled out of court. | Reported as an unproven allegation in court filings; treated here as a claim, not a finding. |
| Kryptos Logic supplied Intellexa into 2024. | Amnesty International's Security Lab. | Contested by Kryptos Logic, which states it stopped in 2023. Investigators note that continued use of files does not by itself prove continued delivery. |
| Government customers, not technology providers, select targets and run operations. | Tal Dilian, founder of Intellexa. | Self-reported statement; included here as attribution, not as an independent finding. |

The investigation explicitly does **not** establish that Kryptos Logic selected targets or operated Predator. The legal and ethical distinction between exploit supply and operational deployment is preserved.

## Defender-Relevant Indicators (As Reported)

The source material does not enumerate specific indicators of compromise (IOCs) tied to the Kryptos-supplied exploit artifacts. Defender-relevant signals referenced in the investigation include:

- **Delivery vector pattern** — Single-click infection via crafted URLs sent through WhatsApp or disguised as legitimate blog links.
- **Targeted platform classes** — iPhones (iOS) and Android devices, with at least one exploit artifact refreshed to track a January 2022 iOS release.
- **Sustained operational maintenance** — Exploit artifacts updated over multi-year windows, consistent with subscription-style exploit supply.
- **Cross-referencing with prior research** — Amnesty International's Security Lab and Citizen Lab historically publish device-side forensic artifacts for Predator infections; defenders working with high-risk users should monitor those repositories for newly released indicators.

## Regulatory Context

- The U.S. Commerce Department added Intellexa and affiliated firms to the Entity List in **July 2023**.
- The U.S. Treasury Department sanctioned founder **Tal Dilian** and associated entities in **March 2024**.
- Kryptos Logic states it ceased supplying Intellexa in **2023** upon learning of the U.S. restrictions.
- The investigation notes that Entity List designation and sanctions govern further dealings, but do not by themselves halt operational use of previously delivered exploit material.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=inside-the-predator-pipeline-how-a-us-cybersecurity-firm-alleged-9d16b3)

#PredatorSpyware #Intellexa #ZeroDay #MobileSecurity #MercenarySpyware #SpywareSupplyChain