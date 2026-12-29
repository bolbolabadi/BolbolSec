# Leaked Adoptium Signing Key Reportedly Used to Sign a Temurin 17 Marketplace Listing Pointing Elsewhere

![Leaked Adoptium Signing Key Reportedly Used to Sign a Temurin 17 Marketplace Listing Pointing Elsewhere](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhfFRJMEArKDHv7kZ3iJjTHpVjzZYXaPnKIAAdbAuwhzlyH33YxzSnwJgUtiRdk6TYrioTI1YUG7gFx7UL7xPxfIjNaqk35FRG6XFSE_56EICY8Btx43Jn1o0ww6JTeP7AudDQBJJ0t7vvxi02RKj2TC1wlmuCJHGN3_9bAThUbeQ82d1kXYnbtopQQuD0/s1600/temurin17.jpg)

## What was reported, and when

On 25 December 2026, The Hacker News published an item headlined "Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL" ([source](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)). The headline asserts three things: that a signing key belonging to the Adoptium project leaked, that the key was subsequently used to sign a marketplace listing for Temurin 17, and that the download URL inside that listing had been changed.

That is the full extent of what the available material establishes. The page content captured alongside the headline consisted of site navigation, webinar promotions and an index of unrelated December 2026 stories; the article body itself was not present. Every operational detail an analyst would normally rely on — which key leaked, how it left the project's custody, when the exposure began, which marketplace hosted the listing, whether the listing was ever published or reachable, where the substituted URL pointed, whether any artifact was downloaded, and whether Adoptium has revoked or rotated the key — is **absent from the source reviewed**. Those points are open questions, not negative findings, and this article does not fill them in.

## The nature of the incident

On its face this is a compromise of trust infrastructure, not a defect in the Java runtime. Adoptium is the Eclipse Foundation project that produces and distributes Temurin builds of OpenJDK; Temurin 17 is the long-term-support release referenced in the reported listing. A marketplace listing is metadata that directs a prospective user to a downloadable artifact. If an attacker holds a valid signing key, they do not need to break any cryptography — the cryptography authenticates their work for them.

The design of the reported attack is what makes it notable. Nothing in the described chain requires modifying a compiled binary. The signed object is the listing metadata, and the altered field is the location from which the user is told to fetch software. Any consumer, automated pipeline or marketplace control that treats "signed by Adoptium" as sufficient proof of provenance would have accepted the redirect as vendor-endorsed. A valid signature wrapped around an unexpected URL is precisely the failure mode.

The source does not state what kind of key was involved — whether an X.509 code-signing certificate, a package-signing key, a marketplace publisher credential, or something else — and does not describe the leak mechanism. Those distinctions materially change the blast radius and should not be assumed.

## Affected systems and users

The source names exactly two entities: **Adoptium**, the signing authority whose key is said to have leaked, and **Temurin 17**, the release referenced by the altered listing. No build numbers, patch levels, other Temurin major versions (such as 8, 11 or 21), alternate distribution channels or downstream consumers are mentioned.

Whether other Adoptium-signed artifacts are implicated depends entirely on whether the leaked credential was scoped to a single listing type or shared more broadly. The source does not address scope, so no affected-version range should be inferred, and no CVE identifier, CVSS vector or CWE category appears in the material. Temurin 17 is the subject of the abused listing, not a vulnerable product in the CVE sense; this should not be read as a Java runtime vulnerability story.

## How it was detected

The source does not describe detection. It is unknown from the material reviewed whether the tampered listing was discovered through marketplace review, through a signature-transparency or publication-log anomaly, through third-party research, or through some other route. No timeline of discovery is available, and no statement is attributed to any detector.

## Response

The source contains no response information. It does not state whether Adoptium has revoked the affected key, re-issued a replacement, re-signed affected listings, published an exposure window, or issued any advisory. It does not state whether the marketplace removed or suspended the listing. No official statement from Adoptium, the Eclipse Foundation, or any marketplace operator appears in the material reviewed. Any claim that a revocation, takedown or notification has occurred would be unsupported by the available context.

## Confirmed versus unconfirmed

**Asserted in the source (not independently verified here):**

- An Adoptium signing key leaked.
- That key was used to sign a Temurin 17 marketplace listing.
- The download URL in that listing was altered.

**Not established by the source (open questions):**

- The identity, type and scope of the leaked key.
- The date of the leak and the date the tampered listing was signed.
- The marketplace involved and whether the listing was ever live or served to users.
- The destination of the altered download URL and any hosting or registration intelligence on it.
- Download telemetry during any exposure window.
- Revocation, rotation or re-signing status.
- Any official statement, victim count or observed post-exploitation activity.

Nothing in the available material supports a claim that the tampered listing was actually consumed by any user.

## Why the pattern matters

Supply-chain operations that target developer trust paths share a set of attractive properties for an adversary: no exploit development is required, no memory-safety flaw needs to be chained, the resulting signature satisfies automated verification, and the distribution channel is one developers reach through ordinary workflow rather than through a phishing lure. The altered download URL is the delivery mechanism; the leaked key is the camouflage.

That asymmetry is also why the practical significance of an incident like this is measured differently from a typical vulnerability. The damage is not bounded by a patchable defect but by which artifacts were fetched while the key remained valid — and a leaked key does not discriminate between the specific use an attacker made of it and any other use of the same credential during the same window. Even if the reported listing was caught before publication, the event's evidentiary value stands: it would demonstrate that signing material existed outside controlled custody.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=leaked-adoptium-signing-key-reportedly-used-to-sign-a-temurin-17-029527)

#Adoptium #Temurin #supply_chain_attack #code_signing #OpenJDK #key_compromise