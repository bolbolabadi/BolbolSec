# effective-waffle: A New Threadpool-Based Sleep Encryption Reference for EDR Evasion Research

![effective-waffle: A New Threadpool-Based Sleep Encryption Reference for EDR Evasion Research](effective-waffle-a-new-threadpool-based-sleep-encryption-referen-2bcce6.png)

## Background

The offensive security community has long studied *sleep encryption* — a class of technique in which a process encrypts its own in-memory content while its execution thread is suspended, so that endpoint protection relying on periodic memory snapshots sees only ciphertext during idle windows. Several reference implementations have been published over the past few years under names such as Ekko and RustChain. A new GitHub repository — internally and externally referred to as **effective-waffle** — joins that lineage with a threadpool-orchestrated variant.

The aggregator listing that surfaced the project rates its technical risk floor at zero out of 100, with the explicit note that no vulnerability records are linked. That assessment is consistent with what the artifact actually is: a **technique publication and source-code release**, not a CVE-eligible defect and not a campaign report.

## What the Tool Actually Does

According to the project's own README, the implementation revolves around four Windows threadpool APIs:

- `TpAllocWork`
- `TpPostWork`
- `TpWaitForWork`
- `TpReleaseWork`

These are used to **create, execute, wait on, and release** a work item whose callback is not a conventional function pointer. Instead, the callback is described as deliberately imperfect assembly that chains a sequence of ROP gadgets. Each gadget either pops hard-coded constants into the correct argument registers, or pulls argument values from a struct passed via the `TpAllocWork` parameter, before returning into the next gadget or function.

Padding — five pushed garbage values followed by a gadget that adjusts the stack pointer by forty bytes — is inserted between calls to compensate for what the author describes as "weird stack stuff." The author acknowledges that this workaround produces a visibly unusual call stack and offers no cleaner alternative.

## Lineage and Credits

The README credits four external references that situate effective-waffle inside the existing body of sleep-encryption research:

- **Kudaes** — credited for **RustChain**, the source of the ROP idea adopted by the author.
- **C5pider** — credited for **Ekko** and for helping the author understand sleep encryption.
- **x86matthew** — credited for help troubleshooting stack issues.
- **NinjaParanoid** — credited for a blog post covering the `Tp*` APIs.

No further victims, campaigns, deployments, or affected products are described.

## Why the Technique Matters Defensively

Even though no exploit-in-the-wild evidence is presented, the technique is relevant to detection engineers for several concrete reasons:

- **Threadpool envelope instead of new-thread creation.** Using `TpAllocWork` and `TpPostWork` shifts execution onto the Windows threadpool rather than creating a fresh thread via `CreateThread` or `NtCreateThreadEx`. Telemetry in some endpoint stacks has historically weighted thread-creation events more heavily than threadpool reuse, so an implant that lives entirely inside threadpool workers reduces a specific class of observable signal.
- **ROP-fragmented call chain.** Because the actual encryption routine is reached through a ROP chain rather than a clean function pointer, ordinary stack-walking-based analysis encounters a frame shape that does not match a normal call site. The author describes this honestly as producing a "disgusting" call stack; that visible ugliness is itself the side effect.
- **Argument passing via `TpAllocWork` parameter.** Sensitive argument values — addresses, sizes, keys — live inside the struct delivered to the threadpool, not on the stack at the moment of the encryption call, which complicates naive argument inspection from a debugger.
- **Build-specific gadget surface.** The author explicitly states that they developed and tested on **Windows Server 2016** and that the ROP gadgets used "will [not necessarily] be present in all versions of windows." This bounds the out-of-the-box portability of the reference; broad deployment would require re-gadgeting per Windows build.

The combination of these properties — threadpool residency, ROP-fragmented frames, struct-mediated arguments, and build-dependent gadget sets — is what gives the family of techniques its defensive friction. Nothing in the source material claims the project bypasses any specific named product.

## Affected Surface (From the Source Only)

- **Operating system implicated:** Microsoft Windows, because the technique relies on the Windows threadpool subsystem and on ROP gadgets present in Windows-shipped binaries.
- **Development target:** Windows Server 2016. Other Windows releases are not validated in the source.
- **Defensive counterpart (not named in source):** endpoint security products whose detection strategies lean on periodic scan of unencrypted process address space.
- **CVE / advisory / patch:** none referenced. The aggregator's technical score field reflects exactly that fact.

## What Defenders Can Take From This

There is no patch to deploy and no advisory to track from this publication. The operational value is in keeping detection content current:

- Treat `TpAllocWork` followed swiftly by `TpPostWork` in processes that are not document-handlers, GDI workers, or other well-known heavy threadpool consumers as an enrichment signal worth investigation.
- Capture threadpool worker thread stacks at scan time, not only at process start, so an implant that sleeps within `TpWaitForWork` cannot rely on the absence of scan-time stack capture to hide.
- Flag call frames whose return addresses do not resolve into known module export regions during sensitive operations — the deliberate stack ugliness the author describes is a detectable anomaly when examined from the right vantage point.
- Track variants of this technique family across publications so detection rules generalize rather than chasing a single repository.

## Bottom Line

effective-waffle is the latest in a line of public sleep-encryption reference implementations. It adds threadpool residency and ROP-driven argument marshalling to a technique family that already includes Ekko and RustChain, with portability bounded by the ROP gadget set of the author's development build. The artifact is a research publication, not a vulnerability report; the right answer on the defender side is updated detection content and continued threat-intel awareness, not a remediation cycle.

**Source:**

- https://sploitus.com/exploit?id=KITPLOIT:TOOLS-GITHUB-SUSMDT-EFFECTIVE-WAFFLE&utm_source=rss&utm_medium=rss

[Full story](http://127.0.0.1:8090/en/writeup.php?slug=effective-waffle-a-new-threadpool-based-sleep-encryption-referen-2bcce6)

#effective_waffle #sleep_encryption #EDR_evasion #Windows_threadpool #ROP #threat_intel