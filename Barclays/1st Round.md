# Interview Questions : Barclays – 1st Round

## Questions

1. Please introduce yourself and describe your current role, day-to-day responsibilities and projects.
2. You graduated in Mechanical Engineering. How did you move from Mechanical Engineering into IT?
3. How did you manage monthly security patching across a large commercial banking server estate of around 8,000 servers?
4. How would you plan and execute an urgent P1 vulnerability response affecting 100 critical servers, including 30 internet-facing servers, while leading a team of engineers?
5. How would you avoid downtime during the urgent patching exercise, and what would you do if downtime or an exception were required?
6. What would you do if the P1 vulnerability response fell outside the normal patching or maintenance window?
7. A RHEL server fails to boot after a kernel update. How would you investigate and recover it?
8. What pre-checks would you perform before applying a kernel update to reduce the chance of a boot failure?
9. Have you completed an AWS certification, or are you preparing for the AWS Solutions Architect certification?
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

---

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

# Answers

## 1. Introduction / Profile

### 1. Please introduce yourself and describe your current role, day-to-day responsibilities and projects.

#### Answer

I have over 6 years of IT experience, mainly in Linux system administration, cloud infrastructure support and production operations.

Currently, I am working as a Cloud Support Engineer / System Engineer with Tata Consultancy Services, supporting an enterprise SAP engagement. My day-to-day responsibilities include:

* Handling production incidents, service requests and change activities through the ITSM process.
* Managing Linux servers across RHEL, SUSE, CentOS and Ubuntu environments.
* Performing user and group administration, access management, file-system checks, LVM activities and permission troubleshooting.
* Supporting OS package updates and security patching, including pre-checks, maintenance activities and post-patch validation.
* Monitoring server health and application dependencies using tools such as Nagios and Grafana.
* Investigating CPU, memory, disk, service and connectivity-related issues and coordinating with application, database and network teams.
* Supporting infrastructure changes and working with virtualised and cloud environments such as VMware and GCP, while building further hands-on experience with AWS.

I hold RHCSA and Azure Fundamentals certifications, and I have also cleared the AWS Solutions Architect – Associate certification. My focus is on reliable infrastructure operations, automation, cloud platforms and production troubleshooting.

### 2. You graduated in Mechanical Engineering. How did you move from Mechanical Engineering into IT?

#### Answer

I completed my Mechanical Engineering degree in 2019. During my final year and after graduation, I became interested in IT because I enjoyed troubleshooting, logical problem-solving and working with technology.

I started learning Linux and basic system administration, and gradually built my knowledge through practical labs and certification preparation. I completed RHCSA, which gave me a strong foundation in Linux, users, permissions, storage, services and troubleshooting.

I then got an opportunity to start my IT career with TCS. I learned through real production support work, incidents, changes and day-to-day infrastructure activities. Over time, I expanded into cloud and DevOps-related technologies.

So, my move was a planned transition based on continuous learning and practical experience, rather than a sudden change.

### 3. Have you completed an AWS certification, or are you preparing for the AWS Solutions Architect certification?

#### Answer

Yes. I have cleared the **AWS Certified Solutions Architect – Associate** certification on **21 November 2026**.

During the preparation, I covered core AWS services and architecture concepts such as VPC, subnets, route tables, Security Groups, Network ACLs, EC2, EBS, S3, load balancing, Auto Scaling, IAM, high availability, backup and disaster recovery.

I am now focusing on applying these concepts through hands-on implementation and real-world architecture scenarios.

---

## 2. Linux Security Patching / Vulnerability Response

### 4. How did you manage monthly security patching across a large commercial banking server estate of around 8,000 servers?

#### Answer

For an estate of that size, patching has to be handled as a controlled, wave-based process. We cannot patch every server at the same time because different applications have different availability, dependency and business requirements.

My approach is:

### Step 1: Inventory and classification

First, I make sure the server inventory is accurate. I group servers by:

* Operating system and version, such as RHEL or SUSE.
* Production, UAT, test and development environments.
* Business application and application owner.
* Criticality, internet exposure and whether the server is part of a cluster or load-balanced group.

### Step 2: Review and assess patches

I review the vendor security advisories and vulnerability details. I check the severity, affected package or kernel, whether the server is actually vulnerable, and whether a reboot is required.

