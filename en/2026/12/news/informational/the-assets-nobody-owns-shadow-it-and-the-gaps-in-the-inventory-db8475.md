# The Assets Nobody Owns: Shadow IT and the Gaps in the Inventory

![The Assets Nobody Owns: Shadow IT and the Gaps in the Inventory](the-assets-nobody-owns-shadow-it-and-the-gaps-in-the-inventory-db8475.png)

## Overview

Snapsec has published an awareness article on shadow IT at http://blog.snapsec.co/shadow-it/, framed around a single thesis: the problem is not that employees use unapproved tools, but that nobody records them. The piece defines shadow IT broadly as any system, service or account used for work that the security team does not know exists, and treats the root cause as an incomplete asset inventory. An asset that was never logged, the argument runs, is never scanned, never patched and never assigned to a responsible party.

The publication carries no vulnerability record — no CVE identifier, no affected product or version range, no patch reference and no indicators of compromise. It is best read as a description of a persistent exposure class plus a set of operational procedures, with a vendor product positioned as the fix. Snapsec states that its AssetIQ inventory tool is designed to close this gap by collecting assets from existing tooling, consolidating them and flagging entries with no owner or no recent change.

## Where unmanaged assets accumulate

The article identifies four recurring locations where shadow IT is typically found.

- **Cloud services.** An account opened by a team to bypass a procurement delay, or a storage bucket stood up for one project and never retired.
- **Forgotten applications.** Retired portals, old campaign sites and first-generation API endpoints that were intended to be replaced but remained reachable.
- **Test environments.** These are singled out because they are frequently built with weaker configuration on the assumption that they will only exist briefly.
- **Self-service tools.** File-sharing and project-board services adopted directly by staff, and increasingly AI assistants.

The fourth category is where the article connects to its cited research. IBM's 2025 Cost of a Data Breach report is described as covering 600 breached organizations, one in five of which attributed a breach to AI tools that had not been approved. Snapsec does not link the report within the piece, and the underlying figures are presented as claims rather than reproduced evidence.

## The numbers cited

The article's headline statistic comes from a 2025 Trend Micro study of more than 2,000 cybersecurity leaders, in which 74% said they had experienced an incident caused by unknown or unmanaged assets. This is the strongest quantified support offered for the central argument. Neither the Trend Micro study nor the IBM report is linked in the published text, so both figures should be treated as second-hand citations until verified against the primary research.

## The Microsoft example

To illustrate the risk, the article points to a historical incident rather than a new one. In January 2024, Microsoft disclosed that a state-backed group had accessed some corporate email accounts. According to the Snapsec piece, the entry point was a legacy test account outside production that lacked multifactor authentication, and a legacy test application then provided a path to the mailboxes.

The example maps cleanly onto the test-environment category above. Three conditions compound: the absence of a second authentication factor, the lack of production-level oversight, and an application that remained functional long after it had stopped serving a purpose. It is worth noting that the technical and operational specifics of Microsoft's own disclosure are not reproduced in the source material and would need to be obtained from Microsoft directly for any technical analysis.

## Ownership as the control

The article's most substantive operational argument concerns accountability. Assigning a named individual or team to each asset is presented as the primary control, with the explicit observation that a generic label such as "IT" is too vague to be useful when something fails. Where no one claims an asset, the recommended pattern is a deadline, a backup and decommissioning.

The piece also flags two lifecycle moments where ownership tends to disappear: when a project concludes, and when the person who built a system leaves the organization. It further suggests that registering a new system should be faster than creating one outside the process, on the reasoning that friction drives people away from the formal path.

A discovery sequence is proposed: enumerate every DNS record including those nobody recognizes, query public certificate transparency logs such as crt.sh for the organization's domains on the basis that a new certificate often provides the earliest visible trace of a system, review finance records for card payments to cloud and software providers, audit which external applications staff have connected to corporate Google or Microsoft accounts, and ask teams which AI tools they use. On that last point the article adds a practical caveat: the questioning should be framed as inquiry rather than accusation, or the responses will only cover approved tools.

Prioritisation follows a simple risk logic — an internet-facing asset holding personal data with no owner warrants same-day attention, while an internal system with no sensitive data and a named owner can wait for the next review cycle.

## Vendor framing and analytic limits

AssetIQ capabilities are described in the piece, including connecting Google Workspace to list the external applications staff have linked, filtering inventory by reachability, filtering by environment and activity status, and assigning accountable parties while reporting how many assets remain unowned. These are vendor claims made on a vendor blog and are not independently validated.

Several limitations should be carried forward. The assessment rests on a single promotional source; there are no primary references for the Trend Micro or IBM figures, no link to the Microsoft disclosure and no detection guidance beyond the discovery steps. The published timestamp is given as 2026-12-29, a future date relative to normal ingestion, which is likely a metadata or parsing artifact and should not be used to order this item chronologically against other intelligence. The core thesis — that unmanaged assets escape patching and ownership and are therefore attractive to attackers — is plausible and consistent with the cited example, but here it is asserted rather than demonstrated with new evidence.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=the-assets-nobody-owns-shadow-it-and-the-gaps-in-the-inventory-db8475)

#shadow_IT #asset_inventory #attack_surface_management #unmanaged_assets #cybersecurity_hygiene #SaaS_security