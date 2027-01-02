# Interview Questions : Unidentified Company – Senior DevOps Engineer Interview (4–7 Years)

## Banking-domain context for interview answers

Frame practical examples around a banking environment: customer and account services, payment or transfer APIs, transaction processing, reconciliation, and dependencies on core-banking or other downstream services. When a scenario involves a payment or transfer, mention transaction integrity, idempotency, safe retries and avoiding duplicate processing.

For security and operations, consider protection of customer, account and transaction data; least-privilege access; managed secrets and encryption; network segmentation; audit trails; approved change windows; tested rollback; high availability and recovery; and monitoring of latency, errors, transaction outcomes, queue delays and database connections.

Use the AWS, Terraform, CloudFormation, Ansible, Jenkins, GitLab, Docker, Kubernetes, Helm, Python/Bash and monitoring experience only to the depth supported by V8. The banking-domain context is supplied by the candidate for interview preparation. V8 does not name a bank client, exact application architecture, transaction volumes or compliance scope. Treat unconfirmed implementation details as design examples, not personal achievements.

## Questions

1. What AWS services have you used in your daily work?
2. What are the backend services for AWS Lambda?
3. Your EC2 instance is running very slowly when you try to log in. How would you troubleshoot it?
4. How would you launch a public EC2 instance, and what is the major difference between public and private EC2
instances?
5. How do you make one subnet public and another subnet private?
6. If you experience a storage-related issue on an EC2 Linux machine, how would you fix it?
7. How would you monitor CPU and memory thresholds for EC2 instances?
8. What do you understand by CloudWatch Logs and CloudWatch Events?
9. Have you used SNS topics? For what purpose, and how have you integrated them?
10. Have you worked with AWS CloudFormation?
11. How can you provide temporary access to one object in a private S3 bucket without making the bucket public?
12. What are lifecycle rules in an S3 bucket?
13. You have three AWS accounts, each with a VPC, and applications in those VPCs need to communicate. How would
you establish communication between them?
14. An EC2 application has no internet access and you do not want to use a NAT Gateway. How would you allow it to
communicate with S3?
15. What are the different types of VPC endpoints? When would you use a Gateway Endpoint or an Interface Endpoint?
16. You have stated that CI/CD automation reduced deployment time by 40%. How did you achieve that?
17. How would you ensure zero downtime when upgrading an application?
18. When should you use blue-green deployment, and when should you use a rolling update?
19. How are you using AWS Karpenter?
20. You have development, staging and production environments. How would you manage Terraform state files and
configuration for them?
21. What are the advantages and disadvantages of Terraform compared with CloudFormation?
22. If someone manually changes a Security Group rule in the AWS Console and you run terraform apply again, how will
the pipeline behave?
23. What do you understand by stateful and stateless applications?
24. You have ten Pods and ten nodes. How would you ensure that one Pod is scheduled on each node?
25. How would you deploy a Datadog agent so that it collects metrics from every node in a Kubernetes cluster?
26. Would you deploy the monitoring agent as a StatefulSet, DaemonSet or Deployment, and why?
27. How would you deploy Prometheus Node Exporter so that metrics are collected from each node?
28. You have production, development and test RDS instances. How would you stop the development and test
databases when they are not being used to save cost while keeping production available?
29. Are you aware of Jenkins shared libraries?
30. Your Terraform state file has become corrupted. How would you restore it and prevent the issue from happening
again?
31. A VPC was created manually in the AWS Console. Without accessing the Console, how would you use its name to
retrieve the subnet ID and pass it to an EC2 resource in Terraform?
32. You have separate Terraform modules for a VPC and an RDS instance. How would you ensure the RDS module is
created only after the VPC is ready?
33. Your Linux server has a disk-space issue and is running slowly. What troubleshooting steps would you take?
34. How would you make an application highly available and scalable?
35. What different scaling policies can you configure in an Auto Scaling Group?
36. Can you configure step-based scaling so different numbers of EC2 instances launch at CPU thresholds such as
50%, 70% and 90%?
37. Your Kubernetes Pod keeps crashing after deployment. How would you troubleshoot it, and which command would
you use to check its status?
38. What are the possible causes of ImagePullBackOff?
39. How would you troubleshoot a permission error when executing a script on a Linux server?
40. What is the difference between git fetch and git pull?
41. What is Blue Ocean in Jenkins?
42. How would you manage sensitive information such as API keys or tokens in a Jenkins pipeline?
43. What do you understand by a VPC?
44. How would you explain the concept of a VPC to a non-technical person?
45. How would you explain cloud computing to a non-technical person?
46. Can you delete a Docker image while a container created from that image is running? What happens to the
container?
47. You need prerequisites to be completed automatically whenever an EC2 instance becomes ready. How would you
automate that, and have you used EC2 user data?
48. What major challenges have you faced as a DevOps engineer, and what did you learn from them?

---

## Interview Questions Category wise

### 1. AWS, EC2, Networking and Storage
Questions 1–15 and 43.

### 2. CI/CD, Terraform, Deployment and Scaling
Questions 16–22, 28–32, 35–36, 40–42 and 47.

### 3. Kubernetes, Containers and Monitoring
Questions 23–27, 37–38 and 46.

### 4. Linux and Communication
Questions 33–34, 39, 44–45 and 48.

---

# Answers

