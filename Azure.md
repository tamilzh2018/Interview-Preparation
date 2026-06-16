### Suggested learning sequence (best for interviews and real projects)

1. Azure Fundamentals
2. Resource Groups
3. Virtual Networks

**Address Space:**
In an Azure Virtual Network (VNet), the address space defines the private IP address range that can be used by resources within the VNet.
**Example:** VNet Address Space: 10.0.0.0/16.This means the VNet can use IP addresses from 10.0.0.0 to 10.0.255.255.
**Important Azure Notes**
* You can assign multiple address spaces to a VNet.
* Example: 10.0.0.0/16, 172.16.0.0/16
* Azure reserves 5 IP addresses in every subnet: First 4 addresses & Last address
* For a /24 subnet (256 addresses), only 251 addresses are available for resources.

**Real-world analogy**

Think of a VNet as an apartment building:
* Address Space = the entire building's apartment number range.
* Subnets = floors in the building.
* Private IPs = individual apartment numbers assigned to tenants (VMs, services, etc.).
* Without a VNet address space, Azure would not know what private IP range to allocate to resources in that network.

4. Subnets
* A subnet is a logical subdivision of an Azure VNet's address space. It allows network segmentation, security enforcement through NSGs, routing control through route tables, and organized deployment of resources. Resources receive private IP addresses from the subnet they are deployed into, and all subnets must be contained within the VNet address space without overlapping.

5. NSGs
### What is an NSG (Network Security Group)?

An **Azure Network Security Group (NSG)** is a Layer 3/Layer 4 firewall that controls **inbound and outbound traffic** to Azure resources.

It filters traffic based on:

* Source IP address
* Destination IP address
* Port number
* Protocol (TCP, UDP, ICMP, Any)
* Direction (Inbound/Outbound)

---

### Where can an NSG be attached?

An NSG can be associated with:

1. **Subnet**
2. **Network Interface (NIC)** of a VM

text
VNet
│
├─ Subnet
│    └─ NSG
│
└─ VM
      └─ NIC
           └─ NSG


If both subnet and NIC have NSGs, traffic must be allowed by **both**.

---

### How NSG Rules Work

Each rule contains:

| Property         | Example        |
| ---------------- | -------------- |
| Priority         | 100            |
| Direction        | Inbound        |
| Source           | Internet       |
| Source Port      | *              |
| Destination      | VirtualNetwork |
| Destination Port | 443            |
| Protocol         | TCP            |
| Action           | Allow          |

Example:

text
Allow Internet → Port 443


---

### Rule Priority

Azure evaluates rules from **lowest number to highest number**.

Example:

| Priority | Rule        |
| -------- | ----------- |
| 100      | Allow HTTPS |
| 200      | Allow SSH   |
| 4096     | Deny All    |

The first matching rule wins.

---

### Default NSG Rules

Azure automatically adds default rules.

#### Inbound

| Priority | Rule                          | Action |
| -------- | ----------------------------- | ------ |
| 65000    | AllowVNetInBound              | Allow  |
| 65001    | AllowAzureLoadBalancerInBound | Allow  |
| 65500    | DenyAllInbound                | Deny   |

#### Outbound

| Priority | Rule                  | Action |
| -------- | --------------------- | ------ |
| 65000    | AllowVNetOutBound     | Allow  |
| 65001    | AllowInternetOutBound | Allow  |
| 65500    | DenyAllOutBound       | Deny   |

---

### Example: Web Server

Suppose a VM hosts a website.

Inbound NSG rules:

| Priority | Source   | Port | Action |
| -------- | -------- | ---- | ------ |
| 100      | Internet | 80   | Allow  |
| 110      | Internet | 443  | Allow  |
| 65500    | Any      | Any  | Deny   |

Result:

* HTTP allowed
* HTTPS allowed
* Everything else blocked

---

### Stateful Behavior

NSGs are **stateful**.

Example:

text
Client → VM (TCP 443)


If inbound traffic is allowed:

* Return traffic is automatically allowed.
* No separate outbound rule is required for the response.

Similarly, if outbound traffic is allowed, the return traffic is automatically permitted.

---

### Service Tags

Instead of specifying IP ranges, you can use service tags.

Examples:

* `VirtualNetwork`
* `Internet`
* `AzureLoadBalancer`
* `Storage`
* `Sql`
* `KeyVault`

Example:

text
Source: VirtualNetwork
Destination: Storage
Port: 443
Action: Allow


Azure automatically maintains the IP ranges behind the tag.

---

### Application Security Groups (ASGs)

ASGs allow rules based on groups of VMs rather than IP addresses.

Example:

text
WebASG → AppASG → Allow TCP 8080


This simplifies management when VM IPs change.

---

### NSG Processing Order

For inbound traffic:

text
Internet
   ↓
Subnet NSG
   ↓
NIC NSG
   ↓
VM


For outbound traffic:

text
VM
   ↓
NIC NSG
   ↓
Subnet NSG
   ↓
Internet


Traffic must be allowed at every stage.

---

### Interview Answer

> An Azure Network Security Group (NSG) is a stateful Layer 3/Layer 4 packet-filtering firewall that controls inbound and outbound traffic using rules based on source, destination, port, protocol, and direction. It can be associated with subnets or NICs, supports service tags and application security groups, and processes rules in priority order where the first matching rule is applied. Azure also provides default allow and deny rules.

6. Load Balancer
### What is Azure Load Balancer?

**Azure Load Balancer** is a Layer 4 (Transport Layer) load balancer that distributes incoming or outgoing **TCP and UDP traffic** across multiple backend resources such as VMs or VM Scale Sets.

It helps:

* Improve availability
* Increase scalability
* Prevent a single server from becoming overloaded

---

### How it works

text
Users
   │
   ▼
Public IP
   │
   ▼
Azure Load Balancer
   │
 ┌─┴─┐
 ▼   ▼
VM1 VM2


Requests arriving at the Load Balancer are distributed across the backend servers according to load-balancing rules.

---

### Components of Azure Load Balancer

#### 1. Frontend IP Configuration

The IP address clients connect to.

Can be:

* Public IP
* Private IP

Example:

text
Frontend IP: 20.x.x.x


---

#### 2. Backend Pool

The set of servers that receive traffic.

Example:

text
Backend Pool
├─ VM1
├─ VM2
└─ VM3


---

#### 3. Health Probe

Checks whether backend instances are healthy.

Example:

text
TCP Port 80


If a VM fails the probe, Azure stops sending traffic to it.

text
VM1 ✓ Healthy
VM2 ✗ Unhealthy


Traffic goes only to VM1.

---

#### 4. Load Balancing Rules

Define:

* Frontend IP
* Backend pool
* Protocol
* Port mapping

Example:

| Frontend Port | Backend Port | Protocol |
| ------------- | ------------ | -------- |
| 80            | 80           | TCP      |

Traffic to port 80 is distributed to backend VMs on port 80.

---

### Types of Azure Load Balancer

#### Public Load Balancer

Internet-facing.

text
Internet
   │
   ▼
Public Load Balancer
   │
 ┌─┴─┐
 ▼   ▼
VM1 VM2


Used for:

* Websites
* APIs
* Public applications

---

