# Richpanel Uses OpenAI Models to Automate AI Customer Support Workflows

![Richpanel Uses OpenAI Models to Automate AI Customer Support Workflows](richpanel-uses-openai-models-to-automate-ai-customer-support-wor-7f28a9.png)

## Executive summary

Richpanel has developed an AI customer-support platform that combines conversational agents with an AI manager, known as Boss AI, which prepares the procedures and tool access required for support operations.

The company uses GPT-6 Astra and GPT-6.1 Sol to build support-agent tools and procedures, while GPT-6 Luna and other OpenAI models handle high-volume customer conversations. According to the OpenAI customer story, Richpanel completed approximately 300 AI customer-support deployments over a six-month period and met its commitment of 50% support automation within the first 30 days across those deployments.

Although the architecture has clear operational-security relevance because agents can act through connected business systems, the source reports no vulnerability, security incident, exposed data, bypass, or active exploitation. The case therefore represents product and adoption intelligence rather than vulnerability intelligence.

## Building procedures for agents that can take action

The central challenge Richpanel addresses is that answering a customer question is not the same as resolving it. Human support representatives may rely on 20 or 30 internal tools, while the procedures they follow may never have been formally documented.

Richpanel's Boss AI is designed to bridge that gap. It creates operating procedures and defines how frontline support, copilot, and quality-assurance agents should invoke the tools they need. This shifts part of the implementation work away from manual engineering and toward AI-assisted configuration.

Richpanel uses GPT-6 Astra and GPT-6.1 Sol for this setup and procedural work, with the company prioritizing accuracy when generating the instructions that other agents will follow.

## Balancing reasoning capability and conversation cost

Frontline support agents are expected to manage hundreds of thousands of conversations, making the cost of each interaction a significant consideration. Richpanel therefore uses GPT-6 Luna and other OpenAI models for customer-facing work and reserves deeper reasoning capabilities for preparing agents and their procedures.

This division of labor reflects a broader deployment principle: model selection depends not only on capability but also on the value and risk of the task. More demanding models can support configuration and longer-horizon reasoning, while more economical models can handle repetitive, high-volume conversations.

According to Richpanel CEO Amit RG, maintaining a balance between cost and intelligence is essential because customers may already depend on relatively low-cost outsourced support. Automated operations must therefore offer a credible economic advantage.

## Reported deployment results

At the time of the October 2026 interview, Richpanel reported completing approximately 300 AI customer-support deployments over the previous six months. The company guarantees customers a 50% automation rate within their first 30 days or provides a refund.

Amit RG said Richpanel met that commitment across all reported deployments and further stated that the AI outperformed human support agents in customer satisfaction. These are vendor-reported customer-story claims, and the supplied material does not include independent validation, detailed measurement methods, or the specific metrics used to evaluate satisfaction.

## Security relevance and operational considerations

The source does not disclose a vulnerability, affected version, compromised deployment, malicious actor, or exploitation technique. No technical exploitability assessment can be made from the available material.

There are nevertheless important security considerations associated with this type of architecture. Agents that can call tools or customer-system integrations may create actions beyond ordinary text generation. Generated procedures can influence those actions, and overly broad permissions can enlarge the consequences of an erroneous instruction or unauthorized tool invocation.

Relevant evaluation areas for prospective users include:

- **Tool authorization:** Which systems and actions can each agent role access?
- **Least privilege:** Are permissions limited to the systems and operations required for a specific support workflow?
- **Instruction integrity:** How are generated procedures reviewed before frontline agents use them?
- **Human oversight:** Are consequential or sensitive actions subject to human approval?
- **Auditability:** Are tool calls, generated procedures, and agent decisions logged and traceable?
- **Context controls:** How are customer records, retrieved content, and external instructions separated when building agent context?

These points identify areas for due diligence; they do not establish that Richpanel lacks the corresponding controls. The source does not describe the platform's permission model, validation process, logging capabilities, or security architecture.

## Expert insight

Richpanel's most interesting feature is not simply conversational automation, but the attempt to automate implementation work as well. Boss AI functions as a layer between general-purpose models and operational agents, translating business needs into procedures and tool configurations.

That layer is strategically significant because it influences what downstream agents are capable of doing. The same mechanism can improve consistency and deployment speed, but it also concentrates decision-making around generated instructions. In security terms, the procedure-generation and tool-invocation boundaries deserve more attention than the model used to produce a customer-facing response.

The deployment numbers suggest early commercial traction, while the 30-day guarantee shows that automation and return on investment are central to the sales proposition. However, the material provides no basis for assessing security guarantees, incident rates, or technical resilience. Any procurement or risk review would need more detailed documentation than this customer story offers.


#Richpanel #AISupport #AgenticAI #OpenAI #CustomerSupport