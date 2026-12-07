# GreedyRat Botnet Monetizes 450,000 Compromised Android TV Boxes Through Proxyjacking and Cloud-Phone Rental

![GreedyRat Botnet Monetizes 450,000 Compromised Android TV Boxes Through Proxyjacking and Cloud-Phone Rental](https://cybersecuritynews.com/wp-content/uploads/2026/12/Hackers-Turn-450000-Android-TV-Boxes-Into-Money-Making-Machines-Using-Owners-Internet.webp)

## Background and Discovery

The GreedyRat campaign was identified by researchers from QiAnXin's XLab team after their monitoring infrastructure flagged a suspicious file named `daemon12138` on July 14, 2026. Subsequent analysis traced known malware samples back to August 2023 and linked the operation to a command-and-control (C2) server domain that began resolving in late November 2022. While neither date pinpoints the moment a device was first compromised, together they indicate a multi-year operational footprint predating public discovery by several years.

The malware itself is written in Go and uses MQTT, a lightweight publish/subscribe messaging protocol, to receive tasking from remote infrastructure. That protocol choice is well suited to low-power embedded devices and allows operators to dispatch configuration, SDK-list rotations, and rental slot assignments without reflashing the implant.

## Scale and Geographic Distribution

The headline figure of more than 450,000 infected devices reflects a single-day snapshot of one bandwidth-sharing account, not a global census. Investigators placed the daily active population above 100,000 devices and collected more than 660,000 distinct MAC addresses over time, a separate identifier-level measure that reflects unique devices seen across the observation window rather than concurrent infections. Approximately 97.9% of observed nodes presented residential IP addresses, reinforcing the campaign's reliance on masquerading paid-relay traffic as ordinary household connections.

## Monetization Model

GreedyRat abuses commercial bandwidth-sharing services — explicitly naming Pawns.app and Repocket — that pay participants to relay traffic through their internet connections. On an infected device, however, the offending software runs without owner consent, a practice commonly called proxyjacking. XLab identified 15 distinct SDKs used to bridge compromised devices to such services, with 6 to 8 typically co-installed on each infected box.

The reported revenue signals are substantial but vary in verifiability:

- ~100,000 compromised devices on one Pawns.app account produced roughly USD 4,500 in July 2026.
- One tracked operator account accumulated 1.15 bitcoin between January 23 and September 7, 2026.
- Cumulative tracked revenue across the observed accounts exceeded 2,000,000 yuan.
- XLab extrapolated approximately 500,000 yuan per month, but explicitly flagged that figure as an extrapolation rather than a verified monthly total.

The operators also sell proxy access directly and rent what the report calls "cloud phones" — virtualized Android environments running on the compromised hardware. XLab confirmed support for both QEMU virtual machines and Docker-based Android containers, usable for fake engagement, account farming, and review or rating manipulation. The campaign thus monetizes both bandwidth and compute, extending abuse beyond simple residential-proxy relay.

## Attribution

According to QiAnXin's XLab research team, the operators are financially motivated. The source does not name a specific threat actor group, advanced persistent threat (APT), or nation-state sponsor. No CVE identifier is associated with the campaign — the published risk metadata records technical severity as 0/100 because no vulnerability record is linked. Attribution in this report should therefore be read as: commercially motivated proxyjacking operation of unknown operator identity, documented by XLab with a high confidence in the technical observations but with revenue figures carrying the caveat that some are extrapolations from partial account data.

## Affected Devices

XLab identified infections across the following low-cost Android-based media devices:

- T95MAX
- T95N
- MXQ PRO
- A95X F3
- HK1 RBOX
- HY320 projector running TXCZ firmware

The A95X F3 Air lead came from a single owner who reported that the box automatically downloaded a firmware package containing `daemon12138`. Researchers were unable to reproduce that automatic-download behavior. This raises concerns about an abused update channel but does not establish who placed the payload or at which distribution stage the injection occurred.

No firmware version numbers were disclosed for the TV boxes. Behaviorally, the threat is platform-class rather than model-specific: any Android media device susceptible to unsigned over-the-air (OTA) updates, sideloaded APKs, or custom firmware could be a viable host. The named models are the confirmed samples, not necessarily the universe of vulnerable products.

## Infection Vector and Persistence

The source does not name a specific persistence mechanism (init.d scripts, system property hijacking, boot-completed receivers, override of system update handlers). The combination of 15 SDKs co-installed per device, however, indicates a deep, integrated foothold rather than transient staging. Firmware-level embedding via OTA push is consistent with the A95X report but is not confirmed. The source separately references a parallel Android car-screen campaign in which a downloader verifies the digital signature of its configuration before retrieving the main malware — cited only to illustrate that signed verifier / unverified payload architectures recur in this class of threat.

## Comparison With Parallel Campaigns

The report contrasts GreedyRat with the separately tracked BADBOX 3.0 operation, which similarly combines residential proxy traffic with advertising fraud. GreedyRat's "cloud phone" rental layer, however, monetizes compute as well as bandwidth, distinguishing its abuse model.

## Defender-Relevant Indicators

- Implant file name: `daemon12138`
- Implant language: Go
- C2 protocol: MQTT, lightweight publish/subscribe
- Monetization SDKs (15 identified; 6–8 per device), including clients for Pawns.app and Repocket
- Hosting layer for rental services: QEMU virtual machines and Docker-based Android containers
- Affected hardware: T95MAX, T95N, MXQ PRO, A95X F3, HK1 RBOX, HY320 projector with TXCZ firmware
- Command server domain resolving since at least November 2022; earliest known malware samples from August 2023
- Observed residential proxy node population: ~450,000 on 2026-09-28 from one account; ~100,000+ daily active
- More than 660,000 MAC addresses collected by XLab during monitoring

## Confidence and Caveats

- The 450,000-device figure is a single-day account snapshot, not a global census.
- The ~97.9% residential IP figure is the same snapshot.
- Monthly revenue (~500,000 yuan) is an XLab extrapolation, not a verified total.
- The automatic firmware-download report for the A95X F3 Air is a single, unreproduced user observation.
- The exact persistence, lateral-movement, and self-update mechanisms of the Go MQTT implant are not described in sufficient detail in the source to draw architectural conclusions about defense evasion or factory-reset survivability.
- No CVE identifier has been linked to this campaign.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=greedyrat-botnet-monetizes-450-000-compromised-android-tv-boxes--799946)

#AndroidTV #Botnet #Proxyjacking #IoTSecurity #Malware #ThreatIntelligence