#### Internal Load Balancer (ILB)

Private IP only.

text
App Tier
   │
   ▼
Internal Load Balancer
   │
 ┌─┴─┐
 ▼   ▼
DB1 DB2


Used for:

* Internal applications
* Database tiers
* Private services

---

### Load Balancer SKUs

#### Basic Load Balancer

* Legacy SKU
* Limited features
* No Availability Zone support
* Not recommended for new deployments

#### Standard Load Balancer

* Recommended
* Better scalability
* Availability Zone support
* Secure by default
* Supports larger backend pools

---

### Inbound vs Outbound

#### Inbound Load Balancing

text
Users
  ↓
Load Balancer
  ↓
VMs


Distributes incoming requests.

#### Outbound Connectivity

Can also provide outbound internet access for backend resources using outbound rules.

text
VMs
  ↓
Load Balancer
  ↓
Internet


---

### Load Balancer vs Application Gateway

| Feature     | Load Balancer           | Application Gateway  |
| ----------- | ----------------------- | -------------------- |
| OSI Layer   | Layer 4                 | Layer 7              |
| Protocols   | TCP/UDP                 | HTTP/HTTPS/WebSocket |
| SSL Offload | No                      | Yes                  |
| URL Routing | No                      | Yes                  |
| WAF         | No                      | Yes                  |
| Use Case    | Generic network traffic | Web applications     |

Example:

* Database traffic → Load Balancer
* Web application with path-based routing → Application Gateway

---

### Session Persistence

Azure Load Balancer can maintain client affinity using:

* None (default)
* Client IP
* Client IP and Protocol

Useful when a client should continue reaching the same backend server.

---

### Common Architecture

text
Internet
    │
    ▼
Public IP
    │
    ▼
Azure Load Balancer
    │
 ┌──┴──┐
 ▼     ▼
VM1   VM2
(Web) (Web)


If VM1 fails health probes, traffic automatically goes to VM2.

---

### Interview Answer

> Azure Load Balancer is a Layer 4 load-balancing service that distributes TCP and UDP traffic across healthy backend resources. It uses frontend IP configurations, backend pools, health probes, and load-balancing rules to route traffic. It supports both public and internal load balancing and is commonly used to provide high availability and scalability for applications running on Azure VMs or VM Scale Sets. Standard Load Balancer is the recommended SKU for production workloads.

7. Application Gateway
8. Virtual Machines
9. Storage Accounts
# 10. Microsoft Entra ID (Azure AD)

Microsoft Entra ID

### What it is

**Microsoft Entra ID** is Azure’s cloud-based **identity and authentication service**.

It manages:

* Users
* Groups
* Applications
* Authentication (sign-in)
* Single Sign-On (SSO)

---

### Key features

* User authentication (username/password, MFA)
* Single Sign-On (SSO) for apps
* Conditional Access (security policies)
* Device identity (Azure AD joined devices)
* App registrations (service principals)

---

### Example

User logs into Azure Portal:

1. Entra ID verifies identity
2. Issues token
3. Token is used to access Azure resources

---

# 11. RBAC (Role-Based Access Control)

Azure Role-Based Access Control

### What it is

RBAC controls **what a user can do** in Azure after they are authenticated by Entra ID.

---

### Key concept

RBAC = Who can do what on which resource

---

### Components

1. **Security Principal**

   * User / Group / Service Principal
2. **Role**

   * Owner
   * Contributor
   * Reader
3. **Scope**

   * Management Group
   * Subscription
   * Resource Group
   * Resource

---

### Example

text id="rbac1"
User: Dev1
Role: Contributor
Scope: Resource Group (Prod-RG)


Dev1 can manage resources inside that RG but cannot delete subscription.

---

### Important

* Entra ID = Authentication (who are you?)
* RBAC = Authorization (what can you do?)

---

# 12. Azure Monitor

Azure Monitor

### What it is

Azure Monitor collects and analyzes:

* Metrics (performance data)
* Logs (detailed events)
* Diagnostics data

---

### Key components

#### 1. Metrics

* CPU usage
* Memory usage
* Network traffic

#### 2. Logs

Stored in:
Log Analytics

Used for:

* Querying logs (KQL)
* Troubleshooting

---

### 3. Alerts

Triggers actions when thresholds are met.

Example:

text id="alert1"
CPU > 90% for 5 minutes → send email


---

### 4. Application Insights

Monitors applications:

* Request rates
* Failures
* Performance latency

---

### Example flow

text id="mon1"
VM → Metrics → Azure Monitor → Alert → Email/Action


---

13. Azure SQL
14. AKS
# 15. Azure Firewall

Azure Firewall

### What it is

A **fully managed, stateful firewall** that protects Azure networks.

Unlike NSG (simple filtering), Azure Firewall provides:

* Centralized traffic control
* Advanced filtering
* Logging and analytics

---

### Key features

* Application filtering (FQDNs like `*.google.com`)
* Network filtering (IP, port, protocol)
* Threat intelligence filtering
* Central logging

---

### Deployment

text id="fw1"
VNet
 ├─ Subnets
 └─ Azure Firewall (central inspection point)


---

### Use case

Force all outbound traffic through firewall:

text id="fw2"
VM → Firewall → Internet


---

### Firewall vs NSG

| Feature      | NSG        | Azure Firewall |
| ------------ | ---------- | -------------- |
| Scope        | Subnet/NIC | Central VNet   |
| Layer        | L3/L4      | L3/L4 + L7     |
| Intelligence | No         | Yes            |
| Logging      | Limited    | Advanced       |

---
# 16. VPN Gateway

Azure VPN Gateway

### What it is

VPN Gateway enables **secure encrypted connectivity** between:

* On-premises networks
* Azure VNets
* Other cloud networks

---

### Types of VPN

#### 1. Site-to-Site (S2S)

Connects on-prem network to Azure.

text id="vpn1"
On-Prem DC
   │ (IPSec VPN)
   ▼
Azure VPN Gateway
   │
Azure VNet


---

#### 2. Point-to-Site (P2S)

Individual user connects to Azure.

text id="vpn2"
Laptop
  │ VPN Client
  ▼
Azure VPN Gateway
  ▼
Azure VNet


---

#### 3. VNet-to-VNet

Connects two Azure VNets.

---

### Key components

* VPN Gateway (Azure side)
* Local Network Gateway (on-prem definition)
* Public IP
* IPSec/IKE tunnels

---

### Gateway types

* Route-based (recommended)
* Policy-based (legacy)

---

### Use cases

* Hybrid cloud connectivity
* Secure remote access
* Multi-region VNet connectivity

---
17. Bicep/Terraform


# Phase 0 — Cloud Foundations

Before cloud existed, companies had to buy and run their own servers. That meant:

    * Purchasing physical hardware (expensive, upfront cost)
    * Finding space to put it — a server room or a rented data center
    * Running power and cooling to keep it alive
    * Hiring people to maintain and upgrade it
    * Waiting weeks or months to get new capacity when demand grew
    * Paying for full servers even when only using 10% of their capacity
    * This model is called on-premise (or "on-prem") — your infrastructure, your building, your problem.
    * Cloud vs on-premise	Cloud = rent on demand (OperationalExpentiture); on-prem = buy upfront (CapiatlExpentiture)
    * Cloud Service Models — IaaS(VM,Vnet), PaaS(App Service,Azure Functions), SaaS(Email,Teams,Azure Devops)

