# psqlODBC Diagnostic Logging weaknesses: local hard-link, FIFO, and home-path risks (CVE-2026-138404, CVE-2026-136513)

![psqlODBC Diagnostic Logging weaknesses: local hard-link, FIFO, and home-path risks CVE-2026-138404, CVE-2026-136513](psqlodbc-diagnostic-logging-weaknesses-local-hard-link-fifo-and--d89975.png)

Two CVE records describe how psqlODBC handles diagnostic log files when Debug or CommLog are enabled. On Unix-like systems, a hard link or a FIFO placed at the predictable log path can cause the driver to write into a victim-owned file or block in open(). On Windows, log files created in C:\ by a service or elevated process can inherit directory permissions readable or modifiable by other local users. A second issue rewrites a fallback home-directory path with an unexpanded tilde, resolved relative to the process working directory. Both issues are local, require logging to be active, and affect listed versions up to psqlODBC 18.00.0007.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=psqlodbc-diagnostic-logging-weaknesses-local-hard-link-fifo-and--d89975)

#psqlODBC #PostgreSQL #ODBC #LocalPrivilegeEscalation #InsecureFileHandling #VulnerabilityDisclosure