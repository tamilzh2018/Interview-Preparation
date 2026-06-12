# 1. What is Terraform?

Terraform is an Infrastructure as Code (IaC) tool created by HashiCorp.

Instead of manually creating servers, databases, networks, etc., you write code and Terraform creates them for you.

Example:

resource "aws_instance" "web" {
  ami           = "ami-123456"
  instance_type = "t2.micro"
}

Terraform can create:

* Virtual Machines
* Databases
* Networks
* Kubernetes Clusters
* DNS Records
* Cloud Resources

on providers like Amazon Web Services, Microsoft Azure, and Google Cloud.

# 2. Core Concepts (Must Know)
Using Terraform Version 1.15.x

## Provider

A provider is the platform Terraform talks to.Without a provider, Terraform doesn't know where to create resources.

Example:


provider "aws" {
  region = "us-east-1"
}

Popular providers:

* AWS
* Azure
* Google Cloud
* Kubernetes
* GitHub
**Provider Aliases**
Useful when using multiple AWS regions or accounts.
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}
**Use:**
resource "aws_instance" "west_server" {
  provider = aws.west

  ami           = "ami-123"
  instance_type = "t2.micro"
}

## Resource

A resource is anything Terraform creates.

Example:

resource "aws_s3_bucket" "demo" {
  bucket = "my-demo-bucket"
}

Resource structure:

resource "<type>" "<name>" {
}

Example:

resource "aws_instance" "web" {
}

* Type = aws_instance
* Name = web

## State File
Terraform state is a mapping between Terraform configuration and real-world infrastructure.
Terraform stores information in:

terraform.tfstate

State file contains:

* What Terraform created
* Resource IDs
* Current infrastructure status

Without state Terraform cannot track resources.
**Best practice:**

Store state remotely (e.g., in an S3 bucket with locking).
Encrypt state because it may contain secrets.
Enable Versioning.
Access control.
## Terraform Workflow

### Initialize

terraform init-->Downloads providers.

### Validate

terraform validate --> Checks syntax issue.

### Plan

terraform plan-->Shows what will be created.
**Terraform:**

* Reads configuration files.
* Loads current state.
* Queries providers for actual infrastructure.
* Compares desired state vs current state.
* Generates an execution plan.

No changes are made during plan.
### Apply

terraform apply-->Creates infrastructure.
 
### Destroy
terraform destroy-->Deletes infrastructure.
 
# 3. Variables

Variables--> Used to receive input values from users, .tfvars files, environment variables, or modules. to make code reusable.

variable "instance_type" {
  default = "t2.micro"
}

Use: instance_type = var.instance_type

Pass value: terraform apply -var="instance_type=t3.medium"

# 4. Outputs

Outputs are used to display values after Terraform creates or updates infrastructure.

output "instance_ip" {
  value = aws_instance.web.public_ip
}

Result: instance_ip = 54.x.x.x

# 5. Data Sources -->Read existing resources. 
A data source allows Terraform to read information about existing resources without creating or managing them.

data "aws_ami" "latest" {
  most_recent = true
}

Use when resource already exists.

# 6. Local Values

Locals-->Used to define internal values derived from variables, resources, or expressions to avoid repeating logic.Reduce repetition.

variable "env" {
  default = "dev"
}

locals {
  bucket_name = "app-${var.env}-bucket"
}

Use:
bucket = local.bucket_name

# 7. Expressions

Terraform supports logic.

### Conditional

instance_type = var.env == "prod" ? "t3.large" : "t2.micro"

### String Interpolation

"${var.project}-server"

Modern syntax: "${var.project}"

or simply
var.project

# 8. Functions

Built-in helper functions.

**Examples:**

upper("terraform")

length(var.list)

join(",", var.names)

**Useful functions:**
* upper()
* lower()
* length()
* join()
* split()
* lookup()
* merge()
# 9. Modules (Very Important)

Modules are reusable Terraform code.Instead of writing the same resources repeatedly, you create a module once and reuse it. Root Module--> The configuration directory where you run 'terraform apply'.Child Module -->A module called by another module(inside module directory).

