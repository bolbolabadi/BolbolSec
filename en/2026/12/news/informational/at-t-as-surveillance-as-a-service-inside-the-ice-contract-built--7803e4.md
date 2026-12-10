# AT&T as Surveillance-as-a-Service: Inside the ICE Contract Built on Hemisphere's Shadow

![AT&T as Surveillance-as-a-Service: Inside the ICE Contract Built on Hemisphere's Shadow](https://securityboulevard.com/wp-content/uploads/2026/11/ice-att-surveillance-820x320-1.jpg)

## Background

A reported multi-million-dollar arrangement between AT&T and U.S. Immigration and Customs Enforcement places carrier analysts inside a federal investigative workflow. According to 404 Media reporting referenced in the source piece, ICE's investigative arm, Homeland Security Investigations (HSI), pays AT&T for access to call-detail records (CDR) and for the work of AT&T staff who turn that metadata into analytical products. The arrangement is described as a continuation of the Hemisphere program, later surfaced publicly under the name Data Analytical Services, and traced by the DOJ Inspector General in a 2019 report to an arrangement the OIG labeled 'Program C.' That report was revised in March 2025 with additional disclosures.

## The Operational Model

A conventional carrier response to a subpoena or court order looks like this: an investigator names a subscriber or a number, the carrier reviews the legal process for facial validity, and the carrier discloses records responsive to that process. The Hemisphere-style model inserts a different sequence. The carrier maintains a bulk pool of metadata, in-house analysts run queries against that pool, and an analytical product is produced for the requesting agency. The legal process may still be involved, but the analytical labor and the breadth of the underlying dataset sit inside the carrier.

The DOJ Inspector General's 2019 report (revised 2025) describes a system in which a telephone company maintained and searched its own bulk call-metadata collection and produced analytical reports in response to government demands, without involving call-content records. The current ICE contract does not publicly disclose every detail of how each search is initiated, scoped, or sequenced against legal process.

## What the Metadata Can Expose

Call-detail records are not the contents of conversations, but they are deeply informative. Patterns over time can reveal medical consultations, religious or political affiliations, professional networks, intimate relationships, and movement between locations. Aggregated and correlated, CDRs can identify associations that the parties themselves may not wish to disclose or that may have no connection to any investigation.

## Why the Sequence Matters

The chronology of legal process and search has constitutional significance. The OIG's review of the earlier program described products generated in response to target-specific administrative subpoenas. The Inspector General's account is consistent with subpoena-first, search-second sequencing. Available reporting does not establish whether the current ICE service pushes the search earlier in the sequence, after the subpoena, or on a parallel track with looser targeting criteria than a named subscriber. Each of those orderings produces very different notice, objection, and minimization consequences for affected individuals.

## Who Is Affected

The dataset is not bounded by customer relationship. A non-AT&T subscriber whose number is called or who calls an AT&T customer can be present in the pool, and so can anyone in the second-degree hop of a target's CDR network. Those individuals receive no notice that their records sit inside a query, no opportunity to appear before any tribunal, and (as described in the source material) no independent review at the point of search.

## What Remains Undisclosed

The public record, as summarized in the source, leaves several questions open: the full contractual terms of the ICE-AT&T engagement; the precise sequencing of administrative subpoena, query, and disclosure; the targeting criteria applied to analyst searches; the retention period of the bulk metadata pool the queries run against; and any corporate-internal controls that constrain the use of the pool beyond the government-funded channel. Each gap is material to a privacy, civil-liberties, or oversight assessment.

## Boundaries of This Assessment

This matter is not a software vulnerability. There is no CVE, no exploit, no misconfiguration, and no product patch that mitigates it. It is a contractual and legal-process arrangement that intersects privacy law, civil liberties, and government accountability. Vulnerability-management pipelines are not the right destination for this intelligence; policy, privacy, and legal-review channels are.


#AT&T #ICE #Hemisphere #Call_Detail_Records #Surveillance #Privacy