Azure DevOps-->Every tool and service in this course is Azure-native:

    * Azure Repos — source control inside Azure DevOps
    * Azure Pipelines — CI/CD automation
    * Azure Artifacts — package management
    * Azure Bicep / ARM — infrastructure as code, Azure-specific
    * Azure Kubernetes Service — managed Kubernetes on Azure

# Core Concepts
1. Azure Global Infrastructure- Where are the Azure Datacenters Available.

2. Region- A geographical location where Microsoft's cluster of data centers are physically located.

3. Region Pairs --> Every Azure region is paired with another region in the same geography. This pairing has two purposes: staggered maintenance and disaster recovery.படிப்படியான பராமரிப்பு மற்றும் பேரிடர் மீட்பு.Microsoft never updates both paired regions at the same time — planned maintenance is staggered - In a region-wide outage, Azure prioritizes recovery of the paired region first - Azure geo-redundant storage (GRS) automatically replicates data to the paired region.

4. Availabiltiy Zones --> Physically separated data centers within the same region, each has independent power, cooling, and networking.

5. Azure Resource Hierarchy--> Management Group(Oraganization wide policy enforcement across subscriptions)--> Subcriptions-Billing Boundry (free,pay as you go) -->  Resoruces Group -->Group of services keep inside a logical container to apply policies, cost visibilty,lifecycle control (like files with in a same folder) --> Resource-(Azure service objects).

6. Azure Resource Manager(ARM)--> Validates each API request via Entra ID,RBAC,Azure Policy,Subscriptions Quotas, Provision Resource request.

7. Resource Lock - To prevents accidental modification or deletion of critical resources. 2 types Delete,Read-only.

    * Lock management rules: - Only Owner and User Access Administrator roles can create or delete locks - A lock overrides permissions — even an Owner cannot delete a locked resource without first removing the lock - Locks don't affect read operations — resources function normally under a lock.

8. Naming Convention and Tagging--> Azure resource names are permanent — you cannot rename most resources after creation.Tags are key-value metadata pairs attached to any resource or resource group. They don't affect behaviour — they affect visibility, filtering, and cost allocation.

9. Pricing calculator --> Before creating any resource, we should know what the cost involved will be.

    * Azure TCO Calculator (azure.microsoft.com/en-us/pricing/tco/calculator/): A separate tool specifically for estimating the cost savings of migrating on-premise workloads to Azure. Used in enterprise sales and migration planning.
