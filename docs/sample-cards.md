# Microsoft Azure Administrator (AZ-104) — Sample Self-Quiz Flashcards

20 original self-quiz flashcards (4 per official exam domain) from the free 90-card CertAtlas AZ-104 sample deck. Select **Show answer** to reveal each explanation and comparison.

> **Disclaimer:** Unofficial independent study aid created with AI assistance. Not affiliated with, sponsored by, or endorsed by Microsoft Corporation. Microsoft, Azure, and Microsoft Entra are trademarks of Microsoft Corporation. Zero exam dumps or recalled exam questions.

---

## Domain 1: Manage Azure identities and governance (20–25%)

### 1.1 — AZ104-D1-003 (Objective 1.1)

**Q:** When a user is deleted in Microsoft Entra ID, the account remains in a soft-deleted state for [____] before permanent deletion.

<details>
<summary>Show answer</summary>

**Answer:** 30 days. During the 30-day soft-delete window, you can restore the user with their original object ID, group memberships, and role assignments.

- **Why it matters:** Restoring a soft-deleted user preserves their immutable Object ID, whereas recreating the user creates a brand-new Object ID that loses all prior RBAC assignments.
- **Watch out / Compare:** Soft-deleted users can also be permanently purged immediately via portal, PowerShell, or Microsoft Graph if needed.

</details>

### 1.2 — AZ104-D1-009 (Objective 1.2)

**Q:** List the four Azure RBAC scope levels from broadest to narrowest.

<details>
<summary>Show answer</summary>

**Answer:** **Management Group → Subscription → Resource Group → Resource**. Role assignments are inherited downward from parent scopes to child scopes.

- **Why it matters:** Azure RBAC is additive—you cannot use a lower-scope role assignment to subtract permissions granted at a higher scope.
- **Watch out / Compare:** To block inherited RBAC permissions, you need a Deny assignment (used by Azure Blueprints/Deployment Stacks) or Azure Policy—not another RBAC role.

</details>

### 1.3 — AZ104-D1-013 (Objective 1.2)

**Q:** A user belongs to Group A (assigned Reader on Subscription 1) and Group B (assigned Virtual Machine Contributor on RG-Prod inside Subscription 1). What are the user's effective permissions on a VM in RG-Prod?

<details>
<summary>Show answer</summary>

**Answer:** The user has **Virtual Machine Contributor** permissions on VMs in RG-Prod (plus Reader on everything else in Subscription 1), because Azure RBAC permissions are **additive** (union of all assignments).

- **Why it matters:** Virtual Machine Contributor allows managing VMs (start, stop, resize, disks) but does not grant access to the virtual network or storage account connected to the VM unless separately assigned.
- **Watch out / Compare:** Always check the Access Control (IAM) → 'Check access' blade to verify effective permissions for a principal.

</details>

### 1.4 — AZ104-D1-017 (Objective 1.3)

**Q:** Your organization requires every new resource to carry a 'CostCenter' tag, and wants existing non-compliant resources to inherit the tag from their parent resource group automatically. How should you implement this?

<details>
<summary>Show answer</summary>

**Answer:** Assign an **Azure Policy** using the **Modify** effect (e.g., built-in 'Inherit a tag from the resource group if missing') plus a **Remediation task** backed by a managed identity to fix existing resources.

- **Why it matters:** Tags are **not** inherited automatically from resource groups to resources unless enforced by Azure Policy.
- **Watch out / Compare:** Deny prevents new non-compliant deployments; Modify / DeployIfNotExists + Remediation task fixes existing non-compliant resources.

</details>

## Domain 2: Implement and manage storage (15–20%)

### 2.1 — AZ104-D2-002 (Objective 2.1)

**Q:** You issued a Service SAS token valid for 30 days to an external partner for a Blob container, and now need to revoke it immediately without rotating the storage account keys. How could this have been prevented, and what is your only option if no policy was used?

<details>
<summary>Show answer</summary>

**Answer:** To revoke individual Service SAS tokens cleanly, associate them with a **Stored Access Policy** (max 5 per container/share) and modify or delete the policy. If issued as an ad-hoc SAS without a policy, you must **rotate the storage account key** that signed it (or delete the container).