## 1. What AWS services have you used in your daily work?

**Suggested answer:**

"My AWS work includes EC2, VPC, IAM, S3, EBS, ELB/ALB, Auto Scaling, EKS, ECS, Lambda, Route 53, CloudWatch, NAT instances and security groups. I work across compute, networking, storage, access management, application platform support and production operations.

I also use or work with AWS security services such as Secrets Manager, KMS, GuardDuty, WAF and Security Hub. I explain the services I administer regularly separately from those where my exposure is broader."

## 2. What are the backend services for AWS Lambda?

**Suggested answer:**

"Lambda is a compute service, so it is commonly integrated with event sources and downstream services. API Gateway or an Application Load Balancer can invoke a function for an API request. S3 can invoke it when an object is uploaded. EventBridge can invoke it on a schedule or when an event occurs. SQS, SNS, DynamoDB Streams and Kinesis can also act as event sources.

The Lambda function itself can call downstream services such as DynamoDB, RDS, S3 or another API, using its execution role and network configuration."

**Clarify the phrase:** If the interviewer means services that trigger Lambda, describe event sources. If they mean services Lambda can call, describe downstream dependencies and integrations.

## 3. Your EC2 instance is running very slowly when you try to log in. How would you troubleshoot it?

**Suggested answer:**

"First, I confirm whether the issue is SSH connectivity or slow operating-system response. I check the EC2 instance state, system and instance status checks, CloudWatch metrics and recent changes.

If I can access the instance through an approved route, I check CPU, memory, load average, disk space, inode usage, disk I/O and network. I look for runaway processes, high I/O wait, a full filesystem, memory pressure or SSH daemon issues. I inspect logs and recent deployments before restarting anything."

**Commands:**

~~~bash
uptime  # Check system uptime and load.
top  # View running processes.
free -h  # Check memory usage.
df -h  # Check disk space.
df -i  # Check disk space.
iostat -xz 1 5  # Check disk activity and wait time five times.
vmstat 1 5  # Check memory, swap and CPU activity five times.
ps -eo pid,cmd,%cpu,%mem --sort=-%cpu | head  # List processes.
sudo journalctl -u sshd --since "30 minutes ago"  # Read recent SSH service logs.
sudo tail -n 100 /var/log/messages  # Read the latest system log messages.
~~~

Also check EBS metrics, instance limits and network throughput. Preserve diagnostic information before rebooting a production server.

## 4. How would you launch a public EC2 instance, and what is the major difference between public and private EC2
instances?

**Suggested answer:**

"I launch an EC2 instance into a subnet that has a route to an Internet Gateway, assign a public IPv4 address or Elastic IP if required, and attach a security group that allows only the necessary inbound traffic from approved source ranges. I also attach a least-privilege IAM instance profile and use a hardened AMI.

A public instance has a public address and a route that allows internet connectivity, subject to security controls. A private instance does not have a public IP and is not directly reachable from the internet. It can still communicate privately within the VPC or use a controlled outbound path such as NAT or a VPC endpoint."

A public subnet is identified by its route to an Internet Gateway. Assigning a public IP alone does not create internet connectivity.

## 5. How do you make one subnet public and another subnet private?

**Suggested answer:**

"For the public subnet, I associate a route table with a default route, 0.0.0.0/0, pointing to an Internet Gateway. An instance also needs a public IPv4 address or Elastic IP and appropriate security-group rules.

For the private subnet, I use a route table without a direct route to the Internet Gateway. If outbound internet access is required, I can route through a NAT Gateway or NAT instance in a public subnet. If the workload only needs AWS services such as S3, I can use a VPC endpoint instead of general internet access."

## 6. If you experience a storage-related issue on an EC2 Linux machine, how would you fix it?

**Suggested answer:**

"First, I identify whether the problem is low disk space, inode exhaustion, filesystem errors, an EBS performance issue or a volume that has not been expanded at the operating-system level. I check block devices, mount points, filesystem usage and system logs.

If capacity is full, I identify the directory consuming space before deleting anything. If the EBS volume needs expansion, I take an appropriate snapshot, modify the EBS volume, extend the partition if required and then grow the filesystem using the correct tool for that filesystem."

**Commands:**

~~~bash
lsblk  # List disks and partitions.
df -hT  # Check disk space.
df -i  # Check disk space.
sudo du -xhd1 /var 2>/dev/null | sort -h  # Find the largest folders under /var.
sudo dmesg -T | tail -n 50  # Check recent kernel messages.
sudo journalctl -p err --since "1 hour ago"  # Show system errors from the last hour.
sudo pvs  # List LVM physical volumes.
sudo vgs  # Show LVM volume groups and free space.
sudo lvs  # List logical volumes.
~~~

For XFS, use the appropriate partition/LVM expansion and then xfs_growfs. For ext4, use the appropriate expansion and then resize2fs. Do not run filesystem repair tools on a mounted production filesystem without following the recovery procedure.

## 7. How would you monitor CPU and memory thresholds for EC2 instances?

**Suggested answer:**

"EC2 publishes basic CPU utilization and network metrics to CloudWatch. For memory and filesystem usage, I install and configure the CloudWatch Agent because these are operating-system-level metrics and are not included in the basic EC2 metrics by default.

