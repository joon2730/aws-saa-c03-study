# AWS SAA-C03 Study Note 2026

I wrote this note while studying for the AWS Certified Solutions Architect – Associate (SAA-C03) exam. It covers the core concepts and services, with the keywords to look for in exam questions.

**Helpful materials I found**

- **[AWS Cloud Practitioner Essentials](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7)** (AWS Skill Builder): explains the main ideas of cloud computing clearly and simply, with examples. A good place to build the basics.
- **[Adrian Cantrill's AWS Solutions Architect – Associate (SAA-C03) course](https://learn.cantrill.io/)**: a little overwhelming, as it covers a broad range of topics in medium depth. But it was very helpful for understanding how cloud architecture works in depth, and the visual materials make complex designs easy to follow.

## Table of Contents

| Section | Topics |
| --- | --- |
| **[1. AWS Fundamentals](#1-aws-fundamentals)** | [Benefits of Cloud Computing](#benefits-of-cloud-computing) · [AWS Global Infrastructure](#aws-global-infrastructure) · [The AWS Shared Responsibility Model](#the-aws-shared-responsibility-model) · [AWS Well-Architected Framework](#aws-well-architected-framework) · [Services in AWS](#services-in-aws) |
| **[2. Compute Services](#2-compute-services)** | [EC2](#ec2) · [Lambda](#lambda) · [ECS](#ecs) · [EKS](#eks) · [Fargate](#fargate) · [Elastic Beanstalk](#elastic-beanstalk) · [Compute comparison](#compute-comparison) |
| **[3. Networking](#3-networking)** | [VPC](#vpc) · [Elastic Load Balancing](#elastic-load-balancing) · [VPC Endpoints](#vpc-endpoints) · [VPC Peering & Transit Gateway](#vpc-peering--transit-gateway) · [Site-to-Site VPN & Client VPN](#site-to-site-vpn--client-vpn) · [Direct Connect](#direct-connect) · [Route 53](#route-53) |
| **[4. Edge](#4-edge)** | [CloudFront](#cloudfront) · [Global Accelerator](#global-accelerator) · [S3 Transfer Acceleration](#s3-transfer-acceleration) |
| **[5. Storage](#5-storage)** | [S3](#s3) · [EBS & Instance store](#ebs--instance-store) · [EFS](#efs) · [FSx](#fsx) · [Storage Gateway](#storage-gateway) · [AWS Backup](#aws-backup) |
| **[6. Database](#6-database)** | [RDS](#rds) · [Aurora](#aurora) · [DynamoDB](#dynamodb) · [ElastiCache](#elasticache) · [Redshift](#redshift) · [DocumentDB](#documentdb) |
| **[7. Security](#7-security)** | [IAM](#iam) · [Organizations](#organizations) · [KMS](#kms) · [Secrets Manager & Parameter Store](#secrets-manager--parameter-store) · [ACM](#acm) · [Cognito](#cognito) · [WAF & Shield](#waf--shield) · [Network Firewall](#network-firewall) · [GuardDuty, Inspector, Macie](#guardduty--inspector--macie) · [CloudTrail & Config](#cloudtrail--config) |
| **[8. Migrating to AWS](#8-migrating-to-aws)** | [Snow Family](#snow-family) · [DataSync](#datasync) · [DMS](#dms) · [Transfer Family](#transfer-family) · [Application Migration Service](#application-migration-service) |
| **[9. Application Integration](#9-application-integration)** | [SQS](#amazon-sqs) · [SNS](#amazon-sns) · [EventBridge](#amazon-eventbridge) · [Step Functions](#aws-step-functions) · [MQ](#amazon-mq) |
| **[10. Analytics](#10-analytics)** | [Kinesis Data Streams](#amazon-kinesis-data-streams) · [Data Firehose](#amazon-data-firehose) · [Athena](#amazon-athena) · [Glue](#aws-glue) · [EMR](#amazon-emr) · [OpenSearch Service](#amazon-opensearch-service) · [QuickSight](#amazon-quicksight) |
| **[11. Management & Governance](#11-management--governance)** | [CloudWatch](#amazon-cloudwatch) · [CloudFormation](#aws-cloudformation) · [Systems Manager](#aws-systems-manager) · [Trusted Advisor](#aws-trusted-advisor) |
| **[12. AI and ML](#12-ai-and-ml)** | [SageMaker AI](#amazon-sagemaker-ai) · [Bedrock](#amazon-bedrock) |

## 1. AWS Fundamentals

### Benefits of Cloud Computing

- Before cloud computing
  - Companies purchased and maintained their own servers (on-premises).
  - Huge upfront cost for the initial investment.
  - Accurately estimating the required server capacity is difficult, especially for new services.
  - Prone to over-provisioning, which leads to unnecessary cost.

- With cloud computing

  - **No upfront cost**: companies can optimize costs with various pricing options, including On-Demand, Spot and Savings Plans.
  - **No capacity guessing**: scale in and out with demand, costs aligned with usage (fixed → variable costs).
  - Supports many features that help build security, reliability (HA/DR) and scalability.

### AWS Global Infrastructure

- AWS has data centers around the world to provide high performance and resilience to global users.
- It has around 40 Regions and 127 AZs in total.
- **Region**: a physical location in the world that contains at least three Availability Zones.
- **Availability Zone (AZ)**: one or more data centers with independent power, networking and connectivity. A failure in one AZ is isolated, so it doesn’t affect the other AZs in the Region.

### The AWS Shared Responsibility Model

![AWS Shared Responsibility Model](img/01-image.png)

- To clarify who is responsible for what, AWS developed the Shared Responsibility Model. It divides responsibility between AWS and the customer, layer by layer.
- AWS: security **of** the cloud / Customer: security **in** the cloud.
- Less operational overhead → AWS takes on more responsibility. More overhead → the customer has more responsibility, but also more control.

### AWS Well-Architected Framework

- AWS also developed a framework for assessing and improving cloud workloads. It consists of six pillars, each grouping key design decisions: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability.

| Pillars | Definition | Things to consider | Related Services |
| --- | --- | --- | --- |
| Operational Excellence | Focuses on operations, monitoring, automation, and continuous improvement |   IaC, small reversible changes, deployment strategies (blue/green, canary), monitoring |  |
| Security | Protects systems and data through best practices like least privilege and data integrity |  Least privilege, logging, encryption at rest and in transit |  |
| Reliability | Emphasizes recovering from failures and adapting to changing demand. |  High availability, fault tolerance, Multi-AZ, automatic recovery, backups and DR |  |
| Performance Efficiency | Encourages using the right resources for the job and adjusting as needs evolve |  Right resource types, serverless, caching | CloudFront |
| Cost Optimization | Helps control and reduce costs through right-sizing and smart resource management. |  Pay-as-you-go, right-sizing, Savings Plans and Spot |  |
| Sustainability | Promotes energy-efficient design and environmentally conscious resource usage |  High utilization, serverless, Graviton |  |

- **Details**: [AWS Well-Architected Framework docs](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html)

### Services in AWS

- AWS offers over 200 services across many categories, from compute, networking, storage and databases to analytics and ML/AI.
  - [Overview of Amazon Web Services (whitepaper)](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html)
- **Global vs regional vs AZ-level**: a service’s scope decides how far it reaches and what can fail together.
  - **Global (IAM, Route 53, CloudFront)**: one service for the whole account, not tied to a Region.
  - **Regional (S3, Lambda, DynamoDB)**: runs in one Region and AWS spreads it across that Region’s AZs, so one AZ failure doesn’t take it down.
  - **AZ-level (EC2, EBS, subnets)**: lives in a single AZ; for high availability, you deploy across multiple AZs yourself.
- **Unmanaged vs managed vs fully managed**: the more AWS manages, the less you operate yourself, which ties back to the Shared Responsibility Model.
  - **Unmanaged (EC2)**: AWS runs the hardware; you manage the OS, patching, scaling and backups.
  - **Managed (RDS)**: AWS also handles OS patching, backups and failover; you choose the instance size and manage the database settings, data and access.
  - **Fully managed (Lambda, DynamoDB, S3)**: no servers to manage; AWS handles the infrastructure, scaling and availability; you manage only your code, data and permissions.
- **Access**: Management Console, CLI, SDKs, all through the same AWS APIs.

## 2. Compute Services

### EC2

<img src="img/icons/ec2.svg" width="28" align="absmiddle" alt=""> &nbsp;Elastic Compute Cloud

- Virtual servers rented from AWS. You manage the OS and apps; AWS manages the hardware and hypervisor.
- **AZ-level service**: an instance runs in one subnet in one AZ. If that AZ fails, so does the instance → run instances in multiple AZs for HA.
- **AMI**: template for the OS and pre-installed software. AMIs are Region-specific, so copy one to use it in another Region; can be shared with other accounts.
- **User data**: a script that runs once at first boot (install packages, start the app). This is called bootstrapping.
- **Instance type**: size and family of the server.
  - General (T, M), Compute (C), Memory (R, X), Accelerated (P, G), Storage (I, D)
  - **T = burstable**: earns CPU credits while idle, spends them during spikes.
- **Pricing**
  - **On-Demand**: no commitment. For short or unpredictable workloads.
  - **Reserved Instances / Savings Plans**: 1–3 yr commitment, up to \~72% off. For steady workloads.
  - **Spot**: up to 90% off, reclaimed with a 2-min warning. Only for jobs that can be interrupted.
  - **Dedicated Host**: a whole physical server. For per-core licensing (BYOL).
  - **Dedicated Instance**: hardware not shared with other accounts, but no control over the server.
- **Connecting to an instance**
  - **SSH with a key pair**: AWS keeps the public key, you keep the private key (.pem). Needs port 22 open in the security group.
  - **EC2 Instance Connect**: SSH from the browser or CLI. AWS pushes a temporary key for 60 seconds, so no key to manage. Still needs port 22.
  - **Session Manager (Systems Manager)**: shell access with no SSH key and no inbound port. The SSM Agent on the instance connects out to AWS; access is controlled by IAM and sessions can be logged to S3 or CloudWatch.
  - **Bastion host**: a jump server in a public subnet used to reach private instances. Session Manager removes the need for one.
- **Instance role**
  - An IAM role can be attached to an EC2 instance through an instance profile, so the instance can access allowed AWS resources with temporary credentials.
  - The temporary credentials are delivered through the instance metadata service (IMDS, 169.254.169.254), along with other metadata such as the instance ID, IP address and AMI ID. Permanent access keys are never stored on the instance.
- **Placement groups**
  - **Cluster**: same rack in one AZ. Lowest latency, highest throughput (HPC).
  - **Spread**: each instance on separate hardware, max 7 per AZ. For a few critical instances.
  - **Partition**: groups of instances on separate racks. For big distributed systems (Hadoop, Kafka).
- **Status checks**: system check (AWS hardware, network) and instance check (your OS). Auto Recovery moves the instance to new hardware when the system check fails.
- **Stopped instance**: no compute charge, but you still pay for its EBS volumes. Termination protection blocks accidental deletion.

### Lambda

<img src="img/icons/lambda.svg" width="28" align="absmiddle" alt=""> &nbsp;Serverless functions

- Code that runs on AWS only when an event triggers it. You write the function; AWS runs and scales the servers.
- **Limits**: max 15 min per run, up to 10 GB memory (CPU scales with memory), container image up to 10 GB.
- **Execution role**: IAM role that gives the function its permissions (e.g. write to DynamoDB, read from S3).
- **Invocation types**
  - **Synchronous**: the caller waits for the result (API Gateway, ALB).
  - **Asynchronous**: Lambda queues the event and retries on failure; failed events go to a DLQ or destination (S3, SNS, EventBridge).
  - **Event source mapping**: Lambda polls the source and pulls batches (SQS, Kinesis, DynamoDB Streams).
- **Networking**: by default runs outside your VPC and can reach the internet. Put it in a VPC to reach private resources (e.g. RDS); internet access then needs a NAT gateway.
- **Concurrency**: 1,000 per Region by default.
  - **Reserved concurrency**: caps or guarantees capacity for one function.
  - **Provisioned concurrency**: keeps instances warm, so no cold starts.
- Not for jobs longer than 15 min → use ECS/Fargate or AWS Batch.

### ECS

<img src="img/icons/ecs.svg" width="28" align="absmiddle" alt=""> &nbsp;Elastic Container Service

- Containers run and managed by AWS. You define the containers; AWS starts, scales and restarts them.
- **Container**: an app packaged with its libraries and settings as an image, so it runs the same everywhere.
- **ECR (Elastic Container Registry)**: private registry where container images are stored.
- **Cluster**: logical group where tasks run.
- **Task definition**: blueprint of a container: image, CPU, memory, ports, IAM role.
- **Task**: one running copy of a task definition.
- **Service**: keeps a set number of tasks running, replaces failed ones, and registers them with an ALB.
- **IAM roles**
  - **Task role**: permissions for the app inside the container (e.g. read S3).
  - **Task execution role**: lets ECS pull the image from ECR and send logs to CloudWatch.
- **Launch type**: where the tasks run.
  - **EC2**: you manage the instances. More control, can use Reserved/Spot.
  - **Fargate**: AWS manages the servers. Least operational overhead.

### EKS

<img src="img/icons/eks.svg" width="28" align="absmiddle" alt=""> &nbsp;Elastic Kubernetes Service

- Kubernetes run by AWS. AWS manages the control plane across multiple AZs; you run your workloads.
- **Pod**: Kubernetes’ smallest unit, one or more containers (like an ECS task).
- **Worker nodes**: managed node groups, self-managed EC2, or Fargate.
- Pick when the team already uses Kubernetes, or needs portability across clouds and on-premises (EKS Anywhere).
- No Kubernetes requirement in the question → ECS is usually simpler.

### Fargate

<img src="img/icons/fargate.svg" width="28" align="absmiddle" alt=""> &nbsp;Serverless containers

- Containers without servers, for ECS and EKS. You set CPU and memory per task; AWS runs the servers underneath.
- No instances to choose, patch or scale. Billed per vCPU and memory per second.
- Each task runs in its own isolated environment.
- No host access, no GPU. If a question says “containers + least operational overhead”, the answer is Fargate.

### Elastic Beanstalk

<img src="img/icons/elastic-beanstalk.svg" width="28" align="absmiddle" alt=""> &nbsp;Platform as a service

- A web app deployed from just your code. You upload the code (Java, .NET, Node.js, Python, PHP, Ruby, Go, Docker), and AWS sets up EC2, Auto Scaling, ELB and monitoring.
- You still own and can change those resources. Beanstalk itself is free; you pay for what it creates.
- **Deployment policies**
  - **All at once**: fastest, but downtime.
  - **Rolling**: updates a few instances at a time, reduced capacity during deploy.
  - **Rolling with additional batch**: launches extra instances first, full capacity kept.
  - **Immutable**: new instances in a new ASG, then swap. Safest rollback.
  - **Blue/green**: a separate environment, then swap URLs.

### Compute comparison

| Service | You manage servers? | Run time limit | Pick when |
| --- | --- | --- | --- |
| EC2 | Yes | None | Full OS control |
| Lambda | No | 15 min | Short, event-driven tasks |
| ECS / EKS on EC2 | Yes | None | Containers, control over hosts |
| ECS / EKS on Fargate | No | None | Containers, no servers |
| Elastic Beanstalk | No (AWS sets it up) | None | Quick deploy of a web app |

## 3. Networking

### VPC

<img src="img/icons/vpc.svg" width="28" align="absmiddle" alt=""> &nbsp;Virtual Private Cloud

- Your own virtual network inside AWS, isolated from all other networks. You launch resources such as EC2 instances into it. Each VPC belongs to one account and one Region.
- **Default and custom VPCs**
  - **Default VPC**: AWS makes one in every Region, already connected to the internet. All its subnets are public.
  - **Custom VPC**: you make it. It has no internet access until you add it.
- **Dividing the network**
  - **CIDR block**: the VPC’s IP range, e.g. 10.0.0.0/16. Don’t overlap with other VPCs or on-premises networks, or you can’t connect them later.
  - **Subnet**: a slice of that range, in one AZ. Use subnets in at least two AZs for high availability.
- **Where traffic can go**: each subnet follows a **route table**, which decides where traffic leaving it goes.
  - **Public subnet**: has a route to an **internet gateway (IGW)**, which connects the VPC to the internet both ways. An instance here also needs a public IP. An **Elastic IP** is one that stays the same until you release it.
  - **Private subnet**: has no route to an IGW, so the internet can’t reach it. For app servers and databases.
  - **NAT gateway**: lets a private subnet reach out to the internet, e.g. for updates, while nothing outside can start a connection in. It sits in a public subnet in one AZ, so make one per AZ for high availability. Charged per hour and per GB.
  - **Egress-only internet gateway**: does the same job for IPv6.
- **What traffic is allowed**: incoming traffic must pass the NACL of the subnet, then the security group of the instance.

  | | NACL | Security group |
  | --- | --- | --- |
  | Protects | A whole subnet | An instance |
  | Rules | Allow and deny, checked in number order | Allow only |
  | Return traffic | Needs its own rule (stateless) | Allowed automatically (stateful) |
  | Good for | Blocking a specific IP | Allowing only another security group, e.g. the DB accepts only the app servers |

- **VPC Flow Logs**: records of IP traffic in the VPC, sent to CloudWatch Logs or S3. For troubleshooting and security checks.

![Traffic in a VPC: from the internet through the IGW, NACL and security group to a web server in a public subnet; an app server in a private subnet goes out through the NAT gateway](img/vpc.png)

### Elastic Load Balancing

<img src="img/icons/elastic-load-balancing.svg" width="28" align="absmiddle" alt=""> &nbsp;ALB · NLB · GWLB

- Incoming traffic spread across many targets in multiple AZs. Unhealthy targets stop getting traffic.
- **Types**
  - **ALB**: layer 7 (HTTP/HTTPS). Routes by path, host or header. Targets: EC2, ECS, IPs, Lambda. Works with WAF.
  - **NLB**: layer 4 (TCP/UDP/TLS). Millions of requests per second, ultra-low latency, one static IP per AZ.
  - **GWLB**: layer 3. Sends traffic through third-party firewalls or inspection appliances.
- **Target group**: the set of targets a load balancer forwards to, with its health check.
- **Health check**: use ELB health checks in the Auto Scaling group, so instances with a broken app get replaced.
- **Deregistration delay (connection draining)**: lets in-flight requests finish before a target is removed. Default 300 s.
- **Sticky sessions**: keeps a user on the same target, using a cookie.
- **Cross-zone load balancing**: spreads traffic evenly over targets in all AZs.
- **SSL/TLS offload**: the load balancer handles HTTPS with an ACM certificate.

### VPC Endpoints

<img src="img/icons/vpc-endpoints.svg" width="28" align="absmiddle" alt=""> &nbsp;Gateway · Interface (PrivateLink)

- **PrivateLink**: a scalable technology that lets clients in a VPC reach services outside it privately, as if they were in the VPC, with no internet connection.
- **Gateway endpoint**: an older option that doesn’t use PrivateLink. S3 and DynamoDB only, added as a route in the route table, free. Works only from inside the VPC.
- **Interface endpoint**: the unit that delivers PrivateLink, a network interface (ENI) with a private IP in your subnet. Works for most AWS services, including S3. Charged per hour and per GB.
- PrivateLink also lets you offer your own service (behind an NLB) to other VPCs and accounts as an endpoint service, without peering.

### VPC Peering & Transit Gateway

<img src="img/icons/vpc-peering-transit-gateway.svg" width="28" align="absmiddle" alt=""> &nbsp;Connecting VPCs

- Private connections between VPCs.
- **VPC Peering**: a direct one-to-one link between two VPCs, across accounts and Regions.
  - **Not transitive**: A–B and B–C does not give A–C.
  - CIDRs must not overlap. Route tables are updated on both sides.
- **Transit Gateway**: a central hub connecting many VPCs and on-premises networks (VPN, Direct Connect).
  - Transitive routing. Separate route tables control which VPCs can talk to each other.

### Site-to-Site VPN & Client VPN

<img src="img/icons/site-to-site-vpn-client-vpn.svg" width="28" align="absmiddle" alt=""> &nbsp;Encrypted tunnels over the internet

- Encrypted connections into AWS over the public internet.
- **Site-to-Site VPN**: links a whole office or data center to a VPC.
  - **AWS side**: virtual private gateway or Transit Gateway. Your side: customer gateway.
  - Two tunnels for redundancy. Set up in minutes; speed depends on the internet.
- **Client VPN**: individual users connect from their laptops.
- **Common uses**: a quick hybrid connection, or a backup for Direct Connect.

### Direct Connect

<img src="img/icons/direct-connect.svg" width="28" align="absmiddle" alt=""> &nbsp;Private line to AWS

- A dedicated physical line from your data center to AWS, not over the internet.
- Consistent speed and latency. 1, 10 or 100 Gbps dedicated, or smaller hosted connections. Takes weeks to set up.
- Not encrypted by default → run a Site-to-Site VPN over it for encryption.
- **Virtual interfaces**: private VIF (to a VPC), public VIF (to public services like S3), transit VIF (to a Transit Gateway).
- **Direct Connect Gateway**: one connection reaching VPCs in many Regions.
- **Resilience**: one line is a single point of failure → two connections at two locations, or a VPN as backup.

### Route 53

<img src="img/icons/route-53.svg" width="28" align="absmiddle" alt=""> &nbsp;DNS

- **AWS’s DNS**: turns names like example.com into IP addresses, and checks whether endpoints are healthy.
- **Hosted zone**: the DNS records for a domain. Public (internet) or private (inside your VPCs).
- **Records**
  - **A / AAAA**: name → IPv4 / IPv6 address.
  - **CNAME**: name → another name. Not allowed at the root domain (example.com).
  - **Alias**: AWS-only. Points to ALB, CloudFront, S3 website and more; works at the root domain; queries are free.
- **Health checks**: monitor endpoints; used by failover routing.
- **Routing policies**
  - **Simple**: one record, no health checks.
  - **Failover**: active-passive. The secondary answers when the primary is unhealthy.
  - **Weighted**: split by percentage (e.g. 90/10 to test a new version).
  - **Latency**: to the Region with the lowest latency for the user.
  - **Geolocation**: by the user’s country or continent (local content, compliance).
  - **Geoproximity**: by distance, with a bias to shift more or less traffic.
  - **Multivalue answer**: up to 8 healthy records, simple spreading.
  - **IP-based**: by the user’s IP range.

## 4. Edge

### CloudFront

<img src="img/icons/cloudfront.svg" width="28" align="absmiddle" alt=""> &nbsp;Content delivery network (CDN)

- Copies of your content cached near users around the world (a CDN). Pages load faster and your origin servers get fewer requests.
- **Edge location**: a small AWS site for caching, separate from Regions and AZs. There are hundreds worldwide.
  - **Regional edge cache**: a bigger cache between edge locations and the origin, for less popular content.
- **Origin**: where the original content lives: S3 bucket, ALB, EC2, or any HTTP server.
- **Distribution**: one CloudFront setup with its own domain (xxx.cloudfront.net).
  - **Behaviors**: route by path, e.g. /images/\* → S3, /api/\* → ALB. Serves both static and dynamic content.
- **Caching**
  - **TTL**: how long an object stays in the cache.
  - **Invalidation**: removes objects from the cache before the TTL ends (e.g. after a deploy).
- **Security**
  - **OAC (Origin Access Control, replaces OAI)**: the S3 bucket can only be read through CloudFront, not directly.
  - Signed URL (one file) / Signed cookie (many files): for private or paid content.
  - HTTPS with an ACM certificate (must be in us-east-1). Works with WAF and Shield for attack protection.
  - **Geo restriction**: allow or block whole countries.
- **Code at the edge**
  - **CloudFront Functions**: very light JavaScript, runs at every edge location (header rewrites, redirects).
  - **Lambda@Edge**: heavier logic, can call other services (auth, A/B testing).

### Global Accelerator

<img src="img/icons/global-accelerator.svg" width="28" align="absmiddle" alt=""> &nbsp;Fast path over the AWS network

- A faster, more reliable path into your app for users around the world. Traffic enters AWS’s private network at the nearest edge location instead of crossing the public internet.
- **2 static anycast IPs**: fixed entry points for the app. Endpoints behind them can change without clients noticing.
- **Endpoints**: ALB, NLB, EC2, Elastic IP, in one or more Regions. Health checks send traffic away from a failed Region in under a minute.
- No caching.
- **vs CloudFront**
  - **CloudFront**: HTTP/HTTPS content, caching.
  - **Global Accelerator**: any TCP/UDP traffic (gaming, VoIP, IoT), static IPs, fast Regional failover.

### S3 Transfer Acceleration

<img src="img/icons/s3-transfer-acceleration.svg" width="28" align="absmiddle" alt=""> &nbsp;Faster uploads to S3 via edge locations

- Faster uploads to S3 from far away. Files enter at the nearest edge location, then travel over AWS’s network to the bucket.
- For large files uploaded from far away. Turn it on per bucket and use the accelerate endpoint.
- Combine with multipart upload (splits a big file into parts sent in parallel).

## 5. Storage

### S3

<img src="img/icons/s3.svg" width="28" align="absmiddle" alt=""> &nbsp;Simple Storage Service

- Object storage for any amount of data. Files are stored as objects in buckets and reached over HTTPS; AWS handles durability (11 nines) and scaling.
- **Bucket**: container for objects. Name is globally unique; the bucket lives in one Region.
- **Object**: a file plus metadata, up to 5 TB. Key: the object’s full name; “folders” are just part of the key.
- **Access**
  - **Block Public Access**: on by default, keeps buckets private.
  - **Bucket policy**: resource-based JSON policy on the bucket (e.g. allow another account, require HTTPS).
  - **IAM policy**: what a user or role can do in S3. ACLs: legacy, usually disabled.
  - **Presigned URL**: time-limited link to download or upload one object without AWS credentials.
- **Versioning**: keeps every version of an object, protecting against overwrites and deletes. MFA Delete adds a second check.
- **Encryption**: SSE-S3 (default, AWS-managed keys), SSE-KMS (your KMS key, use logged in CloudTrail), SSE-C (you provide the key), or client-side.
- **Replication**: CRR (Cross-Region) and SRR (Same-Region). Versioning must be on in both buckets.
- **Object Lock**: WORM. Objects can’t be deleted or changed for a set time (governance or compliance mode).
- **Performance**: multipart upload (recommended over 100 MB, required over 5 GB), Transfer Acceleration, byte-range fetches.
- **Event notifications**: run Lambda, SQS, SNS or EventBridge when objects are created or deleted.
- **Static website hosting**: serves HTML straight from a bucket, usually behind CloudFront.
- **Storage classes**: the less often you read data, the cheaper it is to store, but the more it costs to retrieve.

  | Class | Access pattern | Retrieval | Min. duration |
  | --- | --- | --- | --- |
  | Standard | Frequent | Milliseconds | None |
  | Intelligent-Tiering | Unknown or changing (moves tiers automatically, no retrieval fee) | Milliseconds | None |
  | Standard-IA | Infrequent | Milliseconds, retrieval fee | 30 days |
  | One Zone-IA | Infrequent, one AZ only (for re-creatable data) | Milliseconds, retrieval fee | 30 days |
  | Glacier Instant Retrieval | About once a quarter | Milliseconds | 90 days |
  | Glacier Flexible Retrieval | Archive | 1–5 min / 3–5 h / 5–12 h | 90 days |
  | Glacier Deep Archive | Long-term archive, cheapest | 12–48 h | 180 days |
  - **Lifecycle policy**: rules that move objects to cheaper classes, or delete them, after N days.

### EBS & Instance store

<img src="img/icons/ebs-instance-store.svg" width="28" align="absmiddle" alt=""> &nbsp;Block storage for EC2

- Network disks for EC2 that keep their data when the instance stops. A volume lives in one AZ and attaches to instances in that AZ.
- **Volume types**
  - **gp3 / gp2 (General Purpose SSD)**: most workloads. gp3 gives 3,000 IOPS at any size and sets IOPS and throughput separately, and is cheaper. gp2’s IOPS grow with size (3 IOPS per GB).
  - **io2 / io1 (Provisioned IOPS SSD)**: high, steady IOPS for critical databases. Supports Multi-Attach (several instances, same AZ).
  - **st1 (Throughput HDD)**: large sequential data like logs. sc1 (Cold HDD): cheapest, rarely accessed. HDD can’t be a boot volume.
- **Snapshot**: incremental point-in-time backup stored in S3. Can be copied to other Regions and restored into any AZ. Fast Snapshot Restore removes the slow first reads.
- Encryption with KMS. To encrypt an existing unencrypted volume: snapshot → copy with encryption → new volume.
- **Instance store**: disks physically on the host. Very high IOPS and included in the price, but data is lost when the instance stops or the hardware fails. For caches, buffers, temporary data.

### EFS

<img src="img/icons/efs.svg" width="28" align="absmiddle" alt=""> &nbsp;Elastic File System

- Shared file system for Linux that many EC2 instances, containers and Lambda functions mount at the same time, across AZs. Grows and shrinks on its own.
- NFS protocol, Linux only. A mount target in each AZ.
- **Storage classes**: Standard and Infrequent Access (also One Zone versions), moved by lifecycle policies.
- **Throughput modes**: Elastic, Bursting or Provisioned.

### FSx

<img src="img/icons/fsx.svg" width="28" align="absmiddle" alt=""> &nbsp;Managed Windows / Lustre file systems

- Managed file systems from other vendors, for when EFS doesn’t fit.
- **FSx for Windows File Server**: SMB, Active Directory, NTFS permissions. For Windows file shares.
- **FSx for Lustre**: very fast storage for HPC and ML; can link to an S3 bucket.
- **FSx for NetApp ONTAP / OpenZFS**: move existing NetApp or ZFS workloads as they are.

### Storage Gateway

<img src="img/icons/storage-gateway.svg" width="28" align="absmiddle" alt=""> &nbsp;On-premises access to AWS storage

- A virtual appliance in your data center that lets local apps use AWS storage, with a local cache for recent data.

  | Type | Protocol | Stored in | Use case |
  | --- | --- | --- | --- |
  | S3 File Gateway | NFS / SMB | S3, as objects | File shares backed by S3 |
  | FSx File Gateway | SMB | FSx for Windows File Server | Low-latency local access to Windows file shares |
  | Volume Gateway | iSCSI | S3, as EBS snapshots | Block storage. Cached mode: primary data in S3. Stored mode: primary data on-premises, backed up to S3 |
  | Tape Gateway | iSCSI (virtual tape library) | S3, archived to Glacier / Deep Archive | Replace physical tape backups |

### AWS Backup

<img src="img/icons/backup.svg" width="28" align="absmiddle" alt=""> &nbsp;Central backups

- One place to schedule, keep and copy backups for many services: EC2, EBS, RDS, Aurora, DynamoDB, EFS, FSx.
- **Backup plan**: schedule + retention. Backup vault stores them; Vault Lock makes them undeletable (WORM).
- Cross-Region and cross-account copies for disaster recovery.

## 6. Database

### RDS

<img src="img/icons/rds.svg" width="28" align="absmiddle" alt=""> &nbsp;Relational Database Service

- A managed relational database service for MySQL, PostgreSQL, MariaDB, Oracle and SQL Server. Each DB instance runs on its own compute with its own EBS storage; AWS handles patching, backups and failover, and you choose the instance size and storage.
- **vs a database on EC2**: EC2 gives full control (OS access, any engine or plugin) but you run everything yourself. RDS trades that control for much less operational work.
- **Availability**
  - **Multi-AZ (DB instance)**: a synchronous standby in another AZ of the same Region. No data loss, automatic failover in about 1–2 minutes, same endpoint. The standby can’t serve reads.
  - **Multi-AZ DB cluster**: one writer and two readable standbys in three AZs, faster failover. MySQL and PostgreSQL only.
  - Synchronous replication only works within a Region; across Regions, replication is always asynchronous.
- **Scaling**
  - **Read replicas**: asynchronous copies that take read traffic off the primary, up to 15. Can be in the same AZ, another AZ or another Region. Promoting one is manual and may lose the latest writes.
  - **Scale up**: change to a larger instance class (brief downtime). Storage autoscaling grows the disk automatically.
  - **Writes don’t scale out**: there is only one writer.
- **Disaster recovery**: combine Multi-AZ (HA in the Region) with a cross-Region read replica (promote it if the Region fails).
- **Backup and recovery**
  - **Automated backups**: kept 1–35 days, with point-in-time restore.
  - **Manual snapshots**: kept until you delete them; can be copied to other Regions.
- **Security**
  - Encryption at rest with KMS is chosen at creation. To encrypt an existing DB: snapshot → encrypted copy → restore.
  - **IAM database authentication**: MySQL and PostgreSQL can log in with a short-lived token instead of a password.
- **RDS Proxy**: pools and reuses connections. For Lambda opening many short connections; also speeds up failover.

### Aurora

<img src="img/icons/aurora.svg" width="28" align="absmiddle" alt=""> &nbsp;AWS-built relational database

- A fully managed relational database engine designed by AWS for high performance and reliability, compatible with MySQL and PostgreSQL. Unlike RDS, where each DB instance has its own storage, Aurora runs as a DB cluster that separates compute from storage.
- **DB cluster**
  - **Compute layer**: one primary (writer) instance and up to 15 Aurora Replicas (readers). Writer endpoint for writes; reader endpoint spreads reads.
  - **Storage layer**: one shared cluster volume, 6 copies across 3 AZs, grows automatically up to 128 TB.
- Because replicas read the same volume, replica lag is low and failover usually takes under 30 seconds.
- **Scaling**: Aurora Auto Scaling adds or removes replicas with demand. Aurora Serverless v2 scales capacity automatically, for unpredictable or intermittent workloads.
- **Aurora Global Database**: one primary Region and up to 5 read-only Regions, replication under 1 second, Regional failover in about a minute.

### DynamoDB

<img src="img/icons/dynamodb.svg" width="28" align="absmiddle" alt=""> &nbsp;Serverless NoSQL

- Serverless NoSQL key-value database with single-digit millisecond latency at any scale. No servers to manage; access is controlled by IAM.
- Table → items → attributes. Primary key: partition key, optionally with a sort key.
- **Capacity**: On-demand (pay per request, unpredictable traffic) or Provisioned (set read/write capacity, with auto scaling).
- **Indexes**: GSI (different keys, add any time) and LSI (same partition key, only at table creation).
- **DAX**: in-memory cache in front of DynamoDB, microsecond reads, almost no code changes.
- **Streams**: ordered log of item changes, often used to trigger Lambda.
- **Global Tables**: multi-Region, multi-active replication.
- TTL deletes expired items automatically. Point-in-time recovery up to 35 days.

### ElastiCache

<img src="img/icons/elasticache.svg" width="28" align="absmiddle" alt=""> &nbsp;In-memory cache

- Managed in-memory cache placed in front of a database for sub-millisecond reads.
- **Redis OSS / Valkey**: replication, Multi-AZ failover, backups, rich data types.
- **Memcached**: simple and multi-threaded, no replication or persistence.
- **Uses**: caching query results, storing user sessions, leaderboards.
- The app must be changed to use the cache (lazy loading or write-through).

### Redshift

<img src="img/icons/redshift.svg" width="28" align="absmiddle" alt=""> &nbsp;Data warehouse

- **Data warehouse for analytics**: SQL queries over large amounts of structured data, stored in columns.
- **Cluster**: a leader node plus compute nodes, in one AZ. Redshift Serverless also available.
- **Redshift Spectrum**: queries data in S3 directly, without loading it.
- Data loads from S3 (COPY), Kinesis Data Firehose or DMS.

### DocumentDB

<img src="img/icons/documentdb.svg" width="28" align="absmiddle" alt=""> &nbsp;MongoDB-compatible

- Managed document database compatible with MongoDB. Storage across 3 AZs, like Aurora.

- **Other purpose-built databases**: Neptune (graph), Keyspaces (Cassandra), Timestream (time series).

## 7. Security

### IAM

<img src="img/icons/iam.svg" width="28" align="absmiddle" alt=""> &nbsp;Identity and Access Management

- A global service that controls who can do what in your AWS account.
- **How a request works**
  1. **Principal**: a person or app sends a request to AWS.
  2. **Authentication**: the principal proves which user or role it is, e.g. with a password or access keys.
  3. **Authorization**: AWS checks the policies to see what that identity can do.
- **Identities**

  | | What it is | Credentials |
  | --- | --- | --- |
  | Root user | The account owner, with full access. Turn on MFA and avoid daily use | Long-term |
  | User | One person or app you can name | Long-term |
  | Group | A set of users that share permissions. Can’t sign in, be a principal or contain other groups | None |
  | Role | An identity that many principals can assume (borrow) for a while | Temporary |

  - **A role has two kinds of policies**
    - **Trust policy**: who can assume the role.
    - **Permissions policy**: what they can do after assuming it.
  - **Prefer a role over a user** when possible, e.g. for AWS services, other accounts and external logins.
    - A role gives temporary credentials, issued by **STS** (Security Token Service). If someone steals them, they stop working within hours.
    - A user’s access key never expires. If someone steals it, they can use it until you disable it.
  - **Limits**: 5,000 users per account, 10 groups per user. So an app with many customers uses federation, not IAM users.
- **Policy**: a JSON document that says what is allowed or denied. New users and roles can do nothing until a policy allows it.

  ```json
  {
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::photos/*"
    }]
  }
  ```

  - The resource is written as an **ARN**, a unique name across all AWS accounts: `arn:partition:service:region:account-id:resource`
  - `arn:aws:s3:::photos` is the bucket; `arn:aws:s3:::photos/*` is the objects inside. One doesn’t include the other.
  - **Where a policy is attached**

    | | Identity-based | Resource-based |
    | --- | --- | --- |
    | Attached to | User, group or role | Resource, e.g. S3 bucket |
    | Answers | What can I do? | Who can use me? |

    - A resource-based policy isn’t attached to an identity, so it must also name who it applies to (`Principal`).
  - **Managed vs inline** (identity-based policies)
    - **Managed**: reusable. Attach one policy to many identities.
    - **Inline**: belongs to one identity. For exceptions.
- **Which policy wins**: several policies can apply to one request, so AWS checks them all.
  1. An explicit Deny always wins.
  2. Otherwise, one Allow is enough.
     - **Exception, KMS keys**: an identity-based policy works only if the key policy turns this on. The default key policy does.
     - **Accounts in an organization**: the SCP must allow it too. See [Organizations](#organizations).
  3. With neither, the request is denied.
- **Access from outside the account**
  - **Another AWS account**: both accounts must allow it, because each controls only its own side. Two ways:
    - **Resource-based policy**: name the outside user in it, e.g. in a bucket policy. For sharing one resource.
    - **Role**: let them assume a role in your account. For access to many services.
  - **Federation**: sign in with an outside account (Google, Active Directory), then get a role. For employees across many AWS accounts, use IAM Identity Center.

### Organizations

<img src="img/icons/organizations.svg" width="28" align="absmiddle" alt=""> &nbsp;Multi-account management

- Companies often use separate accounts for each team or environment. Organizations manages them all from one **management account**; the others are **member accounts**.
- **How accounts are arranged**: a tree, where a policy applies to everything below it.

  ```
  Root
  ├── Management account
  ├── OU: Prod
  │   ├── Account A
  │   └── OU: Payments
  │       └── Account B
  └── OU: Dev
      └── Account C
  ```

  - **Root**: the top of the tree. Not the same as an account’s root user.
  - **OU (organizational unit)**: a group of accounts. It can contain other OUs.
  - An account can belong to only one organization at a time.
- **Consolidated billing**: one bill for all accounts. Their usage is added together, so volume discounts come sooner.
- **SCP (service control policy)**: sets the most that users and roles in member accounts can do. Attach it to the root, an OU or an account.
  - It only limits, never grants. Users still need an IAM policy that allows the action.
  - It limits even the root user of a member account, so an account’s own admin can’t get around it.
  - It never applies to the management account, even when attached to the root.
  - Some organizations are set up only to share a bill. To use SCPs, they must turn on **all features**.
- **Sharing with other accounts in the organization**
  - **Open a bucket to all of them**: instead of listing every account ID in the bucket policy, add the condition `aws:PrincipalOrgID` with your organization’s ID. Accounts that join later get access too.
  - **Use one subnet or transit gateway together**: create it in one account and share it with **AWS RAM (Resource Access Manager)**. The other accounts can use it, but the owner still manages it.
- **Control Tower**: sets up a new multi-account environment with best-practice rules (guardrails). It uses Organizations underneath.

### KMS

<img src="img/icons/kms.svg" width="28" align="absmiddle" alt=""> &nbsp;Key Management Service

- A Regional service that keeps encryption keys safe and controls who can use them. S3, EBS and RDS use it to encrypt your data.
- **How it works**
  - A KMS key never leaves KMS unencrypted. To use it, you or an AWS service must ask KMS.
  - So every use can be checked (who is allowed) and logged (in CloudTrail).
  - KMS directly encrypts only up to 4 KB. For larger data, it gives out a data key to encrypt the data with, and the KMS key protects that data key. This is [envelope encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html).
- **Who can use a key**
  - Each KMS key has a **key policy**, a resource-based policy that says who can use and manage it.
  - Access to the data isn’t enough. Whoever reads it must also be allowed to use the key, e.g. reading an encrypted S3 object needs both `s3:GetObject` and `kms:Decrypt`.
  - The same goes for another account: to share an encrypted snapshot, also allow that account in the key policy.
- **Two types of KMS keys**: AWS managed keys need no setup. Choose a customer managed key when you need control over it.

  | | AWS managed key | Customer managed key |
  | --- | --- | --- |
  | Who controls it | AWS | You |
  | Change the key policy | No, so it can’t be shared with another account | Yes |
  | Rotation | Every year | You turn it on; every year by default |

- **Multi-Region keys**: a KMS key normally works only in its own Region. These work in several, so data encrypted in one Region can be decrypted in another.
- **CloudHSM**: your own dedicated hardware for keys, when compliance doesn’t allow a shared service.

### Secrets Manager & Parameter Store

<img src="img/icons/secrets-manager-parameter-store.svg" width="28" align="absmiddle" alt=""> &nbsp;AWS Secrets Manager &amp; SSM Parameter Store

- Safe storage for passwords, API keys and settings, so apps fetch them at runtime instead of hard-coding them.
- **Secrets Manager**: automatic rotation (built in for RDS, Aurora, Redshift, DocumentDB), cross-Region replication. Paid per secret.
- **SSM Parameter Store**: settings and secrets (SecureString encrypted with KMS). Free standard tier, no built-in rotation.

### ACM

<img src="img/icons/acm.svg" width="28" align="absmiddle" alt=""> &nbsp;Certificate Manager

- Free public SSL/TLS certificates for HTTPS, renewed automatically.
- Used with ELB, CloudFront and API Gateway, not installed directly on EC2.
- For CloudFront, the certificate must be in us-east-1.

### Cognito

<img src="img/icons/cognito.svg" width="28" align="absmiddle" alt=""> &nbsp;Sign-in for app users

- Sign-up and sign-in for the users of your web or mobile app (not for AWS staff).
- **User pools**: user directory and login (email/password, Google, Facebook, SAML). Returns tokens; works with ALB and API Gateway.
- **Identity pools**: give app users temporary AWS credentials, e.g. to upload straight to S3.

### WAF & Shield

<img src="img/icons/waf-shield.svg" width="28" align="absmiddle" alt=""> &nbsp;Web and DDoS protection

- Protection for web apps against common attacks and DDoS.
- **WAF**: layer 7 firewall on CloudFront, ALB, API Gateway and AppSync. A web ACL holds rules: SQL injection, XSS, IP lists, geo match, rate limits, AWS Managed Rules.
- **Shield Standard**: free, automatic protection from common layer 3/4 DDoS attacks.
- **Shield Advanced**: paid. Stronger DDoS protection, 24/7 response team, refunds for scaling costs during an attack.

### Network Firewall

<img src="img/icons/network-firewall.svg" width="28" align="absmiddle" alt=""> &nbsp;VPC traffic inspection

- Managed firewall for traffic in and out of a VPC, with stateful inspection, intrusion prevention and domain filtering.
- Sits in its own firewall subnet; route tables send traffic through it. Can be central with Transit Gateway.
- **Firewall Manager**: manages WAF, Shield, security groups and Network Firewall rules across all accounts in an organization.

### GuardDuty · Inspector · Macie

<img src="img/icons/guardduty-inspector-macie.svg" width="28" align="absmiddle" alt=""> &nbsp;Threat &amp; data detection

- Three services that find problems for you.
- **GuardDuty**: threat detection using ML on CloudTrail, VPC Flow Logs and DNS logs (e.g. crypto mining, unusual API calls). One click to turn on.
- **Inspector**: scans EC2, ECR container images and Lambda for known software vulnerabilities (CVEs) and network exposure.
- **Macie**: finds sensitive data such as personal information in S3.
- **Security Hub**: one dashboard that collects findings from all of them.

### CloudTrail & Config

<img src="img/icons/cloudtrail-config.svg" width="28" align="absmiddle" alt=""> &nbsp;Who did what · how it's configured

- Records of what happened in your account and how your resources are set up.
- **CloudTrail**: logs every API call: who, what, when, from where. 90 days of event history by default; a trail keeps logs in S3 long term; an organization trail covers every account.
- **Config**: records each resource’s configuration over time and checks it against rules (e.g. “no public S3 buckets”). Can fix problems automatically with SSM.
- **CloudWatch is different**: metrics, logs and alarms about performance, not who did what.

## 8. Migrating to AWS

### Snow Family

<img src="img/icons/snow-family.svg" width="28" align="absmiddle" alt=""> &nbsp;Offline data transfer devices

- Physical devices AWS ships to you to move large amounts of data offline, when the network is too slow.
- **Snowball Edge Storage Optimized**: about 80 TB usable. Compute Optimized: also runs EC2/Lambda at the edge.
- Data is loaded into S3 when the device is returned; lifecycle rules can then move it to Glacier.
- **Rule of thumb**: if sending over the network would take more than about a week → Snow Family.

### DataSync

<img src="img/icons/datasync.svg" width="28" align="absmiddle" alt=""> &nbsp;Online data transfer

- Online service that copies large numbers of files over the network, between on-premises and AWS or between AWS storage services.
- Agent on premises (NFS, SMB, HDFS, object storage) → S3, EFS or FSx. Scheduled, encrypted, verifies data, keeps permissions and metadata.
- **vs Storage Gateway**: DataSync moves data (migration); Storage Gateway gives ongoing hybrid access.

### DMS

<img src="img/icons/dms.svg" width="28" align="absmiddle" alt=""> &nbsp;Database Migration Service

- Moves databases to AWS while the source database keeps running.
- Full load + CDC (change data capture) keeps the target in sync until cutover, for minimal downtime.
- Same engine (MySQL → MySQL) moves directly. Different engines (Oracle → Aurora PostgreSQL) need the Schema Conversion Tool first.
- Targets include RDS, Aurora, Redshift, DynamoDB and S3.

### Transfer Family

<img src="img/icons/transfer-family.svg" width="28" align="absmiddle" alt=""> &nbsp;SFTP / FTPS into S3 or EFS

- Managed SFTP, FTPS and FTP servers that store files in S3 or EFS.
- For partners or systems that still send files by SFTP. Users sign in with service-managed accounts, Active Directory or a custom identity provider.

### Application Migration Service

<img src="img/icons/application-migration-service.svg" width="28" align="absmiddle" alt=""> &nbsp;Lift-and-shift servers (MGN)

- Lift-and-shift of whole servers to EC2 with minimal downtime.
- An agent copies the server’s disks to AWS continuously; you test, then cut over.
- **7 Rs of migration**: Retire, Retain, Rehost, Relocate, Repurchase, Replatform, Refactor.
- Migration Hub tracks migrations; Application Discovery Service collects data about on-premises servers for planning.

## 9. Application Integration

### Amazon SQS

<img src="img/icons/sqs.svg" width="28" align="absmiddle" alt=""> &nbsp;Message queue between components

- A fully managed message queue between parts of an app: producers drop work in, and consumers pick it up at their own pace. This decouples components and absorbs traffic spikes.
- **Standard queue**: nearly unlimited throughput, at-least-once delivery, best-effort ordering.
- **FIFO queue**: strict order and exactly-once processing, lower throughput (300 messages/s, 3,000 with batching).
- **Visibility timeout**: a received message is hidden from other consumers until it’s processed and deleted. If it isn’t deleted in time, it reappears.
- **Dead-letter queue (DLQ)**: messages that fail too many times move here for inspection.
- **Long polling**: consumers wait up to 20 seconds for messages, so fewer empty responses and lower cost.
- **Retention**: 4 days by default, up to 14 days.
- **Scaling consumers**: an Auto Scaling group based on queue length, or Lambda polling the queue.

### Amazon SNS

<img src="img/icons/sns.svg" width="28" align="absmiddle" alt=""> &nbsp;Pub/sub notifications to many subscribers

- A fully managed publish/subscribe service: a publisher sends one message to a topic, and SNS pushes a copy to every subscriber.
- **Subscribers**: SQS, Lambda, HTTP/S endpoints, email, SMS, mobile push.
- **Fan-out**: one SNS topic feeding several SQS queues, so different systems process the same event independently.
- **Message filtering**: each subscription receives only the messages that match its filter policy.
- **FIFO topics**: ordered fan-out to SQS FIFO queues.

### Amazon EventBridge

<img src="img/icons/eventbridge.svg" width="28" align="absmiddle" alt=""> &nbsp;Serverless event bus and routing rules

- A serverless event bus that routes events from AWS services, your apps or SaaS partners to targets, based on rules.
- **Rules**: match an event pattern (e.g. “EC2 instance stopped”) and send it to targets like Lambda, SQS or Step Functions.
- **Schedules**: cron-style rules, or EventBridge Scheduler, run tasks on a timetable.
- Archive and replay past events; event buses can be shared across accounts.
- **vs SNS**: SNS is simple, high-throughput fan-out. EventBridge adds content-based routing and many AWS and SaaS event sources.

### AWS Step Functions

<img src="img/icons/step-functions.svg" width="28" align="absmiddle" alt=""> &nbsp;Visual workflows that coordinate services

- A serverless workflow service that coordinates several steps (Lambda, ECS, DynamoDB and more) as a state machine.
- Built-in retries, error handling, branching, parallel steps and waits.
- **Standard workflows**: run up to 1 year, exactly-once. Express workflows: high volume, up to 5 minutes.
- Can pause for a human approval step and continue on a callback.

### Amazon MQ

<img src="img/icons/mq.svg" width="28" align="absmiddle" alt=""> &nbsp;Managed ActiveMQ and RabbitMQ brokers

- A managed message broker for Apache ActiveMQ and RabbitMQ, using standard protocols (AMQP, MQTT, STOMP, OpenWire).

## 10. Analytics

### Amazon Kinesis Data Streams

<img src="img/icons/kinesis-data-streams.svg" width="28" align="absmiddle" alt=""> &nbsp;Real-time data streams you process yourself

- A real-time streaming service: producers send records continuously (clicks, logs, IoT data), and your own consumers read and process them within milliseconds.
- **Shards**: units of capacity (1 MB/s in, 2 MB/s out each). On-demand mode scales shards for you.
- Ordering is kept within a shard, by partition key.
- **Retention**: 24 hours by default, up to 365 days, so data can be replayed.
- **Consumers**: Lambda, apps using the KCL, Managed Service for Apache Flink.

### Amazon Data Firehose

<img src="img/icons/data-firehose.svg" width="28" align="absmiddle" alt=""> &nbsp;Load streaming data into storage, no code

- A fully managed delivery service that loads streaming data into a destination, with no code and no capacity to manage.
- **Destinations**: S3, Redshift, OpenSearch, Splunk, HTTP endpoints.
- **Near real-time**: buffers data by size or time before writing.
- Can transform records with Lambda and convert to Parquet or ORC on the way.
- **vs Data Streams**: Firehose only delivers (no replay, no custom consumers); Data Streams lets you build your own processing.

### Amazon Athena

<img src="img/icons/athena.svg" width="28" align="absmiddle" alt=""> &nbsp;Serverless SQL queries on data in S3

- A serverless query service: run standard SQL directly on files in S3, with no servers or loading.
- Pay per data scanned, so columnar formats (Parquet, ORC), compression and partitioning cut the cost.
- Uses the Glue Data Catalog for table definitions.

### AWS Glue

<img src="img/icons/glue.svg" width="28" align="absmiddle" alt=""> &nbsp;Serverless ETL and data catalog

- A serverless ETL service that prepares and moves data for analytics.
- **Data Catalog**: a central list of table schemas, filled in automatically by crawlers. Used by Athena, Redshift Spectrum and EMR.
- **ETL jobs**: Spark-based jobs that transform data, e.g. CSV to Parquet.

### Amazon EMR

<img src="img/icons/emr.svg" width="28" align="absmiddle" alt=""> &nbsp;Managed Hadoop and Spark clusters

- A managed big data platform that runs Hadoop, Spark, Hive and other open-source frameworks on clusters of EC2 instances.
- You control the cluster; Spot Instances for task nodes cut cost. Also available as EMR Serverless.

### Amazon OpenSearch Service

<img src="img/icons/opensearch-service.svg" width="28" align="absmiddle" alt=""> &nbsp;Search and log analytics

- A managed search and analytics engine (the successor to Elasticsearch on AWS).
- Used for full-text search, log analytics and dashboards (OpenSearch Dashboards).
- Often fed by Firehose or CloudWatch Logs.

### Amazon QuickSight

<img src="img/icons/quicksight.svg" width="28" align="absmiddle" alt=""> &nbsp;Dashboards and BI

- A serverless business intelligence service for interactive dashboards and reports.
- Connects to Athena, Redshift, RDS, S3 and more; pay per user or per session.

## 11. Management & Governance

### Amazon CloudWatch

<img src="img/icons/cloudwatch.svg" width="28" align="absmiddle" alt=""> &nbsp;Metrics, logs and alarms

- A monitoring service that collects metrics and logs from AWS resources and your apps, and acts on them.
- **Metrics**: CPU, network and more by default. Memory and disk usage on EC2 need the CloudWatch agent.
- **Alarms**: trigger on a metric threshold, e.g. send an SNS notification, scale an Auto Scaling group, or stop/reboot an instance.
- **Logs**: collect and search application and system logs; metric filters turn log patterns into metrics.
- Dashboards for a single view of metrics.
- **vs CloudTrail**: CloudWatch is about performance and health; CloudTrail records who called which API.

### AWS CloudFormation

<img src="img/icons/cloudformation.svg" width="28" align="absmiddle" alt=""> &nbsp;Infrastructure as code

- An infrastructure as code service: describe resources in a YAML or JSON template, and CloudFormation creates them as a stack.
- **Repeatable**: the same template builds identical environments (dev, prod, DR Region).
- Change sets preview updates; deleting a stack removes its resources.
- StackSets deploy one template across many accounts and Regions.

### AWS Systems Manager

<img src="img/icons/systems-manager.svg" width="28" align="absmiddle" alt=""> &nbsp;Operate and patch servers at scale

- A set of tools to view and operate many servers (EC2 and on-premises) from one place, through the SSM Agent.
- **Session Manager**: shell access without SSH keys or open ports.
- **Patch Manager**: automated OS patching. Run Command: run a script on many instances at once.
- **Parameter Store**: stores settings and secrets.

### AWS Trusted Advisor

<img src="img/icons/trusted-advisor.svg" width="28" align="absmiddle" alt=""> &nbsp;Best-practice checks for your account

- A service that checks your account against AWS best practices and recommends fixes.
- **Categories**: cost optimization, performance, security, fault tolerance, service limits (quotas).
- Basic and Developer support plans get core checks only; Business support and above get the full set.

## 12. AI and ML

### Amazon SageMaker AI

<img src="img/icons/sagemaker-ai.svg" width="28" align="absmiddle" alt=""> &nbsp;Build, train and deploy your own ML models

- A fully managed platform for building, training and deploying your own machine learning models, without managing the servers underneath.
- Covers the whole workflow: data labeling (Ground Truth), notebooks, training jobs, tuning, and hosting models behind endpoints.
- **Inference options**: real-time endpoints, serverless inference, asynchronous inference, batch transform.
- Training can run on Spot Instances to cut cost.

### Amazon Bedrock

<img src="img/icons/bedrock.svg" width="28" align="absmiddle" alt=""> &nbsp;Foundation models through one API

- A fully managed service for generative AI: use foundation models from AWS and other providers through one API, with no infrastructure to run.
- Customize models with your own data: fine-tuning, or RAG through Knowledge Bases.
- Agents can call APIs and tools to complete multi-step tasks; Guardrails filter harmful or off-topic content.
- Your data isn’t used to train the base models, and can stay private in your VPC (PrivateLink).

- **Pre-trained AI services**: call an API, no ML expertise or training needed.

  | Service | What it does |
  | --- | --- |
  | Rekognition | Image and video analysis: faces, objects, text, unsafe content |
  | Textract | Extracts text, forms and tables from scanned documents |
  | Comprehend | Text analysis: sentiment, entities, key phrases, PII detection |
  | Transcribe | Speech to text |
  | Polly | Text to speech |
  | Translate | Language translation |
  | Lex | Chatbots with voice and text (the engine behind Alexa) |
  | Kendra | Intelligent search across company documents |
  | Personalize | Real-time recommendations |
