# FileWatchTower (FWT): Sysmon-Based File Analysis for Windows Security Teams

![FileWatchTower FWT: Sysmon-Based File Analysis for Windows Security Teams](filewatchtower-fwt-sysmon-based-file-analysis-for-windows-securi-84598b.png)

## What FileWatchTower (FWT) Is

FileWatchTower (FWT) is a Windows-oriented security-analysis and file-monitoring utility that works with Sysmon file events. It consumes information about newly created or modified files, enriches it with file-level characteristics, and generates reports in XML or JSON.

The supplied source describes FWT as archived and no longer maintained. It remains available for reference or continued development, but it should not be treated as a currently supported security product. No individual release or build version is identified in the available material.

FWT can write its findings to three output channels:

- A local log file
- Windows Event logs
- An external API

The reports can also provide data suitable for constructing SIEM detection rules.

## Practical Security Use

FWT is intended to reduce the analytical effort involved in examining file activity. Rather than reviewing a Sysmon event only for a path, timestamp, and process, analysts can obtain a broader view of the affected file.

According to the supplied documentation, the available analysis features include:

- MD5, SHA-256, imphash, and ssdeep hashing
- Authenticode signature and certificate-chain checks
- File entropy calculations
- Executable-image and .NET detection
- PE import- and export-table inspection
- LNK file analysis
- Disk-image analysis
- Extraction of Windows NTFS Zone.Identifier information
- Suspicious-string extraction

The sample JSON output demonstrates how FWT can correlate a Sysmon Event ID 11 `FileCreate` event with details such as the process, user, computer, target filename, hashes, entropy, signature status, and download-zone metadata. This enrichment can help analysts investigate downloaded executables and develop more precise SIEM detections.

## Installation and Configuration

The source does not provide a complete installation procedure, release archive, or specific Visual Studio version. It states that Visual Studio must be run as Administrator, which is relevant when building or debugging FWT.

A sample configuration is shown in the source:

```xml
<FileWatchTower schemaversion="1.0">
  <HashAlgorithms>md5,sha256,imphash,ssdeep</HashAlgorithms>
  <CheckRevocation>true</CheckRevocation>
  <AnalyzeDiscImages>true</AnalyzeDiscImages>
  <AnalyzeLnkFiles>true</AnalyzeLnkFiles>
  <ExtractFileNtfsZoneIdentifierInformation>true</ExtractFileNtfsZoneIdentifierInformation>
  <MaxTargetFileSize>33554432</MaxTargetFileSize>
  <WriteToWinEventLogs>true</WriteToWinEventLogs>
  <WinEventLogOutputFormat>xml</WinEventLogOutputFormat>
  <LogDirectoryPath>C:\logs</LogDirectoryPath>
  <LogFileOutputFormat>json</LogFileOutputFormat>
  <ApiLogOutputFormat>json</ApiLogOutputFormat>
  <ApiLogEndpointUrl></ApiLogEndpointUrl>
  <ApiExtraHeaders>
    <ApiExtraHeader>Authorization: OAuth xxx</ApiExtraHeader>
    <ApiExtraHeader>User-agent: curl</ApiExtraHeader>
  </ApiExtraHeaders>
</FileWatchTower>
```

The configuration demonstrates several important controls:

- `HashAlgorithms` selects the hashes calculated for analyzed files.
- `CheckRevocation` enables certificate-revocation checking.
- `AnalyzeDiscImages` and `AnalyzeLnkFiles` enable specialized content analysis.
- `ExtractFileNtfsZoneIdentifierInformation` captures NTFS zone-transfer metadata.
- `MaxTargetFileSize` limits the maximum size of a target file processed by the tool.
- `WriteToWinEventLogs` controls whether findings are recorded in Windows Event logs.
- `LogDirectoryPath` selects the local report destination.
- `ApiLogEndpointUrl` identifies the external API destination and can be left empty to disable API reporting.
- `ApiExtraHeaders` supports additional HTTP headers, including authorization data.

Before using the API reporter in a real environment, replace the illustrative authorization value with securely managed credentials and protect the transport and destination endpoint.

## Using FWT with Sysmon

The supplied material describes FWT as relying on Sysmon event-log sources but does not include the complete operational command line or a full Sysmon configuration. The documented workflow is therefore best understood as follows:

