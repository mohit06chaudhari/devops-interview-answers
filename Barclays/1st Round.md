# Interview Questions : Barclays – 1st Round

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. Please introduce yourself and describe your current role, day-to-day responsibilities and projects.
2. You graduated in Mechanical Engineering. How did you move from Mechanical Engineering into IT?
3. Have you completed an AWS certification, or are you preparing for the AWS Solutions Architect certification?
4. How did you manage monthly security patching across a large commercial banking server estate of around 8,000 servers?
5. How would you plan and execute an urgent P1 vulnerability response affecting 100 critical servers, including 30 internet-facing servers, while leading a team of engineers?
6. How would you avoid downtime during the urgent patching exercise, and what would you do if downtime or an exception were required?
7. What would you do if the P1 vulnerability response fell outside the normal patching or maintenance window?
8. A RHEL server fails to boot after a kernel update. How would you investigate and recover it?
9. What pre-checks would you perform before applying a kernel update to reduce the chance of a boot failure?
10. What do you understand by a three-tier architecture?
11. For a three-tier application with a web tier, middleware tier such as JBoss, Tomcat or Apache, and a database tier, which components would you place in public subnets and which in private subnets?
12. The middleware tier is in a private subnet but needs regular internet access to download updates. How would you configure that access?
13. Would you change the Security Group for outbound access?
14. How is return traffic handled for that outbound connection?
15. What role do Network ACLs play in this design?
16. Can a NAT Gateway be placed in a private subnet?
17. What is the basic difference between Security Groups, Network ACLs and route tables?
18. If you had to design a highly available AWS application, what mandatory checks would you include? Walk through the architecture and traffic flow.
19. What types of load balancing have you studied? Have you heard of cross-zone load balancing, and how would you configure it?
20. What is the purpose of cross-zone load balancing, and what problem does it solve when targets are unevenly distributed across Availability Zones?
21. Would cross-zone load balancing be needed if there were three targets in each of three Availability Zones? What target distribution would make it useful?
22. Where would you configure cross-zone load balancing?
23. How would you troubleshoot an unhealthy target behind an Application Load Balancer?
24. Five EC2 instances sit behind an ALB. Some users intermittently cannot use one application feature while the rest of the application remains accessible. How would you investigate?
25. Why would a general internet or connectivity problem be less likely if other application features continue to work?
26. What would you inspect when the issue affects only one feature and only some users?
27. Assume you identify a faulty EC2 instance, deregister it, drain traffic, perform maintenance, register it again and confirm the target is healthy. The same users report the same issue again. What would you investigate next?
28. What might have changed for those users during the short period between the application working and the issue recurring?
29. What are sticky sessions?
30. What are the benefits and disadvantages of sticky sessions?
31. You have hands-on Terraform experience across more than ten environments. How is your implementation designed to support those environments?
32. What reusable Terraform modules do you have, and how do you handle environment separation?
33. Have you personally used scripting or Python? Give one or two examples. What was done manually before, what did you automate, and how much effort did it save?
34. Jenkins reports a successful deployment, but the newly deployed Kubernetes Pods enter CrashLoopBackOff. What would you do?
35. Which command would you use to identify the affected Pod?
36. How would you inspect the current and previous container logs?
37. How would you inspect Pod events and describe output, and what complete command sequence would you run?

## Interview Questions Category wise

### 1. Introduction / Profile

1. Please introduce yourself and describe your current role, day-to-day responsibilities and projects.
2. You graduated in Mechanical Engineering. How did you move from Mechanical Engineering into IT?
3. Have you completed an AWS certification, or are you preparing for the AWS Solutions Architect certification?

### 2. Linux Security Patching / Vulnerability Response

4. How did you manage monthly security patching across a large commercial banking server estate of around 8,000 servers?
5. How would you plan and execute an urgent P1 vulnerability response affecting 100 critical servers, including 30 internet-facing servers, while leading a team of engineers?
6. How would you avoid downtime during the urgent patching exercise, and what would you do if downtime or an exception were required?
7. What would you do if the P1 vulnerability response fell outside the normal patching or maintenance window?

### 3. Linux Kernel Troubleshooting

8. A RHEL server fails to boot after a kernel update. How would you investigate and recover it?
9. What pre-checks would you perform before applying a kernel update to reduce the chance of a boot failure?

### 4. AWS Networking / Three-Tier Architecture

10. What do you understand by a three-tier architecture?
11. For a three-tier application with a web tier, middleware tier such as JBoss, Tomcat or Apache, and a database tier, which components would you place in public subnets and which in private subnets?
12. The middleware tier is in a private subnet but needs regular internet access to download updates. How would you configure that access?
13. Would you change the Security Group for outbound access?
14. How is return traffic handled for that outbound connection?
15. What role do Network ACLs play in this design?
16. Can a NAT Gateway be placed in a private subnet?
17. What is the basic difference between Security Groups, Network ACLs and route tables?

### 5. AWS High Availability / Load Balancing

18. If you had to design a highly available AWS application, what mandatory checks would you include? Walk through the architecture and traffic flow.
19. What types of load balancing have you studied? Have you heard of cross-zone load balancing, and how would you configure it?
20. What is the purpose of cross-zone load balancing, and what problem does it solve when targets are unevenly distributed across Availability Zones?
21. Would cross-zone load balancing be needed if there were three targets in each of three Availability Zones? What target distribution would make it useful?
22. Where would you configure cross-zone load balancing?

### 6. ALB Troubleshooting / Application Sessions

