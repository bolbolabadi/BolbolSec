# Adobe Acrobat Chrome Extension Reportedly Triggers Endless SSD Cache Writes

![Adobe Acrobat Chrome Extension Reportedly Triggers Endless SSD Cache Writes](adobe-acrobat-chrome-extension-reportedly-triggers-endless-ssd-c-ac1510.png)

A Windows 11 user reported that Google Chrome had written more than 300GB while idle, with the behavior traced to an Adobe Acrobat PDF extension whose Service Worker repeatedly populated and purged CacheStorage. Removing the extension, unregistering its Service Worker, clearing related data, and restarting Chrome reduced the observed write rate from 730MB per five minutes to 135MB. The report concerns excessive resource consumption and SSD wear rather than a disclosed vulnerability, and its prevalence across installations remains unknown.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=adobe-acrobat-chrome-extension-reportedly-triggers-endless-ssd-c-ac1510)

#Adobe_Acrobat #Google_Chrome #Service_Worker #SSD_Wear #Disk_Writes #Browser_Security