I create CloudWatch alarms with suitable periods and evaluation counts. For example, CPU above an agreed threshold for several consecutive periods can trigger an SNS notification. I avoid alerting on one short spike unless the service requirement demands it."

**Implementation:** Configure the CloudWatch Agent, collect memory and disk metrics, create CloudWatch alarms, route notifications through SNS or an incident integration, and tune thresholds against normal workload behaviour.

## 8. What do you understand by CloudWatch Logs and CloudWatch Events?

**Suggested answer:**

"My resume lists Amazon CloudWatch as a monitoring tool. CloudWatch Logs can centralize log events from applications, operating systems and AWS services. Common features include log groups and streams, retention settings, metric filters and Logs Insights queries.

CloudWatch Events is the former name of Amazon EventBridge. EventBridge receives events from AWS services or custom sources and routes them to targets such as Lambda, SNS, SQS or Step Functions. It also supports scheduled rules and event patterns. I would explain the CloudWatch features I have personally used separately from features I know conceptually."

## 9. Have you used SNS topics? For what purpose, and how have you integrated them?

**Suggested answer:**

"My resume does not provide a specific SNS integration example, so I would not invent one. I understand the common pattern: a CloudWatch alarm publishes to an SNS topic, and SNS fans out the notification to email, HTTPS endpoints, SQS or Lambda subscribers.

For example, when an EC2 CPU alarm enters the ALARM state, CloudWatch can publish a message to an SNS topic. The topic can notify the operations mailbox or trigger an incident integration. I would configure access policies, encryption where required, subscriptions and delivery monitoring."

## 10. Have you worked with AWS CloudFormation?

**Suggested answer:**

"CloudFormation is part of my Infrastructure as Code toolkit alongside Terraform and Ansible. CloudFormation uses YAML or JSON templates to describe AWS resources. A stack is the managed unit created from that template.

The template can define parameters, resources, outputs, mappings, conditions and intrinsic functions. When the template changes, CloudFormation change sets allow the team to review the planned changes before execution."

## 11. How can you provide temporary access to one object in a private S3 bucket without making the bucket public?

**Suggested answer:**

"I would generate a pre-signed URL for that specific object with a short expiry time. The bucket remains private, and the URL grants temporary access using the permissions of the IAM principal that generated it.

I would use the minimum required duration, restrict the signing role to that object or prefix, and avoid exposing the URL in logs or public channels. Anyone who receives the URL can use it until it expires, so I treat it like a temporary bearer credential."

~~~bash
aws s3 presign s3://private-bucket/reports/report.pdf --expires-in 900  # Run the AWS CLI command.
~~~

This example creates a URL valid for 15 minutes, subject to the signing credentials and bucket policies.

## 12. What are lifecycle rules in an S3 bucket?

**Suggested answer:**

"S3 Lifecycle rules automatically transition objects to lower-cost storage classes or expire them according to age, prefix or object tags. For example, application logs may move to a lower-cost archival class after a defined period and be deleted after the retention requirement ends.

I check the business and regulatory retention policy before creating a rule. I also consider versioned objects, noncurrent-version expiration, incomplete multipart uploads and minimum storage-duration charges."

## 13. You have three AWS accounts, each with a VPC, and applications in those VPCs need to communicate. How would
you establish communication between them?

**Suggested answer:**

"For three VPCs that need connectivity at scale, I would generally consider AWS Transit Gateway. I would create or use a central Transit Gateway, attach each VPC from its account, share the Transit Gateway with other accounts through AWS Resource Access Manager where appropriate, and configure attachments, route tables and VPC route tables.

I would ensure CIDR ranges do not overlap and apply security groups, network ACLs and Transit Gateway route-table segmentation. For only three VPCs with limited point-to-point communication, VPC peering is also an option, but peering is non-transitive, so each required pair needs a direct peering connection."

## 14. An EC2 application has no internet access and you do not want to use a NAT Gateway. How would you allow it to
communicate with S3?

**Suggested answer:**

"I would create an S3 Gateway VPC Endpoint and associate it with the route table used by the private subnet. The route table gets a route to the S3 managed prefix list through the endpoint, so traffic to S3 does not need a NAT Gateway or Internet Gateway.

I would also configure the endpoint policy and S3 bucket policy to allow only the required bucket and actions, and confirm that the instance role has the required IAM permissions."

A Gateway Endpoint for S3 has no additional endpoint charge. It is regional and does not provide general internet access.

## 15. What are the different types of VPC endpoints? When would you use a Gateway Endpoint or an Interface Endpoint?

**Suggested answer:**

"The main VPC endpoint types are Gateway endpoints and Interface endpoints. Gateway endpoints are available for S3 and DynamoDB. They add routes to selected route tables and do not use PrivateLink.

Interface endpoints create endpoint network interfaces in selected subnets and use AWS PrivateLink. They are used for many AWS services and supported endpoint services, and traffic reaches them through private IP addresses. I choose based on the service, connectivity requirements, DNS configuration and cost."

| Gateway endpoint | Interface endpoint |
|---|---|
| Supports S3 and DynamoDB | Supports many AWS and endpoint services |
| Route-table entry | ENI with private IP in subnet |
| No hourly endpoint charge | Hourly and data-processing charges generally apply |
| Does not use PrivateLink | Uses AWS PrivateLink |

## 16. You have stated that CI/CD automation reduced deployment time by 40%. How did you achieve that?

