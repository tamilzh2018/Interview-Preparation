AWS region:  A region is a cluster of data centres, each region has many availability zones (usually 3, min is 3, max is 6)

AWS Availability Zone: Data centres.
•         Each availability zone (AZ) is one or more discrete data centres with redundant power, networking, and connectivity.
•         They’re separate from each other, so that they’re isolated from disasters
•         They’re connected with high bandwidth, ultra-low latency networking

AWS Edge Locations/Point of Presence: Small Data Centres, actually used to deliver the content to end users with lower latency.

How to choose an AWS Region?
·       Compliance with data governance and legal requirements: Data never leaves a region without your explicit permission.
·       Proximity to customers: reduced latency
·       Available services within a Region: New services and new features aren’t available in every Region
·       Pricing: Pricing varies region to region and is transparent in the service pricing page.

AWS has Global Services: Example
•         Identity and Access Management (IAM)
•         Route 53 (DNS service)
•         CloudFront (Content Delivery Network)
•         WAF (Web Application Firewall)

Most AWS services are Region-scoped: Example
•         Amazon EC2 (Infrastructure as a Service)
•         Elastic Beanstalk (Platform as a Service)
•         Lambda (Function as a Service)

IAM: Users & Groups
•         IAM = Identity and Access Management, Global service
•         Root account created by default, shouldn’t be used or shared
•         Users are people within your organization, and can be grouped
•         Groups only contain users, not other groups
•         Users don’t have to belong to a group, and users can belong to multiple groups.
•         Assign users to groups and assign permissions to groups

IAM: Permissions
•         Users or Groups can be assigned policy JSON documents
•         These policies define the permissions of the users
•         Apply the least privilege principle: don’t give more permissions than a user needs.

IAM – Password Policy
•         Strong passwords = higher security for your account
•         In AWS, you can setup a password policy:
•         Set a minimum password length
•         Require specific character types:
•         including uppercase letters, • lowercase letters, • numbers • non-alphanumeric characters
•         Allow all IAM users to change their own passwords
•         Require users to change their password after some time (password expiration)
•         Prevent password re-use
•         Enable Multi Factor Authentication – MFA: password you know + security device you own.
•         Main benefit of MFA: if a password is stolen or hacked, the account is not compromised.

How can users access AWS?
To access AWS, you have three options:
•         AWS Management Console: (protected by password + MFA)
•         AWS Command Line Interface (CLI): protected by access keys
•         AWS Software Developer Kit (SDK) - for code: protected by access keys
•         Access Keys are generated through the AWS Console
•         Users manage their own access keys
•         Access Keys are secret, just like a password. Don’t share with anyone.
•         Access Key ID ~= username
•         Secret Access Key ~= password

What’s the AWS CLI?
•         A tool that enables you to interact with AWS services using commands in your command-line shell
•         Direct access to the public APIs of AWS services
•         You can develop scripts to manage your resources
•         It’s open-source https://github.com/aws/aws-cli
•         Alternative to using AWS Management Console

What’s the AWS SDK?
•         AWS Software Development Kit (AWS SDK)
•         Language-specific APIs (set of libraries)
•         Enables you to access and manage AWS services programmatically
•         Embedded within your application
•         AWS Supports SDKs (JavaScript, Python, PHP, .NET, Ruby, Java, Go, Node.js, C++)
•         Mobile SDKs (Android, iOS, …), IoT Device SDKs (Embedded C, Arduino)
•         Example: AWS CLI is built on AWS SDK for Python

IAM Roles for Services
•         Some AWS services will need to perform actions on your behalf to do so, we will assign permissions to AWS services with IAM Roles.
•         Create and use Roles for giving permissions to AWS services
•         Common roles:
•         EC2 Instance Roles, Lambda Function Roles, Roles for CloudFormation.

IAM Security Tools
Audit permissions of your account using IAM Credentials Report & IAM Access Advisor

IAM Credentials Report (account-level):
•         A report that lists all your account's users and the status of their various credentials.

IAM Access Advisor (user-level)
•         Access advisor shows the service permissions granted to a user and when those services were last accessed.
•         You can use this information to revise your policies.
Amazon EC2
•         EC2 = Elastic Compute Cloud = Infrastructure as a Service
•         It mainly consists in the capability of:
•         Renting virtual machines (EC2)
•         Storing data on virtual drives (EBS)
•         Distributing load across machines (ELB)
•         Scaling the services using an auto-scaling group (ASG)

EC2 sizing & configuration options
•         Operating System (OS): Linux, Windows or Mac OS
•         How much compute power & cores (CPU), random-access memory (RAM)
•         How much storage space: Network-attached (EBS & EFS), Hardware (EC2 Instance Store)
•         Network card: speed of the card, Public IP address
•         Firewall rules: security group
•         Bootstrap script (launching commands when a machine starts): EC2 User Data is used to automate boot tasks such as:
•         Installing updates, Installing software
•         Downloading common files from the internet
•         The EC2 User Data Script runs with the root user

EC2 Instance Types
•         You can use different types of EC2 instances for different use cases based on balance between: • Compute • Memory • Networking
•         m5.2xlarge:  m: instance class, 5: generation (AWS improves them over time), 2xlarge: size within the instance class.
•         General Purpose, Compute Optimized, Memory Optimized, Storage Optimized.
Security Groups
•         Security Groups are the fundamental of network security in AWS
•         They control how traffic is allowed into or out of our EC2 Instances
•         Security groups only contain rules
•         Security groups rules can reference by IP or by security group
•         They regulate:  Access to Ports, Authorised IP ranges – IPv4 and IPv6
•         Control of inbound network (from other to the instance)
•         Control of outbound network (from the instance to other)
•         Can be attached to multiple instances
•         Locked down to a region / VPC combination
•         Does live “outside” the EC2 – if traffic is blocked the EC2 instance won’t see it.
•         It’s good to maintain one separate security group for SSH access
•         If your application is not accessible (time out), then it’s a security group issue, if your application gives a “connection refused “error, then it’s an application error or it’s not launched
•         All inbound traffic is blocked by default
•         All outbound traffic is authorised by default.

EC2 Instance Connect
•         Connect to your EC2 instance within your browser
•         No need to use your key file that was downloaded a temporary key is uploaded onto EC2 by AWS
•         Works only out-of-the-box with Amazon Linux 2
•         Need to make sure port 22 is still opened!
EC2 Instances Purchasing Options
•         On-Demand  – short workload, predictable pricing, pay by second
•         Reserved (1 & 3 years)- Reserved Instances for long workloads
•         Convertible Reserved Instances – long workloads with flexible types.
•         Savings Plans (1 & 3 years) –commitment to an amount of usage, long workload
•         Spot Instances – short workloads, cheap, can lose instances (less reliable)
•         Dedicated Hosts – book an entire physical server, control instance placement
•         Dedicated Instances – no other customers will share your hardware
•         Capacity Reservations – reserve capacity in a specific AZ for any duration

Elastic IPs
•         When you stop and then start an EC2, it can change its Public IP.
•        An Elastic IP is a static public IPv4 IP you own as long as
•         You can attach it to one instance at a time

Placement Groups
•         Sometimes you want control over the EC2 Instance placement strategy
•         That strategy can be defined using placement groups
•         When you create a placement group, you specify one of the following strategies for the group:
§  Cluster—clusters instances into a low-latency group in a single Availability Zone (Same Rack, Same AZ) If the rack fails, all instances fail at the same time. Use case: • Big Data job
§  Spread—EC2 Instances are on different physical hardware. Limited to 7 instances per AZ per placement group. Use case: • Application that needs to maximize high availability. Critical Applications where each instance must be isolated from failure from each other
§  Partition—spreads instances across many different partitions (which rely on different sets of racks) within an AZ. Scales to 100s of EC2 instances per group (Hadoop, Cassandra, Kafka). Up to 7 partitions per AZ. Up to 100s of EC2 instances. Use cases: HDFS, HBase, Cassandra, Kafka.

Elastic Network Interfaces (ENI)
•         Logical component in a VPC that represents a virtual network card
•         The ENI can have the following attributes:
§  Primary private IPv4, one or more secondary IPv4
§  One Elastic IP (IPv4) per private IPv4, One Public IPv4, One or more security groups, A MAC address.
•         You can create ENI independently and attach them on the fly (move them) on EC2 instances for failover.
•         Bound to a specific availability zone (AZ).

EC2 Hibernate
•         Introducing EC2 Hibernate:
•         The in-memory (RAM) state is preserved
•         The instance boot is much faster! (the OS is not stopped / restarted)
•         Under the hood: the RAM state is written to a file in the root EBS volume
•         The root EBS volume must be encrypted.
•         An instance can NOT be hibernated more than 60 days
Use cases:
•         Long-running processing
•         Saving the RAM state
•         Services that take time to initialize
EBS Volume
•         An EBS (Elastic Block Store) Volume is a network drive you can attach to your instances while they run. It uses the network to communicate the instance, which means there might be a bit of latency
•         It can be detached from an EC2 and attached to another one quickly
•         It allows your instances to persist data, even after their termination
•         They can only be mounted to one instance at a time.
•         It’s locked to an Availability Zone (AZ). An EBS Volume in us-east-1a cannot be attached to us-east-1b. To move a volume across, you first need to snapshot it.

Controls the EBS behaviour when an EC2 instance terminates
•         By default, the root EBS volume is deleted (attribute enabled)
•         By default, any other attached EBS volume is not deleted (attribute disabled).
•         Use case: preserve root volume when instance is terminated
•         EBS Volumes come in 6 types
•         gp2 / gp3 (SSD): General purpose SSD volume that balances price and performance for a wide variety of workloads
•         io1 / io2 Block Express (SSD): Highest-performance SSD volume for mission-critical low-latency or high-throughput workloads
•         Throughput Optimized HDD- st1: Low-cost HDD volume designed for frequently accessed, throughput intensive workloads
•         Cold HDD- sc1: Lowest cost HDD volume designed for less frequently accessed workloads
•         EBS are characterized in Size | Throughput | IOPS (I/O Ops Per Sec)
•         Only gp2/gp3 and io1/io2 Block Express can be used as boot volumes
•         EBS multi-attach supports – io1/io2 family:  Attach the same EBS volume to multiple EC2 instances in the same AZ
•         Each instance has full read & write permissions to the high-performance volume
•         Use case:
•         Achieve higher application availability in clustered Linux applications (ex: Teradata)
•         Applications must manage concurrent write operations
•         Up to 16 EC2 Instances at a time