I also check application compatibility, known patch issues and dependencies before scheduling the change.

### Step 3: Plan the change

I raise or update the change record with the server list, patch details, impact, implementation steps, validation plan, rollback plan, outage requirement and approvals. I coordinate the maintenance window with the application and infrastructure owners.

### Step 4: Execute in waves

I start with a small pilot group, validate the result, and then move to non-production and production waves. For clustered or load-balanced systems, I patch one node at a time, confirm the remaining capacity, and continue only after the node is healthy.

Typical package commands depend on the operating system and approved patching process. For example:

```bash
# RHEL-based systems
sudo dnf check-update
sudo dnf update --security

# SUSE systems
sudo zypper refresh
sudo zypper patch
```

### Step 5: Validate and report

After patching, I check the running kernel, package status, services, application health and monitoring alerts. For example:

```bash
uname -r
rpm -q kernel
systemctl --failed
df -h
```

I update the change record and patch-compliance report. Any failed or deferred server is recorded with an owner, reason, compensating control and target date.

The important point is controlled execution, clear ownership, phased rollout and evidence of post-patch validation. The overall estate size should not be confused with the number of servers personally patched by one engineer; I would clearly explain my own responsibility within the team.

### 5. How would you plan and execute an urgent P1 vulnerability response affecting 100 critical servers, including 30 internet-facing servers, while leading a team of engineers?

#### Answer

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

### 6. How would you avoid downtime during the urgent patching exercise, and what would you do if downtime or an exception were required?

#### Answer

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

### 7. What would you do if the P1 vulnerability response fell outside the normal patching or maintenance window?

#### Answer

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

## 3. Linux Kernel Troubleshooting

### 8. A RHEL server fails to boot after a kernel update. How would you investigate and recover it?

#### Answer

First, I would confirm the exact failure from the VM or hardware console. I would check whether it is a kernel panic, an initramfs issue, a missing root device, a GRUB issue or a filesystem problem.

### Step 1: Boot with the previous kernel

At the GRUB menu, I would select the previous known-good kernel. I would not immediately remove the older kernel because it is my recovery option.

After the server boots, I would confirm the running kernel and installed kernels:

```bash
uname -r
rpm -qa 'kernel*' | sort
sudo grubby --info=ALL
sudo grubby --default-kernel
```

### Step 2: Check the failed boot

I would review the previous boot logs and system errors:

```bash
sudo journalctl -b -1 -p err
sudo journalctl -b -1
sudo dmesg -T | tail -100
systemctl --failed
```

I would look for storage-driver issues, missing modules, filesystem errors, boot-space problems or service failures.

### Step 3: Check initramfs and boot files

I would verify `/boot` space and inspect the initramfs for the affected kernel:

```bash
df -h /boot
ls -lh /boot
sudo lsinitrd /boot/initramfs-<kernel-version>.img
```

If the initramfs is missing or corrupted, I would rebuild it from the working kernel or rescue environment:

```bash
sudo dracut -f --kver <kernel-version>
```

If the GRUB configuration itself is damaged, I would regenerate it using the correct command and path for that RHEL release and boot mode.

### Step 4: Validate recovery

I would set the known-good kernel as the default if needed, reboot in a controlled window, and confirm the server boots correctly. Then I would check filesystems, services, application health and monitoring. I would keep the failed kernel details for root-cause analysis and raise a vendor or platform support case if required.

### 9. What pre-checks would you perform before applying a kernel update to reduce the chance of a boot failure?

#### Answer

Before a kernel update, I would check the server's health, boot configuration, storage and recovery readiness.

**1. Confirm current OS and kernel**

```bash
cat /etc/redhat-release
uname -r
rpm -qa 'kernel*' | sort
sudo grubby --default-kernel
```

**2. Check disk and `/boot` space**

```bash
df -h
lsblk
```

I would make sure `/boot` has enough free space and that old kernels are managed safely without removing the currently running or required fallback kernel.

**3. Check system health and dependencies**

```bash
systemctl --failed
journalctl -p err -b
```

I would also check critical mounts, multipath or storage connectivity, third-party kernel modules, backup agents, security agents and application dependencies.

**4. Confirm update readiness**

I would verify repository access, package dependencies, the approved kernel version, vendor known issues and whether a reboot is required.

**5. Prepare recovery**

