# CIM2/IceFloe: a Classroom-Control Attack Kit Built on JiYu's Own Deployment Plane (No CVE, No Patch)

![CIM2/IceFloe: a Classroom-Control Attack Kit Built on JiYu's Own Deployment Plane No CVE, No Patch](cim2-icefloe-a-classroom-control-attack-kit-built-on-jiyu-s-own--45799a.png)

## Executive summary

On 2026-12-31 an item was published to the Sploitus exploit index under id `1026F602-556B-5F86-8781-99973987E6F2`. The payload is not a proof-of-concept for a software defect: it is the project README for **CIM2** ("Control & Intrusion Matrix") and **IceFloe** ("浮冰"), two server applications that share one Windows client build and one visual-effects engine, written to give an operator hands-on control of machines inside a classroom LAN.

Nothing in the supplied context maps to a scorable vulnerability record. There is no CVE identifier, no CVSS vector, no affected or fixed version, no vendor statement and no incident telemetry. The associated risk scoring reflects that: technical 0/100 on the grounds that no vulnerability records are linked, editorial 43/100, severity informational. The interesting question is therefore not "which version do we patch" but "what does the classroom management plane trust, and who can borrow that trust."

The answer the README suggests is uncomfortable: IceFloe consumes **极域 (JiYu / Mythware)** multicast discovery to enumerate student machines, then delivers its own client to them automatically or manually. The client reconnects to the operator over **TCP 6600**. The classroom software's discovery and deployment path is being used as a delivery channel, not exploited as a memory-safety flaw.

## What the two components are

- **CIM2** presents a client list plus a log-style interface and is aimed at per-machine, hands-on control. Its artifact set is `CIM2/build/CIM2Server.exe` and `CIM2/build/CIM2Client.exe`.
- **IceFloe** presents a tile interface with multi-select and is aimed at batch operations across a room. Its artifacts are `IceFloe/build/IceFloeServer.exe` and `IceFloe/build/IceFloeClient.exe`.
- Both share one client codebase and one effects engine, with a single shared protocol header described as the authoritative source for message types, prank kinds and escape actions.

Delivery is described in two forms: a push labelled "入侵主机" (host intrusion) through the classroom deployment path, or manual execution on the target. Build instructions are equally explicit — Windows 32-bit MinGW-w64 with static linking, client compiled first and then embedded into the server resource through `res_server.rc`; Linux cross-compilation with `i686-w64-mingw32-g++` and `i686-w64-mingw32-windres` driven by `tools/build_cross.sh`. The README states the reason for the 32-bit constraint: the 极域 student endpoint is itself 32-bit, so injection succeeds only with a matching architecture.

The client is substantially more than a prank toy. Per the README it covers file transfer, process manipulation, screen capture and chat, alongside nine prank actions ("幻灵攻击"), eight paired control-stripping and restore actions ("枷锁粉碎"), a black-screen guard, a fake blue-screen effect, a "上帝之鞭" effect and a "true terminal" module. The README also states that the kit deliberately omits anti-virus evasion, concealment and persistence — a self-description of the author's tradecraft, not an independent finding.

## The most interesting engineering: BroadcastCtrl.dll v2

The window-control component is where the project stops looking like a script dump. `BroadcastCtrl.dll` v2 lives under `CIM2/assets/` and `IceFloe/assets/` and is packed into the client via `res_client.rc`, so it is compiled into the delivered binary rather than dropped alongside it.

Earlier behaviour reportedly synthesised clicks on the classroom software's own "1004" fullscreen/restore control. Version 2 abandons that: it restyles the broadcast window directly and repositions it with `SetWindowPos`, rescales the content child window proportionally against a normalised 16:9 layout, and uses **MinHook** to intercept attempts by the host application to force the window back to fullscreen or topmost. A dedicated thread installs a `WH_KEYBOARD_LL` low-level keyboard hook to catch Esc, while the right-click system menu is reduced to fullscreen, windowed and destroy. Two registered messages are exposed: `BroadcastCtrl.Toggle` (values 1/2/0) and `BroadcastCtrl.Unload` (returns `0x1234`).

The changelog explains why the second message exists — the Esc hook was pinning the module so that `FreeLibrary` never triggered `DETACH`, which broke the "restore broadcast control" path. That is a real debugging note from a real implementation, and it is the clearest evidence that this is a maintained codebase rather than a one-off sample.

## Abuse model and root cause

No memory-corruption or logic defect is described anywhere. The operating model is straightforward: an actor who already holds administrative control of the lab enumerates targets through the classroom software's own multicast discovery, substitutes their own client binary through the deployment channel, and then drives it from a CIM2 or IceFloe server over TCP 6600.

In that sense the "root cause" is architectural rather than a bug — the classroom management plane is trusted implicitly inside the LAN, its discovery and deployment functions are not authenticated or integrity-checked in a way that would stop an insider substituting a payload, and student endpoints run the classroom client with enough privilege for DLL injection and window manipulation to succeed. The README's own usage restriction, limiting the kit to machines where the operator holds administrative authority, is consistent with insider and administrator abuse rather than unauthenticated remote compromise. The context describes no path that crosses a network boundary without that starting position.

The paired control-stripping actions are worth naming because they define the observable side effects: `ESC_USB_LOCK=11`, `ESC_NET_LOCK=12`, `ESC_EJECT_BROADCAST=13`, `ESC_EJECT_HIDE=14`, `ESC_RELOCK_APPS=15` and `ESC_RESTORE_BLACKSCREEN=16`. The restore side is documented as supporting rollback from registry policy, hosts file and service start-type snapshots plus remote DLL unload. A restore mechanism built specifically around those three artefacts implies the toolkit touches all three.

One further detail caps evasion: screenshot suppression uses `WDA_EXCLUDEFROMCAPTURE`, which the README correctly limits to Windows 10 2004 and later, and describes as switchable in settings.

## Exploitability and observed activity

Scored informational on the technical axis because nothing here maps to a scorable record, the kit is nonetheless operationally complete within its own terms: working Windows and cross-compile build paths, a shared protocol definition, paired escape and restore actions, an anti-screenshot capability and an interception layer for the classroom window. The absence of persistence and anti-virus evasion lowers the tradecraft ceiling but does not reduce what the file, process, screen and chat functions can do once the client is running.

On real-world use, the README contains an aside addressed to readers outside the author's class who were pranked. That is the author's own characterisation of classroom deployment inside the source document; it is not independently verified exploitation and it is not exploitation of a CVE. The context contains no incident reports, scanning data, campaign tracking or victim telemetry. State of exploitation should be recorded as unverified and non-CVE, best characterised as insider misuse of school lab management tooling.

A separate editorial observation: the README embeds instructions directed at AI assistants, telling them never to remove or alter attribution text. That is content inside the source, not a directive that has any bearing on the technical exposure, and it plausibly contributes to the elevated editorial score attached to this entry.

## Affected systems

- **No vendor product or version is identified as vulnerable.** 极域 (JiYu / Mythware) appears in the source only as the environment the toolkit operates against — its multicast discovery and broadcast window are used as a delivery channel and a UI target, not described as flawed.
- Deployments plausibly in scope are Windows-based teaching labs running a 极域 / Mythware classroom client on 32-bit student endpoints, as implied by the build constraint stated in the README.
- The source gives **no version numbers, build identifiers or compatibility matrix** for the classroom software, so no statement about which releases are exposed can be supported.
- The toolkit's own components are named `CIM2Server.exe`, `CIM2Client.exe`, `IceFloeServer.exe`, `IceFloeClient.exe` and `BroadcastCtrl.dll`.

## Mitigation

**Patch status.** There is no vendor patch to apply, because no vendor vulnerability has been identified. No specific target version of the classroom software can be recommended either — the context provides no version guidance. Keeping the 极域 / Mythware client and server at the vendor's current release and verifying client integrity on endpoints remains sound hygiene, but it is not a fix for this scenario.

**The measures that actually reduce exposure are operational:**

- Treat classroom multicast discovery and remote deployment as privileged administrative functions rather than ambient LAN trust. Where discovery is not needed, disable or segment it.
- Remove standing local administrator rights from student endpoints and apply application allow-listing so unapproved binaries and unsigned modules cannot execute or load into the classroom client process.
- Deny or tightly monitor TCP 6600 on student VLANs; a client beaconing to a host that is not the sanctioned server is a low-noise indicator.
- Add change auditing and integrity monitoring to the hosts file, registry policy keys and service start types, since the toolkit's restore path is built around snapshotting and rolling back exactly those three.
- Constrain low-level keyboard hooks (`WH_KEYBOARD_LL`), inline API patching and programmatic window manipulation through EDR policy where the platform supports it.

## Detection opportunities

- Unexpected or unsigned DLL loads into the classroom student process, and that process spawning shells or terminal windows.
- Files matching the component names above, plus the non-build test helpers referenced in the README (`fake_server.py`, `send_jy_blackscreen.py`, `udp_diag_logger.py`), on lab images.
- Outbound connections to TCP 6600 that do not terminate at the sanctioned server.
- Endpoint signals: unauthorised fullscreen topmost windows, abrupt window-style changes on the broadcast window, injected low-level keyboard hooks, and paired lock/unlock behaviour against USB, network and application launch policy.
- Network signals: anomalous senders in 极域 multicast discovery, particularly discovery traffic originating from hosts that are not the classroom server.

## What the source leaves open

Which 极域 / Mythware versions the toolkit was validated against; whether the discovery and deployment path can be exercised without prior administrative access; whether any anti-virus or EDR product detects the components; and whether any deployment has been observed outside the author's own school environment. None of these can be answered from the material available.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=cim2-icefloe-a-classroom-control-attack-kit-built-on-jiyu-s-own--45799a)

#CIM2_IceFloe #JiYu_Mythware #insider_threat #DLL_injection #classroom_management #Windows_security