- **Why it matters:** Stored Access Policies control start time, expiry time, and permissions server-side for Service SAS tokens.
- **Watch out / Compare:** A User Delegation SAS can be revoked without key rotation by revoking the user delegation key.

</details>

### 2.2 — AZ104-D2-008 (Objective 2.2)

**Q:** Azure Storage [blank 1] asynchronously copies block blobs between two storage accounts in any regions, and requires [blank 2] on both accounts plus [blank 3] on the source account.

<details>
<summary>Show answer</summary>

**Answer:** (1) Object Replication; (2) blob versioning; (3) change feed. Unlike GRS (which only replicates to Microsoft's fixed paired region), Object Replication lets you pick any destination region and filter by container or blob prefix.

- **Why it matters:** Object Replication does not support blob snapshots; only base blobs and their versions are replicated.
- **Watch out / Compare:** Both source and destination storage accounts must be Standard General-purpose v2 (GPv2) or Premium BlockBlobStorage.

</details>

### 2.3 — AZ104-D2-014 (Objective 2.3)

**Q:** Compliance requires that log blobs in a GPv2 storage account move from Hot to Cool after 30 days since last modification, to Archive after 180 days, and be deleted after 365 days. What feature automates this?

<details>
<summary>Show answer</summary>

**Answer:** **Blob Lifecycle Management** (JSON rule-based policy on the storage account supporting prefix filters and age-based tiering/deletion).

- **Why it matters:** Lifecycle management runs once per day in the background and automatically optimizes storage costs without custom scripts.
- **Watch out / Compare:** Rules can apply to base blobs, blob versions, and blob snapshots, and can match on last modified time or last access time (if access tracking is enabled).

</details>

### 2.4 — AZ104-D2-016 (Objective 2.3)

**Q:** What protocols does Azure Files support, and which port must be open for SMB access over the internet?

<details>
<summary>Show answer</summary>

**Answer:** Azure Files supports **SMB** (Standard and Premium file shares) and **NFS v4.1** (Premium FileStorage shares only). SMB requires outbound **TCP port 445**.

- **Why it matters:** Many corporate firewalls and ISPs block outbound TCP 445; in that case, use a **Private Endpoint** over VPN/ExpressRoute or **Azure File Sync** (which uses HTTPS port 443).
- **Watch out / Compare:** NFS file shares require private network access (Private Endpoint or Service Endpoint) and do not support public internet mounting.

</details>

## Domain 3: Deploy and manage Azure compute resources (20–25%)

### 3.1 — AZ104-D3-002 (Objective 3.1)

**Q:** To convert an existing ARM JSON template into a Bicep file using Azure CLI, run [blank 1]; to compile Bicep back to ARM JSON, run [blank 2].

<details>
<summary>Show answer</summary>

**Answer:** (1) az bicep decompile --file template.json; (2) az bicep build --file main.bicep. Bicep is a domain-specific language (DSL) that transpiles transparently to ARM JSON templates, with cleaner syntax, automatic dependency inference, and type validation.

- **Why it matters:** You can deploy a `.bicep` file directly with `az deployment group create --template-file main.bicep` without manually building JSON first.
- **Watch out / Compare:** Decompiling is a best-effort conversion—always review generated Bicep files for warnings or hardcoded values.

</details>

### 3.2 — AZ104-D3-006 (Objective 3.2)

**Q:** You need to resize an existing Azure VM from Standard_D2s_v5 to Standard_E4s_v5, and also expand its OS managed disk from 128 GB to 256 GB. Which operation requires stopping/deallocating the VM?

<details>
<summary>Show answer</summary>

**Answer:** **Resizing the VM** restarts it (and requires **deallocating** if the new size is unavailable on the current hardware cluster). **Expanding a managed disk** requires deallocating the VM (except for certain live-resize-supported data disks without host caching); afterward, you must also extend the partition/filesystem inside the guest OS.

- **Why it matters:** Remember: **Stopped (Deallocated)** stops compute billing and releases dynamic public IPs, whereas **Stopped** (from inside the OS) keeps compute billing active.
- **Watch out / Compare:** Shrinking an Azure managed disk is not supported—you can only increase disk size.

</details>

### 3.3 — AZ104-D3-016 (Objective 3.3)

**Q:** In Azure Container Instances (ACI), containers within the same [blank 1] share a lifecycle, local network (communicating over [blank 2]), and mounted storage volumes such as [blank 3].

<details>
<summary>Show answer</summary>

**Answer:** (1) container group; (2) localhost; (3) Azure Files. Container groups are analogous to Kubernetes pods and are commonly used for the sidecar pattern (e.g., an app container plus a log-shipping container).

- **Why it matters:** Because ACI storage is ephemeral by default, mounting an Azure Files share is the standard way to persist state across container restarts.
- **Watch out / Compare:** Multi-container groups currently support Linux containers; Windows containers are limited to single-container groups.

</details>

### 3.4 — AZ104-D3-019 (Objective 3.4)

**Q:** To map a custom root (apex) domain like `contoso.com` to an Azure App Service, create an [blank 1] (plus a [blank 2] record with `asuid` for domain verification); to map a subdomain like `www.contoso.com`, create a [blank 3] record.

<details>
<summary>Show answer</summary>

**Answer:** (1) A record; (2) TXT; (3) CNAME. Azure App Service also offers free **App Service Managed Certificates** for standard subdomains (and apex domains) with automatic renewal.

- **Why it matters:** A records point to the App Service inbound IP address, whereas CNAME records point to `<appname>.azurewebsites.net`.
- **Watch out / Compare:** Enable **HTTPS Only** and set **Minimum TLS Version** to 1.2 (or 1.3) under TLS/SSL settings to enforce encrypted traffic.

</details>

## Domain 4: Implement and manage virtual networking (15–20%)

### 4.1 — AZ104-D4-002 (Objective 4.1)

**Q:** What are the key rules of Azure Virtual Network (VNet) Peering?

<details>
<summary>Show answer</summary>

**Answer:** 1) Address spaces must **not overlap**. 2) Peering is **non-transitive** (if A peers with B and B peers with C, A cannot reach C unless routed through a hub NVA/Azure Firewall or VPN Gateway with Gateway Transit). 3) Traffic stays on the private Microsoft backbone. 4) Works within the same region or across regions (Global VNet Peering).

