# EUVD-2026-153690: Spring Tools Live Information Mode Exposes JMX-Based Remote Code Execution

![EUVD-2026-153690: Spring Tools Live Information Mode Exposes JMX-Based Remote Code Execution](http://vulners.com/static/img/euvd.png)

## Executive summary

EUVD-2026-153690 reports that starting a Spring Boot application from Spring Tools with live information mode enabled can expose a Java Management Extensions (JMX) interface that enables remote code execution. The feature is used by the IDE to retrieve live application information, but the advisory indicates that the resulting management surface may be reachable beyond the intended local development boundary.

The affected versions are Spring Tools for Eclipse 5.4.1 and earlier, and Spring Tools for VSCode, Cursor, and Theia 2.4.1 and earlier. The recently introduced extension for Claude Code is explicitly excluded by the advisory.

This issue is conditional: exploitation requires live information mode to be active and an attacker to be able to reach the JMX endpoint. No CVE, CVSS vector, exploit code, or evidence of exploitation in the wild is included in the supplied record. Its real-world severity is therefore assessed as informational based on the available evidence, while the underlying JMX exposure can be consequential when the required conditions are met.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=euvd-2026-153690-spring-tools-live-information-mode-exposes-jmx--6dcb30)

#SpringTools #JMXExposure #RemoteCodeExecution #SoftwareSupplyChain #ApplicationSecurity