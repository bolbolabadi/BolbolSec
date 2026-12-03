# Apache NiFi Process Group Flow Replacement Allows Parameter Provider Attachment Across Authorization Tiers (CVE-2026-107164)

![Apache NiFi Process Group Flow Replacement Allows Parameter Provider Attachment Across Authorization Tiers CVE-2026-1071](apache-nifi-process-group-flow-replacement-allows-parameter-prov-6b8b79.png)

Apache NiFi 1.18.0 through 2.12.0 contain an authorization inconsistency between the direct Parameter Context API and the Process Group flow replacement path. A user with write on a Process Group but only read on a shared Parameter Context can use flow replacement to attach a Parameter Provider and mark the association as synchronized, without ever holding write permission on the context. The operation does not by itself retrieve or apply parameter values, and an additional authorized parameter application step is required before the behavior of components bound to the context changes. Deployments that do not differentiate read and write authorization on Parameter Contexts are not exposed. Apache NiFi 2.13.0 closes the gap by requiring write permission on an existing Parameter Context whenever a flow replacement would attach a Parameter Provider.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=apache-nifi-process-group-flow-replacement-allows-parameter-prov-6b8b79)

#Apache_NiFi #CVE-2026-107164 #Authorization_Bypass #Privilege_Escalation #Data_Engineering_Security #Vulnerability_Management