# Refrigeration Cyberattack at Slovenian Meat Plant Highlights Operational Technology Configuration Risk

![Refrigeration Cyberattack at Slovenian Meat Plant Highlights Operational Technology Configuration Risk](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Set-Freezer-Controls-to-100°C.webp)

## Executive summary

An unauthorized intrusion into the internet-connected refrigeration control system used by Salamerija Alpija, a meat-processing cooperative in Tolmin, Slovenia, allowed attackers to alter critical temperature targets at several sites. One freezer chamber was configured to 100°C, while another refrigerator was set to 20°C instead of its normal 2–3°C. The freezer did not reach 100°C: the value was the system’s configured target rather than its measured temperature.

Staff discovered the freezer alteration during a routine inspection and found another manipulated refrigerator at a slaughterhouse and a store. The cooperative disconnected cooling equipment from the network, resumed manual temperature control, and introduced more frequent physical checks. No meat spoilage was reported.

The incident demonstrates that operational technology attacks can affect physical processes even when no exploitable software vulnerability is identified. It also reveals a monitoring gap: the existing alarm detected abnormal temperatures but not unauthorized changes to the temperature target itself. The broader concern is the possibility that an attacker could modify refrigeration settings and wait for an unattended period before the physical consequences become visible.

## Unauthorized changes across multiple sites

The first indication of compromise appeared around noon, when an employee noticed the unusual 100°C freezer setpoint during a check at the salami plant. Personnel then inspected cooling equipment at other cooperative sites. They found a manipulated refrigerator at the slaughterhouse and another refrigerator at a store configured to 20°C rather than its usual 2–3°C.

The cooperative managed temperatures across cold rooms and chambers through an internet-connected system, which created a direct dependency between remote administration and physical-process control. Following the incident, staff disconnected the equipment from the network and managed temperatures manually.

The reported €250,000 figure represents inventory that the cooperative estimated was at risk. It is not a confirmed financial loss and should not be treated as the actual cost of the incident.

## Physical-state alarms did not detect configuration tampering

The cooperative’s alarm was intended to warn staff about unexpected temperature decreases. It did not generate a warning when the digital target itself was changed. This distinction is important because a chamber can remain within a safe temperature range while being configured to leave that range later.

An effective monitoring model must therefore cover two separate dimensions:

- **Physical state:** the temperature currently measured inside each chamber.
- **Configuration integrity:** the target temperature, alarm thresholds, safety limits, and administrative settings that determine future operation.

A system can satisfy the first condition while failing the second. Monitoring only measured temperature creates a time window during which an unauthorized setpoint can remain undetected, particularly during weekends, holidays, and other periods with reduced staffing.

## Service access was disrupted

A service technician attempting to sign in to the cooling-control system was denied access. Instead of the expected controls, the screen displayed a photograph of Italian minister Matteo Salvini with a caption that translates as “Thank Uncle Matteo.”

The available reporting does not explain whether the technician’s credentials were disabled, modified, rate-limited, or otherwise blocked. It also does not establish whether attackers changed only configuration values or obtained broader control over the management platform. The image is a visible feature of the incident, but it does not identify the attackers, their motive, or their technical infrastructure.

Because the normal interface could not be trusted or accessed, staff could not simply reverse the changes through it. This illustrates a recovery problem beyond simple setpoint restoration: incident responders cannot assume that resetting visible temperatures also restores the integrity of accounts, permissions, alarms, network settings, or controller configuration.

## What is known—and what remains unknown

The incident involved unauthorized manipulation of a refrigeration control architecture and its access controls. The supplied report does not identify the controller manufacturer, model, management software, firmware version, or a product-specific weakness. It also does not disclose how the attackers initially gained access.

Several possible pathways remain open, including abuse of legitimate administrator credentials, compromised remote-service access, exposure of a management interface, or a weakness in the platform or surrounding network. The available evidence does not support selecting one of these explanations over the others.

No public evidence connects the incident to a newly disclosed vulnerability or zero-day. No ransomware was reported, and the event appears more consistent with unauthorized use of control functionality than exploitation of a specifically documented software flaw. That distinction affects technical scoring without diminishing the operational significance of manipulating physical-process controls.