**Resume correction and suggested answer:**

"My available resume records a 40% reduction in MTTR through monitoring and observability improvements. It does not attribute a 40% reduction to deployment duration, so I would not confirm that claim unless I have a separate documented deployment metric.

For CI/CD, the improvement approach is to automate repeatable steps such as checkout, build, tests, package creation, deployment and validation; reuse pipeline templates; reduce manual steps where policy permits; and make release evidence and rollback consistent. To quantify deployment-time improvement, I would compare the before-and-after median deployment duration over a defined sample of releases."

Do not confuse MTTR with deployment duration or change-failure rate.

## 17. How would you ensure zero downtime when upgrading an application?

**Suggested answer:**

"I would first confirm the application is designed to run multiple healthy replicas and that the load balancer only sends traffic to ready instances. Then I would use a rolling deployment or blue-green strategy based on application compatibility and rollback needs.

For Kubernetes, I would configure readiness probes, a Deployment rolling-update strategy, sufficient replicas, graceful termination and a PodDisruptionBudget for voluntary disruptions. I would keep database changes backward-compatible, deploy the new version gradually, validate health and latency, and stop or roll back if error rates increase."

## 18. When should you use blue-green deployment, and when should you use a rolling update?

**Suggested answer:**

"I use blue-green when I need a clear separation between the current and new versions and a quick traffic switch or rollback. It is useful for higher-risk releases, but it requires capacity to run both environments at the same time.

I use rolling updates when I want to replace instances or Pods gradually without maintaining a complete duplicate environment. It is more resource-efficient, but both versions may run simultaneously during the rollout, so they must be compatible."

## 19. How are you using AWS Karpenter?

**Suggested answer:**

"My resume does not list Karpenter as a tool I have used in production, so I would not claim hands-on ownership. I understand its purpose in EKS.

Karpenter watches for Pods that cannot be scheduled because existing nodes do not meet their resource or scheduling requirements. It evaluates constraints such as CPU, memory, architecture, instance family, zones, labels and taints, then provisions suitable EC2 capacity. It can also consolidate underutilized nodes according to NodePool and disruption settings.

For production, I would define NodePools and EC2NodeClasses carefully, use approved AMIs, set resource limits and disruption budgets, and test consolidation behaviour before enabling it broadly."

## 20. You have development, staging and production environments. How would you manage Terraform state files and
configuration for them?

**Suggested answer:**

"For a multi-environment Terraform design, I would use reusable modules for common resources and keep environment-specific values such as instance sizes, CIDRs and replica counts in separate configuration. Each environment should have isolated state, ideally with separate backend keys or separate state storage and access controls.

For AWS, I would use an S3 remote backend with versioning, encryption, restricted IAM permissions and state locking using the supported S3 lock-file mechanism. Production should have tighter approvals and separate credentials. I would run plan and apply as controlled pipeline stages and never commit state files or secret values to Git. My resume confirms Terraform provisioning, but does not specify the exact module/state layout used by my team."

Example state-key layout:

~~~text
dev/network/terraform.tfstate
stage/network/terraform.tfstate
prod/network/terraform.tfstate
~~~

Workspaces can be useful for instances of the same configuration, but I prefer clearly separated state and access boundaries for production.

## 21. What are the advantages and disadvantages of Terraform compared with CloudFormation?

**Suggested answer:**

"Terraform supports multiple cloud providers through providers and has a large module ecosystem, so it is useful when teams manage AWS, GCP and other platforms using one workflow. Its declarative HCL is readable, and the state model allows plans to be reviewed before changes are applied.

CloudFormation is AWS-native and integrates directly with AWS resource types, IAM and stack operations. Terraform introduces state-management responsibilities and provider-version concerns. CloudFormation is less suitable when the same standard needs to manage several cloud providers."

| Terraform | CloudFormation |
|---|---|
| Multi-cloud provider ecosystem | AWS-native |
| HCL and reusable modules | YAML/JSON templates and nested stacks |
| State file must be protected and locked | Stack state managed by AWS |
| Broad community modules/providers | Direct AWS service integration |
| Provider versions can affect behaviour | Resource support depends on CloudFormation availability |

## 22. If someone manually changes a Security Group rule in the AWS Console and you run terraform apply again, how will
the pipeline behave?

**Suggested answer:**

"Terraform refreshes the current remote object during planning and compares it with the desired configuration and state. If the manually changed rule is managed by Terraform and the configuration still specifies the old value, the plan will normally show the drift and propose restoring the configured rule. If the rule is not managed by that state, Terraform will not automatically own or correct it.

I would run and review terraform plan first. I would not blindly apply it because the manual change might be an emergency fix. I would confirm the intended state with the owner, update the code if the change is approved, or apply the reviewed plan to restore the declared configuration."

## 23. What do you understand by stateful and stateless applications?

**Suggested answer:**

"A stateless application does not keep user or session state on a particular instance or Pod between requests. Any healthy replica can handle the next request, which makes horizontal scaling easier.

A stateful application keeps data or session state, such as a database or persistent file, and needs storage or identity to survive restarts. Stateful workloads need careful handling of persistent volumes, backups, replication and recovery.

For cloud-native design, I try to keep application compute stateless and store persistent data in a suitable managed data service."