23. How would you troubleshoot an unhealthy target behind an Application Load Balancer?
24. Five EC2 instances sit behind an ALB. Some users intermittently cannot use one application feature while the rest of the application remains accessible. How would you investigate?
25. Why would a general internet or connectivity problem be less likely if other application features continue to work?
26. What would you inspect when the issue affects only one feature and only some users?
27. Assume you identify a faulty EC2 instance, deregister it, drain traffic, perform maintenance, register it again and confirm the target is healthy. The same users report the same issue again. What would you investigate next?
28. What might have changed for those users during the short period between the application working and the issue recurring?
29. What are sticky sessions?
30. What are the benefits and disadvantages of sticky sessions?

### 7. Terraform / Infrastructure as Code

31. You have hands-on Terraform experience across more than ten environments. How is your implementation designed to support those environments?
32. What reusable Terraform modules do you have, and how do you handle environment separation?

### 8. Python / Shell Scripting

33. Have you personally used scripting or Python? Give one or two examples. What was done manually before, what did you automate, and how much effort did it save?

### 9. Kubernetes / Deployment Troubleshooting

34. Jenkins reports a successful deployment, but the newly deployed Kubernetes Pods enter CrashLoopBackOff. What would you do?
35. Which command would you use to identify the affected Pod?
36. How would you inspect the current and previous container logs?
37. How would you inspect Pod events and describe output, and what complete command sequence would you run?

---

# 🎯 Summary Insight

* **Linux operations and security patching:** explain change control, risk assessment, phased rollout, validation and rollback.
* **Kernel troubleshooting:** know how to boot the previous kernel, inspect logs, verify `/boot`, and rebuild initramfs when required.
* **AWS networking:** be clear about public/private subnet placement, NAT Gateway, stateful Security Groups, stateless NACLs and route tables.
* **High availability and ALB:** explain multi-AZ traffic flow, target health, cross-zone balancing, access logs and sticky sessions.
* **Terraform:** focus on reusable modules, environment-specific configuration, isolated remote state and controlled production applies.
* **Scripting:** use real examples and measured savings. Do not claim production automation or numerical savings that you cannot explain.
* **Kubernetes:** distinguish a successful manifest deployment from a healthy application, and know the complete `kubectl` troubleshooting sequence.

# Answers


# 1. Please introduce yourself and describe your current role, day-to-day responsibilities and projects.

### Answer

I'm a DevOps Engineer with 5+ years of experience in AWS infrastructure management, enterprise Linux operations and production application delivery. I have been with Tata Consultancy Services (TCS) since April 2021 as an AWS Dev Operations Engineer in Cloud Infrastructure Operations. My work includes AWS infrastructure provisioning and operations using EC2, VPC, IAM, S3, EBS, EKS, ECS, Lambda, Route 53, Auto Scaling, load balancing and CloudWatch. I work with Terraform and CloudFormation for infrastructure provisioning; Git, Maven, Jenkins and GitLab CI/CD for build and deployment workflows; Docker, Kubernetes and Helm for application delivery; and CloudWatch, Prometheus, Grafana and Nagios for monitoring. I also use Python and Bash for operational automation and support production incidents, changes and releases with Development and QA teams. I hold RHCSA and Microsoft Azure Fundamentals certifications, and I cleared the AWS Certified Solutions Architect – Associate (SAA-C03) exam on 21 November 2026.

# 2. You graduated in Mechanical Engineering. How did you move from Mechanical Engineering into IT?

### Answer

I completed my Bachelor of Engineering in Mechanical Engineering from the University of Mumbai in 2019. After graduation, I decided to build my career in IT, so I focused on developing a strong foundation in Linux and system administration.

I prepared for and completed the RHCSA certification, which helped me understand Linux administration, users and permissions, storage, services and troubleshooting. I joined Tata Consultancy Services in April 2021 and gained practical experience through infrastructure and production operations.

As my experience grew, I expanded into cloud infrastructure, AWS, automation, CI/CD, Docker and Kubernetes. So the transition happened through structured learning followed by hands-on work, and I have continued building on that foundation.

# 3. Have you completed an AWS certification, or are you preparing for the AWS Solutions Architect certification?

### Answer

Yes. I have cleared the **AWS Certified Solutions Architect – Associate (SAA-C03)** exam on **21 November 2026**.

During my preparation, I covered AWS architecture and services including VPC, subnets, route tables, Security Groups, Network ACLs, EC2, EBS, S3, load balancing, Auto Scaling, IAM, high availability, backup and disaster recovery. I’m now concentrating on strengthening the practical side by implementing and troubleshooting these services in hands-on environments.

# 4. How did you manage monthly security patching across a large commercial banking server estate of around 8,000 servers?

### Answer

For an estate of that size, patching has to be controlled, prioritised and completed in waves. It would not be safe to patch all servers together because applications have different availability requirements, dependencies and maintenance windows.

My approach is to first validate the inventory and classify servers by operating system, environment, application owner, business criticality and internet exposure. Then I review the security advisory, identify the affected packages, assess severity and exploitability, check whether a reboot is required, and review known compatibility issues.

I coordinate the change with the application and infrastructure owners. The change record should include the server scope, implementation steps, expected impact, validation checks, rollback or recovery plan, maintenance window and required approvals.

I would start with a small pilot group, review the result, and then move through non-production and production waves. For clustered or load-balanced servers, I would patch one node at a time and verify that the remaining nodes can carry the traffic before proceeding.

For example, the package commands depend on the RHEL release and approved repository process:

```bash
# RHEL 8/9 (use the approved repository and patching policy)
sudo dnf check-update  # Check for available RHEL package updates.
sudo dnf update --security  # Install available RHEL security patches.

# SUSE
sudo zypper refresh  # Refresh the SUSE package repository list.
sudo zypper patch  # Install approved SUSE patches.
```

After patching, I would validate the installed and running kernel, failed services, filesystems and application health:

```bash
uname -r  # Show the kernel that is currently running.
rpm -q kernel  # Show installed RHEL kernel packages.
systemctl --failed  # List services that failed to start.
df -h  # Show filesystem usage and free space.
```

I would update the patch-compliance tracker with completed, failed, pending and exception servers, along with an owner and target date. My own contribution should be described accurately as the servers and activities I handled within the wider team; I would not claim that I personally owned all 8,000 servers end to end.

# 5. How would you plan and execute an urgent P1 vulnerability response affecting 100 critical servers, including 30 internet-facing servers, while leading a team of engineers?

### Answer

I would treat this as an emergency security incident and take ownership of coordination. My first priority would be to reduce exposure without creating an uncontrolled outage.

### Step 1: Establish incident control

I would open a P1 incident bridge, assign an incident lead, and bring together Linux, application, network, security, change-management and business-owner teams. I would confirm the vulnerability ID, severity, exploit status, affected package, available fix and vendor recommendation.

### Step 2: Confirm the scope

I would validate the 100 affected servers and identify the 30 internet-facing systems separately. I would map each server to its application, owner, environment, Availability Zone or cluster, and business criticality.

### Step 3: Reduce immediate exposure

For internet-facing servers, I would work with the security and network teams to apply approved temporary controls where possible. Examples include restricting unnecessary access, applying WAF or firewall rules, disabling an exposed vulnerable feature, or isolating a server if the risk is critical and no safe mitigation exists.

### Step 4: Divide the work

I would split the engineers into clear workstreams:

* **Assessment team:** confirms affected packages, dependencies and patch prerequisites.
* **Execution team:** prepares and applies the approved fix in the agreed waves.
* **Application validation team:** tests services and business functions after each wave.
* **Incident coordination team:** tracks server status, blockers, approvals and stakeholder updates.

### Step 5: Patch in controlled waves

I would prioritise based on exploitability and exposure, starting with the highest-risk internet-facing systems. I would patch a small canary group first, validate it, then continue in batches. For clustered systems, I would use rolling maintenance so that healthy nodes continue serving traffic.

### Step 6: Validate and close

We would verify package versions, running kernel where applicable, service health, application transactions, monitoring and vulnerability rescan results. I would maintain a live tracker for completed, failed, pending and exception servers, and provide regular updates to the incident manager and business owners.

I would not push all 100 servers at once. I would keep a named owner, rollback plan and clear go/no-go decision for every wave.

# 6. How would you avoid downtime during the urgent patching exercise, and what would you do if downtime or an exception were required?

### Answer

To avoid downtime, I would first check whether the application has redundancy. If it has multiple nodes behind a load balancer, I would patch one node at a time.

My sequence would be:

1. Confirm the remaining nodes have enough capacity to handle traffic.
2. Deregister or drain one node from the load balancer.
3. Wait for active requests or sessions to finish.
4. Apply the patch and reboot if required.
5. Validate the OS, application process, health endpoint and monitoring.
6. Register the node again and confirm it is healthy.
7. Move to the next node only after the first one is stable.

For a clustered database or middleware tier, I would follow the product-specific failover and quorum procedure rather than applying a generic rolling restart.

If downtime is unavoidable, I would document the business impact, obtain the required emergency change approval, agree on a low-traffic window, inform stakeholders, take a verified backup or snapshot where appropriate, and define rollback and recovery steps.

If a server cannot be patched safely, I would not silently skip it. I would record the exception, obtain risk acceptance from the authorised owner, apply compensating controls, assign a remediation owner and set a target date.

# 7. What would you do if the P1 vulnerability response fell outside the normal patching or maintenance window?

### Answer

I would not wait for the next monthly patching window when an actively exploitable P1 vulnerability creates an immediate business risk.

I would follow the emergency change process:

1. Confirm the vulnerability, exposure, exploit status and business impact with the security team.
2. Raise an emergency change and involve the emergency CAB or authorised approver.
3. Agree on the affected systems, priority order, implementation window and rollback plan.
4. Apply immediate compensating controls while the patch is being prepared, where possible.
5. Patch a pilot group, validate it, and then proceed in controlled waves.
6. Keep application owners and business stakeholders updated throughout the activity.
7. Complete post-change validation and document the outcome.

The key is to balance the risk of leaving the vulnerability open against the operational risk of making an urgent change. The decision and approvals must be documented, but the normal calendar should not delay an emergency response.

---


# 8. A RHEL server fails to boot after a kernel update. How would you investigate and recover it?

### Answer

First, I would confirm the exact failure from the VM or hardware console. I would check whether it is a kernel panic, an initramfs issue, a missing root device, a GRUB issue or a filesystem problem.

### Step 1: Boot with the previous kernel

At the GRUB menu, I would select the previous known-good kernel. I would not immediately remove the older kernel because it is my recovery option.

After the server boots, I would confirm the running kernel and installed kernels:

```bash
uname -r  # Show the kernel that is currently running.
rpm -qa 'kernel*' | sort  # List installed kernel packages.
sudo grubby --info=ALL  # Show available kernel boot entries.
sudo grubby --default-kernel  # Show the default kernel for the next boot.
```

### Step 2: Check the failed boot

I would check whether journald retained logs from the failed boot, then review the previous boot and current recovery environment:

```bash
sudo journalctl --list-boots  # List the recorded system boots.
sudo journalctl -b -1 -p err  # Show errors from the previous boot.
sudo journalctl -b -1  # Show logs from the previous boot.
sudo dmesg -T | tail -100  # Show the latest 100 kernel messages.
systemctl --failed  # List services that failed to start.
```

