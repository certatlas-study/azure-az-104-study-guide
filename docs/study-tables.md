# Microsoft Azure Administrator (AZ-104) — Study Tables

Standalone comparison tables for the AZ-104 skills measured as of **April 17, 2026**. See the [official Microsoft study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104).

> **Disclaimer:** Unofficial independent study guide prepared by CertAtlas with AI assistance. It contains original educational material and no exam dumps or recalled exam questions, and it does not guarantee a passing result. CertAtlas is not affiliated with, sponsored by, or endorsed by Microsoft Corporation. Microsoft, Azure, Microsoft Entra, and Microsoft Certified are trademarks of Microsoft Corporation.

---

## Domain 1 — Manage Azure identities and governance (20–25%)

### Microsoft Entra ID, Azure RBAC, and governance

Separate directory permissions from permissions on Azure resources. A Microsoft Entra administrator can manage users without automatically having access to every subscription.

| Control | Purpose | Distinction to remember |
| --- | --- | --- |
| Microsoft Entra roles | Manage directory objects such as users and groups | User Administrator manages directory users; it does not grant control over virtual machines |
| Azure RBAC: Owner | Full resource management and access delegation | Can assign roles to others |
| Azure RBAC: Contributor | Manage Azure resources | Cannot grant Azure resource access |
| Azure RBAC: Reader | View resources | Does not grant permission to read blob data; use Storage Blob Data Reader for that |
| User Access Administrator | Manage access to Azure resources | Assigns and removes roles without general resource-management rights |
| Azure Policy | Enforce or audit resource configurations | Deny blocks noncompliant changes; Audit records them; Modify and DeployIfNotExists can correct existing resources through remediation |
| Resource locks | Prevent accidental changes or deletion | CanNotDelete still allows changes; ReadOnly blocks updates and some read operations |
| Cost Management budgets | Alert on actual or forecasted spending | An alert alone does not stop resources or spending |

Azure RBAC, Azure Policy, and locks inherit down the hierarchy: **management group → subscription → resource group → resource**. Assign roles at the narrowest necessary scope, preferably to groups. Dynamic user groups can maintain membership from attributes such as department, and dynamic membership requires Microsoft Entra ID P1 or P2.

Managed identities let workloads authenticate without saved credentials. A **system-assigned** managed identity follows the lifecycle of one resource, while a **user-assigned** managed identity is an independent resource that several workloads can share.


### Microsoft Entra administration

| Task | Approach |
| --- | --- |
| Grant many users the same resource permissions | Use a security group and assign Azure RBAC to the group |
| Maintain group membership automatically | Dynamic User or Dynamic Device membership; device rules apply to security groups |
| Recover an accidentally deleted Entra user | Restore the soft-deleted user within 30 days to retain the original object ID |
| Invite multiple external partners | Use B2B guest invitations, including bulk CSV invitations |
| Assign licenses to users | Set the users' usage location; group-based licensing can automate assignment |
| Delegate directory administration for a department | Assign directory roles within an administrative unit |
| Let synchronized users reset passwords in the cloud | Configure self-service password reset and password writeback |

### Inheriting and tracking resources

- Resource groups are lifecycle containers and can contain resources from multiple regions.
- Moving a resource between resource groups or subscriptions normally keeps its region; moving between regions requires a separate migration process.
- Tags do not automatically flow from a resource group to its resources. Use Azure Policy to require or inherit tags.
- Use Azure Advisor for recommendations on reliability, security, performance, cost, and operational excellence.

## Domain 2 — Implement and manage storage (15–20%)

### Storage redundancy and data protection

| Redundancy | Primary region | Secondary region | Read secondary before failover? |
| --- | --- | --- | --- |
| LRS | Synchronous copies within one datacenter | None | No |
| ZRS | Synchronous copies across availability zones | None | No |
| GRS | LRS | Asynchronous LRS copy in the paired region | No |
| RA-GRS | LRS | Asynchronous LRS copy in the paired region | Yes |
| GZRS | ZRS | Asynchronous LRS copy in the paired region | No |
| RA-GZRS | ZRS | Asynchronous LRS copy in the paired region | Yes |

Redundancy does not replace protection against accidental deletion or overwriting. Enable blob soft delete, container soft delete, or versioning according to the failure you need to recover from. **Object replication** copies block blobs asynchronously between selected storage accounts; it requires versioning on both accounts and change feed on the source.

| Access or data option | When to use it |
| --- | --- |
| Microsoft Entra ID and data-plane roles | Preferred identity-based access for supported storage services |
| User delegation SAS | Time-limited delegated access signed with Microsoft Entra credentials |
| Service SAS | Delegated access to one storage service; associating it with a saved access policy makes revocation easier |
| Account SAS | Delegated access that can span multiple services or service-level operations |
| Azure Blob Storage | Object data; lifecycle rules move blobs among Hot, Cool, Cold, and Archive tiers |
| Azure Files | Shared file system using SMB or NFS; identity-based SMB access combines share-level permissions and file/directory ACLs |
| AzCopy / Azure Storage Explorer | Scripted bulk transfers / interactive graphical management |