1. Configure Sysmon to capture file-creation and file-modification events relevant to the deployment.
2. Start FWT with administrator privileges in the documented Windows environment.
3. Ensure that the configuration selects the required hashes and analysis modules.
4. Select the desired report destinations and output formats.
5. Validate the resulting file, Windows Event Log, or API records against the source Sysmon events.
6. Use the enriched fields to investigate suspicious activity or develop SIEM rules.

Because no complete CLI reference is provided, exact invocation syntax should not be assumed.

## Advanced Features

### Zone.Identifier analysis

FWT can extract NTFS Zone.Identifier information associated with downloaded files. The sample report includes fields such as `ZoneId`, `ReferrerUrl`, and `HostUrl`, helping an analyst determine where a file originated and whether it crossed a Windows download boundary.

### Executable and managed-code checks

The report schema includes executable-image and .NET indicators, as well as PE-related characteristics. These fields can help separate conventional native executables from managed code and provide additional context during triage.

### Signature validation

FWT reports whether a file is signed, whether its Authenticode certificate chain is valid, and whether the certificate chain is trusted. With `CheckRevocation` enabled, it can also perform certificate-revocation checks.

### Hash diversity

The documented configuration combines MD5, SHA-256, imphash, and ssdeep. This supports correlation through conventional file hashes, import-table hashes, and fuzzy-content matching.

### Multiple reporting formats

Both XML and JSON are supported for file reports and Windows Event Log output, while API output is documented as JSON. This flexibility can make FWT useful in environments that feed reports into log-processing or SIEM platforms.

## Operational Security Considerations

FWT is not presented in the supplied source as a vulnerable application, and no CVE, affected version, proof of concept, or demonstrated security weakness is identified. Its primary risks arise from unsupported lifecycle status and the sensitivity of the data it processes.

File reports may expose filenames, download origins, user activity, executable characteristics, hashes, and process details. Sysmon events and Windows Event Log entries can contain sensitive paths as well. If the API reporter is enabled, authorization headers and API credentials become additional assets that require protection.

Running Visual Studio as Administrator also deserves care. Although the source documents no flaw in FWT, an elevated development environment increases the potential impact of a compromised workstation, malicious dependency, or unsafe build source. Administrative access should be limited to the activities that require it.

## Comparison With Alternatives

The provided context does not identify a maintained alternative or provide enough information for a feature-by-feature comparison. In general, FWT’s distinguishing design is its direct enrichment of Sysmon file events with hashes, signature data, entropy, PE characteristics, and Zone.Identifier information.

When comparing FWT with other Sysmon consumers, SIEM-native file analysis, or commercial file-analysis platforms, evaluate factors such as:

- Current maintenance and support status
- Compatibility with the existing Sysmon configuration
- Coverage of hashes, signatures, Zone.Identifier data, PE analysis, and LNK inspection
- Local, Windows Event Log, and API output options
- Credential-management and transport-security requirements
- Administrative privileges required during operation
- Availability of validation, alerting, and detection-engineering workflows

Because FWT is archived, any maintained alternative may offer stronger operational assurance even if FWT provides a broader set of immediate enrichment features.

## Expert Insight

FWT illustrates the value of treating Sysmon events as enrichment points rather than final alerts. A raw `FileCreate` event becomes more useful when it includes a SHA-256 value, entropy, signature status, Zone.Identifier metadata, and process context. Those fields can support faster triage and provide stable attributes for SIEM correlation.

Its lifecycle status is equally important. An archived utility may still function correctly, but operational correctness is not the same as ongoing security support. Dependency changes, Windows platform changes, undocumented behavior, and the lack of vendor-backed fixes can affect confidence in the reporting pipeline. The tool should therefore be evaluated as a specialized analytical component rather than as an authoritative security control.

## Recommendations

- Treat FWT as archived software and document the business reason for any continued use.
- Restrict access to FWT, Sysmon event data, generated reports, Windows Event logs, and API credentials.
- Avoid embedding reusable API secrets in the XML configuration; use an appropriate secret-management mechanism.
- Validate outbound API destinations and ensure credentials are sent only over protected transport.
- Limit administrative build and runtime privileges to the minimum required by the environment.
- Independently validate FWT findings before using them as the basis for blocking, incident response, or other consequential decisions.
- Monitor the integrity of the FWT binary, configuration, Sysmon pipeline, and reporting destinations.
- Evaluate maintained alternatives when organizational requirements demand ongoing security support.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=filewatchtower-fwt-sysmon-based-file-analysis-for-windows-securi-84598b)

#FileWatchTower #FWT #Sysmon #SecurityAnalytics #SIEM #ThreatDetection