The `journalctl -b -1` commands are useful when persistent journaling captured the failed boot. If those logs are unavailable, I would use the VM or hardware console and RHEL rescue environment to inspect the boot failure. I would look for storage-driver or initramfs issues, missing modules, filesystem errors, boot-space problems and service failures.

### Step 3: Check initramfs and boot files

I would verify `/boot` space and inspect the initramfs for the affected kernel:

```bash
df -h /boot  # Check free space in the boot partition.
ls -lh /boot  # List files and permissions.
sudo lsinitrd /boot/initramfs-<kernel-version>.img  # Inspect the initramfs for this kernel.
```

If the initramfs is missing or corrupted, I would rebuild it from the working kernel or rescue environment:

```bash
sudo dracut -f --kver <kernel-version>  # Rebuild the initramfs for this kernel.
```

If the GRUB configuration itself is damaged, I would regenerate it using the correct command and path for that RHEL release and boot mode.

### Step 4: Validate recovery

I would set the known-good kernel as the default if needed, reboot in a controlled window, and confirm the server boots correctly. Then I would check filesystems, services, application health and monitoring. I would keep the failed kernel details for root-cause analysis and raise a vendor or platform support case if required.

# 9. What pre-checks would you perform before applying a kernel update to reduce the chance of a boot failure?

### Answer

Before a kernel update, I would check the server's health, boot configuration, storage and recovery readiness.

**1. Confirm current OS and kernel**

```bash
cat /etc/redhat-release  # Show the installed RHEL version.
uname -r  # Show the kernel that is currently running.
rpm -qa 'kernel*' | sort  # List installed kernel packages.
sudo grubby --default-kernel  # Show the default kernel for the next boot.
```

**2. Check disk and `/boot` space**

```bash
df -h  # Show filesystem usage and free space.
lsblk  # List disks and partitions.
```

I would make sure `/boot` has enough free space and that old kernels are managed safely without removing the currently running or required fallback kernel.

**3. Check system health and dependencies**

```bash
systemctl --failed  # List services that failed to start.
journalctl -p err -b  # Show errors from the current boot.
```

I would also check critical mounts, multipath or storage connectivity, third-party kernel modules, backup agents, security agents and application dependencies.

**4. Confirm update readiness**

I would verify repository access, package dependencies, the approved kernel version, vendor known issues and whether a reboot is required.

**5. Prepare recovery**

I would confirm that a recent backup or infrastructure snapshot is available where appropriate, that console or out-of-band access works, and that the previous kernel is still available in GRUB.

Finally, I would have an approved change, maintenance window, validation checklist and rollback plan before starting.

---


# 10. What do you understand by a three-tier architecture?

### Answer

A three-tier architecture separates an application into three logical layers so that each layer has a clear responsibility.

1. **Web or presentation tier:** receives user requests and serves the web interface. It may contain a web server or be fronted by an Application Load Balancer.
2. **Application or middleware tier:** contains the business logic. Examples include JBoss, Tomcat or application services.
3. **Database tier:** stores and manages application data, such as customer, transaction and configuration records.

The main benefits are separation of responsibilities, better security, independent scaling, easier maintenance and improved availability. The tiers communicate only through required network paths and ports.

# 11. For a three-tier application with a web tier, middleware tier such as JBoss, Tomcat or Apache, and a database tier, which components would you place in public subnets and which in private subnets?

### Answer

I would expose only the entry point that needs to receive traffic from the internet. I would not give the application or database servers public IP addresses unnecessarily.

A typical design is:

* **Public subnets:** internet-facing Application Load Balancer across at least two Availability Zones. A public NAT Gateway may also be placed in each public subnet for private-tier outbound internet access.
* **Private application/web subnets:** web or middleware EC2 instances, JBoss or Tomcat servers. These receive traffic only from the ALB or from an approved upstream tier.
* **Private database subnets:** database instances or managed database subnets. These accept traffic only from the application tier on the database port.

For example, internet users connect to the ALB on HTTPS 443. The ALB forwards traffic to the web or application tier on the required application port. The application tier connects to the database on the database port.

The exact placement of a separate web tier can vary by design, but the principle is to keep compute and data tiers private and expose only the controlled load-balancing entry point.

# 12. The middleware tier is in a private subnet but needs regular internet access to download updates. How would you configure that access?

### Answer

I would use a **public NAT Gateway** for outbound internet access.

The setup would be:

1. Create the NAT Gateway in a public subnet and associate an Elastic IP address with it.
2. Ensure the public subnet's route table has a default route to the Internet Gateway.
3. In the middleware private-subnet route table, add `0.0.0.0/0` with the NAT Gateway as the target.
4. Allow only the required outbound traffic in the middleware Security Group, usually HTTPS 443 and any specifically approved update-repository ports.
5. Confirm Network ACL rules allow the outbound and return traffic.

The middleware server initiates the connection through the NAT Gateway. The internet cannot initiate an unsolicited connection back to that private EC2 instance through the NAT Gateway.

For production systems, I would also consider private repositories, a proxy or controlled egress so that servers do not have unrestricted internet access.

# 13. Would you change the Security Group for outbound access?

### Answer

Yes, I would review the outbound rules and apply the organisation's least-privilege policy.

A newly created Security Group commonly allows all outbound traffic by default. In a controlled production environment, I would restrict it to the destinations and ports the middleware actually needs. For example, HTTPS TCP 443 to approved update repositories or an approved egress proxy.

I would also check the inbound rules. The middleware should accept application traffic only from the web tier or ALB Security Group, not from the whole internet.

Security Groups do not filter traffic by DNS name directly. For destination-based controls, I would use suitable CIDR ranges, managed prefix lists, a proxy or an egress firewall according to the network design.

# 14. How is return traffic handled for that outbound connection?

