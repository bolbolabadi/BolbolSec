# HeapCommit: Turning the Windows Heap's Own Commit Callback Into a Cross-Process Injection Vector

![HeapCommit: Turning the Windows Heap's Own Commit Callback Into a Cross-Process Injection Vector](heapcommit-turning-the-windows-heap-s-own-commit-callback-into-a-8e707a.png)

## Overview

HeapCommit is a public proof-of-concept, distributed through the sploitus.com exploit aggregator, that implements process injection by hijacking a function pointer inside a target process's default heap metadata. The artifact is not a memory-corruption vulnerability: no CVE, vendor bulletin or patch is referenced anywhere in the material, and the aggregator's own scoring records it as informational on the grounds that no vulnerability records are linked.

The interesting research question it implicitly poses is narrow and practical: can a documented, normally-NULL internal heap callback be repurposed as an in-target code-execution trigger from another process, operating under standard user rights, with only a shellcode region and a single 8-byte pointer written across the boundary?

## The mechanism, as demonstrated

Every Windows process owns a default heap — a `_HEAP` structure backing `HeapAlloc`, `malloc` and a large share of Win32 allocations. On the tested build the structure holds a `CommitRoutine` function pointer at offset `+0x168`, invoked as `CommitRoutine(Base, &CommitAddress, &CommitSize)` when the allocator must commit new virtual pages. By default the pointer is NULL, so the path is normally never taken.

The slot is stored XOR-encoded with a per-heap key. In the default state the stored QWORD therefore *is* the key, because `NULL ^ key` yields `key`. Reading one QWORD at `heap_base+0x168` simultaneously recovers the key and confirms no custom commit routine is installed — the protected value leaks the protection.

The PoC's operational chain, per its README:

1. Read the target's PEB via `NtQueryInformationProcess` to obtain `ProcessHeap` and locate the default heap base; the heap signature at `+0x010` is shown as `0xFFEEFFEE` and can be used to validate the structure.
2. Read `heap_base+0x168` and treat the stored value as the XOR key.
3. Allocate RW memory inside the target, write a trampoline plus shellcode, and flip the region to RX with `VirtualProtectEx`.
4. Encode the trampoline address as `addr ^ xor_key`.
5. Write the encoded pointer back to `heap_base+0x168`.
6. Wait for the target's next heap growth.
7. When pages are committed, the trampoline runs: it commits the requested pages, restores the original pointer, spawns a thread to execute the shellcode, and returns `STATUS_SUCCESS` so the allocator continues normally.

The author enumerates the design properties that follow from this ordering: the injector never creates a remote thread itself (the trampoline performs an in-target `CreateThread`); no APC is queued and no thread context is modified; the trigger is passive, driven by the victim's own allocation behaviour rather than forced by the attacker; the original pointer is restored before the payload thread starts, making the technique self-cleaning; execution occurs while the heap lock is held, so the call stack resembles a normal commit path; and no administrative privileges are required.

## Methodology and tooling

The release ships as a MinGW-w64 build (MSYS2 recommended) driven by a `make` target that produces three binaries: `heapcommit.exe`, the injector; `victim.exe`, a test target with steady heap growth; and `probe.exe`, a utility for deriving the `CommitRoutine` offset and encoding on a given build. The presence of the probe is itself an admission that `+0x168` is version-dependent — the offset is asserted valid for Windows 11 x64 build 26300 and must be re-derived elsewhere.

Stated prerequisites bound the technique tightly: Windows 11 x64, tested on build 26300; a target backed by the NT Heap rather than the Segment Heap; and a target that allocates enough to actually trigger page commits, without which the passive trigger never fires.

## Evidence, scope and what is absent

The evidence presented is a working implementation plus a test harness that exercises it, and the mechanism description is explicit and internally consistent. Beyond that, the material is thin. There are no file hashes, no command-and-control indicators, no campaign data and no attribution, so the artifact cannot be tied to any actor or intrusion. There is no confirmation of vendor awareness, and no indication that Microsoft has hardened or changed the field. There are no measurements of trigger reliability across workloads, and the exact set of process access rights required to perform the cross-process reads, allocation and write is not enumerated — the implicit set would include query, VM-operation and VM-write rights, but that should be confirmed empirically rather than assumed.

The novelty claim is likewise an assertion. The author states that cross-process injection via this field, combined with XOR key recovery from the NULL-encoded slot, has not previously been published as an injection technique, while noting that `_HEAP.CommitRoutine` itself is already documented in *Windows Internals* (Yosifovich et al.) and in reverse-engineering material. The novelty therefore rests on the method, not on discovery of the field.

One incidental detail deserves caution: the sample output in the README shows a banner line reading `Published: 2026-12-31 17:54:44.000`. That appears to be a canned or placeholder string emitted by the tool rather than a credible disclosure date, and should not be used for timeline analysis.

## Limitations

The constraints are real and worth stating plainly. Because the injector does not force the commit, payload execution depends on the victim's allocation pattern; a quiet target may delay the trampoline indefinitely, which is a reliability problem for time-sensitive operations. Segment Heap targets are outside the implementation's scope. The offset is build-specific and brittle across Windows updates. And the whole chain presupposes that the attacker is already executing on the host at the same or higher integrity level as the target, with the ability to open it and perform cross-process reads, allocations and writes.

## Interpretation: why this matters for defenders

What the researcher demonstrated is a working, build-specific injection primitive. What follows from it — my interpretation, not a claim in the source — is that this is a post-compromise defense-evasion technique rather than an intrusion vector. It does not cross integrity boundaries on its own, it is not a persistence mechanism, it is not remote, and it is not a memory-safety flaw that could corrupt or crash an unmodified system. Its value to an operator is that it sidesteps the primitives most commonly alerted on (remote thread creation from the injector, APC queuing, context hijacking) and leaves almost no durable state, since the pointer is restored before the payload thread begins running.

The broader lesson is a design one. A per-heap XOR key stored in the very slot it protects is obfuscation, not integrity: the moment the protected value is NULL, any reader with cross-process read access recovers the key for free. Encoding schemes of this shape are worth treating with suspicion in general, because they raise the cost of casual inspection without raising the cost of deliberate tampering.

## Detection considerations

The source offers no vendor mitigation or signature; the following are analyst-derived observations, not vendor guidance. Because the pointer is cleaned before the payload thread runs, post-execution memory forensics on the `CommitRoutine` slot will show the NULL-encoded-key value and no residue of the hijack — detection has to happen at or before the write, or downstream at the thread.

The most durable observable is a thread whose start address lies outside any mapped module in the target process, since the trampoline's in-target `CreateThread` still produces one regardless of how quiet the injector is. Around that, useful signals include: cross-process writes directed at the heap metadata page, particularly the region containing the heap base and the `0xFFEEFFEE` signature, rather than only at image or code regions; small private, non-image regions transitioning from RW to RX; and behavioural correlation, where a heap-metadata write is followed shortly by heap growth and a new anomalous thread.

Preventively, the chain's hard precondition is the cross-process write capability itself. Constraining which processes can be opened with VM-write rights, using handle-open telemetry, and applying Protected Process Light to high-value targets removes the precondition rather than the technique. Preferring Segment Heap configurations where feasible eliminates this specific target on the tested build — a design-level reduction, not a fix. Note that the build-specific nature of `+0x168` means ordinary Windows updates raise the failure rate of this implementation, but that brittleness is incidental and must not be counted as remediation.

## Bottom line

HeapCommit is a credible, low-privilege injection and defence-evasion technique with a narrow, build-specific implementation and a hard dependency on pre-existing cross-process write access. It deserves detection-content coverage for heap-metadata tampering and anomalous in-process thread creation. It does not, on its own, constitute an unpatched vulnerability that warrants emergency remediation.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=heapcommit-turning-the-windows-heap-s-own-commit-callback-into-a-8e707a)

#windows_internals #process_injection #defense_evasion #heap_metadata #CommitRoutine #threat_detection