10. Azure Advisor(AWS Well Architected Framework - 6 pillars)- Personalized recommendation engine built into Azure. It continuously analyzes your resources and makes recommendations across five pillars. Cost(Resize underutilized and unused resources), Security(protecting information, systems and mitigation strategies like MFA, Encryption ) Reliablity(Enable backup for this resources), Operational Excellence(Set up monitoring alerts"; Use managed identities instead of stored credentials and responding to events), Performance(using computing resources efficiently), Sustainability as a 6th pillar to the framework, which focuses on environmental impacts and minimizing the carbon footprint of cloud workloads.

11. Service Health- To track outages and set health alerts(tells you the current and historical health of Azure services and your specific resources.Azure Status(globally),Resource Health,Service Health(region wise).

12. SLA-without interuption service will avail this many days if any interuption we will pay you back.Microsoft's guarantee about the availability of a service — expressed as an uptime percentage. If Microsoft fails to meet the SLA, you receive service credits.

13. Composite SLA-When your application depends on multiple services, the combined SLA is the product of individual SLAs.The composite SLA is always lower than the lowest individual SLA.
    * How to improve your SLA: - Use Availability Zones for VMs (99.9% → 99.99%) - Use geo-redundant storage (adds a second copy in the paired region) - Use managed services like Azure SQL instead of SQL on a VM (Microsoft manages the HA) - Use Traffic Manager or Front Door to route across multiple regions.
14. Budget-Set Billing Threshold and send alert message. 

15. SKU stands for Stock-Keeping Unit. It refers to a unique, purchasable identifier used to distinguish between different sizes, editions, or tiers of a product, service, or virtual machine

16. App Service(BeanStack)-Platform As a Service. Just manage your code. Deploy those codes on Azure managed App Service, Azure maintains H/W, OS, web server, runtime, patching, and load balancing.

17. DR--> Disaster recovery focuses on recovering after a major outage.Back up plan for Region or Zone Failures.Common strategies:Backup & Restore,Pilot Light,Warm Standby,Active-Active.
    RTO (Recovery Time Objective):maximum acceptable downtime. "How long can we afford to be offline?"
    RPO  (Recovery Point Objective): maximum acceptable data loss. "How much data can we afford to lose?"

# Azure Virtual Machines

18. VM--> Software-defined computers in Microsoft's data centers.
    * VM Lifecycle —Running-Stop-Deallocate-->Stopped VM still bills for compute — always use Stop (Deallocate) or auto-shutdown.

19. Managed Disks --> Every VM needs storage. Azure storage for VMs comes in three categories:OS Disk(Where the OS lives — never store app data here),Data Disk(Separate storage for app data, databases, logs — survives VM recreation if detached first),Temporary Disk(Physical local SSD on the host. Extremely fast — lowest latency,Lost when VM is deallocated or resized,Never store important data here).

20. Disk performance tiers:	  

| Tier          | Use case	                                | IOPS (example) 	    Latency	Price
----------------| ----------------------------------------- |---------------------- |--------------
| Standard HDD	| Backup, archive, infrequent access	    | ~500 IOPS	High	    |Lowest
| Standard SSD	| Light production, dev/test, web servers   | ~500–6,000 IOPS	    |Medium	Low
| Premium SSD	| Production databases, high-throughput apps| ~7,500–80,000 IOPS    |Low Medium
| Ultra Disk	| SAP HANA, top-tier databases, HPC	        | Up to 160,000 IOPS    |Sub-ms    Highest
----------------|-------------------------------------------|-----------------------------------------------

21. Public IP Addresses(Dynamic-changes on deallocate or Static (fixed) ) and DNS Labels--> For your VM to be reachable from the internet, it needs a Public IP address. DNS labels instead of IPs --> Azure lets you assign a DNS label to a Public IP: myvm.eastus.cloudapp.azure.com. This hostname always resolves to your VM's current public IP — even if you use a dynamic IP and it changes.

22. Network Security Groups (NSG) --> A Network Security Group is the firewall for your VM. It contains rules that allow or deny traffic based on protocol, port, and source/destination address.Every Azure VM blocks inbound traffic by default. You must explicitly open ports in the Network Security Group (NSG).Default inbound rules (always present, cannot be deleted).

23. NSG can be attached to a subnet or a NIC --> When attached to a subnet, it applies to every VM in that subnet. When attached to a NIC, it applies to one specific VM. You can use both — traffic is evaluated at the subnet NSG first, then the NIC NSG.

24. Key NSG concepts:

| Concept	| Details
----------------------------------------------------------------------------------------------------
| Priority	| Lower number = evaluated first. Range: 100–4096. Lower wins if rules conflict.
| Direction	| Inbound (traffic coming in to the VM) or Outbound (traffic leaving the VM)
| Action	| Allow or Deny
| Source	| Any IP, a specific IP/CIDR range, a VNet, or a Service Tag (e.g., Internet, AzureCloud)
| Protocol	| TCP, UDP, ICMP, or Any
------------|---------------------------------------------------------------------------------------------

# VM Management, Availability & Backup

25. Availability Sets(Placement Group) --> rack-level protection. Must be set at VM creation time.
    * An Availability Set is a logical grouping of VMs that tells Azure to spread them across different physical hardware within the same data center.
    * When you put two or more VMs in an Availability Set, Azure guarantees they will never be on the same: - Fault Domain(Spread) — a rack of servers sharing power and network. If one rack loses power, only VMs on that rack go down. - Update Domain — a group of servers rebooted together during maintenance. Azure reboots domains one at a time — other VMs stay up.

 26. Availability Zones — Physically separate data center within the same Azure region. Each zone has its own independent power, cooling, and networking — connected by a high-speed private network kilometres apart.

27. VM Scale Sets (VMSS) — automatically deploy and scale a group of identical VMs based on demand.

    * Auto-scaling rules/polices: - Metric based(target tracing/step scaling)--> Scale-out: if average CPU > 70% for 5 minutes, add 2 instances - Scale-in: if average CPU < 30% for 10 minutes, remove 1 instance - Set a minimum (e.g., 2 for availability) and maximum (e.g., 20 to cap cost).
    * Schedule Based--> set rules to scale up your cluster every weekday morning at 8:00 AM and scale it down every evening at 6:00 PM.

    * Orchestration modes: - Flexible — recommended; full control over individual instances, works with Availability Zones - Uniform — all instances truly identical, better for fully stateless batch workloads.

    * Disk types in Azure — Standard HDD, Standard SSD, Premium SSD, and Ultra Disk compared. Adding a data disk to a VM and initialising it on both Windows and Linux.

    * VM Snapshots — capture disk's exact state at a point in time. Use snapshots for: - Before a risky OS update or application install — if it breaks, restore from the snapshot - A quick one-time backup before decommissioning a VM - Cloning a disk — create a new managed disk from a snapshot and attach it to another VM, not a replacement for Azure Backup.

 28. Custom Images(Golden Image) — build a configured Ubuntu + Nginx VM, capture it as an image, and deploy a clone from it.

29. Azure Backup — fully managed backup service( tell Azure what to back up and when, and Azure handles everything else): Recovery Services Vault, backup policies, tiered retention, recovery points, and all four restore options.Four restore options: Replace existing VM, Create new VM, Restore disks, File-level recovery.

30. Design a highly available web application:
Users --> Load Balancer--> Web Servers (2+ instances)-->Application Layer-->Database (Multi-AZ)--> Backup Storage

31. Vnet(VPC) --> Isolated Private Virtual Network inside Azure.Every Azure resource lives inside.Resources inside the VNet can talk to each other freely. Nothing from the internet gets in unless you explicitly open a door.
    * VNet like the network inside a physical office building. The building has a certain number of rooms, each room has a phone extension, and people in the building can call each other without going through the public phone system. From outside the building, no one can reach an internal extension unless you deliberately set up a way for them to.

    * Azure reserves a few addresses from every subnet — the network address, the broadcast address, and three Azure-managed addresses.Private IP ranges to know: - 10.0.0.0/8 - 172.16.0.0/12 - 192.168.0.0/16.

    * Azure VNets always use one of these ranges — resources inside a VNet never get public IP addresses from the VNet itself. Public IPs(IGW) are a separate resource you can optionally attach to a VM or a load balancer.

    * Subnets — Subdivision of our VNet. Segment resources into logical groups for security(attach different firewall rules (NSGs) to different subnets.) and organisation(web tier, application tier, database tier.).

    * Network Security Groups — the firewall rules that control exactly what traffic is allowed

    * VNet Peering — By default, two VNets are completely isolated from each other — even if they're in the same subscription and the same region.  VNet Peering lets two VNets communicate privately as if they were one network — no internet, no VPN tunnel, no gateway required. Traffic between peered VNets travels on Azure's private backbone network with low latency.It is not transitive.Address spaces cannot overlap.Cross-region peering use Global VNet Peering has a small bandwidth charge.

When you use Azure services like Azure Storage, Azure SQL, or Azure Key Vault from inside a VM, that traffic goes out over the public internet by default — even though both the VM and the service are technically in Azure. To aviod internet to connect these service we can use Service Endpoints and Private Endpoints.

    * Service Endpoints --> A Service Endpoint extends your VNet's identity to an Azure service. When you enable a Service Endpoint on a subnet for, say, Azure Storage, Azure Storage knows that traffic from that subnet is coming from a trusted VNet — and you can configure the storage account to only accept connections from that specific subnet.

    * How it works: Your VM still reaches the storage account using its public endpoint URL (mystorageaccount.blob.core.windows.net), but the traffic travels on Azure's internal network rather than the public internet. The storage account can then use a firewall rule to allow only connections from your VNet and block everything else.

    * Key characteristic: The service still has a public IP and a public endpoint. Service Endpoints don't make the service private — they make the connection private and give you a network-based access control.

    * Private Endpoints — A Private Endpoint gives an Azure service a private IP address directly inside your VNet. Instead of reaching the service via its public URL, your VM connects to 10.0.1.5 (or whatever private IP it's assigned) and that connection stays entirely within your VNet — never touching the internet.

    * Key characteristic: The service gets a private IP inside your VNet. You can disable the public endpoint entirely. This is the most secure option.

    * How it works: Azure creates a network interface inside your subnet with a private IP. That NIC is mapped to the Azure service. DNS is updated (via Private DNS Zones) so that the service's public hostname resolves to the private IP when queried from inside the VNet.


|Which Should You Use?      |  Service Endpoint(Aws Gateway Endpoint)                  | Private Endpoint(AWS Private link/Interface Endpont)
| --------------------      | -----------------------------------| ---------------------------------------------------
| Traffic path	            | Azure backbone (not internet)	     | Azure backbone (not internet)
| Service gets a private IP	| ❌ No                              |   ✅ Yes
| Can disable public access	| Partially (via firewall)	         | ✅ Fully
| DNS changes needed	    | ❌ No	                            | ✅ Yes (Private DNS Zone)
| Cost	                    | Free	| Small charge per endpoint
| Best for                  | Simple scenarios, small teams	     | Production, compliance, maximum security
-----------------------------------------------------------------|--------------------------------------------------------

    * General rule: Use Private Endpoints for any service that stores sensitive data (databases, storage with PII, Key Vault). Service Endpoints are fine for internal tooling or non-sensitive data where you want network-level control without the operational overhead.
    
    ExpressRoute(Direct Connect): On-Prem network to Cloud Service via a private fiber circuit provided by a connectivity partner.
    VPN gateway(site2site): Establishing a secure tunnel directly over the public internet. 

32. DNS — Domain Name System — is what translates a human-readable hostname like www.learnwithmithran.com into the IP address that computers actually understand.

    * When you register a domain name (through a registrar like Namecheap or GoDaddy), you get control over that domain's DNS records. You need to host those records somewhere — on a DNS server that's reachable 24/7 from anywhere in the world.

    * Azure DNS(Route 53) lets you host your domain's DNS records inside Azure. Azure runs the DNS servers for you at global scale, across all Azure regions simultaneously. You don't maintain any infrastructure — you just manage records 

    * DNS Record Types: 

Record | What It Does	                                                  | Example
-----------------------------------------------------------------------------------------------------------------
A	   | Maps a hostname to an IPv4 address	                              | www → 20.1.2.3
AAAA   | Maps a hostname to an IPv6 address	                              | www → 2001:db8::1
CNAME  | Maps one hostname to another hostname	                          | blog → myapp.azurewebsites.net
MX	   | Specifies mail servers for a domain	                          | @ → mail.domain.com
TXT	   | Arbitrary text — used for domain verification, SPF records	      | @ → "v=spf1 ..."
NS	   | Name server records — which DNS servers hold this zone's records |	auto-set by Azure
SOA	   | Start of Authority — zone metadata	auto-set by Azure             | auto-set by Azure
------------------------------------------------------------------------  |---------------------------------------------
    * Azure DNS Public Zones — host your domain's DNS records in Azure at global scale

    * How Azure DNS Works: When you create a Public DNS Zone in Azure, Azure assigns four name server (NS) records to it. You take these four NS record values and enter them into your domain registrar's control panel. From that point on, any DNS query for your domain — from anywhere in the world — gets answered by Azure's DNS servers.

    * TTL (Time to Live) — this value tells DNS resolvers how long to cache this record before checking for updates. A short TTL (1 min) means changes propagate quickly but put more load on your DNS servers. A long TTL (1 day) is efficient for stable records. For production, use 1 hour or more. During a migration or cutover, temporarily drop to 5 minutes.

    * Azure DNS Private Zones — Inside your VNet, VMs can reach each other using private IP addresses. But IP addresses are fragile — if you redeploy a VM, it might get a different IP.  Azure DNS Private Zones give your VMs human-readable names that resolve only inside your network.it's invisible to the public internet.

    * Azure-provided DNS vs custom DNS — what Azure gives you out of the box and when to change it.

    * Azure Bastion — is a fully managed PaaS service that lets you connect to VMs via a browser over HTTPS (port 443) — with no public IP on the VM and no open port 22 or 3389.(💳 Paid).Azure Bastion requires a subnet named AzureBastionSubnet with at least /26 — once deployed, VMs no longer need public IPs or open SSH/RDP ports.

Here's how it works:

    You deploy Azure Bastion into a dedicated subnet in your VNet called AzureBastionSubnet (the name is mandatory).Bastion gets a public IP — but it's the only public-facing surface.

    When you click Connect → Bastion in the Azure Portal, the portal communicates with the Bastion service, which then opens an RDP or SSH session to the VM over the private network.The session runs inside your browser window — no SSH client or RDP client needed.

# Storage, Databases & Global Delivery

    * Every application needs somewhere to store data — user profile pictures, log files, database backups, configuration files, messages between services, invoices. In Azure, the answer to almost all of those is a single service: the Azure Storage Account. One account, four completely different storage services, one bill.

32. Azure Storage Account--> Unified Storage Namespace. When you create an Azure Storage Account, you are creating a single, named container in Azure that gives access to four different storage engines — each designed for a different shape of data. — all under one account name, one set of access keys, and one monthly bill.

Your storage account name becomes part of the URL for every service inside it:

Service	URL format
Blob(3)	https://mystorageaccount.blob.core.windows.net
Files(EFS)	https://mystorageaccount.file.core.windows.net
Queue(SQS)	https://mystorageaccount.queue.core.windows.net
Table(DynamoDB)	https://mystorageaccount.table.core.windows.net
This is why the account name must be globally unique across all of Azure — it becomes a public DNS name.

    * Performance tiers — Standard(Hdd) vs Premium(ssd) -->When creating a storage account, you choose a performance tier that determines the underlying hardware and which services are available.

    * Replication options --> always stores multiple copies of your data. Types: LRS(3 copies in One data center to protect against if H/W failure in one rack), ZRS(Data center failure — one copy in each of 3 availability zones), GRS(Regional disaster — LRS in primary region + async copy to paired region. total 6 copies), GZRS(Both zone and regional failure — ZRS in primary + copy to paired region. total 6 copies).

    * Cost increases as redundancy increases — GRS stores twice the data of LRS and replicates to another region, so it costs roughly twice as much.

33. Blob Storage — Blob stands for Binary Large Object — it's Azure's object storage service for storing any kind of unstructured data: images, videos, PDFs, log files, database backups, application installers, static website assets.
    Blob Storage is organized in two levels: Container — like a folder at the top level. You can't nest containers inside containers. Blob — the actual file stored inside a container.

Every blob gets its own URL: https://lwmstoragedemo.blob.core.windows.net/profile-pictures/user-001.jpg

    * Three Blob Types: 
Type	    | What it's for	                                    | How writes work
------------|---------------------------------------------------|----------------------------------------------------------------------------------------------------
Block Blob	| General files -images, videos, documents, backups | 	Data written in blocks; blocks committed together. The default type.
Append Blob	| Log files and audit streams                       | 	New data can only be appended to the end — cannot modify existing content
Page Blob	| Azure VM managed disks	                        | Optimized for random read/write operations across 512-byte pages
----------------------------------------------------------------|------------------------------------------------------------------------------------------------------
    * When you upload a file via the portal, Azure creates a Block Blob by default. You'll almost always use Block Blobs. Page Blobs are used internally by Azure for managed disks — you rarely create them directly.

    * Access tiers — Hot(standard-->Frequent access daily data), Cool(Standard-IA -->Infrequent (monthly)), Cold(Glacier Flexible-->Rare (quarterly access)), and Archive(Glacier Deeep -->Almost never (annual compliance)).

    * Key rule: Archive blobs are offline — before you can read an Archive blob, you must rehydrate it (move it to Hot or Cool), which takes up to 15 hours and costs extra. Never archive data you might need urgently.

    * Setting tiers: You can set the tier per-blob at upload time, or change it on any individual blob after upload, or use lifecycle management policies to automate transitions.
    
    * Lifecycle management policies — Instead of manually changing blob tiers, you can write rules do it automatically after x days move(transition) or delete this.

    * Shared Access Signatures (SAS-->Pre-signed Url) — if blobs are private — no one can access them without authenticating as your storage account. You'll get a ResourceNotFound or PublicAccessNotPermitted error — because the container is set to Private. But what if you need to share a specific file with someone temporarily — a client, a contractor, a partner — without giving them your account key. Just create signed URL that grants specific, time-limited access to a blob, container, or service. You control exactly what they can do and how long can access for secure file sharing.

    * A SAS URL looks like this:
    https://lwmstoragedemo.blob.core.windows.net/my-uploads/report.pdf
    ?sv=2023-11-03
    &se=2026-05-26T10%3A00%3A00Z
    &sr=b
    &sp=r
    &sig=AbCdEf1234...

    * The query parameters encode: - se — expiry time (this URL stops working after this timestamp) - sr — resource type (b = blob, c = container) - sp — permissions (r = read only, w = write, d = delete) - sig — the cryptographic signature that proves Azure generated it.If someone modifies any part of the URL, the signature check fails and access is denied.

    * Static Website Hosting —Serving a Website Directly From Blob Storage.Azure Storage has a built-in Static Website Hosting feature that turns a blob container into a web host for HTML, CSS, JavaScript, and image files.

    * When you enable static website hosting, Azure: - Creates a special container called $web in your storage account - Gives you a public endpoint URL — e.g., https://lwmstoragedemo.z13.web.core.windows.net - Serves files from $web at that URL — no VM, no App Service, no compute charge .

When to use it:

------------------------------------------------------------------------|-----------------------------------------------|
Scenario                                                                | Good fit?                                     |
------------------------------------------------------------------------|-----------------------------------------------|
Marketing or landing page	                                            |✅ Yes
Documentation site	                                                    |✅ Yes
React / Vue / Angular app (build output is static files)	            |✅ Yes
Any site that needs server-side code or database calls from the server	|❌ No — use App Service or Azure Functions
------------------------------------------------------------------------|-----------------------------------------------|

34. Blob Versioning — Protecting Against Overwrites. Blob Versioning is a data protection feature that automatically creates and stores a copy of every blob each time it is overwritten or deleted. Each version has the same blob name but a different version ID — a timestamp-based identifier. You can view the full history of a blob, restore any previous version, or download a specific version.

35. Static Website vs App Service: - App Service runs server-side code — .NET, Node.js, Python — and handles the request on the server before sending a response - Static Website Hosting just serves files. The browser downloads the HTML, CSS, and JS and runs everything client-side - A common pattern: host your React frontend on Static Website, and have it call an Azure Functions backend API. Best of both — no servers for the frontend, pay-per-execution for the backend.

36. Azure Files(EFS): A fully managed file share service in the cloud. Unlike Blob Storage (which is object storage — you access files via URL), Azure Files behaves like a traditional network drive.

    * Accessible via SMB (Server Message Block) — the same protocol Windows uses for shared drives. Mount it as Z:\ on any Windows machine or VM.

    * Accessible via NFS (Network File System) — for Linux VMs. Mount it like any network filesystem.

    * Accessible via HTTPS/REST — from any application without mounting.

    * Use cases: - Lift and shift: move on-premise file servers to Azure without changing how applications access files - Shared config: multiple VMs read from the same file share — update the config once, all VMs see the change - Log aggregation: all VMs write logs to a central file share instead of their own local disks

37. Queue Storage(SQS) — To decouple services using messages.

    * Queue Storage is a message queue — a service that holds messages that one application component sends and another component reads.

    * Why queues? Without a queue, if Component A calls Component B directly and B is slow or offline, A fails. With a queue, A puts a message in the queue and moves on. B picks up the message when it's ready. They're decoupled — neither depends on the other being available at the same moment.

    * Real-world example: A user uploads a video. The web app puts a message in a queue: "Process video: user123/upload.mp4." The video processing service reads from the queue when it has capacity and transcodes the video. The web app doesn't wait — it already told the user "your video is being processed."

    * Key properties: - Messages can be up to 64 KB in size - A queue can hold up to 500 TB of messages - Messages can have a visibility timeout — while one consumer is processing it, other consumers can't see it - Messages expire after 7 days by default (configurable up to 7 days)

38. Table Storage — simple NoSQL key-value storage for structured data.
    * Table Storage is Azure's simple, schemaless NoSQL key-value store. Think of it as a massive spreadsheet in the cloud — rows of data, each row has a unique key, and different rows can have different columns.

    * Structure: - Table — the top-level container (like a database table) - Entity — a single row of data (like a record) - Property — a field on an entity (like a column, but not all entities need the same properties) - PartitionKey + RowKey — the unique identifier for every entity (like a composite primary key)

    * When to use Table Storage: - Simple lookup data: user settings, session data, small config tables - Time-series data with a known key pattern: sensor readings, event logs - When you need cheap, fast NoSQL reads without the cost of Cosmos DB

    * When NOT to use Table Storage: - Complex queries, joins, or aggregations — use Azure SQL or Cosmos DB instead - More than 20 GB per partition — performance degrades.

    | Azure Table Storage | DynamoDB      |
    | ------------------- | ------------- |
    | PartitionKey        | Partition Key |
    | RowKey              | Sort Key      |
    | Entity              | Item          |
    | Table               | Table         |
    | Properties          | Attributes    |
    ----------------------|---------------|

39. Azure Storage Explorer is a free desktop application from Microsoft that gives you a visual, file-explorer-like interface for browsing and managing all your storage accounts across subscriptions — without opening the Azure Portal.

    * Why use it: - Upload/download thousands of files via drag-and-drop - Copy data between storage accounts or containers - Generate SAS tokens - Browse Table Storage entities - View Queue messages - Works on Windows, macOS, and Linux

40. CI --> Continuously Integrating Code changes to repository, build that code, do unit tests over modified code, create modified code artifact.

41. CD (Continuous Delivery/Deployment) --> Deploy validated code to environments automatically or manually with approval.Then Run helath checks.

42. Containeriaztion: Package application codes and dependencies into containers for Consistency,Portability,Faster deployment.

43. Docker             | VM                    |
| -------------------- | --------------------- |
| Shares host OS       | Full guest OS         |
| Lightweight          | Heavy                 |
| Fast startup         | Slower startup        |
| Lower resource usage | Higher resource usage |
-----------------------------------------------|

44. Blue-Green Deployment: Two environments:
    * Blue = Current Production. Green = New Version
    * Traffic switches from Blue to Green after validation.
    * Benefits: Near-zero downtime, Easy rollback.

45. Rolling Deployment: Gradual replacement minimizes risk.
    Version 1 → 25%
    Version 1 → 50%
    Version 1 → 75%
    Version 2 → 100%

46. Metrics monitor: CPU,Memory,Disk,Network,Application response time, Traces.

47. Difference Between Authentication and Authorization: 
    * Authentication: Who are you?
    * Authorization: What are you allowed to do?

48. Users report the application is slow. What will you check?
    * Azure Monitor / CloudWatch metrics
    * CPU / Memory
    * Disk IOPS
    * Network latency
    * Application logs
    * Database performance
    * Recent deployments
    * Scaling events
    * DNS resolution
    * Load balancer health

Troubleshooting flow: Check monitoring alerts --> Verify application logs--> Check server health --> Check database connectivity --> Check network/firewall rules --> Check recent deployments --> Rollback if necessary.

![alt text](image.png)

49. Terraform:
    State file

    Remote State

    Modules 

    Providers 

    Variables and outputs 

    Terraform workspaces 

    Terraform backend — Why use remote backends?

    Terraform lifecycle rules 

    Terraform provisioners — When should you use them, and why are they discouraged?

    How do you handle secrets?

    How do you collaborate in teams?
    
    How do you test Terraform code?

    You have a Terraform state file corrupted — how do you recover?

    A teammate ran terraform apply directly on production — how do you prevent this in the future?

50. Kubernetes:
## 🔑 Core Kubernetes Objects

| **Object**            | **Purpose**                                        | **Scope**    |
|-----------------------|---------------------------------------------       |--------------|
| **Pod**               | Smallest unit, runs one or more containers         | Namespaced   |
| **ReplicaSet**        | Ensures a fixed number of Pods are running         | Namespaced   |
| **Deployment**        | Manages ReplicaSets, handles rolling updates       | Namespaced   |
| **StatefulSet**       | Manages stateful apps (databases, queues)          | Namespaced   |
| **DaemonSet**         | Runs a Pod on every matching node                  | Namespaced   |
| **Job** / **CronJob** | Runs tasks once or on a schedule                   | Namespaced   |
| **Service**           | Provides stable networking to Pods                 | Namespaced   |
| **Ingress**           | Routes external traffic to Services based on rules | Namespaced   |
| **ConfigMap**         | Stores non-sensitive configuration data            | Namespaced   |
| **Secret**            | Stores sensitive data (passwords, tokens)          | Namespaced   |
| **Namespace**         | Organizes cluster resources logically              | Cluster-wide |
| **Node**              | Represents a worker machine in the cluster         | Cluster-wide |

| **Feature**                   | **Purpose** 
|-------------------------------|----------------------------------------------------------------------------------------------------
| **Node Selector/Affinity**    | Schedule pods to specific nodes using labels.
| **Taints & Tolerations**      | Prevent pods from being scheduled to certain nodes unless they tolerate specific taints.
| **Resource Requests**         | Ensure pods only go to nodes with sufficient resources.Schedule based on available CPU/memory
| **Pod Affinity/Anti-affinity**| Control whether pods are scheduled close to (Co-locate) or away(separate) from other pods. 
| **cluster autoscaling**       | Automatically scales the number of nodes in a cluster based on the current demand for resources.
| **readiness probe**           | Determine if a pod is ready to serve traffic.
| **liveness probe**            | determine if a pod is alive and running.
| **Kubernetes Operator**       | Extends Kubernetes API with custom controllers to automate complex app lifecycle management.Operators continuously watch for changes in custom resources and reconcile the actual state with the desired state.
|------------------------------ |-------------------------------------------------------------------------------------------------------

**Affinity = attraction (where pods want to run).**
**Anti-Affinity = separation (where pods should not run together).**
**Taints = node repels pods.**
**Tolerations = pod is allowed to ignore that repulsion.**
## Custom Resource Definition (CRD)
Custom Resource Definition (CRD) is a way to extend the Kubernetes API by defining new resource types. Once a CRD is created, you can manage Custom Resources (CRs) just like native objects (Pods, Services, etc.).

Purpose: Extend Kubernetes with domain-specific objects.

How it works: CRD defines schema → Kubernetes API accepts new resource → Controllers/Operators reconcile desired state.

Example use case: A Database CRD to manage Postgres clusters.

Best practice: Always version CRDs, add validation schemas, and secure with RBAC.

**Key Benefits**
Extensibility: Add new resource types tailored to your apps.

Consistency: Manage custom workloads with the same Kubernetes API.

Automation: Combine with Operators for lifecycle management.

## ⚙️ How They Work Together
- A **Deployment** creates a **ReplicaSet**, which in turn spawns **Pods**.  
- **Services** expose Pods internally or externally.  
- **Ingress** provides HTTP/HTTPS routing to Services.  Traffic flow-->Internet-->Ingress-->Service-->Pods
- **ConfigMaps** and **Secrets** inject configuration into Pods.  
- **StatefulSets** ensure ordered, stable Pod identities for databases.  
- **DaemonSets** guarantee system-level Pods (like monitoring agents) run everywhere.    
- **kubectl** command-line tool used to interact with a Kubernetes cluster.
- **NodePort** Exposes Service on every node.ex:NodeIP:30080 Traffic flow-->Internet-->NodeIP:30080-->Service-->Pods
- **ClusterIP** Accessible only inside the cluster. Traffic flow-->Pos A-->Service-->Pod B

## 🚨 Risks & Best Practices
- **Pods are ephemeral**: never store data inside them; use PersistentVolumes.  
- **Secrets must be encrypted**: avoid storing plain-text credentials.  
- **Deployments vs StatefulSets**: choose carefully — Deployments for stateless apps, StatefulSets for databases.  
- **Ingress security**: always configure TLS and proper routing rules.  
- **Namespace isolation**: use namespaces to separate environments (dev, staging, prod).  

## ⚖️ Horizontal Pod Autoscaler (HPA)
- **Purpose**: Scales the number of Pods in a Deployment, ReplicaSet, or StatefulSet based on metrics (CPU, memory, or custom metrics).
- **How it works**:  
  - Monitors resource usage via the Metrics Server.  
  - Adds or removes Pods to match the target utilization.  
- **Use case**: Handling variable traffic loads (e.g., scaling web servers during peak hours).Works well for stateless apps and web services.  
- **Example**:  
  bash
  kubectl autoscale deployment myapp --cpu-percent=70 --min=2 --max=10
  
## 📈 Vertical Pod Autoscaler (VPA)
- **Purpose**: Adjusts CPU and memory **requests/limits** of Pods automatically.  
- **How it works**:  
  - Observes Pod resource usage over time.  
  - Recommends or applies new resource values.  
  - May restart Pods to apply changes.  
- **Use case**: Optimizing workloads where the number of Pods is fixed but resource needs vary (e.g., machine learning jobs). Better for batch jobs or stateful workloads. 
- **Modes**:  
  - `Off` → only gives recommendations.  
  - `Auto` → applies changes automatically.  
  - `Initial` → sets resources only at Pod creation.  

## 🔑 Key Differences

| Feature               | **HPA**                                   | **VPA**                                       |
|---------------------- |-------------------------------------------|                                               |
| **Scales**            | Number of Pods                            | CPU/Memory per Pod                            |
| **Metric focus**      | Real-time utilization                     | Historical usage trends                       |
| **Impact**            | More Pods → more replicas                 | Same Pods → bigger/smaller resources          |
| **Restart needed?**   | No                                        | Often yes                                     |
| **Best for**          | Web apps, APIs with fluctuating traffic   | Batch jobs, ML workloads, resource-heavy apps |
## What is Kubernetes Pod eviction?
- Pod eviction in Kubernetes is the process of removing a pod from a node—either temporarily or permanently—due to certain conditions. The goal is to maintain cluster health, ensure resource availability, or comply with scheduling policies.

- Types of Pod Evictions 1. Manual Eviction 2. Automatic Eviction

- Manual Eviction: You explicitly request to evict a pod.
    kubectl evict pod-name --namespace=your-namespace.

- Kubernetes checks PodDisruptionBudgets (PDBs) before eviction if defined.

- Automatic Eviction: Triggered by the kubelet or scheduler based on node or pod conditions.
- Common Reasons:
    * Node pressure (e.g., memory, disk)
    * Node unavailability
    * Node drain/cordon
    * Taints

## Key Kubernetes Objects to Monitor:

| Layer                 | What to Monitor
----------------------------------------------------------------------
| **Cluster**           | Node health, CPU/memory usage, disk, network
| **Pods/Containers**   | Uptime, resource usage, restarts, logs
| **Applications**      | Custom metrics, response times, error rates
| **Control Plane**     | API server, etcd, controller-manager, scheduler
| **Networking**        | Service availability, DNS, ingress/egress traffic
---------------------------------------------------------------------------
## What is Kubernetes RBAC (Role-Based Access Control)?
Kubernetes RBAC is a method of controlling access to Kubernetes resources based on user roles and permissions.
## What are Kubernetes network policies?Act like firewalls.
Kubernetes network policies are rules that control the flow of network traffic between pods and services within a Kubernetes cluster.Without Network Policies, many Kubernetes distributions allow all Pod-to-Pod traffic by default.
## What are the best practices for Kubernetes cluster security?
Best practices for Kubernetes cluster security include:
    * Implementing Role-Based Access Control (RBAC)
    * Using network policies to control traffic within the cluster
    * Restricting external access to cluster components and API servers
    * Implementing secured node access and communication between nodes in the cluster
## What are the best practices for Kubernetes performance optimization?
Best practices for Kubernetes performance optimization include:
    * Setting resource limits and requests to ensure adequate resources for the application
    * Using horizontal and vertical pod autoscaling
    * Optimizing container images for size and performance
    * Monitoring and tuning system and application performance

## What is Kubernetes Istio?
Kubernetes Istio is an open-source service mesh that provides traffic management, observability, and security for microservices-based applications.

## What is Kubernetes service mesh?
Kubernetes service mesh is a dedicated infrastructure layer for managing service-to-service communication within a Kubernetes cluster.

## Service Account
A Service Account in Kubernetes is used to provide an identity for processes running in a Pod. Service Accounts are used for API authentication and access control.
Use Cases: Service accounts are used when you want to assign specific roles or permissions to your pods to interact with the Kubernetes API or other services.
How It Works: When you create a service account, Kubernetes automatically generates a token that is associated with the account. This token is mounted into the Pod's filesystem, allowing the pod to authenticate and authorize requests to the Kubernetes API. 

## CrashLoopBackOff Error
A CrashLoopBackOff is an error that occurs when a pod in Kubernetes repeatedly crashes or fails to start within a certain period of time. It indicates that Kubernetes has tried to start the container multiple times but failed.
**Common Causes:**
Misconfigured environment variables.
Application crashes due to bugs.
Insufficient resources (memory or CPU).
Wrong image or missing dependencies like Database unavailable
Wrong startup command
**How to Debug:**
Check the logs using kubectl logs <pod-name>.
kubectl logs pod-name --previous
Inspect the pod’s events with kubectl describe pod <pod-name>.
## ImagePullBackOff
An ImagePullBackOff error means that our Kubernetes cluster cannot download the container image specified for a pod. The BackOff part means Kubernetes has failed multiple times and is waiting before trying again, with an increasing exponential delay capped at 5 minutes.
**Common causes:**
Typo in Image Name or Tag
Missing Private Registry Credentials
Network Firewalls or Proxy Restrictions
**How to Debug:**
kubectl describe pod
Look at--> Events: FailedScheduling or ImagePullBackOff or FailedMount
## OOMKilled
The OOMKilled error in Kubernetes indicates that a container or pod has been forcefully terminated because it ran out of memory, usually returning Exit Code 137. This happens when the container exceeds its strictly allocated resource limits or the underlying node completely runs out of physical RAM
**Cause**
Inspect Live Memory Metric:
kubectl top pod <pod-name> --containers
Check limits: kubectl describe pod
**Check**
kubectl describe pod <pod-name> -n <namespace>
Look at the Last State or State section in the output. 
Reason: OOMKilledExit Code: 137
## Pod stuck in pending:
**Common reasons:**
Insufficient CPU
Insufficient memory
Node taints
PVC unavailable
**Check:**
kubectl describe pod mypod
## Service Not Reaching Pods
Usually: Service selector != Pod labels
**Check:** 
kubectl get svc
kubectl get endpoints
kubectl get pods --show-labels
If endpoints are empty: The Service selector probably doesn't match Pod labels.
## Pod Can't Reach Another Service
**Potential causes:**
DNS issue
Network Policy
Service misconfiguration
Application listening on wrong port
**Check:**
nslookup service-name
curl service-name
## DNS Issue
kubectl exec -it pod-name -- sh
**Verify:**
env
ps
netstat -tulpn
nslookup kubernetes.default or dig backend --> If DNS fails:CoreDNS issue or Network issue
84.  Labels and Selector
Labels: Key-value pairs attached to Kubernetes objects to organize and select resources.
Label Selectors: Mechanisms to filter and select resources based on their labels.
Types of Label Selectors:
Equality-based Selectors: Match an exact value for a label. Example: app=nginx
Set-based Selectors: Match a label value from a set of possible values.
Example: env in (production, staging) selects resources that have the label env set to either production or staging.
Field Selectors: Used to filter resources based on specific fields other than labels, like the pod name or the pod's phase. Eg: to list only Pods in the "Running" phase, you can use:  kubectl get pods --field-selector status.phase=Running
85. Where does PV (Persistent Volume) exist in Kubernetes?
Persistent Volumes (PV) are a cluster-wide resource in Kubernetes that are backed by physical storage systems such as NFS, AWS EBS, or GCE persistent disks. They are not bound to any specific namespace but exist at the cluster level. When a Persistent Volume Claim (PVC) is made, it requests a PV from the cluster.

51. Linux:
    * top — Displays real-time processes, CPU, and memory usage.

    * ps — to identify a resource-hungry process.Shows running processes in snapshot form.

    * netstat — Lists network connections, routing tables, and interface stats (though often replaced by ss).

    * ss — Modern replacement for netstat, faster and more detailed socket statistics.

    * df -h — Displays disk space usage in human-readable format.

    * du -sh — Summarizes disk usage of a directory.

    * free -m — Shows memory usage in megabytes.

    * systemctl — Controls systemd services (start, stop, enable, status).

    * journalctl — To debug services.Views logs collected by systemd.

    * grep — Searches text using patterns. Essential for analyzing logs or filtering output

    * awk — A powerful text-processing and pattern-scanning language.Essential for analyzing logs or filtering output

    * sed — Stream editor for modifying text in pipelines.Essential for analyzing logs or filtering output

    * curl — for testing APIs or downloading files.Transfers data from or to a server, supports many protocols (HTTP, FTP, etc.).

52. Git:

    * git clone — Copies a remote repository to your local machine.

    * git pull — Fetches changes from a remote repo and merges them into your current branch.

    * git push — Sends your local commits to the remote repository.

    * git fetch — Downloads changes from the remote but doesn’t merge them automatically.

    * git merge — Combines changes from one branch into another, preserving history.

    * git rebase — Reapplies commits on top of another branch, creating a cleaner linear history.

    * git stash — Temporarily saves uncommitted changes so you can switch branches or pull updates safely.

    * git cherry-pick — Applies a specific commit from one branch onto another.

    * Git Flow — A branching model that defines roles for branches like develop, feature, release, and hotfix.

    * Pull Request process — A collaborative workflow where contributors propose changes, get reviews, and merge into the main branch.
    
    * git branch -r --> List remote branches,  git branch -a --> List all branches (local + remote), Delete a branch --> git branch -d branch-name

    * git switch -c or 	git checkout -b --> Creates and switches to a new branch


