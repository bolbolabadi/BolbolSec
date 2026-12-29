# Lazarus Rebuilds BLINDINGCAN and Bolts On Chrome and Edge Password Theft

![Lazarus Rebuilds BLINDINGCAN and Bolts On Chrome and Edge Password Theft](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiGcwDxb6QWsP2-HgWeC8ocda224r38JJNJEy54e9qhWOEcyFyWUQlziY_JnwbSKFMhD-_SZmuhGf4pZRk_z1EGboeFdGptVLb4mbaH-NA-Tslp_jDSrKqy_G3W2N2kwqkWZ6avjdw5KRjMGyi4ZUFEmX2VMfDE1sMaiXizQB8gvQ0m35zgHAFHSntHugJw/s1600/chrome-passwords.jpg)

## Lazarus Rebuilds BLINDINGCAN and Bolts On Chrome and Edge Password Theft

A report published by The Hacker News on 2026-12-25 states that the Lazarus group has deployed a rewritten version of BLINDINGCAN, a remote access trojan family previously documented in public reporting as linked to the group, and has paired it with additional tooling designed to decrypt passwords saved in Google Chrome and Microsoft Edge. This article examines what that report does and does not establish, and what the described capability means for defenders.

### What the source establishes

| Attribute | Detail as reported |
|---|---|
| Actor | Lazarus (per The Hacker News headline) |
| Malware | BLINDINGCAN, described as rewritten |
| Added capability | Decryption of credentials stored in Google Chrome and Microsoft Edge |
| CVE | None; the item is threat activity, not a vulnerability disclosure |
| Targeted sectors | Not disclosed |
| Targeted geographies | Not disclosed |
| Delivery vector | Not disclosed |
| Campaign timeline | Not disclosed beyond the publication date |
| Indicators of compromise | None provided |

The supplied source material consists of a headline, a publication timestamp and a page body dominated by webinar promotions and unrelated article teasers. There are no hashes, file paths, command-and-control addresses, victim names or technical descriptions of the toolset. Everything below therefore separates what the source states from general technical background, and marks the remainder as unknown rather than inferred.

### The actor, as attributed

According to The Hacker News, the activity is attributable to Lazarus. That is an attribution claim carried by a single news source in this cluster, and it should be treated as such rather than as an established fact; no vendor technical report, telemetry or sample analysis accompanies it in the material reviewed here.

Public threat-intelligence reporting has for years associated Lazarus with a dual mandate of financially motivated theft and state-aligned espionage, with documented interest in defense, cryptocurrency and research organizations. The source reviewed here names none of those sectors for this deployment, and no victimology of any kind is attached to the reported toolset. Analysts should not carry historical targeting assumptions over to this specific activity without independent corroboration.

### BLINDINGCAN and the significance of "rewritten"

BLINDINGCAN is a remote access trojan family that has appeared in public Lazarus-related reporting for several years, which means detections, YARA rules and file-hash blocklists for earlier builds are already circulating in defenders' tooling. The source describes the current variant as *rewritten*, a word that implies a new or substantially refactored codebase rather than a routine recompile. In practice, rebuilding a family at source level is what intrusion sets do to invalidate static signatures while preserving operational functionality. That reading is an inference from the headline wording; the source does not describe what changed in the code, what the implant's command-and-control protocol looks like, or how persistence is achieved.

### The credential-harvesting component

Chrome and Microsoft Edge are both Chromium-based browsers. Chromium-family browsers store saved passwords in a local database encrypted with a key that is itself protected by an operating-system facility — on Windows, the Data Protection API (DPAPI), which binds decryption to the logged-in user's context. The practical consequence of that design is that code already executing as the victim user can generally unwrap the key and recover the store in cleartext, without any privilege escalation and without exploiting the browser.

That is general architectural background, not a description of the technique used here. The source does not state which platform the harvesting component targets, which cryptographic path it takes, or whether it defeats newer protections such as app-bound encryption of browser secrets introduced in recent Chrome releases. Both browsers run on Windows, macOS and Linux, and assuming a Windows target purely on the basis of BLINDINGCAN's historical focus would be unsupported by the material available.

The affected surface is consequently any endpoint where a Lazarus intrusion has already achieved code execution in a user context. Nothing in the report suggests an unpatched browser flaw, and there is no CVE to remediate.

### Why this matters more than a standalone stealer

A credential decryption module is post-exploitation tooling: it presupposes an established implant. Its value to the operator is consolidation. Folding browser-secret harvesting into the RAT removes the need to drop a separate infostealer binary, which reduces the number of distinct files landing on a host and, by extension, the number of opportunities for defenders who hunt known stealer families to catch the intrusion. Combined with a full-featured RAT offering persistence and remote control, harvested passwords convert a single endpoint foothold into a route for lateral movement and session hijacking against corporate SSO portals, webmail, SaaS applications, VPN and remote-access gateways, internal admin panels, and any personal accounts where password reuse exists.

### What remains unknown

No delivery mechanism is described. Whether the rewritten BLINDINGCAN arrived through spear-phishing, trojanized software, supply-chain insertion or exploitation of an internet-facing service is not stated, and any claim to the contrary would be speculation. The campaign's start date, its victim count, its geographic distribution and its infrastructure are equally absent. Analysts who require indicators should consult the full article and any underlying vendor reporting rather than this summary, which does not contain them.

### Bottom line

This is a threat-intelligence item about Lazarus post-exploitation tradecraft: a rewritten BLINDINGCAN implant carrying Chrome and Edge credential theft. There is no CVE, no affected version range and no vendor patch. The practical exposure falls on organizations that suffer a Lazarus endpoint compromise, where saved browser credentials become recoverable and credential reuse is what turns one host into a broader breach.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=lazarus-rebuilds-blindingcan-and-bolts-on-chrome-and-edge-passwo-20d8ee)

#Lazarus_Group #BLINDINGCAN #Google_Chrome #Microsoft_Edge #Credential_Theft #Threat_Intelligence