I would confirm that a recent backup or infrastructure snapshot is available where appropriate, that console or out-of-band access works, and that the previous kernel is still available in GRUB.

Finally, I would have an approved change, maintenance window, validation checklist and rollback plan before starting.

---

## 4. AWS Networking / Three-Tier Architecture

### 10. What do you understand by a three-tier architecture?

#### Answer

A three-tier architecture separates an application into three logical layers so that each layer has a clear responsibility.

1. **Web or presentation tier:** receives user requests and serves the web interface. It may contain a web server or be fronted by an Application Load Balancer.
2. **Application or middleware tier:** contains the business logic. Examples include JBoss, Tomcat or application services.
3. **Database tier:** stores and manages application data, such as customer, transaction and configuration records.

The main benefits are separation of responsibilities, better security, independent scaling, easier maintenance and improved availability. The tiers communicate only through required network paths and ports.

### 11. For a three-tier application with a web tier, middleware tier such as JBoss, Tomcat or Apache, and a database tier, which components would you place in public subnets and which in private subnets?

#### Answer

I would expose only the entry point that needs to receive traffic from the internet. I would not give the application or database servers public IP addresses unnecessarily.

A typical design is:

* **Public subnets:** internet-facing Application Load Balancer across at least two Availability Zones. A public NAT Gateway may also be placed in each public subnet for private-tier outbound internet access.
* **Private application/web subnets:** web or middleware EC2 instances, JBoss or Tomcat servers. These receive traffic only from the ALB or from an approved upstream tier.
* **Private database subnets:** database instances or managed database subnets. These accept traffic only from the application tier on the database port.

For example, internet users connect to the ALB on HTTPS 443. The ALB forwards traffic to the web or application tier on the required application port. The application tier connects to the database on the database port.

The exact placement of a separate web tier can vary by design, but the principle is to keep compute and data tiers private and expose only the controlled load-balancing entry point.

### 12. The middleware tier is in a private subnet but needs regular internet access to download updates. How would you configure that access?

#### Answer

I would use a **public NAT Gateway** for outbound internet access.

The setup would be:

1. Create the NAT Gateway in a public subnet and associate an Elastic IP address with it.
2. Ensure the public subnet's route table has a default route to the Internet Gateway.
3. In the middleware private-subnet route table, add `0.0.0.0/0` with the NAT Gateway as the target.
4. Allow only the required outbound traffic in the middleware Security Group, usually HTTPS 443 and any specifically approved update-repository ports.
5. Confirm Network ACL rules allow the outbound and return traffic.

The middleware server initiates the connection through the NAT Gateway. The internet cannot initiate an unsolicited connection back to that private EC2 instance through the NAT Gateway.

For production systems, I would also consider private repositories, a proxy or controlled egress so that servers do not have unrestricted internet access.

### 13. Would you change the Security Group for outbound access?

#### Answer

Yes, I would review the outbound rules and apply the organisation's least-privilege policy.

A newly created Security Group commonly allows all outbound traffic by default. In a controlled production environment, I would restrict it to the destinations and ports the middleware actually needs. For example, HTTPS TCP 443 to approved update repositories or an approved egress proxy.

I would also check the inbound rules. The middleware should accept application traffic only from the web tier or ALB Security Group, not from the whole internet.

Security Groups do not filter traffic by DNS name directly. For destination-based controls, I would use suitable CIDR ranges, managed prefix lists, a proxy or an egress firewall according to the network design.

### 14. How is return traffic handled for that outbound connection?

#### Answer

Security Groups are **stateful**. When the middleware instance initiates an allowed outbound connection, the Security Group automatically allows the response traffic for that established connection. I do not need to add a separate inbound Security Group rule just for the return packets.

The NAT Gateway also maintains connection tracking and translates the private source address for the outbound connection.

I would still check the Network ACL because it is stateless. It must allow the outbound request and the inbound response on the required ephemeral destination ports.

### 15. What role do Network ACLs play in this design?

#### Answer

A Network ACL is a subnet-level traffic filter. It controls inbound and outbound traffic using allow and deny rules.

The important difference is that a Network ACL is **stateless**. If I allow an outbound request, I must also make sure the matching return traffic is allowed in the opposite direction. For client connections, this usually means allowing the relevant ephemeral port range as well as the application port.

