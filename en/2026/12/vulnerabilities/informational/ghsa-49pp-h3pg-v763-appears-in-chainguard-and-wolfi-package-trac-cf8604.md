# GHSA-49PP-H3PG-V763 Appears in Chainguard and Wolfi Package Trackers With No Linked Vulnerability Record

![GHSA-49PP-H3PG-V763 Appears in Chainguard and Wolfi Package Trackers With No Linked Vulnerability Record](http://vulners.com/static/img/cgr.png)

## Executive summary

GHSA-49PP-H3PG-V763 is a GitHub Security Advisory identifier that has been picked up by two distribution-oriented package trackers, one covering Chainguard builds and one covering Wolfi builds. Both feed records surfaced through Vulners with publication timestamps roughly one minute apart on 2026-12-30, which is consistent with automated propagation of a single advisory into two trackers rather than two independent findings.

The records are aggregator entries, not advisory bodies. Neither source states a CVE identifier, a CVSS score or vector, affected version ranges, a weakness class, an attack vector, impact type, patch version, or exploitation status. Package names are the entire technical content.

The accompanying risk assessment classifies the item as informational, with a technical score of 0/100 and the rationale "no vulnerability records linked — nothing to score." That assessment is consistent with the material. Anyone reading the two feed entries should understand that they describe *where* an advisory has been mapped, not *what* it says.

## What the two records contain

The Chainguard-oriented record lists: livekit-cli, kong-ingress-controller-fips, sandbox-router-go-fips, tw, fluent-bit-plugin-loki, k6-operator-fips, openfga, flagd-fips, shield-fetch, kubescape-server, docker-compose, attune, cloudbeat-fips, cloudnative-pg-fips, grafana-tempo-datasource-fips. The enumeration in the supplied text ends with an ellipsis, so it is truncated and cannot be read as a complete affected set.

The Wolfi-oriented record lists: docker-compose, tw, openfga. This list is short enough that it is either complete or nearly so, but the source material does not say which.

Overlap between the two is limited to docker-compose, tw, and openfga — the three names with the broadest recorded distribution footprint.

Two patterns in the package set are worth noting, explicitly as inference rather than established fact. First, a majority of the Chainguard entries carry a `-fips` suffix (kong-ingress-controller-fips, sandbox-router-go-fips, k6-operator-fips, flagd-fips, cloudbeat-fips, cloudnative-pg-fips, grafana-tempo-datasource-fips). Such suffixes usually denote a hardened rebuild of an upstream project, and advisories routinely propagate from an upstream dependency into derived variants — which would suggest a shared build input rather than a single upstream application. The context does not identify any such dependency. Second, the remaining names are heterogeneous across container tooling, observability, Kubernetes infrastructure, and authorization, which again is compatible with a shared library but does not demonstrate one.

The package name `tw` is short and ambiguous; the context gives no indication of which upstream project it denotes.

## Affected systems

Affected versions are unknown. The only supportable statement is that the advisory has been mapped against the packages named above within the Chainguard and Wolfi build ecosystems. No version numbers, version ranges, release channels, or fixed versions are provided for any listed package.

The Chainguard enumeration is truncated in the available text, so additional packages may belong to the affected set. Any scoping exercise based on that list alone risks a false negative.

Because these are distribution-package records rather than upstream project advisories, the affected artifacts are best understood as built images and package entries inside Chainguard and Wolfi repositories — including FIPS-variant rebuilds — not as an upstream source tree.

## Root cause and attack vector

Not described in the available material. There is no CWE classification, no description of the flawed code path, no statement on whether exploitation is local or remote, no authentication or user-interaction requirement, and no indication of impact type. The GHSA identifier format indicates a GitHub Security Advisory, but the advisory body itself was not part of the supplied context.

## Exploitability and known exploitation

There is no information on proof-of-concept code, public exploit tooling, in-the-wild activity, exploitation-tracking list membership, or an EPSS-style score. The absence of such mentions in truncated feed records is not evidence that exploitation has not occurred; it means the question cannot be answered from this material. The presence of the identifier in two distribution trackers is a rebuild and propagation signal, not an exploitation signal.

## Mitigation

No patch, fixed version, or workaround is identified in the context, so none can be presented as confirmed remediation. The following are triage and hygiene considerations rather than validated fixes.

- **Primary source first.** Remediation decisions should rest on the authoritative advisory text for GHSA-49PP-H3PG-V763 at its GitHub source and on the corresponding Chainguard and Wolfi advisory pages. The feed records supplied here carry package names only.
- **Exposure inventory.** Determining whether any deployed image, build pipeline, or SBOM references the listed packages is the only currently available scoping method. docker-compose, tw, and openfga warrant particular attention because they appear in both trackers.
- **Truncation caveat.** The Chainguard list is incomplete as supplied, so a clean result against it does not establish that an environment is out of scope.
- **Rebuild tracking.** For distribution-package records, the usual remediation path is movement to the rebuilt package or image digest once the vendor publishes it. Until a fixed version is known, pinning new deployments to current digests of the affected packages carries unresolved risk.
- **Detection.** No indicators of compromise, signatures, or detection logic accompany these records. SBOM and image-manifest checks for package presence are the only available approach, alongside monitoring of vendor advisory channels for a fixed-version announcement.
- **Escalation criteria.** Reclassification from informational would be justified if the primary advisory describes remote, unauthenticated exploitation of a network-facing component among the listed packages — an ingress controller or an authorization service, for instance. Nothing in the provided context supports that classification today.

## Confidence and caveats

Confidence is moderate for the package names explicitly present, low for completeness given the truncation, and effectively nil for affected versions, root cause, attack vector, impact, severity, exploitation status, and remediation. The 0/100 technical score in the supplied assessment reflects an absence of substantive material to score, not a judgment that the underlying flaw is harmless. This analysis should be revisited once the primary advisory text is obtainable.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=ghsa-49pp-h3pg-v763-appears-in-chainguard-and-wolfi-package-trac-cf8604)

#GHSA-49PP-H3PG-V763 #Chainguard #Wolfi #supply_chain_security #container_images #vulnerability_tracking