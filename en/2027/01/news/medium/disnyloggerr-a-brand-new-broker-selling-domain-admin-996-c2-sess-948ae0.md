# DisnyLoggerr: A Brand-New Broker Selling Domain Admin, 996 C2 Sessions and the Keys to Twenty Networks

![DisnyLoggerr: A Brand-New Broker Selling Domain Admin, 996 C2 Sessions and the Keys to Twenty Networks](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-3a98c5adbb-DisnyLoggerr-Access-Sale.webp/Featuredimage)

## The listing that is not a vulnerability

There is no CVE at the centre of this story, and that is the analytically important part. What ThreatMon documented, and what GBHackers reported on December 31, 2026, is a market listing — an initial access broker advertising the sale of working credentials and reachable remote-access services. No patch closes this. The commodity on offer is authenticated entry into other people's networks.

The seller trades as **DisnyLoggerr**, an account on BreachForums created on **December 24, 2026**. According to the reporting, the actor posted listings almost immediately, covering schools, healthcare providers, manufacturers, telecom firms and logistics companies. A Telegram channel, **InfraMarket | Corporate Gateways**, is described as the actor's primary shopfront, with forum posts typically appearing after the channel.

The source does not state how any individual access was obtained. Root cause per victim is unknown and should not be assumed — stolen credentials, missing MFA, internet-exposed management interfaces and insider cooperation are all consistent with what is described, but none is established.

## Timeline as reported

- **December 2** — A Germany-based Maersk RDP listing is marked sold. ThreatMon treats this as partially verified, which confirms a transaction rather than the underlying access.
- **December 10** — The actor offers an active C2 panel with 996 claimed sessions.
- **December 13** — A listing naming Houston Independent School District appears.
- **December 18** — Houston ISD reportedly issues a breach notification. The source explicitly notes this does not tie the incident to DisnyLoggerr.
- **December 24** — The BreachForums account is created. A GOV-affiliated scientific post appears at 08:54 under DisnyLoggerr and at 08:55 under a second account, glitchnoop.
- **December 28** — The Tur Assist listing is published.
- **December 31** — ThreatMon's findings are published via GBHackers.

## Advertised inventory and tradecraft

By the reported count, the actor's stock is **RDP/RDWeb (10 listings)**, **VPN (6)** and **AnyDesk (5)**, with privileges ranging from ordinary domain user through to Domain Administrator. The actor is also described as recruiting insiders, offering hacking-as-a-service, and maintaining a steady pipeline of initial access aimed at ransomware operators — the classic broker business model rather than a single intrusion.

Commercially, buyers are offered a staged handover: read-only access first, then full transfer together with a connection list and a credential archive. That read-only-first structure is a trust mechanism, letting a buyer validate the access without the seller surrendering it outright.

ThreatMon's November review of nine underground listings found sellers increasingly bundling VPN, cloud, SaaS and CI/CD access, which places this actor inside a wider market shift rather than at its margins. The same research explicitly separates this operation from a ThreatMon VoIP/PBX report describing an operator running plain reverse shells and a basic dashboard instead of a commercial C2 framework. Nothing links the two, and the distinction is worth holding onto: low-sophistication tooling appears in both, but they are unrelated activities.

## Targets: sectors and geographies

The review names 20 organizations across multiple countries. The **United States leads with 4 listings**, followed by **Germany with 3** and **France with 2**. Single listings cover Australia, El Salvador, Brazil, Türkiye, Argentina, Italy, Croatia, Austria, Portugal and the Caribbean.

Three listings stand out in the reporting:

**ADS/Pro-Familia (Asociación Demográfica Salvadoreña)** — a Salvadoran healthcare NGO. The seller claims RDP with Domain Administrator rights across roughly **560 hosts**, asserts that no EDR and no MFA sit on the access path, and says patient records and imaging data are reachable. If accurate, this is the most consequential item in the set: regulated health data, domain-wide control and the absence of two principal compensating controls in a single listing.

