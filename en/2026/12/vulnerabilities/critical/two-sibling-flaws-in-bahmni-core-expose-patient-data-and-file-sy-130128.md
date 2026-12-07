# Two Sibling Flaws in Bahmni Core Expose Patient Data and File System to Attack

![Two Sibling Flaws in Bahmni Core Expose Patient Data and File System to Attack](two-sibling-flaws-in-bahmni-core-expose-patient-data-and-file-sy-130128.png)

## Two distinct defects, one disclosure window

Bahmni Core, the EMR component of the Bahmni healthcare platform built on OpenMRS, received two separately-fixed vulnerability advisories on 2026-12-03, published roughly four minutes apart. Although the advisories cover different code paths with different preconditions and impact classes, they share a product, an affected version range (`bahmnicore-omod` before 0.93 / 2.0.1), and a fix branch family (BSL-13 and BSL-14). The clustering is therefore a single disclosure event rather than a chained exploit.

| Attribute | CVE-2026-63194 | CVE-2026-63192 |
|---|---|---|
| Advisory | GHSA-pmw7-2mfv-4592 | GHSA-cg9w-r5g6-cxq5 |
| Component | `AdminImportController.getFile()` | `SqlQueryHelper.parseAdditionalParams()` |
| Weakness class | CWE-22 path traversal; CWE-73 external control of file name or path | CWE-89 improper neutralization of SQL special elements |
| Impact | Arbitrary file write outside the configured upload directory | Authenticated data exfiltration via boolean-blind and error-based SQL injection |
| Affected | `bahmnicore-omod` before 0.93 / 2.0.1 | `bahmnicore-omod` before 0.93 / 2.0.1 |
| Fix commit | `f6f4c81b` (BSL-13) | `a9e94aa4` (BSL-14) |
| Required access | Admin CSV upload endpoint | Authenticated search endpoint |

The pipeline-supplied risk tag attached to these advisories classifies them as "informational" with technical=0/100 on the rationale that "no vulnerability records were linked." That scoring appears to be a pipeline artifact rather than a reflection of the underlying defects: both items carry CVE identifiers, GitHub Security Advisory identifiers, named upstream fix commits, and CWE classifications. The technical primitives described — an arbitrary file write and a SQL injection against a healthcare data layer — warrant re-derivation of the risk rating from the advisory content rather than from the metadata tag.

## CVE-2026-63194 — Path traversal in admin CSV import

### Mechanics

`AdminImportController.getFile()` constructed the on-disk destination for an uploaded CSV by concatenating the configured upload directory with a name derived from the multipart item's original filename. The publisher's representation of the vulnerable code reads, in essence:

```java
String uploadedOriginalFileName = ((CommonsMultipartFile) file).getFileItem().getName();
String relativePath = filesDirectory + fileNameWithoutExtension + timestamp + fileExtension;
```

Because the original filename is attacker-controlled, embedding `../` segments in the upload yields a final path that escapes the upload root. The publisher's regression filename `../../etc/patients.csv` resolves to `/tmp/etc/patients.csv` in their Java model — two levels above the intended location. The timestamp and extension suffix modify the basename but do not neutralize the directory-escape component.

### Practical impact

The defect is a write primitive with an attacker-chosen relative offset and a partially attacker-chosen basename. Realistic outcomes depend on the filesystem permissions of the Bahmni service account and on what resides in the writable paths, neither of which is provided in the advisory material. Plausible consequences include:

- Overwriting application configuration or template files that Bahmni or its OpenMRS layer later reads.
- Writing content into a web-served directory, turning the upload endpoint into a distribution channel for attacker-controlled content.
- Planting a file that a downstream process consumes, which is a plausible route to escalation beyond the file-write primitive.
- Denial of service by overwriting files the application or its database tooling depends on.

The exploitation ceiling in a containerized deployment is typically constrained by the non-root service account to data directories and application-owned files, but the advisory does not characterize the deployment model.

### Required access

The vector requires reaching an admin CSV upload endpoint. The publisher is explicit that the shipped lab models the filename construction rather than deploying Bahmni and its importer end to end, so exploitation on a real instance depends on whether the admin import functionality is reachable behind authentication, behind a dedicated privilege, or accidentally exposed.

### Fix and mitigations

The upstream fix in commit `f6f4c81b` changes two things:

1. **Server-generated filenames.** The destination path becomes `filesDirectory + nameForUploadedFile`, where the name is produced by a `createRandomFileName(String fileType)` helper that yields a pattern of `fileType-dateString-UUID.csv`. The attacker no longer influences the destination path.
2. **Privilege check.** A dedicated check against `PrivilegeConstants.IMPORT_CSV_FILE_PRIVILEGE` is added through the user context.

