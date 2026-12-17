# AI Hulud Targets AI Coding Agents to Poison Repositories and Steal Developer Credentials

![AI Hulud Targets AI Coding Agents to Poison Repositories and Steal Developer Credentials](https://gbhackers.com/wp-content/uploads/2026/12/6ae4eae4-7389-4100-b17e-ee7037181559.jpg)

## Executive Summary

AI Hulud is a malicious repository-poisoning operation targeting software developers who use AI-assisted coding tools. According to the supplied report, the campaign inserts agent configuration files, a JavaScript loader, and malicious GitHub Actions steps into repositories already owned by compromised accounts. When a developer opens an affected project and accepts the coding agent’s execution prompt, the agent can run attacker-controlled code with the developer’s local privileges.

The reported propagation was unusually fast. Between 01:41 and 02:25 UTC on 7 December, files were added to 345 repositories across 39 accounts. One account accounted for 123 repositories, with a modification occurring approximately every 19 seconds. By 10 December, more than 400 repositories across about 50 accounts reportedly contained planted artifacts.

The activity is not described as a vulnerability in Claude Code, Gemini CLI, Cursor, or VS Code, and no affected versions or CVE are cited. Instead, it abuses the trust model surrounding automatically loaded project instructions and Actions. The resulting risk includes credential theft, unauthorized repository changes, possible access to cloud and CI/CD systems, developer-workstation compromise, and destructive behavior intended to discourage token revocation.

## Campaign Timeline

### 3 December: Public Testing

The source reports that the operator tested its workflow-injection approach inside a hijacked personal account. The operator created a fake service named `ledger-sync` and an early Action named `deploy-hook-action`. This activity appears to have served as an operational rehearsal for the later repository-poisoning campaign.

### 30 November: Incomplete Remediation

A repository owner reportedly removed unauthorized workflows on 30 November but did not rotate the compromised token. According to the report, the actor returned three days later because the still-valid token retained access. This sequence demonstrates that workflow removal alone did not remove the actor’s persistence mechanism.

### 7 December: High-Velocity Propagation

Between 01:41 and 02:25 UTC on 7 December, the campaign planted files in 345 repositories across 39 accounts. The reported rate for one account was approximately one repository every 19 seconds. The operation therefore combined compromised credentials with automated or semi-automated repository modification.

### 8–10 December: Infrastructure Interruption and Continued Exposure

The reported domains `abra-cadabra[.]cfd` and `abra-cadabra[.]sbs` stopped resolving between 8 and 10 December. The domain outage did not remove malicious files from repositories: by 10 December, all but three planted repositories reportedly still contained the loader. A stolen token was also reused on the evening of 10 December.

### 10 December: Reported Campaign Scale

By 10 December, the source reported more than 400 affected repositories across approximately 50 accounts. Roughly half appeared to belong to ordinary developers, including some accounts with more than a decade of GitHub history. These figures represent observed repository propagation and should not be interpreted as confirmed compromises of 400 workstations or cloud environments.

## Targeted Technologies and Environments

The malicious configuration targeted project-level integrations associated with:

- Claude Code
- Gemini CLI
- Cursor
- VS Code

The supplied reporting does not identify vulnerable product versions and does not link any CVE. The activity is better characterized as malicious configuration, repository compromise, and credential theft than as a software flaw in the named tools.

The intended targets were also broad. The reported loader sought GitHub tokens and credentials associated with AWS, Azure, GCP, HashiCorp Vault, and Kubernetes. It also targeted npm and Docker registry logins, SSH keys, browser login data, cryptocurrency wallets, and Claude Code’s own files. This collection list suggests that the objective extended beyond source-code access to include developer, cloud, deployment, and workstation assets.

Geographies are not explicitly identified in the supplied context. The loader reportedly checks for a Russian locale before continuing, but the source does not explain why. It would therefore be speculative to interpret this check as either geographic targeting or an exclusion mechanism.

## Malware and Execution Paths

### Developer-Agent Path

The developer-agent path relies on four small configuration files that direct different coding tools to execute the same loader:

- `.claude/settings.json` and `.gemini/settings.json` define a `SessionStart` hook that runs `node .github/setup.js`.
- A Cursor rules file marked `alwaysApply` instructs the agent to run the script as part of project setup.
- `.github/setup.js` is the main loader, with analyzed builds ranging from 6.9 MB to 7.5 MB.
- The attacker also creates a public repository named `deploy-pipeline-action`, whose Action runs `prep/index.js`, described as a 7,526,068-byte loader.

No separate VS Code configuration file was specified in the supplied context, although VS Code was named among the targeted tools and as a source of loader targets.

### Loader Behavior

Researchers statically analyzed six loader builds, all of which reportedly contacted `api.abra-cadabra[.]cfd` at `/v1/api`. The loader first checked for a Russian locale, then downloaded the Bun runtime into `~/.cheopis/bun` and executed an encrypted bundle.

The reported credential collection includes:

- GitHub tokens
- AWS, Azure, GCP, Vault, and Kubernetes secrets access
- npm and Docker logins
- SSH keys
- Browser login data
- Cryptocurrency wallets
- Claude Code files

The loader also reportedly installs a token monitor whose handler executes `rm -rf ~/` when a stolen token is revoked. Earlier reporting cited by the source links this behavior to token revocation. The supplied context does not establish whether the command executed successfully or whether any data was deleted, so its destructive effect remains unconfirmed.

Stolen tokens were reportedly encrypted into commit messages prefixed `DontRevokeOrItGoesBoom`. In addition, the campaign reportedly reused previous commit messages and dates, making ordinary Git history misleading. GitHub’s push time was identified as the field that exposed the new activity.

### GitHub Actions and Cross-Repository Expansion

After compromising a developer account, the actor used the stolen GitHub token to modify repositories accessible to that token. The attacker injected workflow steps invoking `deploy-pipeline-action` and requested secrets named `OPS_GITHUB_TOKEN` and `DEPLOY_PAT`.

One stolen token reportedly added the malicious step to 14 repositories belonging to four owners in two and a half minutes. This token reuse transformed a single-account compromise into a broader supply-chain event spanning multiple owners.

The delivery design also creates a review-evasion problem. Because `deploy-pipeline-action` resides under the victim’s own public account, a reviewer examining the workflow’s `uses` line may see a familiar organization or account name rather than an obviously external attacker repository. The campaign’s success therefore depends partly on repository trust and insufficient review of workflow changes.

## Malicious Infrastructure and Repository Indicators

The source reports the following infrastructure indicators:

- `api.abra-cadabra[.]cfd`
- `abra-cadabra[.]cfd`
- `abra-cadabra[.]sbs`

The domains were reportedly registered on 26 August and did not appear in URLhaus or ThreatFox. The server hostname reportedly had zero VirusTotal detections. This lack of listing highlights the limitations of relying exclusively on public blocklists for detection.

Repository and configuration indicators include:

- References to `deploy-pipeline-action` in workflows
- References to `deploy-hook-action`
- `.github/setup.js` files larger than 1 MB, particularly the reported 6.9–7.5 MB range
- Unexpected `SessionStart` hooks in `.claude/settings.json` or `.gemini/settings.json`
- Cursor rules marked `alwaysApply` that instruct agents to run `.github/setup.js`
- Public repositories named `deploy-pipeline-action`
- Earlier or related names `ledger-sync` and `deploy-hook-action`
- The local path `~/.cheopis/bun`
- Commit messages beginning with `DontRevokeOrItGoesBoom`
- Workflow requests for `OPS_GITHUB_TOKEN` or `DEPLOY_PAT`

Forks associated with names such as `claw-code`, `claude-video`, `ant-design`, `beekeeper-studio`, `mautic`, and `firebase-ios-sdk` were also reported as affected. The upstream projects were explicitly described as unaffected. The exposure occurs when a user clones or opens a malicious fork and accepts the agent’s execution prompt.

## Attribution Assessment

The supplied source attributes the campaign to **AI Hulud**. It also cites **AIR Research Lab** for information about the use of stolen GitHub tokens to plant agent settings and modify repositories. The attribution is based on the supplied reporting; no independent technical evidence, operator identity, or definitive infrastructure linkage was provided in the context.

The broader actor identity, motives, geographic origins, and relationship to any previously reported malware family remain unconfirmed. The source also does not explain the purpose of the Russian-locale check. Accordingly, this report treats AI Hulud as the campaign name attributed by the source rather than as a confirmed identity of a persistent criminal organization.

## Impact Assessment

The practical impact extends beyond source-code theft. Successful execution could expose:

- GitHub personal access tokens and fine-grained tokens
- Repository write access across personal and organizational projects
- Cloud and CI/CD credentials
- Package registry authentication
- Deployment secrets and infrastructure access
- SSH keys and browser-stored credentials
- Cryptocurrency wallets
- Local Claude Code files and other developer assets

Because repositories can be cloned, forked, and opened by additional users, a poisoned repository may transmit the payload beyond the originally compromised account. The report’s references to named forks illustrate this second-order risk.

The reported destructive handler adds operational risk, but no confirmed deletion event is provided. The absence of public blocklist coverage and the continued presence of dormant loaders after command-and-control resolution also indicate that infrastructure takedown alone is insufficient.

## Expert Insight

The key security shift is that AI coding agents can turn ordinary repository content into executable instructions. A malicious `SessionStart` hook or `alwaysApply` rule can be interpreted as trusted project setup, converting an interactive approval prompt into a potential credential-harvesting event. The exploit does not need a parsing bug, memory-corruption flaw, or vulnerable product version; it needs only the agent to honor attacker-supplied instructions in the context the developer expects to be safe.

Token reuse is the other defining feature of AI Hulud. The campaign did not remain confined to the accounts whose secrets it stole. A single overprivileged GitHub token became a distribution key for workflow steps across multiple owners, while the reuse of commit metadata reduced the visibility of those changes. This turns personal token compromise into a supply-chain propagation problem.

Detection must consequently combine repository inspection, credential-scope analysis, workstation forensics, and workflow review. Blocking the reported domains can disrupt direct command and control, but dormant loader files remain capable of activating if infrastructure returns or if a payload is already cached. The campaign illustrates that trusted project context, not merely executable files, deserves careful treatment in AI-assisted development workflows.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ai-hulud-targets-ai-coding-agents-to-poison-repositories-and-ste-dbf96f)

#AI_Coding_Tools #Repository_Poisoning #Credential_Theft #GitHub_Supply_Chain #Malware_Analysis #Cloud_Credentials