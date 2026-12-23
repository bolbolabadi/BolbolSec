# When a 141.8% Loader Surge Isn't the Whole Story: Reading ANY.RUN's 2026 Threat Report Like an Analyst

![When a 141.8% Loader Surge Isn't the Whole Story: Reading ANY.RUN's 2026 Threat Report Like an Analyst](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261222-81c63f3284-Annual-Threat-Report_-SOC-Insights.webp/Featuredimage)

## Executive Summary

ANY.RUN has published its 2026 Threat Report, summarized in a sponsored-style article on cybersecuritynews.com, built on **5.9 million analyses** conducted in the company's Interactive Sandbox. The headline numbers are eye-catching: loader detections up **141.8%**, remote access trojan (RAT) detections up **29.8%**, infostealer detections down **23.8%**, against a total analysis volume that itself grew **20.8%**.

The report's most useful contribution is not any single figure but the normalization argument wrapped around them. Detection counts rise when more samples are submitted; the question worth asking is which changes survive that adjustment. Loader growth, which far outpaces the growth of the dataset, is presented as a genuine compositional shift. The infostealer decline, occurring despite a larger dataset, is likewise presented as a real movement rather than a measurement artifact.

There is no vulnerability here. No CVE is assigned, no vendor advisory exists, no product version is identified as affected, and no exploitation chain, threat actor, or victim set is described. The item is threat-landscape commentary from the vendor whose platform produced the telemetry, and it should be read as such: useful for orientation and for calibrating how SOC leadership interprets detection deltas, but not a source of detection logic, indicators, or patch guidance.

## What the Report Actually Says

The dataset and year-over-year deltas, as reported:

| Metric | Reported change |
|---|---|
| Sandbox analyses | +20.8% |
| Loader detections | +141.8% |
| RAT detections | +29.8% |
| Infostealer detections | −23.8% |

The report states that infostealers remained the **second most frequently detected malware category** despite the decline, and it includes a chart described as the "Top 8 malware types across all users."

On the phishing side, the annual rankings are led by **Tycoon** and **Sneaky2FA**. In the most recent quarter, however, **EvilTokens** and **Forg365** together accounted for **38.8%** of tracked phishing-kit detections — while Forg365 still placed only **eighth** in the full-year statistics. That gap between annual position and quarterly share is the article's sharpest observation, and it generalizes well beyond this vendor's data.

The article closes with a description of ANY.RUN's Threat Intelligence Feeds, which are said to supply IP addresses, domains, hashes, and URLs derived from malware and phishing investigations across **16,000+ organizations**, marketed alongside a "99% unique IOCs" claim.

## Reading Detection Deltas Correctly

The normalization point deserves emphasis because it is routinely mishandled in security reporting. If visibility into a population grows by roughly a fifth, then any category increase in the same range can be explained entirely by better sampling. A 29.8% RAT increase measured against a dataset 20.8% larger is a modest compositional change at most, and depending on how categories are attributed it may be noise.

Loader detections are the exception the vendor highlights: growth of 141.8% against a base that grew 20.8% implies a substantially higher per-analysis rate. That inference is reasonable, but the supplied material does not include absolute counts, base rates, confidence intervals, or the attribution rules used to assign samples to categories. A single sample counted under multiple categories, or a change in how loaders are labeled, would move the number materially. Readers should treat the direction of the finding as plausible and the magnitude as unverified.

A second caveat applies to the population itself. Sandbox telemetry reflects what defenders chose to submit, not the distribution of malware in the wild. Submission behavior shifts with analyst attention, customer mix, and the platform's own detection improvements — all of which can generate apparent trends without any change in adversary behavior.

## The Half-Life of an Annual Ranking

The Forg365 example illustrates a structural weakness in annual threat reports: they describe accumulated activity, not current conditions. A kit that dominated Q4 but appeared late in the year will rank low against twelve months of data from competitors. Teams that set phishing detection priorities directly from a year-end table can therefore under-weight the kits that are actually active right now.

The practical translation is not to discard annual reports but to treat them as a baseline layer, supplemented with quarter-over-quarter or continuous intelligence. For detection-content tagging, the four named kits — Tycoon, Sneaky2FA, EvilTokens, and Forg365 — are worth carrying as vocabulary, since phishing triage quality often depends on analysts recognizing kit names quickly. The source provides no infrastructure indicators, hashes, or ATT&CK mappings for any of them, so no hunt query can be derived from this article alone; any concrete detection work requires primary technical reporting.

## Scope and Limitations

Three boundaries define what this item is not:

- **Not vulnerability intelligence.** There is no CVE, no affected version range, no patch, and no exploitation narrative. Ingesting it into a vulnerability management queue would produce an empty, unactionable record.
- **Self-reported and non-independent.** The statistics come from the vendor that sells the platform generating them. The "99% unique IOCs" figure in particular is a marketing assertion within this context, not an independently measured result, and overlap with other feeds is not addressed.
- **Aggregate only.** Loaders, RATs, infostealers, and phishing kits appear as counted categories. No campaign, actor, targeting pattern, or victim profile is disclosed.

Organizations should also note the publication metadata attached to this item: no vulnerability records linked, a technical risk score of 0/100, and an assessed severity of informational. That classification aligns with the source's content.

## Expert Insight

The most transferable lesson from this report is methodological, and it cuts against the way detection statistics usually travel through an organization. Percentage changes are almost always presented without denominators — in board slides, vendor blogs, and internal metrics alike — and a percentage change on an unknown base is not evidence of anything. The discipline the vendor applies here, normalizing category growth against dataset growth, is one that SOC leadership can apply to its own reporting: track detection counts alongside submission or ingestion volume, and flag any category whose growth does not exceed the growth of the input stream. That single practice prevents most false trend narratives.

The second lesson concerns the cadence of threat intelligence rather than its content. Annual reports are useful for budgeting and for orienting new analysts, but they are structurally backward-looking, and the Forg365 example shows how quickly their ordering stops matching reality. Programs that rely solely on yearly assessments will consistently be late to categories that emerge in the final quarter. Continuous feeds are one answer, but the same skepticism applied here should follow them: uniqueness and coverage claims from any vendor warrant independent validation against what the team already ingests, because feed overlap is the common failure mode of indicator-based detection.

Finally, the loader-versus-infostealer framing is worth watching. Loaders are delivery infrastructure; a shift in their prominence suggests attention moving toward the front of the intrusion chain rather than the credential-harvesting stage that follows it. That is a hypothesis to test against primary telemetry, not a conclusion this source can support.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=when-a-141-8-loader-surge-isn-t-the-whole-story-reading-any-run--13dbc6)

#threat_intelligence #malware_loaders #phishing_kits #SOC_operations #ANY_RUN