The supplied material also references a November 24 advisory from the U.S. Cybersecurity and Infrastructure Security Agency concerning Danfoss commercial refrigeration controllers. That advisory is relevant to broader sector awareness, but the Tolmin report does not link Danfoss products or any particular flaw to this incident. Danfoss hardware and software therefore cannot responsibly be identified as affected based on the available evidence.

## Similarities with other European incidents

The unauthorized alteration of cooling settings resembles reported attacks on European supermarket refrigeration systems. That common behavior suggests a relevant exposure pattern: attackers may seek access to operational systems where small configuration changes can produce significant operational consequences.

However, similarity alone does not establish common perpetrators, malware, infrastructure, or methods. Incident analysts should preserve the distinction between a repeated observable tactic and confirmed campaign attribution.

## Operational response and residual risk

The cooperative’s immediate response limited the observed consequences. Staff identified abnormal setpoints, expanded checks to other facilities, disconnected the equipment from the network, returned to manual control, and increased physical inspections. These measures placed the cooperative in a safer operating posture while preserving refrigeration.

The response also exposed residual weaknesses. Manual operation depends on personnel noticing abnormal targets and maintaining safe conditions without the usual interface. The normal control path remained unavailable to a technician, and the alarm failed to identify configuration tampering. Until the compromise pathway is known, restoring setpoints alone would not demonstrate that the system had been returned to a trustworthy state.

## Expert insight

The central lesson is that refrigeration security cannot be reduced to temperature monitoring. A robust control system needs tamper detection, trusted administration, network segmentation, and recovery procedures that account for compromised credentials and manipulated configuration. In this incident, the most important defensive gap was the difference between detecting an unsafe physical condition and detecting the change that would cause that condition.

The incident also highlights the need to treat operational technology as a distinct security domain. Internet connectivity and centralized management improve efficiency, but they also make configuration integrity and account security part of the plant’s safety envelope. The combination of cross-site setpoint changes and interference with technician access warrants investigation across every chamber connected to the same management environment.

The absence of a CVE or named vendor weakness should not narrow the investigation to product patching. A system can be manipulated through legitimate functionality without exploiting a software bug. Incident scope should therefore include identity systems, remote-access services, management accounts, network paths, alarms, configuration history, and physical verification records.

## Actionable recommendations

1. Inventory every refrigeration controller, chamber, alarm, management interface, network connection, administrator, and service provider, including firmware and software versions.
2. Remove unnecessary direct exposure to the public internet and place required remote access behind a controlled mechanism with allow-listing and restricted access windows.
3. Segment operational-technology networks from business and enterprise networks so a compromise in one environment does not automatically provide access to physical-process controls.
4. Require individual accounts, multifactor authentication where supported, least privilege, time-limited service access, and prompt revocation when responsibilities change.
5. Restrict and audit permissions for setpoint changes, alarm thresholds, safety limits, network configuration, and account administration.
6. Alert on both measured conditions and configuration integrity, including setpoint changes, abnormal target values, disabled alarms, new accounts, failed logins, and unusual remote-service activity.
7. Validate every material configuration change against the approved operating envelope and require immediate investigation of outliers such as 100°C or 20°C targets.
8. Preserve logs from refrigeration systems, identity platforms, network perimeters, and remote-access services before changes or resets erase relevant evidence.
9. Establish and exercise manual-operation procedures covering weekends, holidays, maintenance windows, and other periods when normal control access may be unavailable.
10. Use independent physical checks of both measured temperatures and configured targets, with a frequency appropriate to the value of the stored inventory and the time needed for conditions to deteriorate.
11. Review all cooperative facilities and chambers for unauthorized changes, dormant accounts, altered permissions, disabled alarms, or suspicious network and service activity.
12. Report the incident to SI-CERT with the system architecture, device inventory, versions, logs, account records, and remote-access history to support scoping and response.


#Salamerija_Alpija #OperationalTechnology #RefrigerationSecurity #OT_Configuration #Cybersecurity