## 24. You have ten Pods and ten nodes. How would you ensure that one Pod is scheduled on each node?

**Suggested answer:**

"If the requirement is one copy on every eligible node, I would use a DaemonSet. Kubernetes automatically creates one Pod from that DaemonSet on each eligible node.

If these are ten replicas of a normal application Deployment and I want no two replicas on the same node, I would use required Pod anti-affinity with the topology key kubernetes.io/hostname, or topology spread constraints. The choice depends on whether I need a node-level daemon or a fixed number of application replicas."

DaemonSet is the natural controller for one Pod per eligible node. Anti-affinity is for spreading application replicas.

## 25. How would you deploy a Datadog agent so that it collects metrics from every node in a Kubernetes cluster?

**Suggested answer:**

"My resume does not list Datadog as a tool I have used, so I would describe the deployment design rather than claim project experience. Datadog recommends installing its Kubernetes Agent through the Datadog Operator or Helm. The node Agent runs as a DaemonSet so it has one Pod on each eligible node; a Cluster Agent can provide cluster-level collection and metadata features.

I would create the required service account and RBAC, store the API key securely, configure metrics and log collection, apply node selectors or tolerations where needed, and validate that every intended node is reporting."

## 26. Would you deploy the monitoring agent as a StatefulSet, DaemonSet or Deployment, and why?

**Suggested answer:**

"For a node-level monitoring agent that must run on every node, I would use a DaemonSet. Kubernetes creates one Pod on each eligible node and adds the Pod automatically when a new node joins.

I would use a Deployment for a stateless central service where I want a chosen number of replicas. I would use a StatefulSet when Pods need stable identities, ordered operations or persistent storage, such as a stateful database. For node agents, DaemonSet is the usual choice."

## 27. How would you deploy Prometheus Node Exporter so that metrics are collected from each node?

**Suggested answer:**

"I would deploy Node Exporter as a DaemonSet so one exporter runs on every eligible Linux node. Prometheus would discover the exporter endpoints through Kubernetes service discovery and scrape the Node Exporter metrics endpoint, usually port 9100.

I would restrict access to the metrics endpoint to Prometheus, apply the right host metrics mounts and permissions for the deployment model, and check that targets are up in Prometheus."

~~~bash
kubectl get daemonset -n monitoring  # List the Kubernetes resource.
kubectl get pods -n monitoring -o wide  # List the Kubernetes resource.
~~~

Then I would check Prometheus Targets or query the up metric and verify that the exporter targets are being scraped.

## 28. You have production, development and test RDS instances. How would you stop the development and test
databases when they are not being used to save cost while keeping production available?

**Suggested answer:**

"I would keep production out of the stop schedule. For development and test, I would use an approved schedule implemented with EventBridge and Lambda or an established instance scheduler. The automation would identify only resources carrying the correct environment tags, stop them outside working hours and start them before the team needs them.

I would check database engine and deployment limitations first. RDS DB instances can only remain stopped for a limited period before AWS automatically starts them again, so the scheduler must account for that. I would also notify teams, protect backups and snapshots, and verify applications reconnect after the database starts."

Use tag-based targeting such as Environment=dev or Environment=test, explicit allow-lists, time-zone awareness, start/stop status checks and notifications. Never target production by default.

## 29. Are you aware of Jenkins shared libraries?

**Suggested answer:**

"Yes. Jenkins Shared Libraries allow teams to move common pipeline logic into reusable Groovy code, instead of copying the same stages into every Jenkinsfile.

For example, we can create reusable functions for checkout, Maven build, unit tests, image build, vulnerability scanning and deployment. A Jenkinsfile can load a library and call the shared steps. This improves consistency and makes maintenance easier."

Typical library structure:

~~~text
shared-library/
  vars/
    buildJavaApp.groovy
    deployHelmChart.groovy
  src/
    com/company/pipeline/
  resources/
~~~

The vars directory commonly contains globally available pipeline steps; src contains Groovy classes; resources contains supporting files.

## 30. Your Terraform state file has become corrupted. How would you restore it and prevent the issue from happening
again?

**Suggested answer:**

"First, I would stop concurrent Terraform runs and preserve a copy of the current state and logs. If the state is stored in S3 with versioning enabled, I would identify the last known good version and restore it through the controlled recovery process. I would validate the recovered state and back up the current version before using terraform state push.

If state cannot be recovered, I would rebuild the state carefully by importing existing resources. I would never recreate production infrastructure just because the state file is damaged."

**Prevention:** Remote backend with versioning and encryption, state locking, strict IAM permissions, audit logs, tested backups and no manual editing of state JSON.

## 31. A VPC was created manually in the AWS Console. Without accessing the Console, how would you use its name to
retrieve the subnet ID and pass it to an EC2 resource in Terraform?

**Suggested answer:**

"I would use Terraform data sources to query the existing VPC and subnets using tags or filters. I would filter the VPC by its Name tag, then query subnets by the VPC ID and their Name tag. The resulting subnet ID can be passed to the EC2 instance resource.

I would make the query unambiguous. If more than one subnet matches, I would filter by Availability Zone or subnet role rather than arbitrarily choosing the first one."

~~~hcl
data "aws_vpc" "banking" { # Find the existing banking VPC.
  tags = { Name = "banking-vpc" } # Find it by its Name tag.
} # Finish the VPC lookup.

