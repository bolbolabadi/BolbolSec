# CyberStrikeAI Intrusion Exposes 3,392 User Sessions, SSH Keys, and CI/CD Secrets

![CyberStrikeAI Intrusion Exposes 3,392 User Sessions, SSH Keys, and CI/CD Secrets](https://cybersecuritynews.com/wp-content/uploads/2026/11/AI-Powered-Hackers-Gain-Access-to-3392-User-Accounts-and-Decrypt-50-SSH-Private-Keys.webp)

## Executive summary

A major cloud and Kubernetes intrusion attributed to the CyberStrikeAI framework demonstrates how stolen sessions and trusted automation can become a path to broad identity and supply-chain access. During a four-day operation in October 2026, the attacker moved across two Amazon Web Services (AWS) accounts and seven Amazon Elastic Kubernetes Service (EKS) clusters.

Investigators reconstructed the campaign by comparing victim logs with more than 3,000 files found on the attacker's server. The evidence reportedly showed forged administrator tokens reaching 3,392 users and their active session tokens. The operator also decrypted a bastion host database, recovered 50 SSH private keys, compromised Jenkins and GitHub Actions secrets, modified production Jenkins configuration, collected Anthropic API keys from 50 hosts, and placed beacons on 19 systems.

The incident is not tied to a disclosed software vulnerability, CVE, or defective product version. It is instead a chained attack involving session theft, excessive trust, Kubernetes privilege abuse, CI/CD compromise, secret harvesting, and persistence.

## How the intrusion unfolded

The reported entry point was a stolen session associated with a Terraform runner, a service used to manage infrastructure. That access reportedly led to elevated Kubernetes privileges and allowed the operator to move through several control points.

A compromised Jenkins build controller gave the attacker access to software build and deployment workflows. Stolen cloud credentials also exposed infrastructure records and secrets beyond the systems where those credentials were originally issued. Investigators found evidence that the operator extracted GitHub Actions secrets and changed the production Jenkins configuration so that execution occurred before its approval check.

The identity system became the operation's largest-impact component. Forged administrator tokens reportedly opened access to 3,392 users and their live session tokens. Such tokens can allow an attacker to act as an already authenticated user without knowing the user's password.

The figure needs careful interpretation: the supplied intelligence does not establish that the operator manually signed in as all 3,392 users. Instead, it describes the population of accounts and active tokens exposed to the forged administrator capability.

## SSH keys and potential persistent access

The operator reportedly decrypted the database of a bastion host and recovered 50 SSH private keys. If the corresponding accounts remained valid and trusted, those keys could provide remote access without interactive password authentication.

The report does not establish that every recovered key was tested or used, nor that the keys mapped one-to-one to 50 separate machines. Even so, the discovery creates a significant persistent-access concern because private keys are reusable until revoked or rotated.

## CI/CD compromise as a force multiplier

Build and deployment systems were not merely additional compromised hosts; they became pathways to other assets. GitHub Actions secrets can expose credentials for multiple downstream services. Jenkins configuration can determine which checks run before production deployment.

By moving execution ahead of its approval check, the attacker undermined a preventive control. A compromised CI/CD control plane can therefore turn one initial foothold into unauthorized artifact modification, secret theft, trusted execution, and movement into production systems even when the application and infrastructure were initially secure.

## Covert access and Kubernetes rootkit

Researchers at Wiz reportedly found a custom rootkit on compromised Kubernetes nodes. It masqueraded as a font configuration service and used DNS traffic for communication. The sample had zero detections on VirusTotal when examined, although no file hash was disclosed in the supplied material.

That combination illustrates the limits of signature-based detection. Without a published hash, defenders cannot reliably perform hash matching against the sample. Behavioral signals remain important, including unexpected DNS traffic, processes disguised as font-configuration services, anomalous Kubernetes workloads, and signs of the 19 reported beacons.

## AI services as an additional secret source

The operator reportedly collected Anthropic API keys from 50 hosts and searched employee AI coding-assistant histories for production sign-on credentials. These findings broaden the attack beyond conventional cloud and CI/CD paths.

AI coding assistants may retain source code, configuration snippets, deployment commands, credentials, or other sensitive context in conversation histories. If those histories were accessible to the attacker, they could function as an indirect repository of production secrets. The supplied intelligence does not provide details about which AI products stored the histories or how access was obtained, so the exposure should be characterized as reported behavior rather than a separate confirmed product vulnerability.

## Scope and evidence

The reported operation spanned:

- Two Amazon Web Services (AWS) accounts
- Seven Amazon Elastic Kubernetes Service (EKS) clusters
- 3,392 exposed users and active session tokens
- 50 recovered SSH private keys
- Anthropic API keys collected from 50 hosts
- Beacons deployed on 19 hosts
- Terraform runner, Jenkins, and GitHub Actions environments
- A bastion host and its database
- Compromised Kubernetes nodes

Investigators determined the scale by correlating security logs from the victim with more than 3,000 exposed files on the attacker's server. This combination provided visibility into both actions inside the cloud and collected artifacts that were not represented in the original logs.

Resource names such as `csai-escape`, `csai-pentest-role`, and `csai-probe` may help narrow an investigation. They are not unique indicators and cannot independently establish compromise.

The source also discusses ARTEX operator servers and a separate campaign involving more than 220 proxy IPs. Those cases provide comparative context, but the supplied intelligence does not establish that the ARTEX activity and the CyberStrikeAI intrusion were part of the same campaign.

## Why the impact is serious

The practical severity is high because the operation combined privileged cloud access, mass session exposure, secret theft, CI/CD control bypass, recovered private keys, and persistence mechanisms. The number of potentially reachable identities and secrets is large even where actual use of every credential was not established.

The intrusion also depended on trust relationships rather than one public-facing flaw. A stolen Terraform-runner session apparently provided the initial foothold, while reusable credentials, broad authorization, and exposed build secrets enabled lateral movement.

No affected product versions or CVEs are listed. Accordingly, no particular release of AWS, EKS, Jenkins, GitHub Actions, Terraform, or another product should be described as vulnerable based on this incident. The failure mode lies in exposed credentials, reusable sessions, excessive privilege, insufficient isolation, and compromised build infrastructure.

## Expert insight

This campaign illustrates a shift from isolated endpoint compromise to identity-plane and delivery-plane domination. The attacker did not need a conventional remote code execution exploit to reach sensitive material. A stolen automation session became an entry point, Kubernetes permissions amplified access, and CI/CD systems supplied secrets and trusted execution paths.

The most important analytical distinction is between exposed capability and confirmed use. The 3,392 accounts define the potential impersonation surface, while the available information does not prove that the attacker manually acted as every user. Similarly, 50 SSH keys were recovered, but the report does not establish that all were used. The severity still remains high because the breadth of credential access, administrative identity control, and persistence greatly increases the probability of consequential misuse.


#CyberStrikeAI #AWS #EKS #CloudSecurity #IdentityCompromise #SupplyChainSecurity