Think:
* Function in programming
* Reusable infrastructure template

Structure:

modules/
 └── ec2/
      main.tf
      variables.tf
      outputs.tf

Call module:

module "webserver" {
  source = "./modules/ec2"
}

Benefits:

* Reuse
* Standardization
* Easier maintenance
## How do you version Terraform modules?
Ex:
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.0"
}
**Best practice:**
* Pin versions.
* Follow semantic versioning.
* Test upgrades in lower environments first.
# 10. Dependency Management

Terraform automatically builds dependency graph.

Example:

resource "aws_security_group" "sg" {
}

resource "aws_instance" "web" {
  security_groups = [aws_security_group.sg.name]
}

Terraform knows:

Security Group
      ↓
EC2 Instance

Explicit dependency:

depends_on = [
  aws_security_group.sg
]

# 11. Remote State

Do not store state locally in teams.

Store in:
* S3
* Azure Storage
* GCS
Example:

terraform {
  backend "s3" {
    bucket = "terraform-state"
    key    = "prod.tfstate"
    region = "us-east-1"
  }
}

Benefits:

* Shared state
* Backup
* Team collaboration

# 12. Workspaces
Workspaces allow you to use the same Terraform configuration with different state files to manage multiple environments.Each workspace has its own state, so resources are tracked separately.

terraform workspace new dev
terraform workspace new prod

Switch:

terraform workspace select prod

Useful for:

* dev
* qa
* staging
* prod
**Use cautiously:**

* Good for simple environments.
* Large organizations usually prefer separate state backends.

# 13. Provisioners
Provisioners allow Terraform to execute scripts or commands on local machines or remote resources after creation (or before destruction).
* Run commands after resource creation /before deletion.

resource "aws_instance" "web" {
  ami           = "ami-xxxxx"
  instance_type = "t3.micro"

  provisioner "remote-exec" {
    inline = [
      "sudo yum update -y",
      "sudo systemctl start nginx"
    ]
  }
}

Types:

* local-exec
* remote-exec
# Why are Provisioners Discouraged?
* Terraform Is Meant for Declarative Infrastructure
    Terraform knows: What exists, What should exist,How to reconcile differences
    Provisioners introduce imperative actions: bash commands like install package, copy
    Terraform cannot reliably track the resulting state.
* Not Idempotent --> Terraform expects repeated runs to be safe. ex:First run succeeds.Second run may fail:This breaks idempotency.
* Failure Recovery Is Difficult--> EC2 created successfully-->Provisioner starts-->Script fails
  Terraform may mark the resource as failed even though the VM already exists.Creating operational confusion.
* Requires Network Connectivity--> Remote access ssh/winrm
* instead of we can use Configuration Management Tools.like Ansible
* only use provisioners for edge cases where no native provider or better automation mechanism exists.

# 14. Lifecycle Rules

Control resource behavior.

lifecycle {
  prevent_destroy = true
}

Common:
* prevent_destroy
* create_before_destroy
* ignore_changes

# 15. Dynamic Blocks

Creates multiple nested configuration blocks inside one resource using a loop.

Example:

dynamic "ingress" {
  for_each = var.ports

  content {
    from_port = ingress.value
    to_port   = ingress.value
  }
}

Useful for large configurations.

| Part     | Meaning           |
| -------- | ----------------- |
| dynamic  | Terraform keyword |
| ingress  | Block to generate |
| for_each | Loop              |
| content  | Actual block body |

# 16. Meta Arguments

Special Terraform arguments.

### count
Used to create multiple Identical resources. Examples: 3 EC2 instances, 2 NAT gateways

resource "aws_instance" "web" {
  count = 3

  ami           = "ami-123"
  instance_type = "t2.micro"

  tags = {
    Name = "server-${count.index}"
  }
}

### for_each
Used to create multiple Unique resources. Examples: Multiple IAM users, S3 buckets, Different EC2 sizes per environment, Security groups from a map