### Answer

Security Groups are **stateful**. When the middleware instance initiates an allowed outbound connection, the Security Group automatically allows the response traffic for that established connection. I do not need to add a separate inbound Security Group rule just for the return packets.

The NAT Gateway also maintains connection tracking and translates the private source address for the outbound connection.

I would still check the Network ACL because it is stateless. It must allow the outbound request and the inbound response on the required ephemeral destination ports.

# 15. What role do Network ACLs play in this design?

### Answer

A Network ACL is a subnet-level traffic filter. It controls inbound and outbound traffic using allow and deny rules.

The important difference is that a Network ACL is **stateless**. If I allow an outbound request, I must also make sure the matching return traffic is allowed in the opposite direction. For client connections, this usually means allowing the relevant ephemeral port range as well as the application port.

I would use the NACL as an additional subnet boundary control, while using Security Groups for more specific instance-level rules. I would avoid overly restrictive NACL rules that accidentally block return traffic.

# 16. Can a NAT Gateway be placed in a private subnet?

### Answer

There are two NAT Gateway connectivity types, so I would distinguish between them.

* A **public NAT Gateway** is placed in a public subnet and uses an Elastic IP address to provide internet access to instances in private subnets. Its subnet route table must have a route to the Internet Gateway.
* A **private NAT Gateway** can be placed in a private subnet for private connectivity between VPCs or between a VPC and an on-premises network through a Transit Gateway or Virtual Private Gateway. It does not provide direct internet access.

So, for the usual requirement of allowing a private middleware server to download updates from the internet, I would use a public NAT Gateway in a public subnet.

# 17. What is the basic difference between Security Groups, Network ACLs and route tables?

### Answer

| Component | Applied at | Stateful? | Main purpose |
|---|---|---|---|
| Security Group | ENI / EC2 resource | Yes | Controls allowed inbound and outbound traffic for the resource. |
| Network ACL | Subnet | No | Applies subnet-level allow and deny rules to inbound and outbound traffic. |
| Route table | Subnet association | Not a traffic filter | Decides where network traffic is sent, such as local VPC, Internet Gateway, NAT Gateway or Transit Gateway. |

For example, a route table may send private-subnet internet-bound traffic to a NAT Gateway. The Security Group decides whether the EC2 instance is allowed to make the HTTPS connection. The NACL provides an additional subnet-level filter for the request and response traffic.

---


# 18. If you had to design a highly available AWS application, what mandatory checks would you include? Walk through the architecture and traffic flow.

### Answer

I would design the application across at least two Availability Zones so that a failure in one zone does not take down the complete application.

### High-level architecture

```text
Users
  |
Route 53
  |
Internet-facing ALB (public subnets in AZ-A and AZ-B)
  |
Web / application EC2 instances in private subnets
  |\
  | \---- Auto Scaling Group across AZ-A and AZ-B
  |
Database in private DB subnets (Multi-AZ where supported)
```

For outbound updates, I would use NAT Gateways in the public subnets, ideally one per Availability Zone with the private subnet in that AZ routed to its local NAT Gateway.

### Traffic flow

1. Users resolve the application DNS name through Route 53.
2. Traffic reaches the internet-facing ALB over HTTPS.
3. The ALB terminates or forwards TLS according to the security design and checks target health.
4. It sends requests to healthy web/application targets in private subnets.
5. The application tier connects to the database through a restricted database Security Group rule.
6. The database uses Multi-AZ availability and configured backups or point-in-time recovery, where supported.

### Mandatory checks

* ALB spans multiple Availability Zones and has correct listeners, certificates and target groups.
* Auto Scaling Group has sufficient minimum capacity and instances distributed across zones.
* Health-check path, port and success codes match the application.
* Security Groups allow only the required tier-to-tier traffic.
* Route tables, NACLs, NAT and DNS are correct.
* Database failover, backups and restore procedures are tested.
* CloudWatch metrics, logs, alarms and application monitoring are configured.
* Capacity, quotas, deployment rollback and disaster-recovery expectations are documented.

I would also test an Availability Zone or instance failure instead of assuming the architecture is highly available just because it has multiple subnets.

# 19. What types of load balancing have you studied? Have you heard of cross-zone load balancing, and how would you configure it?

### Answer

In AWS, the main Elastic Load Balancing types are:

* **Application Load Balancer (ALB):** Layer 7. It works with HTTP and HTTPS and supports host-based and path-based routing.
* **Network Load Balancer (NLB):** Layer 4. It handles TCP, UDP and TLS traffic and is designed for high-performance, low-latency network traffic.
* **Gateway Load Balancer (GWLB):** used to insert and scale virtual network appliances such as firewalls.
* **Classic Load Balancer (CLB):** the older load balancer type, generally seen in legacy deployments.

Cross-zone load balancing means a load balancer node in one Availability Zone can distribute traffic to registered targets in other enabled Availability Zones.

For an ALB, cross-zone load balancing is enabled at the load-balancer level by default and cannot be disabled there, although a target group can override the setting. For an NLB, it is disabled by default at the load-balancer level and can be enabled through load-balancer attributes or configured at the target-group level.

# 20. What is the purpose of cross-zone load balancing, and what problem does it solve when targets are unevenly distributed across Availability Zones?

### Answer

Cross-zone load balancing helps distribute traffic across targets in all enabled Availability Zones instead of restricting each load balancer node to targets in its own zone.

For example, suppose:

* AZ-A has 4 targets.
* AZ-B has 1 target.
* AZ-C has 1 target.

If cross-zone balancing is disabled for the target group, a load balancer node in AZ-A sends traffic only to the 4 targets in AZ-A, while nodes in AZ-B and AZ-C have only one local target each. The workload per target can become uneven.