I would use the NACL as an additional subnet boundary control, while using Security Groups for more specific instance-level rules. I would avoid overly restrictive NACL rules that accidentally block return traffic.

### 16. Can a NAT Gateway be placed in a private subnet?

#### Answer

There are two NAT Gateway connectivity types, so I would distinguish between them.

* A **public NAT Gateway** is placed in a public subnet and uses an Elastic IP address to provide internet access to instances in private subnets. Its subnet route table must have a route to the Internet Gateway.
* A **private NAT Gateway** can be created in a subnet for private connectivity between VPCs or between a VPC and an on-premises network through a Transit Gateway or Virtual Private Gateway. It is not used to provide direct internet access.

So, for the usual requirement of allowing a private middleware server to download updates from the internet, I would use a public NAT Gateway in a public subnet.

### 17. What is the basic difference between Security Groups, Network ACLs and route tables?

#### Answer

| Component | Applied at | Stateful? | Main purpose |
|---|---|---|---|
| Security Group | ENI / EC2 resource | Yes | Controls allowed inbound and outbound traffic for the resource. |
| Network ACL | Subnet | No | Applies subnet-level allow and deny rules to inbound and outbound traffic. |
| Route table | Subnet association | Not a traffic filter | Decides where network traffic is sent, such as local VPC, Internet Gateway, NAT Gateway or Transit Gateway. |

For example, a route table may send private-subnet internet-bound traffic to a NAT Gateway. The Security Group decides whether the EC2 instance is allowed to make the HTTPS connection. The NACL provides an additional subnet-level filter for the request and response traffic.

---

## 5. AWS High Availability / Load Balancing

### 18. If you had to design a highly available AWS application, what mandatory checks would you include? Walk through the architecture and traffic flow.

#### Answer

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

### 19. What types of load balancing have you studied? Have you heard of cross-zone load balancing, and how would you configure it?

#### Answer

In AWS, the main Elastic Load Balancing types are:

* **Application Load Balancer (ALB):** Layer 7. It works with HTTP and HTTPS and supports host-based and path-based routing.
* **Network Load Balancer (NLB):** Layer 4. It handles TCP, UDP and TLS traffic and is designed for high-performance, low-latency network traffic.
* **Gateway Load Balancer (GWLB):** used to insert and scale virtual network appliances such as firewalls.
* **Classic Load Balancer (CLB):** the older load balancer type, generally seen in legacy deployments.

Cross-zone load balancing means a load balancer node in one Availability Zone can distribute traffic to registered targets in other enabled Availability Zones.

For an ALB, cross-zone load balancing is enabled at the load-balancer level by default and cannot be disabled there, although a target group can override the setting. For an NLB, it is disabled by default at the load-balancer level and can be enabled through load-balancer attributes or configured at the target-group level.

### 20. What is the purpose of cross-zone load balancing, and what problem does it solve when targets are unevenly distributed across Availability Zones?

#### Answer

Cross-zone load balancing helps distribute traffic across targets in all enabled Availability Zones instead of restricting each load balancer node to targets in its own zone.

For example, suppose:

* AZ-A has 4 targets.
* AZ-B has 1 target.
* AZ-C has 1 target.

Without cross-zone balancing, a load balancer node in AZ-A sends traffic only to the 4 targets in AZ-A, while nodes in AZ-B and AZ-C have only one local target each. The workload per target can become uneven.

With cross-zone balancing enabled, nodes can send traffic to all 6 healthy targets. This gives the load balancer more flexibility to distribute requests across the available capacity.

It does not replace proper capacity planning. I would still maintain enough healthy targets in each Availability Zone so the application can tolerate a zone failure.

### 21. Would cross-zone load balancing be needed if there were three targets in each of three Availability Zones? What target distribution would make it useful?

#### Answer

If there are three healthy targets in each of three Availability Zones, the distribution is already balanced: 3, 3 and 3. Cross-zone balancing provides less additional benefit for correcting an uneven target count in that situation.

It becomes more useful when the target count is uneven, for example 5 targets in AZ-A, 2 in AZ-B and 1 in AZ-C. Without cross-zone balancing, traffic handled by each zone's load balancer node is limited to the local targets. With cross-zone balancing, it can use all healthy registered targets.

For an ALB, cross-zone balancing is on at the load-balancer level by default. The target-group attribute can override that behaviour. For an NLB, it is off by default at the load-balancer level unless enabled.