for_each = toset(["dev","qa","prod"])-->Creates one resource per item.

resource "aws_instance" "web" {
  for_each = toset(["dev", "qa", "prod"])

  ami           = "ami-123"
  instance_type = "t2.micro"

  tags = {
    Name = each.value
  }
}

**Using a Map with for_each**

variable "instances" {
  default = {
    dev  = "t2.micro"
    qa   = "t2.small"
    prod = "t3.large"
  }
}

resource "aws_instance" "web" {
  for_each = var.instances

  ami           = "ami-123"
  instance_type = each.value

  tags = {
    Name = each.key
  }
}

| Feature                 | count                 | for_each                                |
| ----------------------- | --------------------- | --------------------------------------- |
| Uses                    | Number                | Map or Set                              |
| Reference               | Index (`count.index`) | Key (`each.key`) / Value (`each.value`) |
| Best for                | Identical resources   | Unique resources                        |
| Resource tracking       | By numeric index      | By key                                  |
| Safer when items change | ❌ No                 | ✅ Yes                                   |

* count creates resources using numeric indexes (0,1,2...).
* for_each creates resources using keys from a map or set.
* for_each is preferred when resources have unique identities because Terraform tracks them by key, reducing unwanted recreation when items are added or removed.

### depends_on

depends_on = []-->Manual dependency.

# 17. Terraform Import

Adds existing resource into state file.Suppose an EC2 instance already exists in AWS but terraform is not managing it yet. You can import it into the Terraform state.

Example:

terraform import aws_instance.web i-123456

Terraform starts managing existing infrastructure.

resource "aws_s3_bucket" "logs" {
  bucket = "my-existing-bucket"
}

import {
  to = aws_s3_bucket.logs  -->Terraform resource address
  id = "my-existing-bucket" -->Existing resource identifier in the provider
}
or 

import block  and terraform plan -generate-config-out=generated.tf

## Removes resource from state without deleting infrastructure: 
terraform state rm resource_type.name
## Removed Block
Tells Terraform a resource was intentionally removed from configuration.
removed {
  from = aws_instance.old
}
Useful during refactoring.

## Rename the resources
moved block--> Used when renaming resources.
**before:**
resource "aws_instance" "old" {}
**after:**
resource "aws_instance" "new" {}

moved {
  from = aws_instance.old
  to   = aws_instance.new
}
Avoids destroy-and-recreate.

## Validates infrastructure conditions.
check "instance_running" {
  assert {
    condition     = true
    error_message = "Instance is not running"
  }
}

# 18. Terraform Cloud
Managed Terraform platform from HashiCorp.

Features:
* Remote state
* CI/CD
* Policy enforcement
* Team collaboration

# 19. Advanced Concepts

## State Locking

Prevents multiple users modifying state simultaneously.

Commonly used with:

* S3 + DynamoDB (legacy pattern)
* Terraform Cloud

## Drift Detection

Drift occurs when infrastructure is modified outside Terraform.
**Detection:**
terraform plan -->Terraform detects differences.

**Remediation:**
Import unmanaged resources.
Revert manual changes.
Enforce IaC-only modifications.

## Policy as Code

Govern infrastructure rules.

Examples:

* Allowed regions
* Required tags
* Security standards

Tools:

* Sentinel
* OPA

## How do you structure Terraform code for large enterprises?Multi-Environment Architecture

Structure:

terraform/
├── modules/
│   ├── vpc/
│   ├── eks/
│   └── rds/
├── environments/
│   ├── dev/
│   ├── qa/
│   └── prod/

Principles:

* Reusable modules.
* Environment separation.
* CI/CD driven deployments.
* Remote state per environment.

## How do you manage secrets in Terraform?
Use:

Secret managers.Examples:AWS Secrets Manager,Azure Key Vault
Environment variables.
CI/CD secret stores.

Mark outputs as sensitive:
output "db_password" {
  value     = var.password
  sensitive = true
}

## How would you implement a Terraform CI/CD pipeline?
Git Push
   ↓
