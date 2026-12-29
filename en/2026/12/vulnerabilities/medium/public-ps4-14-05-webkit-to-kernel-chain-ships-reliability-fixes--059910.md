# Public PS4 14.05 WebKit-to-Kernel Chain Ships Reliability Fixes — No CVE, No Vendor Advisory

![Public PS4 14.05 WebKit-to-Kernel Chain Ships Reliability Fixes — No CVE, No Vendor Advisory](public-ps4-14-05-webkit-to-kernel-chain-ships-reliability-fixes--059910.png)

## Executive summary

A working PlayStation 4 exploitation chain for system software **14.05** has been republished as a fork of `mansoor0x/exlpo`, with the original browser-to-kernel work credited to **mansoor0x** and the **GoldHEN 2.4b19.3** payload credited to **SiSTRo**. The release is not a vulnerability disclosure in the conventional sense: it contains no CVE identifier, no CVSS vector, no CWE classification, and no link to a vendor advisory or fixed firmware version. It is exploit tooling plus the author's own changelog.

Two changes distinguish the fork from upstream, and both are informative about how the underlying defects behave:

1. A hardcoded blocking `connect()` to `192.168.0.111:1992`, executed immediately after the `X1408S-PARKS` stage, is repointed to `127.0.0.1:1`. On networks where the original address is silent, the socket call blocks for the full TCP timeout and stalls the chain; against a closed loopback port it returns `ECONNREFUSED` at once. The return value is discarded and the chain proceeds using fd 3.
2. Each of the 35 park workers now issues `sigprocmask` (syscall 340, `SIG_SETMASK=3`, sixteen `0xff` bytes) immediately before its `op=0` ioctl, blocking signal delivery for the duration of a sleep that would otherwise be interruptible.

The remainder of the fork is performance work — batched `mincore()` probing, interleaved marker scans, and a fast-path gadget lookup using known WebKit 14.05 offsets — which the author measures as cutting IFRAME-to-race time from roughly 7.95 s to 2.73 s on a PS4 Fat/Slim at 14.05.

A metadata caveat applies to the syndicated listing itself: the feed title referencing a "Netlify HUD Badge and JavaScript Exploit Worker" does not correspond to the README content, and the publication timestamp (2026-12-28) cannot be reconciled with the material. Both should be treated as unreliable feed artifacts rather than facts about the exploit.

## Affected systems

The only configuration the supplied material confirms is **PS4 system software 14.05**, tested on a base-model console. The README explicitly states that PS4 Pro was not tested. It references a "14.05 chain" and hardcodes WebKit 14.05 offsets on a fast path, which implies version-specific exploitation, but no other firmware revisions are named as vulnerable or as fixed.

No non-PlayStation product is claimed as affected, and no patched firmware version is identified anywhere in the context.

## Technical breakdown

### Entry: the browser

The page is loaded in the console's built-in browser and drives `RW.write8` against kernel addresses, which is the signature of a memory-corruption flaw in the platform's WebKit build that has been turned into arbitrary read/write. That primitive is the prerequisite for everything downstream and is the component the fork treats as inherited, not modified.

### Second defect: the /dev/dce race

The fork documents a concurrency bug with unusual precision. During the DCE race, each park worker submits ioctl `0xC0588212` with `op=0` and can end up sleeping in `msleep("dceffmmi", pri=0x1000, 100)` at `0x51C82A`. If a signal interrupts that sleep (`EINTR`/`ERESTART`) after an `op=1` from a second rig has already unlinked the same object, the error path performs a NULL dereference at `0x50ECE9` — `mov rax, [rax+0x628]` with `rax=0` — which panics the kernel and powers the console down.

The sigprocmask prefix masks exactly this delivery window. The author is candid that it addresses only the most common shutdown cause, that other panic sources remain, and that 8 of 10 attempts succeeded first time in the author's testing. The socket change and the signal masking are stability fixes for exploit authors; neither reduces the exposure of a console that loads the page.

## Exploitability and threat picture

This is shipped, working, self-hostable code rather than a proof-of-concept write-up. The fork bundles `f.ttf`, which 404s on the original GitHub Pages, so the page renders when hosted independently. That lowers the barrier from "develop a chain" to "serve the page and navigate to it."

The vector is user-initiated. Someone must point the console browser at attacker- or enthusiast-controlled HTML. The context contains no evidence of drive-by delivery, watering-hole activity, or mass exploitation, and no report of abuse against third parties. Impact is kernel-level code execution on the device, which is normally used for homebrew but equally enables piracy, cheating, and tampering with the platform trust boundary, with the usual account and service consequences for the owner.

Given a consumer-device target, a mandatory user action, publicly available tooling, and the absence of observed malicious campaigns, the practical severity sits at **medium**. It would rise with evidence of the chain being wrapped into deceptive pages aimed at ordinary users; it would fall if Sony shipped a fix that the context does not describe.

## Detection signals

These are inferences from the published mechanics and are labelled as such. Proxy, DNS, or firewall records showing a console fetching a small HTML document and a font file (`f.ttf`) from non-Sony infrastructure are consistent with the pre-race stage, as is a follow-on outbound attempt toward `192.168.0.111:1992` in unmodified upstream builds. On the device, unexpected shutdowns or panics shortly after browser use correlate with the DCE race — but since the fork leaves other panic causes unfixed, absence of panics proves nothing and their presence is only weak evidence. A `goldhen.bin` file on removable or network-attached storage is a concrete post-exploitation artifact.

## Mitigation

No vendor advisory exists in the supplied material, so no patched firmware version can be named here and none will be invented. What can be said defensibly:

- The exposure requires loading untrusted or self-hosted HTML in the console browser. Environments where that cannot happen are not reachable by this chain as described.
- Shared, kiosk, and child-facing consoles are the highest-friction cases and benefit most from browser restriction and network segmentation that prevents arbitrary web content from being reached at all.
- Firmware updates should be applied as Sony publishes them, with the explicit caveat that the context does not confirm which release, if any, remediates these defects.
- A console deliberately held at 14.05 for homebrew reasons is, by definition, outside the platform trust boundary and should be treated that way for anything account- or payment-related.

The fork's sigprocmask and loopback-connect patterns are reliability engineering for chain authors. They are not mitigations available to anyone defending a console.

## Open questions

No CVE, CVSS score, CWE entry, patch reference, or vendor acknowledgement appears in the context. Claims about which firmware fixes these bugs, whether Sony has responded, or how widely the chain has been used would be speculation and are omitted.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=public-ps4-14-05-webkit-to-kernel-chain-ships-reliability-fixes--059910)

#PlayStation_4 #WebKit #kernel_exploitation #race_condition #console_security #jailbreak