EBS Snapshots
•         Make a backup (snapshot) of your EBS volume at a point in time
•         Not necessary to detach volume to do snapshot, but recommended
•         Can copy snapshots across AZ or Region
•         EBS Snapshots Features
o   EBS Snapshot Archive
§  Move a Snapshot to an” archive tier” that is 75% cheaper
§  Takes within 24 to 72 hours for restoring the archive
•         Recycle Bin for EBS Snapshots
§  Setup rules to retain deleted snapshots so you can recover them after an accidental deletion
§  Specify retention (from 1 day to 1 year)
Encryption Process: Encrypt an unencrypted EBS volume
•         Create an EBS snapshot of the volume
•         Encrypt the EBS snapshot (using copy)
•         Create new EBS volume from the snapshot (the volume will also be encrypted)
•         Now you can attach the encrypted volume to the original instance
•         EBS Encryption leverages keys from KMS (AES-256)

AMI = Amazon Machine Image
AMI is a customization of our own software, configuration, operating system for faster boot / configuration time because all your software is pre-packaged.
•         AMI are built for a specific region (and can be copied across regions)
•         Types:
§  A Public AMI: AWS provided
§  Your own AMI: you make and maintain them yourself
§  An AWS Marketplace AMI: an AMI someone else made (and potentially sells)
AMI Process (from an EC2 instance)
•         Start an EC2 instance and customize it
•         Stop the instance (for data integrity)
•         Build an AMI – this will also create EBS snapshots
•         Launch instances from other AMIs
Use a Golden AMI: Install your applications, OS dependencies etc.. beforehand and launch your EC2 instance from the Golden AMI

EC2 Instance Store
•         EBS volumes are network drives with good but “limited” performance
•         If you need a high-performance hardware disk, use EC2 Instance Store
•         Better I/O performance
•         EC2 Instance Store lose their storage if they’re stopped (ephemeral)
•         Good for buffer / cache / scratch data / temporary content
•         Risk of data loss if hardware fails
•         Backups and Replication are your responsibility

Amazon EFS – Elastic File System
•         Managed NFS (network file system) that can be mounted on many EC2
•         EFS works with EC2 instances in multi-AZ
•         Uses NFSv4.1 protocol
•         Uses security group to control access to EFS
•         Compatible with Linux based AMI (not Windows)
•         Encryption at rest using KMS
EFS – Storage Classes
Storage Tiers (lifecycle management feature – move file after N days)
•         Standard: for frequently accessed files
•         Infrequent access (EFS-IA): cost to retrieve files, lower price to store. Enable EFS-IA with a Lifecycle Policy.
Scalability:
•         Scalability means that an application / system can handle greater loads by adapting.
•         There are two kinds of scalability:
§  Vertical Scalability- scale up / down (increasing the size of the instance RAM, CPU)
§  Horizontal Scalability- scale out / in (increasing the number of instances / systems for your application)
•         Scalability is linked but different to High Availability
High Availability:
•         High Availability usually goes hand in hand with horizontal scaling
•         High availability means running your application / system in at least 2 data centres (== Availability Zones)
•         The goal of high availability is to survive a data centre loss
•         The high availability can be passive (for RDS Multi AZ for example)
•         The high availability can be active (for horizontal scaling)

What is load balancing?
•         Load Balances are spread load(traffic) across multiple downstream instances (e.g.EC2)
•         Expose a single point of access (DNS) to your application
•         Seamlessly handle failures of downstream instances
•         Do regular health checks (reply to requests) to your instances. The health check is done on a port and a route (/health is common), If the response is not 200 (OK), then the instance is unhealthy.
•         Provide SSL termination (HTTPS) for your websites
•         Enforce stickiness with cookies
•         High availability across zones
•         Separate public traffic from private traffic
•         It is integrated with many services like EC2, EC2 Auto Scaling Groups, Amazon ECS, AWS Certificate Manager (ACM), CloudWatch, Route 53, AWS WAF, AWS Global Accelerator.

Types of load balancer on AWS
• AWS has 4 kinds of managed Load Balancers
•         Classic Load Balancer (v1 - old generation) – 2009 – CLB supported health checks on HTTP, HTTPS, TCP, SSL (secure TCP)
•         Cross-Zone Load Balancing Disabled by default
•         Application Load Balancer (v2 - new generation) – 2016 – ALB supported health checks on HTTP, HTTPS, WebSocket
§  Routing based on path in URL (example.com/users), hostname in URL (one.example.com), on Query String, Headers (example.com/users?id=123&order=false)
§  Has a port mapping feature to redirect to a dynamic port
§  Cross-Zone Load Balancing Enabled by default.
•         Network Load Balancer (v2 - new generation) – 2017 – NLB supported health checks on TCP, TLS (secure TCP), UDP.
§  Handle millions of requests per seconds, Less latency ~100 ms (vs 400 ms for ALB)
§  NLB has one static IP per AZ, and supports assigning Elastic IP (helpful for whitelisting specific IP)
§  NLB are used for extreme performance, TCP or UDP traffic
§  Cross-Zone Load Balancing Disabled by default. Pay charges ($) for inter AZ data if enabled.
•         Gateway Load Balancer – 2020 – GWLB-Operates at layer 3 (Network layer) – IP Packets (Firewalls, Intrusion Detection and
•         Prevention Systems, Deep Packet Inspection, Systems, payload manipulation). Uses the GENEVE protocol on port 6081.
•         Some load balancers can be setup as internal (private) or external (public) ELBs

Sticky Sessions (Session Affinity)
•         It is possible to implement stickiness so that the same client is always redirected to the same instance behind a load balancer
•         This works for Classic Load Balancer, Application Load Balancer, and Network Load Balancer
•         For both CLB & ALB, the “cookie” used for stickiness has an expiration date you control
•         Use case: make sure the user doesn’t lose his session data
•         Enabling stickiness may bring imbalance to the load over the backend EC2 instances

Sticky Sessions – Cookie Names
•         Application-based Cookies
•         Custom cookie
§  Generated by the target
§  Can include any custom attributes required by the application
§  Cookie name must be specified individually for each target group
§  Don’t use AWSALB, AWSALBAPP, or AWSALBTG (reserved for use by the ELB)
•         Application cookie
§  Generated by the load balancer
§  Cookie name is AWSALBAPP
•         Duration-based Cookies
§  Cookie generated by the load balancer
§  Cookie name is AWSALB for ALB, AWSELB for CLB

Encryption in flight (SSL/TLS): Secure Sockets Layer/ Transport Layer Security
•         Data is encrypted before sending and decrypted after receiving
•         TLS certificates help with encryption (HTTPS)
•         Encryption in flight ensures no MITM (man in the middle attack) can happen
•         Public SSL certificates are issued by Certificate Authorities (CA).
•         Comodo, Symantec, GoDaddy, GlobalSign, Digicert, Letsencrypt, etc…
•         SSL certificates have an expiration date (you set) and must be renewed.

SSL – Server Name Indication (SNI)
•         SNI solves the problem of loading multiple SSL certificates on one web server (to serve multiple websites)
•         It’s a “newer” protocol, and requires the client to indicate the hostname of the target server in the initial SSL handshake
•         The server will then find the correct certificate, or return the default one
Note:
•         Only works for ALB & NLB (newer generation), CloudFront
•         Does not work for CLB (older gen)

Elastic Load Balancers – SSL Certificates
Classic Load Balancer (v1)
•         Support only one SSL certificate
•         Must use multiple CLB for multiple hostnames with multiple SSL certificates
Application Load Balancer (v2)
•         Supports multiple listeners with multiple SSL certificates
•         Uses Server Name Indication (SNI) to make it work
Network Load Balancer (v2)
•         Supports multiple listeners with multiple SSL certificates
•         Uses Server Name Indication (SNI) to make it work

Connection Draining
Feature naming
•         Connection Draining – for CLB
•         Deregistration Delay – for ALB & NLB
•         Time to complete “in-flight requests” while the instance is de-registering or unhealthy
•         Stops sending new requests to the EC2 instance which is de-registering
•         Between 1 to 3600 seconds (default: 300 seconds)
•         Can be disabled (set value to 0)
•         Set to a low value if your requests are short