data "aws_subnet" "app" { # Find the private application subnet.
  vpc_id = data.aws_vpc.banking.id # Search inside that VPC.
  tags = { Name = "banking-private-subnet-a" } # Match the subnet name.
} # Finish the subnet lookup.

resource "aws_instance" "app" { # Create the application server.
  ami           = var.ami_id # Use the approved AMI.
  instance_type = "t3.small" # Select the instance size.
  subnet_id     = data.aws_subnet.app.id # Place it in the private subnet.
} # Finish the EC2 resource.
~~~

The one() function fails if zero or more than one IDs are returned, which is safer than silently selecting an arbitrary subnet. In production, also filter for the expected Availability Zone and subnet role.

## 32. You have separate Terraform modules for a VPC and an RDS instance. How would you ensure the RDS module is
created only after the VPC is ready?

**Suggested answer:**

"I would expose the required VPC outputs, such as private subnet IDs and security group IDs, from the VPC module. I would pass those outputs as input variables to the RDS module. Terraform then understands the dependency automatically because the RDS module input references the VPC module output.

If an ordering dependency is not represented by an input reference, I can use module-level depends_on, but I prefer explicit data flow through outputs."

~~~hcl
module "vpc" {  # Call a reusable module.
  source = "./modules/vpc"  # Use the reusable VPC module.
}  # End this block.

module "database" {  # Call a reusable module.
  source     = "./modules/rds"  # Use the reusable database module.
  subnet_ids = module.vpc.private_subnet_ids  # Place the database in the VPC private subnets.
}  # End this block.
~~~

The output reference already creates the dependency. Add depends_on only when there is a real dependency not represented in the data flow.

## 33. Your Linux server has a disk-space issue and is running slowly. What troubleshooting steps would you take?

**Suggested answer:**

"First, I check filesystem and inode usage using df -h and df -i. Then I identify which mount and directory is consuming space using du. I check large logs, temporary files, old packages, core dumps and application data, but I do not delete files blindly.

If disk usage is normal but the server is still slow, I check disk latency and throughput using iostat, system load using uptime, and process activity using top. If more capacity is required, I extend the EBS volume and the partition, LVM and filesystem in the correct order."

~~~bash
df -hT  # Check disk space.
df -i  # Check disk space.
lsblk  # List disks and partitions.
sudo du -xhd1 /var 2>/dev/null | sort -h  # Find the largest folders under /var.
sudo find /var/log -type f -size +500M -ls  # Find log files larger than 500 MB.
iostat -xz 1 5  # Check disk activity and wait time five times.
top  # View running processes.
vmstat 1 5  # Check memory, swap and CPU activity five times.
~~~

## 34. How would you make an application highly available and scalable?

**Suggested answer:**

"I would remove single points of failure. I would run multiple application instances across Availability Zones behind a load balancer, use health checks and auto scaling, and keep the application tier stateless where possible.

For the data layer, I would select a highly available database design with backups and appropriate replication. I would add caching or queues where they fit, monitor latency and error rates, and test failover and recovery. High availability is not just adding more instances; dependencies and deployments must also be resilient."

## 35. What different scaling policies can you configure in an Auto Scaling Group?

**Suggested answer:**

"The common EC2 Auto Scaling policies include target tracking, step scaling and simple scaling. There is also scheduled scaling for known time-based demand and predictive scaling for recurring patterns.

Target tracking maintains a chosen metric near a target, such as average CPU utilization. Step scaling changes capacity by different amounts according to how far a CloudWatch alarm breaches its threshold. Simple scaling applies a single adjustment and uses cooldown behaviour. For common dynamic use cases, AWS recommends considering target tracking or step scaling."

## 36. Can you configure step-based scaling so different numbers of EC2 instances launch at CPU thresholds such as
50%, 70% and 90%?

**Suggested answer:**

"Yes. I can publish CPU utilization to CloudWatch and configure a step-scaling policy with a CloudWatch alarm and step adjustments. For example, once CPU crosses the base threshold, the policy can add one instance for a small breach, two for a larger breach and three for a severe breach.

I would define the adjustment ranges carefully, set minimum and maximum capacity, and include instance warmup so the Auto Scaling Group does not react too aggressively. I would also make sure the CPU metric represents workload demand accurately."

**Illustrative design:** 50% breach adds one instance, 70% adds two, and 90% adds three. In a real step-scaling policy, step adjustments are ranges relative to the alarm threshold; separate alarms and policies are another way to implement explicit thresholds.

## 37. Your Kubernetes Pod keeps crashing after deployment. How would you troubleshoot it, and which command would
you use to check its status?

**Suggested answer:**

"First, I check the Pod status and restart count, then describe the Pod to see events and scheduling or probe failures. I check the current and previous container logs, because a container may exit before I capture its current output.

I then inspect the Deployment, ReplicaSet, image, environment variables, ConfigMaps, Secrets, resource limits and probes. Depending on the reason, I may find OOMKilled, application startup failure, missing configuration, failed dependency connectivity or an incorrect command."

~~~bash
kubectl get pods -n <namespace>  # List the Kubernetes resource.
kubectl describe pod <pod-name> -n <namespace>  # Show details and events.
kubectl logs <pod-name> -n <namespace>  # Read the container logs.
kubectl logs <pod-name> -n <namespace> --previous  # Read the container logs.
kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp  # List the Kubernetes resource.
kubectl get deployment <deployment-name> -n <namespace> -o yaml  # List the Kubernetes resource.
~~~

