# Amateur Astronomers Use AI to Narrow the Search for Exoplanets

![Amateur Astronomers Use AI to Narrow the Search for Exoplanets](amateur-astronomers-use-ai-to-narrow-the-search-for-exoplanets-d44ca0.png)

## AI-assisted astronomy moves from idea to candidate

A pair of amateur astronomers has used AI tools to search public observations from NASA’s Kepler Space Telescope and Transiting Exoplanet Survey Satellite (TESS) for possible signs of planets beyond our solar system.

Kevin Bond used Codex to work with observations of approximately 100,000 stars from Kepler. Ethan Byrd used Astra to analyze data covering approximately 19 million stars. Their approaches were independent, but both centered on the same scientific signal: periodic dips in a star’s brightness that may indicate a planet passing in front of it.

Neither project produced confirmed discoveries on its own. Instead, the results narrowed a large body of public data to a smaller set of candidates that professional researchers could assess through established follow-up processes.

## How transit searches work

When a planet crosses the face of its host star from an observer’s viewpoint on Earth, it blocks a small amount of starlight. Astronomers call this event a transit. On a graph of brightness over time, known as a light curve, the event appears as a dip.

A recurring sequence of dips at regular intervals can justify another observation at the expected time. Yet a dip is not automatically evidence of a planet. Stellar variability, instrumental noise, and other astrophysical effects can produce patterns that resemble transits, making independent review and additional observations essential.

For Bond, part of the work was also a coding problem. He used Codex to compare published transit-detection methods, combine them into a search program, and test whether code changes improved the results. One AI agent scanned light curves for promising signals, while another performed more detailed checks on the candidates flagged by the first.

The program examined Kepler data and produced more than 200 flagged signals. Ten matched previously confirmed planets, offering a retrospective check on the method. A researcher at the SETI Institute subsequently ran an independent search and recovered two of the same signals from the Kepler data.

Byrd sent his strongest candidate to researchers working on NASA’s TESS mission, where it entered a queue for further analysis. Two additional candidates were awaiting submission at the time of publication.

## Why the scale matters

The case for computational assistance is driven by data volume. Kepler operated from 2009 to 2018, and TESS continues to expand the observational record available for transit analysis. Researchers have published methods for identifying faint and recurring dips, but applying those methods across millions of stars can require substantial code development, parameter testing, and candidate review.

AI-assisted coding and analysis can make this process more accessible to researchers who do not have a large specialist team. The tools can help compare existing techniques, explore code variations, prioritize signals, and summarize the strongest candidates for deeper inspection.

That does not change the evidentiary standard. A model-generated or agent-generated flag remains a triage result. Confirmation still depends on reproducible scientific analysis, comparison with known false positives, and observations that strengthen or reject the candidate.

## A broader view of machine-assisted discovery

The source notes that astronomers have used AI in planet searches since 2017, when researchers trained a neural network on 15,000 signals from NASA’s Kepler Space Telescope that had already been examined. Applied to weaker signals, that model led to the identification of an eighth planet orbiting Kepler-90.

The newer projects extend this idea through interactive AI systems. Codex supported a code-centric workflow, while Astra assisted with analysis across a much larger set of stellar observations. Bond and Byrd then brought their results to professional astronomers, preserving the role of domain experts in deciding what merits further study.

The significance is therefore methodological as well as scientific: AI is becoming a practical layer between large public datasets and human-led follow-up. It can broaden participation in research while leaving the final burden of proof with astronomy teams and observations.

## Expert insight

The strongest lesson is not that AI has replaced astronomical expertise, but that it can compress the distance between a publicly accessible dataset and a professionally reviewable shortlist. Bond’s search recovered known planets, and an independent SETI Institute search reproduced two signals; those checks provide useful context for interpreting the broader candidate set. Even so, retrospective agreement with known examples does not guarantee that every remaining candidate is genuine.

Byrd’s TESS follow-up illustrates the proper endpoint of an AI-assisted search: a plausible signal moves into an established observational validation workflow. Until that process produces corroborating evidence, candidate labels are more accurate than discovery claims.


#AI_astronomy #exoplanet_detection #transit_search #citizen_science #NASA_telescope_data