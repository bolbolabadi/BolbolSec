# OtterCandy Campaign Uses Fake Git Projects and ClickFix Lures in Two-Track Developer Targeting Operation

![OtterCandy Campaign Uses Fake Git Projects and ClickFix Lures in Two-Track Developer Targeting Operation](https://cybersecuritynews.com/wp-content/uploads/2026/12/North-Korea-Linked-Hackers-Use-Malicious-Git-Projects-and-ClickFix-to-Spread-OtterCandy-Malware.webp)

## Campaign Overview

Reporting published on 2026-12-15 documents an ongoing, dual-path malware distribution operation spreading the **OtterCandy** credential stealer and remote-access tool. Investigators at **Security Alliance** correlated four sets of observations to one operator on 2026-12-10, citing shared staging servers, a Polygon-hosted control-plane, and successive malware builds as the linking artifacts. The operator is tied to North Korea's **Contagious Interview** campaign with moderate confidence.

## Distribution Paths

### Path 1 - Recruitment-Fraud Git Project

A LinkedIn recruiter impersonating a representative of **DeAI Solutions** delivered a "smart-contract coding test" to a developer candidate. The archive reused files from a public Hardhat project as cover, but it shipped with a preconfigured `.git` directory. The local configuration defined a Git **clean filter**, which Git invokes when processing files before comparing or staging them.

Running benign developer commands such as `git status` or `git diff` triggers the filter and initiates the payload download. Editors that poll Git status in the background can also fire the trigger, meaning the developer does not have to build the project or install dependencies. No Git hook is used. The attack relies on the fact that a normal `git clone` does not propagate the sender's `.git/config`; the operator instead relies on a downloaded archive that preserves the malicious configuration. The lure imagery references a **Fossil SCM** repository type, while the underlying payload delivery mechanism uses Git metadata.

### Path 2 - ClickFix Website Lure (observed 2026-12-09)

A separate website surfaced a ClickFix-style prompt - a fake verification or repair message instructing visitors to paste a command into a system tool. On **macOS**, the instruction led to Terminal execution of OtterCandy. On **Windows**, the prompt delivered a portable **Notepad++** package containing a malicious plugin acting as a separate backdoor. The macOS ClickFix lure reportedly used the commercial **ErrTraffic** kit to serve the prompt. Security Alliance did not establish whether the Windows backdoor was operated by the same actor or whether the traffic-routing service diverted Windows visitors to a different customer.

## Malware: OtterCandy

OtterCandy is a credential stealer and remote-access implant with the following reported capabilities:

- Theft of browser-stored logins (Firefox support was added during the observed build cycle)
- Theft of cryptocurrency wallet contents
- Theft of clipboard data
- Theft of developer secrets (API keys, tokens, source credentials)
- Remote shell access to infected hosts

Between **2026-11-20** and **2026-12-09**, researchers observed OtterCandy advance from version **1.5.13** to **1.5.18**, with Firefox support added and the list of targeted browser extensions growing from **41 to 76** entries. The active versioning cadence indicates a maintained toolset rather than a one-off campaign.

## Infrastructure and Command-and-Control

Both OtterCandy delivery paths use a **Node.js** loader that does not embed the control server address directly. Instead, the loader queries a **Polygon** smart contract for the current server location. The contract stores the server address, not the malware payload, which allows the operator to rotate C2 endpoints for already-deployed implants without re-pushing the loader. Security Alliance describes this indirection as consistent with the broader **EtherHiding** technique previously associated with North Korean operations.

## Timeline

- **2026-11-20**: OtterCandy v1.5.13 observed.
- **2026-11-20 - 2026-12-09**: Five successive OtterCandy builds observed (1.5.13 → 1.5.18), with Firefox support added and the targeted extension list expanding from 41 to 76.
- **2026-12-09**: ClickFix-serving website observed; macOS visitors receive OtterCandy via Terminal execution, Windows visitors receive a portable Notepad++ plugin backdoor. At least one victim reports a loss of approximately $7,000.
- **2026-12-10**: Security Alliance publishes consolidated investigation tying the four observation sets to one operator.
- **2026-12-15**: Public reporting of the campaign.

## Targeted Sectors and Geographies

The recruitment path targets **software developers**, particularly those working in or applying to cryptocurrency and smart-contract-adjacent roles (the pretext was a smart-contract coding test delivered under the cover of a fictitious DeAI Solutions recruiter). The ClickFix path targets **general internet users** landing on the lure site, with separate payloads for **macOS** and **Windows** visitors. Specific geographic targeting is not stated in the source material.

## Attribution

- **Claim**: The OtterCandy operator is part of North Korea's Contagious Interview campaign.
- **Source**: Security Alliance investigation published 2026-12-10.
- **Confidence**: Moderate, as reported by Security Alliance. Linking artifacts include shared staging servers, a Polygon-hosted control-plane, and successive malware builds.
- **Claim about Windows backdoor**: Security Alliance did not establish whether the Windows-side Notepad++ plugin backdoor was operated by the same actor.

## Defender-Relevant Indicators (as reported)

- Unsolicited project archives containing a preconfigured `.git` directory with custom `clean` filter definitions.
- Project archives delivered in lieu of a clonable repository (i.e., a `.zip`/`.tar` rather than a git URL).
- ClickFix-style website prompts instructing visitors to paste commands into Terminal or PowerShell.
- Delivery of portable Notepad++ packages with bundled plugin DLLs from untrusted sources.
- Node.js loaders that resolve C2 endpoints by reading state from a Polygon smart contract.
- OtterCandy user-agent or process artifacts tied to versions 1.5.13 through 1.5.18, including Firefox credential-harvesting modules.

## Out-of-Scope Items

No CVE records are linked in the source material. Specific product versions for Notepad++, Node.js, Git, Hardhat, or the targeted browsers are not provided in the source material. The exact Polygon contract address and the staging server URLs are not disclosed in the provided context.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ottercandy-campaign-uses-fake-git-projects-and-clickfix-lures-in-92d55e)

#OtterCandy #ClickFix #North_Korea #Contagious_Interview #Social_Engineering #CryptoTheft