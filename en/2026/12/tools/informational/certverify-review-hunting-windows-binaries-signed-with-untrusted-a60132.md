# CertVerify Review: Hunting Windows Binaries Signed with Untrusted Certificates

![CertVerify Review: Hunting Windows Binaries Signed with Untrusted Certificates](certverify-review-hunting-windows-binaries-signed-with-untrusted-a60132.png)

## What CertVerify is

CertVerify is a Python utility for scanning Windows executables, including `exe`, `dll`, and `sys` files, whose embedded code-signing certificates appear on lists of compromised, stolen, or untrustworthy certificates. Its purpose is defensive: locating suspicious signed binaries for quarantine, investigation, or deeper malware analysis during incident response and preventive security work.

The project is associated with the GitHub repository `password123456/CertVerify`. The supplied material identifies the analyzed release as `v1.0.0` and links to its change record:

https://github.com/password123456/CertVerify/blob/main/CHANGES

## Practical use

A compromised or improperly issued code-signing certificate can give malware an appearance of legitimacy. That may influence users who inspect digital signatures manually or security workflows that treat signed binaries as trusted more readily than unsigned files. CertVerify searches the certificates attached to files and compares them with known-bad signature data.

Typical uses include:

- Incident-response searches across suspicious directories and file trees.
- Proactive hunting for binaries associated with known compromised signing certificates.
- Scanning extracted malware samples and suspicious user-level directories.
- Producing logs that can be correlated with endpoint and SIEM telemetry.
- Supplementing behavioral analysis with certificate-reputation checks.

A detection is not conclusive proof that a file is malicious. The tool's own documentation acknowledges false positives and missed malware. A valid signature likewise does not prove that a binary is benign, particularly when the certificate itself has been stolen or abused.

## Features

According to the supplied source, CertVerify provides:

- Recursive scanning of directories and subdirectories.
- Configurable directory exclusions.
- Multiprocessing for faster scanning.
- Certificate-subject allowlisting, with Microsoft certificates given as an example of an excluded subject.
- An option to skip unsigned files and reduce scan time.
- `scan_logs` output suitable for ingestion by SIEM systems such as Splunk.
- A structure described as convenient for extension and configuration.

Multiprocessing and recursive traversal are the most useful features for large file collections. The unsigned-file option can also shorten scans when unsigned executables are outside the immediate investigation scope. Certificate-subject allowlisting, however, requires care: automatically excluding every certificate associated with a major vendor could conceal abuse of a trusted certificate.

## Installation and configuration

The source identifies CertVerify as a Python project and displays a PyPI versions badge, but the supplied material does not provide a verified package name, installation command, dependency list, or supported Python versions. Those details should therefore be confirmed in the project's repository before installation.

The feature descriptions establish that configuration supports at least these concepts:

1. One or more directories to scan.
2. Directories to exclude.
3. Certificate-subject allowlisting.
4. A choice to include or skip unsigned files.
5. Multiprocessing behavior.
6. Log output through `scan_logs`.

The supplied context does not show the exact command-line syntax, configuration-file format, or executable entry point, so no unverified commands or flags should be inferred.

## Operational usage

A typical defensive workflow would be to install the tool according to its repository documentation, configure the certificate signature dataset, select target directories, and enable recursive scanning. Directory exclusions should remain narrow and documented so that relevant artifacts are not silently omitted.

For a potentially compromised Windows host, the source recommends booting into Safe Mode or another configuration that loads only standard Windows drivers before scanning system files. It also suggests mounting the Windows system disk in Linux and running CertVerify there, which the author believes may produce better results by reducing interference from the compromised environment.

These approaches still do not make a user-level scanner authoritative. If the investigation concerns kernel-level compromise, the source points to antirootkit software or EDR capabilities as more appropriate tools for that layer.

## Maintaining certificate intelligence

CertVerify focuses on certificates already recognized as malicious by the public security community, including certificates recovered through malware analysis and other open sources. The source notes that many signing certificates used by malware remain unverified and that collecting every known-bad certificate is impractical.

When a known abused certificate is missing from the bundled data, the documented process is to extract its serial number and fingerprint and add them to the signature set. This makes signature-list maintenance a recurring operational task rather than a one-time deployment step.

## Interpreting results

CertVerify results should be handled as triage evidence. A flagged certificate establishes that the file is associated with an untrusted or compromised signer, but it does not independently establish malicious behavior. Reviewers should correlate findings with hashes, endpoint alerts, memory artifacts, file origin, process behavior, and other relevant indicators.

Conversely, a clean result does not clear a file. Malware can use valid certificates, certificates absent from the scanner's dataset, or techniques that hide files from user-level inspection. CertVerify is best treated as one detection layer within a broader investigation and monitoring strategy.

## Comparison with broader endpoint tooling

The supplied material does not provide a formal product comparison, but it establishes a clear functional boundary. EDR and antirootkit tools can inspect runtime behavior and kernel-level artifacts, while CertVerify concentrates on the reputation of code-signing certificates attached to files. The source also positions CertVerify as a focused scanning utility with configurable recursion, exclusions, multiprocessing, allowlists, and SIEM logs.

That focus may make CertVerify useful as a supplemental hunting and incident-response component, particularly where a lightweight file-oriented check is needed. It does not replace EDR, behavioral sandboxes, antirootkit inspection, or malware analysis.

## Expert insight

CertVerify's main strength is its narrow detection model. Instead of judging an executable only by its filename, path, or hash, it examines the identity material associated with the binary's signature. This is valuable because certificate abuse can survive conventional reputation controls and can make malicious files appear more credible to both users and automated workflows.

Its effectiveness is bounded by data quality. Signature intelligence decays as stolen certificates appear, are revoked, or become newly associated with malware, while trusted certificates can themselves be abused. The tool therefore needs periodic signature updates, careful allowlist governance, and integration with independent telemetry. In an incident involving a potentially compromised host, the integrity of the scanning environment also matters: user-mode execution may be influenced by rootkits, malicious drivers, or other interference.

## Recommendations

- Confirm the official installation instructions, dependencies, supported Python versions, and command-line interface in the repository before deployment.
- Treat flagged files as investigation leads rather than automatic malware verdicts.
- Update the certificate signature dataset with relevant serial numbers and fingerprints when new abuse is identified.
- Review allowlist entries narrowly; broad exclusions may conceal abuse involving trusted vendors.
- Use recursive scanning and multiprocessing for large file trees, while documenting every excluded directory.
- Correlate results with EDR alerts, behavioral telemetry, hashes, process activity, and memory artifacts.
- For suspected kernel compromise, use antirootkit or EDR capabilities and consider the source's Safe Mode or mounted-Linux approaches.
- Ingest `scan_logs` into SIEM workflows such as Splunk for centralized triage and historical analysis.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=certverify-review-hunting-windows-binaries-signed-with-untrusted-a60132)

#CertVerify #MalwareHunting #CodeSigning #IncidentResponse #WindowsSecurity #CyberSecurity