# Pickle in the Weights: JFrog Uncovers 40+ Hugging Face Repos Built to Test AI Model Loaders

![Pickle in the Weights: JFrog Uncovers 40+ Hugging Face Repos Built to Test AI Model Loaders](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261224-f2521c5bf9-Attackers-Use-Hugging-Face-AI-Models-to-Target-Cloud-Servers-and-Sensitive-Credentials.webp/Featuredimage)

## Executive summary

A model-supply-chain campaign on Hugging Face has been documented by JFrog in a report dated December 23, 2026, attributed to researcher Ofri Ouzan and reported by Cybersecurity News on December 27, 2026. More than 40 repositories were published that appear purpose-built to answer a small set of operational questions: will a server that imports an AI model artifact run attacker code, will it reach private services on the internal network, and will it surrender the credentials sitting in its process environment?

The artifacts centered on LoRA adapters — the compact weight files used to fine-tune an existing base model. Some of these files looked like ordinary model weights but carried Python pickle objects, a serialization format that executes code when deserialized by a loader that trusts it. Other files probed for server-side request forgery (SSRF), steering the importing server toward internal services and cloud metadata endpoints on AWS and Google Cloud.

JFrog identified fal.ai as the likely intended target from clues embedded in the artifacts, but the researchers did not establish that fal.ai was breached or that anyone stole credentials. The commit history, as described in the reporting, records what the operator attempted rather than what succeeded. There is no confirmed victim, no confirmed execution, and no CVE; the reporting does not identify a single product defect at issue.

## What the repositories actually contained

### LoRA adapters as the delivery vehicle

LoRA adapters are attractive to an attacker for structural reasons rather than novel ones. They are small, cheap to publish at volume, widely downloaded and re-used across projects, and frequently treated as lower-risk than a full model checkpoint. They are also usually fetched by automation rather than chosen by a human, which removes the review step that might otherwise catch a suspicious file. The campaign targeted the tooling that downloads, checks, and loads these artifacts, meaning the danger materializes at load time — before the model ever answers a prompt or generates an image.

### Pickle deserialization as the execution primitive

Several artifacts were presented as model weights but contained Python pickle objects. Pickle is not a passive data format: loading it reconstructs an object graph, and that reconstruction can invoke arbitrary code. Any loader that unpickles untrusted content inherits that behavior. This is the mechanism by which the campaign could have achieved code execution on an importing host, and it depends on a loader or workflow that either defaults to pickle-bearing formats or fails to enforce a safer one.

### Credential harvesting

Two distinct collection behaviors are described in the reporting. One file read a curated set of 15 named environment variables. Another attempted to capture the entire process environment. The second variant is the more efficient design, because it does not require the operator to correctly guess which variable names any given organization uses. In containerized and CI-driven AI workloads, environment variables routinely hold cloud provider credentials, third-party API keys, database connection strings, and Hugging Face access tokens.

### Network reconnaissance and SSRF

Other files probed for SSRF, attempting to make the importing server issue requests toward internal services and toward AWS and Google Cloud instance metadata endpoints. Metadata services are the conventional pivot from code execution inside a cloud instance to compromise of the surrounding cloud account, since they can issue role credentials to anything able to reach them. A repository identified in the source as `fal-lora-46089` serves as an example of this activity.

### A Hugging Face Space with browser-side probes

A related Hugging Face Space was dressed to resemble a branding agency website, but four of its pages carried scripts that probed internal services from the visitor's browser. That shifts part of the reconnaissance from the server to the client: a reviewer opening the Space from a corporate workstation performs internal network enumeration on the operator's behalf. JFrog connected the browser probes to the model files through a shared external collection endpoint — the same endpoint appearing in artifacts published by both accounts. Cybersecurity News has separately reported a prior case involving phishing pages hosted on Hugging Face Spaces; this campaign is distinct.

### Format confusion and loader stress-testing