## 38. What are the possible causes of ImagePullBackOff?

**Suggested answer:**

"ImagePullBackOff means Kubernetes tried to pull the container image but failed, and it is retrying with increasing delay. Common causes include an incorrect image name or tag, missing image, registry authentication failure, missing imagePullSecret, network or DNS problems, rate limits or registry permissions.

I check the exact error in kubectl describe pod, verify the image path and tag, confirm the node can reach the registry, and check the pull secret and service account."

## 39. How would you troubleshoot a permission error when executing a script on a Linux server?

**Suggested answer:**

"I check the file permissions, owner, group, directory traversal permissions and filesystem mount options. I verify that the script has a valid interpreter in its shebang and that the target user has permission to execute it.

I use ls -l, namei -l, file and mount to inspect the issue. If the script needs execute permission, I use a controlled chmod or group ownership change, following least privilege. I also check whether the filesystem is mounted with noexec."

~~~bash
ls -l script.sh  # Check the script owner and permissions.
namei -l /path/to/script.sh  # Check permissions on every folder in the path.
file script.sh  # Identify the script file type.
head -n 1 script.sh  # Check the script interpreter line.
mount | grep noexec  # Check whether the filesystem blocks execution.
chmod u+x script.sh  # Change file permissions.
~~~

## 40. What is the difference between git fetch and git pull?

**Suggested answer:**

"git fetch downloads new commits and references from the remote repository but does not merge them into my current branch. It lets me inspect remote changes first.

git pull fetches the remote updates and then integrates them into the current branch, usually through merge or rebase depending on configuration. I use fetch when I want to review changes before integrating them."

~~~bash
git fetch origin  # Run the Git command.
git log --oneline HEAD..origin/main  # Run the Git command.
git pull --rebase origin main  # Run the Git command.
~~~

## 41. What is Blue Ocean in Jenkins?

**Suggested answer:**

"Blue Ocean is a Jenkins user interface designed to make pipeline execution easier to view. It presents pipeline stages, steps and failures visually, so it is easier to identify where a build failed and inspect logs.

It is a visualization and user-experience layer, not a separate CI/CD engine. Jenkins pipelines can run without Blue Ocean."

## 42. How would you manage sensitive information such as API keys or tokens in a Jenkins pipeline?

**Suggested answer:**

"I store credentials in Jenkins Credentials rather than hard-coding them in the Jenkinsfile or source repository. I bind the credential only for the stage that needs it, use a least-privilege account, and make sure the value is not printed in logs.

For AWS, I prefer short-lived role credentials or OIDC federation where supported instead of long-lived access keys. I also rotate credentials and restrict who can configure or read them."

~~~groovy
pipeline {  // Start the Jenkins pipeline.
    agent any  // Run the pipeline on an available Jenkins agent.
    stages {  // Define the steps in this pipeline.
        stage('Call API') {  // Name this stage.
            steps {  // Run the command that calls the API.
                withCredentials([string(credentialsId: 'api-token', variable: 'API_TOKEN')]) {  // Load the token from Jenkins Credentials.
                    sh 'curl --fail --silent -H "Authorization: Bearer $API_TOKEN" https://bank-api.example/health'  // Check the banking API using the stored token.
                }  // End this Jenkins block.
            }  // End this Jenkins block.
        }  // End this Jenkins block.
    }  // End this Jenkins block.
}  // End this Jenkins block.
~~~

Do not use Groovy string interpolation to insert secrets into shell commands. Let the shell expand the environment variable, and ensure command tracing cannot expose it.

## 43. What do you understand by a VPC?

**Suggested answer:**

"A VPC is a logically isolated virtual network in AWS where I launch resources such as EC2 instances, databases and load balancers. I define its IP address range and divide it into subnets. I control traffic using route tables, security groups and network ACLs, and connect it to other networks using gateways, peering, VPN or Transit Gateway."

## 44. How would you explain the concept of a VPC to a non-technical person?

**Suggested answer:**

"I would compare a VPC to a private office building. The building has its own address range and internal rooms. Some rooms are public-facing, like reception, while others are restricted, like finance or server rooms. Security guards and doors control who can enter each area.

In the same way, a VPC gives cloud resources a private network, and subnets, routes and security rules control how they communicate."

## 45. How would you explain cloud computing to a non-technical person?

**Suggested answer:**

"Cloud computing is like renting computing resources instead of buying and maintaining your own servers. A company can use storage, servers and databases over the internet or private networks and pay according to the resources it consumes.

The cloud provider maintains the underlying data centres and physical infrastructure, while the company is still responsible for configuring its applications, access, data and security correctly."

## 46. Can you delete a Docker image while a container created from that image is running? What happens to the
container?

**Suggested answer:**

"Docker normally prevents removing an image that is still referenced by a container. If I force-remove the image tag, the already-running container can continue because its container filesystem and image layers are already in use. However, I may not be able to create another container from that removed image reference until the image is pulled or built again.

I would not force-remove production images without checking dependent containers and rollback requirements."

## 47. You need prerequisites to be completed automatically whenever an EC2 instance becomes ready. How would you
automate that, and have you used EC2 user data?

