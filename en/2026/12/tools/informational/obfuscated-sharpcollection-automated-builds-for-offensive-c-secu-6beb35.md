# Obfuscated SharpCollection: Automated Builds for Offensive C# Security Tools

![Obfuscated SharpCollection: Automated Builds for Offensive C# Security Tools](obfuscated-sharpcollection-automated-builds-for-offensive-c-secu-6beb35.png)

## Overview

Obfuscated SharpCollection is an automated build and obfuscation project for a subset of offensive C# security tools associated with the SharpCollection ecosystem. It combines yetAnotherObfuscator with an Azure DevOps release pipeline that checks upstream repositories and publishes obfuscated binaries.

The project is not a complete mirror of the original SharpCollection repository. According to its documentation, Obfuscated SharpCollection contains obfuscated binaries compiled for `NetFramework 4.7 ANY_CPU`. The repository therefore serves primarily as a collection of prepared artifacts rather than a transparent source-code distribution.

The associated Azure DevOps pipeline is available at:

https://dev.azure.com/FlangvikDev/SharpRelease

## Practical use

The included tools cover several common post-compromise and red-team workflows in Windows and Active Directory environments:

- Enumerating Active Directory, AD FS, AD CS, LDAP, Group Policy, and Windows services.
- Testing Active Directory and certificate-service configuration weaknesses.
- Relaying Kerberos or other authentication traffic.
- Creating or forging certificates.
- Extracting identity information, credentials, or tokens.
- Attempting local or network privilege escalation.

This breadth makes the collection useful for controlled assessments of identity infrastructure, but it also gives an unauthorized operator a packaged set of capabilities that can affect domain trust relationships. The tools are not merely diagnostic utilities: some explicitly support credential extraction, certificate abuse, authentication relay, or privilege escalation.

## Build and release pipeline

According to the project documentation, the Azure DevOps pipeline runs nightly at `03:00`. It checks the `master` branches of the included upstream repositories, identifies branches with new commits, builds changed projects for multiple target frameworks and architectures, and publishes the resulting binaries to the Obfuscated SharpCollection repository.

This approach allows upstream changes to be incorporated without maintaining a separate manual release process. It also means that an artifact should be evaluated as part of a changing automated build chain rather than as a one-time static release.

## Available tools

The documented collection includes the following projects:

- **ADCollector** — extracts useful information from Active Directory environments.
- **ADCSPwn** — forces computer-account authentication to be relayed to Active Directory Certificate Services.
- **ADSearch** — queries Active Directory through LDAP and is documented as `.NET 4.7` only.
- **ADFSDump** — extracts data from AD FS.
- **AtYourService** — enumerates Windows services.
- **BetterSafetyKatz** — a SafetyKatz fork that retrieves a current Mimikatz version, patches signatures at runtime, and loads Mimikatz into memory through PE.
- **Certify** — identifies and exploits configuration weaknesses in Active Directory Certificate Services.
- **EDD** — enumerates domain data using a .NET implementation modeled after PowerView.
- **ForgeCert** — uses a stolen CA certificate and private key to create forged certificates for arbitrary users.
- **DeployPrinterNightmare** — installs a shared network printer by using PrinterNightmare to facilitate network privilege escalation.
- **Grouper2** — finds security-related Group Policy configuration errors.
- **Group3r** — assesses Active Directory Group Policy weaknesses.
- **KrbRelay** — provides a C# framework for Kerberos relay.
- **KrbRelayUp** — performs universal local privilege escalation in domain environments where LDAP signing is not enforced.

## Operational security and controlled use

Obfuscated binaries should be treated as untrusted code. The project documentation explicitly warns against blindly deploying the artifacts onto a real client machine or production network. It recommends inspecting binaries before execution and using isolated laboratories, virtual machines, Hack The Box environments, or comparable controlled systems.

The documentation points to dnSpy as an example of a binary-analysis tool:

https://github.com/dnSpy/dnSpy

For a legitimate assessment, the underlying source and upstream build provenance are more transparent than an opaque precompiled binary. They can then be reviewed and compiled in an isolated build environment under the applicable authorization and testing controls.

## Detection and defensive considerations

Because the collection includes identity-enumeration, credential-access, certificate-abuse, relay, and privilege-escalation capabilities, defensive monitoring should cover more than ordinary executable execution:

- Application allowlisting and endpoint controls can restrict unauthorized acquisition and execution of offensive tooling.
- Least-privilege and tiered-administration models can reduce the impact of compromised service, LDAP, AD FS, AD CS, and Group Policy identities.
- LDAP signing and channel binding, Kerberos delegation settings, certificate enrollment policies, SMB authentication behavior, and printer-service deployment can be monitored or hardened where operationally appropriate.
- EDR telemetry, Windows event logs, and network monitoring may reveal suspicious executable activity, unusual LDAP or Kerberos traffic, anomalous certificate issuance, authentication from unexpected hosts, and attempts to create printers or services.

No vendor patch applies because Obfuscated SharpCollection is not presented as a vulnerable product. Its risk is operational and arises from how the binaries and their offensive capabilities are acquired, inspected, and executed.

## Comparison with the original SharpCollection

The clearest distinction is that Obfuscated SharpCollection does not claim to contain the complete source repository of SharpCollection. It publishes obfuscated binaries, while its Azure DevOps pipeline automates upstream checks, compilation, obfuscation, and distribution.

That makes it more convenient for consumers who want prepared artifacts, but less transparent for reviewers who need to inspect source code and verify how each binary was produced. The obfuscation layer may also make unexpected behavior harder to identify during review. For reproducible assessment work, source-based inspection and independent compilation provide a stronger provenance model.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=obfuscated-sharpcollection-automated-builds-for-offensive-c-secu-6beb35)

#ObfuscatedSharpCollection #SharpCollection #ActiveDirectory #PenetrationTesting #AzureDevOps #CybersecurityTools