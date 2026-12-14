# Microsoft Azure Storage Outage Disrupts Workloads Across Multiple Regions

![Microsoft Azure Storage Outage Disrupts Workloads Across Multiple Regions](https://cybersecuritynews.com/wp-content/uploads/2026/12/Microsoft-Azure-Services-Outage.webp)

Microsoft identified the issue at approximately 17:30 UTC on December 13, 2026, after a subset of Azure Storage resources became unavailable across regions in the United States, Canada, Latin America, and Europe. The disruption caused customer requests to fail and affected workloads that depended on the affected storage infrastructure.

### Affected systems and users

Azure Storage was the primary failure surface. The public status dashboard reported warnings for Storage Accounts and Virtual Machines in several regions. Azure Container Registry, Azure Cosmos DB, Azure Key Vault, Azure Service Bus, and Azure Web Apps also appeared in the impact matrix, although Web Apps warnings varied by region.

Microsoft said only a subset of its storage infrastructure was affected. A regional warning did not mean that every storage account or workload in that region was unavailable.

Customers could experience failed reads or writes, unavailable applications, and Virtual Machines that could not reach the storage required to operate. The disruption also affected Azure SQL Database, MySQL, and other data platforms, which Microsoft reported as improving as recovery expanded.

### Detection and response

Microsoft identified the incident at approximately 17:30 UTC on December 13 and continued investigating it through its Azure status updates. By the 01:31 UTC update on December 14, the company said approximately 80% of affected Virtual Machines had recovered. That figure applied only to the impacted Virtual Machines; it did not represent the recovery rate for Storage Accounts or prove that every application could successfully access its data.

Microsoft paused deployment activity after observing fewer new server failures. The company then expanded recovery across additional storage stamps, the groups of servers that provide storage capacity. The recovery procedure ran across multiple affected clusters simultaneously, while some stamps still required investigation and hands-on recovery. Microsoft also monitored recovered servers to verify that they remained healthy.

No estimated time for full restoration was included in the 01:31 UTC update.

### Confirmed cause and unconfirmed findings

Microsoft confirmed that the immediate disruption was associated with Host Agent, also known as RDAgent. This software manages the underlying servers that support Azure Storage. On affected servers, the agent either stopped unexpectedly or failed to start. Those servers were then marked unhealthy and could no longer handle storage requests.

Engineers found signs of memory corruption within the agent, which could explain the terminations. Microsoft also observed fewer new server failures after deployment activity was paused, making a recent software or configuration change a possible trigger.

Neither finding established the final root cause. At the time of the update, Microsoft had not confirmed whether memory corruption arose from a code defect, a configuration regression, an environmental condition, or another underlying cause.

### Security assessment and official position

Microsoft's initial investigation found no evidence of a cybersecurity event. The available information therefore points to an operational software and infrastructure failure rather than a confirmed breach, vulnerability exploit, or malicious attack.

The incident differs from the 2024 Azure outage that Microsoft linked to a DDoS attack. The December event was also separate from a Microsoft 365 incident on November 12 and 13 that affected Outlook, Teams, Copilot, and Exchange Online.

Administrators could use Azure Service Health in the Azure portal to review notices for their services and regions. Azure Resource Health provided a more granular view of individual resources, including specific Virtual Machines.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=microsoft-azure-storage-outage-disrupts-workloads-across-multipl-fa456d)

#Microsoft_Azure #Azure_Storage #Cloud_Availability #Software_Defect #Service_Outage