What’s an Auto Scaling Group?
In real-life, the load on your websites and application can change
The goal of an Auto Scaling Group (ASG) is to:
•         Scale out (add EC2 instances) to match an increased load
•         Scale in (remove EC2 instances) to match a decreased load
•         Ensure we have a minimum and a maximum number of EC2 instances running
•         Automatically register new instances to a load balancer
•         Re-create an EC2 instance in case a previous one is terminated (ex: if unhealthy)
Scaling Policies
Dynamic Scaling
•         Target Tracking Scaling
§  Simple to set-up
§  Example: I want the average ASG CPU to stay at around 40%
•         Simple / Step Scaling
§  When a CloudWatch alarm is triggered (example CPU > 70%), then add 2 units
§  When a CloudWatch alarm is triggered (example CPU < 30%), then remove 1
Scheduled Scaling
•         Anticipate a scaling based on known usage patterns
•         Example: increase the min capacity to 10 at 5 pm on Fridays
Predictive scaling: continuously forecast load and schedule scaling ahead
Good metrics to scale on
•         CPUUtilization: Average CPU utilization across your instances
•         RequestCountPerTarget: to make sure the number of requests per EC2 instances is stable.
•         Average Network In / Out (if you’re application is network bound)
•         Any custom metric (that you push using CloudWatch)
Auto Scaling Groups - Scaling Cooldowns
•         After a scaling activity happens, you are in the cooldown period (default 300 Seconds. During the cooldown period, the ASG will not launch or terminate additional instances (to allow for metrics to stabilize)
•         Advice: Use a ready-to-use AMI to reduce configuration time in order to be serving request fasters and reduce the cooldown period

Auto Scaling - CloudWatch Alarms & Scaling
Scale an ASG based on CloudWatch alarms
•         An alarm monitors a metric (such as Average CPU, or a custom metric)
•         Metrics such as Average CPU are computed for the overall ASG instances
•         We can create scale-out policies (increase the number of instances)
•         We can create scale-in policies (decrease the number of instances)
Database
•         We have a lot of managed databases on AWS to choose from
•         Questions to choose the right database based on your architecture:
•         Read-heavy, write-heavy, or balanced workload? Throughput needs? Will it change, does it need to scale or fluctuate during the day?
•         How much data to store and for how long? Will it grow? Average object size? How are they accessed?
•         Data durability? Source of truth for the data? Latency requirements? Concurrent users?
•         Data model? How will you query the data? Join? Structured? Semi-Structured?
•         Strong schema? More flexibility? Reporting? Search? RDBMS / NoSQL?
•         License costs? Switch to Cloud Native DB such as Aurora?

Database Types
•         RDBMS (= SQL / OLTP): RDS, Aurora – great for joins
•         NoSQL database – no joins, no SQL : DynamoDB (~JSON), ElastiCache (key / value pairs), Neptune (graphs), DocumentDB (for MongoDB), Keyspaces (for Apache Cassandra)
•         Object Store: S3 (for big objects) / Glacier (for backups / archives)
•         Data Warehouse (= SQL Analytics / BI): Redshift (OLAP), Athena, EMR
•         Search: OpenSearch (JSON) – free text, unstructured searches
•         Graphs: Amazon Neptune – displays relationships between data
•         Ledger: Amazon Quantum Ledger Database
•         Time series: Amazon Timestream

Advantage RDS is a managed service:
•         Managed PostgreSQL / MySQL / Oracle / SQL Server / DB2 / MariaDB / Custom
•         Provisioned RDS Instance Size and EBS Volume Type & Size
•         Monitoring dashboards
•         Read replicas for improved read performance Replication is ASYNC, so reads are eventually consistent(இறுதியில் சீராக அமைகின்றன.). Applications must update the connection string to leverage read replicas
•         Multi AZ setup for DR (Disaster Recovery)
•         Maintenance windows for upgrades
•         Auto Scaling capability (vertical and horizontal)
•         Storage backed by EBS (gp2 or io1)
•         BUT you can’t SSH into your instances
•         Security through IAM, Security Groups, KMS, SSL in transit
•         Automated Backup with Point in time restore feature (up to 35 days)
•         Manual DB Snapshot for longer-term recovery
•         Managed and Scheduled maintenance (with downtime)
•         Support for IAM Authentication, integration with Secrets Manager
Storage Auto Scaling
•         When RDS detects you are running out of free database storage, it scales automatically
•         Avoid manually scaling your database storage
•         You have to set Maximum Storage Threshold (maximum limit for DB storage)
•         Automatically modify storage if:
•         Free storage is less than 10% of allocated storage
•         Low-storage lasts at least 5 minutes
•         6 hours have passed since last modification
•         Useful for applications with unpredictable workloads
RDS Read Replicas – Use Cases
•         You have a production database that is taking on normal load
•         You want to run a reporting application to run some analytics
•         You create a Read Replica to run the new workload there
•         The production application is unaffected
•         Read replicas are used for SELECT (=read) only kind of statements (not INSERT, UPDATE, DELETE)
•         RDS Read Replicas within the same region, you don’t pay the network cost fee.
RDS Multi AZ (Disaster Recovery)
•         SYNC replication
•         One DNS name – automatic app failover to standby to increase availability
•         Failover in case of loss of AZ, loss of network, instance or storage failure
•         No manual intervention in apps
•         Not used for scaling
•         Note: The Read Replicas be setup as Multi AZ for Disaster Recovery (DR)
RDS – From Single-AZ to Multi-AZ
•         Zero downtime operation (no need to stop the DB)
•         Just click on “modify” for the database
•         The following happens internally:
•         A snapshot is taken and a new DB is restored from the snapshot in a new AZ. Synchronization is established between the two databases
RDS Backups
•         Automated backups:
§  Daily full backup of the database (during the backup window)
§  Transaction logs are backed-up by RDS every 5 minutes
§  => ability to restore to any point in time (from oldest backup to 5 minutes ago)
§  1 to 35 days of retention, set 0 to disable automated backups
•         Manual DB Snapshots
§  Manually triggered by the user
§  Retention of backup for as long as you want
§  Trick: in a stopped RDS database, you will still pay for storage. If you plan on stopping it for a long time, you should snapshot & restore instead

RDS & Aurora Restore options
• Restoring a RDS / Aurora backup or a snapshot creates a new database

• Restoring MySQL RDS database from S3
•         Create a backup of your on-premises database
•         Store it on Amazon S3 (object storage)
•         Restore the backup file onto a new RDS instance running MySQL
RDS & Aurora Security
•         At-rest encryption:
§  Database master & replicas encryption using AWS KMS – must be defined as launch time
§  If the master is not encrypted, the read replicas cannot be encrypted
§  To encrypt an un-encrypted database, go through a DB snapshot & restore as encrypted
•         In-flight encryption: TLS-ready by default, use the AWS TLS root certificates client-side
•         IAM Authentication: IAM roles to connect to your database (instead of username/pw)
•         Security Groups: Control Network access to your RDS / Aurora DB
•         No SSH available except on RDS Custom
•         Audit Logs can be enabled and sent to CloudWatch Logs for longer retention.

ElastiCache is to get managed Redis or Memcached
•         Caches are in-memory data store, sub-millisecond latency high performance.
•         Helps reduce load off of databases for read intensive workloads
•         Helps make your application stateless
•         AWS takes care of OS maintenance / patching, optimizations, setup, configuration, monitoring, failure recovery and backups
•         Cache must have an invalidation strategy to make sure only the most current data is used there.
•         Security through IAM, Security Groups, KMS, Redis Auth
•         Backup / Snapshot / Point in time restore feature
•         Requires some application code changes to be leveraged
Use Case: Key/Value store, Frequent reads, less writes, cache results for DB queries, store session data for websites, cannot use SQL.

ElastiCache Solution Architecture – User Session Store
• User logs into any of the application
• The application writes the session data into ElastiCache, in case the user hits another instance of our application the instance retrieves the data and the user is already logged in
ElastiCache – Cache Security
•         ElastiCache supports IAM Authentication for Redis
•         IAM policies on ElastiCache are only used for AWS API-level security
•         Redis AUTH
§  You can set a “password/token” when you create a Redis cluster
§  This is an extra level of security for your cache (on top of security groups)
§  Support SSL in flight encryption
•         Memcached
§  Supports SASL-based authentication
Patterns for ElastiCache
•         Lazy Loading: all the read data is cached, data can become stale in cache
•         Write Through: Adds or update data in the cache when written to a DB (no stale data)
•         Session Store: store temporary session data in a cache (using TTL features)
Redshift Overview
•         Redshift is based on PostgreSQL, but it’s not used for OLTP
•         It’s OLAP – online analytical processing (analytics and data warehousing)
•         10x better performance than other data warehouses, scale to PBs of data
•         Columnar storage of data (instead of row based) & parallel query engine
•         Pay as you go based on the instances provisioned
•         Has a SQL interface for performing the queries
•         BI tools such as Amazon Quicksight or Tableau integrate with it
•         vs Athena: faster queries / joins / aggregations thanks to indexes
Amazon Route 53
•         Domain Name System which translates the human friendly hostnames into the machine IP addresses
•         Amazon Route 53 is a highly available, scalable, fully managed and Authoritative DNS
•         Authoritative = the customer (you) can update the DNS records
•         Route 53 is also a Domain Registrar
•         Ability to check the health of your resources
•         The only AWS service which provides 100% availability SLA

DNS Terminologies
§  Domain Registrar: Amazon Route 53, GoDaddy, …
§  DNS Records to route traffic for a domain): A, AAAA, CNAME, NS
§  Each record contains:
·       Domain/subdomain Name – e.g., example.com
·       Record Type – e.g., A or AAAA maps a hostname to IP
·       Value – e.g., 12.34.56.78
·       Routing Policy – how Route 53 responds to queries
·       TTL – amount of time the record cached at DNS Resolvers
·       High TTL means less traffic and Possibly outdated records
§  Hosted Zone: contains DNS records. Public Hosted zone contains records that specify how to route traffic on the Internet (public domain names) and Private contain records that specify how you route traffic within one or more VPCs (private domain names) application1.company. internal
§  Name Server for the Hosted Zone: resolves DNS queries (Authoritative or Non-Authoritative)
§  Top Level Domain (TLD): .com, .us, .in, .gov, .org, …
§  Second Level Domain (SLD): amazon.com, google.com, …
§  CNAME – maps a hostname to another hostname
·       The target is a domain name which must have an A or AAAA record
·       Can’t create a CNAME record for the top node of a DNS namespace (Zone Apex)
·       Example: you can’t create for example.com, but you can create for NON ROOT DOMAIN www.example.com
Alias: An extension to DNS functionality
·       Automatically recognizes changes in the resource’s IP addresses
·       Points a hostname to an AWS Resource (app.mydomain.com => blabla.amazonaws.com)
·       Works for ROOT DOMAIN and NON-ROOT DOMAIN (aka mydomain.com)
·       Free of charge, Native health check
·       Except for Alias records, TTL is mandatory for each DNS record
·       Alias Records Targets are Load Balancers, CloudFront Distributions, API Gateway, Elastic Beanstalk environments, S3 Websites, VPC Interface Endpoints, Global Accelerator accelerator, Route 53 record in the same hosted zone
·       You cannot set an ALIAS record for an EC2 DNS name
Route 53 – Routing Policies:
·       Define how Route 53 responds to DNS queries
·       DNS does not route any traffic; it only responds to the DNS queries.
·       Route 53 Supports the following Routing Policies
o   Simple: route traffic to a single resource, can specify multiple values(ip) in the same record.
o   Weighted: Control the % of the requests that go to each specific resource, DNS records must have the same name and type. Use cases: load balancing between regions, testing new application versions
o   Failover (Active-Passive): If active region goes down passive supports
o   Latency based: Redirect the traffic to resource that has the least latency close to user, Ex: Germany users may be directed to the US (if that’s the lowest latency
o   Geolocation: This routing is based on user location but different from Latency-based! Specify location by Continent, Country or by US State (if there’s overlapping, most precise location selected). Use cases: website localization, restrict content distribution, load balancing
o   Multi-Value Answer: Use when routing traffic to multiple resources/values (IPs), up to 8 healthy records are returned for each multi-value query. Multi-Value is not a substitute for having an ELB.
o   Geo Proximity (using Route 53 Traffic Flow feature): Route traffic to your resources based on the geographic location of users and resources.
§  Resources can be:
§  AWS resources (specify AWS region)
§  Non-AWS resources (specify Latitude and Longitude)
§  Ability to shift more traffic to resources based on the defined bias.

Amazon S3:

Use cases: Backup and storage, Disaster Recovery, Data Archive, Hybrid Cloud storage, Application hosting, Media hosting, Data lakes & big data analytics, Software delivery, Static website.
Amazon S3 – Buckets:
·       Allows people to store objects (files) in “buckets” (directories)
·       Buckets must have a globally unique name (across all regions all accounts)
·       Buckets are defined at the region level
·       S3 looks like a global service but buckets are created in a region
·       Naming convention
•         No uppercase, No underscore, 3-63 characters long
•         Not an IP, must start with lowercase letter or number
•         Must NOT start with the prefix xn--
•         Must NOT end with the suffix -s3alias
Amazon S3 – Objects (files)
•         Objects (files) have a Key, the key is composed of prefix + object name
•         The key is the FULL path:
•         s3://my-bucket/my_file.txt
•         s3://my-bucket/my_folder1/another_folder/my_file.txt
Amazon S3 – Security
User-Based
•         IAM Policies – which API calls should be allowed for a specific user from IAM
Resource-Based
•         Bucket Policies – bucket wide rules from the S3 console - allows cross account
•         Object Access Control List (ACL) – finer grain (can be disabled)
•         Bucket Access Control List (ACL) – less common (can be disabled)
Note: an IAM principal can access an S3 object if
•         The user IAM permissions ALLOW it OR the resource policy ALLOWS it
•         AND there’s no explicit DENY
Encryption: encrypt objects in Amazon S3 using encryption keys
S3 Bucket Policies (JSON based policies)
•         Resources: buckets and objects
•         Effect: Allow / Deny
•         Actions: Set of API to Allow or Deny
•         Principal: The account or user to apply the policy to
Use S3 bucket for policy to:
•         Grant public access to the bucket
•         Force objects to be encrypted at upload
•         Grant access to another account (Cross Account)
Amazon S3 – Static Website Hosting
•         S3 can host static websites and have them accessible on the Internet
•         The website URL will be (depending on the region)
•         http://bucket-name.s3-(or).website-aws-region.amazonaws.com
•         If you get a 403 Forbidden error, make sure the bucket policy allows public reads!
Amazon S3 -Versioning
•         You can version your files in Amazon S3
•         It is enabled at the bucket level
•         Same key overwrite will change the “version”: 1, 2, 3….
•         Protect against unintended deletes (ability to restore a version)
•         Easy roll back to previous version
•         Notes: Any file that is not versioned prior to enabling versioning will have version “null”
•         Suspending versioning does not delete the previous versions
Amazon S3 – Replication (CRR & SRR)
•         Must enable Versioning in source and destination buckets
•         Cross-Region Replication (CRR)
•         Same-Region Replication (SRR)
•         Buckets can be in different AWS accounts
•         Copying is asynchronous
•         Must give proper IAM permissions to S3
•         Use cases:
•         CRR – compliance, lower latency access, replication across accounts
•         SRR – log aggregation, live replication between production and test accounts
Amazon S3 – Replication (Notes)
•         After you enable Replication, only new objects are replicated
•         Optionally, you can replicate existing objects using S3 Batch Replication
§  Replicates existing objects and objects that failed replication
•         For DELETE operations
§  Can replicate delete markers from source to target (optional setting)
§  Deletions with a version ID are not replicated (to avoid malicious deletes)
•         There is no “chaining” of replication
•         If bucket 1 has replication into bucket 2, which has replication into bucket 3, Then objects created in bucket 1 are not replicated to bucket 3.
S3 Storage Classes
•         You can transition objects between storage classes
•         Amazon S3 Standard - General Purpose- Big Data analytics, mobile & gaming applications, content distribution
•         Amazon S3 Standard-Infrequent Access (IA)- Disaster Recovery, backups
•         Amazon S3 Intelligent Tiering- Moves objects automatically between Access Tiers based on usage.
•         Amazon S3 One Zone-Infrequent Access: Can be easily recreated, and only need to be kept for 60 days. Ex: image thumbnails
•         Amazon S3 Glacier Instant Retrieval- Millisecond retrieval, great for data accessed once a quarter
•         Amazon S3 Glacier Flexible Retrieval- Expedited (1 to 5 minutes), Standard (3 to 5 hours), Bulk (5 to 12 hours)
•         Amazon S3 Glacier Deep Archive- for long term storage:  Standard (12 hours), Bulk (48 hours)
•         Can move between classes manually or Moving objects can be automated using Lifecycle Rules.
Amazon S3 – Lifecycle Rules
•         Transition Actions – configure objects to transition to another storage class
§  Move objects to Standard IA class 60 days after creation
§  Move to Glacier for archiving after 6 months
•         Expiration actions – configure objects to expire (delete) after some time
§  Access log files can be set to delete after a 365 days
§  Can be used to delete old versions of files (if versioning is enabled)
§  Can be used to delete incomplete Multi-Part uploads
•         Rules can be created for a certain prefix (example: s3://mybucket/mp3/*)
•         Rules can be created for certain objects Tags (example: Department: Finance).
Amazon S3 Analytics – Storage Class Analysis
•         Help you decide when to transition objects to the right storage class
•         Recommendations for Standard and Standard IA
•         Does NOT work for One-Zone IA or Glacier
•         Report is updated daily
•         24 to 48 hours to start seeing data analysis
S3 Event Notifications
•         S3:ObjectCreated, S3:ObjectRemoved, S3:ObjectRestore, S3:Replication…
•         Object name filtering possible (*.jpg)
•         Use case: generate thumbnails of images uploaded to S3
•         Can create as many “S3 events” as desired
•         S3 event notifications typically deliver events in seconds but can sometimes take a minute or longer
S3 Performance
•         Use Multi-Part upload for big files:  recommended for files > 100MB, must use for files > 5GB, While uploading it, divide the big files into multi-parts and upload the same.
•         Can help parallelize uploads (speed up transfers).
S3 Transfer Acceleration
•         Increase transfer speed by transferring file to an AWS edge location which will forward the data to the S3 bucket in the target region
•         Compatible with multi-part upload.
Amazon S3 – Object Encryption
• You can encrypt objects in S3 buckets using one of 4 methods
Server-Side Encryption (SSE)
§  Data is encrypted after being received by the server, Data is decrypted before being sent, It is stored in an encrypted form to a data key
§  The encryption / decryption keys must be managed somewhere, and the server must have access to it.
•         Server-Side Encryption with Amazon S3-Managed Keys (SSE-S3) – Enabled by Default.
§  Encrypts S3 objects using keys handled, managed by AWS
•         Server-Side Encryption with KMS Keys stored in AWS KMS (SSE-KMS)
§  Leverage AWS Key Management Service (AWS KMS) to manage encryption keys
•         Server-Side Encryption with Customer-Provided Keys (SSE-C)
§  When you want to manage your own encryption keys
Client-Side Encryption
•         Data is encrypted by the client and never decrypted by the server
•         Data will be decrypted by a receiving client
•         The server should not be able to decrypt the data
•         Could leverage Envelope Encryption
Amazon S3 – pre-signed URLs
•         Generate pre-signed URLs using the S3 Console, AWS CLI or SDK
•         URL Expiration
•         S3 Console – 1 min up to 720 mins (12 hours)
•         AWS CLI – configure expiration with --expires-in parameter in seconds
(default 3600 secs, max. 604800 secs ~ 168 hours)
•         Users given a pre-signed URL inherit the permissions of the user that generated the URL for GET / PUT
•         Examples:
§  Allow only logged-in users to download a premium video from your S3 bucket
§  Allow an ever-changing list of users to download files by generating URLs dynamically
§  Allow temporarily a user to upload a file to a precise location in your S3 bucket
Amazon S3 – Summary
•         S3 is a… key / value store for objects
•         Great for bigger objects, not so great for many small objects
•         Serverless, scales infinitely, max object size is 5 TB, versioning capability
•         Tiers: S3 Standard, S3 Infrequent Access, S3 Intelligent, S3 Glacier + lifecycle policy
•         Features: Versioning, Encryption, Replication, MFA-Delete, Access Logs…
•         Security: IAM, Bucket Policies, ACL, Access Points, Object Lambda, CORS, Object/Vault Lock
•         Encryption: SSE-S3, SSE-KMS, SSE-C, client-side, TLS in transit, default encryption
•         Batch operations on objects using S3 Batch, listing files using S3 Inventory
•         Performance: Multi-part upload, S3 Transfer Acceleration, S3 Select
•         Automation: S3 Event Notifications (SNS, SQS, Lambda, EventBridge)
•         Use Cases: static files, key value store for big files, website hosting

Amazon CloudFront- Content Delivery Network (CDN)
•         Improves read performance, content is cached at the edge, Improves users experience
•         DDoS protection (because worldwide), integration with Shield, AWS Web Application Firewall
CloudFront – Origins
•         S3 bucket
§  For distributing files and caching them at the edge
§  Enhanced security with CloudFront Origin Access Control (OAC)
§  OAC is replacing Origin Access Identity (OAI)
§  CloudFront can be used as an ingress (to upload files to S3)
•         Custom Origin (HTTP)
§  Application Load Balancer
§  EC2 instance
§  S3 website (must first enable the bucket as a static S3 website)
§  Any HTTP backend you want
CloudFront – Cache Invalidations
•         In case you update the back-end origin, CloudFront doesn’t know about it and will only get the refreshed content after the TTL has expired
•         However, you can force an entire or partial cache refresh (thus bypassing the TTL) by performing a CloudFront Invalidation
•         You can invalidate all files (*) or a special path (/images/*)
Unicast IP vs Anycast IP
•         Unicast IP: one server holds one IP address
•         Anycast IP: all servers hold the same IP address and the client is routed to the nearest one

Storage Comparison
•         S3: Object Storage
•         S3 Glacier: Object Archival
•         EBS volumes: Network storage for one EC2 instance at a time
•         Instance Storage: Physical storage for your EC2 instance (high IOPS)
•         EFS: Network File System for Linux instances, POSIX filesystem
•         FSx for Windows: Network File System for Windows servers
•         FSx for Lustre: High Performance Computing Linux file system
•         FSx for NetApp ONTAP: High OS Compatibility
•         FSx for OpenZFS: Managed ZFS file system
•         Storage Gateway: S3 & FSx File Gateway, Volume Gateway (cache & stored), Tape Gateway
•         Transfer Family: FTP, FTPS, SFTP interface on top of Amazon S3 or Amazon EFS
•         DataSync: Schedule data sync from on-premises to AWS, or AWS to AWS
•         Snow Cone / Snowball / Snowmobile: to move large amount of data to the cloud, physically
•         Database: for specific workloads, usually with indexing and querying

AWS Integration & Messaging
·       When we start deploying multiple applications, they will inevitably need to communicate with one another
•         There are two patterns of application communication
•         Synchronous communications (application to application)
§  Synchronous between applications can be problematic if there are
§  sudden spikes of traffic
§  What if you need to suddenly encode 1000 videos but usually it’s 10?
•         Asynchronous / Event based (application to queue to application)
§  In that case, it’s better to decouple your applications, using SQS: queue model, using SNS: pub/sub model, using Kinesis: real-time streaming model
§  These services can scale independently from our application!
SQS:
§  Consumer “pull data”
§  Data is deleted after being consumed
§  Can have as many workers (consumers) as we want
§  No need to provision throughput
§  Ordering guarantees only on FIFO queues
§  Individual message delay capability
Amazon SNS
§  What if you want to send one message to many receivers?
§  The “event producer” only sends(push) message to one SNS topic
§  As many “event receivers” (subscriptions) as we want to listen to the SNS topic notifications. Data is not persisted (lost if not delivered)
§  Each subscriber to the topic will get all the messages (note: new feature to filter messages)
§  Up to 12,500,000 subscriptions per topic,100,000 topics limit
Amazon SNS – How to publish
§  Topic Publish (using the SDK)
·       Create a topic
·       Create a subscription (or many)
·       Publish to the topic
§  Direct Publish (for mobile apps SDK)
·       Create a platform application
·       Create a platform endpoint
·       Publish to the platform endpoint
·       Works with Google GCM, Apple APNS, Amazon ADM
SNS + SQS: Fan Out
·       Push once in SNS, receive in all SQS queues that are subscribers
·       Fully decoupled, no data loss
·       SQS allows for: data persistence, delayed processing and retries of work
·       Ability to add more SQS subscribers over time
·       Make sure your SQS queue access policy allows for SNS to write
·       Cross-Region Delivery: works with SQS Queues in other regions
Amazon ECR (Elastic Container Registry)
•         Store and manage Docker images on AWS
•         Private and Public repository (Amazon ECR Public Gallery https://gallery.ecr.aws)
•         Fully integrated with ECS, backed by Amazon S3
•         Access is controlled through IAM (permission errors => policy)
•         Supports image vulnerability scanning, versioning, image tags, image lifecycle
Amazon EKS = Amazon Elastic Kubernetes Service
•         It is a way to launch managed Kubernetes clusters on AWS
•         Kubernetes is an open-source system for automatic deployment, scaling and management of containerized (usually Docker) application
•         It’s an alternative to ECS, similar goal but different API
•         EKS supports EC2 if you want to deploy worker nodes or Fargate to deploy serverless containers
•         Use case: if your company is already using Kubernetes on-premises or in another cloud, and wants to migrate to AWS using Kubernetes
•         For multiple regions, deploy one EKS cluster per region
•         Collect logs and metrics using CloudWatch Container Insights
Amazon EKS – Node Types
•         Managed Node Groups
§  Creates and manages Nodes (EC2 instances) for you
§  Nodes are part of an ASG managed by EKS
§  Supports On-Demand or Spot Instances
•         Self-Managed Nodes
§  Nodes created by you and registered to the EKS cluster and managed by an ASG
§  You can use prebuilt AMI - Amazon EKS Optimized AMI
§  Supports On-Demand or Spot Instances
•         AWS Fargate
§  No maintenance required; no nodes managed
Amazon EKS – Data Volumes
•         Need to specify StorageClass manifest on your EKS cluster
•         Leverages a Container Storage Interface (CSI) compliant driver
•         Support for EBS, EFS (works with Fargate), FSx for Lustre, FSx for NetApp.
What’s serverless?
•         Serverless does not mean there are no servers, it means you just don’t manage / provision / see them
•         Just deploy code or functions!
•         Initially... Serverless == FaaS (Function as a Service)
•         Serverless was pioneered by AWS Lambda but now also includes anything that’s managed: “databases, messaging, storage, etc.”
•         AWS Lambda, DynamoDB, AWS Cognito, AWS API Gateway, S3, SNS & SQS, Kinesis, • Aurora Serverless, Step Functions, Fargate.

AWS Monitoring, Audit and Performance
•         CloudWatch vs CloudTrail vs Config
•         CloudWatch
§  Performance monitoring (metrics, CPU, network, etc…) & dashboards
§  Events & Alerting
§  Log Aggregation & Analysis
•         CloudTrail
§  Record service API calls made within your Account by everyone
§  Can define trails for specific resources
§  Global Service
•         Config
§  Record configuration changes
§  Evaluate resources against compliance rules
§  Get timeline of changes and compliance
For Example, an Elastic Load Balancer
•         CloudWatch: Monitoring Incoming connections metric, visualize error codes as % over time, make a dashboard to get an idea of your load balancer performance.
•         Config: Track security group rules for the Load Balancer, Track configuration changes for the Load Balancer, ensure an SSL certificate is always assigned to the Load Balancer (compliance)
•         CloudTrail: Track who made any changes to the Load Balancer with API calls
AWS KMS (Key Management Service)
•         AWS manages encryption keys for us
•         Fully integrated with IAM for authorization
•         Easy way to control access to your data
•         Able to audit KMS Key usage using CloudTrail
•         Seamlessly integrated into most AWS services (EBS, S3, RDS, SSM…)
•         Never ever store your secrets in plaintext, especially in your code!
•         KMS Key Encryption also available through API calls (SDK, CLI)
•         Encrypted secrets can be stored in the code / environment variables
KMS Keys Types
•         KMS Keys is the new name of KMS Customer Master Key
•         Symmetric (AES-256 keys)
§  Single encryption key that is used to Encrypt and Decrypt
§  AWS services that are integrated with KMS use Symmetric CMKs
§  You never get access to the KMS Key unencrypted (must call KMS API to use)
•         Asymmetric (RSA & ECC key pairs)
§  Public (Encrypt) and Private Key (Decrypt) pair
§  Used for Encrypt/Decrypt, or Sign/Verify operations
§  The public key is downloadable, but you can’t access the Private Key unencrypted
•         Use case: encryption outside of AWS by users who can’t call the KMS API
AWS KMS (Key Management Service)
•         Types of KMS Keys:
•         AWS Owned Keys (free): SSE-S3, SSE-SQS, SSE-DDB (default key)
•         AWS Managed Key: free (aws/service-name, example: aws/rds or aws/ebs)
•         Customer managed keys created in KMS: $1 / month
•         Customer managed keys imported (must be symmetric key): $1 / month
•         + pay for API call to KMS ($0.03 / 10000 calls)
•         Automatic Key rotation:
§  AWS-managed KMS Key: automatic every 1 year
§  Customer-managed KMS Key: (must be enabled) automatic every 1 year
§  Imported KMS Key: only manual rotation possible using alias
•         Default KMS Key Policy:
§  Created if you don’t provide a specific KMS Key Policy
§  Complete access to the key to the root user = entire AWS account
•         Custom KMS Key Policy:
§  Define users, roles that can access the KMS key
§  Define who can administer the key
§  Useful for cross-account access of your KMS key
•         KMS Multi-Region Keys
§  Identical KMS keys in different AWS Regions that can be used interchangeably
§  Multi-Region keys have the same key ID, key material, automatic rotation…
§  Encrypt in one Region and decrypt in other Regions
§  No need to re-encrypt or making cross-Region API calls
§  KMS Multi-Region are NOT global (Primary + Replicas)
§  Each Multi-Region key is managed independently
§  Use cases: global client-side encryption, encryption on Global DynamoDB, Global Aurora
SSM Parameter Store
•         Secure storage for configuration and secrets
•         Optional Seamless Encryption using KMS
•         Serverless, scalable, durable, easy SDK
•         Version tracking of configurations / secrets
•         Security through IAM
•         Notifications with Amazon EventBridge
•         Integration with CloudFormation
SSM Parameter Store Hierarchy
•         /my-department/    	
§  my-app/
·       dev/
o   db-url
o   db-password
·       prod/
o   db-url
o   db-password
§  other-app/
•         /other-department/
•         /aws/reference/secretsmanager/secret_ID_in_Secrets_Manager
•         /aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2 (public)
Parameters Policies (for advanced parameters)
 Allow to assign a TTL to a parameter (expiration date) to force updating or deleting sensitive data such as passwords
Can assign multiple policies at a time
AWS Secrets Manager
Newer service, meant for storing secrets
Capability to force rotation of secrets every X days
Automate generation of secrets on rotation (uses Lambda)
Integration with Amazon RDS (MySQL, PostgreSQL, Aurora)
Secrets are encrypted using KMS
AWS Secrets Manager – Multi-Region Secrets
o   Replicate Secrets across multiple AWS Regions
o   Secrets Manager keeps read replicas in sync with the primary Secret
o   Ability to promote a read replica Secret to a standalone Secret
o   Use cases: multi-region apps/DB, disaster recovery strategies…
AWS Certificate Manager (ACM)
Provide in-flight encryption for websites (HTTPS)
Supports both public and private TLS certificates
Free of charge for public TLS certificates
Automatic TLS certificate renewal
Integrations with (load TLS certificates on)
o   Elastic Load Balancers (CLB, ALB, NLB)
o   CloudFront Distributions
o   APIs on API Gateway
Cannot use ACM with EC2 (can’t be extracted)

ACM – Requesting Public Certificates
•         List domain names to be included in the certificate
o   Fully Qualified Domain Name (FQDN): corp.example.com
o   Wildcard Domain: *.example.com
•         Select Validation Method: DNS Validation or Email validation
o   DNS Validation is preferred for automation purposes
o   Email validation will send emails to contact addresses in the WHOIS database
o   DNS Validation will leverage a CNAME record to DNS config (ex: Route 53)
•         It will take a few hours to get verified
•         The Public Certificate will be enrolled for automatic renewal
o   ACM automatically renews ACM-generated certificates 60 days before expiry
ACM – Importing Public Certificates
•         Option to generate the certificate outside of ACM and then import it
•         No automatic renewal, must import a new certificate before expiry
•         ACM sends daily expiration events starting 45 days prior to expiration
o   The # of days can be configured
o   Events are appearing in EventBridge
•         AWS Config has a managed rule named acm-certificate-expiration-check to check for expiring certificates (configurable number of days)
AWS WAF – Web Application Firewall
•         Protects your web applications from common web exploits (Layer 7 is HTTP (vs Layer 4 is TCP/UDP)
•         Deploy on ALB, API Gateway, CloudFront, AppSync GraphQL API, Cognito User Pool
•         Define Web ACL (Web Access Control List) Rules:
o   IP Set: up to 10,000 IP addresses – use multiple Rules for more IPs
§  HTTP headers, HTTP body, or URI strings Protects from common attack - SQL
§  injection and Cross-Site Scripting (XSS)
§  Size constraints, geo-match (block countries)
§  Rate-based rules (to count occurrences of events) – for DDoS protection
•         Web ACL are Regional except for CloudFront
•         A rule group is a reusable set of rules that you can add to a web ACL
WAF – Fixed IP while using WAF with a LB
•         WAF does not support the Network Load Balancer (Layer 4)
•         We can use Global Accelerator for fixed IP and WAF on the ALB
AWS Shield: protect from DDoS attack
•         DDoS: Distributed Denial of Service – many requests at the same time
•         Provides protection from attacks such as SYN/UDP Floods, Reflection attacks and other- Ex: layer 3/layer 4 attacks.
•         WAF, Shield and Firewall Manager are used together for comprehensive protection
•         Define your Web ACL rules in WAF, For granular protection of your resources, WAF alone is the correct choice
•         If you want to use AWS WAF across accounts, accelerate WAF configuration, automate the protection of new resources, use Firewall Manager with AWS WAF
•         Shield Advanced adds additional features on top of AWS WAF, such as dedicated support from the Shield Response Team (SRT) and advanced reporting.
•         If you’re prone to frequent DDoS attacks, consider purchasing Shield Advanced
Amazon VPC
•         Default VPC Walkthrough
•         All new AWS accounts have a default VPC
•         New EC2 instances are launched into the default VPC if no subnet is specified
•         Default VPC has Internet connectivity and all EC2 instances inside it have public IPv4 addresses
•         We also get a public and a private IPv4 DNS names
•         Your VPC CIDR should NOT overlap with your other networks (Ex: corporate)
•         VPC is private, only the Private IPv4 ranges are allowed to assign:
o   10.0.0.0 – 10.255.255.255 (10.0.0.0/8)
o   172.16.0.0 – 172.31.255.255 (172.16.0.0/12)
o   192.168.0.0 – 192.168.255.255 (192.168.0.0/16)
•         AWS reserves 5 IP addresses (first 4 & last 1) in each subnet
•         These 5 IP addresses are not available for use and can’t be assigned to an EC2
•         Example: if CIDR block 10.0.0.0/24, then reserved IP addresses are:
o   10.0.0.0 – Network Address
o   10.0.0.1 – reserved by AWS for the VPC router
o   10.0.0.2 – reserved by AWS for mapping to Amazon-provided DNS
o   10.0.0.3 – reserved by AWS for future use
o   10.0.0.255 – Network Broadcast Address. AWS does not support broadcast in a VPC, therefore the address is reserved
Classless Inter-Domain Routing (CIDR) – a method for allocating IP addresses
Subnet Mask- Defines how many bits can change in the IP
Internet Gateway – at the VPC level, provide IPv4 & IPv6 Internet Access
Route Tables – must be edited to add routes from subnets to the IGW, VPC Peering Connections, VPC Endpoints, …
Bastion Host – public EC2 to SSH into, that has SSH connectivity to EC2 in private subnets
NAT Instances – gives Internet access to EC2 instances in private subnets. Old, must be setup in a public subnet, disable Source / Destination check flag
NAT Gateway – managed by AWS, provides scalable Internet access to private EC2, when the target is an IPv4 address
NACL – stateless, subnet rules for inbound and outbound, don’t forget Ephemeral Ports
Security Groups – stateful, operate at the EC2 instance level
VPC Peering – connect two VPCs with non-overlapping CIDR, non-transitive
VPC Endpoints – provide private access to AWS Services (S3, DynamoDB, CloudFormation, SSM) within a VPC
VPC Flow Logs – can be setup at the VPC / Subnet / ENI Level, for ACCEPT and REJECT traffic, helps identifying attacks, analyze using Athena or CloudWatch Logs Insights
Site-to-Site VPN – setup a Customer Gateway on DC, a Virtual Private Gateway on VPC, and site-to-site VPN over public Internet
AWS VPN CloudHub – hub-and-spoke VPN model to connect your sites
Direct Connect – setup a Virtual Private Gateway on VPC, and establish a direct private connection to an AWS Direct Connect Location
Direct Connect Gateway – setup a Direct Connect to many VPCs in different regions
AWS PrivateLink / VPC Endpoint Services:
Connect services privately from your service VPC to customers VPC
Doesn’t need VPC Peering, public Internet, NAT Gateway, Route Tables
 Must be used with Network Load Balancer & ENI
ClassicLink – connect EC2-Classic EC2 instances privately to your VPC
Transit Gateway – transitive peering connections for VPC, VPN & DX
Traffic Mirroring – copy network traffic from ENIs for further analysis
Egress-only Internet Gateway – like a NAT Gateway, but for IPv6
Networking Costs: Use Private IP instead of Public IP for good savings and better network performance.
Use same AZ for maximum savings (at the cost of high availability)
Network Protection on AWS
Network Access Control Lists (NACLs)
Amazon VPC security groups
AWS WAF (protect against malicious requests)
AWS Shield & AWS Shield Advanced
AWS Firewall Manager (to manage them across accounts)
AWS Network Firewall- Protect your entire Amazon VPC: From Layer 3 to Layer 7 protection, any direction, you can inspect, VPC to VPC traffic, Outbound to internet, Inbound from internet, To / from Direct Connect & Site-to-Site VPN
Internally, the AWS Network Firewall uses the AWS Gateway Load Balancer
Rules can be centrally managed cross account by AWS Firewall Manager to apply to many VPCs
Disaster Recovery & Migrations
Disaster: Any event that has a negative impact on a company’s business continuity or finances is a disaster
Disaster recovery (DR) is about preparing for and recovering from a disaster
Types of disaster recovery
On-premise => On-premise: traditional DR, and very expensive
On-premise => AWS Cloud: hybrid recovery
 AWS Cloud Region A => AWS Cloud Region B
Need to define two terms:
RPO: Recovery Point Objective- before disaster how much data loss
RTO: Recovery Time Objective- After Disaster how long takes to restore.
Disaster Recovery Strategies
Backup and Restore (High RPO)
Pilot Light- A small version of the app is always running in the cloud, Useful for the critical applications. Active Connections established by Route53
Warm Standby- Full system is up and running, but at minimum size, upon disaster, we can scale to production load. Connections established by Route53
Hot Site / Multi Site Approach (Very Low RTO)- Full Production Scale is running AWS and On Premise. Active Connections established by Route53
Disaster Recovery Tips
Backup
EBS Snapshots, RDS automated backups / Snapshots, etc…
 Regular pushes to S3 / S3 IA / Glacier, Lifecycle Policy, CRR
 From On-Premise: Snowball or Storage Gateway
High Availability
Use Route53 to migrate DNS over from Region to Region
RDS Multi-AZ, ElastiCache Multi-AZ, EFS, S3
 Site to Site VPN as a recovery from Direct Connect
Replication
RDS Replication (Cross Region), AWS Aurora + Global Databases
Database replication from on-premises to RDS
Storage Gateway
Automation
CloudFormation / Elastic Beanstalk to re-create a new environment
Recover / Reboot EC2 instances with CloudWatch if alarms fail
AWS Lambda functions for customized automations
Chaos
Netflix has a “simian-army” randomly terminating EC2

# Your AWS bill doubled overnight. How do you investigate?
* I use AWS Cost Explorer to pinpoint which service spiked, then drill into usage reports.
* Terminate, delete, or scale down the identified resource immediately.
* Implement Circuit Breakers: Set up an AWS Budget with an alert threshold that emails you or triggers an SNS notification the moment forecasted spend exceeds your comfort zone.

# What AWS services help identify waste?
AWS provides several native tools specifically designed to spot idle, over-provisioned, or orphaned resources.

* Cost Explorer → Visualize usage trends.
* Budgets → Set alerts for thresholds.
* Trusted Advisor → Detect idle EC2, unattached EBS, unused load balancers.
* CloudWatch → Monitor utilization metrics.
* Compute Optimizer → Suggest right-sizing for EC2/EBS.

## How do you optimize:
**EC2**
* Right-size instances using Compute Optimizer.
* Use Savings Plans or Reserved Instances for predictable workloads.
* Spot Instances for fault-tolerant jobs.
* Implement Auto Scaling with proper scale-down policies.
* Schedule shutdowns for dev/test servers after hours.
**EBS**
* Delete unattached volumes.
* Clean up old snapshots.
* Use gp3 volumes (cheaper than gp2).
* Monitor IOPS and throughput to avoid overprovisioning.
**S3**
* Enable Lifecycle Policies to move data to cheaper tiers (Glacier, IA).
* Delete unused backups/logs.
* Use Intelligent-Tiering for unpredictable access patterns.
* Avoid routing traffic through Internet/NAT Gateways — use VPC Endpoints.
**EKS**
Use Cluster Autoscaler to scale nodes down.

* Right-size worker nodes with CloudWatch Container Insights.
* Mix On-Demand, Spot, and Savings Plans for node pools.
* Consolidate workloads to reduce underutilized nodes.
* Use managed storage (EBS/EFS) efficiently.

## 🔴 Scenario 1: Production app down, 503 errors from Load Balancer

1. **Check Load Balancer health checks**  
   - Verify if the **Target Group** shows targets as unhealthy.  
   - 503 usually means the LB cannot forward requests because no healthy backend is available.

2. **Inspect backend instances/pods**  
   - For EC2/ASG: Check if instances are running and responding.  
   - For EKS: Ensure pods are running and endpoints are registered with the service.

3. **Application logs**  
   - Look at **CloudWatch Logs** or container logs for errors (e.g., DB connection failures, app crashes).

4. **Networking checks**  
   - Confirm **Security Groups** and **NACLs** allow traffic.  
   - Ensure the LB listener and target group ports match the app ports.

5. **Recovery**  
   - Restart unhealthy pods/instances.  
   - If DB is down, restore connectivity.  
   - Validate LB health checks return healthy before declaring recovery.

## 🟠 Scenario 2: RDS database high latency

1. **Check CloudWatch metrics**  
   - Look at **CPU Utilization**, **DB connections**, **Read/Write IOPS**, and **Freeable Memory**.

2. **Identify workload spikes**  
   - Use **Performance Insights** to see slow queries or locking issues.  
   - Check if a new deployment introduced inefficient queries.

3. **Storage layer**  
   - Verify if **IOPS limits** are being hit.  
   - Consider upgrading to provisioned IOPS or larger instance class.

4. **Network latency**  
   - Ensure the application and RDS are in the same AZ/VPC.  
   - Cross-region or cross-AZ traffic can add latency.

5. **Optimization**  
   - Tune queries and indexes.  
   - Scale vertically (larger instance) or horizontally (read replicas).  
   - Enable caching (ElastiCache).

## 🟢 Scenario 3: EKS cluster healthy, but pods Pending

1. **Check pod events**  
   - Run `kubectl describe pod <name>` to see why it’s pending (e.g., insufficient CPU/memory, unschedulable).

2. **Node capacity**  
   - Verify if nodes have enough resources.  
   - Use **Cluster Autoscaler** to add nodes if needed.

3. **Storage issues**  
   - If pods request PVCs, check if **PersistentVolumeClaims** are bound.  
   - Ensure EBS/EFS volumes are available in the same AZ.

4. **Networking/permissions**  
   - Confirm **IAM roles for service accounts** allow required actions.  
   - Check if CNI plugin is allocating IPs correctly.

5. **Scheduling constraints**  
   - Look for **nodeSelectors**, **taints/tolerations**, or **affinity rules** that prevent scheduling.  
   - Adjust if too restrictive.

---

## 📊 Quick Summary Table

| Scenario | First Check | Likely Cause | Key AWS/K8s Tool |
|----------|-------------|--------------|------------------|
| **503 errors** | LB health checks | No healthy targets | **Target Group health** |
| **RDS latency** | CloudWatch metrics | Query/IOPS bottleneck | **Performance Insights** |
| **Pods Pending** | Pod events | Resource/storage constraints | **kubectl describe pod** |

# Scenario 4
Your company wants a multi-account AWS architecture for 200+ teams with centralized governance, security, logging, and networking. Design the solution.

Designing a **multi-account AWS architecture for 200+ teams** requires a balance of **centralized governance, security, logging, and networking** while still giving teams autonomy. The best-practice approach is to use **AWS Organizations** with **Landing Zone / Control Tower** as the foundation.

## 🏛️ Core Design Principles

### **AWS Organizations**
- Create a **management account** for governance.
- Use **Organizational Units (OUs)** to group accounts by environment (Prod, Dev, Sandbox) or business unit.
- Apply **Service Control Policies (SCPs)** to enforce guardrails (e.g., deny public S3 buckets, restrict regions).

### **AWS Control Tower**
- Automates account provisioning with **Account Factory**.
- Enforces **guardrails** for compliance and security.
- Provides a **Landing Zone** with baseline configurations.

### **Centralized Security**
- **AWS IAM Identity Center** for single sign-on across accounts.
- **AWS Security Hub** for unified security posture.
- **AWS GuardDuty** for threat detection.
- **AWS Config** for compliance monitoring.

### **Centralized Logging**
- **AWS CloudTrail** → Send all account activity logs to a central logging account.
- **Amazon S3** with lifecycle policies for log storage.
- **Amazon Athena** or **OpenSearch** for querying logs.

### **Networking**
- Use a **Shared Services VPC** in a central networking account.
- Implement **AWS Transit Gateway** for inter-VPC connectivity across accounts.
- Use **VPC Endpoints** to reduce NAT Gateway costs.
- Apply **centralized firewall rules** with **AWS Network Firewall**.

### **Cost & Governance**
- **AWS Budgets** per account/team.
- **AWS Cost Explorer** with tagging for chargeback.
- **Trusted Advisor** for waste detection.

## 📊 High-Level Architecture

| **Layer** | **Service** | **Purpose** |
|-----------|-------------|-------------|
| **Governance** | AWS Organizations, Control Tower | Multi-account structure, guardrails |
| **Security** | IAM Identity Center, Security Hub, GuardDuty | Centralized identity & threat detection |
| **Logging** | CloudTrail, S3, Athena | Centralized activity & audit logs |
| **Networking** | Transit Gateway, Shared Services VPC | Centralized connectivity & routing |
| **Cost Mgmt** | Budgets, Cost Explorer | Chargeback & optimization |

## ✅ Recommended Flow for 200+ Teams
1. **Set up AWS Organizations** with OUs for Prod/Dev/Sandbox.  
2. **Enable Control Tower** to automate account creation with guardrails.  
3. **Centralize logging** in a dedicated account.  
4. **Centralize security** with GuardDuty, Security Hub, IAM Identity Center.  
5. **Design networking** with Transit Gateway + Shared Services VPC.  
6. **Implement cost governance** with Budgets, tagging, and chargeback.  

This architecture gives each team its own account (isolation, autonomy) while maintaining **centralized governance, security, and networking**.  

# How do you manage chargeback/showback across teams?

Managing **chargeback/showback across teams in AWS** is all about visibility, accountability, and automation. With 200+ teams, you need a structured approach that ties costs back to the right owners while keeping governance centralized.

## 🔑 Core AWS Tools for Chargeback/Showback

- **AWS Organizations** → Separate accounts per team/project for isolation and cost attribution.  
- **AWS Cost Explorer** → Break down spend by service, account, or tag.  
- **AWS Budgets** → Set alerts for teams when they exceed thresholds.  
- **AWS CUR (Cost and Usage Report)** → The most detailed dataset for cost allocation, exportable to S3.  
- **AWS Cost Categories** → Group costs by business unit, environment, or project.  
- **AWS Trusted Advisor** → Identify unused resources for cost recovery.  

## 📊 Implementation Steps

### **1. Account Structure**
- Give each team its own AWS account under **Organizations**.  
- This ensures clean separation of costs and governance.  

### **2. Tagging Strategy**
- Enforce **mandatory tags** like `Team`, `Project`, `Environment`.  
- Use **AWS Config rules** to ensure resources are tagged before launch.  

### **3. Centralized Billing**
- Consolidated billing at the management account.  
- Use **Cost Categories** to group spend by team or department.  

### **4. Reporting**
- Enable **Cost and Usage Report (CUR)** → Store in S3.  
- Query with **Athena** or visualize in **QuickSight** for dashboards.  
- Provide monthly **showback reports** to teams.  

### **5. Chargeback**
- If teams are billed internally, allocate costs based on CUR data.  
- Apply **shared service costs** (e.g., Transit Gateway, logging) proportionally by usage.  

### **6. Governance**
- Use **Budgets** per team to enforce accountability.  
- Automate notifications when spend exceeds thresholds.  

## ⚙️ Optimization Layer (per service)

- **EC2** → Right-size, use Savings Plans, enforce shutdown schedules.  
- **EBS** → Delete unattached volumes, move to gp3, prune snapshots.  
- **S3** → Lifecycle policies, Intelligent-Tiering, delete stale data.  
- **EKS** → Cluster Autoscaler, right-size nodes, mix On-Demand + Spot.  

## ✅ Best Practice Flow
1. **Separate accounts** for each team.  
2. **Mandatory tagging** for all resources.  
3. **Centralized CUR + Athena dashboards** for transparency.  
4. **Budgets + alerts** for proactive control.  
5. **Monthly showback reports** → Teams see their spend.  
6. **Chargeback model** → Finance allocates costs internally.  

# How would you recover from an accidental production database deletion?

Recovering from an accidental production database deletion is a high-stakes, time-sensitive scenario. Here the step-by-step to recoveryi follow.

## Phase 1: Triage(முன்னுரிமை அளித்து) and Containment கட்டுப்படுத்துதல் (Minutes 0–15)

தரவுகளை மீட்டெடுப்பதற்கு முன், நீங்கள் தொடர் கசிவை நிறுத்தி, ஒரு தெளிவான கட்டளை அமைப்பை நிறுவ வேண்டும்.
Before restoring data, you must stop the bleeding and establish a clear command structure.

* **Declare an Incident:** Immediately open a high-severity incident channel (Slack/Teams) and a live bridge call. Appoint a **Command Commander** to manage logistics so the engineers can focus entirely on technical recovery.
* **Identify the Root Cause:** Confirm *how* it was deleted (e.g., a rogue CI/CD pipeline, compromised credentials, or human error).
* **Revoke Access:** If compromised credentials or a runaway automation script caused the deletion, immediately revoke those IAM permissions or API keys to prevent further damage.
* **Put Up a Maintenance Page:** Direct user traffic away from the broken application layer to a static maintenance page to avoid cascading errors or failed API requests spinning out of control.

## Phase 2: Locate the Best Recovery Point (Minutes 15–30)

Your recovery strategy relies on your **RPO (Recovery Point Objective)**—how much data you can afford to lose. You need to find the most recent, uncorrupted data asset.

### Option A: Automated Cluster Snapshots

Most cloud databases take daily snapshots and retain them even after deletion if "deletion protection" or "retain automated snapshots" was enabled.

* Check the AWS Management Console under **RDS > Databases > Snapshots > Deleted** to find the final snapshot automatically taken right before deletion.

### Option B: Point-in-Time Recovery (PITR)

If you have continuous backups enabled, you can restore the database to any specific second within your retention window.

* Identify the exact timestamp *one second before* the deletion command was executed to minimize data loss.

### Option C: Cross-Region or Air-Gapped Backups

If a malicious actor deleted the primary database *and* its local snapshots, look to your disaster recovery infrastructure:

* Check your secondary AWS region for replicated snapshots.
* Check your **AWS Backup Vault** if you use a locked, air-gapped backup policy (like AWS Backup Vault Lock) which prevents deletion even by the root user.

## Phase 3: Execution and Restoration (Minutes 30+)

* **Modify the Restore Configuration:** When triggering the restore, ensure you provision the database with production-grade specs (Multi-AZ, correct instance class, Provisioned IOPS storage) so it can handle production load immediately upon boot.
* **Point Applications to the New DB:** A restored database will have a new endpoint (DNS string).
* *Do not* waste time trying to rename the new database to match the old one if it causes AWS naming conflicts.
* Instead, update your application configuration management (e.g., AWS Systems Manager Parameter Store, Secrets Manager, or Env variables) to point to the new database endpoint and trigger a rolling redeploy of your application servers.

## Phase 4: Verification and Re-entry

* **Data Integrity Check:** Before opening the floodgates to users, have QA and Lead Engineers run smoke tests and data integrity scripts to ensure the restored data isn't corrupted.
* **Reconcile(சரிசெய்தல்) Missing Data:** If you restored from a snapshot that was 2 hours old, you have a 2-hour data gap. Review application logs, payment gateway webhooks (like Stripe), or Kafka/SQS dead-letter queues to re-play and reconstruct the transactions that occurred during that window.
* **Remove Maintenance Mode:** Gradually throttle user traffic back into the system and closely monitor database CPU, memory, and connection pools.

## Phase 5: Post-Mortem (Preventative Actions)

Once production is stable, implement strict guardrails(பாதுகாப்பு நடைமுறைகள்) so this can never happen again:

| Risk Factor | Prevention Mechanism |
| --- | --- |
| **Accidental UI Click / Script** | Enable **Deletion Protection** on all production databases. |
| **Compromised Account** | Enforce **Multi-Factor Authentication (MFA) Delete** on backup vaults and snapshots. |
| **Ransomware / Rogue Employee** | Use **AWS Backup Vault Lock** in compliance mode, making backups legally un-deletable by anyone until the retention period expires. |
| **Slow Recovery Times** | Run quarterly **Game Day** exercises where engineers intentionally delete a staging database and restore it under a timer. |

# How do you design cross-region failover?

Designing **cross-region failover** in AWS means building an architecture that can withstand a full regional outage while maintaining availability and minimizing downtime. Here’s how you approach it step by step:

## 🏛️ Core Principles
- **Redundancy**: Deploy workloads in at least two AWS regions.  
- **Data Replication**: Ensure databases and storage are replicated across regions.  
- **Traffic Management**: Use global routing services to shift users seamlessly.  
- **Automation**: Failover must be automatic or near-automatic, not manual.  

## 🔑 Key AWS Services

### **Route 53**
- Configure **DNS failover** with health checks.  
- If the primary region fails, Route 53 directs traffic to the secondary region.  

### **AWS Global Accelerator**
- Provides static IPs that automatically route traffic to the nearest healthy region.  
- Faster failover compared to DNS because it uses AWS’s global edge network.  

### **Amazon RDS Cross-Region Read Replicas**
- Replicate databases asynchronously across regions.  
- Promote the replica to primary during failover.  

### **Amazon S3 Cross-Region Replication**
- Ensures object storage is available in multiple regions.  

### **EKS/ECS Multi-Region Deployment**
- Deploy clusters in multiple regions.  
- Use CI/CD pipelines to keep deployments consistent.  

### **AWS Transit Gateway + VPC Peering**
- For private connectivity between regions.  

## ⚙️ Implementation Steps

1. **Primary & Secondary Region Setup**  
   - Deploy full stack (compute, DB, storage, networking) in two regions.  
   - Keep configurations identical using Infrastructure as Code (CloudFormation/Terraform).  

2. **Data Replication**  
   - Enable **RDS cross-region replicas** or use **Aurora Global Database** for near real-time replication.  
   - Configure **S3 cross-region replication** for object storage.  

3. **Traffic Routing**  
   - Use **Route 53 health checks** or **Global Accelerator** to reroute traffic.  
   - Configure failover policies (primary → secondary).  

4. **Monitoring & Automation**  
   - Use **CloudWatch Alarms** to detect failures.  
   - Trigger **Lambda functions** or **Systems Manager Automation** to promote replicas and update DNS.  

5. **Testing**  
   - Regularly simulate regional outages.  
   - Validate that traffic shifts and applications recover correctly.  

## 📊 Example Flow During Failover

| **Step** | **Action** |
|----------|------------|
| Region outage | Primary region becomes unreachable |
| Health check fails | Route 53/Global Accelerator detects failure |
| Traffic reroute | Users redirected to secondary region |
| DB promotion | Cross-region replica promoted to primary |
| App recovery | Secondary region serves traffic with replicated data |

## ⚠️ Considerations
- **Latency**: Cross-region replication adds latency; Aurora Global DB minimizes this.  
- **Consistency**: Replication is usually asynchronous → possible data lag.  
- **Cost**: Running active-active across regions doubles infrastructure costs.  
- **Compliance**: Ensure data residency laws allow replication across regions.  

## ✅ Best Practice
- For **mission-critical apps** → Use **Aurora Global Database + Global Accelerator** for near-instant failover.  
- For **cost-sensitive apps** → Use **Route 53 DNS failover + RDS cross-region replicas** with manual promotion.  

# What AWS monitoring tools have you used?How would you investigate a latency increase?
* We’ve implemented observability using Prometheus for metrics, Grafana for visualization, Loki for logs, and Jaeger for distributed tracing. When latency increases, I first check Grafana dashboards for spikes, then correlate with Loki logs to see if errors occurred, and finally use Jaeger traces to pinpoint which service or dependency is causing the slowdown. This gives me a full-stack view to isolate and fix the issue quickly.

## 🔧 Tools we’ve Used

- **Prometheus** → Collects metrics (CPU, memory, request latency, custom app metrics).  
- **Grafana** → Visualizes Prometheus metrics in dashboards, sets alerts.  
- **Loki** → Centralized log aggregation, lightweight alternative to ELK.  
- **Jaeger** → Distributed tracing, shows request flow across microservices.  

Together, they give you **metrics + logs + traces**, which is the “three pillars of observability.”

## 🛠️ Investigating a Latency Increase (Step-by-Step with These Tools)

1. **Metrics (Prometheus + Grafana)**  
   - Check Grafana dashboards for spikes in **request latency, CPU, memory, I/O, or network usage**.  
   - Identify whether latency is global or tied to a specific service/endpoint.  

2. **Logs (Loki)**  
   - Query logs for errors, retries, or timeouts.  
   - Correlate log timestamps with latency spikes to see if exceptions or resource exhaustion occurred.  

3. **Traces (Jaeger)**  
   - Use Jaeger to trace slow requests end-to-end.  
   - Pinpoint which microservice or external dependency is adding latency.  
   - Look for bottlenecks like DB queries, API calls, or serialization overhead.  

4. **Correlation**  
   - Combine metrics, logs, and traces:  
     - Metrics show **when** latency increased.  
     - Logs show **what errors** occurred.  
     - Traces show **where** the bottleneck is.  

5. **Root Cause & Action**  
   - If CPU/memory is maxed → scale up or optimize code.  
   - If DB queries are slow → index/tune queries or scale RDS.  
   - If network latency → check VPC/NAT Gateway traffic or cross-region calls.  
   - If external API dependency → add caching or retries with backoff.  

## 📊 Example Workflow

| **Layer** | **Tool** | **Check** |
|-----------|----------|-----------|
| Metrics | Prometheus + Grafana | Latency, CPU, memory trends |
| Logs | Loki | Errors, retries, timeouts |
| Traces | Jaeger | Bottleneck in request path |
| Infra | Cloud provider metrics | Node health, DB performance |
