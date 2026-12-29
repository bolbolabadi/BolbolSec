# Unconfirmed Zabbix TLS-PSK Bypass Demonstrated in Public Reproduction Lab

![Unconfirmed Zabbix TLS-PSK Bypass Demonstrated in Public Reproduction Lab](http://vulners.com/static/img/sploithound.png)

## Executive summary

A reproduction laboratory published through the Vulners SploitHound feed demonstrates a Zabbix server returning sensitive data to a client that holds no PSK credentials and communicates over plaintext ZBXD, despite the target host being configured under a TLS-PSK policy. The item is tooling, not an advisory: it ships orchestration scripts, a proof script, a TCP relay, screen-capture automation and archived evidence from previous runs.

The material carries no CVE identifier, no CVSS vector, no affected or fixed version information, and no statement from Zabbix. Exploitation beyond the lab environment is not reported anywhere in the supplied context. The claim therefore sits in the unconfirmed band: technically demonstrated in a controlled container, editorially thin, and not yet corroborated by the vendor or an independent source.

## What the lab actually does

The harness pins Zabbix source from GitHub, compiles it inside a resource-limited Docker container, and then detaches every network attachment before the proof executes — a deliberate design choice that keeps the demonstration self-contained and rules out an external dependency as the source of the leak.

A second script uses the Zabbix JSON-RPC API to create the objects the scenario needs: hosts, items and autoregistration actions. It then issues a plaintext ZBXD request from a client that possesses no PSK material and receives data back. A relay component forwards Zabbix protocol frames from a Mac host into the container over a restricted tunnel — a channel that must be separate from the normal network attachment given the earlier detachment step — and the whole run is captured with terminal output, server events and verification assertions retained as provenance.

That combination — automated, reproducible, with recorded assertions — is the strongest exploitability signal in the material. It is still a lab artefact rather than a packaged attack tool.

## Affected systems

- **Product:** Zabbix server, as built from pinned upstream source inside the lab container.
- **Versions:** **not stated.** The source references only "pinned Zabbix source from GitHub"; no branch, release number or version range is given.
- **Configuration precondition:** a host must exist under a TLS-PSK policy. The lab provisions exactly this state before running the proof, which points to a specific deployment pattern — PSK-enforced hosts on a server that still accepts plaintext protocol traffic — rather than to every installation.
- **Scope of the claim:** the material says nothing about Zabbix proxies, agents or the web frontend. Their status is unknown, not exonerated.

## Root cause: undetermined

The source is behavioural. It records that a client without PSK credentials receives sensitive data and stops there; the defective code path, the request types involved and the responsible component are not enumerated.

The most economical reading — explicitly an inference, since no advisory text supports it — is an enforcement-layer mismatch in which PSK policy is consulted only on encrypted connections, while a plaintext session from a non-PSK client is still accepted and processed for certain requests. Confirming or refuting that would require an upstream fix commit or a Zabbix security note, neither of which appears in the context.

Equally unsettled is which secret leaks. The material describes "sensitive data" without identifying whether that means PSK material, credentials, configuration or monitored values, nor how much is exposed or whether retrieval is repeatable. Impact scoping remains open.

## Severity assessment and caveats

Exploitability looks credible on the described setup: the client is network-reachable, supplies no key material, and a working automated proof with recorded evidence exists. Because the root cause is undetermined, however, the exact authentication state the server resolves for that plaintext request is itself an inference rather than an established property. What is missing is everything needed to grade real-world exposure — no tracked identifier, no scoring vector, no version matrix, no patch, no telemetry showing scanning or targeted use.

The aggregator's own risk block is reported to rate the item `technical 0/100` with severity `informational`, on the stated basis that no vulnerability record is linked. That reflects the absence of a scored record, not a finding that the behaviour is harmless. The feed timestamp, `2026-12-29 08:57:42`, is also unusual for a disclosure timeline — it is future-dated relative to ordinary reporting and cannot be corroborated from the supplied material — so it should be verified against the source before being relied upon.

Until Zabbix publishes a security advisory or a second independent party reproduces and characterises the behaviour, this belongs in the watchlist rather than the incident queue.

## Detection

- **Protocol level.** Flag ZBXD-format plaintext sessions arriving from sources that should be PSK-only, and any plaintext connection to a listener intended to be TLS-exclusive. The lab's relay component is a useful model for what that traffic looks like on the wire.
- **Server audit data.** Review Zabbix audit and event logs for host creation, item creation and autoregistration actions performed by unexpected API clients — the same object types the proof script creates, and the same artefacts the lab retains as evidence.
- **Network baselining.** Establish which peers legitimately use plaintext versus PSK and treat deviations as worth a look.
- **Self-testing.** Any validation against real infrastructure is safest as a controlled reproduction in an isolated environment modelled on the described lab: pinned source build, no external network.

## Mitigation

Patch status is unknown. No fixed version, commit or vendor workaround is identified in the context, so no release should be treated as clean on the strength of this material. Zabbix's own security advisories and release notes are the authoritative source and should be checked directly before any remediation claim is made.

Interim controls consistent with the described scenario:

1. **Reduce plaintext reachability.** Restrict access to the Zabbix server's protocol listener to known agents and proxies through firewall allowlists and segmentation. The lab's own isolation step illustrates how heavily the demonstration depends on being able to reach a plaintext listener at all.
2. **Prefer enforced encryption at the listener.** Where the deployment allows it, require TLS on the server listener and reject plaintext sessions outright rather than treating per-host PSK policy as the only gate. Verify afterwards that a plaintext ZBXD session from a non-PSK client is refused.
3. **Stop treating PSK policy as a confidentiality boundary in isolation.** Until the root cause is confirmed, assume PSK-marked hosts may still answer plaintext requests and grade the sensitivity of what they return accordingly.
4. **Constrain API and autoregistration.** The proof provisions hosts, items and autoregistration actions over JSON-RPC; limiting API reachability and privileged API use narrows an attacker's ability to shape the environment.
5. **Review exposure if plaintext traffic is found.** Where non-PSK plaintext sessions to PSK hosts appear in logs, treat the secrets those hosts could return as potentially compromised.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=unconfirmed-zabbix-tls-psk-bypass-demonstrated-in-public-reprodu-d03210)

#Zabbix #authentication_bypass #TLS_PSK #vulnerability_research #network_security