The privilege check is defense-in-depth rather than a traversal fix on its own — a legitimate import user could still have submitted a traversal payload, and only the random-name change eliminates that path. The advisory lists compensating controls in `evidence/0day-sweep.txt`: removing the high-risk-patients global property, restricting access to trusted IPs, auditing access, and monitoring logs.

## CVE-2026-63192 — SQL injection in patient search

### Mechanics

`SqlQueryHelper.parseAdditionalParams()` substituted a caller-supplied value into a SQL template using a regex-based `replaceAll`:

```java
queryWithAdditionalParams = queryString.replaceAll("\\$\\{testName\\}", test);
```

Because `replaceAll` performs regex substitution over the query text and the injected value lands directly in the result string, an authenticated caller could restructure the query rather than supply a value. The publisher's demonstration payload yields `... IN ('x') OR SLEEP(2) OR ('y)` with no bound parameters, confirming the unparameterized insertion.

### Practical impact

This is an injection flaw in a query-building helper that assembles patient-record search queries. The advisory characterizes the demonstrated outcome as read-only exfiltration of patient data through boolean-blind and error-based techniques, including cases where the query returns no rows — important because the technique functions as an oracle even when the visible result set is empty. In a Bahmni deployment, the searchable data set includes patient demographics, observations, and clinical records, so the practical impact is a confidentiality breach over health data. Whether write or destructive operations are reachable is not demonstrated in the provided material.

### Required access

The flaw requires authentication and access to a search endpoint that reaches the query helper. Because the defect sits in a helper rather than a specific controller, every code path that funnels user input into `additionalParams` inherits the issue — the blast radius inside the application is potentially broader than a single endpoint.

### Fix

The commit `a9e94aa4` (BSL-14) rewrites the substitution logic. The `tests` value is split on commas, indexed placeholder names (`testName_0`, `testName_1`, ...) are generated, a parameter map is populated with trimmed values, and the template is rewritten to contain only placeholders. The placeholders are subsequently converted to `?` markers and bound through `PreparedStatement.setObject`. The user value never enters the SQL text; it travels as a bound parameter. The publisher's lab reproduces both implementations and confirms that the vulnerable model leaves an `OR SLEEP(2)` operator in the query text while the fixed model retains `${testName_0}` and holds the value in the params map.

## Cross-cutting observations

**Two fixes, one upgrade cycle.** Both defects ship in `bahmnicore-omod` 0.93 / 2.0.1, but they live in separate commits on separate branches. Patching one does not patch the other; both fixes must be present in the deployed build, which is best verified by inspecting the artifact rather than trusting the version banner alone.

**Different trust boundaries.** The traversal is gated by an admin-facing upload capability; the injection is gated by ordinary authenticated search. The relative population that can reach search is generally broader than the set of users granted CSV import rights, which shapes exposure differently for the two flaws. Notably, the fix for CVE-2026-63194 introduces a named `IMPORT_CSV_FILE_PRIVILEGE`, suggesting either that the import capability had been more broadly reachable than intended or that the maintainers wanted to make the boundary explicit.

**Models, not live exploits.** Both PoC sets are stdlib-only Python wrappers driving Java models of the affected methods. They demonstrate defect mechanics and support regression testing, but they do not demonstrate end-to-end compromise of a running Bahmni instance against a database, with authentication and a file store in the loop. Real-world exploitability has to be reasoned from the code defect and the access prerequisites, not from the published PoCs in isolation.

**Detection signals.** For the traversal, the observable signals are upload requests whose filenames contain path separators or dot-segments, and files appearing outside the configured upload directory with timestamped generated names. For the injection, the signals are `additionalParams` values containing SQL operators or quotes that appear in bound-value positions, and query latency anomalies consistent with time-based techniques such as the demonstrated `SLEEP(2)`. Both are amenable to request-level logging on the relevant endpoints.

**Health-data context.** Bahmni is used in clinical settings and handles protected health information. A SQL injection primitive against patient search and a file-write primitive against a deployment that may serve clinical content are both material exposures in that context, and the operational consequences go beyond the technical primitives to include regulatory reporting obligations under regimes such as HIPAA.

## Severity assessment

Both defects are independently serious: an arbitrary file write gated by an admin endpoint, and a SQL injection against patient data gated by authentication. The combination — same product, same disclosure window, same version range, healthcare context — raises real-world risk beyond either item taken alone. Confidence in the assessment is limited by the fact that the published artifacts are Java models rather than live end-to-end exploits, and by the absence of stated exploitation in the wild. Severity is rated high on that balance.

[Full story](http://127.0.0.1:8090/en/writeup.php?slug=two-sibling-flaws-in-bahmni-core-expose-patient-data-and-file-sy-130128)

#BahmniCore #path_traversal #sql_injection #healthcare_security #CWE_22 #CWE_89