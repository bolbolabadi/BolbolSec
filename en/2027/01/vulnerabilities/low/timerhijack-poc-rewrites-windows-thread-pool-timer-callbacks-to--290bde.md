# TimerHijack PoC Rewrites Windows Thread Pool Timer Callbacks to Run Payloads Without Creating Threads

![TimerHijack PoC Rewrites Windows Thread Pool Timer Callbacks to Run Payloads Without Creating Threads](timerhijack-poc-rewrites-windows-thread-pool-timer-callbacks-to--290bde.png)

## Executive summary

TimerHijack is a proof-of-concept tool distributed through a Sploitus exploit listing that performs process injection on Windows 10/11 x64 by mutating an object the operating system already maintains: an active thread pool timer. Rather than registering new work or forcing a remote thread into a victim, the tool rewrites the `Callback` function pointer inside an existing `FULL_TP_TIMER` heap structure and then waits for the target's own worker thread to dispatch it during normal timer expiration.

The release is a technique demonstration, not a scored vulnerability. The listing contains no CVE identifier, no Microsoft or MSRC reference, no CVSS vector, no CWE mapping and no patch information, and its own embedded risk line reads `technical=0/100, editorial=43/100, severity=informational` with the explanation `no vulnerability records linked — nothing to score`. Any severity judgement therefore reflects analyst assessment of the mechanism, not a coordinated disclosure record.

Two qualifiers matter when reading the author's claims. First, the metadata timestamp on the listing (`2026-12-31 14:29:29`) is inconsistent with the surrounding material, so the publication date is unreliable. Second, the phrase "no admin required" should be read literally: no elevation is needed to inject into processes owned by the same user, but the technique provides no path across user or integrity boundaries.

## How the mechanism works

A thread pool timer on the Windows heap is a `FULL_TP_TIMER` structure. It holds a `VFuncs` pointer into ntdll's `.rdata` at offset `+0x08` and, at offset `+0x50`, a `Callback` function pointer. According to the project documentation, that callback is stored as a plain pointer and is not protected with `EncodePointer`.

Because the pointer is neither encoded nor isolated from cross-process memory writes, an injector holding the right handle access can redirect execution by overwriting eight bytes. The documented sequence is:

1. Create a temporary timer in the injector process and scan its own memory to learn the local `VFuncs` value.
2. Scan the target's read/write heap at 8-byte alignment for that signature to locate candidate `FULL_TP_TIMER` structures.
3. Allocate read/write memory in the target, write shellcode, and flip the region to `PAGE_EXECUTE_READ`.
4. Overwrite the `+0x50` `Callback` with the shellcode address.
5. Wait for the located timer to expire naturally on the target's pre-existing worker thread.
6. Restore the original callback pointer.

The distribution includes `timerhijack.exe`, a `victim.exe` test target with a known periodic timer, and `probe.exe` for structure-layout probing, built with MinGW-w64 (MSYS2 recommended). Testing is documented on Windows 11 build 26300.

## Why the technique is notable

The author explicitly contrasts the approach with SafeBreach's PoolParty (2023), which documented eight variants that insert new work items into a target's thread pool. TimerHijack instead mutates a timer that already exists, so no new timer registrations and no new allocations inside the pool's internal structures occur, and the injector never signals, queues or creates anything to provoke execution.

The stated evasive properties are no thread creation, no APC injection, no kernel objects such as events, timers, semaphores or completion ports originating from the injector, a self-cleaning restore step, and a natural callstack through the legitimate timer dispatch routines. The author also describes "universal targets" — the claim being that every Windows process carries system-created thread pool timers, so the injectable structure is essentially everywhere. Whether any given process actually exposes a live, signature-matching timer is a separate question, addressed below.

## Constraints an operator would encounter

Execution is asynchronous and entirely dependent on the located timer firing again. A one-shot timer that has already expired or been cancelled will produce nothing. Success also hinges on reliably identifying a live `FULL_TP_TIMER` by signature scan, and the source material does not address false positives or failure handling. Restoring the callback pointer does not reclaim the allocated RX shellcode page, which remains in the target process as a forensic artifact. Most importantly, the tool presupposes an existing primitive to open the target with memory read, write and protection rights; the documentation never explains how that handle is obtained.

The mechanism is therefore not a privilege escalation. It inherits the injector's user context and cannot cross user or integrity boundaries without separate access. Higher-integrity processes — SYSTEM services, protected processes, most endpoint security services — remain out of reach for an unprivileged injector.

## Affected systems

- The release describes Windows 10 x64 and Windows 11 x64 as its scope; documented testing covers only Windows 11 build 26300, so Windows 10 coverage is stated by the author rather than independently evidenced in the source material.
- The technique is not tied to a specific application. Any process the injector can open with VM read, VM write and protection-change rights — in practice, processes running as the same user at a compatible integrity level — is a potential target.
- No CVE, vendor advisory, patch identifier or affected-version matrix is provided in the source material. No vendor fix is identified.

## Mitigation

The following hardening and detection guidance is analyst-derived from the described mechanism and is not documented in the source material. No vendor remediation exists to reference.

**Hardening**

- Apply process mitigation policies to high-value same-user targets: `ProhibitDynamicCode` (ACG) interferes with the allocate-then-flip-to-RX step, while `MicrosoftSignedOnly` / CIG constrains executable content.
- Run sensitive user-mode components as protected processes (PPL) so lower-privileged processes cannot obtain `VM_WRITE` handles to them.
- Enforce account and integrity separation, and audit `SeDebugPrivilege` assignments to shrink the set of processes a compromised account can open.

**Detection**

Stack-based heuristics alone will not catch this, because the dispatch callstack is the legitimate timer path. Detection should key on the observable preparation steps instead:

- Cross-process handle opens requesting `VM_READ`, `VM_WRITE` or `VM_OPERATION`, particularly against browser or security-tool processes from unusual parents. Remote-thread creation events will not fire here.
- `VirtualProtectEx` calls that flip another process's heap region to an executable protection, and allocations or writes landing in heap rather than image regions.
- Read-memory burst patterns consistent with 8-byte-aligned signature scanning of heap memory.
- Runtime integrity scanning for `FULL_TP_TIMER`-like structures whose `+0x50` callback points into non-image, non-Microsoft executable memory, and for thread execution whose instruction pointer lands in module-less RX pages while the dispatching thread is a pre-existing pool worker.

## Known exploitation

None is reported in the provided context. The material documents a public proof-of-concept release with build and test notes only; there is no mention of in-the-wild use, incident reporting or detection coverage. That absence is not evidence of non-use — the source simply contains no telemetry either way.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=timerhijack-poc-rewrites-windows-thread-pool-timer-callbacks-to--290bde)

#Windows #process_injection #TP_TIMER #thread_pool #defense_evasion #malware_tradecraft