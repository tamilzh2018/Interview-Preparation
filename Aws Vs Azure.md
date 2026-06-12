If you're coming from AWS and want the Azure equivalent, the mapping is often **similar in function but not always a 1:1 service match** because Azure organizes networking, identity, and governance differently.

## Networking

| AWS                    | Azure Equivalent                       | Purpose                             |
| ---------------------- | -------------------------------------- | ----------------------------------- |
| Amazon VPC             | Azure Virtual Network (VNet)           | Private network in the cloud        |
| Internet Gateway (IGW) | Public IP + Azure VNet Internet Access | Internet connectivity for resources |
| Route Table            | Azure Route Table                      | Custom routing                      |
| NAT Gateway            | Azure NAT Gateway                      | Outbound internet access            |
| Security Group (SG)    | Network Security Group (NSG)           | Stateful firewall rules             |
| Network ACL            | NSG / Azure Firewall                   | Subnet-level filtering              |
| Transit Gateway        | Azure Virtual WAN                      | Hub-and-spoke connectivity          |
| VPC Peering            | VNet Peering                           | Connect virtual networks            |
| Direct Connect         | Azure ExpressRoute                     | Dedicated private connection        |
| VPN Gateway            | Azure VPN Gateway                      | IPSec VPN                           |
| Elastic IP             | Public IP Address                      | Static public IP                    |
| Gateway Endpoint       | Service Endpoint                       | Private connection over internet
| Interface Endpoint     | Private Endpoint                       | Private link

## Load Balancing & Traffic Management

| AWS                             | Azure Equivalent                    | Purpose                                 |
| ------------------------------- | ----------------------------------- | --------------------------------------- |
| ALB (Application Load Balancer) | Azure Application Gateway           | Layer 7 HTTP/HTTPS routing              |
| NLB (Network Load Balancer)     | Azure Load Balancer                 | Layer 4 TCP/UDP balancing               |
| Gateway Load Balancer           | Azure Gateway Load Balancer         | Service insertion/firewalls             |
| Route 53                        | Azure DNS                           | DNS management                          |
| Route 53 Health Checks          | Azure Traffic Manager Health Probes | Endpoint monitoring                     |
| Global Accelerator              | Azure Front Door                    | Global traffic routing and acceleration |
| CloudFront                      | Azure Front Door / Azure CDN        | CDN                                     |

---

## Identity & Access

| AWS        | Azure Equivalent                     | Purpose                        |
| ---------- | ------------------------------------ | ------------------------------ |
| IAM        | Microsoft Entra ID + Azure RBAC      | Authentication & authorization |
| IAM User   | Entra User                           | User identity                  |
| IAM Group  | Entra Group                          | Group management               |
| IAM Role   | Managed Identity / Service Principal | Workload identity              |
| IAM Policy | Azure RBAC Role / Custom Role        | Permissions                    |
| STS(Security Token Service)        | Managed Identity Tokens              | Temporary credentials          |
| Cognito    | Microsoft Entra External ID          | Customer authentication        |

**Important:** AWS IAM and Azure identity are structured differently.

* AWS → IAM is the primary identity service.
* Azure → Entra ID is the primary identity provider, while Azure RBAC controls resource permissions.

---

## Governance & Multi-Account Management

| AWS                          | Azure Equivalent             | Purpose                         |
| ---------------------------- | ---------------------------- | ------------------------------- |
| Organizations                | Azure Management Groups      | Multi-subscription governance   |
| Organizational Unit (OU)     | Management Group             | Hierarchical grouping           |
| Control Tower                | Azure Landing Zones          | Enterprise governance framework |
| Service Control Policy (SCP) | Azure Policy                 | Guardrails                      |
| AWS Config                   | Azure Policy                 | Compliance monitoring           |
| CloudTrail                   | Azure Activity Log           | Audit trail                     |
| Security Hub                 | Microsoft Defender for Cloud | Security posture management     |

### Hierarchy Comparison

**AWS**

```
Organization
 └── OU
      └── Account
```

**Azure**

```
Tenant
 └── Management Group
      └── Subscription
           └── Resource Group
                └── Resources
```

---

## Compute

