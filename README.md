# AWS SAA-C03 Study Note 2026

I put this note together while preparing for the AWS Certified Solutions Architect – Associate (SAA-C03) exam. It walks through the core concepts and services, and points out the keywords that tend to show up in exam questions.

**Helpful materials I found**

- **[AWS Cloud Practitioner Essentials](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7)** (AWS Skill Builder): a clear and approachable introduction to the main ideas of cloud computing, with plenty of practical examples. It's a great place to build the fundamentals before diving into the details.
- **[Adrian Cantrill's AWS Solutions Architect – Associate (SAA-C03) course](https://learn.cantrill.io/)**: admittedly a bit overwhelming at first, as it covers a lot of material. That said, it's excellent for understanding how cloud architecture actually works under the hood, and its visual diagrams make even complex designs easy to follow.

## Table of Contents

- [1. AWS Fundamentals](#1-aws-fundamentals)
  - [Before the era of cloud computing](#before-the-era-of-cloud-computing)
  - [With cloud computing](#with-cloud-computing)
  - [AWS Global Infrastructure](#aws-global-infrastructure)
  - [The AWS Shared Responsibility Model](#the-aws-shared-responsibility-model)
  - [AWS Well-Architected Framework](#aws-well-architected-framework)
  - [Services in AWS](#services-in-aws)
- [2. Compute Services](#2-compute-services)
  - [EC2](#ec2)
  - [Lambda](#lambda)
  - [ECS](#ecs)
  - [EKS](#eks)
  - [Fargate](#fargate)
  - [Elastic Beanstalk](#elastic-beanstalk)
  - [Compute comparison](#compute-comparison)
- [3. Networking](#3-networking)
  - [VPC](#vpc)
  - [Elastic Load Balancing](#elastic-load-balancing)
  - [VPC Endpoints](#vpc-endpoints)
  - [VPC Peering & Transit Gateway](#vpc-peering--transit-gateway)
  - [Site-to-Site VPN & Client VPN](#site-to-site-vpn--client-vpn)
  - [Direct Connect](#direct-connect)
  - [Route 53](#route-53)
- [4. Edge](#4-edge)
  - [CloudFront](#cloudfront)
  - [Global Accelerator](#global-accelerator)
  - [S3 Transfer Acceleration](#s3-transfer-acceleration)
- [5. Storage](#5-storage)
  - [S3](#s3)
  - [EBS & Instance store](#ebs--instance-store)
  - [EFS](#efs)
  - [FSx](#fsx)
  - [Storage Gateway](#storage-gateway)
  - [AWS Backup](#aws-backup)
- [6. Database](#6-database)
  - [RDS](#rds)
  - [Aurora](#aurora)
  - [DynamoDB](#dynamodb)
  - [ElastiCache](#elasticache)
  - [Redshift](#redshift)
  - [DocumentDB](#documentdb)
- [7. Security](#7-security)
  - [IAM](#iam)
  - [Organizations](#organizations)
  - [KMS](#kms)
  - [Secrets Manager & Parameter Store](#secrets-manager--parameter-store)
  - [ACM](#acm)
  - [Cognito](#cognito)
  - [WAF & Shield](#waf--shield)
  - [Network Firewall](#network-firewall)
  - [GuardDuty · Inspector · Macie](#guardduty--inspector--macie)
  - [CloudTrail & Config](#cloudtrail--config)
- [8. Migrating to AWS](#8-migrating-to-aws)
  - [Snow Family](#snow-family)
  - [DataSync](#datasync)
  - [DMS](#dms)
  - [Transfer Family](#transfer-family)
  - [Application Migration Service](#application-migration-service)
- [9. Application Integration](#9-application-integration)
  - [Amazon SQS](#amazon-sqs)
  - [Amazon SNS](#amazon-sns)
  - [Amazon EventBridge](#amazon-eventbridge)
  - [AWS Step Functions](#aws-step-functions)
  - [Amazon MQ](#amazon-mq)
- [10. Analytics](#10-analytics)
  - [Amazon Kinesis Data Streams](#amazon-kinesis-data-streams)
  - [Amazon Data Firehose](#amazon-data-firehose)
  - [Amazon Athena](#amazon-athena)
  - [AWS Glue](#aws-glue)
  - [Amazon EMR](#amazon-emr)
  - [Amazon OpenSearch Service](#amazon-opensearch-service)
  - [Amazon QuickSight](#amazon-quicksight)
- [11. Management & Governance](#11-management--governance)
  - [Amazon CloudWatch](#amazon-cloudwatch)
  - [AWS CloudFormation](#aws-cloudformation)
  - [AWS Systems Manager](#aws-systems-manager)
  - [AWS Trusted Advisor](#aws-trusted-advisor)
- [12. AI and ML](#12-ai-and-ml)
  - [Amazon SageMaker AI](#amazon-sagemaker-ai)
  - [Amazon Bedrock](#amazon-bedrock)

## 1. AWS Fundamentals

### Before the era of cloud computing

- Companies purchased and maintained their own servers (on-premises).
  - Huge upfront cost for the initial investment.
  - Accurately estimating the required server capacity is difficult, especially for new services.
  - Prone to over-provisioning, which leads to unnecessary cost.

### With cloud computing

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

[↑ Back to top](#table-of-contents)

## 2. Compute Services

### EC2

![EC2](img/02-ec2.png)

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
  - 🎯 **Exam:** “most secure”, “no open ports”, “no SSH keys”, “audit sessions” → Session Manager.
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

![Lambda](img/03-lambda.png)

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

![ECS](img/04-ecs.png)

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

![EKS](img/05-eks.png)

- Kubernetes run by AWS. AWS manages the control plane across multiple AZs; you run your workloads.
- **Pod**: Kubernetes’ smallest unit, one or more containers (like an ECS task).
- **Worker nodes**: managed node groups, self-managed EC2, or Fargate.
- Pick when the team already uses Kubernetes, or needs portability across clouds and on-premises (EKS Anywhere).
- No Kubernetes requirement in the question → ECS is usually simpler.

### Fargate

![Fargate](img/06-fargate.png)

- Containers without servers, for ECS and EKS. You set CPU and memory per task; AWS runs the servers underneath.
- No instances to choose, patch or scale. Billed per vCPU and memory per second.
- Each task runs in its own isolated environment.
- No host access, no GPU. If a question says “containers + least operational overhead”, the answer is Fargate.

### Elastic Beanstalk

![Elastic Beanstalk](img/07-elastic-beanstalk.png)

- A web app deployed from just your code. You upload the code (Java, .NET, Node.js, Python, PHP, Ruby, Go, Docker), and AWS sets up EC2, Auto Scaling, ELB and monitoring.
- You still own and can change those resources. Beanstalk itself is free; you pay for what it creates.
- **Deployment policies**
  - **All at once**: fastest, but downtime.
  - **Rolling**: updates a few instances at a time, reduced capacity during deploy.
  - **Rolling with additional batch**: launches extra instances first, full capacity kept.
  - **Immutable**: new instances in a new ASG, then swap. Safest rollback.
  - **Blue/green**: a separate environment, then swap URLs.

> [!TIP]
> **Exam:** “deploy a web app quickly with least operational overhead” → Elastic Beanstalk.

### Compute comparison

| Service | You manage servers? | Run time limit | Pick when |
| --- | --- | --- | --- |
| EC2 | Yes | None | Full OS control |
| Lambda | No | 15 min | Short, event-driven tasks |
| ECS / EKS on EC2 | Yes | None | Containers, control over hosts |
| ECS / EKS on Fargate | No | None | Containers, no servers |
| Elastic Beanstalk | No (AWS sets it up) | None | Quick deploy of a web app |

[↑ Back to top](#table-of-contents)

## 3. Networking

### VPC

![VPC](img/08-vpc.png)

- Your own private network inside AWS, in one Region. You choose its IP range and how it connects to the internet.
- **CIDR block**: the VPC’s IP range (e.g. 10.0.0.0/16). Don’t overlap with other VPCs or on-premises networks, or you can’t connect them later.
- **Subnet**: a slice of the VPC’s IP range, in one AZ.
  - **Public subnet**: its route table sends 0.0.0.0/0 to an internet gateway.
  - **Private subnet**: no direct route to the internet. For app servers and databases.
- **Route table**: rules that decide where traffic leaving a subnet goes.
- **Internet gateway (IGW)**: connects the VPC to the internet, both ways. One per VPC.
- **NAT gateway**: lets private instances reach out to the internet (e.g. for updates) while blocking connections coming in. Sits in a public subnet in one AZ → one per AZ for HA. Charged per hour and per GB.
- **Security group vs NACL**
  - **Security group**: firewall on an instance. Stateful: return traffic is allowed automatically. Allow rules only. Can point to another security group (e.g. DB allows only the app tier’s SG).
  - **NACL**: firewall on a subnet. Stateless: return traffic needs its own rule. Allow and deny rules, checked in number order. Use it to block a specific IP.
- **Elastic IP**: a fixed public IPv4 address that stays yours until you release it.
- **Egress-only internet gateway**: outbound-only internet access for IPv6 (the IPv6 version of NAT).
- **VPC Flow Logs**: records of IP traffic in the VPC, sent to CloudWatch Logs or S3. For troubleshooting and security checks.
- **Default VPC**: one in every Region, all subnets public.

![VPC diagram: Region, VPC, two AZs with public and private subnets, IGW, NAT gateways, route tables, NACLs and security groups](img/09-vpc-diagram-region-vpc-two-azs-with-publ.png)

### Elastic Load Balancing

![Elastic Load Balancing](img/10-elastic-load-balancing.png)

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

![VPC Endpoints](img/11-vpc-endpoints.png)

- **PrivateLink**: a scalable technology that lets clients in a VPC reach services outside it privately, as if they were in the VPC, with no internet connection.
- **Gateway endpoint**: an older option that doesn’t use PrivateLink. S3 and DynamoDB only, added as a route in the route table, free. Works only from inside the VPC.
- **Interface endpoint**: the unit that delivers PrivateLink, a network interface (ENI) with a private IP in your subnet. Works for most AWS services, including S3. Charged per hour and per GB.
- PrivateLink also lets you offer your own service (behind an NLB) to other VPCs and accounts as an endpoint service, without peering.

### VPC Peering & Transit Gateway

![VPC Peering & Transit Gateway](img/12-vpc-peering-transit-gateway.png)

- Private connections between VPCs.
- **VPC Peering**: a direct one-to-one link between two VPCs, across accounts and Regions.
  - **Not transitive**: A–B and B–C does not give A–C.
  - CIDRs must not overlap. Route tables are updated on both sides.
- **Transit Gateway**: a central hub connecting many VPCs and on-premises networks (VPN, Direct Connect).
  - Transitive routing. Separate route tables control which VPCs can talk to each other.

### Site-to-Site VPN & Client VPN

![Site-to-Site VPN & Client VPN](img/13-site-to-site-vpn-client-vpn.png)

- Encrypted connections into AWS over the public internet.
- **Site-to-Site VPN**: links a whole office or data center to a VPC.
  - **AWS side**: virtual private gateway or Transit Gateway. Your side: customer gateway.
  - Two tunnels for redundancy. Set up in minutes; speed depends on the internet.
- **Client VPN**: individual users connect from their laptops.
- **Common uses**: a quick hybrid connection, or a backup for Direct Connect.

### Direct Connect

![Direct Connect](img/14-direct-connect.png)

- A dedicated physical line from your data center to AWS, not over the internet.
- Consistent speed and latency. 1, 10 or 100 Gbps dedicated, or smaller hosted connections. Takes weeks to set up.
- Not encrypted by default → run a Site-to-Site VPN over it for encryption.
- **Virtual interfaces**: private VIF (to a VPC), public VIF (to public services like S3), transit VIF (to a Transit Gateway).
- **Direct Connect Gateway**: one connection reaching VPCs in many Regions.
- **Resilience**: one line is a single point of failure → two connections at two locations, or a VPN as backup.

### Route 53

![Route 53](img/15-route-53.png)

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

[↑ Back to top](#table-of-contents)

## 4. Edge

### CloudFront

![CloudFront](img/16-cloudfront.png)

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

![Global Accelerator](img/17-global-accelerator.png)

- A faster, more reliable path into your app for users around the world. Traffic enters AWS’s private network at the nearest edge location instead of crossing the public internet.
- **2 static anycast IPs**: fixed entry points for the app. Endpoints behind them can change without clients noticing.
- **Endpoints**: ALB, NLB, EC2, Elastic IP, in one or more Regions. Health checks send traffic away from a failed Region in under a minute.
- No caching.
- **vs CloudFront**
  - **CloudFront**: HTTP/HTTPS content, caching.
  - **Global Accelerator**: any TCP/UDP traffic (gaming, VoIP, IoT), static IPs, fast Regional failover.

### S3 Transfer Acceleration

![S3 Transfer Acceleration](img/18-s3-transfer-acceleration.png)

- Faster uploads to S3 from far away. Files enter at the nearest edge location, then travel over AWS’s network to the bucket.
- For large files uploaded from far away. Turn it on per bucket and use the accelerate endpoint.
- Combine with multipart upload (splits a big file into parts sent in parallel).

[↑ Back to top](#table-of-contents)

## 5. Storage

### S3

![S3](img/19-s3.png)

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

![EBS & Instance store](img/20-ebs-instance-store.png)

- Network disks for EC2 that keep their data when the instance stops. A volume lives in one AZ and attaches to instances in that AZ.
- **Volume types**
  - **gp3 / gp2 (General Purpose SSD)**: most workloads. gp3 gives 3,000 IOPS at any size and sets IOPS and throughput separately, and is cheaper. gp2’s IOPS grow with size (3 IOPS per GB).
  - **io2 / io1 (Provisioned IOPS SSD)**: high, steady IOPS for critical databases. Supports Multi-Attach (several instances, same AZ).
  - **st1 (Throughput HDD)**: large sequential data like logs. sc1 (Cold HDD): cheapest, rarely accessed. HDD can’t be a boot volume.
- **Snapshot**: incremental point-in-time backup stored in S3. Can be copied to other Regions and restored into any AZ. Fast Snapshot Restore removes the slow first reads.
- Encryption with KMS. To encrypt an existing unencrypted volume: snapshot → copy with encryption → new volume.
- **Instance store**: disks physically on the host. Very high IOPS and included in the price, but data is lost when the instance stops or the hardware fails. For caches, buffers, temporary data.

> [!TIP]
> **Exam:** temporary data + very high IOPS → instance store. Data that must survive → EBS.

### EFS

![EFS](img/21-efs.png)

- Shared file system for Linux that many EC2 instances, containers and Lambda functions mount at the same time, across AZs. Grows and shrinks on its own.
- NFS protocol, Linux only. A mount target in each AZ.
- **Storage classes**: Standard and Infrequent Access (also One Zone versions), moved by lifecycle policies.
- **Throughput modes**: Elastic, Bursting or Provisioned.

> [!TIP]
> **Exam:** “shared storage for many Linux instances” → EFS.

### FSx

![FSx](img/22-fsx.png)

- Managed file systems from other vendors, for when EFS doesn’t fit.
- **FSx for Windows File Server**: SMB, Active Directory, NTFS permissions. For Windows file shares.
- **FSx for Lustre**: very fast storage for HPC and ML; can link to an S3 bucket.
- **FSx for NetApp ONTAP / OpenZFS**: move existing NetApp or ZFS workloads as they are.

> [!TIP]
> **Exam:** Windows + AD + SMB → FSx for Windows. HPC → FSx for Lustre.

### Storage Gateway

![Storage Gateway](img/23-storage-gateway.png)

- A virtual appliance in your data center that lets local apps use AWS storage, with a local cache for recent data.

  | Type | Protocol | Stored in | Use case |
  | --- | --- | --- | --- |
  | S3 File Gateway | NFS / SMB | S3, as objects | File shares backed by S3 |
  | FSx File Gateway | SMB | FSx for Windows File Server | Low-latency local access to Windows file shares |
  | Volume Gateway | iSCSI | S3, as EBS snapshots | Block storage. Cached mode: primary data in S3. Stored mode: primary data on-premises, backed up to S3 |
  | Tape Gateway | iSCSI (virtual tape library) | S3, archived to Glacier / Deep Archive | Replace physical tape backups |

### AWS Backup

![AWS Backup](img/24-aws-backup.png)

- One place to schedule, keep and copy backups for many services: EC2, EBS, RDS, Aurora, DynamoDB, EFS, FSx.
- **Backup plan**: schedule + retention. Backup vault stores them; Vault Lock makes them undeletable (WORM).
- Cross-Region and cross-account copies for disaster recovery.

[↑ Back to top](#table-of-contents)

## 6. Database

### RDS

![RDS](img/25-rds.png)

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

> [!TIP]
> **Exam:** “no data loss, automatic failover” → Multi-AZ. “Read-heavy, reporting queries” → read replicas. “Survive a Regional outage” → cross-Region read replica. “Needs OS access” → EC2.

### Aurora

![Aurora](img/26-aurora.png)

- A fully managed relational database engine designed by AWS for high performance and reliability, compatible with MySQL and PostgreSQL. Unlike RDS, where each DB instance has its own storage, Aurora runs as a DB cluster that separates compute from storage.
- **DB cluster**
  - **Compute layer**: one primary (writer) instance and up to 15 Aurora Replicas (readers). Writer endpoint for writes; reader endpoint spreads reads.
  - **Storage layer**: one shared cluster volume, 6 copies across 3 AZs, grows automatically up to 128 TB.
- Because replicas read the same volume, replica lag is low and failover usually takes under 30 seconds.
- **Scaling**: Aurora Auto Scaling adds or removes replicas with demand. Aurora Serverless v2 scales capacity automatically, for unpredictable or intermittent workloads.
- **Aurora Global Database**: one primary Region and up to 5 read-only Regions, replication under 1 second, Regional failover in about a minute.

### DynamoDB

![DynamoDB](img/27-dynamodb.png)

- Serverless NoSQL key-value database with single-digit millisecond latency at any scale. No servers to manage; access is controlled by IAM.
- Table → items → attributes. Primary key: partition key, optionally with a sort key.
- **Capacity**: On-demand (pay per request, unpredictable traffic) or Provisioned (set read/write capacity, with auto scaling).
- **Indexes**: GSI (different keys, add any time) and LSI (same partition key, only at table creation).
- **DAX**: in-memory cache in front of DynamoDB, microsecond reads, almost no code changes.
- **Streams**: ordered log of item changes, often used to trigger Lambda.
- **Global Tables**: multi-Region, multi-active replication.
- TTL deletes expired items automatically. Point-in-time recovery up to 35 days.

> [!TIP]
> **Exam:** “serverless”, “key-value”, “millions of requests per second”, “session data” → DynamoDB.

### ElastiCache

![ElastiCache](img/28-elasticache.png)

- Managed in-memory cache placed in front of a database for sub-millisecond reads.
- **Redis OSS / Valkey**: replication, Multi-AZ failover, backups, rich data types.
- **Memcached**: simple and multi-threaded, no replication or persistence.
- **Uses**: caching query results, storing user sessions, leaderboards.
- The app must be changed to use the cache (lazy loading or write-through).

> [!TIP]
> **Exam:** “reduce read load on RDS” or “store sessions” → ElastiCache. For DynamoDB → DAX.

### Redshift

![Redshift](img/29-redshift.png)

- **Data warehouse for analytics**: SQL queries over large amounts of structured data, stored in columns.
- **Cluster**: a leader node plus compute nodes, in one AZ. Redshift Serverless also available.
- **Redshift Spectrum**: queries data in S3 directly, without loading it.
- Data loads from S3 (COPY), Kinesis Data Firehose or DMS.

> [!TIP]
> **Exam:** “analytics”, “BI”, “data warehouse” → Redshift. Not for day-to-day transactions.

### DocumentDB

![DocumentDB](img/30-documentdb.png)

- Managed document database compatible with MongoDB. Storage across 3 AZs, like Aurora.

> [!TIP]
> **Exam:** “MongoDB workload, fully managed” → DocumentDB.

- **Other purpose-built databases**: Neptune (graph), Keyspaces (Cassandra), Timestream (time series).

[↑ Back to top](#table-of-contents)

## 7. Security

### IAM

![IAM](img/31-iam.png)

- A central service that controls who can do what in your AWS account, for both your team members and your own applications or services. Global and free.
- **IAM User**
  - A person or app with long-term credentials: a password for the console, access keys for the CLI/SDK.
- **Root user**:
  - full access to everything. Protect it with MFA and don’t use it day to day.
- **IAM Group**
  - A set of users that share the same permissions (e.g. Developers, Admins). Groups can’t contain other groups.
- **IAM Role**
  - An identity with temporary credentials that trusted principals can assume: AWS services (EC2, Lambda), users in other accounts, or federated users.
- **Identity federation**
  - Lets users from an external identity provider (Active Directory, Google, SAML or OIDC) sign in and assume an IAM role, without creating IAM users. IAM Identity Center offers this as single sign-on across many accounts.
- **Policy**: a JSON document with Effect, Action, Resource and Condition.
  - **Rules of thumb (deny-allow-deny)**:
    - An explicit Deny beats any Allow. If nothing allows an action, it’s denied by default.
    - **Same account**: an Allow in either an identity-based or a resource-based policy is enough. Cross-account: both must allow.
  - **Identity-based**: attached to a user, group or role.
  - **Resource-based**: attached to a resource (e.g. S3 bucket policy).

### Organizations

![Organizations](img/32-organizations.png)

- Manages many AWS accounts from one management account.
- **OUs (organizational units)**: groups of accounts, e.g. Prod, Dev.
- **Consolidated billing**: one bill, volume discounts shared across accounts.
- **SCP (service control policy)**: the maximum permissions for accounts in an OU. It only limits, never grants, and doesn’t apply to the management account.
- Condition key aws:PrincipalOrgID: allows access only from accounts in your organization.
- **Control Tower**: sets up a multi-account environment with guardrails automatically.

> [!TIP]
> **Exam:** “restrict what member accounts can do” → SCP.

### KMS

![KMS](img/33-kms.png)

- Creates and manages the encryption keys used by AWS services like S3, EBS and RDS. Keys never leave KMS unencrypted.
- **Key types**: AWS managed (aws/s3 etc.), customer managed (you control the policy and rotation, can disable), AWS owned.
- **Key policy**: who can use and manage the key. Every use is logged in CloudTrail.
- Automatic yearly rotation for customer managed keys.
- Keys are Regional; multi-Region keys exist for cross-Region encryption.
- **Envelope encryption**: a data key encrypts the data, and the KMS key encrypts the data key.
- **CloudHSM**: a dedicated hardware security module that only you control. For strict compliance.

### Secrets Manager & Parameter Store

![Secrets Manager & Parameter Store](img/34-secrets-manager-parameter-store.png)

- Safe storage for passwords, API keys and settings, so apps fetch them at runtime instead of hard-coding them.
- **Secrets Manager**: automatic rotation (built in for RDS, Aurora, Redshift, DocumentDB), cross-Region replication. Paid per secret.
- **SSM Parameter Store**: settings and secrets (SecureString encrypted with KMS). Free standard tier, no built-in rotation.

> [!TIP]
> **Exam:** “rotate database credentials automatically” → Secrets Manager. “Store configuration cheaply” → Parameter Store.

### ACM

![ACM](img/35-acm.png)

- Free public SSL/TLS certificates for HTTPS, renewed automatically.
- Used with ELB, CloudFront and API Gateway, not installed directly on EC2.
- For CloudFront, the certificate must be in us-east-1.

### Cognito

![Cognito](img/36-cognito.png)

- Sign-up and sign-in for the users of your web or mobile app (not for AWS staff).
- **User pools**: user directory and login (email/password, Google, Facebook, SAML). Returns tokens; works with ALB and API Gateway.
- **Identity pools**: give app users temporary AWS credentials, e.g. to upload straight to S3.

### WAF & Shield

![WAF & Shield](img/37-waf-shield.png)

- Protection for web apps against common attacks and DDoS.
- **WAF**: layer 7 firewall on CloudFront, ALB, API Gateway and AppSync. A web ACL holds rules: SQL injection, XSS, IP lists, geo match, rate limits, AWS Managed Rules.
- **Shield Standard**: free, automatic protection from common layer 3/4 DDoS attacks.
- **Shield Advanced**: paid. Stronger DDoS protection, 24/7 response team, refunds for scaling costs during an attack.

> [!TIP]
> **Exam:** SQL injection or XSS → WAF. DDoS → Shield (Advanced when they want the response team).

### Network Firewall

![Network Firewall](img/38-network-firewall.png)

- Managed firewall for traffic in and out of a VPC, with stateful inspection, intrusion prevention and domain filtering.
- Sits in its own firewall subnet; route tables send traffic through it. Can be central with Transit Gateway.
- **Firewall Manager**: manages WAF, Shield, security groups and Network Firewall rules across all accounts in an organization.

> [!TIP]
> **Exam:** “deep packet inspection” or “filter all VPC traffic” → Network Firewall.

### GuardDuty · Inspector · Macie

![GuardDuty · Inspector · Macie](img/39-guardduty-inspector-macie.png)

- Three services that find problems for you.
- **GuardDuty**: threat detection using ML on CloudTrail, VPC Flow Logs and DNS logs (e.g. crypto mining, unusual API calls). One click to turn on.
- **Inspector**: scans EC2, ECR container images and Lambda for known software vulnerabilities (CVEs) and network exposure.
- **Macie**: finds sensitive data such as personal information in S3.
- **Security Hub**: one dashboard that collects findings from all of them.

> [!TIP]
> **Exam:** threats → GuardDuty. Vulnerabilities → Inspector. Personal data in S3 → Macie.

### CloudTrail & Config

![CloudTrail & Config](img/40-cloudtrail-config.png)

- Records of what happened in your account and how your resources are set up.
- **CloudTrail**: logs every API call: who, what, when, from where. 90 days of event history by default; a trail keeps logs in S3 long term; an organization trail covers every account.
- **Config**: records each resource’s configuration over time and checks it against rules (e.g. “no public S3 buckets”). Can fix problems automatically with SSM.
- **CloudWatch is different**: metrics, logs and alarms about performance, not who did what.

> [!TIP]
> **Exam:** “who changed the security group” → CloudTrail. “Track configuration changes / compliance” → Config.

[↑ Back to top](#table-of-contents)

## 8. Migrating to AWS

### Snow Family

![Snow Family](img/41-snow-family.png)

- Physical devices AWS ships to you to move large amounts of data offline, when the network is too slow.
- **Snowball Edge Storage Optimized**: about 80 TB usable. Compute Optimized: also runs EC2/Lambda at the edge.
- Data is loaded into S3 when the device is returned; lifecycle rules can then move it to Glacier.
- **Rule of thumb**: if sending over the network would take more than about a week → Snow Family.

### DataSync

![DataSync](img/42-datasync.png)

- Online service that copies large numbers of files over the network, between on-premises and AWS or between AWS storage services.
- Agent on premises (NFS, SMB, HDFS, object storage) → S3, EFS or FSx. Scheduled, encrypted, verifies data, keeps permissions and metadata.
- **vs Storage Gateway**: DataSync moves data (migration); Storage Gateway gives ongoing hybrid access.

### DMS

![DMS](img/43-dms.png)

- Moves databases to AWS while the source database keeps running.
- Full load + CDC (change data capture) keeps the target in sync until cutover, for minimal downtime.
- Same engine (MySQL → MySQL) moves directly. Different engines (Oracle → Aurora PostgreSQL) need the Schema Conversion Tool first.
- Targets include RDS, Aurora, Redshift, DynamoDB and S3.

### Transfer Family

![Transfer Family](img/44-transfer-family.png)

- Managed SFTP, FTPS and FTP servers that store files in S3 or EFS.
- For partners or systems that still send files by SFTP. Users sign in with service-managed accounts, Active Directory or a custom identity provider.

### Application Migration Service

![Application Migration Service](img/45-application-migration-service.png)

- Lift-and-shift of whole servers to EC2 with minimal downtime.
- An agent copies the server’s disks to AWS continuously; you test, then cut over.
- **7 Rs of migration**: Retire, Retain, Rehost, Relocate, Repurchase, Replatform, Refactor.
- Migration Hub tracks migrations; Application Discovery Service collects data about on-premises servers for planning.

[↑ Back to top](#table-of-contents)

## 9. Application Integration

### Amazon SQS

![Amazon SQS](img/46-amazon-sqs.png)

- A fully managed message queue between parts of an app: producers drop work in, and consumers pick it up at their own pace. This decouples components and absorbs traffic spikes.
- **Standard queue**: nearly unlimited throughput, at-least-once delivery, best-effort ordering.
- **FIFO queue**: strict order and exactly-once processing, lower throughput (300 messages/s, 3,000 with batching).
- **Visibility timeout**: a received message is hidden from other consumers until it’s processed and deleted. If it isn’t deleted in time, it reappears.
- **Dead-letter queue (DLQ)**: messages that fail too many times move here for inspection.
- **Long polling**: consumers wait up to 20 seconds for messages, so fewer empty responses and lower cost.
- **Retention**: 4 days by default, up to 14 days.
- **Scaling consumers**: an Auto Scaling group based on queue length, or Lambda polling the queue.

> [!TIP]
> **Exam:** “decouple”, “buffer spikes”, “process asynchronously” → SQS. “Keep the order” → FIFO.

### Amazon SNS

![Amazon SNS](img/47-amazon-sns.png)

- A fully managed publish/subscribe service: a publisher sends one message to a topic, and SNS pushes a copy to every subscriber.
- **Subscribers**: SQS, Lambda, HTTP/S endpoints, email, SMS, mobile push.
- **Fan-out**: one SNS topic feeding several SQS queues, so different systems process the same event independently.
- **Message filtering**: each subscription receives only the messages that match its filter policy.
- **FIFO topics**: ordered fan-out to SQS FIFO queues.

> [!TIP]
> **Exam:** “notify many”, “one event to several services” → SNS, often with SQS fan-out.

### Amazon EventBridge

![Amazon EventBridge](img/48-amazon-eventbridge.png)

- A serverless event bus that routes events from AWS services, your apps or SaaS partners to targets, based on rules.
- **Rules**: match an event pattern (e.g. “EC2 instance stopped”) and send it to targets like Lambda, SQS or Step Functions.
- **Schedules**: cron-style rules, or EventBridge Scheduler, run tasks on a timetable.
- Archive and replay past events; event buses can be shared across accounts.
- **vs SNS**: SNS is simple, high-throughput fan-out. EventBridge adds content-based routing and many AWS and SaaS event sources.

> [!TIP]
> **Exam:** “react to AWS service events”, “run a Lambda on a schedule”, “SaaS events” → EventBridge.

### AWS Step Functions

![AWS Step Functions](img/49-aws-step-functions.png)

- A serverless workflow service that coordinates several steps (Lambda, ECS, DynamoDB and more) as a state machine.
- Built-in retries, error handling, branching, parallel steps and waits.
- **Standard workflows**: run up to 1 year, exactly-once. Express workflows: high volume, up to 5 minutes.
- Can pause for a human approval step and continue on a callback.

> [!TIP]
> **Exam:** “orchestrate multiple Lambda functions”, “multi-step process with retries” → Step Functions.

### Amazon MQ

![Amazon MQ](img/50-amazon-mq.png)

- A managed message broker for Apache ActiveMQ and RabbitMQ, using standard protocols (AMQP, MQTT, STOMP, OpenWire).

> [!TIP]
> **Exam:** “migrate an existing on-premises message broker without changing code” → Amazon MQ. New cloud-native apps → SQS and SNS.

[↑ Back to top](#table-of-contents)

## 10. Analytics

### Amazon Kinesis Data Streams

![Amazon Kinesis Data Streams](img/51-amazon-kinesis-data-streams.png)

- A real-time streaming service: producers send records continuously (clicks, logs, IoT data), and your own consumers read and process them within milliseconds.
- **Shards**: units of capacity (1 MB/s in, 2 MB/s out each). On-demand mode scales shards for you.
- Ordering is kept within a shard, by partition key.
- **Retention**: 24 hours by default, up to 365 days, so data can be replayed.
- **Consumers**: Lambda, apps using the KCL, Managed Service for Apache Flink.

> [!TIP]
> **Exam:** “real-time”, “custom processing”, “replay”, “multiple consumers” → Kinesis Data Streams.

### Amazon Data Firehose

![Amazon Data Firehose](img/52-amazon-data-firehose.png)

- A fully managed delivery service that loads streaming data into a destination, with no code and no capacity to manage.
- **Destinations**: S3, Redshift, OpenSearch, Splunk, HTTP endpoints.
- **Near real-time**: buffers data by size or time before writing.
- Can transform records with Lambda and convert to Parquet or ORC on the way.
- **vs Data Streams**: Firehose only delivers (no replay, no custom consumers); Data Streams lets you build your own processing.

> [!TIP]
> **Exam:** “load streaming data into S3/Redshift with the least effort” → Firehose.

### Amazon Athena

![Amazon Athena](img/53-amazon-athena.png)

- A serverless query service: run standard SQL directly on files in S3, with no servers or loading.
- Pay per data scanned, so columnar formats (Parquet, ORC), compression and partitioning cut the cost.
- Uses the Glue Data Catalog for table definitions.

> [!TIP]
> **Exam:** “ad hoc SQL on data in S3”, “serverless”, “analyze logs (CloudTrail, ALB)” → Athena.

### AWS Glue

![AWS Glue](img/54-aws-glue.png)

- A serverless ETL service that prepares and moves data for analytics.
- **Data Catalog**: a central list of table schemas, filled in automatically by crawlers. Used by Athena, Redshift Spectrum and EMR.
- **ETL jobs**: Spark-based jobs that transform data, e.g. CSV to Parquet.

> [!TIP]
> **Exam:** “catalog data in S3”, “serverless ETL”, “convert to Parquet” → Glue.

### Amazon EMR

![Amazon EMR](img/55-amazon-emr.png)

- A managed big data platform that runs Hadoop, Spark, Hive and other open-source frameworks on clusters of EC2 instances.
- You control the cluster; Spot Instances for task nodes cut cost. Also available as EMR Serverless.

> [!TIP]
> **Exam:** “Hadoop”, “Spark”, “migrate an existing big data cluster” → EMR.

### Amazon OpenSearch Service

![Amazon OpenSearch Service](img/56-amazon-opensearch-service.png)

- A managed search and analytics engine (the successor to Elasticsearch on AWS).
- Used for full-text search, log analytics and dashboards (OpenSearch Dashboards).
- Often fed by Firehose or CloudWatch Logs.

> [!TIP]
> **Exam:** “search”, “full-text”, “log analytics with dashboards” → OpenSearch.

### Amazon QuickSight

![Amazon QuickSight](img/57-amazon-quicksight.png)

- A serverless business intelligence service for interactive dashboards and reports.
- Connects to Athena, Redshift, RDS, S3 and more; pay per user or per session.

> [!TIP]
> **Exam:** “dashboards”, “visualize”, “BI for business users” → QuickSight.

[↑ Back to top](#table-of-contents)

## 11. Management & Governance

### Amazon CloudWatch

![Amazon CloudWatch](img/58-amazon-cloudwatch.png)

- A monitoring service that collects metrics and logs from AWS resources and your apps, and acts on them.
- **Metrics**: CPU, network and more by default. Memory and disk usage on EC2 need the CloudWatch agent.
- **Alarms**: trigger on a metric threshold, e.g. send an SNS notification, scale an Auto Scaling group, or stop/reboot an instance.
- **Logs**: collect and search application and system logs; metric filters turn log patterns into metrics.
- Dashboards for a single view of metrics.
- **vs CloudTrail**: CloudWatch is about performance and health; CloudTrail records who called which API.

> [!TIP]
> **Exam:** “monitor”, “alarm when CPU is high”, “memory metrics”, “centralize logs” → CloudWatch.

### AWS CloudFormation

![AWS CloudFormation](img/59-aws-cloudformation.png)

- An infrastructure as code service: describe resources in a YAML or JSON template, and CloudFormation creates them as a stack.
- **Repeatable**: the same template builds identical environments (dev, prod, DR Region).
- Change sets preview updates; deleting a stack removes its resources.
- StackSets deploy one template across many accounts and Regions.

> [!TIP]
> **Exam:** “repeatable”, “infrastructure as code”, “replicate the environment in another Region” → CloudFormation.

### AWS Systems Manager

![AWS Systems Manager](img/60-aws-systems-manager.png)

- A set of tools to view and operate many servers (EC2 and on-premises) from one place, through the SSM Agent.
- **Session Manager**: shell access without SSH keys or open ports.
- **Patch Manager**: automated OS patching. Run Command: run a script on many instances at once.
- **Parameter Store**: stores settings and secrets.

> [!TIP]
> **Exam:** “patch a fleet”, “run commands at scale”, “no SSH” → Systems Manager.

### AWS Trusted Advisor

![AWS Trusted Advisor](img/61-aws-trusted-advisor.png)

- A service that checks your account against AWS best practices and recommends fixes.
- **Categories**: cost optimization, performance, security, fault tolerance, service limits (quotas).
- Basic and Developer support plans get core checks only; Business support and above get the full set.

> [!TIP]
> **Exam:** “recommendations to reduce cost or improve security”, “service limits” → Trusted Advisor.

[↑ Back to top](#table-of-contents)

## 12. AI and ML

### Amazon SageMaker AI

![Amazon SageMaker AI](img/62-amazon-sagemaker-ai.png)

- A fully managed platform for building, training and deploying your own machine learning models, without managing the servers underneath.
- Covers the whole workflow: data labeling (Ground Truth), notebooks, training jobs, tuning, and hosting models behind endpoints.
- **Inference options**: real-time endpoints, serverless inference, asynchronous inference, batch transform.
- Training can run on Spot Instances to cut cost.

> [!TIP]
> **Exam:** “build and train a custom model”, “data scientists”, “deploy an ML model” → SageMaker.

### Amazon Bedrock

![Amazon Bedrock](img/63-amazon-bedrock.png)

- A fully managed service for generative AI: use foundation models from AWS and other providers through one API, with no infrastructure to run.
- Customize models with your own data: fine-tuning, or RAG through Knowledge Bases.
- Agents can call APIs and tools to complete multi-step tasks; Guardrails filter harmful or off-topic content.
- Your data isn’t used to train the base models, and can stay private in your VPC (PrivateLink).

> [!TIP]
> **Exam:** “generative AI”, “foundation model”, “chatbot with company documents” → Bedrock.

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
  - 🎯 **Exam:** match the task to the service, e.g. “detect faces in photos” → Rekognition, “extract data from invoices” → Textract, “call-center audio to text” → Transcribe.

[↑ Back to top](#table-of-contents)