### 22. Where would you configure cross-zone load balancing?

#### Answer

It depends on the load balancer type.

**For an ALB:** cross-zone balancing is enabled at the load-balancer level by default. I would check the target group's **Attributes** tab because the target-group setting can override the load-balancer setting.

**For an NLB:** I can enable it under the load balancer's **Attributes** tab, or configure the target-group attribute. The target group can inherit the load-balancer setting or explicitly override it.

Example AWS CLI commands:

```bash
# Enable cross-zone at the load-balancer level
aws elbv2 modify-load-balancer-attributes \
  --load-balancer-arn <load-balancer-arn> \
  --attributes Key=load_balancing.cross_zone.enabled,Value=true

# Configure cross-zone at the target-group level
aws elbv2 modify-target-group-attributes \
  --target-group-arn <target-group-arn> \
  --attributes Key=load_balancing.cross_zone.enabled,Value=true
```

I would verify the effective target-group behaviour after the change, rather than checking only the load-balancer-level setting.

---

## 6. ALB Troubleshooting / Application Sessions

### 23. How would you troubleshoot an unhealthy target behind an Application Load Balancer?

#### Answer

I would first identify why the ALB health check is failing, rather than immediately restarting the EC2 instance.

### Step 1: Check target health

In the EC2 console, I would open **Target Groups → Targets** and check the target's health status and reason code. I can also use:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

### Step 2: Verify the health-check configuration

I would check the health-check protocol, port, path, interval, timeout, healthy and unhealthy thresholds, and expected success codes. I would confirm that the application actually responds successfully on that path.

### Step 3: Check network access

I would verify that the EC2 Security Group allows traffic from the ALB Security Group on the target port. I would also check NACLs, subnet routes and host firewall rules.

### Step 4: Check the instance and application

On the instance, I would check:

```bash
systemctl status <application-service>
ss -lntp
df -h
free -m
top
```

I would review application logs and test the health endpoint locally:

```bash
curl -v http://localhost:<port>/<health-path>
```

Finally, I would fix the actual cause, confirm the target becomes healthy, and check application traffic and logs after recovery.

### 24. Five EC2 instances sit behind an ALB. Some users intermittently cannot use one application feature while the rest of the application remains accessible. How would you investigate?

#### Answer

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

### 25. Why would a general internet or connectivity problem be less likely if other application features continue to work?

#### Answer

If the same user can load the application and use other features, the basic DNS resolution, internet path, TLS connection and at least part of the application path are working.

That makes a complete internet or connectivity outage less likely. I would focus on the specific API or service used by the failing feature, its backend target, database or cache dependency, authorisation, session state and application logs.

However, I would not completely rule out networking. A feature may use a different API, port, downstream service or network path, so I would still verify that specific request path.

### 26. What would you inspect when the issue affects only one feature and only some users?

#### Answer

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

### 27. Assume you identify a faulty EC2 instance, deregister it, drain traffic, perform maintenance, register it again and confirm the target is healthy. The same users report the same issue again. What would you investigate next?

#### Answer

At this point, I would not assume the EC2 instance was the root cause. I would investigate whether the same users are being routed back to the same target, and whether the issue is related to user session or application data.

I would check:

1. Whether ALB stickiness is enabled and what cookie duration is configured.
2. Whether affected users carry an existing load-balancer or application session cookie.
3. The ALB access logs to confirm the target instance that handled their requests before and after maintenance.
4. Whether the same user-specific session, cache entry, database record or feature flag is causing the failure.
5. Whether the same application configuration or software defect exists on more than one instance.

I would correlate the user's request ID, cookie/session behaviour and target instance before changing more infrastructure.

### 28. What might have changed for those users during the short period between the application working and the issue recurring?

#### Answer

One possibility is that the user's session or load-balancer stickiness changed during that period.

For example, while the faulty target was deregistered, the ALB sent the user's request to another healthy instance and the feature started working. After the original target was registered again, the user's sticky-session cookie could cause later requests to be sent back to that target, or a new stickiness cookie could be issued.

I would confirm this using the ALB access logs, target instance IDs and browser/session behaviour. I would also check whether the user re-authenticated, the session expired, or the application loaded a new session or cache entry during that time.

