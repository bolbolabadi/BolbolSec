# Google Expands Chrome Automatic Browsing to AI Plus Subscribers, Raising Questions About Agentic Browser Risk

![Google Expands Chrome Automatic Browsing to AI Plus Subscribers, Raising Questions About Agentic Browser Risk](google-expands-chrome-automatic-browsing-to-ai-plus-subscribers--3873af.png)

## Background: From Search to Agentic Browsing

Google has progressively positioned Gemini as more than a conversational assistant. With the automatic browsing feature in Chrome, the model moves from answering questions to executing multi-step tasks on the user's behalf. A user can describe an objective in natural language, and Gemini will propose a plan, navigate across multiple web pages, fill out forms, and perform follow-up actions. This represents a shift from retrieval-oriented AI toward an agentic workflow embedded directly inside the browser.

Until now, automatic browsing was reserved for subscribers of the higher-priced **Google AI Pro** and **Google AI Ultra** tiers. According to the available reporting, Google is now extending the same capability to **Google AI Plus** subscribers.

## What the Feature Actually Does

Automatic browsing functions as an in-browser agent. When a user issues a task, Gemini drafts an action sequence that may involve visiting several pages, extracting data, or interacting with form fields. The source material outlines three key interaction points:

- The user can inspect the proposed plan before execution begins.
- The user can take over manual control at any point during the task.
- The user can stop the task outright if its behavior diverges from expectations.

This design intends to keep a human in the loop for actions that touch authenticated services or sensitive data.

## Local Versus Cloud Browser Execution

Google's documentation, as referenced in the source, indicates that Gemini can drive either of two browser environments:

1. **The user's local Chrome browser**, which inherits the user's existing login sessions. This is the more capable mode because it can reach content behind authentication, but it also means the agent operates with the same identity as the user.
2. **A cloud-based remote browser**, which runs in an isolated environment without the user's local credentials.

The distinction is significant for risk analysis. Local-browser execution is what allows the agent to fill out multi-page forms that require an authenticated session. It is also the mode where prompt injection, ambiguous instructions, or compromised web content could translate into actions taken under the user's identity.

## Regional Rollout: United States and India Only

The expansion to AI Plus is geographically constrained. At the time of publication, Google AI Plus subscribers in the **United States and India** can access the feature. Subscribers in other markets, even those already on the AI Plus tier, are reported to remain without access, and no timeline for additional regions is provided in the source.

## Safety Controls Described by Google

The source describes several user-facing safeguards rather than technical patches:

- A first-time prompt asks the user to grant the feature permission to connect to Chrome on the device.
- Sensitive operations require explicit user confirmation before the agent proceeds.
- If confirmation is not provided, the task halts.
- Users are expected to remain attentive during execution, particularly when authenticated pages are involved.

These controls are behavioral in nature. Their effectiveness depends on the user reading proposed plans carefully, recognizing sensitive operations, and declining prompts that look inconsistent with the original task.

## What Is Not in Scope of This Report

It is important to separate this update from a vulnerability disclosure. The source material contains:

- No CVE identifier.
- No affected build or version number.
- No exploit code or attack technique.
- No exploitation telemetry or known abuse campaign.
- No technical remediation in the form of a patch or configuration change.

The supplied risk assessment corroborates this, assigning a technical severity of 0/100 and an overall informational rating. The change here is a commercial and product decision, not the disclosure of a defect.

## Why It Still Matters for Security Posture

Even without a CVE, the expansion of an agentic capability to a broader subscriber base carries security implications:

- **Authenticated-session exposure**: Local-browser execution means the agent inherits cookies, tokens, and session state. A poorly scoped task or a malicious instruction encountered on a visited page could trigger actions in accounts the user did not intend to involve.
- **Confirmation fatigue**: Users who frequently invoke the feature may develop a habit of approving confirmation prompts without scrutinizing them, weakening the safeguard over time.
- **Geographic scope as a boundary**: Subscription availability in only two markets does not function as a security control; it is a commercial rollout decision. Users should not infer any technical protection from region restrictions.

For organizations, the broader availability of automatic browsing also raises questions for managed Chrome deployments, especially in environments where employees use personal Google accounts for work-adjacent tasks.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=google-expands-chrome-automatic-browsing-to-ai-plus-subscribers--3873af)

#Chrome #Gemini #AgenticBrowser #AISubscription #BrowserSecurity #GoogleAI