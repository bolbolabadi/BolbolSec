# Google Reportedly Finds Backdoor in Linux anacron Package Distributed via Ubuntu and Debian

![Google Reportedly Finds Backdoor in Linux anacron Package Distributed via Ubuntu and Debian](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjVK0zyY9GSDqx0bid0-4NSPt2RghJwRvOMjOyKQDOVYkIV0TxUvc86dydg7N-4ajv0mY07FpYtom6bqPoMBZIJBHWmtka2HTD3Zryk8FkUkYhkI7qI4P_hzhqga-Dbe00-zRa8nRqo9w822VEDTu334nC9v29QrFyfen0s19VVGQ-L6iK-ZMqOPOD8VjBp/s1600/linux-backdoor.jpg)

## What was reported

A report published by The Hacker News, dated 25 December 2026, carries the headline that Google uncovered a Linux backdoor hidden in the `anacron` package as shipped with Ubuntu and Debian. That headline is the entirety of the substantive claim available in the source material reviewed for this article; the captured content consists otherwise of site navigation, webinar promotions and links to unrelated stories.

What the report asserts, at the level of the headline, is a compromise of the distribution channel itself: malicious or unauthorised code reaching users through an official Ubuntu and Debian package rather than through an attacker gaining access to individual hosts. That distinction is the important one. If substantiated, this is a downstream software supply-chain compromise affecting a Linux distribution, not a remotely exploitable flaw in a network-facing service.

No further technical detail is present. The material does not identify the versions of `anacron` involved, the Ubuntu releases or Debian suites affected, the upstream repository state, the mechanism by which code was introduced, or the capability the backdoor provides.

## Affected systems and users

The only products named in the source are `anacron`, Ubuntu, Debian, and Google as the party credited with the discovery. No CVE identifier, no version number of `anacron` (affected or fixed), no package revision or build hash, no Debian security advisory (DSA) number, no Ubuntu Security Notice (USN) number, no commit reference and no publication from Google are cited.

Affected version ranges are therefore undefined in the available intelligence. Any statement naming specific vulnerable or patched builds would be fabricated and should be disregarded until the distributions publish their own advisories or Google releases its research.

`anacron` is a periodic job scheduler used on Linux systems that are not guaranteed to run continuously. It reads job definitions — conventionally `/etc/anacrontab` — tracks execution timestamps and runs daily, weekly and monthly maintenance tasks it believes were missed. Its presence is not universal: minimal server images and containers frequently omit it in favour of `systemd` timers or `cron` alone, while full installations on Debian and Ubuntu commonly include it. Which images, editions or release combinations contained the affected build is not stated in the source.

The practical consequence is that actual exposure cannot be scoped from the available material. The installed base of Ubuntu and Debian spans servers, desktops, CI runners and container base images, so the potential surface is large — but the source provides no basis on which to narrow it.

## Why the package matters technically

Independent of the specific implant, a scheduler is an attractive location for persistence. Code executing under `anacron` inherits root privileges and a recurring execution trigger, giving both elevation and an automatic re-fire mechanism without any attacker interaction after installation. Its normal function is to launch other programs and touch the filesystem, so spawned processes and file activity around it are indistinguishable from routine maintenance without behavioural baselines.

Delivery through the distribution also means the package would have arrived under the project's own repository signing and trust model. On a system that verifies packages against the configured repository, installation would have succeeded without an integrity warning, because the artifact and the metadata describing it would have been consistent. That is characteristic of supply-chain compromise and is what makes this class of report consequential even when the population of affected hosts turns out to be small.

## How it was detected

The source attributes the discovery to Google but does not describe the method. Whether the finding came from threat intelligence, manual code review, automated package analysis or an incident investigation is not stated, and no Google publication, blog post or technical write-up is referenced in the material.

## Response

No response detail is available. The material contains no statement that a patch has shipped, no advisory from Ubuntu or Debian, no withdrawal of an affected package, no notification to users, and no acknowledged timeline between discovery and publication.

## Confirmed versus unconfirmed

The source confirms that The Hacker News published a report on 25 December 2026 crediting Google with the discovery of a backdoor in `anacron` as shipped with Ubuntu and Debian. A headline-level press report is the limit of what is verified here.

The source does not confirm the affected version range, the distribution releases impacted, the implant's capabilities, whether the malicious code was deliberately introduced or the result of a compromised maintainer account, whether the code has been exploited in the wild, who was responsible, or which systems were compromised. Those questions are open, and the distinction between deliberate insertion, an unauthorised upstream change and an access-granting flaw is material — each implies a different response requirement, and the available material does not disambiguate them.

No official statement from Google, Canonical or the Debian Project appears in the source. None should be inferred.

## Assessment

The claim is a lead rather than a finding. It carries a serious class of compromise — a distribution-level backdoor inside a root-privileged scheduler — attached to a plausible discovering party, but the material offers no technical substance that would allow triage or scoping. What follows in the recommendations is general supply-chain hygiene for this category of incident and is explicitly not sourced remediation guidance; the incident's technical parameters are not yet public in the material reviewed.

The appropriate handling is to treat `anacron` as a package of interest, obtain Google's primary research and the corresponding Ubuntu and Debian advisories directly, and scope exposure only once those references exist.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=google-reportedly-finds-backdoor-in-linux-anacron-package-distri-71df12)

#anacron #Ubuntu #Debian #supply_chain_attack #Linux_security #open_source_security