# LapDogs ORB Network: Researchers Trace New Relay Infrastructure and Contract-Based Operations

![LapDogs ORB Network: Researchers Trace New Relay Infrastructure and Contract-Based Operations](https://gbhackers.com/wp-content/uploads/2026/12/98279922-a72b-4836-84e5-1b7743d0e879.jpg)

## Executive summary

The LapDogs Operational Relay Box (ORB) network continues to demonstrate why defenders cannot rely on static IP blocklists. A case study by Adam Dorian Wong and Cody Welu of Dakota State University, published as “Confetti Magic,” expands on Cisco Talos research that had previously identified four LapDogs indicators associated with UAT-7810.

After the earlier hosts stopped serving suspicious content, the researchers followed reused filenames and HTTP open directories to discover a new sequence of relay nodes, including Hop-Points 5 through 10. The infrastructure combined Chisel tunnels, AdaptixC2, Cobalt Strike, Meterpreter, Mimikatz, JuicyPotato, PowerSploit, Clash proxy components, DNS-over-HTTPS settings, SSDP amplification tools, and scripts associated with MS17-010.

The study does not identify a vulnerable product, provide victim counts, or establish a confirmed software exploit chain. Its significance lies in exposing the infrastructure and habits of a suspected contractor supporting Chinese state-linked operations. Attribution remains probabilistic: the authors associate UAT-7810 with a possible contractor role serving the Jiangsu State Security Department or the PLA’s Eastern Theater Command, while explicitly acknowledging uncertainty and potential analyst bias.

## New infrastructure emerged after earlier disclosure

Cisco Talos published four LapDogs indicators in July 2026 and associated the ORB network with clusters including the operationally focused UAT-5918. Shortly afterward, unusual ports on those hosts went inactive.

Rather than treating the silence as evidence that the operation had ended, the researchers searched open directories indexed by Hunt.io and looked for reused filenames. Hard-coded references in files associated with Hop-Point 5 led to Hop-Points 6 and 7, with further links reaching Hop-Points 8 through 10.

This transition illustrates a core ORB advantage: compromised or rented infrastructure can be abandoned quickly and replaced with little apparent cost. IP addresses are therefore volatile indicators. The more durable signal may lie in operator artifacts, directory layouts, filenames, scripts, uncommon ports, TLS metadata, and the tools deployed across successive nodes.

The researchers caution that filenames are brittle and can change after exposure. Even so, their case study demonstrates why searching for reused artifacts immediately after a published node disappears can shorten the interval between infrastructure retirement and replacement.

## Chisel tunnels connected offensive tooling

Hop-Point 5 functioned as a Chisel command-and-control server. Its directory contained renamed commodity tools, including Mimikatz, JuicyPotato, Cobalt Strike, and Meterpreter. The node also hosted living-off-the-land firewall scripts, SSH keys, and exploitation scripts associated with MS17-010.

Hop-Point 6 acted as a Chisel client and contained Windows scripts, PowerSploit components, and an AdaptixC2 payload named “packed.exe.” A PowerShell script called “wdc.ps1” maintained a persistent tunnel back to Hop-Point 5.

Together, these artifacts reveal a layered operating model. Chisel provided encrypted tunneling between nodes, while AdaptixC2, Cobalt Strike, and Meterpreter supplied command-and-control or post-exploitation functions. Mimikatz and JuicyPotato indicate potential credential theft and local privilege escalation, while PowerSploit provided offensive PowerShell capabilities.

The presence of MS17-010 exploitation material is especially relevant to legacy Windows environments, although the source does not demonstrate that the script was successfully used against a specific victim. It shows that the operator retained an established SMBv1 exploitation primitive alongside newer command-and-control tooling.

## Proxy and amplification components expanded the network’s reach

Hop-Point 7 ran Clash proxy components and included DNS-over-HTTPS configuration. It also contained SSDP amplification tooling and scripts named “attack.py” that collected hardware, speed, and privilege data before converting timestamps to Beijing time.

The scripts reportedly sent error logs to a German Windows server and generated spoofed Scapy packets directed toward an Alibaba Cloud address. These behaviors point to infrastructure prepared for proxying, collection, and possible network disruption. They do not establish that the node conducted a denial-of-service campaign, and the source provides no evidence of successful attacks against third-party systems.

The combination of Clash and DNS-over-HTTPS can make outbound traffic harder to interpret by reducing visibility into destination resolution and by shifting traffic through controlled proxy paths. Defenders should therefore distinguish ordinary use of these technologies from deployments that lack approved business justification or connect to known relay artifacts.

## Contractor attribution is plausible, not conclusive

Hop-Points 5 and 6 were assigned to AS132883, which the paper associates with Jiangsu Sanai Network Science & Technology Co. Ltd. The authors used satellite imagery to estimate that the company was approximately 5 km from the Jiangsu State Security Department and 18 km from a PLA Cyberspace Force technical reconnaissance base in Nanjing.

They also cite Chinese-language code comments and the conversion of timestamps to Beijing time as supporting signals. Based on the combined evidence, they assess UAT-7810 as a probable contractor for either the Jiangsu SSD or the PLA’s Eastern Theater Command.

This attribution is not a confirmed government employment record. Geospatial proximity alone cannot establish the nature of a relationship, and the paper explicitly recognizes the possibility of analyst bias. The contractor model nevertheless has precedent: the source cites i-Soon leaks as evidence that Chinese agencies use private contractors, while the disruption of Flax Typhoon infrastructure by the US Justice Department in 2024 demonstrates the wider use of similar botnet techniques.

For defenders, the strategic conclusion is broader than a single cluster name. UAT-7810 may function as infrastructure support for more than one threat group. Tracking the provider relationship can therefore expose activity that would otherwise appear to belong to separate campaigns.

## Practical detection opportunities

The disclosed infrastructure offers several useful hunting signals:

- HTTP open directories on non-standard ports
- TCP ports 93, 99, 2222, 9999, 18081, and 18095
- A TLS certificate common name of “win-https-8443”
- Chisel client or server behavior
- Clash proxy components and unapproved DNS-over-HTTPS traffic
- AdaptixC2, Cobalt Strike, Meterpreter, Mimikatz, JuicyPotato, and PowerSploit artifacts
- The PowerShell script “wdc.ps1”
- Scripts and directory artifacts associated with “attack.py” and “packed.exe”
- Unexpected SSH keys or firewall scripts hosted in public directories

These indicators should be treated as leads rather than permanent rules. ORB operators are expected to replace addresses, alter filenames, and modify configurations after discovery. Detection coverage is strongest when it combines network behavior, file characteristics, and relationships among otherwise unremarkable artifacts.

## No affected product versions are identified

This is not an advisory for a specific vulnerable product. The source identifies no affected vendor versions, CVSS score, patch release, or confirmed exploitation campaign. No CVE identifiers are linked in the supplied material.

The downstream risk primarily concerns Windows systems that expose SMBv1 or retain an unpatched state associated with MS17-010, as well as organizations whose endpoints or network controls permit unauthorized Chisel tunnels, offensive PowerShell scripts, or outbound traffic to relay nodes. Exposure may also extend to infrastructure providers and organizations that permit public HTTP directories or unusual high-numbered services without monitoring them.

Because ORB infrastructure is designed to be disposable, the absence of a confirmed breach is not evidence that the network is inactive. The relevant security question is whether defenders can recognize and disrupt replacement nodes before operators use them to obscure follow-on activity.


#LapDogs #OperationalRelayBox #Chisel #ThreatIntelligence #CyberSecurity #ChinaNexus