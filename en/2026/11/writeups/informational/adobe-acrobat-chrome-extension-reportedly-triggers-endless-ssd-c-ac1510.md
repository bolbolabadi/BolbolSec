# Adobe Acrobat Chrome Extension Reportedly Triggers Endless SSD Cache Writes

![Adobe Acrobat Chrome Extension Reportedly Triggers Endless SSD Cache Writes](adobe-acrobat-chrome-extension-reportedly-triggers-endless-ssd-c-ac1510.png)

## A browser extension behind a continuous write cycle

A Windows 11 user investigating unusually high disk activity while their computer was otherwise idle attributed the behavior to Google Chrome. The browser had reportedly written more than 300GB since the last reboot, equivalent to an average of roughly 100GB per day, even though its main cache directory contained only 3.5GB.

The gap between cumulative writes and retained cache data pointed toward a repeated cache-maintenance cycle rather than normal accumulation. Examination of Chrome's Service Worker `CacheStorage` directory showed files being written, purged, and recreated continuously.

Further investigation associated the cycle with the Adobe Acrobat PDF Chrome extension. Its Service Worker reportedly remained active around the clock, including overnight and when no Chrome windows were open.

## Why the writes matter

Modern SSDs have finite write endurance. Sustained unnecessary writes can consume that allowance without providing useful user activity, potentially shortening drive life and contributing to avoidable energy use. Heavy background storage traffic may also affect system responsiveness.

This case is therefore primarily an availability and resource-consumption issue. The available report does not indicate data corruption, credential theft, unauthorized access, code execution, privilege escalation, or a compromise of Chrome itself.

It is also important not to characterize the incident as exploitation of a disclosed vulnerability. No CVE, affected-version range, patch, or formal Adobe advisory is identified in the supplied material. The behavior reportedly occurred automatically as extension background activity, without evidence that an attacker needed to deliver a separate payload.

## What changed after cleanup

The user removed the Adobe Acrobat PDF extension, unregistered its linked Service Worker, cleared the relevant site data, and restarted Google Chrome. In subsequent testing, idle writes fell from 730MB per five minutes to 135MB. The rate continued decreasing over time.

These observations support cleanup as an effective way to stop the reported loop. They do not establish that Adobe has released a durable fix or that the same behavior affects every installation.

## The unresolved questions

The report does not identify an affected extension version, Chrome version, Windows build, SSD model, or configuration that reliably reproduces the issue. It is also unclear whether the behavior is intentional, defective, or limited to particular environments. Adobe had not published a statement about it at the time of the source report.

Because the extension provides PDF viewing and editing inside the browser, the practical impact may be particularly relevant to organizations and users that depend on Adobe Acrobat for routine document workflows. The significance of the report lies in showing how ordinary background extension activity can impose a substantial and easily overlooked storage workload.


#Adobe_Acrobat #Google_Chrome #Service_Worker #SSD_Wear #Disk_Writes #Browser_Security