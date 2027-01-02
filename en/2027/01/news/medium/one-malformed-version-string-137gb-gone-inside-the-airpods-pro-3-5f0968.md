# One Malformed Version String, 137GB Gone: Inside the AirPods Pro 3 Firmware Retry Loop

![One Malformed Version String, 137GB Gone: Inside the AirPods Pro 3 Firmware Retry Loop](one-malformed-version-string-137gb-gone-inside-the-airpods-pro-3-5f0968.png)

## Executive summary

Apple's release of firmware build **9B47** (version **9.1.47.0**) for **AirPods Pro 3** shipped with a corrupted version tuple in the update metadata for the earbuds themselves — model **A3064** — while the charging case, model **A3122**, carries a correct **9.1.47.0** entry. Because the earbud entry advertises an impossible version number, the earbuds refuse to install the package, and the iOS accessory updater responds by fetching it again. And again.

According to reporting by securityonline.info, the resulting loop inflated storage on one user's device by **137GB** from a file that is ordinarily about **18MB**. There is no CVE, no attacker, and no evidence of data exposure. This is a vendor-side metadata error with a denial-of-storage effect — a useful reminder that availability failures do not require an adversary, only a mismatch between what a client is told and what a device will accept.

## A bad version number on Apple's servers

The distinction between the two catalog entries is the crux of the story. The case file for **A3122** lists version **9.1.47.0** as expected. The earbud file for **A3064** still references build **9B47**, but its numeric fields are nonsense: a major version of **91**, a minor version of **3431000029700000**, and a patch value of **0**.

A post on the Apple Developer Forums attributed to a user named Edwards is cited as the origin of the diagnosis, and the report states that the **A3064** catalog XML on Apple's **MESU** server still served that malformed entry at the time of writing. The figure **3431000029700000** — roughly 3.431 quadrillion — is not a version number in any meaningful sense; it looks like a serialisation or field-mapping error that placed a large integer where a minor revision belonged.

## How 32-bit truncation sparks the download loop

The mechanics that follow are the interesting part. iOS reduces the oversized minor value to a 32-bit integer, converting **3431000029700000** into **4059996064**. System logs therefore record a firmware version of **91.x**, and the device reads the advertised build as **91.4059996064**.

When the update tool checks in, it downloads the roughly **18MB** package and unpacks it into `/private/var/db/accessoryupdater/uarpd/assets/`. The earbuds then compare the advertised version against the firmware actually running and block the install, since no such version exists. The updater, rather than treating the rejection as terminal, schedules another check — and the cycle restarts.

Each check reportedly leaves seven to eight fresh copies of the unpacked payload behind. iOS does clear orphaned accessory assets in the background, but the reclaim rate lags well behind the write rate, so the directory grows monotonically. Storage exhaustion becomes a matter of elapsed time rather than of any single large download.

## Practical impact and the only workaround described

Earbud update files live in the **System Data** category on iOS, which typically occupies somewhere in the **20GB to 30GB** range. A device showing substantially more than that may be carrying concealed copies of the AirPods Pro 3 firmware payload.

The source describes no data loss, memory corruption, code execution, privilege escalation, or exposure of user content. The failure mode is availability: sustained free-space consumption that, at the extreme end, can crowd out ordinary device use. No specific crash or data-loss observations are documented.

The only quick workaround the source describes is unpairing: open Bluetooth settings, select the AirPods Pro 3, and choose **Forget This Device**. That halts the update checks because the accessory is no longer paired — at the cost of not being able to use the earbuds until Apple corrects the catalog entry or ships a fix. The source provides no safe manual cleanup procedure, and deleting files directly from the `uarpd` asset path is not endorsed.

## What is not known

Several material details remain unestablished in the available reporting. The source does not specify which iOS versions exhibit the behaviour, whether every **A3064** unit is affected, whether the charging case path is entirely innocent in practice, or whether a corrected firmware or catalog entry has since been published. No Apple advisory, patch version, or CVE identifier is cited, and the account rests on a single source plus a developer forum thread. Readers should treat the remediation status as open until Apple confirms otherwise.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=one-malformed-version-string-137gb-gone-inside-the-airpods-pro-3-5f0968)

#AirPods_Pro_3 #Apple_firmware #storage_exhaustion #iOS #firmware_update #availability