- **Why it matters:** Peering must be configured in **both directions** (A→B and B→A) for peering status to become Connected.
- **Watch out / Compare:** To share a hub's VPN/ExpressRoute Gateway with spoke VNets, enable **Allow gateway transit** on the hub peering and **Use remote gateway** on the spoke peering.

</details>

### 4.2 — AZ104-D4-004 (Objective 4.1)

**Q:** Compare Standard vs Basic Public IP Address SKUs in Azure.

<details>
<summary>Show answer</summary>

**Answer:** **Standard SKU** (required for modern deployments; Basic SKU was retired September 30, 2025): **Static** allocation only, **secure by default** (inbound traffic blocked unless explicitly allowed by an NSG), supports **Zone-Redundant** or zonal deployment, and works with Standard Load Balancer and NAT Gateway.

- **Why it matters:** Always choose Standard SKU Public IPs—they are closed to inbound traffic by default until an NSG rule opens the port.
- **Watch out / Compare:** A Standard Load Balancer cannot use a Basic Public IP, and VMs behind a Standard Load Balancer must also use Standard Public IPs (or none).

</details>

### 4.3 — AZ104-D4-007 (Objective 4.2)

**Q:** How does Azure evaluate Network Security Group (NSG) rules when NSGs are attached to both a subnet and a VM's NIC?

<details>
<summary>Show answer</summary>

**Answer:** NSG rules are evaluated by **priority number (lowest number first, 100–4096)** and are stateful. For **inbound** traffic, the **Subnet NSG** is evaluated first, then the **NIC NSG** (both must allow). For **outbound** traffic, the **NIC NSG** is evaluated first, then the **Subnet NSG** (both must allow).

- **Why it matters:** A deny rule at either the subnet or NIC level blocks the traffic even if the other NSG allows it.
- **Watch out / Compare:** Use **Effective security rules** on a VM's NIC (or Network Watcher IP Flow Verify) to see the exact winning rule.

</details>

### 4.4 — AZ104-D4-013 (Objective 4.3)

**Q:** Compare Azure Public DNS Zones vs Azure Private DNS Zones, including auto-registration.

<details>
<summary>Show answer</summary>

