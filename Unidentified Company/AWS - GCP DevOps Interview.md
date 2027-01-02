# Interview Questions : Unidentified Company – AWS / GCP DevOps Interview

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. How experienced are you with AWS and GCP?
2. What have you worked on in GCP?
3. What is the difference between EC2 and Lambda?
4. What is the difference between EBS and EFS?
5. You have an EC2 instance that can only be accessed using its SSH key pair. You lose that key and do not have
Systems Manager Session Manager. How would you retrieve access to the instance?
6. What types of load balancers are available in AWS?
7. On which ports does an Application Load Balancer listen?
8. Assume your load balancer has failed. What would you do first?
9. What is Amazon S3?
10. What other AWS services have you worked with?
11. What is Route 53, and what record types are available in Route 53?

---

## Interview Questions Category wise

### 1. Cloud Experience and GCP
- How experienced are you with AWS and GCP?
- What have you worked on in GCP?

### 2. AWS Compute, Storage and Networking
- What is the difference between EC2 and Lambda?
- What is the difference between EBS and EFS?
- You have an EC2 instance that can only be accessed using its SSH key pair. You lose that key and do not have
Systems Manager Session Manager. How would you retrieve access to the instance?
- What types of load balancers are available in AWS?
- On which ports does an Application Load Balancer listen?
- Assume your load balancer has failed. What would you do first?

### 3. AWS Storage and DNS
- What is Amazon S3?
- What other AWS services have you worked with?
- What is Route 53, and what record types are available in Route 53?

---

# Answers

## 1. How experienced are you with AWS and GCP?

**Suggested answer:**

"I have 5+ years of overall DevOps and cloud infrastructure experience, mainly in AWS. My AWS work includes EC2, VPC, IAM, S3, EBS, EKS, ECS, Auto Scaling, load balancing, Route 53 and CloudWatch. GCP is also listed in my V8 technical skills, but the resume does not give a separate GCP-only duration or describe specific GCP project responsibilities.

I would confirm the exact time spent on each cloud from my project records rather than count all my DevOps experience as AWS or GCP experience."

## 2. What have you worked on in GCP?

**Suggested answer:**

"My V8 resume lists GCP as a cloud-platform skill, but it does not describe specific GCP project responsibilities. I would not claim that I administered particular GCP resources based on the resume alone.

I understand the main GCP building blocks, including projects, IAM, VPC networks, regional subnets, Compute Engine and GKE. I would explain any hands-on work only if I can confirm the exact tasks and project from my records."

**Useful architecture distinction:** A GCP VPC network is global, while its subnets are regional. GKE clusters and Compute Engine workloads are deployed into the relevant regional network and subnet design.

## 3. What is the difference between EC2 and Lambda?

**Suggested answer:**

"Amazon EC2 provides virtual machines. I select the instance type, operating system, storage and network configuration, and I am responsible for patching and maintaining the guest operating system and application runtime.

AWS Lambda is a serverless compute service. I upload the function code or container image and configure its trigger, runtime, memory, timeout and permissions. AWS manages the underlying compute infrastructure, and the function scales based on incoming events.

I would use EC2 for applications needing long-running processes, OS-level control or custom software. I would use Lambda for event-driven tasks, short-running automation and APIs where the execution model fits."

| EC2 | Lambda |
|---|---|
| Virtual machine / instance | Managed serverless function |
| Choose and maintain the OS | AWS manages the host infrastructure |
| Can run continuously | Invoked by events or requests |
| Capacity managed through instance sizing and scaling | Scales by invocation concurrency within configured limits |
| Pay for provisioned instance runtime | Pay based on requests and execution duration, subject to pricing model |

## 4. What is the difference between EBS and EFS?

**Suggested answer:**

"EBS is block storage generally attached to an EC2 instance. It behaves like a disk: I can partition it, create a filesystem and mount it. It is commonly used for operating-system volumes, databases and application data that need block-level storage.

EFS is a managed, elastic NFS file system. Multiple Linux instances can mount the same file system concurrently, which is useful when several servers need shared files.

So I choose EBS for instance-level block storage and EFS when multiple compute resources need shared file access."

| EBS | EFS |
|---|---|
| Block storage | Managed network file storage |
| Commonly attached to EC2 | Shared across multiple clients |
| Filesystem is managed by the operating system | NFS-based shared filesystem |
| Suited to boot volumes, databases and low-latency block workloads | Suited to shared application files and content |

## 5. You have an EC2 instance that can only be accessed using its SSH key pair. You lose that key and do not have
Systems Manager Session Manager. How would you retrieve access to the instance?

**Suggested answer:**

"First, I would check whether an approved alternative access path such as EC2 Instance Connect or the EC2 Serial Console is already enabled and permitted. Since the scenario says the instance depends on the SSH key and Session Manager is unavailable, the standard recovery approach is to use the root EBS volume.

I would stop the instance, detach its root EBS volume and attach it to a temporary helper EC2 instance in the same Availability Zone. I would mount the filesystem, add a new public key to the correct user's `~/.ssh/authorized_keys`, and verify ownership and permissions. Then I would unmount and detach the volume, reattach it to the original instance as its root device, and start the instance.

