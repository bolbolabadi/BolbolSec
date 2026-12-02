# When the UPS Console Becomes a Domain Controller Backdoor: Abuse of CyberPower PowerPanel Business

![When the UPS Console Becomes a Domain Controller Backdoor: Abuse of CyberPower PowerPanel Business](when-the-ups-console-becomes-a-domain-controller-backdoor-abuse--bb692b.png)

Symantec documented a single intrusion in which an attacker abused the script-execution feature of CyberPower PowerPanel Business (PPB), a UPS management console, to run arbitrary commands as SYSTEM on a Windows domain controller. Scripts uploaded through the PPB web console executed under the signed service ppbed.exe, blending into legitimate power-management telemetry. The operator copied the Active Directory database (ntds.dit) using esentutl and a shadow copy, captured the SYSTEM registry hive, and side-loaded an unknown atl.dll via a binary named upnpcont.exe. The initial access path is unknown, though public advisories reference hard-coded credentials, a default admin password, and a path-traversal upload flaw. No group has been attributed, and no ransomware or bulk exfiltration was observed.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=when-the-ups-console-becomes-a-domain-controller-backdoor-abuse--bb692b)

#CyberPower_PowerPanel_Business #Active_Directory #SYSTEM_privilege_execution #DLL_side_loading #credential_theft #threat_intelligence