**Suggested answer:**

"For prerequisites that must run during first boot, I can use EC2 user data with cloud-init. It can install packages, create directories, configure agents and prepare the instance. The script should be idempotent so rerunning it does not damage an existing setup.

If the requirement is to run a task whenever an instance is launched or reaches a particular lifecycle state, I would use an event-driven approach such as EventBridge with Systems Manager Automation or an Auto Scaling lifecycle hook, depending on the design. User data is mainly a launch/bootstrap mechanism; it is not automatically a recurring post-ready hook."

~~~bash
#!/bin/bash
set -euo pipefail  # Stop the script if a command fails or a variable is missing.

# Install the monitoring agent package on a compatible Linux AMI.
dnf install -y amazon-cloudwatch-agent  # Install the CloudWatch monitoring agent.

# Create a restricted directory for application bootstrap files.
install -d -m 0750 -o root -g root /opt/app/bootstrap  # Create a folder that only approved users can access.

# Write a marker so the initialization can be verified later.
date -Is > /opt/app/bootstrap/initialized-at.txt  # Save the time the server setup completed.
~~~

The exact package manager and commands depend on the AMI. The resume does not confirm a particular user-data implementation.

## 48. What major challenges have you faced as a DevOps engineer, and what did you learn from them?

**Suggested answer:**

"One challenge in cloud operations is diagnosing incidents where the symptoms are visible, but the root cause is spread across infrastructure, application deployment and monitoring. I learned to correlate metrics, logs, recent changes and service dependencies instead of troubleshooting only one layer.

In my current experience, monitoring and observability improvements contributed to a 40% reduction in MTTR, as reflected in my resume. The key learning was to improve alert quality, make operational information easier to access, document repeatable troubleshooting steps and involve the right teams early."

**Prepare a genuine STAR example:**
- Situation: Describe a real production issue or recurring operational delay.
- Task: Explain your responsibility.
- Action: Explain the checks, coordination, monitoring or automation you personally performed.
- Result: Give only the verified outcome. The resume supports a 40% MTTR reduction, not a 40% deployment-time reduction.

---

# Resume Alignment and Accuracy Notes

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. V8 also documents ServiceNow platform development, AWS security patching and passwordless authentication using managed identities. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
# Technical References

1. AWS – VPC connectivity and Transit Gateway: https://docs.aws.amazon.com/prescriptive-guidance/latest/secure-outbound-network-traffic/vpc-region-communication.html
2. AWS – S3 Gateway Endpoints: https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html
3. AWS – Gateway Endpoint overview: https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html
4. AWS – Route 53 record types: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/ResourceRecordTypes.html
5. AWS – EC2 Auto Scaling dynamic scaling: https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html
6. AWS – Step scaling policies: https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-simple-step.html
7. AWS – Karpenter on EKS: https://docs.aws.amazon.com/eks/latest/best-practices/karpenter.html
8. AWS – CloudWatch Agent: https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html
9. Kubernetes – DaemonSets: https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/
10. Datadog – Kubernetes Agent installation: https://docs.datadoghq.com/containers/kubernetes/installation/
11. Jenkins – Shared Libraries: https://www.jenkins.io/doc/book/pipeline/shared-libraries/
12. Jenkins – Credentials Binding: https://www.jenkins.io/doc/pipeline/steps/credentials-binding/
13. Terraform – S3 backend and state locking: https://developer.hashicorp.com/terraform/language/backend/s3
14. Terraform – Data sources: https://developer.hashicorp.com/terraform/language/data-sources

## Resume and banking-project alignment

Use **DevOps_SRE_Engineer_Mohit_Chaudhari(8).pdf (V8)** as the only candidate-profile source. The candidate is a **DevOps Engineer with 5+ years of experience**, employed at Tata Consultancy Services (TCS) from April 2021 to present as an **AWS Dev Operations Engineer – Cloud Infrastructure Operations**. The resume lists Pune, India and serving notice period with one month remaining. It confirms B.E. Mechanical Engineering, University of Mumbai (2019), AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals.

V8 supports AWS infrastructure provisioning and operations; Terraform, CloudFormation and Ansible; Git, Maven, Jenkins and GitLab CI/CD build/deployment workflows for Java, Python and Node.js applications across development, staging, QA and production; Docker, Kubernetes (EKS, GKE and Minikube) and Helm deployment support; Git branching, merging, tagging and release coordination; CloudWatch, Prometheus, Grafana, Nagios, Splunk and Kibana; Python, Bash and cron; ServiceNow platform development, ITSM operations, AWS security patching, passwordless authentication using managed identities, and AWS IAM/security controls. The resume records monitoring and observability improvements that contributed to a **40% reduction in MTTR**.

The candidate has confirmed that the interview project context is **banking domain**. Use banking scenarios such as payment/account services, transaction processing and reconciliation to explain reliability, secure delivery and incident handling. Do not invent a client name, specific banking architecture, Spring Boot implementation, database platform, PCI-DSS scope, transaction volume, team size, pipeline count or security-tool ownership. Distinguish actual V8-backed work from conceptual knowledge and proposed designs. Linux administration is a supporting capability, not the candidate's primary job title. GCP is listed in skills, but V8 does not state GCP-only years or detailed GCP project responsibilities. Preserve all interviewer questions verbatim.