Before doing this, I would take a snapshot and confirm KMS permissions if the volume is encrypted. I would not attempt this with an instance-store root volume, because it cannot be detached like an EBS root volume."

**Important checks:**
- Confirm the correct Linux user and home directory.
- Keep `.ssh` ownership and permissions secure (typically directory mode 700 and `authorized_keys` mode 600).
- Do not overwrite existing authorized keys unnecessarily.
- Maintain an audit trail and remove temporary helper access after recovery.

## 6. What types of load balancers are available in AWS?

**Suggested answer:**

"AWS Elastic Load Balancing has four main load balancer types: Application Load Balancer, Network Load Balancer, Gateway Load Balancer and Classic Load Balancer.

ALB works at Layer 7 for HTTP and HTTPS and supports host- and path-based routing. NLB works at Layer 4 for TCP, UDP and TLS traffic and is designed for high-performance network traffic. Gateway Load Balancer is used to deploy and scale virtual network appliances such as firewalls. Classic Load Balancer is the older generation for basic Layer 4 and Layer 7 use cases; for new designs, I would normally choose ALB or NLB based on the protocol and routing needs."

## 7. On which ports does an Application Load Balancer listen?

**Suggested answer:**

"The common web listeners are HTTP on port 80 and HTTPS on port 443. An ALB listener is configurable, so it is not restricted only to those two port numbers; the listener protocol and the port must be supported by the load balancer configuration.

For a public application, I normally expose HTTPS on 443, attach an ACM certificate, and optionally keep port 80 only to redirect clients to HTTPS. The target group can use a different backend port, such as 8080."

## 8. Assume your load balancer has failed. What would you do first?

**Suggested answer:**

"For a public banking API, I would first confirm whether customer login, account enquiry or payment requests are affected, and whether the problem is the load balancer or the targets behind it. I would check the AWS Health Dashboard, load balancer state, listener rules, target-group health, recent deployments and CloudWatch metrics.

Then I would test the load balancer DNS name and the payment API targets directly from an approved network path. I would review security groups, network ACLs, subnet routes, target health-check path and port, certificates and recent configuration changes. After recovery, I would validate the API with an approved test transaction and check that no in-flight request is retried blindly. If the targets are unhealthy, I would focus on the application or target connectivity; if the load balancer resource itself is impaired, I would follow the AWS service-recovery process and fail over using the approved DNS or architecture design."

**First diagnostic split:**
- Load balancer state and AWS service health.
- Listener / rule / certificate configuration.
- Target group: healthy targets, health-check path and port.
- Network: subnet mappings, routes, security groups and NACLs.
- Application: target process, logs, response code and capacity.
- Recent changes: deployments, infrastructure changes or certificate expiry.

## 9. What is Amazon S3?

**Suggested answer:**

"Amazon S3 is AWS object storage. Data is stored as objects inside buckets, and each object has a key. It is commonly used for application files, backups, logs, artifacts, data lakes and static content.

S3 is highly durable and supports versioning, lifecycle rules, encryption, access policies, event notifications and multiple storage classes. I secure it using IAM and bucket policies, block public access where appropriate, encryption and logging. I also use lifecycle rules to transition or expire data according to retention requirements."

## 10. What other AWS services have you worked with?

**Suggested answer:**

"Along with EC2, my resume lists VPC, IAM, S3, EBS, ELB/ALB, Auto Scaling, EKS, ECS, Lambda, Route 53, CloudWatch, NAT instances and security groups.

For operations, I use CloudWatch for monitoring, EBS and S3 for storage and backup workflows, IAM for permissions, and services such as Secrets Manager, KMS, GuardDuty, WAF and Security Hub as part of security operations. My exposure is strongest around infrastructure operations, networking, storage, access management and application support."

## 11. What is Route 53, and what record types are available in Route 53?

**Suggested answer:**

"Amazon Route 53 is AWS's highly available and scalable DNS service. For a banking customer or payment API, it can host the public DNS name and route traffic to the approved load balancer. It supports policies such as simple, weighted, latency-based, failover and geolocation routing.

Common record types include A, AAAA, CNAME, MX, NS, SOA, TXT, SRV, PTR, CAA and NAPTR. Route 53 also supports Alias records, which are AWS-specific and can point to supported AWS resources such as load balancers and CloudFront distributions. Alias records can be used at the zone apex, unlike a standard CNAME."

**Good examples:**
- A: IPv4 address.
- AAAA: IPv6 address.
- CNAME: another DNS name.
- MX: mail exchange.
- TXT: domain verification and other text data.
- NS / SOA: DNS zone delegation and authority.
- CAA: which certificate authorities can issue certificates.
- Alias: AWS resource target such as an ALB.

---

# Resume Alignment and Accuracy Notes

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
# Technical References

1. AWS – Elastic Load Balancing types: https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html
2. AWS – ALB listeners: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html
3. AWS – S3 overview: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html
4. AWS – Route 53 supported record types: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html
5. AWS – Gateway VPC endpoints for S3: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html
6. AWS – EC2 user data: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
