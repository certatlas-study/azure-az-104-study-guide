# Microsoft Azure Administrator (AZ-104) — 4-Week Study Roadmap

This plan assumes **60–90 minutes per day**. Identity and compute receive substantial time because each is weighted 20–25%. Start each day with a short review of previous mistakes, and use a separate resource group for labs so you can remove unused resources.

Read the [official AZ-104 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104) before Day 1.

## Week 1: Manage Azure identities and governance (20–25%)

| Day | Daily milestone |
| --- | --- |
| 1 | Map the five exam domains. Create and update Microsoft Entra users, and examine their properties. |
| 2 | Create security and Microsoft 365 groups; compare assigned and dynamic membership. |
| 3 | Review licensing, invite an external user, and configure self-service password reset. |
| 4 | Compare Microsoft Entra roles with Azure RBAC. Assign Owner, Contributor, and Reader at different scopes. |
| 5 | Assign roles to groups and managed identities; use Check access to inspect effective permissions. |
| 6 | Apply Azure Policy, tags, and resource locks; create a budget alert. |
| 7 | **Weekly checkpoint:** Explain inherited permissions and policy effects without notes, then revisit missed topics. |

Microsoft Learn: [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/identity/) · [Azure built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles) · [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview) · [Management groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)

## Week 2: Implement and manage storage (15–20%)

| Day | Daily milestone |
| --- | --- |
| 8 | Create a storage account and compare LRS, ZRS, GRS, and GZRS redundancy. |
| 9 | Grant identity-based blob access; compare shared keys and the three SAS types. |
| 10 | Configure storage firewall rules and test allowed and denied connections. |
| 11 | Create an Azure file share and configure identity-based access. |
| 12 | Compare blob access tiers and create a lifecycle management rule. |
| 13 | Test soft delete and versioning; transfer data with Storage Explorer and AzCopy; review encryption options. |
| 14 | **Weekly checkpoint:** Choose redundancy, access controls, and recovery settings for three different data scenarios. |

Microsoft Learn: [Azure Storage documentation](https://learn.microsoft.com/en-us/azure/storage/) · [Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) · [Shared access signatures](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview) · [Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction)

## Week 3: Deploy and manage Azure compute resources (20–25%) and begin networking

| Day | Daily milestone |
| --- | --- |
| 15 | Export an ARM template, convert it to Bicep, run what-if, and deploy a resource. |
| 16 | Create VMs across availability zones; compare availability sets, managed disks, and encryption. |
| 17 | Resize a VM, manage its disks, and review moves and Virtual Machine Scale Sets. |
| 18 | Push an image to Azure Container Registry and run it in Azure Container Instances. |
| 19 | Deploy Azure Container Apps and observe ingress, revisions, and scaling. |
| 20 | Create an App Service app, swap deployment slots, and review TLS and custom domain settings. |
| 21 | **Weekly checkpoint and networking start:** Review compute choices, create two virtual networks, and calculate usable subnet addresses. |

Microsoft Learn: [Deploy and manage Azure compute resources](https://learn.microsoft.com/en-us/training/paths/az-104-manage-compute-resources/) · [Bicep documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) · [Virtual machines](https://learn.microsoft.com/en-us/azure/virtual-machines/overview) · [Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/overview) · [App Service](https://learn.microsoft.com/en-us/azure/app-service/overview)

## Week 4: Virtual networking (15–20%), monitoring and maintenance (10–15%), and final review

| Day | Daily milestone |
| --- | --- |
| 22 | Configure virtual network peering and user-defined routes; inspect effective routes. |
| 23 | Test NSGs and application security groups; compare Bastion, service endpoints, and private endpoints. |
| 24 | Configure Azure DNS and a Standard Load Balancer; troubleshoot a failed health probe. |
| 25 | Configure Azure Monitor diagnostics, collect guest logs, run KQL queries, and create alerts and alert processing rules. |
| 26 | Back up and restore a VM or file; review both backup vault types and Azure Site Recovery test failover. |
| 27 | Complete a timed 100-minute review using original practice questions or official practice resources. Practice locating details in Microsoft Learn. |
| 28 | **Final checkpoint:** Work through every item on the objectives checklist, revisit weak areas, review the exam experience, and remove lab resources. |

Microsoft Learn: [Configure and manage virtual networks](https://learn.microsoft.com/en-us/training/paths/az-104-manage-virtual-networks/) · [Network security groups](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview) · [Azure Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview) · [Monitor and back up Azure resources](https://learn.microsoft.com/en-us/training/paths/az-104-monitor-backup-resources/) · [Azure Site Recovery](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview) · [Exam duration and exam experience](https://learn.microsoft.com/en-us/credentials/support/exam-duration-exam-experience)

---

[Back to the study guide](../README.md) · [Study tables](study-tables.md) · [Sample cards](sample-cards.md)