| AWS                | Azure Equivalent                  |
| ------------------ | --------------------------------- |
| EC2                | Azure Virtual Machines            |
| Auto Scaling Group | Virtual Machine Scale Sets (VMSS) |
| AMI                | Azure Image                       |
| Launch Template    | VM Image + VMSS Template          |
| ECS                | Azure Container Apps / AKS        |
| EKS                | Azure Kubernetes Service          |
| Lambda             | Azure Functions                   |
| Elastic Beanstalk  | Azure App Service                 |

---

## Storage

| AWS             | Azure Equivalent      |
| --------------- | --------------------- |
| S3              | Azure Blob Storage    |
| EBS             | Azure Managed Disks   |
| EFS             | Azure Files           |
| FSx             | Azure NetApp Files    |
| Storage Gateway | Azure File Sync       |
| Glacier         | Azure Archive Storage |

---

## Database

| AWS               | Azure Equivalent                             |
| ----------------- | -------------------------------------------- |
| RDS               | Azure SQL Database / Azure Database Services |
| Aurora            | Azure SQL Database Hyperscale                |
| DynamoDB          | Azure Cosmos DB                              |
| ElastiCache Redis | Azure Cache for Redis                        |
| Redshift          | Azure Synapse Analytics                      |
| Neptune           | Cosmos DB Gremlin API                        |
| DocumentDB        | Cosmos DB                                    |

---

## Integration & Messaging

| AWS            | Azure Equivalent                        |
| -------------- | --------------------------------------- |
| API Gateway    | Azure API Management                    |
| SNS            | Azure Event Grid                        |
| SQS            | Azure Queue Storage / Service Bus Queue |
| MQ             | Azure Service Bus                       |
| EventBridge    | Azure Event Grid                        |
| Kinesis        | Azure Event Hubs                        |
| Step Functions | Azure Logic Apps / Durable Functions    |

---

## Monitoring & Operations

| AWS             | Azure Equivalent     |
| --------------- | -------------------- |
| CloudWatch      | Azure Monitor        |
| CloudWatch Logs | Log Analytics        |
| X-Ray           | Application Insights |
| Systems Manager | Azure Automation     |
| Trusted Advisor | Azure Advisor        |

---

## Security

| AWS             | Azure Equivalent               |
| --------------- | ------------------------------ |
| KMS             | Azure Key Vault                |
| Secrets Manager | Azure Key Vault Secrets        |
| WAF             | Azure Web Application Firewall |
| Shield          | Azure DDoS Protection          |
| Inspector       | Microsoft Defender for Cloud   |
| GuardDuty       | Microsoft Defender for Cloud   |

---

## Common Architecture Mapping

A typical AWS architecture:

```
Internet Gateway
      ↓
ALB
      ↓
EC2 Auto Scaling Group
      ↓
RDS
```

Azure equivalent:

```
Public IP
      ↓
Application Gateway
      ↓
VM Scale Set
      ↓
Azure SQL Database
```

### Quick Cheat Sheet (Most Asked in Interviews)

| AWS                | Azure                            |
| ------------------ | -------------------------------- |
| IAM                | Entra ID + RBAC                  |
| Organizations      | Management Groups                |
| Control Tower      | Landing Zones                    |
| SCP                | Azure Policy                     |
| VPC                | VNet                             |
| Internet Gateway   | Public IP + VNet Internet Access |
| Route Table        | Route Table                      |
| ALB                | Application Gateway              |
| NLB                | Load Balancer                    |
| API Gateway        | API Management                   |
| CloudWatch         | Azure Monitor                    |
| CloudTrail         | Activity Log                     |
| Lambda             | Azure Functions                  |
| EKS                | AKS                              |
| S3                 | Blob Storage                     |
| RDS                | Azure SQL Database               |
| DynamoDB           | Cosmos DB                        |
| KMS                | Key Vault                        |
| Route 53           | Azure DNS                        |
| Global Accelerator | Front Door                       |

For cloud architects, the biggest conceptual differences are usually:

1. **AWS Account ↔ Azure Subscription**
2. **AWS Organizations ↔ Azure Management Groups**
3. **AWS IAM ↔ Entra ID + RBAC**
4. **AWS Control Tower ↔ Azure Landing Zones**
5. **AWS ALB/NLB ↔ Azure Application Gateway/Load Balancer**.