The important point is to prove the routing and session behaviour with logs, not to assume that stickiness is definitely the cause.

### 29. What are sticky sessions?

#### Answer

Sticky sessions, also called session affinity, allow a load balancer to send a user's requests to the same registered target for a configured period.

For an Application Load Balancer, cookie-based stickiness can be configured on the target group. The load balancer uses its own cookie or an application-based cookie to maintain the association between the client and the target.

For example, if a user is initially routed to EC2 instance 2, subsequent requests from that user can continue to go to instance 2 while the stickiness remains valid and the target is available.

### 30. What are the benefits and disadvantages of sticky sessions?

#### Answer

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

## 7. Terraform / Infrastructure as Code

### 31. You have hands-on Terraform experience across more than ten environments. How is your implementation designed to support those environments?

#### Answer

I would avoid maintaining a completely separate copy of the same Terraform code for every environment. I use reusable modules for common infrastructure and keep environment-specific configuration separate.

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

Each environment has its own root configuration, variable values and state location. The same module can be reused with different CIDR ranges, instance sizes, tags, account IDs and scaling values.

For AWS, I would use a remote S3 backend with a separate state key for each environment, bucket versioning and state locking. I would use IAM roles or the CI/CD platform's federated identity rather than hard-coded access keys.

The pipeline would run `terraform fmt`, `terraform validate` and `terraform plan`. Production apply would require an authorised approval. I would pin provider and module versions, review plans before applying, and restrict production access.

For strict production or account separation, I prefer separate state and environment root configurations rather than relying only on a workspace name to separate everything.

### 32. What reusable Terraform modules do you have, and how do you handle environment separation?

#### Answer

Reusable modules are independent building blocks that create a particular infrastructure component and expose inputs and outputs.

Examples of modules I would commonly maintain are:

* **VPC module:** VPC, public/private subnets, route tables and Internet/NAT Gateway associations.
* **Security Group module:** reusable ingress and egress rules for application tiers.
* **EC2 module:** instance configuration, AMI, instance type, IAM profile, volumes and tags.
* **ALB module:** load balancer, listeners, target groups and health checks.
* **S3 module:** bucket configuration, encryption, versioning and access controls.

Environment-specific values are passed through variables or `.tfvars` files. I keep each environment's state separate, use separate AWS accounts or roles where required, and apply stricter approval and access controls to production.

For example:

```bash
terraform init -backend-config=backend-prod.hcl
terraform workspace show
terraform plan -var-file=prod.tfvars
```

The exact backend configuration is selected for that environment. I also review the plan to make sure that a change intended for UAT is not pointing to production state or production resources.

---

## 8. Python / Shell Scripting

### 33. Have you personally used scripting or Python? Give one or two examples. What was done manually before, what did you automate, and how much effort did it save?

#### Answer

Yes. I use Linux shell commands regularly, and I use shell scripting for repetitive administration and validation tasks. I have also worked with Python for small automation and log-processing tasks.

**Example 1: Linux server health checks using Shell**

Earlier, an engineer might log in to each server and run the same checks for filesystem usage, memory, uptime and service status. A shell script can run those checks against a server list and create one consolidated report.

```bash
#!/bin/bash

while read -r host; do
  echo "===== $host ====="
  ssh "$host" 'hostname; uptime; free -h; df -h; systemctl --failed'
done < servers.txt
```

This reduces repetitive logins and makes it easier to identify which servers need attention. In production, I would add SSH timeout handling, error logging, controlled concurrency and secure key management.

**Example 2: Log filtering using Python**

Instead of opening a large log file manually and searching line by line, a Python script can filter error messages and write them to a separate report.

```python
from pathlib import Path

log_file = Path("application.log")
output_file = Path("error_summary.log")

try:
    with log_file.open("r", encoding="utf-8", errors="replace") as source:
        errors = [line for line in source if "ERROR" in line.upper()]

    output_file.write_text("".join(errors), encoding="utf-8")
    print(f"Found {len(errors)} error lines. Report: {output_file}")
except FileNotFoundError:
    print(f"Log file not found: {log_file}")
except OSError as exc:
    print(f"File operation failed: {exc}")
```

The benefit is that the same check can be repeated consistently and the output is easier to review. For effort saved, I would use an actual before-and-after measurement from the task rather than quote an invented percentage. For example, if a manual check takes 10 minutes on each of 20 servers, that is 200 minutes of repeated work; the script's runtime and review time can then be compared with that baseline.

