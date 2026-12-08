# Three Qt and libcurl Defects Surface in the Vulners Feed: SVG Integer Overflow, XBM Buffer Over-Read, and Schannel Cache Mismatch

![Three Qt and libcurl Defects Surface in the Vulners Feed: SVG Integer Overflow, XBM Buffer Over-Read, and Schannel Cache](http://vulners.com/static/img/osv_jlsec.png)

Three vulnerability intelligence entries were published in the Vulners feed on December 1–3, 2026, each describing a distinct defect in widely deployed software: an integer overflow in Qt qtsvg's SVG handler, a buffer over-read in Qt's XBM image parser, and a connection-cache policy mismatch in libcurl's Schannel implementation on Windows. The entries share an important limitation — none of them list CVE identifiers, CVSS scores, fixed releases, or known exploitation indicators, which leaves defenders with raw intelligence rather than actionable patch guidance.

## Affected systems

### JLSEC-2026-2384 — Qt qtsvg integer overflow
- **Product:** Qt qtsvg
- **Vulnerable file:** qsvghandler.cpp
- **Affected versions:** 5.15.1, 6.0.0, 6.0.2, and 6.2
- **Reported impact:** denial of service reachable by a local attacker
- **Notes:** The entry does not describe the arithmetic involved, the data flow that triggers the overflow, or whether merely opening a crafted SVG is sufficient. The exact root cause cannot be reconstructed from the supplied text.

### JLSEC-2026-2383 — Qt XBM buffer over-read
- **Product:** Qt
- **Vulnerable function:** readxbmbody in gui/image/qxbmhandler.cpp
- **Affected version range:** through 5.12.9, and 5.13.x through 5.15.x before 5.15.1
- **Reported impact:** unspecified memory-safety issue arising from parsing XBM image input
- **Notes:** A buffer over-read can expose out-of-bounds memory or trigger a crash, but neither consequence is explicitly confirmed by the entry. Whether the bug is remotely reachable in practice is not stated.

### JLSEC-2026-1654 — libcurl Schannel connection-cache mismatch
- **Product:** libcurl
- **Affected artifacts:** LibCURLjll builds with Schannel on Windows and the Windows CURLjll executable, which uses that library
- **Affected logic:** the connection cache match function does not consider the automatic client certificate option
- **Reported impact:** a cached, already authenticated Schannel connection can be handed to a transfer that was redirected to a different origin, even though the code explicitly switched off the auto client cert option to prevent exactly that
- **Notes:** The entry restricts the affected surface to Windows artifacts. It does not state whether an attacker can steer the redirect target, what the resulting exposure is, or whether a malicious server is required.

## Mitigation

The three Vulners entries do not name fixed releases, official patches, or CVSS scores, so any mitigation is provisional until upstream advisories confirm the details.

**Qt qtsvg (JLSEC-2026-2384):** No fixed version is supplied. Avoid opening untrusted SVG files in applications that bundle affected qtsvg builds, particularly in environments where local users may encounter attacker-supplied SVG content. Treat version 6.2 as the upper bound of confirmed exposure rather than a known-safe release.

**Qt XBM (JLSEC-2026-2383):** The affected range ends before 5.15.1, so moving to 5.15.1 or later is consistent with the stated boundary, even though the entry does not explicitly list 5.15.1 as the fix. Where XBM input is not required, disable that capability, and avoid feeding XBM content from untrusted sources to affected Qt deployments.

**libcurl on Windows (JLSEC-2026-1654):** No fixed version is provided. Review Windows artifacts that use LibCURLjll or the Windows CURLjll executable for redirect paths that could reuse a cached Schannel connection authenticated with a different identity. Where possible, restrict cross-origin redirects or isolate redirected transfers so the cached connection cannot be reused.

None of the three entries include exploit code, public exploitation reports, or telemetry signatures that would support targeted detection rules.


#Qt #libcurl #Schannel #memory_safety #vulnerability_intelligence