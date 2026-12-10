# From Defacement to Logic Tampering: TGR-STA-1128 Reshapes CyberAv3ngers ICS Attacks Against Exposed Plant Gear

![From Defacement to Logic Tampering: TGR-STA-1128 Reshapes CyberAv3ngers ICS Attacks Against Exposed Plant Gear](from-defacement-to-logic-tampering-tgr-sta-1128-reshapes-cyberav-5a59c5.png)

## Background: An Actor That Outgrew the Splash Screen

Palo Alto Networks Unit 42, working with Siemens ProductCERT, has published a detailed account of an 18-month expansion in industrial control system (ICS) attacks by the threat group tracked as **TGR-STA-1128**, also referred to as **CyberAv3ngers** and **Storm-0784**. The campaign, observed from January 2025 through August 2026, progressed from nuisance-level HMI screen defacements into direct manipulation of control logic on internet-exposed programmable logic controllers (PLCs) used by US water utilities and UK energy operators.

The shift is significant. Late-2023 activity was largely cosmetic: actors placed splash screens on human-machine interfaces. By mid-2026, however, CISA advisory **CSA AA26-097A** and Unit 42 telemetry showed operators connected over EtherNet/IP on **TCP port 44818** downloading project files, modifying add-on logic, rewriting safety rules, dampening alarms, and pushing falsified values to mask unsafe process drift.

## Infrastructure: Pre-Positioned, Cloned, and Patient

Unit 42's OT threat report describes an adversary that invested heavily in long-lived infrastructure. Over the 18-month window, TGR-STA-1128 leased more than **65 servers** across six European hosting providers, including UltaHost, WorldStream, BelCloud, and MivoCloud. Several BelCloud nodes in Bulgaria had been under actor control since early 2024, roughly two years before public alerting.

The campaign also exhibited synchronized operational discipline. A cluster of nine hosts in the Netherlands rotated RDP ports in unison during August 2025, and on **November 24, 2025** those nine endpoints together fired **4,423 probes across 2,268 ports at 16 US sites**. Between March and July 2026, the group assembled a multi-vendor workbench on Swiss host **141.11.164[.]153**, adding a new protocol stack each month — OPC-UA, ISO-TSAP, EtherNet/IP, and a SCADA gateway. Short-lived Windows hosts in Germany, Romania, and Moldova ran noisy scans that absorbed attention while core hubs remained quiet.

Attribution rests on multiple overlapping indicators. Eleven hosts served self-signed RDP certificates bearing the exact name **CN=WIN-UIFT12B70G4**. In March 2026, RDP lock-screen captures on bridge host **185.82.73[.]175** revealed a Russian-language Windows 7 environment tied to host name **PC WIN-H1H07MIVESP**, while other cluster hosts returned Russian ASP.NET error pages on port 8082. As Unit 42 noted, the strategy of pre-positioning infrastructure and cloning master disk images "demonstrates a level of operational discipline that mirrors state-backed intelligence operations."

## What the Attackers Actually Did

The technical payload was not exotic. Rather than writing custom malware, TGR-STA-1128 ran standard engineering suites from leased European hosts — the same tools a legitimate integrator would use — and reached them by abusing direct internet exposure on **TCP port 44818**. Once a session was established over EtherNet/IP, operators:

- Pulled PLC project files from the controller
- Modified add-on instructions and rung logic
- Rewrote safety interlocks and alarm thresholds
- Displayed falsified process values on the HMI to hide unsafe drift

In March 2026, confirmed CIP (Common Industrial Protocol) packets were observed hitting US state-government and school-district OT networks. In a joint note tied to **CISA Alert AA26-231A** and Siemens bulletin **SSB-104599**, Siemens ProductCERT stated that no unknown bugs existed in its equipment; attackers abused open ports and weak network boundaries instead.

## Scale and Persistence

Unit 42 frames the impact in operational rather than purely digital terms. The targets — water plants, power grids, state networks, and school OT environments — span North America, Europe, and Asia-Pacific. The concern is no longer the disruption event itself but the silent, persistent foothold. As Unit 42 wrote: "For critical infrastructure owners, the threat is no longer just the immediate act of disruption. It is the silent, ongoing existence of this pre-positioned access, waiting for attackers to activate it when the next flashpoint occurs."

Most observed hubs went dark in late July 2026, but MivoCloud host **185.225.17[.]225** remained live into late September, continuing to probe TCP port 44818. That residual persistence underscores why infrastructure retirement cannot be treated as remediation on its own.

## Why Exposed PLCs Are the Real Vulnerability

The campaign illustrates a recurring pattern in OT incidents: there is no CVE to patch. Siemens confirmed that its products were not exploited through a previously unknown bug. The weakness lies in deployment — PLCs, HMIs, and engineering workstations reachable from the public internet on industrial protocol ports. Once a controller is exposed on **TCP port 44818**, any operator with standard tooling and the right authorization model can attempt project retrieval, logic edits, and configuration changes that look identical to legitimate engineering work.

This makes detection harder. Engineering traffic is expected on OT networks, so defenders must shift from signature-based detection toward behavioral baselining of project uploads, logic edits, alarm modifications, and HMI value drift.

## Defensive Priorities

- **Identify exposed OT assets.** Discover every internet-routable PLC, HMI, engineering workstation, and gateway; block inbound access to **TCP port 44818** and other industrial protocol ports that should never be public.
- **Enforce managed remote access.** Replace direct exposure with authenticated, logged jump-host or VPN paths for any required remote engineering work.
- **Segment control networks.** Prevent enterprise and public zones from initiating unrestricted sessions into OT; restrict programming and SCADA gateway access through enforced allow lists.
- **Strengthen authentication.** Replace shared or default credentials on PLCs, HMIs, and gateways; disable unused remote-access features.
- **Baseline and monitor behavior.** Track PLC project and add-on downloads, configuration changes, alarm threshold edits, and HMI value drift; flag synchronized port changes and high-volume cross-organization scanning.
- **Block known indicators with caution.** Hosts **141.11.164[.]153**, **185.82.73[.]175**, and **185.225.17[.]225**, certificate **CN=WIN-UIFT12B70G4**, and host **PC WIN-H1H07MIVESP** offer short-term value, but the group rotates infrastructure quickly — behavioral detection must lead.
- **Consult official advisories.** Review **CISA AA26-231A**, **CSA AA26-097A**, and Siemens bulletin **SSB-104599** for product-specific guidance and full indicator lists.
- **Preserve and compare artifacts.** Snapshot current PLC project files, safety logic, HMI configurations, alarm settings, and network flows against known-good baselines before any remediation.


#TGR-STA-1128 #CyberAv3ngers #Storm-0784 #Industrial_Control_Systems #OT_Security #Critical_Infrastructure