**Answer:** **Public DNS Zone**: hosts internet-facing DNS records (you delegate your domain registrar's NS records to Azure DNS name servers). **Private DNS Zone**: provides internal name resolution for VNets linked via **Virtual Network Links**, with optional **Auto-registration** to automatically create A/PTR records for VMs in linked VNets.

- **Why it matters:** A VNet can link to multiple Private DNS Zones for resolution, but only **one** Private DNS Zone can have Auto-registration enabled per VNet.
- **Watch out / Compare:** Azure DNS does not act as a domain registrar—you purchase domains elsewhere (or via App Service Domains) and delegate NS records to Azure DNS.

</details>

## Domain 5: Monitor and maintain Azure resources (10–15%)

### 5.1 — AZ104-D5-001 (Objective 5.1)

**Q:** Compare Azure Monitor Metrics vs Azure Monitor Logs (Log Analytics).

<details>
<summary>Show answer</summary>

**Answer:** **Metrics**: lightweight numerical time-series values stored in a time-series database (retained **93 days** by default), near real-time, ideal for fast alerting and dashboards. **Logs**: rich structured event/telemetry records stored in a **Log Analytics workspace** (retained 30–730 days interactively, up to 12 years archived), queried using **KQL**.

- **Why it matters:** Platform metrics are collected automatically at no cost; diagnostic settings must be configured to send resource logs and activity logs to a Log Analytics workspace, Storage Account, or Event Hub.
- **Watch out / Compare:** **Azure Activity Log** tracks subscription-level control-plane events (who created/deleted a resource) for 90 days by default—send it to Log Analytics for longer retention or KQL analysis.

</details>

### 5.2 — AZ104-D5-004 (Objective 5.1)

**Q:** What do the following core KQL (Kusto Query Language) operators do: `where`, `summarize`, `project`, `render`, and `ago(24h)`?

<details>
<summary>Show answer</summary>

**Answer:** `where` filters rows by condition; `summarize` aggregates data (e.g., `count()`, `avg()` by column); `project` selects/renames output columns; `render` visualizes results (e.g., `timechart`); `ago(24h)` computes a timestamp 24 hours before now.

- **Why it matters:** AZ-104 expects you to read and assemble basic KQL queries against tables like `Heartbeat`, `Perf`, `AzureActivity`, and `Syslog`.
- **Watch out / Compare:** Example: `Perf | where TimeGenerated > ago(1h) and CounterName == "% Processor Time" | summarize AvgCPU = avg(CounterValue) by Computer`.

</details>

### 5.3 — AZ104-D5-007 (Objective 5.2)

**Q:** When should you create a Recovery Services vault vs an Azure Backup vault?

<details>
<summary>Show answer</summary>

**Answer:** **Recovery Services vault**: protects **Azure VMs**, **Azure Files**, SQL Server / SAP HANA in Azure VMs, on-prem MARS/MABS/DPM, and **Azure Site Recovery (ASR)**. **Azure Backup vault**: protects newer workloads including **Azure Blobs**, **Azure Managed Disks**, **Azure Database for PostgreSQL Flexible Server**, and **AKS**.

- **Why it matters:** Knowing which vault type supports which workload is an explicit AZ-104 study-guide objective.
- **Watch out / Compare:** Both vaults must be in the **same region** as the resources they back up (except ASR, where the Recovery Services vault must be in the **target/secondary** region).

</details>

### 5.4 — AZ104-D5-009 (Objective 5.2)

**Q:** You need to protect a production Azure VM with a Recovery Point Objective (RPO) of seconds and a Recovery Time Objective (RTO) of minutes in a secondary region if the primary region fails. Should you configure Azure Backup or Azure Site Recovery?

<details>
<summary>Show answer</summary>

**Answer:** **Azure Site Recovery (ASR)**, which provides continuous block-level replication to a secondary region with low RPO/RTO and orchestrated recovery plans.

- **Why it matters:** **Azure Backup** is for point-in-time operational recovery (accidental deletion, ransomware, long-term retention up to years); **Azure Site Recovery** is for business continuity and regional disaster recovery (BCDR).
- **Watch out / Compare:** Always run a **Test Failover** in an isolated test VNet before a real disaster—it validates your recovery plan without impacting production replication.

</details>

---

[Back to the study guide](../README.md)
