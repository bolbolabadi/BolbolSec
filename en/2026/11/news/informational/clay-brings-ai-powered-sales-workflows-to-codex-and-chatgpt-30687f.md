# Clay Brings AI-Powered Sales Workflows to Codex and ChatGPT

![Clay Brings AI-Powered Sales Workflows to Codex and ChatGPT](clay-brings-ai-powered-sales-workflows-to-codex-and-chatgpt-30687f.png)

OpenAI published a customer story on November 24, 2026, describing how Clay integrates Codex and ChatGPT into its revenue and go-to-market platform. The company uses GPT-6 Astra, GPT-6 Sol, and GPT-6 Luna to help sales teams research prospects, enrich records, qualify accounts, detect signals, and build workflows.

The integration is designed to address a common challenge in sales: teams may already have substantial information about a prospect but still lack the context needed to prioritize accounts, understand a deal, or construct a persuasive pitch. Clay positions its platform as a self-learning revenue engine that turns data from internal systems and public datasets into actionable go-to-market plays.

## Sales intelligence inside familiar tools

Clay’s Codex integration allows builders to create and run go-to-market plays while giving sales representatives access to data for account research and deal analysis. The source says representatives can combine information from their own systems with public datasets to determine how to communicate a product’s value to a prospective customer.

The ChatGPT plugin brings related customer context into ChatGPT, enabling users to research prospects without leaving that environment. This expands the accessibility of company and account information while also placing greater significance on authorization boundaries and data-governance practices.

Jeff Barg, Head of AI at Clay, described the purpose of these integrations as providing representatives with more context at the point where they already work. He also said that stronger context helps empower sales representatives to conduct research and prepare for customer conversations.

## Matching model capability to workload

OpenAI models support several parts of Claygent, including research, qualification, enrichment, signal detection, workflow construction, and coordination among other Clay agents. Clay uses GPT-6 Sol as its primary model, GPT-6 Astra for more demanding work, and GPT-6 Luna for cost-sensitive tasks.

This model range covers activities ranging from background research and copywriting to interactive agent workflows. The Responses API provides a common interface for selecting different levels of intelligence and cost, according to the customer story.

Barg characterized GPT-6 Sol as particularly useful for long-horizon, outcome-based go-to-market tasks. The architecture reflects a broader AI-platform pattern: rather than assigning one model to every activity, organizations can route work according to complexity, latency, and budget.

## Codex as an engineering assistant

The announcement also includes an internal software-development use case for GPT-6 Astra. Barg said the model can write code, add tests, run those tests, test features, record results, and upload the work in a pull request.

That workflow illustrates the growing scope of coding agents. It can accelerate implementation and validation, but it also makes repository access, execution environments, review gates, and separation of duties important architectural concerns. The source does not report a security issue in this workflow; it simply describes a capability with clear operational implications.

## Future directions

Clay is exploring GPT-Live-1 for voice-based interactions involving Clay, Codex, and prospects. The company is also working on inbound sales-development capabilities in which an agent could demonstrate a product or service to a prospect.

Clay additionally sees the Decisions API as a way to integrate models into its platform and support additional use cases. These efforts remain forward-looking in the customer story, so their eventual implementation and security characteristics are not specified.

## Security context

The source identifies no CVE, vulnerable component, affected release, exploit, malware, unauthorized access, data breach, or security advisory. There is also no evidence of threat activity or misuse. Accordingly, the announcement has informational security significance rather than vulnerability-driven urgency.

The operational security questions are nevertheless relevant because the described workflows can handle prospect, customer, pipeline, employee, and other business information. Models and agents may retrieve internal context, combine it with public data, and influence actions. Plugin scopes, tool permissions, audit trails, data minimization, and human approval therefore become important design considerations for any organization adopting similar capabilities.

These are architectural and governance considerations, not confirmed flaws in Clay, ChatGPT, Codex, or the cited models. The customer story provides no implementation details sufficient to determine whether any particular control is weak or misconfigured.


#Clay #OpenAI #Codex #ChatGPT #AIAgents #DataGovernance