With cross-zone balancing enabled, nodes can send traffic to all 6 healthy targets. This gives the load balancer more flexibility to distribute requests across the available capacity.

It does not replace proper capacity planning. I would still maintain enough healthy targets in each Availability Zone so the application can tolerate a zone failure.

# 21. Would cross-zone load balancing be needed if there were three targets in each of three Availability Zones? What target distribution would make it useful?

### Answer

If there are three healthy targets in each of three Availability Zones, the distribution is already balanced: 3, 3 and 3. Cross-zone balancing provides less additional benefit for correcting an uneven target count in that situation.

It becomes more useful when the target count is uneven, for example 5 targets in AZ-A, 2 in AZ-B and 1 in AZ-C. Without cross-zone balancing, traffic handled by each zone's load balancer node is limited to the local targets. With cross-zone balancing, it can use all healthy registered targets.

For an ALB, cross-zone balancing is on at the load-balancer level by default. The target-group attribute can override that behaviour. For an NLB, it is off by default at the load-balancer level unless enabled.

# 22. Where would you configure cross-zone load balancing?

### Answer

It depends on the load balancer type.

For an **Application Load Balancer**, cross-zone load balancing is enabled at the load-balancer level by default and cannot be disabled there. I would check the target group's **Attributes** tab because the target-group setting can override the default. If I need to explicitly enable it on a target group, I can use:

```bash
# Turn on cross-zone load balancing for the target group.
aws elbv2 modify-target-group-attributes --target-group-arn <target-group-arn> --attributes Key=load_balancing.cross_zone.enabled,Value=true # Enable cross-zone balancing.
```

For a **Network Load Balancer**, I can configure cross-zone load balancing in the load balancer's **Attributes** tab, or override it at the target-group level. To enable it at the NLB level:

```bash
# Turn on cross-zone load balancing for the load balancer.
aws elbv2 modify-load-balancer-attributes --load-balancer-arn <load-balancer-arn> --attributes Key=load_balancing.cross_zone.enabled,Value=true # Enable cross-zone balancing.
```

I would then verify the effective target-group setting. For ALB, I would not try to change the load-balancer-level setting; I would use the target-group attribute when an override is required.

# 23. How would you troubleshoot an unhealthy target behind an Application Load Balancer?

### Answer

I would first identify why the ALB health check is failing, rather than immediately restarting the EC2 instance.

### Step 1: Check target health

In the EC2 console, I would open **Target Groups → Targets** and check the target's health status and reason code. I can also use:

```bash
# Check the health of targets in the target group.
aws elbv2 describe-target-health --target-group-arn <target-group-arn> # Show healthy and unhealthy targets.
```

### Step 2: Verify the health-check configuration

I would check the health-check protocol, port, path, interval, timeout, healthy and unhealthy thresholds, and expected success codes. I would confirm that the application actually responds successfully on that path.

### Step 3: Check network access

I would verify that the EC2 Security Group allows traffic from the ALB Security Group on the target port. I would also check NACLs, subnet routes and host firewall rules.

### Step 4: Check the instance and application

On the instance, I would check:

```bash
systemctl status <application-service>  # Check whether the application service is running.
ss -lntp  # Show the TCP ports that are listening.
df -h  # Show filesystem usage and free space.
free -m  # Check memory usage.
top  # View running processes and resource usage.
```

I would review application logs and test the health endpoint locally:

```bash
curl -v http://localhost:<port>/<health-path>  # Send a test HTTP request.
```

Finally, I would fix the actual cause, confirm the target becomes healthy, and check application traffic and logs after recovery.

# 24. Five EC2 instances sit behind an ALB. Some users intermittently cannot use one application feature while the rest of the application remains accessible. How would you investigate?

### Answer

Since the rest of the application is working, I would first investigate the feature-specific request path and whether the issue is isolated to particular users or backend instances.

My approach would be:

1. Capture the affected user, time, request ID, feature/API endpoint and exact error.
2. Check ALB access logs and identify which target handled the successful and failed requests.
3. Compare application logs across all five EC2 instances. I would look for version differences, configuration drift, exceptions and dependency timeouts.
4. Call the affected feature endpoint directly against each instance from an approved test path and compare the response.
5. Check the feature's database queries, cache, session store, permissions and downstream service dependencies.
6. Review ALB target health, response codes, target response time and any recent deployment or configuration change.
7. Check whether stickiness is enabled and whether affected users are repeatedly routed to the same target.

The aim is to correlate the user's failed request with the exact backend target and dependency, not to assume that the whole application or the ALB is down.

# 25. Why would a general internet or connectivity problem be less likely if other application features continue to work?

### Answer

If the same user can load the application and use other features, the basic DNS resolution, internet path, TLS connection and at least part of the application path are working.

That makes a complete internet or connectivity outage less likely. I would focus on the specific API or service used by the failing feature, its backend target, database or cache dependency, authorisation, session state and application logs.

However, I would not completely rule out networking. A feature may use a different API, port, downstream service or network path, so I would still verify that specific request path.

# 26. What would you inspect when the issue affects only one feature and only some users?

### Answer

I would compare a successful request and a failed request from the same time period.

I would inspect:

* User session, authentication, authorisation and role permissions.
* Request ID, API endpoint, HTTP status, response body and response time.
* ALB access logs to identify the target EC2 instance and target response code.
* Application logs and traces on the target that handled the request.
* Whether the affected users are consistently routed to one instance because of sticky sessions.
* Differences in application version, environment variables, configuration files or feature flags across the five instances.
* Database records, cache entries and downstream service responses used by that feature.
* Recent releases, configuration changes or data changes that may affect only a subset of users.

