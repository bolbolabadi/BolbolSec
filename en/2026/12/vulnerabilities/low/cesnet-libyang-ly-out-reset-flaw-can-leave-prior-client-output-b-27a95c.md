# CESNET libyang ly_out_reset Flaw Can Leave Prior Client Output Behind (OSV:DHI-CTTM-XZS2-YK5Z-OVE6)

![CESNET libyang ly_out_reset Flaw Can Leave Prior Client Output Behind OSV:DHI-CTTM-XZS2-YK5Z-OVE6](http://vulners.com/static/img/osv_dhi.png)

# CESNET libyang ly_out_reset Flaw Can Leave Prior Client Output Behind

## Executive summary

A public OSV-format record, identified as OSV:DHI-CTTM-XZS2-YK5Z-OVE6, describes an incomplete cleanup condition in CESNET libyang through version 6.4.13. The affected routine is ly_out_reset() in src/out.c. After a successful seek that rewinds an output stream, the code inspects errno for ESPIPE to determine whether the target is non-seekable. Because errno is not cleared by a successful call, a leftover ESPIPE value from an earlier operation can cause a seekable file to be treated as a pipe, and the truncation step is skipped. The stream is rewound but not emptied.

The observable consequence is cross-client output contamination. An application that keeps one output handler alive across different clients can write a shorter document for a second client over a longer document produced for the first, leaving the tail of the earlier content in place. This is a confidentiality issue in the output path, not a memory-safety defect, and it depends on a specific handler-reuse design. The supplied risk metadata labels the record informational because no vulnerability records are linked and no technical score is available; that label reflects missing scoring data rather than a measured judgment that the behavior is harmless.

No CVE identifier is present in the source material, no fixed version is named, and no exploitation activity is reported. The record was published on 2026-12-29 09:07:50.

## What the record covers

- Record identifier: OSV:DHI-CTTM-XZS2-YK5Z-OVE6
- Product: CESNET libyang
- Affected range: versions through 6.4.13
- Component: src/out.c, function ly_out_reset()
- Weakness pattern: incomplete cleanup caused by a stale errno check after a successful seek
- Described effect: a reused output handler rewinds without truncating, so bytes from a previous client's output can remain
- CVE status: none provided in the source material
- Fixed version: not stated in the source material
- Exploitation status: unknown / none reported in the source material

## Affected systems

CESNET libyang is a YANG data modeling and parsing library used in network management tooling. The direct affected range is all releases through 6.4.13. The defect is not automatically reachable in every embedding application. It becomes relevant where an application:

- embeds CESNET libyang and uses the output-handler API;
- reuses a single ly_out handler for more than one client, request, or trust context; and
- writes a shorter payload after a longer one through the same handler without independently truncating the destination.

Typical candidates are NETCONF or RESTCONF servers, YANG-based management agents, and other services that render configuration or state data for multiple identities through a shared output path. Applications that create a fresh handler for each request, or that render into a newly truncated buffer or file, are outside the specific reuse pattern described by the record.

The source does not identify a fixed release, so deployments should not assume that any version later than 6.4.13 is remediated without checking the upstream project's changelog or release notes.

## Technical mechanics

ly_out_reset() is responsible for returning an output handler to a clean state. The routine performs a seek to rewind the stream and then checks errno for ESPIPE to decide whether the target supports seeking. The flaw is in the ordering and semantics of that check: errno is only meaningful after a failing library call, and a successful seek does not reset it. If an earlier operation in the same thread left errno set to ESPIPE, the post-seek comparison reads that stale value and concludes that a seekable file is a pipe or another non-seekable target.

That misclassification changes the cleanup path. The handler is repositioned at the start of the file, but the file is not truncated. The next write therefore overwrites the beginning of the existing content while preserving whatever remains beyond the new end of data. If the new output is shorter than the previous output, the surviving tail can contain fragments of the earlier client's rendered data.

This is best characterized as a state-hygiene bug in a cleanup routine. It does not involve out-of-bounds access, use-after-free, or other memory corruption. The exposure comes from residual data in an output destination that is reused across a boundary the application intended to keep separate.

## Exposure conditions and exploitability

The precondition is architectural rather than universal. An attacker would need to be a subsequent consumer of a service that reuses one output handler across clients and that does not independently truncate the destination. The leak is passive and content-dependent: it appears when output length decreases between successive writes, and only the leftover tail of the earlier payload is recoverable. The source provides no proof-of-concept, no attack-complexity rating, and no indication that remote code execution, denial of service, or privilege escalation follows from this defect.

The plausible impact is confidentiality loss of management-plane data. In YANG and NETCONF contexts, rendered output can include configuration, state, topology details, or credentials and keys, although the source does not enumerate the content types that may leak. Authentication requirements and attacker position depend entirely on the host application and are not characterized in the record.

A useful distinction for triage is that the informational label in the supplied metadata is driven by the absence of linked vulnerability records and the resulting technical score of 0/100. It is not a finding that cross-client data remnants are inconsequential in every deployment. A multi-tenant management service that shares handler state across trust boundaries should treat the behavior as a real confidentiality concern and validate its own exposure.

## Known exploitation

The source contains no reference to in-the-wild exploitation, public exploit code, exploit-kit integration, or inclusion in an exploited-vulnerability catalog. Because no CVE or other vulnerability record is linked, there is no external exploitation tracking associated with this identifier in the provided context. Exploitation status should be recorded as unknown or none reported, not as confirmed safe.

## Detection guidance

- Static review: search the codebase for ly_out_reset() and for ly_out handlers that outlive a single request scope. Handlers stored in connection, session, or long-lived service state are the primary candidates.
- Runtime validation: compare rendered output size across successive jobs on a reused handler. Output that does not end at the expected boundary, or that retains trailing content after a shorter write, is the observable signature.
- Data inspection: examine generated files or streams for fragments that do not parse as valid YANG-derived data for the current client. Trailing garbage after an otherwise complete document is consistent with the described defect.
- Telemetry: audit services that serialize management data for multiple identities through a single output path, and record handler lifecycle events such as creation, reuse, and reset to identify exposure.

## Mitigation

No fixed release is named in the source material. The primary remediation path is to monitor the upstream CESNET libyang project for a release note or changelog entry addressing ly_out_reset() or src/out.c, then validate that build before deployment. A version number above 6.4.13 should not be assumed fixed without confirmation.

Application-level workarounds are available independently of an upstream patch:

- Eliminate handler reuse across clients. Allocate and destroy a dedicated output handler per request or per client so residual buffer state cannot cross a trust boundary.
- Truncate explicitly. If reuse is unavoidable, truncate the destination to zero or recreate it with O_TRUNC before each new client's output is written rather than relying on the library's internal reset.
- Force a clean errno in locally maintained builds. Clear errno immediately before the seek in ly_out_reset(), or restructure the check to key off the seek's return value instead of errno. This requires a rebuild and is not a substitute for an upstream fix.
- Test shorter-output scenarios. Exercise any reuse path with a deliberately short second payload, which is the condition that exposes residual tail bytes.
- Avoid directing multiple principals' rendered data into a shared file descriptor or path.

## Intelligence gaps

The following items are unresolved in the provided context and require separate sourcing: whether a CVE has since been assigned; the fixed version; any CVSS vector or CWE classification; the authentication and authorization profile of realistic attack paths; and whether the stale-ESPIPE condition is deterministic or depends on prior syscall failures in the same thread. The record's technical score of 0/100 and the statement that no vulnerability records are linked explain the unscored status and should not be read as a benign verdict.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=cesnet-libyang-ly-out-reset-flaw-can-leave-prior-client-output-b-27a95c)

#CESNET_libyang #YANG #information_disclosure #improper_cleanup #NETCONF #stale_errno