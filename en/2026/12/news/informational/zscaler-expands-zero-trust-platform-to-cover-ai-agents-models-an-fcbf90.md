# Zscaler Expands Zero-Trust Platform to Cover AI Agents, Models, and Audio Threats

![Zscaler Expands Zero-Trust Platform to Cover AI Agents, Models, and Audio Threats](https://securityboulevard.com/wp-content/uploads/2026/12/zscaler-ai-agent-security-1600x900-1-1024x576.jpg)

## Background

Zscaler has introduced a set of capabilities aimed at extending its cloud-based zero-trust platform to artificial intelligence agents, AI models, and the broader ecosystem of AI services. The announcement is positioned as a response to what Dhawal Sharma, executive vice president for AI security and strategic initiatives at Zscaler, described as a recurring pattern: organizations adopt new technologies faster than security and IT teams can establish adequate controls around them.

## What Was Announced

The capabilities span four overlapping layers of the AI security problem:

- **Endpoint-level agent activity reconstruction.** The platform can reconstruct and replay the behavior of an AI agent on an endpoint, with the goal of accelerating incident investigations where an agent may have interacted with sensitive data or performed unauthorized actions.
- **AI-aware context graph.** Zscaler has extended its context graph to map relationships between AI identities, the data those identities can reach, and the tools they can invoke. The graph inherits capabilities from the recently acquired Symmetry Systems, which provides a data graph that ties specific identities to the datasets they access.
- **Data protection for AI interactions.** Data loss prevention and related controls have been broadened to cover interactions with AI models and services rather than only traditional web and application traffic.
- **Frontier AI for security analysis.** The platform now incorporates frontier AI models for cybersecurity workloads, including Mythos from Anthropic, to surface advanced attack paths and propose targeted remediation strategies.
- **Audio-stream threat detection.** Zscaler is integrating the NVIDIA Nemotron 3.5 ASR model to detect and block threats embedded in audio streams, with deepfake attack scenarios cited as a motivating use case.

## Why It Matters

The announcement is best read as market and product-security intelligence rather than a response to a specific disclosed vulnerability. The practical significance lies in what it says about the control plane that autonomous AI agents introduce. An AI agent typically acts on behalf of a user, a service account, or another model, and may invoke tools, retrieve documents, call APIs, and produce outputs that flow back into business workflows. None of those steps map cleanly onto a traditional network segment or a static DLP rule.

Sharma noted that relying on broadly applied DLP rules or on network-level microsegmentation alone is no longer sufficient. The argument is that policy decisions need to be made in real time, conditioned on the identity of the agent, the intent of the underlying request, the data being touched, and the specific use case. That is a meaningfully harder enforcement problem than inspecting a packet or a file.

## Acquisition Context

The platform extensions were disclosed alongside news that CrowdStrike intends to acquire Zscaler for $43.9 billion, a transaction the source states is expected to close in the second half of CrowdStrike's fiscal 2028. The deal context does not change the technical scope of the announcement, but it does suggest where consolidated AI-security capabilities may be positioned within a larger endpoint, identity, and cloud security portfolio over time.

## What the Announcement Does Not Address

The source material does not specify:

- Which Zscaler product editions or SKUs include the new capabilities.
- Rollout timelines, regional availability, or general-availability dates.
- Compatibility requirements with specific agent frameworks or model providers.
- Telemetry retention policies or audit-log fidelity for reconstructed agent activity.
- Coverage of common AI attack classes such as prompt injection, indirect prompt injection via retrieved content, agent tool abuse, model supply-chain compromise, or sensitive-data disclosure through model outputs.

Organizations evaluating the platform should validate those dimensions directly rather than inferring coverage from the announcement.

## Industry Context

The piece frames the broader challenge succinctly: the speed and scale at which cybersecurity policies must be enforced will only continue to grow in the AI era, and adversaries are making comparable investment decisions. The difference, as the source notes, is that attackers typically operate with materially more resources than the average defensive team.

## Cross-References in the Source Feed

Adjacent coverage cited in the same publication feed includes pieces on Reco's extension of an AI agent security platform to OpenShell from NVIDIA and on Iru adding AI workflow automation to a SOC platform. Together these items point to an emerging category of products aimed specifically at agent-level governance, model interaction visibility, and AI-assisted security operations.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=zscaler-expands-zero-trust-platform-to-cover-ai-agents-models-an-fcbf90)

#Zscaler #ZeroTrust #AISecurity #AIAgents #DeepfakeDetection #Cybersecurity