terraform fmt  --> standarized to terraform format.
↓
terraform validate --> syntax validation
↓
Security Scan -->tools: checkov or tfsec --> ex: Open security groups (0.0.0.0/0),Unencrypted storage, Missing IAM controls, secret stored
↓
terraform plan -out=tfplan 
↓
Manual Approval  --> Review:Resource creation/deletion, Unexpected changes
↓
terraform apply

I treat Terraform like application code. I enforce formatting, validation, security scanning, plan reviews, module testing, and automated deployment validation through CI/CD before any production apply.

## How do you manage multiple AWS accounts with Terraform?
Options:

Provider aliases.
AssumeRole.
Separate state per account.

**Example:**
provider "aws" {
  alias  = "prod"
  region = "ap-south-1"

  assume_role {
    role_arn = "arn:aws:iam::123456789012:role/TerraformRole"
  }
}

## Production deployment failed halfway through and Terraform state is inconsistent. How do you recover? 
I will focus on state recovery rather than rebuilding production resources.

* Stop further applies.
* Backup state immediately.
* Compare actual infrastructure vs state.
Run:
terraform state list
terraform state show
terraform plan
* Import missing resources if required.
* Remove invalid state entries if necessary.
* Re-run plan until it is clean.
* Apply through CI/CD after validation.
# What happens if Terraform state is lost?
* If your Terraform state file (terraform.tfstate) is lost or deleted, Terraform loses its memory. The state file is the single source of truth that maps your code to the actual resources running in the cloud. Without it, Terraform has no idea what infrastructure exists, what it is named, or how it is configured.

* Your real infrastructure is still running completely fine in AWS, Azure, or GCP; Terraform has just forgotten about it.

**Step 1: Check for Backups (The Easiest Way)**
We are storing our state file in a remote backend for safety:

* S3 / GCS Buckets: If you enabled Bucket Versioning on your state bucket, simply look at the file history, find the version from an hour ago, and restore it.

* Terraform Cloud / Enterprise: These platforms automatically keep a historical ledger of every state change. You can roll back to the previous state with a single click.

* Local Backups: If you were running Terraform locally, look for a terraform.tfstate.backup file in your directory.

**Step 3: Use Bulk Import Tools**
* If the state is truly gone and no backups exist,If you have hundreds of resources to recover, doing it manually is brutal. You can leverage modern tools to automate the reconstruction:

* Terraform import blocks: In newer versions of Terraform, you can write import blocks directly into your code and run terraform plan -generate-config-out=generated.tf to bulk-import resources.

* Former2 or Terraformer: These are open-source CLI tools that scan your actual cloud provider account and automatically generate both the Terraform code and the corresponding state file for you.

# You have a Terraform state file corrupted — how do you recover?
* Stop All Terraform Operations --> terraform apply
* Identify the Problem --> terraform state list --> look for: Missing resources, Parsing errors,Backend corruption
* Restore Backup from versioning --> Restore the previous known-good state.
* Compare Reality vs State --> Inspect actual infrastructure: terraform plan --> What exists in cloud, What exists in state, What is missing
* Rebuild State If Needed --> Import missed resources,Remove invalid entries:terraform state rm aws_instance.web,Move entries from state: terraform state mv

My first priority is preserving infrastructure rather than preserving the state file. I back up the current state, restore from versioned backups if available, reconcile actual infrastructure with state using imports or state commands, and verify consistency with repeated plans before allowing any apply.

# A teammate ran terraform apply directly on production — how do you prevent this in the future?
**Determine:**
What changed?
Was it approved?
Did state remain consistent?
**Execute:**to validate current state.
terraform plan
**Long-Term Prevention**
* Remove Production Permissions --> Using IAM roles and Block local applies entirely.
* Use Protected Branches 
* Enforce Remote Execution -->Only CICD pipeline performs production applies after reviewed.
* Audit and Monitoring --> logs: Who applied, When,What changed--> Through: CloudTrail,CI/CD audit log
## How do you manage Terraform state securely?
Securing your Terraform state file (`terraform.tfstate`) is one of the most critical security practices in DevSecOps. Because the state file maps your code to real-world resources, it contains **everything** about your environment—including plain-text secrets, database passwords, private keys, and IAM credentials.

