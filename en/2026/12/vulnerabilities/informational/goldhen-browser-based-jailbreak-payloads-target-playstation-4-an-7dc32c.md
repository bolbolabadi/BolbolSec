# GoldHEN Browser-Based Jailbreak Payloads Target PlayStation 4 and PlayStation 5

![GoldHEN Browser-Based Jailbreak Payloads Target PlayStation 4 and PlayStation 5](goldhen-browser-based-jailbreak-payloads-target-playstation-4-an-7dc32c.png)

## Executive summary

The intelligence concerns a publicly available collection of browser-based exploit payloads targeting Sony PlayStation 4 and PlayStation 5 consoles through the WebKit browser engine. It includes separate chains for PlayStation 4 firmware 5.05, 6.72, 9.00, and 9.04, plus a unified `g2all` payload described as supporting both PlayStation 4 and PlayStation 5.

The payloads are not limited to a browser crash or a userland proof of concept. Their documented execution path reaches arbitrary kernel read/write, constructs return-oriented programming chains, disables write protection by modifying `CR0`, patches syscall handlers to permit unsigned code execution, and installs the GoldHEN homebrew enabler. Related frontends manipulate PSN account IDs through native kernel calls, including a write to the fixed address `0x9111110000` in the 6.72 payload.

The available source does not associate these flaws with CVE identifiers, provide a CVSS vector, identify affected Sony releases through a vendor advisory, or report exploitation in the wild. It therefore supports the conclusion that reusable exploit code exists for the listed firmware, but not a claim that current consoles or active campaigns are broadly affected.

## Affected systems

The repository explicitly identifies these targets:

- Sony PlayStation 4 running firmware 5.05
- Sony PlayStation 4 running firmware 6.72
- Sony PlayStation 4 running firmware 9.00
- Sony PlayStation 4 running firmware 9.04
- Sony PlayStation 5 through the unified `g2all` payload

The affected component is the console's bundled WebKit-based browser and, in the PS4 5.05 chain, a kernel-level Berkeley Packet Filter double-free condition. The source does not establish which newer PS4 or PS5 firmware releases remain vulnerable, so current-release applicability should not be inferred from this collection alone.

## Exploit chain and root cause

### Browser-side memory corruption

The attack begins when the console's built-in browser loads a crafted web page. For PS4 firmware 5.05, `exploit.js` describes a type-confusion condition involving `Array.prototype.concat` and an iframe-based cross-realm object leak. This stage produces arbitrary userland read/write primitives.

The unified implementation uses a different browser path. Its `worker.js` script initializes the exploit primitives and exchanges control data with the main thread through `postMessage`. The source does not disclose the precise WebKit defect used by every payload.

### Transition into kernel exploitation

After obtaining userland memory access, the payload traverses the kernel's `allproc` list. It uses `ioctl` with `FIOSETOWN` on a pipe file descriptor during this process. The PS4 5.05 chain additionally uses a BPF double-free kernel vulnerability.

The code then builds a kernel ROP chain from gadgets in the kernel image. The documented chain includes gadgets labeled `pop rdi`, `pop rsi`, and `mov cr0 rax`, together with syscall patches. For the 9.00v3 payload, `relocator.js` relocates chains using `libc_base` and `webkit_base` offsets.

### Kernel modification and GoldHEN installation

Once the kernel chain executes, it modifies `CR0` to disable write protection, patches syscall handling to allow unsigned code execution, and loads the GoldHEN payload. The result is a homebrew enabler installed on the console.

### PSN account manipulation

The repository also includes account-related frontends. The 6.72 `frontend.js` provides an interface for setting PSN account IDs across 16 accounts by writing to `0x9111110000` and invoking native code through a pivot. The 9.00v3 package includes a Chiaki-compatible account ID interface in `frontend.js`.

These capabilities extend the impact beyond homebrew installation. They can alter account data presented to PlayStation Network, creating potential integrity and fraud concerns where downstream systems trust the console-reported identity.