Hot, Cool, and Cold are online blob tiers. Archive is offline and must be rehydrated before data can be read. Minimum retention periods are 30 days for Cool, 90 days for Cold, and 180 days for Archive.


### Choosing a data-protection feature

| Problem | Suitable feature |
| --- | --- |
| A blob was accidentally deleted | Blob soft delete |
| An entire blob container was deleted | Container soft delete |
| A blob was overwritten | Blob versioning |
| An Azure file share was deleted | File share soft delete |
| An individual file needs to return to an earlier state | Azure Files share snapshots |
| Old objects should automatically move to less expensive tiers | Blob lifecycle management |
| Data should be copied to another region automatically | Object replication, or geo-redundant storage depending on requirements |

Azure Storage encrypts data at rest by default with Microsoft-managed keys. Customer-managed keys can be kept in Azure Key Vault. If an application no longer needs shared-key access, disable Shared Key authorization after confirming that dependent clients use supported identity-based methods.

| Blob tier | Availability | Minimum retention |
| --- | --- | --- |
| Hot | Online | None |
| Cool | Online | 30 days |
| Cold | Online | 90 days |
| Archive | Offline; rehydration required | 180 days |

## Domain 3 — Deploy and manage Azure compute resources (20–25%)

### Compute and deployment options

| Option | Best fit | Administration point |
| --- | --- | --- |
| Azure Virtual Machines | Workloads needing operating-system control | Use availability sets to spread VMs across fault and update domains; distribute VMs across availability zones to withstand a datacenter failure |
| Virtual Machine Scale Sets | Groups of VMs with manual or automatic scaling | Uniform orchestration creates similar instances; Flexible orchestration allows a more varied set |
| Azure Container Instances | Short-lived tasks and simple containers without managing servers | Configure restart policy, container groups, CPU, and memory |
| Azure Container Apps | Managed microservices, HTTP applications, and event-driven workloads | Supports autoscaling, ingress, revisions, and traffic splitting |
| Azure App Service | Managed web applications and APIs | The App Service plan determines compute resources; scale up changes the plan size or tier, while scale out changes instance count |
| Azure Container Registry | Saving and distributing container images | Pull images with a managed identity and the AcrPull role instead of relying on the registry admin account |

For deployments, **ARM templates** use JSON and **Bicep** provides a more concise syntax that compiles to ARM templates. Run a what-if operation before deploying changes. Incremental mode leaves resources omitted from the template unchanged; complete mode can delete omitted resources within the targeted resource group.

When swapping App Service deployment slots, mark environment-specific settings as **deployment slot settings** so they remain with that slot. For inbound custom domains, use A or CNAME records with the appropriate verification record. App Service regional virtual network integration sends **outbound** traffic into a virtual network; a private endpoint provides private **inbound** access to the app.


### Virtual machine operations

| Requirement | Azure feature or action |
| --- | --- |
| Encrypt temporary disks and disk caches on the host | Encryption at host |
| Stop compute billing for a VM temporarily | Deallocate the VM; stopping only inside the guest OS does not deallocate it |
| Install software on many VMs without signing in | Custom Script Extension or another VM extension |
| Increase a managed disk's size | Expand the managed disk, following its resize requirements, and extend the guest partition and file system |
| Move a VM to another region | Use a regional migration process such as Azure Resource Mover |
| Preview deployment changes | `az deployment group what-if` |
| Convert ARM JSON to Bicep | `az bicep decompile` |
| Compile Bicep to ARM JSON | `az bicep build` |

### App Service names and TLS

| DNS requirement | Record or setting |
| --- | --- |
| Map a root domain to the app's inbound address | A record, plus the asuid TXT verification record |
| Map a subdomain to the default App Service hostname | CNAME record, plus the asuid TXT verification record |
| Redirect unencrypted requests | Enable HTTPS Only |
| Apply the same compute capacity to several web apps | Place compatible apps in the same App Service plan |

## Domain 4 — Implement and manage virtual networking (15–20%)

### Networking and load balancing

| Feature | What it does | Key rule |
| --- | --- | --- |
| Virtual network peering | Connects virtual networks over the Azure backbone | Address spaces cannot overlap; peering is not transitive by itself |
| User-defined routes | Directs subnet traffic to a chosen next hop | Longest prefix match wins first; if forwarding through a virtual appliance, enable IP forwarding |
| Network security groups | Stateful filtering at subnet or network-interface level | Lower priority numbers are evaluated first; inbound traffic meets the subnet NSG first, and outbound traffic meets the NIC NSG first |
| Application security groups | Group virtual machine network interfaces for NSG rules | Useful for writing rules around application tiers instead of individual addresses |
| Azure Bastion | Browser-based RDP and SSH without public IPs on target VMs | Dedicated deployment uses AzureBastionSubnet |
| Service endpoints | Restrict a platform service to selected subnets while retaining its public endpoint | Does not assign a private IP to the service |
| Private endpoints | Place a private IP in a subnet for a specific platform-service resource | Configure private DNS so clients resolve the service to that private IP |

