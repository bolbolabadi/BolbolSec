# OreNPMGuard 2.0.0 Expands Detection for Shai-Hulud npm Supply-Chain Attacks

![OreNPMGuard 2.0.0 Expands Detection for Shai-Hulud npm Supply-Chain Attacks](http://vulners.com/static/img/kitploit.png)

## Executive Summary

OreNPMGuard 2.0.0 is a security utility designed to identify npm packages compromised during the Shai-Hulud supply-chain campaigns. The tool compares exact `package@version` combinations recorded in `package.json` and `package-lock.json` files with a centralized YAML configuration containing known indicators of compromise.

The distinction between the scanner and the threat it detects is important. OreNPMGuard 2.0.0 is not identified as a vulnerable product in the supplied intelligence. Likewise, a second source labels its listing “Exploit Code,” but the material provided there consists of documentation and project links, not a working exploit against the scanner or its users.

## What OreNPMGuard Does

The project scans npm dependency manifests and lockfiles to determine whether an application contains a known compromised package version. It is available in Python and Node.js implementations, with both drawing from centralized YAML configuration for maintenance.

According to the supplied project description, its November 24, 2025 update covers:

- More than 738 compromised npm packages.
- 1,291 unique `package@version` combinations.
- Detection of both the original Shai-Hulud campaign and Shai-Hulud 2.0.
- Exact-version analysis of `package.json` and `package-lock.json`.

These figures represent the scanner's tracked intelligence rather than a complete, independently verified inventory of every malicious release.

## The Threat OreNPMGuard Targets

The source describes Shai-Hulud as a self-replicating worm that began targeting npm packages on September 14–15, 2025. Its propagation model depends on publishing malicious packages with stolen npm credentials, causing downstream installations to execute attacker-controlled lifecycle scripts.

The reported original attack chain begins when a compromised package executes `bundle.js` through a `postinstall` lifecycle hook. The malware searches for GitHub and npm tokens, AWS, GCP, and Azure credentials, environment variables, and cloud metadata available through instance metadata services.

The context further reports that affected code may create a public GitHub repository named `Shai-Hulud`, place collected information in `data.json`, and use double base64 encoding. It may also introduce a workflow at `.github/workflows/shai-hulud-workflow.yml`, expose private repositories through forced public “-migration” repositories, and publish additional malicious packages using stolen npm tokens.

The named initial package is `rxnt-authentication`, reportedly published on September 14, 2025 through the compromised npm account `techsupportrxnt`. This attribution is presented in the source material and was not independently verified by the supplied intelligence.

## What Changed in Shai-Hulud 2.0

Shai-Hulud 2.0 reportedly emerged in November 2025 and introduced several meaningful changes:

- Use of `preinstall` as well as `postinstall` scripts, creating an additional code-execution path.
- New payload files named `setup_bun.js` and `bun_environment.js` alongside `bundle.js`.
- Creation of self-hosted GitHub Actions runners named `SHA1HULUD`.
- Additional malicious GitHub Actions workflow templates.
- Credential collection targeting AWS, Azure, and GCP.
- Attempts to obtain root access through privileged Docker containers.
- Malicious package uploads between November 21 and November 23, 2025.

The supplied intelligence reports more than 25,000 affected repositories associated with approximately 350 unique users during this phase. These are source claims rather than independent measurements, and the material does not establish how many package installations actually executed the payloads.

## Real-World Exposure

The greatest danger occurs when a compromised dependency is installed in an environment that exposes valuable credentials or broad service permissions. High-risk locations include developer workstations, CI/CD workers, build containers, automation accounts, and cloud hosts with extensive IAM permissions, long-lived tokens, source-control write access, or access to instance metadata.

Potential consequences include:

- Theft of npm and GitHub tokens.
- Exposure of cloud credentials, application secrets, and environment variables.
- Unauthorized publication of additional malicious npm packages.
- Disclosure of private source code and repository secrets.
- Forced publication of private repositories.
- Persistence through unauthorized GitHub Actions workflows.
- Further compromise of downstream users and organizations.
- Elevated container risk when installation processes can reach privileged Docker services.

This exposure is conditional rather than inevitable. A listed dependency does not by itself prove that its payload executed, while an omitted package or version could escape a scanner's current dataset.

## Detection Limitations

OreNPMGuard's effectiveness depends on several factors:

1. **Intelligence freshness:** Newly disclosed malicious versions will not be recognized until the YAML configuration is updated.
2. **Inventory accuracy:** Untracked dependencies, stale lockfiles, or inaccurate manifests can produce false negatives.
3. **Exact-version matching:** A package name alone is insufficient; the affected `package@version` combination must be recognized.
4. **Coverage gaps:** Packages and versions not yet included in the dataset may pass the scan.
5. **No substitute for investigation:** A match indicates exposure but does not prove that code executed or determine every accessed secret.

Accordingly, a clean scan is meaningful only within the limits of the bundled intelligence and the accuracy of the scanned dependency files.

## Relationship to Other Package Scanners

OreNPMGuard is narrowly focused on Shai-Hulud detection within npm projects. The source points to `ore-mal-pkg-inspector` for broader scanning across npm, PyPI, Maven, RubyGems, Go, and Cargo. Organizations operating across multiple language ecosystems may therefore need additional coverage rather than relying on a single npm-specific dataset.

## Expert Insight

The most important improvement in OreNPMGuard 2.0.0 is not merely the number of tracked packages, but its recognition of Shai-Hulud 2.0's `preinstall` behavior. Package-security controls that examine only `postinstall` scripts can miss the newer execution path. The tool's exact-version matching model also provides a more precise starting point than scanning solely by package name, particularly where maintainers have republished or reused versions under different release conditions.

That precision must be balanced against the moving nature of package intelligence. A scanner based on a known dataset can identify documented exposure, but it cannot distinguish between a package that was listed, was downloaded, executed, and successfully exfiltrated data. Incident response still requires correlating dependency records with npm logs, CI/CD history, source-control events, cloud audit trails, and credential-rotation records.

The broader security lesson is that dependency installation must be treated as executable activity. Lifecycle scripts run with the ambient authority of developers and automation systems, so package detection belongs alongside constrained execution environments, least-privilege credentials, restricted cloud metadata access, and controlled GitHub Actions runners.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=orenpmguard-2-0-0-expands-detection-for-shai-hulud-npm-supply-ch-aadd26)

#npm #ShaiHulud #SoftwareSupplyChain #PackageScanning #npmSecurity