I would use the request ID to trace the call from the ALB through the application and to the downstream dependency.

# 27. Assume you identify a faulty EC2 instance, deregister it, drain traffic, perform maintenance, register it again and confirm the target is healthy. The same users report the same issue again. What would you investigate next?

### Answer

I would not assume that the EC2 instance was the only root cause just because the target is healthy. A load-balancer health check usually proves that a configured health endpoint is responding; it does not prove that every application feature works correctly.

I would compare the same users’ successful and failed requests and check:

* Which target instance handled each request, using ALB access logs and request timestamps.
* Whether the affected feature depends on local session data, cache, files or instance-specific configuration.
* Whether sticky sessions are enabled and what cookie is being used.
* Whether the issue follows the user session, the target instance, or a particular database record / downstream dependency.
* Whether the feature-specific health check is too shallow and should validate a deeper dependency.

I would also test the feature against each target through an approved path and compare application logs, configuration and release versions. The next step is to prove whether this is target-specific, session-specific or application/data-related before changing infrastructure again.

# 28. What might have changed for those users during the short period between the application working and the issue recurring?

### Answer

One possibility is that the users were temporarily routed to another EC2 instance while the faulty target was deregistered, so the feature worked on that instance. When the original target was registered again, the routing or session state may have changed.

I would check the target IDs in the ALB access logs and inspect the user's load-balancer and application session cookies. The user may have re-authenticated, started a new session, had a cookie expire, or received a new stickiness mapping.

There is an important detail with ALB stickiness: if a request arrives while the previous target is deregistered or unhealthy, ALB selects a healthy target and updates the stickiness mapping. So I would not simply assume that the browser automatically returns to the old target. I would verify the actual request sequence, target IDs and cookie behaviour. If the issue follows the user even when the target changes, I would investigate application session data, permissions, cache or user-specific records.

# 29. What are sticky sessions?

### Answer

Sticky sessions, also called session affinity, allow a load balancer to send a user's requests to the same registered target for a configured period.

For an Application Load Balancer, cookie-based stickiness can be configured on the target group. The load balancer uses its own cookie or an application-based cookie to maintain the association between the client and the target.

For example, if a user is initially routed to EC2 instance 2, subsequent requests from that user can continue to go to instance 2 while the stickiness remains valid and the target is available.

# 30. What are the benefits and disadvantages of sticky sessions?

### Answer

**Benefits:**

* Helps maintain user session continuity when an application stores session information locally on an instance.
* Can reduce repeated session initialisation or local cache loading.
* May be useful for older applications that are not fully stateless.

**Disadvantages:**

* Traffic may become uneven because some users generate much more traffic than others.
* A particular instance can become overloaded while other instances have spare capacity.
* If the target fails, the user's next request may be routed elsewhere and the local session may be lost.
* It makes scaling and failover less predictable and can hide an application design problem.

My preferred design is to keep the application stateless where possible and store session data in a shared service such as a distributed cache or database. I would enable stickiness only when the application has a clear requirement for it.

---


# 31. You have hands-on Terraform experience across more than ten environments. How is your implementation designed to support those environments?

### Answer

The key is to keep the Terraform code reusable and separate it from environment-specific values. I would not maintain a completely different copy of the same infrastructure code for every environment.

A typical structure is:

```text
terraform/
├── modules/
│   ├── vpc/
│   ├── security-groups/
│   ├── ec2/
│   ├── alb/
│   └── s3/
└── environments/
    ├── dev/
    ├── sit/
    ├── uat/
    └── prod/
```

The modules contain the reusable resource logic. Each environment has its own root configuration, variable values and isolated state. The same module can be called with different CIDR ranges, instance types, tags, account details and scaling values.

For AWS, I would store state remotely in S3, use a separate state key for each environment, enable bucket versioning and S3 lock-file state locking with `use_lockfile = true`, and restrict access through IAM roles. A backend configuration would look like this:

```hcl
terraform {  # Start the Terraform backend settings.
  backend "s3" {  # Store remote state in an S3 bucket.
    bucket       = "<state-bucket>"  # Set the bucket name.
    key          = "<environment>/<application>/terraform.tfstate"  # Keep a separate state path for each environment.
    region       = "<aws-region>"  # Set the AWS region for the state bucket.
    encrypt      = true  # Encrypt the state file at rest.
    use_lockfile = true  # Lock the state during Terraform changes.
  }  # End this Terraform block.
}  # End this Terraform block.
```

The pipeline should run `terraform fmt`, `terraform validate` and `terraform plan`. A production apply should follow the organisation's approval process. I would also pin provider and module versions and review every plan before applying it.

I would clearly explain which environments I personally supported and how the same module and state-separation pattern was reused, rather than overstating my ownership of the full estate.

# 32. What reusable Terraform modules do you have, and how do you handle environment separation?

### Answer

The reusable modules I would structure around common AWS components are:

* **VPC module:** VPC, public and private subnets, route tables and gateway associations.
* **Security Group module:** reusable inbound and outbound rules for the web, application and database tiers.
* **EC2 module:** AMI, instance type, IAM instance profile, storage and tags.
* **ALB module:** load balancer, listeners, target groups and health checks.
* **S3 module:** bucket creation, encryption, versioning and access controls.

Environment-specific values are passed through variables or `.tfvars` files. I keep state isolated per environment, preferably with separate state keys and, where required, separate AWS accounts and IAM roles. Production access and applies have stricter approvals than lower environments.

For example:

```bash
terraform init -backend-config=backend-prod.hcl  # Connect Terraform to the production backend.
terraform workspace show  # Show the active Terraform workspace.
terraform plan -var-file=prod.tfvars  # Preview changes using production values.
```

