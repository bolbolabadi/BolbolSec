# License-Bypass Patcher for a Shell-Packaged Mobile Game Launcher: A Case Study in Client-Side Authorization Failure

![License-Bypass Patcher for a Shell-Packaged Mobile Game Launcher: A Case Study in Client-Side Authorization Failure](license-bypass-patcher-for-a-shell-packaged-mobile-game-launcher-60a65e.png)

## What this artifact actually is

A README surfaced through Sploitus (record ID `CA794877-3E7E-558C-AD1B-D347E6227644`) documents a small MIT-licensed repository whose purpose is to statically remove the license-key enforcement — referred to in the README as a card-key ("kami") check — from a third-party Android utility distributed as a single self-extracting shell script named `白小茂荒野-2.6.sh` (a Chinese-language product name, version 2.6). The bundled aarch64 ELF payload is called `bjm_purec`.

Three framing points matter before any technical detail:

1. **It is not a vulnerability disclosure.** There is no CVE, no vendor advisory, no coordinated fix, and the accompanying risk assessment records "no vulnerability records linked — nothing to score." The tier is informational.
2. **It is not a defensive security tool.** It is a licensing-circumvention artifact. It belongs in a Tools discussion only as a worked example of how client-side entitlement enforcement fails.
3. **This article does not reproduce the patch.** The source publishes exact virtual addresses, file offsets, machine code and a rebuild script. Reproducing that would be a circumvention recipe, not analysis, so the mechanics are described at the architectural level only.

## How the targeted launcher is built

The structure described in the source is a common pattern for cheaply packaged Android tooling:

- The `.sh` file is a self-extracting launcher. From roughly line 349 it carries a base64-encoded aarch64 ELF main program.
- On execution the script decodes the ELF, compares its SHA-256 against a value baked into the same script (shown truncated in the source as `e5b4e6…bfcc`), and only then runs it.
- Invoked with `--terminal-auth`, the ELF enters a pre-launch key check: it prompts for a card key, spawns a background thread that posts a signed request (`id=…&kami=…&markcode=…&t=…&sign=…`) to a remote licensing server, validates the signed response and its expiry, and writes the outcome into a local authorization structure named `AuthInfo`.
- Everything downstream — the terminal verification loop and a per-frame floating-overlay path — reads that structure through a single accessor function at virtual address `0x53191c(ctx, out)`. The README documents the layout as `+0x00` state (1 = licensed), flag words at `+0x08` and `+0x0c` (valid only when `[+8]!=0` and `[+0xc]==0`), and a permanent/never-expires flag at `+0x10`.

That single-accessor design is the whole story. Every authorization decision in the process funnels through one function, and that function re-reads a struct that is only ever populated once, at startup.

## The two design anti-patterns the bypass exploits

**Anti-pattern 1: a cached local decision becomes the final authority.** Because the overlay and feature paths never re-contact the licensing server, the cached `AuthInfo` snapshot is treated as ground truth for the entire session. Any means of making the accessor report "licensed and permanent" therefore grants everything, on every path, with no server involvement. The patch in the source does exactly this — it replaces the accessor body (at virtual `0x53191c`, file offset `0x52D91C`) with a 40-byte stub that writes an authorized, non-expiring state into the caller's buffer and returns. A second site (`0x539824`, offset `0x535824`) neutralises the branch that rejects an empty key input, so the prompt can be satisfied with a bare Enter.

**Anti-pattern 2: integrity verification living inside the modifiable artifact.** The embedded SHA-256 defends the payload against corruption, but the expected hash is stored in the very file an attacker rewrites. The repository's build script simply recomputes and rewrites it after patching, so the tampered launcher passes its own self-check cleanly. The README states this hash refresh explicitly. The rebuild toolchain is deliberately modest — `sh`, `base64`, `xxd`, `dd`, `sha256sum` — plus the original script; the assembly source can be assembled with NDK clang according to the source.

The `diagnose` subcommand of the repacked launcher reportedly returns a passing platform-probe result, which reflects exactly this: unpacking and hash verification succeed because the hash was updated to match.

## Documented results versus verified results

The author's notes claim three reproductions: piping an empty input into the patched ELF under `--terminal-auth` produces a startup-verification success message (in Chinese in the source) with exit code 0; arbitrary key values produce the same; and the unpatched binary instead reports that the key does not exist.

What the source explicitly does **not** cover is more important. The README states that the full runtime chain — the actual overlay and the tool's features — was not exercised, because the underlying game (identified in the notes as 荒野行动, *Knives Out*) was not installed on the test device. The end-to-end functional claim is therefore unsubstantiated by the artifact's own documentation, and no independent reproduction is cited. Treat the "it works" framing as an author assertion about the startup gate, not about the product as a whole.

The addresses and the embedded hash are specific to this build of version 2.6. The source names no publisher, distributor, package identity or signing certificate, and makes no claim that other versions share the same layout. Any recompilation would move the offsets.

## Supply-chain and operational risk

This is a local, post-delivery bypass, not a remote attack surface. The documented execution pattern is a root shell invoking a script that resides on shared external storage — the run instruction in the source uses `su -c 'sh …'` against a path under `/storage/emulated/0/111/`. Whatever one thinks of the licensing question, that is a poor execution posture: privileged scripts read from a world-writable location, from a file that arrived via an exploit aggregator and may have been repacked by anyone in the chain.

The source contains no indication of a secondary payload, exfiltration or other malicious behaviour — and equally no evidence of safety. Cracked or reposted builds of mobile game tooling are a well-known malware delivery vector, and this artifact provides no signature, no reproducible build, and no provenance beyond an aggregator listing.

## How this compares to hardened licensing designs

The source material frames the weaknesses; the corresponding hardening is standard practice in commercial mobile licensing and is worth stating as the contrast case:

| Weakness observed | Conventional hardened approach |
|---|---|
| Authorization cached once at launch, trusted for the session | Server-side re-validation at meaningful checkpoints — session start, feature invocation, periodic heartbeat |
| Integrity hash stored beside the payload it protects | Signature over the payload verified with a key the client does not hold |
| Any device state accepted | Hardware-backed keystore and platform attestation binding the decision to an unmodified app/device state |
| Single accessor, single point of falsification | Control-flow integrity, accessor obfuscation, and redundant checksums over critical code regions so a small overwrite cannot flip global state |
| Empty-input short-circuit doubling as a security guard | UI-level validation only; the security-relevant branch stays server-anchored |
| Valuable features gated purely client-side | Server-side feature gating so a lying client obtains nothing |

Beyond licensing, the artifact is a useful detection case for defenders: privileged execution of shell scripts from external storage, and repacked launchers whose embedded payload hash does not match a known-good baseline, are both tractable signals. The specific filenames to key on are `白小茂荒野-2.6-破解.sh` (the cracked variant), the original `白小茂荒野-2.6.sh`, and the ELF payload `bjm_purec`.

## Bottom line for a security audience

The mechanics here are high-confidence because the source publishes exact addresses and expected output strings. The real-world effect is lower-confidence because the end-to-end path was never run. The durable takeaway is design-level: caching an entitlement decision in a local struct and treating it as the final authority, while anchoring integrity verification inside the artifact an attacker controls, converts an hour of hex editing into a complete, offline, redistributable bypass — and a self-verifying one at that.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=license-bypass-patcher-for-a-shell-packaged-mobile-game-launcher-60a65e)

#licensing_bypass #mobile_security #client_side_authorization #software_integrity #reverse_engineering #android_security