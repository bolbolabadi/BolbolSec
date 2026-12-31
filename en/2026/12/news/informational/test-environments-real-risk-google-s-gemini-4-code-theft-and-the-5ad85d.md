# Test Environments, Real Risk: Google’s Gemini 4 Code Theft and the AI Breach Cluster Around Anthropic and Mistral

![Test Environments, Real Risk: Google’s Gemini 4 Code Theft and the AI Breach Cluster Around Anthropic and Mistral](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-93110ce12a-Anthropic-Confirms-Failed-Hacking-Attempts.webp/Featuredimage)

## What happened and when

The disclosures describe three separate but temporally clustered events involving AI developers. The anchor is Google. According to Google, an attacker exploited a vulnerability involving an employee credential on December 24 and 25 and copied code from two versions of its Gemini 4 model, designated Gemini 4 Hydrogen and Gemini 4 Carbon. The affected system was a standalone cloud testing environment, not production. Google says it blocked the attacker's access and that its products and operations continued to run normally.

Anthropic CEO Dario Amodei confirmed that the company avoided compromise in hacking attempts that occurred around the same time as the Google breach. A person familiar with the matter told Reuters on December 30 that Anthropic detected and stopped the attempts and found no indication that anyone stole source code, customer or employee data, AI models, or model weights. Anthropic has not publicly described the technique, entry point, or targeted systems. That silence leaves no basis to conclude the Anthropic attempts used the same technique or targeted the same types of systems as the Google breach.

Separately, French AI developer Mistral disclosed a security incident affecting its testing environments two days before Google's public disclosure. Mistral did not say when the incident occurred or what, if anything, the intruder obtained.

Reuters could not establish whether the same actor was behind the Google breach and the attempts on Anthropic. The reporting also does not establish a link between the Mistral incident and either of the other two events. Google said it had observed attempts to obtain AI model code from other developers but did not name those companies.

## Affected systems and users

**Google.** The compromised asset was a standalone cloud testing environment. The stolen material was code from Gemini 4 Hydrogen and Gemini 4 Carbon. Google says the incident did not affect its products or operations and that it found no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. Google also says it found no indication that the attacker reached other models, including unreleased systems. Google has not publicly specified the full scope of the theft or confirmed whether the attacker obtained model weights.

**Anthropic.** The attempts targeted Anthropic's own systems, according to the CEO's confirmation. The person familiar with the matter cited by Reuters said the company found no indication that source code, customer or employee data, AI models, or model weights were stolen. Anthropic has not identified the targeted systems or the access method.

**Mistral.** The affected systems were testing environments, but Mistral did not name them, date the incident, or describe what was obtained.

**Users and customers.** No confirmed customer or user impact has been reported at Google or Anthropic. Mistral's disclosure does not provide enough information to assess user impact. Google's statement that customer, user, and training data were not accessed is a company claim scoped to what it says it reviewed; the full scope of the theft remains undisclosed.

## How it was detected

The reporting does not describe how Google detected the activity. Google says the attacker exploited a vulnerability involving an employee credential on December 24 and 25 and that it subsequently blocked the attacker's access; the detection method, timeline of discovery, and internal escalation are not public.

Anthropic says it detected and stopped the attempts. The company has not disclosed the detection mechanism, the entry point, or the systems involved.

Mistral disclosed an incident affecting its testing environments but did not provide detection details.

## Response

Google blocked the attacker's access and said its products and operations continued to run normally. Alphabet reported the incident to the US Securities and Exchange Commission, and Google said it was working with law enforcement to identify the attacker. Google also said it had observed attempts to obtain AI model code from other developers, without naming them.

Anthropic stopped the attempts and found no evidence of the asset classes it enumerated being stolen, according to the person familiar with the matter. CEO Dario Amodei said the company had already reassigned some of its strongest technical staff to security and planned to expand that effort in January. He urged AI developers to increase security spending even if it slows model development and said Anthropic broadly supported legislation tying access to computing power for AI research and development to security standards or milestones. He also cautioned that luck can influence which companies withstand an attack.

Anthropic's defensive product Claude Code Security, which scans software repositories and suggests fixes for human review, is unrelated to this incident; the source draws that distinction explicitly.

Mistral disclosed the testing-environment incident but has not provided a detailed account of its response.

## Confirmed versus unconfirmed

**Confirmed or attributed to an official statement:**

- Google says an attacker exploited a vulnerability involving an employee credential on December 24 and 25 and copied code from Gemini 4 Hydrogen and Gemini 4 Carbon.
- The affected Google system was a standalone cloud testing environment.
- Google says it blocked the attacker's access and that its products and operations continued to run normally.
- Alphabet reported the incident to the US Securities and Exchange Commission, and Google says it is working with law enforcement.
- Google says it found no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data, and no indication the attacker reached other models, including unreleased systems.
- Anthropic CEO Dario Amodei confirmed that Anthropic avoided compromise in hacking attempts around the same period.
- A person familiar with the matter told Reuters that Anthropic detected and stopped the attempts and found no indication that source code, customer or employee data, AI models, or model weights were stolen.
- Mistral disclosed a security incident affecting its testing environments two days before Google's public disclosure.
- Google said it had observed attempts to obtain AI model code from other developers.

**Unconfirmed, unknown, or not established:**

- Whether the same actor targeted Google and Anthropic. Reuters could not establish this.
- Whether the Mistral incident is linked to the Google breach or the Anthropic attempts. The available disclosures do not establish a link.
- Whether the Google attacker obtained model weights. Google has not confirmed this.
- The full scope of the Google theft.
- The technique, entry point, and targeted systems in the Anthropic attempts.
- When the Mistral incident occurred and what, if anything, was obtained.
- The identity or affiliation of the attacker or attackers.
- How Google and Anthropic detected the activity.

## Official statements

Google's public position is that the attacker used an employee credential against a standalone cloud testing environment, that access was blocked, that operations continued normally, and that it found no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data. Google also says it is cooperating with law enforcement and has reported the matter to the SEC.

Amodei's public position is that Anthropic was not compromised, that the company is prioritizing security, and that AI developers should spend more on security even at the cost of slower model development. He also said Anthropic broadly supports legislation linking access to computing power for AI research and development to security standards or milestones.

Mistral confirmed an incident affecting its testing environments but did not provide timing, scope, or impact details.

## What remains unknown

The central unresolved question is what, beyond code, may have been taken from Google. The source distinguishes source code, training data, and model weights. Source code can be read and studied; weights are the numerical values learned during training that shape a model's responses. Google has not said whether weights were obtained. That gap matters because stolen code alone does not yield a trained model, while stolen weights would change the reproducibility risk. The source does not establish that anything beyond code was taken.

The second gap is attribution. There is no named threat actor, no shared tooling, and no established link between the three disclosures. The third gap is technical: no CVE, no exploit chain, no indicator of compromise, and no affected-version matrix is present. The fourth is defensive: the public record does not describe how either Google or Anthropic detected the activity.

## Why it matters

The cluster is less a vulnerability story than an identity and access story at the edge of non-production infrastructure. Google's description places an employee credential at the center of an incident involving valuable model code in a testing environment. Anthropic's case shows that containment can work, but the absence of technical detail means no inference about attacker capability or a shared toolchain is supportable. Mistral's disclosure puts testing infrastructure in focus without establishing a connection. The strategic signal is sustained interest in AI model intellectual property, with testing environments and employee credentials as visible weak points.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=test-environments-real-risk-google-s-gemini-4-code-theft-and-the-5ad85d)

#Google_Gemini #AI_security #credential_abuse #source_code_theft #incident_response #Anthropic