One repository reportedly alternated between valid SafeTensors data and malicious pickle content while keeping the same filenames, with the final two switches occurring just 17 seconds apart. That pattern is a direct attempt to defeat review-once-then-deploy workflows, in which a file is inspected and approved and the artifact is subsequently replaced. The campaign also included malformed SafeTensors files and model descriptions crafted to test how backend software handled unexpected input.

## Timeline as reported

- **Active since 2023** — the account `introvoyz041` had an established history, having previously published models and datasets on unrelated topics.
- **December 20, 2026** — the newly registered account `reyaelora7976` published 40 model repositories in a single day. Files tied to the campaign appeared from both accounts on this date.
- **December 20, 2026 (linkage)** — JFrog observed matching model descriptions posted less than three minutes apart, plus the same external collection endpoint in files from both accounts.
- **December 23, 2026** — JFrog publishes its findings.
- **December 27, 2026** — Cybersecurity News reports on the research.

The evidence links the uploads to one another. It does not establish whether a single person operated both accounts or whether the older, established account was itself taken over — a distinction that matters, because a hijacked reputable publisher would mean the campaign inherited pre-existing trust.

## Targeted sectors and geographies

The source material does not specify victim sectors, industries, or geographies. The only target indication is JFrog's inference that fal.ai was the probable intended victim, drawn from clues in the artifacts. Because no compromise is confirmed, there is no victim population to characterize. Any claim about which sectors or regions were affected would be unsupported by the available reporting.

## Attribution: what is claimed and by whom

According to JFrog, the repositories constitute a coordinated testing campaign rather than unrelated uploads, based on the near-simultaneous descriptions and the shared collection endpoint across two accounts. JFrog attributes the artifacts to the accounts `reyaelora7976` and `introvoyz041`.

JFrog does not, according to the reporting, name a tracked threat group, a nation-state, or a criminal enterprise behind the activity, and no actor name should be attached to it on the basis of this source. The researchers also leave open the question of whether the two accounts were controlled by one party or whether the older account was compromised. Confidence in the linkage between the repositories is reasonable given the endpoint overlap; confidence in the identity, motivation, or sponsorship of the operator is low, since the source provides nothing on that point.

## What is not established

The reporting is careful, and that care should be preserved. Unknown items include:

- Whether fal.ai or any other organization actually loaded a malicious artifact.
- Whether any credential was stolen and used.
- How many times the repositories were downloaded before removal, and what Hugging Face's response timeline was.
- Whether the pickle payloads would have executed under current default loaders, or whether they were probes against loaders already known to be permissive.
- Whether the two accounts share an operator.

No CVE identifier, vendor advisory, or patched version accompanies this activity in the reporting, and the source does not frame it as a discrete product vulnerability.

## Defender-relevant indicators as reported

JFrog published repository and network indicators that defenders can use to check their own logs. The identifiers named in the reporting include the accounts `reyaelora7976` and `introvoyz041`, the repository `fal-lora-46089`, and the shared external collection endpoint that ties the model files to the browser-based probes. The behavioral signals worth hunting for are less specific but more durable: model artifacts whose filenames remain constant while their content changes, loaders that unpickle artifacts pulled from public hubs, workers that make outbound requests to AWS or Google Cloud metadata addresses, and Hugging Face Spaces referencing unfamiliar external collection endpoints.

## Assessment

What the evidence supports is a demonstration of capability and apparent targeting in a public model hub. What it does not support is a claim of compromise. The repositories show an operator systematically testing whether the AI artifact supply chain will execute code, enumerate internal networks, and hand over credentials — a reconnaissance and validation phase. Whether that phase produced access anywhere is not answered in the source. Teams running model imports in cloud environments should read the finding as a reminder that trust in this ecosystem is placed at the load path, at the moment a file is deserialized, which is well before any model behavior or output is visible.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=pickle-in-the-weights-jfrog-uncovers-40-hugging-face-repos-built-e5da28)

#AI_supply_chain #Hugging_Face #pickle_deserialization #cloud_credential_theft #SSRF #threat_intelligence