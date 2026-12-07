# 13 Malicious NuGet Packages Turn Fake .NET Job Assessments Into Build-Time Malware Traps

![13 Malicious NuGet Packages Turn Fake .NET Job Assessments Into Build-Time Malware Traps](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjt0w3YJQrn6VoUVUTTj46NLfeL_JJE-sDoxKsuBe-_OxBtQ3iX8AZTZ1CEn39-N5TGKYd-0ZKdOT43UwAWUbpIXlFdDwhyphenhyphenEKpkQVVJYJVodQRHyz0pJeKEvJIJgUpAEQqXizajmrriq9Mj1aqioeK1Zug__X26Ra4HwzFg8ImTajGc6b7Ck9LW2OCIpPoa/s1600/dotnet.jpg)

## Executive summary

A supply-chain campaign is using fake take-home job assessments to deliver 13 malicious packages through NuGet. Most are disguised as WinUI 3 or WPF button controls, allowing the lure to fit naturally into a Windows .NET assessment repository. According to Socket security researcher Kush Pandya, the versions analyzed execute the malicious payload when the project is built or run.

That build-time trigger is the campaign's defining technical feature. It places malicious execution inside a routine .NET development workflow, where a package can gain access to the developer's source code, credentials, CI secrets, and build outputs. The supplied source material does not identify the package names, describe the payload's post-execution capabilities, provide download counts, or confirm whether the packages remain available in NuGet, so those details cannot be assessed from the available evidence.

This incident is not a vulnerability in WinUI 3, WPF, NuGet, or the .NET client. It is deliberate registry-content poisoning aimed at developers who may reasonably trust an assessment's dependency instructions because they appear to originate from a hiring process.

## How the campaign abuses developer trust

The attack begins with social engineering. A job candidate receives what appears to be a legitimate technical assessment, complete with source code and a project file that references a newly published NuGet package. The package name and description appear designed to support the assignment. Most of the 13 packages are themed as WinUI 3 and WPF button controls, creating a plausible technical reason for a Windows .NET developer to restore the dependency.

The deceptive choice of WinUI 3 and WPF matters because these are familiar UI technologies within the Microsoft development ecosystem. A package that supplies a button control can appear ordinary in a project file, dependency list, or automated restore transcript. The candidate may focus on completing the assessment rather than independently validating every package introduced by the supplied repository.

Once the reference is accepted, the analyzed package versions use the build process itself as the delivery trigger. A routine `dotnet restore` or `dotnet build` can invoke package-defined build logic without requiring a developer to run a separate suspicious executable. This shifts the malicious activity into a phase that is both common and operationally trusted.

## Why build-time execution raises the risk

Build-time execution gives malicious code a privileged starting position. On a developer workstation, it may run with access to proprietary source code, local credentials, SSH keys, API tokens, cloud authentication data, and sensitive configuration files. The evidence does not establish which of these assets the payload actually collects or modifies, so the campaign's exact post-compromise behavior remains unknown.

Continuous integration environments can present an even broader exposure. Automated build runners commonly hold deployment credentials, package-publishing tokens, signing material, repository access, and cloud secrets. If an attacker can execute code within that trust boundary, the consequences can extend beyond the individual candidate and into the organization's software supply chain.

The source context does not state whether the packages were built for CI, how many developers restored them, or whether any downstream artifacts were compromised. Nevertheless, the mechanism is inherently dangerous because it can execute before a human has an opportunity to recognize that the assessment carried a malicious dependency.

## The blind spot in conventional vulnerability scoring

The incident has no linked CVE because it is not a flaw in a legitimate software product. The packages themselves are malicious artifacts, and there is no vulnerable version of WinUI 3, WPF, or NuGet to remediate through a vendor update. An automated technical score of zero therefore reflects the absence of vulnerability records rather than the absence of technical risk.

This is a low-friction malware-distribution campaign with a credible social-engineering entry point and automatic execution in a high-trust workflow. Its effectiveness depends primarily on candidates trusting an unfamiliar package because it appears inside an assessment repository.

The available evidence also supports an important qualification: the quoted statement refers to "the versions we analyzed." That wording indicates that behavior may vary by published version. Incident triage should therefore be based on the exact package ID and version involved rather than assuming that every package sharing a name is malicious.

## Where exposure can occur

The primary target population is Windows .NET developers participating in take-home assessments, particularly junior and mid-level candidates who may have less experience evaluating unfamiliar dependencies. The supplied source does not establish a broader targeting profile or provide download and infection figures.

Two settings warrant particular attention:

- **Developer workstations:** A locally executed build can expose source code and credentials available to the current user or build process.
- **CI/CD runners:** A hosted runner may contain organization secrets and the ability to influence downstream builds or published artifacts.

The source identifies Windows .NET development and NuGet as the relevant ecosystem. It does not explain whether the packages function on non-Windows systems, and their behavior there cannot be inferred from the available excerpt.

## Defensive priorities

The appropriate response is not a framework upgrade or CVE-based patch cycle. Defensive value comes from controlling which packages a build can resolve, reviewing package-defined build behavior, and limiting what an untrusted build can access.

Package provenance deserves particular scrutiny. A package introduced by an assessment should not inherit trust merely because it appears in a legitimate registry such as NuGet or inside a cloned repository. Assessment scaffolding, project files, dependency lists, and build targets should be reviewed as one unit of untrusted code.

Version locking also matters. `packages.lock.json` and `RestoreLockedMode` can prevent a build from silently accepting a different dependency version than the one that was reviewed. The supplied source does not establish whether the attacker republished package versions, but locked restores remain a useful control against dependency drift in general.

For CI, package allowlists or curated internal feeds can reduce the set of dependencies available to assessment projects. Ephemeral runners without production credentials can further contain the potential impact of build-time execution. These controls do not determine whether a package is malicious, but they can reduce both reach and consequence.

## Known and unknown indicators

The available reporting establishes the package count, the fake-assessment theme, the WinUI 3 and WPF control motif, and the build-or-run execution condition in analyzed versions. It also names Socket security researcher Kush Pandya as the source of the technical characterization.

The supplied excerpt does not provide package IDs, publisher identities, hashes, command-and-control infrastructure, payload behavior, download counts, infection telemetry, or registry removal status. Defenders should not infer those indicators from the general campaign description alone.


#NuGet #.NET_Security #SupplyChainSecurity #Malware #CI_CD #Windows_Development