## Real-world risk

The collection is operational rather than conceptual: it contains version-specific directories, browser-delivered payloads, relocation logic, ROP construction, and post-exploitation interfaces. Its existence indicates that the underlying flaws can be chained into repeatable kernel-level compromise on the explicitly listed firmware.

Several factors limit the severity assessment:

- The attack path requires navigation to the payload in the console's built-in browser.
- Coverage is confined to the firmware versions named by the repository, while the status of newer releases is unknown.
- No CVE, CVSS score, Sony advisory, or patch record is linked.
- No malware campaign, exploitation telemetry, or confirmed in-the-wild activity is described.
- The source presents the material as exploit or research tooling and does not establish malicious use.

For that reason, the appropriate impact classification for this intelligence is **informational**. The technical capabilities are serious on a vulnerable console, but the available evidence does not establish broad exposure or an active threat campaign against current systems.

## Mitigation

### Console owners

Sony firmware updates are the primary control for the listed chains. Consoles running PS4 firmware 5.05, 6.72, 9.00, or 9.04 should be moved to the latest applicable system software. The source does not name a safe release threshold, so current compatibility and release notes should be checked through Sony's normal update channels.

Because exploitation is browser-delivered, console browsers should only visit trusted destinations. Network filtering can reduce exposure by blocking access to known exploit-hosting sites, although the source does not describe a network-side bypass or a way to trigger the chain without navigation.

### Platform operators

Hardening the bundled WebKit engine and correcting the kernel BPF double-free used by the PS4 5.05 chain would break documented stages of exploitation. The source does not state which vulnerabilities Sony has already remediated in current firmware.

### Service and account-integrity teams

Potential indicators associated with the documented tooling include:

- GoldHEN artifacts on a console filesystem
- Syscall-handler modifications that permit unsigned code execution
- PSN account identifiers that differ from expected account state
- Identity mismatches between console-supplied account information and independently verified PlayStation Network identity

These indicators can support investigation, but none is presented by the source as a unique detection signature for a specific attack campaign.

## Expert insight

The important security property here is not merely the WebKit memory-safety flaw. It is the conversion of browser-level corruption into a flexible kernel execution primitive. Once an attacker can relocate code, traverse kernel structures, alter `CR0`, and patch syscall handlers, the console's trust boundary is effectively broken. The included PSN account manipulation shows that exploitation can affect server-facing identity signals as well as local software integrity.

At the same time, exploit repositories are often double-edged. Their existence can support homebrew research, regression testing, and defensive understanding, but it also lowers the barrier for opportunistic abuse. Without vendor records or telemetry, the evidence supports visibility and version-focused risk management rather than an assertion of widespread exploitation.

## Actionable recommendations

1. Confirm the firmware version of managed PS4 and PS5 systems and compare it with Sony's current release information.
2. Apply available console system-software updates to consoles running 5.05, 6.72, 9.00, or 9.04.
3. Restrict console-browser navigation to trusted destinations and block known exploit-hosting infrastructure where policy permits.
4. Look for GoldHEN artifacts, unexpected account identifiers, and identity inconsistencies on systems that support account-integrity or anti-fraud workflows.
5. Treat the `g2all` PS5 applicability as unverified for a specific PS5 firmware until Sony release notes or reproducible testing establish the affected range.
6. Avoid assigning a CVE identifier or CVSS rating without an authoritative record linking the repository to a specific vulnerability.

## Limitations

This analysis is based on one source. It contains no CVE identifiers, CVSS vectors, vendor advisories, patch notes, current-firmware test results, or exploitation telemetry. Claims about newer firmware, wider deployment, or malicious campaigns would therefore be speculative.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=goldhen-browser-based-jailbreak-payloads-target-playstation-4-an-7dc32c)

#PlayStation #WebKitExploit #KernelExploit #ConsoleSecurity #GoldHEN #Jailbreak