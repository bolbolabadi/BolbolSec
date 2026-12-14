# Jenkins Git client Plugin exposes repository credentials during Git LFS pulls — CVE-2026-148491

![Jenkins Git client Plugin exposes repository credentials during Git LFS pulls — CVE-2026-148491](jenkins-git-client-plugin-exposes-repository-credentials-during--b9485e.png)

## Executive summary

CVE-2026-148491 covers the Jenkins Git client Plugin 6.7.1 and every earlier release. During a Git LFS pull, the plugin makes the credentials configured for the repository available to any server that requests them, rather than restricting them to the intended repository host. An attacker who can control the contents of a Git repository that a Jenkins job or workflow builds can therefore capture the credentials Jenkins holds for that repository.

The weakness is a credential-handling flaw rather than a remotely reachable flaw in the Jenkins controller: it requires influence over repository content plus a Git LFS operation in an affected job. The supplied record rates the issue Medium with CVSS 4.3, and no known exploitation, public proof of concept, or active campaign is reported in the available data.

## Affected systems

- **Product:** Jenkins Git client Plugin, version 6.7.1 and all earlier releases.
- **Deployment context:** Jenkins controllers, agents, and job or pipeline environments running the plugin and performing Git LFS pulls from a Git repository.
- **Credential exposure:** the risk follows the credentials configured for the affected repository, not a single credential type. Repository access tokens, personal access tokens, SSH key material, or other secrets held in the job's Git configuration can all be disclosed.

The available advisory data does not identify the release that fixes the issue, so the upgrade target has to be confirmed in the plugin's official release notes or security advisory before a specific version is treated as remediated.

## Root cause and attack vector

The defect sits in the Git LFS request path. Instead of binding the configured Git credentials to the intended repository server, the plugin offers them to whichever server asks for them during the LFS exchange. The trust decision that normally protects a credential — which host is allowed to receive it — is effectively delegated to the remote endpoint.

That inversion is what makes repository content the attack surface. A contributor able to modify branches, commits, tags, or LFS-related configuration can point the LFS operation at a server they operate, and Jenkins will present the repository's credentials to that server during the pull. No authentication against the Jenkins controller itself is required, and no direct network path to the controller is needed beyond the normal build trigger.

The attack therefore depends on two conditions aligning: an attacker with meaningful influence over the repository's contents, and a Jenkins job or workflow that performs a Git LFS pull against that repository. Both conditions are common in pipelines that build pull requests or other externally submitted code.

## Exploitability, impact, and threat activity

- **Known exploitation:** none reported in the supplied record. There is no public proof-of-concept exploit or active exploitation campaign referenced, so active exploitation cannot be confirmed from the available information.
- **Preconditions:** repository-content control, and an affected Git LFS operation running in Jenkins.
- **Impact:** disclosure of the credentials configured for the affected repository. The downstream consequence depends on the credential's privilege — a narrowly scoped read token is a contained incident, while a broadly privileged personal access token can extend well beyond a single repository.
- **Scoring caveat:** the record provides the CVSS 4.3 score and Medium rating but no vector string, no detail on credential types, and no exploitation telemetry, so the precise rationale for the vector cannot be reconstructed from this data alone.

## Mitigation

The primary mitigation is moving to a Git client Plugin release that is explicitly documented as no longer affected by CVE-2026-148491. Because the fixed version is not named in the supplied data, treating an unspecified later build as patched is a weaker position than confirming the version in the plugin's own release or security advisory.

While the upgrade is pending, the following measures reduce exposure:

- Git LFS pulls can be limited to repositories whose contents are not influenced by untrusted or only partially trusted users.
- Contributors who can alter branches, commits, tags, or LFS-related content can be treated as able to reach the credential-disclosure path, since the request originates from repository data rather than from the build definition.
- Job and pipeline access can be scoped to the minimum Git and Git LFS permissions required, using narrowly scoped, short-lived, revocable credentials where the credential type allows it.
- High-value credentials, such as broadly privileged personal access tokens or administrative-level material, can be kept out of repositories accessible to untrusted contributors.
- Pipeline and job definitions can be reviewed for Git LFS steps operating against externally controlled repositories.

## Detection and monitoring

- Git client Plugin activity, Git LFS requests, and outbound network logs can be reviewed for connections to nonstandard or newly registered LFS endpoints, then correlated with jobs that pull attacker-influenced repositories.
- On instances that processed untrusted Git LFS content before remediation, rotating or revoking the affected repository credentials is the safest end state, since the advisory data gives no evidence that exposure can be ruled out retroactively.

The supplied source contains no fixed version, no vendor-provided workaround beyond limiting exposure, and no detection signatures, so those points remain to be confirmed against the corresponding Jenkins security advisory.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=jenkins-git-client-plugin-exposes-repository-credentials-during--b9485e)

#Jenkins #GitClientPlugin #CVE_2026_148491 #CredentialLeakage #GitLFS #SupplyChainSecurity