Always configure a **Remote Backend** (like Amazon S3, Azure Blob Storage, Google Cloud Storage, or Terraform Cloud) in your root module.

## 2. Secure the Storage Backend (At Rest and In Transit)

Your remote storage backend must be locked down with the same rigidity as a production database.

### Encryption

* **Enforce Encryption in Transit:** Block any non-HTTPS requests to your state bucket. For an AWS S3 backend, enforce this via a bucket policy requiring `aws:SecureTransport`.
* **Enforce Encryption at Rest:** Enable Server-Side Encryption (SSE) on the bucket. Use a Customer Managed Key (CMK) via a service like AWS KMS so you can audit exactly who and what is decrypting the state file.

### Access Control (Least Privilege)

* **Dedicated Accounts:** Store your state files in a isolated, dedicated security or tooling AWS account, completely separate from your actual workloads.
* **IAM Policies:** Restrict bucket access strictly to your CI/CD runners (e.g., GitHub Actions, GitLab CI) and a tightly controlled break-glass group of senior engineers.
* **Block Public Access:** Explicitly enable "Block Public Access" settings on the storage bucket to eliminate the risk of a misconfigured bucket ACL exposing the file to the internet.

## 3. Implement State Locking

When multiple engineers or automated pipelines work on the same infrastructure, there is a risk of concurrent execution. If two people run `terraform apply` at the same time, they will corrupt the state file.

* Use a backend that supports **State Locking**.

## 4. Protect Against Accidental Deletion
A secured state file is useless if it is permanently deleted. You must ensure business continuity through data resilience.

* **Enable Bucket Versioning:** If a state file is accidentally corrupted or overwritten, versioning allows you to instantly roll back to the last known good state.
* **Enable MFA Delete:** Require Multi-Factor Authentication to permanently delete any older versions of the state file.
* **Use Soft Delete / Object Locks:** Implement compliance features like AWS S3 Object Lock in compliance mode, which legally prevents anyone (including the root account owner) from deleting the state file until a predetermined retention period has passed.

## A Typical Secure AWS Backend Configuration

Here is how a highly secure backend block looks in practice:
**Important Prerequisite: S3 Object Lock enabled at bucket creation time.**
AWS introduced S3 Conditional Writes, which forces S3 to check whether an object already exists before completing a write request. HashiCorp leveraged this capability to build S3 Native State Locking, completely eliminating the need for a DynamoDB table.

terraform {
  backend "s3" {
    bucket         = "my-company-terraform-state-prod"
    key            = "environments/prod/terraform.tfstate"
    region         = "us-east-1"
    
    # Enables State Locking
    # dynamodb_table = "terraform-state-locks"
    use_lockfile = true
    
    # Enforces Encryption
    encrypt        = true
    kms_key_id     = "arn:aws:kms:us-east-1:111122223333:key/your-custom-key-id"
  }
}

## How do you manage multiple environments?
Managing multiple environments (e.g., Development, Staging, and Production) is one of the most critical aspects of using Terraform at scale. You want to ensure that your environments are **isolated** (so a change in Dev never accidentally breaks Prod) but **consistent** (so Prod looks exactly like the Staging environment you just tested).

There are two industry-standard approaches to managing environments in Terraform, along with a hybrid approach using third-party tools.

## Approach 1: The Directory-Based Structure (Recommended)

In this approach, you separate your environments using distinct physical folders. You write your infrastructure code as a reusable **Module**, and then call that module from within each environment's directory.

### The File Layout

├── modules/
│   └── compute_and_network/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── environments/
    ├── dev/
    │   ├── main.tf          # Calls the module with dev variables
    │   ├── backend.tf       # Points to dev S3 bucket / state file
    │   └── terraform.tfvars # e.g., instance_type = "t3.micro"
    └── prod/
        ├── main.tf          # Calls the same module
        ├── backend.tf       # Points to prod S3 bucket / state file
        └── terraform.tfvars # e.g., instance_type = "m5.large"