**Alpitel Brasil** — a telecom and energy contractor. The claim is Fortinet SSL-VPN plus RDP through a domain user account, with about **850 hosts** and Microsoft 365 reachable from that position.

**Tur Assist** — published December 28, claiming FortiGate SSL-VPN access via a standard domain user. The seller states plainly that Domain Administrator had not been obtained. That concession is mildly credibility-positive; the actor is not uniformly claiming maximum privilege across every listing.

One thing the reporting does not contain: firmware versions, appliance models, patch levels or software builds for any of the named VPN surfaces. Reading a specific Fortinet vulnerability into these listings would be fabrication. Credential-based VPN access is equally consistent with stolen passwords, absent MFA or a legacy appliance left exposed.

## The C2 panel: the highest-leverage claim

The December 10 offer is the item with the widest potential blast radius. The seller claims an active panel with **996 sessions**, of which **612 are described as filtered**, **438 systems with harvested credentials**, **27 Domain Controllers** and **94 systems analyzed**. Sessions are said to be spread across France, Greece, Italy, Jamaica, El Salvador and India.

No malware family is named. The number of distinct victim organizations behind those sessions is not disclosed — 996 counts sessions, not entities, so the effective scale of the claimed intrusion is indeterminate. If the panel is genuine, however, it describes an already-established, multi-tenant compromise being resold, meaning affected organizations may be compromised now regardless of whether a buyer ever appears. Because no malware family or indicator set is published, signature-based detection has nothing to work with; only behavioural and network-anomaly approaches apply here.

## The glitchnoop question

A second BreachForums account, **glitchnoop**, republished near-identical listings — the K-12 school district, the healthcare NGO, Tur Assist, IMSA, Houston ISD and the C2 panel among them. Both accounts point to the same Telegram channel, and one GOV-affiliated scientific post appeared on December 24 within a minute of itself under the two identities.

That pattern strongly suggests one operator running two personas, whether to simulate competition, manufacture social proof or survive a ban. It is not proof of shared ownership, and the platform timestamps carry no stated time zone, which weakens sub-minute correlation as evidence. The source's restraint on this point is appropriate.

## Verification status

Almost everything here is an advertisement. Two data points carry partial corroboration. The Maersk RDP listing marked sold on December 2 is treated as partially verified — that verifies a sale, not the access. Houston ISD's reported December 18 breach notification came five days after the actor's December 13 listing, which is suggestive but, as the source states, does not tie the incident to DisnyLoggerr.

Everything else — the 560-host Domain Admin claim, the absence of EDR and MFA, the 996 sessions, the 27 Domain Controllers — is seller-supplied. Brokers inflate scale routinely, and bulk credential archives are frequently stale, duplicated across listings or recycled from earlier breaches. The named organizations should be read as a targeting list and a prioritised hypothesis for internal verification, not as a confirmed victim roster.

## What defenders are actually facing

The described attack path is authenticated abuse rather than exploitation: an adversary with valid credentials and a reachable entry point logs in as a legitimate user, then escalates. Where Domain Administrator is genuinely held, impact is total — domain-wide persistence, Group Policy abuse, in-memory credential theft and staging for ransomware across every joined host. Where only domain-user VPN access is held, as with Tur Assist, the sale is a beachhead, not a finished intrusion.

The healthcare listing carries exposure beyond downtime because of the data types named. The telecom and energy contractor listing matters because of the sector, where access can serve as a stepping stone — though the source makes no claim of OT reach.

The most important defensive consequence is not the authenticity of any single listing. It is that a market exists in which remote-access services, weak MFA and third-party remote tools are the traded assets, and that brokers are packaging them with cloud and SaaS reach for ransomware customers.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=disnyloggerr-a-brand-new-broker-selling-domain-admin-996-c2-sess-948ae0)

#InitialAccessBroker #BreachForums #RDP #VPN #DomainAdmin #ThreatIntelligence