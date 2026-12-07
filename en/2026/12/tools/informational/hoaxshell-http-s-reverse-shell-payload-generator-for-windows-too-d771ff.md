# HoaxShell: HTTP(S) Reverse Shell Payload Generator for Windows — Tools Review

![HoaxShell: HTTPS Reverse Shell Payload Generator for Windows — Tools Review](hoaxshell-http-s-reverse-shell-payload-generator-for-windows-too-d771ff.png)

## What is HoaxShell?

HoaxShell is an open-source Windows reverse shell **payload generator** and **handler** that abuses the HTTP(S) protocol to establish a beacon-like reverse shell. The project pairs a Python listener on the operator side with dynamically generated PowerShell payloads on the target side. As stated by the project author t3l3machus, the concept "could be implemented by using protocols other than http or pre-installed exes," and the resulting sessions "promote the illusion of having a shell, but are far from an actual pty."

The repository is distributed under the BSD license, was developed on Kali Linux, and is marked as maintained. Compatibility requirements explicitly stated in the README are **Python ≥ 3.6** for the listener and **PowerShell v3.0 or later** on the endpoint. The README also notes that the latest project iteration is the **HoaxShell standalone listener** with refreshed payload templates, and that the tool can be used directly from [revshells.com](https://revshells.com) by selecting hoaxshell as the listener.

## Practical Use

HoaxShell fits typical post-exploitation workflows:

- Establishing a quick HTTP/S callback from a compromised Windows host during a penetration test.
- Maintaining low-bandwidth, beacon-style sessions where operational footprint matters more than full terminal fidelity.
- Generating obfuscation-friendly templates that defenders can analyze in blue-team or purple-team exercises.
- Demonstrating AMSI-aware PowerShell payload behavior for detection engineering.

## Installation

The upstream README documents the following installation procedure for a Kali-like operator environment:

```bash
git clone https://github.com/t3l3machus/hoaxshell
cd ./hoaxshell
sudo pip3 install -r requirements.txt
chmod +x hoaxshell.py
```

The supplied source excerpt does not include the contents of `requirements.txt`, so the underlying dependency list and pinned versions cannot be quoted here. The state of `requirements.txt` should be reviewed before use in any production-adjacent operator environment.

## Usage

HoaxShell generates **random values** for the session id, URL paths, and a custom HTTP header name every time the script is started. As a result, each payload is bound to the specific listener instance that generated it. The `-g` flag bypasses this behavior so an operator can re-establish an active session or reuse a past generated payload with a new listener.

### Basic HTTP Shell Session (`-s`)

The default payload uses `Invoke-Expression` and is base64 encoded for convenience. Use the in-session `rawpayload` command or the `-r` startup flag to obtain the raw PowerShell.

```bash
sudo python3 hoaxshell.py -s <your_ip>
```

### File-Based Payload Mode (`-x`)

The `-x` option accepts an absolute path to a `.ps1` file that the payload will write and then execute on the target. The author recommends inspecting the raw payload first to confirm the path is solid.

```bash
sudo python3 hoaxshell.py -s <your_ip> -x "C:\Users\$env:USERNAME\.local\hack.ps1"
```

### Detection-Aware Configuration

The README states that **as of 2022-10-18**, hoaxshell payloads are flagged by AMSI and the malware encyclopedia, and that Microsoft Defender generally detects them today. The maintainer points to two obfuscation walkthroughs on YouTube:

- HoaxShell-specific example: [youtube.com/watch?v=iElVfagdCD4](https://youtube.com/watch?v=iElVfagdCD4)
- Generic PowerShell reverse-shell templates: [youtube.com/watch?v=3HddKylkRzM](https://youtube.com/watch?v=3HddKylkRzM)

From a defensive standpoint, payload obfuscation should be treated as an **indicator of increased risk** rather than as effective mitigation. Behavioral analytics, Script Block Logging, command-line telemetry, and network beaconing analysis are likely to surface the underlying activity even when signatures change.

### Recommended Usage Over HTTPS

The README explicitly advises using HoaxShell **over HTTPS** and notes that the listener utilizes a custom HTTP header to transfer session information. The supplied excerpt is truncated before the exact recommended command is reproduced, so the precise flag combination cannot be quoted here; operators should consult the README of the [t3l3machus/hoaxshell](https://github.com/t3l3machus/hoaxshell) repository for the current HTTPS instructions.

## Notable Features

- **Randomized session metadata** — session IDs, URL paths, and the custom HTTP header name are regenerated on every listener start.
- **Session reuse mode (`-g`)** — re-establishes a session or pairs a new listener with a previously generated payload.
- **Dual transport** — both HTTP and HTTPS are supported according to the README.
- **Two payload strategies** — `Invoke-Expression` (default) and a file-based write-and-execute mode via `-x`.
- **Encoded or raw output** — default base64 form, with the raw PowerShell surfaced via the `rawpayload` prompt or the `-r` startup argument.
- **Web tooling integration** — payload generation through [revshells.com](https://revshells.com) with hoaxshell selected.
- **Active maintenance** — project marked as maintained at the time of the source snapshot.

The README also notes that HoaxShell's HTTP(S) transport may help the resulting traffic resemble ordinary web requests, which complicates naive detection — though no specific quantitative evasion guarantee is established by the source.

## Video Presentations and Documentation

Community demonstrations referenced in the README include:

- John Hammond walkthrough (October 11, 2022): [youtube.com/watch?v=fgSARG82TJY](https://youtube.com/watch?v=fgSARG82TJY)
- Original release demo by the author (July 15, 2022): [youtube.com/watch?v=SEufgD5UxdU](https://youtube.com/watch?v=SEufgD5UxdU)

## Comparison Notes

The supplied source does not benchmark HoaxShell against other PowerShell-aware C2 frameworks such as Empire, Covenant, or Mythic, so a quantitative head-to-head cannot be presented here. Differentiating characteristics evident from the project itself:

- **Single-file Python listener** rather than a multi-agent C2 platform with built-in implant management.
- **Beacon-style HTTP(S) channels** rather than long-lived interactive sockets.
- **Built-in session randomization** without requiring a profiler or operator-managed config files.
- **BSD-licensed** codebase, developed and tested on Kali Linux with `pip3`-based dependencies.

## Operational Considerations

- **Authorization** — the tool is marked by its author as "purely made for testing and educational purposes." Use only against environments with explicit written permission and applicable legal authorization.
- **Endpoint detection** — modern EDR solutions and AMSI generally flag HoaxShell's default templates; obfuscation alters signatures without eliminating underlying behavior.
- **Network footprint** — beaconing over HTTP(S) can blend with web traffic, but the listener is unauthenticated and beacon patterns are visible to network defenders.
- **Operator environment** — tested on Kali Linux; the listener requires Python 3.6 or later, while endpoints are expected to run PowerShell v3 or later.

## Expert Insight

HoaxShell's value is its simplicity: a one-file Python listener, transparent PowerShell templates, and predictable HTTP(S) beaconing. That simplicity helps red teams spin up sessions quickly, and it helps blue teams build durable detection content around `Invoke-Expression`, encoded PowerShell, and custom HTTP headers. The 2022-10-18 AMSI detection entry demonstrates how quickly signature-based controls evolve around community-published payload templates, reinforcing a behavioral and telemetry-led detection posture rather than a signature-chasing one.

## Recommendations

- Track and analyze outgoing HTTP(S) beacons carrying unusual URL paths or custom headers from Windows hosts.
- Collect PowerShell Script Block Logging and command-line telemetry, especially for `Invoke-Expression` and `-EncodedCommand` activity.
- Deploy application control (WDAC, AppLocker) and constrained language mode where the operating environment allows.
- Restrict outbound web egress from workstations and servers to approved destinations.
- Treat obfuscated PowerShell payloads as a higher-risk indicator rather than as a replacement for behavioral detection.
- Use HoaxShell-generated samples in purple-team exercises to validate detection coverage end-to-end.
- Keep credentials segmented and rotate them whenever a compromise involving this class of tooling is suspected.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=hoaxshell-http-s-reverse-shell-payload-generator-for-windows-too-d771ff)

#HoaxShell #ReverseShell #PowerShell #RedTeam #PenetrationTesting #CybersecTools