### How it works:

Inside `environments/prod/main.tf`, you instantiate the module:

module "infrastructure" {
  source        = "../../modules/compute_and_network"
  environment   = "production"
  instance_type = "m5.large"
}

### Why it’s great:

* **Strict Isolation:** Each environment has its own independent state file and its own backend configuration.
* **Blast Radius Reduction:** Running `terraform apply` in the `dev/` directory cannot touch production resources because it physically cannot access the production state.
* **Version Control:** You can test new infrastructure code by pointing the Dev directory to a new branch or version of your module while keeping Prod pinned to an older, stable version.

## Approach 2: Terraform Workspaces (The Native Approach)

Terraform has a built-in feature called **Workspaces**. Instead of creating multiple directories, you use a single directory of configuration files, and Terraform creates isolated state files under the hood for each workspace.

### The Workflow:

bash
# Create and switch to a dev workspace
terraform workspace new dev

# Create and switch to a prod workspace
terraform workspace new prod

# List your workspaces
terraform workspace list

### How it works in code:

You use the `terraform.workspace` variable to dynamically change values based on which workspace is currently active:

resource "aws_instance" "app" {
  ami           = "ami-0c55b159cbfafe1f0"
  # If workspace is prod, use m5.large, otherwise use t3.micro
  instance_type = terraform.workspace == "prod" ? "m5.large" : "t3.micro"

  tags = {
    Name = "app-server-${terraform.workspace}"
  }
}

### Why it’s great (and its limitations):

* **No Code Duplication:** You maintain exactly one set of files.
* **The Catch:** It relies heavily on complex ternary operators and conditional logic in your code. It is also easy to accidentally run `terraform apply` in the wrong workspace if you forget to run `terraform workspace select` first.
* *Best Practice Note:* HashiCorp recommends using Workspaces primarily when environments share the same lifecycle (e.g., testing feature branches), rather than separating permanent environments like Dev and Prod.

## Approach 3: The Terragrunt Wrapper (Advanced Production Scale)

As infrastructure grows, the Directory-Based approach can still result in duplicated backend settings and provider blocks. To solve this, many enterprise teams use **Terragrunt**, a thin open-source wrapper for Terraform.

Terragrunt allows you to define your backend configurations and provider versions **once** in a root file, and dynamically inherit them down into your environment subdirectories. It enforces a strict "DRY" (Don't Repeat Yourself) architecture.

## Summary: Which should you choose?

| Metric | Directory-Based | Terraform Workspaces | Terragrunt |
| --- | --- | --- | --- |
| **State Isolation** | Complete (Separate Backends) | Complete (Managed by TF) | Complete (Managed by Terragrunt) |
| **Blast Radius** | Low (Very Safe) | Medium (Risk of wrong active workspace) | Low (Very Safe) |
| **Code Complexity** | Low (Standard Modules) | High (Lots of conditional code) | Medium (Requires learning Terragrunt) |
| **Best Used For** | Multi-account, distinct Dev/Prod setups | Quick staging, feature branching, identical environments | Massive, multi-account enterprise infrastructure |

# Recommended Learning Path (Beginner → Expert)

### Week 1: Basics

* Install Terraform
* Providers
* Resources
* Variables
* Outputs
* State File
* init / plan / apply

### Week 2: Intermediate

* Data Sources
* Locals
* Functions
* Expressions
* count
* for_each

### Week 3: Advanced

* Modules
* Remote State
* Workspaces
* Lifecycle
* Dynamic Blocks
* Import

### Week 4: Production Level

* CI/CD Integration
* Terraform Cloud
* State Locking
* Drift Detection
* Policy as Code
* Multi-account AWS architecture

A strong practical goal is: **Build a complete AWS environment (VPC → Subnets → Security Groups → EC2 → Load Balancer → RDS) entirely with Terraform.** That project covers most concepts used in real-world DevOps and cloud engineering.