Azure reserves five addresses in each IPv4 subnet. For example, a /28 subnet contains 16 addresses, of which 11 are usable.

| Load-balancing service | Layer and scope | Choose it for |
| --- | --- | --- |
| Azure Load Balancer | Layer 4, TCP/UDP; regional, public or internal | Non-HTTP workloads and transport-level traffic distribution |
| Azure Application Gateway | Layer 7, HTTP/HTTPS; regional | Host- or path-based web routing and optional web application firewall |
| Azure Front Door | Layer 7, HTTP/HTTPS; global | Global web entry point, edge acceleration, and regional failover |
| Azure Traffic Manager | DNS-based traffic routing; global | Routing clients among endpoints using DNS |

For a Standard Load Balancer, check the frontend, backend pool, load-balancing rule, health probe, and NSG rules together. Permit health probes through the **AzureLoadBalancer** service tag. Use Network Watcher **IP flow verify** to test filtering and **Next hop** to inspect routing.


### Network troubleshooting sequence

| Symptom | First diagnostic |
| --- | --- |
| Traffic to a VM is unexpectedly denied | Effective security rules or Network Watcher IP flow verify |
| Traffic takes an unexpected path | Effective routes or Network Watcher Next hop |
| Private service name resolves to a public address | Private DNS zone records, virtual network links, and custom DNS forwarding |
| Spoke networks cannot communicate through a hub | Routing through a hub appliance, plus the necessary peerings |
| Spoke needs to use the hub's VPN gateway | Gateway transit on the hub peering and remote gateways on the spoke peering |
| Private subnet needs predictable outbound public IPs | Azure NAT Gateway |

The usable IPv4 address count for a subnet is **2^(32 − prefix length) − 5**. Azure links private DNS zones to virtual networks; custom DNS servers must forward queries to Azure-provided DNS or Azure DNS Private Resolver to resolve those private records.

## Domain 5 — Monitor and maintain Azure resources (10–15%)

### Monitoring, backup, and disaster recovery

| Service or feature | Use |
| --- | --- |
| Azure Monitor metrics | Near-real-time numerical measurements, such as CPU percentage |
| Log Analytics and diagnostic settings | Collect resource logs and activity data; query with Kusto Query Language (KQL) |
| Azure Monitor Agent and data collection rules | Collect guest operating-system logs and performance data |
| Alerts and action groups | Define alert conditions separately from notifications and automated responses |
| Alert processing rules | Add action groups or suppress notifications, for example during planned maintenance |
| Network Watcher Connection Monitor | Continuously measure connectivity and latency between endpoints |
| Azure Backup | Recover from accidental deletion, corruption, or data loss using retained recovery points |
| Azure Site Recovery | Replicate workloads and orchestrate failover for disaster recovery |

| Vault or recovery option | Typical workloads |
| --- | --- |
| Recovery Services vault | Azure Backup for Azure VMs, Azure Files, and SQL Server or SAP HANA in VMs; also used by Azure Site Recovery |
| Backup vault | Azure Backup for Azure Blobs, Azure Disks, several managed databases, and other supported newer workloads |
| Azure Site Recovery | Continuous replication and coordinated failover between a primary environment and a recovery environment |

Create a backup vault in the same region as the Azure resources it protects. For Azure-to-Azure disaster recovery, the Azure Site Recovery vault is typically placed in the target region. Use a **test failover** in an isolated network to verify a recovery plan without interrupting production.

A short KQL example finds failed subscription operations from the past day:

```kusto
AzureActivity
| where TimeGenerated > ago(1d)
| where ActivityStatusValue == "Failed"
| project TimeGenerated, Caller, OperationNameValue, ResourceGroup
| sort by TimeGenerated desc
```


### Monitoring tools at a glance

| Requirement | Tool |
| --- | --- |
| Determine who changed an Azure resource | Azure Activity Log |
| Review guest OS memory usage | Azure Monitor Agent and a data collection rule |
| See VM performance and dependencies | VM Insights |
| Review storage availability and latency across accounts | Storage Insights |
| See network topology and health | Network Insights |
| Capture packets on a VM | Network Watcher packet capture |
| Centralize backup health and reporting | Azure Backup reporting and resilience views, such as Backup Center |

| Recovery concept | Meaning |
| --- | --- |
| Recovery point objective (RPO) | Maximum acceptable amount of data loss measured in time |
| Recovery time objective (RTO) | Target time for restoring a service after disruption |
| Backup policy | Schedule and retention settings for backups |
| Backup soft delete | Retains deleted backup data for a recovery period |
| Recovery plan | Defines the order and steps for failing over a group of workloads |

---

[Back to the study guide](../README.md)