---

## 9. Kubernetes / Deployment Troubleshooting

### 34. Jenkins reports a successful deployment, but the newly deployed Kubernetes Pods enter CrashLoopBackOff. What would you do?

#### Answer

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

### 35. Which command would you use to identify the affected Pod?

#### Answer

I would list Pods in the application namespace and check their status, restart count and node:

```bash
kubectl get pods -n <namespace> -o wide
```

To quickly filter for the failing state:

```bash
kubectl get pods -n <namespace> | grep -E 'CrashLoopBackOff|Error|Pending'
```

I would then note the exact Pod name and container name before checking logs and events.

### 36. How would you inspect the current and previous container logs?

#### Answer

For the current container logs:

```bash
kubectl logs <pod-name> -n <namespace> -c <container-name> --tail=200
```

For the previous container instance, which is useful when the container has restarted:

```bash
kubectl logs <pod-name> -n <namespace> -c <container-name> --previous --tail=200
```

If the Pod has multiple containers, I specify the container name using `-c`. I look for application startup errors, missing configuration, authentication failures, connection errors, port binding issues and stack traces.

### 37. How would you inspect Pod events and describe output, and what complete command sequence would you run?

#### Answer

I would run the commands in this order. I would replace the namespace, Deployment and Pod placeholders with the actual values.

```bash
# 1. Check the Deployment and rollout
kubectl get deployment -n <namespace>
kubectl rollout status deployment/<deployment-name> -n <namespace>

# 2. Identify Pods and restart counts
kubectl get pods -n <namespace> -o wide

# 3. Inspect the affected Pod in detail
kubectl describe pod <pod-name> -n <namespace>

# 4. Check the current container logs
kubectl logs <pod-name> -n <namespace> \
  -c <container-name> --tail=200

# 5. Check logs from the previous crashed container
kubectl logs <pod-name> -n <namespace> \
  -c <container-name> --previous --tail=200

# 6. Review namespace events in time order
kubectl get events -n <namespace> \
  --sort-by='.metadata.creationTimestamp'

# 7. Check ReplicaSets and Service endpoints
kubectl get rs -n <namespace>
kubectl get svc,endpoints -n <namespace>
```

In the `describe` output and events, I would look for `OOMKilled`, `BackOff`, failed liveness or readiness probes, image pull errors, missing Secrets or ConfigMaps, volume mount problems and scheduling failures.

Then I would correlate the event time with the application logs. For example, if the Pod is `OOMKilled`, I would inspect memory usage and limits. If the readiness probe fails, I would check the application startup time, health endpoint, port and probe configuration. If the logs show a database connection failure, I would validate DNS, network policy, Security Groups where relevant, credentials and database availability.

I would fix the root cause, monitor the new Pods and confirm the rollout and application smoke test are successful. If the new release is clearly responsible and service recovery is urgent, I would use the approved rollback procedure:

```bash
kubectl rollout undo deployment/<deployment-name> -n <namespace>
kubectl rollout status deployment/<deployment-name> -n <namespace>
```

---

# Summary Insight

* **Linux operations and security patching:** explain change control, risk assessment, phased rollout, validation and rollback.
* **Kernel troubleshooting:** know how to boot the previous kernel, inspect logs, verify `/boot`, and rebuild initramfs when required.
* **AWS networking:** be clear about public/private subnet placement, NAT Gateway, stateful Security Groups, stateless NACLs and route tables.
* **High availability and ALB:** explain multi-AZ traffic flow, target health, cross-zone balancing, access logs and sticky sessions.
* **Terraform:** focus on reusable modules, environment-specific configuration, isolated remote state and controlled production applies.
* **Scripting:** use real examples and measured savings. Do not claim production automation or numerical savings that you cannot explain.
* **Kubernetes:** distinguish a successful manifest deployment from a healthy application, and know the complete `kubectl` troubleshooting sequence.

## Reference Links

* [AWS NAT Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
* [AWS Application Load Balancer target group attributes](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)* [AWS Network Load Balancer cross-zone settings](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/edit-target-group-attributes.html)
* [Terraform S3 backend and state locking](https://developer.hashicorp.com/terraform/language/backend/s3)