Before applying, I review the plan and confirm that the backend, AWS account and variable file all point to the intended environment. I would describe only the modules I have personally built or maintained as hands-on experience; the list above is the standard reusable design.

# 33. Have you personally used scripting or Python? Give one or two examples. What was done manually before, what did you automate, and how much effort did it save?

### Answer

Yes. My resume confirms that I have used Bash and Python for system-administration automation. It does not list the exact scripts or the time saved, so I would only describe examples that I personally completed. Two possible examples of the type of automation are shown below; treat them as technical illustrations unless they match my actual work.

**Illustrative example 1: Linux server health checks using Bash**

Instead of logging in to each server and running the same commands manually, a script can read a server list and collect hostname, uptime, memory, filesystem and failed-service information:

```bash
#!/bin/bash  # Run this script with Bash.

while read -r host; do  # Read one server name from the file.
  ssh "$host" "uptime; df -h"  # Check load and disk space on that server.
done < servers.txt  # Read server names from servers.txt.
```

**Illustrative example 2: Filtering application errors using Python**

For a large log file, Python can read it line by line and write matching error entries to a separate report:

```python
with open("application.log", "r") as log_file:  # Open the application log.
    for line in log_file:  # Read one line at a time.
        if "ERROR" in line:  # Check whether this line has an error.
            print(line.strip())  # Print the error line.
```

These examples show the type of repeatable task that can be automated. I would explain the actual manual process, the checks, output and validation from a script I really wrote. I would calculate the effort saved using measured before-and-after timings and would not invent a percentage or number of hours.

# 34. Jenkins reports a successful deployment, but the newly deployed Kubernetes Pods enter CrashLoopBackOff. What would you do?

### Answer

A successful Jenkins deployment does not always mean the application is healthy. It may mean Kubernetes accepted the deployment manifest and updated the Deployment, but the container can still fail when it starts.

I would troubleshoot from the Pod level:

1. Identify the namespace, Deployment and affected Pods.
2. Check the Pod status, restart count and node placement.
3. Read the current and previous container logs. The previous logs are especially important if the container has already restarted.
4. Describe the Pod and check events for reasons such as `OOMKilled`, failed probes, image pull issues, missing ConfigMaps or Secrets, volume mount failures and scheduling issues.
5. Check the Deployment and ReplicaSet to confirm the expected image tag and rollout status.
6. Verify environment variables, secrets, command/arguments, resource requests and limits, readiness/liveness/startup probes, and dependencies such as databases or other services.
7. Compare the failing release with the last healthy release. If the issue is caused by the new version and cannot be corrected quickly, roll back using the approved release process.

I would confirm recovery by checking that the Pods remain Ready, restart counts stop increasing, the Service has healthy endpoints and the application smoke test succeeds.

# 35. Which command would you use to identify the affected Pod?

### Answer

I would list Pods in the application namespace and check their status, restart count and node:

```bash
kubectl get pods -n <namespace> -o wide  # List Pods and the nodes running them.
```

To quickly filter for the failing state:

```bash
kubectl get pods -n <namespace> | grep -E 'CrashLoopBackOff|Error|Pending'  # Show Pods that are not running normally.
```

I would then note the exact Pod name and container name before checking logs and events.

# 36. How would you inspect the current and previous container logs?

### Answer

For the current container logs:

```bash
kubectl logs <pod-name> -n <namespace> -c <container-name> --tail=200  # Show the latest 200 container log lines.
```

For the previous container instance, which is useful when the container has restarted:

```bash
kubectl logs <pod-name> -n <namespace> -c <container-name> --previous --tail=200  # Show logs from the previous crashed container.
```

If the Pod has multiple containers, I specify the container name using `-c`. I look for application startup errors, missing configuration, authentication failures, connection errors, port binding issues and stack traces.

# 37. How would you inspect Pod events and describe output, and what complete command sequence would you run?

### Answer

I would run the commands in this order. I would replace the namespace, Deployment and Pod placeholders with the actual values.

```bash
# Find Pods and restart counts.
kubectl get pods -n <namespace> # List Pods in the namespace.

# Check why one Pod is failing.
kubectl describe pod <pod-name> -n <namespace> # Show Pod details and events.

# Read the latest application logs.
kubectl logs <pod-name> -n <namespace> --tail=100 # Show recent logs.

# Read logs from the last crashed container.
kubectl logs <pod-name> -n <namespace> --previous # Show previous container logs.

# Check recent namespace events.
kubectl get events -n <namespace> # Show recent cluster events.
```

In the `describe` output and events, I would look for `OOMKilled`, `BackOff`, failed liveness or readiness probes, image pull errors, missing Secrets or ConfigMaps, volume mount problems and scheduling failures.

Then I would correlate the event time with the application logs. For example, if the Pod is `OOMKilled`, I would inspect memory usage and limits. If the readiness probe fails, I would check the application startup time, health endpoint, port and probe configuration. If the logs show a database connection failure, I would validate DNS, network policy, Security Groups where relevant, credentials and database availability.

I would fix the root cause, monitor the new Pods and confirm the rollout and application smoke test are successful. If the new release is clearly responsible and service recovery is urgent, I would use the approved rollback procedure:

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>  # Roll the Deployment back to its previous revision.
kubectl rollout status deployment/<deployment-name> -n <namespace>  # Wait until the rollback finishes.
```

---

# Reference Links

* [AWS NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
* [AWS Application Load Balancer target group attributes and cross-zone settings](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
* [AWS Application Load Balancer sticky sessions](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html#sticky-sessions)
* [AWS Network Load Balancer cross-zone settings](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html)
* [Terraform S3 backend and state locking](https://developer.hashicorp.com/terraform/language/backend/s3)

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
