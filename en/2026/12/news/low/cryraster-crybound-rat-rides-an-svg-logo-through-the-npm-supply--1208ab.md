# CryRaster: CryBound RAT Rides an SVG Logo Through the npm Supply Chain

![CryRaster: CryBound RAT Rides an SVG Logo Through the npm Supply Chain](https://cybersecuritynews.com/wp-content/uploads/2026/12/Malicious-npm-Packages-Hide-CryBound-RAT-in-SVG-File-to-Steal-Passwords-and-Crypto-Wallets.webp)

# CryRaster: CryBound RAT Rides an SVG Logo Through the npm Supply Chain

## Executive Summary

A newly created npm account named `lofy0001` published a three-package kit on 18 December 2026 that smuggles a Windows remote access trojan past scanners by hiding it inside an image file. The operation is tracked by SafeDep as **CryRaster**, and both source reports covering it cite SafeDep's analysis as the technical basis.

The carrier package, `raster-svg`, ships an 86 MB file called `brand.svg`. Its visible 256x256-pixel logo accounts for only 734 bytes; almost the entire remaining volume is a base64-encoded block tucked into the SVG's metadata element, where it has no effect on how the image renders. The companion package, `raster-decode`, holds a hard-coded AES-256-GCM key that decrypts and decompresses that block back into a roughly 64 MB Windows installer.

That installer delivers **CryBound**, a commercially sold trojan. Per SafeDep's code and string review, the implant targets saved credentials in 11 browsers, Discord accounts including TOTP secrets and backup codes, and eight cryptocurrency wallets, and exposes 38 remote commands for screen, webcam and microphone streaming, keystroke logging and PowerShell execution.

Two facts temper the picture. First, neither public package contains install scripts, network calls or process-launching code — installing them does not by itself execute anything, so a match in a dependency tree is evidence of exposure, not of infection. Second, the campaign shows no sign of meaningful distribution: no npm download data, no dependent packages and no public GitHub code referencing the components were found. The number of affected hosts is unknown, and the sources do not claim otherwise.

## Campaign Timeline

| Date | Event |
|---|---|
| 7 December 2026 | Both certificates in the installer's Authenticode chain are created in the same second, indicating a forged chain |
| 18 December 2026 | `raster-svg` and `raster-decode` published; the installer is built roughly 90 minutes before the first upload |
| 18 December 2026 | SafeDep flags the two public packages five minutes after the second appears |
| 18 December 2026 onward | `raster-run` sits in npm staged publishing as a `0.0.0-stage` placeholder |
| 21 December 2026 | Both source reports are published |

One source also places CryBound earlier than this campaign: researcher Carlos Vinicius Garcia Zanonato analysed a Java build in September 2026 that spread as a fake Minecraft mod. According to that reporting, the September sample shares no indicators with CryRaster — only the product name, licence format and design patterns — which makes CryRaster a new delivery chain for an existing product rather than a continuation of the earlier activity.

## The Three-Package Kit

**`raster-svg` — the carrier.** The 86 MB `brand.svg` presents as a small, ordinary logo. The base64 payload lives in the metadata element, a location that image-focused parsers and script-only scanners do not treat as executable content. One source compares the concealment logic to earlier reporting on malware hidden in images via QR codes in a separate npm campaign.

**`raster-decode` — the decoder.** This package carries a hard-coded AES-256-GCM key, decrypts the metadata block, decompresses the result and verifies that what it recovered is a Windows executable. It rebuilds a 64 MB installer reported with a truncated SHA-256 of `2d453e6b…e91b2f`.

**`raster-run` — the launcher.** This package existed only as a `0.0.0-stage` placeholder under npm's staged publishing process, meaning its contents stay private until a maintainer approves the release with two-factor authentication. Because the same account controlled all three packages, the attacker also controlled that approval — the feature gave defenders no protective effect, and the staged launcher's actual behaviour could not be verified during the investigation.

## From Forged Certificate to Loaded Implant

The installer identifies itself as "System Update Utility" and was built with electron-builder as an NSIS package. It carries an Authenticode chain naming "Microsoft Corporation" and "DigiCert Assured ID CA-1", but the chain is forged: both certificates were created in the same second on 7 December 2026, and Windows does not trust the signing chain. A genuine DigiCert timestamp does not confer trust on an untrusted chain. The practical consequence, as reported, is that a tool checking only the displayed signer name would be deceived while real Windows trust validation would reject the file.

Inside the installer is an Electron application with an obfuscated loader that performs environment triage before any network activity:

- It exits if the host has less than 4 GiB of memory.
- It exits if the host name or user name contains any of 13 sandbox-related strings, with "analys", "vmware" and "any.run" given as examples.
- If the checks pass, it contacts `breakingxz[.]lat` to request a key, transmitting the host hash, build and timing data so the operator can refuse service to researchers. Every reply is signed with Ed25519.

The returned key unlocks an encrypted second stage implemented as V8 bytecode and executed through bytenode. That stage binds 36 Windows functions, checks in, and downloads the RAT, which is loaded by one of three methods: injection into Notepad, a fake `advapi32.dll` planted for `mpnotify.exe`, or manual mapping. The final payload, `cry_advanced.dll`, is a C++ implant that forwards all 882 `advapi32` exports so its host process keeps working after loading — a stability measure that reduces the chance of a crash-driven discovery.

## What CryBound Collects and Commands

SafeDep's review of the implant's code and decoded strings describes the following capability set:

- **Browser data:** saved passwords, cookies and autofill data from 11 browsers, including Chrome, Edge, Brave and Firefox.
- **Cryptocurrency:** eight wallets or companion applications, including Bitcoin Core, Electrum, Exodus, Ledger Live and Trezor Suite.
- **Discord:** account credentials, plus TOTP secrets and backup codes — material that survives a password reset.
- **Surveillance and control:** 38 remote commands covering screen, webcam and microphone streaming, keystroke logging, PowerShell execution and clipboard substitution.
- **Payment fraud:** one command renders a fake Brazilian PIX payment screen.

The command server, `artxz[.]lat`, also hosts the CryBound sales site and operator panel, and the sales page lists Telegram as the purchase contact. The same domain reuse is visible on the loader side: the domain used for remote commands also served the product's commercial infrastructure. CryRaster's installer pulled the **Advanced** edition of CryBound, which the sources describe as a trojan sold by subscription.

## Attribution and Confidence

According to SafeDep, the activity is tracked as CryRaster and is attributed to the npm account `lofy0001`, a newly created publisher that one source notes has published nothing else. Neither source names an individual or a tracked threat group behind the campaign beyond that account. The relationship to the earlier September 2026 Java build is limited to shared product branding — same name, licence format and design patterns — and the source reporting explicitly states that no indicators are shared, so the September activity should not be treated as the same operation.

Confidence in the technical description is high because two independent outlets reported the same SafeDep findings with consistent package names, domains, timestamps and capability counts. Confidence in the actors behind it is low: a single disposable registry account and reused commercial infrastructure are not attribution.

## Scale, Exposure and Open Questions

Both sources describe limited distribution. npm showed no download data for the packages, no dependent packages were found, and no public GitHub code was observed using the components. None of that establishes a victim count. Absence of registry telemetry on a freshly created account is a weak negative signal, and consumption through a private mirror or an offline path would not surface in download statistics. The honest position is that the number of affected hosts is unknown.

Several other points remain open:

- No CVE or vulnerability identifier exists for this activity, and none should be expected. The accompanying risk assessment rates it at technical 0/100 and severity informational, which reflects the absence of a scorable software flaw rather than an absence of threat.
- The content and behaviour of `raster-run` were never verified; what the staged launcher would have done on release is unknown.
- SafeDep observed the server deliver the CryBound DLL but did not execute it, so behavioural findings rest on static analysis and decoded strings.
- The installer's SHA-256 is published in truncated form and cannot be used for hash-based blocking as given.
- The indicator list in one source is cut off mid-sentence, so further host indicators may exist in the underlying SafeDep reporting that is not present here.

The image-concealment technique is the durable lesson. A file that scans as a 734-byte logo while carrying 86 MB of encoded installer defeats tooling that classifies by rendered content or searches only for script elements, and it does so without any install-time behaviour that would trip a package-manager hook.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=cryraster-crybound-rat-rides-an-svg-logo-through-the-npm-supply--1208ab)

#npm #CryBound #supply_chain_attack #malware_as_a_service #SVG #infostealer